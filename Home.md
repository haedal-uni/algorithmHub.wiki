Welcome to the algorithmHub wiki!

<details><summary>배열 두배 만들기</summary>

```java
    public int[] solution(int[] num_list) {
        int[] answer = new int[2];

        for(int i = 0; i < num_list.length; i++)
            answer[num_list[i] % 2]++;

        return answer;
    }
```
[배열 두배 만들기](https://school.programmers.co.kr/learn/courses/30/lessons/120809)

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