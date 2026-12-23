---
id: redis-success-rate-denominator
slug: redis-success-rate-denominator
type: blog
title: "실행하지 못한 요청을 빼고 나온 '4,020회, 오류 0건'"
description: "직접 만든 Redis 호환 서버의 벤치마크가 예외가 난 시나리오를 결과에서 빼고 있었습니다. 숨은 실패를 재현하고, 하나라도 빠지면 실패하는 검증기로 다시 만들었습니다."
tags: [테스트, 벤치마크, Redis]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/redis-denominator-cover.png"
  alt: "실행된 4,020회만 집계되고 실행하지 못한 500회가 빠져 오류 0건으로 보이는 결과"
---

## 들어가며

mini-redis는 Redis의 명령 일부를 직접 구현한 Python 서버입니다. 얼마나 비슷하게 동작하는지 보려고 공식 Redis와 같은 시나리오를 실행해 비교하는 벤치마크를 만들었고, mini-redis의 결과는 "4,020회, 오류 0건"이었습니다.

이 숫자는 전체가 성공했다는 뜻이 아니었습니다. 벤치마크는 시나리오 실행 중에 예외가 나면 화면에 "미구현"이라고 적고 다음으로 넘어갔습니다. 건너뛴 시나리오는 결과 파일에 남지 않아 실행 횟수에도, 오류 수에도 들어가지 않았습니다.

이 글에서는 같은 조건을 다시 실행해 빠진 500회가 무엇이었는지 확인하고, 실행하지 못한 것도 실패로 처리하도록 검증기를 다시 만든 과정을 정리했습니다. 빠져 있던 것은 구현하지 않은 명령이 아니라, 구현했지만 오류가 나던 명령이었습니다.

## 결과 파일이 만들어지는 과정

벤치마크는 문자열, 세션, 카운터, 큐, 순위표, 캐시, 파이프라인의 일곱 시나리오를 공식 Redis와 mini-redis에 차례로 실행합니다. 각 시나리오는 하나 이상의 결과 행을 만들고, 마지막에 모든 행을 JSON과 CSV로 저장합니다.

발표용 설정에서는 시나리오마다 500회를 반복합니다. 파이프라인은 명령 50개를 한 번으로 묶어 10회씩 두 번 실행하므로, 서비스 하나가 모든 시나리오를 마치면 500회짜리 9행과 10회짜리 2행을 더해 4,520회가 됩니다.

오류율은 결과 행마다 계산합니다.

```python filename=benchmark/benchmark.py
@property
def error_rate(self) -> float:
    return self.errors / self.iterations if self.iterations else 0
```

행이 있어야 분모도 있습니다. 행이 만들어지지 않은 시나리오는 이 계산에 나타나지 않습니다.

## 4,020회와 4,520회의 차이

당시의 결과 파일은 폐기해서 남아 있지 않습니다. 3월 19일의 서버와 벤치마크를 꺼내 발표용 설정으로 다시 실행하자 기록과 같은 숫자가 나왔습니다. MongoDB는 이 환경에 설치할 수 없어 메모리에 값을 두는 대역으로 바꿨고, 실행 횟수와 오류 수만 비교했습니다.

| 서비스 | 결과 행 | 실행 횟수 | 오류 |
|---|---:|---:|---:|
| 공식 Redis | 11 | 4,520 | 0 |
| mini-redis | 10 | 4,020 | 0 |

![시나리오 11행 중 mini-redis의 ZADD, ZREVRANGE 행이 없어 합계가 4,020회로 줄고 오류는 0으로 남은 비교](../assets/redis-denominator-rows.png)

mini-redis에는 순위표 시나리오가 없습니다. 결과 파일만 읽으면 알아채기 어렵고, 실행 중 화면에만 다음 줄이 지나갔습니다.

```text
▶ 시나리오 5: Leaderboard (ZADD/ZREVRANGE)
    redis-official 완료
    mini-redis 스킵 (미구현): internal error: maximum recursion depth exceeded
```

"미구현"이라는 분류 뒤에 재귀 깊이 초과라는 실제 오류가 붙어 있습니다.

## 원인. 모든 예외를 미구현으로 분류한 처리

시나리오를 실행하는 코드는 다음과 같았습니다.

```python filename=benchmark/benchmark.py
for svc, r in targets:
    try:
        all_results.append(scenario_leaderboard(r, svc))
        print(f"    {svc} 완료")
    except Exception as e:
        print(f"    {svc} 스킵 (미구현): {e}")
```

