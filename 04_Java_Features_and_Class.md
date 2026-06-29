# Java Features & Class

---

## Java Features

Java is a programming language used to develop software. It is an **Object Oriented Programming Language**.

### Features:

- **Secured** — Java has a built-in security manager.
- **Robust** — Strong memory management, no pointer support.
- **Platform Independent** — Write Once, Run Anywhere (WORA) using JVM.
- **High Performance** — JIT compiler improves execution speed.
- **Compiled and Interpreted** — Source code compiled to bytecode, then interpreted by JVM.
- **Multi-threaded** — Supports multiple threads of execution.
- **Object Oriented** — Everything is modeled as objects and classes.
- **Polyglot** — Java syntax can be understood by various programming languages (programs written using Java syntax are understood by various languages).

---

## Types in Java

In Java, we have 4 types:

| # | Type |
|---|------|
| 1 | Class |
| 2 | Interface |
| 3 | Enum |
| 4 | Annotation |

---

## 1. Class

**Class** is a blueprint or template to create an object.

### Structure of a Class

```java
class class_name {
    // Variable / data members
    // Method / function members
    // Constructor
}
```

### Members of a Class

In a class, we have **3 members**:

1. **Variables** — used to store some data or values.
2. **Methods** — used to perform some operations.
3. **Constructor** — used to initialize variables.

---

## Example: Program to Print "Hello Java"

```java
class Sample                    // class Declaration
{
    Public static void main ( String [ ] args )    // method Declaration
    {
        System.out.println ("Hello java");
    }
}
```

---

## Example: Program to Print Integer, Decimal, Character, String and Boolean

```java
class Sample
{
    Public static void main ( String [ ] args )
    {
        System.out.println (20);
        System.out.println (20.56);
        System.out.println ('A');
        System.out.println ("Java");
    }
}
```

---

## Example: Program to Add Two Numbers

```java
class Sample {
    Public static void main ( String [ ] args ) {
        System.out.println (20+20);
        System.out.println ("The value is " +20);
        System.out.println (20+ " is the value");
        System.out.println (20+20+"is the value");
        System.out.println ("The value is " +20+20);
        System.out.println ("The value is " +(20+20));
    }
}
```

---

## Summary

Java is a secure, robust, platform-independent, high-performance, compiled-and-interpreted, multi-threaded, object-oriented, polyglot programming language. In Java, there are 4 types: Class, Interface, Enum, and Annotation. A Class is a blueprint for creating objects and has 3 members: variables, methods, and constructors.
