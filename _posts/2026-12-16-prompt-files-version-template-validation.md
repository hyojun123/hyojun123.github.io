---
layout: post
title: '프롬프트 코드에서 관리하기: 파일 분리, 버전 붙이기, 템플릿 변수 검증'
author : 효준
date: 2026-12-16 17:00
tags: [ai]
image: /files/covers/links.jpg
---

## 프롬프트가 코드 여기저기에 흩어져 있을 때

LLM 기능을 처음 붙일 때는 프롬프트를 함수 안에 문자열로 적어 둡니다. 기능이 늘면 그 문자열이 여러 파일에 흩어지고, 누가 언제 어떤 문장을 바꿨는지 찾기 어려워집니다. "어제부터 요약이 이상해졌다"는 말을 들어도 어제 나간 프롬프트가 무엇이었는지 바로 답하지 못합니다.

변수를 끼워 넣는 부분도 조용히 망가집니다. 변수 이름에 오타가 나거나 값이 빠져도 LLM 호출은 오류 없이 끝나고, 그럴듯한 답이 돌아옵니다. 일반 코드라면 예외가 났을 실수가 프롬프트에서는 품질 저하로만 나타납니다.

이 글은 프롬프트를 **파일로 분리하고, 버전을 붙이고, 변수를 보내기 전에 검증하는** 가장 작은 구조를 파이썬 표준 라이브러리만으로 만듭니다. 새로 설치할 것은 없고, 핵심 코드는 파일 두 개에 110줄 남짓입니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Python 3.15.2, Ollama 0.40.22, `qwen4:latest` 모델로 직접 돌려 본 것입니다. 모델 답은 컴퓨터 사양, 버전, 모델에 따라 달라질 수 있습니다. 예제의 쇼핑몰 이름과 고객 문의는 모두 설명을 위해 지어낸 가상의 내용입니다.

## 1. 공식 문서가 권하는 방향

OpenAI의 Prompting 가이드는 프롬프트를 애플리케이션 코드처럼 다루라고 안내합니다. 운영에 쓰는 프롬프트는 코드로 관리하는 버전 있는 모듈에 두고, 프롬프트 변경은 그 변경이 뒷받침하는 기능과 같은 풀 리퀘스트에서 검토하라고 합니다. 되돌리기와 비교에는 git 기록, 릴리스 태그, 기능 플래그를 쓰라고 적혀 있습니다.

같은 문서는 프롬프트 변수를 타입이 있는 함수 인자나 검증된 입력 객체로 바꾸라고도 권합니다. 프롬프트 변경은 테스트와 평가 사례로 덮고, 그 점검이 배포 과정에서 함께 돌게 하라는 내용도 있습니다. Anthropic 문서도 테스트 사례를 만들고 프롬프트를 고친 뒤 다시 평가하는 과정을 반복하라고 설명하고, 이전 버전과 견주는 A/B 비교를 정량 평가 방법으로 듭니다.

정리하면 세 가지입니다. 프롬프트는 **코드 저장소 안에**, **버전을 구분할 수 있게**, **검증을 거쳐** 나가야 합니다. 아래에서는 이 세 가지를 순서대로 만듭니다.

## 2. 먼저 함정부터: 문자열로 다룰 때 생기는 일

구조를 만들기 전에, 흔한 방식에서 실제로 무엇이 잘못되는지 재현해 봤습니다. 모델 호출 없이 파이썬만으로 확인할 수 있습니다.

### str.format과 JSON 예시

프롬프트에 출력 형식을 JSON으로 적으면 중괄호가 들어갑니다. `str.format`은 그 중괄호를 변수로 읽습니다.

```python
FORMAT_PROMPT = '문의를 요약해. 형식: {"summary": "..."}\n문의: {inquiry}'
FORMAT_PROMPT.format(inquiry=INQUIRY)
```

```text
KeyError: '"summary"'
```

