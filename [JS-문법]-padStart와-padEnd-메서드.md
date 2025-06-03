Level1 신규 아이디 추천 문제를 풀고 난 뒤, 다른 사람의 풀이를 보며 padEnd라는 메서드를 알게 되었습니다.
```js
 const id = new_id
        //...
        .padEnd(1, 'a')
        //...
```
사용해본적 없는 메서드라서 padEnd에 대해서 정리하고, 이와 함께 padStart 메서드도 함께 정리해보려고 합니다.

## padEnd()
padEnd 설명에 앞서, 먼저 "123"문자열을 포함하여 10자리 까지 *를 추가하려는 상황을 가정해보겠습니다.
이런 상황에서 평소의 저라면 아마 이렇게 구현을 할 것입니다.
```js
const str = "123";

`${str}${'*'.repeat(10 - str.length)}`
```
하지만 padEnd를 쓰면 쉽게 *를 "123"뒤에 추가할 수 있습니다.
```js
str.padEnd(10, "*");
```
단 한줄로 짧고 쉽게 만들 수 있게 되죠! 콘솔로그를 확인해보면 "123*******"이 반환되는 것을 볼 수 있습니다.

padEnd에서 첫번째 매개변수는 targetLength, 두번째 매개변수는 padString으로 [mdn(링크)](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/padEnd#%EB%A7%A4%EA%B0%9C%EB%B3%80%EC%88%98)에서 설명하고 있습니다.

**targetLength**를 위에서 든 예시로 설명한다면, "123"뒤에 "*"을 채워서 표현할 문자열의 길이라고 이해하면 됩니다. 즉, 사용자가 정의한 str 뒤에 padString을 채워서 표현할 문자열의 길이이죠.
이어서 **padString**을 설명한다면, str 뒤에 targetLength만큼 채울 문자열이라고 이해하면 됩니다. 만약 padString이 targetLength 값에 맞지 않을 정도로 길다면 잘려서 반환됩니다. 예를 들어, `"123".padEnd(10, "4567890abc")`라고 했다면 반환되는 값은 "123456789"까지 표현는거죠.

만약, str이 "1234567890"이라거나 "1234567890a"일 때 padEnd(10, "*")를 사용하면 어떻게 될까요?   
둘다 문자열 그대로 반환합니다. targetLength가 str.length보다 작거나 같으면 str이 그대로 반환되죠.

이 외에 다른 예제는 [여기서(링크)](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/padEnd#%EC%98%88%EC%A0%9C) 확인해보세요!

## padStart()
padEnd와 반대로 생각하면 됩니다. padEnd는 뒤에 "*"를 붙였다면 padStart는 "*"를 앞에 붙이는 방식이라고 생각하면 됩니다.
```js
const str = "123";

str.padStart(10, "*");
```
이렇게 하면 "*******123"값이 반환됩니다.
padEnd와 마찬가지로 첫번째 매개변수는 targetLength, 두번째 매개변수는 padString으로 [mdn(링크)](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/padStart#%EB%A7%A4%EA%B0%9C%EB%B3%80%EC%88%98)에서 설명하고 있습니다.

padStart에서도 str이 "1234567890"이라거나 "1234567890a"일 때 padEnd(10, "*")를 사용하면 어떻게 될까요?   
둘다 문자열 그대로 반환합니다. targetLength가 str.length보다 작거나 같으면 str이 그대로 반환되죠. padEnd와 동일한 결과를 보여줍니다.

padStart 예제는 [여기서(링크)](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/padStart#%EA%B8%B0%EB%B3%B8_%EC%98%88%EC%A0%9C) 확인해보세요!