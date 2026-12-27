---
layout: post
title: 'PostgreSQL VACUUM이 안 먹힐 때: 오래 열린 트랜잭션을 찾아 끊고 시간 제한 거는 법'
author : 효준
date: 2026-12-28 01:00
tags: [backend]
image: /files/covers/wcache-stat.png
---

## 지웠는데 테이블이 계속 커진다

작업 큐, 세션, 임시 데이터처럼 **넣고 지우기를 되풀이하는 테이블**은 행 수가 늘 비슷합니다. 그러니 파일 크기도 비슷하게 유지되어야 합니다. 그런데 어느 날부터 행 수는 그대로인데 테이블만 계속 커지고, 가장 오래된 행 하나를 찾는 간단한 쿼리까지 느려질 때가 있습니다. autovacuum은 켜져 있고, `VACUUM`을 직접 실행해도 오류 없이 끝나는데 달라지는 것이 없습니다.

이럴 때 먼저 의심할 것은 **커밋하지 않고 열어 둔 트랜잭션**입니다. 그 트랜잭션이 문제의 테이블을 한 번도 건드리지 않았더라도 정리를 막을 수 있습니다. 이 글은 PostgreSQL 17에서 이 상황을 재현하고, 원인 세션을 찾아 끊은 뒤, 시간 제한으로 다시 생기지 않게 하는 순서를 정리합니다.

<!--more-->

