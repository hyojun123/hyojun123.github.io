---
layout: post
title: 'Redis maxmemory 정책: 메모리가 꽉 찼을 때 생기는 일과 큰 키 찾아 지우기'
author : 효준
date: 2026-12-16 01:00
tags: [backend]
image: /files/covers/wcache-stat.png
---

## Redis 메모리가 차면 무슨 일이 생길까

Redis는 데이터를 메모리에 둡니다. 그래서 언젠가는 "메모리가 다 찼을 때 어떻게 할 것인가"를 정해야 합니다. 이 결정이 `maxmemory`(한도)와 `maxmemory-policy`(한도에 닿았을 때의 동작) 두 설정입니다.

문제는 기본값입니다. Redis 7.4의 기본 정책은 `noeviction`이라, 메모리가 차면 아무것도 지우지 않고 **쓰기 명령에 오류**를 돌려줍니다. 반대로 정책을 `allkeys-lru`로 바꾸면 오류는 사라지지만, 지워지면 안 되는 키까지 조용히 사라질 수 있습니다. 어느 쪽이든 모르고 맞으면 장애가 됩니다.

이 글은 메모리가 찬 Redis에서 어떤 명령이 실패하는지, 정책 8가지가 같은 부하에서 어떻게 다른지 직접 재 봅니다. 그리고 메모리를 차지한 큰 키를 찾아 서버를 멈추지 않고 지우는 방법까지 정리합니다.

<!--more-->

글의 숫자는 노트북(Apple M4 Pro)에서 Docker로 띄운 `redis:7` 이미지(Redis 7.4.12)와 Node.js 24, `redis` npm 패키지 4.7로 측정한 예제 결과입니다. 한도는 실험이 빨리 끝나도록 20MB와 8MB로 작게 잡았고, DB는 띄우지 않고 캐시 미스를 세기만 했습니다. 실제 서비스의 수치가 아니며 환경과 부하에 따라 달라집니다.

## 1. 왜 생기나: 한도와 정책

`maxmemory`는 Redis가 데이터에 쓸 메모리 한도입니다. Redis 문서에 따르면 0으로 두면 한도가 없고, 64비트 시스템에서는 이것이 기본 동작입니다. 한도가 없으면 Redis는 필요한 만큼 계속 메모리를 잡아 서버의 남은 메모리를 다 쓸 수 있으므로, 문서는 한도를 정해 두라고 권합니다.

한도에 닿았을 때의 동작은 `maxmemory-policy`가 정합니다. Redis 7.4에는 8가지가 있고, **어떤 키를 후보로 삼는가**와 **무엇을 기준으로 고르는가** 두 축으로 나눠 보면 쉽습니다.

<img src="{{ site.baseurl }}/files/redis-maxmemory-eviction-big-keys/maxmemory-policy-map.svg" alt="maxmemory-policy 8가지를 정리한 표. 후보 범위는 모든 키가 후보인 allkeys와 TTL 있는 키만 후보인 volatile로 나뉘고, 고르는 기준은 LRU, LFU, random, TTL로 나뉜다. allkeys-lru, allkeys-lfu, allkeys-random, volatile-lru, volatile-lfu, volatile-random, volatile-ttl의 일곱 가지와, 아무 키도 지우지 않고 오류를 돌려주는 기본값 noeviction이 있다" style="max-width:100%;height:auto;">

두 가지를 기억해 두면 됩니다. 첫째, `volatile-*` 정책은 TTL이 있는 키만 지우며, 문서는 TTL 있는 키가 하나도 없으면 `noeviction`처럼 동작한다고 설명합니다. 둘째, LRU와 LFU는 정확한 계산이 아니라 근사입니다. 키 몇 개를 무작위로 뽑아(`maxmemory-samples`, 기본 5) 그중에서 고르는 방식입니다.