파이썬 문서에 따르면 `str.format`에서 중괄호 글자를 그대로 쓰려면 두 번 겹쳐 써야 합니다. JSON 예시가 길어질수록 프롬프트 파일을 읽기가 어려워지고, 겹쳐 쓰기를 한 군데 빠뜨리면 위와 같은 오류가 납니다.

### replace를 이어 붙일 때

`replace`를 여러 번 이어 쓰면 오류는 나지 않습니다. 대신 앞에서 넣은 사용자 입력이 뒤의 치환 대상이 됩니다.

```python
REPLACE_PROMPT = "너는 {shop_name} 상담 보조야.\n문의: {inquiry}"
user_text = "제 주문이 왜 {shop_name} 창고에 그대로 있죠?"
REPLACE_PROMPT.replace("{inquiry}", user_text).replace("{shop_name}", "달빛상점")
```

```text
너는 달빛상점 상담 보조야.
문의: 제 주문이 왜 달빛상점 창고에 그대로 있죠?
```

고객이 쓴 글자가 바뀌어 모델에 전달됐습니다. 치환은 한 번에 끝나야 하고, 넣은 값을 다시 훑으면 안 됩니다.

### string.Template의 두 메서드

표준 라이브러리의 `string.Template`은 `$이름` 표기를 씁니다. 중괄호를 건드리지 않으므로 JSON 예시를 그대로 적을 수 있습니다. 다만 메서드가 둘이고 성격이 다릅니다.

```python
T = Template("고객 등급은 $customer_grade야.\n문의: $inquiry")
T.safe_substitute(inquiry=INQUIRY)   # 변수 하나를 빠뜨림
T.substitute(inquiry=INQUIRY)
```

```text
[safe_substitute]
고객 등급은 $customer_grade야.
문의: 지난주에 산 무선 이어폰 왼쪽이 안 들려요. 환불해 주세요.

[substitute]
KeyError: 'customer_grade'
```

`safe_substitute`는 빠진 변수를 `$customer_grade`라는 글자 그대로 남깁니다. 파이썬 문서도 이 메서드가 잘못된 템플릿을 조용히 넘어가므로 다른 의미에서는 안전하지 않을 수 있다고 적어 두었습니다. 프롬프트에는 `substitute`를 써야 합니다.

### substitute도 놓치는 것

`substitute`는 빠진 변수는 잡지만, **남는 값**은 그냥 무시합니다.

```python
OLD = Template("문의: $inquiry")
OLD.substitute(inquiry=INQUIRY, customer_grade="VIP")
```

```text
문의: 지난주에 산 무선 이어폰 왼쪽이 안 들려요. 환불해 주세요.
```

프롬프트 파일에서 고객 등급 문장을 지웠는데 코드는 계속 등급을 넘기는 상황입니다. 오류가 없으니 "등급을 반영하고 있다"고 믿게 됩니다. 반대로 파일 쪽 변수에 오타(`$inqury`)가 있으면 `KeyError: 'inqury'`가 나는데, 이 오류는 그 프롬프트가 처음 실행되는 순간에야 드러납니다.

### 본문에 $ 글자가 있을 때

```python
MONEY = Template("환불액이 $50 이상이면 팀장 승인이 필요해.\n문의: $inquiry")
MONEY.substitute(inquiry=INQUIRY)
```

```text
ValueError: Invalid placeholder in string: line 1, col 6
```

금액을 적은 `$50`이 잘못된 변수 표기로 읽혔습니다. `$$50`으로 쓰면 `$50`으로 나옵니다. 실행하지 않고 미리 알아내려면 `is_valid()`를 쓰면 되고, 위 템플릿에서는 `False`가 나왔습니다. `is_valid()`와, 템플릿 속 변수 이름을 돌려주는 `get_identifiers()`는 파이썬 3.11에서 추가됐습니다.

한글 조사는 걱정하지 않아도 됩니다. `$customer_name님`은 `customer_name`까지만 변수로 읽혀 "김하늘님"으로 치환됐습니다. 영문자나 숫자가 바로 붙을 때만 `${grade}등급`처럼 중괄호로 감싸면 됩니다. 값 안에 `$shop_name`이라는 글자가 들어 있어도 다시 치환되지 않는 것도 확인했습니다.

