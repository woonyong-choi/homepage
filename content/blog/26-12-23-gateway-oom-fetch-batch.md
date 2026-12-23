---
id: gateway-oom-fetch-batch
slug: gateway-oom-fetch-batch
type: blog
title: "메모리 한도를 8배로 올려도 재시작한 게이트웨이"
description: "512Mi에서 4Gi까지 한도를 올리며 겪은 OOMKilled의 원인을 다시 재현했습니다. 이벤트를 한 번에 1,000건 읽는 코드가 만든 메모리 피크와, 재시작이 문제를 풀지 못한 이유를 정리했습니다."
tags: [Kubernetes, 장애 진단, Python]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/gateway-oom-cover.png"
  alt: "이벤트를 한 번에 1,000건 읽으면 최대 메모리가 1,387MiB에서 4,028MiB까지 늘고, 10건씩 읽으면 76MiB에서 104MiB에 머무는 그래프"
---

## 들어가며

Opsia는 Kubernetes 클러스터에서 장애가 나면 증거를 모아 원인을 추정하고 수정안을 제안하는 도구입니다. 크래프톤 정글에서 다섯 명이 함께 만들었고, 저는 팀장으로 전체 구조와 이벤트 처리, 서비스 사이의 계약, CI와 배포를 맡았습니다.

7월 7일 저녁, 모든 요청이 지나가는 `api-gateway`가 메모리 부족으로 37번 재시작한 상태였습니다. 컨테이너 메모리 한도를 512Mi에서 1Gi로 올려도 죽었고, 2Gi로 올려도 약 4분 뒤에 다시 죽었습니다. 재시작하는 동안에는 화면이 502를 받았습니다.

이 글에서는 한도를 올리는 것으로 풀리지 않은 이유를 코드에서 찾고, 당시 코드를 다시 실행해 한 번에 읽는 이벤트 수가 메모리에 주는 영향을 측정했습니다. 1,000건씩 읽을 때 최대 1.4~4.0GiB이던 메모리가 10건씩 읽으면 76~104MiB에 머물렀습니다. 마지막에는 이벤트에서 큰 데이터를 빼서 읽는 양 자체를 줄였습니다.

## 게이트웨이가 하는 두 가지 일

대상 클러스터에 설치한 에이전트는 Kubernetes 상태, 지표, 로그, 추적 정보를 주기마다 모아 게이트웨이로 보냅니다. 네 가지가 모이면 증거 묶음 하나가 되고, 다음 순서로 전달됩니다.

1. 게이트웨이가 증거를 PostgreSQL에 저장하면서, 같은 트랜잭션에서 `outbox` 테이블에 이벤트를 한 줄 넣습니다.
2. 별도의 루프가 `outbox`에서 아직 보내지 않은 이벤트를 읽어 NATS로 발행합니다.
3. 워커들이 NATS에서 이벤트를 받아 분석을 이어 갑니다.

저장과 이벤트 등록을 한 트랜잭션으로 묶으면, 저장은 됐는데 이벤트가 사라지는 일을 막을 수 있습니다. 문제는 2번 루프가 HTTP 요청을 처리하는 게이트웨이 프로세스 안에서 함께 돌았다는 점입니다.

```python filename=src/services/gateway/api-gateway/gateway.py
async def _relay_outbox(self) -> None:
    relay = OutboxRelay(self.db, self.bus, Settings.SERVICE_NAME)
    while True:
        try:
            sent = await relay.run_once()
        except Exception as exc:
            # ... 경고 로그
            sent = 0
        if sent >= relay.batch:
            continue
        await asyncio.sleep(Settings.OUTBOX_RELAY_INTERVAL_SECONDS)
```

## 한도를 올린 순서

기록에 남은 상태는 `CrashLoopBackOff`, 마지막 종료 이유 `OOMKilled`, 종료 코드 137이었습니다. 137은 커널이 메모리 한도를 넘긴 프로세스를 강제 종료했다는 뜻입니다. 약 15분 사이에 다음 순서로 설정을 바꿨습니다.

| 단계 | 메모리 한도 | 한 번에 읽는 이벤트 | 함께 바꾼 것 | 결과 |
|---|---:|---:|---|---|
| 처음 | 512Mi | 1,000 | | 37회 재시작 |
| 1차 | 1Gi | 1,000 | | 시작 직후 다시 종료 |
| 2차 | 2Gi | 50 | | 약 4분 뒤 다시 종료 |
| 3차 | 4Gi | 10 | 수집 주기 10초에서 30초, `MALLOC_ARENA_MAX=2` 등 | 약 98Mi, 재시작 0 |

