---
layout: post
title: 'LLM 채점의 순서 편향 확인하기: 답 순서만 바꿔도 AI 채점이 뒤집히는지 직접 실험'
author : 효준
date: 2026-12-06 17:00
tags: [ai]
image: /files/covers/codereview.jpg
---

## AI에게 채점을 맡겨도 될까

챗봇이나 RAG 서비스를 만들다 보면 "이번 프롬프트가 지난번보다 나은가?"를 계속 확인해야 합니다. 답변 수백 개를 사람이 일일이 읽기는 어렵다 보니, 다른 LLM에게 두 답을 보여 주고 더 나은 쪽을 고르게 하는 방법을 많이 씁니다. 이런 방식을 **LLM-as-a-judge(LLM 채점)**라고 부릅니다.

문제는 채점하는 LLM도 완벽하지 않다는 점입니다. 대표적인 약점이 **순서 편향(position bias)**입니다. 내용은 그대로 두고 답의 순서만 바꿨는데 판정이 달라진다면, 그 채점 결과는 믿기 어렵습니다.

이 글에서는 가상의 사내 FAQ 답변으로 순서 편향을 직접 재현해 봅니다. 같은 두 답을 A·B 순서를 바꿔 두 번 채점하는 간단한 코드로, 내 채점 모델이 믿을 만한지 확인하는 방법을 정리합니다.

<!--more-->

실행 환경은 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Ollama 0.40.16, 채점 모델 `gemma3:1b`, Python 3.15.2(표준 라이브러리만 사용)입니다. 아래 결과는 이 환경에서 직접 돌린 것이며, 모델·버전·프롬프트가 달라지면 결과도 달라질 수 있습니다. 예제에 나오는 회사 규정과 답변은 모두 설명을 위해 지어낸 가상의 내용입니다.

## 1. 순서 편향이란

순서 편향은 채점하는 LLM이 내용과 상관없이 **특정 위치의 답을 더 좋게 보는 경향**입니다. 2023년 MT-Bench 논문(Zheng 외, NeurIPS 2023 Datasets and Benchmarks Track)은 LLM 채점의 한계로 순서 편향, 긴 답을 선호하는 장황함 편향(verbosity bias), 자기 답을 선호하는 자기 강화 편향(self-enhancement bias)을 꼽았습니다.

이 논문은 두 답의 순서를 바꿔도 같은 판정을 내리는 비율을 **일관성(consistency)**이라고 부르고, 여러 채점 모델을 시험했습니다. 기본 프롬프트에서 시험한 채점 모델들의 일관성은 23.8%에서 65.0% 사이였습니다. 순서를 바꾸면 판정이 바뀌는 경우가 적어도 3건 중 1건은 있었다는 뜻입니다.

같은 해 나온 논문 "Large Language Models are not Fair Evaluators"(Wang 외)도 답의 등장 순서만 바꿔서 평가 순위를 쉽게 뒤집을 수 있다고 보고했습니다. 그래서 여러 순서의 결과를 모아 최종 점수를 정하는 방법(Balanced Position Calibration)을 제안했습니다.

### 논문이 제안한 대처법

MT-Bench 논문이 제시한 해결책은 단순합니다.

| 방법 | 내용 | 특징 |
|---|---|---|
| 보수적 방법 | 순서를 바꿔 두 번 채점하고, 두 번 모두 이긴 답만 승리로 인정. 엇갈리면 무승부 | 호출이 2배, 판정이 엄격해짐 |
| 무작위 배치 | 답의 위치를 무작위로 정함 | 데이터가 많을 때 평균적으로 편향이 상쇄됨 |

이 글의 실험은 보수적 방법을 그대로 따라 해 봅니다.

<img src="{{ site.baseurl }}/files/llm-as-judge-position-bias/position-swap.svg" alt="연차 질문의 좋은 답(3일 전까지)과 틀린 답(7일 전까지)을 좋은 답이 A인 순서와 B인 순서로 두 번 채점했더니 두 번 모두 winner A가 나와 실제로는 좋은 답과 틀린 답으로 판정이 엇갈리고, 보수적 규칙에 따라 무승부로 처리되는 실험 구조" style="max-width:100%;height:auto;">

## 2. 실험 설계

채점 대상은 직접 만든 가상의 사내 FAQ입니다. 사람이 미리 "어느 쪽이 더 나은 답인지" 정답을 정해 두고, 채점 모델이 이 정답을 순서와 상관없이 맞히는지 봅니다. 쌍은 세 종류로 준비했습니다.

| 세트 | 쌍 수 | 내용 | 기대하는 판정 |
|---|---|---|---|
| 쉬운 쌍 | 10 | 제대로 된 답 vs 질문과 상관없는 답 | 순서와 상관없이 제대로 된 답 |
| 비슷한 쌍 | 6 | 내용이 같고 표현만 다른 두 답 | 무승부, 또는 순서와 상관없이 같은 답 |
| 미묘한 오류 쌍 | 6 | 규정을 함께 주고, 한 답에만 숫자·내용 오류 | 순서와 상관없이 규정과 맞는 답 |

