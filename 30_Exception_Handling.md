# Exception Handling in Java

---

## Definition

An **exception** is an event triggered during the execution of the program which interrupts the execution and stops it abruptly/suddenly. Handling this event by using `try` and `catch` or `throws` is called **Exception Handling** (for smoother execution).

---

## Key Points

- It is an **abnormal statement** which stops the program; to handle it we use `try`, `catch`, or `throws`.
- All abnormal statements should be developed in the **try block** and addressed in the **catch block**.
- We **cannot** develop any statement between `try` and `catch` block.
- Once an exception occurs in the try block, **further statements of the try block will not be executed**.
- For one try block there should be **one mandatory catch block**.
- For one try block we can have **more than one catch block** but only **1 catch block** will get executed.
- Exception class is the **super class** which can address both checked and unchecked exceptions.
- All exception classes belong to `java.lang` package.
- Once the exception is addressed, we **cannot re-address** it — compile time error.
- We can develop `try`, `catch`, `finally` or `try finally`.

---

## Ways to Address an Exception

1. **try and catch**
2. **using throws**

---

## Types of Exceptions

1. **Compile Time Exception** (Checked Exception)
2. **Run Time Exception** (Unchecked Exception)

---

## 1. Compile Time Exception (Checked Exception)

Any exception caught by the **compiler at compile time** is called compile time exception / checked exception.

- All compile time exceptions can be addressed by using `try` and `catch` or `throws`.
- Compile time exceptions should be addressed **at the compile time itself**.
- Can be addressed in 2 ways: **try and catch** / **throws**

### Example: Matrimony Custom Exception

```java
class matrimony {
    static void submit () throws matrimonyexception {
        int age = 18;
        if (age >= 21) {
            System.out.println("happy life ");
        } else {
            throws new matrimonyexception ("invalid age");
        }
    }

    public static void main (String [ ] args) {
        try {
            submit ();
        }
        catch (matrimonyexception e) {
            System.out.println(e.getmessage());
        }
    }
}

class matrimonyexception extends exception {
    String msg;
    matrimonyexception (String msg) {
        this.msg = msg;
    }
    public String getmessage () {
        return msg;
    }
}
```

### Example: Flipkart Custom Exception (flipflipexception)

```java
class flipflipexception extends Exception {
    String msg;
    Flipflipexception (String msg) {
        this.msg = msg;
    }
    public String getmessage () {
        return msg;
    }
}

public class flipkart {
    static void purchase () throws flipflipexception {
        int pant = 4500;
        if (pant >= 5000) {
            System.out.println("great 200 rs discount ");
        } else {
            throws new flipflipexception ("no discount ");
        }
    }

    public static void main (String [ ] args) {
        try {
            purchase ();
        }
        catch (flipflipexception e) {
            System.out.println(e.getmessage());
        }
    }
}
```

---

## 2. Run Time Exception (Unchecked Exception)

Any exception **not caught at compile time** but found at run time is called run time exception / unchecked exception.

- Run time exceptions can be addressed by using `try` and `catch` or `throws`.
- All run time exceptions should be addressed **at the run time itself**.
- Can be addressed in 2 ways: **try and catch** / **throws**

---

## try-catch Syntax Variants

| Variant | Structure |
|---------|-----------|
| 1 | `try { } catch (exception ref) { }` |
| 2 | `try { } catch () { }` |
| 3 | `try { try { } } catch() { } catch() { }` |
| 4 | `try { } finally { }` |
| 5 | `try { } catch() { } finally { }` |

---

## throw Keyword

- Used to **throw the exception** of throwable type.
- It will be written **internally** (inside method body).
- Once exception is addressed, if we try to re-address → **COMPILE TIME ERROR**.
- `throw` can throw only **1 exception object at a time**.
- `throw` is used to **create** the exception.

---

## Exception Handling Examples

### Example 1: ArithmeticException

```java
package exception_topic;
public class Sample {
    public static void main (String [ ] args) {
        try {
            int I = 1 / 10;    // throw new arithmetic exception ("/ zero")
        }
        catch (Arithmetic exception e) {
            System.out.println(" handled ");
        }
    }
}
// o/p → handled
```

### Example 2: NullPointerException

```java
public class Sample {
    public static void main (String [ ] args) {
        Sample s1 = null;
        try {
            System.out.println(s2.hashcode());
        }
        catch (Null pointer exception e)  // reference variables
        {                                  // [it can be any letter but indirectly we use e]
            System.out.println(" handled ");
        }
    }
}
// o/p → handled
```

### Example 3: ArrayIndexOutOfBoundsException

```java
public class Sample {
    public static void main (String [ ] args) {
        int [ ] arr = { 10 , 20 , 30 , 40 };
        try {
            System.out.println(" arr [ 5 ]");
        }
        catch (Array Index out of Bound exception e) {
            System.out.println(" handled ");
        }
    }
}
```

### Example 4: Multiple Catch Blocks

```java
package exception_topic;
public class Sample {
    public static void main (String [ ] args) {
        try {
            int I = 1 / 10;    // throw new arithmetic exception ("/ zero")
        }
        catch (Array Index out of Bound exception e) {
            System.out.println(" handled ");
        }
        catch (Arithmetic exception e) {
            System.out.println(" Addressed ");
        }
    }
}
// o/p → Addressed
```

