# Collections Framework in Java

---

## Definition

**Collections** is a unified architecture which consists of interfaces and classes.

- All collections classes and interfaces belong to `java.util.package`.
- Collections overcomes the **drawbacks of arrays**:

| Array Drawback | Collection Solution |
|---------------|---------------------|
| Size is fixed | Size is **dynamic** (grows by 50%) |
| Stores only homogeneous data | Can store **heterogeneous** type of data |

---

## Key Properties

1. In collection, the size is **dynamic** — grows its size by **50%**.
2. The **default capacity** is **10**.

**Capacity formula:**
$$
\text{New Capacity} = \text{current capacity} \times \frac{3}{2} + 1 = 10 \times \frac{3}{2} + 1 = 16
$$

3. It can store **heterogeneous** type of data.

---

## Collection Framework Hierarchy

```mermaid
graph TD
    A["Collection (I)"] --> B["List (I)\nIndexed, allow duplicate"]
    A --> C["Queue (I)\nNot Indexed, allow duplicate"]
    A --> D["Set (I)\nNot indexed, doesn't allow duplicate"]
    B --> E["ArrayList ©"]
    B --> F["Vector ©"]
    F --> G["Stack ©"]
    B --> H["LinkedList ©"]
    C --> H
    C --> I["PriorityQueue ©"]
    D --> J["HashSet ©"]
    J --> K["LinkedHashSet ©"]
    D --> L["TreeSet ©"]
```

### 3 Sub-interfaces of Collection

1. **List** — Indexed, allows duplicates
2. **Queue** — Not indexed, allows duplicates
3. **Set** — Not indexed, does NOT allow duplicates

---

## Comparison: Array, Collections, String

| | Array | Collections | String |
|--|-------|------------|--------|
| Length/Size | `arr.length` | `L1.size()` | `S1.length()` |

---

## Collections (c) class

`Collections` is a class (capital C) which belongs to `java.util.package`. It has inbuilt methods like `sort`, `binarySearch`.

```
Collections (c)
├── sort ()
└── binary search()
```

---

# 1. LIST Interface

**List** is an interface which belongs to `java.util.package`.

**When to use:** Whenever we want to store upon index and allow duplicates.

### Features of List

- Size is dynamic.
- Can store heterogeneous type of data.
- It is **indexed** type of collection.
- It **allows duplicates**.
- It **allows null**.
- It will follow **order of insertion**.
- Since it is indexed type, we can do **random access**.

### List Sub-classes

1. ArrayList
2. Vector
3. LinkedList
4. Stack

---

## 1.1 ArrayList

ArrayList is a class which **implements List interface**.

### Features of ArrayList

- Size is dynamic (grows by **50%**).
- Can store heterogeneous type of data.
- It is indexed type of collection.
- It allows duplicates.
- It allows null.
- It will follow order of insertion.
- Since it is indexed, we can do random access.
- It is **NOT synchronized**.
- Since it is not synchronized, the **performance is fast**.

### ArrayList Class Structure

```java
package java.util;
class Arraylist {
    void add (object obj)
    void add (int index, object obj)
    void addAll (collection)
    void addAll (int index, collection)
    void remove ()
    void removeAll ()
    void retainAll ()
    void get (int index)
}
```

### ArrayList Examples

**Example 1: add(object obj)**
```java
package collectiontopic;
import java.util.Arraylist;
public class Sample {
    public static void main (String [ ] args) {
        Arraylist l1 = new Arraylist ();
        l1.Add (10);
        l1.Add (20.56);
        l1.Add ('A');
        l1.Add (11);
    }
}
// o/p → 10, 20.56, A, 11
```

**Example 2: add(int index, object obj)**
```java
Arraylist l1 = new Arraylist ();
l1.Add (10);
l1.Add (20.56);
l1.Add ('A');
l1.Add (11, " hello ");
l1.Add (11);
// o/p → 10, 20.56, A, 11 hello, 11
```

**Example 3: addAll(collection)**
```java
Arraylist l1 = new Arraylist ();
l1.Add (10); l1.Add (20); l1.Add (30);

Arraylist l2 = new Arraylist ();
l2.Add ('A'); l2.Add ('B'); l2.Add ('C');

System.out.println("---- A----");
System.out.println("l1 → " + l1);
System.out.println("l2 → " + l2);
l1.addAll (l2);
System.out.println("---- B----");
System.out.println("l1 → " + l1);
System.out.println("l2 → " + l2);
// o/p A: L1→[10,20,30]  l2→[A,B,C]
//     B: L1→[10,20,30,A,B,C]  l2→[A,B,C]
```

