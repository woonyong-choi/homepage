---
id: attempt-counter-and-double-approval
slug: attempt-counter-and-double-approval
type: blog
title: "실패 횟수가 늘 1이던 이유와 두 번 승인되던 배포"
description: "실패할 때마다 되돌아가던 시도 횟수와, 두 번 누르면 배포 명령도 두 개 생기던 승인을 고쳤습니다. 두 문제 모두 트랜잭션에 무엇을 넣고 뺄지의 문제였습니다."
tags: [PostgreSQL, 트랜잭션, Python]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/attempt-counter-cover.png"
  alt: "항상 실패하는 이벤트가 수정 전에는 25초 동안 시도 횟수 1로 13번 실행되고, 수정 후에는 세 번째 시도에서 격리되는 시간선"
---

## 들어가며

Opsia는 Kubernetes 장애의 원인을 찾고 GitOps 수정안을 사람의 승인을 거쳐 배포하는 5인 팀 프로젝트입니다. 워커는 NATS JetStream으로 이벤트를 받아 처리하고, 업무 데이터와 처리 기록을 PostgreSQL에 저장합니다.

개발 초기에 트랜잭션과 관련된 문제를 두 가지 만났습니다. 하나는 세 번 실패하면 격리하도록 만든 이벤트가 끝없이 재시도되는 문제였고, 다른 하나는 배포 승인이 두 번 통과하는 문제였습니다.

이 글에서는 두 문제의 원인이 된 트랜잭션 경계를 찾아 고친 과정을 정리했습니다. 당시 코드를 다시 실행하면 항상 실패하는 이벤트는 25초에 13번 실행되던 것이 3번 만에 격리되고, 두 번 누른 승인은 배포 명령 두 개에서 하나로 줄어듭니다. 두 번째 문제는 고치는 과정에서 서버 전체가 5초 멈추는 문제가 새로 생겨, 그 원인도 함께 다룹니다.

## 문제 1. 세 번을 채우지 못하는 시도 횟수

워커는 이벤트를 처리할 때마다 `event_processing` 테이블의 `attempts`를 하나 올립니다. 처리에 실패하면 이 값을 보고 재시도할지, 더 처리하지 않고 dead letter로 옮길지 정합니다. 상한은 3회입니다.

항상 실패하는 핸들러를 당시 코드에 연결해 25초 동안 실행한 결과입니다. 실제 PostgreSQL과 NATS를 사용했습니다.

```text
핸들러 실행 13회
fail()이 받은 attempts  [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
event_processing        (행 없음)
event_dead_letters      (행 없음)
```

2초마다 다시 실행되는데 시도 횟수는 매번 1입니다. 처리 기록 테이블에는 행조차 없습니다. 재배달 횟수의 상한도 브로커에 설정하지 않은 때라, 이 이벤트는 멈출 조건이 없었습니다.

### 원인. 횟수까지 되돌리는 롤백

처리 과정은 트랜잭션 하나로 묶여 있었습니다.

```python filename=src/packages/runtime/worker.py
attempts = 0
try:
    # 업무쓰기 + outbox 적재 + ledger 완료를 한 트랜잭션으로(원자성).
    with self.store.unit_of_work() as conn:
        processing = self.ledger.begin(evt)  # 처리대장에 "처리 시작" 기록/조회
        # ...
        attempts = processing.attempts  # 지금까지 시도 횟수
        # ...
        outbox_events = await asyncio.wait_for(
            self.handler(evt), timeout=self.retry_policy.handler_timeout_seconds
        )
        self.store.stage_events(conn, outbox_events)
        self.ledger.finish(evt)
    await message.ack()
except Exception as exc:
    await self.fail(message, evt, exc, attempts)  # 실패 → 재시도 or DLQ 판단
```

업무 데이터와 다음 이벤트, 완료 기록을 한 트랜잭션에 넣은 것은 맞는 선택입니다. 핸들러가 중간에 실패하면 일부만 저장되는 일이 없습니다.

문제는 `ledger.begin()`이 올린 횟수도 같은 트랜잭션에 있다는 점입니다. 핸들러가 예외를 던지면 업무 데이터와 함께 횟수도 되돌아갑니다. 처음 처리하는 이벤트라면 방금 추가한 행 자체가 사라지고, 뒤이어 `fail()`이 상태를 갱신하려 해도 갱신할 행이 없습니다. 다음 배달에서는 다시 새 행을 만들고 1부터 셉니다.

