---
id: differential-test-false-green
slug: differential-test-false-green
type: blog
title: "PostgreSQL이 꺼져 있어도 통과하던 SQL 비교 시험"
description: "세 DB의 답을 비교하는 시험이 PostgreSQL에 접속하지 못해도 303개 통과를 출력했습니다. 접속 실패를 실패로 바꾸고, 엔진마다 답이 다른 질의를 의도한 차이 목록으로 관리한 과정을 정리했습니다."
tags: [테스트, SQL, PostgreSQL]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/sqldiff-cover.png"
  alt: "PostgreSQL이 실행 중일 때와 정지했을 때 모두 PASS 303과 종료 코드 0이 나오고, 수정한 뒤에는 정지 상태에서 FAIL 17과 종료 코드 1이 나오는 비교"
---

## 들어가며

StreamLite는 직접 만든 임베디드 SQL 엔진입니다. SQL의 결과가 맞는지 확인하려면 정답이 필요한데, 정답을 손으로 적으면 제가 잘못 이해한 문법은 시험도 똑같이 틀립니다. 그래서 같은 질의를 StreamLite, SQLite, PostgreSQL에 실행하고 답을 비교하는 시험을 만들었습니다.

이 시험에는 PostgreSQL이 반드시 있어야 할 때 쓰는 `--require-postgres` 옵션이 있었습니다. 그런데 PostgreSQL을 끄고 이 옵션으로 실행해도 시험은 종료 코드 0으로 끝났습니다. 출력된 통과 수는 PostgreSQL이 켜져 있을 때와 똑같이 303개였습니다.

이 글에서는 비교 대상이 빠졌는데도 통과한 이유와 수정 과정을 설명하고, 이어서 SQLite와 PostgreSQL의 답이 서로 다를 때 어느 쪽을 따를지 기록하는 방법을 정리했습니다. 수정한 뒤에는 접속에 실패하면 17개 사례가 모두 실패하고 종료 코드 1이 나옵니다.

## 세 엔진의 답을 비교하는 방법

시험은 `tests/sql_diff.py`와 사례를 모은 `tests/sql_diff_cases.py`로 되어 있습니다. 사례 하나는 테이블을 만드는 준비 문장과 질의 여러 개를 가집니다. 질의마다 세 엔진의 결과를 모아 네 가지 중 하나로 판정합니다.

| 판정 | 뜻 |
|---|---|
| `PASS` | 비교한 엔진의 답이 모두 같음 |
| `DIFF` | SQLite와 PostgreSQL의 답이 다르고, StreamLite는 미리 정한 쪽과 같음 |
| `NOT-RUN` | 기준으로 정한 엔진이 없어 비교하지 못함 |
| `FAIL` | 답이 다르거나, 오류가 나야 할 질의가 성공함 |

같은 오류인지는 문구가 아니라 오류가 났는지로만 봅니다. `ORDER BY`가 없는 질의는 행의 순서를 무시합니다.

CI는 PostgreSQL 컨테이너를 띄우고 `make test-sql-diff SQLDIFF_DSN=...`을 실행합니다. `Makefile`은 접속 주소가 있으면 `--require-postgres`를 붙입니다.

## PostgreSQL을 꺼도 같은 통과 수

아무것도 듣지 않는 포트를 접속 주소로 주면 상황을 재현할 수 있습니다. 수정 직전 커밋에서 실행한 결과입니다.

```sh
# PostgreSQL 실행 중
python3 tests/sql_diff.py --dsn postgresql://diff@127.0.0.1:55441/sqldiff --require-postgres
# 아무것도 없는 포트
python3 tests/sql_diff.py --dsn postgresql://diff@127.0.0.1:55999/sqldiff --require-postgres
```

```text
판정: DIFF=32, PASS=303 (postgres 사용)               # 실행 중, 종료 코드 0
판정: DIFF=3, NOT-RUN=29, PASS=303 (postgres 사용)    # 정지, 종료 코드 0
```

통과 수가 같고, 마지막 줄에는 두 번 모두 `postgres 사용`이 찍혔습니다. 접속에 실패했다는 문장은 출력 어디에도 없었습니다. `NOT-RUN=29`가 유일한 단서인데, 종료 코드만 보는 CI에서는 보이지 않습니다.

Python 패키지 `psycopg`가 설치되지 않은 환경에서도 결과는 같았습니다.

## 원인. 접속 실패가 판정까지 전달되지 않음

접속하는 코드는 모든 예외를 잡아 메모로 남기고 다음으로 넘어갔습니다.

```python filename=tests/sql_diff.py
def run_case(case, workdir, dsn):
    engines = {"ours": Lrn(workdir), "sqlite": Sqlite()}
    pg_note = ""
    if dsn:
        try:
            engines["postgres"] = Postgres(dsn)
        except Exception as err:
            pg_note = f"postgres 연결 실패: {err}"
    # ... 질의마다
    outcome, detail = judge(query, results)
    verdicts.append(Verdict(case["name"], query["sql"], outcome, detail or pg_note))
```

