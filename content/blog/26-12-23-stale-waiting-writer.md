---
id: stale-waiting-writer
slug: stale-waiting-writer
type: blog
title: "대기 표시를 남기고 끝난 쓰기가 읽기를 30초씩 막은 이유"
description: "기다리는 쓰기가 있다고 알리는 표시를 실패한 스레드와 죽은 프로세스가 남겼습니다. 충돌이 없는 읽기까지 멈춘 원인을 재현하고, 표시의 주인을 잠금으로 확인하도록 고쳤습니다."
tags: [동시성, 장애 진단, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/stale-mark-cover.png"
  alt: "죽은 writer의 표시가 남은 뒤 SELECT 한 번이 고치기 전에는 30,000ms, 고친 뒤에는 0.2ms 걸린 그래프"
---

## 들어가며

읽기는 여럿이 함께 해도 되고 쓰기는 혼자 해야 하는 잠금에서는, 읽기가 계속 이어지면 쓰기가 차례를 얻지 못합니다. 직접 만든 데이터베이스 StreamLite에서는 이 문제를 막으려고 대기 표시를 씁니다. 쓰기가 기다린다는 표시를 남기면, 새로 온 읽기가 표시를 보고 비켜 주는 방식입니다.

이 표시를 두 번 만들었고 두 번 모두 같은 종류의 결함이 있었습니다. 표시를 남긴 쪽이 지우지 못하고 끝나면, 아무도 기다리지 않는데 읽기만 계속 비켜 줍니다. 처음에는 스레드 사이에서 3초, 나중에는 프로세스 사이에서 30초씩 멈췄습니다.

이 글에서는 두 결함을 재현하고 고친 과정을 정리했습니다. 고친 뒤 같은 상황의 `SELECT`는 30초에서 0.2ms가 됐습니다.

## 스레드 사이의 대기 표시

첫 번째는 HTTP 서버 시절의 행 잠금 표입니다. 여러 스레드가 행마다 공유 잠금(S)이나 배타 잠금(X)을 얻고, 얻지 못하면 3초까지 기다립니다. 2026년 4월에 쓰기 우선 정책을 넣으면서, 기다리는 writer의 수를 세는 변수를 추가했습니다.

```c filename=src/server/lock_table.c
static int reader_should_wait(lock_table_t *lt, lock_mode_t mode)
{
    return mode == LOCK_S && lt->waiting_writers > 0;
}
```

표시가 행마다 있지 않고 잠금 표 전체에 하나라는 점이 중요합니다. `waiting_writers`가 0보다 크면 어떤 행을 읽으려는 스레드든 기다립니다.

### 할당에 실패한 writer가 남긴 1

writer는 충돌을 만나면 이 수를 1 올리고 기다립니다. 정상적으로 잠금을 얻거나 3초를 넘기면 1 내립니다. 그런데 기다림이 끝난 뒤 잠금 정보를 저장할 메모리를 할당하다 실패하는 경로에는 내리는 코드가 없었습니다. 아래에서 마지막 주석은 설명을 위해 붙였습니다.

```c filename=src/server/lock_table.c
/* 새 point lock 엔트리 추가 */
lock_entry_t *ne = (lock_entry_t *)calloc(1, sizeof(lock_entry_t));
if (ne == NULL) {
    pthread_mutex_unlock(&lt->mutex);
    return -1;                       /* waiting_writers가 1 올라간 채 남는다 */
}
```

운영 중에 겪은 장애는 아니고, 실패 경로를 점검하다 찾은 결함입니다. `calloc`이 한 번 실패하도록 바꿔 재현했습니다. 행 1을 기다리던 writer가 할당에 실패한 다음, 아무도 잠그지 않은 행 2를 읽습니다.

```text
writer  row 1 X: rc=-1
waiting_writers = 1
reader  row 2 S: rc=-1, 3000 ms
reader  row 2 S: rc=-1, 3000 ms
reader  row 2 S: rc=-1, 3000 ms
```

읽기는 늦어지기만 한 것이 아니라 3초 뒤 실패했습니다. 다른 writer가 와도 자기가 올린 1만 내리므로 남은 1은 사라지지 않습니다. 메모리가 잠깐 부족했던 일 하나로, 서버를 다시 시작할 때까지 공유 잠금을 새로 얻으려는 읽기가 모두 실패합니다.

수정은 빠진 경로 두 곳(행 하나, 범위)에 해제를 추가하는 것입니다. 해제 함수는 수를 내리고, 기다리던 스레드를 깨웁니다.

```c filename=src/server/lock_table.c
if (ne == NULL) {
    /* 대기 등록을 풀고 깨운다. 남기면 충돌 없는 reader가 timeout까지 기다린다. */
    waiting_writer_unregister(lt, &waiting_writer);
    pthread_mutex_unlock(&lt->mutex);
    return -1;
}
```

```text
writer  row 1 X: rc=-1
waiting_writers = 0
reader  row 2 S: rc=0, 0 ms
```

[이 수정](https://github.com/woonyong-choi/streamlite/commit/6c54a1b53fcfecdca405dde6c9bc7769c23a9362)에는 할당 실패를 주입하는 회귀 시험을 함께 넣었습니다. 실패한 writer가 자기 등록만 지우고, 아직 기다리는 다른 writer의 등록은 건드리지 않는지도 확인합니다.

## 프로세스 사이의 대기 표시

며칠 뒤 저장 구조를 바꾸면서 여러 프로세스가 같은 DB 파일을 쓰게 됐고, 같은 표시가 다시 필요했습니다. 이번에는 메모리의 변수가 아니라 잠금 파일 `<db>-lock`의 첫 바이트입니다. 잠금은 두 가지가 있습니다.

- writer 잠금: 잠금 파일에 거는 `flock`. 쓰기 거래 내내 쥡니다.
- 게시 잠금: DB 파일에 거는 `flock`. 읽는 동안 공유로, 새 상태를 게시하는 짧은 순간만 배타로 쥡니다.

writer는 게시 잠금을 기다리기 전에 첫 바이트를 1로, 게시가 끝나면 0으로 씁니다. 읽는 쪽은 1을 보면 최대 30초 기다립니다.

프로세스는 스레드보다 훨씬 쉽게 사라집니다. `SIGKILL`을 받으면 정리 코드가 실행되지 않으므로, 실패 경로마다 해제를 넣는 방법은 쓸 수 없습니다. 잠금은 커널이 풀어 주지만 파일에 쓴 1은 그대로 남습니다.

### 처음에 넣었던 확인

이 점은 처음부터 알고 있어서 확인하는 코드를 넣었습니다. writer 잠금이 비어 있는데 표시가 1이면 죽은 writer가 남긴 것이므로 무시합니다.

```c filename=src/storage/page_file.c
if (pread(gate, &mark, 1, 0) != 1 || mark == 0) return;
if (gate != file->writer_fd && flock(gate, LOCK_SH | LOCK_NB) == 0) {
    flock(gate, LOCK_UN);  /* writer 잠금이 비어 있다. 죽은 writer가 남긴 표시다 */
    return;
}
if (monotonic_us() >= deadline) return;
```

읽기 전용 핸들로는 의도대로 동작합니다. 하지만 이 확인이 놓치는 경우가 두 가지 있었습니다.

### 경우 1. 쓰기 가능하게 연 핸들

`gate != file->writer_fd` 조건 때문에, 쓰기 가능하게 연 핸들은 확인 자체를 건너뜁니다. 쓰기 가능한 핸들은 잠금 파일을 이미 열어 둔 디스크립터를 `gate`로 함께 쓰므로 이 조건에 항상 걸립니다. 공개 API로 연 DB는 모두 쓰기 가능한 핸들입니다.

### 경우 2. 다른 writer가 살아 있을 때

표시를 남긴 A가 죽고, 이어서 B가 쓰기 거래를 시작하면 writer 잠금은 다시 사용 중이 됩니다. B는 아직 게시할 생각이 없는데, 읽는 쪽에서는 표시가 1이고 잠금도 사용 중이니 B가 게시를 기다린다고 판단합니다.

![writer A가 표시를 1로 쓰고 죽은 뒤 writer B가 잠금을 얻으면, 읽기는 A의 표시를 B의 것으로 보고 최대 30초 기다리는 순서도](../assets/stale-mark-two-writers.png)

B의 거래가 끝나 게시하면 표시가 0으로 돌아가므로 영원히 멈추지는 않습니다. 대신 B의 거래가 이어지는 동안에는 조회 한 번마다 30초가 걸립니다.

## SIGKILL로 재현하기

오래 읽는 프로세스가 게시 잠금을 막고 있는 동안 writer를 시작하고, 표시가 1이 된 것을 확인한 뒤 `SIGKILL`로 끝냅니다. 그 다음 다른 writer가 거래를 연 상태에서 `SELECT`를 세 번 실행했습니다.

```text
writer exit: -9  mark after kill: b'\x01'
live writer holds the writer lock, mark: b'\x01'
SELECT #1: ((1,),) 30000.4 ms
SELECT #2: ((1,),) 30001.1 ms
SELECT #3: ((1,),) 30000.9 ms
```

결과는 맞지만 한 번에 30초씩 걸립니다. 저장 계층의 잠금 함수만 따로 불러 두 경우를 나누면 이렇습니다.

| 읽는 핸들 | 살아 있는 writer | 공유 잠금을 얻는 시간 |
|---|---|---:|
| 읽기 전용 | 없음 | 0.000초 |
| 쓰기 가능 | 없음 | 30.001초 |
| 읽기 전용 | 있음 | 30.001초 |

두 번째 줄은 당시 SQL로는 드러나지 않았습니다. 자동 commit `SELECT`가 writer 잠금을 먼저 잡아 보고, 비어 있으면 그 경로로 실행됐기 때문입니다. 조회가 공유 잠금만 쓰도록 바꾸면 살아 있는 writer가 없어도 30초가 걸리게 되는, 다른 동작에 가려진 결함이었습니다.

## 표시의 주인을 잠금으로 정하기

표시 하나로는 누가 썼는지 알 수 없습니다. 주인을 확인하는 방법은 몇 가지가 있습니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 표시에 pid를 함께 기록 | 누가 썼는지 바로 알 수 있음 | pid가 재사용되면 죽은 writer를 살아 있다고 볼 수 있음 |
| 표시에 시각을 적고 오래되면 무시 | 구현이 단순함 | 얼마나 지나야 오래된 것인지 정하기 어려움 |
| writer 잠금을 쥔 쪽만 표시의 주인으로 인정 | 죽으면 커널이 잠금을 풀어 줌 | 잠금을 얻을 때마다 남은 표시를 확인해야 함 |

이미 있는 writer 잠금이 주인의 생사를 알려 주므로 세 번째 방법을 썼습니다. 표시는 writer 잠금을 쥔 writer만 쓴다는 규칙을 두면, 두 경우의 처리가 정해집니다.

writer 잠금을 새로 얻은 순간에 표시가 1이라면, 그것을 쓴 writer는 이미 없습니다. 새 주인이 지웁니다.

```c filename=src/storage/page_file.c
/* writer 잠금을 얻은 직후에 부른다. 표시가 남아 있으면 그것을 쓴 writer는 죽었다 */
static void clear_stale_intent(const page_file_t *file)
{
    uint8_t mark = 0;
    if (file->writer_fd >= 0 && pread(file->writer_fd, &mark, 1, 0) == 1 && mark != 0) set_publish_intent(file, false);
}
```

읽는 쪽은 핸들의 종류와 관계없이 writer 잠금이 비었는지 확인합니다. 읽기를 시작하는 시점에는 쓰기 가능한 핸들도 writer 잠금을 쥐고 있지 않으므로, 같은 디스크립터로 확인해도 자기 잠금을 건드리지 않습니다.

```c filename=src/storage/page_file.c
if (flock(gate, LOCK_SH | LOCK_NB) == 0) {
    /* writer 잠금이 비어 있다. 죽은 writer가 남긴 표시다 */
    if (gate == file->writer_fd) set_publish_intent(file, false);
    flock(gate, LOCK_UN);
    return;
}
```

공유로 잡고 있는 동안에는 어떤 writer도 잠금을 얻지 못해 표시를 쓸 수 없습니다. 그래서 이 순간에 지우는 것은 안전하고, 다음 조회가 같은 확인을 반복하지 않아도 됩니다.

## 결과

같은 시험을 고친 빌드에서 실행했습니다. 환경은 Intel Xeon 2.80GHz 4코어, Linux 6.18, `gcc 13.3 -O2`입니다.

```text
writer exit: -9  mark after kill: b'\x01'
live writer holds the writer lock, mark: b'\x00'
SELECT #1: ((1,),) 0.2 ms
SELECT #2: ((1,),) 0.1 ms
SELECT #3: ((1,),) 0.1 ms
```

살아 있는 writer가 잠금을 얻으면서 표시를 0으로 지웠고, 조회는 기다리지 않았습니다. 저장 계층에서 나눠 잰 세 경우도 모두 0.000초였습니다. 저장소의 회귀 시험은 `fsync` 도중에 writer를 `SIGKILL`로 끝내고, 두 경우의 공유 잠금이 0.5초 안에 끝나는지 확인합니다. 수정은 [커밋 f0d5137](https://github.com/woonyong-choi/streamlite/blob/f0d5137539d6c50e38cc459d96dea9b7b6eeed05/src/storage/page_file.c#L633-L659)에 들어 있습니다.

## 남은 한계

- writer가 죽지 않고 게시 잠금을 기다리며 멈춰 있으면 표시의 주인이 살아 있으므로, 조회는 여전히 최대 30초를 기다립니다.
- 스레드 쪽 재현은 `calloc` 실패를 주입한 것입니다. 실제 메모리 부족에서 같은 일이 일어난 기록은 없습니다. 이 잠금 표는 이후 HTTP 서버와 함께 저장소에서 제거했습니다.

## 마치며

두 결함은 표시를 쓰는 코드가 아니라 지우는 코드의 빈틈이었습니다. 스레드에서는 실패 경로 하나가 빠졌고, 프로세스에서는 지울 주체가 사라지는 경우를 일부만 처리했습니다.

이제 다른 작업을 기다리게 하는 상태를 추가할 때는, 쓴 쪽이 어느 줄에서 사라져도 누가 그 상태를 치우는지를 함께 적습니다. 코드는 [StreamLite 저장소](https://github.com/woonyong-choi/streamlite)에 있습니다. 첫 번째 잠금 표는 크래프톤 정글 과제에서 시작한 엔진의 것이고, 두 수정과 프로세스 사이의 잠금은 과제가 끝난 뒤 개인 저장소에서 진행한 작업입니다.
