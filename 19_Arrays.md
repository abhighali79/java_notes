# Arrays in Java

---

## Definition

**Array** is a **linear data structure** used to store **homogeneous type of data** (same data type).

---

## Drawbacks of Arrays

- The **size is fixed** at the time of creation.
- It can store **only homogeneous** type of data.

---

## Array Declaration

**Syntax:** `Datatype [ ] array_name;`

**Example:**
```java
int [ ] arr;
```

---

## Array Size Initialization

**Syntax:** `array_name = new datatype [ size ];`

**Example:**
```java
arr = new int [5];
```

---

## Store Values into an Array

**Syntax:** `array_name [ index ] = values;`

**Example:**
```java
arr [0] = 10;
arr [1] = 20;
arr [2] = 30;
arr [3] = 40;
```

---

## Array Utilization (Print Values)

```java
System.out.println(arr[0]);
System.out.println(arr[1]);
System.out.println(arr[2]);
System.out.println(arr[3]);
System.out.println(arr[4]);    // → Array Index Out of Bound Exception
```

---

## Array Value Re-Initialization

**Syntax:** `array_name [ index ] = new_values;`

**Example:**
```java
arr [3] = 90;
```

---

## To Find Length of an Array

**Syntax:** `array_name.length`

```java
System.out.println(arr.length);

for (int I = 0; I < arr.length; I++) {
    System.out.println(arr[I]);
}
```

---

## Array Declaration and Storing Value Directly

**Syntax:** `Datatype [ ] array_name = { v1, v2, v3, v4 };`

**Example:**
```java
int abb [] = { 10, 20, 30, 40 };
```

**Array visual:**
```
abb →  | 10 | 20 | 30 | 40 | 50 |
index:    0    1    2    3    4
```

---

## Copying the Value of One Array to Another Array

```java
int acc [] = abb;
```

```
acc →  | 10 | 20 | 30 | 40 | 50 |
          0    1    2    3    4
```

*(Both `acc` and `abb` point to the same array in memory)*

---

## Complete Example 1: Integer Array with For Loop

```java
class Array {
    public static void main ( String [ ] args ) {
        int[] arr = new int[3];
        arr [ 0 ] = 10;
        arr [ 1 ] = 20;
        arr [ 2 ] = 30;
        for ( int i=0; i<= arr.length; i++ ) {
            System.out.println(i + "\t" + arr[i]);
        }
    }
}
```

---

## Complete Example 2: Direct Initialization with For Loop

```java
class Array {
    public static void main ( String [ ] args ) {
        int[] arr = {10, 20, 30, 40};
        System.out.println("index\t values");
        for ( int i=0; i<= arr.length; i++ ) {
            System.out.println(i + "\t" + arr[i]);
        }
    }
}
```

---

## Example 3: Character Array

```java
class Sample {
    public static void main ( String [ ] args ) {
        char [ ] arr = new char [ 3 ];
        arr [ 0 ] = 'A';
        arr [ 1 ] = 'B';
        arr [ 2 ] = 'C';
        System.out.println(" index \t values ");
        for ( int i=0; i<= arr.length; i++ ) {
            System.out.println(" i + " \t" + arr[i] " ");
            // \t → tab space, \n → new line
        }
    }
}
```

---

## Example 4: Boolean Array

```java
class Sample {
    public static void main ( String [ ] args ) {
        boolean [ ] arr = { true, false, true, false };
        for ( int i=0; i<= arr.length; i++ ) {
            System.out.println(" i + " \t" + arr[i] " ");
        }
    }
}
```

---

## Important Notes

- Array index starts at **0**.
- If you access an index beyond the array size, you get **ArrayIndexOutOfBoundsException**.
- If a value is not stored at a particular index, the **default value** is printed (0 for int, `null` for String, `false` for boolean, `'\u0000'` for char).
- `\t` → tab space
- `\n` → new line

---

## Summary

Arrays are linear, fixed-size, homogeneous data structures. Declaration: `datatype[] arr;`, Size initialization: `arr = new datatype[size];`, Direct initialization: `datatype[] arr = {v1, v2, v3};`. Access via index (0-based). Use `.length` to get size. Access beyond bounds throws `ArrayIndexOutOfBoundsException`.
