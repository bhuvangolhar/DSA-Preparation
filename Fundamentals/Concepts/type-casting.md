<a id="readme-top"></a>

# Type Casting

> **Type casting converts a value from one data type to another — automatically when nothing can be lost, and with an explicit cast when something can.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Type_Casting-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Fundamentals — converting values |
| **Prerequisites** | Variables and data types, operators |
| **Key keywords** | `(int)` · `(double)` · `Math.round` · `Integer.parseInt` · `String.valueOf` |
| **Works with** | Java 8 and above |
| **At a glance** | widening is automatic · narrowing needs `(type)` and may lose data · `(int) 3.99` is `3` |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

**Type casting** (type conversion) means changing the data type of a value — for example turning an `int` into a `double`, or a `double` into an `int`.

For primitive types there are two kinds. **Widening** goes from a smaller type to a larger one: Java does it **automatically** and nothing is lost. **Narrowing** goes from a larger type to a smaller one: you must write the **cast** yourself, and data can be **lost**. Turning **text into a number** is a different job — it is done with methods such as `Integer.parseInt`, not with a cast.

| Term | Meaning | Example |
|---|---|---|
| **Widening (implicit)** | A smaller type goes into a larger one, automatically | `double d = 7;` → `7.0` |
| **Narrowing (explicit)** | A larger type goes into a smaller one, with a cast | `int n = (int) 3.99;` → `3` |
| **Cast operator** | The target type in parentheses, in front of a value | `(int)`, `(double)` |
| **Truncation** | The fraction is cut off — not rounded | `(int) 3.99` → `3` |
| **Overflow** | The value does not fit the smaller type and wraps around | `(byte) 200` → `-56` |
| **Promotion** | Operands are widened automatically inside an expression | `7 / 2.0` → `7` becomes `7.0` |
| **Parsing** | Reading a number out of text | `Integer.parseInt("42")` → `42` |

**The widening order** — arrows go from a smaller to a larger type; against the arrow you need a cast:

```mermaid
flowchart LR
    B["byte"] --> S["short"] --> I["int"] --> L["long"] --> F["float"] --> D["double"]
    C["char"] --> I
```

> [!TIP]
> **Real-life analogy:** pouring water between containers. Pouring a small cup into a big jug always works — that is widening. Pouring a big jug into a small cup needs care, because it can spill — that is narrowing, and the cast is you saying "I know it may spill, do it anyway".

## 📌 Key Points

1. **Widening is automatic and safe** — `byte → short → int → long → float → double`, and `char → int`.
2. **Narrowing needs an explicit cast and can lose data** — `int n = (int) 3.99;`.
3. **A cast to an integer cuts, it does not round** — `(int) 3.99` is `3` and `(int) -3.99` is `-3`; use `Math.round` to round.
4. **A value that does not fit wraps around** — `(byte) 200` is `-56`, and Java reports no error.
5. **Smaller types are promoted inside expressions** — `byte`, `short` and `char` become `int`, so `byte + byte` is an `int`; `int` with `double` gives `double`.
6. **Compound assignment includes a cast** — `b += 5` works for a `byte b`, while `b = b + 5` does not compile.
7. **`boolean` cannot be cast** to a number or from one.
8. **Text and numbers are not cast, they are parsed** — `Integer.parseInt("42")` and `String.valueOf(42)`; `(int) "42"` does not compile.

> [!IMPORTANT]
> **Cast before you divide** — `(double) total / 3` casts `total` first and keeps the decimals, but `(double) (total / 3)` does the integer division first and only then widens, so the decimals are already gone. The cast applies to what stands **directly** after it.

## ⚙️ How It Works

### Widening — nothing is lost

```text
int whole = 7;
double d = whole;        Step 1  Java sees int → double: a widening conversion
                         Step 2  7 is stored as 7.0 — the same value in a larger type
```

### Narrowing — the fraction is cut off

```text
(int) 3.99    →  3       the part after the decimal point is thrown away — no rounding
(int) -3.99   → -3       cut off towards zero
```

### Narrowing — a value that does not fit wraps around

```text
(byte) 200

Step 1  200 as an int       00000000 00000000 00000000 11001000
Step 2  keep the last 8 bits (a byte has only 8)       11001000
Step 3  read them as a signed byte: the first bit is 1 → negative    → -56
```

### The order matters — where the cast stands

