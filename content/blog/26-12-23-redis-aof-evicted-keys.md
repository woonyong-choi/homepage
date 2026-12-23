---
id: redis-aof-evicted-keys
slug: redis-aof-evicted-keys
type: blog
title: "메모리 상한으로 퇴출한 키가 재시작하면 되살아나는 AOF"
description: "직접 만든 Redis 호환 서버에서 키 3개가 재시작 뒤 14개로 늘었습니다. 기록 순서와 재생 조건에서 원인을 찾고, AOF에 명령 대신 실행 결과를 남기도록 바꿨습니다."
tags: [Redis, 영속성, Python]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/redis-aof-cover.png"
  alt: "종료하기 전 3개였던 키가 재시작한 뒤 14개로 늘어난 결과"
---

## 들어가며

mini-redis는 RESP2 프로토콜로 명령을 받아 값을 저장하는 Python 서버입니다. 메모리 상한을 정하면 상한을 넘을 때 키를 골라 지우고(퇴출), AOF(Append Only File)를 켜면 쓰기 명령을 파일에 남겨 재시작할 때 다시 실행합니다.

두 기능은 따로 쓰면 문제가 없었지만 함께 켜면 재시작한 서버의 데이터가 달라졌습니다. 상한 2,000바이트와 `allkeys-random` 정책으로 키 40개를 차례로 쓰면 서버에는 3개가 남습니다. 이 서버를 끄고 상한 없이 다시 켜자 키가 14개로 늘었습니다.

이 글에서는 퇴출된 키가 되살아난 원인 두 가지를 찾고, AOF에 받은 명령 대신 실행 결과를 남기도록 바꾼 과정을 정리했습니다. 무작위 명령열로 비교한 `SET` 시험에서 재시작 뒤 데이터가 달라지는 경우는 300회 중 153회에서 0회가 되었습니다. 한 가지 명령에는 아직 같은 종류의 문제가 남아 있습니다.

## 쓰기 명령이 기록되는 과정

서버는 명령을 실행한 뒤 그 결과가 오류가 아니면 AOF에 기록합니다.

```python filename=server.py
result = dispatch(command, self.store, self.expiry)
self.persistence.record_command(command, result)
writer.write(encode(result))
```

퇴출은 `dispatch` 안에서 일어납니다. 저장소는 새 값을 먼저 넣고, 추정 메모리가 상한을 넘으면 정책에 따라 키를 골라 지웁니다. 클라이언트가 보낸 적 없는 삭제이므로 저장소가 직접 AOF에 `DEL`을 남깁니다.

```python filename=store/datastore.py
while self._used_memory > self.maxmemory_bytes:
    candidate = self._select_eviction_candidate()
    if candidate is None:
        raise MemoryLimitError("OOM command not allowed when used memory > 'maxmemory'")
    self.delete(candidate, reason="eviction")
```

`delete`는 이유가 `eviction`이나 `expiry`일 때 `record_delete`를 호출합니다. 즉 퇴출 기록이 빠져 있던 것은 아닙니다.

## 재시작 전후의 키 비교

서버를 실제로 띄워 TCP로 쓰고, 종료하고, 같은 AOF로 다시 띄워 키 목록을 비교했습니다. 값은 모두 200바이트이고 `MSET`은 키 5개를 한 번에 씁니다.

| 명령과 정책 | 재시작할 때 상한 | 종료 전 | 재시작 후 | 달라진 점 |
|---|---|---:|---:|---|
| `SET` 40회, `allkeys-random` | 없음 | 3개 | 14개 | 11개가 되살아남 |
| `SET` 40회, `allkeys-random` | 같음 | 3개 | 3개 | `item:35`가 생기고 `item:33`이 사라짐 |
| `MSET` 1회, `allkeys-lru` | 없음 | 1개 | 5개 | 4개가 되살아남 |
| `SET` 40회, `allkeys-lru` | 없음 | 3개 | 3개 | 같음 |

두 번째 줄은 키의 수가 같아서 개수만 비교하면 정상으로 보입니다. 실제로는 지운 키가 하나 돌아오고, 남아 있던 키가 하나 없어졌습니다.

## 원인 1. 저장보다 먼저 기록된 삭제

키 두 개로 줄이면 원인이 AOF에 그대로 드러납니다. `a`를 저장한 상태에서 `b`를 저장하고, 상한을 넘었을 때 방금 쓴 `b`가 퇴출 대상으로 뽑힌 경우입니다.

```text
SET a xxx...
DEL b
SET b xxx...
```

메모리에는 `a`만 있지만 파일의 마지막 줄은 `SET b`입니다. 삭제는 실행 도중에 바로 기록되고, 그 삭제를 일으킨 명령은 실행이 끝난 다음에 기록되기 때문입니다.

![b를 저장하고 퇴출한 뒤 DEL b와 SET b가 이 순서로 AOF에 남아, 재시작하면 b가 다시 생기는 과정](../assets/redis-aof-record-order.png)

