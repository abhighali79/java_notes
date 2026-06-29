# Method Overloading in Java (Complete)

---

## Definition

Developing multiple methods with the same name but variation in argument list is called **Method Overloading**.

---

## Rules

- The method name should be the same.
- There should be variations in the argument list.
- There is no restriction on access specifier, modifier, and return type.

## Variation in Argument List Means

- Variation in the **data type**.
- Variation in the **length** of the arguments.
- Variation in the **order of occurrence** of the arguments.

## Important Notes

- We can overload both **static** and **non-static** methods.
- We can overload the **main** method.

---

## Example 1: WhatsApp send() — Overloading by Data Type and Length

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
        WhatsApp W1 = new WhatsApp ( );
        W1.send (123);
        W1.send ("hello");
        W1.send (126 ,"hi");
        W1.send ("bye", 127);
    }
}
```

---

## Example 2: BookMyShow book() — Overloading

```java
class BookMyShow {
    static void book ( int no_seat ) {
        System.out.println ("book by no of seats");
    }
    static void book( String movie_name ) {
        System.out.println ( " movie name");
    }
    void book ( int no_seat , String movie_name ) {
        System.out.println ( "book by no of seats and movie name ");
    }
    void book (String movie , int no_seat ) {
        System.out.println ( "movie name and book by no of seats");
    }
}

class Mainclass {
    public static void main ( String [ ] args ) {
        BookMyShow b1 = new BookMyShow ( );
        b1.book(5);
        b1.book ("KGF");
        b1.book (3 ,"KGF");
        b1.book("KGF", 2);
    }
}
```

---

## Class and Object

- **Class** is a blueprint or a template to create an object.
- **Object** is a real time entity which has its own state and behaviour.
- **State:** defines the non-static variables — what data it can hold.
- **Behaviour:** defines non-static methods and the way it can behave.
- Whenever we create an object we get both state and behaviour.
- The object address will be stored in reference variable.
- Multiple reference variables can hold multiple object addresses.

---

## Summary

Method overloading lets you define multiple methods with the same name but different argument lists (type, count, or order). Both static and non-static methods can be overloaded. The compiler resolves which method to call at compile time — making this **compile-time polymorphism**.
