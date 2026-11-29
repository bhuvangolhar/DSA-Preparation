<a id="readme-top"></a>

# Variables and Data Types

> **A variable is a named box that stores a value — and its data type decides what kind of value fits in the box and how much memory it takes.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Variables_and_Data_Types-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Fundamentals — storing data |
| **Prerequisites** | None — just a JDK (Java 8 or newer) installed |
| **Key keywords** | `int` · `double` · `char` · `boolean` · `String` · `final` |
| **Works with** | Java 8 and above |
| **At a glance** | 8 primitive types + reference types · declare before use · a local variable must be set before it is read |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

A **variable** is a **named place in memory** that stores a value, which can change while the program runs. A **data type** tells Java **what kind of value** the variable holds (a whole number, a decimal, one character, text …), **how much memory** it needs and **which operations** are allowed on it.

Java is **statically typed**: you declare the type once, before you use the variable, and the type can never change afterwards.

| Term | Meaning | Example with `int age = 23;` |
|---|---|---|
| **Variable** | A named place that stores a value | `age` |
| **Data type** | The kind of value the variable can hold | `int` |
| **Declaration** | Creating the variable — a type and a name | `int age;` |
| **Initialization** | Giving it its first value | `age = 23;` |
| **Literal** | A fixed value written directly in the code | `23` |
| **Identifier** | The name you choose for the variable | `age` |
| **Constant** | A variable that can never be changed (`final`) | `final int MAX = 100;` |
| **Scope** | The part of the code where the variable can be used | inside the `{ }` block where it is declared |

**Primitive vs reference types at a glance**

| Feature | Primitive | Reference |
|---|---|---|
| **Holds** | the value itself | the address of an object |
| **Examples** | `int`, `double`, `boolean`, `char` | `String`, arrays, your own classes |
| **Default value** (for a field) | `0`, `0.0`, `false`, `'\u0000'` | `null` |
| **Can be `null`?** | no | yes |
| **Has methods?** | no | yes — `name.length()` |
| **Compared with** | `==` | `equals()` for the content |

> [!TIP]
> **Real-life analogy:** a labelled storage box. The **label** is the variable's name, the **shape of the box** is its type — a box built for eggs will not take a watermelon — and the **contents** are the value, which you can replace whenever you like, as long as the new content fits the box.

## 📌 Key Points

1. **Declare before use** — write `type name;` first; the type is fixed for the whole life of the variable.
2. **8 primitive types** — `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`; everything else (`String`, arrays, classes) is a **reference type**.
3. **Pick the type that fits the data** — `int` for whole numbers, `double` for decimals, `boolean` for true or false, `char` for one character, `String` for text.
4. **A literal has a type too** — `5` is an `int`, `5L` a `long`, `5.0` a `double`, `5.0f` a `float`, `'A'` a `char`, `"A"` a `String`.
5. **A local variable must be set before it is read** — only fields of an object get default values.
6. **Scope** — a variable exists only inside the block `{ }` where it is declared, and two variables with the same name cannot overlap.
7. **`final` makes a constant** — it can be assigned once and never changed again.
8. **Names are case-sensitive** — `age` and `Age` are different; use `camelCase` for variables and `UPPER_CASE` for constants.

> [!IMPORTANT]
> **`String` is not a primitive** — it starts with a capital letter, it is a class, a `String` variable holds the **address** of a text object (or `null`), and it comes with methods such as `length()`.

## ⚙️ How It Works

### Declare → initialize → update

```text
int age;               Step 1  declare      Java reserves 4 bytes and names them "age" — there is no value yet,
                                            so the variable cannot be read
age = 23;              Step 2  initialize   the value 23 is stored in those bytes
age = age + 1;         Step 3  update       read 23, add 1 → 24, store 24 — the old value is gone
```

### Copying: a primitive and a reference behave differently

```text
int p = 5;
int q = p;           // q gets its OWN copy of the value 5
q = 9;               // only q changes → p is still 5

int[] x = {1, 2};
int[] y = x;         // y gets a copy of the ADDRESS — both names point to the same array
y[0] = 99;           // the shared array changes → x[0] is 99 too
```

```mermaid
flowchart LR
    subgraph STACK["Stack (variables)"]
        P["p = 5"]
        Q["q = 9"]
        X["x<br/>(reference)"]
        Y["y<br/>(reference)"]
    end
    subgraph HEAP["Heap (objects)"]
        A["int[2] array<br/>99 | 2"]
    end
    X --> A
    Y --> A
```

### Scope — where a variable lives

