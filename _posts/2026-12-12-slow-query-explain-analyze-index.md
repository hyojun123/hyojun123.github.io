---
layout: post
title: '슬로우 쿼리 고치는 순서: pg_stat_statements로 찾고 EXPLAIN ANALYZE로 읽고 인덱스를 추가할지 판단하기'
author : 효준
date: 2026-12-12 01:00
tags: [backend]
image: /files/covers/observatory.jpg
---

## 느린 쿼리는 많은데 어디부터 손대야 할까

API 응답이 느려졌다는 알림을 받고 DB를 열어 보면, 느려 보이는 쿼리가 한두 개가 아닙니다. 그중 하나를 골라 인덱스를 걸었는데 응답 시간은 그대로이거나, 인덱스를 걸어도 PostgreSQL이 쓰지 않는 일도 흔합니다. 반대로 별생각 없이 걸어 둔 인덱스가 쓰기를 느리게 만들기도 합니다.

슬로우 쿼리를 고치는 일은 감으로 하면 오래 걸립니다. **어떤 쿼리가 DB 시간을 가장 많이 쓰는지 찾고, 실행 계획에서 원인을 읽고, 인덱스가 답인지 판단한 뒤, 같은 조건으로 다시 재는** 순서를 정해 두면 훨씬 빨라집니다.

이 글은 PostgreSQL 17에서 이 순서를 그대로 따라가 봅니다. `pg_stat_statements`로 범인을 찾고, `EXPLAIN (ANALYZE, BUFFERS)`에서 어디를 봐야 하는지 짚은 뒤, 인덱스가 효과 있는 경우와 없는 경우, 통계가 낡아 플랜이 틀어지는 경우를 직접 재현합니다.

<!--more-->

실험은 노트북(Apple M4 Pro)의 Docker에서 `public.ecr.aws/supabase/postgres:17.11.0.018` 이미지(PostgreSQL 17.11)를 띄워 진행했습니다. 가짜 주문 데이터 100만 건(테이블 142MB)을 만들었고, 설정은 `shared_buffers` 128MB, `work_mem` 4MB입니다. 실험 당시 Docker VM 메모리가 부족해 병렬 쿼리 중 서버 프로세스가 강제 종료되는 일이 있어서, **병렬 쿼리(`max_parallel_workers_per_gather = 0`)와 JIT를 끄고** 측정했습니다. 시간은 `EXPLAIN ANALYZE`가 보고한 서버 실행 시간이며, **모두 예제 환경의 결과이고 실제 서비스의 수치가 아닙니다.**

## 1. 전체 순서

순서는 네 단계입니다. 먼저 쿼리별 누적 실행 시간으로 고칠 대상을 고릅니다. 다음으로 그 쿼리의 실행 계획을 실제로 돌려 보며 읽습니다. 그다음 원인이 인덱스 부족인지, 쿼리 모양인지, 통계인지 판단합니다. 마지막으로 고친 뒤 같은 쿼리로 다시 재고, 다음 대상으로 넘어갑니다.

<img src="{{ site.baseurl }}/files/slow-query-explain-analyze-index/slow-query-steps.svg" alt="슬로우 쿼리를 고치는 네 단계 흐름도. ① 찾기(pg_stat_statements를 total_exec_time 순으로 정렬, auto_explain, log_min_duration_statement) → ② 읽기(EXPLAIN ANALYZE BUFFERS에서 Rows Removed by Filter, 예상 행과 실제 행, loops, Buffers 확인) → ③ 판단(행을 많이 걸러 내면 인덱스, 열을 함수로 감쌌으면 쿼리 바꿔 쓰기, 예상이 크게 틀렸으면 ANALYZE) → ④ 적용·재측정(CREATE INDEX CONCURRENTLY, 같은 쿼리로 다시 EXPLAIN ANALYZE, 쓰기 비용·크기 확인). 마지막 단계에서 첫 단계로 돌아가는 점선 화살표가 있다." style="max-width:100%;height:auto;">

예제 테이블은 이렇습니다. `user_id`는 10만 명에게 흩어져 있고, `status`는 `paid` 95%, `shipped` 4.5%, `refunded` 0.5%입니다. 처음에는 기본 키와 `created_at` 인덱스만 있습니다.

