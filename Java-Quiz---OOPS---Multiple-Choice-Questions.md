# Q1 - Consider the following program:
```java
public class BaseClass {
    private void foo() {
        System.out.println("In BaseClass.foo()");
    }

    void bar() {
        System.out.println("In BaseClass.bar()");
    }

    public static void main(String[] args) {
        BaseClass po = new DerivedClass();
        po.foo(); // BASE_FOO_CALL
        po.bar();
    }
}

class DerivedClass extends BaseClass {
    void foo() {
        System.out.println("In Derived.foo()");
    }

    void bar() {
        System.out.println("In Derived.bar()");
    }
}
```
**Which one of the following options correctly describes the behavior of this program?**

a) 
```
This program results in a compiler error in the line marked with the comment BASE_FOO_CALL.
```
b) This program prints the following:
```
In BaseClass.foo()
In BaseClass.bar()
```
c) This program prints the following:
```
In BaseClass.foo()
In Derived.bar()
```
d) This program prints the following:
```
In Derived.foo()
In Derived.bar()
```
## Answer
Answer:
```
c) This program prints the following:
In BaseClass.foo()
In Derived.bar()
```
Explanation: Since a private method is not visible to any other classes, including its derived classes,it cannot be overridden.



# Q2 - Consider the following program and predict the output:
```java
class Base {
    public void print() {
        System.out.println("Base");
    }
}

class Derived extends Base {
    public void print() {
        System.out.println("Derived");
    }
}

public class Test {
    public static void main(String args[]) {
        Base obj1 = new Derived();
        Base obj2 = (Base) obj1;
        obj1.print();
        obj2.print();
    }
}
```
a) 
```
Derived
Derived
```
b) 
```
Base
Derived
```
c) 
```
Derived
Base
```
d) 
```
Base
Base
```
## Answer
Answer:

a) 
```
Derived
Derived
```
Explanation: The dynamic type of the instance variable obj2 remains the same (i.e., Derived). Thus, when print() is called on obj2, it calls the derived class version of the method.

# Q3 - Consider the following program:
```java
public class Overloaded {
	public static void foo(Integer i) {
		System.out.println("foo(Integer)");
	}

	public static void foo(short i) {
		System.out.println("foo(short)");
	}

	public static void foo(long i) {
		System.out.println("foo(long)");
	}

	public static void foo(int... i) {
		System.out.println("foo(int ...)");
	}

	public static void main(String[] args) {
		foo(10);
	}
}
```
**Which one of the following options correctly describes the output of this program?**
a) foo(Integer)

b) foo(short)

c) foo(long)

d) foo(int ...)

## Answer
Answer:
```
c) foo(long)
```
Explanation: For an integer literal, the JVM matches in the following order: int, long, Integer, int.... In other words, it first looks for an int type parameter; if it is not provided, then it looks for long type; and so on. Here, since the int type parameter is not specified with any overloaded method, it matches with foo(long).
