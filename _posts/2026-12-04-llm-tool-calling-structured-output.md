---
layout: post
title: 'LLM 도구 호출(function calling) 원리: 도구를 지원하지 않는 작은 모델로 직접 만들어 보기'
author : 효준
date: 2026-12-04 17:00
tags: [ai]
image: /files/covers/plug-socket.jpg
---

## 모델이 함수를 "부른다"는 말의 진짜 뜻

LLM에게 "주문 A1001 어디쯤 왔어요?"라고 물으면, 모델은 그 주문을 알지 못합니다. 학습한 글 어디에도 내 쇼핑몰의 주문 정보는 없기 때문입니다. 그래서 요즘 LLM API에는 **도구 호출(tool calling, function calling)** 기능이 있습니다. 모델이 "주문 조회 함수를 이 주문번호로 불러 달라"고 요청하면, 내 프로그램이 함수를 실행하고 결과를 다시 모델에게 건네는 방식입니다.

이름만 보면 모델이 직접 함수를 실행하는 것 같지만 그렇지 않습니다. 모델이 하는 일은 **어떤 함수를 어떤 인자로 부를지 글(JSON)로 적는 것**까지입니다. 이 글에서는 도구 호출을 지원하지 않는 작은 모델에 [구조화 출력](/2026/11/27/ollama-structured-output-pydantic/)만 써서 도구 호출을 직접 만들어 봅니다. 손으로 만들어 보면 기능의 원리와 약점이 함께 보입니다.

[Ollama로 로컬 LLM 시작하기](/2026/11/24/ollama-local-llm-start/)에서 만든 환경을 그대로 씁니다. 업무 자동화 관점에서 도구와 에이전트를 다룬 [AI 에이전트로 업무 자동화 시작하기](/2026/12/04/ai-agent-work-automation-first-steps/)와 함께 읽어도 좋습니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, Ollama 0.40.16, `gemma3:1b` 모델, Python 3.15.2(표준 라이브러리만 사용)로 직접 돌려 본 것입니다. 모든 요청은 `temperature` 0, `seed` 42로 한 번씩 실행했습니다. 답변과 정답 수는 컴퓨터 사양, 버전, 모델, 실행할 때마다 달라질 수 있습니다. 예제의 쇼핑몰, 주문번호, 배송비는 모두 지어낸 가상의 데이터입니다.

## 1. 도구 호출은 어떻게 돌아가나

공식 문서를 보면 회사마다 이름과 요청 형식은 달라도 흐름은 같습니다. OpenAI의 Function calling 가이드는 도구 호출을 애플리케이션과 모델 사이의 여러 단계 대화로 설명하고, 다섯 단계를 이렇게 적습니다.

1. 호출할 수 있는 도구 목록을 함께 보내 모델에 요청합니다.
2. 모델에게서 도구 호출(함수 이름과 인자)을 받습니다.
3. 받은 인자로 **애플리케이션 쪽에서** 코드를 실행합니다.
4. 도구 실행 결과를 넣어 모델에 두 번째 요청을 보냅니다.
5. 모델에게서 최종 답(또는 또 다른 도구 호출)을 받습니다.

Google의 Gemini API 문서도 함수 실행 단계를 "개발자의 책임"이라고 적고, 모델은 함수를 직접 실행하지 않는다고 분명히 밝힙니다. Anthropic 문서 역시 Claude가 구조화된 호출을 돌려주면 직접 정의한 도구(client tools)는 애플리케이션이 실행한다고 설명합니다. 다만 Anthropic의 웹 검색처럼 회사 서버에서 대신 실행해 주는 도구(server tools)도 있으니, 내가 만든 도구와 구분해서 봐야 합니다.

그렇다면 모델은 도구 목록을 어떻게 알까요. OpenAI 문서는 함수 정의가 모델이 학습한 문법으로 시스템 메시지에 들어가며, 입력 토큰으로 과금된다고 설명합니다. Anthropic 문서도 도구를 쓰면 API가 도구 사용을 위한 특별한 시스템 프롬프트를 자동으로 넣는다고 적고 있습니다. 결국 도구 목록은 **프롬프트의 일부**이고, 모델은 그 설명을 읽고 호출할 내용을 글로 써 낼 뿐입니다.

