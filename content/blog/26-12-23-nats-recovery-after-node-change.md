---
id: nats-recovery-after-node-change
slug: nats-recovery-after-node-change
type: blog
title: "노드를 바꾼 뒤 NATS JetStream이 복구되지 않은 이유"
description: "노드를 교체하며 재시작한 NATS가 저장된 스트림을 열지 못하고 503을 반환했습니다. 빈 공간이 절반 넘게 남은 볼륨에서도 복구가 거절되는 조건을 재현하고, Pod 수 한도와 볼륨의 가용 영역까지 정리했습니다."
tags: [Kubernetes, NATS, 장애 진단]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/nats-recovery-cover.png"
  alt: "1GiB 볼륨에 메시지가 약 225MiB 이상 쌓이면 재시작할 때 계산한 저장 한도가 스트림 예약 크기 512MiB보다 작아져 복구에 실패하는 그래프"
---

## 들어가며

Opsia는 Kubernetes 장애의 증거를 모아 원인을 추정하는 도구입니다. 크래프톤 정글에서 다섯 명이 함께 만들었고, 저는 팀장으로 전체 구조와 이벤트 처리, 배포를 맡았습니다. AWS EKS 클러스터 세 개를 썼는데, 하나는 저희 서비스를 돌리는 관리 클러스터이고 둘은 장애를 관찰하는 대상 클러스터입니다.

7월 8일에 세 클러스터의 노드를 모두 바꿨습니다. 대상 클러스터는 노드를 두 대에서 한 대로 줄였고, 관리 클러스터는 다른 종류의 노드 두 대로 옮겼습니다. 새 노드는 모두 `Ready`였지만, 관리 클러스터에서 재시작한 NATS가 503을 반환하며 저장해 둔 메시지를 복구하지 못했습니다.

당시에는 NATS의 1Gi 볼륨에 여유가 부족하다고 판단하고 5Gi로 늘려 해결했습니다. 이 글에서는 같은 설정을 다시 재현해, 볼륨이 가득 차지 않았는데도 복구가 거절되는 이유를 확인했습니다. 1Gi 볼륨에서는 메시지가 225MiB만 쌓여도 재시작한 NATS가 스트림을 열지 못했습니다. 그 전에 만난 Pod 수 한도와 볼륨의 가용 영역 문제도 함께 다룹니다.

## 노드를 옮길 때 확인할 세 가지

노드 교체는 새 노드를 추가하고, 기존 노드의 Pod를 비우고, 기존 노드를 지우는 순서로 진행했습니다. Pod가 새 노드에서 다시 정상으로 동작하려면 세 가지가 차례로 맞아야 합니다.

1. 새 노드에 Pod가 들어갈 자리가 있어야 합니다.
2. Pod가 쓰던 볼륨을 새 노드에 붙일 수 있어야 합니다.
3. 프로세스가 볼륨에 남은 데이터로 다시 시작할 수 있어야 합니다.

노드가 `Ready`라는 것은 이 가운데 어느 것도 보장하지 않습니다. 이번 작업에서는 세 단계에서 모두 조건이 드러났고, 복구를 막은 것은 3번이었습니다.

## 자리: CPU보다 먼저 닿은 Pod 29개

대상 클러스터의 노드를 한 대로 줄이자 Pod가 모두 들어가지 않았습니다. 새 노드가 받을 수 있는 Pod가 29개였기 때문입니다.

EKS의 기본 네트워크 구성은 Pod마다 VPC의 IP 주소를 하나씩 줍니다. 그래서 노드에 띄울 수 있는 Pod 수는 CPU나 메모리가 아니라, 인스턴스에 붙일 수 있는 네트워크 인터페이스(ENI)와 주소의 수로 정해집니다.

```text
최대 Pod 수 = ENI 수 × (ENI당 IPv4 주소 수 - 1) + 2

t3.large, t3a.large   3 × (12 - 1) + 2 = 35
m5.large              3 × (10 - 1) + 2 = 29
```

이전 노드는 `t3.large`였고, 새 SPOT 노드 그룹에는 `t3.large`, `t3a.large`, `m5.large`를 후보로 넣었습니다. SPOT은 후보 가운데 그때 여유가 있는 종류를 받습니다. 세 종류 모두 CPU 2개에 메모리 8GiB지만 Pod 수의 상한은 다릅니다. 기록에 남은 29는 `m5.large`의 값과 같아서 두 클러스터 모두 `m5.large`를 받은 것으로 보입니다.

