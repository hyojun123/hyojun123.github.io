---
layout: post
title: 'PostgreSQL 대량 삭제: 오래된 데이터 300만 건을 한 번에, 나눠서, 파티션으로 지워 본 결과'
author : 효준
date: 2026-12-21 01:00
tags: [backend]
image: /files/covers/offcuts.jpg
---

## DELETE 한 줄이면 될 것 같은데

로그, 알림 내역, 이벤트 기록은 계속 쌓입니다. 보관 기간을 정하고 지난 데이터를 지우기로 하면, 가장 먼저 떠오르는 방법은 `DELETE FROM events WHERE created_at < '...'` 한 줄입니다. 개발 DB에서는 금방 끝나니 문제가 없어 보입니다.

운영 DB에서는 세 가지가 달라집니다. 삭제가 끝날 때까지 **같은 행을 고치려는 요청이 기다리고**, 중간에 끊기면 **처음부터 다시** 해야 합니다. 다 지운 뒤에도 **디스크 사용량은 그대로**일 수 있습니다. 이 글은 같은 데이터를 한 번에 지우기, 나눠 지우기, 파티션 떼어 내기로 각각 지워 보고 고르는 기준을 정리합니다.

<!--more-->

글의 숫자는 노트북에서 Docker로 띄운 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018` 이미지)로 잰 예제 결과이며, 실제 서비스의 수치가 아닙니다. 조건마다 3번씩 돌려 범위로 적었습니다. 실험마다 조건을 같게 하려고 테스트 테이블의 autovacuum은 껐고, `VACUUM`은 직접 실행했습니다. 운영 DB에서는 autovacuum을 끄지 않아야 합니다.

## 1. DELETE는 행을 바로 치우지 않는다

PostgreSQL 문서는 `DELETE`가 행의 옛 버전을 즉시 없애지 않는다고 설명합니다. 다른 트랜잭션이 아직 그 행을 봐야 할 수 있기 때문입니다(MVCC). `DELETE`는 행에 "지워졌다"는 표시만 남기고, 실제 공간은 나중에 `VACUUM`이 정리합니다.

그래서 대량 삭제의 비용은 여러 곳에 나뉘어 나타납니다.

- **락:** 지운 행의 락은 트랜잭션이 끝날 때까지 유지됩니다. 트랜잭션이 길수록 같은 행을 고치려는 요청이 오래 기다립니다.
- **WAL:** 지운 행마다 변경 기록(WAL)이 남습니다. 복제본은 이 기록을 받아 다시 적용해야 합니다.
- **VACUUM:** 죽은 행과 그 행을 가리키던 인덱스 항목을 치우는 일이 뒤에 남습니다.

파티션을 쓰면 이야기가 달라집니다. 행을 하나씩 지우는 대신 그 기간의 **테이블을 통째로** 없애기 때문입니다. PostgreSQL 문서도 파티션을 `DROP TABLE`하거나 `DETACH PARTITION`하는 편이 대량 작업보다 훨씬 빠르고, 대량 `DELETE`가 일으키는 `VACUUM` 부담도 피한다고 설명합니다.

## 2. 실험 준비

`events` 테이블에 2025년 12월부터 2026년 11월까지 달마다 50만 건, 모두 600만 건을 넣었습니다. 이 중 2026년 6월 이전 데이터 300만 건을 지웁니다. 같은 데이터를 월별 파티션 12개로 나눈 `events_p`도 만들었습니다.

```sql
CREATE TABLE events_p (
  id bigint NOT NULL,
  user_id int NOT NULL,
  created_at timestamptz NOT NULL,
  payload text NOT NULL,
  touched int NOT NULL DEFAULT 0,
  PRIMARY KEY (id, created_at)            -- 파티션 키가 반드시 들어가야 한다
) PARTITION BY RANGE (created_at);
```

두 테이블 모두 `(created_at, id)`와 `user_id`에 인덱스가 있습니다. 삭제하는 동안 다른 세션이 아무 행이나 골라 고치는 짧은 `UPDATE`를 계속 보내, 운영 트래픽이 얼마나 기다리는지도 쟀습니다. 매번 원본 DB를 파일째 복사해 같은 상태에서 시작했습니다.

## 3. 결과: 총시간만 보면 나눠 지우기가 진다

| 방법 | 총시간 | 가장 긴 단계 | WAL | 다른 UPDATE 최대 대기 |
|---|---|---|---|---|
| 한 번에 DELETE | 1.4~1.5초 | 1.4~1.5초 | 657MB | 830~982ms |
| 1,000건씩 | 13.0~13.7초 | 30~49ms | 674MB | 27~58ms |
| 10,000건씩 | 4.4~4.5초 | 51~81ms | 664MB | 59~86ms |
| 100,000건씩 | 19.3~20.1초 | 744~796ms | 682~683MB | 53~438ms |
| 파티션 떼고 DROP | 0.03~0.04초 | 9~12ms | 0.4MB | 10~11ms |

"단계"는 트랜잭션 하나(나눠 지우기는 배치 하나, 파티션은 한 달치)를 뜻합니다. 표에서 볼 점은 네 가지입니다.

- **나눠 지우기는 빨라지려고 하는 일이 아닙니다.** 총시간은 1만 건씩 지울 때도 한 번에 지울 때의 약 3배였습니다. 대신 다른 `UPDATE`의 최대 대기가 1초 가까이에서 0.1초 아래로 줄었습니다.
- **WAL은 줄지 않습니다.** 지우는 행 수가 같으니 기록량도 거의 같고, 나누면 오히려 조금 늘었습니다. 나눠 지우기의 이점은 이 양을 **긴 시간에 펼칠 수 있다**는 데 있습니다.
- **배치가 크다고 빠르지 않습니다.** 10만 건씩 지우니 1천 건씩보다도 느렸습니다. 이유는 5장에서 다룹니다.
- **파티션은 다른 종류의 작업입니다.** 걸린 시간도 WAL도 지운 행 수를 거의 따라가지 않습니다.

이 실험은 삭제가 1.5초 만에 끝나는 작은 규모입니다. 한 번에 지우는 방식은 삭제 시간이 곧 최대 대기 시간이므로, 행이 많거나 디스크가 느리면 대기도 그만큼 길어집니다.

### 중간에 끊기면 차이가 더 크다

배포, 타임아웃, 장애로 삭제가 중간에 끊기는 상황도 만들었습니다. 두 방식을 0.7초 만에 멈췄습니다.

| 방법 | 남은 결과 | 그동안 쓴 WAL |
|---|---|---|
| 한 번에 DELETE | 0건 삭제 (모두 취소) | 387~400MB |
| 10,000건씩 | 57만~58만 건 삭제 유지 | 126~129MB |

한 번에 지우던 쪽은 WAL을 400MB 가까이 쓰고도 지워진 행이 없습니다. 나눠 지운 쪽은 커밋한 배치가 그대로 남으니 이어서 하면 됩니다. 몇 시간짜리 삭제라면 이 차이가 가장 중요할 수 있습니다.

## 4. 지웠는데 디스크가 그대로인 이유

같은 300만 건을 지운 뒤 크기를 쟀습니다. 앞은 테이블, 뒤는 인덱스입니다.

| 시점 | DELETE (일반 테이블) | 파티션 DROP |
|---|---|---|
| 지우기 전 | 902MB + 352MB | 902MB + 464MB |
| 지운 직후 | 902MB + 352MB | 451MB + 232MB |
| VACUUM 후 | 902MB + 352MB | 451MB + 232MB |

`DELETE`한 테이블은 절반을 지우고 `VACUUM`까지 했는데도 파일 크기가 1MB도 줄지 않았습니다. 문서에 따르면 일반 `VACUUM`은 빈 공간을 **나중에 다시 쓸 수 있게 표시**할 뿐, 운영체제에 돌려주지 않습니다. 테이블 끝부분의 페이지가 통째로 비고 락을 쉽게 잡을 수 있을 때만 예외입니다. 오래된 데이터는 보통 테이블 앞쪽에 있으니 이 예외에 잘 걸리지 않습니다.

<img src="{{ site.baseurl }}/files/bulk-delete-partition/disk-after-delete.svg" alt="절반을 지운 뒤 테이블 파일 크기 비교. DELETE 직후에는 죽은 행이 남아 902MB, VACUUM 후에는 그 자리가 재사용 가능한 빈 공간이 되지만 여전히 902MB, 파티션을 DROP하면 파일이 사라져 451MB가 된다" style="max-width:100%;height:auto;">

그렇다고 `VACUUM`이 쓸모없는 것은 아닙니다. 삭제 뒤 새 데이터 250만 건을 넣어 보면 차이가 드러납니다.

| 삭제 후 VACUUM | 250만 건을 넣은 뒤 크기 |
|---|---|
| 안 함 | 1,277MB + 525MB |
| 함 | 902MB + 481MB |

`VACUUM`을 한 테이블은 빈자리를 다시 써서 902MB 그대로였고, 안 한 테이블은 375MB 더 커졌습니다. 매일 지우고 매일 쌓는 테이블이라면 파일이 줄지 않아도 크기가 일정하게 유지되니 대개 괜찮습니다.

**디스크를 실제로 돌려받아야 한다면** `VACUUM FULL`이 있습니다. 위 테이블에 실행하니 902MB + 481MB가 826MB + 323MB로 줄었고, 3.9~4.1초 걸렸습니다. 다만 테이블을 새로 쓰는 동안 `ACCESS EXCLUSIVE` 락을 잡아 조회까지 막고, 새 파일만큼 디스크 여유도 필요합니다. 서비스 중에 쉽게 쓸 방법은 아닙니다.

## 5. 나눠 지우기를 제대로 하는 법

PostgreSQL의 `DELETE`에는 `LIMIT`이 없습니다. 문서는 지울 행을 CTE에서 `LIMIT`으로 먼저 고른 뒤 조인해 지우는 방법을 안내합니다. 실험에서는 여기에 **마지막으로 지운 위치(커서)**를 더했습니다.

```sql
WITH batch AS (
  SELECT id, created_at FROM events
  WHERE created_at < '2026-06-01 00:00+00'
    AND (created_at, id) > (:last_created_at, :last_id)   -- 지난 배치가 끝난 곳부터
  ORDER BY created_at, id
  LIMIT 10000
), del AS (
  DELETE FROM events e USING batch b WHERE e.id = b.id
)
SELECT created_at, id FROM batch
ORDER BY created_at DESC, id DESC LIMIT 1;                -- 다음 배치의 시작점
```

첫 배치는 `('-infinity', 0)`에서 시작하고, 결과가 0행이면 끝냅니다. 문장 하나가 트랜잭션 하나가 되도록 **매번 커밋**해야 합니다. 전체를 `BEGIN`으로 감싸면 락이 끝까지 유지돼 나눈 의미가 사라집니다.

### 커서가 없으면 왜 느려지나

커서 조건을 빼고 "조건에 맞는 앞의 1만 건"만 되풀이해도 동작은 합니다. 그런데 이 방식은 매번 인덱스 맨 앞부터 읽으므로, **방금 지운 행들의 흔적**을 지나가야 합니다. 평소에는 PostgreSQL이 그 흔적을 어느 정도 치워 주지만, 오래된 트랜잭션이 열려 있으면 치울 수 없습니다.

그 상황을 만들려고 다른 세션에서 `REPEATABLE READ` 트랜잭션을 열어 둔 채 지웠습니다.

| 커서 | 오래된 트랜잭션 | 총시간 | 첫 10개 배치 평균 | 마지막 10개 배치 평균 |
|---|---|---|---|---|
| 없음 | 없음 | 5.4초 | 12ms | 31~33ms |
| 있음 | 없음 | 4.2초 | 12~13ms | 15~16ms |
| 없음 | **열려 있음** | **32.5~32.7초** | 13ms | **211~212ms** |
| 있음 | **열려 있음** | 3.4초 | 11ms | 11ms |

커서가 없고 오래된 트랜잭션이 열려 있으면 배치가 갈수록 느려져 끝에는 16배가 됐습니다. 커서를 쓴 쪽은 영향을 받지 않았습니다. [OFFSET 페이지네이션이 뒤로 갈수록 느려지는 문제](/2026/12/01/offset-keyset-pagination/)와 원리가 비슷합니다. 읽고 버리는 구간을 건너뛰는 것이 핵심입니다.

### 배치 크기는 실행 계획을 보고 정한다

10만 건씩 지울 때 느려진 이유는 `EXPLAIN`에 나왔습니다. 1만 건과 2만 건에서는 기본 키 인덱스로 행을 찾았지만, 5만 건과 10만 건에서는 계획이 바뀌었습니다.

```text
LIMIT 10000                                LIMIT 100000
Delete on events e                         Delete on events e
  ->  Nested Loop                            ->  Hash Join
        ->  Subquery Scan on b                     Hash Cond: (e.id = b.id)
        ->  Index Scan using events_pkey           ->  Seq Scan on events e
              Index Cond: (id = b.id)              ->  Hash
