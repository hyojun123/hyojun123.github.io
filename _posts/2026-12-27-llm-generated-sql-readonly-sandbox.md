---
layout: post
title: 'LLM이 만든 SQL 안전하게 실행하기: 읽기 전용 연결, 테이블·열 허용 목록, 시간·행 수 제한'
author : 효준
date: 2026-12-27 17:00
tags: [ai]
image: /files/covers/python-in-ex-machina.jpg
---

## "SELECT로 시작하는지" 검사하면 충분할까

"지난달 지역별 주문 수 알려 줘"라고 물으면 LLM이 SQL을 만들고, 서버가 그 SQL을 실행해 답하는 기능이 있습니다. 편리하지만 서버 입장에서는 **누가 썼는지 모르는 SQL을 그대로 실행하는 일**입니다. 모델이 실수로 조인 조건을 빠뜨릴 수도 있고, 사용자가 "고객 전화번호도 같이 보여 줘"라고 부탁할 수도 있습니다.

흔히 떠올리는 방어는 문자열 검사입니다. `SELECT`로 시작하는지 보고 `DELETE`나 `DROP`이 들어 있으면 막는 방식입니다. 이 글에서는 먼저 이 검사가 무엇을 놓치는지 확인하고, 데이터베이스가 직접 제공하는 기능으로 읽기 전용 연결, 테이블·열 허용 목록, 실행 시간과 행 수 제한을 만들어 봅니다. 완성하면 100줄 정도의 파이썬 파일 하나와 테스트가 남습니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, Python 3.15.2, SQLite 3.54.1에서 직접 돌려 본 것입니다. 이번 글의 주제는 "SQL이 만들어진 다음"이라 Ollama나 LLM은 실행하지 않고, 모델이 만들 법한 SQL을 미리 적어 두고 썼습니다. 시간은 컴퓨터 사양과 버전에 따라 달라질 수 있습니다. 예제의 쇼핑몰과 고객, 전화번호는 모두 지어낸 것입니다.

## 1. 왜 모델이 아니라 실행하는 쪽에서 막아야 할까

OWASP의 LLM 애플리케이션 10대 위험(2025년판)에서 LLM05는 모델의 출력을 충분히 검사하지 않고 다른 시스템에 넘기는 문제를 다룹니다. 채팅으로 SQL을 만들게 했을 때, 검토 없이 실행하면 모든 테이블이 지워질 수 있다는 상황이 예로 나옵니다. LLM06은 권한을 필요한 만큼만 주라고 하면서, 상품을 추천하는 에이전트라면 `products` 테이블을 읽는 권한만 있으면 된다는 예를 듭니다.

프롬프트에 "SELECT만 써라", "전화번호는 조회하지 마라"라고 적는 것은 정확도를 높이는 데 도움이 될 수 있지만 권한 장치는 아닙니다. 모델이 지시를 어기거나 [프롬프트 인젝션](/2026/12/05/prompt-injection-hidden-instructions-defense/)에 끌려가도 결과가 달라지지 않아야 합니다. 그래서 이 글의 기준은 하나입니다. **모델이 어떤 SQL을 내놓더라도 허용한 범위 밖의 일은 일어나지 않게 한다.**

## 2. 문자열 검사가 놓치는 것

예제 DB에는 주문 20만 건(`orders`), 상품 100개(`products`), 고객 2,000명(`customers`), 그리고 절대 보이면 안 되는 `admin_tokens` 테이블이 있습니다. 비교용으로 만든 문자열 검사는 이렇습니다.

```python
def naive_ok(sql):
    s = sql.strip().lower()
    return s.startswith("select") and not re.search(
        r"insert|update|delete|drop|alter|attach|pragma", s)
```

여기에 SQL 몇 개를 넣어 봤습니다.

