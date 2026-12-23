---
id: sql-storage-limitations
slug: sql-storage-limitations
type: blog
title: "VARCHAR(32)의 마지막 글자가 사라진 이유와 가변 길이 행"
description: "32자를 넣으면 31자가 저장되던 오류를 직렬화 코드에서 찾아 고치고, 고정 폭 행을 가변 길이 행과 overflow 페이지로 바꾸며 파일 크기를 측정했습니다."
tags: [SQL, 저장 구조, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/varchar-storage-cover.png"
  alt: "5바이트 이름 1만 행을 저장한 파일이 VARCHAR(255) 고정 폭에서 3.22MB, varint 가변 형식에서 0.46MB인 막대그래프"
---

## 들어가며

StreamLite의 전신인 MiniDB는 힙 페이지에 행을 저장하고 B+트리로 `id`에서 행의 위치를 찾는 C 언어 SQL 엔진입니다. `VARCHAR(32)` 컬럼에 ASCII 32자를 넣으면 `INSERT`는 성공하는데, 다시 읽으면 31자만 나왔습니다. 40자를 넣어도 오류 없이 31자가 저장되었습니다.

저장에 성공했다고 답한 값이 바뀌는 오류라서, 애플리케이션은 문제를 알 방법이 없습니다. 원인은 직렬화 코드 한 줄이었지만, 그 줄이 쓰는 숫자를 따라가니 행 전체의 배치가 묶여 있었습니다.

이 글에서는 값이 잘리는 위치를 찾아 막고, 고정 폭 행을 가변 길이 행과 overflow 페이지로 바꾼 과정을 정리했습니다. 5바이트 이름 1만 행을 저장한 파일은 `VARCHAR(255)` 기준 3.22MB에서 0.46MB가 되었습니다. 다만 처음 만든 가변 길이 형식은 `VARCHAR(32)`에서 고정 폭보다 오히려 컸고, 행 형식을 한 번 더 바꿔야 했습니다.

## 문제 상황. 오류 없이 바뀌는 값

선언한 길이의 앞뒤 값을 차례로 넣어 보았습니다. 이름은 각각 31자, 32자, 40자입니다.

```text
minidb> CREATE TABLE users (name VARCHAR(32), age INT)
'users' 테이블 생성 완료 (row_size=44, columns=3)
minidb> INSERT INTO users VALUES ('1234567890123456789012345678901', 1)
1행 삽입 완료 (id=1)
minidb> INSERT INTO users VALUES ('12345678901234567890123456789012', 2)
1행 삽입 완료 (id=2)
minidb> INSERT INTO users VALUES ('12345678901234567890123456789012ABCDEFGH', 3)
1행 삽입 완료 (id=3)
minidb> SELECT * FROM users
1 | 1234567890123456789012345678901 | 1
2 | 1234567890123456789012345678901 | 2
3 | 1234567890123456789012345678901 | 3
```

서로 다른 세 값이 같은 값이 되었습니다. 방금 넣은 32자로 `WHERE name = '...'`을 실행하면 0행이 나옵니다.

폭을 바꿔 보면 증상이 두 가지 더 있습니다.

| 입력 | 결과 |
|---|---|
| `VARCHAR(8)`에 `가나다` (UTF-8 9바이트) | `가나` 뒤에 `다`의 첫 바이트 `eb`만 남아 깨진 문자열로 저장 |
| `VARCHAR(0)` 테이블에 `INSERT` | `free(): invalid pointer`로 프로세스 중단 |

## 원인 분석. 종료 문자를 위해 비워 둔 한 바이트

저장된 파일에서 `id`가 1인 32자 행의 44바이트를 꺼내면 값이 파일에 들어가기 전에 이미 잘렸다는 것을 알 수 있습니다.

```text
id    01 00 00 00 00 00 00 00
name  31 32 33 34 35 36 37 38 39 30 31 32 33 34 35 36 37 38 39 30 31 32 33 34 35 36 37 38 39 30 31 00
age   19 00 00 00
```

`name` 칸은 32바이트인데 마지막 바이트가 `00`입니다. 읽는 쪽이 아니라 쓰는 쪽의 문제이므로, 행을 바이트로 바꾸는 `row_serialize`를 확인했습니다.

```c filename=src/storage/schema.c
size_t len = strlen(values[i].str_val);
if (len >= col->size)
{
    len = col->size - 1;
}
memcpy(dst, values[i].str_val, len);
```

칸의 마지막 한 바이트를 C 문자열의 종료 문자(NUL) 자리로 비워 두는 코드입니다. 그런데 읽는 쪽인 `row_deserialize`는 `col->size`바이트를 모두 복사한 다음 메모리 버퍼의 그다음 칸에 NUL을 따로 붙입니다. 디스크에는 NUL이 필요 없는데 한 바이트를 양보하고 있었습니다.

세 증상은 모두 이 분기에서 나옵니다.

- 32자는 `len >= col->size`에 걸려 31바이트가 됩니다.
- 길이를 넘긴 값도 같은 분기를 지나므로 오류가 아니라 앞부분 저장이 됩니다. 바이트 수로 자르기 때문에 한글은 글자 중간이 잘립니다.
- 폭이 0이면 `col->size - 1`이 -1입니다. AddressSanitizer로 빌드하면 이 `memcpy`에서 `negative-size-param: (size=-1)`로 멈춥니다.

부등호를 `>`로 바꾸면 32자는 살아납니다. 하지만 40자는 여전히 조용히 잘리고, 폭 0은 여전히 테이블을 만들 수 있습니다.

## 1단계. 쓰기 전에 거절하기

먼저 값이 바뀌는 일부터 막았습니다. 길이 판단을 직렬화에서 실행기로 옮겨, 칸에 들어가지 않는 값은 행을 건드리기 전에 거절합니다.

```c filename=src/sql/executor.c
case COL_TYPE_VARCHAR:
    if (!varchar_fits(col, input)) {
        varchar_too_long(&res, col);
        return res;
    }
    memcpy(values[i].str_val, input, strlen(input));
    break;
```

`CREATE TABLE`은 폭 1~255만 받습니다. 읽을 때 쓰는 메모리 버퍼가 `str_val[256]`이라 NUL을 빼면 255바이트가 한계입니다. `UPDATE`에도 같은 검사를 넣었습니다. 변경 전체는 [커밋 e369532](https://github.com/woonyong-choi/streamlite/commit/e36953214544a5618d8cb0809137dd24bd098b23)에 있습니다.

```text
minidb> INSERT INTO users VALUES ('12345678901234567890123456789012', 2)
1행 삽입 완료 (id=2)
minidb> INSERT INTO users VALUES ('12345678901234567890123456789012ABCDEFGH', 3)
오류: 컬럼 'name'의 값이 VARCHAR(32) 폭(32바이트)을 넘습니다
```

값이 몰래 바뀌는 일은 없어졌지만 표현할 수 있는 값이 늘어난 것은 아닙니다. `VARCHAR(8)`에 `가나다`는 여전히 넣을 수 없습니다. SQL의 길이는 보통 문자 수인데, 이 엔진에서는 바이트 수였기 때문입니다.

## 폭 하나에 묶인 세 가지 의미

문자 수로 바꾸려면 `col->size`의 의미를 바꿔야 합니다. 이 값은 세 곳에서 다른 뜻으로 쓰이고 있었습니다.

| 쓰이는 곳 | 의미 |
|---|---|
| `VARCHAR(n)` 선언 | SQL이 허용하는 길이 |
| `schema_compute_layout` | 디스크에서 예약하는 바이트 수, 다음 컬럼의 시작 위치 |
| `row_deserialize` | 메모리 버퍼로 복사하는 바이트 수 |

고정 폭 배치에서는 스키마만 있으면 모든 컬럼의 위치를 알 수 있습니다. 위 테이블은 `id` 8바이트, `name` 32바이트, `age` 4바이트로 모든 행이 44바이트이고, 이름이 `Alice`여도 32바이트를 씁니다. UTF-8로 32자를 받으려면 최대 128바이트를 예약해야 하고, 큰 문서를 넣을 칸은 만들 수 없습니다.

저장소의 [개발 기록](https://github.com/woonyong-choi/streamlite/blob/457e62ccc30ef6bef935c987cc73a9e180203208/docs/development-report.md)에 남은 선택지는 두 가지였습니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 고정 배열을 키우기 | 기존 배치와 제자리 `UPDATE`를 유지 | 짧은 값도 최대 폭을 차지하고 상한이 남음 |
| 가변 길이 행과 overflow 페이지 | 실제 길이만 저장하고 페이지보다 큰 값도 저장 | 행이 커지면 옮겨야 하고, 큰 값의 페이지를 따로 회수해야 함 |

두 번째를 골랐고, 이 시점에 엔진을 새로 만들면서 저장 계층에 적용했습니다. 아래부터의 코드는 새 엔진입니다.

## 2단계. 실제 길이만 저장하는 행과 슬롯

새 행 페이지는 앞에서부터 슬롯이, 뒤에서부터 행이 채워집니다. 슬롯은 행의 위치와 길이를 담은 4바이트이고, 색인은 행의 바이트 위치가 아니라 슬롯 번호를 가리킵니다.

![색인은 슬롯 번호를 가리키고 슬롯이 행의 위치와 길이를 알려 주며, 큰 memo 값은 행에 8바이트 참조만 남기고 13개 overflow 페이지에 나뉘어 저장되는 구조](../assets/varchar-page-overflow.png)

이 간접 단계 덕분에 이름이 길어져도 색인을 그대로 둘 수 있습니다. 같은 페이지에 자리가 있으면 행들을 다시 채우고 슬롯의 위치만 바꾸면 됩니다. 자리가 없을 때만 옛 슬롯을 지우고 다른 페이지에 넣습니다. 아래는 [`heap_batch_update`](https://github.com/woonyong-choi/streamlite/blob/457e62ccc30ef6bef935c987cc73a9e180203208/src/storage/heap_store.c#L2319)에서 상태 처리를 뺀 줄인 코드입니다.

```c filename=src/storage/heap_store.c
record_page_status_t put = page_update(batch, page, locator.slot, slice);
if (put == RECORD_PAGE_OK) {
    *new_locator = locator;                 /* 같은 슬롯, 색인 그대로 */
} else if (put == RECORD_PAGE_FULL) {
    page_delete(batch, page, locator.slot); /* 옛 자리를 지우고 */
    insert_slice(batch, slice, new_locator);/* 다른 페이지에 넣는다 */
}
if (batch->heap->indexed) {
    index_update_row(batch, old_key, values, locator, *new_locator);
}
```

행이 옮겨지면 새 위치를 색인에도 같이 적습니다. 옛 자리에 새 주소를 남겨 두는 방법(forwarding)도 있습니다. 색인을 고치지 않아도 되지만 조회할 때 페이지를 한 번 더 읽고, 남겨 둔 주소를 언젠가 치워야 합니다.

삭제한 슬롯 번호는 다시 쓰지 않습니다. 삭제된 행을 가리키던 위치가 나중에 다른 행을 가리키는 일을 막기 위한 규칙입니다.

## 3단계. 페이지에 들어가지 않는 값

행의 인코딩이 4,000바이트를 넘으면 큰 `TEXT`와 `BLOB`부터 overflow 페이지로 보냅니다. 행에는 첫 페이지 번호와 전체 길이를 합친 8바이트 참조만 남습니다.

이때 새로 책임져야 하는 것은 회수입니다. 값을 바꾸면 옛 체인의 페이지를 모두 돌려놓아야 하고, 중간에 실패하면 새로 할당한 페이지를 돌려놓아야 합니다. 같은 행의 `memo`를 10만 바이트 값으로 반복해서 바꾸며 파일 크기를 확인했습니다.

```text
100KB UPDATE  1 회  size 368640
100KB UPDATE  5 회  size 475136
100KB UPDATE 10 회  size 475136
100KB UPDATE 50 회  size 475136
rollback 뒤 이전 값 유지 True  size 475136
```

처음 몇 번은 커지다가 그 뒤로 45번을 더 바꿔도 그대로입니다. 놓은 페이지를 곧바로 재사용하지 않고 두 번의 commit을 기다리기 때문에 초반에 여유분이 생깁니다. 이 규칙이 필요한 이유는 [복구 방식을 비교한 글](/blog/database-transaction-recovery-comparison/)에 정리했습니다.

## 결과. 첫 가변 형식은 고정 폭보다 컸다

가변 길이로 바꾸면 당연히 작아질 것 같지만 첫 형식은 그렇지 않았습니다. 필드마다 종류 1바이트와 길이 4바이트를 붙이고 정수는 모두 8바이트로 저장했기 때문입니다. `(5000, 'aaaaa', 25)` 행 하나가 고정 폭에서는 44바이트인데 첫 가변 형식에서는 96바이트였습니다.

[행 형식을 바꾼 커밋](https://github.com/woonyong-choi/streamlite/commit/8d1bb4496802cbd16cd6fb84d065580b68b4a174)에서는 종류와 길이를 varint 코드 하나로 합쳤습니다. varint는 작은 수를 1바이트로, 큰 수는 필요한 만큼만 늘려 적는 정수 표현입니다.

```c filename=src/storage/record.c
/* 코드: 0 NULL, 1 정수 0, 2 정수 1, 3..10 정수 (코드-2)바이트(최소 폭),
 *       11+2n n바이트 BLOB, 12+2n n바이트 TEXT. */
case RECORD_INTEGER:
    if (value->integer == 0 || value->integer == 1) {
        *code = value->integer == 0 ? CODE_ZERO : CODE_ONE;
        *payload = 0;
    } else {
        *payload = integer_width(value->integer);
        *code = CODE_INT_BASE + *payload;
    }
    return RECORD_OK;
```

짧은 문자열은 종류와 길이가 1바이트에 들어가고, 25는 5바이트 머리와 8바이트 값 대신 코드 1바이트와 값 1바이트가 됩니다. 같은 행이 17바이트로 줄었습니다.

세 형식에 1만 행을 넣고 DB 파일 크기를 비교했습니다. 테이블은 `(id, name, age)`이고 이름은 모두 같은 길이입니다.

| 선언 | 실제 이름 길이 | 고정 폭 | 첫 가변 형식 | varint 형식 |
|---|---:|---:|---:|---:|
| `VARCHAR(32)` | 5바이트 | 0.82MB | 1.26MB | 0.46MB |
| `VARCHAR(32)` | 32바이트 | 0.82MB | 1.53MB | 0.74MB |
| `VARCHAR(255)` | 5바이트 | 3.22MB | 1.26MB | 0.46MB |
| `VARCHAR(255)` | 255바이트 | 3.22MB | 3.81MB | 3.07MB |

:::note[비교 조건]
파일 크기에는 기본 키 색인이 포함됩니다. 고정 폭은 4,096바이트 페이지를 쓰는 옛 엔진(`e369532`), 가변 형식은 8,192바이트 페이지를 쓰는 새 엔진(`9dd6e18`, `457e62c`)이라 행 형식 외의 차이도 조금 섞여 있습니다. Linux, `gcc 13.3`에서 빌드했습니다.
:::

고정 폭의 크기는 선언한 길이가 정하고, 가변 형식의 크기는 실제 길이가 정합니다. 그래서 짧은 값이 긴 칸에 들어 있을수록 차이가 크고, 칸을 꽉 채우면 거의 같아집니다. 첫 형식의 열은 가변 길이가 공간을 아끼는 것이 아니라, 필드마다 붙는 정보가 아낀 공간보다 작을 때만 이득이라는 것을 보여 줍니다.

공간이 줄어도 빨라지지는 않았습니다. 저장소에 남긴 측정에서 7열짜리 1만 행을 모두 읽는 시간의 중앙값은 형식을 바꾸기 전후 모두 약 2.0ms였습니다.

## 남은 한계

- 새 엔진은 `VARCHAR(n)`의 `n`을 강제하지 않습니다. `VARCHAR(32)`에 33자를 넣으면 자르지 않고 33자를 그대로 저장합니다. SQLite와 같은 동작이고 [데이터 문서](https://github.com/woonyong-choi/streamlite/blob/457e62ccc30ef6bef935c987cc73a9e180203208/docs/data.md)에도 `TEXT`의 별칭이라고 적었습니다. 문자 수로 검사하는 `value_check_varchar` 함수는 만들어 두었지만 SQL 실행기에 연결하지 않았습니다. 길이 제한이 필요하면 지금은 애플리케이션이 확인해야 합니다.
- 행을 읽으려면 필드의 길이를 앞에서부터 더해야 합니다. 고정 폭처럼 위치를 바로 계산할 수 없습니다.
- 한 행의 `TEXT`와 `BLOB` 합은 63MiB까지입니다.

## 마치며

마지막 글자가 사라진 이유는 디스크에 필요 없는 종료 문자의 자리를 비워 둔 코드였습니다. 자르던 자리를 거절로 바꾸는 데는 몇 줄이면 충분했지만, 선언한 길이까지 온전히 담으려면 SQL의 길이와 디스크의 예약 크기를 나누어야 했습니다.

이후 길이 검사는 n-1, n, n+1과 0을 기본 시험으로 두었습니다. 저장 형식을 바꿀 때는 같은 데이터를 넣은 파일의 크기를 바꾸기 전과 비교해 기록합니다. 고정 폭 엔진은 크래프톤 정글 팀 과제에서 시작했고 엔진 코드는 제가 주도해 대부분 구현했습니다. 이 글의 수정과 새 저장 구조는 과제가 끝난 뒤 [개인 저장소](https://github.com/woonyong-choi/streamlite)에서 이어 간 작업입니다.