### 해결. 횟수를 먼저 커밋하기

시도 횟수는 성공했을 때만 남아야 하는 업무 데이터가 아니라, 실패했을 때 더 필요한 기록입니다. 6월 30일에 처리 시작 기록을 별도 트랜잭션으로 떼어 먼저 커밋했습니다.

```python filename=src/packages/runtime/worker.py
# 1) claim 을 별도 트랜잭션으로 먼저 커밋.
with self.store.unit_of_work():
    processing = self.ledger.begin(evt)
if processing.status != EventProcessingStatus.PROCESSING:
    await message.ack()
    return
attempts = processing.attempts  # 지금까지 시도 횟수(커밋되어 누적)
# 2) 업무쓰기 + outbox 적재 + ledger 완료를 한 트랜잭션으로(원자성).
try:
    with self.store.unit_of_work() as conn:
        # ...
```

![수정 전에는 시도 횟수와 핸들러가 한 트랜잭션이라 실패하면 함께 취소되고, 수정 후에는 횟수를 먼저 커밋해 실패해도 남는 구조](../assets/attempt-transaction-boundary.png)

같은 시험에서 핸들러는 0.7초, 2.7초, 4.8초에 세 번 실행되고 멈췄습니다. `fail()`은 1, 2, 3을 차례로 받았고, 이벤트는 `event_dead_letters`로 옮겨졌습니다.

### 먼저 커밋한 기록이 만든 새 상태

트랜잭션을 나누면 "처리를 시작했지만 끝나지 않은" 상태가 다른 워커에게도 보입니다. 처음에는 이 상태를 구분하지 않아서, 처리가 끝나기 전에 같은 이벤트가 다시 배달되면 핸들러가 두 번 실행됐습니다.

7월 4일에는 처리 권한을 얻는 문장에 조건을 넣었습니다. 처리 중인 기록이 90초 안에 갱신된 것이면 권한을 주지 않고, 90초가 지났으면 이전 워커가 멈춘 것으로 보고 넘겨줍니다. 권한을 얻지 못한 배달은 확인(ack)하지 않고 잠시 뒤 다시 받습니다. 1초 걸리는 핸들러에 같은 이벤트를 0.3초 간격으로 두 번 넣으면, 수정 전에는 핸들러가 2회, 수정 후에는 1회 실행됩니다.

## 문제 2. 두 번 통과하는 배포 승인

두 번째 문제는 사람이 누르는 승인 버튼에 있었습니다. 승인 API는 승인 기록이 열려 있는지 확인한 뒤 `approval.granted` 이벤트를 발행했습니다.

```python filename=src/domains/gitops/router.py
record = approval_record_or_404(db, approval_id, workspace_id)
ensure_approval_is_open(record)
# ... 권한 확인, 배포 명령 구성
accepted = await events.accept_body(
    ApprovalGrantedBody(
        approval_id=approval_id,
        # ...
    ),
    # ...
)
```

API는 상태를 읽기만 하고 바꾸지 않습니다. 승인 기록을 `granted`로 바꾸는 일은 이벤트를 받은 `workflow-controller`가 나중에 합니다. 그래서 문제가 되는 구간은 두 요청이 겹치는 짧은 순간이 아니라, 첫 승인 이벤트가 처리될 때까지 전부입니다. 당시 코드로 확인하면 첫 번째 응답을 받은 뒤 순서대로 한 번 더 눌러도 두 요청 모두 200을 받습니다.

### 중복 방지 키가 막지 못한 이유

배포 명령에는 이미 중복을 막는 키가 있었습니다. 명령의 내용을 해시해 `command_id`로 쓰고, 같은 ID는 한 번만 저장합니다.

```python filename=src/domains/command/handler.py
def idempotency_key(command: CommandRequestedBody, correlation_id: str) -> str:
    payload = {
        "correlation_id": correlation_id,
        "workflow_run_id": command.workflow_run_id,
        "action": command.action,
        "diff": command.diff.to_body(),
        # ... 대상 식별자
    }
```

