---
layout: post
title: 'RAG 검색 평가 recall@k와 MRR: 틀린 답이 검색 탓인지 모델 탓인지 나눠 보기'
author : 효준
date: 2026-12-03 17:00
tags: [ai]
image: /files/covers/observatory.jpg
---

## RAG가 틀렸을 때 어디부터 고쳐야 할까

RAG(검색 증강 생성)는 두 단계로 움직입니다. 먼저 질문과 가까운 문서 조각을 **검색**하고, 그 조각을 모델에게 건네 **답을 생성**합니다. 그래서 답이 틀렸을 때 원인도 둘 중 하나입니다. 정답이 든 조각을 아예 못 찾아왔거나, 찾아왔는데 모델이 제대로 읽지 못한 경우입니다.

둘을 섞어서 "정답률 50%"처럼 한 숫자로만 보면 무엇을 고쳐야 할지 알 수 없습니다. 임베딩 모델을 바꿔야 하는지, 프롬프트나 생성 모델을 바꿔야 하는지가 정반대이기 때문입니다. 이 글에서는 검색을 **recall@k**와 **MRR**로 따로 채점하고, 생성은 정답 조각만 건넸을 때와 비교해 틀린 답의 원인을 나눠 봅니다.

결과를 먼저 말하면, 이 실험에서는 검색 점수가 크게 오른 쪽이 최종 답은 오히려 하나 덜 맞혔습니다. 검색과 생성을 따로 재지 않았다면 놓쳤을 결과입니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac(macOS 26.6.2), Ollama 0.40.16, 임베딩 모델 `nomic-embed-text`, 생성 모델 `gemma3:1b`, 파이썬 3.15로 직접 돌려 본 것입니다. 별도 라이브러리 없이 표준 라이브러리 `urllib`로 Ollama API를 불렀습니다. 점수와 답변은 문서, 질문, 모델, 버전에 따라 달라질 수 있습니다.

## 1. recall@k와 MRR, 짧게

평가하려면 먼저 질문마다 **정답 조각**이 무엇인지 정해 둬야 합니다. 그다음 검색기가 돌려준 순위 목록에서 정답 조각이 어디에 있는지 봅니다.

**recall@k**는 상위 k개 안에 정답 조각이 얼마나 들어왔는지입니다. Ragas 문서는 LLM을 쓰지 않는 Context Recall을 '찾아온 관련 조각 수 ÷ 전체 관련 조각 수'로 설명합니다. 이 글처럼 질문마다 정답 조각이 하나뿐이면, 상위 k개 안에 들면 1, 아니면 0이 되고 이것을 질문 전체로 평균 냅니다.

**MRR(Mean Reciprocal Rank)**은 정답이 **몇 번째에** 나왔는지까지 봅니다. TREC-8 질의응답 트랙 보고서는 질문마다 첫 번째 정답이 나온 순위의 역수를 점수로 주고, 상위 5개 안에 정답이 없으면 0점을 준 뒤, 그 평균을 냈습니다. 1위면 1점, 2위면 0.5점, 3위면 약 0.333점입니다.

| 정답 조각 순위 | recall@3 | 역수 순위 |
|---|---|---|
| 1위 | 1 | 1.000 |
| 2위 | 1 | 0.500 |
| 3위 | 1 | 0.333 |
| 6위 | 0 | 0.167 (컷오프 5면 0) |

<img src="{{ site.baseurl }}/files/rag-retrieval-recall-mrr/recall-mrr.svg" alt="네 질문의 검색 순위 목록에서 정답 조각이 각각 1위, 2위, 3위, 6위에 있을 때 상위 3개 안에 들면 recall@3이 1, 6위면 0이 되고, 역수 순위는 1.000, 0.500, 0.333, 0.167이며 이를 질문 전체로 평균 내 recall@3과 MRR을 구하는 모습" style="max-width:100%;height:auto;">

