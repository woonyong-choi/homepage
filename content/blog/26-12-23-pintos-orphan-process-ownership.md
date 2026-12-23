---
id: pintos-orphan-process-ownership
slug: pintos-orphan-process-ownership
type: blog
title: "고아 프로세스의 기록은 누가 해제하는가"
description: "PintOS에서 부모가 먼저 끝난 프로세스의 종료 기록을 맡을 주인을 네 번 고쳤습니다. 새 주인도 먼저 끝날 수 있었던 문제와, 상대를 깨운 뒤 해제된 구조체를 읽던 문제를 재현하고 원인을 정리했습니다."
tags: [운영체제, 메모리 수명, C]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/orphan-ownership-cover.png"
  alt: "부모와 루트 프로세스는 고아의 기록보다 먼저 끝나고 전역 목록만 커널이 끝날 때까지 남는 수명 비교"
---

## 들어가며

PintOS는 교육용 운영체제이고, 저희 팀은 이 커널에 `fork`, `exec`, `wait`를 구현했습니다. 부모가 `wait`로 자식의 종료 코드를 받으려면, 자식이 끝난 뒤에도 그 결과를 담은 기록이 남아 있어야 합니다.

문제는 부모가 자식보다 먼저 끝날 때 생깁니다. 결과를 받아 갈 부모가 없는 프로세스를 고아라고 부릅니다. 고아의 기록을 아무도 해제하지 않으면 메모리가 새고, 아직 쓰는데 해제하면 다른 데이터가 망가집니다.

이 글에서는 고아의 기록을 맡을 주인을 네 번 고친 과정과, 새 주인으로 정한 루트 프로세스도 먼저 끝날 수 있었던 문제를 정리했습니다. 이어서 상대를 먼저 깨운 뒤 해제된 구조체를 읽는 문제를 다룹니다. 두 문제는 모두 구조체를 마지막으로 만지는 쪽이 누구인지를 잘못 정해서 생겼습니다.

## 부모와 자식이 함께 쓰는 기록

`fork`를 호출하면 부모가 자식의 기록인 `child_status`를 힙에 만들고 자기 목록에 넣습니다. 자식은 같은 구조체를 `self_status` 포인터로 가리킵니다.

```c filename=pintos/include/threads/thread.h
struct child_status {
	tid_t tid;                  // 자식 스레드 식별자
	int exit_status;            // 자식 종료 코드
	bool waited;                // 부모가 이미 wait했는지 여부
	bool exited;                // 자식이 이미 종료했는지 여부
	bool fork_success;          // fork 초기화가 성공했는지 여부
	struct semaphore fork_sema; // fork 초기화 완료 알림용 세마포어
	struct semaphore wait_sema; // 자식 종료 알림용 세마포어
	struct list_elem elem;      // 부모의 child_status_list 원소
};
```

정상적인 순서는 다음과 같습니다.

1. 자식이 끝나면서 `exited`를 켜고 `wait_sema`로 부모를 깨웁니다.
2. 부모가 종료 코드를 읽고 목록에서 뺀 뒤 구조체를 해제합니다.

이 구조에서는 부모가 주인입니다. 부모가 먼저 끝나면 주인을 새로 정해야 합니다. 목록의 머리인 `child_status_list`는 스레드 구조체 안에 있어서, 부모가 끝나면 목록 자체가 사라집니다.

## 주인을 네 번 고친 과정

고아를 만드는 시험 프로그램을 커밋마다 실행해 남은 기록의 수를 세었습니다. 중간 프로세스 P가 자식 C를 만들고 바로 끝나는 일을 20번 반복한 뒤, 루트 프로세스가 끝날 때 목록에 남은 기록을 출력합니다. C가 P보다 먼저 끝나는 경우와 나중에 끝나는 경우를 나누었습니다.

| 단계 | C가 먼저 끝날 때 남은 기록 | C가 나중에 끝날 때 남은 기록 |
|---|---:|---:|
| 1. 루트에게 넘김 (`6bcb9d5`) | 20 | 20 |
| 3. 고아가 끝날 때 루트의 목록을 정리 (`b4e8e44`) | 20 | 0 |
| 4. 상태에 따라 나누어 해제 (`2504625`) | 0 | 0 |

### 1단계. 루트 프로세스에게 넘기기