참고로 Redis 문서에는 8.6부터 LRM(가장 오래 수정되지 않은 키부터) 정책이 추가됐다고 나와 있습니다. 이 글의 환경(7.4)에는 없어서 다루지 않습니다.

## 2. 재현: 기본 정책에서 메모리가 차면

한도 20MB, 정책은 기본값 `noeviction`인 Redis에 1KB짜리 캐시 값을 TTL 1시간으로 계속 넣었습니다.

```text
SET 성공 횟수: 14374
첫 오류: OOM command not allowed when used memory > 'maxmemory'.
```

14,374번째 다음 `SET`에서 오류가 났습니다. 세 번 반복해도 같았습니다. 이 상태에서 명령을 종류별로 보내 봤습니다.

| 명령 | 결과 |
|---|---|
| `GET` (읽기) | 성공 |
| `SET` 새 키 | OOM 오류 |
| `INCR` 이미 있는 카운터 | OOM 오류 |
| `LPUSH` 큐에 넣기 | OOM 오류 |
| `EXPIRE` TTL 변경 | 성공 |
| `DEL` 삭제 | 성공 |

읽기와 삭제는 되지만 **메모리를 더 쓸 수 있는 명령은 모두** 막힙니다. 새 키를 만드는 명령만이 아니라 이미 있는 카운터를 올리는 `INCR`도 실패한 점이 중요합니다. 캐시 용도로만 쓴다면 캐시 저장이 안 되는 정도로 끝나지만, 같은 Redis에 큐·카운터·락을 함께 두었다면 그 기능들이 한꺼번에 멈춥니다.

한 가지 더 있습니다. 키를 1개 지운 직후 다시 `SET`을 보냈는데도 실패했습니다. 11개를 지워도 실패했고, 111개를 지우고 나서야 성공했습니다.

```text
DEL 1개 후     used_memory=21069024   (maxmemory=20971520)  → SET 실패
DEL 11개 후    used_memory=21055424                          → SET 실패
DEL 111개 후   used_memory=20919424                          → SET 성공
```

`INFO` 문서는 `used_memory`를 Redis가 할당자로 잡은 전체 바이트라고 설명합니다. 키 데이터만 세는 값이 아니라는 뜻입니다. 실제로 가득 찼을 때 `used_memory_dataset`은 18,785,168바이트로, 한도 20MB 중 데이터가 차지한 몫은 약 18.8MB였습니다. 그래서 "키 하나 지우면 하나 넣을 수 있다"는 식으로 딱 맞아떨어지지 않습니다.

이 상황은 통계에도 남습니다. `INFO errorstats`의 `errorstat_OOM`과 `INFO commandstats`의 `rejected_calls`가 올라갑니다.

```text
errorstat_OOM:count=6
cmdstat_set:calls=14376,...,rejected_calls=4,failed_calls=0
cmdstat_incr:calls=1,...,rejected_calls=1,failed_calls=0
```

## 3. 정책을 바꿔 가며 같은 부하 돌리기

정책에 따라 무엇이 달라지는지 보려고 캐시와 카운터가 **한 Redis에 섞여 있는** 상황을 만들었습니다.

- **캐시 키:** 상품 50,000개, 값 1KB, TTL은 10~60분 사이 무작위. 조회해서 없으면 넣는 방식(cache-aside)이고, 전부 넣으면 한도를 넘습니다.
- **조회 분포:** 조회의 80%가 인기 상품 5,000개에 몰립니다. 10만 번 조회한 뒤(1단계) 인기 상품을 다른 5,000개로 바꿔 10만 번 더 조회합니다(2단계).
- **카운터 키:** TTL 없는 카운터 1,000개. 조회 100번마다 무작위 카운터 하나를 `INCR`합니다.

```js
const v = await redis.get(key);
if (v !== null) {
  st.hit++;
} else {
  st.miss++;                                   // 실제라면 여기서 DB를 읽는다
  try {
    await redis.set(key, VALUE, { EX: 600 + Math.floor(Math.random() * 3000) });
  } catch (e) {
    st.cacheWriteErr++;                        // noeviction이면 OOM 오류
  }
}
```