recall@3은 1위든 3위든 같은 1점이지만, MRR은 차이를 남깁니다. 모델에게 몇 개를 건넬지 정해 두었다면 recall@k가, 1위 결과가 특히 중요하다면 MRR이 더 잘 맞습니다. 실제로도 여러 곳에서 이 지표를 씁니다. MS MARCO 패시지 순위 과제는 MRR@10으로 평가하고, Anthropic의 Contextual Retrieval 글은 상위 20개 안에 관련 문서가 빠진 비율인 '1 − recall@20'을 지표로 썼습니다.

생성 쪽은 지표가 따로 있습니다. 예를 들어 Ragas의 Faithfulness는 답변 속 주장 가운데 검색한 자료로 뒷받침되는 비율을 0~1로 잽니다. 이 글에서는 더 단순하게, 답에 핵심 표현이 들어 있는지 확인하고 사람이 한 번 더 읽어 판정했습니다.

## 2. 준비하기

[시리즈 1편](/2026/11/24/ollama-local-llm-start/)대로 Ollama를 설치했다면 모델 두 개만 있으면 됩니다. 이미 받아 두었다면 다시 받을 필요는 없습니다.

```bash
ollama pull nomic-embed-text
ollama pull gemma3:1b
ollama ls
```

RAG 전체 흐름은 [가장 간단한 RAG 예제](/2026/11/24/ollama-rag-saju-terms/)에서, 임베딩과 코사인 유사도는 [임베딩으로 비슷한 문의 찾기](/2026/12/01/embedding-cosine-similarity-similar-inquiries/)에서 다뤘습니다. 이번 예제는 [청크 크기 실험](/2026/12/02/rag-chunk-size-overlap/)에서 만든 가상의 '구름다리랩 근무 안내서'(항목 20개, 3,105자)와 질문 24개를 그대로 씁니다. 회사 이름과 규정은 모두 지어낸 것입니다.

```text
rag-retrieval-recall-mrr/
├── data.py            # 가상의 문서와 (질문, 정답 근거 구절) 24쌍
├── keys.py            # 답이 맞았는지 볼 핵심 표현
├── eval_retrieval.py  # 검색 평가: recall@k, MRR
├── eval_answer.py     # 답변 생성과 네 칸 분류
└── summarize.py       # 사람 판정을 반영해 다시 집계
```

## 3. 정답 조각 정하기

지난 글에서 같은 분량 기준으로 가장 잘 찾았던 제목(`##`) 단위로 문서를 자릅니다. 첫 줄의 문서 제목까지 포함해 조각은 21개입니다. 질문마다 짝지어 둔 근거 구절이 들어 있는 조각을 정답 조각으로 삼습니다.

```python
def split_sections(text):
    parts = text.split("\n## ")
    return [parts[0]] + ["## " + p for p in parts[1:]]

CHUNKS = split_sections(DOC)
# 질문마다 정답 조각 번호: 근거 구절이 들어 있는 조각
GOLD = [next(i for i, c in enumerate(CHUNKS) if ans in c) for _, ans in QUESTIONS]
```

실제 서비스에서는 이 정답 표를 만드는 일이 가장 손이 많이 갑니다. 자주 들어오는 질문 20~30개를 골라 사람이 정답 조각을 표시해 두면, 이후 검색 방식을 바꿀 때마다 같은 표로 다시 잴 수 있습니다.

## 4. 검색기 세 가지 만들기

지표가 실제로 차이를 드러내는지 보려고 검색기를 세 가지 만들었습니다.

1. **임베딩(접두어 있음):** `nomic-embed-text` 모델 카드 안내대로 조각에는 `search_document: `, 질문에는 `search_query: `를 붙입니다.
2. **임베딩(접두어 없음):** 같은 모델에 접두어만 뺍니다.
3. **두 글자 겹침(키워드):** 공백을 지운 뒤 질문과 조각이 함께 가진 두 글자 묶음이 많은 순서로 줄 세웁니다. 임베딩 없이 낱말 겹침만 보는 비교용 방식입니다.

