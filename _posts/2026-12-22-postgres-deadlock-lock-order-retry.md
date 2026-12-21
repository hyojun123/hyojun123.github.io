---
layout: post
title: 'PostgreSQL 데드락 고치는 순서: 로그로 원인 쿼리를 찾고 잠금 순서를 맞춘 뒤 실패한 트랜잭션만 재시도하기'
author : 효준
date: 2026-12-22 01:00
tags: [backend]
image: /files/covers/rubix-cube.jpg
---

## 가끔 터지는 `deadlock detected`, 어디서부터 봐야 할까

평소에는 멀쩡하던 API가 트래픽이 몰리는 시간에만 `ERROR: deadlock detected`를 냅니다. 재현은 잘 안 되고, 오류 메시지에는 `See server log for query details.`라는 힌트만 붙어 있습니다. 그래서 일단 재시도를 붙이고 넘어가는 경우가 많습니다.

PostgreSQL은 데드락을 스스로 찾아 트랜잭션 하나를 취소합니다. 문제는 그 판단을 내리기까지 기본 1초를 기다리고, 그동안 잠긴 행을 기다리던 다른 요청까지 같이 멈춘다는 점입니다. 재시도만 붙이면 오류는 사라져도 느려진 처리량은 그대로 남습니다.

이 글은 계좌 이체 예제로 데드락을 재현하고, **로그로 원인 쿼리 찾기 → 잠금 순서 맞추기 → 실패한 트랜잭션만 재시도하기** 순서로 고쳐 본 결과를 정리합니다. 각 단계 전후의 처리량과 데드락 건수를 같은 조건에서 비교했습니다.

<!--more-->

실행 환경은 Mac의 Docker에서 띄운 `public.ecr.aws/supabase/postgres:17.11.0.018` 이미지(PostgreSQL 17.11)입니다. 부하는 같은 이미지에 들어 있는 `pgbench` 17.11로 만들었고, 계좌 10개짜리 작은 테이블과 일부러 넣은 10ms 지연(`pg_sleep(0.01)`)으로 경합을 키웠습니다. 모든 숫자는 이 예제 환경의 결과이며 실제 서비스 수치가 아닙니다.

## 1. 데드락은 왜 생기나

데드락은 두 트랜잭션이 서로 상대가 쥔 잠금을 기다리는 상태입니다. PostgreSQL 문서는 명시적으로 `LOCK`을 걸지 않아도 **행 수준 잠금만으로도** 데드락이 생길 수 있다고 설명합니다. `UPDATE`가 고치는 행을 트랜잭션이 끝날 때까지 잠그기 때문입니다.

가장 흔한 모양은 이체입니다. 송금 A는 계좌 1에서 빼서 2에 넣고, 송금 B는 계좌 2에서 빼서 1에 넣습니다. A가 1을, B가 2를 먼저 잠근 상태에서 각자 상대 계좌를 요청하면 둘 다 영원히 기다리게 됩니다. 이 모양은 PostgreSQL 문서의 데드락 예시와 같습니다.

PostgreSQL은 잠금을 기다리기 시작한 지 `deadlock_timeout`(기본 `1s`)이 지나면 데드락인지 검사합니다. 문서에 따르면 이 검사는 비싼 편이라 잠금을 기다릴 때마다 하지 않고, 데드락은 드물다고 보고 잠시 기다린 뒤에 확인합니다. 데드락이 확인되면 관련 트랜잭션 하나를 취소하는데, **어느 쪽이 취소될지는 예측하기 어렵고 기대면 안 된다**고 문서에 적혀 있습니다.

<img src="{{ site.baseurl }}/files/postgres-deadlock-lock-order-retry/lock-order-deadlock.svg" alt="왼쪽은 송금 A가 계좌 1을, 송금 B가 계좌 2를 먼저 잠근 뒤 서로 상대 계좌를 요청해 대기 고리가 생기고 deadlock_timeout 1초 뒤 한쪽이 40P01로 취소되는 흐름, 오른쪽은 두 송금이 모두 id가 작은 계좌 1부터 잠가서 B가 A의 커밋을 기다렸다가 이어서 잠그므로 고리가 생기지 않는 흐름" style="max-width:100%;height:auto;">

## 2. 재현: 송금 순서대로 잠그면

