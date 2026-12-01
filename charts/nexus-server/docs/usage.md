# Nexus User Guide
## 1. 소개
### 1.1 Nexus

Nexus는 ML 학습 데이터를 Sample, Dataset, DatasetVersion 단위로 관리하는 ML Dataset Catalog이다.  
원본 파일(이미지 등)은 콘텐츠 주소 기반 저장소인 **cas-server**(CAS)에 보관되며, Nexus에는 해당 파일에 대한 참조 정보와 Annotation, 메타데이터, Dataset 구조 및 버전 정보가 저장된다.  
이와 같은 구조를 통해 대용량 학습 데이터를 중복 없이 관리하면서, 데이터셋 버전별 재현성과 협업을 지원한다.

### 1.2 주요 특징
Nexus는 다음과 같은 특징을 가진다.
- 원본 파일은 CAS에서 관리된다.  
원본 파일은 CAS 엔드포인트를 통한 직접 업로드 또는 SDK 메서드를 이용한 업로드 방식으로 CAS에 저장되며, Nexus에는 CAS 객체를 참조하는 정보와 메타데이터만 저장된다.
- DatasetVersion 간 Sample을 공유한다.  
새로운 DatasetVersion은 기존 버전을 Fork하여 생성할 수 있으며, 변경되지 않은 Sample은 기존 버전과 공유된다. 따라서 데이터셋 전체를 복사하지 않고도 새로운 버전을 효율적으로 관리할 수 있다.
- Annotation과 meta·태그·split은 DatasetVersion 단위로 관리된다.  
동일한 Sample이라도 DatasetVersion마다 서로 다른 Annotation·meta·태그를 가질 수 있으며, 한 버전에서의 수정은 다른 버전에 영향을 주지 않는다. split 은 적재 때 정하며 적재 뒤 바꾸는 API 가 없어 모든 버전이 같은 값을 본다. 원본 파일(에셋)은 버전 사이에 공유된다.
- Seal을 통해 Immutable 버전을 생성한다.  
DatasetVersion은 Seal하여 변경이 불가능한 스냅샷으로 고정할 수 있다. Seal된 버전은 학습 및 평가에 사용되는 기준 데이터셋으로 활용되며, 동일한 데이터를 언제든지 재현할 수 있다.
- Annotation은 CVAT에서 편집할 수 있다.  
Draft 버전의 Sample을 CVAT으로 내보내 사람이 편집하고, 그 결과를 다시 Draft로 반영할 수 있다. 이미지는 Nexus를 거치지 않고 CVAT이 CAS에서 직접 받는다. 서버에 CVAT 연동이 구성된 경우에만 사용할 수 있다.

### 1.3 전체 워크플로우
![기본적인 데이터 흐름](workflow.png)

> 이 문서는 SDK 사용자를 위한 안내다. 서버 설치·설정·계정 관리·CVAT 연동 준비 등 운영자 작업은 [차트 README](../README.md)에 있다.

---

## 2. 시작하기
### 2.1 SDK 설치

```bash
pip install --extra-index-url https://int2nexus.github.io/cas-server/sdk/simple/ int2nexus-sdk

# 업데이트
pip install --upgrade --extra-index-url https://int2nexus.github.io/cas-server/sdk/simple/ int2nexus-sdk
#버전 확인
python -c "import importlib.metadata as m; print(m.version('int2nexus-sdk'))" 
```

