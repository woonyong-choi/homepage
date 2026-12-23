---
id: duplicate-incidents-from-stale-warnings
slug: duplicate-incidents-from-stale-warnings
type: blog
title: "수집 100건에서 장애 이벤트 95건이 나온 이유"
description: "Kubernetes 증거를 100번 수집하는 동안 장애 이벤트가 95건 만들어졌습니다. 정상 표본, '할 일 없음' 이벤트, 이미 해결된 Warning이 장애 수를 부풀린 과정을 단계별 코드로 재현했습니다."
tags: [Kubernetes, 이벤트 처리, 장애 진단]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/stale-warning-cover.png"
  alt: "정상 클러스터를 100번 수집했을 때 화면의 열린 장애가 수정 단계마다 100건, 100건, 1건, 0건으로 바뀐 막대 그래프"
---

## 들어가며

Opsia는 Kubernetes 클러스터의 증거를 주기적으로 모아 장애를 찾고 원인과 수정안을 제안하는 5인 팀 프로젝트입니다. 클러스터에 둔 에이전트가 Pod 상태, 이벤트, 로그, 지표를 묶어 보내면, 워커들이 이를 차례로 분석합니다.

2026년 7월 7일, 화면의 장애 수가 실제 장애가 아니라 수집 횟수를 따라 늘고 있었습니다. 낮에 판정과 화면을 고친 뒤 저녁에 다시 세어도, 최근 수집 100건에서 장애 이벤트가 95건 만들어지고 있었습니다.

이 글에서는 장애 수를 부풀린 원인을 하나씩 분리하고, 같은 날의 수정 커밋마다 결과가 어떻게 달라지는지 재현한 과정을 정리했습니다. 정상 클러스터를 100번 수집하는 조건에서 화면의 열린 장애는 100건에서 0건으로, 이미 해결된 Warning을 장애로 판정한 횟수는 100회에서 20회로 줄었습니다.

## 수집 한 번이 만드는 이벤트

수집 한 번은 아래 순서로 이벤트를 만듭니다.

1. 게이트웨이가 증거를 받아 `cluster.evidence.received`를 발행합니다.
2. `evidence-worker`가 증거를 정리해 `evidence.built`를 발행합니다.
3. `incident-worker`가 장애 여부를 판정해 `incident.detected`를 발행하고, 장애라면 근거를 묶은 `evidence.bundle.built`를 이어서 발행합니다.
4. `dashboard-worker`가 이 흐름을 `rca_timeline` 테이블에 기록하고, 화면은 이 테이블에서 열린 장애를 셉니다.

수집마다 새 `correlation_id`가 생기고, 장애의 `incident_id`도 이 값을 그대로 사용했습니다. `rca_timeline` 역시 `correlation_id`마다 한 행입니다. 같은 Pod의 같은 문제라도 다음 수집에서 다시 보이면 다른 장애가 됩니다.

## 원인 1. 데이터가 있으면 장애로 보던 판정

`incident-worker`의 첫 판정 함수는 다음과 같았습니다.

```python filename=src/services/ai/agent/pipeline/incident.py
def has_signal(self, evidence: Evidence) -> bool:
    return bool(evidence.logs or evidence.kubernetes.get("pods") or evidence.metrics)
```

로그, Pod, 지표 중 하나라도 있으면 장애 신호로 봅니다. 증거가 비어 있지 않은지 확인하는 조건이 장애 판정으로 쓰인 셈이고, 정상 클러스터에도 Pod와 지표는 항상 있습니다. 결국 모든 수집이 장애가 됩니다.

7월 7일 14시 47분 커밋에서 이 조건을 바꿨습니다. Pod 상태나 이벤트에서 증상을 실제로 찾았거나, 경보 도구가 보낸 알림이 켜져 있을 때만 장애로 판정합니다. 같은 커밋에서 화면의 장애 수도 행이 아니라 클러스터, 네임스페이스, 리소스, 증상을 묶은 키로 세도록 바꿨습니다.

## 원인 2. "할 일 없음"을 알리는 이벤트

