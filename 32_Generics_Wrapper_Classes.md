# Generics & Wrapper Classes in Java

---

## Generic Class

To achieve a generic class, we use **angular braces `< >`**. By using generics we can store **homogenous objects of a specified class type**.

- Map is of generic type by default.

### Example

```java
List <integer> l1 = new Arraylist <integer> ();
l1.add(10);
l1.add(20);
l1.add(30);
s.o.p(l1);
```

---

## Wrapper Classes

Wrapper classes are inbuilt classes which belong to `java.lang` package.

- For each and every primitive data type we have the corresponding class — those classes are called **wrapper classes**.
- We can perform an operation called **boxing** and **unboxing**.

### Boxing

Converting from **primitive data type to wrapper class object** is called **boxing**.

### Unboxing

Converting from **wrapper class object back to its primitive data type** is called **Unboxing**.

---

## Primitive Data Type ↔ Wrapper Class Table

| Primitive Data Type | Wrapper Class |
|---------------------|---------------|
| byte | Byte |
| short | Short |
| int | Integer |
| long | Long |
| float | float |
| double | double |
| char | character |
| boolean | Boolean |

---

## Boxing and Unboxing Examples

```java
Integer a1 = new Integer (10);    // Boxing
s.o.p (a1);
int x = a1;                        // Unboxing
s.o.p (x);

char c1 = new character ('A');     // Boxing
s.o.p (c1);
char ch = c1;                      // Unboxing
s.o.p (ch);
```

---

## How Elements Are Stored as Objects in Collections

Whenever we add elements to a collection, the **primitive data types get converted to the corresponding wrapper class object** and stored as an object.

```java
// Example:
l1.add(10);
// Internally: Object obj = new Integer(10);
//             s.o.p (obj);
```

---

## Map Hierarchy Diagram

```mermaid
graph TD
    A["Map (I)"] --> B["Hash Map ©"]
    A --> C["Tree Map ©"]
    B --> D["Hash Map ©\n(LinkedHashMap extends HashMap)"]
```

---

## instanceOf Operator

The `instanceOf` operator checks whether the object or instance belongs to a class hierarchy. If it belongs, it returns **true**.

### Example

```java
package qsp;
interface Animal {
    void noise ();
}
class Cat implements Animal {
    public void noise () {
        System.out.println ("meow meow..");
    }
}
class Demo {
    public static void main (String [ ] args) {
        Animal a1 = null;
        System.out.println ("an instance of animal");
    }
}
```

---

## Why the main Method is `public static void main(String[] args)`?

| Part | Reason |
|------|--------|
| `public` | Application level access — JVM should be able to access the main method for execution |
| `static` | Modifier which helps to load the main method before execution (no object needed) |
| `void` | Main method does not return any value |
| `main` | The method name |
| `String[] args` | Main method receives input in the form of String array |

```java
int x = Integer.parseInt("123");    // convert from String to int
System.out.println(x);
```

---

## Summary

Generics (`<>`) enforce type safety in collections by restricting to specific types. Wrapper classes wrap primitives into objects (e.g., `int` → `Integer`). Boxing converts primitive to wrapper, unboxing converts wrapper back to primitive. `instanceof` checks class hierarchy membership. The main method signature is prescribed by JVM requirements.