| 방식 | 변수 누락 | 남는 값 | JSON 중괄호 | 넣은 값 재치환 |
|---|---|---|---|---|
| `str.format` | `KeyError` | 무시 | 겹쳐 써야 함 | 없음 |
| `replace` 이어 붙이기 | 글자 그대로 남음 | 무시 | 그대로 씀 | 생김 |
| `Template.safe_substitute` | 글자 그대로 남음 | 무시 | 그대로 씀 | 없음 |
| `Template.substitute` | `KeyError` | 무시 | 그대로 씀 | 없음 |

표의 칸은 모두 같은 환경에서 실행해 확인한 결과입니다. 어느 방식도 남는 값은 잡아 주지 않으므로, 이 부분은 직접 검사해야 합니다.

## 3. 파일 구성

```text
prompt-files/
├── prompts/
│   └── inquiry_summary/
│       ├── v1.txt        # 프롬프트 본문
│       ├── v2.txt
│       └── meta.json     # 지금 쓰는 버전, 버전별 변수 선언
├── prompts.lock.json     # 공개한 버전의 내용 해시
├── prompt_store.py       # 읽기·검증·치환
├── check_prompts.py      # 배포 전 점검
└── call.py               # 모델 호출
```

프롬프트 하나가 폴더 하나이고, 버전 하나가 파일 하나입니다. 본문을 `.txt`로 빼 두면 프롬프트만 고친 변경이 코드 변경과 섞이지 않아 리뷰에서 바뀐 문장만 보입니다. 기획자나 상담 팀처럼 코드를 읽지 않는 사람도 파일을 열어 볼 수 있습니다.

`v2.txt`는 다음과 같습니다. JSON 예시의 중괄호를 그대로 적었습니다.

```text
너는 $shop_name 고객센터의 상담 보조야.
아래 고객 문의를 상담원이 빨리 읽을 수 있게 요약해.

규칙:
- summary는 한국어 한 문장, 40자 이내로 써.
- 고객이 환불을 요구하면 needs_refund를 true로, 아니면 false로 해.
- 고객 등급은 $customer_grade야. 등급이 VIP면 priority를 "high"로, 아니면 "normal"로 해.

아래 형식의 JSON 하나만 출력해. 다른 말은 붙이지 마.
{"summary": "...", "needs_refund": false, "priority": "normal"}

<문의>
$inquiry
</문의>
```

`v1.txt`는 가게 이름과 문의만 받아 한국어 한 문장으로 요약하라는 더 짧은 프롬프트입니다. `meta.json`에는 지금 쓰는 버전과, 버전마다 받아야 하는 변수를 적습니다.

```json
{
  "active": "v2",
  "variables": {
    "v1": ["shop_name", "inquiry"],
    "v2": ["shop_name", "customer_grade", "inquiry"]
  }
}
```

변수를 파일에서 읽어 낼 수 있는데도 따로 선언하는 이유가 있습니다. 선언이 있어야 "파일에 적힌 변수"와 "코드가 넘기기로 한 변수"가 어긋났을 때 프롬프트를 실행하기 전에 알 수 있습니다. `active`를 한 줄로 둔 것은 되돌리기를 위해서입니다. v2에 문제가 생기면 이 값만 `v1`로 바꿔 배포하면 됩니다.

## 4. 읽기와 검증: prompt_store.py

