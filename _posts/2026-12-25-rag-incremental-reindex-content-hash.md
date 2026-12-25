---
layout: post
title: 'RAG 문서 재색인: 내용 해시로 바뀐 것만 반영하고 지운 문서 남기지 않기'
author : 효준
date: 2026-12-25 17:00
tags: [ai]
image: /files/covers/monad.jpg
---

## 규정은 바뀌었는데 챗봇은 옛 규정을 말한다면

사내 문서로 답하는 RAG 챗봇은 처음 색인할 때보다 그다음이 어렵습니다. 연차 규정이 "3일 전 신청"에서 "5일 전 신청"으로 바뀌고, 어떤 문서는 삭제됩니다. 색인을 함께 고치지 않으면 챗봇은 없어진 규정을 근거로 자신 있게 답합니다.

가장 쉬운 해결책은 매일 밤 전체를 지우고 다시 만드는 것입니다. 문서가 적으면 이 방법으로 충분합니다. 하지만 문서가 늘면 바뀌지 않은 글까지 매번 임베딩하느라 시간과 비용이 들고, 다시 만드는 동안 검색이 비지 않게 하는 장치도 필요합니다.

이 글에서는 문서 내용의 해시를 저장해 두고 **추가·수정·삭제된 문서만 골라 반영하는 방법**을 정리합니다. 지운 문서가 정말 검색되지 않는지 확인하는 테스트와, 문서 목록을 잘못 읽어 색인을 통째로 지우는 사고를 막는 장치도 함께 만듭니다.

<!--more-->

예제는 Apple M4 Pro(메모리 48GB) Mac에서 Python 3.15.2와 SQLite 3.54.1로 실행했습니다. 파이썬 표준 라이브러리만 썼고, Ollama와 모델은 쓰지 않았습니다. 임베딩 자리에는 호출한 조각 수를 세는 대역 함수를 넣었습니다. 문서는 모두 지어낸 것이며, 결과는 환경과 데이터에 따라 달라질 수 있습니다.

## 1. 넣기만 하면 옛 문장이 함께 나옵니다

먼저 흔한 실수부터 보겠습니다. 바뀐 문서를 다시 잘라 색인에 추가만 하고, 예전 조각은 지우지 않은 경우입니다. 연차 문서를 고치고 주차 문서를 원본에서 삭제한 뒤 검색해 봤습니다.

```text
연차 신청 사용일 →
  ('HR-01', '연차 신청은 사용일 3일 전까지 합니다.')
  ('HR-01', '연차 신청은 사용일 5일 전까지 합니다.')
  ('IT-01', '교체 신청은 IT 창구에서 받습니다.')
주차 →
  ('GA-01', '주차 등록은 총무 창구에서 합니다.')
```

같은 문서에서 나온 두 문장이 서로 다른 말을 하고, 옛 문장이 더 위에 있습니다. 삭제한 주차 문서도 그대로 검색됩니다. 이 근거를 받은 모델은 어느 쪽이 최신인지 알 방법이 없습니다.

관리형 서비스를 써도 삭제는 따로 확인해야 합니다. Amazon Bedrock 지식 기반 문서는 동기화할 때 삭제된 문서를 벡터 저장소에서도 제거한다고 설명합니다. 반면 Azure AI Search의 Blob 인덱서 문서는 변경 감지는 기본으로 되지만 삭제 감지는 그렇지 않으며, 남는 문서를 피하려면 소프트 삭제 전략을 쓰라고 안내합니다.

## 2. 문서마다 지문을 남겨 네 갈래로 나누기

방법은 단순합니다. 색인할 때 문서 내용으로 계산한 해시를 **지문**으로 저장합니다. 다음 실행 때 원본의 지문과 비교하면 모든 문서가 추가, 수정, 삭제, 그대로 중 하나로 나뉩니다.

<img src="{{ site.baseurl }}/files/rag-incremental-reindex-content-hash/sync-flow.svg" alt="원본 문서 목록에서 계산한 지문과 색인의 docs 표에 저장된 지문을 비교해, 색인에만 있으면 삭제, ID는 같고 지문이 다르면 수정, 원본에만 있으면 추가, 모두 같으면 그대로 두는 네 갈래로 나누는 흐름" style="max-width:100%;height:auto;">

