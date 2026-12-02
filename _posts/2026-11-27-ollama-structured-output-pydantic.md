---
layout: post
title: 'LLM 답을 JSON으로 받기: Ollama 구조화 출력과 Pydantic 검증, 형식은 맞는데 값이 틀릴 때'
author : 효준
date: 2026-11-27 17:00
tags: [ai]
image: /files/covers/codereview.jpg
---

## 사람이 읽는 답과 프로그램이 읽는 답

LLM의 답은 사람이 읽기에는 좋지만 프로그램이 쓰기에는 불편합니다. "주문 메모에서 고객 이름과 금액을 뽑아 DB에 넣자"는 일을 맡기면, 모델은 친절한 설명을 붙이거나 답을 코드 블록으로 감싸서 돌려줍니다. 그 순간 `json.loads()`는 오류를 내고 프로그램은 멈춥니다.

그래서 요즘 LLM API는 **구조화 출력(structured outputs)**을 제공합니다. 원하는 JSON 스키마를 함께 보내면 모델의 답이 그 스키마를 따르도록 제한하는 기능입니다. 이 글에서는 Ollama의 구조화 출력을 Pydantic과 함께 써 보고, 많은 분이 놓치는 다음 문제까지 다룹니다. **형식은 완벽한데 값이 틀린 JSON**은 어떻게 걸러낼까요.

[Ollama로 로컬 LLM 시작하기](/2026/11/24/ollama-local-llm-start/)에서 만든 환경을 그대로 씁니다. Ollama가 아직 없다면 그 글을 먼저 따라 해 주세요.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, Ollama 0.40.16, `gemma3:1b` 모델, Python 3.14, `ollama` 0.6.3, `pydantic` 2.14.4로 직접 돌려 본 것입니다. 답변 내용과 정답 수는 컴퓨터 사양, 버전, 모델, 실행할 때마다 달라질 수 있습니다. 예제의 주문 메모와 이름, 전화번호는 모두 지어낸 가상의 데이터입니다.

## 1. JSON을 받는 세 가지 방법

Ollama의 Chat API에는 `format`이라는 항목이 있습니다. 공식 문서는 이 값으로 `json` 또는 JSON 스키마를 넣을 수 있다고 설명합니다. 아무것도 넣지 않는 경우까지 합치면 방법은 세 가지입니다.

| 방법 | 요청에 넣는 것 | 기대할 수 있는 것 |
|---|---|---|
| 프롬프트로 부탁 | "JSON으로 답해 줘"라는 문장 | 모델이 따라 주기를 바랄 뿐입니다 |
| JSON 모드 | `"format": "json"` | 문법에 맞는 JSON |
| 구조화 출력 | `"format": { JSON 스키마 }` | 스키마에 맞는 JSON |

구조화 출력은 Ollama가 2024년 12월 6일 블로그 글로 소개한 기능입니다. 그 글은 이 기능을 모델의 출력을 JSON 스키마로 정의한 형식에 맞게 제한하는 것이라고 설명하고, JSON 모드보다 안정적이고 일관된다고 소개합니다.

다른 API에도 같은 개념이 있습니다. OpenAI 문서는 JSON 모드와 구조화 출력 모두 올바른 JSON을 만들지만, 스키마를 지키게 하는 것은 구조화 출력뿐이라고 구분합니다. Anthropic 문서도 구조화 출력이 스키마를 따르는 응답을 보장한다고 설명합니다. 이름과 요청 형식은 API마다 다르니 이 글의 코드는 Ollama 기준으로 봐 주세요.

## 2. 준비: 스키마를 Pydantic으로 적기

JSON 스키마를 손으로 쓰는 것은 번거롭습니다. Ollama 공식 문서는 파이썬에서 **Pydantic** 모델로 스키마를 정의하고, `model_json_schema()`로 만든 스키마를 `format`에 넘긴 뒤, 응답을 `model_validate_json()`으로 검증하는 방법을 안내합니다. 같은 클래스 하나로 요청과 검증을 모두 처리할 수 있어서 편합니다.

