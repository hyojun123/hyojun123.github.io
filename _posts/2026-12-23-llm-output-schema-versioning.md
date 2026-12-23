---
layout: post
title: 'LLM 출력 스키마 버전 관리: 필드 추가·이름 변경에도 저장된 옛 결과가 깨지지 않게 하는 법'
author : 효준
date: 2026-12-23 17:00
tags: [ai]
image: /files/covers/solid-state-logic.jpg
---

## 필드 이름 하나 바꿨는데, 지난달 결과가 전부 비어 보입니다

LLM에게 고객 문의를 분석시켜 JSON으로 저장하는 기능을 떠올려 보세요. 처음에는 `category`, `urgent`, `summary` 세 필드로 충분했습니다. 시간이 지나 `needs_reply`를 추가하고, `category`를 `topic`으로 바꾸고, 참·거짓이던 `urgent`를 세 단계 `priority`로 나누게 됩니다.

프롬프트와 Pydantic 모델을 함께 고치면 새 결과는 잘 나옵니다. 문제는 이미 저장해 둔 결과입니다. 운이 좋으면 옛 결과를 읽을 때 오류가 나고, 운이 나쁘면 오류 없이 값만 사라집니다.

이 글에서는 저장하는 JSON 옆에 **스키마 버전**을 남기고, 읽을 때 옛 결과를 한 버전씩 올려 현재 모양으로 맞추는 방법을 정리합니다. 필드 추가, 이름 변경, 의미 변경을 각각 어떻게 다룰지와 이를 지키는 테스트까지 다룹니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Python 3.14.0, Pydantic 2.14.4에서 직접 돌려 본 것입니다. Ollama는 0.40.22가 설치돼 있지만 이 글에서는 모델을 부르지 않았고, LLM의 출력은 직접 만든 가상의 JSON으로 대신했습니다. 라이브러리 버전 등 환경에 따라 결과가 달라질 수 있습니다.

## 1. 개념: 바꾸는 것은 코드지만, 깨지는 것은 데이터입니다

저장된 데이터의 모양이 시간에 따라 바뀌는 문제는 LLM 이전부터 있었습니다. 메시지 스키마를 관리하는 Confluent Schema Registry 문서는 호환성을 방향으로 나눕니다.

| 방향 | 뜻 | 먼저 배포할 쪽 |
|---|---|---|
| BACKWARD | 새 스키마로 옛 데이터를 읽을 수 있음 | 읽는 쪽 |
| FORWARD | 옛 스키마로 새 데이터를 읽을 수 있음 | 쓰는 쪽 |
| FULL | 양쪽 모두 가능 | 순서 상관없음 |

저장된 LLM 결과에 꼭 필요한 것은 BACKWARD입니다. 지난달에 저장한 JSON을 오늘의 코드가 읽어야 하기 때문입니다. FORWARD는 서버를 여러 대 두고 차례로 교체할 때 문제가 됩니다. 새 서버가 저장한 결과를 아직 교체되지 않은 옛 서버가 읽을 수 있습니다.

### 변경은 세 종류로 나눠 봅니다

- **필드 추가**: 옛 결과에는 값이 없습니다. "없다"를 어떻게 표현할지 정해야 합니다.
- **이름 변경**: 값은 있는데 키가 다릅니다. 옮겨 주기만 하면 됩니다.
- **의미 변경**: 자료형이나 선택지가 바뀝니다. 옛 값을 새 값으로 바꾸는 규칙을 사람이 정해야 합니다.

## 2. 가장 위험한 실수: 이름을 바꾸면서 기본값 주기

옛 결과를 읽다가 `Field required` 오류가 나면, 필드에 기본값을 주어 오류를 없애고 싶어집니다. 그 결과가 어떤지 보겠습니다.

```python
from pydantic import AliasChoices, BaseModel, Field

OLD = '{"category": "배송", "urgent": true, "summary": "배송이 사흘째 멈춤"}'

class Careless(BaseModel):
    topic: str | None = None      # category에서 이름을 바꿈
    summary: str

class Required(BaseModel):
    topic: str                    # 기본값 없음
    summary: str

class Renamed(BaseModel):
    topic: str = Field(validation_alias=AliasChoices("topic", "category"))
    summary: str
```

세 모델로 같은 옛 결과를 읽은 출력입니다.

