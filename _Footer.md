## java 기본 문법

java의 클래스 생성
java같은 경우는 객체 지향 언어 임으로 모든 코드는 클래스 안에 있어야함
```
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```
* println에서 변수와 문자 구별하는 방법 (+) 사용

## 구구단 프로그래밍


* 반복문

c++랑 같은 포멧 

for문 같은 경우
```
for(int i = 0; i < 10; i++)
```
while문의경우
```
while(i < 10) {
i ++ 
}
```
* java에서 값을 입력받는법
import를 사용
```
import java.util.Scanner;
Scanner scanner = new Scanner(System.in);
int num = scanner.next.Int();
```


* 배열 생성방법
```
int[] array = new int[9];
```