```java
public static void main(String[] args) {
    int a = 1;                          // a lives from here to the end of main
    if (a > 0) {
        int b = 2;                      // b lives only inside this if block
        System.out.println(a + b);      // OK: a and b are both visible here
    }
    // System.out.println(b);           // compile error: b is out of scope here
}
```

> [!NOTE]
> A block can see the variables of the blocks around it, but not the other way round. The big picture of a Java program is in fundamentals.md, how objects and their fields are stored in class-and-object.md, and how arrays are stored in array.md.

## 🔄 Syntax & Variations

### Declaring and initializing

| Style | Syntax | Use when |
|---|---|---|
| **Declare and set** | `int age = 23;` | you know the value — the usual way |
| **Declare, set later** | `int age; age = 23;` | the value is known only later — it must be set before it is read |
| **Several at once** | `int a = 1, b = 2;` | several variables of the **same** type |
| **Constant** | `final double PI = 3.14159;` | a value that must never change |

### The 8 primitive types

| Type | Size | Values | Default (fields) | Use for | Example |
|---|---|---|---|---|---|
| **`byte`** | 1 byte | `-128` … `127` | `0` | small numbers, raw data | `byte b = 100;` |
| **`short`** | 2 bytes | `-32,768` … `32,767` | `0` | rarely used | `short s = 1000;` |
| **`int`** | 4 bytes | about `±2.1 billion` | `0` | whole numbers — the default choice | `int n = 42;` |
| **`long`** | 8 bytes | about `±9.2 × 10¹⁸` | `0L` | very large whole numbers | `long big = 3000000000L;` |
| **`float`** | 4 bytes | decimals, about 7 digits | `0.0f` | rarely — saves memory | `float f = 3.5f;` |
| **`double`** | 8 bytes | decimals, about 15 digits | `0.0` | decimals — the default choice | `double d = 3.14;` |
| **`char`** | 2 bytes | one character | `'\u0000'` | a single character | `char c = 'A';` |
| **`boolean`** | JVM-dependent | `true` or `false` | `false` | yes / no flags | `boolean ok = true;` |

### Literals and their types

| Literal | Type | Note |
|---|---|---|
| `42` | `int` | a whole number is an `int` by default |
| `42L` | `long` | the `L` is required once the value is beyond the `int` range |
| `3.14` | `double` | a decimal number is a `double` by default |
| `3.14f` | `float` | the `f` is required for a `float` |
| `'A'` | `char` | **single** quotes, exactly one character |
| `"A"` | `String` | **double** quotes — text |
| `true`, `false` | `boolean` | |
| `1_000_000` | `int` | underscores make long numbers readable (Java 7) |
| `0b101` · `0x1F` | `int` | binary `5` · hexadecimal `31` |
| `010` | `int` | a leading `0` means **octal** — `010` is `8`, not `10` |

### Reference types

```java
String name = "Asha";            // text
int[] marks = {85, 90};          // an array
Student s = new Student();       // an object of your own class
String empty = null;             // a reference may point to nothing
```

A reference variable holds the **address** of an object, and its default is `null`.

### Kinds of variables by where they are declared

| Kind | Declared | Default value | Lives | Lifetime |
|---|---|---|---|---|
| **Local variable** | inside a method or block | **none** — must be set before it is read | the stack | until its block ends |
| **Parameter** | in the method signature | the value passed in by the caller | the stack | until the method returns |
| **Instance field** | in a class, outside methods | yes (`0`, `false`, `null` …) | inside the object, on the heap | as long as the object exists |
| **Static field** | in a class, with `static` | yes | one copy for the whole class | the whole run of the program |

Fields are explained in class-and-object.md.

### Scope rules

| Rule | Detail |
|---|---|
| **Where it is visible** | from its declaration to the closing `}` of the block it was declared in |
| **Inner blocks** | an inner block can see the variables of the blocks around it |
| **Outer blocks** | the outer block cannot see the variables of an inner block |
| **Same name twice** | not allowed while the scopes overlap — "variable a is already defined" |
| **Loop variable** | `for (int i = 0; …)` — `i` exists only inside the loop |

### Constants with `final`

| Declaration | Meaning |
|---|---|
| `final int MAX = 100;` | assigned once — `MAX = 200;` is a compile error |
| `static final double PI = 3.14159;` | a constant shared by the whole class — the usual way to write one |
| `final int[] fixed = {1, 2, 3};` | the **reference** is final, so `fixed` cannot point to another array — but `fixed[0] = 50;` is allowed |

