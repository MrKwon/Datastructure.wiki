1. 숫자 입력
```
import java.util.Scanner;
 
class A {
    public static void main(String[] args) {
        Scanner stdIn = new Scanner(System.in);
        stdIn.nextInt();
    }
}
```

2. 기타 입력

| 메서드 | 자료형 | 입력값의 범위 |
|---|---|---|
|``nextBoolean()``|boolean|true or false|
|``nextByte()``|byte|-2^8 ~ 2^8-1|
|``nextShort()``|short|short 범위|
|``nextInt()``|int|int 범위|
|``nextLong()``|long|long 범위|
|``nextFloat()``|float|float 범위|
|``nextDouble()``|double|double 범위|
|``next()``|String|문자열(스페이스, 줄 바꿈 문자로 구분)|
|``nextLine()``|String|문자열 1줄|