```sql
CREATE TABLE orders (
  id         bigserial PRIMARY KEY,
  user_id    int         NOT NULL,
  status     text        NOT NULL,
  amount     int         NOT NULL,
  created_at timestamptz NOT NULL,
  memo       text        NOT NULL
);
CREATE INDEX orders_created_at_idx ON orders (created_at);
```

## 2. 찾기: 가장 느린 쿼리가 아니라 시간을 가장 많이 쓰는 쿼리

`pg_stat_statements`는 서버에서 실행된 SQL의 계획·실행 통계를 모으는 확장입니다. 추가 공유 메모리가 필요해서 `postgresql.conf`의 `shared_preload_libraries`에 넣어야 쓸 수 있습니다. 상수는 `$1` 같은 기호로 바뀌어 저장되므로, 값만 다른 같은 모양의 쿼리가 한 줄로 묶입니다.

네 가지 쿼리를 섞어 흘린 뒤 누적 실행 시간(`total_exec_time`) 순으로 정렬했습니다. 기본 키 조회 2,000번, 사용자별 최근 주문 30번, 날짜별 주문 수 10번, 환불 주문 목록 20번입니다.

```sql
SELECT calls,
       round(total_exec_time::numeric, 1) AS total_ms,
       round(mean_exec_time::numeric, 2)  AS mean_ms,
       rows,
       shared_blks_hit + shared_blks_read AS blks,
       query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

| calls | total_ms | mean_ms | rows | blks | 쿼리 |
|---|---|---|---|---|---|
| 30 | 1,733.8 | 57.79 | 299 | 545,463 | `... WHERE user_id = $1 ORDER BY created_at DESC LIMIT $2` |
| 10 | 462.5 | 46.25 | 10 | 27,360 | `SELECT count(*) ... WHERE created_at::date = $1` |
| 20 | 12.1 | 0.61 | 1,000 | 4,720 | `... WHERE status = $1 ORDER BY id DESC LIMIT $2` |
| 2,000 | 5.3 | 0.00 | 2,000 | 8,003 | `... WHERE id = $1` |

정렬 기준을 `mean_exec_time`이 아니라 `total_exec_time`으로 잡는 이유가 여기 있습니다. 한 번에 1초 걸리지만 하루 한 번 도는 관리자 쿼리보다, 한 번에 50ms지만 초당 수백 번 도는 쿼리가 DB를 더 많이 잡아먹습니다. 이 예제에서는 `user_id` 조회가 시간의 대부분을 썼고, 30번 실행에 54만 블록을 읽었습니다. 한 번에 10행을 돌려주려고 1만 8천 블록을 읽은 셈입니다.

`rows ÷ calls`와 `blks ÷ calls`를 같이 보면 비효율이 바로 드러납니다. 돌려주는 행에 비해 읽는 블록이 수천 배라면 거의 확실히 조건에 맞는 행을 찾으려고 테이블을 훑고 있습니다. 통계를 새로 모으려면 `pg_stat_statements_reset()`을 부르면 됩니다. 배포나 인덱스 추가 직후에 초기화해 두면 전후 비교가 쉬워집니다.

### 실행 계획까지 남기려면 auto_explain

`pg_stat_statements`는 "무엇이" 느린지는 알려 주지만 "왜" 느린지는 알려 주지 않습니다. 운영 DB에서 느렸던 순간의 실행 계획이 필요하면 `auto_explain`을 씁니다. 이 확장은 일정 시간보다 오래 걸린 문장의 실행 계획을 로그에 자동으로 남깁니다.

```sql
SET auto_explain.log_min_duration = '30ms';
SET auto_explain.log_analyze = on;
SET auto_explain.log_buffers = on;
```

이렇게 설정한 세션에서 날짜 쿼리(약 60ms)와 범위 쿼리(1ms 미만)를 하나씩 돌리자, 서버 로그에는 날짜 쿼리의 계획만 남았습니다.

```text
LOG:  duration: 62.465 ms  plan:
  Query Text: SELECT count(*) FROM orders WHERE created_at::date = '2026-03-02';
  Aggregate  (cost=30992.92..30992.93 rows=1 width=8) (actual time=62.412..62.414 rows=1 loops=1)
    Buffers: shared hit=1 read=2735
    ->  Index Only Scan using orders_created_at_idx on orders  (... rows=5000 ...) (actual ... rows=2880 loops=1)
          Filter: ((created_at)::date = '2026-03-02'::date)
          Rows Removed by Filter: 997120
