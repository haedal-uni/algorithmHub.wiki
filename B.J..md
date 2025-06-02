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

### EOF
```java
String line = br.readLine();
if(line == null) break;
```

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
<br><br>

### 동적 계획법(Dynamic Programming)
어떤 주어진 문제를 작은문제로 쪼개서 풀어나감에 있어 반복되는 호출을 줄이는 방법

흔히 동적계획법은 재귀로 많이 설명된다.

크게 동적계획법은 두 가지 방식으로 나뉘는데 재귀(Top-Down) 방식, 반복문(Bottom-Up) 방식이 있다.

재귀 방식은 큰 문제를 하위 문제로 쪼개어 가장 하위의 문제부터 풀어나가는 방법이다. 

다만 다른점이 있다. 동적계획법은 "반복되는 문제는 한 번만 푼다"는 것이 추가된다. 

즉, 쉽게 말하면 이미 풀렸던 값을 재활용한다고 생각하면 쉽다.

그리고 이러한 재활용, 즉 이미 풀린 하위 문제를 다시 풀지 않고 재활용 하는 것을 

메모이제이션(Memoization) 이라고 한다.

배열을 이용하여 해당 배열에 값이 없는 경우는 재귀호출을 하고, 있을 경우는 그 값을 그대로 쓰면 된다.

```java
static int[] arr = new int[size];	// 배열 비어있는 표시는 -1 이라고 가정
 
arr[0] = 0;
arr[1] = 1;
 
int Fib(int N) {
    if(arr[N] == -1) {	// 해당 배열에 값이 없을경우 재귀호출
        arr[N] = Fib(N - 1) + Fib(N - 2);
     }
    return arr[N];
}
```
*반복문은 작은 문제들을 해결해가면서 큰 문제로 합쳐나가는 방식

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
## 그래프 탐색
하나의 정점으로부터 시작하여 차례대로 모든 정점들을 한 번씩 방문하는 것     

ex) 특정 도시에서 다른 도시로 갈 수 있는지 없는지,      
전자 회로에서 특정 단자와 단자가 서로 연결되어 있는지    
    
  | DFS | BFS
-- | -- | --
동작 원리 | 스택 | 큐
구현 방법 | 재귀 함수 또는 스택 자료구조 이용 | 큐 자료구조 이용

DFS - 재귀, stack 자료 구조 활용               

BFS - Queue 자료 구조 활용

<br>

### BFS : 너비 우선 탐색
루트 노드(혹은 다른 임의의 노드)에서 시작해서 인접한 노드를 먼저 탐색하는 방법

시작 정점으로부터 가까운 정점을 먼저 방문하고 멀리 떨어져 있는 정점을 나중에 방문하는 순회 방법이다.

즉, 깊게(deep) 탐색하기 전에 넓게(wide) 탐색하는 것이다.

사용하는 경우: 두 노드 사이의 최단 경로 혹은 임의의 경로를 찾고 싶을 때 이 방법을 선택한다.

- 탐색할 2차원 배열 또는 그래프
- 방문처리를 하기 위한 boolean type 
- Queue 자료 구조

<br>

- BFS는 재귀적으로 동작하지 않는다.                 
- 그래프 탐색의 경우 어떤 노드를 방문했었는지 여부를 반드시 검사 해야 한다.           
- 이를 검사하지 않을 경우 무한루프에 빠질 위험이 있다.              
- BFS는 방문한 노드들을 차례로 저장한 후 꺼낼 수 있는 자료 구조인 큐(Queue)를 사용한다.            
  즉, 선입선출(FIFO) 원칙으로 탐색            
  일반적으로 큐를 이용해서 반복적 형태로 구현하는 것이 가장 잘 동작한다.             

<br>

LinkedList로 작성했더니 시간초과가 되서 ArrayList로 작성했더니 통과가 됐다.    
              