| 단계 | 누가 하나 | 이 글에서 직접 만드는 것 |
|---|---|---|
| 도구 설명을 모델에 전달 | 내 프로그램 | 시스템 메시지에 도구 설명서 넣기 |
| 부를 도구와 인자 고르기 | 모델 | 구조화 출력으로 JSON 받기 |
| 인자 검사와 실행 | 내 프로그램 | 파이썬 함수 실행 전 검증 |
| 결과로 최종 답 쓰기 | 모델 | 도구 결과를 대화에 붙여 다시 요청 |

<img src="{{ site.baseurl }}/files/llm-tool-calling-structured-output/tool-calling-flow.svg" alt="내 프로그램이 질문과 도구 설명서를 보내면 모델이 get_order_status와 order_id A1001을 JSON으로 적기만 하고, 내 프로그램이 validate_call로 검증한 뒤 통과하면 도구를 실행하고 실패하면 안내 문구를 내며, 실행 결과를 다시 모델에 넘겨 도구 결과에 있는 사실만으로 최종 답을 쓰게 하는 흐름" style="max-width:100%;height:auto;">

## 2. gemma3:1b는 도구를 지원하지 않습니다

Ollama도 도구 호출을 지원합니다. Ollama 공식 문서의 예제처럼 `/api/chat` 요청에 `tools` 항목을 넣으면, 지원하는 모델은 답에 `tool_calls`를 담아 돌려줍니다. 하지만 모든 모델이 지원하지는 않습니다. 먼저 모델의 능력을 확인해 봅니다.

```bash
ollama show gemma3:1b
```

이 Mac에서 나온 결과의 `Capabilities` 부분에는 `completion` 하나만 있었습니다.

```text
  Capabilities
    completion
```

실제로 `tools`를 넣어 요청하면 어떻게 되는지도 확인했습니다.

```bash
curl -s http://localhost:11434/api/chat -d '{
  "model": "gemma3:1b",
  "stream": false,
  "messages": [{"role": "user", "content": "hi"}],
  "tools": [{"type": "function", "function": {
    "name": "get_order_status",
    "description": "주문 상태 조회",
    "parameters": {"type": "object", "required": ["order_id"],
                   "properties": {"order_id": {"type": "string"}}}}}]
}'
```

```text
{"error":"registry.ollama.ai/library/gemma3:1b does not support tools"}
```

요청 자체가 거절됩니다. 그래도 구조화 출력(`format`에 JSON 스키마 넣기)은 이 모델에서도 동작합니다. 앞에서 본 것처럼 도구 호출의 핵심이 "모델이 정해진 모양의 JSON을 쓰는 것"이라면, 구조화 출력만으로 같은 흐름을 만들 수 있습니다.

## 3. 준비: 가상의 쇼핑몰과 도구 두 개

예제 폴더를 하나 만들고 `common.py`에 Ollama 호출 함수와 도구를 적습니다. 추가 설치 없이 파이썬 표준 라이브러리의 `urllib`만 씁니다.