![Pod 29개 자리에 target 12개, sandbox 13개, 노드마다 뜨는 aws-node와 kube-proxy를 놓으면 CoreDNS와 metrics-server가 하나씩만 들어가는 계산](../assets/nats-recovery-pod-slots.png)

저희가 띄운 Pod가 25개였고, 노드마다 하나씩 뜨는 `aws-node`와 `kube-proxy`를 더하면 27개입니다. 남은 두 자리에 클러스터의 DNS와 지표 서버가 들어가야 합니다. 두 개씩 띄우던 구성으로는 자리가 모자라 각각 하나로 줄였습니다. 시스템 Pod의 전체 목록은 기록에 없어 기본 구성으로 계산한 값입니다.

모든 Pod가 `Running`이 된 대신, 노드 한 대가 사라지면 DNS까지 한꺼번에 멈추는 구성이 됐습니다. 문서에는 노드를 두 대로 되돌리는 명령을 함께 남겼지만, 실제로 노드가 중단됐을 때를 시험하지는 않았습니다.

## 볼륨: 가용 영역을 벗어나지 못하는 EBS

관리 클러스터에는 PostgreSQL, NATS, MinIO가 있고 각자 EBS 볼륨에 데이터를 저장합니다. EBS 볼륨은 만들어진 가용 영역(AZ)의 인스턴스에만 붙일 수 있습니다. 다른 영역에만 새 노드가 뜨면 노드가 정상이어도 이 Pod들은 시작하지 못합니다.

그래서 새 노드 그룹은 기존 볼륨이 있는 두 영역의 서브넷만 쓰도록 만들었습니다. PostgreSQL과 NATS의 볼륨이 한 영역에, MinIO의 볼륨이 다른 영역에 있었고, 세 볼륨 모두 새 노드에 다시 붙었습니다. 여기까지는 의도한 대로 진행됐습니다.

## 데이터: 503을 반환하는 NATS

볼륨이 붙고 NATS 프로세스도 떴지만 `/healthz`가 503을 반환했습니다. 매니페스트의 `readinessProbe`가 이 주소를 확인하므로 Pod는 준비 상태가 되지 못하고, 모든 이벤트가 지나가는 통로가 막힙니다.

NATS의 설정은 단순했습니다. 저장 폴더만 지정하고 JetStream을 켰을 뿐, 저장 한도는 적지 않았습니다.