```

주의할 점이 있습니다. 공식 문서는 `auto_explain.log_analyze`를 켜면 로그로 남을 만큼 오래 걸리지 않는 문장까지 **모든 문장에서 노드별 시간을 재기 때문에** 성능에 매우 나쁜 영향을 줄 수 있다고 경고합니다. 운영에서는 `log_analyze` 없이 계획만 남기거나, `auto_explain.log_timing`을 끄는 쪽으로 시작하세요. 실행 계획 없이 느린 문장과 소요 시간만 남기는 서버 설정 `log_min_duration_statement`도 있습니다. 기본값은 -1(끔)이고, 0이면 모든 문장을 기록합니다. AWS의 RDS for PostgreSQL 문서도 이 파라미터를 최적화되지 않은 쿼리를 찾는 데 도움이 되는 설정으로 소개합니다.

## 3. 읽기: EXPLAIN ANALYZE에서 볼 네 곳

범인 쿼리를 `EXPLAIN (ANALYZE, BUFFERS)`로 돌려 봤습니다. `ANALYZE`를 붙이면 PostgreSQL은 쿼리를 **실제로 실행하고** 실제 행 수와 시간을 보여 줍니다. 그래서 `UPDATE`나 `DELETE`를 분석할 때는 `BEGIN`으로 감싸고 끝에 `ROLLBACK`해야 합니다. 공식 문서도 같은 방법을 안내합니다. PostgreSQL 위키의 슬로우 쿼리 질문 안내도 `EXPLAIN`만이 아니라 `EXPLAIN (ANALYZE, BUFFERS)` 결과를 함께 보라고 요구합니다.

```text
Limit  (cost=30682.19..30682.22 rows=11 width=25) (actual time=67.610..67.612 rows=9 loops=1)
  Buffers: shared hit=1000 read=17185
  ->  Sort  (cost=30682.19..30682.22 rows=11 width=25) (actual time=67.609..67.610 rows=9 loops=1)
        Sort Key: created_at DESC
        Sort Method: quicksort  Memory: 25kB
        ->  Seq Scan on orders  (cost=0.00..30682.00 rows=11 width=25) (actual time=2.776..67.559 rows=9 loops=1)
              Filter: (user_id = 408)
              Rows Removed by Filter: 999991
              Buffers: shared hit=997 read=17185