### Wrapper classes — the object versions of the primitives

| Primitive | Wrapper | Typical use |
|---|---|---|
| `int` | `Integer` | `Integer.parseInt("42")`, `ArrayList<Integer>` |
| `double` | `Double` | `Double.parseDouble("3.5")` |
| `char` | `Character` | `Character.isDigit(c)` |
| `boolean` | `Boolean` | `Boolean.parseBoolean("true")` |

Java converts between the two automatically — **autoboxing** (`Integer boxed = 5;`) and **unboxing** (`int n = boxed;`). A wrapper can be `null`; a primitive cannot.

## 🎯 When to Use

| Need | Use | Benefit | Watch out |
|---|---|---|---|
| A whole number — a count, an age, an index | **`int`** | the default, 4 bytes | beyond about `±2.1 billion` it overflows — use `long` |
| A very large whole number — an id, a timestamp | **`long`** | 8 bytes | the literal needs an `L` |
| A decimal number | **`double`** | the default for decimals | not exact (`0.1 + 0.2`) — use `BigDecimal` for money |
| A yes / no flag | **`boolean`** | clear and safe | only `true` or `false` — not `0` or `1` |
| One character | **`char`** | 2 bytes | single quotes; `char + int` is an `int` |
| Text | **`String`** | many ready-made methods | a reference type — compare with `equals()` |
| A value that must never change | **`final`** | prevents accidental changes | name it in `UPPER_CASE` |
| A phone number, PIN or code with leading zeros | **`String`** | keeps the zeros — you never calculate with it | an `int` would turn `0042` into `42` |

## 🎲 Example

**Problem:** store a student's data using the **right type for each piece**: roll number `101`, name `"Asha"`, marks `88.5`, whether the student passed (pass mark `40`), and the grade letter `'A'`.

**Dry run — choosing the type**

| Data | Right type | Declaration | Why |
|---|---|---|---|
| roll number `101` | `int` | `int id = 101;` | a whole number |
| name `"Asha"` | `String` | `String name = "Asha";` | text |
| marks `88.5` | `double` | `double marks = 88.5;` | a decimal number |
| passed? | `boolean` | `boolean passed = marks >= PASS_MARK;` | `true` or `false` from a comparison |
| grade letter | `char` | `char grade = 'A';` | exactly one character |
| pass mark `40` | constant | `static final double PASS_MARK = 40;` | a value that never changes |

✅ Five variables and one constant — each type matches the kind of data, so the compiler can catch mistakes such as putting text into a number.

## 💻 Code

> Save it as `VariablesDemo.java`, then run `javac VariablesDemo.java` followed by `java VariablesDemo`.

