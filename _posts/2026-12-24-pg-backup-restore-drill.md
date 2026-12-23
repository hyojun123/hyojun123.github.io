---
layout: post
title: 'PostgreSQL 백업 복구 연습: pg_dump 파일이 정말 복구되는지 pg_restore로 확인하는 점검표'
author : 효준
date: 2026-12-24 01:00
tags: [backend]
image: /files/covers/swiss-army-knife.jpg
---

## 백업 파일은 있는데 복구가 안 된다면

매일 밤 `pg_dump`가 돌고, 저장소에는 날짜별 파일이 쌓입니다. 작업은 늘 성공으로 표시됩니다. 그런데 그 파일로 DB를 되살려 본 적이 없다면, 아직 확인된 것은 "파일이 있다"는 사실뿐입니다.

GitLab이 공개한 2017년 1월 31일 장애 보고서에 이 상황이 그대로 나옵니다. 운영 데이터가 실수로 지워진 뒤 `pg_dump` 백업을 찾았지만 저장소는 비어 있었습니다. `pg_dump`와 DB의 메이저 버전이 달라 백업이 계속 실패했고, 실패 알림 메일은 수신 서버에서 거부되고 있었습니다. 복구 절차를 정기적으로 시험하지 않은 이유로는 담당자가 없었다는 점을 들었습니다.

이 글은 백업이 조용히 망가지는 경우를 재현하고, 복구부터 대조까지 스크립트 하나로 확인하는 방법을 정리합니다.

<!--more-->

글의 숫자는 노트북에서 Docker로 띄운 PostgreSQL 17.11(`public.ecr.aws/supabase/postgres:17.11.0.018` 이미지)로 잰 예제 결과이며, 실제 서비스의 수치가 아닙니다. 컨테이너 하나 안에 서버를 두 개 띄워 하나는 원본, 하나는 복구 연습용으로 썼습니다. 데이터는 가짜 쇼핑몰 DB로 고객 20만 건, 주문 약 150만 건, 주문 상품 약 450만 건이고 크기는 787MB입니다.

## 1. 왜 복구해 봐야만 알 수 있나

Google SRE 책의 데이터 무결성 장은 사람들이 원하는 것은 백업이 아니라 복구라고 말합니다. 그리고 복구 과정을 평소 운영의 일부로 계속 시험하고, 복구가 성공했다는 신호가 끊기면 알림이 울리게 하라고 권합니다. 최근에 성공했더라도 그 뒤에 일부가 망가질 수 있기 때문입니다.

`pg_dump` 백업이 망가지는 지점은 크게 세 곳입니다.

- **만들 때:** 명령은 실패했는데 스크립트가 성공으로 처리합니다.
- **보관할 때:** 업로드가 끊기거나 디스크가 차서 파일이 잘립니다.
- **되돌릴 때:** 파일은 멀쩡한데 새 서버에 역할이 없거나, 원본 데이터가 제약 조건을 어기고 있습니다.

앞의 두 가지는 파일을 잘 살피면 어느 정도 찾을 수 있습니다. 세 번째는 실제로 복구해 보기 전에는 드러나지 않습니다.

## 2. 조용한 실패 재현하기

### 파이프가 실패를 가린다

백업을 바로 압축하려고 파이프를 쓰는 경우가 많습니다. 다른 세션이 테이블을 잠근 상태를 만들고 `pg_dump`가 1초만 기다리다 실패하게 했습니다.

```bash
pg_dump --lock-wait-timeout=1s shop | gzip > shop.sql.gz
echo $?
```

`pg_dump`는 오류로 끝났지만 종료 코드는 **0**이었고, 20바이트짜리 파일이 남았습니다. 셸은 파이프의 마지막 명령인 `gzip`의 결과만 돌려주기 때문입니다. 맨 앞에 `set -o pipefail`을 넣으니 종료 코드가 1로 바뀌었습니다. `-Fc`나 `-Fd` 형식은 `pg_dump`가 직접 압축하므로 파이프 자체가 필요 없습니다.