```text
(double) 7 / 2         Step 1  the cast applies to 7 → 7.0         Step 2  7.0 / 2 → 3.5
(double) (7 / 2)       Step 1  7 / 2 with two ints → 3             Step 2  (double) 3 → 3.0
```

### Promotion inside an expression

```text
byte a = 10, b = 20;
int c = a + b;           Step 1  a and b are promoted to int before the addition
                         Step 2  the result is an int — so  byte d = a + b;  does not compile
```

> [!NOTE]
> Which types exist and how big they are is explained in variables-and-data-types.md, the operators that trigger promotion in operators.md, and the overview of all building blocks in fundamentals.md.

## 🔄 Syntax & Variations

### Widening (automatic)

| From → to | Example | Result | Note |
|---|---|---|---|
| `int` → `long` | `long l = 42;` | `42` | |
| `int` → `double` | `double d = 7;` | `7.0` | |
| `char` → `int` | `int code = 'A';` | `65` | the character code |
| `float` → `double` | `double d = 3.5f;` | `3.5` | |
| `int` → `float` | `float f = 123456789;` | `1.23456792E8` | allowed, but a `float` keeps only about 7 digits |
| `long` → `double` | `double d = 123456789123456789L;` | `1.23456789123456784E17` | allowed, but precision can be lost |

### Narrowing (explicit cast)

| Cast | Result | What happens |
|---|---|---|
| `(int) 3.99` | `3` | the fraction is cut off |
| `(int) -3.99` | `-3` | cut off towards zero |
| `(byte) 200` | `-56` | does not fit in a `byte` — wraps around |
| `(short) 70000` | `4464` | wraps around (`70000 − 65536`) |
| `(int) 3000000000L` | `-1294967296` | the `long` does not fit in an `int` — wraps around |
| `(char) 66` | `'B'` | a number becomes a character |
| `(int) 'A'` | `65` | a character becomes its code |
| `(float) 3.14159265358979` | `3.1415927` | precision is lost |

### Rounding instead of cutting

| Method | Example | Result | Note |
|---|---|---|---|
| **`Math.round(x)`** | `Math.round(3.5)` · `Math.round(2.49)` | `4` · `2` | rounds to the nearest whole number; returns a `long` |
| **`(int) Math.round(x)`** | `(int) Math.round(84.67)` | `85` | cast the `long` result when you need an `int` |
| **`Math.floor(x)`** | `Math.floor(3.9)` | `3.0` | always down |
| **`Math.ceil(x)`** | `Math.ceil(3.1)` | `4.0` | always up |

### Type promotion in expressions

| Expression | Type of the result | Note |
|---|---|---|
| `byte + byte`, `short * short` | `int` | `byte`, `short` and `char` become `int` first |
| `char + int` | `int` | `'a' + 1` is `98` |
| `int + long` | `long` | the smaller side is widened |
| `int * double` | `double` | `3 * 2.5` is `7.5` |
| `long + float` | `float` | `5L + 1.5f` is `6.5` |

Rule: both operands are widened to the larger of the two types — and to at least `int`.

### Text and numbers

| Need | Use | Example | Result |
|---|---|---|---|
| Text → `int` | `Integer.parseInt(s)` | `Integer.parseInt("85")` | `85` |
| Text → `double` | `Double.parseDouble(s)` | `Double.parseDouble("3.5")` | `3.5` |
| Number → text | `String.valueOf(x)` | `String.valueOf(42)` | `"42"` |
| Digit character → number | `c - '0'` | `'7' - '0'` | `7` |
| Number → digit character | `(char) ('0' + n)` | `(char) ('0' + 7)` | `'7'` |
| Text that is not a number | — | `Integer.parseInt("12abc")` | `NumberFormatException` |

### Casting objects (references)

```java
Object text = "hello";             // upcast: String → Object — automatic
String back = (String) text;       // downcast: Object → String — needs a cast
Integer wrong = (Integer) text;     // compiles, but ClassCastException at run time: it is a String
```