마지막 줄의 98Mi는 새 Pod가 뜬 직후에 본 값입니다. 여러 설정을 한꺼번에 바꿨기 때문에, 이 기록만으로는 어느 것이 얼마나 효과가 있었는지 알 수 없습니다.

## 원인 1. 밀린 이벤트를 1,000건씩 읽는 루프

`OutboxRelay`는 한 번에 읽을 건수를 환경 변수로 받고, 설정하지 않으면 1,000을 썼습니다.

```python filename=src/packages/runtime/relay.py
DEFAULT_BATCH = int(env(DEFAULT_BATCH_ENV, "1000"))

async def run_once(self) -> int:
    rows = await self.store.unsent_events(self.batch, self.source)
    published: list[str] = []
    try:
        for evt in rows:
            await asyncio.wait_for(
                self.publisher.publish_envelope(evt),
                timeout=self.publish_timeout_seconds,
            )
            published.append(evt.event_id)
    # ...
```

`unsent_events`는 고른 행을 모두 받아 이벤트 객체로 바꾼 뒤에 돌려줍니다. 첫 이벤트를 발행하기 전에 1,000건의 본문이 전부 메모리에 올라와 있어야 합니다. 이벤트가 몇백 바이트라면 문제가 없는 구조입니다. 그런데 이 이벤트에는 증거 원문이 통째로 들어 있었습니다. 요청 검사에서 허용한 증거 크기는 1MiB였습니다.

평소에는 1초마다 루프가 돌아 밀린 이벤트가 몇 건 되지 않습니다. 게이트웨이나 NATS가 잠시 멈추면 이벤트가 쌓이고, 다시 시작한 순간에 최대 1,000건을 한꺼번에 읽습니다.

### 재시작해도 같은 묶음을 다시 읽는 이유

메모리 부족으로 죽은 프로세스가 재시작하면 상황이 나아질 것 같지만 그렇지 않습니다. 이벤트를 읽는 쿼리는 `UPDATE ... RETURNING`으로, 다른 프로세스가 같은 행을 가져가지 않도록 점유 표시를 남기면서 본문을 받습니다.

```python filename=src/packages/storage/repositories/outbox.py
stmt = (
    update(table)
    .where(table.c.id.in_(select(claimable.c.id)))
    .values(lease_id=lease_id, leased_until=leased_until)
    .returning(table)
)
async with self.async_connection() as conn:
    rows = (await conn.execute(stmt)).mappings().all()
```

본문을 모두 받은 다음에 트랜잭션이 커밋됩니다. 받는 도중에 프로세스가 죽으면 트랜잭션이 취소되어 점유 표시도 남지 않습니다. 발행된 이벤트는 0건이고, 재시작한 프로세스는 똑같은 이벤트를 처음부터 다시 읽습니다.

![게이트웨이가 밀린 이벤트를 한꺼번에 읽다가 강제 종료되고, 트랜잭션이 롤백되어 재시작한 뒤 같은 이벤트를 다시 읽는 순서](../assets/gateway-oom-loop.png)

그사이에도 에이전트는 증거를 계속 만들고, 게이트웨이가 살아 있는 짧은 시간에 받은 증거는 `outbox`에 새로 쌓입니다. 다음 시작이 이전 시작보다 유리해지지 않습니다.

## 건수와 크기를 바꿔 다시 재현하기

장애 당시의 이벤트 크기와 밀린 건수는 기록에 남기지 않았습니다. 대신 수정 직전 커밋의 `OutboxRelay`와 저장소 코드를 그대로 실행하고, `outbox`에 이벤트 1,000건을 넣어 크기와 배치를 바꿔 가며 프로세스의 최대 메모리를 쟀습니다.

:::note[측정 환경]
Linux 4코어, Python 3.13, PostgreSQL 16.16, NATS 2.10.29. 이벤트 본문은 Pod, 이벤트, 지표, 로그를 흉내 낸 JSON입니다. 게이트웨이 전체가 아니라 발행 루프만 실행했고, 각 조건을 1회 측정했습니다. 메모리 한도는 cgroup으로 걸었습니다.
:::

| 이벤트 하나 | 1,000건씩 | 50건씩 | 10건씩 |
|---:|---:|---:|---:|
| 300KB | 1,387MiB | 130MiB | 76MiB |
| 600KB | 2,710MiB | 측정 안 함 | 91MiB |
| 900KB | 4,028MiB | 262MiB | 104MiB |

