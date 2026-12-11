---
layout: post
title: 'LLM 응답 캐시: 똑같은 질문 캐시와 비슷한 질문(의미) 캐시를 만들고 엉뚱한 답이 나오는 위험까지 확인하기'
author : 효준
date: 2026-12-08 17:00
tags: [ai]
image: /files/covers/index.jpg
---

## 같은 질문에 매번 모델을 불러야 할까

고객 문의 챗봇을 열어 보면 "반품은 며칠 안에 해야 하나요?" 같은 질문이 하루에도 수십 번 들어옵니다. 질문이 같다면 답도 같아도 되는데, 그때마다 모델을 부르면 시간과 자원(유료 API라면 비용)이 그대로 듭니다. 그래서 웹 개발에서 DB 결과를 캐시하듯, LLM 앞에도 **응답 캐시**를 두자는 생각이 자연스럽게 나옵니다.

이 글에서는 두 가지 캐시를 직접 만들어 봅니다. 글자까지 똑같은 질문만 재사용하는 **똑같은 질문 캐시(exact cache)**와, 임베딩으로 뜻이 비슷한 질문까지 재사용하는 **의미 캐시(semantic cache)**입니다. 의미 캐시는 적중률을 높여 주는 대신, 다른 질문에 엉뚱한 답을 돌려줄 수 있다는 위험이 있습니다. 실험으로 이 위험이 얼마나 쉽게 생기는지도 확인합니다.

[로컬 LLM 속도 재기](/2026/12/07/ollama-local-llm-speed-ttft-keep-alive/)에서 느린 구간을 나눠 봤다면, 이번 글은 아예 모델을 부르지 않는 방법입니다. 임베딩과 코사인 유사도가 처음이라면 [임베딩으로 비슷한 문의 찾기](/2026/12/01/embedding-cosine-similarity-similar-inquiries/)를, Ollama 설치가 처음이라면 [Ollama로 로컬 LLM 시작하기](/2026/11/24/ollama-local-llm-start/)를 먼저 보고 오세요.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac(macOS 26.6.2), Ollama 0.40.16, 대화 모델 `gemma3:1b`(Q4_K_M 양자화), 임베딩 모델 `nomic-embed-text`, 파이썬 3.14로 직접 돌려 본 것입니다. 별도 패키지 없이 표준 라이브러리 `urllib`로 Ollama API를 불렀습니다. 답변 내용, 유사도 점수, 시간은 모델·버전·실행할 때마다 달라질 수 있습니다.

## 1. 개념 정리: 응답 캐시와 프롬프트 캐싱은 다릅니다

이름이 비슷해서 헷갈리기 쉬운 것부터 정리하겠습니다. OpenAI와 Anthropic API에는 **프롬프트 캐싱(prompt caching)**이라는 기능이 있습니다. OpenAI 문서는 이 기능을 "같은 프롬프트 앞부분(prefix)을 공유하는 요청끼리 계산을 재사용하는 것"이라고 설명하고, 저장되는 것은 토큰이 아니라 모델 내부의 KV 상태라고 밝힙니다. 그리고 캐시가 맞아도 새로 들어온 입력은 처리해야 하고 **답은 새로 만든다**고 적혀 있습니다.

Anthropic 문서도 비슷합니다. `cache_control`로 지정한 지점까지의 앞부분을 저장해 두고, 다음 요청의 앞부분이 같으면 그 처리를 건너뛰어 시간과 비용을 줄입니다. 기본 유효 시간은 5분이고, 추가 비용을 내면 1시간짜리도 쓸 수 있습니다.

이 글에서 만드는 **응답 캐시**는 그보다 한 단계 바깥, 우리 애플리케이션 안에 있습니다. 질문을 받으면 먼저 캐시를 보고, 저장된 답이 있으면 모델을 아예 부르지 않고 그 답을 그대로 돌려줍니다.