라이브러리도 같은 원리를 씁니다. LlamaIndex의 문서 관리 기능은 `doc_id`와 문서 해시의 짝을 저장해 두고, 해시가 바뀌면 다시 처리하고 같으면 건너뜁니다. 이미 이런 라이브러리를 쓰고 있다면 직접 만들기보다 그 기능을 켜는 편이 낫습니다. 다만 무엇을 지문에 넣고 삭제를 어떻게 다룰지는 어느 쪽이든 직접 정해야 합니다.

### 저장할 표

```python
import hashlib, json, re, sqlite3, unicodedata

SPLIT_VERSION = "paragraph-v1"   # 자르는 방법을 바꾸면 올린다
EMBED_MODEL = "demo-embed-v1"    # 임베딩 모델을 바꾸면 고친다

SCHEMA = """
CREATE TABLE docs(doc_id TEXT PRIMARY KEY, title TEXT NOT NULL, fingerprint TEXT NOT NULL);
CREATE TABLE chunks(id INTEGER PRIMARY KEY, doc_id TEXT NOT NULL, seq INTEGER NOT NULL,
                    body TEXT NOT NULL, chunk_hash TEXT NOT NULL, vec BLOB NOT NULL);
CREATE INDEX chunks_doc ON chunks(doc_id);
CREATE VIRTUAL TABLE chunks_fts USING fts5(body);   -- rowid 는 chunks.id 와 같게 넣는다
"""
```

`docs`에는 문서별 지문을, `chunks`에는 조각 본문과 벡터를 넣습니다. `chunks_fts`는 SQLite의 전문 검색 기능인 FTS5 표입니다. 여기서는 삭제를 눈으로 확인하기 쉽도록 키워드로 검색합니다.

문서 ID는 제목이나 파일 경로보다 **바뀌지 않는 값**이 좋습니다. 경로를 ID로 쓰면 폴더만 옮겨도 삭제 1건과 추가 1건으로 잡혀 전부 다시 임베딩합니다. 위키의 페이지 번호나 문서 관리 시스템의 문서 번호가 있다면 그것을 쓰세요.

### 지문에 넣을 것

```python
def sha(*parts):
    raw = json.dumps(parts, ensure_ascii=False)
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()

def normalize(text):
    """눈에 보이지 않는 차이(한글 자모 분리, 줄바꿈 문자, 줄 끝 공백)만 없앤다."""
    text = unicodedata.normalize("NFC", text).replace("\r\n", "\n")
    return "\n".join(line.rstrip() for line in text.split("\n")).strip()

def split(text):
    return [p.strip() for p in re.split(r"\n{2,}", text) if p.strip()]

def fingerprint(doc):
    return sha(SPLIT_VERSION, EMBED_MODEL, doc["title"], normalize(doc["body"]))
```

본문만 해시하면 놓치는 변화가 있습니다. 지문에는 **색인 결과를 바꾸는 값을 모두** 넣어야 합니다.

| 지문에 넣을 값 | 빠뜨리면 생기는 일 |
|---|---|
| 본문 | 내용이 바뀌어도 모름 |
| 제목 등 함께 저장하는 정보 | 답변의 출처에 옛 제목이 표시됨 |
| 자르는 방법의 버전 | 방법을 바꿔도 옛 문서는 옛날 방식으로 잘려 있음 |
| 임베딩 모델 이름 | 서로 다른 모델의 벡터가 한 색인에 섞임 |

반대로 조회 수나 마지막으로 연 시각처럼 검색과 상관없는 값은 넣지 않습니다. 넣는 순간 거의 모든 문서가 매번 "수정됨"이 됩니다. 파일의 수정 시각도 내용이 그대로인데 바뀔 수 있으니 최종 판단은 내용 해시로 하는 편이 안전합니다.

`normalize`는 한글에서 특히 쓸모가 있습니다. 같은 "연차"라도 완성형으로 저장된 글과 자모가 나뉜 글은 화면에서는 같아 보여도 바이트가 다릅니다. 유니코드 NFC로 맞춘 뒤 해시하면 이런 차이로 다시 색인하지 않습니다. 띄어쓰기나 문장 부호까지 지우면 실제 수정도 놓칠 수 있으니 욕심내지 않는 것이 좋습니다.

