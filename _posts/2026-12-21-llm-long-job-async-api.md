---
layout: post
title: '오래 걸리는 LLM 작업을 요청과 분리하기: 작업 접수·상태 조회·취소 API와 서버 재시작 뒤 복구'
author : 효준
date: 2026-12-21 17:00
tags: [ai]
image: /files/covers/traffic.jpg
---

## 요청 하나에 3분을 붙잡아 두면 생기는 일

긴 보고서 요약, 문서 수십 쪽 번역처럼 LLM을 여러 번 불러야 끝나는 기능은 몇 분씩 걸립니다. 이것을 HTTP 요청 하나 안에서 처리하면 중간의 프록시나 로드 밸런서가 먼저 연결을 끊고, 사용자는 새로고침을 누르고, 서버는 같은 작업을 두 번 돌립니다. 배포하느라 서버를 다시 켜면 돌던 작업은 흔적도 없이 사라집니다.

해결책은 오래된 패턴입니다. 요청을 받으면 **작업을 접수만 하고 바로 답한 뒤**, 실제 일은 뒤에서 처리하고, 클라이언트는 작업 번호로 상태를 물어봅니다. HTTP에는 이런 경우를 위한 `202 Accepted` 상태 코드가 있고, 주요 LLM 제공사도 오래 걸리는 호출에는 같은 모양의 API를 따로 둡니다.

이 글에서는 파이썬 표준 라이브러리와 SQLite로 **작업 접수·상태 조회·취소 API**를 만들고, 서버를 강제로 죽였다 살려도 작업이 이어지게 합니다. 코드보다 "어떤 상태를 두고, 무엇을 저장하고, 누가 결과를 쓸 자격이 있는가"를 정하는 법이 이 글의 중심입니다.

<!--more-->

글의 실행 결과는 Apple M4 Pro(메모리 48GB) Mac, macOS 26.6.2, Python 3.15.2, SQLite 3.54.1에서 직접 돌려 본 것입니다. LLM은 조각 하나를 0.5초 뒤에 "요약"해 돌려주는 **가짜 함수**로 대신했으므로 Ollama 모델은 쓰지 않았습니다. 시간 값은 환경에 따라 달라질 수 있습니다.

## 1. 개념: 접수와 처리를 나누기

흐름은 세 단계입니다. HTTP 의미론 표준(RFC 9110)은 202를 "요청을 처리하려고 받았지만 처리는 아직 끝나지 않았다"는 뜻으로 정의합니다. 응답 본문에는 지금 상태를 적고, 상태를 확인할 곳을 가리키라고 권합니다.

| 단계 | 요청 | 응답 |
|---|---|---|
| 접수 | `POST /jobs` | `202`, `Location: /jobs/{id}`, `Retry-After: 1` |
| 상태 조회 | `GET /jobs/{id}` | `200`과 상태·진행률·결과 |
| 취소 | `DELETE /jobs/{id}` | 대기 중이면 `200`, 실행 중이면 `202`, 이미 끝났으면 `409` |

Microsoft의 Azure Architecture Center는 이 모양을 "비동기 요청-응답 패턴"으로 정리해 두었습니다. 접수 때 `Location`으로 상태 확인 주소를, `Retry-After`로 다시 물어볼 간격을 알려 주고, 취소는 상태 주소에 `DELETE`를 보내게 하라고 안내합니다. 같은 문서는 클라이언트가 재시도해도 작업이 두 번 생기지 않게 `Idempotency-Key` 헤더를 받는 방법도 소개합니다.

LLM 제공사 API도 비슷합니다. OpenAI의 백그라운드 모드는 `background`를 `true`로 주고 응답의 `id`를 저장해 둔 뒤, 상태가 `queued`나 `in_progress`인 동안 조회를 이어 가고, 별도 cancel 엔드포인트로 취소합니다. Anthropic의 Message Batches는 묶음 상태가 `in_progress`에서 `ended`로 바뀌고, 취소하면 잠시 `canceling` 상태를 거칩니다. 내 서비스의 API도 이 구조를 따르면 클라이언트 개발자가 익숙하게 쓸 수 있습니다.