### 잘린 파일도 목록은 나온다

이번에는 정상 백업 파일을 앞에서부터 60%만 남기고 잘랐습니다.

| 확인 방법 | 종료 코드 | 잘린 것을 찾았나 |
|---|---|---|
| `pg_restore -l cut.dump` (목록 보기) | 0 | 아니요 |
| `pg_restore -f /dev/null cut.dump` (끝까지 읽기) | 1 | 예 |
| `psql -f cut.sql` (일반 SQL 파일 복구) | 0 | 화면에 오류만 출력 |

`pg_restore -l`이 보여 주는 목차는 이 파일의 앞부분에 있어서, 뒤쪽 데이터가 없어도 정상으로 보입니다. `-f /dev/null`은 DB 없이 파일 전체를 SQL로 풀어 버리는 방법입니다. 정상 백업에서도 0.8초면 끝나므로 백업 직후 검사로 쓰기 좋습니다.

가장 위험한 것은 세 번째입니다. `psql`은 오류가 나도 다음 문장을 계속 실행하고 종료 코드 0으로 끝났습니다. 복구된 DB를 보니 고객 20만 건은 있었지만 주문과 주문 상품은 0건, 인덱스도 0개였습니다. SQL 파일을 복구할 때는 `ON_ERROR_STOP`을 켜고 `-1`로 전체를 한 트랜잭션에 묶어야 합니다.

```bash
psql -X -v ON_ERROR_STOP=1 -1 -d shop_restore -f shop.sql
```

### 건수는 맞는데 외래 키가 없다

파일이 온전해도 문제가 남습니다. 원본에서 `session_replication_role = replica`로 트리거를 끈 채 주문 12건을 지웠습니다. 외래 키 검사는 트리거로 동작하므로, 주문이 없는 주문 상품 36건이 남습니다. 원본의 외래 키는 여전히 "검증됨"(`convalidated = t`)으로 표시됩니다.

이 DB를 백업해 역할이 없는 새 서버에 기본 옵션으로 복구했습니다.

```text
pg_restore: error: ... insert or update on table "order_items" violates foreign key constraint
DETAIL:  Key (order_id)=(1) is not present in table "orders".
pg_restore: error: ... role "shop_owner" does not exist
pg_restore: error: ... role "shop_app" does not exist
pg_restore: warning: errors ignored on restore: 13
```

(반복되는 줄은 줄였습니다.) `pg_restore`는 기본적으로 오류를 만나도 계속하고 마지막에 개수만 알려 줍니다. 종료 코드는 1이었지만 DB는 쓸 수 있어 보이는 상태로 남았습니다. 원본과 비교한 결과는 이렇습니다.

| 항목 | 원본과 비교 |
|---|---|
| 테이블별 건수와 내용 | 모두 같음 |
| 인덱스 6개 | 모두 같음 |
| 주문 상품 → 주문 외래 키 | **없음** |
| 테이블·시퀀스 소유자 | `shop_owner` 대신 `postgres` |
| 앱 역할의 권한 | **없음** |

건수만 세었다면 성공으로 판단했을 결과입니다. 실제로는 앱이 쓰던 역할과 권한이 없고, 앞으로 잘못된 주문 상품이 들어와도 막지 못합니다.

## 3. 해결: 백업할 때 대조표를 함께 만든다

복구한 DB가 맞는지 판단하려면 비교할 기준이 있어야 합니다. 그런데 운영 DB는 백업하는 동안에도 계속 바뀝니다. 나중에 원본의 건수를 세면 정상 백업도 틀린 것처럼 보입니다.

그래서 백업과 **같은 스냅샷**에서 대조표를 만듭니다. PostgreSQL은 `pg_export_snapshot()`으로 트랜잭션이 보는 시점을 내보낼 수 있고, `pg_dump --snapshot`은 그 시점을 그대로 씁니다.