## 3. 바뀐 것만 반영하기

### 비교하기

```python
def plan(con, source):
    """source: {doc_id: {"title": ..., "body": ...}} 형태의 원본 전체 목록"""
    old = dict(con.execute("SELECT doc_id, fingerprint FROM docs"))
    new = {doc_id: fingerprint(doc) for doc_id, doc in source.items()}
    return {
        "added": sorted(new.keys() - old.keys()),
        "changed": sorted(d for d in new.keys() & old.keys() if new[d] != old[d]),
        "deleted": sorted(old.keys() - new.keys()),
        "unchanged": sorted(d for d in new.keys() & old.keys() if new[d] == old[d]),
    }
```

`plan`은 읽기만 하고 아무것도 고치지 않습니다. 이렇게 나눠 두면 실제로 반영하기 전에 "추가 3, 수정 12, 삭제 1"처럼 계획만 먼저 출력해 볼 수 있습니다.

### 문서 하나를 바꾸기

```python
def remove_chunks(con, doc_id):
    con.execute("DELETE FROM chunks_fts WHERE rowid IN (SELECT id FROM chunks WHERE doc_id = ?)", (doc_id,))
    con.execute("DELETE FROM chunks WHERE doc_id = ?", (doc_id,))

def write_doc(con, doc_id, doc, embed):
    bodies = split(normalize(doc["body"]))
    hashes = [sha(EMBED_MODEL, b) for b in bodies]
    vecs = dict(con.execute("SELECT chunk_hash, vec FROM chunks WHERE doc_id = ?", (doc_id,)))
    todo = {h: b for h, b in zip(hashes, bodies) if h not in vecs}
    if todo:  # 느린 임베딩 호출은 트랜잭션 밖에서 끝낸다
        vecs.update(zip(todo, embed(list(todo.values()))))
    with con:  # 옛 조각 삭제와 새 조각 저장은 함께 성공하거나 함께 취소된다
        remove_chunks(con, doc_id)
        for seq, (body, h) in enumerate(zip(bodies, hashes)):
            rowid = con.execute(
                "INSERT INTO chunks(doc_id, seq, body, chunk_hash, vec) VALUES (?, ?, ?, ?, ?)",
                (doc_id, seq, body, h, vecs[h])).lastrowid
            con.execute("INSERT INTO chunks_fts(rowid, body) VALUES (?, ?)", (rowid, body))
        con.execute("INSERT INTO docs VALUES (?, ?, ?) ON CONFLICT(doc_id) DO UPDATE SET "
                    "title = excluded.title, fingerprint = excluded.fingerprint",
                    (doc_id, doc["title"], fingerprint(doc)))
```

여기에는 실무에서 챙길 점이 세 가지 들어 있습니다.

1. **조각에도 해시를 둡니다.** 문서가 바뀌어도 글자가 그대로인 조각은 저장해 둔 벡터를 다시 씁니다.
2. **임베딩을 먼저 끝내고 나서 저장합니다.** 외부 API를 기다리는 동안 트랜잭션을 열어 두지 않으려는 것입니다.
3. **지문은 조각과 같은 트랜잭션에서 저장합니다.** 지문만 먼저 저장하면 중간에 실패했을 때 "이미 반영됨"으로 남아, 다음 실행이 그 문서를 건너뜁니다.

파이썬 `sqlite3`의 `with con:`은 블록이 예외 없이 끝나면 커밋하고, 예외가 나면 롤백합니다. 벡터 DB가 따로 있어 한 트랜잭션으로 묶을 수 없다면 조각을 먼저 바꾸고 **지문을 맨 마지막에** 저장하세요. 중간에 끊겨도 다음 실행이 같은 문서를 다시 처리합니다.

### 전체를 맞추기

```python
class TooManyDeletes(RuntimeError):
    pass

def sync(con, source, embed, max_delete_ratio=0.2):
    p = plan(con, source)
    total = len(p["changed"]) + len(p["deleted"]) + len(p["unchanged"])
    if total and len(p["deleted"]) / total > max_delete_ratio:
        raise TooManyDeletes(f"색인된 {total}개 중 {len(p['deleted'])}개가 원본에 없습니다. 목록 수집부터 확인하세요.")
    with con:  # 삭제는 임베딩이 필요 없으니 가장 먼저 반영한다
        for doc_id in p["deleted"]:
            remove_chunks(con, doc_id)
            con.execute("DELETE FROM docs WHERE doc_id = ?", (doc_id,))
    for doc_id in p["added"] + p["changed"]:
        write_doc(con, doc_id, source[doc_id], embed)
    return p
```