읽기 쉽게 형 표기를 뺀 코드입니다. 네 군데가 이어져 실패가 사라졌습니다.

1. `require_postgres` 값은 `run_case`에 전달되지 않습니다. `main`에서 접속 주소가 비어 있는지만 확인하고 끝납니다.
2. 접속에 실패하면 `engines`에 `postgres`가 없습니다. `judge`는 남은 SQLite하고만 비교하고, 같으면 `PASS`를 돌려줍니다.
3. `pg_note`는 판정에 설명이 없을 때만 붙습니다. `PASS`에는 붙지만 화면에는 `PASS`가 아닌 판정만 출력하고, `NOT-RUN`에는 이미 다른 설명이 있습니다. 메모가 화면에 나올 길이 없습니다.
4. 종료 코드는 `FAIL`의 수만 봅니다. 마지막 줄의 `postgres 사용`은 접속 여부가 아니라 주소를 받았는지를 뜻합니다.

`NOT-RUN` 자체는 필요한 판정입니다. 개발자의 노트북에는 PostgreSQL이 없을 수 있고, 그때도 SQLite와의 비교는 쓸모가 있습니다. 문제는 PostgreSQL이 꼭 있어야 한다고 요청한 실행에도 같은 규칙이 적용된 것입니다.

## 접속 실패를 실패로 판정

수정은 `run_case`가 `require_postgres`를 받아, 접속하지 못하면 질의를 실행하지 않고 바로 실패를 돌려주는 것입니다.

```python filename=tests/sql_diff.py
    if dsn:
        try:
            postgres = Postgres(dsn)
        except Exception as err:  # noqa: BLE001 - 연결 실패의 종류와 상관없이 같은 판정이다
            pg_note = f"postgres 연결 실패: {str(err).splitlines()[0]}"
            if require_postgres:
                return [Verdict(case["name"], "(연결)", "FAIL", pg_note)]
```

프로그램을 시작할 때 한 번만 접속을 확인하는 방법도 있습니다. 다만 시험은 사례마다 새로 접속하므로, 중간에 서버가 내려가는 경우까지 잡으려면 사례마다 판정해야 합니다.

```text
  FAIL [where-logic] (연결)
      postgres 연결 실패: connection failed: connection to server at "127.0.0.1", port 55999 failed: Connection refused
...
판정: FAIL=17 (postgres 사용)                          # 종료 코드 1
```

