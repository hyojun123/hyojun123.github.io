---
layout: post
title: 'RAG 문서 권한 처리: 볼 수 없는 문서를 검색할 때 거르고 테스트로 확인하기'
author : 효준
date: 2026-12-24 17:00
tags: [ai]
image: /files/covers/links.jpg
---

## 챗봇이 인사팀 문서를 읽어 준다면

사내 문서로 답하는 RAG 챗봇을 만들면 곧 이런 질문을 받게 됩니다. "인사팀만 보는 문서도 같이 색인했는데, 다른 팀 사람이 물어보면 어떻게 되나요?" 권한을 따로 처리하지 않았다면 답은 간단합니다. 검색에 걸린 문서는 누가 물었든 모델에 들어가고, 모델은 그 내용으로 답합니다.

시스템 프롬프트에 "권한이 없는 내용은 말하지 마세요"라고 적는 것으로는 막을 수 없습니다. 모델에 이미 들어간 글은 나올 수 있다고 봐야 합니다. 권한은 모델에 글을 넣기 전, **검색 단계에서 코드로** 지켜야 합니다.

이 글에서는 검색 SQL 안에 권한 조건을 넣는 방법, 검색한 뒤에 거르면 생기는 문제, 권한이 새지 않는지 테스트로 확인하는 방법을 정리합니다. 모델 없이 SQLite만으로 따라 할 수 있습니다.

<!--more-->

예제는 Apple M4 Pro(메모리 48GB) Mac에서 Python 3.15.2와 SQLite 3.54.1로 실행했습니다. 파이썬 표준 라이브러리만 쓰고, 검색까지만 다루므로 Ollama와 모델은 쓰지 않았습니다. 문서와 사람은 모두 지어낸 것이며, 결과는 환경과 데이터에 따라 달라질 수 있습니다.

## 1. 거르는 자리는 두 곳, 결과는 다릅니다

권한을 확인할 수 있는 자리는 크게 두 곳입니다.

- **검색한 뒤 거르기**: 전체 문서에서 상위 몇 개를 뽑고, 그중 볼 수 없는 것을 버립니다.
- **검색할 때 거르기**: 검색 조건에 권한을 함께 넣어, 볼 수 있는 문서 중에서 상위 몇 개를 뽑습니다.

앞의 방법은 기존 검색 코드에 `if` 한 줄만 더하면 되어 쉬워 보입니다. 하지만 상위 자리를 권한 없는 문서가 차지하면, 거르고 난 뒤 남는 것이 없습니다.

<img src="{{ site.baseurl }}/files/rag-permission-filter-at-search/filter-order.svg" alt="검색한 뒤 거르기는 상위 3개가 모두 인사팀 전용 문서라 권한으로 거르면 근거가 0개가 되고, 검색할 때 거르기는 볼 수 있는 문서 중에서 골라 급여 안내와 준 면담 기록 2개가 남는 흐름 비교" style="max-width:100%;height:auto;">

OWASP도 같은 방향을 권합니다. LLM 애플리케이션 위험 목록의 2026년판 LLM09 항목은 테넌트(고객사처럼 서로 나뉜 사용 단위) 범위를 검색 뒤의 필터가 아니라 **색인 질의 안에서** 강제하고, 서버에서 검증하라고 적고 있습니다. 화면에서 보낸 권한 범위는 통제 수단이 아니라는 점도 함께 짚습니다.

## 2. 권한을 표로 저장하기

필요한 표는 많지 않습니다. 사용자, 소속 그룹, 문서, 문서별 권한, 그리고 검색용 본문 조각입니다.

```sql
CREATE TABLE users  (id TEXT PRIMARY KEY, active INTEGER NOT NULL DEFAULT 1);
CREATE TABLE members(user_id TEXT NOT NULL, grp TEXT NOT NULL, PRIMARY KEY (user_id, grp));
CREATE TABLE docs   (id INTEGER PRIMARY KEY, title TEXT NOT NULL);
-- principal: 'all'(재직자 전체), 'group:hr', 'user:mina' 중 하나. 행이 없는 문서는 아무도 못 본다.
CREATE TABLE doc_acl(doc_id INTEGER NOT NULL REFERENCES docs(id), principal TEXT NOT NULL,
                     PRIMARY KEY (doc_id, principal));
CREATE VIRTUAL TABLE chunks USING fts5(body, doc_id UNINDEXED);
```

