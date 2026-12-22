---
layout: post
title: 'LLM 일괄 처리 실무: 문서 수천 건을 동시 실행 수 제한·건별 저장·이어 돌리기로 끝까지 돌리는 법'
author : 효준
date: 2026-12-22 17:00
tags: [ai]
image: /files/covers/kage-idc.jpg
---

## 1,800번째에서 끊기면 처음부터 다시 돌릴 건가요

회의록 2,000건을 요약하거나 고객 문의 5,000건에 라벨을 붙이는 일은 보통 스크립트 하나로 시작합니다. `for` 문으로 한 건씩 LLM을 부르고, 결과를 리스트에 모았다가 마지막에 파일로 씁니다. 이 스크립트는 문서가 100건일 때는 잘 돌지만, 수천 건이 되면 세 가지 문제를 만납니다.

너무 느려서 동시에 여러 건을 보내면 제공사의 호출 한도에 걸려 `429`가 쏟아집니다. 한 건이 예외를 내면 전체가 멈춥니다. 그리고 1,800번째에서 네트워크가 끊기거나 노트북이 잠들면, 메모리에만 있던 1,799건의 결과와 그만큼의 비용이 함께 사라집니다.

이 글에서는 파이썬 표준 라이브러리와 SQLite만으로 **동시 실행 수를 제한하고, 결과를 건별로 저장하고, 중간에 끊겨도 같은 명령으로 이어 돌리는** 일괄 처리 실행기를 만듭니다. 실행기와 저장소를 합쳐 160줄이고, 핵심은 "결과를 어디에 언제 쓰는가"와 "다시 실행했을 때 무엇을 건너뛰는가"를 정하는 것입니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Python 3.15.2, SQLite 3.54.1에서 직접 돌려 본 것입니다. Ollama는 0.40.22가 설치돼 있지만 이 글에서는 쓰지 않았고, LLM은 한 건을 0.02초 뒤에 "요약"해 돌려주는 **가짜 함수**로 대신했습니다. 시간과 횟수는 환경에 따라 달라질 수 있습니다.

## 1. 개념: 제공사의 Batch API가 하는 일을 먼저 봅니다

직접 만들기 전에, 주요 LLM 제공사가 일괄 처리를 어떤 모양으로 제공하는지 보면 설계의 기준이 생깁니다. Anthropic의 Message Batches와 OpenAI의 Batch API는 구조가 거의 같습니다.

| 항목 | Anthropic Message Batches | OpenAI Batch API |
|---|---|---|
| 건별 식별자 | `custom_id` (1~64자) | `custom_id` (요청마다 고유) |
| 결과 순서 | 요청 순서와 다를 수 있음 | 입력 줄 순서와 다를 수 있음 |
| 한 묶음 한도 | 요청 100,000건 또는 256MB | 요청 50,000건, 입력 파일 200MB |
| 처리 시간 | 대부분 1시간 안, 24시간 지나면 만료 | 완료 기한 24시간 |
| 요금 | 표준 요금의 50% | 동기 API 대비 50% 할인 |

두 문서 모두 결과를 순서가 아니라 `custom_id`로 맞추라고 안내합니다. Anthropic은 건별 결과를 `succeeded`, `errored`, `canceled`, `expired` 네 가지로 나눠 돌려주고, 각 요청을 서로 독립적으로 처리한다고 설명합니다. 한도와 요금은 바뀔 수 있으니 쓰기 전에 공식 문서를 다시 확인하세요.

여기서 가져올 원칙은 세 가지입니다.

- **건마다 변하지 않는 식별자**를 붙이고, 결과는 식별자로 찾습니다.
- **성공과 실패를 건별로** 기록합니다. 한 건의 실패가 다른 건을 막지 않습니다.
- 끝난 뒤에 실패한 건만 골라 **다시 보낼 수 있어야** 합니다.