끝난 뒤 카운터 1,000개를 읽어 **없어졌거나, 지워진 뒤 `INCR`로 1부터 다시 시작한 것**을 "망가진 카운터"로 셌습니다. 캐시는 빈 상태에서 시작하므로 1단계 적중률에는 처음 채우는 동안의 미스가 포함됩니다.

### 한도 20MB: 인기 상품이 넉넉히 들어가는 경우

20MB에는 키가 약 15,000개 들어가서 인기 상품 5,000개를 담고도 남습니다. 정책마다 세 번씩 돌린 범위입니다.

| 정책 | 1단계 적중률 | 2단계 적중률 | 캐시 저장 실패 | INCR 실패 | 망가진 카운터 |
|---|---|---|---|---|---|
| `noeviction` | 79.5~79.8% | 21.9~23.1% | 82,919~84,294회 | 233~245 / 2,000 | 0 |
| `allkeys-lru` | 77.8~79.5% | 73.2~76.9% | 0 | 0 | 883~908 |
| `allkeys-lfu` | 79.7~79.8% | 77.3~77.6% | 0 | 0 | 566~585 |
| `allkeys-random` | 77.2~77.7% | 74.4~74.6% | 0 | 0 | 853~877 |
| `volatile-lru` | 77.7~77.9% | 74.8~77.6% | 0 | 0 | 0 |
| `volatile-lfu` | 79.5~79.7% | 77.5~77.8% | 0 | 0 | 0 |
| `volatile-random` | 77.1~77.3% | 74.3~74.5% | 0 | 0 | 0 |
| `volatile-ttl` | 77.2~77.4% | 72.0~72.6% | 0 | 0 | 0 |

세 가지가 눈에 띕니다.

- **`noeviction`은 1단계에서는 멀쩡해 보입니다.** 먼저 들어온 키가 자리를 차지하는데 그게 대부분 인기 상품이기 때문입니다. 하지만 인기 상품이 바뀐 2단계에서는 새 키를 넣지 못해 적중률이 22% 안팎으로 떨어졌고, 카운터 `INCR`도 2,000번 중 233~245번 실패했습니다.
- **`allkeys-*`는 오류가 없지만 카운터를 지웁니다.** 카운터 1,000개 중 566~908개가 없어지거나 1부터 다시 시작했습니다. 오류 로그 하나 없이 숫자가 틀려지므로, 알아차리기는 이쪽이 더 어렵습니다.
- **`volatile-*`는 카운터를 지켰습니다.** TTL 없는 키는 후보가 아니기 때문입니다.

적중률은 정책 사이에 큰 차이가 없었습니다. 메모리가 인기 상품 집합보다 훨씬 넉넉하면 무엇을 지우든 인기 키가 대부분 남기 때문으로 보입니다.

### 캐시 키에 TTL을 빠뜨리면

`volatile-lru`가 안전해 보이지만 조건이 있습니다. 같은 실험에서 캐시 키를 **TTL 없이** 넣어 봤습니다.

| 정책 | 1단계 적중률 | 2단계 적중률 | 캐시 저장 실패 | INCR 실패 |
|---|---|---|---|---|
| `volatile-lru`, 캐시 키에 TTL 없음 | 79.6~79.7% | 22.4~22.9% | 82,810~83,235회 | 225~238 / 2,000 |

`noeviction`과 사실상 같은 결과입니다. 지울 후보가 하나도 없으니 문서의 설명대로 오류를 돌려준 것입니다. `volatile-*`를 쓴다면 "캐시 키에는 반드시 TTL"이 코드 리뷰 항목이 되어야 합니다.

### 한도 8MB: 인기 상품이 겨우 들어가는 경우

