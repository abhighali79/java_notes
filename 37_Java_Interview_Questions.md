# Java Interview Questions & Answers

> **Source:** Pages 146–160 of the Java Notes PDF  
> These are the interview questions as written in the original notes.

---

## Section 1: Java Basics

### Q1. What is Java?
Java is an object oriented programming language and high-level programming language which is used to develop software.

### Q2. List features of Java?
Object Oriented, Platform Independent, Robust, Interpreted, Multi-threaded, Secured, Compiled and Interpreted, High Performance, Simple and Easy.

### Q3. What are the supported platforms by Java Programming Language?
Java runs on a variety of platforms, such as Windows, Mac OS, and the various versions of UNIX/Linux like HP-Unix, Sun Solaris, Redhat Linux, Ubuntu, CentOS, etc.

### Q4. What is JVM? Why is Java called Platform Independent?
JVM is wholly responsible to execute the java program. JRE is installed in each and every electronics device and `.class` file can be executed on any electronic device — hence Java is platform independent.

### Q5. What is the difference between JIT, JDK and JRE?
- **JIT** — Wholly responsible to convert `.class` file to binary format.
- **JDK** — Wholly responsible to execute the java program (contains all library files and utilities).
- **JRE** — It is an environment setup provided to run the java program.

### Q6. List two Java IDEs?
NetBeans, Eclipse, etc.

### Q7. List some Java keywords unlike C, C++ keywords?
Some Java keywords: `import`, `super`, `finally`, etc.

### Q8. What are the Types by Java?
1) Class  2) enum  3) Annotation  4) Interface

### Q9. What are the Data Types supported by Java?
`byte` • `short` • `int` • `long` • `float` • `double` • `Boolean` • `char`

### Q10. What is the default value of byte datatype in Java?
Default value of byte datatype is **0**.

### Q11. What is the default value of float and double datatype in Java?
Default value of float is `0.0f` (unique) and for double it's `0.0d`.

### Q12. When a byte datatype is used?
This data type is used to save space in large arrays, mainly in place of integers, since a byte is four times smaller than an int.

### Q13. What is Variable?
Variable is a named memory location which is used to store some values or data and it can change N number of times during execution.

### Q14. What kind of variables a class can consist of?
A class consists of Local variables and global variables.

### Q15. What is a Local Variable?
Any variable which is declared within the method is called a local variable.

### Q16. What is a Global Variable?
Any variable which is declared outside the method and inside the class is called a Global variable.

### Q17. What is Method?
Method is a block of statements which will get executed whenever it is called or invoked.

---

## Section 2: OOP Concepts

### Q18. What is Static?
Any member of the class declared with a keyword `static` is called a static member of the class.

### Q19. What is Non-Static?
Any member of the class declared without a keyword `static` is called Non-static member of the class.

### Q20. Define composition?
The class having an object of another class is known as composition. It is also called HAS A relationship.

### Q21. What is static initialization block?
Any block which is declared with a keyword `static` is called a static initialization block. SIB is used to initialize static members. SIB will get executed before main method.

### Q22. What is Non-static initialization block?
Any block which is declared without a keyword `static` is called as Instance initialization block. IIB is used to initialize non-static members. IIB will get executed whenever an object is created.

### Q23. What are pass by value and pass by reference?
- **Pass by value** — Calling or invoking a method by passing primitive type of data.
- **Pass by reference** — Calling or invoking a method by passing reference variables.

### Q24. What is a Constructor?
It is a special type of method or special type (member) of the class which is used to initialize data members.

### Q25. How many types of constructors are used in Java?
There are two types:
- **Default Constructor** — Does not accept any value; invoked implicitly by the compiler if no constructor is defined.
- **Parameterized Constructor** — Can initialize instance variables with given values; accepts arguments.

### Q26. What is the purpose of default constructor?
The java compiler creates a default constructor only if there is no constructor in the class.

### Q27. What is `this` keyword?
It is used to point to the current object whenever the local variable and global variable names are same to differentiate between them.

### Q28. What is Method Overriding and Overloading in Java?
- **Method Overloading** — Developing multiple methods with the same name but variation in argument list.
- **Method Overriding** — Developing a method in the subclass with the same name and signature as in the superclass but with different implementation.

### Q29. Define class?
Class is a blueprint or a template to create an object.

### Q30. What do you mean by Object?
Object is a real time entity which has its own state and behaviour.

