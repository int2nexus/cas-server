# nexus-server 차트 변경 이력

각 `##` 섹션이 그대로 해당 버전의 **GitHub Release 본문**이 됩니다
(`scripts/extract-release-notes.sh` 가 발췌 → chart-releaser 가 릴리스 본문으로 사용).

`Chart.yaml` 의 `version` 을 올릴 때 이 파일 맨 위에 섹션을 함께 추가하세요.
섹션이 없으면 릴리스 워크플로가 실패합니다.

해당 사항이 없는 항목도 **"없음"이라고 적습니다** — 도입하는 쪽이 *없었다* 와 *안 썼다* 를
구별할 수 있어야 합니다.

**SDK(`int2nexus-sdk`)의 변경은 여기 적지 않습니다**(SDK `0.1.13` 부터). SDK 는 차트와 따로 발행하고,
변경 이력은 [SDK 변경 이력](https://int2nexus.github.io/cas-server/sdk/changelog.html)에 있습니다 —
SDK 만 바뀌었을 때 차트를 발행하지 않기 위해서입니다. 서버 변경이 특정 SDK 버전을 요구하면
**호환성** 라벨에 그 버전만 적습니다. `0.1.12` 이하의 SDK 노트는 아래 발행된 절에 그대로 남아 있습니다.

```markdown
## <version>

image: `int2jieun/nexus-server:<이전 tag>` → `<새 tag>` (변경 없음이면 그렇게 적기)
digest: `sha256:<새 이미지의 digest>`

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

### 마이그레이션 항목 쓰는 법

nexus-server 는 마이그레이션이 바이너리에 임베드되어 **기동 시 자동 적용**되고, 기동이
마이그레이션 성공에 게이트됩니다(`/_internal/health` 가 200이면 적용 완료). 별도 Job 이
없어서 도입하는 쪽에는 릴리스 노트가 유일한 사전 정보입니다. 스키마가 바뀌는 버전이면
아래 세 줄을 함께 적습니다.

- **영향받는 테이블** — 이름을 나열합니다
- **예상 소요시간** — 행 수 기준으로 적습니다. 마이그레이션이 끝날 때까지 Pod 가 Ready 되지
  않으므로 이 시간이 곧 점검창입니다
- **롤백** — **마이그레이션 파일이 하나라도 추가된 버전은 그 이전 이미지로 롤백할 수
  없습니다.** 스키마 호환성과 무관합니다. nexus-server 는 `sqlx::migrate!` 를 쓰고, sqlx 는
  기동 시 `_sqlx_migrations` 테이블과 바이너리에 임베드된 마이그레이션 집합을 대조합니다.
  DB 에 바이너리가 모르는 버전이 남아 있으면 다음 오류로 **기동을 거부합니다(exit 1)**:

  ```
  was previously applied but is missing in the resolved migrations
  ```

  즉 컬럼 하나만 추가한 순수 가산형 변경도 롤백이 막힙니다. 그러므로 다음처럼 적습니다.

  - **마이그레이션이 추가된 버전**: **"이 버전은 마이그레이션 N 을 추가하며, 이미지 X 이하로
    롤백할 수 없습니다"** 를 그대로 적고, 롤백 가능한 하한 버전을 함께 씁니다(같은
    마이그레이션 집합을 가진 가장 낮은 이미지). 되돌리려면 `_sqlx_migrations` 에서 해당 행을
    직접 지우거나 업그레이드 전 DB 스냅샷(`pg_dump`)을 복원해야 합니다.
  - **파괴적 변경**(삭제·타입 변경·NOT NULL 추가): 위에 더해 **스냅샷 복원이 유일한 수단**임을
    명시합니다. `helm rollback` 은 차트와 이미지만 되돌리고 이미 적용된 스키마는 되돌리지
    않으므로, 행을 지워 sqlx 가드를 통과해도 구 이미지가 새 스키마에서 오동작할 수 있습니다.
  - **마이그레이션이 없는 버전**: "롤백 안전"이라고 적습니다.

  > **정정 이력 (2026-08-28).** 이 항목은 한때 "추가만 하는 변경은 이전 이미지가 새
  > 스키마에서 그대로 기동하므로 롤백 안전"이라고 적고 있었습니다. **틀렸습니다.**
  > cas-server 차트가 2026-08-12 에 같은 문장을 정정했고(도입하신 쪽이 격리 환경으로
  > 반증해 주셨습니다 — 순수 가산형인데도 구 이미지가 기동을 거부했고, 원인은 스키마가
  > 아니라 위 sqlx 부기 검사였습니다), nexus-server 차트에는 그 정정이 옮겨지지 않은 채
  > 남아 있었습니다. 그 규칙대로 적힌 라벨을 신뢰해 롤백을 시도하면 복구 압박이 큰
  > 순간에 파드가 뜨지 않습니다. 이미 발행된 `0.2.0` · `0.3.1` · `0.3.4` 의 롤백 표기가
  > 그 규칙으로 적혀 있습니다 — 아래 각 절에 정정을 달았습니다. **발행된 릴리스
  > 본문은 바뀌지 않으므로**, 그 세 버전의 노트를 받아 두신 쪽에는 옛 표기가 그대로
  > 남아 있습니다.

<!-- 새 버전 섹션은 이 줄 바로 아래에, 최신이 위로 오게 추가하세요 -->

## 0.3.36

image: `int2jieun/nexus-server:0.1.41` → `int2jieun/nexus-server:0.1.42`
digest: `sha256:0aae9b193eb1608eea082f767840e0ed3b76e9f81a8a7a804f019f3c36b6c1eb`

**동작 변경** — 여섯입니다. 1 ~ 4 는 무거운 읽기를 받는 방식이고(README 「무거운 읽기의 자리와 전용 풀」), 5 · 6 은 걷어 낸 호환 코드입니다.

1. **무거운 읽기는 전용 풀 둘과 파드당 자리로 받습니다.** 버전 전체나 필터 결과 전체를 훑을 수 있는 읽기 — explorer 목록 · 개수,
   facet 개수(`exact=true`), 값 목록(`GET .../facets`), `histogram`, 버전 비교(`diff`), 저장된 필터의 샘플 읽기, CVAT 세션 계획,
   `GET /instances` — 는 워크로드 풀이 아니라 전용 풀을 쓰고, 파드당 `database.maxConnections - 4` 개(기본 12)까지만 동시에 받습니다.
   자리를 2 초 안에 못 얻으면 `429`, `code` `read_busy`, `Retry-After: 5` 입니다. 처리를 시작하지 않았으므로 다시 보내도 됩니다.
   이런 읽기의 조회 문장은 워크로드 풀을 쓰지 않으므로, 몰려도 적재 · 쓰기 · 관리 요청이 쓰는 커넥션을 오래 쥐지 않습니다. 대신 몰릴 때 화면
   조회는 기다리지 않고 `429` 를 받습니다.
2. **무거운 읽기의 서버 문장 시한이 생겼습니다.** 문장 하나가 `explorer.heavyReadStatementTimeoutSecs`(기본 290 초)를 넘기면 `503`,
   `code` `read_timed_out` 입니다(`Retry-After` 없음 — 같은 요청은 같은 시한에 걸립니다). `0.1.41` 까지는 explorer 목록 · 개수, 값 목록,
   `histogram`, 버전 비교 등에 서버 문장 시한이 없어 앞단 프록시가 끊은 뒤에도 문장이 끝까지 돌았습니다. facet 개수 `exact=true` 의 집계
   한도 50 초(넘으면 `computed: false`)는 그대로입니다.
3. **DB 커넥션 풀 고갈은 `500` 이 아니라 `503` `db_busy` 입니다.** 어느 풀이든 커넥션을 획득 시한 안에 못 얻은 요청은 `503`, `code`
   `db_busy`, `Retry-After: 5` 로 답합니다(본문 「서버가 바빠 DB 연결을 얻지 못했습니다. 잠시 뒤 다시 시도하십시오.」). 처리하지 않은
   요청이라 다시 보내도 됩니다. 요청의 응답에만 해당하고, `/ingest/batch` 의 item 결과에 실리는 같은 오류는 종전처럼 `500`
   `database error` 입니다.
4. **사이드바 facet 개수(`exact` 없는 `POST .../facets/counts`)는 따로 자리 넷(300 ms 기다림)을 쓰고, 못 받으면 오류 없이 `200` +
   `computed: false` 입니다.** 3 초 시한이 집계 문장만이 아니라 그 앞에서 다른 필드의 annotation 필터에 걸린 샘플을 고르는 문장마다에도
   걸립니다. 그래서 큰 버전에서 annotation 필터를 건 채 사이드바를 펴면 `0.1.41` 보다 `computed: false` 가 많을 수 있습니다(그 전에는
   앞 단계와 커넥션 대기가 한도 밖이라 늦게라도 숫자가 왔습니다). `exact=true` 는 1 의 자리를 씁니다. 아래 측정에서 `computed: false`
   응답은 웹 화면 동시 사용자 8 명에서 179 → 747 건, 32 명에서 160 → 2,924 건으로 늘었습니다.
5. **`nexus-server deleted-sample-index` 명령이 없어졌습니다.** 같은 인덱스는 `ops-indexes --only deleted-sample` 이 만듭니다. 옛 이름으로
   부르면 서버로 뜨지 않고 종료 1 과 함께 새 명령을 안내합니다. 그 명령을 부르는 Job · 스크립트는
   `args: ["ops-indexes", "--apply", "--only", "deleted-sample"]` 로 바꿉니다.
6. **같은 dataset 에 `/` · `_` 만 다른 버전 이름(`a/b` 와 `a_b`)을 함께 만들 수 있고, 둘 다 seal 됩니다.** `0.1.41` 까지는 만들기를 `409`,
   seal 을 `409` `seal_key_collision` 으로 막았습니다. `0.1.24` 부터 스냅샷 key 가 버전 id 와 내용 해시를 담아 겹치지 않으므로 걷었습니다.

사무실 측정 DB(PostgreSQL 18 · instances 약 1.5 억 행, 파드 하나 · `maxConnections` 16)에서 `0.1.41` 과 비교했습니다. 동시 읽기
32 는 `0.1.41` 이 풀 획득 시한 `500` 79 건이었고 `0.1.42` 는 `500` · `503` 이 없이 `429` `read_busy` 5,151 건이었습니다(함께 보낸
가벼운 요청의 p95 22.7 → 0.02 초). 웹 화면을 흉내 낸 동시 사용자 8 명은 두 판 모두 화면 실패가 없었고 화면 p95 가
70.7 → 50.2 초였습니다. 32 명은 `0.1.41` 이 화면 186 개를 모두 마쳤지만(p95 121.3 초) `0.1.42` 는 마친 화면 272 개 · 목록이나 개수가
`429` 로 끝난 화면 524 개였습니다 — 그 측정의 클라이언트는 `429` 에 `Retry-After` 를 지켜 한 번만 다시 보냈습니다. 화면 조회가
몰리는 배포는 클라이언트가 `429` 를 더 오래(약 30 초) 다시 보내도록 권합니다. 그렇게 다시 보낼 때의 결과는 재지 않았습니다.

**마이그레이션** — 없음. 롤백 안전(이미지 `0.1.41` 으로 되돌리면 1 ~ 6 이 이전으로 돌아갑니다). 이 판에서 `a/b` 와 `a_b` 처럼 겹치는
이름의 버전을 함께 만들었고 그중 하나만 sealed 라면, 되돌린 뒤 `0.1.41` 은 남은 draft 쪽의 seal 을 `409` `seal_key_collision` 으로
막습니다(데이터는 그대로입니다 — 되돌린 동안에는 그 버전을 다른 이름으로 fork 해 seal 합니다).
**설정 키** — 하나 늘었습니다. `explorer.heavyReadStatementTimeoutSecs`(비우면 이미지 기본 290, `30` ~ `86400` 밖이면 기동 실패). **앞단
프록시의 읽기 시한보다 조금 짧게 잡습니다.** 기본 290 초는 앞단 300 초를 전제로 한 값이라, 앞단이 그보다 짧으면 이 값을 그 아래로
내립니다(길면 프록시가 먼저 `504` 로 끊고 그 DB 문장은 끝날 때까지 자리를 쥡니다).
**호환성** — `0.1.41` 파드와 섞여 돌아도 됩니다(스키마가 같습니다). 교체 동안 옛 파드는 1 ~ 6 없이 답합니다(풀 고갈은 `500`, `a/b` · `a_b` 겹침은 `409`). 웹 클라이언트는 새 응답
(`429` `read_busy` · `503` `read_timed_out` · `503` `db_busy`)을 다루는 판과 함께 올립니다. SDK 는 `0.1.33` 을 권합니다 — `db_busy` 를
`Retry-After` 를 지켜 다시 보내고 `read_busy` 를 600 초까지 기다립니다. `0.1.32` 이하도 동작하지만 `read_busy` 는 다른 `429` 처럼
8 회만 다시 보내고 `db_busy` 는 다시 보내지 않습니다.
**운영 조치** — 다섯입니다.
- **DB 연결 수가 늘어납니다.** 파드 하나가 `2 × maxConnections + 4`(기본 36) 개까지 엽니다(`0.1.41` 은 `maxConnections + 1`, 기본 17).
  롤링 교체 중 늘어나는 파드까지 더해 `(교체 중 최대 파드 수) × (2 × maxConnections + 4)` 가 PostgreSQL `max_connections` 안이어야 하고,
  DB 역할의 연결 상한(`rolconnlimit`)이 있으면 그것도 같습니다. 기동 로그 `db_connections_per_pod` 가 파드 하나의 값이고, 그 값이
  PostgreSQL `max_connections` 의 절반을 넘으면 경고 한 줄을 남깁니다(기동은 계속합니다).
- **nexus 와 PostgreSQL 사이는 직접 연결이거나 startup parameter `options` 를 전달하는 풀러여야 합니다.** 전용 풀의 문장 시한을
  `options=-c statement_timeout=...` 로 보냅니다. `options` 를 거절하는 풀러면 **기동이 실패합니다**(`무거운 읽기 풀(<이름>)의 커넥션을
  열지 못했다`) — PgBouncer 는 추적하지 않는 startup parameter 를 거절하는 것이 기본이므로 올리기 전에 풀러 설정을 확인합니다.
  `options` 를 버리는 풀러(PgBouncer 의 `ignore_startup_parameters` 에 `options` 를 넣은 경우 등)면 시한이 걸리지 않고 기동 때 경고 한 줄
  `무거운 읽기 풀의 문장 시한을 확인하지 못했다` 를 남깁니다. 이 값은 DB 역할의 `ALTER ROLE ... SET
  statement_timeout` 보다 우선하며 두 전용 풀에만 해당합니다.
- 새 지표 아홉: `nexus_heavy_read_permits_total` · `_available`, `nexus_heavy_read_rejected_total{endpoint}`(대상 라우트 템플릿 아홉과
  `other`, 모두 `0` 부터), `nexus_sidebar_counts_skipped_total`, `nexus_db_heavy_pool_connections` · `_idle_connections`,
  `nexus_db_sidebar_pool_connections` · `_idle_connections`, `nexus_db_heavy_pool_acquire_timeouts_total`. 기존
  `nexus_db_pool_acquire_timeouts_total` 은 그대로 워크로드 풀만 셉니다 — 전용 풀의 획득 시한은 새 카운터가 셉니다.
- `deleted-sample-index` 를 부르는 Job · 스크립트가 있으면 위 5 처럼 바꿉니다.
- 되돌릴 때는 `image.tag` 를 `0.1.41` 로 바꿉니다.

## 0.3.35

image: `int2jieun/nexus-server:0.1.40` → `int2jieun/nexus-server:0.1.41`
digest: `sha256:55dba9dfc6e36ff45cfa51ad9a503bae1f0571fc85964c4e43e8bab31fb3b046`

**동작 변경** — 넷입니다. 모두 annotation 의 옛 형식(그 버전의 행은 있고 그룹 표식이 하나도 없는 (샘플, 버전), `0.1.29` 이하의
쓰기가 남긴 모양)을 다루는 방식입니다. **옛 형식 쌍이 없는 DB 에서는 어느 조회 결과도 `0.1.40` 과 같습니다.**

1. **읽기 규칙에서 옛 형식 갈래를 걷었습니다.** 그룹마다 (샘플, 버전, 그룹) 표식이 있으면 그 버전의 행, 없으면 공유 행을 읽습니다.
   `0.1.40` 까지는 옛 형식 쌍을 「그 버전의 행만 읽고 공유 행은 전부 가림」으로 읽었고, 이제 그 쌍은 공유 행으로 보입니다. 버전
   조회 · explorer · facet · seal 스냅샷 · 버전 비교가 모두 이 규칙을 따릅니다.
2. **annotation 쓰기 · fork · 링크의 `from_version` 복사가 옛 형식을 변환하지 않습니다.** `0.1.40` 은 옛 형식 샘플에 처음 쓰거나 옛
   형식 버전에서 fork · 복사할 때 모든 그룹에 표식을 넣어 그 내용을 이어받게 했습니다. 이제 쓰기는 바뀐 그룹에만 표식을 남기고,
   fork · 복사는 행 · 표식을 그대로 복제합니다. 지표 `nexus_annotation_instance_writes_total{mode="legacy_converted"}` 는 더 늘지 않습니다(시리즈는 `0` 으로 남습니다).
3. **`compact-instances` 의 옛 형식 변환 단계가 없어졌습니다.** 결과 JSON 의 `legacy_pairs_converted` 는 늘 `0` 입니다. 읽히지 않는
   버전 행을 지우는 단계가 「그 그룹의 표식이 없는 버전 행, 그 버전이 링크됐거나 표식이 있을 때」로 넓어져 링크된 옛 형식 쌍의 버전
   행을 지웁니다(undo 기록에 남습니다). `legacy_pairs_remaining` 은 건너뛴 샘플의 쌍뿐 아니라 정리 뒤에도 남는 표식 없는 버전 행
   (샘플, 버전) 을 모두 셉니다(`--keep-residue` 로 남긴 잔여 포함).
4. **버전 결과를 읽는 SQL 에서 옛 형식 조건이 빠졌습니다.** explorer annotation 필터를 미리 해소하는 두 문장은 버전 행 쪽이 그룹 표식의
   `EXISTS` 하나가 되고, 공유 행 쪽은 끝의 「그 (샘플, 버전) 에 버전 행이 없음」 조건이 빠집니다. 결과 전부를 보는 경로(전수 개수 ·
   facet 개수 · 세션 계획 · subset 물질화 · by-filter 쓰기)와 일찍 멈추는 경로의 3 초 시도가 이 두 문장을 씁니다.
   PostgreSQL 18 · instances 약 1.5 억 행(데이터가 PG 메모리의 약 10 배)인 측정 DB 에서 `0.1.40` 과 비교했습니다. 버전 비교가 읽은
   버퍼는 generic 계획에서 0.57 배(254 → 210 초), seal 은 0.61 배(198 → 176 초)였고, explorer · facet · 쓰기 · fork 와 동시 실행
   시나리오의 시간은 같은 수준이었습니다(3 초 시도에서 끊기는 explorer 목록 두 시나리오는 generic 계획에서 그 3 초 동안 읽은 버퍼가
   2 ~ 3 배였습니다). facet 개수 한 시나리오(한 그룹 라벨의 전수 개수)는 버퍼가 1.40 배(0.53 → 0.79 초)였습니다.
   동시 읽기 32(풀 16)는 두 판 모두 풀 획득 시한 초과 오류가 났고, 같은 판도 회차마다 65 ~ 164 건으로 흔들려 두 판을 가르지
   못했습니다(두 번 잰 값 `0.1.40` 65 · 164, `0.1.41` 133 · 204). 동시 8 이하는 두 판 모두 오류가 없었습니다.

**마이그레이션** — 없음. 롤백 안전(이미지 `0.1.40` 으로 되돌리면 1 ~ 4 가 이전으로 돌아갑니다. 옛 형식 쌍이 없는 DB 에서는 그동안
`0.1.41` 이 쓴 데이터를 `0.1.40` 도 같은 내용으로 읽습니다).
**설정 키** — 없음
**호환성** — `0.1.40` 파드와 섞여 돌아도 됩니다(스키마가 같습니다). 옛 형식 쌍이 남아 있으면 교체 동안 그 쌍이 파드에 따라 다르게
보입니다. 특정 SDK 버전을 요구하지 않습니다.
**운영 조치** — 올리기 전에 링크된 옛 형식 쌍이 없어야 합니다.
- `0.1.30` 이상의 `compact-instances --apply --all` 을 마쳤고, 그 실행의 `skipped` 가 모두 `0` 이며(`--resume` 으로 이었으면 이은
  실행 **모두** — `--resume` 은 앞 실행이 끝낸 배치 안에서 건너뛴 샘플을 다시 보지 않습니다), 그 뒤 `0.1.29` 이하 이미지로 되돌리거나
  DB 를 그 전 시점으로 복원하지 않았으면 할 일이 없습니다. 그 판들의 정리는 처리한 샘플의 링크된 옛 형식 쌍을 모두 표식 형식으로 바꾸고
  (링크가 끊긴 쌍은 `0.1.36` 까지는 바꾸고 `0.1.37` 부터는 `--keep-residue` 가 아니면 지웁니다), `0.1.30` ~ `0.1.40` 의 쓰기 · fork ·
  링크의 `from_version` 복사는 옛 형식을 새로 만들지 않습니다.
- 그렇지 않으면 `0.1.40` 에서 아래 질의가 `0` 인지 봅니다. `0` 이 아니면 **`0.1.40` 의** `compact-instances`(dry-run 뒤 `--apply`)로
  표식 형식으로 바꾼 뒤 올립니다. `0.1.41` 의 정리는 그 쌍의 버전 행을 지우므로 먼저 돌리지 않습니다. 읽기 전용이라 복제본에서
  돌려도 되고, 비용은 instances 의 버전 행 수를 따릅니다(`ops-indexes` 의 `instance-version` 인덱스가 있으면 그 인덱스만 읽습니다).

  ```sql
  SELECT count(*) AS legacy_pairs
  FROM (
      SELECT DISTINCT i.dataset_version_id, i.sample_id
      FROM instances i
      WHERE i.dataset_version_id IS NOT NULL
        AND EXISTS (SELECT 1 FROM dataset_version_samples l
                    WHERE l.dataset_version_id = i.dataset_version_id AND l.sample_id = i.sample_id)
        AND NOT EXISTS (SELECT 1 FROM instance_overrides o
                        WHERE o.sample_id = i.sample_id AND o.dataset_version_id = i.dataset_version_id)
  ) x;
  ```

- 되돌릴 때는 `image.tag` 를 `0.1.40` 으로 바꿉니다.

## 0.3.34

image: `int2jieun/nexus-server:0.1.39` → `int2jieun/nexus-server:0.1.40`
digest: `sha256:1e9dcfcbf76b0f698a1ee784467edd57c7a7e926033fbc053c871e86d8d0052d`

**동작 변경** — 여섯입니다. 1 ~ 3 은 annotation 쓰기 검증, 4 는 목록 커서, 5 는 버전 감사 갱신, 6 은 요청 로그입니다. 그 밖의 호출은
`0.1.39` 와 같습니다.

1. **annotation 쓰기가 component · 그룹 규칙을 검사합니다.** 대상은 `PUT` · `PATCH /datasets/{id}/versions/{v}/samples/{sample_id}/annotations`,
   `POST /ingest`, `POST /ingest/batch` 입니다. 위반이 있으면 요청 전체가 `400` 이고 아무것도 쓰지 않습니다(적재는 샘플을 만들지
   않고, `/ingest/batch` 는 그 item 만 `400` 입니다).
   - component 는 공통 필드(`id` · `label` · `track_id` · `confidence`)가 아닌 키의 값 중 `type` 이 문자열인 객체입니다. `type` 은
     `classification` · `value` · `values` · `keypoint_2d` · `keypoint_3d` · `bounding_box` · `cuboid_3d` · `mask` · `polygon` · `polyline`
     열 가지만 받습니다 — **모르는 `type` 은 이제 거절합니다**(`0.1.39` 는 저장했습니다). `type` 이 문자열이 아닌 객체와, `type` 이
     없는데 키 이름이 위 열 가지 중 하나인 객체(`"bounding_box": {"rect": [...]}`)도 거절합니다. 그 밖의 `type` 없는 값은 종전처럼
     보존합니다.
   - 타입마다 필드의 형식 · 길이를 봅니다(`rect` 숫자 4 개, `polygon` 점 3 개 이상 · 짝수 길이, `polyline` 점 2 개 이상, keypoint 의
     좌표 · `visibility` 길이가 `num_keypoints` 와 같음, `cuboid_3d` 의 `center` 3 · `dimensions` 3 · `rotation` 9, `mask` RLE 의 크기 ·
     런 합 · 전경, `classification.label` 은 비지 않은 문자열 등). 좌표 · `confidence` 의 범위와 id 형식은 보지 않습니다.
   - 그룹 규칙: 그룹 안의 비어 있지 않은 `id` 는 유일합니다(그룹이 다르면 같아도 됩니다). `container` 로 선언된 그룹은 행마다
     component 가 하나이고 그룹 안 모든 행이 같은 타입입니다. 선언이 없는 그룹에는 component 규칙과 id 유일만 겁니다.
   - **그 요청이 새로 넣거나 바꾼 component 만 거절합니다.** 이미 저장된 틀린 행은 남고, 그 행을 그대로 다시 보내는 왕복(`GET` →
     `PUT`)은 통과합니다. 옛 틀린 component 를 다른 행에 붙여 보내면 새로 넣은 것입니다. 수는 값으로 비교합니다(`2` 와 `2.0` 은 같습니다).
   - 응답은 `{"error": "<N> 건의 annotation 규칙 위반", "code": "annotation_invalid", "errors": [{"path", "reason", "message"}]}`
     입니다. `errors` 는 앞 100 개이고 넘치면 `errors_total` 에 전체 수를 싣습니다. `path` 는 `<그룹>[<행 번호>].<component 키>.<필드>`
     (component 전체는 `.<필드>` 없음, 공통 필드는 `<그룹>[<행 번호>].<필드>`, 그룹 규칙은 `duplicate_id` 가 `<그룹>[<행 번호>].id` ·
     `container_component_count` 가 `<그룹>[<행 번호>]` · `container_mixed_types` 가 `<그룹>`)이고 `reason` 은 `unknown_type` ·
     `invalid_type` · `missing_type` · `field_type` · `field_length` · `min_points` · `length_mismatch` · `mask_invalid` ·
     `empty_label` · `duplicate_id` · `container_component_count` · `container_mixed_types` · `common_field` 입니다(유한하지 않은 수는
     `field_type`).
   - **공통 필드 사유만 있는 거절은 `0.1.39` 와 같은 바이트입니다**(code 없는 `400`, `0.1.30` 부터의 규칙). component · 그룹 위반이
     하나라도 있으면 `annotation_invalid` 이고 그 `errors` 맨 앞에 첫 공통 필드 사유 하나(`common_field`)를 함께 싣습니다. 한 그룹의 컴포넌트 이름 · 타입 판정
     (code 없는 `400`)은 그대로이고, 두 검사에 함께 걸리면 `annotation_invalid` 입니다.
   - `/ingest/batch` 의 실패 item 에 `code` · `errors` 가 실립니다(그 item 이 `annotation_invalid` 일 때만, `errors` 는 앞 100 개이고
     `errors_total` 은 없습니다). 그 밖의 item 은 `0.1.39` 와 같은 바이트입니다.
   - 적재는 문자열 `label` 이 없는 원소를 종전처럼 건너뛰고 규칙에서도 보지 않습니다. 공통 필드의 형식이 틀리면 종전처럼 그 값만
     비웁니다.
   - **sealed · 준비 중 버전에 대한 적재는 annotation 내용과 무관하게 `409` 입니다.** 그래서 객체가 아닌 `annotation_data` 를 그런
     버전으로 보내면 `0.1.39` 는 `400`(`annotation_data must be a JSON object`)이었고 이제 `409` 입니다(서버 설정
     `ingest.strict_annotation_parsing` 이 기본값 `true` 일 때 — `false` 면 종전에도 `409` 였습니다).
   - 이미 커밋된 적재의 멱등 재전송은 검사 전에 `replayed` 로 끝납니다.
   - 버전 사이의 복사(fork · clone job · 샘플 가져오기 · 링크의 `from_version`)는 저장된 행을 옮기는 것이라 검사하지 않습니다. 그래서
     `container` 그룹에도 규칙에 어긋난 옛 행이 들어올 수 있습니다.
2. **CVAT 가져오기는 규칙에 어긋난 도형을 반영하지 않습니다.** 거절하지 않고, 위반인 새 component 는 저장된 값을 남기고(없으면 그
   component 를 빼고), 그룹 규칙을 어기는 행은 저장 행과 짝지어지면 저장 행으로 되돌리고 아니면 버리며, 옛 중복 id 가 남은 그룹은
   통째로 저장값으로 둔 뒤 `warnings` 에 싣습니다. 이렇게 거른 편집이 있으면 세션의 가져오기 기준을
   앞당기지 않으므로 `force` 없는 `close` 는 종전의 컴포넌트 타입 충돌처럼 `409` 이고, 맨 앞 경고가 `force=true` 를 안내합니다. CVAT 에서
   그 도형을 고치거나 지우고 다시 가져오면 풀리고, 버려도 되면 `force=true` 로 닫습니다. 작업자가 바꾸지 않은 옛 행은 건드리지 않고
   경고하지도 않습니다. 응답의 병합 통계(`created_instances` · `updated_components` 등)는 거르기 전의 값이라 실제로 쓴 수보다 클 수
   있습니다.
3. **`PATCH /datasets/{id}/group-kinds` 의 `container` 선언이 기존 행을 검사합니다.** `container` 를 새로 선언하거나 `group` 을
   `container` 로 바꾸는 키는 그 dataset 의 draft 버전들이 읽는 행을 `container` 규칙으로 봅니다(`preparing` · `failed` · sealed 버전은
   보지 않습니다). `group` 선언 · 지우기 · 이미 `container` 인 키는 검사하지 않습니다. 다만 같은 dataset 의 앞선 그룹 종류 PATCH 를
   기다린 시간도 50 초 안에 들므로, 앞선 `container` 검사가 길면 검사가 없는 PATCH 도 아래 `503` 입니다.
   - 어긋나면 `400` `{"error": "<N> 건이 container 규칙에 어긋나 그룹 종류를 바꾸지 않았습니다", "code": "group_kind_rejected",
     "rejected": [{"group", "sample_id", "version", "instance_id", "reason"}]}` 입니다. `reason` 은 `container_component_count` ·
     `container_mixed_types` 이고, 100 개를 찾으면 멈춥니다(그때 문구는 「100 건 이상」).
   - 검사는 요청 하나에 50 초까지이고(같은 dataset 의 앞선 그룹 종류 PATCH 를 기다린 시간 포함, 설정 키가 아닙니다), 넘기면 `503`
     `group_kind_check_incomplete` 입니다. 어느 쪽이든 그 요청의 선언은 하나도 바뀌지 않습니다. 검사가 끝난 직후 커밋된 쓰기와의
     경합은 받아들였습니다.
4. **dataset · 버전 · subset 목록이 선택 쿼리 `cursor_value` 를 받습니다.** `GET /datasets`, `GET /datasets/{id}/versions`,
   `GET /datasets/{id}/versions/{v}/subsets` 의 `cursor`(마지막 행 id)에 그 행의 정렬 값을 응답 문자열 그대로 함께 주면 그 값에서
   잇습니다 — dataset 은 정렬 기준(`sort=name` 이면 `name`, 아니면 `created_at`), 버전은 `created_at`, subset 은 `updated_at` 입니다.
   - **값 없이 준 `cursor` 의 행이 지워졌으면 빈 목록 대신 `400` `cursor_not_found` 입니다.** `0.1.39` 는 빈 페이지를 돌려 클라이언트가
     그 뒤 항목을 오류 없이 놓쳤습니다. 값을 주면 그 행이 지워져도 잇습니다. 형식이 틀린 값과 `cursor` 없이 준 값은 `400` 이고, 빈 값은 값이
     없는 것으로 봅니다.
   - 이름순 목록에서 커서 행의 이름이 그 사이 바뀐 경우는 값을 줄 때만 겹침 · 건너뜀이 없습니다(값이 없으면 종전처럼 지금 이름에서
     잇습니다). 응답 모양은 그대로입니다.
5. **같은 사람이 같은 버전을 1 초 안에 다시 쓰면 버전의 `updated_at` · `updated_by` 갱신을 건너뜁니다.** 건너뛸 때는 버전 행을 잠그지
   않습니다. 같은 버전에 동시에 들어온 쓰기가 이 한 행에서 줄을 서며 DB 커넥션을 쥐던 것을 줄입니다.
   - 대상: annotation `PUT` · `PATCH` · CVAT 도형 가져오기 · 일괄 meta 쓰기(items · by-filter) · 태그(단건 · items · by-filter) ·
     keypoint-info by-filter · 크기 보정 · 에셋 붙이기 · CVAT 글 칸 가져오기 · `/ingest/batch`. 그대로인 것: 링크 · 링크 해제 · 샘플
     가져오기 · clone · seal · 단건 `/ingest`.
   - 버전 응답과 버전 비교(`base_audit` · `target_audit`)의 `updated_at` 이 마지막 쓰기보다 최대 1 초 이르게 보일 수 있습니다.
     `updated_by` 는 사용자가 바뀌면 곧바로 바뀌고, 여러 사용자가 번갈아 쓰면 종전처럼 매번 갱신합니다.
   - 로컬 재현(풀 16, PostgreSQL 18.6)에서 같은 버전에 동시 32 의 annotation `PATCH` 는 사용 중 커넥션 평균 14.3 → 4.0, 잠금 대기
     최대 14 → 0 이었습니다.
6. **`401` 밖의 `4xx` 응답은 요청 완료 로그 줄에 사유를 싣습니다.** 응답 본문의 `error` 문구(앞 512 자)와 `code`(있을 때)가 필드
   `client_error` · `client_error_code` 로 그 요청의 `request_id` · `uri` · `user_id` 가 실리는 줄에 더해집니다. 새 로그 줄은 없습니다.
   `401` 은 종전처럼 `auth_error` 이고, 재설정 링크의 판정 사유는 종전처럼 `reset_error` 입니다. 서버가 요청을 해석하기 전에 거절한
   응답(형식이 틀린 JSON 본문 · 쿼리 · 경로 값의 `400` · `422`, `413`, `405`), 어느 경로에도 맞지 않은 요청의 `404`, `/ingest/batch` 의 item 오류, 문구가 고정인 `410`(버전 없는 옛 쓰기 경로) ·
   `429`(적재 · 복제 상한)에는 실리지 않습니다. 문구에 요청의 입력값(이름 · 이메일 등)이 들어 있을 수 있습니다.

**마이그레이션** — 없음. 롤백 안전(이미지 `0.1.39` 로 되돌리면 1 ~ 6 이 이전으로 돌아갑니다. 1 · 3 의 검사가 없어지고, 4 의
`cursor_value` 는 무시되며, 3 으로 바꾼 그룹 종류와 그동안 쓴 데이터는 그대로 남습니다).
**설정 키** — 없음
**호환성** — `0.1.39` 파드와 섞여 돌아도 됩니다(스키마가 같습니다). 교체 동안은 1 · 3 의 검사가 파드에 따라 걸리거나 걸리지
않습니다. 특정 SDK 버전을 요구하지 않지만, 규칙에 어긋난 annotation 을 보내던 클라이언트(옛 SDK 의 dict 쓰기 · 직접 HTTP)는 이제
`400` 을 받습니다. 4 의 값을 보내지 않는 클라이언트는 목록을 넘기는 도중 커서 행이 지워지면 `400` `cursor_not_found` 를 받으므로
처음부터 다시 받거나 값을 함께 보내야 합니다. SDK 는 `0.1.31` 부터 자동 순회에서 이 값을 보냅니다.
**주의** — 3 의 검사가 도는 동안(최대 50 초) 그 dataset 행을 잠가 둡니다. 그동안 같은 dataset 의 이름 · 설명 · 태그 수정
(`PATCH /datasets/{id}`), dataset 태그 붙이기 · 떼기(`POST` · `DELETE /datasets/{id}/tags`), 담당자 이관(일괄 이관과, 그 dataset 의
담당자 계정 삭제 포함), dataset 삭제, 그 dataset 을 대상으로 한 clone job 롤백이 기다립니다(앞단 프록시의 읽기 타임아웃에 걸릴 수
있습니다). 같은 dataset 의 다른 그룹 종류 PATCH 는 기다린 시간이 그 PATCH 의 50 초에 들어 `503` `group_kind_check_incomplete` 로 끝날
수 있고, SDK 는 이 응답을 다시 보내지 않습니다. 적재와 annotation 쓰기는 기다리지 않습니다. 검사 시간은 draft 버전의 링크
수에 비례합니다 — PostgreSQL 18 · instances 약 1 억 행에서 링크 100 만 개 draft 하나가 46 ~ 52 초였습니다. 시한 50 초는 그 dataset 의 draft 전부에
걸리므로, 그 규모의 draft 가 하나면 `503` 일 수 있고 둘 이상이면 `container` 선언이 `503` 으로 끝나 바뀌지 않습니다.
**운영 조치** — 없음(필수 아님). 올린 뒤 적재 · annotation 쓰기의 `400` 이 늘면 요청 로그의 `client_error_code` 가 `annotation_invalid`
인 줄의 `uri` 로 보낸 클라이언트를 찾습니다(6). 되돌릴 때는 `image.tag` 를 `0.1.39` 로 바꿉니다.

## 0.3.33

image: `int2jieun/nexus-server:0.1.38` → `int2jieun/nexus-server:0.1.39`
digest: `sha256:9df8ba31bc908b7f7ed0a13c72ef7c8f818b06e9f8827654ab8df1123d8feb0d`

**동작 변경** — explorer 의 annotation 필터(`annotation` 매처)를 실행하는 방식 하나입니다. 그 밖의 호출은 `0.1.38` 과 같습니다.

1. **일찍 멈추는 경로.** explorer 목록 · projection(`POST /datasets/{id}/versions/{v}/samples/explorer`), 상한 개수
   (`POST …/samples/explorer/count`, 기본 — 10,000 에서 멈춤), subset 페이지 읽기(`GET /subsets/{id}/samples`)입니다. `0.1.38` 은
   매처마다 걸리는 sample_id 를 버전 전체에서 먼저 모았으므로(미리 해소), `limit` 이 1 이어도 흔한 값이면 걸리는 instances 행을 모두
   읽었습니다. 이제 매처마다 그 미리 해소를 3 초 안에서 먼저 시도하고, 넘기면 그 매처만 샘플마다 탐침해 `limit`(개수는 상한)을
   채우면 멈춥니다.
   - 3 초는 매처마다 따로이고 설정 키가 아닙니다. 목록은 페이지마다 다시 시도하므로 3 초를 넘기는 매처는 페이지마다 최대 3 초를
     씁니다(DB 커넥션을 기다리는 시간은 별도).
   - 결과 집합 · 정렬 · cursor · offset · 응답 모양은 바뀌지 않습니다.
2. **결과 전부를 보는 경로는 `0.1.38` 과 같은 문장으로 돕니다.** 전수 개수(`POST …/samples/explorer/count?exact=true`), facet 개수
   (`POST …/facets/counts`), CVAT 세션 계획(`POST …/annotation-sessions/plan`), subset 물질화(`POST /subsets/{id}/version`), by-filter
   쓰기 셋(`PATCH …/samples/meta/by-filter`, `POST` · `DELETE …/samples/tags`, `PATCH …/samples/keypoint-info`)입니다. 매처들의
   교집합이 비면 남은 매처를 해소하지 않는 것만 다르고, 결과는 같습니다.
3. **느려질 수 있는 경우(받아들인 것).** 매처의 `0.1.38` 미리 해소가 3 초를 넘고 그 값이 이 버전에 드물거나 없으면, 3 초를 쓴 뒤
   탐침이 범위 전체를 걸어 `0.1.38` 보다 느립니다. 「이 버전에는 없거나 드물지만 다른 dataset 에는 행이 많은 값」과 인덱스로 좁히지
   못하는 조건(예: `component.type` 만 준 매처)이 해당합니다. 로컬 합성 DB(instances 약 510 만 행, 110 만 샘플 버전)에서 이 버전에
   없는 `{component: {type: polygon}}` 매처가 따뜻한 캐시 5.3 → 8.9 초, 차가운 캐시 6.1 ~ 6.3 → 22 ~ 23 초였고, 흔한 그룹
   `limit=1` 은 1.88 → 1.73 초였습니다. 운영 규모의 시간은 표와 버전의 크기에 따라 다릅니다.
4. **PostgreSQL 에 보이는 것.** 3 초에 끊긴 시도는 PostgreSQL 로그에 `canceling statement due to statement timeout` 오류로 남을 수
   있고, `pg_stat_statements` 에는 기록되지 않습니다. 시도 문장은 머리 주석 `/* explorer-prefetch-attempt */` 로 구분합니다.
5. **지표 `nexus_explorer_matcher_exec_total{exec,reason}`.** 필터를 컴파일할 때마다(목록은 페이지마다) 쓰인 annotation 매처마다
   하나를 셉니다. 다섯 시리즈 모두 `0` 부터 나옵니다.

   | `exec` | `reason` | 뜻 |
   |---|---|---|
   | `prefetch` | `budget_ok` | 1 의 경로에서 3 초 안에 미리 해소가 끝남 |
   | `prefetch` | `forced` | 2 의 경로의 미리 해소 |
   | `probe` | `budget_exceeded` | 미리 해소가 3 초를 넘어 탐침 — 그 요청이 이 매처에 3 초를 썼다 |
   | `probe` | `attempt_failed` | 시도가 시한이 아닌 오류로 실패해 탐침 — 오르면 DB 오류를 본다 |
   | `probe` | `forced` | 시험 전용, 운영에서는 늘 `0` |

**마이그레이션** — 없음. 롤백 안전(이미지 `0.1.38` 로 되돌리면 동작이 이전으로 돌아가고 5 의 지표가 사라집니다).
**설정 키** — 없음
**호환성** — `0.1.38` 파드와 섞여 돌아도 됩니다(스키마가 같습니다). 특정 SDK 버전을 요구하지 않습니다.
**운영 조치** — 없음(필수 아님). 올린 뒤 annotation 필터가 걸린 explorer 목록 · 상한 개수의 응답이 전보다 느려지고, 그 요청과 함께
`nexus_explorer_matcher_exec_total{reason="budget_exceeded"}` 가 오르며 결과가 적거나 비면 3 의 경우입니다(응답 시간은
`axum_http_requests_duration_seconds` 의 `endpoint` 가 `/datasets/{dataset_id}/versions/{version}/samples/explorer` ·
`…/samples/explorer/count` 인 시리즈). 되돌릴 때는 `image.tag` 를 `0.1.38` 로 바꿉니다.

## 0.3.32

image: `int2jieun/nexus-server:0.1.37` → `int2jieun/nexus-server:0.1.38`
digest: `sha256:874e53a127ba0b169d6481310dd54e8460073603f2a54cd58fc8b7451e8b993e`

**동작 변경** — 여섯입니다. 1 은 새 운영 명령, 2 · 3 은 문장의 계획, 4 는 CVAT 세션, 5 · 6 은 버전 작업 줄과 운영 명령의 잠금입니다.
그 밖의 호출은 `0.1.37` 과 같습니다.

1. **운영 인덱스 명령 `nexus-server ops-indexes`.** 큰 표의 인덱스를 운영자가 고른 시각에 `CREATE INDEX CONCURRENTLY` 로 점검하고
   만듭니다. 기본은 점검이고 `--apply` 가 만듭니다. 대상은 둘이고 이 순서로 하나씩 돕니다(`--only <키>` 로 고릅니다).

   ```
   deleted-sample    idx_samples_id_deleted          ON samples (sample_id) INCLUDE (is_deleted)
   instance-version  idx_instances_dataset_version   ON instances (dataset_version_id, sample_id) WHERE dataset_version_id IS NOT NULL
   ```

   - `deleted-sample` 은 `deleted-sample-index` 명령이 만들던 것과 같은 인덱스입니다. 그 명령은 인자 · 결과 JSON · 종료 코드가 그대로
     남습니다.
   - `instance-version` 은 새 인덱스입니다. `instances` 에는 `dataset_version_id` 가 앞 열인 인덱스가 없어, 버전 id 로만 고르는 문장 —
     fork 의 복제 후보 · 복제, 버전 삭제의 버전 행 DELETE 와 `instances` 외래키 검사, explorer 의 인스턴스 필터 — 이 `(sample_id,
     dataset_version_id)` 인덱스 전체를 읽었습니다(PostgreSQL 18 의 skip scan 이지만 앞 열 값이 많아 전체 읽기와 같습니다). 인덱스가
     생기면 이 문장들이 표 크기가 아니라 그 버전의 행 수에 비례합니다.
   - **서버 문장은 인덱스를 전제로 하지 않습니다.** 인덱스가 생기면 플래너가 쓰고 파드를 다시 띄울 필요가 없습니다. 만들지 않은 DB 에서
     위 문장들의 결과와 계획은 `0.1.37` 과 같습니다(2 의 fork 복제 문장 둘은 예외 — 결과는 같고 계획만 바뀝니다).
   - 기동 로그에 인덱스마다 상태 한 줄이 남습니다(`삭제 확인 인덱스 상태` · `버전 인덱스 상태`, `state=…`).
   - 절차 · 조건 · 종료 코드 · Job 예시는 README 「운영 인덱스(ops-indexes)」입니다.
2. **fork 의 복제 문장 둘.** 한 문장이 「샘플 목록이 있으면 그 샘플만, 없으면 전부」를 함께 받던 모양이라, prepared statement 가 generic
   plan 으로 넘어가면 샘플 목록을 인덱스 조건으로 쓰지 못하고 원본 버전의 행 전부를 읽었습니다. 복제 묶음 문장은 늘 목록이 있어 그
   갈래를 걷었고, 복제 후보 문장은 목록이 있을 때와 없을 때를 다른 문장으로 나눴습니다. 결과는 같고, 1 의 인덱스와 무관합니다. 로컬
   합성 DB 에서 묶음 4,000 행의 generic plan 이 1,265 ms 에서 1.8 ms 였습니다.
3. **facet 개수(`POST …/facets/counts`).** 개수를 세는 트랜잭션에서 JIT 을 끕니다. 태그 개수는 샘플마다 태그를 하나로 줄인 뒤 셉니다
   (`count(DISTINCT 샘플)` 대신 `count(*)` — 한 샘플의 태그 배열에 같은 태그가 둘 있어도 종전처럼 한 장입니다). 개수는 종전과 같습니다.
   샘플 약 54 만 개를 링크한 로컬 버전에서 태그 개수의 집계 문장이 1.20 초에서 0.83 초였습니다(JIT 컴파일 약 0.26 초와 중복 제거
   정렬이 디스크로 넘친 몫). 3 초 한도(`exact=true` 는 50 초)는 그대로입니다.
4. **CVAT 세션을 연 사람의 이메일.**
   - 세션 목록(`GET /annotation-sessions`, `GET /datasets/{id}/versions/{v}/annotation-sessions`)과 단건(`GET /annotation-sessions/{id}`)
     응답에 `created_by_email` 이 더해집니다. **만든 본인과 관리자(`role=admin` 또는 superuser)에게만 싣고**, 그 밖의 사람에게는 키가
     없습니다(`null` 이 아닙니다). 계정이 지워졌어도 없습니다. 버전 작업의 `requested_by_email` 과 같은 규칙입니다.
   - 이 이미지에서 여는 세션의 CVAT project 설명이 `nexus session <session_id> (dataset <dataset_id>, version <version>, opened by <이메일>)`
     입니다. 앞부분은 종전과 같습니다. **이 이메일은 그 project 를 볼 수 있는 CVAT 사용자 모두에게 보입니다.** 만들 때 한 번 쓰므로 계정
     이메일이 나중에 바뀌어도 그대로이고, 이메일을 읽지 못하면 `, opened by …` 없이 엽니다. 이미 열린 세션의 설명은 바뀌지 않습니다.
5. **버전 작업 줄의 일꾼이 줄을 먼저 봅니다.** 파드의 일꾼은 집을 작업을 찾기 전에 자리(`seal.maxConcurrent`)를 먼저 잡았습니다. 그
   조회 사이에 seal · 새 버전 만들기 요청이 들어오면 줄이 비었는데도 자리가 없다고 보고 `202`(대기)로 답했습니다 — 작업은 곧 일꾼이
   집어 끝나지만, 바로 끝났어야 할 요청이 대기 응답을 받았습니다. 이제 줄이 비었으면 자리를 잡지 않으므로 그 요청은 `200`(seal) ·
   `201`(새 버전)입니다. 줄에 대기가 있을 때의 동작은 같습니다.
6. **운영 명령의 잠금.**
   - `ops-indexes --apply` 의 만들기 · 실패해 남은 INVALID 정리 단계는 `compact-instances` 의 잠금을 잡습니다. `compact-instances --apply`
     가 돌고 있으면 그 단계를 하지 않고 종료 2 · `reason: compaction_running` 이고, `ops-indexes` 가 만드는 동안에는
     `compact-instances --apply` 가 종료 1 입니다(그 오류 문구에 `ops-indexes` 가 실립니다). 이미 유효한 인덱스는 잠금 없이 끝납니다.
     `deleted-sample-index` 와 `ops-indexes` 는 같은 잠금으로 서로 막습니다(`lock_held`).
   - `deleted-sample-index` · `ops-indexes` 의 「대상 표에 표 잠금을 쥔 다른 세션」 판정에서 **autovacuum worker 를 뺍니다.**
     `0.1.37` 까지는 보통 autovacuum 이 그 표를 훑는 동안에도 `vacuum_in_progress` 로 시작하지 않았습니다. 이제 시작하고, 만들기의 잠금
     요청이 그 autovacuum 을 `deadlock_timeout` 뒤 취소합니다(PostgreSQL 로그에 `canceling autovacuum task`, 그 autovacuum 은 만들기가 끝난
     뒤 처음부터 다시 돕니다). wraparound 방지 autovacuum 은 취소되지 않습니다. 서버의 DB 사용자가 그 세션의 질의를 볼 수 있으면(superuser ·
     `pg_read_all_stats` 등) 그 표시를 보고 종전처럼 `vacuum_in_progress` 로 시작하지 않고, 볼 수 없으면 보통 autovacuum 과 가르지 못해
     시작한 뒤 그 뒤에서 기다립니다(진행 줄에 잠금 대기가 찍힙니다). 어느 쪽이든 점검 출력의 `freeze.relfrozenxid_age` 가
     `freeze.autovacuum_freeze_max_age` 에 가까우면 VACUUM 을 먼저 마칩니다. 수동 VACUUM · ANALYZE · 다른
     인덱스 작업은 종전처럼 `vacuum_in_progress` 입니다.

**마이그레이션** — 없음. 롤백 안전(이미지 `0.1.37` 로 되돌리면 2 ~ 6 이 이전으로 돌아갑니다. `0.1.37` 이미지는 `ops-indexes` 인자를 모르고 무시해
**보통 서버로 기동하고 끝나지 않으므로** 되돌린 동안 그 Job 을 돌리지 않습니다. 1 로 만든 인덱스는 남고 `0.1.37` 의 플래너도 그것을 쓸 수 있습니다 — 지우려면 `DROP INDEX CONCURRENTLY idx_instances_dataset_version`. 4 로 연
세션의 CVAT project 설명은 CVAT 에 남은 그대로입니다).
**호환성** — `0.1.37` 파드와 섞여 돌아도 됩니다(스키마가 같습니다). 교체는 RollingUpdate 로 합니다 — `0.3.31` 때 `strategy.type` 을
`Recreate` 로 둔 채면 교체 동안 서비스가 끊기므로 `0.3.31` 운영 조치 7 처럼 되돌린 뒤 올립니다. 교체 동안 옛 파드가 연 세션에는
`opened by` 가 붙지 않고, 옛 파드의 응답에는 `created_by_email` 이 없습니다.
**설정 키** — 없음
**운영 조치** — 없음(필수 아님). `instances` 가 큰 DB 에서 fork · 버전 삭제가 느리면 이 이미지로 올린 뒤 README 「운영 인덱스(ops-indexes)」의
순서로 `instance-version` 을 만듭니다. Job 의 이미지는 이 이미지여야 합니다 — 이전 이미지에 `ops-indexes` 를 주면 인자를 무시하고
보통 서버로 기동해 끝나지 않습니다. 만드는 동안 DB 전체의 vacuum 지평선이 묶이므로 쓰기가 적은 시간에 돌립니다.
**문서 정정** — 셋입니다.
1. `0.3.31` 동작 변경 10 의 「그 버전에 처음 쓰거나(…) … `observed` 가 됩니다」와 운영 조치 6 의 「쓰기를 받은 버전은 `observed` 가
   정상입니다」는 실제보다 넓게 적혀 있었습니다. legacy 버전이 `observed` 가 되는 것은 그 버전에 **관측(그룹 · 라벨 · 컴포넌트 · meta
   필드)을 기록하는 쓰기**가 있을 때와, 링크 · 샘플 가져오기의 대상이 될 때, 재계산 · 지정 삭제를 할 때입니다. 아래 쓰기는 legacy 를
   그대로 둡니다 — 태그 쓰기(단건 · `…/samples/tags/items` · by-filter), meta 키를 지우기만 하는(값이 모두 `null`) meta 쓰기, 값이 이미
   같아 아무것도 쓰지 않은 meta 쓰기 · 크기 보정, 저장된 값과 같은 annotation `PUT` · `PATCH`, 에셋 붙이기, 버전에서 빼기, 샘플 삭제.
   legacy 로 남아도 `/schema` 의 답은 같습니다(dataset 단위 관측으로 답하고, 그 표에는 새로 쓰지 않으며, `/schema` 에는 태그가 들지
   않습니다). `0.3.31` 패키지와 릴리스 본문의 문구는 바뀌지 않으므로 이 항목이 정정입니다.
2. docs/usage.md 의 facet 개수 「제한 시간(기본 3초, `exact=true` 50초) 안에 못 셌다」는 한도가 요청 전체에 걸리는 것처럼 읽혔습니다.
   한도는 개수를 세는 집계 문장 하나에 걸립니다 — 그 앞에서 다른 필드의 annotation 필터에 걸린 샘플을 고르는 단계와 DB 커넥션을
   기다리는 시간(최대 30 초)은 한도 밖이라, 응답이 3 초보다 훨씬 늦게 와도 `computed: true` 일 수 있습니다. 문구를 그렇게 고쳤습니다.
3. OpenAPI 에 필터 일괄 태그(`POST` · `DELETE /datasets/{id}/versions/{v}/samples/tags`)의 `403` · `404` · `409` 응답을 실었습니다. 동작은 같습니다.

## 0.3.31

image: `int2jieun/nexus-server:0.1.36` → `int2jieun/nexus-server:0.1.37`
digest: `sha256:e8ef4c61380c97f4d8683f5a09ae824de872aee4e528501459fc4a575df72f7e`

**동작 변경** — 다섯으로 묶습니다. 1~6 은 meta·태그·split 의 버전 격리, 7~9 는 링크·링크 해제·fork, 10~13 은 스키마 관측의 버전
단위화, 14~15 는 운영 CLI·문서, 16~18 은 샘플 이력·그 밖의 동작·지표입니다.

1. **버전에서 고친 meta·태그·split 은 그 버전에만 남습니다.** sealed 를 포함한 다른 버전의 조회 결과는 바뀌지 않습니다. 이전에는
   샘플 행에 값이 하나뿐이라 한 버전에서 고친 meta·태그가 그 샘플을 담은 모든 버전(sealed 포함)의 API 조회에 보였습니다.
   - 그 샘플을 링크한 버전이 쓰는 버전 하나뿐이고 그 버전에 그 샘플의 기록(meta·태그·split 사본, annotation 버전 행·표식)이 없으면 이전처럼
     샘플 행을 직접 고칩니다. 그 밖에는 그 버전의 사본(새 표 `version_sample_fields`)에 씁니다. **사본은 칸(meta·태그·split)마다
     따로입니다** — 바꾸는 칸만 사본이 되고(태그만 고치면 태그 배열만, meta 를 고치면 그 시점의 meta 전체), 사본이 아닌 칸은
     계속 샘플 행의 값을 읽습니다. 사본이 된 칸은 그 시점 값으로 고정됩니다(키 단위로 전파되지 않습니다).
   - 적재 뒤 split 을 바꾸는 API 는 없습니다 — 그래서 split 사본은 생기지 않고 모든 버전이 샘플 행의 split 을 읽습니다(사본 표의 split
     칸은 구조만 있습니다).
   - 실효 값이 바뀌지 않는 쓰기는 사본을 만들지 않습니다. 응답의 `updated` 와 by-filter 의 `confirm` 비교 수는 이전처럼 대상 수입니다(`keypoint-info` 는 이전과 다릅니다 — 4).
   - 저장: 사본은 바꾼 칸의 크기입니다(meta 를 바꾸면 그 샘플의 meta 전체, 태그만이면 태그 배열). sealed 버전을 부모로
     fork 한 버전의 수정은 부모가 같은 샘플을 링크하므로 늘 사본이고, 여러 샘플을 한 번에 바꾸는 쓰기(`keypoint-info` 일괄, 크기 보정
     overwrite, 태그 by-filter, CVAT 글 칸)는 다른 버전도 링크한(또는 그 버전에 기록이 있는) 샘플 가운데 값이 바뀐 수만큼 사본을 만듭니다. fork 는 부모의 사본을 복사하므로 부모 사본의 크기 합만큼
     fork 마다 다시 듭니다. 사본은 버전을 지울 때까지 남습니다.
   - 버전 문맥의 읽기 — 버전 경로의 샘플·annotation 조회(`GET /datasets/{id}/versions/{v}/samples/{sid}`·`.../annotations`), explorer·
     개수·facet·히스토그램·태그 값 목록·projection, manifest·`/manifest/samples`, seal 스냅샷, CVAT 세션 계획·라벨 계획·글 칸, 버전 이력,
     `GET /samples?dataset_id=&version=` — 는 그 버전의 값을 읽습니다. **버전 없는 샘플 읽기는 샘플 행의 값입니다**(`GET /samples/{id}`,
     `dataset_id`·`version` 을 함께 주지 않은 `GET /samples` — `dataset_id` 만 준 경우 포함). 버전 없는 `GET /instances` 는 이전처럼 저장된 annotation 행 그대로입니다(버전 행도
     함께 나옵니다).
   - clone job·샘플 가져오기는 원본 버전에서 보이는 값을 새 샘플의 값으로 옮깁니다. 버전 비교(`GET …/diff`)의 `changed` 에 meta·태그·
     split 이 다른 샘플이 더해집니다(태그 순서도 봅니다).
   - **에셋(`sample_assets`)은 이 격리 밖입니다** — 이전처럼 버전 사이에 공유됩니다.
2. **버전 없는 샘플 쓰기 경로 셋이 `410` 입니다.** 본문은 `{"error": "버전 경로를 쓰십시오: <새 경로>"}`(code 없음, 새 경로는
   `/datasets/{dataset_id}/versions/{version}/…` 템플릿 그대로)이고 인증이 없으면 `401` 입니다. `POST /samples`(버전에 없는 샘플 만들기)는 그대로입니다.

   | 이전 경로(`410`) | 새 경로 |
   |---|---|
   | `POST`·`DELETE /samples/{sample_id}/tags` | `POST`·`DELETE /datasets/{id}/versions/{v}/samples/{sample_id}/tags` |
   | `POST`·`DELETE /samples/tags` | `POST`·`DELETE /datasets/{id}/versions/{v}/samples/tags/items` |
   | `PATCH /samples/dimensions` | `PATCH /datasets/{id}/versions/{v}/samples/dimensions` |

   - 단건 태그: 그 버전에 없거나 삭제된 샘플은 `404`, 빈 `tags` 는 `400`(이전 경로는 `200`), 응답은 그 버전의 `Sample` 입니다.
   - `tags/items`(본문 `{"sample_ids", "tags"}`)는 **전부 또는 없음**입니다. 그 버전에 없거나 삭제된 샘플이 하나라도 있으면 `400`
     `code: meta_write_rejected`(`rejected: [{sample_id, reason: "not_found"}]`)이고 아무것도 쓰지 않습니다(이전 경로는 그런 id 를
     결과에서 조용히 뺐습니다). 같은 id 는 하나로 합치고 한 요청 10,000 건까지, 빈 `sample_ids`·`tags` 는 `400` 입니다. 응답은 요청
     샘플 전부의 그 버전 행(`sample_id` 순)입니다(이전은 없거나 삭제된 id 를 뺀 나머지, 순서 보장 없음).
   - 크기 보정: 그 버전에 없거나 삭제된 샘플은 그 항목만 `ok: false`(문구 「샘플이 없거나 삭제되었거나 이 버전에 속하지 않습니다」)라
     한 요청에 여러 dataset 의 샘플을 섞을 수 없습니다. 관측 기록은 실제로 쓴 항목만, 커밋 뒤에 합니다(기록 실패가 보정을 실패시키지
     않습니다).
3. **sealed 버전 경로로 샘플의 meta·태그·크기를 고치는 쓰기가 모두 `409` 입니다**(버전 설명 수정·subset 은 이전처럼, 새
   스키마 재계산도 sealed 에 됩니다). 크기 보정과 `keypoint-info` 는 이전에 sealed 를 일부러 통과시켰고, 태그 by-filter
   (`POST`·`DELETE /datasets/{id}/versions/{v}/samples/tags`)는 버전 상태를 보지 않았습니다. 이제 셋 다 sealed `409`, 준비 중·실패 버전 `409`
   `version_preparing` 이고, 태그 by-filter 는 없는 버전에 `404` 입니다(이전 `200` `updated: 0`). sealed 버전에 크기 보정을 하던 호출은
   이제 실패합니다 — 그 샘플이 든 draft 버전 경로로 부릅니다.
4. **`keypoint-info` 일괄 쓰기도 그 버전에만 반영됩니다.** 다른 버전도 링크한 샘플은 그 버전의 사본에 씁니다(이전에는 모든 버전이
   보는 샘플 행에 썼습니다). `confirm` 은 쓴 수가 아니라 **필터에 걸린 수**(meta 가 객체가 아닌 샘플 포함)와 비교하고 `updated` 는
   걸린 수 − `skipped_non_object_meta` 입니다(meta by-filter 와 같아졌습니다).
5. **by-filter 쓰기 셋(meta·태그·`keypoint-info`)은 대상을 먼저 잠가 고정하고, 잠근 뒤 그 버전에서 빠진 대상이 있으면 `400`
   `meta_write_rejected`(`not_found`, 앞 10,000 개)로 아무것도 쓰지 않습니다.** 태그·`keypoint-info` 경로에는 새 오류입니다. 다시 부르면
   됩니다. 실효 값이 바뀌지 않는 샘플은 쓰지 않습니다(태그 by-filter 는 이전에 confirm 을 맞추려고 대상 전부를 UPDATE 했습니다). meta
   by-filter 의 버전 `updated_at` 갱신은 실제로 쓴 것이 있을 때만입니다.
6. **meta 일괄 쓰기(items·by-filter)·annotation PUT·PATCH 의 meta·CVAT 글 칸 가져오기도 1 의 규칙을 따릅니다.** annotation PUT 의 「받은
   meta 가 저장값과 같으면 건너뜀」은 그 버전의 값과 비교합니다. 글 칸 가져오기에서 사본 쓰기가 그 버전에서 빠진 샘플에 걸리면 그
   프레임은 버린 편집(경고)으로 처리합니다. 글 칸 가져오기 응답의 `updated_meta_samples` 는 그 버전의 meta 가 실제로 바뀐 샘플
   수입니다(사본 쓰기가 그 버전에서 빠진 샘플에 걸려 버린 프레임은 세지 않습니다).
7. **링크(`POST /datasets/{id}/versions/{v}/samples`)의 응답이 `204` 빈 본문에서 `200` `{"linked", "skipped", "had_residue"}` 로 바뀝니다.**
   - **다른 버전에 링크된 샘플을 넣으려면 본문에 `from_version`(같은 dataset 의 버전 이름)이 필요합니다.** 없으면 `400`
     `code: from_version_required` 이고 `needs_origin: [{sample_id, versions}]`(샘플 `sample_id` 순 앞 1,000 개, 샘플마다 그 샘플이 든 버전
     앞 100 개)·`needs_origin_total` 이 실리며 아무것도 링크하지 않습니다. `from_version` 을 주면 새로 들어간 샘플은 그 버전에서 보이는
     meta·태그·split·annotation 을 함께 가져옵니다. sealed 버전도 출처가 됩니다.
   - 한 요청의 출처는 하나입니다. 보낸 샘플은 모두 `from_version` 의 멤버여야 하고(이미 대상에 있는 샘플은 예외), 아니면 `400` 입니다
     — 어느 버전에도 없는 샘플과 섞어도 `400` 입니다. `from_version` 이 대상과 같으면 `400`, 없으면 `404`, 준비 중·실패면 `409`
     `version_preparing` 입니다.
   - 어느 버전에도 링크되지 않은 샘플(`POST /samples` 로 만든 것, 모든 버전에서 뺀 것)은 `from_version` 없이 넣습니다. 그 값은 마지막으로
     공유 상태였을 때의 값이고 보장하는 값이 아닙니다(`compact-instances` 가 그 샘플의 읽히지 않던 annotation 공유 행을 지웠으면 그
     그룹은 비어 있습니다).
   - 이미 대상에 링크된 샘플은 건너뛰고 `skipped` 에 셉니다(그 편집은 그대로입니다 — 덮어쓰려면 빼고 다시 넣습니다).
   - 없는·삭제된 샘플(`404`)과 다른 dataset 의 샘플(`400`)이 섞이면 입력 순서와 무관하게 `404` 가 먼저입니다(이전은 첫 거절 id 의 사유).
   - 새로 들어간 샘플은 그 버전의 스키마 관측에 더해지고(11), 링크 트랜잭션 안에서 새 샘플 1,000 개마다 읽기가 늘어 샘플 잠금을 그만큼
     오래 쥡니다.
8. **샘플을 버전에서 빼면 그 버전의 기록(meta·태그·split 사본, annotation 버전 행·표식)은 사라진 것으로 봅니다.**
   - 다시 넣으면 7 의 규칙대로 `from_version` 의 값이고, 예전 편집은 되살아나지 않습니다. **annotation 은 이전에 링크를 끊어도 그
     버전의 행·표식이 남아 다시 넣으면 되살아났고, 이 변경은 이미 남아 있는 기록에도 적용됩니다**(이전 fork 의 자식이 이미 복제해 간
     것은 그 자식에 링크돼 있으면 그대로입니다). `had_residue` 는 새로 넣은 샘플 가운데 그런 기록이 남아 있어 지운 수입니다.
   - 링크 해제(`DELETE /datasets/{id}/versions/{v}/samples`) 응답 `{"removed"}` 에 `had_residue`(뺀 샘플 가운데 그 버전에 기록이 있던 수)가
     더해집니다. 권한은 이전처럼 쓰기(`editor` 이상, 로봇 포함)입니다.
   - **열린 CVAT 세션(`creating`·`open`)이 잡은 샘플이 하나라도 있으면 링크 해제가 `409` `code: samples_in_open_session`** 이고
     아무것도 빼지 않습니다(이전 `200`). 세션을 close 한 뒤 다시 부릅니다. 같은 경로의 sealed `409` 는 이전처럼 code 가 없습니다.
   - 링크 해제는 그 샘플들의 쓰기와 줄을 섭니다 — 해제가 진행 중인 샘플의 annotation PUT·PATCH·단건 태그 쓰기는 기다렸다가
     `404`, 일괄 쓰기(meta·태그 items, 크기 보정, by-filter, CVAT 글 칸)는 해제가 끝난 뒤의 링크로 판정합니다(이전에는 해제와 겹친
     쓰기가 성공으로 답하고 편집이 사라질 수 있었습니다). 커밋 중인 seal 과 겹친 해제는 seal 을 기다린 뒤 `409` 입니다.
   - 기록은 해제 때 바로 지우지 않고 아무도 읽지 않는 채 남았다가 다시 넣을 때 지워지거나 `compact-instances` 가 회수합니다(14).
   - annotation 쓰기의 직접 모드 판정은 그 샘플을 링크한 버전만 셉니다(이전에는 링크가 끊기고 행·표식이 남은 버전도 셌습니다).
9. **새 버전 만들기(`fork_from`)·저장된 필터의 물질화는 부모의 meta·태그·split 사본을 물려받고, 부모에서 링크가 끊긴 샘플의 기록은
   복제하지 않습니다**(이전에는 링크와 무관하게 부모의 버전 행·표식을 복제했습니다). 실행 시점의 부모 값을 물려받으므로 `202` 로 대기한
   fork 는 그 사이 부모에 들어간 쓰기를 봅니다. 진행 목록의 fork `copy` 단계 수에 사본만 있는 샘플이 더해지고, 새 버전에 링크되지 않은 부모의 잔여 샘플은 빠집니다.
10. **스키마 관측이 버전 단위입니다.** `/schema`·사이드바 값 목록(facet 의 `group_key`·`<group>.label`·`<group>.component.type`·관측
    전용 meta 필드)이 그 버전의 데이터를 따릅니다. 이전에는 dataset 단위라 버전과 무관하게 같은 답을 주고 지운 데이터의 항목이 남았습니다.
    - `/schema` 응답에 `schema_state`(`legacy`·`observed`·`exact`)와 `computed_at` 이 더해집니다.
    - **`legacy` 는 이 이미지로 올리기 전에 있던 버전입니다** — 재계산 전까지 이전처럼 dataset 단위 관측으로 답하므로 올린 직후 기존
      버전의 `/schema`·사이드바는 그대로입니다. 그 버전에 처음 쓰거나(링크·샘플 가져오기의 대상이 될 때 포함 — 거절된 링크도
      해당합니다) 그 버전의 재계산·지정 삭제를 하면 그때의 dataset 관측을 「물려받은」 관측으로 복사하고 `observed` 가 됩니다(재계산이 끝나면 `exact`). legacy
      버전을 부모로 fork 하면 부모는 legacy 로 남고 자식이 그때의 dataset 관측을 물려받습니다.
    - **올린 뒤 빈 버전·적재로 만든 버전은 그 버전의 데이터에서 관측한 것만 보입니다** — 다른 버전에만 있는 그룹·meta 필드는 그 버전의
      `/schema`·사이드바에 없고, 그런 meta 필드의 facet 은 `400` 입니다(오타와 같은 처리). fork 로 만든 버전은 부모의 관측을 물려받습니다
      — 전체 fork 는 부모의 관측을 그대로, 부분·필터 fork 는 물려받은 관측으로 복사해 값이 없어도 목록에 남습니다. seal·재계산이 그 버전의
      데이터로 다시 맞춥니다.
11. **seal 이 그 버전의 관측을 seal 시점 데이터의 정확한 집합으로 바꾸고 `exact` 가 됩니다** — 버전에서 뺀 샘플·지운 데이터의 항목이
    사라집니다. sealed 데이터에 한 컴포넌트 이름의 두 타입이 있으면 seal 은 성공하고 샘플 수가 많은 타입(같으면 타입 이름순 앞)을 남기며
    서버 로그에 경고만 남깁니다. 링크는 새로 들어간 샘플의 실데이터를 관측합니다.
12. **한 버전 안에서 한 그룹의 컴포넌트 이름은 한 타입입니다.** 그 버전에서 직접 관측한 이름을 다른 타입으로 쓰거나 한 요청 안에서 한
    이름에 두 타입을 쓰면 `400`(code 없음, 메시지에 그룹·이름·두 타입)입니다.
    - 대상: 적재(`/ingest/batch` 는 그 item 만), annotation PUT·PATCH, CVAT 가져오기(그 샘플은 반영하지 못한 편집으로 남아 force 없는
      close 가 `409`), 샘플 가져오기·clone job(전체 실패 — clone job 은 `failed` 이고 대상을 롤백), `from_version` 링크(아무것도 링크하지
      않음).
    - **검사는 그 요청에서 바뀐 그룹에만 합니다** — 바꾸지 않은 GET→PUT 은 통과하지만, **이미 두 타입이 섞인 그룹은 한 인스턴스만
      고쳐도 `400`** 입니다. 한 샘플 안에서 섞였으면 그 데이터를 고쳐야 하고(요청 자체에 두 타입이 있습니다), 샘플 사이에 섞였으면
      지정 삭제로 그 관측을 지운 뒤 고칩니다(재계산은 많은 쪽 타입을 남겨 적은 쪽 샘플은 여전히 `400` 입니다).
    - 물려받은 관측(legacy·부분 fork)과 다른 타입은 받고 관측이 새 타입으로 바뀝니다. meta 필드는 이 규칙 밖입니다. 버전마다 타입이
      달라도 됩니다.
    - **최선 노력입니다** — 같은 이름을 두 타입으로 동시에 처음 쓰는 쓰기, 같은 배치 안 두 item 의 첫 쓰기, 관측 기록이 실패해 빠진 이름은
      통과합니다(재계산의 `conflicts` 가 잡습니다).
    - 결함 수정: 적재에서 파서가 버리는 원소(label 없음 등)의 컴포넌트 타입이 더는 관측에 남지 않고 검사 근거도 되지 않습니다. 이전에는
      저장되지 않은 원소의 컴포넌트가 `/schema` 에 나타날 수 있었습니다.
13. **스키마 재계산과 지정 삭제 경로를 더합니다.**
    - `POST /datasets/{id}/versions/{v}/schema/recompute` → 늘 `202` `{"job"}` + `Location: /api/v1/schema-jobs/{job_id}`(같은 버전의
      재계산이 대기·실행 중이면 그 작업). 준비 중·실패 버전 `409` `version_preparing`, sealed 버전도 받되 seal 스냅샷(shard manifest)이
      없는 sealed 버전은 `409` 입니다.
    - `GET /api/v1/schema-jobs/{job_id}` — 상태(`queued`·`running`·`done`·`failed`)와 결과 `{"conflicts": [{"group", "name", "types",
      "sample_count"}], "replaced", "samples"}`(`types` 는 많은 순이고 첫째가 관측에 남긴 타입, `sample_count` 는 타입 → 샘플 수). 로그인한
      사용자면 viewer 도 봅니다(요청자 이메일은 본인·관리자에게만). 끝난 작업은 끝난 지 7 일이 지나면 하루마다 도는 정리가 지웁니다.
    - draft 는 그 버전의 데이터를 샘플 1,000 개 묶음마다 짧은 트랜잭션으로, sealed 는 seal 스냅샷을 샤드 하나씩 읽습니다. 큰 버전은 오래
      걸립니다. 시작할 때의 관측 중 결과에 없는 항목만 지우고 결과를 넣으므로 재계산 도중 기록된 항목은 남지만, 이미 훑은 샘플에 같은
      항목을 도중에 다시 쓴 경우 그 항목이 지워질 수 있습니다 — **draft 의 `exact` 는 최선 노력입니다.** 도중에 그 버전이 sealed 가 되면
      seal 의 결과를 덮지 않습니다(`replaced: false`). 취소는 없습니다.
    - seal·fork 작업 줄(`/api/v1/version-jobs`)과 따로 파드마다 하나씩 돌아 그 줄을 밀지 않고 버전 응답의 `job` 에도 실리지 않습니다.
    - `DELETE /datasets/{id}/versions/{v}/schema/labels`(`{"items": [{"group", "label"}]}`)·`.../schema/components`(`{"items": [{"group",
      "name"}]}`)·`.../schema/meta-fields`(`{"items": [{"field", "value_type"?}]}`, 타입이 없으면 그 필드 전부) → `200` `{"deleted"}`. 데이터를
      확인하지 않습니다 — 잘못된 데이터를 먼저 지우고 항목을 지웁니다. items 1~1,000, sealed `409`, 준비 중·실패
      버전 `409` `version_preparing`. legacy 버전에 부르면 먼저 dataset 관측을 물려받은 뒤 지우므로 `observed` 가 됩니다.
    - 재계산·지정 삭제는 `editor` 이상(로봇 포함)입니다.
14. **`compact-instances` 에 잔여 단계를 더합니다.** 그 샘플을 읽는 버전이 링크만 세게 되어(8), 링크가 끊긴 (샘플, 버전)의 버전 행·
    표식·meta·태그·split 사본을 1 단계보다 먼저 지웁니다. `--keep-residue` 로 끕니다(옮기기·공유 행 지우기는 이 옵션과 무관하게 링크만 보고
    돕니다). 결과 JSON 에 `residue_version_rows_deleted`·`residue_sample_fields_deleted` 가 더해지고 `steps_disabled` 에 `residue` 가 올 수
    있습니다. undo 기록에서 잔여 버전 행은 `"step": "residue"` 줄(instances 행 줄과 같은 모양, `kind` 없음), meta·태그·split 사본은
    `"step": "residue", "kind": "sample_fields"` 줄입니다. 두 줄 모두 값은 `row` 객체 안에 있습니다(`{"run", "batch", "step", "kind"?, "row": {…}}`).
    사본 줄의 `row` 는 `{sample_id, dataset_version_id, meta_text, meta_set, tags, split, split_set}` 이고(`meta_set` 이 참인데 `meta_text` 가
    `null` 이면 NULL meta 의 사본입니다 —
    `meta_text` 는 `meta::text` 원문, 사본이 아닌 칸은 `meta_set`·`split_set` 이 거짓이고 값이 `null`, 태그가 사본이 아니면 `tags` 가
    `null` — 되살릴 때 `null` 을 빈 배열로 바꾸면 빈 태그 사본이 됩니다)입니다. 되살릴 때는 `kind` 로 두 모양을 가릅니다. **링크된 사본만 있는 샘플은 후보가 아닙니다.**
15. **OpenAPI 문서**: 이전 경로 다섯 작업(태그 넷·크기 보정)의 operationId 가 `gone_sample_tags`·`gone_sample_tags_delete`·
    `gone_sample_tags_bulk`·`gone_sample_tags_bulk_delete`·`gone_sample_dimensions` 로 바뀌고(응답은 `410`), 원래 이름
    (`add_sample_tags`·`remove_sample_tags`·`add_sample_tags_bulk`·`remove_sample_tags_bulk`·`set_sample_dimensions`)은 새 버전 경로의
    작업이 씁니다 — 스펙에서 생성한 클라이언트는 같은 이름의 메서드가 `dataset_id`·`version` 을 받는 새 경로로 바뀝니다. `GET …/schema` 의 요약 문구가 「그 버전의
    관측(legacy 버전은 dataset 단위 관측)으로 만든 sample_fields 머지」로 바뀝니다.
16. **샘플 이력(`GET /datasets/{id}/samples/{sample_id}/history`)의 항목이 그 버전의 값을 줍니다.** `annotation.meta` 가 그 버전에서
    보이는 meta 가 되고(이전에는 버전과 무관한 샘플 행의 값), 항목 바로 아래에 `tags`(문자열 배열)·`split`(문자열 또는 `null`)이
    더해집니다. `annotation` 은 annotation `PUT` 이 받는 모양 그대로입니다.
17. **그 밖의 동작 변경.**
    - 샘플 가져오기·clone job: 대상 버전이 가져오는 도중 sealed 가 되면 `409`(이전에는 sealed 버전에 샘플이 더해질 수 있었습니다),
      원본 샘플이 그 사이 원본 버전에서 빠졌으면 `400` 입니다. 원본의 meta·태그·split 은 원본 샘플을 잠근 뒤 읽어 annotation 과 같은
      시점의 값입니다.
    - 태그·`keypoint-info` by-filter 가 실제로 쓰면 버전의 `updated_by`·`updated_at` 을 갱신합니다(meta by-filter 와 같습니다).
    - `/ingest/batch` 의 한 배치가 한 컴포넌트 이름을 두 타입으로 처음 쓰면, 관측에는 그 타입을 쓴 item 이 많은 쪽(같으면 타입 이름순
      앞)이 남습니다(seal·재계산과 같은 규칙, 이전에는 이름순 앞).
    - annotation PUT·PATCH 의 스키마 관측은 받은 JSON 이 아니라 저장되는 인스턴스에서 뽑습니다(적재와 같습니다).
18. **지표 셋을 더하고 커넥션 경고·seal 잠금이 바뀝니다**: `nexus_schema_jobs_total{result}`(`done`·`failed`, 둘 다 0 부터), 버전 사본 표의 크기
    `nexus_version_sample_fields_bytes`(힙·TOAST·색인 합계 바이트)와 행 수 추정 `nexus_version_sample_fields_rows_estimate`(PostgreSQL 통계,
    마지막 VACUUM·ANALYZE 기준). 뒤의 둘은 DB 전역 값이고 표를 읽지 않으며, 250 ms 안에 못 읽으면 직전 값이 남습니다. 기동 경고 `seal.max_concurrent` 의 커넥션
    수에 스키마 재계산 몫이 더해집니다(계속 쥐는 수 `상한 × 2 + 1`, 순간 최대 `상한 × 5 + 3`) — 경고가 나는 문턱(상한 2 이상)은 같습니다.
    seal 의 메인 manifest 단계가 `version_sample_fields` 에도 AccessShareLock 을 쥐고, seal 의 마지막 트랜잭션이 스키마 관측 표를
    교체합니다.

**마이그레이션** — 039 를 추가합니다. **이 버전은 마이그레이션 039 를 추가하며, 이미지 `0.1.36` 이하로 롤백할 수 없습니다.** 같은 마이그레이션 집합을 가진 가장 낮은 이미지는
`0.1.37` 입니다.
- **영향받는 테이블** — 새 표만 만듭니다: `version_sample_fields`, `version_schema_obs_labels`·`version_schema_obs_components`·
  `version_schema_obs_meta_fields`, `version_schema_state`, `schema_jobs`. 기존 표 ALTER·백필은 없습니다. 외래 키 때문에
  `dataset_versions`·`users` 에 ShareRowExclusiveLock 이 잠깐 걸리고 `lock_timeout` 3 초입니다.
- 새 표 `version_sample_fields` 에만 자동 ANALYZE 문턱을 낮춥니다(`autovacuum_analyze_threshold = 1000`,
  `autovacuum_analyze_scale_factor = 0.01`) — 대량 사본 쓰기 직후 통계가 비어 계획이 나빠지지 않게 합니다.
- **예상 소요시간** — 행 수와 무관하게 표 생성만입니다(수 초 이내, 샘플 150 만 DB 에서 56 ms).
- **롤백** — 사본·관측이 생긴 뒤에는 데이터를 잃습니다. 절차와 SQL 은 차트 README
  [되돌리기 › 039 가 적용된 DB](https://github.com/int2nexus/cas-server/blob/nexus-server-0.3.36/charts/nexus-server/README.md#039-가-적용된-db) 이고, **파드를 0 개로 내린 뒤** SQL 을 돌리고 이전 판 리비전으로
  `helm rollback` 합니다(파드를 0 개로 내리므로 rollback 전에 Recreate 로 바꿀 필요는 없습니다. helm 4 면 rollback 뒤 README 되돌리기 4 대로 RollingUpdate 로
  되돌립니다). 파드가 떠 있는 채 SQL 을 돌리면 그 파드가 재시작하며
  039 를 다시 적용합니다. `0.1.33` ~ `0.1.36` 으로 되돌릴 때는 039 만 걷습니다. 잃는 것과 미리 떠 둘 것(사본 표 내보내기)은 그 절에
  있습니다 — 사본의 값, `0.1.37` 에서 seal 한 버전의 API 조회와 스냅샷의 일치, 지정 삭제·seal 이 지운 관측(되살아납니다). `0.1.37` 에서
  `compact-instances --apply` 를 `--keep-residue` 로, `--keep-shared` 없이 돌렸다면 되돌리지 않습니다(스냅샷 복원만). 업그레이드 전 `pg_dump`(또는 PITR 기준점)가
  가장 확실합니다.

**설정 키** — 없음

**호환성** — SDK·웹을 서버보다 **먼저** 올립니다 — SDK `0.1.28` 과 웹 nexus-client 차트 `0.1.23`(이미지 `0.1.25`)은 응답 헤더
`X-Nexus-Version` 으로 서버 판을 보고 경로를 고르므로 이전 서버에서도 그대로 동작합니다.
- 샘플 태그 일괄(`add_tags_bulk`·`remove_tags_bulk`)과 크기 보정(`set_sample_dimensions`·`backfill_dims`)은 SDK `0.1.28` 이상에서 새 경로로
  갑니다. 단 `NexusClient` 메서드를 직접 부를 때는 `dataset_id`·`version` 을 넘겨야 하고, 넘기지 않으면 `0.1.28` 에서도 이전 경로로 가서
  `410` 입니다. `0.1.27` 이하 SDK 는 이 호출들이 `410` 으로 실패합니다(dataset 태그는 영향이 없습니다).
- 다른 버전에 있는 샘플을 `from_version` 없이 링크하면 SDK 와 무관하게 `400` 이고, `from_version` 인자는 SDK `0.1.28` 부터입니다.
- 웹 `0.1.24` 이하(이미지)는 이 서버에서 태그 편집이 `410` 으로 실패합니다. 이전 경로를 직접 부르는 도구도 새 경로·링크 응답(`200`)·
  `from_version`·링크 해제 `409` 를 다뤄야 합니다. 이전 경로를 남겨 두는 전환 기간은 없습니다(이전 경로는 모든 버전이 보는 값을 고칩니다).
- 운영 CLI(`compact-instances`·`reconcile-snapshots`·`deleted-sample-index`)는 `0.1.37` 이미지로 돌립니다. `compact-instances` 는 dry-run 을
  포함해 DB 와 바이너리의 마이그레이션 집합을 대조하므로 039 를 모르는 `0.1.36` 이하는 시작하지 않습니다(`reconcile-snapshots`·
  `deleted-sample-index` 는 이 대조를 하지 않습니다).
- `0.3.30` 을 건너뛰고 올리면 그 판의 cas 호출 시한이 함께 들어옵니다 — cas 차트 `config.requestTimeoutSecs` 가 `0` 이거나 150 이상이면
  시한(150 초)이 cas 보다 먼저 걸립니다(`0.3.30` 절).

**운영 조치** — **이 판의 교체는 `strategy.type=Recreate` 입니다.** 이전 이미지 파드와 섞이면 이전 파드가 사본을 모른 채 모든 버전이
보는 값을 고치고, 그 파드가 돌린 seal 은 사본을 뺀 값으로 스냅샷을 cas 에 남깁니다(되돌릴 수 없습니다). 절차의 모양은 `0.3.23` 절
1~5 와 같지만 **판 번호와 확인 값은 아래를 씁니다**(`0.3.23` 절의 `0.3.23`·`0.3.22`·`0.1.29`·`applied=2`·`34`·`36`·035·036 을 그대로
쓰지 않습니다). `<릴리스>`·`<fullname>` 찾는 법은 `0.3.23` 절과 같습니다.

교체 동안 서비스가 끊깁니다. 마이그레이션은 즉시라 끊기는 시간은 대부분 파드 종료(종료 유예 최대 30 초, preStop 5 초 포함)와 이미지
받기·기동입니다. SDK 는 서버 부재를 첫 실패부터 120 초(`retry_timeout`)까지만 다시 시도하므로 이미지를 노드에 미리 받아 두고, 2 부터 5
까지는 seal·새 버전 만들기(물질화 포함)·CVAT 세션 만들기·clone job 요청을 멈추게 합니다(적재는 멱등 키 덕에 다시 돌려도 중복되지
않습니다).

1. SDK `0.1.28`·웹(nexus-client 차트 `0.1.23`)을 먼저 올리고, 위 **호환성** 의 호출을 고칩니다.
2. 진행 중인 작업이 없는지 확인합니다. `0.3.23` 절 1 의 세 질의(진행 중인 seal·`creating` 세션·도는 clone job)와 아래가 모두 0 행이어야
   하고, 이전 이미지의 운영 CLI(`compact-instances`·`deleted-sample-index`·`reconcile-snapshots`)도 돌고 있지 않아야 합니다. 대기
   (`queued`) 작업은 남아도 새 파드가 이어 돌립니다.

   ```sql
   SELECT j.job_id, j.kind, v.dataset_id, v.version, j.started_at
   FROM version_jobs j JOIN dataset_versions v USING (dataset_version_id)
   WHERE j.state = 'running';
   ```

3. 교체 직전에 `pg_dump` 스냅샷(또는 PITR 기준점)을 둡니다. 복원 방법과 주의(`--clean` 만으로는 안 되고 DB 를 다시 만든다)는
   `0.3.23` 절 2 와 같습니다. 복원은 파드를 0 개로 내린 뒤 하고, 복원 뒤에는 이 교체 전 리비전(차트 `0.3.29` 등 지금 판)으로
   `helm rollback` 합니다 — 0.1.37 파드가 떠 있는 채 복원하면 그 파드가 039 를 다시 적용합니다. 덤프가 오래 걸렸으면 4 로 가기 직전에
   2 의 질의를 다시 돌려 모두 0 행인지 확인합니다.
4. Deployment 를 먼저 Recreate 로 바꿉니다(strategy 만 바뀌어 파드는 다시 뜨지 않습니다).

   ```bash
   kubectl -n <namespace> patch deploy <fullname> --type=json \
     -p '[{"op":"replace","path":"/spec/strategy/type","value":"Recreate"},{"op":"remove","path":"/spec/strategy/rollingUpdate"}]'
   kubectl -n <namespace> get deploy <fullname> -o jsonpath='{.spec.strategy}'   # {"type":"Recreate"} 이어야 합니다
   ```

   이미 Recreate 이고 `rollingUpdate` 가 없으면 patch 가 `The request is invalid` 로 실패합니다 — jsonpath 가 `{"type":"Recreate"}` 이면
   그대로 5 로 갑니다. **helm 4 에서는 4 가 필수입니다**(건너뛰면 5 가 `spec.strategy.rollingUpdate: Forbidden` 으로 거부되고 이전 파드가
   그대로 남습니다 — 4 를 한 뒤 5 를 다시 실행합니다). GitOps 로 배포한다면 4 대신 Git 의 values 에 `strategy.type: Recreate` 를
   적습니다(`kubectl patch` 는 sync 가 되돌릴 수 있습니다).
5. 올립니다. `--install` 을 붙이지 않습니다.

   ```bash
   helm repo update
   helm upgrade <릴리스> int2nexus/nexus-server -n <namespace> --version 0.3.31 \
     -f <기존 values 파일> --set strategy.type=Recreate
   ```

   - `--reuse-values` 를 쓰면 이미지가 이전 태그로 남습니다 — 쓴다면 `--set image.tag=0.1.37` 을 함께 줍니다. values 파일이
     `image.tag`·`image.digest` 를 고정해 두었다면 `0.1.37`(digest 는 위 값)로 바꿉니다.
   - values 에 `strategy.rollingUpdate` 가 적혀 있으면 지웁니다 — Recreate 에 그 값이 함께 있으면 helm 3·4 모두 거부됩니다.
6. 확인합니다.
   - `kubectl -n <namespace> get deploy <fullname> -o jsonpath='{.spec.strategy.type} {.spec.template.spec.containers[0].image}'` 가
     `Recreate int2jieun/nexus-server:0.1.37`(digest 로 핀했으면 그 digest).
   - 파드 로그에 `마이그레이션 완료 applied=1`(`0.1.33` ~ `0.1.36` 에서 올린 DB 기준, `applied=0` 만 보이면 이미 적용된 DB 입니다).
   - `SELECT max(version) FROM _sqlx_migrations;` 가 `39`.
   - 인증된 요청의 응답 헤더 `X-Nexus-Version: 0.1.37`.
   - 올린 뒤 쓰기·링크·fork 가 없었던 기존 버전(예: sealed 버전)의 `GET /datasets/{id}/versions/{v}/schema` 가
     `schema_state: "legacy"`(올리기 전과 같은 답). 쓰기를 받은 버전은 `observed` 가 정상입니다.
   - 파드가 재시작을 반복하고 로그가 `lock timeout` 이면 `pg_stat_activity` 에서 `dataset_versions`·`users` 를 쥔 nexus 밖의 긴
     트랜잭션을 찾습니다.
7. 교체가 끝나면 RollingUpdate 로 되돌립니다(`0.3.23` 절 「이 판 뒤의 교체」와 같은 방법). helm 3 은 5 의 `helm upgrade` 를
   `--set strategy.type=Recreate` 없이 한 번 더 실행합니다(strategy 만 바뀌어 파드는 다시 뜨지 않습니다, `--reuse-values` 면
   `--set strategy.type=RollingUpdate`). helm 4 는 4 의 patch 가 `strategy.type` 을 소유하므로 `0.3.23` 절의 `kubectl patch --type=merge`
   로 되돌립니다.
   GitOps 면 Git 의 values 에서 `strategy.type` 을 지웁니다.

올린 뒤 기존 버전의 스키마를 그 버전의 데이터로 맞추려면 버전마다 재계산을 겁니다(필요한 버전만). 링크가 끊긴 기록을 회수하려면
`compact-instances` 를 교체가 끝난 뒤 `0.1.37` 이미지로 돌립니다(교체·되돌리기 중에는 돌리지 않습니다).

**주의** — 사본 meta 의 포함 검사(CVAT 트랙 할당·시퀀스 조회)는 그 버전의 사본 수에 비례합니다(샘플 150 만이 모두 사본인 버전에서
1.3~1.5 초). 사본이 많은 버전의 facet 개수·히스토그램은 사본이 없는 버전보다 느릴 수 있습니다(150 만 샘플이 모두 태그 사본인 버전의
태그 facet 2.95 초 대 사본 없음 1.52 초). 사본이 없는 버전은 같은 DB 에서 이전 이미지보다 빠르거나 비슷했습니다(태그 facet 6.98 →
1.58 초, `meta.camera` facet 31.6 → 21.9 초, 히스토그램 2.76 → 2.87 초, 태그 하나 개수 3.89 → 0.93 초 — 응답 본문은 같습니다). 버전 문맥의
개수·facet·목록은 버전 링크 조건을 그 버전의 id 로 겁니다(결과 집합은 같습니다). 태그 조건이 붙은 개수·facet·일괄 쓰기 대상 고르기는
그 버전의 링크 수에 비례해, 드문 태그는 이전보다 느리고(150 만 버전 0.4 초 안) 흔한 태그는 빠릅니다. 측정은 로컬 PostgreSQL 18.6,
샘플 150 만 기준입니다.

## 0.3.30

image: `int2jieun/nexus-server:0.1.35` → `int2jieun/nexus-server:0.1.36`
digest: `sha256:75248830beede1a070d02a153c08ed1b81957bff7a74f5ac374a4db1d4677875`

**동작 변경** — ⑴ cas 호출에 시한이 생깁니다. ⑵ explorer 요청에 `include_asset_urls` 가 더해집니다. ⑶ 진행 중인 fork 를
관리자가 취소하면 도는 복제 문장을 기다리지 않고 끊습니다. 그 밖의 호출은 `0.1.35` 와 같습니다.

1. **cas 호출의 시한.** `0.1.35` 까지는 cas 호출에 시한이 없어, cas 가 응답하지 않으면 seal 이 샤드 HEAD · PUT 에서 seal 자리와
   DB 커넥션을 쥔 채 기다리기만 했습니다. 이제 요청 종류마다 시한이 있습니다(설정 키가 아닙니다).

   ```
   연결(TCP · TLS 수립)                              10 초
   HEAD · DELETE · 버킷 만들기 · 목록 · GET 응답 헤더    150 초
   seal 메인 manifest 의 HEAD                         30 초
   PUT(본문을 다 가진 요청 — 샤드 등)                   300 초 + MiB 당 1 초
   GET 본문                                          조각 사이 60 초
   ```

   seal 메인 manifest 의 PUT(본문을 흘려 보내는 요청)은 이 표가 아니라 그 단계의 시한을 씁니다 — 진행이 60 초 멈추면 끊고, 본문을 다
   보낸 뒤 응답을 `300 초 + 1 초/MiB` 기다립니다(이전 판과 같습니다).

   - 150 초는 cas 의 요청 상한(cas 차트 `config.requestTimeoutSecs`, 기본 120 초)보다 길게 잡은 값입니다. cas 가 살아 있으면 cas 의
     응답(408 · 503)이 먼저 오고, 이 시한은 응답이 아예 오지 않을 때만 걸립니다. 그 값을 150 초 이상으로 올리거나 `0`(끔)으로 둔 cas 에서는
     이 시한이 먼저 걸립니다.
   - PUT 은 `300 초 + 객체 크기(MiB) × 1 초` 안에 끝나지 않으면 끊깁니다. 작은 객체는 300 초의 여유가 있고, 큰 객체일수록 끊기는
     평균 속도가 1 MiB/s 에 가까워집니다(1 GiB 는 평균 약 0.77 MiB/s 보다 느리면 끊깁니다).
   - 시한에 걸린 호출은 다른 cas 오류와 같이 처리합니다. 요청 안에서 기다린 호출은 응답이 502 `cas error: …` 이고, seal 은 그 작업이
     실패해(작업 `error` 는 `cas error`) 버전이 draft 로 남습니다. 샘플 · 버전 삭제의 cas 정리는 커밋 뒤에 돌므로 삭제는 성공하고
     `nexus_cas_delete_failures_total` 이 오릅니다.
2. **explorer 의 `include_asset_urls`.** `POST /datasets/{id}/versions/{v}/samples/explorer` 본문에 `include_asset_urls: true` 를 주면 각
   행에 `asset_urls`(`image` 밖 role → 주소, role 이름순, `image_url` 과 같은 규칙)를 싣습니다. `image` 밖 에셋이 없는 행에는 키가
   없습니다.
   - 생략하거나 `false` 면 응답이 `0.1.35` 와 같습니다.
   - `fields`(projection)와 함께 `true` 면 400 입니다.
   - 같은 이름(`asset_urls`)의 annotation 그룹이 있는 행에는 싣지 않습니다.
   - 저장된 필터(subset)의 읽기 · 물질화는 이 값을 무시합니다.
3. **진행 중 fork 의 취소.** `POST /api/v1/version-jobs/{job_id}/cancel` 로 진행 중인 fork 를 취소하면, 실행을 멈춘 뒤 그 fork 의 복제
   문장에 DB 취소를 보냅니다. 실행을 멈추는 때는 종전과 같습니다(같은 파드면 곧바로, 다른 파드가 돌리면 다음 heartbeat 인 30 초 안).
   `0.1.33` ~ `0.1.35` 는 실행만 멈추고 DB 는 그 문장을 끝까지 돌아, 그 문장이 끝날 때까지 작업이 `running` 으로 남고 버전도
   `failed` 가 되지 않았습니다. 진행 중인 seal 의 취소는 그대로입니다 — 취소 정리가 그때 돌던 문장과 잠금이
   부딪히지 않아 기다리지 않고, 그 문장 하나(메인 manifest 단계는 최대 300 초)가 끝날 때까지 그 DB 커넥션만 쓰입니다.

**마이그레이션** — 없음. 롤백 안전(이미지 `0.1.35` 로 되돌리면 1 · 2 · 3 이 이전으로 돌아갑니다 — cas 호출의 시한이 없어지고,
`include_asset_urls` 는 무시되며, fork 취소는 다시 그 문장을 기다립니다).
**설정 키** — 없음

## 0.3.29

image: `int2jieun/nexus-server:0.1.34` → `int2jieun/nexus-server:0.1.35`
digest: `sha256:47a79608857e8d16ee0b6e849505275402e3c80298deb0f251de109af4f9b096`

**동작 변경** — ⑴ 버전 작업 진행의 seal `main_manifest` 단계가 끝에서 하나 모자라지 않습니다. ⑵ 끝낸 버전 작업의 크기 지표 둘이
더해집니다. 그 밖의 호출은 `0.1.34` 와 같습니다.

1. **seal `main_manifest` 진행.** `0.1.34` 는 두 번 읽는 각 패스의 마지막 샘플을 진행 값에 넣지 않아, 1 차가 끝나면 `n − 1`, 2 차가
   끝나면 `2n − 1`(150 만 샘플에서 2,999,999 / 3,000,000)인 채 다음 단계로 넘어갔습니다. 이제 1 차 끝에 `n`, 2 차 끝에 `2n` 입니다.
   진행 지표 `nexus_version_job_progress_ratio` 도 같은 값을 따라 1 이 됩니다. seal 결과와는 무관합니다.
2. **지표 둘이 더해집니다**(`/_internal/metrics` — 시크릿에 `NEXUS__METRICS__TOKEN` 이 있을 때). 둘 다 히스토그램이고 버전 id 라벨은 없습니다.
   - `nexus_version_job_samples{kind}` — `done` 으로 끝난 버전 작업의 샘플 수. `kind` 는 `seal`·`fork` 입니다. seal 은 sealed
     샘플 수(지운 샘플 제외, 버전 응답의 `sample_count` 와 같습니다), fork 는 새 버전에 링크한 수입니다(필터 없는 fork 는 원본의
     링크를 그대로 복제하므로 지운 샘플의 링크도 셉니다). 구간은 1,000 · 10,000 · 50,000 · 100,000 · 250,000 · 500,000 · 1,000,000 · 1,500,000 · 2,000,000 ·
     3,000,000 · 5,000,000 입니다.
   - `nexus_seal_main_manifest_bytes` — `done` 으로 끝난 seal 의 메인 manifest 바이트 수. 로그 줄 `seal 메인 manifest` 의 `bytes` 와
     같은 값이고, 같은 내용이 이미 올라가 있어 업로드를 건너뛴 경우도 그 크기를 셉니다. 구간은 1 · 10 · 50 · 100 · 250 · 500 MiB ·
     1 · 2 · 4 GiB 입니다.

   두 지표는 `nexus_version_jobs_total{result="done"}` 을 세는 자리에서 함께 기록합니다. 실패 · 취소 · 잠금을 못 잡아 줄로 돌아간
   작업은 들어가지 않습니다. `done` 이어도 그 실행이 크기를 모르는 작업은 빠집니다 — 기다리는 동안 다른 경로로 sealed 가 된 seal,
   다른 실행이 먼저 끝낸 fork, 취소 요청 직전에 커밋된 작업입니다. 그래서 히스토그램의 `_count` 는 `done` 수 이하입니다. 첫 작업이
   끝나기 전에는 시리즈가 없습니다.

**마이그레이션** — 없음. 롤백 안전(이미지 `0.1.34` 로 되돌리면 1·2 가 이전으로 돌아갑니다 — 진행 끝 값이 다시 하나 모자라고 지표 둘이
없어집니다).
**설정 키** — 없음

## 0.3.28

image: `int2jieun/nexus-server:0.1.33` → `int2jieun/nexus-server:0.1.34`
digest: `sha256:b30bc93e754199b1a2997af02a438b2ca9c9bf7912b5dcdef1c0765c484fdcd7`

**동작 변경** — 다섯입니다. 1·2 는 seal 의 메모리, 3 은 기동 경고, 4 는 버전 작업 다시 시작, 5 는 CVAT keypoint 입니다.
1. **seal 의 메모리가 버전의 샘플 수와 무관해집니다.** 메인 manifest(샘플마다 에셋 참조를 적은 객체)를 한 벌로 만들지 않고, 한
   `REPEATABLE READ READ ONLY` 트랜잭션의 서버측 커서를 1,000 행씩 두 번 읽습니다 — 1 차는 해시만 계산해 객체 키를 정하고, 2 차는 같은
   스냅샷을 되감아 `Content-Length` 없는 chunked PUT 으로 흘려 올립니다. 샤드는 샘플 1,000 개씩 샘플과 annotation 을 읽습니다. 남는
   것은 고정 몫과 샘플 1,000 개 묶음·샤드 객체(샘플 `annotationShardSize` 개의 NDJSON) 몫입니다. 만드는 객체의 키·바이트·
   `manifest_hash` 는 이전과 같습니다(아래 여섯 버전에서 두 판의 객체 목록·해시와 메인 manifest 바이트가 모두 같았습니다).
   - 측정(발행 이미지 `0.1.33`·`0.1.34`, 리눅스 컨테이너 14 CPU, PostgreSQL 18.6, cas `0.1.35`, `maxConnections` 16, 샤드 10,000,
     `nexus_jemalloc_resident_bytes` 최고점, `0.1.34` 는 values 예시의 한도를 컨테이너에 걸고 잼): 샘플당 box 하나인 버전 30 만·60 만·
     150 만 샘플이 539 · 816 · 1,939 MiB 에서 44 · 53 · 53 MiB, 샘플 2 만에 keypoint 17 점 7 개가 814 → 269 MiB, 133 점 7 개(최대 샤드
     157 MiB)가 3,705 → 1,164 MiB(같은 버전을 네 번 재어 980 ~ 1,188 MiB), meta 가 샘플당 약 31 KB(최대 샤드 267 MiB)가 3,355 →
     1,472 MiB 였습니다. 소요는 150 만 샘플 31.4 → 24.4 초이고 나머지 경우는 이전의 0.7 ~ 1.3 배였습니다.
   - 같은 keypoint 133 점 버전을 샘플 5,000 개로 줄이면 샤드는 78.5 MiB 인데 resident 는 913 MiB 였습니다 — 샘플 1,000 개 묶음을
     디코드한 몫이 샤드 크기와 따로 남습니다. 그래서 메모리 어림식은 샤드 크기가 아니라 샘플 1,000 개 묶음 크기로 잡습니다(아래 **운영 조치**).
   - 버전 작업 진행의 seal `main_manifest` 단계가 자기 값을 갖습니다 — `progress_done` / `progress_total` 이 쓴 샘플 수 / 버전 샘플 수 × 2
     입니다(두 번 읽으므로 1 차가 끝나면 절반). 이전에는 앞 단계 값을 이어받았습니다. 같은 버전 재시도에서 이미 올라간 내용이면 2 차 없이
     끝까지 찹니다.
   - 메인 manifest 단계마다 로그 한 줄 `seal 메인 manifest` 가 남습니다(`pass1_ms`·`pass2_ms`·스냅샷이 열려 있던 `rr_open_ms`·`bytes`·
     `samples`·`head_skip`·`outcome`).
2. **seal 도중의 쓰기가 한 샤드 안에서 섞일 수 있습니다.** 샤드 하나의 샘플·annotation 을 묶음마다 다른 문장으로 읽기 때문입니다(이전에는
   샤드마다 한 문장이었습니다). seal 하는 버전에 쓰지 않는 것이 전제이고 서버가 막지 않는 것은 이전과 같습니다.
3. **기동 경고가 하나 더 납니다.** seal 은 메인 manifest 단계에서 커넥션 둘(잠금·스냅샷)을 쥔 채 객체 기록용 셋째를 꺼냅니다.
   `seal.maxConcurrent` 가 2 이상이고 `database.maxConnections` 가 그 3 배보다 작으면 seal 들이 셋째를 서로 기다리다 기록 시한(약 30 초)
   뒤 실패할 수 있어 기동 로그의 기존 커넥션 경고 줄에 그 문장이 붙습니다. 상한 1 이면 나지 않습니다.
4. **버전 작업의 시작 횟수 상한을 `seal.maxAttempts` 로 낮출 수 있습니다**(아래 **설정 키**). 끊긴 작업은 임대가 끝난 뒤 처음부터 다시
   시작하고, 시작이 상한에 이른 뒤 또 끊기면 `failed` 입니다. 기본은 3 이라 이전과 같습니다. 그때의 작업 `error` 문구가
   `시작 횟수 상한(3)을 넘었다 — 임대를 거듭 잃었다` 에서 `앞선 시작이 끝나지 않고 끊겼다(파드 종료 등 — 시작 3회, 상한 3회). 다시 돌지
   않는다` 로 바뀝니다.
5. **CVAT 세션의 keypoint `visibility` 규약을 0 안 보임(프레임 밖 포함)·1 가림·2 보임으로 바꿉니다.**
   - **내보낼 때**: 0 이하와 3 은 `outside`, 0 초과 1 이하는 `occluded`, 1 초과는 보임(플래그 둘 다 꺼짐)입니다. 1 과 2 사이 소수는
     가려지지 않은 점의 선명도로 보아 보임으로 보냅니다. `visibility` 가 없는 점은 이전처럼 보임으로 보냅니다. 이전에는 1 이 보임, 2 가
     가림이었습니다.
   - **가져올 때**: CVAT 에서 플래그를 바꾸지 않은 점은 원본 값을 그대로 둡니다. 이전에는 원본을 정수로 바꿔 비교해, 1.8 같은 소수가
     든 skeleton 은 손대지 않아도 「가져오기」 한 번에 값이 1 로 바뀌었습니다. 플래그를 바꾼 점과 새로 그린 점은 `outside` 면 0,
     `occluded` 면 1, 둘 다 꺼져 있으면 2 로 적습니다(이전에는 0·2·1). 원본에 `visibility` 가 없고 모든 점이 보임으로 돌아오면 이전처럼
     필드를 만들지 않습니다.
   - **스키마 선언**: `GET /schema` 가 주는 GT 스키마에서 `keypoint_2d`·`keypoint_3d` 의 `visibility` 가 `list<int>` 에서
     `list<float>` 로, enum `visibility` 가 `0 invisible / 1 visible / 2 occluded / 3 truncated` 에서
     `0 invisible / 1 occluded / 2 visible / 3 truncated` 로 바뀝니다. 서버는 적재·저장 때 `visibility` 값을 검사하지 않으므로 그 동작은
     이전과 같습니다.

**설정 키** — `seal.maxAttempts`(기본 `""` = 이미지 기본 3, 환경 변수 `NEXUS__SEAL__MAX_ATTEMPTS`). `1`~`3` 만 받고 그 밖(`0` 포함)이면
기동이 실패합니다. 올릴 수는 없습니다. 레플리카 1 에서 메모리가 모자라 같은 작업이 파드를 거듭 죽일 때 `1` 로 둡니다 — `1` 이면 파드
교체·노드 장애로 끊긴 작업도 다시 돌지 않으므로 다시 요청해야 합니다. 종료 신호·잠금 실패로 줄에 돌린 작업은 세지 않습니다.

**호환성** — 메인 manifest 는 `Content-Length` 없는 chunked PUT 입니다(cas `0.1.12`·`0.1.15`·`0.1.35` 가 150 만 샘플 manifest
820 MB 를, `0.1.4`·`0.1.8`·`0.1.16` 이 10.8 MB 를 바이트 그대로 받는 것을 확인했습니다 — cas 판 조건은 없습니다). nexus 와 cas 사이에 프록시가 있으면 chunked 요청 본문을 받아야 하고, 요청 본문을 모아
두었다 보내는 프록시면 응답을 기다리는 시간이 그만큼 깁니다(nginx `proxy_request_buffering on` 에서 150 만 샘플 2 차 패스 4.8 → 8.5 초,
서버는 본문을 다 보낸 뒤 `300 초 + 1 초/MiB` 까지 기다립니다).

**호환성** — **DB 역할의 `idle_in_transaction_session_timeout` 은 5 분 이상이거나 `0` 이어야 합니다.** 메인 manifest 의 스냅샷 커넥션은
`FETCH` 사이·객체 기록·cas 확인 동안 `idle in transaction` 이고, 끊기면 그 seal 이 실패합니다(잠금 커넥션은 이전처럼 끊겨도 seal 이 끝까지
갑니다). 스냅샷 트랜잭션의 문장에는 서버가 `statement_timeout` 300 초를 겁니다.

**호환성** — 저장된 `visibility` 값은 바꾸지 않습니다. 이전 규약(1 보임·2 가림)으로 적힌 값 — 이전 판의 CVAT 「가져오기」가 새로 그리거나
플래그를 바꾼 점에 적은 값 — 은 그대로 남아 새 규약으로 읽히므로, 그 점은 다음 세션에서 보임과 가림이 뒤바뀌어 보입니다.

**주의** — 메인 manifest 단계 동안 스냅샷 트랜잭션이 `samples`·`dataset_version_samples`·`sample_assets` 에 AccessShareLock 을 쥐고 DB
전체의 vacuum 지평선을 붙듭니다. 그 시간은 두 번 읽기 + cas 로 보내는 시간입니다(위 측정의 150 만 샘플 12.8 초, cas 가 느리면 그만큼
깁니다). 그동안 `deleted-sample-index --apply` 는 기다리고, 이 표를 바꾸는 마이그레이션이 든 판으로 올리면 기동이 그 seal 단계가 끝날
때까지 늦습니다.

**운영 조치** — 메모리 한도를 다시 정합니다. values `resources` 주석의 어림식이 버전의 샘플 수(`N × A × 3 KiB + 512 MiB`)에서 샘플
1,000 개 묶음의 annotation·meta 크기 B(`(64 MiB + 80 × B) × seal.maxConcurrent + 512 MiB`)로 바뀌었습니다. B 의 어림 질의는 README
「seal 의 DB·cas 조건」입니다. 이 식은 위 측정 전부와 샘플 수를 줄인 버전·샤드 크기 1,000·동시 seal 2 개(한도 3,152 MiB 에서 최고
1,726 MiB)를 덮고, 적재 4·조회 2 를 동시에 건 채 keypoint 133 점 버전을 한도 2 GiB 에서 seal 해도 최고 1,233 MiB 였습니다. 이전 식은
가벼운 annotation 에는 넉넉했고(150 만 샘플·에셋 1.5 개에서 6.9 GiB, `0.1.33` 측정 1.9 GiB), 무거운 annotation 에는 모자랐습니다
(keypoint 133 점 2 만 샘플에서 0.6 GiB, `0.1.33` 측정 3.6 GiB).

**운영 조치** — 이 판으로 올리기 전에 keypoint 가 든 CVAT 세션을 닫습니다. 이전 판이 연 세션은 이전 규약으로 내보낸 것이라, 이 판에서
가져오면 플래그를 바꾸지 않은 점도 바뀐 것으로 판정해 `visibility` 1 과 2 를 서로 바꿔 적습니다(`[0, 1, 1.8, 2, 3]` 이 `[0, 2, 1.8, 1, 3]`).
- 작업자가 손대지 않은 세션은 가져오지 않고 닫습니다(`close`, 바뀐 것이 없으면 `force` 없이 닫힙니다). 이전 판의 「가져오기」는 손대지
  않은 skeleton 의 소수 값도 정수로 바꾸기 때문입니다(`1.8` → `1`, 새 규약에서는 가림).
- 편집이 있는 세션은 이전 판에서 가져온 뒤 닫습니다. 그 세션의 소수 값은 위처럼 정수가 되고, 플래그를 바꾼 점은 이전 규약 값으로
  적힙니다(위 **호환성**).

**마이그레이션** — 없음. 롤백 안전(`0.1.33` 으로 되돌리면 1~5 가 이전으로 돌아가고, `seal.maxAttempts` 를 렌더한 값은 이전 이미지가
무시합니다). 단 이 판의 CVAT 「가져오기」가 새 규약으로 적은 `visibility` 는 그대로 남아 이전 판에서는 보임과 가림이 뒤바뀌어 읽히고, 이 판이 연
세션을 이전 판에서 가져오면 `[0, 1, 1.8, 2, 3]` 이 `[0, 2, 1, 1, 3]` 이 되므로, 되돌리기 전에도 keypoint 가 든 세션을 이 판에서 가져온 뒤
닫습니다(손대지 않은 세션은 이 판에서 가져와도 값이 바뀌지 않습니다).

## 0.3.27

image: `int2jieun/nexus-server:0.1.32` → `int2jieun/nexus-server:0.1.33`
digest: `sha256:eaee25ac1328eb5b836395803be1bd5f83138bafb87412abee0cfb7b1a3d5c33`

**동작 변경** — 열하나입니다. 1 은 새 서브커맨드이고, 2 는 서버 기동 로그, 3 은 `compact-instances`, 4·5 는 요청 처리, 6~11 은 seal·새 버전
만들기의 작업 줄입니다.
1. **`nexus-server deleted-sample-index` 를 더합니다.** 포함 인덱스 `idx_samples_id_deleted ON samples (sample_id) INCLUDE (is_deleted)` 를
   점검하고(기본) `--apply` 로 `CREATE INDEX CONCURRENTLY` 해 만듭니다. 개수·목록 경로(facet 개수, explorer 개수와 일괄 쓰기의 `confirm` 비교,
   subset 해소, 버전 샘플 수, seal 의 샘플 수 기록, dataset·버전 통계)가 샘플마다 `is_deleted` 를 보려고 `samples` 힙을 읽던 몫을, 인덱스가
   있으면 플래너가 인덱스만 읽어 판정합니다. **서버의 질의는 바뀌지 않습니다** — 인덱스가 생긴 순간부터 쓰이고 파드를 다시 띄우지 않아도
   되며, 인덱스가 없으면 이전과 같습니다(결과는 어느 쪽이든 같습니다). 효과는 `samples` 의 all-visible 비율에 따라 달라집니다. 샘플
   200 만 행 합성 데이터(PostgreSQL 18.6, 대상 sealed 버전 샘플 20 만을 다른 dataset 의 샘플 사이에 섞은 배치)에서 서버 요청 시간이
   facet 개수(`exact=true`) 약 1.1 → 0.6 초, explorer 개수(`exact=true`) 약 1.1 → 0.4 초였고, 행 5 % 를 고친 뒤 vacuum 전에는 0.75 초 ·
   0.6 초였습니다. 쓰는 법·조건·종료 코드·Job 예시는 README 「샘플 삭제 확인 인덱스(deleted-sample-index)」입니다.
2. **서버가 기동 때 `삭제 확인 인덱스 상태 state="absent" index="idx_samples_id_deleted"` 모양의 한 줄을 남깁니다**(`state` 는
   `absent`·`valid`·`invalid`·`building`·`mismatched`, 값에 따옴표가 붙습니다). 상태를 읽지 못하면 경고 한 줄을 남기고 그대로 뜹니다.
3. **`compact-instances` dry-run 이 다시 읽은 배치의 진행 줄 `tx_ms` 가 성공한 시도의 읽기·판정만 잽니다.** 이전에는 쉼·재접속·복제본
   재생 대기까지 들어가 몇 분이 찍힐 수 있었습니다. 대신 진행 줄에 `retried`(그 배치를 다시 읽었는지)가 더해지고, 다시 읽은 배치 다음의
   배치 크기는 이전처럼 절반으로 줄어듭니다. `--help` 의 사용법 줄에 `--undo-segment-mb` 가 빠져 있던 것을 넣었습니다.
4. **새 버전 만들기(`POST /datasets/{id}/versions` 의 `fork_from`, 전량·`sample_ids`)·버전 비교(`GET …/diff`)·샘플 가져오기
   (`POST …/samples/import`)가 annotation 을 샘플 묶음마다 읽습니다.** 이전에는 원본 버전의 버전 전용 annotation(비교는 두 버전어치,
   가져오기는 요청한 샘플 전부)을 구성요소까지 한 번에 서버 메모리로 읽어, 메모리가 버전 크기를 따라갔습니다. 새 버전 만들기의 묶음은
   버전 전용 행과 표식을 합쳐 4,000 개(샘플은 자르지 않음)이고 — **정정(2026-10-28): 발행 때 「버전 전용 행 4,000 개」로 적어 표식을
   빠뜨렸습니다** — 묶음 하나의 크기는 행당 구성요소의 JSON 값 수를 따릅니다. 원본이 바뀌지 않으면 결과와
   응답은 같습니다(복제하는 동안 원본에 쓴 것은 묶음마다 다른 문장으로 읽어 샘플마다 들거나 빠질 수 있습니다).
   합성 데이터(PostgreSQL 18.6, 버전 전용 행 103,680 개)에서 새 버전 만들기 한 번의 `nexus_jemalloc_allocated_bytes` 최고점이 584 MiB
   (점 17 개 구성요소) · 2,788 MiB(점 133 개)에서 31.6 MiB · 132 MiB 가 됐고, 원본을 열 배(103.7 만 행)로 해도 38.2 MiB 였습니다.
   고치기 전 값은 이미지 `0.1.31`(복제 코드는 `0.1.32` 와 같음)로 쟀고, 고친 판의 `_resident_bytes` 최고점은 214 · 540 · 252 MiB 입니다.
5. **샘플 가져오기의 `sample_ids` 는 중복을 뺀 뒤 10,000 개까지입니다.** 넘으면 `400` 입니다. 더 많이 옮기려면 clone job 을 씁니다(clone
   job 은 256 개씩 나눠 가져오므로 해당하지 않습니다).

6. **seal 과 새 버전 만들기(`fork_from`)가 버전 작업 줄을 지납니다.** 대상은 `POST /datasets/{id}/versions/{v}/seal`,
   `fork_from` 이 있는 `POST /datasets/{id}/versions`, 저장된 필터의 `POST /subsets/{id}/version` 입니다(빈 버전 만들기와 clone job 은
   그대로입니다).
   - 줄이 비었고 그 파드에 자리(`seal.maxConcurrent`)가 있으면 이전과 같습니다 — 끝까지 돌고 seal 은 `200` + sealed 버전, 새 버전
     만들기는 `201` + draft 버전입니다.
   - 아니면 **`202`** + 본문 `{"job": {...}, "version": {...}}` + `Location: /api/v1/version-jobs/{job_id}` 입니다(`job.queue_position` 은
     1 부터). 같은 버전에 대기·실행 중인 작업이 이미 있으면 새로 넣지 않고 그 작업을 `202` 로 돌려줍니다. 이미 sealed 인 버전의 seal 은
     이전처럼 `409` `already_sealed` 입니다.
   - 줄은 DB 하나에 하나이고(요청 순서) 각 파드가 자리가 날 때와 5 초마다 맨 앞을 집어 돌립니다. 도는 작업은 120 초 임대를 30 초마다
     늘리고, 파드가 죽어 임대가 끝나면 다른 파드가 처음부터 다시 돌립니다(시작이 세 번을 넘으면 `failed`).
   - 같은 버전의 앞선 실행이 아직 잠금을 쥐고 있어 시작하지 못한 작업은 줄로 돌아가고 그 파드는 15 초 동안 그 작업을 건너뜁니다.
     15 초 뒤 다시 집었을 때도 앞선 실행이 잠금을 쥐고 있으면 또 줄로 돌아가며, 앞선 실행이 끝나 그 작업을 끝냄으로 바꿀 때까지
     되풀이합니다. **그동안은 줄이 비지 않으므로 새 요청은 자리가 있어도 `202` 입니다**(앞선 실행이 끝날 때까지).
   - 대기 중인 seal 의 대상은 draft 그대로라 그 사이의 적재·수정도 seal 에 들어갑니다. 대기 중인 새 버전 만들기도 원본을 실행할 때
     읽습니다.
   - 서버가 종료 신호를 받으면 더 집지 않고, 신호를 받은 즉시와 요청을 다 비운 뒤 그 파드가 돌리던 작업을 시작 횟수에 세지 않고
     줄로 돌립니다 — 다른 파드나 다음 기동이 이어 돌립니다.
7. **버전 상태 `preparing`·`failed` 를 더합니다.** `preparing` 은 새 버전 만들기가 대기·실행 중인 버전, `failed` 는 그것이 실패했거나
   취소된 버전입니다(링크·annotation 은 남지 않습니다). 둘 다 목록·조회에 보이고, 적재·링크·링크 해제·annotation·meta·에셋 붙이기·
   seal·fork 원본·clone job 원본·CVAT 세션·샘플 가져오기 대상과 원본은 **`409`(`code: version_preparing`)** 입니다. 실패 사유는
   버전 응답의 `job.error` 이고 응답 본문과 같은 문구입니다(DB·내부 오류는 `database error`·`internal error` — 원문은 서버 로그에만). CAS 오류는 응답 본문과 달리 `cas error` 만 적습니다.
   `failed` 버전은 지울 수 있습니다. 대기·실행 중인 작업이 있는 `preparing` 버전과 그런 버전이 든 dataset 은 지우지 않습니다(`409`
   `version_preparing` — 작업을 먼저 취소합니다). 복제가 도는 중이어도 끝나기를 기다리지 않고 바로 `409` 이고, `preparing` 버전의
   설명 수정(`PATCH /datasets/{id}/versions/{v}`)도 같은 `409` 입니다. 새 버전 만들기의 요청 검증(이름·키 충돌 `409`, 원본 `404`, 빈·원본에 없는 `sample_ids`
   `400`)은 버전을 만들기 전에 끝나 거절이면 아무것도 남지 않습니다.
8. **경로 셋을 더합니다.** `GET /api/v1/version-jobs`(목록 — `state`·`since`(끝난 작업에만, 기본 24 시간)·`cursor`·`limit`(1~1000,
   기본 100), 최근 요청 먼저)와 `GET /api/v1/version-jobs/{job_id}`(로그인한 사용자면 viewer 도 봅니다), `POST
   /api/v1/version-jobs/{job_id}/cancel`(`editor` 이상, 로봇은 `403`)입니다. 항목은 데이터셋·버전 이름과 id, 종류(`seal`·`fork`), 상태
   (`queued`·`running`·`done`·`failed`·`cancelled`), 대기 순번, 요청한 사람의 이메일(요청한 본인과 관리자에게만), 요청·시작·끝 시각,
   파드, 단계와 `progress_done`/`progress_total`, 오류, 취소 요청 여부입니다. 끝난 작업은 7 일 뒤 지워집니다. 단계는 README 「버전 작업
   줄」의 표에 있습니다 — seal 의 `shards` 는 올린 샤드 수 / 샤드 수, 새 버전 만들기의 `copy` 는 annotation 을 복제한 샘플 수 / 복제할
   샘플 수(원본 버전에 버전 전용 annotation 이 있는 샘플)입니다.
   - 취소: 대기 작업은 요청한 사람 또는 관리자가 취소하고 그 자리에서 `cancelled` 입니다(새 버전 만들기면 버전이 `failed`). 실행 중
     작업은 관리자만 취소하고, 같은 파드면 곧바로, 다른 파드면 30 초 안에 멈춥니다. 다만 그때 DB 문장 하나를 실행 중이면 그 문장이
     끝난 뒤에 멈춥니다 — 새 버전 만들기의 `link` 단계는 원본의 링크 전체를 문장 하나로 옮겨, 큰 버전이면 그 시간만큼 늦습니다.
     멈춘 seal 은 버전이 draft 로 남고 이미 올린 스냅샷 객체를 지웁니다. 멈추기 직전에 끝났으면 작업은 `done` 입니다. 응답은 `202` + 작업이고, 끝난 작업은 `409`(`code:
     job_not_cancellable`)입니다.
   - 버전 응답(조회·목록·설명 수정·`202` 본문)에 그 버전의 작업 `job`(`job_id`·`kind`·`state`·`queue_position`·`requested_at`·`error`)이 붙습니다 —
     draft·`preparing` 버전은 대기·실행 중인 작업이 있을 때만, `failed` 버전은 마지막 작업입니다. 없으면 키가 빠집니다.
     `requested_at` 은 진행 목록의 같은 필드와 같은 값입니다.
9. **seal 의 `429` 가 없어집니다.** `seal_busy` 는 더 나가지 않고(자리가 없으면 `202` 대기), 같은 버전 seal 진행 중도 `202` + 그
   작업입니다. `seal_in_progress` 는 잠금을 못 잡은 뒤 작업을 다시 찾지 못한 드문 경합에서만 남습니다. 새 오류 code 는
   `version_preparing`(409)·`job_not_cancellable`(409)·`job_cancelled`(409) 셋입니다. 바로 돌던 작업이 관리자 취소로 멈추면 그 요청은
   `409`(`code: job_cancelled`, `작업이 취소되었습니다`)입니다. seal 의 본문 검증이 버전 조회·sealed 판정 뒤로 옮겨, 없는 버전이나
   sealed 버전에 틀린 본문을 보내면 이전의 `400` 대신 `404`·`409`(`already_sealed`)입니다.
10. **버전 응답의 `seal_in_progress`·`seal_started_at` 의 판정이 DB 잠금(`pg_locks`)에서 작업 행으로 바뀝니다.** 실행 중인 seal 작업이
    있으면 진행 중이고 시각은 그 작업의 시작입니다. 그래서 seal 을 돌리던 파드가 죽으면 임대가 끝날 때까지 **최대 약 2 분** 진행 중으로
    보이다가 줄로 돌아갑니다. 섞여 도는 동안 이전 이미지 파드가 돌리는 seal 은 진행 중으로 보이지 않습니다. 대기 중인 seal 은
    `seal_in_progress` 없이 `job`(`state: queued`)으로 보입니다.
11. **`seal.maxConcurrent` 는 seal 과 새 버전 만들기가 함께 쓰는 파드당 자리입니다.** 넘친 요청은 `429` 가 아니라 `202` 로 줄에 섭니다.
    seal 하나는 끝까지 커넥션 둘(잠금 1 + 작업 1), 새 버전 만들기 하나는 하나를 쥐고(임대 갱신·진행 기록으로 잠깐 둘을 더 꺼내고 파드
    일꾼이 하나를 씁니다) 그 몫은 고정 예약 4 에서 나옵니다. 기동 경고는 작업마다 둘로 세어 이제 `2` 부터 납니다(이전 `3` 부터). 지표 여섯을 더합니다 — `nexus_version_jobs_queued`(줄에 선 작업 수, DB 전체
    값이라 파드마다 같고 조회가 실패하면 직전 값), `nexus_version_jobs_total{kind,result}`(`result` = `done`·`failed`·`cancelled`, 여섯 다 0
    부터), `nexus_version_job_wait_seconds{kind}`(요청부터 시작까지), `nexus_version_job_duration_seconds{kind,result}`(시작부터 끝까지, 구간은
    seal 소요와 같습니다), 그 파드에서 도는 작업마다 `nexus_version_job_stage{kind,dataset_version_id,stage}`(값 `1`)와
    `nexus_version_job_progress_ratio{kind,dataset_version_id}`(끝낸 수 ÷ 전체 수, 0~1 — 전체 수가 없거나 0 이면 없습니다)입니다. 뒤의
    둘은 끝난 작업과 지난 단계의 시리즈가 다음 스크레이프에 남지 않고, 시리즈 수는 파드마다 대략 `seal.maxConcurrent` × 2 입니다(seal 이 자리를
    놓은 뒤 잔여 정리를 마칠 때까지는 그 seal 의 시리즈가 남아, 그동안 다음 작업이 돌면 잠깐 하나 더 나옵니다).
    `nexus_seal_permits_total − _available` 은 그 파드에서 도는 seal·새 버전 만들기 수입니다. 대기했다 일꾼이
    돌린 seal 도 `nexus_seal_total`·`nexus_seal_duration_seconds` 에 셉니다.

**문서 정정** — 둘입니다.
1. values 의 리소스 주석 「메모리 한도를 정하는 것은 seal 이다 — 적재·조회·CVAT 은 전부 요청 단위」는 `0.1.32` 까지 틀렸습니다. 동작 변경
   4 의 세 경로가 버전(가져오기는 요청)의 annotation 을 한 번에 읽었습니다. 그 판에서 새 버전 만들기 한 번의 최고점은 원본 버전의 버전
   전용 행 수와 구성요소의 JSON 값 수를 따랐고, 합성 데이터 세 모양에서 `70 B × JSON 값 수 + 2 KB × 행 수` 가 실측의 1.07 ~ 1.41 배였습니다
   (구성요소 텍스트 길이 대비 배수는 정수 좌표 데이터까지 넣으면 4.3 ~ 15 배로 벌어져 어림에 쓰지 않습니다). 이 판에서는 주석이 맞습니다.
2. README 「annotation 버전 행 정리」의 WAL 단가 「지운 행당 약 745 B」는 그 측정의 데이터에서만 맞는 값이었습니다. WAL 의 대부분은
   지운 행이 있던 힙 페이지의 전체 페이지 기록이라 지운 행 수가 아니라 지울 행이 든 페이지 수를 따릅니다. PostgreSQL 18.6 에서 지운 행
   30 만 ~ 62.5 만으로 재면 지울 행끼리 페이지를 채웠을 때 행 크기의 1.08 ~ 1.29 배, 남는 행과 반씩 섞였을 때 2.22 배였습니다. 단가를 행
   크기와 배치 기준으로 바꾸고 평균 행 크기와 섞인 정도를 보는 질의를 더했습니다. 샘플당 지운 행이 12 에서 25 로 늘면 WAL 도 두 배였습니다.
   실행 중 체크포인트가 끼면 data checksums 나 `wal_log_hints` 가 켜진 DB 에서 약 33 % 늘었고, 둘 다 꺼진 DB 에서는 늘지 않았습니다.

**마이그레이션** — `038`(새 표 `version_jobs`·`version_job_samples`). 기존 표에 열을 더하지 않고 백필도 없으며,
`dataset_versions.status` 는 제약 없는 글이라 `preparing`·`failed` 는 값만 더합니다. 1 의 인덱스는 마이그레이션이 아니라
운영자가 고른 시각에 서브커맨드로 만듭니다(표 전체를 두 번 읽어 기동 확인 예산 안에 끝난다는 보장이 없습니다).
- **영향받는 테이블** — 새로 만드는 둘. 외래 키 때문에 `datasets`·`dataset_versions`·`users` 에 `ShareRowExclusiveLock` 을 잠깐 잡고
  `lock_timeout` 3 초로 끊습니다 — 그 표에 3 초 넘게 쓰는 트랜잭션이 있으면 마이그레이션이 실패하고 파드가 다시 뜨며 다음 기동이 다시
  시도합니다.
- **예상 소요시간** — 빈 표를 만드는 것이라 행 수와 무관하게 짧습니다.
- **롤백** — 이 버전은 마이그레이션 038 을 추가하며, 이미지 `0.1.32` 이하로 롤백할 수 없습니다(롤백 가능한 하한은 `0.1.33`). 되돌리려면
  README 「되돌리기 · 038 이 적용된 DB」대로 대기·실행 중인 작업과 `preparing`·`failed` 버전이 없을 때 두 표를 지우고
  `_sqlx_migrations` 의 038 행을 지웁니다. 작업 행(진행 목록·실패 사유)은 함께 사라집니다.

**설정 키** — 없음. `seal.maxConcurrent` 는 그대로이고 뜻이 넓어졌습니다(동작 변경 11).

**운영 조치** — 인덱스를 만들지 않아도 됩니다(만들지 않으면 이전과 같습니다). 만들 때는 README 의 순서대로 점검 → `--apply` 입니다.
**만드는 동안 그 DB 전체에서 vacuum 이 dead tuple 을 치우지 못하므로 `compact-instances --apply` 와 겹쳐 돌리지 않습니다.** 큰 표는
`samples` 의 표 단위 autovacuum 문턱을 낮춰 all-visible 비율을 높게 두는 것을 함께 검토합니다.

**운영 조치** — **SDK 를 `0.1.26` 으로 함께 올립니다.** `0.1.25` 이하는 `202` 를 끝난 결과로 받습니다 — `seal()` 은 `202` 본문(`{"job",
"version"}`)을 sealed 결과처럼 돌려주고, `fork_from` 으로 새 버전을 만드는 호출은 준비 중인 버전의 핸들을 돌려줘 그 핸들의 쓰기가 `409`
`version_preparing` 이 됩니다. 이 결함은 서버가 `202` 를 줄 때(자리가 찼거나, 줄에 앞선 작업이 있거나, 같은 버전의 작업이 이미 있을 때)
드러납니다 — 앞선 작업이 다른 파드의 것이어도, 그 파드에 자리가 비어 있어도 그렇습니다. `0.1.26` 은 `202` 면 작업이 끝날 때까지 기다립니다. 웹 화면이 seal·
새 버전 만들기를 부르면 `202` 본문과 `preparing` 상태를 처리하는지 확인합니다.

**운영 조치** — **이 판의 교체는 `strategy.type=Recreate` 입니다**(`0.3.23` 때와 같은 절차, 차트 기본 `RollingUpdate` 는 그대로입니다).
이전 이미지 파드는 `preparing` 을 몰라 준비 중인 버전에 적재·annotation 쓰기·seal 을 받습니다. 되돌릴 때도 Recreate 로 하고, 대기·실행
중인 작업을 취소하고 `preparing`·`failed` 버전을 지운 뒤 038 을 걷습니다. 커넥션 경고가 `seal.maxConcurrent: 2` 에서도 납니다(동작
변경 11) — 값을 바꾸지 않아도 되지만 경고의 뜻은 그 항목입니다.

**호환성** — 롤백 불가(위 **마이그레이션** 의 038). 038 을 걷고 이미지 `0.1.32` 로 되돌리면 1 에서 만든 인덱스는 남고 이전 판의
플래너도 그대로 씁니다(지우려면 `DROP INDEX CONCURRENTLY idx_samples_id_deleted`). 되돌리면 2·3 이 이전으로 돌아가고, 4 를 되돌리면
메모리가 다시 버전 크기를 따라가며, 6~11 이 없어져 seal 이 다시 `429` 를 냅니다. SDK `0.1.26` 은 `0.1.32` 이하 서버에서 이전 동작
(`429` 를 `wait` 까지 다시 보냄)입니다.

## 0.3.26

image: `int2jieun/nexus-server:0.1.31` → `int2jieun/nexus-server:0.1.32`
digest: `sha256:ed8c2749ffd884d4573fb7d41c83e493bd7d4bdf0330e6604be1e562fddc050a`

**동작 변경** — 여섯입니다. 1~5 는 `compact-instances` 이고, 6 은 서버의 confidence 히스토그램입니다.
1. **공유 행을 지우는 단계를 끌 수 있습니다.** `--no-move` 는 읽는 버전이 하나인 샘플의 옮기기(그 샘플의 공유 행 지우기 포함)를,
   `--keep-shared` 는 옮기기와 읽히지 않는 공유 행 지우기를 모두 끕니다 — `--keep-shared` 로 돌리면 공유 행(적재 때 annotation — 버전이 하나뿐일 때의
   annotation 쓰기로 고쳐졌을 수 있다)을 하나도 지우지 않고, 공유 행과 같은 복사본과 아무 버전도 읽지 않는 버전 행만 지웁니다(뒤의 것은 영구 삭제라 undo 에 내용 전체를 남깁니다).
   끈 단계는 나중에 기본값으로 다시 돌리면 처리됩니다. 결과 JSON 에 `shared_rows_deleted_by_move`·`shared_rows_deleted_unread`(합이
   `shared_rows_deleted`)와 `steps_disabled` 가 더해집니다.
2. **`--exclude-dataset <id>`(여러 번)로 `--all` 에서 dataset 을 뺍니다.** 없는 id 이거나 `--resume` 의 dataset 이 들어 있거나 `--dataset` 과
   함께 주면 시작하지 않습니다(종료 코드 1). 결과 JSON 에 `excluded_datasets` 가 더해집니다.
3. **dry-run 이 복제 충돌·연결 끊김을 다시 시도합니다.** SQLSTATE 40001 과 연결 끊김이면 다시 접속해 같은 배치를 시도마다 절반씩 줄인
   묶음(1/2·1/4·1/8)으로 나눠 세 번까지 다시 읽고, 그래도 실패하면 `aborted.reason` 이 `replica_conflict`·`connection_lost` 입니다(이전에는
   둘 다 `sql_error`). 후보 목록 훑기와 실행 중의 마이그레이션 대조도 같은 횟수로 다시 읽습니다(묶음은 나누지 않습니다). 다시 읽기 전에,
   복제본이면 받은 WAL 을 모두 재생할 때까지 최대 5 분 기다립니다(못 따라잡거나 재생 위치를 가릴 수 없으면 그대로 다시 읽습니다). 쉬거나
   기다리는 동안 SIGTERM 을 받으면 종료 코드 4 로 멈추고 `resume_at` 을 냅니다. dry-run 은 배치의 상태를 읽은 뒤 트랜잭션을 닫고 판정합니다.
   다시 시도한 배치의 진행 줄 `tx_ms` 에는 쉼·재접속·기다린 시간까지 들어가, 그 값이 1 초를 넘으면 그다음 배치 크기가 절반으로 줄어듭니다
   (빠른 배치가 이어지면 다시 늘어납니다). `--apply` 는 다시 시도하지 않습니다.
4. **undo 기록 형식이 바뀝니다.** 배치마다 파일 둘(`<run>-<배치>.ndjson.gz`·`.committed`)이던 것을, 실행마다 기록 파일
   (`<run>-<세그먼트>.ndjson.gz`, 배치마다 gzip 멤버 하나를 이어 씀, `--undo-segment-mb` 기본 256 MiB 마다 새 파일)과 색인
   `<run>.index.ndjson`(배치마다 위치 줄과 커밋 줄)으로
   씁니다. 기록 파일에는 롤백된 시도의 멤버도 남으므로 복구는 색인에서 배치마다 마지막 위치 줄만 고르고 커밋 여부를 가립니다 — 순서는
   README 「annotation 버전 행 정리(compact-instances)」의 「undo 기록」입니다. 이 도구는 undo 기록을 읽지 않으므로 이전 형식 디렉터리가
   있어도 실행에 영향은 없고, 실행마다 새 `run_id` 로 씁니다.
5. **`samples_scanned` 가 후보 없는 샘플도 셉니다.** `0.1.31` 까지는 후보(버전 행·표식이 있는 샘플)가 하나도 없는 훑기 페이지(그런
   dataset 포함)를 세지 않아 실제보다 작았습니다. 판정·지운 행 수·`resume_at` 은 이전에도 맞았습니다. 진행 줄에 배치에서 읽은 annotation 원문
   바이트 `components_bytes` 가 더해집니다.
6. **`<group>.confidence` 히스토그램이 버전의 샘플마다 annotation 을 읽습니다.** 그룹 키 조건과 confidence 조건을 표 전체의
   인덱스 둘로 겹쳐 읽는 계획을 문장 모양으로 막았습니다 — 그 계획은 겹치는 행이 없어도 두 조건이 걸친 페이지를 모두 다시
   확인해, 표가 크면 빈 히스토그램에 수십 초가 걸렸습니다. 결과는 같습니다. 비용은 표 크기가 아니라 그 버전이 읽는 행 수에
   비례하므로, 샘플당 annotation 이 많은 버전에서는 이전보다 느릴 수 있습니다.

**호환성** — `compact-instances` 는 서버를 `0.1.32` 로 올리지 않고 `0.1.30`·`0.1.31` 에 둔 채 이 이미지로 돌려도 됩니다(Job 의 이미지를
따로 지정합니다). 세 판은 마이그레이션이 같아 도구의 시작 대조를 통과하고, 정리 결과에 관계하는 서버 동작(annotation 쓰기·fork)도
같습니다. README 「annotation 버전 행 정리(compact-instances)」의 「조건.」 가운데 「서버를 이 이미지로 올린 뒤에」는 이 세 판 사이에서는
서버가 `0.1.30` 이상이면 충족됩니다.

**마이그레이션** — 없음. 롤백 안전 — 이미지 `0.1.31` 로 되돌리면 동작 변경 1~6 이 이전으로 돌아갑니다(새 인자를 준 Job 은 `모르는
인자` 로 종료 코드 1).

**설정 키** — 없음

## 0.3.25

image: `int2jieun/nexus-server:0.1.30` → `int2jieun/nexus-server:0.1.31`
digest: `sha256:00d9860f93a4ff8a8772be8db69ddf69c45001722d89d7905a1417341714a96c`

**운영 조치** — 교체 뒤, 이전 서버에서 지운 버전이 남긴 스냅샷을 정리하려면 README 「스냅샷 잔여 점검(reconcile-snapshots)」의
「정리」 순서대로 합니다: dry-run → `delete_targets`·`bucket` 확인 → `reconcile-snapshots --apply --confirm <delete_targets> --bucket <bucket>`.
그 manifest 버킷을 다른 nexus 가 함께 쓰지 않을 때만 합니다. 실행하는 cas 키에는 `annotations/`·`manifests/` 의 `ListObjects`(정리가 끝날 때까지
잠시 허용했다가 회수합니다)와 `DeleteObject` 가 있어야 하고, 별도 키(`NEXUS_RECONCILE_CAS_*`)를 쓰면 `annotations/` 의 `GetObject`
도 있어야 합니다. 정리는 선택입니다.

**동작 변경** — 셋입니다.
1. **버전을 지우면 그 버전의 seal 스냅샷(샤드·shard manifest·메인 manifest)을 `delete_cas` 와 무관하게 늘 지웁니다.** 이전에는
   sealed 스냅샷을 `delete_cas=true` 일 때만 지웠습니다(끝나지 않은 seal 의 잔여는 이전에도 늘 지웠습니다). 스냅샷은 seal 이 만든 파생물이라 버전과 함께 지우고, `delete_cas` 는 사용자가 올린 샘플
   에셋(이미지·썸네일)만 정합니다 — 스냅샷을 가리키는 기록이 버전과 함께 사라져 nexus 로는 다시 읽을 길이 없고, 남겨 두면 누수와
   구분되지 않습니다. dataset 통째 삭제도 같습니다. 0.1.23 이하가 seal 한 버전은 그 버전의 이름 기반 manifest 둘만 지우고 여러 버전이
   공유하는 샤드는 남기며, 같은 dataset 의 다른 살아 있는 옛 형식 sealed 버전이 같은 이름 기반 키를 쓰면 그 키도 남깁니다(이전에는 `delete_cas=true` 일 때 그 키까지
   지워, 남은 버전의 스냅샷 읽기가 404 가 될 수 있었습니다). 2026-07-22 이전에
   seal 한 버전의 메인 manifest 는 이 규칙으로 지워지지 않습니다.
   - **잃는 것:** `GET .../manifest` 의 CAS 위치를 따로 적어 두고 cas 에서 직접 읽던 외부 기록은 그 버전을 지우면 더 이상 읽히지
     않습니다. 재현이 필요한 버전은 지우지 않습니다.
2. **`reconcile-snapshots --apply --confirm <n> --bucket <이름>` 이 스냅샷 잔여를 지웁니다.** 대상은 `scoped_untracked`,
   `legacy_shard_unreferenced`(`reference_set_complete` 가 `true` 일 때만), `legacy_manifest_unreferenced`(키의 dataset 자리가 이 DB 의
   dataset 이름과 같으면 남기고 그 수를 `legacy_manifest_name_like` 로 보고)입니다. dry-run 결과에 `mode`·`delete_targets`(지울 수)·
   `legacy_manifest_name_like`·`exit_code` 가 더해집니다(기존 필드는 그대로). apply 결과에는 `apply` 객체(`confirm`·`matched`·`deleted`·
   `failed`·`failed_keys`·`forbidden_count`·`not_started`·`forbidden`)가 더해지고, 지울 때마다 stderr 에 키·분류·결과 한 줄이 남습니다
   (`RUST_LOG` 와 무관). 종료 코드는 0 정상, 1 결과 JSON 없이 끝남(인자·설정 오류, `--bucket` 불일치, 또는 DB·cas 읽기 실패 — 아무것도
   지우지 않음), 2 확인값 불일치(아무것도 지우지 않음), 3 지우지 못한 키가 남음, 4 cas 가 삭제를 403 으로 거부해 멈춤입니다.
   `--help` 를 받습니다.
3. **`reconcile-snapshots`·`compact-instances` 가 쓰는 설정만 읽습니다.** `compact-instances` 는 DB 주소만,
   `reconcile-snapshots` 는 DB 주소·cas 좌표 셋(`NEXUS__CAS__BASE_URL`·`NEXUS__CAS__REGION`·`NEXUS__CAS__DEFAULT_BUCKET`)·cas 키 한
   짝을 읽습니다 — Job 에 `NEXUS__SERVER__PORT`·`NEXUS__SERVER__HOST`·`NEXUS__JWT__SECRET` 을 줄 필요가 없고, `compact-instances` 는
   cas 키도 읽지 않습니다. reconcile 의 cas 키는 서버 키 또는
   `NEXUS_RECONCILE_CAS_KEY_ID`·`NEXUS_RECONCILE_CAS_SECRET` 중 한 짝이면 되고, 별도 키만 줄 때 서버 키가 없어도 됩니다.

**문서 정정** — 차트 문서(README·values·docs)를 서버 `0.1.31` 코드와 전수 대조해 낡거나 틀린 서술을 고쳤습니다. 운영에 영향이 있던 것은 `compact-instances` 를 멈추는 명령입니다 — 이미지에 `kill` 실행 파일이 없어 `kubectl exec <pod> -- kill -TERM 1` 은 실패하고, `kubectl exec <pod> -- sh -c 'kill -TERM 1'` 로 셸의 내장 명령을 씁니다.

**마이그레이션** — 없음. 롤백 안전 — 이미지 `0.1.30` 으로 되돌리면 동작 변경 1~3 이 이전으로 돌아갑니다(`delete_cas=false` 삭제가
다시 스냅샷을 남기고, `reconcile-snapshots` 에 `--apply` 가 없으며, Job 으로 돌릴 때 두 도구 모두 `NEXUS__SERVER__PORT`·
`NEXUS__SERVER__HOST`·cas 좌표 셋과 Secret 의 서버 cas 키 한 짝·`NEXUS__JWT__SECRET` 이 다시 필요합니다 — `reconcile-snapshots` 는 별도
키를 줄 때도 서버 키가 있어야 합니다).

**설정 키** — 없음

## 0.3.24

image: `int2jieun/nexus-server:0.1.29` → `int2jieun/nexus-server:0.1.30`
digest: `sha256:8692ad573024f7465298ea9d95d3ac77849b8ab40c3fe2f93ed7ce2fa06c75eb`

**운영 조치** — 교체는 `strategy.type=Recreate` 입니다. `values.yaml` 의 `strategy` 기본값은 비어 있으므로 `0.3.23` 때와 같은
절차(필요하면 `kubectl patch` 먼저, 그다음 `--set strategy.type=Recreate`)로 다시 줍니다. `0.1.29` 파드와 섞이면 그 파드로 간 요청에는
동작 변경 1~4 가 적용되지 않습니다 — 「가져오기」 겹침을 막지 않고, 배열이 아닌 그룹을 보낸 PUT 이 그 버전을 비우고, fork 가 옛 형식을
만듭니다. 태그 항목이 든 세션의 「가져오기」가 `0.1.29` 파드로 가면 글 칸 편집을 반영하지 않은 채 기준시각을 앞당길 수 있어, 그 뒤
`force` 없는 `close` 가 통과해 그 편집이 사라질 수 있습니다. 태그 항목으로 세션을 만드는 요청은 `0.1.29` 파드에서 422 입니다.

**동작 변경** — 일곱입니다.
1. **CVAT 세션이 이미지 단위 글 한 칸을 왕복시킵니다.** 세션 생성 요청의 `extra_labels` 에 태그 항목
   `{"type": "tag", "label", "attribute", "meta_key"}` 을 줄 수 있고, 샘플 `meta` 의 한 칸과 CVAT 프레임 태그의 글 속성이 짝이 됩니다.
   - 태그 항목은 세션당 하나이고 `type` 이 정확히 `"tag"` 입니다. 그 밖의 `type` 값은 무시하고 세션 경고 한 줄(「extra_labels 항목의
     type '…' 는 무시했다」)을 남깁니다 — 단 `attribute`·`meta_key` 가 함께 오면 400 입니다. `meta_key` 는 `a` 또는 `a.b`(조각은 비지 않고 공백·`/`
     가 없음)이며 최상위 `sequence_id`·`keypoint_info` 는 400 입니다. `label`·`attribute` 에 `/` 를 쓸 수 없고 둘 다 64 자
     이하입니다.
   - 세션을 만들 때 문자열 값은 그 글로, 값이 없거나 `null` 이면 빈 칸 태그로 채웁니다. 문자열이 아니거나, 바깥이 객체가 아니거나,
     `meta` 가 객체도 `null` 도 아니거나, CVAT 글 속성 상한(4,096 자)을 넘는 글은 미리 채우지 않고 세션 생성 경고만 남깁니다. 업로드
     뒤 CVAT 가 저장한 값을 다시 읽어(최대 3 회) 기준으로 삼으며, 끝내 읽지 못하면 세션이 `failed` 입니다. CVAT 는 글을 저장할 때 앞뒤 공백을 지우고, 그 차이만으로는 「가져오기」가 쓰지 않습니다.
   - 「가져오기」는 CVAT 가 저장한 직전 값(기준)과 다른 프레임만 `meta` 에 쓰고, 기준은 가져오기마다 옮겨집니다. **태그를 두고 글을
     비우면 그 키를 지웁니다**(`a.b` 는 안쪽 키만 지우고 바깥 객체는 남깁니다). **태그가 지워진 프레임은 변경 없음**으로 두고 그 수를
     경고 한 줄로 남깁니다(job 의 「Remove annotations」 한 번이 모든 글 칸을 지우지 않게 합니다 — 글을 지우려면 태그를 두고 글을
     비웁니다). 인스턴스 쓰기는 거치지 않고, 응답과 `last_import` 에 `updated_meta_samples`(쓴 샘플 수)가 더해집니다 — 0 이면
     싣지 않아 태그 항목이 없는 세션의 응답은 이전과 같습니다.
   - 세션이 열린 동안 `meta` 가 바뀌었고 CVAT 에서도 바뀌었으면 CVAT 값으로 쓰고 `warnings` 에 샘플 id 를 남깁니다. 그 사이 쓸 수 없는
     모양이 된 자리는 쓰지 않고 `warnings` 만 남깁니다. `meta` 쓰기가 실패하거나 반영하지 못한 글 칸 편집(같은 프레임에 값이 다른
     태그 둘, 그 사이 쓸 수 없는 모양이 된 자리)이 남으면 세션 기준시각을 앞당기지 않아, `force` 없는 `close` 가 미반영 변경으로
     409 를 냅니다. 그런 가져오기는 `warnings` 맨 앞에 그 사실과 `force=true` 로 닫는 방법을 적고, `close` 의 409 문구도 같은 안내를
     담습니다. CVAT 에서 고친 뒤 다시 가져오거나 `force` 로 닫습니다. **세션 도중 버전에서 빠지거나 삭제된 샘플의 글 칸 편집은 반영할
     길이 없어 버리고**(`warnings` 에 샘플 id, 버린 값은 서버 로그) 기준시각을 막지 않습니다 — 도형 편집과 같습니다. 버린 뒤 그
     샘플을 다시 링크해도 그 편집은 되살아나지 않으며, CVAT 에서 다시 고치면 다음 가져오기가 씁니다. 미리 채우지 않은(쓸 수 없는) 프레임에 작업자가 태그를 새로 달아도 반영하지 않고 경고만 남기며 `close` 를 막지 않습니다.
   - **알려진 겹침 경로**: 세션이 열린 동안 사용자가 새 글을 넣었는데 작업자가 CVAT 에서 글을 비우면 사용자 값이 지워지고
     `warnings` 에 샘플 id 가 남습니다(지운 값은 서버 로그에 남습니다).
   - 도형·skeleton 항목에서 `group` 이 빠지면 이전과 같은 422 입니다. OpenAPI 의 `ExtraLabelRequest` 는 도형 항목
     (`ExtraLabelShapeDoc`, `group`·`label` 필수)과 태그 항목(`ExtraLabelTagDoc`)의 `oneOf` 입니다.
2. **같은 세션의 「가져오기」가 겹치면 뒤엣것이 409 입니다**(오류 본문 `code` 는 `import_in_progress`). 태그 항목 유무와 무관하게 모든
   세션에 적용됩니다. 줄 세우기는 세션 행에 적는 임대(5 분, 가져오기가 도는 동안 1 분마다 연장)라 가져오기가 도는 동안
   데이터베이스 커넥션을 따로 쥐지 않습니다. 가져오기 도중 파드가 죽으면 그 세션은 임대가 끝나는 최대 5 분 뒤 다시 가져올 수 있고,
   그 전에는 409 입니다. 가져오기 요청이 중간에 끊기면 임대는 곧바로 풀리지만 뒤에서 놓으므로, 끊긴 직후의 재시도는 잠시 409 일 수
   있습니다. 임대 연장이 5 분 넘게 멈춰 다른 가져오기가 임대를 잡으면, 먼저 돌던 가져오기는 남은 쓰기를 멈추고 409
   `import_in_progress` 로 끝나며 기준시각을 앞당기지 않습니다(이 확인은 쓰기 도중 5 초 간격입니다).
3. **annotation 쓰기가 버려질 그룹·원소와 형식이 틀린 공통 필드를 400 으로 거절합니다.** `PUT`·`PATCH .../samples/{sample_id}/annotations` 에서 `meta` 가
   아닌 최상위 키의 값이 배열이 아니거나(`null` 포함), 그룹 배열의 원소가 객체가 아니거나 문자열 `label` 이 없으면 요청 전체가
   400 이고 아무것도 쓰지 않습니다(문구 `group '<키>' must be an array`·`group '<키>'[<i>] must be an object`·
   `group '<키>'[<i>] must have a string 'label'`). 이전에는 PATCH 의 배열이 아닌 그룹만 400 이었고, 나머지는 그 그룹·원소를 버리고
   `skipped_reasons` 에 세어 200 이었습니다 — 보낸 그룹은 교체되므로 버린 만큼 기존 인스턴스가 지워졌습니다(배열이 아닌 키만 보낸
   PUT 은 그 버전의 인스턴스를 모두 비웠고, `label` 오타 하나가 그룹을 비웠습니다). 샘플 조회 결과(`sample_id`·`split`·`created_at`
   등이 섞인 행)를 그대로 PUT 하던 호출은 400 이 됩니다 — `GET .../annotations` 의 결과를 쓰십시오. 응답의 `skipped`·`skipped_reasons`
   는 남아 있고 늘 0 입니다. CVAT 「가져오기」가 그런 annotation 을 만들면 그 샘플은 반영하지 않고 「반영 실패」 경고로 남습니다
   (이전에는 버리고 스킵 경고였습니다).
   - 같은 쓰기에서 원소의 공통 필드가 형식에 맞지 않아도 요청 전체가 400 입니다: `id` 는 문자열, `track_id` 는 32 비트 부호 있는
     정수(`"3"`·`3.0` 도 거절), `confidence` 는 32 비트 실수로 나타낼 수 있는 수입니다. `null`·키 없음은 값 없음으로 받습니다. 문구는
     첫 위반 하나(그룹 키 사전순, 원소 안은 객체 → `label` → `id` → `track_id` → `confidence` 순)이고 위치를 담습니다(예: `group
     'objects'[2] field 'track_id' must be an integer or null`, 범위를 넘으면 `… must fit in a 32-bit signed integer`·`… must fit in a
     32-bit float`). 이전에는 그 필드를 조용히
     비워 저장했고(`track_id: "3"` 이 트랙을 지웠고, 숫자 `id` 가 빈 문자열이 됐습니다) 32 비트를 넘는 `track_id` 는 잘라 저장했습니다.
     `GET .../annotations` 가 돌려주는 모양을 그대로 보내면 통과합니다. **지금 200 을 받던 호출 가운데 400 이 되는 것**: COCO 처럼
     정수 `id`(`"id": 123`)를 보내는 호출, 다른 행에 결측이 있어 실수가 된 표 열(`track_id: 3.0`)이나 CSV 에서 읽은 문자열
     (`confidence: "0.9"`)을 그대로 보내는 호출, 적재 본문을 그대로 `PUT` 에 다시 보내면서 최상위에 배열이 아닌 키
     (`"image_id": 3`, `"split": "train"` 등)가 있는 호출입니다(`PATCH` 는 이전에도 400 이었습니다). 앞의 세 경우(정수 `id`·실수
     `track_id`·문자열 `confidence`)는 이전에도 그 값이 저장되지 않았습니다.
   - 적재(`/ingest`)는 원소 단위 스킵과 「형식이 다른 공통 필드는 값 없음」을 유지합니다. 다만 32 비트를 넘는 `track_id` 는 잘라
     저장하지 않고 값 없음으로, 32 비트 실수 범위를 넘는 `confidence` 도 값 없음으로 저장합니다(이전에는 잘린 값·무한대였습니다).
4. **fork 가 옛 형식 부모를 복제할 때 그룹 표식을 함께 만듭니다.** 옛 형식은 그 샘플·버전에 버전 행이 있고 그룹 표식이 없는 것입니다.
   자식이 읽는 내용은 같습니다. fork 의 복제 읽기는 같은 회차 측정에서 이전의 1.4~1.8 배였고 비용이 버전의 샘플 수에 비례합니다(합성 데이터에서 옛
   형식이 많은 버전 0.31 → 0.51 초, 버전 행이 없는 버전 0.16 → 0.23 초).
5. **annotation 쓰기의 「안 바뀜」 판정이 `confidence` 를 비트로 비교합니다.** `-0.0` 과 `0.0` 을 다른 값으로 보고 씁니다.
6. **seal 의 샤드 읽기가 그 트랜잭션에서 JIT 을 끕니다.** 한 묶음(샘플 1 만)에 수만 행을 돌려주는 짧은 색인 스캔이라 JIT 컴파일
   비용을 되찾지 못합니다(합성 데이터 518 → 403 ms). 같은 읽기를 쓰는 버전 비교·clone/import·explorer annotation 읽기는 그대로이고,
   DB 설정은 바꾸지 않습니다.
7. **새 서브커맨드 `compact-instances` — annotation 버전 행 정리.** **`--apply` 로 실행할 때만** 데이터를 바꾸고 **되돌릴 수 없습니다.** 기본은
   dry-run 이고 `--apply` 는 `--dataset <id>` 또는 `--all` 과 `--undo-log <dir>` 를 요구합니다. 이 판의 서버로 올린 뒤에만
   실행합니다(dry-run 도 마이그레이션 대조로 이전 판의 DB 를 거부합니다). 종료 코드 5 는 계획 자기 검증 실패이고 dry-run 에서도
   나옵니다 — 5 면 다음 단계로 넘어가지 않습니다. 하는 일·결과·조건·Job 예시는 README 「annotation 버전 행
   정리(compact-instances)」에 있습니다. 실행한 뒤에는 그 버전의 `GET /instances?dataset_version_id=` 가 내는 `instance_id` 가
   바뀔 수 있고(내용은 같습니다), 버전을 주지 않은 `GET /instances` 의 행 수와 내용이 바뀌며, 정리된 샘플을 fork 없이 다른 버전에
   링크하면 적재 때 값이 아니라 옮긴 버전의 값을 보고, 모든 버전이 따로 쓴 그룹의 공유 행을 지운 샘플은 새로 링크하면 그 그룹이 비어
   보입니다. 디스크는 줄지 않습니다. 이미지에 설정 파일이 없어 Job 에는 Secret 과 함께 Deployment 와 같은 `env`
   (`NEXUS__SERVER__PORT`·`NEXUS__SERVER__HOST`·`NEXUS__CAS__BASE_URL`·`NEXUS__CAS__REGION`·`NEXUS__CAS__DEFAULT_BUCKET`)를 줍니다 —
   하나라도 빠지면 설정을 읽지 못해 종료 코드 1 입니다(dry-run 에 `NEXUS_COMPACT_DATABASE_URL` 을 줄 때는 필요 없습니다). 같은 이유로
   `reconcile-snapshots` Job 에도 이 다섯이 필요합니다.

**마이그레이션** — 하나입니다(037). **이 버전은 마이그레이션 037 을 추가하며, 이미지 `0.1.29` 이하로 롤백할 수 없습니다**(이전 이미지는
`VersionMissing` 으로 기동을 거부합니다). 롤백 가능한 하한은 이 버전의 이미지(`0.1.30`)입니다. 수동 되돌리기는 표
`annotation_session_tag_baselines` DROP, `ALTER TABLE annotation_sessions DROP COLUMN import_lease_token, DROP COLUMN import_lease_until`,
`_sqlx_migrations` 의 037 행 삭제입니다. **진행 중인 세션의 글 칸 기준이 함께 사라지므로**
태그 항목이 든 세션이 열려 있을 때는 되돌리지 않고 닫은 뒤에 합니다. 절차는 README 「되돌리기」의 037 항목입니다. 올리기 전의 DB
스냅샷(`pg_dump`)을 복원해도 `0.1.29` 로 기동할 수 있지만 스냅샷 뒤의 모든 쓰기를 잃습니다.
- `037_annotation_session_tag_baselines` — **영향받는 테이블**: 신규 `annotation_session_tag_baselines`(세션·프레임별 보낸 값과 CVAT
  값), FK 가 가리키는 `annotation_session_frames`, 가져오기 임대 칸 둘(`import_lease_token`·`import_lease_until`, nullable)이 더해지는
  `annotation_sessions`.
- **예상 소요시간**: 새 표만 만들고 기존 행을 훑거나 채우지 않아 행 수와 무관하게 즉시입니다. FK 때문에 `annotation_session_frames` 에
  SHARE ROW EXCLUSIVE 락을, 칸 추가 때문에 `annotation_sessions` 에 ACCESS EXCLUSIVE 락을 잠깐 잡습니다(기본값 없는 nullable 칸이라
  기존 행을 다시 쓰지 않습니다). 어느 쪽이든 `lock_timeout` 3 초 안에 잡지 못하면 실패하고 파드가 재기동해 다시 시도합니다.

**설정 키** — 없음

**호환성**
- SDK 를 올리지 않아도 동작하지만 단서가 하나 있습니다. 태그 항목은 `ds.create_annotation_session(extra_labels=)` 에 그대로 실어
  보내는 값입니다. 동작 변경 3 의 400 은 SDK `0.1.24` 이하에서 `save_annotation()`·`merge_annotation()`·`AnnotatedSample.save()`·
  단건 `patch_annotations()` 의 `NexusError` 로 나옵니다(이전의 스킵 경고 대신). **배치 `patch_annotations({...})` 는 기본
  `strict=False` 에서 결과의 `ok=False`(`status_code=400`)로만 돌려주고 경고를 내지 않습니다** — SDK 를 올리지 않을 때는 반환값을
  확인하거나 `strict=True` 를 주십시오. SDK `0.1.25` 는 코어 키가 섞인 행 모양 dict 를 보내기 전에 막고, 서버의 400 을
  `NexusValidationError` 로 내며, 배치 실패에 `RuntimeWarning` 을 냅니다.

## 0.3.23

image: `int2jieun/nexus-server:0.1.27` → `int2jieun/nexus-server:0.1.29`
digest: `sha256:53b74dffede2c13dd67fb228bc796d3c804c9332d4621ec65fb8e90ca4b725df`

**운영 조치** — **이 판은 `strategy.type=Recreate` 로 교체합니다.** 옛 파드를 모두 내린 뒤 새 파드를 띄우므로 그동안 서비스가
끊깁니다. 마이그레이션은 즉시라(아래 **마이그레이션**) 끊기는 시간은 대부분 파드 종료(종료 유예 최대 30 초, preStop 5 초 포함)와
이미지 받기·기동입니다. 적재·seal 은 교체 전에 멈추게 합니다 — SDK 는 서버 부재를 첫 실패부터 120 초(`retry_timeout`)까지
재시도하고(SDK `0.1.19` 이상), 그보다 길게 끊기면 호출이 실패합니다. 적재는 멱등 키 덕에 다시 돌려도 중복되지 않습니다.

이유: 이 판에서 annotation 의 버전 격리가 샘플 단위에서 그룹 단위로 바뀝니다(동작 변경 1). 옛 파드(`0.1.27` 이하)와 새 파드가
함께 도는 동안 새 파드가 그룹 단위로 한 번이라도 쓴 뒤 옛 파드가 아래를 하면 **손상이 영구히 남습니다.**
- seal: 표식이 없는 그룹이 빠진 스냅샷이 CAS 에 박제됩니다.
- fork: 표식 없이 버전 행만 복제해 새 버전에서 고치지 않은 그룹이 영구히 빕니다.
- clone·`samples/import`: 빠진 annotation 이 새 샘플의 원본으로 굳습니다.
- annotation 쓰기(PUT·PATCH·CVAT 「가져오기」): 표식이 있는 샘플을 옛 형식으로 써 표식 없는 그룹의 편집이 반영되지 않습니다.
- 옛 파드의 읽기(explorer·`to_df` 등)에는 고치지 않은 그룹이 비어 보입니다(일시적).

마이그레이션 035 가 적용된 DB 에서는 옛 이미지가 새로 기동하지 못하지만, 교체 중 이미 떠 있는 옛 파드는 막지 못합니다 — 그래서
RollingUpdate 로는 막을 수 없습니다.

**절차.** 아래 `<릴리스>` 는 `helm list -n <namespace>` 로 확인한 릴리스 이름이고, `<fullname>` 은 Deployment 이름입니다 —
`kubectl -n <namespace> get deploy -l app.kubernetes.io/instance=<릴리스>` 로 확인합니다(릴리스 이름이 `nexus-server` 를 포함하면 그
이름, 아니면 `<릴리스>-nexus-server`, `fullnameOverride` 를 주었으면 그 값).

1. 진행 중인 작업이 없는지 DB 에서 확인합니다. 세 질의가 모두 0 행이어야 합니다.

   ```sql
   -- 진행 중인 seal (서버가 seal 진행 여부를 판정하는 식과 같습니다)
   SELECT v.dataset_id, v.version, a.xact_start
   FROM dataset_versions v
   CROSS JOIN LATERAL (SELECT hashtextextended('nexus:seal:' || v.dataset_version_id::text, 0) AS k) h
   JOIN pg_locks l ON l.locktype = 'advisory' AND l.granted AND l.objsubid = 1
    AND l.database = (SELECT oid FROM pg_database WHERE datname = current_database())
    AND l.classid = ((h.k >> 32) & 4294967295)::oid AND l.objid = (h.k & 4294967295)::oid
   LEFT JOIN pg_stat_activity a ON a.pid = l.pid
   WHERE v.status = 'draft';
   -- 준비 중인 CVAT 세션
   SELECT session_id, dataset_id, updated_at FROM annotation_sessions WHERE status = 'creating';
   -- 도는 clone job
   SELECT job_id, source_dataset_id, updated_at FROM clone_jobs WHERE status IN ('running', 'cancelling');
   ```

   남은 채로 교체하면: seal 은 종료 유예 안에 못 끝나면 버전이 draft 로 남고 다시 부르면 됩니다. `creating` 세션은
   `cvat.staleCreatingSecs`(기본 1800 초) 뒤에 `failed` 가 되고 그동안 그 샘플을 다른 세션에 넣을 수 없습니다(세션을 지우면 바로
   풀립니다). clone job 은 마지막 진행 뒤 10~15 분 안에 `failed` 가 되고 만들던 dataset 은 롤백됩니다.
2. 교체 직전에 `pg_dump` 스냅샷을 뜹니다(예: `pg_dump -Fc -d <DB> -f nexus-before-0.1.29.dump`). 복원은 DB 를 통째로 다시
   만듭니다 — `pg_restore --clean --create -d postgres nexus-before-0.1.29.dump`(파드 0 개, 그 DB 에 다른 접속이 없어야 하고 DB 를 지우고
   만들 권한이 필요합니다). **`--clean` 만으로는 안 됩니다** — 이 판이 만든 `instance_overrides`·`dataset_group_kinds` 는 스냅샷에 없어
   지워지지 않고, 그 FK 때문에 `datasets`·`dataset_versions` 가 복원되지 않은 채 `_sqlx_migrations` 만 34 로 돌아가 이전 이미지가 섞인
   DB 위에서 오류 없이 기동합니다(PostgreSQL 18.6, kind 에서 실측). `dropdb`·`createdb` 뒤 `pg_restore -d <DB>` 도 DB 를 다시 만드는 같은
   방식입니다(이 경로는 실측하지 않았습니다). 복원하면 스냅샷 뒤의 모든 쓰기를 잃으므로 가능한 한 교체 바로 앞에 뜹니다. 이 판에서 그룹 단위 쓰기가 한 번이라도 일어난 뒤에는
   이 스냅샷 복원 말고 되돌릴 방법이 없습니다(아래 **마이그레이션**). 복원은 파드를 0 개로 내린 뒤 하고, 0.3.22 리비전으로 rollback
   한 뒤 replicas 를 올립니다(README 「되돌리기」의 1·4 단계와 같은 명령) — 0.1.29 파드가 떠 있는 채 복원하면 그 파드가 035·036 을
   다시 적용합니다. 복원 시점 뒤에 seal 이 CAS 에 쓴 스냅샷 객체는 DB 에 행이 없는 잔여로 남습니다.
3. Deployment 를 먼저 Recreate 로 바꿉니다. strategy 만 바뀌므로 파드는 다시 뜨지 않습니다.

   ```bash
   kubectl -n <namespace> patch deploy <fullname> --type=json \
     -p '[{"op":"replace","path":"/spec/strategy/type","value":"Recreate"},{"op":"remove","path":"/spec/strategy/rollingUpdate"}]'
   kubectl -n <namespace> get deploy <fullname> -o jsonpath='{.spec.strategy}'   # {"type":"Recreate"} 이어야 합니다
   ```

   `remove` 만 보내면 type 이 RollingUpdate 라 API 서버가 기본값을 다시 채워 효과가 없습니다. 이미 Recreate 이고 `rollingUpdate` 가
   없으면 `remove` 가 `The request is invalid: the server rejected our request due to an error in our request` 로 실패하는데, 그때는
   jsonpath 가 `{"type":"Recreate"}` 이면 상태가 이미 맞으므로 그대로 4 로 갑니다. **helm 4 에서는 3 이 필수입니다**(아래).
4. 같은 값을 차트에도 주고 올립니다. `--install` 을 붙이지 않습니다 — 릴리스 이름이 틀리면 새 릴리스가 생겨 옛 파드와 함께
   돕니다. 처음 설치 때 values 파일 대신 `--set` 으로 준 값이 있으면 `helm get values <릴리스> -n <namespace> -o yaml > current.yaml` 로
   받아 `-f current.yaml` 로 넘깁니다(그 안의 `image.tag` 는 아래처럼 확인합니다).

   ```bash
   helm repo update
   helm upgrade <릴리스> int2nexus/nexus-server -n <namespace> --version 0.3.23 \
     -f <기존 values 파일> --set strategy.type=Recreate
   ```

   - **`--reuse-values` 를 쓰지 않습니다.** 직전 릴리스의 values(옛 차트 기본값 `image.tag: 0.1.27` 포함)가 렌더되어 이미지가 0.1.27 로
     남고, strategy 만 바뀌어 파드는 다시 뜨지도 않습니다. 그런데도 `helm history` 에는 그 리비전이 `nexus-server-0.3.23` /
     `Upgrade complete` 로 보입니다(helm 3.22.1·4.1.3, kind 의 Kubernetes 1.37 에서 실측, helm 3·4 같음). `--reset-then-reuse-values`(helm 3.14 이상)는 새
     차트 기본값(0.1.29)으로 정상 교체됩니다. `--reuse-values` 를 써야 한다면 `--set image.tag=0.1.29` 를 함께 줍니다. 기존 values 파일이
     `image.tag`·`image.digest` 를 고정해 두었다면 `0.1.29`(digest 로 핀하려면 `--set image.digest=<위 digest>`)로 바꿉니다.
   - 3 은 건너뛰지 않습니다. helm 3 은 차트가 함께 렌더하는 `rollingUpdate: null` 로 3 없이도 Recreate 로 바뀌지만, **helm 4(server-side
     apply)는 `spec.strategy.rollingUpdate: Forbidden` 으로 거부합니다** — 옛 파드는 그대로이고 `helm history` 에 failed 리비전이
     남습니다(helm 3.22.1·4.1.3, kind 의 Kubernetes 1.37 에서 실측). 거부되면 3 을 한 뒤 4 를 다시 실행합니다.
5. 교체 뒤 확인합니다.
   - `kubectl -n <namespace> get deploy <fullname> -o jsonpath='{.spec.strategy.type} {.spec.template.spec.containers[0].image}'` 가
     `Recreate int2jieun/nexus-server:0.1.29`(digest 로 핀했으면 그 digest).
   - 파드 로그에 `마이그레이션 완료 applied=2`(여러 파드가 함께 뜨면 기다린 파드도 같은 값을 찍습니다. `applied=0` 만 보이면 이미
     적용된 DB 입니다).
   - `SELECT max(version) FROM _sqlx_migrations;` 가 `36`.
   - 인증된 요청의 응답 헤더 `X-Nexus-Version: 0.1.29`(예: `curl -s -D - -o /dev/null -H 'Authorization: Bearer <토큰>'
     <nexus 주소>/datasets`).
   - 파드가 재시작을 반복하면 로그의 마지막 오류를 봅니다 — `lock timeout` 이면 `pg_stat_activity` 에서 그 표를 쥔 nexus 밖의 긴
     트랜잭션을 찾습니다.

**이 판 뒤의 교체.** 다음 업그레이드가 Recreate 를 요구하지 않으면 RollingUpdate 로 되돌립니다(helm 3.22.1·4.1.3, kind 의 Kubernetes 1.37 에서 실측).
- helm 3: values 에서 `strategy.type: Recreate` 를 지우고 올리면 RollingUpdate(25%)로 돌아갑니다. `--reuse-values` 로 올린다면
  `--set strategy.type=RollingUpdate` 를 줍니다 — `--set strategy=null` 은 첫 실행에서 Recreate 가 그대로 렌더되고 같은 명령을 한 번 더
  실행해야 돌아갑니다(`--reset-then-reuse-values --set strategy=null` 은 한 번에 됩니다).
- **helm 4 는 3 단계의 `kubectl patch` 가 `strategy.type` 의 필드 소유자로 남아**, values 에서 지우기만 하면(`--force-conflicts` 를
  붙여도) Recreate 가 남고, `--set strategy.type=RollingUpdate` 는 `conflict with "kubectl-patch" using apps/v1: .spec.strategy.type` 으로
  거부됩니다(failed 리비전이 남습니다). `--force-conflicts --set strategy.type=RollingUpdate` 로 올리거나, 올리기 전에
  `kubectl -n <namespace> patch deploy <fullname> --type=merge -p '{"spec":{"strategy":{"type":"RollingUpdate"}}}'` 로 되돌립니다
  (strategy 만 바뀌어 파드는 다시 뜨지 않습니다). 둘 다 그 뒤 strategy 없는 업그레이드에도 RollingUpdate 가 유지됩니다.

돌아갔는지는 `kubectl -n <namespace> get deploy <fullname> -o jsonpath='{.spec.strategy.type}'` 로
봅니다 — `Recreate` 가 남아 있으면 교체 때 서비스가 끊길 뿐 손상은 없습니다.

**동작 변경** — 열일곱입니다. 1~5 는 annotation 의 버전 격리, 6~10 은 카탈로그 API, 11~16 은 CVAT 편집 세션, 17 은 seal 의 결함 수정입니다.

1. **annotation 의 버전 격리(CoW)가 그룹 단위입니다.** 이전 판은 한 버전에서 샘플의 그룹 하나만 고쳐도 그 샘플의 모든 그룹을 그
   버전 전용으로 옮겨 적었습니다. 이 판은 새 표 `instance_overrides`(아래 **마이그레이션**)에 (샘플, 버전, 그룹) 표식을 두고, 표식이
   있는 그룹만 그 버전 전용 행을 읽고 나머지 그룹은 여러 버전이 함께 쓰는 공유 행을 읽습니다. PUT·PATCH·CVAT 「가져오기」가 같은
   규칙을 지납니다.
   - **바뀐 그룹만 씁니다.** 쓰기 결과를 그룹마다 지금 값과 비교해(인스턴스의 `source_id`·`label`·`track_id`·`confidence`·
     구성요소, 순서 포함. 인스턴스 id 는 보지 않습니다) 다른 그룹만 씁니다. 바뀐 그룹이 없으면 인스턴스를 쓰지 않습니다.
   - 이 판 이전에 버전 전용으로 옮겨 적힌 샘플(옛 형식)은 그대로 읽히고, 그 샘플을 이 판에서 처음 쓸 때 모든 그룹에 표식을 넣어
     그룹 단위로 바꿉니다. 이미 쌓인 버전 전용 사본의 정리는 이 판에 없습니다.
   - fork 는 버전 행과 표식을 함께 복제하고, 버전 삭제·clone 롤백·샘플 삭제는 표식을 함께 지웁니다. seal 스냅샷·manifest 형식과
     응답 모양은 바뀌지 않습니다.
   - 새 지표 `nexus_annotation_instance_writes_total{mode}`(`direct`·`group`·`legacy_converted`·`unchanged`)가 그룹을 보낸 쓰기를
     커밋 뒤 샘플마다 한 번 셉니다(meta 만 보낸 쓰기는 세지 않습니다).
2. **샘플을 읽을 수 있는 버전이 그 draft 하나뿐이고 그 draft 에 그 샘플의 버전 전용 행·표식이 아직 없으면 공유 행을 바로
   고칩니다(직접 모드).** 「읽을 수 있는 버전」은 그 샘플이 링크된 버전, 그 샘플의 버전 전용 행이 남은 버전, 그 샘플의 표식이 남은
   버전을 합친 것입니다 — 링크를 끊었어도(unlink) 그 샘플을 고친 적이 있는 버전은 셉니다. 버전 전용 행을 만들지 않으므로 표식도
   남지 않습니다. 버전 전용 행만 있는 옛 형식 샘플은 읽을 수 있는 버전이 하나여도 그룹 단위로 바꿔 씁니다. 달라지는 것: 이전
   판에서는 그 샘플을 fork 없이 다른 버전에 링크하면 그 버전이 적재 때의 annotation 을 보았는데, 직접 모드로 고친 샘플은 고친 값을
   봅니다. **적재 때의 annotation 으로 돌아가는
   경로가 없어집니다.** **직접 모드에서 그룹을 비우면 공유 행이 지워지며 되돌릴 수 없습니다.**
3. **「비우기」 409 가 사라집니다.** 보낸 그룹이 모두 비고 그 샘플에 공유 원본이 있을 때 PUT·PATCH 가 내던 `409` 가 `200` 이 됩니다
   (그 버전에서 그 그룹이 빈 상태로 남습니다). CVAT 「가져오기」에서 한 프레임의 도형을 모두 지운 샘플이 반영되지 않고 남기던 경고
   줄도 없어지고 그 샘플이 반영됩니다. `meta` 밖의 최상위 키는 값이
   배열이 아니어도 그룹 키로 보므로, 배열이 아닌 키만 보낸 PUT(예: `{"split": "train"}`)은 그 키가 버려진 채(응답의
   `skipped_reasons.group_not_an_array` 로만 드러나고 SDK 는 경고하지 않습니다) 그 버전의 인스턴스를 모두 비웁니다. **직접 모드(2)면 적재 때의 annotation 까지 되돌릴 수 없게 지워집니다** — 이전 판에서 공유 원본이 있으면 `409` 로 막히던
   이 요청이 이제 통과합니다.
4. **바뀌지 않은 그룹의 인스턴스 id(`instance_id`)를 다시 발급하지 않습니다.** PUT·PATCH·CVAT 「가져오기」가 바꾸지 않은 그룹의
   행을 다시 쓰지 않으므로, `GET .../instances` 를 keyset 으로 읽는 호출자가 같은 인스턴스를 새 id 로 다시 받던 동작이 그 그룹에서는
   없어집니다. 같은 내용을 다시 보내도 id 가 바뀌지 않습니다. 바뀐 그룹은 그 그룹의 인스턴스가 모두 새 id 를 받습니다.
5. **`GET /instances`(버전을 주지 않은 조회)는 저장된 행 그대로입니다.** 직접 모드가 고친 공유 행이 보이고, 그룹을 비운 표식(빈
   그룹)은 나타나지 않습니다. 행의 `dataset_version_id` 필드로는 버전에서 보이는
   결과를 재구성할 수 없습니다. 버전에서 보이는 결과는 `?dataset_version_id=` 로 조회합니다.
6. **draft 대량 읽기를 끌 수 있습니다.** 새 설정 `explorer.draft_bulk_read_enabled`(values `explorer.draftBulkReadEnabled`, 기본
   `true` = 이전 판과 같음)를 `false` 로 두면, 요청 헤더 `X-Nexus-Bulk-Read: 1` 이 붙은 draft 버전의 explorer 읽기
   (`POST .../samples/explorer`)를 `403` `code: "draft_bulk_read_disabled"`(「운영자가 draft 대량 읽기를 껐습니다 — sealed 버전을
   쓰십시오」)로 거절합니다. SDK `0.1.24` 가 annotation 을 싣고 페이지로 읽는 호출(draft `to_df`·`fingerprint` 의 explorer 읽기·
   `iter_samples`·`samples()`(기본 `include_annotations=True`)·`shuffle` 의 본 조회)에 이 헤더를 붙입니다.
   - 서버 전체에 하나이고(dataset·사용자별 구분 없음) 바꾸려면 파드를 다시 띄워야 합니다. 적용 값은
     `GET /api/v1/admin/config-effective` 의 `explorer.draft_bulk_read_enabled` 입니다.
   - 헤더가 붙은 draft explorer 읽기만 막습니다. 헤더를 붙이지 않는 웹 화면·옛 SDK·직접 호출, SDK 가 헤더를 붙이지 않는
     id·projection 읽기, sealed 버전 읽기, 다른 경로인 `Subset` 읽기·개수(`.../explorer/count`)·facet 은 막히지 않습니다. 보안 경계가
     아니라 협조하는 클라이언트용 운영 장치입니다.
   - 켜 둔 채로도 헤더가 붙은 draft 읽기는 요청 로그에 `bulk_read=draft`·`dataset_id`·`version`·`rows` 로 남습니다(거절은 `rows=0`).
   - **헤더가 붙은 요청이 없는 버전을 가리키면 `404` 입니다**(이전 판은 annotation 필터가 없으면 `200 []`, 있으면 `404`). 헤더를
     위해 버전 상태를 읽기 때문입니다. 헤더 없는 요청의 응답은 이전 판과 같습니다.
7. **그룹 종류를 dataset 단위로 저장합니다.** 새 경로 `GET|PATCH /datasets/{dataset_id}/group-kinds` 가 annotation 그룹 키의 종류
   (`group`·`container`)를 새 표 `dataset_group_kinds`(아래 **마이그레이션**)에 둡니다.
   - `GET` 은 로그인한 사용자 누구나, 응답 `{"kinds": {"<그룹 키>": "group"|"container"}}`(선언이 없으면 빈 객체)입니다. 없는
     dataset 은 `404` 입니다.
   - `PATCH` 는 `editor` 이상(`viewer` 403, 로봇 가능)이고 본문 `{"kinds": {"<그룹 키>": "group"|"container"|null}}` — 문자열은
     넣거나 덮고 `null` 은 지우며 적지 않은 키는 그대로입니다. 응답은 쓴 뒤의 전체 `kinds` 입니다. 그룹 키는 128 자까지, 한 요청
     256 키까지이고 빈 `kinds`·빈 키·앞뒤 공백·`meta`·샘플 코어 키는 code 없는 `400`, 없는 dataset 은 `404` 입니다.
   - sealed 버전과 무관하게 쓸 수 있고 seal 스냅샷·GT 형식에는 들어가지 않습니다. `clone-jobs` 가 선언을 새 dataset 에 복사합니다.
     선언이 없는 그룹의 모양을 추론하지 않습니다.
   - SDK `0.1.24` 는 이 경로를 쓰지 않습니다(그룹 종류 선언은 SDK 핸들 안에만 둡니다).
8. **manifest 응답에 메인 manifest 위치가 실립니다.** `GET .../manifest` 응답에 `main_manifest: {"cas_url", "hash_hex"}` 가
   더해집니다. seal 이 CAS 에 쓴 버전 전체 JSON(샘플별 `tags`·`split` 이 든 것)의 위치이고, sealed 이며 `manifest_hash` 가 있을 때만
   있습니다(draft 는 키가 없습니다). 서버 `0.1.23` 이하가 seal 한 버전은 이름 기반 키를 가리키는데, 그 키는 이름 변경·재생성으로
   덮였을 수 있으므로 받은 본문의 BLAKE3 를 `hash_hex`(= `manifest_hash`)와 대조하고 다르면 쓰지 않습니다. 읽으려면 사용자 CAS 키에
   manifest 버킷(`<기본 버킷>-manifests`)의 `manifests/` 접두사 읽기 권한이 있어야 합니다(`to_df` 가 읽는 `annotations/` 와 접두사가
   다릅니다).
9. **인증된 응답에 서버 판 헤더 `X-Nexus-Version` 이 붙습니다**(값 예: `0.1.29`). 사람 JWT·로봇 토큰·OIDC 로 인증이 성공한 요청은
   응답 코드와 무관하게(인증 뒤의 403·404·409 포함) 붙습니다. `401`, 인증을 요구하지 않는 경로(`auth/register`·`auth/login`·`auth/password-reset/inspect`·
   `auth/password-reset/complete`·`_internal/live`·`_internal/health`·`api-docs/openapi.json`·Swagger UI 셸), `_internal/metrics`,
   매칭되지 않은 `404` 에는 붙지 않습니다. 인증된 응답에 이 헤더가 없으면 이 헤더를 모르는 옛 서버의 응답입니다.
10. **적재한 샘플에 에셋을 붙입니다.** 새 경로 `PATCH /datasets/{dataset_id}/versions/{version}/samples/assets`, 본문
    `{"items": [{"sample_id", "assets": {"<role>": {"bucket", "key", "size", "content_type", "hash_hex"}}}], "overwrite": false}`.
    SDK 는 `ds.set_assets(role, values, overwrite=False)`(SDK `0.1.24`).
    - 에셋 값의 규칙은 적재(`/ingest`)의 `assets` 와 같습니다(bucket/key 문법·예약 접두사 검사, `ingest.verify_assets` 면 CAS HEAD).
    - 전부 또는 없음입니다. 하나라도 거절되면 아무것도 쓰지 않고 `400` `code: "asset_write_rejected"`, `rejected: [{sample_id, role,
      reason}]` 입니다. 사유는 `not_found`(그 버전에 링크 안 됨·삭제됨·없는 id)·`role_exists`(같은 role 이 다른 값으로 있고
      `overwrite` 가 false)·`sealed_role`(sealed 버전에도 든 샘플의 기존 role — `overwrite` 여도 바꾸지 않습니다. 새 role 은 됩니다)
      셋입니다.
    - 응답 `{"updated", "unchanged"}`. 같은 bucket·key 이고 해시가 둘 다 있으면 해시까지 같을 때 `unchanged` 로 세므로 같은 요청을
      다시 보내도 거절되지 않습니다. 같은 key 의 내용을 CAS 에서 바꾼 뒤 새 해시로 붙이면 다른 값입니다.
    - 한 요청 10,000 건, 빈 `items`·중복 `sample_id`·빈 `assets`·빈 role 이나 앞뒤 공백·role `"image"` 는 `400`, 본문·항목의 모르는 키는 `422`(에셋 값 안의
      모르는 키는 적재처럼 무시),
      sealed 버전 `409`, 없는 버전 `404`, `viewer` `403`(로봇은 됩니다).
    - 덮어쓴 옛 CAS 객체는 지우지 않고 어디에도 남기지 않습니다(정리가 필요하면 덮어쓰기 전에 좌표를 따로 적어 둡니다). 에셋은 샘플 단위(버전 격리 없음)라 draft 에서 붙인 에셋은 그 샘플이 든
      다른 버전의 조회에도 보입니다(sealed 버전의 seal 스냅샷·manifest 는 그대로). 버전마다 다른 에셋이 필요하면 clone 한 뒤
      붙입니다.
11. **세션 계획 API.** 새 경로 `POST /datasets/{dataset_id}/versions/{version}/annotation-sessions/plan` 이 explorer 필터에 걸린
    샘플을 세션으로 보낼 순서로 정렬하고 세션 묶음으로 나눠 돌려줍니다. 세션을 만들지 않고 아무것도 쓰거나 잠그지 않으며, `viewer`
    도 부를 수 있습니다. 응답은 정렬된 `items` 와 묶음 `chunks: [{start, count, sequences, first, last, split_sequences}]`, 뺀 샘플
    `excluded_by_open_sessions`(세션별)·`unsendable: [{sample_id, reason}]` 이고, 묶음마다 `items[start..start+count]` 의 `sample_id`
    를 그 순서대로 세션 생성에 보냅니다.
    - 본문 `{"filter": <explorer 필터>, "order_by": ["file_name"], "chunk_size": 500}`. `order_by` 는 시퀀스 **안**의 순서로
      `file_name`(이미지 key 의 마지막 조각, 숫자를 아는 정렬)·`meta.<키>` 를 1~3 개, 생략하면 `["file_name"]` 입니다. 시퀀스
      (`meta.sequence_id`)가 늘 첫 정렬 키이고 마지막 동순위는 `sample_id` 라 같은 입력이면 순서가 같습니다. `chunk_size` 는 1 이상
      `cvat.maxSessionSamples` 이하, 생략하면 그 값입니다.
    - 열린 세션(`creating`·`open`)이 잡은 샘플과 세션 준비가 실패시킬 샘플(`no_image`·`no_dimensions`·`url_too_long`·
      `invalid_location`·같은 시퀀스 안 파일 이름 겹침 `duplicate_file_name`)을 빼고 따로 돌려줍니다. 판정은 세션 준비와 같은
      규칙입니다.
    - 묶음은 시퀀스를 가르지 않고 묶음 안 파일 이름이 유일합니다. 시퀀스 하나가 혼자 `chunk_size` 를 넘으면 그 시퀀스만 잘라
      `split_sequences` 에 싣습니다(그 경계에서 트랙이 끊깁니다).
    - 결과는 스냅샷입니다. 세션 생성이 `409`·`400` 을 내면 남은 묶음을 보내지 말고 계획을 다시 부릅니다. 계획은 라벨을 보지
      않으므로 묶음마다 같은 `extra_labels`·`groups` 를 보냅니다.
    - 필터에 걸린 수가 10,000 을 넘으면 `400` `code: "plan_too_large"`(`matched` 필드), 모르는 정렬 키·범위 밖 `chunk_size`·`offset`/
      `fields` 는 code 없는 `400`, 타입이 틀린 값(`chunk_size: -1`, 문자열 `order_by` 등)은 `422`, sealed 버전 `409`, 없는 dataset·버전
      `404`, CVAT 미구성 `503` 입니다.
12. **CVAT `group` 묶기와 `instance_label`.** 「가져오기」가 신원이 없는 새 도형을 CVAT `group` 번호(0 이 아닌 값)가 같으면
    인스턴스 하나로 묶어 들입니다(이전 판은 도형마다 인스턴스). 도형마다 구성요소 하나가 되고 새 id 는 도형마다 CVAT 에 되씁니다.
    - **이 판 이전에 만든 세션의 「가져오기」에도 적용됩니다.** 열린 세션에서 아직 들이지 않은 같은 `group` 의 새 도형은 교체 뒤 첫
      「가져오기」에서 인스턴스 하나가 됩니다. 이미 들여 id 가 되쓰인 도형은 다시 가져와도 묶이지 않고, 신원 있는 도형과 같은 번호의
      새 도형도 기존 인스턴스에 합류하지 않습니다. 인스턴스 라벨이 갈리면 그 번호의 도형을 모두 따로 들이고, 같은 구성요소 키가 둘
      이상이면 그 도형만 따로 들이며, 같은 번호가 다른 그룹 키에 걸치면 그룹 키마다 따로 묶습니다. 셋 다 `warnings` 에 한 줄
      남습니다.
    - 세션 생성의 `extra_labels` skeleton 항목이 `instance_label`(그 점이 들어갈 인스턴스의 `label`, 생략하면 `label`)을 받습니다.
      도형 항목에 주거나 빈 값·앞뒤 공백이면 `400` 입니다. 한 인스턴스 라벨에 점 구성요소가 둘이면 `instance_label` 을 같게 주고
      `label`·`component_key` 를 달리한 항목을 각각 둡니다(같은 (group, label) 의 skeleton 항목 둘은 `400`). 라벨 투표는 인스턴스 라벨로 합니다.
    - skeleton 라벨의 단위가 (group, 인스턴스 라벨, 구성요소 키)입니다. **같은 단위에서 `extra_labels` 가 관측을 이깁니다**(이전 판은
      관측). 그래서 같은 요청으로 만든 세션의 CVAT 라벨 이름·점 이름이 바뀔 수 있습니다. `instance_label` 이 없는 extra 가 같은
      (group, label) 의 다른 키 관측과 겹치면 이전처럼 관측이 이기고 이전 경고가 남습니다.
    - 같은 (group, label) 의 skeleton `extra_labels` 둘은 `400` 입니다(이전 판은 첫 번째만 쓰고 경고).
    - 한 (group, 인스턴스 라벨)에 관측 구성요소 키가 둘 이상이면(또는 `label` 이 인스턴스 라벨과 같은 extra skeleton 이 `/kp` 를
      쓰면) 관측 skeleton 의 CVAT 라벨 이름이 키마다 `{group}/{label}/{키}` 가 됩니다(이전 판은 `/kp` 하나). 교체 뒤 만드는
      세션부터이고 열린 세션은 영향이 없습니다.
    - 이름(`label`)이 같은데 `instance_label` 이 다른 extra 와 관측 skeleton 이 같은 `{group}/{label}/kp` 가 되면 세션이 `failed` 이고
      사유에 겹친 이름이 남습니다. 이미 들인 인스턴스와 같은 이름으로 `instance_label` 을 달리하려면 그 인스턴스를 먼저 지웁니다.
    - 묶인 인스턴스를 CVAT 에서 재라벨하려면 대상 라벨의 skeleton 도 `extra_labels` 로 선언해야 점이 따라갑니다. CVAT 에서
      skeleton 의 라벨을 같은 인스턴스 라벨의 다른 구성요소 키 라벨로 바꾸면 그 도형의 기하는 반영하지 않고 라벨을 되돌립니다.
    - 되쓰기 실패 경고 문구가 「신규 인스턴스가 중복될 수 있습니다」에서 「id 가 바뀔 수 있습니다」로 바뀝니다.
    - 실측(CVAT 2.78): 같은 CVAT `group` 번호를 붙인 신원 빈 상자·다각형·skeleton 둘(인스턴스 라벨이 같고 구성요소 키가 다른 두 skeleton 라벨)을 「가져오기」하면 `created_instances` 1 로 인스턴스 하나(구성요소 넷 — `bounding_box`·`polygon`·두 점 키)가 되고 네 도형에 같은 id 가 되쓰였으며, 무편집으로 다시 「가져오기」하면 `updated_samples` 0 이었습니다. 그 인스턴스로 새로 만든 세션에서 두 점 구성요소는 각자의 skeleton 라벨로 나갔고 무편집 「가져오기」 쓰기도 0 이었습니다.
13. **들이지 않는 도형 종류를 경고합니다.** 「가져오기」가 새로 그린 도형 중 들이지 않는 종류(ellipse·cuboid·skeleton 이 아닌
    points 등)를 이전 판은 경고 없이 버렸습니다. 이제 종류마다 「CVAT 도형 N개를 들이지 않았다(unsupported_type: <종류>) — 들이는
    종류는 … 이다」 한 줄, 형식 오류 도형은 도형마다 한 줄과 끝에 「CVAT 도형 N개가 형식 오류라 들이지 않았다」 한 줄을 `warnings` 에 남깁니다. 들이는
    종류는 rectangle·polygon·polyline·skeleton·mask 입니다. 묶음 판정(12) 전에 세고 빼므로 같은 번호의 다른 도형을 쪼개지 않습니다.
14. **구성요소 `mask`.** GT 스키마에 구성요소 타입 `mask` 가 선언됩니다. `rle: {"size":
    [높이, 너비], "counts": "<문자열>"}` 의 COCO 압축 RLE(열 우선, pycocotools 와 같은 규칙)이고 GT 에서 유일하게 픽셀 단위입니다.
    SDK 는 `nx.Mask(rle=, label=, confidence=)`(SDK `0.1.24`).
    - 세션 생성이 `mask` 를 CVAT mask 도형으로 보냅니다. 형식 오류·`size` 가 샘플의 `meta.height/width` 와 다름·전경 없음·넓이
      5,000 만 화소 초과는 보내지 않고 `warnings` 에 남기며 원본을 보존합니다.
    - 「가져오기」는 신원 있는 mask 도형을 좌표가 아니라 픽셀로 비교해 반영하고(같은 픽셀이면 쓰기 없음, CVAT 이 경계를 다시 잘라
      돌려줘도 같음 — 이 괄호의 뒤 절은 단위 시험으로만 확인했습니다), 새로 그린 mask 도형을 새 인스턴스의 `mask` 구성요소로 들입니다. 같은 CVAT `group` 의 상자와 마스크는
      인스턴스 하나의 두 구성요소입니다. 경계가 이미지 밖이면 이미지 범위로 자릅니다. 마스크 트랙은 이전처럼 들이지 않고 종류별
      개수를 경고합니다.
    - 세션 생성의 `extra_labels.components` 에 `mask` 를 주면 도형 라벨을 만듭니다(그 라벨로 상자·다각형·선·마스크를 그릴 수
      있습니다).
    - 인스턴스 필터의 구성요소 속성은 최상위 속성만 보므로 `rle` 는 다른 기하 필드와 같이 `400` 입니다.
    - 실측(CVAT 2.78): pycocotools 로 만든 1920×1080 마스크 셋(사람 실루엣, 구멍 있는 두 조각 + 상자, 첫 픽셀이 전경인 마스크)으로 만든 세션에서 CVAT 가 돌려준 mask 도형은 보낸 points 와 같았고, 무편집 「가져오기」는 두 번 모두 쓰기 0(`updated_samples`·`updated_components` 0)이었으며, 받은 `counts` 는 원본 문자열과 같아 `pycocotools.mask.decode` 로 푼 결과가 원본과 픽셀까지 같았습니다. 화면 저장과 같은 경로(job annotations)로 새로 만든 mask 도형은 `created_instances` 1 의 새 인스턴스로 들어오고 `counts` 가 pycocotools `encode` 결과와 같았으며, 다시 「가져오기」하면 `updated_samples` 0 이었습니다.
    - 실측: 1920×1080 사람 실루엣 마스크 하나(전경 149,447 화소)의 구성요소 JSON 은 2,282 바이트(인스턴스 전체 2,350 바이트)이고 COCO 런은 1,437 개였습니다. 같은 마스크를 세션에 보낼 때는 비트맵 2,073,600 바이트(1080 × 1920)를 잠깐 잡고 CVAT points 3,449 개 × 8 B(약 27 KB)를 쥡니다(REST 로 오가는 points JSON 은 18,414 바이트).
15. **도형 종류가 원본 구성요소 타입과 다르면 반영하지 않습니다.** 신원(`nexus_instance_id`)이 남은 도형의 종류가 원본 구성요소
    타입과 다르면(주석 파일을 고쳐 올린 경우 등) 기하를 반영하지 않고 원본을 유지하며 `warnings` 에 한 줄 남깁니다. **편집형 다섯 종류(`bounding_box`·`polygon`·
    `polyline`·`keypoint_2d`·`mask`) 모두의 동작 변경입니다** — 이전 판은 원본 구성요소를 새 종류로 덮어썼습니다. 라벨 변경은 이
    경우에도 반영됩니다. 종류를 바꾸려면 옛 도형을 지우고 새로 그립니다.
    - CVAT 2.78 화면에는 기존 다각형을 마스크로 바꾸는 기능이 없고(마스크 도구로 새로 그린 뒤 다각형을 지우는 것뿐이며 새로 그린 도형은 신원 속성이 비어 있습니다) 이 규칙에 걸리지 않습니다: 옛 다각형은 지워진 것으로, 새 마스크는 새 인스턴스로 들어오고 「내보낸 컴포넌트가 하나도 돌아오지 않았는데 같은 그룹에 신규 shape가 있다」 경고가 남습니다. 편집형 구성요소가 그 다각형뿐이던 인스턴스는 `confidence`·`track_id` 와 함께 사라지고, 비편집 구성요소가 있던 인스턴스는 다각형만 빠진 채 남습니다.
16. **결함 수정: 다른 그룹의 라벨로 바꾼 도형이 그 그룹의 같은 id 인스턴스에 합쳐지지 않습니다.** 이전 판은 CVAT 에서 도형의
    라벨을 다른 그룹의 라벨로 바꾸면 옮겨 간 그룹의 같은 id 인스턴스에 합치고 원래 인스턴스를 지웠습니다(경고가 없거나 「shape 가
    둘 이상」 한 줄). 이제 같은 id 유무와 관계없이 반영하지 않고 원래 인스턴스를 남기며 `warnings` 에 「… 로 바뀌어 인스턴스 '…' 에
    반영하지 않았다 — 다른 그룹으로 옮기려면 …」 한 줄을 남깁니다. 그 도형 때문에 `deleted_components`·`removed_instances`·
    `updated_components` 가 늘지 않습니다. 다른 그룹으로 옮기려면 지우고 새로 그립니다. 이 판 이전에 만든 세션은 도형의 원래 그룹이
    기록돼 있지 않아 드물게 옮긴 도형이 반영될 수 있습니다. 이 판에서 만든 세션에는 이 틈이 없습니다. CVAT 트랙의 라벨을 다른 그룹으로 바꾼 경우는 이전 판과
    같습니다(옛 그룹의 인스턴스를 지우고 새 그룹에 같은 `id`·`track_id` 로 만듭니다).

17. **결함 수정: seal 이 이미 CAS 에 있는 내용을 올릴 때 간헐적으로 실패하던 것.** seal 은 스냅샷 파일(샤드·manifest)을 내용
    해시(`x-cas-hash`)와 함께 올리는데, 같은 내용이 cas 에 이미 있으면 cas 가 본문을 다 받지 않고 먼저 응답합니다. 이전 판은 이 응답을
    간헐적으로 전송 오류(`error sending request`)로 받아, 객체는 저장됐는데도 seal 이 실패하고 버전이 draft 로 남았습니다(다시 seal
    하면 이미 올린 파일을 건너뛰어 대개 통과했습니다). 샤드 내용이 다른 버전과 같은 경우 — 예: fork 한 뒤 annotation 을 거의 바꾸지
    않고 seal — 에 걸립니다. 이제 해시를 보낸 업로드가 전송 오류로 끝나면 같은 키를 확인해 해시가 같을 때만 성공으로 보고, 다르면
    이전처럼 실패합니다. 실제 cas 에서 같은 내용을 20 번 다시 올리는 시험이 수정 전 19 번 실패, 수정 후 20 번 모두 성공이었습니다.
    서버 이미지 `0.1.23`~`0.1.27` 에 있던 결함입니다.

**마이그레이션** — 둘입니다(035·036). **이 버전은 마이그레이션 035·036 을 추가하며, 수동 절차 없이는 이미지 `0.1.27` 이하로
롤백할 수 없습니다**(이전 이미지는 기동을 거부합니다). 롤백 가능한 하한은 이 버전의 이미지(`0.1.29`)입니다. 수동 절차(두 표 DROP 과
`_sqlx_migrations` 의 두 행 삭제)는 `SELECT NOT EXISTS (SELECT 1 FROM instance_overrides)` 가 참일 때만 쓸 수 있고 README
「되돌리기」에 있습니다. **참이 아니면 되돌리지 않습니다** — 표식이 사라지면 그룹 단위로 고친 샘플을 이전 이미지가 옛 형식으로
읽어 고치지 않은 그룹이 빕니다. 그때는 올리기 전의 DB 스냅샷(`pg_dump`) 복원이 유일한 수단입니다.

- `035_instance_overrides` — **영향받는 테이블**: 신규 `instance_overrides`(샘플·버전·그룹 키 표식, 기본키와 인덱스 하나),
  FK 가 가리키는 `dataset_versions`. `samples` 에는 FK 를 두지 않습니다.
- `036_dataset_group_kinds` — **영향받는 테이블**: 신규 `dataset_group_kinds`(dataset·그룹 키·종류), FK 가 가리키는 `datasets`.
- **예상 소요시간**: 둘 다 새 표만 만들고 기존 행을 훑거나 채우지 않아 행 수와 무관하게 즉시입니다. FK 때문에 `dataset_versions`·
  `datasets` 에 SHARE ROW EXCLUSIVE 락을 잠깐 잡습니다. seal 이 쥐는 락과는 충돌하지 않지만 그 표들의 쓰기와는 충돌하며,
  `lock_timeout` 3 초 안에 잡지 못하면 실패하고 파드가 재기동해 다시 시도합니다. Recreate 로 교체하면 옛 파드가 모두 내려간 뒤에
  돌므로 이 경합이 거의 없습니다. 남으면 nexus 밖의 긴 트랜잭션입니다(`pg_stat_activity`).

**설정 키** — 둘입니다.
- 서버: `explorer.draft_bulk_read_enabled`(env `NEXUS__EXPLORER__DRAFT_BULK_READ_ENABLED`, 기본 `true`). values
  `explorer.draftBulkReadEnabled`(기본 `true`)가 `false` 일 때만 env 를 주입합니다. 동작은 동작 변경 6.
- 차트: `strategy`(기본 `{}`, 렌더하지 않음 = 쿠버네티스 기본 RollingUpdate). Deployment `spec.strategy` 로 그대로 렌더하고, type 이
  Recreate 이며 `rollingUpdate` 를 적지 않으면 `rollingUpdate: null` 을 더합니다.

**호환성**
- **이 판은 Recreate 로 교체합니다**(맨 위 **운영 조치**).
- SDK 는 올리지 않아도 됩니다. `nx.Mask`·`ds.set_assets`·draft `to_df`·`fingerprint`·draft 대량 읽기 헤더는 SDK `0.1.24` 이상입니다.
  옛 SDK 는 헤더를 붙이지 않으므로 `explorer.draftBulkReadEnabled=false` 에도 막히지 않습니다. `ses.pull()`·`ds.samples()` 는 서버
  값을 그대로 돌려주므로 어느 SDK 판에서도 `mask` 구성요소가 보입니다.
- 이 판의 변경은 아니지만 0.3.19 의 8 번에 빠진 설명입니다. `GET .../schema` 에서 한 번 `float` 로 관측된 meta 숫자 필드는 이후 값이
  정수만 남아도 `float` 로 남습니다. 관측 기록은 dataset 단위로 쌓이기만 하고 샘플·버전을 지워도 지워지지 않으며, dataset 을 지울
  때만 함께 사라집니다(label·component 관측과 같은 방식).
- 이미 annotation 에 `"type": "mask"` 를 넣어 둔 dataset 은 이 판부터 그 구성요소가 세션에 나가고, CVAT 에서 지우면 지워집니다.
  위 형식이 아니면 보내지 않고 경고하며 보존합니다.
- 직접 모드로 고친 샘플은 적재 때의 annotation 을 잃습니다(동작 변경 2). 적재 때의 annotation 을 다른 버전에서 다시 써야 하면
  고치기 전에 fork 하거나 clone 합니다(fork 한 뒤에는 그 샘플을 읽는 버전이 둘이라 그룹 단위로 씁니다).
- 마스크가 많은 dataset 은 `ds.samples()` 한 페이지(최대 1,000 장)에 annotation 이 인라인이라 응답이 커지고, seal 은 샤드 하나
  (`NEXUS__INGEST__ANNOTATION_SHARD_SIZE`, 기본 10,000 샘플)의 annotation 을 메모리에서 만들므로 이 값을 낮춥니다(values 키가 없어 `extraEnv` 로 줍니다, values 의
  `resources` 주석). 서버에 마스크 크기 상한은 넓이 5,000 만 화소 하나입니다. 세션 생성은 마스크마다 이미지 넓이(높이 × 너비)
  바이트의 비트맵을 잠깐 잡고(1080p 약 2 MB, 마스크를 하나씩 처리), 보낼 때까지 런 수 × 8 B 를 쥡니다(잡음이 많은 마스크일수록
  런이 많습니다). 「가져오기」도 픽셀 비교에 마스크당 비트맵 둘을 잠깐 잡습니다.

## 0.3.22

image: `int2jieun/nexus-server:0.1.26` → `int2jieun/nexus-server:0.1.27`
digest: `sha256:847ffea11c2f14d8a5501691c9ab641034f288dd038e0e4d2a48792e7bb29ca4`

**동작 변경** — CVAT 편집 세션의 「가져오기」(`POST /annotation-sessions/{session_id}/import`, SDK `ses.pull()`)가 CVAT 트랙을
들입니다. 이전 판은 프레임별 도형만 들이고 트랙은 개수만 `warnings` 에 남기고 버렸습니다.

1. **들이는 트랙은 rectangle·polygon·polyline·skeleton 입니다.** 키프레임과 그 사이 보간 프레임을 프레임마다 인스턴스 하나로
   들입니다(구성요소는 차례로 `bounding_box`·`polygon`·`polyline`·`keypoint_2d`). 보간은 CVAT `v2.78.0` 이 작업자 화면에 그리는
   규칙(`TrackManager`)과 같게 계산합니다. `outside` 인 프레임과 task 에서 삭제한 프레임에는 인스턴스를 만들지 않습니다.
   **한 트랙은 모든 프레임에서 같은 인스턴스 `id` 와 같은 `track_id` 입니다.**
2. **`track_id` 는 nexus 가 발급합니다.** 버전과 샘플 `meta.sequence_id` 의 쌍 안에서 0 부터(이미 있는 `track_id` 가 있으면 그
   최댓값 다음부터) 매기고, 같은 CVAT 트랙은 다음 「가져오기」에서도 같은 값을 받습니다. CVAT 화면의 트랙 번호(`#id`)가 아니며, CVAT
   자동 주석으로 만든 트랙도 같습니다. 발급한 번호는 그 세션의 트랙 기록 표(아래 **마이그레이션**)에 남습니다. 번호에는 빈칸이
   생길 수 있습니다(트랙 삭제 등). 적재·`PATCH` 로 넣는 `track_id` 는 발급과 겹치는지 보지 않습니다.
3. **시퀀스 하나에 들지 않는 트랙은 들이지 않습니다.** 트랙이 지나는 프레임(이 버전에 링크된 샘플) 중 `meta.sequence_id` 가
   서로 다르면(`mixed_sequence`), 또는 하나라도 없거나 비었거나 문자열이 아니면(`missing_sequence`) 그 트랙 전체를 들이지 않고
   트랙 id·사유·프레임 범위를 `warnings` 에 남깁니다. CVAT 에서 시퀀스 경계에서 트랙을 끊으면 들어옵니다. 이전 「가져오기」에서
   들인 트랙이면 기존 인스턴스는 지우지 않고 보존합니다. 트랙 형식 오류·세션 생성 뒤 CVAT 에서 더한 라벨·`track_id` 가 정수 범위를
   넘음 등 다른 사유로 들이지 못한 트랙도 같습니다. 이 버전에 링크된 샘플이 아닌 프레임은 판정에서 빼고 건너뜁니다.
4. **들이지 않는 트랙 종류가 있습니다.** points(skeleton 이 아닌 점)·ellipse·cuboid·mask 트랙은 들이지 않고 종류별 개수를
   `warnings` 에 한 줄로 남깁니다(이전 판의 「CVAT 트랙 N개는 들이지 않았다」 줄을 대신합니다). 모든 프레임이 `outside`·삭제
   프레임인 트랙은 작업자가 지운 것으로 보고 그 인스턴스를 지우며 개수를 한 줄 남깁니다.
5. **이미 있는 인스턴스를 이어받습니다.** 두 번째 세션에서는 `track_id` 가 있는 인스턴스도 프레임별 도형으로 나갑니다. 작업자가
   그 도형들을 CVAT 에서 트랙으로 합치면 새 인스턴스를 만들지 않고 원래 인스턴스의 `id`·`track_id` 를 잇습니다. 근거는 둘입니다.
   - 트랙의 속성에 기존 인스턴스의 `nexus_instance_id` 가 남아 있을 때(주석 파일을 다시 올린 경우 등). 값이 둘 이상이면(기존 트랙
     둘을 합친 경우) `track_id` 가 작은 쪽을 잇고 합쳐진 id 를 `warnings` 에 적습니다.
   - CVAT 화면의 합치기(Merge)는 속성을 비웁니다. 그때는 키프레임의 좌표가 그 프레임에서 사라진 원래 도형과 같으면(좌표 0.5 px,
     회전 0.01° 안, polygon·polyline 은 꼭짓점 수까지) 그 인스턴스를 잇습니다. 키프레임 하나만 맞아도 됩니다. 서로 다른 인스턴스가
     맞거나, 맞은 인스턴스가 트랙이 지나는 다른 프레임에 일반 도형으로 남아 있으면(그 프레임에서 트랙의 구성요소가 사라진 경우는
     제외) 잇지 않고 새 `id`·`track_id` 를 발급하며 `warnings` 에 남깁니다.
   - 어느 쪽이든, 이을 인스턴스의 `track_id` 가 프레임마다 엇갈리거나 같은 세션의 다른 트랙(CVAT 에서 나눈 조각)이 그 인스턴스를
     이미 이었으면 잇지 않고 새 `id`·`track_id` 를 발급합니다. 이을 `track_id` 를 같은 시퀀스에서 다른 인스턴스의 트랙이 쓰고
     있으면 `id` 만 잇고 `track_id` 는 새로 발급합니다. 원래 인스턴스에 `track_id` 가 없으면 `id` 를 잇고 `track_id` 를 발급합니다.
     어느 경우든 `warnings` 에 남깁니다(마지막 경우는 제외).
6. **트랙에서 나온 구성요소에 `keyframe`(bool)이 생깁니다.** 그 프레임이 CVAT 트랙의 키프레임이면 `true`, 보간·복사 프레임이면
   `false` 입니다. skeleton(`keypoint_2d`)은 부모나 점 중 하나라도 그 프레임에서 키프레임이면 `true` 입니다. 트랙 구성요소는
   「가져오기」마다 이 값을 다시 씁니다. 일반 도형에서 나온 구성요소에는 이 필드를 만들지 않고, 이미 있는 값은 건드리지 않습니다.
   GT 스키마(`nexus.sample@1.0.0`)의 `bounding_box`·`polygon`·`polyline`·`keypoint_2d` 에 선택 필드로 선언되어, 인스턴스 필터의
   구성요소 속성(`{"component": {"type": "bounding_box", "attributes": {"keyframe": {"type": "include", "value": ["true"]}}}}`)
   으로 키프레임만·보간만 거를 수 있습니다. 인스턴스 공통 필드(`id`·`label`·`track_id`·`confidence`)는 바뀌지 않습니다.
7. **트랙 라벨을 다른 그룹의 라벨로 바꾸면** 옛 그룹의 인스턴스를 지우고 새 그룹에 같은 `id`·`track_id` 로 만들며 `warnings` 에
   남깁니다. 시퀀스(`meta.sequence_id`)를 고친 뒤 다시 「가져오기」하면 그 트랙의 `track_id` 를 새 시퀀스에서 다시 발급하고 옛
   번호 → 새 번호를 `warnings` 에 남깁니다. CVAT 응답에 같은 트랙 id 가 두 번 오면 앞의 것만 들입니다.
8. **job 경계.** `cvat.segmentSize` 가 0 보다 크면 CVAT 이 트랙을 job 마다 따로 저장해, job 경계를 지나는 물체가 두 트랙이 됩니다.
   nexus 는 이 둘을 합치지 않고 두 `track_id` 로 들이며, 앞 트랙이 job 끝에서 끝나고 다음 job 첫 프레임에서 같은 라벨의 트랙이
   시작하면 `warnings` 에 「job 경계에서 갈린 한 물체일 수 있다」를 남깁니다.
9. **응답 필드 둘.** 「가져오기」 응답과 세션의 `last_import` 에 `imported_tracks`(들인 트랙 수)·`rejected_tracks`(들이지 못한
   트랙 수, 사유는 `warnings`)가 늘 실립니다(트랙이 없으면 `0`). 이전 판이 저장한 `last_import` 를 읽으면 두 값은 `0` 입니다.
   트랙이 없는 세션의 「가져오기」는 이 두 필드 외에 바뀌지 않습니다.

세션 생성(nexus → CVAT)은 바뀌지 않습니다. `track_id` 가 있는 인스턴스도 이전과 같이 프레임별 도형으로 나갑니다.

**마이그레이션** — 하나입니다(034). **이 버전은 마이그레이션 034 를 추가하며, 이미지 `0.1.26` 이하로 롤백할 수 없습니다**
(이전 이미지는 기동을 거부합니다). 롤백 가능한 하한은 이 버전의 이미지(`0.1.27`)입니다. 되돌리려면 `_sqlx_migrations` 에서 034 행을
지우거나 올리기 전의 DB 스냅샷(`pg_dump`)을 복원해야 합니다.

- `034_annotation_session_tracks` — **영향받는 테이블**: 신규 `annotation_session_tracks`(세션의 CVAT 트랙 id → 인스턴스 id·
  `sequence_id`·`track_id`, 인덱스 하나), FK 가 가리키는 `dataset_versions`·`annotation_sessions`. 세션을 지우거나 버전을 지우면
  행이 함께 지워집니다.
- **예상 소요시간**: 새 표만 만들고 기존 행을 훑지 않아 행 수와 무관하게 즉시입니다. FK 때문에 `dataset_versions`·
  `annotation_sessions` 에 SHARE ROW EXCLUSIVE 락을 잠깐 잡습니다. seal 이 쥐는 락과는 충돌하지 않지만 그 표들의 쓰기와는 충돌하며,
  `lock_timeout` 3 초 안에 잡지 못하면 실패하고 파드가 재기동해 다시 시도합니다.

**설정 키** — 없음.

**호환성**
- **교체 중에는 「가져오기」를 하지 마십시오.** 트랙을 들인 세션을 이전 판(`0.1.26` 이하) 파드가 「가져오기」하면, 이전 판은 트랙을
  읽지 않으므로 트랙에서 나온 인스턴스를 「CVAT 에서 지워졌다」로 보고 지웁니다. 034 가 이전 이미지의 새 기동은 막지만, 교체
  중 이미 떠 있는 이전 판 파드는 막지 못합니다.
- CVAT 에서 주석 파일을 다시 올리면 CVAT 트랙 id 가 바뀝니다. 올린 파일의 트랙에 `nexus_instance_id` 속성이 남아 있으면 같은
  인스턴스를 잇고(동작 변경 5), 없으면 기존 인스턴스가 지워지고 새 `id`·`track_id` 로 다시 생깁니다.
- `track_id` 의 유일성은 한 버전 안의 `(sequence_id, track_id)` 입니다. fork 한 두 버전에서 각각 「가져오기」하면 같은
  `(sequence_id, track_id)` 가 서로 다른 물체일 수 있습니다.
- `cvat.segmentSize` 가 0 보다 크면 job 경계를 지나는 물체가 두 `track_id` 로 들어갑니다(동작 변경 8). 트랙을 쓰는 세션은
  `cvat.segmentSize` 를 비워(기본) job 하나로 만드십시오.
- SDK 는 바뀌지 않습니다. `ses.pull()` 은 서버 응답을 그대로 돌려주므로 어느 SDK 판에서도 `imported_tracks`·`rejected_tracks` 가
  보입니다. 요구하는 최소 SDK 판은 없습니다.

**운영 조치** — 이 판으로 교체하는 동안 CVAT 세션의 「가져오기」(`ses.pull()`)를 멈추고, 모든 파드가 `0.1.27` 이 된 뒤 다시
시작하십시오.

## 0.3.21

image: `int2jieun/nexus-server:0.1.25` → `int2jieun/nexus-server:0.1.26`
digest: `sha256:9ef895893840e96c4c2fa9f447974f65525727ee48f24acda6c949c430f5e640`

**정정** — `0.3.19` 마이그레이션 절의 예상 소요(샘플 약 180 만 행에서 네 마이그레이션 합 약 11 초)와 「030 이 `samples` 전수에
비례」는 맞지 않았습니다. 030 은 샘플마다 meta 를 펼쳐 키마다 다시 계산하므로 소요가 샘플 수만이 아니라 샘플당 meta 키 수와 meta
크기에 따라 늘고, 샘플 약 6,700 만 행인 DB 에서 12 시간 안에 끝나지 않았습니다. 이미 그 교체에서 멈췄다면 README 「기동
마이그레이션이 길어질 때」의 절차로 030·032 를 기동에서 넘기고 기동 뒤에 채울 수 있습니다.

**동작 변경** — 아홉입니다. 6~9 는 CVAT 편집 세션입니다.

1. **dataset 이름 정확히 일치 필터.** `GET /datasets` 와 `GET /datasets/count` 가 쿼리 파라미터 `name_exact` 를 받습니다. 이름이
   정확히 같은(대소문자 구분) dataset 만 고르고, 이름은 유일하므로 결과는 0 개나 1 개입니다. `name`(부분 검색)과 함께 주면 둘 다
   겁니다. `name` 의 부분 검색은 역슬래시를 이스케이프로 읽어 역슬래시가 든 이름을 찾지 못하지만 `name_exact` 는 찾습니다. `name`
   의 동작은 바뀌지 않습니다.
2. **explorer projection(`fields`).** `POST /datasets/{dataset_id}/versions/{version}/samples/explorer` 가 본문의 `fields`
   (`"meta.<키>"`·`"tags"`·`"split"`·`"sample_id"` 중 최대 32 개)를 받으면 행 전체 대신 `{"sample_id": .., "<필드>": 값}` 만
   돌려줍니다. 필터·정렬은 행 전체와 같습니다.
   - `"meta.<키>"` 의 `<키>` 는 meta 의 최상위 키 하나입니다(`meta.a.b` 는 키 `a.b`). 키가 없거나 meta 가 객체가 아니면 `null` 입니다.
   - 이 모드의 `limit` 상한은 10,000(기본 100)입니다.
   - **응답이 `limit` 보다 짧아도 끝이 아닙니다.** 행마다 값 텍스트와 `sample_id` 를 더한 크기의 합이 약 8 MiB 를 넘는 행부터 다음
     페이지로 넘깁니다. 마지막 페이지에는 응답 헤더 `X-Nexus-Page-End: 1` 이 붙고, 없으면 마지막 `sample_id` 를 `cursor` 로
     이어 받으십시오. **이 모드에서 `offset` 으로 다음 페이지를 넘기면(`offset += limit`) 잘린 행을 건너뜁니다** — 다음 페이지는
     `cursor` 로 잇습니다.
   - 모르는 필드·중복·`include_annotations: true` 와 함께 주면 `400` 입니다. `fields` 가 없거나 `null` 이거나 빈 목록이면
     종전과 같습니다.
3. **dataset 통째 삭제.** `DELETE /datasets/{dataset_id}?confirm_dataset_name=<데이터셋명>` 이 dataset 의 버전을 하나씩 버전
   삭제(`DELETE /datasets/{dataset_id}/versions/{version}`)와 같은 규칙으로 지우고, 마지막 버전과 함께 dataset 이 지워집니다. 응답은
   `{"dataset_id", "versions_deleted": [버전…], "samples_deleted", "cas_objects_deleted"}` 입니다.
   - `confirm_dataset_name` 은 sealed 버전이 없어도 **늘 필수**입니다(틀리거나 비면 `400`). `delete_cas` 의 기본값(`false`, CAS
     object 보존)과 뜻은 버전 삭제와 같습니다.
   - 지우기 전에 이 순서로 보고, 걸리면 아무것도 지우지 않습니다: 이름(`400`) → `viewer`·로봇 계정(`403`) → sealed 버전이 있는데
     `role=admin` 이 아님(`409`) → seal 이 진행 중인 버전(`409`) → 열린 CVAT 편집 세션(`409`, 9).
   - **dataset 전체로는 원자적이지 않습니다.** 버전 하나씩 지우므로, 도중에 오류가 나거나 그 사이 다른 요청이 seal·세션을 새로
     시작하면 그 버전에서 멈추고 그때까지 지운 버전은 지워진 채로 남습니다. 다시 호출하면 남은 버전부터 지우고, 이미 다
     지워졌으면 `404` 입니다. 지우는 동안 버전이 세 번 다시 읽어도 계속 생기면 `409` 입니다.
   - 버전이 하나도 없는 dataset 도 지웁니다. 단 버전 없이 샘플만 남아 있으면 `409` 로 지우지 않습니다 — 버전을 하나 만들어 그
     버전을 지우면 샘플까지 정리됩니다.
4. **기동 마이그레이션 동안 잠금 세션을 로그에 남깁니다.** 기동 10 초 뒤부터 마이그레이션이 끝날 때까지 60 초마다, 마이그레이션
   잠금을 쥐었거나 기다리는 DB 세션을 `마이그레이션 잠금 세션 pid=… granted=… state=… wait_event=… client_addr=… application_name=…
   xact_secs=… query_secs=… query=… blocked_by=…` 한 줄씩으로 남깁니다. 「마이그레이션이 오래 도는 중」과 「앞서 죽은 컨테이너가 남긴
   세션이 잠금을 쥐어 기다리는 중」을 로그로 가를 수 있고, `blocked_by` 는 그 세션을 막고 있는 세션의 pid 입니다. 읽는 법과 남은
   세션의 정리는 README 「기동 마이그레이션이 길어질 때」에 있습니다. 마이그레이션이 10 초 안에 끝나면 줄이 없습니다. 이 조회는
   기동 중에만 돌고 연결 하나를 잠깐 씁니다.
5. **스냅샷 잔여 점검 명령.** `nexus-server reconcile-snapshots` 가 manifest 버킷의 `annotations/`·`manifests/` 를 훑어 어느
   sealed 버전도 가리키지 않는 객체의 수·크기·회수 상한을 JSON 으로 보고합니다. 아무것도 지우지 않고, 서버로 뜨지 않으며,
   실행 중인 파드에 `kubectl exec` 로 돌립니다. 실행하는 동안만 서버 키에 manifest 버킷(`cas.defaultBucket` 뒤에 `-manifests`)의
   `ListObjects` 가 필요합니다. 실행 조건·읽는 양·결과 읽는 법은 README 「스냅샷 잔여 점검」에 있습니다. 인자 없이 기동하는
   서버의 동작은 바뀌지 않습니다.
6. **`extra_labels` 로 점(skeleton) 라벨을 만듭니다.** 세션 생성 요청의 `extra_labels` 항목에 `components: ["keypoint_2d"]` 와
   점 이름 목록 `keypoints` 를 주면, 고른 샘플에 점이 하나도 없어도 skeleton 라벨 `{group}/{label}/kp` 를 만듭니다.
   ```json
   {"group": "face", "label": "person", "components": ["keypoint_2d"],
    "keypoints": ["l_eye", "r_eye", "nose"], "component_key": "FACE_KP"}
   ```
   - `keypoints` 의 순서가 점 번호이고 CVAT 의 점 이름입니다. `keypoint_2d` 를 주었는데 `keypoints` 가 없거나 빈 목록이면 `400`
     이고, 점 이름이 비었거나(공백뿐 포함)·앞뒤에 공백이 있거나·겹치거나·64 자를 넘어도 `400` 입니다. 점은 1,000 개까지입니다.
     CVAT 라벨 이름(`{group}/{label}/kp`, 도형 라벨은 `{group}/{label}`)이 64 자를 넘어도 `400` 입니다.
   - `component_key` 는 그 라벨로 CVAT 에서 새로 그린 점이 들어갈 구성요소 키입니다. 생략하면 `keypoint_2d` 이고, 영문·숫자·`_`·
     `-` 만 받습니다. `id`·`label`·`track_id`·`confidence` 는 `400` 입니다. `keypoint_2d` 없이 `keypoints`·`component_key` 만 주어도
     `400` 입니다. 같은 그룹에서 그 키를 다른 타입의 구성요소가 쓰고 있으면 세션 `warnings` 에 남깁니다.
   - 연결선은 고른 샘플의 `meta.keypoint_info[<component_key>].edges` 가 있으면 그것으로 그립니다. 반영에는 영향이 없습니다.
   - 고른 샘플에 그 (group, label) 의 점이 이미 있으면 종전처럼 그 점으로 skeleton 을 만들고, 요청의 `keypoints`·
     `component_key` 는 세션 `warnings` 에 한 줄을 남기고 무시합니다. 같은 (group, label) 의 skeleton 이 `extra_labels` 에 두 번
     있으면 첫 번째만 쓰고 `warnings` 에 남깁니다.
   - **`components` 의 뜻이 바뀝니다.** 이전 판은 이 값을 읽지 않고 항목마다 도형 라벨을 만들었습니다. 이 판부터
     `["keypoint_2d"]` 만 주면 도형 라벨 없이 skeleton 만 만들고, 도형 타입(`bounding_box`·`polygon`·`polyline`)을 함께 주면 둘 다
     만듭니다. 생략하거나 모르는 값만 주면 종전처럼 도형 라벨 하나이고, 모르는 값은 세션 `warnings` 에 남습니다.
   - **세션에서 새로 그린 점의 구성요소 키가 바뀝니다.** 이전 판은 「가져오기」에서 nexus 신원이 없는 skeleton 을 늘
     `keypoint_2d` 로 들였습니다. 이 판부터는 그 라벨의 키 — 고른 샘플의 점에서 만든 skeleton 이면 그 점의 구성요소 키, 6 의
     skeleton 이면 `component_key` — 로 들여, 자동 주석 결과가 기존 점과 같은 구성요소로 모입니다. 같은 (group, label) 에 점
     구성요소가 둘 이상이면 어느 쪽인지 정할 수 없어 종전대로 `keypoint_2d` 로 들이고 세션 `warnings` 에 남깁니다. 이전 판이 만든
     세션, 그리고 롤링 교체 중 이전 판 파드가 「가져오기」를 처리한 경우도 종전대로 `keypoint_2d` 입니다.
   - 고른 샘플의 그룹·라벨·점 이름이 64 자를 넘어 CVAT 이 받지 않을 때는 CVAT project 를 만들기 전에 그 이름들을 적고 세션이
     `failed` 가 됩니다(이전 판은 CVAT 의 오류 페이지로 실패했습니다).
7. **세션의 CVAT 프레임 순서가 요청 순서입니다.** 이전 판은 `sample_ids` 의 순서와 무관하게 `sample_id` 내림차순으로 붙여,
   차례로 적재한 영상 프레임이 CVAT 에서 역순이 되었습니다. 이 판부터 `sample_ids` 순서(같은 id 가 두 번 있으면 처음 자리)가
   CVAT 프레임 순서입니다. 이미 만든 세션의 프레임 순서는 바뀌지 않습니다.
8. **「가져오기」가 CVAT 트랙을 버릴 때 `warnings` 에 남깁니다.** 「가져오기」는 이전 판과 같이 프레임별 도형만 들이고 트랙
   (키프레임·보간 프레임)은 들이지 않습니다. 이전 판은 이를 서버 로그에만 남겼고, 이 판부터 응답 `warnings` 에
   「CVAT 트랙 N개는 들이지 않았다 …」 한 줄을 남깁니다. 함께, 원본에 `visibility` 가 없던 점을 손대지 않고 「가져오기」하면
   `visibility` 가 새로 생기며 `updated_components` 로 세던 것을 고쳤습니다(이전 판에서도 값은 모두 「보임」이었습니다). CVAT 에서
   새로 그린 점은 이전과 같이 늘 `visibility` 를 적습니다.
9. **열린 CVAT 편집 세션이 있는 버전은 지우지 않습니다.** 버전 삭제(`DELETE /datasets/{dataset_id}/versions/{version}`)와 3 의
   dataset 삭제가, 그 버전에 `creating`·`open` 세션이 있으면 `409` 로 거절하고 세션 id 를 적습니다. 이전 판은 세션 행을 함께
   지워 CVAT project 가 남고, 아직 들이지 않은 작업자 편집이 함께 사라졌습니다. 세션을 닫거나(`close`) 지운 뒤 다시 부르십시오.
   함께, 버전 삭제가 행을 지운 뒤 CAS 정리 판정에서 DB 오류를 만나면 `500` 을 내던 것을, 그 객체를 남기고(지표
   `nexus_cas_delete_failures_total{kind="asset"}`) 성공으로 돌려주게 고쳤습니다 — 이전 판은 지워진 버전을 실패로 보고했습니다.

**마이그레이션** — 없음. 롤백 안전 — 이미지 `0.1.25` 로 되돌리면 1~9 가 이전 동작으로 돌아갑니다. 이 판부터 기존 행을 훑어 채우는
일(백필)은 정합성에 필요한 것이 아니면 기동 마이그레이션에 넣지 않습니다. 이 판에는 그런 마이그레이션이 없고, 이미 발행된 030·032 는
바꾸지 않습니다.

**설정 키** — 없음.

**호환성** — SDK `0.1.23` 의 `Dataset.load_or_create`·`nx.dataset_exists` 가 1 을, `ds.values()`·필터를 건 `ds.distinct()`·
`ds.shuffle()` 이 2 를, `nx.delete_dataset` 이 3 을 씁니다. 1·2 는 이전 서버에서도 SDK 결과가 같습니다(역슬래시가 든 이름의
`nx.dataset_exists` 가 `True` 로 바로잡힌 것만 다릅니다. 이전 서버는 `name_exact`·
`fields` 를 무시하고, SDK 는 종전 방식으로 받습니다). 3 은 이전 서버에서 `405` 입니다. 6 의 `keypoints`·`component_key` 는 SDK 가
`extra_labels` 를 그대로 보내므로 어느 SDK 판으로도 씁니다 — 이전 서버는 두 필드를 무시하고 6 의 「이전 판」 동작을 합니다.

**운영 조치** — 권장. nexus-server 의 DB 사용자에 `client_connection_check_interval` 을 걸어 두면 컨테이너가 죽을 때 그 연결의
마이그레이션 질의와 잠금 대기가 DB 에 남지 않습니다(`ALTER ROLE <사용자> SET client_connection_check_interval = '10s'`,
PostgreSQL 14 이상). 효과와 한계는 README 「기동 마이그레이션이 길어질 때」에 있습니다.

## 0.3.20

image: `int2jieun/nexus-server:0.1.24` → `int2jieun/nexus-server:0.1.25`
digest: `sha256:ae50c9780b94625ef5d35f815feb9a60085718b7e9dbb4b4372a52cef864a9f1`

**정정** — `0.3.19` 동작 변경 4 의 seal 샤드 송신량 「약 1.5~2 MB」는 한 번 잰 값이었습니다. 같은 측정을 네 번 되풀이하니
샤드당 64 KB~2 MB 로 실행마다 달랐습니다. 2 MB 이하이고 샤드 크기에 따라 늘지 않는다는 것은 그대로입니다.

**동작 변경** — 여섯입니다. 2·3·6 은 CVAT 연동과 바깥 HTTPS 연결, 4·5 는 seal 과 끊긴 요청의 관측입니다.

1. **비밀번호 재설정 일회용 링크.** 경로 셋을 더합니다.
   - `POST /api/v1/admin/users/password-reset-links`(관리자) — 본문 `{"email", "expires_in_hours"}`, `expires_in_hours` 는 1~72 이고
     필수입니다(없으면 `422`, 범위 밖이면 `400`). `201` 에 `{email, token, expires_at}` 를 돌려주며 토큰 평문은 이 응답에만 나옵니다.
     대상이 superuser 면 `403`, 로봇이면 `400`, 없는 계정이면 `404` 입니다.
   - `POST /api/v1/auth/password-reset/inspect` — 본문 `{token}`, `200` `{email, expires_at}`.
   - `POST /api/v1/auth/password-reset/complete` — 본문 `{token, new_password}`, `204`. 로그인은 하지 않습니다.
   - 위 둘은 인증 없이 부르고 본문은 4 KiB 까지입니다(넘으면 `413`). 판정 실패(없음·이미 씀·만료·대상 부적격)는 모두 `400`
     `{"error": "reset link invalid", "code": "reset_link_invalid"}` 하나이고 사유는 요청 로그의 `reset_error` 에만 남습니다. 유효한
     링크라도 새 비밀번호가 규칙(8 자 이상)에 맞지 않으면 `code` 없는 `400` 이고 링크는 소모되지 않습니다.
   - 링크는 사용자당 하나입니다. 다시 발급하거나, 임시 비밀번호 재설정(`password-reset`)이나 본인 비밀번호 변경을 하면 이전 링크는
     무효입니다.
   - **재설정 뒤에도 그 사용자의 기존 토큰은 만료(`jwt.ttl_hours`, 기본 24 시간)까지 유효합니다.**
2. **CVAT 에 넘기는 이미지 URL 에 서명합니다(presigned GET).** 세션을 만들 때 CVAT 의 `remote_files` 로 보내는 CAS 객체 URL 에
   서버 키(`NEXUS__CAS__KEY_ID`)로 SigV4 query 서명을 붙입니다. `anonymousGet: false` 인 cas 에서도 CVAT 이 이미지를 받습니다.
   끄는 설정은 없습니다.
   - 만료는 `cvat.imageUrlExpirySecs`(기본 3600 초)입니다. 2100 초보다 작거나 604800 초(7 일)보다 크면 그 경계로 맞추고 기동 로그에
     경고합니다(기동은 됩니다). 하한은 CVAT 첨부 대기(30 분)에 여유 5 분을 더한 값입니다.
   - 서명은 그 객체 하나에만 통합니다. 서명을 다른 key 에 붙이면 `403` 입니다.
   - cas 가 `anonymousGet: false` 면 서버 키에 이미지 버킷의 `GetObject` 권한이 있어야 합니다(아래 **호환성**).
   - 익명 GET 을 여는 cas(`anonymousGet: true`)에서는 동작이 바뀌지 않습니다. cas 는 서명된 GET 도 익명으로 통과시키고, 서명이
     틀리거나 만료된 GET 은 `cas_anonymous_get_total{reason="signed_invalid"}` 로만 셉니다.
   - API 응답의 `image_url`·`thumbnail_url` 은 바뀌지 않습니다(서명 없음).
   - **서명한 URL 은 CVAT 쪽에 서명째로 남습니다** — CVAT DB(`engine_remotefile.file`)와 CVAT import 워커 로그(`Downloading: <URL>`).
     그것을 볼 수 있는 사람은 만료 전까지 그 객체 하나를 받을 수 있고, 같은 자리에 서버 키의 key id 가 `X-Amz-Credential` 로
     남습니다. secret 은 남지 않습니다. cas 요청 로그에는 `X-Amz-Signature=***` 로 가려져 남고, CVAT 의 smokescreen 로그에는
     호스트(`requested_host`)만 남습니다.
   - **CVAT project 를 만들기 전에 거부하는 샘플이 둘 생깁니다.** 세션이 `failed` 가 되고 `error` 에 샘플 id 와 사유가 실리며, CVAT
     에는 project 가 생기지 않습니다.
     - 서명한 URL 이 1024 자를 넘는 샘플. CVAT 이 첨부 URL 을 1024 자까지 저장합니다. 서명이 약 260 자(key id·region 길이에
       따라 다름)를 더하므로 이전 판에서 통하던 긴 key 가 막힐 수 있습니다(한글은 한 글자가 9 자입니다).
     - URL 의 마지막 경로 조각(파일 이름)이 같은 샘플이 둘 이상인 세션(`a/000001.png` 와 `b/000001.png`). CVAT 이 파일 이름으로
       내려받으므로 이전 판에서도 CVAT 쪽에서 첨부가 실패했을 경우입니다. 이 판은 project 를 만들기 전에 실패시킵니다. 세션을
       나눠 만드십시오. URL 전체가 같은 샘플의 거부도 project 를 만들기 전으로 앞당겨졌습니다.
3. **추가로 믿을 CA 파일과 CVAT 링크 주소.** 서버 설정 넷(`auth.oidc.issuers[].caFile`·`cvat.caFile`·`cvat.publicUrl`·
   `cvat.imageUrlExpirySecs`, 만료는 위 2)은 모두 선택이고, 앞의 셋을 주지 않으면 OIDC·CVAT 연결과 링크는 이전과 같습니다.
   차트는 CA 를 담는 `caCerts` 를 더합니다(아래 **설정 키**).
   - `auth.oidc.issuers[].caFile` — 그 발급자의 JWKS 조회에만 더해 믿을 CA(PEM, 여러 장 가능). 이미지의 기본 신뢰 저장소를
     대체하지 않고 더합니다. JWKS 를 가져올 때마다 파일을 읽으므로 파일이 바뀌면 다음 가져오기부터 반영됩니다(파드 재시작
     불필요). 다시 가져오는 데는 최소 간격이 있습니다 — 가져오기에 실패한 뒤에는 5 초, 가져온 뒤 모르는 `kid` 의 토큰이 와서
     다시 가져올 때는 60 초입니다. 읽지 못하면 그 조회만 실패해 `503`(`IdP 의 JWKS 를 가져오지 못했습니다`)이고 로그는
     `JWKS 조회 실패` 입니다.
     **빈 문자열(공백만 포함)은 서버 기동 실패이고 차트는 렌더 실패입니다.** 키 이름은 `caFile` 입니다(`ca_file` 로 적으면 모르는
     키라 아무 신호 없이 무시됩니다).
   - `cvat.caFile` — CVAT 호출에 더해 믿을 CA. 기동 때 한 번 읽으므로 바꾸면 파드를 다시 띄워야 합니다. **비었거나 없거나 PEM 이
     아니면 기동은 되고 CVAT 연동만 꺼집니다** — 경고 한 줄(`[cvat] 클라이언트를 만들지 못해 CVAT 연동을 켜지 않는다 … reason=<사유>`),
     annotation session 엔드포인트 `503`, `creating` 세션 정리도 돌지 않습니다. `GET /api/v1/admin/config-effective` 의
     `cvat.usable` 이 `false` 이고 `cvat.disabled_reason` 에 사유가 실립니다.
   - CVAT 연동이 꺼져 있을 때(`[cvat]` 설정이 없는 배포 포함) annotation session 엔드포인트의 `503` 본문이 바뀌었습니다:
     `CVAT 연동이 꺼져 있습니다 — 사유는 GET /api/v1/admin/config-effective 의 cvat.missing_fields·cvat.disabled_reason 에 있습니다`.
   - **루트 CA 를 반드시 넣으십시오.** 발급 CA 한 장만으로는 검증이 루트에 닿지 않아 실패합니다(아래 실측). 서버가 발급 CA 를
     체인에 실어 보내면 루트 한 장으로 되고, 둘 다 넣어도 됩니다.
   - `cvat.publicUrl` — 작업자 링크(세션의 `cvat_url`)의 주소. 비면 `cvat.baseUrl` 이고 끝의 `/` 는 뗍니다. API 호출은 늘
     `cvat.baseUrl` 로 합니다. 이미 만든 세션의 `cvat_url` 은 DB 에 저장된 값이라 바뀌지 않습니다.
   - `config-effective` 에 `cvat.public_url`·`cvat.image_url_expiry_secs`(맞춘 뒤 값)·`cvat.ca_file`·`cvat.disabled_reason` 과 OIDC
     항목의 `ca_file` 이 늘었습니다. `cvat.usable` 은 `missing_fields` 가 비고 `disabled_reason` 이 없을 때만 `true` 입니다.
   - CAS 연결(`cas.baseUrl`)은 이 기능의 대상이 아닙니다. 사내 CA 서명 https 면 `caCerts` 에 해시 이름(`openssl x509 -hash -noout`
     의 출력 + `.0`)으로 넣고 `extraEnv` 로 `SSL_CERT_DIR=/etc/nexus/ca` 를 주면 같은 ConfigMap 으로 됩니다.
4. **버전 응답에 seal 진행 여부가 실립니다.** 버전을 돌려주는 응답(조회 `GET /datasets/{id}/versions/{v}`·목록
   `GET /datasets/{id}/versions`·설명 수정 `PATCH`·버전 생성 `POST /datasets/{id}/versions`·`POST /subsets/{id}/version`)에서,
   draft 버전의 seal 이 지금 어느 파드에선가 도는 중이면 `"seal_in_progress": true` 와 그 seal 의 시작 시각 `seal_started_at` 이
   있습니다. 진행 중이 아니면 두 키 모두 없습니다(기존 응답 모양 그대로).
   - seal 요청이 앞단 프록시의 읽기 타임아웃으로 응답 전에 끊겨도 seal 은 끝까지 돕니다(`0.1.21` 부터). 응답을 못 받은 화면은 이
     필드로 「잠그는 중」과 「잠금 전」을 가르고, `status` 가 `sealed` 가 될 때까지 다시 조회하면 됩니다.
   - 판정은 seal 이 쥐는 DB advisory 잠금(`pg_locks`)이라 파드와 무관합니다. seal 이 실패하거나 파드가 죽으면 잠금이 함께 풀려
     「진행 중」이 남지 않습니다.
   - `seal_started_at` 은 seal 잠금 트랜잭션의 시작 시각입니다. seal 을 도는 파드가 다른 DB 사용자로 접속했고 nexus 의 DB 사용자에게
     `pg_read_all_stats` 가 없으면 이 키만 빠집니다.
5. **지표 셋을 더합니다**(`/_internal/metrics`, `metrics.token` 이 있을 때).
   - `nexus_seal_total{result}` — 끝난 seal 누적. `result` 는 `completed`·`failed` 이고 둘 다 0 부터 나옵니다. `seal_busy`·
     `seal_in_progress`·`already_sealed` 로 거절된 요청은 seal 을 시작하지 않았으므로 세지 않습니다.
   - `nexus_seal_duration_seconds{result}` — 끝난 seal 의 소요 히스토그램. 구간은 1·5·10·30·60·120·300·600·1200·1800·3600 초입니다.
     요청이 끊긴 seal 도 끝날 때 기록하므로 앞단 프록시의 읽기 타임아웃을 이 분포에 맞춰 정할 수 있습니다. 첫 seal 이 끝나기
     전에는 시리즈가 없습니다.
   - `nexus_http_requests_cancelled_total{method, endpoint}` — 응답 전에 클라이언트(또는 프록시)가 연결을 끊은 요청 누적.
     이런 요청은 `axum_http_requests_total` 에 잡히지 않습니다(응답을 만들 때 세기 때문). `endpoint` 는 그 지표와 같은 규칙(라우트
     템플릿, 매칭되지 않으면 `unmatched`)이라 같은 라벨로 맞춰 볼 수 있습니다. 첫 끊김 전에는 시리즈가 없습니다. 로그 줄
     `요청이 취소됐다` 는 그대로 남습니다.
   - `axum_http_requests_*` 의 이름·라벨·구간은 바뀌지 않습니다.
6. **CVAT import 의 「인스턴스 N 건 스킵(… 그룹이 배열 아님 5)」 경고가 더 이상 나오지 않습니다.** 이전 판은 import 로 반영한 샘플마다
   이 경고를 냈습니다. annotation 이 아닌 샘플 필드(`sample_id`·`split`·`tags`·`created_at`·`image_url`·`thumbnail_url`)를 반영
   대상에 함께 넣어 그룹으로 센 것이고, 이 필드들은 annotation 으로 쓰이지 않아 데이터가 바뀌거나 빠진 일은 없습니다. 태그가 있는
   샘플은 같은 경고에 `object 아님 <태그 수>` 가 붙었습니다. 이제 이 경고는 반영 중 실제로 버려진 인스턴스가 있을 때만 나옵니다.

**실측 — CA 파일**

루트 CA → 발급 CA → 서버 인증서로 서명한 HTTPS 서버 하나가 JWKS 와 CVAT 을 흉내 냈습니다(서버는 서버 인증서와 발급 CA 를
체인으로 보냄). 컨테이너에 `SSL_CERT_FILE`·`SSL_CERT_DIR` 은 없습니다. OIDC 는 JWKS 에 없는 `kid` 의 토큰으로 두드려
`401`(`auth_error="unknown key id"`)이면 JWKS 를 가져와 검증한 것이고, `503` 이면 가져오지 못한 것입니다. CVAT 흉내 서버는
로그인에 `405` 를 돌려주므로 세션 `error` 가 `CVAT login 실패: 405` 면 TLS 연결이 된 것입니다. 두 OIDC 항목에 같은 `caFile` 을 붙였습니다.

| `caFile`·`cvat.caFile` 내용 | 사설 CA JWKS | 공개 CA JWKS(googleapis) | CVAT |
|---|---|---|---|
| 없음 | `503` | `401` 가져옴 | 연결 실패 |
| 루트 + 발급 CA | `401` 가져옴 | `401` 가져옴 | 연결(`405`) |
| 발급 CA 만 | `503` | `401` 가져옴 | 연결 실패 |
| 루트만 | `401` 가져옴 | `401` 가져옴 | 연결(`405`) |

| `cvat.caFile` | 기동 | 세션 생성 | `config-effective` 의 `cvat.disabled_reason` |
|---|---|---|---|
| `/no/such` | 성공, 경고 한 줄 | `503` | `CA 파일 /no/such 를 읽지 못했다: No such file or directory (os error 2)` |
| `""`(env 로 직접 줄 때 — 차트는 빈 값이면 렌더하지 않음) | 성공, 경고 한 줄 | `503` | `CA 파일 경로가 비어 있다` |
| PEM 아닌 파일 | 성공, 경고 한 줄 | `503` | `CA 파일 <경로> 에 PEM 인증서가 없다` |

OIDC `caFile: " "` 은 기동 실패(exit 1)였습니다. 실행 중인 컨테이너 안에서 `caFile` 파일을 바꾼 결과는 아래와 같습니다. 조회 실패
뒤 5 초는 다시 조회하지 않고, 가져온 뒤 모르는 `kid` 의 재조회는 60 초에 한 번입니다.

| 시점 | 파일 | 사설 CA JWKS |
|---|---|---|
| 기동 직후 | 발급 CA 만 | `503` |
| 루트 + 발급으로 바꾼 직후 | 루트 + 발급 | `503`(실패 뒤 5 초 안) |
| 그 6 초 뒤 | 루트 + 발급 | `401` 가져옴 |
| 발급 CA 만으로 되돌린 직후 | 발급 CA 만 | `401`(가져온 키) |
| 그 62 초 뒤 | 발급 CA 만 | `503` |
| 루트 + 발급으로 되돌리고 6 초 뒤 | 루트 + 발급 | `401` 가져옴 |

**실측 — CVAT `v2.78.0` 세션 왕복**

CVAT `v2.78.0`(서비스 계정은 일반 `user` 그룹 계정), cas `0.1.33`(`anonymousGet: false`), 이 판의 서버 빌드. CVAT 은 smokescreen
허용 주소(`SMOKESCREEN_OPTS=--allow-address=…`)로 cas 에 닿습니다. 이미지 넷(PNG 셋·JPEG 하나, 그중 하나는 key 가
`t10/한글 폴더/한글 사진 01.png`)을 한 세션으로 보냈습니다.

| 항목 | 결과 |
|---|---|
| 서명 없는 GET | `403` |
| 세션 생성 → `open` | 첫 확인(4 초 뒤)에 `open`. cas 의 서명 GET 4 건 모두 `200`(smokescreen 경유, 다른 세션 한 번 더 같은 결과) |
| frame 이름(`GET /api/tasks/{id}/data/meta`) | key 의 파일 이름 그대로, query 가 섞이지 않음: `한글 사진 01.png`·`000003.jpg`·`000002.png`·`000001.png` |
| frame 순서 | nexus 가 보낸 순서(샘플 id 내림차순, explorer 순서)와 같음 |
| CVAT API(`PATCH /api/tasks/{id}/annotations?action=update`)로 박스 하나 수정 → `import` | `updated_samples: 1`, `updated_components: 1`, nexus annotation 의 `rect` 가 `[0.0333…, 0.1, 0.5, 0.5]` 로 반영 |
| `close` | `200`, `closed` |
| 세션의 `cvat_url` | `cvat.publicUrl` + `/tasks/{id}` |
| 파일 이름이 같은 두 샘플(`t10/a/000001.png`·`t10/b/000001.png`) | `failed`, CVAT project 수 변화 없음 |
| key 에 한글 85 자를 넣어 서명 전 URL 이 813 자인 샘플 | `failed`(서명 뒤 1074 자), CVAT project 수 변화 없음 |
| CVAT import 워커 로그 | `Downloading: <서명째 URL>` |
| CVAT DB `engine_remotefile.file` | 서명째. ASCII key 는 서명 전 51 자 → 312 자 |
| cas 요청 로그 | `X-Amz-Signature=***`, `key_id` 는 그대로 |
| smokescreen 로그(`CANONICAL-PROXY-DECISION`) | `requested_host` 만, 경로·query 없음 |
| 워커 로그의 URL 을 그대로 다시 요청 | `200`. 같은 서명을 다른 key 에 붙이면 `403` |

**마이그레이션** — 하나입니다(033). **이 버전은 마이그레이션 033 을 추가하며, 적용되면 이미지 `0.1.24` 이하로 롤백할 수 없습니다**
(이전 이미지는 기동을 거부합니다). 되돌리려면 올리기 전의 DB 스냅샷(`pg_dump`)을 복원해야 합니다.

- `033_password_reset_tokens` — **영향받는 테이블**: 신규 `password_reset_tokens`, FK 가 가리키는 `users`. `users` 에 잠깐 잠금을
  잡으며 `lock_timeout` 3 초 안에 잡지 못하면 실패하고 파드가 재기동해 다시 시도합니다.

**설정 키** — 다섯입니다(동작 변경 2·3). 모두 비우면(기본) 서버 기본값으로 돕니다. 이 다섯을
비워 둔 배포에서도 동작 변경 2(이미지 URL 서명·첨부 전 거부)는 적용됩니다.

- `caCerts`(기본 `{}`) — 키가 파일 이름, 값이 PEM 입니다. 비어 있지 않으면 ConfigMap `<fullname>-ca` 를 만들어 `/etc/nexus/ca` 에
  디렉터리째 읽기 전용으로 마운트합니다(`subPath` 를 쓰지 않는 설계라 kubelet 이 갱신할 것이나 ConfigMap 교체 뒤 갱신은
  시험하지 않았습니다). 아래 둘이 이 안을 가리킵니다. 같은 CA 면 한 번만 넣습니다.
- `auth.oidc.issuers[].caFile` — 예: `/etc/nexus/ca/sso-ca.pem`.
- `cvat.caFile`(`""`), `cvat.publicUrl`(`""`), `cvat.imageUrlExpirySecs`(`""`, 서버 기본 3600) — 비면 env 를 렌더하지 않습니다.
- **렌더가 실패하는 경우가 둘 늘었습니다**: `caFile`(OIDC 항목·CVAT)이 `/etc/nexus/ca/` 아래를 가리키는데 `caCerts` 에 그 이름의
  키가 없을 때, OIDC 항목의 `caFile` 이 비었을 때(공백만 포함). 그 밖의 경로(직접 마운트한 파일)는 검사하지 않습니다.
- `cvat.user` 의 설명을 고쳤습니다. CVAT 서비스 계정은 일반 계정이면 됩니다(superuser 불필요, CVAT `v2.78.0` 의 `user` 그룹 계정으로
  세션 생성·import·close 를 확인했습니다).

**호환성**
- cas: cas 가 `anonymousGet: false` 면 **서버 키(Secret 의 `NEXUS__CAS__KEY_ID`)가 CVAT 으로 보낼 이미지 버킷에서 `GetObject` 를
  할 수 있어야 합니다.** 서명은 이 키의 권한으로 검사되므로, 없으면 cas 가 CVAT 의 이미지 요청을 거부합니다. 적재 때 CAS HEAD 를 하지 않는 서버 기본값(`ingest.verify_assets = false`)으로 돌던 배포는 이 권한을 쓴
  적이 없을 수 있습니다. presigned GET 은 cas `0.1.33` 에서 확인했습니다.
- CVAT: `v2.78.0` 에서 확인했습니다. smokescreen 이 cas 주소를 허용해야 하는 것은 이전과 같습니다.
- CVAT organization(`cvat.organization`): `v2.78.0` 에서 superuser·staff 가 아닌 계정만으로 확인했습니다(아래 표).
  - **서비스 계정(`cvat.user`)은 그 organization 의 `supervisor` 이상이어야 합니다.** `worker` 면 project 생성(`POST /api/projects`)이
    `403` 이라 세션이 `failed` 입니다. `supervisor` 와 `maintainer` 는 세션 생성·import·close·삭제의 결과가 같았습니다.
  - **작업자가 세션의 `cvat_url`(task 페이지)로 들어가려면 `maintainer` 이상이어야 합니다.** `worker` 는 배정되지 않은 task 의
    조회가 `403` 이고, job 에 배정돼도 task 조회(`GET /api/tasks/{id}`)는 `403` 입니다(job 경로는 `200`). `cvat_url` 은 task
    페이지만 가리킵니다.
  - `cvat_url` 에는 organization 표시가 없습니다. task 조회는 요청의 organization 이 아니라 task 의 organization 으로 판정되어,
    `maintainer` 작업자가 organization 을 지정하지 않고 조회해도 `200` 이고 응답에 그 organization 이 실립니다. 브라우저의
    organization 화면 전환은 확인하지 않았습니다.
  - annotation 쓰기(task·job `PATCH`, task `PUT`)는 organization 헤더가 있든 없든 `200` 이었습니다.

  | 계정 · organization 역할 | 호출 | 결과 |
  |---|---|---|
  | 서비스 계정 · `supervisor` | nexus 의 CVAT 호출 전부(로그인·project/task 생성·이미지 첨부·annotation 조회·삭제) | 실패 0 건, 세션 왕복 성공 |
  | 서비스 계정 · `worker` | `POST /api/projects` | `403`, 세션 `failed` |
  | 작업자 · `maintainer` | `GET /api/tasks/{id}`·job 목록·annotation 조회·수정(organization 지정 없음) | `200`, 수정이 nexus import 에 반영 |
  | 작업자 · `worker`, 배정 없음 | task·job·annotation 조회 | `403` |
  | 작업자 · `worker`, job 에만 배정 | `GET /api/tasks/{id}` / job 경로 | `403` / `200` |

## 0.3.19

image: `int2jieun/nexus-server:0.1.23` → `0.1.24`
digest: `sha256:2505c608fc1d2a696e239d5846bedfff9a1b7d329e257c43de9fa1b93c3f15c7`

**동작 변경** — 열둘입니다. 1~5 는 seal 스냅샷의 저장 위치와 삭제, 6~12 는 meta·샘플 수·집계입니다.

1. **seal 스냅샷의 CAS key 가 버전 id 와 내용 해시를 담습니다.** 이 판이 seal 하는 버전부터 아래 key 에 씁니다. 이미 sealed 인
   버전의 스냅샷은 옮기지 않고 이전 key 에 그대로 둡니다.

   | 객체 | key |
   |---|---|
   | 샤드 NDJSON | `annotations/shards/{버전 id}/{순번 6 자리}-{blake3}.ndjson` |
   | shard manifest | `annotations/{dataset_id}/{버전 id}/{blake3}.manifest.json` |
   | 메인 manifest | `manifests/{dataset_id}/{버전 id}/{blake3}.json` |

   이전 판의 key 는 버전 이름(manifest)이나 내용 해시만(샤드)으로 만들어져 다른 버전과 위치를 공유할 수 있었습니다. SDK 는
   shard manifest 의 `url` 을 따라가므로 SDK 쪽 변경은 없습니다.
2. **seal 이 CAS 에 쓰는 스냅샷 객체를 쓰기 전에 DB(새 표 `dataset_version_objects`)에 기록합니다.** 실패했거나 파드 종료로
   중단된 seal, 같은 버전의 seal 경합에서 진 쪽이 남긴 객체(끝나지 않은 seal 의 잔여)는 그 버전의 다음 seal 이 성공한 뒤 지우고,
   그 전에 버전을 지우면 버전 삭제가 지웁니다(경합에서 진 쪽은 끝날 때 바로 지웁니다). seal 도중 버전이 지워지면 그 seal 이 쓴
   객체를 지우고 `404` 입니다. clone job 이 실패해 대상을 롤백할 때도 대상 버전의 잔여를 지웁니다.
3. **버전 삭제가 지우는 스냅샷 객체.**

   | 객체 | `delete_cas=false` | `delete_cas=true` |
   |---|---|---|
   | 끝나지 않은 seal 의 잔여 | 지웁니다 | 지웁니다 |
   | 이 판이 seal 한 버전의 스냅샷 | 남깁니다 | 샤드 본문까지 지웁니다 |
   | `0.1.23` 이하가 seal 한 버전의 스냅샷 | 남깁니다 | 그 버전의 manifest 둘만 지우고, 다른 버전과 공유될 수 있는 샤드는 남깁니다 |

   첫 행은 「`delete_cas=false` 는 CAS 를 건드리지 않는다」의 예외입니다. 그 객체는 어떤 sealed 버전도 가리키지 않고, 샘플 에셋과
   sealed 스냅샷에는 해당하지 않습니다. 지우지 못한 객체는 `nexus_cas_delete_failures_total{kind="snapshot"}` 에 셉니다.
4. **seal 은 다른 버전과 내용이 같은 샤드도 자기 key 로 다시 올립니다**(이전 판은 같은 내용이 있으면 건너뛰었습니다). 본문 해시를
   `x-cas-hash` 로 함께 보내므로 cas 가 같은 내용을 가지고 있으면 본문을 다 받기 전에 응답하고, 저장 공간은 cas 의 중복 제거로
   늘지 않습니다. 루프백 측정(cas `0.1.33`)에서 샤드 크기와 무관하게 샤드당 송신이 약 1.5~2 MB 였고, 운영 네트워크에서는 버퍼
   크기에 따라 다를 수 있습니다. 같은 버전의 seal 재시도는 이미 올린 샤드를 HEAD 로 확인해 건너뜁니다.
5. **같은 dataset 의 두 버전이 내용이 같아도 `shard_manifest_hash` 가 다릅니다**(샤드 URL 에 버전 id 가 들어갑니다). 이전 판은
   변경 없이 fork 한 버전을 seal 하면 원본 버전과 같았습니다. `manifest_hash` 는 이전 판에서도 버전마다 달랐고, 같은 버전·같은
   내용이면 같다는 성질은 그대로입니다.
6. **적재 본문의 선택 필드 `dataset_id`.** `/ingest`·`/ingest/batch` 의 item 에 `dataset_id` 가 있으면 그 id 의 dataset 을 쓰고
   이름(`dataset`)은 무시합니다. 없는 id 는 `404` 이고 dataset 을 새로 만들지 않습니다(`/ingest/batch` 에서는 그 item 만 `404`).
   이름이 바뀐 dataset 에 응답을 못 받은 요청을 같은 `idempotency_key` 로 다시 보내도 처음 결과가 돌아옵니다. `dataset_id` 가
   없으면 이전과 같습니다. 멱등 키의 해시 규칙은 바뀌지 않습니다.
7. **일괄 meta 쓰기 경로 둘.** 권한은 `editor` 이상(로봇 포함), sealed 버전은 `409` 입니다.
   - `PATCH /datasets/{dataset_id}/versions/{version}/samples/meta` — 본문 `{"items": [{"sample_id", "meta"}]}`, 샘플마다 다른
     값을 top-level 키 단위로 병합합니다(값 `null` 은 그 키 삭제). 요청당 최대 10,000 건이고 한 트랜잭션이라 하나라도 거절되면
     아무것도 쓰지 않고 `400` 에 `code: "meta_write_rejected"` 와 `rejected: [{sample_id, reason}]` 를 싣습니다(`reason` 은
     `not_found`·`meta_not_object`).
   - `PATCH .../samples/meta/by-filter` — 본문 `{"filter", "meta"}`, explorer 와 같은 필터에 걸린 샘플 전부에 같은 값을 씁니다.
     걸린 수가 10,000 건을 넘으면 `?confirm=<걸린 수>` 가 필요하고 다르면 `409` 입니다(`POST .../samples/explorer/count?exact=true`
     의 값과 같습니다). `filter.sample_ids: []` 는 필터 없음(버전 전체)입니다.
   - 두 경로 모두 본문의 바깥 키와 items 항목에 모르는 키가 있으면 `422` 입니다. 안쪽 `filter` 객체는 explorer 와 같은 규칙입니다.
8. **`GET .../schema` 의 meta 타입.** 관측만 된 숫자 필드가 `float` 하나에서 `int`(정수만 관측)·`float`(실수가 한 번이라도 관측)로
   나뉩니다. 배열·객체만 관측된 필드는 `meta_schema.fields` 가 아니라 새 목록 `meta_schema.other_fields` 에 실립니다(`list`·
   `object`, 섞이면 `any`, 선언 컨테이너는 선언 그대로). `other_fields` 는 항상 있습니다(없으면 빈 배열). **`float` 를 기대하던
   클라이언트는 `int` 를 받을 수 있습니다.**
9. **meta 필터 `exclude`.** `{"type": "exclude", "value": [...]}` 는 그 값을 가진 샘플을 빼고 **그 키가 없는 샘플은 남깁니다**.
   문자열은 텍스트, 숫자·불리언은 값으로 비교합니다. 선언 `string`·`enum` 필드와 선언되지 않은 키가 받고, 그 밖의 선언 필드
   (`int`·`float`·`datetime`·`bool` 등)에는 `400` 입니다. explorer·facet 개수·subset·일괄 태그·`keypoint-info`·by-filter 쓰기에 모두 걸립니다 — 필터로
   쓰는 경로에 걸면 그 키가 없는 샘플까지 대상입니다.
10. **선언 스칼라 필드의 「값 없음」.** 선언 `int`·`float`·`string`·`enum`·`datetime` 필드가 `{"type": "ternary", "none": true}` 를
    받아 키가 없거나 값이 `null` 인 샘플을 고릅니다. 이 필드에서 `true`·`false` 를 켜면 `400` 입니다. 이전 판은 이 필드들의 `ternary`
    가 전부 `400` 이었습니다.
11. **sealed 버전의 샘플 수 `sample_count`.** seal 이 끝날 때 그 버전의 삭제되지 않은 샘플 수를 저장하고(새 표
    `dataset_version_sample_counts`), 버전 조회·목록·설명 수정·seal 응답의 sealed 버전에 `sample_count` 로 싣습니다. draft
    버전에는 필드가 없습니다. 값은 explorer 개수와 같고 manifest 의 `sample_count`(스냅샷의 수)와는 다를 수 있습니다 — 스냅샷을
    만든 뒤 seal 이 끝나기 전에 지워진 샘플은 스냅샷에만 있습니다. seal 이 끝나기 직전에 같은 버전에 들어간 적재·링크는 저장
    값에서 빠질 수 있습니다(고치는 법은 아래 **운영 조치**). 조회가 실패하면 응답에서 이 필드만 빠집니다.
12. **facet 옵션별 개수의 전수 모드.** `POST .../facets/counts?exact=true` 가 값 종류 100,000 개·50 초까지 셉니다(기본은
    이전처럼 500 개·3 초). 요청 하나가 DB 커넥션을 그 시간 동안 쥡니다. 50 초는 앞단 프록시의 기본 읽기 타임아웃(60 초) 안에
    답하려는 값입니다. Ingress 의 읽기 타임아웃이 50 초보다 짧으면 서버가 `computed: false` 로 답하기 전에 `504` 가 납니다. 숫자 meta 필드는 이전처럼 `400`
    입니다.

**마이그레이션** — 넷입니다(029~032). **이 버전은 마이그레이션 029~032 를 추가하며, 이미지 `0.1.23` 이하로 롤백할 수 없습니다**
(롤백 가능한 하한은 `0.1.24`). 되돌리려면 올리기 전의 DB 스냅샷(`pg_dump`)을 복원해야 합니다.

- `029_dataset_version_objects` — **영향받는 테이블**: 신규 `dataset_version_objects`, FK 가 가리키는 `dataset_versions`.
  `dataset_versions` 를 바꾸지 않고 표만 만듭니다. 큰 fork·subset 실체화가 도는 동안에는 잠금을 3 초 기다린 뒤 실패하고, 파드가
  재기동해 다시 시도합니다.
- `030_meta_field_float_backfill` — **영향받는 테이블**: `dataset_schema_meta_fields`(행 삽입), `samples`(전수 읽기). 삭제되지 않은
  샘플의 meta 를 모두 읽어 관측 행을 다시 채웁니다. 적재·seal 을 막지 않습니다.
- `031_dataset_version_sample_counts` — **영향받는 테이블**: 신규 `dataset_version_sample_counts`, FK 가 가리키는 `dataset_versions`.
  029 와 같은 3 초 잠금 대기입니다.
- `032_sealed_sample_count_backfill` — **영향받는 테이블**: `dataset_version_sample_counts`(행 삽입), sealed 버전의 링크 집계.
  적재·seal 을 막지 않습니다.
- **예상 소요시간**: 샘플 약 180 만 행·sealed 버전 583 개·DB 약 2.3 GB 인 `0.1.23` DB 사본(사본을 막 만들어 캐시가 일부 찬
  상태)에서 기동 로그가 `마이그레이션 완료 applied=4 elapsed_ms=10863` 이었습니다. 030 이 `samples` 전수, 032 가 sealed 버전의
  링크 수에 비례합니다. 기본 startupProbe 예산 600 초 안에서 여유가 있지만, 행 수가 더 많거나 디스크가 느린 배포는 위 로그 줄로
  확인하십시오. 마이그레이션마다 자기 트랜잭션이라 도중에 파드가 죽으면 그 마이그레이션을 처음부터 다시 돕니다.

**설정 키** — 없음.

**호환성**
- cas: 요구하는 cas 판은 바뀌지 않습니다. **서버 키(Secret 의 `NEXUS__CAS__KEY_ID`)가 manifest 버킷의 `annotations/`·`manifests/`
  에서 `PutObject`·`GetObject`·`DeleteObject` 를 할 수 있어야 합니다.** Put 은 seal, Get 은 같은 버전 재시도의 샤드 HEAD(없으면
  매번 다시 올리고 seal 은 성공합니다), Delete 는 버전 삭제와 끝나지 않은 seal 의 잔여 정리가 씁니다. 이 두 접두사에 이 셋 중
  하나라도 deny 를 건 정책이 있으면 거두십시오.
- SDK: 이 판의 서버 기능(6~12)을 쓰는 SDK 는 `0.1.22` 이상입니다. 그 아래 SDK 도 이 서버에서 이전과 같이 동작합니다.

**운영 조치**
- **교체하는 동안 버전 삭제를 미루십시오.** 옛 파드(`0.1.23`)가 이 판이 seal 한 버전을 `delete_cas=true` 로 지우면 샤드와 메인
  manifest 가 CAS 에 남고 DB 기록도 함께 사라져, 다시 찾아 지울 수 없습니다(데이터 손실은 아닙니다). 끝나지 않은 seal 의 잔여가
  있는 draft 를 옛 파드가 지울 때도 같습니다.
- **교체하는 동안 큰 fork·subset 실체화를 미루십시오.** 029·031 이 3 초 잠금 대기에 걸려 새 파드가 재기동을 되풀이합니다.
- **교체 중에만 나는 실패.** 옛 파드에 닿은 요청은 `exclude`·선언 필드 `none` 필터가 `400`, by-filter 쓰기가 `404`, items 쓰기가
  `405`(SDK `0.1.22` 는 샘플별 요청으로 내려갑니다), `exact=true` 가 무시되어 500 개·3 초 기본 모드, 적재의 `dataset_id` 무시(이름으로
  찾거나 만듦)입니다. 옛 파드가 seal 한 버전은 이전 key 형식이 되고 `sample_count` 가 없습니다.
- **교체가 끝난 뒤** 옛 파드가 seal 한 버전의 `sample_count` 를 채우려면 아래 SQL 을 한 번 돌리십시오(032 와 같은 문장, 멱등).
  이미 있는 행은 바뀌지 않으므로, 저장 값이 explorer 개수와 다른 버전(위 동작 변경 11)은 그 버전의 행을
  `DELETE FROM dataset_version_sample_counts WHERE dataset_version_id = '<버전 id>'` 로 지운 뒤 돌립니다.

  ```sql
  INSERT INTO dataset_version_sample_counts (dataset_version_id, sample_count)
  SELECT v.dataset_version_id, count(s.sample_id)
  FROM dataset_versions v
  LEFT JOIN dataset_version_samples dvs ON dvs.dataset_version_id = v.dataset_version_id
  LEFT JOIN samples s ON s.sample_id = dvs.sample_id AND s.is_deleted = FALSE
  WHERE v.status = 'sealed'
  GROUP BY v.dataset_version_id
  ORDER BY 1
  ON CONFLICT DO NOTHING;
  ```

  교체 중 옛 파드가 받은 실수 meta 값은 `int` 로 보일 수 있습니다. 그 필드를 `float` 로 받아야 하면 교체 뒤 030 과 같은 문장을
  돌립니다(`samples` 전수 읽기, 아래).

  ```sql
  INSERT INTO dataset_schema_meta_fields (dataset_id, field, value_type)
  SELECT DISTINCT s.dataset_id, k, v.t
  FROM samples s,
       LATERAL jsonb_object_keys(
           CASE WHEN jsonb_typeof(s.meta) = 'object' THEN s.meta ELSE '{}'::jsonb END
       ) k,
       LATERAL (VALUES
           (jsonb_typeof(s.meta->k)),
           (CASE WHEN jsonb_typeof(s.meta->k) = 'number' AND strpos(s.meta->>k, '.') > 0 THEN 'float' END)
       ) v(t)
  WHERE s.is_deleted = FALSE
    AND v.t IS NOT NULL
    AND v.t <> 'null'
    AND k ~ '^[A-Za-z0-9_]+$'
  ORDER BY 1, 2, 3
  ON CONFLICT DO NOTHING;
  ```
- **manifest 버킷의 cas 버저닝을 확인하십시오.** 버저닝이 켜진(Enabled) 버킷에서는 DELETE 가 삭제 표시만 만들어 공간이 돌아오지
  않습니다. nexus 는 버저닝을 설정하지 않고, cas 의 기본은 꺼짐입니다.

## 0.3.18

image: `int2jieun/nexus-server:0.1.21` → `0.1.23`
digest: `sha256:db7860d2b8d04a1205470dec1a9dc40e2a3e244f6ca04b9f0a7b87e8a0b6e439`

이 차트는 이미지 `0.1.22` 를 건너뜁니다. `0.1.22` 는 아래 동작 변경 1~3(전역 할당자)만 바꾼 이미지로 따로 발행했습니다
(digest `sha256:baa4f0f2b7270a8958888e815ada2995a762cc29333e7bc4f391b430bbd543e6`). 할당자의 효과를 다른 변경과 섞지 않고 볼 수 있게 하려는 것이고, `0.1.23` 은 그 위에
나머지 변경을 더한 판입니다.

**동작 변경** — 아홉입니다. 1~3 은 이미지 `0.1.22`, 4~9 는 `0.1.23` 의 변경입니다.

1. **전역 할당자가 glibc malloc 에서 jemalloc 5.3.0 으로 바뀝니다.** 설정은 `background_thread:true,dirty_decay_ms:10000,muzzy_decay_ms:10000`
   (cas-server 와 같습니다)이고, 아래 지표를 내기 위해 jemalloc 의 통계 기능을 켠 빌드입니다(cas-server 운영 이미지는 통계를 끈
   빌드입니다). seal 이 끝나고 유휴가 되면 해제된 메모리를 OS 로 돌려줍니다. 측정은 아래 **주의** 에 있습니다.
2. **지표 둘이 더해집니다.** `nexus_jemalloc_allocated_bytes`(할당자가 애플리케이션에 내준 바이트)와
   `nexus_jemalloc_resident_bytes`(할당자가 쥔 물리 페이지). 둘의 차가 대략 할당자가 붙든 몫입니다.
3. 기동 로그에 할당자 한 줄이 더해집니다(아래 **운영 조치** 의 적용 확인).
4. **seal 의 CAS 업로드가 cas 의 커밋 전 해시 대조를 받습니다.** 샤드 NDJSON·shard manifest·메인 manifest 를 올릴 때 본문의
   BLAKE3 를 요청 헤더 `x-cas-hash` 로 함께 보냅니다. cas 는 이 헤더가 있으면 `integrityCheck`(cas 차트) 설정과 무관하게 받은 본문과
   대조하고, 다르면 `400 InvalidDigest` 로 객체를 커밋하지 않습니다. 그때 seal 은 `502` 로 실패하고 버전은 draft 로 남아 다시
   seal 할 수 있습니다(오류 본문에 `code` 는 없습니다). 이전 판은 이 헤더를 보내지 않아, cas 차트 기본값 `integrityCheck: log` 에서는
   전송 중 손상된 본문도 로그만 남기고 커밋됐습니다. 그러면 seal 은 성공하고 기록된 해시와 CAS 의 바이트가 달라 `to_df()` 가
   해시 불일치로 실패했고, 이미 sealed 라 다시 seal 할 수도 없었습니다(nexus 와 cas 사이에서 본문 1 바이트를 바꾸는 프록시로
   두 판을 재현했습니다). 헤더는 SigV4 서명 대상에 넣습니다.
5. **`delete_cas=true` 삭제의 썸네일 규칙.** `thumb/<key>` 를 에셋 role 과 무관하게, **원본 객체 삭제가 성공했을 때만** 지웁니다.
   이전 판은 role 이 `image` 인 에셋의 썸네일만 지웠고(SDK `nx.upload` 는 이미지로 열리는 파일이면 role 과 무관하게 썸네일을
   씁니다 — depth PNG 등), 원본 삭제가 실패해도 썸네일은 지웠습니다. 썸네일이 없는 에셋은 cas 가 `404` 를 주고 성공으로
   처리합니다(9 의 실패 수에 들어가지 않습니다).
6. **샘플·버전 삭제는 요청 연결이 끊겨도 끝까지 돕니다**(`0.3.17` 의 seal 과 같은 구조). 이전 판은 DB 삭제가 커밋된 뒤 CAS
   정리 도중 프록시가 연결을 끊으면 남은 정리가 멈췄고, 그 객체는 다시 정리되지 않았습니다(로컬에서 객체 300 개인 버전을
   `delete_cas=true` 로 지우며 0.3 초에 연결을 끊었을 때 이전 판 83 개 잔존, 이 판 0 개). 끝나면 서버 로그에 `버전 삭제 완료`·
   `버전 삭제 실패`·`샘플 삭제 완료`·`샘플 삭제 실패` 중 한 줄이 남습니다(확인값·권한 거부인 `400`·`403`·`404`·`409` 는 남기지
   않습니다). 파드 교체(SIGTERM) 때 연결이 끊긴 삭제는 기다리지 않고, 연결이 살아 있는 삭제도 `terminationGracePeriodSeconds`
   안에 끝나지 않으면 중단됩니다 — 그때 남은 객체는 다시 정리되지 않습니다.
7. **복제(import·clone) 도중 원본 샘플이 지워지면 복제가 실패합니다.** `POST .../samples/import` 는 요청 전체가 `400` 이고
   아무것도 만들지 않으며, clone job 은 실패로 끝나고 대상이 롤백됩니다. 이전 판은 복제가 원본 에셋을 읽은 뒤 원본이
   `delete_cas=true` 로 지워지면 복제가 성공하고 새 dataset 이 CAS 에 없는 객체를 가리켰습니다. 복제는 원본 샘플 행을 트랜잭션
   끝까지 공유 잠금으로 붙들기 때문에, 그동안(동기 import 는 요청 하나, clone 은 청크 하나) 같은 원본 샘플의 수정(태그·크기
   보정·삭제 등)이 기다립니다.
8. **버전 삭제가 다른 버전에 막 링크된 샘플을 지우던 경합을 고쳤습니다.** 버전 삭제가 지울 샘플(그 버전에만 있는 샘플)을 고른
   뒤 실제로 지우기 전에 다른 버전이 그 샘플을 링크하면, 그 링크까지 함께 지워져 샘플이 그 버전에서 사라졌습니다. 이제 샘플을
   잠근 뒤 다시 고릅니다. 이전 판부터 있던 결함이고 재현 시험으로 확인했습니다.
9. **지표 하나가 더해집니다.** `nexus_cas_delete_failures_total{kind}` — 삭제의 CAS 정리에서 지우지 못하고 남긴 객체 누적입니다.
   `kind` 는 `asset`(샘플 에셋 원본)·`thumbnail`·`snapshot`(sealed 버전의 manifest) 셋이고 셋 다 `0` 부터 냅니다. 이전 판은 로그
   한 줄뿐이었습니다.

**마이그레이션** — 없음. 롤백 안전(`0.1.22` 로 되돌리면 4~9 가, `0.1.21` 로 되돌리면 할당자와 그 지표 둘까지 이전으로 돌아갑니다).
**설정 키** — 없음.

**호환성**
- cas: `x-cas-hash` 대조와 서명 헤더 검증은 cas-server `0.1.13` 이전부터 있어, 요구하는 cas 판은 바뀌지 않습니다. nexus 와 cas
  사이에 요청 헤더를 바꾸거나 지우는 프록시가 있으면 `x-cas-hash` 가 서명 대상이라 seal 업로드의 서명 검증이 실패합니다.
- SDK: 요구 버전은 바뀌지 않습니다.

**운영 조치**
- **적용 확인**: `/_internal/metrics` 에 `nexus_jemalloc_allocated_bytes` 가 있으면 jemalloc 빌드입니다(`0.1.21` 이하에는 없습니다).
  Secret 의 `NEXUS__METRICS__TOKEN` 을 비워 지표 경로가 꺼진 배포는 기동 로그의 다음 한 줄로 확인합니다.
  `opt.background_thread=false` 이면 할당자 설정이 적용되지 않은 것입니다.

  ```
  할당자 jemalloc opt.background_thread=true background_thread=true conf="background_thread:true,dirty_decay_ms:10000,muzzy_decay_ms:10000"
  ```
- **삭제 정리 실패 확인**: `nexus_cas_delete_failures_total` 이 오르면 그 객체는 다시 정리되지 않습니다. bucket·key 는 같은 시각의
  로그 `CAS object 삭제 실패`·`CAS 썸네일 삭제 실패`·`sealed manifest CAS 삭제 실패` 줄에 있습니다.
- **`resources.limits.memory` 는 내리지 마십시오.** 어림식은 `0.3.17` 그대로입니다(아래 **주의**).

**주의**
- **seal 메모리 측정.** 이미지 `0.1.21` 의 소스와, 같은 소스에 할당자만 바꾼 빌드를 같은 빌더(`rust:1-bookworm`
  `sha256:114c7a4425406451c2866b6aafe69fe29b1b298832db1277d411ac73c82d04d6`, rustc 1.99.0)로 만들어 같은 호스트(14 CPU)에서
  쟀습니다. 300,000 샘플·A = 1·CAS key 48 자이고 단위는 MiB 입니다.

  첫 seal(매번 새로 띄운 프로세스, 기동 직후 약 18~22 MiB)의 VmHWM:

  ```
                 1 회     2 회     3 회     샘플당 증가분
  0.1.21         372.3    363.5    373.8    약 1.20 KiB(3 회 평균)
  jemalloc       446.0    463.2    448.3    약 1.47 KiB(3 회 평균)
  ```

  한 프로세스에서 같은 크기의 seal(fork 한 버전)을 열 번 이은 값(VmHWM 은 초기화하지 않음):

  ```
  순서                 1      2      3      4      5      6      7      8      9      10     유휴 60 초 뒤
  0.1.21    VmHWM     374    526    584    717    762    822    832    857    857    857
            VmRSS     226    404    462    595    639    674    710    710    709    710    710 (working set 703)
  jemalloc  VmHWM     439    446    457    457    457    457    459    459    464    464
            VmRSS     254    251    248    237    264    252    253    255    260    261     29 (working set 24)
  ```

  - **첫 seal 의 피크는 jemalloc 이 약 22% 높습니다**(평균 약 370 → 453 MiB).
  - **반복 seal 의 증가가 없어집니다.** 열 번째 피크는 857 → 464 MiB 이고, 첫 회 대비 `0.1.21` 은 2.3 배, jemalloc 은 1.06 배입니다.
    기동 직후 값을 뺀 샘플당 최대 증가분은 약 2.86 → 1.51 KiB 입니다. `0.1.21` 의 2.86 KiB(발행 이미지 2.87 KiB)는 `0.3.17`
    **주의** 의 같은 값(약 2.7 KiB, 이미지 `0.1.20`)보다 커서, `0.1.21` 이하에서 어림식 3 KiB 의 여유는 약 5% 입니다.
  - **유휴로 돌아오면 내려옵니다.** 유휴 60 초 뒤 VmRSS 는 710 → 29 MiB 입니다. 그 시점의 `nexus_jemalloc_allocated_bytes` 는
    2.4 MiB 라 seal 이 쥔 메모리가 남지 않았고, seal 직후의 `resident_bytes`(약 190~230 MiB)는 OS 에 돌려주기 전의 해제분입니다.
  - 발행 이미지 `0.1.21` 을 같은 절차로 한 번 더 재도 열 번째 피크는 858 MiB 입니다.
- **seal 메모리 어림식은 바꾸지 않습니다** — `limits.memory ≥ N × A × 3 KiB + 512 MiB`(`0.3.17` 과 같음). 위 측정으로는 샘플당
  최대 증가분이 약 1.51 KiB 라 2 KiB 까지 내릴 수 있어 보이지만, 측정이 한 호스트(14 CPU)의 것이고 jemalloc 이 메모리를 나눠 쓰는
  arena 의 수는 노드 CPU 수(`limits.cpu` 가 아니라)에 비례해, CPU 가 더 많은 노드에서 반복 seal 의 증가가 다시 나타나지 않는다는
  근거가 아직 없습니다. CPU 수가 다른 노드에서 잰 값이 생기면 조정합니다. 이 판에서는 식의 샘플당 항(3 KiB)이 위 반복 측정의 샘플당 최대 증가분(약 1.51 KiB)의 약 2 배입니다.

## 0.3.17

image: `int2jieun/nexus-server:0.1.20` → `0.1.21`
digest: `sha256:8e90103ec8be05be61ce2f0d0216a7cff04dbecca810acc3a8b93b48e85265fc`

**동작 변경** — 여섯입니다.

1. **seal 에 동시 실행 제한이 생겼습니다.** 아래 표의 `429` 는 seal 을 시작하지 않은 거절이라 다시 보내도 중복되지 않고,
   `Retry-After: 10` 이 붙습니다. 판정은 표의 위에서 아래 순서입니다. 오류 본문에 `code` 가 붙는 것은 이 넷뿐이고
   (`{"error": "...", "code": "..."}`), 그 밖의 오류 응답은 이전과 바이트 단위로 같습니다.

   | `code` | 상태 | 조건 |
   |---|---|---|
   | `already_sealed` | `409` | 이미 sealed 인 버전. 메시지 `already sealed` 는 이전과 같습니다 |
   | `seal_in_progress` | `429` | 같은 버전의 seal 이 어느 파드에서든 진행 중(DB 잠금으로 판정) |
   | `seal_busy` | `429` | 이 파드에서 도는 seal 이 `seal.maxConcurrent`(기본 1)에 찼음 |
   | `seal_key_collision` | `409` | seal 저장 위치가 같은 다른 sealed 버전이 있음(`a/b` 와 `a_b`) |

   이전 판은 같은 버전 seal 두 건이 동시에 들어오면 둘 다 돌아 둘 다 `200` 이었습니다. 상한은 파드마다라 레플리카 2 대면
   전체 2 배이고, 같은 버전의 중복만 파드와 무관하게 막힙니다.

2. **seal 은 요청 연결이 끊겨도 끝까지 돕니다.** 프록시가 응답 대기 상한으로 연결을 끊어 클라이언트가 `504` 를 받아도 seal 은
   계속되므로, 버전 상태를 조회해 sealed 가 됐는지 확인하십시오. 끝나면 서버 로그에 `seal 완료` 또는 `seal 실패` 한 줄이 남습니다.
   연결이 끊긴 seal 은 `axum_http_requests_pending` 에 잡히지 않으므로 진행 중인 seal 수는 새 지표
   `nexus_seal_permits_total` − `nexus_seal_permits_available` 로 봅니다. 파드 교체(SIGTERM) 때 연결이 끊긴 seal 은 기다리지 않고,
   연결이 살아 있는 seal 도 `terminationGracePeriodSeconds`(기본 30, preStop 5 포함) 안에 끝나지 않으면 중단되어 draft 로 남습니다.
   seal 도중 버전이 삭제되면 `500` 대신 `404` 입니다.

3. **manifest 의 에셋 순서가 role 이름순으로 고정됩니다.** 이전 판은 샘플에 에셋이 둘 이상이면 같은 내용을 seal 해도
   `manifest_hash` 가 판마다 달랐습니다. 에셋이 하나뿐인 버전의 manifest 는 바이트가 이전과 같고, 이미 sealed 된 버전은
   바뀌지 않습니다. `0.3.9` 노트의 「이미 sealed 된 버전과 재현성이 같습니다」는 에셋이 하나인 버전에서만 성립했습니다.

4. **CVAT 세션.**
   - 겹침 검사가 준비 중(`creating`) 세션도 봅니다. 세션이 잡은 샘플을 생성 시점에 새 표 `annotation_session_samples` 에 기록해
     검사하고, 같은 버전의 생성은 직렬화됩니다. 이 표에 행이 없는 세션(마이그레이션 027 시점에 준비 중이던 세션, 교체 중
     `0.1.20` 파드가 만든 세션)은 이전처럼 준비 후반부(frame 기록 뒤)부터 잡힙니다.
   - `sample_ids` 에 그 버전에 링크된 삭제되지 않은 샘플이 아닌 id 가 있으면 CVAT 호출 전에 `400` 입니다. 메시지에 id 를 최대
     10 개 나열하고 나머지는 `외 N건` 으로 줄입니다. 이전 판은 `201` 뒤 세션이 `failed` 가 됐습니다. 중복 id 는 하나로 합칩니다.
   - `creating` 세션 정리: 준비 작업이 60 초마다 진행 기록을 남기고, 각 파드가 300 초마다(기동 직후 포함) 그 기록이
     `cvat.staleCreatingSecs` 넘게 멈춘 세션을 `failed` 로 바꿉니다. 이전 판은 기동 때 한 번, 생성 시각 기준이었습니다.
     다른 파드의 살아 있는 준비는 건드리지 않고, 교체로 끊긴 준비는 재기동을 기다리지 않고 정리됩니다.

5. **버전 설명(`description`).**
   - 기록 경로: 버전 생성 본문과 seal 본문의 선택 필드 `description`, 새 `PATCH /datasets/{dataset_id}/versions/{version}`
     (본문 `{"description": ...}`, 키가 없으면 `400`). 문자열 최대 10,000 자, `null`·`""` 은 지움, 권한 `editor` 이상(로봇 포함).
     sealed 버전도 PATCH 로 고칠 수 있습니다(manifest·hash 와 무관).
   - 모든 `DatasetVersion` 응답에 `description` 필드가 더해집니다(없으면 `null`).
   - fork 는 원본 버전의 설명을 복사하지 않고, clone-jobs 는 복사합니다.
   - seal 본문이 없거나 `null`·`{}` 이면 설명은 그대로이고 동작은 이전과 같습니다. 설명은 seal 이 성공할 때만 기록되고, 이미
     sealed 면 `409` 라 적용되지 않습니다. JSON 객체가 아닌 seal 본문(`[]`·문자열·폼 인코딩)과 10,000 자 초과는 seal 시작 전에
     `400` 입니다 — 이전 판은 seal 본문을 읽지 않았습니다.
   - seal 과 버전 PATCH 의 요청 본문 상한은 256 KiB 이고, 넘으면 `413`(본문은 JSON 이 아닌 텍스트)입니다. 다른 경로는 이전처럼
     상한이 없습니다.

**마이그레이션** — 둘입니다(027·028). **이 버전은 마이그레이션 027·028 을 추가하며, 이미지 `0.1.20` 이하로 롤백할 수 없습니다**
(롤백 가능한 하한은 `0.1.21`).

- `027_annotation_session_samples` — **영향받는 테이블**: 신규 `annotation_session_samples`, FK 가 가리키는 `annotation_sessions`·`samples`.
  **예상 소요시간**: `creating`·`open` 세션의 frame 행 수만큼 백필합니다(세션당 샘플 상한 기본 2000). FK 를 만들며 `samples` 에 잡는
  SHARE ROW EXCLUSIVE 락이 마이그레이션 트랜잭션 끝(백필 포함)까지 유지되어 그동안 `samples` 쓰기(적재 포함)가 막힙니다.
  진행 중인 적재(교체 중 옛 파드의 것 포함)·큰 dataset 삭제·clone 롤백 때문에 `lock_timeout` 3 초 안에 락을 얻지 못하면 기동이
  실패하고 재기동 때 다시 시도합니다.
- `028_dataset_version_description` — **영향받는 테이블**: `dataset_versions`(nullable 컬럼 `description` 추가).
  **예상 소요시간**: 행 수와 무관하게 즉시. `lock_timeout` 3 초는 027 과 같습니다.
- **롤백** — 아래 셋을 모두 실행하거나 업그레이드 전 `pg_dump` 스냅샷을 복원합니다. `_sqlx_migrations` 행이 남으면 `0.1.20` 이
  기동을 거부하고, 표·컬럼이 남으면 다시 올릴 때 마이그레이션이 실패합니다. 사라지는 것은 버전 설명과 세션이 잡은 샘플 기록이고,
  `0.1.20` 의 겹침 검사는 frame 표를 봅니다.

  ```sql
  ALTER TABLE dataset_versions DROP COLUMN description;
  DROP TABLE annotation_session_samples;
  DELETE FROM _sqlx_migrations WHERE version IN (27, 28);
  ```

**설정 키**
- `seal.maxConcurrent`(신규, 서버 `seal.max_concurrent`, 환경변수 `NEXUS__SEAL__MAX_CONCURRENT`, 기본 `1`) — 파드당 동시 seal 상한.
  차트 값을 비우면 환경변수를 주입하지 않고 이미지 기본값을 씁니다. `0` 이면 기동이 실패하고, `3` 이상이면 기동 로그에 경고가
  남습니다(기동은 됩니다). `GET /api/v1/admin/config-effective` 의 `seal.max_concurrent` 로 확인합니다.
- `cvat.staleCreatingSecs`(서버 `cvat.stale_creating_secs`, 기본 1800) — 키는 그대로이고 뜻이 바뀝니다(동작 변경 4). 180 미만이면
  180 으로 올려 쓰고 기동 로그에 경고를 남깁니다(기동은 됩니다). `config-effective` 는 올린 뒤의 값을 보여 줍니다.

**호환성**
- SDK `0.1.20` 이상을 쓰십시오. `0.1.19` 이하는 seal 의 `429` 를 8 회(`Retry-After: 10` 이면 약 126~189 초)까지만 다시 보내 앞 seal
  이 그보다 길면 `429` 로 끝나고, `ds.seal(if_sealed="ignore")` 가 `seal_key_collision` 의 `409` 에도 draft 버전을 돌려줍니다.
- SDK `0.1.20` 의 버전 설명 기능은 서버 `0.1.21` 이 필요합니다. `0.1.20` 서버는 seal 본문을 무시해 설명이 저장되지 않고, PATCH 는 `405` 입니다.
- `DatasetVersion` 응답을 추가 필드를 거부하는 스키마로 검증하는 클라이언트는 `description` 을 허용해야 합니다.
- 차트 `0.3.17` 을 이미지 `0.1.20` 이하로 쓰면 `seal.maxConcurrent` 는 조용히 무시됩니다. `config-effective` 에 `seal` 이 없으면 그 상태입니다.
- `0.1.20` 과 `0.1.21` 파드가 섞인 교체 중에는:
  - `0.1.20` 파드로 간 seal 은 상한·같은 버전 잠금을 받지 않습니다.
  - `0.1.20` 파드의 겹침 검사는 frame 표만 봐서, `0.1.21` 파드의 준비 중 세션과 겹치는 세션을 만들 수 있습니다.
  - `0.1.21` 파드의 정리는 진행 기록을 남기지 않는 `0.1.20` 파드의 준비 중 세션을 마지막 갱신 시각(대개 생성 시각) 기준으로 판정해,
    `cvat.staleCreatingSecs`(기본 1800 초) 넘은 것을 `failed` 로 바꿀 수 있습니다. 그 CVAT project 는 그 `0.1.20` 파드가 준비를 마칠 때 지웁니다.

**운영 조치**
- 027 의 락 창(위 **마이그레이션**)에 큰 적재·dataset 삭제·clone 이 겹치지 않는 시각에 올리고, 교체가 끝날 때까지 큰 seal 과 CVAT
  세션 생성을 미루십시오(위 **호환성** 의 교체 중 항목).
- `resources.limits.memory` 를 아래 **주의** 의 새 어림식으로 다시 확인하십시오.
- `seal.maxConcurrent` 는 1~2 로 두십시오. seal 하나는 풀(`database.maxConnections`)에서 최대 둘(잠금 1 + 작업 1)을 적재 몫 밖의
  예약 4 에서 씁니다. 예약 4 는 고정이라 `database.maxConnections` 를 올려도 늘지 않고, 적재가 포화일 때 조회·관리 몫은 상한 1 이면
  2, 2 면 0 입니다(조회·관리 요청이 풀 대기로 실패). 상한을 올리면 `limits.memory` 도 그 수만큼 올리십시오.

**주의**
- **seal 메모리 어림식**: `limits.memory ≥ N × A × 3 KiB + 512 MiB`(N = 가장 큰 버전의 샘플 수, A = 샘플당 에셋 수, seal 하나 기준).
  이전 식(`N × A × 1 KB` 의 3 배)은 폐기합니다. N = 130만이면 A = 1 에서 약 4.2 GiB(한도 5Gi), A = 2 에서 약 7.9 GiB(한도 8Gi)입니다.
  3 KiB 는 이미지 `0.1.20`, A = 1, CAS key 48 자에서 같은 크기의 seal 을 거듭했을 때의 샘플당 증가분(약 2.7 KiB)을 올림한 값이고,
  key 가 길면 더 큽니다. `0.1.21` 은 첫 seal 의 피크가 `0.1.20` 보다 작지만(30만 샘플·A = 1 에서 약 474 → 372 MiB), 같은 크기의
  seal 을 거듭했을 때 기동 직후 값을 뺀 피크 증가분(약 762 MiB, `0.1.20` 은 약 784 MiB)은 그대로라 같은 식을 씁니다.
- **교체 중 커넥션 합**: Postgres `max_connections` ≥ 교체 중 최대 파드 수 × (`database.maxConnections` + 1)이어야 합니다(+1 은 readiness
  전용 커넥션). 이 차트는 교체 전략을 지정하지 않아 쿠버네티스 기본 maxSurge 25%(올림)를 따르고, 종료 중인 파드는 끝날 때까지
  커넥션을 쥐므로 최대 파드 수는 `replicaCount` 1 이면 2, 2 면 4 입니다(`maxConnections` 16 이면 34, 68). 이 버전이 만든 제약은 아닙니다.
- **`idle_in_transaction_session_timeout`**: seal 의 잠금 커넥션은 seal 내내 `idle in transaction` 으로 보입니다(정상). 이 타임아웃이
  seal 보다 짧으면 잠금이 seal 도중 풀려 같은 버전의 seal 이 겹쳐 돌 수 있습니다(sealed 기록은 한 건만 남습니다). 설정한 배포는
  seal 최대 소요보다 길게 두고, 이 상태를 경보하는 모니터링은 seal 마다 울린다는 것을 감안하십시오.
- **seal 은 `dataset_versions` 에 AccessShareLock 을 seal 내내 쥡니다.** 이후 판에서 이 표에 AccessExclusiveLock 을 잡는
  마이그레이션(`ALTER TABLE` 등)은 seal 이 도는 동안 `lock_timeout` 3 초에 걸려, 새 파드가 seal 이 끝날 때까지 재시작합니다. 그런
  판은 seal 이 없는 시각에 올리십시오. 이 판의 028 은 해당하지 않습니다(`0.1.20` 파드는 이 락을 쥐지 않습니다).

## 0.3.16

image: `int2jieun/nexus-server:0.1.19` → `0.1.20`
digest: `sha256:e81b9e0a273da0f582a9c8b8ef4184a6e645e0d475c7f89686f1308ab3bf912b`

**호환성** — **`0.1.19` 이하에서 이 판으로 올리는 교체 한 번은 적재를 멈추십시오.** 롤링 교체 중에는 옛 파드와 새
파드가 함께 요청을 받습니다. SDK `0.1.19` 가 새 파드에서 멱등 지원을 확인한 뒤 다시 보낸 요청이 옛 파드로 가면, 옛
파드는 멱등 키를 모르므로 샘플이 중복됩니다. 아래 마이그레이션 026 의 락 창도 같은 시점입니다. 그 뒤의 교체(0.1.20 →
이후)에는 해당하지 않습니다. 서버가 특정 SDK 버전을 요구하지는 않습니다 — 재전송은 SDK `0.1.19` 이상에서만 동작하고,
옛 SDK 는 지금처럼 동작합니다.

**동작 변경** — 넷입니다.

1. **`/ingest`·`/ingest/batch` 가 선택 필드 `idempotency_key` 를 받습니다.** 1~128 자의 출력 가능한 ASCII(공백 제외)이고,
   벗어나면 그 item 만 `400` 입니다. 같은 dataset 에서 같은 키·같은 내용을 다시 보내면 새로 만들지 않고 기존 결과를
   `replayed: true` 와 함께 돌려줍니다(단건 `/ingest` 는 처음과 같은 `201`). 같은 키에 다른 내용이면 `409`(배치는 item
   의 `status: 409`)이고, 메시지에 처음 요청이 이미 적재됐을 수 있으니 조회해 확인하라는 안내가 붙습니다. 이미 커밋된
   키의 재전송은 CAS 조회(`ingest.verify_assets`)와 sealed 검사보다 먼저 끝나므로, CAS 가 없거나 그 사이 버전이 seal 돼도
   `replayed` 성공입니다. **키가 없는 요청의 성공 응답은 바이트 단위로 이전과 같습니다** — `replayed` 는 `false` 면 싣지
   않습니다. 형식이 틀린 요청은 이전처럼 `422` 지만 오류 문구의 위치 정보(line·column)가 빠지고, 같은 필드가 두 번 오면
   마지막 값을 씁니다(받은 JSON 을 해시하려고 한 번 `Value` 로 읽기 때문입니다).

2. **모든 응답에 헤더 둘이 붙습니다.** `X-Request-Id` — 요청이 보낸 값이 1~128 자 출력 가능한 ASCII 면 그대로, 아니면
   서버가 UUIDv7 을 만듭니다. 요청 로그의 `request_id` 와 같은 값입니다. `X-Nexus-Idempotency: 1` — 멱등 키 지원 표시로,
   SDK `0.1.19` 가 이 헤더를 본 서버에만 `/ingest/batch` 를 다시 보냅니다. 인증 실패 `401`·매칭되지 않은 `404`·
   `/_internal/*` 에도 붙습니다. 프록시가 응답에 `X-Request-Id` 를 스스로 붙이는 구성이면, SDK 가 그 프록시의 `503`·`504`
   를 nexus 가 낸 것으로 보고 기다리지 않습니다(중복은 생기지 않습니다).

3. **SIGTERM·SIGINT 에 graceful shutdown 합니다.** 신호를 받으면 새 연결을 받지 않고, 진행 중인 요청을 끝까지 처리한 뒤
   종료합니다. 서버 쪽 타임아웃은 없고 상한은 `terminationGracePeriodSeconds`(넘으면 SIGKILL)입니다. 이전 판은 컨테이너
   PID 1 이 핸들러 없는 SIGTERM 을 받지 않아, 유예 시간이 끝날 때 SIGKILL 로 처리 중이던 요청이 끊겼습니다. 로그 두 줄이
   남습니다: `종료 신호 수신 — 새 연결을 받지 않는다 signal="SIGTERM"`, `종료 완료 elapsed_ms=<신호부터>`.

4. **백그라운드 작업은 종료를 기다리지 않습니다.** CVAT 세션 생성과 clone job 은 HTTP 연결이 비는 즉시 프로세스와 함께
   끊깁니다(이전 판은 SIGKILL 까지 약 30 초를 더 벌었습니다). 끊긴 clone job 은 기존 주기 정리가 `failed` 로 걷고 대상을
   되돌립니다. **CVAT `creating` 세션은 기동 때 한 번, `cvat.stale_creating_secs`(기본 1800 초)를 넘은 것만 정리합니다** —
   새 파드는 곧바로 뜨므로 끊긴 세션은 다음 재기동까지 `creating` 으로 남습니다. `close`(로봇 토큰 포함)로 잠금을 풀거나
   `DELETE`(사람 계정 `editor` 이상)로 지우고 다시 만들 수 있습니다.

**마이그레이션** — `026_ingest_idempotency`(새 표 `ingest_idempotency`). 기존 행을 스캔하지 않지만, FK 를 만드는 동안
`datasets`·`samples` 에 SHARE ROW EXCLUSIVE 락이 잡혀 그동안 적재 쓰기가 막힙니다. `lock_timeout` 3 초로 끊으므로, 큰
dataset 의 삭제나 clone 롤백이 도는 중이면 기동이 실패하고 그 작업이 끝난 뒤 재기동에서 들어갑니다 — 위 **호환성** 의
적재 멈춤 창에 함께 올리십시오. **롤백**: 026 이 적용된 DB 에서 `0.1.19` 이하 이미지는 기동을 거부합니다. 되돌리려면
`DROP TABLE ingest_idempotency;` 와 `DELETE FROM _sqlx_migrations WHERE version = 26;` 을 함께 실행합니다. 샘플은 그대로이고
멱등 기록만 사라집니다.

**설정 키** — 차트: `preStopSleepSeconds`(기본 `5`). 파드를 종료할 때 SIGTERM 전에 이만큼 기다립니다. 서버가 SIGTERM 에
곧바로 새 연결을 닫게 되면서, Service 엔드포인트·ingress upstream 에서 파드가 빠지기 전에 들어온 요청이 `502` 가 될 수
있어서입니다(SDK 는 다시 보내지만 웹 UI·스크립트는 아닙니다). `terminationGracePeriodSeconds` 에 포함됩니다. `0` 이면
끕니다. **values 에 이 키가 없어도 `5` 로 렌더합니다** — values 를 통째로 바꿔 쓰는 배포에도 들어갑니다. 서버 설정 키
변경은 없습니다.

**운영 조치** — `0.1.19` 이하에서 이 판으로 올리는 교체 한 번은 적재(SDK `flush`·적재 잡)와 큰 dataset 의 삭제·clone 을
멈춘 상태에서 진행하십시오(위 **호환성**·**마이그레이션**). 그 뒤의 교체에는 해당하지 않습니다. `preStopSleepSeconds` 만큼
`terminationGracePeriodSeconds` 안에서 진행 중 요청에 남는 시간이 줄어드므로, 큰 버전의 seal 처럼 오래 걸리는 요청을 교체
중에도 돌리는 배포는 `terminationGracePeriodSeconds` 를 함께 올리십시오.

**주의**
- `ingest_idempotency` 는 멱등 키를 실은 적재의 샘플 수와 1:1 로 자랍니다. 보존 기간은 없고 샘플·dataset 삭제에 따라
  지워집니다(soft delete 는 행을 남기며, 그 샘플의 키가 다시 오면 삭제된 `sample_id` 를 `replayed` 로 돌려줍니다).
- `/ingest/batch` 처리 동안 item 마다 받은 JSON 과 해석한 값을 함께 들고 있어, 배치 처리 중 메모리가 대략 두 배입니다.
  큰 배치를 보내는 배포는 `resources.limits.memory` 여유를 확인하십시오.
- `ingest.verify_assets=true` 인 배포는 cas-server 를 교체하는 동안 새 item 이 `502` 로 실패합니다(서버의 CAS 조회에는
  재시도가 없습니다). 이미 기록된 키의 재전송만 CAS 없이 끝납니다. 기본값(`false`)은 해당하지 않습니다.

## 0.3.15

image: `int2jieun/nexus-server:0.1.18` → `0.1.19`
digest: `sha256:35ea2c75384877f51642d05cfbb45dda22f87006e8aab0e15be48b61c9940aca`

**동작 변경** — 셋입니다.

1. **객체 URL 이 key 를 퍼센트 인코딩합니다.** ASCII 영숫자·`-_.~`·`/` 밖의 문자(공백·한글·`[` `]`·`#`·
   `?`·`+` 등)가 `%XX` 가 됩니다. 이전에는 key 를 그대로 붙여, key 에 `#`·`?` 가 있으면 브라우저와 HTTP
   클라이언트가 그 뒤를 fragment·query 로 떼어내 없는 객체를 요청했습니다. key 가 ASCII 영숫자·`-_.~`·`/`
   로만 되어 있으면 URL 은 이전과 바이트가 같습니다. 대상은 다음과 같습니다.
   - 샘플 응답(`GET /samples`, `POST .../samples/explorer` 등)의 `image_url`·`thumbnail_url`
   - `GET .../manifest` 의 `annotation_snapshot.cas_url`, `GET .../manifest/samples` 의 `assets.*.cas_url`
   - 이 판에서 새로 seal 하는 버전의 Main Manifest(CAS 에 저장되는 JSON) 안의 `cas_url` — 이전에 seal 한
     버전의 Main Manifest 는 그대로입니다
   - CVAT 세션을 만들 때 CVAT 에 넘기는 이미지 URL

   URL 에서 bucket·key·파일명을 잘라 쓰는 클라이언트는 잘라낸 조각을 한 번 디코드해야 원래 key 입니다.
   URL 을 다시 인코딩(`encodeURI` 등)하면 `%23` 이 `%2523` 이 되어 `404` 입니다. `samples.meta.filename` 은
   바꾸지 않습니다(이름 필드이고, 저장된 값을 그대로 돌려줍니다).

2. **쓸 수 없는 버전 이름을 만들 때 `400` 으로 거부합니다.** 버전을 만드는 입구 넷 —
   `POST /datasets/{id}/versions`(fork 포함)·`POST /subsets/{id}/version`·clone job 생성(`target_version`)·
   ingest 의 버전 자동 생성 — 에서 거부하며, 이유는 둘입니다.
   - **seal key 가 될 수 없는 이름** — `%`·백슬래시·ASCII 제어문자(DEL 포함)가 든 이름, UTF-8 961 바이트를
     넘는 이름. seal 은 버전 이름으로 CAS key 를 만들기 때문에, 이전에는 생성·적재가 되고 마지막 seal 에서
     `400` 이었습니다.
   - **URL 로 조회할 수 없는 이름** — 빈 이름·공백뿐인 이름·`.`·`..`. URL 경로에서 사라지거나 정규화되어
     그 버전을 가리킬 수 없습니다.

   `/`·`#`·`?`·공백·한글은 그대로 허용합니다. **이미 있는 버전은 영향이 없습니다** — 조회·적재·fork 는
   종전과 같습니다. 다만 seal key 가 될 수 없는 이름의 draft 는 여전히 seal 할 수 없으므로, 다른 이름으로
   fork 해 seal 합니다.

3. **같은 dataset 안에서 seal 저장 위치가 겹치는 버전 이름은 `409` 입니다.** seal 은 CAS key 를 만들 때
   `/` 를 `_` 로 바꾸므로 `a/b` 와 `a_b` 는 같은 key 에 스냅샷을 씁니다. 그래서 나중에 seal 한 쪽이 먼저
   seal 한 버전의 스냅샷을 덮어써 그 버전의 `to_df()` 가 실패할 수 있었습니다(sealed 불변 위반).
   - 겹치는 두 번째 이름의 생성(위 2 의 입구 중 clone 을 뺀 셋 — clone 은 새 dataset 이라 겹칠 상대가
     없습니다)이 `409` 입니다. `/ingest/batch` 에 겹치는 두 이름을 함께 보내도 하나만 만들어지고 나머지
     항목은 `409` 입니다.
   - 이미 겹치는 쌍이 있으면, 한쪽이 sealed 일 때 다른 쪽의 seal 이 CAS 에 쓰기 전에 `409` 입니다.
     두 draft 를 **동시에** seal 하는 경우는 막지 못합니다.
   - 오류 문구에 겹치는 기존 버전 이름(앞 80자)이 들어 있습니다.

**마이그레이션** — 없음. 롤백 안전(`0.1.18`, 차트 `0.3.14` 로 되돌릴 수 있습니다).

**설정 키** — 없음

**호환성** — SDK 로 `to_df()` 를 쓰면 SDK `0.1.18` 이상이 필요합니다. SDK `0.1.16`·`0.1.17` 을 이 이미지와
함께 쓰면, 버전 이름에 한글·공백 등(ASCII 영숫자·`-_.~`·`/` 밖의 문자)이 있는 sealed 버전의 `to_df()` 가
`404`("annotation 스냅샷 manifest을(를) CAS에서 받지 못했습니다(404)")로 실패합니다. **이 이미지 이전에
seal 한 버전에도 해당합니다.** 이름에 `/`·`#` 가 든 버전은 그 SDK 로는 이 판과 무관하게 원래 다룰 수 없습니다.
원인과 SDK 쪽 변경은 [SDK 변경 이력](https://int2nexus.github.io/cas-server/sdk/changelog.html).

**운영 조치** — 업그레이드 전에 동작 변경 3 의 겹치는 쌍이 이미 있는지 확인하십시오.

```sql
SELECT dataset_id, replace(version, '/', '_') AS seal_key,
       array_agg(version || ' [' || status || ']') AS versions
FROM dataset_versions GROUP BY 1, 2 HAVING count(*) > 1;
```

결과가 있으면 그 쌍은 한쪽만 seal 할 수 있습니다. 둘 다 이미 sealed 라면 나중에 seal 된 쪽이 스냅샷을
덮어쓴 상태이므로, 먼저 seal 된 버전의 `to_df()` 를 확인하십시오. 또 그런 쌍의 한쪽을 `delete_cas=true` 로
지우면 두 버전이 함께 쓰는 manifest 가 지워져 **다른 쪽도 `to_df()` 가 깨집니다** — 정리할 때는
`delete_cas` 를 생략(보존)하십시오.

## 0.3.14

image: `int2jieun/nexus-server:0.1.16` → `0.1.18`
digest: `sha256:2e71e6a68d2e410dbefdad5d1c96f4270bb99451427c5678eda64fdf02085d5a`

이미지 `0.1.17` 은 회수했습니다(태그·이미지 삭제, 어느 차트에도 실리지 않았습니다) — `0.1.18` 이 그
변경 전부에 아래 4번(sealed 버전 샘플 삭제 차단)과 6번(CAS 서명 수정)을 더한 판입니다.

**동작 변경** — 여섯입니다.

1. **웹에서 데이터셋을 통째 복제하는 비동기 job이 생깁니다.** `POST /datasets/{id}/versions/{version}/clone-jobs`
   가 그 (dataset, version)을 **새 dataset**으로 전량 복제하는 job을 만들고 즉시 `201` 을 반환합니다
   (복사는 서버 백그라운드 — 대규모에서 동기 응답은 타임아웃이라 CVAT 세션과 같은 구조입니다).
   본문은 `{"target_name": ..., "target_version": ...}`(둘 다 필수)이고, 대상 이름의 dataset 이 이미
   있으면 `409`, 빈 값은 `400`, 원본이 없으면 `404` 입니다. 이미 끝난 job 을 취소하면 `409` 입니다.
   `GET /clone-jobs/{job_id}` 로 상태(`running`/`succeeded`/`failed`/`cancelling`/`cancelled`)와
   진행률(`copied_count`/`total_count`)을 폴링하고, `DELETE /clone-jobs/{job_id}` 로 취소(협조적 —
   다음 청크 경계에서 멈춤)합니다. `GET /clone-jobs` 는 기본으로 진행 중(`running`·`cancelling`) job 만
   돌려주고, `?status=all`(또는 특정 상태)로 넓힙니다(최신순, 기본 50·최대 200건, `cursor` 페이지). 대상은 원본
   `tags`/`description` 을 복사하고 **항상 draft**로 시작하며, asset 참조(bucket/key/hash)는 재사용해
   CAS 재업로드가 없습니다(복사되는 것은 sample·sample asset·instance 행뿐이고 CAS 객체는 그대로 참조). 실패·취소, 그리고 재시작으로 job이
   중단된 경우 만들던 대상 dataset을 롤백합니다. 단 대상이 **job 이 만든 모양 그대로(draft 버전
   하나, 또는 아직 버전이 없을 때)일 때만** 지웁니다 — 그 사이 누가 seal 했거나 버전을 붙였으면 지우지 않고 남깁니다. 롤백을
   거부했거나 DB 오류로 실패하면 대상이 남고 그 사유가 job 의 `error` 에 적힙니다.

   중단된 job 은 주기 태스크가 정리합니다(기동 직후 한 번, 이후 5분마다 — **기동을 기다리게 하지
   않습니다**). 정리 대상은 마지막 진행 후 10분이 지난 job 이라, 재시작 직후 중단된 job 은 최대 약
   15분간 `running` 으로 남아 아래 동시 상한을 차지할 수 있습니다. 동시 실행 job 은 전역 3개까지이고
   초과 시 `429`(`Retry-After: 10`). 생성·취소는 쓰기(`editor` 이상, 로봇 포함 — 취소는 만든 사람이
   아니어도 됩니다), 조회는 로그인한 사용자면 됩니다.

   경로는 `/api/v1` 이 아니라 루트입니다(`datasets`·`annotation-sessions` 등 다른 카탈로그 API 와 같은
   자리).

2. **admin이 sealed 버전을 삭제할 수 있게 됩니다.** 종전에는 sealed 버전은 누구도 지울 수 없었습니다.
   이제 `role=admin`(설정으로 지정한 superuser 포함)인 사람 계정만, 쿼리 파라미터 둘 —
   `?confirm=<버전>` 과 `?confirm_dataset_name=<데이터셋명>` — 이 모두 맞을 때 지웁니다. **되돌릴 수
   없습니다.** admin 이 아니면 `409`, admin 이 데이터셋명을 빠뜨리거나 틀리면 `400` 입니다.
   `editor`·`viewer`·로봇은 종전대로 sealed 버전을 지울 수 없습니다. `delete_cas=true` 를 함께 주면
   그 버전의 manifest(`manifests/{dataset_id}/{버전}.json` — 버전의 `/` 는 `_` — 와 seal 때 기록된 샤드
   manifest)를 지우고(실패하면 로그만 남기는 best-effort), 샤드 NDJSON 본문(`annotations/shards/`)은
   다른 버전과 공유될 수 있어 모두 남깁니다.

   **응답 코드가 하나 바뀝니다** — sealed 버전에 `confirm` 없이(또는 틀린 `confirm` 으로) 삭제를
   요청하면 이제 역할과 무관하게 `400` 입니다(이전 `409`). 확인값 검사가 sealed 검사보다 앞서기
   때문입니다. `confirm` 을 맞게 준 비-admin 은 종전대로 `409` 입니다. admin 이 sealed 버전을 지우면
   그 버전이 붙잡고 있던 이미지는 보존 대상에서 빠집니다(다른 sealed 버전이 참조하지 않으면
   `delete_cas=true` 삭제의 GC 대상). SDK(`ds.delete`)는 `confirm_dataset_name` 을 넘기지 않으므로
   이 경로는 HTTP 로만 씁니다.

3. **annotation 을 그룹 단위로 부분 저장하는 `PATCH` 가 생기고, 기존 `PUT` 의 동작 일부가 바뀝니다.**
   새 `PATCH /datasets/{id}/versions/{version}/samples/{sample_id}/annotations` 는 본문이 `PUT` 과 같은
   `{"annotation_data": {...}}` 이고, **보낸 그룹만** 통째 교체하며 보내지 않은 그룹은 그대로 둡니다.
   `meta` 는 top-level 키 단위로 합치고 값이 `null` 인 키는 지웁니다(중첩 객체는 합치지 않고 통째로
   바꿉니다). 권한·sealed `409` 는 `PUT` 과 같고, 보낸 그룹의 결과로 샘플이 비는데 공유 원본이 있으면
   `PATCH` 도 아래와 같은 `409` 입니다. `PATCH` 는 그룹 값이 배열이 아니거나 `meta` 가 객체가 아니면
   `400`, 저장된 `meta` 가 객체가 아니면 `409`(그때는 `PUT` 으로 통째 교체합니다). 같은 샘플에 대한 `PATCH`·`PUT`·CVAT 반영은
   서버가 한 트랜잭션씩 차례로 적용하므로, 두 곳에서 서로 **다른** 그룹을 `PATCH` 해도 서로 지우지
   않습니다(같은 그룹이면 나중 저장이 이깁니다).

   **기존 `PUT`(SDK `save_annotation`·`patch_annotations`, 직접 호출)에서 바뀌는 점** — 클라이언트
   코드를 확인해야 합니다.
   - 그룹 키를 하나도 보내지 않으면(`meta` 만, 또는 `{}`) 이제 **인스턴스를 건드리지 않습니다.**
     이전에는 그 버전의 인스턴스가 지워졌습니다(공유 원본이 있으면 원본이 다시 보였습니다). `meta`
     만 보내면 `meta` 만 바뀝니다. 그래서 **`{}` 를 `PUT` 해 이 버전을 원본으로 되돌리던 쓰임은 더
     이상 되지 않습니다** — `200` 이지만 아무것도 바뀌지 않습니다.
   - 그룹을 보냈는데 결과 인스턴스가 하나도 없고 그 샘플에 공유 원본(적재한 GT)이 있으면 `409`
     입니다. 이전에는 `200` 이었지만 원본이 다시 보여 실제로는 비워지지 않았습니다. 이 버전에서 그
     샘플을 비우려면 버전에서 unlink 합니다. 공유 원본이 없는 샘플은 종전대로 비울 수 있습니다.
   - 그룹을 하나 이상 보내면 보내지 않은 그룹이 사라지고, `meta` 를 보냈으면 통째로 바뀌는 것은
     종전과 같습니다.

   **CVAT 반영(`pull`/`import`)** — 작업자가 한 프레임의 도형을 전부 지웠는데 그 샘플에 공유 원본이
   있으면 위 `409` 에 걸려 그 샘플은 반영되지 않고 경고로 보고됩니다. 이때 세션의 반영 기준시각을
   전진시키지 않으므로 `close` 는 `force` 없이 막힙니다(반영되지 않은 편집이 반영된 것처럼 보이지
   않도록). 빠져나가는 길은 도형을 다시 그리거나, 그 샘플을 버전에서 unlink 하거나,
   `close(force=True)` 입니다. 또 `pull` 이 샘플의 `meta` 를 되쓰지 않게 됐습니다 — 이전에는 CVAT
   응답을 기다리는 사이 다른 곳에서 고친 `meta` 를 옛 값으로 덮을 수 있었습니다.

4. **sealed 버전에 속한 샘플은 삭제할 수 없게 됩니다(서버 0.1.18).** `DELETE /samples/{sample_id}` 가
   그 샘플이 sealed 버전에 하나라도 링크돼 있으면 `409` 를 반환하고 아무것도 지우지 않습니다(응답에
   그 sealed 버전 이름이 담깁니다). 이전에는 삭제 권한(`editor` 이상의 사람 계정)만 보고 지워서, 그
   샘플의 annotation 이 DB 에서 지워져 sealed 버전의 API 조회(explorer·샘플 목록)는 바뀌는데 CAS 에
   박제된 스냅샷(SDK `to_df()` 가 읽는 것)은 그대로인 불일치가 생겼습니다. draft 버전에서만 빼려면
   unlink 합니다. draft 버전에만 속한 샘플의 삭제는 종전과 같습니다.

5. **이미지 크기 보정(`PATCH /samples/dimensions`)이 대상 샘플 행을 잠근 채 읽고 씁니다.** 같은 샘플에
   대한 annotation 저장과 겹치면 차례로 적용되어, 한쪽이 다른 쪽의 `meta` 변경을 덮지 않습니다(결과
   형식은 같습니다).

6. **CAS 키에 공백·`+`·`#`·한글·대괄호 등이 있으면 CAS 가 `403` 을 내던 문제를 고칩니다.** 서버가
   CAS 에 보내는 요청의 서명 경로를 S3 규칙으로 인코딩합니다(SDK `0.1.16` 의 같은 수정과 짝입니다).
   이전에 영향받던 경우는 셋입니다.
   - `verify_assets` 를 켜고 그런 키의 이미지를 적재하면 적재가 실패했습니다.
   - 버전 이름에 그런 문자가 있으면 seal 이 실패했습니다.
   - `delete_cas=true` 삭제(버전·샘플)는 요청은 성공했지만 그런 키의 이미지·썸네일이 CAS 에
     남았습니다. **이미 남은 객체는 이 판이 자동으로 정리하지 않습니다.**

**마이그레이션** — **025 를 추가합니다.** `clone_jobs` 표를 새로 만듭니다.

- **영향받는 테이블** — `clone_jobs`(신설, 인덱스 2개 포함) · `users`(락만 잡습니다). `clone_jobs` 가 `users` 를 FK 로
  참조하므로 CREATE TABLE 이 `users` 에 락을 잡습니다. `019`~`024` 와 같이 `lock_timeout` 3 초로
  끊습니다 — 못 잡으면 마이그레이션이 실패해 롤아웃만 멈추므로 그대로 다시 올리면 됩니다.
- **예상 소요시간** — 밀리초 수준입니다. 빈 표를 새로 만드는 것이라 기존 행 수에 걸리지 않습니다. 단
  `users` 락을 최대 3 초 기다릴 수 있고, 넘으면 위와 같이 실패합니다.
- **롤백** — **이 버전은 마이그레이션 025 를 추가하며, 이미지 `0.1.16` 이하로 롤백할 수 없습니다.**
  롤백 가능한 하한은 `0.1.18`(차트 `0.3.14`)입니다 — 같은 마이그레이션 집합을 가진 더 낮은 이미지
  `0.1.17` 은 회수했습니다. sqlx 가 기동 시 적용 이력과 임베드된 마이그레이션 집합을
  대조해 모르는 버전(`025`)이 남아 있으면 기동을 거부합니다. 되돌리려면 `_sqlx_migrations` 에서
  `025` 행을 지우고 `clone_jobs` 를 DROP 하거나, 업그레이드 전 `pg_dump` 스냅샷을 복원해야 합니다.

**설정 키** — 없음. clone 의 동시 실행 상한(3)·정리 주기(5분)·중단 판정(10분 무갱신)은 이미지
고정값입니다.

**호환성** — SDK 에서 그룹 단위 부분 저장(`PATCH`)과 서버 clone job 을 쓰려면 SDK `0.1.16` 이상이
필요합니다. 상세는 [SDK 변경 이력](https://int2nexus.github.io/cas-server/sdk/changelog.html).

**주의** — sealed 버전 삭제의 `delete_cas=true` 경로는 `<defaultBucket>-manifests` 버킷의
`manifests/`·`annotations/` 접두사에 **DeleteObject** 를 합니다. 데이터 평면 CAS 키 정책은 이미
`DeleteObject` 를 포함하도록 안내돼 있으므로(`values.yaml` 의 `cas` 주석) 따로 할 일은 없습니다 — 그
두 접두사에 deny 를 새로 걸지만 않으면 됩니다.

## 0.3.13

image: `int2jieun/nexus-server:0.1.15` → `0.1.16`
digest: `sha256:e6e9135150854918fecc090ec8ac3f29d7992bde6366e49fae049e8032a79814`

**동작 변경** — 관리자가 사람 계정을 만드는 엔드포인트가 생깁니다. `POST /api/v1/admin/users`
(관리자 전용). 공개 가입(`auth.registrationEnabled`)을 끈 배포에서 사람을 늘리는 경로입니다 —
가입을 열었다 닫는 창 없이 관리자가 직접 만듭니다. 만든 계정은 만드는 순간 승인된 상태라
승인 대기 게이트(`auth.registrationEnabled` · `admin/users/approve`)를 지나지 않습니다.

- **`role` 은 `editor`/`viewer` 만** 받습니다. `admin` 은 `400` 입니다 — admin 승격은 이 생성
  경로가 아니라 `POST /api/v1/admin/users/role`(및 승인 시 `.../users/approve`)에서 합니다.
  만드는 것과 관리 권한을 주는 것을 갈라 둡니다.
- **비밀번호는 선택입니다.** `issue_password: true` 면 임시 비밀번호를 응답에 한 번만 실어
  돌려주고, 아니면(기본값) **비밀번호로는 로그인할 수 없는 계정**이 됩니다. 후자는 OIDC 신원
  (`POST /api/v1/admin/oidc-identities`)을 붙여 쓰는 사람을 위한 것입니다 — 나중에 필요하면
  `POST /api/v1/admin/users/password-reset` 가 출구입니다.
- 이미 있는 이메일과 superuser 이메일은 `409`, 로봇 도메인 이메일은 `400` 입니다(로봇은
  `POST /api/v1/admin/robots` 로만 만듭니다).

**마이그레이션** — 없음. 기존 `users` 표에 행을 더하는 순수 가산 경로라 스키마가 바뀌지
않습니다. 이 판은 이미지 `0.1.15`(차트 `0.3.12`)로 되돌릴 수 있습니다.

**설정 키** — 없음.

## 0.3.12

image: `int2jieun/nexus-server:0.1.14` → `0.1.15`
digest: `sha256:39b666160ddc124fb394b11d94230ce7ee9617f3e01e4de9401a9b258ba9cd9e`

**동작 변경** — CAS 자격증명 경로 다섯이 없어집니다. `0.3.11` 의 「주의 — 다음 판에서 CAS 자격증명
경로 다섯을 지웁니다」로 예고한 그 판입니다.

왼쪽이 `0.3.11`(권한이 있는 호출 기준), 오른쪽이 이 판입니다.

```
POST   /api/v1/auth/cas-credentials                      503 → 404
GET    /api/v1/auth/cas-credentials                      200 → 404
DELETE /api/v1/auth/cas-credentials/{cas_key_id}         503 → 404
GET    /api/v1/admin/cas-credentials                     200 → 404
DELETE /api/v1/admin/cas-credentials/{cas_key_id}        503 → 404
POST   /api/v1/admin/cas-credentials/retry-revocations   405 → 404
```

마지막 줄은 경로가 아니라 **같은 모양의 `{cas_key_id}` 경로에 매칭되던 자리**입니다(그래서 `405`
였습니다). 없어지는 엔드포인트는 그 위 다섯입니다.

**`404` 는 인증 여부와 무관합니다.** 이 서버의 인증은 핸들러 인자라 라우트가 없으면 인증을 보기 전에
끝납니다 — 종전에 `401`(인증 없음) · `403`(정지 계정 · superuser 아님)을 받던 요청도 이 판에서는
`404` 입니다. OpenAPI 스펙에서도 이 경로와 응답 스키마가 빠집니다.

**마이그레이션** — **024 를 추가합니다.** `cas_credentials` 표를 지웁니다.

- **영향받는 테이블** — `cas_credentials`(표와 행이 사라집니다) · `users`(락만 잡습니다).
  **이 `DROP TABLE` 은 `users` 에 `AccessExclusiveLock` 을 잡습니다** — `cas_credentials` 가
  `users(user_id)` 를 참조하므로 FK 를 떼는 동안 참조되는 쪽 카탈로그도 잠깁니다(PostgreSQL 18.6 에서
  `pg_locks` 로 확인했습니다).
  `users` 는 **모든 인증 요청이 읽는 표**라, 앞에 긴 트랜잭션이 하나라도 걸려 있으면 이 DROP 이 락
  큐에 서고 FIFO 라 그 뒤에 오는 인증 조회가 함께 갇힙니다. 019 이후의 마이그레이션과 같이
  `lock_timeout` 3 초로 끊습니다 — 못 잡으면 마이그레이션이 실패해 롤아웃만 멈추고, 서비스 중인
  파드는 그대로입니다. DB 에는 아무것도 기록되지 않으므로 그대로 다시 올리면 됩니다.
- **예상 소요시간** — 밀리초 수준입니다. **행 수에 걸리지 않습니다** — `DROP TABLE` 은 카탈로그
  갱신과 세그먼트 파일 삭제라, 20 만 행 규모의 표도 ms 단위로 끝납니다. 적재를 멈추는 점검창이
  필요하지 않습니다.
- **롤백** — **이 버전은 마이그레이션 024 를 추가하며, 이미지 `0.1.14` 이하로 롤백할 수 없습니다.**
  롤백 가능한 하한은 `0.1.15`(차트 `0.3.12`)입니다. 그리고 **파괴적 변경이라 스냅샷 복원이 유일한
  수단입니다** — `_sqlx_migrations` 에서 024 행을 지워 sqlx 가드를 통과시켜도 표와 행이 이미 없으므로
  구 이미지의 목록 경로는 없는 표를 조회합니다. 되돌리려면 업그레이드 전 `pg_dump` 스냅샷을 복원해야
  합니다.

**설정 키** — 없음. `cas.adminKeyId` · `cas.credentialsPerUser` 는 차트 `0.3.10` 에서 이미 뺐으므로
values 에 적을 자리가 없습니다. `extraEnv` 로 `NEXUS__CAS__ADMIN_*` 을 직접 넣어 둔 배포는 기동 때
키마다 경고 한 줄을 계속 받습니다 — 서버가 그 필드를 일부러 남겨 두었기 때문입니다.

**운영 조치** — 올리기 전에 둘을 끝내십시오.

```
① 자격증명 없이 접속하는 SDK 를 0.1.14 이상으로 올립니다
② 남아 있는 CAS 자격증명을 cas 에서 폐기합니다
```

**①** SDK `0.1.9` ~ `0.1.13` 은 CAS 자격증명 없이 `nx.connect()` 하면 발급 경로를 두드립니다.
`0.3.11` 까지는 `503` 이라 접속이 계속됐지만 이 판에서는 `404` 라 **접속이 실패합니다.** SDK `0.1.14`
부터는 발급을 요청하지 않습니다. 자격증명을 인자 · 환경변수 · 설정 파일로 직접 주거나 STS 모드를 쓰는
설치본은 해당 없습니다.

**②** `GET /api/v1/admin/cas-credentials` 가 이 판에서 없어지므로 **올린 뒤에는 nexus 에서 남은 키
목록을 볼 수 없습니다.** nexus 는 `0.1.13` 부터 cas 에 폐기를 보내지 않으므로 폐기는 cas 쪽 수단으로
합니다. `expires_at` 이 `null` 인 키(`0.1.11` 이전에 발급된 것)는 만료가 없어 폐기해야만 없어집니다.

**호환성** — SDK `0.1.14` 이상(자격증명 없이 접속하는 설치본에 한해 필수입니다).
변경 내용은 [SDK 변경 이력](https://int2nexus.github.io/cas-server/sdk/changelog.html)에 있습니다.

## 0.3.11

image: `int2jieun/nexus-server:0.1.13` → `0.1.14`
digest: `sha256:120a69e53bfc53b900fad90bcda184c936c305aa28db0cee1fe8babb37c525ac`

**동작 변경** — 없음. API 응답과 설정은 `0.1.13` 과 같습니다.

**마이그레이션** — **023 을 추가합니다.** `instances.components` 의 GIN 인덱스(`idx_instances_comp`)를
지웁니다. 이 인덱스는 서버가 내는 어떤 질의도 쓰지 않으면서 INSERT 마다 GIN `fastupdate` 의
pending-list 비용을 받습니다. **적재가 이어지면 그 대기열이 무한정 자랄 수 있습니다** — 대기열을
비우는 것은 그때 INSERT 하던 백엔드인데, 다른 백엔드가 이미 비우고 있으면 건너뛰고 쌓기만 합니다.
한 배포에서 1 행짜리 `INSERT INTO instances` 가 **54.4 시간** 동안 끝나지 않았고, 그때 이 인덱스는
**566 GiB 로 `instances` 전체의 62 %** 였습니다.

- **영향받는 테이블** — `instances`. 인덱스 하나를 지우는 것이고 행은 건드리지 않습니다.
- **예상 소요시간** — **행 수가 아니라 인덱스 크기에 걸립니다.** `DROP INDEX` 는 카탈로그 갱신과
  세그먼트 파일 삭제라 812 MB 인덱스에서 106 ms 였습니다. **수백 GB 규모에서는 재 보지 못했습니다.**
  지워진 공간은 파일시스템으로 바로 돌아옵니다(`VACUUM FULL` 이 필요 없습니다).
  **인덱스가 수백 GB 인 DB 는 올리기 전에 `startupProbe.failureThreshold` 를 올리십시오** — 마이그레이션이
  끝나야 포트가 열리는데, 기본 예산은 `10 초 × 60` = 600 초입니다. 그 안에 못 끝나면 kill · 재기동 ·
  재시도가 반복됩니다.
- **롤백** — **이 버전은 마이그레이션 023 을 추가하며, 이미지 `0.1.13` 이하로 롤백할 수 없습니다.**
  롤백 가능한 하한은 `0.1.14`(차트 `0.3.11`)입니다. 되돌리려면 `_sqlx_migrations` 에서 023 행을 직접
  지우거나 업그레이드 전 `pg_dump` 스냅샷을 복원해야 합니다. 인덱스는 파생물이라 다시 만들 수 있지만,
  그 크기에서는 재생성도 시간 단위 작업입니다.

**설정 키** — 없음

**운영 조치 — 두 경우로 갈립니다**

**⒜ 이 인덱스를 이미 손으로 지우신 DB 는 준비가 필요 없습니다.** 마이그레이션이 `DROP INDEX IF EXISTS`
이고, 대상이 없으면 PostgreSQL 은 이름 조회에서 끝내며 **`instances` 에 락을 하나도 잡지 않습니다**
(18.6 에서 확인했습니다). 평소처럼 올리시면 됩니다.

**⒝ 인덱스가 남아 있는 DB 는 적재를 멈춘 창에서 올리십시오.** `DROP INDEX` 가 `instances` 에
`AccessExclusiveLock` 을 잡으므로, 대량 적재가 도는 동안 올리면 그 락 요청 뒤로 **적재 INSERT 가 전부
줄을 서서 정지합니다.**

```
① 적재를 멈춥니다(적재 파드를 0 으로 내립니다)
② 주의: 파드를 내려도 백엔드는 함께 죽지 않습니다 — 남아 있는 것을 끊습니다
      SELECT pid, pg_cancel_backend(pid) FROM pg_stat_activity
       WHERE datname = '<DB>' AND state = 'active' AND query ILIKE 'INSERT INTO instances%';
③ 게이트 — 위 조회가 0 건인지 확인합니다
④ helm upgrade
⑤ 파드가 Ready 가 된 것을 확인하고 적재를 재개합니다
```

주의: **②가 필요한 이유**: PostgreSQL 의 `client_connection_check_interval` 은 기본값이 `0` 이라, 질의를
실행 중인 백엔드는 클라이언트가 사라져도 그것을 보지 않습니다. 파드를 내려도 그 백엔드는 하던 일을
계속하고, 커넥션 풀이 쥐고 있던 것이 그대로 락 경쟁자로 남습니다.

주의: **③이 필요한 이유**: 적재가 고르지 않으면(버스트) 요청 카운터의 평평한 구간을 정지로 오인하기
쉽습니다. 남아 있던 커넥션이 `active` 로 바뀌며 진행 중이던 pending-list 병합을 물려받으면 ④가
`lock_timeout` 으로 실패합니다.

주의: **④의 `helm upgrade` 는 적재를 멈추지 않습니다.** `replicaCount: 1` 과 기본 RollingUpdate 에서는
새 파드가 Ready 가 될 때까지 **구 파드가 계속 서비스하고 커넥션 풀도 그대로 살아 있습니다.** 적재를
멈추는 것은 ①이지 ④가 아닙니다.

주의: **동결 방지(anti-wraparound) autovacuum 이 `instances` 에 떠 있으면 ④가 계속 실패합니다.** 그 작업은
락 경쟁에서 **자동 취소되지 않습니다.** `pg_stat_activity` 에서 `autovacuum: VACUUM … (to prevent
wraparound)` 를 먼저 확인하십시오.

락을 못 잡으면 마이그레이션이 실패하고 파드가 기동하지 않습니다. DB 에는 아무것도 기록되지 않으므로
적재를 멈춘 뒤 그대로 다시 올리면 됩니다. 다만 쿠버네티스가 알아서 재시도하므로, 원인을 두면 시도마다
미허가 락 요청이 큐에 서고 **그 대기 동안 적재가 함께 멈춥니다.** `lock_timeout` 3 초가 묶는 것은
**한 번의 락 획득을 기다리는 시간**이고, `DROP INDEX` 는 인덱스와 부모 테이블 양쪽 락을 잡으므로 전체
대기는 그보다 길어질 수 있습니다. 락을 잡은 뒤 세그먼트 파일 삭제가 끝날 때까지는 계속 잡고 있습니다.

**주의** — `samples` 의 GIN 인덱스 둘(`idx_samples_meta` · `idx_samples_tags`)은 **지우지 마십시오.**
같은 검사를 했고 둘 다 실제로 질의에 쓰입니다.

**주의 — 다음 판에서 CAS 자격증명 경로 다섯을 지웁니다**

`0.1.13` 에서 발급·폐기가 항상 `503` 이 됐고, 남겨 둔 경로가 다섯입니다(발급 · 본인 폐기 · 강제 폐기
`503`, 목록 둘 `200`). **다음 판에서 그 다섯과 자격증명 기록을 지웁니다.**

- **그 판을 올리기 전에, 자격증명 없이 접속하는 SDK 를 `0.1.14` 이상으로 올리십시오.** SDK `0.1.9` ~
  `0.1.13` 은 CAS 자격증명 없이 `nx.connect()` 하면 발급 경로를 두드립니다. 지금은 `503` 이라 접속이
  계속되지만, 경로를 지운 판에서는 `404` 라 **접속이 실패합니다.**
- 자격증명을 인자 · 환경변수 · 설정 파일로 직접 주거나 STS 모드를 쓰는 설치본은 해당 없습니다.
- 이미 발급받아 둔 CAS 자격증명이 있으면 목록(`GET /api/v1/admin/cas-credentials`)으로 찾아 **cas 에서**
  폐기하십시오. nexus 는 `0.1.13` 부터 cas 에 폐기를 보내지 않습니다. 목록 경로도 그 판에서 없어집니다.

**호환성** — SDK `0.1.14`. 이 판과 함께 쓰지 않아도 서버는 동작합니다.
변경 내용은 [SDK 변경 이력](https://int2nexus.github.io/cas-server/sdk/changelog.html)에 있습니다.

**정정 — `0.3.10` 의 문장 셋**

발행된 `0.3.10` 본문은 바뀌지 않으므로 여기에 적습니다. `0.3.10` CHANGELOG 의 「그 밖의 호출은
`0.1.12` 와 같습니다」 · 「달라지는 호출이 없습니다」와 README 의 「달라지는 호출이 없다」 **세 문장이
아래를 덮지 못했습니다.** `cas.adminKeyId` 를 설정한 적이 없는 배포에서도 달라진 호출이 있었습니다.

```
POST   /api/v1/admin/cas-credentials/retry-revocations   503 → 405   (경로 표에는 있으나 세 문장과 어긋남)
DELETE /api/v1/admin/cas-credentials/retry-revocations   405 → 503
POST   /api/v1/auth/cas-credentials  본문이 없거나 틀림    4xx → 503
발급 · 본인 폐기 · 강제 폐기의 503                          본문 문구가 바뀜
```

## 0.3.10

image: `int2jieun/nexus-server:0.1.12` → `0.1.13`
digest: `sha256:9b24657b5bafd957c350914a90127bf2ec071d8c825907679e2552ee427dec49`

**동작 변경** — ⑴ nexus 가 CAS 자격증명을 발급·폐기하지 않습니다(아래 「CAS 자격증명 발급 경로」). ⑵ 지표 `nexus_cas_credential_revocations_pending` 이 없어집니다. ⑶ HTTP 요청 지표 셋이 더해집니다(아래 「HTTP 요청 지표」). ⑷ `GET /api/v1/admin/config-effective` 의 `cas` 에서 `admin_key_id` · `admin_secret` · `credentials_per_user` 가 빠집니다. ⑸ OpenAPI 에서 CAS 자격증명 발급의 요청 본문과 `201` · `409` 응답, 두 폐기 경로의 `204` · `404` 응답, 재시도 경로, 관련 스키마 넷이 빠집니다. 그 밖의 호출은 `0.1.12` 와 같습니다.
**마이그레이션** — 없음. 롤백 안전(`cas.adminKeyId` 를 설정했던 배포는 아래 「관리 키를 설정해 쓰던 배포」를 보십시오)
**설정 키** — `cas.adminKeyId` · `cas.credentialsPerUser` 를 values 에서 뺐습니다. `cas.adminKeyId` 를 설정한 적이 없는 배포는 할 일이 없습니다.
**호환성** — ⑶ 은 appVersion `0.1.13` 이상에만 있습니다. SDK 는 판을 올리지 않아도 됩니다.
**운영 조치** — `nexus_cas_credential_revocations_pending` 에 알림이나 `absent()` 조건을 걸었으면 올리기 전에 걷으십시오.

### CAS 자격증명 발급 경로

CAS STS 임시 자격증명(cas-server 이미지 `0.1.28` 이상)이 생기면서, nexus 가 사용자 대신 CAS 자격증명을 발급하던 경로를 걷습니다. 이 판은 그 첫 단계입니다.

```
POST   /api/v1/auth/cas-credentials                     항상 503 (401 · 403 이 먼저)
DELETE /api/v1/auth/cas-credentials/{cas_key_id}        항상 503 (401 · 403 이 먼저)
DELETE /api/v1/admin/cas-credentials/{cas_key_id}       superuser 가 아니면 403, 맞으면 항상 503
GET    /api/v1/auth/cas-credentials                     200 (그대로)
GET    /api/v1/admin/cas-credentials                    200 (그대로)
POST   /api/v1/admin/cas-credentials/retry-revocations  없음 (405)
```

역할 변경 · 계정 정지 · 계정 삭제 · 로봇 삭제 · 로봇의 마지막 토큰 폐기가 CAS 자격증명을 폐기하지 않습니다.

`cas.adminKeyId` 를 설정한 적이 없는 배포는 발급 · 폐기가 원래 `503` 이었으므로 달라지는 호출이 없습니다. 발급 경로를 지우지 않고 `503` 으로 남긴 이유는 SDK 입니다 — SDK `0.1.9`~`0.1.13` 은 STS 모드가 아닐 때 자격증명 없이 접속하면 이 경로로 발급을 요청하고, `503` 이면 경고 한 줄을 남긴 뒤 접속을 계속합니다. 그 밖의 응답이면 접속이 실패합니다.

**관리 키를 설정해 쓰던 배포.** 올리기 전에 `GET /api/v1/admin/cas-credentials` 로 발급된 자격증명을 확인해 정리하십시오 — 이 판부터 nexus 는 cas 에서 키를 폐기할 수 없습니다. 그 키를 들고 있는 SDK 는 키가 만료되거나 폐기되면 재발급 요청이 `503` 으로 실패하므로 STS 모드나 직접 준 키로 바꾸십시오. 이미지를 `0.1.9`~`0.1.12` 로 되돌릴 때는 `cas.adminKeyId` 와 Secret 의 `NEXUS__CAS__ADMIN_SECRET` 을 함께 두거나 함께 빼십시오 — 한쪽만 있으면 그 이미지는 기동하지 않습니다.

이후 판에서 남은 다섯 경로와 자격증명 기록을 지웁니다. 발급을 요청하지 않는 SDK 판이 나온 뒤이고, 지우는 판은 그 전에 이 파일로 알립니다.

### HTTP 요청 지표

`GET /_internal/metrics` 에 셋이 더해집니다. 이름 · 라벨 키 · 지연 구간이 cas-server 와 같습니다. 다만 어느 라우트에도 매칭되지 않은 요청을 cas-server 는 요청 경로로, nexus 는 `unmatched` 로 적습니다.

```
axum_http_requests_total              카운터     method · status · endpoint
axum_http_requests_duration_seconds   히스토그램  method · status · endpoint
axum_http_requests_pending            게이지     method · endpoint
```

`endpoint` 는 요청 경로가 아니라 라우트 템플릿입니다(`/datasets/{dataset_id}`). dataset id 마다 시리즈가 생기지 않습니다. 어느 라우트에도 매칭되지 않은 요청은 `endpoint="unmatched"` 하나로 모입니다. 프로브(`/_internal/live` · `/_internal/health`)와 스크레이프 경로도 함께 셉니다.

**클라이언트가 응답 전에 연결을 끊은 요청은 `axum_http_requests_total` · `_duration_seconds` 에 들어가지 않습니다** — 응답이 만들어지는 시점에 기록하는데, 그 전에 끊기면 그 시점이 오지 않기 때문입니다(`axum_http_requests_pending` 은 끊기는 순간 되돌아갑니다). `_duration_seconds` 는 응답 헤더가 만들어질 때까지의 시간이고, 헤더가 나간 뒤 끊긴 요청은 셉니다. 그런 요청은 서버 로그의 `요청이 취소됐다` 줄로 봅니다.

엔드포인트 하나만 `5xx` 인 결함은 이렇게 봅니다.

```promql
sum by (endpoint) (rate(axum_http_requests_total{status=~"5.."}[5m]))
```

요청률을 볼 때는 프로브와 스크레이프 경로를 빼십시오.

```promql
sum by (endpoint) (rate(axum_http_requests_total{endpoint!~"/_internal/.*"}[5m]))
```

## 0.3.9

image: `int2jieun/nexus-server:0.1.11` → `0.1.12`
digest: `sha256:c9ef592d75f4feb49ac78c66a5ccd946f90658c9d68b30ec36cee80e1a4ca3b1`

**동작 변경** — ⑴ `GET /datasets/count` 가 더해집니다. ⑵ PostgreSQL 14 이상에서 DB 집계 지표 다섯이 갱신되지 않던 것과 datetime meta 필드의 `GET .../histogram` 이 `500` 이던 것이 고쳐집니다. ⑶ 로봇 토큰의 만료를 앞당기는 `PATCH /api/v1/admin/robots/{user_id}/tokens/{token_id}` 가 더해집니다. ⑷ 지표 `nexus_metrics_db_stats_ok` 가 더해집니다. ⑸ JWKS 조회가 실패하는 동안 그 발급자의 OIDC 토큰은 모두 `503` 입니다(`0.1.11` 은 실패 뒤 5 초 동안 `401`). 그 밖의 호출은 `0.1.11` 과 같습니다.
**마이그레이션** — 없음. 롤백 안전
**설정 키** — 없음
**호환성** — ⑴·⑶·⑷ 는 appVersion `0.1.12` 이상에만 있습니다. 그 미만에서 `PATCH` 는 `405` 이고, `nexus_metrics_db_stats_ok` 에 건 `absent()` 알림은 계속 발화합니다.
**운영 조치** — PostgreSQL 14 이상에서 로봇 토큰 지표에 알림을 걸어 두었다면 지금까지의 값은 신뢰할 수 없습니다(아래 「PostgreSQL 14 이상」 절). 올린 뒤 임계값을 다시 확인하십시오.

**`GET /datasets/count`** — `GET /datasets` 와 같은 필터(`q`·`name`·`description`·`tags`·`favorite`·`mine`·`unowned`)에 걸리는 전체 수를 `{"count": N}` 으로 돌려줍니다. 목록은 한 페이지(기본 100, 최대 1000)만 주므로 전체 수는 이 경로로 얻습니다.

- `cursor`·`limit`·`sort`·`order` 는 무시합니다(거부하지 않습니다).
- `mine` 과 `unowned` 를 함께 주면 목록과 같이 `400` 입니다.
- 상한 없이 셉니다(`.../samples/explorer/count` 의 10,000 상한은 없습니다).
- 기존 리소스 `/datasets` 의 하위 읽기라 `/api/v1` 을 붙이지 않았습니다.

**seal 메모리** — 버전 전체를 메모리에 올리던 자리 셋을 줄였습니다. 샘플 목록을 샤드 단위로 읽고, 버전 비교(`diff`)는 id 만 읽고, manifest 업로드의 바디 사본 하나를 없앴습니다. 샤드 NDJSON 과 manifest 의 바이트·해시·경계는 바뀌지 않아 이미 sealed 된 버전과 재현성이 같습니다.

메모리 한도를 잡는 기준을 `values.yaml` 의 `resources` 주석에 적었습니다(값과 기본값은 그대로입니다). 한도는 **가장 큰 버전 하나의 샘플 수**로 정합니다 — 어림식은 `샘플 수 × 에셋 수 × 1 KB`, 한도는 그 3 배입니다. 기본값 `1Gi` 는 버전당 수십만 샘플까지를 가정합니다. 넘기면 파드가 OOMKill 되고 버전은 draft 로 남습니다. 재시도하면 이미 올라간 샤드는 건너뛰고, 남은 샤드는 GC 대상이 아니라 CAS 에 남습니다.

**SDK** — `int2nexus-sdk` `0.1.12` 가 함께 나갑니다. 변경 내용과 필요한 서버 버전은 맨 아래 「SDK `0.1.12`」 절에 모았습니다.

**문서 정정** — 동작 변경은 없습니다. 차트 문서를 서버 `0.1.11` 기준으로 대조해 누락·오기를 고쳤고, 운영 판단에 영향이 있었을 항목만 적습니다.

```
세션 삭제 권한    "editor 이상" 이었습니다. 사람 editor 이상이고 로봇은 403 입니다
가입 차단의 범위  "끄면 계정을 만들 방법이 없다" 였습니다. 로봇 계정 생성은 이 값을 보지 않습니다
config-effective "superuser 전용" 이었습니다. role=admin 계정도 조회할 수 있습니다
지표 동결        "250ms 를 넘기면 그 다섯만 빠진다" 였습니다. 직전 값으로 남습니다(아래 PostgreSQL 14 절)
```

### PostgreSQL 14 이상: 지표 다섯과 datetime 히스토그램

PostgreSQL 14 에서 `extract()` 의 반환형이 `double precision` 에서 `numeric` 으로 바뀌어, 그 값을 읽는 쿼리 둘이 실패했습니다. 13 이하는 영향이 없습니다.

```
지표        /_internal/metrics 의 DB 집계 다섯
            nexus_robot_tokens_active · nexus_robot_tokens_expiring_soon ·
            nexus_robot_token_min_expires_in_seconds ·
            nexus_robot_accounts_without_active_token ·
            nexus_cas_credential_revocations_pending
히스토그램   GET /datasets/{id}/versions/{v}/histogram?field=meta.<datetime 필드>
            → 500 (그 필드에 값이 있는 샘플이 있을 때)
```

지표는 활성 로봇 토큰이 0 개인 동안에는 정상이고, 하나라도 생기면 집계가 실패합니다. 실패하면 이미 나온 시리즈는 직전 값으로 남습니다 — 활성 토큰이 없을 때 뜬 파드에서는 「활성 토큰 있음」과 「로봇 없음」이 둘 다 `0` 으로 보였고, 활성 토큰이 있는 상태로 뜬 파드에서는 다섯 시리즈가 나오지 않았습니다.

`nexus_metrics_db_stats_ok` 는 이번 스크레이프에서 다섯을 읽었으면 `1`, 못 읽었으면 `0` 입니다. `0` 일 때 다섯은 직전 값이거나, 기동 후 한 번도 못 읽었으면 없습니다. 다섯에 건 알림에는 이 지표를 함께 거십시오.

### 로봇 토큰 만료 단축

`PATCH /api/v1/admin/robots/{user_id}/tokens/{token_id}` body `{"expires_at": "<RFC 3339>"}`. 관리자 전용입니다. 토큰을 폐기하지 않고 만료만 앞당기므로, 유출이 의심될 때 교체할 시간을 두고 노출 기간을 줄일 수 있습니다.

```
200        현재 만료보다 이르고 지금보다 늦은 시각
400        현재 만료 이상(연장·같은 값) · 과거 시각
404        그 로봇의 폐기되지 않은 토큰이 아님
```

연장은 없습니다 — 허용하면 발급 상한(365 일)이 의미를 잃습니다. 기간이 더 필요하면 새 토큰을 발급해 기간을 겹치게 두십시오.

**주의** — 단축은 인증 캐시 수명(`auth.revocationCacheTtlSecs`, 기본 5 초) 뒤에 반영되고, 이미 발급된 CAS 자격증명의 만료는 줄이지 않습니다. 유출 대응이면 `DELETE /api/v1/admin/cas-credentials/{cas_key_id}` 로 함께 폐기하십시오.

### OIDC — JWKS 조회 실패

`0.3.8` 은 조회가 실패하면 그 발급자의 토큰이 모두 `503` 이라고 적었지만, 이미지 `0.1.11` 에서는 조회를 시도한 요청만 `503` 이었습니다. `0.1.12` 부터 문서와 같습니다.

```
            조회를 시도한 요청   이어지는 5 초
0.1.11      503                 401  auth_error="unknown key id"
0.1.12      503                 503  auth_error="jwks unavailable"
```

이미 받아 둔 키로 검증되는 토큰은 영향이 없고, 마지막 조회가 성공한 키 집합에 없는 `kid` 는 `401` 입니다.

**주의** — `jwksAuth: serviceaccount` 를 쓰려면 `serviceAccount.automountToken: true` 가 필요합니다. 기본값 `false` 에서는 토큰 파일이 없어 조회가 실패하고, 기동은 성공한 채 그 발급자의 토큰을 쓴 요청이 `503`(본문 `IdP 의 JWKS 를 가져오지 못했습니다`)입니다. 원인은 서버 로그의 `JWKS 조회 실패` 줄에 나옵니다. `0.3.8` 문서에는 이 요구가 빠져 있었고, 차트 템플릿 동작은 `0.3.8` 과 같습니다. 같은 마운트의 `ca.crt` 가 JWKS 조회의 TLS 신뢰에 쓰이며, CA 를 따로 넣는 값은 없습니다.

### SDK `0.1.12`

`int2nexus-sdk` 의 변경은 이 절에만 적습니다. 서버 이미지와 따로 설치합니다.

```
pip install --extra-index-url https://int2nexus.github.io/cas-server/sdk/simple/ int2nexus-sdk==0.1.12
```

**변경**

- **CAS 임시 자격증명(STS) 모드.** `nx.connect(cas_sts=nx.CasSts(token_file=...))`(또는 `token_provider=` 에 토큰을 돌려주는 함수)로 켭니다. cas 의 `AssumeRoleWithWebIdentity` 로 임시 자격증명을 받고, 남은 수명이 600 초 이하가 되면 다시 받습니다. 토큰 파일은 받을 때마다 다시 읽습니다. `0.1.11` 이하는 세션 토큰(`x-amz-security-token`)을 보내지 않아 STS 자격증명이 `403` 이었습니다.
- 명시 인자로만 켜집니다. AWS 환경변수(`AWS_WEB_IDENTITY_TOKEN_FILE` 등)는 읽지 않습니다. `cas_key_id`/`cas_secret` 인자와 함께 주면 `ValueError` 이고, 환경변수·설정 파일의 정적 키는 경고를 내고 무시합니다.
- `nx.connect` 에서 한 번 받으므로 토큰 파일·매핑이 틀리면 거기서 `NexusCasError` 로 실패합니다.
- 토큰의 남은 수명은 900 초 이상이어야 합니다(projected 토큰은 `expirationSeconds` 7200 이상, Keycloak 은 realm 액세스 토큰 수명 기본 300 초를 올립니다).
- STS 모드는 CAS 데이터 요청의 리다이렉트를 따라가지 않고 에러를 냅니다. `cas_url` 은 리다이렉트 없는 주소(`http`→`https` 전환 포함)로 지정하십시오.
- 요청의 `User-Agent` 가 `int2nexus-sdk/0.1.12 python-requests/<버전>` 으로 시작합니다(서버 요청 로그의 `ua`).
- 인자·환경변수로 준 CAS 자격증명이 `InvalidAccessKeyId` 로 거절되면 만료·폐기를 가리키는 안내가 붙습니다.

위 변경 말고는 `0.1.11` 과 같습니다.

**필요한 서버 버전**

```
기능                       nexus-server           cas-server
STS 모드                   무관 (아래)             이미지 0.1.28 이상 (차트 0.1.35 이상)
                                                  auth.oidc.issuers · secrets.secretMasterKey 설정
User-Agent                 무관                   무관
InvalidAccessKeyId 안내     무관                   무관
그 밖의 기능               SDK 0.1.11 과 같음      SDK 0.1.11 과 같음
```

- STS 모드는 CAS 자격증명을 nexus 에서 받지 않습니다. nexus 연결은 로그인 방식이 요구하는 버전을 따릅니다(`robot_token=` 은 appVersion `0.1.10` 이상).
- SDK `0.1.12` 는 서버 `0.1.12` 에서 더해진 경로(`GET /datasets/count`, 토큰 만료 단축)를 부르지 않습니다. 서버와 SDK 를 올리는 순서는 무관합니다.

## 0.3.8

image: `int2jieun/nexus-server:0.1.10` → `0.1.11`
digest: `sha256:a5639de2ef88a7b287a123701ebcacada88c859e9333b0bc84f12aa686a6a21b`

**동작 변경** — ⑴ 외부 IdP 가 발급한 OIDC 토큰을 인증 자격증명으로 받습니다. **`auth.oidc.issuers` 가 비어 있으면(기본) 그 갈래가 성립하지 않고 기존 동작과 같습니다.** ⑵ **nexus 가 발급하는 CAS 자격증명에 만료가 붙습니다** — 요청자 토큰의 만료를 그대로 물려받습니다. `0.3.7` 문서의 「CAS 자격증명이 토큰보다 오래 삽니다」가 이 버전부터 성립하지 않습니다. ⑶ 로봇 계정의 `DELETE /annotation-sessions/{session_id}` 와 `DELETE /subsets/{subset_id}` 가 `403` 입니다. 사람 계정은 그대로이고, 세션 생성 · `close` · `import` 와 subset 생성 · 수정도 로봇을 포함해 그대로입니다. ⑷ **dataset 을 돌려주는 응답에 `created_by_kind`(`human`/`robot`, 만든 계정 기록이 없으면 `null`)가 늘었습니다** — 필드 추가뿐이라 기존 클라이언트는 그대로 동작합니다.
**마이그레이션** — 둘입니다. `021_cas_credential_expiry`(`cas_credentials` 에 `expires_at` 컬럼 추가) · `022_oidc_identities`(`oidc_identities` 표 신규 생성). **영향받는 테이블** — `cas_credentials` · `oidc_identities`(신규) · `users`(FK 참조 때문에 SHARE ROW EXCLUSIVE 락을 잡습니다. 컬럼은 바뀌지 않습니다). **예상 소요시간** — 컬럼 추가는 기본값 없는 `ADD COLUMN` 이라 행 수와 무관하게 즉시이고, 빈 표 생성도 밀리초입니다. 둘 다 락을 `lock_timeout` 3 초로 잡고, 그 안에 못 잡으면 그 파드가 기동에 실패해 롤아웃이 멈춥니다(서비스 중인 구 파드는 그대로입니다 — 앞에 긴 트랜잭션이 있으면 재시도하십시오). **롤백** — 아래 「롤백」 절. 이 버전은 이전 이미지로 되돌릴 수 없습니다.
**설정 키** — `auth.oidc.issuers` 하나가 늘었습니다(기본 `[]`, 비어 있으면 기능 꺼짐). **기동을 거부하는 설정 조합이 일곱에서 여덟이 됩니다** — 늘어난 한 줄이 이 목록의 항목이 규칙을 어기는 경우입니다.
**운영 조치** — 올리기 전에 `pg_dump` 스냅샷을 뜨십시오(마이그레이션이 둘이라 이미지 롤백이 막힙니다). 그리고 **이 버전 이전에 발급된 CAS 자격증명은 만료가 없는 채로 남습니다** — `GET /api/v1/admin/cas-credentials` 에서 `expires_at` 이 `null` 인 행을 폐기하거나 재발급하십시오.

### CAS 자격증명에 만료가 생깁니다

`0.3.7` 문서의 「주의: CAS 자격증명이 토큰보다 오래 삽니다」가 이 버전부터 성립하지 않습니다. **발급되는 자격증명이 요청자 토큰의 만료를 물려받습니다.**

```
사람 JWT 로 발급     jwt.ttlHours (기본 24시간)
로봇 토큰으로 발급    그 토큰의 만료 (최장 365일)
OIDC 토큰으로 발급    min(토큰의 exp, 지금 + jwt.ttlHours)
```

즉 SA 토큰(기본 1 시간)으로 적재하는 워크로드의 CAS 키는 1 시간짜리입니다.

「토큰이 죽으면 CAS 도 죽는다」가 **폐기라는 사건 없이 시간으로** 성립합니다. cas 는 발급 때 받은 만료를 매 요청 검사하고 만료된 키는 `403` 입니다. **상한을 따로 두지 않았습니다** — 두면 토큰이 살아 있는데 워크로드가 주기적으로 끊깁니다.

**이 버전 이전에 발급된 자격증명은 여전히 무만료입니다.** 소급해 채우지 않았습니다 — 채우면 nexus 만 만료로 알고 cas 는 계속 받아 주는, 두 쪽이 어긋난 상태가 됩니다. `GET /api/v1/admin/cas-credentials` 에서 `expires_at` 이 `null` 인 행이 그것이고 **재발급이나 폐기로만 없어집니다.**

**만료는 폐기가 아닙니다.** 만료된 행은 `revoke_requested_at` 이 `null` 인 채로 목록에 남습니다 — 아무도 폐기를 요청한 적이 없기 때문입니다. 「지금 쓸 수 있는가」를 물을 때는 `expires_at` 을 함께 보십시오.

**SDK 는 만료를 `403` 으로 만납니다.** SDK `0.1.11` 부터 그 `403` 을 S3 에러 코드로 갈라 재발급합니다 — 정책 거부(`AccessDenied`)는 자격증명을 새로 받아도 풀리지 않으므로 재발급하지 않고, 나머지만 간격을 두고 다시 받습니다. 그 이전 SDK 는 클라이언트당 한 번만 재발급하므로 **오래 도는 잡에서 자격증명이 두 번째로 만료되면 그대로 실패합니다.**

**`save_cas_credentials=True` 로 설정 파일에 저장해 둔 자격증명도 `0.1.11` 부터 자동 재발급됩니다**(갱신된 값은 같은 파일에 다시 저장됩니다). **인자·환경변수로 준 자격증명은 그대로 둡니다** — 운영자가 관리하는 영구 자격증명일 수 있어 남겨 둔 탈출구입니다.

**구 SDK 사용자 조치** — 올리기 전에 SDK 를 `0.1.11` 이상으로 올리십시오. 이미 `save_cas_credentials=True` 로 저장해 둔 설정 파일이 있으면, 새 SDK 로 한 번 더 `connect` 해 값을 갱신하거나 파일의 `cas_key_id`/`cas_secret` 을 지우고(다음 실행이 자동 재발급) 영구 자격증명이 필요하면 환경변수로 주입하십시오.

### 만료된 자격증명을 정리하는 경로가 없습니다

`LIVE`(활성 = 폐기 안 됨 **AND** 만료 전) 판정은 발급 상한 계산과 cas 폐기 대조 두 곳에만 쓰입니다 — **만료된 행은 상한 계산에서 빠지므로 잘리지 않고 그대로 쌓입니다.** 지금까지는 `cas.credentialsPerUser`(기본 10)가 사실상 사용자당 cas 키 총수의 상한이었는데, 이 버전부터는 그렇지 않습니다. 재발급될 때마다 만료된 옛 키가 nexus `cas_credentials` 표와 cas `access_keys` 표에 하나씩 영구히 남습니다(사람 계정이면 대략 하루 한 개꼴).

**보안 문제는 아닙니다** — 만료된 키는 cas 가 거부합니다(아래 「cas-server 최소 버전」 참조). 커지는 것은 관리 목록과 두 표뿐입니다. 정리가 필요하면 `GET /api/v1/admin/cas-credentials` 로 `expires_at` 이 지난 행을 찾아 운영자가 직접 폐기하십시오 — 이 버전에는 자동 정리가 없습니다.

### cas-server 최소 버전이 필요합니다

「토큰이 죽으면 CAS 도 죽는다」는 nexus 가 붙이는 `expires_at` 을 **cas 가 매 요청 올바르게 비교**해야 성립하는 다른 서버(`cas-server`)의 성질입니다. cas 의 만료 비교에는 이력이 있습니다.

```
< 0.1.13         문자열 사전순 비교 — 만료를 건 키가 전부 즉시 만료로 판정됩니다(늘 403)
0.1.13 ~ 0.1.23  DateTime 파싱으로 고쳤지만(cas-server b536cee) PostgreSQL 이 분이 0일 때
                 줄여 쓰는 오프셋(`+00`, `+00:00` 아님)을 못 읽어 파싱 실패 시 보수적으로
                 만료 취급합니다 — UTC(오프셋 +00)로 도는 배포는 여전히 늘 403 입니다
0.1.24 ~         두 형식을 다 읽습니다(cas-server 16edecb) — 만료일 기준으로 정확히 판정합니다
```

**cas-server `0.1.24` 미만을 핀한 배포에서는 이 기능의 핵심 주장(「만료되기 전까지는 그대로 쓸 수 있다」)이 성립하지 않습니다** — 만료를 건 CAS 자격증명이 만료일과 무관하게 즉시 거부될 수 있습니다. 올리기 전에 cas-server 버전을 `0.1.24` 이상으로 맞추십시오.

### 외부 IdP 토큰으로 nexus 를 부를 수 있습니다

이 서버 JWT · 로봇 토큰(`nxr_`)과 나란한 **세 번째 인증 갈래**입니다. 토큰의 `iss` 로 갈래를 고르므로 기존 두 갈래의 동작은 바뀌지 않습니다.

**입구가 둘이고, 갈리는 것은 「누가 토큰을 갈아 끼우는가」입니다.**

```
직접   Authorization: Bearer <IdP 토큰>          설정된 모든 발급자
       매 요청 그 토큰으로 부릅니다. 쿠버네티스는 kubelet 이 SA 토큰 파일을
       갈아 끼우므로 이 형태로 충분합니다

교환   POST /api/v1/auth/oidc/exchange           exchange: true 인 발급자만
       IdP 토큰을 주면 보통의 nexus 토큰(jwt.ttlHours)을 돌려줍니다.
       갈아 끼우는 주체가 없는 자리(노트북)를 위한 것입니다
```

`exchange` 를 자동 회전하는 토큰에 켜면 안 됩니다 — 1 시간짜리 SA 토큰이 `jwt.ttlHours` 짜리 토큰으로 바뀌어 그 회전이 사라집니다. 기본값이 `false` 인 이유입니다.

### 설정 — `auth.oidc.issuers`

```yaml
auth:
  oidc:
    issuers:
      - issuer: https://sso.example.com/realms/<realm>
        audience: <IdP 쪽에서 정한 값>
        exchange: true
      - issuer: https://kubernetes.default.svc.cluster.local
        audience: <파드 스펙의 projected 볼륨 audience 와 같은 값>
        jwksUri: https://<API 서버>:6443/openid/v1/jwks
        jwksAuth: serviceaccount
```

| 항목 | |
|---|---|
| `issuer` | 필수. 토큰의 `iss` 와 같아야 하고 `https://` 로 시작해야 합니다 |
| `audience` | 필수. 토큰 `aud` 안에 이 값이 **있으면** 통과합니다(포함 검사) |
| `exchange` | 선택, 기본 `false`. 위 교환 입구를 이 발급자에게 열지 |
| `jwksUri` | 선택. 없으면 `{issuer}/.well-known/openid-configuration` 에서 찾습니다. `issuer` 와 JWKS 호스트가 다를 때 씁니다 |
| `jwksAuth` | 선택. `serviceaccount` 하나만 받습니다. JWKS 조회에 파드 자신의 ServiceAccount 토큰을 싣습니다 |

**기동을 거부하는 경우** — `issuer` 가 비었거나 `https://` 가 아님 · `audience` 가 빔 · `jwksUri` 가 `https://` 가 아님 · `jwksAuth` 가 `serviceaccount` 가 아님 · 같은 `issuer` 가 두 번. `audience` 를 비운 채로 통과시키면 같은 발급자가 낸 아무 토큰이나 받게 되므로 미설정으로 두지 않고 기동을 막습니다.

**설정이 실제로 들어갔는지는 `GET /api/v1/admin/config-effective` 의 `auth.oidc_issuers` 로 봅니다** — `issuer` 와 `exchange` 만 싣고 `audience` 는 싣지 않습니다.

**목록이 비어 있는 것은 오류가 아니라 기능 꺼짐입니다.** 값을 지운 배포에서 서버가 뜨지 않으면 안 되므로, 빈 값과 `null` 은 빈 목록으로 읽습니다. 깨진 JSON 은 기동 실패입니다 — 그것은 오타이지 미설정이 아닙니다.

### 신원은 관리자가 등록합니다 — 자동 생성이 없습니다

**발급자만 설정하면 아무도 인증되지 않습니다.** 그 발급자의 토큰은 전부 `401` 이고, 로그에 `oidc identity is not registered` 로 남습니다.

```
POST   /api/v1/admin/oidc-identities            (issuer, subject) → 계정. 관리자 전용
GET    /api/v1/admin/oidc-identities            목록. ?user_id= 로 좁힐 수 있습니다
DELETE /api/v1/admin/oidc-identities/{id}       삭제
```

자동 생성을 넣지 않은 이유는 회수입니다. 클레임만으로 계정이 생기면 매핑을 지워도 다음 요청에 다시 생겨 **회수라는 것이 성립하지 않고**, 「그 네임스페이스에 파드를 띄울 수 있다」가 그대로 nexus 쓰기 권한이 됩니다.

**워크로드당(쿠버네티스) · 사용자당(Keycloak) 관리 API 호출이 한 번씩 생깁니다.** ServiceAccount 를 새로 만드는 것만으로는 아무 일도 일어나지 않습니다.

### superuser 와 `role = admin` 계정에는 붙일 수 없습니다

두 자리에서 막습니다 — **등록 시 `403`**, 그리고 **인증 시 `401`**(해석된 계정이 superuser 이메일이거나 `role = admin` 이면 거부). 관리 평면이 그 둘로 열리므로, 붙이면 IdP 침해가 그대로 관리 전권입니다. 한쪽만 막으면 「먼저 붙여 두고 나중에 그 주소를 superuser 로 지정」이 통과합니다.

### OIDC 토큰으로 부를 수 없는 경로가 셋입니다

```
POST   /api/v1/auth/refresh     403
POST   /api/v1/auth/password    403
DELETE /api/v1/auth/account     403
```

**`refresh` 를 막는 이유는 만료입니다.** 열어 두면 1 시간짜리 SA 토큰이 갱신만으로 `jwt.ttlHours` 짜리 토큰이 되어 반복되고, 자동 회전이 그 자리에서 사라집니다.

**뒤의 둘을 막는 이유는 다릅니다 — 이 요청이 비밀번호를 증명하지 않았기 때문입니다.** IdP 를 쥔 쪽이 계정의 비밀번호를 바꾸거나 계정을 지울 수 있으면 IdP 침해가 그대로 계정 탈취가 됩니다. 두 경로는 지금도 현재 비밀번호를 본문에 요구하는데, OIDC 요청은 그 확인의 전제(비밀번호로 인증했다)를 만족하지 않습니다.

**교환(`exchange: true`)으로 받은 토큰에는 셋 다 열려 있습니다** — 그것은 보통의 nexus 토큰입니다. 그리고 로봇 계정에는 이 셋이 원래부터 `403` 이므로, IdP 토큰을 직접 싣는 워크로드에서는 달라지는 것이 없습니다.

### 검증 규칙

- **`aud` 는 포함 검사이고, `aud` 가 없는 토큰은 거부합니다.** Keycloak 은 Audience 매퍼를 붙여도 `aud` 에 내장 클라이언트(`account` 등)를 함께 실으므로 동등 비교로는 전량 거부가 됩니다. **`azp` 는 보지 않습니다** — 클라이언트를 나누면 값이 갈리는 자리입니다.
- **알고리즘은 비대칭 여덟만 받습니다** — `RS256/384/512` · `PS256/384/512` · `ES256/384`. 대칭 계열과 `alg: none` 은 거부합니다. **설정으로 열지 않습니다.** `EdDSA` 와 `ES512` 는 지금 목록에 없습니다.
- **`email` 클레임이 있으면 `email_verified` 도 있어야 하고 `true` 여야 합니다.** 없으면 그대로 지나갑니다(쿠버네티스 SA 토큰이 여기입니다).
- `exp` · `nbf` 를 검증하고 시계 여유는 60 초입니다. **헤더에 `kid` 가 없는 토큰은 거부합니다** — 키를 고를 수 없기 때문입니다.
- **`401` 의 사유는 응답 본문이 아니라 로그의 `auth_error` 필드에 남습니다.** 응답 본문은 `unauthorized` 하나 그대로입니다.

```
malformed token                                      토큰 모양이 아님
unsupported alg                                      위 여덟 밖의 alg
token has no key id                                  헤더에 kid 가 없음
unknown key id                                       JWKS 에 그 kid 가 없음 (아래 JWKS 절)
oidc signature/claims rejected                       서명 · exp · nbf · aud · iss
oidc token has an empty subject                      sub 가 비었음
oidc token carries an unverified email               email 은 있는데 email_verified 가 아님
oidc identity is not registered                      (issuer, subject) 등록이 없음
oidc identity resolves to the superuser account      대상이 superuser 계정
oidc identity resolves to an admin account           대상 역할이 admin
```

**설정에 없는 발급자의 토큰은 이 목록에 걸리지 않습니다.** `iss` 로 갈래를 고르므로, 발급자를 잘못 적었거나 아직 설정하지 않았으면 그 토큰은 **이 서버 JWT 로 취급되어** `signature mismatch (jwt.secret 불일치?)` 같은 JWT 쪽 사유로 401 이 됩니다. 연동을 시작할 때 「등록이 안 됐다」와 「발급자 설정이 틀렸다」를 이 차이로 가르십시오.

### JWKS

서명 키는 발급자별로 캐시하고 모르는 `kid` 를 만나면 다시 가져옵니다. **기동 시 미리 받아 두지 않습니다** — IdP 장애가 기동 실패로 번지면 OIDC 를 쓰지 않는 요청까지 함께 멈춥니다.

```
재조회 하한   마지막 성공으로부터 60초. 그 안에는 다시 가져오지 않습니다
실패 백오프   조회가 실패하면 5초. 성공 하한과 섞지 않습니다
조회 타임아웃 5초 · 응답 상한 256KB · 리다이렉트 3회
```

**하한 안에서 모르는 `kid` 를 만나면 `401`(`unknown key id`)입니다.** 키가 회전한 직후 새 `kid` 로 서명된 토큰이 최대 60 초 동안 거부될 수 있습니다 — 옛 키를 함께 남기는 IdP(Keycloak 의 passive 키)에서는 그 창이 생기지 않습니다. 같은 발급자를 이미 조회 중이면 기다리지 않고 `401` 을 주고, 그 토큰은 다음 시도에서 통과합니다.

**조회 자체가 실패하면 `401` 이 아니라 `503` 입니다** — 토큰 잘못이 아니므로 재로그인으로 풀리지 않습니다. 로그에는 `JWKS 조회 실패` 가 발급자와 함께 남습니다.

**JWKS 를 평문으로 가져오지 않습니다.** `https` 에서 `http` 로 내려가는 리다이렉트를 거부하고, `jwksUri` 를 적지 않아 디스커버리로 찾는 경우 **문서가 광고한 `jwks_uri` 가 `https` 가 아니면 조회를 거부합니다**(그 발급자의 토큰이 `503`). TLS 종단 프록시 뒤의 IdP 가 `X-Forwarded-Proto` 없이 서서 `http://...` 를 광고하는 구성이 여기 걸립니다 — 그 경우 `jwksUri` 를 직접 적으십시오.

**`jwksAuth: serviceaccount` 를 쓸 때 알아야 할 것 둘입니다.**

```
토큰   /var/run/secrets/kubernetes.io/serviceaccount/token    조회할 때마다 다시 읽습니다
CA     /var/run/secrets/kubernetes.io/serviceaccount/ca.crt   신뢰 저장소에 더합니다
```

**두 파일이 없어도 기동은 성공합니다** — 대신 그 발급자의 JWKS 조회가 실패해 그 발급자 토큰이 전부 `503` 이고 로그에 `JWKS 조회 실패` 가 남습니다. 다른 발급자와 나머지 인증 갈래는 영향을 받지 않습니다.

### 회수 수단이 셋이고, 그중 하나는 nexus 에 보이지 않습니다

```
계정 정지(POST /api/v1/admin/users/active)      auth.revocationCacheTtlSecs (기본 5초)
                                                그 계정의 모든 갈래가 함께 막힙니다
매핑 삭제(DELETE .../oidc-identities/{id})      같은 상한. 그 신원 하나만 막습니다
ServiceAccount 삭제                             토큰 exp 까지 — nexus 에 보이지 않습니다
```

**앞의 둘은 같은 상한입니다** — 신원 캐시가 인증 캐시와 같은 설정 값을 씁니다. 운영자가 외울 상한을 늘리지 않으려고 새 설정 키를 만들지 않았습니다.

**세 번째를 회수 수단으로 쓰지 마십시오.** nexus 는 TokenReview 를 부르지 않고 서명과 `exp` 만 보므로, ServiceAccount 를 지워도 **이미 발급된 토큰은 `exp` 까지 그대로 통합니다.** 침해 대응의 본선은 계정 정지이고, 그 계정의 다른 자격증명까지 함께 막는 것도 그것뿐입니다.

### 승인 게이트와의 관계가 다른 갈래와 다릅니다

`auth.approvalRequired: true` 인 배포에서 사람·로봇 갈래는 미승인 계정에 토큰을 주지 않고 로그인·갱신이 `403` 입니다. **OIDC 갈래는 미승인 계정을 거부하지 않고 `viewer` 로 떨어뜨립니다** — 그 신원은 인증되고 조회가 됩니다(쓰기는 역할이 막습니다). 즉 「승인 전에는 아무것도 할 수 없다」가 이 갈래에서는 「승인 전에는 읽기만 된다」입니다.

### 지표 — `nexus_robot_accounts_without_active_token` 의 해석이 바뀝니다

OIDC 신원으로만 인증하는 로봇 계정은 `nxr_` 토큰을 설계상 하나도 갖지 않으므로 **이 게이지에 영구히 들어갑니다.** 「0 이 아니면 그 계정들의 CAS 자격증명이 살아 있다」는 해석은 이 버전부터 성립하지 않습니다. 이 값에 알림을 걸어 두셨으면 조건을 함께 보십시오 — 지표 쪽 조치는 이번 판에 넣지 않았습니다.

### 도입 순서

설정과 등록 중 무엇이 먼저여도 안전합니다. 발급자만 있고 등록이 없으면 그 토큰이 전부 `401` 이고, 등록만 있고 발급자가 비어 있으면 그 행들이 아무 일도 하지 않습니다.

```
① 이미지·차트 올림 (issuers 비어 있음 — 기능 꺼짐, 기존 동작과 같음)
② issuers 설정 후 재배포
③ 관리자가 신원 등록 → 워크로드·노트북 전환
④ 목록의 last_used_at 이 움직인 것을 확인한 뒤 그 워크로드의 nxr_ 토큰 폐기
```

④ 를 마지막에 두는 것이 무중단 전환이고, 로봇 토큰 회전과 같은 모양입니다. **`last_used_at` 은 첫 사용에서 곧바로 기록되고 그 뒤로는 1 시간에 한 번만 갱신됩니다** — 전환 여부는 첫 사용에서 바로 보이지만 「마지막으로 언제 썼나」는 최대 1 시간 낡습니다.

**`auth.revocationCacheTtlSecs: 0` 으로 둔 배포에서는 OIDC 요청 하나가 사용자 행을 두 번 읽습니다**(신원 해석과 인증이 각각). 기본값(5초)에서는 두 번째가 캐시에 맞아 왕복이 늘지 않습니다.

### 로봇은 CVAT 세션과 저장된 explorer 필터도 지우지 못합니다

차트 `0.3.7`(이미지 `0.1.10`)에서 로봇 계정의 **dataset · 버전 · 샘플 삭제**를 막았는데, 같은 근거가 걸리는 자리 하나가 빠져 있었습니다.

**사라지는 것에 아직 nexus 로 들어오지 않은 작업자 편집이 섞여 있습니다.** 세션 삭제는 CVAT project 를 통째로 지우므로 회수하지 않은 편집이 함께 사라집니다. `sealed` 는 이것을 지켜 주지 않고(세션은 seal 의 대상이 아닙니다), nexus 밖의 상태라 데이터베이스 백업에도 없습니다. 사람 토큰은 최대 `jwt.ttlHours`(기본 24 시간)이지만 로봇 토큰은 최장 365 일입니다.

**잠금은 여전히 풀 수 있습니다.** `close` 는 로봇도 부를 수 있어 샘플이 영구히 잠기지 않습니다.

**저장된 explorer 필터(subset)의 삭제도 같이 걸립니다** — `DELETE /subsets/{subset_id}` 가 로봇 계정에 `403` 입니다. subset 은 카탈로그 데이터가 아니라 조회 편의라 한동안 이 가드 밖에 있었는데, **되돌릴 수 없다는 점이 같습니다**(`sealed` 가 지켜 주지 않고 사라지면 화면에서 조용히 없어집니다). 생성 · 수정 · 조회 · 버전화(`POST /subsets/{subset_id}/version`)는 로봇도 그대로 부를 수 있습니다.

**`0.1.10` 의 Swagger 는 이미 이렇게 적혀 있었습니다.** 이 경로의 `403` 설명이 「쓰기 권한 없음(viewer) 또는 로봇 계정」인데 실제로는 로봇이 통과했습니다. 문서가 맞고 동작이 틀린 쪽이었고, 동작을 문서에 맞췄습니다.

### Swagger 의 `403` 설명을 실제 동작에 맞췄습니다

동작은 그대로이고 `/swagger-ui` 와 `/api-docs/openapi.json` 의 설명만 바뀝니다(이미지를 올려야 반영됩니다).

**⑴ 쓰기 엔드포인트 열아홉 곳이 로봇에 `403` 이라고 적혀 있었지만 실제로는 통과했습니다.** 로봇이 막히는 것은 **삭제 넷**뿐입니다(dataset · 버전 · 샘플 · CVAT 세션 · subset). `POST /ingest` · `/ingest/batch` · `POST /samples` · 태그 추가·삭제 · `PATCH /samples/dimensions` 는 `0.1.10` 에서도 로봇 토큰으로 되던 것이라 새로 열리는 것이 아닙니다 — **다만 그 설명을 보고 적재 전용 로봇을 만들지 않으셨다면 지금 만드셔도 됩니다.**

**⑵ 소유권을 이유로 `403` 이 난다고 적혀 있던 네 곳.** 차트 `0.3.6` 에서 인가가 역할로 정해진 뒤로 **소유권을 이유로 `403` 이 나오는 경로는 소유권 이관 하나뿐**입니다.

| 경로 | 이전 설명 | 지금 |
|---|---|---|
| `DELETE /datasets/{id}/versions/{version}` | 다른 유저가 소유한 데이터셋 — 삭제 권한 없음 | 쓰기 권한 없음(viewer) 또는 로봇 계정 |
| `PATCH /datasets/{id}` | 다른 유저가 소유한 데이터셋 — 수정 권한 없음 | 쓰기 권한 없음(viewer) |
| `POST /annotation-sessions/{id}/close` | 세션 생성자도 dataset 소유자도 아님 | 쓰기 권한 없음(viewer) |
| `POST /annotation-sessions/{id}/import` | 세션 생성자도 dataset 소유자도 아님 | 쓰기 권한 없음(viewer) |

**`PUT /api/v1/datasets/{dataset_id}/owner` 의 「현재 소유자가 아니거나 소유자가 없음」은 그대로입니다** — 그 경로는 실제로 현재 소유자를 요구하는 유일한 자리입니다.

클라이언트가 `403` 을 보고 소유권을 확인하러 가면 엉뚱한 곳을 파게 되므로, 상태 코드가 아니라 그 이유를 읽는 코드가 있다면 함께 보십시오.

### dataset 응답이 사람과 로봇을 구분합니다

**Dataset 을 돌려주는 자리 전부**에 **`created_by_kind`** 가 늘었습니다 — `GET /datasets`(목록) · `GET /datasets/{dataset_id}` · `POST /datasets` · `PATCH /datasets/{dataset_id}` · 태그 추가 · 태그 삭제. 값은 `human` 또는 `robot` 이고, `created_by` 가 비어 있으면 `null` 입니다.

지금까지 `created_by` 는 **불투명한 정수**였고 그것을 푸는 유일한 경로(`GET /api/v1/admin/users`)가 관리자 전용이라, 일반 사용자는 「이 데이터셋을 누가 만들었나」에 로봇인지 사람인지조차 답할 수 없었습니다.

**`null` 의 뜻은 하나입니다** — 생성자 기록이 없습니다. `datasets.created_by` 가 `ON DELETE SET NULL` 이라 계정을 지워도 고아 참조가 남지 않으므로, 값이 있으면 종은 항상 풀립니다. 기록이 없는 것은 버전 감사 추적(차트 `0.1.0` 이전) 시절에 만들어진 dataset 과 만든 계정이 삭제된 dataset 입니다.

**이름과 이메일은 드러내지 않습니다** — 종만 냅니다.

**호환성** — 응답에 필드가 느는 것뿐이라 기존 클라이언트는 그대로 동작합니다.

### `0.3.7` 문서의 틀린 문장 하나를 바로잡습니다

**동작이 아니라 저희 문서가 틀렸던 것입니다.** `0.3.7` 에서 로봇 계정의 dataset·version·sample 삭제를 막았는데, `docs/usage.md` 의 권한 요약 한 문장이 그것을 반영하지 못한 채 나갔습니다.

| | 문장 |
|---|---|
| `0.3.7` 에 나간 것 | 삭제도 서버 0.1.9부터 같다 — 담당자 조건이 빠졌고, **`viewer`만 지울 수 없다** |
| 맞는 것 | 담당자 조건이 빠졌다. 다만 삭제는 역할 위에 종을 하나 더 보아, `viewer` 에 더해 **로봇 계정도 지울 수 없다** |

**동작은 `0.3.7` 시점부터 지금까지 한 번도 바뀌지 않았습니다** — `403` 이 나가고 있었고 같은 문서의 로봇 절과 `403` 표는 그것을 정확히 적고 있었습니다. 한 문서 안에서 두 자리가 어긋나 있었던 것이라, 그 요약만 보고 「로봇으로도 지울 수 있다」로 읽으셨다면 그 부분만 정정하시면 됩니다.

`0.3.7` 패키지와 릴리스 본문에는 옛 문장이 그대로 남습니다. 이 절이 정정입니다.

### 롤백

**이 버전은 마이그레이션 `021` · `022` 를 추가하며, 이미지 `0.1.10` 이하로 롤백할 수 없습니다.** 롤백 가능한 하한은 이 버전의 이미지(`0.1.11`)입니다.

둘 다 기존 데이터를 고치지 않는 순수 가산형이라는 것과 무관합니다 — 서버는 기동 시 데이터베이스의 `_sqlx_migrations` 와 바이너리에 임베드된 마이그레이션 집합을 대조하고, 데이터베이스에 바이너리가 모르는 버전이 남아 있으면 **기동을 거부합니다(exit 1)**.

```
was previously applied but is missing in the resolved migrations
```

`helm rollback` 은 차트와 이미지만 되돌리고 적용된 스키마는 되돌리지 않으므로, 되돌리려면 `_sqlx_migrations` 에서 그 두 행을 지우거나 **업그레이드 전 `pg_dump` 스냅샷을 복원**해야 합니다. 올리기 전에 스냅샷을 뜨십시오.

**표와 컬럼을 지울 필요는 없습니다.** 구 이미지는 `oidc_identities` 를 읽지 않고 `cas_credentials.expires_at` 도 모르며, `NEXUS__AUTH__OIDC_ISSUERS` 는 모르는 키라 무시합니다. 지우면 다시 올라올 때 신원 등록을 처음부터 다시 해야 합니다.

**되돌린 뒤에는 이미 발급된 자격증명의 만료가 nexus 쪽에서만 안 보입니다** — 값은 cas 에 등록돼 있어 그대로 만료되고, 구 이미지는 그 사실을 목록에 싣지 못합니다.

### 올린 뒤 확인할 것

- 기동 로그에 `마이그레이션 완료 applied=2` 가 있는지(뒤따라 올라오는 파드는 `applied=0`)
- 올린 뒤 새로 발급한 CAS 자격증명의 `expires_at` 이 `null` 이 아닌지(`GET /api/v1/auth/cas-credentials`). **올리기 전에 발급된 행은 `null` 그대로여야 합니다** — 소급해 채우지 않습니다
- 로봇 토큰으로 `DELETE /subsets/<아무 UUID>` 가 `403` 인지. 사람 토큰으로는 `404` 여야 합니다
- `auth.oidc.issuers` 를 비워 둔 채로 올렸을 때 기존 로그인·로봇 토큰이 그대로인지
- 발급자를 채운 뒤 `GET /api/v1/admin/config-effective` 의 `auth.oidc_issuers` 에 그 항목이 실리는지. **비어 있으면 값이 안 들어간 것입니다** — env 키가 홑밑줄 `NEXUS__AUTH__OIDC_ISSUERS` 인지 확인하십시오(겹밑줄은 조용히 무시됩니다)
- 신원을 등록하기 전에 IdP 토큰으로 부르면 `401` 인지(등록 전 통과하면 안 됩니다)
- 등록한 뒤 그 토큰으로 `GET /api/v1/auth/me` 가 200 이고, **같은 토큰으로 `POST /api/v1/auth/refresh` · `POST /api/v1/auth/password` · `DELETE /api/v1/auth/account` 가 셋 다 `403`** 인지
- `exchange: false` 인 발급자의 토큰으로 `POST /api/v1/auth/oidc/exchange` 가 `403` 인지
- `role = admin` 계정을 대상으로 `POST /api/v1/admin/oidc-identities` 가 `403` 인지
- `jwksAuth: serviceaccount` 를 쓰는 발급자에서 배포 **몇 시간 뒤에도** 인증이 되는지(SA 토큰 재읽기 확인 — 배포 직후에는 어느 쪽이든 통과합니다)
- 로봇 토큰으로 `DELETE /annotation-sessions/<아무 UUID>` 가 `403` 인지. **사람 토큰으로는 `404`** 여야 합니다(가드가 종을 보는 것이지 전부 막는 것이 아닙니다)
- 로봇 토큰의 `POST /annotation-sessions/{id}/close` 는 그대로 되는지(잠금 해제 경로가 막히지 않았는지)
- `GET /datasets` 응답 항목에 `created_by_kind` 가 있는지
- 로봇 토큰으로 만든 dataset 이 `"robot"`, 사람이 만든 것이 `"human"` 인지
- `GET /datasets/{dataset_id}`(단건)도 목록과 같은 값을 주는지
- Swagger 에서 `DELETE /datasets/{id}/versions/{version}` 과 `PATCH /datasets/{id}` 의 `403` 설명에 소유권 문구가 없는지
- 로봇 토큰으로 `POST /ingest/batch` 가 통과하는지(위 ⑴ — 문서만 보고 적재 전용 로봇을 만들지 않으셨다면 여기서 확인하십시오)

## 0.3.7

image: `int2jieun/nexus-server:0.1.9` → `0.1.10`
digest: `sha256:c97625b9e32a0b407afdd4a5ba016bab0a3d22141b57b26e35c747a1ec3231dc`

**동작 변경** — 지금까지와 달라지는 것은 둘입니다. ⑴ SDK `nexus.connect()` 의 `save_cas_credentials` 기본값이 `True` 에서 `False` 로 바뀝니다(도입처 요청. 서버가 아니라 SDK `0.1.10` 의 변경입니다). ⑵ `POST /api/v1/admin/users/password-reset` 이 superuser 계정을 대상으로 삼으면 `403` 입니다 — `0.1.9` 까지는 통했습니다. **그 밖은 모두 새로 더해지는 것이라 쓰던 호출은 그대로 동작합니다.**
**마이그레이션** — `019_robot_accounts` 와 `020_favorite_groups` 가 첫 기동에서 자동 적용됩니다.

- **영향받는 테이블** — `users` 에 컬럼 하나(`kind`)가 붙고 `password_hash` 의 `NOT NULL` 이 제약으로 바뀝니다. `dataset_favorites` 에 컬럼 둘(`group_id`·`position`)이 붙습니다. `robot_tokens`·`favorite_groups` 신규 생성
- **예상 소요시간** — **표 재작성은 없습니다.** 컬럼 추가는 기본값이 상수라 기존 행을 건드리지 않고(PostgreSQL 11+), `NOT NULL` 해제는 메타데이터만 바꿉니다. **훑는 것은 `users` 의 CHECK 검증 하나**이고 그 비용만 계정 수에 비례합니다. 실제 소요는 기동 로그의 `마이그레이션 완료 applied=2 elapsed_ms=<소요>` 에 남습니다
- **잠금** — `users` 를 바꾸는 문장은 `lock_timeout` 을 3초로 두고 돕니다. **`users` 는 모든 인증 요청이 읽는 표라, 앞에 긴 트랜잭션이 걸려 있으면 그 문장이 락 큐에 서고 그 뒤의 인증 조회가 함께 갇힙니다** — 마이그레이션을 도는 새 파드뿐 아니라 서비스 중인 구 파드까지입니다. 3초 안에 잡지 못하면 기동이 실패하고 롤아웃만 멈춥니다
- **롤백** — **이 버전은 마이그레이션 `019`·`020` 을 추가하며, 이미지 `0.1.9` 이하로 롤백할 수 없습니다.** 아래 「롤백」 절을 보십시오

**설정 키** — 없음. 기동을 거부하는 설정 조합도 일곱 그대로입니다.
**지표** — 다섯이 늘었습니다(`nexus_cas_credential_revocations_pending` 과 로봇 넷). 아래 절에 있습니다.

**호환성 — 서버를 먼저 올리고 Python SDK 를 나중에 올리십시오.** SDK `0.1.10` 을 구 서버(appVersion `0.1.9`)에 붙이면 `ds.backfill_dims()` 가 **모드와 무관하게** `422` 를 받습니다.

```
422 unknown field 'overwrite', expected 'items'
```

SDK `0.1.10` 은 `overwrite` 를 요청에 **항상** 싣고(`overwrite=False` 여도 빼지 않습니다), 구 서버는 그 필드를 모르는 채 요청 전체를 거부하기 때문입니다. **채우기 모드로 조용히 되돌아가지 않습니다** — 호출 자체가 실패합니다. 발행된 `0.1.9` 이미지에 대고 실측한 값입니다.

같은 이유로 구 서버에서는 `ds.set_keypoint_info(...)` 가 `404` 이고, 로봇 토큰으로 붙는 경로도 없습니다(`0.1.10` 에서 처음 생깁니다). **나머지 SDK `0.1.10` 기능은 구 서버에서도 그대로 동작합니다** — `client.count_samples(...)` 가 쓰는 엔드포인트는 `0.1.9` 에 이미 있고, `save_cas_credentials` 기본값과 버전 삭제 `403` 메시지는 SDK 안에서 끝나는 변경입니다.

반대 순서(서버 `0.1.10` + SDK `0.1.9`)는 안전합니다. 구 SDK 는 `overwrite` 를 보내지 않고, 서버는 그 자리를 종전대로 채우기 모드로 처리합니다.

> 이 문단은 `nexus-server-0.3.7` 이 발행된 뒤에 보탰습니다. **발행된 릴리스 본문에는 없습니다.**

### 로봇(서비스) 계정 — 사람 없는 워크로드가 쓸 장수명 토큰

**관리자만 만들 수 있습니다.** 이메일·비밀번호·메일인증이 없고, 승인 게이트를 지나지 않습니다(만드는 행위 자체가 관리자의 조작입니다).

```
POST   /api/v1/admin/robots                            계정 생성
GET    /api/v1/admin/robots                            목록
DELETE /api/v1/admin/robots/{user_id}
POST   /api/v1/admin/robots/{user_id}/tokens           토큰 발급
GET    /api/v1/admin/robots/{user_id}/tokens
DELETE /api/v1/admin/robots/{user_id}/tokens/{token_id}
```

토큰은 `nxr_` 로 시작하는 47자 문자열이고 `Authorization: Bearer` 에 그대로 넣습니다. **평문은 발급 응답에만 한 번 실립니다** — 목록에는 `token_id`·`label`·`expires_at`·`revoked_at`·`last_used_at`·`created_at` 과, `revoked_at`·`expires_at` 으로 계산한 `is_active` 가 나옵니다. 평문도 해시도 나가지 않습니다.

> 이 목록은 `nexus-server-0.3.7` 이 발행된 뒤에 고쳤습니다 — 처음에는 앞의 다섯만 적고 「만 나옵니다」로 끝냈는데 실제 응답에는 둘이 더 있습니다. **발행된 릴리스 본문과 패키지에는 옛 문장이 그대로 있습니다.**

**계정 1 : 토큰 N 입니다.** 새 토큰을 발급하고, `last_used_at` 으로 배포가 끝난 것을 확인한 뒤, 옛 토큰을 폐기하면 중단 없이 회전합니다.

**만료가 강제입니다.** 발급할 때 `expires_in_days`(1~365)가 **필수**입니다. 기본값을 두지 않았습니다 — 두면 아무도 적지 않아 「무기한이 아니다」가 형식만 남습니다.

**사람/로봇은 `GET /api/v1/admin/users` 응답의 `kind`(`human`/`robot`)로 갈립니다.**

SDK 는 `nexus.connect(robot_token=...)` 이거나 환경변수 `NEXUS_ROBOT_TOKEN` 입니다.

#### 로봇에 걸린 제한 셋

**⑴ 역할 상한이 `editor` 입니다.** 로봇에 `admin` 을 줄 수 없습니다. 관리 엔드포인트는 설정 `auth.superuserEmail` 계정 **또는** `users.role = 'admin'` 계정 둘 다 통과하므로, `admin` 로봇의 365일 토큰은 그대로 관리 평면 전권이 됩니다. 계정 생성·`users/role`·`users/approve` 세 입구에서 모두 거부됩니다.

**⑵ dataset·version·sample 을 지울 수 없습니다**(`403`). 적재·수정·seal·이름 변경·fork 는 됩니다. 사람 토큰은 최대 `jwt.ttlHours`(기본 24시간)이고 로봇 토큰은 최장 365일입니다 — 그 값 하나로 sealed 가 아닌 모든 dataset 을 지울 수 있는 것은 장수명 자격증명에 붙일 권한이 아니라는 판단입니다.

**⑶ `POST /api/v1/auth/refresh` 가 `403` 입니다.** 열어 두면 로봇 토큰으로 24시간 JWT 를 받고 그것을 반복해 만료 강제가 우회됩니다.

로봇은 superuser 로 지정할 수 없고(그 이메일이 로봇 계정이면 기동이 실패합니다), 관리자가 로봇의 비밀번호를 재설정할 수도 없습니다(통하면 로봇에 로그인 경로가 생깁니다).

#### 폐기와 만료가 듣는 시점이 다릅니다

**폐기는 최대 `auth.revocationCacheTtlSecs`(기본 5초)만큼 늦게 듣습니다. 만료는 늦지 않습니다.** 인증 경로가 판정을 캐시하는데, 없는 토큰은 캐시하지 않으므로 「없는 토큰이 통과하는 창」은 생기지 않습니다. 만료 비교는 캐시와 무관하게 매 요청 계산합니다.

**주의: CAS 자격증명이 토큰보다 오래 삽니다.** nexus 가 발급하는 CAS 자격증명에는 만료가 없습니다. 마지막 활성 토큰을 **폐기**하면 CAS 자격증명도 함께 폐기되지만, **만료**는 아무도 호출하지 않는 사건이라 그 경로가 없습니다. 아래 `nexus_robot_accounts_without_active_token` 이 그 상태를 드러냅니다.

### 지표 다섯이 늘었습니다

`GET /_internal/metrics` 는 그대로이고(Secret 에 `NEXUS__METRICS__TOKEN` 을 넣은 배포에서만 열립니다) 시리즈가 여섯에서 열하나가 됩니다.

| 시리즈 | 무엇 |
|---|---|
| `nexus_cas_credential_revocations_pending` | 미처리 CAS 자격증명 폐기 건수 |
| `nexus_robot_tokens_active` | 폐기되지 않았고 만료 전인 로봇 토큰 수 |
| `nexus_robot_tokens_expiring_soon` | 그중 7일 안에 만료되는 것 |
| `nexus_robot_token_min_expires_in_seconds` | 가장 가까운 만료까지 남은 초 |
| `nexus_robot_accounts_without_active_token` | 활성 토큰이 하나도 없는 로봇 계정 수 |

**첫째는 미처리가 없어도 `0` 으로 나옵니다.** 시리즈를 빼면 「미처리가 없다」와 「지표가 안 나온다」가 구분되지 않고, 그 구분이 이 값의 존재 이유입니다 — 관리자가 화면을 열지 않아도 감시가 봅니다.

**`nexus_robot_token_min_expires_in_seconds` 는 활성 토큰이 없을 때 `+Inf` 입니다.** `0` 을 내면 「임박」으로 읽히고, 시리즈를 빼면 옛 값이 그대로 남습니다(레코더에 idle timeout 이 없습니다). `< 임계값` 형태의 경보를 쓰시면 토큰이 없어질 때 저절로 풀립니다.

토큰별 라벨은 붙이지 않습니다 — 회전할 때마다 시리즈가 늘고, 라벨이 운영 문자열이라 지표에 그대로 노출됩니다. 「누가 만료되는가」는 `GET /api/v1/admin/robots` 가 답합니다.

**이 다섯만 DB 를 조회합니다.** 한 왕복이고 250ms 를 넘기면 그 다섯만 생략한 채 나머지를 냅니다 — 풀이 말라 조회가 실패해도 풀·유입 제어 지표는 그대로 나옵니다. **readiness 전용 풀(크기 1)은 쓰지 않습니다.** 스크레이프가 그 하나를 잡으면 readiness 가 굶어 파드가 서비스에서 빠지는데, 그것이 `0.3.6` 에서 두 풀을 나눈 이유와 같은 모양의 사고입니다.

### 필터 옵션별 개수 — `POST .../facets/counts`

사이드바의 옵션 옆에 붙일 숫자를 줍니다.

```
POST /datasets/{dataset_id}/versions/{version}/facets/counts?field=<path>
```

바디는 `.../samples/explorer` 와 같은 필터입니다.

```jsonc
{ "field":"det_gt.label", "computed":true, "truncated":false,
  "counts":[{"value":"car","count":8500},{"value":"pedestrian","count":3120}] }
```

**단위가 샘플입니다. 같은 자리의 `GET .../histogram` 과 숫자가 다릅니다.** `Car (8,500)` 은 박스 8,500개가 아니라 Car 가 든 8,500장입니다. 이 숫자가 하는 일이 「누르면 나올 결과 수」의 예고라 그렇습니다. `histogram` 은 종전대로 인스턴스 수를 주고 필터도 받지 않습니다 — **두 숫자가 다른 것이 정상입니다.**

**`computed: false` 를 「0건」으로 그리면 안 됩니다.** `true` 일 때만 목록에 없는 값이 0건입니다. `false` 는 제한 시간(3초) 안에 못 셌다는 뜻이라 숫자 없이 목록만 그려야 합니다.

**`GET .../facets` 와 나눈 것이 대량 데이터셋에 대한 안전장치입니다.** 값 목록은 즉시 열리고 숫자는 도착하는 대로 채워집니다. 합쳤으면 개수가 느린 dataset 에서 사이드바 자체가 느려집니다. 제한은 트랜잭션 `statement_timeout` 이라 시간을 넘기면 PostgreSQL 이 스스로 중단합니다 — 애플리케이션 쪽 타임아웃은 기다리기를 그만두는 것이지 백엔드를 멈추는 것이 아니어서 커넥션이 계속 물려 있습니다.

교차필터는 **그 필드 자신의 필터만 뺍니다.** `label = car` 를 고른 채 label 목록을 펴면 car 말고 전부 0 이 되어 목록이 쓸모없어지기 때문입니다. 다른 필드의 필터는 반영합니다.

개수가 붙는 field 는 다섯입니다 — `tags`·`meta.<enum|bool|string>`·`group_key`·`<group>.label`·`<group>.component.type`. 나머지는 `400` 입니다.

### 즐겨찾기 그룹(폴더)

전부 유저 스코프입니다. `GET /datasets` 응답에 `favorite_group_id` 와 `favorite_position` 이 늘어납니다(즐겨찾기가 아닌 항목은 둘 다 `null`).

```
POST   /api/v1/datasets/favorites/groups              그룹 생성
GET    /api/v1/datasets/favorites/groups              사이드바 트리 전체
PATCH  /api/v1/datasets/favorites/groups/{group_id}   이름 변경
DELETE /api/v1/datasets/favorites/groups/{group_id}
PUT    /api/v1/datasets/favorites/layout              그룹 순서·소속·그룹 내 순서
```

**레이아웃은 하나의 요청이 셋을 다 정합니다.** 배열 순서가 곧 순서입니다. 멱등이고, 두 탭이 각각 옮겨도 마지막 쓰기가 정해집니다 — 상대 이동(「d1 을 d7 뒤로」)은 그렇지 않습니다.

**전체를 요구합니다.** 즐겨찾기한 dataset 이 하나라도 빠지거나 중복되면 `400` 이고 본문에 그 목록이 담깁니다. 부분 갱신은 「안 적은 것은 어디로 가는가」가 정해지지 않고, 그 애매함이 사이드바에서 항목이 조용히 사라지는 증상으로 나옵니다.

순서는 조밀한 정수를 통째로 다시 쓰는 방식입니다. 사용자당 수십 개 규모라 간격이 닳지 않고, 그래서 주기적 재배치가 필요 없습니다.

그룹을 지우면 안의 즐겨찾기는 미분류로 빠집니다(사라지지 않습니다). 새 즐겨찾기는 미분류의 맨 뒤에 붙습니다.

### 샘플 목록의 임의 위치 이동 — `offset`

`POST .../samples/explorer` 바디에 `offset`(앞 N개 건너뛰기)이 붙습니다. 화면 하단 위치 바를 임의 지점으로 끌 때 씁니다. 총 개수는 기존 `.../samples/explorer/count` 그대로입니다.

**`offset` 과 `cursor` 를 함께 주면 `400`** 입니다. 「앞에서 N개 건너뛴다」와 「이 id 뒤부터」가 겹쳐 뜻이 정해지지 않고, 한쪽을 조용히 무시하면 화면이 엉뚱한 자리를 가리키는데 증상만으로는 어느 쪽이 무시됐는지 알 수 없습니다.

**깊은 `offset` 은 비쌉니다** — 건너뛸 행을 데이터베이스가 세어 나갑니다. 위치로 점프한 뒤의 연속 스크롤은 `cursor` 로 이어가는 것이 맞습니다.

### 취소된 요청이 자기 로그 줄을 남깁니다

클라이언트가 응답 전에 연결을 끊으면 요청이 그 자리에서 사라지고 **완료 줄이 나오지 않습니다.** 그 사이 돌던 쿼리는 취소되면서 그때까지의 소요가 PostgreSQL 의 느린 문장으로 기록되는데, 실제로 60초 걸린 쿼리가 아닌데 `elapsed≈59.96s` 로 남습니다.

지금까지 그 구분법은 「느린 문장이 있는데 대응하는 완료 줄이 없으면 취소」였습니다. **없는 것을 보고 판단하는 방법**이라 로그 보존 창이 짧으면 성립하지 않습니다.

이제 `요청이 취소됐다 — 클라이언트가 응답 전에 연결을 끊었다` 가 `WARN` 으로 남고, 같은 줄에 `request_id`·`uri`·`elapsed_ms` 가 실립니다. 그 시각의 느린 문장과 직접 맞춰 볼 수 있습니다.

### `meta.keypoint_info` 의 새 구조와 CVAT skeleton 연결선

`meta.keypoint_info` 의 값이 이름 배열에서 `{"labels": [...], "edges": [[...]]}` 로 확장됐습니다. 색인 키는 그대로 컴포넌트 키입니다.

**옛 모양을 계속 읽습니다.** 이미 적재된 샘플은 다시 적재하지 않는 한 그대로이고, 그 dataset 들의 CVAT skeleton 은 종전처럼 관절 이름만 붙고 연결선이 없습니다.

**`edges` 가 있으면 CVAT skeleton 에 연결선을 그립니다.** `edges` 의 원소는 쌍이 아니라 **경로**입니다 — `[3, 2, 1, 0]` 은 3-2·2-1·1-0 을 잇는 사슬 하나입니다.

심는 경로를 따로 뒀습니다.

```
PATCH /datasets/{dataset_id}/versions/{version}/samples/keypoint-info
```

**인스턴스를 건드리지 않습니다.** 같은 결과를 annotation 왕복(`GET .../annotations` → 고침 → `PUT`)으로도 낼 수 있지만, 그쪽은 샘플마다 그 버전의 인스턴스를 통째로 다시 씁니다 — 정적 골격 정의 하나를 바꾸자고 GT 전체를 재작성하게 됩니다.

**병합이지 교체가 아닙니다.** 적어 보낸 컴포넌트 키만 덮고 나머지 키와 `meta` 의 다른 필드는 보존합니다. **버전은 대상을 고르는 데만 쓰입니다** — `samples.meta` 는 버전 격리가 없어 쓴 값은 그 샘플을 담은 모든 버전이 함께 봅니다. 같은 이유로 sealed 버전에서도 됩니다(`PATCH /samples/dimensions` 와 같은 규율입니다 — seal 이 박제하는 것은 인스턴스이고 `samples.meta` 는 얼리지 않습니다).

옛 배열 모양, 빈 `labels`, **관절 수 밖을 가리키는 `edges` 인덱스**는 `400` 입니다. 대상이 10,000건을 넘으면 `?confirm=<개수>` 가 필요합니다.

SDK 는 `ds.set_keypoint_info(...)` 입니다. 이미 열려 있는 CVAT 세션은 영향받지 않습니다(라벨 해석이 세션 생성 시점에 고정됩니다).

### `password-reset` 에 superuser 가드가 없었습니다

**`0.1.9` 까지 `POST /api/v1/admin/users/password-reset` 이 superuser 계정을 대상으로 삼는 것을 막지 않았습니다.** 같은 관리 평면의 `users/role`·`users/active` 에는 그 가드가 있었고 이 경로만 빠져 있었습니다.

관리 엔드포인트는 설정 `auth.superuserEmail` 계정 **또는** `users.role = 'admin'` 계정 둘 다 통과합니다. 그래서 `role=admin` 인 계정이 superuser 의 비밀번호를 재설정하고 그 계정으로 로그인하면 **강등도 정지도 되지 않는 관리자**가 됩니다(그 둘에는 가드가 있습니다). 운영자의 break-glass 경로도 함께 막힙니다.

**무인증 권한 상승은 아닙니다** — 이미 `role=admin` 인 주체만 가능합니다.

이 버전에서 `403` 입니다.

### SDK `0.1.10` — 기본값 하나가 뒤집힙니다

**`nexus.connect()` 의 `save_cas_credentials` 기본값이 `True` 에서 `False` 가 됩니다.** 자동 발급은 그대로 받고 그 프로세스 안에서 쓰이지만 설정 파일에 남기지 않습니다. 도입처 요청이고, 그 경로를 타는 소비자가 아직 없어 지금 뒤집는 비용이 0 이라는 판단이 근거입니다. `save_cas_credentials=True` 는 옵션으로 남습니다. 환경변수(`CAS_KEY_ID`/`CAS_SECRET`)가 이기는 순서는 그대로입니다.

나머지는 더해지는 것입니다.

- `nexus.connect(robot_token=...)` 또는 환경변수 `NEXUS_ROBOT_TOKEN` — 로그인 없이 붙습니다
- `ds.set_keypoint_info(...)` — 위 골격 정의 심기
- `ds.backfill_dims(overwrite=True)` — 지금까지는 `meta.width/height` 가 **비어 있는** 샘플만 채웠습니다. 이 모드는 **기록된 값도 실측값으로 교체합니다** — 적재 당시 `ann.json` 이 들고 있던 선언값 자체가 틀린 경우가 채우기 모드로는 닿지 않기 때문입니다. `dry_run=True` 가 개수가 아니라 변경 목록(`from` → `to`)을 주므로 먼저 돌려 보십시오
- `client.count_samples(...)` — 필터에 걸리는 샘플 수만 묻습니다(목록을 받지 않습니다)
- 버전 삭제가 `403` 일 때의 메시지에서 담당자 조건을 뺐습니다. 차트 `0.3.6` 에서 삭제가 역할만 보게 바뀐 뒤로 그 문구가 틀린 원인을 가리키고 있었습니다

### 롤백

**이미지 `0.1.9` 이하로 롤백할 수 없습니다.** `019`·`020` 이 적용된 데이터베이스에서는 옛 이미지가 sqlx 부기 검사에 걸려 기동을 거부합니다. 스키마 변경 자체는 추가만 하는 것이지만 그것과 무관합니다.

롤백 가능한 하한은 `0.1.10` 자신입니다 — 같은 마이그레이션 집합을 가진 더 낮은 이미지가 없습니다. **되돌려야 하면 `_sqlx_migrations` 에서 `019`·`020` 행을 직접 지우거나 업그레이드 전 DB 스냅샷(`pg_dump`)을 복원해야 합니다.** 행을 지우는 쪽은 스키마가 남은 채 부기만 되돌리는 것이라, 옛 이미지가 모르는 컬럼(`users.kind` 등)이 그대로 있는 상태로 돕니다 — 추가만 하는 변경이라 동작하지만 되돌린 것이 아니라 감춘 것입니다.

차트만 `0.3.6` 으로 되돌리는 것은 됩니다(이미지를 함께 내리지 않는 경우). 이 차트 버전은 템플릿을 바꾸지 않았습니다.

> 이 문단은 `nexus-server-0.3.7` 이 발행된 뒤에 보탰습니다. **발행된 릴리스 본문에는 없습니다.**

### 올린 뒤 확인할 것

- `GET /_internal/metrics` 에 `nexus_cas_credential_revocations_pending` 이 있는지. **값이 `0` 이어도 나와야 합니다**
- `nexus_robot_accounts_without_active_token` — 로봇을 만들기 전이므로 `0` 입니다
- `role=admin` 계정 토큰으로 superuser 이메일에 `POST /api/v1/admin/users/password-reset` 이 `403` 인지
- `GET /api/v1/admin/users` 응답에 `kind` 가 있는지
- `GET /datasets` 응답에 `favorite_group_id`·`favorite_position` 이 늘었는지
- 기동 로그의 `마이그레이션 완료 applied=2 elapsed_ms=<소요>`

## 0.3.6

image: `int2jieun/nexus-server:0.1.8` → `0.1.9`
digest: `sha256:d681f856ea655eb9ea76e3a5288bc78b57dc79258f7695ff04c7d21d353a8deb`

**동작 변경** — 넷입니다. ⑴ 적재(`POST /ingest`·`/ingest/batch`)가 포화에서 `429` + `Retry-After: 1`(지금까지는 무한 대기). ⑵ `/_internal/health`가 전용 커넥션으로 판정 — readiness 실패는 이제 "DB에 못 닿는다"만 뜻합니다. ⑶ **삭제에서 담당자 조건이 빠집니다** — `editor` 이상이면 담당자와 무관하게 지울 수 있습니다. ⑷ `GET /_internal/metrics` 신설(Secret에 토큰을 넣은 배포에서만). 각각 아래 절에 있습니다. CAS 자격증명 자동 발급은 기본값이 기존 동작이라 `cas.adminKeyId`를 채운 배포에서만 켜집니다.
**마이그레이션** — `018_cas_credentials`가 첫 기동에서 자동 적용됩니다.

- **영향받는 테이블** — `cas_credentials` 신규 생성. 기존 테이블은 건드리지 않습니다(`users`에 거는 외래키 하나가 붙고, 그 순간 짧은 잠금이 걸립니다)
- **예상 소요시간** — 빈 테이블 하나와 부분 인덱스 둘이라 기존 행 수와 무관하게 밀리초 단위입니다
- **롤백** — **이 버전은 마이그레이션 `018` 을 추가하며, 이미지 `0.1.8` 이하로 롤백할 수 없습니다.** 추가만 하는 변경이지만 스키마와 무관하게 sqlx 부기 검사가 기동을 거부합니다. 아래 「롤백」 절을 보십시오
**설정 키** — `ingest.admissionWaitMs`(`""`), `cas.adminKeyId`(`""`), `cas.credentialsPerUser`(`""`)와 Secret의 `NEXUS__CAS__ADMIN_SECRET`·`NEXUS__METRICS__TOKEN`. 다섯 다 비우면(기본) 새 기능은 서버 기본값으로 돕니다.

### 적재 한 건이 전 사용자의 API를 내리던 것을 고쳤습니다

`POST /ingest/batch`가 DB 커넥션 풀을 다 쓰면 **같은 풀을 쓰던 `/_internal/health`가 함께 굶어** readiness가 실패했고, 파드가 서비스 엔드포인트에서 빠지면서 적재 정체가 전면 중단으로 번졌습니다. 적재를 보낸 쪽만이 아니라 웹 화면을 보던 사람까지 끊깁니다. 셋을 함께 고쳤습니다.

**⑴ readiness를 워크로드 풀에서 뗐습니다.** `/_internal/health`는 크기 1의 별도 풀로 ping합니다. 적재가 자리를 전부 써도 200이고 응답 본문의 뜻은 그대로입니다. **readiness 실패의 의미가 「DB에 못 닿는다」 하나로 좁아집니다.** `/_internal/live`는 지금까지처럼 의존성을 보지 않습니다.

**⑵ 적재에 서버측 유입 제어를 두었습니다.** 동시 실행 상한은 `database.maxConnections - 4`이고(4는 조회·관리·seal 몫), 자리가 없으면 `ingest.admissionWaitMs`(기본 3000ms)만큼 기다린 뒤 **`429` + `Retry-After: 1`**입니다. `/ingest`(단건, 자리 1개)와 `/ingest/batch`(`ingest.batchItemConcurrency`개) 둘 다 지납니다 — 한쪽만 걸면 위의 예약 4가 지켜지지 않습니다. 한 클라이언트는 다른 클라이언트가 자리를 몇 개 쓰는지 알 수 없으므로 이 조정은 서버만 할 수 있습니다.

**클라이언트 쪽 준비** — `int2nexus-sdk`는 `0.1.9`부터 `Retry-After`를 존중해 지수 백오프로 물러납니다(최대 8회). 직접 HTTP를 부르는 코드도 같게 고쳐 두십시오 — 그러지 않으면 포화 구간의 적재가 실패로 기록됩니다. **처리량이 줄지는 않습니다** — 상한을 넘던 요청이 무한 대기 대신 429로 돌아올 뿐이고, 그 상한은 지금까지도 풀 고갈로 실질적으로 걸려 있던 값입니다.

**⑶ 불변식이 「동시 적재자 전원의 합」에 걸린다는 것을 `values.yaml`에 적었습니다.** 이 관계가 문서에 없던 탓에, 가이드의 `workers=8`을 그대로 따르는 사용자 여럿이 동시에 적재하면 상한을 몇 배로 넘길 수 있었습니다.

### 적재 로그가 인스턴스마다가 아니라 배치마다 한 줄입니다

대량 적재에서 `catalog::instance`가 요청 하나에 90줄 넘게 INFO를 남겨 **컨테이너 로그 보존 창을 분 단위로 줄였습니다.** 그 줄은 `DEBUG`로 내렸고, 대신 배치가 끝날 때 `적재 배치 완료 items=<건수> ok=<성공> failed=<실패> versions=<버전 수> elapsed_ms=<소요>` 한 줄을 남깁니다. 같은 릴리스에서 스키마 관측(`dataset_schema_meta_fields`·`dataset_schema_labels`·`dataset_schema_components`) 기록을 **샘플마다가 아니라 배치당 데이터셋별 1회**로 모았습니다 — 대량 이관에서 이 문장이 반복 실행되며 남기던 죽은 튜플과 WAL이 그만큼 줄어듭니다.

### 기동을 거부하는 설정 조합이 하나 늘었습니다

**`database.maxConnections - 4`가 `ingest.batchItemConcurrency`보다 작으면 서버가 기동하지 않습니다.**

그 조합에서는 배치 한 건이 잡아야 할 자리보다 총 자리가 적어, **부하가 0이어도 `POST /ingest/batch`가 항상 `429`**입니다. 지금까지는 조용히 기동해서 모든 배치 적재가 실패했고, 증상(`429` + `Retry-After`)이 "서버가 바쁘다"로 읽혀 원인을 가리키지 않았습니다. 단건 적재(`POST /ingest`, 비용 1)는 멀쩡히 도는 것도 진단을 어렵게 합니다.

**기본값(`16` / `3`)은 자리 12라 안전합니다.** `maxConnections`를 `6` 이하로 내릴 때 처음 걸리고, 그때 오류 메시지가 올려야 할 값을 함께 알려 줍니다. 작은 DB에 맞춰 `maxConnections`만 낮추는 것은 자연스러운 조작이라 문서로 두는 대신 기동에서 막았습니다.

### `GET /_internal/metrics` — Prometheus 지표를 냅니다

**Secret에 `NEXUS__METRICS__TOKEN`을 넣으면 켜집니다. 비우면(기본) 그 경로는 404입니다.**

지금까지 이 서버는 지표를 하나도 내지 않았습니다. 2026-08-27 중단에서 「DB 커넥션 풀이 말랐다」를 앱이 말해 주지 못해, 도입처가 PostgreSQL의 active 백엔드 수를 보고 역산해야 했습니다.

| 시리즈 | 무엇 |
|---|---|
| `nexus_db_pool_connections` | 워크로드 풀의 현재 커넥션 수(상한이 아닙니다) |
| `nexus_db_pool_idle_connections` | 그중 유휴. `현재 - 유휴 = 사용 중` |
| `nexus_db_pool_acquire_timeouts_total` | 풀 획득 타임아웃 누적. **이 값이 오르기 시작하는 순간이 사고의 시작점입니다** |
| `nexus_ingest_permits_total` | 적재 자리 수(`database.maxConnections - 4`) |
| `nexus_ingest_permits_available` | 그중 비어 있는 자리 |
| `nexus_ingest_rejected_total` | 유입 제어가 `429`로 돌려보낸 누적 건수 |

**셋째는 `/_internal/health`로 대신할 수 없습니다.** readiness는 전용 커넥션으로 ping하므로 워크로드 풀이 말라도 200입니다 — 「DB는 살아 있는데 앱이 커넥션을 못 받는」 구간에 답하는 값은 그 카운터뿐입니다.

**나머지 엔드포인트와 달리 JWT가 아니라 별도 bearer를 받습니다.** 스크레이퍼는 로그인할 수 없고, JWT를 쓰게 하면 모니터링 스택이 카탈로그 전체를 읽는 계정을 들고 있어야 합니다. 토큰 값에 길이·문자셋 제약은 없습니다. 닫을 때 `401`이 아니라 `404`인 것은 `auth.docsEnabled`와 같은 이유입니다 — `401`은 「여기 뭔가 있다」를 알려 줍니다. 토큰이 설정된 배포에서 값이 틀렸을 때만 `401`입니다.

**DB를 조회하지 않으므로 15초 주기도 부담이 없습니다.** 설정 여부는 `GET /api/v1/admin/config-effective`의 `metrics.token_set`으로 확인합니다 — 기동 로그를 놓쳐도 다시 볼 수 있습니다.

### 삭제에서 담당자 조건을 뺐습니다 — 역할만 봅니다

**`editor` 이상이면 담당자와 무관하게 버전과 샘플을 지울 수 있습니다.** dataset을 직접 지우는 엔드포인트는 없고, **마지막 버전을 지우면 dataset이 함께 사라집니다** — 즉 그 한 요청이 남의 dataset을 통째로 날릴 수 있는 경로입니다. 차트 `0.3.4`(appVersion `0.1.7`)의 "담당자 본인이거나 admin"을 되돌립니다 — 그 제한을 요청했던 쪽이 철회했고, 논거가 맞았습니다. 적재·수정·seal·이름변경·fork가 이미 `editor` 이상이면 남의 dataset에도 되는 상태에서 **삭제만 막는 것은 가드가 되지 못하고**, 가드가 있다고 믿게 만들 뿐입니다.

| 역할 | 삭제 |
|---|---|
| `viewer` | 안 됩니다 |
| `editor` | **담당자와 무관하게 모든 dataset의 버전·샘플** |
| `admin` | 전체 |

**`owner_user_id`는 이제 인가에 관여하지 않습니다** — 목록 필터(`mine`·`unowned`)와 인수 대기 관리에만 쓰입니다. 담당자가 비어 있는 dataset(계정 삭제로 생깁니다)도 `editor`가 지웁니다(`0.3.4`에서 admin 전용이던 것이 함께 풀립니다). `viewer` 강등이 삭제를 막는 것은 그대로이고, 판정에 남은 것이 역할 하나라 이제 그것이 전부입니다. **되돌릴 수 없는 데이터를 지키는 것은 `sealed`입니다** — sealed 버전은 누구도 지울 수 없습니다.

**운영 조치** — 되돌릴 수 없는 동작이 넓은 역할에 열립니다. `delete_cas=true`를 쓰는 자동화가 있으면 올리기 전에 확인하십시오 — **객체(키)는 그 자리에서 사라지고, 바이트는 cas GC가 회수합니다.** 되살리는 API는 없으므로 그 사이가 복구 창은 아닙니다. 명시하지 않으면 기본값 `false`라 객체는 보존됩니다.

### CAS 자격증명 자동 발급 — 운영자가 나눠주던 것을 nexus가 대신합니다

지금까지는 SDK를 쓰려는 사람마다 운영자가 CAS 자격증명을 만들어 전달했습니다. 이 값을 채우면 사용자가 `nx.connect()`로 접속할 때 nexus가 그 사람 몫을 자동으로 발급해 SDK 설정 파일에 저장합니다.

**기존 환경변수·설정 파일 값이 그대로 이깁니다.** `CAS_KEY_ID`/`CAS_SECRET`이 이미 있는 배포(CI·학습 파드 포함)는 아무것도 바뀌지 않습니다 — 자동 발급은 그 값이 **비어 있을 때만** 일어납니다.

**평문 secret은 저장하지 않습니다.** DB에 남는 것은 키 id와 소유자·라벨·발급 시각·폐기 상태뿐입니다(`018_cas_credentials`가 담는 내용). cas가 평문을 발급 응답에서 한 번만 주고, nexus는 SDK에 전달한 뒤 버립니다 — 잃어버리면 새로 발급받아야 합니다.

**누가 어떤 키를 갖고 있는지는 볼 수 있습니다.** 본인은 `GET /api/v1/auth/cas-credentials`(폐기된 것까지), 관리자는 `GET /api/v1/admin/cas-credentials`로 전체를 봅니다 — `?email=`로 사람을 좁히고 `?pending=true`로 "회수했다고 믿는데 cas에 아직 살아 있는" 것만 셉니다. 한 사람이 기기마다 여러 개를 가질 수 있고(`cas.credentialsPerUser`, 기본 10), 상한을 넘기면 **발급이 끝난 뒤** 가장 오래된 활성분이 폐기됩니다(발급 전에 자르면 발급 실패 시 멀쩡하던 것을 잃습니다).

**역할 변경·계정 정지·계정 삭제가 그 사람의 CAS 자격증명을 전부 폐기합니다.** 지금까지는 `viewer`로 강등하거나 계정을 정지해도 CAS에 직접 쓰는 권한은 살아 있었습니다.

**`cas.adminKeyId`/`cas.adminSecret` 둘 다 비면(기본) 이 기능만 꺼집니다. 하나만 채우면 기동에 실패합니다** — 켰다고 믿는데 꺼져 있는 배포를 막습니다.

**운영 조치 — 데이터 평면 키(`NEXUS__CAS__KEY_ID`)가 cas의 root 키이면 기동을 거부합니다.** 배포 전에 확인하십시오. cas는 root를 정책 평가 이전에 통과시키므로 root인 데이터 평면 키는 이미 관리 평면 전권이고, 관리 키를 따로 둔 것이 아무것도 지키지 못합니다. root는 부트스트랩으로 이미 존재해 그대로 쓰기 쉬운 값이라 문서 대신 기동 검사로 넣었습니다. 이 검사는 `cas.adminKeyId`를 채운 배포에서만 돌고, cas에 닿지 못하면 경고 후 계속합니다.

**cas 쪽 정책은 `values.yaml`의 `cas.adminKeyId` 주석에 있습니다.** 요약하면 관리 키는 `cas:ManageAccessKeys` 하나만 가진 별도 키여야 하고, 데이터 평면 키는 기존 넷(`CreateBucket`/`PutObject`/`DeleteObject`/`GetObject`) 그대로입니다. `CreateBucket`은 버킷이 이미 있어도 필요하고(이번에 처음 문서화합니다), `annotations/`·`manifests/` 앞에 `deny`를 걸면 seal이 깨집니다.

### startupProbe 예산 — sweep이 최악 130초를 더 씁니다

기동 시 서버는 마이그레이션이 끝난 뒤, 포트를 열기(bind) 전에 이전 cas 장애로 미처리로 남은 자격증명 폐기를 마저 보냅니다. 이 구간도 마이그레이션과 마찬가지로 포트가 아직 안 열려 있어 프로브는 connection refused를 받습니다. 최악 130초(미처리 100건, 동시성 8, 호출당 타임아웃 10초 → `ceil(100/8) × 10초`)가 마이그레이션 소요에 더해질 수 있습니다 — `cas.adminKeyId`를 채운 배포는 `startupProbe.failureThreshold`를 그만큼 여유 있게 잡으십시오. 흔한 경우(미처리 몇십 건 이하)는 그보다 짧게 끝나고, `adminKeyId`를 비워 기능을 끈 배포에는 이 구간 자체가 없습니다.

같은 구간에 위 root 키 확인이 한 왕복 더 들어갑니다. cas가 응답하면 무시할 만하고, cas에 닿지 못하면 관리 클라이언트 타임아웃 10초가 더해진 뒤 경고와 함께 진행합니다.

**호환성** — 이 릴리스가 새로 내는 설정 다섯(`ingest.admissionWaitMs`·`cas.adminKeyId`·`cas.credentialsPerUser`와 Secret의 `NEXUS__CAS__ADMIN_SECRET`·`NEXUS__METRICS__TOKEN`)은 모두 appVersion `0.1.9` 이상이 필요합니다. 그 이전 이미지에 이 env를 줘도 기동이 깨지지는 않습니다(모르는 설정 키는 무시됩니다) — 다만 아무 효과도 없습니다. 차트를 먼저 올리고 이미지를 나중에 올려도 안전합니다.

**SDK** — `int2nexus-sdk` `0.1.9`를 **서버와 함께 올리십시오.** 구 SDK는 `429`를 재시도하지 않고 **그 청크를 실패로 기록합니다** — `flush()`가 `ok=False` 결과를 돌려주므로 예외로 드러나지 않고, `strict=True`일 때만 `NexusBatchError`가 납니다. 포화 구간의 적재가 조용히 유실됩니다. 둘이 더해졌습니다. ⑴ `429`를 `Retry-After`를 존중해 다시 시도합니다(지수 백오프 + 지터, 최대 8회). ⑵ 목록 조회에 `limit=`을 주고 정확히 그 수만큼 돌아오면 `RuntimeWarning`을 한 번 냅니다 — 말없이 잘린 목록으로 도는 배치가 틀린 답을 성공으로 보고하는 것을 막습니다(`limit`을 생략하면 커서를 자동 순회합니다).

### 롤백 — 이미지를 되돌리는 것은 이 기능의 롤백이 아닙니다

이 기능이 포함된 이미지를 한 번 올리면 첫 기동에서 마이그레이션 `018_cas_credentials`가 자동으로 적용됩니다. **그 뒤로는 구버전 이미지가 기동하지 못합니다** — 마이그레이션 러너는 "이미 적용됐는데 자기가 모르는" 마이그레이션을 발견하면 오류로 멈추고, 서버는 마이그레이션 성공에 기동이 게이트되어 있어 포트를 열지 않습니다. `helm rollback`은 차트와 이미지만 되돌리고 적용된 스키마는 되돌리지 않으므로, 이미지 롤백은 이 기능을 끄는 방법이 아니라 서버를 세우는 방법이 됩니다.

**이 기능의 롤백은 `cas.adminKeyId`와 Secret의 `NEXUS__CAS__ADMIN_SECRET`을 비우는 것입니다.** 두 값을 비우고 배포하면 발급·폐기가 `503`이 되고 나머지 서버는 지금까지와 똑같이 계속 돕니다. **목록 조회 둘(`GET /api/v1/auth/cas-credentials`·`GET /api/v1/admin/cas-credentials`)은 계속 200입니다** — `cas_credentials` 표만 읽으므로 관리 자격증명이 필요 없고, 껐어도 켜져 있던 동안 발급된 것과 미처리로 남은 것을 계속 봐야 하기 때문입니다.

이미 발급된 CAS 자격증명은 cas 쪽에 그대로 살아 있습니다. 회수까지 원한다면 **끄기 전에** `GET /api/v1/admin/cas-credentials`로 목록을 받아 `DELETE /api/v1/admin/cas-credentials/{cas_key_id}`로 폐기하십시오 — 끈 뒤에는 그 `DELETE`가 `503`이라 cas 콘솔에서 직접 지워야 합니다.

## 0.3.5

image: `int2jieun/nexus-server:0.1.8`
digest: `sha256:b657beaaffcb0c9946463fdb2af582d0947369dc7ab9374c368a2ffb34e99e72`

**동작 변경** — 서버는 없습니다(읽기 엔드포인트가 둘 늘어납니다). Python SDK 는 `0.1.7` 의 결함을 고쳤습니다(아래).
**마이그레이션** — 없음
**설정 키** — 없음

### 샘플 태그 후보 목록 — `facets` 에 `field=tags`

버전에 실제로 붙어 있는 태그를 모아 줍니다. 0.3.4 의 태그 제외 필터(`exclude_tags`)를 화면에 붙일 때, 사용자가 태그 이름을 외워 타이핑하지 않아도 됩니다.

```
GET /datasets/{id}/versions/{v}/facets?field=tags
GET /datasets/{id}/versions/{v}/facets?field=tags&q=trai    # 타입어헤드
```

응답 모양은 기존 facet 과 같습니다.

```json
{"field": "tags", "values": ["blurry", "night", "train"], "truncated": false}
```

- `q` 는 대소문자를 구분하지 않는 부분일치입니다(다른 facet 과 같습니다).
- 값은 **500개에서 잘리고** 그때 `truncated` 가 `true` 입니다. 그 이상은 `q` 로 좁혀 받으십시오.
- 삭제된 샘플의 태그는 포함되지 않고, 다른 dataset·다른 버전의 태그는 섞이지 않습니다.
- `label` 과 달리 관측 사이드 테이블이 없어 매 호출이 그 버전의 샘플을 훑습니다. 화면의 자동완성처럼 자주 부르는 자리라면 `q` 를 함께 보내십시오.

**호환성** — appVersion 0.1.8 이상. 그 이전 이미지에 `field=tags` 를 보내면 `400` 입니다.

### 적용된 설정 조회 — `GET /api/v1/admin/config-effective` (superuser 전용)

지금 그 프로세스가 **읽은 설정**을 돌려줍니다. 차트 렌더 결과가 아니므로 `extraEnv` 오버라이드도 드러납니다.

**이것을 넣은 이유는 오타가 조용히 삼켜지기 때문입니다.** 서버는 모르는 설정 키를 오류로 만들지 않습니다 — `NEXUS__JWT__TTLHOURS` 처럼 한 글자 틀린 env 는 무시되고 기본값으로 기동합니다. 경고도 없고 기동도 정상이라, 의도한 값이 실제로 걸렸는지 확인할 방법이 없었습니다. `jwt.ttlHours` 는 토큰을 디코드하면 알 수 있지만 `auth.revocationCacheTtlSecs`(권한 회수 상한)는 그마저도 없습니다.

```json
{"database": {"url": "postgres://nexus:<redacted>@db-host:5432/nexus", "max_connections": 16},
 "jwt": {"secret": "<set>", "ttl_hours": 24},
 "auth": {"superuser_email": "<set>", "approval_required": false, "revocation_cache_ttl_secs": 5},
 "cvat": null}
```

- 비밀값은 값이 아니라 `<set>`/`<unset>` 으로만 나오고, `database.url` 은 비밀번호만 가려집니다(호스트·DB 명은 남습니다).
- **`superuser_email` 도 주소가 아니라 `<set>`/`<unset>` 입니다.** 이 서버는 이메일이 곧 권한이라 주소를 아는 것이 표적을 아는 것과 같습니다. 값이 필요하시면 기동 로그에 남습니다.
- `cvat` 이 `null` 이 아니면서 `usable: false` 면 반쯤 채운 설정입니다 — `missing_fields` 가 빠진 항목을 알려줍니다. 그 상태에서 annotation session 라우트는 503 입니다.
- superuser 를 지정하지 않은 배포에서는 누구에게나 403 입니다.

### Python SDK `0.1.8` — `0.1.7` 의 결함을 고쳤습니다

**`int2nexus-sdk 0.1.7` 에서 `ds.samples()` 가 인자와 무관하게 실패합니다** — `TypeError: explore_samples() got an unexpected keyword argument 'exclude_tags'`. 0.3.4 의 태그 제외 필터를 SDK 에 반영하면서 내부 호출부만 고치고 클라이언트 메서드의 인자를 빠뜨렸습니다. 같은 경로를 지나는 `ds.fork()` 와 `ds.backfill_dims()` 도 함께 실패합니다. 적재(`flush`)·업로드·목록 조회는 영향이 없습니다.

**0.3.4 절의 「SDK 는 … `int2nexus-sdk 0.1.7` 부터입니다」를 정정합니다 — `0.1.8` 부터입니다.** 서버는 무관하며, HTTP 로 직접 부르는 경우 `exclude_tags` 는 appVersion 0.1.7 부터 정상입니다.

0.3.4 의 인가 모델 변경이 반영되지 않았던 SDK 문서와 오류 메시지도 함께 고쳤습니다. `flush` 가 `403` 을 받았을 때 "소유자만 가능"이라며 운영자 DB 절차를 안내하던 것이 대표적입니다 — 지금은 역할(`editor` 이상)이 필요하다고 안내합니다.

**운영 조치** — SDK 를 쓰신다면 `0.1.8` 로 올리십시오. 서버만 올려도 동작하지만 `0.1.7` 의 위 결함은 남습니다.


## 0.3.4

image: `int2jieun/nexus-server:0.1.7`
digest: `sha256:e99d79132fb50bd446ed98d1a86b6dc38dfe95618dcabba71e5145279768febc`

태그는 같은 이름으로 다시 밀릴 수 있으므로, 무엇을 돌리고 있는지 고정해야 하면 `image.digest` 에 위 값을 넣으십시오 — tag 대신 그것이 쓰이고 렌더 결과가 `repository@sha256:...` 가 됩니다. cas 차트와 같은 키입니다.

**동작 변경** — 인가 모델이 바뀝니다(아래 첫 항목). `GET /datasets` 등 세 목록에 페이지네이션이 생깁니다(기본 100개). 대량 적재·샘플 목록 조회가 빨라지고, 태그 제외 필터·필터 스코프 일괄 태그·개수 조회·가입 승인 게이트·회원 목록·계정 정지가 생깁니다.
**마이그레이션** — 있음(인덱스 추가·삭제, 컬럼 3개 추가·백필). 아래 참조.
**설정 키** — `auth.approvalRequired`(기본 `false`), `auth.revocationCacheTtlSecs`(기본 5초).

### 인가 모델 — 쓰기는 역할, 삭제는 역할+담당자

`datasets.owner_user_id` 하나가 출처·담당·인가를 겸하던 것을 셋으로 나눕니다.

| 필드 | 뜻 | 인가에 관여 |
|---|---|---|
| `datasets.created_by` | 만든 사람(불변) | 아니오 |
| `datasets.owner_user_id` | 담당자(이관 가능) | 삭제에만 |
| `users.role` | `admin` / `editor` / `viewer` | 예 |

- **쓰기**(적재·수정·seal·태그·fork·서브셋)는 `editor` 이상이면 남의 dataset 에도 됩니다.
- **삭제**(버전·샘플)는 `editor` 이상이면서 담당자 본인이거나 `admin` 이어야 합니다. `viewer` 는 자기가 담당인 dataset 도 지울 수 없습니다.
- **담당자가 비어 있는 dataset 은 `admin` 만 지울 수 있습니다.** 지금까지는 인증된 누구나 지울 수 있었으므로 조이는 변경입니다. `auth.superuserEmail` 도 `admin` 역할도 없는 배포에서는 그런 dataset 을 아무도 지울 수 없게 되니 업그레이드 전에 확인하십시오.
- `POST /api/v1/buckets/ensure` 도 `editor` 이상입니다. CAS 에 버킷을 만드는 쓰기이므로 읽기 전용 계정은 통과하지 못합니다.

기존 계정은 전부 `editor` 로 들어갑니다. `admin` 은 백필하지 않으므로 `auth.superuserEmail` 로 지정한 계정이 그대로 관리 권한을 갖고, 그 계정으로 `POST /api/v1/admin/users/role` 을 불러 다른 사람에게 `admin` 을 줄 수 있습니다.

`auth.superuserEmail` 로 지정한 주소가 그 설정을 켜기 **전에** 이미 평범한 계정으로 가입돼 있었다면, 기동 시 그 계정을 role=admin 으로 맞춥니다(비밀번호는 그대로 둡니다). 이 배선이 없으면 관리 엔드포인트는 되는데 dataset 하나 못 만드는 상태가 될 수 있었습니다.

역할 변경은 최대 5초 안에 반영됩니다(인증이 읽는 사용자 행의 캐시 수명, `auth.revocationCacheTtlSecs`). 설정 superuser 는 재배포 즉시입니다. `0` 으로 두면 매 요청 조회가 되어 즉시 반영되지만, 적재 부하 측정에서 처리량이 20~33% 떨어졌습니다. 조회 자체를 끄는 옵션은 없습니다.

**계정 삭제의 `409` 를 철회했습니다.** `0.3.2` 는 소유 dataset 이 있으면 계정 삭제를 거부했는데, 그 근거(담당자가 비면 누구나 수정·삭제 가능)가 이번 변경으로 사라졌습니다.

**담당 일괄 이관** — `POST /api/v1/admin/datasets/transfer-owner`(관리자 전용, 본문 `from_email`·`to_email`).

**전체 회원 목록** — `GET /api/v1/admin/users`(관리자 전용). `?email=`(부분 검색)·`?role=`로 좁히고 커서로 페이지네이션합니다. 담당자가 회원을 찾아 역할을 바꿀 때 씁니다. `admin/users/pending`(승인 대기만)과는 계층이 다릅니다.

**계정 정지** — `POST /api/v1/admin/users/active`(관리자 전용, 본문 `email`·`active`). 정지하면 다음 요청부터(캐시 수명 안에) 막힙니다 — 이미 발급된 토큰도 포함합니다. 삭제가 아니라 정지라 이메일은 계속 점유되고, 해제하면 그대로 돌아옵니다. `auth.superuserEmail` 로 지정한 계정은 이 경로로 정지할 수 없습니다(403) — 유일한 관리자 부트스트랩 수단이 스스로 잠기는 것을 막기 위해서입니다. 같은 이유로 `POST .../users/role` 도 그 계정을 대상으로 하면 403 입니다.

### 목록 세 개에 페이지네이션이 생깁니다 — 기본 100개

`GET /datasets`, `GET /datasets/{id}/versions`, `GET /datasets/{id}/versions/{version}/subsets` 는 지금까지 전량을 한 응답에 실었습니다. 전량을 받는 것에 의존하는 클라이언트가 있으면 100개에서 잘립니다. `?limit=`(최대 1000)과 `?cursor=<마지막 항목의 id>` 로 이어 받으십시오.

`GET /datasets` 에 필터 둘이 생깁니다. `?mine=true` 는 담당분만, `?unowned=true` 는 담당자가 비어 있는 것만 보여줍니다. 둘 다 기본 뷰용 필터이고 권한이 아닙니다 — 걸지 않으면 지금처럼 전부 보입니다. 함께 주면 `400` 입니다.

### 적재와 샘플 목록 조회가 빨라집니다

`POST /ingest/batch` 가 샘플마다 하던 버전 감사 갱신을 배치당 1회로 모았고, `GET /samples?dataset_id=...` 가 `limit` 과 무관하게 dataset 전체를 훑던 것을 고쳤습니다. API 계약과 반환하는 샘플 집합은 그대로입니다.

**적재** — 샘플 137,000건 규모 테이블, 동시 조회 부하 상태에서 31 → 199.5 samples/sec(6.4배). 문제가 없는 새 DB에서는 273.5 → 508.9(1.86배) — 테이블이 클수록, 동시 쓰기가 같은 버전에 몰릴수록 크게 듣습니다.

**목록 조회** — 대상 dataset 23,001건 기준 쿼리 실행 시간 184ms → 1.5ms(버퍼 92,381개 → 23개, dataset 크기와 무관한 상수).

개선 폭은 데이터 양과 인프라에 따라 다릅니다.

### 가입 승인 게이트 (기본 꺼짐)

`auth.approvalRequired: true` 로 하면 가입은 열어 둔 채 승인 전까지 아무것도 할 수 없게 됩니다. 가입 요청은 계정을 만들되 토큰을 주지 않고 `202` 와 `{"status": "pending"}` 을 돌려주고, 승인 전에는 로그인·토큰갱신이 `403` 입니다. 승인은 `POST /api/v1/admin/users/approve`(본문에 `email`·`role` 필수), 대기 목록은 `GET /api/v1/admin/users/pending` 입니다. 켜려면 `auth.superuserEmail` 도 함께 설정해야 합니다(두 엔드포인트가 관리자 전용).

승인 대기는 다른 `403` 과 본문으로 구분됩니다 — `pending_approval`(비활성 계정은 `forbidden`). 비밀번호가 틀리면 승인 대기 여부와 무관하게 `401` 입니다.

켜기 전에 가입한 계정은 영향받지 않습니다.

**주의** — 켜면 가입 화면이 `202` 를 처리해야 합니다. `nexus-client` 쪽 대응이 준비되기 전에는 켜지 마십시오.

### 태그 제외 필터

`POST .../samples/explorer` body 에 `exclude_tags` 를 주면 그 태그를 하나라도 가진 샘플을 뺍니다. `tags`(포함)와 함께 주면 AND 입니다. 태그가 하나도 없는 샘플은 제외되지 않습니다. 서브셋의 저장 필터도 같은 모양입니다. SDK 는 `ds.samples(exclude_tags=[...])`·`ds.fork(exclude_tags=[...])` 로 `int2nexus-sdk 0.1.7` 부터입니다.

### 새 엔드포인트 셋 — 개수 조회, 필터 스코프 일괄 태그, 내 정보

**`POST /datasets/{id}/versions/{v}/samples/explorer/count`** — `POST .../samples/explorer` 와 같은 body 로 그 필터에 걸리는 샘플 수를 돌려줍니다. 응답은 `{"count": 1204, "exact": true}`. 기본은 10,000 에서 세기를 멈추고 `exact: false` 를 돌려주며, 그때 실제 개수는 `count` 이상입니다. 정확한 값이 필요하면 `?exact=true` — 비용이 결과 크기에 비례하므로 실제로 필요한 곳에만 쓰십시오.

**`POST`/`DELETE /datasets/{id}/versions/{v}/samples/tags`** — 필터에 걸리는 샘플 전체의 태그를 한 번에 고칩니다. body 는 `{"tags": ["reviewed"], "filter": { …explorer 필터… }}`. 기존 `POST /samples/tags`(`sample_ids` 를 받는 것)와는 별개 동작이고 둘 다 남습니다 — 화면에서 고른 것은 그쪽, 필터에 걸린 전부는 이쪽입니다.

대상이 10,000건을 넘으면 `?confirm=<건수>` 가 필수입니다. 없으면 `409` 와 함께 실제 건수를 본문에 실어 돌려주므로 그 값을 붙여 다시 호출하면 됩니다. 값이 실제와 다르면 역시 `409` 이고 아무것도 바뀌지 않습니다. 응답은 `{"updated": 1204}` 만 반환합니다(대상이 크면 샘플 목록 반환은 비용이 큽니다).

`DELETE` 는 원래부터 그 태그를 갖고 있던 샘플에서도 지웁니다 — 이번에 붙은 것과 구분하지 않습니다. 일괄 부여는 새 태그 이름으로 하십시오.

**`GET /api/v1/auth/me`** — 지금 토큰의 주체입니다: `{"user_id", "email", "role", "is_superuser"}`. 역할이 토큰에 없어(회수 지연 때문) 화면이 자기 역할을 알 유일한 통로입니다. 추가 DB 조회는 없습니다.

### 마이그레이션

`015`·`016`·`017` 셋입니다. `015` 는 인덱스 두 개를 만들고 겹쳐서 불필요해진 인덱스 두 개를 지웁니다. `016` 은 `users.is_approved` 를, `017` 은 `users.role` 과 `datasets.created_by` 를 추가하고 `created_by` 를 백필합니다. 기존 컬럼·테이블·제약은 바뀌지 않습니다.

`created_by` 백필은 각 dataset 의 가장 이른 버전의 `created_by` 에서 복원합니다. 저희 인스턴스에서 98% 가 복원됐고, 버전 감사 추적(2026-07-20) 이전 dataset 은 `NULL` 로 남습니다. `owner_user_id` 는 백필 원본으로 쓰지 않았습니다 — 이관된 행은 담당자가 만든 사람이 아닙니다.

- **영향받는 테이블** — `samples`, `dataset_version_samples`, `users`, `datasets`
- **예상 소요시간** — 인덱스 쪽이 두 표 합계 34만 행에 약 4초. 행 수에 대체로 비례하니 100만 행이면 20~30초를 잡으십시오. 컬럼 추가는 기본값이 있는 `ALTER TABLE ADD COLUMN` 이라 테이블을 다시 쓰지 않습니다.
- **롤백** — **정정(2026-08-28): 이 버전은 마이그레이션 `015`·`016`·`017` 을 추가하며, 이미지 `0.1.6` 이하로 롤백할 수 없습니다.** 아래 원문은 스키마 호환성만 보고 「기동은 됩니다」라고 적었는데, 스키마와 무관하게 sqlx 부기 검사가 기동을 거부합니다(이 파일 앞부분 「마이그레이션 항목 쓰는 법」의 정정 이력 참조). 되돌리려면 `_sqlx_migrations` 에서 `015`·`016`·`017` 행을 지우거나 업그레이드 전 스냅샷을 복원해야 합니다.

  원문: ~~기동은 됩니다. 추가된 컬럼은 전부 기본값이 있거나 `NULL` 허용이고, 삭제한 인덱스 둘은 원래 중복이라 이전 이미지가 잃는 것이 없습니다.~~ — 스키마 쪽 서술은 지금도 맞습니다. 틀린 것은 「기동은 됩니다」입니다.

  **주의(중요): `auth.approvalRequired: true` 상태에서 되돌리면 승인 대기 중이던 계정이 전부 로그인할 수 있게 됩니다.** 이전 이미지는 `is_active` 만 보고 승인 상태 컬럼을 읽지 않습니다. 다시 올리면 승인 상태가 `FALSE` 로 남아 다시 막히지만, 되돌려져 있던 동안 만들어진 데이터는 남습니다. 되돌리기 전에 `GET /api/v1/admin/users/pending` 으로 대기 계정을 확인하십시오.

  그 밖에 부여한 역할은 무의미해지고 인가가 옛 모델(담당자만 쓰기)로 돌아갑니다.

### 정정 — `0.3.3` CHANGELOG

`0.3.3` 절의 "`helm upgrade`로 올려도 렌더 결과가 바뀌지 않고 파드도 재시작하지 않습니다" 중 앞 절이 부정확합니다. `helm.sh/chart` 라벨 한 줄이 Deployment 와 Service 의 metadata 에서 바뀝니다. 파드가 재시작되지 않는다는 뒤 절은 맞습니다. 이미 발행된 릴리스 본문이라 그 자리는 고치지 않고 여기에 정정을 남깁니다.

## 0.3.3

image: `int2jieun/nexus-server:0.1.6` (변경 없음)

**문서만 고친 릴리스입니다.** 템플릿·기본값·서버 이미지가 모두 그대로라 `helm upgrade`로 올려도 렌더 결과가 바뀌지 않고 파드도 재시작하지 않습니다. 올리지 않아도 동작은 `0.3.2`와 같습니다. 아래 첫 항목은 `0.3.2`의 GitHub Release 본문으로도 그대로 나간 잘못된 안내를 정정합니다.

**동작 변경** — 없음
**마이그레이션** — 없음
**설정 키** — 없음

**주의** — **계정 삭제 거부에 "항상 빠져나갈 길이 있다"고 적은 `0.3.2`의 문장을 정정합니다.** 그 절은 "소유한 dataset을 먼저 넘기거나 삭제하십시오 … 이 거부에는 항상 빠져나갈 길이 있습니다"라고 적었는데, **"삭제"와 "항상" 두 군데가 사실과 다릅니다.**

- **dataset을 삭제해서 빠져나가는 길은 일반적으로 없습니다.** 삭제는 애초에 dataset 단위가 아니라 **버전 단위**이고(남은 버전이 하나도 없을 때 dataset이 함께 사라지는 방식입니다), **sealed 버전은 예외 없이 삭제되지 않습니다** — 그 버전이 dataset의 마지막 버전이어도 `409`입니다. 따라서 sealed 버전을 하나라도 가진 dataset은 소유자 본인도 없앨 수 없습니다.
- **넘기는 쪽에도 전제가 있습니다.** 이관은 **받을 계정이 있어야** 성립합니다(없는 이메일이면 `404`, 자기 자신이면 `400`). 실제 전제는 **"본인 말고 가입된 계정이 최소 하나 더 있을 것"**이고, superuser를 설정해 둔 배포라면 **그 계정이 이 조건을 만족합니다.** `0.3.2`가 "superuser가 없어도 된다"고 적은 것은 *superuser 권한이 필요 없다*는 뜻이지 *다른 계정이 없어도 된다*는 뜻이 아니었습니다.

정리하면 **sealed 데이터를 소유한 채 넘길 상대가 하나도 없는 계정은 삭제할 수 없습니다.**

**이것은 결함이 아니라 의도된 결과입니다.** sealed 버전은 영구 보존이 목적이고, 영구 보존되는 데이터에는 주인이 있어야 합니다. 이 계정을 지우려면 남는 선택지는 둘뿐인데, **(가) 주인을 비운 채 두는 것은 `0.3.2`가 막으려던 바로 그 상태**(주인 없는 dataset = 인증된 누구나 수정·삭제 가능)이고, **(나) sealed 데이터를 지우는 것은 seal 불변식 자체를 깨는 일**입니다. 둘 다 거부보다 나쁘기 때문에 이 조합에서는 계정이 남습니다. `auth.superuserEmail`을 설정해 두면 그 계정이 이관 대상이 되므로 이 상황이 생기지 않습니다.

`docs/usage.md`의 같은 문장도 함께 고쳤습니다.

**주의** — **`README.md`가 `server.port`를 두고 서로 어긋나게 말하던 것을 고칩니다. 바꿀 것은 `server.port` 하나뿐입니다.** values 표는 "바꿀 때 프로브·`service.targetPort`도 함께 바꿀 것"이라고 적었지만, 같은 문서 뒤쪽 절이 적은 쪽이 맞습니다 — 프로브와 Service는 숫자가 아니라 **컨테이너 포트 이름 `http`**를 가리키므로 저절로 따라옵니다. 표를 그대로 따라 프로브나 `targetPort`에 숫자를 박으면 오히려 `server.port`와 어긋나 **파드가 영영 Ready가 되지 않고**, 컨테이너 로그에는 아무 이상이 없어 원인을 찾기 어렵습니다. 같은 README가 경고하던 증상을 표가 유발하고 있었습니다. **이 어긋남은 이번 릴리스가 만든 것이 아니라 그 전부터 있었습니다** — 표를 따라 이미 숫자를 박아 둔 `values-xxx.yaml`이 있다면 그 override를 지우십시오.

**차트에 담긴 문서 링크가 이제 릴리스 태그를 가리킵니다.** `README.md`·`values.yaml`·설치 후 NOTES가 안내하는 아키텍처·사용법 링크가 지금까지 `main` 브랜치를 가리켜, `0.3.3`을 돌리는 사람이 그 뒤에 바뀐 문서를 읽게 됐습니다. 이제 `nexus-server-0.3.3` 태그를 가리키므로 **손에 든 차트와 같은 시점의 문서**가 열립니다. `docs/`는 이미지 때문에(Helm 릴리즈 Secret 1MB 한도) `.helmignore`로 패키지에서 제외되어 링크로만 닿을 수 있는데, 그 링크가 움직이면 제외의 대가만 남습니다. 항상 최신 문서를 보고 싶다면 링크의 태그 부분을 `main`으로 바꿔 여십시오.

## 0.3.2

image: `int2jieun/nexus-server:0.1.6`

**동작 변경** — **소유한 dataset이 남아 있는 계정은 삭제되지 않습니다.** `DELETE /api/v1/auth/account`(Python SDK의 `client.delete_account()`)가 그런 계정에 대해 **409**를 반환합니다. 지금까지는 삭제가 항상 성공했고, 그 계정이 소유하던 dataset은 지워지지 않는 대신 **소유자만 풀려 남았습니다.** 소유자가 없는 dataset은 잠기는 것이 아니라 **인증된 누구나 수정·삭제할 수 있는** 상태가 됩니다(소유자 검사가 소유자 없음을 통과시킵니다). 즉 계정 삭제라는 정상 절차 한 번이 팀이 쓰던 학습 데이터를 아무나 지울 수 있는 상태로 바꿔 놓았고, **그 사실이 어디에도 에러로 드러나지 않았습니다.** 한 계정이 대부분의 dataset을 소유하는 배포에서는 그 한 번으로 전부가 열립니다.

계정을 지우려면 **소유한 dataset을 먼저 넘기십시오.** 넘기는 수단이 아래 이관 엔드포인트이고, superuser를 설정하지 않은 배포에서도 소유자 본인이 쓸 수 있습니다. **다만 받을 계정이 하나는 있어야 합니다** — sealed 버전이 있는 dataset은 삭제할 수 없으므로(seal은 영구 보존이고 예외가 없습니다) 넘기는 것이 유일한 경로이고, 넘길 곳이 없으면 그 계정은 남습니다. 그것은 의도된 동작입니다: 영구 보존되는 데이터에는 주인이 있어야 하고, 주인을 푸는 쪽이 바로 이 릴리스가 막는 상태입니다. 이 항목은 차트 `0.3.3`에서 정정했습니다(위 `0.3.3` 절).

- **응답의 `released_datasets` 필드는 그대로 둡니다.** 삭제가 성공하는 경우 이제 항상 `0`입니다 — 소유가 남아 있으면 삭제 자체가 거부되기 때문입니다. 값이 항상 0이라고 해서 필드를 없애면 그것을 읽던 클라이언트가 깨지므로 응답 모양은 유지합니다.
- **거부는 비밀번호 확인을 통과한 뒤에 일어납니다.** 비밀번호가 틀리면 소유 여부와 무관하게 예전과 같은 거부(403)입니다 — 토큰만 손에 넣은 사람이 이 엔드포인트로 남의 소유 현황을 떠볼 수 없게 하려는 것입니다.
- **이미 소유자가 풀린 dataset은 이 변경으로 되돌아오지 않습니다.** 과거의 계정 삭제로 생긴 것들은 그대로 남으므로, 아래 이관 엔드포인트로 주인을 붙이십시오. 현황은 `GET /datasets` 응답의 `owner_user_id`가 null인 것들입니다.

**동작 변경** — **소유자 본인이 dataset을 넘길 수 있습니다**(`PUT /api/v1/datasets/{dataset_id}/owner`). 지금까지 소유권 이전은 superuser 전용(`PUT /api/v1/admin/datasets/{dataset_id}/owner`)뿐이었습니다. 요청 본문은 그쪽과 같고(새 소유자의 이메일), 현재 소유자만 통과합니다.

```bash
curl -X PUT "$NEXUS/api/v1/datasets/$DATASET_ID/owner" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"email":"새주인@example.com"}'
```

- **권한 확대가 아닙니다.** 이미 그 dataset을 지울 수 있는 사람이 넘기지는 못하던 상태였고, 그래서 계정을 정리하려면 superuser가 반드시 배선되어 있어야 했습니다. 위 삭제 거부가 자기 완결이 되는 것이 이 엔드포인트를 넣은 이유입니다.
- **주인이 없는 dataset은 이 경로로 가져올 수 없습니다.** 소유자가 없다는 것은 인증된 누구나 쓸 수 있다는 뜻이라, 이 경로를 열어 주면 아무나 먼저 부르는 사람이 주인이 됩니다. 주인 없는 dataset의 인수는 지금까지처럼 superuser의 `PUT /api/v1/admin/datasets/{dataset_id}/owner`로 합니다.
- **이전은 즉시 적용됩니다.** 소유자 검사는 요청마다 DB를 보므로 이전 소유자는 그 다음 요청부터 403입니다. 되돌리려면 새 소유자가 다시 넘겨야 합니다.

**마이그레이션** — 없음. 새 테이블도 컬럼도 없습니다. 따라서 `helm rollback`으로 이전 차트·이미지로 되돌아가는 것이 안전합니다. 다만 되돌리면 위 삭제 거부도 함께 사라져, 소유 dataset이 남은 계정의 삭제가 다시 성공합니다.

**설정 키** — 없음.

**호환성** — appVersion **`0.1.6`** 필요. 구 이미지에서는 소유자 이관 경로가 404이고 계정 삭제는 예전처럼 성공합니다. 차트만 올리고 이미지를 `--set image.tag`로 낮춰 쓰면 이 릴리스가 문서화하는 두 동작이 모두 없는 상태가 됩니다. Python SDK는 `0.1.6`부터 `ds.transfer_owner(email)`(저수준 `client.transfer_dataset_owner(dataset_id, email)`)로 이관을 지원합니다 — 그 이전 SDK에서는 위 `curl` 예시처럼 엔드포인트를 직접 호출하십시오. **SDK는 이 차트와 별도로 발행되므로 인덱스에 올라왔는지 먼저 확인하세요.** `client.delete_account()`는 소유 dataset이 남아 있으면 `NexusError(status_code=409)`를 던집니다.

**주의** — **마이그레이션 예상 소요를 "행 수에 선형"으로 환산하지 마십시오. `0.3.1`의 안내를 여기서 정정합니다.** 그 릴리스는 `0.1.5` 백필 소요를 "샘플 수에 선형, 실측 약 43,800건에서 약 11초"로 적었는데, **계수를 다른 환경에 곱해 쓸 수 있게 적은 것이 잘못이었습니다.** 도입처 실측이 그것을 보여 줍니다.

| 환경 | 행 수 | 소요 |
|---|---|---|
| 우리 개발 DB | 43,810 | 11.2초 |
| 도입처 운영 DB | 69,615 | **4.0초** |

행이 1.6배 많은데 4.5배 빨랐습니다. 우리 값을 행 수로 환산하면 약 18초가 나오지만 실제는 4.0초였습니다. **선형성 자체는 같은 하드웨어 안에서 성립합니다** — 틀린 것은 그 계수가 환경을 넘어 통한다고 읽히게 쓴 쪽입니다. 반대 방향으로 어긋나는 환경도 당연히 있습니다.

그래서 **예산은 넉넉한 쪽으로 잡으십시오.** 여유가 남으면 아무 일도 일어나지 않지만, 모자라면 `startupProbe`가 파드를 kill하고 재기동 → 마이그레이션 재시작이 반복됩니다. 자기 환경의 실제 소요는 첫 기동 로그의 `마이그레이션 완료 applied=<건수> elapsed_ms=<소요>` 중 **`applied`가 0보다 큰 줄**에서 확인할 수 있고, 그 값이 다음 릴리스 예산의 유일한 근거입니다. `values.yaml`의 `startupProbe` 주석도 같은 내용으로 고쳤습니다.

이 릴리스 자체에는 마이그레이션이 없습니다. 따라서 `0.1.5`를 이미 지나온 배포라면 이번 기동에 백필 비용이 들지 않고, 위 정정은 `0.1.5`를 건너뛴 채 이번에 올라오는 배포와 앞으로의 스키마 변경 릴리스에 적용됩니다.

## 0.3.1

image: `int2jieun/nexus-server:0.1.5`

**이미지 `0.1.4`는 건너뜁니다.** 저장소에 `0.1.4` 태그가 남아 있지만 **어디에도 배포된 적이 없고** 이 차트는 그것을 가리키지 않습니다. 아래 meta 필드 관측에서, 이름이 `[A-Za-z0-9_]`를 벗어난 키(예: `camera-id`)를 마이그레이션 백필이 거르지 않아 그런 키가 `GET .../schema` 목록에 실린 뒤 누르면 `400`이 되는 결함이 `0.1.4`에 있었습니다(실측 재현). `0.1.5`에서 백필과 목록 생성 양쪽에 같은 이름 규칙을 넣어 고쳤습니다. 태그를 덮어쓰지 않고 새 번호를 쓴 것은, 같은 태그의 내용이 달라지면 레지스트리·CI 캐시 때문에 재현할 수 없는 차이가 남기 때문입니다.

**동작 변경** — **`serviceAccount.automountToken`이 이제 실제로 적용됩니다.** 지금까지 이 값은 `templates/serviceaccount.yaml`에만 렌더됐는데, 그 파일은 `serviceAccount.create: true`일 때만 만들어져 **기본값(`create: false`) 설치에서는 아무 효과가 없었습니다** — 파드는 네임스페이스의 `default` ServiceAccount를 쓰고, 그 ServiceAccount 자체가 `automountServiceAccountToken: false`로 설정되어 있지 않은 한 그 토큰이 그대로 마운트됐습니다(대부분의 클러스터가 이 기본 상태이지만, `default` ServiceAccount를 직접 잠가 둔 클러스터라면 예전에도 토큰이 없었을 수 있습니다). `values.yaml`은 `false`라고 문서화하고 있었으므로, 표준 클러스터라면 이는 그 문서화와 반대되는 동작이었습니다. `0.3.1`부터는 Deployment podSpec에도 `create` 여부와 무관하게 직접 렌더됩니다. Pod에 명시된 값은 항상 ServiceAccount 쪽 설정보다 우선합니다(쿠버네티스 우선순위).

**주의** — **기본 설치의 동작이 뒤집힙니다: "토큰 마운트됨" → "토큰 마운트 안 됨".** `0.3.0` 이하에서는 기본 설치가 (버그로) `default` ServiceAccount의 토큰을 그대로 마운트했습니다. `0.3.1`부터는 문서대로 마운트되지 않습니다. nexus-server 자체는 쿠버네티스 API를 부르지 않아 영향이 없지만, 그 파드의 토큰에 기대던 디버그 컨테이너·사이드카·서비스 메시가 있다면 토큰을 잃습니다 — 필요하면 `--set serviceAccount.automountToken=true`로 되돌리세요. 값이 바뀌는 순간 파드 스펙이 바뀌므로 **롤링 재시작이 한 번 일어납니다.**

**동작 변경** — **`delete_cas` 기본값을 SDK 쪽에 맞춰 "보존"으로 통일합니다.** Python SDK의 고수준 `ds.delete()`는 처음부터 보존이 기본이었습니다 — `delete_cas`를 생략하면 대화형으로 한 번 묻고, 입력이 불가능한 환경에서는 보존을 택했습니다. 어긋나 있던 것은 그 아래 두 층입니다: **서버는 파라미터를 생략하면 지웠고**, SDK 저수준 `client.delete_version()`도 기본값이 삭제였습니다. 이번에 둘을 고수준 SDK와 같은 방향으로 맞춥니다.

| 어떻게 부르는가 | `delete_cas`를 생략하면 |
|---|---|
| `ds.delete(...)` — SDK 고수준 | **달라지는 것이 없습니다.** 예전에도 물었고 지금도 묻습니다 |
| HTTP 직접 호출 — `DELETE /datasets/{id}/versions/{v}`, `DELETE /samples/{sample_id}` | **보존**(이전에는 삭제) |
| `client.delete_version(...)` — SDK 저수준, `0.1.5` | **보존**(이전에는 삭제) |

예전 동작이 필요하면 **`delete_cas=true`를 명시**하십시오(HTTP는 `?delete_cas=true`).

바꾼 이유는 실패 방향의 비대칭입니다 — 잘못된 `false`는 미참조 파일이 남는 것뿐이라 되돌릴 수 있는 스토리지 비용이지만, 잘못된 `true`는 바이트를 되돌릴 수 없이 파괴합니다. 기본값은 되돌릴 수 있는 쪽으로 두는 것이 안전하고, 고수준 SDK가 이미 그렇게 하고 있었습니다.

**영향을 받는 것은 파라미터를 생략한 채 raw HTTP나 저수준 클라이언트를 부르던 호출부입니다.** 그 경로로 삭제하면서 CAS 용량이 함께 정리되는 것에 의존해 왔다면, 업그레이드 후 그 정리가 멈춥니다 — 파일이 안 지워질 뿐 삭제 요청 자체는 그대로 성공하므로 **에러로는 드러나지 않습니다.** 용량 회수가 필요한 호출부를 찾아 `delete_cas=true`를 명시하도록 고치십시오.

**동작 변경** — **readiness 응답에 근거가 실립니다.** `GET /_internal/health`가 성공 시 `{"status":"ok","db":true}`, 실패 시 `{"status":"error","db":false}`(503)를 반환합니다. 지금까지 성공 응답은 `{"status":"ok"}`뿐이라 DB를 실제로 확인하지 않던 구버전 빌드와 구분할 수 없었고, 실패 응답은 `{"error":"database unavailable"}`로 성공과 키 모양이 아예 달랐습니다. **두 본문이 모두 바뀝니다.** 프로브는 상태 코드만 읽으므로 **프로브 동작 자체는 바뀌지 않습니다** — 두 응답의 본문을 직접 파싱하는 스크립트만 고치면 됩니다(특히 실패 본문의 `error` 키를 보던 알림 스크립트는 그 키가 사라집니다).

**동작 변경** — **기동 마이그레이션 로그가 적용 건수를 알려줍니다.** 형식이 `마이그레이션 완료 applied=<건수> elapsed_ms=<소요>`로 바뀝니다. `replicaCount: 1`이면 `applied`가 0보다 큰 기동만 실제 스키마 작업을 측정한 것입니다 — 적용할 것이 없는 기동도 `elapsed_ms`는 찍힙니다(버전 확인 자체의 비용입니다). `applied`를 보지 않고 `elapsed_ms`만 스키마 반영 시간으로 읽으면 착오가 생기는데, 이 필드가 그 착오를 막기 위한 것입니다. **`replicaCount > 1`이면 이 판단이 그대로 맞지 않을 수 있습니다** — `applied`는 이 프로세스의 마이그레이션 실행 동안 DB 전체에 걸린 델타이고, 여러 파드가 동시에 뜨면 sqlx가 advisory lock으로 순서를 정렬하기 때문에, 자신은 아무것도 적용하지 않은 파드도 0이 아닌 `applied`를 보고할 수 있습니다.

**동작 변경** — **annotation 왕복 엔드포인트 추가**(`GET /datasets/{id}/versions/{v}/samples/{sid}/annotations`). 같은 경로의 기존 `PUT`이 `annotation_data` 안에 받는 것과 정확히 같은 모양을 그대로 돌려줍니다 — 평탄화된 샘플 응답을 거치지 않고 annotation을 받아서 고쳐서 그대로 다시 저장할 수 있습니다. Python SDK에도 `ds.get_annotation()`/`ds.save_annotation()`이 함께 준비되어 있습니다(SDK `0.1.5`). **SDK는 이 차트와 별도로 발행되므로 인덱스에 올라왔는지 먼저 확인하세요** — 아직이라면 위 `GET`/`PUT` 엔드포인트를 직접 호출해 같은 일을 할 수 있습니다. **`PUT`은 그 버전의 인스턴스를 병합이 아니라 통째로 교체합니다** — 받은 것 일부만 고쳐 보내면 나머지가 사라집니다.

**동작 변경** — **같은 경로의 `PUT` 응답이 `204 No Content`에서 `200 OK` + 본문으로 바뀝니다.** 본문은 `{"instances": n, "skipped": n, "skipped_reasons": {"missing_label": n, "not_an_object": n, "group_not_an_array": n}}` 형태입니다. 서버는 형식이 어긋난 인스턴스(`label` 필드가 없는 원소, object가 아닌 원소, 값이 배열이 아닌 그룹)를 버리는데, 지금까지는 버리고도 `204`를 돌려줘 클라이언트가 유실을 성공으로 읽었습니다. `PUT`이 통째 교체라 버려진 원소는 "안 들어간" 것이 아니라 **원래 있던 인스턴스가 지워진** 것이므로, 그 수를 응답에 싣습니다. `skipped`가 0이 아니면 그만큼 유실이 일어난 것입니다. **`2xx`로 성공을 판정하는 클라이언트는 영향이 없지만, 상태 코드가 `204`인지로 판정하는 클라이언트는 고쳐야 합니다.** SDK `0.1.5`는 양쪽으로 관대합니다 — 구 서버(`0.1.3` 이하)의 빈 본문에서 예외를 던지지 않고, `skipped`가 0이 아니면 `RuntimeWarning`을 냅니다. **다만 이 관대함은 SDK `0.1.5`부터이므로, 그 버전을 아직 설치할 수 없다면 `204` 판정을 쓰는 자체 클라이언트를 먼저 고쳐야 합니다.**

**마이그레이션** — **테이블 하나가 추가되고 기존 데이터를 한 번 훑습니다**(`dataset_schema_meta_fields`). 기동 시 자동 적용되며 별도 Job은 필요 없습니다.

- **영향받는 테이블** — `dataset_schema_meta_fields`(신규 생성 + 기존 `samples` 백필 스캔)
- **예상 소요시간** — 우리 개발 DB 실측 43,810건에서 11.2초. **이 값을 행 수로 환산해 다른 환경의 예산으로 쓰지 마십시오** — 선형성은 같은 하드웨어 안에서만 성립하고 계수는 환경마다 다릅니다(도입처 운영 DB 실측 69,615건 / 4.0초). 예산은 넉넉한 쪽으로 잡고, `startupProbe` 예산(기본 600초)과 대조할 것. 이 항목은 차트 `0.3.2`에서 정정했습니다(위 `0.3.2` 절)
- **롤백** — **정정(2026-08-28): 「롤백 안전」이 틀렸습니다.** 이 버전은 마이그레이션 `014` 를 추가하며, 그것을 모르는 이미지(`0.3.0` 이 가리키는 `0.1.3` 을 포함)로는 롤백할 수 없습니다 — 스키마가 아니라 sqlx 부기 검사 때문입니다(이 파일 앞부분의 정정 이력 참조). 아래 문단의 "`helm rollback` 은 안전합니다" 도 같은 이유로 틀립니다. 되돌리려면 `_sqlx_migrations` 에서 `014` 행을 지우거나 업그레이드 전 스냅샷을 복원해야 합니다.

**백필 때문에 이 릴리스의 첫 기동만 평소보다 오래 걸립니다.** 마이그레이션이 끝나야 포트가 열리므로 그동안 파드는 Ready가 되지 않고, 그 시간은 그대로 `startupProbe` 예산(기본 `periodSeconds` × `failureThreshold` = 600초)에서 나갑니다. 이 비용은 `applied`가 0보다 큰 기동에서만 듭니다.

`helm rollback`은 안전합니다 — 구 이미지는 이 표를 읽지 않을 뿐이고 표가 남아 있어도 무해합니다(되돌린 뒤 다시 올려도 `ON CONFLICT DO NOTHING`이라 재적용이 안전합니다). 다만 `0.3.0`으로 롤백하면 이미지도 `0.1.3`으로 함께 되돌아가므로, 위에서 바뀐 `delete_cas` 기본값도 함께 되돌아갑니다. 즉 롤백 후에는 `delete_cas`를 생략한 삭제 요청이 다시 **예전처럼 미참조 CAS 객체를 삭제**합니다 — 롤백이 스키마를 해치지는 않지만 이 동작 변경까지 되돌린다는 점은 알고 있어야 합니다.

**동작 변경** — **번들 스키마에 선언되지 않은 `meta` 키도 facet·histogram·필터가 됩니다.** 지금까지 `GET .../facets?field=meta.<키>`는 서버 바이너리에 컴파일된 스키마에 그 키가 선언돼 있어야만 응답했고, 없으면 `400 unknown meta field`였습니다 — 데이터에 키를 하나 더 넣으려면 서버를 다시 빌드해 배포해야 했다는 뜻입니다. 이제 선언되지 않은 키는 그 버전 안의 실제 값 타입을 보고 결정합니다(숫자면 범위, 문자열이면 값 목록, 불리언이면 참/거짓). **선언은 여전히 우선입니다** — 선언된 필드의 동작은 바뀌지 않으며, `capture_time`의 날짜 범위처럼 값만 봐서는 알 수 없는 타입은 계속 선언에서 옵니다. 관측된 문자열은 ISO 8601처럼 보여도 날짜 범위로 승격하지 않고 값 목록으로 다룹니다.

관측 표에도 번들 선언에도 없는 필드는 **계속 `400`입니다**(오타를 빈 facet으로 삼키지 않기 위한 것입니다). 반대로 dataset에는 관측된 적이 있는데 지금 보고 있는 버전에만 값이 없으면 400이 아니라 **빈 결과를 `200`으로** 돌려줍니다.

**다만 키 이름이 `[A-Za-z0-9_]`를 벗어나면(예: `camera-id`, 한글 키, 점이 들어간 키) 이 경로를 타지 못합니다.** 필드명이 SQL에 그대로 들어가는 구조라 화이트리스트로 막혀 있어, 그런 이름으로 facet·histogram을 요청하면 `400 invalid meta field name`입니다. 값 자체는 정상 저장되어 `GET /samples`에는 그대로 보이지만 facet·필터·`GET .../schema` 목록에는 나타나지 않습니다(넣는 쪽과 목록을 만드는 쪽이 같은 규칙으로 거릅니다). 적재 중 그런 키를 만나면 로그에 `meta 키 이름이 [A-Za-z0-9_] 규칙을 벗어나 관측 표에 넣지 않았다` 경고가 **이름별로 한 번** 남으므로, 필드가 안 걸릴 때 여기를 먼저 보세요. 규칙에 맞는 이름으로 다시 적재하는 것 외에 우회 방법은 없습니다.

**동작 변경** — **`GET .../schema`의 `meta_schema.fields`가 데이터에 실제로 있는 필드만 싣습니다.** 지금까지는 선언된 필드 전부를 그대로 실어서, 값이 하나도 없는 필드까지 목록에 남았습니다(그 목록으로 사이드바를 그리면 빈 항목이 자리를 차지합니다). 이제 그 데이터셋에서 관측된 필드만 나오고, 선언되지 않았지만 데이터에 있는 필드는 `"observed": true`가 붙어 함께 나옵니다. 값을 담을 수 없는 타입(객체·배열)은 목록에서 빠집니다 — facet 컨트롤을 그릴 수 없기 때문입니다. 위의 이름 규칙을 벗어난 키도 같은 이유로 빠집니다. **이 목록의 계약은 "여기 실린 것은 facet이 된다"이며, 목록을 만드는 쪽이 facet과 같은 판정 함수·같은 이름 규칙을 씁니다** — 목록에 있는데 누르면 400이 되는 항목은 만들지 않습니다. **선언된 필드의 엔트리는 그대로 실리므로**(타입·enum 값 포함) 기존 소비자가 읽던 형태는 바뀌지 않고, `observed`는 추가 키라 하위호환입니다. 목록이 줄어드는 것 자체가 의도된 변경이니, 사이드바를 이 배열로 그리고 있다면 항목 수가 달라지는 것을 예상하세요.

**설정 키** — 없음. `automountToken`은 이미 있던 키이고 이번에는 배선만 고쳤습니다.

**호환성** — appVersion **`0.1.5`** 필요. 프로브 경로는 `0.3.0`과 동일해 구 이미지에서도 파드가 깨지지는 않지만, 위 `delete_cas` 기본값 변경·readiness 근거·마이그레이션 로그 건수·annotation 왕복 엔드포인트·meta 관측은 구 이미지에는 **존재하지 않습니다.** annotation 왕복 메서드(`ds.get_annotation()`/`ds.save_annotation()`)를 쓰려면 SDK **`0.1.5`** 이상이 필요합니다 — 구 SDK에는 그 메서드 자체가 없습니다. **SDK `0.1.5`는 이 차트와 별도로 발행되므로, 인덱스에 올라왔는지 먼저 확인하세요**(확인: `python -c "import importlib.metadata as m; print(m.version('int2nexus-sdk'))"`).

## 0.3.0

image: `int2jieun/nexus-server:0.1.3`

설정 키가 늘어 minor 를 올렸습니다(0.2.1 → 0.3.0). **아무것도 하지 않으면 동작이 그대로입니다** — 새 키를 비워두면 기능이 켜지지 않습니다.

**동작 변경** — **superuser 계정 추가**(선택). 비밀번호를 잊어 로그인할 수 없는 계정을 풀어주고, dataset 소유자를 지정하는 단일 관리 계정입니다. 지금까지 이 셋은 DB 를 손으로 고쳐야 했습니다. 능력은 둘뿐입니다 — `POST /api/v1/admin/users/password-reset`(임시 비밀번호를 생성해 **응답에 한 번만** 돌려줍니다. 어디에도 저장하지 않습니다)과 `PUT /api/v1/admin/datasets/{dataset_id}/owner`(양도와 인수가 같은 연산입니다). 사용자 목록·계정 비활성화·감사 로그는 없습니다.

권한은 DB 컬럼이 아니라 **설정값 비교**입니다(`is_superuser` 컬럼이 없습니다). 그래서 권한이 토큰에 박히지 않고, **이메일을 바꿔 재배포하면 즉시 회수됩니다** — 토큰을 무효화할 수 없는 이 서버에서 유일한 예외입니다. 반대로 **비밀번호를 재설정해도 그 사용자의 기존 토큰은 만료까지(최대 24시간) 유효합니다.** "잊어버림"을 푸는 도구지 "탈취 즉시 차단"이 아닙니다.

**동작 변경** — **superuser 이메일로는 가입할 수 없고(409), superuser 는 자기 계정을 지울 수 없습니다(403).** 권한이 "토큰의 이메일 == 설정값"이라 그 주소의 계정을 쥔 사람이 곧 superuser 이기 때문입니다. 삭제가 하드 삭제이고 회원가입이 공개인 이 서버에서, 이 두 가드가 없으면 계정이 사라진 창에 아무나 그 주소로 가입해 최고 권한을 가져갈 수 있습니다. 가입 거부 응답은 이미 등록된 이메일과 **구분되지 않습니다**(같은 409, 같은 본문).

**설정 키** — **`auth.superuserEmail`**(values, 기본 `""`)과 **`NEXUS__AUTH__SUPERUSER_PASSWORD`**(시크릿, 8자 이상). 둘 다 비우면 기능이 꺼지고 `/api/v1/admin/*` 는 누구에게나 403 입니다.

**주의** — **한쪽만 채우면 서버가 기동에 실패합니다.** 조용히 꺼지지 않습니다(CVAT 과 다른 점입니다). 운영자가 켰다고 믿는데 실제로는 꺼져 있는 상태가 가장 나쁘고, 그 사실이 정작 필요한 순간에야 드러나기 때문에 의도한 동작입니다. **차트는 이 짝을 검사할 수 없습니다** — 비밀번호는 Secret 에서 `envFrom` 으로 들어와 템플릿에 보이지 않습니다. `helm upgrade` 는 조용히 성공하고 **Pod 가 CrashLoop 로 드러나며**, 어느 쪽이 빠졌는지는 `kubectl logs` 에 적힙니다. **끌 때도 두 곳을 함께 비우세요** — values 만 지우고 Secret 에 비밀번호를 남기면 역시 기동에 실패합니다.

**주의** — **시크릿의 비밀번호는 최초 계정 생성 때만 쓰입니다.** 서버가 기동 시 그 계정이 없으면 만들고(그래야 그 주소를 아무도 선점할 수 없습니다), 이미 있으면 **비밀번호를 덮지 않습니다** — 운영자가 API 로 바꾼 값이 파드 재시작마다 되돌아가면 안 되기 때문입니다. 나중에 이 env 를 바꿔도 로그인 비밀번호는 바뀌지 않습니다. 잊었다면 `auth.superuserEmail` 을 **아직 가입되지 않은** 새 주소로 바꿔 재배포하십시오 — 그때 시크릿의 비밀번호로 계정이 새로 만들어집니다. 같은 주소를 유지해야 한다면 운영자가 DB 에서 그 `users` 행을 직접 지운 뒤 재기동하는 방법뿐입니다. **superuser 계정은 API 로 삭제할 수 없습니다**(403 — 바로 아래 항목).

**주의** — **이미 운영 중인 클러스터에서 켤 때는 그 주소가 이미 가입되어 있지 않은지 확인하세요.** 기동 시 그 이메일의 계정이 이미 있으면 서버는 그것을 **그대로 채택하고 비밀번호를 덮지 않습니다.** 즉 누군가 그 주소로 먼저 가입해 두었다면 그 사람이 superuser 가 됩니다. 선점 방지는 "서버가 먼저 만든다"로 이뤄지므로, 가입을 받기 전에 켜 두는 것이 안전합니다. 채택이 일어나면 기동 로그에 `warn` 으로 남습니다(새로 만들면 `info`).

**마이그레이션** — 없음. 새 테이블도 컬럼도 없습니다. 따라서 `helm rollback` 으로 이전 차트·이미지로 되돌아가는 것이 안전합니다.

**호환성** — **appVersion 0.1.3 이상이 필요합니다.** 그 이전 이미지는 `NEXUS__AUTH__*` 를 무시하므로 기동이 깨지지는 않지만 기능도 켜지지 않고, `/api/v1/admin/*` 는 404 입니다. `auth.superuserEmail` 을 비워두면 env 자체가 렌더되지 않아 어떤 이미지에서도 안전합니다.

**운영 조치** — **주인 없는 dataset 을 정리하려면 이 버전이 필요합니다.** `owner_user_id` 가 NULL 인 dataset 은 잠긴 것이 아니라 **인증된 누구나 쓸 수 있는** 상태입니다(소유자 게이트가 NULL 을 통과시킵니다). 계정을 하드 삭제하면 그 사람이 만든 dataset 이 전부 이 상태가 됩니다 — 필요 시 `GET /datasets` 의 `owner_user_id` 로 찾아 `PUT /api/v1/admin/datasets/{dataset_id}/owner` 로 다른 주인을 지정하세요.

**동작 변경** — **SDK `nx.upload` 에 `overwrite` 옵션이 생겼습니다**(서버·차트는 영향 없음, SDK 전용). 같은 CAS key 에 다른 내용이 이미 있으면 기본은 여전히 충돌 에러이고, `overwrite=True` 를 주면 대신 덮어씁니다 — 이때 썸네일도 새 내용으로 함께 다시 만듭니다(안 그러면 옛 썸네일이 새 이미지에 남습니다). 같은 내용이면 옵션과 무관하게 그대로 건너뜁니다.

**호환성** — **SDK 0.1.4 이상이 필요합니다.** 그 이전 SDK 로 `overwrite=True` 를 주면 `TypeError` 로 즉시 실패합니다(서버는 관여하지 않습니다). 옵션을 안 쓰면 구 SDK 로도 그대로 동작합니다.

**동작 변경** — **프로브가 셋으로 갈립니다.** 지금까지는 liveness·readiness 가 둘 다
`/_internal/health` 를 봤고, 그 핸들러는 **의존성을 조회하지 않고 무조건 200 을
돌려줬습니다** — readiness 가 아무것도 판정하지 않는 상태였습니다. 0.3.0 부터
`/_internal/live`(조회 없음)가 startup·liveness 를, `/_internal/health`(DB ping)가
readiness 를 맡습니다. liveness 가 DB 를 보면 DB failover(보통 30~120초)에 파드가
kill 되는데 재시작으로는 의존성이 복구되지 않아, 중단이 원래 장애보다 길어집니다.

**호환성** — 프로브 경로도 **appVersion 0.1.3 이상**을 요구합니다. `Chart.yaml` 의 appVersion 과 `values.yaml` 의 `image.tag` 를 모두 `0.1.3` 으로 맞춰 두었으므로 평소대로 올리시면 따로 하실 일은 없습니다. `--set image.tag` 로 **의도적으로 `0.1.2` 이하를 쓰시는 경우에만** 주의가 필요합니다 — startupProbe·livenessProbe 가 보는 `/_internal/live` 가 그 이미지에는 없어 404 가 프로브 실패로 계산되고, 파드가 Ready 에 이르지 못한 채 재시작을 반복합니다. 그때는 `startupProbe.enabled: false` 와 `livenessProbe.httpGet.path: /_internal/health` 를 함께 지정해 이전 동작으로 되돌리십시오.

**동작 변경** — **startupProbe 가 생겼습니다**(`periodSeconds 10 × failureThreshold 60`
= 기동 예산 600초). 서버는 마이그레이션·superuser 부트스트랩·CVAT 정리를 **전부 끝낸 뒤에**
포트를 엽니다. 그 구간의 프로브는 "200 이 아닌 응답"이 아니라 **connection refused** 를
받으므로, 예산이 없으면 스키마를 바꾸는 릴리스에서 kill → 재기동 → 마이그레이션 재시작이
반복됩니다. 실제 마이그레이션 소요는 기동 로그의 `마이그레이션 완료 elapsed_ms=…` 줄로
확인하실 수 있습니다(0.1.3 에서 함께 추가).

**수정** — **`serviceAccount` 가 실제로 배선됩니다.** 지금까지 `values.yaml` 에 블록은
있었지만 템플릿이 그 값을 참조하지 않아, 설정하셔도 **조용히 아무 일도 일어나지
않았습니다.** PodSecurity/NetworkPolicy 를 ServiceAccount 기준으로 거는 경우 통제를
걸었다고 믿는데 실제로는 안 걸린 상태였습니다. `create: true` 면 차트가 만들고,
`false` 면 기존 것을 씁니다(`name` 이 비면 `default`). 토큰은 기본으로 마운트하지
않습니다(`automountToken: false`) — 파드가 쿠버네티스 API 를 부르지 않기 때문입니다.

**설정 키** — **`jwt.ttlHours`**(비우면 서버 기본 24시간, 범위 1~8760).
이 서버는 **토큰을 무효화할 수 없으므로** 이 값이 곧 탈취·계정삭제·비밀번호변경의
노출 상한입니다. 범위를 벗어난 값을 주면 **기동에 실패합니다**(DB 연결보다 먼저 검사).
"설정 안 함"은 빈 문자열뿐입니다 — `0`을 주면 (빈 값과 달리) 그대로 서버에 전달되고,
범위 밖이라 기동이 실패합니다. 조용히 기본 24시간으로 되돌아가지 않습니다.

**설정 키** — **`auth.registrationEnabled`**(기본 `true`). `false` 로 하면
`POST /api/v1/auth/register` 만 403 이 되고 로그인·갱신·기존 계정 동작은 그대로입니다.
다만 **끄기 전에 필요한 계정을 먼저 만들어 두십시오** — 끈 뒤에는 superuser 도
새 계정을 만들 수 없습니다(계정 생성 경로가 register 하나뿐입니다).

**설정 키** — **`auth.docsEnabled`**(기본 `true`). `false` 로 하면
`/api-docs/openapi.json`·`/swagger-ui`·`/swagger-ui/` 세 경로가 **404** 가 됩니다
(403 이 아닙니다 — "있지만 막혔다"보다 "없다"가 덜 알려줍니다).

**설정 키** — **`waitForPostgres`**(기본 **꺼짐**). DB 가 뜨기 전에 기동하면 커넥션 풀
생성에서 즉시 실패해 CrashLoopBackOff 에 빠집니다. 기본을 끈 이유는 이 차트가 DB 주소를
Secret 의 `NEXUS__DATABASE__URL` 로만 받기 때문입니다 — 여기 host/port 를 적으면 같은
정보가 두 곳에 생겨 어긋날 수 있어, 켜는 쪽이 그 중복을 감수하겠다고 선택하는 구조로
두었습니다. startupProbe 600초만으로도 대부분의 경우 충분합니다.

## 0.2.1

image: `int2jieun/nexus-server:0.1.2`

파괴적 변경이 없어 patch 를 올렸습니다(0.2.0 → 0.2.1). 차트 템플릿과 설정 키는 그대로이고
이미지만 올라갑니다.

**동작 변경** — **`PATCH /samples/dimensions` 추가**(파괴적 아님). 샘플의 `meta.width`/`meta.height`를 벌크로 채웁니다. 이미 값이 있는 축은 **거부**하고 빈칸인 축만 채우므로, 이 경로로 기록된 크기를 덮어쓸 수 없습니다. 빈칸의 정의는 키 없음·`null`·0 이하이고, 숫자가 아닌 값(문자열·bool 등)이 들어 있으면 정체를 모르는 값으로 보아 건드리지 않습니다. 소유권 검사는 다른 쓰기와 동일합니다 — 소유자가 아니면 403입니다.

**동작 변경** — **`meta.width`/`meta.height`가 없는 샘플은 CVAT 편집 세션을 만들 수 없습니다.** 서버의 이 검사 자체는 이전부터 있었지만, 함께 나가는 **Python SDK 0.1.3부터 크기를 모를 때 `0`을 적지 않고 키를 아예 넣지 않기** 때문에 이제부터 실제로 걸리기 시작합니다. 세션 생성이 `"<sample_id>(meta.width/height 없음)"` 메시지와 함께 400으로 거부됩니다.

이전에는 `0`이 들어 있어 검사를 통과한 뒤, CVAT으로 내보내는 단계에서 그 인스턴스가 **조용히 빠졌습니다**(정규화 좌표 계산에 크기가 필요합니다). 작업자는 세션이 정상적으로 만들어진 것을 보고 나서야 일부 인스턴스가 없다는 것을 발견했고, 그 시점에는 원인을 추적할 단서가 없었습니다. 이제 실패가 앞으로 당겨져 원인이 메시지에 드러납니다.

**마이그레이션** — 없음. 기존 테이블만 사용하며 스키마를 바꾸지 않습니다. 따라서 `helm rollback` 으로 이전 차트·이미지로 되돌아가는 것이 안전합니다.

**설정 키** — 없음.

**호환성** — **Python SDK 0.1.3 이상에서만 쓸 수 있는 기능이 있습니다.** `nx.probe`와 `ds.backfill_dims()`(아래 운영 조치)가 0.1.3에서 추가됐습니다. 구 SDK(0.1.2 이하)로도 서버는 정상 동작하며 그 기능만 쓸 수 없습니다. 반대로 SDK 0.1.3을 **구 서버(appVersion 0.1.1 이하)** 에 붙이면 `ds.backfill_dims()`가 404를 받습니다 — 서버를 먼저 올리는 순서가 맞습니다. 나머지 SDK 0.1.3 기능은 구 서버에서도 동작합니다.

**운영 조치** — **CVAT 편집을 쓰는 데이터셋이라면 업그레이드 후 크기 보정을 한 번 돌리세요.** 위 동작 변경은 **앞으로 등록될** 샘플에만 해당합니다. 이전에 `0`으로 적재된 기존 샘플은 여전히 세션 생성을 통과한 뒤 export에서 조용히 빠지며, 그것을 고치는 도구가 SDK 0.1.3의 `ds.backfill_dims()`입니다.

```python
ds = nx.Dataset.load_or_create("<dataset>", "<version>")
report = ds.backfill_dims(dry_run=True)   # 대상 규모와 실제 측정 가능 건수만 확인
report = ds.backfill_dims(workers=8)      # 적용
```

CAS에서 각 이미지의 **앞부분 64KB만** 받아 헤더로 크기를 재므로 원본을 다시 내려받지 않습니다. `dry_run=True`도 측정까지 실제로 수행하고 쓰기만 건너뛰므로, 적용 전에 "몇 건을 정말 잴 수 있는지"를 확인할 수 있습니다. 반환값의 `applied`·`rejected`로 결과를 확인하세요.

**주의** — **이 엔드포인트는 sealed 버전에 속한 샘플의 `meta`도 채웁니다.** Seal 이후 모든 변경이 차단된다는 원칙의 예외처럼 보이지만, `samples.meta`는 애초에 seal의 대상이 아닙니다 — seal이 CAS에 박제하고 해시로 고정하는 것은 annotation 스냅샷이고, sealed 버전의 `meta` 조회는 언제나 살아 있는 행을 읽어 왔습니다. 게다가 이 경로는 빈칸을 채우는 것만 가능해 기록된 값을 지울 수 없습니다. `0`은 측정된 값이 아니라 구 SDK가 자리를 채우려고 넣은 값이므로, 그대로 얼려두는 것은 재현성을 지키는 일이 아니라 결함을 보존하는 일이 됩니다. 이 성질을 이번 릴리스에서 처음 문서화합니다.

## 0.2.0

image: `int2jieun/nexus-server:0.1.1`

파괴적 변경이 있어 patch 대신 minor 를 올렸습니다(0.1.x → 0.2.0). `~0.1.0`·`^0.1.0` 같은
버전 제약을 쓰는 배포에서 이 릴리스가 자동으로 통과하지 않도록 하기 위함입니다.

**동작 변경** — **파괴적 변경 4건. 그냥 올리면 곧바로 적용됩니다.**

아래 ①~④ 는 전부 **서버 쪽** 변경이라 새 이미지(`0.1.1`)가 뜨는 시점부터 적용되고,
이 차트는 기본값으로 그 이미지를 배포합니다. 

① **조회를 포함한 모든 엔드포인트가 JWT를 요구합니다.** 예외는 회원가입·로그인·`/_internal/health`·`/api-docs/openapi.json`, 그리고 Swagger UI 정적 셸(`/swagger-ui`, `/swagger-ui/`) 여섯뿐입니다. 이전에는 `GET /datasets`, `GET /samples`, `GET /instances` 등 조회 26개 경로에 인증 검사가 아예 없었습니다. 토큰 없이 호출하던 프론트·대시보드·크론 스크립트는 업그레이드 즉시 **401**을 받습니다. 서버는 정상 기동하고 프로브도 초록이라, 클라이언트가 죽는 것 외에는 증상이 드러나지 않습니다.

② **Dataset을 바꾸는 모든 요청에 소유권 검사가 적용됩니다.** 소유자가 아닌 계정의 적재·seal·삭제·이름변경·태그·annotation 수정은 **403**입니다. `owner_user_id`가 NULL인 기존 dataset은 통과합니다(레거시 호환). **네 항목 중 가장 조용한 변경입니다** — Python SDK 0.1.1 이하는 403을 예외로 올리지 않고 "0건 성공, N건 실패"를 찍은 뒤 종료코드 0으로 끝냅니다. 적재 CI·크론이 아무것도 넣지 않고 성공한 것처럼 보입니다. SDK 0.1.2부터 예외를 던집니다.

③ **`POST /api/v1/upload/presign`이 제거되었습니다** — 호출하면 404. 요청한 bucket/key를 그대로 서버 자격증명으로 서명해 줘서, 인증된 사용자면 누구나 남의 sealed manifest를 덮어쓸 수 있었습니다. 업로드는 SDK가 CAS 자격증명으로 직접 서명합니다(`nx.upload`) — **SDK는 이 엔드포인트를 쓴 적이 없어 SDK 사용자는 영향이 없습니다.** 직접 호출하는 자체 코드가 있는지만 확인하세요.

④ **CAS bucket/key에 문법 제약이 생겼습니다.** key에 `%`(퍼센트 인코딩)·선행 `/`·`..`·`//`·제어문자를 쓸 수 없고, bucket은 S3 규칙(소문자·숫자·`-`·`.`, 3~63자)을 따라야 합니다. 또 `thumb/`·`manifests/`·`annotations/`로 시작하는 key는 asset으로 등록할 수 없습니다(nexus가 관리하는 시스템 객체 영역이라, 등록을 허용하면 샘플 삭제만으로 남의 썸네일·sealed manifest를 지울 수 있었습니다). **위반 시 ingest가 400**입니다. **기존 데이터의 조회·seal은 영향받지 않습니다** — 제약은 신규 등록에만 걸립니다. 다만 그런 key를 가진 기존 CAS 객체는 삭제 시 회수되지 않고 남습니다(삭제 자체는 정상 성공).

**동작 변경** — **`POST /api/v1/auth/refresh` 추가**(파괴적 아님). 아직 유효한 토큰을 새 24시간 토큰으로 바꿉니다. 응답은 로그인과 같은 모양이라 그대로 바꿔 끼우면 됩니다. **만료된 뒤에는 갱신할 수 없으므로**(401) 클라이언트는 만료를 기다리지 말고 미리 불러야 합니다 — 401을 받고 나서는 이미 늦어 다시 로그인해야 합니다. 비밀번호를 받지 않으므로 자격증명을 보관하면 안 되는 프론트엔드가 대상입니다. 인증 경로에서 유일하게 DB를 조회하는데, 안 그러면 삭제된 계정이 갱신을 반복해 영구히 접근을 유지할 수 있기 때문입니다.

**동작 변경** — **`POST /api/v1/auth/password`(비밀번호 변경)·`DELETE /api/v1/auth/account`(계정 삭제) 추가**(파괴적 아님). 기존 동작을 바꾸지는 않지만, 두 가지를 알고 써야 합니다.

- **토큰은 발급 후 만료(최대 24시간)까지 무효화할 수 없습니다.** 서버가 요청마다 토큰을 검증할 때 DB를 조회하지 않기 때문입니다(대량 적재 시 커넥션 경합을 피하려는 선택). 따라서 **비밀번호를 바꾸거나 계정을 삭제해도 이미 발급된 토큰은 만료 시점까지 유효합니다.** 자격증명 유출에 대응해 비밀번호를 바꾸는 경우, 유출된 토큰이 최대 24시간 더 살아 있다는 뜻입니다. 즉시 차단이 필요하면 `NEXUS__JWT__SECRET`을 교체해야 하고, 그 경우 **모든 사용자가 재로그인**합니다.
- **계정 삭제는 그 계정이 소유한 dataset을 지우지 않고 소유자만 해제합니다.** 삭제 응답의 `released_datasets`가 해제된 개수입니다. 한 사람의 탈퇴로 팀이 쓰던 학습 데이터가 사라지는 편이 더 위험하다는 판단입니다. 대신 그 dataset은 `owner_user_id`가 NULL이 되어 **위 ②의 보호를 받지 못합니다** — 인증된 누구나 수정·삭제할 수 있고, 마지막 version을 삭제하면 dataset도 함께 사라집니다. CAS에 있는 원본 객체는 삭제 요청에 `delete_cas`를 지정한 경우에만 CAS로 삭제 요청이 가고, 그때도 실제 정리는 CAS 쪽 GC가 수행합니다.

**마이그레이션** — 포함. 서버 이미지 0.1.1에 annotation session 테이블 추가가 들어갑니다.

- 영향받는 테이블: `annotation_sessions`, `annotation_session_frames` (신규 생성)
- 예상 소요시간: 테이블 생성만이라 행 수와 무관하게 수 초
- 롤백: **정정(2026-08-28): 「스키마는 안전합니다」는 맞지만 기동은 되지 않습니다.**
  이 버전은 마이그레이션 `012`(annotation session)를 추가하며, 이미지 `0.1.0`
  으로는 롤백할 수 없습니다 — sqlx 부기 검사가 기동을 거부합니다(이 파일 앞부분의 정정 이력 참조). 되돌리려면
  `_sqlx_migrations` 에서 해당 행을 지우거나 업그레이드 전 스냅샷을 복원해야 합니다.
  아래는 원문입니다. ~~추가만 하는 변경이라 이전 이미지가 새 스키마에서 그대로
  기동합니다.~~ 다만 **되돌리면 이 릴리스의 보안 변경도 함께 원복됩니다** — ①②의 인증·소유권
  검사가 사라지고 ③의 `upload/presign`이 되살아납니다. 장애 대응으로 이미지를 0.1.0 으로
  내리는 경우, 그 구간에는 조회 API가 다시 무인증으로 열린다는 점을 알고 내려야 합니다.

**설정 키** — `cvat.baseUrl`, `cvat.user`, `cvat.organization`, `cvat.projectNamePrefix`, `cvat.segmentSize`, `cvat.maxSessionSamples`, `cvat.staleCreatingSecs` 추가. **전부 선택입니다.** `projectNamePrefix`만 `nexus`이고 나머지는 비어 있습니다 — 비워두면 해당 env가 렌더되지 않아 서버 기본값(`segmentSize` 0, `maxSessionSamples` 2000, `staleCreatingSecs` 1800)이 적용됩니다.

**설정 키** — `service.targetPort`와 두 프로브의 `httpGet.port`가 숫자 `8090`에서 **컨테이너 포트 이름 `http`**로 바뀌었습니다. 기본값 배포에서는 렌더 결과가 동일해 영향이 없습니다. 이제 `server.port` 하나만 바꾸면 컨테이너·앱·Service·프로브가 모두 따라갑니다 — 전에는 `server.port`만 바꾸면 프로브가 옛 포트를 찔러 Pod가 Ready가 되지 않았습니다. `values-*.yaml`에서 이 세 값을 숫자로 override하고 있었다면 그대로 동작하지만, `server.port`와 어긋나지 않는지 확인하세요.

**호환성** — CVAT 연동에는 **appVersion 0.1.1 이상**이 필요합니다. 그 이전 이미지는 `cvat` 설정 자체를 모릅니다. 다만 `NEXUS__CVAT__*` env를 줘도 **기동이 깨지지는 않습니다** — 모르는 설정 섹션은 무시되고 CVAT 기능만 없는 상태로 정상 기동합니다(실측 확인). 

**호환성** — `ingest.batchItemConcurrency`는 이야기가 다릅니다. 그 필드는 구 이미지에도 **존재하되** 하위 필드에 serde 기본값이 없던 시기가 있어, 일부만 주입하면 역직렬화가 실패해 기동이 깨집니다. `values.yaml`의 해당 주석을 참고하세요.

**호환성** — **Python SDK는 0.1.2 이상을 권장합니다.** 0.1.0/0.1.1도 동작은 합니다(로그인 시 세션 헤더에 토큰을 붙여 모든 요청에 실어 보내므로 위 ①에 걸리지 않습니다). 올려야 하는 이유는 ②입니다 — 구 SDK는 소유권 거부를 예외로 올리지 않아 적재 실패가 조용히 지나갑니다. SDK 0.1.2를 구버전 서버에 써도 전면 실패하지는 않고, 계정 API와 annotation session 기능만 404가 됩니다.

0.1.2는 토큰 만료도 스스로 처리합니다 — 만료 5분 전부터 위 `refresh`로 미리 갱신하고, 그래도 만료된 채 호출하면 401을 받아 자동으로 다시 로그인한 뒤 재시도합니다. 오래 도는 적재 스크립트나 며칠 열어둔 노트북을 재시작할 필요가 없어집니다. 구버전 서버에 붙으면 `refresh`가 404이므로 한 번만 확인하고 재로그인 방식으로만 동작합니다.

**운영 조치** — **이미지 태그를 따로 지정하지 마세요.** 차트와 이미지는 함께 검증해서 짝으로 내보냅니다. 옵션 없이 올리면 이 차트가 정한 조합(`int2jieun/nexus-server:0.1.1`)이 그대로 설치됩니다.

```bash
helm repo update
helm upgrade --install nexus-server int2nexus/nexus-server -n <namespace> \
  --set cas.baseUrl=<CAS 주소>          # 환경별 값만 지정
```

`--set image.tag=...`로 덮으면 차트가 기대하는 서버 동작과 실제 이미지가 어긋날 수 있습니다. 이 버전은 특히 **차트 쪽 변경(CVAT env 조건부 주입, named port)과 서버 쪽 변경(인증·소유권)이 함께 맞물려** 있습니다. 태그를 지정해야 하는 경우는 롤백처럼 의도적으로 이전 이미지를 쓸 때뿐이고, 그때는 아래 `**호환성**` 항목을 먼저 확인하세요.

**운영 조치** — **업그레이드 전에 무인증으로 nexus를 호출하는 클라이언트가 있는지 점검하세요.** 대시보드, 크론 스크립트, `curl` 기반 헬스체크가 대상입니다. 토큰 없이 조회하던 것이 하나라도 있으면 업그레이드 직후 401로 죽습니다. 프론트는 401(재로그인)과 403(권한 없음)을 구분해 처리해야 합니다 — 둘을 같이 다루면 권한 문제에서 무한 재로그인 루프가 납니다.

**운영 조치** — **적재 경로의 Python SDK를 0.1.2 이상으로 올리세요.** 위 ②가 이 릴리스에서
가장 조용한 실패입니다. 구 SDK는 소유권 거부(403)를 예외로 올리지 않고 종료코드 0으로 끝나서,
적재 CI·크론이 **아무것도 넣지 않은 채 성공으로 표시됩니다.** 로그를 보지 않으면 며칠 뒤
"데이터가 없다"로 발견됩니다.

SDK를 올릴 수 없다면 업그레이드 후 첫 적재를 **종료코드가 아니라 반영 건수로 판정하세요.**
적재 로그의 "N건 실패" 줄이 0인지 확인하고, dataset의 샘플 수가 실제로 늘었는지 봅니다.
성공으로 끝난 실행에서도 0건일 수 있다는 것이 이 변경의 요지입니다.

**운영 조치** — 위 ④에 걸리는 기존 데이터가 있는지 확인하려면(결과가 0행이면 무시해도 됩니다):

```sql
SELECT DISTINCT bucket, key FROM sample_assets
 WHERE key LIKE '%\%%' ESCAPE '\' OR key LIKE '/%' OR key LIKE '%//%'
    OR key LIKE 'thumb/%' OR key LIKE 'manifests/%' OR key LIKE 'annotations/%'
    OR bucket !~ '^[a-z0-9][a-z0-9.-]{1,61}[a-z0-9]$';
```

걸리는 행이 있어도 **조회와 seal은 정상 동작합니다.** 그 key로 다시 적재하는 것만 400이 되고, 해당 CAS 객체는 샘플 삭제 시 회수되지 않고 남습니다.

`cas.defaultBucket` 값이 S3 규칙(소문자·숫자·`-`·`.`)을 따르는지도 함께 확인하세요. 어긋나면 기동 로그에 `could not ensure manifest bucket` 경고가 뜨고 seal이 실패합니다(기동 자체는 됩니다).

**운영 조치** — 소유자가 없는(`owner_user_id` NULL) 기존 dataset은 **인증된 누구나 수정·삭제할 수 있습니다.** 소유권 도입 이전에 만들어진 dataset과, 소유자 계정이 삭제된 dataset이 여기 해당합니다. 후자는 계정 삭제 API가 계속 만들어내므로 **이 점검은 업그레이드 시 한 번이 아니라 계정을 삭제할 때마다 다시 해야 합니다.** 현황은 이렇게 봅니다.

```sql
SELECT d.name, coalesce(u.email, '(주인 없음)') AS owner
FROM datasets d
LEFT JOIN users u ON u.user_id = d.owner_user_id
ORDER BY d.owner_user_id NULLS FIRST, d.name;
```

운영 데이터라면 소유자를 지정하세요. 지정하는 API는 없으므로 DB에서 처리합니다.

```sql
UPDATE datasets
SET owner_user_id = (SELECT user_id FROM users WHERE email = 'owner@example.com')
WHERE name = 'my-dataset';
```

- **이메일이 존재하지 않으면 `owner_user_id`가 NULL이 되어 보호가 걸리지 않습니다.** 서브쿼리가 조용히 NULL을 반환하기 때문입니다 — 실행 후 위 조회로 반드시 확인하세요.
- **지정하는 순간 그 dataset은 해당 계정 전용이 됩니다.** 여러 사람이 함께 적재하던 dataset이라면 나머지 인원이 전부 막힙니다. 되돌리려면 `owner_user_id = NULL`로 설정합니다.
- 새로 만드는 dataset은 생성한 계정이 자동으로 소유자가 되므로 이 작업이 필요 없습니다.

**운영 조치** — CVAT 연동을 쓰려면 기존 Secret에 `NEXUS__CVAT__PASSWORD` 키를 추가해야 합니다. 그리고 CVAT 쪽에 ① 서비스 계정, ② CVAT 워커에서 CAS 주소로의 네트워크 도달, ③ smokescreen 사설대역 허용(`SMOKESCREEN_OPTS=--allow-range=...`)이 준비되어야 합니다. ③이 없으면 세션이 `failed`가 되고 이미지 다운로드 실패 사유가 세션 `error`에 기록됩니다.

**주의** — CVAT을 설정하지 않아도 nexus는 정상 동작합니다. 세션 **생성**과 **결과 회수(import)**만 503을 반환하고, 세션 목록·단건 조회·close·delete는 CVAT 없이도 응답합니다(이미 만들어진 세션을 정리할 수 있어야 하기 때문입니다). 카탈로그·업로드·seal·조회는 영향을 받지 않습니다. 설정한 뒤 CVAT이 다운되어도 마찬가지입니다.

**주의** — 이미지·썸네일은 클라이언트가 CAS에서 직접 받으며, 이는 CAS가 익명 GET을 허용하도록 의도된 동작입니다. **위 ①의 인증 강화는 nexus API에만 적용되고 CAS 접근 방식은 바뀌지 않았습니다** — 프론트의 `<img>` 태그는 수정할 필요가 없습니다.

## 0.1.0

image: `int2jieun/nexus-server:0.1.0`

이 버전부터 변경 이력을 남깁니다.
