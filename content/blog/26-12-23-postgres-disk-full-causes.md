---
id: postgres-disk-full-causes
slug: postgres-disk-full-causes
type: blog
title: "PostgreSQL 디스크를 두 번 채운 세 가지 원인"
description: "8Gi와 20Gi 볼륨이 차례로 가득 차며 서비스가 멈췄습니다. 같은 증거를 여러 테이블에 저장한 구조, 지우는 양보다 빠른 적재, 3행을 얻으려고 전체 이력을 정렬한 쿼리를 코드로 다시 재현했습니다."
tags: [PostgreSQL, 장애 진단, SQL]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/postgres-disk-full-cover.png"
  alt: "300KB 증거 묶음 하나가 PostgreSQL에 차지하는 크기가 7월 7일 코드의 410KiB에서 7월 8일 211KiB, 7월 22일 143KiB로 줄어든 그래프"
---

## 들어가며

Opsia는 Kubernetes 클러스터의 상태, 지표, 로그를 증거로 모아 장애의 원인을 추정하는 도구입니다. 크래프톤 정글에서 다섯 명이 함께 만들었고, 저는 팀장으로 전체 구조와 이벤트 처리, 배포를 맡았습니다. 증거와 이벤트는 클러스터 안에 띄운 PostgreSQL 한 대에 저장했습니다.

이 PostgreSQL의 디스크가 2주 사이에 두 번 가득 찼습니다. 첫 번째에는 8Gi 볼륨이 이틀 만에 차서 데이터베이스가 11시간 동안 재시작만 반복했습니다. 두 번째에는 새로 만든 클러스터의 20Gi 볼륨이 차서 배포가 연달아 실패했습니다. 같은 날 오후에는 비용 화면의 조회 하나가 임시 파일을 만들다가 디스크 부족으로 실패하기도 했습니다.

이 글에서는 디스크를 채운 원인 세 가지를 코드에서 찾고 로컬 PostgreSQL에서 다시 재현했습니다. 증거 묶음 하나가 차지하는 크기는 410KiB에서 143KiB로, 비용 화면이 쓰는 임시 파일은 415MiB에서 0으로 줄었습니다.

## 가득 찬 디스크가 배포 실패로 보인 과정

두 번째 사건은 배포 실패로 시작했습니다. 이미지 빌드는 끝났는데 배포 직전의 상태 확인에서 게이트웨이가 일곱 번 모두 응답하지 않았고, 다시 시도한 배포도 같은 자리에서 멈췄습니다. 게이트웨이의 문제로 보이는 증상이지만 안쪽으로 따라가면 순서가 이렇습니다.

1. PostgreSQL의 20Gi 볼륨에 남은 공간이 없습니다.
2. PostgreSQL이 WAL 파일을 만들지 못해 종료됩니다. WAL은 변경 내용을 테이블에 반영하기 전에 먼저 적는 기록입니다.
3. 데이터베이스에 연결하지 못한 게이트웨이 두 개가 모두 준비 상태에서 빠집니다.
4. 배포 스크립트가 게이트웨이의 응답을 받지 못해 실패로 끝납니다.

기록에 남은 단서는 `pg_wal/xlogtemp` 쓰기에서 난 `ENOSPC`였습니다. 1GiB 볼륨에 PostgreSQL을 올리고 행을 계속 넣으면 같은 파일 이름의 오류가 나옵니다.

```text
ERROR:  could not extend file "base/5/16389": No space left on device
PANIC:  could not write to file "pg_wal/xlogtemp.20521": No space left on device
LOG:  database system was not properly shut down; automatic recovery in progress
LOG:  redo done at 0/1CFFFB38
FATAL:  could not write to file "pg_wal/xlogtemp.21298": No space left on device
LOG:  database system is shut down
```

