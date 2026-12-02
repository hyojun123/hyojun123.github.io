---
layout: post
title: 'N+1 쿼리: 빠른 쿼리 수백 개가 API를 느리게 만드는 이유와 조인·배치 조회로 고치는 법'
author : 효준
date: 2026-11-30 01:00
tags: [backend]
image: /files/covers/opensource.jpg
---

## 느린 쿼리는 없는데 API가 느리다

목록 API가 느리다는 제보를 받고 슬로 쿼리 로그를 열어 보면 아무것도 없습니다. 쿼리 하나하나는 1ms도 걸리지 않습니다. 그런데 요청 하나가 그런 쿼리를 수십, 수백 번 보내고 있습니다. **N+1 쿼리**의 전형적인 모습입니다.

N+1은 목록을 가져오는 쿼리 1번에, 목록의 각 행마다 연관 데이터를 가져오는 쿼리 N번이 붙는 문제입니다. ORM의 지연 로딩을 쓰면 코드 어디에도 반복 쿼리가 보이지 않아서 더 찾기 어렵습니다. 이 글은 PostgreSQL로 N+1을 직접 재현하고, 조인과 배치 조회로 바꿨을 때 무엇이 얼마나 달라지는지, 그리고 운영 중에 어떻게 찾아내는지를 정리합니다.

<!--more-->

글의 숫자는 노트북(Apple M4 Pro)에서 Docker로 띄운 PostgreSQL 17.11과 Node.js 24로 측정한 예제 결과입니다. 테이블은 작성자 1,000명, 글 2만 건, 댓글 40만 건(글마다 20개), 글마다 태그 5개로 구성했습니다. ORM 패키지를 새로 설치하지 않는 조건이라 지연 로딩을 흉내 낸 작은 클래스와 최소 PostgreSQL 클라이언트를 직접 만들어 썼습니다. 실제 서비스의 수치가 아니며 환경에 따라 달라집니다.

## 1. N+1은 왜 생기나

글 목록을 보여 주면서 글마다 작성자 이름을 함께 보여 준다고 합시다. ORM을 쓰면 보통 이렇게 씁니다.

```js
const posts = await findPosts(db, 50);          // 쿼리 1번: 글 50개
for (const p of posts) {
  const author = await p.author();              // 글마다 쿼리 1번: 작성자
  out.push({ title: p.title, author: author.name });
}
```

`p.author()`는 평범한 속성 접근처럼 보이지만, 안에서는 작성자가 아직 메모리에 없으면 DB에 다녀옵니다. 이것이 **지연 로딩(lazy loading)**입니다. 실험에 쓴 클래스는 아래가 전부입니다.

```js
class Post {
  async author() {
    if (!this._author) {
      const rows = await this.db.query(
        `select id, name from authors where id = ${this.author_id}`);
      this._author = rows[0];
    }
    return this._author;
  }
}
```

지연 로딩 자체는 합리적인 선택입니다. Hibernate 문서는 객체 그래프를 끝까지 따라가며 전부 읽어 올 수는 없으니 어딘가에서 끊어야 하고, 그 방법이 프록시와 지연 로딩이라고 설명합니다. 문제는 **목록을 돌면서** 연관 객체에 접근할 때입니다. 글 50개를 읽는 쿼리 1번 뒤에 작성자 쿼리 50번이 따라붙어 모두 51번이 됩니다.

### 특정 ORM만의 문제가 아니다

주요 ORM의 공식 문서는 모두 이 문제를 따로 다룹니다.

- **Hibernate:** N+1 select를 자바 프로그램의 데이터 접근 코드가 느린 가장 흔한 원인으로 꼽습니다. 또 이것이 Hibernate의 버그나 한계가 아니며, 손으로 짠 JDBC 코드에서도 똑같이 생긴다고 덧붙입니다.
- **SQLAlchemy:** 객체 N개를 읽은 뒤 지연 로딩 속성에 접근하면 SELECT가 N+1번 나간다고 정의합니다.
- **Rails:** 책 10권을 읽고 각 책의 저자를 출력하는 예제로 "1 + 10 = 11번"의 쿼리가 나간다고 설명합니다.

