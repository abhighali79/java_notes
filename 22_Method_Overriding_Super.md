# Method Overriding & super Keyword in Java

---

## Method Overriding

### Definition

Developing a method in the **subclass** with the **same name and signature** as in the superclass but with **different implementation** in the subclass is called **method overriding**.

---

### Rules for Method Overriding

1. The method name and signature should be **same** in the subclass as in the super class.
2. There should be **IS A RELATIONSHIP** (inheritance).
3. The method must be **non-static**.

---

### Example 1: WhatsApp Version Upgrade

```java
class WhatsApp_v1 {
    void status () {
        System.out.println ( "status with text" );
    }
}

class WhatsApp_v2 extends WhatsApp_v1 {
    void status () {
        System.out.println ( "status with text, images, videos " );
    }
}

class Mainclass {
    public static void main ( String [ ] args ) {
        WhatsApp w2 = new WhatsApp_v2 ( );
        w2.status ( );
    }
}
```

---

### Example 2: KitKat → Lollipop Camera

```java
class KitKat {
    void camera () {
        System.out.println ( "Back camera" );
    }
}

class lollipop extends KitKat {
    void camera () {
        System.out.println ( "front and back camera" );
    }
}

class Mainclass {
    public static void main ( String [ ] args ) {
        lollipop l1 = new lollipop ( );
        l1.camera ( );
    }
}
```
**Output:** `front and back camera`

---

## super Keyword

### Definition

`super` keyword is used in the case of method overriding — along with the subclass implementation, if we need the **superclass implementation** too, we should use `super.method_name`.

---

### When to use what?

- We go for **inheritance** for code reusability.
- We go for **method overriding** whenever we want to provide new implementation for an old feature.
- We go for **method overloading** whenever we want to perform a common task and operation.

---

### Example: super keyword with PhonePe

```java
class phonepe_v1 {
    void rewards () {
        System.out.println (" rewards by money");
    }
}

class phonepe_v2 extends phonepe_v1 {
    void rewards () {
        System.out.println (" rewards by coupon");
        super.rewards ( );   // calls superclass implementation
    }
}

class Mainclass {
    public static void main ( String [ ] args ) {
        phonepe_v2  p2 = new phonepe_v2 ( );
        p2.rewards ( );
    }
}
```
**Output:**
```
rewards by coupon
rewards by money
```

---

## What is System.out.println?

- **System** is a class.
- **out** is a global static reference variable.
- **println** is a non-static method of print stream.

---

## Summary

Method overriding redefines a superclass method in the subclass with the same signature but different behavior. Rules: same name/signature, IS-A relationship (inheritance), must be non-static. The `super` keyword lets the subclass also invoke the superclass's overridden method. Method overriding enables runtime (dynamic) polymorphism.