삭제를 먼저 하는 데는 이유가 있습니다. 임베딩 서버가 멈춰 추가와 수정이 실패하더라도, 내려야 할 문서는 이미 검색에서 빠져 있습니다.

`max_delete_ratio`는 꼭 넣기를 권합니다. "원본에 없으면 삭제"라는 규칙은 원본 목록이 **완전할 때만** 맞습니다. 위키 API가 첫 페이지만 돌려주거나 폴더 연결이 끊겨 빈 목록이 오면, 멀쩡한 문서가 모두 삭제 대상이 됩니다. LangChain의 색인 API 문서도 `full` 정리 방식을 쓸 때는 로더가 일부가 아닌 전체 데이터를 돌려줘야 하며, 그러지 않으면 지우면 안 되는 문서까지 지워진다고 경고합니다.

기준값 0.2는 예제용입니다. 평소 삭제 건수를 보고 정하고, 정말 많이 지운 날에는 사람이 계획을 확인한 뒤 값을 높여 한 번만 실행하면 됩니다.

## 4. 실행 결과

가상의 문서 6개(조각 13개)로 상황을 차례로 만들어 실행했습니다.

```text
1. 첫 색인: 추가 6 수정 0 삭제 0 그대로 0 | 임베딩 13조각
2. 그대로 다시 실행: 추가 0 수정 0 삭제 0 그대로 6 | 임베딩 0조각
3. 줄바꿈·자모만 다름: 추가 0 수정 0 삭제 0 그대로 6 | 임베딩 0조각
4. 수정·추가·삭제: 추가 1 수정 1 삭제 1 그대로 4 | 임베딩 2조각
5. 제목만 수정: 추가 0 수정 1 삭제 0 그대로 5 | 임베딩 0조각
연차 신청 → [('HR-01', '연차 신청은 사용일 5일 전까지 합니다.')]
주차 → []
```

4번에서는 새 문서의 조각 1개와 연차 문서에서 바뀐 조각 1개만 임베딩했습니다. 5번은 제목만 바뀌어서 문서 기록은 새로 썼지만 임베딩 호출은 없었습니다. 옛 규정과 주차 문서도 검색 결과에서 사라졌습니다.

이어서 설정을 바꾸고, 마지막에는 문서 2개만 담긴 잘린 목록을 넣었습니다.

```text
6. 자르기 버전만 올림: 추가 0 수정 6 삭제 0 그대로 0 | 임베딩 0조각
7. 임베딩 모델 교체: 추가 0 수정 6 삭제 0 그대로 0 | 임베딩 12조각
8. 목록이 잘려 들어옴: 색인된 6개 중 4개가 원본에 없습니다. 목록 수집부터 확인하세요.
```

6번은 버전 이름만 올리고 자르는 코드는 그대로 두어서, 모든 문서를 다시 처리했지만 벡터는 전부 재사용했습니다. 7번처럼 모델 이름이 바뀌면 조각 해시도 달라져 12조각을 모두 새로 임베딩합니다. 8번에서는 아무것도 지우지 않고 멈췄습니다.

규모를 키워 문서 2,000개(조각 10,000개) 가운데 10개만 고쳐 보기도 했습니다. 시간은 메모리 DB에서 한 번 잰 값이며, 대역 함수를 썼으므로 실제 임베딩 시간은 들어 있지 않습니다.

| 상황 | 임베딩한 조각 | 비교·저장에 걸린 시간 |
|---|---|---|
| 처음 전체 색인 | 10,000 | 95ms |
| 10개 수정 | 10 | 8ms |
| 변경 없음 | 0 | 7ms |

2,000개를 모두 해시해 비교하는 데 10ms도 걸리지 않았습니다. 실제로는 원본을 읽어 오는 시간과 임베딩 시간이 대부분일 테니, 줄여야 할 것은 임베딩 호출 수입니다.

### 자르는 방법이 재사용량을 정합니다