**Example 4: addAll(int index, collection)**
```java
l1.addAll (1, l2);
// o/p A: L1→[10,20,30]  l2→[A,B,C]
//     B: L1→[10,A,B,C,20,30]  l2→[A,B,C]
```

**Example 5: remove()**
```java
Arraylist l1 = new Arraylist ();
l1.Add ("Bangalore"); l1.Add ("Nelamangala"); l1.Add ("Rajajinagar");
System.out.println("l1 → " + l1);          // [Bangalore, Nelamangala, Rajajinagar]
l1.remove ("Rajajinagar");
System.out.println("l2 → " + l1);          // [Bangalore, Nelamangala]
l1.remove (0);
System.out.println("l3 → " + l1);          // [Nelamangala]
// o/p: L1→[Bangalore, Nelamangala, Rajajinagar]
//      l2→[Bangalore, Nelamangala]
//      l3→[Nelamangala]
```

**Example 6: retainAll() — keeps duplicates in l2 w.r.t l1**
```java
l1 → [10,20,30,40]   l2 → [30,40,50,60]
l1.retainAll(l2);
// After B: L1→[30,40]   l2→[30,40,50,60]
```

**Example 7: removeAll() — removes duplicates in l2 w.r.t l1**
```java
l1 → [10,20,30,40]   l2 → [30,40,50,60]
l1.removeAll(l2);
// After B: L1→[10,20]   l2→[30,40,50,60]
```

**Example 8: get(int index) + for loop**
```java
Arraylist l1 = new Arraylist ();
l1.Add (10); l1.Add (20); l1.Add (30); l1.Add (40);
for (int I = 0; i < l1.Size; i++) {
    System.out.println(l1.Get(I));
}
```

**Example 9: Collections.sort()**
```java
import java.util.Arraylist;
import java.util.collections;
Arraylist l1 = new Arraylist ();
l1.Add (10); l1.Add (20); l1.Add (30); l1.Add (40);
System.out.println("l1 → " + l1);
Collections.Sort(l1);
System.out.println("l2 → " + l1);
// o/p: l1→[10,20,30,40]  l2→[30,40,210,410]
```

### ArrayList Constructor Overloading

1. `ArrayList()` — default capacity 10
2. `ArrayList(int initial_capacity)` — user-defined capacity
3. `ArrayList(collection c)` — copy from one collection to another

---

## 1.2 Vector

Vector is a class which **implements List interface**.

- Default capacity of vector is **10**.

### Features of Vector

- Size is dynamic (grows by **100%**).
- Can store heterogeneous type of data.
- It is indexed type of collection.
- It allows duplicates.
- It allows null.
- It will follow order of insertion.
- Since it is indexed, we can do random access.
- It is **synchronized**.
- Since it is synchronized, the **performance is slow**.

### Vector Example

```java
package collectiontopic;
import java.util.Vector;
public class Sample {
    public static void main (String [ ] args) {
        Vector l1 = new Vector ();
        l1.Add (10); l1.Add (20.56); l1.Add (null); l1.Add (10);
        System.out.println(l1);
        System.out.println("size → " + l1.size);
        System.out.println("capacity → " + l1.capacity);
    }
}
// o/p → [10, 20.56, null, 10], size→4, capacity→10
```

---

## ArrayList vs Vector

| | ArrayList | Vector |
|--|-----------|--------|
| Size growth | 50% | 100% |
| Synchronized | NOT synchronized | Synchronized |
| Performance | Fast | Slow |

---

## 1.3 Linked List

Linked list is a class which has **dual property** (inherits from both List and Queue).

### Features of Linked List

- Size is dynamic.
- Can store heterogeneous type of data.
- It is indexed type of collection.
- It allows duplicates.
- It allows null.
- It will follow order of insertion.
- Since it is indexed, we can do random access.
- It **inherits the properties from both lists and queue**.
- Can use `poll()`, `peek()`, or `get()` to fetch data.

### Linked List Example

```java
package collection_topic;
import java.util.LinkedList;
public class Sample {
    public static void main(String[] args) {
        LinkedList L1 = new LinkedList ();
        L1.add(10); L1.add(20.26); L1.add('A'); L1.add("hello"); L1.add(10);
        System.out.println(L1);
        System.out.println("after get() → " + L1);      // 10 (first element)
        System.out.println(L1.peek());
        System.out.println("after peek() → " + L1);     // 10 (peek keeps list same)
        System.out.println(L1.pool());
        System.out.println("after pool() → " + L1);     // 10 (poll removes first)
    }
}
// o/p: {10, 20.26, A, hello, 10}
//      after get() → {10, 20.26, A, hello, 10}
//      10
//      after peek() → {10, 20.26, A, hello, 10}
//      10
//      after pool() → {10, 20.26, A, hello, 10}
```