Hibernate 문서의 한 문장이 핵심을 잘 짚습니다. 이 문제는 개발자만 풀 수 있는데, 한 작업에서 어떤 데이터가 필요할지 미리 아는 사람이 개발자뿐이기 때문이라는 것입니다. ORM은 "곧 50개 전부의 작성자가 필요하다"는 사실을 스스로 알 수 없습니다.

## 2. 재현: 쿼리 수는 N에 비례하고, 시간은 왕복 지연에 비례한다

세 가지 방식으로 같은 목록을 만들었습니다. 지연 로딩(N+1), 조인 한 번, 배치 조회(IN 쿼리)입니다. 조인과 배치의 코드는 3장에서 봅니다.

앱과 DB가 같은 노트북에 있으면 네트워크 왕복이 거의 0이라 문제가 작게 보입니다. 그래서 앱과 DB 사이에 지연을 넣는 작은 TCP 프록시를 두고 세 조건으로 쟀습니다. 프록시에는 1ms와 5ms를 설정했는데, 타이머 오차가 더해져 실제 쿼리 한 번의 왕복은 약 1.7ms와 약 6.6ms였습니다. 각 값은 여러 번 실행한 중앙값이고, 전체를 3번 반복한 범위입니다.

| 목록 크기 | 방식 | 쿼리 수 | 지연 없음 | 왕복 약 1.7ms | 왕복 약 6.6ms |
|---|---|---|---|---|---|
| 10 | 지연 로딩 | 11 | 2.3~2.7ms | 17ms | 73~74ms |
| 10 | 조인 | 1 | 0.2ms | 1.8~1.9ms | 6.8~7.1ms |
| 10 | 배치 | 2 | 0.3~0.4ms | 3.6ms | 13~14ms |
| 50 | 지연 로딩 | 51 | 7.1~7.4ms | 86~89ms | 336~340ms |
| 50 | 조인 | 1 | 0.2~0.3ms | 1.8~2.0ms | 6.6~7.4ms |
| 50 | 배치 | 2 | 0.3~0.4ms | 3.5~3.7ms | 13~14ms |
| 200 | 지연 로딩 | 201 | 27~28ms | 330~342ms | 1,332~1,345ms |
| 200 | 조인 | 1 | 0.4ms | 2.0~2.1ms | 6.5~7.4ms |
| 200 | 배치 | 2 | 0.5ms | 4.1~4.2ms | 14ms |
| 1,000 | 지연 로딩 | 1,001 | 137~143ms | 1,678~1,700ms | 6,634~6,657ms |
| 1,000 | 조인 | 1 | 1.1ms | 3.1~3.5ms | 7.8~8.5ms |
| 1,000 | 배치 | 2 | 1.1ms | 5.8~6.5ms | 15~17ms |

두 가지가 보입니다. 첫째, 지연 로딩의 시간은 **쿼리 수 × 왕복 시간**과 거의 같습니다. 쿼리 1,001번에 왕복 6.6ms면 6.6초입니다. 둘째, 조인과 배치는 목록이 100배 커져도 시간이 거의 늘지 않습니다. 왕복 횟수가 1~2번으로 고정이기 때문입니다.

이 결과는 N+1이 개발 환경에서 잘 드러나지 않는 이유도 설명합니다. 지연이 없는 로컬에서는 글 50개 목록이 7ms라서 아무도 눈치채지 못합니다. 같은 코드가 DB와 네트워크로 떨어진 환경에 올라가면 수십 배로 느려집니다. 테스트 데이터가 10건뿐일 때는 더 그렇습니다.

### DB는 이 시간을 거의 모른다

지연 로딩 목록(글 50개)을 100번 호출한 뒤 `pg_stat_statements`를 보면, 작성자 쿼리는 5,000번 실행됐고 평균 실행 시간은 0.002ms, 합계는 11.4ms였습니다. 반면 앱에서 잰 시간은 지연이 없는 조건에서도 목록 한 번에 약 7ms였으니, 100번이면 700ms쯤입니다.

차이는 대부분 DB 바깥에서 생깁니다. 쿼리를 보내고, 파싱하고, 응답을 받아 객체로 만드는 과정이 쿼리마다 반복됩니다. 그래서 "DB는 한가한데 API가 느린" 상황이 만들어집니다.

## 3. 해결 방법