한도를 8MB로 줄이면 캐시 키가 5,000개 남짓만 들어가, 인기 상품 5,000개가 겨우 들어갑니다. 여기서는 정책 차이가 커졌습니다.

| 정책 | 1단계 적중률 | 2단계 적중률 | 망가진 카운터 |
|---|---|---|---|
| `allkeys-lru` | 52.6~53.5% | 49.2~51.7% | 1,000 |
| `allkeys-lfu` | 67.5~68.0% | 29.6~30.3% | 992~997 |
| `allkeys-random` | 52.5~53.1% | 50.3~50.9% | 1,000 |
| `volatile-lru` | 51.7~53.5% | 49.3~51.0% | 0 |
| `volatile-lfu` | 67.1~67.6% | 29.9~30.1% | 0 |
| `volatile-random` | 52.4~52.6% | 50.1~50.5% | 0 |
| `volatile-ttl` | 53.1~53.6% | 35.6~35.8% | 0 |

예상과 다른 결과가 둘 나왔습니다.

**LRU가 무작위와 거의 같았습니다.** 이 부하에서는 인기 상품 5,000개가 고르게 읽히고, 조회의 20%가 나머지 상품에서 계속 미스를 내며 새 키를 밀어 넣습니다. 인기 키 하나가 다시 읽히기 전에 밀려날 만큼 자리가 빠듯하면 "최근에 읽혔다"는 정보만으로는 인기 키를 가려내기 어려운 것으로 보입니다. Redis 문서도 모든 키가 비슷한 빈도로 읽히면 `allkeys-random`이 맞는 선택이라고 설명합니다.

**LFU는 1단계에서 가장 높고 2단계에서 가장 낮았습니다.** 접근 횟수를 세므로 인기 키를 잘 지켰지만, 인기 상품이 바뀌자 이미 횟수가 쌓인 옛 인기 키를 놓지 못했습니다. 다만 이 수치는 그대로 받아들이면 안 됩니다. Redis는 횟수를 시간이 지나면 줄이는데(`lfu-decay-time`, 기본 1분), 이 실험은 한 번에 1.5초쯤이면 끝나서 줄어들 시간이 없었습니다. 실제 인기 상품은 훨씬 천천히 바뀝니다. "LFU는 변화에 적응하는 데 시간이 걸리고, 그 속도를 정하는 설정이 있다"는 정도로 읽는 것이 맞습니다.

두 조건을 합치면, 정책 선택보다 먼저 볼 것은 **메모리가 자주 읽히는 키 집합을 담을 만큼 되는가**입니다. 넉넉하면 정책 차이는 작고, 빠듯하면 어떤 정책도 적중률을 넉넉할 때만큼 지키지 못했습니다.

## 4. 큰 키 찾기

메모리가 찼을 때 한도를 올리기 전에 확인할 것이 있습니다. **몇 개 안 되는 큰 키가 메모리 대부분을 차지하고 있지 않은가**입니다. 1KB 캐시 키 20,000개 사이에 큰 키 5개(5MB 문자열, 필드 50만 개 해시, 항목 30만 개 리스트, 멤버 20만 개 집합과 정렬 집합)를 섞어 넣고 찾아봤습니다.

### redis-cli --bigkeys와 --memkeys

`redis-cli`에는 키 공간을 훑어 큰 키를 알려 주는 옵션이 있습니다. 문서에 따르면 `SCAN`을 쓰므로 바쁜 서버에서도 실행할 수 있고, 부담을 더 줄이려면 `-i` 옵션으로 사이사이 쉬게 할 수 있습니다.

```text
$ redis-cli --bigkeys
Biggest   list found "feed:all" has 300000 items
Biggest   hash found "cart:all" has 500000 fields
Biggest string found "session:blob" has 5242880 bytes
Biggest    set found "follows:celebrity" has 200000 members
Biggest   zset found "rank:global" has 200000 members

$ redis-cli --memkeys
Biggest   list found "feed:all" has 8651928 bytes
Biggest   hash found "cart:all" has 28194416 bytes
Biggest string found "session:blob" has 6291512 bytes
Biggest    set found "follows:celebrity" has 11145848 bytes
Biggest   zset found "rank:global" has 20337952 bytes
```

