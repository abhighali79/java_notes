# Abstract Class & Interface in Java

---

## Key Concepts First

### 1. Concrete Method

Any method which has both **declaration and definition** is called a **concrete method**.

```java
void disp() {
    -----
}
```

### 2. Concrete Class

Any class which has only concrete methods is called a **concrete class**.

```java
class Sample {
    void disp() {
        ----
    }
}
```

### 3. Abstract Method

Any method declared with the keyword **`abstract`** is called an **Abstract method**. It has only declaration, no definition.

```java
abstract void disp();
```

### 4. Abstract Class

Any class declared with the keyword **`abstract`** is called an **Abstract class**.

```java
abstract class Demo {
    -----
}
```

---

## Abstract Class — Rules

1. If a class is having an abstract method, then the class should be declared as abstract (but vice versa is not true).
2. An abstract class can have both **concrete methods** and **abstract methods**.

   ```java
   abstract void cool()      // abstract method
   void fool() {             // concrete method
       System.out.println ("hello");
   }
   ```

3. We **cannot create objects** for abstract class and interface.
4. We can develop only abstract methods in the abstract class.
5. The class which provides the implementation for the abstract methods — the subclass is also called the **implementation class**.
6. An abstract method **cannot** be declared as `static`, `final`, or `private`.
7. If any one of the abstract methods is not overridden in the subclass, then the subclass should be declared as abstract.

---

## Abstract Class Examples

### Example 1: Two Abstract Methods

```java
abstract class Tester {
    abstract void disp ();
    abstract void cool ();
}

class Demo extends Tester {
    void disp () {
        System.out.println("hi");
    }
    void cool (){
        System.out.println("hello");
    }
}

class Mainclass {
    public static void main ( String [ ]args ) {
        Demo d2 = new Demo ( );
        d2.disp ( );
        d2.cool ( );
    }
}
```

---

### Example 2: Partial Implementation in Subclass → Subclass Must Be Abstract

```java
abstract class Demo {
    abstract void test ( );
    abstract void cool ();
}

abstract class Tester extends Demo {
    void test () {
        System.out.println("hi");
    }
    // abstract void cool (); — NOT overridden, so Tester must be abstract
}

class Sample extends Tester {
    void cool () {
        System.out.println("hello");
    }
    public static void main ( String [ ]args ) {
        Sample s2 = new Sample ( );
        s2.test ( );
        s2.cool ( );
    }
}
```

---

### Real World Example 1: Interface Audi — Car Engine

```java
interface Audi {
    void engine ();
}

class AudiA4 implements Audi {
    public void engine () {
        System.out.println("5000 cc engine");
    }
    public void wheels () {
        System.out.println("super wheels");
    }
    public static void main(String [ ] args) {
        AudiA4 a1 = new AudiA4 ( );
        a1.engine ( );
        a1.wheel ( );
    }
}
```

---

### Real World Example 2: Abstract Class Audi — Color + Engine + Wheels

```java
abstract class Audi {
    abstract void wheel ();
    abstract void engine ();
    void color () {
        System.out.println("Black color");
    }
}

class AudiA4 extends Audi {
    void wheel () {
        System.out.println("super wheels");
    }
    void engine () {
        System.out.println("5000 cc engine");
    }
}

public static void main(String [ ] args) {
    AudiA4 a1 = new AudiA4 ( );
    a1.color ( );
    a1.engine ( );
    a1.wheel ( );
}
```

---

## INTERFACE

### Definition

An Interface is a Java type which is a **pure abstract body**.

### Key Properties

- In Interface, we have 2 members: **1. variables**, **2. methods**
- All variables are by default **static and final**.
- All methods are by default **public and abstract**.
- Interface does **not** support constructor.
- Java provides the keyword **`implements`** to inherit properties from an interface to a class.
- Interface is by default **abstract**.
- We **cannot** create objects for abstract class and interface.
- Each and every class extends **object class** — object class is the super most class in the class type.
- Interface does **not** extend any class — interface itself is a super most type.
- From an interface to an interface, to inherit the properties we use the keyword **`extends`**.
- The class which provides the implementation for the abstract method — the subclass is also called the **implementation class**.
- If any one of the abstract methods is not overridden in the subclass then the subclass should be declared as subclass.
- Through Interface, we can achieve **multiple inheritance and abstraction**.
- Through abstract class, we can achieve up to **100% abstraction**.
- Through interface we can achieve **100% abstraction**.