필요한 라이브러리는 두 개입니다.

```bash
pip install ollama pydantic
```

작업 폴더에 `common.py`를 만듭니다. 가상의 문구점에 들어온 주문 메모에서 주문 정보를 뽑는 예제입니다.

```python
from typing import Literal

from pydantic import BaseModel

MODEL = "gemma3:1b"


class Item(BaseModel):
    name: str
    quantity: int
    unit_price: int


class Order(BaseModel):
    customer_name: str
    items: list[Item]
    total_price: int
    payment: Literal["card", "bank_transfer", "cash"]
    phone: str | None


PROMPT = """아래 주문 메모에서 주문 정보를 뽑아 JSON으로 답해 줘.
- customer_name: 주문한 사람 이름
- items: 상품 목록. 상품마다 name(상품 이름), quantity(수량), unit_price(한 개 가격, 원)
- total_price: 전체 금액(원)
- payment: 결제 방법. card, bank_transfer, cash 중 하나
- phone: 전화번호. 메모에 없으면 null

주문 메모:
{memo}"""
```

`Literal`은 정해진 값 중 하나만 허용한다는 뜻이고, `str | None`은 값이 없을 수 있다는 뜻입니다. 같은 파일에 주문 메모 6건과 사람이 직접 적은 정답을 `ORDERS` 목록으로 넣어 둡니다. 메모는 이런 모양입니다.

```python
ORDERS = [
    {
        "memo": "김하늘 고객님. 노트 3권(권당 2,500원), 볼펜 10자루(자루당 800원) 주문. 합계 15,500원, 카드 결제.",
        "answer": {
            "customer_name": "김하늘",
            "items": [("노트", 3, 2500), ("볼펜", 10, 800)],
            "total_price": 15500,
            "payment": "card",
            "phone": None,
        },
    },
    # ... 나머지 5건
]
```

나머지 5건에는 전화번호가 있는 메모, "5개 묶음 4세트"처럼 숫자가 헷갈리는 메모, 할인 전후 가격이 함께 적힌 메모를 섞었습니다.

## 3. 세 가지 방법을 10번씩 돌려 보기

첫 번째 메모 하나를 세 가지 방법으로 10번씩 요청했습니다. `seed`를 1부터 10까지 바꿔 가며 `json.loads()`가 성공하는지, `Order` 검증을 통과하는지 셉니다. `seed`가 무엇인지는 [temperature·top_p·seed 이해하기](/2026/11/26/llm-next-token-logprobs-temperature/)에서 다뤘습니다.

```python
import json

from ollama import chat
from pydantic import ValidationError

from common import MODEL, ORDERS, PROMPT, Order

messages = [{"role": "user", "content": PROMPT.format(memo=ORDERS[0]["memo"])}]


def run(label, fmt):
    parse_ok = valid_ok = 0
    for seed in range(1, 11):
        kwargs = {"format": fmt} if fmt else {}
        r = chat(model=MODEL, messages=messages, options={"seed": seed}, **kwargs)
        try:
            data = json.loads(r.message.content)
            parse_ok += 1
            Order.model_validate(data)
            valid_ok += 1
        except (json.JSONDecodeError, ValidationError):
            pass
    print(f"{label}: json.loads 성공 {parse_ok}/10, Order 검증 통과 {valid_ok}/10")


run("format 없음", None)
run('format="json"', "json")
run("format=스키마", Order.model_json_schema())
```

결과는 이렇게 나왔습니다.

| 방법 | `json.loads` 성공 | `Order` 검증 통과 |
|---|---|---|
| `format` 없음 | 0/10 | 0/10 |
| `format="json"` | 10/10 | 0/10 |
| `format=스키마` | 10/10 | 10/10 |