키에 `correlation_id`가 들어 있는 것이 문제였습니다. 이 값은 요청마다 새로 만들어지므로, 같은 승인을 두 번 누르면 배포 내용이 모두 같아도 서로 다른 명령이 됩니다. 메시지의 `event_id`도 요청마다 다르므로 소비자의 중복 방지도 통과합니다.

실제 승인 라우트와 `workflow-controller`, `command-worker`를 PostgreSQL에 연결해 같은 승인을 두 번 눌렀습니다. 권한 조회만 항상 허용하도록 바꿨습니다.

| | 첫 번째 요청 | 두 번째 요청 | `approval.granted` | 배포 명령 |
|---|---:|---:|---:|---:|
| 수정 전 | 200 | 200 | 2 | 2 |
| 수정 후 | 200 | 409 | 1 | 1 |

### 해결. 확인과 변경을 UPDATE 하나로

확인하고 나서 바꾸는 두 단계를, 조건에 맞을 때만 바꾸는 문장 하나로 합쳤습니다.

```python filename=src/domains/gitops/repository.py
statement = (
    table.update()
    .where(
        table.c.approval_id == approval_id,
        table.c.workspace_id == workspace_id,
        table.c.status.in_(OPEN_APPROVAL_STATUSES),
    )
    .values(
        status=status,
        decided_by=decided_by,
        # ...
    )
    .returning(table.c.approval_id)
)
with self.connection() as conn:
    row = conn.execute(statement).first()
return row is not None
```

PostgreSQL의 기본 격리 수준(Read Committed)에서 두 `UPDATE`가 같은 행을 바꾸려 하면, 나중 문장은 먼저 온 트랜잭션이 끝날 때까지 기다린 다음 바뀐 행에 `WHERE` 조건을 다시 적용합니다. 상태가 이미 `granted`이므로 바꾼 행은 0개이고, API는 이 결과를 보고 409를 돌려줍니다. 이벤트는 행을 바꾼 요청만 발행합니다.

프로세스 8개가 열린 승인 200건을 동시에 해결하도록 실행하면, 프로세스마다 성공한 수는 달라도 승인마다 성공은 정확히 한 번이었습니다.

## 승인과 이벤트를 한 트랜잭션으로 묶기

이 수정에는 빈틈이 하나 있었습니다. 승인 상태를 바꾸는 트랜잭션과 이벤트를 저장하는 트랜잭션이 따로였습니다. 상태만 바뀌고 이벤트 저장이 실패하면, 승인은 끝났는데 배포는 시작되지 않습니다. 다시 눌러도 이미 해결된 승인이므로 409입니다.

이벤트 저장을 한 번 실패시키고 다시 누르는 시험으로 확인했습니다.

| | 실패 직후 승인 상태 | 다시 누른 결과 |
|---|---|---|
| 조건부 `UPDATE`만 적용 | `granted` | 409, 이벤트 없음 |
| 이벤트 저장까지 한 트랜잭션 | `requested` | 200 |

같은 날 오후 두 쓰기를 한 트랜잭션으로 묶었습니다. 첫 번째 문제에서는 실패해도 남아야 하는 기록을 트랜잭션에서 뺐고, 여기서는 함께 성공해야 하는 기록을 안으로 넣었습니다.

### 묶은 뒤 생긴 5초 대기

이번에 두 요청을 다시 동시에 보내 보니 새로운 문제가 있었습니다. 두 번째 요청이 409 대신 `LockNotAvailable` 오류로 끝났고, 응답까지 5.04초가 걸렸습니다. 그동안 같은 프로세스의 이벤트 루프도 5.04초 멈춰 있었습니다. 승인과 관계없는 요청도 함께 기다린다는 뜻입니다. 아래는 해당 부분을 줄인 코드입니다.

```python filename=src/domains/gitops/router.py
with unit_of_work_or_null(db):
    resolve_approval_or_409(...)              # 동기 UPDATE, 행 잠금 획득
    accepted = await events.accept_body(...)  # 다른 스레드에서 outbox 저장
```

원인은 트랜잭션 안의 `await`입니다. 순서는 다음과 같습니다.

