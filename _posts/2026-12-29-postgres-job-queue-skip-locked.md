---
layout: post
title: 'PostgreSQL 작업 큐 만들기: SKIP LOCKED로 나눠 가져가고 죽은 작업자의 작업 되돌리기'
author : 효준
date: 2026-12-29 01:00
tags: [backend]
image: /files/covers/opensource.jpg
---

## 큐를 따로 두지 않고 테이블로 시작할 때

메일 발송, 썸네일 만들기, 정산 파일 생성처럼 요청과 떼어 처리할 일이 생기면 작업 큐가 필요합니다. 이미 PostgreSQL을 쓰고 있다면 `jobs` 테이블 하나로 시작할 수 있습니다. 관리할 시스템이 늘지 않고, 주문 저장과 작업 등록을 **한 트랜잭션**으로 묶을 수 있다는 장점이 있습니다.

그런데 작업자를 두 개 이상 띄우는 순간 문제가 생깁니다. 같은 작업을 둘이 함께 가져가거나, 서로 기다리느라 작업자를 늘려도 빨라지지 않습니다. 작업을 가져간 프로세스가 죽으면 그 작업은 누가 되돌릴지도 정해야 합니다.

이 글은 이 상황들을 PostgreSQL 17에서 차례로 재현하고, `FOR UPDATE SKIP LOCKED`와 임대 시간(lease)으로 고친 결과를 정리합니다.

<!--more-->

글의 숫자는 노트북에서 Docker로 띄운 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018` 이미지)과 Node.js 26으로 잰 **예제 결과이며, 실제 서비스의 수치가 아닙니다.** 작업 내용은 정해진 시간만큼 기다리는 가짜 작업이고, 표의 측정은 모두 3번씩 반복했습니다. 환경에 따라 값은 달라질 수 있습니다.

## 1. 왜 생기나: 고르기와 표시하기 사이의 틈

테이블을 큐로 쓸 때 가장 먼저 떠오르는 코드는 이렇습니다.

```sql
SELECT id FROM jobs WHERE status = 'queued' ORDER BY available_at, id LIMIT 1;
-- 작업을 실행한 뒤
UPDATE jobs SET status = 'done' WHERE id = 42;
```

작업자 A가 42번을 고른 뒤 `done`으로 바꾸기 전까지, 다른 작업자에게도 42번은 여전히 `queued`입니다. 모두가 "맨 앞의 한 건"을 찾으니 같은 행을 고를 수밖에 없습니다.

`SELECT ... FOR UPDATE`로 행을 잠그면 중복은 막을 수 있습니다. 하지만 이번에는 모두가 **맨 앞의 같은 행**을 잠그려고 줄을 섭니다. PostgreSQL 문서에 따르면 `FOR UPDATE`로 잠근 행은 그 트랜잭션이 끝날 때까지 다른 트랜잭션이 잠그거나 고치거나 지울 수 없습니다.

`SKIP LOCKED`는 바로 잠글 수 없는 행을 기다리지 않고 건너뜁니다. 문서는 이 옵션이 데이터를 일관되지 않게 보여 주므로 일반 용도에는 맞지 않지만, 여러 소비자가 큐 같은 테이블을 읽을 때 잠금 경쟁을 피하는 데 쓸 수 있다고 설명합니다. PostgreSQL 9.5에서 추가된 기능입니다.

## 2. 재현: 작업자 8개, 작업 800개

한 건에 10ms가 걸리는 작업 800개를 작업자 8개가 나눠 처리하게 했습니다. 가져가는 방법만 바꿨습니다.

| 가져가는 방법 | 전체 시간 | 실행 횟수 | 두 번 이상 실행된 작업 |
|---|---|---|---|
| 잠금 없이 `SELECT` | 10.3초 | 6,375~6,387회 | 800건 |
| `FOR UPDATE` | 10.1초 | 800회 | 0건 |
| `FOR UPDATE SKIP LOCKED`, 처리 끝까지 트랜잭션 유지 | 1.3초 | 800회 | 0건 |
| `SKIP LOCKED` + 임대, 짧은 트랜잭션 | 1.3~1.4초 | 800회 | 0건 |

잠금이 없으면 작업 800개가 **전부** 중복 실행됐습니다. 작업자 8개가 거의 같은 작업을 나란히 따라간 셈이라, 실행은 여덟 배 가까이 하고도 전체 시간은 줄지 않았습니다.

`FOR UPDATE`만 붙이면 결과는 정확하지만 한 번에 한 작업자만 일합니다. 800건이 한 줄로 처리되어 10초가 걸렸습니다. `SKIP LOCKED`를 붙인 뒤에야 작업자 8개가 100건씩 고르게 나눠 처리했습니다.

여기까지만 보면 세 번째와 네 번째는 차이가 없습니다. 차이는 작업자가 **죽거나 멈출 때** 드러납니다.

## 3. 방법 1: 처리가 끝날 때까지 트랜잭션을 잡고 있기

가장 단순한 방법은 잠금을 쥔 채로 작업하고, 끝나면 커밋하는 것입니다.

```sql
BEGIN;
SELECT id, payload FROM jobs
 WHERE status = 'queued'
 ORDER BY available_at, id
 LIMIT 1
   FOR UPDATE SKIP LOCKED;