다시 시작해도 결과는 같습니다. 복구를 마치려면 WAL을 더 써야 하는데 그 공간이 없기 때문입니다. 재현에서는 두 번 더 시작해도 같은 `FATAL`로 끝났고, 볼륨을 2GiB로 늘린 뒤에는 저장된 행을 잃지 않고 바로 올라왔습니다. 운영에서도 8Gi를 30Gi로, 20Gi를 40Gi로 늘려 복구했습니다.

볼륨을 늘리면 서비스는 돌아오지만 다시 차는 속도는 그대로입니다. 첫 사건을 정리한 문서에는 이틀 만에 8Gi를 채운 적재량 때문에 보존 정책이 필요하다고 적었습니다. 두 번째 사건은 그로부터 13일 뒤입니다.

## 원인 1. 여러 테이블에 저장된 같은 증거

증거는 다음 단계로 넘어갈 때마다 그 단계의 테이블에 통째로 저장됐습니다.

| 테이블 | 저장하는 시점 | 7월 7일 코드 |
|---|---|---|
| `evidence_jobs` | 에이전트가 네 종류의 수집 결과를 보낼 때 | 원문 (종류별로 나눔) |
| `evidence_windows` | 네 종류를 하나로 합칠 때 | 원문 |
| `events` | 합친 증거를 이벤트로 기록할 때 | 원문 |
| `outbox` | 그 이벤트를 발행 대기열에 넣을 때 | 원문 |
| `evidence` | 워커가 이벤트를 받아 저장할 때 | 원문 |
| `outbox` | 워커가 다음 이벤트를 넣을 때 | 원문 |

단계마다 자기 테이블만 보면 되므로 서비스끼리 의존하지 않는다는 장점이 있습니다. 그 대신 증거 하나가 여섯 번 저장됩니다. 수집은 두 클러스터에서 10초마다 돌았으니 하루에 묶음이 17,280개 생깁니다. 이틀 동안 8Gi를 채우려면 묶음 하나가 평균 243KiB만 차지하면 됩니다.

실제 저장 함수를 커밋별로 불러 300KB짜리 증거 묶음 200개를 저장하고, 테이블 크기를 묶음 수로 나눴습니다.

:::note[측정 환경]
PostgreSQL 16.16, Linux. 증거는 Pod, 이벤트, 지표, 로그를 흉내 낸 JSON이며, JSONB가 압축되어 원문 300KB가 약 67KiB로 저장됩니다. 운영은 PostgreSQL 17이었습니다.
:::

| 테이블 | 7월 7일 | 7월 8일 | 7월 22일 |
|---|---:|---:|---:|
| `evidence_jobs` | 71KiB | 71KiB | 3KiB |
| `evidence_windows` | 67KiB | 67KiB | 68KiB |
| `events` | 67KiB | 1KiB | 1KiB |
| `outbox` | 135KiB | 2KiB | 2KiB |
| `evidence` | 69KiB | 69KiB | 69KiB |
| 합계 | 410KiB | 211KiB | 143KiB |

7월 8일의 변경은 이벤트에 증거 원문 대신 `evidence_windows`의 행을 찾을 열쇠만 싣는 것이었습니다. 큰 메시지 때문에 게이트웨이가 죽던 문제를 고치려던 작업이었는데, 저장량도 절반 가까이 줄었습니다.

7월 22일에는 합치기가 끝난 수집 결과를 비웠습니다. `evidence_jobs.result`는 네 종류를 합칠 때만 읽고 그 뒤에는 읽는 곳이 없습니다. 합친 결과를 저장하는 트랜잭션 안에서 함께 비우므로, 합치기 전에 원문만 사라지는 경우는 생기지 않습니다.

```python filename=src/domains/target/repository.py
job_table = EvidenceJob.__table__
conn.execute(
    update(job_table)
    .where(
        job_table.c.evidence_key == evidence_key,
        job_table.c.workspace_id == workspace_id,
        job_table.c.result.is_not(None),
    )
    .values(result=None, updated_at=func.now())
)
```

