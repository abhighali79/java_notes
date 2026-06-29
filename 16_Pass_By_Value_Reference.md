# Pass by Value / Pass by Reference in Java

---

## 1. Pass by Value / Call by Value

### Definition

Calling or invoking a method by passing **primitive type of data** is called **call by value** or **pass by value**.

### Example

```java
class Sample {
    static void add ( int a ) {
        System.out.println(a);
    }
    public static void main ( String [ ] args ) {
        int x = 10;
        add ( x );
    }
}
```

**Explanation:**
- `x` is a primitive (`int`), so its **value** (10) is passed to method `add`.
- Changes inside the method do not affect the original variable `x`.

---

## 2. Pass by Reference / Call by Reference

### Definition

Calling or invoking a method by passing **reference variables** (object references) is called **call by reference** or **pass by reference**.

### Example 1

```java
class Sample {
    int y = 80;
    static void cool ( Sample s2 ) {
        System.out.println(s2.y);
    }
    public static void main ( String [ ] args ) {
        Sample s1 = new Sample();
        System.out.println(s1.y);
        cool(s1);
    }
}
```

**Explanation:**
- `s1` is a reference variable pointing to a `Sample` object.
- The reference (object address) is passed to method `cool`.
- Inside `cool`, `s2` points to the same object as `s1`, so changes to `s2.y` would also affect `s1.y`.

---

### Example 2: Amazon–FedEx–Customer Analogy

```java
class Amazon {
    void product() {
        System.out.println("product");
    }
}

class Cust1 {
    static void needproduct ( Amazon a2 ) {
        a2.product();
    }
}

class FedEx {
    public static void main ( String [ ] args ) {
        Amazon a1 = new Amazon();
        Cust1.needproduct(a1);
    }
}
```

**Explanation:**
- `a1` is a reference to an `Amazon` object.
- `a1` is passed to `Cust1.needproduct()` — this is **pass by reference**.
- Inside the method, `a2.product()` is called on the same object.

---

## Comparison: Pass by Value vs Pass by Reference

| Feature | Pass by Value | Pass by Reference |
|---------|---------------|--------------------|
| Data passed | Primitive value (copy) | Object reference (address) |
| Original affected? | No | Yes (if object state changed) |
| Data types | byte, short, int, long, float, double, char, boolean | Objects, Arrays |

---

## Summary

Pass by value passes a copy of a primitive value to a method (original is unaffected). Pass by reference passes the reference/address of an object — the method can modify the object's state. In Java, primitives are always passed by value, and objects are always passed by reference.