계좌 10개에 각각 100,000원을 넣고, 클라이언트 16개가 10초 동안 무작위 두 계좌 사이에서 1원씩 이체하게 했습니다. 이체 스크립트는 보내는 계좌를 먼저, 받는 계좌를 나중에 고칩니다.

```sql
-- naive.sql: 보내는 계좌(a) → 받는 계좌(b) 순서로 잠근다
\set a random(1, 10)
\set d random(1, 9)
\set b 1 + (:a + :d - 1) % 10
BEGIN;
UPDATE accounts SET balance = balance - 1 WHERE id = :a;
SELECT pg_sleep(0.01);
UPDATE accounts SET balance = balance + 1 WHERE id = :b;
END;
```

```bash
pgbench -U postgres -n -c 16 -j 4 -T 10 --max-tries=1 --failures-detailed -f naive.sql postgres
```

같은 조건으로 세 번 돌린 결과입니다. 데드락 건수는 `pg_stat_database.deadlocks` 값을 실행 전후로 빼서 구했습니다.

| 항목 | 결과(3회 범위) |
|---|---|
| 성공한 이체 | 52~69건 |
| 처리량 | 4.5~6.1 tps |
| 데드락으로 실패한 이체(pgbench 집계) | 13~23건 (19.1~27.8%) |
| DB가 감지한 데드락 | 17~25건 |
| 평균 지연(실패 포함) | 1,961~2,876ms |

클라이언트 16개가 10초 동안 이체를 70건도 끝내지 못했습니다. 실패율보다 처리량이 더 큰 문제입니다. pgbench 집계와 DB 카운터가 2~4건씩 다른데, 10초가 끝나는 시점에 진행 중이던 트랜잭션이 pgbench 집계에서 빠진 것으로 보입니다(추정).

세 번 모두 이체 후 잔액 합계는 1,000,000원으로 맞았습니다. 데드락으로 취소된 트랜잭션은 통째로 롤백되기 때문입니다.

### 왜 이렇게까지 느려지나

데드락에 걸린 트랜잭션은 취소되기 전까지 1초 동안 이미 잡은 행을 쥐고 있습니다. 그 행을 쓰려는 다른 이체는 뒤에 줄을 서고, 줄 선 트랜잭션도 자기 행을 쥔 채 기다립니다. 실제로 서버 로그에서는 7개 프로세스가 한 고리로 엮인 데드락도 보였습니다.

이 설명이 맞는지 보려고 `deadlock_timeout`만 `100ms`로 줄여 같은 실험을 다시 했습니다.

| 설정 | 성공한 이체 | 처리량 | DB가 감지한 데드락 | 평균 지연 |
|---|---|---|---|---|
| `deadlock_timeout = 1s`(기본) | 52~69건 | 4.5~6.1 tps | 17~25건 | 1,961~2,876ms |
| `deadlock_timeout = 100ms` | 366~473건 | 35.7~46.0 tps | 160~191건 | 259~315ms |

세 번의 평균으로 보면 처리량은 약 8배 늘었지만 데드락도 약 8배로 늘었고 실패율은 25.6~30.0%로 그대로였습니다. 기다리는 시간이 병목이었다는 근거는 되지만, 해결책은 아닙니다. 문서도 기본값 1초가 실무에서 쓸 만한 가장 작은 값에 가깝다고 하고, 바쁜 서버라면 오히려 올리는 쪽을 권합니다.

## 3. 1단계: 로그로 원인 쿼리 찾기

클라이언트가 받는 오류에는 쿼리가 없습니다. 두 세션이 계좌 1, 2를 반대 순서로 고치게 만든 예제(`two-session.sh`)에서 클라이언트가 받은 메시지는 이랬습니다.

```text
ERROR:  deadlock detected
DETAIL:  Process 3007 waits for ShareLock on transaction 32829; blocked by process 3006.
Process 3006 waits for ShareLock on transaction 32830; blocked by process 3007.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,1) in relation "accounts"
```

같은 순간 서버 로그에는 각 프로세스가 기다리던 쿼리가 남습니다.

```text
ERROR:  deadlock detected
DETAIL:  Process 3007 waits for ShareLock on transaction 32829; blocked by process 3006.
	Process 3006 waits for ShareLock on transaction 32830; blocked by process 3007.
	Process 3007: UPDATE accounts SET balance = balance + 50 WHERE id = 1
	Process 3006: UPDATE accounts SET balance = balance + 100 WHERE id = 2
```