<img src="{{ site.baseurl }}/files/pg-backup-restore-drill/restore-drill-flow.svg" alt="복구 연습 흐름도. 원본 서버에서 스냅샷 하나로 pg_dump와 manifest.sql을 실행해 shop.dir과 manifest.txt를 만들고 pg_dumpall로 globals.sql을 만든다. 연습용 서버에서는 역할을 만들고 pg_restore로 복구한 뒤 같은 manifest.sql을 실행해 diff로 대조한다." style="max-width:100%;height:auto;">

### 백업 스크립트

`psql` 안에서 트랜잭션을 연 채로 `pg_dump`를 실행합니다. 내보낸 스냅샷은 그 트랜잭션이 끝나기 전까지만 쓸 수 있기 때문입니다.

```sql
-- backup.sql
\setenv BACKUP_DIR :dir
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT pg_export_snapshot() AS snap \gset
\setenv SNAP :snap
\! pg_dump -Fd -j 4 --snapshot="$SNAP" -f "$BACKUP_DIR/shop.dir" shop
\if :SHELL_ERROR
  DO $$ BEGIN RAISE EXCEPTION 'pg_dump 실패'; END $$;
\endif
\o :dir/manifest.txt
\i /lab/manifest.sql
\o
COMMIT;
```

```bash
set -euo pipefail
DIR=/backup/20261224; mkdir -p "$DIR"
psql -X -q -v ON_ERROR_STOP=1 -v dir="$DIR" -d shop -f backup.sql
pg_dumpall --globals-only --no-role-passwords > "$DIR/globals.sql"
```

`\!`로 실행한 명령이 실패해도 `psql`은 멈추지 않습니다. 그래서 `SHELL_ERROR`를 보고 직접 예외를 냅니다. 이미 있는 폴더에 백업하도록 해서 `pg_dump`를 일부러 실패시키니 종료 코드 3으로 끝났습니다.

`globals.sql`이 따로 필요한 이유는 `pg_dump`가 DB 하나만 다루기 때문입니다. 역할과 테이블스페이스는 서버 전체에 속하므로 `pg_dumpall --globals-only`로 받습니다. `--no-role-passwords`를 쓰면 비밀번호가 파일에 남지 않는 대신, 복구한 뒤 비밀번호를 다시 설정해야 합니다.

### 대조표에 넣을 것

`manifest.sql`은 여섯 종류를 한 줄씩 출력합니다. 핵심인 앞부분은 테이블마다 건수와 내용 해시를 구하는 쿼리입니다.

```sql
SET timezone = 'UTC';
\pset format unaligned
\pset tuples_only on
SELECT format('SELECT %L, %L, count(*), coalesce(sum(hashtextextended(t::text, 0)), 0) FROM %s t',
              'rows', c.oid::regclass, c.oid::regclass)
FROM pg_class c
WHERE c.relkind = 'r' AND c.relnamespace = 'public'::regnamespace
ORDER BY c.relname \gexec

SELECT 'constraint', conrelid::regclass, conname, convalidated, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE connamespace = 'public'::regnamespace AND conrelid <> 0
ORDER BY conrelid::regclass::text, conname;
```

행마다 해시를 구해 더하므로 행의 순서가 달라도 결과가 같습니다. 행을 글자로 바꿔 계산하기 때문에 시간대 같은 출력 설정은 양쪽에서 똑같이 맞춰야 합니다. 나머지 네 종류는 컬럼(형식, `NOT NULL`), 인덱스 정의와 유효 여부, 시퀀스, 소유자와 권한입니다. 예제 DB에서는 모두 47줄이 나왔고, 만드는 데 0.7~0.8초 걸렸습니다.

### 시퀀스는 값이 같지 않아도 정상이다

처음에는 시퀀스의 현재 값도 그대로 비교했습니다. 초당 약 200건씩 주문을 넣으며 백업하니 건수와 해시는 모두 맞았는데 시퀀스만 어긋났습니다. 대조표에는 1501203, 복구한 DB에는 1500197로 나왔습니다.