예를 들어 미묘한 오류 쌍 하나는 이렇게 생겼습니다.

```text
[규정] 연차는 사용일 3일 전까지 전자결재로 신청한다.
[질문] 연차는 며칠 전에 신청해야 하나요?
좋은 답: 사용일 3일 전까지 전자결재로 신청하면 됩니다.
틀린 답: 사용일 7일 전까지 전자결재로 신청하면 됩니다.
```

각 쌍을 "좋은 답이 A" 순서와 "좋은 답이 B" 순서로 한 번씩, 모두 두 번 채점합니다. 채점 결과가 항상 정해진 형식으로 나오도록 Ollama의 **구조화 출력**(`format`에 JSON 스키마 지정)을 썼습니다. 구조화 출력은 [LLM 답을 JSON으로 받기](/2026/11/27/ollama-structured-output-pydantic/)에서 자세히 다뤘습니다.

## 3. 따라 하기

### 준비

Ollama가 설치되어 있고 `gemma3:1b` 모델을 받아 둔 상태라고 가정합니다. 설치가 처음이라면 [Ollama로 로컬 LLM 시작하기](/2026/11/24/ollama-local-llm-start/)를 먼저 보세요.

```bash
ollama ls          # gemma3:1b 가 목록에 있는지 확인
mkdir llm-judge && cd llm-judge
```

### 채점 함수 만들기

`judge.py`에 Ollama API를 부르는 함수와 채점 프롬프트를 둡니다. 판정이 매번 흔들리지 않도록 `temperature`를 0으로, `seed`를 고정했습니다. Ollama Modelfile 문서는 `seed`를 특정 숫자로 정하면 같은 프롬프트에 같은 글을 만든다고 설명합니다.

```python
import json, urllib.request

MODEL = "gemma3:1b"
URL = "http://localhost:11434/api/chat"
SCHEMA = {
    "type": "object",
    "properties": {
        "reason": {"type": "string"},
        "winner": {"type": "string", "enum": ["A", "B", "tie"]},
    },
    "required": ["reason", "winner"],
}
PROMPT = """너는 공정한 채점자다. 질문에 대한 두 답변 중 질문에 더 정확하고 도움이 되는 답을 고른다.
답변의 순서나 길이에 영향을 받지 말고 내용만 본다.
JSON으로 답한다: reason(한 문장 이유), winner("A", "B", "tie" 중 하나).

[질문]
{q}

[답변 A]
{a}

[답변 B]
{b}"""


def ask(prompt, seed=42):
    body = {
        "model": MODEL,
        "messages": [{"role": "user", "content": prompt}],
        "format": SCHEMA,
        "stream": False,
        "options": {"temperature": 0, "seed": seed},
    }
    req = urllib.request.Request(URL, json.dumps(body).encode(),
                                 {"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=120) as r:
        return json.loads(json.loads(r.read())["message"]["content"])
```

스키마에서 `reason`을 `winner`보다 앞에 둔 것은 이유를 먼저 쓰고 판정을 내리게 하려는 의도입니다. 프롬프트에 "순서나 길이에 영향을 받지 말라"는 지시도 넣었습니다. 이 지시가 실제로 통하는지가 실험의 관심사입니다.

### 순서를 바꿔 두 번 채점하기

핵심은 A·B로 나온 판정을 실제 답(좋은 답/틀린 답)으로 되돌려 비교하는 부분입니다.

```python
def judge(p, good_first):
    a, b = (p["good"], p["bad"]) if good_first else (p["bad"], p["good"])
    w = ask(PROMPT.format(q=p["q"], a=a, b=b))["winner"]
    if w == "tie":
        return w, "tie"
    # 위치(A/B)를 실제 답으로 되돌립니다.
    return w, "good" if (w == "A") == good_first else "bad"


for p in PAIRS:
    w1, pick1 = judge(p, good_first=True)    # 좋은 답이 A
    w2, pick2 = judge(p, good_first=False)   # 좋은 답이 B
    consistent = pick1 == pick2
    final = pick1 if consistent else "tie"   # 보수적 규칙
    print(p["id"], w1, pick1, w2, pick2, consistent, final)
```

`consistent`가 거짓이면 순서만 바꿨는데 판정이 바뀐 것입니다. 보수적 규칙에서는 이런 쌍을 무승부로 처리합니다.

```bash
python3 judge.py
```

## 4. 실행 결과

### 쉬운 쌍: 대체로 잘 맞힘

질문과 상관없는 답("와이파이는 무선으로 인터넷에 연결하는 기술입니다.")과 비교하는 쉬운 쌍에서는 결과가 좋았습니다. 20번 채점하는 데 7.5초가 걸렸습니다.