다른 키가 퇴출되면 두 줄의 순서가 바뀌어도 결과가 같습니다. 문제는 명령이 방금 쓴 키를 스스로 밀어냈을 때만 생깁니다. `allkeys-random`은 방금 쓴 키도 후보로 뽑으므로 `SET` 한 번에도 일어납니다.

`allkeys-lru`는 가장 오래 쓰지 않은 키를 고르므로 `SET` 하나가 자기 키를 밀어내지 않습니다. 그런데 `MSET a b c`에서는 `c`를 쓰는 동안 앞에서 쓴 `a`와 `b`가 퇴출될 수 있습니다. 파일에는 `DEL a`, `DEL b`, `MSET a b c`가 남고, 재시작하면 셋 다 살아납니다.

## 원인 2. 재생하면서 다시 고르는 퇴출 대상

같은 상한으로 재시작했을 때 `item:33`이 사라진 것은 다른 원인입니다. 재생은 AOF의 명령을 평소와 같은 `dispatch`로 실행합니다. 이때도 메모리 상한이 켜져 있으므로, 되살아난 키가 상한을 넘기면 퇴출이 한 번 더 일어납니다.

원래 실행에서 무엇을 퇴출했는지는 이미 `DEL`로 기록되어 있습니다. 재생 중에 새로 고른 대상은 그 기록과 다를 수 있고, 재생하는 동안에는 기록을 멈춰 두므로 AOF에도 남지 않습니다. 살아 있어야 할 키가 조용히 없어집니다.

같은 원인으로 서버가 시작하지 못하기도 했습니다. Hash에 `HSET`을 반복하면 퇴출된 필드까지 되살아나 쌓이고, 키 하나의 크기가 상한보다 커지면 재생이 다음 오류로 끝났습니다.

```text
ValueError: failed to replay command ['HSET', 'h7', 'f1', ...]:
OOM command not allowed when used memory > 'maxmemory'
```

## 해결. 실행이 끝난 뒤의 상태를 기록하기

기록과 실제 상태를 맞추는 방법은 여러 가지가 있습니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 명령을 실행하기 전에 퇴출 | 삭제가 먼저 기록되는 순서가 실제 순서와 같음 | 명령이 늘릴 크기를 미리 알 수 없어 상한을 잠시 넘김 |
| 퇴출 기록을 모았다가 명령 뒤에 기록 | 기록 형식을 바꾸지 않음 | 명령 도중에 퇴출됐다가 다시 만들어진 키를 구분하지 못함 |
| 실행이 끝난 뒤 남아 있는 결과를 기록 | 퇴출이 언제 일어났는지와 무관함 | 명령마다 결과를 어떻게 적을지 정해야 함 |