[처음](https://github.com/woonyong-choi/pintos/commit/6bcb9d569ab29653dddc41d55f2e606e33853e77)에는 최초의 사용자 프로세스를 루트로 정했습니다. 부모가 끝날 때 남은 자식의 기록을 모두 루트의 목록으로 옮깁니다. 유닉스에서 1번 프로세스가 고아를 맡는 방식과 같습니다.

기록은 보존되지만 루트가 그 자식들을 `wait`하지 않으므로 해제되지 않습니다. 고아 20개를 만들면 20개가 모두 남았습니다.

### 2단계. 바뀐 것이 없던 수정

[두 번째 커밋](https://github.com/woonyong-choi/pintos/commit/1bf5b3452bd92598f992f625f0372bd15bf816a2)은 루트가 끝날 때 자기 자신에게 자식을 넘기지 않게 하려는 수정이었습니다. 다시 읽어 보면 이미 있던 `root != curr` 조건을 `is_root` 변수로 옮겨 쓴 것이고 동작은 같습니다. 커밋 설명에는 루트의 종료 경로를 다룬다고 적었지만, 루트가 사라진 뒤에도 그 주소를 쓰는 문제는 그대로 남았습니다.

### 3단계. 고아가 끝날 때 정리하기

[세 번째](https://github.com/woonyong-choi/pintos/commit/b4e8e44b34b6cb8821aaf9c73afe95f4bd254bad)는 넘어온 기록에 `orphaned` 표시를 하고, 표시된 프로세스가 끝날 때 루트의 목록에서 끝난 고아를 모두 지웠습니다.

이 방식은 C가 나중에 끝날 때만 동작합니다. P가 끝나는 시점에 C가 이미 끝나 있었다면, 이후에 정리를 시작할 C가 없습니다. 표에서 20개가 그대로 남은 이유입니다.

### 4단계. 자식의 상태로 나누기

[네 번째](https://github.com/woonyong-choi/pintos/commit/2504625cf118f296cf54442eaa29bcd18d660903)는 부모가 끝나는 시점에 자식의 상태를 보고 나눕니다.

```c filename=pintos/userprog/process.c
if (cs->exited && !cs->waited) {
	list_remove (&cs->elem);
	free (cs);
	continue;
}

cs->orphaned = true;
list_remove (&cs->elem);
list_push_back (&root->child_status_list, &cs->elem);
```

이미 끝난 자식의 기록은 부모가 바로 해제하고, 살아 있는 자식의 기록만 루트로 옮깁니다. 고아는 나중에 끝나면서 자기 기록 하나를 직접 해제합니다. 두 경우 모두 남는 기록이 없어졌습니다.

## 루트도 끝나는 프로세스였다

네 번을 고치는 동안 바꾸지 않은 전제가 있습니다. 루트가 고아보다 오래 산다는 것입니다. 루트는 최초의 사용자 프로세스일 뿐, 보통의 프로세스처럼 끝나고 스레드 구조체가 있던 페이지도 해제됩니다. 그래도 전역 변수 `root_thread`는 옛 주소를 계속 가리킵니다.

PintOS는 한 번 부팅해 프로그램 여러 개를 이어서 실행할 수 있습니다. 첫 번째 프로그램이 고아를 남기고 끝난 뒤, 두 번째 프로그램이 자기 자식을 만들고 `wait`하게 했습니다. 자식은 7을 반환하므로 결과도 7이어야 합니다.

```text
$ pintos ... -- -q -f run 'orph die' run 'orph next'
(orph) root exits first
(orph) fork(child)=7
C: exit(0)
(orph) wait(own child)=-1
```

자기가 만든 자식인데 `wait`가 "그런 자식이 없다"는 뜻의 -1을 반환했습니다. 여기서 `fork`가 반환한 7은 자식의 번호입니다. 주소를 출력해 보니 새 프로그램의 스레드 구조체가 해제된 루트와 같은 페이지에 만들어져 있었습니다.

![첫 루트가 맡은 고아의 기록이 옛 주소를 계속 가리키고, 같은 주소에 생긴 새 루트의 자식 목록을 고아가 종료하면서 비워 버리는 세 단계](../assets/orphan-dangling-root.png)

이중 연결 리스트에서 원소를 빼면 앞뒤 원소를 서로 잇습니다. 고아 C의 앞뒤는 옛 목록의 머리와 꼬리입니다. C가 끝나면서 그 둘을 직접 이으면, 같은 주소에 새로 만들어진 목록이 빈 상태로 바뀝니다. 새 프로그램의 자식은 살아 있지만 목록에서 찾을 수 없습니다.

같은 실험을 5번 반복하면 4번은 -1이 나왔고 1번은 커널 패닉이 났습니다. 해제된 메모리를 쓰는 오류라서 결과가 일정하지 않습니다. 3단계의 코드에서는 해제된 루트의 목록을 순회하다가 패닉이 나기도 했습니다.

## 해결: 커널이 끝날 때까지 남는 목록

마지막 해결은 [팀원의 커밋](https://github.com/woonyong-choi/pintos/commit/ab4cd358414921b8dcf8e3c8394df0a992431e99)입니다. 루트로 옮기는 구조를 없애고, 특정 프로세스에 속하지 않는 전역 목록 `orphan_status_list`에 고아의 기록을 넣었습니다.

```c filename=pintos/userprog/process.c
static struct list orphan_status_list;

/* ... 살아 있는 자식의 기록 */
cs->orphaned = true;
list_remove (&cs->elem);
list_push_back (&orphan_status_list, &cs->elem);
```

바뀐 줄은 목록의 이름 하나지만 수명이 다릅니다. 전역 목록은 커널이 끝날 때까지 해제되지 않으므로, 고아가 언제 끝나도 앞뒤 원소가 유효합니다. 이 커밋에서는 앞의 실험을 5번 실행해 모두 7이 나왔습니다.

명세를 다시 보면 루트에게 자식을 넘길 이유도 없었습니다. KAIST PintOS 문서는 자식이 상속되지 않으며, 부모가 먼저 끝난 손자를 `wait`하면 실패해야 한다고 정합니다. 루트에게 넘기는 구조에서는 루트가 손자를 `wait`해 종료 코드 33을 받았고, 전역 목록으로 바꾼 뒤에는 명세대로 -1을 받습니다. 고아의 기록에 필요한 것은 결과를 받을 새 부모가 아니라, 자식이 끝날 때까지 안전한 자리였습니다.

## 상대를 깨우는 순간 넘어가는 소유권

수명을 잘못 판단한 코드는 한 곳 더 있었습니다. `fork`가 도중에 실패하는 경로입니다. 부모는 자식이 주소 공간을 복제할 때까지 `fork_sema`에서 기다리고, 실패했으면 기록을 해제합니다. 자식은 다음과 같이 실패를 알렸습니다.

```c filename=pintos/userprog/process.c
error:
	if (curr->self_status != NULL) {
		curr->self_status->exit_status = -1;
		curr->self_status->exited = true;
		curr->self_status->fork_success = false;
		sema_up (&curr->self_status->fork_sema);
	}
	thread_exit ();
```

`sema_up`이 끝나면 부모가 실행될 수 있고, 부모는 기록을 해제합니다. 그런데 자식은 이어서 `thread_exit`로 들어가고, 종료 처리에서 `self_status->exited`를 다시 읽습니다. 자식이 가진 포인터는 이미 해제된 메모리를 가리킵니다.

자식의 이름이 `fail`이면 복제를 실패시키고, 실패를 알린 직후 부모가 실행되도록 `thread_yield()`를 넣어 순서를 고정했습니다. 부모는 곧바로 다음 자식을 만들고 `wait`합니다. 다음 자식은 7을 반환합니다.

| | 실패한 `fork` | 다음 자식의 `wait` |
|---|---:|---:|
| 수정 전 순서 | -1 | -1 (자식은 아직 실행 중) |
| 수정 후 순서 | -1 | 7 |

부모가 새로 만든 기록이 방금 해제한 자리에 다시 놓였습니다. 실패한 자식은 그것을 자기 기록으로 알고 `exited`를 켠 뒤 `wait_sema`를 올립니다. 부모는 멀쩡히 실행 중인 다음 자식이 끝났다고 판단합니다.

[수정](https://github.com/woonyong-choi/pintos/commit/8da296a404a1410dff7ed61ce98f2fb5b15a04a8)은 필요한 포인터를 지역 변수에 옮기고, 깨우기 전에 `self_status`를 비우는 것입니다.

```c filename=pintos/userprog/process.c
struct child_status *cs = curr->self_status;

cs->exit_status = -1;
cs->exited = true;
cs->fork_success = false;
curr->self_status = NULL;
sema_up (&cs->fork_sema);
```

이 수정은 `fork` 시스템 콜을 커널에 연결한 커밋에 함께 들어갔습니다. 당시에 증상을 관측한 기록은 없고, 표의 결과는 순서만 되돌린 커널에서 재현한 것입니다.

`sema_up`은 알림이면서 소유권을 넘기는 지점입니다. 그 뒤에는 `cs`를 읽지 않습니다.

## 같은 규칙을 어긴 정상 종료 경로

이틀 뒤 4단계를 구현하면서 저는 이 규칙을 다시 어겼습니다. 정상적으로 끝나는 자식이 자기 기록을 정리하는 `finish_self_status()`입니다.

```c filename=pintos/userprog/process.c
cs = curr->self_status;
if (!cs->exited) {
	cs->exited = true;
	sema_up (&cs->wait_sema);
}

if (cs->orphaned && !cs->waited) {
	list_remove (&cs->elem);
	free (cs);
	curr->self_status = NULL;
}
```

`sema_up` 다음 줄에서 `cs->orphaned`를 읽습니다. 그 사이에 타이머 인터럽트가 들어와 부모가 먼저 실행되면 `cs`는 해제된 뒤입니다. 간격이 몇 명령에 불과해 보통은 드러나지 않습니다.

이 결함은 글을 쓰는 시점의 `main`에도 남아 있습니다. QEMU 여러 개를 동시에 실행해 부하를 준 상태에서 `fork-boundary` 시험을 225번 반복하자 2번 커널 패닉이 났습니다. 두 번 모두 호출 위치가 `finish_self_status()`의 `list_remove`였습니다. `sema_up` 뒤에 `thread_yield()`를 넣으면 `fork` 시험 네 종류를 5번씩 실행한 결과가 모두 패닉이었습니다.

인터럽트를 끈 상태에서 고아인지 먼저 판단하고, 부모가 있으면 깨운 뒤 포인터를 버리도록 바꾼 코드도 확인했습니다.

```c filename=수정안
old_level = intr_disable ();
cs->exited = true;
if (cs->orphaned)
	list_remove (&cs->elem);
else {
	sema_up (&cs->wait_sema);
	cs = NULL;
}
intr_set_level (old_level);
free (cs);
```

부모가 끝나면서 자식의 상태를 확인하고 옮기는 부분도 같은 방식으로 묶어야 합니다. 두 곳을 바꾼 사본에서는 같은 부하의 225번과 `thread_yield()`를 넣은 실행이 모두 정상이었고, `userprog` 96개와 `vm` 142개 시험도 통과했습니다. 아직 저장소에는 반영하지 않았습니다.

:::note[실행 환경]
QEMU 8.2(에뮬레이션), `gcc 13.3`, Ubuntu 24.04, 4코어. 고아와 `fork` 실패를 만드는 프로그램은 제공된 시험에 없어 따로 작성했습니다.
:::

## 남은 한계

- 제공된 시험은 루트가 끝난 뒤 다른 프로그램을 실행하는 경우와 `fork` 실패 직후 다시 `fork`하는 경우를 다루지 않습니다. 이 글의 실험 프로그램도 저장소의 시험으로 등록하지 않았습니다.
- 패닉 비율 225번 중 2번은 이 환경과 부하에서 나온 값입니다. 다른 환경에서 얼마나 자주 나타나는지는 알 수 없습니다.
- PintOS는 코어 하나만 사용하므로 인터럽트를 끄는 것으로 충분합니다. 여러 코어에서는 잠금이 필요합니다.

## 마치며

고아의 기록은 그 기록보다 오래 남는 자리에 있어야 하고, 마지막으로 만지는 쪽이 해제해야 합니다. 부모와 루트는 먼저 끝날 수 있어서 맡을 수 없었습니다. 깨우기 전에 구조체에서 필요한 일을 모두 끝내야 하는 이유도 같습니다. 깨운 다음에는 상대가 마지막으로 만지는 쪽이 됩니다.

이제 포인터를 넘기는 코드를 읽을 때는 두 가지를 확인합니다. 받는 쪽이 데이터보다 먼저 끝날 수 있는지, 그리고 넘긴 뒤에도 이쪽에서 읽는 줄이 남아 있는지입니다. PintOS는 크래프톤 정글 팀 과제이며, 이 글에서 네 번의 수정과 `fork` 실패 경로의 수정은 제가, 전역 목록으로 바꾼 해결은 팀원이 했습니다. 코드는 [저장소](https://github.com/woonyong-choi/pintos)에 있습니다.

## 참고

- [KAIST PintOS, Project 2: System Calls](https://casys-kaist.github.io/pintos-kaist/project2/system_call.html)