```python
"""프롬프트 파일을 읽어 검증하고, 버전 정보를 붙여 돌려준다. 표준 라이브러리만 쓴다."""
import hashlib
import json
from dataclasses import dataclass
from pathlib import Path
from string import Template

PROMPT_DIR = Path(__file__).parent / "prompts"


class PromptError(Exception):
    """프롬프트 파일이나 넣는 값이 잘못됐을 때."""


@dataclass(frozen=True)
class Prompt:
    name: str
    version: str
    sha: str            # 파일 내용 SHA-256의 앞 12자
    variables: frozenset
    template: Template

    @property
    def id(self) -> str:
        return f"{self.name}@{self.version}+{self.sha}"

    def render(self, **values: str) -> str:
        missing = self.variables - values.keys()
        extra = values.keys() - self.variables
        if missing or extra:
            raise PromptError(
                f"{self.id}: 빠진 변수 {sorted(missing)}, 모르는 변수 {sorted(extra)}"
            )
        for key, value in values.items():
            if not isinstance(value, str) or not value.strip():
                raise PromptError(f"{self.id}: '{key}' 값이 비어 있거나 문자열이 아님")
        return self.template.substitute(values)


def load(name: str, version: str | None = None) -> Prompt:
    folder = PROMPT_DIR / name
    meta = json.loads((folder / "meta.json").read_text(encoding="utf-8"))
    version = version or meta["active"]
    if version not in meta["variables"]:
        raise PromptError(f"{name}: meta.json에 {version}의 변수 선언이 없음")

    raw = (folder / f"{version}.txt").read_bytes()
    template = Template(raw.decode("utf-8"))
    if not template.is_valid():
        raise PromptError(f"{name}@{version}: 잘못된 $ 표기가 있음 ($ 글자는 $$로 써야 함)")

    found = frozenset(template.get_identifiers())
    declared = frozenset(meta["variables"][version])
    if found != declared:
        raise PromptError(
            f"{name}@{version}: 파일에만 있는 변수 {sorted(found - declared)}, "
            f"선언에만 있는 변수 {sorted(declared - found)}"
        )
    sha = hashlib.sha256(raw).hexdigest()[:12]
    return Prompt(name, version, sha, found, template)
```

검증은 두 곳에서 합니다. `load`는 **파일 자체**를 봅니다. `$` 표기가 올바른지, 파일 속 변수가 선언과 정확히 같은지 확인합니다. `render`는 **넘어온 값**을 봅니다. 빠진 변수, 모르는 변수, 빈 값을 모두 거절한 뒤에야 `substitute`를 부릅니다. 2장의 표에서 어느 방식도 잡지 못한 "남는 값"을 여기서 막습니다.

<img src="{{ site.baseurl }}/files/prompt-files-version-template-validation/prompt-load-flow.svg" alt="저장소의 prompts/inquiry_summary 폴더(v1.txt, v2.txt, meta.json)에서 load가 active 버전을 읽어 $ 표기와 변수 선언을 검사하고 SHA-256 앞 12자를 계산한 뒤, render가 빠진 변수·모르는 변수·빈 값을 검사하고 치환해 LLM에 보내며, 답과 함께 inquiry_summary@v2+6190d15d297f를 남기는 흐름. check_prompts.py는 배포 전에 모든 버전을 읽어 prompts.lock.json의 해시와 비교한다" style="max-width:100%;height:auto;">

실행해 보면 이렇게 거절합니다.

```text
불러온 프롬프트: inquiry_summary@v2+6190d15d297f / 변수: ['customer_grade', 'inquiry', 'shop_name']

[변수 누락]
PromptError: inquiry_summary@v2+6190d15d297f: 빠진 변수 ['customer_grade'], 모르는 변수 []

[모르는 변수]
PromptError: inquiry_summary@v2+6190d15d297f: 빠진 변수 [], 모르는 변수 ['order_id']

[빈 값]
PromptError: inquiry_summary@v2+6190d15d297f: 'inquiry' 값이 비어 있거나 문자열이 아님
```

빈 값 검사는 예제라서 한 줄로 끝냈습니다. 실제로는 길이 상한, 허용하는 값 목록(등급은 `VIP`와 `일반`뿐) 같은 규칙을 변수마다 더하게 됩니다. OpenAI 문서가 말한 "검증된 입력 객체"가 이 자리에 해당하고, 규칙이 많아지면 [Pydantic 모델](/2026/11/27/ollama-structured-output-pydantic/)로 옮기는 편이 낫습니다.

