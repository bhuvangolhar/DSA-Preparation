<a id="readme-top"></a>

# Fundamentals

> **Fundamentals are the building blocks every Java program is made of — variables, data types, operators, decisions, loops and methods — and the foundation that everything else in Java stands on.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Fundamentals-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Core language building blocks |
| **Prerequisites** | None — just a JDK (Java 8 or newer) installed |
| **Building blocks** | Variables · Data types · Operators · Decisions · Loops · Methods · Input and output |
| **Typing** | Static and strong — every variable has one fixed type |
| **Works with** | Java 8 and above |
| **At a glance** | 8 primitive types · a program starts at `public static void main(String[] args)` · `;` ends a statement |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Important Points](#-important-points) · [Memory Layout](#-memory-layout) |
| 🟡 **Level 2 — Use It** | [Writing a Program](#-writing-a-program) · [Core Operations](#-core-operations) · [Use Cases](#-use-cases) · [Advantages](#-advantages) · [Limitations](#-limitations) · [Example](#-example) · [Code](#-code) |
| 🟠 **Level 3 — Master It** | [Time Complexity](#-time-complexity) · [Space Complexity](#-space-complexity) · [Common Patterns](#-common-patterns) · [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) |
| 🔴 **Level 4 — Wrap-up** | [Summary](#-summary) · [Cheat Sheet](#-cheat-sheet) |

## 📍 Definition

**Fundamentals** are the basic building blocks that every Java program is made of: **variables** that store data, **data types** that say what kind of data it is, **operators** that calculate and compare, **decisions** (`if`, `switch`), **repetition** (loops), **methods** that package reusable steps, and **input and output**.

In Java every program is written inside a **class**, starts running at the **`main` method**, and is built from **statements** that end with a semicolon. Before it runs, the compiler turns the source code into **bytecode**, which the **JVM** (Java Virtual Machine) executes.

| Term | Meaning | Example with `int total = 5 + 3;` |
|---|---|---|
| **Statement** | One complete instruction, ended by `;` | `int total = 5 + 3;` |
| **Variable** | A named place that stores a value | `total` |
| **Data type** | The kind of value a variable can hold | `int` |
| **Literal** | A fixed value written directly in the code | `5`, `3` |
| **Operator** | A symbol that works on values | `+`, `=` |
| **Expression** | Values and operators that produce one value | `5 + 3` |
| **Block** | Statements grouped between `{` and `}` | the body of `main` |
| **Method** | A named, reusable block of code | `main`, `square(6)` |

> [!TIP]
> **Real-life analogy:** a recipe. The ingredients are the **variables**, the units (grams, litres) are the **data types**, stirring and chopping are the **operators**, "if the water boils, add the pasta" is a **decision**, "stir for 5 minutes" is a **loop**, and "make the sauce" — a sub-recipe you reuse — is a **method**.

## 📌 Important Points

1. **Statically typed** — every variable has a type that you declare before you use it, and the type never changes.
2. **Everything lives in a class** — a program starts running at `public static void main(String[] args)`.
3. **Syntax basics** — statements end with `;`, blocks are written in `{ }`, and Java is **case-sensitive** (`age` and `Age` are different names).
4. **Two kinds of types** — 8 **primitive** types hold the value itself; **reference** types (`String`, arrays, your own classes) hold the address of an object.
5. **Local variables get no default value** — you must assign one before you use it; fields of an object do get defaults (table below).
6. **Integer division cuts the fraction** — `7 / 2` is `3`; make one side a `double` to get `3.5`.
7. **Widening is automatic, narrowing needs a cast** — `double d = 7;` works, `int n = 3.5;` does not compile; `(int) 3.99` gives `3` (cut off, not rounded).
8. **`==` compares primitives by value** and objects by reference — compare text with `equals()`.
9. **Operators have precedence** — `*`, `/`, `%` come before `+`, `-`; use parentheses to make your intention clear.

**The 8 primitive types**

| Type | Size | Values | Default (fields) |
|---|---|---|---|
| `byte` | 1 byte | `-128` … `127` | `0` |
| `short` | 2 bytes | `-32,768` … `32,767` | `0` |
| `int` | 4 bytes | about `±2.1 billion` (`-2,147,483,648` … `2,147,483,647`) | `0` |
| `long` | 8 bytes | about `±9.2 × 10¹⁸` | `0L` |
| `float` | 4 bytes | decimals, about 7 digits of precision | `0.0f` |
| `double` | 8 bytes | decimals, about 15 digits of precision | `0.0` |
| `char` | 2 bytes | one character, `'\u0000'` … `'\uffff'` | `'\u0000'` (the null character) |
| `boolean` | JVM-dependent | `true` or `false` | `false` |

> [!IMPORTANT]
> **`=` assigns, `==` compares** — `x = 5` stores `5` in `x`, while `x == 5` asks whether `x` is `5`. Writing `if (x = 5)` with an `int` does not compile in Java — a safety net that other languages do not have.

## 🧱 Memory Layout

For the variables `int age = 23; double price = 99.5; boolean passed = true; String name = "Asha"; int[] marks = {85, 90};`, Java keeps the primitive **values** directly in the variables, and for `name` and `marks` only an **address**:

```text
  Stack (local variables)                     (addresses are illustrative)
  ┌──────────────────────────┐
  │ age    = 23              │  ← the value itself          (int, 4 bytes)
  │ price  = 99.5            │  ← the value itself          (double, 8 bytes)
  │ passed = true            │  ← the value itself          (boolean)
  │ name   = ref → 4F2A      │  ← an address of the String object on the heap
  │ marks  = ref → 7C10      │  ← an address of the int[] object on the heap
  └──────────────────────────┘
```

The rule is simple:

```text
primitive variable  = the VALUE itself
reference variable  = the ADDRESS of an object (the object lives on the heap)
```

Where does everything live? The variables sit on the **stack** — each method call gets its own block of it — and the objects sit on the **heap**:

```mermaid
flowchart LR
    subgraph STACK["Stack (local variables)"]
        V1["age = 23"]
        V2["price = 99.5"]
        V3["name<br/>(reference)"]
        V4["marks<br/>(reference)"]
    end
    subgraph HEAP["Heap (objects)"]
        S["String 'Asha'"]
        A["int[2] array<br/>85 | 90"]
    end
    V3 --> S
    V4 --> A
```

> [!NOTE]
> Copying a primitive copies the value (`int b = a;` gives `b` its own `23`). Copying a reference copies only the address (`int[] m2 = marks;` makes both names point to the same array). More about this in variables-and-data-types.md, and about how arrays are stored in array.md.

## 🔄 Writing a Program

### Anatomy of a Java program

```java
public class Hello {                                    // 1. every program lives in a class
    public static void main(String[] args) {            // 2. execution starts here
        int year = 2026;                                // 3. a variable — a statement ends with ;
        System.out.println("Hello, Java " + year);      // 4. print output
    }
}
```

```text
Hello, Java 2026
```

### From source code to a running program

```mermaid
flowchart LR
    A["Hello.java<br/>(source code)"] -->|javac| B["Hello.class<br/>(bytecode)"]
    B -->|java| C["JVM runs the bytecode"]
    C --> D["Output on the screen"]
```

### Declare → Initialize → Use

```java
int age;                     // 1. declare    : a variable of type int, no value yet
age = 23;                    // 2. initialize : store a value
int next = age + 1;          // 3. use        : read it in an expression → 24
```

### Ways to declare a variable

| Style | Syntax | Use when |
|---|---|---|
| Declare and set | `int age = 23;` | you know the value — the usual way |
| Declare, set later | `int age; age = 23;` | the value is known only later (it must be set before it is read) |
| Several at once | `int a = 1, b = 2;` | several variables of the **same** type |
| Constant | `final double PI = 3.14159;` | a value that must never change |

### Naming rules

| Rule | Example |
|---|---|
| Letters, digits, `_` and `$` — but **not** starting with a digit | `total1` ✔ · `1total` ✘ |
| Not a Java keyword | `class`, `int`, `for` ✘ |
| Case-sensitive | `age` ≠ `Age` |
| Convention: variables and methods in `camelCase` | `totalMarks` · `calculateTotal()` |
| Convention: constants in `UPPER_CASE`, classes in `PascalCase` | `MAX_SIZE` · `Student` |

### Types of data

```mermaid
flowchart TD
    A["Data types in Java"] --> B["Primitive types<br/>(8, hold the value)"]
    A --> C["Reference types<br/>(hold an address)"]
    B --> D["Whole numbers<br/>byte · short · int · long"]
    B --> E["Decimals<br/>float · double"]
    B --> F["char · boolean"]
    C --> G["String"]
    C --> H["Arrays"]
    C --> I["Classes and interfaces"]
```

| Kind | Examples | Stores | Default for a field |
|---|---|---|---|
| **Primitive** | `int`, `double`, `char`, `boolean` | the value itself | `0`, `0.0`, `'\u0000'`, `false` |
| **Reference** | `String`, `int[]`, `Student` | the address of an object | `null` |

## ⚙️ Core Operations

| Operation | In Java | What happens |
|---|---|---|
| **Declare** | `int age;` | creates a variable of that type |
| **Assign** | `age = 23;` | stores a value |
| **Arithmetic** | `a + b` · `a - b` · `a * b` · `a / b` · `a % b` | calculates a result (`%` is the remainder) |
| **Compare** | `a == b` · `a != b` · `a < b` · `a >= b` | gives `true` or `false` |
| **Combine conditions** | `a && b` · `a \|\| b` · `!a` | AND, OR, NOT |
| **Shorthand update** | `x += 3;` · `i++;` | `x = x + 3` · add one to `i` |
| **Cast** | `(int) 3.99` | converts to another type |
| **Decide** | `if (...) { ... } else { ... }` · `switch` | chooses one path |
| **Repeat** | `for` · `while` · `do-while` | repeats a block |
| **Call a method** | `square(6)` | runs reusable code and gives back a value |
| **Print** | `System.out.println(x);` | shows output |
| **Read input** | `new Scanner(System.in).nextInt()` | reads a value typed by the user |

### Evaluate an expression — operator precedence

```text
int result = 2 + 3 * 4 / 2;

Step 1  3 * 4      = 12          (* and / come before +, and go left to right)
Step 2  12 / 2     = 6
Step 3  2 + 6      = 8
Step 4  result = 8               (= is done last)
```

### Division and casting

```text
7 / 2           → 3        both are int → integer division, the fraction is cut off
7 / 2.0         → 3.5      one side is double → the int is promoted to double
(double) 7 / 2  → 3.5      the cast is done first, then the division
7 % 2           → 1        the remainder of 7 ÷ 2
```

> [!NOTE]
> Each building block has its own file in this folder: variables-and-data-types.md, operators.md, type-casting.md, conditional-statements.md, methods.md and input-and-output.md. Loops have their own folder — see loop.md.

## 🎯 Use Cases

| Use case | Which building block | Example |
|---|---|---|
| **Store and name a value** | variable + data type | `int age = 23;` |
| **Calculate** | operators | total, average, discount, interest |
| **Choose between paths** | `if` / `switch` | grade from marks, login check, menu choice |
| **Repeat work** | loops | sum of 1 to 100, print a table |
| **Reuse code** | methods | `square(6)`, `isLeapYear(2024)` |
| **Talk to the user** | input and output | read a number, print a result |
| **Group related data** | arrays and objects | marks of 50 students, a `Student` |

**Which building block do I need?**

```mermaid
flowchart TD
    A(["What do I need?"]) --> B{"Store a value?"}
    B -- Yes --> C["Variable with a data type"]
    B -- No --> D{"Choose between paths?"}
    D -- Yes --> E["if / else or switch"]
    D -- No --> F{"Repeat something?"}
    F -- Yes --> G["A loop"]
    F -- No --> H{"Reuse the same steps?"}
    H -- Yes --> I["A method"]
    H -- No --> J["Group data → an array or a class"]
```

## ⭐ Advantages

- ✅ **Errors caught early** — static typing lets the compiler find many mistakes before the program runs.
- ✅ **Write once, run anywhere** — the same bytecode runs on every operating system that has a JVM.
- ✅ **Readable and consistent** — a small, clear set of keywords and rules makes code easy to learn and to read.
- ✅ **Predictable** — the size of every primitive type is fixed, on every machine.
- ✅ **Foundation** — loops, arrays, strings and OOP are all built from these building blocks.

## 🚧 Limitations

| Limitation | Why it happens | Workaround |
|---|---|---|
| **Verbose syntax** | explicit types, classes and semicolons | `var` for local variables (Java 10+), IDE shortcuts |
| **Strict typing needs casts** | the compiler will not silently lose data | write the cast `(int)` yourself, or pick the right type |
| **Silent integer overflow** | fixed-size integers wrap around | use `long`, or `Math.addExact` to get an exception |
| **Decimals are inexact** | `float` and `double` cannot store `0.1` exactly in binary | compare with a tolerance, use `BigDecimal` for money |
| **No unsigned integer types** | `byte`, `short`, `int` and `long` are all signed | use the next wider type |
| **Everything needs a class** | even a tiny program needs `class` and `main` | accept the boilerplate — it pays off in bigger programs |

## 🎲 Example

**Problem:** read the marks of **3 subjects**, then work out the **total**, the **average** (with decimals) and a **grade** — `A+` for 90 and above, `A` for 80 and above, `B` for 70 and above, otherwise `C`.

| Input | Output |
|---|---|
| marks = `85`, `90`, `78` | Total = `253` · Average = `84.33` · Grade = `A` |

**Approach**

1. Store the marks in `int` variables and add them up into `total`.
2. Divide by `3` — but cast first, `(double) total / 3`, otherwise integer division cuts the decimals.
3. Check the grade with an `if / else if / else` chain, from the highest limit down.
4. Print the three results, using `%.2f` for two decimals.

**Dry run — step by step**

| Step | Statement | Value |
|---|---|---|
| 1 | `int total = 85 + 90 + 78;` | `total` = `253` |
| 2 | `double average = (double) total / 3;` | the cast comes first: `253.0 / 3` = `84.333…` |
| 3 | `average >= 90` | `false` → next branch |
| 4 | `average >= 80` | `true` → the grade is `"A"` |
| 5 | `String.format("%.2f", average)` | `"84.33"` |

✅ Total **253**, average **84.33**, grade **A** — a variable, an operator, a cast, a decision and a method, all in one small program.

## 💻 Code

> Save it as `FundamentalsDemo.java`, then run `javac FundamentalsDemo.java` followed by `java FundamentalsDemo`.

```java
public class FundamentalsDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    // A method: takes a parameter, returns a value
    static String grade(double average) {
        if (average >= 90) {
            return "A+";
        } else if (average >= 80) {
            return "A";
        } else if (average >= 70) {
            return "B";
        } else {
            return "C";
        }
    }

    static int square(int n) {
        return n * n;
    }

    public static void main(String[] args) {

        // ----- Variables and data types -----
        int age = 23;                                   // a whole number
        double price = 99.5;                            // a decimal number
        char letter = 'A';                              // one character
        boolean passed = true;                          // true or false
        String name = "Asha";                           // text (a reference type)
        final double PI = 3.14159;                      // a constant: it cannot be changed
        show("age / price", age + " / " + price);
        show("letter / passed / name", letter + " / " + passed + " / " + name);
        show("final PI", PI);

        // ----- Ranges of the integer types -----
        show("byte range", Byte.MIN_VALUE + " .. " + Byte.MAX_VALUE);
        show("int range", Integer.MIN_VALUE + " .. " + Integer.MAX_VALUE);
        show("long max", Long.MAX_VALUE);
        show("int overflow: MAX + 1", Integer.MAX_VALUE + 1);       // wraps around to the minimum

        // ----- Arithmetic operators and precedence -----
        show("10 and 3: + / - / *", (10 + 3) + " / " + (10 - 3) + " / " + (10 * 3));
        show("10 / 3  (int division)", 10 / 3);                     // the fraction is cut off
        show("10 % 3  (remainder)", 10 % 3);
        show("10 / 3.0  (one double)", 10 / 3.0);
        show("2 + 3 * 4 / 2", 2 + 3 * 4 / 2);                       // * and / come first
        show("(2 + 3) * 4 / 2", (2 + 3) * 4 / 2);                   // parentheses first

        // ----- Assignment and increment operators -----
        int x = 5;
        x += 3;                                         // x = x + 3
        show("x += 3", x);
        int a = 5;
        int b = a++;                                    // b gets 5, THEN a becomes 6
        int c = ++a;                                    // a becomes 7, THEN c gets 7
        show("a++ / ++a", "b = " + b + ", c = " + c + ", a = " + a);

        // ----- Comparison and logical operators -----
        show("5 > 3 && 2 > 4", 5 > 3 && 2 > 4);
        show("5 > 3 || 2 > 4", 5 > 3 || 2 > 4);
        show("!(5 > 3)", !(5 > 3));
        int zero = 0;
        show("short-circuit (no error)", zero != 0 && 10 / zero > 1);   // the right side is never evaluated

        // ----- Type casting -----
        int whole = 7;
        double widened = whole;                         // implicit: int -> double, nothing is lost
        int narrowed = (int) 3.99;                      // explicit: the fraction is CUT OFF, not rounded
        show("double widened = 7", widened);
        show("(int) 3.99", narrowed);
        show("(double) 7 / 2", (double) 7 / 2);
        show("'A' + 1", 'A' + 1);                       // char + int is an int
        show("(char) ('A' + 1)", (char) ('A' + 1));
        show("0.1 + 0.2", 0.1 + 0.2);
        show("0.1 + 0.2 == 0.3", 0.1 + 0.2 == 0.3);
        show("Math.abs(0.1+0.2-0.3) < 1e-9", Math.abs(0.1 + 0.2 - 0.3) < 1e-9);

        // ----- Decisions: if / else if / else -----
        int total = 85 + 90 + 78;
        double average = (double) total / 3;
        show("total / average", total + " / " + String.format("%.2f", average));
        show("grade(average)", grade(average));
        show("grade(95) / grade(50)", grade(95) + " / " + grade(50));

        // ----- switch: do not forget break -----
        int day = 3;
        String dayName;
        switch (day) {
            case 1:  dayName = "Mon";   break;
            case 2:  dayName = "Tue";   break;
            case 3:  dayName = "Wed";   break;
            default: dayName = "Other"; break;
        }
        show("switch (day = 3)", dayName);
        StringBuilder fall = new StringBuilder();
        switch (2) {
            case 1:  fall.append("one ");
            case 2:  fall.append("two ");               // no break: execution falls through ...
            case 3:  fall.append("three ");
            default: fall.append("end");
        }
        show("switch without break", fall);

        // ----- Ternary operator: a short if / else that gives a value -----
        int p = 7;
        int q = 4;
        show("larger of 7 and 4", (p > q) ? p : q);
        show("is 7 even or odd?", (7 % 2 == 0) ? "even" : "odd");

        // ----- Loops (covered in the Loop folder) -----
        int sum = 0;
        for (int i = 1; i <= 5; i++) {
            sum += i;
        }
        show("sum of 1..5 (for loop)", sum);

        // ----- Methods -----
        show("square(6)", square(6));

        // ----- Strings are references: == vs equals -----
        String s1 = "Java";
        String s2 = new String("Java");
        show("s1 == s2 / s1.equals(s2)", (s1 == s2) + " / " + s1.equals(s2));
    }
}
```

**Output**

```text
age / price                   : 23 / 99.5
letter / passed / name        : A / true / Asha
final PI                      : 3.14159
byte range                    : -128 .. 127
int range                     : -2147483648 .. 2147483647
long max                      : 9223372036854775807
int overflow: MAX + 1         : -2147483648
10 and 3: + / - / *           : 13 / 7 / 30
10 / 3  (int division)        : 3
10 % 3  (remainder)           : 1
10 / 3.0  (one double)        : 3.3333333333333335
2 + 3 * 4 / 2                 : 8
(2 + 3) * 4 / 2               : 10
x += 3                        : 8
a++ / ++a                     : b = 5, c = 7, a = 7
5 > 3 && 2 > 4                : false
5 > 3 || 2 > 4                : true
!(5 > 3)                      : false
short-circuit (no error)      : false
double widened = 7            : 7.0
(int) 3.99                    : 3
(double) 7 / 2                : 3.5
'A' + 1                       : 66
(char) ('A' + 1)              : B
0.1 + 0.2                     : 0.30000000000000004
0.1 + 0.2 == 0.3              : false
Math.abs(0.1+0.2-0.3) < 1e-9  : true
total / average               : 253 / 84.33
grade(average)                : A
grade(95) / grade(50)         : A+ / C
switch (day = 3)              : Wed
switch without break          : two three end
larger of 7 and 4             : 7
is 7 even or odd?             : odd
sum of 1..5 (for loop)        : 15
square(6)                     : 36
s1 == s2 / s1.equals(s2)      : false / true
```

> [!NOTE]
> A few lines to look at twice: `Integer.MAX_VALUE + 1` wraps around to the **minimum** — no error is reported; `0.1 + 0.2` is **not** exactly `0.3`; `switch without break` printed `two three end` because without `break` execution **falls through** into the next cases; and `s1 == s2` is `false` although both are `"Java"` — `new String(...)` creates a separate object, so text must be compared with `equals()`.

## ⏳ Time Complexity

| Operation | Best | Average | Worst | Why? |
|---|---|---|---|---|
| Arithmetic, comparison, assignment | O(1) | O(1) | O(1) | a single step |
| `if` / `else if` chain | O(1) | O(1) | O(1) | at most as many checks as there are branches — a fixed number |
| `switch` | O(1) | O(1) | O(1) | jumps straight to the matching case |
| Method call | O(1) | O(1) | O(1) | the call itself is constant — the body adds its own cost |
| Loop of `n` iterations | O(n) | O(n) | O(n) | the body runs `n` times |
| Loop inside a loop | O(n²) | O(n²) | O(n²) | `n × n` runs of the inner body |
| Loop that halves or doubles | O(log n) | O(log n) | O(log n) | the problem size shrinks by half every step |

**Feel the difference** — number of steps for `n` items:

| n | O(1) | O(log n) | O(n) | O(n²) |
|---|---|---|---|---|
| 10 | 1 | ~3 | 10 | 100 |
| 1,000 | 1 | ~10 | 1,000 | 1,000,000 |
| 1,000,000 | 1 | ~20 | 1,000,000 | 1,000,000,000,000 |

> [!TIP]
> **Rule of thumb:** no loop → `O(1)` · one loop → `O(n)` · a loop inside a loop → `O(n²)` · halving the problem every step → `O(log n)`. Complexity is covered in depth in its own folder later.

## 🚀 Space Complexity

Every variable needs memory. A primitive takes a fixed number of bytes; a reference takes a few bytes plus the object it points to.

| Type | Bytes | Note |
|---|---|---|
| `byte` | 1 | |
| `short`, `char` | 2 | |
| `int`, `float` | 4 | |
| `long`, `double` | 8 | |
| `boolean` | ~1 | JVM-dependent |
| reference (`String`, array, object) | 4–8 | the address only — the object itself is extra |

**Extra (auxiliary) space used by common things**

| What | Extra space | Reason |
|---|---|---|
| A few variables | O(1) | a fixed number of bytes |
| A method call | O(1) per call | one block (a "frame") on the stack, removed when the method returns |
| A method that calls itself `n` deep | O(n) | `n` frames on the stack at the same time |
| An array of `n` values | O(n) | `n` slots |
| A `String` of `n` characters | O(n) | one slot per character |
| Copying a primitive | O(1) | one value is copied |
| Copying a reference | O(1) | only the address is copied — not the object |

> [!TIP]
> Local variables are freed automatically when their method returns, and objects are freed by the garbage collector when nothing points to them any more — you never free memory yourself.

## 🧩 Common Patterns

Many fundamental problems are built from a handful of small patterns:

| Pattern | Core idea | Time | Space | Typical problems |
|---|---|---|---|---|
| **Swap with a temp** | park one value while you overwrite the other | O(1) | O(1) | reverse an array, sorting |
| **Digit extraction** | `% 10` gives the last digit, `/ 10` removes it | O(log n) | O(1) | digit sum, reverse a number, palindrome number |
| **Divisibility test** | the remainder `%` tells whether a number divides evenly | O(1) | O(1) | even or odd, leap year, FizzBuzz, prime check |
| **Accumulate / count** | keep a running total or counter | O(n) | O(1) | sum, average, count matches |

<details>
<summary><b>Swap with a temp — exchange two variables</b></summary>

```java
int a = 3, b = 8;
int temp = a;      // park a
a = b;             // a gets b
b = temp;          // b gets the parked value
// a = 8, b = 3
```

**Time** `O(1)` · **Space** `O(1)` — without `temp`, the first assignment would destroy a value.

</details>

<details>
<summary><b>Digit extraction — the sum of the digits</b></summary>

```java
static int digitSum(int n) {
    int sum = 0;
    while (n > 0) {
        sum += n % 10;     // the last digit
        n /= 10;           // remove the last digit
    }
    return sum;
}
// digitSum(4729) → 22
```

**Time** `O(log n)` — one step per digit · **Space** `O(1)`.

</details>

<details>
<summary><b>Divisibility test — leap year</b></summary>

```java
static boolean isLeap(int year) {
    return (year % 4 == 0 && year % 100 != 0) || year % 400 == 0;
}
// 2024 → true · 1900 → false · 2000 → true · 2023 → false
```

**Time** `O(1)` · **Space** `O(1)` — divisible by 4, except century years, unless divisible by 400.

</details>

<details>
<summary><b>Divisibility test — FizzBuzz (the order of the checks matters)</b></summary>

```java
for (int i = 1; i <= 15; i++) {
    if (i % 15 == 0)      System.out.print("FizzBuzz ");   // test 15 FIRST
    else if (i % 3 == 0)  System.out.print("Fizz ");
    else if (i % 5 == 0)  System.out.print("Buzz ");
    else                  System.out.print(i + " ");
}
// 1 2 Fizz 4 Buzz Fizz 7 8 Fizz Buzz 11 Fizz 13 14 FizzBuzz
```

**Time** `O(n)` · **Space** `O(1)` — if the `% 3` check came first, `15` would print `Fizz` and never reach `FizzBuzz`.

</details>

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | `int avg = total / 3;` and expecting decimals | both sides are `int` → integer division cuts the fraction (`7 / 2` is `3`) | `double avg = (double) total / 3;` |
| 2 | `int n = 3.5;` | narrowing needs an explicit cast → "possible lossy conversion from double to int" | `int n = (int) 3.5;` — and remember it cuts, it does not round |
| 3 | using a local variable before assigning it (`int n; print(n);`) | locals have no default value → "variable n might not have been initialized" | give it a value first: `int n = 0;` |
| 4 | `if (x = 5)` | `=` assigns — with an `int` it does not compile ("int cannot be converted to boolean") | `if (x == 5)` |
| 5 | comparing text with `==` (`name == "Asha"`) | `==` compares references, not the characters | `name.equals("Asha")` |
| 6 | forgetting `break` in a `switch` | execution falls through into the next cases | end every case with `break`, unless you want the fall-through |
| 7 | `if (x > 0);` — a semicolon right after the condition | the `;` is an empty statement, so the block below always runs | remove the semicolon and always write the braces |
| 8 | `0.1 + 0.2 == 0.3`, or `Integer.MAX_VALUE + 1` | decimals are inexact, and integers wrap around silently | compare with a tolerance; use `long` or `Math.addExact` |

## 🎤 Interview Questions

<details>
<summary><b>1. What is the difference between JDK, JRE and JVM?</b></summary>

| Part | What it is | Contains |
|---|---|---|
| **JVM** | the Java Virtual Machine — it runs bytecode | the engine that executes your program |
| **JRE** | the Java Runtime Environment — what you need to **run** programs | the JVM + the standard class libraries |
| **JDK** | the Java Development Kit — what you need to **write and compile** programs | the JRE + the compiler `javac` and other tools |

The compiler turns `Hello.java` into bytecode (`Hello.class`), and the JVM runs it — which is why the same bytecode works on any operating system that has a JVM. Since Java 11 you normally install just a JDK.

</details>

<details>
<summary><b>2. What are the primitive data types in Java?</b></summary>

There are 8: `byte` (1 byte), `short` (2), `int` (4), `long` (8) for whole numbers; `float` (4) and `double` (8) for decimals; `char` (2) for one character; and `boolean` for `true` or `false`. They hold their value directly. The default for a field is `0`, `0.0`, `'\u0000'` or `false` — local variables have no default.

</details>

<details>
<summary><b>3. What is the difference between a primitive and a reference type?</b></summary>

A **primitive** variable stores the value itself (`int age = 23;`). A **reference** variable (`String`, arrays, classes) stores the **address** of an object that lives on the heap, and its default is `null`. Copying a primitive copies the value; copying a reference copies only the address, so both variables then point to the same object.

</details>

<details>
<summary><b>4. What is the difference between <code>==</code> and <code>equals()</code>?</b></summary>

For primitives `==` compares the values. For objects `==` compares the **references** (is it the same object?), while `equals()` compares the **content** — which is why text is compared with `equals()`: `new String("Java") == "Java"` is `false`, but `new String("Java").equals("Java")` is `true`.

</details>

<details>
<summary><b>5. What is type casting? What is the difference between implicit and explicit casting?</b></summary>

Casting converts a value to another type. **Implicit (widening)** conversion happens automatically when nothing can be lost — `int` to `double`, `int` to `long`. **Explicit (narrowing)** conversion needs a cast and may lose data — `(int) 3.99` gives `3`, because the fraction is cut off, not rounded. `byte` → `short` → `int` → `long` → `float` → `double` is the widening order.

</details>

<details>
<summary><b>6. What is the difference between <code>i++</code> and <code>++i</code>?</b></summary>

Both add `1` to `i`. **Post-increment** `i++` gives the **old** value and then increases: with `a = 5`, `b = a++;` makes `b = 5` and `a = 6`. **Pre-increment** `++i` increases first and gives the **new** value: `c = ++a;` makes `a = 7` and `c = 7`. Used alone as a statement, they behave the same.

</details>

<details>
<summary><b>7. What is the difference between <code>&&</code> and <code>&</code>?</b></summary>

`&&` is the **short-circuit** AND: if the left side is `false`, the right side is **not evaluated** — so `zero != 0 && 10 / zero > 1` is safe. `&` on booleans always evaluates **both** sides (and on integers it is a bitwise AND). The same applies to `||` (short-circuit OR) and `|`.

</details>

<details>
<summary><b>8. When do you use <code>switch</code> instead of <code>if-else</code>, and what is fall-through?</b></summary>

Use `switch` when one variable is compared with several fixed values (menu choices, day numbers, text options); use `if-else` for ranges and complex conditions (`marks >= 80`). Without a `break`, a matching `case` **falls through** and also runs the following cases until a `break` or the end of the `switch` — so end every case with `break` unless you want that behavior.

</details>

<details>
<summary><b>9. Why is <code>0.1 + 0.2 == 0.3</code> false, and what happens when an <code>int</code> overflows?</b></summary>

`float` and `double` store numbers in binary, and `0.1` and `0.2` cannot be represented exactly, so the sum is `0.30000000000000004`. Compare decimals with a small tolerance (`Math.abs(a - b) < 1e-9`), or use `BigDecimal` for money. An `int` that goes beyond `2,147,483,647` **wraps around** to the negative minimum without any error — use `long`, or `Math.addExact(...)`, which throws an `ArithmeticException`.

</details>

## 🏁 Summary

- **Fundamentals** are the building blocks of every Java program: variables, data types, operators, decisions, loops, methods and input and output.
- A program lives in a **class**, starts at **`main`**, is compiled to **bytecode** and run by the **JVM**.
- There are **8 primitive types** that hold their value directly, and **reference types** (`String`, arrays, objects) that hold an address.
- **Integer division** cuts the fraction, **narrowing** needs a cast, **`=` assigns** and **`==` compares**, and text is compared with `equals()`.
- **Decisions** (`if`, `switch`) pick a path, **loops** repeat, **methods** reuse code; a `switch` needs `break`.
- Basic operations are **O(1)**, one loop is **O(n)**, a loop inside a loop is **O(n²)**; local variables live on the stack, objects on the heap.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Entry point | `public static void main(String[] args)` inside a class |
| Declare and set | `int age = 23;` · constant: `final double PI = 3.14159;` |
| Primitive types | `byte short int long float double char boolean` |
| Reference types | `String`, arrays, classes — default `null` |
| Integer vs decimal division | `7 / 2` → `3` · `7 / 2.0` → `3.5` · remainder `7 % 2` → `1` |
| Casting | widening is automatic · narrowing: `(int) 3.99` → `3` |
| Compare | `==` for primitives · `equals()` for text · `&&` `\|\|` `!` combine conditions |
| Decide | `if / else if / else` · `switch` with `break` · ternary `cond ? a : b` |
| Time | no loop `O(1)` · one loop `O(n)` · nested loops `O(n²)` |

> [!IMPORTANT]
> **Fundamentals are the foundation:** everything else in Java — loops, arrays, strings and objects — is built from variables, types, operators, decisions and methods, so make sure you can predict what each line of a small program does before you move on.
