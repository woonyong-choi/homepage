---
id: outbox-orphan-events
slug: outbox-orphan-events
type: blog
title: "발행 담당을 나눈 outbox에 남은 주인 없는 이벤트"
description: "중복 발행을 막으려고 워커마다 자기 이벤트만 보내게 했더니, 담당 워커가 없는 이벤트가 미발행으로 남았습니다. 행을 먼저 임대한 쪽이 보내도록 바꾸고, 단계별 코드를 다시 실행해 비교했습니다."
tags: [PostgreSQL, 이벤트 처리, Python]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/outbox-orphan-cover.png"
  alt: "이벤트 1,000건을 보낼 때 발행 호출이 3,320회에서 1,000회로 줄고 미발행 200건이 없어진 단계별 막대 그래프"
---

## 들어가며

Opsia는 Kubernetes 클러스터의 증거를 모아 장애 원인과 수정안을 제안하는 5인 팀 프로젝트입니다. 기능마다 나눈 워커 30여 개가 NATS JetStream으로 이벤트를 주고받습니다. 이벤트를 잃지 않으려고 업무 데이터와 보낼 이벤트를 PostgreSQL에 함께 저장하고, 나중에 브로커로 옮기는 transactional outbox를 사용했습니다.

이 구조를 붙인 지 몇 시간 만에 워커들이 서로의 이벤트를 중복 발행했습니다. 워커마다 자기가 만든 이벤트만 보내도록 나누자 중복은 줄었지만, 이번에는 담당 워커가 떠 있지 않은 이벤트를 아무도 보내지 않는 구조가 되었습니다.

이 글에서는 발행 책임을 "누가 만들었는가"에서 "누가 먼저 임대했는가"로 바꾼 과정을 정리했습니다. 같은 이벤트 1,000건으로 단계별 코드를 다시 실행하면 발행 호출은 3,320회에서 1,000회로 줄고, 중간 단계에서 남던 미발행 200건도 없어집니다.

## 이벤트가 outbox를 지나는 과정

이벤트를 처리한 워커가 다음 이벤트를 만들면 아래 순서로 전달됩니다.

1. 워커가 업무 데이터를 쓰는 트랜잭션 안에서 `outbox` 테이블에 다음 이벤트를 저장합니다. 이때 `source` 컬럼에 만든 서비스의 이름이 들어갑니다.
2. 릴레이가 `sent_at`이 비어 있는 행을 읽어 NATS에 발행합니다.
3. 발행한 행에 `sent_at`을 기록합니다.

릴레이는 별도 프로세스가 아니라 워커마다 내장되어 있었습니다. 모든 워커가 `outbox` 테이블 하나를 함께 쓰므로, 여러 릴레이가 같은 테이블을 동시에 읽습니다.

## 문제 1. 같은 행을 여러 릴레이가 읽는 조회

처음 릴레이가 쓰던 조회는 미발행 행을 오래된 순서로 읽기만 했습니다.

```python filename=packages/storage/database.py
async def unsent_events(self, limit: int) -> list[EventEnvelope]:
    table = OutboxModel.__table__
    stmt = select(table).where(table.c.sent_at.is_(None)).order_by(table.c.id).limit(limit)
    async with self.async_connection() as conn:
        rows = (await conn.execute(stmt)).mappings().all()
    # ...
```

첫 번째 릴레이가 `sent_at`을 기록하기 전까지는 다른 릴레이에게도 같은 행이 보입니다. 릴레이가 넷이면 이벤트 하나가 최대 네 번 발행됩니다.

문제는 중복에서 끝나지 않았습니다. 릴레이는 워커의 메인 루프 안에서 돌고, 같은 루프가 생존 신호 파일을 갱신합니다. 당시 커밋에는 릴레이 폭주로 생존 신호가 멈췄고, liveness 검사가 워커를 종료해 CrashLoop가 이어졌다고 적혀 있습니다.

## 첫 번째 수정. 자기 source만 보내기

6월 29일에 조회 조건에 `source`를 추가했습니다. 워커는 자기가 만든 이벤트만 발행합니다.

```python filename=packages/storage/database.py
stmt = (
    select(table)
    .where(table.c.sent_at.is_(None), table.c.source == source)
    .order_by(table.c.id)
    .limit(limit)
)
```

워커가 하나씩만 떠 있으면 두 릴레이가 같은 행을 읽을 일이 없습니다. 하지만 이 조건은 두 가지를 가정합니다.

- **source마다 릴레이가 하나만 있습니다.** 워커를 두 개로 늘리면 둘은 같은 source를 읽으므로 중복이 다시 생깁니다.
- **source마다 릴레이가 반드시 있습니다.** 워커가 꺼져 있거나, 이름이 바뀌거나, 다른 워커와 합쳐지면 그 이름으로 저장된 행은 누구의 조건에도 맞지 않습니다.

