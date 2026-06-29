# Polymorphism in Java

---

## Definition

An object showing **different behaviour at different stages** of its lifecycle is called **polymorphism**.

- **Poly** means "many"
- **Morphism** means "forms"

---

## Types of Polymorphism

1. Compile Time Polymorphism
2. Run Time Polymorphism

---

## 1. Compile Time Polymorphism

### Definition

The method declaration getting binded to its definition at the **compile time** by the compiler based on the arguments passed is called **compile time polymorphism** / **static binding**.

- Since the method declaration gets binded to its definition at the time itself, it is called **early binding**.
- Once the method declaration gets binded to its definition it cannot be rebinded — hence it is called **static binding**.
- **Method overloading** is an example of compile time polymorphism.
- At compile time it checks for method declaration and its definition.

### Example: WhatsApp send() — Compile Time Polymorphism

```java
class WhatsApp {
    void send ( int no ) {
        System.out.println ( " sending no" + no );
    }
    void send ( String msg ) {
        System.out.println ( " sending msg" + msg );
    }
    void send ( int no , String msg ) {
        System.out.println ( " sending no and msg " + no + " " + msg );
    }
    void send (String msg , int no ) {
        System.out.println ( " sending msg and no " + msg + " " + no );
    }
}

class Mainclass {
    public static void main ( String [ ] args ) {
        WhatsApp w1 = new WhatsApp ( );
        W1.send (123);
        W1.send ("hello");
        W1.send (126 ,"hi");
        W1.send ("bye", 127);
    }
}
```

---

## 2. Run Time Polymorphism

### Definition

The method declaration gets binded to its definition at the **run time** by the JVM based on the object created — called **run time polymorphism** / **Dynamic binding**.

- Since the method declaration gets binded to its definition at the run time → **late binding**.
- Since the method declaration gets binded to its definition at the rebinded → **Dynamic binding**.
- **Method overriding** is an example of runtime polymorphism.

### Why do we go for runtime polymorphism?

1. **Single point of contact**
2. **Loose coupling** — if any internal enhancement is done it will not affect the usage.
3. **Generalization** — we can access everywhere.

### Example: Runtime Polymorphism

```java
class Demo {
    void cool () {
        System.out.println ("hello java");
    }
}

class Tester extends Demo {
    void cool () {
        System.out.println ("Hello java");
    }
}

class Mainclass {
    public static void main ( String [ ]args) {
        Demo d1 = new Tester ( );   // upcasting
        d1.cool ( );
    }
}
// o/p → Hello java   (overridden implementation)
```

> **Note:** In the case of method overriding, even though it is upcasted we will get **overridden implementation**.

---

## Animal Polymorphism Example (Runtime)

### Class Diagram

```mermaid
graph TD
    A["Animal ©\nvoid : noise()"] --> B["Cat ©\nVoid noise()"]
    A --> C["Dog ©\nVoid : noise()"]
    A --> D["Snake ©\nVoid : noise()"]
    E["Main class©\nCat: c1\nDog d1"] 
    F["Stimulator ©\nVoid anisum(Animal a1)"]
```

```java
package poly;

class Animal {
    void noise () {
        System.out.println("some noise");
    }
}

class Cat extends Animal {
    void noise () {
        System.out.println("meow meow...");
    }
}

class Dog extends Animal {
    void noise () {
        System.out.println("bow bow...");
    }
}

class Snake extends Animal {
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

## Comparison: Compile Time vs Run Time Polymorphism

| Feature | Compile Time Polymorphism | Run Time Polymorphism |
|---------|--------------------------|----------------------|
| Also known as | Static binding, Early binding | Dynamic binding, Late binding |
| Resolved by | Compiler | JVM |
| Example | Method Overloading | Method Overriding |
| Binding time | Compile time | Run time |

---

## Summary

Polymorphism means an object behaving differently at different stages. Compile-time polymorphism (method overloading) is resolved at compile time by the compiler. Run-time polymorphism (method overriding) is resolved at run time by the JVM based on the actual object type. Runtime polymorphism enables single point of contact, loose coupling, and generalization.
