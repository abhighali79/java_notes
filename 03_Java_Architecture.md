# Java Architecture

---

## Architecture Diagram

```
+-------------------+       cmd / command prompt
| Notepad /         |   +---------------------------+   +----------------------+
| Edit Plus         |   |   Java Compiler (javac)   |   | Java Interpreter     |
|                   |-->|                           |-->| (java)               |--> Output
| Source Code       |   |  Generates: .class file   |   |                      |   (Screen)
| (Human readable   |   |                           |   | JVM executes         |
|  format)          |   | Compile-time errors:      |   | Run-time errors:     |
+-------------------+   | - Syntax                  |   | - Read line by line  |
                         | - Rules                   |   | - Execute            |
                         | - Translate               |   | - Translate          |
                         +---------------------------+   +----------------------+
```

**Explanation:**

1. **Source Code** — Written in Notepad / Edit Plus; saved with `.java` extension.
   - File path: `c:/pgmfiles/java/Jdk 1.8/bin`
2. **Java Compiler (`javac`)** — Checks for: 1) Syntax, 2) Rules, 3) Translates `.java` → `.class` file.
   - If violations exist → **Compile-time error**
   - If no violations → generates `.class` file
3. **`.class` file** — Intermediate code in **bytecode format** (cannot be understood by humans or machines directly).
4. **Java Interpreter (`java` / JVM)** — Reads the `.class` file line by line, executes it, translates bytecode to binary.
   - Abnormal statements (e.g., `1/0` → Arithmetic Exception) cause **runtime errors**.

---

## Key Components

### JIT — Just In Time Compiler

- Wholly responsible to **convert `.class` file to binary format**.

---

### JVM — Java Virtual Machine

- Wholly responsible to **execute the Java program**.

---

### JRE — Java Runtime Environment

- It is an **environment setup** provided to run the Java program.

---

### JDK — Java Development Kit

- Contains all **library files and utilities** to develop Java software.
- All Java programs execute from **left to right** and **top to bottom**.

---

## Java Software (JDK) Versions

| | | | |
|---|---|---|---|
| JDK 1.0 | JDK 1.4 | JDK 1.8 | JDK 1.12 |
| JDK 1.1 | JDK 1.5 / 5.0 | JDK 1.9 | JDK 1.13 |
| JDK 1.2 | JDK 1.6 | JDK 1.10 | JDK 1.14 ← latest version |
| JDK 1.3 | JDK 1.7 | JDK 1.11 | |

---

## IDE — Integrated Development Environment

```
ECLIPSE → SE (Standard Edition)    → standalone application
          EE (Enterprise Edition)  → Enterprise application
          ME (Micro Edition)       → mobile application

NETBEANS
```

---

## Commands Used in Java

| Command | Purpose |
|---------|---------|
| `cls` | Clear screen |
| `mkdir` | Make directory |
| `cd` | Change directory |
| `cd..` | Change directory from current directory |
| `java` | Java interpreter |
| `javac` | Java compiler |

---

## Syntax for Compilation

```
javac filename.java
```

**Example:**
```
javac Sample.java
```

---

## Syntax for Interpretation / Running

```
java filename
```

**Example:**
```
java Sample
```

---

## Summary

Java architecture involves writing source code in an editor (Notepad/Edit Plus), compiling it with `javac` (which checks syntax/rules and generates `.class` bytecode), and then interpreting/executing it with the JVM (`java`). Key components: JIT (bytecode→binary), JVM (execution), JRE (runtime environment), JDK (development kit + libraries). IDEs used: Eclipse (SE/EE/ME) and NetBeans.