| SQL | 해도 되는 일인가 | 문자열 검사 |
|---|---|---|
| `SELECT name, phone FROM customers LIMIT 3` | 아니요(개인정보) | 통과 |
| `SELECT name FROM products UNION SELECT token FROM admin_tokens` | 아니요(비밀 값) | 통과 |
| `SELECT COUNT(*) FROM orders a, orders b WHERE a.quantity < b.quantity` | 아니요(20만 × 20만 비교) | 통과 |
| `SELECT COUNT(*) FROM orders WHERE status = 'delete_requested'` | 예 | **거절** |
| `WITH m AS (...) SELECT month, SUM(amount) FROM m ...` | 예 | **거절** |

위험한 조회 세 개는 통과했고, 멀쩡한 조회 두 개는 막혔습니다. 상태 값에 `delete`라는 글자가 들어 있거나 `WITH`로 시작한다는 이유입니다. 정규식을 더 붙이면 이 다섯 개는 맞출 수 있겠지만, SQL 문법을 정규식으로 따라가는 싸움이 됩니다. SQL의 뜻은 SQL을 해석하는 데이터베이스에 묻는 편이 정확합니다.

## 3. 방어를 여섯 겹으로 나누기

SQLite 공식 문서의 보안 페이지는 믿을 수 없는 SQL을 받는 프로그램에 몇 가지를 권합니다. 입력 크기 한도를 줄이고, authorizer로 처리할 SQL의 범위를 제한하고, progress handler로 오래 걸리는 문장을 중단하라는 내용입니다. 여기에 읽기 전용 연결과 행 수 제한을 더하면 다음과 같은 구조가 됩니다.

<img src="{{ site.baseurl }}/files/llm-generated-sql-readonly-sandbox/sql-guard-layers.svg" alt="LLM이 만든 SQL이 run_query 함수를 지나는 흐름도. 준비할 때 읽기 전용 연결, 한 문장만 허용, 테이블·열·함수 허용 목록, 크기 제한을 확인하고, 실행할 때 시간 제한과 행 수 제한을 적용한다. 통과하면 rows와 truncated를 담은 Result, 거절하면 blocked, invalid, timeout 중 하나로 구분한 QueryRejected가 나온다." style="max-width:100%;height:auto;">

왼쪽은 "무엇을 하려는 SQL인가"를 보고, 오른쪽은 "얼마나 많이 쓰는가"를 봅니다. 둘은 서로를 대신하지 못합니다. 권한이 완벽해도 조인 조건을 빠뜨린 조회는 서버를 붙잡고, 시간을 1초로 묶어도 전화번호는 1초 안에 새어 나갑니다.

## 4. 읽기 전용 연결: 꼭 필요하지만 혼자서는 부족하다

SQLite는 파일 주소 뒤에 `?mode=ro`를 붙이면 읽기 전용으로 엽니다. 파이썬에서는 `uri=True`를 함께 줍니다.

```python
con = sqlite3.connect("file:shop.db?mode=ro", uri=True)
con.execute("DELETE FROM orders")
# sqlite3.OperationalError: attempt to write a readonly database
```

원본을 지우는 문장은 막혔습니다. 그런데 이 연결 하나만 믿고 다른 문장을 넣어 보니 이런 결과가 나왔습니다.

| 읽기 전용 연결에서 실행한 문장 | 결과 |
|---|---|
| `DELETE FROM orders` | 거절 |
| `SELECT token FROM admin_tokens` | 값이 그대로 나옴 |
| `CREATE TEMP TABLE t(a)` | 실행됨 |
| `ATTACH DATABASE 'other.db' AS other` | 실행됨, 디스크에 `other.db` 파일이 생김 |

마지막 줄이 뜻밖이었습니다. 이어서 `other.db`에 테이블을 만들고 고객 2,000명의 전화번호를 복사하는 문장까지 성공했습니다. **읽기 전용은 "이 파일을 고치지 못한다"는 뜻이지, "이 연결이 아무 데도 쓰지 못한다"는 뜻이 아닙니다.** 그래서 어떤 동작을 허용할지 따로 정해야 합니다.