판정을 고친 뒤에도 후속 조치 요청인 `rca.followup.required`가 분당 10~19건씩 계속 생겼습니다. 배포 전에 센 `rca_timeline`은 11,965행이었고, 그중 10,590행의 마지막 상태가 이 후속 조치 요청이었습니다.

원인은 장애가 아닐 때의 경로에 있었습니다. `incident-worker`는 판정 결과와 관계없이 항상 이벤트 두 개를 발행했습니다.

```python filename=src/services/ai/incident-worker/app.py
bodies = pipeline.build_bodies(evt.evidence, ctx.correlation_id)
yield bodies.detected_body
yield bodies.next_body
```

장애라면 `next_body`는 근거 묶음입니다. 장애가 아니면 `RcaActionRequiredBody`에 `no_incident_action_required`라는 이유를 담아 보냈습니다. 조치할 것이 없다는 뜻이지만 이벤트 이름은 `rca.action_required`이고, 이를 받은 `rca-feedback-worker`는 내용을 구분하지 않고 `rca.followup.required`로 바꿨습니다.

![정상 클러스터를 100번 수집하면 장애가 아니라는 판정이 후속 조치 요청 100건으로 바뀌고 화면에 열린 장애 100건으로 나타나는 흐름](../assets/incident-flow-per-window.png)

이 이벤트에는 장애 정보가 없어서, 조금 전에 만든 묶음 키도 소용이 없었습니다. 키를 만들 리소스와 증상이 없으면 수집마다 다른 `incident_id`를 대신 쓰기 때문입니다. 정상 표본 100건이 다시 서로 다른 장애 100건이 됩니다.

수정은 장애가 아니면 다음 이벤트를 만들지 않는 것입니다.

```python filename=src/services/ai/incident-worker/app.py
yield bodies.detected_body
if not bodies.detected_body.detected:
    return
yield bodies.next_body
```

### 이름과 내용이 다른 이벤트

위 코드에는 문제가 하나 더 남아 있습니다. `incident.detected`는 장애를 찾지 못했을 때도 발행되고, 본문의 `detected`만 `false`입니다. 기록을 남기려는 의도였지만, 화면은 이벤트 이름만 보고 장애로 저장했습니다.

20분 뒤 커밋에서 `detected`가 `true`가 아닌 `incident.detected`는 `rca_timeline`에 저장하지 않고, 이미 쌓인 행도 조회에서 뺐습니다.

화면은 이렇게 정리됐지만 이벤트는 계속 만들어졌습니다. 저녁 8시 25분에 센 95건이 바로 `incident.detected`라는 이름의 이벤트 수이고, 코드대로라면 모든 수집이 이 이벤트를 하나씩 만듭니다. 95건 중 몇 건이 `detected=true`였는지, 나머지 5건이 왜 빠졌는지는 기록에 없습니다. 이 숫자로 확실히 말할 수 있는 것은 "장애 이벤트의 수가 수집 횟수를 따라간다"까지입니다.

## 원인 3. 해결된 뒤에도 남는 Warning

판정이 증상을 보도록 바뀌자, 이번에는 증상 자체가 오래된 것일 수 있었습니다. Kubernetes의 Event는 문제가 해결되어도 바로 사라지지 않습니다. API 서버의 보관 시간(`--event-ttl`) 기본값은 1시간입니다. Pod가 정상으로 돌아온 뒤에도 그동안의 모든 수집에 같은 Warning이 들어 있고, 수집마다 새 `incident_id`를 받습니다.

메시지 중복 방지로는 이 문제를 막지 못합니다. 소비자는 `event_id`로 같은 메시지를 구분하는데, 이 경우는 같은 내용을 담은 새 메시지입니다. 전달이 같은지와 장애가 같은지는 다른 키로 판단해야 합니다.

7월 7일 20시 27분 커밋에서는 판정에 시간 조건을 넣었습니다.