---

## 1.4 Stack

Stack is a class which belongs to `java.util.package`. Stack **extends vector class**.

### Features of Stack

- Size is dynamic.
- Can store heterogeneous type of data.
- It is indexed type of collection.
- It allows duplicates.
- It allows null.
- It will follow order of insertion.
- Since it is indexed, we can do random access.
- It follows **"last in first out" (LIFO)**.

---

## For-Each Loop

If we want to traverse a Set (which is not indexed), we should use the **for-each loop**.

### Syntax

```java
for (array_type variable_name : array_name (or) collection_reference_variable) {
    ----
}
```

### Example

```java
String [ ] arr = {"hi", "hello", "cool"};
for (String a : arr) {
    System.out.println(a);
}
```

---

# 2. QUEUE Interface

Queue is an interface which **extends collection interface**.

Queue sub-classes:
1. LinkedList
2. Priority Queue

---

## 2.1 Priority Queue

Priority queue is a class which implements Queue interface — pure queue.

### Features of Priority Queue

- Size is dynamic.
- Can store heterogeneous type of data.
- It is **NOT indexed**.
- It allows duplicates.
- It is **auto sorted**.
- Since it is not indexed, we **cannot fetch elements upon index**.
- To fetch elements use **poll()** and **peek()**.

### poll() method

`poll()` is a non-static member of the queue class which helps to **fetch the topmost element** of the queue and **remove** the element from the queue, and **reduce the size** by 1.

### peek() method

`peek()` is a non-static method of priority queue class which helps to **fetch the topmost element** of the queue but it will **NOT reduce the size** by 1.

### Priority Queue Example

```java
package collection_topic;
import java.util.Priorityqueue;
public class Sample {
    public static void main(String[] args) {
        Priorityqueue L1 = new Priorityqueue ();
        L1.add(100); L1.add(20); L1.add(16); L1.add(10); L1.add(80);
        System.out.println("--- poll----");
        System.out.println(L1);           // [10, 16, 20, 100, 80]
        System.out.println(L1.poll());    // 10
        System.out.println(L1);           // [16, 80, 200, 20]
        System.out.println(L1.poll());    // 16
        System.out.println(L1);           // [20, 80, 100]
        System.out.println(L1.poll());    // 20
        System.out.println(L1);           // [80, 100]
        System.out.println("--- peel----");
        System.out.println(L1);           // [80, 100]
        System.out.println(L1.peek());    // 80
        System.out.println(L1);           // [80, 100]  — unchanged
        System.out.println(L1.peek());    // 80
        System.out.println(L1);           // [80, 100]
        System.out.println(L1.peek());    // 80
        System.out.println(L1);           // [80, 100]
    }
}
```

---

# 3. SET Interface

Set is an interface which **extends collection interface**.

**When to use:** Whenever we want to store elements NOT upon index and NOT allowing duplicates.

Set sub-classes:
1. HashSet
2. LinkedHashSet
3. TreeSet

---

## 3.1 HashSet

HashSet is a class which **implements set interface**.

### Features of HashSet

- Size is dynamic.
- Can store heterogeneous type of data.
- It is **NOT indexed** type of data.
- It will **NOT allow duplicates**.
- It allows null.
- Since it is not indexed, we **cannot do random access**.
- It will **NOT follow order of insertion**.

### HashSet Example

```java
package collection_topic;
import java.util.Hashset;
public class Sample {
    public static void main(String[] args) {
        Hashset L1 = new Hashset ();
        L1.add(10); L1.add(20.56); L1.add('A'); L1.add(10);
        System.out.println("hello");
        System.out.println(L1);
    }
}
// o/p → [A, 20.56, 10, hello]   (no duplicates, no insertion order)
```

---

## 3.2 Linked Hash Set

LinkedHashSet is a class which **extends HashSet**.

### Features of LinkedHashSet

- Size is dynamic.
- Can store heterogeneous type of data.
- It is NOT indexed type of data.
- It will NOT allow duplicates.
- It allows null.
- Since it is not indexed, we cannot do random access.
- It will **follow order of insertion**.

### LinkedHashSet Example

```java
package collection_topic;
import java.util.LinkedHashset;
public class Sample {
    public static void main(String[] args) {
        LinkedHashset L1 = new LinkedHashset ();
        L1.add(10); L1.add(20.56); L1.add('A'); L1.add(10); L1.add("hello");
        System.out.println(L1);
    }
}
// o/p → [10, 20.56, A, hello]   (follows insertion order, no duplicates)
```

---

## 3.3 Tree Set

Tree set is a class which **implements set interface**.

### Features of TreeSet