```python
def embed(texts):
    body = json.dumps({"model": "nomic-embed-text", "input": texts}).encode()
    req = urllib.request.Request(EMBED_URL, data=body, headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as res:
        return json.load(res)["embeddings"]

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    return dot / ((sum(x * x for x in a) ** 0.5) * (sum(y * y for y in b) ** 0.5))

def rank_by_embedding(prefix=True):
    dp, qp = ("search_document: ", "search_query: ") if prefix else ("", "")
    dvecs = embed([dp + c for c in CHUNKS])
    qvecs = embed([qp + q for q, _ in QUESTIONS])
    return [sorted(range(len(CHUNKS)), key=lambda i: cosine(qv, dvecs[i]), reverse=True)
            for qv in qvecs]

def bigrams(s):
    s = s.replace(" ", "")
    return {s[i:i + 2] for i in range(len(s) - 1)}

def rank_by_bigram():
    cb = [bigrams(c) for c in CHUNKS]
    return [sorted(range(len(CHUNKS)), key=lambda i: len(bigrams(q) & cb[i]), reverse=True)
            for q, _ in QUESTIONS]
```

Ollama의 `/api/embed`는 `input`에 문자열 목록을 넣으면 한 번에 여러 개의 임베딩을 돌려줍니다. 키워드 방식에서 점수가 같은 조각은 파이썬 `sorted`의 성질대로 문서 앞쪽 조각이 먼저 옵니다.

## 5. recall@k와 MRR 계산하기

지표 계산은 몇 줄이면 됩니다. 순위 목록에서 정답 조각의 위치(1부터 셈)를 구한 뒤 평균을 냅니다.

```python
def gold_rank(order, gold):
    return order.index(gold) + 1

def recall_at_k(ranks, k):
    # 질문마다 정답 조각이 하나뿐이므로, 상위 k개 안에 들면 1, 아니면 0
    return sum(r <= k for r in ranks) / len(ranks)

def mrr(ranks, cutoff=None):
    return sum((1 / r) if cutoff is None or r <= cutoff else 0 for r in ranks) / len(ranks)
```

`mrr(ranks)`는 순위가 아무리 낮아도 역수를 더하고, `mrr(ranks, 5)`는 TREC-8처럼 5위 밖이면 0점을 줍니다. 어느 쪽을 쓰는지 보고서에 밝혀 두어야 다른 실험과 비교할 수 있습니다.

```bash
python3 eval_retrieval.py
```

임베딩 호출 4번으로 2.6초 만에 끝났습니다.

| 검색 방식 | recall@1 | recall@3 | recall@5 | MRR | MRR@5 |
|---|---|---|---|---|---|
| 임베딩(접두어 있음) | 0.333 | 0.542 | 0.667 | 0.472 | 0.439 |
| 임베딩(접두어 없음) | 0.208 | 0.417 | 0.583 | 0.372 | 0.331 |
| 두 글자 겹침(키워드) | **0.792** | **0.917** | **0.917** | **0.854** | **0.840** |

### 접두어 하나로 모든 지표가 달라졌다

같은 임베딩 모델인데 접두어를 빼자 recall@1이 0.333에서 0.208로, MRR이 0.472에서 0.372로 내려갔습니다. 모델 카드가 시키는 입력 형식을 지키는지가 검색 품질에 바로 드러납니다. 이런 차이는 최종 답만 봐서는 알아채기 어렵습니다.

### 이 문서에서는 낱말 겹침이 더 잘 찾았다

가장 단순한 두 글자 겹침이 모든 지표에서 앞섰습니다. 질문 24개 중 19개에서 정답 조각을 1위로 올렸습니다. '출장', '회의실', '주차장', '사원증'처럼 질문과 문서가 같은 낱말을 쓰는 경우가 많았기 때문입니다. [지난 글](/2026/12/01/embedding-cosine-similarity-similar-inquiries/)에서 봤듯 `nomic-embed-text`의 Hugging Face 모델 카드에 표시된 언어는 영어뿐이고, 이번에도 한국어 짧은 질문에서 자주 빗나갔습니다.