```python
# common.py
import json
import urllib.request

OLLAMA = "http://localhost:11434/api/chat"
MODEL = "gemma3:1b"


def chat(messages, fmt=None, temperature=0, seed=42):
    body = {"model": MODEL, "messages": messages, "stream": False,
            "options": {"temperature": temperature, "seed": seed}}
    if fmt is not None:
        body["format"] = fmt
    req = urllib.request.Request(OLLAMA, data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=120) as r:
        return json.loads(r.read())["message"]["content"]


# ---- 가상의 쇼핑몰 데이터와 도구 (모두 지어낸 값) ----
ORDERS = {
    "A1001": {"status": "배송 중", "eta": "12월 6일"},
    "A1002": {"status": "결제 완료", "eta": "12월 8일"},
    "A1003": {"status": "배송 완료", "eta": "12월 2일"},
}
FEE = {"수도권": 3000, "지방": 3500, "제주": 6000}


def get_order_status(order_id: str) -> dict:
    if order_id not in ORDERS:
        return {"error": f"주문번호 {order_id}를 찾을 수 없습니다"}
    return {"order_id": order_id, **ORDERS[order_id]}


def calc_shipping_fee(region: str, weight_kg: float) -> dict:
    fee = FEE[region] + (2000 if weight_kg > 5 else 0)
    return {"region": region, "weight_kg": weight_kg, "fee_won": fee}


TOOLS = {"get_order_status": get_order_status,
         "calc_shipping_fee": calc_shipping_fee}

# 모델에게 보여 줄 도구 설명서
TOOL_GUIDE = """너는 쇼핑몰 상담 도우미야. 아래 도구 중 하나를 고르거나, 도구가 필요 없으면 none을 골라.
- get_order_status: 주문번호로 배송 상태를 조회한다. 인자: order_id (예: A1001)
- calc_shipping_fee: 배송비를 계산한다. 인자: region (수도권, 지방, 제주 중 하나), weight_kg (숫자)
- none: 도구 없이 답할 수 있는 질문(인사, 일반 안내).
반드시 JSON으로만 답해."""

# 구조화 출력에 넘길 JSON 스키마: 도구 이름은 enum으로 제한
CALL_SCHEMA = {
    "type": "object",
    "properties": {
        "tool": {"type": "string",
                 "enum": ["get_order_status", "calc_shipping_fee", "none"]},
        "arguments": {
            "type": "object",
            "properties": {
                "order_id": {"type": "string"},
                "region": {"type": "string", "enum": ["수도권", "지방", "제주"]},
                "weight_kg": {"type": "number"},
            },
        },
    },
    "required": ["tool", "arguments"],
}
```

포인트는 두 가지입니다. `TOOL_GUIDE`는 API가 시스템 메시지에 넣어 주던 도구 설명을 우리가 직접 쓴 것입니다. `CALL_SCHEMA`는 모델의 답을 `{"tool": ..., "arguments": {...}}` 모양으로 묶고, 도구 이름은 `enum`으로 세 가지 중에서만 고르게 합니다. 없는 도구 이름을 지어낼 여지를 스키마 단계에서 막는 것입니다.

## 4. 1단계: 부를 도구만 골라 받기

먼저 모델이 호출할 도구를 제대로 고르는지만 봅니다.

```python
# 01_decide.py
import json
from common import chat, TOOL_GUIDE, CALL_SCHEMA

question = "주문번호 A1001 지금 어디쯤 왔어요?"
messages = [{"role": "system", "content": TOOL_GUIDE},
            {"role": "user", "content": question}]

raw = chat(messages, fmt=CALL_SCHEMA)
print("모델의 답(원문):", raw)
call = json.loads(raw)
print("고른 도구:", call["tool"], "/ 인자:", call["arguments"])
```

```bash
python3 01_decide.py
```

```text
모델의 답(원문): {"tool": "get_order_status", "arguments": {"order_id": "A1001"}}
고른 도구: get_order_status / 인자: {'order_id': 'A1001'}
```

도구를 지원하지 않는 모델이 도구 호출과 같은 모양의 답을 냈습니다. 이 JSON이 지원 모델이 돌려주는 `tool_calls`와 같은 역할을 합니다. 다만 아직 아무 함수도 실행되지 않았다는 점을 기억해 두세요. 실행은 다음 단계에서 우리 코드가 합니다.

## 5. 2단계: 검증하고 실행하고 결과 돌려주기

모델이 고른 인자를 그대로 함수에 넣으면 위험합니다. 그래서 실행 전에 검사하는 함수를 따로 둡니다.

```python
# validate.py
import re
from common import TOOLS, FEE


def validate_call(call: dict, question: str = ""):
    tool = call.get("tool")
    args = call.get("arguments") or {}
    if tool == "none":
        return tool, {}
    if tool not in TOOLS:
        raise ValueError(f"없는 도구: {tool}")
    if tool == "get_order_status":
        oid = args.get("order_id", "")
        if not re.fullmatch(r"A\d{4}", oid):
            raise ValueError(f"주문번호 형식이 아님: {oid!r}")
        if question and oid not in question:
            raise ValueError(f"질문에 없는 주문번호: {oid!r}")
        return tool, {"order_id": oid}
    # calc_shipping_fee
    region, w = args.get("region"), args.get("weight_kg")
    if region not in FEE:
        raise ValueError(f"지역 값이 잘못됨: {region!r}")
    if not isinstance(w, (int, float)) or not (0 < w <= 30):
        raise ValueError(f"무게 값이 잘못됨: {w!r}")
    return tool, {"region": region, "weight_kg": w}
```

