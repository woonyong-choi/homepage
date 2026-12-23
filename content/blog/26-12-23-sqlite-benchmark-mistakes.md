---
id: sqlite-benchmark-mistakes
slug: sqlite-benchmark-mistakes
type: blog
title: "SQLite와의 비교를 세 번 잘못 잰 이유"
description: "직접 만든 DB를 SQLite와 비교하면서 한쪽만 디버그 빌드였고, 메모리는 부모 프로세스의 값이었고, 여는 시간에는 전체 스캔이 섞여 있었습니다. 세 실수를 하나씩 재현하고 고친 과정을 정리했습니다."
tags: [성능 측정, SQLite, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/sqlite-bench-cover.png"
  alt: "같은 엔진의 같은 조회가 시험용 빌드에서는 519µs, -O2 빌드에서는 113µs가 걸리고 SQLite는 12µs가 걸린 막대그래프"
---

## 들어가며

StreamLite는 파일 하나에 데이터를 저장하는 C 언어 임베디드 SQL 엔진입니다. 같은 자리에 쓰이는 SQLite가 자연스러운 비교 대상이라, 같은 SQL을 두 엔진에 실행하고 시간과 메모리를 기록하는 도구를 저장소에 두었습니다.

비교 도구를 만들고 이틀 동안 세 가지 잘못을 찾았습니다. 한 벤치마크는 StreamLite만 디버그 빌드였고, 최고 메모리는 두 엔진이 아니라 측정용 Python의 값이었고, 강제 종료 뒤 다시 여는 시간에는 테이블 전체를 세는 시간이 들어 있었습니다.

이 글에서는 세 실수가 각각 숫자를 얼마나 바꾸는지 재현하고, 무엇을 고쳤는지 정리했습니다. 같은 조회의 시간은 빌드에 따라 519µs와 113µs로 달라졌고, 124MB로 보이던 메모리는 3.0MB였으며, 10만 행 파일을 여는 시간은 76.6ms에서 3.1ms가 됐습니다.

:::note[측정 환경]
Intel Xeon 2.80GHz 4코어, Ubuntu 24.04, Linux 6.18, `gcc 13.3`, `clang 18.1`, SQLite 3.45.1(배포 패키지), Python 3.13. 다른 작업과 CPU와 디스크를 나눠 쓰는 가상 머신이라 값의 폭이 넓어, 중앙값과 함께 최솟값과 최댓값을 적었습니다.
:::

## 비교 도구의 구조

비교는 두 가지 방식으로 했습니다.

1. `tests/bench_*.c`: 한 가지 작업을 재는 C 프로그램입니다. 인자로 `ours`, `delete`, `wal` 중 하나를 받아 StreamLite 또는 SQLite에 같은 SQL을 실행합니다.
2. `bench/sqlite_workload.py`: 여러 부하를 섞어 실행하는 Python 프로그램입니다. 엔진마다 C로 만든 `driver`를 자식 프로세스로 띄우고, SQL을 보내면 driver가 결과와 걸린 시간, 최고 메모리를 돌려줍니다.

첫 번째 실수는 앞의 방식에서, 나머지 둘은 뒤의 방식에서 나왔습니다.

## 실수 1. 한쪽만 디버그 빌드

보조 색인을 추가하면서 만든 `bench_secondary_index.c`는 1천 행을 한 줄씩 저장하고 같은 키를 1천 번 조회합니다. `Makefile`에는 다른 시험과 같은 방식으로 빌드 규칙을 넣었습니다.

```makefile filename=Makefile
SANITIZE ?= address,undefined
# ...
CFLAGS  = $(WARNFLAGS) -g $(INCLUDES) $(SANITIZE_FLAGS)
# ...
$(BUILD_DIR)/bench_secondary_index: LDLIBS += -lsqlite3
$(BUILD_DIR)/bench_secondary_index:
	$(CC) $(CFLAGS) $(LDFLAGS) -o $@ $^ $(LDLIBS)
```

`CFLAGS`는 시험용 설정입니다. 최적화 옵션이 없고, 메모리 접근마다 검사 코드를 넣는 AddressSanitizer와 UndefinedBehaviorSanitizer가 켜져 있습니다. 반면 `-lsqlite3`로 연결한 SQLite는 배포판이 최적화해 둔 공유 라이브러리입니다. `make`가 만든 실행 파일 하나 안에서 두 엔진의 빌드 조건이 달랐습니다.

같은 커밋의 소스를 플래그만 바꿔 세 번 빌드하고 SQLite와 번갈아 10회씩 실행했습니다.

| 빌드 | 조회 1회 | 1천 행 저장 | 최고 메모리 |
|---|---:|---:|---:|
| StreamLite, 기본 `make` (ASan, UBSan) | 519µs (310~626) | 2,417ms (1,993~3,115) | 105MB |
| StreamLite, sanitizer만 제거 | 263µs (248~391) | 1,363ms (1,256~1,657) | 2.6MB |
| StreamLite, `-O2` | 113µs (100~147) | 872ms (715~1,511) | 2.5MB |
| SQLite, `journal_mode=DELETE` | 12µs (9~14) | 1,830ms (1,052~3,347) | 3.5MB |
| SQLite, `journal_mode=WAL` | 8µs (5~19) | 349ms (211~495) | 3.6MB |

조회 시간은 빌드만 바꿔도 4.6배 차이가 났습니다. SQLite보다 느리다는 결론은 그대로지만, 차이는 43배에서 9배가 됩니다.

저장 시간은 순서까지 바뀌었습니다. 중앙값으로 보면 시험용 빌드의 StreamLite는 SQLite의 DELETE 저널보다 느리고, `-O2` 빌드는 빠릅니다. 메모리도 시험용 빌드만 105MB로 나오는데, 대부분 AddressSanitizer가 쓰는 메모리입니다.

### 고친 방법

`sqlite_workload.py`는 처음부터 빌드 옵션을 설정 파일에 `-O2`로 적고 도구가 직접 컴파일하게 했습니다. C 벤치마크도 `-O2`로 따로 빌드해 재고, 커밋 메시지에 조건을 함께 적었습니다. 다음 날 추가한 [범위 조회 벤치마크의 커밋](https://github.com/woonyong-choi/streamlite/commit/15995b07465823f80529b269dd5b94005c127498)에는 측정값 앞에 `-O2`, 100행 반환, 200회 p50이라는 조건이 있습니다.

숫자만 남긴 기록은 나중에 어떤 빌드로 쟀는지 확인할 방법이 없습니다. 지금은 측정 도구가 결과 파일에 컴파일러, 플래그, 커밋을 함께 저장합니다.

## 실수 2. 부모에게서 물려받은 최고 메모리

두 번째는 macOS에서만 돌던 `sqlite_workload.py`를 Linux에서도 실행하게 고친 뒤에 나왔습니다. StreamLite와 SQLite의 최고 메모리가 같은 값으로 표시됐습니다.

driver는 `getrusage()`가 돌려주는 `ru_maxrss`를 자신의 최고 RSS로 보고하고 있었습니다. RSS는 프로세스가 실제로 차지한 물리 메모리입니다.

```c filename=bench/sqlite_driver.c
struct rusage usage;
struct stat info;
if (getrusage(RUSAGE_SELF, &usage) != 0 || stat(path, &info) != 0) exit(2);
uint64_t rss = (uint64_t)usage.ru_maxrss;
#ifndef __APPLE__
rss *= 1024;
#endif
```

이 값이 driver의 것이라면 driver를 띄운 Python의 메모리와는 관계가 없어야 합니다. driver에는 매번 같은 200행짜리 작업을 시키고 Python이 잡는 메모리만 바꾸면 다음과 같습니다.

| 측정 Python의 최고 RSS | StreamLite (`ru_maxrss`) | SQLite (`ru_maxrss`) |
|---:|---:|---:|
| 21MB | 20.6MB | 20.6MB |
| 125MB | 124.2MB | 124.4MB |
| 334MB | 333.8MB | 333.9MB |

driver가 한 일은 같은데 보고한 메모리는 부모를 따라 커졌습니다.

### exec를 넘어 남는 값

`subprocess.Popen`은 새 프로세스를 만든 뒤 `exec`로 driver를 실행합니다. `exec` 전의 자식은 부모의 메모리를 이어받은 상태입니다. Linux는 `exec`로 주소 공간을 바꾸면서 이전 주소 공간의 최고 RSS를 프로세스의 `maxrss`에 기록합니다.

```c filename=fs/exec.c
/* Linux v6.12, exec_mmap() */
setmax_mm_hiwater_rss(&tsk->signal->maxrss, old_mm);
```

`getrusage(2)` 문서에도 자원 사용량은 `execve`를 거쳐도 유지된다고 적혀 있습니다. driver가 3MB만 써도 `ru_maxrss`는 `exec` 전에 이어받은 125MB보다 작아지지 않습니다.

![부모 Python의 RSS 125MB가 fork와 exec를 거쳐 driver의 ru_maxrss에 남고, VmHWM은 exec에서 새로 시작해 3~4MB만 기록되는 과정](../assets/sqlite-bench-rss-inherit.png)

`/proc/self/status`의 `VmHWM`은 현재 주소 공간의 최고 RSS입니다. 주소 공간은 `exec`에서 새로 만들어지므로 driver 자신의 값만 들어 있습니다.

```c filename=bench/sqlite_driver.c
#ifdef __linux__
    FILE *status = fopen("/proc/self/status", "r");
    if (status == NULL) exit(2);
    char line[256];
    unsigned long long kib = 0;
    while (fgets(line, sizeof(line), status) != NULL) {
        if (sscanf(line, "VmHWM: %llu kB", &kib) == 1) break;
    }
    fclose(status);
    if (kib == 0) exit(2);
    return (uint64_t)kib * 1024;
#else
```

같은 실험을 [수정한 driver](https://github.com/woonyong-choi/streamlite/commit/76a4b30adcdc60df1ba0b8220b8307425dff6af2)로 반복하면 부모가 21MB든 334MB든 StreamLite는 3.0MB, SQLite는 3.9MB입니다. 두 엔진의 차이가 처음으로 보였습니다.

값을 읽지 못하면 `exit(2)`로 끝냅니다. 0을 돌려주면 메모리를 쓰지 않은 것처럼 기록되기 때문입니다.

## 실수 3. 여는 시간에 섞인 전체 스캔

세 번째는 복구 시간입니다. 행 절반을 바꾸는 `UPDATE` 도중에 driver를 `SIGKILL`로 끝내고, 새 driver가 같은 파일을 열어 첫 문장에 답할 때까지를 쟀습니다. 첫 문장은 `SELECT COUNT(*)`였습니다. 복구 뒤 행 수도 확인해야 했으므로 한 문장으로 두 가지를 함께 한 것입니다.

```python filename=bench/sqlite_workload.py
began = time.monotonic_ns()
reopened = Worker(engine, path)
after = _scalar(reopened.execute("SELECT COUNT(*) FROM items", timeout))
reopen_ns = time.monotonic_ns() - began
```

StreamLite의 `COUNT(*)`는 테이블을 끝까지 읽습니다. 그래서 이 숫자는 파일을 여는 시간과 모든 행을 읽는 시간의 합입니다. 파일이 커질수록 복구가 느려지는 것처럼 보이고, 전체 스캔이 느린 엔진일수록 복구도 느린 것처럼 보입니다.

시간을 재는 문장과 검증하는 문장을 나눴습니다.

```python filename=bench/sqlite_workload.py
began = time.monotonic_ns()
reopened = Worker(engine, path)
reopened.execute("SELECT label FROM groups WHERE id = 0", timeout)
reopen_ns = time.monotonic_ns() - began
after = _scalar(reopened.execute("SELECT COUNT(*) FROM items", timeout))
```

여는 함수의 시간만 따로 재는 방법도 있습니다. 하지만 파일을 여는 일 일부를 첫 조회까지 미루는 엔진이 있으면 그 비용이 빠지므로, 기본 키 조회 하나에 답할 때까지로 정했습니다.

행 수를 바꿔 가며 두 방식으로 각각 20회 쟀습니다. 단위는 ms입니다.

| 행 수 | StreamLite, `COUNT(*)` | SQLite, `COUNT(*)` | StreamLite, 기본 키 | SQLite, 기본 키 |
|---:|---:|---:|---:|---:|
| 1,000 | 3.3 (2.3~10.9) | 3.0 (2.4~6.0) | 2.6 (2.0~7.1) | 2.9 (2.6~4.2) |
| 10,000 | 7.2 (5.6~11.2) | 3.0 (2.5~7.5) | 2.6 (1.9~3.9) | 2.6 (2.1~3.5) |
| 100,000 | 76.6 (36.1~102.7) | 6.5 (4.2~19.7) | 3.1 (2.3~6.6) | 3.9 (2.0~10.7) |

![첫 문장이 COUNT(*)이면 StreamLite의 여는 시간이 10만 행에서 76.6ms까지 늘지만 기본 키 조회로 바꾸면 두 엔진 모두 3~4ms에 머무는 그래프](../assets/sqlite-bench-reopen.png)

`COUNT(*)`로 재면 10만 행에서 SQLite가 12배 빠르게 복구한다는 결론이 나옵니다. 기본 키 조회로 재면 두 엔진의 값이 겹치고 행 수에도 거의 따라가지 않습니다.

앞의 숫자가 틀린 것은 아닙니다. StreamLite의 전체 행 세기가 SQLite보다 느리다는 것은 사실이고, 그 사실이 복구 시간이라는 이름으로 기록된 것이 문제였습니다.

## 숫자를 믿기 전에 확인하는 것

세 실수 모두 프로그램은 오류 없이 끝났고 결과의 자릿수도 그럴듯했습니다. 셋을 드러낸 확인 방법을 모으면 다음과 같습니다.

| 확인할 것 | 확인 방법 | 이번에 잡히는 실수 |
|---|---|---|
| 두 대상의 빌드 조건이 같은가 | `make -n`으로 실제 컴파일 명령을 출력 | 실수 1 |
| 값이 정말 대상의 것인가 | 대상은 그대로 두고 주변(부모 프로세스)만 바꿔 다시 실행 | 실수 2 |
| 재는 구간에 다른 일이 들어 있지 않은가 | 데이터 크기를 10배로 늘려 값이 따라오는지 확인 | 실수 3 |

두 번째와 세 번째는 같은 방법입니다. 바뀌면 안 되는 값을 바꿔 보고, 결과가 따라 움직이면 재려던 것이 아닌 다른 것이 섞여 있습니다.

## 남은 한계

- 현재 `Makefile`의 `bench_*` 목표는 지금도 시험용 `CFLAGS`를 씁니다. 플래그 없이 `make build/bench_secondary_index`를 실행하면 실수 1을 그대로 반복합니다. `-O2`로 따로 빌드해야 한다는 것을 도구가 막아 주지는 않습니다.
- `ack_queue_compare.py`처럼 아직 `ru_maxrss`를 쓰는 측정 도구가 있습니다. 엔진 사이의 절대값을 비교하려면 같은 확인이 필요합니다.
- macOS의 `ru_maxrss`도 부모의 값을 이어받는지는 확인하지 못했습니다. driver는 macOS에서 여전히 이 값을 씁니다.
- 위의 조회와 저장 시간은 보조 색인을 처음 넣은 커밋의 값입니다. 현재 버전의 성능이 아닙니다.

## 마치며

StreamLite와 SQLite를 비교한 숫자는 빌드 플래그, 물려받은 메모리 기록, 첫 문장의 종류 때문에 세 번 틀렸습니다. 두 번은 StreamLite가 실제보다 나빠 보였고, 한 번은 두 엔진이 같아 보였습니다.

이후 측정 도구에서는 결과를 읽기 전에, 결과가 바뀌지 않아야 하는 조건을 하나 골라 먼저 바꿔 보는 것을 기준으로 삼았습니다. 비교 도구와 수정 이력은 [StreamLite 저장소](https://github.com/woonyong-choi/streamlite)에 있고, 엔진과 측정 도구 모두 개인 작업입니다.

## 참고

- [getrusage(2), Linux manual page](https://man7.org/linux/man-pages/man2/getrusage.2.html)
- [Linux v6.12 `fs/exec.c`의 `exec_mmap()`](https://github.com/torvalds/linux/blob/v6.12/fs/exec.c)