다만 이 결과를 '키워드 검색이 더 좋다'로 일반화하면 안 됩니다. 질문을 제가 직접 만들었기 때문에 문서와 같은 낱말이 들어간 질문이 많았을 수 있습니다. 낱말이 겹치지 않는 질문에서는 키워드 방식도 약했습니다.

| 질문 | 접두어 있음 | 접두어 없음 | 키워드 |
|---|---|---|---|
| 출장 가서 호텔비는 얼마까지 돼요? | 1위 | 5위 | 1위 |
| 점심 식권은 얼마예요? | 18위 | 11위 | 1위 |
| 회의실 잡아 놓고 안 가면 어떻게 돼요? | 16위 | 17위 | 1위 |
| 아내가 아이를 낳으면 며칠 쉴 수 있어요? | 17위 | 16위 | 6위 |
| 주말에 출근하면 쉬는 날 따로 줘요? | 14위 | 10위 | 6위 |

'아내'와 '배우자', '아이를 낳으면'과 '출산', '주말'과 '휴일'처럼 뜻은 같고 낱말이 다른 질문은 세 방식 모두 5위 안에 들지 못했습니다. 평균 점수만 보지 말고, 이렇게 **질문별 순위표**를 함께 봐야 어떤 유형의 질문에서 무너지는지 알 수 있습니다.

### recall@5와 MRR이 다른 이야기를 할 때

접두어 있는 임베딩은 recall@5가 0.667이라 '세 질문 중 두 개는 찾는다'처럼 보입니다. 그런데 MRR@5는 0.439로, 찾더라도 1위가 아니라 3~5위에 걸친 경우가 많다는 뜻입니다. 모델에게 상위 1~2개만 건넨다면 실제로 쓸 수 있는 결과는 recall@5가 보여 주는 것보다 적습니다.

## 6. 생성은 따로 재기: 정답 조각만 건네 보기

이제 검색 결과를 `gemma3:1b`에 건네 답을 만듭니다. 조건은 세 가지입니다. 임베딩 상위 3개, 키워드 상위 3개, 그리고 검색을 건너뛰고 **정답 조각 하나만** 건네는 조건입니다. 마지막 조건은 검색이 완벽할 때 이 모델이 얼마나 맞히는지를 보여 주는 상한선 역할을 합니다.

```python
PROMPT = """아래 [자료]만 보고 질문에 한국어로 한두 문장으로 답하세요.
자료에 답이 없으면 "자료에 없습니다"라고만 답하세요.

[자료]
{context}

질문: {question}"""

def ask(context, question):
    body = json.dumps({
        "model": "gemma3:1b",
        "messages": [{"role": "user", "content": PROMPT.format(context=context, question=question)}],
        "stream": False,
        "options": {"temperature": 0, "seed": 42},
    }).encode()
    req = urllib.request.Request(CHAT_URL, data=body, headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as res:
        return json.load(res)["message"]["content"].strip()
```

`options`의 `temperature`와 `seed`는 Ollama 채팅 API 문서에 있는 실행 옵션입니다. 같은 스크립트를 두 번 돌렸을 때 이 환경에서는 답변 72개가 모두 똑같이 나왔습니다. 답에 `keys.py`의 핵심 표현(예: 호텔비 질문은 '12만')이 있으면 일단 '맞음'으로 세고, 사람이 전부 읽어 두 건을 고쳤습니다.

```python
# summarize.py: 사람이 읽고 바꾼 판정
MANUAL = {
    ("키워드 상위 3개", 13): False,  # '헬프데스크'는 들어 있지만 장비 고장 접수 문장을 옮겨 옴
    ("정답 조각만", 17): False,      # "자료에 없습니다"라고 한 뒤 바로 답을 말해 앞뒤가 맞지 않음
}
```

핵심 표현만으로 채점하면 이렇게 엉뚱한 문장도 맞음으로 세어집니다. 자동 채점을 쓰더라도 사람이 표본을 읽어 보는 과정이 필요한 이유입니다.

