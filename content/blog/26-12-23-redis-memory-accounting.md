---
id: redis-memory-accounting
slug: redis-memory-accounting
type: blog
title: "키 하나를 바꿀 때마다 전체 키의 크기를 다시 세던 저장소"
description: "직접 만든 Redis 호환 서버에서 키가 늘수록 SET 한 번이 느려졌습니다. 메모리 상한을 위한 크기 계산이 원인이었고, 전체를 다시 세는 대신 바뀐 키의 차이만 더하도록 고쳤습니다."
tags: [Redis, 성능, Python]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/redis-memory-cover.png"
  alt: "키 5,000개가 있을 때 한 키를 100번 덮어쓰는 시간이 5.7초에서 0.9밀리초로 줄어든 그래프"
---

## 들어가며

mini-redis는 Redis의 명령 53개를 지원하는 Python 인메모리 서버입니다. `SET`은 해시 테이블에 값을 하나 넣는 일이므로 저장된 키의 수와 관계없이 비슷한 시간이 걸려야 합니다.

실제로는 키가 1,000개일 때 `SET` 한 번에 10.5ms가 걸렸습니다. 키가 100개일 때는 0.94ms였습니다. 서버는 이벤트 루프 하나로 모든 연결을 처리하므로, 한 클라이언트의 `SET`이 끝날 때까지 다른 클라이언트도 기다립니다.

이 글에서는 쓰기 비용이 키 수에 비례한 원인을 찾아 고친 과정을 정리했습니다. 키 5,000개가 있을 때 한 키를 100번 덮어쓰는 시간은 5.7초에서 0.9ms로 줄었고, 키의 수를 바꿔도 거의 일정해졌습니다.

## 쓰기와 메모리 상한의 관계

mini-redis에는 `maxmemory` 설정이 있습니다. 저장한 데이터의 추정 크기가 상한을 넘으면 쓰기를 거부하거나 다른 키를 지웁니다. 그래서 쓰기 명령은 값을 바꾼 뒤 다음 일을 합니다.

1. 바꾸기 전의 값을 복사해 둡니다. 상한을 지킬 수 없으면 이 값으로 되돌립니다.
2. 값을 바꿉니다.
3. 추정 메모리를 갱신합니다.
4. 상한을 넘었는지 확인하고, 넘었으면 정책에 따라 처리합니다.

크기는 Python 객체를 따라가며 `sys.getsizeof`를 더하는 `deep_getsizeof`로 잽니다. 키 하나를 재는 데도 객체 여러 개를 방문하는 비교적 비싼 계산입니다.

## 키 수에 비례하는 쓰기 시간

키의 수만 바꾸고 같은 작업을 재면 비용이 어디에 비례하는지 볼 수 있습니다. 문자열 키를 미리 넣어 두고 첫 번째 키를 100번 덮어쓴 시간입니다.

| 키의 수 | 100번 덮어쓴 시간 | 직전 대비 |
|---:|---:|---:|
| 100 | 81ms | |
| 500 | 426ms | 5.3배 |
| 1,000 | 1,314ms | 3.1배 |
| 2,000 | 2,453ms | 1.9배 |
| 5,000 | 5,739ms | 2.3배 |

키가 50배가 되면 시간은 71배가 되었습니다. 바꾸는 키는 언제나 하나이므로, 한 번 쓸 때마다 다른 키까지 모두 건드린다는 뜻입니다.

### 프로파일로 위치 확인

키가 1,000개인 저장소에서 `set`을 20번 부르고 `cProfile`로 호출 횟수를 셌습니다.

```text
   ncalls  cumtime  filename:lineno(function)
       20    1.216  datastore.py:224(set)
       20    1.214  datastore.py:121(_finalize_mutation)
       20    1.214  datastore.py:117(_sync_memory_for_key)
       20    1.214  datastore.py:84(recompute_memory_usage)
    20000    0.732  datastore.py:132(_estimate_key_size)
       20    0.467  datastore.py:136(_estimate_dataset_memory)
```

`_estimate_key_size`는 키 하나의 크기를 재는 함수입니다. `set`을 20번 불렀는데 20,000번 실행됐으니, 한 번 쓸 때마다 키 1,000개를 모두 다시 재고 있었습니다.

## 원인. 키를 받고도 쓰지 않던 함수

크기를 갱신하는 함수의 이름은 `_sync_memory_for_key`이고, 바뀐 키를 인자로 받습니다. 구현은 그 인자를 버리고 전체를 다시 계산했습니다.