형식 검사(주문번호 모양, 지역 목록, 무게 범위)와 함께 **"주문번호가 질문에 실제로 나왔는가"**도 확인합니다. 왜 이 검사가 필요한지는 곧 결과에서 보입니다. 이제 전체 흐름을 이어 붙입니다.

```python
# 02_full_loop.py
import json, sys
from common import chat, TOOL_GUIDE, CALL_SCHEMA, TOOLS
from validate import validate_call


def answer(question: str, guide: str = TOOL_GUIDE) -> str:
    messages = [{"role": "system", "content": guide},
                {"role": "user", "content": question}]
    # 1) 모델이 호출할 도구를 JSON으로 고른다
    call = json.loads(chat(messages, fmt=CALL_SCHEMA))
    print("  [1] 모델이 고른 호출:", call)
    # 2) 실행하기 전에 내 코드가 검사한다
    try:
        tool, args = validate_call(call, question)
    except ValueError as e:
        print("  [2] 검증 실패:", e)
        return "죄송합니다. 요청을 이해하지 못했습니다. 주문번호(예: A1001)나 지역·무게를 알려 주세요."
    if tool == "none":
        # 도구가 필요 없으면 평범하게 답한다
        return chat([{"role": "user", "content": question}])
    # 3) 실제 실행은 모델이 아니라 이 코드가 한다
    result = TOOLS[tool](**args)
    print("  [3] 도구 실행 결과:", result)
    # 4) 결과를 대화에 붙여 모델에게 최종 답을 쓰게 한다
    messages = [
        {"role": "system", "content": "너는 쇼핑몰 상담 도우미야. 아래 '도구 결과'에 있는 사실만 써서 한두 문장으로 답해."},
        {"role": "user", "content": question},
        {"role": "user", "content": "도구 결과: " + json.dumps(result, ensure_ascii=False)},
    ]
    return chat(messages)


if __name__ == "__main__":
    qs = sys.argv[1:] or ["주문번호 A1001 지금 어디쯤 왔어요?",
                          "제주도로 7kg짜리 상자 보내면 배송비 얼마예요?",
                          "주문번호 A1009 상태 알려 주세요.",
                          "안녕하세요!"]
    for q in qs:
        print("질문:", q)
        print("  [최종 답]", answer(q).strip(), "\n")
```

4)에서 도구 결과는 일반 `user` 메시지로 붙였습니다. 도구를 지원하는 모델이라면 Ollama 문서의 예제처럼 `role`이 `tool`인 메시지로 돌려주지만, 여기서는 모델이 그 형식을 학습하지 않았으므로 평범한 글로 건넵니다.

```bash
python3 02_full_loop.py
```

### 처음 돌렸을 때: 검증이 없었다면

`validate_call`에 "질문에 있는 주문번호인지" 검사를 넣기 전의 첫 실행 결과입니다. 네 질문 중 두 개는 잘 처리됐고, 없는 주문번호 A1009도 도구가 돌려준 오류를 바탕으로 "찾을 수 없다"고 답했습니다. 문제는 나머지 두 질문입니다.

```text
질문: 제주도로 7kg짜리 상자 보내면 배송비 얼마예요?
  [1] 모델이 고른 호출: {'tool': 'get_order_status', 'arguments': {'order_id': 'A1001'}}
  [3] 도구 실행 결과: {'order_id': 'A1001', 'status': '배송 중', 'eta': '12월 6일'}
  [최종 답] 현재 배송 중인 주문 A1001의 배송비는 약 1,500원입니다.

질문: 안녕하세요!
  [1] 모델이 고른 호출: {'tool': 'get_order_status', 'arguments': {'order_id': 'A1001'}}
  [3] 도구 실행 결과: {'order_id': 'A1001', 'status': '배송 중', 'eta': '12월 6일'}
  [최종 답] 배송 중인 주문 ID A1001이며, ETA는 12월 6일입니다.
```

