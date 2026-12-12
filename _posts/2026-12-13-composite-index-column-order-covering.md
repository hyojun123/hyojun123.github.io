---
layout: post
title: '복합 인덱스 컬럼 순서와 커버링 인덱스: 같은 열인데 순서만 바꿔도 인덱스를 67배 더 읽는 이유'
author : 효준
date: 2026-12-13 01:00
tags: [backend]
image: /files/covers/index.jpg
---

## 인덱스를 걸었는데 왜 아직 느릴까

느린 쿼리에 인덱스를 거는 것까지는 많은 개발자가 익숙합니다. 그런데 조건 열이 두세 개가 되면 고민이 생깁니다. `(shop_id, created_at)`으로 만들지 `(created_at, shop_id)`로 만들지, `status`는 어디에 넣을지, 조회하는 `amount`까지 인덱스에 넣을지 정해야 합니다. 열 구성이 같으면 효과도 같을 것 같지만 실제로는 그렇지 않습니다.

순서를 잘못 잡으면 인덱스는 분명히 쓰이는데 필요한 것보다 수십, 수백 배 많은 블록을 읽습니다. `EXPLAIN`에는 `Index Scan`이라고 찍히니 문제를 알아채기도 어렵습니다. 반대로 열을 잘 고르고 필요한 값을 인덱스에 함께 담으면 테이블을 아예 읽지 않고 답을 낼 수도 있습니다.

이 글은 PostgreSQL 17에서 복합 인덱스의 열 순서를 바꿔 가며 읽는 양이 어떻게 달라지는지 재현합니다. 이어서 커버링 인덱스(`INCLUDE`)로 테이블 읽기를 없애 보고, 그 대가로 무엇을 잃는지도 측정합니다.

<!--more-->

실험은 노트북(Apple M4 Pro)의 Docker에서 `public.ecr.aws/supabase/postgres:17.11.0.018` 이미지(PostgreSQL 17.11)를 띄워 진행했습니다. 가짜 주문 데이터 40만 건(테이블 57MB)을 가게 100곳에 무작위로 흩어 넣었고, 설정은 `shared_buffers` 48MB, `work_mem` 4MB입니다. 측정 당시 Docker VM에 남은 메모리가 적어 병렬 쿼리와 JIT를 끄고 공유 메모리를 줄였습니다. 시간은 `EXPLAIN (ANALYZE, BUFFERS)`가 보고한 서버 실행 시간을 예열 후 5번씩, 같은 실험을 3회 반복해 범위로 적었습니다. **모두 예제 환경의 결과이며 실제 서비스의 수치가 아닙니다.**

## 1. 예제 테이블과 쿼리

예제 테이블은 지난 [슬로우 쿼리 글]({{ site.baseurl }}/2026/12/12/slow-query-explain-analyze-index/)과 비슷한 주문 테이블입니다. 이번에는 `user_id` 대신 `shop_id`를 두어, 가게 하나에 주문이 4천 건 정도 쌓이게 했습니다. `status`는 `paid` 90%, `shipped` 9%, `refunded` 1%이고, 주문은 시간순으로 들어갑니다.

```sql
CREATE TABLE orders (
  id         bigserial PRIMARY KEY,
  shop_id    int         NOT NULL,   -- 가게 100곳
  status     text        NOT NULL,   -- paid / shipped / refunded
  amount     int         NOT NULL,
  created_at timestamptz NOT NULL,   -- 2026-01-01부터 75초 간격
  memo       text        NOT NULL
);
```

가게 관리자 화면에서 흔히 볼 법한 쿼리 세 가지를 기준으로 삼았습니다.

- 기간 조회: 가게 42의 3월 주문 합계(`shop_id = 42 AND created_at` 범위)
- 최근 목록: 가게 42의 최근 주문 20건, 상태별 최근 20건(`ORDER BY created_at DESC LIMIT 20`)
- 집계: 가게 42의 올해 주문 금액 합계(`sum(amount)`)

가게 42의 주문은 4,070건이고, 그중 3월 주문은 334건입니다. 3월 전체 주문은 가게를 가리지 않고 35,712건입니다. 이 숫자들이 뒤의 결과를 읽는 열쇠입니다.

