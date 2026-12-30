# cas-server Helm Chart

BLAKE3 기반 CAS(Content-Addressable Storage) 서버. S3 호환 스토리지 또는 NFS를 백엔드로 사용하는
HTTP API를 제공한다.

## 문서

- [아키텍처](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/docs/architecture.md)
  — 스토리지 모델(CAS·dedup·GC), 백엔드 구성, S3 호환 API 명세, 에러 코드
- [사용법](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/docs/usage.md)
  — 배포 절차, 웹 UI 키 관리, AWS CLI/boto3 예제, 내부 API
- [변경 이력](CHANGELOG.md)
  — 버전별 동작 변경·마이그레이션·설정 키. 각 항목은 해당 GitHub Release 본문과 동일하다

## 레포 추가

```bash
helm repo add int2nexus https://int2nexus.github.io/cas-server
helm repo update
```

## 시크릿 (sealed-secret) 먼저 주입

`secrets.useExternalSecret: true`(기본값)일 때 차트는 Secret을 만들지 않고, 이미 클러스터에 존재하는
`cas-server` Secret 을 참조한다. kubeseal로 암호화해 미리 주입한다:

```bash
kubectl create secret generic cas-server \
  --namespace=<namespace> \
  --from-literal=db-password='...' \
  --from-literal=s3-access-key-id='...' \
  --from-literal=s3-secret-access-key='...' \
  --from-literal=auth-secret-master-key='...' \
  --from-literal=auth-metrics-token='...' \
  --from-literal=auth-gc-token='...' \
  --from-literal=auth-root-access-key-id='...' \
  --from-literal=auth-root-secret-key='...' \
  --dry-run=client -o yaml > /tmp/secret-plain.yaml

kubeseal --format yaml < /tmp/secret-plain.yaml > sealed-secret.yaml
rm /tmp/secret-plain.yaml
kubectl apply -f sealed-secret.yaml -n <namespace>
```

위 8개 중 `s3-access-key-id` / `s3-secret-access-key` 는 **`storage.mode: "s3"` 에서만
쓰인다** — `nfs` 모드에서는 어떤 템플릿도 참조하지 않으므로 넣지 않아도 된다(넣어도 무해).