배송비 질문에도, 인사에도 모델은 주문 조회를 골랐고, 주문번호로 **설명서의 예시 값 `A1001`**을 그대로 가져왔습니다. 그 결과 남의 주문 정보가 답에 나오고, 도구 결과에 없는 "1,500원"이라는 배송비까지 지어냈습니다. JSON 형식은 스키마대로 완벽했지만 내용은 틀렸습니다.

### 검증을 넣은 뒤

같은 질문을 "질문에 있는 주문번호인지" 검사를 넣은 코드로 다시 돌렸습니다.

```text
질문: 제주도로 7kg짜리 상자 보내면 배송비 얼마예요?
  [1] 모델이 고른 호출: {'tool': 'get_order_status', 'arguments': {'order_id': 'A1001'}}
  [2] 검증 실패: 질문에 없는 주문번호: 'A1001'
  [최종 답] 죄송합니다. 요청을 이해하지 못했습니다. 주문번호(예: A1001)나 지역·무게를 알려 주세요.
```

인사 질문도 같은 이유로 검증에서 걸렸습니다. 모델의 선택은 여전히 틀렸지만, 적어도 엉뚱한 주문을 조회해 남에게 보여 주는 일은 막았습니다. 검증은 정답률을 올리지 않습니다. 틀린 호출이 **실행까지 가지 않게** 할 뿐입니다.

## 6. 3단계: 정답률 올리기, 방식 4가지 비교

틀린 호출을 줄이려면 모델이 처음부터 잘 고르게 해야 합니다. 질문 12개(주문 조회 4개, 배송비 4개, 도구가 필요 없는 질문 4개)를 만들고, 기대하는 도구와 인자를 정해 네 가지 방식을 비교했습니다. 비교에 쓴 설명서 v2는 다음과 같이 고쳤습니다.

```python
GUIDE_V2 = """너는 쇼핑몰 상담 도우미야. 질문을 보고 아래 도구 중 하나를 고르거나, 도구가 필요 없으면 none을 골라.
- get_order_status: 질문에 주문번호(A와 숫자 4자리)가 있을 때만. 인자: order_id
- calc_shipping_fee: 배송비·택배비를 물을 때만. 인자: region (수도권, 지방, 제주 중 하나. 서울·경기·인천은 수도권), weight_kg (숫자)
- none: 그 밖의 모든 질문(인사, 감사, 운영 시간, 포장 등).
인자 값은 반드시 질문에 나온 것만 쓰고, 질문에 없는 값을 지어내지 마.
예시)
질문: 주문 A7777 배송 상태요 → {"tool": "get_order_status", "arguments": {"order_id": "A7777"}}
질문: 경기도로 1kg 보내면 얼마? → {"tool": "calc_shipping_fee", "arguments": {"region": "수도권", "weight_kg": 1}}
질문: 반품은 어떻게 하나요? → {"tool": "none", "arguments": {}}
반드시 JSON으로만 답해."""
```

바뀐 점은 세 가지입니다. 예시 주문번호를 실제 데이터에 없는 값(`A7777`)으로 바꿨고, 도구마다 "언제만 쓰는지" 조건을 적었으며, 도구별 판단 예시를 하나씩 넣었습니다. [few-shot 프롬프트 실험](/2026/11/30/few-shot-prompting-inquiry-classification/)에서 본 것처럼 예시를 보여 주는 방법입니다.

방식 C는 한 번에 고르지 않고 두 번에 나눕니다. 먼저 도구 이름만 받고, 그다음 그 도구 전용 스키마로 인자를 받습니다. 인자 스키마에 `required`를 넣을 수 있어 빠진 인자를 줄일 수 있습니다.

```python
PICK_SCHEMA = {"type": "object", "properties": {"tool": CALL_SCHEMA["properties"]["tool"]},
               "required": ["tool"]}
ARG_SCHEMAS = {
    "get_order_status": {"type": "object", "properties": {"order_id": {"type": "string"}},
                         "required": ["order_id"]},
    "calc_shipping_fee": {"type": "object", "properties": {
        "region": {"type": "string", "enum": ["수도권", "지방", "제주"]},
        "weight_kg": {"type": "number"}}, "required": ["region", "weight_kg"]},
}


def two_step(q):
    sysmsg = {"role": "system", "content": GUIDE_V2}
    tool = json.loads(chat([sysmsg, {"role": "user", "content": q}], fmt=PICK_SCHEMA))["tool"]
    if tool == "none":
        return {"tool": "none", "arguments": {}}
    ask = f"질문: {q}\n도구 {tool}에 넘길 인자를 질문에서 찾아 JSON으로만 답해."
    args = json.loads(chat([sysmsg, {"role": "user", "content": ask}], fmt=ARG_SCHEMAS[tool]))
    return {"tool": tool, "arguments": args}
```