```text
1) 기본값 있음 : topic=None summary='배송이 사흘째 멈춤'
2) 기본값 없음 : missing ('topic',)
3) AliasChoices: topic='배송' summary='배송이 사흘째 멈춤'
```

1번에는 오류가 없습니다. 하지만 저장된 "배송"은 사라지고 `None`이 되었습니다. Pydantic은 모르는 키를 기본적으로 무시하므로(`extra='ignore'`), 옛 키 `category`는 버려지고 새 키 `topic`은 기본값으로 채워집니다. 두 가지 편의가 겹쳐 데이터 손실을 감춘 셈입니다.

그래서 규칙을 하나 정해 두면 좋습니다. **기본값은 정말로 새로 생긴 필드에만 줍니다.** 이름을 바꾼 필드는 필수로 두고, 옛 이름을 읽는 길을 따로 만듭니다.

### 이름 변경만 있다면 AliasChoices로 충분합니다

3번의 `AliasChoices`는 앞에 적은 이름부터 차례로 찾습니다. 두 키가 모두 있으면 앞의 것이 이깁니다. 다시 저장하면 새 이름 `topic`으로 나가므로 읽는 코드도 그대로입니다.

주의할 점도 있습니다. 두 키가 모두 있으면 쓰이지 않은 쪽은 "모르는 키"로 취급됩니다. `extra="forbid"`를 켠 모델에 두 키를 모두 넣었더니 `extra_forbidden ('category',)` 오류가 났습니다.

필드 이름 한두 개를 바꾸는 정도라면 여기서 멈춰도 됩니다. 하지만 `urgent`를 `priority`로 바꾸는 것처럼 값까지 달라지면 별칭만으로는 해결되지 않습니다. 변경이 쌓일수록 모델 정의에 과거의 흔적도 늘어납니다. 이때부터 버전이 필요합니다.

## 3. 구조: 쓰는 틀과 읽는 틀을 나눕니다

모델 하나로 LLM 출력 검증과 저장된 값 읽기를 모두 맡기면 요구가 부딪힙니다. LLM에게는 모든 필드를 빠짐없이 달라고 해야 하지만, 옛 결과에는 없는 필드가 있기 때문입니다. 둘을 나누면 각각 단순해집니다.

<img src="{{ site.baseurl }}/files/llm-output-schema-versioning/upgrade-on-read.svg" alt="스키마 버전 관리 흐름도. 쓰기에서는 LLM 출력 JSON을 모든 필드가 필수이고 모르는 키를 거절하는 InquiryOutput으로 검사한 뒤 schema_version 3과 함께 저장한다. 읽기에서는 v1 결과를 v1_to_v2로 v2 모양으로, v2_to_v3으로 v3 모양으로 한 버전씩 올리고 검증해 Inquiry로 만들며, 서비스 코드는 이 모양만 본다. 현재 코드보다 새로운 v4 결과는 UnknownSchemaVersion 오류로 멈춘다." style="max-width:100%;height:auto;">

`schemas.py`에는 현재 모양만 적습니다. 과거의 모양은 여기에 남기지 않습니다.

```python
from typing import Literal
from pydantic import BaseModel, ConfigDict

CURRENT_VERSION = 3

Topic = Literal["배송", "환불", "계정", "기타"]
Priority = Literal["높음", "보통", "낮음"]

class InquiryOutput(BaseModel):
    """LLM에게 요구하는 틀(v3). 모든 필드가 필수이고 모르는 키는 거절한다."""
    model_config = ConfigDict(extra="forbid")

    topic: Topic
    priority: Priority
    summary: str
    needs_reply: bool

class Inquiry(BaseModel):
    """서비스 코드가 쓰는 틀. 옛 결과에 없던 값은 None(모름)이다."""
    model_config = ConfigDict(extra="forbid")

    topic: Topic
    priority: Priority
    summary: str
    needs_reply: bool | None = None
```

쓰는 틀을 엄격하게 두는 것은 제공사의 구조화 출력 규칙과도 맞습니다. OpenAI 문서는 모든 필드를 `required`에 넣고 객체마다 `additionalProperties: false`를 설정하라고 안내합니다. Anthropic의 스키마 규칙 문서도 객체의 `additionalProperties`는 `false`여야 한다고 적고 있습니다. `extra="forbid"`를 켠 Pydantic 모델은 JSON Schema에 이 값을 넣어 줍니다.

### 모르는 값은 None으로, 그럴듯한 값으로 채우지 않습니다