## 2. 상태를 먼저 정합니다

코드를 쓰기 전에 작업이 가질 수 있는 상태와, 어느 상태에서 어디로 갈 수 있는지를 정합니다. 이 예제는 진행 중 상태 3개, 끝난 상태 3개를 둡니다.

- `queued`: 접수됨. 아직 아무 워커도 가져가지 않았습니다.
- `running`: 워커가 처리 중입니다. **임대(lease)** 시간 안에 계속 "살아 있다"고 알려야 합니다.
- `canceling`: 실행 중에 취소 요청이 왔습니다. 워커가 다음 확인 지점에서 멈춥니다.
- `succeeded`, `failed`, `canceled`: 끝난 상태입니다. 여기서는 다시 바뀌지 않습니다.

`canceling`을 따로 두는 이유는 LLM 호출이 한창 진행 중일 때 바로 멈출 수 없기 때문입니다. 이미 보낸 요청은 응답이 올 때까지 기다리거나, 스트리밍이라면 연결을 끊어야 합니다. "취소를 받았다"와 "취소가 끝났다"를 나눠 보여 줘야 클라이언트가 헷갈리지 않습니다.

<img src="{{ site.baseurl }}/files/llm-long-job-async-api/job-states.svg" alt="작업 상태 전이도. queued에서 워커가 claim하면 running이 되고, 모든 조각이 끝나면 succeeded, 모델 오류나 임대 만료가 세 번째면 failed가 된다. running의 임대가 끝나고 attempts가 3 미만이면 다시 queued로 돌아간다. queued에 DELETE를 보내면 200과 함께 바로 canceled, running에 DELETE를 보내면 202와 함께 canceling이 되고 조각이 끝난 뒤 확인하거나 임대가 끝나면 canceled가 된다." style="max-width:100%;height:auto;">

## 3. 작업 저장소: 상태는 메모리가 아니라 DB에

작업 상태를 파이썬 딕셔너리에 두면 서버가 꺼질 때 같이 사라집니다. 접수하는 순간 DB에 적고, 이후의 모든 상태 변경도 DB에서 조건부 `UPDATE`로 합니다. 표는 하나면 충분합니다.

```sql
CREATE TABLE IF NOT EXISTS jobs (
  id          TEXT PRIMARY KEY,
  idem_key    TEXT UNIQUE,
  input       TEXT NOT NULL,
  status      TEXT NOT NULL,   -- queued, running, canceling, succeeded, failed, canceled
  progress    INTEGER NOT NULL DEFAULT 0,
  result      TEXT,
  error       TEXT,
  attempts    INTEGER NOT NULL DEFAULT 0,
  lease_until REAL,
  created_at  REAL NOT NULL,
  updated_at  REAL NOT NULL
);
```

`attempts`는 몇 번째로 실행 중인지, `lease_until`은 워커가 언제까지 이 작업을 붙잡고 있을 수 있는지를 뜻합니다. 이 두 칸이 서버 재시작 뒤 복구와 "누가 결과를 쓸 수 있나"를 모두 해결합니다.

### 접수: 같은 키로 두 번 와도 작업은 하나

```python
def submit(self, payload, idem_key=None):
    now = time.time()
    with self._conn() as c:
        c.execute(
            "INSERT INTO jobs (id, idem_key, input, status, created_at, updated_at)"
            " VALUES (?, ?, ?, 'queued', ?, ?) ON CONFLICT(idem_key) DO NOTHING",
            (uuid.uuid4().hex[:8], idem_key, json.dumps(payload, ensure_ascii=False), now, now),
        )
        if idem_key:
            return c.execute("SELECT id FROM jobs WHERE idem_key=?", (idem_key,)).fetchone()["id"]
        return c.execute("SELECT id FROM jobs WHERE rowid=last_insert_rowid()").fetchone()["id"]
```

