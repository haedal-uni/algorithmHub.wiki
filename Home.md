Welcome to the algorithmHub wiki!

<details><summary>배열 두배 만들기</summary>

[배열 두배 만들기](https://school.programmers.co.kr/learn/courses/30/lessons/120809)

```java
    public int[] solution(int[] num_list) {
        int[] answer = new int[2];

        for(int i = 0; i < num_list.length; i++)
            answer[num_list[i] % 2]++;

        return answer;
    }
```

</details>