```bash
python3 eval_answer.py
python3 summarize.py
```

생성 72회는 24초 걸렸습니다.

## 7. 네 칸으로 나눠 원인 찾기

질문마다 '정답 조각을 건넸는가(검색 O/X)'와 '답이 맞았는가(답 O/X)'를 짝지으면 네 칸이 나옵니다.

| 조건 | 검색O·답O | 검색O·답X | 검색X·답O | 검색X·답X | 맞힌 답 |
|---|---|---|---|---|---|
| 임베딩 상위 3개 | 6 | 7 | 0 | 11 | 6 / 24 |
| 키워드 상위 3개 | 5 | 17 | 0 | 2 | 5 / 24 |
| 정답 조각만 | 14 | 10 | 0 | 0 | 14 / 24 |

각 칸이 가리키는 원인은 다음과 같습니다.

- **검색X·답X:** 검색 탓입니다. 모델은 볼 자료가 없었습니다. 임베딩 조건에서 11개가 여기에 있습니다.
- **검색O·답X:** 생성 탓입니다. 정답 조각을 받고도 틀렸습니다. 키워드 조건에서 17개로 가장 많습니다.
- **검색X·답O:** 모델이 자료 밖 지식으로 답한 경우입니다. 이번에는 0개였습니다. 가상의 회사 규정이라 모델이 미리 알 수 없었기 때문입니다. 실제 서비스에서 이 칸이 생기면 근거 없이 답하는 습관이 있는지 의심해 봐야 합니다.

### 검색이 좋아졌는데 답은 나빠졌다

키워드 검색은 상위 3개 안에 정답 조각을 22번 넣어, 임베딩(13번)보다 훨씬 많이 찾아왔습니다. 그런데 맞힌 답은 5개로 임베딩(6개)보다 하나 적었습니다. 최종 정답률만 봤다면 "키워드 검색으로 바꿔도 효과가 없다"고 잘못 결론 냈을 것입니다.

원인은 생성 쪽에 있었습니다. 키워드 조건에서 정답 조각을 받고도 "자료에 없습니다"라고 답한 경우가 13번이었습니다. 같은 질문이라도 정답 조각 하나만 받으면 맞히다가, 비슷한 조각 두 개가 함께 들어오면 포기하는 경우가 많았습니다.

```text
질문: 콘퍼런스 참가비 지원 한도가 얼마예요?
[정답 조각만]    콘퍼런스 참가비는 한 해에 100만 원까지 지원합니다.
[키워드 상위 3개] 자료에 없습니다.   ← 정답 조각이 1위로 들어 있었음
```

### 정답 조각만 줘도 58%

검색을 완벽하게 만들어도 이 모델과 프롬프트로는 24개 중 14개(약 58%)가 상한입니다. 10개는 정답 조각 하나만 받고도 틀렸고, 그중 7개는 "자료에 없습니다"였습니다. 나머지는 이런 식으로 엉뚱한 문장을 옮겨 왔습니다.

```text
질문: 점심 식권은 얼마예요?
답: 점심 식권은 매주 금요일에 다음 주 식단을 사내 게시판에 올립니다.
(정답 조각에는 "한 끼에 6천 원씩 급여에서 빠집니다"가 들어 있음)
```

따라서 이 예제에서 다음에 손댈 곳은 검색보다 생성입니다. 건네는 조각 수를 줄이거나, 프롬프트를 바꾸거나, 더 큰 생성 모델을 시험해 볼 차례입니다. 반대로 상한선이 높은데 실제 조건의 점수가 낮다면 검색부터 고치면 됩니다.

## 8. 내 RAG에 적용하는 순서