### 방법 1: 조인으로 한 번에 읽기 (fetch join)

글과 작성자를 조인해 한 쿼리로 읽습니다. ORM에서는 이를 조인 페치, 즉시 로딩 등으로 부릅니다.

```js
async function authorsJoin(db, n) {
  const rows = await db.query(
    `select p.id, p.title, a.name as author
       from posts p join authors a on a.id = p.author_id
      order by p.id desc limit ${n}`);
  return rows.map((r) => ({ title: r.title, author: r.author }));
}
```

글 → 작성자처럼 **상대가 하나뿐인 관계**(다대일, 일대일)에서는 조인이 가장 단순하고 빠릅니다. 행 수가 늘지 않기 때문입니다. Django의 `select_related`가 이 방식이고, 문서는 이 기능이 외래 키와 일대일처럼 값이 하나인 관계로 제한된다고 설명합니다. 이유도 적혀 있는데, '다' 쪽으로 조인하면 결과 집합이 훨씬 커지기 때문입니다.

### 방법 2: 배치 조회 (IN 쿼리)

먼저 글을 읽고, 필요한 작성자 id를 모아 **한 번에** 읽습니다. 쿼리는 2번입니다.

```js
async function authorsBatch(db, n) {
  const posts = await db.query(
    `select id, author_id, title from posts order by id desc limit ${n}`);
  const ids = [...new Set(posts.map((p) => p.author_id))];
  const authors = await db.query(
    `select id, name from authors where id = any('{${ids.join(',')}}')`);
  const byId = new Map(authors.map((a) => [a.id, a]));
  return posts.map((p) => ({ title: p.title, author: byId.get(p.author_id).name }));
}
```

예제는 실험용 클라이언트가 단순 쿼리만 지원해서 id를 문자열로 이어 붙였습니다. 실제 코드에서는 반드시 드라이버의 파라미터 바인딩을 써야 합니다.

ORM마다 이름은 다르지만 원리는 같습니다. Django의 `prefetch_related`는 관계마다 별도 조회를 하고 파이썬에서 합친다고 문서에 나와 있습니다. SQLAlchemy의 `selectinload`는 부모의 기본 키를 IN 절에 모아 두 번째 SELECT를 보냅니다. Hibernate의 배치 페치는 기본 키 묶음으로 후속 SELECT를 보내며, `@BatchSize`나 `hibernate.default_batch_fetch_size` 설정으로 켭니다. Hibernate 문서에 따르면 배치 페치와 서브셀렉트 페치는 기본으로 꺼져 있습니다.

### 일대다 컬렉션에서는 조인이 불어난다

글마다 댓글 20개와 태그 5개를 함께 읽는 경우를 봅시다. 컬렉션 두 개를 한 쿼리에 조인하면 글 하나가 20 × 5 = 100행으로 불어납니다. 글 50개 목록으로 쟀습니다.

| 방식 | 쿼리 수 | 받은 행 | 받은 바이트 | 지연 없음 | 왕복 약 1.7ms | 왕복 약 6.6ms |
|---|---|---|---|---|---|---|
| 지연 로딩 | 101 | 1,300 | 약 125KB | 15~16ms | 173~175ms | 672~678ms |
| 컬렉션 2개 조인 | 1 | 5,000 | 약 848KB | 2.8~2.9ms | 4.7~5.9ms | 11ms |
| 배치(IN 2번) | 3 | 1,300 | 약 119KB | 1.0ms | 5.5~5.8ms | 21~22ms |

필요한 데이터는 1,300행인데 조인은 5,000행, 약 7배의 바이트를 받았습니다. 같은 글 제목과 댓글 본문이 행마다 반복해서 실려 오고, 중복을 걸러 내는 일은 앱의 몫이 됩니다. 댓글이 200개, 태그가 10개라면 글 하나가 2,000행이 됩니다.

다만 시간 결과는 한쪽으로 기울지 않았습니다. 지연이 없을 때는 배치가 조인보다 약 3배 빨랐지만, 왕복이 6.6ms일 때는 왕복 1번인 조인(11ms)이 3번인 배치(21~22ms)보다 빨랐습니다. 이 예제의 데이터 크기에서는 중복 전송 비용보다 왕복 2번의 비용이 더 컸던 것입니다. 컬렉션이 커질수록 조인 쪽 행 수는 곱으로 늘어나므로 이 관계는 뒤집힐 수 있습니다. 어느 쪽이든 지연 로딩보다는 훨씬 낫다는 점만 변하지 않습니다.

