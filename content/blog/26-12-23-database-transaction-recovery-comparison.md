---
id: database-transaction-recovery-comparison
slug: database-transaction-recovery-comparison
type: blog
title: "WAL을 연결했다가 하루 만에 다시 제거한 이유"
description: "SQL 문장을 기록하는 WAL을 copy-on-write 저장소에 연결한 뒤 두 경로가 같은 보장을 하고 있음을 확인하고 하나로 합쳤습니다. commit 결과를 모르는 경우와 이전 세대 페이지의 회수도 재현했습니다."
tags: [데이터베이스, 복구, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/recovery-open-time-cover.png"
  alt: "commit 2만 번 뒤 DB를 여는 시간이 문장 WAL을 함께 쓸 때 17.8ms, copy-on-write만 쓸 때 0.06ms인 그래프"
---

## 들어가며

StreamLite는 한 파일에 테이블과 색인을 저장하는 임베디드 SQL 데이터베이스입니다. 여러 문장을 묶은 트랜잭션을 지원하려면, 중간에 프로세스가 죽어도 전부 반영되거나 전혀 반영되지 않아야 하고, 성공이라고 답한 commit은 다시 열었을 때 남아 있어야 합니다.

2026년 10월 15일, 이 보장을 위해 변경한 SQL 문장을 기록하는 WAL(write-ahead log)을 만들어 연결했습니다. 그리고 다음 날 제거했습니다. 저장 파일이 이미 다른 방식으로 같은 보장을 하고 있었기 때문입니다.

이 글에서는 복구 방식을 비교하고, 두 경로가 겹친 상태를 시스템 호출로 확인한 뒤 하나로 합친 과정을 정리했습니다. 제거한 뒤 commit 한 번의 `fsync`는 세 번에서 두 번으로 줄었고, 2만 번 commit한 DB를 여는 시간은 17.8ms에서 0.06ms가 되었습니다. 하나로 합쳐도 남는 두 가지 문제, 결과를 알 수 없는 commit과 이전 페이지의 회수도 함께 다룹니다.

## 멈춘 파일을 되살리는 세 가지 방법

행 하나를 수정해도 행 페이지, 색인 페이지, 테이블 정보를 담은 카탈로그가 함께 바뀝니다. 그중 일부만 쓰고 멈추면 색인이 없는 행을 가리킬 수 있습니다. 데이터베이스마다 이 상태에서 돌아오는 방법이 다릅니다.

| 방식 | commit 전에 남기는 것 | commit의 기준 | 대가 |
|---|---|---|---|
| SQLite rollback journal | 바꾸기 전 페이지의 원본 | 저널 파일 삭제 | 원본과 새 값을 모두 쓰고 순서대로 동기화 |
| SQLite WAL | 바뀐 페이지를 로그 끝에 추가 | 로그의 commit 기록 | 로그를 본 파일로 옮기는 checkpoint 필요 |
| copy-on-write(COW) | 바뀐 페이지를 빈자리에 새로 씀 | 새 페이지들을 가리키는 제어 페이지 교체 | 옛 페이지를 언제 재사용할지 관리 |

StreamLite의 페이지 파일은 처음부터 COW로 만들었습니다. 0번과 1번 페이지가 제어 페이지이고, commit마다 두 장을 번갈아 씁니다. 제어 페이지에는 세대 번호와 카탈로그의 위치가 있어서, 어느 제어 페이지를 고르느냐가 곧 어느 시점의 DB를 보느냐를 정합니다. 새 페이지를 다 쓰지 못하고 멈추면 제어 페이지는 여전히 이전 세대를 가리킵니다.

## 문장 WAL을 연결한 구조

WAL은 페이지 파일과 별개의 모듈로 먼저 만들고, 그다음 트랜잭션에 연결했습니다. SQLite의 WAL과 달리 로그에 담은 것은 페이지가 아니라 SQL 문장과 바인딩 값입니다. 다시 열 때 확정된 트랜잭션의 문장을 순서대로 다시 실행하는 방식입니다.

[연결한 커밋](https://github.com/woonyong-choi/streamlite/commit/c57da9df9c1886bd1588e56412fdbdeba2ff6318)의 commit 경로에서 두 저장 경로가 이어지는 부분입니다.

```c filename=src/sql/database_txn.c
wal_status_t ws = wal_commit(l->wal, l->cur_xid, &lsn);
if (ws == WAL_COMMIT_UNKNOWN) return unknown;      /* 로그에 남았는지 모른다 */
if (ws != WAL_OK) return not_applied;              /* 아무것도 승인되지 않았다 */
l->wal_committed = true;
/* 여기서부터 거래는 승인됐다. 데이터 파일에 반영하지 못하면 재시작 복구가 반영한다 */
database_work_result_t r = database_work_commit(db, &lsn);
if (r.outcome == DATABASE_WORK_APPLIED)
    return (txn_publish_result_t){TXN_OUTCOME_APPLIED, TXN_GUARANTEE_DURABLE};
database_poison(db);
return unknown;
```

`wal_commit`이 로그를 동기화하면 트랜잭션은 승인됩니다. 이어서 `database_work_commit`이 COW로 새 페이지와 제어 페이지를 씁니다. 제어 페이지에는 반영한 로그 위치(`applied_lsn`)도 함께 적어, 다시 열 때 이미 반영한 문장을 또 실행하지 않습니다.

성공 응답은 두 경로가 모두 끝난 다음에 나갑니다. COW 게시가 실패하면 로그에 승인 기록이 있어도 호출자에게는 `unknown`을 돌려줍니다.

## 같은 보장을 하는 두 경로

실제로 무엇을 기다리는지 `strace`로 `INSERT` 한 건의 쓰기를 확인했습니다. 3번 fd가 DB 파일, 4번 fd가 WAL입니다. 페이지 내용은 생략하고 오른쪽에 설명을 붙였습니다.

```text
pwrite64(3, ..., 8192, 73728)     새 색인 페이지
pwrite64(3, ..., 8192, 65536)     새 행 페이지
pwrite64(3, ..., 8192, 81920)     새 디렉터리 페이지
pwrite64(3, ..., 8192, 73728)     색인 페이지 완성
pwrite64(4, ..., 152, 360)        SQL 문장과 COMMIT 기록
fsync(4)
pwrite64(3, ..., 8192, 90112)     새 카탈로그
fsync(3)
pwrite64(3, ..., 8192, 0)         제어 페이지
fsync(3)
```

COW는 덮어쓰지 않으므로 새 데이터 페이지는 commit 전에 이미 파일에 쓰입니다. WAL을 붙였다고 이 쓰기를 뒤로 미룰 수 있는 것은 아닙니다. 마지막 `fsync(3)`가 끝나면 WAL이 없어도 변경 전체가 디스크에 있고, 제어 페이지 한 장으로 전부 보이거나 전혀 보이지 않습니다.

![문장 WAL을 연결하면 로그 쓰기와 fsync가 추가되지만 카탈로그, 제어 페이지와 두 번의 fsync는 그대로 남는 commit 순서 비교](../assets/recovery-commit-sequence.png)

WAL이 빠른 이유는 commit에서 로그만 동기화하고 데이터 파일 반영을 뒤로 미루기 때문입니다. 이 구조는 로그를 동기화한 다음 데이터 파일도 매번 동기화하므로 그 이점이 없고, 비용만 더해집니다.

- **`fsync`가 한 번 늘어납니다.** 한 건에 두 번이면 되는 동기화가 세 번이 됩니다.
- **로그가 줄지 않습니다.** 이 구현에는 이미 반영한 로그를 잘라 내는 기능이 없었습니다. 100바이트 값을 1만 번 넣으면 DB 파일이 2.0MB, 로그가 2.6MB입니다.
- **열기가 느려집니다.** 재실행할 문장이 없어도 로그의 순서와 체크섬을 처음부터 확인합니다.

자동 commit `INSERT`를 반복한 DB를 닫았다가 다시 열어 시간을 쟀습니다.

| commit 수 | 로그 크기 | 문장 WAL + COW | COW만 |
|---:|---:|---:|---:|
| 1,000 | 0.26MB | 1.08ms | 0.06ms |
| 5,000 | 1.32MB | 4.22ms | 0.06ms |
| 10,000 | 2.64MB | 8.23ms | 0.06ms |
| 20,000 | 5.28MB | 17.79ms | 0.06ms |

:::note[측정 환경]
Intel Xeon 2.80GHz 4코어, ext4, `gcc 13.3 -O2`, Python 3.13 바인딩. 정상 종료한 파일을 300번씩 다시 연 시간의 최솟값입니다. 파일은 운영체제 캐시에 올라와 있습니다. 비교한 커밋은 `5ff636a`와 `d137130`입니다. `INSERT` 지연도 재 봤지만 실행마다 두 배 가까이 흔들려 비교에 쓰지 않았습니다.
:::

## 하나로 합치기

겹친 두 경로를 정리하는 방법은 둘입니다.

| 방법 | 얻는 것 | 필요한 일 |
|---|---|---|
| WAL을 기준으로 삼고 COW 게시를 늦추기 | commit이 로그 한 번의 동기화로 끝남 | checkpoint, 로그 회수, 확정했지만 게시 전인 상태를 읽는 규칙을 새로 구현 |
| COW 게시를 기준으로 삼고 WAL 제거 | 보장이 한 경로에 모이고 복구 코드가 줄어듦 | 매 commit에서 바뀐 페이지를 모두 동기화하는 비용을 받아들임 |

두 번째를 골랐습니다. 커밋에 적은 이유는 COW의 데이터 `fsync`, 제어 페이지 쓰기, `fsync` 순서가 원자성과 응답 뒤 보존을 이미 제공하고, 문장 WAL은 그 계약과 겹친다는 것입니다. [제거한 커밋](https://github.com/woonyong-choi/streamlite/commit/d1371303cc3a7da670eb80a5c101d043ee2a3815)은 시험을 포함해 7,409줄을 지우고 281줄을 더했습니다. 남은 commit 경로는 이렇습니다.

```c filename=src/sql/database_txn.c
database_work_result_t r = database_work_commit(l->db);
if (r.outcome == DATABASE_WORK_APPLIED)
    return (txn_publish_result_t){TXN_OUTCOME_APPLIED, TXN_GUARANTEE_DURABLE};
txn_outcome_t outcome = r.outcome == DATABASE_WORK_UNKNOWN
    ? TXN_OUTCOME_UNKNOWN : TXN_OUTCOME_NOT_APPLIED;
return (txn_publish_result_t){outcome, TXN_GUARANTEE_VISIBLE};
```

`BEGIN DURABLE`, `BEGIN VOLATILE` 문법과 WAL 경로 인자도 함께 없앴습니다. 성공한 commit은 이제 항상 디스크에 남은 commit입니다.

## 실패했다고 답했는데 반영된 commit

경로가 하나가 되어도 commit의 결과는 성공과 실패 두 가지로 끝나지 않습니다. `fsync`가 실패하는 위치에 따라 뜻이 다릅니다. `fsync`를 원하는 순서에서 `EIO`로 실패시키는 라이브러리를 `LD_PRELOAD`로 끼우고, 값 100을 200으로 바꾸는 commit을 실행했습니다.

| 실패시킨 위치 | commit 응답 | 다시 연 뒤의 값 |
|---|---|---:|
| 첫 번째 `fsync` (데이터) | `NotAppliedError` | 100 |
| 두 번째 `fsync` (제어 페이지) | `UncertainError` | 200 |

첫 번째에서 실패하면 제어 페이지를 건드리지 않았으므로 반영되지 않은 것이 확실합니다. 두 번째에서 실패하면 새 제어 페이지는 이미 커널에 넘어갔습니다. 응답은 오류인데 다시 열면 새 값이 보입니다. 이 순간 전원이 끊기면 반대로 이전 값이 보일 수도 있습니다.

이 결과를 "실패"로 답하면 호출자는 같은 작업을 다시 실행합니다. 재고 차감이었다면 두 번 빠집니다. 그래서 결과를 세 가지로 나누고, 제어 페이지를 쓰기 직전에 상태를 바꿉니다.

```c filename=src/storage/page_file.c
/* 여기서부터는 실패해도 디스크에 새 세대가 남았는지 알 수 없다. */
file->commit_outcome = PAGE_FILE_COMMIT_UNKNOWN;
status = write_full(file, page, sizeof(page), (uint64_t)slot * PAGE_FILE_PAGE_BYTES);
if (status != PAGE_FILE_OK) file->poisoned = true;
```

결과를 모르는 핸들은 더 이상 쓰지 못하게 막습니다. 메모리의 세대와 디스크의 세대가 다를 수 있어서, 그대로 이어 쓰면 디스크가 가리키는 페이지를 덮을 수 있기 때문입니다. 호출자는 DB를 다시 열어 실제 값을 확인한 뒤 재시도할지 정해야 합니다.

WAL이 붙어 있던 판에서 같은 시험을 하면 세 번의 `fsync` 중 어디서 실패해도 `UncertainError`였고, 다시 열면 모두 200이었습니다. 로그에 남은 기록이 재실행되기 때문입니다. WAL을 빼면서 결과를 모르는 지점이 세 곳에서 한 곳으로 줄었습니다.

## 바로 재사용하면 이전 세대가 깨진다

COW가 대신 요구하는 것은 옛 페이지의 관리입니다. 최신 제어 페이지의 체크섬이 맞지 않으면 다른 한 장이 가리키는 이전 세대로 열어야 합니다. 그러려면 이전 세대가 쓰던 페이지가 그대로 남아 있어야 합니다.

처음 구현은 commit이 한 번 성공하면 놓은 페이지를 재사용했습니다. 이 규칙의 문제는 2세대를 commit하고 3세대를 준비하다 멈췄을 때 드러납니다.

![2세대에서 놓은 페이지 2를 3세대가 바로 다시 쓰면, 2세대 제어 페이지가 손상되어 1세대로 열었을 때 A 대신 B를 읽게 되는 과정과 두 번 기다려 A가 남는 과정 비교](../assets/recovery-fallback-reuse.png)

수정 전후의 `page_file` 모듈에 같은 순서를 실행한 출력입니다.

```text
== 수정 전
1세대 페이지 2, 3세대가 받은 페이지 2
1세대로 열림, 페이지 2 읽기 상태 0, 내용 'B'
== 수정 후
1세대 페이지 2, 3세대가 받은 페이지 3
1세대로 열림, 페이지 2 읽기 상태 0, 내용 'A'
```

수정 전에는 1세대로 열렸는데 commit되지 않은 3세대의 내용 `B`가 나옵니다. 읽기 상태가 0(정상)이라는 점이 더 위험합니다. 페이지 자체는 온전하게 쓰였으므로 체크섬으로는 찾을 수 없습니다.

[수정](https://github.com/woonyong-choi/streamlite/commit/e6c3d018be8e969fabd9a2d3f4ebe787b1f13c8a)에서는 놓은 페이지가 한 단계를 더 거치게 했습니다.

```c filename=src/storage/page_file.c
/* 이전 commit이 놓은 페이지는 이제 두 제어 슬롯 모두 가리키지 않는다 */
for (size_t i = 0; i < file->aging_len; i++)
    file->reusable[file->reusable_len++] = file->aging[i];
/* 이번에 놓은 페이지는 이전 세대가 아직 가리킬 수 있어 한 번 더 기다린다 */
memcpy(file->aging, file->pending, file->pending_len * sizeof(*file->pending));
file->aging_len = file->pending_len;
file->pending_len = 0;
```

제어 페이지가 두 장이므로 commit을 두 번 하면 어느 쪽도 그 페이지를 가리키지 않습니다. 대신 파일에는 항상 두 세대만큼의 여유 공간이 필요합니다. commit된 적 없는 페이지까지 이 규칙으로 기다리게 하면 파일이 불필요하게 커지는데, 그 문제는 [페이지 재사용 글](/blog/unpublished-page-reuse/)에 따로 정리했습니다.

## 남은 한계

- COW는 작은 변경에도 행, 색인, 디렉터리, 카탈로그 페이지를 새로 씁니다. 위 `strace`에서 한 행을 넣는 데 8KB 페이지를 여섯 번 썼습니다. 작은 commit이 잦으면 로그에 변경분만 추가하는 방식이 유리할 수 있습니다.
- 여기서 확인한 실패는 프로세스 종료와 주입한 I/O 오류입니다. 실제 전원 차단과, 장치가 `fsync` 성공을 답하고 쓰기를 버리는 경우는 시험하지 않았습니다.
- 이전 세대로 열린 이유가 끝나지 않은 commit인지, 성공한 commit의 손상인지는 DB 파일만으로 구분할 수 없습니다. 이후 버전은 잠금 파일에 마지막으로 확인한 세대를 적어 판정하지만, 그 파일이 없으면 구분하지 못합니다.
- 여러 writer가 동시에 쓰는 구조를 검토하면서 페이지 변경을 기록하는 WAL을 다시 설계하고 있습니다. 지금 배포한 0.3.0은 이 글의 COW 방식입니다.

## 마치며

WAL을 제거한 이유는 WAL이 나쁜 방식이어서가 아니라, 데이터 파일을 매번 동기화하는 구조에 붙인 WAL이 새로 보장하는 것이 없었기 때문입니다. WAL의 이점을 얻으려면 로그를 추가하는 것이 아니라 데이터 반영을 늦추는 쪽을 함께 바꿔야 했습니다.

WAL을 빼면서 commit 시험도 다시 작성했습니다. 이제 저장 경로를 바꿀 때마다 commit 안의 쓰기와 `fsync`를 하나씩 실패시키고, 응답과 다시 연 상태가 맞는지 확인합니다. 구현과 시험은 [streamlite 저장소](https://github.com/woonyong-choi/streamlite)에서 볼 수 있으며, 이 글의 저장 계층은 팀 과제가 끝난 뒤 제가 혼자 구현한 부분입니다.

## 참고

- [Atomic Commit In SQLite](https://www.sqlite.org/atomiccommit.html)
- [SQLite Write-Ahead Logging](https://www.sqlite.org/wal.html)