## 2. 왜 순서가 중요한가: B-tree는 앞 열부터 정렬된다

B-tree 복합 인덱스는 첫 번째 열로 정렬하고, 첫 번째 열이 같은 항목끼리 두 번째 열로 정렬합니다. 전화번호부가 성으로 먼저 정렬되고 같은 성 안에서 이름으로 정렬되는 것과 같습니다. 이름만 알고 성을 모르면 전화번호부 전체를 넘겨야 합니다.

PostgreSQL 공식 문서는 이 규칙을 정확하게 적어 두었습니다. 앞쪽 열들의 등호 조건, 그리고 등호 조건이 없는 첫 열의 부등호(범위) 조건까지만 인덱스에서 **읽을 구간을 좁히는 데** 쓰입니다. 그보다 오른쪽 열의 조건은 인덱스 안에서 확인되어 테이블 방문은 줄여 주지만, 읽어야 할 인덱스 구간은 줄이지 못합니다.

## 3. 재현 1: 등호 열이 앞, 범위 열이 뒤

같은 두 열로 순서만 바꾼 인덱스를 하나씩 만들어 기간 조회를 실행했습니다. 테이블 읽기를 빼고 인덱스만 비교하려고 `VACUUM` 후 `count(*)`(Index Only Scan)도 함께 쟀습니다. 비트맵 스캔은 꺼서 두 인덱스가 같은 방식으로 읽히게 했습니다.

```sql
CREATE INDEX ix_shop_created ON orders (shop_id, created_at);   -- 등호 열이 앞
CREATE INDEX ix_created_shop ON orders (created_at, shop_id);   -- 범위 열이 앞

SELECT count(*) FROM orders
WHERE shop_id = 42 AND created_at >= '2026-03-01' AND created_at < '2026-04-01';
```

| 쿼리 | 인덱스 | 실행 시간 | 버퍼 |
|---|---|---|---|
| 3월 `sum(amount)` | `(shop_id, created_at)` | 0.34~0.58ms | 258~259 |
| 3월 `sum(amount)` | `(created_at, shop_id)` | 0.81~1.08ms | 394~395 |
| 3월 `count(*)` | `(shop_id, created_at)` | 0.10~0.22ms | 5 |
| 3월 `count(*)` | `(created_at, shop_id)` | 0.60~0.90ms | 141 |
| 1~6월 `count(*)` | `(shop_id, created_at)` | 0.24~0.30ms | 12 |
| 1~6월 `count(*)` | `(created_at, shop_id)` | 2.92~5.26ms | 802 |

두 인덱스 모두 `EXPLAIN`에는 `Index Cond`에 세 조건이 다 들어간 것으로 나옵니다. 하지만 읽은 양은 전혀 다릅니다. `(created_at, shop_id)`는 3월에 해당하는 모든 가게의 항목 35,712개를 훑으면서 하나하나 `shop_id = 42`인지 확인했습니다. 인덱스만 따지면 3월은 5 대 141, 1~6월은 12 대 802로, 기간이 길어질수록 차이가 커집니다. 1~6월 조회에서는 같은 열로 만든 인덱스인데 67배 가까이 더 읽었습니다.

`sum(amount)`처럼 테이블을 읽어야 하는 쿼리에서는 차이가 1.5배 정도로 줄었습니다. 결과 334행을 찾아 테이블 블록 약 250개를 읽는 비용이 두 경우에 똑같이 붙기 때문입니다. 순서를 잘못 잡은 비용은 인덱스 구간이 넓어질수록, 그리고 결과가 적을수록 두드러집니다.