-- 여기서 작업을 실행한다
UPDATE jobs SET status = 'done', finished_at = now() WHERE id = $1;
COMMIT;
```

작업자가 죽으면 연결이 끊기고, PostgreSQL이 트랜잭션을 되돌리면서 잠금도 풀립니다. 따로 복구 코드를 짤 필요가 없습니다. 실제로 작업 중인 프로세스를 `kill -9`로 끝내자, 26~34ms 만에 다른 작업자가 같은 작업을 다시 시작했습니다.

그런데 두 가지 상황에서는 결과가 달랐습니다.

**프로세스가 죽지 않고 멈췄을 때.** `SIGSTOP`으로 작업자를 얼리자 6초를 지켜보는 동안 아무도 그 작업을 가져가지 못했습니다. 연결이 살아 있으니 잠금도 그대로입니다. 서버 전원이 나가거나 네트워크가 끊겨 연결 종료가 DB에 전달되지 못할 때도 비슷하게 늦어질 수 있습니다.

**실행하면 프로세스가 죽는 작업이 있을 때.** 작업 20건 중 1번이 실행될 때마다 작업자를 죽게 하고, 죽으면 다시 띄웠습니다. 작업을 집을 때 `attempts`를 1 늘리도록 했는데도 11번 죽는 동안 값은 계속 0이었습니다. 횟수를 늘린 `UPDATE`까지 **함께 롤백**됐기 때문입니다. 새로 뜬 작업자는 매번 1번부터 집었고, 뒤에 있던 정상 작업 19건은 하나도 처리되지 않았습니다.

작업이 길면 트랜잭션도 그만큼 오래 열려 있습니다. 커넥션 하나를 내내 차지하고, [오래 열린 트랜잭션은 VACUUM이 죽은 행을 치우지 못하게 막습니다](/2026/12/28/long-transaction-blocks-vacuum/). 그래서 이 방법은 짧게 끝나는 DB 안의 작업에 어울립니다.

## 4. 방법 2: 임대 시간을 두고 바로 커밋하기

두 번째 방법은 "이 작업은 30초 동안 내 것"이라고 적고 **바로 커밋**하는 것입니다. 30초 안에 완료 보고가 없으면 다른 작업자가 다시 가져갑니다. Amazon SQS의 가시성 제한 시간(visibility timeout)도 비슷한 생각입니다. 받은 메시지를 일정 시간 숨겨 두고, 그 안에 지우지 않으면 다시 보이게 합니다.

### 테이블과 인덱스

```sql
CREATE TABLE jobs (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  payload      jsonb       NOT NULL,
  status       text        NOT NULL DEFAULT 'queued'
               CHECK (status IN ('queued', 'running', 'done', 'dead')),
  available_at timestamptz NOT NULL DEFAULT now(),  -- 이 시각부터 누구나 가져갈 수 있다
  attempts     int         NOT NULL DEFAULT 0,
  max_attempts int         NOT NULL DEFAULT 3,
  locked_by    text,
  result       text,
  finished_at  timestamptz
);

