# Object Class in Java

---

## Definition

**Object class** is the **super most class** in Java.

- Each and every class extends object class.
- Object class belongs to `java.lang` package, which will be imported by default.

---

## Methods of Object Class

| Method | Description |
|--------|-------------|
| `int hashcode()` | Returns unique integer hash based on object address |
| `boolean equals()` | Compares object addresses |
| `Object done()` | — |
| `String toString()` | Returns fully qualified path as string |
| `void notify()` | Wakes up one waiting thread |
| `void notifyAll()` | Wakes up all waiting threads |
| `void wait()` | Makes thread wait |
| `void finalize()` | Called by GC before destroying object |

---

## Java Library Structure

```mermaid
graph TD
    A[JAVA] --> B[LANG]
    A --> C[UTIL]
    A --> D[AWT]
    A --> E[IO]
```

Java library is inbuilt classes and interfaces. Main packages: `java.lang`, `java.util`, `java.awt`, `java.io`.

---

## toString() Method

- `toString` method is a **non-static, non-final** method of Object class.
- It will be **inherited** to each and every class.
- Whenever we print the reference variable, `toString` method will be invoked implicitly, which will return the **fully qualified path** in the form of string.
- Fully qualified path = `package_name.class_name @ hexadecimal_number`

### Example

```java
package poly;

public class Demo extends Object {
    public static void main (String [ ] args) {
        Demo d1 = new Demo ();
        System.out.println(d1.toString());
    }
}
```

---

## hashcode() Method

- `hashcode` method is a **non-static, non-final** method of Object class.
- Hashcode method will be **inherited** to each and every class.
- Whenever we invoke the hashcode method, it will return the **unique integer number** called hash number based on the object address.
- The hash code will be generated using the **hashing algorithm**.
- Signature: `public int hashCode()`
- Hash code method should be invoked **explicitly**.

### Example 1: Default hashcode

```java
public class Demo extends Object {
    public static void main (String [ ] args) {
        Demo d1 = new Demo ();
        System.out.println(d1.hashcode());   // e.g. 12367134
        Demo d2 = new Demo ();
        System.out.println(d2.hashcode());   // e.g. 56732193
    }
}
// o/p → 12367134
//        56732193
```

### Example 2: Overriding hashcode

```java
package poly;

public class Tester extends Object {
    public int hashcode() {
        return 123;
    }
    public static void main (String [ ] args) {
        Tester t1 = new Tester ();
        System.out.println(t1.hashcode());   // 123
    }
}
```

---

## equals() Method

- `equals` method is a **non-static, non-final** method of Object class.
- Equal method will be inherited to each and every class.
- Equal method is used to **compare object addresses**.
- Signature: `public Boolean equals()`
- To compare the address, we use the equal method.

### Example

```java
public class Demo extends Object {
    public static void main (String [ ] args) {
        Demo d1 = new Demo ();
        Demo d2 = new Demo ();
        System.out.println(d1.equals(d2));   // false (different objects)
    }
}
```

---

## Comparison: == (Comparison Operator) vs equals()

| Feature | Comparison Operator (`==`) | equals() |
|---------|--------------------------|----------|
| Type | Operator | Non-static method of Object class |
| Can be overridden? | Cannot be overridden | Can be overridden |
| What it compares | Address | Object values (in String class, overridden to compare values) |

---

## Summary

Object class is the root of the Java class hierarchy — every class implicitly extends it. Key methods: `toString()` (returns fully qualified path, invoked implicitly when printing reference), `hashCode()` (returns unique integer for object), `equals()` (compares object addresses, overridden in String to compare values). Java library packages: lang, util, awt, io.