Planning Time: 0.287 ms
Execution Time: 67.658 ms
```

긴 출력에서 먼저 볼 곳은 네 군데입니다.

| 볼 곳 | 이 예제에서 | 뜻 |
|---|---|---|
| 맨 아래 스캔 노드 | `Seq Scan on orders` | 테이블 전체를 처음부터 끝까지 읽었다 |
| `Rows Removed by Filter` | 999,991 | 9행을 찾으려고 거의 100만 행을 읽고 버렸다 |
| `rows=11` vs `actual ... rows=9` | 예상 11, 실제 9 | 플래너의 예상은 정확했다. 통계 문제가 아니다 |
| `Buffers` | 약 1만 8천 블록 | 8KB 블록 기준 140MB 남짓, 테이블 전체 크기와 같다 |

`cost`는 시간이 아닙니다. 공식 문서는 비용이 플래너 비용 파라미터로 정해지는 임의 단위이고, 관례상 순차 페이지 하나를 읽는 비용(`seq_page_cost`)을 1.0으로 둔다고 설명합니다. 같은 쿼리의 플랜끼리 비교할 때만 의미가 있으니, 실제 판단은 `actual time`과 `Buffers`로 합니다.

`BUFFERS`의 `hit`는 이미 캐시(shared buffers)에 있어서 디스크 읽기를 피한 블록이고, `read`는 캐시에 없어 읽어 온 블록입니다. 시간은 캐시 상태에 따라 크게 흔들리지만, 블록 수는 같은 데이터와 같은 플랜이면 거의 그대로입니다. 그래서 전후 비교에는 시간보다 블록 수가 더 믿을 만합니다. 이 점은 뒤의 실험에서 직접 확인하게 됩니다.

### loops를 곱해서 읽어야 하는 노드

중첩 루프 안쪽 노드는 여러 번 실행됩니다. 공식 문서에 따르면 `loops`는 그 노드가 실행된 횟수이고, `actual time`과 `rows`는 **한 번 실행당 평균**입니다. 즉 `rows=1 loops=150000`은 1행이 아니라 15만 행입니다. 이 함정은 6장의 통계 실험에서 실제로 나옵니다.

## 4. 판단 1: 조건이 행을 많이 걸러 내면 인덱스

`user_id = 408`은 100만 행 중 9행만 남기는 조건입니다. 남기는 비율이 작을수록(선택도가 높을수록) 인덱스 효과가 큽니다. 운영 중인 테이블이라면 `CONCURRENTLY`로 만듭니다.

```sql
CREATE INDEX CONCURRENTLY orders_user_id_idx ON orders (user_id);
```

일반 `CREATE INDEX`는 끝날 때까지 테이블의 쓰기를 막습니다(읽기는 막지 않습니다). `CONCURRENTLY`는 쓰기를 막지 않는 대신 테이블을 두 번 훑어 더 오래 걸리고, 트랜잭션 블록 안에서는 쓸 수 없습니다. 중간에 실패하면 "invalid" 인덱스가 남는데, 조회에는 쓰이지 않으면서 쓰기 부담은 계속 생기니 지우고 다시 만들어야 합니다.

같은 쿼리를 인덱스 전후로 5번씩, 묶음 4번 측정했습니다.

| 경우 | 실행 시간 | 버퍼 | 플랜 |
|---|---|---|---|
| 인덱스 없음 | 56.5~71.0ms | 18,185 | Seq Scan → Sort |
| `(user_id)` 인덱스 추가 | 0.09~0.19ms | 15 | Bitmap Index Scan → Bitmap Heap Scan → Sort |

인덱스 생성은 100만 행에 0.4~0.6초 걸렸고 크기는 9,088kB였습니다. 첫 묶음에서는 인덱스를 만든 직후 한 번이 88ms까지 튀었는데, 이후 묶음에서는 다시 나오지 않았습니다. 막 만든 인덱스와 테이블 블록을 처음 읽는 비용으로 보입니다. 이런 튐이 있으니 고친 뒤에는 한 번만 재고 판단하지 말고 여러 번 재야 합니다.

`ORDER BY created_at DESC LIMIT 20`까지 인덱스 하나로 해결하려면 `(user_id, created_at)` 같은 복합 인덱스를 생각할 수 있습니다. 이 예제는 사용자당 주문이 10건 안팎이라 정렬 비용이 25kB 메모리로 끝났습니다. 사용자당 행이 수천 건이라면 이야기가 달라집니다. 정렬·조건 열의 순서는 [OFFSET과 키셋 페이지네이션 글]({{ site.baseurl }}/2026/12/01/offset-keyset-pagination/)에서도 다뤘습니다.

## 5. 판단 2: 열을 함수로 감싸면 인덱스가 있어도 못 쓴다

두 번째 쿼리는 `created_at`에 인덱스가 있는데도 느렸습니다. 조건이 `created_at::date = '2026-03-02'`처럼 **열을 변환한 값**을 비교하기 때문입니다. 인덱스에는 `created_at` 원래 값이 정렬돼 있으니, 변환한 값으로는 위치를 찾아 들어갈 수 없습니다. 플랜을 보면 인덱스 전체(2,736블록)를 처음부터 끝까지 읽으며 997,120행을 필터로 버렸습니다.

해결은 열을 그대로 두고 상수 쪽을 범위로 바꾸는 것입니다.

```sql
-- 전: 열을 변환해서 비교
SELECT count(*) FROM orders WHERE created_at::date = '2026-03-02';