`format` 없이 요청한 10번은 모두 답을 <code>```json</code> 코드 블록으로 감싸서 돌려줬습니다. 내용은 JSON이지만 앞뒤의 기호 때문에 그대로는 읽을 수 없습니다. 기호를 잘라 내는 코드를 짤 수도 있지만, 모델이 언제 다른 모양으로 답할지 알 수 없습니다.

JSON 모드는 10번 모두 문법에 맞는 JSON을 줬습니다. 그런데 `Order` 검증은 한 번도 통과하지 못했습니다. 10번 중 6번은 `customer_name`과 `items`만 쓰고 답을 끝냈고, 나머지 4번은 `payment`에 `"카드 결제"`라는 한국어를 넣었습니다. 문법이 맞는 것과 내가 원하는 모양인 것은 다른 문제입니다.

스키마를 넘긴 경우는 10번 모두 다섯 개의 키가 있었고 `payment`도 `"card"`였습니다. 여기까지 보면 문제가 해결된 것 같습니다. 그런데 스키마를 넘긴 첫 번째 응답을 자세히 보면 이상한 값이 있습니다.

```json
{
  "customer_name": "김하늘",
  "items": [
    { "name": "노트 3권", "quantity": 2, "unit_price": 2500 },
    { "name": "볼펜", "quantity": 10, "unit_price": 800 }
  ],
  "total_price": 15500,
  "payment": "card",
  "phone": null
}
```

메모에는 노트가 3권인데 `quantity`가 2입니다. 정수 자리에 정수가 들어갔으니 형식 검증은 통과합니다.

## 4. 형식은 맞는데 값이 틀린 경우

구조화 출력이 정해 주는 것은 **모양**입니다. 어떤 키가 있고 각 값이 어떤 타입인지까지입니다. 그 안에 든 값이 사실인지는 다루지 않습니다. OpenAI 문서도 구조화 출력에 여전히 실수가 들어갈 수 있다고 적고, 그럴 때는 지시를 고치거나 예시를 넣거나 작업을 더 단순하게 나누라고 안내합니다.

얼마나 틀리는지 6건 전체로 확인했습니다. 이번에는 Ollama 문서의 권장대로 `temperature`를 0으로 두고, 형식 검증을 통과한 값을 정답과 필드별로 비교합니다.

```python
from ollama import chat

from common import MODEL, ORDERS, PROMPT, Order

for o in ORDERS:
    r = chat(
        model=MODEL,
        messages=[{"role": "user", "content": PROMPT.format(memo=o["memo"])}],
        format=Order.model_json_schema(),
        options={"temperature": 0},
    )
    order = Order.model_validate_json(r.message.content)  # 형식 검증
    got = order.model_dump()
    got["items"] = [(it.name, it.quantity, it.unit_price) for it in order.items]
    wrong = [f for f in o["answer"] if got[f] != o["answer"][f]]
    print(o["memo"][:12], "→ 틀린 필드:", wrong or "없음")
```

6건 모두 형식 검증은 통과했습니다. 값은 이랬습니다.

| 필드 | 정답 수 |
|---|---|
| `customer_name` | 6/6 |
| `items` | 1/6 |
| `total_price` | 5/6 |
| `payment` | 5/6 |
| `phone` | 6/6 |
| 모든 필드가 맞은 메모 | 0/6 |

상품 이름은 글자가 정확히 같아야 정답으로 쳤기 때문에 `"노트 3권"`처럼 뜻은 통하는 답도 오답으로 셌습니다. 그 점을 감안해도 심각한 오류가 여럿 있었습니다.

- 노트 3권의 수량을 `2500`으로 적었습니다. 단가를 수량 자리에 넣은 것입니다.
- "5개 묶음 4세트"에서 수량을 `5`로 적었습니다.
- 스테이플러 하나를 주문한 메모에서 `"카드"`라는 상품을 만들어 넣고 합계를 19,800원으로 바꿨습니다.
- 같은 상품을 두 번 적었습니다.
- "무통장 입금"을 `card`로 분류했습니다.

이 JSON들은 타입이 모두 맞아서 프로그램이 아무 오류 없이 DB에 넣습니다. 오류가 나는 응답보다 조용히 틀린 응답이 더 위험한 이유입니다.

## 5. Pydantic으로 값까지 검증하기

값의 정답을 프로그램이 알 수는 없습니다. 하지만 **틀렸다는 신호**는 여러 가지 잡을 수 있습니다. 수량은 0보다 커야 하고, 수량과 단가를 곱해 더한 값은 합계와 같아야 하며, 이름과 금액은 원문에 나오는 것이어야 합니다. Pydantic은 이런 규칙을 모델 안에 적을 수 있게 해 줍니다.

- `Field(gt=0)`: 숫자 범위 같은 간단한 제약
- `@field_validator`: 필드 하나를 검사하는 함수
- `@model_validator(mode="after")`: 여러 필드의 관계를 검사하는 함수
- 검증 컨텍스트: `model_validate_json(..., context=...)`로 넘긴 값을 검사 함수 안에서 `info.context`로 꺼내 쓰는 기능. 여기서는 원문 메모를 넘깁니다.

```python
import sys
from typing import Literal