둘의 기준이 다릅니다. `--bigkeys`는 **원소 개수**, `--memkeys`는 **바이트**입니다. 리스트는 항목이 30만 개로 정렬 집합(20만 개)보다 많지만, 메모리는 정렬 집합이 두 배 넘게 씁니다. 메모리가 문제라면 `--memkeys`를 봐야 합니다.

한계도 있습니다. 두 옵션 모두 **타입별로 가장 큰 키 하나**만 보여 줍니다. 큰 해시가 둘이면 두 번째는 보이지 않습니다. 문서에는 둘을 합치고 상위 N개를 보여 주는 `--keystats` 옵션도 있습니다.

### SCAN과 MEMORY USAGE로 상위 N개 뽑기

상위 N개나 접두사별 합계가 필요하면 직접 훑으면 됩니다. `SCAN`으로 키를 조금씩 가져오고 `MEMORY USAGE`로 크기를 잽니다. `KEYS *`는 쓰지 않습니다. 문서가 큰 데이터베이스에서 성능을 망칠 수 있다고 경고하는 명령입니다.

```js
let cursor = 0;
do {
  const res = await redis.scan(cursor, { COUNT: 100 });
  cursor = res.cursor;
  const sizes = await Promise.all(res.keys.map((k) => redis.memoryUsage(k)));
  res.keys.forEach((key, i) => {
    if (sizes[i] === null) return;             // 훑는 사이 만료·삭제된 키
    const prefix = key.split(':')[0];          // 접두사별 합계
    // ... 상위 N개와 접두사별 합계를 갱신
  });
} while (cursor !== 0);
```

```text
훑은 키 20005개, 101ms
--- 큰 키 ---
cart:all            hash    26.89MB
rank:global         zset    19.40MB
follows:celebrity   set     10.63MB
feed:all            list     8.25MB
session:blob        string   6.00MB
--- 접두사별 합계 ---
cache:*   키 20000개   25.63MB
```

키 20,005개 중 **5개가 71.17MB**, 나머지 20,000개가 25.63MB였습니다(1MB는 1,024×1,024바이트로 계산). 훑는 데는 여러 번 실행해 100~119ms가 걸렸습니다. 접두사별 합계를 함께 내면 "큰 키 하나"가 아니라 "작은 키가 너무 많은 접두사"도 찾을 수 있습니다.

`MEMORY USAGE`는 컬렉션의 원소를 몇 개만 뽑아 평균으로 추정합니다. 문서에 따르면 기본은 5개이고 `SAMPLES 0`이면 전부 셉니다.

| 키 | 기본값(5개 표본) | `SAMPLES 0` | 걸린 시간(기본 → 0) |
|---|---|---|---|
| `cart:all` (해시 50만 필드) | 28,194,416 | 28,193,616 | 0.30~0.36ms → 18.7~19.2ms |
| `rank:global` (정렬 집합 20만) | 20,337,952 | 19,254,952 | 0.32~0.37ms → 0.89~0.91ms |

기본값은 정렬 집합을 5.6% 크게 추정했지만 큰 키를 찾는 데는 충분했습니다. `SAMPLES 0`은 해시에서 50배 넘게 오래 걸렸으니, 전체를 훑을 때는 기본값으로 두고 의심되는 키만 정확히 재는 편이 낫습니다.

## 5. 큰 키는 DEL 말고 UNLINK로

큰 키를 찾았으면 지워야 하는데, 여기에 함정이 있습니다. `DEL`은 메모리를 다 돌려줄 때까지 서버를 붙잡습니다. Redis 7.4의 `redis.conf`는 원소가 수백만 개인 키를 `DEL`로 지우면 서버가 오래, 길게는 몇 초씩 막힐 수 있다고 설명합니다.