이벤트를 읽지 않은 프로세스가 60MiB이므로 나머지는 거의 읽은 이벤트가 차지한 양입니다. JSON을 Python 객체로 바꾸면서 원문보다 4배 넘게 커졌습니다. 1,000건을 모두 발행하는 데 걸린 시간은 300KB 기준으로 1,000건씩 13.1초, 10건씩 9.9초여서, 작게 나눠 읽는다고 느려지지는 않았습니다.

여기에 메모리 한도를 걸면 결과가 한도와 이벤트 크기에 따라 갈립니다.

| 한도 | 300KB × 1,000건 | 600KB × 1,000건 | 900KB × 1,000건 |
|---:|---|---|---|
| 512MiB | 종료 (137) | 종료 (137) | 종료 (137) |
| 1GiB | 종료 (137) | 종료 (137) | 종료 (137) |
| 2GiB | 완료 | 종료 (137) | 종료 (137) |
| 4GiB | 완료 | 완료 | 완료 (여유 68MiB) |

종료된 경우를 확인하면 점유된 행도, 발행된 행도 0건이었습니다. 같은 한도로 몇 번을 다시 시작해도 결과가 바뀌지 않는다는 뜻입니다. 한도를 올리면 통과하는 크기가 조금 커질 뿐이고, 10건씩 읽으면 512MiB에서도 끝까지 발행했습니다.

### 배치만으로 설명되지 않는 2차 시도

2차 단계에서는 이미 50건씩 읽도록 바꾼 뒤였습니다. 위 측정대로라면 이벤트가 900KB여도 262MiB면 충분한데, 실제로는 2Gi 한도에서 4분 만에 다시 죽었습니다. 발행 루프 말고도 메모리를 크게 쓰는 곳이 있었다는 뜻입니다.

의심되는 곳은 에이전트가 보낸 결과를 받는 요청입니다. 같은 증거를 JSON으로 해석하고, 네 종류를 합치고, 여러 테이블에 넣을 본문을 다시 만듭니다. 다만 요청별 메모리를 기록해 두지 않아 이 경로가 원인이었다고 확인하지는 못했습니다. 3차 단계에서 수집 주기를 늘린 것은 이 경로의 부담도 줄이는 조치였습니다.

## 원인 2. 필요보다 촘촘한 수집 주기

한도를 두 번 올린 뒤에야 들어오는 양을 확인했습니다. 두 대상 클러스터가 증거 네 종류를 10초마다 모으고 있었고, 완료된 수집 작업이 이미 5만 8천 건 넘게 쌓여 있었습니다.

계산해 보면 4종류 × 2개 클러스터 × 분당 6회로 1분에 48건, 하루에 약 6만 9천 건입니다. 주기를 30초로 바꾸면 3분의 1이 됩니다. 동시에 수집하는 작업 수의 기본값도 3에서 2로 낮췄습니다.

```python filename=src/packages/config/constants.py
class Target:
    DEFAULT_CLUSTER_ID: Final[str] = "default-target-cluster"
    DEFAULT_EVIDENCE_INTERVAL_SECONDS: Final[str] = "30"
```

코드의 기본값만 바꾸면 이미 등록된 클러스터에는 적용되지 않습니다. 실행 중인 클러스터의 정책은 DB에 따로 있어, 그 값도 함께 바꾸고 정책의 세대 번호를 올려 에이전트가 새 정책을 받게 했습니다.

## 원인 3. 다시 보내도 성공할 수 없는 이벤트

게이트웨이가 안정된 뒤에도 로그에는 `nats.errors.MaxPayloadError`가 반복됐습니다. NATS는 메시지 하나의 크기를 기본 1MiB로 제한합니다. 저희가 증거에 허용한 크기도 1MiB였으니, 상한에 가까운 증거는 이벤트 이름과 식별자를 붙이는 순간 NATS의 제한을 넘습니다. 게다가 수집 결과를 나누어 보내는 경로에는 크기 검사 자체가 없었습니다. 이 경로의 검사는 이날 저녁에 추가했습니다.

앞의 `run_once`는 발행 중 오류가 나면 그 배치를 멈추고 예외를 올립니다. 너무 큰 이벤트는 몇 번을 보내도 실패하지만, 발행되지 않은 이벤트로 남아 점유 시간 60초가 지날 때마다 다시 읽힙니다. 1MiB를 넘는 이벤트 1건을 정상 이벤트 199건과 섞어 재현한 결과입니다.

| 발행 코드 | 25초 뒤 남은 이벤트 | 131초 뒤 남은 이벤트 | `MaxPayloadError` |
|---|---:|---:|---:|
| 수정 전 (10건씩) | 6건 | 4건 | 3회 |
| 수정 후 (10건씩) | 0건 | 0건 | 격리 후 반복 없음 |