from pydantic import BaseModel, Field, ValidationInfo, field_validator, model_validator

CHECK_TOTAL = "--check-total" in sys.argv


class Item(BaseModel):
    name: str
    quantity: int = Field(gt=0)
    unit_price: int = Field(gt=0)

    @field_validator("name")
    @classmethod
    def name_in_memo(cls, v: str, info: ValidationInfo) -> str:
        if v not in info.context["memo"]:
            raise ValueError(f"상품 이름 '{v}'이(가) 메모에 그대로 나오지 않습니다")
        return v

    @field_validator("unit_price")
    @classmethod
    def price_in_memo(cls, v: int, info: ValidationInfo) -> int:
        if f"{v:,}원" not in info.context["memo"]:
            raise ValueError(f"가격 {v:,}원이 메모에 나오지 않습니다")
        return v


class CheckedOrder(BaseModel):
    customer_name: str
    items: list[Item] = Field(min_length=1)
    total_price: int = Field(gt=0)
    payment: Literal["card", "bank_transfer", "cash"]
    phone: str | None

    @field_validator("customer_name", "phone")
    @classmethod
    def text_in_memo(cls, v: str | None, info: ValidationInfo) -> str | None:
        if v is not None and v not in info.context["memo"]:
            raise ValueError(f"'{v}'이(가) 메모에 그대로 나오지 않습니다")
        return v

    @field_validator("total_price")
    @classmethod
    def total_in_memo(cls, v: int, info: ValidationInfo) -> int:
        if CHECK_TOTAL and f"{v:,}원" not in info.context["memo"]:
            raise ValueError(f"합계 {v:,}원이 메모에 나오지 않습니다")
        return v

    @model_validator(mode="after")
    def check_items(self):
        names = [it.name for it in self.items]
        if len(names) != len(set(names)):
            raise ValueError("같은 상품이 두 번 들어 있습니다")
        calc = sum(it.quantity * it.unit_price for it in self.items)
        if calc != self.total_price:
            raise ValueError(f"수량×단가의 합({calc:,}원)이 total_price({self.total_price:,}원)와 다릅니다")
        return self
```

`total_in_memo` 규칙은 `--check-total` 옵션을 줄 때만 켜지게 했습니다. 이유는 바로 아래 실험에서 나옵니다.

### 검증에 실패하면 오류를 알려 주고 다시 요청하기

검증에 실패하면 Pydantic은 `ValidationError`를 던지고, `e.errors()`에 어느 필드가 왜 틀렸는지 담아 줍니다. 이 내용을 그대로 모델에게 돌려주며 다시 요청합니다. 무한히 반복하지 않도록 재시도는 2번까지만 하고, 그래도 실패하면 사람이 확인할 목록으로 넘깁니다.

```python
from ollama import chat
from pydantic import ValidationError

MAX_RETRY = 2