글의 숫자는 노트북에서 Docker로 띄운 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018` 이미지)로 잰 **예제 결과이며, 실제 서비스의 수치가 아닙니다.** 측정용 테이블은 autovacuum을 끄고 `VACUUM`을 직접 실행해 조건을 맞췄고, 조건마다 3번씩 돌렸습니다. 환경에 따라 값은 달라질 수 있습니다.

## 1. 왜 생기나: VACUUM에는 정리 기준선이 있다

PostgreSQL에서 `DELETE`나 `UPDATE`를 하면 행의 옛 버전이 파일에 남습니다. 먼저 시작한 다른 트랜잭션이 아직 그 버전을 봐야 할 수 있기 때문입니다. 아무도 볼 일이 없어진 옛 버전, 즉 죽은 행을 치워 자리를 다시 쓰게 하는 일이 `VACUUM`입니다.

그래서 `VACUUM`은 "이보다 먼저 지워진 행은 아무도 보지 않는다"는 기준선을 정하고, 그 앞쪽만 치웁니다. `VACUUM (VERBOSE)` 출력에는 이 값이 `removable cutoff`로 나옵니다. 오래 열린 트랜잭션이 있으면 기준선이 그 자리에 묶입니다. 그 뒤에 지워진 행은 이미 죽었어도 치우지 못하고 쌓입니다.

<img src="{{ site.baseurl }}/files/long-transaction-blocks-vacuum/vacuum-cutoff.svg" alt="시간 순서로 본 VACUUM의 정리 기준선. 오래 열린 트랜잭션이 notes 테이블을 UPDATE한 뒤 커밋 없이 대기하면 기준선이 그 시점에 묶인다. 그보다 앞선 삭제는 치울 수 있지만, 이후 jobs 테이블에서 5만 건씩 지운 행은 죽었어도 치울 수 없다." style="max-width:100%;height:auto;">

PostgreSQL 문서도 `idle_in_transaction_session_timeout`을 설명하면서 같은 점을 짚습니다. 중요한 잠금을 쥐고 있지 않더라도, 열린 트랜잭션은 자신에게만 보일 수 있는 최근의 죽은 행을 치우지 못하게 막습니다. 그래서 오래 놀고 있으면 테이블이 부풀 수 있다는 것입니다.

## 2. 재현: 10만 건짜리 테이블이 142MB가 되기까지

`jobs` 테이블에 200자짜리 내용을 가진 행 10만 건을 넣었습니다. 그다음 아래 한 바퀴를 10번 되풀이했습니다. 남는 행은 항상 10만 건입니다.

```sql
-- 새 작업 5만 건을 넣고, 오래된 5만 건을 지우고, 정리한다
INSERT INTO jobs (payload) SELECT repeat('x', 200) FROM generate_series(1, 50000);
DELETE FROM jobs WHERE id <= (SELECT max(id) FROM jobs) - 100000;
VACUUM (VERBOSE) jobs;
```

그동안 다른 세션 하나가 트랜잭션을 열어 두고 가만히 있게 했습니다. 이 세션은 `jobs`가 아니라 **전혀 다른 테이블인 `notes`만** 건드립니다. 무엇을 하고 멈췄는지에 따라 결과가 갈렸습니다.

| 열어 둔 트랜잭션 | 10바퀴 뒤 테이블 | 인덱스 | 남은 죽은 행 |
|---|---|---|---|
| 없음 | 36MB | 4MB | 0건 |
| `BEGIN`만 실행 | 36MB | 4MB | 0건 |
| READ COMMITTED에서 `SELECT`만 | 36MB | 4MB | 0건 |
| READ COMMITTED에서 `UPDATE` 1건 | **142MB** | **13MB** | **50만 건** |
| REPEATABLE READ에서 `SELECT`만 | **142MB** | **13MB** | **50만 건** |

세 번 모두 같은 크기가 나왔습니다. 막힌 두 조건에서는 한 바퀴마다 11~12MB씩 꾸준히 커졌고, 멈출 기미가 없었습니다. 막히지 않은 조건에서는 24~36MB 사이를 오갔습니다. 막힌 쪽의 `VACUUM`은 오류 없이 끝났지만 출력은 이랬습니다.

```
tuples: 0 removed, 600000 remain, 500000 are dead but not yet removable
```

**`dead but not yet removable`이 큰 숫자로 나오면 `VACUUM`이 안 돈 것이 아니라, 돌았는데 치울 수 없었다는 뜻입니다.** 이때는 autovacuum을 더 자주 돌게 조정해도 소용이 없습니다. 기준선을 붙잡은 쪽을 풀어야 합니다.

### 열어 두기만 해서는 막히지 않는 경우

"열린 트랜잭션은 모두 VACUUM을 막는다"고 알고 있었다면 표의 둘째, 셋째 줄이 뜻밖일 수 있습니다. 차이는 격리 수준과 쓰기 여부에서 나옵니다.

- **READ COMMITTED(기본값)에서 읽기만 한 경우:** 쿼리마다 스냅샷을 새로 잡습니다. 쿼리가 끝나고 쉬는 동안에는 붙잡은 스냅샷이 없었습니다. 실제로 `pg_stat_activity`의 `backend_xid`와 `backend_xmin`이 모두 비어 있었습니다.
- **쓰기를 한 경우:** 트랜잭션 번호(`backend_xid`)가 생기고, 끝날 때까지 유지됩니다.
- **REPEATABLE READ인 경우:** 첫 쿼리 때 잡은 스냅샷을 트랜잭션이 끝날 때까지 씁니다. 읽기만 해도 `backend_xmin`이 남습니다.

그렇다고 읽기만 하는 트랜잭션을 열어 둬도 된다는 뜻은 아닙니다. READ COMMITTED라도 **쿼리가 실행되는 동안에는** 스냅샷을 쥡니다. 한 시간짜리 집계 쿼리는 한 시간 동안 기준선을 묶을 수 있습니다. 또 열린 트랜잭션은 커넥션도 하나 차지합니다.

## 3. 쿼리는 얼마나 느려지나

디스크만 아까운 것이 아닙니다. 작업 큐에서 흔히 쓰는 "가장 오래된 행 하나" 쿼리를 재 봤습니다. 5번 실행한 중앙값이며, 범위는 세 번 돌린 결과입니다.

```sql
SELECT id FROM jobs ORDER BY id LIMIT 1;
```

| 상태 | 실행 시간 | 읽은 버퍼(8KB) |
|---|---|---|
| 막히지 않음 | 0.04~0.05ms | 4개 |
| 막힌 채 10바퀴 | 56.05~62.10ms | 16,522개 |
| 트랜잭션을 끝내고 `VACUUM` | 0.04ms | 4개 |

기본 키 인덱스를 타는데도 1,000배 넘게 느려졌습니다. 인덱스 맨 앞에 이미 지운 50만 건의 항목이 그대로 남아 있어, 살아 있는 첫 행을 만날 때까지 하나씩 확인하고 지나가야 하기 때문입니다. 결과는 한 행인데 버퍼를 16,522개, 약 129MB어치 읽었습니다.

실행 계획만 보면 인덱스를 잘 타고 있어 원인을 놓치기 쉽습니다. **결과 행 수에 비해 버퍼가 지나치게 많다면** 죽은 행을 의심해 볼 만합니다. 버퍼 읽는 법은 [슬로우 쿼리와 EXPLAIN ANALYZE 글]({{ site.baseurl }}/2026/12/12/slow-query-explain-analyze-index/)에 정리해 두었습니다.

## 4. 찾기: 기준선을 붙잡은 세션

`pg_stat_activity`에서 `backend_xid`나 `backend_xmin`이 있는 세션을 오래된 순서로 봅니다. PostgreSQL 문서도 두 값의 `age()`가 큰 행을 찾으라고 안내합니다.

```sql
SELECT pid, application_name, state,
       date_trunc('second', now() - xact_start)   AS tx_age,
       date_trunc('second', now() - state_change) AS state_age,
       age(backend_xid) AS xid_age, age(backend_xmin) AS xmin_age,
       left(query, 40) AS last_query