1. **정답 표를 만듭니다.** 질문 20~30개와 각 질문의 정답 조각을 사람이 표시합니다.
2. **검색만 따로 잽니다.** 실제로 모델에게 건네는 개수 k에 맞춘 recall@k와 MRR을 함께 봅니다. 평균과 함께 질문별 순위표도 남깁니다.
3. **생성의 상한선을 잽니다.** 정답 조각만 건넸을 때 몇 개를 맞히는지 봅니다.
4. **네 칸으로 나눕니다.** 검색X·답X가 많으면 검색을, 검색O·답X가 많으면 프롬프트·조각 수·생성 모델을 고칩니다.
5. **바꿀 때마다 같은 표로 다시 잽니다.** 한쪽을 고쳤을 때 다른 쪽 점수가 떨어지지 않았는지도 확인합니다.

평균 점수 하나로 판단할 때 생기는 함정은 [LLM 평가의 평균 점수 함정](/2026/11/24/llm-eval-average-score-trap/)에서도 다뤘습니다.

## 9. 한계와 주의할 점

- **작은 실험입니다.** 가상의 문서 하나와 질문 24개로 잰 결과라 한두 개 차이는 우연일 수 있습니다. 질문도 제가 만들어서 실제 사용자의 말투와 다를 수 있습니다.
- **채점이 단순합니다.** 핵심 표현 포함 여부로 먼저 채점하고 사람이 고쳤습니다. 표현만 다르고 뜻이 맞는 답을 틀렸다고 셌을 수도 있습니다.
- **정답 조각이 하나라고 가정했습니다.** 여러 조각을 합쳐야 답할 수 있는 질문이라면 recall@k를 '찾아온 관련 조각 수 ÷ 전체 관련 조각 수'로 계산해야 합니다.
- **모델에 따라 결과가 크게 달라집니다.** `gemma3:1b`는 `ollama show` 기준 매개변수 999.89M의 작은 모델이고, `nomic-embed-text`는 모델 카드상 영어 대상입니다. 다른 모델에서는 네 칸의 분포가 완전히 바뀔 수 있습니다.
- **라이선스:** `gemma3:1b`는 Gemma Terms of Use, `nomic-embed-text`는 Apache License 2.0을 따릅니다. 업무나 서비스에 쓰기 전에 `ollama show`와 각 모델 페이지에서 확인하세요.
- **개인정보·사내 규정:** 실제 사내 문서나 고객 문의로 평가 세트를 만들려면 그 자료를 이런 용도로 써도 되는지 먼저 확인하세요. 평가용 질문과 답변 기록에도 개인정보가 섞일 수 있으니 저장 위치를 관리해야 합니다.

## 마무리

- RAG의 틀린 답은 검색 실패와 생성 실패로 나눠 봐야 무엇을 고칠지 알 수 있습니다.
- recall@k는 상위 k개 안에 정답 조각이 들어왔는지, MRR은 몇 번째에 나왔는지를 봅니다. 모델에게 건네는 개수에 맞춰 k를 고르세요.
- 이 실험에서는 낱말 겹침 검색이 MRR 0.854로 임베딩(0.472)보다 잘 찾았지만, 최종 정답 수는 5개 대 6개로 오히려 하나 적었습니다.
- 정답 조각만 건넨 상한선이 14/24에 그쳐, 이 예제에서는 생성 쪽이 더 큰 병목이었습니다.
- 정답 표 하나를 만들어 두면 검색과 생성을 바꿀 때마다 같은 기준으로 다시 잴 수 있습니다.

## 참고 자료

- E. Voorhees(NIST TREC-8), [The TREC-8 Question Answering Track Report](https://trec.nist.gov/pubs/trec8/papers/qa_report.pdf)
- Ragas, [Context Recall](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/)
- Ragas, [Faithfulness](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/)
- Microsoft, [MS MARCO Passage Ranking](https://github.com/microsoft/MSMARCO-Passage-Ranking)
- Anthropic, [Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval), 2024-09-19
- Lewis 외, [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401), NeurIPS 2020
- Ollama, [Generate embeddings](https://docs.ollama.com/api/embed)
- Ollama, [Generate a chat message](https://docs.ollama.com/api/chat)
- Nomic AI(Hugging Face), [nomic-embed-text-v1.5 모델 카드](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5)
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
