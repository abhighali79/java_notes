# Blocks in Java — SIB & IIB

---

## Overview

There are **two types of blocks** in Java:

1. **Static Initialization Block (SIB)**
2. **Instance Initialization Block (IIB)**

---

## 1. Static Initialization Block (SIB)

### Definition

Any block declared with the keyword **`static`** is called a **Static Initialization Block (SIB)**.

### Properties

- SIB is used to **initialize static members**.
- SIB will get **executed before the main method**.
- We can have **N number of SIBs**; the order of execution is **sequential**.

### Syntax

```java
static {
    // statements
}
```

### Example

```java
class Demo {
    static int a;
    static {
        a = 10;
    }
    public static void main ( String[] args ) {
        System.out.println(a);
    }
}
```

**Output:** `10`

---

## 2. Instance Initialization Block (IIB)

### Definition

Any block declared **without** the keyword `static` is called an **Instance Initialization Block (IIB)**.

### Properties

- IIB is used to **initialize non-static members**.
- IIB will get **executed whenever an object is created**.
- We can have **N number of IIBs**; the order of execution is **sequential**.

### Syntax

```java
{
    // statements
}
```

### Example

```java
class Demo {
    {
        System.out.println(" ----IIB---- ")
    }
    public static void main ( String[] args ) {
        new Demo();
    }
}
```

**Output:**
```
--------IIB------
```

---

## Comparison: SIB vs IIB

| Feature | SIB | IIB |
|---------|-----|-----|
| Keyword | `static` | No keyword |
| Purpose | Initialize static members | Initialize non-static members |
| Execution | Before main method | Whenever an object is created |
| Number allowed | N (sequential) | N (sequential) |

---

## Summary

Java has two initialization blocks: SIB (static keyword, initializes static members, runs before main method) and IIB (no keyword, initializes non-static members, runs when an object is created). Both can appear multiple times and execute in sequential order.