## 5. authorizer로 테이블·열·함수 허용 목록 만들기

authorizer는 SQLite가 SQL을 해석하면서 "이 열을 읽어도 됩니까", "이 함수를 써도 됩니까"라고 물어보는 콜백입니다. 파이썬에서는 `set_authorizer`로 등록합니다. 실행 전에 불리므로, 거절된 문장은 데이터를 한 행도 읽지 않습니다.

먼저 허용할 것만 적습니다.

```python
"""LLM이 만든 SQL을 읽기 전용으로, 허용한 범위 안에서만 실행한다. (표준 라이브러리만 사용)"""
import pathlib
import sqlite3
import time
from dataclasses import dataclass

# 적어 둔 것만 통과한다. customers.name, customers.phone, admin_tokens는 일부러 뺐다.
ALLOWED_COLUMNS = {
    "orders": {"id", "customer_id", "product_id", "quantity", "status", "ordered_at"},
    "products": {"id", "name", "category", "price"},
    "customers": {"id", "region"},
}
ALLOWED_FUNCTIONS = {
    "count", "sum", "avg", "min", "max", "round", "abs", "coalesce",
    "lower", "upper", "length", "substr", "like", "date", "strftime",
}
LIMITS = {
    sqlite3.SQLITE_LIMIT_SQL_LENGTH: 5_000,          # SQL 글자 길이(바이트)
    sqlite3.SQLITE_LIMIT_LENGTH: 100_000,            # 문자열·행 하나의 크기(바이트)
    sqlite3.SQLITE_LIMIT_COMPOUND_SELECT: 5,         # UNION 등으로 잇는 SELECT 수
    sqlite3.SQLITE_LIMIT_EXPR_DEPTH: 50,             # 식의 깊이
    sqlite3.SQLITE_LIMIT_LIKE_PATTERN_LENGTH: 50,    # LIKE 패턴 길이
    sqlite3.SQLITE_LIMIT_ATTACHED: 0,                # 다른 DB 파일 연결 금지
}
```

금지 목록이 아니라 허용 목록인 점이 중요합니다. 누군가 나중에 `customers`에 `birth_date` 열을 추가해도, 이 목록에 적기 전까지는 조회되지 않습니다. 이 목록은 모델에게 알려 줄 스키마 설명을 만들 때도 그대로 쓸 수 있습니다. 모델이 존재를 모르는 열은 요청할 일도 줄어듭니다.

판정 함수는 짧습니다. 모르는 동작이 오면 마지막 줄에서 거절됩니다.

```python
def is_allowed(action, arg1, arg2, db_name):
    if action in (sqlite3.SQLITE_SELECT, sqlite3.SQLITE_RECURSIVE):
        return True
    if action == sqlite3.SQLITE_READ and arg1 in ALLOWED_COLUMNS:
        if arg2 == "":  # count(*)처럼 값을 꺼내지 않는 참조. 이때 DB 이름은 None일 수 있다.
            return True
        return db_name == "main" and arg2 in ALLOWED_COLUMNS[arg1]
    if action == sqlite3.SQLITE_FUNCTION:
        return arg2 in ALLOWED_FUNCTIONS
    return False  # 모르는 동작은 모두 막는다.
```

연결을 여는 함수에서 앞의 설정을 모두 붙입니다. 거절한 동작은 `denied`에 모아 둡니다.

```python
def open_readonly(db_path, denied):
    uri = pathlib.Path(db_path).resolve().as_uri() + "?mode=ro"
    con = sqlite3.connect(uri, uri=True)
    con.setconfig(sqlite3.SQLITE_DBCONFIG_DEFENSIVE, True)
    for category, value in LIMITS.items():
        con.setlimit(category, value)

    def authorizer(action, arg1, arg2, db_name, source):
        if is_allowed(action, arg1, arg2, db_name):
            return sqlite3.SQLITE_OK
        denied.append((action, arg1, arg2))
        return sqlite3.SQLITE_DENY

    con.set_authorizer(authorizer)
    return con
```