이 문서는 서버 `0.1.42`(차트 `0.3.36`)과 SDK `0.1.33` 기준이다. SDK `0.1.33` 는 서버 `0.1.29` 이상이 필요하다(그보다 낮은 서버에서는 그룹 종류 선언과 첫 쓰기가 `NexusError`). 서버 `0.1.37` 이상에서 SDK 가 `0.1.28` 보다 낮으면 태그 저장·크기 보정이 `410` 이고, 다른 버전에 있는 샘플의 링크가 `400` 이다. **SDK `0.1.31` 부터 annotation 쓰기는 객체(`AnnotatedSample`)로만 한다** — dict 를 받던 쓰기 메서드는 빠졌다([5장](#5-annotation-편집)). SDK는 서버와 따로 발행되므로 위 명령으로 최신을 유지한다 — 문서의 기능이 없다는 에러가 나면 대개 SDK가 낮은 것이다. 버전별 변경은 [차트 CHANGELOG](../CHANGELOG.md)와 [SDK 변경 이력](https://int2nexus.github.io/cas-server/sdk/changelog.html)에 있다.

### 2.2 연결 설정

`nx.connect`는 로그인 후 JWT를 받아 클라이언트를 초기화한다. 계정이 없으면 등록을 먼저 실행한다. (사람이 없는 워크로드는 로그인 대신 로봇 토큰을 쓴다 — [2.3](#23-로봇-토큰으로-연결).)
```python
# (최초 1회) 테스트 계정 등록 - 이미 있으면 409, 그대로 진행. 403이면 가입이 닫힌 배포 — 관리자에게 계정을 요청한다
import requests

NEXUS_URL = "http://<HOST>:8090"
resp = requests.post(f"{NEXUS_URL}/api/v1/auth/register", json={
"email": "<EMAIL>", "password": "<PASSWORD>", "display_name": "<NAME>",
})
print(resp.status_code, "(409 = 이미 존재, 무시 가능)")
```

설정 값의 우선순위는 **인자 > 환경변수 > 설정 파일**이다. 코드에 명시한 값이 항상 이기고, CI는 환경변수로 로컬 설정 파일을 덮을 수 있다.

**`nexus_url` 은 nexus-server 가 받는 경로의 기준 주소다.** SDK 가 그 뒤에 `/api/v1/auth/login`·`/datasets` 같은 경로를 붙인다. nexus-server 에 바로 붙으면 `http://<host>:8090` 이고, 앞단(nexus-client 등)이 경로 접두어를 떼고 nexus-server 로 넘기면 그 접두어까지 적는다 — nexus-client 를 거치면 `http://<nexus-client 주소>/api`. 틀리면 로그인이 `404` 이고, SDK `0.1.32`+ 는 메시지에 이 주소를 확인하라는 안내를 붙인다.

**(1) 설정 파일 — 권장**

`~/.int2nexus/settings.json`파일로 저장. `nx.connect()` 로 바로 연결. 스크립트에 자격증명이 남지 않는다.

```json
{
  "nexus_url": "http://<host>:8090",
  "email": "...",
  "password": "...",
  "cas_url": "http://<host>:8080",
  "cas_key_id": "...",
  "cas_secret": "...",
  "cas_region": "cas-default",
  "verify": true
}
```

```python
import nexus as nx

nx.connect()
```

**(2) 인자로 직접 넘기기**

```python
import nexus as nx

nx.connect(
    nexus_url="http://<host>:8090",
    email="...", password="...",
    cas_url="http://<host>:8080",
    cas_key_id="...", cas_secret="...",
)
```

**(3) 환경변수**

환경변수가 모두 있으면 `nx.connect()`만 호출하거나 첫 API 호출 시 자동 연결된다.

```python
import os

os.environ["NEXUS_URL"] = "http://<host>:8090" # nexus-server 주소
os.environ["NEXUS_EMAIL"] = "..."              # 로그인 자격 증명
os.environ["NEXUS_PASSWORD"] = "..."           
os.environ["CAS_URL"] = "http://<host>:8080"   # cas-server 주소 
os.environ["CAS_KEY_ID"] = "..."               # CAS SigV4 서비스 계정 자격증명
os.environ["CAS_SECRET"] = "..."  

nx.connect()
```

`cas_key_id`/`cas_secret`(또는 `CAS_KEY_ID`/`CAS_SECRET`)는 CAS 업로드 서명용 키. CAS가 인정하는(해당 버킷에 write 권한 있는) 키면 동작하며, nexus 서비스 키를 공유하거나 내부 정책에 따라 개인별로 발급받은 키 사용.

**둘을 주지 않으면** 경고 한 줄을 남긴 뒤 **CAS 요청이 서명 없이 나간다**(CAS가 익명 읽기를 받는 배포에서만 CAS를 쓸 수 있다). nexus는 CAS 자격증명을 발급하지 않으므로, CAS 자격증명은 둘 중 하나로 준다.

- **CAS 임시 자격증명(STS)** — `nx.connect(cas_sts=nx.CasSts(token_file=...))`(cas-server 이미지 `0.1.28`+, [2.4](#24-cas-임시-자격증명-sts)).
- **운영자가 발급한 키** — `cas_key_id`/`cas_secret` 인자, `CAS_KEY_ID`/`CAS_SECRET` 환경변수, 또는 설정 파일. CAS region 이 기본값(`cas-default`)이 아닌 배포는 설정 파일 키 `cas_region` 또는 환경변수 `CAS_REGION`(`nx.connect` 인자는 없다)도 맞춰야 서명이 통과한다.

**서버 교체 중 대기**(SDK `0.1.19`+). nexus-server·cas-server 를 교체하는 동안 SDK 는 **첫 실패부터 120 초**까지 기다렸다가 다시 보낸다. 서버에 닿지 않은 실패(연결 거부·연결 타임아웃·DNS)는 모든 요청을 다시 보내고, `502`·`503`·`504`·응답 도중 끊김처럼 처리됐을지 모르는 실패는 다시 보내도 결과가 같은 요청(조회, 멱등 키가 붙은 `flush`, `set_values`·`set_assets` 의 일괄 요청 등)만 다시 보낸다. `AnnotatedSample.save()` 의 부분 저장은 다시 보내지 않는다. 조회여도 전수 모드 개수(`count_values`)는 다시 보내지 않는다. seal·생성·삭제 같은 쓰기는 이때 다시 보내지 않으므로 교체 중에는 실패로 올라온다. nexus 가 스스로 낸 `503`·`504`(CVAT 미구성 등)는 기다리지 않는다. 무거운 읽기(explorer 목록·개수, 저장된 필터 샘플 읽기, SDK `0.1.33`+ 는 값 목록·histogram·버전 비교도)는 응답 헤더를 기다리다 난 읽기 시한 초과와 nexus 가 내지 않은 `504` 를 다시 보내지 않고 곧바로 예외다 — 서버에서 같은 탐색이 아직 돌고 있을 수 있어서다. 서버가 바빠 낸 응답은 기다렸다 다시 보낸다(SDK `0.1.33`+, 서버 이미지 `0.1.42`+ 의 응답): DB 커넥션 풀 고갈 `503`(`code` `db_busy`)은 다시 보내도 되는 요청만 `Retry-After` 를 지켜 이 시간 안에서, 무거운 읽기 자리가 찬 `429`(`code` `read_busy`)는 600 초까지 다시 보낸다. 서버 문장 시한을 넘긴 `503`(`code` `read_timed_out`)은 다시 보내지 않는다. 시간은 `nx.connect(retry_timeout=초)`, 환경변수 `NEXUS_RETRY_TIMEOUT`, 설정 파일 키 `retry_timeout` 으로 바꾸고(우선순위는 인자 > 환경변수 > 파일), `0` 이면 서버 부재를 기다리지 않는다(nexus 요청은 다시 보내지 않고, CAS 는 3 회까지). `CasClient(...)` 를 직접 만들어도 환경변수를 읽는다. 무엇을 다시 보내는지는 [3.4](#34-샘플-생성과-등록)와 [SDK 변경 이력](https://int2nexus.github.io/cas-server/sdk/changelog.html)에 있다. `nx.connect()` 의 첫 로그인은 기다리지 않는다.


### 2.3 로봇 토큰으로 연결

적재 잡·스케줄러·CI는 로그인할 수 없다. 관리자가 만든 **로봇 계정**의 장수명 토큰을 그대로 제시한다.

```python
nx.connect(nexus_url=..., robot_token="nxr_...", cas_url=...)   # 또는 환경변수 NEXUS_ROBOT_TOKEN — cas_url(CAS_URL)은 여전히 필요
```

- **계정 1 : 토큰 N이다.** 새 토큰을 발급하고 `last_used_at`으로 배포를 확인한 뒤 옛 토큰을 폐기하면 중단 없이 회전한다.
- **로봇은 dataset·version·sample과 CVAT 세션, 저장된 explorer 필터(subset)를 지울 수 없다**(403). 적재·수정·seal·이름 변경·fork와 세션 생성·`close`·`import`는 된다.
- **`refresh`가 403이다.** 로봇 토큰으로 24시간 JWT를 받아 만료 강제를 우회하는 경로를 막는다.
- 폐기와 만료 단축은 캐시 수명(기본 5초)만큼 늦게 듣고, **정해진 만료 시각은 늦지 않는다.**

### 2.4 CAS 임시 자격증명 (STS)

cas 에 STS(`auth.oidc.issuers`)를 켠 배포는 장수명 CAS 키 대신 OIDC 토큰으로 임시 자격증명을 받는다. SDK 는 **명시 인자로만** 이 모드를 켜고 AWS 환경변수를 읽지 않는다.

```python
nx.connect(nexus_url="http://nexus-server", robot_token="nxr_...", cas_url="http://cas-server",
           cas_sts=nx.CasSts(token_file="/var/run/secrets/tokens/cas"))   # 또는 token_provider=함수
```

토큰의 남은 수명은 **900초 이상**이어야 한다(projected 토큰 `expirationSeconds` 7200 이상 권장, Keycloak 은 realm 토큰 수명을 올린다). 받은 임시 자격증명의 남은 수명이 600초 이하가 되면 새로 받고, 토큰 파일은 그때마다 다시 읽는다.

### 2.5 사내 프록시로 SSL 인증서 에러가 날 때

사내 보안 장비가 TLS를 검사하면 `nx.connect()`가 인증서 에러로 죽는다. 아래 중 하나를 사용한다.

```bash
export REQUESTS_CA_BUNDLE=/path/to/사내-루트-CA.pem
```

```python
nx.connect(verify="/path/to/사내-루트-CA.pem")   # 검증을 유지한 채 해결 (권장)
nx.connect(verify=False)                          # 최후의 수단
```

- 설정 파일의 `"verify"` 키에 적어두면 매번 넘기지 않아도 된다. 값은 `true`/`false` 또는 **CA 번들 경로**.
- `verify=False`는 그 연결의 **중간자 공격 탐지를 포기**하는 것이다. 접속 시 한 번 경고가 뜬다.

### 2.6 내 계정 관리

`nx.connect()`가 돌려주는 클라이언트로 본인 계정을 관리한다. 되돌릴 수 없는 작업이라 `nx.` 최상위 함수로는 노출하지 않는다.

```python
client = nx.connect()
client.change_password("현재비번", "새비번123")      # 현재 비밀번호를 재확인한다
result = client.delete_account("새비번123")          # 완전 삭제 — 되돌릴 수 없다
```

- **비밀번호 변경은 새 로그인부터 적용된다.** 이미 발급된 토큰은 만료까지(기본 24시간, 배포마다 `jwt.ttlHours`로 다를 수 있다 — [README 인증 설정](../README.md#인증-설정)) 그대로 유효하다. 이 클라이언트 인스턴스는 계속 써도 된다.
- 설정 파일(`~/.int2nexus/settings.json`)에 비밀번호를 적어두었다면 **그 파일도 함께 고쳐야 한다** — 안 그러면 다음 `nx.connect()`가 실패한다.
- **`delete_account`는 비활성화가 아니라 삭제다.** 이메일이 풀려 같은 주소로 다시 가입할 수 있다. 되돌릴 필요가 있다면 삭제 대신 관리자가 계정을 정지할 수 있다([README 계정과 권한 관리](../README.md#계정과-권한-관리)).
- **담당한 dataset이 남아 있어도 삭제된다.** 담당하던 dataset은 삭제되지 않고 **담당자만 해제**되며, 그 상태는 `GET /datasets?unowned=true`로 관측된다.
- 삭제 응답의 **`released_datasets`는 해제된 dataset 수다.**
- 비밀번호가 틀리면 403이다. superuser 계정은 본인도 삭제할 수 없고(403), 로봇·OIDC 토큰으로 온 요청도 403이다.
- 비밀번호를 잊어 로그인할 수 없는 계정은 본인이 처리할 수 없다 — 관리자가 `POST /api/v1/admin/users/password-reset`으로 임시 비밀번호를 발급하거나, `POST /api/v1/admin/users/password-reset-links`로 일회용 재설정 링크 토큰을 발급한다(서버 이미지 `0.1.25`+). 링크를 받은 사용자는 로그인 없이 `POST /api/v1/auth/password-reset/complete`(`{token, new_password}`)로 새 비밀번호를 정하고, 그다음 로그인한다([README 관리 API](../README.md#관리-api)).

## 3. 데이터 적재
### 3.1 전체 흐름 예제
적재부터 학습 소비까지의 흐름(3장, 5.2, 7장)을 먼저 간략히 보인다.
```python
import nexus as nx

nx.connect()

GROUP_KINDS = {"det": "group"}   # 그룹 종류 선언 — dataset 에 저장된다(5.2)

# 1. dataset 생성
ds = nx.Dataset.load_or_create("my-dataset", "v0", group_kinds=GROUP_KINDS)

# 2. 원본 파일 업로드
refs = nx.upload(["img1.png"], bucket="my-bucket", prefix="incabin")

# 3. 샘플 생성 + 등록
ann = nx.AnnotatedSample.from_dict({"det": [{"id": "a", "label": "car"}]}, GROUP_KINDS)   # 바꾸는 자리에서 검사한다
sample = nx.Sample(
    image=refs["img1.png"],
    annotation=ann,      # meta를 생략하면 SDK가 filename·format_version을, ref에 크기가 있으면 width/height를 채운다
    split="train",
)
ds.add(sample)
results = ds.flush()

# 4. 확인
print(ds.list_samples())

# 5. (필요하면) annotation 수정
s = ds.load_sample(results[0].sample_id)
s["det"][0].label = "truck"
s.save()                 # 바뀐 그룹만 저장한다

# 6. 확정
ds.seal()

# 7. 학습 데이터로 사용
df = ds.to_df()
```

### 3.2 Dataset 생성
이름으로 dataset을 찾거나 생성하고, 그 안에 지정한 version이 없으면 생성한다. 멱등 동작이며 version은 항상 명시해야 하는 필수값이다.  
생성 직후 버전은 draft 상태 — 샘플 추가/삭제, annotation 수정이 가능하다.
```python
import nexus as nx
from nexus.sample import CasRef

ds = nx.Dataset.load_or_create("my-dataset", "v0")
```

### 3.3 원본 파일 업로드

로컬 이미지를 CAS에 직접 올리고 각 파일을 가리키는 참조 `{CasRef}`를 받는다. 이후 이 참조로 샘플을 등록한다.
- 같은 파일을 다시 올려도 내용이 같으면 건너뛴다(멱등). 실패한 파일만 골라 재시도할 수 있다(같은 목록으로 재호출).  
- 같은 key에 **다른** 내용이 이미 있으면 기본은 에러(충돌)다. 의도적으로 교체하려면 `nx.upload(..., overwrite=True)`를 쓴다 — 이때 썸네일도 새 내용으로 함께 다시 만든다(안 그러면 옛 썸네일이 새 이미지에 그대로 남는다). 내용이 같으면 `overwrite` 여부와 무관하게 그대로 건너뛴다.
- 이미 CAS에 올라가 있는 파일이면 이 단계를 건너뛰고, 그 파일의 CAS URL을 바로 다음 단계(nx.Sample(image=...))에 명시하여 사용할 수 있다. 다만 그렇게 하면 이미지 크기를 알 수 없어 `meta.width`/`meta.height`가 비게 된다 — 아래 [`nx.probe`](#nxprobe--업로드-없이-이미지-크기만-채우기)로 채운다.

```python
import json
from pathlib import Path
from dataclasses import asdict

img_dir = Path(r"...\images")
IMG_EXTS = {".png", ".jpg", ".jpeg", ".webp", ".bmp"}
img_paths = sorted(str(p) for p in img_dir.iterdir()
                   if p.is_file() and p.suffix.lower() in IMG_EXTS)

# CAS key = 파일명 (prefix= 로 "prefix/파일명" 지정 가능)
refs = nx.upload(img_paths, bucket="my-bucket", workers=8)   

#대량 작업이면 refs를 JSON으로 저장해두면 재사용·재개에 좋다.
records = {path: asdict(ref) for path, ref in refs.items()}
Path("upload_refs.json").write_text(json.dumps(records, indent=2, ensure_ascii=False), encoding="utf-8")
```
`CasRef` = `bucket` / `key` / `hash_hex` / `size` / `content_type` (+ `width`/`height`). 이 값을 그대로 `nx.Sample(image=ref)`에 넘긴다.  

`nx.upload`는 로컬 파일을 CAS에 올릴 때 쓰는 편의 도구일 뿐이다. 다만, `nx.upload` 과정에서 UI 로딩 최적화용 썸네일(WebP 256px,thumb/<key>)을 함께 생성한다. 업로드를 건너뛰고 CAS URL로 바로 등록하면 썸네일이 없어 UI가 원본으로 폴백한다(동작은 정상, 로딩만 무거움). 필요시 `nx.upload`를 다시 돌려 없는 썸네일만 백필할 수 있다.

**16 비트 그레이스케일(깊이 맵 등)의 썸네일**은 0 이 아닌 값의 2~98 백분위 구간을 1..255 로 선형 사상해 8 비트로 만든다(구간 밖은 클립, 0 은 검정). 8 비트 이미지의 썸네일은 그대로다. 같은 내용을 다시 올리면 썸네일을 다시 쓰지 않으므로, 이미 올린 썸네일을 새 규칙으로 고치려면 `rewrite_thumbnails`를 쓴다(SDK `0.1.24`+).

```python
r = nx.rewrite_thumbnails(refs.values())     # CasRef 또는 s3://·http(s):// URL 목록
ds.rewrite_thumbnails("depth")               # 이 버전 샘플의 "depth" 에셋 전부
# {"written": 120, "skipped": ["bucket/key", ...], "failed": {"bucket/key": "오류"}}
```

- 원본을 GET 해 썸네일을 만들고 기존 썸네일이 있어도 덮어쓴다. 같은 `(bucket, key)`는 한 번만 처리한다. 에셋 객체만 읽고 쓰며 카탈로그는 바꾸지 않는다.
- 이미지가 아니어서 썸네일을 못 만든 객체는 `skipped`, 읽기·쓰기 실패와 CAS 참조가 아닌 입력은 `failed`(건당 격리, 배치는 멈추지 않는다)에 담긴다. 키는 `"bucket/key"`이고, CAS 참조가 아닌 입력은 받은 문자열이 키다.
- `ds.rewrite_thumbnails(role)`은 그 role 이 없는 샘플을 건너뛴다.

#### boto3 · `aws s3` 등으로 직접 올린 경우 — 썸네일 백필

`nx.upload`를 거치지 않고 CAS에 직접 올렸다면 썸네일 생성 단계가 없다. 이미 올라간 데이터에 대해서는 아래 스크립트를 한 번 돌리면 된다. **원본 로컬 파일이 없어도 된다** — CAS에서 받아 생성한다.

```bash
pip install boto3 pillow
curl -O https://raw.githubusercontent.com/int2nexus/cas-server/main/scripts/backfill_thumbnails.py

export CAS_URL=http://<CAS 주소>:8080
export CAS_KEY_ID=... CAS_SECRET=...

python backfill_thumbnails.py --bucket <버킷> --dry-run   # 읽기 전용, 대상만 확인
python backfill_thumbnails.py --bucket <버킷>              # 실행
```

멱등이라 중단 후 다시 돌려도 안전하다(이미 있는 썸네일은 건너뛴다). `--prefix images/`로 범위를 좁히고, 사내 TLS 검사 환경이면 `--ca-bundle /path/corp-ca.pem`을 붙인다.

**수백만 건 규모에서도 그대로 쓴다.** 목록을 모으지 않고 흘려보내며 처리하므로 메모리가 객체 수와 무관하다. 실패한 key 는 `backfill_thumbnails_errors.tsv`에 한 줄씩 남고(`--error-log`로 경로 변경), 매 실행 덮어쓰므로 **두 번 돌린 뒤에도 남아 있는 key 가 진짜 문제다**(손상 파일·권한 등). 아주 큰 원본은 `--max-bytes`(기본 200MB)로 걸러 다운로드조차 하지 않는다.

> 직접 업로드를 상시 경로로 쓴다면 **적재 후 이 스크립트를 돌리는 것을 절차에 포함**해야 한다. 빠뜨리면 UI에서 원본이 그대로 로드되어 그리드가 무거워진다.

#### `nx.probe` — 업로드 없이 이미지 크기만 채우기

업로드를 건너뛰고 CAS URL로 바로 등록하면 썸네일뿐 아니라 **이미지 크기도 빠진다.** CAS가 객체의 픽셀 크기를 알려주지 않기 때문이다(`HEAD`로 얻는 것은 hash·size·content_type뿐이다). `nx.probe`가 각 객체의 **앞부분 64KB만** 받아 이미지 헤더를 파싱해 크기를 채운다.

```python
from nexus.sample import CasRef

refs = [CasRef(bucket="my-bucket", key=f"images/{name}") for name in names]
refs = nx.probe(refs, workers=8)          # 앞부분만 range GET

ds.add([nx.Sample(r) for r in refs])
ds.flush()
```

입력은 `CasRef` 또는 `s3://`·`http(s)://` URL 문자열의 리스트다(`nx.Sample(image=)`와 같은 규칙). `nx.upload`가 돌려준 `{경로: CasRef}` dict를 그대로 넘겨도 된다(내부에서 값만 취한다). 반환은 **입력 순서를 보존한 리스트**이고 길이가 줄지 않는다 — 실패한 객체도 자리를 지키며 크기만 비어 있으므로, 호출부가 자기 파일명 목록과 zip해도 어긋나지 않는다. 이미 크기가 있는 ref는 네트워크를 타지 않아 같은 목록으로 재호출하면 실패분만 재시도된다. CAS가 Range 요청을 지원하지 않아도 동작한다(앞부분만 읽고 연결을 끊는다).

로컬 파일이 손에 있다면 네트워크를 탈 이유가 없다. 같은 파서를 직접 부르면 된다.

```python
info = nx.image_info(path.read_bytes())   # width/height/mime/channels, 헤더만 읽음 (실패 시 None)
ref = (CasRef(bucket="my-bucket", key=key, width=info.width, height=info.height)
       if info else CasRef(bucket="my-bucket", key=key))   # 모르면 키를 넣지 않는다
```

> 크기를 못 구하면 `meta`에 `width`/`height` 키를 **넣지 않는다**. `0`을 적으면 크기 facet의 range가 `min:0`으로 오염되고, CVAT이 그 값으로 정규화 좌표를 계산해 좌표가 망가진다. 키가 없으면 집계에서 조용히 빠지고, **그 샘플이 든 CVAT 편집 세션은 준비 단계에서 `failed` 가 되며 그 샘플 id 가 사유에 실린다**([6.1](#61-시작-전-확인)).

#### 이미 등록된 샘플의 크기 백필 — `ds.backfill_dims`

`meta.width`/`meta.height`가 `0`인 샘플은 그 값이 측정값이 아니라 크기를 모를 때 자리를 채운 값이고, **CVAT에서는 세션 생성은 통과하지만 그 샘플의 annotation 이 CVAT 으로 하나도 가지 않는다**(세션 warnings 에 `meta.width/height 없음 — 전체 스킵` 한 줄이 남는다). 썸네일 백필과 같은 성격의 일회성 정비다.

```python
ds = nx.Dataset.load_or_create("<dataset>", "<version>")

report = ds.backfill_dims(dry_run=True)   # 대상 규모와 실제 측정 가능 건수만 확인
report = ds.backfill_dims(workers=8)      # 적용
print(report)
# {'scanned': 12000, 'targeted': 840, 'measured': 838, 'unchanged': 0,
#  'applied': 838, 'corrected': 0, 'rejected': [...], 'changes': [...]}
```

버전의 샘플을 훑어 대상을 고르고, `nx.probe`로 크기를 재고, 서버에 청크로 적용한다.

- 대상은 `meta.width`/`height`가 **없거나, `null`이거나, 0 이하**인 샘플이다. 이미 값이 있으면 건드리지 않는다.
- `dry_run=True`도 **실제로 측정까지 한다.** 쓰기만 건너뛴다 — "몇 건을 정말 잴 수 있는가"가 적용 전에 알고 싶은 전부이기 때문이다.
- image asset이 없는 샘플은 대상(`targeted`)에서부터 빠지고, 헤더를 읽지 못한 샘플은 `measured`에서 빠진다.
- 서버는 **빈칸만 채우고 기록된 값은 축 단위로 거부한다.** 이미 크기가 있는 샘플을 보내면 `rejected`에 사유와 함께 돌아온다. `applied + len(rejected) == measured - unchanged`이므로 스크립트가 종료 코드를 정할 수 있다.
- 멱등이라 중단 후 다시 돌려도 안전하다(이미 채워진 샘플은 SDK 가 대상에서 빼고 보내지 않는다).
- **적재 당시의 선언값 자체가 틀린 경우는 `overwrite=True`로 고친다.** 그 값은 「기록됨」이라 위 채우기 모드로는 구조적으로 닿지 않는다. 이 모드는 전량을 다시 재고 **실측값이 기록값과 다른 것만** 보내며, `dry_run=True`가 개수가 아니라 변경 목록(`from` → `to`)을 준다 — 그 목록이 "probe가 엉뚱한 객체를 재고 있다"를 잡는 자리다. `load_sample()` → `s.meta["width"] = ...` → `save()`로 직접 고쳐도 되지만 그 경로에는 실측·변경 목록이 없다.
- **sealed 버전은 `409`다**(첫 청크에서 `NexusError(status_code=409)`). `dry_run=True` 이거나 보낼 대상이 없으면 쓰기 요청을 보내지 않으므로 sealed 핸들에서도 보고서를 돌려주고, `409` 는 적용할 때 난다. 보정은 그 버전에만 반영되므로, sealed 버전에 든 샘플을 고치려면 그 샘플을 담은 draft 버전의 핸들로 부른다 — 고친 값은 그 draft 에만 보이고 sealed 버전의 조회와 `to_df()`는 그대로다([architecture.md 10.3](architecture.md#103-version-불변성)). 같은 샘플이 여러 draft 에 있으면 버전마다 부른다. 이 버전에 없거나 삭제된 샘플은 그 항목만 `rejected`(「샘플이 없거나 삭제되었거나 이 버전에 속하지 않습니다」)다.

### 3.4 샘플 생성과 등록

받은 ref로 `nx.Sample`을 만들어 dataset/version에 등록한다.  
저장해둔 refs를 다시 로드하는 패턴:

```python
from nexus.sample import CasRef

saved = json.loads(Path("upload_refs.json").read_text(encoding="utf-8"))
refs = {path: CasRef(**rec) for path, rec in saved.items()}

samples = [
    nx.Sample(
        image=ref,                   # CasRef (또는 http:// URL). 로컬 경로는 ValueError
        # annotation=nx.AnnotatedSample.from_file("ann.json", GROUP_KINDS),  # 선택: AnnotatedSample 만 받는다(dict 는 from_dict)
        # assets={"depth": depth_ref},  # 선택: image 외 추가 asset — {role: ref} 범용 dict
        # split="train", tags=[...], # 선택
    )
    for ref in refs.values()
]

ds.add(samples)                       # 등록 큐에 추가 - 단일 Sample 또는 리스트 모두
results = ds.flush(workers=4)         # 병렬 등록 → IngestResult 리스트

print("ok:", sum(r.ok for r in results), "/", len(results))
for r in (r for r in results if not r.ok):
    print("  FAIL:", r.error)
```

결과는 **넣은 순서**이고 `r.index`가 큐에서의 위치다. 준비 단계의
CAS 조회가 401/403이면 아무것도 적재하지 않고 `NexusCasError`를 올리며, 큐는 남아 있어 고친 뒤 다시
`flush()`하면 된다.

> **`flush(workers=)`의 상한은 한 사람이 아니라 동시에 적재하는 전원의 합에 걸린다.**
> 서버 기본값(`database.maxConnections=16`, `ingest.batchItemConcurrency=3`)에서 파드당 그 합이
> **4**다. 넘치면 서버가 `429` + `Retry-After`로 돌려주고 SDK가 물러났다 다시
> 온다(최대 8회, 약 90~140초). 그래서 대개 실패하지 않고 느려지기만 하지만, 그래도 포화가 이어지면 그 청크는 `429`로 실패한다. 처리량을 올리려면 서버의
> `database.maxConnections`를 함께 올려야 한다. `nx.upload(workers=)`는 CAS로 직접 가므로
> 이 상한과 무관하다.

- `image` - `nx.upload`가 돌려준 `CasRef`, 또는 그 이미지의 CAS URL을 직접 넣는다(`http://<cas>/<bucket>/<key>`). 호스트 뒤 경로 전체가 bucket/key이고 `%XX`는 풀어서 읽는다 — 서버가 돌려준 인코딩된 URL을 그대로 넣어도 된다. `#`·`?`도 key의 일부로 보므로 쿼리가 붙은 URL(presigned 등)은 넣지 않는다.  
- `annotation`은 Sample 등록 시점에 같이 넣는 게 자연스럽다(나중에 따로 고치는 방법은 §5.2).  
`AnnotatedSample`(또는 `None`)만 받는다(SDK `0.1.31`+). dict 는 `nx.AnnotatedSample.from_dict(d, GROUP_KINDS)`, 로컬 JSON 파일은 `nx.AnnotatedSample.from_file(path, GROUP_KINDS)`로 바꿔 넘긴다 — dict·경로·URL 을 그대로 넘기면 `TypeError`다. CAS 에 있는 annotation JSON(URL)을 받는 입구는 없으므로 받아 와서 `from_dict` 한다. 두 함수는 바꾸는 자리에서 [5.2](#52-객체-api-부분-저장)의 규칙으로 검사하고, 위반이면 `NexusValidationError`다.  
annotation 에 `meta` 가 없으면 SDK가 최소 `meta`(filename·format_version, ref에 크기가 있으면 width/height)를 만들어 등록한다.
- `assets`는 image 외 추가 모달리티(depth map 등)를 담는 범용 dict(`{role: ref}`).  
`image`외 새 모달리티(thermal, lidar 등)가 필요하면 필드 추가 없이 이 dict에 role을 추가한다.

**적재의 annotation 검사**(SDK `0.1.31`+, 서버 이미지 `0.1.40`+).

- `flush`는 보내기 전에 샘플마다 **그 dataset 에 저장된 그룹 종류**로 annotation 을 다시 검사한다. `from_dict`·`from_file`에 준 `GROUP_KINDS`가 아니라 저장값이 기준이다. 위반이 있는 샘플은 보내지 않고 `IngestResult(ok=False, status_code=None, exception=NexusValidationError)`이다(`strict=True`면 `NexusBatchError`). 다시 보내는 본문은 다시 검사하지 않는다.
- 서버도 같은 규칙으로 검사한다. 위반이면 그 샘플은 `400` `code: "annotation_invalid"` 로 실패하고 만들어지지 않는다. `/ingest/batch` 에서는 그 item 만 실패하고 나머지는 들어간다. SDK 는 이 실패도 `r.exception` 에 `NexusValidationError`(`errors` 에 위반 목록)로 싣는다 — SDK 가 거른 것과 같은 모양이다. 서버 item 은 위반을 100 개까지 싣는다.
- sealed 버전에 적재하면 annotation 내용과 무관하게 `409` 다(annotation 검사보다 먼저).
- 적재 본문은 `AnnotatedSample.to_dict()` 다. 그래서 `AnnotatedSample` 을 만들 때 받은 `group_kinds` 에 선언된 그룹은 `id` 가 없거나 빈 행이 SDK 가 채운 UUID v4 id 로 저장된다. 만들 때 선언하지 않아 `RawGroup` 으로 읽힌 그룹은 dataset 에 종류가 저장돼 있어도 받은 그대로(id 없이) 나간다 — id 를 채우려면 만들 때 그 그룹을 `group_kinds` 에 넣는다.
- 선언하지 않은 그룹도 적재된다. 다만 배열이어야 하고, 원소는 문자열 `label` 이 있는 객체여야 하며, component 규칙과 그룹 안 id 유일을 지켜야 한다.

#### 이미 등록한 샘플에 에셋 붙이기 — `ds.set_assets`

적재를 마친 뒤 깊이 맵처럼 다른 모달리티를 나중에 붙일 때 쓴다(SDK `0.1.24`+, 서버 이미지 `0.1.29`+). 재적재하지 않는다.

```python
refs = nx.upload(depth_paths, bucket="depth", prefix="kitti/depth", strict=True)   # {경로: 리치 CasRef} — 끝난 순서라 경로로 찾는다(strict 가 없으면 실패한 파일은 dict 에 없다)
n = ds.set_assets("depth", {sample_id: refs[str(p)] for sample_id, p in zip(ids, depth_paths)})
ds.set_assets("depth", {sample_id: new_ref}, overwrite=True)            # 이미 있는 role 을 바꿀 때만
```

- `values`는 `{sample_id: CAS ref}`이고 ref 규칙은 `Sample(assets=)`와 같다(`CasRef`·`s3://`·`http(s)://`). 로컬 경로와 role `"image"`는 `ValueError`다. 반환값은 쓴 건수다.
- **draft 버전만 된다**(sealed면 `409`). 쓰기이므로 `editor` 이상이다(로봇도 된다).
- 이미 그 role 이 있는 샘플은 거절이고 `overwrite=True`면 바꾼다. 같은 값을 다시 보내면 거절이 아니라 변경 없음이라 중단된 호출을 그대로 다시 불러도 된다. 같은 값은 bucket·key 가 같고 해시가 둘 다 있으면 해시까지 같은 것이다 — `nx.upload(..., overwrite=True)`로 같은 key 의 내용을 바꾼 뒤 새 `CasRef`로 붙이면 다른 값이다.
- **sealed 버전에도 든 샘플의 기존 role 은 `overwrite=True`여도 바꿀 수 없다**(그 sealed 버전의 조회가 바뀌어 보이기 때문이다). 새 role 은 붙일 수 있다.
- 한 요청 안에서 하나라도 거절되면 그 요청은 아무것도 쓰지 않는다. 예외 `NexusError`의 `code == "asset_write_rejected"`, `rejected`(`[{sample_id, role, reason}]`, 사유 `not_found`·`role_exists`·`sealed_role`)를 본다. SDK 는 10,000 건·약 800 KB 단위로 나눠 보내므로, 앞 요청이 이미 적용됐으면 예외의 `applied`가 그 건수다.
- **에셋은 샘플에 붙는다** — meta·태그·split 과 달리 버전마다 나뉘지 않는다. draft 에서 붙인 에셋은 그 샘플이 든 다른 버전의 조회에도 보인다(sealed 버전의 seal 스냅샷은 그대로). 버전마다 다른 에셋이 필요하면 clone 한 뒤 붙인다.
- `overwrite=True`로 바꾼 옛 CAS 객체는 지워지지 않고 서버가 옛 좌표를 기록하지도 않는다. 나중에 정리하려면 바꾸기 전에 옛 `cas_url`을 적어 둔다.

**서버 교체 중의 적재**(SDK `0.1.19`+, 서버 이미지 `0.1.20`+). `flush` 는 샘플마다 멱등 키(`idempotency_key`)를 실어
보낸다. 응답을 받지 못한 요청은 서버가 멱등 키를 처리한다고 알린 경우(`X-Nexus-Idempotency` 헤더)에만 다시 보내고, 서버는
이미 들어간 샘플을 새로 만들지 않고 기존 결과를 돌려준다 — 그 결과는 `r.ok` 이고 `r.replayed` 가 `True` 다. 그래서
cas-server·nexus-server 를 교체하는 동안에도 적재가 실패하지 않고 기다렸다가 이어지며, 샘플이 중복되지 않는다.

- **`flush` 는 실패한 샘플을 큐에 되돌리지 않는다.** 기다리는 시간(`retry_timeout`)을 넘겨 실패로 끝난 샘플을 다시 보내려면
  **같은 `Sample` 객체**를 다시 넣는다: `ds.add([r.sample for r in results if not r.ok])`. 같은 객체는 키와 처음 보낸 본문을
  기억하고 있어 중복 없이 이어진다. `Sample` 을 새로 만들면 새 키가 되어 이미 들어간 것이 중복될 수 있다. 이 기억은 프로세스
  메모리에만 있다.
- `flush` 는 본문에 `dataset_id` 를 싣고(SDK `0.1.22`+), 서버는 이름이 아니라 그 id 로 dataset 을 찾는다(서버 이미지 `0.1.24`+). 그래서 응답을 못 받은 사이 dataset 이름이 바뀌어도 다시 보낸 요청은 같은 dataset 에 `replayed` 로 끝나고, 다른 곳에서 이름이 바뀐 dataset 에도 `ds.refresh()` 없이 들어간다. 삭제된 dataset 의 id 면 그 항목이 `404` 로 실패하고 같은 이름으로 새로 만들지 않는다. 키는 `(dataset_id, version)` 마다 따로다.
- **서버 이미지 `0.1.23` 이하(롤링 교체 중의 옛 파드 포함)는 `dataset_id` 를 읽지 않고 이름으로 찾는다.** 그 서버에서는 다시 보내기 전에 `ds.update(name=...)` 로 이름을 바꾸지 않는다 — 옛 이름의 본문이 나가 옛 이름의 dataset 이 새로 만들어진다.
- 이미지를 CAS URL 로 넘겨 `flush` 가 CAS 에 `HEAD` 를 보내는 경우도 같은 시간만큼 기다린다.
- `NexusClient.ingest`·`ingest_batch` 는 SDK `0.1.31` 에서 공개 API 에서 빠졌다 — 적재는 `ds.add`·`ds.flush` 로 한다. HTTP 로 `/ingest/batch` 를 직접 부르면 키가 붙지 않으므로 item 마다 `idempotency_key` 를 넣어야 다시 보낼 수 있다(id 로 찾게 하려면 `dataset_id` 도 item 에 넣는다).
- `nx.Dataset(client, cas, dataset_id, name, version)` 으로 직접 만든 핸들도 넘긴 `dataset_id` 를 싣는다. 그 id 가 틀리면 서버 이미지 `0.1.24`+ 에서 적재가 `404` 로 실패한다.

#### GT 파일만 있고 이미지는 이미 CAS에 있을 때

업로드를 이미 마쳤고 로컬에는 GT(JSON)만 남은 경우다. **GT의 `meta.filename`에 그 이미지의
CAS URL이 들어 있다면 이미지와 GT를 따로 짝지을 필요가 없다** — 파일명 규칙이나 확장자를
추정하지 않고 GT가 가리키는 주소를 그대로 쓴다.

```python
import json
from pathlib import Path

ann_dir = Path(r"...\annotations")

samples = []
for p in sorted(ann_dir.glob("*.json")):
    gt = json.loads(p.read_text(encoding="utf-8"))
    samples.append(nx.Sample(
        image=gt["meta"]["filename"],                            # GT 안의 CAS URL을 그대로 쓴다
        annotation=nx.AnnotatedSample.from_dict(gt, GROUP_KINDS),  # 이미 읽었으므로 dict에서 만든다(위반이면 여기서 NexusValidationError)
        # split="train", tags=[...],    # 선택
    ))

ds.add(samples)
results = ds.flush(workers=4)

print("ok:", sum(r.ok for r in results), "/", len(results))
for r in (r for r in results if not r.ok):
    print("  FAIL:", r.error)
```

**GT에 `meta`가 있으면 그 값이 그대로 쓰인다.** SDK는 `meta`가 있는 경우 어떤 필드도
수정하지 않는다. 따라서 GT가 `width`/`height`를 이미 담고 있으면 [`nx.probe`](#nxprobe--업로드-없이-이미지-크기만-채우기)로
크기를 채울 필요가 없다. `meta`가 **없을 때만** SDK가 최소 meta(`format_version`,
`filename`, 그리고 ref에 크기가 있으면 `width`/`height`)를 만들어 넣는다.

주의할 점 둘:

- **`meta`는 통째로 신뢰된다.** `filename`만 있고 `width`/`height`가 없는 부분 meta를 주면
  SDK가 나머지를 채워주지 않는다. 그 샘플은 크기 facet·히스토그램 집계에서 빠지고 그 샘플이 든 CVAT
  편집 세션은 `failed` 가 된다. 크기가 없는 GT라면 [`nx.probe`](#nxprobe--업로드-없이-이미지-크기만-채우기)로
  ref를 채워 `image=`에 넘기거나, 등록 후 `ds.backfill_dims()`로 보정한다.
- **업로드를 건너뛰었으므로 썸네일이 없다.** UI는 원본으로 폴백하므로 동작은 정상이고
  로딩만 무겁다(§3.3 참조).

## 4. 조회와 검색
### 4.1 샘플 조회
```python
samples = ds.list_samples()                        # 이 버전의 샘플 목록
sample = ds.get_sample(samples[0]["sample_id"])     # 샘플 하나의 annotation을 포함한 전체 정보

# 조건에 맞는 샘플들의 annotation을 포함한 전체 정보
everything = ds.samples()                                   # 필터 없음 → 버전 전체 샘플(자동 페이지네이션)
cars = ds.samples(label="car")                              # label이 car인 instance가 있는 샘플(전체)
trucks = ds.samples(group_key="det", label="truck")         # det 그룹 안에서만
just_these = ds.samples(sample_ids=["s1", "s2", "s3"])       # 이 sample_id들만
by_split = ds.samples(split="val", tags=["night"])  
```
`samples(sample_ids=, group_key=, label=, confidence_min=, confidence_max=, track_id=, split=, tags=, exclude_tags=, meta=, include_annotations=True, limit=, after=)` 특정 조건 필터를 추가하여 조건에 맞는 샘플만 조회한다.  `limit`을 지정하지 않으면 커서를 자동으로 순회해 매칭 전체를 모아서 반환한다.  
매칭되는 샘플이 아주 많을 수 있는 대규모 dataset이면 `limit`없이 그냥 부를 경우 전체 데이터를 로드하느라 느려지거나 메모리를 많이 쓸 수 있다. `limit`을 명시하여 필요한 만큼만 가져오는 것을 권장한다. annotation이 필요 없는 대규모 스캔이라면 `include_annotations=False`로 경량 코어 필드만 받는 편이 훨씬 싸다. 이때 행은 읽기 전용 dict 인 `nx.SampleSummary`다(SDK `0.1.25`+). 최상위 키를 고치면 `TypeError`이고, 고칠 사본은 `dict(row)`(안쪽까지는 `copy.deepcopy(dict(row))`)로 만든다. 그룹이 없는 행이라 `AnnotatedSample.from_row`에 넘기면 `TypeError`다 — annotation 을 고치려면 `ds.load_sample(sample_id)`로 다시 받는다.  

**`meta=` 필터는 번들 스키마에 선언되지 않은 키도 받는다.** 선언된 필드는 선언된 타입에 맞는 필터만 받고(어긋나면 400), 선언되지 않은 키는 요청의 필터 종류(`include`·`exclude`·`range`·`ternary`)를 그대로 믿는다 — 그래서 **선언되지 않은 키의 오타는 400이 되지 않는다** — `include`·`range` 는 빈 결과가 되고, `exclude` 와 `ternary` 의 `none` 은 그 키가 없는 샘플을 전부 고르므로 버전 전체가 나온다(일괄 meta 쓰기·일괄 태그에 쓰면 버전 전체가 대상이다)(facet 값 목록·histogram 은 선언에도 그 버전의 관측에도 없는 이름을 400으로 거절한다 — fork 로 물려받은 관측과 legacy 버전의 dataset 전체 관측에 있는 이름은 그 버전에 값이 없어도 통과한다). 값 타입이 어긋난 `range`·`ternary` 는 그 샘플을 고르지 않는다. 관측된 문자열은 날짜처럼 보여도 범위가 아니라 값 목록이다. 다만 **meta 키 이름이 `[A-Za-z0-9_]`를 벗어나면(예: `capture-time`, `카메라`) 그 필드는 필터·facet 대상이 되지 않는다** — 값은 그대로 저장되고 `ds.get_sample()`·`ds.samples()` 응답에도 보이지만 걸러낼 수는 없고 `GET .../schema` 목록에도 나타나지 않으니, 필터로 쓸 키는 영문·숫자·밑줄로 짓는다.  

**`meta=` 필터의 종류**(`exclude` 와 선언 필드의 「값 없음」은 서버 이미지 `0.1.24`+, 그 이하는 400).

```python
ds.samples(meta={"data_source": {"type": "include", "value": ["real", "synthetic"]}})   # 값 목록 중 하나
ds.samples(meta={"camera_rig": {"type": "exclude", "value": ["front"]}})               # 값 목록 중 하나가 아닌 것
ds.samples(meta={"width": {"type": "range", "min": 800, "max": 1920}})                 # 수치·datetime 범위
ds.samples(meta={"width": {"type": "ternary", "none": True}})                          # 선언 필드에 값이 없는 샘플
```

- **`exclude` 는 그 키가 없는 샘플을 남긴다**(값이 JSON `null` 이거나 meta 가 객체가 아닌 샘플도). 그래서 필터로 쓰는 경로(`ds.update_meta`, 필터 스코프 일괄 태그, `set_keypoint_info`)에 걸면 그 키를 아직 채우지 않은 샘플까지 대상이다 — 쓰기 전에 `client.count_samples(..., exact=True)` 로 수를 확인한다.
- `exclude` 의 숫자·불리언은 값으로 비교해 `1` 이 `1`·`1.0` 을 함께 빼고 문자열 `"1"` 은 빼지 않는다. 문자열은 `include` 와 같은 텍스트 비교라 `"1"` 은 숫자 `1` 을 빼지만 `1.0` 은 빼지 않는다. 선언된 필드는 `string`·`enum` 만 `exclude` 를 받고 그 밖(`int`·`float`·`datetime`·`bool` 등)은 400이다.
- 선언 스칼라 필드(`int`·`float`·`string`·`enum`·`datetime`)는 `ternary` 에서 `none` 만 받는다(`true`·`false` 를 켜면 400). 키가 없거나 값이 `null` 이거나 meta 가 객체가 아닌 샘플이 걸리고, **`width` 가 `0` 인 샘플은 걸리지 않는다**(값이 있다 — [`ds.backfill_dims`](#이미-등록된-샘플의-크기-백필--dsbackfill_dims)로 고친다).
- 한 키에 필터는 하나다. 「값이 있으면서 1 이 아님」처럼 둘을 한 키에 겹칠 수는 없다.

직접 페이지 단위로 로드 - `after`로 다음 페이지의 시작점(이전 호출 결과의 마지막 `sample_id`)을 지정:
```python
  cursor = None
  while True:
      page = ds.samples(label="car", limit=500, after=cursor)
      ...
      if len(page) < 500:
          break
      cursor = page[-1]["sample_id"]
```

**인스턴스 단위 조회(`GET /instances`)는 버전을 함께 준다.** `?dataset_version_id=<버전 id>`를 주면 그 버전에서 보이는 인스턴스
(그룹마다 그 버전의 수정본 또는 공유 원본)가 오고, 주지 않으면 저장된 행 그대로다 — 다른 버전의 수정본과 공유 원본이 섞여 오고
「이 버전에서 비웠다」는 기록은 나타나지 않으므로 행의 `dataset_version_id`로 버전의 결과를 재구성할 수 없다. 샘플 단위 조회
(`ds.samples()`·`get_annotation()`·`to_df()`)는 늘 그 버전에서 보이는 결과다.

```python
client = nx.connect()
version_id = client.get_version(ds.dataset_id, ds.version)["dataset_version_id"]
client._get("/instances", params={"sample_id": sample_id, "dataset_version_id": version_id}).json()
```

### 4.2 태그 제외 필터, 결과 개수, 필터 스코프 일괄 태그

세 기능은 **같은 필터 객체**를 쓴다. 화면이나 스크립트가 필터를 하나만 들고 있으면 그대로 세 곳에 보낼 수 있다.

**태그 제외** — `exclude_tags`에 적은 태그를 하나라도 가진 샘플을 뺀다. `tags`(포함)와 함께 주면 AND다. 태그가 하나도 없는 샘플은 제외되지 않는다.

```python
ds.samples(tags=["train"], exclude_tags=["blurry"])   # train 이면서 blurry 가 아닌 것
ds.fork("v1", tags=["train"], exclude_tags=["blurry"])
```

**결과 개수** — 필터에 걸리는 샘플 수를 센다(`client.count_samples()`). 아래 예제의 `client`는 `nx.connect()`가 돌려주는 클라이언트다.

```python
client = nx.connect()
count, exact = client.count_samples(ds.dataset_id, ds.version, {"tags": ["train"]})
print(count, exact)    # 1204 True
```

기본은 10,000에서 세기를 멈추고 `exact: false`를 돌려준다 — 그때 실제 개수는 `count` **이상**이므로 화면에는 "10,000+"로 적으면 된다. 정확한 값이 필요하면 `exact=True`를 준다(비용이 결과 크기에 비례하므로 필요한 곳에만 쓴다).

**필터 스코프 일괄 태그** — 필터에 걸리는 **전부**의 태그를 한 번에 고친다. `client.add_tags_bulk(sample_ids, tags, dataset_id=ds.dataset_id, version=ds.version)`이 넘긴 id만 다루는 것과 다르고, 둘 다 남는다. `add_tags_bulk`·`remove_tags_bulk`는 `dataset_id`·`version`을 주어야 버전 경로(`.../samples/tags/items`)로 간다 — 주지 않으면 버전 없는 옛 경로라 서버 `0.1.37` 이상에서 `410`이다. 버전 경로는 전부 또는 없음이라, 이 버전에 없거나 삭제된 샘플이 하나라도 있으면 `400`(`code == "meta_write_rejected"`)이고 아무것도 쓰지 않는다.

```python
from urllib.parse import quote
r = client._post(f"/datasets/{ds.dataset_id}/versions/{quote(ds.version, safe='')}/samples/tags",
                 json={"tags": ["reviewed"],
                       "filter": {"tags": ["train"], "include_annotations": False}})
print(r.json())    # {"updated": 1204}
```

- **대상이 10,000건을 넘으면 `?confirm=<건수>`가 필수다.** 없으면 `409`이고, 값이 실제와 다르면 역시 `409`이며 **아무것도 바뀌지 않는다.** `409` 본문의 건수는 구조화된 필드가 아니라 메시지 문장 안에 있으므로, 파싱하지 말고 위 개수 조회를 다시 부르는 편이 안전하다.
- **그 버전에만 반영된다.** 다른 버전도 담은 샘플은 이 버전의 사본에 쓰고, 다른 버전의 태그는 바뀌지 않는다.
- sealed 버전은 `409`, 준비 중·실패 버전은 `409`(`version_preparing`), 없는 버전은 `404`다.
- 잠근 뒤 이 버전에서 빠진 대상이 있으면 `400`(`code == "meta_write_rejected"`, `rejected`의 사유 `not_found`)이고 아무것도 쓰지 않는다. 다시 부르면 된다.
- 응답은 필터에 걸린 수(`updated`)만 준다 — 이미 그 태그를 가졌거나(붙일 때) 없는(뗄 때) 샘플도 센다. 대상이 수십만이면 샘플 목록 응답이 수백 MB가 되기 때문이다.
- **`DELETE`로 떼면 원래부터 그 태그를 갖고 있던 샘플에서도 지워진다** — 이번에 붙은 것과 구분하지 않는다. 일괄 부여는 새 태그 이름으로 하면 되돌리기가 안전하다.

### 4.3 태그 후보 목록

4.2의 `exclude_tags`를 화면에 붙이려면 **어떤 태그가 있는지** 먼저 알아야 한다. `id`·`label` 후보와 같은 facet 경로에 `field=tags`로 받는다.

```python
client.facet_values(ds.dataset_id, ds.version, "tags")
# {"kind": "enum", "field": "tags", "values": ["blurry", "night", "train"], "truncated": false}

# 타입어헤드 — 대소문자를 구분하지 않는 부분일치(q 는 SDK 인자가 없어 저수준으로 부른다)
client._get(f"/datasets/{ds.dataset_id}/versions/{quote(ds.version, safe='')}/facets",   # quote 는 urllib.parse
            params={"field": "tags", "q": "trai"})
```

- **그 버전에 실제로 붙어 있는 태그만** 나온다. 삭제된 샘플의 태그는 빠지고, 다른 dataset·다른 버전의 태그는 섞이지 않는다.
- 값은 **500개에서 잘리고** 그때 `truncated`가 `true`다. 그 이상이면 `q`로 좁혀 받는다.
- `label` 후보와 달리 관측 사이드 테이블이 없어 **매 호출이 그 버전의 샘플을 훑는다.** 자동완성처럼 자주 부르는 자리라면 `q`를 함께 보낸다.
- 여기서 받은 값을 4.2의 `tags=`/`exclude_tags=`에 그대로 넣으면 된다.

### 4.4 필터 옵션별 개수

4.3의 후보 목록에 **지금 걸린 필터를 반영한 개수**를 붙인다. `Car (8,500)`의 그 숫자다.

```python
client.facet_counts(ds.dataset_id, ds.version, "det_gt.label", {"tags": ["train"]})
# {"field":"det_gt.label","computed":true,"truncated":false,
#  "counts":[{"value":"car","count":8500},{"value":"pedestrian","count":3120}]}
```

- **단위는 샘플이다.** `Car (8,500)`은 박스 8,500개가 아니라 Car가 든 8,500**장**이다 — 누르면 나올 결과 수를 예고하는 숫자이기 때문이다. 같은 자리의 `GET .../histogram`은 인스턴스 수를 주고 필터도 받지 않으므로 **두 숫자가 다른 것이 정상이다.**
- **그 필드 자신의 필터만 뺀다.** `label=car`를 고른 채 label 목록을 펴면 car 말고 전부 0이 되어 목록이 쓸모없어지기 때문이다. 다른 필드의 필터는 반영한다.
- **`computed: false`를 「0건」으로 그리면 안 된다.** 제한 안에 못 셌다는 뜻이라 숫자 없이 목록만 그린다. `true`일 때만 목록에 없는 값이 0건이다. 기본 모드(사이드바)는 서버 이미지 `0.1.42`+ 에서 파드당 자리 넷을 따로 쓰고, 자리를 300 ms 안에 못 얻거나 그 커넥션을 못 얻거나 문장 하나가 3초를 넘기면 오류가 아니라 `computed: false` 다 — 3초는 집계 문장만이 아니라 그 앞에서 다른 필드의 annotation 필터에 걸린 샘플을 고르는 문장에도 걸리므로, 큰 버전에서 annotation 필터를 건 채 펴면 `computed: false` 가 늘 수 있다. 그 전 판은 앞 단계와 커넥션 대기(최대 30초)가 한도 밖이라 늦게라도 숫자가 왔다.
- 개수가 붙는 field는 다섯이다 — `tags`·`meta.<enum|bool|string>`·`group_key`·`<group>.label`·`<group>.component.type`. 나머지는 400이다(range·datetime은 histogram이 이미 분포를 준다).
- 목록(`GET .../facets`)과 나뉘어 있으므로 사이드바는 개수를 기다리지 않는다.
- 값 종류는 **500**에서 잘리고 그때 `truncated: true`다(개수가 큰 쪽이 남는다).
- **`?exact=true`는 전수 모드다**(서버 이미지 `0.1.24`+). 값 종류 100,000개·50초까지 센다. 기본 모드와 같이 값 종류를 넘으면 `truncated: true`, 시간을 넘기면 `computed: false`다. 서버 이미지 `0.1.42`+ 에서는 explorer 와 같은 무거운 읽기 자리를 쓰므로 자리가 차면 `429`(`read_busy`)다. 요청 하나가 DB 커넥션을 그 시간 동안 쥐므로 화면에서 부르거나 여러 필드를 동시에 부르지 않는다. 숫자 meta 필드는 `exact`여도 400이다. 파일명처럼 값이 긴 고유 필드를 세면 응답이 수 MB 이상이 된다. SDK는 `ds.count_values()`([4.8](#48-fiftyone-식-조회와-집계))와 `client.facet_counts(..., exact=True)`가 이 모드를 쓴다.

### 4.5 임의 위치로 건너뛰기 — `offset`

화면 하단 위치 바를 임의 지점으로 끌 때 쓴다. `.../samples/explorer` 바디에 `offset`(앞 N개 건너뛰기)을 넣는다. 총 개수는 `.../samples/explorer/count`다.

정렬이 `sample_id` 하나뿐이고 그 값이 시간순 UUID 기본키라 **같은 필터·같은 `offset`은 언제나 같은 자리**를 가리킨다.

- `offset`과 `cursor`를 함께 주면 **400**이다. 한쪽을 조용히 무시하면 화면이 엉뚱한 자리를 가리키는데 증상만으로는 어느 쪽이 무시됐는지 알 수 없다.
- **깊은 `offset`은 비싸다** — 건너뛸 행을 DB가 세어 나간다. 위치로 점프한 뒤의 연속 스크롤은 `cursor`로 이어간다.
- **`fields`(projection, 서버 이미지 `0.1.26`+) 모드에서는 `offset += limit` 으로 페이지를 넘기지 않는다.** 값이 긴 필드는 서버가 페이지를 `limit` 보다 짧게 자르므로 잘린 행을 건너뛴다 — 다음 페이지는 마지막 `sample_id` 를 `cursor` 로 잇고, 응답 헤더 `X-Nexus-Page-End: 1` 이 마지막 페이지다.

### 4.6 데이터셋 목록 조회
```python
nx.list_datasets()                              # 전체 목록
nx.list_datasets(q="incabin")                    # name/description/tags 통합 검색(부분일치)
nx.list_datasets(tags=["person-detection"])      # 태그로 필터(하나라도 포함)
nx.list_datasets(favorite=True)                  # 내 즐겨찾기만
nx.list_datasets(sort="name", order="asc")       # 정렬
nx.list_datasets(name_exact="my-dataset")        # 이름 정확히 일치(대소문자 구분, 서버 이미지 0.1.26+ — 그 전 서버는 무시)
```
- `q`는 `name/description/tags` 중 하나라도 부분일치하는 데이터셋을 반환한다. `name=/description=`은 개별 필드 검색
- 즐겨찾기는 `ds.favorite() / ds.unfavorite()`(멱등)로 켜고 끄고, favorite=True로 목록을 필터링한다.
- 서버는 한 응답에 기본 100개까지만 싣는다. `nx.list_datasets()`는 커서를 자동으로 순회해 전체를 모은다. 한 페이지만 받으려면 `limit=`을 준다(그때는 자동 순회하지 않는다).
- 담당자로 좁히려면 `nx.list_datasets(mine=True)`(내가 담당), `unowned=True`(담당자 없음). 둘 다 **기본 뷰용 필터이지 권한이 아니다** — 걸지 않으면 전부 보인다. 함께 주면 400이다.
- `GET /datasets/{id}/versions`와 `.../subsets`에도 같은 상한이 있고, SDK의 `client.list_versions()`·`client.list_subsets()`도 같은 방식으로 자동 순회한다.
- **다음 페이지는 마지막 행의 id(`cursor`)와 그 행의 정렬 값(`cursor_value`)으로 잇는다**(서버 이미지 `0.1.40`+, SDK `0.1.31`+). 정렬 값은 dataset 이 `sort="name"`이면 `name`, 아니면 `created_at`, 버전은 `created_at`, subset 은 `updated_at`이고 응답에 실린 문자열 그대로다. 값을 함께 주면 순회 도중 커서 행이 지워지거나 이름순에서 이름이 바뀌어도 건너뛰지 않는다. 자동 순회는 이 값을 알아서 보낸다.
- `cursor` 없이 `cursor_value`만 주면 `400` 이고, 빈 `cursor_value` 는 값이 없는 것으로 본다.
- 값 없이 `cursor`만 주었는데 그 행이 지워졌으면 `400` `code: "cursor_not_found"`(`NexusError`)다 — 처음부터 다시 받거나 그 행의 정렬 값을 함께 준다. `limit`으로 한 페이지씩 직접 이어 받을 때는 `nx.list_datasets(..., cursor=, cursor_value=)`·`client.list_datasets(..., cursor=, cursor_value=)`·`client.list_versions(dataset_id, limit=, cursor=, cursor_value=)`·`client.list_subsets(dataset_id, version, limit=, cursor=, cursor_value=)`를 쓴다. `limit`만큼 돌아오면 이어 받을 `cursor`·`cursor_value`가 `RuntimeWarning` 문구에 함께 나온다.

### 4.7 즐겨찾기 그룹

즐겨찾기(`ds.favorite()` / `ds.unfavorite()`)는 그룹(폴더)과 순서를 가진다. 전부 유저 스코프이고 SDK 메서드는 아직 없다.

```
POST   /api/v1/datasets/favorites/groups              {"name": "촬영-2026"}
GET    /api/v1/datasets/favorites/groups              사이드바 트리 전체
PATCH  /api/v1/datasets/favorites/groups/{group_id}   {"name": "..."}
DELETE /api/v1/datasets/favorites/groups/{group_id}
PUT    /api/v1/datasets/favorites/layout              그룹 순서·소속·그룹 내 순서
```

`GET /datasets` 응답에 `favorite_group_id`와 `favorite_position`이 함께 온다(즐겨찾기가 아니면 둘 다 `null`).

**`created_by_kind`도 함께 온다.** 만든 계정이 사람인지 로봇인지를 `human` / `robot`으로 주고, 만든 사람 기록이 없으면 `null`이다. 목록(`GET /datasets`)·단건(`GET /datasets/{dataset_id}`)·생성(`POST /datasets`)·수정(`PATCH /datasets/{dataset_id}`)·태그 추가·태그 삭제 응답 여섯에 모두 실린다.

`created_by`는 계정 ID(정수)뿐이고 그것을 이름으로 푸는 경로는 관리자 전용(`GET /api/v1/admin/users`)이라, 일반 사용자에게는 이 필드가 「누가 만들었나」에 답할 수 있는 유일한 값이다. **이름과 이메일은 주지 않는다** — 종만 준다. `null`의 뜻은 하나이고(만든 사람 기록 없음), `datasets.created_by`가 계정 삭제 시 `NULL`이 되므로 값이 있으면 종은 항상 풀린다.

- **레이아웃은 한 요청이 셋을 다 정한다.** 배열 순서가 곧 순서다. 멱등이라 두 탭이 각각 옮겨도 마지막 쓰기가 정해진다.
- **전체를 보내야 한다.** 즐겨찾기한 dataset이 하나라도 빠지거나 중복되면 400이고 본문에 그 목록이 담긴다. 다른 탭이 그 사이 즐겨찾기를 추가했으면 400을 받고 다시 받아 보내면 된다.
- 그룹을 지우면 안의 즐겨찾기는 **미분류로 빠진다**(사라지지 않는다). 새 즐겨찾기는 미분류 맨 뒤에 붙는다.
- 남의 `group_id`를 본문에 적으면 400, 남의 그룹을 직접 조작하면 404다.

### 4.8 FiftyOne 식 조회와 집계

FiftyOne과 비슷한 이름의 조회·집계 메서드가 있다(SDK `0.1.21`+). 필드는 서버와 같은 경로 문법이다 — meta는 `"meta.<키>"`, 샘플 속성은 `"tags"`·`"split"`·`"sample_id"`. FiftyOne의 `values("x")`는 `values("meta.x")`로 옮긴다.

```python
if not nx.dataset_exists("my-dataset"):          # 이름이 정확히 같은 dataset이 있으면 True
    ...
ds = nx.Dataset.load_or_create("my-dataset", "v1")

print(ds.name, len(ds))                          # len은 이 버전의 정확한 샘플 수, bool(ds)는 항상 True
for s in ds.iter_samples(split="train"):         # AnnotatedSample — annotation 전부 포함
    s.meta["reviewed"] = True
    s.tags.append("checked")
    s.save()                                     # 바뀐 그룹·meta 키·태그만 저장
ds.values("meta.weather")                        # 샘플마다 값 하나(sample_id 내림차순), 키가 없으면 None
ds.distinct("meta.weather", split="val")         # 정렬된 고유 값
ds.count_values("det.label")                     # {값: 샘플 수}
ds.count_sample_tags()                           # count_values("tags")와 같다
ds.get_field_schema()                            # {"meta.width": "int", ...}
for s in ds.shuffle(seed=0, split="train"):      # 섞은 순서의 AnnotatedSample
    ...
```

- **필터**는 `ds.samples()`와 같은 키워드(`split`·`tags`·`exclude_tags`·`meta`·`group_key`·`label`·`confidence_min`/`max`·`track_id`·`sample_ids`)이고 `include_annotations`는 받지 않는다 — annotation 없이 만든 샘플에 그룹을 넣고 저장하면 서버의 그 그룹이 통째로 교체되기 때문이다(가벼운 순회는 `values()`나 `ds.samples(include_annotations=False)`). 모르는 필터 키워드와 `include_annotations`는 `TypeError`다.
- **`iter_samples(page_size=1000)`** 은 `page_size`(1~1000)만큼씩 서버에 묻는 제너레이터이고 순서는 `sample_id` 내림차순이다. 제너레이터라서 인자 오류는 호출할 때가 아니라 첫 샘플을 꺼낼 때 난다. 받은 샘플의 `save()`는 [5.2](#52-객체-api-부분-저장)의 부분 저장이다.
- **`AnnotatedSample.tags`·`.split`** — `iter_samples`·`shuffle`·`ds.load_sample()`로 받은 샘플은 태그(고칠 수 있는 리스트)와 split(읽기 전용)을 든다. `save()`는 바뀐 그룹·meta를 저장한 뒤 더해진 태그를 붙이고 빠진 태그를 뗀다(순서만 바뀐 것은 변경이 아니다). 태그는 이 핸들의 버전에만 저장된다. 태그를 모두 떼려면 `s.tags = []`로 둔다(`None`은 `NexusValidationError`). 핸들의 버전이 sealed인데 태그를 바꿨으면 아무것도 보내지 않고 `NexusError(409)`다. 두 저장은 한 트랜잭션이 아니어서 태그 단계가 실패하면 meta·그룹은 이미 저장된 상태이고, 다시 `save()`하면 태그만 보낸다.
- **meta·태그·split 은 버전마다 따로다.** 한 버전에서 고친 값은 그 버전에만 남고, 같은 샘플을 담은 다른 버전(sealed 포함)의 조회는 바뀌지 않는다. sealed 버전은 쓰기가 모두 `409`이므로 API 조회(`get_sample`·explorer·`samples()`·`iter_samples()`)의 값도 바뀌지 않는다 — 다만 서버를 올리기 전에 고친 값은 이미 반영돼 있어 seal 시점 값과 다를 수 있다. 버전 없는 조회(`GET /samples/{id}`)는 버전과 무관한 샘플 행의 값이다. seal 때의 값은 두 곳에 남는다 — meta 는 annotation 스냅샷(`to_df()` 가 읽는 것)에, 태그·split 은 메인 manifest(`GET .../manifest` 의 `main_manifest`, 서버 이미지 `0.1.29`+)에 샘플별로. `to_df(sample_fields=True)`(SDK `0.1.25`+)는 `tags`·`split` 열을 더한다 — sealed 버전은 메인 manifest 의 **seal 시점 값**이고(서버 이미지 `0.1.29`+, CAS 키에 `manifests/` 읽기 권한 필요, `chunksize`여도 manifest 를 통째로 받는다), draft 는 그 버전의 지금 값이다. manifest 의 해시가 seal 기록과 다르면 열을 `None`으로 두고 `RuntimeWarning`을 낸다. 기본(`False`)에는 이 열이 없다.
- **`len(ds)`는 핸들이 값을 기억한다**(SDK `0.1.22`+). sealed 버전은 서버가 seal 때 저장한 수(`sample_count`, [7.3](#73-sealed-버전))를 읽고 — `Dataset.open`으로 열었거나 `seal()` 직후면 요청 없이 끝난다 — draft 버전은 한 번 세고 기억한다. 이 핸들의 `flush`·`link_samples`·`unlink_samples`·`import_samples`·`seal`·`delete`·`refresh` 뒤에는 버리고 다시 센다. **핸들 밖의 변경**(다른 프로세스·다른 핸들·웹 화면·REST)은 `ds.refresh()` 전까지 반영되지 않는다. 버전이 지워졌으면 `NexusError(404)`다. 서버 이미지 `0.1.23` 이하에서는 sealed 버전도 한 번 세고 기억한다.
- **`values(field, **필터)`** — `field`는 `"meta.<키>"`·`"tags"`·`"split"`·`"sample_id"`만 받고 그 밖은 `ValueError`다. `"tags"`의 값은 리스트다.
- **`distinct(field, *, fast=False, **필터)`** — `None`은 빼고 배열 값은 원소를 펼친다. 객체 값이 있으면 `ValueError`, 값이 없는 키는 `[]`다. 숫자는 숫자 순서로 정렬되고 `1`과 `1.0`은 하나다. 기본은 걸린 샘플을 훑어 원래 타입으로 돌려주므로 처리 시간이 샘플 수에 비례한다(`values()`와 같은 읽기). `fast=True`는 필터 없는 `"meta.<키>"`에서 서버 histogram 을 쓰고, 스칼라 타입이 둘 이상 섞인 필드는 값을 모두 문자열(`"3"`·`"true"`)로 준다.
- **`count_values(field)`** — 단위는 인스턴스가 아니라 샘플이다. `field`는 `"tags"`·`"meta.<문자열·불리언 키>"`·`"group_key"`·`"<그룹>.label"`·`"<그룹>.component.type"`이고 그 밖(숫자 meta 키 포함)은 서버가 `400`이다. 키는 서버가 준 문자열이다(불리언은 `"true"`/`"false"`). 필터는 받지 않는다. 서버의 전수 모드([4.4](#44-필터-옵션별-개수))로 세어 값 종류 100,000개·50초까지 보고(서버 이미지 `0.1.23` 이하는 500개·3초), 값 종류가 상한을 넘으면 `RuntimeWarning`과 함께 개수가 큰 쪽만 오고, 제한 시간을 넘으면 0건으로 돌려주지 않고 `NexusError`다. 요청 하나가 서버의 DB 커넥션을 그 시간 동안 쥐므로 여러 필드를 동시에 부르지 않는다. 응답을 못 받으면(읽기 타임아웃·프록시 `504`) 다시 보내지 않는다 — 서버에서 아직 세고 있을 수 있어서다.
- **`shuffle(seed=None, page_size=1000, **필터)`** — 같은 `seed`와 같은 데이터면 같은 순서다. `sample_id`를 먼저 모아 섞은 뒤 `page_size`개씩 본문을 받으므로 id 목록은 메모리에 둔다. 도중에 지워진 샘플은 건너뛴다.
- **`sort_by(field, reverse=False, *, page_size=1000, **필터)`**(SDK `0.1.25`+) — 걸린 샘플을 `field` 값 순서로 `AnnotatedSample`로 낸다. 서버 정렬이 아니라 `(sample_id, 값)`을 먼저 모아 클라이언트에서 정렬하므로 id·값 목록은 메모리에 둔다. `field`는 `"meta.<키>"`·`"split"`·`"sample_id"`이고 `"tags"`는 `ValueError`다. 값이 없거나 `None`이면 `reverse`와 무관하게 맨 뒤이고, 같은 값끼리는 `sample_id` 오름차순이다. 값 종류가 섞이거나 배열·객체 값이 있으면 본문을 받기 전에 `ValueError`다.
- **`get_field_schema()`** → `{"meta.<키>": 타입}`. 그 버전에서 관측된 키를 담는다(`GET .../schema`). fork 로 만든 버전은 부모의 관측을 물려받고, 서버를 올리기 전에 있던 버전(`schema_state: "legacy"`)은 dataset 전체의 관측을 그대로 보여 주므로, 다른 버전에만 있는 키도 나올 수 있다. 서버를 올린 뒤 seal 한 버전은 seal 시점 데이터의 정확한 집합이 된다. 올리기 전에 이미 sealed 였던 버전과 fork 로 물려받은 관측은 아래 재계산으로 맞춘다. 그런 버전의 관측을 그 버전의 데이터로 맞추려면 `ds.recompute_schema()`(SDK `0.1.29`+, `editor` 이상, REST `POST /datasets/{id}/versions/{v}/schema/recompute` — `202`, 진행은 `GET /api/v1/schema-jobs/{job_id}`)를 부른다. 기본은 끝날 때까지(최대 `wait=600` 초) 기다려 끝난 작업을 돌려주고, 끝나면 `/schema` 의 `schema_state` 가 `exact`·`computed_at` 이 그 시각이다. 재계산 뒤의 쓰기는 관측을 더하기만 하므로 그 뒤 지운 키는 다음 재계산이나 seal 까지 남는다(`schema_state` 는 `exact` 그대로). 타입은 아래 값이다(서버 이미지 `0.1.24`+ — 그 이하는 관측만 된 숫자 필드가 늘 `float`이고 배열·객체만 가진 필드가 빠진다).

| 값 | 의미 |
|---|---|
| `int` | 정수만 관측된 숫자 필드, 또는 선언 `int` |
| `float` | 실수가 한 번이라도 관측된 숫자 필드(정수가 섞여도, 한 번 `float`가 되면 계속 `float`), 또는 선언 `float` |
| `string`·`enum` | 문자열 |
| `bool` | 불리언 |
| `datetime` | 선언 필드만(관측된 문자열은 날짜처럼 보여도 승격하지 않는다) |
| `list`·선언 `list<…>` | 배열(원소 타입은 주지 않는다) |
| `object`·선언 `object`·`dict<…>` | 객체 |
| `any` | 배열과 객체가 섞였다 |

  앞의 다섯은 facet·필터가 되는 필드(서버 `GET .../schema`의 `meta_schema.fields`)이고, 뒤의 셋은 facet이 될 수 없는 필드(`meta_schema.other_fields`)다.
- **`ds.name`·`ds.refresh()`** — `ds.name`은 핸들이 아는 dataset 이름이다. 다른 곳에서 이름이 바뀌었으면 `ds.refresh()`가 `dataset_id`로 다시 읽어 갱신하고 핸들을 돌려준다(없으면 `NexusError(404)`).
- **dataset 태그** — `ds.tags`는 부를 때마다 서버에서 읽는 **튜플**이라 `ds.tags.append(t)`는 `AttributeError`다. `ds.add_tag("a", "b")`·`ds.remove_tag("wip")`는 갱신된 태그 튜플을 돌려주고, 인자가 없거나 리스트 하나를 넘기면(`add_tag(["a", "b"])`) 요청 전에 `ValueError`다 — 리스트는 `add_tag(*리스트)`로 넘긴다. 샘플 태그(`s.tags`)와는 다르다.

## 5. annotation 편집
### 5.1 annotation 모양과 서버의 쓰기 규칙

**SDK `0.1.31` 부터 annotation 쓰기는 객체(`AnnotatedSample`)로만 한다.** dict 를 받던 쓰기는 공개 API 에서 빠졌고, 빠진 메서드는 `AttributeError`, dict 대입은 `TypeError` 다.

| 빠진 것 | 대신 쓰는 것 |
|---|---|
| `ds.save_annotation`·`ds.merge_annotation`·`ds.patch_annotations` | `s = ds.load_sample(sample_id)` → 고침 → `s.save()`([5.2](#52-객체-api-부분-저장)) |
| `client.ingest`·`client.ingest_batch` | `ds.add`·`ds.flush`([3.4](#34-샘플-생성과-등록)) |
| `client.patch_annotations`·`client.merge_sample_annotations` | `ds.load_sample` → `s.save()` |
| `nx.Sample(annotation=<dict·로컬 경로·URL>)` | `nx.AnnotatedSample.from_dict(d, group_kinds)`·`nx.AnnotatedSample.from_file(path, group_kinds)` |
| `s.merge(<dict>)` | `s.merge(<AnnotatedSample>)` |
| 그룹 자리에 dict·행 dict 목록·`RawGroup` 대입, `s["meta"] = <dict>` | 그룹 객체의 `add`·`remove`·`replace`, `s["meta"] = nx.Meta({...})` |

읽기는 그대로다. `ds.get_annotation(sample_id)`는 이 버전의 annotation 을 코어 필드 없이 dict(`{"meta": ..., "<그룹>": [...]}`, 읽기 전용)로 준다 — 고쳐 저장하려면 `ds.load_sample()`로 받거나 그 dict 를 `nx.AnnotatedSample.from_dict(d, group_kinds)`로 바꾼다.

**annotation JSON의 모양.** 한 샘플의 annotation은 `meta`와 그룹들로 된 객체 하나다.

```json
{
  "meta": {"filename": "https://.../img1.png", "width": 1920, "height": 1080},
  "seatbelt_gt": [
    {"id": "a1", "label": "person", "track_id": 3, "occluded": true,
     "bounding_box": {"type": "bounding_box", "rect": [0.1, 0.2, 0.3, 0.4]},
     "keypoint_2d":  {"type": "keypoint_2d", "num_keypoints": 2,
                      "x": [0.1, 0.2], "y": [0.3, 0.4], "visibility": [2, 1]}}
  ],
  "SBD_HumanBbox_Detections": [
    {"id": "d1", "label": "person", "confidence": 0.98,
     "bounding_box": {"type": "bounding_box", "rect": [0.1, 0.2, 0.3, 0.4]}}
  ]
}
```

- `meta`가 아닌 top-level 키가 **그룹**이고, 그룹 값은 행(인스턴스)의 배열이다.
- 행 안에서 `id`·`label`·`track_id`·`confidence`는 인스턴스 공통 키다. **`type` 문자열이 있는 객체 값이 component**이고 그 키 이름이 component 이름이다(보통 `type`과 같지만 달라도 된다). 그 밖의 값(위의 `occluded`, `type` 없는 객체 등)은 `inst.extras`에 담겨 검사하지 않고 그대로 보존된다(SDK `0.1.25`+). 단 `type` 이 없는데 키 이름이 component 타입 이름(`bounding_box` 등)인 객체와 `type` 이 문자열이 아닌 객체는 쓰기에서 거절된다(아래 「서버의 검사」).

**서버의 쓰기 규칙.** `s.save()`가 보내는 부분 저장(`PATCH .../samples/{sample_id}/annotations`)과 HTTP 로 직접 보내는 통째 교체(`PUT`, 같은 경로)에 함께 적용된다.

- draft 버전에서만 가능(sealed면 `409`). 보낸 그룹은 그 그룹 전체를 교체하고, `PATCH`는 보내지 않은 그룹을 그대로 둔다. `PUT`은 샘플 전체 교체라 빠진 그룹이 지워진다 — 다만 그룹 키를 하나도 보내지 않으면(`meta`만, 또는 `{}`) 인스턴스를 건드리지 않는다.
- **보낸 그룹이 전부 비어도 저장된다**(`200`, 서버 이미지 `0.1.29`+). 그 버전에서 그 그룹이 빈 상태로 남고, 공유 원본(적재한 GT)이 다른 버전에 있어도 이 버전에서 되살아나지 않는다. **`meta` 밖의 최상위 키는 값이 배열이 아니어도 그룹 키로 본다.** 그래서 배열이 아닌 키(예: `{"det": {"label": "car"}}`)가 있으면 요청 전체가 `400` 이고 아무것도 쓰지 않는다(서버 이미지 `0.1.30`+). split 은 적재 뒤 바꾸는 API 가 없고, 태그는 태그 경로([4.2](#42-태그-제외-필터-결과-개수-필터-스코프-일괄-태그)·[4.8](#48-fiftyone-식-조회와-집계)의 `s.tags`)로 바꾼다.
- **공통 필드의 형식이 어긋난 원소는 요청 전체 `400` 이다**(서버 이미지 `0.1.30`+): 객체가 아닌 원소, 문자열 `label` 이 없는 원소, 공통 필드의 형식이 틀린 원소(`id` 는 문자열, `track_id` 는 32 비트 부호 있는 정수 — `3.0`·`"3"` 도 거절, `confidence` 는 32 비트 실수로 나타낼 수 있는 수, `null` 은 값 없음으로 받는다). 이 사유만 있는 `400` 은 code 가 없고 문구는 첫 위반 하나(그룹 키 사전순)와 그 위치다(`group 'det'[2] field 'track_id' must be an integer or null`). COCO 처럼 정수 `id` 를 쓰는 데이터는 문자열로 바꾼다. SDK 는 같은 규칙을 보내기 전에 검사하고, 서버의 이 `400` 도 `NexusValidationError`(`NexusError`의 하위, `status_code=400`)로 낸다.
- **서버의 검사 — `annotation_invalid`**(서버 이미지 `0.1.40`+). annotation 쓰기와 적재는 component·그룹 규칙을 SDK 와 같은 규칙으로 검사한다([5.2](#52-객체-api-부분-저장)의 「검증」). 위반이면 아무것도 쓰지 않고 `400` `{"error", "code": "annotation_invalid", "errors": [{"path", "reason", "message"}]}`이다. `errors` 는 앞 100 개이고 넘치면 전체 수가 `errors_total` 에 실린다. `path` 는 `<그룹>[<행 번호>].<component 키>.<필드>`(component 전체의 사유는 `.<필드>` 없음, 공통 필드는 `<그룹>[<행 번호>].<필드>`, 그룹 규칙은 `duplicate_id` 가 `<그룹>[<행 번호>].id`·`container_component_count` 가 `<그룹>[<행 번호>]`·`container_mixed_types` 가 `<그룹>`)이고 행 번호는 보낸 배열의 번호다. 서버는 유한하지 않은 수를 `field_type` 으로 낸다. component·그룹 위반과 함께 있으면 첫 공통 필드 사유 하나가 `reason: "common_field"` 로 `errors` 맨 앞에 실린다. SDK 는 이것을 `NexusValidationError`로 올리고 `e.errors` 에 서버 목록을 `Issue(path, reason, message)`로 싣는다.
- **서버는 그 요청이 새로 넣거나 바꾼 것만 거절한다.** 같은 그룹의 지금 행과 공통 필드·component·추가 필드가 모두 같은 행은 검사하지 않고, 비어 있지 않은 `id` 가 같은 저장 행이 그 그룹에 하나뿐이면 그 행의 같은 키에 같은 값인 component 는 검사하지 않는다(수는 값으로 비교해 `2` 와 `2.0` 이 같다). 그래서 이미 저장된 틀린 값은 그대로 다시 보내도 통과한다. 그룹 규칙(id 중복·container)도 위반에 바뀐 행이 끼어 있을 때만 거절한다 — 단 이미 타입이 섞인 `container` 그룹은 어느 행이든 바꾸면 `container_mixed_types` 다. SDK 는 이보다 엄격해 보내는 그룹 전체를 검사한다([5.2](#52-객체-api-부분-저장)의 「이미 저장된 틀린 데이터」).
- **한 버전 안에서 한 그룹의 컴포넌트 이름은 한 타입이다.** 그 버전에서 직접 관측한 이름을 다른 타입으로 보내거나 한 요청 안에서 한 이름에 두 타입을 쓰면 `400`(code 없음, `NexusValidationError`)이고 아무것도 쓰지 않는다. `annotation_invalid` 와는 다른 검사이고 그 뒤에 돈다(둘 다 걸리면 `annotation_invalid`). fork 부모나 서버를 올리기 전의 dataset 관측에서 물려받은 타입과 다를 때는 경고만 하고 쓴다. 검사는 그 요청에서 바뀐 그룹에만 하므로 손대지 않은 그룹은 통과하지만, 이미 두 타입이 섞인 그룹은 한 인스턴스만 고쳐도 `400` 이다 — 관측과 무관하게 그 요청 안에 두 타입이 있기 때문이다. 그 그룹을 한 타입으로 맞춰(어긋난 인스턴스의 컴포넌트를 바꾸거나 다른 이름을 쓴다) 한 번에 저장한다. 맞추는 타입이 그 버전의 직접 관측과 다르면 먼저 그 관측을 지운다(`ds.delete_schema_items("components", [{"group": "det", "name": "bbox"}])`, SDK `0.1.29`+, draft 만, `editor` 이상, REST `DELETE /datasets/{id}/versions/{v}/schema/components` 본문 `{"items": [{"group", "name"}]}`). 버전이 다르면 타입이 달라도 된다.
- **바뀐 그룹만 실제로 쓴다.** 서버가 보낸 그룹을 지금 값과 비교해 같은 그룹은 쓰지 않으므로 그 그룹의 인스턴스 id(`instance_id`)가 바뀌지 않는다(서버 이미지 `0.1.29`+). `PUT` 에서 보내지 않은 그룹은 비우는 것으로 보므로 바뀐 그룹이 된다.
- **이 샘플을 링크한 버전이 이 draft 하나뿐이고 이 버전에 그 샘플의 기록(버전 전용 annotation·meta/태그/split 사본)이 아직 없으면 적재 원본을 고친다.** annotation 과 meta·태그·split 이 같은 규칙이다. 다른 버전이 없으면 버전 전용 사본을 만들지 않고 공유 원본을 바로 고치므로(annotation 은 서버 이미지 `0.1.29`+, meta·태그·split 은 `0.1.37`+), 이후 이 샘플을 다른 버전에 링크해도 적재 때의 annotation 으로 돌아갈 수 없다. 적재 원본을 남겨야 하면 고치기 전에 fork 한다. 다른 버전이 이미 이 샘플을 읽고 있으면 그 버전은 영향을 받지 않는다([아키텍처 5.2](architecture.md#52-copy-on-write)).
- HTTP 로 직접 `PUT`·`PATCH` 할 때는 본문이 `{"annotation_data": {...}}`이고 그 안에 코어 필드(`sample_id`·`split`·`tags`·`created_at`·`image_url`·`thumbnail_url`)를 넣지 않는다 — `get_sample()` 응답을 그대로 보내면 배열이 아닌 코어 값이 `400` 이고, 태그가 없는 샘플의 `"tags": []`는 `tags`라는 빈 그룹으로 저장된다. `PUT`의 `meta`는 이 버전의 `meta`를 통째로 덮는다. `GET` 같은 경로(`ds.get_annotation()`)가 이 본문과 같은 모양을 준다.

### 5.2 객체 API (부분 저장)

annotation을 **타입 객체**(`AnnotatedSample`)로 받아 고치고, 저장할 때 **바뀐 그룹과 바뀐 `meta` 키만** 보낸다. SDK 의 annotation 쓰기는 이 경로 하나다(SDK `0.1.31`+).

**객체 구조.** `ds.load_sample(sample_id)`가 [5.1](#51-annotation-모양과-서버의-쓰기-규칙)의 JSON을 다음 객체로 바꿔 준다. 적재할 annotation 은 `nx.AnnotatedSample.from_dict(d, group_kinds)`·`from_file(path, group_kinds)`로 같은 객체를 만든다.

```
AnnotatedSample              s = ds.load_sample(sample_id)
├── meta : Meta              s.meta["width"]   (s["meta"] 와 같다)
└── groups : {이름: 그룹}      s["seatbelt_gt"]
     ├── LabelGroup          선언 "group"     — 한 인스턴스에 component 여럿
     ├── LabelContainer      선언 "container" — 행마다 component 하나, 모두 같은 타입
     └── RawGroup            선언하지 않은 그룹 — 원본 그대로(.raw), 읽기와 왕복만(편집 불가)
          └── Instance       id, label, track_id, confidence (+ 보존용 extras)
               └── components : {이름: Label}    inst.get_component("bounding_box")
```

**그룹 종류는 선언한다.** 행의 모양으로 추론하지 않는다 — component가 하나뿐인 병합 그룹도 있어서 모양만으로는 둘을 가를 수 없다.

```python
ds = nx.Dataset.load_or_create("seatbelt", version="v1",
                               group_kinds={"seatbelt_gt": "group",
                                            "SBD_HumanBbox_Detections": "container"})
ds.declare_group_kinds({"extra_gt": "group"})     # 나중에 더할 수도 있다(누적, dataset 에 저장된다)
```

- 값은 `"group"`/`"container"`뿐이다(그 밖은 `ValueError`).
- **선언은 dataset 에 저장되고, 그룹 종류의 기준은 그 저장값이다**(서버 이미지 `0.1.29`+). `declare_group_kinds()`·`load_or_create(group_kinds=)`가 `PATCH .../group-kinds`로 저장하고, `load_or_create`·`Dataset.open`이 핸들을 열 때 저장값을 읽으므로 한 번 선언하면 그 dataset 을 여는 모든 스크립트가 같은 종류로 읽는다. 핸들은 열 때와 선언 뒤의 서버 응답으로 종류를 갖고, `flush`·`save()`는 그 값으로 검사한다. **저장값과 다른 선언은 그 dataset 의 전역 값을 덮는다.** `load_or_create(group_kinds=)`는 저장값과 다른 키만 보낸다(같으면 요청이 없다). 256 키씩 나눠 보내므로 실패한 묶음 앞의 묶음은 이미 저장됐다.
- **저장하지 못하면 예외다**(SDK `0.1.31`+). `container`를 새로 선언하거나 `group`을 `container`로 바꾸면 서버가 그 dataset 의 draft 버전들이 지금 읽는 행을 container 규칙(행마다 component 하나·같은 타입)으로 검사한다(서버 이미지 `0.1.40`+, sealed·준비 중·실패 버전은 보지 않는다). 어긋나면 `400` `code: "group_kind_rejected"` → `NexusValidationError`이고 `e.errors` 는 위반 행마다 `Issue(path="<그룹>[id=<instance id>]", reason, message)`(메시지에 샘플 id·버전), `e.rejected` 는 서버 목록(`[{"group", "sample_id", "version", "instance_id", "reason"}]`, 앞 100 개) 그대로다. 검사가 50 초 안에 끝나지 않으면 `503` `code: "group_kind_check_incomplete"` → `NexusError`이고 자동으로 다시 보내지 않는다(instances 가 아주 많은 dataset 에서 난다). 어느 쪽이든 종류는 바뀌지 않았다. 위반 행을 고치거나 그 그룹을 `group`으로 선언한다. `group` 선언·지우기·이미 `container`인 키를 다시 보내는 것은 검사하지 않는다. 다만 같은 dataset 의 앞선 그룹 종류 저장을 기다린 시간도 50 초에 들므로, 다른 곳의 `container` 검사가 길면 검사 없는 선언도 같은 `503` 이다.
- **`load_or_create(group_kinds=)`의 저장 예외는 dataset·버전을 만든 뒤에 난다.** 같은 인자로 다시 부르면 그것을 열고 선언을 다시 보내므로, `400`이면 위반을 고칠 때까지 매번 실패한다.
- 예외가 아닌 것은 둘이다. `viewer`의 `403`은 그 핸들에만 두고 `RuntimeWarning`이다(읽기에만 쓰이고 적재 검사에는 쓰이지 않는다). 서버가 저장하지 않는 이름(`meta`·코어 키·앞뒤 공백·128 자 초과)은 보내지 않고 `RuntimeWarning`이며 그 그룹은 `RawGroup`으로 남는다. 서버 이미지 `0.1.28` 이하는 저장 경로가 없어 `NexusError`다.
- `fork()`·`clone()`·서브셋 `to_version()`의 새 핸들은 서버 저장값을 읽고, 원본 핸들에만 둔 선언(`403`이라 저장하지 못한 읽기용 선언)만 그 위에 얹는다.
- 선언하지 않은 그룹은 `RawGroup`으로 와서 손대지 않고 그대로 왕복한다. **읽기와 왕복만 된다** — `.raw`를 고쳐도 `save()`는 그 그룹을 보내지 않는다(`clear_field`로 비운 것만 빈 그룹으로 보낸다). 편집하려면 선언하거나 아래 `promote`를 쓴다. 객체로 다룰 그룹만 선언하면 된다.

**dataset 단위 저장소**(서버 이미지 `0.1.29`+). SDK 의 선언이 이 저장소를 쓴다. 직접 읽고 쓰려면 `client.get_group_kinds(dataset_id)`·`client.patch_group_kinds(dataset_id, kinds)`(값 `None`은 그 키를 지운다)를 쓴다.

```python
client = nx.connect()
kinds = client.get_group_kinds(ds.dataset_id)                       # {"seatbelt_gt": "group", ...}
client.patch_group_kinds(ds.dataset_id, {"seatbelt_gt": "group", "old_gt": None})   # 넣기·덮기, None 은 지움
```

- 읽기는 로그인한 누구나, 쓰기는 `editor` 이상이다. `PATCH`는 누적이고(적지 않은 키는 그대로) 응답은 쓴 뒤의 전체 `kinds`다.
- 그룹 키는 128 자까지, 한 요청 256 키까지다. 빈 키·앞뒤 공백·`meta`·샘플 코어 키(`sample_id`·`split`·`tags` 등)는 `400`이다.
- 버전과 무관한 dataset 단위 선언이라 sealed 여부와 상관없이 고칠 수 있고, seal 스냅샷과 GT 형식에는 들어가지 않는다. clone 은 선언을 새 dataset 에 복사한다.
- `container` 선언의 기존 행 검사(`400` `group_kind_rejected`·`503` `group_kind_check_incomplete`)는 이 경로에서도 같다. 저수준 `client.patch_group_kinds`는 그 응답을 `NexusError`(`e.code`·`e.rejected`)로 그대로 올린다.

**component 클래스(10종).** `nx.<클래스>`로 쓴다. `type`은 아래 열 가지만 받는다 — 그 밖의 `type`은 쓰기에서 `unknown_type`으로 거절된다(SDK `0.1.31`+, 서버 이미지 `0.1.40`+). 이미 저장된 모르는 `type`은 읽을 때 `nx.Label`로 와서 dict 그대로 보존된다(`.to_dict()`).

| 클래스 | `type` | 고칠 수 있는 속성 | 읽기 전용 | 검사 |
|---|---|---|---|---|
| `Detection` | `bounding_box` | `rect`, `label`, `confidence` | `rotation` | `rect` 숫자 4개, `label` 문자열·`confidence` 숫자(있으면) |
| `Classification` | `classification` | `label` | `confidence` | `label` 비어 있지 않은 문자열 |
| `Keypoint2D` | `keypoint_2d` | `x`, `y`, `visibility` | `num_keypoints`, `label`, `confidence` | `x`·`y` 숫자 목록의 길이가 같아야 한다. `num_keypoints`는 있으면 정수이고 그 길이와 같아야 하며, `visibility`는 있으면 숫자 목록(SDK `0.1.27`+, 그 전에는 정수만)이고 길이가 같아야 한다. 값은 0 안 보임·1 가림·2 보임이고 소수도 그대로 저장한다 |
| `Keypoint3D` | `keypoint_3d` | `x`, `y`, `z`, `visibility` | `num_keypoints`, `label`, `confidence` | `Keypoint2D`와 같고 `z`도 |
| `ScalarValue` | `value` | `value` | | `value` 숫자 |
| `VectorValue` | `values` | `values` | | `values` 숫자 목록, `dim` 정수(있으면) |
| `Cuboid3D` | `cuboid_3d` | | `center`, `dimensions`, `rotation` | `center`·`dimensions` 숫자 3개씩, `rotation`은 있으면 숫자 9개 |
| `Polygon` | `polygon` | `points` | | 평탄한 숫자 목록, 3점 이상 |
| `Polyline` | `polyline` | `points`, `closed` | | 평탄한 숫자 목록, 2점 이상 |
| `Mask` | `mask` | `rle`, `label`, `confidence` | | `rle={"size": [높이, 너비], "counts": "<문자열>"}` COCO 압축 RLE(픽셀 단위, 열 우선). `size`는 1 이상 정수 둘이고 넓이 5,000 만 화소 이하, 런 합이 넓이와 같고 전경 픽셀이 하나 이상. 정수 목록 `counts`(비압축 RLE)는 거부. `label`·`confidence`는 선택 |

`Mask`는 GT 에서 유일하게 픽셀 단위다(나머지 기하는 정규화 좌표). pycocotools 의 `encode`가 주는 `bytes` `counts`는 만들 때 ASCII 문자열로 바꾸며(호출자의 dict 는 바꾸지 않는다), SDK 안에 디코더가 있어 pycocotools 가 없어도 된다(SDK `0.1.24`+). `validate()`를 통과한 마스크는 서버가 CVAT 로 보낼 수 있는 모양이다 — 단 `size`가 샘플의 `meta.height`·`meta.width`와 다르면 세션에서 빠진다([6.2](#62-세션-생성)).

```python
from pycocotools import mask as mask_util        # 선택 — 마스크를 만들 때만
rle = mask_util.encode(np.asfortranarray(binary_mask.astype(np.uint8)))
inst = nx.Instance("person", [nx.Mask(rle=rle, label="person")])   # 키는 type 값 "mask"
s["seg_gt"].add(inst)
```

**새로 만들기.**

```python
det = nx.Detection(rect=[0.1, 0.2, 0.3, 0.4], label="person", confidence=0.9)   # 키워드로 만들면 여기서 검사한다
kp  = nx.Keypoint2D(x=[0.1, 0.2], y=[0.3, 0.4], visibility=[2, 1])               # num_keypoints=2 자동
inst = nx.Instance("person", [det, kp])                 # 키는 type 값 — bounding_box, keypoint_2d
s["seatbelt_gt"].add(inst)                              # 넣기 전에 검사한다
s.add_labels(nx.Instance("person", {"bbox": det}), label_field="extra_gt")   # 샘플에 없던 그룹 — 선언된 이름이어야 한다
```

- 키워드로 만들면 `type`은 클래스가 채우고, 클래스가 모르는 필드(`rct=` 같은 오타)는 그 자리에서 `TypeError`다. 값이 `None`인 키워드는 빼고 만든다. 키워드로 만든 component 는 **생성자에서 검사한다** — `nx.Detection()`을 빈 채로 만들고 나중에 `.rect = ...`로 채우는 코드는 생성에서 `NexusValidationError`다. 표에 없는 필드를 담아야 하면 wire dict를 그대로 넘긴다 — `nx.Detection({"type": "bounding_box", "rect": [...], "extra": 1})`(wire dict 로 만든 것은 생성 때 검사하지 않고 대입·`save()` 때 검사한다).
- `Instance(label, components=None, *, id=None, track_id=None, confidence=None, extras=None)`(SDK `0.1.31`+) — `id` 이하는 키워드 전용이다. 종전의 `Instance(id, label, components)`처럼 위치 인자로 부르면 셋이면 `TypeError`, 둘이면 둘째가 `components`로 읽혀 `NexusValidationError`다. `components`는 `{이름: Label}` dict 또는 `Label` 리스트이고, 리스트면 키가 그 component 의 `type` 값이다(같은 `type`이 둘 이상이면 `duplicate_component_type` — 그때는 dict 로 이름을 붙인다). id가 없거나(`None`) 빈 문자열이면 UUID v4(`8-4-4-4-12`)를 붙인다. 서버는 id 없이 적재된 행을 빈 문자열로 돌려주므로 그런 행도 불러오면 id가 채워지고, 그 그룹을 고쳐 저장할 때 서버에 기록된다. 행의 그 밖의 키(위의 `occluded`)는 `inst.extras`에 보존된다. 이미 있는 id는 형식을 검사하지 않고, component 단위 id는 없다.
- 그룹 읽기: `grp[i]`, `len(grp)`, 순회, `grp.instances`(읽기 전용 tuple — `grp.instances[0] = ...`·`append`는 `TypeError`·`AttributeError`). `LabelContainer.labels`는 각 행의 component 목록이다.
- 그룹 편집은 셋이다. `grp.add(inst)`(끝에 하나), `grp.remove(instance_id)`(instance 객체가 아니라 **id** 를 받고 그 id 의 행을 모두 뺀다 — 없는 id·빈 id 는 `KeyError`, id 없는 행은 `replace`로 뺀다. 객체를 넘기면 `grp.remove(inst.id)`로 부르라는 `TypeError`다), `grp.replace([inst, ...])`(행 전체). `add`·`replace`는 넣는 행의 규칙과 결과 그룹의 그룹 규칙(그룹 안 id 유일, `container`는 행마다 component 하나·같은 타입)을 넣기 전에 검사하고, 위반이면 그룹을 바꾸지 않고 `NexusValidationError`다. 결과 그룹 전체를 보므로 읽어 온 그룹에 id 중복·`container` 위반이 이미 있으면 맞는 행도 `add`할 수 없다 — 먼저 `remove`/`replace`로 고친다. `Instance`가 아닌 값을 `add`하면 `TypeError`다.
- 인스턴스: `inst.get_component(이름)` / `set_component(이름, label)` / `remove_component(이름)` — 이름은 component 키다. `inst.label`·`inst.track_id`·`inst.confidence`는 그대로 고친다.
- `meta`: `s.meta[k] = v`, `del s.meta[k]`(또는 `s.meta[k] = None` — 저장 때 그 키를 지운다), `s["meta"] = nx.Meta({...})`(통째로 바꾼다 — 사라진 키는 저장 때 삭제로 나간다, dict 를 대입하면 `TypeError`).

**검증.** SDK 와 서버가 같은 규칙(같은 사례 묶음)을 쓴다(SDK `0.1.31`+, 서버 이미지 `0.1.40`+). 검사는 **타입과 구조만** 본다.

- **component**: 공통 필드가 아닌 키의 값 중 `type`이 문자열인 객체다. `type`은 위 표의 열 가지만 받고(`unknown_type`), `type`이 문자열이 아닌 객체(`invalid_type`)와 `type`이 없는데 키 이름이 열 가지 중 하나인 객체(`missing_type`)도 거절한다. 타입별 필드는 위 표의 검사이고 `Polygon`/`Polyline`의 `points`는 짝수 길이다. keypoint 의 `num_keypoints`·`visibility`와 `cuboid_3d.rotation`은 선택이다. 수는 유한해야 한다(`NaN`·무한대와 f64 를 넘는 큰 정수는 `non_finite`). component 안의 모르는 필드는 거절하지 않는다.
- **공통 필드**: `label`(필수, 문자열)·`id`(문자열)·`track_id`(32 비트 정수)·`confidence`(32 비트 실수 범위), 그룹 행에 `Instance`만, component 자리에 `Label`만(그룹 중첩 금지).
- **그룹**: 그룹 안 비어 있지 않은 instance id 유일(그룹이 다르면 같은 id는 정상), `container`는 행당 component 1개·모든 행이 같은 타입. 선언하지 않은 그룹은 component 규칙과 id 유일만 본다.
- 보지 않는 것: 좌표가 0~1을 넘거나 visibility가 0~2 밖인 값, confidence 범위, id 형식.

검사하는 시점은 셋이고 규칙은 같다.

1. **생성** — `AnnotatedSample.from_dict()`·`from_file()`(위반 전부를 모아 그 자리에서), 키워드로 만든 component.
2. **대입·편집** — `add`·`replace`·그룹 객체 대입·`set_field`·`add_labels`·`merge`. 위반이면 바꾸지 않는다.
3. **`save()`·`flush`** — 보낼 그룹 전체를 검사하고, 위반이면 아무것도 보내지 않는다. 생성 뒤 속성을 바꾼 경우(`det.rect = [0.1]`)는 여기서 걸린다.

서버에서 읽는 경로(`load_sample`·`iter_samples`·`shuffle`·`sort_by`)는 검사하지 않으므로 이미 저장된 틀린 값도 열린다. 실패하면 `nx.NexusValidationError`이고 `e.errors`에 위반 전부가 `Issue(path, reason, message)`로 실리며 메시지는 앞 5 개를 요약한다. SDK 가 거른 것은 `status_code`가 `None`, 서버가 거절한 것은 `400`이다. `s.validate()`도 모든 그룹의 위반을 모아 한 번에 낸다. `path`·`reason`은 [5.1](#51-annotation-모양과-서버의-쓰기-규칙)의 서버 응답과 같고, SDK 만 쓰는 사유는 `duplicate_component_type`·`non_finite` 둘이다(서버는 유한하지 않은 수를 `field_type` 으로 낸다).

**이미 저장된 틀린 데이터.** 서버는 그 요청이 새로 넣거나 바꾼 component 만 거절하지만, SDK 는 **보내는 그룹 전체**를 검사한다. 그래서 읽어 온 그룹에 옛 틀린 행(모르는 `type`, 범위를 넘는 `track_id`·`confidence` 등)이 있으면 그 그룹을 고친 `save()`는 그 행을 고치거나 빼기 전까지 `NexusValidationError`다(그 그룹을 건드리지 않은 `save()`는 보낸다). 찾는 것은 `ds.find_invalid_annotations()`다.

```python
bad = ds.find_invalid_annotations(split="train")   # [(sample_id, path, reason), ...] — 필터는 iter_samples 와 같다
for sid, path, reason in bad:
    print(sid, path, reason)
```

- 버전의 annotation 을 `iter_samples`로 읽어 같은 검증 함수로 훑는다(그룹 종류는 dataset 저장값). 고치는 것은 그 목록을 보고 `load_sample` → 편집 → `save()`로 한다. `meta`가 객체가 아닌 샘플은 보고하지 않는다.
- draft 대량 읽기를 끈 배포에서는 draft 버전에 `403`(`draft_bulk_read_disabled`)을 그대로 낸다([7.4](#74-dataframe-변환)).

**`save()`가 보내는 것.**

```python
s = ds.load_sample(sample_id)
s["seatbelt_gt"][0].get_component("bounding_box").rect = [0.1, 0.1, 0.4, 0.8]
s.meta["width"] = 1280
rep = s.save()      # PATCH — seatbelt_gt 그룹 통째 + meta 의 width 키만
```

- 불러온 시점과 비교해 **바뀐 그룹은 통째로, `meta`는 바뀐 키만** `PATCH .../annotations`로 보낸다. 바뀐 것이 없으면 요청을 보내지 않는다. `s.groups`에서 없앤 그룹은 빈 배열(비우기)로 나간다.
- 서버는 보낸 그룹만 교체하고 나머지 그룹은 그대로 둔다. 그래서 양쪽 모두 `save()`로 저장하면 두 곳에서 같은 샘플의 **다른** 그룹을 동시에 고쳐도 서로 지우지 않는다(같은 그룹이면 나중 저장이 이긴다). HTTP 로 `PUT`(통째 교체)하는 쪽이 있으면 그 저장은 받은 뒤 그 사이 다른 곳에서 고친 그룹까지 덮는다. CVAT `pull()`도 통째 교체지만 가져오는 시점의 draft 를 다시 읽어 병합하므로, 가져오기가 도는 동안 겹친 저장만 덮일 수 있다.
- 반환값은 서버의 저장 보고서(`instances`/`skipped`/`skipped_reasons`)이고 `skipped`는 늘 0 이다. 서버가 거절하면(공통 필드 형식 `400`, `annotation_invalid`, 한 그룹의 컴포넌트 이름이 두 타입이 되는 `400` — [5.1](#51-annotation-모양과-서버의-쓰기-규칙)) 아무것도 쓰지 않고 `nx.NexusValidationError`(`status_code=400`)다.
- 그룹 하나를 비우는 것(`clear_field`)은 된다. 저장 결과 그 샘플의 인스턴스가 하나도 남지 않아도 저장된다(서버 이미지 `0.1.29`+).
- 처리됐을지 모르는 실패(`502`·`503`·`504`·응답 도중 끊김)는 다시 보내지 않는다([2.2](#22-연결-설정)의 서버 교체 중 대기).

**파일의 annotation 으로 그룹 바꿔 넣기.** 이미 등록된 샘플의 그룹을 재적재 없이 파일 내용으로 바꾼다. 이미지 파일명(stem)으로 annotation 파일을 짝짓는 패턴:

```python
from urllib.parse import unquote

GROUP_KINDS = {"det": "group"}
ds = nx.Dataset.load_or_create("my-dataset", "v0", group_kinds=GROUP_KINDS)
ann_dir = Path(r"...\annotations")    # 파일명 stem이 이미지와 1:1

for row in ds.list_samples():
    stem = Path(unquote(row["assets"]["image"]["cas_url"])).stem   # URL은 key를 퍼센트 인코딩한다
    p = ann_dir / f"{stem}.json"
    if not p.exists():
        continue
    new = nx.AnnotatedSample.from_file(p, GROUP_KINDS)              # 읽는 자리에서 검사한다
    s = ds.load_sample(row["sample_id"])
    s.merge(new, fields=list(GROUP_KINDS), merge_lists=False)       # 파일의 그룹으로 통째 교체, 다른 그룹·meta 는 그대로
    s.save()
```

- `fields=`로 옮길 그룹을 고른다. 선언하지 않은 그룹(`RawGroup`)은 대상 자리에 같은 값이 있을 때만 건너뛰고, 다르면 `TypeError`다 — 그래서 선언한 그룹만 옮긴다. `meta`도 옮기려면 `fields`에 `"meta"`를 넣는다(키 단위 병합).
- 샘플마다 요청 하나이고 병렬 인자는 없다. 위반이 있는 파일은 `from_file`에서 `NexusValidationError`다.

**FiftyOne 식 필드 함수.** 필드는 그룹 이름 또는 `"meta"`다. 모두 제자리 수정이고 저장은 `save()`로 한다.

| 함수 | 동작 |
|---|---|
| `s.get_field(f)` / `s[f]` | 필드 값. 없으면 `get_field`는 `AttributeError`(있는 필드 목록 포함) |
| `s.set_field(f, v, create=True)` / `s[f] = v` | 그룹은 **그 이름에 선언된 종류의 그룹 객체**(`LabelGroup`/`LabelContainer`)만, `"meta"`는 `nx.Meta`만 받는다. dict·행 dict 목록·`RawGroup`은 `TypeError`, 선언이 없거나 종류와 클래스가 다르면 `NexusValidationError`(메시지에 `ds.declare_group_kinds` 안내)이고, 대입하는 그룹은 그 자리에서 통째 검사한다. dataset 핸들도 `group_kinds`도 없이 만든 샘플에는 어떤 그룹도 대입할 수 없다. `create=False`면 없는 필드는 `AttributeError`(오타로 필드가 새로 생기지 않게) |
| `s.clear_field(f)` | `None`이 아니라 빈 컬렉션으로 되돌린다. `"meta"`는 저장된 키를 전부 지운다 |
| `s.add_labels(labels, label_field=)` | `Instance` 하나·목록·`{필드: ...}`를 붙인다. 새 그룹은 선언된 이름에만 만든다. 같은 id가 대상 필드(또는 같은 호출 안)에 있으면 `ValueError`, 행·그룹 규칙 위반은 `NexusValidationError`이고 어느 쪽이든 하나도 붙이지 않는다 |
| `s.merge(other, fields=, omit_fields=, merge_lists=True, overwrite=True)` | 다른 `AnnotatedSample`을 합친다(dict 는 `TypeError` — `from_dict`로 먼저 바꾼다). 그룹은 `Instance.id` 단위(같은 id는 `overwrite`일 때만 교체, 새 id는 추가), `meta`는 키 단위. `merge_lists=False`이면 그룹을 통째 교체한다(`overwrite=False`면 기존 필드를 그대로 둔다). 모든 그룹의 결과를 먼저 만들고 검사한 뒤 한꺼번에 적용하므로 실패하면 아무것도 바꾸지 않는다. `other`의 `RawGroup`은 대상 자리에 저장 상태가 같은 `RawGroup`이 있으면 건너뛰고, 빈 자리·다른 값·타입 그룹 자리면 `TypeError`다 — 같은 dataset 에서 읽은 두 샘플이 선언 안 된 그룹에서 다르면 `fields`·`omit_fields`로 뺀다 |
| `s.copy(fields=, omit_fields=)` | 저장되지 않은 깊은 복사본(`save()`는 실패한다). 사본은 원본 핸들의 지금 선언을 본다 |
| `s.promote(name, kind)` → 그룹 | 선언 안 된 그룹(`RawGroup`)을 그 종류로 바꿔 편집할 수 있게 한다. 그 샘플의 그 그룹(서버에서 읽은 값)을 그 종류로 먼저 검사하고(위반이면 선언하지 않고 `NexusValidationError`), 통과하면 `ds.declare_group_kinds({name: kind})`로 dataset 전체 검사를 서버에 맡긴다. 서버가 거절하면 그 예외이고 샘플은 그대로다. 성공하면 `s[name]`이 새 그룹이 되고, 고치기 전의 `save()`는 그 그룹을 보내지 않는다. dataset 핸들에 붙은 샘플만 부를 수 있다 |

### 5.3 골격 정의 심기 — `set_keypoint_info`

CVAT skeleton의 관절 **이름**과 **연결선**은 `meta.keypoint_info`에서 온다. 컴포넌트 키로 색인하며 FiftyOne `fo.KeypointSkeleton`과 같은 모양이다(세션 생성의 `extra_labels` 로 만든 skeleton 은 이름을 `keypoints` 에서 받는다, [6.2](#62-세션-생성)).

```python
ds.set_keypoint_info({
    "BKP_Landmark_Whole_Keypoints": {
        "labels": ["hip", "right_hip", "right_knee", ...],
        "edges": [[3, 2, 1, 0, 4, 5, 6], [0, 7, 8, 9, 10]],
    },
})
# {'updated': 12043, 'skipped_non_object_meta': 0}
```

- **`edges`의 원소는 쌍이 아니라 경로다.** `[3, 2, 1, 0]`은 3-2·2-1·1-0을 잇는 사슬 하나다. 생략하면 연결선 없이 점만 그려진다.
- **인스턴스를 건드리지 않는다.** `load_sample()` → `s.meta["keypoint_info"] = ...` → `save()`로도 쓸 수 있지만 샘플마다 요청 하나다.
- **병합이지 교체가 아니다.** 적어 보낸 컴포넌트 키만 덮고 `meta`의 다른 필드(`width`/`height` 등)는 보존한다.
- **쓴 값은 그 버전에만 남는다.** 다른 버전도 담은 샘플은 그 버전의 사본에 쓰이고, 다른 버전(sealed 포함)의 조회는 바뀌지 않는다. **sealed 버전 핸들로는 쓸 수 없다**(`409`). 준비 중·실패 버전은 `409` `version_preparing` 이다.
- 옛 배열 모양(`{"<키>": ["hip", ...]}`), 빈 `labels`, **관절 수 밖을 가리키는 `edges` 인덱스**는 400이다. 대상이 10,000건을 넘으면 `confirm=True`(개수를 먼저 센다) 또는 정확한 정수가 필요하다. `confirm` 은 필터에 걸린 수(meta 가 객체가 아닌 샘플 포함)와 비교하고, `updated` 는 걸린 수 − `skipped_non_object_meta` 다. 잠근 뒤 그 버전에서 빠진 대상이 있으면 `400` `meta_write_rejected` 이고 아무것도 쓰지 않는다 — 다시 부르면 된다.
- 이미 적재된 샘플은 옛 모양 그대로 읽히므로 급하지 않다. 심으면 연결선이 생긴다. 이미 열려 있는 CVAT 세션은 영향받지 않는다.

### 5.4 meta 일괄 쓰기 — `set_values`·`update_meta`

annotation을 건드리지 않고 여러 샘플의 `meta`만 고친다. 병합 규칙은 [5.2](#52-객체-api-부분-저장)의 `meta`와 같다 — top-level 키 단위로 보낸 키는 그 값으로 통째 교체(중첩 객체도), 값 `None`은 그 키 삭제, 안 보낸 키는 보존.

```python
# 샘플마다 다른 값 — 키 하나
n = ds.set_values("meta.driver_id", {"<sample_id_1>": 7, "<sample_id_2>": None})   # None 이면 그 키 삭제

# 필터에 걸린 샘플 전부에 같은 값 — 키 여럿
r = ds.update_meta({"reviewed": True, "wip": None}, split="val")
print(r)    # {"updated": 1204, "skipped_non_object_meta": 0}
```

**`ds.set_values("meta.<키>", {sample_id: 값})`** → 적용한 건수.

- 요청 하나에 최대 10,000건을 본문 약 800 KB 이하로 묶어 `PATCH .../samples/meta`로 보낸다(SDK `0.1.22`+, 서버 이미지 `0.1.24`+). 그래도 `413`이면 그 요청을 반으로 나눠 다시 보내고, 한 건짜리가 `413`이면 그 건에서 멈춘다. 서버가 이 경로를 모르면(`0.1.23` 이하, `405`) SDK `0.1.33`+ 는 샘플마다 보내지 않고 「nexus-server `0.1.29` 이상이 필요합니다」 `NexusError` 로 끝난다(그 전 SDK 는 샘플마다 요청 하나로 보냈다).
- **요청 단위로 전부 아니면 없음이다.** 한 요청 안에서 하나라도 거절되면 그 요청은 아무것도 쓰지 않고, 앞선 요청은 되돌리지 않는다. 거절은 `NexusError`이고 `e.code == "meta_write_rejected"`, `e.rejected`가 `[{"sample_id", "reason"}]`다. `reason`은 `not_found`(이 버전에 링크돼 있지 않거나 삭제됐거나 없는 id)와 `meta_not_object`(저장된 meta가 JSON 객체가 아님) 둘이다. 저장된 meta가 비어 있거나(`NULL`) JSON `null`이면 빈 객체로 보고 쓴다.
- 실패하면 예외에 `applied`(앞서 적용된 건수)와 `failed_sample_id`(첫 거절 샘플, 거절 목록이 없으면 그 요청의 첫 샘플)가 붙는다 — 남은 것만 다시 부른다. 응답을 받지 못한 실패는 자동으로 다시 보내고(같은 값의 병합이라 결과가 같다), 그래도 안 되면 `NexusError`이며 그 요청의 샘플은 적용됐을 수도 있다.
- `field`는 `"meta.<키>"`만 받는다.

**`ds.update_meta(meta, /, *, confirm=None, **필터)`** → `{"updated", "skipped_non_object_meta"}`(서버 이미지 `0.1.24`+, 그 이하는 `404`).

- `meta`는 위치 인자 전용이고 비어 있지 않은 매핑이어야 한다(아니면 `ValueError`). 필터는 [4.8](#48-fiftyone-식-조회와-집계)의 `iter_samples`와 같은 키워드이고, **필터를 주지 않으면 버전 전체가 대상이다.** `sample_ids=[]`는 서버를 부르지 않고 0건을 돌려준다.
- `skipped_non_object_meta`는 meta가 JSON 객체가 아니라 건너뛴 샘플 수다.
- **대상이 10,000건을 넘으면 `confirm=<건수>`가 필요하다**(없거나 다르면 `409`다 — 실제 수는 메시지 문장 안에만 있으므로 파싱하지 말고 아래 개수 조회로 다시 센다). 건수는 필터에 걸린 수(meta가 객체가 아닌 샘플 포함)이고, `client.count_samples(ds.dataset_id, ds.version, filter, exact=True)`([4.2](#42-태그-제외-필터-결과-개수-필터-스코프-일괄-태그))가 돌려주는 `(개수, 정확한가)`의 앞 값이다(`filter`는 explorer 요청 본문 모양). 기본 `exact=False`는 10,000에서 멈추므로 이 값으로 쓸 수 없다.
- `exclude` 필터는 그 키가 없는 샘플을 남기므로 대상에 그 키를 아직 채우지 않은 샘플까지 들어간다([4.1](#41-샘플-조회)).
- **응답을 못 받으면 자동으로 다시 보내지 않는다**(서버에서는 적용됐을 수 있다). 아주 큰 버전 전체에 쓰면 읽기 타임아웃(기본 120초)을 넘을 수 있으니 필터로 좁히거나 `nx.connect(timeout=...)`을 늘린다.

**두 메서드 공통.**

- **sealed 버전 핸들로는 쓸 수 없다**(`409`). 쓴 값은 **그 버전에만 남는다** — 같은 샘플이 든 다른 버전(sealed 포함)의 조회는 바뀌지 않는다. 다른 버전도 담은 샘플은 그 버전의 사본에 쓰이고, 값이 이미 같은 샘플은 쓰지 않는다(`updated` 는 그래도 센다). `update_meta` 는 잠근 뒤 그 버전에서 빠진 대상이 있으면 `400` `meta_write_rejected`(`not_found`)이고 아무것도 쓰지 않는다.
- 쓴 키와 타입은 **그 버전의** 관측 목록(`get_field_schema()`·`GET .../schema`)에 기록된다. 삭제한 키는 쓰기만으로는 목록에서 빠지지 않는다. seal 하면 그 시점 데이터의 정확한 집합으로 바뀌고, draft 에서는 재계산(`ds.recompute_schema()`, REST `POST /datasets/{id}/versions/{v}/schema/recompute` — `202` + `Location: /api/v1/schema-jobs/{job_id}`)이나 지정 삭제(`ds.delete_schema_items("meta_fields", [{"field": ..., "value_type": ...}])` — `value_type` 은 생략 가능, REST `DELETE .../schema/meta-fields`, 본문 `{"items": [...]}`)로 정리한다. 둘 다 SDK `0.1.29`+ 이고 `editor` 이상이다.
- 권한은 `editor` 이상(로봇 포함)이다.
- 저수준은 `client.patch_meta_items(dataset_id, version, items)`(응답 없는 실패를 자동으로 다시 보낸다)와 `client.patch_meta_by_filter(dataset_id, version, filter, meta, confirm=None)`(다시 보내지 않는다)이다. HTTP 본문에 모르는 키가 있으면 `422`이고 아무것도 쓰지 않는다(`filter`를 `filters`로 잘못 쓰면 필터가 빠져 버전 전체에 쓰게 되기 때문이다).

## 6. CVAT으로 annotation 편집

Draft 버전의 샘플을 **CVAT으로 보내 사람이 편집**하고, 그 결과를 다시 Draft에 반영한다.
이미지는 Nexus를 거치지 않는다 - CVAT이 CAS에서 직접 받는다. Nexus는 서버 키로 서명한 이미지 URL을 넘기므로 CAS가 익명 읽기를 닫은 배포에서도 된다(서버 이미지 `0.1.25`+).

서버에 CVAT 연동이 구성되어 있어야 한다. 구성되지 않은 서버에서는 `NexusError(status_code=503)`이 발생한다.

### 6.1 시작 전 확인

| 항목 | 확인하지 않으면 |
|---|---|
| 대상 버전이 **draft** | sealed면 `NexusError(409)` |
| 내 역할이 **`editor` 이상** | `NexusError(403)` - 세션 생성은 쓰기다 |
| 서버에 CVAT 연동 구성 | `NexusError(503)` |
| CVAT이 CAS 이미지를 받을 수 있는 네트워크 | 세션이 `failed`가 되고 사유가 예외에 실린다 |
| 샘플마다 image asset 과 숫자 `meta.width`/`meta.height` | 세션이 `failed`가 되고 해당 샘플 id 가 사유에 실린다 |
| 샘플 key 의 파일 이름(마지막 경로 조각)이 세션 안에서 겹치지 않고, 서명한 이미지 URL 이 1024 자 이하 | 세션이 `failed`가 되고 해당 샘플 id 가 사유에 실린다. CVAT project 를 만들기 전에 거절한다(서버 이미지 `0.1.25`+). 파일 이름이 겹치면 세션을 나눠 만든다 |
| `sample_ids`가 모두 그 버전에 링크된 삭제되지 않은 샘플 | `NexusError(400)` - 해당 id를 최대 10개 나열한다. CVAT 호출 전에 거절하므로 project·task가 생기지 않는다(서버 이미지 `0.1.21`+). 중복 id는 하나로 합친다 |
| 그 샘플을 잡고 있는 다른 세션 없음 | `NexusError(409)` - 어느 세션이 잡고 있는지 메시지에 담긴다 |

**세션 생성·`pull`·`close`는 `editor` 이상이면 할 수 있다**(목록·조회는 로그인만 되면 된다). 담당자가 아니어도 되고, 세션을 만든 사람이 아니어도 된다.

**예외는 삭제 하나다.** `.delete()`는 **사람** `editor` 이상이어야 하고 로봇 계정은 403이다 — 회수하지 않은 편집이 함께 사라지는데 그것은 nexus 밖의 상태라 Seal도 백업도 지켜 주지 않는다. `.close()`는 로봇도 부를 수 있어 잠금이 영구히 남지는 않는다.

### 6.2 세션 생성

```python
ds = nx.Dataset.load_or_create("my-dataset", version="v0")     # draft여야 한다
ids = [r["sample_id"] for r in ds.list_samples(max_samples=50)]

ses = ds.create_annotation_session(ids)     # open 될 때까지 기다렸다가 반환
print(ses.url)                              # 작업자에게 넘길 CVAT 주소
print(ses.session_id)                       # 나중에 이어받을 때 필요
```

**생성은 비동기다.** CVAT이 이미지를 모두 내려받아야 열리므로 수백 장이면 몇 분 걸린다.
바로 받아두고 나중에 기다릴 수도 있다.

```python
ses = ds.create_annotation_session(ids, wait=False)   # status == "creating"
ses.wait_open(timeout=1800)                           # 큰 세션은 넉넉히
```

준비 작업의 진행 기록이 `cvat.staleCreatingSecs`(기본 1800초) 넘게 멈추면(서버 교체로 준비가 끊긴 경우 등) 서버가 그 세션을 `failed`로 정리한다(서버 이미지 `0.1.21`+). `wait_open`은 `failed`를 보면 사유와 함께 예외를 올린다.

데이터에 아직 없는 라벨로 새로 그리게 하려면 함께 만들어 준다.

```python
ds.create_annotation_session(ids, extra_labels=[
    {"group": "det", "label": "Face", "components": ["bounding_box"]}])
```

`components`를 생략하거나 `bounding_box`·`polygon`·`polyline`·`mask`를 주면 도형 라벨 `{group}/{label}` 하나가 생기고, 그 라벨로 상자·다각형·선·마스크를 모두 그릴 수 있다(`mask`는 서버 이미지 `0.1.29`+).

고른 샘플에 그 group/label 의 점(skeleton)이 하나도 없어도 점 라벨을 만들 수 있다(서버 이미지 `0.1.26`+). `keypoints` 의 순서가
점 번호이고, `component_key` 는 CVAT 에서 새로 그린 점이 들어갈 구성요소 키다(생략하면 `keypoint_2d`).

```python
ds.create_annotation_session(ids, extra_labels=[
    {"group": "face", "label": "person", "components": ["keypoint_2d"],
     "keypoints": ["l_eye", "r_eye", "nose"], "component_key": "FACE_KP"}])
```

- CVAT 라벨 이름은 `face/person/kp`, 점 이름은 `keypoints` 그대로다. CVAT 자동 주석 함수의 라벨·점 이름을 이것에 맞추면
  `cvat-cli task auto-annotate` 가 이름으로 짝짓고, 결과는 「가져오기」에서 `FACE_KP` 구성요소의 새 인스턴스로 들어온다.
- **세션을 만든 뒤 CVAT 에서 더한 라벨은 들어오지 않는다**(이름이 같아도). 쓸 라벨은 세션을 만들 때 정한다.
- `components` 에 `"keypoint_2d"` 만 주면 도형 라벨은 만들지 않는다(도형도 그리려면 `"bounding_box"` 등을 함께 준다).
- `400` 인 경우: `keypoint_2d` 인데 `keypoints` 가 없거나 빈 목록, 점 이름이 비었거나·앞뒤에 공백이 있거나·겹치거나·64 자를 넘음,
  점이 1,000 개를 넘음, CVAT 라벨 이름(`face/person`·`face/person/kp`)이 64 자를 넘음, `component_key` 에 영문·숫자·`_`·`-` 밖의 문자가 있거나
  `id`·`label`·`track_id`·`confidence` 임, `keypoint_2d` 없이 `keypoints`·`component_key` 만 줌, 같은 (group, label) 의
  skeleton 항목이 둘, 같은 (group, 인스턴스 라벨, `component_key`) 의 skeleton 항목이 둘.

**점이 들어갈 인스턴스의 라벨은 `instance_label`** 로 따로 줄 수 있다(서버 이미지 `0.1.29`+). CVAT 자동 주석 함수가 쓰는 라벨
이름(`label`)과 nexus 인스턴스의 `label` 이 다를 때 쓴다 — 예: CVAT 라벨 `person-body` 의 점을 `person` 인스턴스에 넣는다.

```python
ds.create_annotation_session(ids, extra_labels=[
    {"group": "cvat_ai", "label": "person", "components": ["bounding_box"]},
    {"group": "cvat_ai", "label": "person-body", "instance_label": "person",
     "components": ["keypoint_2d"], "keypoints": BODY_POINTS, "component_key": "BODY_KP"},
    {"group": "cvat_ai", "label": "person-face", "instance_label": "person",
     "components": ["keypoint_2d"], "keypoints": FACE_POINTS, "component_key": "FACE_KP"}])
```

- `instance_label` 은 skeleton 항목에만 준다(도형 항목·빈 값·앞뒤 공백은 `400`). 생략하면 `label` 이다. 한 인스턴스에 점 구성요소가
  둘이면 위처럼 `instance_label` 을 같게 주고 `label`·`component_key` 를 달리한 항목을 각각 둔다(같은 (group, label) 의 skeleton 항목 둘은 `400`).
- skeleton 라벨은 (group, 인스턴스 라벨, `component_key`) 마다 하나다. 고른 샘플에 같은 단위의 점이 이미 있어도 **`extra_labels` 가
  이긴다** — CVAT 라벨 이름은 `{group}/{label}/kp`, 점 이름은 `keypoints` 다(관측 점이 더 많으면 `kp_i` 로 채우고 경고).
  `instance_label` 이 없고 같은 (group, label) 의 관측 구성요소 키가 하나도 맞지 않으면 관측이 이기고 경고가 남는다.

**이미지 단위 글 한 칸**을 CVAT 프레임 태그로 왕복시킬 수 있다(서버 이미지 `0.1.30`+). 샘플 `meta` 의 한 칸이 CVAT 태그의 글 속성과
짝이 된다.

```python
ds.create_annotation_session(ids, extra_labels=[
    {"type": "tag", "label": "caption", "attribute": "text", "meta_key": "caption.text"}])
```

- 태그 항목은 세션당 하나이고 `attribute`·`meta_key` 가 필수다. `group`·`components`·`keypoints`·`component_key`·`instance_label` 을
  주면 `400` 이다. `meta_key` 는 `a` 또는 `a.b`(조각에 공백·`/` 불가)이고 최상위 `sequence_id`·`keypoint_info` 는 `400` 이다.
  `label`·`attribute` 는 앞뒤 공백을 지운 뒤 비지 않고 `/` 없이 64 자 이하다. `type` 이 `"tag"` 가 아닌 값(`"Tag"` 포함)이면 그 항목을
  도형·skeleton 항목으로 보고 경고만 남긴다. 단 `type` 이 없거나 `"tag"` 가 아닌 항목에 `attribute`·`meta_key` 가 있으면 `400` 이다.
  도형·skeleton 항목에서 `group` 이 빠지면 `422` 다.
- 세션을 만들 때 meta 값이 문자열이면 그 글로 태그를 채우고, 값이 없거나 `null`·빈 문자열이면 빈 칸 태그로 채운다. 값이 문자열이
  아니거나, `a.b` 의 `a` 가 객체가 아니거나, CVAT 글 상한(4,096 자)을 넘는 자리는 채우지 않고 세션 경고만 남긴다. 그런 프레임에
  작업자가 태그를 새로 달아도 가져오기는 반영하지 않고 경고만 남긴다(`close` 를 막지 않는다). CVAT 는 글의 앞뒤 공백을 지운다.
- 「가져오기」(`pull()`)는 CVAT 값이 기준(세션을 만들 때 CVAT 가 저장한 값, 이후에는 직전 가져오기 때의 값)과 다른 프레임만 그 버전의
  `meta` 에 쓰고(다른 버전의 값은 바뀌지 않는다) 기준을 옮긴다. **태그를 두고 글을 비우면 그 키를 지우고**(`a.b` 는 안쪽 키만), **태그가 없는 프레임은 변경 없음**이고 그 수가
  `warnings` 에 한 줄 남는다 — job 의 「Remove annotations」 한 번이 모든 글 칸을 지우지 않게 하려는 것이다. 그 버전의 `meta` 가 실제로
  바뀐 샘플 수는 응답의 `updated_meta_samples` 다(이미 같은 값인 프레임은 세지 않는다, 0 이면 키가 없다).
- 세션이 열린 동안 meta 도 바뀌고 CVAT 에서도 바뀌었으면 CVAT 값이 이기고 `warnings` 에 샘플 id 가 남는다. 반영하지 못한 글 칸 편집(같은
  프레임에 값이 다른 태그 둘, 그 사이 쓸 수 없는 모양이 된 자리, 쓰는 도중 seal 되거나 가져오기 임대를 잃은 경우)이 남으면 `force` 없는 `close()` 가 `409` 이고, 그 가져오기의 `warnings`
  맨 앞에 `force=True` 로 닫는 방법이 적힌다. 세션 도중 삭제된 샘플의 편집은 버리고 경고만 남긴다. 열린 세션이 잡은 샘플은 버전에서
  뺄 수 없다(`unlink_samples` 가 `409` `samples_in_open_session`).
- 같은 세션의 「가져오기」가 겹치면 뒤엣것이 `409`(`import_in_progress`)다.
- 관측 skeleton 의 CVAT 라벨 이름은 `{group}/{label}/kp` 이되, 그 (group, 인스턴스 라벨) 에서 `extra_labels` 가 덮지 않은 관측
  구성요소 키가 둘 이상이거나 `label` 이 인스턴스 라벨과 같은 extra skeleton 이 `/kp` 를 쓰면 키마다 `{group}/{label}/{키}` 다.
- **CVAT 라벨 이름이 겹치면 세션이 `failed`** 이고 사유에 겹친 이름이 남는다(CVAT project 를 만들기 전에 거절한다). 흔한 경우는
  이미 들인 `person-body` 인스턴스가 든 샘플로 `{label: "person-body", instance_label: "person"}` 세션을 만드는 것이다 — 관측
  skeleton 과 extra 가 같은 `cvat_ai/person-body/kp` 가 된다. 그 인스턴스를 먼저 지우고 세션을 만든다.

**`mask` 구성요소는 CVAT mask 도형으로 나간다**(서버 이미지 `0.1.29`+). 다음은 보내지 않고 세션 `warnings` 에 남기며 원본은 그대로
둔다: 형식 오류, `rle.size` 가 샘플의 `[meta.height, meta.width]` 와 다름, 전경 픽셀 없음, 넓이 5,000 만 화소 초과. 세션 생성은
마스크마다 이미지 넓이(높이 × 너비) 바이트의 비트맵을 잠깐 잡고(1080p 약 2 MB, 마스크를 하나씩 처리) 보낼 때까지 런 수 × 8 B 를 쥐므로, 잡음이 많은 마스크를 대량으로 보낼 때는 세션을 작게 나눈다.

**CVAT 프레임 순서는 `sample_ids` 의 순서다**(서버 이미지 `0.1.26`+). 영상처럼 이어진 프레임을
CVAT 에서 따라가려면 프레임 번호로 정렬해 넘긴다(서버가 정렬·분할까지 해 주는 [세션 계획](#63-고칠-대상만-골라서-세션-만들기)도 있다).

```python
rows = ds.samples(split="video01", include_annotations=False)
ids = [r["sample_id"] for r in sorted(rows, key=lambda r: r["meta"]["frame_index"])]
ses = ds.create_annotation_session(ids)
```

**CVAT 트랙은 프레임별 인스턴스로 들어온다**(서버 이미지 `0.1.27`+).
「가져오기」(`ses.pull()`)가 rectangle·polygon·polyline·skeleton 트랙의 키프레임과 보간 프레임을 프레임마다 인스턴스 하나로
들인다. 보간은 CVAT 화면과 같은 규칙이고, `outside`·삭제 프레임에는 인스턴스가 없다.

- 한 트랙은 모든 프레임에서 같은 인스턴스 `id` 와 같은 `track_id` 다. `track_id` 는 CVAT 화면의 트랙 번호가 아니라 nexus 가 버전과
  `meta.sequence_id` 의 쌍 안에서 0 부터 매긴 번호이고(자동 주석 트랙도 같다), 같은 트랙은 다시 「가져오기」해도 같은 값이다.
- 트랙이 지나는 샘플의 `meta.sequence_id` 가 모두 같은 문자열이어야 들어온다. 섞이거나 없으면 그 트랙은 들이지 않고 `warnings`
  에 사유·프레임 범위를 남긴다 — CVAT 에서 시퀀스 경계에서 트랙을 끊는다. 앞서 들인 트랙이면 기존 인스턴스는 남는다.
- points(skeleton 아님)·ellipse·cuboid·mask 트랙은 들이지 않는다(종류별 개수가 `warnings` 에 남는다).
- 트랙에서 나온 구성요소에는 `keyframe`(bool)이 붙는다 — 키프레임이면 `true`, 보간 프레임이면 `false`, skeleton 은 부모나 점 중
  하나라도 키프레임이면 `true`. 일반 도형에서 나온 구성요소에는 없다. REST `POST /datasets/{dataset_id}/versions/{version}/samples/explorer`
  의 `annotation` 필터에서 구성요소 속성으로 거를 수 있다(SDK `ds.samples()` 에는 이 필터가 없다):
  `{"annotation": [{"component": {"type": "bounding_box", "attributes": {"keyframe": {"type": "include", "value": ["true"]}}}}]}`.
- 두 번째 세션에서 도형으로 나간 `track_id` 인스턴스를 CVAT 에서 트랙으로 합치면, 키프레임 좌표가 원래 도형과 같은 한(0.5 px)
  원래 `id`·`track_id` 를 잇는다. 서로 다른 인스턴스를 합친 트랙, 그 인스턴스가 트랙이 지나는 프레임에 일반 도형으로 남아 있는 트랙, 원본
  `track_id` 가 프레임마다 다른 트랙은 잇지 않고 새 번호를 받으며 `warnings` 에 남는다.
- **트랙을 쓰는 세션은 job 하나로 만든다**(`cvat.segmentSize` 를 비운 기본값). job 이 여럿이면 CVAT 이 job 경계에서 트랙을 둘로
  저장해 한 물체가 두 `track_id` 로 들어온다(`warnings` 에 남는다).
- CVAT 에서 주석 파일을 다시 올리면 트랙 id 가 바뀐다. 트랙에 `nexus_instance_id` 속성이 남아 있으면 같은 인스턴스를 잇고, 없으면
  위 항목과 같이 키프레임 좌표로(0.5 px) 이을 수 있으며, 그것도 맞지 않으면 기존 인스턴스가 지워지고 새 `id`·`track_id` 로 다시 생긴다.

### 6.3 고칠 대상만 골라서 세션 만들기

세션은 `sample_ids` 목록을 받으므로 어떤 조건으로 고르든 그 결과를 그대로 넘기면 된다. 가장 흔한 것은 "특정 그룹의 특정 라벨이 붙은 샘플만 다시 손보기"다.

```python
# 'road_obj_ma' 그룹에 label이 'sedan'인 인스턴스가 있는 샘플
rows = ds.samples(group_key="road_obj_ma", label="sedan")
ids = [r["sample_id"] for r in rows]

ses = ds.create_annotation_session(ids)
print(len(ids), "개 대상 →", ses.url)
```

`group_key`/`label`/`confidence_min`/`confidence_max`/`track_id`는 **같은 인스턴스 하나**가 모두 만족해야 하는 조건이다.

```python
ds.samples(group_key="road_obj_ma", label="sedan", confidence_max=0.5)   # 신뢰도 낮은 것만
ds.samples(group_key="road_obj_ma", track_id=102)                        # 특정 track만
```

`split`/`tags`/`meta`는 인스턴스가 아니라 **샘플 자체의 속성**으로 따로 걸린다.

```python
ds.samples(group_key="road_obj_ma", label="sedan", split="train", tags=["night"])
```

세션 상한(기본 2000)을 넘으면 나눠서 만든다.

```python
for i in range(0, len(ids), 500):
    ses = ds.create_annotation_session(ids[i:i + 500], wait=False)   # 기다리지 않고 연달아
```

**나누기를 서버에 맡기는 세션 계획**(서버 이미지 `0.1.29`+). 위처럼 앞에서부터 자르면 한 시퀀스(영상)가 두 세션에 갈리거나, 한
세션 안에 파일 이름이 겹쳐 세션이 `failed` 가 된다. 세션 계획은 explorer 필터에 걸린 샘플을 시퀀스 단위로 정렬하고 그 제약을
지키는 묶음으로 나눠 돌려준다. 세션을 만들지 않는 읽기라 `viewer` 도 부를 수 있고, SDK 메서드가 없어 저수준으로 부른다.

```python
from urllib.parse import quote

LABELS = [{"group": "det", "label": "Face", "components": ["bounding_box"]}]   # 6.2 의 extra_labels 와 같은 모양
plan = ds._client._post(
    f"/datasets/{ds.dataset_id}/versions/{quote(ds.version, safe='')}/annotation-sessions/plan",
    json={"filter": {"tags": ["review"]}, "order_by": ["file_name"], "chunk_size": 500}).json()

for ch in plan["chunks"]:
    ids = [it["sample_id"] for it in plan["items"][ch["start"]:ch["start"] + ch["count"]]]
    ds.create_annotation_session(ids, extra_labels=LABELS, wait=False)   # 묶음마다 같은 라벨
```

- `filter` 는 explorer 요청 본문과 같은 모양이다(`offset`·`fields` 는 `400`). `order_by` 는 시퀀스 **안**의 순서로 `file_name`(이미지
  key 의 마지막 조각, `frame_9` < `frame_10` 처럼 숫자를 아는 비교)·`meta.<키>` 를 1~3 개, 생략하면 `["file_name"]` 이다. 시퀀스
  (`meta.sequence_id`)가 늘 첫 정렬 키이고, 시퀀스가 없는 샘플은 뒤에 온다. `chunk_size` 는 1 이상 서버 세션 상한(`session_cap`) 이하,
  생략하면 상한이다.
- 응답: `matched`(필터에 걸린 수)·`items`(정렬된 전체 — `sample_id`·`sequence_id`·`file_name`·`sort`)·`chunks`(`start`·`count`·
  `sequences`·`first`·`last`·`split_sequences`)·`excluded_by_open_sessions`(열린 세션이 잡은 샘플의 세션별 개수)·`unsendable`
  (`sample_id`·`reason`)·`missing_sort_key`(정렬 값이 없어 맨 뒤로 간 행 수)·`total`(`items` 수)·`session_cap`(서버 세션 샘플 상한)·
  `chunk_size`(이 계획이 쓴 묶음 크기).
- 빠지는 샘플: 열린 세션이 잡은 샘플, 세션 준비가 실패시킬 샘플 — `no_image`·`no_dimensions`·`url_too_long`(서명한 이미지 URL 이
  1024 자 초과, key 를 줄인다)·`invalid_location`·`duplicate_file_name`(같은 시퀀스 안 파일 이름 겹침 — 그 이름의 행을 **전부** 뺀다).
  크기가 0 이하인 샘플은 빠지지 않는다 — 세션은 열리지만 그 샘플의 annotation 은 CVAT 으로 가지 않으므로 `ds.backfill_dims()` 로
  먼저 고친다.
- 묶음은 시퀀스를 가르지 않는다. 시퀀스 하나가 혼자 `chunk_size` 를 넘을 때만 잘라 `split_sequences` 에 싣는다(그 경계에서 트랙이
  끊긴다).
- **계획은 스냅샷이다.** 세션 생성이 `409`(겹침)·`400`(삭제된 샘플 등)이면 남은 묶음을 보내지 말고 계획을 다시 부른다. 계획은
  라벨을 보지 않으므로 묶음마다 같은 `extra_labels`·`groups` 를 보낸다.
- 필터에 걸린 수가 10,000 을 넘으면 `400` `code: "plan_too_large"`(`matched` 필드) — 필터를 좁힌다. sealed 버전 `409`, CVAT 미구성
  `503`.

> 대상을 좁히면 CVAT에 보내는 이미지가 줄어 준비도 빨라진다. 다만 **한 샘플의 편집형 컴포넌트는 전부 나간다** — `label="sedan"`으로 골라도 그 샘플의 다른 인스턴스와 차선 등이 함께 보인다(그리는 화면에서 맥락이 필요하기 때문). 특정 그룹만 보이게 하려면 `groups=["road_obj_ma"]`를 함께 준다.

### 6.4 편집 결과 반영

작업자가 CVAT에서 편집한 뒤 결과를 Draft로 당겨온다.

```python
summary = ses.pull()
print(summary)
```

| 키 | 뜻 |
|---|---|
| `updated_samples` | annotation이 실제로 바뀐 샘플 수 |
| `created_instances` | CVAT에서 새로 그려 생긴 인스턴스 |
| `removed_instances` | CVAT에서 지워져 사라진 인스턴스 |
| `updated_components` | 좌표 등이 바뀐 컴포넌트 |
| `deleted_components` | 지워진 컴포넌트 |
| `updated_meta_samples` | 글 칸 태그로 그 버전의 `meta`가 실제로 바뀐 샘플 수(서버 이미지 `0.1.30`+, 0 이면 키가 없다) |
| `imported_tracks` | 들인 CVAT 트랙 수(서버 이미지 `0.1.27`+) |
| `rejected_tracks` | 들이지 못한 CVAT 트랙 수, 사유는 `warnings`(서버 이미지 `0.1.27`+) |
| `warnings` | 반영되지 않은 것들의 사유 |

> **CVAT에서 반드시 `Save`(Ctrl+S)를 눌러야 한다.** 편집만 하고 저장하지 않으면 서버에 올라가지 않아 `pull()`이 전부 0을 돌려준다.

- `pull()`은 **여러 번 호출해도 안전하다.** 작업 도중에 중간중간 불러도 되고, 편집이 없으면 전부 0이다.
- `pull()`은 도형을 반영할 때 샘플의 `meta`를 쓰지 않는다 — 그래서 그 사이 다른 곳에서 고친 `meta`를 옛 값으로 되돌리지 않는다. 예외는 세션을 만들 때 준 글 칸 태그 항목([6.2](#62-세션-생성))의 `meta` 한 칸뿐이다.
- 한 프레임의 도형을 전부 지우면 그 샘플의 그 그룹은 이 버전에서 빈다. 공유 원본(적재한 GT)이 있어도 반영된다(서버 이미지 `0.1.29`+).
- **같은 CVAT `group` 으로 묶은 새 도형은 인스턴스 하나가 된다**(서버 이미지 `0.1.29`+). nexus 신원이 없는 새 도형은 `group` 번호(0 이
  아닌 값)가 같으면 인스턴스 하나로 묶이고 도형마다 구성요소 하나가 된다 — 상자와 skeleton, 상자와 마스크를 같은 물체로 묶을 때
  CVAT 에서 Group(G) 으로 묶고 저장한다. 인스턴스 `label` 은 라벨의 인스턴스 라벨(`instance_label`, 없으면 라벨 이름)이다.
  - 묶지 않는 경우는 `warnings` 에 한 줄 남는다: 인스턴스 라벨이 갈리면 도형마다 각자, 같은 구성요소 키가 둘 이상이면 그 도형들만
    각자, 같은 번호가 다른 그룹 키에 걸치면 그룹 키마다 따로.
  - 이미 신원이 있는(한 번 들인) 도형과 같은 번호의 새 도형은 기존 인스턴스에 합류하지 않고 새 인스턴스가 된다. 이미 들여 id 가
    되쓰인 도형은 다시 가져와도 묶이지 않는다.
  - 묶인 인스턴스를 CVAT 에서 다른 라벨로 바꾸려면 대상 라벨의 skeleton 도 `extra_labels` 로 선언해 두어야 점이 따라간다.
- **들이지 않는 도형은 종류별로 경고한다.** 새로 그린 도형 중 ellipse·cuboid·skeleton 이 아닌 points 등은 「CVAT 도형 N개를 들이지
  않았다(unsupported_type: …)」, 형식 오류 도형은 도형마다 한 줄과 끝에 「CVAT 도형 N개가 형식 오류라 들이지 않았다」 한 줄이 `warnings` 에 남는다. 들이는
  종류는 rectangle·polygon·polyline·skeleton·mask 다.
- **mask 도형**은 픽셀로 비교해 반영한다 — 같은 픽셀이면 CVAT 이 경계를 다시 잘라 돌려줘도 쓰지 않는다. 새로 그린 마스크는 새
  인스턴스의 `mask` 구성요소가 되고, 경계가 이미지 밖이면 이미지 범위로 자른다. 마스크 트랙은 들이지 않는다.
- **도형 종류를 바꾼 도형은 반영하지 않는다.** 신원(`nexus_instance_id`)이 남은 도형의 종류가 원본 구성요소와 다르면(주석 파일을
  고쳐 올린 경우 등) 기하를 반영하지 않고 원본을 유지하며 `warnings` 에 한 줄 남긴다(라벨 변경은 반영된다). CVAT 화면의 종류 변환
  (다각형 → 마스크 등)이 신원을 남기지 않으면 이 규칙에 걸리지 않고, 옛 도형은 지워진 것으로·새 도형은 새 인스턴스로 들어온다.
  종류를 바꾸려면 옛 도형을 지우고 새로 그린다.
- **다른 그룹의 라벨로 바꾼 도형은 반영하지 않는다.** 옮겨 간 그룹에 같은 id 의 인스턴스가 있어도 합치지 않고 원래 인스턴스를
  남기며 `warnings` 에 한 줄 남긴다. 다른 그룹으로 옮기려면 지우고 새로 그린다.
- **한 버전 안에서 한 그룹의 컴포넌트 이름은 한 타입이다.** CVAT 에서 들인 구성요소가 그 버전에서 직접 관측한 같은 이름과 종류가 다르면
  그 샘플은 `warnings` 에 「반영 실패」로 남고, 반영하지 못한 편집이라 `force` 없는 `close()` 가 `409` 다 — CVAT 에서 고친 뒤 다시 가져온다.
- **annotation 규칙([5.1](#51-annotation-모양과-서버의-쓰기-규칙)의 `annotation_invalid`)을 어기는 편집은 거절하지 않고 걸러 쓴다**(서버 이미지 `0.1.40`+). 위반인 새 구성요소는 저장된 값으로 되돌리거나(같은 id 의 저장 행에 같은 키가 있을 때) 빼고, 그룹 규칙을 어기는 행(`container` 에 구성요소가 둘 이상이거나 타입이 다른 행, id 가 겹친 행)은 새 행이면 빼고 저장 행과 짝지어진 행이면 저장 행으로 되돌린 뒤 `warnings` 에 싣는다. 같은 `id` 가 둘 이상인 옛 그룹에서 그 `id` 의 행을 고쳐 위반이 생기면 그 그룹은 저장된 값 그대로 둔다(그 그룹의 맞는 편집도 반영하지 않는다). 무엇이든 되돌리거나 뺐으면 반영하지 못한 편집이라 기준시각을 앞당기지 않는다 — `force` 없는 `close()` 가 `409` 이고 `warnings[0]` 이 `force=True` 를 안내한다. CVAT 에서 그 도형을 고치거나 지우고 다시 가져오면 풀린다.
- `warnings`를 버리지 말 것 - "CVAT에서 지웠는데 annotation에 남아 있다"의 이유가 대개 여기 있다. 일부 샘플 반영 실패도 예외가 아니라 이 목록으로 온다.

### 6.5 종료 - `close`와 `delete`는 다르다

```python
ses.close()                 # 샘플 잠금만 풀고 CVAT project는 남긴다
ses.close(force=True)       # 미반영 편집을 버리고 닫는다 (그냥 close()는 409)
ses.delete()                # CVAT project까지 완전 삭제 - 되돌릴 수 없다
```

| | close | delete |
|---|---|---|
| 샘플 잠금 | 해제 | 해제 |
| CVAT project | **보존** | **삭제**(이미지 사본·미반영 편집까지) |
| 권한 | `editor` 이상 (로봇도 된다) | **사람** `editor` 이상 — 로봇 계정은 403 ([6.1](#61-시작-전-확인)) |
| CVAT 연결 | 없어도 동작 | 없어도 동작(project 삭제만 건너뜀) |

`close()`는 아직 당겨오지 않은 편집이 있으면 `NexusError(409)`로 막는다. 먼저 `pull()`을 부르거나, 그 작업을 버릴 생각이면 `force=True`를 준다. CVAT을 조회할 수 없으면 "미반영 여부를 모름"으로 보고 막지 않는다 — CVAT이 죽었을 때 세션을 못 닫으면 샘플이 영구히 잠기기 때문이다.

### 6.6 진행 중인 세션 찾기 / 이어받기

세션은 파이썬 프로세스와 무관하게 서버에 남아 있다. 스크립트를 껐다 켜도 이어받을 수 있다.

```python
for s in nx.annotation_sessions():                  # 전역, 기본은 진행 중인 것만
    print(s.session_id, s.status, s.dataset_name, s.version, s.url)

ses = nx.annotation_session("019fd94f-...")         # id로 다시 잡기
nx.annotation_sessions(status="all", mine=True)     # 이력 포함 / 내가 만든 것만
ds.annotation_sessions()                            # 이 dataset·version의 것만
```

목록은 한 번에 최대 50건만 돌려준다(`limit=`으로 200까지). 자동으로 다음 페이지를 받지 않으므로 세션이 많으면 `status=`·`dataset_id=`로 좁힌다.

목록으로 만든 객체는 `has_unimported_changes`가 항상 `None`이다(세션마다 CVAT 조회가 필요해서). 필요하면 `s.refresh()` 후 읽는다.

**세션을 연 사람.** 세션 API 응답(`GET /annotation-sessions` 목록·단건)의 `created_by` 는 계정 id 이고, `created_by_email` 은 **만든 본인과 관리자에게만** 실린다(그 밖에는 키가 없다, 서버 이미지 `0.1.38`+). SDK 의 세션 객체에는 이 둘의 속성이 없다 — HTTP 응답에서 읽는다. CVAT 쪽에서는 project 설명이 `nexus session <session_id> (dataset <dataset_id>, version <version>, opened by <이메일>)` 이다 — 그 project 를 볼 수 있는 CVAT 사용자 모두에게 보인다. CVAT 에 남은 project 의 `session_id` 로 `nx.annotation_session(id)` 를 부르면 nexus 쪽 상태가 나오고, `NexusError(404)` 면 nexus 에 기록이 없는 project 다.
**`None`은 '없음'이 아니라 '모름'이다.**

### 6.7 알아둘 것

- CVAT으로 나가는 컴포넌트는 `bounding_box`/`polygon`/`polyline`/`keypoint_2d`/`mask` **5종뿐**이다. 3D(`cuboid_3d` 등)·classification·scalar는 편집 대상이 아니며 **그대로 보존**된다.
- keypoint `visibility` 는 CVAT 의 점 플래그 둘로 오간다(서버 이미지 `0.1.34`+). 보낼 때 0 이하와 3 은 `outside`, 0 초과 1 이하는 `occluded`, 1 초과는 보임(값이 없으면 보임)이다. 가져올 때 플래그를 바꾸지 않은 점은 원본 값(소수 포함)을 그대로 두고, 바꾼 점과 새로 그린 점은 `outside` 0·`occluded` 1·보임 2 로 적는다. `0.1.33` 이하 서버가 연 세션은 1 보임·2 가림 규약으로 보낸 것이라 새 서버에서 가져오면 1 과 2 가 바뀌어 적힌다 — 서버를 올리기 전에 가져오고 닫는다.
- 같은 버전 안에서 한 샘플은 하나의 활성 세션(`creating`·`open`)에만 속할 수 있다. 겹치면 세션 생성이 `409`로 거부되고(준비 중인 세션 포함, 서버 이미지 `0.1.21`+), 해당 세션을 `close()`하면 풀린다. 세션이 잡은 샘플은 그 버전에서 뺄 수도 없다(`unlink_samples` 가 `409` `samples_in_open_session`).
- sealed 버전에는 세션을 만들 수 없다.
- 세션 삭제는 CVAT project를 통째로 지우므로 **회수하지 않은 편집도 함께 사라진다.**

### 6.8 전체 예제

```python
import nexus as nx
nx.connect()

ds = nx.Dataset.load_or_create("my-dataset", version="v0")
ids = [r["sample_id"] for r in ds.list_samples(max_samples=20)]

# 편집 전 annotation을 남겨둔다 - 나중에 무엇이 바뀌었는지 대조할 근거
before = {sid: ds.get_sample(sid) for sid in ids}

ses = ds.create_annotation_session(ids)
print("CVAT에서 편집하세요:", ses.url)

# --- 작업자가 CVAT UI에서 편집하고 반드시 [Save] ---

summary = ses.pull()
print(summary)

for sid in ids:
    if ds.get_sample(sid) != before[sid]:
        print("변경됨:", sid)

ses.close()
```

## 7. 버전 관리
### 7.1 Draft 버전
처음 버전 생성 시 Draft 상태이며 자유롭게 수정 가능한 작업 중 상태이다. 

**버전 이름 규칙.** 버전을 만드는 모든 경로(`load_or_create`·`fork`·`Subset.to_version`·`clone`·적재 중 자동 생성)가 같은 규칙으로 검사한다.
- `%`·백슬래시·ASCII 제어문자가 들어 있거나, UTF-8로 961바이트를 넘거나, 비어 있거나 공백뿐이거나, `.`·`..`이면 `400`이다(seal 스냅샷의 CAS key가 될 수 없거나 URL로 가리킬 수 없는 이름).
- `/`·`#`·`?`·공백·한글은 쓸 수 있다.
- **같은 dataset 안에서 `/`와 `_`만 다른 두 이름(`a/b`와 `a_b`)을 함께 만들고 둘 다 seal 할 수 있다**(서버 이미지 `0.1.42`+). `0.1.41` 이하는 만들기와 seal 을 `409`(seal 은 `seal_key_collision`)로 막았다 — 그런 쌍을 만든 뒤 `0.1.41` 이하로 되돌리면 둘째 버전의 seal 이 다시 `409` 이므로, 되돌린 동안에는 다른 이름으로 fork 해 seal 한다.

**버전 설명**(서버 이미지 `0.1.21`+). 버전 생성 HTTP 본문(`POST /datasets/{id}/versions`)에 선택 필드 `description`을 줄 수 있다(SDK의 `load_or_create`·`fork`에는 버전 설명 인자가 없다 — `load_or_create(description=)`은 dataset 을 새로 만들 때의 dataset 설명이다. 버전 설명은 만든 뒤 `ds.set_description()`으로 쓴다, §7.7). fork는 원본 버전의 설명을 **복사하지 않는다**. clone(§7.6)은 원본 버전의 설명을 복사한다.

이 상태에서 할 수 있는 일:
- 샘플 추가/등록, Annotation 추가, 버전 삭제(열린 CVAT 세션이 있으면 `409` — [8.3](#83-삭제-정책))
- 같은 Dataset의 다른 버전에서 샘플 재사용(재적재 없이 연결)
```python
ds.link_samples([sid1, sid2], from_version="v0")   # v0 에서 보이는 meta·태그·split·annotation 을 함께 가져온다
# {'linked': 2, 'skipped': 0, 'had_residue': 0}
ds.unlink_samples([sid1, sid2])                     # 연결 해제(샘플 자체·다른 버전은 유지) → {'removed': 2, 'had_residue': 0}
                                                    # 서버 이미지 0.1.36 이하는 {'removed': 2} 만
```
- **다른 버전에 링크된 샘플을 넣으려면 `from_version`(같은 dataset 의 버전 이름)이 필요하다.** 없으면 `NexusError(status_code=400, code="from_version_required")` 이고 아무것도 링크하지 않는다. `e.needs_origin` 에 `[{"sample_id", "versions"}]`(샘플마다 그 샘플이 든 버전)가 실린다 — `sample_id` 순 앞 1,000 개 샘플과 샘플마다 앞 100 개 버전까지이고, 걸린 샘플 전체 수는 응답 본문의 `needs_origin_total` 이다(SDK 예외에는 그 속성이 없고, 같은 수가 `e.server_message` 맨 앞에 「N 건」으로 실린다). 한 호출의 출처는 하나다 — 보낸 샘플은 모두 `from_version` 의 멤버여야 하고(이미 이 버전에 있는 샘플은 예외) 아니면 `400`, 출처가 대상과 같아도 `400` 이다. sealed 버전도 출처가 된다. 가져온 annotation 의 컴포넌트 타입이 이 버전의 관측과 부딪치면 `400`(code 없음)이고 아무것도 링크하지 않는다.
- 이미 이 버전에 있는 샘플은 건너뛰고 `skipped` 에 센다(그 편집은 그대로다 — 덮어쓰려면 뺀 뒤 다시 넣는다). 어느 버전에도 링크되지 않은 샘플은 `from_version` 없이 넣는다. 그 값은 마지막으로 공유 상태였을 때의 값이라 보장하지 않는다.
- **버전에서 뺀 샘플의 그 버전 편집(meta·태그·split·annotation)은 사라진 것으로 본다** — 다시 넣어도 되살아나지 않는다. 다시 넣은 샘플은 `from_version` 을 주면 그 버전의 값, 다른 버전 어디에도 없으면 공유 값이다. `had_residue` 는 그런 기록이 있던 수다. 열린 CVAT 세션(`creating`·`open`)이 잡은 샘플이 있으면 `unlink_samples` 가 `409`(`code == "samples_in_open_session"`)이고 아무것도 빼지 않는다.
- 서버 이미지 `0.1.36` 이하는 `from_version` 을 무시하고, `link_samples` 가 `{}` 를 돌려준다.
- 다른 Dataset의 샘플 재사용(Sample은 Dataset 범위 객체라 직접 링크가 아닌 복사)
```python
ds.import_samples(source_dataset_id, "v0", [sid1, sid2])
```
복사된 Sample은 이후 원본과 독립적으로 관리된다. `ds.samples()`로 조회한 결과를 그대로 옮기는 패턴:
```python
source = nx.Dataset.load_or_create("source-dataset", "v0")
people = source.samples(label="Person")           # 조건에 맞는 샘플 검색(전체, 자동 페이지네이션)

target = nx.Dataset.load_or_create("target-dataset", "v0")
ids = [s["sample_id"] for s in people]             # samples()의 dict에서 sample_id만 뽑는다
for i in range(0, len(ids), 10_000):               # 한 호출 10,000 개까지
    target.import_samples(source.dataset_id, source.version, ids[i:i + 10_000])
```
- **한 호출의 `sample_ids` 는 중복을 뺀 뒤 10,000 개까지다**(서버 이미지 `0.1.33`+, 넘으면 `400`). 한 호출은 전부 또는 없음이라, 나눠 부르다 실패하면 그 묶음만 다시 보낸다. 버전 전체를 옮기려면 clone(§7.6)을 쓴다.
- **복사 도중 원본 샘플이 지워지면 요청 전체가 `400`이고 아무것도 복사되지 않는다**(서버 이미지 `0.1.23`+). 서버가 원본 샘플을 잠근 뒤 Asset을 읽으므로, 삭제된 원본의 CAS 객체를 가리키는 샘플이 만들어지지 않는다. 그 잠금이 요청이 끝날 때까지 유지되어, 그동안 같은 원본 샘플의 수정(태그·크기 보정·삭제 등)은 기다린다.
- 새 샘플의 meta·태그·split 은 원본 버전에서 보이는 값이다. 가져오는 도중 대상 버전이 sealed 가 되면 `409`, 원본 샘플이 그 사이 원본 버전에서 빠졌으면 `400` 이다.
- 옮기는 annotation 에 한 그룹의 한 컴포넌트 이름이 두 타입으로 들어 있거나 대상 버전에서 직접 관측한 타입과 다르면 `400`(code 없음)이고 아무것도 복사하지 않는다([5.1](#51-annotation-모양과-서버의-쓰기-규칙)의 한 이름·한 타입).
- annotation 규칙 검사(`annotation_invalid`, 서버 이미지 `0.1.40`+)는 하지 않는다. 저장된 행을 그대로 옮기는 복사라서이고, fork·clone·`from_version` 링크도 같다 — 그래서 `container`로 선언된 그룹에도 규칙에 어긋난 옛 행이 들어올 수 있다(`ds.find_invalid_annotations()`로 찾는다).

### 7.2 seal — 버전 잠금
검수가 끝난 draft 버전을 봉인해 불변 상태로 전환한다(draft → sealed, 단방향 - 되돌릴 수 없음). seal 시 annotation을 NDJSON 스냅샷으로 CAS에 박제하고 manifest hash를 기록한다. 스냅샷의 CAS key에는 버전 id와 내용 해시가 들어가 버전마다 따로다(서버 이미지 `0.1.24`+, [architecture.md 6.2](architecture.md#62-shard-기반-저장)).

```python
ds.seal()                       # 이미 sealed면 서버 409(NexusError) 전파 — 저장 위치가 겹치는 sealed 버전(§7.1)이 있어도 409
ds.seal(if_sealed="ignore")     # 이미 sealed면 현재 상태 그대로 반환(멱등 — 재실행 편의)
ds.seal(description="검수 완료, 2026-10 학습용")   # 버전 설명과 함께 seal (SDK `0.1.20`+, 서버 이미지 `0.1.21`+)
```
- `description`은 **seal이 성공할 때만** 저장된다. `if_sealed="ignore"`로 불렀는데 이미 sealed인 버전이면 준 `description`은 적용되지 않는다 — 그때는 `ds.set_description()`(§7.7)을 쓴다.
- **동시 seal 상한과 대기**. 서버는 파드마다 동시에 도는 seal·fork 수에 상한(`seal.maxConcurrent`, 기본 1)을 둔다.
  - 서버 이미지 `0.1.33`+: 자리가 없으면 seal을 작업 줄에 세우고 `202`(`{"job", "version"}`)로 답한다. 같은 버전의 작업이 이미 있으면 그 작업이다. SDK `0.1.26`+의 `ds.seal(wait=600, block=True)`(기본)는 작업이 끝날 때까지 최대 `wait`초 기다려 sealed 버전을 돌려주고, 넘기면 `nx.NexusVersionJobPending`(`job_id`·`job`)이다 — seal은 서버에서 계속 돈다. 작업이 실패·취소되면 `NexusError(status_code=409)`. `block=False`면 `202` 본문을 그대로 돌려준다. `fork`·`load_or_create(fork_from=)`도 같다. **SDK `0.1.25` 이하는 `202` 본문을 끝난 결과로 받는다** — 서버를 올릴 때 SDK도 올린다. 작업 목록·진행률은 `GET /api/v1/version-jobs`, 하나는 `client.get_version_job(job_id)`.
  - 서버 이미지 `0.1.21`~`0.1.32`: 상한이 차 있거나(`seal_busy`) 같은 버전의 seal이 이미 돌고 있으면(`seal_in_progress`) seal을 시작하지 않고 `429`(`Retry-After: 10`)로 답한다. `ds.seal(wait=600)`(SDK `0.1.20`+)은 이 `429`를 최대 `wait`초 기다리며 다시 보내고, 넘기면 `NexusError(status_code=429)`다. `wait=0`이면 기다리지 않는다.
- **seal은 연결이 끊겨도 서버에서 끝까지 돈다**(서버 이미지 `0.1.21`+). 프록시가 응답 대기 상한으로 연결을 끊어 `502`/`504`를 받았더라도 seal은 멈추지 않으므로, 그 버전의 상태를 조회해 sealed가 됐는지 확인한다. 아직 도는 중이면 버전 조회(`GET /datasets/{id}/versions/{v}`·목록)에 `"seal_in_progress": true`와 시작 시각 `seal_started_at`이 실리고, 진행 중이 아니면 두 키가 없다(서버 이미지 `0.1.25`+). 서버 교체(SIGTERM) 중에 끊긴 seal은 그 파드가 작업을 줄로 되돌리고 다른 파드(또는 새 파드)가 이어 돌린다 — 그동안 버전은 draft로 보인다(서버 이미지 `0.1.33`+).
- **CAS 업로드가 전송 중에 손상되면 seal이 실패한다**(서버 이미지 `0.1.23`+). 서버는 스냅샷을 올릴 때 본문 해시를 함께 보내 CAS가 저장 전에 대조하게 하고, 다르면 seal은 nexus의 `502`(본문 `cas error: ... InvalidDigest`)로 끝나며 버전은 **draft로 남는다**. 일시적인 손상이면 다시 `ds.seal()`하면 된다. 프록시가 낸 `502`와 구별하려 애쓸 필요는 없다 — 어느 쪽이든 버전 상태를 조회해 sealed면 끝난 것이고, draft면 다시 seal한다.
- **읽기 타임아웃.** SDK의 기본 읽기 타임아웃은 120초다. seal이 그보다 오래 걸리는 대규모 버전은 `nx.connect(timeout=(10, 1800))`처럼 읽기 쪽 초를 늘린다. 타임아웃이 나도 seal은 서버에서 계속되고(위) SDK는 이 타임아웃을 다시 보내지 않으므로, 실패로 단정하지 말고 `ds.seal(if_sealed="ignore")`로 다시 부르거나 버전 상태를 확인한다.
- **HTTP 오류 `code`**(`POST /datasets/{id}/versions/{v}/seal`). 응답 본문 `{"error": ..., "code": ...}`의 `code`로 분기한다.

  | 상태 | `code` | 뜻 |
  |---|---|---|
  |`409`|`already_sealed`|이미 sealed인 버전|
  |`409`|`seal_key_collision`|seal 저장 위치가 같은 다른 sealed 버전이 있음(§7.1, 서버 이미지 `0.1.41`까지)|
  |`409`|`version_preparing`|준비 중(`preparing`)·실패(`failed`) 버전(서버 이미지 `0.1.33`+)|
  |`429`|`seal_busy`|이 파드의 동시 seal 상한이 참. 시작하지 않았음(서버 이미지 `0.1.32`까지)|
  |`429`|`seal_in_progress`|같은 버전의 seal이 이미 돌고 있음(정상 경로에서는 서버 이미지 `0.1.32`까지)|

  이 `code`는 서버 이미지 `0.1.21`+에만 있다. SDK에서는 `NexusError.code`로 읽는다(SDK `0.1.22`+).
- seal 응답의 버전에는 `sample_count`가 실린다(서버 이미지 `0.1.24`+, [7.3](#73-sealed-버전)).
- seal 이후로는 해당 버전에서 샘플 추가/삭제/annotation·meta·태그 수정 및 버전 삭제 동작이 전부 막히고(409 — 버전 삭제의 응답 코드와 관리자 HTTP 예외는 §8.3), to_df()로 학습 소비가 가능해진다.
- 수정하고 싶으면 새 버전으로 `fork`(§7.5) 해서 새로운 draft 버전을 만든다.

### 7.3 Sealed 버전
Seal 하면 그 시점 상태로 불변 스냅샷이 된다. 이후:
- 샘플 추가/삭제, Annotation 수정, meta 일괄 쓰기([5.4](#54-meta-일괄-쓰기--set_valuesupdate_meta)), 샘플 태그, 크기 보정(`backfill_dims`), `set_keypoint_info`, 에셋 붙이기(`set_assets`), 스키마 항목 지정 삭제, 버전 삭제 불가(409). 다른 버전에서 고친 meta·태그·split 은 이 버전의 조회에 보이지 않는다
- 에셋은 버전 사이에 공유된다 — 같은 샘플이 든 다른 draft 에서 새 role 을 붙이면 이 버전의 조회에도 보인다(seal 스냅샷은 그대로). sealed 버전에 든 샘플의 기존 role 은 `overwrite` 여도 덮지 못한다(`asset_write_rejected`, 사유 `sealed_role`)
  - **버전 삭제 예외**: 관리자만 `?confirm=<버전>` 과 `?confirm_dataset_name=<데이터셋명>` 을 함께 주면 지울 수 있다(되돌릴 수 없음, SDK는 `ds.delete(confirm=..., confirm_dataset_name=...)`, [8.3 삭제 정책](#83-삭제-정책) 참조).
- `to_df()`로 소비할 수 있다.
- **버전 응답에 `sample_count`가 실린다**(서버 이미지 `0.1.24`+). 버전 조회·목록·설명 수정·seal 응답에서 sealed 버전에는 seal 때 저장한 샘플 수(삭제되지 않은 샘플)가 있고, draft 버전에는 필드가 없다(필요하면 `client.count_samples(..., exact=True)`로 센다). `len(ds)`가 이 값을 쓴다([4.8](#48-fiftyone-식-조회와-집계)). 이 수는 API 조회(manifest 조회의 `sample_count` 포함)와 같은 수이고 스냅샷의 수(shard manifest 의 `total_samples`)와 다를 수 있다 — 샤드를 만든 뒤 seal이 끝나기 전에 지워진 샘플은 스냅샷에만 있고, 그 사이 더해진 샘플은 저장된 수에만 있을 수 있다. 서버 이미지 `0.1.23` 이하가 seal한 버전은 `0.1.24` 기동 때 마이그레이션이 채우고, 저장된 값이 없는 sealed 버전은 필드가 빠진다(`len(ds)`는 그때 센다).
- 수정이 필요할 경우 `fork`해서 새 Draft 버전을 생성하여 작업한다(§7.5).

### 7.4 DataFrame 변환
`ds.to_df()`는 sealed 버전의 GT annotation 스냅샷(NDJSON)을 pandas DataFrame으로 로드한다(draft 버전은 아래 「draft 버전의 `to_df()`」).  
각 행 = 한 샘플 = `{sample_id, meta, <group_key>:[instances...]}`.  
seal 시 이 스냅샷은 여러 NDJSON 샤드로 나뉘어 CAS에 저장되고, nexus는 그 샤드들의 위치를 가리키는 manifest만 갖고 있다.  
`to_df()`는 nexus 서버에 manifest만 한 번 조회한 뒤, 실제 annotation 데이터(샤드 NDJSON)는 CAS에서 직접 다운로드해 DataFrame으로 조립한다 - 대량의 annotation을 읽어도 nexus 서버에 부하가 몰리지 않는다.  
읽기만 하는 워커는 dataset id를 알면 `nx.Dataset.open(dataset_id, version)`으로 연다 — `load_or_create`와 달리 아무것도 만들지 않고, 없으면 `NexusError`(`status_code=404`)다. 접속된 CAS 클라이언트가 필요하면 `nx.cas_client()`를 쓴다.

```python
df = ds.to_df()                              # 모든 group_key
df = ds.to_df(groups=["seatbelt", "bkp_gt"]) # 지정 그룹만
ds.to_df(path="gt.jsonl")                    # 파일로도 저장(+ df 반환) — csv/json/jsonl/parquet
for chunk in ds.to_df(chunksize=1000):       # 대규모 — 샤드 단위 스트리밍 이터레이터
    ...

import requests

for _, row in df.iterrows():
    image_bytes = requests.get(row["meta"]["filename"]).content   # 이미지는 URL로 받아옴(서명 없는 GET)
    instances = row.get("det", [])
    train(image_bytes, instances)
```
- `meta.filename`의 URL은 서명 없이 받는다. CAS가 익명 읽기를 허용하지 않는 배포에서는 `403`이다 — 그때는 CAS 자격증명으로 서명해(S3 호환 SigV4) 받는다.

DataFrame에는 annotation과 이미지 경로(`meta.filename` — 적재 때 meta 를 직접 주지 않았을 때 SDK 가 채운다)만 담기고, 이미지 바이트 자체는 안 담긴다 - 필요하면 그 경로에서 따로 받는다.  
대용량 데이터의 경우 ds.to_df(chunksize=1000)으로 한 번에 다 메모리에 올리지 않고 나눠 처리할 수 있다.

**draft 버전의 `to_df()`**(SDK `0.1.24`+). draft 에는 스냅샷이 없으므로 explorer 를 1,000 행씩 읽어 sealed 와 같은 모양의 행
(`sample_id`·`meta`·그룹 배열)을 낸다. 이 경로는 annotation 이 nexus 서버를 지나므로 sealed 보다 서버 부하가 크다.

- explorer 에만 있는 `split`·`tags`·`created_at`·`image_url`·`thumbnail_url` 은 열에서 뺀다. `groups=` 에 이 이름과 같은 그룹이
  있으면 그 열은 `None` 이다.
- `meta` 는 읽는 시점의 현재 값이고(sealed 는 seal 때의 사본) 읽는 동안의 편집이 섞일 수 있어 핸들당 한 번 `RuntimeWarning` 을 낸다.
- `chunksize` 가 없으면 `sample_id` 오름차순(sealed 와 같은 순서)으로 모아 내고, 있으면 서버 순서(`sample_id` 내림차순) 그대로 청크를
  흘린다. `chunksize` 가 양수가 아니거나 `path` 와 함께 주면 서버를 부르기 전에 `ValueError` 다.
- 샘플 300,000 개(인스턴스 1,200,000 개) draft 버전의 `to_df()` 는 약 0.6 분(34~40 초) 걸렸다(서버·PostgreSQL 18·SDK 를 한 대 — 14 코어, 메모리
  32 GB — 에서 돌린 측정, explorer 응답 약 1.36 MB / 1,000 행, SDK 프로세스 메모리 증가 약 2 GB). 같은 버전을 seal 한 뒤의 `to_df()` 는 22 초였다.
- **운영자가 draft 대량 읽기를 껐으면**(차트 값 `explorer.draftBulkReadEnabled: false`, 서버 이미지 `0.1.29`+) draft 의 `to_df()`·
  `iter_samples()`·`samples()`(기본 `include_annotations=True`)·`shuffle()`·`sort_by()`·`fingerprint()` 가 `NexusError`(`status_code=403`,
  `code == "draft_bulk_read_disabled"`, 「운영자가 draft 대량 읽기를 껐습니다 — sealed 버전을 쓰십시오」)다. 다시 보내지 않는다 —
  sealed 버전을 읽는다. 서버는 표시 헤더만 보므로, SDK 가 표시를 붙이지 않는 id·projection 읽기(`include_annotations=False`·
  `values()`)는 막히지 않고, 다른 경로인 `Subset` 읽기·개수·facet 도 막히지 않는다.

**읽은 내용의 지문 — `ds.fingerprint()`**(SDK `0.1.24`+). draft 에서 읽어 학습한 데이터가 나중에 seal 한 버전과 같은지 대조할 때 쓴다.

```python
fp_draft = ds.fingerprint()                 # draft: explorer 를 읽어 계산 → "nxfp1:<blake3 hex>"
df = ds.to_df()                             # chunksize 없이 읽으면 df.attrs["nexus_fingerprint"] 에도 같은 값
ds.seal()
assert ds.fingerprint() == fp_draft         # sealed: 스냅샷으로 계산 — 그 사이 바뀐 것이 없으면 같다
```

- 행 순서·키 순서를 보지 않고 `meta` 가 없는 것과 `{}` 를 같게 보므로 같은 내용이면 출처와 무관하게 같은 값이다. `groups=` 는
  `to_df(groups=)` 와 같게 줄인 행으로 계산한다. pandas 가 필요 없다.
- `source="auto"`(기본)는 sealed 면 스냅샷, draft 면 explorer 를 읽는다. `"snapshot"` 은 스냅샷만(draft 면 `NexusError`), `"explorer"`
  는 sealed 에서도 explorer 를 읽는다. 서버 이미지 `0.1.36` 이하에서는 explorer 의 `meta` 가 공유 값이라, seal 뒤 공유 meta 를 고친 샘플이 있으면 지문이 다르다(`0.1.37`+ 에서는 sealed 버전의 값이 바뀌지 않는다).
- 같은 sealed 버전에서 `source="snapshot"` 과 `source="explorer"` 의 지문은 같았다 — 샘플 300,000 개 버전과, 샘플 삭제·fork 뒤 annotation
  교체·그룹 부분 저장·unlink·일괄 meta 쓰기를 거친 버전 둘에서 seal 직후 두 지문이 같았고 행 단위 차이도 없었으며, seal 전 draft 에서 읽은
  `to_df()` 의 지문과도 같았다.

**seal 시점의 `tags`·`split`** 은 NDJSON 스냅샷이 아니라 메인 manifest(버전 전체 JSON 하나)에 있다. `GET .../manifest` 응답의
`main_manifest`(`cas_url`·`hash_hex`, sealed 이고 `manifest_hash` 가 있을 때만)가 그 위치다(서버 이미지 `0.1.29`+). 받은 본문의 BLAKE3 를
`hash_hex` 와 대조하고 다르면 쓰지 않는다 — 오래전에 seal 한 버전은 이름 기반 위치를 가리켜, 같은 이름으로 다시 만든 버전의 seal 로
덮였을 수 있다. 읽으려면 CAS 키에 manifest 버킷(`<기본 버킷>-manifests`)의 `manifests/` 접두사 읽기 권한이 있어야 한다(`to_df` 가 읽는
`annotations/` 와 접두사가 다르다). SDK 에서는 `ds.to_df(sample_fields=True)` 가 이 manifest 를 읽어 `tags`·`split` 열을 더하고, 해시가
다르면 열을 `None` 으로 두고 `RuntimeWarning` 을 낸다(SDK `0.1.25`+).

### 7.5 Fork
기존 버전을 기반으로 새로운 작업용 버전을 만든다.
```python
ds_v1 = nx.Dataset.load_or_create("my-dataset", "v1", fork_from="v0")   # 전량 fork
```

> `sealed v0` --(fork_from)--> `draft v1`

fork된 버전은 원본의 샘플 구성과 그 버전에서 보이는 annotation·meta·태그·split 을 그대로 이어받지만(대기한 fork 는 실행 시점의 값), 이후 샘플 추가/제거나 annotation·meta·태그 수정은 새 버전에서 독립적으로 이루어진다(원본에 영향 없음).  
특정 샘플만 골라서 fork하고 싶으면 sample_ids=[...]를 같이 넘기거나, 조건으로 바로 고르고 싶으면 ds.fork()를 사용해 매칭되는 샘플만 담은 새 버전을 만든다:
```python
cars_v1 = ds.fork("v1", group_key="det", label="car")   # label=car인 샘플만 담은 새 버전
```
필터가 지정되지 않은 경우 위의 전량 fork와 동일하게 동작한다.

### 7.6 Clone
fork가 같은 Dataset 안에서 새 버전을 만드는 것이라면, clone은 완전히 다른 Dataset으로 통째로 복제한다.
```python
new_ds = ds.clone("my-dataset-copy", "v0")
```
- **서버의 비동기 job으로 복제한다.** SDK가 `POST /datasets/{id}/versions/{version}/clone-jobs`로 시작하고 `GET /clone-jobs/{job_id}`로 완료까지 폴링하며(진행률 표시), 복사와 실패 시 롤백을 서버가 담당한다 — 대규모 Dataset도 클라이언트가 import를 수천 번 왕복하지 않는다.
- 원본의 tags/description을 복사해 새 dataset을 만들고(원본 **버전의 설명**도 복사한다, 서버 이미지 `0.1.21`+, §7.7), 항상 **Draft**로 시작한다(복제 직후 바로 이어서 patch/추가 작업이 가능하다). 샘플의 meta·태그·split 은 원본 버전에서 보이는 값을 옮긴다. Asset은 참조만 재사용해 CAS 재업로드가 없다.
- 실패하면 서버가 만들던 대상을 롤백한다. 단 복사 중에 누가 대상을 seal했거나 버전을 붙였으면 롤백하지 않고 사유를 job의 `error`에 남긴다.
- **복제 도중 원본 샘플이 지워지면 job은 실패로 끝나고 대상을 롤백한다**(서버 이미지 `0.1.23`+). 복사 중인 청크의 원본 샘플은 그 청크가 끝날 때까지 잠겨, 같은 샘플의 수정이 잠시 기다린다.
- 원본 annotation 에서 한 그룹의 한 컴포넌트 이름이 두 타입으로 쓰였으면 그 복사가 `400`(code 없음, [5.1](#51-annotation-모양과-서버의-쓰기-규칙)의 한 이름·한 타입)으로 거절되어 job 이 실패하고 대상을 롤백한다(사유에 그룹·이름·두 타입이 실린다).
- 동시 복제가 전역 상한(3)을 넘으면 서버가 `429`를 주고 SDK가 물러났다 자동으로 재시도한다. 끝내 넘으면 `NexusError(status_code=429)`다.
- `new_version`에도 §7.1의 버전 이름 규칙이 적용된다(어기면 `400`).
- **대상 이름의 dataset이 이미 있으면 `409`다.** 기존 dataset에 버전을 더하려면 그 핸들에서 `import_samples`를 쓴다.
- `clone(..., timeout=초)`를 주면 그 안에 끝나지 않을 때 기다리기를 그만두고 job id를 담은 `NexusError`를 던진다. job은 취소되지 않고 서버에서 계속 돈다.

### 7.7 버전 설명
버전마다 메모 한 줄을 달 수 있다(서버 이미지 `0.1.21`+, SDK `0.1.20`+).
```python
ds.set_description("v2: 야간 이미지 추가, 오검출 라벨 정리")   # draft·sealed 모두 가능
ds.description                                                # 부를 때마다 서버에서 읽는다
ds.set_description(None)                                      # 지움 ("" 도 같다)
```
- 최대 10,000자. `viewer`는 쓸 수 없다(`403`), 없는 버전은 `404`다. seal·버전 PATCH 요청 본문은 256 KiB를 넘으면 `413`이고, 10,000자 초과나 JSON 객체가 아닌 본문은 `400`이다(seal 은 빈 본문·`null`·`{}`이면 설명을 바꾸지 않는다).
- 설명은 메모다. manifest와 `manifest_hash`에 들어가지 않으므로 **sealed 버전도 수정할 수 있고** 재현성에 영향이 없다. 모든 `DatasetVersion` 응답에 `description` 필드가 있다(없으면 `null`).
- HTTP: `PATCH /datasets/{dataset_id}/versions/{version}` 본문 `{"description": "..."}`. seal 본문 `{"description": "..."}`도 선택이다(본문이 없거나 `{}`이면 설명은 그대로).

## 8. 데이터셋 관리
### 8.1 정보 수정
```python
ds.update(name="my-dataset-renamed")             
ds.update(description="새 설명")                  
ds.update(name="new-name", description="새 설명") 
```
- 제공한 필드만 수정된다(둘 다 생략하면 아무 것도 안 함).  
이름을 바꾸면 이 `ds` 핸들의 내부 이름도 자동으로 같이 갱신된다.
- 다른 dataset이 이미 쓰고 있는 이름으로는 바꿀 수 없다(충돌 시 에러).
- `editor` 이상이면 다른 사람이 담당인 dataset도 이름/설명을 바꿀 수 있다. `viewer`는 403이다.

### 8.2 담당자 이전

`owner_user_id`는 **담당자**이며, **인가에 전혀 관여하지 않는다**. 적재·annotation 수정·seal·이름 변경·삭제 전부 `editor` 이상이면 담당자가 아니어도 할 수 있다. 담당자는 목록 필터(`mine`·`unowned`)와 인수 대기 관리에 쓰이는 값이고, 담당자를 넘기는 것은 "**이 dataset을 다시 넘길 수 있는 사람**"을 넘기는 일이다.

```python
ds = nx.Dataset.load_or_create("my-dataset", "v0")

updated = ds.transfer_owner("새주인@example.com")
print(updated["owner_user_id"])                # 새 담당자의 user_id
```

저수준은 `client.transfer_dataset_owner(dataset_id, email)`이고, SDK 없이 부를 때는 이렇다.

```bash
curl -X PUT "$BASE/api/v1/datasets/$DATASET_ID/owner" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"email":"새주인@example.com"}'
```

- **현재 담당자만 넘길 수 있다**(아니면 403). 받는 사람은 이미 가입된 계정이어야 한다(아니면 404).
- **자기 자신에게 넘기면 400이다.** 아무 일도 일어나지 않은 것을 200으로 돌려주면 넘긴 것으로 읽히기 때문이다.
- **담당은 dataset 단위다** — 어느 버전에서 부르든 그 dataset의 모든 버전이 함께 넘어간다.
- **담당자가 없는 dataset은 이 경로로 가져올 수 없다**(403). 그런 dataset의 인수는 관리자의 `PUT /api/v1/admin/datasets/{dataset_id}/owner`로 한다([README 계정과 권한 관리](../README.md#계정과-권한-관리)).
- **이미 떠난 사람의 담당분은 관리자가 일괄로 넘긴다** — `POST /api/v1/admin/datasets/transfer-owner`(본문 `from_email`·`to_email`). 자가 이관은 현재 담당자만 호출할 수 있는데 정리는 대개 그 사람이 떠난 뒤에 하기 때문이다.
- **계정 삭제 전에 정리할 필요는 없다.** 담당하던 dataset은 담당자만 해제되고 남는다. 담당자가 없어도 `editor` 이상이면 그대로 쓰고 지울 수 있다. 넘겨 두는 이유는 권한이 아니라 「이 dataset을 누가 맡고 있는가」를 목록에서 알아보기 위해서다.

내가 담당인 dataset은 `GET /datasets?mine=true`로, 담당자가 없는 것은 `?unowned=true`로 조회한다. 둘 다 **기본 뷰용 필터이지 권한이 아니다** — 걸지 않으면 전부 보인다.

### 8.3 삭제 정책
Dataset 은 버전 단위(`ds.delete()`)로 지우거나, `nx.delete_dataset` 으로 버전째 한 번에 지운다(아래, 서버 이미지 `0.1.26`+). 남은 버전이 하나도 없으면 Dataset도 자동으로 삭제된다. 이때 Dataset에 속한 잔여 Sample도 모두 정리되며, CAS로 Asset 삭제 요청을 보낼지는 아래 `delete_cas`가 정한다.
삭제는 **`editor` 이상의 사람 계정**이면 된다(로봇은 403). 담당자와 무관하게 남의 dataset의 버전·샘플도 지울 수 있다(마지막 버전을 지우면 dataset도 함께 사라진다). `viewer`는 자기가 담당인 dataset도 지울 수 없다. 샘플 하나를 지우는 `DELETE /samples/{sample_id}`는 그 샘플이 sealed 버전에 하나라도 속해 있으면 `409`다(draft 버전에서만 빼려면 unlink). sealed 버전은 기본적으로 삭제할 수 없다 — `confirm`을 맞게 준 비-admin은 `409`, `confirm`이 없거나 틀리면 역할과 무관하게 `400`이다. 그 버전이 Dataset의 마지막 버전이어도 마찬가지다. **단 관리자(`role=admin` 또는 설정 superuser, 사람 계정)는 `DELETE /datasets/{id}/versions/{v}?confirm=<버전>&confirm_dataset_name=<데이터셋명>` 처럼 두 확인값을 정확히 함께 주면 sealed 버전도 지울 수 있다**(되돌릴 수 없음). SDK는 `ds.delete(confirm="v0", confirm_dataset_name="my-dataset")`(저수준 `client.delete_version(..., confirm_dataset_name=)`, SDK `0.1.21`+)다. 데이터셋명이 틀리거나 빠지면 admin은 `400`이고, 비-admin은 이름을 맞게 줘도 `409`다.

**CAS 원본 삭제(`delete_cas`)는 층마다 기본값이 다르다.**

- `ds.delete(...)`(SDK 고수준): `delete_cas`를 생략하면 **한 번 물어본다** — 대화형(터미널·노트북)이면 `삭제=y / 보존=N` 프롬프트가 뜨고, 입력이 불가능한 비대화형(CI·파이프)에서는 **보존**(False)으로 진행한다. 묻지 않게 하려면 `delete_cas=False`(보존) 또는 `delete_cas=True`(삭제)를 명시한다. 
- **HTTP로 직접 호출할 때:** `?delete_cas=`를 생략하면 **샘플 Asset(원본·썸네일)을 지우지 않는다**. `DELETE /datasets/{id}/versions/{v}`와 `DELETE /samples/{sample_id}` 둘 다 해당한다. 지우려면 `?delete_cas=true`를 명시해야 한다. 버전의 seal 스냅샷은 이 값과 무관하게 지운다(아래).
- **SDK 저수준 `client.delete_version(...)`:** 기본값이 **`delete_cas=False`**(보존)다. 지우려면 `delete_cas=True`를 명시한다.

**남아 있는** sealed 버전이 참조하는 샘플 Asset은 `delete_cas` 값과 무관하게 **항상 보존**된다. 관리자가 sealed 버전을 지우면 그 버전만 붙잡던 샘플 Asset은 `delete_cas=true`일 때 GC 대상이 된다(그 버전의 seal 스냅샷은 아래 규칙대로 늘 지운다).

- **seal 스냅샷**(샤드 NDJSON·manifest)은 `delete_cas`와 무관하게 버전과 함께 지운다(서버 이미지 `0.1.31`+, [architecture.md 4.6](architecture.md#46-삭제와-저장소-정리)). 스냅샷은 seal이 만든 파생물이고 `delete_cas`는 샘플 Asset만 정한다. `0.1.24`+가 seal한 버전은 샤드 본문까지, 끝나지 않은 seal의 잔여(실패·중단된 seal이 남긴 객체)도 함께 지운다. `0.1.23` 이하가 seal한 버전은 이름 기반 manifest만 지운다 — 같은 dataset의 다른 살아 있는 옛 형식 sealed 버전이 같은 위치를 쓰면 그 manifest는 남기고, 여러 버전이 공유할 수 있는 샤드 본문도 남긴다. 2026-07-22 이전에 seal 한 버전의 메인 manifest 는 위치가 dataset 이름 기반이라 이 규칙으로 지워지지 않는다. nexus가 지우는 것은 CAS key이고 물리 바이트는 그 내용을 가리키는 key가 없을 때 CAS GC가 회수한다. **잃는 것:** `GET .../manifest`의 CAS 위치를 따로 적어 두고 직접 읽던 외부 기록은 그 버전을 지우면 더 이상 읽히지 않는다 — 재현이 필요한 버전은 지우지 않는다.

- **썸네일**(`thumb/<key>`, §3.3)은 원본 객체를 지울 때 에셋 role과 무관하게(depth 같은 이미지 에셋 포함), **원본 삭제가 성공했을 때만** 함께 지운다(서버 이미지 `0.1.23`+).

- **버전 삭제 응답의 `cas_objects_deleted`는 지운 샘플 Asset 원본 수다.** 함께 지운 썸네일과 seal 스냅샷 객체는 세지 않는다. 응답은 `{dataset_id, version, samples_deleted, cas_objects_deleted, dataset_deleted}`이고 `ds.delete()`가 그대로 돌려준다.
- **삭제는 연결이 끊겨도 서버에서 끝까지 돈다**(서버 이미지 `0.1.23`+, seal과 같다). 큰 버전을 지우다 프록시가 연결을 끊어 `502`/`504`를 받았어도 DB 삭제와 CAS 정리는 계속되므로, 다시 지우지 말고 버전을 조회해 `404`(이미 지워짐)인지 확인한다.
- CAS 삭제는 best-effort다. 지우지 못한 샘플 Asset 은 남고 다시 정리되지 않는다. 지우지 못한 seal 스냅샷 객체는 운영자가 `nexus-server reconcile-snapshots --apply` 로 지울 수 있다(차트 README 「스냅샷 잔여 점검(reconcile-snapshots)」). 운영 쪽에서는 지표 `nexus_cas_delete_failures_total`로 보인다.

`confirm`에는 **삭제할 버전 문자열**을 준다(`True`면 현재 버전). 서버가 경로의 버전과 정확히 비교해 어긋나면 400이다 — dataset 이름이 아니다.

```python
ds.delete(confirm="v0")                   # delete_cas 생략 → 대화형으로 한 번 물어본다
ds.delete(confirm="v0", delete_cas=False) # 묻지 않고 삭제, 샘플 Asset 원본 유지(seal 스냅샷은 지운다)
ds.delete(confirm="v0", delete_cas=True)  # CAS로 삭제 요청까지 보냄
```

**열린 CVAT 편집 세션(`creating`·`open`)이 있는 버전은 지우지 않는다**(`409`, 서버 이미지 `0.1.26`+). 지우면 아직 들이지 않은
작업자 편집이 함께 사라지므로, 세션을 닫거나(`ses.close()`) 지운 뒤 다시 부른다.

**dataset 을 버전째 한 번에 지우려면** `nx.delete_dataset` 을 쓴다(서버 이미지 `0.1.26`+, SDK `0.1.23`+). 버전마다 위 버전 삭제와
같은 규칙으로 지우고, 마지막 버전과 함께 dataset 이 사라진다.

```python
nx.delete_dataset("my-dataset", confirm_dataset_name="my-dataset", delete_cas=False)
# {'dataset_id': ..., 'versions_deleted': ['v1', 'v0'], 'samples_deleted': 3, 'cas_objects_deleted': 0}
```

- `confirm_dataset_name` 은 늘 필수다(틀리면 `400`). sealed 버전이 있으면 관리자만 지우고(아니면 `409`), 준비 중인 버전(`409`
  `version_preparing`)이나 seal 이 진행 중인 버전, 열린 세션이 있어도 `409` 다 — 이 판정은 지우기 전에 하므로 걸리면 아무것도 지우지 않는다.
- 버전 하나씩 지우므로 dataset 전체로는 원자적이지 않다. 도중에 실패하면 다시 부르면 남은 버전부터 지우고, 다 지워졌으면 `404` 다.

## 9. 에러 처리

서버·CAS와 관련된 SDK 예외는 `NexusError`(및 하위 클래스 `NexusAuthError`/`NexusCasError`/`NexusIngestError`/`NexusBatchError`/`NexusValidationError`/`NexusVersionJobPending`/`NexusSchemaJobPending`)를 상속한다. `NexusVersionJobPending`은 seal·fork 가 서버 작업 줄에 올라 `wait` 안에 끝나지 않은 것이고 `.job_id`·`.job`(마지막으로 읽은 작업)을 든다 — 작업은 서버에서 계속 돈다([7.2](#72-seal--버전-잠금)). `NexusSchemaJobPending`은 스키마 재계산(`ds.recompute_schema()`)이 `wait` 안에 끝나지 않은 것이고 같은 `.job_id`·`.job`을 든다(SDK `0.1.29`+) — `client.get_schema_job(job_id)`로 다시 확인한다. 인자 오류는 `ValueError`로 난다(예: 매칭 샘플이 0개인 `fork()`, 비대화형에서 `confirm` 없는 `delete()`). `NexusValidationError`는 보낸 데이터의 형식 오류다. SDK 가 거른 것(`from_dict`·`from_file`·그룹 편집·`save()`·`flush` 의 검증 — `status_code`는 `None`)과, annotation 쓰기·적재에서 서버가 `400` 으로 거절한 것(`status_code=400`, 공통 필드 형식은 서버 이미지 `0.1.30`+, `annotation_invalid`는 `0.1.40`+), 그룹 종류 선언의 `group_kind_rejected`(`400`)가 이 예외다. `e.errors`에 위반 전부가 `Issue(path, reason, message)`로 실린다([5.2](#52-객체-api-부분-저장)의 「검증」). dict 를 받던 쓰기 메서드는 SDK `0.1.31`에서 빠져 `AttributeError`이고, dict 를 그룹·`meta`·`Sample(annotation=)` 자리에 넣으면 `TypeError`다([5.1](#51-annotation-모양과-서버의-쓰기-규칙)).

```python
from nexus import NexusError

try:
    ds.delete(confirm=True)
except NexusError as e:
    if e.status_code == 409:
        print("삭제 거부(sealed 버전 또는 열린 CVAT 세션):", e.server_message)
    elif e.status_code == 400:
        print("확인값 불일치(admin 이 confirm_dataset_name 없이 sealed 버전을 지우려 한 경우 등):", e.server_message)
    elif e.status_code == 403:
        print("권한 없음:", e.server_message)
    else:
        raise
```

- `e.status_code`(`int | None`)와 `e.server_message`(`str | None`)로 서버가 보낸 실제 에러 사유를 프로그램적으로 분기할 수 있다. `str(e)`에도 같은 내용이 포함되지만(사람이 읽는 용도), 상태코드로 분기하려면 이 두 속성을 쓴다.
- 같은 상태 코드에 뜻이 여럿인 오류는 `e.code`로 가른다(SDK `0.1.22`+, 서버 본문의 `code` — 없으면 `None`). seal의 `already_sealed`·`seal_key_collision`·`seal_busy`·`seal_in_progress`([7.2](#72-seal--버전-잠금)), 버전 작업의 `version_preparing`·`job_not_cancellable`·`job_cancelled`, meta 일괄 쓰기의 `meta_write_rejected`([5.4](#54-meta-일괄-쓰기--set_valuesupdate_meta)), 에셋 붙이기의 `asset_write_rejected`([3.4](#이미-등록한-샘플에-에셋-붙이기--dsset_assets)), draft 대량 읽기 거절의 `draft_bulk_read_disabled`(403, [7.4](#74-dataframe-변환)), 세션 계획의 `plan_too_large`([6.3](#63-고칠-대상만-골라서-세션-만들기)), CVAT 가져오기 겹침의 `import_in_progress`(409, [6.2](#62-세션-생성)), 링크의 `from_version_required`(400, `e.needs_origin` 이 `[{"sample_id", "versions"}]` — 앞 1,000 개 샘플·샘플마다 앞 100 개 버전, 전체 수는 본문의 `needs_origin_total`·메시지 맨 앞, [7.1](#71-draft-버전)), 링크 해제의 `samples_in_open_session`(409), annotation 규칙 위반의 `annotation_invalid`(400, `NexusValidationError`, [5.1](#51-annotation-모양과-서버의-쓰기-규칙)), 그룹 종류 선언의 `group_kind_rejected`(400, `NexusValidationError`)·`group_kind_check_incomplete`(503, [5.2](#52-객체-api-부분-저장)), 목록 커서의 `cursor_not_found`(400, [4.6](#46-데이터셋-목록-조회)), 무거운 읽기 자리가 찬 `read_busy`(429, `Retry-After`)·서버 문장 시한을 넘긴 `read_timed_out`(503)·DB 커넥션 풀 고갈의 `db_busy`(503, `Retry-After` — 셋 다 서버 이미지 `0.1.42`+, [2.2](#22-연결-설정)) 등이다. `seal_key_collision` 은 서버 이미지 `0.1.41` 까지다. `meta_write_rejected`는 `e.rejected`(`[{"sample_id", "reason"}]`), `asset_write_rejected`는 `e.rejected`(`[{"sample_id", "role", "reason"}]`)를 함께 단다.
- 인증된 응답에는 서버 판 헤더 `X-Nexus-Version` 이 붙는다(서버 이미지 `0.1.29`+). 「어느 판의 서버가 이 응답을 냈는가」를 확인할 때 본다 — 인증된 응답인데 헤더가 없으면 그보다 옛 서버다(교체 중 옛 파드 등).
- `flush`는 건당 결과를 `IngestResult(ok, sample, sample_id, error, status_code, index, replayed, exception)`로 입력 순서대로 모아 반환한다 — `strict=True`면 실패가 하나라도 있을 때 `NexusBatchError(failures=[...])`를 던진다. 서버 `400` 은 그 건의 `status_code=400` 실패다. 실패 원인이 annotation 검증이면(서버 `annotation_invalid`, SDK 사전 검사 — 후자는 `status_code=None`) `exception`이 `NexusValidationError`(`errors`에 `Issue`)이고 그 밖의 실패는 `None`이다. 401·403 은 `strict` 와 무관하게 예외다. `replayed`는 멱등 재전송으로 서버가 기존 결과를 돌려준 건이고 성공으로 센다([3.4](#34-샘플-생성과-등록)).

### 9.1 401과 403을 구분한다

| 코드 | 뜻 | 대응 |
|---|---|---|
| `401` | 토큰이 없거나 만료됐다 | email/password로 연결했으면 **SDK가 자동으로 다시 로그인하고 재시도한다** — 보통 이 예외를 볼 일이 없다. 로봇 토큰은 다시 로그인하지 않는다. 그래도 401이 올라오면 비밀번호가 바뀌었거나, 계정이 삭제됐거나, 로봇 토큰이 폐기·만료된 것이다 |
| `403` | 로그인은 됐지만 권한이 모자라다 | 본문으로 갈린다 — 아래 표 참조 |


**조회를 포함한 모든 요청에 토큰이 필요하다.** 쓰기는 역할이 가른다 — 적재(`flush`), annotation 수정, 샘플 추가, seal, 이름 변경, 삭제는 **`editor` 이상이면 다른 사람이 담당인 dataset에도** 된다. **다만 삭제는 역할 위에 종을 하나 더 본다**: `viewer`가 못 지우는 것에 더해 **로봇 계정도 지울 수 없다**([2.3](#23-로봇-토큰으로-연결)).

`403` 본문은 셋으로 갈린다.

| 본문 | 뜻 |
|---|---|
| `error`: `forbidden` | 역할이 모자라거나(`viewer`가 쓰기 시도), 계정이 정지됐거나, **로봇 토큰으로 삭제를, 로봇·OIDC 토큰으로 `refresh`를 시도했다** |
| `error`: `pending_approval` | 승인 게이트가 켜진 배포에서 아직 승인되지 않은 계정이다 |
| `code`: `draft_bulk_read_disabled` | 운영자가 draft 대량 읽기를 끈 서버에서 draft 를 대량으로 읽으려 했다([7.4](#74-dataframe-변환)) |

**정상 동작 중에 갑자기 403이 날 수 있다.** 관리자가 역할을 낮추거나 계정을 정지하면 이미 발급된 토큰도 캐시 수명(기본 5초) 안에 막히기 때문이다. 오래 도는 적재 스크립트라면 이 경우를 잡아 중단하는 편이 낫다 — SDK는 403을 재시도하지 않고 그대로 올린다(다시 보내는 것은 401 재로그인, `429`, 서버 부재, 그리고 버전 경로가 있는 서버가 옛 버전 없는 경로에 `410` 을 줄 때 새 경로로 한 번뿐이다).

`flush`는 권한 때문에 거부된 건이 있으면 조용히 넘기지 않고 예외를 던진다. 남의 dataset에 적재를 시도하다 일부만 들어가는 상황을 막기 위해서다.

## 10. 전체 API 레퍼런스
### 최상위 함수
|||
|---|---|
|`nx.connect(nexus_url=, email=, password=, robot_token=, cas_url=, cas_key_id=, cas_secret=, save_cas_credentials=False, cas_sts=, oidc=, timeout=(10, 120), retry_timeout=)`|서버 연결. `timeout`은 nexus 요청의 (연결, 읽기) 타임아웃 초 — 큰 seal·`update_meta`는 읽기를 늘린다. `retry_timeout`은 서버 부재를 첫 실패부터 기다리는 초(기본 120, `0`이면 끔, SDK `0.1.19`+, [2.2](#22-연결-설정)). `robot_token=`이면 로그인하지 않는다. `save_cas_credentials`는 아무 일도 하지 않는다(시그니처 호환용 — `True`로 주면 경고한다). `cas_sts=nx.CasSts(...)`이면 CAS 임시 자격증명(STS) 모드. `oidc=nx.OidcAuth(token_file=)`/`(token_provider=)`이면 외부 IdP(OIDC) 토큰으로 nexus에 인증 — `email`/`password`·`robot_token`과 함께 못 쓴다|
|`nx.list_datasets(q=, name=, name_exact=, description=, tags=, sort=, order=, favorite=, mine=, unowned=, limit=, cursor=, cursor_value=)`|dataset 목록 검색. `limit`을 주지 않으면 커서를 자동 순회해 전체를 모은다(마지막 행의 정렬 값을 `cursor_value`로 함께 보낸다, SDK `0.1.31`+). `name_exact`는 이름 정확히 일치(SDK `0.1.23`+, 서버 이미지 `0.1.26`+). `cursor`로 직접 이어 받을 때는 그 행의 정렬 값을 `cursor_value`로 함께 준다(SDK `0.1.31`+, [4.6](#46-데이터셋-목록-조회))|
|`nx.delete_dataset(name, confirm_dataset_name=, delete_cas=None)` → dict|dataset 을 버전째 삭제(SDK `0.1.23`+, 서버 이미지 `0.1.26`+ — 그 전 서버는 `405`). `delete_cas` 미지정 시 대화형으로 묻는다([8.3](#83-삭제-정책))|
|`nx.dataset_exists(name)` → bool|그 이름의 dataset이 있으면 `True`. 이름이 정확히 같은 것만 센다([4.8](#48-fiftyone-식-조회와-집계))|
|`nx.upload(paths, bucket, prefix="", workers=8, overwrite=False)` → {경로: CasRef}|파일 업로드. `overwrite=True`면 같은 key에 다른 내용이 있어도 에러 대신 덮어씀|
|`nx.probe(refs, workers=8, strict=False, max_header_bytes=65536)` → [CasRef]|업로드 없이 CAS 객체의 이미지 크기만 채움(앞부분만 읽음, 순서 보존)|
|`nx.image_info(data)` → ImageInfo(width, height, mime, channels)|로컬 bytes에서 헤더만 읽어 크기 판독|
|`nx.Sample(image=, annotation=, assets=, split=, tags=)`|샘플 정의. `annotation`은 `AnnotatedSample`(또는 `None`)만 받는다(SDK `0.1.31`+, [3.4](#34-샘플-생성과-등록))|
|`nx.AnnotatedSample.from_dict(ann, group_kinds)` / `.from_file(path, group_kinds)`|dict·JSON 파일을 annotation 객체로 바꾸고 그 자리에서 검사한다(위반이면 `NexusValidationError`, SDK `0.1.31`+, [5.2](#52-객체-api-부분-저장))|
|`nx.Instance(label, components=None, *, id=None, track_id=None, confidence=None, extras=None)`|인스턴스. `components`는 `{이름: Label}` 또는 `Label` 리스트(키는 `type` 값), `id`를 생략하면 UUID v4(SDK `0.1.31`+, [5.2](#52-객체-api-부분-저장))|
|`nx.CasRef(bucket, key, hash_hex=, size=, content_type=, width=, height=)`|파일 참조|
|`nx.annotation_sessions(status=, dataset_id=, mine=, limit=)`|CVAT 편집 세션 목록(전역, 기본 진행 중인 것만). 한 번에 최대 50건(`limit=` 최대 200)이고 자동 페이지 순회는 하지 않는다|
|`nx.annotation_session(session_id)`|세션 id로 다시 잡기|
|`nx.cas_client()` → CasClient|현재 연결의 CAS 클라이언트(연결마다 하나를 재사용)|
|`nx.rewrite_thumbnails(refs, workers=8, verbose=True)` → dict|이미 올린 객체의 썸네일을 조건 없이 다시 만들어 쓴다(SDK `0.1.24`+, [3.3](#33-원본-파일-업로드))|
|`nx.Mask(rle=, label=, confidence=)`|마스크 구성요소(COCO 압축 RLE, 픽셀 단위, SDK `0.1.24`+, [5.2](#52-객체-api-부분-저장))|

### Dataset
|||
|---|---|
|`Dataset.load_or_create(name, version, tags=, description=, fork_from=, sample_ids=, group_kinds=, wait=600, block=True)`|dataset/버전 생성 또는 조회. 핸들을 열 때 dataset 에 저장된 그룹 종류를 읽는다. `group_kinds`는 저장값과 다른 키만 dataset 에 저장하고(전역 값을 덮는다), 저장이 거절되면 dataset·버전을 만든 뒤 예외다(SDK `0.1.31`+, [5.2](#52-객체-api-부분-저장))|
|`Dataset.open(dataset_id, version)`|이미 있는 dataset의 버전을 id로 연다. 아무것도 만들지 않고, 없으면 `NexusError`(`status_code=404`)([7.4](#74-dataframe-변환))|
|`.dataset_id` / `.version`|이 핸들이 가리키는 dataset UUID · 버전 문자열(저수준 호출에 그대로 쓴다)|
|`.name` / `.refresh()`|핸들이 아는 dataset 이름 / `dataset_id`로 다시 읽어 이름을 갱신하고 핸들을 돌려준다|
|`len(ds)`|버전의 샘플 수. 핸들이 기억하고 이 핸들의 쓰기·`refresh()` 뒤에 다시 센다. `bool(ds)`는 항상 `True`([4.8](#48-fiftyone-식-조회와-집계))|
|`.iter_samples(page_size=1000, **필터)` / `.shuffle(seed=, page_size=1000, **필터)`|`AnnotatedSample`을 하나씩 내는 제너레이터(`sample_id` 내림차순 / 섞은 순서)|
|`.sort_by(field, reverse=False, page_size=1000, **필터)`|`field` 값 순서로 `AnnotatedSample` 을 내는 제너레이터(클라이언트 정렬, 값 없는 샘플은 맨 뒤, SDK `0.1.25`+, [4.8](#48-fiftyone-식-조회와-집계))|
|`.values(field, **필터)` / `.distinct(field, fast=False, **필터)`|샘플마다 값 하나 / 정렬된 고유 값(원래 타입, 걸린 샘플을 훑는다 — `fast=True` 는 필터 없는 `meta.<키>` 에서 histogram 을 쓰고 섞인 타입을 문자열로 준다). `field`는 `"meta.<키>"`·`"tags"`·`"split"`·`"sample_id"`|
|`.count_values(field)` / `.count_sample_tags()`|값별 샘플 수(전수 모드, [4.4](#44-필터-옵션별-개수)) / 샘플 태그별 샘플 수|
|`.get_field_schema()`|그 버전에서 관측된 `{"meta.<키>": 타입}` — `int`·`float`·`string`·`enum`·`bool`·`datetime`·`list`·`object`·`any`|
|`.recompute_schema(wait=600.0, block=True)` → dict / `.delete_schema_items(kind, items)` → int|그 버전의 관측을 지금 데이터로 다시 만든다 / 지정한 관측 항목을 지운다(draft 만, `kind` 는 `labels`·`components`·`meta_fields`). SDK `0.1.29`+, `editor` 이상([4.8](#48-fiftyone-식-조회와-집계))|
|`.tags` / `.add_tag(*tags)` / `.remove_tag(*tags)`|dataset 태그(튜플) 읽기 / 더하기 / 빼기|
|`.set_values("meta.<키>", {sample_id: 값})` → int|샘플마다 다른 meta 값을 일괄로 쓴다([5.4](#54-meta-일괄-쓰기--set_valuesupdate_meta))|
|`.set_assets(role, {sample_id: ref}, overwrite=False)` → int|적재한 샘플에 에셋을 붙인다(SDK `0.1.24`+, 서버 이미지 `0.1.29`+, [3.4](#이미-등록한-샘플에-에셋-붙이기--dsset_assets))|
|`.rewrite_thumbnails(role, **kw)` → dict|이 버전 샘플의 그 role 에셋 썸네일을 다시 쓴다(SDK `0.1.24`+)|
|`.update_meta(meta, /, confirm=None, **필터)` → dict|필터에 걸린 샘플 전부의 meta에 같은 키들을 병합한다(서버 이미지 `0.1.24`+, [5.4](#54-meta-일괄-쓰기--set_valuesupdate_meta))|
|`.add(sample)` / `.flush()`|	샘플 등록|
|`.list_samples()` / `.get_sample(id)`|	조회|
|`.samples(sample_ids=, group_key=, label=, confidence_min=, confidence_max=, track_id=, split=, tags=, exclude_tags=, meta=, include_annotations=True, limit=, after=)`|	조건 조회(기본 전체, limit=주면 한 페이지). `exclude_tags`는 그 태그를 하나라도 가진 샘플을 뺀다. `include_annotations=False`면 annotation 없는 경량 코어만 읽기 전용 `nx.SampleSummary`(dict 하위 타입, 최상위 키 수정은 `TypeError`, 사본은 `dict(row)`)로 준다. 저장 메서드는 이 행을 받지 않는다|
|`.load_sample(sample_id)` → `.save()`|	annotation을 타입 객체로 받아 바뀐 그룹·`meta` 키·샘플 태그만 저장. SDK 의 annotation 쓰기는 이것 하나다(`save_annotation`·`merge_annotation`·`patch_annotations`는 SDK `0.1.31`에서 빠졌다, [5.2](#52-객체-api-부분-저장), 태그는 [4.8](#48-fiftyone-식-조회와-집계))|
|`.declare_group_kinds({그룹: "group"\|"container"})`|	`load_sample`이 타입 객체로 다룰 그룹 선언. 누적이고 dataset 에 저장되어(서버 이미지 `0.1.29`+) 그 dataset 을 여는 모든 핸들이 같은 종류로 읽는다. 서버가 거절하면 예외다(`400` `group_kind_rejected` → `NexusValidationError`, `503` `group_kind_check_incomplete` → `NexusError`, SDK `0.1.31`+). `viewer`의 `403`과 서버가 저장하지 않는 이름만 핸들에 두고 `RuntimeWarning`이다([5.2](#52-객체-api-부분-저장))|
|`.find_invalid_annotations(page_size=1000, **필터)` → [(sample_id, path, reason)]|	이 버전의 annotation 을 훑어 규칙 위반을 찾는다(SDK `0.1.31`+, [5.2](#52-객체-api-부분-저장))|
|`.get_annotation(sample_id)`|	이 버전의 annotation 을 코어 필드 없이 읽기 전용 dict 로 준다. 고쳐 저장하려면 `load_sample()`을 쓴다([5.1](#51-annotation-모양과-서버의-쓰기-규칙))|
|`.transfer_owner(email)`|	담당자 이전. 현재 담당자만 호출할 수 있다([8.2](#82-담당자-이전))|
|`.backfill_dims(workers=8, chunk_size=500, overwrite=False, dry_run=False)` → dict|	`meta.width/height`를 실측값으로 보정. 기본은 **빈칸만** 채우고, `overwrite=True`면 **기록된 값도 교체한다**(적재 당시 선언값 자체가 틀린 경우). 그 모드는 `dry_run=True`가 개수가 아니라 변경 목록(`from` → `to`)을 준다. 쓴 값은 그 버전에만 남고 sealed 버전 핸들은 `409` 다(그 샘플이 든 draft 버전 핸들로 부른다). 이 버전에 없거나 삭제된 샘플은 그 항목만 거부된다|
|`.set_keypoint_info(info, filter=None, confirm=None)` → dict|	CVAT skeleton의 관절 이름·연결선을 심는다([5.3](#53-골격-정의-심기--set_keypoint_info)). 인스턴스를 건드리지 않고, 그 버전에만 반영한다(sealed `409`)|
|`.sample_history(sample_id)` / `.diff(against=)`|	이력(항목의 `annotation.meta` 는 그 버전의 값, `tags`·`split` 이 함께 실린다) / 비교|
|`.link_samples(ids, from_version=None)` → dict / `.unlink_samples(ids)` → dict / `.import_samples(src_dataset, src_version, ids)`|	샘플 재사용. 링크는 `{linked, skipped, had_residue}`, 해제는 `{removed, had_residue}`(서버 이미지 `0.1.36` 이하는 `{removed}`). 다른 버전에 있는 샘플은 `from_version` 이 필요하다([7.1](#71-draft-버전))|
|`.fork(new_version, sample_ids=, group_key=, label=, tags=, exclude_tags=, ..., wait=600, block=True)`|	필터링된 fork(같은 dataset)|
|`.clone(new_name, new_version, timeout=None)`|	통째 복제(서버 job, [7.6](#76-clone))|
|`.update(name=, description=)`|	이름/설명 수정|
|`.seal(if_sealed="error", wait=600, description=, block=True)`|	버전 확정([7.2](#72-seal--버전-잠금)). 대기 작업 `202`(서버 `0.1.33`+)·동시 seal 상한 `429`(`0.1.32`까지)는 `wait`초까지 기다린다|
|`.set_description(text)` / `.description`|	버전 설명 쓰기·읽기([7.7](#77-버전-설명))|
|`.to_df(groups=, path=, format=, chunksize=, sample_fields=False)`|	DataFrame 변환. draft 버전은 explorer 를 읽는다(SDK `0.1.24`+). `sample_fields=True` 면 `tags`·`split` 열을 더한다(sealed 는 seal 시점 값, SDK `0.1.25`+, 서버 이미지 `0.1.29`+, [7.4](#74-dataframe-변환))|
|`.fingerprint(groups=None, source="auto")` → str|	읽은 행의 지문 `nxfp1:<blake3>` — draft 에서 읽은 것과 seal 한 것의 대조(SDK `0.1.24`+, [7.4](#74-dataframe-변환))|
|`.delete(confirm=, delete_cas=, confirm_dataset_name=)`|	버전 삭제. `confirm`은 버전 문자열(또는 `True`). `delete_cas` 미지정 시 대화형으로 한 번 묻고, 비대화형이면 CAS 원본을 유지한다. `confirm_dataset_name`은 admin이 sealed 버전을 지울 때의 데이터셋명 확인([8.3](#83-삭제-정책))|
|`.favorite()` / `.unfavorite()`|	즐겨찾기. 그룹·순서는 [4.7](#47-즐겨찾기-그룹) 참조|
|`.create_subset(name, filter)` / `.list_subsets()`|	저장된 explorer 필터(뷰). `Subset`을 돌려준다|
|`.create_annotation_session(sample_ids, groups=, extra_labels=, wait=True, timeout=600)`|	CVAT 편집 세션 생성|
|`.annotation_sessions(status=)`|	이 dataset·version의 세션 목록(최대 50건)|

### Subset
|||
|---|---|
|`.samples(include_annotations=, page_size=, max_samples=)`|필터를 resolve해 샘플 조회(explorer와 같은 형식)|
|`.update(name=, filter=)` / `.delete()`|이름·필터 수정 / 삭제|
|`.to_version(version)` → Dataset|이 필터에 걸린 샘플로 새 버전을 만든다|
|`.to_df(groups=)`|DataFrame 변환(sealed 버전에서만 — draft 면 `NexusError`)|

### AnnotationSession
|||
|---|---|
|`.status` / `.url` / `.session_id`|	상태 · CVAT 주소 · 식별자|
|`.dataset_name` / `.version` / `.sample_count`|	목록에서도 채워지는 표시용 값|
|`.warnings` / `.error`|	준비 중 스킵 사유 / `failed` 사유|
|`.has_unimported_changes`|	미반영 편집 여부(**`None` = 모름**)|
|`.wait_open(timeout=600, interval=3)`|	`open`이 될 때까지 대기|
|`.refresh()`|	서버에서 다시 읽어 상태 갱신|
|`.pull()`|	CVAT 결과를 draft에 반영(멱등) → 요약 dict|
|`.close(force=False)`|	작업 종료(CVAT project 보존)|
|`.delete()`|	세션 + CVAT project 완전 삭제(**사람** `editor` 이상 — 로봇 계정은 `403`)|

### 그 외
|||
|---|---|
|`client.add_tags_bulk(sample_ids, tags, dataset_id=, version=)` / `.remove_tags_bulk(...)`|태그 일괄 처리. 서버 이미지 `0.1.37`+ 에서 `dataset_id`·`version` 을 주면 버전 경로로 보내 그 버전에만 반영한다(전부 또는 없음 — 그 버전에 없거나 삭제된 샘플이 하나라도 있으면 `400` `meta_write_rejected`, sealed `409`). 서버가 그보다 낮으면 둘을 주어도 옛 경로로 보내 공유 값을 고친다. 주지 않으면 늘 옛 경로이고, 서버 이미지 `0.1.37`+ 에서는 `410` 이다|
|`client.set_sample_dimensions(items, overwrite=False, dataset_id=, version=)`|크기 보정 저수준(`items` 는 `{sample_id, width, height}`). 경로 선택은 `add_tags_bulk` 와 같다(버전 경로는 서버 이미지 `0.1.37`+ 에서만, 그보다 낮은 서버는 `dataset_id`·`version` 을 주어도 옛 경로로 공유 값을 고친다. 둘 없이 부르면 `0.1.37`+ 에서 `410`)|
|`client.count_samples(dataset_id, version, filter=None, exact=False)` → (개수, 정확한가)|필터에 걸리는 샘플 수만 조회(목록을 받지 않는다). 기본은 10,000에서 멈추고 `exact=True`가 전수|
|`client.facet_counts(dataset_id, version, field, filter=None, exact=False)`|필터 옵션별 개수([4.4](#44-필터-옵션별-개수)). `exact=True`가 전수 모드(서버 이미지 `0.1.24`+)|
|`client.get_group_kinds(dataset_id)` / `client.patch_group_kinds(dataset_id, kinds)`|그룹 종류 저장소 저수준(값 `None` 은 그 키 삭제, 서버 이미지 `0.1.29`+)|
|`client.list_versions(dataset_id, limit=, cursor=, cursor_value=)` / `client.list_subsets(dataset_id, version, limit=, cursor=, cursor_value=)` / `client.list_datasets(..., cursor=, cursor_value=)`|목록 저수준. `limit`이 없으면 자동 순회하고, 직접 이어 받을 때는 그 행의 정렬 값을 `cursor_value`로 준다(SDK `0.1.31`+, 값 없이 지워진 커서는 서버 이미지 `0.1.40`+ 에서 `400` `cursor_not_found`, [4.6](#46-데이터셋-목록-조회))|
|`client.patch_asset_items(dataset_id, version, items, overwrite=False)`|에셋 붙이기 경로를 해석 없이 감싼다(SDK `0.1.24`+, 서버 이미지 `0.1.29`+)|
|`client.patch_meta_items(dataset_id, version, items)` / `client.patch_meta_by_filter(dataset_id, version, filter, meta, confirm=None)`|meta 일괄 쓰기 경로를 해석 없이 감싼다(서버 이미지 `0.1.24`+, [5.4](#54-meta-일괄-쓰기--set_valuesupdate_meta))|
|`client.version_stats` / `.facet_values` / `.histogram` / `.version_schema` / `.add_dataset_tags` / `.remove_dataset_tags`|서버 경로를 그대로 감싸고 응답 JSON을 해석 없이 돌려준다|
|`client.delete_version(dataset_id, version, confirm=, delete_cas=False, confirm_dataset_name=None)`|버전 삭제 저수준([8.3](#83-삭제-정책))|
|`client.delete_dataset(dataset_id, confirm_dataset_name=, delete_cas=False)`|dataset 통째 삭제 저수준(SDK `0.1.23`+, 서버 이미지 `0.1.26`+, [8.3](#83-삭제-정책))|
|`client.change_password(current, new)`|본인 비밀번호 변경(현재 비밀번호 재확인)|
|`client.delete_account(password)` → dict|본인 계정 **완전 삭제** — 되돌릴 수 없다. 담당하던 dataset은 담당자만 해제되고 남는다([8.2](#82-담당자-이전))|
|`NexusError`, `NexusAuthError`, `NexusCasError`, `NexusIngestError`, `NexusBatchError`, `NexusValidationError`, `NexusVersionJobPending`, `NexusSchemaJobPending`|	예외 타입(`.status_code`, `.server_message`, `.code`, `.rejected` — 뒤의 둘은 SDK `0.1.22`+, `.needs_origin` — 링크의 `from_version_required`, 앞 1,000 개 샘플·샘플마다 앞 100 개 버전, 전체 수는 응답 본문 `needs_origin_total` 과 `.server_message` 맨 앞, [9](#9-에러-처리)). `NexusVersionJobPending`은 `.job_id`·`.job`(seal·fork 가 `wait` 안에 끝나지 않음), `NexusSchemaJobPending`도 같은 둘(스키마 재계산). `NexusValidationError`는 형식 오류이고 `.errors`(`nx.Issue(path, reason, message)` 목록, `nx.Issue` 는 SDK `0.1.31`+)를 든다(SDK 사전 검사는 `status_code` 없음, 서버 `400` 은 `status_code=400`)|
|`IngestResult(ok, sample, sample_id, error, status_code, index, replayed, exception)`|	배치 처리 건별 결과. `replayed`는 멱등 재전송으로 기존 결과를 받은 성공 건, `exception`은 annotation 검증 실패일 때 `NexusValidationError`(SDK `0.1.31`+)|