`doc_acl`의 `principal`은 "누가 볼 수 있는가"를 나타내는 이름표입니다. `group:hr`처럼 종류를 앞에 붙여 두면 `hr`이라는 사용자와 `hr`이라는 그룹이 섞이지 않습니다. `chunks`는 SQLite의 전문 검색 기능인 FTS5 표이고, `doc_id`에는 `UNINDEXED`를 붙여 검색 대상에서 뺐습니다.

이 구조에서 지킨 원칙은 두 가지입니다.

| 원칙 | 이유 |
|---|---|
| 권한 행이 없으면 아무도 못 봄 | 색인 작업이 권한을 빠뜨렸을 때 공개되지 않고 숨겨집니다 |
| 권한은 조각이 아니라 문서에 한 번만 저장 | 권한을 바꿀 때 한 곳만 고치면 모든 조각에 바로 적용됩니다 |

두 번째 원칙에는 예외가 있습니다. 대부분 공개해도 되지만 한 문단만 기밀인 문서라면 문서 단위 권한으로는 부족합니다. OWASP 2026년판은 이런 경우를 들어 조각 단위로 권한을 적용하라고 권합니다. 이 예제의 구조를 유지하려면 기밀 문단을 별도 문서로 나눠 색인하고 더 좁은 권한을 붙이면 됩니다.

## 3. 검색 SQL에 권한 조건 넣기

먼저 로그인한 사용자가 가진 이름표를 모읍니다. 퇴사자나 없는 사용자라면 한 줄도 나오지 않습니다.

```python
MINE = """
WITH mine(principal) AS (
    SELECT 'all'           FROM users WHERE id = :user AND active = 1
    UNION SELECT 'user:' || id FROM users WHERE id = :user AND active = 1
    UNION SELECT 'group:' || m.grp FROM members m JOIN users u ON u.id = m.user_id
          WHERE u.id = :user AND u.active = 1
)
"""
ALLOWED = "EXISTS (SELECT 1 FROM doc_acl a JOIN mine USING (principal) WHERE a.doc_id = d.id)"

SEARCH_SQL = MINE + f"""
SELECT c.rowid AS chunk_id, d.id AS doc_id, d.title, c.body
FROM chunks c JOIN docs d ON d.id = c.doc_id
WHERE chunks MATCH :query AND {ALLOWED}
ORDER BY bm25(chunks), c.rowid
LIMIT :k
"""
```

핵심은 `ALLOWED`가 `LIMIT`과 같은 질의에 있다는 점입니다. 권한 조건을 통과한 행만 정렬되고, 그중에서 `k`개가 잘립니다. `f` 문자열로 끼워 넣는 것은 코드에 고정된 조건뿐이고, 사용자 ID와 검색어는 `:user`, `:query` 자리 표시자로 넘깁니다. 파이썬 공식 문서도 SQL 주입을 막으려면 값을 문자열로 이어 붙이지 말고 자리 표시자를 쓰라고 안내합니다.

검색 함수는 짧습니다.

```python
def to_query(question):
    # 낱말을 따옴표로 감싸 FTS5 문법으로 해석되지 않게 하고, *로 조사가 붙은 낱말도 찾는다.
    return " OR ".join(f'"{w}"*' for w in re.findall(r"\w+", question))


def search(con, user, question, k=3):
    if not user:
        raise PermissionError("로그인한 사용자 없이 검색할 수 없습니다")
    query = to_query(question)
    if not query:
        return []
    return con.execute(SEARCH_SQL, {"user": user, "query": query, "k": k}).fetchall()
```

`user`를 선택 인자로 만들지 않은 것은 의도한 것입니다. `user=None`이면 전체를 검색하는 식의 편의 기능을 두면, 어딘가에서 값을 빠뜨렸을 때 모든 문서가 열립니다. 여기서는 빠뜨리면 오류가 납니다.

이 값을 **어디서 가져오는지**도 중요합니다. 서버가 로그인 세션에서 꺼낸 ID만 넣어야 합니다. 요청 본문에 적힌 사용자 ID나, 모델이 도구를 호출하면서 채운 인자를 그대로 쓰면 안 됩니다. 검색을 [도구 호출](/2026/12/04/llm-tool-calling-structured-output/)로 연결했다면 모델에는 `question`만 채우게 하고 `user`는 서버 코드가 붙이세요.