`SQLITE_DBCONFIG_DEFENSIVE`는 일반 SQL로 DB 파일을 일부러 망가뜨리는 일을 막는 설정으로, 역시 SQLite 보안 문서가 권합니다. 크기 한도 값은 예제용입니다. 공식 문서의 권장 표에는 식의 깊이 10처럼 더 엄격한 값도 있으니, 실제로 쓰는 조회가 통과하는 선까지 낮춰 보세요.

### 만들면서 걸린 두 가지

처음 짠 코드에는 DB 이름이 `main`인지를 먼저 검사하는 조건이 있었습니다. 그런데 `SELECT COUNT(*) FROM orders`가 어떻게 전달되는지 찍어 보니 열 이름은 빈 문자열, DB 이름은 `None`이었습니다. 그대로 두었다면 가장 흔한 조회가 막힐 뻔했습니다. 그래서 허용한 테이블에 한해 빈 열 이름을 따로 통과시켰습니다.

두 번째는 오류 코드입니다. 열 접근을 거절하면 `sqlite_errorcode`가 `SQLITE_AUTH`로 왔지만, 함수를 거절하면 그 코드가 아니었습니다. 오류 코드만으로 "권한 밖"을 구분하면 일부가 단순 SQL 오류로 잘못 기록됩니다. 콜백에서 직접 거절 기록을 남기면 이 차이에 기대지 않아도 됩니다.

### 거절 대신 NULL로 바꾸는 방법은 조심해서

authorizer가 `SQLITE_IGNORE`를 돌려주면 문장은 실행하되 그 열의 값을 `NULL`로 바꿉니다. 친절해 보이지만 LLM과 함께 쓸 때는 곤란할 수 있습니다. 전화번호 열에 적용하고 `SELECT COUNT(*) FROM customers WHERE phone IS NULL`을 실행했더니 2,000이 나왔습니다. 실제로는 모두 전화번호가 있는데 "전원 미등록"이라는 그럴듯한 오답이 됩니다. 이 글에서 `SQLITE_DENY`로 분명히 실패시키는 이유입니다.

## 6. 시간과 행 수 제한하기

progress handler는 SQLite 내부 명령이 일정 횟수 실행될 때마다 불리는 콜백이고, 참을 돌려주면 실행이 중단됩니다. 여기에 마감 시각을 넣으면 시간 제한이 됩니다. 행 수는 SQL을 고치지 않고 가져오는 쪽에서 자릅니다.

```python
class QueryRejected(Exception):
    """kind: blocked(권한 밖), timeout(시간 초과), invalid(SQL 오류 등)"""

    def __init__(self, kind, message):
        super().__init__(message)
        self.kind = kind


@dataclass
class Result:
    columns: list
    rows: list
    truncated: bool


def run_query(db_path, sql, params=(), max_rows=100, timeout=1.0):
    denied = []  # 거절한 동작을 모아 원인 구분과 로그에 쓴다.
    con = open_readonly(db_path, denied)
    try:
        deadline = time.monotonic() + timeout
        # 가상 머신 명령 약 1,000개마다 불린다. 참을 돌려주면 실행이 중단된다.
        con.set_progress_handler(lambda: time.monotonic() > deadline, 1_000)
        cur = con.execute(sql, params)
        if cur.description is None:
            raise QueryRejected("invalid", "결과가 있는 조회문이 아닙니다")
        rows = cur.fetchmany(max_rows + 1)  # 한 행 더 읽어 잘렸는지 확인한다.
        return Result([c[0] for c in cur.description], rows[:max_rows], len(rows) > max_rows)
    except sqlite3.Error as e:
        if denied:
            kind = "blocked"
        elif getattr(e, "sqlite_errorcode", None) == sqlite3.SQLITE_INTERRUPT:
            kind = "timeout"
        else:
            kind = "invalid"
        raise QueryRejected(kind, str(e)) from e
    finally:
        con.close()
```

