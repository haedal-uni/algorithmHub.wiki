### 제곱근
```java
import java.lang.Math;
Math.sqrt();
```

### 제곱
```java
import java.lang.Math;
Math.pow();
```

### 비트 쉬프트 연산자
x << y : 정수 x의 각 비트를 y만큼 왼쪽으로 이동시킨다. (빈자리는 0으로 채워진다.)

x >> y : 정수 x의 각 비트를 y만큼 오른쪽으로 이동시킨다.              
(빈자리는 정수 a의 최상위 부호비트와 같은 값으로 채워진다.  

x >>> y : 정수 x의 각 비트를 y만큼 오른쪽으로 이동시킨다. (빈자리는 0으로 채워진다.)

2<< 3 은 2를 32비트로 분해한다음 왼쪽으로 3비트를 이동시키는 연산이다.       
비트를 왼쪽으로 3비트 이동할때 맨 왼쪽 3비트는 밀려서 버려지게되고 맨 오른쪽에는 0으로 채워진다.   
2진수로 표현된 2을 왼쪽으로 3칸이동시키면 16이 된다.          
```java
answer = n << t;
```
```java
for(int i=0; i<t; i++){
    answer = answer+answer; 
}
```
*[세균 증식](https://school.programmers.co.kr/learn/courses/30/lessons/120910/solution_groups?language=java) 