```python filename=store/datastore.py
def recompute_memory_usage(self) -> None:
    self._key_sizes = {
        key: self._estimate_key_size(key, obj)
        for key, obj in self._data.items()
    }
    self._used_memory = self._estimate_dataset_memory()

def _sync_memory_for_key(self, key: str) -> None:
    _ = key
    self.recompute_memory_usage()
```

전체를 두 번 훑습니다. 먼저 키마다 크기를 재서 `_key_sizes`를 새로 만들고, 이어서 `_estimate_dataset_memory`가 저장소 전체의 크기를 한 번 더 잽니다. 키가 5,000개면 `SET` 한 번에 `deep_getsizeof`가 85,004번 호출됩니다.

키마다의 크기를 이미 보관하고 있으면서도 합계를 구할 때는 쓰지 않았습니다. 호출하는 쪽에서는 이름만 보고 키 하나의 일로 알기 쉬웠고, 결과값도 맞았으므로 기존 시험은 모두 통과했습니다.

이 계산은 `maxmemory`를 설정하지 않은 서버에서도 똑같이 일어났습니다. 되돌리기에 쓸 값의 복사(`copy.deepcopy`)도 마찬가지로, 상한이 없어 되돌릴 일이 없는데도 매번 실행됐습니다. 기본 설정에서 꺼져 있는 기능이 모든 쓰기에 비용을 더하고 있었습니다.

## 해결. 바뀐 만큼만 더하기

추정 메모리를 유지하는 방법은 다음과 같이 비교할 수 있습니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 상한이 있을 때만 전체를 다시 계산 | 고칠 곳이 적음 | 상한을 켜면 같은 문제가 그대로 남음 |
| 일정 시간마다 전체를 다시 계산 | 쓰기 경로에서 계산이 빠짐 | 그 사이에 상한을 넘겨도 모름 |
| 키마다 크기를 기억하고 차이만 반영 | 상한을 매번 확인할 수 있음 | 크기가 바뀌는 모든 경로에서 갱신해야 함 |

상한은 쓰기마다 확인해야 하므로 세 번째 방법을 적용했습니다. `_key_sizes`에 남은 이전 크기를 빼고 새 크기를 더합니다.

```python filename=store/datastore.py
def _sync_memory_for_key(self, key: str) -> None:
    previous_size = self._key_sizes.get(key, 0)
    if key not in self._data:
        self._key_sizes.pop(key, None)
        self._used_memory = max(0, self._used_memory - previous_size)
        return

    current_size = self._estimate_key_size(key, self._data[key])
    self._key_sizes[key] = current_size
    self._used_memory += current_size - previous_size
```

![수정 전에는 key:0을 덮어쓸 때 모든 키를 다시 재고, 수정 후에는 key:0만 다시 재는 비교](../assets/redis-memory-recount.png)

합계를 직접 관리하면 갱신을 빠뜨린 경로에서 값이 조금씩 어긋날 수 있습니다. 그래서 크기가 바뀌는 다른 경로도 함께 고쳤습니다. 삭제는 지운 키의 크기를 빼고, 되돌리기는 현재 크기를 뺀 뒤 이전 값을 다시 잽니다. TTL을 추가하거나 제거할 때도 해당 키를 갱신합니다.

