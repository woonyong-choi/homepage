---
id: pintos-passing-tests-empty-mlfqs
slug: pintos-passing-tests-empty-mlfqs
type: blog
title: "시험 141개를 모두 통과한 커널에 스케줄러가 비어 있던 이유"
description: "PintOS의 vm 시험 141개는 모두 통과했지만 MLFQS 스케줄러는 TODO였습니다. 어떤 시험이 묶음에서 빠졌는지 추적하고, 구현이 없어도 통과하는 시험이 있는 이유를 확인했습니다."
tags: [운영체제, 테스트, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/pintos-mlfqs-cover.png"
  alt: "vm 시험 141개는 모두 통과했지만 그 묶음에는 MLFQS 시험 9개가 들어 있지 않은 그림"
---

## 들어가며

PintOS는 스레드 스케줄러, 사용자 프로그램 실행, 가상 메모리를 차례로 구현하는 교육용 운영체제입니다. 저희 팀이 약 4주의 과제를 마쳤을 때 남긴 기록은 "시험 141개 통과"였습니다.

그 커널에는 구현하지 않은 스케줄러가 하나 있었습니다. 스레드의 CPU 사용량에 따라 우선순위를 조정하는 MLFQS입니다. 관련 함수 네 개는 `TODO` 주석만 있거나 0을 반환했습니다. 그래도 141개는 모두 통과합니다.

이 글에서는 141이라는 숫자에 무엇이 들어 있었는지 확인하고, 빠진 시험을 실행해 MLFQS를 완성한 과정을 정리했습니다. 과제가 끝난 시점의 커널에서 빠진 묶음을 실행하면 27개 중 7개가 실패합니다. 구현한 뒤에는 27개를 모두 통과했습니다.

## MLFQS가 하는 일

기본 스케줄러는 스레드를 만들 때 정한 우선순위를 따릅니다. MLFQS(Multi-Level Feedback Queue Scheduler)는 커널이 우선순위를 계속 다시 계산합니다.

- `recent_cpu`: 스레드가 최근에 쓴 CPU 시간. 많이 쓸수록 우선순위가 내려갑니다.
- `nice`: 다른 스레드에 양보하는 정도. 클수록 우선순위가 내려갑니다.
- `load_avg`: 실행을 기다리는 스레드 수의 평균. `recent_cpu`가 줄어드는 속도를 정합니다.

커널을 `-mlfqs` 옵션으로 시작하면 이 방식이 켜집니다. 과제가 끝난 시점의 코드는 다음과 같았습니다.

```c filename=pintos/threads/thread.c
void
thread_set_nice (int nice UNUSED) {
	/* TODO: 여기에 구현을 작성하라. */
}

int
thread_get_load_avg (void) {
	/* TODO: 여기에 구현을 작성하라. */
	return 0;
}
```

`-mlfqs`를 주면 `thread_mlfqs` 변수는 켜지지만 이 값을 읽는 코드가 스케줄러에 없습니다. 옵션을 받아들이고 기존 방식으로 동작하는 상태였습니다.

## 141개에는 무엇이 들어 있었나

PintOS의 시험은 `threads`, `userprog`, `vm` 폴더에서 각각 `make check`로 실행합니다. 각 폴더의 `Make.vars`가 실행할 시험 폴더를 정합니다. 141은 마지막 단계인 `vm`에서 실행한 개수입니다.

```makefile filename=pintos/vm/Make.vars
KERNEL_SUBDIRS = threads tests/threads tests/threads/mlfqs
KERNEL_SUBDIRS += devices lib lib/kernel userprog filesys vm
TEST_SUBDIRS = tests/userprog tests/vm tests/filesys/base tests/threads
# Grading for extra
TEST_SUBDIRS += tests/vm/cow
```

`KERNEL_SUBDIRS`는 커널에 포함해 컴파일할 폴더이고, `TEST_SUBDIRS`는 실제로 실행할 폴더입니다. `tests/threads/mlfqs`는 앞에만 있습니다. MLFQS 시험의 코드는 커널 안에 컴파일되어 들어가지만 실행되지는 않습니다.

폴더별로 나누면 다음과 같습니다.

| 시험 폴더 | `threads` | `vm` |
|---|---:|---:|
| `tests/threads` (알람, 우선순위) | 18 | 18 |
| `tests/threads/mlfqs` | 9 | |
| `tests/userprog` | | 63 |
| `tests/filesys/base` | | 13 |
| `tests/vm`, `tests/vm/cow` | | 47 |
| 합계 | 27 | 141 |

이 설정은 과제에서 받은 그대로입니다. `vm` 단계에 앞 단계의 시험이 포함되어 있어 가장 큰 묶음처럼 보이지만, 앞 단계 전체를 담고 있지는 않습니다. 저희는 마지막 단계의 결과만 기록했고, 그 기록에서는 빠진 9개를 알 수 없습니다.

## 빠진 시험을 실행한 결과

과제가 끝난 커밋에서 `threads` 묶음을 실행했습니다.

```text
$ make -C pintos/threads check
FAIL tests/threads/mlfqs/mlfqs-load-1
FAIL tests/threads/mlfqs/mlfqs-load-60
FAIL tests/threads/mlfqs/mlfqs-load-avg
FAIL tests/threads/mlfqs/mlfqs-recent-1
pass tests/threads/mlfqs/mlfqs-fair-2
pass tests/threads/mlfqs/mlfqs-fair-20
FAIL tests/threads/mlfqs/mlfqs-nice-2
FAIL tests/threads/mlfqs/mlfqs-nice-10
FAIL tests/threads/mlfqs/mlfqs-block
7 of 27 tests failed.
```

비어 있는 기능인데 9개 중 2개는 통과했습니다.

### 구현이 없어도 통과하는 시험

`mlfqs-fair-2`와 `mlfqs-fair-20`은 `nice`가 같은 스레드 여러 개를 30초 동안 실행하고, 모두 비슷한 시간을 받는지 확인합니다. 기존 스케줄러는 우선순위가 같은 스레드를 4틱마다 번갈아 실행하므로, 우선순위를 전혀 계산하지 않아도 결과가 같습니다. 스레드 2개는 1,501틱과 1,500틱을 받았습니다.

`nice`가 0부터 9까지 다른 스레드 10개를 실행하는 `mlfqs-nice-10`에서는 차이가 드러납니다.

![구현 전에는 nice 값과 상관없이 모든 스레드가 약 300틱을 받고, 구현 후에는 682틱부터 9틱까지 시험이 기대한 값에 가깝게 나뉘는 그래프](../assets/pintos-mlfqs-nice-ticks.png)

구현 전에는 모두 300틱 안팎입니다. 같은 코드가 한 시험에서는 공평하게 나눈 것으로, 다른 시험에서는 `nice`를 무시한 것으로 판정됩니다. 통과한 두 시험은 MLFQS가 있다는 증거가 아니라, 결과가 공평하다는 증거일 뿐이었습니다.

## MLFQS 구현

[커밋 3162890](https://github.com/woonyong-choi/pintos/commit/3162890ef66a9cf3c4a1834583986ca73d62e22d)에서 빠진 부분을 구현했습니다. 실패한 시험이 요구한 것은 크게 세 가지입니다.

### 정수만으로 소수를 계산하기

`recent_cpu`는 1초마다 `(2 × load_avg) / (2 × load_avg + 1)`을 곱해 줄입니다. 이 값은 항상 1보다 작아서 정수로 나누면 0이 됩니다. PintOS 커널은 부동소수점 레지스터를 저장하지 않으므로 `double`도 쓸 수 없습니다.

그래서 정수의 아래 14비트를 소수부로 쓰는 17.14 고정소수점을 사용했습니다. 곱셈과 나눗셈은 중간값이 32비트를 넘을 수 있어 64비트로 계산합니다.

```c filename=pintos/threads/thread.c
#define FP_SHIFT 14
#define FP_FACTOR (1 << FP_SHIFT)

static int
fp_mul (int x, int y) {
	return (int) (((int64_t) x) * y / FP_FACTOR);
}

static int
fp_div (int x, int y) {
	return (int) (((int64_t) x) * FP_FACTOR / y);
}
```

### 잠든 스레드도 갱신하기

`mlfqs-block`은 CPU를 20초 동안 쓴 스레드가 잠금을 기다리며 자는 동안에도 `recent_cpu`가 줄어드는지 확인합니다. 준비 큐만 돌면 잠든 스레드를 놓칩니다. 스레드를 만들 때 넣고 끝날 때 빼는 `all_list`를 추가하고, 이 목록 전체를 갱신했습니다.

```c filename=pintos/threads/thread.c
if (thread_mlfqs) {
	if (t != idle_thread)
		t->recent_cpu = fp_add_int (t->recent_cpu, 1);

	if (ticks % TIMER_FREQ == 0) {
		mlfqs_update_load_avg ();
		mlfqs_update_all_recent_cpu ();
	}

	if (ticks % TIME_SLICE == 0) {
		mlfqs_update_all_priorities ();
		list_sort (&ready_list, thread_priority, NULL);
		/* 더 높은 스레드가 있으면 양보 */
	}
}
```

### 우선순위 기부를 끄기

기존 잠금 코드는 높은 우선순위의 스레드가 기다리면 잠금 주인의 우선순위를 올립니다. MLFQS가 계산한 값과 같은 필드를 바꾸므로, 두 방식을 함께 켜면 계산 결과가 덮입니다. `thread_mlfqs`가 켜져 있을 때는 기부 경로를 건너뛰도록 했습니다.

## 결과

:::note[실행 환경]
QEMU 8.2(에뮬레이션), `gcc 13.3`, Ubuntu 24.04. 과제가 끝난 커밋 `7aa964b`와 구현한 커밋 `3162890`을 각각 빌드했습니다.
:::

| 묶음 | 과제가 끝난 시점 | MLFQS 구현 후 |
|---|---:|---:|
| `threads` | 20/27 | 27/27 |
| `threads` 중 MLFQS | 2/9 | 9/9 |

`vm`의 141개는 MLFQS를 구현하기 전에도 모두 통과합니다. 스케줄러 하나를 통째로 추가해도 이 숫자는 변하지 않습니다. 무엇이 구현되었는지 물었을 때 이 숫자로는 답할 수 없다는 뜻입니다.

통과 여부가 매번 같은 것도 아니었습니다. 과제가 끝난 커밋의 `vm` 묶음을 두 번 실행했을 때 한 번은 141개를 모두 통과했고, 한 번은 `fork-boundary`가 커널 패닉으로 실패했습니다. 스케줄러와 관계없는 프로세스 종료 경로의 결함이며, 원인은 [고아 프로세스의 기록을 다룬 글](/blog/pintos-orphan-process-ownership/)에 따로 정리했습니다.

## 숫자를 세 번 잘못 적은 뒤

구현을 마친 뒤에도 저는 README에 이 숫자를 잘못 적었습니다.

| 날짜 | 적은 내용 | 잘못된 점 |
|---|---|---|
| 8월 3일 | 141개 통과 | 어느 묶음인지 없음 |
| 8월 4일 | threads 27 + vm 114 = 141 | 141은 `vm`만의 개수 |
| 9월 22일 | threads 27 + vm 141 = 168 | 18개를 두 번 셈 |

지금은 묶음의 이름과 결과를 함께 적고 합계를 내지 않습니다. 10월 기준으로 `threads` 28개, `userprog` 96개, `vm` 142개이고, 겹치는 것을 빼면 서로 다른 시험은 152개입니다. `vm`에 없는 10개 가운데 9개가 MLFQS 시험입니다.

CI에서도 세 묶음을 각각의 작업으로 실행합니다. 한 묶음의 통과가 다른 묶음의 통과로 읽히지 않게 하기 위해서입니다.

## 남은 한계

- MLFQS의 결과는 제공된 시험 9개로만 확인했습니다. 스레드 수가 많을 때 전체 목록을 갱신하고 정렬하는 비용은 측정하지 않았습니다.
- MLFQS에서는 새 스레드가 요청한 우선순위와 실제 우선순위가 다를 수 있습니다. 생성 직후 양보할지 판단하는 비교를 실제 값으로 [고쳤지만](https://github.com/woonyong-choi/pintos/commit/b38cc905e4a53a0e24da6357262e097f9fd3a7b1), 이 경우를 재현하는 시험은 추가하지 않았습니다.

## 마치며

141개를 통과한 커널에 스케줄러가 비어 있던 이유는, 비어 있는 부분을 확인하는 시험이 그 묶음에 없었기 때문입니다. 빠진 묶음을 실행하는 것만으로 7개의 실패가 나왔고, 남은 두 개의 통과도 구현의 증거가 아니었습니다.

이제 통과 수를 볼 때는 실행 대상에서 빠진 시험의 목록을 먼저 확인합니다. PintOS는 크래프톤 정글 팀 과제이고, MLFQS 구현과 시험 결과 정리는 과제가 끝난 뒤 [개인 저장소](https://github.com/woonyong-choi/pintos)에서 제가 진행했습니다.
