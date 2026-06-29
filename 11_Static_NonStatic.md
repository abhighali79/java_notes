# Static and Non-Static Members in Java

---

## In a Class, We Have 3 Members

1. **Variables** — used to store data or values.
2. **Methods** — used to perform operations.
3. **Constructor** — used to initialize variables.

- Variables and methods can be classified into **static** and **non-static**.
- Constructor is always **non-static**.

---

## Class Structure

```java
class class_name {
    // Variable / data members  ─┐ static and non-static
    // Method / function members ─┘
    // Constructor  → non-static
}
```

---

## STATIC

### Definition

Any member of the class declared with the keyword **`static`** is called a **static member** of the class.

### Properties of Static Members

- Static is always **associated with the class**.
- Static is a **single copy** (one copy shared by all objects).
- All static members are stored in the **static pool area**.
- To access static members from one class to another class, use:
  ```java
  Class_name.variable_name();    // or
  Class_name.method_name();
  ```

### Important Note

- We can develop **multiple classes** in a single file.
- Whichever class has the **main method**, that class's name should be the **filename**.
- For each and every class in the file, there will be a corresponding `.class` file.

---

## Examples: Static Methods

### Ex 1: Between Two Classes with Method as Static

```java
class Circle {
    static void area() {
        final double pi = 3.142;
        int r = 5;
        double result = pi * r * r;
        System.out.println("result is" + result);
    }
}

class Tester {
    public static void main(String[] args) {
        Tester.area();
    }
}
```

---

### Ex 2: Between Two Classes with Method as Static with Parameter

```java
class Circle {
    static void area(int r) {
        final double pi = 3.142;
        double result = pi * r * r;
        System.out.println("result is" + result);
    }
}

class Tester {
    public static void main(String[] args) {
        Tester.area(5);
    }
}
```

---

### Ex 3: Between Two Classes with Method as Static with Return Type

```java
class Circle {
    static double area() {
        int r = 5;
        final double pi = 3.142;
        double result = pi * r * r;
        return result;
    }
}

class Tester {
    public static void main(String[] args) {
        double x = Circle.area();
        System.out.println("area is " + x);
    }
}
```

---

## NON-STATIC

### Definition

Any member of the class declared **without** the keyword `static` is called a **Non-static member** of the class.

### Properties of Non-Static Members

- Non-static is always **associated with an object**.
- Non-static is a **multiple copy** (each object gets its own copy).
- All non-static members are stored in **Heap memory**.
- To access non-static members from static context, use:
  ```java
  object.variable_name      // or
  object.method_name
  reference_variable.variable_name    // or
  reference_variable.method_name
  ```

### Syntax to Create an Object

```java
new class_name();
```

**Example:**
```
new Sample();
  ↓        ↓
Operator  Constructor → Object

Left side:  Creates random memory space in the heap memory
Right side: Initializes all non-static members into the heap memory
```

---

## Examples: Non-Static to Static

### Ex 1: Non-Static to Static — Without Parameter and Return Type

```java
class Circle {
    void area() {
        final double pi = 3.142;
        int r = 4;
        double result = pi * r * r;
        System.out.println(result);
    }
    public static void main(String[] args) {
        new Circle().area();
    }
}
```

---

### Ex 2: Non-Static to Static — With Method as Parameter

```java
class Circle {
    void area(int r) {
        final double pi = 3.142;
        double result = pi * r * r;
        System.out.println(result);
    }
    public static void main(String[] args) {
        new Circle().area(4);
    }
}
```

---

### Ex 3: Non-Static to Static — With Method as Return Type

```java
class Circle {
    double area() {
        final double pi = 3.142;
        int r = 4;
        double result = pi * r * r;
        return result;
    }
    public static void main(String[] args) {
        Double z = new Circle().area();
        System.out.println(z);
    }
}
```

---

### Ex 4: Between Two Classes with Method as Non-Static to Static

```java
class Tester {
    static void area() {
        final double pi = 3.142;
        int r = 5;
        double result = pi * r * r;
        System.out.println("result is" + result);
    }
}

class Circle {
    public static void main(String[] args) {
        Tester.area();
    }
}
```

---

## Understanding Why Static and Non-Static

```java
class training {
    int java_mock;
    static String ins_name = "Qspider";

    public static void main ( String [ ] args ) {
        Training t1 = new Training();
        t1.java_mock = 1;
        System.out.println(t1.java_mock);

        Training t2 = new Training();
        t2.java_mock = 2;
        System.out.println(t2.java_mock);

        t2.java_mock = 1;
    }
}
```

- `java_mock` is non-static → each object `t1`, `t2` has its own copy.
- `ins_name` is static → single copy shared by all objects.

---

## Comparison: Static vs Non-Static

| Feature | Static | Non-Static |
|---------|--------|------------|
| Keyword | `static` | No keyword |
| Associated with | Class | Object |
| Copy | Single copy | Multiple copies |
| Storage | Static pool area | Heap memory |
| Access (same class) | Direct | Through object/reference |
| Access (another class) | `ClassName.member` | `object.member` |

---

## Summary

Static members are associated with the class (one copy, stored in static pool area, accessed via class name). Non-static members are associated with objects (multiple copies, stored in heap memory, accessed via object/reference variable). Constructor is always non-static. Variables and methods can be either static or non-static.