여기서 놓치기 쉬운 점이 있습니다. 로그에 나온 쿼리는 **기다리던 쿼리**이지, 잠금을 먼저 잡은 쿼리가 아닙니다. 3007이 계좌 2를 잠근 `balance - 50 WHERE id = 2`는 로그 어디에도 없습니다.

원인을 찾으려면 두 쿼리가 각각 어느 코드 경로의 트랜잭션에 속하는지, 그 트랜잭션이 앞에서 무엇을 고쳤는지를 애플리케이션 쪽에서 맞춰 봐야 합니다. 트랜잭션 단위로 요청 ID를 로그에 남겨 두면 이 작업이 쉬워집니다([요청 ID 전파와 구조화 로그](/2026/12/09/request-id-propagation-structured-logging/)).

### 데드락이 되기 전의 긴 대기도 함께 보기

`log_lock_waits`를 켜면 `deadlock_timeout`보다 오래 잠금을 기다린 세션도 로그에 남습니다. PostgreSQL 17의 기본값은 `off`이고, 슈퍼유저나 해당 설정의 `SET` 권한이 있는 사용자만 바꿀 수 있습니다. 예제에서는 관리자 계정으로 켰습니다.

```sql
ALTER SYSTEM SET log_lock_waits = on;
SELECT pg_reload_conf();
```

켜 두면 데드락 직전에 이런 줄이 먼저 찍힙니다. 누가 잠금을 쥐고 있었고 대기열이 어땠는지가 나옵니다.

```text
LOG:  process 3006 still waiting for ShareLock on transaction 32830 after 1000.127 ms
DETAIL:  Process holding the lock: 3007. Wait queue: 3006.
CONTEXT:  while updating tuple (0,2) in relation "accounts"
STATEMENT:  UPDATE accounts SET balance = balance + 100 WHERE id = 2
```

### 지금 막고 있는 세션 바로 보기

장애가 진행 중이라면 `pg_blocking_pids()`로 막고 있는 세션을 바로 찾을 수 있습니다. 이 함수는 주어진 프로세스가 잠금을 얻지 못하게 막는 세션들의 프로세스 ID 배열을 돌려줍니다.

```sql
SELECT w.pid  AS waiting_pid,
       left(w.query, 50) AS waiting_query,
       b.pid  AS blocking_pid,
       b.state AS blocking_state,
       left(b.query, 50) AS blocking_last_query,
       now() - b.xact_start AS blocking_xact_age
FROM pg_stat_activity w
JOIN LATERAL unnest(pg_blocking_pids(w.pid)) AS bp(pid) ON true
JOIN pg_stat_activity b ON b.pid = bp.pid
WHERE w.wait_event_type = 'Lock';
```

한 세션이 계좌 1을 고친 뒤 `pg_sleep(3)`을 하는 동안, 다른 세션이 같은 계좌를 고치게 하고 조회한 결과입니다.

| waiting_pid | waiting_query | blocking_pid | blocking_state | blocking_last_query | blocking_xact_age |
|---|---|---|---|---|---|
| 3262 | `UPDATE accounts SET balance = balance + 1 WHERE id` | 3255 | active | `SELECT pg_sleep(3)` | 00:00:01.54 |

막는 쪽의 `query` 열에는 잠금을 잡은 `UPDATE`가 아니라 `pg_sleep(3)`이 보입니다. 문서대로 이 열은 그 세션의 가장 최근 쿼리일 뿐이기 때문입니다. 서버 로그와 같은 한계이므로, `xact_start`로 트랜잭션이 얼마나 오래 열려 있었는지를 함께 보는 편이 실마리가 됩니다.

## 4. 2단계: 잠금 순서 맞추기

PostgreSQL 문서는 데드락에 대한 가장 좋은 방어로 **모든 애플리케이션이 여러 객체를 같은 순서로 잠그게 하는 것**을 듭니다. 이체라면 송금 방향과 상관없이 항상 id가 작은 계좌부터 고치면 됩니다. 두 가지 방법으로 바꿔 봤습니다.

### 방법 A: 고치는 순서 자체를 id 순으로