## 5. 버전: 이름표와 내용 해시를 함께

프롬프트 식별자는 `inquiry_summary@v2+6190d15d297f` 모양으로 만들었습니다. `v2`는 사람이 붙인 이름표이고, 뒤의 12자는 파일 내용의 SHA-256 해시 앞부분입니다. 파이썬 문서에 따르면 `hexdigest()`는 다이제스트를 16진수 문자열로 돌려줍니다.

둘을 함께 쓰는 이유는 이름표만으로는 내용이 같다는 보장이 없기 때문입니다. 누군가 급하게 `v2.txt`를 제자리에서 고치면 이름은 여전히 v2인데 다른 프롬프트가 나갑니다. 해시는 한 글자만 바뀌어도 달라지므로, 로그에 남은 식별자만 보고 "같은 프롬프트였는지"를 가릴 수 있습니다.

규칙은 하나입니다. **한 번 공개한 버전 파일은 고치지 않고, 바꿀 때는 새 파일을 만듭니다.** 이 규칙을 사람의 기억에 맡기지 않으려고 잠금 파일을 둡니다.

```json
{
  "inquiry_summary@v1": "5a299a41c2cb",
  "inquiry_summary@v2": "6190d15d297f"
}
```

## 6. 배포 전 점검: check_prompts.py

점검 스크립트는 모든 프롬프트의 모든 버전을 `load`해 보고, 해시를 잠금 파일과 비교합니다. 문제가 하나라도 있으면 종료 코드 1로 끝나므로 CI나 커밋 전 훅에 그대로 걸 수 있습니다.

```python
def main() -> int:
    add_new = "--add-new" in sys.argv
    lock = json.loads(LOCK.read_text(encoding="utf-8")) if LOCK.exists() else {}
    problems = []

    for folder in sorted(p for p in PROMPT_DIR.iterdir() if p.is_dir()):
        meta = json.loads((folder / "meta.json").read_text(encoding="utf-8"))
        files = {p.stem for p in folder.glob("v*.txt")}
        if meta["active"] not in files:
            problems.append(f"{folder.name}: active={meta['active']} 파일이 없음")
        for version in sorted(files):
            key = f"{folder.name}@{version}"
            try:
                prompt = load(folder.name, version)
            except PromptError as e:
                problems.append(str(e))
                continue
            if key not in lock:
                if add_new:
                    lock[key] = prompt.sha
                    print(f"추가  {key}  {prompt.sha}")
                else:
                    problems.append(f"{key}: 잠금 파일에 없는 새 버전 (--add-new로 추가)")
            elif lock[key] != prompt.sha:
                problems.append(
                    f"{key}: 공개한 버전의 내용이 바뀜 "
                    f"(잠금 {lock[key]} → 지금 {prompt.sha}). 새 버전 파일을 만드세요"
                )
            else:
                print(f"OK    {key}  {prompt.sha}")

    if add_new:
        LOCK.write_text(json.dumps(lock, indent=2, ensure_ascii=False) + "\n", encoding="utf-8")
    for p in problems:
        print("문제 ", p)
    return 1 if problems else 0
```

`--add-new`는 잠금 파일에 없는 새 버전만 추가하고, 이미 있는 값은 덮어쓰지 않습니다. 덮어쓰는 옵션을 만들면 "점검이 실패하니 옵션으로 넘어가자"가 되어 잠금의 의미가 사라집니다.

### 세 가지 실수를 넣어 보기

**공개한 v2를 제자리에서 고친 경우.** `40자 이내`를 `60자 이내`로 바꾸고 점검을 돌렸습니다.

```bash
python3 check_prompts.py; echo "exit=$?"
```

```text
OK    inquiry_summary@v1  5a299a41c2cb
문제  inquiry_summary@v2: 공개한 버전의 내용이 바뀜 (잠금 6190d15d297f → 지금 59b0ed5b716e). 새 버전 파일을 만드세요
exit=1
```

