### 소수점
```java
sb.append(String.format("%.2f\n", z));
```

<br><br><br>

### 제곱근
```java
import java.lang.Math;
Math.sqrt();
```
<br><br><br>

### 제곱
```java
import java.lang.Math;
Math.pow();
```
<br><br><br>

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

<br><br><br>

### 유클리드 호제법
유클리드 호제법은 a>b인 경우에만 만족하기 때문에 a가 b보다 작을 경우 두 수의 값을 바꿔주는 if문 필요

#### 최대공약수
**반복문**
```java
  int gcd(int a, int b) { //최대공약수
    while(b!=0) {
      int r=a%b;
      a=b;
      b=r;
    }
    return a;
  }
```

**재귀함수**
```java
//재귀함수 사용 - 구현이 간단, 코드 간결, 시간 복잡도 O(logN)
int GCD(int a, int b) { //최대공약수 - 재귀함수 사용
    if(a%b ==0) {
        return b;
    }
    return GCD(b, a%b);
}	
```

#### 최소공배수 구하기
두 자연수 A,B의 최대공약수가 G, 최소공배수가 L일때              
A= a*G, B=b*G (a,b는 서로소) 라고 하면              
L=a*b*G              
A*B=L*G              
두개의 식이 성립. 이를 이용한다.              
```java
int lcm(int a, int b) { //최소공배수
    //L=A*B/G
    //0이 아닌 두 수의 곱 / 두 수의 최대 공약수
    return a*b / gcd(a,b);
}
```

[피자 나눠먹기(2)](https://school.programmers.co.kr/learn/courses/30/lessons/120815)
```java
class Solution {
    public int GCD(int num1, int num2) {
        if (num1 % num2 == 0)
            return num2;
        return GCD(num2, num1 % num2);
    }

    public int LCM(int num1, int num2) {
        return num1 * num2 / GCD(num1, num2);
    }

    public int solution(int n) {
        return LCM(n, 6) / 6;
    }
```
<br><br><br>

### 정렬
```java
int[] a = {2, 4 , 3};

Arrays.sort(a);
Arrays.sort(a, Comparator.reverseOrder());
```
```java
List<String> a = new ArrayList<>(); //"C", "A", "B", "a"
Collections.sort(list); // 오름차순 [A, B, C, a]
Collections.sort(list, Collections.reverseOrder()); // 내림차순 [a, C, B, A]
Collections.sort(list, String.CASE_INSENSITIVE_ORDER); // 대소문자 구분없이 오름차순 [a, A, B, C]
Collections.sort(list, Collections.reverseOrder(String.CASE_INSENSITIVE_ORDER)); // 대소문자 구분없이 내림차순 [C, B, a, A]
   
// java 8 이후
// 오름차순으로 정렬
list.sort(Comparator.naturalOrder()); // [A, B, C, a]
 
// 내림차순으로 정렬
list.sort(Comparator.reverseOrder()); // [a, C, B, A]
        
// 대소문자 구분없이 오름차순 정렬
list.sort(String.CASE_INSENSITIVE_ORDER); // [a, A, B, C]
        
// 대소문자 구분없이 내림차순 정렬
list.sort(Collections.reverseOrder(String.CASE_INSENSITIVE_ORDER));  // [C, B, a, A]
```

<br><br><br>

### List
[배열의 원소 삭제하기](https://school.programmers.co.kr/learn/courses/30/lessons/181844)

```java
import java.util.*;
class Solution {
    public int[] solution(int[] arr, int[] delete_list) {
        List<Integer> list = new ArrayList<>();
        for(int i=0; i<arr.length; i++){
            list.add(arr[i]);
        }
        for(int i=0; i<delete_list.length; i++){
            if(list.contains(delete_list[i])){
                list.remove(Integer.valueOf(delete_list[i]));
            }
        }
        int[] answer = new int[list.size()];
        for(int i=0; i<list.size(); i++){
            answer[i] = list.get(i);
        }
        return answer;
    }
}
```

```java
for(int i=0; i<delete_list.length; i++){
    if(list.contains(delete_list[i])){
        list.remove(Integer.valueOf(delete_list[i]));
    }
}
```
list에서 특정 값을 삭제할 때 String은 바로 `remove("값")`을 작성하면 되지만

Integer인 경우 `reomve(delete_list[i])`로 하게 되면 index로 파악을 해버린다.

그래서 `Integer.valueOf()`를 붙여줘서 해당 값이라고 표현하는 것 같다.

<br><br>

`int[][] array = {{1, 2, 3}, {4, 5, 6}};`

<br><br><br>

### 특정 값 개수 세기
반복문을 사용하면 아래와 같이 사용할 것이다.     

```java
int cnt = 0;

for(int i : arr){
	if(i == 1){
    	cnt++;
    }
}

```
그러나 `Collections.frequency` 메서드를 사용하면 아래와 같이 작성할 수 있다.

```java
int cnt = Collections.frequency(Arrays.asList(arr, 1);
```