### Q31. List the three steps for creating an Object for a class?
An Object is first **declared**, then **instantiated**, and then it is **initialized**.

### Q32. What is Singleton class?
Singleton class controls object creation, limiting the number to one but allowing the flexibility to create more objects if the situation changes.

### Q33. What is Inheritance?
Inheriting the property from one class to another class is called Inheritance.

### Q34. Types of Inheritance?
1. Single level Inheritance  2. Multi-level Inheritance  3. Hierarchical Inheritance  4. Multiple Inheritance  5. Hybrid Inheritance

### Q35. Is there any limitation of using Inheritance?
Yes, since inheritance inherits everything from the super class and interface, it may make the subclass too clustering and sometimes error-prone when dynamic overriding or dynamic overloading in some situation.

### Q36. When super keyword is used?
In the case of method overriding, along with the sub class implementation, if we need super class implementation thus we should go for `super.method_name`.

### Q37. Does Java support multiple inheritance?
No, Java does not support multiple inheritance. Each class is able to extend only one class, but is able to implement more than one interface.

### Q38. What is type casting?
Converting from one type to another type is called Type casting.

### Q39. What is Polymorphism?
An object showing different behaviour at different stages of its lifecycle is called polymorphism.

### Q40. What is compile time polymorphism?
The method declaration getting binded to its definition at the compile time by the compiler based on the arguments passed is called "compile time polymorphism".

### Q41. What is runtime polymorphism or dynamic method dispatch?
The method declaration gets binded to its definition at the run time by the JVM based on the object created is called "run time polymorphism".

### Q42. What is Dynamic Binding and late binding?
- **Dynamic binding** — The method declaration gets binded to its definition at the rebinded.
- **Late binding** — The method declaration gets binded to its definition at the run time.

### Q43. What is Abstraction?
Hiding the complexity of the system and exposing only the required functionality to the end user is called abstraction.

### Q44. What is Abstract class?
Any class which is declared with a keyword `abstract` is called "Abstract class".

### Q45. When Abstract methods are used?
Any method which is declared with a keyword `abstract` is called "Abstract method".

### Q46. What is Encapsulation?
It is one of the OOP principles. Java is by default encapsulated.

### Q47. What is the primary benefit of Encapsulation?
The main benefit of encapsulation is the ability to modify our implemented code without breaking the code of others who use our code. Encapsulation gives maintainability, flexibility and extensibility to our code.

### Q48. What is an Interface?
Interface is by default abstract and it is a pure abstract body.

### Q49. Give some features of Interface?
- Interface cannot be instantiated.
- An interface does not contain any constructors.
- All of the methods in an interface are abstract.

### Q50. Define Packages in Java?
It is a folder structure which is used to store similar kind of files. The packages should be created always in the reverse order.

### Q51. Why Packages are used?
Packages are used in Java in-order to prevent naming conflicts, to control access, to make searching/locating and usage of classes, interfaces, enumerations and annotations, etc., easier.

### Q52. What do you mean by Access Modifier?
Access specifier is used to restrict the access from one class to another class (or) from one package to another package.

### Q53. What is Private access modifier?
Any member of the class declared with a keyword `private` is called a private access specifier.

### Q54. What is Default / Package Level access modifier?
If we declare any member of the class without any access specifier (or) keyword is called as default access specifier.

### Q55. What is protected access modifier?
Any members of the class declared with the keyword `protected` is called a protected member of the class.

### Q56. What is public access modifier?
Any members of the class declared with a keyword `public` is called a "public access specifier".

---

## Section 3: String & Threads

### Q57. Why is String class considered immutable?
When multiple reference variables are pointing to a single object and if one of the reference variables de-references with the current object it will not affect other reference variable. This is why it is immutable.

### Q58. Why is String Buffer called mutable?
The String class is considered as immutable, so that once it is created a String object cannot be changed. If there is a necessity to make a lot of modifications to Strings of characters then String Buffer should be used.

### Q59. What is the difference between String Buffer and StringBuilder class?
Use StringBuilder whenever possible because it is faster than String Buffer. But, if thread safety is necessary then use String Buffer objects.

### Q60. What is Thread?
Thread is an extension instance which owns its own CPU time and memory.

### Q61. What do you mean by Multithreaded program?
Processing multiple threads simultaneously is called multi-threading.

### Q62. What is Sleep method?
Sleep method is a static method which pauses its execution for few milliseconds.

### Q63. What is multi-tasking?
A process of executing multiple tasks simultaneously is called multi-tasking.