Upcasting and downcasting of your own classes are covered in polymorphism.md.

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| Keep the decimals of a division | **cast one operand to `double` first** — `(double) total / 3` | the cast must stand before the division |
| Drop the fraction | **`(int)`** | it cuts towards zero — it does not round |
| Round to the nearest whole number | **`Math.round(x)`** | it returns a `long` — cast it for an `int` |
| Get the code of a character, or a digit's value | **`(int) 'A'`** · **`c - '0'`** | `char + int` is an `int` |
| Turn text into a number | **`Integer.parseInt`** · `Double.parseDouble` | invalid text throws `NumberFormatException` |
| Turn a number into text | **`String.valueOf(x)`** | `"" + x` works too |
| Fit a `long` into an `int` safely | **`Math.toIntExact(x)`** | it throws an exception instead of wrapping around silently |
| Treat an object as a more specific type | **a downcast** — after checking with `instanceof` | a wrong cast throws `ClassCastException` |

## 🎲 Example

**Problem:** the marks are `85`, `90` and `79`. Work out the **average as a decimal**, then the average **cut off** and **rounded** to a whole number, shown with 2 decimals — and see what goes wrong when the cast is in the wrong place.

**Dry run — step by step**

| Step | Code | Result |
|---|---|---|
| 1 | `int total = 85 + 90 + 79;` | `254` |
| 2 | `double wrong = total / 3;` | `254 / 3` with two `int`s is `84`, then widened → `84.0` |
| 3 | `double right = (double) total / 3;` | the cast comes first: `254.0 / 3` → `84.66666666666667` |
| 4 | `double alsoWrong = (double) (total / 3);` | the parentheses force the integer division first → `84.0` |
| 5 | `(int) right` | `84` — cut off |
| 6 | `Math.round(right)` | `85` — rounded |
| 7 | `String.format("%.2f", right)` | `"84.67"` |

✅ The cast has to stand **before** the division: `(double) total / 3` keeps `84.67`, while the other two versions lose the decimals. And cutting (`84`) and rounding (`85`) give different whole numbers.

## 💻 Code

> Save it as `TypeCastingDemo.java`, then run `javac TypeCastingDemo.java` followed by `java TypeCastingDemo`.

```java
public class TypeCastingDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    public static void main(String[] args) {

        // ----- Widening: automatic, nothing is lost -----
        int whole = 7;
        double widened = whole;                         // int -> double
        long bigger = whole;                            // int -> long
        int code = 'A';                                 // char -> int
        show("double widened = 7", widened);
        show("long bigger = 7", bigger);
        show("int code = 'A'", code);
        int i = 123456789;
        float f = i;                                    // widening, but a float keeps only about 7 digits
        show("int -> float (precision lost)", (int) f);

        // ----- Narrowing: needs a cast and may lose data -----
        show("(int) 3.99", (int) 3.99);                 // cut off, NOT rounded
        show("(int) -3.99", (int) -3.99);               // cut off towards zero
        show("(byte) 200", (byte) 200);                 // does not fit: wraps around
        show("(short) 70000", (short) 70000);
        show("(int) 3000000000L", (int) 3000000000L);
        show("(char) 66", (char) 66);
        show("(int) 'A'", (int) 'A');
        show("(float) 3.14159265358979", (float) 3.14159265358979);

        // ----- Rounding instead of cutting -----
        show("Math.round(3.5) / (2.49)", Math.round(3.5) + " / " + Math.round(2.49));
        show("Math.floor(3.9) / ceil(3.1)", Math.floor(3.9) + " / " + Math.ceil(3.1));
        show("(int) Math.round(84.67)", (int) Math.round(84.67));

        // ----- Where the cast goes matters -----
        int total = 85 + 90 + 79;
        double wrong = total / 3;                       // int division first (84), then widened to 84.0
        double right = (double) total / 3;              // the cast is done first: 254.0 / 3
        double alsoWrong = (double) (total / 3);        // the parentheses make the division happen first
        show("total / 3  (wrong)", wrong);
        show("(double) total / 3  (right)", right);
        show("(double) (total / 3)", alsoWrong);
        show("average: cut / rounded", (int) right + " / " + Math.round(right));
        show("average with 2 decimals", String.format("%.2f", right));

        // ----- Promotion in expressions -----
        byte a = 10;
        byte b = 20;
        int sum = a + b;                                // byte + byte is an int
        // byte bad = a + b;                            // compile error: possible lossy conversion from int to byte
        byte ok = (byte) (a + b);                       // cast the result back
        show("byte + byte -> int / cast", sum + " / " + ok);
        show("'a' + 1 / (char) ('a' + 1)", ('a' + 1) + " / " + (char) ('a' + 1));
        show("3 * 2.5  (int * double)", 3 * 2.5);
        show("5L + 1.5f  (long + float)", 5L + 1.5f);

        // ----- Text <-> numbers: parsing is not a cast -----
        show("Integer.parseInt(\"85\") + 5", Integer.parseInt("85") + 5);
        show("\"85\" + 5", "85" + 5);
        show("Double.parseDouble(\"3.5\")", Double.parseDouble("3.5"));
        show("String.valueOf(42) + 1", String.valueOf(42) + 1);
        show("'7' - '0'  (digit value)", '7' - '0');
        show("(char) ('0' + 7)", (char) ('0' + 7));
        try {
            Integer.parseInt("12abc");
        } catch (NumberFormatException e) {
            show("parseInt(\"12abc\")", "NumberFormatException");
        }
        try {
            Math.toIntExact(3000000000L);
        } catch (ArithmeticException e) {
            show("Math.toIntExact(3000000000L)", "ArithmeticException");
        }

        // ----- Reference casting: upcast is automatic, downcast needs a cast -----
        Object text = "hello";                         // upcast: String -> Object
        String back = (String) text;                    // downcast: Object -> String
        show("(String) text", back.toUpperCase());
        try {
            Integer notInteger = (Integer) text;        // the object is a String, not an Integer
        } catch (ClassCastException e) {
            show("(Integer) text", "ClassCastException");
        }
    }
}
```