벤치마크를 처음 만든 3월 18일에는 이 분류가 대체로 맞았습니다. 팀원들이 명령을 나눠 구현하던 중이라 Hash, List, Sorted Set 명령은 아직 "구현되지 않음" 오류를 돌려주었고, 그때 서버로 실행하면 시나리오 세 개가 이 경로로 빠집니다.

다음 날 명령이 모두 구현된 뒤에도 이 코드는 그대로 남았습니다. 이때부터는 `except Exception`에 걸리는 것이 미구현이 아니라 실제 결함이었습니다.

### 숨어 있던 결함

`ZADD`는 구현되어 있었습니다. 다만 당시 저장소는 쓰기마다 되돌리기에 대비해 기존 값을 `copy.deepcopy`로 복사했습니다. Sorted Set은 노드가 다음 노드를 가리키는 스킵 리스트이고, `deepcopy`는 그 연결을 재귀로 따라갑니다.

멤버를 하나씩 추가하면 Python 3.11에서는 109번째, 3.12에서는 122번째 `ZADD`가 재귀 깊이 제한에 걸려 실패했습니다. 순위표 시나리오는 측정을 시작하기 전에 멤버 300명을 넣으므로 항상 준비 단계에서 끝났습니다.

### 준비 단계와 측정 단계의 차이

측정 중에 난 오류는 원래도 세고 있었습니다. 3월 18일 서버의 `INCR`은 500회 모두 실패했고, 결과 파일에도 오류 500건으로 남았습니다. 오류를 세는 코드는 측정 반복문 안에 있고, 준비 단계의 오류는 그 바깥의 `except`로 갔기 때문입니다.

같은 실패라도 언제 일어났는지에 따라 오류로 세거나 기록에서 빠졌습니다. 측정을 시작하지도 못한 더 심한 실패가 통계에서는 더 깨끗하게 보였습니다.

## 오류를 놓치는 다른 경로

건너뛰기만 고치면 되는지 확인하려고, 실패해야 하는 조건을 만들어 같은 벤치마크를 돌렸습니다.

| 조건 | 기존 벤치마크의 결과 | 종료 코드 |
|---|---|---:|
| 순위표 명령이 예외를 냄 | mini-redis 행 하나가 없음, 오류 0 | 0 |
| MongoDB에 연결되지 않음 | "미구현"으로 출력, 캐시 행이 모두 없음, 오류 0 | 0 |
| `GET`이 항상 빈 값을 반환 | `GET` 500회, 오류 0 | 0 |

세 번째는 건너뛰기와 관계가 없습니다. 측정 함수가 `r.get(key)`를 부르기만 하고 돌아온 값을 보지 않았습니다. 예외가 나지 않으면 모두 성공이었습니다. 데이터를 모두 잃어버린 서버도 빠른 서버로 기록될 수 있었습니다.

세 조건 모두 프로그램은 종료 코드 0으로 끝났습니다. 사람이 화면을 읽지 않으면 자동화된 실행에서는 성공입니다.

## 해결. 빠진 결과를 실패로 처리하기

7월에 벤치마크를 다시 만들면서 네 가지를 바꿨습니다.

**예외를 건너뛰지 않습니다.** 준비, 워밍업, 측정 어디서든 예외가 나면 실행 전체가 끝납니다. 시나리오를 감싸던 `try`를 없앴습니다.

**응답의 내용을 확인합니다.** `GET`은 미리 넣은 키가 비어 있으면 실패하고, `HGETALL`은 저장한 필드와 같은지, 순위표는 결과가 비어 있지 않은지 봅니다.

```python filename=benchmark/benchmark.py
value = client.get(key)
if value is None:
    raise AssertionError(f"GET lost preloaded key {key}")
```

**결과 행의 수를 미리 계산해 비교합니다.** 분모를 실제로 나온 행에서 구하지 않고, 실행하기로 정한 시나리오에서 구합니다.

```python filename=benchmark/benchmark.py
expected_per_round = len(SCENARIOS) * 2 + 4
expected = expected_per_round * CONFIG.rounds
if len(records) != expected:
    raise AssertionError(f"expected {expected} result rows, got {len(records)}")
```

