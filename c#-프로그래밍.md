## 1. 프로그램 기본 구조
```c#
namespace MyNamespace
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello!");
        }
    }
}
```
 
## 2. 기본 문법

### 01 기본 용어
- **프로그램 구조**: `namespace` → `class` → `Main` 진입점.
- **식/문장**: 식은 값을 만들고, 문장은 끝에 `;`로 종료.
- **식별자/리터럴**: 이름 규칙 준수, 숫자/문자/문자열/불리언 리터럴 구분.

예제
```csharp
namespace Chapter02;

class Program
{
    static void Main()
    {
        System.Console.WriteLine("Hello, C#");
    }
}
```

### 02 출력
- **기본**: `Console.WriteLine(value);`, `Console.Write(value);`.
- **문자열 보간**: `$"이름: {name}, 나이: {age}"` 권장.
- **서식 문자열**: `Console.WriteLine("{0:F2}", d);` (가독성은 보간 > 서식).
- **이스케이프**: `\n`, `\t`, `\"`, `\\`.

예제
```csharp
Console.Write("이름: ");
string name = "Kim";
int age = 20;
Console.WriteLine($"이름: {name}, 나이: {age}");
double d = 3.14159;
Console.WriteLine("{0:F2}", d);
Console.WriteLine("줄바꿈\n탭\t따옴표\"역슬래시\\");
```

### 03 기본 자료형
- **주요 타입**: 정수형 `int`, 실수형 `double`, 문자 `char`, 문자열 `string`, 논리 `bool`.
- **문자/문자열 표기**: `char`는 `'A'`, `string`은 `"ABC"`.
- **값/참조**: 기본형(값 형식), `string`/배열/클래스(참조 형식).
- **주의**: 실수 연산은 이진 부동소수점 오차 존재 → 비교 시 허용오차 사용.

예제
```csharp
int i = 123;
double pi = 3.14;
char ch = 'A';
string s = "ABC";
bool ok = true;
```

### 04 변수
- **선언/초기화**: `int x = 0;` (사용 전 반드시 초기화 권장).
- **이름 규칙**: 의미 있는 소문자 `camelCase` (지역 변수/매개변수).
- **범위(scope)**: 블록 `{ }` 내부에서만 유효.
- **상수**: 변경 불가 `const double Pi = 3.14159;`.

예제
```csharp
const double Pi = 3.14159;
int x = 10;
{
    int y = x + 1;
    Console.WriteLine(y);
}
// Console.WriteLine(y); // 오류: 범위 밖
```

### 05 복합 대입 연산자
- `+=`, `-=`, `*=`, `/=`, `%=`. 문자열 연결도 `+=` 가능(성능 고려 필요).

예제
```csharp
int sum = 0;
sum += 5;   // 5
sum *= 2;   // 10
string msg = "Hi";
msg += " there"; // "Hi there"
```

### 06 증감 연산자
- **전위/후위**: `++x`는 즉시 증가 후 사용, `x++`는 사용 후 증가.
- **주의**: 표현식 안에서 전/후위 섞으면 가독성 저하 → 분리해 작성.

예제
```csharp
int a = 1;
Console.WriteLine(++a); // 2 (증가 후 사용)
int b = 1;
Console.WriteLine(b++); // 1 (사용 후 증가)
Console.WriteLine(b);   // 2
```

### 07 자료형 검사
- **런타임 타입**: `obj.GetType()`.
- **검사**: `is` 패턴 매칭(`if (x is int n) { ... }`).
- **변환 시도**: `as`는 참조형에 사용(실패 시 `null`).

예제
```csharp
object obj = 123;
if (obj is int n)
{
    Console.WriteLine(n + 1);
}

object s2 = "hello";
string? maybe = s2 as string; // 참조형에서만 유효
Console.WriteLine(maybe?.ToUpper());
Console.WriteLine(obj.GetType().Name); // Int32
```

### 08 var 키워드
- **의미**: 지역 변수의 타입을 컴파일러가 추론(정적 타입 유지).
- **규칙**: 반드시 초기화 필요, 모호하면 명시적 타입 사용.
- **권장**: 우변이 타입을 분명히 드러낼 때만 사용.

예제
```csharp
var n = 10;            // int
var text = "hi";       // string
var point = (x: 1, y: 2); // (int x, int y)
// var x; // 오류: 초기화 필요
```

### 09 입력
- **기본**: `string s = Console.ReadLine();` (null 가능성 유의).
- **파싱**: `int.Parse(s)`, `double.Parse(s)` (실패 시 예외).
- **안전 파싱**: `int.TryParse(s, out var n)` → 예외 없이 성공 여부 반환.

예제
```csharp
Console.Write("정수 입력: ");
string? input = Console.ReadLine();
if (int.TryParse(input, out int n))
{
    Console.WriteLine($"n+1 = {n + 1}");
}
else
{
    Console.WriteLine("정수가 아닙니다.");
}
```