같은 배치에 있던 정상 이벤트 몇 건도 함께 밀렸습니다. 재시도로 해결되지 않는 오류는 한 번만 시도하고 실패 보관함(DLQ)으로 옮긴 뒤, 나머지를 계속 발행하도록 바꿨습니다.

```python filename=src/packages/runtime/relay.py
except Exception as exc:
    if self._is_non_retryable_publish_error(exc):
        await self.store.mark_events_dead_lettered(
            [evt],
            f"outbox-relay:{self.source}",
            str(exc),
        )
        # ... 오류 로그
        continue
    raise
```

## 이벤트에는 참조만 싣기

배치를 줄이고 큰 이벤트를 격리해도, 이벤트에 증거 원문이 들어 있는 한 크기 문제는 형태만 바꿔 다시 나타납니다. 다음 날 새벽에 이벤트의 내용을 바꿨습니다. 증거 원문은 `evidence_windows` 테이블에 이미 저장되어 있으므로, 이벤트에는 그 행을 찾을 열쇠와 짧은 요약만 넣습니다. 큰 짐은 보관소에 맡기고 번호표만 전달한다고 해서 claim-check라고 부르는 방식입니다.

```python filename=src/domains/rca/events.py
return {
    "workspace_id": evidence_body.workspace_id,
    "cluster_id": evidence_body.cluster_id,
    # ...
    "evidence_key": evidence_body.evidence_key,
    "kind": "cluster_evidence",
    "payload_size": evidence_payload_size(payload),
    "summary": evidence_summary(evidence_body),
    "kubernetes": {},
    "metrics": {},
    "logs": [],
    "traces": {},
}
```

![이벤트에 증거 전체를 넣으면 308,042바이트이고, 참조만 넣으면 681바이트가 되며 받는 쪽이 원문을 다시 읽는 구조](../assets/gateway-oom-claim-check.png)

300KB 증거로 두 커밋의 코드를 실행하면 이벤트가 308,042바이트에서 681바이트로 줄어듭니다. 받는 워커는 이벤트에 원문이 있으면 그대로 쓰고, 없으면 `evidence_key`로 DB에서 읽습니다. 이미 발행된 옛 이벤트를 처리하는 동안에도 배포를 멈추지 않기 위한 선택입니다.

첫 배포에서는 같은 문제가 한 단계 뒤에서 다시 나왔습니다. 증거를 받은 워커가 다음 이벤트인 `evidence.built`에 원문을 또 싣고 있었습니다. 12분 뒤의 커밋에서 이 이벤트도 참조로 바꾸고, DLQ에 남은 이벤트 269건을 다시 처리했습니다. 배포 기록에는 이후 확인한 구간에서 `MaxPayloadError`가 0건이었다고 남아 있습니다.

그다음에는 발행 루프를 `outbox-relay`라는 별도 Deployment로 옮겼습니다. 이벤트 발행에 문제가 생겨도 로그인과 화면 요청을 처리하는 프로세스가 함께 죽지 않습니다.

## 남은 한계

- 재현은 발행 루프만 따로 실행한 것이고, 이벤트 크기와 건수는 가정한 값입니다. 운영에서 메모리를 얼마나 썼는지 나누어 설명하지는 못합니다.
- 2Gi 한도에서 다시 죽은 원인은 끝까지 확인하지 못했습니다.
- 원인을 고친 뒤에도 게이트웨이의 메모리 한도는 4Gi로 남았고, 요청량은 오히려 2Gi로 올렸습니다. 수정한 코드에 맞는 값을 다시 측정해 낮추는 일은 하지 않았습니다.

## 마치며

게이트웨이가 계속 죽은 이유 가운데 확인된 것은, 밀린 이벤트를 1,000건씩 읽으면서 이벤트마다 증거 원문을 싣고 있던 구조입니다. 읽다가 죽으면 진행 상황이 남지 않아 재시작이 같은 실패를 반복했습니다. 한도를 올리는 동안에는 이 반복이 조금 늦게 나타났을 뿐입니다.

메모리 부족을 만나면 한도를 올리기 전에 한 번에 읽는 양의 상한이 있는지, 그 상한이 건수인지 바이트인지를 먼저 확인해야 한다는 것이 이 일에서 얻은 기준입니다. 건수만 제한한 코드는 한 건의 크기가 커지는 순간 제한이 없는 것과 같아집니다.

이 글의 분석과 수정은 팀 프로젝트에서 제가 맡은 이벤트 처리와 배포 범위의 작업입니다.