조각 해시가 있어도 자르는 방법에 따라 효과가 크게 다릅니다. 문단 20개짜리 글의 맨 앞에 문단 하나를 넣고, 두 가지 방법으로 잘라 비교했습니다.

```text
문단으로 자르기: 전체 21조각 중 새로 임베딩 1조각
40자씩 자르기: 전체 21조각 중 새로 임베딩 21조각
```

글자 수로만 자르면 앞에 몇 글자만 들어가도 뒤쪽 경계가 모두 밀립니다. 문단이나 소제목처럼 글의 구조를 기준으로 먼저 자르면 바뀐 자리만 달라집니다. 조각 크기를 정하는 방법은 [RAG 청크 크기와 겹침 실험](/2026/12/02/rag-chunk-size-overlap/)에서 다뤘습니다.

## 5. 지운 문서가 정말 사라졌는지 확인하기

삭제는 실패해도 티가 나지 않습니다. 오류 없이 옛 문서가 계속 나올 뿐입니다. 그래서 테스트와 정기 점검을 둘 다 두는 편이 좋습니다.

먼저 확인에 쓸 연결 함수와 검색 함수입니다. 낱말마다 따옴표와 `*`를 붙여 "주차"로 "주차는"처럼 조사가 붙은 말도 찾습니다.

```python
def connect(path=":memory:"):
    con = sqlite3.connect(path)
    con.executescript(SCHEMA)
    return con

def search(con, question, k=5):
    query = " OR ".join(f'"{w}"*' for w in re.findall(r"\w+", question))
    if not query:
        return []
    return con.execute(
        "SELECT c.doc_id, c.body FROM chunks_fts JOIN chunks c ON c.id = chunks_fts.rowid "
        "WHERE chunks_fts MATCH ? ORDER BY bm25(chunks_fts), c.id LIMIT ?", (query, k)).fetchall()
```

이제 지운 문서가 나오지 않는지 테스트합니다. `r`은 지금까지의 코드를 모은 `reindex.py` 모듈입니다.

```python
def test_deleted_doc_is_not_searchable(self):
    self.assertTrue(r.search(self.con, "주차"))  # 지우기 전에는 나와야 의미 있는 테스트다
    del self.src["GA-01"]
    r.sync(self.con, self.src, self.embed)
    self.assertEqual(r.search(self.con, "주차"), [])
    self.assertEqual(r.audit(self.con, self.src), CLEAN)
```

첫 줄이 중요합니다. 지우기 전에 검색되는지 확인하지 않으면, 검색어가 틀려서 아무것도 안 나온 경우에도 테스트가 통과합니다. `audit`는 원본과 색인을 맞춰 보는 함수이고, `CLEAN`은 모든 항목이 비어 있거나 0인 정상 결과입니다.

```python
def audit(con, source):
    """원본과 색인을 맞춰 본다. 모두 비어 있거나 0이어야 정상이다."""
    p = plan(con, source)
    count = lambda sql: con.execute(sql).fetchone()[0]
    return {
        "missing": p["added"], "stale": p["changed"], "ghost": p["deleted"],
        "orphan_chunks": count("SELECT count(*) FROM chunks WHERE doc_id NOT IN (SELECT doc_id FROM docs)"),
        "orphan_fts": count("SELECT count(*) FROM chunks_fts WHERE rowid NOT IN (SELECT id FROM chunks)"),
        "chunks_without_fts": count("SELECT count(*) FROM chunks WHERE id NOT IN (SELECT rowid FROM chunks_fts)"),
    }
```

테스트가 제 역할을 하는지 보려고 `remove_chunks`에서 FTS 표를 지우는 줄을 일부러 뺐습니다. 이 상태에서도 "주차" 검색 결과는 비어 있었습니다. 검색 SQL이 `chunks`와 조인하면서 짝 없는 줄을 가려 준 덕분입니다. 하지만 `audit`는 `orphan_fts`가 2라고 알려 줬고, 테스트는 실패했습니다. **검색 결과만 봐서는 찌꺼기를 놓칠 수 있다**는 뜻입니다.

임베딩 서버가 응답하지 않는 상황도 시험했습니다. 삭제는 반영되고, 수정하려던 문서는 옛 내용으로 계속 검색되며, 다음 실행에서 정상으로 돌아왔습니다. 이를 포함해 테스트 5개가 모두 통과했습니다.