첫 번째 가정은 7월 3일에 임대를 넣으면서 필요 없어졌습니다. 두 번째 가정은 7월 8일까지 남아 있었습니다.

![source로 담당을 나누면 plan-worker가 꺼졌을 때 그 source의 행만 미발행으로 남고, source 조건이 없는 전용 릴레이를 더하면 모든 행을 가져가는 구조](../assets/outbox-owner-gap.png)

이런 행은 오류를 내지 않습니다. 발행에 실패한 것이 아니라 읽은 릴레이가 없기 때문에, 로그와 dead letter에는 아무것도 남지 않고 미발행 행 수만 줄지 않습니다.

## 두 번째 수정. 먼저 임대한 쪽이 보내기

담당을 이름으로 정하지 않으면서 중복도 막으려면, 행을 읽는 순간에 "내가 보낸다"는 표시를 남겨야 합니다. 방법은 여러 가지가 있습니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 릴레이를 전체에서 하나만 실행 | 조회가 단순함 | 그 하나가 멈추면 모든 발행이 멈춤 |
| 발행이 끝날 때까지 행 잠금 유지 | 별도 컬럼이 필요 없음 | 브로커를 기다리는 동안 트랜잭션이 열려 있음 |
| 짧은 트랜잭션으로 임대 표시 | 릴레이 수를 늘릴 수 있고 멈춘 릴레이의 행도 회수됨 | 임대가 끝난 뒤 같은 이벤트가 다시 발행될 수 있음 |

적용한 것은 세 번째 방법입니다. 행을 고르는 일과 임대 표시를 문장 하나로 처리합니다.

```python filename=src/packages/storage/repositories/outbox.py
available = or_(table.c.lease_id.is_(None), table.c.leased_until < func.now())
filters = [table.c.sent_at.is_(None), available]
if source is not None:
    filters.append(table.c.source == source)
claimable = (
    select(table.c.id)
    .where(*filters)
    .order_by(table.c.id)
    .limit(limit)
    .with_for_update(skip_locked=True)
    .cte("claimable_outbox")
)
stmt = (
    update(table)
    .where(table.c.id.in_(select(claimable.c.id)))
    .values(lease_id=lease_id, leased_until=leased_until)
    .returning(table)
)
```

두 장치가 서로 다른 구간을 막습니다. `FOR UPDATE SKIP LOCKED`는 이 문장이 커밋되기 전의 짧은 구간에서 다른 릴레이가 같은 행을 기다리지 않고 건너뛰게 합니다. 커밋한 뒤에는 행 잠금이 풀리므로, 발행하는 동안은 `leased_until`(60초)이 다른 릴레이를 막습니다.

![두 릴레이가 서로 다른 행을 임대해 발행하고, 발행 뒤 종료된 릴레이의 행은 60초 임대가 끝난 뒤 다른 릴레이가 같은 ID로 다시 발행하는 순서](../assets/outbox-lease-timeline.png)

### source 조건을 없앤 전용 릴레이

임대를 넣은 뒤에도 조회에는 `source` 조건이 그대로 있었습니다. 7월 8일 새벽에는 메모리 문제를 겪던 게이트웨이에서 릴레이를 떼어 `outbox-relay`라는 프로세스로 분리했는데, 이때도 `source`를 `api-gateway`로 고정하고 배포 파일에 "source 변경 금지"라고 적었습니다.

약 한 시간 뒤 이 고정을 풀었습니다. 임대가 이미 중복을 막고 있으므로 전용 릴레이까지 source를 나눌 이유가 없었습니다.

```yaml filename=deploy/management/services.yaml
# 전용 relay 는 모든 source row 를 lease/skip-locked 로 처리한다.
# 워커 내장 relay 와 동시에 돌아도 같은 outbox row lease 가 중복 발행을 막는다.
- name: OUTBOX_RELAY_SOURCE
  value: "*"
```

워커에 내장된 릴레이는 자기 source만 보내는 방식을 유지했습니다. 평소에는 내장 릴레이와 전용 릴레이가 나누어 보내고, 담당이 없는 행은 전용 릴레이가 가져갑니다. source 없이 찾는 조회에 맞춰 `sent_at IS NULL`인 행만 담는 부분 인덱스도 추가했습니다.

## 단계별 코드로 다시 실행한 결과

각 단계의 커밋을 꺼내 릴레이와 저장소 코드를 그대로 실행했습니다. source 다섯 개에 200건씩 넣고, 한 source는 담당 릴레이를 띄우지 않았습니다.

:::note[측정 환경]
Linux 4코어, PostgreSQL 16.16, 로컬 NATS JetStream, Python 3.13. 릴레이마다 프로세스 하나이고 배치 크기는 10건입니다. 3회 실행했고 발행 호출은 중앙값입니다. 운영 환경의 측정값이 아니라 이전 코드를 로컬에서 재현한 값입니다.
:::