```yaml filename=deploy/management/nats.yaml
containers:
  - name: nats
    image: nats:2.10-alpine
    args: ["-js", "-sd", "/data", "-m", "8222"]
    readinessProbe:
      httpGet:
        path: /healthz
        port: monitor
# ...
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

이벤트가 쌓이는 스트림에는 최대 크기를 정해 두었습니다. 처음에는 1GiB였다가 7월 5일에 512MiB로 줄인 값입니다. 볼륨과 같은 크기로 두면 파일시스템이 쓰는 공간만큼 넘칠 수 있다고 봤기 때문입니다.

```python filename=src/packages/contracts/event_bus/subjects.py
STREAM_MAX_AGE_SECONDS = 7 * 24 * 60 * 60  # 7일
STREAM_MAX_BYTES = 512 * 1024 * 1024  # 512 MiB; 1Gi PVC의 파일시스템 오버헤드 고려
```

볼륨의 절반만 쓰는 설정이니 공간이 부족할 이유가 없어 보입니다.

### 1Gi 볼륨에서 재시작하기

1GiB ext4 볼륨에 같은 옵션으로 NATS를 띄우고, 같은 스트림을 만들어 메시지를 채운 다음 정상 종료하고 다시 시작했습니다. 채운 양만 바꿔 가며 반복했습니다.

:::note[재현 환경]
Linux, NATS 2.10.29(`nats:2.10-alpine`과 같은 2.10 계열). 파일시스템을 만든 뒤 쓸 수 있는 공간은 906MiB입니다. 메시지는 512KiB씩 넣었습니다.
:::

| 저장된 메시지 | 재시작 직전 빈 공간 | NATS가 정한 저장 한도 | `/healthz` |
|---:|---:|---:|---:|
| 0MiB | 906MiB | 680MiB | 200 |
| 100MiB | 806MiB | 605MiB | 200 |
| 200MiB | 706MiB | 530MiB | 200 |
| 220MiB | 686MiB | 515MiB | 200 |
| 225MiB | 681MiB | 511MiB | 503 |
| 300MiB | 606MiB | 455MiB | 503 |
| 400MiB | 506MiB | 379MiB | 503 |
| 512MiB | 394MiB | 295MiB | 503 |

메시지가 220MiB일 때는 복구되고 225MiB일 때는 실패했습니다. 볼륨에 681MiB가 비어 있는데도 그렇습니다. 재시작하기 전에는 512MiB를 채워도 200이었으므로, 이 문제는 다시 시작하는 순간에만 나타납니다.

실패한 쪽의 로그와 상태는 다음과 같습니다.

```text
[INF]   Max Storage:     379.46 MB
[INF]   Starting restore for stream '$G > SERVICE_EVENTS'
[WRN]   Error recreating stream "SERVICE_EVENTS": insufficient storage resources available (10047)
[WRN] Healthcheck failed: "JetStream stream '$G > SERVICE_EVENTS' could not be recovered"
```

### 빈 공간으로 다시 계산되는 한도

표에서 저장 한도는 항상 빈 공간의 75%입니다. NATS는 저장 한도를 따로 적지 않으면 시작할 때마다 디스크의 빈 공간을 보고 한도를 정합니다.

```go filename=server/disk_avail.go
if err := syscall.Statfs(storeDir, &fs); err == nil {
	// Estimate 75% of available storage.
	ba = int64(uint64(fs.Bavail) * uint64(fs.Bsize) / 4 * 3)
}
```

여기서 말하는 빈 공간에는 NATS 자신이 이미 저장한 메시지가 빠져 있습니다. 메시지가 쌓일수록 다음에 시작할 때의 한도가 줄어듭니다.

반대편에는 스트림의 예약이 있습니다. NATS는 스트림을 만들 때와 복구할 때 `max_bytes`만큼의 공간을 미리 잡아 두며, 지금 얼마를 쓰고 있는지는 보지 않습니다.

```go filename=server/jetstream.go
// Check if this server can handle request.
if checkServer && js.storeReserved+totalBytes > js.config.MaxStore {
	return NewJSStorageResourcesExceededError()
}
```

두 규칙이 만나면 이렇게 됩니다.

1. 처음 시작할 때 볼륨이 비어 있어 한도는 680MiB입니다. 512MiB 예약이 들어갑니다.
2. 이벤트가 쌓여도 한도는 시작할 때의 값이므로 아무 일도 없습니다.
3. 메시지가 약 224MiB를 넘은 상태에서 재시작하면 한도가 512MiB보다 작아집니다.
4. 이미 있던 스트림의 예약이 거절되고, 스트림을 열지 못한 NATS가 503을 반환합니다.

노드를 바꾸는 작업은 데이터를 건드리지 않았습니다. 계속 돌던 NATS를 재시작하게 만들었고, 그때 이미 어긋나 있던 두 값이 드러났습니다.

## 볼륨을 5Gi로 늘린 결과

당시에 고른 방법은 볼륨을 1Gi에서 5Gi로 늘리는 것이었습니다. 메시지 400MiB를 저장하고 복구에 실패한 볼륨을 지우지 않은 채로 크기만 늘려 다시 시작하면, 저장된 메시지가 그대로 돌아옵니다.

| 볼륨 | 사용량 | 저장 한도 | `/healthz` | 복구된 메시지 |
|---|---:|---:|---:|---:|
| 1GiB | 401MiB (45%) | 379MiB | 503 | 0건 |
| 5GiB로 확장 | 401MiB (9%) | 3.17GiB | 200 | 800건 |

503을 반환하는 동안에도 메시지 파일은 볼륨에 남아 있었다는 뜻입니다. 이 상태에서 스트림을 새로 만들려고 해도 같은 10047 오류로 거절됐습니다. 복구가 안 된다고 저장 폴더를 비웠다면 처리하지 못한 이벤트를 잃었을 것입니다.

운영에서도 확장한 뒤에 관리 클러스터의 Deployment 38개와 StatefulSet 3개가 모두 준비 상태가 됐습니다. 거기서 멈추지 않고, 워커가 `cluster.evidence.received`와 `evidence.built` 이벤트를 다시 처리하는지, 에이전트가 보낸 결과에 200이 반환되는지까지 로그로 확인했습니다.

## 다른 해결 방법

볼륨 확장은 바로 적용할 수 있지만 되돌리기 어렵습니다. EBS 볼륨과 PVC는 늘릴 수만 있고 줄일 수 없어서, 문서에도 노드를 예전 구성으로 되돌리더라도 볼륨은 5Gi로 두라고 적었습니다. 재현 환경에서 확인한 다른 방법도 있습니다.

| 방법 | 재현 결과 | 주의할 점 |
|---|---|---|
| 볼륨 확장 | 복구됨 | 줄일 수 없음 |
| `max_file_store`를 800MB로 직접 지정 | 1GiB 볼륨에서 메시지 512MiB까지 복구됨 | 볼륨에 실제로 들어가는 값이어야 함 |
| NATS 2.14.6 이상 사용 | 한도가 680MiB로 유지되어 복구됨 | 2.10에서 올리는 동안의 변경 사항을 확인해야 함 |
| 스트림의 `max_bytes`를 줄임 | 재현하지 않음 | 오래된 이벤트가 더 일찍 지워짐 |

NATS 쪽에서도 이 동작을 결함으로 보고 고쳤습니다. 2.14.6의 변경 기록에는 재시작한 뒤에 사용 중인 공간 때문에 동적 예약이 잘못 줄어들지 않게 했다고 적혀 있습니다. 새 버전은 복구한 스트림이 쓰는 양을 한도에 다시 더합니다. 이 버전은 저희가 문제를 겪은 뒤인 8월에 나왔습니다.

한도를 자동으로 계산하는 버전을 계속 써야 한다면, 스트림이 끝까지 찬 상태에서도 다시 시작할 수 있는지 미리 계산할 수 있습니다. 빈 볼륨에서 쓸 수 있는 공간을 F, 스트림의 최대 크기를 R이라고 하면 조건은 다음과 같습니다.

```text
R ≤ 0.75 × (F - R)   →   R ≤ 약 0.43 × F