`idem_key`에 `UNIQUE`를 걸고 충돌하면 아무것도 하지 않습니다. 그다음 그 키의 작업 번호를 돌려주므로, 네트워크가 끊겨 클라이언트가 다시 보내도 같은 작업 번호를 받습니다. 결제처럼 중복이 치명적인 곳에서 쓰는 방법과 같고, 자세한 이야기는 [멱등성 키로 중복 결제 막기](/2026/12/04/idempotency-key-duplicate-payment/) 글에 있습니다.

### 가져가기: 한 작업은 한 워커만

```python
def claim(self):
    now = time.time()
    with self._conn() as c:
        row = c.execute(
            "UPDATE jobs SET status='running', attempts=attempts+1, progress=0,"
            " lease_until=?, updated_at=?"
            " WHERE id=(SELECT id FROM jobs WHERE status='queued'"
            "           ORDER BY created_at LIMIT 1)"
            " RETURNING id, input, attempts",
            (now + LEASE_SEC, now),
        ).fetchone()
    return dict(row) if row else None
```

"대기 중인 것 하나 고르기"와 "running으로 바꾸기"를 SQL 문장 하나로 합쳤습니다. 따로 `SELECT`한 뒤 `UPDATE`하면 두 워커가 같은 작업을 고를 수 있습니다. `RETURNING`은 SQLite 3.35.0부터 쓸 수 있고, 바꾼 행을 바로 돌려받게 해 줍니다.

### 하트비트: 살아 있다고 알리면서 취소도 확인

```python
def heartbeat(self, job_id, attempt, progress):
    now = time.time()
    with self._conn() as c:
        row = c.execute(
            "UPDATE jobs SET lease_until=?, progress=?, updated_at=?"
            " WHERE id=? AND attempts=? AND status IN ('running', 'canceling')"
            " RETURNING status",
            (now + LEASE_SEC, progress, now, job_id, attempt),
        ).fetchone()
    return row["status"] if row else "lost"
```

워커는 LLM 호출 한 번이 끝날 때마다 하트비트를 보내 임대를 5초 늘리고 진행률을 남깁니다. 돌려받은 상태가 `canceling`이면 멈추고, 행이 바뀌지 않았으면 `lost`를 받습니다. `lost`는 "내가 멈춘 사이 임대가 끝나 다른 워커가 이 작업을 다시 가져갔다"는 뜻입니다.

여기서 핵심은 `WHERE ... AND attempts=?`입니다. 작업을 가져갈 때마다 `attempts`가 1씩 늘어나므로, 이 값은 "몇 번째 실행인가"를 나타내는 번호표 역할을 합니다. 번호표가 맞지 않는 옛 워커는 진행률도, 결과도 쓰지 못합니다. 분산 락에서 쓰는 펜싱 토큰과 같은 생각이며 [Redis 락과 펜싱 토큰](/2026/12/15/redis-lock-fencing-token/) 글에서 자세히 다뤘습니다.

### 취소: 대기 중이면 바로, 실행 중이면 표시만

```python
def cancel(self, job_id):
    now = time.time()
    with self._conn() as c:
        row = c.execute(
            "UPDATE jobs SET updated_at=?,"
            " status=CASE status WHEN 'queued' THEN 'canceled' ELSE 'canceling' END"
            " WHERE id=? AND status IN ('queued', 'running')"
            " RETURNING status",
            (now, job_id),
        ).fetchone()
        if row:
            return row["status"]
        row = c.execute("SELECT status FROM jobs WHERE id=?", (job_id,)).fetchone()
        return row["status"] if row else None
```

결과 저장(`finish`)도 `WHERE status='running' AND attempts=?` 조건으로 씁니다. 취소 요청과 마지막 결과가 거의 동시에 도착하면 먼저 바꾼 쪽이 이깁니다. 취소가 먼저였다면 결과 저장은 행을 하나도 바꾸지 못하고, 그때는 작업을 `canceled`로 마무리합니다. 사용자가 취소를 눌렀는데 결과가 나타나는 일이 없습니다.

### 복구: 임대가 끝난 작업 다시 줄 세우기

