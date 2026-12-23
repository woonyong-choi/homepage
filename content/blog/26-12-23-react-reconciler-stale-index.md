---
id: react-reconciler-stale-index
slug: react-reconciler-stale-index
type: blog
title: "b만 남겼는데 a가 남은 화면: 옛 인덱스를 쓰던 reconciler"
description: "직접 만든 React 런타임의 keyed diff가 이동 뒤의 위치를 옛 인덱스로 계산했습니다. 4,225개 전이를 모두 적용해 63%가 틀린 것을 확인하고, 작업 목록을 함께 갱신하도록 바꿨습니다."
tags: [JavaScript, 테스트, 자료구조]
publishedAt: "2026-12-23"
visibility: public
status: published
publish: true
comments: true
thumbnail:
  src: "/assets/react-stale-index-cover.png"
  alt: "a와 b 중 b만 남기도록 했는데 이동과 삭제 명령을 적용한 화면에는 a가 남은 그림"
---

## 들어가며

팀 과제에서 만든 Virtual DOM 엔진을 이어받아, 컴포넌트마다 상태를 갖는 작은 React 런타임으로 확장했습니다. 상태가 바뀌면 이전 화면과 새 화면을 비교하고, 달라진 부분만 명령으로 만들어 실제 DOM에 적용합니다.

이 과정에서 목록을 비교하는 코드에 결함이 있었습니다. `[a, b]`에서 b만 남기도록 상태를 바꾸면 화면에는 a가 남습니다. 오류는 나지 않고, 당시 시험 78개도 모두 통과했습니다.

이 글에서는 명령의 위치가 어긋난 원인과 시험이 이를 놓친 이유, 그리고 수정한 방법을 정리했습니다. 키 4개로 만들 수 있는 목록 전이 4,225개를 모두 적용해 보니 수정 전에는 2,652개(63%)의 최종 화면이 틀렸고, 수정 후에는 모두 맞았습니다.

## 목록 비교가 화면이 되는 과정

목록의 각 항목에는 `key`가 있습니다. 비교 단계는 key로 같은 항목을 찾아 세 가지 명령을 만들고, 적용 단계는 이 명령을 앞에서부터 하나씩 DOM에 실행합니다.

| 명령 | 뜻 |
|---|---|
| `INSERT_CHILD index` | index 위치에 새 항목을 넣음 |
| `MOVE_CHILD from, to` | from 위치의 항목을 to 위치로 옮김 |
| `REMOVE_CHILD index` | index 위치의 항목을 지움 |

명령은 항목의 key가 아니라 위치로 대상을 가리킵니다. 그래서 명령 하나를 실행하면 그 뒤에 있는 명령의 위치도 달라질 수 있습니다.

## 문제 상황: 지워야 할 항목이 남는다

비교 결과를 하나씩 적용하면서 화면의 내용을 출력했습니다.

```text
ab -> b
  MOVE_CHILD 1 0   => ba
  REMOVE_CHILD 0   => a
```

b를 맨 앞으로 옮긴 것까지는 맞습니다. 그다음 `REMOVE_CHILD 0`은 원래 목록에서 a가 있던 자리를 가리키지만, 이동을 마친 목록의 0번은 b입니다.

![수정 전에는 이동한 뒤에 옛 위치 0을 지워 b가 사라지고, 수정 후에는 먼저 0번의 a를 지워 b가 남는 과정](../assets/react-stale-index-steps.png)

화면만 틀리는 것으로 끝나지 않습니다. 런타임이 기억하는 상태에는 b가 남아 있으므로 다음 비교는 "b가 화면에 있다"는 전제에서 시작합니다. 그 뒤로는 b를 바꾸라는 명령이 a에 적용됩니다.

과제의 카드 목록 화면에서는 이 증상이 보이지 않았습니다. 보이는 카드가 바뀔 때마다 부모의 key도 바꿔 목록 전체를 새로 만들고 있어서, 항목을 옮기고 지우는 경로를 지나지 않았기 때문입니다.

## 원인 분석

### 비교하는 동안 바뀌지 않는 기준

위치를 계산하던 코드의 요지입니다.

