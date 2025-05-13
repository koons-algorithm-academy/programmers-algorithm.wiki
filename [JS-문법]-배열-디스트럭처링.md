Level1 달리기 경주 문제를 풀고, 다른 사람 풀이를 보는데 다음과 같은 문법을 사용한 사람을 보았습니다.
```js
[players[index],players[index-1]]=[players[index-1],players[index]];

출처: https://ji-frontdev.tistory.com/31
```
저는 평소에 잘 사용하지 않던 문법이라서 알아보니 **배열 디스트럭처링** 즉, **배열 구조 분해 할당**을 사용한 **값 스왑** 문법이라는 것을 알게 되었습니다.
**배열 구조 분해 할당**이 어떤 것이고, 값 스왑은 어떤 걸 의미하는지 정리해보았습니다.

먼저, `const arr = [1, 3, 5];` 라는 값이 있다고 가정해보겠습니다.

여기에 `const [one, two, three] = arr;`를 하면 어떻게 될까요?
one은 1, two는 3, three는 5라는 값이 저장됩니다. 
기존에 자주 사용하던 객체 구조 분해 할당과 같은 개념입니다. 다만, 배열의 인덱스를 기준으로 값을 추출하고 할당한다는 점이 다릅니다. 그래서 arr에 저장된 순서대로 값이 one, two, three에 할당됩니다. 

이 배열 구조 분해 할당을 통해 우리는 아래 코드를 간단하게 한 줄로 변경할 수 있습니다. 
``` js
const temp = players[index];
players[index] = players[index-1];
players[index-1] = players[index];
```
이렇게 작성하던 코드를 아래와 같이 변경할 수 있어요!
```js
[players[index],players[index-1]]=[players[index-1],players[index]];
```
players[index]에 players[index-1]를, players[index-1]에 players[index]를 저장한다는 의미가 돼죠.
이렇게 작성하면 손쉽게 두 값을 치환할 수 있습니다.

### 참고
https://poiemaweb.com/es6-destructuring   
https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Destructuring