# Composition / Aggregation in Java

---

## Definition

**A class having an object of another class** is called **Composition**.

It is also called a **"has-a" relationship**.

---

## Class Diagram

A **class diagram** is a pictorial representation to represent the members of a class.

```
+-------------------+                    +-------------------+
|      Tester       |   Has a            |      Sample       |
|-------------------|  relationship ←    |-------------------|
|  void : add()     |                    |  Tester : t1      |
+-------------------+                    +-------------------+
```

---

## Example: Composition

```java
class Tester {
    void add() {
        System.out.println("hii");
    }
}

class Sample {
    public static void main ( String[] args ) {
        Tester t1 = new Tester();
        t1.add();
    }
}
```

**Explanation:**
- `Sample` class has an object `t1` of class `Tester`.
- This is a **has-a relationship**: Sample HAS A Tester.

---

## Example: Pass by Reference (Composition in Action)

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
- `FedEx` creates an `Amazon` object `a1`.
- `Cust1.needproduct(a1)` passes the object reference to another class — this is **pass by reference**.
- Inside `needproduct`, `a2.product()` calls the method on the passed object.

---

## Summary

Composition (Aggregation) is when one class holds an object of another class — a "has-a" relationship. Class diagrams visually represent this relationship. Composition enables code reuse and models real-world relationships between objects.
