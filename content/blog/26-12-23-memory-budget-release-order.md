---
id: memory-budget-release-order
slug: memory-budget-release-order
type: blog
title: "해제보다 먼저 예산을 돌려주면 깨지는 메모리 상한"
description: "세션이 나눠 쓰는 메모리 예산의 장부는 한도 안이었지만 실제 할당은 한도를 48% 넘을 수 있었습니다. 할당을 직접 세어 원인을 찾고 해제와 반환의 순서를 바로잡은 과정입니다."
tags: [동시성, 메모리 관리, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/budget-order-cover.png"
  alt: "한도 2.03MB에서 장부 최대치는 한도 안이지만 수정 전 실제 최대치는 3.01MB, 수정 후 실제 최대치는 2.01MB인 막대 그래프"
---

## 들어가며

StreamLite는 응용 프로그램 안에 넣어 쓰는 C 언어 SQL 데이터베이스입니다. 여러 세션이 메모리 풀 하나를 나눠 쓰고, 풀에는 전체, 세션, 문장 세 단계의 한도가 있습니다. 한도를 넘는 문장은 결과를 자르지 않고 오류로 끝냅니다.

세션 계층을 만든 직후, 이 한도가 실제로는 지켜지지 않을 수 있다는 점을 발견했습니다. 메모리를 해제하기 전에 예산부터 돌려주는 코드가 있었고, 그 짧은 틈에 다른 스레드가 같은 예산으로 새 메모리를 할당할 수 있었습니다.

이 글에서는 장부만 보면 드러나지 않는 이 초과를 어떻게 재고, 어떤 순서로 고쳤는지 정리했습니다. 틈을 고정한 시험에서 한도 2.03MB인 풀의 실제 사용량은 3.01MB까지 올라갔고, 순서를 바꾼 뒤에는 2.01MB에 머물렀습니다.

## 할당 전에 예약하고 해제 뒤에 반환하는 장부

각 모듈은 `malloc`을 부르기 전에 장부에서 필요한 바이트를 예약합니다. 장부는 풀의 mutex 안에서 세 한도를 모두 확인하고, 하나라도 넘으면 거절합니다.

```c filename=src/sql/database.c
static void *q_malloc(database_t *db, size_t bytes)
{
    if (!q_reserve(db, bytes)) return NULL;
    void *block = malloc(bytes);
    if (block == NULL) q_release(db, bytes);
    return block;
}
```

한도가 뜻을 가지려면 어느 순간에도 다음 관계가 성립해야 합니다.

```text
실제로 살아 있는 요청 바이트 <= 장부의 사용량 <= 한도
```

오른쪽 부등식은 mutex가 지켜 줍니다. 왼쪽은 각 모듈이 순서를 지켜야만 성립합니다. 할당할 때는 예약이 먼저, 해제할 때는 `free`가 먼저여야 합니다. 이 규칙은 장부 타입의 헤더 주석에 "할당하기 전에 reserve, 해제한 뒤 release"라고 적혀 있었습니다.

## 장부로는 보이지 않는 초과

장부에는 최대 사용량을 기록하는 필드가 있지만, 이 값으로는 규칙 위반을 찾을 수 없습니다. 예산을 일찍 돌려주면 장부의 숫자도 함께 일찍 내려가므로, 장부는 언제나 한도 안에 있습니다.

그래서 장부와 별개로 실제 할당을 세는 시험을 만들었습니다. 엔진 소스를 컴파일할 때 할당 함수 이름을 바꿔, 모든 요청이 시험용 할당기를 지나게 합니다. 아래는 Makefile 규칙의 요지입니다.

```sh
gcc -Dmalloc=audit_malloc -Dcalloc=audit_calloc \
    -Drealloc=audit_realloc -Dfree=audit_free \
    -DSESSION_TEST_HOOK -c src/sql/session.c
```

시험용 할당기는 살아 있는 블록의 요청 크기를 더해 둡니다. 예약과 반환이 일어날 때마다 풀의 mutex를 쥔 채 두 값을 비교하고, 실제가 장부보다 크면 위반으로 셉니다.

```c filename=tests/test_session_audit.c
void session_test_locked(const char *where, size_t shared_used)
{
    if (audit_live_now() > shared_used) note_violation(where);
}
```

수정 전 `result.c`로 이 시험을 돌리면 다음과 같은 실패가 나옵니다.

```text
전체 allocator audit: 정상 경로와 수명 순서
  FAIL (line 439): 순서 위반 14 (account_release)
  FAIL (line 448): 닫은 뒤 순서 위반 14 (account_release)
n번째 reserve 실패 sweep
  FAIL (line 357): 기준 실행: 반환·할당 순서 위반 10 (account_release)
```

스레드 하나로 실행해도 위반이 잡힙니다. 두 스레드가 겹치는 순간을 기다리지 않고, 겹치면 문제가 되는 상태 자체를 검사하기 때문입니다.

## 원인. 반환과 해제 사이의 틈

위반이 나온 곳은 결과를 닫는 함수였습니다.

```c filename=src/sql/result.c
mem_ledger_t ledger = (*result)->ledger;
mem_release(&ledger, (*result)->scope, (*result)->accounted);
free(*result);
mem_ledger_drop(&ledger);
```

`accounted`는 해제할 구조체 안에 있는 값입니다. 해제한 뒤에는 읽을 수 없으니 먼저 반환하는 순서가 자연스러워 보입니다. 혼자 쓸 때는 결과가 같지만, 다른 스레드가 있으면 두 줄 사이에 새 예약이 들어올 수 있습니다.

![수정 전에는 스레드 A가 1MB를 반환한 뒤 해제하기 전에 스레드 B의 예약과 할당이 성공해 장부는 2MB인데 실제는 3MB가 되고, 수정 후에는 해제가 끝나고 반환할 때까지 B의 예약이 거절되는 시간 순서 그림](../assets/budget-order-timeline.png)

같은 순서가 네 파일에 있었습니다. 넘칠 수 있는 크기는 먼저 반환한 블록의 크기와 같습니다.

| 위치 | 먼저 반환하던 메모리 |
|---|---|
| `result.c`의 결과와 builder 정리 | 구조체 |
| `session.c`의 세션, 계상 객체, DB 래퍼 정리 | 구조체 |
| `heap_store.c`의 해제 목록, batch 정리 | 페이지 번호 목록과 batch 구조체 |
| `database.c`의 `owned_clear` | 문장이 복사해 둔 값. 큰 `TEXT`면 그 크기 전체 |

앞의 셋은 크기가 작지만 마지막은 사용자가 넣은 값의 크기를 따라갑니다. 1MB 문자열을 조건으로 조회하면 1MB가 겹칠 수 있습니다.

### 틈을 고정해 초과 크기 재기

`owned_clear`가 만드는 초과를 확인하려고, 두 세션이 풀 하나를 나눠 쓰는 시험을 작성했습니다. 한도는 1MB 문자열로 조회하는 문장 하나가 겨우 들어가는 크기입니다. 첫 세션이 블록을 해제하기 직전마다 멈추고, 그 순간 들어갈 수 있는 가장 큰 문장을 두 번째 세션에서 실행합니다.

| | 한도 | 장부 최대치 | 실제 최대치 |
|---|---:|---:|---:|
| 수정 전 | 2,029,463 | 2,029,424 | 3,005,196 |
| 수정 후 | 2,029,463 | 2,029,424 | 2,014,427 |

단위는 바이트이고, 수정 전은 고친 코드에서 이 함수만 옛 순서로 되돌린 빌드입니다. 해제 지점 29곳 중 1곳에서 한도를 975,733바이트, 약 48% 넘었습니다. 두 경우의 장부 최대치는 1바이트도 다르지 않습니다.

멈춤을 넣지 않고 스레드 4개로 조회를 모두 14만 번 시도했을 때는 초과가 한 번도 관찰되지 않았습니다. 틈이 `free` 한 번의 시간만큼 짧기 때문입니다. 부하 시험을 통과했다는 사실은 이 문제가 없다는 근거가 되지 못합니다.

## 해결 방법. 해제를 끝낸 뒤 반환

초과를 막는 방법은 세 가지를 생각할 수 있습니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| mutex를 쥔 채 해제하고 반환 | 순서를 신경 쓰지 않아도 됨 | `free`하는 동안 모든 세션의 예약이 멈춤 |
| 한도에 여유분을 둠 | 코드 변경이 없음 | 넘칠 크기가 값의 크기를 따라가 여유분을 정할 수 없음 |
| 해제한 뒤에 반환 | 잠금 시간이 늘지 않고 한도가 정확함 | 해제 전에 크기와 풀 주소를 따로 보관해야 함 |

세 번째 방법으로 모두 고쳤습니다. 값을 비우는 함수에서는 두 줄의 순서를 바꾸고 크기를 먼저 읽는 것으로 충분합니다.

```c filename=src/sql/database.c
size_t bytes = value_bytes(&cells[i]);
value_clear(&cells[i]);
q_release(db, bytes);  /* 비운 뒤에 몫을 돌려준다 */
```

반대 방향의 순간은 남습니다. 이미 해제했는데 장부에는 아직 쓰는 것으로 보이는 구간입니다. 이때는 다른 세션의 예약이 거절될 수 있지만 한도는 깨지지 않습니다. 한도를 약속하는 장부라면 틀리더라도 이쪽으로 틀려야 합니다.

### 순서를 바꾸면서 생긴 수명 문제

세션의 계상 객체는 순서만 바꿔서는 안 됐습니다. 객체를 먼저 해제하고 나면, 예산을 돌려받을 풀이 그사이에 닫혀 사라질 수 있습니다.

```c filename=src/sql/session.c
pthread_mutex_lock(&pool->lock);
bool last = --account->refs == 0;
pthread_mutex_unlock(&pool->lock);
if (!last) return;
free(account);
pthread_mutex_lock(&pool->lock);
/* ... */
take(pool, &pool->shared_used, sizeof(account_t));
take(pool, &pool->resident_used, sizeof(account_t));
pool->accounts_live--;
/* ... */
pthread_mutex_unlock(&pool->lock);
```

풀은 `accounts_live`가 0이 아니면 닫기를 거절합니다. 그래서 이 카운터를 객체를 해제할 때가 아니라 예산을 돌려준 뒤에 내립니다. "객체가 사라졌다"와 "풀을 더는 건드리지 않는다"를 서로 다른 시점으로 다룬 것입니다.

### 순서 말고도 장부를 벗어난 할당

같은 날 장부를 다시 검토하면서 순서와 무관한 누락도 찾아 고쳤습니다.

- 풀을 여는 함수는 풀 구조체를 먼저 할당한 다음 한도에 들어가는지 확인했습니다. 확인을 할당 앞으로 옮겼습니다.
- WAL 모듈은 핸들 구조체와 경로 복사본을 장부에 올리지 않았습니다. 핸들은 계상하고 경로는 고정 크기 스택 버퍼로 바꿨습니다.
- 정렬에 쓰던 `qsort`는 구현에 따라 내부에서 임시 메모리를 할당할 수 있습니다. 추가 메모리가 없는 힙 정렬로 바꿨습니다.

수정은 [fbfd64d](https://github.com/woonyong-choi/streamlite/commit/fbfd64d936cf6f4a4356196353635a896bd0429e), [7fed8ea](https://github.com/woonyong-choi/streamlite/commit/7fed8ea614c2be61f69ccdf2b2eab35e13913299), [7730506](https://github.com/woonyong-choi/streamlite/commit/7730506a2f958e01802a7ef986a8d3d5d591974a), [418b527](https://github.com/woonyong-choi/streamlite/commit/418b527bb6beaee12f01a2e136dfa52be0539c3b), [28b84ef](https://github.com/woonyong-choi/streamlite/commit/28b84ef9b4af1d66f3b9220709fc680f92b6adf2)에 모듈별로 나뉘어 있습니다.

## 수정을 하나씩 되돌려 본 시험의 범위

네 수정이 시험으로 보호되는지 확인하려고, 고친 코드에서 하나씩만 옛 순서로 되돌려 실행했습니다. 숫자는 실패한 검사 수입니다.

| 되돌린 파일 | 결과 전용 시험 (9,304개) | 힙 전용 시험 (553개) | 세션 전체 시험 (8,832개) |
|---|---:|---:|---:|
| 없음 | 0 | 0 | 0 |
| `result.c` | 260 | 0 | 1,314 |
| `heap_store.c` | 0 | 179 | 0 |
| `session.c` | 0 | 0 | 도중에 중단 |
| `database.c` | 0 | 0 | 0 |

힙 모듈의 위반을 세션 전체 시험이 놓친 이유는 장부에 여유가 있기 때문입니다. SQL 해석처럼 정확한 사용량을 미리 알기 어려운 단계는 상한을 예약합니다. 다른 모듈의 여유분이 작은 위반을 가려 주므로, 모듈마다 자기 할당만 세는 전용 시험이 따로 필요합니다.

마지막 줄은 이 시험들의 빈틈입니다. 가장 크게 넘칠 수 있는 `owned_clear`는 옛 순서로 되돌려도 모두 통과합니다. 시험에 쓰는 값이 여유분을 넘을 만큼 크지 않기 때문으로 보이며, 위에서 쓴 1MB 문자열 시험에서는 드러납니다.

## 한도 안에서 끝나는 문장 만들기

장부가 정확해지면 다음으로 보이는 것은 거절되는 문장입니다. `GROUP BY`는 입력 행의 키와 인자를 모두 모아 정렬한 뒤 집계하고 있어, 결과가 몇 줄이든 메모리가 입력 행 수에 비례했습니다. 그룹마다 개수와 합계 같은 누적 상태만 두는 해시 집계로 바꾸자 메모리가 그룹 수를 따라가게 됐습니다([커밋 baeb23f](https://github.com/woonyong-choi/streamlite/commit/baeb23f68894a408f7485029722912efdeb9b4d8)).

![그룹이 16개일 때 행이 400개에서 4만 개로 늘면 정렬 방식의 메모리는 98KB에서 6.6MB로 늘고 해시 집계는 44KB에서 47KB에 머무는 그래프](../assets/budget-groupby-memory.png)

문장 한도를 4MiB로 두고 4만 행을 16개 그룹으로 묶으면, 바꾸기 전에는 메모리 부족 오류로 끝나고 바꾼 뒤에는 47KB로 끝납니다. 그룹이 1,000개면 575KB를 씁니다. `COUNT(DISTINCT ...)`는 중복을 없애려고 값을 모으므로 여전히 값의 수에 비례합니다.

:::note[측정 환경]
Linux x86-64, `gcc 13.3`. 저장소의 시험은 AddressSanitizer와 UndefinedBehaviorSanitizer를 켠 기본 빌드로, 틈을 고정한 시험과 집계 측정은 `-O2`로 실행했습니다. 바이트 값은 시간 측정이 아니라 요청 크기의 합이며 단위 MB와 KB는 10진수입니다.
:::

## 남은 한계

- 한도는 엔진이 요청한 바이트만 셉니다. `malloc` 내부의 여유 공간과 조각, 스레드 스택은 들어 있지 않아 운영체제가 보여 주는 프로세스 메모리(RSS)의 상한은 아닙니다.
- `owned_clear`의 순서를 지키는 회귀 시험이 저장소에 없습니다. 값이 큰 문장을 섞은 시험을 추가해야 합니다.

## 마치며

장부는 한도 안이었지만 실제 메모리는 한도를 넘을 수 있었고, 원인은 두 줄의 순서였습니다. 자원을 돌려준다는 기록은 자원이 정말 돌아온 뒤에 남겨야 다음 사용자가 그 기록을 믿고 쓸 수 있습니다.

이후 메모리 한도와 관련된 수정에는 실제 사용량이나 최대 예약량을 직접 세는 시험을 함께 두고, 수정 전 구현에서 그 시험이 실패하는지 확인하고 있습니다. 해시 집계를 넣을 때도 같은 방식으로 확인했습니다. 전체 코드는 [개인 저장소](https://github.com/woonyong-choi/streamlite)에 있습니다.
