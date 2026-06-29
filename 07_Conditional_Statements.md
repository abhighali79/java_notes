# Conditional Statements in Java

---

## Definition

To check for **logical conditions**, we use conditional statements.

---

## Types of Conditional Statements

1. if
2. if – else
3. else – if (else-if ladder)
4. Nested if – Else

---

## 1. if — Condition

**Syntax:**
```java
if ( condition )
{
    // statements
}
```

**Example:**
```java
class Demo {
    public static void main(String[] args) {
        if (5 > 3)
        {
            System.out.println("hi");
        }
    }
}
```

---

## 2. if – else Condition

**Syntax:**
```java
if ( condition )
{
    // statements
} else {
    // statements
}
```

**Example:**
```java
class Demo {
    public static void main(String[] args) {
        if (5 > 30)
        {
            System.out.println("hi");
        } else {
            System.out.println("hello");
        }
    }
}
```

---

## 3. Else-if Condition (else-if Ladder)

**Syntax:**
```java
if ( condition )
{
    // statements
} else if ( condition ) {
    // statements
} else {
    // statements
}
```

**Example:**
```java
class Demo {
    public static void main(String[] args) {
        if (5 > 30)
        {
            System.out.println("hi");
        } else if ( 5 > 2) {
            System.out.println("hello");
        } else {
            System.out.println("cool");
        }
    }
}
```

---

## 4. Nested if-Else Condition

**Syntax:**
```java
if ( condition )
{
    // statements
    if ( condition ) {
        // statements
    } else {
        // statements
    }
} else {
    // statements
}
```

---

## Summary

Conditional statements allow checking logical conditions. Java has 4 forms: `if` (executes block when condition is true), `if-else` (two-path decision), `else-if` ladder (multiple conditions checked in sequence), and `nested if-else` (if-else inside another if-else). They are used to control the flow of program execution.