## 4. 두 방법을 나란히 돌려 보기

가상의 문서 44개를 넣었습니다. 인사팀 전용 "급여 조정안"이 40개, 재직자 모두가 보는 "급여 안내", 개발팀용 "배포 절차", 준과 인사팀만 보는 "준 면담 기록", 그리고 권한 행을 일부러 빠뜨린 문서가 하나씩입니다. 개발팀 `jun`이 "급여 조정"을 물었을 때 결과입니다.

| 방법 | 가져온 개수 | `jun`에게 남은 문서 |
|---|---|---|
| 검색한 뒤 거르기 | 3 | 없음 |
| 검색한 뒤 거르기 | 10 | 없음 |
| 검색한 뒤 거르기 | 30 | 없음 |
| 검색한 뒤 거르기 | 50 | 급여 안내, 준 면담 기록 |
| 검색할 때 거르기 | 최대 3 | 급여 안내, 준 면담 기록 |

볼 수 있는 문서가 두 개 있는데도, 검색한 뒤 거르면 30개를 가져올 때까지 하나도 남지 않았습니다. 50개를 가져오자 나온 것은 전체 문서가 44개뿐이기 때문입니다. "넉넉히 가져와서 거르자"는 방법은 권한 없는 문서가 늘어나면 다시 모자라게 됩니다.

이 문제는 사용자에게 "관련 문서가 없습니다"로 보입니다. 오류도 나지 않으니 검색 품질 문제로 오해하기 쉽습니다. [검색을 따로 평가할 때](/2026/12/03/rag-retrieval-recall-mrr/)도 권한이 다른 사용자별로 나눠 재야 이런 누락이 드러납니다.

같은 질문을 사용자별로 돌린 결과는 다음과 같습니다.

```text
mina   ['급여 조정안 01', '급여 조정안 02', '급여 조정안 03']
jun    ['급여 안내', '준 면담 기록']
old    []
nobody []
```

`old`는 인사팀 소속 기록이 남아 있는 퇴사자입니다. 그룹에서 빼는 일을 잊었더라도 `active` 조건에서 막힙니다.

## 5. 검색 말고도 막아야 할 곳

검색만 막으면 끝나지 않습니다. 같은 문서가 다른 길로 나갈 수 있습니다.

### 출처 링크

답변 아래에 붙인 출처를 누르면 문서가 열립니다. 이때도 같은 조건으로 다시 확인해야 합니다. 번호만 바꿔 다른 문서를 여는 일을 막기 위해서입니다. 조건을 새로 쓰지 않고 `ALLOWED`를 함께 쓰면 두 규칙이 어긋나지 않습니다.

```python
OPEN_SQL = MINE + f"SELECT d.id, d.title FROM docs d WHERE d.id = :doc AND {ALLOWED}"


def open_doc(con, user, doc_id):
    """답변의 출처 링크를 눌렀을 때도 같은 조건으로 다시 확인한다."""
    return con.execute(OPEN_SQL, {"user": user, "doc": doc_id}).fetchone()
```

결과가 없을 때는 "권한이 없습니다"보다 "문서를 찾을 수 없습니다"로 답하는 편이 안전합니다. 앞의 문구는 그 번호의 문서가 있다는 사실을 알려 줍니다.

### 응답 캐시

질문만으로 캐시 키를 만들면 인사팀이 받은 답을 다른 팀 사람이 그대로 받습니다. 검색을 먼저 하고, **모델에 실제로 넣을 근거**까지 키에 넣으면 이 문제를 피할 수 있습니다.

```python
def answer_cache_key(question, rows):
    """검색을 먼저 하고, 실제로 모델에 넣을 근거로 캐시 키를 만든다."""
    raw = repr((question, [(r["chunk_id"], r["body"]) for r in rows]))
    return hashlib.sha256(raw.encode()).hexdigest()
```

근거가 같은 사람끼리는 캐시를 나눠 쓰고, 권한이 바뀌어 근거가 달라지면 키도 달라집니다. 검색은 매번 해야 하지만 모델 호출은 아낄 수 있습니다. 실제 서비스에서는 모델 이름과 프롬프트 버전도 키에 넣어야 합니다. 캐시의 다른 함정은 [LLM 응답 캐시 글](/2026/12/08/llm-response-cache-exact-semantic/)에 정리해 두었습니다.