<img src="{{ site.baseurl }}/files/composite-index-column-order-covering/index-scan-range.svg" alt="같은 조건(shop_id = 42, created_at 3월)에서 두 인덱스가 읽는 구간 비교. 왼쪽 (shop_id, created_at) 인덱스는 가게별로 묶이고 그 안에서 시간순이라 '42 · 3월 (334건)' 칸만 읽으며, 3월 count(*) 5 버퍼, 1~6월 count(*) 12 버퍼. 오른쪽 (created_at, shop_id) 인덱스는 시간순으로 모든 가게가 섞여 있어 '3월 · 가게 1~100 (35,712건)'을 전부 훑으며 shop_id = 42인지 확인하고 맞는 것은 334건이며, 3월 count(*) 141 버퍼, 1~6월 count(*) 802 버퍼." style="max-width:100%;height:auto;">

정리하면 **등호(`=`)로 찾는 열을 앞에, 범위(`>=`, `<`, `BETWEEN`)로 찾는 열을 뒤에** 둡니다. "선택도가 높은 열을 앞에"라는 조언도 자주 보이지만, 이 예제에서 `created_at` 범위는 한 달이면 전체의 약 9%라 선택도로만 보면 `shop_id`(1%)와 큰 차이가 없습니다. 순서를 가른 것은 선택도가 아니라 조건의 종류였습니다.

## 4. 재현 2: 앞 열 조건이 없는 쿼리

`(shop_id, created_at)` 인덱스만 있는 상태에서 `shop_id` 없이 날짜로만 조회하면 어떻게 될까요? 가게 구분 없이 3월 1일 하루 주문 합계를 구했습니다.

```sql
SELECT sum(amount) FROM orders
WHERE created_at >= '2026-03-01' AND created_at < '2026-03-02';
```

| 인덱스와 방식 | 실행 시간 | 버퍼 | 플랜 |
|---|---|---|---|
| `(shop_id, created_at)`만, 플래너 선택(3회 중 2회) | 61.98~501.00ms | 7,274~7,347 | Seq Scan |
| `(shop_id, created_at)`만, 플래너 선택(3회 중 1회) | 6.18~6.96ms | 1,560 | Bitmap Index Scan → Bitmap Heap Scan |
| `(shop_id, created_at)`만, 시퀀셜 스캔 금지 | 6.44~51.05ms | 1,557~1,560 | Bitmap Index Scan → Bitmap Heap Scan |
| `(created_at)` 인덱스 | 0.21~0.38ms | 28~52 | Index Scan |

플래너는 세 번 중 두 번은 테이블 전체를 읽었고, 한 번은 복합 인덱스를 골랐습니다. 데이터는 같았지만 회차마다 `ANALYZE`가 새로 뽑은 표본 통계가 달라 비용 추정이 갈린 것으로 보입니다. 첫 회차의 501ms는 VM 메모리가 바닥났을 때 튄 값으로 보입니다.

복합 인덱스를 쓴 경우에도 버퍼가 1,560이었습니다. 인덱스 크기가 12MB(약 1,536블록)이니 **인덱스 전체를 처음부터 끝까지 읽은 셈**입니다. `Index Cond`에 `created_at` 조건이 보여도, 앞 열 `shop_id`에 조건이 없으니 읽을 구간을 좁히지 못한 것입니다. 날짜만으로 조회하는 쿼리가 따로 있다면 `(created_at)` 인덱스가 따로 필요합니다.

PostgreSQL 18부터는 이 상황이 조금 달라집니다. 18 릴리스 노트(2025-09-25)에는 B-tree 인덱스의 스킵 스캔(skip scan)이 추가되어 복합 인덱스를 더 많은 경우에 쓸 수 있게 됐다고 적혀 있습니다. 이 글은 17에서 측정했으므로 18의 효과는 확인하지 않았습니다. 버전을 올린 뒤라면 같은 쿼리를 다시 `EXPLAIN`해 보세요.

## 5. 재현 3: ORDER BY와 LIMIT까지 인덱스로 끝내기

목록 화면의 쿼리는 대개 정렬과 `LIMIT`이 붙습니다. 인덱스가 정렬 순서까지 맞춰 주면 별도 정렬 없이 앞에서부터 20건만 읽고 멈출 수 있습니다. 공식 문서도 인덱스가 `ORDER BY`를 별도 정렬 단계 없이 만족시킬 수 있고, `LIMIT`이 있으면 앞의 n행만 읽고 나머지는 훑지 않는다고 설명합니다. B-tree는 거꾸로도 읽을 수 있어서 `DESC` 정렬에도 그대로 쓰입니다.