```js filename=src/core/reconciler/diffChildren.js
newChildren.forEach((newChild, newIndex) => {
  const oldEntry = oldMap.get(getNodeIdentity(newChild, newIndex));
  if (!oldEntry) {
    patches.push(createInsertPatch(parentPath, newIndex, newChild));
    return;
  }
  if (oldEntry.index !== newIndex /* && key가 있음 */) {
    patches.push(createMovePatch(parentPath, oldEntry.index, newIndex, newChild.key));
  }
  /* 자식의 내용 비교 */
});

oldChildren.forEach((oldChild, oldIndex) => {
  if (/* 새 목록에 없음 */) {
    patches.push(createRemovePatch(parentPath, oldIndex));
  }
});
```

`oldEntry.index`와 `oldIndex`는 비교를 시작하기 전 목록의 위치입니다. 앞선 명령이 목록을 바꿔도 이 값은 그대로입니다. 명령을 만드는 쪽은 처음 목록을 기준으로 말하고, 실행하는 쪽은 방금 바뀐 목록을 기준으로 듣고 있었습니다.

적용 단계에는 삭제를 삽입보다 먼저 실행하도록 순서를 바꾸는 보정이 있었습니다. 뒤에서 설명할 전수 비교에서 이동 명령이 없는 전이 805개는 모두 맞았습니다. 이동이 끼면 이 보정으로는 부족합니다.

### 두 번의 오차가 서로 지운 시험

순서를 바꾸는 시험은 이미 있었습니다. `[a, b, c]`를 `[c, a, b]`로 바꾼 뒤 화면의 글자까지 비교하는 시험이고, 수정 전 코드도 통과합니다. 이유를 알기 위해 같은 전이를 단계별로 출력했습니다.

```text
abc -> cab
  MOVE_CHILD 2 0   => cab
  MOVE_CHILD 0 1   => cab
  MOVE_CHILD 1 2   => cab
```

첫 이동으로 화면은 이미 완성되었습니다. 나머지 두 명령은 필요 없는 명령이고 위치도 틀렸습니다. 두 번째 명령은 a를 옮기려 했지만 0번에 있는 것은 c입니다.

그런데 적용 코드는 옮길 항목을 떼어 내기 전에 `to` 위치의 항목을 찾아 그 앞에 넣습니다. 0번을 1번 항목의 앞으로 옮기면 제자리입니다. 틀린 명령이 아무 일도 하지 않아 우연히 정답이 유지되었습니다.

같은 방식의 전이라도 `[a, b, c, d]`에서 a를 맨 뒤로 보내면 결과가 틀립니다.

```text
abcd -> bcda
  MOVE_CHILD 1 0   => bacd
  MOVE_CHILD 2 1   => bcad
  MOVE_CHILD 3 2   => bcda
  MOVE_CHILD 0 3   => cdba
```

### 명령의 종류만 확인하던 시험

비교 단계의 시험은 더 약했습니다. 명령 목록에 이동이 들어 있는지만 확인했습니다.

```js filename=src/tests/reconciler.test.js
const patches = diff(oldVNode, newVNode, { mode: "auto" });

if (!typesOf(patches).includes(PATCH_TYPES.MOVE_CHILD)) {
  throw new Error("Expected auto mode to emit MOVE_CHILD for keyed reorder.");
}
```

이 시험은 위치가 모두 틀려도 통과합니다. 명령 목록은 중간 결과이고, 사용자가 보는 것은 명령을 모두 적용한 화면입니다. 삭제와 이동이 함께 일어나는 전이는 어느 시험에도 없었습니다.

## 해결 방법: 실행될 목록을 함께 따라가기

고칠 수 있는 방법은 세 가지가 있습니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 명령이 위치 대신 key를 가리킴 | 앞 명령의 영향을 받지 않음 | 명령 형식과 적용 코드를 모두 바꿔야 하고, key 없는 항목은 따로 처리 |
| 적용할 때 위치를 보정 | 비교 코드를 유지 | 보정 규칙이 이미 있는 정렬 규칙과 얽힘 |
| 비교할 때 목록의 변화를 함께 계산 | 명령 형식과 적용 코드가 그대로 | 항목마다 현재 위치를 다시 찾는 비용 |

세 번째 방법으로 고쳤습니다. 현재 화면과 같은 순서를 담은 `working` 배열을 두고, 명령을 하나 만들 때마다 배열에도 똑같이 적용합니다.

