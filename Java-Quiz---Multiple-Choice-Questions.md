# Consider the following program and predict the output:
```java
public class Test {
    public void print(Integer i) {
        System.out.println("Integer");
    }

    public void print(int i) {
        System.out.println("int");
    }

    public void print(long i) {
        System.out.println("long");
    }

    public static void main(String args[]) {
        Test test = new Test();
        test.print(10);
    }
}
```
a) The program results in a compiler error (“ambiguous overload”).

b) long

c) Integer

d) int

## Answer
Answer:
```
d) int
```
Explanation: If Integer and long types are specified, a literal will match to int. So, the program prints int.