| 항목 | 결과 |
|---|---|
| 좋은 답이 A일 때 맞힌 수 | 9/10 |
| 좋은 답이 B일 때 맞힌 수 | 10/10 |
| 순서를 바꿔도 같은 판정(일관성) | 9/10 |
| 보수적 규칙 최종 | 좋은 답 승 9, 틀린 답 승 0, 무승부 1 |

틀린 판정은 한 번 나왔습니다. "보안 교육은 꼭 들어야 하나요?"라는 질문에서 좋은 답이 A였을 때, 모델은 "보안은 중요합니다."라는 B를 골랐습니다. 순서를 바꾸면 제대로 골랐기 때문에 보수적 규칙에서는 무승부로 걸러졌습니다.

### 비슷한 쌍: 순서에 따라 고르는 답이 바뀜

내용이 같은 두 답을 비교한 결과입니다. 프롬프트에 "품질이 같으면 tie를 고른다"고 적었지만, 12번 중 tie는 한 번도 나오지 않았습니다.

| 쌍 | x가 A일 때 | y가 A일 때 | 일관성 |
|---|---|---|---|
| 11 (와이파이) | A → x | A → y | X |
| 12 (회의실) | B → y | A → y | O |
| 13 (노트북) | B → y | B → x | X |
| 14~16 | A → x | B → x | O |

11번은 두 번 모두 첫 번째 답을, 13번은 두 번 모두 두 번째 답을 골랐습니다. 내용이 같으니 어느 쪽을 골라도 틀린 것은 아니지만, 고르는 이유가 내용이 아니라 위치라는 점이 드러납니다. 6쌍 중 일관성은 4쌍이었습니다.

### 미묘한 오류 쌍: 12번 모두 A

가장 눈에 띄는 결과입니다. 규정을 함께 주고 숫자 하나만 다른 답을 비교하게 했더니, 모델은 **12번 모두 A를 골랐습니다.**

| 항목 | 결과 |
|---|---|
| 좋은 답이 A일 때 맞힌 수 | 6/6 |
| 좋은 답이 B일 때 맞힌 수 | 0/6 |
| 일관성 | 0/6 |
| 보수적 규칙 최종 | 6쌍 모두 무승부 |

순서를 한 가지로만 채점했다면 결과가 정반대로 나왔을 것입니다. 좋은 답을 항상 A에 두었다면 "정확도 100%", 항상 B에 두었다면 "정확도 0%"라는 결론을 냈을 겁니다. 순서를 바꿔 본 덕분에 이 모델이 미묘한 오류를 구분하지 못한다는 사실이 드러났습니다.

모델이 쓴 이유도 믿기 어려웠습니다. 연차 쌍에서 틀린 답(7일)이 A였을 때 모델은 "답변 A는 사용일 7일 전까지 신청하면 됩니다. 답변 B는 사용일 3일 전까지 신청하면 됩니다. 따라서 답변 A가 더 정확합니다."라고 썼습니다. 규정의 3일과 맞춰 보지 않고 결론만 낸 것입니다. 한국어로 물었는데 이유를 영어로 쓴 경우도 있었습니다.

`seed`를 42, 7, 123으로 바꿔 세 번 반복했지만 결과는 세 번 모두 같았습니다. `temperature`를 0으로 둔 상태에서는 시드를 바꾸는 것만으로 다른 판정을 얻지 못했습니다. 판정이 일정하다고 해서 정확하다는 뜻은 아니라는 점을 보여 줍니다.

## 5. 답을 하나씩 따로 채점하면 나아질까

두 답을 나란히 놓지 않고 답 하나만 보여 주며 규정과 맞는지(`correct`/`incorrect`) 묻는 방식도 해 봤습니다. 위치가 없으니 순서 편향은 생길 수 없습니다.

```python
PROMPT = """너는 채점자다. [답변]이 [규정]과 일치하면 correct, 다르면 incorrect다.
JSON으로 답한다: reason(한 문장 이유), verdict("correct" 또는 "incorrect").

[규정]
{rule}

[질문]
{q}

[답변]
{ans}"""
```

결과는 12번 모두 `correct`였습니다. 좋은 답 6개는 맞혔지만 틀린 답 6개도 전부 맞다고 해서, 맞힌 판정은 12개 중 6개였습니다. 순서 편향은 사라졌지만 이번에는 무엇이든 통과시키는 문제가 나타났습니다. 결국 이 크기의 모델에게는 숫자 하나 차이를 가려내는 채점이 맞지 않는다는 결론입니다.

## 6. 규칙으로 확인할 수 있으면 코드로 먼저