<img src="{{ site.baseurl }}/files/llm-response-cache-exact-semantic/cache-flow.svg" alt="질문이 들어오면 모델·시스템 프롬프트·질문·옵션으로 만든 SHA-256 키로 똑같은 질문 캐시를 먼저 찾고, 없으면 임베딩 코사인 유사도가 임계값 이상인지 보는 의미 캐시를 찾는다. 어느 쪽이든 적중하면 저장된 답을 모델 호출 없이 돌려주고, 둘 다 없으면 LLM을 불러 새 답을 받아 캐시에 저장한다. 의미 캐시가 잘못 맞으면 반품 배송비 질문에 반품 기한 답이 나가는 위험도 함께 표시했다" style="max-width:100%;height:auto;">

| 구분 | 프롬프트 캐싱 | 응답 캐시(이 글) |
|---|---|---|
| 위치 | 모델 제공자 서버 | 내 애플리케이션 |
| 저장하는 것 | 프롬프트 앞부분의 계산 결과 | 완성된 답 문자열 |
| 모델 호출 | 매번 호출, 답은 새로 생성 | 캐시가 맞으면 호출하지 않음 |
| 잘못될 때 | 캐시가 안 맞아 느려질 뿐 | 틀린 답을 그대로 돌려줄 수 있음 |

마지막 줄이 이 글의 핵심입니다. 프롬프트 캐싱은 실패해도 답이 틀려지지 않지만, 응답 캐시는 잘못 맞으면 **사용자가 틀린 답을 받습니다.**

## 2. 실험 준비

예제는 가상의 온라인 서점 '책바다'의 안내 챗봇입니다. 실제 회사와는 관계없는, 이 글을 위해 지어낸 규칙입니다. 시스템 프롬프트에 배송·무료 배송·반품·고객센터 규칙을 넣고, 그 규칙만 근거로 답하게 했습니다.

```text
- 배송: 결제 후 2~3일(영업일) 안에 도착한다. 해외 배송은 하지 않는다.
- 무료 배송: 주문 금액 2만 원 이상이면 무료, 미만이면 배송비 3,000원.
- 반품: 받은 날부터 7일 안에 신청할 수 있다. 단순 변심 반품의 왕복 배송비 6,000원은 고객이 낸다.
- 고객센터: 평일 오전 10시~오후 6시. 주말과 공휴일은 쉰다.
```

모델은 시리즈에서 써 온 두 개를 그대로 씁니다. 아직 없다면 먼저 내려받습니다.

```bash
ollama pull gemma3:1b
ollama pull nomic-embed-text
```

공통 코드(`common.py`)는 Ollama의 `/api/chat`과 `/api/embed`를 부르는 함수 두 개입니다. Ollama 문서 기준으로 `/api/embed`는 `input`에 문자열 하나 또는 문자열 배열을 받고, `embeddings`에 벡터 배열을 돌려줍니다.

```python
import json
import urllib.request

OLLAMA = "http://localhost:11434"
CHAT_MODEL = "gemma3:1b"
EMBED_MODEL = "nomic-embed-text"
SYSTEM = """너는 가상의 온라인 서점 '책바다'의 안내 도우미야. ...(위 규칙)..."""


def post(path, body):
    req = urllib.request.Request(
        OLLAMA + path,
        data=json.dumps(body).encode("utf-8"),
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req, timeout=120) as res:
        return json.loads(res.read())


def ask_llm(question, options=None):
    body = {
        "model": CHAT_MODEL,
        "messages": [
            {"role": "system", "content": SYSTEM},
            {"role": "user", "content": question},
        ],
        "stream": False,
        "keep_alive": "5m",
    }
    if options:
        body["options"] = options
    return post("/api/chat", body)["message"]["content"].strip()


def embed(texts):
    return post("/api/embed", {"model": EMBED_MODEL, "input": texts})["embeddings"]
```

## 3. 똑같은 질문 캐시 만들기

### 3-1. 캐시 키에 무엇을 넣을까