CREATE INDEX jobs_ready ON jobs (available_at, id)
 WHERE status IN ('queued', 'running');
```

`available_at` 하나가 세 가지 일을 합니다. 대기 중인 작업에는 예약 시각, 실행 중인 작업에는 임대가 끝나는 시각, 실패한 작업에는 다음 재시도 시각입니다. 덕분에 조회 조건이 하나로 모이고, 죽은 작업자를 찾아 되돌리는 별도 프로그램도 필요 없습니다.

<img src="{{ site.baseurl }}/files/postgres-job-queue-skip-locked/job-states.svg" alt="작업 상태 그림. queued 작업을 가져가면 attempts가 1 늘고 running이 된다. running에서 완료를 보고하면 done, 실패를 보고하면 시간을 두고 queued로 돌아간다. 임대가 끝나면 다른 작업자가 running 상태 그대로 다시 가져가며 attempts가 1 는다. attempts가 max_attempts에 닿은 뒤 실패하거나 임대가 끝나면 dead가 된다." style="max-width:100%;height:auto;">

### 가져가기: 고르기와 표시하기를 한 문장으로

```sql
WITH next AS (
  SELECT id FROM jobs
   WHERE status IN ('queued', 'running')
     AND available_at <= now()
     AND attempts < max_attempts
   ORDER BY available_at, id
   LIMIT 1
     FOR UPDATE SKIP LOCKED
)
UPDATE jobs j
   SET status = 'running',
       attempts = j.attempts + 1,
       locked_by = $1,
       available_at = now() + interval '30 seconds'
  FROM next
 WHERE j.id = next.id
RETURNING j.id, j.payload, j.attempts;
```

행 잠금은 이 문장이 실행되는 동안만 유지됩니다. 문장이 끝나면 `available_at`이 30초 뒤로 밀려 있으니, 잠금이 없어도 다른 작업자의 조회에 걸리지 않습니다. `attempts`도 이미 커밋됐으므로 작업자가 죽어도 횟수가 남습니다.

### 완료 보고: 내가 잡은 그 시도인지 확인하기

```sql
UPDATE jobs SET status = 'done', result = $3, finished_at = now()
 WHERE id = $1 AND status = 'running' AND attempts = $2