```python
def recover(self):
    now = time.time()
    with self._conn() as c:
        c.execute("BEGIN IMMEDIATE")
        requeued = c.execute(
            "UPDATE jobs SET status='queued', lease_until=NULL, updated_at=?"
            " WHERE status='running' AND lease_until<? AND attempts<?",
            (now, now, MAX_ATTEMPTS)).rowcount
        failed = c.execute(
            "UPDATE jobs SET status='failed', error='attempts exceeded',"
            " lease_until=NULL, updated_at=?"
            " WHERE status='running' AND lease_until<? AND attempts>=?",
            (now, now, MAX_ATTEMPTS)).rowcount
        canceled = c.execute(
            "UPDATE jobs SET status='canceled', lease_until=NULL, updated_at=?"
            " WHERE status='canceling' AND lease_until<?",
            (now, now)).rowcount
        c.execute("COMMIT")
    return requeued, failed, canceled
```

서버가 시작할 때 "running인 작업을 전부 queued로 되돌린다"고 쓰기 쉽습니다. 하지만 서버가 여러 대라면 다른 서버에서 멀쩡히 돌고 있는 작업까지 되돌리게 됩니다. 그래서 기준을 **임대가 끝났는가**로 잡고, 워커 루프가 1초마다 이 함수를 부릅니다. 같은 작업이 3번 연속 중간에 끊기면 작업 자체가 서버를 죽이는 원인일 수 있으므로 더 시도하지 않고 `failed`로 둡니다.

## 4. API와 워커 붙이기

API는 `http.server`의 `ThreadingHTTPServer`로 만들었습니다. 파이썬 공식 문서가 밝히듯 `http.server`는 운영용으로 권장되지 않으므로 실제 서비스에서는 쓰던 웹 프레임워크로 옮기면 됩니다. 핵심은 접수 응답입니다.

```python
def do_POST(self):
    ...
    job_id = store.submit({"chunks": chunks}, self.headers.get("Idempotency-Key"))
    job = store.get(job_id)
    self._send(202, {"id": job_id, "status": job["status"]},
               {"Location": f"/jobs/{job_id}", "Retry-After": "1"})
```

입력 검사는 접수할 때 끝냅니다. 빈 목록처럼 잘못된 요청은 작업을 만들지 않고 바로 `400`을 돌려줍니다. 뒤에서 실패하면 사용자는 몇 분 뒤에야 알게 되기 때문입니다.

워커는 LLM 호출 단위로 나눠 일하고, 한 단위가 끝날 때마다 하트비트를 보냅니다.

```python
def run_job(store, job):
    job_id, attempt = job["id"], job["attempts"]
    chunks = json.loads(job["input"])["chunks"]
    outputs = []
    for i, chunk in enumerate(chunks):
        try:
            outputs.append(fake_llm(chunk))
        except Exception as e:
            store.finish(job_id, attempt, error=str(e))
            return
        status = store.heartbeat(job_id, attempt, i + 1)
        if status == "canceling":
            store.mark_canceled(job_id, attempt)
            return
        if status == "lost":  # 다른 워커가 가져감: 결과를 쓰지 않고 손 뗌
            return
    store.finish(job_id, attempt, result=" / ".join(outputs))
```

여기서 임대 시간을 정하는 규칙이 하나 나옵니다. **임대 시간은 LLM 호출 한 번이 걸리는 최대 시간보다 넉넉히 길어야 합니다.** 호출 하나에 30초 타임아웃을 걸었다면 임대는 그보다 길게 잡아야, 정상적으로 기다리는 워커의 작업을 다른 워커가 빼앗지 않습니다. 호출 타임아웃 정하는 법은 [LLM 호출 실패 처리](/2026/12/12/llm-call-failure-handling/) 글을 참고하세요.

## 5. 실행해 보기

예제 폴더에서 서버를 띄웁니다. 인자는 DB 파일과 포트입니다.

```bash
python3 server.py jobs.db 18765
```