```

위는 계획에서 핵심 줄만 옮긴 것입니다. 지울 행이 많다고 판단하자 **배치마다 테이블 전체를 훑는** 계획을 고른 것입니다. 배치 30개면 전체 읽기도 30번입니다. 계획이 바뀌는 지점은 테이블 크기와 통계, 설정에 따라 다르니 1만 건을 정답으로 외우지 말고, 쓰려는 크기로 `EXPLAIN`을 먼저 확인하는 편이 안전합니다. 계획을 읽는 법은 [슬로우 쿼리 글](/2026/12/12/slow-query-explain-analyze-index/)에 정리했습니다.

### 운영에서 돌릴 때 더할 것

- **배치 사이 쉬기:** AWS의 RDS 복제 글은 원본에 쓰기가 몰리면 읽기 복제본이 뒤처진다며, 쓰기를 작은 묶음으로 나눠 여러 트랜잭션에 고르게 퍼뜨리라고 권합니다. 배치 사이에 짧게 쉬고, 복제 지연이 커지면 멈추게 만듭니다.
- **마지막에 한 번 더 확인:** 커서 방식은 이미 지나간 구간에 뒤늦게 들어온 옛 날짜의 행을 놓칩니다. 끝난 뒤 조건에 맞는 행이 남았는지 세고, 있으면 커서를 처음으로 돌려 한 번 더 돕니다.
- **외래 키 확인:** 다른 테이블이 이 테이블을 참조하면 행을 지울 때마다 참조하는 쪽을 찾아봅니다. 문서는 외래 키를 선언해도 참조하는 컬럼에 인덱스가 자동으로 생기지 않는다고 밝힙니다. 인덱스가 없으면 먼저 만듭니다.
- **실행 시각:** 정리 작업이 자정에 몰려 있다면 [배치 시각을 흩는 방법](/2026/12/07/cron-batch-midnight-jitter/)도 함께 봅니다.

## 6. 파티션을 떼어 낼 때 생기는 함정

0.04초라는 결과만 보면 `DROP TABLE` 한 줄로 끝날 것 같습니다. 그런데 문서는 파티션을 `DROP`할 때 **부모 테이블에 `ACCESS EXCLUSIVE` 락**이 필요하다고 알려 줍니다. 부모를 읽는 긴 조회가 하나라도 있으면 `DROP`은 그 조회를 기다립니다.

더 큰 문제는 그 뒤입니다. 기다리는 `DROP` 뒤로 **새로 들어온 조회까지 줄을 섭니다.** 부모 테이블을 읽는 트랜잭션을 5초 동안 열어 두고, 0.5초 뒤 가장 오래된 파티션을 없애 봤습니다. 그동안 지울 파티션과 상관없는 최근 데이터를 계속 조회했습니다.

| 방법 | 최근 데이터 조회 최대 시간 | 파티션 작업 |
|---|---|---|
| `DROP TABLE` | 4,015~4,024ms | 약 4.5초 기다린 뒤 성공 |
| `lock_timeout` 200ms + `DROP TABLE` | 6~7ms | 약 0.2초 뒤 실패, 재시도 필요 |
| `DETACH ... CONCURRENTLY` 후 `DROP` | 5~9ms | 약 4.5초 기다린 뒤 성공 |

<img src="{{ site.baseurl }}/files/bulk-delete-partition/drop-lock-queue.svg" alt="긴 조회가 열려 있을 때의 시간 흐름. DROP TABLE은 긴 조회를 기다리고 그 뒤에 온 최근 데이터 조회도 약 4초 기다린다. DETACH CONCURRENTLY는 자신만 기다리고 최근 데이터 조회는 10ms 안에 끝난다" style="max-width:100%;height:auto;">

`DETACH PARTITION ... CONCURRENTLY`는 더 약한 락(`SHARE UPDATE EXCLUSIVE`)을 씁니다. 자신은 똑같이 기다리지만 다른 조회를 막지 않았습니다. 떼어 낸 파티션은 독립된 테이블로 남으니, 백업하거나 집계한 다음 지울 수 있습니다.

```sql
ALTER TABLE events_p DETACH PARTITION events_p_202512 CONCURRENTLY;
-- 필요하면 여기서 pg_dump 나 COPY 로 보관한다
DROP TABLE events_p_202512;
```

제약도 있습니다. `CONCURRENTLY`는 트랜잭션 블록 안에서 쓸 수 없고, **기본(DEFAULT) 파티션이 있으면 쓸 수 없습니다.** 도중에 취소됐다면 `DETACH PARTITION ... FINALIZE`로 마무리합니다. 이 방법을 쓸 수 없다면 `lock_timeout`을 짧게 걸고 실패하면 다시 시도합니다. 같은 방식을 [스키마 변경 글](/2026/12/03/zero-downtime-schema-migration-expand-contract/)에서도 다뤘습니다.

## 7. 주의할 점과 한계

**파티션은 공짜가 아닙니다.** 파티션 테이블의 기본 키와 유니크 제약에는 파티션 키가 모두 들어가야 합니다. 예제에서도 기본 키가 `id`에서 `(id, created_at)`으로 바뀌었고, 인덱스 전체 크기도 352MB에서 464MB로 늘었습니다. `id`만으로 유일함을 보장하던 설계라면 여기서 걸립니다.

**이미 있는 테이블은 그대로 바꿀 수 없습니다.** 문서에 따르면 일반 테이블을 파티션 테이블로 전환하는 명령은 없고, 기존 테이블을 새 파티션 테이블의 파티션으로 붙이는 것은 가능합니다. 이전 작업이 필요하니 데이터가 커지기 전에 정하는 편이 쉽습니다. 다음 달 파티션을 미리 만드는 일도 자동화해야 합니다. AWS 블로그는 파티션 생성과 보관 기간이 지난 파티션 정리를 자동화하는 `pg_partman` 확장을 소개합니다.

**autovacuum은 큰 테이블에서 늦게 시작할 수 있습니다.** 기본값으로는 바뀌거나 지워진 행이 `50 + 전체 행 수 × 0.2`를 넘어야 돕니다. 600만 건이면 약 120만 건입니다. 대량으로 지운 직후에는 `VACUUM`을 직접 실행하거나, 테이블별로 기준을 낮춥니다.

```sql
ALTER TABLE events SET (autovacuum_vacuum_scale_factor = 0.02);
```

**오래된 트랜잭션은 VACUUM도 막습니다.** 5장의 오래된 트랜잭션이 열린 상태에서 `VACUUM VERBOSE`를 실행하니 죽은 행 300만 건이 `dead but not yet removable`로 나왔고, 한 건도 치우지 못했습니다. 지우기 전에 이런 세션이 있는지 확인합니다.

```sql
SELECT pid, state, xact_start, age(backend_xmin) AS xmin_age, left(query, 60) AS query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY age(backend_xmin) DESC;
```

**실험의 한계도 있습니다.** 복제본 없는 단일 인스턴스라 복제 지연은 재지 않았고, WAL 양만 비교했습니다. 외래 키와 트리거가 없는 테이블이며, 동시에 보낸 `UPDATE`도 한 세션뿐입니다. 절대 시간보다 방법 사이의 차이를 보는 용도로 읽어 주시면 됩니다.

## 8. 어떤 방법을 고를까

| 상황 | 추천 |
|---|---|
| 지울 행이 적고, 그 행을 고치는 요청이 없음 | 한 번에 `DELETE` |
| 이미 있는 큰 테이블에서 한 번 정리 | 커서로 나눠 지우기 + `VACUUM` |
| 기간이 아닌 조건으로 지움 (탈퇴 회원 등) | 커서로 나눠 지우기 |
| 기간마다 계속 지우는 로그·이벤트 | 날짜 파티션 + `DETACH CONCURRENTLY` 후 `DROP` |
| 테이블 전체를 비움 | `TRUNCATE` (이때도 `ACCESS EXCLUSIVE` 락) |

파티션을 나누는 단위는 보관 정책에 맞춥니다. "90일 보관"이라면 월별이나 일별로 나눠야 파티션 하나를 통째로 버릴 수 있습니다. 어느 방법이든 지운 데이터는 되돌리기 어려우니, 실행 전에 같은 조건으로 건수를 세고 백업이 있는지부터 확인합니다.

## 마무리

- 한 번에 지우기는 총시간이 짧지만, 그동안 같은 행을 고치는 요청이 기다리고 끊기면 처음으로 돌아갑니다.
- 나눠 지우기는 더 오래 걸리는 대신 **대기가 짧고 이어서 할 수 있습니다.** WAL이 줄지는 않습니다.
- 배치는 **커서로 이어 가고**, 크기는 `EXPLAIN`으로 확인해 정합니다.
- `DELETE`와 `VACUUM`을 해도 파일은 대개 줄지 않습니다. 빈자리를 다시 쓸 뿐입니다.
- 기간별로 계속 지울 데이터라면 파티션이 맞습니다. 떼어 낼 때는 `DETACH PARTITION ... CONCURRENTLY`로 락 대기열을 피합니다.

## 참고 자료

- PostgreSQL, [DELETE (17)](https://www.postgresql.org/docs/17/sql-delete.html)
- PostgreSQL, [Routine Vacuuming (17)](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- PostgreSQL, [Table Partitioning (17)](https://www.postgresql.org/docs/17/ddl-partitioning.html)
- PostgreSQL, [ALTER TABLE (17)](https://www.postgresql.org/docs/17/sql-altertable.html)
- PostgreSQL, [Automatic Vacuuming 설정 (17)](https://www.postgresql.org/docs/17/runtime-config-autovacuum.html)
- PostgreSQL, [Constraints (17)](https://www.postgresql.org/docs/17/ddl-constraints.html)
- AWS Database Blog, [Best practices for Amazon RDS PostgreSQL replication](https://aws.amazon.com/blogs/database/best-practices-for-amazon-rds-postgresql-replication/), 2019-07-30
- AWS Database Blog, [Archive and Purge Data for Amazon RDS for PostgreSQL and Amazon Aurora with PostgreSQL Compatibility using pg_partman and Amazon S3](https://aws.amazon.com/blogs/database/archive-and-purge-data-for-amazon-rds-for-postgresql-and-amazon-aurora-with-postgresql-compatibility-using-pg_partman-and-amazon-s3/), 2022-06-29
