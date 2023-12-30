```py
# 한 단어 입력
A = int(input())



# 한 줄 입력
# input = 54321
print( sum(map(int, input())) ) # 15



# 한 줄 입력 - 구분자, 띄어쓰기 포함
# splits at space
A, B = map(int, input().split())

# splits at comma
A, B = map(int, input().split(','))

print(A + B)



# 두 줄 입력
A = int(input())
B = int(input())

print(A + B)
```
<img src = https://github.com/haedal-uni/algorithmHub/assets/74857364/a29613ad-9128-4f59-8004-56688bf1e64f width="45%">    

<br><br>

### `시퀀스[start:stop:step]`

- start : 시작 인덱스 (생략하면 기본값은 0)    
- stop : 끝 인덱스 (생략하면 기본값은 시퀀스의 길이)
- step : 스텝(간격) 값 (생략하면 기본값은 1)

ex)

`names[::5]`에서는 `::`부분이 간격을 나타낸다.          

`names[1:8:2]`는 1번 인덱스부터 7번 인덱스까지 2번 간격으로 슬라이싱한다.   

<br>

**역순 인덱싱**

```py
name = ['a','b']

name[-1] # 'b' 
```

```py
def solution(my_string, n):
    return my_string[-n:]

def solution(my_string, n):     
    return my_string[len(my_string)-n:]
```
<br><br><br>

실수 → 정수

```py
def solution(flo):
    answer = int (flo)
    return answer
```

<br>

정수 → 문자열
```py
def solution(n):
    return str(n)
```

<br><br><br>

### Python에서는 &&, || 연산자 대신 and, or 사용한다.

contains 대신 if ~ in을 사용하면 될 것 같다.
```py
if 'hello' in 'hello world':
    print('wow')
```

java에서 `lastIndexOf()`가 python에서는 `rindex()`

- `find()` 메서드 - 지정 문자열 처음 위치 (없을 시, -1반환)
- `index()` 메서드 - 지정 문자열 처음 위치 (없을 시, Exception 반환)
- `rfind()` 메서드 - 지정 문자열 끝 위치 (없을 시, -1반환)
- `rindex()` 메서드 - 지정 문자열 끝 위치 (없을 시, Exception 반환)

<br><br><br>

### 문자열을 숫자로 정렬하고 싶을 때
```py
def solution(s):
    answer = s.split(" ")
    answer.sort(key=int)
    return answer[0] + " " + answer[-1]


print(solution("-1 -2 -3 -4"))
```