```java
import java.util.Arrays;

public class VariablesDemo {

    // A class-level constant: one copy, never changes
    static final double PASS_MARK = 40;

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    public static void main(String[] args) {

        // ----- Declare, initialize, update -----
        int age;                                        // declared: no value yet, it cannot be read
        age = 23;                                       // initialized
        show("age after age = 23", age);
        age = age + 1;                                  // updated: the old value is replaced
        show("age after age + 1", age);
        int a = 1, b = 2;                               // several variables of the same type
        show("a / b", a + " / " + b);

        // ----- A student record: the right type for each piece of data -----
        int id = 101;
        String name = "Asha";
        double marks = 88.5;
        boolean passed = marks >= PASS_MARK;
        char grade = 'A';
        show("id / name", id + " / " + name);
        show("marks / passed / grade", marks + " / " + passed + " / " + grade);

        // ----- Ranges: every integer type has a limit -----
        show("byte", Byte.MIN_VALUE + " .. " + Byte.MAX_VALUE);
        show("short", Short.MIN_VALUE + " .. " + Short.MAX_VALUE);
        show("int", Integer.MIN_VALUE + " .. " + Integer.MAX_VALUE);
        show("long max", Long.MAX_VALUE);
        show("int max + 1 (overflow)", Integer.MAX_VALUE + 1);
        long big = 3000000000L;                         // the L makes the literal a long
        show("long big", big);

        // ----- Literals: the way you write a value decides its type -----
        show("1_000_000 (readable)", 1_000_000);
        show("0b101 / 0x1F / 010", 0b101 + " / " + 0x1F + " / " + 010);     // binary, hex, and OCTAL
        float f = 3.5f;                                 // the f makes the literal a float
        show("float / double", f + " / " + 3.5);
        show("'A' / \"A\" / (int) 'A'", 'A' + " / " + "A" + " / " + (int) 'A');

        // ----- Decimals are not exact -----
        show("0.1 + 0.2", 0.1 + 0.2);

        // ----- Primitive vs reference: what copying does -----
        int p = 5;
        int q = p;                                      // q gets its OWN copy of the value 5
        q = 9;
        show("p / q after q = 9", p + " / " + q);
        int[] x = {1, 2};
        int[] y = x;                                    // y gets a copy of the ADDRESS: one shared array
        y[0] = 99;
        show("x[0] after y[0] = 99", x[0]);
        String text = null;                             // a reference can be null ...
        show("String text = null", text);
        // int n = null;                                // ... a primitive cannot: compile error

        // ----- Default values of fields (a local variable has none) -----
        Defaults d = new Defaults();
        show("int / double / boolean", d.number + " / " + d.price + " / " + d.flag);
        show("char (as number) / String", (int) d.letter + " / " + d.text);

        // ----- Scope: a variable lives only inside its block -----
        int outer = 1;
        if (outer > 0) {
            int inner = 2;                              // visible only inside this if block
            show("outer + inner (inside)", outer + inner);
        }
        // show("outside", inner);                      // compile error: cannot find symbol

        // ----- final: a constant -----
        final int MAX = 100;
        // MAX = 200;                                   // compile error: cannot assign a value to final variable MAX
        show("final MAX", MAX);
        final int[] fixed = {1, 2, 3};
        fixed[0] = 50;                                  // allowed: the REFERENCE is final, the array's content is not
        show("final array content", Arrays.toString(fixed));

        // ----- Wrapper classes: the object versions of the primitives -----
        Integer boxed = 5;                              // autoboxing: int -> Integer
        int unboxed = boxed;                            // unboxing: Integer -> int
        show("boxed / unboxed", boxed + " / " + unboxed);
        show("Integer.parseInt(\"42\") + 1", Integer.parseInt("42") + 1);

        // ----- Codes with leading zeros are text, not numbers -----
        String pin = "0042";
        int pinNumber = Integer.parseInt(pin);          // the leading zeros are lost
        show("pin as String / as int", pin + " / " + pinNumber);
    }
}

class Defaults {
    int number;
    double price;
    boolean flag;
    char letter;
    String text;
}
```

**Output**

```text
age after age = 23            : 23
age after age + 1             : 24
a / b                         : 1 / 2
id / name                     : 101 / Asha
marks / passed / grade        : 88.5 / true / A
byte                          : -128 .. 127
short                         : -32768 .. 32767
int                           : -2147483648 .. 2147483647
long max                      : 9223372036854775807
int max + 1 (overflow)        : -2147483648
long big                      : 3000000000
1_000_000 (readable)          : 1000000
0b101 / 0x1F / 010            : 5 / 31 / 8
float / double                : 3.5 / 3.5
'A' / "A" / (int) 'A'         : A / A / 65
0.1 + 0.2                     : 0.30000000000000004
p / q after q = 9             : 5 / 9
x[0] after y[0] = 99          : 99
String text = null            : null
int / double / boolean        : 0 / 0.0 / false
char (as number) / String     : 0 / null
outer + inner (inside)        : 3
final MAX                     : 100
final array content           : [50, 2, 3]
boxed / unboxed               : 5 / 5
Integer.parseInt("42") + 1    : 43
pin as String / as int        : 0042 / 42
```

> [!NOTE]
> Look at four lines: `int max + 1` silently **wraps around** to the minimum; `010` prints `8` because a leading `0` makes it an octal number; `x[0]` became `99` because `y = x` copied only the address — while `p` stayed `5` because a primitive is copied by value; and `final array content` changed to `[50, 2, 3]` because `final` fixes the reference, not the contents of the array.

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | `long big = 3000000000;` | the literal is an `int`, and this value is too large for it → "integer number too large" | add the `L`: `3000000000L` |
| 2 | `float f = 3.5;` | `3.5` is a `double` → "possible lossy conversion from double to float" | `3.5f` — or simply use a `double` |
| 3 | `char c = "A";` or `String s = 'A';` | single quotes are for one `char`, double quotes for a `String` → "String cannot be converted to char" | `char c = 'A';` · `String s = "A";` |
| 4 | using a local variable before it has a value (`int n; System.out.println(n);`) | a local variable has no default → "variable n might not have been initialized" | give it a value first: `int n = 0;` |
| 5 | declaring the same name twice, or using a variable after its block | "variable a is already defined" · "cannot find symbol" — the scope ended | use a different name, or declare the variable in the outer block |
| 6 | `int pin = 0042;` or storing a code as an `int` | a leading `0` makes the number **octal** (`0042` is `34`), and a normal `int` loses the zeros | store codes, PINs and phone numbers as a `String` |