### 10 자료형 변환
- **암시적 변환**: 안전한 확대 변환(예: `int → long`, `float → double`).
- **명시적 변환(cast)**: 축소 변환 시 `(int)`, 데이터 손실 가능.
- **문자열 변환**: `ToString()`, `Convert.ToInt32(s)`, `bool.TryParse(s, out var b)`.
- **오버플로우**: `checked`/`unchecked` 문맥으로 감지/무시 제어.

예제
```csharp
long big = 123;         // int -> long (암시적)
int small = (int)3.9;   // 3 (명시적)
Console.WriteLine((1.0/3.0).ToString("F4"));

bool ok = bool.TryParse("true", out bool bVal);
int n2 = Convert.ToInt32("123");

checked
{
    try
    {
        int max = int.MaxValue;
        int overflow = max + 1; // 예외 발생
    }
    catch (OverflowException)
    {
        Console.WriteLine("오버플로우 감지");
    }
}
```

### 요약
- 콘솔 입출력, 기본 타입, 변수/연산자, 타입 검사/변환이 핵심.
- 숫자 변환과 실수 오차, 전/후위 증감 차이, `var`의 용도를 강조.

---

## 3. 제어문 1/2

### 01 if 조건문
- **조건은 bool**: 비교/논리 연산 결과가 `true/false`여야 함.
- **형식**: `if (조건) { /* 실행 */ }` — 한 줄이어도 중괄호 사용 권장.
- **주요 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`, `&&`, `||`, `!`.

예제
```csharp
int score = 85;
if (score >= 80)
{
    Console.WriteLine("B 이상");
}
```

### 02 if else 조건문
- **양자택일**: 조건이 참이면 if 블록, 거짓이면 else 블록.
- **상호 배타적 흐름** 구현에 사용.

예제
```csharp
int n = 3;
if (n % 2 == 0)
{
    Console.WriteLine("짝수");
}
else
{
    Console.WriteLine("홀수");
}
```

### 03 중첩 조건문
- **if 내부에 if**: 복합 조건을 단계적으로 검사.
- **가독성**: 과도한 중첩 대신 가드 절(early return) 고려.

예제
```csharp
int age = 20;
bool hasTicket = true;
if (age >= 19)
{
    if (hasTicket)
    {
        Console.WriteLine("입장 가능");
    }
    else
    {
        Console.WriteLine("티켓 필요");
    }
}
else
{
    Console.WriteLine("미성년자");
}
```

### 04 if else if 조건문
- **다중 분기**: 위에서 아래로 순차 평가, 먼저 맞는 분기에서 종료.
- **순서 중요**: 넓은 조건보다 좁은 조건을 먼저 배치.

예제
```csharp
int score2 = 73;
if (score2 >= 90) Console.WriteLine("A");
else if (score2 >= 80) Console.WriteLine("B");
else if (score2 >= 70) Console.WriteLine("C");
else if (score2 >= 60) Console.WriteLine("D");
else Console.WriteLine("F");
```

### 05 switch 조건문
- **명확한 다중 분기**: 동일 변수를 여러 값과 비교할 때 유용.
- **구문**: `switch (expr) { case 값: ... break; default: ... }`.
- **주의**: 각 `case` 끝에 `break`(혹은 `return`)로 분기 종료.

예제
```csharp
char grade = 'B';
switch (grade)
{
    case 'A':
        Console.WriteLine("탁월");
        break;
    case 'B':
        Console.WriteLine("우수");
        break;
    case 'C':
        Console.WriteLine("보통");
        break;
    default:
        Console.WriteLine("기타");
        break;
}
```

### 06 조건 연산자
- **삼항 연산자**: `조건 ? 값1 : 값2` — 간단한 분기에서 표현식 형태로 사용.
- **가독성 우선**: 복잡해지면 `if/else`로 전환.

예제
```csharp
int temp = 28;
string state = (temp >= 25) ? "더움" : "선선";
Console.WriteLine(state);
```

### 07 함께하는 응용예제
- **예시**: 입력 숫자에 따라 음수/0/양수, 짝/홀, 구간 판정까지 출력.

예제
```csharp
Console.Write("정수 입력: ");
string? s = Console.ReadLine();
if (!int.TryParse(s, out int x))
{
    Console.WriteLine("정수가 아닙니다.");
}
else
{
    // 부호 판정
    if (x > 0) Console.WriteLine("양수");
    else if (x < 0) Console.WriteLine("음수");
    else Console.WriteLine("0");

    // 짝/홀
    Console.WriteLine((x % 2 == 0) ? "짝수" : "홀수");

    // 구간
    if (x >= 100) Console.WriteLine(">= 100");
    else if (x >= 50) Console.WriteLine("50~99");
    else Console.WriteLine("< 50");
}
```

### 요약
- 조건식은 반드시 `bool` 결과여야 하며, 가독성을 위해 중괄호 사용 권장.
- 분기 수가 많으면 `switch`, 간단한 값 선택은 `?:` 사용.
- 조건 순서와 종료(`break/return`)를 명확히 하여 논리 오류 예방.

---

## 4. 제어문 2/2

### 01 반복문과 배열
- **배열 순회 기본**: 인덱스 `0 ~ Length-1` 범위만 접근.
- **for/foreach**로 순회, 인덱스가 필요하면 for, 값만 쓰면 foreach.
- **범위 오류 주의**: 인덱스 범위를 벗어나면 `IndexOutOfRangeException`.

예제
```csharp
int[] numbers = { 10, 20, 30 };
for (int i = 0; i < numbers.Length; i++)
{
    Console.WriteLine($"i={i}, value={numbers[i]}");
}
```

### 02 while 반복문
- **형식**: `while (조건) { ... }` — 조건이 참인 동안 반복.
- **무한 루프 위험**: 조건이 변하도록 내부에서 상태 갱신 필요.

예제
```csharp
int n = 3;
while (n > 0)
{
    Console.WriteLine(n);
    n--; // 상태 갱신 필수
}
```

### 03 do while 반복문
- **최소 1회 실행**: 본문 먼저 실행 후 조건 검사.
- **입력 검증 루프** 등에서 유용.

예제
```csharp
int x;
do
{
    Console.Write("1~9 입력: ");
} while (!int.TryParse(Console.ReadLine(), out x) || x < 1 || x > 9);
Console.WriteLine($"입력: {x}");
```

### 04 for 반복문
- **형식**: `for (초기식; 조건식; 반복식) { ... }` — 가장 흔한 카운터 루프.
- **사용처**: 고정 횟수 반복, 인덱스 기반 순회.

예제
```csharp
int sum = 0;
for (int i = 1; i <= 10; i++)
{
    sum += i;
}
Console.WriteLine(sum); // 55
```

### 05 역 for 반복문
- **감소 반복**: 큰 인덱스에서 작은 인덱스로 역순 순회.
- **문자열/배열 역순 접근** 등에 활용.

예제
```csharp
for (int i = 5; i >= 1; i--)
{
    Console.Write($"{i} ");
}
Console.WriteLine();
```

### 06 foreach 반복문
- **값 중심 순회**: 인덱스 없이 컬렉션 요소를 차례대로 사용.
- **읽기 중심**: 요소 교체/삭제는 컬렉션 타입별 제약 존재 → 인덱스 필요 시 for.

예제
```csharp
string[] names = { "Kim", "Lee", "Park" };
foreach (var name in names)
{
    Console.WriteLine(name);
}
```

### 07 중첩 반복문
- **2중 이상 루프**: 표/패턴 출력, 2차원 데이터 처리에 사용.
- **복잡도 주의**: 중첩이 늘수록 성능 비용 증가(O(n^2) 이상).

예제 (간단 구구단)
```csharp
for (int dan = 2; dan <= 3; dan++)
{
    for (int i = 1; i <= 9; i++)
    {
        Console.WriteLine($"{dan} x {i} = {dan * i}");
    }
}
```

### 08 break 키워드
- **가까운 반복문 즉시 종료**.
- **검색/조건 만족 시 빠른 탈출**에 사용.

예제
```csharp
int[] data = { 3, 7, 9, 4, 2 };
int target = 9;
for (int i = 0; i < data.Length; i++)
{
    if (data[i] == target)
    {
        Console.WriteLine($"found at {i}");
        break; // 루프 종료
    }
}
```

### 09 continue 키워드
- **현재 반복만 건너뛰고 다음 반복으로 진행**.
- **필터링/스킵** 로직에 유용.

예제
```csharp
for (int i = 1; i <= 10; i++)
{
    if (i % 2 == 1) continue; // 홀수 스킵
    Console.Write($"{i} ");   // 2 4 6 8 10
}
Console.WriteLine();
```

### 10 함께하는 응용예제
- **피라미드 출력**: 공백과 별 개수를 중첩 루프로 제어.

예제 (오른쪽 정렬 피라미드)
```csharp
int h = 5;
for (int r = 1; r <= h; r++)
{
    for (int s = 0; s < h - r; s++) Console.Write(' ');
    for (int k = 0; k < r; k++) Console.Write('*');
    Console.WriteLine();
}
```

### 요약
- 반복문의 핵심은 "조건이 변하도록 상태를 갱신"하는 것.
- 인덱스가 필요하면 for, 값 중심이면 foreach, 최소 1회 실행이면 do-while.
- `break`로 조기 종료, `continue`로 건너뛰기 — 무한 루프/성능에 유의.

---