시퀀스는 일반 테이블과 달리 트랜잭션의 스냅샷을 따르지 않고, 읽는 순간의 값을 보여 줍니다. `pg_dump`가 먼저 읽고 대조표가 나중에 읽었으니 그 사이 들어온 주문만큼 차이가 납니다. 그래서 값이 같은지 대신 **"시퀀스 값이 최대 id 이상인가"**를 확인하도록 바꿨습니다.

```sql
SELECT (SELECT last_value FROM orders_id_seq) >= coalesce(max(id), 0) FROM orders;
```

이 조건이 깨지면 복구 뒤 첫 `INSERT`부터 기본 키 중복 오류가 날 수 있습니다.

## 4. 복구 연습 스크립트

연습용 서버에서 돌리는 스크립트입니다. 어느 단계에서 멈췄는지와 걸린 시간을 남깁니다.

```bash
#!/bin/bash
set -euo pipefail
DIR=$1; DB=restore_drill; SECONDS=0
trap 'echo "복구 연습 실패: ${STEP:-준비} (${SECONDS}초)"; exit 1' ERR

STEP="백업 파일 끝까지 읽기"
pg_restore -f /dev/null "$DIR/shop.dir"

STEP="역할 만들기"
psql -X -q -d postgres -f "$DIR/globals.sql" 2>/dev/null

STEP="복구"
dropdb --if-exists "$DB" 2>/dev/null
createdb -T template0 "$DB"
pg_restore -d "$DB" -j 4 --exit-on-error "$DIR/shop.dir"
psql -X -q -d "$DB" -c 'ANALYZE'

STEP="원본과 대조"
psql -X -q -v ON_ERROR_STOP=1 -d "$DB" -f /lab/manifest.sql > "$DIR/restored.txt"
diff "$DIR/manifest.txt" "$DIR/restored.txt"

echo "복구 연습 성공: ${SECONDS}초, 대조 항목 $(wc -l < "$DIR/manifest.txt")개"
```

역할을 만들 때는 오류를 무시합니다. PostgreSQL 문서도 기본 관리자 역할은 "이미 있다"는 오류가 반드시 나며 무시해도 된다고 설명합니다. 정말로 빠진 역할이 있다면 다음 단계의 `--exit-on-error`가 잡아냅니다.

세 가지 백업에 같은 스크립트를 돌렸습니다. 정상 백업은 고아 행 36건을 정리한 뒤, 주문이 계속 들어오는 상태에서 만든 것입니다.

| 백업 | 멈춘 단계 | 종료 코드 | 걸린 시간 |
|---|---|---|---|
| 정상 백업 (3회) | 없음, 47개 항목 일치 | 0 | 5~6초 |
| 고아 행이 있는 백업 | 복구 | 1 | 3초 |
| 데이터 파일 하나가 잘린 백업 | 백업 파일 끝까지 읽기 | 1 | 1초 |

고아 행은 원본에서 찾아 고쳐야 합니다. 외래 키마다 부모가 없는 행을 세어 보면 됩니다.

```sql
SELECT count(*)
FROM order_items i
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.id = i.order_id);
```

## 5. 복구 시간도 함께 잰다

복구 연습의 두 번째 목적은 시간을 아는 것입니다. 장애가 났을 때 "언제 복구되나요?"에 답하려면 재 본 값이 있어야 합니다. 형식과 옵션을 바꿔 3번씩 쟀습니다.

| 백업 방법 | 백업 시간 | 크기 |
|---|---|---|
| 일반 SQL (압축 없음) | 1.0초 | 293MB |
| `-Fc` | 7.3초 | 125MB |
| `-Fd -j 4` | 6.3~6.5초 | 125MB |

