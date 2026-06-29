# Type Casting in Java

---

## Definition

Converting from one type to another type is called **Type Casting**.

---

## Types of Type Casting

```
Type Casting
├── 1. Primitive Type Casting
│       ├── Narrowing  → explicitly
│       └── Widening   → Implicitly, explicitly
└── 2. Class / Derived Type Casting
        ├── Up casting   → Implicitly, explicitly
        └── Down casting → explicitly
```

---

## 1. Primitive Type Casting

Converting from one **primitive data type** to another primitive data type is called Primitive Type Casting.

### Widening (Implicit / Explicit)

Converting from a **smaller** primitive data type to a **bigger** primitive data type is called Widening Type Casting.

**Implicitly (automatic):**

```java
double x = 20;         // s.o.p(x) → 20.0d
double y = 36.6f;      // s.o.p(y) → 36.6d
float z = 40;          // s.o.p(z) → 40.0f
```

**Explicitly (manual cast):**

```java
double x = (double) 20;      // s.o.p(x) → 20.0d
double y = (double) 36.6f;   // s.o.p(y) → 36.6d
float z = (float) 40;        // s.o.p(z) → 40.0f
```

---

### Narrowing (Explicit only)

Converting from a **bigger** primitive data type to a **smaller** primitive data type is called Narrowing Type Casting. It must be done explicitly.

```java
int x = (int) 59.9d;        // s.o.p(x) → 59  (decimal part lost)
short y = (short) 36.61;    // s.o.p(y) → 36
byte z = (byte) 99.9f;      // s.o.p(z) → 99
long t = (long) 60.36;      // s.o.p(y) → 60
```

---

## 2. Class / Derived / Object Type Casting

Converting from one **class object** to another class type is called Derived/Class/Object Type Casting.

### Up Casting (Implicit / Explicit)

Converting from **subclass object** to **superclass type** is called Up Casting.

- Up casting can be done both **implicitly** and **explicitly**.

```
Super class type   ← Sub class object   (Up casting)
```

### Down Casting (Explicit only)

Converting from **superclass object** to **subclass type** is called Down Casting.

- Down casting should be done always **explicitly**.
- Without performing up casting, we **cannot** perform down casting.
- Direct down casting is **not possible**.
- To perform up casting or down casting there should be an **Is A Relationship**.

```
Sub class type   ← Super class object   (Down casting)
```

---

## Diagram: Up and Down Casting

```
                    +-------------------+
Super class type    |      DEMO ©       |    Super class object
(up casting)        |      Int a        |
                    +-------------------+
                           ▲
                           │  IS-A relationship
                           │
                    +-------------------+
                    |     Sample ©      |    Sub class object
Sub class object    |   Void : disp()   |    Sub class type (down casting)
                    +-------------------+
```

---

## Notes

- `Sample s1 = new Sample();`  → **homogenous** type of object creation
- `Demo D1 = new Sample();`    → **heterogenous** type of object creation (up casting)
- In the case of method overriding, even though it is upcasted we will get **overridden implementation** (runtime polymorphism).

---

## Example: Up Casting and Down Casting

```java
class Demo {
    int a = 10;
}

class Sample extends Demo {
    void disp () {
        System.out.println("hey its disp..");
    }
}

class Mainclass {
    public static void main (String [ ] args) {
        Demo D1 = new Sample ( );       // Up casting (implicit)
        System.out.println(D1.a);
        Sample S1 = ( Sample ) D1 ;     // Down casting (explicit)
        System.out.println(S1.a);
        S1.disp ( );
    }
}
```

---

## Summary

Type casting converts one type to another. Primitive: widening (small→large, can be implicit) and narrowing (large→small, always explicit). Class type casting: upcasting (sub→super, implicit/explicit) and downcasting (super→sub, always explicit, requires prior upcasting, needs IS-A relationship).
