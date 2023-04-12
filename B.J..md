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
```

### memoization
함수 내에서 자기 자신을 다시 호출하여 작업을 수행하는 재귀 함수를 구현할 때

동일한 계산을 반복해야할 경우가 많다.

피보나치 수를 구하는 재귀 함수 알고리즘의 문제는 중복 호출이 발생한다는 점이다.

이러한 단점을 보완할 수 있는 프로그래밍 기법이 memoization이다.

피보나치 수를 구하는 알고리즘에서 fibo(n)의 값을 계산하고 저장해놓으면 

다음 계산에서 필요할 때 값만 가져와서 사용하면 되므로 실행 시간을 줄일 수 있다.

*동적 계획법 : 큰 문제를 한 번에 해결하기 힘들 때 작은 여러 개의 문제로 나누어서 푸는 기법           
동적 프로그래밍 기법 중 하나인 메모이제이션(Memoization)       
```java
static long fibo(int N) {
    // 재귀 시간 복잡도 : O(2^N)
    if (N <= 1) {
        return N;
    } else {
        return fibo(N - 1) + fibo(N - 2);
    }
}

// 메모이제이션 시간 복잡 O(N)
static long[] arr = new long[51]; // 저장해둘 배열 선언
static long fiboMemoization(int N) {
    if (N <= 1) {
        return N;
    } else if (arr[N] != 0) { // 한 번 이상 구한 것은 바로 저장된 값 리턴
        return arr[N];
    } else {
        return arr[N] = fiboMemoization(N - 1) + fiboMemoization(N - 2);
    }
}
```
<br><br>

### factorial
```java
// 팩토리얼
public static int factorial(int n) {
    if (n==0) {
        return 1;
    } else {
        return n * factorial(n-1);
    }
```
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
<br><br>

### BFS : 너비 우선 탐색

- 탐색할 2차원 배열 또는 그래프
- 방문처리를 하기 위한 boolean type 
- Queue 자료 구조

<br>

### DFS : 깊이 우선 탐색
- 탐색할 2차원 배열 또는 그래프
- 방문처리를 하기 위한 boolean type 
- Stack 자료 구조 또는 재귀 함수

  | DFS | BFS
-- | -- | --
동작 원리 | 스택 | 큐
구현 방법 | 재귀 함수 또는 스택 자료구조 이용 | 큐 자료구조 이용

DFS - 재귀, stack 자료 구조 활용               

BFS - Queue 자료 구조 활용
 