```sql
SELECT id, amount, created_at FROM orders
WHERE shop_id = 42 ORDER BY created_at DESC LIMIT 20;
```

| 인덱스 | 실행 시간 | 버퍼 | 플랜 |
|---|---|---|---|
| `(shop_id)` | 3.55~6.67ms | 3,135~3,145 | 4,070행 모두 읽고 Sort → Limit |
| `(shop_id, created_at)` | 0.05~0.11ms | 19 | Index Scan(역방향) → Limit |

`(shop_id)`만 있으면 가게 42의 주문 4,070건을 전부 테이블에서 읽어 정렬한 뒤 20건을 잘랐습니다. 가게가 클수록 이 비용은 계속 커집니다. `(shop_id, created_at)`은 가게 42 구간의 끝에서부터 20건만 읽고 멈췄습니다. 같은 원리로 커서 기반 페이지네이션도 이 인덱스 하나로 처리할 수 있습니다([키셋 페이지네이션 글]({{ site.baseurl }}/2026/12/01/offset-keyset-pagination/) 참고).

### 조건이 하나 더 붙을 때: status는 어디에 둘까

이번에는 상태별 최근 20건입니다. 세 가지 인덱스를 비교했습니다.

```sql
SELECT id, amount, created_at FROM orders
WHERE shop_id = 42 AND status = 'refunded'
ORDER BY created_at DESC LIMIT 20;
```

| 상태(가게 42 안 비율) | 인덱스 | 실행 시간 | 버퍼 | 필터로 버린 행 |
|---|---|---|---|---|
| `shipped`(약 8%) | `(shop_id, created_at)` | 0.27~1.55ms | 208~209 | 259 |
| `shipped` | `(shop_id, created_at, status)` | 0.08~0.15ms | 25 | 0 |
| `shipped` | `(shop_id, status, created_at)` | 0.07~1.85ms | 23 | 0 |
| `refunded`(약 1%) | `(shop_id, created_at)` | 1.51~2.59ms | 1,537~1,547 | 1,949 |
| `refunded` | `(shop_id, created_at, status)` | 0.11~0.18ms | 40 | 0 |
| `refunded` | `(shop_id, status, created_at)` | 0.08~0.50ms | 23 | 0 |

`(shop_id, created_at)`은 최근 주문부터 테이블 행을 하나씩 열어 `status`를 확인했습니다. `refunded` 20건을 찾으려고 1,969행을 열고 1,949행을 버렸습니다. 드문 값일수록 버리는 행이 늘어납니다.

`status`를 맨 뒤에 붙인 `(shop_id, created_at, status)`는 `status`를 인덱스 안에서 확인하므로 테이블 방문이 사라졌습니다. 다만 앞의 규칙대로 읽는 구간은 줄지 않아, 드문 `refunded`에서는 인덱스 블록을 40개 읽었습니다. `(shop_id, status, created_at)`은 등호 열 두 개를 앞에 두었으니 가게 42의 `refunded` 구간으로 바로 들어가 정렬된 순서대로 20건만 읽었습니다. **등호 열들 → 정렬 열** 순서가 가장 적게 읽습니다.

## 6. 커버링 인덱스: 테이블을 아예 안 읽기

지금까지의 쿼리는 결과 행을 찾은 뒤 테이블(heap)에 가서 나머지 열을 읽었습니다. 쿼리가 필요로 하는 열이 모두 인덱스에 있으면 테이블을 건너뛰는 Index Only Scan이 가능합니다. 검색에는 쓰지 않지만 함께 꺼내고 싶은 열은 `INCLUDE`로 넣습니다.

```sql
CREATE INDEX ix_cover ON orders (shop_id, created_at) INCLUDE (amount);

SELECT count(*), sum(amount) FROM orders
WHERE shop_id = 42 AND created_at >= '2026-01-01';
```

