# Constructor Overloading & super/this Calling Statements

---

## Constructor Overloading

**Developing multiple constructors within the class but with variation in argument list** is called **constructor overloading**.

### Variation in Argument List Means:
1. Variation in the **datatype**.
2. Variation in the **length** of the arguments.
3. Variation in the **order of occurrence** of arguments.

---

## This Calling Statement

**Used to call from one constructor to another constructor within the class.**

### Rules:
1. This calling statement should be the **first statement** inside the constructor.
2. It is used only in the case of **constructor overloading**.
3. We can develop **2 this calling statements** in a single constructor.

### Example: Constructor Overloading with `this()` calling

```java
class Demo {
    Demo (int a) {
        System.out.println(a);
    }
    Demo (String b) {
        this(10);                   // calls Demo(int a)
        System.out.println(b);
    }
    Demo (int x, String y) {
        this("cool");               // calls Demo(String b)
        System.out.println(x + " " + y);
    }
    Demo (String y, int x) {
        this(10, "hello");          // calls Demo(int x, String y)
        System.out.println(y + " " + x);
    }
}

class Mainclass {
    public static void main (String [ ] args) {
        new Demo ("hi", 126);
    }
}
// o/p → 10  cool  10 hello  hi 126
```

---

## Super Calling Statement

**Used to call from the subclass constructor to the immediate superclass constructor.**

### Rules:
1. Super calling statement should be the **first statement** inside the constructor.
2. It is used only in the case of **inheritance**.
3. Super calling can be written **implicitly or explicitly**.

### Example 1: Explicit super() call

```java
class Demo {
    Demo (String a) {
        System.out.println("hahaha");
    }
}

class Tester extends Demo {
    Tester (double y) {
        super("hi");               // explicit super call
        System.out.println("cool");
    }
}

class Sample extends Tester {
    Sample (int a) {
        super(10.56);              // explicit super call
        System.out.println("hii");
    }
}

class Mainclass {
    public static void main (String [ ] args) {
        new Sample(10);
    }
}
// o/p → hahaha   cool   cool   hi   10
```

---

### Example 2: Implicit super() call (default constructor chain)

```java
class Demo {
    Demo () {
        System.out.println("cool");
    }
}

class Tester extends Demo {
    // default constructor will be created — implicitly calls super()
}

class Sample extends Tester {
    Sample () {
        System.out.println("hii");
    }
}

class Mainclass {
    public static void main (String [ ] args) {
        new Sample();
    }
}
// o/p → cool  hi
```

---

## Why Multiple Inheritance is NOT Possible Through Classes in Java

1. We **cannot** develop 2 super calling statements in the subclass constructor because the super calling statement should be the first inherited.
2. Due to the **diamond problem** — each and every class extends Object class; the sub-most class would have ambiguity (confusion) about which superclass it should inherit from.

### We CAN Achieve Multiple Inheritance Through Interface

- Interface does **not** support constructor → hence we don't develop 2 super calling statements in the subclass constructor.
- Interface does **not** extend any class → interface itself is a super-most type → hence there will be **no diamond problem**.

### Class Diagram: Class + Interface Multiple Inheritance

```
+------------------+         +------------------+
|     Demo ©       |         |    Tester (I)     |
|     Int x        |         |  Void : disp()    |
+------------------+         +------------------+
         ▲                           ▲
         └──────────┬────────────────┘
                    │
           +------------------+
           |    Sample ©      |
           +------------------+
```

```java
interface Demo {
    int x = 10;
}

interface Tester {
    void disp();
}

class Sample implements Demo, Tester {
    public void disp () {
        System.out.println("hi");
    }
    public static void main (String [ ] args) {
        Sample s1 = new Sample ();
        s1.disp();
        System.out.println(s1.x);
    }
}
```

---

## Difference: this Calling vs super Calling

| No. | this calling | super calling |
|-----|-------------|---------------|
| 1 | Call from one constructor to another constructor **within the class** | Call from one constructor to another constructor **between classes** |
| 2 | Used in case of **constructor overloading** | Used in case of **inheritance** |
| 3 | Should be written **explicitly** | Should be written **implicitly and explicitly** |
| 4 | Should be **first statement** inside the constructor | Should be **first statement** inside the constructor |

---

## Difference: this Keyword vs super Keyword

| No. | this Keyword | super Keyword |
|-----|-------------|---------------|
| 1 | Used to point to the **current object** | Used in **method overriding** |
| 2 | When local variables and global variables are same, to differentiate between them we use `this` | Along with the overridden implementation, if we need super class implementation we use `super.method_name` |
| 3 | Can be used only in the **non-static context** | Can be used only in **method overriding** |

---

## Constructor Chaining

Subclass constructor calling its immediate superclass constructor, in turn the superclass constructor calling its immediate superclass constructor — this is called **constructor chaining**.

---

## Summary

Constructor overloading develops multiple constructors with different argument lists. `this()` calls another constructor within the same class (must be first statement). `super()` calls the parent class constructor (must be first statement, used with inheritance). Multiple inheritance through classes is not possible (diamond problem), but achievable through interfaces. Constructor chaining is the chain of super() calls up the hierarchy.
