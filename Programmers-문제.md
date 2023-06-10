# Lv 2
## 귤 고르기
[귤 고르기](https://school.programmers.co.kr/learn/courses/30/lessons/138476)

#### 초반에 작성한 답
일부 문제에서 시간초과가 뜸
```java
import java.util.*;
class Solution {
    public int solution(int k, int[] tangerine) {
        int num = 0;
        Map<Integer, Integer> map = new HashMap<>() ;
        for(int i=0; i<tangerine.length; i++){
            num = map.getOrDefault(tangerine[i],0);
            map.put(tangerine[i], num+1);  
        }
        int answer = map.size();
        Collection<Integer> values = map.values();
        int maxNum = 0;
        while (true){
            if(k<=0){
                break;
            }
            maxNum = Collections.max(values);
            k -= maxNum;
            values.remove(maxNum);
        }
        return answer - map.size();
    }
}
```
`values()`에서 매번 새로운 Collection을 생성 + `Collections.max()` 를 호출하는 과정에서 시간이 오래 걸리는 것 같다.

#### 통과된 답안
```java
import java.util.*;
class Solution {
    public int solution(int k, int[] tangerine) {
        int num = 0;
        int answer = 0;
        Map<Integer, Integer> map = new HashMap<>() ;
        for(int i=0; i<tangerine.length; i++){
            num = map.getOrDefault(tangerine[i],0);
            map.put(tangerine[i], num+1);  
        }
        
        List<Integer> list = new ArrayList(map.values());
        Collections.sort(list, Collections.reverseOrder());
        for(int i=0;i<list.size();i++){
            k -= list.get(i);
            answer++;
            if(k<=0){
                break;
            }
        }
        return answer;
    }
}
```
정렬된 list에서 순차적으로 값을 가져오는게 더 간단해서 시간 초과가 안뜨는 것 같다.

정렬해서 최댓값을 가져오는 과정에서 시간의 차이가 통과여부를 결정했다.