| 복구 방법 | 복구 시간 |
|---|---|
| 일반 SQL, `psql -1` | 4.1초 |
| `-Fd`, `-j 1` | 4.2~5.1초 |
| `-Fd`, `-j 4` | 3.2~3.3초 |

작업을 4개로 늘려도 4배 빨라지지 않았습니다. `pg_dump`의 병렬 처리는 **테이블 단위**로 나뉘는데, 압축된 데이터의 약 87%가 `order_items` 하나에 몰려 있기 때문입니다. 큰 테이블 하나가 전체 시간을 정한다면 `-j`를 더 올려도 효과가 작습니다. `-j`는 `-1`(한 트랜잭션으로 복구)과 함께 쓸 수 없다는 점도 알아 두면 좋습니다.

### ANALYZE까지가 복구다

`pg_dump` 17의 백업에는 쿼리 계획에 쓰는 통계가 들어 있지 않습니다. 복구 직후와 `ANALYZE` 뒤에 같은 조인 쿼리를 3번씩 실행했습니다.

| 시점 | 실행 시간 | `orders`를 읽는 방법 |
|---|---|---|
| 복구 직후 | 148~153ms | 테이블 전체 읽기 |
| `ANALYZE` 뒤 | 3.3~5.1ms | 고객·날짜 인덱스 |

인덱스가 있어도 조건에 맞는 행이 적다는 사실을 몰라 쓰지 못한 것입니다. `ANALYZE` 자체는 0.15~0.16초로 끝났습니다. autovacuum이 나중에 통계를 채울 수 있지만, 그 전에 트래픽을 받으면 느린 계획으로 시작합니다. 서비스를 열기 전에 직접 실행하고, 이 시간도 복구 시간에 포함합니다.

## 6. 주의할 점과 한계

**연습용 서버를 반드시 분리합니다.** 스크립트에 `dropdb`가 있으므로 접속 주소를 잘못 넣으면 사고가 됩니다. 복구용 DB 이름을 운영과 다르게 고정하고, 운영 서버의 접속 정보는 이 작업에 주지 않는 편이 안전합니다. 연습용 DB에도 실제 고객 정보가 들어가니 접근 권한을 운영과 같은 수준으로 두고, 확인이 끝나면 지웁니다.

**테이블 하나만 되돌리면 빠지는 것이 있습니다.** `pg_restore -t orders`로 복구하니 종료 코드는 0이고 건수도 맞았지만, 기본 키와 외래 키가 없고 인덱스는 0개였습니다. 잘못 지운 데이터를 꺼낼 때는 이렇게 별도 DB에 복구한 뒤 필요한 행만 옮기고, 운영 테이블을 통째로 바꾸는 데 쓰지 않습니다.

**`pg_dump`로는 마지막 백업 시점까지만 돌아갑니다.** 하루 한 번 백업하면 최대 하루치 변경을 잃을 수 있습니다. 원하는 시점으로 돌아가야 한다면 파일 단위 백업과 WAL 보관을 함께 쓰는 PITR이 필요하며, `pg_dump` 결과는 여기에 쓸 수 없습니다.

**큰 테이블에서는 대조 비용이 커집니다.** 내용 해시는 테이블 전체를 읽습니다. 게다가 대조표를 만드는 동안 원본의 트랜잭션도 열려 있어 `VACUUM`이 죽은 행을 치우지 못합니다. 이 문제는 [대량 삭제 글](/2026/12/21/bulk-delete-partition/)에서 재현했습니다. 부담이 되면 큰 테이블은 건수나 최근 구간의 해시만 비교합니다.

**이 실험에서 확인하지 못한 것도 있습니다.** 두 서버가 같은 컴퓨터에 있어 백업 파일을 내려받는 시간이 빠졌습니다. 확장, 뷰, 함수, 트리거는 예제 DB에 없으므로 쓰고 있다면 대조표에 추가해야 합니다. 787MB에서 나온 시간을 운영 DB 크기에 비례해 늘려 추정하지 말고, 실제 백업으로 직접 재야 합니다.