```js filename=src/core/reconciler/diffChildren.js
const working = oldChildren.map(getNodeIdentity);
for (let i = working.length - 1; i >= 0; i -= 1) {
  if (!nextSet.has(working[i])) {
    patches.push(createRemovePatch(parentPath, i));
    working.splice(i, 1);
  }
}
newChildren.forEach((child, index) => {
  const id = nextIds[index];
  const position = working.indexOf(id);
  if (position < 0) {
    patches.push(createInsertPatch(parentPath, index, child));
    working.splice(index, 0, id);
  } else {
    if (position !== index) {
      patches.push(createMovePatch(parentPath, position, index, child.key));
      working.splice(position, 1);
      working.splice(index, 0, id);
    }
    /* 자식의 내용 비교 */
  }
});
```

삭제는 뒤에서부터 먼저 합니다. 뒤를 지워도 앞의 위치는 변하지 않기 때문입니다. 그다음 새 목록을 앞에서부터 채우므로, index번째를 처리할 때 그 앞은 이미 완성되어 있습니다.

이 순서 덕분에 이동은 항상 뒤에서 앞으로만 일어납니다. 앞에서 우연을 만들었던 "떼어 내기 전에 위치를 찾는" 적용 코드는 뒤에서 앞으로 옮길 때 정확하므로 그대로 두었습니다. 같은 key가 두 번 나오면 결과를 정할 수 없어 `Duplicate sibling key.` 오류를 내도록 했습니다.

수정은 [커밋 5e9a60f](https://github.com/woonyong-choi/lrn-react/commit/5e9a60f126cc1a2f6ad8df31c7db0f5a59fb929e)의 `diffChildren.js`에 있습니다.

## 결과: 모든 전이의 최종 화면 비교

예시 몇 개를 고르면 이번처럼 우연히 맞는 전이를 고를 수 있습니다. 목록이 짧으면 가능한 경우를 전부 실행할 수 있습니다. 키 a, b, c, d로 만들 수 있는 순서 있는 목록은 빈 목록을 포함해 65개이고, 두 목록의 조합은 4,225개입니다. 각 조합의 명령을 시험용 DOM에 실제로 적용하고 최종 글자를 비교했습니다. Node.js 22에서 실행했습니다.

| 전이의 종류 | 경우의 수 | 수정 전 틀림 | 수정 후 틀림 |
|---|---:|---:|---:|
| 순서만 변경 | 749 | 432 | 0 |
| 추가가 있음 | 1,264 | 696 | 0 |
| 삭제가 있음 | 1,264 | 948 | 0 |
| 추가와 삭제가 모두 있음 | 948 | 576 | 0 |
| 합계 | 4,225 | 2,652 | 0 |

수정 전에 예외가 난 경우는 한 번도 없었습니다. 틀린 2,652개 모두 오류 없이 다른 화면을 만들었습니다. 전체 이동 명령도 6,960개에서 3,276개로 줄었습니다. 앞 명령으로 이미 제자리에 온 항목까지 옮기던 명령이 빠진 결과입니다.

같은 커밋에는 상태가 key를 따라가는지 확인하는 시험도 추가했습니다. b와 a의 순서를 바꾼 뒤 a만 남기고, 화면의 글자와 정리 함수의 호출을 확인합니다. 비교 코드만 수정 전으로 되돌리면 전체 83개 중 이 시험 하나가 실패합니다.

## 남은 한계

- 이동 횟수가 최소는 아닙니다. `[a, b, c, d]`에서 a를 맨 뒤로 보낼 때 a를 한 번 옮기면 되지만 지금은 b, c, d를 한 칸씩 세 번 옮깁니다. 움직이지 않아도 되는 가장 긴 부분을 먼저 찾으면 줄일 수 있습니다.
- 항목마다 `indexOf`로 현재 위치를 찾으므로 목록 길이의 제곱에 비례하는 비교가 필요할 수 있습니다. 긴 목록에서의 시간은 측정하지 않았습니다.
- 4,225개 전수 비교는 저장소의 정식 시험에 아직 포함되어 있지 않습니다.

## 마치며

b 대신 a가 남은 이유는 처음 목록의 위치로 만든 명령을 이미 바뀐 목록에 적용했기 때문입니다. 명령을 만드는 쪽이 실행 후의 목록을 함께 갱신하도록 바꾸어 두 기준을 맞췄습니다.

이 일 이후 변환을 여러 단계로 나눈 코드는 중간 결과의 모양이 아니라 마지막 결과로 검사합니다. 입력이 작다면 예시를 고르지 않고 가능한 경우를 모두 실행합니다. 원래의 비교 코드는 팀 과제에서 팀원이 작성했고, 원인 진단과 수정은 과제가 끝난 뒤 [개인 저장소](https://github.com/woonyong-choi/lrn-react)에서 제가 진행했습니다.