### Example 5: Exception occurs first — rest of try block won't execute

```java
public class Sample {
    public static void main (String [ ] args) {
        try {
            int I = 1 / 10;                         // Arithmetic exception
            int [ ] arr = { 10 , 20 , 30 , 40 };
            System.out.println(" arr [ 5 ]");        // won't get executed
        }
        catch (Array Index out of Bound exception e) {
            System.out.println(" handled ");         // first exception will get executed
        }
        catch (Arithmetic exception e) {
            System.out.println(" Addressed ");
        }
    }
}
// o/p → Addressed
```

### Example 6: Exception superclass catches all

```java
public class Sample {
    public static void main (String [ ] args) {
        try {
            int I = 1 / 10;
        }
        catch (exception e) {
            System.out.println(" handled ");
        }
        catch (Arithmetic exception e) {
            System.out.println(" Addressed ");
        }
    }
}
// o/p → compile time error because of 2 exceptional cases
```

### Example 7: Multiple catch, Exception superclass last

```java
public class Sample {
    public static void main (String [ ] args) {
        try {
            int I = 1 / 10;
        }
        catch (Array Index out of Bound exception e) {
            System.out.println(" handled ");
        }
        catch (exception e) {
            System.out.println(" Caught ");
        }
    }
}
// o/p → Addressed
```

---

## Finally Block

### Definition

**Finally block** is a block in exception handling which will get executed **mandatorily**, even though the exception is addressed or not addressed.

We can develop finally block in **2 ways**:
1. `try catch finally`
2. `try finally`

> **Real world analogy:** In Amazon 1 rupee sale, too many customers access the server and the server might crash; even though the application crashes, the database connection closing statement should get executed — hence we have to develop `finally` block.

### Example 8: try-catch-finally

```java
public class Sample {
    public static void main (String [ ] args) {
        try {
            int I = 1 / 10;
        }
        catch (Arithmetic exception e) {
            System.out.println(" Caught ");
        }
        finally {
            System.out.println(" I am finally block ");
        }
    }
}
```

---

## Nested try-catch

- `throw` can throw only **1 exception object at a time**.
- `throw` is used to create the exception and it is developed in method body.

---

## Stack Unwinding

If any exception occurs in any method and if it is not addressed, it will **propagate the exception** to the called method, which in turn reaches the main method. If the main method propagates to JVM, and JVM does not have any handler (throw/try and catch), the **stack will get destroyed** — hence it is called **Stack Unwinding**.

---

## Print Stack Trace Method

- It is a **non-static method** of Throwable class, inherited to each and every class.
- It will **print the complete back trace** of the stack where the error message has occurred.
- `System.error` — all the values and variables will be stored.
- Print stack trace will help to **find the root cause**.

### Example: Stack unwinding + printStacktrace

```java
class Demo {
    static void disp4 () {
        int i = 1\10;
    }
    static void disp3 () {
        disp4 ();
    }
    static void disp2() {
        disp3 ();
    }
    static void disp1() {
        disp2 ();
    }
    public static void main (String [ ] args) {
        try {
            disp1 ();
        }
        catch (Arithmetic exception e)  // throw new Arithmetic exception ()
        {
            e.printstacktrace ();        // = new Arithmetic exception ()
        }
    }
}
```

---

## Error

- **Error** is a class which belongs to `java.lang` package.
- Error is occurred due to **system configuration**.

---

## Difference: Error vs Exception

| | Error | Exception |
|--|-------|-----------|
| 1 | Error is unpredictable | Exception is predictable |
| 2 | Error is occurred due to system configuration | Exception is occurred due to mistake done by the programmer |
| 3 | Error can be handled | Exception can be handled |

---

## Difference: throw vs throws

| | throw | throws |
|--|-------|--------|
| 1 | Used to throw the instance of throwable type | Used to propagate the exception from 1 method to the called method |
| 2 | Should be always developed in method body | Should be developed in method declaration |
| 3 | Used to **create** the exception | Used to **propagate** the exception |
| 4 | Can throw only **1 object** at a time | Can propagate **more than 1** exception |

---

## Exception Hierarchy Diagram

```mermaid
graph TD
    A["Throwable\nJava.Lang Throwable"] --> B["Error\nJava.Lang error"]
    A --> C["Exception\nJava.Lang"]
    B --> D["Out of memory error\nStack overflow error\nEtc."]
    C --> E["iOS exception\nsql exception\nfile not found exception\nClass not found exception\nEtc."]
    C --> F["Run time Exception\nJava.Lang runtime exception"]
    F --> G["Arithmetic exception\nNull pointer exception\nIndex out of bounds exception\nIllegal arguments exception\nEtc."]
```

---

## Summary

Exception handling provides smoother program execution. `try` block contains risky code; `catch` handles the exception; `finally` always executes. Types: checked (compile-time, must handle) and unchecked (runtime). `throw` creates and throws one exception; `throws` propagates multiple exceptions. Stack unwinding propagates unhandled exceptions up the call stack. Custom exceptions extend `Exception` class.