```python filename=src/services/ai/agent/pipeline/symptom.py
EVENT_SIGNAL_MAX_AGE = timedelta(minutes=10)

def event_is_current_warning(event: JsonObject, collected_at: datetime | None) -> bool:
    """Kubernetes Event 객체는 해결 뒤에도 남으므로 오래된 Warning은 신호에서 제외한다."""
    if str(event.get("type") or "") not in {"", "Warning"}:
        return False
    if collected_at is None:
        return True
    last_seen = parse_event_time(event.get("last_timestamp") or event.get("first_timestamp"))
    if last_seen is None:
        return True
    return collected_at - last_seen <= EVENT_SIGNAL_MAX_AGE
```

비교 기준은 서버의 현재 시각이 아니라 증거를 수집한 시각입니다. 처리가 밀려 늦게 분석해도 같은 증거는 같은 판정을 받습니다. 시각이 없거나 읽을 수 없으면 장애 신호로 남겨, 정보가 부족할 때 장애를 놓치지 않는 쪽을 택했습니다. 원본 Event를 지우지는 않으므로 나중에 원인을 볼 때는 그대로 쓸 수 있습니다.

## 같은 날 막힌 큰 메시지

장애 수와 별개로, 장애로 판정된 뒤의 흐름도 막히고 있었습니다. `incident-worker` 로그에 `MaxPayloadError`가 반복됐습니다. NATS 서버는 메시지 크기를 기본 1MiB로 제한하는데, `evidence.bundle.built`는 원본 증거를 본문에 한 번, 근거 묶음 안에 한 번 더 싣고 있었습니다.

수정 전후 코드에 크기가 다른 합성 증거를 넣어 직렬화 크기와 발행 결과를 비교했습니다.

| 원본 증거 | 수정 전 `evidence.bundle.built` | 수정 후 |
|---:|---:|---:|
| 131KiB | 264KiB, 발행 | 35KiB, 발행 |
| 574KiB | 1,150KiB, `MaxPayloadError` | 35KiB, 발행 |
| 861KiB | 1,724KiB, `MaxPayloadError` | 35KiB, 발행 |

게이트웨이는 증거를 1MiB까지 받았으므로, 입구를 통과한 증거가 두 단계 뒤에서 크기 제한에 걸릴 수 있었습니다. 수정 후에는 이벤트에 저장 위치(`object_ref`)와 식별자만 싣고, 근거 묶음에는 관련 Pod 16개, 이벤트 24개, 로그 항목 8개처럼 상한을 둔 값만 담습니다. 원본은 데이터베이스에 남습니다. 이런 큰 메시지가 게이트웨이의 메모리까지 채운 과정은 [게이트웨이 재시작을 다룬 글](/blog/gateway-oom-fetch-batch/)에 정리했습니다.

## 수정 단계별 재현

네 워커의 코드를 커밋마다 꺼내, 30초 간격으로 100번 수집한 50분 분량의 증거를 통과시켰습니다. 증거에는 정상 Pod 하나만 있습니다. "해결된 Warning"은 첫 수집 30초 전에 마지막으로 발생한 `BackOff` 이벤트가 목록에 계속 남아 있는 경우입니다.

:::note[재현 조건]
PostgreSQL 16.16과 Python 3.13에서 실행했습니다. 브로커 대신 `outbox` 행을 순서대로 처리기에 넘겼고, 뒤쪽의 원인 분석 워커는 띄우지 않았습니다. 운영 데이터가 아니라 합성 증거입니다.
:::

정상 클러스터에서는 원인 1과 2의 수정이 차례로 드러납니다.

| 커밋 시각 | 바꾼 것 | `detected=true` | 후속 조치 요청 | 열린 장애 |
|---|---|---:|---:|---:|
| 14:47 이전 | | 100 | 0 | 100 |
| 14:47 | 증상이 있을 때만 장애로 판정 | 0 | 100 | 100 |
| 15:05 | 장애가 아니면 후속 이벤트 중단 | 0 | 0 | 1 |
| 15:25 | `detected=false`를 화면에서 제외 | 0 | 0 | 0 |

14시 47분의 수정은 판정을 고쳤지만 화면의 숫자는 바꾸지 못했습니다. 그때까지 가려져 있던 "할 일 없음" 경로로 흐름이 옮겨 갔기 때문입니다. 15시 5분에 남은 1건은 리소스 이름이 `unknown`인 장애 하나로, `detected=false` 표본들이 같은 키로 묶인 것입니다.