똑같은 질문 캐시의 핵심은 **키를 어떻게 만드느냐**입니다. 질문 글자만 키로 쓰면 안 됩니다. 같은 질문이라도 모델, 시스템 프롬프트, 생성 옵션이 바뀌면 답이 달라지기 때문입니다. 그래서 이 네 가지를 묶어 JSON으로 만든 뒤 SHA-256 해시를 키로 씁니다.

```python
import hashlib
import json
import time
import unicodedata


def normalize(text):
    # 유니코드 정규화(NFC) + 앞뒤 공백 제거 + 연속 공백을 하나로
    text = unicodedata.normalize("NFC", text)
    return " ".join(text.split())


def cache_key(question, options):
    payload = {
        "model": CHAT_MODEL,
        "system": SYSTEM,
        "question": normalize(question),
        "options": options or {},
    }
    raw = json.dumps(payload, sort_keys=True, ensure_ascii=False)
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()
```

`json.dumps`의 `sort_keys=True`는 딕셔너리를 키 순서대로 출력합니다. 파이썬 문서도 이 옵션이 직렬화 결과를 비교할 때 유용하다고 설명합니다. 옵션을 `{"temperature": 0, "seed": 1}`로 넘기든 `{"seed": 1, "temperature": 0}`으로 넘기든 같은 키가 나오게 하려는 것입니다.

`unicodedata.normalize("NFC", ...)`는 한글에서 특히 중요합니다. 유니코드에서는 같은 글자를 여러 방식으로 표현할 수 있는데, 한글도 완성된 글자(NFC) 하나로 쓸 수도 있고 초성·중성·종성으로 나눠(NFD) 쓸 수도 있습니다. 눈으로는 똑같아 보여도 바이트가 달라 해시가 달라지므로, 키를 만들기 전에 한 가지 형태로 맞춥니다.

### 3-2. 유효 시간(TTL)이 있는 저장소

저장소는 파이썬 딕셔너리로 충분합니다. 다만 답에도 유효 기간이 있어야 합니다. 반품 규칙이 바뀌었는데 예전 답을 계속 돌려주면 안 되니까요.

```python
class ExactCache:
    def __init__(self, ttl_seconds):
        self.ttl = ttl_seconds
        self.store = {}  # key -> (저장 시각, 답)

    def get(self, key):
        item = self.store.get(key)
        if item is None:
            return None
        saved_at, answer = item
        if time.time() - saved_at > self.ttl:
            del self.store[key]  # 유효 기간이 지나면 버린다
            return None
        return answer

    def set(self, key, answer):
        self.store[key] = (time.time(), answer)


def cached_ask(cache, question, options=None):
    key = cache_key(question, options)
    start = time.perf_counter()
    answer = cache.get(key)
    hit = answer is not None
    if not hit:
        answer = ask_llm(question, options)
        cache.set(key, answer)
    ms = (time.perf_counter() - start) * 1000
    return hit, ms, key, answer
```

### 3-3. 실행 결과

모델을 미리 메모리에 올려 둔 뒤(로딩 시간을 빼려고), 다섯 가지 질문을 차례로 보냈습니다. 세 번째는 공백을 섞었고, 네 번째는 같은 문장을 NFD로 바꿔 글자 수(`len`)가 34가 되게 했습니다.

```bash
python exact_cache.py
```

```text
MISS   176.504ms key=674b97b12ba3 len=17 q='반품은 며칠 안에 해야 하나요?'
HIT      0.005ms key=674b97b12ba3 len=17 q='반품은 며칠 안에 해야 하나요?'
HIT      0.002ms key=674b97b12ba3 len=23 q='  반품은   며칠 안에 해야 하나요?  '
HIT      0.001ms key=674b97b12ba3 len=34 q='반품은 며칠 안에 해야 하나요?'
MISS   162.070ms key=7331b6a0dcf3 len=16 q='반품은 며칠 안에 해야 돼요?'

저장된 답: 반품은 받은 날부터 7일 안에 신청할 수 있습니다.

옵션 없음 키: 674b97b12ba3 / temperature=0 키: 98ee28176304
```

