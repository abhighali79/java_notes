# String Class in Java

---

## Definition

**String** is a **final class** which belongs to `java.lang` package.

- It should be imported to each and every package.
- It is **immutable** — means it will not change the state of object.

---

## Why is String Immutable?

When multiple reference variables are pointing to a single object and if one of the reference variables de-references with the current object, it will **not affect other reference variables**. This is why it is immutable.

```
String s1 = "cool";      String s1 = "cool";
String s1 = "cool";      String s1 = "hot";
```

---

## Creating String Objects

String object can be created in **2 ways**:

### 1. String object with `new` operator

```java
String s1 = new String();
String s2 = new String();
```

### 2. String object without `new` operator

```java
String s3 = "hi";
String s4 = "hi";
```

All string objects will be stored in **string pool area** which is under heap memory.

---

## String Pool Area

The string pool area is divided into **2 parts**:

1. **Constant pool area** — All string objects created **without** new operator will be stored here.
2. **Non-constant pool area** — All string objects created **with** new operator will be stored here.

---

## == vs equals() with Strings

```java
package ABC;

public class Tester extends object {
    public static void main (String [ ] args) {
        String s1 = new String ();    // non-constant pool
        String s2 = new String ();    // non-constant pool
        System.out.println (s1 == s2)              // false (different addresses)
        System.out.println ("climax " + s1.equals(s2));   // true (same value)
        String s3 = ("hi");           // constant pool
        String s4 = ("hi");           // constant pool (same object reused)
        System.out.println (s3 == s4)              // true (same address in constant pool)
    }
}
```

---

## Comparison: == Operator vs equals()

| Feature | Comparison Operator (`==`) | `equals()` |
|---------|---------------------------|------------|
| 1 | It is an operator | It is a non-static method of Object class |
| 2 | Operator cannot be overridden | Object can be overridden |
| 3 | It compares address | Compare object values in String class |

---

## Summary

String is a final, immutable class in java.lang. Objects created with `new` go to non-constant pool; without `new` go to constant pool (shared). `==` compares addresses; `equals()` compares values. Immutability ensures that changes by one reference don't affect others pointing to the same string object.