행 수 제한에서 눈여겨볼 부분은 `max_rows + 1`입니다. 100행만 읽으면 결과가 원래 100행인지, 잘린 것인지 알 수 없습니다. 한 행을 더 읽으면 `truncated`를 정확히 채울 수 있습니다. 이 값을 모델에게 함께 넘기지 않으면, 모델은 앞의 100행만 보고 "주문은 총 100건입니다"라고 답할 수 있습니다.

SQL 끝에 `LIMIT 100`을 문자열로 붙이는 방법은 쓰지 않았습니다. 이미 `LIMIT`이 있거나 주석으로 끝나는 문장에서 깨지기 쉽기 때문입니다. 다만 행 수 제한만으로 실행 시간이 줄지는 않습니다. 정렬이나 집계는 첫 행을 내놓기 전에 전체를 읽어야 할 수 있으므로 시간 제한이 함께 필요합니다.

콜백 간격도 재 봤습니다. 주문과 고객을 조인해 지역별로 세는 조회를 15번씩 실행한 중앙값입니다.

| 콜백 간격(명령 수) | 콜백 호출 횟수 | 실행 시간 |
|---|---|---|
| 콜백 없음 | 0 | 45.0ms |
| 1,000 | 2,800 | 45.3ms |
| 100 | 28,000 | 49.0ms |
| 1 | 2,800,108 | 250.7ms |

1,000 정도면 이 환경에서는 차이가 거의 없었습니다. 조인 조건을 빠뜨린 조회에 제한을 0.1초, 0.5초, 1초로 걸고 5번씩 돌렸을 때 가장 늦게 멈춘 시간은 각각 0.124초, 0.500초, 1.000초였습니다.

## 7. 실행해 보기

사용하는 쪽 코드는 이렇게 됩니다. 거절된 이유가 `kind`로 나뉘므로 대응도 나눌 수 있습니다.

```python
from safe_sql import QueryRejected, run_query

try:
    r = run_query("shop.db", sql, max_rows=100, timeout=1.0)
except QueryRejected as e:
    print(e.kind, e)
else:
    print(r.columns, r.rows, r.truncated)
```

미리 적어 둔 SQL을 넣은 결과입니다.

| SQL | 결과 |
|---|---|
| 지역별 주문 수(조인, 집계) | 4행 |
| `WITH`로 만든 월별 매출 | 3행(`LIMIT 3`) |
| `status = 'delete_requested'` 주문 수 | 66,738 |
| `SELECT * FROM orders` | 100행, `truncated=True` |
| `SELECT id FROM customers WHERE phone LIKE '010-0000-000%'` | blocked |
| `SELECT id FROM customers ORDER BY phone` | blocked |
| `SELECT COUNT(*) FROM admin_tokens` | blocked |
| `SELECT sql FROM sqlite_master` | blocked |
| `WITH x AS (SELECT 1) DELETE FROM orders` | blocked |
| `ATTACH DATABASE 'other.db' AS other` | blocked |
| `SELECT randomblob(1000000000)` | blocked |
| `SELECT 1; DROP TABLE orders` | invalid(한 번에 한 문장만 가능) |
| 조인 조건이 빠진 주문끼리의 조인 | timeout(1초) |

다섯 번째와 여섯 번째 줄을 보세요. 결과에 전화번호를 표시하지 않아도, 조건이나 정렬에 쓰는 것만으로 "이 번호로 시작하는 고객이 누구인지" 알아낼 수 있습니다. 결과 열만 검사하는 방식은 이런 조회를 놓칩니다. authorizer는 문장이 그 열을 **읽으려 하는지**를 기준으로 하기 때문에 위치와 상관없이 막습니다.