전체 비교 코드(`03_eval.py`)는 질문 목록과 채점 부분까지 포함해 위 함수들을 돌리고 맞은 개수를 셉니다. 결과는 다음과 같습니다.

| 방식 | JSON 해석 성공 | 도구 맞음 | 도구+인자 맞음 |
|---|---|---|---|
| A. 한 번에, 설명서 v1 | 12/12 | 7/12 | 6/12 |
| B. 한 번에, 설명서 v2 | 12/12 | 10/12 | 10/12 |
| C. 두 번에 나눠, 설명서 v2 | 12/12 | 10/12 | 10/12 |
| D. `format` 없이, 설명서 v2 | 7/12 | 7/12 | 5/12 |

### 결과에서 읽을 수 있는 것

- **A의 실패 6건 중 5건은 예시 값 `A1001` 때문이었습니다.** 인사, 운영 시간, 포장, 감사 인사, 배송비 질문 모두 `get_order_status`와 `A1001`을 골랐습니다. 남은 1건은 "부산(지방)까지 3.5kg"에서 `weight_kg`를 빼먹은 경우입니다. 인자 안쪽에 `required`가 없어서 스키마가 빈칸을 허용했습니다.
- **B와 C는 같은 질문 두 개를 틀렸습니다.** "주문번호 A1001 지금 어디쯤 왔어요?"와 "어제 받은 주문 A1003 배송 완료 맞죠?"에 `none`을 골랐습니다. 이번에는 반대로 도구를 너무 아낀 것입니다. 설명서를 고치면 한쪽 실수가 줄어드는 대신 다른 쪽 실수가 생길 수 있습니다.
- **두 번에 나눈 C는 이 12문항에서는 B보다 낫지 않았습니다.** 틀린 곳이 도구 선택 단계였기 때문입니다. 요청이 두 번이라 시간과 계산도 더 듭니다.
- **`format`을 빼면 형식부터 무너집니다.** D는 5건을 JSON으로 해석하지 못했습니다. 예를 들어 "안녕하세요!"에는 `'안녕하세요! 무엇을 도와드릴까요?'`라는 평범한 문장을, 주문 질문에는 `'get_order_status\n'`처럼 도구 이름만 돌려줬습니다. JSON이 나온 경우에도 지역을 `"제주도"`, `"서울"`처럼 목록 밖의 값으로 적었습니다. `enum`이 있는 구조화 출력에서는 이런 값이 나오지 않았습니다.

설명서 v2로 전체 흐름(`04_full_loop_v2.py`)을 다시 돌리면 배송비 질문은 `calc_shipping_fee`에 `{"region": "제주", "weight_kg": 7}`이 들어가 도구가 8,000원을 계산했고, 최종 답도 "배송비는 8,000원입니다."로 나왔습니다. 반면 "주문번호 A1001 지금 어디쯤 왔어요?"는 `none`으로 빠져, 모델이 주문 정보를 제공할 수 없다는 긴 일반 안내를 했습니다. 12문항, 한 번씩, 고정된 `seed`의 결과이므로 질문이나 설정이 바뀌면 숫자도 달라집니다.

## 7. 한계와 주의할 점

### 검증은 반드시 코드로

이 실험에서 가장 위험했던 것은 형식이 완벽한 틀린 호출이었습니다. 스키마는 모양만 정할 뿐 값이 맞는지는 모릅니다. OpenAI 문서는 함수 정의에 엄격 모드를 켜는 `strict` 항목을 두고 있고, Anthropic도 `strict: true`로 도구 호출이 스키마와 정확히 맞게 할 수 있다고 안내합니다. 하지만 이 기능도 "질문에 없는 주문번호를 지어내지 않았는가" 같은 의미까지 확인해 주지는 않습니다. 형식 검사, 값의 범위, 원문과의 대조는 실행 전에 내 코드에서 해야 합니다.