`auth-metrics-token`은 Secret 키로는 선택이다 — 없어도 파드는 기동한다. 다만 **auth 를 켠
배포에서 그 값이 없으면 스크레이프가 `401`** 이다. 용도는 [메트릭 스크레이프](#메트릭-스크레이프) 참고.

`useExternalSecret: true`(기본값)면 Secret 의 `auth-secret-master-key` 를, `false` 면 `secrets.secretMasterKey` 를 비우면 NoAuth 모드(인증 없음, 내부망 전용)로 동작한다. 상세 절차와 값 교체
방법은 [`examples/sealed-secret.yaml`](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/examples/sealed-secret.yaml) 참고.

## 설치

```bash
helm install cas-server int2nexus/cas-server -n <namespace> -f values-prod.yaml
```

`values-prod.yaml`은 직접 작성하거나 [`examples/values-prod.yaml`](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/examples/values-prod.yaml)을
내려받아 값을 채운 뒤 사용하세요(이 레포를 clone했다면 `charts/cas-server/examples/values-prod.yaml`).

### S3 / MinIO 모드 values 예시

```yaml
externalDatabase:
  host: "postgresql"
  port: 5432
  username: "username"
  database: "database"

storage:
  mode: "s3"
  s3:
    endpoint: "storage-endpoint-url"
    bucket: "your-bucket"
    region: ""
    keyPrefix: ""
    allowHttp: true
```

## 노출 주의 — 인증을 켜지 않으면 `/_ui` 와 `/_api` 가 열립니다

`auth` 를 켠 배포(`secrets.secretMasterKey` 설정) 기준입니다. **이미지 `0.1.21` 이상이
필요합니다.**

| 경로 | 자격증명 |
|---|---|
| `GET`/`HEAD /{bucket}/{key}` | `auth.anonymousGet: true`(기본값)이면 없음 |
| 그 밖의 데이터 평면 | 키 정책 |
| `/_api/buckets/{b}/objects` · `object-versions` | `ListObjects` 키 — 요청 `prefix` 가 정책 `prefix` 안에 |
| `/_api/stats` · `buckets` · `backends` · `config-effective` · `GET blobs/{hash}` | `ListBuckets` 키 (`bucket: *`) |
| `HEAD /_api/blobs/{hash}` · `/_api/whoami` | 유효한 키의 SigV4 서명 (인가 없음) |
| `/_api/gc/*` | `cas:ReadGc`·`cas:RunGc` 키, root 키, GC 토큰 |
| `POST /_internal/gc` | `cas:RunGc` 키, root 키, GC 토큰 |
| `/_admin/*` | `cas:*AccessKeys` 키, root 키 |
| `POST /` (STS) | 없음 — OIDC 토큰이 자격증명입니다 (아래 「STS 임시 자격증명」) |
| `/_internal/metrics` | metrics 토큰 **뿐** |
| `/_api/auth-mode` · `/_ui` | 없음 |

예외 셋을 알아 두십시오.

- **`/_api/*` 중 인가를 보지 않는 것은 `HEAD /_api/blobs/{hash}` 와 `/_api/whoami`
  둘뿐입니다.** 앞은 업로드 전 중복 확인 경로라([사용법](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/docs/usage.md) 의 「블롭 dedup 사전 확인」), 뒤는 주체
  자신의 권한을 비추는 것이라 그렇습니다. `HEAD` 와 같은 경로의 `GET` 은 `ListBuckets` 를
  요구합니다 — 응답의 `references` 가 그 내용을 참조하는 모든 버킷·키를 싣기 때문입니다.
  `/_api/*` 전체에 인가가 걸리는 것은 **이미지 `0.1.28` 이상**입니다. 그 이하에서는 유효한
  서명만 있으면 정책과 무관하게 열립니다. 자격증명 값은 어느 쪽이든 나가지 않습니다
  (`<set>`/`<unset>` 과 가려진 `db_url`).
- **`/_internal/metrics` 는 키로 열리지 않습니다.** `auth.metricsToken` 하나만 받고,
  그 값이 비면 auth 를 켠 배포에서는 `401`, NoAuth 배포에서는 무인증으로 열립니다.
- **`/_api/backends` 의 `endpoint_url` 은 관리 주체에게만 채웁니다** — root 키 또는
  `cas:ManageAccessKeys` 를 가진 키. 그 밖의 키에는 `null` 입니다.

`auth` 를 켜지 않으면 데이터 평면과 `/_api/*` 가 무인증입니다. GC·metrics 는 각 토큰을
설정했을 때만 그 토큰을 요구하고, `/_admin/*` 와 STS 는 마운트되지 않습니다.
등록되지 않은 `/_api/*` 경로는 `404` 입니다.

`service.type` 기본값이 `NodePort` 이므로 표면은 **클러스터의 모든 노드 x `nodePort`** 입니다 —
파드가 없는 노드 IP 에서도 응답합니다.

**신뢰 네트워크 밖이라면 `service.type: ClusterIP` 로 두고 인증 프록시나 NetworkPolicy 뒤에
놓으십시오.** 차트가 제공할 수 있는 완화는 그것뿐입니다.

`/_ui` 를 브라우저로 여는 것 자체는 인증이 켜져 있으면 집계를 부르지 않습니다 — 첫 화면은
`/_api/auth-mode` 하나만 호출하고 로그인 화면을 띄웁니다. 대시보드(`/_api/stats`,
`/_api/backends`)는 로그인 성공 뒤에 부릅니다. **다만 인증이 꺼진 NoAuth 모드에서는 여는
즉시 그 둘이 나가고, 어느 모드든 `/_api/stats` 를 직접 호출하는 것은 막히지 않습니다.**
그 경로의 비용과 격리 장치는 아래 「집계 조회 격리」 절에 있습니다.

## PostgreSQL 버전

차트는 PostgreSQL 을 배포하지 않습니다(`externalDatabase` 로 기존 것을 가리킵니다).
**서버가 시험되는 메이저는 16 과 18 입니다** — CI 가 두 버전에서 전 스위트를 돕니다.
17 은 그 사이라 돌 것으로 보지만 시험하지 않습니다. 16 이 하한입니다.

## 주요 values

| 키 | 기본값 | 설명 |
|----|--------|------|
| `storage.mode` | `s3` | `s3` 또는 `nfs` |
| `externalDatabase.host` | `""` | PostgreSQL 서비스명 |
| `externalDatabase.port` | `5432` | PostgreSQL 포트 |
| `secrets.useExternalSecret` | `true` | sealed-secret으로 Secret을 미리 주입했는지 여부 |
| `secrets.secretMasterKey` | (없음) | 설정 시 SigV4 인증 활성화, 비우면 NoAuth. `useExternalSecret: true`(기본)이면 이 값 대신 Secret 의 `auth-secret-master-key` 가 쓰입니다 |
| `auth.metricsToken` | `""` | `GET /_internal/metrics` 전용 **읽기 전용** 토큰. **이 경로를 여는 유일한 수단입니다** — 비우면 auth 를 켠 배포에서 `401` 입니다 (아래 참고). `useExternalSecret: true`(기본)이면 이 값 대신 Secret 의 `auth-metrics-token` 이 쓰입니다 |
| `secrets.rootAccessKeyId` · `secrets.rootSecretKey` | (없음) | root 키. **`secretMasterKey` 를 설정하면 필수** — 없으면 서버가 기동하지 않습니다 |
| `secrets.gcToken` | `""` | GC 전용 토큰. GC CronJob 이 이것을 씁니다 (아래 참고). `useExternalSecret: true`(기본)이면 이 값 대신 Secret 의 `auth-gc-token` 이 쓰입니다 |
| `ingress.enabled` | `false` | Ingress 활성화 |
| `config.maxUploadSizeBytes` | `10737418240` | 최대 업로드 크기 (10 GiB) |
| `config.maxUploadBytesInFlight` | `3221225472` | 동시 업로드 바디의 총 상주 바이트 상한 (3 GiB). 초과분은 `503 SlowDown`. **`0` = 무제한.** `resources.limits.memory` × 0.5 를 기준으로 함께 조정할 것 |
| `config.maxConcurrentUploads` | `96` | 동시 업로드 건수 상한. 위 바이트 예산의 보조 장치. **`config.dbMaxConnections`와의 대소 관계는 판정 보류** — `values.yaml` 주석 참고 |
| `config.requestTimeoutSecs` | `120` | 요청 처리 시한(초). 정의와 초과 시 동작은 [큰 업로드와 시한](#큰-업로드와-시한). `0` = 끔 |
| `config.requestMaxSecs` | `3600` | 요청 시작부터 응답 헤더까지의 절대 상한(초). 흐르는 본문도 이 시간에 끊습니다 ([큰 업로드와 시한](#큰-업로드와-시한)). `0` = 끔. 이미지 `0.1.37` 이상 |
| `config.s3ReadIdleTimeoutSecs` | `60` | S3 백엔드 본문 읽기(객체 GET, 멀티파트 조립의 파트 읽기)의 **무진행 시한**. 이 시간 동안 바이트가 안 오면 끊고, 전체 시간에는 상한이 없습니다. 멀티파트 조립의 진행 감시도 이 값을 씁니다 — **로컬 백엔드 포함** ([큰 업로드와 시한](#큰-업로드와-시한)). `0` = 끔(둘 다) — **운영에서 0 으로 두지 마십시오**: 조립은 요청 시한 밖에서 돌아, 멈춘 백엔드를 끊어 줄 다른 상한이 없습니다. 이미지 `0.1.37` 이상 |
| `config.s3RequestTimeoutSecs` | `30` | S3 의 HEAD·DELETE·LIST 와 5 MiB 이하 단일 PUT 의 전체 시한. 그 밖의 요청(더 큰 PUT·파트 PUT·멀티파트 개시와 쓰기·복사)은 이 시한 밖이고 요청 시한([큰 업로드와 시한](#큰-업로드와-시한))과 조립 진행 감시가 묶습니다. `0` = 끔 — **운영에서 0 으로 두지 마십시오**: HEAD·DELETE·LIST 에 시한이 없어 응답 없는 백엔드에서 GC 의 목록·삭제가 멈출 수 있습니다. `extraEnv` 의 `AWS_TIMEOUT` 이 있으면 이 시한은 `max(AWS_TIMEOUT, 이 값)` 이 되고, S3 GET(객체 GET 과 조립의 파트 읽기)의 응답 헤더 대기도 `max(AWS_TIMEOUT, config.s3ReadIdleTimeoutSecs)` 가 됩니다 — 본문 전송에는 걸리지 않고, `0` 인 키는 끈 채로 두며, 해석할 수 없는 값은 기동 경고와 함께 무시합니다. 그 밖의 S3 클라이언트 `AWS_*` 설정(`AWS_CONNECT_TIMEOUT`·`AWS_PROXY_URL`·`AWS_ALLOW_INVALID_CERTIFICATES` 등)은 그대로 읽히고, `AWS_CONNECT_TIMEOUT` 이 없으면 연결 시한은 5 초입니다. 이미지 `0.1.37` 이상 |
| `config.statsStatementTimeoutSecs` | `30` | 집계 조회 전용 풀의 쿼리 상한. 이 풀은 커넥션 1개로 요청 경로와 격리된다 (대상 목록은 아래 참고) |
| `config.statsWorkMemMb` | `0` | 집계 풀의 `work_mem` (MiB). `0` = 서버 값 사용. **PostgreSQL 쪽 메모리**를 쓰므로 PG 사이징 확인 후 조정할 것 |
| `config.dbMinConnections` | `2` | 항상 유지할 유휴 커넥션. `0`이면 뜸한 뒤 첫 요청이 접속 핸드셰이크 비용을 문다(실측 68ms → 0.5ms) |
| `config.gcDbMaxConnections` | `2` | GC 전용 풀 크기 |
| `config.softDeleteRetentionSecs` | `604800` | soft-delete된 `object_versions` **행** 중 GC 가 blob 과 함께 치우지 못한 것의 보존 기간. **되돌림 창이 아니다** (아래 참고) |
| `auth.cacheTtlSecs` | `10` | 자격증명 캐시 TTL. 폐기된 키·좁힌 정책이 실제로 막히기까지의 지연. 유출 대응 시 `0` |
| `auth.oidc.issuers` | `[]` | STS(`POST /`) 발급자 목록. **비우면 라우트를 마운트하지 않습니다.** 이미지 `0.1.28` 이상 (아래 「STS 임시 자격증명」) |
| `auth.oidc.caCerts` | `{}` | 발급자 항목의 `caFile` 이 가리킬 CA 파일(이름: PEM). `/etc/cas/oidc-ca` 에 마운트합니다. 이미지 `0.1.34` 이상 (아래 「STS 임시 자격증명」) |
| `serviceAccount.create` | `false` | `true` 면 차트가 ServiceAccount 를 만든다. `false` 면 기존 것을 쓴다 |
| `serviceAccount.automountToken` | `false` | 토큰 자동 마운트. 마운트된 토큰은 컨테이너가 뚫렸을 때 API 접근 수단이 되므로 기본 `false`. IRSA/Workload Identity 를 쓸 때, 그리고 `auth.oidc.issuers` 항목에 `jwksAuth: serviceaccount` 를 쓸 때만 `true` |
| `gc.automountToken` | `null` (= `serviceAccount.automountToken` 상속) | GC CronJob 파드에만 걸리는 토큰 자동 마운트. `jwksAuth: serviceaccount` 때문에 서버 쪽을 `true` 로 올린 배포에서, 쿠버네티스 API 를 부르지 않는 이 Job 만 `false` 로 남길 때 씁니다. `fullSweep` CronJob 에도 같이 적용됩니다 (차트 `0.1.37` 이상) |
| `serviceAccount.annotations` | `{}` | `create: true` 일 때 SA 에 붙일 애노테이션. IRSA · Workload Identity 설정 자리 |
| `resources.limits.memory` | `6Gi` | OOM 대응으로 올린 값. **당분간 유지할 것** — 하향 전제는 [values.yaml](values.yaml)의 `resources` 주석 참고 |
| `gc.enabled` | `true` | GC CronJob 활성화. 초기 마이그레이션 중에는 `false` 권장. **이미지 `0.1.17` 이하에서는 끄면 메모리 회수 경로도 사라진다** (아래 참고) |
| `gc.phases` | `"multipart,orphan,purge,sweep"` | 이 CronJob 이 돌릴 GC 단계. 쉼표 구분. **기본값은 넷 다라 CronJob 하나가 전부 돈다.** `""` 로 두면 서버 기본값(`sweep` 을 뺀 셋)이 적용된다 — `sweep` 을 `fullSweep` 으로 뗄 때 쓰는 값이다. `sweep` 만 데이터 크기를 따라간다 (아래 참고). **`orphan` 을 빼면 렌더가 거부한다** |
| `gc.fullSweep.enabled` | `false` | 전량 스캔(`sweep`)만 도는 두 번째 CronJob. **켜지 않으면 렌더가 거부한다**(`gc.phases` 에 `sweep` 을 직접 넣은 경우는 제외). `schedule` 은 UTC 이고 기본값을 그대로 쓰지 말 것 |
| `config.multipartTtlSecs` | `86400` | GC 가 미완료 멀티파트를 만료로 보는 기준(초). **운영에서 줄이지 말 것** — 진행 중인 업로드의 UploadPart·Complete 가 `404 NoSuchUpload` 로 실패한다 |
| `config.consoleEnabled` | `true` | `/_ui` 와 콘솔용 `/_api/*` 마운트 여부. `false` 여도 `/_api/gc/*` 는 남으므로 GC CronJob 은 그대로 동작한다 |
| `config.integrityCheck` | `log` | 클라이언트가 선언한 체크섬을 받은 바이트와 대조(이미지 `0.1.29` 이상). `off`·`log`·`enforce`. **기본값은 세고 기록만 하고 업로드를 거절하지 않는다.** `enforce` 로 올리기 전에 `cas_integrity_mismatch_total` 이 0 인지 확인할 것 — 오탐이 곧 업로드 실패다. 아래 참고 |
| `config.logFormat` | `text` | 로그 형식(이미지 `0.1.33` 이상). `text`·`json`. 아래 「로그」 참고 |
| `replicaCount` | `1` | **1을 유지할 것.** 늘리면 GC와 PUT 사이 durability 보호가 깨진다 (아래 참고) |
| `updateStrategy.type` | `Recreate` | 롤아웃 중 구·신 파드가 겹치지 않게 한다. 기본값 `RollingUpdate`는 `replicas=1`에서도 `maxSurge=1`이라 겹침 창이 생기고, 그 창에서 위 durability 보호가 깨진다. 대가는 롤아웃 중 짧은 중단 |
| `startupProbe.failureThreshold` | `60` | 기동 허용 시간 = `periodSeconds`(10초) × 이 값 = 600초 |

`maxUploadBytesInFlight` / `maxConcurrentUploads` 는 **cas-server 이미지 `0.1.16` 이상**에서만
동작합니다(`image.tag` 확인). 그 이하 이미지에서는 값을 설정해도 서버가 무시하므로, 상한이
걸린다고 믿는 상태로 방어 없이 운영하게 됩니다.
`limits.memory` 를 변경할 때 바이트 예산을 함께 조정하지 않으면, 상한이 걸리기 전에
OOMKilled 되거나(예산 > 한도) 방어선이 실효 없이 낮게 남습니다(예산 << 한도).

`CompleteMultipartUpload` 는 이미지 `0.1.37` 이상에서 조립하는 동안 `config.maxConcurrentUploads` 의 한 자리와,
**가장 큰 파트 크기에 16 MiB 를 더한 만큼**(가장 큰 파트 × 파트 수가 약 140 GiB 를 넘으면 16 MiB 대신 그 값/9000)의
바이트 예산을 예약하며, 그 값은 `config.maxUploadBytesInFlight` 로 잘립니다. 예약량(파트+16 MiB)이
예산에 닿는 업로드는 그래서 직렬화됩니다 — 그런 조립이 도는 동안 다른 PUT·UploadPart 는
`503 SlowDown` 을 받고, 그 Complete 도 다른 업로드가 하나도 진행 중이지 않을 때까지
`503 SlowDown` 을 받을 수 있습니다. 클라이언트는 재시도하십시오.

전체 설정값은 [values.yaml](values.yaml)을 참고하세요.

## 메트릭 스크레이프

`GET /_internal/metrics` 는 **`auth.metricsToken` 으로만 열립니다.** 이 엔드포인트에서만
통하고 다른 어떤 경로도 열지 않습니다.

**이 경로는 액세스 키로 열리지 않습니다** — SigV4 분기가 없어 root 키로도 `401` 입니다.
`metricsToken` 이 비면 auth 를 켠 배포에서는 `401`, NoAuth 배포에서는 무인증으로 열립니다.

`sealed-secret`에 `auth-metrics-token` 키를 추가합니다. deployment가 `optional: true`로
참조하므로 추가하지 않아도 파드는 기동하지만, **auth 를 켠 배포에서는 그때 스크레이프가
`401`** 입니다. **cas-server 이미지 `0.1.18` 이상**이 필요합니다.

**auth 가 꺼진 배포(`secrets.secretMasterKey` 가 빔)에서 `metricsToken` 만 채우고
`secrets.gcToken` 을 비우지 마세요.** 그 조합에서는 서버가 기동을 거부합니다 — metrics 만
잠기고 `POST /_internal/gc`(blob 물리 삭제)가 무인증으로 열려, 401 을 보고 보호된다고
오해하게 되기 때문입니다. `replicaCount: 1` 이라 기동 실패는 곧 전면 중단입니다.

**`adminToken` 은 이 판정에 들어가지 않습니다.** 폐기되어 어떤 경로도 열지 않으므로 그
값이 있어도 GC 는 잠기지 않습니다. 「admin 토큰이 차 있으니 해당 없다」로 읽고 `gcToken`
을 비우시면 **파드가 뜨지 않습니다.**

auth 를 켠 배포에서는 관리 평면이 토큰 없이도 401 로 닫히므로 해당하지 않습니다.

**Secret을 갱신했으면 파드를 직접 재시작해야 합니다.** `secrets.useExternalSecret: true`
(기본값)에서는 Helm이 Secret 내용을 볼 수 없어 체크섬을 걸 수 없고, 따라서
`kubectl apply -f sealed-secret.yaml`만으로는 파드가 교체되지 않습니다. env는 파드
생성 시점에 주입되므로 새 토큰이 반영되지 않은 채 스크레이프만 401이 되고,
원인이 "토큰이 틀렸나"로 보입니다.

```bash
kubectl rollout restart -n <namespace> deploy/<fullname>   # 릴리스명이 아니라 fullname
```

업그레이드와 함께 갱신한다면 **Secret을 먼저 적용**하고 `helm upgrade`하면 파드 교체와
함께 들어가므로 별도 재시작이 필요 없습니다.

차트는 `ServiceMonitor`를 포함하지 않습니다 — 모니터링 스택 구성이 배포마다 다르고, 차트가
만든 오브젝트가 모니터링 스택의 셀렉터에 맞지 않으면 **아무것도 수집되지 않는데 오브젝트는 존재하는**
상태가 되기 때문입니다. 대신 두 형태의 설정 예시를 아래에 둡니다.

### 노출되는 지표

| 지표 | 타입 | 단위 | 어느 풀·무엇 |
|---|---|---|---|
| `cas_upload_in_flight` | gauge | 건수 | 동시 업로드 |
| `cas_upload_in_flight_bytes` | gauge | 바이트 | 인플라이트 업로드가 **예약한** 바이트. 본문 길이를 아는 요청은 그 값이지만 **길이를 모르는 요청은 건당 5 MiB 고정으로 계상**되고, 멀티파트 조립은 그 업로드의 가장 큰 파트 크기에 16 MiB 를 더한 값(예산으로 잘림)으로 계상됩니다(이미지 `0.1.37` 이상 — [주요 values](#주요-values) 아래 `CompleteMultipartUpload` 문단). `aws-chunked` 요청의 본문 길이는 `x-amz-decoded-content-length` 에서 읽습니다(이미지 `0.1.27` 이상. 그 미만은 `Content-Length` 만 봤습니다 — 그 헤더가 없는 요청은 길이를 모르는 것으로 다뤘습니다). 실제 상주와 두 방향으로 어긋납니다 — 크기를 모르는 요청의 실제 상주는 스트리밍 경로 상한(파트 하나) 이내이고, dedup 히트는 메타 커밋 전에 해제되어 과대 계상됩니다. `maxUploadBytesInFlight` 의 판정 기준은 이 값이지 실측 RSS 가 아닙니다 |
| `cas_upload_limit` | gauge | 건수 | `maxConcurrentUploads` (`0`=무제한). **바이트 예산의 상한 게이지는 없습니다** |
| `cas_upload_rejected_total` | counter | 건수 | 건수·바이트 거절을 **함께** 셉니다. 구분하려면 위 두 게이지를 함께 보십시오 |
| `cas_blob_lock_map_entries` | gauge | 건수 | 진행 중인 쓰기가 걸린 **고유 해시 수**(대기자 포함). 이미지 `0.1.18` 이상에서 **유휴 시 `0`** |
| `cas_db_pool_connections` | gauge | 건수 | **요청 경로 풀만.** 현재값이고 max 가 아닙니다 |
| `cas_db_pool_idle_connections` | gauge | 건수 | 요청 경로 풀만 |
| `cas_db_pool_acquire_timeouts_total` | counter | 건수 | HTTP 오류 응답이 된 것만. 요청 경로 풀 + 집계 풀 + `dry_run=true` 의 GC 풀을 **합산**하며, `/_internal/health` 의 풀 타임아웃은 **세지 않습니다** |
| `cas_blob_dedup_total` | counter | 건수 | **PUT 이 기존 blob 에 맞은 횟수.** 데이터셋 중복률이 아닙니다 — 아래 참고. 이미지 `0.1.26` 이상에서 기동 직후 `0` 으로 나옵니다 |
| `cas_blob_put_bytes_total` | counter | 바이트 | 〃 |
| `cas_gc_deleted_blobs_total` | counter | 건수 | 이미지 `0.1.26` 이상에서 기동 직후 `0` 으로 나옵니다. 그 미만은 GC 가 한 번 돌아야 등록됐습니다 |
| `cas_gc_freed_bytes_total` | counter | 바이트 | 〃 |
| `cas_anonymous_get_total` | counter | 건수 | **`reason`·`cause` 라벨이 붙습니다.** `reason` 은 `unsigned` · `signed_valid` · `signed_invalid`, `cause` 는 `signed_invalid` 의 원인을 한 겹 더 가릅니다(나머지 둘은 `none`). `anonymousGet` 을 끄기 전에 깨질 소비자를 세는 값입니다 (아래 참고). `reason` 은 이미지 `0.1.24`, `cause` 는 `0.1.25` 이상 |
| `cas_gc_last_ran_at_seconds{phase}` | gauge | 유닉스 초 | 그 단계를 포함한 마지막 성공 실행의 시각. **파드가 재기동해도 남습니다**(기동 시 이력에서 되살립니다). `sweep` 은 `blobs` 를 끝까지 훑은 실행만 셉니다 — 아래 `cas_gc_last_halted` 의 멈춤으로 건너뛰었거나 도중에 끝난 `sweep` 은 이 값을 바꾸지 않습니다. 이미지 `0.1.25` 이상 — 다만 `0.1.25` 는 그 버전으로 올린 **직후의 재기동**에서 복원하지 못했습니다(이전 이력에 단계 축이 없습니다). `0.1.26` 이 그 행들도 되살립니다 |
| `cas_gc_last_duration_ms{phase}` | gauge | ms | 마지막 실행의 단계별 소요. 재기동 뒤 첫 실행까지 값이 없습니다 |
| `cas_gc_last_reclaimed_blobs{phase}` | gauge | 건수 | 그 단계가 회수한 blob 수. `orphan`·`sweep` 에만 나갑니다. **`sweep` 쪽이 후보 등록 누락을 보는 값입니다** |
| `cas_gc_last_status` | gauge | — | `0`=성공 `1`=**실행** 실패 `2`=실행 중. 항목 몇 건이 실패한 실행은 `0` 입니다 — 그 수는 `cas_gc_last_errors` 입니다 (이미지 `0.1.26` 이상). `0.1.25` 이하에서는 `errors > 0` 인 실행도 `1` 이었습니다 |
| `cas_gc_last_errors` | gauge | 건수 | 마지막 실행이 회수하지 못한 **항목** 수. **이미지 `0.1.26` 에서 새로 생겼습니다** — 그 미만에는 이 지표가 없습니다. 같은 값이 `GET /_api/gc/last-result`·`/history` 의 `errors` 필드로도 나가며, 그 계수가 `0.1.26` 에서 양방향으로 바뀌었습니다(같은 blob 이 두 단계에서 실패해도 1, 그리고 회수 직전 재확인 실패를 새로 셉니다 — CHANGELOG `0.1.33` 절). **재기동 뒤 첫 GC 실행까지 시리즈가 없습니다** |
| `cas_gc_last_halted` | gauge | — | `1` 이면 마지막 실행이 저장소 삭제를 멈췄습니다 — 저장소에 보낸 삭제가 하나도 성공하지 못한 묶음(1,000 개)이 3 번 이어진 경우로, 경고 로그 `GC: 저장소 삭제가 3 묶음 연속 실패` 가 함께 남습니다. 지우지 못한 blob 은 다음 실행이 다시 다루고, 그 수는 `cas_gc_last_errors` 에 있습니다. 멈추지 않은 실행과 실패로 끝난 실행은 `0` 입니다. `cas_gc_last_errors` 가 `0` 이 아닐 때 「일부 실패」와 「멈추고 나머지를 넘김」을 이 값으로 가릅니다. 단계의 끝에서 blob 을 하나씩 지우다 실패 한도(3 번 연속 또는 모두 20 번)에 닿아 멈춘 것은 여기에 들지 않아 `0` 이고, 경고 로그 `GC: 하나씩 지우기를 멈춘다` 로 봅니다. **재기동 뒤 첫 GC 실행까지 시리즈가 없습니다** (이미지 `0.1.39` 이상) |
| `cas_gc_candidates` / `cas_gc_candidate_bytes` | gauge | 건수 / 바이트 | 아직 지우지 못한 blob. 회수 후보 큐에, 앞선 실행이 지우지 못했거나 업로드가 실패해 파일이 남았을 수 있는 것을 더한 값입니다. GC 실행이 끝난 시점의 값이라 `orphan` 이 큐를 비운 직후를 가리킵니다 |
| `cas_authn_fail_total{plane,reason}` | counter | 건수 | **인증에 실패한 요청.** `plane` 은 `s3` · `admin` · `gc`, `reason` 은 `no_credentials` · `unknown_key` · `key_inactive` · `key_expired` · `key_is_template` · `secret_undecryptable` · `malformed_header` · `clock_skew` · `presigned_expired` · `presigned_expires_too_long` · `signature_mismatch` · `missing_payload_hash` · `other`. **어느 설정에도 딸리지 않습니다** — `anonymousGet` 을 내린 뒤 남은 `403` 의 원인을 가르는 지표가 이것입니다 (이미지 `0.1.30` 이상, 아래 참고) |
| `cas_authz_deny_total{action}` | counter | 건수 | **정책이 막은 요청.** 인증은 통과했고 그 키에 그 액션이 없는 경우입니다. 와이어에서는 위와 똑같은 `403` 이라, 이 축이 없으면 「자격증명을 고칠 일」과 「정책을 넓힐 일」이 한 숫자가 됩니다 (이미지 `0.1.30` 이상) |
| `cas_sts_issue_total{result}` | counter | 건수 | STS 발급. `result` 는 `issued`(새로 발급) · `reused`(살아 있는 세션 재사용). **성공 신호는 `issued` 가 아니라 `issued + reused` 입니다** — 살아 있는 세션이 있으면 그것을 그대로 돌려주므로 정상 동작 중에도 `issued` 가 멎어 있을 수 있습니다. **STS 를 켠 배포에만 나옵니다** (이미지 `0.1.28` 이상) |
| `cas_sts_reject_total{reason}` | counter | 건수 | STS 거절. `reason` 은 `invalid_token` · `expired_token` · `no_mapping` · `template_unusable` · `idp_unavailable` · `validation`. 〃 |
| `cas_integrity_mismatch_total{source}` | counter | 건수 | 선언 체크섬과 받은 바이트가 다른 건수. `source` 는 `content_sha256` · `trailer_checksum`(바이트가 어긋남) · `trailer_protocol`(`x-amz-trailer` 선언을 어김). **`config.integrityCheck` 가 `off` 가 아닌 배포에만 나옵니다** (이미지 `0.1.29` 이상). `log` 에서 이 값이 곧 `enforce` 의 예상 거절 건수입니다 — 요청당 한 번만 셉니다 |
| `cas_integrity_unchecked_total{algo,form}` | counter | 건수 | 체크섬이 왔는데 **대조하지 못한** 건수. `algo` 는 `sha1` · `other` 등 닫힌 집합이고 `form` 은 `trailer` · `header` 입니다. **여기 잡히는 것은 거절되지 않습니다** — 거절되는 것은 위의 `cas_integrity_mismatch_total` 입니다. 0 이 아니면 그만큼이 무검사로 통과하고 있습니다 |
| `cas_mpu_complete_total{result}` | counter | 건수 | 멀티파트 Complete 의 조립 결과. `result` 는 `ok` 또는 실패한 S3 오류 코드(`InternalError` · `SlowDown` · `ServiceUnavailable` · `InvalidPart` · `InvalidDigest` 등 열린 집합 — 실패 경보는 `result!="ok"` 로 거십시오)이며, 클라이언트가 받는 `<Error>` 본문의 코드는 `InternalError` 또는 `SlowDown` 뿐이라 라벨과 다를 수 있습니다. **`200` 본문의 `<Error>` 는 HTTP 지표에 성공으로 잡히므로 실패는 이 지표로 봅니다.** 헤더 전 오류(`400`·`404`·`503`)와 Abort 쪽 `SlowDown` 은 세지 않습니다. 헤더 뒤 실패는 요청 로그의 응답 줄에도 헤더 시점의 `200` 으로 남습니다([아키텍처 6장](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/docs/architecture.md#6-에러-코드-및-대응)) (이미지 `0.1.37` 이상) |
| `cas_mpu_complete_seconds` | histogram | 초 | 조립에 걸린 시간 (〃) |
| `cas_mpu_complete_running` | gauge | 건수 | 진행 중인 조립 작업 수. 클라이언트가 끊겨도 조립은 끝날 때까지 셉니다 (〃) |
| `cas_mpu_hash_combine_total{result}` | counter | 건수 | 조립 해시를 파트별 계산값으로 합친 결과와 실제 조립 결과의 대조. **대조만 하고 저장에는 쓰지 않습니다.** `match` · `mismatch` · `ineligible`(합칠 수 없는 파트 구성 — 파트가 둘 이상이고, 마지막을 뺀 파트가 모두 같은 2 의 거듭제곱 KiB 크기이며, 마지막 파트가 그 크기 이하여야 합니다. AWS CLI·boto3 기본 8 MiB 는 해당하고 5 MiB 는 아닙니다. 저장소가 파트 메타데이터를 거절한 경우도 여기입니다). 이 대조를 위해 S3 모드의 파트 객체에는 사용자 메타데이터 `x-amz-meta-cas-cv`·`x-amz-meta-cas-cv-offset`·`x-amz-meta-cas-part-hash` 가 붙고, 로컬 모드는 파트 옆에 `part_N.cv` 파일이 생깁니다. `mismatch` 는 `0` 이어야 합니다 — 오르면 경고 로그 `조립 해시 합치기 불일치` 의 `upload_id` 와 함께 알려 주십시오 (이미지 `0.1.37` 이상) |
| `cas_request_timeout_total{reason}` | counter | 건수 | `408` 건수. `reason` 은 `idle`(무진행 시한 `config.requestTimeoutSecs`) · `max`(절대 상한 `config.requestMaxSecs`). 정의는 [큰 업로드와 시한](#큰-업로드와-시한) (이미지 `0.1.37` 이상) |

### 지표가 나타나는 시점 — `absent()` 알림을 걸기 전에

**시리즈가 없는 것과 값이 `0` 인 것은 다릅니다.** 그 구분이 안 되면 「아무 일도 없었다」와
「지표가 사라졌다」와 「서버가 이상하다」가 화면에서 같아집니다.

| 지표 | 언제 나타나는가 | `absent()` |
|---|---|---|
| `cas_upload_in_flight` · `_bytes` · `cas_upload_limit` | 기동 직후 | 걸어도 됩니다 |
| `cas_blob_lock_map_entries` | 기동 직후 | 걸어도 됩니다 |
| `cas_db_pool_connections` · `_idle_connections` | 기동 직후 | 걸어도 됩니다 |
| `cas_upload_rejected_total` · `cas_db_pool_acquire_timeouts_total` | 기동 직후 | 걸어도 됩니다 |
| `cas_blob_put_bytes_total` · `cas_blob_dedup_total` · `cas_gc_deleted_blobs_total` · `cas_gc_freed_bytes_total` | 이미지 `0.1.26` 이상에서 기동 직후. 그 미만은 첫 이벤트 뒤 | `0.1.26` 이상에서 걸어도 됩니다 |
| `cas_anonymous_get_total{reason="unsigned"}` · `{reason="signed_valid"}` | `anonymousGet: true` 이고 이미지 `0.1.26` 이상이면 기동 직후 | 위와 같습니다. 끈 배포에는 나오지 않습니다 |
| `cas_anonymous_get_total{reason="signed_invalid"}` | 그 원인이 처음 생겼을 때 | **걸지 마십시오** — `cause` 라벨 값이 열려 있어 미리 등록하지 않습니다 |
| `cas_authn_fail_total{plane,reason}` · `cas_authz_deny_total{action}` | 이미지 `0.1.30` 이상이면 기동 직후. **어느 설정에서도 나옵니다** | 걸어도 됩니다. 이 둘은 설정을 따르지 않으므로 부재는 「그 이미지 미만이거나 서버가 이상하다」는 뜻입니다 |
| ~~`cas_sigv4_payload_hash_fallback_total{plane}`~~ | 이미지 `0.1.30` 에만 있었습니다. `0.1.31` 부터 **나오지 않습니다** | **걸어 둔 `absent()` 룰을 지우십시오** — 지우지 않으면 영원히 발화합니다. 그 자리는 `cas_authn_fail_total{reason="missing_payload_hash"}` 입니다 |
| `cas_gc_last_ran_at_seconds{phase}` | 기동 시 이력에서 복원 | 걸어도 됩니다. **GC 정지를 보는 알림은 이 값으로 겁니다** |
| `cas_gc_last_duration_ms{phase}` · `cas_gc_last_reclaimed_blobs{phase}` · `cas_gc_last_status` · `cas_gc_last_errors` · `cas_gc_last_halted` | **재기동 뒤 첫 GC 실행까지 없습니다** | **걸지 마십시오** — 재기동마다 울립니다 |
| `cas_gc_candidates` · `cas_gc_candidate_bytes` | 첫 GC 실행 뒤 | **걸지 마십시오** — 같은 이유 |
| `cas_sts_issue_total` · `cas_sts_reject_total` | STS 를 켠 배포에서 기동 직후 | 켠 배포에만 걸으십시오. `auth.oidc.issuers` 가 비었거나 auth 를 켜지 않으면 **시리즈가 없습니다** |
| `cas_integrity_mismatch_total{source}` | `config.integrityCheck` 가 `off` 가 아니고 이미지 `0.1.29` 이상이면 기동 직후 | 걸어도 됩니다. **시리즈의 부재가 「대조가 꺼져 있다」이므로 `absent()` 로 그것을 잡습니다** |
| `cas_mpu_complete_total{result}` | 이미지 `0.1.37` 이상이면 기동 직후 `ok` · `InternalError` · `SlowDown` 만 `0` 으로(그 밖의 `result` 는 처음 일어난 뒤) | 걸어도 됩니다 |
| `cas_mpu_complete_seconds` | 첫 조립이 끝난 뒤 | **걸지 마십시오** — 조립이 없던 파드에는 없습니다 |
| `cas_mpu_complete_running` · `cas_mpu_hash_combine_total{result}` | 이미지 `0.1.37` 이상이면 기동 직후 `0` 으로(`result` 셋 모두) | 걸어도 됩니다 |
| `cas_request_timeout_total{reason}` | 이미지 `0.1.37` 이상이면 기동 직후 `idle` · `max` 가 `0` 으로 | 걸어도 됩니다 |
| `cas_integrity_unchecked_total{algo,form}` | 못 세는 체크섬이 처음 왔을 때 | `rate()` 로 걸어도 됩니다. 부재는 「그런 요청이 없었다」이지 꺼진 것이 아닙니다 |

카운터와 달리 **`cas_gc_last_*` 게이지는 `0` 으로 등록하지 않습니다.** `cas_gc_last_status`
의 `0` 은 「마지막 실행이 성공」이고 `cas_gc_last_ran_at_seconds` 의 `0` 은 1970-01-01
입니다 — 없는 것보다 나쁜 값입니다.

`cas_gc_last_ran_at_seconds` 하나만 복원하는 이유도 같습니다. 그 값은 절대 시각이라 옛
실행의 것이어도 뜻이 그대로지만, 나머지는 「마지막 실행이 이랬다」라서 그 실행이 이
프로세스의 것이 아니면 틀린 말이 됩니다.

각 `cas_*` 의 라벨은 위 표에 적었습니다. **`cas_gc_last_*` 안에서 갈리는 것만 주의하십시오** —
`phase` 가 붙는 것은 `cas_gc_last_ran_at_seconds` · `cas_gc_last_duration_ms` ·
`cas_gc_last_reclaimed_blobs` 셋이고, **`cas_gc_last_status` · `cas_gc_last_errors` ·
`cas_gc_last_halted` 에는 라벨이 없습니다**(실행 단위 값이라 단계로 갈리지 않습니다). 그 둘에 `sum by (phase)` 를
쓰면 빈 라벨이 나옵니다.

같은 엔드포인트에 `axum_http_requests_total` · `axum_http_requests_duration_seconds` ·
`axum_http_requests_pending` 이 함께 나옵니다. 앞의 둘은 `endpoint`/`method`/`status` 를,
**`axum_http_requests_pending` 은 `endpoint`/`method` 만** 답니다(경로는 라우트 패턴으로
정규화되므로 키마다 늘지는 않습니다).

**`cas_blob_dedup_total` 을 중복률로 읽지 마십시오.** 이 카운터가 세는 것은 **PUT 경로에서
기존 blob 을 만난 횟수**이고, 다음을 세지 않습니다.

- **`CopyObject`** — 기존 blob 을 가리키는 행만 추가하므로 이 값이 움직이지 않습니다.
- **프로세스 재시작 이전분** — 프로세스 수명 카운터라 파드가 바뀌면 `0` 부터 다시 셉니다.

**데이터셋 전체의 중복률은 이 값으로 구할 수 없습니다.** 그 값은 `/_api/stats` 의
`object_count` 와 `blob_count` 로 구합니다. 둘 다 조인 없는 집계라 기본 응답에 항상
들어 있습니다 — 무거운 용량 계산은 `?sizes=true` 를 붙였을 때만 돕니다.

```
개수 기준 중복률 ≥ 1 - blob_count / object_count
```

**하한입니다.** `blob_count` 는 `blobs` 전수라 GC 가 아직 회수하지 않은 blob 을 포함하고,
`object_count` 는 live 최신 버전만 셉니다. 분모가 부풀어 있으므로 실제 중복률은 이 값
이상입니다. 콘솔이 이 카드를 `≥` 로 표시하는 이유가 그것이고, GC 대기분이 live 오브젝트보다
많으면 값이 음수가 되므로 `N/A` 로 냅니다.

모수가 맞는 값(live 오브젝트가 참조하는 고유 blob 만)은 `?sizes=true` 가 필요하고, 이 조회는
`object_versions` × `blobs` 조인이라 데이터가 커지면 `config.statsStatementTimeoutSecs` 에 걸릴 수
있습니다(아래 "집계 조회 격리" 절).

**풀별 분리는 없습니다** — `cas_db_pool_connections` 로는 집계 격리가 동작하는지 판정할 수
없습니다. 격리 확인은 "집계 조회 격리" 절의 방법을 쓰십시오.

### `anonymousGet` 을 끈 뒤 남은 `403` 을 가르는 방법 (이미지 `0.1.30` 이상)

`cas_anonymous_get_total` 은 **`auth.anonymousGet: false` 로 내리면 시리즈 자체가
사라집니다.** 시리즈의 존재가 「익명 읽기가 열려 있다」를 뜻해야 하기 때문인데, 정작 원인을
알고 싶은 시점은 내린 뒤입니다. 그 자리를 아래 둘이 메웁니다 — **설정과 무관하게 기동 직후
`0` 으로 등록되므로 사라지지 않습니다.**

```
cas_authn_fail_total{plane,reason}   인증이 실패했다. reason 이 원인이다
cas_authz_deny_total{action}         인증은 통과했고 정책이 막았다
```

`axum_http_requests_total{status="403"}` 하나에 뭉쳐 보이던 것이 이것으로 갈립니다.

| 증상 | 보이는 값 | 고치는 곳 |
|---|---|---|
| 자격증명을 배선하지 않은 소비자 | `cas_authn_fail_total{reason="no_credentials"}` | 그 클라이언트에 키(또는 STS)를 줍니다 |
| 폐기·삭제한 키를 아직 쓰는 클라이언트 | `{reason="unknown_key"}` · `{reason="key_inactive"}` | 그 워크로드를 새 자격증명으로 옮깁니다 |
| presigned URL 이 만료됐다 | `{reason="presigned_expired"}` | 발급 쪽 만료를 늘리거나 재발급합니다 |
| presigned URL 의 유효 시간이 7 일(604800 초)을 넘는다 | `{reason="presigned_expires_too_long"}` | 발급 쪽 유효 시간을 7 일 이하로 줄입니다. **이쪽은 `400` 입니다** |
| 세션 자격증명이 만료됐다 | `{reason="key_expired"}` | 갱신 주기와 `expirationSeconds` 를 봅니다 |
| 클라이언트 배선(값 잘림·시계) | `{reason="signature_mismatch"}` · `{reason="clock_skew"}` | 그 클라이언트를 고칩니다 |
| `x-amz-content-sha256` 을 안 싣는 서명기 | `{reason="missing_payload_hash"}` | 그 클라이언트가 그 헤더를 싣게 합니다. **이쪽은 `400` 입니다** |
| 정책이 좁다 | `cas_authz_deny_total{action="GetObject"}` | 그 키의 정책을 넓힙니다 |

주의: **`malformed_header` · `missing_payload_hash` · `presigned_expires_too_long` 은 `400` 이고, `other` 는 서버 내부 오류라 `5xx` 일 수 있습니다.**
나머지 `reason` 은 `403` 입니다. 두 카운터의 합을 `axum_http_requests_total{status="403"}` 과
맞대실 때는 그 넷을 빼고 세십시오. 반대로 STS(`POST /`)의 `403` 은 이 둘이 아니라
`cas_sts_reject_total{reason}` 에 잡히고, GC·관리 경로의 Bearer 토큰 실패는 `401` 이라 어느
카운터에도 들어가지 않습니다.

**내리기 전에 보던 `cas_anonymous_get_total{reason}` 과의 대응입니다.** 내린 뒤 그 시리즈는
사라지므로, 전후를 이어 보려면 이 표를 씁니다.

| 내리기 전 | 내린 뒤 |
|---|---|
| `{reason="unsigned"}` | `cas_authn_fail_total{plane="s3", reason="no_credentials"}` |
| `{reason="signed_invalid", cause=X}` | `cas_authn_fail_total{plane="s3", reason=X}` — `cause` 와 `reason` 이 같은 값입니다 |
| `{reason="signed_valid"}` | **전용 시리즈가 없습니다.** 가장 가까운 값은 객체 경로의 성공 응답 수 — `axum_http_requests_total{endpoint="/{bucket}/{*key}", method=~"GET\|HEAD", status=~"2.."}` 입니다(presigned 포함). **같은 값은 아닙니다** — 아래를 보십시오 |

**주의:** **`signed_valid` 이 그대로 성공으로 넘어오지는 않습니다.** 익명 경로는 정책을 건너뛰므로,
그 키에 `GetObject` 가 없어도 `signed_valid` 로 세어집니다. 내리면 그 요청들은
`cas_authz_deny_total` 의 `403` 이 됩니다 — 내린 뒤 성공 수가 `signed_valid` 보다 작다면
먼저 그 카운터를 보십시오.

**주의:** **`anonymousGet: true` 인 동안에는 객체 `GET`·`HEAD` 가 `missing_payload_hash` 로
거절되지 않습니다.** 그 경로는 인증 결과와 무관하게 통과하므로 그 헤더를 빼먹은
요청도 200 이고, `cas_anonymous_get_total{reason="signed_invalid", cause="missing_payload_hash"}`
에만 남습니다. 내리면 그때부터 `400` 입니다.

**403 을 받은 요청자는 로그로 찾습니다.** 지표에는 출발지를 라벨로 두지 않습니다(값이
끝없이 늘어나기 때문입니다). **요청자 단서가 붙는 것은 인증 실패뿐입니다** — 정책 거절에는 `peer`·`ua` 가
없습니다(데이터 평면은 `info` 의 `authz ... result="deny"` 줄에 `key_id`·`action`, 관리
평면은 `warn` 의 `admin authz fail` 줄에 `key_id`·`required`·`path`). 인증 실패는 한 건마다
`warn` 으로 아래가 나가고, **`RUST_LOG=info` 에서 보입니다.**

```
WARN authn fail path="/bucket/key" reason="key_inactive" key_id="CASK…" peer=10.42.3.17:51234
                ua="Boto3/1.40.50 Python/3.11" error=…
```

문자열 필드는 따옴표로 감싸 나옵니다 — `grep` 하실 때는 `reason="key_inactive"` 처럼 찾으십시오.
`peer` 는 서버가 받은 TCP 연결의 출발지이고, **호출자 주소라는 보장은 없습니다.**
NodePort(`externalTrafficPolicy: Cluster`)·인그레스·리버스 프록시를 거치면 노드나 프록시
주소가 보입니다. ClusterIP 경유가 파드 IP 로 보이는지는 CNI·kube-proxy 설정에 달려 있으므로
배포에서 한 번 확인하십시오. `ua` 는 요청자가 정하는 값이라 제어문자를 지우고 200 자로 자릅니다(없으면 `-`).
관리 평면은 같은 필드를 `admin authn fail` 로 냅니다.

> 로그 보존 창이 짧은 배포에서는 이 줄을 사후에 되짚을 수 없습니다. 그래서 **원인(`reason`)은
> 지표에도 싣습니다** — 위 두 카운터가 그것입니다. 로그가 필요한 것은 요청자를 찾을 때뿐입니다.

### Prometheus Operator 를 쓰는 경우

`ServiceMonitor` 를 직접 만드십시오. 포트는 **이름이 `http`** 입니다(`metrics` 가 아닙니다).

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: cas-server
  namespace: <cas 네임스페이스>
  labels:
    release: <Prometheus 릴리스명>     # Prometheus 의 serviceMonitorSelector 와 맞아야 합니다
spec:
  namespaceSelector:
    matchNames: ["<cas 네임스페이스>"]
  selector:
    matchLabels:
      app.kubernetes.io/name: cas-server
      app.kubernetes.io/instance: <helm 릴리스명>
  endpoints:
    - port: http
      path: /_internal/metrics
      interval: 30s
      authorization:
        type: Bearer
        credentials:
          name: <fullname>
          key: auth-metrics-token
```

`authorization` 은 Operator `0.49` 이상입니다. 그보다 낮으면
`bearerTokenSecret: {name: <fullname>, key: auth-metrics-token}` 을 쓰십시오.

### Operator 없이 `scrape_configs` 로 수집하는 경우

**`ServiceMonitor` 오브젝트는 Operator 가 없으면 아무 일도 하지 않습니다.** CRD 만 있고
컨트롤러가 없으면 `kubectl apply` 는 성공하고 리소스는 남지만, 그것을 읽어 스크레이프
설정을 만드는 주체가 없습니다. 그 경우 아래를 Prometheus 설정에 직접 넣으십시오.

```yaml
- job_name: cas-server-metrics
  scrape_interval: 30s
  scrape_timeout: 10s
  metrics_path: /_internal/metrics
  scheme: http
  authorization:
    type: Bearer
    credentials_file: /etc/secrets/cas-metrics/auth-metrics-token
  kubernetes_sd_configs:
    - role: endpoints
      namespaces:
        names: ["<cas 네임스페이스>"]
  relabel_configs:
    - source_labels: [__meta_kubernetes_service_label_app_kubernetes_io_name]
      action: keep
      regex: cas-server
    - source_labels: [__meta_kubernetes_service_label_app_kubernetes_io_instance]
      action: keep
      regex: <helm 릴리스명>
    - source_labels: [__meta_kubernetes_endpoint_port_name]
      action: keep
      regex: http
    - source_labels: [__meta_kubernetes_namespace]
      target_label: namespace
    - source_labels: [__meta_kubernetes_service_name]
      target_label: service
    - source_labels: [__meta_kubernetes_pod_name]
      target_label: pod
```

**`authorization.credentials_file` 은 Prometheus `2.26.0` 이상입니다.** 그보다 낮으면 그 세 줄을
`bearer_token_file: /etc/secrets/cas-metrics/auth-metrics-token` 한 줄로 바꾸십시오.

**토큰은 파일로 마운트합니다.** 설정이 ConfigMap 에서 오므로 시크릿 값을 그 안에 넣을 수
없습니다. `prometheus-community/prometheus` 차트라면 이렇습니다.

```yaml
server:
  extraSecretMounts:
    - name: cas-metrics-token
      mountPath: /etc/secrets/cas-metrics
      subPath: ""
      secretName: cas-metrics-token
      readOnly: true
```

**Secret 은 네임스페이스 자원이므로 Prometheus 쪽에 복사본이 필요합니다.**

```bash
kubectl -n <prometheus 네임스페이스> create secret generic cas-metrics-token \
  --from-literal=auth-metrics-token='<sealed-secret 의 같은 값>'
```

Secret 전체를 마운트하면 파일 이름이 키 이름이 되므로 경로가
`/etc/secrets/cas-metrics/auth-metrics-token` 이 됩니다. 파일 끝의 개행은 무시됩니다.

**`role: endpoints` 디스커버리에는 `services`·`endpoints`·`pods` 에 대한 `get,list,watch`
권한이 필요합니다.** 위 차트는 `rbac.create: true` 기본값에서 이미 부여합니다.

**어노테이션 디스커버리로는 붙일 수 없습니다** — `Authorization` 헤더를 넣을 수단이 없어
401 이 됩니다. 차트는 `prometheus.io/*` 애노테이션을 붙이지 않으므로, 과거에 손으로 붙여
두었다면 제거하십시오. 남아 있으면 위 job 과 별개로 계속 401 을 냅니다.

## GC 단계와 두 CronJob

GC는 네 단계이고 `sweep` 만 `blobs` 전체를 훑습니다. 나머지 셋은 인덱스나 후보 큐로
처리되어 규모의 영향을 받지 않습니다.

| 단계 | 무엇을 | 비용 |
|---|---|---|
| `multipart` | 만료된 미완료 멀티파트의 파트 회수. 이미지 `0.1.37` 이상은 `tmp/` 아래 24 시간 지난 업로드 스테이징 파일·객체도 지웁니다(네이티브 멀티파트는 못 봅니다) | 인덱스 + `tmp/` 목록 |
| `orphan` | 회수 후보 큐를 확인해 blob 물리 삭제 | O(삭제·덮어쓰기 건수) |
| `purge` | 보존 기간 지난 삭제 레코드 정리 | 인덱스 |
| `sweep` | `blobs` 전량 안티조인 | **O(테이블 크기)** |

기본값은 CronJob 하나가 넷을 다 도는 것입니다. `sweep` 이 오래 걸리기 시작하면 이렇게 뗍니다.

```yaml
gc:
  schedule: "0 2 * * 0"       # UTC. 주간 — multipart, orphan, purge
  phases: ""
  fullSweep:
    enabled: true
    schedule: "0 3 1 * *"     # UTC. 월간 — sweep 만. 이 값을 그대로 쓰지 말 것
```

`schedule` 은 둘 다 UTC 입니다. `0 3 1 * *` 는 UTC+9 에서 정오이고, 그 시각에 전량 스캔이
돌면 같은 인스턴스의 다른 데이터베이스 페이지 캐시까지 밀려납니다. 백업·덤프 일정과
겹치지 않는 시각으로 정하십시오.

`gc.fullSweep` 은 미뤄도 되는 Job 이 아닙니다. 같은 내용을 가리키던 마지막 두 참조가 서로
다른 키에서 동시에 지워지면 후보가 등록되지 않고, 그렇게 빠진 blob 을 찾는 경로가 `sweep`
뿐입니다.

`helm install`·`upgrade` 가 거부하는 조합 둘입니다.

- `gc.phases` 에 `orphan` 이 없다 — 큐를 비우는 경로가 그것뿐입니다.
- `fullSweep` 이 꺼져 있고 `gc.phases` 에도 `sweep` 이 없다 — 전량 스캔이 사라집니다.

회수를 아예 돌리지 않을 의도라면 `gc.enabled: false` 로 두십시오.

### 지금 회수 대기 중인 것을 보는 방법 (이미지 `0.1.26` 이상)

```bash
curl -s -H "Authorization: Bearer $GC_TOKEN" \
  http://cas-server:8080/_api/gc/candidates
# {"count": 1234, "estimated_bytes": 5678901}
```

**`/_api/gc/orphan-count` 는 이미지 `0.1.29` 부터 `410 Gone` 입니다.** 값을 내지 않고
DB 도 타지 않습니다. 그 이전 이미지에서는 `blobs` 전량을 안티조인하느라 226 GB 규모에서
30 초 `config.statsStatementTimeoutSecs` 를 넘겨 항상 `500` 이었고, 그동안 집계 조회가 함께
막혔습니다(「집계 조회 격리」 절). 두 값은 서로를 포함하지 않으므로 예전 값과 비교하지
마십시오.

지표 `cas_gc_candidates` 는 **마지막 GC 실행이 끝난 시점**의 값이고 이 엔드포인트는
**조회 시점**의 값입니다. 둘을 빼서 보지 마십시오 — 그 사이에 생긴 정상 후보가 차이에
그대로 잡힙니다.

### `sweep` 이 회수하는 것이 후보 등록 누락 신호입니다

후보 등록이 완전하면 전량 스캔이 회수할 것이 없으므로
`cas_gc_last_reclaimed_blobs{phase="sweep"}` 이 `0` 에 수렴합니다. `0` 이 아닌 만큼이
등록에서 빠진 것입니다. 이전 실행이 지우지 못한 blob 을 `sweep` 이 치운 수는 여기에 들지 않습니다.

**다만 알림은 두 번째 `sweep` 실행부터 거십시오.** 첫 실행의 값에는 후보 큐가 생기기
전부터 있던 존량이 함께 들어 있어 갈리지 않습니다. `sweep` 은 배치 상한 없이 전량을 한
실행에 훑으므로 존량은 그 한 번에 전부 빠집니다.

주기는 데이터 크기가 아니라 **회수 대상이 쌓이는 속도**로 정하십시오. 스캔 비용은 회수할
blob 이 0건이든 수천 건이든 같습니다. 판단 기준과 미루는 비용 계산은
[docs/usage.md](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/docs/usage.md) 의 "주기를 정하는 기준" 을 참고하십시오.

`gc.phases` 는 이미지 `0.1.20` 이상이 해석합니다. **`sweep` 은 `0.1.25` 이상**이라,
`0.1.20`~`0.1.24` 에 보내면 서버가 `400` 으로 거절하고 그 Job 이 실패합니다.

## 관리 API 자격증명 (이미지 `0.1.21` 이상)

관리 평면은 `/_admin/*`(액세스 키·정책 관리)과 GC(`POST /_internal/gc`, `GET /_api/gc/*`)
둘입니다. `/_admin/*` 은 액세스 키로만 열리고, GC 는 Bearer 토큰으로도 열립니다.

| 자격증명 | `/_admin/*` | GC | 폐기 | 로그의 행위자 |
|---|---|---|---|---|
| root 액세스 키 | 열림 | 열림 | 값 교체 + 재배포 | `CASKroot` |
| 관리 정책 액세스 키 | 정책대로 | 정책대로 | 그 키만 즉시 | `key_id` |
| GC 토큰 | 닫힘 | 열림 | 값 교체 + 재배포 | `<bearer>` |

| 액션 | 여는 것 |
|---|---|
| `cas:ReadAccessKeys` | 키·정책 목록 조회, 키 단건 조회, `GET /_admin/sts-identities` |
| `cas:ManageAccessKeys` | 키 발급·폐기, 정책 추가·삭제, 신원 매핑 등록·삭제 **+ 위 조회 전부** |
| `cas:ReadGc` | `GET /_api/gc/*` |
| `cas:RunGc` | `POST /_internal/gc` **+ GC 조회** |

**신원 매핑(`/_admin/sts-identities`)에는 새 액션을 두지 않았습니다.**
`cas:ManageAccessKeys` 를 가진 주체는 이미 아무 정책이나 붙인 키를 만들 수 있으므로, 외부
신원을 템플릿에 잇는 능력이 새 권한을 주지 않습니다.

정책의 `"*"` 는 데이터 평면 액션에만 걸립니다 — 관리 권한은 이름을 적은 정책에만 붙습니다.
정의되지 않은 액션 이름은 `400` 으로 거절합니다.

**콘솔은 토큰을 받지 않습니다.** 화면은 로그인한 키의 정책으로 열리고, 판정은
`GET /_api/whoami` 한 번입니다. 권한이 없는 화면은 탭이 표시되지 않습니다.

| 화면 | 필요한 권한 |
|---|---|
| Keys 탭 (목록) | `cas:ReadAccessKeys` 또는 `cas:ManageAccessKeys` |
| 키 발급 · revoke 버튼 | `cas:ManageAccessKeys` |
| GC 탭 · Dashboard 의 Last GC | `cas:ReadGc` 또는 `cas:RunGc` |
| GC 실행 · Dry-run 버튼 | `cas:RunGc` |

사람마다 키를 하나씩 주면 관리자를 둘 이상 둘 수 있고, 한 사람을 끊을 때 나머지가 살아
있습니다. 부트스트랩은 root 키로 합니다.

`/_admin/*` 은 **SigV4 서명으로만** 열립니다. 아래 `$SIGV4` 는 서명 헤더 묶음을 뜻하며,
손으로 만들지 말고 `awscurl` 같은 서명 도구를 쓰십시오 (`--service s3`, region 은 아무
값이나 됩니다 — 서버는 클라이언트가 선언한 값으로 서명 키를 유도합니다).

**그 묶음에 `x-amz-content-sha256` 이 들어가야 합니다.** 서버는 그 헤더 값을 payload
hash 로 쓰고, **없거나 비어 있으면 `400 InvalidRequest` 로 거절합니다**(이미지 `0.1.31`
이상). 빈 바디의 SHA256 으로 서명하면서 그 헤더를 붙이지 않는 범용 SigV4 서명기가
그렇습니다. 데이터 평면도 같은 규칙입니다.

`0.1.30` 이하는 그 헤더가 없으면 `UNSIGNED-PAYLOAD` 로 보고 통과시켰습니다. 그때도
범용 서명기는 `403 SignatureDoesNotMatch` 였으므로 — 서명 대상이 어긋나서입니다 —
그 서명기를 쓰는 클라이언트는 **이전에도 동작하지 않았고** 상태코드만 403 에서 400 으로
바뀝니다. presigned 는 규격이 `UNSIGNED-PAYLOAD` 를 못박고 있어 그 헤더가 오지 않는
것이 정상이고, 이 거절의 대상이 아닙니다.

```bash
curl -X POST "$BASE/_admin/access-keys" -H "$SIGV4" \
  -H "Content-Type: application/json" -d '{"description":"alice"}'

curl -X POST "$BASE/_admin/access-keys/$KEY_ID/policies" -H "$SIGV4" \
  -H "Content-Type: application/json" -d '{"effect":"allow","action":"cas:ManageAccessKeys"}'
```

조회는 셋입니다 (이미지 `0.1.24` 이상 — 단건 조회와 `?active=` 가 그 버전부터입니다).

```bash
curl "$BASE/_admin/access-keys"              -H "$SIGV4"
curl "$BASE/_admin/access-keys?active=true"  -H "$SIGV4"
curl "$BASE/_admin/access-keys/$KEY_ID"      -H "$SIGV4"
```

**목록의 기본값은 `?kind=static,template` 입니다**(이미지 `0.1.28` 이상). STS 가 만드는
`kind=session` 키는 명시하셔야 나옵니다 — 이 API 에는 커서도 LIMIT 도 없어서, 발급 횟수만큼
느는 목록을 기본에 넣지 않습니다.

```bash
curl "$BASE/_admin/access-keys?kind=session" -H "$SIGV4"
```

**단건 조회는 폐기된 키도 `200` 으로 돌려줍니다** (`is_active: false`). `404` 는 그 `key_id`
가 없을 때뿐입니다 — 「폐기됐다」 와 「애초에 없다」 를 가르기 위한 것이라, 상위 시스템이
폐기 여부로 재발급을 판정한다면 이 구분에 기대십시오.

`?active=` 는 폐기 여부만 봅니다. **만료된 키도 폐기하지 않았으면 `active=true` 에
들어옵니다** — 만료와 폐기는 다른 상태입니다.

> **`cas:ManageAccessKeys` 는 사실상 전권입니다.** 그 키는 아무 정책이나 붙인 새 키를 만들 수
> 있으므로 데이터 전체에 접근하는 키도 만들 수 있습니다.

### 어느 자격증명을 어디에 주는가

쓰는 곳마다 필요한 만큼만 주십시오. 행위자가 로그에 남는 쪽(액세스 키)을 먼저 고려하십시오.

| 쓰는 곳 | 주는 것 |
|---|---|
| 사람 · 키 관리를 대신하는 외부 시스템 | 관리 정책 액세스 키 |
| GC CronJob | GC 토큰 (`auth-gc-token`) |
| 모니터링 스크레이프 | metrics 토큰 (`auth-metrics-token`) |
| 부트스트랩 · 비상 접근 | root 액세스 키 |

GC 토큰에는 켜기/끄기 값이 없습니다 — Secret 의 `auth-gc-token` 에 값을 넣으면 서버와
CronJob 이 둘 다 그것을 씁니다. 비면 auth 를 켠 배포에서 GC 의 bearer 경로가 닫힙니다
(`cas:RunGc` 를 가진 키의 SigV4 경로는 그대로입니다).
`useExternalSecret: false` 로 차트가 Secret 을 만드는 경우에만 `secrets.gcToken` 에 넣습니다.

**`secrets.rootAccessKeyId` / `secrets.rootSecretKey` 를 채우셨으면 `secrets.secretMasterKey`
도 채워야 합니다**(이미지 `0.1.27` 이상). 마스터 키만 비면 서버는 그것을 **NoAuth 배포**로
읽어 인증 없이 서비스하므로, `0.1.27` 부터 그 조합을 기동에서 거부합니다.
의도한 NoAuth 배포라면 셋을 모두 비우십시오. `useExternalSecret: true`(기본값)면 비울
자리는 외부 Secret 의 `auth-secret-master-key` · `auth-root-access-key-id` ·
`auth-root-secret-key` 이고, `false` 면 위의 `secrets.*` 입니다.

**admin 토큰은 폐기됐습니다**(이미지 `0.1.24` 이상). **새 배포에서는 `auth-admin-token` 을
만들지 마십시오** — 차트 `0.1.31` 부터 기본 설치가 그 키를 만들지 않고, deployment 도
`optional` 로 참조합니다.

**이미 그 키를 들고 있으면 지우셔도 됩니다.** 차트 `0.1.30` 까지는 필수 참조라 지우면
파드가 기동하지 못했습니다. 값만 비운 채로 두어도 되고, 그 경우 서버가 무시했다고 기동 로그에
남깁니다 — sealed-secret 을 회전할 때 함께 지우는 것이 편합니다.

`gcToken` · `auth.metricsToken` 의 admin 토큰 폴백도 함께 사라졌습니다. **올리기 전에 그
둘을 채웠는지 확인하십시오** — 비어 있으면 GC 와 스크레이프가 `401` 이 됩니다. 사유와 이행
절차는 CHANGELOG `0.1.28`·`0.1.31` 을 보십시오.

NoAuth 배포(`secretMasterKey` 가 빔)에는 액세스 키가 없으므로 `gcToken` 이 GC 의 유일한
자격증명입니다. 그 모드에서 `metricsToken` 이 비면 메트릭은 무인증으로 열립니다.

## STS 임시 자격증명 (이미지 `0.1.28` 이상)

워크로드가 OIDC 토큰(쿠버네티스 ServiceAccount 토큰 등)을 수명 있는 CAS 자격증명으로
바꿉니다. 파드 스펙과 Secret 에서 장수명 액세스 키를 없애는 것이 목적입니다.

액션 이름을 AWS 와 맞췄으므로 **SDK 의 내장 web identity 제공자가 그대로 붙습니다** —
붙임코드는 없습니다.

```
POST /  ·  Action=AssumeRoleWithWebIdentity
```

`auth.oidc.issuers` 가 비어 있으면 라우트를 마운트하지 않습니다. auth 를 켜지 않으신
배포에서도 뜨지 않습니다 — 판정할 정책이 없기 때문입니다.

### 켜는 순서

**⑴ 발급자를 설정합니다.**

```yaml
auth:
  oidc:
    issuers:
      - issuer: https://kubernetes.default.svc.cluster.local   # 토큰의 iss 와 같아야 합니다
        audience: <projected 볼륨의 audience 와 같은 값>
        jwksUri: https://<API 서버>:6443/openid/v1/jwks  # issuer 와 호스트가 다를 때
        jwksAuth: serviceaccount                        # JWKS 가 익명에 403 일 때

serviceAccount:
  automountToken: true    # jwksAuth: serviceaccount 를 쓰시면 필수입니다
```

**`issuer` 는 클러스터가 광고하는 값이어야 합니다.**
`kubectl get --raw /.well-known/openid-configuration` 의 `issuer` 를 확인하십시오 —
kubeadm 기본 구성은 위 예시의 `https://kubernetes.default.svc.cluster.local` 입니다.

`jwksUri` 를 비우시면 `{issuer}/.well-known/openid-configuration` 에서 찾습니다.
광고된 주소가 `https` 가 아니면 거부하고, `https` → `http` 리다이렉트도 거부합니다.

**`jwksAuth: serviceaccount` 는 파드의 SA 토큰을 디스커버리 요청과 JWKS 요청에 `Bearer`
로 싣습니다.** 광고된 JWKS 호스트는 발급자와 달라도 됩니다 — **발급자를 신뢰하는 만큼
그 문서가 가리키는 호스트도 신뢰하게 됩니다.** 좁히시려면 `jwksUri` 를 명시하십시오.

**광고값이 IP 주소여도 TLS 검증은 통과합니다.** 쿠버네티스 디스커버리 문서가 `jwks_uri` 로
컨트롤플레인 노드 IP 를 광고하는 구성이 흔한데, 서버의 TLS 스택(rustls)은 인증서의
`iPAddress` SAN 을 검증하므로 그 주소로도 정상 동작합니다. **다만 그 값은 노드 한 대를
가리킵니다** — 컨트롤플레인이 여럿이면 그 노드의 장애가 곧 인증 장애가 되므로, 엔드포인트
여럿 뒤에 있는 서비스 DNS 이름을 `jwksUri` 에 명시하시는 편이 낫습니다.

**사내 CA 가 서명한 IdP 는 `caFile` 로 그 CA 를 더합니다**(이미지 `0.1.34` 이상).
서버는 공개 CA 만 믿으므로, 없으면 `IDPCommunicationError`(500)입니다.

```yaml
auth:
  oidc:
    issuers:
      - issuer: https://sso.example.com/realms/<realm>
        audience: <IdP 쪽에서 정한 값>
        caFile: /etc/cas/oidc-ca/sso-ca.pem
    caCerts:
      sso-ca.pem: |          # 루트와 발급 CA 를 한 파일에 이어 붙여도 됩니다
        -----BEGIN CERTIFICATE-----
        ...
        -----END CERTIFICATE-----
```

`caCerts` 의 파일은 `/etc/cas/oidc-ca/<파일 이름>` 에 마운트됩니다. 파일 이름에는 영문·숫자·`-`·`_`·`.` 만 쓸 수 있습니다(ConfigMap 키 규칙). `caFile` 의 CA 는 그 발급자의
JWKS 조회에만 더해지고 기본 신뢰 저장소를 대체하지 않습니다. 다른 발급자와 스토리지 연결은
영향을 받지 않습니다. 서버는 조회마다 파일을 읽으므로 CA 를 바꿔도 파드를 다시 띄울 필요가
없습니다. 파일이 없거나 PEM 인증서가 없으면 그 발급자만 `500` 이고, 로그의 `JWKS 조회 실패`
줄이 경로를 말합니다.

**⑵ 템플릿 키를 만들고 정책을 붙입니다.** 임시 자격증명이 받을 권한이 이 키의 정책입니다.

```bash
curl -X POST "$BASE/_admin/access-keys" -H "$SIGV4" \
  -H "Content-Type: application/json" \
  -d '{"description":"team-a workload","kind":"template"}'
# → key_id 를 받습니다. 이 키 자체는 인증에 쓸 수 없습니다(헤더 서명·presigned 모두 403)

curl -X POST "$BASE/_admin/access-keys/$TEMPLATE_KEY_ID/policies" -H "$SIGV4" \
  -H "Content-Type: application/json" \
  -d '{"effect":"allow","action":"PutObject","bucket":"images","prefix":"upload/"}'
```

**⑶ 신원을 템플릿에 잇습니다.** 이 매핑이 없으면 토큰이 유효해도 `AccessDenied` 입니다 —
자동 등록은 없습니다.

```bash
curl -X POST "$BASE/_admin/sts-identities" -H "$SIGV4" \
  -H "Content-Type: application/json" \
  -d '{"issuer":"https://kubernetes.default.svc.cluster.local",
       "subject":"system:serviceaccount:ml:loader",
       "template_key_id":"'"$TEMPLATE_KEY_ID"'"}'
# → 201 {"id": 7}

curl "$BASE/_admin/sts-identities" -H "$SIGV4"          # 목록
curl -X DELETE "$BASE/_admin/sts-identities/7" -H "$SIGV4"   # 삭제. {id} 는 불투명한 정수입니다
```

같은 `(issuer, subject)` 를 다시 등록하시면 `409` 입니다. 템플릿을 바꾸시려면 지우고 다시
등록하십시오.

**⑷ 워크로드를 붙입니다.** `boto3` 는 환경변수 넷이면 됩니다.

```yaml
env:
  - name: AWS_WEB_IDENTITY_TOKEN_FILE
    value: /var/run/secrets/tokens/cas
  - name: AWS_ROLE_ARN            # 값은 무시됩니다. SDK 가 넷을 다 요구합니다
    value: arn:aws:iam::000000000000:role/cas
  - name: AWS_ROLE_SESSION_NAME
    value: loader
  - name: AWS_ENDPOINT_URL_STS
    value: http://<cas-server 서비스>
```

토큰은 projected 볼륨으로 마운트하시고, `audience` 를 ⑴ 의 값과 맞추십시오.
SDK 가 만료 전에 스스로 갱신합니다.

### 알아 두실 것

- **STS 를 부르는 시점에 토큰의 남은 수명이 900초 이상이어야 합니다.** 미만이면
  `ExpiredToken`(400)이고 **SDK 는 400 을 재시도하지 않습니다.** Keycloak realm 의 기본
  액세스 토큰 수명은 300초라 이 하한보다 짧습니다 — IdP 쪽을 올리십시오
- **`botocore`(boto3)는 `DurationSeconds` 를 보내지 않습니다.** 서버 기본값 3600초를
  받습니다. 프로파일의 `duration_seconds` 도 이 제공자는 읽지 않습니다
- **같은 `(issuer, subject)` · 같은 템플릿은 살아 있는 세션을 재사용합니다**(남은 수명 900초 초과).
  AWS 는 호출마다 새로 발급합니다. 같은 ServiceAccount 의 파드 여럿이 같은 자격증명을
  받으므로 감사 로그에서 파드를 가르실 수 없습니다
- **템플릿의 정책을 고쳐도 이미 나간 세션의 권한은 바뀌지 않습니다.** 발급 시점의
  스냅샷이 그 세션의 권한입니다. 매핑을 다른 템플릿으로 다시 겨누시면 재사용이 끊기고
  다음 호출이 새 정책으로 새 세션을 받습니다
- **`auth.anonymousGet: true`(차트 기본값)에서는 세션 바인딩이 쓰기 경로에만 걸립니다.**
  `GET`/`HEAD` 는 인증기에 닿기 전에 익명으로 통과합니다
- 세션 키의 정책은 목록·단건·`/policies` 세 응답이 모두 스냅샷을 싣습니다. **세션 키에는
  정책을 붙이거나 뗄 수 없습니다** — `400` 입니다

### 이미 나간 세션을 끊으려면

템플릿 폐기와 매핑 삭제는 **새 발급과 재사용만** 막습니다. 나가 있는 자격증명은 자기
만료까지(최대 12시간) 삽니다. 즉시 끊으시려면 그 세션 키를 찾아 개별 폐기하십시오.

```bash
curl "$BASE/_admin/access-keys?kind=session" -H "$SIGV4"
# description 이 "sts:{issuer}\n{subject}\n{template_key_id}" 인 행을 찾습니다
curl -X DELETE "$BASE/_admin/access-keys/$SESSION_KEY_ID" -H "$SIGV4"
```

**만료된 세션 키는 자동으로 지워지지 않습니다.** 행은 쌓이지만 기본 목록에서 빠지므로
목록 길이는 늘지 않습니다.

### 응답이 이상할 때

| 증상 | 원인 |
|---|---|
| `403` (`POST /` 자체) | `auth.oidc.issuers` 가 비어 라우트가 없습니다. `405` 가 아닙니다 |
| `AccessDenied` (403) | 토큰은 유효한데 `(issuer, subject)` 매핑이 없거나 템플릿이 폐기·만료됐습니다 |
| `InvalidIdentityToken` (400) | 서명·발급자·`audience` 불일치. **`aud` 가 없는 토큰은 거부합니다. `azp` 는 보지 않습니다** |
| `ExpiredToken` (400) | `exp` 가 지났거나 남은 수명이 900초 미만입니다 |
| `IDPCommunicationError` (500) | JWKS 를 가져오지 못했습니다. **파드가 막 뜬 직후에도 납니다** — 첫 조회가 끝날 때까지 다른 요청이 여기로 옵니다. IdP 가 사내 CA 서명이면 `caFile` 이 필요합니다(위 ⑴) |

`500` 의 사유는 응답에 실리지 않습니다. `kubectl logs` 에서 `JWKS 조회 실패` 줄을
보십시오. `jwksAuth: serviceaccount` 인데 `serviceAccount.automountToken` 이 `false` 면
이 오류만 반복됩니다.

지표 둘이 함께 늡니다 — `cas_sts_issue_total{result}`(`issued`·`reused`)와
`cas_sts_reject_total{reason}`. **`auth.oidc.issuers` 가 비었거나 auth 를 켜지 않으면 등록되지 않으므로**
`absent()` 알림을 거실 때 그 조건을 함께 보십시오.

**주의:** **컷오버 게이트를 `issued` 로 만들지 마십시오.** 같은 `(issuer, subject)` 에 살아 있는
세션이 있으면 서버가 그것을 그대로 돌려주고 `result="reused"` 로 셉니다 — 워크로드가 정상
동작 중인데도 `issued` 는 움직이지 않습니다. **성공 신호는 `issued + reused` 입니다.**

```promql
sum(increase(cas_sts_issue_total[15m]))          # 이쪽을 보십시오
sum(increase(cas_sts_issue_total{result="issued"}[15m]))   # 정상을 실패로 읽습니다
```

재사용에도 하한이 걸립니다 — **남은 수명이 900 초 이하인 세션은 재사용되지 않고 새로
발급됩니다.** `botocore` 의 갱신 창(남은 15 분)과 경계가 맞닿아 있어, 받자마자 다시 갱신
창에 드는 경우가 있어도 그 다음 호출은 새 세션을 받습니다. 요청마다 갱신을 도는 상태로
눌러앉지 않습니다.

## 대량 적재 중에는 GC를 끄십시오 (모든 이미지 버전)

대량 적재 중에는 `gc.enabled: false`를 권장합니다. GC는 1,000 개 묶음의 해시별 쓰기 락을
그 묶음의 물리 삭제와 DB 삭제가 끝날 때까지 쥐므로 그 blob 들과 같은 내용을 올리는 PUT이
그동안 대기하고, blob 전수 조인이 DB에 부하를 더하기 때문입니다.

**적재가 끝나면 다시 켜십시오.** 꺼 둔 동안 orphan blob이 회수되지 않아 오브젝트
스토리지 사용량이 조용히 누적됩니다.

## GC와 메모리 회수 (이미지 `0.1.17` 이하)

**이미지 `0.1.17` 이하에서는 GC 주기가 곧 서버 내부 해시별 쓰기 락 테이블의 회수
주기입니다.** 항목은 고유 해시마다 하나씩 생기고 항목당 약 190~240바이트입니다.

| `gc.enabled` | 회수 | 쌓이는 양 |
|---|---|---|
| `false` | 없음 | 파드 수명 동안 단조 증가 |
| `true` | `gc.schedule` 주기 | 그 주기만큼. 기본 주 1회면 최대 일주일치 |

**GC를 켜 뒀다고 해당 없는 항목이 아닙니다.** 실환경 관측에서 유휴 메모리 바닥값이
4.9일간 하루 330~430 MiB씩 단조 상승했고, 주 1회 주기라면 그 사이 최대 2.3~2.9 GiB가
쌓입니다. 대량 적재는 고유 해시율이 요청율과 거의 같은 구간이라 증가율이 최대가 됩니다.

선택지는 셋이고, **위로 갈수록 낫습니다.**

1. **이미지를 `0.1.18` 이상으로 올린다.** 근본 해결이고 아래 둘이 필요 없어집니다.
2. **파드를 재시작한다.** 이 테이블은 프로세스 메모리라 재시작하면 통째로 사라집니다.
   단편화까지 함께 회수되므로 회수량이 가장 큽니다. 대신 `replicaCount: 1`이라
   그동안 중단됩니다. 상승률로 한도 도달 시점을 계산해 그보다 짧은 주기로 잡으세요.
3. **중단이 곤란하면 `POST /_internal/gc?dry_run=true`를 주기 실행한다.** 이 요청은
   **blob 물리 삭제를 하지 않고 GC advisory lock도 잡지 않으면서** 그 테이블을
   회수합니다. GC를 다시 켤 필요가 없습니다.

   **다만 이 요청에는 상한이 필요합니다.**
   이 요청이 도는 읽기 전용 쿼리 둘 중 하나가 orphan 후보 COUNT인데, `blobs` ×
   `object_versions` 안티조인 전수 집계라 데이터가 커지면 디스크로 스필합니다 —
   아래 「집계 조회 격리」의 352.8 GB 스필과 같은 형태의 쿼리입니다.
   `config.statsStatementTimeoutSecs`는 이 쿼리를 덮지 않습니다. 같은 SQL이지만 GC 풀에서
   돌기 때문입니다.

   **그런데 그 상한인 `config.gcStatementTimeoutSecs`는 이미지 `0.1.18` 이상에서만
   동작합니다** — 이 절의 독자에게는 없는 설정이고, 넣어도 조용히 무시됩니다. 그래서
   `0.1.17` 이하에서는 PostgreSQL 쪽에서 거는 수밖에 없습니다.

   ```sql
   ALTER ROLE <cas 사용자> SET statement_timeout = '300s';
   ```

   이 방법은 GC 뿐 아니라 그 롤의 **모든** 쿼리에 걸리므로, 대용량 업로드의 메타데이터
   커밋까지 자를 수 있습니다. 그것이 곤란하면 이 선택지 대신 위 2번(재시작)을 쓰십시오.

   또 이 요청은 advisory lock도 in-flight 플래그도 잡지 않으므로 **중복 호출이 쌓일 수
   있습니다.** 이전 실행이 끝났는지 확인한 뒤 다음을 보내십시오.

   쓰기 경로와의 경합은 **"없음"이 아니라 "짧음"**입니다. 회수는 락 테이블을
   순회하는데 자료구조가 샤드로 나뉘어 있고 **한 번에 한 샤드씩** 잠급니다.
   그 순간 같은 샤드에 해당하는 해시의 쓰기만 대기하고 나머지는 진행됩니다.
   전체가 멈추지는 않습니다.

3번은 **`kubectl exec`로 실행할 수 없습니다** — 런타임 이미지(`debian:bookworm-slim`)에
`curl`도 `wget`도 없습니다. 클러스터 안에서 주기 실행하려면 `curl`이 있는 이미지의
CronJob이 필요합니다(`templates/gc-cronjob.yaml`이 참고가 됩니다 — 같은 방식으로
Secret에서 `auth-gc-token`을 주입하면 토큰이 클러스터 밖으로 나가지 않습니다).

**일회성 확인**은 포트포워드 후 로컬 `curl`로 됩니다:

```bash
NS=<namespace>
REL=cas-server     # 리소스명. 릴리스명이 'cas-server'를 포함하면 릴리스명 그대로,
                   # 아니면 '<릴리스명>-cas-server' 입니다

# 로컬 18080은 비어 있는 아무 포트나 됩니다. 원격은 서비스의 named port 'http'라
# service.port를 기본값과 다르게 두었어도 그대로 동작합니다.
# (config.port는 별개입니다 — service.targetPort와 프로브 포트가 따라오지 않으므로
#  바꾼다면 그 셋을 함께 맞춰야 합니다.)
kubectl port-forward -n "$NS" "svc/$REL" 18080:http &
TOKEN=$(kubectl get secret -n "$NS" "$REL" \
          -o jsonpath='{.data.auth-gc-token}' | base64 -d)

time curl -sS -X POST -H "Authorization: Bearer $TOKEN" \
  "http://localhost:18080/_internal/gc?dry_run=true"
```

**주기를 정하기 전에 이 소요 시간을 재세요.** 두 가지가 합쳐진 값입니다 — 읽기 전용
쿼리 두 개(운영 규모에서 얼마나 걸리는지는 재 봐야 압니다)와 락 테이블 순회입니다.
무거우면 6시간 주기로도 하루 330 MiB 상승이 약 83 MiB 톱니로 줄어듭니다.

회수 건수는 cas-server 파드 로그에 남습니다 —
`GC: blob write lock 항목 회수  swept=<n> remaining=<n>` (0건이면 로그가 없습니다).

**이미지 `0.1.18` 이상은 요청이 끝날 때 즉시 회수하므로 이 완화가 전부 필요 없습니다.**
그 버전부터 `cas_blob_lock_map_entries`는 "진행 중인 쓰기 건수"를 뜻하고 유휴 시 0이며,
0으로 떨어지지 않으면 항목 유출 신호입니다.

현재 이미지 태그 확인:

```bash
kubectl get deploy "$REL" -n "$NS" \
  -o jsonpath='{.spec.template.spec.containers[?(@.name=="cas-server")].image}'; echo
```

## 종단 무결성 대조 (이미지 `0.1.29` 이상)

`config.integrityCheck` 가 **클라이언트가 선언한 체크섬을 서버가 받은 바이트와 대조**합니다.
없으면 서버의 자체 검사가 전부 「받은 것」을 서술합니다 — 해시도 크기도 상태코드도 손상된
바이트를 그대로 기술하므로 하나도 걸리지 않습니다.

| 값 | 동작 |
|---|---|
| `off` | 대조하지 않습니다. 해시를 굴리는 비용도 들지 않습니다 |
| `log` (기본) | 대조하고 세고 기록하되 **업로드는 성공합니다** |
| `enforce` | 불일치를 `400` 으로 거절합니다. 객체는 저장되지 않습니다 |

대조 대상은 둘이고, 거기에 **선언 규약 검사**가 하나 붙습니다 — 앞의 둘은 값을
맞대는 것이고, 셋째는 클라이언트가 제 `x-amz-trailer` 선언을 지켰는지를 봅니다.

| 출처 | 값 | 지표 라벨 | 실패 코드 |
|---|---|---|---|
| `x-amz-content-sha256` | 실제 페이로드 SHA256. **SigV4 서명 대상이라 위조되지 않습니다** | `content_sha256` | `XAmzContentSHA256Mismatch` |
| `aws-chunked` 트레일러 | `x-amz-checksum-crc32` · `-crc32c` · `-crc64nvme` · `-sha256` | `trailer_checksum` | `XAmzContentChecksumMismatch` |
| `x-amz-trailer` 선언 | 선언한 트레일러가 오지 않거나 선언에 없는 것이 옴 | `trailer_protocol` | `XAmzContentChecksumMismatch` |

**대조할 값이 없는 요청은 이 설정과 무관하게 통과합니다.** AWS CLI 는 `UNSIGNED-PAYLOAD` 를
선언하므로 대조 대상이 아닙니다.

**`x-cas-hash` 는 이 대조를 대신하지 않습니다.** 그 해시의 블롭이 **처음 보는 것일 때만**
서버가 본문을 BLAKE3 로 대조합니다(불일치 시 `InvalidDigest`). 이미 있는 해시면 본문을
읽지 않고 즉시 완료하므로 대조가 일어나지 않습니다.

**주의:** **그 건너뜀은 둘이 동시에 참일 때만 일어납니다.**

```
⑴ 요청이 x-cas-hash 로 BLAKE3 를 선언했다
⑵ 그 해시의 블롭이 이미 물리적으로 있다
```

**중복제거율은 이 비율이 아닙니다.** `x-cas-hash` 를 보내지 않는 클라이언트의 업로드는
서버가 BLAKE3 를 구하려고 본문을 끝까지 읽으므로, **같은 바이트가 중복제거되어도 대조는
돕니다.** 즉 ⑴ 이 방아쇠이고 ⑵ 만으로는 건너뛰지 않습니다 — `cas_blob_dedup_total` 을
「대조가 건너뛰어지는 비율」로 읽으시면 안 됩니다.

⑵ 의 기준은 응답의 `x-cas-already-existed` 가 아니라 **물리 파일의 존재**입니다. 로컬 FS 는
파일, S3 백엔드는 `HEAD` 로 보므로 `storage.mode` 에 따라 갈리지 않습니다.

건너뛰는 업로드까지 덮으려면 그 클라이언트가 체크섬을 함께 선언해야 합니다.

**대조하는 알고리즘은 `crc32` · `crc32c` · `crc64nvme` · `sha256` 입니다.** SDK 기본값이
전부 여기 듭니다 — `boto3` 는 `crc32`, AWS CLI v2 와 `botocore[crt]` 는 `crc64nvme` 를
보냅니다.

**그 밖의 알고리즘(`sha1` 등)은 대조하지 않고 통과시킵니다** — 거절하면 그 클라이언트의
정상 업로드가 깨집니다. 대신 `cas_integrity_unchecked_total{algo,form}` 로 셉니다. **검사가 안 도는 것을 모르는 상태**를
없애는 것이 이 기능의 목적이라 그 칸도 관측 가능해야 합니다.

### `enforce` 로 올리는 순서

**바로 올리지 마십시오.** 오탐이 곧 업로드 실패입니다 — 중간 프록시가 요청을 다시
프레이밍하거나 클라이언트가 비표준 체크섬을 보내면 정상 업로드가 `400` 이 됩니다.

```
1. log 로 한 판 돌립니다 (기본값이므로 아무것도 안 해도 됩니다)
2. cas_integrity_mismatch_total 이 0 인 것을 확인합니다
   0 이 아니면 그 값이 곧 enforce 에서 거절될 건수입니다 — 원인을 먼저 찾으십시오
3. config.integrityCheck: enforce 로 올립니다
```

두 모드는 **검사를 똑같이 돕니다.** 다른 것은 불일치의 결말뿐이라, `log` 의 관측치가
`enforce` 의 예상 거절 건수입니다. **요청당 한 번만 세므로** 트레일러를 여러 줄 보내도
카운터는 1 입니다.

### 비용

선언이 있는 업로드는 BLAKE3 에 더해 SHA256 을 한 벌 더 돕니다. 평문 HTTP 로 붙는
`boto3` 계열이 실제 해시를 헤더에 실으므로 그 경로가 전부 해당하고, **거절하지 않는
기본값에서도 비용은 듭니다.** TLS 에서는 트레일러 축으로 가며, `x-amz-trailer` 가 선언한
다이제스트만 굴립니다 — **그 헤더가 없으면 무엇이 올지 몰라 넷을 전부 굴립니다.** 업로드가 CPU 에 붙어 있으면 `off` 로 끌 수 있습니다.

**`cas_integrity_mismatch_total` 은 검사가 켜진 배포에만 등록됩니다**(`off` 가 아닐 때).
시리즈의 부재가 「대조가 꺼져 있다」를 뜻하므로 `absent()` 로 걸 수 있습니다.
`cas_integrity_unchecked_total` 은 대조하지 못한 체크섬이 처음 올 때 생기므로 `absent()` 를
걸지 마십시오.

## 집계 조회 격리 (이미지 `0.1.18` 이상)

`/_api/stats`, `/_api/buckets`, `/_api/backends` 의 blob 집계는 전 테이블 집계입니다.
**`/_api/gc/candidates` 도 이미지 `0.1.27` 부터 이 풀에서 돕니다.**
(`/_api/gc/orphan-count` 도 이 풀을 썼으나 이미지 `0.1.29` 에서 `410` 이 되어 빠졌습니다.)

`/_api/buckets/{bucket}/objects` 의 서브폴더 조회도 이미지 `0.1.23` 까지는 그랬습니다.
**`0.1.24` 부터 비용이 그 레벨의 항목 수에 비례합니다** — 하위 폴더를 subtree 째 건너뛰므로
폴더 안의 파일 수는 영향을 주지 않습니다. 그래도 계속 이 격리 풀에서 돕니다: 한 레벨의
항목이 많으면 여전히 길어질 수 있습니다.

**한 레벨의 상한이 있습니다** — 하위 폴더 10,000 개, 훑는 항목 20,000 개.

그보다 큰 레벨은 **잘리고, 응답에 그 사실이 실리지 않습니다.** `prefixes` 는 페이지를 나누지
않는 계약이라(폴더는 매 페이지 전량, 파일만 `after` 로 이어 받음) 「더 있음」을 적을 자리가
없기 때문입니다. **두 상한 모두 서버가 경고 로그를 남기므로 로그로 확인하십시오.** 두 줄 다 `bucket` 과
`prefix` 를 필드로 남기므로 어느 레벨인지 바로 나옵니다. 둘 다 넘으면 걸음 상한 줄 하나만
나옵니다.

```bash
# 걸음 상한: steps 필드가 있는 쪽
kubectl logs -n <namespace> deploy/<fullname> | grep 'steps=' | grep 상한

# 개수 상한
kubectl logs -n <namespace> deploy/<fullname> | grep '개수 상한'
```

문구 전문이 아니라 필드(`steps=`)와 짧은 조각으로 찾는 것이 안전합니다 — 문장은 다듬어질 수
있지만 필드 이름은 그대로입니다.

걸음 상한 쪽이 더 눈에 안 띕니다. **그 레벨에 직접 파일이 많으면 걸음이 파일에 먼저 소진돼
하위 폴더가 하나도 보이지 않을 수 있습니다** — 폴더 개수는 0 이라 개수 상한에는 닿지 않습니다.
파일 목록은 정상입니다.

파일 쪽이 잘리는 경우에는 위 경고가 반드시 함께 뜹니다 — `limit` 상한이 2,000 이라
10,000(폴더) + 2,001 이 20,000(걸음)보다 작고, 따라서 파일이 걸음 상한에 닿으려면 폴더 쪽이
이미 상한을 넘었어야 하기 때문입니다.

`/_api/stats` 와 `/_api/buckets` 는 **용량 계산을 기본에서 뺐습니다.** 그 둘만
`object_versions` × `blobs` 조인을 요구하기 때문이고, 한 문장에 두면 상한에 걸릴 때
조인이 없는 나머지 값까지 함께 죽습니다. 용량이 필요하면 `?sizes=true` 를 붙이십시오 —
그 요청만 무거운 쪽으로 갑니다.
데이터가 커지면 조인이 디스크로 스필합니다. 실측된 최악은 그 스필이 임시 파일
**352.8 GB** 를 만들며 적재를 **2시간 55분** 막은 것이고, 파드 재시작으로는 끊을 수
없었습니다 — 쿼리가 DB 쪽에서 계속 돌기 때문입니다.

이미지 `0.1.18` 부터 이 쿼리들은 **커넥션 1개짜리 별도 풀**에서 돕니다.

| 장치 | 값 | 역할 |
|---|---|---|
| 커넥션 1개 | 고정 | 동시성 상한. 대시보드를 몇 번 새로고침해도 DB에 도는 집계는 항상 1건 |
| `config.statsStatementTimeoutSecs` | `30` | PostgreSQL 이 실제로 문장을 취소하게 하는 유일한 수단 |
| `max_parallel_workers_per_gather = 0` | 고정 | `work_mem` 은 워커마다 따로 쓴다 — 워커가 붙으면 스필이 배가된다 |
| `config.statsWorkMemMb` | `0` | 올리면 해시 조인 배치 수가 줄어 스필이 준다. **PG 쪽 메모리**를 쓴다 |
| 캐시 60초 + single-flight | `/_api/stats` 만 | 동시 요청이 쿼리를 하나만 띄운다 |

**조회가 실패하면 `/_api/stats` 는 지난 값을 그대로 내보냅니다.** 나이 제한이 없으므로
장애가 이어지는 동안 임의로 오래된 숫자가 보일 수 있고, 화면에 그 사실이 표시되지
않습니다. 실패 직후 30초는 재질의하지 않으며(캐시된 값이 없으면 오류), 대시보드 숫자가
멈춘 것처럼 보이면 DB 쪽을 먼저 보십시오.

**다만 `?sizes=true` 요청에 용량 없는 지난 값을 주지는 않습니다.** 그 경우는 오류입니다 —
`null` 을 200 으로 돌려주면 화면이 그것을 "중복이 없다"로 읽습니다. 쿨다운도 비용 등급별로
갈라져 있어, 용량 계산이 실패해도 기본 조회는 그대로 응답합니다.

**타임아웃만으로는 부족합니다.** 취소된 쿼리의 커넥션은 sqlx 가 닫지 않고 유휴 풀로
반납합니다. 다음 획득자가 그 커넥션을 뽑으면 버려진 문장이 끝날 때까지 막힙니다 —
즉 타임아웃된 집계 요청 하나가 풀 커넥션 하나를 오염시킵니다. `/_internal/health` 가
요청 풀을 쓰기 때문에, 격리가 없으면 **인증 없는 GET 한 건이 파드를 Service 엔드포인트에서
밀어낼 수 있습니다.**

파드당 PostgreSQL 커넥션은 **최대** `config.dbMaxConnections + config.gcDbMaxConnections + 1` 입니다.
기본값 기준 `20 + 2 + 1 = 23`. 상시 점유가 아니라 상한입니다 — 기동 직후 실제로 열리는
것은 4개(요청 풀의 `config.dbMinConnections: 2` + 각 풀 1개)이고, 유휴가 이어지면 2개까지
내려갑니다. PostgreSQL `max_connections` 사이징은 이 상한으로 잡으십시오.

차트 기본값은 서버 기본값과 다릅니다 — `config.dbMaxConnections` 는 차트 20 / 서버 10,
`config.dbAcquireTimeoutSecs` 는 차트 10 / 서버 30 입니다. 차트 밖에서 같은 부등식을 쓰면
`10 + 2 + 1 = 13` 이 됩니다.

지켜야 할 부등식:

```
replicaCount × (config.dbMaxConnections + config.gcDbMaxConnections + 1) < PG max_connections
```

## 삭제와 되돌림 창

`config.softDeleteRetentionSecs` (기본 7일)는 soft-delete 된 `object_versions` **행**의
보존 기간입니다. GC 마지막 단계의 `DELETE ... WHERE deleted_at < NOW() - ...` 가 이 값을
씁니다.

**이 값은 되돌림 창이 아닙니다.** 그 문장은 행만 지우고 blob 파일은 건드리지 않습니다.
blob 물리 삭제는 GC 의 orphan 정리가 따로 하며 이 값과 무관합니다 — DELETE 가 커밋되는
순간 blob 은 orphan 후보가 되고, **다음 GC 실행에서 파일이 사라집니다.** 그때 그 해시의
soft-delete 행도 같은 트랜잭션에서 함께 지워지므로, 이 값이 실제로 관장하는 것은 그때
치우지 못한 행뿐입니다(delete marker, 그리고 다른 객체가 같은 blob 을 참조 중이라 blob 이
살아 있는 행).

**되돌림 창은 다음 GC 실행까지입니다.** 기본 스케줄이 주 1회(일요일 02:00 UTC — UTC+9 오전 11시)이므로 최대
그만큼이지만, 보장이 아닙니다 — `POST /_internal/gc` 를 수동으로 치면 즉시 닫히고,
비버저닝 버킷은 같은 키에 새 PUT 이 들어오면 그 시점에 닫힙니다. GC 가 지나간 뒤에는
blob 과 행이 함께 사라져 백업 복원 외에 방법이 없습니다. 창 안이라면 되살릴 수 있지만
DB 를 직접 고쳐야 하므로, 필요하면 GC 를 먼저 멈추고(`gc.enabled: false`) 지원팀에
문의하십시오.

실수 삭제로부터 보호하는 표준 수단은 S3 와 마찬가지로 **버킷 버저닝**입니다. 다만 한 번
켜면 끌 수 없고(`Suspended` 까지만 가능), nexus 와 연동하는 버킷이라면 이득이 크지
않습니다 — nexus 는 버전을 데이터셋 단위로 관리하고 cas 객체를 참조할 때 `versionId` 를
쓰지 않으므로(항상 최신을 읽습니다) 켜도 사용자에게 이전 버전이 보이지 않는 반면,
`object_versions` 행 누적은 그대로 옵니다.

## 큰 업로드와 시한

`config.requestTimeoutSecs` 는 **요청 시작과 마지막으로 받은 본문 바이트 중 늦은 쪽**부터
응답 헤더까지 잽니다(로컬·S3 백엔드 공통). 본문이 계속 흐르면 전체가 시한보다 길어도 끊지
않고, 클라이언트가 본문 도중 멈추면 마지막 바이트 + 시한에 `408` 입니다.

그와 별개로 `config.requestMaxSecs` 가 요청 시작부터 응답 헤더까지의 **절대 상한**입니다.
둘 중 먼저 닿는 쪽이 `408` 이고, 본문이 계속 흐르는 요청도 이 상한에서 끊깁니다. 따라서
모든 시한을 끄려면 `config.requestTimeoutSecs` 와 `config.requestMaxSecs` 를 둘 다 `0` 으로
두어야 합니다. 시한을 넘긴 `408` 은 매번 경고 로그 한 줄(`요청 시한 초과`: method·path·
경과·마지막 본문 이후 시간·사유)을 남기고 `cas_request_timeout_total{reason}`(`idle` = 위
무진행 시한, `max` = 절대 상한)을 올립니다.

`config.requestTimeoutSecs` 를 `3600` 넘게 올려 둔 배포는 `config.requestMaxSecs` 도 함께
올려야 합니다. 아니면 실효 상한이 `3600` 초입니다(10 GiB 를 3600 초 안에 받으려면 약
3 MB/s 이상).

본문을 다 받은 뒤의 처리(저장, 해시 없는 PUT 의 복사)도 그 시한 안에 끝나야 합니다. 넘으면
`408` 이고 **저장됐는지 보장하지 않으니(대개는 저장되지 않습니다) 클라이언트가 다시 보내야
합니다.** HTTP 접근 로그의 응답 줄은 남지 않습니다. S3 백엔드에서 본문이 큰 해시 없는 단일
PUT 은 이 시간(tmp → 최종 복사)이 본문 크기에 비례해 길어져
`config.maxUploadSizeBytes` 근처에서 시한을 넘을 수 있습니다. `config.requestTimeoutSecs` 를
올리거나, 그 크기대는 멀티파트로 보내십시오.

S3 백엔드에서 해시 없는 단일 PUT 의 tmp → 최종 복사처럼 `config.s3RequestTimeoutSecs` 밖의
요청([주요 values](#주요-values))은 위 시한만 받습니다.

응답 헤더 뒤에는 시한이 없습니다. 다만 클라이언트가 응답 본문(객체 `GET` 등)을 읽지 않고
멈추면, 소켓 버퍼가 찬 뒤 `config.requestTimeoutSecs` 이상 지나 서버가 그 응답을 오류로 끝내고(연결은 클라이언트가 다시 읽을 때 닫힙니다) 경고 로그
`응답 본문을 가져가지 않아 끊는다` 를 남깁니다(이미지 `0.1.37` 이상, `0` = 끔). 느리게라도
읽는 클라이언트는 끊지 않습니다.

CompleteMultipartUpload 는 검증 뒤 바로 `200` 을 보내고 조립하는 동안 10 초마다 공백을 보냅니다.
성공과 실패는 **본문**(`<CompleteMultipartUploadResult>` 또는 `<Error>`)에 있으므로 상태 코드만
보는 클라이언트는 실패를 성공으로 읽습니다. 실패는 `cas_mpu_complete_total{result!="ok"}` 로
보십시오 — `result` 는 열린 집합입니다.

조립은 요청 시한 밖에서 돕니다. 상한은 진행 감시입니다 — 조립이 `config.s3ReadIdleTimeoutSecs`
동안 저장소에 읽거나 쓴 바이트가 없으면 끊고 `<Error>InternalError` 로 끝납니다(로컬·S3 공통,
`0` = 끔). 진행이 보이지 않는 마지막 단계(S3 의 최종 `CompleteMultipartUpload`, 로컬의
fsync·rename)는 `config.s3ReadIdleTimeoutSecs` 의 5 배와 `config.s3RequestTimeoutSecs` 중 큰
값(기본 300 초)까지 기다립니다. 그 뒤의 커밋 단계(DB 기록)도 같은 값으로 묶여, DB 가 응답하지
않으면 그 시간 뒤 `<Error>InternalError` 로 끝나고 SDK 가 재시도합니다(`config.s3ReadIdleTimeoutSecs`
가 `0` 이어도 그것을 `60` 으로 쳐서 겁니다). 진행 중인 조립 수는 `cas_mpu_complete_running` 입니다.
커밋이 끝나면 결과를 바로 보내고, 파트 정리는 그 뒤 따로 돕니다(최대 15 분). 정리가 끝나기
전이나 실패한 뒤에는 그 업로드가 `ListMultipartUploads` 에 보이고, 남은 것은 GC 가
`config.multipartTtlSecs` 뒤에 치웁니다.

파트가 저장소에 없어 실패한 조립은 5 분 동안 보관되어, 같은 파트 목록의 Complete 재시도는
헤더 전에 `400 InvalidPart` 를 받습니다 — SDK 가 같은 실패를 되풀이하지 않게 하기 위해서입니다.
백엔드가 하나이거나 버킷이 백엔드에 핀된 경우만이고, 그 밖의 실패는 보관하지 않아 재시도가
새로 조립합니다. 보관 중에도 `AbortMultipartUpload` 는 바로 `204` 입니다. 그 업로드에 파트를
다시 올리면(`UploadPart` 성공) 보관이 지워져 다음 Complete 는 새로 조립합니다(S3 와 같습니다).
방금 올린 파트를 잠시 `404` 로 답할 수 있는 저장소(읽기·목록이 최종 일관)는 그대로는 지원하지 않습니다 — 5 분 안의 재시도도 `400 InvalidPart` 이므로 클라이언트가 그 파트를 다시 올려야 합니다.

조립 결과의 보관(성공 15 분, 위 실패 5 분)은 파드 메모리라 **파드가 재시작하면 사라집니다.**
실패한 업로드의 재시도는 그 뒤 새로 조립합니다. 성공한 업로드의 같은 Complete 를 15 분 안에,
재시작 없이 다시 보내면 같은 결과를 받습니다. 재시작 뒤나 15 분 뒤에는 파트 정리가 어디까지
갔느냐에 따라 다릅니다.

- 정리가 끝났으면 `404 NoSuchUpload` 입니다(S3 와 같습니다). 보통은 이 경우입니다.
- 알려진 제약 — 정리 중에 파드가 재시작했거나 정리가 실패·시한 초과(15 분)로 파트를 일부만
  지웠으면, 먼저 `<Error>InternalError` 를 받고 SDK 의 재시도가 헤더 전 `400 InvalidPart` 를
  받아 멈춥니다(위 실패 보관). **객체는 이미 커밋되어 온전합니다** — `HeadObject` 로 확인하십시오.
- 알려진 제약 — 파트가 모두 남아 있었으면 그 내용이 다시 커밋됩니다. 버저닝 버킷은 새 버전이 생기고, 버저닝이 꺼진 버킷은 그 사이 같은 키에 쓴 더 새로운 객체를 덮어씁니다.

Complete 가 조립하는 동안 버킷 버저닝을 켜거나 끄면, 응답 헤더의 `x-amz-version-id` 가 실제로 커밋된 버전과 다를 수 있습니다(알려진 제약).

## 오브젝트 스토리지 lifecycle 규칙 (S3 모드)

GC 가 회수하지 못하고 새는 객체가 세 자리에 있습니다. 스토리지 쪽 lifecycle 규칙이 그
마지막 방어선인데, **프리픽스마다 필요한 규칙 종류가 다릅니다.**

### 실효 프리픽스를 먼저 확인하십시오

`storage.s3.keyPrefix` 를 비워 두면 **서버가 `cas/` 를 씁니다** — 버킷 루트에 쓰는 선택지는
없습니다. 즉 차트 기본값 그대로면 실제 키는 `cas/objects/…` 입니다. 규칙을 `parts/` 에 걸면
아무것도 매치하지 않습니다. 기동 로그 첫 줄 「적용된 설정」의 `key_prefix` 를 확인하십시오 —
`None`(json 은 `null`)이면 `cas/` 입니다.

아래 표의 `{prefix}` 는 그 실효 프리픽스입니다(기본값이면 `cas/`).

### 프리픽스별 규칙

| 프리픽스 | 무엇이 들어 있나 | 저장 형태 | 걸 규칙 | 권장 TTL |
|---|---|---|---|---|
| `{prefix}objects/` | **살아 있는 blob** | 평범한 객체 + 대용량 쓰기 중의 네이티브 멀티파트 | **`AbortIncompleteMultipartUpload` 만.** `Expiration` 을 걸면 데이터가 지워집니다 | 개시 후 7일 |
| `{prefix}tmp/` | 업로드 스테이징 (아래 조건에서만 생깁니다) | 네이티브 멀티파트 + 완료 후 남은 평범한 객체 | **둘 다** | 7일 |
| `{prefix}parts/` | 멀티파트 업로드의 파트 | **평범한 객체** | **`Expiration` 만** | 7일 |

**`parts/` 에 `AbortIncompleteMultipartUpload` 를 걸면 아무것도 회수하지 않습니다.** 그 규칙은
스토리지 자신의 네이티브 멀티파트 상태에만 듣는데, cas-server 는 파트를 **평범한 객체로**
그 프리픽스 아래 씁니다. 프리픽스로 열거되는 것이 그 증거입니다.

**`tmp/` 는 스트리밍 경로에서만 씁니다.** 본문 길이가 `config.inlineHashLimitBytes`
(기본 256 MiB)를 넘거나, 서버가 그 길이를 알 수 없을 때입니다. 그 밖의 `PUT` 은 최종 키에
바로 쓰므로 이 프리픽스를 거치지 않습니다. **스트리밍 경로로 가는 요청이 없는 배포에서는
이 아래에 아무것도 생기지 않습니다** — 규칙을 걸기 전에 실제로 무엇이 있는지 보십시오.

여기서 「본문 길이」는 `aws-chunked` 요청에서 `x-amz-decoded-content-length` 입니다(이미지
`0.1.27` 이상). 그 요청의 `Content-Length` 는 전송 프레이밍을 포함하므로 실제 본문보다 크고,
`boto3` 는 아예 그 헤더를 지우고 보냅니다 — 버퍼링하는 프록시가 다시 붙이기도 합니다.

**청크 서명은 검증하지 않습니다.** 같은 요청의 트레일러 체크섬은 이미지 `0.1.29` 부터
`config.integrityCheck` 가 대조합니다 — 무엇이 대조되고 무엇이 그대로 통과하는지는 위
「종단 무결성 대조」 절에 있습니다.

**`objects/` 에는 절대 `Expiration` 을 걸지 마십시오.** 살아 있는 blob 이 그 아래 있습니다.
그 프리픽스에 필요한 것은 대용량 쓰기가 중간에 죽었을 때 남는 네이티브 멀티파트 상태를
치우는 것뿐이고, 그것은 `AbortIncompleteMultipartUpload` 가 합니다 — 이 규칙은 완성된 객체를
건드리지 않습니다.

**네이티브 멀티파트는 GC 가 치우지 못합니다.** 서버는 취소된 쓰기의 멀티파트를 그 자리에서
abort 하지만, 종료 기한(신호 뒤 55 초)에 끊기거나 파드가 강제 종료된 쓰기·조립의 것은 남을 수 있습니다.
`objects/`·`tmp/` 의 `AbortIncompleteMultipartUpload` 가 그것을 치우는 유일한 수단입니다.
`tmp/` 의 평범한 객체는 이미지 `0.1.37` 이상에서 GC 도 지웁니다([GC 단계](#gc-단계와-두-cronjob)).

### TTL 을 7일로 두는 이유

서버는 만료된 미완료 업로드의 파트를 GC 가 정리합니다. 기준은
`config.multipartTtlSecs`(기본 86400초 = 24시간)이고, 이미지 `0.1.20` 이상에서 설정으로
바꿀 수 있습니다. 그 이하는 24시간 고정입니다.

lifecycle 은 **그 정리가 실패했을 때의 백스톱**이므로 그 값보다 넉넉해야 합니다.
`config.multipartTtlSecs` 를 올리셨다면 여기 TTL 도 함께 올리십시오. 너무 짧게 잡으면
진행 중인 업로드의 파트가 조립 전에 사라져 **Complete 가 실패합니다** — `200` 뒤 본문
`<Error>InternalError` 로 끝나고, 같은 파트 목록의 재시도는 5 분 동안 `400 InvalidPart`
입니다(위 「큰 업로드와 시한」). 읽기에서 데이터가 비는 형태가 아니라 쓰기 실패로 드러나며,
`cas_mpu_complete_total{result!="ok"}` 로 보입니다.

### 회수되는지 확인하는 방법

목록 API 없이, 프로덕션 쓰기 없이 확인할 수 있습니다.

```bash
# 1) 미완료 업로드 목록 — 이 응답은 PostgreSQL 에서 옵니다(스토리지 목록 API 를 타지 않음)
#    auth 를 켠 배포에서는 서명 없이 403 입니다. ListObjects 권한 키로 서명해 부르십시오
#    (awscurl --service s3 ... 등)
curl -s "http://<host>/<bucket>?uploads"

# 2) 그 uploadId 의 파트를 정확한 키로 조회 — 파트가 평범한 객체라 HEAD 가 됩니다
#    TTL 전 200, 만료 후 404 면 규칙이 집행된 것입니다
```

**규칙이 펌웨어에서 지원되는지는 넣어 본 뒤 읽어 보면 알 수 있습니다.** lifecycle 설정을
PUT 한 뒤 다시 GET 해서 그 요소가 그대로 돌아오는지 보십시오 — 지원하지 않는 어플라이언스는
거부하거나 조용히 그 요소를 빼고 저장합니다.

### GC 의 파트 정리가 실패하고 있지 않은지 함께 보십시오

GC 는 파트를 지울 때 **스토리지의 목록 API** 를 씁니다. 그 API 가 실패하는 백엔드에서는
파트 정리가 매번 실패하고, 그것이 누출의 원인일 수 있습니다. 이미지 `0.1.18` 부터 이 실패가
GC 결과에 드러납니다.

```bash
curl -s -H "Authorization: Bearer $GC_TOKEN" http://<host>/_api/gc/last-result
```

`errors` 가 0 이 아니면 의심하십시오. 지우지 못한 blob 도 이 수에 들므로 파트 정리의 실패인지는 경고 로그로
가릅니다. **`status` 는 `success` 로 남으므로 `status` 가 아니라
`errors` 를 보십시오.**

## 서비스 어카운트

**`0.1.23` 까지 `values.yaml` 의 `serviceAccount` 블록은 통째로 무시됐습니다.** 어떤
템플릿도 참조하지 않아 `create: true` 로 둬도 ServiceAccount 가 만들어지지 않았고
파드에 지정되지도 않았습니다. `0.1.24` 부터 Deployment 와 GC CronJob 양쪽에 배선됩니다.

```yaml
serviceAccount:
  create: true
  name: ""                 # 비우면 fullname
  automountToken: false    # 기본값
  annotations: {}
```

| `create` | `name` | 결과 |
|---|---|---|
| `true` | `""` | fullname 으로 SA 생성 |
| `true` | `my-sa` | `my-sa` 로 SA 생성 |
| `false` | `""` | 네임스페이스의 `default` SA 사용 (생성 없음) |
| `false` | `existing-sa` | `existing-sa` 사용 (생성 없음) |

`automountToken` 은 **기본 `false`** 입니다. 마운트된 토큰은 컨테이너가 뚫렸을 때 그대로
API 접근 수단이 됩니다. `auth.anonymousGet` 이 기본 `true` 이고 NodePort 로 노출되는
배포라 표면을 늘리지 않는 편이 낫습니다.

**`true` 가 필요한 경우는 셋입니다.**

| 경우 | 토큰이 쓰이는 곳 |
|---|---|
| AWS IRSA · GCP Workload Identity | 투영 토큰으로 클라우드 자격증명을 받습니다 |
| `auth.oidc.issuers` 의 항목에 `jwksAuth: serviceaccount` | 서버가 JWKS 를 조회할 때 그 토큰을 `Bearer` 로 싣고, 같은 디렉터리의 `ca.crt` 를 TLS 신뢰에 얹습니다 |
| 사이드카 등이 쿠버네티스 API 를 부르는 구성 | 그 컨테이너가 씁니다 |

**`0.1.24` 부터 `default` SA 의 토큰 자동 마운트가 막힙니다.** 사이드카 등으로 쿠버네티스
API 를 쓰고 계셨다면 `automountToken: true` 로 되돌리세요.

IRSA / Workload Identity 를 쓰는 경우 토큰이 필요하므로 둘을 함께 설정합니다.

```yaml
serviceAccount:
  create: true
  automountToken: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/cas-server
```

**GC CronJob 만 따로 끌 수 있습니다** (차트 `0.1.37` 이상). 두 번째 경우처럼 서버 쪽만
토큰이 필요한 배포에서, `curl` 로 GC 엔드포인트를 치기만 하는 CronJob 파드까지 함께
켜지지 않게 하는 자리입니다.

```yaml
serviceAccount:
  automountToken: true    # jwksAuth: serviceaccount 때문에 서버는 필요합니다
gc:
  automountToken: false   # 이 Job 은 쿠버네티스 API 를 부르지 않습니다
```

`gc.automountToken` 을 적지 않으면 `serviceAccount.automountToken` 을 그대로 따릅니다 —
기존 배포의 동작은 바뀌지 않습니다. `fullSweep` CronJob 에도 같이 걸립니다.

## 릴리스 전 점검 — 선언됐는데 렌더되지 않는 키

Helm 은 쓰이지 않는 값에 오류를 내지 않습니다. 그래서 `values.yaml` 에 키를 선언하고
템플릿에서 참조하지 않으면 **설정해도 조용히 무시되고, 운영자는 고쳤다고 믿습니다.**
이 게이트가 실제로 잡은 것은 넷입니다 — cas-server 의 `config.requestTimeoutSecs`(문서가
언급하는데 미렌더)와 `serviceAccount.*`, nexus-server 의 `serviceAccount.*`, 그리고 과거
cas-server 의 `terminationGracePeriodSeconds`.

```bash
# 저장소 기준입니다 — 이 스크립트는 차트 tgz 에 들어가지 않습니다.
python scripts/check-unrendered-values.py                    # charts/ 전체
python scripts/check-unrendered-values.py charts/cas-server  # 특정 차트
```

릴리스 CI 가 `charts/` 아래 모든 차트에 이 검사를 돌리고, 미참조 키가 있으면 실패합니다.
`resources` 처럼 조상이 `toYaml` 로 통째로 소비되는 블록은 정상으로 분류합니다.

**한계**: `.Values.*` 와 템플릿만 대조하므로 **렌더된 TOML 의 서버측 키 이름 오타는
잡지 못합니다**(서버도 `deny_unknown_fields` 가 없어 조용히 무시합니다). 설정 키를
추가·변경할 때는 렌더된 ConfigMap 을 실제 바이너리에 먹여 기동 로그의 `적용된 설정`
줄로 확인하십시오.

## 레플리카 수

**`replicaCount` 는 1을 유지하세요.** 처리량이 부족하면 레플리카 대신 파드 리소스를 키웁니다.

GC의 blob 물리 삭제와 진행 중인 PUT 사이의 durability 보호가 cas-server **프로세스 내부**
per-hash 뮤텍스에 의존합니다. 파드가 둘 이상이면 이 락이 공유되지 않아, 한 파드의 GC가
다른 파드에서 커밋 직전인 blob을 참조 없음으로 오판해 물리 삭제할 수 있습니다. 그 결과
메타데이터만 남고 실체 파일이 사라진 객체가 생깁니다. GC CronJob은 Service로 요청을
보내므로 어느 한 파드에서 실행되고, 레플리카가 1개일 때만 GC와 PUT이 같은 프로세스에서
같은 뮤텍스를 잡습니다.

**롤아웃 중에도 파드가 겹치면 안 됩니다.** 그래서 `updateStrategy.type: Recreate`가
기본값입니다. 쿠버네티스 기본값인 `RollingUpdate`는 `replicas: 1`에서도
`maxSurge = ceil(0.25) = 1`, `maxUnavailable = floor(0.25) = 0`이 되어 구·신 파드가
동시에 Ready 상태가 됩니다 — 위 근거가 그 창에서 그대로 깨집니다. `helm upgrade`뿐
아니라 `kubectl rollout restart`도 마찬가지입니다.

대가는 롤아웃 중 짧은 중단입니다. `replicaCount: 1`이므로 노드 재기동만으로도 어차피
생기는 중단이고, durability를 그 대가로 사는 편이 낫다고 판단했습니다. 무중단이 더
중요해서 `RollingUpdate`로 되돌린다면 위 겹침 위험을 감수하는 것이므로 그 결정을
기록으로 남기세요.

## 로그

로그는 표준출력으로 나갑니다. 형식은 `config.logFormat` 으로 정합니다.

```
text   사람이 읽는 텍스트. ANSI 색 코드가 섞입니다. extraEnv 에 NO_COLOR=1 을 넣으면 빠집니다
json   한 줄에 JSON 객체 하나(이미지 0.1.33 이상). 색 코드가 없습니다
```

`extraEnv` 는 기본값에 덧붙지 않고 통째로 교체됩니다. `NO_COLOR` 를 넣을 때 기본값의
`RUST_LOG` 줄도 함께 적으십시오.

설정을 읽지 못해 기동이 멈추는 오류도 `config.logFormat` 의 형식으로 나갑니다. 그 값 자체가
틀렸으면(`text`·`json` 밖) `text` 로 나갑니다.

기동 첫 줄 「적용된 설정」의 `config` 는 `text` 에서는 서버 내부 표기이고, `json` 에서는
`/_api/config-effective` 응답과 같은 JSON 을 **문자열로** 담습니다. 필드 단위로 보려면 그
문자열을 한 번 더 JSON 으로 파싱하십시오.

### 한 요청의 줄

S3 요청 하나가 `info` 에서 세 줄을 남깁니다. 세 줄 모두 요청 span(`method`·`uri`·
`request_id`·`key_id`)을 함께 싣습니다 — `text` 에서는 줄 머리의 `request{...}` 이고,
`json` 에서는 `span` 객체입니다.

```
authn ok    인증 성공
authz       key_id · action · result(allow/deny)   CopyObject 는 대상·소스 두 줄
response    status · latency
```

인증을 거친 요청은 `response` 줄 하나에 key · 요청 · 상태가 모두 있습니다.

```json
{"timestamp":"...","level":"INFO","fields":{"message":"response","status":200,"latency":"..."},"target":"cas_server::api::router","span":{"key_id":"CASK...","method":"PUT","request_id":"...","uri":"/bucket/a%25b","name":"request"},"spans":[...]}
```

- `uri` 는 쿼리까지 싣고, presigned 요청의 `X-Amz-Signature` 값은 가립니다.
- span 의 `key_id` 는 인증에 성공한 요청에만 실립니다. 인증에 실패한 요청은 `authn fail` 경고
  줄을 남기며, 그 줄의 `key_id`·`peer`·`ua`·`reason` 이 호출자를 좁히는 필드입니다.
- `auth.anonymousGet` 이 켜져 있으면(기본값) 객체 GET·HEAD 는 인증을 거치지 않으므로
  `authn ok` 대신 `anonymous GET` 줄을 남기고, span 에 `key_id` 가 실리지 않습니다. 서명이
  붙은 요청이면 그 줄의 `key_id` 필드에 키가 있고, 서명이 없으면 `-` 입니다.

## 헬스체크

세 프로브가 각각 다른 질문에 답합니다. **같은 엔드포인트를 돌려쓰지 마세요.**

| 프로브 | 엔드포인트 | 확인 대상 |
|--------|-----------|----------|
| `startupProbe` | `GET /_internal/live` | 기동(DB 마이그레이션 포함) 완료 여부. 성공 전까지 나머지 둘은 평가되지 않음 |
| `livenessProbe` | `GET /_internal/live` | 프로세스 응답성만. **의존성을 보지 않음** |
| `readinessProbe` | `GET /_internal/health` | **DB에 닿는지** + 백엔드 가용성. 닿지 못하면 503 (S3 모드에서 백엔드 검사는 항상 통과 — 아래 참고) |

### readinessProbe.timeoutSeconds 는 config.dbAcquireTimeoutSecs 보다 커야 합니다

`/_internal/health` 는 DB 커넥션을 얻지 못하면 `config.dbAcquireTimeoutSecs` 만큼 붙들려
있습니다. `timeoutSeconds` 가 그보다 짧으면 **서버가 판정을 내리기 전에 프로브가 먼저
끊깁니다.** 기본값은 `12 > 10` 으로 맞춰져 있습니다. `config.dbAcquireTimeoutSecs` 를 올리면
이 값도 함께 올리세요. 차트는 렌더 시점에 이 부등식을 검증하고, 어긋나면 설치가
실패합니다.

**차트 밖에서 돌리거나 `extraEnv` 로 값을 덮어쓰면 그 검증이 듣지 않습니다.** 서버는
프로브 값을 볼 수 없으므로 그 경우 아무 경고도 하지 않습니다. `CAS__READINESS_PROBE_TIMEOUT_SECS`
에 실제 프로브 값을 넣으면 서버가 기동 시 같은 부등식을 검사하고 어긋날 때만 경고합니다.


DB 가 죽은 것과 바쁜 것은 대응이 다르고, 이미지 `0.1.18` 부터 서버가 그 둘을 구분합니다.

| 상황 | 응답 | 이유 |
|---|---|---|
| DB 커넥션 풀 포화 (DB는 살아있음) | `200`, `status: "saturated"` | 프로세스는 정상 서빙 중이다 |
| DB에 못 닿음 | `503`, `status: "degraded"` | 의존성이 죽었다 |

**`storage.mode: "s3"` 에서는 백엔드 검사가 사실상 동작하지 않습니다.** S3 백엔드의
가용성 판정은 항상 참을 돌려주므로(원격 스토리지에 대한 저렴한 존재 확인 수단이 없습니다),
readiness 가 실질적으로 보는 것은 DB 뿐입니다. NFS 모드에서는 마운트 경로 존재를 실제로
확인합니다. 백엔드가 오프라인이면 `degraded`(503)가 되는 것은 NFS 모드에 해당합니다.

`replicaCount` 가 1로 고정되므로 **포화만으로 파드를 빼면 부하를 넘길 곳이 없어 열화가
전면 장애로 승격됩니다.** 다중 레플리카라면 부하를 덜어내는 의미가 있지만 여기서는
반대로 작동합니다. 실제로 일어나는 경로는 이렇습니다 — 집계 쿼리가 요청 풀 커넥션을
오염시키면 ping 이 붙들리고, 프로브가 연속 실패해 유일한 파드가 엔드포인트에서
빠집니다. DB 가 죽은 것이 아니라 바쁜 것뿐인데 그렇게 됩니다.

`livenessProbe` 를 `/_internal/health` 로 두면 안 됩니다. DB failover(보통 30~120초)나 NAS
순간 장애에 쿠버네티스가 파드를 죽이는데, 재시작으로는 외부 의존성이 복구되지 않습니다.
오히려 재기동 시 initContainer가 DB를 기다리고 CrashLoopBackOff 백오프(최대 5분)가 붙어
중단이 원래 장애보다 길어집니다. `replicaCount` 가 1이므로 그 시간이 곧 전면 중단입니다.
의존성 상태는 readiness가 판단해 Service 엔드포인트에서 빼는 것이 맞는 처리이고,
의존성이 돌아오면 파드는 그대로 복귀합니다.

`/_internal/live` 는 **cas-server 이미지 `0.1.17` 이상**에서만 제공됩니다. 이미지를 `0.1.16` 이하로
고정해 쓰는 경우 `livenessProbe.httpGet.path` 와 `startupProbe.httpGet.path` 를
`/_internal/health` 로 되돌리세요. 그러지 않으면 404가 프로브 실패로 계산되어 파드가
계속 재시작합니다.

### startupProbe 예산

DB 마이그레이션은 HTTP 리스너가 열리기 전에 수행되므로, 그동안 프로브는 반드시 실패합니다.
`startupProbe` 가 없으면 "기동 소요 > liveness 예산"인 순간 파드가 구조적으로 죽습니다
(이미지 0.1.16 최초 배포에서 `object_versions` 인덱스 생성이 114초 걸려 실제로 발생).

기본 예산은 600초입니다. 대용량 테이블에 인덱스를 추가하는 마이그레이션이 포함된
릴리스에서는 배포 전 `SELECT count(*) FROM object_versions;` 로 소요를 가늠하고 필요하면
`startupProbe.failureThreshold` 를 늘리세요. 이 예산마저 넘으면 kill → 재시도 → kill 이
반복되어 빠져나오지 못합니다.

## 업그레이드

```bash
helm repo update
helm upgrade cas-server int2nexus/cas-server -n <namespace> -f values-prod.yaml
```

## 삭제

```bash
helm uninstall cas-server -n <namespace>
kubectl delete namespace <namespace>
```
