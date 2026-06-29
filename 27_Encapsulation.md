# Encapsulation in Java

---

## Definition

**Encapsulation** is one of the OOP principles in Java.

- Java is **by default encapsulated**.
- We **cannot** declare any variable outside the class.
- We **cannot** have any print statement outside the method.

The full definition: Declaring the data members as **private** and restricting the direct access outside the class, and providing **indirect access** through public services called **GETTERS** and **SETTERS** is called **Encapsulation**.

- **GET** is used to **get** the value.
- **SET** is used to **set** the value.
- It is an industrial convention to use `get` and `set`.
- Encapsulation is used for **protection**.

**Real World Example:** In ATM — a PIN, net banking password provides security and provides access to a particular person.

---

## What is a Java Bean Class?

Declaring the data members as **private** and restricting the indirect access through public services is called a **Java Bean Class**.

---

## Example 1: Simple Getter/Setter

```java
class Sample {
    private int a = 10;

    public int getA() {
        return a;
    }

    public void setA(int a) {
        this.a = a;
    }
}

class Mainclass {
    public static void main (String [ ] args) {
        Sample s1 = new Sample ();
        int y = s1.getA();         // get the current value
        System.out.println(y);     // 10
        s1.setA(123);              // set new value
        System.out.println(s1.getA());    // 123
        System.out.println(s1.getA());    // 123
    }
}
```

---

## Example 2: ICICI ATM — Private PIN with Getter/Setter

```java
class ICICI {
    private int atm_pin = 1234;

    public int atm_pin() {
        return atm_pin;
    }

    public void setA(int atm_pin) {
        this.atm_pin = atm_pin;
    }
}

class Mainclass {
    public static void main (String [ ] args) {
        ICICI card = new ICICI ();
        System.out.println(card.atm_pin());       // 1234
        card.setA(1267);
        System.out.println(card.atm_pin());       // 1267
    }
}
```

---

## Example 3: Facebook Password — Encapsulation

```java
class Facebook {
    private int pwd = 1234;

    public int getPwd() {
        return pwd;
    }

    public void setPwd(int pwd) {
        this.pwd = pwd;
    }
}

class Mainclass {
    public static void main (String [ ] args) {
        Facebook f1 = new Facebook ();
        System.out.println(f1.getPwd());      // 1234
        f1.setPwd(1267);
        System.out.println(f1.getPwd());      // 1267
    }
}
```

---

## Summary

Encapsulation protects data by declaring fields private and providing controlled access via public getter and setter methods. This forms the basis of a Java Bean class. It prevents unauthorized direct access to data and allows validation logic inside setters. Encapsulation is one of the four OOP principles (along with Abstraction, Inheritance, Polymorphism).