모델을 부른 첫 요청은 약 0.17초, 캐시에서 꺼낸 요청은 0.01밀리초도 걸리지 않았습니다. 공백이 섞인 질문과 NFD 질문도 정규화 덕분에 같은 키로 맞았습니다. 반면 "하나요?"를 "돼요?"로만 바꿔도 다른 키가 되어 모델을 다시 불렀습니다. 옵션(`temperature: 0`)을 넣은 요청도 다른 키가 나왔습니다.

같은 질문을 캐시 없이 세 번 물어본 결과도 함께 확인했습니다.

```text
[1] 반품은 받은 날부터 7일 안에 신청할 수 있습니다.
[2] 반품은 받은 날부터 7일 안에 신청할 수 있습니다.
[3] 반품은 받은 날부터 7일 안에 신청 가능합니다.
```

내용은 같지만 세 번째는 표현이 달랐습니다. `ollama show gemma3:1b`로 보면 이 모델의 기본 `temperature`가 1이라, 같은 질문에도 답이 조금씩 달라질 수 있습니다(자세한 원리는 [LLM은 다음 단어를 어떻게 고를까](/2026/11/26/llm-next-token-logprobs-temperature/) 참고). 응답 캐시를 두면 처음 저장된 답 하나가 유효 시간 동안 계속 나갑니다. 일관성은 좋아지지만, **처음 답이 틀렸다면 그 틀린 답도 계속 나간다**는 뜻입니다. 이 문제는 5장에서 실제로 나옵니다.

TTL을 1초로 두고 같은 질문을 보내 보면 만료도 확인할 수 있습니다. 첫 번째는 MISS(약 126ms), 바로 이어서는 HIT, 1.2초 뒤에는 다시 MISS(약 119ms)가 나왔습니다.

## 4. 비슷한 질문(의미) 캐시 만들기

똑같은 질문 캐시는 안전하지만, 사람들은 같은 질문을 매번 다른 말로 합니다. "반품 신청 기한이 언제까지예요?"와 "반품은 며칠 안에 해야 하나요?"는 뜻이 같지만 키는 다릅니다. 의미 캐시는 질문을 임베딩해서 저장된 질문들과 코사인 유사도를 비교하고, 가장 비슷한 점수가 **임계값(threshold)** 이상이면 그 답을 돌려줍니다.

```python
import math

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b)))


class SemanticCache:
    def __init__(self, threshold, prefix="clustering: "):
        self.threshold = threshold
        self.prefix = prefix
        self.entries = []  # (질문, 벡터, 답)

    def add(self, question, answer, vector=None):
        vector = vector or embed([self.prefix + question])[0]
        self.entries.append((question, vector, answer))

    def lookup(self, question, vector=None):
        vector = vector or embed([self.prefix + question])[0]
        best_q, best_answer, best_score = None, None, -1.0
        for q, v, a in self.entries:
            score = cosine(vector, v)
            if score > best_score:
                best_q, best_answer, best_score = q, a, score
        return best_score >= self.threshold, best_q, best_score, best_answer
```

`prefix`는 `nomic-embed-text`의 규칙입니다. Hugging Face의 모델 카드는 입력 앞에 작업 접두어를 반드시 붙이라고 안내하고, 검색 질문에는 `search_query: `, 의미가 겹치는 글을 묶거나 중복을 없앨 때는 `clustering: `을 쓰라고 설명합니다. 질문끼리 비교하는 캐시는 어느 쪽으로도 볼 수 있어서 세 가지(`clustering: `, `search_query: `, 접두어 없음)를 모두 시험했습니다.

### 4-1. 시험 데이터