이 커밋의 메시지에는 같은 증거가 작업, 묶음, 이벤트, 발행 대기열의 네 곳에 저장된다고 적었습니다. 코드를 다시 따라가 보니 뒤의 두 곳은 7월 8일부터 참조만 저장하고 있었고, 실제로 남아 있던 원문은 작업, 묶음, 그리고 메시지에 빠뜨린 `evidence` 테이블의 세 벌이었습니다. 저장 위치를 기억으로 세지 않고 테이블별 크기를 조회했다면 바로 알 수 있었을 내용입니다.

행을 비운다고 볼륨의 사용량이 바로 줄지는 않습니다. PostgreSQL은 비운 공간을 `VACUUM` 뒤에 새 행에 다시 쓰고, 파일 크기는 대부분 그대로 둡니다. 이 변경의 효과는 이미 쓴 공간을 돌려받는 것보다 앞으로 늘어나는 속도를 늦추는 데 있습니다.

## 원인 2. 지우는 양보다 빠른 적재

첫 사건 이후 보존 정책을 아예 만들지 않은 것은 아닙니다. 7월 8일에는 발행이 끝난 `outbox`를 24시간, `events`를 7일 뒤에 지우게 했습니다. 하지만 증거 원문이 있는 테이블은 이 목록에 없었습니다. 증거와 사용량 표본까지 24시간 뒤에 지우는 정책은 7월 18일에 들어갔습니다.

```yaml filename=deploy/management/services.yaml
- name: DEMO_DATA_RETENTION_HOURS
  value: "24"
- name: DEMO_DATA_RETENTION_DELETE_LIMIT
  value: "500"
- name: DB_RETENTION_SWEEP_INTERVAL_SECONDS
  value: "300"
```

삭제가 서비스를 방해하지 않도록 한 번에 지우는 양을 제한했습니다. 이 설정으로 테이블 하나에서 하루에 지울 수 있는 행은 최대 144,000개(5분마다 500행)입니다. 같은 시기의 코드로 테이블마다 하루에 들어오는 행을 계산하면 다음과 같습니다.

| 테이블 | 하루에 들어오는 행 (클러스터 3개) | 하루에 지울 수 있는 행 |
|---|---:|---:|
| `evidence_jobs` (15초마다 4종류) | 69,120 | 144,000 |
| `cluster_usage_samples` (Pod 200개 미만이면 1초마다) | 259,200 | 144,000 |

실시간 화면에 보여 주는 사용량을 1초마다 저장하도록 바꾼 것이 7월 15일입니다. 보존 기간은 24시간으로 정했지만, 이 테이블은 정책이 정상으로 동작해도 하루에 약 11만 5천 행씩 더 쌓입니다. 보존 기간만 정하고 지우는 속도가 넣는 속도를 따라가는지는 계산하지 않았습니다.

이 표는 코드의 기본값으로 계산한 값입니다. 20Gi가 가득 찼을 때 어느 테이블이 얼마를 차지했는지는 기록하지 않아, 두 번째 사건에서 각 원인이 차지한 비율은 알 수 없습니다.

## 원인 3. 3행을 얻으려고 26만 행을 정렬한 쿼리

두 번째 사건이 있던 날 오후, 그보다 앞선 배포가 다른 이유로 되돌려졌습니다. 배포 뒤 자동으로 화면을 열어 보는 검사에서 비용 화면의 `GET /api/cost/nodes`가 500을 반환했고, 원인은 PostgreSQL의 `DiskFull`이었습니다.

이 화면에 필요한 것은 클러스터마다 가장 최근 사용량 하나입니다. 요청에도 `limit=1`이 들어 있었습니다. 그런데 쿼리는 세 클러스터의 전체 이력에 순위를 매긴 다음, 바깥에서 1위만 남기고 있었습니다.