Redis는 첫 번째 순서를 씁니다. 7.4.9의 [`processCommand`](https://github.com/redis/redis/blob/7.4.9/src/server.c#L4023-L4030)는 명령을 실행하기 전에 `performEvictions`를 호출합니다. mini-redis는 값을 넣은 뒤 상한을 확인하고, 상한을 지킬 수 없으면 되돌리는 구조라 순서를 바꾸려면 모든 쓰기 경로를 고쳐야 합니다. 그래서 세 번째 방법을 적용했습니다.

기록 함수는 이미 `EXPIRE`를 절대 시각인 `PEXPIREAT`으로 바꿔 적고 있었습니다. 같은 자리에서 키가 남아 있는지 확인하고, 없으면 저장 명령 대신 `DEL`을 적습니다. 아래는 주석을 뺀 코드입니다.

```python filename=store/persistence.py
if cmd_name == "SET":
    key = args[0]
    if not self.store.exists(key):
        return [["DEL", key]]
    # ...

if cmd_name == "MSET":
    commands = []
    for key in dict.fromkeys(args[::2]):
        obj = self.store.get(key)
        commands.append(
            ["DEL", key] if obj is None else ["SET", key, _to_text(obj.value)]
        )
    return commands
```

`MSET`은 받은 인자를 그대로 쓰지 않고 키마다 지금 저장된 값을 읽어 `SET`이나 `DEL`로 나눕니다. `INCR`, `HSET`, `RPUSH` 같은 나머지 쓰기 명령도 실행한 뒤 키가 없으면 `DEL`로 바꿉니다.

재생할 때는 상한을 잠시 끕니다. 퇴출 결과가 이미 기록에 들어 있으므로 다시 고를 필요가 없습니다.

```python filename=store/persistence.py
def _replay_stream(self, handle) -> None:
    limit = self.store.maxmemory_bytes
    self.store.maxmemory_bytes = 0
    try:
        self._read_stream(handle)
    finally:
        self.store.maxmemory_bytes = limit
```

재생이 끝나면 호출한 쪽에서 상한을 한 번 적용하므로, 이전보다 작은 상한으로 시작해도 상한은 지켜집니다. Redis도 데이터를 읽어 들이는 동안에는 [퇴출하지 않습니다](https://github.com/redis/redis/blob/7.4.9/src/evict.c#L466). 전체 변경은 [커밋 4ade14e](https://github.com/woonyong-choi/lrn-redis/commit/4ade14e1ec3ec2072d1ae9b7940946652bfb905e)에 있습니다.

## 결과

앞의 네 조건은 수정한 서버에서 모두 종료 전과 같은 키로 복구됐습니다. 고정된 예시만으로는 다른 명령을 놓칠 수 있어, 명령 종류마다 무작위 명령 20개를 실행하고 재생한 상태를 비교하는 시험을 300회씩 돌렸습니다.

:::note[시험 조건]
Python 3.12.3, `allkeys-random`, 상한 2,500바이트(`INCR`은 1,200바이트). 서버와 같은 `dispatch`, `record_command` 순서로 호출했고 네트워크는 거치지 않았습니다. 키, 값, 필드까지 모두 같아야 일치로 셌습니다.
:::

| 명령 | 수정 전, 같은 상한 | 수정 전, 상한 없음 | 수정 후 |
|---|---:|---:|---:|
| `SET` | 138 | 153 | 0 |
| `MSET` (키 3개) | 228 | 278 | 0 |
| `INCR` | 94 | 244 | 0 |
| `APPEND` | 169 | 237 | 0 |
| `RPUSH` (값 3개) | 171 | 297 | 0 |
| `SADD` (멤버 3개) | 206 | 286 | 0 |
| `HSET` (필드 1개) | 147 | 299 | 0 |
| `HSET` (필드 3개) | 271 | 175 | **82** |

숫자는 300회 중 재시작 뒤 상태가 달라진 횟수입니다. 수정 후의 값은 두 상한 조건에서 같았습니다. 수정 전 필드 3개짜리 `HSET`의 271회 중 258회는 앞에서 본 오류로 시작하지 못한 경우입니다.

`INCR`과 `APPEND`는 키가 되살아나는 데 그치지 않고 값도 달라졌습니다. 퇴출된 카운터는 다음 `INCR`에서 1부터 다시 세야 하는데, 재생한 서버에서는 예전 값에 이어서 셉니다.

## 남은 한계. 필드가 여러 개인 HSET

마지막 줄의 82회는 고치지 못한 결함입니다. `HSET h f1 v1 f2 v2`는 필드마다 저장과 퇴출 확인을 따로 합니다. `f1`을 쓴 직후 `h`가 퇴출되고 `f2`가 `h`를 다시 만들면, 메모리에는 `f2`만 남습니다.

이때 `h`는 존재하므로 "키가 없으면 `DEL`"이라는 검사를 통과하고, 원래 명령이 그대로 기록됩니다. 재시작하면 없어진 `f1`까지 돌아옵니다. 키의 존재만 확인한 것은 결과를 기록한 것이 아니라 결과의 일부만 확인한 것이었습니다.

`MSET`처럼 실행 뒤의 값을 읽어 적으면 해결되지만, 큰 Hash에 필드 하나를 더할 때마다 전체를 기록하게 됩니다. 실행 중에 퇴출이 일어난 명령만 전체 값으로 적는 편이 비용이 작을 것으로 보입니다. 아직 적용하지는 않았습니다.

AOF 쓰기가 실패했을 때 이미 바뀐 메모리를 되돌리지 않는 것도 남은 제한입니다. 클라이언트에는 오류를 반환합니다.

## 마치며

퇴출된 키가 되살아난 이유는 삭제가 그 삭제를 일으킨 명령보다 먼저 기록됐기 때문입니다. 여기에 재생 중의 두 번째 퇴출이 겹쳐, 같은 상한으로 재시작하면 살아 있던 키까지 사라졌습니다. 기록에는 실행 결과를 적고, 재생할 때는 새로운 판단을 하지 않도록 바꿨습니다.

영속성 시험은 재시작한 뒤 특정 키가 있는지 보는 방식에서, 종료 직전의 상태 전체와 재시작한 상태 전체를 비교하는 방식이 더 많은 결함을 드러냈습니다. `HSET`에 남은 문제도 이 비교에서 나왔습니다.

mini-redis는 크래프톤 정글 팀 과제로 시작했습니다. 팀 과제 기간에 서버, 메모리 상한, AOF와 스냅샷을 제가 맡았고, Hash와 List 등 일부 자료형은 팀원이 만들었습니다. 이번 수정은 과제가 끝난 뒤 [개인 저장소](https://github.com/woonyong-choi/lrn-redis)에서 진행했습니다.

## 참고

- [Redis 7.4.9 `processCommand`의 maxmemory 처리](https://github.com/redis/redis/blob/7.4.9/src/server.c#L4023-L4030)
- [Redis 7.4.9 `isSafeToPerformEvictions`](https://github.com/redis/redis/blob/7.4.9/src/evict.c#L466)