1GiB 볼륨 (F = 906MiB)    R ≤ 388MiB     512MiB는 조건을 넘음
5GiB 볼륨 (F = 4,684MiB)  R ≤ 2,007MiB   512MiB는 조건 안
```

볼륨의 절반이면 넉넉하다고 본 512MiB는 1GiB 볼륨에서 이 조건을 만족하지 못하는 값이었습니다.

## 남은 한계

- 당시의 NATS 로그와 볼륨 사용량은 남아 있지 않습니다. 기록에 있는 503, 1Gi 볼륨, 5Gi로 늘린 뒤의 복구는 재현 결과와 모두 맞지만, 운영에서도 같은 경로로 실패했다고 확정할 수는 없습니다.
- 복구 뒤에는 새 이벤트가 흐르는 것을 확인했습니다. 재시작 전에 쌓인 메시지가 하나도 빠지지 않고 처리됐는지는 대조하지 않았습니다.
- 관리 클러스터는 노드 두 대가 서로 다른 영역에 하나씩 있어야 하는 구성입니다. 노드가 중단된 뒤 같은 영역에 새 노드가 뜨지 않으면 그 영역의 볼륨을 쓰는 Pod는 시작하지 못합니다.

## 마치며

NATS가 복구되지 않은 이유로 재현에서 확인한 것은, 시작할 때마다 빈 공간으로 다시 정해지는 저장 한도와 처음에 정한 크기를 그대로 요구하는 스트림 예약의 차이입니다. 실행 중에는 문제가 없어 보여도 메시지가 쌓이는 동안 재시작할 수 없는 상태가 만들어집니다.

노드 교체처럼 저장 서비스를 다시 시작하게 만드는 작업에서는, 지금 남은 공간뿐 아니라 이 데이터로 다시 시작할 수 있는지를 먼저 확인해야 한다는 기준을 얻었습니다. 가장 간단한 확인은 작업 전에 저장 서비스만 따로 한 번 재시작해 보는 것입니다.

노드 전환과 볼륨 확장, 이벤트 스트림의 설정은 팀 프로젝트에서 제가 맡은 배포와 이벤트 처리 범위의 작업입니다.

## 참고

- [Amazon EKS: 노드의 최대 Pod 수를 정하는 방법](https://docs.aws.amazon.com/eks/latest/userguide/choosing-instance-type.html)
- [Amazon EBS: 볼륨과 인스턴스는 같은 가용 영역에 있어야 함](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)
- [NATS: 저장 한도의 기본값과 크기 정하기](https://docs.nats.io/learn/deployment/sizing-and-resources)
- [nats-server 2.14.6 변경 기록](https://newreleases.io/project/github/nats-io/nats-server/release/v2.14.6)