해결된 Warning에서는 원인 3의 수정이 드러납니다. 20시 27분 이전에는 100회 모두 장애로 판정했고, 이후에는 10분 안에 수집한 20회만 장애로 판정했습니다.

![해결된 Warning이 목록에 남은 50분 동안 수정 전에는 수집 100회가 모두 장애로 판정되고, 10분 기준을 넣은 뒤에는 처음 20회만 판정된 시간선](../assets/stale-warning-window.png)

10분 안의 20회는 여전히 이벤트로는 20건입니다. 화면은 같은 리소스와 증상을 하나로 묶어 1건으로 보여 주지만, 뒤의 분석은 20번 시작됩니다. 시간 조건은 오래된 신호를 버릴 뿐, 남은 신호가 같은 장애인지는 판단하지 않습니다.

## 같은 장애를 한 번만 여는 키

이 문제는 일주일 뒤인 7월 15일 커밋에서 다뤘습니다. 장애 이벤트를 만들기 전에 신호를 식별하는 키를 테이블에 먼저 저장하고, 저장에 성공한 워커만 이벤트를 발행합니다.

```python filename=src/domains/rca/repository.py
statement = (
    pg_insert(table)
    .values(
        workspace_id=workspace_id,
        cluster_id=cluster_id,
        signal_key=signal_key,
        first_correlation_id=correlation_id,
        payload=payload,
    )
    .on_conflict_do_nothing(constraint="uq_incident_signal_claim_identity")
    .returning(table.c.id)
)
```

키는 신호의 종류에 따라 다르게 만듭니다. 컨테이너가 종료된 경우에는 Pod UID, 컨테이너 이름, 재시작 횟수, 종료 시각을 사용합니다. 같은 종료 기록은 몇 번을 수집해도 같은 키가 되고, 다시 죽으면 재시작 횟수가 달라져 새 장애가 됩니다. 외부 경보는 경보의 지문과 시작 시각으로 구분합니다.

이때부터 장애가 아닌 수집은 `incident.detected`를 만들지 않습니다. 팀 종료 시점의 코드로 같은 시험을 하면 정상 클러스터의 `incident.detected`는 100건에서 0건이 됩니다.

## 남은 한계

- Warning 이벤트만 있고 컨테이너의 종료 기록이 없으면 위 키를 만들 근거가 부족해 수집마다 다른 키를 씁니다. 팀 종료 시점의 코드로 해결된 Warning을 시험하면 10분 안의 `incident.detected`가 여전히 20건입니다.
- 10분은 측정해서 고른 값이 아니라 당시 정한 기준입니다. 짧으면 늦게 도착한 신호를 놓치고, 길면 해결된 문제를 더 오래 장애로 봅니다.
- 운영에서 수정 전후 같은 조건으로 장애 수를 비교한 기록은 없습니다. 위 표는 로컬에서 재현한 결과입니다.

## 마치며

수집 100건에 장애 이벤트 95건이 생긴 것은 수집, 판정, 표시가 모두 "이벤트가 하나 왔으니 장애도 하나"라고 해석했기 때문입니다. 정상 표본에는 이벤트를 만들지 않고, 오래된 신호는 시간으로 거르고, 같은 장애는 전달 ID와 다른 키로 묶어야 했습니다.

이 일 뒤로 이벤트를 세어 상태를 판단하기 전에, 아무 일도 없는 입력을 넣었을 때 그 이벤트가 몇 건 생기는지부터 확인합니다. 정상 입력 100건에서 0이 나오지 않는 숫자는 장애 수로 쓸 수 없습니다. Opsia에서 저는 팀장으로 전체 구조와 이벤트 처리를 맡았고, 이 글의 수정은 제가 구현했습니다.

## 참고

- [kube-apiserver 매뉴얼, `--event-ttl` 기본값](https://manpages.debian.org/unstable/kubernetes-master/kube-apiserver.1.en.html)