캐시에 미리 넣어 둔 질문은 네 개입니다. 여기에 새 질문 열 개를 보내, 각 질문이 어떤 캐시 질문과 가장 가까운지 봤습니다. 다섯 개는 캐시 답을 돌려줘도 되는 **같은 뜻** 질문이고, 다섯 개는 단어는 겹치지만 답이 달라야 하는 질문입니다.

| 캐시에 저장된 질문 |
|---|
| 반품은 며칠 안에 해야 하나요? |
| 주문하면 며칠 만에 도착하나요? |
| 얼마 이상 사면 배송비가 무료인가요? |
| 고객센터는 몇 시부터 몇 시까지 하나요? |

"반품할 때 배송비는 누가 내나요?"는 반품 질문과 단어가 겹치지만 답은 기한이 아니라 배송비 부담입니다. "제가 어제 주문한 책은 언제 와요?"는 배송 기간 질문과 비슷해 보여도, 실제로는 그 사람의 주문을 조회해야 답할 수 있는 질문입니다.

### 4-2. 한국어 결과: 어떤 임계값으로도 나눠지지 않았습니다

```bash
python semantic_cache.py
```

`clustering: ` 접두어로 돌린 결과입니다(점수, 정답 여부, 새 질문 → 가장 가까운 캐시 질문).

```text
0.962  [같은 뜻] 반품 신청 기한이 언제까지예요?  ->  반품은 며칠 안에 해야 하나요?
0.949  [같은 뜻] 물건 받고 일주일 지나도 반품되나요?  ->  반품은 며칠 안에 해야 하나요?
0.951  [같은 뜻] 배송은 보통 얼마나 걸려요?  ->  고객센터는 몇 시부터 몇 시까지 하나요?
0.925  [같은 뜻] 무료 배송 기준 금액이 궁금해요  ->  얼마 이상 사면 배송비가 무료인가요?
0.922  [같은 뜻] 상담원 연결 가능한 시간 알려 주세요  ->  고객센터는 몇 시부터 몇 시까지 하나요?
0.956  [달라야 함] 반품할 때 배송비는 누가 내나요?  ->  반품은 며칠 안에 해야 하나요?
0.929  [달라야 함] 해외로도 배송되나요?  ->  반품은 며칠 안에 해야 하나요?
0.966  [달라야 함] 고객센터 주말에도 하나요?  ->  고객센터는 몇 시부터 몇 시까지 하나요?
0.948  [달라야 함] 제가 어제 주문한 책은 언제 와요?  ->  주문하면 며칠 만에 도착하나요?
0.932  [달라야 함] 요즘 읽을 만한 소설 추천해 주세요  ->  얼마 이상 사면 배송비가 무료인가요?
```

결과가 꽤 충격적입니다. 점수가 모두 0.92~0.97 사이에 몰려 있고, 가장 높은 점수(0.966)는 오히려 답이 달라야 하는 "고객센터 주말에도 하나요?"였습니다. "배송은 보통 얼마나 걸려요?"는 배송 질문이 아니라 고객센터 질문과 가장 가깝게 나왔고, 소설 추천 질문도 0.932로 무료 배송 질문에 붙었습니다.

임계값을 바꿔 가며 세어 본 표입니다. **맞게 적중**은 옳은 캐시 답을 돌려준 수, **엉뚱 적중**은 틀린 캐시 답을 돌려준 수, **잘 거름**은 캐시를 쓰면 안 되는 질문을 모델로 넘긴 수, **놓침**은 쓸 수 있는 캐시를 못 쓴 수입니다.

| 접두어 | 임계값 | 맞게 적중 | 엉뚱 적중 | 잘 거름 | 놓침 |
|---|---|---|---|---|---|
| `clustering: ` | 0.90 | 4 | 6 | 0 | 0 |
| `clustering: ` | 0.95 | 1 | 3 | 3 | 3 |
| `search_query: ` | 0.85 | 2 | 4 | 2 | 2 |
| `search_query: ` | 0.90 | 1 | 0 | 5 | 4 |
| 접두어 없음 | 0.85 | 2 | 4 | 2 | 2 |
| 접두어 없음 | 0.90 | 0 | 2 | 4 | 4 |