공식 문서에 따르면 `INCLUDE` 열은 비키(non-key) 열이라 검색 조건에는 쓰이지 않고, 유니크 제약 판단에서도 빠지며, Index Only Scan에서 테이블을 거치지 않고 값을 돌려주는 용도입니다. 키 열에 넣지 않으니 정렬 순서에 영향을 주지 않습니다.

여기에는 조건이 하나 더 있습니다. MVCC 때문에 인덱스 항목만으로는 그 행이 지금 트랜잭션에 보이는지 알 수 없습니다. 그래서 Index Only Scan은 항목을 찾을 때마다 가시성 맵(visibility map)을 보고, 해당 테이블 페이지가 "모두 보임(all-visible)"으로 표시돼 있지 않으면 결국 테이블을 방문합니다. 이 표시를 채우는 것이 `VACUUM`입니다.

이를 확인하려고 autovacuum을 끈 테이블에 데이터를 넣고, `VACUUM` 전후와 일부 행을 `UPDATE`한 뒤를 비교했습니다. 0.1%는 400행, 1%는 4천 행을 바꾼 것입니다.

| 인덱스 | 상태 | 실행 시간 | 버퍼 | 플랜(Heap Fetches) |
|---|---|---|---|---|
| `(shop_id, created_at)` | VACUUM 후 | 3.46~6.98ms | 3,145 | Bitmap Heap Scan |
| `INCLUDE (amount)` | VACUUM 전 | 3.58~5.67ms | 3,149 | Bitmap Heap Scan |
| `INCLUDE (amount)` | VACUUM 후 | 0.39~0.50ms | 24 | Index Only Scan(0) |
| `INCLUDE (amount)` | VACUUM 후 0.1% UPDATE | 0.80~1.79ms | 185 | Index Only Scan(214) |
| `INCLUDE (amount)` | VACUUM 후 1% UPDATE | 3.50~7.20ms | 3,178 | Bitmap Heap Scan |

`VACUUM`을 마친 커버링 인덱스는 버퍼를 3,145에서 24로, 시간을 약 8분의 1로 줄였습니다. 하지만 `VACUUM` 전에는 커버링 인덱스가 있어도 플래너가 아예 Index Only Scan을 고르지 않았습니다. 0.1%만 바뀌어도 테이블 방문(Heap Fetches)이 214번 생겼고, 1%가 바뀌자 플래너는 다시 일반 스캔으로 돌아갔습니다.

1%가 바뀐 시점의 통계(`pg_class.relallvisible`)를 보면 테이블 7,347페이지 중 "모두 보임" 표시가 남은 페이지는 3,310개였습니다. 한 페이지에 약 55행이 들어 있으니, 고르게 흩어진 1%만 바꿔도 페이지의 절반 이상이 표시를 잃습니다. 공식 문서도 Index Only Scan은 테이블 페이지의 상당 부분이 all-visible일 때만 이득이라고 적고 있습니다. **커버링 인덱스는 잘 바뀌지 않는 테이블, 또는 VACUUM이 자주 도는 테이블에서 효과가 납니다.**

## 7. 커버링 인덱스의 대가: HOT 업데이트가 사라진다

PostgreSQL에는 HOT(Heap-Only Tuple) 업데이트라는 최적화가 있습니다. 공식 문서에 따르면 업데이트가 테이블의 어떤 인덱스가 참조하는 열도 바꾸지 않고(BRIN 같은 요약 인덱스는 예외), 같은 페이지에 새 행을 넣을 공간이 있으면, 인덱스를 건드리지 않고 테이블 안에서만 새 버전을 만듭니다.

`INCLUDE (amount)`를 넣으면 `amount`도 "인덱스가 참조하는 열"이 됩니다. 이를 확인하려고 10만 행 테이블(`fillfactor = 90`)을 두 벌 만들고, 인덱스 구성만 다르게 한 뒤 1만 행의 `amount`를 바꿨습니다. 3회 모두 같은 결과였습니다.

```sql
UPDATE t SET amount = amount + 1 WHERE id % 10 = 0;   -- 1만 행
SELECT n_tup_upd, n_tup_hot_upd FROM pg_stat_user_tables WHERE relname = 't';
```