```python filename=src/domains/inventory_filter/repository.py
eligible = (
    select(
        usage.c.cluster_id,
        usage.c.sampled_at,
        usage.c.usage,
        # ... 클러스터별 최신 시각을 구하는 max() over
        func.row_number()
        .over(partition_by=usage.c.cluster_id, order_by=usage.c.sampled_at.desc())
        .label("recency_rank"),
    )
    # ... 조인과 조건
    .cte("metric_history_eligible_samples")
)
history = select(...).where(
    # ...
    eligible.c.recency_rank <= max(1, min(limit, 288)),
)
```

순위를 매기려면 먼저 전체를 정렬해야 합니다. 정렬할 데이터가 `work_mem`(기본 4MB)보다 크면 PostgreSQL은 `pgsql_tmp` 폴더에 임시 파일을 만듭니다. 이 폴더는 테이블과 WAL이 있는 볼륨 안에 있습니다. 돌려주는 행 수를 제한해도 임시 파일의 크기는 제한되지 않습니다.

### LIMIT을 정렬 앞으로 옮기기

수정한 쿼리는 클러스터마다 최신순으로 필요한 만큼만 먼저 자르고, 잘라 낸 결과를 `UNION ALL`로 합친 뒤에 나머지 계산을 합니다.

```python filename=src/domains/inventory_filter/repository.py
bounded_limit = max(1, min(limit, 288))
branches = [
    select(usage.c.cluster_id, usage.c.sampled_at, usage.c.usage)
    .where(
        usage.c.workspace_id == workspace_id,
        usage.c.cluster_id == cluster_id,
        eligible_revision,
    )
    .order_by(usage.c.sampled_at.desc())
    .limit(bounded_limit)
    for cluster_id in cluster_ids
]
bounded = union_all(*branches).cte("bounded_metric_history")
```

`(workspace_id, cluster_id, sampled_at)` 인덱스가 이미 있으므로, 클러스터 하나만 조건에 두면 인덱스를 뒤에서부터 읽어 첫 행에서 멈출 수 있습니다. 권한과 기준 시점을 확인하는 조건은 각 가지 안에 그대로 둡니다. 이 조건을 바깥으로 빼면 볼 수 없는 최신 행이 자리를 차지해 결과가 비게 됩니다.

![바꾸기 전에는 세 클러스터의 259,200행을 모두 정렬한 뒤 3행을 남기고, 바꾼 뒤에는 클러스터마다 1행만 먼저 골라 3행을 정렬하는 구조](../assets/postgres-disk-full-limit-position.png)

### 이력이 쌓일수록 커지는 임시 파일

두 커밋의 함수가 만드는 SQL을 그대로 꺼내, 1초 간격의 표본을 1시간에서 24시간까지 넣고 비교했습니다. 두 쿼리는 같은 3행을 돌려줍니다.

:::note[측정 환경]
PostgreSQL 16.16 기본 설정, Linux 4코어. 클러스터 3개, Pod 15개인 표본이며 한 행이 약 1KB입니다. 실행 시간은 `EXPLAIN ANALYZE` 3회의 중앙값, 임시 파일은 실행 중 `pgsql_tmp` 폴더의 최대 크기입니다.
:::

| 이력 | 행 수 | 수정 전 임시 파일 | 수정 전 시간 | 수정 후 임시 파일 | 수정 후 시간 |
|---:|---:|---:|---:|---:|---:|
| 1시간 | 10,800 | 10.7MiB | 87ms | 없음 | 0.3ms |
| 6시간 | 64,800 | 103MiB | 375ms | 없음 | 0.6ms |
| 24시간 | 259,200 | 415MiB | 1,807ms | 없음 | 1.4ms |

수정 전에는 임시 파일이 이력에 비례해 커졌고, 수정 후에는 이력이 늘어도 클러스터마다 인덱스에서 한 행만 읽었습니다. 임시 파일을 369MiB만 쓸 수 있는 볼륨에 두고 24시간 표본으로 수정 전 쿼리를 실행하면 운영과 같은 종류의 오류가 납니다.