어느 조합에서도 "엉뚱 적중 0, 맞게 적중 여러 개"를 동시에 얻지 못했습니다. 엉뚱 적중을 0으로 만든 유일한 경우(`search_query: `, 0.90)는 맞게 적중이 1개뿐이라 캐시를 둔 의미가 거의 없습니다. 이 열 문장만으로 일반화할 수는 없지만, [이전 임베딩 글](/2026/12/01/embedding-cosine-similarity-similar-inquiries/)에서도 이 모델은 한국어 문의에서 정확도가 크게 낮았고, Hugging Face 모델 카드에 표시된 언어도 English뿐입니다.

### 4-3. 영어로 같은 실험을 하면

언어의 영향을 보려고 같은 질문들을 영어로 옮겨 다시 돌렸습니다(`semantic_cache_en.py`).

| 접두어 | 임계값 | 맞게 적중 | 엉뚱 적중 | 잘 거름 | 놓침 |
|---|---|---|---|---|---|
| `clustering: ` | 0.80 | 4 | 2 | 3 | 1 |
| `clustering: ` | 0.85 | 2 | 1 | 4 | 3 |
| `search_query: ` | 0.70 | 4 | 1 | 4 | 1 |
| `search_query: ` | 0.75 | 3 | 0 | 5 | 2 |

영어에서는 점수가 넓게 퍼졌고, 같은 뜻 질문 다섯 개는 두 접두어 모두에서 올바른 캐시 질문을 1위로 골랐습니다. `search_query: `에 임계값 0.75면 엉뚱 적중 없이 세 개를 맞혔습니다. 하지만 안심하기는 이릅니다. 그 조합에서 걸러진 "Is customer service open on weekends?"의 점수는 0.741이었고, 맞게 적중한 "What's the minimum order for free delivery?"는 0.742였습니다. **안전한 질문과 위험한 질문의 차이가 0.001**이었다는 뜻이고, 질문이 조금만 달라져도 뒤집힐 수 있습니다.

## 5. LLM 앞에 의미 캐시를 붙여 보면

점수표만으로는 감이 덜 오니, 의미 캐시(`clustering: `, 임계값 0.95)를 실제로 챗봇 앞에 붙여 봤습니다. 먼저 캐시 질문 네 개의 답을 모델에게 받아 저장하고, 새 질문을 보냈습니다. 캐시가 맞았을 때는 비교를 위해 모델에 직접 물은 답도 함께 출력했습니다. 사람마다 답이 다른 질문은 아예 캐시를 거치지 않게 간단한 정규식도 넣었습니다.

```python
import re

# 사람마다 답이 다른 질문은 캐시를 쓰지 않는다 (아주 단순한 예시 규칙)
PERSONAL = re.compile(r"(제가|저의|내 |나의|주문번호|제 주문)")


def answer(cache, question):
    if PERSONAL.search(question):
        return "BYPASS", ask_llm(question)
    hit, best_q, score, cached = cache.lookup(question)
    if hit:
        return "HIT", cached
    a = ask_llm(question)
    cache.add(question, a)
    return "MISS", a
```

```bash
python demo.py
```