필드 200만 개짜리 해시(약 123MB)를 지우면서, 다른 연결에서 `PING`을 계속 보내 가장 느린 응답을 쟀습니다. 세 번 반복한 범위입니다.

| 명령 | 명령에 걸린 시간 | 그동안 다른 연결의 PING 최대 지연 |
|---|---|---|
| `DEL` | 293~315ms | 293~315ms |
| `UNLINK` | 0.27~0.30ms | 0.29~0.33ms |

`DEL` 한 번에 서버 전체가 0.3초 멈췄습니다. `UNLINK`는 문서 설명대로 키를 키 공간에서 떼어 내기만 하고 실제 메모리 회수는 다른 스레드에서 하므로, 다른 요청에 영향이 없었습니다.

코드에서 `DEL`을 `UNLINK`로 바꾸기 어렵다면, Redis 7.4의 `redis.conf`에는 `DEL`을 `UNLINK`처럼 동작하게 하는 `lazyfree-lazy-user-del` 설정이 있습니다. 또 같은 파일은 정책에 따라 키를 지울 때(eviction)와 TTL이 만료될 때도 기본은 `DEL`처럼 붙잡는 방식이며, `lazyfree-lazy-eviction`, `lazyfree-lazy-expire`로 바꿀 수 있다고 설명합니다. 이 글에서는 이 설정들의 효과를 따로 재지 않았습니다.

지우는 것보다 좋은 건 처음부터 크게 만들지 않는 것입니다. 끝없이 자라는 리스트는 `LTRIM`으로 길이를 제한하고, "전체"를 한 키에 담은 해시나 집합은 사용자·날짜 같은 단위로 키를 나누면 키 하나의 크기가 정해진 범위에 머뭅니다.

## 6. 주의할 점과 한계

- **복제나 AOF를 쓰면 한도에 여유를 두세요.** 문서에 따르면 복제본과 AOF로 보낼 변경 사항을 담는 버퍼는 `maxmemory` 비교에 포함되지 않습니다. 실제 사용 메모리는 한도보다 커질 수 있으니 그만큼 빼고 잡아야 하고, 이 버퍼 크기는 `INFO memory`의 `mem_not_counted_for_evict`로 볼 수 있습니다.
- **한도는 순간적으로 넘을 수 있습니다.** 문서는 한 명령이 데이터를 많이 추가하면 한도를 일시적으로 크게 넘을 수 있다고 적고 있습니다.
- **운영 중 정책 변경은 신중하게.** `CONFIG SET maxmemory-policy`로 바로 바꿀 수 있지만, `noeviction`에서 `allkeys-*`로 바꾸는 순간 TTL 없는 키가 지워질 수 있습니다. 먼저 그 Redis에 어떤 종류의 키가 있는지 4장의 방법으로 확인하세요.
- **TTL도 메모리를 씁니다.** 문서는 키에 만료 시간을 두는 데 메모리가 들기 때문에 `allkeys-lru` 같은 정책이 메모리 면에서 더 효율적이라고 설명합니다.
- **이 실험의 한계.** 부하는 "80%가 인기 상품"이라는 단순한 분포 하나이고 몇 초 만에 끝납니다. 적중률 순위는 접근 패턴에 따라 달라지므로, 실제로는 `INFO stats`의 `keyspace_hits`, `keyspace_misses`, `evicted_keys`를 보며 판단해야 합니다. 문서도 이 값들로 정책 선택을 점검하고, `CONFIG SET maxmemory-samples`로 표본 수를 바꿔 미스율이 달라지는지 확인해 보라고 안내합니다.

## 7. 어떤 방법을 고를까