RETURNING id;
```

`attempts = $2` 조건이 중요합니다. 멈췄던 작업자가 뒤늦게 깨어나면 이미 다른 작업자가 같은 작업을 새로 잡았을 수 있습니다. 가져갈 때 받은 시도 번호를 함께 비교하면 옛 작업자의 보고는 0행이 되어 버려집니다. [Redis 분산 락의 펜싱 토큰](/2026/12/15/redis-lock-fencing-token/)과 같은 원리입니다.

<img src="{{ site.baseurl }}/files/postgres-job-queue-skip-locked/lease-timeline.svg" alt="임대 2초를 0.5초마다 연장하던 작업자 A가 멈춘 상황의 시간 흐름. A가 멈추면 연장도 멈추고, 마지막 연장에서 2초 뒤 available_at에 도달하면 작업자 B가 시도 2로 다시 실행해 완료한다. 나중에 깨어난 A의 완료 보고는 attempts가 1이라 0행이 되어 거절된다." style="max-width:100%;height:auto;">

### 같은 조건으로 다시 재 보니

임대를 2초로 짧게 잡고 0.5초마다 연장하게 한 뒤, 앞의 실험을 되풀이했습니다.

| 상황 | 방법 1: 트랜잭션 유지 | 방법 2: 임대 |
|---|---|---|
| 작업자를 `kill -9` | 26~34ms 뒤 다시 시작 | 1.91~1.92초 뒤 다시 시작 |
| 작업자를 `SIGSTOP`으로 멈춤 | 6초 안에 다시 시작 못 함 | 1.91~1.95초 뒤 다시 시작 |
| 멈췄던 작업자가 깨어나 완료 보고 | 그대로 완료됨 | 0행으로 거절됨 |
| 실행하면 죽는 작업 1건 + 정상 19건 | 11번 죽고 정상 작업 0건 완료 | 3번 죽고 `dead`, 정상 작업 19건 완료 |

임대 방식은 작업자가 죽었을 때의 복구가 오히려 **느립니다**. 임대가 끝나야 죽은 줄 알 수 있기 때문입니다. 대신 죽었는지 멈췄는지를 가리지 않고 정해진 시간 안에 되돌아오고, 문제가 있는 작업 하나가 큐 전체를 막지 않습니다.

## 5. 임대보다 오래 걸리는 작업: 연장하지 않으면 생기는 일

임대에서 가장 흔한 함정은 **멀쩡히 일하는 작업자의 임대가 끝나는 것**입니다. 2.5초 걸리는 작업에 임대를 1초로 주고 작업자 3개를 띄웠습니다.

| 임대 연장 | 실행 횟수 | 최종 상태 |
|---|---|---|
| 없음 | 3회(약 1초 간격) | `dead`, 완료 보고 3번 모두 거절 |
| 300ms마다 연장 | 1회 | `done` |

연장이 없으면 약 1초마다 다른 작업자가 같은 작업을 새로 시작했습니다. 셋 다 작업을 끝까지 해냈지만, 보고할 때는 시도 번호가 바뀌었거나 이미 `dead`가 된 뒤였습니다. **세 번 성공하고도 실패로 기록된** 것입니다. 이 작업이 메일 발송이었다면 메일은 세 통 나갔을 것입니다.

그래서 작업하는 동안 주기적으로 임대를 늘려야 합니다. SQS 문서도 처리 시간을 확신할 수 없으면 짧은 제한 시간으로 시작하고, 하트비트로 주기적으로 늘리라고 권합니다.

```js
const [id, attempt] = claimed;                 // 가져가기 쿼리가 돌려준 값
const beat = setInterval(() => extend(id, attempt), LEASE_MS / 3);
try {
  await run(job);
  await complete(id, attempt);                 // 0행이면 결과를 버린다
} catch (err) {
  await fail(id, attempt);                     // 다음 절의 재예약
} finally {
  clearInterval(beat);
}
```

`extend`는 완료 보고와 같은 `WHERE` 조건으로 `available_at`만 뒤로 미는 쿼리입니다. 0행이 돌아오면 이미 작업을 뺏긴 것이니, 가능하면 실행을 멈추는 편이 좋습니다. `extend` 자체가 오류를 낼 때의 처리도 필요합니다.

연장에도 빈틈은 있습니다. 작업 함수가 무한히 기다려도 타이머가 계속 돌면 임대는 끝나지 않습니다. 작업 자체에 **전체 제한 시간**을 따로 두어야 합니다. Rails의 Solid Queue 문서도 하트비트는 프로세스 단위라서, 프로세스가 살아 있으면 멈춘 작업 하나가 계속 잡혀 있을 수 있다고 밝힙니다.

## 6. 실패한 작업 미루기와 포기하기

작업이 예외를 던졌다면 임대가 끝나기를 기다릴 필요 없이 바로 재예약합니다. 이때 간격을 점점 늘리고 무작위 값을 섞습니다. 이유는 [재시도와 지터를 다룬 글](/2026/11/25/retry-backoff-jitter-budget/)에 정리했습니다.

```sql
UPDATE jobs
   SET status = CASE WHEN attempts >= max_attempts THEN 'dead' ELSE 'queued' END,
       available_at = now() + least(interval '5 minutes',
                                    interval '1 second' * 2 ^ attempts)
                            * (0.5 + random() / 2),
       finished_at = CASE WHEN attempts >= max_attempts THEN now() END
 WHERE id = $1 AND status = 'running' AND attempts = $2