-- 후: 열은 그대로, 범위로 비교
SELECT count(*) FROM orders
WHERE created_at >= '2026-03-02' AND created_at < '2026-03-03';
```

| 경우 | 실행 시간 | 버퍼 | 예상/실제 행 | 필터로 버린 행 |
|---|---|---|---|---|
| `created_at::date = 날짜` | 47.4~53.7ms | 2,736 | 5,000 / 2,880 | 997,120 |
| 범위로 바꿔 씀 | 0.26~0.35ms | 11 | 2,639~2,921 / 2,880 | 0 |

두 쿼리의 결과는 2,880으로 같았습니다. 예상 행 수도 눈여겨볼 만합니다. 변환한 식에 대해서는 통계가 없어 플래너가 5,000행이라는 어림값을 썼고, 범위 조건에서는 실제에 가까운 값을 냈습니다. 함수로 감싼 조건은 인덱스뿐 아니라 행 수 예상도 망가뜨려, 조인이 섞인 쿼리에서는 플랜 전체를 틀어지게 할 수 있습니다.

`lower(email)`처럼 바꿔 쓰기 어려운 경우에는 식 인덱스(expression index)를 만들 수 있습니다. 공식 문서는 `CREATE INDEX ... ON test1 (lower(col1))` 예를 들면서, 식 인덱스는 행을 넣거나 고칠 때마다 식을 계산해야 해서 유지 비용이 비교적 크다고 덧붙입니다. 또 인덱스 정의에 쓰는 함수는 결과가 인자에만 달린 immutable이어야 합니다. 실제로 `ON orders ((created_at::date))`로 만들려고 하자 `functions in index expression must be marked IMMUTABLE` 오류가 났습니다. 날짜 경계를 어느 시간대 기준으로 자를지는 범위 쿼리에서 명시적으로 정하는 편이 안전합니다(이 예제 세션의 `TimeZone`은 UTC였습니다).

## 6. 판단 3: 인덱스가 오히려 손해인 조건

그러면 조건 열마다 인덱스를 걸면 될까요? `status`에 인덱스를 만들고, 값별로 `sum(amount)`를 구하는 쿼리를 세 가지 방식으로 실행했습니다. 플래너가 고른 플랜, 시퀀셜 스캔을 막은 플랜(`enable_seqscan = off`), 인덱스를 막은 플랜입니다.

| 조건(행 비율) | 방식 | 실행 시간 | 버퍼 | 플랜 |
|---|---|---|---|---|
| `refunded` (0.5%) | 플래너 선택 | 7.24~7.53ms | 5,007 | Index Scan |
| `refunded` (0.5%) | 인덱스 금지 | 42.60~46.75ms | 18,182 | Seq Scan |
| `shipped` (4.5%) | 플래너 선택 | 56.87~87.36ms | 18,222 | Index Scan |
| `shipped` (4.5%) | 인덱스 금지 | 41.95~45.48ms | 18,182 | Seq Scan |
| `paid` (95%) | 플래너 선택 | 90.63~94.70ms | 18,182 | Seq Scan |
| `paid` (95%) | 시퀀셜 스캔 금지 | 526.44~628.06ms | 18,984 | Bitmap Index → Bitmap Heap |

표는 세 번 반복 중 Docker VM 상태가 가장 안정적이었던 회차의 값입니다. 다른 두 회차는 VM 메모리가 바닥나 스왑이 일어나면서 같은 쿼리가 몇 배씩 느려지기도 했습니다. 그래도 **세 번 모두 플랜과 버퍼 수는 같았고**, `refunded`와 `paid`의 유불리도 같았습니다.

결과를 정리하면 이렇습니다. 0.5%만 남기는 `refunded`에는 인덱스가 확실히 이득입니다. 95%가 해당하는 `paid`에서는 플래너가 인덱스를 무시하고 테이블을 통째로 읽었고, 억지로 인덱스를 쓰게 하자 5배 이상 느려졌습니다. 어차피 거의 모든 블록을 읽어야 하니 인덱스를 거치는 일만 늘어난 것입니다.

가장 애매한 쪽은 4.5%인 `shipped`였습니다. 플래너는 인덱스를 골랐지만 버퍼는 18,222로 테이블 전체(18,182)와 거의 같았습니다. 이 예제는 `shipped` 행이 20행마다 하나씩 고르게 섞여 있어서, 한 블록(약 55행)마다 2~3개씩 들어 있기 때문입니다. 비율은 낮아도 **결국 모든 블록을 읽게 되는 분포**입니다. 어느 쪽이 빠른지는 회차마다 달랐습니다. 첫 회차는 인덱스가, 나머지 두 회차는 시퀀셜 스캔이 빨랐습니다. 행 비율만이 아니라 그 행들이 몇 개의 블록에 흩어져 있는지도 결과를 좌우한다는 뜻입니다.

### 드문 값만 찾는다면 부분 인덱스

`status`로 찾는 일이 사실상 `refunded`뿐이라면 부분 인덱스(partial index)가 맞습니다. 공식 문서는 부분 인덱스를 쓰는 주된 이유로 흔한 값을 인덱스에 넣지 않는 것을 꼽습니다. 흔한 값을 찾는 쿼리는 어차피 인덱스를 쓰지 않으니 그 행을 인덱스에 둘 이유가 없다는 설명입니다.

```sql
CREATE INDEX orders_refunded_idx ON orders (id) WHERE status = 'refunded';
```

크기는 `status` 전체 인덱스 6,792kB에 비해 128kB였습니다. 안정적인 회차에서 `refunded` 집계는 7.18~7.99ms로 전체 인덱스를 쓸 때와 비슷했습니다. 다만 쿼리 조건이 인덱스의 `WHERE`와 맞아야 쓰이므로, 애플리케이션이 실제로 보내는 쿼리 모양 그대로 `EXPLAIN`해서 확인하세요.

## 7. 판단 4: 예상 행 수가 크게 틀리면 인덱스보다 ANALYZE

인덱스도 있고 쿼리 모양도 멀쩡한데 느린 경우가 있습니다. 플래너가 가진 통계가 실제 데이터와 달라서 잘못된 플랜을 고른 경우입니다. 이 상황을 만들려고 `jobs` 테이블 30만 행 중 `pending`을 3행만 두고 통계를 모은 뒤, 절반(15만 행)을 `pending`으로 바꿨습니다. 자동 ANALYZE가 끼어들지 않도록 이 테이블만 autovacuum을 껐습니다.

```sql
SELECT count(*), max(a.name)
FROM jobs j JOIN accounts a ON a.id = j.account_id
WHERE j.state = 'pending';
```

ANALYZE 전 플랜의 핵심 부분입니다.

```text
Nested Loop  (cost=0.71..133.34 rows=13 width=10) (actual time=0.024..119.709 rows=150000 loops=1)
  Buffers: shared hit=451080
  ->  Index Scan using jobs_state_idx on jobs j  (cost=0.42..8.69 rows=15 width=4) (actual ... rows=150000 loops=1)
  ->  Index Scan using accounts_pkey on accounts a  (cost=0.29..8.31 rows=1 width=14) (actual time=0.001..0.001 rows=1 loops=150000)
        Buffers: shared hit=450000