```sql
-- ordered.sql
\set lo least(:a, :b)
\set hi greatest(:a, :b)
BEGIN;
UPDATE accounts SET balance = balance + CASE WHEN id = :a THEN -1 ELSE 1 END WHERE id = :lo;
SELECT pg_sleep(0.01);
UPDATE accounts SET balance = balance + CASE WHEN id = :a THEN -1 ELSE 1 END WHERE id = :hi;
END;
```

애플리케이션 코드라면 차감할 계좌 목록을 id로 정렬한 뒤 그 순서대로 `UPDATE`하면 됩니다. [재고 차감 글](/2026/12/02/inventory-oversell-lock-conditional-update/)에서 장바구니의 상품 여러 개를 차감할 때 상품 ID 순으로 정렬하라고 한 것과 같은 원리입니다.

### 방법 B: 처음에 `SELECT ... FOR UPDATE`로 한꺼번에 잠그기

기존 비즈니스 로직의 `UPDATE` 순서를 바꾸기 어렵다면, 트랜잭션 맨 앞에서 쓸 행을 id 순으로 먼저 잠그는 방법이 있습니다. 이후 `UPDATE`는 이미 잡은 잠금 안에서 일어나므로 순서가 엇갈려도 고리가 생기지 않습니다.

```sql
-- forupdate.sql
BEGIN;
SELECT id FROM accounts WHERE id IN (:a, :b) ORDER BY id FOR UPDATE;
UPDATE accounts SET balance = balance - 1 WHERE id = :a;
SELECT pg_sleep(0.01);
UPDATE accounts SET balance = balance + 1 WHERE id = :b;
END;
```

문서는 한 트랜잭션이 어떤 객체에 처음 거는 잠금을 그 객체에 필요한 가장 강한 모드로 하라고도 권합니다. 읽고 나서 나중에 고칠 행이라면 처음부터 `FOR UPDATE`로 읽는 편이 안전한 이유입니다.

### 결과

같은 조건(클라이언트 16개, 10초, 3회)에서 비교했습니다.

| 방법 | 성공한 이체 | 처리량 | 데드락 | 평균 지연 |
|---|---|---|---|---|
| 송금 순서대로 잠금 | 52~69건 | 4.5~6.1 tps | 17~25건 | 1,961~2,876ms |
| A: id 순으로 `UPDATE` | 2,891~3,104건 | 286.3~306.4 tps | 0건 | 52.2~55.9ms |
| B: 먼저 `FOR UPDATE`로 잠금 | 1,901~1,938건 | 187.3~191.9 tps | 0건 | 83.4~85.4ms |

두 방법 모두 데드락이 0건이 됐고 처리량은 30배 이상 늘었습니다. B가 A보다 느린 것은 트랜잭션마다 문장이 하나 더 늘어, 두 행을 쥔 채 보내는 시간이 길어졌기 때문으로 보입니다(추정). 같은 행을 두고 다투는 건 그대로라 대기는 남지만, 대기가 고리로 이어지지 않으니 1초씩 묶이는 일이 사라졌습니다.

## 5. 3단계: 실패한 트랜잭션만 재시도하기

잠금 순서를 맞춰도 데드락이 완전히 없어진다고 장담하기는 어렵습니다. 다른 코드 경로나 다른 팀의 배치처럼 내가 순서를 정하지 못하는 트랜잭션이 같은 행을 건드릴 수 있기 때문입니다. PostgreSQL 문서는 데드락 실패(`40P01`, `deadlock_detected`)도 재시도하는 것이 바람직할 수 있다고 하고, 자동 재시도 기능은 정확성을 보장할 수 없어 제공하지 않는다고 밝힙니다.

재시도할 때 지킬 점은 두 가지입니다.

- **SQLSTATE로 판단합니다.** 메시지 문자열이 아니라 `40P01`, `40001`(`serialization_failure`) 코드만 재시도합니다. 다른 오류는 바로 올려 보냅니다.
- **트랜잭션 전체를 처음부터 다시 실행합니다.** 문서는 어떤 SQL을 보낼지, 어떤 값을 쓸지 정하는 로직까지 포함해 트랜잭션 전체를 재시도하라고 강조합니다. 실패한 문장 하나만 다시 보내면 안 됩니다.

예제는 표준 라이브러리만 쓰려고 Python에서 컨테이너 안의 `psql`을 부르게 했습니다. `psql`의 `-1` 옵션은 스크립트 전체를 `BEGIN`/`COMMIT`으로 감싸고, `ON_ERROR_STOP`이 켜져 있으면 실패 시 `ROLLBACK`을 보냅니다. `VERBOSITY=sqlstate`로 두면 이 예제에서는 오류가 SQLSTATE 코드로만 출력됐습니다.