## 🎤 Interview Questions

<details>
<summary><b>1. What is a variable, and what is the difference between declaring and initializing it?</b></summary>

A variable is a named place in memory that stores a value. **Declaring** creates it — a type and a name (`int age;`). **Initializing** gives it its first value (`age = 23;`). You can do both in one line: `int age = 23;`. A local variable must be initialized before it is read.

</details>

<details>
<summary><b>2. What are the primitive data types in Java?</b></summary>

Eight: `byte` (1 byte), `short` (2), `int` (4), `long` (8) for whole numbers; `float` (4) and `double` (8) for decimals; `char` (2) for one character; and `boolean` for `true` or `false`. `int` and `double` are the defaults for whole numbers and decimals — so `long` literals need an `L` and `float` literals need an `f`.

</details>

<details>
<summary><b>3. What is the difference between a primitive type and a reference type?</b></summary>

A **primitive** variable holds the value itself; copying it copies the value. A **reference** variable (`String`, arrays, classes) holds the **address** of an object on the heap; copying it copies only the address, so both variables point to the same object. A reference can be `null`; a primitive cannot. `String` is a reference type, not a primitive.

</details>

<details>
<summary><b>4. What are the default values of variables?</b></summary>

**Fields** of an object get defaults: `0` for the integer types, `0.0` for `float` and `double`, `false` for `boolean`, `'\u0000'` for `char` and `null` for references. **Local variables** get **no** default — the compiler refuses to let you read one that has not been assigned.

</details>

<details>
<summary><b>5. What is the difference between <code>int</code> and <code>Integer</code>?</b></summary>

`int` is a **primitive** — it stores the number directly and can never be `null`. `Integer` is the **wrapper class**, an object that holds an `int`: it can be `null` and offers methods such as `Integer.parseInt(...)`. It is needed where objects are required, for example `ArrayList<Integer>`. Java converts between them automatically (**autoboxing** and **unboxing**).

</details>

<details>
<summary><b>6. What is the scope of a variable, and what does <code>final</code> do?</b></summary>

The scope is the part of the code where the variable can be used: from its declaration to the closing brace of its block. A `final` variable can be assigned only **once** — it becomes a constant. For a `final` reference the **reference** cannot change, but the object it points to can: `final int[] a = {1}; a[0] = 5;` is allowed.

</details>

<details>
<summary><b>7. What is a literal, and why do some need an <code>L</code> or an <code>f</code>?</b></summary>

A literal is a value written directly in the code. Its type comes from how it is written: `42` is an `int`, `3.14` is a `double`. For a `long` or a `float` you must say so — `3000000000L`, `3.5f` — otherwise the compiler treats the literal as an `int` or a `double` and rejects it when it does not fit.

</details>

## 🏁 Summary

- A **variable** is a named place that stores a value; its **data type** fixes the kind of value, the memory it needs and the operations allowed.
- There are **8 primitive types** that hold the value itself, and **reference types** (`String`, arrays, classes) that hold the address of an object.
- Use **`int`** and **`double`** as the defaults, **`long`** (with `L`) for big numbers, **`boolean`**, **`char`** and **`String`** for the rest.
- A **local variable** must be set before it is read; **fields** get default values.
- A variable lives only inside its **block** (its scope); **`final`** makes a constant.
- **Wrapper classes** (`Integer`, `Double` …) are the object versions of the primitives — and codes with leading zeros belong in a `String`.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Declare / initialize | `int age;` · `age = 23;` · `int age = 23;` |
| Whole numbers | `byte short int long` — `int` is the default, a `long` literal needs `L` |
| Decimals | `float` (literal needs `f`) · `double` (the default) |
| One character / true or false / text | `char 'A'` · `boolean true` · `String "Asha"` |
| Constant | `final double PI = 3.14159;` — usually `static final` in a class |
| Default values (fields only) | `0` · `0.0` · `false` · `'\u0000'` · `null` |
| Scope | from the declaration to the end of its `{ }` block |
| Primitive vs reference | the value itself vs the address of an object |
| Object versions | `int` → `Integer` · `double` → `Double` · `char` → `Character` · `boolean` → `Boolean` |

> [!IMPORTANT]
> **Pick the type that fits the data:** numbers you calculate with are `int` or `double`, anything you only store or compare as text — names, PINs, phone numbers — is a `String`, and a value that must never change is `final`.