다른 터미널에서 작업을 접수합니다. 아래 응답에서는 `Server`, `Date`, `Content-Length` 헤더를 생략했습니다.

```bash
curl -s -i -X POST http://127.0.0.1:18765/jobs \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: report-2026-q4' \
  -d '{"chunks": ["1분기 매출 보고서", "2분기 매출 보고서"]}'
```

```text
HTTP/1.0 202 Accepted
Content-Type: application/json; charset=utf-8
Location: /jobs/3163f382
Retry-After: 1

{"id": "3163f382", "status": "queued"}
```

`Location`의 주소로 상태를 물어보면 진행 중에는 `Retry-After`가 붙고, 끝나면 빠집니다.

```text
HTTP/1.0 200 OK
Retry-After: 1

{"id": "3163f382", "status": "running", "result": null, "error": null, "attempts": 1, "progress": "1/2"}

HTTP/1.0 200 OK

{"id": "3163f382", "status": "succeeded", "result": "1분기 매출… / 2분기 매출…", "error": null, "attempts": 1, "progress": "2/2"}
```

### 취소와 강제 종료까지 한 번에

`demo.py`는 서버를 띄운 뒤 접수, 중복 접수, 취소, 실패, `kill -9` 뒤 재시작을 차례로 실행합니다. 작업 a·b는 조각 4개, c는 두 번째 조각에서 모델 오류를 내도록 만들었습니다. 워커는 하나라서 작업이 순서대로 처리됩니다.

```bash
python3 demo.py
```

```text
  0.1s  POST /jobs -> 202 Location=/jobs/6c0ad155 Retry-After=1 {'id': '6c0ad155', 'status': 'queued'}
  0.1s  POST /jobs (same key) -> 202 {'id': '6c0ad155', 'status': 'queued'}
  0.1s  POST /jobs (empty) -> 400 {'error': 'chunks: 1~100개 문자열 목록이 필요합니다'}
  1.3s  GET /jobs/6c0ad155 -> 200 status=running progress=2/4
  1.3s  GET /jobs/f0973afd -> 200 status=queued progress=0/4
  1.3s  DELETE /jobs/f0973afd (queued) -> 200 {'id': 'f0973afd', 'status': 'canceled'}
  1.3s  DELETE /jobs/6c0ad155 (running) -> 202 {'id': '6c0ad155', 'status': 'canceling'}
[worker] 6c0ad155 canceled at 3/4
  2.4s  a final: {... 'status': 'canceled', 'attempts': 1, 'progress': '3/4'}
  3.4s  c final: {... 'status': 'failed', 'error': 'model error', 'attempts': 1, 'progress': '1/2'}
  3.4s  DELETE /jobs/b31943a2 (finished) -> 409 {'error': 'already finished', 'status': 'failed'}
  4.6s  GET /jobs/ad5a7301 -> status=running progress=2/4 attempts=1
  4.6s  server killed (SIGKILL)
  4.7s  server restarted
  4.7s  GET /jobs/ad5a7301 right after restart -> status=running progress=2/4
[recover] requeued=1 failed=0 canceled=0
[worker] ad5a7301 start (attempt 2)
 12.8s  d final: {... 'status': 'succeeded', 'attempts': 2, 'progress': '4/4'}
```

(줄 일부와 같은 값은 `...`로 줄였습니다.) 결과에서 볼 점은 네 가지입니다.

1. 같은 `Idempotency-Key`로 두 번 보내도 작업 번호는 하나입니다.
2. 실행 중인 a에 취소를 보낸 시점은 진행률 2/4였는데, 실제로 멈춘 것은 3/4였습니다. 세 번째 조각의 호출이 이미 진행 중이었기 때문입니다. **취소해도 이미 보낸 호출의 비용은 나갑니다.**
3. 서버를 죽이고 바로 다시 켜도 d는 한동안 `running`으로 보입니다. 임대 5초가 끝나야 다시 대기열에 들어가고, 두 번째 시도(`attempts: 2`)에서 성공했습니다.
4. 두 번째 시도는 처음부터 다시 돌았습니다. 첫 시도에서 끝낸 조각 2개의 LLM 호출을 한 번 더 한 셈입니다.