공식 문서들의 권고도 강조점이 다릅니다. Hibernate 문서는 대부분의 경우 외부 조인 페치를 쓰라고 하면서도, 값이 여러 개인 연관 두 개를 함께 조인하면 카테시안 곱과 큰 결과 집합이 생긴다고 경고합니다. SQLAlchemy 문서는 일대다·다대다 컬렉션에는 대체로 `selectinload`가 가장 좋은 전략이라고 안내합니다.

### 조인과 LIMIT을 함께 쓸 때의 함정

"글 50개"를 원하면서 컬렉션을 조인한 쿼리에 `limit 50`을 그대로 붙이면 결과가 틀립니다. LIMIT은 글이 아니라 **조인된 행**에 적용되기 때문입니다.

```sql
select p.id, c.id as comment_id
  from posts p join comments c on c.post_id = p.id
 order by p.id desc, c.id limit 50;
```

이 쿼리를 실행하니 50행이 나왔지만 그 안에 든 글은 3개뿐이었습니다(20 + 20 + 10행). 위 실험의 조인 쿼리는 그래서 글 50개를 서브쿼리로 먼저 고른 뒤 조인했습니다. SQLAlchemy 문서도 조인 즉시 로딩에 LIMIT이 있으면 원래 쿼리를 서브쿼리로 감싼 뒤 조인을 적용한다고 설명합니다. 페이지네이션이 있는 목록에서 컬렉션을 읽을 때 배치 조회가 편한 이유입니다.

## 4. N+1이 트래픽을 만나면

N+1은 응답만 느리게 하는 게 아니라 **커넥션을 오래 붙잡습니다**. 연결 10개짜리 풀에 글 50개 목록 요청을 초당 150건씩 6초 동안(총 900건) 보냈습니다. 왕복 지연은 약 1.7ms 조건입니다.

| 방식 | DB 쿼리 수 | p50 | p99 | 풀 대기열 최대 | 전부 끝난 시각 |
|---|---|---|---|---|---|
| 지연 로딩 | 45,900 | 1,037~1,159ms | 2,007~2,166ms | 218~233 | 8.0~8.2초 |
| 조인 | 900 | 2.0~2.1ms | 4.9~5.0ms | 0 | 6.0초 |
| 배치 | 1,800 | 3.7ms | 5.4~5.6ms | 0 | 6.0초 |

지연 로딩은 요청 하나가 연결을 약 87ms 동안 붙잡습니다. 연결 10개로는 초당 115건 정도가 한계인데 150건이 들어오니, 대기열이 계속 쌓여 p50이 1초를 넘었습니다. 요청 하나만 보면 87ms라 "조금 느린 API"로 보이던 것이, 부하가 걸리자 풀 고갈로 바뀐 것입니다.

같은 풀, 같은 요청률에서 조인과 배치는 대기열이 한 번도 생기지 않았습니다. 풀이 고갈되면 그 풀을 함께 쓰는 다른 API까지 느려지는데, 이렇게 한 곳의 지연이 번지는 과정은 [타임아웃·서킷 브레이커·벌크헤드 글](/2026/11/26/timeout-circuit-breaker-bulkhead/)에서 다뤘습니다.

## 5. N+1을 찾는 법

### 슬로 쿼리 로그에는 잡히지 않는다

PostgreSQL의 `log_min_duration_statement`는 지정한 시간 이상 실행된 문장의 소요 시간을 기록하는 설정입니다. 문서의 예처럼 250ms로 두면 250ms 이상 걸린 문장만 남습니다. N+1의 쿼리는 하나하나가 0.002ms 수준이라 이 기준에 걸리지 않습니다. **느린 쿼리가 아니라 많은 쿼리**를 찾아야 합니다.

### DB에서: pg_stat_statements의 호출 횟수

`pg_stat_statements`는 서버가 실행한 모든 SQL 문의 통계를 모으는 모듈입니다. 상수만 다른 쿼리는 하나로 묶고 상수 자리를 `$1` 같은 기호로 보여 줍니다. `shared_preload_libraries`에 추가해야 쓸 수 있습니다. 지연 로딩 목록을 100번 호출한 뒤 호출 횟수 순으로 조회했습니다.