**v3를 만들면서 변수 이름에 오타를 낸 경우.** `$inquiry`를 `$inqury`로 적은 `v3.txt`를 넣었습니다. 선언을 빠뜨렸을 때와 선언을 넣은 뒤의 결과입니다.

```text
문제  inquiry_summary: meta.json에 v3의 변수 선언이 없음
```

```text
문제  inquiry_summary@v3: 파일에만 있는 변수 ['inqury'], 선언에만 있는 변수 ['inquiry']
```

**v3 본문에 `$50`을 적은 경우.**

```text
문제  inquiry_summary@v3: 잘못된 $ 표기가 있음 ($ 글자는 $$로 써야 함)
```

세 경우 모두 종료 코드는 1이었고, 모델은 한 번도 부르지 않았습니다. 2장에서 실행 시점에야 드러나던 오타와 `$` 오류가 배포 전 단계로 옮겨 왔습니다.

## 7. 모델에 보내고, 어떤 버전의 답인지 남기기

호출 코드는 프롬프트 문장을 한 줄도 갖고 있지 않습니다. 이름으로 불러와 값을 넣고, 답과 함께 식별자를 찍습니다. `call.py`에서 핵심만 추리면 다음과 같습니다.

```python
MODEL = "qwen4:latest"

def chat(prompt: str) -> tuple[str, int]:
    body = {
        "model": MODEL,
        "messages": [{"role": "user", "content": prompt}],
        "stream": False,
        "think": False,
        "options": {"temperature": 0, "seed": 42, "num_predict": 200},
    }
    req = urllib.request.Request(
        "http://localhost:11434/api/chat",
        data=json.dumps(body).encode("utf-8"),
        headers={"Content-Type": "application/json"},
    )
    start = time.perf_counter()
    with urllib.request.urlopen(req, timeout=600) as res:
        data = json.load(res)
    return data["message"]["content"].strip(), round((time.perf_counter() - start) * 1000)


p = load("inquiry_summary", version)      # version이 None이면 active
text = p.render(shop_name="달빛상점", customer_grade=grade, inquiry=inquiry)
output, ms = chat(text)
print(json.dumps({"prompt": p.id, "model": MODEL, "grade": grade, "ms": ms, "output": output}, ensure_ascii=False))
```

Ollama 문서에 따르면 `think`를 `false`로 보내면 생각 과정 출력을 요청하지 않습니다. 이 글에서 쓴 모델은 생각 기능이 있어서, 짧은 요약만 받으려고 껐습니다. 타임아웃과 재시도는 [LLM 호출 실패 대응](/2026/12/12/llm-call-failure-handling/) 글의 함수를 쓰면 되고, 여기서는 생략했습니다.

### v1과 v2를 같은 문의로 돌린 결과

지어낸 문의 세 건을 두 버전에 넣었습니다. 아래는 로그에서 식별자와 답만 추린 것입니다.

| 문의(등급) | `inquiry_summary@v1+5a299a41c2cb` | `inquiry_summary@v2+6190d15d297f` |
|---|---|---|
| 이어폰 왼쪽이 안 들림, 환불 요청(VIP) | `**지난주 구매 무선 이어폰 좌측 불량으로 환불 요청**` | `{"summary": "무선 이어폰 좌측 불량으로 환불 요청", "needs_refund": true, "priority": "high"}` |
| 주문한 지 일주일인데 배송 준비 중(일반) | `**주문 1일 경과·아직 배송 준비 중 — 배송 예정일 문의**` | `{"summary": "주문 1주일 경과, 배송 일정 문의", "needs_refund": false, "priority": "normal"}` |
| 회원 등급이 언제 오르는지(일반) | `"이번 달 20만 원 이상 구매했는데 회원 등급 상승 시점을 문의합니다."` | `{"summary": "회원 등급 산정 기준 및 시점 문의", "needs_refund": false, "priority": "normal"}` |

