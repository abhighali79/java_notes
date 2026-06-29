# Tokens in Java

---

## Definition

**Token** is the smallest unit of a program.

---

## Types of Tokens

In Java, tokens are of 6 types:

| # | Token Type |
|---|------------|
| 1 | Identifier |
| 2 | Keywords |
| 3 | Literals |
| 4 | Operators |
| 5 | Separators |
| 6 | Comments |

---

## Subtopics

### 1. Identifier

**Identifier** is a name given to a Java program (e.g., class names, variable names, method names).

---

### 2. Keywords

**Keywords** are pre-defined words which have their own meaning.

In Java, we have **50 keywords** as follows:

| | | | | |
|---|---|---|---|---|
| abstract | continue | for | new | switch |
| assert | default | goto | package | synchronized |
| boolean | do | implements | private | this |
| break | double | import | protected | throw |
| byte | else | instanceof | public | throws |
| case | enum | int | return | transient |
| catch | extends | interface | short | try |
| char | final | long | static | void |
| class | finally | native | strictfp | volatile |
| const | float | new | super | while |

---

### 3. Literals

**Literals** are the values used in Java programming.

In Java, literals are of 4 types:

**1. Number literals:**
- Integer literals → `9, 8, 7, 6, 5`
- Decimal literals → `0.55, 0.75`

**2. Character literals:** Enclosed in single quotes `(' ')` → `'A'`, `'5'`, `'$'`, `' '`

**3. String literals:** Enclosed in double quotes `(" ")` → `"Hello"`, `"$#*&"`

**4. Boolean literals:** `TRUE`, `FALSE`

---

### 4. Operators

**Operator** is a symbol used to perform some operations on the operands.

**Example:**
```
5 + 3    →   operands: 5, 3
         →   operator: +
```

**Operator Types Table:**

| Operator Type | Category | Precedence |
|---------------|----------|------------|
| UNARY | Postfix | `Expr++`, `Expr--`, `++Expr` |
| UNARY | Prefix | `--Expr`, `+Expr`, `-Expr=!` |
| ARITHMETIC | Additive, Multiplicative | `*/ %`, `+`, `-` |
| SHIFT | Shift | `<<`, `>>`, `>>>` |
| RELATIONAL | Comparison | `<`, `>`, `<=`, `>=`, `instanceof` |
| RELATIONAL | Equality | `==`, `!=` |
| BITWISE | Bitwise AND | `&` |
| BITWISE | Bitwise exclusive OR | `^` |
| BITWISE | Bitwise inclusive OR | `\|` |
| LOGICAL | Logical AND | `&&` |
| LOGICAL | Logical OR | `\|\|` |
| TERNARY | Ternary | `? :` |
| ASSIGNMENT | Assignment | `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `^=`, `<<=`, `>>=`, `>>>=` |

---

### 5. Separators

**Separators** are used to separate the given code.

In Java, we have:

| Symbol | Name |
|--------|------|
| `{ }` | braces |
| `[ ]` | brackets |
| `( )` | parenthesis |
| `;` | semicolon |
| `,` | comma |

---

### 6. Comments

**Comments** are used to provide additional information for the Java program.

In Java, we have 2 types of comments:

**1. Single line comments:**
```java
// ………………//
```

**2. Block/Multi-line comments:**
```java
/* …………… */
```

---

## Summary

Tokens are the smallest units of a Java program. There are 6 types: Identifiers (names), Keywords (50 reserved words), Literals (values: number, char, string, boolean), Operators (symbols for operations with defined precedence), Separators (braces, brackets, parentheses, semicolon, comma), and Comments (single-line `//` and multi-line `/* */`).
