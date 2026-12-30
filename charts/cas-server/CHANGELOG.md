# cas-server 차트 변경 이력

각 `##` 섹션이 그대로 해당 버전의 **GitHub Release 본문**이 됩니다
(`scripts/extract-release-notes.sh` 가 발췌 → chart-releaser 가 릴리스 본문으로 사용).

`Chart.yaml` 의 `version` 을 올릴 때 이 파일 맨 위에 섹션을 함께 추가하세요.
섹션이 없으면 릴리스 워크플로가 실패합니다.

해당 사항이 없는 항목도 **"없음"이라고 적습니다** — 도입하는 쪽이 *없었다* 와 *안 썼다* 를
구별할 수 있어야 합니다.

```markdown
## <version>

image: `int2jieun/cas-server:<tag>` (변경 없음이면 그렇게 적기)
digest: `sha256:...` (이미지가 바뀐 버전에만. 태그는 다시 밀릴 수 있어 digest 가 유일한 고정점)

**동작 변경** — 없음
**마이그레이션** — 없음
**설정 키** — 없음
```

### 선택 라벨

세 항목은 **최소**입니다. 더 알려야 할 게 있으면 아래 라벨을 같은 모양(`**라벨** — 내용`)으로
덧붙입니다. 같은 라벨을 여러 번 써서 묶어도 됩니다.

- `**호환성**` — 요구하는 최소 appVersion·이미지 태그, 맞지 않을 때 벌어지는 일
- `**운영 조치**` — 이 버전 때문에 되돌리거나 새로 해야 하는 운영 작업
- `**주의**` — 버전과 무관하게 지켜야 하는 제약을 이 릴리스에서 처음 문서화한 경우

라벨 볼드 안에 수식어까지 넣지 마세요 — `**동작 변경 — 차트**` 가 아니라
`**동작 변경** — 차트` 입니다. 도입하는 쪽이 라벨을 훑어 찾기 때문에 라벨 자체가
고정된 문자열이어야 합니다.

### 버전 이력은 여기에만 적습니다

버전 간 비교 및 이전 동작에 대한 설명은 본 문서에만 기재합니다.
`README.md` 와 `values.yaml` 은 **현재 동작만** 서술합니다.

| 문서 | 목적 | 시제 |
|---|---|---|
| `values.yaml` | 설정값 정의 | 현재 — 이 값이 무엇을 하는가 |
| `README.md` | 사용 및 운영 가이드 | 현재 — 어떻게 쓰는가 |
| `CHANGELOG.md` | 변경 이력 기록 | 과거 → 현재 — 무엇이 바뀌었는가 |

단, 현재 설정에 적용된 핵심 제약과 그 당위성은 해당 문서에 남깁니다. 이는 지나간 이력이 아니라 **현재 유효한 판단 근거**이기 때문입니다.

### 마이그레이션 항목 쓰는 법

cas-server 는 기동 시 `sqlx::migrate!` 로 `migrations/` 를 적용합니다. 이미지가 그 집합을
바꾸지 않은 버전이면 `없음` 이고, **마이그레이션 파일이 하나라도 늘어난 버전이면** 아래 세
줄을 함께 적습니다 — 도입하는 쪽이 점검창을 잡고 백업 시점을 정하는 데 필요한 정보입니다.
차트만 바뀐 버전(이미지 `변경 없음`)은 언제나 `없음` 입니다.

- **영향받는 테이블** — 이름을 나열합니다
- **예상 소요시간** — 행 수 기준으로 적습니다. 스키마 작업이 기동 중에 일어나므로 그
  시간만큼 Pod 가 Ready 되지 않습니다
- **롤백** — **마이그레이션 파일이 하나라도 추가된 버전은 그 이전 이미지로 롤백할 수
  없습니다.** 스키마 호환성과 무관합니다. cas-server 는 `sqlx::migrate!` 를 쓰고, sqlx 는
  기동 시 `_sqlx_migrations` 테이블과 바이너리에 임베드된 마이그레이션 집합을 대조합니다.
  DB 에 바이너리가 모르는 버전이 남아 있으면 다음 오류로 **기동을 거부합니다(exit 1)**:

  ```
  was previously applied but is missing in the resolved migrations
  ```

  즉 인덱스 하나만 추가한 순수 가산형 변경도 롤백이 막힙니다. 그러므로 다음처럼 적습니다.

  - **마이그레이션이 추가된 버전**: **"이 버전은 마이그레이션 N 을 추가하며, 이미지 X 이하로
    롤백할 수 없습니다"** 를 그대로 적고, 롤백 가능한 하한 버전을 함께 씁니다(같은
    마이그레이션 집합을 가진 가장 낮은 이미지). 되돌리려면 `_sqlx_migrations` 에서 해당 행을
    직접 지우거나 업그레이드 전 DB 스냅샷(`pg_dump`)을 복원해야 합니다.
  - **파괴적 변경**(삭제·타입 변경·NOT NULL 추가): 위에 더해 **스냅샷 복원이 유일한 수단**임을
    명시합니다. `helm rollback` 은 차트와 이미지만 되돌리고 이미 적용된 스키마는 되돌리지
    않으므로, 행을 지워 sqlx 가드를 통과해도 구 이미지가 새 스키마에서 오동작할 수 있습니다.
  - **마이그레이션이 없는 버전**: "롤백 안전"이라고 적습니다.

  > **정정 이력 (2026-08-12).** 이 항목은 차트 0.1.23 에서 신설될 때 "추가만 하는 변경은
  > 이전 이미지가 새 스키마에서 그대로 기동하므로 롤백 안전"이라고 적었습니다. **틀렸습니다.**
  > 도입하신 쪽에서 격리 환경으로 반증해 주셨습니다 — 순수 가산형(인덱스 1개 + 함수 1개)인데도
  > `0.1.13` 이 기동을 거부했고, 원인은 스키마가 아니라 위 sqlx 부기 검사였습니다.
  > 그 규칙대로 적힌 라벨을 신뢰해 롤백을 시도하면 복구 압박이 큰 순간에 파드가 뜨지 않습니다.

<!-- 새 버전 섹션은 이 줄 바로 아래에, 최신이 위로 오게 추가하세요 -->

## 0.1.48

image: `int2jieun/cas-server:0.1.41`
digest: `sha256:50fca94e99a96e193f870e196575d08222e6f1eeb501dab7f2a9fdb416797995`