새 필드 `needs_reply`의 기본값을 `False`로 두면 편해 보입니다. 그러나 그러면 "답변이 필요 없다고 판단한 문의"와 "판단한 적이 없는 옛 문의"를 구분할 수 없습니다. 답변이 필요한 비율을 집계하면 옛 결과가 모두 "필요 없음"으로 세어집니다.

`None`으로 두면 화면에서는 "정보 없음"으로 보여 주고, 집계에서는 빼고, 꼭 필요하면 그 건만 다시 분석할 수 있습니다.

## 4. 저장: 버전은 모델이 아니라 코드가 적습니다

스키마 버전을 LLM이 채울 필드로 넣지 마세요. 모델이 잘못 적을 수 있고, 어차피 어떤 스키마를 보냈는지는 코드가 정확히 압니다. 버전은 JSON 바깥의 열로 두면 조회와 집계도 쉽습니다.

```python
DDL = """
CREATE TABLE IF NOT EXISTS llm_results (
  id             INTEGER PRIMARY KEY,
  schema_version INTEGER NOT NULL,
  prompt_version TEXT NOT NULL,
  payload        TEXT NOT NULL      -- 저장 당시의 JSON. 고치지 않는다
)
"""

def save(con, raw: str, prompt_version: str) -> int:
    out = InquiryOutput.model_validate_json(raw)      # 저장 전에 엄격하게 검사
    with con:
        cur = con.execute(
            "INSERT INTO llm_results(schema_version, prompt_version, payload) VALUES (?,?,?)",
            (CURRENT_VERSION, prompt_version, out.model_dump_json()),
        )
    return cur.lastrowid
```

스키마 버전과 프롬프트 버전은 따로 둡니다. 프롬프트 문구만 다듬으면 스키마는 그대로이고, 이때 스키마 버전까지 올리면 할 일 없는 변환 함수가 늘어납니다. 프롬프트 버전을 관리하는 방법은 [프롬프트를 파일로 관리하는 글](/2026/12/16/prompt-files-version-template-validation/)에서 다뤘습니다.

이미 버전 없이 저장해 온 결과가 있다면, 열을 추가하면서 기존 행을 `1`로 채우는 것이 출발점입니다. 단, 그 사이에 모양이 여러 번 바뀌었다면 키를 보고 구분해야 합니다. 예를 들어 `needs_reply`가 있으면 2, 없으면 1로 나눌 수 있습니다.

## 5. 읽기: 한 버전씩 올리는 작은 함수들

변환은 "바로 다음 버전으로 올리는 함수"만 만듭니다. v1을 v3으로 바로 바꾸는 함수는 만들지 않습니다. 그래야 v4가 생겼을 때 `v3_to_v4` 하나만 추가하면 됩니다.

```python
from schemas import CURRENT_VERSION, Inquiry

class UnknownSchemaVersion(Exception):
    pass

def v1_to_v2(d: dict) -> dict:
    """v2: needs_reply 추가. 옛 결과에서는 알 수 없으므로 None."""
    return {**d, "needs_reply": None}

def v2_to_v3(d: dict) -> dict:
    """v3: category -> topic 이름 변경, urgent(bool) -> priority(3단계)."""
    d = dict(d)
    d["topic"] = d.pop("category")
    d["priority"] = "높음" if d.pop("urgent") else "보통"
    return d

UPGRADES = {1: v1_to_v2, 2: v2_to_v3}

def load(version: int, payload: dict) -> Inquiry:
    if not 1 <= version <= CURRENT_VERSION:
        raise UnknownSchemaVersion(f"v{version} (이 코드는 v{CURRENT_VERSION}까지 읽음)")
    for v in range(version, CURRENT_VERSION):
        payload = UPGRADES[v](payload)
    return Inquiry.model_validate(payload)
```

변환 함수를 쓸 때 지킬 점은 세 가지입니다.

- **`d.pop("category")`처럼 옛 키를 반드시 요구합니다.** `d.get("category")`로 쓰면 키가 없을 때 조용히 `None`이 됩니다.
- **입력을 고치지 않고 복사본을 돌려줍니다.** Pydantic 문서도 before 검증기에서 입력값을 직접 바꾸는 일을 조심하라고 안내합니다.
- **변환 안에서 LLM을 부르지 않습니다.** 읽을 때마다 비용이 들고 결과도 달라질 수 있습니다. 다시 분석하려면 별도 작업으로 돌리고 새 행으로 저장합니다.

