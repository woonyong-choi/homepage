---
id: partial-sql-reported-success
slug: partial-sql-reported-success
type: blog
title: "일부만 처리하고 성공을 반환하던 SQL 엔진"
description: "WHERE가 잘린 DELETE는 전체 행을 지웠고, 메모리가 부족한 SELECT는 값 하나를 비운 채 성공했습니다. 입력, 결과 버퍼, HTTP 응답에서 데이터가 잘리던 세 곳을 찾아 오류로 바꿨습니다."
tags: [SQL, 오류 처리, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/partial-sql-cover.png"
  alt: "4,095바이트에서 WHERE id = 1이 잘려 나가고 5행이 삭제된 DELETE 문장"
---

## 들어가며

MiniDB는 터미널과 HTTP 서버로 SQL을 받아 실행하는 C 언어 SQL 엔진입니다. 이 엔진에 `id`가 1인 행 하나를 지우는 문장을 보냈더니, 테이블의 다섯 행을 모두 지우고 성공을 반환했습니다. 문장에는 `WHERE id = 1`이 분명히 있었습니다.

원인은 파서가 긴 입력의 뒷부분을 버리는 코드였습니다. 같은 방식의 결함이 조회 결과를 만드는 버퍼와 HTTP 응답에도 있었습니다. 세 곳 모두 메모리를 넘치지 않게 잘 막고 있었지만, 데이터를 줄였다는 사실을 호출한 쪽에 알리지 않았습니다.

이 글에서는 데이터가 잘리는 세 지점을 재현하고, 일부만 처리한 결과를 성공 대신 오류로 바꾼 과정을 정리했습니다.

## 데이터가 지나가는 경로

요청 하나는 다음 순서로 처리됩니다. 굵게 표시한 세 단계에서 데이터를 버퍼에 옮겨 담습니다.

1. **파서**가 SQL 문자열을 버퍼에 복사해 해석합니다.
2. 실행기가 행을 읽습니다.
3. **결과 버퍼**에 조회한 행을 문자열로 쌓습니다.
4. **HTTP 응답 버퍼**에 결과를 옮겨 클라이언트로 보냅니다.

## 문제 1. WHERE가 사라진 DELETE

아래는 다섯 행이 든 테이블에서 실행한 결과입니다. 조건 앞의 공백을 4,083칸으로 늘린 문장입니다.

```text
> SELECT COUNT(*) FROM users;
count = 5
> DELETE FROM users    (공백 4,083칸)    WHERE id = 1;
5행 삭제 완료 (TABLE_SCAN)
> SELECT COUNT(*) FROM users;
count = 0
```

일부러 만든 입력이지만, 들여쓰기가 깊거나 긴 문자열이 들어간 쿼리도 같은 길이가 될 수 있습니다.

### 원인: 4,095바이트에서 끝나는 복사

파서는 입력을 4,096바이트 배열에 복사한 뒤 해석했습니다.

```c filename=src/sql/parser.c
char buf[4096];
strncpy(buf, input, sizeof(buf) - 1);
buf[sizeof(buf) - 1] = '\0';
```

`strncpy`에 크기를 넘겼으므로 배열을 벗어나 쓰지는 않습니다. 대신 넘치는 부분은 아무 표시 없이 버려집니다.

![DELETE FROM users 뒤의 공백에서 4,095바이트가 끝나 WHERE id = 1이 파서에 전달되지 않는 위치](../assets/partial-sql-cut-position.png)

남은 `DELETE FROM users`는 문법에 맞는 문장입니다. 파서와 실행기는 받은 문장을 정확히 처리했고, 앞에서 무엇이 사라졌는지 알 방법이 없습니다.

### 해결: 자르지 않고 거절하기

버퍼를 키우면 잘리는 위치가 뒤로 옮겨질 뿐입니다. 한도를 넘은 입력은 앞부분도 실행하지 않도록 바꿨습니다.

```c filename=src/sql/parser.c
char buf[PARSER_MAX_INPUT_LEN + 1];
if (strnlen(input, sizeof(buf)) >= sizeof(buf)) return -1;
memcpy(buf, input, strlen(input) + 1);
```

테이블 이름, 컬럼 이름, 값, `VARCHAR` 크기를 읽는 부분에도 같은 방식의 절단이 있어 함께 오류로 바꿨습니다([커밋 16bce95](https://github.com/woonyong-choi/streamlite/commit/16bce95880f0bd3afe7730c15d765b78fba88052)).

짧은 문장에서도 비슷한 일이 있었습니다. 초기 파서는 `WHERE` 조건 하나를 읽으면 뒤에 남은 내용을 확인하지 않았습니다.

```sql
DELETE FROM users WHERE age = 1 AND name = 'zzz';
```

`AND`부터는 무시되고 `age`가 1인 행이 모두 지워졌습니다. 지금은 문장 끝까지 해석하지 못하면 실행하지 않습니다([커밋 dc3f200](https://github.com/woonyong-choi/streamlite/commit/dc3f200dc329116eba478b6a79973b25dea7d16f)).

## 문제 2. 값 하나가 빈 채로 성공한 SELECT

`SELECT`는 결과를 문자열로 만들어 버퍼에 쌓고, 공간이 모자라면 `realloc`으로 두 배씩 늘립니다. 이 할당이 실패하면 무엇을 반환하는지 확인하려고, 할당 함수를 감싸 원하는 순서에서 한 번만 실패하게 했습니다.

190자 문자열이 든 100행을 조회하면서 첫 번째 `realloc`을 실패시킨 결과입니다.

```text
> SELECT * FROM events;
id | payload
20 | 00000000000000000000 ... 000000000019
21 |
22 | 00000000000000000000 ... 000000000021
...
100행 조회 (TABLE_SCAN)     status=0
```

상태는 성공이고 행도 100개입니다. `id`가 21인 행의 값만 비어 있어, 원래 빈 문자열이 저장된 행과 구분할 수 없습니다.

### 원인: 할당하기 전에 바꾼 크기

```c filename=src/sql/executor.c
while (b->len + (size_t)need + 1 > b->cap) {
    b->cap *= 2;
    char *tmp = (char *)realloc(b->data, b->cap);
    if (!tmp) return;   /* realloc 실패 시 기존 버퍼 유지 */
    b->data = tmp;
}
```

문제가 두 가지 있습니다.

- **실패를 알리지 않습니다.** 반환형이 `void`라서, 호출한 쪽은 값 하나가 빠졌다는 사실을 모른 채 다음 값을 이어서 씁니다.
- **`cap`이 실제 크기와 달라집니다.** 할당을 요청하기 전에 `cap`을 두 배로 바꾸므로, 실패하면 4,096바이트를 가지고 있으면서 8,192바이트가 있다고 기록됩니다.

![cap은 8,192로 바뀌었지만 실제 확보한 크기는 4,096에 머물러, 다음 값부터 경계 밖에 쓰게 되고, 고친 뒤에는 실패를 표시하고 크기를 그대로 두는 설명용 모형](../assets/partial-buffer-capacity-mismatch.gif)

다음 값부터는 공간이 있다고 판단해 확보하지 않은 메모리에 씁니다. AddressSanitizer로 빌드하면 이 지점에서 멈춥니다.

```text
ERROR: AddressSanitizer: heap-buffer-overflow
WRITE of size 191
    #2  buf_append       executor.c:93
    #3  append_row       executor.c:140
    #4  select_scan_cb   executor.c:547
    #5  heap_scan        table.c:555
```

일반 빌드는 멈추지 않고 "100행 조회"까지 출력합니다. 화면에 보이는 증상은 빈 값 하나지만, 실제로는 다른 메모리를 덮어쓰고 있었습니다.

### 해결: 버퍼가 실패를 기억하게 하기

| 방법 | 장점 | 단점 |
|---|---|---|
| `buf_append`가 오류를 반환하고 호출마다 확인 | 실패한 즉시 멈출 수 있음 | 행과 컬럼마다 호출하므로 확인을 빠뜨릴 곳이 많음 |
| 버퍼에 실패를 기록하고, 결과를 넘길 때 한 번 확인 | 확인할 곳이 하나로 모임 | 실패한 뒤에도 호출은 계속될 수 있음 |

두 번째 방법으로 고쳤습니다. 한 번 실패한 버퍼는 이후의 쓰기를 모두 무시하고, `data`와 `cap`은 그대로 둡니다. 메모리가 다시 생겨 나머지 값을 쓸 수 있게 되더라도, 이미 하나가 빠진 결과는 완전해질 수 없기 때문입니다.

```c filename=src/sql/executor.c
char *tmp = (char *)out_realloc(b->data, new_cap);
if (tmp == NULL) {
    b->failed = true;   /* 기존 data와 cap은 그대로라 buf_free가 한 번 해제한다 */
    return;
}
b->data = tmp;
b->cap  = new_cap;
```

실행기는 결과를 넘길 때 반드시 `buf_take()`를 거칩니다. 실패한 버퍼는 여기서 해제되고 오류로 바뀝니다.

```c filename=src/sql/executor.c
static bool buf_take(out_buf_t *b, exec_result_t *res)
{
    if (b->failed) {
        buf_free(b);
        res->status  = -1;
        res->out_buf = NULL;
        res->out_len = 0;
        snprintf(res->message, sizeof(res->message), "%s", OUT_BUF_ALLOC_FAILED_MSG);
        return false;
    }
    buf_transfer(b, res);
    return true;
}
```

100행 가운데 99행이 맞더라도 반환하지 않습니다. 받는 쪽이 어느 값을 믿어도 되는지 판단할 수 없기 때문입니다.

### 결과: 할당을 하나씩 실패시켜 확인하기

같은 조회에서 일어나는 할당을 순서대로 하나씩 실패시킨 결과입니다.

| 실패시킨 할당 | 수정 전 결과 크기 | 수정 전 상태 | 수정 후 상태 |
|---|---:|---|---|
| 없음 | 19,629바이트 | 성공 | 성공 |
| 첫 `malloc` | 0바이트 | 성공 | 오류 |
| 첫 번째 `realloc` | 19,439바이트 | 성공 | 오류 |
| 두 번째 `realloc` | 19,439바이트 | 성공 | 오류 |
| 세 번째 `realloc` | 19,439바이트 | 성공 | 오류 |

저장소의 시험은 할당을 하나씩 실패시킨 직후 같은 조회를 다시 실행해, 정상 결과와 완전히 같은지도 비교합니다. 실패를 처리하면서 잠금이나 래치를 풀지 않았다면 여기서 드러납니다. 수정은 [커밋 b053671](https://github.com/woonyong-choi/streamlite/commit/b053671f969b38ef9c29b2bb7888c78282e054d4)에 있습니다.

## 문제 3. 200 OK로 잘린 HTTP 응답

엔진 안을 고친 뒤에도 HTTP로 조회하면 결과가 잘렸습니다. 서버가 결과를 8,192바이트 배열로 옮기면서 넘치는 부분을 버렸습니다.

```c filename=src/server/server.c
char resp[8192];
size_t off = 0;
if (res.out_buf && res.out_len > 0) {
    size_t copy = res.out_len < sizeof(resp) - 1 ? res.out_len : sizeof(resp) - 1;
    memcpy(resp, res.out_buf, copy);
    off = copy;
}
```

행 수를 늘려 가며 응답을 받은 결과입니다.

| 요청 | 원래 크기 | 받은 크기 | HTTP 상태 |
|---|---:|---:|---|
| `LIMIT 41` | 8,090바이트 | 8,090바이트 | 200 |
| `LIMIT 42` | 8,286바이트 | 8,191바이트 | 200 |
| `LIMIT 43` | 8,482바이트 | 8,191바이트 | 200 |

`LIMIT 42`의 응답은 42번째 행의 중간에서 끝납니다. `Content-Length`도 실제로 보낸 8,191바이트와 일치하므로, 클라이언트는 전송이 정상적으로 끝났다고 판단합니다.

이 서버 코드는 고치지 않고 제거했습니다. 엔진을 프로그램에 붙여 쓰는 라이브러리로 바꾸면서([커밋 86fc383](https://github.com/woonyong-choi/streamlite/commit/86fc38352e83f6b868c08692c846e4e6c8204a90)) 결과 전체를 문자열로 만들어 넘기는 방식이 필요 없어졌기 때문입니다. 지금은 호출하는 쪽이 한 행씩 가져가며, 다음 상태를 구분해서 받습니다.

- `RESULT_NEXT_ROW`: 읽을 행이 있음
- `RESULT_NEXT_DONE`: 모든 행을 정상적으로 읽음
- `RESULT_NEXT_FAILED`: 읽는 도중 실패함
- `RESULT_NEXT_CANCELLED`: 읽는 도중 취소됨

## 남은 한계

- 할당 실패는 실제로 메모리를 소진한 것이 아니라 할당 함수를 감싸 흉내 낸 것입니다.
- 결과 버퍼의 할당만 다뤘습니다. 정렬이나 트랜잭션에서 할당이 실패하는 경우는 이 시험으로 알 수 없습니다.

실행 결과는 Linux에서 `gcc 13.3`으로 수정 전후 커밋을 각각 빌드해 얻었습니다.

## 마치며

세 곳의 코드는 모두 경계를 확인하고 있었습니다. `strncpy`에는 크기를 넘겼고, `realloc`의 반환값도 검사했으며, 응답을 복사할 때도 최솟값을 구했습니다. 빠진 것은 데이터를 줄였다는 사실을 다음 단계에 알리는 일이었습니다. 줄어든 데이터는 다음 단계에서 온전한 데이터와 구분되지 않으므로, 줄인 곳에서 바로 오류를 내야 합니다.

이 엔진은 크래프톤 정글 팀 과제에서 시작했고, 여기서 다룬 수정은 과제가 끝난 뒤 [개인 저장소](https://github.com/woonyong-choi/streamlite)에서 이어 간 작업입니다.