```sql
select calls, mean_exec_time, total_exec_time, rows, query
  from pg_stat_statements order by calls desc limit 3;
```

| calls | 평균 실행(ms) | 합계(ms) | rows | query |
|---|---|---|---|---|
| 5,000 | 0.002 | 11.4 | 5,000 | `select id, name from authors where id = $1` |
| 100 | 0.009 | 0.9 | 5,000 | `select id, author_id, title from posts order by id desc limit $1` |

실마리는 **비율**입니다. 목록 쿼리가 100번 실행되는 동안 기본 키 단건 조회가 정확히 50배인 5,000번 실행됐습니다. `calls`가 유난히 많고, 호출당 `rows`가 1이며, `where id = $1` 모양인 쿼리가 상위에 있다면 N+1을 의심할 만합니다. 총 실행 시간 순으로 정렬하면 이런 쿼리는 아래로 밀리므로 호출 횟수 순으로도 봐야 합니다.

### 앱에서: 요청 단위 쿼리 카운터

더 직접적인 방법은 요청 하나가 쿼리를 몇 번 보냈는지 세는 것입니다. Node.js의 `AsyncLocalStorage`로 요청 범위를 잡고, 상수를 지운 쿼리 모양별로 횟수를 셌습니다.

```js
async function query(sql) {
  const scope = requestScope.getStore();
  if (scope) {
    const shape = sql.replace(/'[^']*'/g, '?').replace(/\b\d+\b/g, '?');
    scope.shapes.set(shape, (scope.shapes.get(shape) || 0) + 1);
  }
  return conn.query(sql);
}
```

```text
[GET /posts (지연 로딩)] 쿼리 51회
  N+1 의심: 50회 반복 → select id, name from authors where id = ?
[GET /posts (조인)] 쿼리 1회
[GET /posts (배치)] 쿼리 2회
```

이 숫자를 요청 로그에 남기거나, 테스트에서 "이 API는 쿼리 3번 이하"처럼 단언하면 N+1이 다시 들어오는 것을 막을 수 있습니다. ORM이 내는 SQL을 직접 보는 것도 기본입니다. Hibernate 문서는 실행되는 SQL을 실제로 들여다보기 전에는 영속성 로직이 맞는지 알 수 없다고 말하며, `hibernate.show_sql`과 통계를 모으는 `hibernate.generate_statistics` 설정을 제공합니다.

### 아예 지연 로딩을 막기

일부 ORM은 지연 로딩이 일어나면 예외를 던지는 모드를 제공합니다. Rails의 `strict_loading`은 연관을 지연 로딩하려 하면 `ActiveRecord::StrictLoadingViolationError`를 일으키고, `:n_plus_one_only` 모드로 N+1로 이어지는 경우만 막을 수도 있습니다. SQLAlchemy의 `raiseload`도 원치 않는 지연 로딩을 막으려고 예외를 일으키는 전략입니다. 개발·테스트 환경에서 켜 두면 운영에 가기 전에 걸러집니다.

## 6. 주의할 점과 한계

- **즉시 로딩을 기본값으로 두는 것은 답이 아닙니다.** 모든 연관을 항상 함께 읽으면 필요 없는 화면에서도 조인이 붙습니다. Hibernate 문서는 JPA에서 `@ManyToOne`이 기본으로 즉시 로딩인 점을 아쉬운 부분으로 꼽고, 거의 모든 연관을 `fetch=LAZY`로 두라고 권합니다. 기본은 지연 로딩으로 두고, 필요한 쿼리에서만 명시적으로 함께 읽는 편이 안전합니다.
- **미리 읽은 뒤 다시 필터링하면 쿼리가 또 나갑니다.** Django 문서는 `prefetch_related` 뒤에 다른 쿼리를 뜻하는 메서드(예: `filter`)를 이어 붙이면 캐시된 결과를 무시하고 새 쿼리를 보낸다고 경고합니다. 미리 읽기를 했는데도 쿼리 수가 줄지 않으면 이 경우를 의심해 볼 만합니다.
- **IN 목록에도 한계가 있습니다.** SQLAlchemy 문서는 `selectinload`가 부모 기본 키를 한 번에 최대 500개씩 나눠 보낸다고 설명하며, IN 식 크기에 제한이 있는 DB가 있다는 점을 이유로 듭니다. 직접 배치 조회를 짤 때도 id가 수천 개면 나눠 보내는 편이 좋습니다.
- **N+1은 SQL에만 있지 않습니다.** 목록을 돌면서 캐시나 다른 서비스의 API를 한 건씩 부르는 코드도 구조가 같습니다. 해결도 같아서, 키를 모아 한 번에 요청합니다.
- **이 글의 실험은 작은 예제입니다.** 행이 짧고 인덱스가 잘 맞는 조건이라 쿼리 실행 자체가 매우 빨랐습니다. 실제 서비스에서는 쿼리 실행 시간, ORM의 객체 생성 비용, 커넥션 풀 대기가 더해지므로 직접 재 봐야 합니다.