결과를 바로 받을 필요가 없고 하루를 기다릴 수 있다면 제공사의 Batch API가 요금 면에서 유리합니다. 반대로 몇 분 안에 결과가 필요하거나, 로컬 모델이나 사내 게이트웨이처럼 Batch API가 없는 곳을 부른다면 아래처럼 직접 실행기를 만들어야 합니다. 그때도 위 세 원칙은 그대로 씁니다.

## 2. 전체 구조

구성 요소는 셋입니다. 할 일과 결과를 함께 담는 SQLite 표, 동시에 진행 중인 건수를 제한하는 실행기, 그리고 LLM 호출 함수입니다.

<img src="{{ site.baseurl }}/files/llm-bulk-batch-concurrency-resume/batch-resume-flow.svg" alt="일괄 처리 흐름도. 기본 키가 job과 doc_id인 SQLite items 표에서 pending과 다시 해 볼 failed만 실행기로 넘어가고 done은 건너뛴다. 실행기는 진행 중인 건을 최대 workers건으로 유지하면서 동시 호출 한도가 4인 LLM을 부르고, 한 건이 끝날 때마다 메인 스레드에서 한 트랜잭션으로 저장한 뒤 빈자리에 다음 건을 넣는다. 중간에 끊기면 같은 명령을 다시 실행해 pending부터 이어 간다." style="max-width:100%;height:auto;">

예제 파일은 다음과 같습니다.

| 파일 | 역할 |
|---|---|
| `fake_llm.py` | 가짜 LLM. 동시 호출이 4를 넘으면 `429`처럼 거절 |
| `store.py` | 건별 결과 저장소 (SQLite) |
| `runner.py` | 동시 실행 수 제한, 종료 신호 처리, 실행 요약 출력 |
| `demo.py`, `test_batch.py` | 실험 3개와 단위 테스트 6개 |

가짜 LLM에는 실패를 두 종류 심어 두었습니다. 400건에 한 건은 내용이 빈 문서라서 몇 번을 불러도 실패하고(`BadInput`), 50건에 한 건은 첫 시도에서만 시간 초과가 납니다(`TimeoutError`). 이 둘을 다르게 다루는 것이 뒤에서 중요해집니다.

## 3. 저장소: 할 일 목록과 결과를 한 표에

### 표 설계

```sql
CREATE TABLE IF NOT EXISTS items (
  job        TEXT NOT NULL,      -- 작업 이름@프롬프트 버전
  doc_id     INTEGER NOT NULL,
  input      TEXT NOT NULL,
  status     TEXT NOT NULL DEFAULT 'pending',   -- pending, done, failed
  result     TEXT,
  error      TEXT,
  retryable  INTEGER NOT NULL DEFAULT 1,
  attempts   INTEGER NOT NULL DEFAULT 0,
  updated_at REAL,
  PRIMARY KEY (job, doc_id)
);
```

기본 키 `(job, doc_id)`가 앞에서 본 `custom_id` 역할을 합니다. `job`에는 `minutes-summary@v1`처럼 **프롬프트 버전을 함께** 넣습니다. 프롬프트를 고치면 `@v2`가 되어 2,000건이 새 할 일로 잡히고, `@v1`의 결과는 그대로 남아 비교할 수 있습니다. 프롬프트에 버전을 붙이는 방법은 [프롬프트를 코드에서 관리하기](/2026/12/16/prompt-files-version-template-validation/) 글에서 다뤘습니다.

### 등록은 몇 번을 해도 안전하게

```python
def load(self, job, docs):
    """할 일을 등록한다. 이미 있는 줄은 건드리지 않는다."""
    with self.db:
        self.db.executemany(
            "INSERT OR IGNORE INTO items (job, doc_id, input) VALUES (?, ?, ?)",
            [(job, doc_id, text) for doc_id, text in docs],
        )
```

SQLite 문서는 `IGNORE`를 "제약을 어긴 그 한 줄만 건너뛰고 나머지는 정상 처리한다"고 설명합니다. 덕분에 실행기는 시작할 때마다 전체 문서를 다시 등록해도 됩니다. 이미 `done`인 줄은 그대로이고, 새로 생긴 문서만 `pending`으로 들어갑니다. "처음 실행"과 "이어서 실행"을 구분하는 옵션이 필요 없어집니다.