## 6. 곤란한 경우는 테스트로 고정합니다

동시성 버그는 손으로 재현하기 어렵습니다. 저장소 함수만 따로 불러 경계 상황을 만들고 `unittest`로 묶어 두면, 나중에 코드를 고쳐도 같은 실수를 다시 하지 않습니다.

```python
def test_stale_worker_cannot_overwrite(self):
    j = self.store.submit({"chunks": ["x"]})
    old = self.store.claim()                  # 1번째 워커
    self.expire_leases()                      # 멈춘 사이 임대가 끝남
    self.assertEqual(self.store.recover(), (1, 0, 0))
    new = self.store.claim()                  # 2번째 워커가 다시 가져감
    self.assertEqual(new["attempts"], 2)
    self.assertEqual(self.store.heartbeat(j, old["attempts"], 1), "lost")
    self.assertFalse(self.store.finish(j, old["attempts"], result="old"))
    self.assertTrue(self.store.finish(j, new["attempts"], result="new"))
    self.assertEqual(self.store.get(j)["result"], "new")
```

```bash
python3 test_jobs.py
```

```text
test_cancel_queued_job_is_never_claimed ... ok
test_concurrent_claim_takes_each_job_once ... ok
test_gives_up_after_max_attempts ... ok
test_result_after_cancel_request_ends_as_canceled ... ok
test_same_idempotency_key_makes_one_job ... ok
test_stale_worker_cannot_overwrite ... ok

Ran 6 tests in 0.023s
OK
```

스레드 8개가 작업 2개를 동시에 가져가려 해도 각 작업은 한 번씩만 가져갔고, 취소 뒤에 도착한 결과는 버려졌습니다. API 전체를 모델 없이 시험하는 방법은 [가짜 LLM 서버로 테스트하기](/2026/12/19/fake-llm-server-unittest/) 글에서 다뤘습니다.

## 7. 실무에서 정해 둘 것

| 항목 | 이 예제 | 정할 때 볼 것 |
|---|---|---|
| 임대 시간 | 5초 | LLM 호출 한 번의 타임아웃보다 길게 |
| 최대 시도 | 3번 | 같은 작업이 서버를 반복해서 죽이는지 감지 |
| 조회 간격 | `Retry-After: 1` | 작업 길이에 맞춰 늘리기. 짧으면 조회 요청만 늘어남 |
| 결과 보관 | 무기한 | 보관 기간을 정하고 지난 작업 삭제 |
| 입력 한도 | 조각 100개 | 접수 단계에서 거절해 대기열 보호 |

- **배포할 때**: 워커가 새 작업을 받지 않게 한 뒤 진행 중인 조각까지만 끝내고 내려가게 하면, 임대 만료를 기다리지 않아도 됩니다. 종료 신호 처리는 [무중단 배포와 graceful shutdown](/2026/12/18/zero-downtime-deploy-health-check-graceful-shutdown/) 글을 참고하세요.
- **같은 키, 다른 내용**: 이 예제는 같은 `Idempotency-Key`로 다른 내용을 보내도 첫 작업을 돌려줍니다. 실제로는 입력의 해시를 함께 저장해 다르면 `409`나 `422`로 거절하는 편이 안전합니다.
- **사용자 확인**: 이 예제의 작업 번호는 8자리 무작위 값일 뿐이고 권한 검사가 없습니다. 실제로는 작업에 사용자 ID를 저장하고 조회·취소 때 본인 작업인지 확인해야 합니다.
- **완료 알림**: 조회를 반복하기 싫다면 완료 시 웹훅을 보내거나, 진행 상황을 화면에 바로 보여 줘야 할 때는 스트리밍을 씁니다. 짧은 작업이라면 [스트리밍과 중간 취소](/2026/11/28/ollama-streaming-cancel-ttft/)가 더 단순합니다.

## 8. 한계와 주의할 점

