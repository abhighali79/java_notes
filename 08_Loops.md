# Loops in Java

---

## Definition

Whenever the **starting and ending range** is given, we use a **for loop**.

---

## for Loop

### Syntax

```java
for ( initialization ; condition ; increment (++) / decrement (--) )
{
    // statements
}
```

---

### Examples

**Example 1: Print "cool" 4 times**
```java
for ( int i=1 ; i<=4 ; i++ )
{
    System.out.println("cool");    // Output: cool, cool, cool, cool
}
```

**Example 2: Print numbers 1 to 10**
```java
for ( int i=1 ; i<=10 ; i++ )
{
    System.out.println(i);    // Output: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
}
```

**Example 3: Print numbers 10 to 1 (reverse)**
```java
for ( int i=10 ; i>=1 ; i-- )
{
    System.out.println(i);    // Output: 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
}
```

**Example 4: Without using semicolon**
```java
for ( int i=1 ; i<=n ; System.out.println(i) )
    i++;
```

---

## Important Notes

- Initialization: Sets the starting value of the loop counter.
- Condition: Checked before each iteration; if `false`, loop ends.
- Increment/Decrement: Updates the loop counter after each iteration.

---

## Summary

The `for` loop is used when the start and end range is known. It has three parts: initialization, condition, and increment/decrement. It iterates from the start value to the end condition, executing the body on each iteration.