### Q64. What is Synchronized?
- Processing **one by one** thread is called Synchronized.
- Processing **multiple threads simultaneously** is called "non-Synchronized".

### Q65. What are the two ways in which Thread can be created?
Thread can be created by:
1. Implementing Runnable interface
2. Extending the Thread class

### Q66. What invokes a thread's run method?
After a thread is started, via its `start` method of the Thread class, the JVM invokes the thread's `run` method when the thread is initially executed.

### Q67. Describe life cycle of thread?
A thread is an execution in a program. The life cycle of a thread includes: **Newborn state, Runnable state, Running state, Blocked state, Dead state**.

### Q68. What is the difference between processes and threads?
A process is an execution of a program, while a Thread is a single execution sequence within a process. A process can contain multiple threads. A Thread is sometimes called a lightweight process.

### Q69. What is the difference between yielding and sleeping?
- When a task invokes its **yield** method → returns to the **ready state**.
- When a task invokes its **sleep** method → returns to the **waiting state**.

### Q70. How does multi-threading take place on a computer with a single CPU?
The operating system's task scheduler allocates execution time to multiple tasks. By quickly switching between executing tasks, it creates the impression that tasks execute sequentially.

---

## Section 4: Exception Handling

### Q71. What is an Exception?
It is an event triggered during the execution of the program which interrupts the execution and stops it abruptly/suddenly. Handling this event by using `try` and `catch` or `throws` is called "Exception handling".

### Q72. What do you mean by Checked Exceptions?
Any exception which is caught by the compiler at the compile time — this is called COMPILE TIME EXCEPTION.

### Q73. Explain Runtime Exceptions?
Any exception which is not caught at the compile time and found at the run time is called as RUNTIME EXCEPTION.

### Q74. Which are the two subclasses under Exception class?
The Exception class has two main subclasses: **IO Exception class** and **Runtime Exception class**.

### Q75. When throws keyword is used?
It is used to throw the exception of throwable type. It will be written internally.

### Q76. When throw keyword is used?
An exception can be thrown, either a newly instantiated one or an exception that you just caught, by using `throw` keyword.

### Q77. How finally used under Exception Handling?
Finally block is a block in exceptional handling which will get executed mandatorily even though the exception is addressed or not addressed.

### Q78. What is Null Pointer Exception?
A Null Pointer Exception is thrown when calling the instance method of a null object, accessing or modifying the field of a null object etc.

### Q79. When Arithmetic Exception is thrown?
The Arithmetic Exception is thrown when integer is divided by zero or taking the remainder of a number by zero. It is never thrown in floating-point operations.

### Q80. Which arithmetic operations can result in the throwing of an Arithmetic Exception?
Integer `/` and `%` can result in the throwing of an Arithmetic Exception.

### Q81. If a variable is declared as private, where may the variable be accessed?
A private variable may only be accessed within the class in which it is declared.

### Q82. What class of exceptions are generated by the Java run-time system?
The Java runtime system generates **Runtime Exception** and **Error** exceptions.

### Q83. Can try statements be nested?
**Yes.**

### Q84. Is it necessary that each try block must be followed by a catch block?
It is not necessary that each try block must be followed by a catch block. It should be followed by either a catch block or a finally block.

---

## Section 5: Collections & File I/O

### Q85. What is the Collections API?
Collections is a unified architecture which consists of interface and class.

### Q86. Does garbage collection guarantee that a program will not run out of memory?
Garbage collection does not guarantee that a program will not run out of memory. It is possible for programs to use up memory resources faster than they are garbage collected.

### Q87. Explain Set Interface?
It is a collection of elements which cannot contain duplicate elements. The Set interface contains only methods inherited from Collection and adds the restriction that duplicate elements are prohibited.

### Q88. Explain Tree Set?
It is a Set implemented when we want elements in a sorted order.

### Q89. What is Comparable Interface?
It is used to sort collections and arrays of objects using the `collections.sort` and `java.util`. The objects of the class implementing the Comparable interface can be ordered.

### Q90. Why Vector class is used?
The Vector class provides the capability to implement a growable array of objects. Vector proves to be very useful if you don't know the size of the array in advance, or you just need one that can change sizes over the lifetime of a program.

### Q91. What are the advantages of Array List over arrays?
Array List can grow dynamically and provides more powerful insertion and search mechanisms than arrays.

