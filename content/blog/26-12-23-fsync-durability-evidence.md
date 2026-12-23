---
id: fsync-durability-evidence
slug: fsync-durability-evidence
type: blog
title: "fsync를 한 번으로 줄이고 잃어버린 정보"
description: "저장마다 두 번 부르던 fsync를 한 번으로 줄이자, 성공한 저장이 손상된 파일과 끝나지 않은 저장의 파일을 구분할 수 없게 됐습니다. 두 경우를 같은 바이트로 재현하고 구분할 기록을 추가했습니다."
tags: [데이터베이스, 장애 복구, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/fsync-evidence-cover.png"
  alt: "INSERT 네 번이 모두 성공했지만 조회하면 order-3만 사라지고 order-1, order-2, order-4가 나오는 모습"
---

## 들어가며

`fsync`는 운영체제가 메모리에 모아 둔 쓰기를 저장 장치로 내려보내고 끝날 때까지 기다리는 호출입니다. 데이터베이스는 이 호출이 성공한 뒤에 "저장했다"고 응답하므로, 작은 저장이 많을수록 전체 시간에서 `fsync`가 차지하는 비중이 커집니다.

직접 만든 내장형 데이터베이스 StreamLite에서는 commit마다 두 번 부르던 `fsync`를 한 번으로 줄였습니다. 속도는 좋아졌지만 복구할 때 쓰던 정보 하나가 함께 사라졌습니다. 성공했다고 응답한 저장이 나중에 손상되면, DB는 오류 없이 이전 상태로 열리고 다음 저장이 그 흔적까지 덮어썼습니다.

이 글에서는 두 상황을 같은 바이트의 파일로 재현하고, 구분할 수 있는 기록을 추가한 과정을 정리했습니다. 같은 시기에 확인한 macOS의 `fsync`와, 엉뚱한 파일에 `fsync`를 부르던 문제도 함께 다룹니다.

## fsync 두 번이 지키던 순서

이 엔진은 기존 페이지를 덮어쓰지 않습니다. 바뀐 내용을 새 페이지에 쓰고, 제어 페이지에 새 세대 번호를 적어 최신 상태를 바꿉니다. 제어 페이지는 두 자리에 번갈아 쓰므로 이전 세대는 그대로 남습니다.

처음에는 데이터 페이지를 쓰고 `fsync`, 제어 페이지를 쓰고 다시 `fsync`했습니다. 앞의 `fsync`는 데이터가 제어 페이지보다 먼저 디스크에 닿도록 막는 장벽입니다. 저장 장치에 내려가는 순서는 쓴 순서와 다를 수 있기 때문입니다.

![fsync가 두 번이면 제어 페이지가 있을 때 데이터도 있다고 볼 수 있지만, 한 번이면 제어 페이지만 먼저 남을 수 있어 데이터가 틀린 이유를 알 수 없음을 보여 주는 순서 비교](../assets/fsync-write-order.png)

### 체크섬 목록으로 장벽 하나 없애기

장벽을 없애려면 제어 페이지만 먼저 디스크에 닿은 경우를 알아볼 수 있어야 합니다. 그래서 제어 페이지에 이번 commit이 쓴 페이지의 번호와 체크섬을 최대 256개까지 적었습니다. 파일을 열 때 이 목록과 실제 페이지를 비교하고, 하나라도 다르면 이전 세대로 엽니다.

```c filename=src/storage/page_file.c
if (file_bytes < (uint64_t)control->page_count * PAGE_FILE_PAGE_BYTES) return PAGE_FILE_CORRUPT;
/* ... */
for (uint32_t i = 0; i < header->manifest; i++) {
    uint32_t id = get_u32(entries + 8u * i), sum = get_u32(entries + 8u * i + 4);
    /* ... id의 페이지를 읽는다 ... */
    if (get_u32(page + 28) != sum || decode_envelope(page, id, &envelope) != SLOT_VALID) return PAGE_FILE_CORRUPT;
}
return PAGE_FILE_OK;
```

[이 커밋](https://github.com/woonyong-choi/streamlite/commit/e3023e79e69d0a60bdff60f9e08f669ac9d7471c)에 남긴 측정에서 자동 commit `INSERT` 한 건은 617µs에서 567µs로 줄었습니다. 두 버전을 다시 빌드해 2,000건씩 5회 넣은 중앙값은 713µs와 526µs였습니다. 테이블 생성과 `INSERT` 100건을 실행하는 동안의 `fsync`는 206번에서 104번으로 줄었습니다.

## 같은 바이트, 다른 사정

문제는 "목록과 다르면 끝나지 않은 commit"이라는 판단이었습니다. 목록과 다른 페이지가 나오는 경우는 두 가지입니다.

![order-3을 저장한 뒤 손상된 경우와 저장이 끝나기 전에 전원이 끊긴 경우가 같은 바이트의 DB 파일을 남기고, 잠금 파일의 확인 기록만 다름을 보여 주는 그림](../assets/fsync-two-histories.png)

`fsync` 전에 전원이 끊겼다면 응답한 적 없는 저장이므로 버리고 이전 세대에서 이어 쓰는 것이 맞습니다. `fsync`까지 끝난 저장이 나중에 손상됐다면 사용자는 이미 성공 응답을 받았습니다. 이때는 덮어쓰지 말고 알려야 합니다.

두 경우를 만들어 보았습니다. `order-1`, `order-2`, `order-3`을 한 건씩 저장해 모두 성공을 확인하고, `order-3`이 들어간 페이지를 디스크에 쓰이지 않은 상태로 되돌립니다. 실제 전원 차단이 아니라 파일의 바이트를 바꾼 모사입니다. 이 파일을 열어 조회하고 한 건을 더 저장합니다.

```text
INSERT INTO t VALUES ('order-3')       -> OK
[다시 열기]
SELECT note FROM t                     -> order-1 order-2
INSERT INTO t VALUES ('order-4')       -> OK
SELECT note FROM t                     -> order-1 order-2 order-4
```

네 번의 저장이 모두 성공했는데 조회하면 세 건만 나옵니다. 어디에서도 오류가 나지 않습니다.

페이지 전체가 아니라 1비트만 뒤집어도 결과는 같았습니다. 이 경우에는 `order-3`이라는 글자가 파일에 그대로 남아 있어 손으로 살려 볼 수 있습니다. 하지만 다음 저장이 버려진 세대의 페이지를 빈자리로 보고 다시 쓰면서, 글자까지 파일에서 사라졌습니다.

### 장벽이 주던 정보

`fsync`가 두 번이던 바로 앞 버전에 같은 손상을 넣으면 다르게 끝납니다.

```text
SELECT note FROM t                -> ERROR 6 저장소가 손상됐거나 지원하지 않는 형식입니다 (scan, 상태 6)
INSERT INTO t VALUES ('order-4')  -> ERROR 6 저장소가 손상됐거나 지원하지 않는 형식입니다 (insert, 상태 6)
```

장벽이 있으면 새 제어 페이지가 읽히는 순간 데이터도 이미 디스크에 있었다는 뜻입니다. 데이터가 틀렸다면 원인은 손상뿐입니다. 장벽은 순서를 지키는 일과 함께, 이 판단의 근거도 주고 있었습니다. 장벽을 없애면서 순서는 체크섬 목록으로 대신했지만 근거는 대신하지 않았습니다.

## 끝난 저장을 따로 적어 두기

| 방법 | 장점 | 단점 |
|---|---|---|
| `fsync`를 다시 두 번으로 | 손상과 미완료를 항상 구분 | 저장마다 `fsync`가 한 번 더 필요 |
| 목록과 다르면 무조건 거절 | 성공한 저장을 덮어쓰지 않음 | 정상적인 전원 차단 뒤에도 사람이 복구해야 함 |
| `fsync`가 끝난 세대를 다른 파일에 기록 | `fsync`를 늘리지 않고 구분 | 기록이 사라지면 구분하지 못함 |

세 번째 방법을 적용했습니다. commit은 마지막 `fsync`가 성공한 뒤, 이미 열려 있는 잠금 파일 `<db>-lock`에 세대 번호와 DB 파일의 inode 번호를 체크섬과 함께 적습니다. 열 때는 이전 세대로 물러난 경우에만 이 기록을 봅니다.

```c filename=src/storage/page_file.c
static void judge_fallback(page_file_t *file, const page_file_control_t *chosen, page_file_open_info_t *info)
{
    info->loss = PAGE_FILE_LOSS_NONE;
    if (info->damaged_slots == 0 && info->rolled_back == 0) return;
    uint64_t confirmed = 0;
    info->loss = read_confirmed(file, &confirmed) && confirmed == chosen->generation + 1 ? PAGE_FILE_LOSS_CONFIRMED
                                                                                         : PAGE_FILE_LOSS_POSSIBLE;
}
```

지금 연 세대의 바로 다음 세대가 `fsync`까지 끝났다고 적혀 있으면, 건너뛴 것은 성공을 응답한 저장입니다. 이때 쓰기로 여는 요청은 `DATABASE_LOST_COMMIT`으로 거절하고 파일을 바꾸지 않습니다. 읽기로는 이전 세대를 열 수 있습니다.

이 기록 자체는 `fsync`하지 않습니다. 기록도 `fsync`하면 줄인 비용이 되돌아오기 때문입니다. 대신 기록이 없거나 오래됐으면 아무것도 확정하지 않고 전처럼 복구합니다.

### 같은 파일을 다시 열기

앞의 시험에서 DB 파일의 바이트는 똑같이 두고, 잠금 파일만 각 상황에 맞게 남겼습니다.

| 버전 | `order-3`이 끝난 뒤 손상 | `order-3`이 끝나기 전에 중단 |
|---|---|---|
| `fsync` 두 번 | 조회와 저장이 오류로 멈춤 | 이 순서에서는 생기지 않음 |
| `fsync` 한 번 | 조용히 `order-3`을 버리고 덮어씀 | 이전 세대에서 이어 씀 |
| `fsync` 한 번 + 확인 기록 | 쓰기 열기 거절, 파일 변경 없음 | 이전 세대에서 이어 씀 |

두 열에서 연 DB 파일의 해시는 같고, 판정은 달라졌습니다. 1비트만 뒤집은 파일도 쓰기 열기가 거절되고 바이트가 그대로 남았습니다. 수정은 [커밋 f0d5137](https://github.com/woonyong-choi/streamlite/blob/f0d5137539d6c50e38cc459d96dea9b7b6eeed05/src/storage/page_file.c#L991-L1003)에 들어 있습니다.

## fsync가 성공해도 남는 문제

여기까지는 `fsync`가 성공하면 데이터가 저장 장치에 있다고 가정했습니다. 이 가정이 맞는지도 따로 확인해야 했습니다.

### macOS의 fsync와 F_FULLFSYNC

macOS의 `fsync(2)` 설명서에는 데이터를 드라이브로 보내더라도 드라이브가 실제로 기록하기까지 시간이 걸릴 수 있고, 순서도 바뀔 수 있다고 적혀 있습니다. 드라이브의 쓰기 캐시까지 비우려면 `fcntl`의 `F_FULLFSYNC`를 써야 합니다.

개발 중에 macOS의 모든 동기화를 `F_FULLFSYNC`로 바꿔 보았고, 자동 commit `INSERT`가 약 10배 느려졌습니다. 변경 기록에 남긴 값은 평균 0.5~0.8ms에서 7~9ms입니다. 이 수치는 저장소의 macOS 측정이며, Linux 환경에서는 재현하지 못했습니다.

모든 사용자에게 이 비용을 지우는 대신 단계를 고를 수 있게 했습니다.

| 단계 | commit의 동기화 | 전원이 끊겼을 때 |
|---|---|---|
| NORMAL (기본) | `fsync` | Linux는 장치가 `fsync`를 지키면 남음. macOS는 최근 commit을 잃을 수 있음 |
| FULL | macOS는 `F_FULLFSYNC`, 그 밖은 `fsync` | 장치가 요청을 지키면 남음 |
| OFF | 없음. 정상 종료 때 한 번 | 최근 commit을 잃거나 파일이 손상될 수 있음 |

FULL에서는 `F_FULLFSYNC`가 실패했을 때의 처리도 정해야 합니다.

```c filename=src/storage/page_file.c
static int libc_full_sync(int fd)
{
#if defined(__APPLE__) && defined(F_FULLFSYNC)
    if (fcntl(fd, F_FULLFSYNC) == 0) return 0;
    if (errno != ENOTSUP && errno != EOPNOTSUPP && errno != EINVAL && errno != ENOTTY && errno != ENODEV) return -1;
#endif
    return fsync(fd);
}
```

파일 시스템이 지원하지 않을 때만 `fsync`로 물러납니다. 입출력 오류(`EIO`)까지 `fsync`로 다시 시도하면, 쓰지 못한 데이터를 저장했다고 응답할 수 있습니다.

### 엉뚱한 파일에 부른 fsync

마지막은 배포하지 않은 후보 코드에서 찾은 문제입니다. 비교용으로 만든 WAL(변경 내용을 먼저 적는 로그) 모듈은 `fsync`할 때마다 로그 파일을 이름으로 다시 열었습니다. 상대 경로로 만든 로그를 쓰던 중 프로그램이 작업 폴더를 바꾸면, 같은 이름의 다른 파일이 열립니다.

고치기 전 코드는 저장소 기록에 남아 있지 않아서, 고친 코드를 이름으로 여는 방식으로 되돌려 확인했습니다. 폴더 `a`에서 로그를 쓰고 `b`로 옮긴 뒤 동기화를 부른 결과입니다.

```text
append 끝 LSN 168, 내구 LSN 64
chdir("../b")
fsync -> b/log (다른 파일)
force = 0, 내구 LSN 168
```

`fsync`는 성공했고, 모듈은 로그의 168바이트 위치까지 안전하다고 기록했습니다. 실제로 쓴 `a/log`에는 아무 일도 하지 않았습니다. 반환값만 확인해서는 알 수 없습니다.

고친 코드는 처음 연 폴더의 디스크립터를 기준으로 `openat`을 부르고, 열린 파일의 장치와 inode 번호가 처음 만든 파일과 같은지 확인합니다. 다르면 `EIO`로 실패합니다.

```c filename=src/storage/candidate_wal.c
int fd = openat(w->directory_fd, name, flags | O_CLOEXEC | O_NOFOLLOW | O_NONBLOCK, 0600);
/* ... */
if (is_valid && w->files[id].is_bound)
    is_valid = st.st_dev == w->files[id].device && st.st_ino == w->files[id].inode;
if (!is_valid) { close(fd); errno = EIO; return -1; }
```

같은 시험에서 `fsync`는 `a/log`에 불렸습니다. 시험은 반환값이 아니라 `fsync`가 받은 디스크립터의 inode를 검사합니다.

## 남은 한계

- 확인 기록이 사라지면 구분할 수 없습니다. 잠금 파일을 지우거나 DB 파일만 복사한 경우, 전원 차단으로 기록이 함께 사라진 경우에는 성공한 저장의 손상도 예전처럼 이전 세대로 열립니다.
- 물러나서 열었다는 사실은 내부 함수로만 알 수 있습니다. 공개 C API와 Python에는 아직 없습니다.
- 전원 차단은 시험하지 않았습니다. 이 글의 재현은 파일 바이트를 바꾼 것이고, 저장 장치가 `fsync`나 `F_FULLFSYNC`를 실제로 지키는지는 확인하지 못했습니다.

## 마치며

`fsync` 한 번을 줄이면서 저장 순서는 체크섬 목록으로 대신했지만, "이 저장은 끝났다"는 정보는 대신할 것을 두지 않았습니다. 그 결과 복구 코드가 손상된 저장을 끝나지 않은 저장으로 판단했습니다.

이제 자동 복구를 넣을 때는 되돌려도 되는 경우와 안 되는 경우가 어떤 증거로 갈리는지 먼저 적습니다. 코드는 개인 저장소인 [StreamLite](https://github.com/woonyong-choi/streamlite)에 있습니다.

## 참고

- [fsync(2), macOS manual page](https://keith.github.io/xcode-man-pages/fsync.2.html)