## 7. 어떤 방법을 고를까

| 상황 | 추천 |
|---|---|
| 다대일·일대일(글 → 작성자) | 조인으로 함께 읽기 |
| 일대다 컬렉션 하나 | 조인 또는 배치. 페이지네이션이 있으면 배치 |
| 일대다 컬렉션 둘 이상 | 배치 조회(컬렉션마다 IN 한 번) |
| 연관을 쓸지 말지 화면마다 다름 | 기본은 지연 로딩, 필요한 쿼리에서만 명시적으로 함께 읽기 |
| N+1이 자꾸 다시 생김 | 요청별 쿼리 수 기록·테스트 단언, 지연 로딩 금지 모드 |

순서를 정하자면, 먼저 요청별 쿼리 수를 보이게 만들고, 쿼리 수가 많은 목록 API부터 조인이나 배치로 바꾸는 것입니다. 측정 없이 모든 연관에 즉시 로딩을 붙이는 것은 권하지 않습니다.

## 마무리

- N+1은 목록 쿼리 1번에 행마다 연관 쿼리가 N번 붙는 문제로, 지연 로딩과 반복문이 만나면 생깁니다.
- 걸리는 시간은 대략 **쿼리 수 × 왕복 시간**입니다. 지연이 없는 로컬에서는 안 보이다가 운영 환경에서 드러납니다.
- 쿼리 하나하나는 빨라서 슬로 쿼리 로그에 잡히지 않습니다. `pg_stat_statements`의 **호출 횟수**와 **요청별 쿼리 수**로 찾습니다.
- 다대일은 **조인**, 컬렉션은 **배치 조회**가 기본 선택입니다. 컬렉션을 여러 개 조인하면 행이 곱으로 불어나고, LIMIT이 엉뚱한 곳에 걸립니다.
- 부하가 걸리면 N+1은 커넥션을 오래 붙잡아 **풀 고갈**로 이어집니다. 예제에서는 같은 풀과 요청률에서 p50이 2ms와 1초로 갈렸습니다.

예제 전체 코드는 위 코드 조각에 최소 PostgreSQL 클라이언트, 지연 프록시, 측정 코드를 더한 것입니다. 쓰고 있는 ORM의 SQL 로그를 켜고 목록 API 하나를 호출해 쿼리 수를 세어 보는 것만으로도 같은 확인을 할 수 있습니다.

## 참고 자료

- Hibernate, [An Introduction to Hibernate 6 (6.6)](https://docs.hibernate.org/orm/6.6/introduction/html_single/)
- Django, [QuerySet API reference (5.2): select_related, prefetch_related](https://docs.djangoproject.com/en/5.2/ref/models/querysets/)
- Ruby on Rails Guides, [Active Record Query Interface (8.1)](https://guides.rubyonrails.org/active_record_querying.html)
- SQLAlchemy, [Relationship Loading Techniques (2.0)](https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html)
- PostgreSQL, [pg_stat_statements (17)](https://www.postgresql.org/docs/17/pgstatstatements.html)
- PostgreSQL, [Error Reporting and Logging (17): log_min_duration_statement](https://www.postgresql.org/docs/17/runtime-config-logging.html)
- Node.js, [Asynchronous context tracking: AsyncLocalStorage](https://nodejs.org/api/async_context.html)