### Q92. Why deletion in Linked List is fast than Array List?
Deletion in linked list is fast because it involves only updating the next pointer in the node before the deleted node and updating the previous pointer in the node after the deleted node.

### Q93. How do you decide when to use Array List and Linked List?
- Use **LinkedList** if you need to frequently add and remove elements from the middle of the list and only access the list elements sequentially.
- Use **ArrayList** if you need to support random access, without inserting or removing elements from any place other than the end.

### Q94. What is a Values Collection View?
It is a collection returned by the `values()` method of the Map Interface. It contains all the objects present as values in the map.

### Q95. Which package is used for pattern matching with regular expressions?
`java.util.regex` package is used for this purpose.

### Q96. java.util.regex consists of which classes?
`java.util.regex` consists of three classes: **Pattern class**, **Matcher class**, and **Pattern Syntax Exception class**.

### Q97. What is finalize method?
It is possible to define a method that will be called just before an object's final destruction by the garbage collector. This method is called `finalize`, and it can be used to ensure that an object terminates cleanly.

### Q98. What is the purpose of File class?
It is used to create objects that provide access to the files and directories of a local file system.

### Q99. What is the difference between the Reader/Writer class hierarchy and the Input Stream / Output Stream class hierarchy?
- **Reader/Writer** class hierarchy is **character-oriented**.
- **Input Stream / Output Stream** class hierarchy is **byte-oriented**.

### Q100. What are Wrapper classes?
These are classes that allow primitive types to be accessed as objects. Example: Integer, Character, Double, Boolean etc.

### Q101. What is JAR file?
JAR files is Java Archive files and it aggregates many files into one. It holds Java classes in a library. JAR files are built on ZIP file format and have `.jar` file extension.

### Q102. What is a WAR file?
This is Web Archive File used to store XML, Java classes, and Java Server pages. It is used to distribute a collection of Java Server Pages, Java Servlets, Java classes, XML files, static Web pages etc.

### Q103. What is the difference between object oriented programming language and object based programming language?
Object based programming languages follow all the features of OOPs except Inheritance. JavaScript is an example of object based programming languages.

### Q104. Can a constructor be made final?
**No**, this is not possible.

### Q105. What is final class?
Final classes are created so the methods implemented by that class cannot be overridden. It can't be inherited.

### Q106. How many bits are used to represent Unicode, ASCII, UTF-16, and UTF-8 characters?
Unicode requires **16 bits** and ASCII requires **7 bits**. Although the ASCII character set uses only 7 bits, it is usually represented as 8 bits. UTF-8 represents characters using 8, 16, and 18 bit patterns. UTF-16 uses 16-bit and larger bit patterns.

### Q107. Which Java operator is right associative?
The `=` operator is right associative.

### Q108. What is the difference between a break statement and a continue statement?
- **break** — Results in the termination of the statement to which it applies (switch, for, do, while).
- **continue** — Used to end the current loop iteration and return control to the loop statement.

### Q109. What are Class Loaders?
A class loader is an object that is responsible for loading classes. The class `ClassLoader` is an abstract class.

### Q110. What will happen if static modifier is removed from the signature of the main method?
Program throws "No Such Method Error" error at runtime.

### Q111. What is the default value of an object reference declared as an instance variable?
**Null**, unless it is defined explicitly.

### Q112. Can constructor be inherited?
**No**, constructor cannot be inherited.

### Q113. What is the difference between the >> and >>> operators?
- `>>` carries the **sign bit** when shifting right.
- `>>>` **zero-fills** bits that have been shifted out.

### Q114. Does Java allow Default Arguments?
**No**, Java does not allow Default Arguments.

### Q115. Where import statement is used in a Java program?
Import statement is allowed at the beginning of the program file after the package statement.

### Q116. Can an Interface extend another Interface?
**Yes**, an Interface can inherit another Interface. For that matter, an Interface can extend more than one Interface.

### Q117. Which object oriented Concept is achieved by using overloading and overriding?
**Polymorphism**.

### Q118. Can a double value be cast to a byte?
**Yes**, a double value can be cast to a byte.

### Q119. Is there any need to import java.lang package?
**No**, `java.lang` package is imported by default.

---

## Summary

This section covers 119 Java interview questions spanning: Java basics, OOP principles (inheritance, polymorphism, abstraction, encapsulation), constructors, threading, exception handling, collections framework, file I/O, and miscellaneous Java concepts. These serve as quick-revision Q&A for exams and technical interviews.