v1은 형식을 정하지 않아서 답마다 굵은 글씨 표시나 따옴표가 제각각 붙었습니다. 두 번째 문의에서는 "일주일"을 "1일"로 잘못 옮겼습니다. v2는 세 건 모두 지정한 JSON 한 줄로 답했고 기간도 맞게 적었습니다. 세 건으로 어느 버전이 낫다고 말할 수는 없지만, 이런 차이를 볼 때 "어느 답이 어느 프롬프트에서 나왔는지"가 로그에 적혀 있어야 비교가 됩니다.

걸린 시간은 표에서 뺐습니다. 실험하는 동안 같은 모델을 다른 작업이 함께 쓰고 있어서 한 건에 200초 넘게 기다렸고, 이 숫자는 모델의 속도를 보여 주지 못합니다.

### 변수가 빠진 채로 보내면

검증을 건너뛰면 어떻게 되는지도 확인했습니다. 첫 번째 문의(VIP 고객)를 v2에 넣되 `safe_substitute`로 `customer_grade`를 빠뜨렸습니다. 모델이 받은 프롬프트에는 "고객 등급은 $customer_grade야."라는 문장이 그대로 들어 있습니다.

```text
{"prompt": "inquiry_summary@v2+6190d15d297f", "note": "customer_grade 누락", "output": "{\"summary\": \"무선 이어폰 좌측 불량으로 환불 요청\", \"needs_refund\": true, \"priority\": \"normal\"}"}
```

오류는 없었고 JSON 형식도 완벽했습니다. 달라진 것은 `priority` 하나입니다. 등급을 제대로 넣었을 때 `"high"`였던 값이 `"normal"`이 됐습니다. VIP 고객의 환불 요청이 보통 우선순위로 내려갔는데, 형식 검사로는 잡히지 않고 답만 봐서는 이상한 점을 알 수 없습니다. `render`가 모델을 부르기 전에 예외를 내야 하는 이유입니다.

## 8. 실무에서는 이렇게 씁니다

### 새 버전을 내는 순서

1. `v3.txt`를 새로 만들고 `meta.json`의 `variables`에 v3를 선언합니다. `active`는 아직 v2입니다.
2. `python3 check_prompts.py --add-new`로 잠금 파일에 v3를 추가합니다.
3. `load("inquiry_summary", "v3")`로 버전을 지정해 평가 사례를 돌립니다. 방법은 [프롬프트 회귀 테스트](/2026/12/10/prompt-regression-test-unittest/) 글에 정리했습니다.
4. 결과가 괜찮으면 `active`를 `v3`로 바꿉니다. 프롬프트 파일, 선언, 잠금, 변수를 넘기는 코드가 한 풀 리퀘스트에 들어갑니다.
5. 문제가 생기면 `active`만 되돌립니다. v2 파일은 그대로 있으므로 되돌린 뒤 나가는 프롬프트는 예전과 글자 하나까지 같습니다.

### 무엇을 변수로 뺄까

변수는 요청마다 달라지는 값에만 씁니다. 가게 이름, 고객 등급, 문의 본문이 그렇습니다. "40자 이내" 같은 규칙 값을 변수로 빼면 같은 버전 이름으로 다른 프롬프트가 나가게 되어 버전의 의미가 흐려집니다. 규칙을 바꾸고 싶으면 새 버전을 만드는 쪽이 추적하기 쉽습니다.

사용자가 쓴 글은 예제의 `<문의>`처럼 구분 표시 안에 넣습니다. Google의 프롬프트 설계 문서도 XML 형태의 태그나 마크다운 제목 같은 구분 표시를 한 프롬프트 안에서 일관되게 쓰라고 권합니다. 다만 태그로 감싼다고 입력 속 지시가 무력해지는 것은 아닙니다. 그 문제는 [프롬프트 인젝션](/2026/12/05/prompt-injection-hidden-instructions-defense/) 글에서 따로 다뤘습니다.

### 모델 이름도 함께 고정합니다

