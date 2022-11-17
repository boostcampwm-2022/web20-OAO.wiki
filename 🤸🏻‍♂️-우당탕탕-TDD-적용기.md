# TDD, 과연 무엇인가?


# 고민
## 1. TDD를 적용 범위는 어떻게 정할까?
### 기본 정렬 알고리즘
- `기본 정렬 알고리즘`에만 적용하자!
- 정렬조건 당 function 1개 선언을 가정하고, `function 하나 당 하나의 테스트 케이스`를 만든다.

<google-sheets-html-origin>

Category | Type | Task | Description
-- | -- | -- | --
알고리즘(TDD) | 기본 정렬 테스트 | Imminence 정렬 | 다른 조건이 모두 동일하다면, Imminent Todo가 Active된다.
알고리즘(TDD) | 기본 정렬 테스트 | Importance 정렬 | 다른 조건이 모두 동일하다면, Importance가 높은 Todo가 Active된다.
알고리즘(TDD) | 기본 정렬 테스트 | EDF 정렬 | 다른 조건이 모두 동일하고, Deadline이 빠른 Todo가 Active된다.

### 복합 정렬 알고리즘
- 정렬 함수가 제대로 호출되었는지 수준으로만 테스트케이스를 작성한다.
- 복합적인 상황이란, **동적인 변화가 생겼을 때 정렬 기준에 맞게 정렬이 올바르게 적용되었는지 확인**하는 작업이다.
- 이 경우, 정렬 함수가 올바르게 설계되었다면 큰 이상이 없을 것으로 판단되므로, **제한적으로 함수가 호출되었는지 확인**하는 수준으로 테스트한다.

<google-sheets-html-origin>

Category | Type | Task | Description
-- | -- | -- | --
알고리즘 | 복합 | CREATE | Imminent Todo List가 비어 있는 상황에, Imminent Todo를 추가한다. 이 경우, 새로 생성된 Todo가 Active된다.
알고리즘 | 복합 | CREATE | Imminent Todo List에 Todo가 1개 이상인 상황에 Imminent Todo를 추가한다. 이 경우, Imminent Todo List 중 Importance가 가장 높은 Todo가 Active된다.
알고리즘 | 복합 | DELETE + 순서관계 | Imminent Todo List가 비어있고, Distant Todo List의 Todo가 2개 이상일 때 Active Todo를 제거하면 다음 Todo가 Active된다.


### 진행 방식
- Test Code 작성 후 성공 100%되게끔 만들자 
- 처음에는 100% fail
- 한 항목씩 `success`를 늘려나가자구!

## 2. 테스트 코드 작성은 어떤 방식으로 할 것인가?
### 1) TodoList Class 먼저 선언 후 테스트
```
class TodoList {
  sort() {}
  update() {}
  push() {}
  pop() {}
}
```

### 2) 기능 당 함수 하나씩 선언 후 테스트
```
const MANAGE_TODOLIST = {
  sort : () => {},
  update : () => {},
  push : () => {},
  pop : () => {},
};
```