### 다시 시도하면 비용이 또 나갑니다

실행 결과의 4번처럼, 이 예제는 재시도할 때 처음부터 다시 돌립니다. 조각이 많고 호출이 비싸다면 조각별 결과를 따로 저장해 끝난 조각을 건너뛰어야 합니다. 이렇게 이어 돌리는 방법은 다음 글에서 다룹니다. 사용자별 비용 한도와 함께 쓴다면 재시도도 사용량에 들어가도록 [사용량 한도 장부](/2026/12/20/llm-usage-quota-ledger/)와 연결해야 합니다.

### SQLite와 스레드 하나는 시작점입니다

이 예제는 한 서버 안의 워커 스레드 하나를 가정합니다. 서버가 여러 대라면 PostgreSQL 같은 공용 DB로 옮기고 `FOR UPDATE SKIP LOCKED` 같은 그 DB의 방식으로 바꿔야 합니다. 이미 쓰는 메시지 큐가 있다면 그 위에 같은 상태 표를 얹는 방법도 있습니다. 대기열이 넘칠 때의 처리는 [큐 백프레셔와 DLQ](/2026/12/06/queue-backpressure-dlq-redis-streams/) 글에 정리했습니다.

### 결과를 그대로 믿지 않습니다

상태가 `succeeded`라는 것은 모델이 오류 없이 답했다는 뜻이지, 답이 맞다는 뜻이 아닙니다. 요약이 원문과 맞는지, 형식이 맞는지는 저장하기 전에 따로 검증해야 합니다. 검증에 실패한 결과는 `failed`로 두고 이유를 `error`에 남기면 나중에 추적하기 쉽습니다.

### 입력과 결과는 개인정보가 될 수 있습니다

작업 표에는 사용자가 넣은 문서 원문과 모델의 답이 그대로 쌓입니다. 사내 문서나 고객 정보가 들어갈 수 있으니 보관 기간, 접근 권한, 삭제 방법을 회사 규정에 맞춰 정해야 합니다. 외부 LLM 제공사의 비동기 기능도 처리하는 동안 데이터를 따로 보관할 수 있습니다. OpenAI 문서는 백그라운드 모드가 `store`를 `false`로 줘도 응답 데이터를 일시적으로 저장한다고 밝히고 있으니, 쓰기 전에 제공사 문서의 데이터 보관 항목을 확인하세요.

## 마무리

- 몇 분 걸리는 LLM 작업은 `202`와 `Location`으로 접수만 하고, 상태는 `GET`, 취소는 `DELETE`로 나눕니다.
- 작업 상태는 접수하는 순간 DB에 적고, 상태 변경은 모두 조건부 `UPDATE` 한 문장으로 합니다.
- 실행 중 취소는 바로 멈출 수 없으니 `canceling`을 두고, 다음 확인 지점에서 멈춥니다.
- 서버 재시작 복구의 기준은 "running인가"가 아니라 "임대가 끝났는가"입니다.
- `attempts`를 번호표로 써서, 임대를 잃은 옛 워커가 결과를 덮어쓰지 못하게 합니다.

다음 글에서는 문서 수천 건을 LLM으로 일괄 처리할 때 동시 실행 수를 제한하고, 중간에 끊겨도 끝난 건은 건너뛰고 이어서 돌리는 방법을 다룹니다.

## 참고 자료

- IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html), 2022-06
- Microsoft, [Asynchronous Request-Reply pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/async-request-reply), 2026-11-19
- OpenAI, [Background mode](https://developers.openai.com/api/docs/guides/background)
- Anthropic, [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- SQLite, [RETURNING](https://www.sqlite.org/lang_returning.html)
- PostgreSQL Global Development Group, [SELECT](https://www.postgresql.org/docs/current/sql-select.html)
- Python Software Foundation, [http.server — HTTP servers](https://docs.python.org/3/library/http.server.html)
- Python Software Foundation, [sqlite3 — DB-API 2.0 interface for SQLite databases](https://docs.python.org/3/library/sqlite3.html)
