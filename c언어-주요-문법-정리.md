C언어는 강력하고 널리 사용되는 프로그래밍 언어로, 많은 시스템과 응용 프로그램에서 활용됩니다. C언어의 주요 문법 요소를 정리해 드리겠습니다.

### 1. **기본 구조**
```c
#include <stdio.h>

int main() {
    // 프로그램 시작 지점
    printf("Hello, World!\n");
    return 0;
}
```
- `#include <stdio.h>`: 표준 입출력 라이브러리를 포함시킵니다.
- `int main()`: 프로그램 실행의 시작점을 나타냅니다.
- `return 0`: 프로그램이 정상적으로 종료되었음을 나타냅니다.

### 2. **변수 선언**
변수를 사용하기 전에 반드시 선언해야 합니다.
```c
int x;  // 정수형 변수 x 선언
float y;  // 실수형 변수 y 선언
char z;  // 문자형 변수 z 선언
```

### 3. **자료형**
C언어는 다양한 자료형을 제공합니다:
- `int`: 정수형
- `float`: 단정도 실수형
- `double`: 배정도 실수형
- `char`: 문자형
- `void`: 반환값이 없는 함수에서 사용

### 4. **입력과 출력**
입력은 `scanf()`, 출력은 `printf()`로 처리합니다.
```c
int num;
scanf("%d", &num);  // 정수 입력
printf("입력된 숫자: %d\n", num);  // 정수 출력
```

### 5. **연산자**
- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
- **비교 연산자**: `==`, `!=`, `>`, `<`, `>=`, `<=`
- **논리 연산자**: `&&` (AND), `||` (OR), `!` (NOT)
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`
- **증감 연산자**: `++`, `--`

### 6. **조건문**
- `if`, `else if`, `else`
```c
if (x > 0) {
    printf("x는 양수입니다.\n");
} else if (x == 0) {
    printf("x는 0입니다.\n");
} else {
    printf("x는 음수입니다.\n");
}
```

### 7. **반복문**
- `for`, `while`, `do-while`
```c
// for문 예시
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}

// while문 예시
int i = 0;
while (i < 5) {
    printf("%d\n", i);
    i++;
}

// do-while문 예시
int j = 0;
do {
    printf("%d\n", j);
    j++;
} while (j < 5);
```

### 8. **배열**
배열은 동일한 자료형의 데이터를 연속적으로 저장하는 자료구조입니다.
```c
int arr[5] = {1, 2, 3, 4, 5};  // 정수형 배열 선언 및 초기화
printf("%d\n", arr[0]);  // 배열의 첫 번째 요소 출력
```

### 9. **포인터**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.
```c
int a = 10;
int *ptr = &a;  // a의 주소를 ptr에 저장
printf("%d\n", *ptr);  // ptr이 가리키는 값 출력 (즉, a의 값)
```

### 10. **함수**
C언어에서는 함수가 중요한 역할을 하며, 함수는 선언 후 호출됩니다.
```c
#include <stdio.h>

int add(int x, int y) {
    return x + y;
}

int main() {
    int result = add(3, 5);
    printf("결과: %d\n", result);
    return 0;
}
```
- 함수의 선언은 `반환형 함수명(매개변수)` 형식입니다.

### 11. **구조체 (struct)**
구조체는 다양한 자료형을 하나로 묶는 사용자 정의 자료형입니다.
```c
struct Person {
    char name[20];
    int age;
};

int main() {
    struct Person p1 = {"Alice", 25};
    printf("%s의 나이는 %d입니다.\n", p1.name, p1.age);
    return 0;
}
```

### 12. **파일 입출력**
C언어에서는 파일을 열고 읽거나 쓰는 작업을 할 수 있습니다.
```c
#include <stdio.h>

int main() {
    FILE *file = fopen("example.txt", "w");
    if (file != NULL) {
        fprintf(file, "Hello, file!\n");
        fclose(file);
    }
    return 0;
}
```
- `fopen()`: 파일을 여는 함수
- `fprintf()`: 파일에 데이터를 쓰는 함수
- `fclose()`: 파일을 닫는 함수

### 13. **메모리 관리**
동적 메모리 할당은 `malloc()`, `calloc()`, `free()`로 처리합니다.
```c
int *ptr = (int *)malloc(sizeof(int) * 5);  // 메모리 할당
if (ptr != NULL) {
    ptr[0] = 10;  // 할당된 메모리에 값 대입
    free(ptr);  // 할당된 메모리 해제
}
```

### 14. **전처리기 지시문**
전처리기 지시문은 컴파일 전에 실행되는 명령어들입니다.
- `#define`: 매크로 정의
- `#include`: 헤더 파일 포함
- `#ifdef`, `#endif`: 조건부 컴파일

```c
#define PI 3.14  // 매크로 정의
printf("PI의 값: %f\n", PI);
```

이러한 주요 문법들은 C언어 프로그래밍에서 빈번하게 사용되며, 이를 바탕으로 다양한 응용 프로그램을 개발할 수 있습니다.