### Syntax

```java
interface interface_name {
    Variable / Data members;
    Method / Function members;
}
```

### Example

```java
(abstract) interface Sample {
    int a = 10;          // static final
    void disp ();        // abstract public
}
```

---

## Interface Examples

### Example 1: Single Interface

```java
abstract interface Tester {
    public abstract void disp ();
    public abstract void test ();
}

class Sample implements Tester {
    public void disp () {
        System.out.println("hi");
    }
    public void test () {
        System.out.println("hello");
    }
}

class Mainclass {
    public static void main ( String [ ] args) {
        Sample s1 = new Sample ( );
        s1.disp();
        s1.test();
    }
}
```

---

### Example 2: Partial Implementation → Abstract Class

```java
abstract interface Demo {
    public abstract void test ();
    public abstract void cool ();
}

abstract class Tester implements Demo {
    public void test () {
        System.out.println("hi");
    }
    // public abstract void cool (); — not overridden
}

class Sample extends Tester {
    void cool () {
        System.out.println("hello");
    }
    public static void main ( String [ ]args ) {
        Sample s2 = new Sample ( );
        s2.test ( );
        s2.cool ( );
    }
}
```

---

## ABSTRACTION

### Definition

Hiding the complexity of the system and exposing only the required functionality to the end user is called **Abstraction**.

### How to Achieve Abstraction

- Declare all the essential properties in the interface and provide the implementation in the subclass.
- Create reference variable of interface type and initialize that reference variable with the implementation class object — this achieves abstraction.
- Through Interface → **100% Abstraction**
- Through Abstract Class → up to 100% Abstraction

### Diagram: Animal Interface with Cat, Dog, Snake

```mermaid
graph TD
    A["Animal (I)\nvoid : noise()"] --> B["Cat ©\nVoid noise()"]
    A --> C["Dog ©\nVoid : noise()"]
    A --> D["Snake ©\nVoid : noise()"]
    E["Main class©\nCat: c1, Dog d1"]
    F["Stimulator ©\nVoid anisum(Animal a1)"]
```

```java
interface Animal {
    void noise ();
}

class Cat implements Animal {
    void noise () {
        System.out.println("meow meow...");
    }
}

class Dog implements Animal {
    void noise () {
        System.out.println("bow bow...");
    }
}

class Snake implements Animal {
    void noise () {
        System.out.println("buss tuss");
    }
}

class Stimulator {
    static void anisum (Animal a1) {
        a1.noise ( );
    }
}

class Mainclass {
    public static void main (String []args) {
        Cat c1 = new Cat();
        Dog d1 = new Dog();
        Snake s1 = new Snake();
        Stimulator.anisum (c1);
        Stimulator.anisum (d1);
        Stimulator.anisum (s1);
    }
}
```

---

## Notes on When to Use

- When we don't know **100% implementation** → go for **interface**.
- When we know **partial implementation** → go for **abstract class**.

---

## Comparison: Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---------|---------------|-----------|
| Keyword | `abstract class` | `interface` |
| Methods | Abstract + Concrete | Abstract only (default) |
| Variables | Any type | static final only |
| Constructor | Allowed | Not allowed |
| Inheritance | `extends` | `implements` |
| Multiple inheritance | Not supported | Supported |
| Abstraction level | Up to 100% | 100% |
| Object creation | Not possible | Not possible |

---

## Summary

Abstract classes have both abstract and concrete methods, support partial implementation. Interfaces are pure abstract (100% abstraction), support multiple inheritance, all methods public abstract and all variables static final. Abstract class: when partial implementation is known. Interface: when 0% implementation is known. Both cannot be instantiated directly.
