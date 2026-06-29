# Methods in Java

---

## Definition

**Method** is a block of statements which will get executed whenever it is called or invoked.

---

## Syntax

```
Access_Specifier   Modifier    Return_Type   Method_Name   (Arguments)
   public           static         void        identifier    [optional]
   private         non-static       int
   protected                      double
   package/default               char, String
                                float, Boolean, class type
```

---

## Syntax for Arguments

```java
Datatype variable_name
```

**Examples:**
```java
(int a;)
(int a, double b;)
```

---

## Types of Methods

### 1. Method Without Parameter and Without Return Type

**Example: Program to calculate area of circle**

```java
class Circle {
    static void area() {
        final double pi = 3.142;
        int r = 4;
        double result = pi * r * r;
        System.out.println(result);
    }
    public static void main(String[] args) {
        area();
    }
}
```

---

### 2. Method With Parameter

Whenever we want to give **input** for the method, we should use a method with a parameter.

**Example:**
```java
class Circle {
    static void area(int r) {
        final double pi = 3.142;
        double result = pi * r * r;
        System.out.println(result);
    }
    public static void main(String[] args) {
        area(6);
    }
}
```

---

### 3. Method With Return Type

Whenever we want the **result for further operation**, we should use a method with return type.

**Example:**
```java
class Circle {
    static double area() {
        int r = 5;
        final double pi = 3.142;
        double result = pi * r * r;
        return result;
    }
    public static void main(String[] args) {
        double x = area();
        System.out.println("area is " + x);
    }
}
```

---

## Final Variable

Any variable declared with the keyword `final` is called a **final variable**.

- A final variable **cannot** be changed after initialization.

**Example:**
```java
class Circle {
    static void area() {
        final double pi = 3.142;
        int r = 4;
        double result = pi * r * r;
        System.out.println(result);
    }
    public static void main(String[] args) {
        area();
    }
}
```

---

## Method Access Specifiers

| Access Specifier | Scope |
|-----------------|-------|
| `public` | Accessible from anywhere |
| `private` | Accessible only within the class |
| `protected` | Accessible within class and subclasses |
| `package / default` | Accessible within the package |

---

## Important Notes

- `System.out.println(1/2);` → `0` (integer division)
- `System.out.println(1/2.0);` → `0.5` (decimal division)

---

## Summary

A method is a block of statements executed when called. Methods can be: without parameter/return type, with parameter, or with return type. Method syntax includes: access specifier, modifier, return type, method name, and optional arguments. `final` variables cannot be reassigned after declaration.
