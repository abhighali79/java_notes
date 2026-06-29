# File Handling in Java

---

## Definition

**File** is nothing but a collection of similar kind of files or data.

- In Java, `File` is a class which belongs to `java.io` package — which should be imported **explicitly**.
- In a file we can have **non-static methods**.

---

## File Class Methods

| Method | Description |
|--------|-------------|
| `mkdir()` | Make directories |
| `createNewFile()` | Helps to create the file |
| `exists()` | Checks whether the file is present or not; returns **true** if present, else **false** |
| `delete()` | Helps to delete the file in the given path |

---

## Example 1: Create Folder, Check Existence, Delete

```java
package filehandlingtopic;
import java.io.file;
class Demo {
    public static void main (String [ ] args) {
        File f1 = new File ("d://java batch");
        if (f1.mkdir ()) {
            System.out.println ("folder created ");
        } else {
            System.out.println ("folder created ");
        }
        if (f1.exists ()) {
            System.out.println ("folder exits");
        } else {
            System.out.println ("folder does not exits");
        }
        if (f1.delete ()) {
            System.out.println ("folder is deleted ");
        } else {
            System.out.println ("folder is not deleted ");
        }
    }
}
// o/p → folder created   exists   file deleted
```

---

## Example 2: Create a Text File

```java
package filehandlingtopic;
import java.io.file;
import java.io.Ioexception;
public class Sample {
    public static void main (String [ ] args) throws IO_exception {
        File f1 = new File ();
        if (f1.createNewfile ()) {
            System.out.println ("file created ");
        } else {
            System.out.println ("file not created ");
        }
    }
}
// o/p → file created
```

---

## File Writer and File Reader

- **File writer** and **file reader** are inbuilt classes which belong to `java.io` package.
- **File writer** class helps to **write** the data into the file.
- **File reader** helps to **read** the data from the file.

---

## Example 3: Write Data to File (FileWriter)

```java
package filehandlingtopic;
import java.io.file;
import java.io.Ioexception;
import java.io.filewriter;
public class Sample {
    public static void main (String [ ] args) throws IO_exception {
        File f1 = new File ("D://rcb.txt");
        Filewriter fw = new Filewriter (f1);
        Fw.Write("hello I will get job");
        System.out.println ("Data is written ");
        Fw.Flush ();
    }
}
// o/p → Data is written
```

---

## Example 4: Read Data from File (FileReader)

```java
package filehandler;
import java.io.file;
import java.io.fileReader;
public class Sample {
    public static void main (String [ ] args) throws IO_exception {
        File f1 = new File ("D://rcb.txt");
        FileReader fr = new FileReader (f1);
        Char [ ] arr = new char[(int) f1.length ()];
        Fr.read(arr);
        String s1 = new String(arr);
        System.out.println (s1);
    }
}
// o/p → hello I will get job
```

---

## Example 5: BufferedWriter — Write Multiple Lines

```java
package filehandlingtopic;
import java.io.Bufferdwriter;
import java.io.file;
import java.io.Ioexception;
import java.io.filewriter;
public class Sample {
    public static void main (String [ ] args) throws IO_exception {
        File f1 = new File ("D://rcb.txt");
        FileWriter fw = new FileWriter (f1, true);   // true = append mode
        BufferdWriter bw = new BufferdWriter (fw);
        Bw.write("hello");
        Bw.line ();
        Bw.write("hello");
        Bw.line ();
        System.out.println ("data is written");
        Bw.flush ();
    }
}
```

---

## Example 6: BufferedReader — Read Multiple Lines

```java
package filehandlingtopic;
import java.io.BufferdReader;
import java.io.file;
import java.io.Ioexception;
import java.io.filewriter;
public class Sample {
    public static void main (String [ ] args) throws IO_exception {
        File f1 = new File ("D://rcb.txt");
        FileReader fw = new FileReader (f1);
        BufferdReader br = new BufferdReader (fr);
        String s1 = br.readline();
        while (s1 != null) {
            System.out.println (s1);
            s1 = br.readline();
        }
    }
}
// o/p → hello   hello   hello   hello
```

---

## Data Class

- `Data` is a class which belongs to `java.util.package` which has inbuilt methods to get the data.

```java
package filehandlingtopic;
import java.util.data;
public class Sample {
    public static void main (String [ ] args) throws IO_exception {
        Data d1 = new Data ();
        System.out.println (d1.getdate());
        System.out.println (d1.getmonth());
    }
}
// o/p → 22  02
```

---

## FileInputStream and FileOutputStream

- **FileInputStream** and **FileOutputStream** are input classes which belong to `java.io` package.
- They help to **read and write media files** (binary files like images).

---

## Example 7: Read Image and Write with Different Name

```java
package qsp;
import java.io.file;
import java.io.*;
public class Sample {
    public static void main (String [ ] args) throws IO_exception {
        File f1 = new File ("D://k.jpg");
        File inputstream fin = new File inputstream (f1);
        Byte [ ] arr = new byte [(int) f1.length ()];
        Fin.read (arr);
        File outputstream fout = new File outputstream ("D://rak.jpg");
        Fout.write (arr);
        Fout.flush ();
        System.out.println ("rcb is back");
    }
}
```

---

## Singleton Design Pattern

**Singleton design pattern** means restricting the object creation to **1 throughout the lifecycle of the application**.

```java
class Sample {
    static int count = 0;
    int a = 10;
    static Sample s1;

    private Sample () {
        count++;
    }

    public static Sample getInstance () {
        if (count < 1) {
            s1 = new Sample ();
        }
        return s1;
    }

    public static void Instance (int y) {
        s1.a = y;
    }
}

class Mainclass {
    public static void main (String [ ] args) {
        Sample s2 = Sample.getInstance ();
        System.out.println (s2.a);
        Sample s3 = Sample.getInstance ();
        System.out.println (s3.a);
        Sample.setInstance (126);
        System.out.println (s3.a);
    }
}
```

---

## Summary

Java File handling uses the `java.io` package. The `File` class provides `mkdir()`, `createNewFile()`, `exists()`, `delete()`. `FileWriter`/`FileReader` for character streams; `BufferedWriter`/`BufferedReader` for efficient multi-line I/O; `FileInputStream`/`FileOutputStream` for binary streams (images, media). Singleton pattern restricts object creation to one instance throughout the application lifecycle.