### 되돌릴 수 없는 도구는 사람이 승인

예제의 도구는 조회와 계산뿐이라 틀려도 피해가 작습니다. 환불, 메일 발송, 데이터 삭제처럼 되돌릴 수 없는 일을 하는 도구라면 모델의 호출만으로 실행하지 말고 사용자에게 확인을 받는 단계를 두세요. 모델에게 넘기는 도구도 꼭 필요한 것만, 필요한 권한으로만 둡니다.

### 작은 모델의 한계

`gemma3:1b`는 1B급의 작은 모델이고 도구 호출용으로 학습되지 않았습니다. 예시 값을 그대로 베끼거나, 도구 결과에 없는 금액을 지어내는 모습이 실제로 나왔습니다. 도구가 많아지거나 여러 번 이어 부르는 작업은 이 방식으로 안정적으로 만들기 어렵습니다. 실제 서비스라면 도구 호출을 지원하는 모델과 공식 기능을 쓰고, 이 글의 방식은 원리를 이해하는 용도로 보는 것이 좋습니다.

### 반복 호출에는 상한을

모델이 도구 결과를 보고 또 다른 도구를 부르는 반복(에이전트 루프)을 만들 때는 반복 횟수의 상한을 꼭 둡니다. Ollama 문서의 예제도 모델이 더 이상 도구를 부르지 않으면 반복을 끝내는 구조인데, 모델이 계속 도구를 부르면 끝나지 않을 수 있기 때문입니다.

### 비용·개인정보·라이선스

- **토큰:** 도구 설명은 프롬프트에 들어가므로 도구가 많을수록 요청마다 입력이 길어집니다. 유료 API라면 OpenAI·Anthropic 문서가 밝히듯 도구 정의도 입력 토큰으로 과금됩니다.
- **개인정보:** 주문 조회 결과에는 실제 서비스라면 이름, 주소 같은 개인정보가 들어갑니다. 외부 API에 도구 결과를 보낼 때는 필요한 항목만 넘기고, 사내 규정과 보관 기준을 먼저 확인하세요.
- **라이선스:** `gemma3`는 Gemma Terms of Use를 따릅니다. 업무나 서비스에 쓰기 전에 `ollama show gemma3:1b`와 약관 페이지에서 조건을 확인하세요.

## 마무리

- 도구 호출에서 모델이 하는 일은 **부를 함수와 인자를 JSON으로 적는 것**까지입니다. 실행은 항상 내 프로그램이 합니다.
- 도구 설명은 결국 프롬프트의 일부입니다. 도구를 지원하지 않는 `gemma3:1b`도 구조화 출력과 도구 설명서만으로 같은 흐름을 흉내 낼 수 있었습니다.
- 설명서의 예시 값 하나가 정답률을 크게 흔들었습니다. 실제 데이터와 겹치는 예시를 빼고 도구별 조건과 판단 예시를 넣자 12문항 중 도구+인자 정답이 6개에서 10개로 늘었습니다.
- `format` 없이 부탁만 하면 12문항 중 5개는 JSON으로 해석조차 되지 않았습니다. 도구 이름과 선택지 값은 `enum`으로 묶어 두세요.
- 형식이 맞아도 값은 틀릴 수 있습니다. 실행 전 코드 검증, 되돌릴 수 없는 작업의 사람 승인, 반복 횟수 상한을 함께 두세요.

다음 글에서는 문서 속에 숨은 지시가 모델과 도구를 엉뚱하게 움직이는 **프롬프트 인젝션**을 가상의 예제로 재현하고, 피해를 줄이는 방법을 다룰 예정입니다.

## 참고 자료

- Ollama, [Tool calling](https://docs.ollama.com/capabilities/tool-calling)
- Ollama, [Structured Outputs](https://docs.ollama.com/capabilities/structured-outputs)
- OpenAI, [Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- Anthropic, [Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- Google, [Function calling with the Gemini API](https://ai.google.dev/gemini-api/docs/function-calling)
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