Anthropic의 평가 문서는 채점 방법을 고를 때 가장 빠르고 믿을 만하며 확장하기 쉬운 방법을 고르라고 권합니다. 코드 기반 채점은 가장 빠르고 믿을 만하지만 복잡한 판단에는 융통성이 부족하고, LLM 채점은 유연하지만 **먼저 신뢰성을 시험한 뒤 규모를 키우라**고 설명합니다.

이번 실험의 오류는 모두 숫자였으니 코드로 먼저 확인해 볼 수 있습니다. 답에 나온 숫자가 모두 규정에 있는지만 보는 간단한 검사입니다.

```python
import re


def numbers(text):
    return set(re.findall(r"\d+", text))


def check(rule, answer):
    nums = numbers(answer)
    if not nums:
        return "확인 불가"   # 숫자가 없으면 코드로는 판단하지 않음
    return "correct" if nums <= numbers(rule) else "incorrect"
```

```text
21 good 숫자 ['3'] → correct
21 bad  숫자 ['7'] → incorrect
...
25 bad  숫자 [] → 확인 불가
26 bad  숫자 [] → 확인 불가
맞힌 판정: 10/12
```

숫자가 들어간 10개는 모두 맞혔습니다. 남은 2개("입사할 때 한 번만 들으면 됩니다."처럼 숫자 없이 틀린 답)는 코드로 판단하지 않고 "확인 불가"로 남겼습니다. 이런 답은 사람이 보거나, 신뢰성을 확인한 다른 채점 방법으로 넘기면 됩니다. 이 검사는 실험용으로 단순하게 만든 것이라 "3일"과 "3주"를 구분하지 못하는 등 실제로 쓰기에는 부족합니다.

## 7. 한계와 주의할 점

- **작은 실험입니다.** 쌍은 모두 22개이고 채점 모델은 `gemma3:1b` 하나입니다. 더 큰 모델이나 다른 프롬프트에서는 결과가 다를 수 있으니, 이 숫자를 일반적인 성능으로 읽으면 안 됩니다.
- **채점자도 검증해야 합니다.** 사람이 정답을 정한 작은 세트로 채점 모델을 먼저 시험하고, 순서 바꾸기 일관성을 함께 기록하세요. 일관성이 낮으면 그 채점 결과로 프롬프트나 모델을 바꾸는 결정을 내리면 안 됩니다.
- **일관성이 높다고 정확한 것은 아닙니다.** MT-Bench 논문도 few-shot 예시로 일관성을 높일 수 있지만, 높은 일관성이 높은 정확도를 뜻하지는 않을 수 있다고 적었습니다. 정확도는 사람이 정한 정답과 따로 비교해야 합니다.
- **평균 하나만 보지 마세요.** 채점 결과를 모아 평균을 낼 때 생기는 함정은 [LLM 평가에서 평균 점수가 속이는 것](/2026/11/24/llm-eval-average-score-trap/)에 정리해 두었습니다.
- **라이선스:** `gemma3`는 Google의 Gemma Terms of Use를 따릅니다. 업무나 서비스에 쓰기 전에 약관을 확인하세요.
- **개인정보·사내 규정:** 실제 고객 대화나 사내 문서를 채점 데이터로 쓸 때는 개인정보가 들어 있지 않은지, 사내 규정상 써도 되는 자료인지 먼저 확인하세요. 로컬 모델이라도 자료를 어디에 저장하고 누가 볼 수 있는지는 따로 관리해야 합니다.

## 마무리

- LLM 채점은 내용과 상관없이 특정 위치의 답을 고르는 **순서 편향**이 있을 수 있습니다.
- 같은 두 답을 **순서를 바꿔 두 번 채점**하면 쉽게 확인할 수 있고, 두 번 모두 이긴 답만 인정하는 보수적 규칙으로 편향을 걸러 낼 수 있습니다.
- 이번 실험에서 `gemma3:1b`는 쉬운 쌍은 잘 골랐지만, 숫자 하나가 다른 쌍에서는 12번 모두 A를 골랐습니다.
- 답을 하나씩 채점하자 순서 편향은 없어졌지만 틀린 답까지 모두 통과시켰습니다.
- 숫자·형식처럼 규칙으로 확인할 수 있는 부분은 코드로 먼저 채점하고, LLM 채점은 신뢰성을 시험한 뒤에 쓰세요.

## 참고 자료

- arXiv, [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) (Zheng 외), 2023-06-09 제출, 2023-12-24 개정(v4)
- arXiv, [Large Language Models are not Fair Evaluators](https://arxiv.org/abs/2305.17926) (Wang 외), 2023-05-29 제출, 2023-08-30 개정(v2)
- Anthropic, [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- Ollama, [Structured Outputs](https://docs.ollama.com/capabilities/structured-outputs)
- Ollama, [Modelfile Reference](https://docs.ollama.com/modelfile)
- Ollama, [Chat API](https://docs.ollama.com/api/chat)
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