### 점수와 개수

문서를 숨겨도 점수가 흔적을 남길 수 있습니다. FTS5의 `bm25()`는 표 **전체** 행 수와 낱말이 나온 행 수로 점수를 계산합니다. 권한으로 거른 행도 이 계산에 들어갑니다. `jun`이 "명세서"를 검색했을 때 "급여 안내"의 점수를, 인사팀 전용 문서 수만 바꿔 가며 재 봤습니다.

| 인사팀 전용 문서 수 | "급여 안내" 점수 |
|---|---|
| 0 | -0.643 |
| 40 | -2.405 |
| 400 | -3.973 |

`jun`이 볼 수 있는 문서는 그대로인데 점수가 달라졌습니다. FTS5에서는 숫자가 작을수록 잘 맞는다는 뜻입니다. OWASP도 결과 개수, 점수 분포, 응답 시간으로 다른 테넌트 문서의 존재와 주제를 짐작할 수 있다고 설명합니다. 그러니 점수와 "권한이 없어 제외된 문서 N건" 같은 문구는 화면에 내보내지 마세요. 고객사끼리처럼 존재 자체를 숨겨야 한다면 색인을 따로 두는 편이 낫습니다.

## 6. 권한이 새지 않는지 테스트하기

권한 버그는 화면만 봐서는 잘 드러나지 않습니다. 문서가 더 나와도 오류가 나지 않기 때문입니다. 그래서 "누가 무엇을 볼 수 있는가"를 사람이 직접 적은 정답표를 만들고, 모든 사용자의 결과를 여기에 맞춰 봅니다.

```python
# 사람이 직접 적은 정답표. 검색 SQL을 재사용하지 않아야 같은 실수를 되풀이하지 않는다.
def may_read(user, title):
    if title == "급여 안내":
        return user in ("mina", "jun")
    if title.startswith("급여 조정안"):
        return user == "mina"
    if title == "배포 절차":
        return user == "jun"
    if title == "준 면담 기록":
        return user in ("mina", "jun")
    return False  # 권한 누락 문서를 포함해 나머지는 아무도 못 본다
```

```python
    def test_every_user_sees_exactly_allowed_docs(self):
        everything = "급여 배포"  # 모든 문서에 걸리는 질문
        for user in ("mina", "jun", "old", "nobody"):
            with self.subTest(user=user):
                expected = {d["title"] for d in self.docs if may_read(user, d["title"])}
                self.assertEqual(self.titles(user, everything), expected)

    def test_revoke_takes_effect_on_next_search(self):
        self.assertIn("준 면담 기록", self.titles("jun", "면담"))
        self.con.execute("DELETE FROM doc_acl WHERE principal = 'user:jun'")
        self.assertNotIn("준 면담 기록", self.titles("jun", "면담"))
```

첫 테스트는 부분집합이 아니라 **정확히 같은지** 비교합니다. 그래야 새는 문서와 놓친 문서를 모두 잡습니다. 이 밖에 출처 열기, 그룹 탈퇴, 사용자 값 누락, 이상한 입력, 상위 자리 밀림, 캐시 키까지 모두 8개를 만들었고 전부 통과했습니다.

통과했다는 사실만으로는 부족합니다. 테스트가 정말 문제를 잡는지 보려고 SQL을 일부러 망가뜨려 봤습니다.

| 일부러 만든 실수 | 8개 중 실패한 테스트 |
|---|---|
| 권한 조건 삭제 | 7개 |
| 퇴사자 확인 삭제 | 2개 |
| 권한 행이 없는 문서를 공개로 취급 | 4개 |

세 가지 실수 모두 테스트에 걸렸습니다. 권한 코드를 고칠 일이 있다면 이렇게 조건을 한 번 빼 보고 테스트가 빨갛게 바뀌는지 확인해 두세요. 모델을 부르지 않으니 테스트가 빠르고, CI에서 매번 돌리기도 쉽습니다.

## 7. 다른 저장소를 쓴다면

원칙은 같고 조건을 넣는 자리만 다릅니다.

