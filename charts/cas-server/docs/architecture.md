# CAS Server 아키텍처

<!-- ## 목차

1. [개요](#1-개요)
2. [스토리지 모델](#2-스토리지-모델)
3. [파일 생명주기](#3-파일-생명주기)
4. [스토리지 백엔드](#4-스토리지-백엔드)
5. [API 사용 가이드](#5-api-사용-가이드)
6. [에러 코드 및 대응](#6-에러-코드-및-대응)
7. [부록: 대용량 파일 업로드 (멀티파트)](#7-부록-대용량-파일-업로드-멀티파트) -->

## 1. 개요

### 1.1 시스템 소개

CAS Server는 **Content-Addressable Storage(내용 기반 주소 지정 스토리지)** 방식의 파일 스토리지 서버입니다.

파일을 이름이 아닌 **내용의 해시값**으로 식별하고, 동일한 파일은 물리적으로 단 한 번만 저장합니다. S3 호환 API를 제공하므로 기존 AWS S3 SDK·CLI를 그대로 사용할 수 있습니다.

### 1.2 핵심 특징

| 특징 | 설명 |
|------|------|
| **자동 중복 제거** | 동일 내용의 파일은 백엔드에 한 번만 저장 — 스토리지 용량 절약 |
| **콘텐츠 무결성 보장** | 서버가 **저장하는** 내용을 BLAKE3 로 해싱하고, 응답의 `ETag`로 클라이언트가 대조. `x-cas-hash` 로 중복이 확인돼 저장을 건너뛰는 요청은 본문을 읽지 않습니다 — 3.1 참고 |
| **S3 호환 API** | AWS CLI, SDK, 기존 S3 연동 코드 그대로 사용 가능 |
| **다중 백엔드 지원** | 로컬 NAS 또는 S3 호환 오브젝트 스토리지를 백엔드로 사용 |
| **Zero-copy 복사** | 파일 복사 시 물리적 데이터 이동 없이 즉시 완료 |

### 1.3 전체 구성도

![전체 구성도](./images/system_spec.png)

### 1.4 용어 정의

| 용어 | 설명 |
|------|------|
| **버킷(Bucket)** | 파일을 담는 논리적 컨테이너. S3의 버킷과 동일한 개념 |
| **오브젝트(Object)** | 버킷 안의 개별 파일 항목. 키(경로 문자열)로 식별 |
| **키(Key)** | 오브젝트의 경로 식별자 (예: `images/2026/photo.jpg`) |
| **해시(Hash)** | 파일 내용을 BLAKE3 알고리즘으로 계산한 64자 16진수 문자열 |
| **블롭(Blob)** | 해시에 대응하는 실제 물리 파일. 백엔드 스토리지에 저장됨 |
| **백엔드(Backend)** | 블롭이 실제로 저장되는 물리 스토리지 (NAS 또는 S3 호환) |
| **GC(Garbage Collection)** | 삭제된 오브젝트의 블롭을 물리적으로 정리하는 주기적 작업 |

---

## 2. 스토리지 모델

### 2.1 콘텐츠 주소 저장 방식 (CAS)

일반적인 파일 스토리지는 경로(버킷 + 키)를 기준으로 파일을 저장합니다. CAS Server는 여기에 더해 **파일 내용 자체를 해시로 식별**합니다.

```
버킷: images
키:   2026/photo.jpg
해시: a3f8d2c1e7b946... (파일 내용의 BLAKE3 해시, 64자)
       └─ 실제 블롭 파일과 1:1 대응
```

- 경로(키)는 논리적 식별자이며, 물리 저장은 해시 단위로 관리됩니다.
- 같은 파일을 서로 다른 키로 올려도 블롭은 하나만 존재합니다.
- 업로드 직후 `ETag` 헤더로 해시값이 반환되므로, 클라이언트에서 무결성을 검증할 수 있습니다.


### 2.2 중복 제거 (Dedup)

동일한 내용의 파일은 물리적으로 **단 한 번만** 저장됩니다.

```
업로드 흐름:
  1. 파일 내용 → BLAKE3 해시 계산
  2. 해당 해시의 블롭이 이미 존재하는지 확인
  3a. 존재하면 → 물리 저장 없이 메타데이터만 추가  (x-cas-already-existed: true)
  3b. 없으면   → 백엔드에 블롭 저장 후 메타데이터 추가 (x-cas-already-existed: false)
```

**효과**:
- 동일 파일이 여러 버킷·키에 등록돼도 스토리지 공간을 추가로 소비하지 않습니다.
- 이미 알려진 해시는 업로드 시 `x-cas-hash` 헤더로 전달하면 물리 전송 자체를 생략할 수 있습니다.

### 2.3 버킷과 오브젝트 구조

버킷·오브젝트·키는 모두 **논리적 식별자**입니다. 실제 파일은 따로 존재하지 않으며, PostgreSQL 메타데이터 DB에 아래와 같은 형태의 레코드로 관리됩니다.

```
[PostgreSQL — 메타데이터 DB]

버킷 (Bucket): "reports"
 └─ 오브젝트 (Object)
     ├─ 키: "2026/q1.pdf"          ← 논리 경로 (이름)
     ├─ 해시: "a3f8d2..."          ← 블롭 참조 포인터 (내용 식별자)
     ├─ Content-Type, 크기, 날짜
     └─ 버전 이력 (버저닝 활성화 시)
```

해시는 파일 내용 자체가 아니라 **스토리지 백엔드에 저장된 블롭 파일을 가리키는 포인터**입니다. 서로 다른 키(이름)라도 해시가 같으면 물리 파일은 하나만 존재합니다(dedup).

```
메타데이터 DB                     스토리지 백엔드
─────────────────────────         ─────────────────────────
reports / 2026/q1.pdf             cas/objects/
  해시 = a3f8d2... ───────────▶     a3/f8/d2c1... (실제 파일)
                                              ▲
backup / old/q1.pdf                           │
  해시 = a3f8d2... ───────────────────────────┘
  (이름은 다르지만 같은 블롭 참조)
```

- 버킷은 생성·삭제·목록 조회가 가능합니다.
- 키에 `/` 구분자를 사용하면 S3의 "폴더" 구조처럼 계층적으로 관리할 수 있습니다.
- 버저닝을 활성화하면 동일 키에 파일을 덮어쓸 때 이전 버전이 보존됩니다.

### 2.4 삭제 처리 및 GC

오브젝트 삭제는 즉시 물리 삭제가 아닌 **소프트 삭제** 방식으로 동작합니다.

```
삭제 요청
  → 오브젝트를 소프트 삭제 (버저닝 버킷은 삭제 마커 기록, 즉시 접근 불가)
  → 해당 블롭을 참조하는 오브젝트가 0개가 된 경우
      → GC 실행 시 물리 파일 삭제
```

- 삭제 후에도 다른 오브젝트가 같은 블롭을 참조하고 있으면 물리 파일은 유지됩니다.
- GC는 주기적으로 실행되며, 참조가 없는 블롭만 삭제합니다.
- 지운 블롭과 같은 내용이 다시 올라오면 새 키에 저장합니다(이미지 `0.1.41` 이상). 앞서 보낸 삭제를 저장소가 나중에
  처리해도 새 파일은 남습니다.

GC 는 네 단계로 구성되며 비용이 크게 다릅니다.

| 단계 | 하는 일 | 비용의 성질 |
|------|---------|-------------|
| `multipart` | 만료된 미완료 멀티파트 업로드의 파트 회수 | 대상 테이블이 작아 규모를 타지 않습니다 |
| `orphan` | 회수 후보 큐를 확인해 블롭을 물리 삭제 | 삭제·덮어쓰기 건수를 따릅니다 |
| `purge` | 보존 기간이 지난 삭제 레코드 정리 | 전용 인덱스가 덮어 규모를 타지 않습니다 |
| `sweep` | 블롭 테이블 전체를 훑어 참조가 사라진 것을 찾음 | **테이블 크기를 따릅니다** |

참조가 0 이 되는 시점에 서버가 회수 후보를 기록하고, `orphan` 은 그 큐만 확인합니다.
`sweep` 은 그 큐에 등록되지 못한 것을 찾는 단계이고, `gc.fullSweep` 이 낮은 빈도로
돌립니다.

**`sweep` 을 빼면 회수가 늦어지는 것이 아니라 조용히 쌓입니다.** 같은 블롭을 가리키던
마지막 두 참조가 서로 다른 키에서 동시에 지워지면, 두 트랜잭션이 서로의 삭제를 아직 보지
못해 양쪽 다 참조가 남아 있다고 세고 후보가 등록되지 않습니다. 그것을 찾는 경로가 `sweep`
뿐이라 차트가 그 조합을 렌더에서 거부합니다.

`orphan` 은 뺄 수 없습니다 — 큐를 비우는 경로가 그것뿐이라 차트가 렌더에서 거부합니다.

---

## 3. 파일 생명주기

### 3.1 업로드

```
PUT /{버킷}/{키}
```

- `Content-Type` 헤더로 MIME 타입을 지정합니다.
- 응답에 `x-cas-hash`(BLAKE3 해시), `x-cas-already-existed`(중복 여부) 헤더가 포함됩니다.
- 해시를 미리 알고 있다면 `x-cas-hash` 요청 헤더로 전달해 중복 건너뛰기를 쓸 수 있습니다.

> **`x-cas-hash` 는 「이 내용의 해시가 이것이다」라는 클라이언트의 주장이고, 서버는 그
> 주장대로 움직입니다.** 그 해시의 블롭이 이미 있으면 **본문을 읽지 않고** 그 블롭에 키를
> 연결합니다(`x-cas-already-existed: true`). 본문이 그 해시와 달라도, 본문이 비어 있어도
> `200` 이고 이후 `GET` 은 **먼저 저장돼 있던 내용**을 돌려줍니다.
>
> 「이미 있다」는 그 블롭이 **기록된 백엔드**를 기준으로 봅니다(이미지 `0.1.31` 이상).
> 백엔드를 여럿 둔 배포에서 버킷을 핀하지 않아 배정이 요청마다 달라져도 판정이 흔들리지
> 않습니다. 대신 **기록된 백엔드가 내려가 있거나 설정에서 빠져 있으면 그 블롭에 대한
> 쓰기는 `503` 입니다** — 다른 백엔드에 사본을 만들어 성공시키지 않습니다.
>
> `0.1.30` 이하는 요청마다 고른 백엔드를 기준으로 봤고, 그래서 다른 백엔드에만 블롭이
> 있으면 본문을 다시 써서 추적되지 않는 사본이 생겼습니다. 백엔드가 하나인 배포는
> 전후가 같습니다.
>
> 해시가 처음 보는 값일 때만 서버가 본문을 해싱해 대조하고, 그때 다르면 `400 InvalidDigest`
> 입니다. 즉 **이 헤더는 전송을 줄이는 수단이지 무결성 검사가 아닙니다.** 해시를 잘못
> 계산하는 클라이언트는 키를 엉뚱한 내용에 조용히 묶을 수 있으므로, 이 헤더를 쓰는 쪽에서
> 해시 계산을 책임져야 합니다.

**응답 예시**:
```
HTTP/1.1 200 OK
ETag: "a3f8d2c1e7b946..."
x-cas-hash: a3f8d2c1e7b946...
x-cas-already-existed: false
```

### 3.2 다운로드

```
GET /{버킷}/{키}
```

- 파일 내용을 스트리밍으로 반환합니다.
- `Range` 헤더를 사용한 부분 다운로드를 지원합니다.
- `HEAD /{버킷}/{키}` 로 파일 존재 여부·메타데이터만 확인할 수 있습니다.
- 응답에 `X-Content-Type-Options: nosniff` 를 싣고, `Content-Type` 이 `application/pdf` 가 아니면
  `Content-Security-Policy: sandbox` 도 싣습니다. 브라우저에서 객체 주소로 HTML·SVG 를 직접 열면 그 안의
  스크립트가 돌지 않습니다.
- 다른 주소의 웹 화면이 `<img>` 로 띄울 이미지는 `image/*` 로 올리십시오. HTML·XML·JSON·`text/plain` 타입으로
  올린 이미지는 브라우저가 막습니다.

**Presigned URL**:

서명된 임시 URL을 발급하면, 별도 인증 없이 제한된 시간 동안 작업을 수행할 수 있습니다. 유효 시간은 초 단위로 지정하고 7 일(604800 초)까지입니다.

| 용도 | 메서드 | 설명 |
|------|--------|------|
| 다운로드 링크 공유 | `GET` | AWS CLI `aws s3 presign`으로 생성 가능 |
| 클라이언트 직접 업로드 | `PUT` | SDK의 `generate_presigned_url("put_object")`로 생성 |
| 오브젝트 삭제 위임 | `DELETE` | SDK의 `generate_presigned_url("delete_object")`로 생성 |

서명에는 발급 시 지정한 메서드·경로·유효기간이 포함됩니다. 만료된 URL 은 `403 AccessDenied`,
메서드나 경로가 다른 요청은 `403 SignatureDoesNotMatch`, 유효 시간이 7 일을 넘는 URL 은
`400 AuthorizationQueryParametersError` 입니다.

> **`auth.anonymousGet: true`(차트 기본값) 인 배포에서는 `GET`·`HEAD` presigned URL 의
> 만료와 서명이 강제되지 않습니다.** 그 배포에서 `GET`/`HEAD /{버킷}/{키}` 는 익명 분기로
> 먼저 통과하므로, **만료된 URL 도 서명이 틀린 URL 도 `200`** 입니다. 즉 다운로드 링크에
> 건 유효 시간이 지켜지지 않고 그 URL 은 사실상 영구 링크입니다.
>
> 서명 검증은 돌지만 판정에 쓰이지 않고 계수에만 남습니다 —
> `cas_anonymous_get_total{reason="signed_invalid",cause="presigned_expired"}`.
>
> **시간을 실제로 제한하시려면 `auth.anonymousGet: false` 로 두십시오.** 그러면 아래 표의
> 코드가 그대로 적용됩니다. `PUT`·`DELETE` presigned 는 익명 대상이 아니므로
> `anonymousGet` 과 무관하게 항상 검증됩니다.

### 3.3 복사

```
PUT /{대상-버킷}/{대상-키}
x-amz-copy-source: /{원본-버킷}/{원본-키}
```

- 물리 데이터 이동 없이 메타데이터만 추가하는 **Zero-copy** 방식으로 즉시 완료됩니다.
- 원본과 사본은 동일한 블롭을 공유하며, 어느 쪽을 삭제해도 다른 쪽에 영향을 주지 않습니다.

### 3.4 삭제

```
DELETE /{버킷}/{키}
```

- 즉시 접근 불가 상태로 전환되며, 물리 삭제는 GC가 처리합니다.
- 버저닝이 활성화된 버킷에서는 삭제 마커(Delete Marker)가 추가되고 이전 버전은 보존됩니다.

---

## 4. 스토리지 백엔드

### 4.1 로컬 NAS 백엔드

NAS(Network Attached Storage)의 마운트 경로를 직접 사용하는 방식입니다.

- 블롭 파일은 해시 앞 4자를 디렉터리 계층으로 분산 저장합니다 (`ab/cd/...`). 다시 올라온 내용은 파일명 뒤에 8 자리가
  붙을 수 있습니다(2.4).
- 파일시스템 수준의 원자적 저장으로 부분 쓰기 없이 안전하게 처리됩니다.
- NAS 연결이 끊기면 해당 백엔드를 사용하는 요청은 `503 ServiceUnavailable` 로 응답합니다.

### 4.2 S3 호환 백엔드

MinIO, Ceph RGW 등 S3 호환 오브젝트 스토리지를 백엔드로 사용합니다.

- 내부 TLS 없는 환경(내부망)에서는 HTTP 접속(`storage.s3.allowHttp: true`)을 설정할 수 있습니다.
- 키 프리픽스(`storage.s3.keyPrefix`)를 지정하면 하나의 S3 버킷 안에서 네임스페이스를 분리할 수 있습니다.

### 4.3 다중 백엔드 운용

같은 타입(NAS 또는 S3)의 백엔드를 여러 대 동시에 운용할 수 있습니다. NAS와 S3 혼합은 지원하지 않습니다.

**NAS 다중 구성** — 가용 공간 기준 자동 배정:
```
NAS-A  [가용 공간: 80%]  ←── 신규 업로드 우선 배정
NAS-B  [가용 공간: 45%]
NAS-C  [가용 공간: 20%]
```

**S3 다중 구성** — 엔드포인트(버킷) 단위로 등록, 요청마다 순서대로 순환(round-robin) 배정:
```
S3-main  (objectstorage-1.internal / bucket-a)  ←── 1번째 업로드
S3-sub   (objectstorage-2.internal / bucket-b)  ←── 2번째 업로드
S3-main  ...                                     ←── 3번째 업로드
```

> **S3 모드의 한계 두 가지.** ⑴ 잔여 용량을 읽을 수단이 없어 `/_api/backends` 의 용량
> 필드가 `null` 입니다 — 용량 감시는 오브젝트 스토리지 쪽 지표로 하십시오. ⑵
> `/_internal/health` 의 백엔드 검사가 S3 에 대해서는 **항상 통과합니다.** 오브젝트
> 스토리지가 죽어도 파드는 Ready 로 남고, 요청 실패로만 드러납니다.

### 4.4 백엔드 장애 시 동작

| 상황 | 동작 |
|------|------|
| 특정 NAS 연결 끊김 | 해당 NAS 관련 요청만 `503 ServiceUnavailable` 반환, 나머지 백엔드는 정상 동작 |
| 해당 NAS에만 있는 블롭 다운로드 요청 | `503 ServiceUnavailable` 반환 |
| S3 백엔드 응답 불가 | **블롭 존재 조회가 실패하는 경로는 `503 ServiceUnavailable` 입니다**(이미지 `0.1.31` 이상) — 쓰기(PUT·멀티파트 완료)와 `CopyObject` 의 소스 재확인입니다. 이미지 `0.1.37` 이상에서 GET 은 S3 응답 헤더가 `config.s3ReadIdleTimeoutSecs`(`extraEnv` 의 `AWS_TIMEOUT` 이 더 크면 그 값) 안에 오지 않으면 `503 ServiceUnavailable` 입니다. 이미 `200` 헤더를 낸 CompleteMultipartUpload 가 조립 중 실패하면 `503` 이 아니라 `200` 본문의 `<Error>InternalError` 로 끝납니다 — 백엔드가 멈추면 `config.s3ReadIdleTimeoutSecs` 뒤에, 진행이 보이지 않는 마지막 단계와 커밋 단계는 그 5 배와 `config.s3RequestTimeoutSecs` 중 큰 값(기본 300 초) 뒤에 끊습니다(README 「큰 업로드와 시한」). 그 밖의 경로에서 오브젝트 스토리지가 돌려준 오류는 `500 InternalError` 로 나갑니다. 다른 S3 백엔드는 정상 동작합니다 |
| 신규 업로드 | **그 해시의 `blobs` 행이 이미 있으면 기록된 백엔드**입니다(이미지 `0.1.31` 이상). 행이 없는 새 해시일 때만 아래로 고릅니다 — **NAS**: 정상 백엔드 중 가용 공간 최대인 곳. **S3**: 등록 순서 round-robin. 버킷이 특정 백엔드에 핀돼 있으면 그쪽 |

---

## 5. API 사용 가이드

CAS Server는 **AWS S3 호환 REST API**를 제공합니다. 요청 단위의 사용 예시(AWS CLI·boto3·
관리 API)는 같은 차트의 `docs/usage.md` 에 있습니다.

### 5.1 연동 방법

기존 AWS S3 클라이언트를 그대로 사용합니다. `endpoint-url`만 CAS Server 주소로 지정하면 됩니다.

**AWS CLI**:
```bash
# 파일 업로드
aws s3 cp ./report.pdf s3://documents/2026/report.pdf \
  --endpoint-url http://cas.internal:8080

# 파일 목록 조회
aws s3 ls s3://documents/ --endpoint-url http://cas.internal:8080

# Presigned URL 발급 (5분 유효)
aws s3 presign s3://documents/2026/report.pdf \
  --endpoint-url http://cas.internal:8080 --expires-in 300
```

### 5.2 인증

| 모드 | 설명 |
|------|------|
| **NoAuth** | 인증 없음, 내부망 전용 운용 시 사용 |
| **SigV4** | AWS 표준 서명(AWS4-HMAC-SHA256). Access Key + Secret Key 필요 |
| **SigV4 (임시 자격증명)** | 위에 더해 `X-Amz-Security-Token` 을 요구. STS 가 발급하며 수명이 있습니다 — 아래 "STS" |

SigV4 사용 시 region 은 아무 값이나 됩니다 — 서버가 클라이언트의 선언 값으로 서명 키를
유도하므로, 지정하지 않아 SDK 기본값(boto3 는 `us-east-1`)이 들어가도 동작합니다.
아래 예시의 `cas-default` 는 관례입니다. `service` 는 `s3` 여야 합니다.

```bash
aws configure set aws_access_key_id     <발급된-키-ID>
aws configure set aws_secret_access_key <발급된-시크릿>
aws configure set region                cas-default
```

**`auth.anonymousGet: true` 인 배포에서는 `GET`·`HEAD /{버킷}/{키}` 가 서명 검증에 닿지
않습니다.** 익명 분기가 인증보다 먼저 돌기 때문입니다. 서명을 실은 요청도 그 분기로 통과하므로
서명이 틀려도 `200` 입니다. 통과한 읽기는 `cas_anonymous_get_total{reason}` 으로 세며
`reason` 은 `unsigned` · `signed_valid` · `signed_invalid` 입니다 — `anonymousGet` 을 끄면
앞뒤 둘이 `403` 이 되므로, 끄기 전에 이 지표로 깨질 소비자를 세십시오.
`signed_invalid` 는 `cause` 라벨로 원인이 한 겹 더 갈립니다(`key_expired` ·
`signature_mismatch` · `unknown_key`) — 자세한 것은 `docs/usage.md` 의 메트릭 절입니다.
목록(`ListObjects`·`ListBuckets`)·쓰기·삭제는 이 배포에서도 서명을 요구합니다.

#### 정책 액션

정책에 쓸 수 있는 이름은 **열다섯 개와 `"*"` 가 전부**이고, 목록 밖의 문자열은 `400` 으로
거절합니다. 전체 목록, 어떤 API 가 어느 액션으로 판정되는지, `bucket`·`prefix` 가 걸리는
깊이는 `docs/usage.md` 의 "액션 목록" 절에 있습니다. 그중 정책을 좁힐 때 어긋나는 자리는
`ListBuckets` 입니다 — `bucket: "*"` 인 정책으로만 열립니다.

**`ListObjects` 의 `prefix` 는 `key` 가 아니라 요청의 `?prefix=` 파라미터에 걸립니다**
(이미지 `0.1.28` 이상). 정책 안쪽을 부르지 않으면 결과를 거르는 것이 아니라 요청을
거절하며, `?prefix=` 없이 부르는 것은 버킷 전체 나열로 봅니다. `deny` 도 같은 규칙입니다.
그 이하 이미지에서는 이 액션이 `prefix` 를 보지 않고 버킷 전체를 나열합니다.

관리 API(`/_admin/*`)는 SigV4 로만 열립니다. 액세스 키에 관리 정책을 붙여 사람마다 하나씩
주면, 조작마다 그 키가 로그에 남고 회수는 그 키만 폐기하면 됩니다.

| 액션 | 대상 |
|------|------|
| `cas:ReadAccessKeys` | 키·정책 목록 조회, STS 신원 매핑 조회 |
| `cas:ManageAccessKeys` | 키 발급·폐기, 정책 추가·삭제, STS 신원 매핑 등록·삭제 + 목록 조회 |
| `cas:ReadGc` | GC 조회(`GET /_api/gc/*`) |
| `cas:RunGc` | GC 실행(`POST /_internal/gc`) + GC 조회 |

GC 경로는 `/_admin/*` 과 **별도 라우터**입니다. 위 두 GC 액션 외에 `secrets.gcToken`(Bearer)
으로도 열리므로, GC CronJob 에는 그 토큰을 줍니다 — 키 발급·폐기 권한은 함께 넘어가지
않습니다. CronJob 은 그 토큰만 싣고, 없으면 인증 헤더를 붙이지 않습니다.

**root 키는 관리 평면 전권입니다** — 정책 없이 위 넷을 모두 통과합니다. 그리고 auth 를 켜면
(`secrets.secretMasterKey` 설정) root 키가 **필수**입니다. 없으면 서버가 기동을 거부합니다.

목록 조회 라우트는 `cas:ReadAccessKeys`·`cas:ManageAccessKeys` 중 하나로 열립니다 — 위 표의
"+ 목록 조회" 가 그것이고, `GET /_api/whoami` 도 같은 기준으로 답합니다(Manage 만 가진 키도
`read_access_keys` 가 `true`). 인가기 자체에는 계층이 없고, 그 포함 관계는 라우트가 어느
액션들로 열리는지에서 나옵니다.

정책의 `"*"` 는 데이터 평면 액션에만 걸립니다. 관리 권한은 이름을 명시적으로 적은 정책에만
붙으므로, `"*"` 로 발급된 키에는 위 넷이 붙지 않습니다.

**메트릭(`GET /_internal/metrics`)은 `auth.metricsToken` 하나로만 열립니다.** 이 경로에는
SigV4 분기가 없어 root 키로도 `401` 이고, 토큰이 비면 auth 를 켠 배포에서는 `401` 입니다.

`adminToken` 은 **폐기됐습니다.** 어느 경로도 열지 않으며 `/_admin/*`·GC·메트릭 모두
`401` 입니다. 설정 필드는 남아 있어 값이 있어도 렌더·기동은 되고, 서버가 무시했다고 기동
로그에 남깁니다. 기본 설치는 Secret 키 `auth-admin-token` 을 만들지 않습니다 — 이미 들고
있으면 지우셔도 됩니다(deployment 가 `optional` 로 참조합니다).

**콘솔은 토큰을 쓰지 않습니다.** 관리 화면도 로그인한 액세스 키의 SigV4 서명으로 열리므로
콘솔에서 한 조작은 그 사람의 `key_id` 로 기록됩니다.

관리 평면의 SigV4 인가에는 이미지 `0.1.21` 이상이 필요합니다.

SigV4 를 켜면 데이터 API 뿐 아니라 **관리 콘솔이 쓰는 조회 API(`/_api/*`)도 같은 서명을
요구합니다.** 자격증명 없이 호출하면 `403` 입니다(`/_api/gc/*` 는 GC 평면이라 `401`).

**그리고 데이터 평면과 같은 인가를 받습니다**(이미지 `0.1.28` 이상). 버킷 안을 보는 둘은
`ListObjects`, 버킷 경계를 넘는 넷(`buckets` · `stats` · `backends` · `config-effective`)과
`GET /_api/blobs/{hash}` 는 `ListBuckets` 입니다. 그 이하 이미지에서는 서명만 맞으면
정책과 무관하게 열립니다.

무인증으로 열려 있는 것은 `/_api/auth-mode` 와 `/_ui` 둘입니다. 앞은 콘솔이 로그인 화면을
띄울지 판단하는 입구라 서명할 자격증명이 아직 없는 시점에 호출되며 응답은 인증 활성 여부
하나뿐이고, 뒤는 페이지 골격이라 그 안의 데이터는 모두 위 서명 요청으로 받아옵니다.

서명은 요구하지만 **인가를 보지 않는 것이 둘** 있습니다 — `GET /_api/whoami` 는 주체 자신의
권한을 비추는 것이고, `HEAD /_api/blobs/{hash}` 는 업로드 전 중복 확인 경로라 범위를 좁힌
업로드 키로도 열려 있어야 합니다. 같은 경로의 `GET` 은 응답의 참조 목록이 버킷 경계를
넘으므로 위 `ListBuckets` 쪽입니다.

#### STS — 임시 자격증명 (이미지 `0.1.28` 이상)

워크로드가 OIDC 토큰(쿠버네티스 ServiceAccount 토큰 등)을 수명 있는 CAS 자격증명으로
바꿉니다. 파드 스펙과 Secret 에서 장수명 액세스 키를 없애는 것이 목적입니다.

```
POST /   Action=AssumeRoleWithWebIdentity   WebIdentityToken=<JWT>
→ AccessKeyId · SecretAccessKey · SessionToken · Expiration
```

액션 이름이 AWS 와 같으므로 주요 SDK 의 내장 web identity 제공자가 그대로 붙습니다.

받은 자격증명은 이후 요청에 `X-Amz-Security-Token` 을 함께 실어 서명합니다. 값이 없거나
틀리면 `403` 입니다. 기존 키(`kind=static`)는 이 헤더가 있어도 무시합니다.

키는 `kind` 로 셋으로 갈립니다.

| `kind` | 무엇인가 | 인증 |
|---|---|---|
| `static` | 사람·시스템이 쓰는 키. 기본값 | 됨 |
| `template` | 정책만 사는 자리. STS 가 이 정책을 임시 자격증명에 복사 | **안 됨** — `403` |
| `session` | STS 가 발급한 임시 자격증명 | 세션 토큰을 함께 요구 |

권한은 `(issuer, subject)` → 템플릿 키 매핑에서 옵니다. **매핑은 관리자가
`/_admin/sts-identities` 로 미리 만들며 자동 등록은 없습니다.** 붙이는 절차와 운영상
제약은 차트 README 의 "STS 임시 자격증명" 절에 있습니다.

**`auth.oidc.issuers` 가 비거나 auth 를 켜지 않으면 라우트를 마운트하지 않습니다** — 그
배포에서 `POST /` 는 `405` 가 아니라 `403` 입니다.

### 5.3 CAS 전용 응답 헤더

S3 표준에 없는 CAS 전용 헤더가 업로드 응답에 추가됩니다.

| 헤더 | 설명 | 예시 |
|------|------|------|
| `x-cas-hash` | 저장된 파일의 BLAKE3 해시 (64자 hex) | `a3f8d2c1e7b946...` |
| `x-cas-already-existed` | 중복 블롭 여부 — `true`면 물리 저장 건너뜀 | `true` / `false` |

`x-cas-hash`를 저장해 두면, 다음 업로드 시 `x-cas-hash` **요청** 헤더로 전달해 서버가 물리 전송 없이 즉시 등록하도록 할 수 있습니다. 그 경로에서 서버가 본문을 읽지 않는다는 것과 그 뜻은 3.1 에 적었습니다.

### 5.4 지원 API 범위

**지원**:
- 버킷: `ListBuckets`, `CreateBucket`, `DeleteBucket`, `ListObjectsV2`, `ListObjectVersions`, `PutBucketVersioning`
- 오브젝트: `PutObject`, `GetObject`, `HeadObject`, `DeleteObject`, `CopyObject`
- 멀티파트: `CreateMultipartUpload`, `UploadPart`, `CompleteMultipartUpload`, `AbortMultipartUpload`, `ListMultipartUploads`
- Presigned URL: `GET`, `PUT`, `DELETE` 방식
- STS: `AssumeRoleWithWebIdentity` (이미지 `0.1.28` 이상. `auth.oidc.issuers` 를 설정한 배포에만 존재)

#### 지원하지 않는 S3 API — 거절되는 것과 조용히 성공하는 것

위 목록에 없는 S3 API 는 대부분 쿼리의 서브리소스(`?tagging`·`?acl`·`?lifecycle` 등)로
구분됩니다. 처리는 메서드에 따라 다릅니다.

- **객체 `PUT`·`DELETE`, 버킷 `DELETE`** — `501 NotImplemented` 이고 아무것도 바꾸지 않습니다
  (이미지 `0.1.36` 이상). `PutObjectTagging`·`PutObjectAcl`·`PutObjectRetention`·
  `PutObjectLegalHold`·`DeleteObjectTagging`·`DeleteBucketLifecycle`·`DeleteBucketPolicy`·
  `DeleteBucketTagging`·`DeleteBucketCors` 등이 여기입니다. 쿼리로 보낸 `x-amz-copy-source` 도
  `501` 입니다 — 복사 원본은 헤더로 보내십시오. S3 서브리소스가 아닌 쿼리 인자(캐시 버스터 등)와
  presigned 서명 인자는 무시하고 처리합니다.
- **버킷 `PUT`** — `PutBucketPolicy`·`PutBucketTagging`·`PutBucketLifecycleConfiguration`·
  `PutPublicAccessBlock`·`PutObjectLockConfiguration` 등은 **아무것도 설정하지 않고 `200`** 입니다.
  버킷이 없으면 그 버킷을 만듭니다. **정책·lifecycle·Object Lock 이 적용됐다고 믿지 마십시오.**
- **`GET`** — 서브리소스를 무시합니다. `GetObjectTagging`·`GetObjectAcl` 등은 태그·ACL 이 아니라
  객체 본문을, `GetBucketPolicy` 등은 객체 목록을 `200` 으로 돌려줍니다.
- **객체 `POST`** — `RestoreObject`·`SelectObjectContent` 등은 `400` 입니다.
- **`UploadPartCopy`**(`x-amz-copy-source` **헤더**가 붙은 `UploadPart`) — 지원하지 않습니다. 원본을
  복사하지 않고 빈 파트를 저장하며 `200` 을 돌려줍니다(응답에 `CopyPartResult` 가 없습니다). 그 파트로
  완료하면 **0 바이트 객체**가 만들어집니다. 큰 객체를 서버 쪽에서 복사하려면 `CopyObject` 를 쓰거나,
  내려받아 다시 올리십시오.

#### 목록 API 의 제약 — 조용히 어긋나는 자리

**목록 페이지네이션은 V2 형태만 지원합니다.** 응답이 `NextContinuationToken` 만 싣고
`NextMarker` 를 싣지 않으며, 요청의 `marker` 도 읽지 않습니다. **`ListObjects`(V1)로 페이지를
넘기는 클라이언트는 오류 없이 첫 페이지에서 멈추거나 같은 페이지를 반복합니다.**
`boto3` 라면 `list_objects` 가 아니라 `list_objects_v2` 를, AWS CLI 라면
`s3api list-objects-v2` 를 쓰십시오(`aws s3 ls`·`aws s3 sync` 는 V2 를 씁니다).

**없는 버킷의 목록은 `404 NoSuchBucket` 이 아니라 빈 목록 `200` 입니다.** 버킷은 첫 쓰기 때
만들어지므로 목록을 먼저 부르는 클라이언트를 깨지 않기 위해서입니다. 버킷이 있는지는
`HEAD /{버킷}`(`404`/`200`)으로 확인하십시오.

**모르는 쿼리 파라미터는 거절하지 않고 무시합니다.** 그래서 아래 둘은 **오류 없이 다른
결과**를 돌려줍니다.

| 파라미터 | 보내면 | 결과 |
|---|---|---|
| `start-after` | 무시됨 | 지정한 키 다음이 아니라 **처음부터** 나열됩니다 |
| `encoding-type=url` | 무시됨 | 키가 URL 인코딩되지 않은 채 나옵니다 (아래) |

**키에 C0 제어문자(`\x00` 등)가 들어 있으면 목록에서 원문을 되찾을 수 없습니다.** 그 바이트는
XML 1.0 이 문서에 담을 수 없어 `U+FFFD` 로 치환되어 나가고, 표준 S3 가 이 자리에 쓰는
`encoding-type=url` 이 구현돼 있지 않기 때문입니다. **`ListObjectVersions` 에서는 그 키가
`NextKeyMarker` 가 될 때 실재하지 않는 값이 되어 그 지점의 페이지가 건너뛰어집니다** —
열거가 조용히 일부를 빠뜨립니다. 탭·줄바꿈·캐리지 리턴은 수치 참조로 실어 보존하므로
해당하지 않습니다. 그런 키를 쓰고 계시면 알려 주십시오.

### 5.5 웹 관리 UI

`http://<서버 주소>/_ui` 에서 브라우저 기반 관리 콘솔에 접근할 수 있습니다.

| 메뉴 | 제공 기능 |
|------|-----------|
| **대시보드** | 전체 오브젝트 수·버킷 수·총 용량 요약. `ListBuckets`(`bucket: "*"`) 로 열림. Last GC 결과는 `cas:ReadGc` 또는 `cas:RunGc` 일 때 표시 |
| **버킷 / 오브젝트** | 버킷 목록(`ListBuckets`), 오브젝트 탐색·버전 이력(`ListObjects`), 블롭 상세(`ListBuckets`). 정책 `prefix` 가 `*` 가 아니면 최상위가 빈 것으로 보입니다 — 5.2 |
| **백엔드** | 각 스토리지 백엔드의 디스크 사용량·블롭 수 현황. `ListBuckets`(`bucket: "*"`) 로 열림 |
| **GC** | `cas:ReadGc` 또는 `cas:RunGc` 로 열림. 회수 후보 수 조회, 실행 이력 확인. 수동 실행·Dry-run 버튼은 `cas:RunGc` |
| **액세스 키** | `cas:ReadAccessKeys` 또는 `cas:ManageAccessKeys` 로 열림. 발급·비활성화·정책 관리 버튼은 `cas:ManageAccessKeys` |

> 화면은 로그인한 키의 정책으로 열리고, 권한이 없는 화면은 탭이 표시되지 않습니다. root 키는
> 전부 열립니다. 액세스 키 탭은 SigV4 인증이 활성화된 경우에만 표시됩니다. 판정은
> `GET /_api/whoami` 한 번으로 하며, 자격증명 종류는 5.2 를 보십시오.

SigV4 가 활성화된 배포에서는 콘솔 진입 시 액세스 키·시크릿 로그인 화면이 먼저 표시되며,
이후 모든 조회 요청은 브라우저에서 그 자격증명으로 서명됩니다. 별도의 인증 수단을 설정할
필요는 없습니다.

콘솔을 쓰지 않는 배포에서는 `config.consoleEnabled: false` 로 `/_ui` 와 콘솔용 `/_api/*`
(`auth-mode` · `whoami` 포함)가 응답하지 않게 할 수 있습니다. 인증을 거는 것보다 표면
자체를 없애는 편이 확실합니다. 이때도 `/_api/gc/*` 와 `/_internal/*` 는 남으므로 GC
CronJob 은 그대로 동작합니다.

---

## 6. 에러 코드 및 대응

데이터 평면과 `/_api/*` 의 에러는 S3 표준 XML 형식으로 반환됩니다. **XML 이 아닌 예외가
있습니다.** XML 파싱으로 오류를 다루는 자동화는 아래를 예외로 두어야 합니다.

- 관리 평면의 `401` — 본문이 `Unauthorized` 문자열입니다. `/_internal/metrics`, GC 의 토큰
  경로, 그리고 `/_admin/*`(SigV4 가 아닌 요청이 bearer 게이트로 가는데 그 평면이 받는
  bearer 토큰이 없어 같은 형태로 닫힙니다)
- `408` — 요청 시한 초과. 본문이 비어 있습니다(경고 로그 한 줄과 `cas_request_timeout_total` 은 남습니다)
- `413` — 업로드 크기 상한 초과. 본문이 `length limit exceeded` 문자열입니다
- `410` — `/_api/gc/orphan-count`. 본문이 JSON 입니다
- STS(`POST /`) 오류 — XML 이지만 S3 의 `<Error>` 가 아니라 `<ErrorResponse>` 형태입니다

**멀티파트 Complete 는 `200` 이어도 실패일 수 있습니다.** 본문은 XML 이지만
`<CompleteMultipartUploadResult>` 가 아니라 `<Error>`(`InternalError`·`SlowDown`)로 끝날 수
있습니다. 상태 코드만 보지 말고 본문을 읽어야 합니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Error>
  <Code>NoSuchKey</Code>
  <Message>object not found: documents/2026/report.pdf</Message>
</Error>
```

| HTTP 상태 | 에러 코드 | 원인 및 대응 |
|-----------|-----------|--------------|
| 400 | `InvalidArgument` | 요청 파라미터 오류 |
| 400 | `InvalidDigest` | `x-cas-hash` 로 넘긴 해시와 실제 본문이 다름. **서버가 본문을 저장하는 경로에서만 납니다** — 그 해시의 블롭이 이미 있으면 본문을 읽지 않으므로 이 오류도 나지 않습니다(3.1). 단 `x-cas-hash` 가 64 자 hex 가 아니면 블롭 유무와 무관하게 본문을 읽기 전에 이 오류로 답합니다(이미지 `0.1.37` 이상) |
| 400 | `InvalidPart` | 멀티파트 Complete 의 파트 목록에 없는 파트가 있거나 ETag 가 저장된 것과 다름. 헤더를 내기 전에 검증합니다. 파트가 저장소에 없어 실패한 조립의 재시도도 5 분 동안 이 코드입니다(README 「큰 업로드와 시한」) |
| 400 | `InvalidPartOrder` | Complete 의 파트 번호가 오름차순이 아님 |
| 400 | `MalformedXML` | Complete 의 파트 목록이 비었거나 `Part` 에 `PartNumber` 가 없음 |
| 400 | `AuthorizationHeaderMalformed` | Authorization 헤더/presigned 쿼리 형식 오류 — 서명을 계산할 수조차 없음. `service` 가 `s3` 가 아닌 경우도 여기입니다 |
| 400 | `AuthorizationQueryParametersError` | presigned URL 의 `X-Amz-Expires` 가 0 ~ 604800(7 일) 밖임 |
| 400 | `InvalidRequest` | 헤더 서명인데 `x-amz-content-sha256` 이 없거나 값이 비었음 (이미지 `0.1.31` 이상). presigned 는 규격상 그 헤더가 없는 것이 정상이라 해당 없습니다 |
| 400 | `IncompleteBody` | `aws-chunked` 요청의 본문이 `x-amz-decoded-content-length` 로 선언한 길이보다 짧음 |
| 400 | `XAmzContentSHA256Mismatch` | 서명된 `x-amz-content-sha256` 과 받은 바이트가 다름. **`config.integrityCheck: enforce` 에서만 납니다** (이미지 `0.1.29` 이상) |
| 400 | `XAmzContentChecksumMismatch` | `aws-chunked` 트레일러 체크섬이 어긋나거나 `x-amz-trailer` 선언을 어김. 〃 |
| 401 | — | 관리 평면(`/_admin/*`·GC·`/_internal/metrics`)에 Bearer 로 접근했는데 그 경로가 받는 토큰이 설정되지 않았거나 값이 다름. 본문은 `Unauthorized` 문자열입니다 |
| 411 | `MissingContentLength` | `aws-chunked` 요청에 `x-amz-decoded-content-length` 가 없음 |
| 403 | `AccessDenied` | 자격증명이 없거나, 해당 작업 권한이 없거나, presigned URL 이 만료됨 |
| 403 | `InvalidAccessKeyId` | 그런 액세스 키가 없음 (비활성·유효기간 만료 포함) |
| 403 | `SignatureDoesNotMatch` | 서명 불일치 — 시크릿 값을 확인 |
| 403 | `RequestTimeTooSkewed` | 요청 시각이 서버 시각과 15분 넘게 차이. presigned URL 은 `X-Amz-Date` 가 15분 넘게 미래일 때만 해당합니다 |
| 404 | `NoSuchBucket` | 버킷 없음. `HEAD /{버킷}` 은 본문 없는 `404` 입니다(이미지 `0.1.37` 이상). 목록 `GET` 은 없는 버킷에도 빈 `200` 입니다(5.4) |
| 404 | `NoSuchKey` | 오브젝트 없음. 인증을 통과한 요청이 등록되지 않은 `/_api/*` 경로를 부른 경우도 이 코드입니다 |
| 404 | `NoSuchUpload` | 멀티파트 업로드 ID 없음. 경로의 버킷·키가 그 업로드의 것과 다른 경우, 그리고 조립이 성공한 업로드에 대한 Abort 도 이 코드입니다 (Complete·Abort 모두) |
| 405 | `MethodNotAllowed` | 삭제 마커인 버전을 GET/HEAD |
| 408 | — | `config.requestTimeoutSecs`(기본 120초, 무진행 시한) 또는 `config.requestMaxSecs`(기본 3600초, 절대 상한) 초과. 정의는 README 「큰 업로드와 시한」. 본문이 끝난 뒤 처리(저장, 해시 없는 PUT 의 복사)도 시한 안에 끝나야 하며 넘으면 `408`·저장 없음이니 다시 보내십시오. HTTP 접근 로그의 응답 줄은 남지 않지만 경고 로그 `요청 시한 초과` 한 줄과 `cas_request_timeout_total{reason}` 은 남습니다. **이 시점에도 DB 쪽 쿼리는 계속 돕니다** |
| 409 | `BucketNotEmpty` | 비어 있지 않은 버킷 삭제 시도 |
| 409 | `Conflict` | 같은 `(issuer, subject)` 의 STS 신원 매핑이 이미 있음. 매니페스트를 재적용하는 구성이면 이 코드를 정상으로 다루십시오 |
| 409 | `GcAlreadyRunning` | GC 가 이미 실행 중. 이미지 `0.1.26` 이상에서는 **다른 파드가 락을 쥐고 있어 이 호출이 아무것도 시작하지 못한 경우**도 이 코드입니다 (그 미만은 `202` 였습니다) |
| 412 | `PreconditionFailed` | `If-None-Match: *` 인데 객체가 이미 있음 |
| 413 | `EntityTooLarge` | Complete 의 본문이 8 MiB, `PutBucketVersioning` 의 본문이 64 KiB 를 넘음 |
| 413 | — | `config.maxUploadSizeBytes` 초과. 본문은 XML 이 아니라 `length limit exceeded` 문자열입니다 |
| 500 | `InternalError` | 서버 내부 오류 (DB 오류 포함) |
| 501 | `NotImplemented` | 지원하지 않는 파라미터 조합 (예: ListObjectVersions + delimiter), 또는 객체 `PUT`·`DELETE`·버킷 `DELETE` 에 붙은 지원하지 않는 S3 서브리소스 (5.4 「지원하지 않는 S3 API」) |
| 503 | `ServiceUnavailable` | 스토리지 백엔드 접근 불가 — 운영팀 확인 필요 (내부 오류 타입명은 `BackendUnavailable`) |
| 503 | `SlowDown` | 업로드 상한(건수 또는 바이트 예산) 초과. `Retry-After` 동반 |
| 503 | `SlowDown` | DB 커넥션 풀 획득 타임아웃 (이미지 `0.1.18` 이상. 그 이하는 `500`) |
| 503 | `SlowDown` | 멀티파트: 조립이 도는 업로드의 Abort(최대 5초 기다린 뒤), 또는 Abort 가 기다리는 중이거나 종료 중인 서버에 온 Complete. Complete 는 헤더를 이미 낸 뒤면 `200` 본문의 `<Error>` 로 옵니다 |

`503` 은 네 가지 뜻을 갖습니다. 구분은 지표로 합니다 — 업로드 상한은
`cas_upload_rejected_total`, 풀 고갈은 `cas_db_pool_acquire_timeouts_total`, 멀티파트의
Complete 는 헤더를 낸 뒤 `<Error>SlowDown`(조립 중 DB 풀 고갈)만 `cas_mpu_complete_total{result="SlowDown"}`
으로 셉니다. 헤더 전에 업로드 허가가 없어 난 Complete `503` 은 `cas_upload_rejected_total`
이 오르고, Abort 가 기다리거나 종료 중이어서 난 헤더 전 `503` 은 어느 지표에도 잡히지 않습니다.
조립 중에 난 `BackendUnavailable` 은 `result="ServiceUnavailable"` 로 세며(응답 본문의 코드는 `InternalError`), 헤더 전의 `BackendUnavailable` 과 Abort 쪽 `SlowDown` 은 위 지표에 잡히지 않습니다.

#### 인증 실패의 진단

와이어에서 합쳐지는 사유도 **서버 로그에서는 갈라집니다.** 인증 실패는 `reason` 필드를
달고 나가며, 그 값은 알림 규칙을 걸 수 있도록 고정돼 있습니다.

```
WARN cas_server::auth::middleware: authn fail path=/ reason="signature_mismatch" key_id="CASK..."
```

| `reason` | 뜻 | 운영자가 할 일 |
|---|---|---|
| `no_credentials` | 자격증명이 아예 없음 | 클라이언트 설정 확인 |
| `malformed_header` | 헤더/쿼리 형식 오류 | 클라이언트 SDK 버전 확인 |
| `unknown_key` | 그런 키가 없음 | 키 발급 여부 확인 |
| `key_inactive` | 키가 비활성 | 키 재활성화 |
| `key_expired` | 키 유효기간 만료 | 키 재발급 |
| `key_is_template` | 템플릿 키로 서명함 (템플릿 키는 인증에 쓸 수 없음) | 그 템플릿으로 받은 STS 세션 자격증명이나 static 키를 쓰도록 클라이언트 수정 |
| `secret_undecryptable` | 저장된 시크릿 복호화 실패 | **서버 문제** — 마스터 키(`secrets.secretMasterKey`)가 바뀌었는지 확인 |
| `clock_skew` | 요청 시각 차이 초과 | 클라이언트 시각 동기화 |
| `presigned_expired` | presigned URL 만료 | URL 재발급 |
| `presigned_expires_too_long` | presigned URL 의 유효 시간이 7 일을 넘음 | 유효 시간을 7 일 이하로 발급. **응답은 `400` 입니다** |
| `signature_mismatch` | 서명 불일치 | 시크릿 값 확인 |
| `missing_payload_hash` | 헤더 서명인데 `x-amz-content-sha256` 이 없거나 비어 있음 (이미지 `0.1.31` 이상) | 그 헤더를 싣도록 클라이언트 수정. **응답은 `400` 입니다** |
| `other` | 인증 처리 자체가 실패 (예: 인증 조회 중 DB 오류) | **서버 문제** — 이 값이 보이면 응답도 `500` 입니다 |

`key_id` 는 요청이 **주장한** 값이고 검증된 것이 아닙니다. 어느 자격증명이 실패했는지
좁히는 용도입니다.

**region 불일치는 이 목록에 없습니다** — 검사하지 않기 때문입니다(5.2 참고). 서명이
region 때문에 거절되는 일은 없습니다.

Bearer 토큰 경로의 실패는 이 표가 아니라 `reason="wrong-token"` · `"missing-token"` 으로
남습니다.

---

## 7. 부록: 대용량 파일 업로드 (멀티파트)

AWS S3 표준 멀티파트 업로드 프로토콜을 지원합니다. AWS CLI·SDK의 기본 멀티파트 임계값(통상 8 MiB)에 따라 자동으로 분할 전송됩니다.

```bash
# AWS CLI — 임계값을 넘는 파일은 자동으로 멀티파트 전송
aws s3 cp ./large-file.bin s3://archives/large-file.bin \
  --endpoint-url http://cas.internal:8080
```

**흐름 요약**:
1. `CreateMultipartUpload` — Upload ID 발급
2. `UploadPart` — 파트별 전송 (S3 규약은 마지막을 뺀 파트 최소 5 MiB. 서버는 이 하한을 검사하지 않습니다)
3. `CompleteMultipartUpload` — 파트 조합 및 블롭 등록
4. 미완료 업로드는 `AbortMultipartUpload` 로 정리

업로드 중단 시 파트 파일이 백엔드에 남을 수 있으므로, 재시도 실패 후에는 명시적으로 Abort 호출을 권장합니다.