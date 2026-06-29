# Reference Variable in Java

---

## Definition

**Reference variable** is a special type of variable used to **store object address**.

- A reference variable can hold either **`null`** or an **object address**.

---

## Reference Variable Declaration

**Syntax:** `class_name reference_variable;`

**Examples:**
```java
int a;
Tester t1;
```

---

## Reference Variable Initialization

**Syntax:** `reference_variable = object;`

**Example:**
```java
t1 = new Tester();
```

---

## Reference Variable Declaration and Initialization

**Syntax:** `class_name reference_variable = object;`  
*(Homogenous type of object creation)*

**Example:**
```
Tester    t1      =      new      Tester();
  ↓        ↓       ↓      ↓           ↓
class_name  ref_var  operator  constructor  → object
```

---

## Example: Using Reference Variable

```java
class Tester {
    void disp() {
        System.out.println("Hii");
    }
    public static void main(String[] args) {
        Tester t1 = new Tester();
        t1.disp();
    }
}
```

---

## Example: Non-Static to Static Through Reference Variable

```java
class Circle {
    void area() {
        final double pi = 3.142;
        int r = 4;
        double result = pi * r * r;
        System.out.println(result);
    }
    public static void main(String[] args) {
        Circle C1 = new Circle();
        C1.area();
    }
}
```

---

## Multiple Reference Variables

**Note:** Multiple objects can be stored in multiple reference variables. If any changes are made to one object, it will **not affect** other objects.

```java
class Demo {
    int a = 10;
    public static void main(String[] args) {
        Demo1 d1 = new Demo1();
        System.out.println(d1);        // Demo1 @ 15db9742

        Demo1 d2 = new Demo1();
        System.out.println(d2);        // Demo2 @ 06d69c
    }
}
```

> **Note:** Whenever we print a reference variable, it prints the **address** (i.e., fully qualified path).
> **Fully qualified path** = `package_name.class_name @ hexadecimal_number`
> **Example:** `non-static.Demo @ 1bcfc76`

---

## Copying Reference Variables

When one reference variable is assigned to another, **both point to the same object**:

```java
class Demo {
    int a = 10;
    public static void main(String[] args) {
        Demo1 d1 = new Demo1();
        Demo1 d2 = d1;          // d2 points to same object as d1
        System.out.println(d1); // Demo1 @ 15db9742
        System.out.println(d2); // Demo1 @ 15db9742 (same address)
    }
}
```

Ref1 ← address ← object  
Ref2 ← (same address as Ref1)

---

## Summary

A reference variable stores object addresses (or `null`). It is declared using `class_name reference_variable;` and initialized using `new`. Printing a reference variable prints its fully qualified path. Multiple reference variables can point to the same object (address copy) or different objects. Changes to one independent object don't affect another.
