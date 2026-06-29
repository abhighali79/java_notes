# Package & Access Specifier in Java

---

## PACKAGE

### Definition

A **Package** is a folder structure used to store similar kind of files.

- The packages should be created always in the **reverse order**.

**Example:**
```
www.gmail.com  →  com → gmail → www
```

- In any Java file, the **1st statement** should be the **package statement**.
- To import files from one package to another package, Java provides the keyword **`import`** where the files will be present virtually.
- **Import statement** should be the **2nd statement**.
- We can have N number of import statement files in a single Java file.
- It can be any Java type: class, enum, annotation, interface.

### Example

```java
package movies;           // → 1st statement
import movies.kan.movies.action.movies.kgf;     // → 2nd statement
import movies.kan.movies.action.movies.avn;

class Films
{
    // → 3rd statement
}
```

---

### In Eclipse

In Eclipse when we develop multiple classes, whichever class is **public** — that class is eligible to have the main method and it should be the **file name**.

```java
class C { ----- }
public class A {
    public static void main ( String [ ] args ) { ----- }    // filename: A.java
}
class B { }
```

---

## ACCESS SPECIFIER

### Definition

Access specifier is used to **restrict the access** from one class to another class (or) from one package to another package.

In Java, we have **4 access specifiers**:

1. `private`
2. `default` / package level
3. `protected`
4. `public`

---

### 1. Private

Any member of the class declared with the keyword **`private`** is called a private access specifier.

- It can be accessed only **within the class**.

---

### 2. Default / Package Level

- There is no specific keyword for the default access specifier.
- If we declare any member of the class **without** any access specifier keyword, it is called the **default access specifier**.

Default members can be accessed:
1. Within the class
2. Within the package

---

### 3. Protected

Any members of the class declared with the keyword **`protected`** is called a protected member of the class.

It can be accessed:
1. Within the class
2. Within the package
3. Outside the package with **IS A RELATIONSHIP** (inheritance)

---

### 4. Public

Any members of the class declared with the keyword **`public`** is called a public access specifier.

It can be accessed:
1. Within the class
2. Within the package
3. Outside the package (or) any value

> **Note:** All the 3 members of the class can have all access specifiers, and the **class itself can have only 2 access specifiers**: `public` and `default`.

---

## Access Specifier Diagram (Visibility vs Security)

```
         public
        protected
     default / package
          private

←── increase in visibility          increase in security ──→
```

---

## Access Specifier Scope Table

| Access Specifier | Same Class | Same Package | Outside Package (with IS-A) | Outside Package (any) |
|-----------------|-----------|-------------|----------------------------|-----------------------|
| private | ✅ | ❌ | ❌ | ❌ |
| default | ✅ | ✅ | ❌ | ❌ |
| protected | ✅ | ✅ | ✅ | ❌ |
| public | ✅ | ✅ | ✅ | ✅ |

---

## Complete Example: Father and Son — All 4 Access Specifiers

```java
package com.family.myfamily;

public class Father {
    private void atm() {
        System.out.println("atm");
    }
    void car() {
        System.out.println("car");
    }
    protected void bike() {
        System.out.println("bike");
    }
    public void cycle() {
        System.out.println("cycle");
    }
}
```

```java
package com.family.myfamily;

public class Son {
    public static void main(String[]args) {
        Father f1 = new Father();
        f1.car();     // default — same package ✅
        f1.bike();    // protected — same package ✅
        f1.cycle();   // public ✅
        // f1.atm(); → ❌ private — not accessible
    }
}
```

```java
package com.family.unclefamily;
import com.family.myfamily.Father;

public class Aunty extends Father {
    public static void main(String[] args) {
        Aunty a1 = new Aunty();
        a1.bike();    // protected — outside package with IS-A ✅
        a1.cycle();   // public ✅
        // a1.car(); → ❌ default — outside package ❌
        // a1.atm(); → ❌ private ❌
    }
}
```

---

## Summary

Package is a folder structure for organizing Java files. Access specifiers control visibility: private (class only), default (class + package), protected (class + package + IS-A outside), public (everywhere). Classes can only have public or default access specifiers. All three member types (variables, methods, constructors) support all four access specifiers.