- Size is dynamic.
- Can store heterogeneous type of data.
- It is NOT indexed type of data.
- It will NOT allow duplicates.
- It allows null.
- Since it is not indexed, we cannot do random access.
- It is **complexity auto sorted**.

### TreeSet Example

```java
package collection_topic;
import java.util.Treeset;
public class Sample {
    public static void main(String[] args) {
        TreeHashset L1 = new TreeHashset ();
        L1.add(100); L1.add(10); L1.add(160); L1.add(10);
        if (l1.contains(160)) {
            System.out.println("it contains 160");
        } else {
            System.out.println("it doesn't contain 160");
        }
        for (object o1 : l1) {
            System.out.println(o1);
        }
    }
}
// o/p → it contains 160   [10, 100, 160]   (sorted, no duplicates)
```

---

## Set Comparison Table

| Feature | HashSet | LinkedHashSet | TreeSet |
|---------|---------|---------------|---------|
| Order | No order | Insertion order | Sorted order |
| Duplicates | No | No | No |
| Indexed | No | No | No |
| Null allowed | Yes | Yes | Yes |

---

# 4. MAP Interface

Map is an interface which belongs to `java.util` package.

**When to use:** Whenever we want to store upon **key and value**.

### Features of Map

- Size is dynamic.
- It can store heterogeneous type of data.
- It stores the elements upon **keys and values**.
- It **cannot** have duplicate keys.
- We **can** have duplicate values.

Map has 3 sub-classes:
1. HashMap
2. LinkedHashMap
3. TreeMap

---

## 4.1 HashMap

HashMap is a class which **implements map interface**.

### Features of HashMap

- Size is dynamic.
- Can store heterogeneous data.
- Stores elements upon keys and values.
- Cannot have duplicate keys.
- Can have duplicate values.
- It will **NOT follow order of insertion**.

### HashMap Example

```java
package intro;
import java.util.Hashmap;
public class Sample {
    public static void main(String[] args) {
        HashMap <String, Integer> L1 = new HashMap <String, Integer> ();
        L1.put("virat", 123);
        L1.put("Rakesh", 321);
        System.out.println(L1);
    }
}
// o/p → {virat 123, Rakesh 321}
```

---

## 4.2 Linked Hash Map

LinkedHashMap is a class which **implements map interface**.

### Features of LinkedHashMap

- All features of HashMap +
- It will **follow order of insertion**.

### LinkedHashMap Example

```java
package intro;
import java.util.LinkedHashmap;
public class Sample {
    public static void main(String[] args) {
        Linked HashMap <String, Integer> L1 = new Linked HashMap <String, Integer> ();
        L1.put("virat", 123);
        L1.put("Rakesh", 321);
        System.out.println(L1);
    }
}
// o/p → {virat 123, Rakesh 321}
```

---

## 4.3 Tree Map

Tree map is a class which **implements map interface**.

### Features of TreeMap

- Size is dynamic.
- Can store heterogeneous data.
- Stores elements upon keys and values.
- Cannot have duplicate keys.
- Can have duplicate values.
- It is **completely auto sorted** based on key.
- It **sorts based on ASCII values**.

### TreeMap Example

```java
package intro;
import java.util.Treemap;
public class Sample {
    public static void main(String[] args) {
        Tree Map <String, Integer> L1 = new Tree Map <String, Integer> ();
        L1.put("virat", 123);
        L1.put("Rakesh", 321);
        System.out.println(L1);
    }
}
// o/p → {virat 123, Rakesh 321}
```

---

## Collections Framework Summary Table

| Class | Interface | Indexed | Duplicates | Order | Synchronized |
|-------|-----------|---------|------------|-------|-------------|
| ArrayList | List | Yes | Yes | Insertion | No (fast) |
| Vector | List | Yes | Yes | Insertion | Yes (slow) |
| LinkedList | List+Queue | Yes | Yes | Insertion | No |
| Stack | List | Yes | Yes | LIFO | Yes |
| PriorityQueue | Queue | No | Yes | Auto-sorted | No |
| HashSet | Set | No | No | No order | No |
| LinkedHashSet | Set | No | No | Insertion | No |
| TreeSet | Set | No | No | Sorted | No |
| HashMap | Map | By key | No (key) | No order | No |
| LinkedHashMap | Map | By key | No (key) | Insertion | No |
| TreeMap | Map | By key | No (key) | Sorted by key | No |

---

## Summary

Collections framework provides a unified architecture for storing and manipulating groups of objects. Key interfaces: List (indexed, duplicates allowed), Queue (FIFO/priority), Set (no duplicates), Map (key-value pairs). Default capacity 10, grows 50% for ArrayList. Use Collections class for sort/search utilities.