- **Azure AI Search**: 공식 문서는 색인에 그룹 ID를 담는 필드를 두고 `search.in` 함수로 거르는 방식을 안내합니다. 이때 권한 값은 단순한 문자열이며, 사용자를 인증하고 모든 질의에 필터를 붙이는 일은 애플리케이션 책임이라고 밝힙니다.
- **PostgreSQL**: 행 수준 보안(RLS)을 켜면 정책 조건이 사용자의 질의 조건보다 먼저 행마다 평가됩니다(정보를 흘리지 않는다고 표시된 leakproof 함수는 예외). 정책이 하나도 없으면 아무 행도 보이지 않습니다. 다만 슈퍼유저와 `BYPASSRLS` 역할은 정책을 항상 우회하고, 테이블 소유자도 보통 우회합니다. 앱이 소유자 계정으로 접속하고 있지 않은지 확인하세요.
- **pgvector**: 근사 색인을 여러 테넌트가 함께 쓰면 한 테넌트의 벡터가 다른 테넌트의 재현율과 속도에 영향을 줄 수 있다고 안내합니다. 테넌트를 분리하려면 목록 파티션이나 별도 테이블을 쓰라고 권합니다.

벡터 검색에서도 확인할 것은 같습니다. 필터를 넣었을 때 `k`개가 제대로 채워지는지, 권한이 좁은 사용자로 직접 재 보세요.

## 8. 한계와 주의할 점

- **원본과의 시차**: 이 예제는 권한표가 최신이라고 가정합니다. 위키나 드라이브의 권한을 복사해 온다면 복사 주기만큼 옛 권한이 남습니다. 회수는 추가보다 빨리 반영되게 하고, 민감한 문서는 열 때 원본 시스템에 다시 묻는 방법도 고려하세요.
- **이미 나간 답변**: 권한을 회수해도 예전 대화 기록에 남은 답변은 지워지지 않습니다. 대화 기록의 보관 기간과 열람 범위를 따로 정해야 합니다.
- **섞인 내용**: 공개 문서에 기밀을 붙여 넣었다면 권한 필터는 막지 못합니다. 외부 모델을 쓴다면 볼 권한이 있는 문서라도 밖으로 보내도 되는지 사내 규정을 확인하고, 필요하면 [개인정보를 가린 뒤](/2026/12/09/llm-pii-masking-regex-restore/) 보내세요.
- **숨은 지시**: 볼 수 있는 문서 안에 악의적인 지시가 들어 있는 문제는 권한과 별개입니다. [프롬프트 인젝션 글](/2026/12/05/prompt-injection-hidden-instructions-defense/)의 방어를 함께 적용해야 합니다.
- **성능**: 문서 44개로 동작만 확인했고 속도는 재지 않았습니다. 문서와 그룹이 많다면 실제 크기의 데이터로 실행 계획과 응답 시간을 확인하세요.

## 마무리

- 권한은 프롬프트가 아니라 검색 질의에서 지킵니다. 모델에는 볼 수 있는 글만 들어가야 합니다.
- 검색한 뒤 거르면 볼 수 있는 문서까지 놓칠 수 있습니다. 권한 조건을 `LIMIT`과 같은 질의에 넣으세요.
- 권한 정보가 없는 문서는 숨기고, 사용자 값이 없으면 오류를 냅니다.
- 출처 링크와 캐시에도 같은 규칙을 적용하고, 점수와 제외된 개수는 내보내지 않습니다.
- 정답표로 모든 사용자의 결과를 비교하고, 조건을 일부러 빼서 테스트가 실패하는지 확인합니다.

이미 운영 중인 RAG가 있다면 권한이 가장 좁은 계정으로 민감한 낱말을 몇 개 검색해 보는 것부터 시작해 보세요. 모델의 답이 아니라 **모델에 들어간 문서 목록**을 봐야 새는 곳이 보입니다.

## 참고 자료

- OWASP Gen AI Security Project, [LLM09:2026 Vector and Embedding Weaknesses](https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/)
- Microsoft Learn, [Security filters for trimming results](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search), 2026-11-23
- SQLite, [SQLite FTS5 Extension](https://www.sqlite.org/fts5.html), 2026-11-28
- PostgreSQL, [PostgreSQL 19 문서: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- pgvector, [pgvector README](https://github.com/pgvector/pgvector)
- Python, [sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3/library/sqlite3.html)