**기능 확인을 성능 측정에서 분리했습니다.** 벤치마크에 쓰인 명령은 일부뿐이므로, 공개한 53개 명령마다 공식 Redis와 응답을 비교하는 `compatibility.py`를 따로 만들었습니다. 서버의 명령 목록과 비교 사례의 목록이 다르면 시험이 실패하므로, 새 명령을 추가하고 비교 사례를 빠뜨릴 수 없습니다.

```python filename=benchmark/compatibility.py
names = {case.name for case in command_cases}
if names != SUPPORTED_COMMANDS or len(command_cases) != len(SUPPORTED_COMMANDS):
    missing = sorted(SUPPORTED_COMMANDS - names)
    extra = sorted(names - SUPPORTED_COMMANDS)
    raise AssertionError(f"invalid command coverage: missing={missing}, extra={extra}")
```

MongoDB와의 비교는 뺐습니다. 세 서비스를 한 보고서에 섞으면서 Redis와 비교한다는 목적이 흐려졌기 때문입니다. 전체 변경은 [커밋 e6dad7c](https://github.com/woonyong-choi/lrn-redis/commit/e6dad7c744ee199f7f93e3e2eec12786add0cda8)에 있습니다.

## 결과

앞에서 만든 조건을 새 벤치마크로 다시 실행했습니다.

| 조건 | 새 벤치마크의 결과 | 종료 코드 |
|---|---|---:|
| 명령이 구현되지 않은 3월 18일 서버 | `command 'FLUSHALL' is not yet implemented` | 1 |
| `GET`이 항상 빈 값을 반환 | `GET lost preloaded key get:0` | 1 |
| 7월 31일 서버, 순위표 멤버 300명 | 모든 행 기록 | 0 |

기존의 "4,020회, 오류 0건"은 폐기했습니다. 저장소에는 대신 53개 명령의 대표 성공 경로가 Redis 7.4.9와 일치한 결과와, 9개 시나리오를 양쪽에서 3회씩 완료한 54행을 남겼습니다. 53/53이 보장하지 않는 것(모든 옵션 조합, 오류 문구, 동시 실행)도 같은 문서에 적었습니다.

순위표가 통과하게 된 것은 [메모리 계산을 고치면서](/blog/redis-memory-accounting/) 상한이 없을 때의 `deepcopy`를 없앴기 때문입니다. 벤치마크를 고쳐서 생긴 변화가 아닙니다.

## 남은 한계. 멤버 494명에서 다시 나는 오류

새 벤치마크는 결함을 숨기지 않지만, 정해 둔 조건 안에서만 확인합니다. 저장소에 남긴 측정은 순위표 멤버가 300명인 설정이었습니다. 멤버를 500명으로 늘려 실행하면 지금 서버도 실패하고, 벤치마크는 종료 코드 1로 끝납니다.

```text
redis.exceptions.ResponseError: internal error: maximum recursion depth exceeded
```

`deepcopy`를 없앤 뒤에도 크기를 재는 `deep_getsizeof`가 같은 연결을 재귀로 따라갑니다. 메모리 상한이 없을 때는 494번째 `ZADD`에서 실패하고, 상한을 켜면 `deepcopy`도 다시 실행되어 122번째에서 실패합니다(Python 3.12.3). 재귀 대신 노드를 반복문으로 방문하도록 바꿔야 하며, 아직 고치지 않았습니다.

벤치마크의 기본값은 멤버 500명이고 발표용 설정이 300명입니다. 작은 설정의 통과를 전체의 통과로 읽지 않으려면, 결과와 함께 어떤 크기까지 확인했는지도 적어야 합니다.

## 마치며

"4,020회, 오류 0건"에서 빠진 500회는 순위표 시나리오였습니다. 재귀 깊이 초과로 시작도 하지 못했고, 벤치마크가 이를 미구현으로 분류해 결과에서 지웠습니다. 성공률의 분모를 실행된 횟수가 아니라 실행하기로 한 횟수로 바꾸고, 하나라도 빠지면 실패하게 했습니다.

개발 중에 임시로 넣은 건너뛰기는 그 조건이 끝난 뒤에 가장 위험해졌습니다. 새 검증기에는 건너뛰는 경로를 두지 않았고, 결과를 저장하기 전에 있어야 할 행의 수를 먼저 확인합니다.

mini-redis는 크래프톤 정글 팀 과제로 시작했습니다. 벤치마크와 Sorted Set은 과제 기간에 제가 작성했고, 다시 만든 검증기는 과제가 끝난 뒤 [개인 저장소](https://github.com/woonyong-choi/lrn-redis)에서 추가했습니다.