FROM pg_stat_activity
WHERE (backend_xid IS NOT NULL OR backend_xmin IS NOT NULL)
  AND pid <> pg_backend_pid()
ORDER BY greatest(age(backend_xid), age(backend_xmin)) DESC;
```

`UPDATE`를 하고 다른 `SELECT`를 하나 더 실행한 뒤 멈춘 세션은 이렇게 보였습니다.

```
 pid  | application_name |        state        |  tx_age  | state_age | xid_age | xmin_age |      last_query
------+------------------+---------------------+----------+-----------+---------+----------+----------------------
 9578 | batch-report     | idle in transaction | 00:00:02 | 00:00:02  |       2 |          | SELECT 'last query';
```

읽을 때 주의할 점이 세 가지 있습니다.

1. **`query`는 범인이 아니라 마지막 쿼리입니다.** `idle in transaction` 상태에서는 마지막으로 실행한 쿼리가 나옵니다. 위 예에서도 정작 트랜잭션 번호를 만든 `UPDATE`는 보이지 않습니다.
2. **`application_name`을 넣어 두면 찾기가 쉽습니다.** 서비스나 배치 이름을 접속 설정에 넣어 두지 않으면 `pid`만 보고 어느 코드인지 짐작해야 합니다.
3. **권한이 없으면 다른 세션의 값이 비어 보입니다.** 일반 사용자는 자기 역할의 세션만 자세히 볼 수 있습니다. 모니터링 계정에는 `pg_read_all_stats` 권한이 필요합니다.

### 세션이 아닌 것이 붙잡을 때

위 쿼리에 아무것도 없는데 `dead but not yet removable`이 계속 크다면 다른 곳을 봐야 합니다. 아래 세 가지는 이번에 재현하지 않았고, 공식 문서로 확인한 내용입니다.

| 원인 | 확인할 곳 |
|---|---|
| 커밋도 롤백도 안 된 준비된 트랜잭션(2단계 커밋) | `pg_prepared_xacts` |
| 멈추거나 밀린 복제 슬롯 | `pg_replication_slots`의 `xmin`, `catalog_xmin` |
| `hot_standby_feedback`을 켠 복제 서버의 긴 쿼리 | 복제 서버의 `pg_stat_activity` |

복제 슬롯은 쓰는 곳이 없는지 확인하기 전에 지우면 안 됩니다. 복제나 데이터 연동이 끊길 수 있습니다.

## 5. 끊기: cancel로는 안 풀리고 terminate로 풀린다

`idle in transaction` 세션에 두 함수를 차례로 써 봤습니다. 죽은 행 1,000건을 만들어 두고 매번 `VACUUM`을 실행했습니다.

| 실행한 함수 | 세션 상태 | `VACUUM` 결과 |
|---|---|---|
| 없음 | `idle in transaction` | 0건 정리, 1,000건 못 치움 |
| `pg_cancel_backend(pid)` | `idle in transaction` 그대로 | 0건 정리, 1,000건 못 치움 |
| `pg_terminate_backend(pid)` | 세션 사라짐 | **1,000건 모두 정리** |

`pg_cancel_backend`는 **지금 실행 중인 쿼리**를 취소하는 함수입니다. 쉬고 있는 세션에는 취소할 쿼리가 없습니다. 그런데도 함수는 `t`(성공)를 돌려주므로, 결과만 보고 해결됐다고 생각하기 쉽습니다. 반환값은 신호를 보냈다는 뜻일 뿐입니다.

`pg_terminate_backend`는 연결을 끊고, 커밋하지 않은 변경은 롤백됩니다. 예제에서도 `UPDATE`한 값이 원래대로 돌아갔습니다. 끊기 전에 그 세션이 무엇을 하던 중인지, 다시 실행해도 되는 작업인지 확인해야 합니다.

### 끊은 뒤 테이블 크기

원인을 끊고 `VACUUM`을 하면 쿼리 속도는 바로 돌아왔지만, 파일은 142MB 그대로였습니다. 일반 `VACUUM`은 빈자리를 다시 쓸 수 있게 표시할 뿐, 대부분의 경우 디스크를 운영체제에 돌려주지 않습니다.

그 상태로 넣고 지우기를 10바퀴 더 돌리니 36MB로 줄었습니다. 새 행이 앞쪽 빈자리를 채우면서 파일 끝이 통째로 비었고, `VACUUM`이 그 끝부분을 잘라 냈기 때문입니다. 다만 이것은 **오래된 행부터 순서대로 지우는 예제라서** 가능했던 일입니다. 오래 남는 행이 파일 끝에 하나라도 있으면 그 앞은 줄지 않습니다. 디스크를 꼭 돌려받아야 할 때의 방법은 [대량 삭제 글]({{ site.baseurl }}/2026/12/21/bulk-delete-partition/)에서 비교했습니다.

## 6. 막기: 시간 제한 두 가지

사람이 매번 찾아 끊을 수는 없으니 DB에 시간 제한을 걸어 둡니다. PostgreSQL 17에는 비슷해 보이지만 막는 대상이 다른 설정이 두 개 있습니다. 둘 다 기본값은 0, 즉 제한 없음입니다.

- **`idle_in_transaction_session_timeout`:** 트랜잭션을 연 채 **쉬는 시간**이 넘으면 세션을 끊습니다.
- **`transaction_timeout`:** 트랜잭션 **전체 시간**이 넘으면 세션을 끊습니다. PostgreSQL 17에서 추가됐습니다.

앞의 것을 2초, 뒤의 것을 4초로 두고 `UPDATE` 뒤의 행동을 바꿔 가며 확인했습니다.

| 설정 | 트랜잭션의 행동 | 결과 |
|---|---|---|
| idle 2초 | 약 4초 동안 쉼 | 끊김, 변경 롤백 |
| idle 2초 | 1초마다 짧은 쿼리, 총 6초 | **끊기지 않고 커밋** |
| idle 2초 | 5초 걸리는 쿼리 하나 | **끊기지 않고 커밋** |
| 전체 4초 | 1초마다 짧은 쿼리 | 끊김, 변경 롤백 |
| 전체 4초 | 5초 걸리는 쿼리 하나 | 끊김, 변경 롤백 |

쉬는 시간 제한만으로는 **반복문 안에서 쿼리를 계속 보내는 긴 트랜잭션**을 막지 못합니다. 쿼리를 보낼 때마다 쉬는 시간이 다시 0부터 시작하기 때문입니다. 배치에서 흔한 모양이라 전체 시간 제한이 함께 필요합니다.

### 역할별로 걸기

문서는 `transaction_timeout`을 `postgresql.conf`에 넣는 것을 권하지 않습니다. 모든 세션에 영향을 주기 때문입니다. 웹 요청을 처리하는 계정과 배치 계정을 나누고, 역할마다 다르게 거는 편이 안전합니다.

```sql
-- 웹 요청용 계정: 짧게 (값은 예시이며, 가장 긴 정상 트랜잭션보다 넉넉하게 잡는다)
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '30s';
ALTER ROLE app_user SET transaction_timeout = '60s';