RETURNING status, attempts;
```

예제에서 세 번 연달아 실패시키자 첫 번째는 1.99초, 두 번째는 3.60초 뒤로 밀렸고 세 번째에 `dead`가 됐습니다.

예외를 던지지도 못하고 죽은 작업은 이 쿼리를 실행하지 못합니다. 가져가기 쿼리에는 `attempts < max_attempts` 조건이 있으니, 마지막 시도에서 죽은 작업은 `running`인 채로 남습니다. 작업자가 가져가기 직전이나 몇 초마다 한 번씩 아래 쿼리로 정리하게 합니다.

```sql
UPDATE jobs SET status = 'dead', finished_at = now()
 WHERE status = 'running' AND available_at <= now() AND attempts >= max_attempts
RETURNING id;
```

`dead`가 된 작업은 저절로 해결되지 않습니다. 알림을 걸고 원인을 고친 뒤 다시 넣는 절차가 필요합니다. 자세한 내용은 [큐 백프레셔와 DLQ 글](/2026/12/06/queue-backpressure-dlq-redis-streams/)에서 다뤘습니다.

## 7. 끝난 작업이 쌓이면: 부분 인덱스

큐 테이블은 시간이 갈수록 `done` 행이 대부분을 차지합니다. 끝난 작업 100만 건과 대기 작업 1,000건을 넣고, 다음 작업 하나를 찾는 `SELECT`를 `EXPLAIN (ANALYZE, BUFFERS)`로 세 번씩 쟀습니다.

| 인덱스 | 실행 시간 | 읽은 블록 | 인덱스 크기 |
|---|---|---|---|
| 없음 | 43~45ms | 약 10,300개 | 없음 |
| 전체 인덱스 `(available_at, id)` | 76~137ms | 약 14,100개 | 30MB |
| 부분 인덱스(같은 컬럼, `queued`·`running`만) | 0.02~0.03ms | 5개 | 48kB |

전체 인덱스는 **없을 때보다도 느렸습니다**. 이 데이터에서는 끝난 작업이 정렬 순서의 앞쪽에 몰려 있어서, 인덱스를 따라가며 `done` 행 100만 개를 하나씩 확인하고 버렸기 때문입니다. 부분 인덱스에는 끝난 작업이 아예 들어 있지 않습니다.

이 쿼리는 작업자마다 쉬지 않고 실행되므로 차이가 그대로 쌓입니다. 다만 부분 인덱스가 있어도 테이블 자체는 계속 커집니다. 보관 기간을 정해 [나눠 지우거나 파티션을 떼어 내는 작업](/2026/12/21/bulk-delete-partition/)은 따로 필요합니다.

## 8. 주의할 점과 한계

- **"정확히 한 번"은 아닙니다.** 메일을 보낸 직후, 완료를 기록하기 전에 죽으면 그 작업은 다시 실행됩니다. 시도 번호는 DB의 기록만 지킬 뿐, 이미 나간 메일은 되돌리지 못합니다. 외부로 나가는 작업에는 [멱등성 키](/2026/12/04/idempotency-key-duplicate-payment/)가 필요합니다. SQS 문서도 제한 시간 안에 메시지가 두 번 이상 전달되지 않는다고 절대적으로 보장하지는 않습니다.
- **순서가 보장되지 않습니다.** 앞의 작업이 잠겨 있거나 재시도를 기다리면 뒤의 작업이 먼저 끝납니다. 같은 주문의 작업을 순서대로 처리해야 한다면 이 구조만으로는 부족합니다.
- **갱신이 잦습니다.** 작업 하나가 최소 두 번, 연장할 때마다 한 번 더 `UPDATE`됩니다. `available_at`은 인덱스에 들어 있는 컬럼이라, 인덱스 갱신을 아끼는 HOT 업데이트의 조건에 맞지 않습니다. 연장 주기를 너무 짧게 잡지 말고 autovacuum이 따라오는지 살펴봅니다.
- **폴링 간격만큼 늦게 시작합니다.** 예제는 빈 큐를 50ms마다 다시 봤습니다. 간격을 늘리면서 빨리 시작하고 싶다면 `LISTEN`/`NOTIFY`로 깨울 수 있습니다. 트랜잭션 안에서 보낸 `NOTIFY`는 커밋해야 전달되니 작업 등록과 함께 쓰기 좋습니다. 연결이 끊긴 사이의 알림은 놓칠 수 있으므로 폴링은 남겨 둡니다.
- **배포할 때도 작업자는 죽습니다.** 종료 신호를 받으면 새 작업을 그만 가져가고, 하던 작업을 마친 뒤 끝내게 합니다. [그레이스풀 셧다운](/2026/12/18/zero-downtime-deploy-health-check-graceful-shutdown/)을 빼먹으면 배포할 때마다 임대가 끝나기를 기다리게 됩니다.

운영 중에는 아래 값을 지켜보면 됩니다. 대기 건수보다 **가장 오래 기다린 시간**이 밀림을 더 잘 보여 줍니다.

```sql
SELECT count(*) FILTER (WHERE status = 'queued')  AS queued,
       count(*) FILTER (WHERE status = 'running') AS running,
       max(now() - available_at) FILTER (WHERE available_at <= now()) AS oldest_wait
  FROM jobs
 WHERE status IN ('queued', 'running');