되돌리기에 쓸 복사는 상한이 있을 때만 하도록 바꿨습니다. `SET`은 기존 객체를 고치지 않고 새 객체로 바꾸므로 상한이 있어도 복사하지 않습니다. 변경은 [커밋 8266898](https://github.com/woonyong-choi/lrn-redis/commit/826689855c970143e0895e2b8d4b17c6145ab135)에 있습니다.

### 다시 느려지지 않는지 확인하는 시험

시간을 재는 시험은 실행 환경에 따라 결과가 흔들립니다. 대신 전체를 다시 세는 함수가 불리면 실패하는 시험을 추가했습니다.

```python filename=tests/test_persistence_memory.py
def fail_if_called():
    raise AssertionError("single-key mutations must not scan the full keyspace")

monkeypatch.setattr(store, "recompute_memory_usage", fail_if_called)

store.set("one", make_string("a" * 100))
after_growth = store.used_memory
store.delete("two")
```

차이를 더해 온 합계가 전체를 다시 센 값과 같은지 비교하는 시험도 넣었습니다. 전체 계산은 느리지만 정답을 구하는 방법으로는 여전히 쓸모가 있습니다.

## 결과

:::note[측정 환경]
Intel Xeon 2.80GHz 4코어, Linux, Python 3.12.3. 덮어쓰기는 프로세스 CPU 시간으로 5회 측정한 중앙값입니다. 다른 작업과 CPU를 나눠 쓴 환경이라 같은 측정을 두 번 하고 작은 쪽을 적었습니다. 두 번의 차이는 최대 29%였습니다.
:::

| 키의 수 | 수정 전 | 수정 후 |
|---:|---:|---:|
| 100 | 81ms | 0.84ms |
| 500 | 426ms | 0.75ms |
| 1,000 | 1,314ms | 0.79ms |
| 2,000 | 2,453ms | 0.78ms |
| 5,000 | 5,739ms | 0.86ms |

수정 후에는 키의 수와 시간 사이에 뚜렷한 관계가 없습니다. `SET` 한 번의 `deep_getsizeof` 호출도 키의 수와 관계없이 9번입니다. 저장소에 남긴 7월 측정(Apple Silicon)에서는 키 5,000개일 때 2,333ms에서 0.48ms로 줄었습니다.

서버를 띄우고 클라이언트에서 잰 왕복 시간도 확인했습니다. 50회의 중앙값입니다.

| 명령 | 키의 수 | 수정 전 | 수정 후 |
|---|---:|---:|---:|
| `SET` | 100 | 0.936ms | 0.091ms |
| `SET` | 1,000 | 10.496ms | 0.093ms |
| `GET` | 1,000 | 0.067ms | 0.067ms |

`GET`은 크기를 다시 재지 않으므로 처음부터 빨랐습니다. 읽기만 측정했다면 이 문제는 보이지 않습니다. 빈 저장소에 새 키 2,000개를 차례로 넣는 시간은 26.2초에서 0.03초가 되었습니다. 키가 늘 때마다 다음 쓰기가 느려지므로 데이터를 채우는 작업에서는 비용이 제곱으로 쌓입니다.

## 추정값의 기준이 바뀐 점

합계를 구하는 방법이 달라지면서 추정값도 달라졌습니다. 같은 키 1,000개를 재면 수정 전에는 301,091바이트, 수정 후에는 407,890바이트입니다.

예전에는 저장소 전체를 한 번에 재면서 여러 키가 함께 쓰는 객체를 한 번만 셌습니다. 지금은 키마다 따로 재므로 공유하는 객체가 키마다 더해집니다. 같은 `maxmemory`를 설정해도 이전보다 일찍 상한에 닿습니다.

두 값 모두 Python 객체의 크기를 더한 추정이고 운영체제가 보고하는 메모리와는 다릅니다. 상한은 정확한 바이트 수가 아니라 비교 기준이므로, 빠르게 갱신되고 일관된 쪽을 골랐습니다.

## 남은 한계

- **큰 값 하나의 비용은 남아 있습니다.** 키 하나를 다시 잴 때 그 안의 원소를 모두 방문합니다. 길이 10,000인 List에 `RPUSH`를 100번 하면 수정 후에도 752ms가 걸리고, 길이 100일 때는 7.6ms입니다. 원소 단위로 증감을 계산해야 없앨 수 있습니다.
- **상한을 켜면 복사 비용이 더해집니다.** 같은 List에서 `maxmemory`를 설정하면 1,678ms입니다.
- **합계가 드물게 어긋납니다.** 무작위 명령 20,000번 뒤에 전체를 다시 세어 비교하자 두 번, 최대 40바이트 차이가 났습니다. 그 명령이 건드리지 않은 키의 크기가 달라진 경우였고, 원인은 확인하지 못했습니다.

## 마치며

쓰기가 느려진 원인은 키 하나를 받는 함수가 전체를 다시 세고 있었기 때문입니다. 추정값은 맞았고 시험도 통과했으므로, 키의 수를 바꿔 가며 같은 작업을 재기 전에는 드러나지 않았습니다.

이후 저장소에 키의 수만 바꿔 한 작업의 비용을 재는 `benchmark/memory_scaling.py`를 남겼습니다. 비교할 버전의 경로만 바꾸면 같은 작업으로 전후를 잴 수 있습니다.

mini-redis는 크래프톤 정글 팀 과제로 시작했습니다. 이 글의 메모리 상한과 크기 계산은 과제 기간에 제가 작성한 코드이고, 수정은 과제가 끝난 뒤 [개인 저장소](https://github.com/woonyong-choi/lrn-redis)에서 진행했습니다.