**Output**

```text
double widened = 7            : 7.0
long bigger = 7               : 7
int code = 'A'                : 65
int -> float (precision lost) : 123456792
(int) 3.99                    : 3
(int) -3.99                   : -3
(byte) 200                    : -56
(short) 70000                 : 4464
(int) 3000000000L             : -1294967296
(char) 66                     : B
(int) 'A'                     : 65
(float) 3.14159265358979      : 3.1415927
Math.round(3.5) / (2.49)      : 4 / 2
Math.floor(3.9) / ceil(3.1)   : 3.0 / 4.0
(int) Math.round(84.67)       : 85
total / 3  (wrong)            : 84.0
(double) total / 3  (right)   : 84.66666666666667
(double) (total / 3)          : 84.0
average: cut / rounded        : 84 / 85
average with 2 decimals       : 84.67
byte + byte -> int / cast     : 30 / 30
'a' + 1 / (char) ('a' + 1)    : 98 / b
3 * 2.5  (int * double)       : 7.5
5L + 1.5f  (long + float)     : 6.5
Integer.parseInt("85") + 5    : 90
"85" + 5                      : 855
Double.parseDouble("3.5")     : 3.5
String.valueOf(42) + 1        : 421
'7' - '0'  (digit value)      : 7
(char) ('0' + 7)              : 7
parseInt("12abc")             : NumberFormatException
Math.toIntExact(3000000000L)  : ArithmeticException
(String) text                 : HELLO
(Integer) text                : ClassCastException
```

> [!NOTE]
> Three groups of lines to look at twice: `int -> float` printed `123456792`, not `123456789` — the `float` could not keep the last digits, although the conversion is "automatic"; `(byte) 200`, `(short) 70000` and `(int) 3000000000L` all **wrapped around** with no error; and `Integer.parseInt("85") + 5` is `90` (numbers) while `"85" + 5` is `855` (text).

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | `int n = 3.5;` | narrowing needs a cast → "possible lossy conversion from double to int" | `int n = (int) 3.5;` — and remember it gives `3` |
| 2 | `double avg = total / 3;` | both operands are `int`: the division is done first and the decimals are gone before the widening | `(double) total / 3` |
| 3 | expecting `(int) 3.99` to give `4` | a cast cuts the fraction, it does not round | `Math.round(3.99)` |
| 4 | `byte c = a + b;` with two `byte` variables | `a + b` is promoted to `int` → "possible lossy conversion from int to byte" | `byte c = (byte) (a + b);` |
| 5 | `(int) "42"` | a cast cannot turn text into a number → "String cannot be converted to int" | `Integer.parseInt("42")` — and expect `NumberFormatException` for bad text |
| 6 | `(byte) 200` or `(int) 3000000000L` | the value does not fit, so it wraps around silently and the result is wrong | check the range first, or use `Math.toIntExact` |

## 🎤 Interview Questions

<details>
<summary><b>1. What is type casting, and what is the difference between implicit and explicit casting?</b></summary>