def extract(memo: str):
    messages = [{"role": "user", "content": PROMPT.format(memo=memo)}]
    for attempt in range(1, MAX_RETRY + 2):
        r = chat(
            model=MODEL,
            messages=messages,
            format=CheckedOrder.model_json_schema(),
            options={"temperature": 0},
        )
        try:
            return CheckedOrder.model_validate_json(r.message.content, context={"memo": memo})
        except ValidationError as e:
            errors = [f"{'.'.join(map(str, err['loc'])) or '전체'}: {err['msg']}" for err in e.errors()]
            messages.append({"role": "assistant", "content": r.message.content})
            messages.append({
                "role": "user",
                "content": "방금 답에 다음 문제가 있어. 메모를 다시 읽고 고친 JSON만 답해 줘.\n- " + "\n- ".join(errors),
            })
    return None  # 사람이 확인할 목록으로
```

### 결과 1: 모델이 검증 규칙만 맞추는 쪽으로 고쳤다

먼저 `total_in_memo` 규칙 없이 돌렸습니다. 첫 번째 메모에서 이런 일이 생겼습니다.

```text
[1] 김하늘 고객님. 노트 3권(권당 2,500원), 볼펜 10자루(자루당 800원) 주문. 합계 15,500원, 카드 결제.
  1번째 시도 검증 실패:
    - 전체: Value error, 수량×단가의 합(6,258,000원)이 total_price(15,500원)와 다릅니다
  결과: 2번째 시도에 검증 통과, 그러나 정답과 다름
    total_price: 모델=6258000 / 정답=15500