```python
RETRYABLE = ("40P01", "40001")

def run_tx(name, build_sql, max_tries=5, base=0.05, cap=1.0):
    for attempt in range(1, max_tries + 1):
        code, err = run_once(build_sql())        # SQL을 만드는 로직까지 매번 다시 실행
        if code == 0:
            print(f"{name}: 성공 (시도 {attempt}회)")
            return True
        sqlstate = err.split()[-1] if err else ""
        if sqlstate not in RETRYABLE:
            print(f"{name}: 재시도하지 않는 오류 {err!r}")
            return False
        sleep = random.uniform(0, min(cap, base * 2 ** attempt))   # 지수 백오프 + 전체 지터
        print(f"{name}: {sqlstate} → {sleep*1000:.0f}ms 뒤 재시도")
        time.sleep(sleep)
    return False
```

송금 A(1→2, 100원)와 송금 B(2→1, 50원)를 동시에 세 번 실행한 결과입니다.

```text
== run 1
송금 B(2→1, 50): 성공 (시도 1회)
송금 A(1→2, 100): 40P01 → 71ms 뒤 재시도
송금 A(1→2, 100): 성공 (시도 2회)
잔액: 1|99950, 2|100050
== run 3
송금 A(1→2, 100): 성공 (시도 1회)
송금 B(2→1, 50): 40P01 → 6ms 뒤 재시도
송금 B(2→1, 50): 성공 (시도 2회)
잔액: 1|99950, 2|100050
```

세 번 모두 두 이체가 성공했고 잔액도 맞았습니다. 취소된 쪽은 B, B, A로 매번 달랐습니다. 어느 쪽이 취소될지 기대면 안 된다는 문서 설명과 같습니다. 재시도 사이의 대기에 무작위 지터를 넣은 것은 [재시도 폭풍 글](/2026/11/25/retry-backoff-jitter-budget/)에서 다룬 대로, 모두가 같은 순간 다시 부딪히지 않게 하려는 것입니다.

### 재시도만으로는 처리량이 돌아오지 않는다

처음 실험에 `pgbench --max-tries=10`만 더해 봤습니다. pgbench 문서에 따르면 이 옵션은 직렬화·데드락 오류가 난 트랜잭션을 롤백 후 다시 실행합니다.

| 방법 | 성공한 이체 | 처리량 | 실패 | 재시도 | 평균 지연 |
|---|---|---|---|---|---|
| 송금 순서대로 잠금 | 52~69건 | 4.5~6.1 tps | 13~23건 | 없음 | 1,961~2,876ms |
| 같은 스크립트 + 재시도(최대 10회) | 33~55건 | 3.3~4.9 tps | 0건 | 13~16회 | 3,266~4,904ms |

실패는 0건이 됐지만 처리량은 오히려 조금 줄었고 지연은 더 길어졌습니다. 데드락은 여전히 16~20건 생겼고, 매번 1초씩 기다린 뒤 다시 줄을 섰기 때문입니다. 재시도는 사용자에게 오류를 덜 보여 주는 장치일 뿐, 잠금 순서를 고치는 일을 대신하지 못합니다.

## 6. 주의할 점과 한계

- **트랜잭션을 짧게 유지합니다.** 문서는 사용자 입력을 기다리는 것처럼 트랜잭션을 오래 열어 두는 것을 나쁜 습관으로 꼽습니다. 외부 API 호출도 같은 문제를 만듭니다([아웃박스 패턴 글](/2026/12/14/transactional-outbox-external-api/)).
- **재시도할 트랜잭션은 다시 실행해도 안전해야 합니다.** 트랜잭션 안에서 메일을 보내거나 외부 결제를 호출했다면 롤백돼도 그 효과는 남습니다. DB 밖의 부수 효과는 커밋 뒤로 빼야 재시도할 수 있습니다.
- **재시도는 한 층에서만 합니다.** AWS Builders' Library 글은 여러 층이 각각 재시도하면 부하가 곱으로 늘어난다고 경고하고, 스택의 한 지점에서만 재시도하라고 권합니다. ORM, 서비스 코드, 게이트웨이가 모두 재시도하고 있지 않은지 확인합니다.
- **`lock_timeout`은 데드락 해결책이 아닙니다.** 이 설정은 잠금을 지정한 시간보다 오래 기다린 문장을 취소할 뿐이고, 기본값 0은 꺼짐입니다. 오래 기다리지 않게 하는 안전장치로는 유용하지만([무중단 스키마 변경 글](/2026/12/03/zero-downtime-schema-migration-expand-contract/)), 순서가 엇갈린 잠금은 그대로 남습니다. 이 글의 예제에서는 측정하지 않았습니다.
- **예제의 한계.** 계좌 10개와 10ms 지연은 경합을 일부러 크게 만든 조건입니다. 실제 서비스에서는 데드락 빈도와 처리량 차이가 훨씬 작을 수 있고, 숫자 자체보다 방법 사이의 방향을 보는 용도로 읽어 주세요.