### 무엇을 다시 할지는 쿼리 하나로

```python
MAX_ATTEMPTS = 3

def todo(self, job):
    """아직 안 했거나, 다시 해 볼 만한 실패만 돌려준다."""
    return self.db.execute(
        "SELECT doc_id, input, attempts FROM items "
        "WHERE job = ? AND (status = 'pending' "
        "   OR (status = 'failed' AND retryable = 1 AND attempts < ?)) "
        "ORDER BY doc_id",
        (job, MAX_ATTEMPTS),
    ).fetchall()
```

이어 돌리기의 전부가 이 `WHERE` 절입니다. `done`은 빠지고, 실패 중에서도 `retryable = 1`이면서 3번 미만으로 시도한 건만 다시 대상이 됩니다. 빈 문서처럼 다시 해도 똑같이 실패할 건을 계속 부르면 비용만 나가므로, 저장할 때 다시 해 볼 실패인지를 함께 적어 둡니다.

### 저장은 한 건이 끝날 때마다

```python
def save_done(self, job, doc_id, result):
    with self.db:   # 한 건 = 한 트랜잭션
        self.db.execute(
            "UPDATE items SET status = 'done', result = ?, error = NULL, "
            "attempts = attempts + 1, updated_at = ? WHERE job = ? AND doc_id = ?",
            (result, time.time(), job, doc_id),
        )
```

결과를 모았다가 마지막에 한꺼번에 쓰지 않고, 한 건이 끝나는 즉시 커밋합니다. 이렇게 해야 프로세스가 어느 순간에 죽어도 그때까지 끝난 건이 남습니다. 실패를 적는 `save_failed`도 같은 모양이고 `error`와 `retryable`을 함께 씁니다.

## 4. 실행기: 진행 중인 건수를 일정하게 유지하기

```python
def run(store, job, workers, stop):
    todo = store.todo(job)
    it = iter(todo)
    running = {}                      # future -> doc_id
    ok = failed = 0
    with ThreadPoolExecutor(max_workers=workers) as pool:
        while True:
            # 진행 중인 건이 workers개가 될 때까지만 새로 넣는다.
            while not stop.is_set() and len(running) < workers:
                row = next(it, None)
                if row is None:
                    break
                doc_id, text, attempts = row
                running[pool.submit(call_llm, doc_id, text, attempts + 1)] = doc_id
            if not running:
                break
            finished, _ = wait(running, return_when=FIRST_COMPLETED)
            for fut in finished:      # 저장은 메인 스레드 한 곳에서만 한다.
                doc_id = running.pop(fut)
                try:
                    store.save_done(job, doc_id, fut.result())
                    ok += 1
                except fake_llm.BadInput as e:
                    store.save_failed(job, doc_id, str(e), retryable=False)
                    failed += 1
                except Exception as e:
                    store.save_failed(job, doc_id, f"{type(e).__name__}: {e}", retryable=True)
                    failed += 1
    return len(todo), ok, failed
```

이 함수에는 설계 결정이 세 가지 들어 있습니다.

**2,000건을 한꺼번에 `submit`하지 않습니다.** `ThreadPoolExecutor`는 최대 `max_workers`개의 스레드로 실행하므로 전부 넣어도 동시 호출 수는 지켜집니다. 하지만 그렇게 하면 대기 중인 건이 실행기 안에 쌓여서, 멈추고 싶을 때 이미 넣은 건을 하나씩 취소해야 합니다. 진행 중인 건을 `workers`개로 유지하고 `wait(..., return_when=FIRST_COMPLETED)`로 하나가 끝날 때마다 다음 건을 넣으면, 멈출 때는 넣기만 그만두면 됩니다.