| 상황 | 선택 |
|---|---|
| 캐시 전용 Redis | `allkeys-lru`. 문서가 특별한 이유가 없을 때의 기본 선택으로 권합니다 |
| 접근 빈도 차이가 뚜렷하고 인기 키가 천천히 바뀜 | `allkeys-lfu` 검토, 적중률을 재서 비교 |
| 모든 키가 비슷하게 읽힘 | `allkeys-random` |
| 캐시와 지워지면 안 되는 키가 한 Redis에 있음 | `volatile-lru` + 캐시 키에 TTL 필수. 문서는 가능하면 인스턴스를 둘로 나누라고 권합니다 |
| TTL로 지울 순서를 직접 정하고 싶음 | `volatile-ttl` |
| 큐·락·카운터처럼 잃으면 안 되는 데이터 전용 | `noeviction` + 메모리 사용량과 `errorstat_OOM` 알림 |
| 메모리가 갑자기 참 | `--memkeys`와 SCAN 스크립트로 큰 키부터 확인, 지울 때는 `UNLINK` |

Redis를 캐시로 쓰는 다른 문제는 [캐시 스탬피드 글](/2026/11/24/cache-stampede-redis/)과 [핫 키 글](/2026/11/28/hot-key-redis-key-split-local-cache/)에서 다뤘습니다. 락을 Redis에 둔다면 [Redis 분산 락 글](/2026/12/15/redis-lock-fencing-token/)도 함께 보세요. 락 키가 정책에 따라 지워지면 락이 풀린 것과 같기 때문입니다.

## 마무리

- Redis 7.4의 기본 정책 `noeviction`은 메모리가 차면 **메모리를 더 쓰는 모든 명령**에 OOM 오류를 돌려줍니다. 이미 있는 카운터의 `INCR`도 실패했습니다.
- `allkeys-*`는 오류 없이 **TTL 없는 키까지 지웁니다.** 예제에서는 카운터 1,000개 중 566~1,000개가 망가졌습니다.
- `volatile-*`는 TTL 없는 키를 지키지만, **캐시 키에 TTL을 빠뜨리면 `noeviction`과 같아집니다.**
- 정책보다 먼저 **메모리가 자주 읽히는 키를 담을 만큼 되는지** 보세요. 넉넉하면 정책 차이는 작았고, 빠듯하면 LRU가 무작위와 비슷했습니다.
- 메모리가 차면 `--memkeys`나 `SCAN` + `MEMORY USAGE`로 **큰 키부터** 찾습니다. 예제에서는 키 5개가 약 71MB를 차지했습니다.
- 큰 키는 `DEL` 대신 **`UNLINK`**로 지웁니다. 123MB 해시에서 `DEL`은 서버를 약 0.3초 멈췄고 `UNLINK`는 영향이 없었습니다.

예제 코드는 본문의 코드 조각에 데이터를 채우는 부분과 측정 코드를 더한 것입니다. Docker로 `redis:7`을 `--maxmemory 20mb` 옵션과 함께 띄우고 `redis` npm 패키지 4.7을 설치하면 같은 실험을 해 볼 수 있습니다.

## 참고 자료

- Redis, [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- Redis, [Memory optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
- Redis, [INFO 명령 문서](https://redis.io/docs/latest/commands/info/)
- Redis, [MEMORY USAGE 명령 문서](https://redis.io/docs/latest/commands/memory-usage/)
- Redis, [UNLINK 명령 문서](https://redis.io/docs/latest/commands/unlink/)
- Redis, [SCAN 명령 문서](https://redis.io/docs/latest/commands/scan/)
- Redis, [KEYS 명령 문서](https://redis.io/docs/latest/commands/keys/)
- Redis, [LTRIM 명령 문서](https://redis.io/docs/latest/commands/ltrim/)
- Redis, [Redis CLI 문서](https://redis.io/docs/latest/develop/tools/cli/)
- Redis (GitHub), [Redis 7.4 redis.conf](https://github.com/redis/redis/blob/7.4/redis.conf)