그래서 그 둘의 차이가 엄청 큰가 하고 찾아봤다.                  
`static List<PriorityQueue<Integer>> graph = new ArrayList<>();`

arrayList는 Sequential Access라서 3번쨰 수를 찾으라고 하면 한번에 찾는데            
LinkedList는 random Access라서 0부터 시작해서 찾으니깐 O(n)이 걸리는 것                  
[blog](https://haedal-uni.github.io/posts/Array/#%EB%9E%9C%EB%8D%A4-%EC%A0%91%EA%B7%BC%EA%B3%BC-%EC%88%9C%EC%B0%A8%EC%A0%81-%EC%A0%91%EA%B7%BC)


LinkedList의 경우 index로 접근하면 0부터 시작해서 찾기 때문에                
for문을 사용하면 엄청난 시간적 손실이 나서 시간초과가 난다. (foreach를 사용하면 통과가 된다.)              
             
for문을 사용해서 ArrayList로 작성했더니 통과된건가보다.                          
[Java8로 풀 때 뭔짓을 다 해도 시간초과가 난다면](https://www.acmicpc.net/board/view/111812)   

ArrayList는 순차적으로 요소 추가에서 LinkedList 보다 2배 정도 빠르고           
LinkedList는 중간 요소 삽입에서 ArrayList보다 10배 정도 빠르다고 하니                    
이 문제의 경우 중간에 요소 삽입 없이 인접 리스트 추가만 하면 되는거니              
ArrayList가 LinkedList보다 시간적으로 유리해서 그런 것 같다고 한다.                 

```java
    public static void bfs(int n){
        queue.offer(n);
        visited[n] = count;
        while (!queue.isEmpty()){
            System.out.println("queue : " + queue);
            int x = queue.poll();
            System.out.println(" ");
            System.out.println("x : " + x);
            System.out.println(graph.get(x));
            System.out.println("size : " + graph.get(x).size());
            System.out.println("count : " + count);
            System.out.println(" ");
            for(int i=0; i<graph.get(x).size(); i++){
                int node = graph.get(x).get(i);
                if(visited[node] == 0){
                    count++;
                    visited[node]=count;
                    queue.offer(node);
                }
            }
        }
    }
```
![image](https://user-images.githubusercontent.com/74857364/231470841-6b1b0ebd-9f15-4da2-9166-69545a513e3e.png)

<details><summary>code</summary>

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;
import java.util.Collections;
import java.util.LinkedList;
import java.util.StringTokenizer;

public class Main1 {
    static ArrayList<ArrayList<Integer>> graph = new ArrayList<>();
    static int visited[];
    static int cnt;

    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringBuilder sb = new StringBuilder();
        StringTokenizer st = new StringTokenizer(br.readLine(), " ");

        int n = Integer.parseInt(st.nextToken());
        int m = Integer.parseInt(st.nextToken());
        int r = Integer.parseInt(st.nextToken());

        visited = new int[n + 1];

        for (int i = 0; i < n + 1; i++) {
            graph.add(new ArrayList<>());
        }

        // 리스트에 노드와 연결된 노드번호들을 저장하기
        while (m-- > 0) {
            st = new StringTokenizer(br.readLine(), " ");
            int u = Integer.parseInt(st.nextToken());
            int v = Integer.parseInt(st.nextToken());

            graph.get(u).add(v);
            graph.get(v).add(u);
        }

        // 오름차순 정렬
        for (int i = 1; i < graph.size(); i++) {
            Collections.sort(graph.get(i));
        }

        cnt = 1;
        bfs(r);

        for (int i = 1; i < visited.length; i++) {
            sb.append(visited[i]).append("\n");
        }
        System.out.println(sb);
    }

    private static void bfs(int node) {
        visited[node] = cnt;
        LinkedList<Integer> queue = new LinkedList<>();
        queue.offer(node);

        while (!queue.isEmpty()) {
            int num = queue.poll();
            for (int i = 0; i < graph.get(num).size(); i++) {
                int newNode = graph.get(num).get(i);
                if (visited[newNode] == 0) {
                    cnt++;
                    visited[newNode] = cnt;
                    queue.offer(newNode);
                }
            }
        }
    }
}
```

</details>

<br>


### DFS : 깊이 우선 탐색
깊이 우선 탐색(DFS)는 루트 노드나 임의의 노드에서 시작하여 최대한 깊숙히 들어가서 탐색한 후     
다시 원점으로 돌아가 다른 루트로 탐색하는 방식이다.

즉, 다음 노드로 넘어가기 전에 해당 노드의 분기에 대해 완전 탐색을 하는 방식이다.
 
- 탐색할 2차원 배열 또는 그래프
- 방문처리를 하기 위한 boolean type 
- Stack 자료 구조 또는 재귀 함수

<br>

- 미로 탐색시 한 방향으로 갈 수 있을 때까지 계속 탐색.      
  막다른 곳에 도달하면 막다른 길에 대한 표식을 남기고 가장 가까운 갈림길로 돌아와 다시 탐색을 진행.     
  이러한 방법으로 갈림길을 순차적으로 탐색하여 목적지까지의 경로를 구함.       
- 넓게(Breadth) 탐색하기 전에 깊게(Depth) 탐색함
- 모든 노드를 방문하고자 하는 경우에 사용
- 자기 자신을 호출하는 순환 알고리즘의 형태 (재귀호출)
- 노드 방문 여부를 반드시 검사해야 함.           
  이렇게 하지 않을 경우 무한 루프에 빠질 위험이 있음

<details><summary>code</summary>

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;
import java.util.Collections;
import java.util.StringTokenizer;

public class Main {
    static int cnt;
    static int[] visited;
    static ArrayList<ArrayList<Integer>> graph = new ArrayList<>();

    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringBuilder sb = new StringBuilder();
        StringTokenizer st;

        st = new StringTokenizer(br.readLine(), " ");
        int n = Integer.parseInt(st.nextToken());
        int m = Integer.parseInt(st.nextToken());
        int r = Integer.parseInt(st.nextToken());

        visited = new int[n + 1];

        // 그래프 초기화
        for (int i = 0; i <= n; i++) {
            graph.add(new ArrayList<>());
        }
        // list에 값 저장
        for (int i = 0; i < m; i++) {
            st = new StringTokenizer(br.readLine(), " ");
            int u = Integer.parseInt(st.nextToken());
            int v = Integer.parseInt(st.nextToken());

            graph.get(u).add(v);
            graph.get(v).add(u);
        }

        for (int i = 1; i <= n; i++) {// sort
            Collections.sort(graph.get(i));
        }

        cnt = 1;
        dfs(r);

        for (int i = 1; i < visited.length; i++) {
            sb.append(visited[i]).append("\n");
        }
        System.out.println(sb);
    }

    private static void dfs(int node) {
        visited[node] = cnt;

        for (int i = 0; i < graph.get(node).size(); i++) {
            int newNode = graph.get(node).get(i);

            if (visited[newNode] == 0) {
                cnt++;
                dfs(newNode);
            }
        }
    }
}

```

</details>

<br><br>

### 백트래킹
해를 찾는 도중 해가 아니어서 막히면, 되돌아가서 다시 해를 찾아가는 기법(가지치기)      

→ 모든 가능한 경우의 수 중에서 특정한 조건을 만족하는 경우만 살펴보는 것

중복되는 수를 제외한 모든 경우의 수를 탐색 → 재귀 활용


백트래킹의 방법 중 대표적인 탐색 알고리즘 : DFS       
*DFS는 가능한 모든 경로(후보)를 탐색한다.           
따라서, 불필요할 것 같은 경로를 사전에 차단하거나 하는 등의 행동이 없으므로 경우의 수를 줄이지 못한다.  

*브루트포스 : 모든 경우의 수를 찾아보는 것         