**DB에 쓰는 곳은 메인 스레드 하나입니다.** 파이썬 `sqlite3` 연결은 기본값(`check_same_thread=True`)에서 만든 스레드가 아닌 곳에서 쓰면 `ProgrammingError`를 냅니다. 워커 스레드는 LLM 호출만 하고 값을 돌려주며, 저장은 메인 스레드가 합니다. SQLite는 WAL 모드에서도 쓰는 쪽은 한 번에 하나뿐이라서, 쓰는 곳을 하나로 모아도 손해가 없습니다.

**예외는 건별로 받습니다.** `fut.result()`가 예외를 다시 던지므로 여기서 잡아 `failed`로 기록하고 다음 건으로 넘어갑니다. 예외 종류에 따라 `retryable`을 다르게 적는 것도 이 자리입니다.

### 429는 호출 함수 안에서 처리합니다

```python
def call_llm(doc_id, text, attempt):
    """429를 받으면 안내받은 시간에 무작위 지연을 더해 기다렸다가 다시 부른다."""
    for _ in range(8):
        try:
            return fake_llm.summarize(doc_id, text, attempt)
        except fake_llm.RateLimited as e:
            time.sleep(e.retry_after * (1 + random.random()))
    raise TimeoutError("429가 계속됨")
```

Anthropic 문서는 한도를 넘으면 `429`를 돌려주고, 응답에 `retry-after` 헤더가 있으면 그 초만큼 기다렸다 다시 시도하라고 안내합니다. 실제 호출 함수에는 타임아웃과 빈 답 처리도 들어가야 하는데, 그 내용은 [LLM 호출 실패 대응](/2026/12/12/llm-call-failure-handling/) 글에 정리했습니다. 일괄 처리 쪽에서는 "호출 함수가 끝내 실패하면 그 건을 `failed`로 적는다"만 책임집니다.

### 종료 신호를 받으면 넣기만 멈춥니다

```python
stop = threading.Event()

def on_signal(signum, frame):
    print("[중단 요청] 새 건은 넣지 않고 진행 중인 건만 끝냅니다", flush=True)
    stop.set()

signal.signal(signal.SIGTERM, on_signal)
signal.signal(signal.SIGINT, on_signal)
```

`Ctrl+C`나 배포 때의 `SIGTERM`을 받으면 `stop`만 켭니다. 실행기는 새 건을 넣지 않고, 이미 보낸 호출의 결과는 받아서 저장한 뒤 끝납니다. 이미 보낸 호출은 비용이 나간 것이므로 결과를 버리지 않는 편이 낫습니다.

## 5. 실행 결과

### 실험 1: workers를 늘리면 빨라질까

문서 400건을 `workers`만 바꿔 가며 돌렸습니다. 가짜 LLM은 동시 호출을 4건까지만 받습니다.

```bash
python3 demo.py
```

```text
== 실험 1: 400건, 제공사 동시 호출 한도 4 ==
workers  걸린 시간  429 횟수  최대 동시 호출  실패
      1       9.6초         0               1     9
      2       4.9초         0               2     9
      4       2.4초         0               4     9
      8       2.4초       119               4    19
     16       2.4초       341               4    27
```

한도인 4까지는 `workers`에 비례해 빨라졌습니다. 그 뒤로는 8이든 16이든 2.4초로 같았고, 늘어난 것은 `429` 횟수와 실패 건수뿐입니다. 실패 9건은 원래 심어 둔 것(첫 시도 시간 초과 8건, 빈 문서 1건)이고, `workers` 8에서 늘어난 10건과 16에서 늘어난 18건은 `429`를 8번 연속으로 받아 포기한 건입니다.

실제 제공사에서는 손해가 더 큽니다. OpenAI 문서는 실패한 요청도 분당 한도에 들어갈 수 있다고 적고 있고, Anthropic 문서는 사용량이 갑자기 늘면 분당 한도 안에서도 `429`가 날 수 있으니 일괄 작업은 낮은 속도로 시작해 요청을 고르게 보내라고 안내합니다. **`workers`는 한도보다 낮게 잡고 시작해, `429`가 0인 것을 확인하며 올립니다.**

### 실험 2: kill -9로 죽이고 다시 실행하기

