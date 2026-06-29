# Additional Collections Topics in Java

---

## Storing User-Defined Objects in ArrayList

```java
package collection_topic;
import java.util.Arraylist;

class Mobile {
    int mob_cost;
    String mob_name;
    String mob_color;

    Mobile (int mob_cost, String mob_name, String mob_color) {
        this.mob_cost = mob_cost;
        this.mob_name = mob_name;
        this.mob_color = mob_color;
    }

    public static void main (String [] args) {
        Mobile m1 = new Mobile (25000, "oneplus 6", "black");
        System.out.println(m1.mob_cost);
        System.out.println(m1.mob_name);
        System.out.println(m1.mob_color);
    }
}
```

---

## ArrayList with User-Defined Objects

```java
package collection_topic;
import java.util.Arraylist;

class Mobile {
    void call () {
        System.out.println ("missed call");
    }
}

class Sample {
    public static void main (String [] args) {
        Arraylist <mobile> l1 = new Arraylist <mobile> ();
        l1.add(new Mobile ());
        l1.add(new Mobile ());
        l1.add(new Mobile ());
        Mobile o1 = (Mobile) l1.get(0);
        o1.call ();
    }
}
```

---

## Traversing ArrayList in Reverse Order

```java
package collection_topic;
import java.util.Arraylist;

class Sample {
    public static void main (String [] args) {
        Arraylist l1 = new Arraylist ();
        l1.add(80);
        l1.add(20.56);
        l1.add('A');
        l1.add("hello");
        l1.add(10);

        for (int i = l1.size() - 1; i >= 0; i--) {
            System.out.println(l1.get(i));
        }
    }
}
// o/p → 10  A  80
```

---

## Arrays Utility Class

`Arrays` is a class which belongs to `java.util` package. It has inbuilt methods like `sort`, `stream` which help to find maximum values.

### `asList()` — Convert Array to List

```java
class Array {
    static List asList (int [] acc) {
        List l1 = new Arraylist ();
        l1.add(acc[0]);
        l1.add(acc[1]);
        l1.add(acc[2]);
        return l1;
    }
}
```

### Example: Arrays.asList()

```java
package collectiontopic;
import java.util.Arraylist;
import java.util.Arrays;
import java.util.collections;
import java.util.list;
public class Sample {
    public static void main (String [ ] args) {
        int [ ] arr = { 100, 200, 300 };
        List l2 = Arrays.asList (arr);
    }
}
```

---

## Summary

ArrayList can store user-defined objects using generics (`ArrayList<Mobile>`). Retrieve objects with `get(index)` and cast to the specific type. Traverse in reverse using a decrementing for loop from `size()-1` to 0. The `Arrays` utility class (`java.util`) provides `asList()` to convert arrays to lists, `sort()` to sort arrays, and `stream()` for functional operations.