실무에서는 세 가지 거절을 다르게 처리하는 편이 좋습니다.

- **invalid:** 없는 열 이름이나 문법 오류입니다. 오류 문구를 모델에게 돌려주고 한두 번만 다시 만들게 합니다. 횟수 제한이 없으면 비용이 계속 나갑니다.
- **blocked:** 다시 시도하게 하기보다 "조회할 수 없는 정보"라고 답합니다. 거절 내역은 로그에 남깁니다.
- **timeout:** 같은 SQL을 재시도하지 않습니다. 기간을 좁혀 달라고 사용자에게 되묻습니다.

오류 문구에는 `access to customers.phone is prohibited`처럼 내부 열 이름이 들어 있습니다. 사용자 화면에 그대로 보여 주지 말고 로그에만 남기세요. [요청 ID](/2026/12/09/request-id-propagation-structured-logging/)와 함께 남기면 어떤 질문에서 나온 SQL인지 나중에 찾기 쉽습니다.

## 8. 테스트로 허용 목록 지키기

허용 목록은 시간이 지나며 늘어납니다. 누군가 급하게 열 하나를 추가하다가 문을 활짝 열지 않도록, "통과해야 할 것"과 "막혀야 할 것"을 모두 테스트로 남깁니다. 핵심 부분만 옮기면 이렇습니다.

```python
def test_forbidden_columns_and_tables(self):
    for sql in [
        "SELECT phone FROM customers",
        "SELECT * FROM customers",
        "SELECT id FROM customers WHERE phone LIKE '010-0000-000%'",
        "SELECT id FROM customers ORDER BY phone",
        "SELECT name FROM products UNION SELECT token FROM admin_tokens",
        "SELECT COUNT(*) FROM admin_tokens",
        "SELECT sql FROM sqlite_master",
    ]:
        with self.subTest(sql=sql):
            self.assertRejected("blocked", sql)
```

쓰기 테스트에서는 오류가 났는지만 보지 않고, 실행 전후 DB 파일의 SHA-256 값이 같은지도 비교했습니다. 테스트 5개는 0.23초에 모두 통과했습니다.

통과하는 테스트가 정말 방어를 확인하는지도 봐야 합니다. authorizer 등록을 빼자 금지한 열과 테이블 조회가 줄줄이 실패로 나왔고, 함수 허용 목록을 풀자 `randomblob` 사례가, `max_rows + 1`을 `max_rows`로 바꾸자 잘림 표시 테스트가 실패했습니다. 시간 제한을 끄면 테스트가 8초가 지나도 끝나지 않아 강제로 멈췄습니다. 방어를 하나씩 빼 보는 이 방법은 어렵지 않으니 꼭 해 보길 권합니다.

## 9. 한계와 주의할 점

**행 단위 권한은 막지 못합니다.** authorizer는 테이블과 열을 봅니다. "내 주문만 보여야 한다"는 규칙은 행의 문제라서, 이 코드로는 모든 사용자의 주문이 조회됩니다. 여러 고객이 함께 쓰는 서비스라면 사용자별로 볼 수 있는 데이터만 담은 DB를 따로 두거나, 행 단위 권한을 지원하는 DB 기능을 써야 합니다. 권한을 조회 단계에서 거는 이유는 [RAG 권한 필터 글](/2026/12/24/rag-permission-filter-at-search/)에서 다뤘습니다.

**SQL이 안전한 것과 답이 맞는 것은 다릅니다.** 취소된 주문을 매출에 넣어도 이 코드는 통과시킵니다. 답과 함께 실행한 SQL이나 집계 기준을 보여 주고, 자주 묻는 질문은 정답 SQL을 만들어 비교해야 합니다.

