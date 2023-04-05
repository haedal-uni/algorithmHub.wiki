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
queue.element(); Queue가 비어있으면 NoSuchElementException 에러가 출력
```