운영에서는 `audit`를 동기화와 별도로 하루 한 번 돌리고, 결과가 정상이 아니면 알림을 보내면 됩니다. 동기화 직후 `stale`이나 `ghost`가 남아 있다면 반영에 실패한 문서가 있다는 신호입니다.

## 6. 한계와 주의할 점

- **반영되기 전까지는 옛 내용이 나옵니다.** 한 시간마다 동기화하면 길게는 한 시간 넘게 옛 규정으로 답할 수 있습니다. 급히 내려야 하는 문서는 그 문서만 바로 지우는 경로를 따로 두세요.
- **동시에 두 번 실행하지 않습니다.** 이 예제에는 중복 실행을 막는 장치가 없습니다. 오래된 원본 목록을 든 작업이 나중에 끝나면 새 내용을 되돌릴 수 있습니다.
- **권한도 바뀝니다.** 본문이 그대로여도 볼 수 있는 사람이 달라질 수 있습니다. 권한은 지문과 별개로 원본에서 자주 가져오고, [검색할 때 권한으로 거르는 방법](/2026/12/24/rag-permission-filter-at-search/)과 함께 쓰세요.
- **답변 캐시도 확인하세요.** 색인에서 지워도 예전 답이 캐시에 남아 있으면 그대로 나갑니다. [LLM 응답 캐시](/2026/12/08/llm-response-cache-exact-semantic/)를 쓴다면 근거가 바뀔 때 캐시도 함께 무효가 되도록 설계해야 합니다.
- **검색에서 사라진 것과 완전히 지워진 것은 다릅니다.** SQLite 문서에 따르면 FTS5의 `secure-delete` 옵션을 켜야 삭제된 글의 색인 항목이 데이터베이스에서 실제로 제거됩니다. 파일에서 복구되는 것까지 막으려면 `PRAGMA secure_delete`도 켜야 합니다. 개인정보를 지워야 한다면 백업과 로그까지 포함해 사내 규정을 확인하세요.
- **외부 임베딩 API로 보내는 내용을 확인하세요.** 문서를 자동으로 수집하면 새로 올라온 민감한 문서도 그대로 전송될 수 있습니다. 수집할 범위를 먼저 정해 두는 것이 안전합니다.

임베딩 모델을 바꾸는 날에는 예제처럼 한 문서씩 고치지 않는 편이 좋습니다. 반영하는 동안 두 모델의 벡터가 섞여 거리를 비교할 수 없기 때문입니다. 새 색인을 따로 만들고, [검색 평가](/2026/12/03/rag-retrieval-recall-mrr/)로 품질을 확인한 뒤 한 번에 바꾸세요.

## 마무리

- 문서마다 내용 해시를 저장하면 추가, 수정, 삭제, 그대로를 구분할 수 있습니다.
- 지문에는 본문과 제목, 자르는 방법의 버전, 임베딩 모델 이름을 함께 넣습니다.
- 조각에도 해시를 두면 바뀐 조각만 임베딩합니다. 글의 구조대로 잘라야 효과가 큽니다.
- 옛 조각 삭제, 새 조각 저장, 지문 저장은 한 트랜잭션으로 묶습니다.
- 삭제 비율이 평소보다 크면 멈추고, 테스트와 정기 점검으로 남은 조각을 찾습니다.

이미 운영 중인 RAG가 있다면 최근에 삭제한 문서의 제목을 하나 골라 검색해 보세요. 그 문서가 나온다면 삭제 반영부터 고칠 차례입니다.

## 참고 자료

- LangChain, [langchain_core.indexing index 함수 레퍼런스](https://reference.langchain.com/python/langchain-core/indexing/api/index)
- LlamaIndex, [Ingestion Pipeline + Document Management](https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/)
- Amazon Web Services, [Sync your data with your Amazon Bedrock knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html)
- Microsoft Learn, [Changed and Deleted Blobs](https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-changed-deleted), 2026-11-17
- SQLite, [SQLite FTS5 Extension](https://www.sqlite.org/fts5.html), 2026-11-28
- Python, [sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3/library/sqlite3.html)
- Python, [unicodedata — Unicode Database](https://docs.python.org/3/library/unicodedata.html)