`urgent`를 바꾸는 줄에는 판단이 들어 있습니다. 옛 스키마에는 "낮음"이 없었으므로 `false`를 "보통"으로 옮겼습니다. 따라서 옛 결과에는 "낮음"이 나오지 않습니다. 버전 전후의 "낮음" 비율을 비교하면 안 된다는 뜻이니, 이런 규칙은 함수의 주석에 남겨 두세요.

### 여러 버전을 섞어 읽어 보기

v1, v2, v3 결과를 하나씩 넣고, 일부러 문제가 있는 두 행을 더했습니다. 하나는 지금 목록에 없는 분류 "반품"이 든 v1 결과이고, 다른 하나는 새 서버가 저장했다고 가정한 v4 결과입니다.

```text
1 topic='배송' priority='높음' summary='배송이 사흘째 멈춤' needs_reply=None
2 topic='환불' priority='보통' summary='환불 일정 문의' needs_reply=True
3 topic='계정' priority='낮음' summary='닉네임 변경 방법 문의' needs_reply=True
버전별: {"1": {"ok": 1, "fail": 1}, "2": {"ok": 1, "fail": 0}, "3": {"ok": 1, "fail": 0}, "4": {"ok": 0, "fail": 1}}
실패: (4, 1, 'ValidationError')
실패: (5, 4, 'UnknownSchemaVersion')
```

세 버전 모두 같은 모양으로 읽혔고, 문제가 있는 두 행은 값을 추측하지 않고 실패로 드러났습니다. "반품"은 선택지에서 뺀 분류를 옛 결과가 아직 쓰고 있는 경우입니다. `v2_to_v3`에서 옮길 곳을 정해 주면 됩니다.

```python
c = d.pop("category")
d["topic"] = {"반품": "환불"}.get(c, c)
```

이렇게 고쳐 다시 읽으니 4번 행이 `topic='환불'`로 읽혔습니다.

## 6. 배포 전에 확인할 것: 버전별 견본과 전체 점검

### 버전마다 견본 JSON을 하나씩 남깁니다

`fixtures/v1.json`, `v2.json`, `v3.json`에 버전별 결과를 저장해 두고, 모두 현재 코드로 읽히는지 테스트합니다. 견본은 한번 만들면 고치지 않습니다.

```python
def test_every_version_has_fixture_and_loads(self):
    for v in range(1, CURRENT_VERSION + 1):
        with self.subTest(version=v):
            self.assertIsInstance(load(v, fixture(v)), Inquiry)

def test_upgrade_chain_has_no_gap(self):
    self.assertEqual(set(UPGRADES), set(range(1, CURRENT_VERSION)))

def test_v1_values_survive(self):
    got = load(1, fixture(1))
    self.assertEqual((got.topic, got.priority, got.needs_reply), ("배송", "높음", None))
```

세 번째 테스트가 중요합니다. 2장의 `Careless`처럼 오류 없이 값만 사라지는 문제는 "읽힌다"만 확인해서는 잡히지 않습니다. 값이 그대로 옮겨졌는지까지 비교해야 합니다.

전체 테스트 7개는 모두 통과했습니다. 이어서 `CURRENT_VERSION`만 4로 올리고 변환 함수와 견본을 빠뜨려 보니, `KeyError: 3`과 `fixtures/v4.json`을 찾지 못했다는 오류로 테스트가 실패했습니다. 버전 숫자만 올리고 잊는 실수를 배포 전에 막아 줍니다.

### 저장된 결과 전체를 새 코드로 읽어 봅니다

견본은 내가 떠올린 모양만 담습니다. "반품"처럼 잊고 있던 값은 실제 데이터에만 있습니다. 그래서 배포 전에 저장된 행을 모두 읽어 버전별 성공·실패 수를 세는 점검을 한 번 돌립니다. 쓰기가 없는 작업이라 운영 데이터의 복제본에서 안전하게 돌릴 수 있습니다.

```python
def audit(con):
    report, errors = {}, []
    for rid, version in con.execute("SELECT id, schema_version FROM llm_results ORDER BY id"):
        row = report.setdefault(version, {"ok": 0, "fail": 0})
        try:
            read(con, rid)
            row["ok"] += 1
        except Exception as e:
            row["fail"] += 1
            errors.append((rid, version, type(e).__name__))
    return report, errors
```

### 배포는 읽는 쪽부터