```

합이 맞지 않는다고 알려 주자, 모델은 틀린 수량(2500)을 고치는 대신 **맞았던 합계를 6,258,000원으로 바꿔** 검증을 통과했습니다. 규칙이 하나뿐이면 모델은 그 규칙을 만족하는 가장 쉬운 길로 갈 수 있습니다. 6건의 결과는 검증 통과 후 오답 4건, 끝내 실패 2건이었고 정답은 없었습니다.

### 결과 2: 규칙을 더하면 틀린 답이 "실패"로 바뀐다

`--check-total`로 합계도 메모에 나오는 금액이어야 한다는 규칙을 켜고 다시 돌렸습니다.

| | 검증 통과·정답 | 검증 통과·오답 | 끝내 실패 |
|---|---|---|---|
| 기본 규칙 | 0/6 | 4/6 | 2/6 |
| 합계 규칙 추가 | 0/6 | 1/6 | 5/6 |

정답은 여전히 없습니다. 검증은 모델을 똑똑하게 만들어 주지 않습니다. 달라진 것은 **조용히 통과하던 오답 4건 중 3건이 실패로 드러났다**는 점입니다. 실패한 건은 사람이 확인하면 되지만, 통과한 오답은 아무도 모르는 채로 남습니다.

남은 오답 1건은 "무통장 입금"을 `card`로 분류한 메모입니다. `card`는 허용된 값이고 다른 숫자와 모순되지도 않아서 어떤 규칙에도 걸리지 않았습니다. 재시도도 이 실험에서는 한 번도 정답을 만들어 내지 못했습니다. 같은 상품을 두 번 적은 메모는 세 번 모두 같은 실수를 반복했습니다.

## 6. 프롬프트에 예시를 넣어 다시 돌리기

검증이 걸러 주는 역할이라면, 정답률을 올리는 것은 프롬프트의 몫입니다. Ollama 문서는 스키마를 프롬프트에도 적어 주는 것이 좋다고 하고, OpenAI 문서는 실수가 보이면 지시를 고치고 예시를 넣으라고 합니다. 4번과 5번에서 본 실수에 맞춰 지시를 구체적으로 바꾸고 예시 하나를 넣었습니다.

{% raw %}
```python
PROMPT = """아래 주문 메모에서 주문 정보를 뽑아 JSON으로 답해 줘.
- customer_name: 주문한 사람 이름
- items: 상품 목록. 상품 하나에 한 번만 적어. name에는 상품 이름만, quantity에는 몇 개인지, unit_price에는 한 개 가격(원)
- total_price: 메모에 적힌 전체 금액(원). 직접 계산하지 말고 메모의 숫자를 그대로 써
- payment: 결제 방법. 카드는 card, 계좌 이체·무통장 입금은 bank_transfer, 현금은 cash
- phone: 전화번호. 메모에 없으면 null

예시 메모:
오세린 고객님. 지우개 4개(개당 500원), 연필 2다스(다스당 6,000원) 주문. 합계 14,000원, 무통장 입금.
예시 답:
{{"customer_name": "오세린", "items": [{{"name": "지우개", "quantity": 4, "unit_price": 500}}, {{"name": "연필", "quantity": 2, "unit_price": 6000}}], "total_price": 14000, "payment": "bank_transfer", "phone": null}}

주문 메모:
{memo}"""
```
{% endraw %}

`str.format()`을 쓰기 때문에 예시 JSON의 중괄호는 두 번씩 적었습니다. 같은 검증 규칙(합계 규칙 포함)과 재시도 코드로 다시 돌린 결과입니다.

| | 검증 통과·정답 | 검증 통과·오답 | 끝내 실패 |
|---|---|---|---|
| 처음 프롬프트 | 0/6 | 1/6 | 5/6 |
| 지시 보강 + 예시 1개 | 5/6 | 0/6 | 1/6 |

5건이 첫 번째 시도에 검증을 통과했고 정답과도 일치했습니다. 나머지 1건은 "형광펜 5개 묶음 4세트" 메모입니다. 모델은 세 번 모두 수량을 5로 읽었고, 합계 규칙에 걸려 사람이 확인할 목록으로 넘어갔습니다. 틀린 답이 통과한 경우는 없었습니다.

다만 이 숫자를 그대로 믿으면 안 됩니다. 메모가 6건뿐이고, 실패를 본 뒤에 그 6건에 맞춰 프롬프트를 고쳤으며, 예시가 메모들과 비슷한 모양입니다. 새로운 모양의 메모에서도 같은 결과가 나온다는 보장이 없습니다. 실제로 쓰려면 프롬프트를 고칠 때 보지 않은 메모로 따로 확인해야 합니다.

## 7. 한계와 주의할 점

### 출력이 중간에 끊기면 스키마를 줘도 깨진다

스키마를 넘겼다고 항상 완성된 JSON이 오는 것은 아닙니다. 최대 생성 토큰 수를 정하는 `num_predict`를 일부러 40으로 줄여 요청해 봤습니다.

```python
r = chat(
    model=MODEL,
    messages=[{"role": "user", "content": PROMPT.format(memo=ORDERS[4]["memo"])}],
    format=Order.model_json_schema(),
    options={"temperature": 0, "num_predict": 40},
)
print(r.done_reason)
print(r.message.content)
```

```text
length
{"customer_name": "정민서", "items": [{"name": "파일철", "quantity": 20, "unit_price": 1200}, {"name
```

응답이 끝난 이유를 알려 주는 `done_reason`이 `stop`이 아니라 `length`였고, JSON은 중간에서 끊겼습니다. `model_validate_json()`은 `json_invalid` 오류를 냈습니다. 목록이 길어질 수 있는 스키마라면 `done_reason`을 확인하고, 검증 코드는 스키마를 쓰더라도 꼭 남겨 두세요.

### 검증 규칙이 잡지 못하는 것

- **그럴듯한 오답:** 허용된 값 안에서 틀린 분류, 원문에 나오는 다른 숫자를 가져온 경우는 규칙으로 잡기 어렵습니다. 중요한 데이터는 일부를 뽑아 사람이 정답과 비교해 보는 절차가 필요합니다.
- **규칙에 맞추는 수정:** 5번에서 본 것처럼 모델이 오류 메시지를 만족시키려고 맞는 값을 바꿀 수 있습니다. 재시도로 통과한 답도 믿을 수 있는 것은 아닙니다.
- **너무 엄격한 규칙:** "원문에 그대로 나와야 한다"는 규칙은 `"A4용지"`와 `"A4 용지"`처럼 띄어쓰기만 달라도 실패합니다. 실패가 늘면 사람이 볼 양이 늘어납니다.
- **없는 값 채우기:** 이번 실험에서는 전화번호가 없는 메모에서 모두 `null`이 나왔지만, 6건으로 확인한 것일 뿐입니다. 값이 없을 수 있는 필드는 `None`을 허용하고 원문 대조 규칙을 함께 두는 편이 안전합니다.

### 그 밖에 확인할 것

- **지원 범위:** Ollama 문서에는 Ollama의 클라우드가 현재 구조화 출력을 지원하지 않는다고 적혀 있습니다. 이 글은 내 컴퓨터에서 도는 모델로만 확인했습니다. 다른 API는 지원하는 JSON 스키마 범위가 서로 다르니 각 공식 문서를 확인하세요.
- **개인정보:** 주문 정보에는 이름과 전화번호가 들어갑니다. 로컬 모델은 입력이 컴퓨터 밖으로 나가지 않지만, 재시도 과정을 로그로 남기면 개인정보가 로그 파일에 쌓입니다. 실제 고객 데이터를 다룰 때는 사내 규정과 보관 기준을 먼저 확인하세요.
- **라이선스:** `gemma3`는 Gemma Terms of Use를 따릅니다. 업무나 서비스에 쓰기 전에 `ollama show gemma3:1b`와 모델 페이지에서 조건을 확인하세요.
- **모델에 따른 차이:** 이 글의 정답 수는 1B급의 작은 모델 하나와 메모 6건의 결과입니다. 모델과 데이터가 달라지면 숫자도 달라지므로, 자신의 데이터로 직접 재 보는 것이 가장 정확합니다.

## 마무리

- `format` 없이 "JSON으로 답해 줘"라고만 하면 답이 코드 블록에 싸여 올 수 있습니다. 이 글의 실험에서는 10번 모두 `json.loads()`가 실패했습니다.
- `format="json"`은 JSON 문법만 맞춰 줍니다. 키와 값의 모양까지 맞추려면 `format`에 JSON 스키마를 넘깁니다.
- Pydantic 모델 하나로 스키마 만들기(`model_json_schema()`)와 응답 검증(`model_validate_json()`)을 함께 처리할 수 있습니다.
- 스키마는 모양만 정합니다. 형식 검증을 통과한 6건 중 모든 값이 맞은 것은 처음에 0건이었습니다.
- 합계 일치, 원문 대조 같은 규칙을 검증에 넣으면 조용히 통과하던 오답을 실패로 드러낼 수 있습니다. 정답률을 올린 것은 검증이 아니라 구체적인 지시와 예시였습니다.
- 검증을 통과한 답도 틀릴 수 있습니다. 재시도 횟수를 제한하고, 실패한 건과 표본 일부는 사람이 확인하세요.

다음 글에서는 답이 완성되기를 기다리지 않고 나오는 대로 보여 주는 스트리밍 응답을 다룰 예정입니다.

## 참고 자료

- Ollama, [Structured Outputs](https://docs.ollama.com/capabilities/structured-outputs)
- Ollama, [Structured outputs (블로그)](https://ollama.com/blog/structured-outputs), 2024-12-06
- Ollama, [Generate a chat message (Chat API)](https://docs.ollama.com/api/chat)
- Pydantic, [Models](https://docs.pydantic.dev/latest/concepts/models/)
- Pydantic, [Validators](https://docs.pydantic.dev/latest/concepts/validators/)
- Pydantic, [Fields](https://docs.pydantic.dev/latest/concepts/fields/)
- Pydantic, [JSON Schema](https://docs.pydantic.dev/latest/concepts/json_schema/)
- OpenAI, [Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- Anthropic, [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- Google, [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