2,000건을 `workers` 4로 돌리다 3초 뒤에 `kill -9`로 죽이고, 같은 명령을 다시 실행했습니다. 가짜 LLM이 받아들인 호출을 따로 파일에 적게 해서, DB에 저장된 것과 비교했습니다.

```text
== 실험 2: 2,000건을 돌리다 3초 뒤 kill -9, 그리고 다시 실행 ==
1회차: 강제 종료됨 (출력 없음)
   받아들여진 호출 481번, 결과가 저장된 호출 477번, 저장 못 한 호출 4번
2회차:
   [시작] 전체 2000건 중 끝난 건 465건은 건너뜀, 이번 대상 1533건
   [종료] 성공 1500건, 실패 33건, 9.6초, 429 0번
   [현황] done=1965 failed=35 pending=0
   받아들여진 호출 2014번, 결과가 저장된 호출 2010번, 저장 못 한 호출 4번
3회차:
   [시작] 전체 2000건 중 끝난 건 1965건은 건너뜀, 이번 대상 30건
   [종료] 성공 30건, 실패 0건, 0.2초, 429 0번
   [현황] done=1995 failed=5 pending=0
4회차:
   [시작] 전체 2000건 중 끝난 건 1995건은 건너뜀, 이번 대상 0건
   [종료] 성공 0건, 실패 0건, 0.0초, 429 0번
   [현황] done=1995 failed=5 pending=0
남은 실패: [(13, '빈 문서', 0, 1), (413, '빈 문서', 0, 1), (813, '빈 문서', 0, 1), (1213, '빈 문서', 0, 1), (1613, '빈 문서', 0, 1)]
```

(3·4회차의 호출 수 줄은 줄였습니다. 4회차까지 받아들여진 호출은 모두 2,044번입니다.) 결과에서 볼 점은 네 가지입니다.

1. 강제 종료로 잃은 것은 호출은 했지만 저장하지 못한 **4건**, 곧 그 순간 진행 중이던 `workers` 수만큼입니다. `done`으로 저장된 465건은 다시 부르지 않았습니다.
2. 2회차는 끝난 465건을 건너뛰고 1,533건만 대상으로 잡았습니다. 2,000건에서 `done` 465건과 다시 하지 않을 빈 문서 2건을 뺀 수입니다.
3. 첫 시도에서 시간 초과가 난 건은 **다음 실행에서 저절로 다시** 처리됐습니다. 따로 재시도 명령을 만들지 않고, 대상이 0건이 될 때까지 같은 명령을 반복하면 됩니다.
4. 빈 문서 5건은 `retryable = 0`이라 한 번만 시도하고(`attempts` 1) 끝까지 `failed`로 남았습니다. 이 목록이 사람이 확인할 대상입니다.

전체 호출 2,044번은 문서 2,000건, 시간 초과로 다시 부른 40번, 강제 종료로 다시 부른 4번을 더한 값입니다. 결과를 메모리에만 뒀다면 1회차의 481번을 통째로 다시 불렀어야 합니다.

### 실험 3: SIGTERM은 잃는 것이 없습니다

같은 실험을 `kill -9` 대신 `SIGTERM`으로 했습니다.

```text
== 실험 3: 2,000건을 돌리다 3초 뒤 SIGTERM, 그리고 다시 실행 ==
1회차:
   [중단 요청] 새 건은 넣지 않고 진행 중인 건만 끝냅니다
   [시작] 전체 2000건 중 끝난 건 0건은 건너뜀, 이번 대상 2000건
   [종료] 성공 471건, 실패 12건, 2.9초, 429 0번
   [현황] done=471 failed=12 pending=1517
   받아들여진 호출 483번, 결과가 저장된 호출 483번, 저장 못 한 호출 0번
```

진행 중이던 건의 결과까지 저장하고 끝났기 때문에 저장 못 한 호출이 0번입니다. 남은 1,517건은 `pending`으로 남아 다음 실행에서 이어집니다. 배포나 예약 작업의 시간 제한 때문에 중간에 멈춰야 하는 환경이라면 이 처리 하나로 중복 호출을 없앨 수 있습니다.

