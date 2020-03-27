# 1. Given:
```java
public class App {
    static void doCalc(byte...a) {
        System.out.print("byte...");
    }

    static void doCalc(long a, long b) {
        System.out.print("long, long");
    }

    static void doCalc(Byte s1, Byte s2) {
        System.out.print("Byte, Byte");
    }

    public static void main(String[] args) {
        byte b = 5;
        doCalc(b, b);
    }
}
```
A. byte…

B. long, long

C. Byte, Byte

D. compilation error

## Answer
B. long, long
# 2. Which code fragment correctly assigns a numeric literal?

A) 
```java
byte b1 = b1011;
```
B) 
```java
byte b2 = 1011b;
```
C) 
```java
byte b3 = 0b1001;
```
D) 
```java
byte b4 = 0xb001;
```
## Answer
C) 
```java
byte b3 = 0b1001;
```
# 3. Given the fragment:
```java
public class MathFun {
    public static void main(String[] args) {
        int number1 = 0b0111;
        int number2 = 0111_000;
        System.out.println("Number1: " + number1);
        System.out.println("Number2: " + number1);
    }
}
```
What is the result?

A) 
```
Number1: 7
Number2: 7
```
B) 
```
Number1: 7
Number2: 111_000
```
C)
```
Number1: 0b0111
Number2: 0111000
```
D) Compilation fails

## Answer
A) 
```
Number1: 7
Number2: 7
```
# 4. 