## 7. 어떤 방법을 고를까

| 상황 | 먼저 할 일 | 함께 할 일 |
|---|---|---|
| 원인을 모른다 | `log_lock_waits`를 켜고 서버 로그의 `deadlock detected` 주변을 본다 | 트랜잭션별 요청 ID 로그로 먼저 잠근 쿼리를 찾는다 |
| 같은 테이블의 여러 행을 고친다 | 고칠 행을 id 순으로 정렬해서 `UPDATE`한다 | `40P01` 재시도를 안전망으로 둔다 |
| 기존 로직의 순서를 바꾸기 어렵다 | 트랜잭션 맨 앞에서 `SELECT ... ORDER BY id FOR UPDATE` | 잠금을 쥔 시간이 늘어나는지 측정한다 |
| 여러 테이블을 고친다 | 테이블 순서를 팀 규칙으로 정한다(예: 주문 → 결제 → 재고) | 코드 리뷰에서 순서를 확인한다 |
| 순서를 내가 통제할 수 없다(다른 팀의 배치 등) | 트랜잭션 전체를 SQLSTATE 기준으로 재시도한다 | 백오프·지터, 최대 횟수, 한 층에서만 재시도 |

## 마무리

- 데드락이 나면 PostgreSQL은 `deadlock_timeout`(기본 1초)을 기다린 뒤 트랜잭션 하나를 `40P01`로 취소합니다. 그 1초 동안 잡힌 행 때문에 다른 요청까지 줄줄이 멈춥니다.
- 클라이언트 오류에는 쿼리가 없으니 서버 로그를 봅니다. 로그에 남는 쿼리는 기다리던 쿼리이고, 먼저 잠근 쿼리는 애플리케이션 로그로 찾아야 합니다.
- 근본 해결은 잠금 순서 통일입니다. 예제에서는 id 순으로 바꾸자 데드락이 17~25건에서 0건이 되고 처리량이 4.5~6.1 tps에서 286~306 tps로 늘었습니다.
- 재시도는 안전망입니다. SQLSTATE `40P01`·`40001`만, 트랜잭션 전체를, 지터를 넣어 다시 실행합니다. 재시도만 붙이면 실패는 사라져도 처리량은 돌아오지 않았습니다.

## 참고 자료

- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 13.3. Explicit Locking](https://www.postgresql.org/docs/17/explicit-locking.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 13.5. Serialization Failure Handling](https://www.postgresql.org/docs/17/mvcc-serialization-failure-handling.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 19.12. Lock Management](https://www.postgresql.org/docs/17/runtime-config-locks.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 19.8. Error Reporting and Logging](https://www.postgresql.org/docs/17/runtime-config-logging.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 19.11. Client Connection Defaults](https://www.postgresql.org/docs/17/runtime-config-client.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 9.27. System Information Functions and Operators](https://www.postgresql.org/docs/17/functions-info.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: 27.2. The Cumulative Statistics System](https://www.postgresql.org/docs/17/monitoring-stats.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: Appendix A. PostgreSQL Error Codes](https://www.postgresql.org/docs/17/errcodes-appendix.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: pgbench](https://www.postgresql.org/docs/17/pgbench.html)
- PostgreSQL Global Development Group, [PostgreSQL 17 문서: psql](https://www.postgresql.org/docs/17/app-psql.html)
- AWS Builders' Library(AWS Builder Center), [Timeouts, retries, and backoff with jitter](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter), 2019-12-05
