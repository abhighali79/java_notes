# `this` Keyword in Java

---

## Definition

The `this` keyword is used to **point to the current object** whenever the local variable and global variable names are the same, to differentiate between them.

---

## Rules

- `this` keyword should be used only in the **non-static constructor**.
- `this` keyword is the **default reference variable**.

---

## Problem Without `this`

When local and global variable names are the same, ambiguity occurs:

```java
class Demo {
    int a = 10;       // global variable
    void add() {
        int a = 20;   // local variable
        System.out.println(a);        // prints 20 (local)
        System.out.println(this.a);   // prints 10 (global, using 'this')
    }
}
```

---

## Example 1: Initialize Employee Using `this` Keyword

```java
class Employee {
    int emp_id;
    String emp_name;
    double emp_Sal;

    Employee ( int x, String y, double z ) {
        this.emp_id = x;
        this.emp_name = y;
        this.emp_Sal = z;
    }

    public static void main ( String [ ] args ) {
        Employee e1 = new Employee ( 089, "Rakesh", 45000 );
        System.out.println(e1.emp_id);
        System.out.println(e1.emp_name);
        System.out.println(e1.emp_Sal);
    }
}
```

**Here:** `this.emp_id`, `this.emp_name`, `this.emp_Sal` refer to the **global (instance) variables**, while `x`, `y`, `z` are the **local (parameter) variables**.

---

## Example 2: Initialize Student Using `this` Keyword

```java
class Student {
    int std_id;
    String std_name;
    double std_fees;

    Student ( int x, String y, double z ) {
        this.std_id = x;
        this.std_name = y;
        this.std_fees = z;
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

`this` is a reference to the current object. It is used in non-static constructors and methods to differentiate instance variables from local/parameter variables when they share the same name. It is Java's default reference variable pointing to the current object.