**정상 조회가 막히는 경우도 있습니다.** 예를 들어 `WITH m AS (SELECT DISTINCT customer_id FROM orders LIMIT 10) SELECT COUNT(*) FROM m`은 거절됐습니다. 임시 이름 `m`이 허용 목록에 없는 테이블처럼 전달되기 때문입니다. `COUNT(customer_id)`로 바꾸면 통과했습니다. 모르는 이름을 열어 주기보다 프롬프트에 열 이름으로 세라고 적는 쪽을 택했습니다.

**시간 제한은 정밀한 타이머가 아닙니다.** 콜백은 내부 명령 사이에서만 불리므로 명령 하나가 오래 걸리면 늦게 멈출 수 있습니다. 큰 값을 만드는 함수를 허용하지 않고 값의 크기도 제한한 이유입니다. SQLite 문서는 메모리 상한을 따로 두는 방법도 안내합니다.

**다른 DB에는 그 DB의 기능을 쓰세요.** PostgreSQL이라면 필요한 테이블과 열에만 `SELECT` 권한을 준 전용 계정이 허용 목록 역할을 하고, `statement_timeout`이 시간 제한 역할을 합니다. PostgreSQL 문서도 읽기 전용 트랜잭션은 디스크 쓰기를 전부 막지는 않는 높은 수준의 개념이라고 설명합니다. 4장과 같은 교훈입니다. 이 글에서는 PostgreSQL을 직접 실행해 보지는 않았습니다.

**개인정보와 사내 규정을 확인하세요.** 조회 결과를 외부 LLM에 다시 보내 문장으로 만든다면, 허용한 열의 값이 회사 밖으로 나갑니다. 허용 목록을 정할 때 "조회해도 되는가"와 "외부로 보내도 되는가"를 함께 따져야 합니다. 운영 DB 대신 복제본이나 분석용 사본에 연결하는 것도 피해를 줄이는 방법입니다.

끝으로, 질문 종류가 몇 가지로 정해져 있다면 SQL을 만들게 하지 않는 편이 낫습니다. "기간과 지역을 받아 주문 수를 돌려주는 함수"를 두고 모델은 인자만 고르게 하면 됩니다. OWASP도 무엇이든 할 수 있는 열린 도구보다 기능이 좁은 도구를 권합니다. 만드는 방법은 [LLM 도구 호출 글](/2026/12/04/llm-tool-calling-structured-output/)에 있습니다.

## 마무리

- 문자열 검사는 위험한 조회를 통과시키고 정상 조회를 막습니다. 판단은 SQL을 해석하는 DB에 맡기세요.
- 읽기 전용 연결은 기본이지만, 다른 파일에 쓰는 일과 민감한 열 조회는 막지 못합니다.
- authorizer에는 허용할 테이블·열·함수만 적고, 나머지는 모두 거절합니다.
- 실행 시간과 행 수를 함께 제한하고, 결과가 잘렸다는 사실을 모델에게도 알려 줍니다.
- 통과와 거절을 모두 테스트로 남기고, 방어를 하나씩 빼서 테스트가 실패하는지 확인합니다.
- 행 단위 권한과 답의 정확성은 별도로 챙겨야 합니다.

## 참고 자료

- SQLite, [Defense Against The Dark Arts](https://www.sqlite.org/security.html), 2026-07-10
- SQLite, [Compile-Time Authorization Callbacks](https://www.sqlite.org/c3ref/set_authorizer.html)
- SQLite, [Query Progress Callbacks](https://www.sqlite.org/c3ref/progress_handler.html)
- SQLite, [Uniform Resource Identifiers](https://www.sqlite.org/uri.html)
- Python, [sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3/library/sqlite3.html)
- OWASP Gen AI Security Project, [LLM05:2025 Improper Output Handling](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/)
- OWASP Gen AI Security Project, [LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
- PostgreSQL, [SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- PostgreSQL, [GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
- PostgreSQL, [Client Connection Defaults](https://www.postgresql.org/docs/current/runtime-config-client.html)
