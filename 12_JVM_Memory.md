# JVM Memory in Java

---

## Overview

JVM Memory has **4 parts**:

```
+-------------------+       +-------------------+
|                   |       |                   |
|     Stack         |       |   Heap Memory     |
|                   |       |                   |
|                   |       |                   |
+-------------------+       +-------------------+
|                   |       |                   |
|   Method Area     |       |  Static Pool Area |
|                   |       |                   |
+-------------------+       +-------------------+
```

---

## Parts of JVM Memory

### 1. Stack

- Used for **execution** of methods.
- Follows **LIFO** (Last In First Out) order.
- Stores local variables and method call information.

---

### 2. Heap Memory

- Used to store **non-static members** of the class.
- Whenever we create an object, the non-static members are stored in heap memory.

---

### 3. Static Pool Area

- Used to store **static members** of the class.
- Whenever the **class loader loads the class**, static members get initialized in the static pool area.

---

### 4. Method Area

- Used to store **method body / definition**.
- **Irrespective of static or non-static**, all method bodies are stored in the method area.

---

## JVM Execution Flow

```mermaid
flowchart TD
    A[Class Loader loads the class] --> B[Static members initialized in Static Pool Area]
    B --> C[JVM starts executing from main method]
    C --> D[First statement: Object creation\n new ClassName - equal operator works right to left]
    D --> E[new operator creates random memory space in Heap Memory]
    E --> F[Constructor initializes all non-static members in Heap Memory]
    F --> G[Object address stored in reference variable in main method stack]
    G --> H[Access values through reference variable]
```

**Step-by-step:**

1. When class loader loads the class → all **static members** get initialized in the **static pool area**.
2. JVM starts executing from the **main method**; the first statement is the object creation.
3. The **equal operator** works from **right to left**.
4. The **`new` operator** creates a **random memory space** in the **heap memory**.
5. The **constructor** initializes all the **non-static members** into the heap memory.
6. While creating the object, if we pass arguments, they get initialized via the constructor and from the constructor into the object variable.
7. In the main method, the **object address** is stored in the **reference variable** (e.g., `e1`), and through that reference variable we point to the values.

---

## Summary

JVM Memory has 4 parts: Stack (execution, LIFO), Heap Memory (non-static members), Static Pool Area (static members, loaded at class loading time), and Method Area (stores all method bodies). Execution starts from the main method; object creation via `new` allocates heap memory, constructor initializes non-static members, and the address is stored in the reference variable.
