# Constructor in Java

---

## Definition

**Constructor** is a special type of method (special type of member) of the class which is used to **initialize data members**.

---

## Rules for Constructors

1. The **constructor name** should be same as the **class name**.
2. Constructor will **not** have a return type.
3. Constructor will **not** return any value.
4. Constructor is **always non-static**.
5. Whenever an **object is created**, the constructor will get **invoked**.

---

## Syntax

```java
class class_name {
    class_name() {
        ----
        return;
    }
}
```

---

## Types of Constructors

```
              Constructor
             /            \
  Default Constructor    User Defined Constructor
                         /                       \
              Parameterized Constructor    Non-Parameterized Constructor
```

---

## Example 1: Basic Constructor

```java
class Demo {
    Demo() {                     // → constructor
        ----
    }
}
```

---

## Example 2: Constructor Printing a Message

```java
class Sample {
    Sample() {
        System.out.println("hey I am constructor");
        return;
    }
    public static void main ( String [ ] args ) {
        new Sample();
    }
}
```

---

## Example 3: Initialize Variables Through Constructor

```java
class Sample {
    int x;
    Sample ( int y ) {
        x = y;
    }
    public static void main ( String [ ] args ) {
        Sample s1 = new Sample ( 10 );
        System.out.println(s1.x);
    }
}
```

---

## Example 4: Initialize Employee Through Constructor

```java
class Employee {
    int emp_id;
    String emp_name;
    double emp_Sal;

    Employee ( int x, String y, double z ) {
        emp_id = x;
        emp_name = y;
        emp_Sal = z;
    }

    public static void main ( String [ ] args ) {
        Employee e1 = new Employee ( 089, "Rakesh", 45000 );
        System.out.println(e1.emp_id);
        System.out.println(e1.emp_name);
        System.out.println(e1.emp_Sal);
    }
}
```

---

## Example 5: Initialize Student Through Constructor

```java
class Student {
    int std_id;
    String std_name;
    double std_fees;

    Student ( int x, String y, double z ) {
        std_id = x;
        std_name = y;
        std_fees = z;
    }

    public static void main ( String [ ] args ) {
        Student s1 = new Student ( 089, "Rakesh", 45000 );
        System.out.println(s1.std_id);
        System.out.println(s1.std_name);
        System.out.println(s1.std_fees);
    }
}
```

---

## Summary

A constructor is a special member used to initialize data members. Rules: same name as class, no return type, no return value, always non-static, invoked on object creation. Types: Default (auto-provided) and User-defined (Parameterized and Non-Parameterized).
