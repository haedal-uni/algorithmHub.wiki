### BufferedReader
- Enter만 경계로 인식
- String으로만 data 인식

<br>

#### 공백을 포함하는 경우의 Int 형
**1.** StringTokenizer 이용(Default = " ")
```java
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
StringTokenizer st = new StringTokenizer(br.readLine(), " ");
int a = Integer.parseInt(st.nextToken());
```
<br>

**2.** String.split()
```java
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
String s = br.readLine();
String arr[] = s.split(" ");

int a = Integer.parseInt(arr[0]);
```
<br><br>

### BufferWriter
```java
BufferedWriter br = new BufferedWriter(new OutputStreamWriter(System.out));

for (int i=0; i<a; i++){
    bw.write(i +"\n")
}

bw.flush(); // 남아있는 데이터 모두 출력
bw.close(); //stream 닫기
```
BufferedWriter를 통해 선언 후, System.out.println()이 아닌 bw.write()를 출력

<br><br>

### Stack
```java
Stack<Integer> s = new Stack<>();
s.push(i); // 스택의 값 넣기
s.pop(); // 스택의 가장 위의 값 빼고 출력하기 
s.size(); // 스택의 크기
s.peek(); // 스택의 가장 위의 값 조회
```
[Stack 관련 다양한 풀이 blog](https://st-lab.tistory.com/177)           

<br><br>

### Queue
```java
Queue<Integer> queue = new LinkedList<>();
   
// 값 넣기
queue.offer(i);
queue.add(i); // 큐가 꽉 차서 추가할 수 없는 경우에는 IllegalStateException 에러가 출력

// 삭제(큐 맨 앞에 있는 값 반환 후 삭제)
queue.poll(); // 큐가 비어있으면 null을 반환
queue.remove(); // 큐가 비어있으면 NoSuchElementException 에러 발생 

queue.clear(); // 큐 비우기 

// 검사(큐의 맨 앞에 있는 값 반환)
queue.peek(); // 비어있을 경우 null 반환
queue.element(); // Queue가 비어있으면 NoSuchElementException 에러가 출력
```
[큐 2 문제 관련 다양한 풀이 blog](https://st-lab.tistory.com/186)            
[요세푸스 문제 관련 다양한 풀이 blog](https://st-lab.tistory.com/197)            

<br><br>

### Heap
```java
import java.util.PriorityQueue; //import

//정수형 priorityQueue 선언 (우선순위가 낮은 숫자 순) 최소힙
PriorityQueue<Integer> priorityQueue = new PriorityQueue<>();

//정수형 priorityQueue 선언 (우선순위가 높은 숫자 순) 최대힙
PriorityQueue<Integer> priorityQueue = new PriorityQueue<>(Collections.reverseOrder());
```

```java
priorityQueue.add(1);     // priorityQueue 값 1 추가
priorityQueue.offer(2);   // priorityQueue 값 2 추가

priorityQueue.poll();       // priorityQueue에 첫번째 값을 반환하고 제거 비어있다면 null
priorityQueue.remove();     // priorityQueue에 첫번째 값 제거. 비어있으면 에러
priorityQueue.clear();      // priorityQueue에 초기화


// 첫번째 값을 반환만 하고 제거 하지는 않는다.
priorityQueue.peek();       // 비어있다면 null을 반환
priorityQueue.element();       // 비어있으면 예외 발생
```
<br><br>

### 재귀 함수(Recursion)
```java
// 피보나치 수열 f(N) = f(N - 1) + f(N - 2)
public static int fibonacci(int n) {
    if (n<2) {
        return n;
    } else {
        return fibonacci(n-1) + fibonacci(n-2);
    }
}

// 팩토리얼
public static int factorial(int n) {
    if (n==0) {
        return 1;
    } else {
        return n * factorial(n-1);
    }
```
### factorial
return 값을 int로 설정하고 20을 실행시켰더니 음수가 나왔다.

[검색](https://cloudstudying.kr/questions/338)을 해보니 

int형 변수의 표현 범위는 한정적인데 팩토리얼의 값이 너무 큰 경우,

int 변수가 나타낼 수 있는 한계치를 넘어서게 된다. 

이때 음수 또는 0이 나오게 되며 이러한 현상을 오버플로우(overflow)라고 한다.

그래서 Long으로 수정을 했다.
```java
public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.println(factorial(Integer.parseInt(br.readLine())));
    }
    public static Long factorial(int n){
        if (n<2){
            return 1L;
        }else{
            return n*factorial(n-1);
        }
    }
}
```