-- 적용된 값 확인
SELECT rolconfig FROM pg_roles WHERE rolname = 'app_user';
```

```
{idle_in_transaction_session_timeout=30s,transaction_timeout=60s}
```

역할에 건 설정은 **새로 맺는 연결부터** 적용됩니다. 커넥션 풀이 이미 열어 둔 연결에는 바로 반영되지 않으니, 설정한 뒤 앱을 차례로 다시 시작하거나 풀의 연결을 교체해야 합니다.

`transaction_timeout`이 다른 제한보다 짧거나 같으면 더 긴 쪽은 무시된다는 점도 기억해 둘 만합니다. 전체 60초에 쉬는 시간 90초를 걸면 90초는 의미가 없습니다.

### 앱에서 준비할 것

시간 제한에 걸리면 쿼리 하나가 실패하는 것이 아니라 **연결 자체가 끊깁니다.** 예제에서 클라이언트가 받은 메시지는 이랬습니다.

```
FATAL:  terminating connection due to idle-in-transaction timeout
FATAL:  terminating connection due to transaction timeout
```

앱은 끊긴 연결을 풀에서 버리고, 트랜잭션을 처음부터 다시 할 수 있어야 합니다. 시간 제한은 마지막 안전장치이고, 근본적인 해결은 트랜잭션을 짧게 만드는 것입니다. 코드에서는 다음을 먼저 확인합니다.

- **오류가 났을 때도 `ROLLBACK`하는가.** 예외 처리에서 롤백을 빠뜨리고 연결을 풀에 돌려주면, 열린 트랜잭션이 풀 안에 남습니다.
- **트랜잭션 안에서 외부 API를 기다리지 않는가.** 상대가 느려진 만큼 트랜잭션도 길어집니다. 분리하는 방법은 [아웃박스 패턴 글]({{ site.baseurl }}/2026/12/14/transactional-outbox-external-api/)에서 다뤘습니다.
- **배치 전체를 트랜잭션 하나로 묶지 않았는가.** 나눠 커밋하면 기준선도 조금씩 앞으로 나아갑니다.
- **DB 도구에서 자동 커밋을 끈 채 창을 열어 두지 않았는가.** 운영 DB에서 손으로 `BEGIN`을 했다면 반드시 끝까지 마무리합니다.

## 7. 주의할 점과 한계

**시간 제한을 갑자기 짧게 걸면 정상 작업이 끊깁니다.** 먼저 `pg_stat_activity`를 주기적으로 기록해 정상 트랜잭션이 얼마나 걸리는지 보고, 그보다 넉넉한 값에서 시작해 줄이는 편이 안전합니다. 덤프, 마이그레이션, 긴 집계를 하는 계정은 따로 둡니다.

**`n_dead_tup`만으로는 원인을 알 수 없습니다.** `pg_stat_user_tables`의 이 값은 죽은 행의 추정치입니다. 많다는 사실은 알려 주지만, autovacuum이 아직 안 돈 것인지 돌았는데 못 치운 것인지는 구분해 주지 않습니다. `VACUUM (VERBOSE)`의 `dead but not yet removable`이 그 답을 줍니다.

**`VACUUM FULL`로 덮으려 하지 마세요.** 원인 트랜잭션이 살아 있는 동안에는 근본 문제가 그대로이고, `VACUUM FULL`은 테이블을 새로 쓰는 동안 읽기와 쓰기를 모두 막습니다. 원인을 끊는 것이 먼저입니다.

**예제는 실제보다 단순합니다.** 큐처럼 한쪽에서 넣고 반대쪽에서 지우는 테이블 하나로 쟀습니다. 갱신이 많거나 인덱스가 여러 개인 테이블에서는 커지는 속도와 느려지는 쿼리가 다를 수 있습니다.

## 8. 상황별로 무엇을 할까

| 상황 | 할 일 |
|---|---|
| 죽은 행은 많은데 `not yet removable`은 0에 가까움 | autovacuum이 늦게 도는 경우. 테이블별 기준값을 낮춘다 |
| `not yet removable`이 크고 `idle in transaction` 세션이 있음 | 작업 내용을 확인하고 `pg_terminate_backend` |
| `not yet removable`이 크고 `active`인 긴 쿼리가 있음 | 기다리거나 `pg_cancel_backend`로 쿼리 취소. 상태를 다시 확인 |
| 해당하는 세션이 없음 | 준비된 트랜잭션, 복제 슬롯, 복제 서버를 확인 |
| 쉬는 트랜잭션이 자꾸 생김 | `idle_in_transaction_session_timeout` + 롤백 누락 수정 |
| 쿼리를 계속 보내는 긴 배치 | 나눠 커밋 + 역할별 `transaction_timeout` |

알림은 두 가지만 걸어도 도움이 됩니다. 하나는 **가장 오래된 트랜잭션의 나이**이고, 다른 하나는 넣고 지우는 테이블의 **행 수 대비 크기**입니다. 앞의 것은 원인을, 뒤의 것은 결과를 보여 줍니다.

## 마무리

- 오래 열린 트랜잭션은 자신이 건드리지 않은 테이블의 정리까지 막습니다. 예제에서는 행 10만 건짜리 테이블이 36MB 대신 142MB가 됐습니다.
- `VACUUM (VERBOSE)`에서 **`dead but not yet removable`**이 크면 autovacuum 설정보다 붙잡은 쪽을 먼저 찾습니다.
- 기본 격리 수준에서 읽기만 하고 쉬는 트랜잭션은 막지 않았습니다. **쓰기를 했거나 REPEATABLE READ라면** 쉬는 동안에도 막습니다.
- 쉬는 세션에는 `pg_cancel_backend`가 듣지 않습니다. 내용을 확인한 뒤 `pg_terminate_backend`로 끊습니다.
- `idle_in_transaction_session_timeout`은 쉬는 시간만 봅니다. 계속 쿼리를 보내는 긴 트랜잭션에는 `transaction_timeout`이 필요합니다.

## 참고 자료

- PostgreSQL, [Routine Vacuuming (17)](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- PostgreSQL, [VACUUM (17)](https://www.postgresql.org/docs/17/sql-vacuum.html)
- PostgreSQL, [Client Connection Defaults: 시간 제한 설정 (17)](https://www.postgresql.org/docs/17/runtime-config-client.html)
- PostgreSQL, [Transaction Isolation (17)](https://www.postgresql.org/docs/17/transaction-iso.html)
- PostgreSQL, [The Cumulative Statistics System: pg_stat_activity (17)](https://www.postgresql.org/docs/17/monitoring-stats.html)
- PostgreSQL, [System Administration Functions (17)](https://www.postgresql.org/docs/17/functions-admin.html)
- PostgreSQL, [pg_replication_slots (17)](https://www.postgresql.org/docs/17/view-pg-replication-slots.html)
- PostgreSQL, [PREPARE TRANSACTION (17)](https://www.postgresql.org/docs/17/sql-prepare-transaction.html)
- PostgreSQL, [Replication 설정: hot_standby_feedback (17)](https://www.postgresql.org/docs/17/runtime-config-replication.html)
- PostgreSQL, [Release 17](https://www.postgresql.org/docs/17/release-17.html)
- AWS, [Resolving identifiable vacuum blockers in RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Autovacuum_Monitoring.Resolving_Identifiableblockers.html)