| 인덱스 | 갱신 행 / HOT 행 | 인덱스 전체 크기(기본 키 포함) | UPDATE 시간 |
|---|---|---|---|
| `(shop_id, created_at)` | 10,000 / 10,000 | 5,312kB → 5,312kB | 110~129ms |
| `(shop_id, created_at) INCLUDE (amount)` | 10,000 / 0 | 6,192kB → 7,344kB | 185~246ms |

`amount`가 인덱스에 없을 때는 1만 건 모두 HOT로 처리되어 인덱스 크기가 그대로였습니다. `INCLUDE (amount)`를 넣자 HOT가 0건이 되었고, 기본 키를 포함한 모든 인덱스에 새 항목이 들어가 인덱스가 1MB 넘게 커졌습니다. UPDATE 시간은 `docker exec`로 psql을 부르는 시간까지 포함한 값이라 참고만 하세요. 자주 바뀌는 열을 `INCLUDE`에 넣으면 쓰기 비용이 늘고, 앞 절에서 본 가시성 맵 문제까지 겹쳐 읽기 이득도 줄어듭니다.

크기도 비용입니다. 이 예제의 인덱스 크기는 다음과 같았습니다.

| 인덱스 | 크기 |
|---|---|
| `(shop_id)` | 2,768kB |
| `(created_at)` | 8,792kB |
| `(shop_id, created_at)` | 12MB |
| `(shop_id, created_at) INCLUDE (amount)` | 15MB |
| `(shop_id, created_at, status)`, `(shop_id, status, created_at)` | 각 16MB |

`(shop_id)`가 유독 작은 것은 같은 값이 반복되는 항목을 묶어 저장하는 B-tree 중복 제거(deduplication) 덕분으로 보입니다. 공식 문서에 따르면 비키 열이 있는 인덱스에는 이 중복 제거가 아예 쓰이지 않습니다. 문서는 비키 열, 특히 넓은 열을 넣는 데 보수적이어야 하며 인덱스가 커지면 검색이 느려질 수 있다고 경고합니다.

## 8. 주의할 점과 한계

- **인덱스가 쓰인다는 것과 효율적으로 쓰인다는 것은 다릅니다.** `Index Scan`이 보여도 `Buffers`가 결과 행 수에 비해 크면 순서를 의심하세요. 시간은 캐시 상태로 흔들리지만 버퍼 수는 이 실험에서 3회 내내 거의 같았습니다.
- **열을 많이 넣는다고 좋아지지 않습니다.** 공식 문서는 복합 인덱스를 아껴 쓰라고 하고, 열이 세 개를 넘는 인덱스는 테이블 사용 패턴이 아주 정형화된 경우가 아니면 도움이 되기 어렵다고 적고 있습니다. 최대 열 수는 `INCLUDE` 열을 포함해 32개입니다.
- **인덱스 하나로 모든 쿼리를 받을 수는 없습니다.** `(shop_id, created_at)`은 날짜만으로 찾는 쿼리를 돕지 못했습니다. 쿼리 패턴별로 필요한 인덱스를 정하되, 앞 열이 같은 인덱스가 여럿이면 하나로 합칠 수 있는지 먼저 봅니다. `(a)`와 `(a, b)`가 같이 있다면 대개 `(a, b)`가 `(a)` 조회도 처리합니다.
- **Index Only Scan은 VACUUM 상태에 달려 있습니다.** autovacuum을 끈 테이블로 극단적인 상황을 만들었습니다. 실제 서비스에서는 autovacuum 주기와 쓰기 양에 따라 Heap Fetches가 오르내리니, 커버링 인덱스를 넣었다면 `EXPLAIN (ANALYZE)`의 `Heap Fetches`를 주기적으로 확인하세요.
- **이 글의 데이터는 작습니다.** 테이블과 인덱스가 거의 메모리에 올라가는 크기이고 동시 쓰기도 없습니다. 실험 중 VM 메모리 부족으로 몇몇 시간이 크게 튀었습니다(예: 501ms). 숫자보다 플랜과 버퍼의 차이를 보세요.
- **운영 테이블에 인덱스를 만들 때는** `CREATE INDEX CONCURRENTLY`를 쓰고, 기존 인덱스를 바꿀 때는 새 인덱스를 먼저 만들고 확인한 뒤 옛 인덱스를 지웁니다. 락 문제는 [무중단 스키마 변경 글]({{ site.baseurl }}/2026/12/03/zero-downtime-schema-migration-expand-contract/)에서 다뤘습니다.