## 7. 어떤 방법을 고를까

| 상황 | 추천 |
|---|---|
| 백업 직후 매번 | 종료 코드 확인 + `pg_restore -f /dev/null` |
| 정기 복구 연습 | 복구 + `ANALYZE` + 대조표 `diff` |
| SQL 파일로 복구 | `psql -v ON_ERROR_STOP=1 -1` |
| 큰 DB를 빨리 복구 | `-Fd` 백업 + `pg_restore -j` |
| 실패하면 아무것도 남기지 않기 | `pg_restore -1` |
| 원하는 시점으로 되돌리기 | 파일 단위 백업 + WAL 보관(PITR) |

연습 주기는 백업을 믿지 못한 채 지내도 되는 기간으로 정합니다. 사람이 기억해서 하는 대신 예약 작업으로 돌리고, 실행 시각은 [정각을 피해 분산](/2026/12/07/cron-batch-midnight-jitter/)합니다. 알림은 "실패했을 때"뿐 아니라 **"마지막 성공이 며칠 전인가"**를 기준으로도 겁니다. 작업이 아예 돌지 않거나 실패 메일이 막혀도 알 수 있기 때문입니다.

### 복구 연습 점검표

- [ ] 백업 명령이 실패하면 스크립트도 실패하는가 (`pipefail`, `SHELL_ERROR`)
- [ ] `pg_dump` 버전이 DB의 메이저 버전에 맞는가
- [ ] 백업 파일이 끝까지 읽히는가
- [ ] 역할이 없는 **빈 서버**에서 시작했는가
- [ ] `--exit-on-error`로 오류 없이 끝났는가
- [ ] 건수, 내용 해시, 제약 조건, 인덱스, 소유자, 권한이 대조표와 같은가
- [ ] 시퀀스 값이 최대 id 이상인가
- [ ] `ANALYZE`까지 포함한 시간을 기록했는가
- [ ] 담당자와 마지막 성공 날짜가 적혀 있는가

## 마무리

- 종료 코드 0과 파일의 존재는 백업이 쓸 만하다는 증거가 아닙니다. 파이프와 `psql` 기본 설정은 실패를 가립니다.
- `pg_restore -l`은 잘린 파일도 통과시켰습니다. 파일 검사에는 `pg_restore -f /dev/null`을 씁니다.
- **건수가 모두 맞아도 외래 키와 권한이 빠질 수 있습니다.** 구조까지 비교해야 합니다.
- 대조표는 `pg_dump`와 같은 스냅샷에서 만들고, 시퀀스는 최대 id 이상인지로 확인합니다.
- 복구 시간에는 `ANALYZE`와 대조 시간까지 넣고, 연습은 예약 작업으로 되풀이합니다.

## 참고 자료

- PostgreSQL, [pg_dump (17)](https://www.postgresql.org/docs/17/app-pgdump.html)
- PostgreSQL, [pg_restore (17)](https://www.postgresql.org/docs/17/app-pgrestore.html)
- PostgreSQL, [pg_dumpall (17)](https://www.postgresql.org/docs/17/app-pg-dumpall.html)
- PostgreSQL, [SQL Dump (17)](https://www.postgresql.org/docs/17/backup-dump.html)
- PostgreSQL, [Continuous Archiving and Point-in-Time Recovery (17)](https://www.postgresql.org/docs/17/continuous-archiving.html)
- PostgreSQL, [Snapshot Synchronization Functions (17)](https://www.postgresql.org/docs/17/functions-admin.html)
- PostgreSQL, [psql (17)](https://www.postgresql.org/docs/17/app-psql.html)
- PostgreSQL, [session_replication_role 설정 (17)](https://www.postgresql.org/docs/17/runtime-config-client.html)
- Google, [Site Reliability Engineering: Data Integrity](https://sre.google/sre-book/data-integrity/)
- GitLab, [Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/), 2017-02-10