### 테스트로 고정하기

이어 돌리기는 "다시 실행했을 때 호출 수가 늘지 않는가"로 검증합니다. 가짜 LLM의 호출 횟수를 세면 모델 없이도 확인할 수 있습니다.

```python
def test_second_run_skips_done(self):
    self.assertEqual(self.run_job(), (60, 57, 3))
    calls = fake_llm.stats["accepted"]
    self.assertEqual(self.run_job(), (2, 2, 0))          # 다시 해 볼 실패 2건만
    self.assertEqual(fake_llm.stats["accepted"], calls + 2)
    self.assertEqual(self.run_job(), (0, 0, 0))          # 빈 문서는 다시 하지 않음
```

```text
Ran 6 tests in 1.979s
OK
```

나머지 테스트는 다시 등록해도 `done`이 초기화되지 않는지, 프롬프트 버전을 바꾸면 전체가 새 대상이 되는지, 동시 호출이 `workers`를 넘지 않는지, 3번 실패하면 더 시도하지 않는지를 확인합니다. 가짜 LLM을 테스트에 쓰는 방법은 [가짜 LLM 서버로 테스트하기](/2026/12/19/fake-llm-server-unittest/) 글을 참고하세요.

## 6. 실무에서 정해 둘 것

| 항목 | 이 예제 | 정할 때 볼 것 |
|---|---|---|
| 동시 실행 수 | 4 | 제공사 한도보다 낮게 시작하고 `429`가 0인지 보며 조정 |
| 건별 식별자 | `(job, doc_id)` | 다시 실행해도 같은 문서에 같은 값이 나와야 함. 목록의 순번은 쓰지 않기 |
| 최대 시도 | 3번 | 실행 한 번에 한 번씩 시도. 넘으면 사람이 확인 |
| 다시 하지 않을 실패 | 빈 문서 | 입력 오류, 길이 초과, 형식 검증 실패처럼 다시 해도 같은 결과인 것 |
| 커밋 단위 | 한 건 | 느리면 여러 건씩 묶되, 묶은 만큼 강제 종료 때 다시 부르게 됨 |

- **먼저 작게 돌립니다.** 2,000건을 한 번에 돌리기 전에 `--docs 20`처럼 일부만 돌려 결과를 눈으로 확인합니다. 프롬프트가 틀린 것을 2,000건 뒤에 알면 그만큼의 비용을 버립니다.
- **실행 요약을 꼭 출력합니다.** 건너뛴 건수, 이번 대상, 성공·실패, `429` 횟수를 매번 찍어 두면 "왜 오늘은 오래 걸렸나"를 로그만 보고 알 수 있습니다.
- **비용 한도와 연결합니다.** 다시 부른 호출도 비용입니다. 사용자나 작업별 한도를 둔다면 [사용량 한도 장부](/2026/12/20/llm-usage-quota-ledger/)처럼 호출 전에 예약하고 끝난 뒤 정산하는 방식과 함께 씁니다.
- **API로 접수받는다면** 이 실행기를 [작업 접수·상태 조회 API](/2026/12/21/llm-long-job-async-api/)의 워커 안에서 돌리면 됩니다. 그 글에서 한계로 남겼던 "재시도하면 처음부터 다시 돈다"는 문제가 건별 저장으로 풀립니다.

## 7. 한계와 주의할 점

### 정확히 한 번이 아닙니다

실험 2에서 본 것처럼 호출과 저장 사이에 프로세스가 죽으면 그 건은 다시 호출됩니다. 요약이나 분류처럼 결과를 덮어써도 되는 작업은 문제가 없지만, 결과로 메일을 보내거나 결제를 하는 식의 부수 효과가 있다면 그 동작은 일괄 처리 밖에서 `done`이 된 건만 따로 처리해야 합니다.

### 같은 작업을 두 프로세스가 동시에 돌리면 안 됩니다