Type casting converts a value from one type to another. **Implicit** (widening) conversion is done automatically when nothing can be lost — `int` to `double`, `int` to `long`. **Explicit** (narrowing) conversion needs a cast written by you — `(int) 3.99` — because data can be lost: the fraction, or the high bits of a value that does not fit.

</details>

<details>
<summary><b>2. What is the widening order, and can a widening conversion lose data?</b></summary>

`byte → short → int → long → float → double`, and `char → int`. Widening never changes the size of the value, but `int → float`, `long → float` and `long → double` can lose **precision**, because a `float` keeps only about 7 significant digits and a `double` about 15: `float f = 123456789;` holds `123456792`.

</details>

<details>
<summary><b>3. What happens when you cast a <code>double</code> to <code>int</code>, and how do you round instead?</b></summary>

The part after the decimal point is **cut off** (truncation, towards zero): `(int) 3.99` is `3` and `(int) -3.99` is `-3`. To round to the nearest whole number use `Math.round(x)`, which returns a `long`, so write `(int) Math.round(x)` when you need an `int`. `Math.floor` and `Math.ceil` always round down and up.

</details>

<details>
<summary><b>4. What is type promotion, and why is <code>byte + byte</code> an <code>int</code>?</b></summary>

In an expression Java widens the operands to a common type: both to the larger one, and always to at least `int`. So `byte + byte`, `short * short` and `char + int` are all `int`. That is why `byte c = a + b;` does not compile — the `int` result needs a cast back: `(byte) (a + b)`.

</details>

<details>
<summary><b>5. What happens if the value does not fit when you narrow?</b></summary>

Java keeps only the lowest bits that fit and reports **no error**: `(byte) 200` is `-56` and `(int) 3000000000L` is `-1294967296`. To detect it, check the range first, or use `Math.toIntExact(long)`, which throws an `ArithmeticException` instead of wrapping around.

</details>

<details>
<summary><b>6. What is the difference between casting and parsing?</b></summary>

Casting converts between **related types** — numbers into other number types, or an object into a compatible class. Text is a different thing: `(int) "42"` does not compile. To read a number from text you **parse** it with `Integer.parseInt("42")` or `Double.parseDouble("3.5")` — which throw `NumberFormatException` for invalid text — and to turn a number into text you use `String.valueOf(42)`.

</details>

<details>
<summary><b>7. What are upcasting and downcasting for objects?</b></summary>

**Upcasting** treats an object as its more general type (`Object o = "hello";`) and is automatic and always safe. **Downcasting** treats it as a more specific type (`String s = (String) o;`) and needs a cast; if the real object is not of that type, a `ClassCastException` is thrown at run time. Check first with `instanceof`. The details are in polymorphism.md.

</details>

## 🏁 Summary

- **Type casting** converts a value to another type: **widening** is automatic and safe, **narrowing** needs a cast and can lose data.
- The widening order is **byte → short → int → long → float → double** (and char → int); `int → float` and `long → double` can still lose precision.
- A cast to an integer **cuts** the fraction (`(int) 3.99` is `3`); use **`Math.round`** to round, and remember that values that do not fit **wrap around** silently.
- In expressions **smaller types are promoted** — `byte + byte` is an `int`; and the cast must stand **before** the division: `(double) total / 3`.
- **Text and numbers are parsed, not cast** — `Integer.parseInt`, `Double.parseDouble`, `String.valueOf`.
- **Objects** can be upcast automatically and downcast with a cast — a wrong downcast throws a `ClassCastException`.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Widening (automatic) | `byte → short → int → long → float → double` · `char → int` |
| Narrowing (explicit) | `int n = (int) 3.99;` → `3` · may lose data |
| Round, not cut | `Math.round(x)` · `Math.floor(x)` · `Math.ceil(x)` |
| Keep decimals in a division | `(double) total / 3` — cast **before** dividing |
| Promotion | `byte + byte` → `int` · `int * double` → `double` |
| Text → number | `Integer.parseInt("42")` · `Double.parseDouble("3.5")` |
| Number → text | `String.valueOf(42)` · `"" + 42` |
| Digit character ↔ number | `'7' - '0'` → `7` · `(char) ('0' + 7)` → `'7'` |
| Objects | upcast is automatic · downcast `(String) obj` — check with `instanceof` |

> [!IMPORTANT]
> **Widen freely, narrow carefully:** widening costs nothing, but every narrowing cast is you promising the value fits — so cast on purpose, put the cast **before** the division, and parse text instead of casting it.