프롬프트 버전이 같아도 모델이 바뀌면 답이 달라집니다. OpenAI 문서는 운영 애플리케이션을 특정 모델 스냅숏에 고정하고, 모델 버전을 바꾸거나 올릴 때 프롬프트 성능을 지켜볼 평가를 만들어 두라고 권합니다. 로컬 모델도 사정은 같으므로, 로그에는 프롬프트 식별자와 모델 이름을 나란히 남깁니다. 위 예제의 로그 한 줄에 `prompt`와 `model`이 함께 들어 있는 이유입니다.

## 9. 한계와 주의할 점

### 형식 검증이지 품질 검증이 아닙니다

이 글의 점검은 변수가 맞게 들어갔는지, 버전이 몰래 바뀌지 않았는지만 봅니다. 프롬프트가 좋은 답을 내는지는 알려 주지 않습니다. 새 버전이 예전 버전보다 나은지는 평가 사례를 돌려야 알 수 있고, 모델 답은 형식이 맞아도 내용이 틀릴 수 있으니 따로 확인해야 합니다.

### 잠금 파일은 실수를 막을 뿐입니다

잠금 파일도 저장소 안의 파일이라 손으로 고칠 수 있습니다. 악의적인 변경을 막는 장치가 아니라, 급하게 제자리에서 고치는 실수를 리뷰 전에 드러내는 장치입니다. 최종 방어선은 풀 리퀘스트 리뷰와 git 기록입니다.

### string.Template의 범위

`string.Template`에는 조건문과 반복문이 없습니다. 예시 목록을 개수만큼 늘어놓는 프롬프트라면 코드에서 문자열을 만들어 변수 하나로 넘기거나 템플릿 엔진을 써야 합니다. 템플릿 엔진을 쓰더라도 "빠진 변수와 남는 값을 보내기 전에 거절한다"는 원칙은 그대로 적용하면 됩니다.

### 프롬프트 파일에 넣으면 안 되는 것

프롬프트 파일은 저장소에 그대로 남고 리뷰하는 사람 모두가 봅니다. API 키, 내부 주소, 실제 고객의 이름이나 문의를 예시로 넣지 마세요. few-shot 예시가 필요하면 지어낸 문장을 쓰고, 실제 데이터를 써야 한다면 사내 개인정보 규정을 먼저 확인합니다. 모델 라이선스도 확인 대상입니다. 이 글에서 쓴 모델은 `ollama show`에 Apache License로 표시됐는데, 업무에 쓰기 전에는 모델 페이지의 조건을 직접 읽어 보세요.

## 마무리

- 프롬프트 본문은 코드에서 떼어 파일로 두고, 버전 하나를 파일 하나로 관리합니다.
- 치환은 `Template.substitute`로 한 번에 하고, `safe_substitute`와 `replace` 이어 붙이기는 피합니다.
- `substitute`도 남는 값은 잡지 않으므로, 빠진 변수·모르는 변수·빈 값을 보내기 전에 직접 거절합니다.
- 버전은 사람이 붙인 이름표와 내용 해시를 함께 쓰고, 공개한 파일은 고치지 않습니다.
- 점검 스크립트를 배포 과정에 걸어, 오타와 몰래 바뀐 버전을 모델을 부르기 전에 잡습니다.

이번 글에서는 식별자를 답 옆에 한 줄 찍는 데서 멈췄습니다. 다음 글에서는 프롬프트 버전, 입력, 출력, 지연 시간을 로그로 남겨 문제를 추적하는 방법을 다루겠습니다.

## 참고 자료

- OpenAI, [Prompting](https://developers.openai.com/api/docs/guides/prompting)
- OpenAI, [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)
- Anthropic, [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- Google, [Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies)
- Python Software Foundation, [string — Common string operations](https://docs.python.org/3/library/string.html)
- Python Software Foundation, [hashlib — Secure hashes and message digests](https://docs.python.org/3/library/hashlib.html)
- Ollama, [Generate a chat message](https://docs.ollama.com/api/chat)
- Ollama, [Thinking](https://docs.ollama.com/capabilities/thinking)