```

## 9. 어떤 방법을 고를까

| 상황 | 고를 방법 |
|---|---|
| 짧게 끝나고 DB 안에서만 일하는 작업 | 방법 1: `SKIP LOCKED` + 트랜잭션 유지 |
| 외부 API 호출, 파일 처리처럼 오래 걸리거나 프로세스를 죽일 수 있는 작업 | 방법 2: `SKIP LOCKED` + 임대 + 시도 번호 |
| 걸리는 시간이 들쭉날쭉한 작업 | 방법 2에 임대 연장과 전체 제한 시간 추가 |
| 한 이벤트를 여러 서비스가 각자 받아야 하거나, 큐 부하를 운영 DB와 떼어 놓아야 할 때 | 별도 메시지 큐 |

직접 만들기 전에 쓰는 언어의 라이브러리도 확인해 보세요. 예를 들어 Solid Queue는 `FOR UPDATE SKIP LOCKED`를 활용하고 하트비트로 죽은 프로세스를 찾습니다. 다만 하트비트가 끊긴 프로세스의 작업을 자동으로 되돌리지 않고 **실패로 표시**합니다. 도구를 고를 때는 "작업자가 죽으면 그 작업은 어떻게 되는가"부터 문서에서 찾아보는 것이 좋습니다.

## 마무리

- 잠금 없이 고르면 같은 작업을 여러 번 실행하고, `FOR UPDATE`만 쓰면 한 줄로 섭니다. 큐에는 `SKIP LOCKED`가 필요합니다.
- 트랜잭션을 잡고 있는 방법은 간단하고 죽었을 때 복구가 빠르지만, 멈춘 작업자와 프로세스를 죽이는 작업에 약합니다.
- 임대 방식은 가져가기를 바로 커밋하고, `available_at`이 지나면 다른 작업자가 이어받습니다. 완료 보고에는 시도 번호를 꼭 비교합니다.
- 임대는 작업 시간보다 짧을 수 있습니다. 하트비트로 연장하고, 작업 전체의 제한 시간도 따로 둡니다.
- 인덱스는 끝나지 않은 작업만 담는 부분 인덱스로 만듭니다.
- 어떤 방법이든 두 번 실행될 수 있으니, 작업은 다시 실행해도 안전하게 만듭니다.

## 참고 자료

- PostgreSQL, [SELECT (17) - The Locking Clause](https://www.postgresql.org/docs/17/sql-select.html)
- PostgreSQL, [Explicit Locking (17)](https://www.postgresql.org/docs/17/explicit-locking.html)
- PostgreSQL, [Release 9.5](https://www.postgresql.org/docs/release/9.5.0/), 2016-01-07
- PostgreSQL, [Heap-Only Tuples (HOT) (17)](https://www.postgresql.org/docs/17/storage-hot.html)
- PostgreSQL, [NOTIFY (17)](https://www.postgresql.org/docs/17/sql-notify.html)
- AWS, [Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- Rails, [Solid Queue README](https://github.com/rails/solid_queue)
