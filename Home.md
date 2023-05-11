Welcome to the algorithmHub wiki!

#### 다른 사람들의 풀이 중에 신기하거나 이렇게 풀고 싶었는데 못했다거나 괜찮은 방법 등등 모음집

<details><summary>짝수 홀수 개수</summary>

```java
    public int[] solution(int[] num_list) {
        int[] answer = new int[2];

        for(int i = 0; i < num_list.length; i++)
            answer[num_list[i] % 2]++;

        return answer;
    }
```
[짝수 홀수 개수](https://school.programmers.co.kr/learn/courses/30/lessons/120824)

</details>

<br>

<details><summary>삼각형의 완성조건 (1)</summary>

```java
class Solution {
    public int solution(int[] sides) {
        int A = sides[0] + sides[1];
        int B = sides[1] + sides[2];
        int C = sides[0] + sides[2];

        if(A <= sides[2] || B <= sides[0] || C <= sides[1]) return 2;
        else return 1;
    }
}
```

[삼각형의 완성조건 (1)](https://school.programmers.co.kr/learn/courses/30/lessons/120889)

</details>

<br>

<details><summary>중앙값 구하기</summary>

```java
import java.util.Arrays;

class Solution {
    public int solution(int[] array) {
        Arrays.sort(array);
        return array[array.length >> 1];
    }
}
```

[중앙값 구하기](https://school.programmers.co.kr/learn/courses/30/lessons/120811)

</details>

<br>

<details><summary>배열의 유사도</summary> 

처음엔 ==로 작성해서 이게 왜 틀린거지? 싶었는데

문자열에서 ==를 이용하면 같은 객체인지 비교하고 문자열을 비교하지 않는다.

equals 함수를 사용해야한다!

*인텔리제이에선 알아서 바꿔주고 있었나보다,,

```java
import java.util.Objects;
if (Objects.equals(s1[i], s2[j])){
}
```
[배열의 유사도](https://school.programmers.co.kr/learn/courses/30/lessons/120903)             
</details>

<br>

<details><summary>문자 반복 출력하기</summary>  

```java
class Solution {
    public String solution(String my_string, int n) {
        String answer = "";
        String[] str = my_string.split("");
        for(int i=0; i<my_string.length(); i++){
            answer += str[i].repeat(n);
        }
        return answer;
    }
}
```
String의 `.repeat()`로 반복하면 되는구만

[문자 반복 출력하기](https://school.programmers.co.kr/learn/courses/30/lessons/120825)             
</details>

<br>

<details><summary>자릿수 더하기</summary>

while문으로 돌리면 되는데 for문으로 돌려서 String으로 n의 길이 받아와서 돌려버렸다.

while문 안의 로직은 똑같이 작성했으면서 코드를 좀더 길게 작성한게 흠이었다,,

```java
        while(n>0){
            answer+=n%10;
            n/=10;
        }

        return answer;
    }
```

[자릿수 더하기](https://school.programmers.co.kr/learn/courses/30/lessons/120906)             
</details>

<br>

<details><summary>숨어있는 숫자의 덧셈 (1)</summary>

```java
String str = my_string.replaceAll("[^0-9]","");
```
정규식을 알았다면 간단하게 끝났을 것 같다.

정규식 관련 작성된 블로그 : [232. (java/자바) matches 정규식 (RegEx) 사용법 정리 - 특수문자 제거 및 지정 문자 허용](https://kkh0977.tistory.com/1098)

[숨어있는 숫자의 덧셈 (1)](https://school.programmers.co.kr/learn/courses/30/lessons/120851)          
   
</details>

<br>

<details><summary>문자열 뒤집기</summary>
                     
`reverse()`가 떠올랐는데 어떻게 사용하는지 몰랐다.

StringBuilder를 사용하면 reverse를 사용할 수 있다.

```java
class Solution {
    public String solution(String my_string) {
        StringBuilder sb = new StringBuilder();
        sb.append(my_string);
        sb.reverse();

        return sb.toString();
    }
}
```

[문자열 뒤집기](https://school.programmers.co.kr/learn/courses/30/lessons/120822)             

</details>

<br>

<details><summary>모음 제거</summary>

나는 `replace()`로 fora문을 돌렸는데 replaceAll도 있다는 것을 잊지말자..!!
```java
class Solution {
    public String solution(String my_string) {
        String answer = "";

        answer = my_string.replaceAll("[aeiou]", "");

        return answer;
    }
}
```
[모음 제거](https://school.programmers.co.kr/learn/courses/30/lessons/120849) 
            
</details>

<br>

<details><summary>암호 해독</summary>

다른 사람 풀이    
```java
    public String solution(String cipher, int code) {
        String answer = "";
        for(int i=code-1; i<cipher.length(); i+=code){
            answer += cipher.substring(i, i+1);
        }
        return answer;
    }
```

내 풀이      
```java
    public String solution(String cipher, int code) {
        String answer = "";
        for (int i=1; i<(cipher.length()/code)+1; i++){
            answer += cipher.split("")[i*code -1];
        }
        return answer;
    }
```

[암호 해독](https://school.programmers.co.kr/learn/courses/30/lessons/120892)       
      
</details>

<br>

<details><summary>세균 증식</summary>

나는 Math.pow()를 활용했는데 단순히 for문으로 해도 되는 문제였다..!!

```java
    public int solution(int n, int t) {
        for(int i = 0; i < t; i++) {
            n *= 2;
        }
        return n;
    }
```
```java
    public int solution(int n, int t) {
        int answer = 0;

        answer = n << t;

        return answer;
    }
```

[세균 증식](https://school.programmers.co.kr/learn/courses/30/lessons/120910)           
   
</details>

<br>

<details><summary>피자 나눠 먹기(2)</summary>

```java
    public int solution(int n) {
        int answer = 1;

        while(true){
            if(6*answer%n==0) break;
            answer++;
        }

        return answer;
    }
```
[피자 나눠 먹기(2)](https://school.programmers.co.kr/learn/courses/30/lessons/120815)     
        
</details>

<br>

<details><summary>배열 복사</summary>

```java
import java.util.*;

class Solution {
    public int[] solution(int[] num_list, int n) {
        int[] answer = {};
        answer = Arrays.copyOfRange(num_list,0,n);
        return answer;
    }
}
```
Arrays.copyOf(원본배열, 복사할 길이);                       
Arrays.copyOfRange(원본배열, 복사할 시작 인덱스, 복사할 끝 인덱스);      
 
[n 번째 원소까지](https://school.programmers.co.kr/learn/courses/30/lessons/181889)             
</details>

<br>

<details><summary></summary>

[]()             
</details>

<br>

<details><summary></summary>

[]()             
</details>

<br>

<details><summary></summary>

[]()             
</details>

<br>