1. 요청 A가 `UPDATE`로 행 잠금을 얻고, 이벤트 저장을 다른 스레드에 맡긴 뒤 `await`에서 이벤트 루프를 양보합니다.
2. 이벤트 루프가 요청 B를 실행합니다. B의 `UPDATE`는 동기 호출이고, A가 가진 행 잠금을 기다립니다.
3. B가 이벤트 루프를 붙잡고 있어 A는 `await`에서 돌아와 커밋할 수 없습니다.
4. 5초로 설정한 `lock_timeout`이 B를 끝내야 A가 다시 진행합니다.

![요청 A가 잠금을 가진 채 await에서 양보하고 요청 B의 동기 UPDATE가 이벤트 루프를 붙잡아, lock_timeout까지 5.04초 동안 A가 커밋하지 못하는 순서](../assets/approval-event-loop-wait.png)

데이터베이스가 보기에는 A의 트랜잭션이 잠시 쉬고 있을 뿐이라 교착 상태로 감지되지 않습니다. A와 B를 서로 기다리게 만든 것이 데이터베이스 잠금과 이벤트 루프, 두 가지이기 때문입니다.

### 트랜잭션 안에서 양보하지 않기

이 구조는 두 번에 걸쳐 바뀌었습니다. 7월 8일에는 잠금 오류가 나면 처음부터 다시 시도하게 해 두 번째 요청도 409를 받게 되었지만, 5초 대기는 그대로였습니다. 7월 16일에는 이미 열린 트랜잭션이 있으면 이벤트 저장을 다른 스레드로 넘기지 않고 같은 스레드에서 바로 실행하도록 바꿨습니다. `UPDATE`와 커밋 사이에 이벤트 루프를 양보하는 지점이 없어졌습니다.

| 커밋 | 두 번째 요청 | 응답까지 | 이벤트 루프 최대 정지 |
|---|---|---:|---:|
| 7월 4일, 한 트랜잭션으로 묶음 | `LockNotAvailable` | 5.04초 | 5.04초 |
| 7월 16일 직전, 재시도 추가됨 | 409 | 5.08초 | 5.04초 |
| 7월 16일, 같은 스레드에서 실행 | 409 | 0.05초 이하 | 0.05초 이하 |

네 번 실행했고 앞의 두 줄은 중앙값입니다. 7월 16일 커밋의 제목은 트랜잭션과 스레드를 고정한다는 내용이고, 승인 대기를 고치려 했다는 기록은 없습니다. 이 대기는 이전 코드를 다시 실행하면서 확인한 것입니다.

:::note[재현 환경]
Linux 4코어, PostgreSQL 16.16, 로컬 NATS JetStream, Python 3.13. 각 커밋의 워커, 라우트, 저장소 코드를 그대로 불러 실행했습니다. 운영 환경의 측정값이 아닙니다.
:::

## 남은 한계

- 업무 트랜잭션을 되돌려도 핸들러가 외부에 이미 보낸 요청은 되돌아가지 않습니다. 재시도해도 안전하려면 외부 호출에도 같은 요청임을 알 수 있는 키가 필요합니다.
- 처리 중인 기록의 90초 기준은 핸들러의 시간 제한 30초보다 길게 잡은 값입니다. 워커가 처리 도중 종료되면 이 시간이 지난 뒤에야 다른 워커가 이어받습니다.
- 5초 대기는 두 요청이 같은 프로세스에 들어왔을 때 생깁니다. 마지막 수정 뒤에도 데이터베이스 호출은 동기 방식이라, 다른 프로세스가 같은 행을 오래 잠그면 이벤트 루프가 기다릴 수 있습니다.

## 마치며

실패 횟수가 늘 1이던 것은 실패를 세는 기록이 실패와 함께 취소됐기 때문이고, 승인이 두 번 통과한 것은 확인과 변경이 떨어져 있었기 때문입니다. 앞의 기록은 업무 트랜잭션보다 먼저 커밋하고, 뒤의 확인은 조건부 `UPDATE`로 합쳤습니다.

이후 트랜잭션을 만들 때는 안에 넣을 쓰기마다 "이 작업이 실패하면 이 기록도 없어져야 하는가"를 먼저 정하고, 비동기 코드라면 커밋 전에 `await`가 있는지도 함께 봅니다. Opsia에서 저는 팀장으로 전체 구조와 이벤트 처리를 맡았고, 이 글의 수정은 제가 구현했습니다.

## 참고

- [PostgreSQL 16 문서, Read Committed 격리 수준](https://www.postgresql.org/docs/16/transaction-iso.html)