| 단계 | 릴레이 | 발행 호출 | 미발행 |
|---|---:|---:|---:|
| 모두가 전체 행을 조회 | 4 | 3,320 | 0 |
| 자기 source만 | 4 | 800 | 200 |
| 자기 source만, 복제본 2개씩 | 8 | 1,400 | 200 |
| 임대 추가, 자기 source만, 복제본 2개씩 | 8 | 800 | 200 |
| 전체 릴레이 2개 추가 | 10 | 1,000 | 0 |

임대가 없는 두 구성의 발행 호출은 실행마다 달랐습니다. 첫 줄은 3,180~3,510회, 셋째 줄은 1,240~1,520회입니다. 임대를 넣은 뒤에는 세 번 모두 같은 값이 나왔습니다.

셋째 줄을 보면 source로 나누는 것은 동시성 제어가 아니었습니다. 복제본이 하나일 때만 중복이 없는 것처럼 보였습니다. 넷째 줄은 임대만으로는 주인 없는 행이 해결되지 않는다는 점을 보여 줍니다. 중복과 미발행은 원인이 달라 따로 고쳐야 했습니다.

### 발행한 뒤 종료된 릴레이

발행은 했는데 `sent_at`을 기록하기 전에 릴레이가 종료되는 경우도 확인했습니다. 시험 시간을 줄이려고 임대만 3초로 바꿨습니다.

```text
발행 뒤 종료         남은 행 10   스트림 메시지 10
임대가 남아 있을 때   발행 0건      남은 행 10   스트림 메시지 10
임대가 끝난 뒤       발행 10건     남은 행 0    스트림 메시지 10
```

다른 릴레이가 10건을 다시 발행했지만 스트림의 메시지는 늘지 않았습니다. 재발행할 때 같은 `event_id`를 `Nats-Msg-Id` 헤더로 보내기 때문에, JetStream이 중복 제거 창(이 프로젝트에서는 24시간) 안의 같은 ID를 저장하지 않습니다.

## 이름이 바뀐 워커에서 다시 확인한 효과

팀 프로젝트가 끝난 뒤 개인 저장소에서 워커를 합치면서 같은 문제를 다시 확인했습니다. `plan-worker`와 `analyze-worker`를 `rca-worker`로 합치면, 이전 이름으로 저장된 미발행 행은 합친 워커의 내장 릴레이가 읽지 않습니다.

이번에는 바꾸기 전에 시험으로 남겼습니다. 실제 PostgreSQL과 NATS에 붙여 세 가지를 검사합니다.

- 합친 워커만 있으면 이전 source의 행은 미발행으로 남습니다.
- 전용 릴레이가 함께 있으면 이전 source의 행도 발행됩니다.
- 전용 릴레이의 source를 하나로 제한하면 다시 미발행으로 남습니다.

세 시험 모두 지금도 통과합니다. 합친 워커를 배포하려면 전용 릴레이가 필요하다는 조건을 문서가 아니라 시험이 지키게 되었습니다.

## 남은 한계

- 전달은 여전히 "적어도 한 번"입니다. 발행이 임대 시간보다 오래 걸리거나 릴레이가 중간에 종료되면 같은 이벤트를 다시 보내므로, 브로커의 중복 제거와 소비자의 처리 기록이 함께 필요합니다.
- `sent_at`을 기록할 때 자신의 `lease_id`가 아직 유효한지는 확인하지 않습니다. 이미 발행된 행을 표시하는 것이라 이벤트를 잃지는 않지만, 임대가 끝난 릴레이와 새 릴레이를 구분하지 못합니다.
- 수정 당시 운영 DB에 주인 없는 행이 몇 건 있었는지는 남아 있지 않습니다. 배포 뒤 기록에는 전용 릴레이가 여러 source의 이벤트를 발행했고 미발행이 0건이었다고만 적혀 있습니다.

## 마치며

중복 발행을 막으려고 정한 담당은, 담당이 사라졌을 때의 규칙이 없어서 미발행을 만들었습니다. 행마다 먼저 임대한 쪽이 보내게 하고 모든 행을 볼 수 있는 릴레이를 하나 이상 두자, 워커의 수와 이름이 바뀌어도 두 문제가 함께 풀렸습니다.

이후 작업을 여러 프로세스에 나눌 때는 담당자가 둘일 때와 하나도 없을 때를 먼저 적고 시험합니다. Opsia에서 저는 팀장으로 전체 구조와 이벤트 처리를 맡았고, 이 글의 outbox와 릴레이는 제가 구현했습니다.

## 참고

- [PostgreSQL 16 문서, SELECT의 SKIP LOCKED](https://www.postgresql.org/docs/16/sql-select.html)
- [NATS 문서, JetStream 스트림과 중복 제거 창](https://docs.nats.io/nats-concepts/jetstream/streams)
