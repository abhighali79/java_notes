# Inheritance in Java

---

## Definition

Inheriting the property from one class to another class is called **Inheritance**.

- It is also called an **"is-a" relationship**.
- We go for inheritance for **code reusability**.
- Keyword used: **`extends`**

---

## Types of Inheritance

In Inheritance, we have **5 types**:

1. Single Level Inheritance
2. Multi-Level Inheritance
3. Hierarchical Inheritance
4. Multiple Inheritance
5. Hybrid Inheritance

---

## 1. Single Level Inheritance

A subclass inheriting the properties from **only one super class** is called **single level inheritance**.

```
+-------------------+           +-------------------+
|      DEMO ©       |           |     Sample ©      |
|-------------------|  ◄──────  |-------------------|
|     Int a         |           |   Void : disp()   |
+-------------------+           +-------------------+
↑ Parent / Super / base class     ↑ child / Sub / Derived class
```

**Example:**
```java
class Demo {
    int a = 10;
}

class Sample extends Demo {
    void disp() {
        System.out.println ( " hello " );
    }
}

class Mainclass {
    public static void main ( String [ ] args ) {
        Sample s1 = new Sample  ( );
        s1.disp();
        System.out.println ( s1.a );
    }
}
```

---

## 2. Multi-Level Inheritance

A subclass inheriting the properties from its super class, and that super class inheriting the properties from its super class, is called **multi-level inheritance**.

```mermaid
graph TD
    A["Tester ©\nInt : x"] --> B["Sample ©\nVoid add()"]
    B --> C["Demo ©\nVoid : disp()"]
```

**Example:**
```java
class Tester {
    int y = 10;
}

class Sample extends Tester {
    void add() {
        System.out.println ( " hi " );
    }
}

class Demo extends Sample {
    void disp() {
        System.out.println ( " hello " );
    }
}

class Mainclass {
    public static void main ( String [ ] args ) {
        Demo d1 = new Demo ( );
        d1.disp();
        d1.add();
        System.out.println ( d1.a );
    }
}
```

---

## 3. Hierarchical Inheritance

**Multiple subclasses** inheriting the properties from only **one super class** (common super class) is called **Hierarchical Inheritance**.

```mermaid
graph TD
    A["Tester ©\nInt : x"] --> B["Sample ©\nVoid add()"]
    A --> C["Demo ©\nVoid : disp()"]
```

**Example:**
```java
class Tester {
    int y = 10;
}

class Demo extends Tester {
    void add() {
        System.out.println ( " hi " );
    }
}

class Sample extends Tester {
    void add() {
        System.out.println ( " hi " );
    }
}

class Mainclass {
    public static void main ( String [ ] args ) {
        System.out.println ( "Demo object" );
        Demo d3 = new Demo ( );
    }
}
```

---

## 4. Multiple Inheritance

A subclass inheriting the properties from **multiple super classes** is called **Multiple Inheritance**.

```mermaid
graph TD
    A["Sample ©\nVoid add()"] --> C["Tester ©\nInt : x"]
    B["Demo ©\nVoid : disp()"] --> C
```

> **Note:** Java does NOT support Multiple Inheritance through classes. It can be achieved through **Interfaces**.

---

## 5. Hybrid Inheritance

A **combination** of single level, multi-level, and hierarchical inheritance is called **Hybrid Inheritance**.

```mermaid
graph TD
    A["Tester 4 ©\nInt : x"] --> B["Demo 4 ©\nVoid : add()"]
    B --> C["Sample 4 ©\nVoid : disp()"]
    A --> D["Sample 6 ©\nInt : x"]
```

---

## Important Notes

1. We can **inherit only non-static members**.
2. **Constructor cannot be inherited**.
3. Variables and methods can be declared as **final**.
4. Constructor **cannot** be declared as final.

---

## Summary

Inheritance allows a subclass to acquire the properties and behaviours of a superclass. Java supports single, multi-level, hierarchical, and hybrid inheritance. Multiple inheritance through classes is not supported (use interfaces). The keyword is `extends`. It promotes code reusability.
