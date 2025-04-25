# 문제 링크
https://school.programmers.co.kr/learn/courses/30/lessons/131128

# 첫번째 접근 방법 - 실패🥲 
1. X와 Y값을 쪼개서 배열로 만들기 ex) "2345" => ["2", "3", "4", "5"]
2. 이중 for문으로 x와 y 배열 원소 중에 일치하는 값이 있으면 result라는 새로운 배열에 저장
3. result 라는 새로운 배열의 길이가 0이면 x와 y 사이에 일치하는 값이 없다는 의미이므로 -1 반환
4. result에 "0"이 저장된 경우, 숫자로 변환시켜준 후 0인지 확인하고 0을 반환
5. 최종 결과값을 반환할 때 내림차순으로 result값을 정렬하고 문자열로 변환한 값을 반환함.

## 코드
```js
function solution(X, Y) {
    let result = [];
    let xArr = Array.from(X);
    let yArr = Array.from(Y);
    
    for (let i=0; i<xArr.length; i++) {
        for (let j=0; j<yArr.length; j++) {
            if (xArr[i] === yArr[j]) {
                result.push(parseInt(xArr[i], 10));
                yArr[j] = null;
                break;
            }
        }
    }
    
    if (result.length === 0) {
        return '-1';
    }
    
    if (parseInt(result.join(''), 10) === 0) {
        return '0';
    }
    
    return result.sort((a,b) => b-a).join('');
}
```

## 첫번째 접근 방법에서 발생한 문제
이중 for문의 시간 복잡도가 n(O^2)이기 때문에 계속 11~15번 테스트 케이스에서 시간 초과 오류가 발생함.

# 두번째 접근 방법 - 성공😄
for문이 한 번만 실행되도록 하고, 원하는 값을 빠르게 찾을 수 있도록 해주는 해시맵 자료구조를 떠올려서 객체에 값을 저장하고 사용하는 방안을 생각함.

1. X와 Y값을 쪼개서 배열로 만들기 ex) "2345" => ["2", "3", "4", "5"]
2. Y배열을 객체로 만듦.
   - Y배열을 객체로 만들 때는 숫자를 key값으로 하고 Value는 해당 key가 Y배열에 몇 개가 존재하는지 표현하는 값으로 사용함.
   - 예를 들면 11235라는 숫자를 객체로 변경했을 때 {"1":2, "2":1, "3":1, "5":1} 라고 표현함.
3. X배열 길이 만큼 한 번만 순회하고, y객체에 x배열 원소 값이 존재하면 새로운 배열인 result에 x배열 원소 값을 저장하고, y객체에 저장된 값을 -1 차감함.
4. result 라는 새로운 배열의 길이가 0이면 x와 y 사이에 일치하는 값이 없다는 의미이므로 -1 반환
5. result에 "0"이 저장된 경우, 숫자로 변환시켜준 후 0인지 확인하고 0을 반환
6. 최종 결과값을 반환할 때 내림차순으로 result값을 정렬하고 문자열로 변환한 값을 반환함.

**=> 이렇게 코드를 작성하니 시간 초과 오류가 발생하지 않음.**

## 코드
```js
function solution(X, Y) {
    let result = [];
    let xArr = Array.from(X);
    let yArr = Array.from(Y);
    const yObj = yArr.reduce((acc, val, index) => {
        if (acc[val]) {
            acc[val] = ++acc[val];
        } else {
          acc[val] = 1;   
        }
  return acc;
}, {});
        
    for (let i=0; i<xArr.length; i++) {
        if (yObj[xArr[i]] > 0) {
            result.push(+xArr[i])
            yObj[xArr[i]] = --yObj[xArr[i]];
        }
    }
    
    if (result.length === 0) {
        return '-1';
    }
    
    if (+result.join('') === 0) {
        return '0';
    }
    
    return result.sort((a,b) => b-a).join('');
}
```