```text
HIT         6.9ms score=0.962 q=반품 신청 기한이 언제까지예요?
       캐시 질문: 반품은 며칠 안에 해야 하나요?
       답: 반품은 받은 날부터 7일 안에 신청할 수 있습니다.
HIT        10.1ms score=0.951 q=배송은 보통 얼마나 걸려요?
       캐시 질문: 고객센터는 몇 시부터 몇 시까지 하나요?
       답: 규칙에 없는 내용은 모른다.
       (LLM에 직접 물었다면: 배송은 보통 결제 후 2~3일(영업일) 안에 도착합니다. 해외 배송은 하지 않아요. 😊)
HIT        10.2ms score=0.956 q=반품할 때 배송비는 누가 내나요?
       캐시 질문: 반품은 며칠 안에 해야 하나요?
       답: 반품은 받은 날부터 7일 안에 신청할 수 있습니다.
       (LLM에 직접 물었다면: 반품할 때 배송비는 단순 변심으로 인한 반품의 경우 고객이 낸다.)
HIT        10.5ms score=0.966 q=고객센터 주말에도 하나요?
       캐시 질문: 고객센터는 몇 시부터 몇 시까지 하나요?
       답: 규칙에 없는 내용은 모른다.
       (LLM에 직접 물었다면: 네, 고객센터는 주말에도 운영됩니다. 평일 오전 10시부터 오후 6시까지입니다. ...)
BYPASS    344.9ms score=  -   q=제가 어제 주문한 책은 언제 와요?
       답: 안녕하세요! 책바다에 문의 주셨네요.  어제 주문하신 책은 오늘 오후 6시까지 배송될 예정입니다. ...
```

결과에서 세 가지 문제가 한꺼번에 드러났습니다.

1. **엉뚱한 캐시 적중:** "반품할 때 배송비는 누가 내나요?"에 반품 기한 답이 나갔습니다. 모델에 직접 물었다면 맞는 답이 나왔을 질문입니다.
2. **틀린 답이 캐시에 저장됨:** 캐시를 채울 때 "고객센터는 몇 시부터 몇 시까지 하나요?"에 모델이 "규칙에 없는 내용은 모른다"라고 잘못 답했고, 이 틀린 답이 배송 질문에까지 퍼졌습니다. 이 실험을 두 번 돌렸는데 두 번 모두 이 질문에서 같은 종류의 오답이 저장됐습니다.
3. **캐시를 피해도 모델이 틀림:** 정규식으로 캐시를 건너뛴 주문 질문에서도 `gemma3:1b`는 규칙에 없는 "오늘 오후 6시까지 배송"을 지어냈습니다. 비교용으로 "고객센터 주말에도 하나요?"를 모델에 직접 물었을 때도 규칙과 반대로 "주말에도 운영됩니다"라고 답했습니다.

시간만 보면 캐시는 확실히 빠릅니다. 의미 캐시 조회는 임베딩 한 번을 포함해 약 7~10밀리초였고, 모델을 부른 요청은 수백 밀리초가 걸렸습니다. 하지만 빨리 나간 답이 틀렸다면 아무 소용이 없습니다.

## 6. 한계와 주의할 점

**의미 캐시는 반드시 내 데이터로 재 보고 켜세요.** 이 실험에서 같은 모델이 영어에서는 그럭저럭, 한국어에서는 어떤 임계값으로도 쓸 수 없는 결과를 냈습니다. 임계값은 모델, 언어, 접두어, 질문 종류마다 달라지므로 다른 글에서 본 숫자를 그대로 가져오면 안 됩니다. "같은 뜻 / 달라야 함"을 사람이 표시한 질문 쌍을 수십 개 이상 모아 엉뚱 적중이 몇 개인지부터 세어 보세요.

**엉뚱 적중을 줄이는 장치를 함께 두세요.** 이 글에서 써 본 것은 개인 질문을 정규식으로 빼는 정도였고, 그 밖에도 생각해 볼 수 있는 방법이 있습니다.

- 캐시 대상을 미리 정한 FAQ 질문으로 좁히고, 답도 모델이 만든 것이 아니라 사람이 검토한 문장으로 저장하기
- 시스템 프롬프트나 규칙 문서가 바뀌면 캐시 키에 넣은 버전을 올려 이전 답을 한꺼번에 버리기
- 캐시 답을 돌려줄 때 "비슷한 질문: …"처럼 어떤 질문의 답인지 함께 보여 주기
- 똑같은 질문 캐시를 먼저 보고, 의미 캐시는 신중하게 고른 범위에서만 쓰기