서버가 여러 대라면 배포를 둘로 나눕니다. 먼저 v4를 **읽을 수 있지만 아직 v3으로 쓰는** 코드를 모든 서버에 배포합니다. 그다음 v4로 쓰기 시작합니다. 한 번에 바꾸면 교체 중인 옛 서버가 v4 결과를 만나 `UnknownSchemaVersion`을 냅니다. 이 예제는 읽는 버전과 쓰는 버전을 상수 하나로 쓰므로, 나눠서 배포하려면 `WRITE_VERSION`을 따로 두고 이전 출력 틀도 전환이 끝날 때까지 남겨야 합니다.

## 7. 한계와 주의할 점

- **옛 결과가 좋아지지는 않습니다.** 변환은 모양만 맞춥니다. 형식이 맞다고 내용이 맞는 것도 아니므로, LLM의 판단은 별도로 검증해야 합니다.
- **SQL로 JSON 안을 직접 조회하면 이 구조를 비켜 갑니다.** 원본에는 옛 키가 그대로 있기 때문입니다. 집계에 자주 쓰는 값은 변환한 뒤 별도 열이나 표에 저장하세요.
- **변환 함수가 너무 길어지면 정리합니다.** 옛 행을 한꺼번에 최신 버전으로 다시 저장하고, 옛 버전이 0건인 것을 확인한 뒤 함수를 지웁니다. 되돌릴 수 있게 원본을 백업해 두세요.
- **한번 뺀 키 이름을 다른 뜻으로 다시 쓰지 마세요.** Protocol Buffers 문서도 JSON처럼 필드 이름이 그대로 저장되는 형식에서는 옛 이름을 다시 쓰는 것이 위험할 수 있다며, 지운 이름을 예약해 두는 방법을 안내합니다.
- **스키마 변경은 호출 비용에도 영향을 줄 수 있습니다.** Anthropic 문서는 `output_config.format`을 바꾸면 해당 대화의 프롬프트 캐시가 무효가 된다고 설명합니다.
- **원본 보관에는 책임이 따릅니다.** 요약문에 고객의 개인정보가 섞일 수 있습니다. 보관 기간과 접근 권한은 사내 규정에 맞추고, 삭제 요청이 오면 백업까지 포함해 처리할 방법을 정해 두세요.

## 8. 마무리

지금 저장하는 LLM 결과에 버전이 없다면, `schema_version` 열부터 추가해 보세요. 변환 함수는 스키마가 실제로 바뀔 때 만들어도 늦지 않지만, 어떤 모양으로 저장했는지는 나중에 알아내기 어렵습니다.

- 기본값은 새로 생긴 필드에만 줍니다. 이름을 바꾼 필드에 주면 옛 값이 오류 없이 사라집니다.
- 이름만 바뀌었다면 `AliasChoices`로 충분하고, 의미까지 바뀌면 버전과 변환 함수를 씁니다.
- LLM에게 요구하는 틀은 엄격하게, 저장된 값을 읽는 틀은 "모름"을 표현할 수 있게 나눕니다.
- 버전은 코드가 적고, 원본 JSON은 고치지 않으며, 읽을 때 한 버전씩 올립니다.
- 버전별 견본 테스트와 저장된 행 전체 점검을 배포 전에 돌리고, 읽는 쪽부터 배포합니다.

LLM에게 정해진 모양의 JSON을 받는 방법이 처음이라면 [Ollama 구조화 출력과 Pydantic 글](/2026/11/27/ollama-structured-output-pydantic/)을 먼저 보세요. 변환으로 채울 수 없는 값을 다시 분석해야 한다면 [LLM 일괄 처리 글](/2026/12/22/llm-bulk-batch-concurrency-resume/)의 실행기를 활용할 수 있습니다.

## 참고 자료

- Pydantic, [Alias](https://pydantic.dev/docs/validation/latest/concepts/alias/)
- Pydantic, [Configuration](https://pydantic.dev/docs/validation/latest/api/pydantic/config/)
- Pydantic, [Validators](https://pydantic.dev/docs/validation/latest/concepts/validators/)
- OpenAI, [Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- Anthropic, [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- Anthropic, [Structured outputs schema rules](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules)
- Confluent, [Schema Evolution and Compatibility for Schema Registry on Confluent Platform](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html), 2026-11-09
- Google, [Language Guide (proto 3)](https://protobuf.dev/programming-guides/proto3/)