`FAIL=17`은 SQL의 결함 17개가 아닙니다. 사례 17개가 각각 접속에 실패했다는 뜻입니다. PostgreSQL을 켜고 다시 실행하면 `PASS=303, DIFF=32`로, 이 수정이 새로 찾아낸 SQL 결함은 없었습니다. CI가 실제로 PostgreSQL 없이 통과했던 기록도 확인하지 못했습니다. [수정 커밋](https://github.com/woonyong-choi/streamlite/commit/d94719f0fefbb9217659e70be245d6a99c653b7a)이 막은 것은 그렇게 될 수 있는 상태입니다.

### 결함을 넣어 확인

통과하는 시험이 결함을 잡을 수 있는지는 결함을 넣어 봐야 알 수 있습니다. 엔진 코드를 세 가지로 바꿔 같은 시험을 실행했습니다.

| 넣은 결함 | PostgreSQL 실행 중 | 정지, 수정 전 | 정지, 수정 후 |
|---|---|---|---|
| 0으로 나누면 오류 대신 NULL | 실패 4건 | 통과 | 실패 |
| `LIKE`가 대소문자를 구분하지 않음 | 실패 1건 | 통과 | 실패 |
| NULL의 기본 정렬 순서를 뒤집음 | 실패 2건 | 실패 2건 | 실패 |

앞의 두 결함은 엔진이 SQLite와 같은 답을 내도록 바꾼 것입니다. 이 답이 틀렸다고 말해 줄 수 있는 것은 PostgreSQL뿐이므로, 접속하지 못한 상태에서는 통과합니다. 세 번째는 SQLite를 기준으로 정한 동작이라 PostgreSQL이 없어도 잡힙니다. `NOT-RUN` 29건에는 이런 결함을 잡는 질의가 들어 있었습니다.

## 두 DB의 답이 다르면 어느 쪽이 맞는가

비교 대상이 둘이면 서로 다른 답을 내는 질의가 생깁니다. `SELECT 1 / 0`은 SQLite에서 NULL이고 PostgreSQL에서 오류입니다. 이런 질의를 시험에서 빼면 정작 실수하기 쉬운 곳이 비고, 둘 중 하나하고만 같으면 통과시키면 엔진이 그때그때 다른 쪽을 따라가도 알 수 없습니다.

그래서 답이 갈리는 질의에는 따를 엔진과 이유를 사례 안에 적습니다.

```python filename=tests/sql_diff_cases.py
{"sql": "SELECT 1 / 0",
 "differs": {"like": "postgres", "reason": "0으로 나누기는 오류(SQLite는 NULL)"}},
{"sql": "SELECT id, age FROM people ORDER BY age, id",
 "differs": {"like": "sqlite", "reason": "기본 NULL 순서는 SQLite처럼 가장 작다(PostgreSQL은 가장 크다)"}},
```

![질의가 차이 목록에 없으면 세 엔진이 모두 같아야 PASS이고, 목록에 있으면 따르기로 한 엔진과 같아야 DIFF이며, 어느 쪽이든 어긋나면 FAIL이 되는 판정 흐름](../assets/sqldiff-judge-flow.png)

`DIFF`로 선언한 질의도 따르기로 한 엔진과 답이 다르면 `FAIL`입니다. 위 표에서 NULL 정렬을 뒤집었을 때 실패한 2건이 `DIFF`로 선언된 질의였습니다.

수정 시점의 `DIFF` 32건 중 29건은 PostgreSQL을, 3건은 SQLite를 따릅니다. 갈리는 지점에는 경향이 있습니다.

| 질의 | SQLite | PostgreSQL | StreamLite |
|---|---|---|---|
| `SELECT 'a' + 1` | 문자열을 숫자로 바꿔 계산 | 형식 오류 | 오류 |
| `SELECT CAST('abc' AS INTEGER)` | 0 | 오류 | 오류 |
| `SELECT name FROM people GROUP BY city` | 임의의 행 값 | 오류 | 오류 |
| `... LIMIT -1` | 제한 없음 | 오류 | 오류 |
| `ORDER BY age`의 NULL | 가장 앞 | 가장 뒤 | 가장 앞 |
| `SUM(정수)`가 64비트를 넘음 | 오류 | NUMERIC으로 넓혀 성공 | 오류 |

SQLite가 값을 만들어 돌려주고 PostgreSQL이 거절하는 곳에서는 대부분 PostgreSQL을 따랐습니다. 합계 넘침처럼 더 넓은 숫자 형식이 있어야 가능한 동작은 SQLite를 따랐습니다.

### 목록에 없는 차이는 고칠 대상

목록이 있으면 새 질의를 추가했을 때 나온 차이를 둘로 나눌 수 있습니다. 함수와 형 변환의 경계 질의 22개를 추가하자, 목록에 적은 9건 말고 네 질의에서 StreamLite만 다른 답을 냈습니다.

| 질의 | StreamLite (이전) | SQLite와 PostgreSQL |
|---|---|---|
| `CAST(0.3 AS TEXT)` | `0.29999999999999999` | `0.3` |
| `CAST(' 12 ' AS INTEGER)` | 형식 오류 | 12 |
| `CAST(9007199254740993 AS REAL)` | 변환 오류 | 9007199254740992 |
| `TRIM('xxaxx', 'x')` | 인자 오류 | `a` |

두 DB가 같은 답을 내는데 StreamLite만 다르면 선언할 이유가 없습니다. 네 가지 모두 [엔진을 고쳤고](https://github.com/woonyong-choi/streamlite/commit/2604ad3119ec5f92ef75582de13d15bdae553170), 실수를 문자열로 바꿀 때는 17자리로 고정하는 대신 다시 읽어 같은 값이 되는 가장 짧은 표현을 쓰도록 바꿨습니다.

방침이 바뀌면 목록의 한 줄이 바뀝니다. `SUBSTR('hello', -2)`는 처음에 PostgreSQL을 따랐지만, 나중에 음수 위치를 끝에서 세는 SQLite 방식으로 바꾸면서 `like`와 `reason`만 고쳤습니다. 동작 변경이 시험의 diff에 이유와 함께 남습니다.

## 남은 한계

- `DIFF`로 선언한 질의에서 따르지 않는 엔진이 정말 다른 답을 내는지는 검사하지 않습니다. 현재 저장소의 선언 45건을 따로 확인하니 2건은 세 엔진의 답이 모두 같았습니다. 예를 들어 `LIKE 'F%'`는 대소문자 구분 사례로 선언됐지만, 시험 데이터에 소문자 `f`로 시작하는 이름이 없어 차이가 드러나지 않습니다.
- `--require-postgres` 없이 실행하면 `PASS`는 여전히 SQLite하고만 비교한 결과일 수 있습니다. 출력의 `postgres 사용`도 지금까지 접속 여부가 아니라 주소를 받았는지를 표시합니다.
- 오류는 났는지만 비교합니다. 세 엔진이 서로 다른 이유로 거절해도 통과합니다.

## 마치며

PostgreSQL이 꺼져 있어도 시험이 통과한 이유는 접속 실패를 메모로 남긴 뒤 아무도 읽지 않았고, 종료 코드는 `FAIL`만 셌기 때문입니다. 통과 303개라는 숫자는 303개를 무엇과 비교했는지 알려 주지 않았습니다.

수정 커밋에는 PostgreSQL을 끈 상태의 결과와 켠 상태의 결과를 함께 적었습니다. 외부 의존성이 있는 시험은 의존성을 끊고 한 번 실행해 실패하는지 보는 것을 확인 순서에 넣었습니다. 엔진과 비교 시험은 [개인 저장소](https://github.com/woonyong-choi/streamlite)에서 만들고 있습니다.