이 방법들은 이 글에서 효과를 재 보지 않았습니다. 적용한다면 위의 측정 방법으로 직접 확인해 주세요.

**캐시는 틀린 답을 오래 살려 둡니다.** 모델 답은 매번 다를 수 있어서, 캐시가 없으면 한 번 틀려도 다음에는 맞을 수 있습니다. 캐시가 있으면 처음 틀린 답이 TTL 동안 모든 사용자에게 나갑니다. 캐시에 넣기 전에 답을 검증하거나, 사용자의 "도움이 안 됐어요" 신호가 오면 해당 항목을 지우는 경로를 만들어 두세요. `gemma3:1b`는 이번 실험처럼 아주 작은 모델이라 규칙을 주어도 틀린 답을 자주 냈습니다.

**개인정보는 캐시에 넣지 마세요.** 응답 캐시는 한 사용자의 질문과 답을 다른 사용자에게 돌려주는 구조입니다. 주문 내역, 이름, 연락처처럼 사람마다 다른 정보가 들어간 질문과 답이 저장되면, 비슷한 질문을 한 다른 사람에게 그대로 보일 수 있습니다. 캐시 저장소 자체도 사용자 입력이 쌓이는 곳이므로, 사내 개인정보 보관 규정과 보관 기간을 먼저 확인하세요. 이 글의 질문과 규칙은 모두 지어낸 가상의 데이터입니다.

**라이선스를 확인하세요.** `ollama show`로 보면 `gemma3:1b`에는 Gemma Terms of Use가, `nomic-embed-text`에는 Apache License 2.0이 표시됩니다. 서비스에 넣기 전에 각 약관을 직접 읽어 보세요.

## 마무리

- **응답 캐시**는 완성된 답을 저장해 모델 호출 자체를 건너뜁니다. 모델 제공자의 **프롬프트 캐싱**(앞부분 계산 재사용, 답은 매번 새로 생성)과는 다릅니다.
- 똑같은 질문 캐시의 키에는 질문뿐 아니라 **모델, 시스템 프롬프트, 옵션**을 넣고, NFC 정규화와 공백 정리를 거친 뒤 해시합니다. 이 환경에서 캐시 적중은 0.01밀리초 미만, 모델 호출은 약 0.12~0.18초였습니다.
- 의미 캐시는 표현이 다른 질문까지 잡아 주지만, 한국어 실험에서는 어떤 임계값으로도 엉뚱 적중을 막으면서 쓸 만한 적중률을 얻지 못했습니다. 영어에서도 안전한 질문과 위험한 질문의 점수 차가 0.001이었습니다.
- 캐시는 틀린 답도 그대로 오래 돌려줍니다. 캐시 범위를 좁히고, 검토된 답을 저장하고, 개인 정보가 담긴 질문은 캐시에서 빼세요.

다음 글에서는 LLM에 질문을 보내기 전에 이름·전화번호 같은 개인정보를 정규식으로 가리고 답을 받은 뒤 되돌리는 방법, 그리고 정규식이 놓치는 경우를 살펴보겠습니다.

## 참고 자료

- Ollama, [Generate embeddings](https://docs.ollama.com/api/embed)
- Ollama, [Generate a chat message](https://docs.ollama.com/api/chat)
- Ollama, [gemma3](https://ollama.com/library/gemma3) 모델 페이지
- Ollama, [nomic-embed-text](https://ollama.com/library/nomic-embed-text) 모델 페이지
- OpenAI, [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- Anthropic, [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Nomic AI(Hugging Face), [nomic-embed-text-v1.5 모델 카드](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5)
- Python Software Foundation, [json — JSON encoder and decoder](https://docs.python.org/3/library/json.html)
- Python Software Foundation, [unicodedata — Unicode Database](https://docs.python.org/3/library/unicodedata.html)
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