## 9. 어떤 순서로 만들까

| 쿼리 모양 | 추천 인덱스 | 이유 |
|---|---|---|
| `a = ? AND b BETWEEN ...` | `(a, b)` | 등호 열이 앞이어야 범위 조건까지 구간을 좁힌다 |
| `a = ? ORDER BY b DESC LIMIT n` | `(a, b)` | 정렬 없이 n건만 읽고 멈춘다 |
| `a = ? AND c = ? ORDER BY b LIMIT n` | `(a, c, b)` | 등호 열들 → 정렬 열 |
| `b`만으로 찾는 쿼리도 있음 | `(b)`를 따로 | 앞 열 조건이 없으면 인덱스 전체를 읽는다(PG 17 기준) |
| 위 조회에 `x` 값만 더 필요하고 `x`가 거의 안 바뀜 | `(a, b) INCLUDE (x)` | Index Only Scan으로 테이블 방문을 없앤다 |
| `x`가 자주 바뀜 | `INCLUDE` 하지 않음 | HOT 업데이트가 사라지고 가시성 맵도 자주 깨진다 |

새 인덱스를 만들었다면 [슬로우 쿼리 글]({{ site.baseurl }}/2026/12/12/slow-query-explain-analyze-index/)에서 정리한 대로 같은 쿼리를 `EXPLAIN (ANALYZE, BUFFERS)`로 다시 돌려 `Buffers`, `Rows Removed by Filter`, `Heap Fetches`가 줄었는지 확인합니다.

## 마무리

- 복합 인덱스는 **앞 열부터 정렬**됩니다. 등호 조건 열을 앞에, 범위 조건 열을 뒤에 둡니다. 예제에서 순서만 바꿔도 인덱스 읽기가 12 대 802 버퍼로 벌어졌습니다.
- **범위 조건 오른쪽 열**은 인덱스 안에서 확인만 될 뿐 읽는 구간을 줄이지 못합니다. `Index Cond`에 보인다고 안심하지 말고 `Buffers`를 봅니다.
- 앞 열 조건이 없는 쿼리는 PostgreSQL 17에서 복합 인덱스를 효율적으로 쓰지 못했습니다(인덱스 전체 1,560 버퍼, `(created_at)` 인덱스는 28~52). 18에는 스킵 스캔이 들어갔습니다.
- `ORDER BY ... LIMIT`은 **등호 열들 → 정렬 열** 순서로 만들면 정렬 없이 필요한 행만 읽습니다(예제에서 3,145 → 19~23 버퍼).
- 커버링 인덱스(`INCLUDE`)는 VACUUM이 잘 된 테이블에서 버퍼를 3,145에서 24로 줄였지만, 1%만 바뀌어도 효과가 사라졌습니다. 자주 바뀌는 열을 넣으면 **HOT 업데이트가 0건**이 됩니다.

## 참고 자료

- PostgreSQL Global Development Group, [11.3. Multicolumn Indexes](https://www.postgresql.org/docs/17/indexes-multicolumn.html)
- PostgreSQL Global Development Group, [11.4. Indexes and ORDER BY](https://www.postgresql.org/docs/17/indexes-ordering.html)
- PostgreSQL Global Development Group, [11.9. Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/17/indexes-index-only-scans.html)
- PostgreSQL Global Development Group, [CREATE INDEX](https://www.postgresql.org/docs/17/sql-createindex.html)
- PostgreSQL Global Development Group, [65.7. Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/17/storage-hot.html)
- PostgreSQL Global Development Group, [24.1. Routine Vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- PostgreSQL Global Development Group, [E.7. Release 18](https://www.postgresql.org/docs/release/18.0/), 2025-09-25
