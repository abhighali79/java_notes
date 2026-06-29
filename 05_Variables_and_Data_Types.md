# Variables & Data Types

---

## Definition

**Variable** is a named memory location which is used to store some values or data, and it can change N number of times during execution.

---

## Types of Variables

Variables are of two types:

### 1. Primitive Data Types
- `byte`
- `short`
- `int`
- `long`
- `double`
- `float`
- `char`
- `Boolean`

### 2. Non-Primitive / References / Class Type
- `Arrays`
- `Strings` or any class type

---

## Variable Declaration

**Syntax:** `datatype variable_name;`

**Example:**
```java
int a;
```

---

## Variable Initialization

**Syntax:** `variable_name = values;`

**Example:**
```java
a = 10;
```

---

## Variable Utilization

```java
System.out.println(a);
// o/p: a = 10
```

---

## Variable Declaration and Initialization in a Single Statement

**Syntax:** `datatype variable_name = values;`

**Example:**
```java
int a = 10;
```

---

## Variable Re-initialization

```java
int y = 80;
int y = 100;
System.out.println(y);
// o/p: y = 100
```

---

## Copying Values from One Variable to Another

```java
int a = 20;
int b = a;
System.out.println(a);
System.out.println(b);
// o/p: a = 20
// o/p: b = 20
```

---

## Classification of Variables

Variables are classified into:

### 1. Local Variables

- Any variable declared **within the method** is called a local variable.
- The scope of local variables is from the **beginning of the method** till the **end of the method** (within the method).
- It **cannot** be classified into static and non-static.
- It will **not** have default values.
- Local variables **should be initialized before utilization**.

**Example:**
```java
class Sample {
    public static void main ( String [ ] args ) {
        int x = 20;
        System.out.println (x);
    }
}
```

---

### 2. Global Variables

- Any variable declared **outside the method and inside the class** is called a Global variable.
- The scope of global variables is from the **beginning of the class** till the **end of the class**.
- It **can** be classified into static and non-static.
- It **will** have default values.
- Once global variables are declared, we **cannot** immediately initialize or re-initialize them on the next line — doing so will cause a **compile time error**.

**Example:**
```java
class Sample {
    static int a = 20;
    public static void main ( String [ ] args ) {
        System.out.println (a);
    }
}
```

---

## Primitive Data Types — Default Values, Size, and Range

| Primitive Data Type | Default Value | Size (in bits) | Range |
|---------------------|---------------|----------------|-------|
| byte | 0 | 8 | -128 to 127 |
| short | 0 | 16 | -32,768 to 32,767 |
| int | 0 | 32 | -2^31 to 2^31-1 |
| long | 0 | 64 | -2^63 to 2^63-1 |
| double | 0.0d | 64 | 1.4e-45 to 3.4e+38 |
| float | 0.0f | 32 | 4.9e-324 to 1.8e+308 |
| char | '\v0000' (unique) | 16 | 0 to 65,535 |
| boolean | False | 1 | True or false |
| String | Null | - | - |

---

## Difference Between Primitive Data Types

- `byte`, `short`, `int`, `long` → **Integer** types
- `float`, `double`, `char`, `boolean` → **Decimal/other** types

**Formula for range:**
$$
\text{Range} = -2^{n-1} \text{ to } 2^{n-1} - 1
$$
where `n` = number of bits.

**Note:** `1 byte = 8 bits`

---

## Important Notes

- If the value is not stored in a particular index and you try to print, you will get **default values**.
- `System.out.println(1/2);` → `0` (if both are integers)
- `System.out.println(1/2.0);` → `0.5` (if one of them is decimal)

---

## Summary

A variable is a named memory location. Java has two variable types: primitive (byte, short, int, long, double, float, char, boolean) and non-primitive (arrays, strings, class types). Variables can be local (inside methods, no default value) or global (inside class, have default values). Each primitive type has a defined size, range, and default value.