**동작 변경** — 시한을 넘긴 GC 삭제를 저장소가 나중에 처리해도, 그 사이 같은 내용으로 올린 객체의 파일이 지워지지 않습니다. 이전 이미지에서는 그런 객체의 `GET` 이 `404` 가 될 수 있었습니다. 지운 blob 과 같은 내용이 다시 올라오면 새 키에 저장합니다. S3 API·`ETag`·`x-cas-hash` 는 그대로입니다. 이미 잃은 파일은 되살리지 않습니다
**동작 변경** — 저장소 안의 blob 키가 해시만으로 정해지지 않습니다. 새 키에 저장된 blob 은 원래 키 뒤에 8 자리가 붙어, 해시로 만든 키를 저장소에 직접 조회하면 `404` 일 수 있습니다. 키를 찾는 질의는 [사용법 「해시로 저장소의 키 찾기」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/docs/usage.md#해시로-저장소의-키-찾기) 에 있습니다
**동작 변경** — GC 의 삭제가 실패했어도 파일이 이미 없으면(저장소의 `HEAD` 가 `404`) 지운 것으로 세고 `errors` 에 넣지 않습니다
**동작 변경** — 이전 실행이 지우지 못한 blob 을 `orphan`·`sweep` 단계의 끝에 다시 지웁니다. `cas_gc_candidates`·`/_api/gc/candidates` 는 후보 큐에 이런 blob 을 더한 값입니다. `cas_gc_last_reclaimed_blobs{phase="sweep"}` 에는 이전 실행이 남긴 것을 넣지 않습니다
**동작 변경** — GC 가 삭제 전에 지울 키를 DB 에 기록하므로 삭제가 느려집니다. 시험 환경에서 1,000 개마다 약 0.04 ~ 0.06 초 늘었습니다
**운영 조치** — 이전 이미지의 파드가 모두 끝난 뒤 새 파드가 떠야 합니다. `updateStrategy.type` 을 기본값 `Recreate` 로 두십시오. `RollingUpdate` 이면 올리는 동안 위 파일 유실이 다시 생길 수 있습니다
**운영 조치** — 올리기 전에 마지막 GC 실행의 로그에 `GC: 묶음 삭제 요청 실패` 와 `GC: blob 물리 삭제 실패` 가 없는지 보십시오. 이전 이미지가 보낸 삭제가 저장소에 남아 있으면 올린 뒤에 처리되는 것은 막지 못합니다. 있으면 다음 실행이 blob 을 하나 이상 지우고(`deleted_blobs` 1 이상) 그 두 줄 없이 끝난 뒤에 올리십시오
**마이그레이션** — 있음. 이 버전은 마이그레이션 18 을 추가하며, 이미지 `0.1.40` 이하로 롤백할 수 없습니다. **롤백 하한은 `0.1.41` 입니다**
- **영향받는 테이블** — `blobs`(컬럼 하나 추가), `blob_tombstones`(새 테이블)
- **예상 소요시간** — 행 수와 무관하게 바로 끝납니다. 다만 `pg_dump` 처럼 `blobs` 를 오래 읽는 트랜잭션이 있으면 끝날 때까지 기동이 기다리므로 백업 시간을 피하십시오
- **롤백** — `helm rollback` 으로 이전 이미지를 올리면 기동하지 않습니다. `_sqlx_migrations` 의 행을 지우면 기동은 되지만 새 키에 저장된 객체가 `404` 가 되므로 지우지 마십시오. 문제가 생기면 되돌리지 말고 `0.1.41` 이상의 이미지로 올리십시오

**주의** — `blob_tombstones` 의 행을 손으로 지우지 마십시오. 다시 쓰면 안 되는 키의 기록이고, 지우면 위 유실이 다시 생길 수 있습니다. 행이 쌓여도 파일이 남았다는 뜻이 아닙니다. 12 만 행에 약 31 MB 입니다
**설정 키** — 없음
**호환성** — 차트 `0.1.46`(이미지 `0.1.39`) 이하에서 올리면 [0.1.47](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/CHANGELOG.md#0147) 의 변경도 함께 받습니다

## 0.1.47

image: `int2jieun/cas-server:0.1.40`
digest: `sha256:9f15ac2ebf51fea9ce766b0353eed3dd72fa886b3aec4397404fb0e1336c3775`

**동작 변경** — 저장소가 지우지 못하는 blob 하나 때문에 같은 묶음의 나머지가 다음 GC 실행으로 미뤄지지 않습니다. 하나씩 지우다 실패해 미룬 나머지를 `orphan`·`sweep` 단계의 끝에 하나씩 지웁니다. 여기서 3 번 연속 또는 모두 20 번 실패하면 경고 로그 `GC: 하나씩 지우기를 멈춘다` 를 남기고 남은 것을 다음 실행에 넘깁니다. 이렇게 멈춘 실행의 `cas_gc_last_halted` 는 `0` 입니다
**동작 변경** — `orphan` 에서 `DeleteObjects` 요청이 실패한 뒤 단건으로도 지우지 못한 blob 은 다음 `orphan` 의 `DeleteObjects` 요청에 넣지 않고 그 끝에 하나씩 다시 지웁니다. `sweep` 은 전체를 훑으므로 그 blob 도 요청에 넣습니다. 지워질 때까지 `orphan`·`sweep` 실행마다 `errors` 에 세집니다
**동작 변경** — 해시별 경고 로그 `앞선 단건 삭제가 실패해 다음 실행으로 미룬다` 는 그 실행에서 끝내 단건 삭제를 보내지 않은 blob 에만 남습니다. 묶음에서 미룬 것은 `GC: 앞선 단건 삭제가 실패해 묶음의 나머지를 단계의 끝으로 미룬다` 한 줄에 개수(`count`)로 남습니다
**동작 변경** — 객체 `GET`·`HEAD` 응답에 `X-Content-Type-Options: nosniff` 를 싣고, `Content-Type` 이 `application/pdf` 가 아니면 `Content-Security-Policy: sandbox` 도 싣습니다. 브라우저에서 객체 주소로 HTML·SVG 를 직접 열면 그 안의 스크립트가 돌지 않습니다. 내려받기와 PDF 표시는 그대로입니다. 다른 주소의 웹 화면이 `<img>` 로 띄우는 이미지는 `Content-Type` 이 HTML·XML·JSON·`text/plain` 이면 브라우저가 막습니다. `image/*`·`application/octet-stream` 으로 올린 것은 전과 같습니다
**동작 변경** — presigned URL 의 유효 시간(`X-Amz-Expires`)이 7 일(604800 초)을 넘으면 `400 AuthorizationQueryParametersError`, `X-Amz-Date` 가 15 분 넘게 미래이면 `403 RequestTimeTooSkewed` 입니다. 앞의 것은 `cas_authn_fail_total` 의 새 `reason` 값 `presigned_expires_too_long` 으로 셉니다. `auth.anonymousGet: true` 인 배포의 `GET`·`HEAD` 는 해당하지 않습니다
**동작 변경** — `CompleteMultipartUpload` 의 본문은 8 MiB, `PutBucketVersioning` 의 본문은 64 KiB 까지 받고 넘으면 `413 EntityTooLarge` 입니다. 파트 10,000 개의 Complete 본문은 이 안에 듭니다
**동작 변경** — 관리 콘솔(`/_ui`)의 버전 이력 화면에서 객체 키에 든 스크립트가 실행될 수 있던 것을 고쳤습니다
**운영 조치** — 위 해시별 로그의 줄 수로 경보를 걸었거나 실행끼리 맞댄다면 올릴 때 함께 고치십시오. 이미 발급한 7 일이 넘는 presigned URL 은 올린 뒤 거절되므로 다시 발급하십시오
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**(차트 `0.1.44` 이하로 되돌릴 때의 조치는 [0.1.45](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/CHANGELOG.md#0145) 의 운영 조치 그대로입니다)
**설정 키** — 없음
**호환성** — 차트 `0.1.45`(이미지 `0.1.38`) 이하에서 올리면 [0.1.46](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/CHANGELOG.md#0146) 의 변경도 함께 받습니다

## 0.1.46

image: `int2jieun/cas-server:0.1.39`
digest: `sha256:3f1492a8a48b88541be6aa1b5672baee72fc812f2077651319e66934293dca84`

**동작 변경** — GC 실행 하나에서 S3 `DeleteObjects` 요청이 한 번 실패하면(저장소가 거절하거나 `config.s3RequestTimeoutSecs` 안에 끝나지 않으면) 그 실행의 나머지 묶음은 그 저장소에 `DeleteObjects` 를 보내지 않고 blob 하나씩 지웁니다. 재확인과 DB 행 삭제는 그대로 묶음으로 합니다. 경고 로그 `GC: 묶음 삭제 요청 실패 — 하나씩 지운다` 와 `GC: 묶음 삭제 요청 실패 — 이번 실행의 나머지는 하나씩 지운다` 는 실행마다 저장소별로 한 번씩 남습니다(이전에는 앞의 줄이 실패한 묶음마다 남았습니다)
**동작 변경** — 저장소에 보낸 삭제가 하나도 성공하지 못한 묶음이 3 번 이어지면 그 GC 실행은 저장소 삭제를 멈추고 경고 로그 `GC: 저장소 삭제가 3 묶음 연속 실패 — 이번 실행의 물리 삭제를 멈추고 남은 후보는 다음 실행에 넘긴다` 를 남깁니다. 지우지 못한 blob 은 다음 실행이 다시 다룹니다. 같은 실행의 `sweep` 은 돌지 않거나 그 자리에서 끝나고 `purge` 는 돕니다. 실행은 `success` 이고 지우지 못한 수는 `errors` 입니다. 새 게이지 `cas_gc_last_halted` 가 이 멈춤을 `1` 로 보입니다([README 「노출되는 지표」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/README.md#노출되는-지표))
**동작 변경** — `cas_gc_last_ran_at_seconds{phase="sweep"}` 과 `/_api/gc/history`·`/_api/gc/last-result` 의 `phases` 에는 `sweep` 이 끝까지 돈 실행만 `sweep` 으로 들어갑니다. 위 멈춤으로 건너뛰었거나 도중에 끝난 `sweep` 은 들어가지 않고, `sweep` 만 요청한 실행이 멈추면 `phases` 가 빈 값(`""`)입니다. 그 시각에 건 `sweep` 정지 알림은 이런 실행 뒤에도 울립니다
**운영 조치** — 차트 `0.1.45` 의 주의는 `GC: 묶음 삭제 요청 실패` 줄의 `error` 가 시한 초과이면 `config.s3RequestTimeoutSecs` 를 늘리라고 했습니다. 이 버전에서는 늘리지 않아도 됩니다. 그 값은 `HEAD`·단건 `DELETE`·`LIST`·5 MiB 이하 `PUT` 의 시한이기도 해서, 늘리면 저장소가 응답하지 않을 때 그 요청들도 그만큼 기다립니다. 그 줄 때문에만 늘렸다면 기본값 `30` 으로 되돌리십시오
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**(차트 `0.1.44` 이하로 되돌릴 때의 조치는 [0.1.45](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/CHANGELOG.md#0145) 의 운영 조치 그대로입니다)
**설정 키** — 없음
**호환성** — 차트 `0.1.44`(이미지 `0.1.37`) 이하에서 올리면 [0.1.45](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/CHANGELOG.md#0145) 의 변경도 함께 받습니다

## 0.1.45

image: `int2jieun/cas-server:0.1.38`
digest: `sha256:ab69e781ede72640cc5787aa722117e3873b3be7514e7c75f8a2c1ab276a3a3a`

**동작 변경** — GC 의 `orphan`·`sweep` 단계가 blob 을 1,000 개씩 묶어 회수해 크게 빨라졌습니다. S3 모드는 묶음마다 `DeleteObjects` 로 지웁니다
**동작 변경** — 회수 중인 묶음의 blob 과 같은 내용을 올리는 PUT 은 그 묶음이 끝날 때까지 기다립니다(이전에는 blob 하나를 지우는 동안이었습니다)
**동작 변경** — `x-cas-hash` 없이 `config.inlineHashLimitBytes`(기본 256 MiB) 미만으로 올린 PUT 이 같은 내용의 blob 을 찾으면 그 blob 이 기록된 백엔드에 파일이 있는지 확인합니다. 그런 PUT 마다 저장소 조회(S3 모드는 `HEAD`)가 한 번 늘고, 기록된 백엔드가 설정에 없거나 내려가 있으면 `x-cas-hash` PUT 과 같이 `503` 입니다
**동작 변경** — 종료(SIGTERM) 때 진행 중인 GC 묶음을 기존 종료 대기(신호 뒤 55 초) 안에서 끝내고 멈춥니다. 남은 것은 다음 실행이 회수합니다. 멈춘 실행은 `/_api/gc/history` 에 `failed`(`서버 종료 중 — GC 를 멈췄다`)로 남고, 기록 전에 프로세스가 끝나면 `running` 으로 남습니다 — GC 와 겹친 재시작은 실패 기록으로 보입니다
**운영 조치** — 올리기 전에 아래 질의의 `storage_backend_id` 가 `NULL` 이거나 ConfigMap 의 `[[storage_backends]]` id 중 하나인지 확인하십시오. 그 밖의 값을 가리키는 blob 과 같은 내용의 PUT 은 위와 같이 `503` 입니다

  ```sql
  SELECT storage_backend_id, count(*) FROM blobs GROUP BY 1;
  ```

  DB 에 질의하지 않으려면 `GET /_api/backends`(`bucket` 이 `*` 인 `ListBuckets` 권한)로 갈음할 수 있습니다. `backend_type` 이 `unknown` 인 항목의 `blob_count` 가 `0` 이 아니면 위 경우입니다

**운영 조치** — 차트 `0.1.44`(이미지 `0.1.37`) 이하로 되돌릴 때, 이 버전에서 돈 GC 실행 중 `/_api/gc/history` 에 `status` 가 `failed`·`running` 이거나 `errors` 가 `0` 이 아닌 것이 있으면, **되돌리기 전에 이 버전에서 `sweep` 단계를 한 번 돌리고 그 실행이 `success`·`errors: 0` 인 것을 확인하십시오**(`POST /_internal/gc?phases=sweep`, [README 「GC 단계와 두 CronJob」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/README.md#gc-단계와-두-cronjob)). 그러지 않으면 되돌린 버전에서 그 blob 과 같은 내용을 다시 올린 PUT 이 `200` 을 받고도 GET 이 `404` 일 수 있습니다
**주의** — `DeleteObjects` 요청 전체가 실패하거나(저장소가 지원하지 않는 경우 등) 그 요청이 `config.s3RequestTimeoutSecs`(기본 30 초) 안에 끝나지 않으면, 묶음마다 경고 로그 `GC: 묶음 삭제 요청 실패 — 하나씩 지운다` 를 남기고 그 묶음의 저장소 삭제를 blob 하나씩 합니다. 그동안 그 묶음의 blob 과 같은 내용을 올리는 PUT 은 묶음이 끝날 때까지 기다립니다. 그 로그의 `error` 가 시한 초과이면 `config.s3RequestTimeoutSecs` 를 늘리십시오
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**(되돌리기 전 조치는 위 운영 조치)
**설정 키** — 없음
**호환성** — 차트 `0.1.43`(이미지 `0.1.36`) 이하에서 올리면 [0.1.44](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/CHANGELOG.md#0144) 의 변경도 함께 받습니다

## 0.1.44

image: `int2jieun/cas-server:0.1.37`
digest: `sha256:3966a6e526496b90ef91d882fa41b0ec450f39f58c215b463a7bec07474c462b`

**동작 변경** — S3 모드의 큰 객체 `GET` 이 도중에 끊기지 않습니다. 이전에는 S3 요청마다 30 초 전체 시한이 걸렸고, 이제 본문은 `config.s3ReadIdleTimeoutSecs`(기본 60 초) 동안 바이트가 오지 않을 때만 끊습니다
**동작 변경** — 요청 시한이 바뀌었습니다. `config.requestTimeoutSecs` 는 본문을 받는 요청이면 마지막 본문 바이트부터 재고(큰 단일 PUT 이 본문 수신 중에 끊기지 않습니다), 요청 시작부터 응답 헤더까지의 절대 상한 `config.requestMaxSecs`(기본 `3600`)가 새로 생겼습니다. 응답 본문을 `config.requestTimeoutSecs` 이상 전혀 가져가지 않으면 그 응답을 오류로 끝냅니다(느리게라도 읽으면 끊지 않습니다). `408` 은 새 지표 `cas_request_timeout_total{reason}` 으로 셉니다. [README 「큰 업로드와 시한」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/README.md#큰-업로드와-시한)
**동작 변경** — `CompleteMultipartUpload` 가 S3 처럼 검증 뒤 바로 `200` 을 보내고, 조립하는 동안 공백을 보내다가 `<CompleteMultipartUploadResult>` 또는 `<Error>`(`InternalError`·`SlowDown`)로 끝납니다. **상태 코드만 보고 본문을 읽지 않는 클라이언트는 실패를 성공으로 오인합니다**(AWS SDK·CLI 는 본문을 읽습니다). 이 실패는 HTTP 지표·요청 로그에 `200` 으로 남고 새 지표 `cas_mpu_complete_total{result!="ok"}` 로 보입니다. 끊긴 Complete 를 같은 내용으로 다시 보내면 진행 중인 조립에 합류하고, 성공 뒤 15 분 안이면 같은 결과를 받습니다. [README 「큰 업로드와 시한」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/README.md#큰-업로드와-시한)
**동작 변경** — Complete 검증이 S3 와 같아졌습니다. 경로의 bucket·key 가 업로드와 다르면 `404 NoSuchUpload`, 없는 파트·ETag 불일치는 `400 InvalidPart`, 순서가 어긋나거나 중복된 파트는 `400 InvalidPartOrder`, 빈 목록·`PartNumber` 없는 `<Part>` 는 `400 MalformedXML` 입니다. 이전에는 key·ETag 불일치와 순서·중복을 무시하거나 정렬해 완료했고, 없는 파트는 `500` 이었습니다. 파트가 저장소에서 사라져 실패한 조립은 5 분 동안 같은 파트 목록의 Complete 재시도에 `400 InvalidPart` 로 답합니다(백엔드가 하나이거나 버킷이 핀된 경우)
**동작 변경** — S3 모드에서 Complete 가 조립하는 도중 같은 번호의 파트를 다시 올리면 객체가 내용과 다른 해시 키로 저장될 수 있던 결함을 고쳤습니다(`0.1.36` 이하). 이제 그런 Complete 는 `<Error>InternalError` 로 끝나고 재시도가 새 파트로 다시 조립합니다
**동작 변경** — 멈춘 조립에 상한이 생겼습니다. 저장소에서 `config.s3ReadIdleTimeoutSecs` 동안 진행이 없거나 커밋 단계가 기본 300 초를 넘으면 Complete 는 `<Error>InternalError` 로 끝납니다(SDK 가 재시도합니다)
**동작 변경** — Complete 는 조립하는 동안 `config.maxConcurrentUploads` 한 자리와 「가장 큰 파트 + 16 MiB(객체 크기의 1/9000 이 더 크면 그 값)」의 업로드 예산을 차지합니다(이전에는 고정 5 MiB). 차 있으면 `503 SlowDown` 이니 재시도하십시오. [README 「주요 values」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/README.md#주요-values)
**동작 변경** — 조립 중의 `AbortMultipartUpload` 는 최대 5 초 기다린 뒤 답합니다(조립이 성공했으면 `404 NoSuchUpload`, 실패했으면 `204`, 아직이면 `503 SlowDown` 이고 아무것도 지우지 않습니다). Abort 의 bucket·key 가 업로드와 다르면 `404 NoSuchUpload` 입니다. 성공한 Complete 뒤에는 파트 정리가 끝날 때까지 그 업로드가 `ListMultipartUploads` 에 남고, 성공 뒤 15 분 동안 그 업로드의 `UploadPart` 는 `404 NoSuchUpload` 입니다
**동작 변경** — 종료(SIGTERM) 뒤 진행 중인 요청과 조립을 55 초까지 기다리고, 남은 연결을 끊고 종료합니다(`terminationGracePeriodSeconds` 60 안). 신호 뒤에는 새 연결을 받지 않고, 새 조립을 시작하는 Complete 는 `503 SlowDown` 입니다
**동작 변경** — 없는 버킷의 `HEAD /{bucket}` 이 `404` 입니다(이전에는 `200`). `x-cas-hash` 가 64 자 hex 가 아니면 본문을 읽기 전에 `400 InvalidDigest` 입니다
**동작 변경** — `metadataConfiguration`·`metadataInventoryTable`·`metadataJournalTable` 서브리소스가 붙은 오브젝트 `PUT`·`DELETE` 와 버킷 `DELETE` 를 `501 NotImplemented` 로 거절합니다. **`0.1.36` 이하는 이 요청을 서브리소스 없는 요청으로 처리해 객체를 덮어쓰거나 객체·빈 버킷을 지웠습니다**
**동작 변경** — S3 모드에서 파트 크기가 2 의 거듭제곱 KiB(AWS CLI·boto3 기본 8 MiB)인 파트 객체에 사용자 메타데이터 `x-amz-meta-cas-*` 가 붙습니다(저장소가 거절하면 빼고 다시 올립니다). 새 지표 `cas_mpu_hash_combine_total` 은 관찰용이며 저장되는 데이터·ETag·응답은 바뀌지 않습니다
**운영 조치** — `extraEnv` 에 `AWS_TIMEOUT` 을 넣어 두었다면 빼십시오. 큰 `GET` 이 끊기던 원인이 없어져 더 필요하지 않고, 남겨 두면 작은 S3 요청과 응답 헤더 대기에만 쓰입니다. 시한을 바꾸려면 `config.s3RequestTimeoutSecs`·`config.s3ReadIdleTimeoutSecs` 로 정하십시오. [README 「주요 values」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/README.md#주요-values)
**운영 조치** — `config.requestTimeoutSecs` 를 `0` 이나 `3600` 초과로 두었다면, 이제 `config.requestMaxSecs`(기본 `3600`)에서 끊기므로 그 값도 정하십시오
**운영 조치** — Complete 실패 경보에 `cas_mpu_complete_total{result!="ok"}` 를 더하십시오. 헤더 뒤 실패는 HTTP 상태로 보이지 않고, 헤더 전 오류(`400`·`404`·`503`)는 지금처럼 HTTP 상태로만 보입니다
**운영 조치** — `storage.mode: s3` 이면 오브젝트 스토리지 버킷에 `AbortIncompleteMultipartUpload` lifecycle 규칙을 두십시오. 종료 기한(신호 뒤 55 초)에 끊기거나 파드가 강제 종료된 쓰기가 남긴 미완료 멀티파트는 그 규칙만 치웁니다. [README 「오브젝트 스토리지 lifecycle 규칙」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/README.md#오브젝트-스토리지-lifecycle-규칙-s3-모드)
**주의** — Complete 성공 뒤 파트 정리 중에 파드가 재시작했거나 정리가 실패하면, 같은 Complete 재시도가 `<Error>InternalError` 다음 `400 InvalidPart` 로 멈출 수 있습니다. 객체는 이미 커밋되어 온전하니 `HeadObject` 로 확인하십시오. [README 「큰 업로드와 시한」](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/README.md#큰-업로드와-시한)
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — `config.requestMaxSecs`(기본 `3600`), `config.s3ReadIdleTimeoutSecs`(기본 `60`), `config.s3RequestTimeoutSecs`(기본 `30`) 추가. 셋 다 `0` = 끔이지만 운영에서 끄지 마십시오. `0.1.36` 이하 이미지는 이 키를 무시합니다
**호환성** — 차트 `0.1.42`(이미지 `0.1.35`) 이하에서 올리면 [0.1.43](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/CHANGELOG.md#0143) 의 변경도 함께 받습니다. 이미지 `0.1.36` 으로 되돌리면 위 메타데이터 서브리소스 쓰기가, `0.1.36` 미만으로 되돌리면 파괴적인 서브리소스 쓰기가 모두 다시 열립니다

## 0.1.43

image: `int2jieun/cas-server:0.1.36`
digest: `sha256:9d1d1231a0f88aa02263288b22ee252487c9f441cb1d354f2eec8da2b05f9644`

**동작 변경** — 객체 `PUT`·`DELETE` 와 버킷 `DELETE` 에 지원하지 않는 S3 서브리소스가 붙은 요청은 `501 NotImplemented` 이고 아무것도 바꾸지 않습니다 — `PutObjectTagging`·`PutObjectAcl`·`PutObjectRetention`·`PutObjectLegalHold`·`DeleteObjectTagging`·`DeleteBucketLifecycle`·`DeleteBucketPolicy`·`DeleteBucketTagging`·`DeleteBucketCors` 등과, 쿼리로 보낸 `x-amz-copy-source`. **이전 이미지는 이 요청들에 `200`·`204` 로 응답하면서 객체를 요청 본문으로 덮어쓰거나, 객체 또는 빈 버킷을 지웠습니다**
**운영 조치** — 위 API 를 부른 적이 있으면 그 객체와 버킷이 온전한지 확인하십시오
**주의** — `501` 은 HTTP 지표에서 5xx 로 셉니다
**주의** — 버킷 `PUT` 의 서브리소스(`PutBucketPolicy`·`PutBucketLifecycleConfiguration` 등)는 이 이미지에서도 아무것도 설정하지 않고 `200` 입니다. `UploadPartCopy` 는 지원하지 않습니다 — 원본을 복사하지 않고 빈 파트를 저장하므로, 그 파트로 완료하면 0 바이트 객체가 됩니다. 둘 다 [아키텍처 5.4](https://github.com/int2nexus/cas-server/blob/cas-server-0.1.48/charts/cas-server/docs/architecture.md) 에 적었습니다
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — 없음

## 0.1.42

image: `int2jieun/cas-server:0.1.35`
digest: `sha256:07a514bfe27545dd9f81b5f8d93cbc8694c879934264abd813fbcee3a52397ad`

**동작 변경** — presigned 요청의 `X-Amz-Expires` 가 범위를 벗어나게 크면 `400` 입니다. 이전에는 그 요청이 서버에서 패닉해 응답 없이 연결이 끊겼습니다(프로세스는 유지)
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — 없음

## 0.1.41

image: `int2jieun/cas-server:0.1.34`
digest: `sha256:5e4b3b2316c25036ee3698b20f265e361dccc84f546a8b04dfb8aa577b3056a1`

**동작 변경** — 없음. `caFile` 을 쓰지 않으면 이전과 같습니다
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — `auth.oidc.issuers[].caFile`, `auth.oidc.caCerts` 추가
**호환성** — `caFile` 은 이미지 `0.1.34` 이상에서 동작합니다. 그 이하 이미지는 이 키를 무시하고 기본 신뢰 저장소로만 조회합니다

**추가로 CA 를 줄 수 있습니다.**

사내 CA 가 서명한 IdP 의 JWKS 를 가져올 때 씁니다. `auth.oidc.caCerts` 에 PEM 을 넣으면
`/etc/cas/oidc-ca/<파일 이름>` 에 마운트되고, 발급자 항목의 `caFile` 이 그 경로를 가리킵니다.
그 CA 는 그 발급자의 JWKS 조회에만 더해지며 기본 신뢰 저장소를 대체하지 않습니다. 쓰는 법은
README 「STS 임시 자격증명」에 있습니다.

`caFile` 이 `/etc/cas/oidc-ca/` 아래를 가리키는데 `caCerts` 에 그 이름이 없으면 렌더가 실패합니다.

## 0.1.40

image: `int2jieun/cas-server:0.1.33`
digest: `sha256:8b521c42a1ec2e3ea8c8e03a0b8b639599037d09523e5c2774a10b3059a1eabf`

**동작 변경** — `CopyObject` 의 `x-amz-copy-source` 해석을 고쳤습니다(아래). 로그는 `config.logFormat` 기본값 `text` 에서 이전과 같습니다
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — `config.logFormat` 추가(`text`·`json`, 기본 `text`)

**`CopyObject` 의 소스를 S3 와 같이 해석합니다.**

- `x-amz-copy-source: /bucket/key?versionId=X` 가 그 버전을 복사합니다. 이전에는
  `?versionId=X` 까지 key 로 보아 `404` 였습니다.
- 소스 `GetObject` 인가를 **복사하는 key 전체**로 판정합니다. 이전에는 key 에 `%3F`(`?`)가
  있으면 그 앞까지만 인가해, prefix 에 `?` 가 든 `deny` 정책을 복사로 우회할 수 있었습니다.
  prefix 에 `?` 가 없는 정책의 판정은 이전과 같습니다.
- `?versionId=` 와 `x-amz-copy-source-version-id` 를 함께 주고 값이 다르면 `400` 입니다.
- `?` 뒤가 `versionId=<값>` 하나가 아니면 `400` 입니다. key 안의 `?` 를 `%3F` 로 인코딩하지 않고
  보내면 이제 `400` 입니다 — 이전에는 key 로 받았습니다.
- 디코드 결과가 UTF-8 이 아닌 소스(`%FF` 등)는 `400` 입니다. 그런 key 는 만들어질 수 없습니다.

**로그를 JSON 으로 낼 수 있습니다.**

`config.logFormat: json` 이면 한 줄에 JSON 객체 하나로 냅니다. 색 코드가 없고, 요청 span
필드(`method`·`uri`·`request_id`·`key_id`)는 `span` 객체에 실립니다. 줄의 모양은 README
「로그」에 있습니다. 이미지 `0.1.32` 이하는 이 키를 무시하고 `text` 로 냅니다.

`text` 의 색 코드는 이미지 `0.1.32` 이하에서도 `extraEnv` 에 `NO_COLOR=1` 을 넣어 끌 수 있습니다.
README 「로그」에 함께 적었습니다.

## 0.1.39

image: `int2jieun/cas-server:0.1.32`
digest: `sha256:a3d99835e0106dadcd6aef216ee0c2a5707947f19c52c8460823d4a92a076855`

**동작 변경** — `storage.mode: s3` 에서 `x-cas-hash` 를 실은 5 MiB 이하 업로드를 오브젝트 스토리지에 단일 `PutObject` 로 보냅니다. 이전엔 크기와 무관하게 멀티파트(3 회)였습니다
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — 없음
**주의** — SigV4 서명을 직접 구성하는 클라이언트를 위해 canonical URI 규약을 usage.md 에 명문화했습니다. 서버 동작은 이전과 같습니다

**작은 `x-cas-hash` 업로드가 단일 PUT 으로 나갑니다.**

`storage.mode: s3` 에서, `x-cas-hash` 헤더를 실었고 `Content-Length` 가 5 MiB 이하인
업로드는 오브젝트 스토리지에 `PutObject` 한 번으로 저장됩니다. `0.1.31` 이하는 크기와
무관하게 멀티파트(Create·UploadPart·Complete 세 번)로 보냈습니다.

저장 결과·해시·`x-cas-already-existed` 응답은 모두 같습니다 — 바뀌는 것은 오브젝트
스토리지에 나가는 API 호출 수뿐입니다. 그 스토리지의 요청 수 과금이나 접근 로그를 보고
있다면 작은 업로드에서 호출이 줄어든 형태로 보입니다. 조치할 것은 없습니다.

**canonical URI 규약을 usage.md 에 문서화했습니다.**

서버가 서명 대조에 쓰는 canonical URI 규칙(경로 세그먼트마다 한 번 디코드한 뒤 RFC 3986
unreserved 밖을 대문자 `%XX` 로 인코딩, `/` 보존, 점·빈 세그먼트 미정규화, 이중 인코딩
없음)을 usage.md 의 「서명을 직접 만들 때 — canonical URI」 절에 적었습니다.

AWS SDK·AWS CLI·`requests-aws4auth` 를 쓰면 무관하고, SigV4 를 직접 구성하는 클라이언트만
해당합니다. **서버 동작은 `0.1.31` 이하와 같습니다 — 늘어난 것은 문서뿐입니다.**

## 0.1.38

image: `int2jieun/cas-server:0.1.31`
digest: `sha256:7bacb1ac26aa71b6fbfd65d9dea00162194fca727f1ff59e1af54dd96d1ee69b`

**동작 변경** — ⑴ 헤더로 SigV4 서명한 요청에 `x-amz-content-sha256` 이 없거나 비어 있으면 `400 InvalidRequest` 입니다. ⑵ 오브젝트 스토리지가 응답하지 않을 때 쓰기·복사가 `500` 대신 `503` 입니다. ⑶ `storage.mode: nfs` 이고 `storage.nfs.backends` 가 둘 이상인 배포에서 블롭의 위치 판정이 달라집니다
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — 없음
**운영 조치** — `cas_sigv4_payload_hash_fallback_total` 이 없어집니다. 그 시계열에 `absent()` 알림을 걸어 두었다면 지우십시오 (⑷)

**⑴ `x-amz-content-sha256` 이 필수가 됐습니다.**

헤더로 SigV4 서명하는 요청은 그 헤더를 실어야 합니다. 없거나 비어 있으면
`400 InvalidRequest` 이고 본문이 그 헤더 이름을 말합니다. `0.1.30` 이하는 없으면
`UNSIGNED-PAYLOAD` 로 보고 통과시켰습니다.

AWS SDK · AWS CLI · `curl --aws-sigv4` · `requests-aws4auth` 는 이 헤더를 싣습니다.
**SigV4 를 직접 구현한 클라이언트는 확인하십시오** — 정경화에 `UNSIGNED-PAYLOAD` 를 쓰면서
헤더를 싣지 않던 클라이언트는 `0.1.30` 이하에서 통과했고 이 판부터 `400` 입니다.

presigned URL 은 규격이 payload hash 를 `UNSIGNED-PAYLOAD` 로 못박고 있어 그 헤더가
오지 않는 것이 정상이고, 이 거절의 대상이 아닙니다.

`auth.anonymousGet: true` 인 동안에는 객체 `GET`·`HEAD` 가 이 거절을 받지 않습니다 —
그 경로는 인증 결과와 무관하게 통과하므로
`cas_anonymous_get_total{reason="signed_invalid", cause="missing_payload_hash"}` 에만
남습니다. 내리면 그때부터 `400` 입니다.

`cas_authn_fail_total` 에 `reason="missing_payload_hash"` 가 생깁니다.
**`malformed_header` 와 함께 `400` 이라**, 그 카운터를
`axum_http_requests_total{status="403"}` 과 맞대실 때는 그 둘과 `other`(5xx)를 빼고
세십시오.

**⑵ 오브젝트 스토리지가 응답하지 않을 때 `503` 입니다.**

`storage.mode: s3` 인 배포에 **백엔드가 하나여도** 해당합니다. 블롭이 있는지 확인하는
조회가 실패하면 — 오브젝트 스토리지가 불통이거나 자격증명·권한이 어긋났을 때입니다 —
`500 InternalError` 대신 `503 ServiceUnavailable` 이 나갑니다. 쓰기(PUT·멀티파트 완료)와
`CopyObject` 의 소스 재확인이 이 경로입니다.

AWS SDK 는 `503` 을 재시도 대상으로 보고 `500` 은 그렇지 않으므로, **일시적인 불통에서
클라이언트가 스스로 회복합니다.** 5xx 알림을 걸어 두었다면 `503` 이 늘고 `500` 이 주는
형태로 보입니다.

**⑶ 블롭의 위치 판정이 기록된 백엔드를 따릅니다.**

`storage.mode: nfs` 이고 `storage.nfs.backends` 가 둘 이상인 배포에만 해당합니다
(`storage.mode: s3` 는 이 차트가 백엔드를 하나만 렌더하므로 전후가 같습니다).

블롭이 어디 있는지를 요청마다 고른 백엔드가 아니라 **그 블롭에 기록된 백엔드**로
판정합니다. 버킷을 백엔드에 핀하지 않아도 `x-cas-hash` 업로드의 본문 건너뜀이
일관되게 동작합니다.

**그 대신 기록된 백엔드가 내려가 있거나 `storage.nfs.backends` 에서 빠져 있으면 그 블롭에
대한 쓰기가 `503` 입니다.** `0.1.30` 이하는 다른 백엔드에 써서 `200` 을 돌려줬고, 그렇게
생긴 사본은 추적되지 않았습니다. **백엔드를 정리할 때는** 그 백엔드에 기록된 블롭이 남아
있는지 먼저 보십시오 — 항목만 지우면 그 블롭에 대한 쓰기가 영구히 `503` 입니다.

**바뀐 것은 블롭의 위치 판정뿐입니다** — 멀티파트 업로드의 파트는 아직 요청마다 백엔드를
다시 고르므로, 백엔드가 둘 이상이면 버킷을 백엔드에 핀하십시오.

**⑷ `cas_sigv4_payload_hash_fallback_total` 이 없어집니다.**

⑴ 로 그 값이 오를 수 있는 경로가 사라졌습니다. `0.1.30` 문서가 이 시계열에
`absent()` 를 걸어도 된다고 적었으므로, **걸어 두었다면 지우십시오 — 지우지 않으면
영원히 발화합니다.** 그 자리는 `cas_authn_fail_total{reason="missing_payload_hash"}` 이고
기동 직후 `0` 으로 등록되므로 `absent()` 를 그대로 옮길 수 있습니다.

시리즈 수는 그대로입니다 — 3 개(`cas_sigv4_payload_hash_fallback_total` 3 평면)가
빠지고 3 개(`cas_authn_fail_total` 3 평면 × 새 `reason` 1)가 생깁니다.

## 0.1.37

image: `int2jieun/cas-server:0.1.30`
digest: `sha256:da95c5f70d5b31de43d350ebc55895d6bc9f79d552cf6c98eaa6c1d5e761a6d2`

**동작 변경** — 설치 후 안내(NOTES)의 Pod 조회 명령이 `nameOverride` 를 반영합니다. 그 값을 쓰는 배포에서는 지금까지 그 명령이 조용히 빈 결과였습니다. 이미지의 요청 판정·응답과 렌더되는 쿠버네티스 오브젝트는 그대로입니다
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — `gc.automountToken` 을 추가했습니다 (기본 `null` = `serviceAccount.automountToken` 상속)

**⑴ `403` 의 원인을 가르는 지표가 생겼습니다. `auth.anonymousGet` 을 내려도 사라지지
않습니다.**

`cas_anonymous_get_total` 은 설계상 `anonymousGet` 을 내리면 **시리즈째 사라집니다**
(존재가 「익명 읽기가 열려 있다」를 뜻해야 하기 때문입니다). 그래서 닫은 뒤 남은 `403` 을
원인별로 가를 수단이 없었습니다. 아래 셋은 **설정과 무관하게 기동 직후 `0` 으로 등록**되며
사라지지 않습니다. 모든 배포에서 시리즈가 51 개 늘어납니다(`cas_authn_fail_total` 3 평면 ×
11 원인, `cas_authz_deny_total` 액션 15, `cas_sigv4_payload_hash_fallback_total` 3 평면).

```
cas_authn_fail_total{plane,reason}          인증 실패. plane 은 s3·admin·gc
cas_authz_deny_total{action}                인증은 통과했고 정책이 막음
cas_sigv4_payload_hash_fallback_total{plane}  아래 ⑵
```

`axum_http_requests_total{status="403"}` 하나에 뭉쳐 보이던 「자격증명이 없다」·「폐기한
키를 아직 쓴다」·「presigned 가 만료됐다」·「정책이 좁다」가 이것으로 갈립니다. 쿼리와
증상별 대응은 README 「`anonymousGet` 을 끈 뒤 남은 `403` 을 가르는 방법」에 있습니다.
맞대실 때 둘을 빼십시오 — `reason="malformed_header"` 는 `400` 이고, STS(`POST /`)의 `403`
은 이 둘이 아니라 `cas_sts_reject_total{reason}` 에 잡힙니다. GC CronJob 의 Bearer 토큰이
틀린 것은 `401` 이라 여기 들어오지 않습니다.

**403 을 받은 요청자는 로그로 찾습니다.** 지표에는 출발지를 라벨로 두지 않습니다(값이
끝없이 늘어나기 때문입니다). 대신 `authn fail` · `admin authn fail` 줄과 `anonymous GET` 의
`unsigned` · `signed_invalid` 줄에 **`peer`(TCP 출발지)와 `ua`(User-Agent)** 를 실었고,
`RUST_LOG=info` 에서 보입니다.
정책 거절 줄에는 둘이 없고 `key_id` 로 찾습니다. `peer` 는 서버가 받은 연결의 출발지라
**NAT·프록시를 거치면 그 주소**입니다(README 같은 절).

**⑵ `x-amz-content-sha256` 없이 서명한 요청을 셉니다.** 서버는 그 헤더가 없으면 payload
hash 를 `UNSIGNED-PAYLOAD` 로 폴백합니다. 그 폴백에 **기대어 통과한** 요청이
`cas_sigv4_payload_hash_fallback_total` 입니다. 지금은 세기만 하고 동작은 그대로입니다 —
0 이 아닌 배포가 있는지 보고 나서 거절 여부를 정하겠습니다. presigned 는 규격상 그 헤더가
없으므로 세지 않고, 헤더가 없어 서명이 어긋난 요청은 이미 `403` 이라 세지 않습니다.
**`auth.anonymousGet: true` 인 배포에서는 객체 `GET`·`HEAD` 도 세지 않습니다** — 그 경로는
서명이 있어도 인증 판정 없이 통과하므로, 그 배포에서 이 값이 `0` 이어도 객체 읽기
클라이언트가 폴백에 기대지 않는다는 뜻은 아닙니다.

**⑶ 콘솔 Keys 탭이 템플릿 키에 매핑된 STS 신원을 함께 보여 줍니다.** 「이 템플릿을 지워도
되나」를 키 목록에서 바로 판단하실 수 있습니다 — 지금까지는 관리 API 둘(`access-keys` 와
`sts-identities`)을 `template_key_id` 로 손수 조인해야 했습니다. 매핑이 하나도 없는 템플릿
키와, **쓸 수 없는 템플릿을 가리키는 매핑**도 함께 표시됩니다 — 그 신원의 STS 요청은
`template_unusable` 로 거절됩니다. 폐기된 템플릿을 가리키는 매핑은 기본 화면(활성만)에서
목록 위 경고로, 만료된 템플릿은 그 카드의 신원 칸에서 나옵니다. 서버 응답과 권한은
그대로이고 화면만 바뀝니다.

**⑷ GC CronJob 의 토큰 자동 마운트를 따로 끌 수 있습니다.** `gc.automountToken` 입니다.
`auth.oidc.issuers` 에 `jwksAuth: serviceaccount` 를 쓰면 서버 쪽은
`serviceAccount.automountToken: true` 가 필요한데, `curl` 로 GC 엔드포인트를 치기만 하는
CronJob 까지 함께 켜졌습니다. **기본값 `null` 은 지금까지와 같이
`serviceAccount.automountToken` 을 따릅니다** — 기존 배포의 렌더 결과는 바뀌지 않습니다.
`false` 와 `null` 은 다릅니다(`false` 는 명시적으로 끄는 것입니다). `fullSweep` CronJob
에도 걸립니다.

**주의** — **`0.1.36` 의 README·`values.yaml` 은 「`x-cas-hash` 를 준 업로드는 BLAKE3 로
이미 대조됩니다」라고 적었습니다. 중복 적중에서는 사실이 아닙니다.** `x-cas-hash` 를
선언했고 그 해시의 블롭이 이미 있으면(DB 기록과, 그 요청에 배정된 백엔드의 스토리지
양쪽), 서버는 본문을 읽지 않고
완료하므로 BLAKE3 도 `config.integrityCheck` 의 대조도 돌지 않습니다. 처음 보는 해시면
본문을 읽으므로 둘 다 돕니다. `x-cas-hash` 를 보내지 않는 업로드는 중복제거되어도 대조가
돌므로, `cas_blob_dedup_total` 을 「대조가 건너뛰어지는 비율」로 읽으시면 안 됩니다. 판정은
`storage.mode` 와 무관합니다(로컬 FS 는 파일, S3 는 `HEAD`). 건너뛰는 업로드까지 덮으시려면
클라이언트가 체크섬을 함께 선언해야 합니다. README 「종단 무결성 대조」와 `values.yaml` 의
`config.integrityCheck` 주석을 고쳤습니다.

**주의** — **STS 컷오버 게이트를 `cas_sts_issue_total{result="issued"}` 로 만들지
마십시오.** 같은 `(issuer, subject)` · 같은 템플릿에 살아 있는 세션이 있으면 서버가 그것을
그대로 돌려주고 `result="reused"` 로 셉니다. 워크로드가 정상 동작 중인데도 `issued` 는
움직이지 않으므로 **정상을 실패로 읽게 됩니다.** 성공 신호는 `issued + reused` 입니다.
재사용은 이미 README 에 적혀 있던 동작이고, 그것이 컷오버 판정에 주는 영향을 처음
적습니다. 경계는 남은 수명 **900 초 초과**입니다 — `0.1.36` README 는 「900초 이상」으로
적었습니다. 차트·이미지 동작은 그대로입니다.

**주의** — **`serviceAccount.automountToken` 의 설명이 틀린 말을 하고 있었습니다.**
`0.1.36` 의 `templates/deployment.yaml` 주석(`helm get manifest` 로 보입니다)은 「이 서버는
쿠버네티스 API 를 부르지 않는다 … IRSA/Workload Identity 를 쓰는 경우에만 true 가 필요하다」로
`auth.oidc.issuers` 의 `jwksAuth: serviceaccount` 경우가 빠져 있었습니다. `values.yaml`·README
는 그 경우를 적으면서도 「이 서버는 쿠버네티스 API 를 부르지 않는다」로 시작해 스스로
어긋났습니다. 세 곳 모두 고쳤습니다. 설명만 바뀌고 값은 그대로입니다.

**주의** — `aws-chunked` 요청의 **트레일러 체크섬은 이미지 `0.1.29` 부터 대조됩니다.**
`0.1.36` README 의 lifecycle 절이 「읽고 버립니다」로 남아 있었습니다. 청크 서명은 검증하지 않습니다.

**주의** — `axum_http_requests_pending` 의 라벨은 **`endpoint`/`method` 뿐입니다.**
`status` 로 묶는 대시보드 쿼리는 빈 결과가 됩니다. `axum_http_requests_total` 과
`_duration_seconds` 에는 `status` 가 붙습니다. `0.1.36` README 의 지표 절은 셋 다 `status` 를
단다고 적었습니다.

**주의** — **목록 페이지네이션은 V2 형태만 지원합니다.** 응답이 `NextContinuationToken` 만
싣고 `NextMarker` 를 싣지 않으며 요청의 `marker` 도 읽지 않으므로, `ListObjects`(V1)로
페이지를 넘기는 클라이언트는 오류 없이 첫 페이지에서 멈추거나 같은 페이지를 반복합니다.
`start-after` 와 `encoding-type` 도 거절하지 않고 무시하므로 **오류 없이 다른 결과**가
됩니다. 키에 XML 1.0 이 금지하는 문자(탭·개행·CR 을 뺀 C0 제어문자, `U+FFFE`·`U+FFFF`)가
있으면 목록에서 원문을 되찾을 수 없고 `ListObjectVersions` 의 해당 페이지가 건너뛰어집니다. 차트 동작은 그대로이고 지금까지 적히지 않았던 제약입니다 —
`docs/architecture.md` 의 「목록 API 의 제약」에 넣었습니다.

**주의** — `config.presignedRedirectSecs` 를 켜면 **`GET` 이 본문이 아니라 `307`** 이고
Location 이 오브젝트 스토리지를 직접 가리킵니다. 그 URL 은 유효 시간 동안 CAS 인가를
거치지 않고, 클라이언트가 스토리지 엔드포인트에 직접 닿아야 하며, Range 도 스토리지가
처리합니다. 기본값 `0`(비활성)은 그대로입니다 — 켤 때 볼 것을 `values.yaml` 주석에
적었습니다.

**주의** — 에러 코드 표(`docs/architecture.md` 6장)에 넷을 넣었습니다. `enforce` 에서 나는
`XAmzContentSHA256Mismatch` · `XAmzContentChecksumMismatch`(400), `aws-chunked` 요청에
`x-amz-decoded-content-length` 가 없을 때의 `MissingContentLength`(411), 그리고 같은
`(issuer, subject)` 의 STS 신원 매핑을 다시 등록할 때의 `Conflict`(409)입니다.
**마지막 것은 매니페스트를 재적용하는 구성에서 정상 동작입니다** — 실패로 다루지 마십시오.

## 0.1.36

image: `int2jieun/cas-server:0.1.29`
digest: `sha256:10206494007aef5082f5be94acafca4696fdc1bdbf2e326b0a885bdc94b00fde`

**동작 변경** — `GET /_api/gc/orphan-count` 가 `410 Gone` 입니다. 값을 내지 않습니다
**마이그레이션** — 없음. **롤백 하한은 `0.1.28` 그대로입니다**
**설정 키** — `config.integrityCheck` 를 추가했습니다 (`off`|`log`|`enforce`, 기본 `log`)

**⑴ `orphan-count` 폐기 완료.** 이미지 `0.1.26` 부터 `Deprecation` 헤더로 고지해 온
경로입니다. 이제 값을 내지 않고 `410` 이며, 본문에 사유와 대체 경로가 실립니다. 대체는
`GET /_api/gc/candidates` 입니다.

**두 값은 서로를 포함하지 않으므로 이전 값과 비교하지 마십시오** — 후보에는 있는데 고아가
아닌 것이 있고, 고아인데 후보에 없는 것도 있습니다.

라우트와 인가는 그대로입니다. 토큰 없이 부르면 `410` 이 아니라 `401` 이고, 콘솔은 이 경로를
쓰지 않으므로 화면은 그대로입니다.

**⑵ 종단 무결성 대조가 들어갑니다 — 기본 `log` 라 업로드는 거절되지 않습니다.**
클라이언트가 선언한 체크섬을 서버가 받은 바이트와 대조합니다. 대상은 서명된
`x-amz-content-sha256`(실제 hex 일 때만)과 `aws-chunked` 트레일러 체크섬입니다.
트레일러는 `crc32` · `crc32c` · `crc64nvme` · `sha256` 을 셉니다 — **`boto3` 기본
(`crc32`)과 AWS CLI v2 기본(`crc64nvme`)이 전부 포함됩니다.** AWS CLI 의 `UNSIGNED-PAYLOAD` 는 대조할 값이 없어 그대로 통과합니다.

기본값에서는 **세고 기록만 합니다** — `cas_integrity_mismatch_total{source}` 와 서버 로그의
`체크섬 불일치` 줄입니다. `enforce` 로 올리면 `400` 으로 거절합니다
(`XAmzContentSHA256Mismatch` / `XAmzContentChecksumMismatch`).

**어느 경로가 검사되는지는 전송 방식으로 갈립니다.** 같은 클라이언트라도 다릅니다.

```
평문 HTTP    x-amz-content-sha256 에 실제 해시가 실린다        → 대조됨
             단, UNSIGNED-PAYLOAD 를 선언하면 대조할 값이 없다 → 통과
TLS          aws-chunked 트레일러로 온다                        → 대조됨
헤더 형태    x-amz-checksum-* 을 요청 헤더로 보낸다             → 대조하지 않고 세기만 함
```

**지표 둘이 늘었습니다.** `cas_integrity_mismatch_total{source}` 와
`cas_integrity_unchecked_total{algo,form}` 입니다. 뒤엣것이 0 이 아니면 그만큼이 무검사로
통과하고 있다는 뜻이라, 알림을 걸 대상입니다. 자세한 것은 README 「종단 무결성 대조」에
있습니다.

**업로드 CPU 가 올라갑니다.** 선언이 있는 업로드는 BLAKE3 에 더해 SHA256 을 한 벌 더
돕니다. 평문 HTTP 로 붙는 `boto3` 계열이 실제 해시를 헤더에 실으므로 그 경로가 전부
해당하며, **거절하지 않는 기본값에서도 비용은 듭니다.** 업로드가 CPU 에 붙어 있는
배포라면 `config.integrityCheck: off` 로 끌 수 있습니다.

**`enforce` 로 바로 올리지 마십시오.** 오탐이 곧 업로드 실패입니다. `log` 로 한 판 돌려
그 지표가 0 인 것을 확인한 뒤 올리십시오 — 두 모드는 검사를 똑같이 돌므로 `log` 의
관측치가 그대로 `enforce` 의 예상 거절 건수입니다(요청당 한 번만 셉니다). 절차는 README 「종단 무결성 대조」에
있습니다.

**⑶ 기동 로그에 마이그레이션 적용 결과가 남습니다.** 지금까지는 `_sqlx_migrations` 를 만들
때 나는 PostgreSQL NOTICE(`relation ... already exists, skipping`)뿐이었는데, 그 줄은 **매
기동마다 나고 적용 건수와 무관해서** 적용 여부를 셀 수 없었습니다. 이제 한 기동에 한 줄이
나옵니다.

```
마이그레이션: 적용할 것이 없다 applied=0 total=13 latest=Some(13)
마이그레이션 적용 applied=1 versions=[14] total=14 latest=Some(14)
```

이 판에는 마이그레이션이 없으므로 기존 배포를 올리면 첫 줄이 나옵니다.

**⑷ 파트 재업로드가 실패해도 그 멀티파트 업로드가 망가지지 않습니다.**
`UploadPart` 를 같은 파트 번호로 다시 보내다 중간에 실패하면(연결이 끊기거나, `enforce`
에서 체크섬으로 거절되거나) **먼저 올려 둔 파트가 사라졌습니다.** 기록은 남아 있어
`CompleteMultipartUpload` 가 「part not found」로 **영구히** 실패했고, 그 파트를 다시
올리는 것 말고는 회복 방법이 없었습니다. 이제 먼저 올린 파트가 그대로 남습니다.

로컬 백엔드에서만 나던 현상입니다(S3 백엔드는 해당 없음). 완료가 안 되던 업로드가 있으면
그 파트를 다시 올린 뒤 완료하십시오.

**⑸ 키에 `<`·`&`·제어문자가 든 객체의 응답 XML 이 달라집니다.**
멀티파트 응답(`CreateMultipartUpload`·`CompleteMultipartUpload`)이 버킷과 키를
이스케이프합니다 — 그동안 `<` 가 든 키는 **응답의 구조 자체를 바꿨습니다.**

- 탭·줄바꿈·캐리지 리턴은 수치 참조로 나갑니다. **캐리지 리턴이 든 키가 목록에서
  줄바꿈으로 바뀌어 돌아오던 것**이 고쳐집니다 — 그 값으로 GET 하면 404 였습니다.
- XML 이 표현할 수 없는 제어문자(`\x00` 등)는 `U+FFFD` 로 치환돼 나갑니다. 원문을
  되찾을 방법은 아직 없습니다 — 그런 키가 있으면 알려 주십시오.

**주의** — STS 배선 문서 셋을 함께 고쳤습니다. `0.1.35` 의 문서를 보고 배선하셨으면 아래 둘을
확인하십시오. 차트 동작은 그대로이고 바뀐 것은 문서뿐입니다.

⑴ `auth.oidc.issuers[].issuer` 의 예시가 `https://kubernetes.default.svc` 였습니다.
kubeadm 이 광고하는 값은 `https://kubernetes.default.svc.cluster.local` 이라, 예시대로
적으면 토큰의 `iss` 와 달라 발급이 거절됩니다. 클러스터의 값은
`kubectl get --raw /.well-known/openid-configuration` 으로 확인하십시오.

⑵ projected 볼륨 예시가 `expirationSeconds: 3600` 이었습니다. kubelet 이 토큰 수명의 약
80% 지점에서 회전시키므로 회전 직전 잔여가 약 720 초가 되고, cas 의 세션 수명 하한
900 초에 걸려 `ExpiredToken`(400)이 회전 경계에서 간헐적으로 발생합니다. SDK 는 그 400 을
재시도하지 않아 해당 워크로드가 자격증명 없이 멈춥니다. **7200 이상으로 두십시오.**
이 예시가 있는 `docs/usage.md` 는 패키지에 없습니다(`.helmignore` 가 `docs/` 를
제외합니다) — GitHub 에서 보십시오.

⑶ README 의 `$SIGV4` 설명에 `x-amz-content-sha256` 요구를 적었습니다. 그 헤더를 붙이지
않는 범용 SigV4 서명기로 `/_admin/*` 을 부르면 `403 SignatureDoesNotMatch` 가 됩니다 —
권한 문제가 아니라 서명 대상이 어긋난 것입니다. 데이터 평면도 같은 규칙입니다.

## 0.1.35

image: `int2jieun/cas-server:0.1.28`
digest: `sha256:fe4a08db6c87748776e6f5c15de598e1474273b936eece8524f2931522df7f94`

**동작 변경** — `ListObjects` 가 정책의 `prefix` 를 봅니다. **올리시기 전에 정책을 확인하십시오**

지금까지 정책의 `prefix` 는 오브젝트 액션(`GetObject`·`PutObject` 등)에만 걸렸고 목록
조회에는 걸리지 않았습니다. 이제 `ListObjects` 판정이 요청의 `?prefix=` 파라미터를 봅니다.

**결과를 거르는 것이 아니라 요청을 거절합니다** — AWS 의 `s3:prefix` 조건 키와 같은
동작입니다. 요청의 `?prefix=` 가 정책 `prefix` 안에 들어가지 않으면 `403` 이고,
`?prefix=` 없는 요청(버킷 전체 나열)은 정책 `prefix` 가 `*`(또는 빈 값) 가 아닌 한
`403` 입니다.

확인하실 정책은 둘입니다.

```
⑴ effect=allow · action=ListObjects 또는 * · prefix != *
   지금  그 키가 버킷 전체를 나열할 수 있었습니다
   뒤    ?prefix= 를 그 prefix 안으로 주어야 통과합니다
   유지  그 정책의 prefix 를 * 로

⑵ effect=deny · action=ListObjects 또는 * · prefix != *
   지금  그 버킷의 목록 조회를 전부 막고 있습니다
   뒤    그 prefix 안쪽만 막습니다 — 바깥은 통과합니다
   유지  그 deny 의 prefix 를 * 로
```

⑵ 는 **넓어지는 방향**입니다. `allow ListObjects images upload/` 에
`deny ListObjects images upload/secret/` 로 예외를 파 두신 구성이면, `?prefix=upload/`
요청이 allow 에 걸리고 deny 는 빗나가 `upload/secret/` 아래 키가 목록에 실립니다.

**빈 `prefix` 는 `*` 와 같게 봅니다.** 콘솔이 프리픽스를 빈칸으로 권해 왔으므로, 그렇게
저장된 행은 동작이 바뀌지 않습니다.

`?uploads`(미완료 멀티파트 목록)도 같은 판정을 받고 응답에 `<Prefix>` 가 실립니다.
`?versions` 는 이미 요청 `prefix` 를 반영하고 있었습니다.

`prefix` 를 좁힌 키로 `/_ui` 를 여시면 **버킷 탭의 최상위가 빈 것으로 보입니다.**
콘솔이 루트를 빈 `prefix=` 로 부르는데 그것이 버킷 전체 나열이라 거절되기 때문입니다.
그 키로 콘솔을 쓰시려면 정책 `prefix` 가 `*` 여야 합니다.

**동작 변경** — `/_api/*` 콘솔 API 에 데이터 평면과 같은 인가가 걸립니다

`config.consoleEnabled: true`(차트 기본값) 배포에 해당합니다. 지금까지 `/_api/*` 는 SigV4
서명만 검사하고 **정책을 보지 않았습니다** — 정책이 하나도 없는 키로도 열렸습니다.
`GET /probe-bucket` 이 `403` 인 키가 `GET /_api/buckets/probe-bucket/objects` 로 `200` 을
받았습니다.

| 엔드포인트 | 필요한 액션 |
|---|---|
| `/_api/buckets/{b}/objects` | `ListObjects` — 요청 `prefix` 가 정책 `prefix` 안에 |
| `/_api/buckets/{b}/object-versions?key=` | `ListObjects` — `key` 가 prefix 자리입니다 |
| `/_api/buckets` · `/_api/stats` · `/_api/backends` · `/_api/config-effective` | `ListBuckets` — `bucket` 이 `*` 인 정책 |
| `GET /_api/blobs/{hash}` | `ListBuckets` |
| `HEAD /_api/blobs/{hash}` | 없음. 그대로 열려 있습니다 |

`GET /_api/blobs/{hash}` 를 막은 것은 응답의 `references` 가 그 내용을 참조하는 **모든
버킷·키**를 싣기 때문입니다. 해시는 업로드 응답의 `x-cas-hash` 로 얻으므로, 버킷 하나만
가진 키가 같은 내용이 어디에 또 있는지 셀 수 있었습니다.

`HEAD` 는 남겼습니다. 업로드 전 중복 확인 경로라 **범위를 좁힌 업로드 키가 이것을 쓸 수
있어야 합니다.** `GET` 과 달리 존재 여부만 답합니다.

`/_api/whoami` · `/_api/auth-mode` 는 그대로입니다. root 키는 위 전부를 엽니다.

**콘솔을 쓰시는 분의 키에 `ListBuckets`(`bucket: *`)가 없으면 버킷·통계 화면이 닫힙니다.**
올리시기 전에 그 키의 정책을 보십시오.

**동작 변경** — `GET /_admin/access-keys` 기본 목록에서 세션 키가 빠집니다

아래 STS 가 만드는 `kind='session'` 키입니다. 기본값이 `?kind=static,template` 이고,
`session` 은 명시하셔야 나옵니다. 이 API 는 커서도 LIMIT 도 없이 전량을 읽으므로 세션 키를
기본에 넣으면 훑는 양이 발급 횟수만큼 늡니다.

`POST /_admin/access-keys` 에 `kind` 필드가 늘었습니다(`static` 기본 · `template`).
`session` 은 받지 않습니다 — `400` 입니다.

**동작 변경** — STS 지표 둘이 늘었습니다

`cas_sts_issue_total{result}`(`issued`·`reused`)와 `cas_sts_reject_total{reason}`
(`invalid_token`·`expired_token`·`no_mapping`·`template_unusable`·`idp_unavailable`·
`validation`)입니다. **STS 가 꺼진 배포에는 등록되지 않습니다** — `auth.oidc.issuers` 가 비었거나 auth 를
켜지 않은 배포입니다. `absent()` 알림을 거실 때 그 조건을 함께 보셔야 합니다.

`POST /` 가 `500`(`IDPCommunicationError`)을 내면 `cas_sts_reject_total{reason="idp_unavailable"}`
가 오르고, 사유는 `kubectl logs` 의 `JWKS 조회 실패` 줄에 있습니다. 응답 본문은 사유를
싣지 않습니다.

**마이그레이션** — `0013_sts.sql` 이 추가됩니다

- **영향받는 테이블** — `access_keys` (컬럼 셋 추가: `kind`·`session_token_enc`·
  `policy_snapshot`, CHECK 제약 둘, 인덱스 둘), 신규 테이블 `sts_identities`
- **예상 소요시간** — 초 단위입니다. 추가되는 컬럼이 DEFAULT 가 있거나 nullable 이라
  테이블 재작성이 없고, 인덱스도 `access_keys` 크기(운영 규모 수백 행)에서 만듭니다
- **롤백** — **이 버전은 마이그레이션 `0013` 을 추가하며, 이미지 `0.1.27` 이하로 롤백할 수
  없습니다.** 롤백 하한이 `0.1.28` 로 올라갑니다 — auth 를 켠 배포와 끈 배포가 같습니다
  (`0.1.34` 에서 갈라져 있던 것이 여기서 다시 합쳐집니다). 되돌리시려면
  `_sqlx_migrations` 에서 해당 행을 지우시거나, 업그레이드 전 `pg_dump` 스냅샷을
  복원하셔야 합니다

**운영 조치** — 롤백하실 때 미만료 세션 키를 함께 폐기하십시오

`0.1.27` 이하는 세션 토큰을 대조하지 않습니다. STS 를 켜신 뒤에 내리시면 나가 있던 임시
자격증명이 **최대 12시간 동안 AccessKeyId + SecretAccessKey 만으로 통과합니다.**

```sql
UPDATE access_keys SET is_active = FALSE
 WHERE kind = 'session' AND is_active AND expires_at > now();
```

STS 를 켜신 적이 없으면 해당하는 행이 없습니다.

**설정 키** — `auth.oidc.issuers` 가 추가됩니다 (기본 `[]`)

STS(`POST /` · `AssumeRoleWithWebIdentity`)를 엽니다. 워크로드가 OIDC 토큰(쿠버네티스
ServiceAccount 토큰 등)을 수명 있는 CAS 임시 자격증명으로 바꿉니다. 붙이는 절차는 README
「STS 임시 자격증명」 절에 있습니다.

```yaml
auth:
  oidc:
    issuers:
      - issuer: https://kubernetes.default.svc
        audience: <파드 스펙의 projected 볼륨 audience 와 같은 값>
        jwksUri: https://<API 서버>:6443/openid/v1/jwks
        jwksAuth: serviceaccount
```

- **비우면 라우트를 마운트하지 않습니다** — 표면 자체가 없고 기존 동작과 같습니다. 목록이
  있어도 auth 를 켜지 않으시면(`auth-secret-master-key` 가 비면) 역시 뜨지 않고 기동
  로그에 경고가 남습니다
- **`jwksAuth: serviceaccount` 를 쓰시면 `serviceAccount.automountToken` 을 `true` 로
  함께 올리셔야 합니다.** 차트 기본값이 `false` 라 토큰이 마운트되지 않고, 그 상태에서는
  익명으로 조회해 STS 가 `500` 만 냅니다
- nexus-server 차트를 함께 쓰신다면 **`issuer`·`audience` 값이 두 차트에서 같아야
  합니다.** 설정 경로도 양쪽 다 `auth.oidc.issuers` 입니다. cas 는 `exchange` 를 받지
  않습니다
- 같은 `issuer` 를 두 번 적으시거나 `audience` 를 비우시면 기동에 실패합니다
- **발급자만 설정하면 아무도 자격증명을 받지 못합니다.** 템플릿 키와 신원 매핑을 관리
  API 로 등록하셔야 합니다

**주의** — STS 를 켜시기 전에 보실 것

버전과 무관한 제약이고, 이 릴리스에서 처음 문서화합니다.

- **STS 를 부르는 시점에 OIDC 토큰의 남은 수명이 900초 이상이어야 합니다.** 미만이면
  `ExpiredToken`(400)이고 **SDK 는 400 을 재시도하지 않습니다** — 그 워크로드는 자격증명
  없이 멈춥니다. Keycloak realm 의 기본 액세스 토큰 수명은 300초라 이 하한보다 짧습니다
- **`botocore`(boto3)는 `DurationSeconds` 를 보내지 않습니다.** SDK 로 붙는 배포는 언제나
  서버 기본값 3600초를 받습니다. 프로파일의 `duration_seconds` 도 이 제공자는 읽지
  않습니다 — 세션 수명을 줄이시려면 SDK 설정이 아니라 서버 쪽 기본값을 바꾸셔야 합니다
- **같은 `(issuer, subject)` 는 살아 있는 세션을 재사용합니다.** AWS 는 호출마다 새로
  발급합니다. 같은 ServiceAccount 의 파드 여럿이 같은 자격증명을 받으므로, 감사 로그에서
  파드를 가르실 수 없습니다
- **`auth.anonymousGet: true`(차트 기본값) 배포에서는 세션 바인딩이 쓰기 경로에만
  걸립니다.** `GET`/`HEAD` 는 인증기에 닿기 전에 익명으로 통과합니다
- **이미 나간 세션에는 만료 외의 폐기 수단이 없습니다.** 템플릿 폐기와 매핑 삭제는 새
  발급·재사용만 막습니다. 개별 폐기 절차는 README 에 있습니다
- **`POST /` 는 `auth.oidc.issuers` 가 비면 `405` 가 아니라 `403` 입니다.** 그 경로에 등록된
  메서드가 하나도 없으면 인증 미들웨어보다 먼저 걸러지기 때문입니다. "STS 가 켜졌는가"
  를 이 응답으로 떠보시는 도구는 `403` 을 "꺼짐"으로 읽으셔야 합니다

## 0.1.34

image: `int2jieun/cas-server:0.1.27`
digest: `sha256:d730c37668bfad12cc54867b0010f3172f971985bf5fb5f4c7b9738cf0946c22`

**마이그레이션** — 없음. `0.1.27` 은 스키마를 건드리지 않습니다

DB 조치 없이 이미지만 되돌리시면 됩니다. **다만 auth 를 끈 배포는 `0.1.27` 이 하한입니다**
— `0.1.26` 이하는 auth 값이 비어 있으면 설정 로드에 실패해 파드가 뜨지 않습니다(아래
「auth 를 끈 배포가 기동합니다」). auth 를 켠 배포의 하한은 `0.1.25` 그대로입니다.

**설정 키** — 없음

**동작 변경** — `Content-Encoding: aws-chunked` 바디의 전송 프레이밍을 풉니다

AWS SDK 가 체크섬을 **트레일러**로 실어 보낼 때 바디에 청크 프레이밍이 붙습니다.
`boto3`·AWS CLI 는 **기본 설정에서, `https` 로 보낼 때** 그렇게 합니다 — 크기와 무관하게
5 바이트짜리 `PUT` 에도 붙습니다. `http://` 로 보내면 붙지 않습니다.

`0.1.26` 까지는 그 프레이밍이 **오브젝트 내용으로 저장**됐고 `PUT` 은 `200` 이었습니다.
`PutObject` 와 `UploadPart` 둘 다이고, 멀티파트는 **파트마다 프레이밍이 섞여** 들어갔습니다.

영향받은 객체는 **크기로 가리십시오.** `HEAD` 가 올리신 것보다 큰 값을 돌려주면 그
객체입니다.

서명 청크 변형(`STREAMING-AWS4-HMAC-SHA256-PAYLOAD`)도 같이 풀립니다.

**운영 조치** — 클라이언트에서 체크섬 계산을 끄셨다면 되돌리셔도 됩니다

`AWS_REQUEST_CHECKSUM_CALCULATION=when_required` 같은 우회를 걸어 두셨으면 이 버전부터
필요 없습니다.

**운영 조치** — 이미 저장된 것은 이 버전이 되돌리지 않습니다

`0.1.27` 은 **새로 저장되는 것만** 고칩니다. 프레이밍이 붙은 채 저장된 오브젝트는
그대로입니다.

**같은 파일을 다시 올리면 새 blob 이 생깁니다.** 프레이밍이 빠지면서 BLAKE3 가 달라지므로
중복제거가 걸리지 않고, `ETag` 도 바뀝니다.

비버저닝 버킷이면 **다시 올리는 것으로 끝납니다** — 같은 키의 낡은 행이 덮어써지면서 그
시점에 참조가 0 이 되고, 다음 GC 가 낡은 blob 을 가져갑니다. 버저닝을 켠 버킷은 낡은 버전이
참조로 남으므로 **그 버전을 지우는 것까지** 하셔야 합니다.

**영향받은 객체를 찾으실 때의 지문입니다.**

```
앞   ^[0-9a-f]{1,8}(;[^\r\n]*)?\r\n
뒤   트레일러형   \r\n0\r\nx-amz-checksum-<alg>:<base64>\r\n\r\n
     서명 청크형   \r\n0;chunk-signature=<64 hex>\r\n\r\n
```

**동작 변경** — 깨진 청크 프레이밍이 `400 InvalidArgument` 입니다

전에는 프레이밍을 내용으로 보아 `200` 이었습니다. 프레이밍을 잘못 만드는 클라이언트가
있으면 이제 그 요청이 실패합니다. 상한도 함께 생겼습니다 — 프레이밍 한 줄은 1 KiB,
트레일러는 16 줄까지입니다(SDK 가 보내는 것은 한둘입니다).

**바디가 선언한 길이와 다르면 `400 IncompleteBody` 입니다** — 많아도 적어도, 종료 청크
전에 끊겨도 그렇습니다. 프레이밍 자체가 깨진 것(`InvalidArgument`)과 코드를 가릅니다.

프레이밍 여부는 `x-amz-content-sha256` 이 `STREAMING-` 으로 시작하거나
`x-amz-decoded-content-length` 가 있으면 그렇다고 봅니다. `Content-Encoding` 의
`aws-chunked` 토큰은 **그 둘 중 하나와 함께일 때만** 봅니다 — SDK 가 그 값을 기존
인코딩에 이어붙이므로(`gzip,aws-chunked`), 그렇게 저장된 메타데이터를 실어 재업로드하는
이관 도구를 프레이밍으로 오인하지 않기 위해서입니다.

**동작 변경** — `aws-chunked` 요청에 `x-amz-decoded-content-length` 가 필수입니다

없으면 `411 MissingContentLength` 입니다. 그 헤더가 없으면 서버가 본문 길이를 알 수 없어
길이 검사가 꺼지고 업로드 상한도 제대로 잡히지 않습니다.

**`boto3` 도 이 헤더를 빠뜨리는 경우가 하나 있습니다** — 길이를 알 수 없는 스트림을
`put_object(Body=…)` 에 그대로 넘기면 프레이밍은 붙고 이 헤더는 빠집니다(실측). 그 요청은
`0.1.26` 에서 프레이밍째 저장되던 것이고 `0.1.27` 에서는 `411` 입니다.
**`upload_file`·`upload_fileobj` 는 언제나 이 헤더를 붙입니다.**

**동작 변경** — `aws-chunked` 업로드의 길이 판정이 바뀝니다. 배포에 따라 메모리가 오릅니다

**올리시기 전에 이 항목을 보십시오.** 위 변경의 부수 효과입니다.

`0.1.27` 은 본문 길이를 `x-amz-decoded-content-length` 에서 읽습니다. `0.1.26` 은 그 헤더를
보지 않고 `Content-Length` 만 봤습니다.

**그래서 `x-amz-decoded-content-length` 는 있고 `Content-Length` 는 없는 요청에서
달라집니다.** `0.1.26` 은 길이를 몰라 tmp 파일로 흘려보냈고, `0.1.27` 은 크기를 알아
`config.inlineHashLimitBytes`(기본 256 MiB) 미만이면 메모리에 버퍼링합니다. `boto3` 는
트레일러를 붙일 때 `Content-Length` 를 지우므로 그 모양으로 옵니다.

**어느 쪽인지는 서버가 받는 요청에 `Content-Length` 가 있는지로 갈립니다.** 요청을
버퍼링하는 경로가 그 헤더를 다시 붙이면 `0.1.26` 도 이미 버퍼링했으므로 변화가 없습니다.
이 차트의 인그레스를 쓰시면 `ingress.annotations` 의
`nginx.ingress.kubernetes.io/proxy-request-buffering` 이 그 값입니다(기본 `"off"` —
다시 붙이지 않습니다).

**해당하시면 둘을 보셔야 합니다.**

⑴ **파드 메모리가 오릅니다.** 200 MiB 파일 하나가 스트리밍에서 **200 MiB 상주**로 바뀝니다.
`config.inlineHashLimitBytes`(기본 256 MiB)를 내리면 그 경계가 내려갑니다.

⑵ **`503 SlowDown` 이 새로 날 수 있습니다.** 전에는 그런 업로드가 요청당 5 MiB 로만 과금돼
`config.maxUploadBytesInFlight` 를 사실상 우회했습니다. 이제 실제 크기로 물립니다.
그 값은 `resources.limits.memory` 의 0.5 배가 기준입니다(values.yaml 의 그 항목 주석 참고).

**동작 변경** — `GET /_api/gc/candidates` 가 집계 전용 풀을 씁니다

`0.1.26` 에서 이 경로는 **요청 풀**을 썼습니다.

```
0.1.26  요청 풀      statement_timeout 없음 · 업로드와 커넥션을 다툰다
0.1.27  집계 풀      커넥션 1 개 · config.statsStatementTimeoutSecs(기본 30 초)
```

이제 이 경로가 **집계 풀의 다른 조회들과 서로를 막습니다.** `/_api/stats` ·
`/_api/buckets` · `/_api/buckets/{bucket}/objects` · `/_api/backends`, 그리고 폐기된
`/_api/gc/orphan-count` 입니다. 자동화에서 부르신다면 콘솔을 여는 사람이 있을 때 같은
취급으로 묶으십시오.

GC 실행 경로는 영향받지 않습니다 — GC 는 자기 전용 풀을 씁니다.

**동작 변경** — auth 를 끈 배포가 기동합니다

차트 `0.1.11`(2026-06-02) 이후 마스터 키를 비운 배포는 **파드가 뜨지 못했습니다.** 이제
뜹니다.

auth 를 켠 배포는 영향이 없습니다. 「auth 를 켜면 root 자격증명이 필수」는 그대로입니다.

**동작 변경** — root 자격증명만 있고 마스터 키가 없으면 기동을 거부합니다

위 변경의 짝입니다. 마스터 키만 비면 서버는 그것을 **NoAuth 배포**로 읽어 인증 없이
서비스하므로, root 자격증명이 남아 있으면 「auth 를 켜려던 것」으로 보고 거부합니다.
의도한 NoAuth 배포라면 root 자격증명도 함께 비워 두십시오. **어디를 비우는지는
`secrets.useExternalSecret` 에 달렸습니다** — 기본값 `true` 로 외부 Secret 을 쓰시면 그
Secret 의 `auth-root-access-key-id` · `auth-root-secret-key` 이고, `false` 로 차트가 Secret 을
만들게 하셨으면 `secrets.rootAccessKeyId` · `secrets.rootSecretKey` 입니다(차트 기본값이
빈 값입니다).

**외부 Secret 에서는 키를 지우지 마시고 값만 비우십시오.** deployment 가 그 세 키를
`optional` 없이 참조하므로, 키 자체가 없으면 파드가 `CreateContainerConfigError` 에서
멈춥니다.

**정정** — `0.1.31`·`0.1.33` 이 예고한 GC CronJob 변경을 거둡니다

차트가 싣는 CronJob 의 판정이 `config.gcIntervalSecs: 0`(차트 기본값)에서 정확합니다.
**그 값을 켜시면 알려 주십시오** — 파드 자체 GC 가 함께 돌면 CronJob 이 남의 실행을 자기
것으로 읽어 완료·실패 판정이 틀어지고, 그때는 차트를 고쳐야 합니다.

## 0.1.33

image: `int2jieun/cas-server:0.1.26`
digest: `sha256:28989cbc7484d2ac6c7f355871b3d844dec1b433e14a9eeb63c5cb6d31650710`

**마이그레이션** — 없음. `0.1.26` 은 스키마를 건드리지 않습니다

롤백 하한은 `0.1.25` 그대로입니다(그 하한을 만든 것은 `0.1.32` 의 마이그레이션입니다).
`0.1.26` → `0.1.25` 는 이미지만 되돌리시면 되고 DB 조치가 없습니다.

**설정 키** — 없음

**동작 변경** — GC 회수 후보를 읽는 경로가 생기고 `/_api/gc/orphan-count` 가 폐기됩니다

```
GET /_api/gc/candidates   → {"count": N, "estimated_bytes": M}
```

권한은 `orphan-count` 와 같습니다 — `cas:ReadGc`·`cas:RunGc` 정책 키, root 키, 또는
`secrets.gcToken`(Bearer).

**`/_api/gc/orphan-count` 호출을 그만두십시오.** 그 경로는 `blobs` 전량을 안티조인하므로
비용이 회수 대상 수가 아니라 테이블 크기를 따릅니다. 226 GB 규모에서 30 초
`config.statsStatementTimeoutSecs` 를 넘겨 **항상 `500`** 이고, 그동안 같은 전용 풀을 쓰는
조회가 함께 막힙니다 — `/_api/stats` · `/_api/buckets` · `/_api/buckets/{bucket}/objects` ·
`/_api/backends` 입니다.

응답에 `Deprecation: true` 와 `Link: </_api/gc/candidates>; rel="successor-version"` 이
실립니다. 실패 응답에도 실리므로 500 만 받는 배포에서도 보입니다.

**두 값을 빼서 보지 마십시오.** `candidates` 는 「참조가 0 이 된 시점에 적어 둔 목록」이고
`orphan-count` 는 「지금 참조가 없는 전부」입니다. **어느 쪽도 다른 쪽을 담지 않습니다.**

- 후보에 있는데 고아가 아닌 것 — 지우신 뒤 같은 내용이 다시 올라오면 그 blob 에 참조가
  생깁니다. 큐에서는 GC 가 집을 때 빠지므로 그때까지 남아 있고, 서버가 재확인해서
  건너뜁니다.
- 고아인데 후보에 없는 것 — 큐가 생기기 전부터 고아였던 것과, 마지막 두 참조가 서로 다른
  키에서 동시에 지워져 등록에서 빠진 것입니다. 뒤엣것을 찾는 단계가 `sweep` 입니다.

그래서 차이를 계산하면 그 수가 어느 방향인지조차 해석되지 않습니다.

**동작 변경** — `cas_gc_last_status` 가 실행의 성패만 말합니다

`0`=성공 `1`=**실행** 실패 `2`=실행 중입니다. 항목 몇 건이 실패한 실행은 이제 `0` 입니다.

**`!= 0` 으로 알림을 세우셨으면 부분 실패에 울리지 않습니다.** 울리게 하시려면
`cas_gc_last_errors > 0` 을 함께 거십시오.

**동작 변경** — `cas_gc_last_errors` 지표가 새로 생깁니다

항목 오류 수를 이 지표로 냅니다. `cas_gc_last_status` 에서 갈라 나온 값이라 위 항목과
함께 보십시오. **재기동 뒤 첫 GC 실행까지는 시리즈가 없습니다** — `absent()` 를 걸지
마시고, 그 창에서는 복합 알림의 이쪽 조건이 성립하지 않는다는 것을 감안하십시오.

**동작 변경** — `errors` 의 계수가 **양방향으로** 바뀝니다

여기서 `errors` 는 새 지표만이 아니라 **`GET /_api/gc/last-result` 와
`GET /_api/gc/history` 의 `errors` 필드**입니다. 그 값을 보고 계셨다면 수가 달라집니다.

| | 바뀌는 것 | 방향 |
|---|---|---|
| ⑴ | 같은 blob 이 `orphan`·`sweep` 두 단계에서 실패해도 **1 로 셉니다**(그 전에는 2) | 줄어듭니다 |
| ⑵ | **회수 직전 재확인 실패를 이제 셉니다** | 늘어납니다 |

⑵ 를 따로 적습니다. GC 는 blob 을 지우기 전에 「아직도 참조가 없는가」를 다시 조회하는데,
그 조회가 실패하면 그 전에는 **오류로 세지 않고** 큐로만 되돌렸습니다. 그래서 그 조회만
실패하는 상태가 「오류 0」으로 끝나 큐가 자라는 동안 그 값이 조용했습니다.

**두 방향이 있으니 이력의 수치를 그대로 비교하지 마십시오.** 임계를 새로 잡으실 때는 첫
몇 회 실측을 보고 정하시는 편이 낫습니다.

**동작 변경** — `POST /_internal/gc` 가 `409` 를 내는 경우가 늘었습니다

다른 파드가 GC advisory lock 을 쥐고 있어 **아무것도 시작하지 않은** 호출이 `202` 에서
`409` 로 바뀝니다. 상태 코드를 보는 CronJob 이 있으면 `409` 를 정상 종료로 다루십시오.
`replicaCount: 1` 에서는 이 경우가 생기지 않습니다.

**`202` 응답에 이번 실행의 `id` 가 실립니다** — `{"status":"started","id":1234}`. 새로
생긴 필드입니다. `GET /_api/gc/history` 에 같은 `id` 의 행이 있으므로 **그 값으로 자기
실행 하나만 짚으십시오.** 최신 행을 보면 그 사이에 낀 다른 실행을 자기 것으로 읽습니다.
(차트가 싣는 GC CronJob 은 아직 최신 행으로 판단합니다 — 다음 차트 버전에서 이 `id` 를
쓰도록 바꿉니다.)

**`id` 가 `null` 이면 「돌고 있는지 이 응답으로는 알 수 없다」입니다.**
트리거는 시작 신호를 1 초만 기다립니다. 그때 `/_api/gc/last-result` 의 최신 행으로
판단하지 마십시오 — 다른 실행의 결과를 자기 것으로 읽습니다. 다시 트리거하시는 편이
낫고, 이미 돌고 있으면 `409` 로 끝나므로 안전합니다.

**동작 변경** — 지표 넷이 첫 이벤트 전에도 `0` 으로 나옵니다

`cas_blob_put_bytes_total` · `cas_blob_dedup_total` · `cas_gc_deleted_blobs_total` ·
`cas_gc_freed_bytes_total` 입니다. `anonymousGet: true` 인 배포에서는
`cas_anonymous_get_total` 의 `reason="unsigned"` · `reason="signed_valid"` 두 조합도
함께 나옵니다.

**이 넷에 `absent()` 알림을 거실 수 있게 됩니다.** 어느 지표가 언제 나타나는지는
README 의 「지표가 나타나는 시점」 표에 있습니다 — 아직 `absent()` 를 걸면 안 되는 것이
남아 있습니다.

**수정** — `cas_gc_last_ran_at_seconds` 가 업그레이드 직후 재기동에도 복원됩니다

`0.1.32`(이미지 `0.1.25`)로 올리신 뒤 파드를 재기동하면 이 지표가 하나도 나오지
않았습니다. 그 이미지가 더한 단계 축이 **그 이전 실행 이력에는 없어서** 복원 대상에서
빠졌기 때문입니다. 이제 그 행들을 `multipart,orphan,purge` 로 읽습니다.

**정정** — `0.1.31` 의 GC 소요 계산식에 `sweep` 이 빠져 있습니다

그 절은 실제 소요를 `ms_multipart` + `ms_orphan` + `ms_purge` 로 적었습니다. **`sweep` 이
없던 시절의 식입니다** — 그 단계는 `0.1.32`(이미지 `0.1.25`)가 더했고, `blobs` 전량
안티조인이라 보통 **가장 비싼 단계**입니다. 그 편성으로 `gc.activeDeadlineSeconds` 를
잡으시면 과소 산정되고, `0.1.32` 가 `backoffLimit: 0` 으로 바꾼 뒤라 **시한 초과는 재시도
없는 Job 실패**입니다.

```
실제 소요 = ms_multipart + ms_orphan + ms_purge + ms_sweep
```

`gc.fullSweep` 으로 떼신 배포는 두 Job 의 시한을 각각 그 Job 이 도는 단계의 합으로
잡으십시오.

**정정** — `0.1.30` 의 「돌지 않은 단계는 `null`」은 API 에서 사실이 아닙니다

`GET /_api/gc/last-result` 와 `/history` 는 **돌지 않은 단계도 `0` 으로** 냅니다. 그 절이
「`0` 으로 채우지 않습니다: 「0 ms 에 끝났다」와 구분돼야 합니다」라고 적었는데, `null` 이
되는 것은 **이 컬럼이 생기기 전의 행**뿐입니다.

위 계산식을 API 로 하실 때 이것이 물립니다 — `phases` 에 `sweep` 이 없던 실행의
`ms_sweep` 은 `0` 이고, 그것은 「돌지 않았다」이지 「0 ms 에 끝났다」가 아닙니다. **어느
단계가 돌았는지는 같은 응답의 `phases` 필드로 가르십시오.**

지표는 다릅니다 — `cas_gc_last_duration_ms{phase}` 는 **돌지 않은 단계를 갱신하지
않습니다.** 그래서 그 값은 「그 단계의 마지막 실행」이지 「마지막 실행의 그 단계」가
아닙니다. 분할 편성에서 `{phase="sweep"}` 은 최대 한 달 전 값일 수 있습니다.

**콘솔** — GC 화면이 후보 큐를 읽고, 돌지 않은 단계를 「돌지 않음」으로 표시합니다

GC 화면 맨 위 칸의 이름이 `Orphaned Blobs` 에서 **「회수 후보」**로 바뀌고, 값도
`/_api/gc/candidates` 를 읽습니다 — **표시하는 것이 달라집니다**(위 「두 값을 빼서 보지
마십시오」). 큰 배포에서 그 칸이 비어 있던 것은 `orphan-count` 를 부르고 있었기
때문입니다.

단계별 소요에 `sweep` 칸이 생기고, 그 실행이 돌지 않은 단계는 `0 ms` 대신 「돌지 않음」
으로 나옵니다 — API 는 그 자리에 `0` 을 내므로(위 정정) 화면과 API 가 다르게 보입니다.

## 0.1.32

image: `int2jieun/cas-server:0.1.25`
digest: `sha256:bc155f85aa05c011dc3fd6e961a8b66631f80792f27f260f25bde899012c38c8`

**동작 변경** — `orphan` 이 전량 스캔을 하지 않습니다. 전량 스캔은 `sweep` 으로 갈렸습니다

서버가 참조가 0 이 되는 시점에 회수 후보를 기록합니다. `orphan` 단계는 그 큐만 확인하므로
비용이 테이블 크기가 아니라 삭제·덮어쓰기 건수를 따릅니다. `blobs` 전량 안티조인은
**`sweep`** 이라는 네 번째 단계가 되었고, `gc.fullSweep` 이 그것만 돌립니다(예전에는 전
단계를 돌았습니다).

`gc.phases` 를 비워 두시면 `multipart,orphan,purge` 입니다. **`sweep` 은 이름으로 적을 때만
돕니다.**

**운영 조치** — `gc.phases` 에 값을 적으신 배포는 고쳐야 렌더됩니다

| 조합 | 렌더 |
|---|---|
| `gc.phases` 에 값을 적으면서 `orphan` 을 뺐다 | 실패. 회수 후보 큐를 비우는 경로가 `orphan` 뿐이라, 빼면 회수가 돌지 않고 후보가 삭제 1 건당 1 행씩 쌓입니다. `gc.fullSweep` 은 대신이 되지 않습니다 |
| `gc.fullSweep.enabled: false` 이고 `gc.phases` 에도 `sweep` 이 없다 | 실패. 전량 스캔이 어디에서도 돌지 않습니다 |

`0.1.27` 이 안내한 분할 편성(`gc.phases: "multipart,purge"` + `fullSweep`)을 쓰고 계시면
**`gc.phases` 를 `"multipart,orphan,purge"` 로 바꾸십시오.** (`""` 로 두셔도 같습니다 — 서버 기본값이 그 셋입니다. **키를 지우지는 마십시오** — 차트 기본값이 `sweep` 까지 포함하는 넷이라 주간 Job 이 전량 스캔을 하게 됩니다.) `fullSweep` 은 켜 두신
그대로 두십시오.

**`0.1.31` 절의 「`ms_orphan` 이 지배적이면 `gc.phases` 로 그 단계를 `gc.fullSweep` 으로
옮기라」는 안내는 이 버전부터 성립하지 않습니다.** `fullSweep` 은 `sweep` 만 돌리고
`orphan` 은 뺄 수 없습니다.

**운영 조치** — 위 분할 편성을 쓰고 계셨다면: blob 물리 삭제가 월 1 회에서 주 1 회가 됩니다

그 편성에서는 blob 을 실제로 지우는 `orphan` 이 월간 Job 에서만 돌았습니다 — `0.1.31` 까지의
`fullSweep` 은 전 단계를 돌았기 때문입니다.

**이 버전은 `orphan` 을 뺀 편성을 렌더에서 거부합니다**(위 「운영 조치」). 그래서 그 단계가
주간 Job 으로 돌아오고, blob 물리 삭제가 **주 1 회**가 됩니다.

동작이 바뀌는 것이 아니라 주기가 바뀝니다. 다만 **되돌릴 수 없는 쪽으로 바뀝니다** —
객체를 잘못 지웠을 때 바이트가 남아 있는 시간이 한 달에서 한 주로 줄어듭니다.
`config.softDeleteRetentionSecs` 는 이 창과 무관합니다(그 값은 메타 행의 보존 기간입니다).

**주의** — `gc.fullSweep` 은 미뤄도 되는 Job 이 아닙니다

같은 내용을 가리키던 마지막 두 참조가 **서로 다른 키에서 동시에** 지워지면 후보가 등록되지
않습니다. 그렇게 빠진 blob 을 찾아내는 경로가 `sweep` 뿐입니다 — 끄면 회수가 늦어지는 것이
아니라 조용히 쌓입니다.

**주의** — `gc.schedule` · `gc.fullSweep.schedule` 은 UTC 입니다

차트가 `timeZone` 을 렌더하지 않으므로 컨트롤러의 존을 따릅니다. `0 3 1 * *` 는 매월 1 일
03:00 UTC 이고 UTC+9 에서는 정오입니다. `gc.fullSweep.schedule` 은 기본값을 그대로 쓰지
마시고 백업·덤프 일정과 겹치지 않는 시각으로 정하십시오.

**동작 변경** — GC Job 이 재시도하지 않습니다. 시한을 넘기면 실패로 남습니다

`backoffLimit` 이 `0`, `restartPolicy` 가 `Never` 입니다.

재시도가 있으면 시한 초과가 두 갈래였습니다. 재시도가 서버를 다시 칠 때 GC 가 아직 돌고
있으면 `409` 를 받아 **Job 이 Complete 로 끝났고**(실패 탐지가 사라집니다), 막 끝나 있으면
`202` 를 받아 **전량 스캔이 한 번 더 시작됐습니다**. 뒤엣것은 Job 이 죽은 뒤에도 계속
돕니다.

- **`gc.activeDeadlineSeconds` 가 이제 한 번의 실행만 덮습니다.** 예전에는 재시도가 이
  예산을 함께 먹었습니다. 값을 내리실 필요는 없습니다.
- **일시적 오류도 재시도 없이 Job 실패로 남습니다.** 다음 주기가 집습니다.

**동작 변경** — GC 결과가 `GET /_internal/metrics` 에 실립니다

```
cas_gc_last_ran_at_seconds{phase}       그 단계를 포함한 마지막 성공 실행의 시각(유닉스 초)
cas_gc_last_duration_ms{phase}          마지막 실행의 단계별 소요
cas_gc_last_reclaimed_blobs{phase}      그 단계가 회수한 blob 수 (orphan·sweep 에만)
cas_gc_last_status                      0=성공 1=오류 있음 2=실행 중
cas_gc_candidates / cas_gc_candidate_bytes   회수 후보 큐의 건수와 바이트 (실행이 끝난 시점)
```

스크레이프 시점에 계산하지 않습니다. `phase` 라벨은 `multipart`·`orphan`·`purge`·`sweep`
이고, 그 실행이 돌지 않은 단계는 **갱신하지 않습니다** — 지난 실행의 값이 그대로 남습니다.
따라서 「이번 주기에 돌았는가」는 `absent()` 가 아니라 `cas_gc_last_ran_at_seconds` 의 경과
시간으로 보셔야 합니다.

`cas_gc_last_ran_at_seconds` 는 파드가 재기동해도 남습니다(기동 시 이력에서 되살립니다).
**나머지 다섯은 재기동 뒤 첫 실행까지 없습니다.**

**`cas_gc_last_reclaimed_blobs{phase="sweep"}` 이 후보 등록 누락을 보는 값입니다.**
등록이 완전하면 전량 스캔이 회수할 것이 없으므로 0 에 수렴합니다. 도입 직후에는 큐가
생기기 전부터 고아였던 blob 이 잡혀 0 이 아닌 것이 정상입니다.

**`cas_gc_last_status` 는 `gc_runs.status` 와 다릅니다.** `errors` 가 0 이 아닌 실행도 이
값이 `1` 인데, `gc_runs.status` 는 그 경우 `success` 이고 CronJob 도 성공으로 끝납니다.
경보를 `!= 0` 으로 세우시면 부분 실패에서도 울립니다.

**운영 조치** — `cas_anonymous_get_total` 에 `cause` 라벨이 붙습니다. 시계열이 갈라집니다

```
cas_anonymous_get_total{reason="signed_invalid",cause="key_expired"}
cas_anonymous_get_total{reason="unsigned",cause="none"}
```

`signed_invalid` 의 원인을 한 겹 더 가릅니다 — 키를 새로 발급할 일인지(`key_expired`),
클라이언트 배선이 틀린 것인지(`signature_mismatch`), 그 키가 이 배포에 없는 것인지
(`unknown_key`). `unsigned` 와 `signed_valid` 에는 `cause="none"` 이 붙습니다. 값은 고정된
열한 가지라 시계열 수의 상한이 정해져 있습니다.

**라벨이 붙으면서 계열이 갈라지므로, 업그레이드 구간을 지나는 `increase()` 를 `sum` 없이
쓰시면 값이 떨어지는 것으로 보입니다.** `sum by (reason)` 으로 감싸 두시면 그 구간을 지나도
이어집니다 — 세 `reason` 의 라벨 집합을 같게 둔 이유가 그것입니다.

**동작 변경** — `GET /_admin/access-keys` 응답에 정책이 함께 실립니다

각 키 항목에 `policies` 배열이 붙고, `GET /_admin/access-keys/{key_id}` 에도 같은 모양으로
실립니다. 키마다 정책을 따로 조회하지 않아도 됩니다. 응답이 JSON 배열인 것은 그대로라
기존 호출자는 영향이 없습니다.

각 정책에 `redundant` 와 `superseded_by` 가 붙습니다. `redundant: true` 는 **그 정책을
지워도 인가 판정이 달라지지 않는다**는 뜻입니다 — 더 넓은 같은 effect 의 정책이 같은 요청을
이미 전부 처리합니다. `*` 는 관리 액션(`cas:*`)을 덮지 않으므로 그런 정책은
`redundant: false` 이고, 지우면 권한이 실제로 사라집니다.

**동작 변경** — 콘솔이 덮인 정책을 화면에서 표시합니다

`*` 정책을 따로 표시하고 덮인 항목을 흐리게 그립니다. 덮인 정책을 지우려 할 때와 이미 덮이는
정책을 추가할 때 각각 확인을 한 번 받습니다. **막지는 않습니다** — 되돌릴 수 없는 조작이
아니고, 서버 API 로 하실 때와 화면으로 하실 때가 달라지면 안 되기 때문입니다.

**동작 변경** — `/_ui/`(뒤 슬래시)가 같은 페이지입니다

경로를 정규화하는 프록시 뒤에서 그 형태가 옵니다. 예전에는 열리지 않았습니다. 그 아래
(`/_ui/x`)는 그대로 닫혀 있습니다 — auth 를 켠 배포에서는 서명 없는 요청이 `403` 입니다.

**동작 변경** — 차트: `storage.mode: "nfs"` 의 백엔드 항목에 필수 필드가 빠지면 렌더가 실패합니다

`storage.nfs.backends[]` 의 `id` · `name` · `mountPath` · `storageClassName` · `storage`
다섯이 필수가 됐습니다. 지금까지는 목록이 비어 있는 것만 막고 항목의 필드는 보지 않았습니다.

빠뜨렸을 때가 조용했습니다. **`storageClassName` 을 비우면 PVC 가 클러스터 기본
StorageClass 로 붙습니다** — `install` 은 성공하고 파드도 뜨는데 blob 이 NFS 가 아닌 곳에
쌓입니다. `id` 를 비우면 PVC 이름이 릴리스의 다른 리소스와 충돌하고, `storage` 를 비우면
API 서버가 PVC 를 거절합니다.

`pvcName` 과 `accessMode` 는 그대로 선택입니다. `storage.mode: "s3"` 배포에는 해당하지
않습니다.

**설정 키** — `gc.phases` 가 받는 값에 `sweep` 이 추가됐고, 기본값이 바뀌었습니다

차트 기본값이 `""` 에서 **`"multipart,orphan,purge,sweep"`** 이 됐습니다.

**이 키를 설정하지 않으신 배포는 하는 일이 같습니다** — 예전에도 주간 Job 이 전량 스캔을
했고, 지금은 그것을 `sweep` 이라는 이름으로 합니다. 달라지는 것은 렌더된 CronJob 의 URL 과
Job 로그의 「돌 단계」 줄입니다.

**`image.tag` 를 덮어 낮은 이미지를 쓰시는 경우에만 영향이 있습니다.** 예전 기본값 `""` 는
어느 이미지에나 통했지만 지금 기본값은 `sweep` 을 아는 이미지가 필요합니다(아래 「호환성」).

**마이그레이션** — 있습니다. 순수 가산형이고 테이블 재작성이 없습니다

`gc_candidates` 테이블과 인덱스를 새로 만들고, `gc_runs` 에 `ms_sweep`·`phases` 두 컬럼을
NULL 허용으로 더합니다. 기존 행을 건드리지 않으므로 소요는 데이터 크기와 무관합니다.

**이 이미지 미만으로 롤백할 수 없습니다** — 하한은 `0.1.25` 입니다. 스키마 호환과
무관하게, DB 에 바이너리가 모르는 마이그레이션이 있으면 기동을 거부하기 때문입니다.

**주의** — 업그레이드 직후에는 GC 지표가 비어 있습니다

`cas_gc_last_ran_at_seconds` 는 기동 시 이력에서 되살리는데, **이 버전 이전의 이력에는 어느
단계가 돌았는지가 기록돼 있지 않아** 되살릴 것이 없습니다. 네 라벨 모두 **첫 GC 실행까지**
비어 있고, `{phase="sweep"}` 은 **첫 월간 실행까지** 비어 있습니다. `absent()` 경보를 걸어
두셨다면 그 창에 울립니다.

**주의** — 차트만 되돌리면 전량 스캔이 조용히 사라집니다

이미지를 이 버전으로 둔 채 차트만 `0.1.31` 로 되돌리면 기동은 되지만, 옛 `fullSweep` 이
`phases` 를 비워 보내 **`sweep` 이 어느 Job 에서도 돌지 않습니다.** 되돌리실 때는 이미지와
차트를 함께 되돌리십시오(이미지 롤백은 아래 마이그레이션 항목 참고).

**호환성** — 이미지 `0.1.25` 이상이 필요합니다

`sweep` 은 그 이미지부터 있는 단계 이름입니다. 낮은 이미지에 보내면 서버가 `400` 으로
거절하고 Job 이 실패합니다. 차트가 `image.tag` 를 핀하므로 그 값을 덮어 쓰시는 경우에만
해당합니다.

## 0.1.31

image: `int2jieun/cas-server:0.1.24`
digest: `sha256:d52e0c7b594df313d9eafdcf3a4aa15c2e2801c55a5b3673314f183c01a6abaa`

**동작 변경** — 만료일을 건 액세스 키가 인증되지 않던 것을 고쳤습니다

**`expires_at` 을 설정한 키는 만료일이 미래여도 모든 요청이 `403 InvalidAccessKeyId` 로
거절됐습니다.** 만료 시각을 DB 에서 읽어 비교할 때 PostgreSQL 이 내보내는 형식(오프셋이
`+00:00` 이 아니라 `+00`)을 읽지 못했고, 읽지 못한 값은 안전한 쪽으로 「만료됨」 으로
판정했기 때문입니다. 날짜와 무관하게 걸립니다.

**영향 이미지는 `0.1.13` 부터 `0.1.23` 까지 전부입니다.** `0.1.13` 에서 만료 비교를
문자열 비교에서 파싱 비교로 바꾸면서 들어갔습니다.

실패가 조용했습니다 — 키는 목록에 정상으로 남아 있고 콘솔도 활성으로 표시하는데 그 키를 쓴
요청만 거절됩니다. `expires_at` 이 비어 있는 키(자동 생성되는 root 키 포함)는 영향이
없었으므로, 만료를 걸지 않고 쓰시는 배포에는 해당하지 않습니다.

**`auth.anonymousGet: true` 인 배포에서는 증상이 가려집니다.** 익명 읽기 분기가 인증보다
먼저 돌아 `GET`/`HEAD /{bucket}/{key}` 는 서명을 검증하지 않고 통과하므로, 만료 판정에
닿지 않습니다. 그런 키가 **읽기만 하는 소비자라면 지금까지 아무 증상이 없습니다** — 대신
그 요청들은 그 키로 인증된 것이 아니라 익명으로 통과한 것입니다. 목록·쓰기·삭제는 그
배포에서도 `403` 입니다.

**그래서 `anonymousGet` 을 `false` 로 내리기 전에 이 이미지로 올리십시오.** 익명 분기가
사라지면 그 읽기가 인증 경로로 들어가고, `0.1.23` 이하에서는 그 순간 `403` 이 됩니다.

같은 이미지의 익명 읽기 계수(아래)도 이 수정에 기댑니다. 만료 판정이 고쳐지지 않은 채
계수만 넣으면 만료일을 건 키의 읽기가 전부 `signed_invalid` 로 잡혀, 멀쩡한 소비자를
「고쳐야 할 것」 으로 세게 됩니다.

이 버전부터 만료일이 미래인 키는 정상 인증되고, 지난 키만 거절됩니다.

**운영 조치** — 올리기 전에 `gcToken` · `metricsToken` 을 채웠는지 확인하십시오

아래 두 변경이 이 이미지에 함께 들어갑니다. 순서를 거꾸로 하면 GC 가 죽고 메트릭이
열립니다. **`gcToken`·`metricsToken` 채움 → 재시작·검증 → `adminToken` 값 비움 →
이 이미지로 올림** 순서로 하십시오.

**동작 변경** — `adminToken` 이 폐기됐습니다. 어느 경로도 열지 않습니다

`secrets.adminToken` 은 `/_admin/*`(액세스 키 발급·폐기, 정책 관리) · GC
(`POST /_internal/gc` · `GET /_api/gc/*`) · `GET /_internal/metrics` 셋을 **모두 여는**
Bearer 토큰이었습니다. 좁은 토큰을 설정해도 빠지지 않았습니다 — 게이트는 빈 토큰만
후보에서 거르므로 `gcToken` 을 채워도 이 토큰이 GC 를 계속 열었습니다.

`0.1.28` 절에서 폐기를 예고했고, 셋 다 더 좁은 수단이 있으므로 이제 후보에서 뺐습니다.

| 경로 | 이 이미지부터 여는 것 |
|---|---|
| `/_admin/*` | root 액세스 키, `cas:ReadAccessKeys`·`cas:ManageAccessKeys` 를 가진 키 (둘 다 SigV4) |
| GC | 위 둘의 `cas:ReadGc`·`cas:RunGc`, 또는 `secrets.gcToken`(Bearer) |
| `/_internal/metrics` | `auth.metricsToken`(Bearer) 하나뿐입니다. SigV4 분기가 없습니다 |

**`auth-admin-token` Secret 키를 지우셔도 됩니다.** 이 릴리스에서 deployment 의 참조가
`optional: true` 가 됐습니다. `0.1.30` 까지는 필수 참조라 키를 지우면 파드가 기동하지
못했습니다 — 죽은 자격증명을 지우는 것이 장애가 되는 상태였습니다.

정리 순서는 **값 비움 → 다음 sealed-secret 회전에서 키 제거** 입니다. 값만 비운 상태로
두셔도 됩니다.

값이 남아 있어도 렌더·기동은 됩니다. 서버가 무시하고 기동 로그에 그렇게 남기며,
`gcToken`·`metricsToken` 중 비어 있어 끊길 경로를 함께 짚습니다. 키가 아예 없으면 그
경고도 뜨지 않습니다 — 정리가 끝난 상태입니다.

이전 문서에서 이 폐기와 아래 metrics 변경을 「제거 시점 미정」 으로 적었던 자리는 모두
정정했습니다.

**동작 변경** — auth 를 켠 배포에서 `GET /_internal/metrics` 가 닫힙니다

`0.1.23` 까지 이 경로만 「후보가 전부 비면 연다」 였습니다. `/_admin/*` 과 GC 는 auth 를
켜면 토큰이 비어도 `401` 인데 metrics 만 `200` 이었습니다.

| auth | `metricsToken` 이 빈 경우 (이 이미지부터) |
|---|---|
| 켜짐 | `401`. `/_admin/*`·GC 와 같은 판정입니다 |
| 꺼짐(NoAuth) | 무인증으로 열립니다. 기동 로그에 경고가 남습니다 |

NoAuth 배포는 그대로입니다 — 인증을 쓰지 않기로 한 배포의 기존 스크레이프 배선을
업그레이드가 끊지 않게 하려는 것이고, 「빈 토큰 폴백」 의 근거가 실제로 성립하는 쪽은
거기뿐입니다.

**동작 변경** — 차트: GC Job 소요가 실제 GC 소요가 됩니다. `activeDeadlineSeconds` 를 재검토하십시오

`gc-cronjob.yaml` 의 완료 판정이 GC 가 **시작된 것**을 완료로 읽어, Job 이 곧바로
나갔습니다. 그래서 지금까지 **Job 소요는 실제 GC 소요보다 짧게 보였습니다.** 이 버전부터
Job 은 그 실행이 끝날 때까지 기다립니다.

**올리시기 전에 `gc.activeDeadlineSeconds` 가 실제 GC 소요보다 큰지 확인하십시오.**
`0.1.31` 이전 차트를 쓰신 배포는 전부 해당하고, **Job 로그의 소요는 근거가 되지
않습니다.** 실제 값은 `GET /_api/gc/last-result` 의 `ms_multipart` + `ms_orphan` +
`ms_purge` 입니다. Job 이 기다리는 시간은 `activeDeadlineSeconds - 60` 입니다.

`ms_orphan` 이 지배적이면 `gc.phases` 로 그 단계를 `gc.fullSweep` 으로 옮기고 그쪽에
`activeDeadlineSeconds` 를 따로 잡는 편성을 검토하십시오 — `values.yaml` 의 `gc.phases`
주석에 판단 기준이 있습니다.

**시한을 넘기면 Job 이 실패가 아니라 성공으로 끝납니다.** 대기가 끝나 실패로 나간 뒤
재시도가 같은 실행에 부딪혀 `409`(이미 실행 중)를 받고, 그것을 정상 종료로 보기
때문입니다. **회수 자체는 정상입니다** — 서버는 Job 과 무관하게 그 실행을 끝까지 돌리고
결과를 `gc_runs` 에 남깁니다. 잃는 것은 완료 로그와 실패 탐지입니다. Job 로그에는 두
시도가 다 남으므로 구분은 됩니다. 이 판정은 다음 차트 버전에서 가릅니다.

> **덧붙임 (2026-09-01, 발행 뒤 추가 — 이 문단은 `0.1.31` 패키지와 릴리스 본문에 없습니다).**
> 결말이 둘입니다. 재시도 시점에 GC 가 아직 돌고 있으면 `409` 이고, **막 끝나 있으면 `202`
> 를 받아 전량 스캔이 한 번 더 시작됩니다.** 그래서 `activeDeadlineSeconds` 를 예상 소요에
> 가깝게 잡지 마십시오 — 데이터가 늘면 그 띠를 통과합니다. 근본 수정은 `0.1.32` 절입니다.

함께 바뀐 것 — 새 실행이 보이지 않거나 끝나지 않은 채 대기가 끝나면 Job 이 실패로
끝납니다. 예전에는 뒤엣것이 성공이었습니다.

**동작 변경** — 차트: GC CronJob 의 `adminToken` 폴백을 없앴습니다

`gc-cronjob.yaml` 은 `auth-gc-token` 이 비면 `auth-admin-token` 을 실어 보냈습니다. 그
토큰은 폐기됐으므로 이제 보내지 않습니다 — `GC_TOKEN` 이 비면 헤더를 붙이지 않습니다.

**HTTP 결과는 달라지지 않습니다.** 게이트는 받는 토큰이 하나도 설정되지 않았으면 요청이
실어 온 값을 보지 않고 `fail_closed` 로만 판정합니다. 그래서 `gcToken` 이 빈 배포에서는
죽은 토큰을 보내든 헤더를 안 붙이든 결과가 같습니다 — auth 를 켰으면 양쪽 다 `401`,
NoAuth 면 양쪽 다 통과입니다.

바꾼 이유는 **폐기된 자격증명을 매 실행마다 네트워크에 실어 보내지 않기 위해서**이고,
Job 이 인증하는 것처럼 보이지 않게 하기 위해서입니다.

**auth 를 켠 배포에서는 `gcToken` 을 채워야 GC 가 돕니다.** 이것은 이 변경과 무관하게
`adminToken` 폐기에서 오는 결과입니다.

**동작 변경** — 액세스 키 조회의 시각 형식이 RFC3339 로 바뀝니다

`GET /_admin/access-keys` 와 `GET /_admin/access-keys/{key_id}` 의 `created_at` ·
`expires_at` 이 `2026-08-26 01:02:03.000000+00` 에서 **`2026-08-26T01:02:03.000000Z`** 로
바뀝니다. 키 발급 응답과 이 서버의 다른 엔드포인트는 이미 그 형식이었고, 조회만 예외였습니다.

같은 필드가 발급 응답과 조회 응답에서 형식이 달랐기 때문에 파서를 하나만 둔 클라이언트가
한쪽에서 깨졌습니다. 이 절 맨 앞의 만료 판정 결함도 같은 뿌리입니다 — 둘 다 PostgreSQL
의 `timestamptz` 텍스트를 RFC3339 로 그대로 본 것입니다.

**이 두 필드를 파싱하시는 코드가 있으면 확인하십시오.** 문자열로 표시만 하신다면 영향이
없습니다.

**동작 변경** — 콘솔 Keys 화면이 폐기된 키를 기본으로 감춥니다

폐기는 항목을 지우지 않고 `is_active: false` 로 바꿀 뿐이고 만료된 항목도 남으므로 목록은
계속 길어집니다. 정렬이 생성 시각 내림차순이라 **방금 폐기한 키가 맨 위에 앉았습니다.**

이제 기본 화면은 살아 있는 키만 받습니다. 「폐기됨 포함」 을 켜면 전량을 받습니다. 정렬은
활성 → 만료 → 폐기 순이고, 같은 등급 안에서는 생성 시각 내림차순이 그대로입니다.
`key_id` · 설명으로 거르는 입력칸이 붙었습니다.

화면에서 폐기 버튼을 누르면 **그 키가 목록에서 사라집니다.** 기본이 활성만이기 때문이고,
「폐기됨 포함」 으로 다시 볼 수 있습니다.

**동작 변경** — 만료된 키가 「활성」 으로 보이던 것을 고쳤습니다

콘솔은 `is_active` 만 보고 배지를 그렸는데, 그 값은 **폐기 여부만** 말합니다. 만료일이 지난
키도 폐기하지 않았으면 `is_active: true` 라, 요청하면 이미 거절되는 키가 화면에서는 활성으로
보였습니다. 만료된 키로 부르면 `403` 에 에러 코드 `InvalidAccessKeyId` 입니다 — 폐기된 키와
같은 응답이라 응답만으로는 둘이 구분되지 않습니다.

만료된 키는 이제 별도 배지로 표시됩니다. 만료와 폐기는 다른 상태이고 되는 방법도 다릅니다 —
만료는 시각이 지나면 저절로, 폐기는 조작으로.

**동작 변경** — `GET /_admin/access-keys` 에 `?active=` 가 생겼습니다

`?active=true` 는 살아 있는 키만, `?active=false` 는 폐기된 키만 돌려줍니다. **파라미터를
생략하면 지금까지와 같이 전량입니다** — 이 엔드포인트를 부르는 기존 자동화는 그대로
동작합니다.

`active` 는 폐기 여부(`is_active`)만 봅니다. 만료된 키도 폐기하지 않았으면 `active=true` 에
들어옵니다.

정렬은 여전히 생성 시각 내림차순이고 커서는 없습니다.

**동작 변경** — `GET /_admin/access-keys/{key_id}` 가 생겼습니다

키 하나의 상태를 봅니다. 지금까지는 전량 목록을 받아 그 안에서 찾아야 했습니다.

이 엔드포인트는 **폐기된 키도 `200` 이고 `is_active: false` 로 돌려줍니다. `404` 는 그
`key_id` 가 없을 때뿐입니다.** 그 구분이 계약입니다 — 폐기를 `404` 로 답하면 「폐기됐다」 와
「애초에 없다」 가 같아지고, 상위 시스템이 폐기된 키를 없는 키로 보아 그대로 재발급합니다.

응답은 목록의 항목과 같은 모양이고 자격증명은 어떤 형태로도 실리지 않습니다. 권한은 목록
조회와 같습니다 — `cas:ReadAccessKeys` 로 열리고 `cas:ManageAccessKeys` 로도 통과합니다.

**동작 변경** — `/_api/buckets/{bucket}/objects` 의 정렬이 바이너리 순서로 바뀌었습니다

`objects` 정렬과 `after` 커서 비교가 DB 기본 collation 에서 **UTF-8 바이너리 순서**
(`COLLATE "C"`)로 바뀝니다. `ListObjectsV2`(`GET /{bucket}`)와 같은 순서이고, 대소문자·
구두점이 섞인 키에서 결과 순서가 달라집니다(바이너리 순서에서는 `Z` 가 `a` 보다 앞섭니다).

콘솔은 서버가 준 순서를 그대로 그리므로 **파일 목록의 표시 순서가 달라집니다.** 깨지는 것은
없습니다. 이 엔드포인트를 직접 부르는 자동화가 순서에 기대고 있다면 확인하십시오.

같은 조회에 **한 레벨의 상한**이 생겼습니다 — 폴더 10,000 개, 훑는 항목 20,000 개.

**직접 파일이 20,000 개를 넘는 레벨에서는 그 아래 하위 폴더가 하나도 보이지 않을 수
있습니다.** 폴더를 찾으려면 그 레벨의 파일을 하나씩 넘어가야 하는데, 걸음이 파일에서 먼저
소진되기 때문입니다. 예: `img/2026/` 에 사진 25,000 장과 폴더 `img/2026/raw/` 가 있으면 파일
목록은 정상이지만 `raw/` 가 트리에 나타나지 않습니다. 응답에는 그 사실이 실리지 않고
(`prefixes` 는 페이지를 나누지 않는 계약이라 「더 있음」을 적을 자리가 없습니다) **서버 로그의
경고 한 줄이 유일한 신호**입니다. 예전 구현은 느린 대신 그 폴더를 찾아냈습니다.

한 레벨에 파일이 그만큼 쌓이는 구조라면 업그레이드 전에 확인하십시오. 찾는 방법과 상한의
자세한 설명은 README 의 「집계 조회 격리」 절에 있습니다.

**동작 변경** — 하위 폴더가 큰 레벨에서 콘솔 목록이 빨라집니다

같은 조회의 비용이 하위 폴더에 든 파일 수가 아니라 **그 레벨의 항목 수**에 비례합니다.
폴더 안에 파일이 몇십만 개든 그 레벨의 응답 시간에는 영향이 없습니다.

**동작 변경** — 「0 개 달라」 는 요청이 빈 응답으로 끝납니다

목록 세 곳이 같은 모양이었습니다 — `GET /{bucket}` 과 `GET /{bucket}?versions` 의
`max-keys=0`, 그리고 `GET /_api/buckets/{bucket}/objects` 의 `limit=0`. 예전에는 「더 있음」
(`IsTruncated=true` · `has_more=true`)이 나오면서 커서는 실리지 않아, 그 값을 보고 다음 장을
요청하는 클라이언트가 같은 응답을 무한히 받았습니다.

이제 셋 다 항목 없음 · 「더 있음」 거짓 · 커서 없음입니다. 1 이상으로 쓰시는 경우 달라지는
것이 없습니다. 콘솔 목록의 폴더 목록(`prefixes`)은 페이지를 나누지 않으므로 `limit` 과
무관하게 그대로 옵니다.

**동작 변경** — 익명으로 통과한 읽기를 셉니다

`auth.anonymousGet` 을 끄면 서명 없이 읽던 소비자가 그 순간 전부 `403` 이 됩니다. 지금까지
**그게 몇이고 누구인지 알 방법이 없었습니다.**

이제 익명으로 통과한 `GET`/`HEAD` 마다 로그 한 줄(`"anonymous GET"`)과 지표
`cas_anonymous_get_total{reason=...}` 이 나갑니다.

| `reason` | 뜻 | `anonymousGet: false` 로 내리면 |
|---|---|---|
| `unsigned` | 서명이 아예 없었다 | **깨집니다.** 자격증명을 배선해야 합니다 |
| `signed_valid` | 서명이 붙었고 그 키가 유효하다 | 안 깨집니다 (정책이 `GetObject` 를 주는 한) |
| `signed_invalid` | 서명이 붙었는데 키가 폐기·만료됐거나 서명이 틀렸다 | **깨집니다.** 키를 고쳐야 합니다 |

무서명과 「폐기된 키로 서명」을 가르는 것이 요점입니다. 한 값으로 보이면 고치는 방법을 알
수 없습니다 — 앞은 자격증명을 새로 주는 일이고 뒤는 있는 키를 되살리는 일입니다.
`signed_invalid` 는 `warn` 으로, 나머지는 `info` 로 나갑니다.

**판정은 바뀌지 않습니다.** 셋 다 지금처럼 `200` 입니다. `signed_valid` 여도 주체는 익명
그대로라 정책 판정이 되살아나지 않습니다 — 그러지 않으면 `GetObject` 가 없는 키로 읽던
소비자가 이 관측 때문에 `403` 이 됩니다.

무서명 요청에는 인증기를 부르지 않습니다. 그쪽이 이 경로의 대다수이고, 부르면 익명
읽기마다 캐시·DB 조회가 붙습니다. 서명이 붙어 있을 때만 검증하므로 읽기 경로의 비용은
그대로입니다.

`anonymousGet: false` 인 배포에서는 이 지표가 늘지 않습니다.

**주의** — `GET /_api/gc/history` 는 최대 90 건입니다

`?limit=N` 의 기본값이 20, 상한이 90 입니다. **오프셋·커서가 없어 90 건을 넘는 이력은 이
API 로 뜰 수 없습니다.** 이 버전에서 바뀐 것이 아니라 처음부터 그랬고, 이번에 문서에
적었습니다(`docs/usage.md`).

**주의** — NoAuth 배포는 현재 기동하지 못합니다

`secrets.secretMasterKey` 를 비운 배포는 설정 로드에서 실패합니다. 차트가 auth 관련
환경변수 일부를 항상 렌더하는데 서버가 빈 값을 무시해, `[auth]` 항목이 불완전한 상태로
남기 때문입니다.

**차트 `0.1.11` 이후 해당되며 이 릴리스에서 바뀐 것은 아닙니다.** auth 를 켠 배포
(`secretMasterKey` 설정)는 영향이 없습니다. 수정은 별도로 냅니다.

`README.md` 와 `docs/` 는 아직 NoAuth 를 동작하는 모드로 서술합니다. 그 표기는 수정과
함께 정리합니다.

**마이그레이션** — 없음

**설정 키** — 제거: `secrets.adminToken`

폐기된 토큰이라 차트에서 걷어냈습니다. **values 에 이 키가 남아 있어도 렌더는 실패하지
않습니다**(Helm 이 안 읽는 키를 무시합니다). 다만 아무 데도 쓰이지 않으므로 지우십시오.

**차트는 이제 `auth-admin-token` Secret 키를 만들지 않습니다.** `useExternalSecret: false`
로 차트가 Secret 을 만드는 경우에도 그렇습니다.

**이미 그 키를 들고 계신 sealed-secret 은 그대로 두셔도 됩니다.** deployment 가
`optional` 로 읽으므로 값이 남아 있으면 서버가 무시했다고 기동 로그에 남깁니다 —
회전하실 때 함께 지우시면 됩니다.

## 0.1.30

image: `int2jieun/cas-server:0.1.23`
digest: `sha256:c9b03aafcc80481bd1eb2764018f6a8e8577b360ac2a03482634ad4eb2604e24`

**동작 변경** — GC 단계별 소요가 API 와 콘솔에 나옵니다

`0.1.27` 부터 GC 는 단계별 소요를 로그 한 줄로 남겼습니다.

```
GC 단계별 소요  phases=... ms_multipart=2 ms_orphan=13729 ms_purge=213
```

그 줄은 GC CronJob 이 아니라 **서버 파드**에 찍힙니다 — Job 은 서버를 curl 로 칠 뿐입니다.
적재 부하가 큰 배포에서는 서버 파드의 로그 보존 창이 1분 미만이라(도입하신 쪽 실측 46초 /
18,372줄), 예정 시각에 맞춰 로그를 붙들고 있어야만 얻는 값이었습니다.

같은 값을 `gc_runs` 에 남깁니다. `GET /_api/gc/last-result` 와 `GET /_api/gc/history` 가
`ms_multipart` · `ms_orphan` · `ms_purge` 를 함께 돌려줍니다.

GC CronJob 은 완료를 감지한 뒤 그 본문을 통째로 로그에 남기므로(`GC 완료: {...}`) **Job
로그에도 들어갑니다.** 콘솔 GC 탭과 Dashboard 의 Last GC 에도 표시됩니다.

측정값이 없는 실행은 `null` 입니다 — 이 버전 이전의 실행, 그리고 `running` · `failed` 로
끝난 실행. `0` 으로 채우지 않습니다: 「0 ms 에 끝났다」와 구분돼야 합니다.

**동작 변경** — `GET /_api/whoami` 의 `can` 이 라우트 기준입니다

`0.1.28` · `0.1.29` 는 정책에 적힌 액션 이름을 그대로 답했습니다. 그래서
`cas:ManageAccessKeys` 만 준 키가 `read_access_keys: false` 로 나오는데, 그 키로 목록 조회는
실제로 열립니다. 라우트가 목록 조회를 `[ReadAccessKeys, ManageAccessKeys]` 중 하나로 열기
때문입니다.

이제 `can` 은 실제로 열리는 것을 답합니다. Manage 만 준 키는 `read_access_keys` 가 `true`,
`cas:RunGc` 만 준 키는 `read_gc` 가 `true` 입니다. 거꾸로는 성립하지 않습니다 — Read 만 준
키는 발급·폐기를 못 하고, ReadGc 만 준 키는 GC 를 실행하지 못합니다.

**콘솔 화면은 영향받지 않습니다.** 콘솔은 두 값을 합쳐 판정하고 있었습니다. `whoami` 응답을
직접 쓰시는 경우에만 해당합니다.

**마이그레이션** — `gc_runs` 에 컬럼 셋 추가

- **영향받는 테이블** — `gc_runs` (`ms_multipart` · `ms_orphan` · `ms_purge`, 셋 다 NULL 허용)
- **예상 소요시간** — 무시할 수준입니다. NULL 기본값의 가산형 `ADD COLUMN` 이라 테이블
  재작성이 없고, `gc_runs` 는 오래된 이력을 정리해 수십 행에 머무릅니다.
- **롤백** — **이 버전은 마이그레이션 `0011` 을 추가하며, 이미지 `0.1.22` 이하로 롤백할 수
  없습니다.** 스키마 호환성과 무관한 sqlx 부기 검사 때문입니다(문서 앞부분 참조). 롤백
  가능한 하한은 이미지 `0.1.23` 입니다. 되돌리려면 `_sqlx_migrations` 에서 `0011` 행을 직접
  지우거나 업그레이드 전 스냅샷을 복원해야 합니다.

**설정 키** — 없음

## 0.1.29

image: `int2jieun/cas-server:0.1.22`
digest: `sha256:5603c3a2c4b74e88f8c4c999adcc3954c321659c3f561a51fbe0767f68fd1d2e`

**동작 변경** — 콘솔의 GC 실행·Dry-run 버튼이 동작합니다

`0.1.21` 에서 그 두 버튼이 `403` 이었습니다. 콘솔이 GC 를 부를 때 쿼리스트링
(`?dry_run=true`)을 경로에 붙인 채 서명해, 서버가 계산한 서명과 어긋났습니다. SigV4 의
정규 요청은 경로와 쿼리를 별도로 다루기 때문입니다.

`0.1.20` 까지는 콘솔이 admin 토큰(무서명)으로 GC 를 불러 드러나지 않았고, `0.1.21` 에서
콘솔이 토큰을 다루지 않게 되면서 노출됐습니다.

**GC 탭의 조회는 `0.1.21` 에서도 정상이었습니다** — 고아 블롭 수, 실행 이력, Dashboard 의
Last GC 는 쿼리가 없어 서명이 맞았습니다. 실행·Dry-run 버튼만 해당됩니다.

**운영 조치** — `0.1.21` 에서 콘솔로 GC 를 돌리셔야 했다면 이 버전으로 올리십시오.
`curl` 로 부르는 경로(GC CronJob 포함)는 `0.1.21` 에서도 정상이었으므로 주기 실행은
영향받지 않았습니다.

**마이그레이션** — 없음
**설정 키** — 없음

## 0.1.28

image: `int2jieun/cas-server:0.1.21`
digest: `sha256:56fbf6a55550a63d95fcdf38f392dcdc3142424d95c2c8bc586a1a757a550892`

**동작 변경** — `/_api/*` 가 실제로 인증을 요구합니다

`0.1.20` 의 CHANGELOG 에 이 경로들이 인증 뒤로 갔다고 적었으나, **`auth.anonymousGet: true`
인 배포에서는 성립하지 않았습니다.** 그 값이 이 차트의 기본값이므로 기본 설치가 전부
해당됐습니다.

익명 GET 판정이 경로를 보지 않고 세그먼트 수만 세어, `/_api/stats` 를 `_api`·`stats` 2개짜리
`/{bucket}/{key}` 로 보고 인증 미들웨어 앞에서 통과시켰습니다. `/_api/blobs/{hash}` 가 `403`
이 아니라 `404` 였던 것도 같은 이유입니다.

`0.1.21` 에서 `_` 로 시작하는 최상위 경로를 익명 판정에서 제외했습니다. 자격증명 없이 친
결과입니다(`anonymousGet: true`, auth 켬).

| 경로 | `0.1.20` | `0.1.21` |
|---|---|---|
| `/_api/stats` · `buckets` · `backends` | `200` | `403` |
| `/_api/blobs/{hash}` | `404` | `403` |
| `/_api/gc/*` | `401` | `401` |
| `/_api/auth-mode` · `/_ui` | `200` | `200` |
| `GET`/`HEAD /{bucket}/{key}` | 익명 허용 | 익명 허용 |

**데이터 평면은 바뀌지 않습니다.** 제외 대상은 예약 경로 넷(`_api`·`_ui`·`_internal`·`_admin`)
뿐입니다. `_` 로 시작하는 이름 전체를 막지 않습니다 — 서버가 버킷 이름을 검증하지 않아
`_foo` 같은 버킷이 실제로 만들어지고, 넓게 막으면 그런 버킷의 익명 읽기가 이 버전에서 조용히
끊깁니다.

**운영 조치** — `/_api/*` 를 자격증명 없이 호출하는 곳이 있으면 이 버전에서 `403` 이 됩니다.
`0.1.20` 에서 이미 끊겼을 것으로 보셨다면 실제로는 아직 동작 중이었을 수 있습니다.

같은 tgz 의 README「노출 주의」절이 `0.1.20` 때 갱신되지 않아 CHANGELOG 와 반대로 적혀
있었습니다. 이 버전에서 맞췄습니다.

**동작 변경** — `GET /_api/config-effective` 가 생겼습니다

지금 그 프로세스에 적용된 설정을 돌려줍니다. 기동 첫 줄 로그와 같은 내용이지만, **로그 보존
창이 짧은 배포에서는 그 줄을 나중에 볼 수 없습니다.** 차트 렌더 결과가 아니라 프로세스가 읽은
값이라 `extraEnv` 오버라이드도 여기 드러납니다.

```json
{
  "db_url": "postgresql://postgres:***@pg/cas",
  "multipart_ttl_secs": 86400,
  "console_enabled": true,
  "auth": { "admin_token": "<set>", "secret_master_key": "<set>", "anonymous_get": true },
  "storage_backends": [
    { "id": "s3-1", "backend_type": "s3", "endpoint": null,
      "access_key_id": "<set>", "secret_access_key": "<set>" }
  ]
}
```

**자격증명은 값으로 나가지 않습니다.** `<set>`/`<unset>` 만 나가고 `db_url` 의 비밀번호는
가려집니다.

백엔드 스토리지 주소(`endpoint`)는 `/_api/backends` 와 같은 기준으로 채웁니다 — root 키,
`cas:ManageAccessKeys` 를 가진 키, `Authorization: Bearer <adminToken>` 셋입니다. 그 밖의
키에는 `null` 입니다.

다른 `/_api/*` 와 같이 SigV4 인증이 필요합니다.

**동작 변경** — `gc.phases` 에서 `orphan` 을 빼고 `fullSweep` 을 끄면 렌더가 실패합니다

`0.1.27` 은 그 조합을 경고 한 줄로만 알렸습니다. 로그 보존 창이 짧은 환경에서 경고는 없는
것과 같고, 오타(`orphn`)는 렌더가 거부하는데 의미상 더 위험한 이 조합은 통과해 가드가
일관되지 않았습니다.

이제 `helm install`·`upgrade` 가 사유와 함께 실패합니다. 회수를 아예 돌리지 않으실 의도라면
`gc.enabled: false` 로 두십시오.

**주의** — 그 조합으로 배포 중이셨다면 이 버전으로 올릴 때 렌더가 실패합니다. `gc.phases` 를
비우거나 `gc.fullSweep.enabled: true` 로 두십시오.

**동작 변경** — `config.multipartTtlSecs` · `config.consoleEnabled` 가 `null` 이면 렌더가 실패합니다

키를 **생략**하는 것은 지금도 정상입니다 — Helm 이 차트 기본값을 병합합니다. 다만 명시적으로
`null` 을 쓰면 `multipart_ttl_secs = 0` 과 `console_enabled = `(빈 값)이 렌더됐습니다.
앞은 진행 중인 업로드의 파트를 조립 전에 회수하고, 뒤는 유효한 TOML 이 아니라 파드가 기동에
실패합니다.

`null` 을 기본값으로 조용히 바꾸지 않고 렌더에서 거부합니다. `false` 와 `0` 은 유효한 값이므로
그대로 통과합니다.

**동작 변경** — 관리 API 조작이 로그에 남습니다

`0.1.20` 까지는 액세스 키 발급·폐기와 정책 추가·삭제가 서버에 아무 흔적도 남기지
않았습니다. 접근 로그에 `POST /_admin/access-keys` 는 찍혔지만, **어떤 키가 만들어졌는지는
응답 본문에만 있어 로그로는 알 수 없었습니다.**

이제 네 조작이 기존 `request_id` 스팬 안에 남습니다.

```
관리: 액세스 키 발급  key_id=CASK… description=… expires_at=…
관리: 액세스 키 폐기  key_id=CASK…
관리: 정책 추가       key_id=CASK… policy_id=… effect=… action=… bucket=… prefix=…
관리: 정책 삭제       key_id=CASK… policy_id=…
```

**비밀키는 남기지 않습니다.** 발급 응답이 평문을 내주는 유일한 자리이고, 로그에 한 번 새면
열람자가 그대로 쓸 수 있습니다.

`RUST_LOG=info` 가 필요하며 차트 기본값이 그것입니다.

**동작 변경** — 없는 대상에 대한 삭제 요청이 `WARN` 으로 남습니다

```
관리: 없는 액세스 키에 폐기 요청 — 부르는 쪽 목록이 실제와 어긋났을 수 있다
관리: 없는 정책에 삭제 요청
```

**HTTP 응답은 `204` 그대로입니다.** 폐기는 멱등이어야 하고, 이미 없는 것을 없애 달라는
요청은 결과적으로 만족되기 때문입니다. 다만 그 요청이 왔다는 것은 **부르는 쪽이 가진 키
목록이 실제와 어긋났다는 신호**이므로 조용히 넘기지 않습니다.

키 관리를 외부 시스템이 대신하는 배포에서는 이 줄이 곧 "회수됐어야 할 키가 남아 있을 수
있다" 는 뜻이 됩니다.

**주의** — 로그 기반 알림을 쓰신다면 규칙을 확인하십시오

위 `WARN` 두 줄이 새로 생깁니다. `WARN` 수준 전체에 알림을 걸어 두셨다면 이 줄들이 함께
걸립니다. 정상 운영에서는 나오지 않는 줄이지만, 대사(對査) 작업 중에는 반복해서 나올 수
있습니다.

**동작 변경** — 관리 API 를 액세스 키로 열 수 있습니다

`0.1.20` 까지 `/_admin/*`(액세스 키 발급·폐기, 정책 관리)는 `secrets.adminToken` 하나만
받았습니다. 그 토큰은 사람별이 아니라 공용 고정 문자열이라 **관리 조작에 누가 했는지가 남지
않고, 회수하려면 값을 바꿔 재배포해야 하며 그러면 그 토큰을 쓰던 모두가 함께 끊깁니다.**

이제 액세스 키에 관리 정책을 붙여 쓸 수 있습니다.

| 액션 | 대상 |
|---|---|
| `cas:ReadAccessKeys` | 키·정책 목록 조회 |
| `cas:ManageAccessKeys` | 키 발급·폐기, 정책 추가·삭제 **+ 목록 조회** |

`cas:ManageAccessKeys` 하나면 콘솔의 키 화면이 열립니다. `cas:ReadAccessKeys` 는 발급·폐기
없이 목록만 여는 감사·대조 전용 자격증명을 만들 때 씁니다.

사람마다 키를 하나씩 주면 관리자를 둘 이상 둘 수 있고, 한 사람을 끊을 때 나머지가 살아
있습니다. 조작은 그 `key_id` 와 함께 로그에 남습니다.

```
관리: 액세스 키 발급 actor="CASKalice…" key_id=CASKnew…
관리: 액세스 키 발급 actor="<bearer>"    key_id=CASKnew…
```

`adminToken` 은 그대로 받습니다. 그 토큰으로 한 조작은 행위자를 특정할 수 없어 `<bearer>` 로
남습니다. 부트스트랩은 이제 root 키가 맡고, GC CronJob 은 GC 토큰을 쓸 수 있습니다
(아래 두 절).

설정 방법은 차트 README 의 "관리 API 자격증명" 을 참고하십시오.

> **키 관리를 대신하는 외부 시스템에는 `adminToken` 이 아니라 액세스 키를 주십시오.**
> 토큰을 주면 그 시스템이 `POST /_internal/gc`(blob 물리 삭제)까지 여는 자격증명을 상시
> 보유하게 됩니다.

**주의** — 기존 키의 권한은 넓어지지 않습니다

정책의 `"*"` 는 **데이터 평면 액션에만** 걸립니다. 관리 권한은 이름을 명시적으로 적은
정책에만 붙습니다. 그러지 않으면 `action: "*"` 로 발급하신 기존 키 전부가 이 버전에서 키
발급·폐기 권한을 얻게 됩니다.

정책이 붙지 않은 기존 키는 관리 권한을 얻지 않습니다. **root 키는 예외입니다** — 아래
「root 키가 관리 평면 전권을 갖습니다」를 보십시오.

**동작 변경** — 정책의 `action` 이름을 검증합니다

`0.1.20` 까지는 자유 문자열이라 `PutObjekt` 같은 오타가 **영원히 아무것에도 걸리지 않는
정책**을 만들었습니다. 만든 쪽은 권한을 준 줄 압니다.

이제 정의되지 않은 이름은 `400` 입니다. `cas:*` 처럼 관리 액션에 와일드카드를 적는 것도
거절합니다 — 그렇게 적으면 아무것도 매치하지 않아, 관리자를 만들었다고 생각한 배포에
관리자가 없는 상태가 됩니다.

**이미 저장된 정책은 그대로 둡니다.** 지금도 아무것에도 걸리지 않으므로 동작이 바뀌지
않습니다. 다만 그런 정책이 있는지 한 번 확인해 보시는 편이 좋습니다 —
`GET /_admin/access-keys/{key_id}/policies` 로 볼 수 있습니다.

**동작 변경** — root 키가 관리 평면 전권을 갖습니다

`0.1.20` 까지 root 키로 `/_admin/*` 을 부르면 `403` 이었습니다. 이제 `200` 입니다.

권한이 넓어진 것이 아니라 **자격증명 하나를 없앤 것**입니다. 그 전에는 관리자가 되려면
`adminToken` 이 있어야 했고, 그래서 운영자는 root 키와 admin 토큰 둘을 유지해야 했습니다.
root 는 이미 데이터 전체를 지울 수 있으므로 관리 평면을 막아 얻는 것이 없고, root 는 SigV4
신원이라 조작이 `key_id=CASKroot` 로 기록됩니다 — `<bearer>` 보다 낫습니다.

**동작 변경** — auth 를 켜면 root 키가 필수입니다

`secrets.secretMasterKey` 를 설정했는데 `secrets.rootAccessKeyId` 또는
`secrets.rootSecretKey` 가 비어 있으면 **서버가 기동하지 않습니다.**

auth 를 켜면 첫 액세스 키를 만들 부트스트랩 신원이 필요한데, 그 자리를 `adminToken` 이
대신하면 관리 조작이 `<bearer>` 로만 남습니다. root 를 요구하면 불변식이 하나가 됩니다 —
**auth 가 켜져 있으면 귀속 가능한 비상 신원이 언제나 하나 존재합니다.**

`secrets.useExternalSecret: false` 인 경우에는 `helm install`·`upgrade` 가 먼저 막습니다.
기본값(`true`)에서는 실제 값이 sealed-secret 안에 있어 차트가 볼 수 없으므로 검사하지
않습니다 — 그 구성에서는 서버의 기동 검사가 유일한 그물입니다.

NoAuth 배포(`secretMasterKey` 가 빔)는 해당하지 않습니다.

**주의** — sealed-secret 에 root 키가 비어 있지 않은지 이 버전으로 올리기 전에 확인하십시오.
`replicaCount` 가 1 이라 기동 거부는 곧 전면 중단입니다.

**동작 변경** — `adminToken` 이 비면 관리 평면이 `401` 로 닫힙니다

`0.1.20` 까지 **auth 를 켜고 `adminToken` 만 비워 두면 `/_admin/*` 이 자격증명 없이
열렸습니다.** 액세스 키 발급까지 됐습니다. 게이트가 "허용 토큰이 하나도 없으면 내부망
전용 환경으로 보고 통과" 라는 규칙이었기 때문입니다 — 그 가정은 auth 자체가 꺼진 배포를
상정한 것인데, `/_admin/*` 은 auth 를 켰을 때만 붙습니다.

root 키를 설정했으니 그것이 관리자겠거니 하고 토큰을 비워 두는 것이 그 구성에 이르는
자연스러운 경로입니다. 위의 "root 키 필수" 와 함께, 그 경로가 이제 안전합니다.

자격증명 없이 친 결과입니다 (auth 켬, `adminToken` 빔).

| 경로 | `0.1.20` | `0.1.21` |
|---|---|---|
| `GET /_admin/access-keys` | `200` | `401` |
| `POST /_admin/access-keys` | `201` (키가 발급됨) | `401` |
| `POST /_internal/gc` | `200` | `401` |

`GET /_internal/metrics` 는 그대로입니다. 읽기 전용이고, 빈 토큰 폴백은 기존 스크레이프
배선을 위한 것입니다.

**동작 변경** — GC 전용 토큰과 GC 액션이 생겼습니다

GC 경로가 `/_admin/*` 과 같은 자격증명을 쓰고 있었습니다. GC 를 도는 주체는 보통 사람이
아니라 CronJob 인데, 주기 실행을 붙이는 순간 **그 Job 의 시크릿이 액세스 키 발급·폐기
권한까지 들게 됩니다.** GC 에 필요한 것은 blob 물리 삭제 하나뿐입니다.

GC 토큰을 설정하면 GC CronJob 이 그것을 씁니다. 그 토큰으로는 `/_admin/*` 이 열리지
않습니다. 켜지 않으면 `adminToken` 으로 돌아가므로 **기존 배포는 그대로 동작합니다.**

**설정은 한 곳입니다.** Secret 의 `auth-gc-token` 키에 값을 넣으면 서버와 CronJob 이 둘 다
그것을 씁니다. 켜기/끄기 값은 없습니다 — 키가 있는지가 그대로 스위치입니다.
`useExternalSecret: false` 로 차트가 Secret 을 만드는 경우에만 `secrets.gcToken` 에 넣으십시오.

SigV4 쪽으로는 액션 둘이 늘었습니다.

| 액션 | 여는 것 |
|---|---|
| `cas:ReadGc` | `GET /_api/gc/*` |
| `cas:RunGc` | `POST /_internal/gc` **+ GC 조회** |

정책의 `"*"` 는 이 둘도 열지 않습니다 — 관리 평면 액션이기 때문입니다. 콘솔 GC 탭은
`cas:ReadGc` 를 가진 키로 로그인하면 그대로 열립니다(`0.1.20` 까지는 `adminToken` 전용이라
키로 로그인한 사람에게는 잠겨 있었습니다).

**운영 조치** — GC CronJob 에서 키 관리 권한을 떼시려면 sealed-secret 에 `auth-gc-token` 키를
추가하십시오. 그것으로 끝입니다 — 서버와 CronJob 이 같은 키를 읽습니다.
하지 않으셔도 됩니다 — 그러면 `adminToken` 을 계속 씁니다.

**동작 변경** — 콘솔에서 Admin Token 입력창이 사라졌습니다

`0.1.20` 까지 콘솔의 GC 탭과 Keys 탭은 상단 입력창에 `adminToken` 을 넣어야 열렸습니다.
위의 세 절로 관리 평면이 모두 정책으로 열리므로 입력창을 없앴습니다. 화면은 로그인한 키의
정책으로 열립니다.

| 화면 | 필요한 권한 |
|---|---|
| Keys 탭 (목록) | `cas:ReadAccessKeys` 또는 `cas:ManageAccessKeys` |
| 키 발급 · revoke 버튼 | `cas:ManageAccessKeys` |
| GC 탭 · Dashboard 의 Last GC | `cas:ReadGc` 또는 `cas:RunGc` |
| GC 실행 · Dry-run 버튼 | `cas:RunGc` |

root 키는 전부 열립니다. 권한이 없는 화면은 탭이 표시되지 않습니다.

같은 변경으로 버튼 노출이 권한과 맞춰집니다. `0.1.20` 의 콘솔은 `GET /_admin/access-keys` 를
호출해 `200` 이면 화면을 열었는데, 그 경로가 `cas:ReadAccessKeys` 와 `cas:ManageAccessKeys`
양쪽으로 열려 둘이 구분되지 않았습니다. `cas:ReadAccessKeys` 만 가진 키에도 발급·revoke
버튼이 표시됐고, 호출하면 `403` 이었습니다. 이제 그 키에는 버튼이 표시되지 않습니다.

`adminToken` 과 GC 토큰은 서버에서 그대로 동작합니다. 콘솔 입력창만 없앴습니다.

**운영 조치** — 콘솔로 GC·키 관리를 하던 계정에는 해당 권한을 가진 액세스 키가 필요합니다.
`adminToken` 으로는 콘솔에서 열리지 않습니다(`curl` 은 그대로입니다). root 키로 로그인하거나
위 표의 정책을 키에 붙이십시오.

**주의** — `cas:ManageAccessKeys` 는 `cas:ReadAccessKeys` 를 함의하지 않습니다. 정책 모델에
계층이 없습니다. 키 화면과 발급 버튼은 `cas:ManageAccessKeys` 하나로 열리지만
`GET /_api/whoami` 의 `read_access_keys` 는 `false` 입니다. 둘 다 필요하면 둘 다 붙이십시오.

> `0.1.30` 에서 `whoami` 가 라우트 기준으로 바뀝니다 — Manage 만 준 키의
> `read_access_keys` 가 `true` 가 됩니다. 이 절의 서술은 `0.1.28`·`0.1.29` 에 해당합니다.

**동작 변경** — `GET /_api/whoami` 가 생겼습니다

호출한 자격증명의 관리 평면 권한을 반환합니다. 콘솔이 화면 구성에 씁니다. 값은 서버 인가
미들웨어와 같은 판정기로 계산합니다.

```json
{
  "key_id": "CASKroot",
  "is_root": true,
  "can": {
    "read_access_keys": true,
    "manage_access_keys": true,
    "read_gc": true,
    "run_gc": true
  }
}
```

각 값은 그 이름을 명시한 정책에만 `true` 입니다. `action: "*"` 정책은 관리 평면에 걸리지
않아 전부 `false` 이고, NoAuth 배포도 전부 `false` 입니다(신원이 없고 관리 라우터가 붙지
않습니다).

다른 `/_api/*` 와 같이 SigV4 인증이 필요합니다.

**동작 변경** — `secrets.adminToken` 을 폐기 예정으로 표시합니다

이 토큰은 `/_admin/*` · GC · 메트릭 셋을 **모두 엽니다.** 좁은 토큰을 설정해도 빠지지
않습니다 — `secrets.gcToken` 을 채워도 `adminToken` 은 GC 를 계속 엽니다. 게이트는 빈 토큰만
후보에서 거를 뿐이고, 둘 다 값이 있으면 둘 다 받습니다.

폐기하는 이유는 무력해서가 아니라 **셋 다 더 좁은 수단이 있는데 이 토큰만 그 셋을 한꺼번에
열기 때문**입니다. `/_admin/*` 은 root 키와 `cas:ReadAccessKeys`·`cas:ManageAccessKeys` 정책
키가, GC 는 `gcToken` 과 `cas:ReadGc`·`cas:RunGc` 가, 메트릭은 `auth.metricsToken` 이 엽니다.
부트스트랩도 위의 「auth 를 켜면 root 키가 필수」로 root 키가 맡습니다. 그래서 이 토큰은
대체 불가능한 자리를 갖지 않으면서 `gcToken`·`metricsToken` 으로 좁혀 둔 분리만 되돌립니다 —
GC CronJob 에 `gcToken` 만 주더라도 `adminToken` 을 쥔 쪽은 키 발급·폐기까지 할 수 있습니다.

**동작은 이 버전에서 바뀌지 않습니다.** 토큰은 그대로 받고 `gcToken`·`metricsToken` 의
폴백도 그대로입니다. 달라지는 것은 auth 를 켠 배포에서 값이 설정돼 있으면 기동 시 경고가
한 줄 뜨는 것뿐입니다.

```
auth.admin_token이 /_admin/*·GC·메트릭 셋을 모두 엽니다. 좁은 토큰을 설정해도 빠지지
않습니다 — auth.gc_token을 채워도 admin_token은 GC를 계속 엽니다.
...
이미지 0.1.24에서 제거됩니다. 그 전에 auth.gc_token과 auth.metrics_token을 채우고
auth.admin_token을 비우십시오.
```

NoAuth 배포에서는 경고하지 않습니다. 그 모드에는 SigV4 신원이 없어 `adminToken` 이 아직
GC·메트릭을 여는 실제 수단입니다.

**운영 조치** — 제거는 **이미지 `0.1.24`** 입니다. 그 전에 `secrets.gcToken` 과
`auth.metricsToken` 을 채우고 `secrets.adminToken` 을 비우십시오. Secret 키
`auth-admin-token` 자체는 제거 시점까지 필수로 남습니다(`deployment` 가 `optional` 없이
참조합니다) — 값만 비우면 됩니다.

**주의** — 제거되면 `secrets.gcToken` · `auth.metricsToken` 의 `adminToken` 폴백도 함께
사라집니다. 두 값이 비어 있으면 **결과가 서로 다릅니다.**

| 경로 | `gcToken`/`metricsToken` 이 빈 채로 `adminToken` 이 사라지면 |
|---|---|
| `POST /_internal/gc` · `GET /_api/gc/*` | `401` — GC CronJob 이 실패합니다 |
| `GET /_internal/metrics` | **열립니다.** 무인증으로 `200` 입니다 |

메트릭 경로에는 SigV4 분기가 없어 액세스 키로 열리지 않고, 두 토큰이 다 비면 닫히는 것이
아니라 통과시킵니다(기존 스크레이프 배선을 위한 폴백입니다). `/_admin/*` · GC 와 다릅니다.

`auth.metricsToken` 을 반드시 함께 채우십시오. 두 토큰이 다 비면 이미지 `0.1.21` 부터 기동
시 경고가 뜹니다.

```
GET /_internal/metrics가 인증 없이 열려 있습니다 — auth.metrics_token과
auth.admin_token이 둘 다 비어 있습니다.
```

**`0.1.24` 에서는 이 경로도 함께 닫힙니다.** `adminToken` 을 제거하는 같은 릴리스에서
metrics 게이트를 `/_admin/*`·GC 와 같은 판정으로 바꿉니다 — **auth 를 켠 배포**에서 두
토큰이 다 비면 열리는 것이 아니라 `401` 이 됩니다. NoAuth 배포는 지금처럼 열린 채
둡니다(빈 토큰 폴백의 근거가 실제로 성립하는 쪽입니다).

폐기가 곧 노출이 되지 않도록 두 변경을 같은 릴리스에 넣는 것입니다. 다만 그때
`auth.metricsToken` 이 비어 있으면 **스크레이프가 `401` 로 끊깁니다** — 그 전에 채워
두십시오.

**동작 변경** — `auth.adminToken` 게이트를 없앴습니다

GC CronJob 이 Authorization 헤더를 붙일지 정하던 불리언 값입니다. 이제 **Secret 에 값이
있는지가 그대로 스위치**이므로 지웠습니다.

그 게이트는 Secret 과 어긋날 수 있었고, 어긋난 한쪽은 잘못된 상태였습니다.

| Secret `auth-admin-token` | `auth.adminToken` | `0.1.27` | 이 버전 |
|---|---|---|---|
| 값 있음 | `true` | 헤더 붙음 | 같음 |
| 값 있음 | `false` | **헤더 없음 → GC 트리거가 401, 회수가 영영 안 돎** | 헤더 붙음 |
| 빈 값 | 무엇이든 | 헤더 없음 | 같음 |

둘째 줄이 고쳐집니다. `deployment` 는 `auth-admin-token` 을 필수로 참조하므로 그 키에 값이
있으면 **서버는 그 토큰을 요구합니다** — CronJob 만 안 보내는 상태였습니다.

**values 에 `auth.adminToken` 이 남아 있어도 렌더는 실패하지 않습니다**(Helm 이 안 읽는 키를
무시합니다). 정리하실 때 지우시면 됩니다.

트리거가 `401` 이면 Job 이 사유를 적고 실패합니다. 전에는 토큰이 비었는지를 미리 검사했는데,
그 검사는 "비었다" 만 잡고 "틀렸다"·"회전 뒤 어긋났다" 는 놓쳤습니다.

**마이그레이션** — 없음

**설정 키**

| 키 | 기본값 | 뜻 |
|---|---|---|
| `secrets.gcToken` | `""` | GC 토큰 문자열. `useExternalSecret: false` 일 때만 쓰입니다 |
| `image.digest` | `""` | 값이 있으면 `tag` 대신 이것으로 핀합니다 (`repository@sha256:...`) |

Secret 키 `auth-gc-token` 이 늘었습니다(`optional` — 없어도 파드는 기동합니다).

제거: `auth.adminToken` (위 참고).

**동작 변경** — 이미지를 digest 로 핀할 수 있습니다

태그는 같은 이름으로 다시 밀릴 수 있어 "지금 무엇을 돌리고 있는가" 를 확정하지 못합니다
(2026-08-21 리포트 4-5 ⑵). 이 버전부터 각 릴리스의 digest 를 **CHANGELOG 절 맨 위에 `image`
와 함께** 싣고, `image.digest` 로 그 값을 핀할 수 있습니다.

```yaml
image:
  repository: int2jieun/cas-server
  digest: "sha256:..."   # 이 값이 있으면 tag 는 무시됩니다
```

렌더 결과가 `int2jieun/cas-server@sha256:...` 가 됩니다. 비워 두면 지금까지와 같이 `tag` 로
참조하므로 **기존 배포는 그대로입니다.**

## 0.1.27

image: `int2jieun/cas-server:0.1.20`

차트 기본값만 쓰신다면 달라지는 것은 이미지 쪽 동작 넷입니다. 새로 추가된 설정 키 넷은
모두 기본값이 이전 동작이라, 손대지 않으면 아무것도 바뀌지 않습니다.

**동작 변경** — `/_api/*` 가 인증을 요구합니다

`0.1.19` 까지는 `auth` 를 켠 배포에서도 이 경로들이 자격증명 없이 응답했습니다. 이제
데이터 평면과 같은 SigV4 서명을 요구합니다.

| 경로 | `0.1.19` | `0.1.20` |
|---|---|---|
| `/_api/stats` · `/_api/buckets` · `/_api/backends` · `/_api/blobs/{hash}` | 무인증 `200` | `403` |
| `/_api/gc/last-result` · `/_api/gc/history` · `/_api/gc/orphan-count` | admin 토큰 | 변화 없음 (admin 토큰) |
| `/_api/auth-mode` | 무인증 `200` | 변화 없음 — 본문은 `{"enabled":true}` 하나입니다 |
| `/_ui` | 무인증 `200` | 변화 없음 — 페이지 껍데기이고 데이터는 서명 요청으로 받습니다 |

뒤의 둘을 연 채로 둔 것은 의도입니다. 콘솔은 자격증명을 물어보기 전에 인증이 켜져 있는지
알아야 하고, 그 판단을 스스로 서명해서 할 수는 없습니다. 무인증 표면이 0 이 되는 것은
아니므로 적어 둡니다.

브라우저 콘솔은 이미 SigV4 를 만들고 있어 그대로 동작합니다.

**동작 변경** — `/_api/buckets` 기본 응답에서 오브젝트 개수가 빠집니다

`object_count` 가 `?counts=true` 를 준 요청에서만 채워집니다. 목록만 필요한 호출이
`object_versions` 를 건드리지 않게 하려는 것입니다. 콘솔은 개수를 함께 청하므로 화면은
그대로이고, 그 요청이 시간 안에 끝나지 못하면 개수만 빠진 목록을 띄웁니다.

**동작 변경** — 중단된 GC 실행이 이력에 남습니다

`0.1.19` 까지는 실행이 **끝날 때만** 기록해서, 프로세스가 중간에 죽으면 행이 아예
없었습니다. 이제 시작 시점에 `status: running` 으로 행을 만들고 끝에서 갱신합니다.
중단된 실행은 `running` 인 채로 `/_api/gc/last-result` 와 `/_api/gc/history` 에 남습니다.

`dry_run` 실행은 이력을 만들지 않습니다. 동시 실행으로 건너뛴 호출도 남기지 않습니다 —
그것은 실패가 아닙니다.

**동작 변경** — GC 완료 로그에 단계별 소요가 찍힙니다

```
GC 단계별 소요  phases=multipart,orphan,purge ms_multipart=2 ms_orphan=13729 ms_purge=213
```

GC 가 오래 걸릴 때 어느 단계인지 이 줄로 갈립니다. `RUST_LOG=info` 가 필요하고 차트
기본값이 그것입니다.

**설정 키** — `gc.phases` · `gc.fullSweep.*`

GC 를 돌릴 단계를 고릅니다. 쉼표 구분 `multipart`, `orphan`, `purge` 이고, 비우면 세 단계
모두 — 기본값이 그것입니다.

`orphan` 만 `blobs` 전체를 훑어 데이터가 늘어나는 만큼 실행 시간이 함께 늘어납니다.
나머지 둘은 인덱스로 처리되어 규모의 영향을 받지 않습니다. blobs 200만 /
object_versions 358만 환경에서 `ms_orphan=13729`, `ms_purge=213~319`, `ms_multipart=2~5`
였고, `multipart,purge` 편성은 324 ms 로 끝났습니다.

```yaml
gc:
  schedule: "0 2 * * 0"
  phases: "multipart,purge"    # 주간: 저렴한 단계만
  fullSweep:
    enabled: true
    schedule: "0 3 1 * *"      # 월간: 전체
```

`fullSweep` 을 켜면 전 단계를 도는 두 번째 CronJob 이 생깁니다. `phases` 에서 `orphan` 을
뺐다면 반드시 켜십시오 — 빼고 끄면 참조가 사라진 blob 이 회수되지 않고 계속 쌓입니다.
그 조합은 막지 않지만 매 실행 경고를 남깁니다.

주기를 정하는 기준은 `docs/usage.md` 의 "주기를 정하는 기준" 을 참고하십시오. 스캔 비용은
회수 대상 개수와 무관하므로, 삭제와 덮어쓰기가 드문 배포라면 자주 훑을 이유가 없습니다.

`phases` 에 정의되지 않은 이름을 적으면 `helm` 이 렌더에서 거부합니다. 공백은 자동으로
제거되므로 `"multipart, purge"` 로 적어도 됩니다.

**설정 키** — `config.multipartTtlSecs`

GC 가 미완료 멀티파트 업로드를 만료로 보는 기준(초). 기본 `86400`(24시간)으로 이전과
같습니다. `0.1.19` 까지는 코드 고정값이라 바꿀 수 없었습니다.

시험 환경에서 짧게 잡으라고 뺀 값입니다. **운영에서 짧게 잡지 마십시오** — 진행 중인
업로드의 파트가 조립 전에 회수되면 그 업로드가 `5xx` 로 실패합니다.

**설정 키** — `config.consoleEnabled`

`/_ui` 와 콘솔용 `/_api/*` 를 마운트할지. 기본 `true` 로 이전과 같습니다.

`false` 로 두면 그 경로들에 핸들러가 붙지 않습니다. 인증이 꺼진 배포에서는 `404`, 켜진
배포에서는 인증 미들웨어가 먼저 걸러 `403` 이고, 어느 쪽이든 유효한 자격증명으로도
응답하지 않습니다.

`/_api/gc/*` 와 `/_internal/*` 는 admin 토큰 라우터에 있어 남으므로, **콘솔을 끄고도
GC CronJob 을 그대로 쓸 수 있습니다.**

**마이그레이션** — 없음

**호환성** — 위 설정 키 넷은 이미지 `0.1.20` 이상이 필요합니다

그 이하 이미지는 `multipart_ttl_secs` 와 `console_enabled` 를 무시하고, `phases` 를 받은
`/_internal/gc` 는 그 파라미터를 무시한 채 전 단계를 돕니다. 차트는 `image.tag` 로 버전을
핀하므로 함께 올리면 문제되지 않습니다.

**운영 조치** — `/_api/*` 를 콘솔 밖에서 호출하는 곳이 있는지 확인하십시오

스크립트나 모니터링이 `/_api/stats` · `/_api/buckets` 등을 자격증명 없이 치고 있었다면
이 버전에서 `403` 이 됩니다. SigV4 서명을 붙이거나, 해당 경로가 admin 토큰 쪽
(`/_api/gc/*`)이면 지금처럼 토큰만으로 됩니다.

## 0.1.26

image: `int2jieun/cas-server:0.1.19`

이미지 릴리스입니다. 차트 템플릿은 바뀌지 않았고, `image.tag` 와 `appVersion` 만 올렸습니다.

**동작 변경** — 인증 실패가 원인별로 다른 에러 코드를 반환합니다

`0.1.18` 까지는 원인과 무관하게 전부 `403 InvalidAccessKeyId` + `invalid credentials` 였습니다.
원인이 다른 실패를 클라이언트도 운영자도 구분할 수 없었습니다.

| 무엇 | `0.1.18` | `0.1.19` |
|---|---|---|
| Authorization 헤더·presigned 쿼리 형식 오류 | `403 InvalidAccessKeyId` | `400 AuthorizationHeaderMalformed` |
| 서명 불일치 | `403 InvalidAccessKeyId` | `403 SignatureDoesNotMatch` |
| 자격증명 없음 | `403 InvalidAccessKeyId` | `403 AccessDenied` |
| 요청 시각이 15분 넘게 어긋남 (헤더 인증 경로) | `403 InvalidAccessKeyId` | `403 RequestTimeTooSkewed` |

상태코드가 바뀌는 것은 첫 줄 하나뿐입니다. 나머지는 403 그대로이고 코드 문자열만 갈립니다 —
AWS S3 도 서명 불일치에 403 을 쓰므로 규약을 따른 것입니다. 키가 없는 것·비활성인 것·
유효기간이 지난 것은 클라이언트에게 계속 하나로(`InvalidAccessKeyId`) 보입니다.

**동작 변경** — SigV4 의 region 을 더 이상 검사하지 않습니다

`0.1.18` 까지는 자격증명 스코프의 region 이 `cas-default` 가 아니면 거부했습니다. 서명 키는
클라이언트가 선언한 region 으로 유도하므로 이 검사는 암호학적으로 필요한 것이 아니었고,
S3 호환 클라이언트의 기본 설정(boto3 는 지정하지 않으면 `us-east-1`)을 막고 있었습니다.

이제 임의 region 으로 서명해도 동작합니다. `service` 는 계속 `s3` 여야 합니다.

**동작 변경** — 조인이 필요한 용량 세 값만 옵트인이 됩니다

**`blobs` 테이블 단독 집계는 그대로 나옵니다.** `blob_count` 와 `physical_size_bytes` 는
조인이 없어 뺄 이유가 없었고, 콘솔의 `Blobs (physical)` 카드도 그대로입니다.

`null` 이 되는 것은 `object_versions` × `blobs` 조인을 요구하는 셋뿐입니다.

| 엔드포인트 | 필드 | 뜻 |
|---|---|---|
| `/_api/stats` | `logical_size_bytes` | live 오브젝트가 참조하는 논리 용량 |
| `/_api/stats` | `live_physical_size_bytes` | 그중 고유 blob 의 용량 |
| `/_api/buckets` | `total_size_bytes` | 버킷별 용량 |

`?sizes=true` 를 붙이면 채워집니다. 한 문장에 두면 규모가 커졌을 때 이 셋이
`statement_timeout` 에 걸리면서 조인이 필요 없는 나머지 값까지 함께 죽어 화면 전체가
비었습니다 — 그것이 이 변경의 이유입니다.

**콘솔에서 달라지는 곳은 둘입니다.**

- `Dedup Ratio` 카드가 **개수 기준**으로 먼저 그려집니다. 용량 기준은 "용량 기준 계산"
  링크를 눌렀을 때 따로 요청합니다.
- **버킷 목록에서 버킷별 용량이 사라집니다.** 목록은 `?sizes=true` 를 붙이지 않으므로
  오브젝트 개수만 표시됩니다. 그 값을 되살리려면 조인이 필요하고, 지금 규모에서는
  인덱스가 들어가야 30초 안에 끝납니다 — 다음 이미지에서 인덱스와 함께 다룹니다.

`?sizes=` 는 `true`/`false` 만 받습니다. `?sizes=1` 이나 값 없는 `?sizes` 는 `400` 이고
그 응답 본문은 XML 이 아닌 평문입니다.

**동작 변경** — 그 밖의 응답·로그

- 등록되지 않은 `/_api/*` 경로가 `404` 를 반환합니다. `0.1.18` 까지는 무인증 요청에
  내부 타입명이 담긴 `500` 이 나갔습니다.
- `/_api/backends` 의 `endpoint_url`(백엔드 스토리지 실주소)이 admin 토큰이 있을 때만
  나갑니다. 토큰 없이 부르면 그 필드가 `null` 입니다. 목록·용량은 그대로입니다.
- 인증 실패 로그에 `reason` 과 `key_id` 가 붙습니다. `reason` 은 고정 문자열이라 알림
  규칙을 걸 수 있습니다: `no_credentials` · `malformed_header` · `unknown_key` ·
  `key_inactive` · `key_expired` · `secret_undecryptable` · `clock_skew` ·
  `presigned_expired` · `signature_mismatch`. 인증 처리 자체가 실패하면(예: 인증 조회 중
  DB 오류) `other` 이고, 그때는 응답도 `500` 입니다. `key_id` 는 요청이 **주장한** 값이고
  검증된 것이 아닙니다.
- `db_acquire_timeout_secs` 관련 기동 경고가 없어졌습니다. 절대 임계값(`>= 12`)이라
  권장값대로 맞춘 배포에서도 떴고, 서버 기본값이 30 이라 사실상 항상 떴습니다.
  아래 `readiness_probe_timeout_secs` 를 설정하면 실제 프로브 값과 비교합니다.
- GC 결과의 `errors` 가 세는 대상이 늘었습니다. 파트 목록을 DB 에서 읽지 못한 경우가
  새로 잡힙니다. `0.1.18` 은 애초에 그 목록을 읽지 않았으므로(정리를 프리픽스 열거로만
  했습니다) 셀 것도 없었습니다. **값이 올라간 것이 곧 악화는 아니고, 예전에는 존재하지
  않던 판정 지점이 생긴 것입니다.**
- 파트 정리가 실패한 업로드는 `ListMultipartUploads` 에 남습니다. 완료된 업로드가 그
  목록에 보일 수 있고, 정리가 성공하면 곧바로 사라집니다. 그 목록으로 lifecycle 집행을
  판정하실 때는 `errors` 가 0 인지 함께 보십시오.

**동작 변경** — 완료된 업로드의 `upload_id` 가 잠시 살아 있습니다

`0.1.19` 는 멀티파트 완료 시 **커밋을 먼저 하고 파트를 나중에 지웁니다.** 커밋이 실패했을 때
파트가 남아 있어야 클라이언트가 재시도할 수 있기 때문입니다 — `0.1.18` 은 순서가 반대라,
커밋이 실패하면 조립본과 파트가 함께 사라져 그 업로드를 되살릴 수 없었습니다.

대가로, 파트 정리가 끝나기 전까지 그 `upload_id` 가 유효한 상태로 남습니다. 그 사이에는
`UploadPart` 가 받아들여지고 `CompleteMultipartUpload` 를 다시 부를 수 있습니다.
**실제 S3 는 완료 후 `NoSuchUpload` 를 반환하므로 이 부분이 다릅니다.**

- **정상 경로에서는 밀리초 단위**입니다. 정리가 끝나면 곧바로 사라집니다.
- **정리가 실패하면 GC 가 치울 때까지**입니다. 서버는 24시간이 지난 업로드를 GC 로
  정리하므로, 주간 CronJob(`gc.schedule`) 기준 최대 8일가량입니다.
- 같은 파트 목록으로 재시도하면 **같은 내용이라 결과가 같습니다.** 내용이 달라지려면
  완료한 뒤에 파트를 더 올리고 다시 완료해야 합니다.

닫으려면 "완료됨" 표시를 DB 에 두어야 하고 그것은 마이그레이션입니다. 그러면 이 버전의
롤백 안전이 깨지므로, 이번에는 넣지 않고 여기에 적습니다.

**호환성** — 응답 필드 셋이 nullable 이 됩니다

`logical_size_bytes` · `live_physical_size_bytes` · `total_size_bytes` 를 숫자로 기대해
파싱하는 소비자는 `?sizes=true` 로 옮겨야 합니다. 콘솔 화면은 이 릴리스에서 함께
고쳤으므로 조치가 필요 없습니다.

상태코드로 분기하는 클라이언트 래퍼가 있으면 위 첫 표의 `403` → `400` 한 줄을 확인하십시오.
형식 오류는 재시도해도 성공하지 않으므로 400 이 맞습니다.

**마이그레이션** — 없음. 롤백 안전

이 버전은 마이그레이션 파일을 추가하지 않습니다. 이미지 `0.1.18` 로 되돌릴 수 있습니다.

다만 **DB 에 남는 상태가 하나 있습니다.** 파트 정리가 실패하면 완료된 업로드의
`multipart_uploads` 행이 남습니다. `0.1.18` 로 롤백하면 그쪽 GC 는 목록 API 에 의존하는
옛 정리 경로로 그 행을 집으므로, `list-objects-v2` 가 실패하는 백엔드에서는 매 GC 패스마다
`errors` 가 올라갑니다. 롤백 후 `errors` 가 계속 오르면 이것일 수 있습니다.

**설정 키** — `readiness_probe_timeout_secs` 하나가 늘었습니다

이미지 쪽 키이고 차트 값으로는 노출하지 않습니다. 이 배포의 `readinessProbe.timeoutSeconds`
값을 넣으면 서버가 기동 시 `db_acquire_timeout_secs` 와의 관계를 실제로 검사하고, 어긋날
때만 경고합니다. 넣지 않으면 검사하지 않습니다 — 프로브 값은 서버가 볼 수 없으므로
추측으로 경고하지 않습니다.

```yaml
extraEnv:
  - name: CAS__READINESS_PROBE_TIMEOUT_SECS
    value: "22"
```

차트는 렌더 시점에 이미 같은 관계를 검증합니다(`readinessProbe.timeoutSeconds` >
`config.dbAcquireTimeoutSecs`). 이 키는 그 검증이 보지 못하는 `extraEnv` 오버라이드를
잡기 위한 것이므로, 차트 값만 쓰신다면 설정하지 않아도 됩니다.

**주의** — 유효한 액세스 키 ID 를 열거할 수 있게 됩니다

"키 없음"(`InvalidAccessKeyId`)과 "서명 불일치"(`SignatureDoesNotMatch`)가 갈리므로,
임의의 키 ID 로 아무 서명이나 보내면 그 키의 존재 여부를 알 수 있습니다. AWS S3 도 같은
대가를 치르고 구분하며, 진단 가치가 크다고 판단해 그렇게 했습니다. 받아들이기 어려우면
알려 주십시오 — 로그 분리만 남기고 응답을 되돌리는 형태도 가능합니다.

이 서버에는 인증 시도에 대한 속도 제한이 없습니다. `service.type` 을 `ClusterIP` 로 두고
네트워크 경계 뒤에 놓는 기존 권고가 그대로 유효합니다.

## 0.1.25

image: `int2jieun/cas-server:0.1.18` (변경 없음)

**문서·주석만 바뀝니다.** 템플릿에는 손대지 않았고 렌더된 설정 내용(`default.toml`)도
`0.1.24` 와 동일합니다.

**다만 파드는 교체됩니다.** 차트 버전이 오르면 ConfigMap 의 `helm.sh/chart` 라벨이 바뀌고,
Deployment 의 `checksum/config` 애노테이션이 그 오브젝트를 해싱하므로 값이 달라집니다.
`updateStrategy: Recreate` 이므로 그 사이 **짧은 전면 중단**이 있습니다(`replicaCount: 1`).
설정이 바뀌어서가 아니라 라벨이 바뀌어서입니다 — 급하지 않다면 다음 이미지 릴리스와 함께
올리셔도 됩니다.

**정정** — `parts/` 프리픽스의 lifecycle 규칙 안내가 틀렸습니다

`0.1.24` 는 `AbortIncompleteMultipartUpload` 를 두라고 적었습니다. **그 규칙은 스토리지
자신의 네이티브 멀티파트 상태에만 듣는데, cas-server 는 파트를 평범한 객체로 그 프리픽스
아래 씁니다.** 그대로 걸었다면 아무것도 회수하지 않으면서 조치된 것으로 보였을 것입니다.

프리픽스가 셋이고 필요한 규칙이 각각 다릅니다 — `objects/` 는 `AbortIncompleteMultipartUpload`
**만**(`Expiration` 을 걸면 데이터가 지워집니다), `tmp/` 는 둘 다, `parts/` 는 `Expiration` 만.
표와 근거는 README 의 "오브젝트 스토리지 lifecycle 규칙" 절에 있습니다.

**정정** — `storage.s3.keyPrefix` 를 비우면 루트가 아니라 `cas/` 입니다

서버가 그 값을 지정하지 않으면 `cas/` 로 폴백합니다. 차트 기본값이 빈 문자열이라 실제 키는
`cas/objects/…` 입니다. lifecycle 규칙이나 버킷 탐색을 이 값 기준으로 잡아야 합니다.

**정정** — 동시 업로드 상한과 DB 풀 크기의 관계는 판정 보류입니다

`0.1.24` 의 `values.yaml` 주석과 이 문서가 "두 값은 서로 다른 자원이라 맞출 이유가 없다"고
확정형으로 적었습니다. 그 결론을 철회하고 판정 기준(두 지표의 동시 표본)으로 바꿨습니다.
커넥션이 쿼리당 잡힌다는 기전 자체는 그대로 맞습니다.

**정정** — S3 모드의 신규 업로드 배정은 round-robin 입니다

`architecture.md` 4.4 가 "가용 공간 최대"라고 적었는데 그것은 NFS 모드입니다. S3 는 잔여
용량을 읽을 수단이 없어 등록 순서 round-robin 입니다.

**추가** — 노출 주의 절

`/_ui` 와 `/_api/*` 는 `/_api/gc/*` 셋을 뺀 전부가 무인증이고 끄는 설정 키가 없습니다.
`service.type: NodePort` 기본값과 겹치면 표면이 클러스터의 모든 노드가 됩니다. README 에
경로별 인증 표와 완화 방법을, `docs/usage.md` 의 UI 접속 안내에 같은 주의를 넣었습니다.

**추가** — Operator 없는 Prometheus 용 스크레이프 설정

`ServiceMonitor` 는 Prometheus Operator 가 없으면 아무 일도 하지 않습니다(CRD 만 있는
클러스터에서도 그렇습니다). `scrape_configs` 형태와 토큰 파일 마운트 방법을 README 에
넣었습니다. 포트는 **이름이 `http`** 이고, Secret 은 네임스페이스 자원이라 Prometheus 쪽에
복사본이 필요합니다.

**정정** — `cas_blob_dedup_total` 은 중복률이 아닙니다

이 카운터가 세는 것은 **PUT 이 기존 blob 을 만난 횟수**입니다. `CopyObject` 는 기존 blob 을
가리키는 행만 추가하므로 이 값이 움직이지 않고, 프로세스 수명 카운터라 파드가 바뀌면 `0` 부터
다시 셉니다. **데이터셋 전체의 중복률을 이 값으로 읽으면 크게 어긋납니다** — 지표 명세표에
그 구분과 개수 기준 중복률을 구하는 방법을 적었습니다.

**추가** — 노출 지표 명세표

12종의 타입·단위와 **어느 풀을 보는지**를 README 에 표로 넣었습니다. `cas_db_pool_*` 는
요청 경로 풀만 보고하므로 그 값으로는 집계 격리 여부를 판정할 수 없습니다.

**정정** — 그 밖에

- `gcStatementTimeoutSecs` 값을 "현재 소요의 몇 배"로 잡으라는 안내를 철회했습니다. GC 소요가
  주당 약 3배로 늘고 있어 어떤 배수도 몇 주면 소진됩니다.
- `dry_run=true` 실행은 `gc_runs` 에 남지 않습니다(이전에는 "잘린 실행은 기록된다"고만 적었습니다).
- `dry_run=true` 는 `requestTimeoutSecs`(120초)에 걸리고, 408 이후에도 DB 쿼리는 계속 돕니다.
  in-flight 플래그를 거치지 않아 주기 실행이 겹쳐 쌓일 수 있습니다.
- 메모리 바닥값 판정 PromQL 의 `pod=~"cas-server.*"` 셀렉터는 fullname 을 따릅니다 — 릴리스명이
  다르면 **빈 그래프가 오류 없이** 나옵니다.
- `gcDbMaxConnections: 0` 은 ConfigMap 에서 생략되어 서버 기본값 `2` 가 적용됩니다.
- S3 백엔드는 용량 필드가 `null` 이고 `/_internal/health` 의 백엔드 검사도 항상 통과합니다.
- `0.1.18` 이후의 상태 코드(`408`, `412`, `503 SlowDown` 두 갈래)를 `architecture.md` 에 넣었습니다.
- 이미지 태그 확인 명령이 줄 이음 오타로 실행되지 않던 것을 고쳤습니다.
- `rollout restart` 대상이 릴리스명이 아니라 fullname 임을 명시했습니다.
- 미참조 키 게이트가 실제로 잡은 것은 셋입니다. `config.requestTimeoutSecs` 는 values 에 선언
  자체가 없어 그 게이트가 아니라 문서 대조로 찾았습니다.
- `storage.nfs.backends[].accessMode` 를 항목 예시에 넣었습니다.
- 항목당 바이트를 `190~240` 으로 통일했습니다.

---

## 0.1.24

image: `int2jieun/cas-server:0.1.18`

**호환성** — 차트 자체는 0.1.17 이미지로도 렌더·기동됩니다. 다만 아래 항목 중
`이미지 0.1.18` 이라고 표시된 것은 그 이미지에서만 효과가 있습니다. 0.1.17 이하에서
`auth-metrics-token` 을 넣으면 서버가 무시하므로 그 토큰으로 스크레이프하면 401 이
되고, 새로 추가된 `config.stats*` 키도 무시됩니다.

**운영 조치** — 이 릴리스에는 **되돌릴 수 없는 데이터 유실 경로 수정**이 포함됩니다
(아래 첫 항목). 이미지를 함께 0.1.18 로 올리십시오. 차트만 올리면 그 수정은 들어가지 않습니다.

**동작 변경** — 이미지 0.1.18: 커밋 응답이 유실될 때 살아있는 blob 을 지우던 문제를 고쳤습니다

메타데이터 커밋이 실패로 보고되면 방금 쓴 blob 을 되돌립니다. 그런데 **커밋 실패가
"커밋되지 않음"을 뜻하지는 않습니다** — PostgreSQL 이 커밋을 완료한 뒤 커넥션이 끊겨
응답만 유실되는 경우가 있습니다. 그때도 blob 을 지우고 있었습니다.

결과는 **커밋된 객체가 삭제된 파일을 가리키는 상태**입니다. GC 의 orphan 판정은 살아있는
참조를 보므로 이 blob 을 영원히 손대지 않고, 삭제가 성공하면 로그도 남지 않았습니다.
발견되는 시점은 최종 사용자가 그 객체를 GET 할 때입니다.

이제 되돌리기 전에 blob 레코드의 존재를 확인해 세 갈래로 갈립니다.

| 확인 결과 | 판단 | 조치 |
|---|---|---|
| 레코드 없음 | 트랜잭션이 진짜 롤백됐다 | 지운다 (기존 동작) |
| 레코드 있음 | 커밋 응답 유실 또는 동시 커밋 | **보존** + 경고 로그 |
| 확인 실패 | 판별 불가 | **보존** + 경고 로그 |

불확실할 때 보존하는 쪽을 택했습니다 — 회수되지 않은 blob 은 비용이고 실체 없는
참조는 되돌릴 수 없는 유실이라 비대칭이 명확합니다. 멀티파트 완료 경로에도 같은 수정이
들어갔습니다.

관련해 로그 문구 하나를 정정했습니다. 커밋 실패 후 정리까지 실패한 경우를
"GC 대상으로 남김"이라고 적었는데 **사실이 아닙니다** — GC 는 blob 레코드를 기준으로
열거하므로 레코드가 없는 파일은 볼 수 없습니다. "GC 가 볼 수 없는 미추적 blob으로 남음"
으로 고쳤습니다.

**동작 변경** — 이미지 0.1.18: 집계 조회를 커넥션 1개짜리 별도 풀로 격리했습니다

`/_api/stats`, `/_api/buckets`, `/_api/buckets/{bucket}/objects` 의 서브폴더 조회,
`/_api/backends` 의 blob 집계, orphan 카운트는 전 테이블 집계입니다.
2026-08 운영 사례에서 이 경로의 조인이 디스크로 스필하며 임시 파일 **352.8 GB** 를 만들고
적재를 **2시간 55분** 막았습니다. **파드 재시작으로 끊을 수 없었습니다.**

기전은 타임아웃 부재만이 아닙니다. 요청 타임아웃은 클라이언트에게 응답을 돌려주고
핸들러를 취소할 뿐 쿼리는 DB 에서 계속 돕니다. 그리고 **취소된 쿼리의 커넥션은 닫히지
않고 유휴 풀로 반납됩니다** — 다음에 그 커넥션을 뽑은 무관한 요청이 버려진 문장이 끝날
때까지 막힙니다. 즉 타임아웃된 집계 하나가 풀 커넥션 하나를 오염시킵니다.
`/_internal/health` 가 같은 풀을 쓰기 때문에, **인증 없는 GET 한 건이 파드를 Service
엔드포인트에서 밀어낼 수 있었습니다**(`replicaCount: 1` 이라 그것이 전면 중단입니다).

그래서 타임아웃만으로는 닫히지 않고 격리가 필요합니다.

| 장치 | 값 | 역할 |
|---|---|---|
| 커넥션 1개 | 고정 | 동시성 상한. 대시보드를 몇 번 새로고침해도 DB 에 도는 집계는 항상 1건 |
| `statsStatementTimeoutSecs` | `30` | PostgreSQL 이 실제로 문장을 취소하게 하는 유일한 수단 |
| `max_parallel_workers_per_gather = 0` | 고정 | `work_mem` 은 워커마다 따로 쓴다 — 워커가 붙으면 스필이 배가된다 |
| `statsWorkMemMb` | `0` | 올리면 해시 조인 배치 수가 줄어 스필이 준다 |
| 캐시 60초 + single-flight | `/_api/stats` 만 | 동시 요청이 쿼리를 하나만 띄운다. 나머지 넷은 캐시되지 않는다 |

캐시는 이전부터 60초로 있었으나 **동시 요청 중복 제거가 없었습니다** — 동시에 N 건이
들어오면 N 건 모두 캐시 미스로 판정하고 N 건 모두 같은 쿼리를 띄웠습니다. 또 캐시 쓰기가
성공 경로에만 있어 **요청 타임아웃보다 느린 쿼리는 구조적으로 절대 캐시되지 않았습니다.**
실패 시 지난 값을 stale 로 제공하고 짧은 쿨다운을 두어 재질의 폭주를 막습니다.

파드당 PostgreSQL 커넥션이 1 늘어납니다: `dbMaxConnections + gcDbMaxConnections + 1`.
기본값 기준 `20 + 2 + 1 = 23` 입니다.

**동작 변경** — 이미지 0.1.18: DB 커넥션 풀 고갈이 500 대신 `503 SlowDown` 이 됩니다

풀에서 커넥션을 얻지 못한 요청은 지금까지 `500 InternalError` 로 나갔습니다.
이것은 서버 결함이 아니라 **일시적 자원 부족**입니다. 커넥션은 요청당이 아니라 쿼리당
잡히므로, 이 오류는 "DB 가 순간적으로 처리량을 못 낸다"는 뜻입니다.

- 상태 코드가 `503`, S3 오류 코드가 `SlowDown` 이 됩니다. **재시도 여부는 바뀌지 않습니다** —
  `500 InternalError` 도 `503 SlowDown` 도 모든 AWS SDK 가 기본으로 재시도합니다.
  바뀌는 것은 **분류**입니다. `SlowDown` 은 각 SDK 의 throttling 코드 목록에 들어 있고,
  판정 기준은 상태 코드가 아니라 이 코드 문자열입니다.

  기본 설정에서 실제로 달라지는 것:

  | 클라이언트 | 변화 |
  |---|---|
  | adaptive 모드를 켠 클라이언트 | 클라이언트측 rate limiter 작동 (throttling 분류에만 반응) |
  | Java v2 (기본) | 재시도 quota 토큰 0개 소모 (일반 5xx 는 5개), 백오프 하한 500ms |
  | Rust SDK | 토큰 5개 소모 (5xx 는 10개) — 재시도 예산 소모 절반 |
  | **boto3 기본 · Go v2 기본** | **이전과 동일** — 백오프 공식이 오류 종류를 보지 않습니다 |

  더 큰 차등화는 AWS 의 2026 재시도 동작이 기본값이 될 때 오고, 지금은
  `AWS_NEW_RETRIES_2026=true` 옵트인입니다. 즉 **이 변경의 즉효는 운영자 쪽**입니다 —
  아래 로그 레벨 항목이 그것입니다.
- 로그 레벨이 `error` 에서 `warn` 으로 내려갑니다. 설계된 배압을 오류로 남기면
  진짜 장애 신호가 파묻힙니다.
- 풀 고갈이 아닌 DB 오류는 그대로 `500 InternalError` 입니다 — 재분류를 넓게 하면
  진짜 DB 장애가 "잠시 후 재시도"로 위장됩니다.

2026-08 운영 실측에서 8.4시간에 4,674건이 전부 500 으로 나갔습니다. 적재 클라이언트가
그 500 을 재시도했는지 건너뛰었는지 판단할 근거가 없는 상태였습니다.

**동작 변경** — 이미지 0.1.18: readiness 가 "풀 포화"와 "DB 단절"을 구분합니다

`/_internal/health` 가 두 경우를 갈라 응답합니다.

| 상황 | 응답 | 근거 |
|---|---|---|
| 커넥션 풀 포화 (DB 는 살아있음) | `200`, `status: "saturated"` | 프로세스는 정상 서빙 중이다 |
| DB 에 못 닿음 | `503`, `status: "degraded"` | 의존성이 죽었다 |

**두 경우는 오류 종류로 구분되지 않습니다.** 실측 결과 DB 프로세스를 종료해도 포화와
똑같은 `PoolTimedOut` 이 나옵니다 — sqlx 가 기존 커넥션을 회수하고 새 연결 시도가
실패하다가 획득 타임아웃에 걸리기 때문입니다.

| 상황 | `ping()` 오류 | 확립된 커넥션 수 |
|---|---|---|
| 커넥션 전부 점유 (DB 정상) | `PoolTimedOut` | **2** (= max) |
| DB 프로세스 종료 | `PoolTimedOut` | **0** |

그래서 판별자는 **확립된 커넥션 수**입니다. 하나라도 있으면 DB 는 응답하고 있다는
뜻이므로 `saturated`, 0 이면 `degraded` 입니다. 오류 종류만 보고 ready 를 유지하면
**완전히 죽은 DB 를 200 으로 보고**하게 되어 readiness 가 영영 실패하지 않습니다 —
이전보다 나쁜 상태이고, 이 릴리스의 첫 구현이 실제로 그랬습니다.

`replicaCount` 가 1 로 고정되므로 **포화만으로 파드를 빼면 부하를 넘길 곳이 없어 열화가
전면 장애로 승격됩니다.** 다중 레플리카라면 부하를 덜어내는 의미가 있지만 여기서는 반대로
작동합니다. 아래 차트의 `readinessProbe` 타이밍 변경과 짝을 이룹니다.

**동작 변경** — 차트: `secrets.adminToken` 등 자격증명 7개를 `values.yaml` 에 선언했습니다

`secrets.dbPassword` · `secrets.s3AccessKeyId` · `secrets.s3SecretAccessKey` ·
`secrets.secretMasterKey` · `secrets.rootAccessKeyId` · `secrets.rootSecretKey` ·
`secrets.adminToken` 은 템플릿이 참조하는데 **`values.yaml` 에 선언이 없었습니다.**
`secrets.useExternalSecret: true`(기본값)에서는 Secret 을 렌더하지 않으므로 드러나지
않았지만, `false` 로 배포하면 무엇을 채워야 하는지 알 수 없었습니다.

**그 중 하나는 보안 결함이었습니다.** `auth.adminToken` 은 gc-cronjob 이 Authorization
헤더를 붙일지 결정하는 **불리언 게이트**인데, `secret.yaml` 이 그것을 **자격증명 자체로**
렌더했습니다. 기본값이 `true` 이므로 `useExternalSecret: false` 배포에서는 admin 토큰이
**리터럴 문자열 `"true"`** 가 되고, 그것만 알면 `POST /_internal/gc`(blob 물리 삭제)를
호출할 수 있었습니다. `secret_master_key` 가 비어 auth 가 꺼진 상태에서도 admin 토큰은
비어 있지 않으므로 기동 시 경고도 나지 않았습니다.

이제 Secret 은 `secrets.adminToken`(문자열)을 쓰고, `auth.adminToken` 은 게이트로만
남습니다. **`auth.adminToken` 의 기본값 `true` 는 유지됩니다** — 문자열로 바꾸면
gc-cronjob 이 헤더를 붙이지 않아 GC 트리거가 401 이 됩니다.

`useExternalSecret: true` 배포는 영향이 없습니다.

**동작 변경** — 이미지 0.1.18: 클라이언트 abort 는 파트 삭제가 실패해도 `204` 를 돌려줍니다

`DELETE /{bucket}/{key}?uploadId=...` 는 정리 실패 시에도 `204` 입니다(실제 S3 와 동일 —
정리를 비동기로 처리합니다). 그때는 오류를 `error` 로 남기고 `multipart_uploads`
레코드를 **남깁니다.** 지금까지는 레코드를 먼저 지우고 정리 실패를 조용히 삼켰기 때문에,
짧은 백엔드 장애 중 abort 가 들어오면 파트가 남으면서 그 존재를 아는 기록이 사라졌습니다.

그 사이 해당 `uploadId` 는 `ListMultipartUploads` 에 남고 `UploadPart` 도 받습니다 —
실제 S3 는 abort 후 `NoSuchUpload` 를 냅니다. 기록을 잃는 쪽이 더 나쁘다고 판단한
결과입니다. GC 가 24시간 뒤에 이어받습니다(코드에 고정된 값이며 설정 키가 아닙니다).

**동작 변경** — 이미지 0.1.18: S3 파트 정리 실패가 이제 오류로 전파됩니다

S3 백엔드의 파트 삭제는 목록 조회 오류를 건너뛰고 개별 삭제 오류를 버린 뒤 **항상
성공을 반환**했습니다. 그래서 아래 GC 수정과 위 abort 수정이 **S3 에서는 아무 효과가
없었습니다** — 호출자가 받는 값이 언제나 "정리 완료"였기 때문입니다. 지울 수 있는 것은
끝까지 지우고, 실패가 하나라도 있으면 오류로 알립니다.

**동작 변경** — 이미지 0.1.18: GC 가 파트 삭제에 실패하면 DB 행을 남깁니다

만료된 멀티파트 업로드를 정리할 때 파트 물리 삭제 오류를 **삼키고 DB 행을 무조건
지우고 있었습니다.** `multipart_uploads` 행이 그 파트가 존재한다는 유일한 기록이므로,
**30초짜리 오브젝트 스토리지 장애가 그 순간 정리 중이던 파트 전부를 영구 잔존으로
바꿨습니다** — 아무 곳에도 기록이 없고 로그도 남지 않았습니다. S3 백엔드에는 기동 시
스윕이 없어(로컬 전용) lifecycle policy 없이는 회수 수단이 없습니다.

이제 실패하면 행을 남겨 다음 GC 패스에서 재시도합니다. 미룬 건수는 `GcResult.errors` 로
나가 `gc_runs` 이력과 `/_api/gc/last-result` 에 드러납니다.

**운영 조치** — S3 백엔드를 쓰신다면 lifecycle 규칙을 두십시오. **프리픽스마다 필요한 규칙
종류가 다릅니다** — `parts/` 의 파트는 네이티브 멀티파트가 아니라 **평범한 객체**라
`AbortIncompleteMultipartUpload` 로는 회수되지 않습니다. 프리픽스별 표와 실효 프리픽스
확인 방법은 README 의 "오브젝트 스토리지 lifecycle 규칙" 절에 있습니다.

**동작 변경** — 이미지 0.1.18: 적용된 설정 전량을 기동 로그에 남깁니다

`적용된 설정` INFO 한 줄에 모든 설정 값이 나갑니다. 환경변수가 TOML 을 덮고 미설정 키는
서버 기본값으로 채워지므로, `values.yaml` 만 봐서는 **어떤 값이 실제로 먹었는지 알 수
없었습니다.** 지금까지 기동 로그에는 백엔드 개수·DB 주소·포트만 있었습니다.

DB 접속 **앞에서** 기록합니다 — 뒤에 두면 DB 가 뜨지 않는 상황에서 이 줄이 안 나오는데,
설정을 확인해야 하는 이유가 대개 그 상황(잘못된 주소, 빠진 키)입니다.

비밀은 마스킹됩니다. DB 주소의 비밀번호는 `***`, 그리고 admin/metrics 토큰, 마스터 키,
root secret key, S3 secret access key 는 `<set>`/`<unset>` 으로만 표시됩니다.
**Access Key ID 는 식별자라 값 그대로 남습니다**(`root_access_key_id`, S3 `access_key_id`) —
로그 파이프라인 정책을 정할 때 참고하십시오.

**동작 변경** — 유휴 메모리 바닥값을 밀어 올리던 항 하나를 제거했습니다 (이미지 0.1.18)

서버 내부의 해시별 쓰기 락 테이블을 **요청이 끝날 때 즉시 회수**합니다. 이전에는
GC 실행 시에만 회수했기 때문에 **회수 주기가 GC 주기와 같았습니다.** 주기적으로
GC 를 돌리는 배포에서는 그 주기만큼(기본 스케줄이 주 1회이므로 최대 일주일치) 쌓이고,
`gc.enabled: false` 배포(초기 마이그레이션 중 권장 설정)에서는 회수 경로가 아예
없었습니다.

항목은 **고유 해시마다 하나씩** 생기고 항목당 약 180~240바이트입니다. 대량 적재는
고유 해시율이 요청율과 거의 같은 구간이라 증가율이 최대가 됩니다 — 2026-08 운영
사례에서 유휴 바닥값이 4.9일간 **하루 330~430 MiB** 씩 단조 상승했고, 그 기울기를
요청당 비용으로 역산하면 약 234바이트로 위 범위 안에 들어옵니다.

**이것이 관측된 상승분 전부를 설명하는지는 실환경 검증 대기입니다.** 자릿수가 맞고
축소 환경 재현이 실패한 이유까지 설명되지만, 실측으로 확정된 것은 아닙니다.
아래 운영 조치의 완충 유지 항목을 함께 읽으십시오.

`cas_blob_lock_map_entries` 게이지의 **의미가 바뀝니다**:

| 이미지 | 의미 | 유휴 시 기대값 |
|---|---|---|
| 0.1.17 이하 | 누적 고유 해시 수 (GC 시에만 회수) | GC 주기까지 계속 증가 |
| 0.1.18 이상 | 진행 중인 쓰기 건수 | **0** |

0.1.18 이상에서 이 값이 유휴 구간에 0으로 떨어지지 않으면 항목 유출 신호입니다.

GC의 회수 단계를 advisory lock 앞으로 옮겼습니다. 뒤에 있어서 **advisory lock 획득에
실패하거나 DB 오류가 나면** 이 정리까지 함께 건너뛰던 문제가 해소됩니다.
(HTTP 로 GC 를 중복 트리거하는 경우는 핸들러가 `run_gc` 호출 전에 409 를 돌려주므로
원래 회수 단계에 도달하지 않습니다 — 그쪽은 이 이동으로 달라지지 않습니다.)

**동작 변경** — 롤아웃 전략이 `Recreate` 가 됩니다 (짧은 중단이 생깁니다)

지금까지는 `strategy` 를 지정하지 않아 쿠버네티스 기본값 `RollingUpdate` 가 적용됐고,
`replicas: 1` 에서도 `maxSurge = 1` 이라 **모든 업그레이드와 `rollout restart` 에서
구·신 파드가 동시에 Ready 상태로 겹쳤습니다.** 그 창에서 두 프로세스가 서로 다른
per-hash 뮤텍스 맵을 잡습니다 — 차트가 `replicaCount: 1` 을 강제하는 근거가 바로 그
맵의 공유인데, 롤아웃마다 그 근거가 깨지고 있었습니다. GC 가 다른 파드에서 커밋
직전인 blob 을 참조 없음으로 오판해 물리 삭제할 수 있습니다.

**이번 업그레이드부터 롤아웃 중 짧은 중단이 생깁니다.** `replicaCount: 1` 이라 노드
재기동만으로도 어차피 생기는 중단이고, durability 를 그 대가로 사는 편이 낫다고
판단했습니다. 무중단이 더 중요하면 `updateStrategy.type: RollingUpdate` 로 되돌릴 수
있으나, 위 겹침 위험을 감수하는 결정이므로 기록으로 남기십시오.

**설정 키** — `updateStrategy` (기본값 `{type: Recreate}`)

**설정 키** — `config.gcStatementTimeoutSecs` (기본값 `0` = 걸지 않음, **이미지 0.1.18 이상**)

GC 전용 DB 풀에만 `statement_timeout` 을 겁니다. **기본값이 0 이라 설정하지 않으면
동작이 바뀌지 않습니다.**

이 값만이 **PostgreSQL 이 실제로 문장을 취소**하게 합니다. `config.requestTimeoutSecs` 와
`config.dbAcquireTimeoutSecs` 는 "기다리기를 포기"하는 것이고 쿼리는 DB 에서 계속 돕니다.
실행 계획이 틀어져 임시 파일을 대량으로 뱉기 시작하면 애플리케이션 재시작으로도 끊지
못하고 `pg_terminate_backend()` 를 직접 쏘아야 합니다.

**요청 경로 풀에는 적용되지 않습니다.** 대용량 업로드의 메타데이터 커밋을 죽이면 정상
업로드가 실패합니다. GC 는 배치라 잘려도 다음 주기에 재시도하고, 잘린 **실제** 실행은 `gc_runs` 에
`status=failed` 로 남습니다(집계값이 0으로 기록되어 부분 진행분은 이력에 보이지 않습니다).
**`dry_run=true` 실행은 성공·실패 어느 쪽도 `gc_runs` 에 남지 않고 파드 로그에만 남습니다.**

**값을 고정 배수로 두지 마십시오.** 2026-08 운영 건에서 GC 소요가 4초 → 34초 → 94초로
주당 약 3배씩 늘었습니다. 어떤 배수도 몇 주면 소진되고, 정상 실행을 죽이면 GC 가 영구히
완주하지 못합니다. 매주 `gc_runs` 의 소요를 보고 갱신하십시오 — gc-cronjob 의 Job 실행
시간이나 `/_api/gc/last-result` 로 확인할 수 있습니다.

**설정 키** — `config.requestTimeoutSecs` (기본값 `120`)

**기능 추가가 아니라 누락 수정입니다.** 이 차트의 `values.yaml` 주석과 `CHANGELOG` ·
`RELEASE_NOTES` 가 이전부터 이 키를 언급했는데 **ConfigMap 템플릿에는 없었습니다.**
Helm 은 쓰이지 않는 값에 오류를 내지 않으므로, 문서를 따라 `config.requestTimeoutSecs` 를
설정하면 **조용히 무시되고 서버 기본값이 적용됐습니다.** 고쳤다고 믿게 되는 종류의 결함이라
별도로 적습니다.

이 값은 느린 오브젝트 스토리지 백엔드까지 포함한 요청 경로의 유일한 wall-clock 상한입니다.

**설정 키** — `config.statsStatementTimeoutSecs` (기본값 `30`) ·
`config.statsWorkMemMb` (기본값 `0` = 서버 값 사용)

집계 조회 전용 풀의 쿼리 상한과 `work_mem` 입니다. 근거는 위 "집계 조회를 커넥션 1개짜리
별도 풀로 격리" 항목에 있습니다.

`statsWorkMemMb` 는 **PostgreSQL 쪽 메모리**를 씁니다 — 파드 메모리가 아닙니다.
그쪽 사이징을 확인한 뒤 조정하십시오. `0` 이면 건드리지 않습니다.

`statsStatementTimeoutSecs` 는 `with` 가드 없이 항상 렌더됩니다. `0`("타임아웃 없음")이
유효한 선택이고, `with` 는 `0` 을 건너뛰어 서버 기본값 30 이 적용되므로 의도와
반대가 되기 때문입니다.

**설정 키** — `config.dbMinConnections` (기본값 `2`) ·
`config.gcDbMaxConnections` (기본값 `2`) · `config.softDeleteRetentionSecs` (기본값 `604800`) ·
`auth.cacheTtlSecs` (기본값 `10`)

서버에는 있었으나 차트가 렌더하지 않아 **조절할 수 없던 키들입니다.** 모두 서버
기본값과 동일한 값을 넣었으므로 **동작은 바뀌지 않습니다.**

- `dbMinConnections` — 항상 유지할 유휴 커넥션. `0` 이면 트래픽이 뜸한 뒤 첫 요청이
  접속 핸드셰이크 비용을 물습니다(실측 68ms → 정착 후 0.5ms).
- `gcDbMaxConnections` — GC 전용 풀 크기. 파드당 커넥션 총량 계산에 들어갑니다.
- `softDeleteRetentionSecs` — **되돌림 창이 아닙니다.** 아래 주의 항목을 읽으십시오.
- `auth.cacheTtlSecs` — **폐기한 액세스 키나 좁힌 정책이 실제로 막히기까지의 지연**입니다.
  유출 대응 중이라면 `0` 으로 내려 캐시를 끄십시오(요청마다 DB 조회가 늘어납니다).

**동작 변경** — 차트: `storage.mode` 가 잘못되면 렌더 시점에 실패합니다

지금까지 세 경우가 **백엔드 0개로 조용히 렌더**됐고, `helm install` 도 성공했으며 파드만
기동 시 panic 했습니다. `replicaCount: 1` + `Recreate` 조합에서 그것은 전면 장애입니다.

| 입력 | 이전 | 이제 |
|---|---|---|
| `storage.mode=nfs`, `backends` 미지정 | `pvc.yaml` 의 nil pointer 오류 | 무엇을 넣어야 하는지 예시와 함께 실패 |
| `storage.mode=foo` (오타) | **백엔드 0개로 성공** → 파드 panic | 렌더 실패 |
| `storage.mode=NFS` (대문자) | **백엔드 0개로 성공** → 파드 panic | 렌더 실패 |

`storage.nfs.backends` 를 `values.yaml` 에 빈 목록으로 선언했습니다(발견성 목적).
빈 목록으로 렌더를 통과시키지는 않습니다 — 템플릿 오류를 CrashLoopBackOff 로 바꾸는 것은
개선이 아닙니다.

**동작 변경** — 차트: `readinessProbe` 타이밍을 `dbAcquireTimeoutSecs` 와 맞췄습니다

`timeoutSeconds` `5` → `12`, `periodSeconds` `10` → `15`.

`/_internal/health` 는 DB 커넥션을 얻지 못하면 `config.dbAcquireTimeoutSecs`(기본 10)만큼
붙들려 있습니다. `5 < 10` 이었으므로 **서버가 판정을 내리기 전에 프로브가 먼저 끊겼습니다.**
이전 주석은 "프로브 판정 결과는 같다"고 적었는데 **그것이 틀렸습니다** — 판정은 같아도
원인이 다릅니다. 위 readiness 항목의 "포화"와 "단절" 구분을 프로브가 실제로 받으려면
서버가 응답할 시간을 줘야 합니다.

`dbAcquireTimeoutSecs` 를 올리시면 이 값도 함께 올리십시오.

**주의** — `config.maxConcurrentUploads` 와 `dbMaxConnections` 의 대소 관계는 **판정 보류입니다.**

기본값이 `96` 과 `20` 이라 "리미터가 풀보다 위에 있어 동작하지 않는다"고 읽힐 수 있습니다.
**커넥션이 요청당이 아니라 쿼리당 잡히는 것은 맞습니다** — 업로드는 백엔드에 물리 쓰기를
하는 동안 커넥션을 쥐지 않습니다. 다만 그것만으로 두 값이 무관하다고 단정할 수는 없습니다.
메타데이터 커밋의 점유 시간에는 상한이 없고(요청 경로 풀에는 `statement_timeout` 을 걸지
않습니다), `96` 에 닿은 관측도 아직 없습니다.

판정에는 적재 중 `cas_upload_in_flight` 와 `cas_db_pool_idle_connections` 의 동시 표본이
필요합니다. `in_flight` 가 `96` 에 훨씬 못 미치는데 `idle` 이 `0` 으로 지속되면 커넥션이 먼저
소진되는 것이므로, 리미터를 내리는 것이 아니라 `dbMaxConnections` 를 올리는 쪽이 맞습니다.

관련해 `cas_upload_rejected_total` 의 의미를 문서에 명시했습니다. 이 카운터는 건수 상한과
바이트 예산의 거절을 **함께** 셉니다. `0` 이면 둘 다 한 번도 걸리지 않았다는 뜻이고,
어느 쪽이 걸렸는지는 구분할 수 없습니다.

**주의** — `config.softDeleteRetentionSecs` 는 실수 삭제의 되돌림 창이 **아닙니다.**

이 값은 soft-delete 된 `object_versions` **행**의 DB 보존 기간이고 **blob 물리 삭제와
무관합니다.** 삭제가 커밋되는 즉시 blob 은 orphan 후보가 되어 **다음 GC 실행에서 물리
삭제되고**, 그때 그 해시의 soft-delete 행도 함께 지워집니다. 이 값이 실제로 관장하는 것은
그때 치우지 못한 행뿐이라(delete marker, blob 이 아직 살아 있는 행) 용도는 테이블 팽창
관리입니다.

**되돌림 창은 다음 GC 실행까지입니다.** 이 값을 올려도 늘지 않습니다. 실수로 지운 직후라면
아직 살릴 수 있으므로 **다음 GC 를 막으십시오**(`gc.enabled: false`) — 이미 실행 중인 GC 는
멈출 수 없습니다(트리거는 202 를 즉시 반환하고 서버 백그라운드에서 계속 돕니다). 되살리는
작업은 DB 를 직접 고쳐야 하므로 지원팀에 문의하십시오. 자세한 성격과 한계는 README 의
"삭제와 되돌림 창" 절에 있습니다.

**동작 변경** — 차트: `serviceAccount` 블록이 실제로 배선됩니다

지금까지 `values.yaml` 에 이 블록이 있었으나 **어떤 템플릿도 참조하지 않아 설정해도
아무 일도 일어나지 않았습니다.** ServiceAccount 를 만들지도, 파드에 지정하지도
않았습니다. 보안 인접 노브에서 가장 나쁜 실패 형태입니다.

- `create: true` 면 차트가 ServiceAccount 를 만듭니다(`name` 이 비면 fullname).
  `false` 면 기존 것을 쓰고, `name` 도 비면 네임스페이스의 `default` 입니다.
- **Deployment 와 GC CronJob 양쪽**에 지정됩니다. 한쪽만 하면 두 워크로드가 서로 다른
  신원으로 돌아 IRSA/Workload Identity 애노테이션이 한쪽에만 걸립니다.
- `serviceAccount.automountToken` 은 **기본 `false`** 입니다. 이 서버는 쿠버네티스 API 를
  부르지 않는데, 마운트된 토큰은 컨테이너가 뚫렸을 때 그대로 API 접근 수단이 됩니다.
  이 배포는 `auth.anonymousGet` 이 기본 `true` 이고 NodePort 로 노출되므로 표면을
  늘리지 않는 편이 낫습니다.
- `serviceAccount.annotations` 를 추가했습니다. AWS IRSA · GCP Workload Identity 설정 자리입니다.

기본값(`create: false`, `name: ""`)에서는 지금까지처럼 `default` SA 로 돕니다.
다만 `automountToken: false` 가 파드에 걸리므로 **`default` SA 의 토큰 자동 마운트는
이번 릴리스부터 막힙니다.** 사이드카 등으로 쿠버네티스 API 를 쓰고 계셨다면
`serviceAccount.automountToken: true` 로 되돌리십시오.

**동작 변경** — 저장소: "선언됐는데 렌더되지 않는 키" 검사를 릴리스 CI 에 넣었습니다

`scripts/check-unrendered-values.py` 가 `values.yaml` 의 리프 키를 템플릿 참조와
대조합니다. 미참조 키가 있으면 릴리스가 실패합니다.

Helm 은 쓰이지 않는 값에 오류를 내지 않습니다. 그래서 이 부류의 결함은 **설정했는데
조용히 무시되는** 형태로 나타나고, 운영자는 고쳤다고 믿습니다. 이 저장소에서 넷을
그렇게 찾았습니다.

| 차트 | 키 | 상태 |
|---|---|---|
| cas-server | `config.requestTimeoutSecs` | 이 릴리스에서 수정 |
| cas-server | `serviceAccount.*` | 이 릴리스에서 수정 |
| nexus-server | `serviceAccount.*` | 차트 0.3.0 에서 수정 |
| cas-server | `terminationGracePeriodSeconds` | 차트 0.1.23 에서 수정 |

`charts/` 아래 `Chart.yaml` 이 있는 디렉터리를 **모두** 검사합니다(현재 3개 차트 전부
통과). 차트를 추가할 때 CI 를 손댈 필요가 없습니다.

`resources` · `nodeSelector` 처럼 조상이 `toYaml` 로 통째로 소비되는 블록은 정상으로
분류합니다. 부모 경로 매칭으로 판정하면 아무것도 잡지 못하므로(첫 구현이 그랬고
뮤테이션 테스트로 드러났습니다) 정확 경로를 먼저 보고, 없을 때만 조상 소비 여부를
확인합니다.

**설정 키** — `serviceAccount.automountToken` (기본값 `false`) ·
`serviceAccount.annotations` (기본값 `{}`)

위 항목 참고.

**설정 키** — `nameOverride` / `fullnameOverride` (둘 다 기본값 `""`)

**기능 추가가 아니라 선언 추가입니다.** 두 키는 이전부터 `_helpers.tpl` 이 참조해
동작하고 있었는데 `values.yaml` 에 선언이 없어, 그 파일만 읽어서는 지원 여부를 알 수
없었습니다(다른 두 차트는 선언돼 있습니다). 동작은 바뀌지 않습니다.

Service·Secret·ConfigMap·Deployment 이름이 모두 이 값을 따르므로, 오버라이드하실 때는
sealed-secret 의 `metadata.name` 도 함께 맞추십시오.

**설정 키** — `auth.metricsToken` (기본값 `""`)

`GET /_internal/metrics` 전용 **읽기 전용** Bearer 토큰입니다. 지금까지 이 엔드포인트는
`admin_token` 을 요구했고, 그 토큰은 `POST /_internal/gc`(blob 물리 삭제)와
`/_admin/*`(액세스 키 관리)까지 여는 자격증명입니다. 스크레이프를 붙이려면 삭제 권한을
모니터링 스택에 배포하거나 메트릭을 포기하거나 둘 중 하나를 골라야 했습니다.

- 비워 두면 `admin_token` 으로 폴백합니다 — **기존 배포의 동작이 바뀌지 않습니다.**
- `admin_token` 은 계속 메트릭을 읽을 수 있습니다. 업그레이드가 스크레이프를 끊지 않습니다.
- `metricsToken` 은 metrics 엔드포인트에서만 통합니다. GC 도 admin API 도 열지 않습니다.
- **`metricsToken` 만 채우고 `adminToken` 을 비우면 서버가 기동을 거부합니다.**
  그 조합에서는 metrics 만 잠기고 `POST /_internal/gc`(blob 물리 삭제)가 무인증으로
  열려, 401 을 보고 보호된다고 오해하게 되기 때문입니다. `replicaCount: 1` 이라
  기동 실패는 곧 전면 중단이므로, 둘을 함께 설정하거나 `metricsToken` 을 비워 두십시오.

**운영 조치** — Secret 을 갱신했으면 파드를 직접 재시작하십시오.

`secrets.useExternalSecret: true`(기본값)에서는 Helm 이 Secret 내용을 볼 수 없어
체크섬을 걸 수 없습니다. `kubectl apply -f sealed-secret.yaml` 만으로는 파드가
교체되지 않고, env 는 파드 생성 시점에 주입되므로 새 토큰이 반영되지 않습니다.
그 상태에서 모니터링을 새 토큰으로 바꾸면 스크레이프가 401 이 되고 원인이
"토큰이 틀렸나"로 보입니다.

```bash
kubectl rollout restart -n <namespace> deploy/cas-server
```

업그레이드와 함께 갱신한다면 **Secret 을 먼저 적용**하고 `helm upgrade` 하면 파드
교체와 함께 들어갑니다. (차트가 Secret 을 만드는 `useExternalSecret: false` 배포에는
이번 릴리스에서 `checksum/secret` 애노테이션을 추가해 자동 재시작됩니다.)

**운영 조치** — 모니터링 스택에 admin 토큰을 배포해 두셨다면 이 토큰으로 교체하십시오.

`secrets.useExternalSecret: true`(기본값)면 sealed-secret 에 `auth-metrics-token` 키를
추가합니다. 이 키는 **선택 항목**이고, deployment 에서 `optional: true` 로 참조하므로
키를 추가하지 않아도 파드는 정상 기동합니다. 기존 7개 키 Secret 그대로
업그레이드하셔도 됩니다.

```bash
kubectl create secret generic cas-server   --namespace=<namespace>   --from-literal=db-password='...'   --from-literal=s3-access-key-id='...'   --from-literal=s3-secret-access-key='...'   --from-literal=auth-secret-master-key='...'   --from-literal=auth-admin-token='...'   --from-literal=auth-metrics-token='...'   --from-literal=auth-root-access-key-id='...'   --from-literal=auth-root-secret-key='...'   --dry-run=client -o yaml > /tmp/secret-plain.yaml
kubeseal --format yaml < /tmp/secret-plain.yaml > sealed-secret.yaml && rm /tmp/secret-plain.yaml
```

**동작 변경** — `docs/usage.md` 의 클러스터 내부 접속 예시를 `:80` 으로 정정

`http://cas-server:8080` 으로 적힌 자리를 `http://cas-server:80` 으로 고쳤습니다.
Service 가 `port 80 → targetPort 8080` 이므로 클러스터 내부에서 `:8080` 은 연결되지
않습니다 — 그대로 따라 하면 연결 실패합니다. nexus-server 쪽 문서는 먼저 정정됐고
cas-server 쪽에 남아 있던 건입니다.

웹 UI(`/_ui`) 접속 안내도 고쳤습니다. `http://cas-server:8080/_ui` 는 브라우저에서
열 수 없는 주소였습니다(클러스터 내부 서비스명). NodePort(기본 `30080`) ·
`kubectl port-forward` · Ingress 세 경로를 적었습니다.

**운영 조치** — `resources.limits.memory` 는 `6Gi` 를 유지하십시오.

0.1.16/0.1.17 에서 관측된 바닥값 상승의 원인이 위 항목으로 짚였으나, 실환경에서
상승이 멈춘 것이 확인되기 전에는 완충을 내리지 마십시오. 하향 전제는
`values.yaml` 의 `resources` 주석에 적었습니다.

**주의** — `gc.enabled: false` 와 메모리의 관계를 이번에 처음 문서화했습니다.

**이미지 0.1.17 이하**에서 GC 를 끄면 위 락 테이블의 회수 경로도 함께 사라집니다.
그 이미지로 GC 를 끈 채 대량 적재해야 한다면, 적재 기간에
`POST /_internal/gc?dry_run=true`(admin 토큰 필요)를 주기 실행해 완화하십시오 —
blob 물리 삭제도 advisory lock 도 없이 그 테이블을 회수합니다. 함께 도는 것은
읽기 전용 쿼리 두 개(orphan 후보 COUNT, 만료 멀티파트 목록)이고, 회수 자체는
샤드를 하나씩 잠그고 지나가므로 쓰기 경로 전체를 멈추지는 않습니다.
**주기를 정하기 전에 한 번 수동으로 돌려 소요 시간을 재십시오.**

**`kubectl exec` 로는 칠 수 없습니다.** 런타임 이미지(`debian:bookworm-slim`)에
`curl` 도 `wget` 도 없습니다. 클러스터 안에서 주기 실행하려면 `curl` 이 있는 이미지의
CronJob 이 필요하고(차트의 `gc-cronjob` 이 참고가 됩니다), 일회성 확인은
`kubectl port-forward` 후 로컬 `curl` 로 하십시오.

다만 주기 실행이 항상 최선은 아닙니다 — 이 테이블은 프로세스 메모리라 **파드 재시작이면
통째로 사라지고**, 단편화까지 함께 회수됩니다. 0.1.18 로 올릴 때까지의 간격이 짧다면
재시작 한 번이 더 낫습니다. 세 선택지의 판단 기준은
[README 의 "GC와 메모리 회수" 절](https://github.com/int2nexus/cas-server/blob/main/charts/cas-server/README.md#gc와-메모리-회수-이미지-0117-이하)에 있습니다.

0.1.18 이상은 이 완화가 전부 필요하지 않습니다.

**주의** — 0.1.23 에서 신설한 **"롤백 안전" 규칙이 틀렸습니다. 이 파일 위쪽의
"마이그레이션 항목 쓰는 법"을 고쳤습니다.**

그 규칙은 "추가만 하는 변경(테이블·컬럼 추가)은 이전 이미지가 새 스키마에서 그대로
기동하므로 롤백 안전"이라고 적었습니다. 도입하신 쪽에서 격리 환경으로 반증해 주셨습니다 —
순수 가산형(인덱스 1개 + 함수 1개)인데도 `0.1.13` 이 기동을 거부했습니다.

원인은 스키마가 아니라 **sqlx 의 마이그레이션 부기 검사**입니다. DB 의
`_sqlx_migrations` 에 바이너리가 모르는 버전이 남아 있으면
`was previously applied but is missing in the resolved migrations` 로 exit 1 합니다.
**즉 마이그레이션이 하나라도 추가된 버전은 그 이전 이미지로 롤백할 수 없습니다.**

**적용 대상**: 마이그레이션 `0009`·`0010` 을 추가한 **이미지 `0.1.14`** 입니다.
그 이하(`0.1.13`)로 내려가려면 `_sqlx_migrations` 에서 두 행을 직접 지우거나
업그레이드 전 DB 스냅샷을 복원해야 합니다. `0.1.14` 이상 사이의 롤백은 마이그레이션
집합이 같아 이 가드에 걸리지 않습니다 — 이번 0.1.24 도 그에 해당합니다.

**마이그레이션** — 없음 (이미지 0.1.18 은 스키마를 바꾸지 않습니다.
0.1.17 ↔ 0.1.18 롤백은 sqlx 가드에 걸리지 않습니다)

## 0.1.23

image: `int2jieun/cas-server:0.1.17`

**호환성** — **이 차트는 appVersion 0.1.17 이상을 요구합니다.** 0.1.16 이하 이미지에는
`/_internal/live` 엔드포인트가 없어 404가 프로브 실패로 계산되고, 파드가 계속
재시작합니다. 이미지를 고정해 쓰는 배포는 이미지를 함께 올리거나,
`livenessProbe.httpGet.path` 와 `startupProbe.httpGet.path` 를
`/_internal/health` 로 되돌려야 합니다.

**동작 변경** — 이미지 0.1.17: 로그에서 비밀값 제거

로그에 남던 자격증명을 지웠습니다. 파드 로그 열람 권한만 있으면(Secret 읽기 권한이
없어도) 값을 얻을 수 있던 자리라, 봉인 Secret으로 주입해도 막히지 않던 경로입니다.

- 기동 로그의 `db_url` 에서 **DB 비밀번호가 마스킹**됩니다.
  `db_url=postgresql://cas:***@postgres.svc:5432/cas_metadata`
  호스트·포트·DB명·사용자명은 진단에 필요하므로 그대로 남습니다.
- 요청 로그의 **presigned 서명(`X-Amz-Signature`)이 마스킹**됩니다.
  서명은 만료 전까지 그 요청을 재현할 수 있는 값이라, 로그 열람자가 그대로 재사용할 수
  있었습니다. `X-Amz-Security-Token` 도 함께 지웁니다. `X-Amz-Credential`(키 ID)과 나머지
  쿼리는 진단 가치가 있어 유지합니다.
- 설정 구조체의 `Debug` 출력에서 `secret_master_key` / `admin_token` / `root_secret_key` /
  S3 `secret_access_key` 가 `<set>` · `<unset>` 로만 표시됩니다. 값은 가리되 **설정 여부는
  보여줍니다** — ConfigMap 키 오타로 안 먹은 것과 설정했는데 틀린 것을 구분해야 하기
  때문입니다. 현재 설정 전체를 출력하는 경로는 없지만(어느 로그 레벨에서도), 진단용으로
  한 줄 추가하는 순간 전부 새는 구조였습니다.
- DB 연결 실패 오류에서 접속 문자열을 스크럽합니다. 기동 실패 시 이 오류가 그대로
  파드 로그로 나갑니다.

**운영 조치** — 로그 필터를 되돌릴 수 있습니다. 위 유출을 막으려고
`RUST_LOG=warn,cas_server::api=info` 같은 필터를 걸어 두셨다면 `info` 로 복귀하십시오.
그 필터는 `cas_server` 타깃의 INFO를 통째로 없애서 업로드 상한 적용 여부, `listening on`,
백엔드 등록 같은 기동 진단 로그까지 함께 잃습니다. 또한 그 필터는 요청 로그를 켜 둔
채이므로 **presigned 서명은 계속 남고 있었습니다** — 이번 버전에서 그쪽이 해소됩니다.
장애 분석용으로 로그를 외부에 전달할 때 별도 마스킹 스크립트를 돌리던 절차도
더 이상 필요하지 않습니다.

**동작 변경** — 이미지 0.1.17: 설정 오류 시 기동 실패 방식

- 설정 파싱에 실패하면 **기본값으로 폴백하지 않고 즉시 종료**합니다(exit 1). 실패한
  필드명과 소속 섹션, 대응 환경변수를 종료 메시지에 담습니다.

  ```
  ERROR cas_server: 설정 로드 실패: missing field `admin_token`
    → `admin_token`은 [auth] 섹션의 필수 항목입니다. config/default.toml의 [auth]에 추가하세요.
       환경변수로는 CAS__AUTH__ADMIN_TOKEN 입니다.
    기본값으로 대체하지 않고 기동을 중단합니다 — ...
  ```

  종전에는 파일 전체를 버리고 기본값으로 진행했는데, 그 기본값에는 `storage_backends` 가
  없어 곧바로 `storage_backends가 비어있습니다` 패닉으로 끝났습니다. **기동 실패라는
  결과는 같고 메시지만 바뀝니다** — 즉 지금 정상 기동 중인 배포가 이 변경으로 뜨지 못하게
  되는 경우는 없습니다. 종전 메시지는 실제 원인(예: `[auth]` 필드 하나)과 무관한 곳을
  가리켜 오진을 유발했습니다.
- 부수 효과로 원인 로그가 사라지지 않습니다. 종전에는 원인을 알려주는 WARN이 기동 시
  1회만 나와 로그 로테이션 뒤에는 사후 확인이 불가능했습니다. 이제 파드가 종료되므로
  CrashLoopBackOff 재시작마다 같은 ERROR가 다시 남습니다.

**동작 변경** — 차트

- `startupProbe` 추가 (`startupProbe.enabled: true`, 기본 예산 600초).
  기동이 끝날 때까지 liveness/readiness가 평가되지 않습니다. DB 마이그레이션이
  liveness 예산을 넘겨 파드가 kill되던 문제를 해소합니다 — 0.1.16 최초 배포에서
  `object_versions` 인덱스 생성이 114초 걸려 실제로 발생했습니다.
- `livenessProbe` 대상이 `/_internal/health` → `/_internal/live` 로 바뀝니다.
  종전에는 liveness가 DB와 blob 백엔드 가용성까지 확인해서, DB failover나 NAS
  순간 장애에 파드가 죽었습니다. 재시작으로는 외부 의존성이 복구되지 않으므로
  CrashLoopBackOff 백오프만큼 중단이 오히려 길어집니다.
  `readinessProbe` 는 `/_internal/health` 를 그대로 씁니다(의존성 확인이 맞는 자리).
- `livenessProbe`/`readinessProbe` 의 `timeoutSeconds` 가 실제로 적용됩니다.
  종전 템플릿이 이 필드를 렌더링하지 않아 values의 `5` 가 무시되고 쿠버네티스
  기본값 **1초**가 적용되고 있었습니다. 프로브가 설정보다 훨씬 쉽게 실패하던
  상태이므로, 이 값을 조정해 두셨다면 실제 반영 결과를 확인하세요.
- `terminationGracePeriodSeconds` 가 실제로 적용됩니다. 같은 이유로 values의 `60` 이
  무시되고 기본값 **30초**가 적용되고 있었습니다. 종료 유예가 30초에서 60초로 늘어납니다.

**마이그레이션** — 없음 (이미지 0.1.17은 스키마를 바꾸지 않습니다)

**설정 키**

- 추가: `startupProbe.enabled`, `startupProbe.httpGet.path`, `startupProbe.httpGet.port`,
  `startupProbe.periodSeconds`, `startupProbe.timeoutSeconds`, `startupProbe.failureThreshold`
- 기본값 변경: `livenessProbe.httpGet.path` (`/_internal/health` → `/_internal/live`)
- 삭제 — 없음

**주의** — **`replicaCount` 는 1을 유지하세요.**
GC의 blob 물리 삭제와 진행 중인 PUT 사이의 durability 보호가 프로세스 내부
per-hash 뮤텍스에 의존합니다. 파드가 둘 이상이면 이 락이 공유되지 않아, 한 파드의
GC가 다른 파드에서 커밋 직전인 blob을 삭제해 메타데이터만 남는 상태가 될 수 있습니다.
이번 버전에서 values.yaml에 근거를 명시했습니다. 종전 차트에는 이 제약이 문서화되어
있지 않았습니다.

## 0.1.22

image: `int2jieun/cas-server:0.1.16`

> **소급 작성 (2026-08-12).**  
> 이 버전에는 OOM 수정 사항이 포함되어 있어 해당 내용을 사후에 채운 것입니다.

**호환성** — 이 차트는 **이미지 `0.1.16` 이상**을 요구합니다. 아래 `config.*` 세 키를
`0.1.15` 이하 이미지에 주면 서버가 조용히 무시합니다 — 상한이 걸린다고 믿는 상태로
방어 없이 운영하게 됩니다.

**동작 변경** — 이미지 0.1.16: 2026-08-05 운영 OOMKilled 반복 수정

`limits.memory: 2Gi` 에서 6일 15시간 동안 12회 OOMKilled 된 사고의 수정입니다.
원인은 셋이고, 기여도 순서는 **③ → ② → ①** 입니다(보고서는 ①→②→③ 으로 보셨으나
재분석 결과 역순이었습니다 — OOM 직전 157초 동안 느린 SQL 이 0건이었습니다).

**③ 할당자가 최고 수위를 OS 에 반환하지 않았습니다 (주 원인)**

`glibc malloc` 은 수 MiB 바디 버퍼를 반복 할당·해제하면 최초 해제 시 mmap 임계값을
그 크기로 **상향**시킵니다. 이후 같은 크기 할당은 arena 힙에서 나오고, 동시 요청이
뒤섞여 해제되면 힙 내부에 갇혀 trim 대상이 되지 못합니다. 결과적으로 부하 최고 수위가
**영구 고착**됩니다 — 유휴 17 MiB 였던 프로세스가 부하 후 1.9 GiB 에서 내려오지 않았고
재시작 없이 회복되지 않았습니다.

전역 할당자를 **jemalloc 5.3.0** 으로 교체하고 `background_thread:true` 를 켰습니다.
decay 는 할당 활동이 있어야 진행되므로, 적재가 끝나 유휴가 된 프로세스에서도 반환되려면
이 설정이 필수입니다. `dirty_decay_ms` / `muzzy_decay_ms` 는 10초로 명시했습니다.

**② 요청당 바디를 객체 크기의 2배로 보유했습니다 (수위 결정)**

- 인라인 경로가 수신 청크를 **연속 버퍼로 이어붙이지 않습니다.** 청크를 그대로 보관하며
  해시를 계산합니다(BLAKE3 는 스트리밍 계산이라 연속 메모리가 불필요). 요청당 memcpy 와
  객체 크기만 한 연속 블록 할당이 함께 사라졌습니다 — 후자가 ③ 의 먹이였습니다.
- S3 계층의 **재복사를 제거**했습니다(4개 경로). 요청당 순간 점유가 2배 → 1배입니다.
- **dedup 히트 시 메타데이터 커밋 전에 바디를 해제**합니다.
- 스트리밍 경로의 요청당 상한을 파트 하나 분량(5 MiB)으로 낮췄습니다.

**남은 한계**: dedup 미스 경로는 여전히 바디를 든 채로 DB 왕복 2회(백엔드 조회,
blob 존재 확인)를 통과합니다. 풀이 포화되면 그 구간이 `db_acquire_timeout_secs` 까지
늘어날 수 있습니다.

**① `buckets` 단일 행 잠금 컨보이 (이번 OOM 의 인과에는 미포함)**

PUT 마다 `buckets` 의 같은 행에 `ON CONFLICT DO UPDATE` 를 실행해, 커넥션 풀 20개 중
18개가 한 문장에 묶이는 구간이 있었습니다. `ON CONFLICT (name) DO NOTHING` + 별도
`SELECT versioning` 으로 분리했습니다. `DO NOTHING` 은 이미 커밋된 충돌 행을 잠그지
않고 건너뜁니다.

대가로 메타데이터 트랜잭션의 DB 왕복이 1회 → **2회**가 됩니다. 추가분은 PK 인덱스
단건 SELECT 이고 61 PUT/s 기준 커넥션 점유 증가는 약 0.09% 입니다.
(프로세스 내 버킷 캐시는 도입하지 않았습니다 — `PutBucketVersioning` 변경이 TTL 만큼
지연되는 staleness 를 새로 들여오기 때문입니다.)

**동작 변경** — 이미지 0.1.16: 동시 업로드 상한 신설

두 축이고 **기본값이 둘 다 0(무제한)** 입니다. 새 버전으로 올리는 것만으로는 상한이
걸리지 않습니다 — ConfigMap 에 명시하셔야 합니다.

초과분은 대기시키지 않고 즉시 **`503 SlowDown` + `Retry-After: 1`** 로 거절합니다.
대기시키면 거절 대신 바디를 든 요청이 그대로 쌓여 상한의 목적이 사라집니다.
자리 확보는 **바디를 읽기 전**에 이루어집니다.

**메모리를 제한하려면 바이트 예산(`maxUploadBytesInFlight`)을 쓰십시오.** 건수 상한만으로는
요청당 바디 크기를 클라이언트가 정하므로 메모리가 유계가 되지 않습니다 — 9 MiB 기준으로
산정한 건수는 200 MiB 객체 앞에서 아무 것도 막지 못하고, 그때 지표는 "상한 여유 충분"을
표시합니다. 바이트 예산은 cgroup 한도와 같은 단위라 산정도 직관적입니다.

**주의**: `503` 이 두 의미를 갖게 됩니다 — 백엔드 불가용(기존)과 상한 초과(신규)입니다.
구분은 `cas_upload_rejected_total` 증가로 하십시오.

**동작 변경** — 이미지 0.1.16: GC 와 업로드의 직렬화가 성립하지 않던 결함 수정

**이번 OOM 과는 별개이며 데이터 무결성에 관한 것입니다.**

cas-server 는 같은 콘텐츠에 대한 동시 쓰기를 per-hash 뮤텍스로 직렬화하고, GC 의 orphan
재검증도 같은 뮤텍스를 잡아 "GC 가 진행 중인 업로드의 blob 을 orphan 으로 오판해 삭제하는
것"을 막도록 설계돼 있습니다. 그런데 운영 프로세스에는 스토어 인스턴스가 둘(요청 경로용 /
GC 전용 DB 풀)이고 **뮤텍스 맵이 인스턴스마다 별도로 생성되어 서로 다른 락을 잡고
있었습니다.** 즉 그 방어가 동작하지 않았습니다.

영향은 "GC 실행 중에 같은 콘텐츠의 업로드가 겹치면 메타데이터에는 객체가 있는데 실물이
없는 참조가 생길 수 있음"입니다. 조건은 (a) 해당 blob 의 참조가 모두 사라져 있고
(b) 바로 그 시점에 같은 콘텐츠가 업로드될 때로 제한됩니다.

GC 인스턴스를 요청 경로 인스턴스에서 파생시켜 맵을 공유하도록 바꾸고, 공유되지 않으면
**기동 시점에 중단**하는 가드를 넣었습니다.

**동작 변경** — 이미지 0.1.16: `/_internal/metrics` 에 지표 8종 추가

| 지표 | 종류 | 의미 |
|---|---|---|
| `cas_upload_in_flight` | gauge | 현재 인플라이트 업로드 건수 |
| `cas_upload_in_flight_bytes` | gauge | 인플라이트 업로드가 예약한 바디 바이트. 바이트 예산의 판정 기준 |
| `cas_upload_limit` | gauge | 설정된 건수 상한 (0 = 무제한) |
| `cas_upload_rejected_total` | counter | 상한 초과로 거절한 누적 건수 |
| `cas_blob_lock_map_entries` | gauge | per-hash 뮤텍스 맵 항목 수 |
| `cas_db_pool_connections` | gauge | DB 커넥션 풀의 **현재** 커넥션 수 (max 가 아님) |
| `cas_db_pool_idle_connections` | gauge | 유휴 커넥션 수 (현재 − 유휴 = 사용 중) |
| `cas_db_pool_acquire_timeouts_total` | counter | 풀 획득 타임아웃 누적 (HTTP 응답이 된 것만) |

"커넥션 획득을 **대기 중**인 요청 수"는 sqlx 가 노출하지 않아 제공하지 못합니다.
`connections − idle_connections = 사용 중` 으로 포화를 판단하고
`cas_db_pool_acquire_timeouts_total` 증가를 함께 보십시오.

`/_internal/health` 의 `db: true` 는 ping 성공만 의미하고 풀 포화를 반영하지 않습니다.
이 지표만으로 정상 판정하지 마십시오.

**설정 키** — 추가 3개 (모두 이미지 0.1.16 이상 필요)

| 키 | 기본값 | 의미 |
|---|---|---|
| `config.maxUploadBytesInFlight` | `0` (무제한) | 인플라이트 업로드가 점유할 수 있는 바디 바이트 총합. **`limits.memory` × 0.5 를 기준으로 함께 조정할 것** |
| `config.maxConcurrentUploads` | `0` (무제한) | 동시 업로드 건수. 위 바이트 예산의 보조 장치 |
| `config.inlineHashLimitBytes` | `268435456` (256 MiB) | 이 값 이하이면 메모리 버퍼링으로 해시 계산, 초과하면 스트리밍 경로. **낮출 필요가 없습니다** — 요청당 상한을 두려는 목적이면 `maxUploadBytesInFlight` 를 쓰는 것이 맞습니다 |

**운영 조치** — 임시 조치 환경변수를 제거하십시오.

`MALLOC_ARENA_MAX` / `MALLOC_MMAP_THRESHOLD_` / `MALLOC_TRIM_THRESHOLD_` 를
`extraEnv` 로 넣어 두셨다면 지우십시오. 이 이미지는 glibc malloc 을 쓰지 않으므로
효과가 없고, 남겨 두면 나중에 원인 분석을 흐립니다.

**운영 조치** — 상한 두 개를 ConfigMap 에 명시하십시오. 기본값이 0(무제한)이라
올리는 것만으로는 걸리지 않습니다.

**마이그레이션** — 이 버전 자체는 스키마를 바꾸지 않습니다.