이 예제에는 "누가 이 건을 가져갔다"는 표시가 없습니다. 실행기를 두 개 띄우면 둘 다 같은 `pending`을 읽어 같은 문서를 두 번 부릅니다. 여러 프로세스나 여러 서버로 나눠 돌리려면 건을 가져갈 때 표시하고 임대 시간을 두는 방식이 필요하며, [앞 글](/2026/12/21/llm-long-job-async-api/)의 `claim`과 임대가 그 방법입니다.

### 입력이 바뀐 것은 알아채지 못합니다

`INSERT OR IGNORE`는 같은 `doc_id`가 이미 있으면 새 내용을 무시합니다. 문서가 수정됐는데 식별자가 같다면 옛 요약이 `done`으로 남습니다. 입력의 해시를 함께 저장해 달라지면 `pending`으로 되돌리거나, 식별자에 문서 버전을 넣어야 합니다.

### done은 "맞다"가 아닙니다

`done`은 모델이 오류 없이 답했다는 뜻일 뿐입니다. 수천 건을 사람이 다 볼 수는 없으니, 저장하기 전에 형식과 길이를 코드로 검증하고 검증에 실패한 건은 `failed`로 적습니다. 그리고 `done` 중 일부를 무작위로 뽑아 사람이 확인하는 절차를 두는 것이 좋습니다.

### 저장소에는 원문이 그대로 쌓입니다

`items` 표에는 입력 문서와 모델의 답이 그대로 들어갑니다. 회의록이나 고객 문의에는 개인정보와 사내 정보가 섞여 있을 수 있으니, DB 파일의 보관 위치와 기간, 접근 권한을 회사 규정에 맞춰 정해야 합니다. 외부 제공사의 Batch API를 쓸 때도 결과가 일정 기간 제공사 쪽에 보관됩니다. Anthropic 문서는 배치 결과를 생성 후 29일 동안 받을 수 있다고 밝히고 있으니, 보내기 전에 [개인정보 가리기](/2026/12/09/llm-pii-masking-regex-restore/)와 제공사의 데이터 보관 조건을 함께 확인하세요.

### 스레드와 SQLite는 시작점입니다

이 예제는 한 프로세스 안의 스레드 몇 개와 파일 하나짜리 DB를 가정합니다. 동시 실행이 수백 개로 늘거나 서버가 여러 대라면 비동기 방식과 PostgreSQL 같은 공용 DB로 옮기는 것을 검토해야 합니다. 그때도 건별 식별자, 건별 상태, 조건에 맞는 건만 다시 고르는 쿼리는 그대로 가져갑니다.

## 마무리

- 건마다 변하지 않는 식별자를 붙이고, 프롬프트 버전을 작업 이름에 넣습니다.
- 결과는 한 건이 끝날 때마다 DB에 커밋합니다. 강제 종료로 잃는 것은 진행 중이던 `workers`건뿐입니다.
- 이어 돌리기는 별도 기능이 아니라 "`done`이 아닌 건만 고르는 쿼리"와 "몇 번을 해도 안전한 등록"입니다.
- `workers`를 제공사 한도보다 높이면 빨라지지 않고 `429`와 실패만 늘어납니다.
- 다시 해 볼 실패와 다시 해도 소용없는 실패를 구분해 적고, 남은 실패 목록은 사람이 봅니다.
- 종료 신호를 받으면 새 건만 멈추고 진행 중인 건은 저장한 뒤 끝냅니다.

## 참고 자료

- Anthropic, [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- Anthropic, [Rate limits](https://platform.claude.com/docs/en/api/rate-limits)
- OpenAI, [Batch API](https://developers.openai.com/api/docs/guides/batch)
- OpenAI, [Rate limits](https://developers.openai.com/api/docs/guides/rate-limits)
- Python Software Foundation, [concurrent.futures — Launching parallel tasks](https://docs.python.org/3/library/concurrent.futures.html)
- Python Software Foundation, [sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3/library/sqlite3.html)
- SQLite, [Write-Ahead Logging](https://www.sqlite.org/wal.html)
- SQLite, [The ON CONFLICT Clause](https://www.sqlite.org/lang_conflict.html)