```

플래너는 `pending`이 15행이라고 예상했지만 실제로는 15만 행이었습니다. 1만 배 차이입니다. 15행이면 `accounts`를 기본 키로 15번 찾는 중첩 루프가 가장 싸지만, 실제로는 `loops=150000`, 즉 15만 번 찾았습니다. 안쪽 노드의 `rows=1`만 보고 넘어가면 이 문제를 놓칩니다.

| 경우 | 실행 시간 | 버퍼 | 플랜 |
|---|---|---|---|
| ANALYZE 전(옛 통계) | 125.27~132.31ms | 451,080 | Nested Loop + 기본 키 조회 15만 번 |
| `ANALYZE jobs` 후 | 47.44~60.34ms | 1,621 | Hash Join |

표는 세 번 중 두 번의 범위입니다. 나머지 한 번은 VM이 느려져 두 경우 모두 2~5배 늘었지만(238~321ms, 181~325ms) 플랜과 버퍼 수는 같았습니다. `ANALYZE` 한 줄로 버퍼가 280분의 1로 줄었습니다. 인덱스를 더 만드는 것으로는 해결되지 않는 문제입니다.

실제 서비스에서는 autovacuum이 테이블 변경량을 보고 ANALYZE를 자동으로 돌립니다. 공식 문서 기준으로 마지막 ANALYZE 이후 바뀐 행 수가 `autovacuum_analyze_threshold`(기본 50행) + `autovacuum_analyze_scale_factor`(기본 0.1, 테이블의 10%) × 행 수를 넘으면 실행됩니다. 큰 배치로 데이터를 한꺼번에 넣거나 바꾼 직후에는 이 자동 실행을 기다리지 말고 직접 `ANALYZE`를 돌리는 편이 안전합니다. 또 autovacuum은 파티션 테이블의 부모에는 ANALYZE를 하지 않으므로 직접 돌려야 합니다.

## 8. 적용 전에: 인덱스는 쓰기 비용을 늘린다

공식 문서는 인덱스가 데이터베이스 전체에 부담을 더하니 분별 있게 써야 한다고 적고 있습니다. 같은 10만 행을 보조 인덱스 개수만 바꾼 테이블에 `INSERT`해 봤습니다(기본 키는 모두 있음, 3번씩 측정).

| 보조 인덱스 수 | INSERT 10만 행 |
|---|---|
| 0 | 95~126ms |
| 1 | 173~226ms |
| 2 | 213~297ms |
| 4 | 314~414ms |

세 번 반복한 묶음 중 두 묶음의 범위입니다. 나머지 한 묶음은 VM 상태 탓에 인덱스 0개가 595~822ms로 가장 느리게 나오는 등 순서가 뒤섞여 표에서 뺐습니다. 이 예제에서는 보조 인덱스 4개가 붙자 같은 INSERT가 3배 남짓 느려졌습니다. 쓰기가 많은 테이블이라면 새 인덱스를 만들기 전에 이 비용을 감수할 만큼 읽기 이득이 큰지 따져 봐야 합니다.

인덱스 추가는 스키마 변경이므로 큰 테이블에서는 [무중단 스키마 변경 글]({{ site.baseurl }}/2026/12/03/zero-downtime-schema-migration-expand-contract/)에서 다룬 락 대기 문제도 함께 고려해야 합니다.

## 9. 주의할 점과 한계

- **`EXPLAIN ANALYZE`는 쿼리를 실제로 실행합니다.** 쓰기 쿼리는 `BEGIN ... ROLLBACK`으로 감싸고, 운영 DB에서 몇 분씩 도는 쿼리를 그대로 돌리지 마세요.
- **시간 측정 자체에도 비용이 있습니다.** 공식 문서는 노드별 시간 측정 오버헤드가 시스템에 따라 클 수 있다고 경고합니다. 노드별 시간이 필요 없으면 `EXPLAIN (ANALYZE, TIMING OFF)`로 행 수만 볼 수 있습니다.
- **캐시 상태가 결과를 바꿉니다.** 첫 실행은 `read`가 많고 이후 실행은 `hit`가 많습니다. 예열 후 여러 번 재고, 시간과 버퍼 수를 함께 비교하세요.
- **`enable_seqscan = off` 같은 설정은 진단용입니다.** 공식 문서도 시퀀셜 스캔을 완전히 막을 수는 없고 다른 방법이 있으면 덜 쓰게 할 뿐이라고 설명합니다. 플랜을 강제하기보다 통계와 쿼리를 고치는 쪽이 오래갑니다.
- **이 글의 데이터는 작고 단순합니다.** 테이블과 인덱스가 거의 메모리에 들어가는 크기이고, 동시 접속이나 락 경합은 없습니다. 실제 서비스에서는 디스크 I/O, 동시 쓰기, [커넥션 풀 대기]({{ site.baseurl }}/2026/11/29/connection-pool-exhaustion/)가 더해집니다.
- **병렬 쿼리와 JIT를 끄고 쟀습니다.** 기본 설정이라면 큰 시퀀셜 스캔에 병렬 워커가 붙어 인덱스 없는 쪽 시간이 더 짧게 나올 수 있습니다. 숫자보다 플랜과 버퍼의 차이를 보세요.

## 10. 어떤 방법을 고를까

| 실행 계획에서 본 것 | 먼저 할 일 |
|---|---|
| `Seq Scan` + `Rows Removed by Filter`가 결과보다 훨씬 큼, 예상 행은 정확 | 조건 열에 인덱스 (`CREATE INDEX CONCURRENTLY`) |
| 인덱스가 있는데 `Filter`에 `(열)::type`이나 함수가 보임 | 열을 그대로 두도록 쿼리를 바꿔 씀, 어려우면 식 인덱스 |
| 조건이 대부분의 행에 해당함 | 인덱스 추가하지 않음, 조회 범위나 집계 방식을 바꿈 |
| 드문 값 하나만 자주 찾음 | 부분 인덱스 |
| 예상 행과 실제 행이 수십 배 이상 차이 | `ANALYZE`, autovacuum 설정 확인 |
| 안쪽 노드 `loops`가 매우 큼 | 바깥 노드의 행 수 예상부터 확인 |
| 같은 쿼리가 여러 번 반복 호출됨 | 쿼리 수 줄이기 ([N+1 쿼리 글]({{ site.baseurl }}/2026/11/30/n-plus-one-query/)) |

어떤 경우든 고친 뒤에는 같은 쿼리를 같은 조건으로 다시 `EXPLAIN (ANALYZE, BUFFERS)`하고, `pg_stat_statements`를 초기화한 뒤 다시 모아 실제로 누적 시간이 줄었는지 확인합니다. 응답 시간 분포에 어떤 영향이 있었는지는 [p99와 SLO 글]({{ site.baseurl }}/2026/12/08/latency-percentile-p99-slo/)에서 다룬 백분위로 보는 것이 좋습니다.

## 마무리

- 고칠 대상은 한 번 실행 시간이 아니라 **`pg_stat_statements`의 `total_exec_time`** 순으로 고릅니다. 돌려준 행에 비해 읽은 블록이 많은 쿼리가 1순위입니다.
- `EXPLAIN (ANALYZE, BUFFERS)`에서는 **스캔 종류, `Rows Removed by Filter`, 예상 행 대 실제 행, `loops`, `Buffers`** 를 먼저 봅니다.
- 행을 많이 걸러 내는 조건에는 인덱스가 효과적이었습니다(예제에서 버퍼 18,185 → 15). 대부분의 행이 해당하는 조건에는 인덱스가 오히려 손해였습니다.
- **열을 함수로 감싸면** 인덱스가 있어도 위치를 찾지 못합니다. 열을 그대로 두는 범위 조건으로 바꿉니다.
- **예상 행이 크게 틀리면** 인덱스가 아니라 `ANALYZE`가 답일 수 있습니다(예제에서 버퍼 451,080 → 1,621).
- 인덱스는 쓰기 비용을 늘립니다. 예제에서 보조 인덱스 4개는 INSERT를 3배 남짓 느리게 했습니다.

## 참고 자료

- PostgreSQL Global Development Group, [14.1. Using EXPLAIN](https://www.postgresql.org/docs/17/using-explain.html)
- PostgreSQL Global Development Group, [EXPLAIN](https://www.postgresql.org/docs/17/sql-explain.html)
- PostgreSQL Global Development Group, [F.30. pg_stat_statements — track statistics of SQL planning and execution](https://www.postgresql.org/docs/17/pgstatstatements.html)
- PostgreSQL Global Development Group, [F.3. auto_explain — log execution plans of slow queries](https://www.postgresql.org/docs/17/auto-explain.html)
- PostgreSQL Global Development Group, [19.8. Error Reporting and Logging](https://www.postgresql.org/docs/17/runtime-config-logging.html)
- PostgreSQL Global Development Group, [CREATE INDEX](https://www.postgresql.org/docs/17/sql-createindex.html)
- PostgreSQL Global Development Group, [Chapter 11. Indexes](https://www.postgresql.org/docs/17/indexes.html)
- PostgreSQL Global Development Group, [11.7. Indexes on Expressions](https://www.postgresql.org/docs/17/indexes-expressional.html)
- PostgreSQL Global Development Group, [11.8. Partial Indexes](https://www.postgresql.org/docs/17/indexes-partial.html)
- PostgreSQL Global Development Group, [ANALYZE](https://www.postgresql.org/docs/17/sql-analyze.html)
- PostgreSQL Global Development Group, [24.1. Routine Vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- PostgreSQL Global Development Group, [19.10. Automatic Vacuuming](https://www.postgresql.org/docs/17/runtime-config-autovacuum.html)
- PostgreSQL Global Development Group, [19.7. Query Planning](https://www.postgresql.org/docs/17/runtime-config-query.html)
- PostgreSQL wiki, [Slow Query Questions](https://wiki.postgresql.org/wiki/Slow_Query_Questions), 2023-04-07
- Amazon Web Services, [Turning on query logging for your RDS for PostgreSQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.Concepts.PostgreSQL.Query_Logging.html)
