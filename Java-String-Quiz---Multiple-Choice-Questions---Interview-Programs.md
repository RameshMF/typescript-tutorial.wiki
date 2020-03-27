# Q1 - Consider the following program:
```java
public class StrEqual {
    public static void main(String[] args) {
        String s1 = "hello";
        String s2 = new String("hello");
        String s3 = "hello";
        if (s1 == s2) {
            System.out.println("s1 and s2 equal");
        } else {
            System.out.println("s1 and s2 not equal");
        }
        if (s1 == s3) {
            System.out.println("s1 and s3 equal");
        } else {
            System.out.println("s1 and s3 not equal");
        }
    }
}
```
Which one of the following options provides the output of this program when executed?
a)
```
s1 and s2 equal
s1 and s3 equal
```
b)
```
s1 and s2 equal
s1 and s3 not equal
```
c)
```
s1 and s2 not equal
s1 and s3 equal
```
d)
```
s1 and s2 not equal
s1 and s3 not equal
```

# Q2 - 

# Answers
## Q1
Answer:
c)
```
s1 and s2 not equal
s1 and s3 equal
```
JVM sets a constant pool in which it stores all the string constants used in the type. If two references are declared with a constant, then both refer to the same constant object. The == operator checks the similarity of objects itself (and not the values in it). Here, the first comparison is between two distinct objects, so we get s1 and s2 not equal. On the other hand, since references of s1 and s3 refer to the same object, we get s1 and s3 equal.