```text
ERROR:  could not write to file "pg_tblspc/36707/PG_16_202307071/pgsql_tmp/pgsql_tmp19485.2":
No space left on device
```

운영에서는 수정한 배포가 성공했고, 비용 화면의 API는 2~3초 만에 200을 반환했습니다. 이 화면을 열 때 실패한 볼륨은 그날 저녁에 가득 찬 볼륨과 같은 볼륨입니다. 이미 여유가 거의 없던 상태에서 임시 파일이 남은 공간을 넘긴 것으로 추정하지만, 그 시각의 여유 공간은 기록에 없습니다.

회귀 테스트에는 생성된 SQL에 `LIMIT`이 클러스터 수만큼 있는지, `row_number()`가 없는지를 넣었습니다. 결과가 3행인지만 확인하는 테스트는 수정 전 쿼리도 통과하기 때문입니다.

## 적용하지 않은 방어선

쿼리 하나가 디스크 전체를 쓰지 못하게 막는 설정도 있습니다. PostgreSQL의 `temp_file_limit`은 한 프로세스가 쓰는 임시 파일의 합계를 제한하며, 기본값은 무제한입니다. 재현 환경에서 100MB로 설정하면 같은 쿼리가 디스크를 채우기 전에 멈춥니다.

```text
ERROR:  temporary file size exceeds temp_file_limit (102400kB)
```

이 설정이 있었다면 비용 화면은 똑같이 실패했겠지만, 같은 볼륨을 쓰는 다른 기능의 공간은 남았을 것입니다. 당시에는 적용하지 않았습니다.

## 남은 한계

- 증거와 사용량 표본은 가정한 크기입니다. 표의 숫자는 구조를 비교하기 위한 것이고, 운영에서 줄어든 용량을 뜻하지 않습니다.
- 임시 파일의 크기는 행의 크기에도 영향을 받습니다. Pod를 45개로 늘려 한 행이 약 2KB를 넘으면 본문이 별도 공간(TOAST)에 저장되고 정렬에는 위치만 들어가, 1시간 이력에서는 임시 파일이 생기지 않았습니다.
- 수집 결과를 비운 직후 7월 23일에 수집 주기를 15초에서 5초로 줄였습니다. 커밋에는 원문을 비운 효과로 상쇄한다고 적었지만, 비우기로 줄어드는 양은 3분의 1 정도이고 주기로 늘어나는 양은 3배입니다. 상쇄되는지 측정하지 않은 결정이었습니다.
- 배포 설정에 디스크 사용량 경보를 넣지 않았고, 테이블별 크기도 기록하지 않았습니다. 다음에 어느 테이블이 먼저 찰지 미리 알 수 있는 장치가 없는 상태로 남았습니다.

## 마치며

디스크를 채운 것은 단계마다 원문을 복사한 구조, 보존 기간만 정하고 삭제 속도를 확인하지 않은 정책, 정렬이 끝난 뒤에 붙은 `LIMIT`이었습니다. 두 번 모두 가장 먼저 한 일은 볼륨을 늘리는 것이었고, 서비스를 살리는 데는 맞는 조치였습니다. 무엇이 공간을 쓰는지는 두 번째 사건 뒤에야 찾았습니다.

데이터를 저장하는 기능을 추가할 때는 하루에 들어오는 양과 하루에 지울 수 있는 양을 나란히 계산해야 한다는 것이 이 일에서 얻은 기준입니다. 배포 실패를 볼 때도 바깥의 응답보다 데이터베이스와 디스크처럼 가장 안쪽의 의존성부터 확인하는 편이 빠릅니다.

이 글의 저장 구조, 쿼리 수정, 복구는 팀 프로젝트에서 제가 맡은 범위의 작업입니다.
