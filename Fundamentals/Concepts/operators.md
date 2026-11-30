<a id="readme-top"></a>

# Operators

> **Operators are the symbols that work on values — they calculate, compare, combine conditions and update variables.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Operators-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Fundamentals — working with values |
| **Prerequisites** | Variables and data types |
| **Key keywords** | `+ - * / %` · `== != < >` · `&& \|\| !` · `++ --` · `? :` |
| **Works with** | Java 8 and above |
| **At a glance** | arithmetic · relational · logical · assignment · unary · ternary · bitwise — `*` before `+` · `&&` before `\|\|` |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

An **operator** is a symbol that performs an operation on one or more values, called **operands**. An operator together with its operands forms an **expression**, and every expression produces a value.

Operators are grouped by how many operands they take — **unary** (one), **binary** (two) and **ternary** (three) — and by what they do: calculate, compare, combine conditions, store a value or work on bits.

| Term | Meaning | Example with `int c = a + b * 2;` |
|---|---|---|
| **Operator** | A symbol that performs an operation | `+`, `*`, `=` |
| **Operand** | A value an operator works on | `a`, `b`, `2` |
| **Expression** | Operands and operators that produce one value | `a + b * 2` |
| **Unary · Binary · Ternary** | An operator with 1 · 2 · 3 operands | `-a` · `a + b` · `a > b ? a : b` |
| **Precedence** | Which operator is evaluated first | `*` comes before `+` |
| **Associativity** | The direction used when the precedence is equal | `a - b - c` is `(a - b) - c` — left to right |
| **Short-circuit** | Skipping the right side when the left side already decides the result | `a != 0 && 10 / a > 1` |

**The operator families**

| Family | Operators | Gives |
|---|---|---|
| **Arithmetic** | `+` `-` `*` `/` `%` | a number |
| **Relational (comparison)** | `==` `!=` `<` `>` `<=` `>=` | `true` or `false` |
| **Logical** | `&&` `\|\|` `!` | `true` or `false` |
| **Assignment** | `=` `+=` `-=` `*=` `/=` `%=` | stores a value in a variable |
| **Unary** | `+x` `-x` `++x` `x++` `--x` `x--` `!x` | a number or a `boolean` |
| **Ternary** | `condition ? a : b` | one of two values |
| **Bitwise and shift** | `&` `\|` `^` `~` `<<` `>>` | a number (worked out bit by bit) |
| **Type check** | `instanceof` | `true` or `false` |

> [!TIP]
> **Real-life analogy:** the keys of a calculator. `+`, `−`, `×` and `÷` calculate; the comparison keys answer yes or no questions ("is 7 bigger than 2?"); and the logical keys combine those answers with "and", "or" and "not".

## 📌 Key Points

1. **The result type follows the operand types** — `int` with `int` gives `int`, so `7 / 2` is `3`; make one side a `double` (`7 / 2.0`) to get `3.5`.
2. **`%` is the remainder** — `7 % 2` is `1`; dividing an `int` by zero throws `ArithmeticException`, while a `double` gives `Infinity` or `NaN`.
3. **`=` assigns, `==` compares** — for objects `==` compares references, so text is compared with `equals()`.
4. **`&&` and `||` short-circuit** — the right side is skipped when the left side already decides the result; `&` and `|` on booleans always evaluate both sides.
5. **`i++` and `++i` differ** — post-increment gives the old value and then adds one, pre-increment adds one first and gives the new value.
6. **Precedence decides the order** — `*`, `/`, `%` before `+`, `-`; comparisons before `&&`, `&&` before `||`; add parentheses whenever you are unsure.
7. **`+` also joins text** — as soon as one operand is a `String`, `+` concatenates, working from left to right: `1 + 2 + "3"` is `"33"`.
8. **Compound assignment includes a cast** — `b += 5` works for a `byte b`, while `b = b + 5` does not compile.

> [!IMPORTANT]
> **When both operands are `int`, the result is `int`** — `7 / 2` is `3` and `1 / 2` is `0`, because the fraction is cut off. If you need the decimals, make at least one operand a `double` **before** the division: `7 / 2.0` or `(double) 7 / 2`.

## ⚙️ How It Works

### Evaluating an expression — precedence

```text
int r = 10 - 2 * 3 + 8 / 4;

Step 1  2 * 3      = 6        (* and / come first, from left to right)
Step 2  8 / 4      = 2
Step 3  10 - 6     = 4        (then + and -, from left to right)
Step 4  4 + 2      = 6
Step 5  r = 6                 (the assignment is done last)
```

### Short-circuit evaluation

```text
int zero = 0;

if (zero != 0 && 10 / zero > 1)      Step 1  zero != 0 → false
                                     Step 2  the answer is already false → the right side is SKIPPED, no error

if ((zero != 0) & (10 / zero > 1))   Step 1  zero != 0 → false
                                     Step 2  & evaluates BOTH sides → 10 / 0 → ArithmeticException
```

### Increment: `i++` versus `++i`

```text
int a = 5;
int b = a++;     Step 1  b gets the OLD value 5        Step 2  a becomes 6
int c = ++a;     Step 3  a becomes 7                   Step 4  c gets the NEW value 7
```

### `+` with text — left to right

```text
1 + 2 + "3"      Step 1  1 + 2 = 3 (two ints, a real addition)      Step 2  3 + "3" = "33"
"1" + 2 + 3      Step 1  "1" + 2 = "12" (text, so it joins)         Step 2  "12" + 3 = "123"
```

> [!NOTE]
> Which type each variable has, and why the result of `int` and `int` stays an `int`, is explained in variables-and-data-types.md. Converting between types — for example `(double) 7 / 2` — is covered in type-casting.md, and the overview of all building blocks in fundamentals.md.

## 🔄 Syntax & Variations

### Arithmetic operators

With `int a = 7, b = 2;`:

| Operator | Name | Example | Result |
|---|---|---|---|
| `+` | addition (and text joining) | `a + b` | `9` |
| `-` | subtraction | `a - b` | `5` |
| `*` | multiplication | `a * b` | `14` |
| `/` | division | `a / b` | `3` — both are `int`, the fraction is cut off |
| `%` | remainder (modulus) | `a % b` | `1` |
| `/` with a `double` | decimal division | `a / 2.0` | `3.5` |

Special cases: `-7 % 3` is `-1` (the sign follows the left operand), `7.5 % 2` is `1.5` (`%` works on decimals too), `7.0 / 0` is `Infinity`, `0.0 / 0` is `NaN`, and `7 / 0` with two `int`s throws `ArithmeticException`.

### Relational operators

| Operator | Meaning | Example (`a = 7`, `b = 2`) | Result |
|---|---|---|---|
| `==` | equal to | `a == b` | `false` |
| `!=` | not equal to | `a != b` | `true` |
| `<` · `>` | less than · greater than | `a > b` | `true` |
| `<=` · `>=` | less than or equal · greater than or equal | `a >= 7` | `true` |

The result is always a `boolean`. Comparisons cannot be chained — `0 < x < 10` does not compile; write `x > 0 && x < 10`.

### Logical operators

| A | B | `A && B` | `A \|\| B` | `!A` |
|---|---|---|---|---|
| `true` | `true` | `true` | `true` | `false` |
| `true` | `false` | `false` | `true` | `false` |
| `false` | `true` | `false` | `true` | `true` |
| `false` | `false` | `false` | `false` | `true` |

### Assignment operators

| Operator | Meaning | Example (`x = 10`) | `x` afterwards |
|---|---|---|---|
| `=` | store a value | `x = 4;` | `4` |
| `+=` | add and store | `x += 5;` | `15` |
| `-=` | subtract and store | `x -= 3;` | `7` |
| `*=` | multiply and store | `x *= 2;` | `20` |
| `/=` | divide and store | `x /= 5;` | `2` |
| `%=` | remainder and store | `x %= 3;` | `1` |

### Unary operators

| Operator | Meaning | Example |
|---|---|---|
| `+x` · `-x` | positive · negative sign | `-a` |
| `x++` · `x--` | use the value, **then** add or subtract `1` | `b = a++;` |
| `++x` · `--x` | add or subtract `1`, **then** use the value | `c = ++a;` |
| `!x` | NOT — flips a `boolean` | `!done` |

### The ternary operator

```java
int max = (a > b) ? a : b;                          // if a > b then a, otherwise b
String size = (n < 10) ? "small" : (n < 100) ? "medium" : "large";    // nested — keep it short
```

### Bitwise and shift operators

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `&` | AND of every bit | `5 & 3` | `1` |
| `\|` | OR of every bit | `5 \| 3` | `7` |
| `^` | XOR — bits that differ | `5 ^ 3` | `6` |
| `<<` | shift left — doubles the value for each step | `5 << 1` | `10` |
| `>>` | shift right — halves the value for each step | `5 >> 1` | `2` |

`^` is **not** "to the power of" — `2 ^ 3` is `1`. Use `Math.pow(2, 3)`, which gives `8.0`.

### `+` with text

| Expression | Result | Why |
|---|---|---|
| `1 + 2` | `3` | two numbers are added |
| `"a" + 1 + 2` | `"a12"` | text comes first, so everything joins |
| `1 + 2 + "a"` | `"3a"` | `1 + 2` is calculated first |
| `"a" + (1 + 2)` | `"a3"` | the parentheses are calculated first |
| `'a' + 1` | `98` | `char` and `int` give an `int` |
| `(char) ('a' + 1)` | `'b'` | the cast turns the number back into a `char` |

### Precedence — highest first

| Level | Operators | Direction |
|---|---|---|
| 1 | `( )` · `[ ]` · `.` | left to right |
| 2 | `x++` · `x--` | left to right |
| 3 | `++x` · `--x` · `+x` · `-x` · `!` · `~` | right to left |
| 4 | `*` · `/` · `%` | left to right |
| 5 | `+` · `-` | left to right |
| 6 | `<<` · `>>` | left to right |
| 7 | `<` · `>` · `<=` · `>=` · `instanceof` | left to right |
| 8 | `==` · `!=` | left to right |
| 9 | `&` · then `^` · then `\|` | left to right |
| 10 | `&&` | left to right |
| 11 | `\|\|` | left to right |
| 12 | `? :` | right to left |
| 13 | `=` · `+=` · `-=` · `*=` · `/=` · `%=` | right to left |

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| Calculate | **arithmetic** `+ - * / %` | integer division cuts the fraction; `int` overflows silently |
| Ask a yes or no question | **relational** `== != < > <= >=` | `=` is not `==`; never compare decimals with `==`; compare text with `equals()` |
| Combine conditions | **`&&`**, **`\|\|`**, **`!`** | `&&` and `\|\|` short-circuit; use parentheses when you mix them |
| Change a variable | **`+=`**, **`++`**, **`--`** | `i++` and `++i` differ inside a larger expression |
| Pick one of two values | **ternary** `? :` | clear only when short — use `if / else` otherwise |
| Test even or odd, or a multiple | **`%`** | `n % 2 == 0` is even |
| Double or halve with bits | **`<<`**, **`>>`** | rarely needed at the beginning |
| A power | **`Math.pow(base, exponent)`** | `^` is XOR, not a power |

## 🎲 Example

**Problem:** a shop bill is `1200`. A **member** gets a `10%` discount when the bill is above `1000`; delivery is **free** when the discounted total is at least `1000`, otherwise it costs `50`. Work out what the customer pays and how much each of `4` friends pays if they split it.

**Dry run — step by step**

| Step | Expression | Value |
|---|---|---|
| 1 | `member && bill > 1000` | `true && true` → `true` |
| 2 | `discount = bill * 10 / 100` | `1200 * 10 = 12000`, then `12000 / 100` → `120` |
| 3 | `total = bill - discount` | `1200 - 120` → `1080` |
| 4 | `freeDelivery = total >= 1000` | `1080 >= 1000` → `true` |
| 5 | `fee = freeDelivery ? 0 : 50` | `true` → `0` |
| 6 | `payable = total + fee` | `1080 + 0` → `1080` |
| 7 | `payable / 4` and `payable % 4` | `270` each, remainder `0` |

✅ The customer pays **1080**, delivery is free, and four friends pay **270** each — arithmetic, relational, logical, ternary and remainder operators in one small calculation.

## 💻 Code

> Save it as `OperatorsDemo.java`, then run `javac OperatorsDemo.java` followed by `java OperatorsDemo`.

```java
public class OperatorsDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    public static void main(String[] args) {

        // ----- Arithmetic -----
        int a = 7;
        int b = 2;
        show("a + b / a - b / a * b", (a + b) + " / " + (a - b) + " / " + (a * b));
        show("a / b  (int division)", a / b);
        show("a % b  (remainder)", a % b);
        show("a / 2.0  (one double)", a / 2.0);
        show("-7 % 3  (sign of dividend)", -7 % 3);
        show("7.5 % 2  (works on doubles)", 7.5 % 2);
        show("7.0 / 0  (no exception)", 7.0 / 0);
        show("0.0 / 0", 0.0 / 0);
        try {
            show("7 / 0", a / (b - 2));
        } catch (ArithmeticException e) {
            show("7 / 0  (both int)", "ArithmeticException: " + e.getMessage());
        }

        // ----- Relational: the result is always a boolean -----
        show("a > b / a == b / a != b", (a > b) + " / " + (a == b) + " / " + (a != b));
        show("a >= 7 / a <= 6", (a >= 7) + " / " + (a <= 6));

        // ----- Logical operators and short-circuit evaluation -----
        boolean t = true;
        boolean f = false;
        show("t && f / t || f / !t", (t && f) + " / " + (t || f) + " / " + (!t));
        int zero = 0;
        show("zero != 0 && 10/zero > 1", zero != 0 && 10 / zero > 1);       // the right side is skipped
        try {
            boolean both = (zero != 0) & (10 / zero > 1);                   // & evaluates BOTH sides
        } catch (ArithmeticException e) {
            show("zero != 0 & 10/zero > 1", "ArithmeticException (both sides run)");
        }

        // ----- Assignment and compound assignment -----
        int x = 10;
        x += 5;
        show("x += 5", x);
        x -= 3;
        show("x -= 3", x);
        x *= 2;
        show("x *= 2", x);
        x /= 5;
        show("x /= 5  (int division)", x);
        x %= 3;
        show("x %= 3", x);
        byte small = 10;
        small += 5;                                     // OK: += includes a cast back to byte
        show("byte small += 5", small);
        // small = small + 5;                           // compile error: possible lossy conversion from int to byte

        // ----- Increment and decrement -----
        int i = 5;
        int post = i++;                                 // post gets the OLD value, then i becomes 6
        int pre = ++i;                                  // i becomes 7, then pre gets the NEW value
        show("post / pre / i", post + " / " + pre + " / " + i);
        int k = 5;
        k = k++;                                        // k++ gives 5, then the assignment stores 5 again
        show("k = k++", k);

        // ----- Ternary operator -----
        show("larger of 7 and 2", (a > b) ? a : b);
        int score = 65;
        String result = (score >= 90) ? "A" : (score >= 60) ? "Pass" : "Fail";
        show("nested ternary (score 65)", result);

        // ----- Precedence -----
        show("10 - 2 * 3 + 8 / 4", 10 - 2 * 3 + 8 / 4);
        show("(10 - 2) * (3 + 8) / 4", (10 - 2) * (3 + 8) / 4);
        show("1 + 2 > 2 && 3 < 5", 1 + 2 > 2 && 3 < 5);

        // ----- + with Strings: it joins text, from left to right -----
        show("1 + 2 + \"3\"", 1 + 2 + "3");
        show("\"1\" + 2 + 3", "1" + 2 + 3);
        show("\"a\" + (1 + 2)", "a" + (1 + 2));
        show("'a' + 1", 'a' + 1);
        show("(char) ('a' + 1)", (char) ('a' + 1));

        // ----- Bitwise and shift operators -----
        show("5 & 3 / 5 | 3 / 5 ^ 3", (5 & 3) + " / " + (5 | 3) + " / " + (5 ^ 3));
        show("5 << 1 / 5 >> 1", (5 << 1) + " / " + (5 >> 1));
        show("2 ^ 3  (XOR, not a power!)", 2 ^ 3);
        show("Math.pow(2, 3)", Math.pow(2, 3));

        // ----- == with decimals and with text -----
        show("0.1 + 0.2 == 0.3", 0.1 + 0.2 == 0.3);
        String s1 = "Java";
        String s2 = new String("Java");
        show("s1 == s2 / s1.equals(s2)", (s1 == s2) + " / " + s1.equals(s2));

        // ----- Putting it together: a shop bill -----
        int bill = 1200;
        boolean member = true;
        int discount = (member && bill > 1000) ? bill * 10 / 100 : 0;
        int total = bill - discount;
        boolean freeDelivery = total >= 1000;
        int fee = freeDelivery ? 0 : 50;
        int payable = total + fee;
        show("discount / total", discount + " / " + total);
        show("free delivery / payable", freeDelivery + " / " + payable);
        show("split among 4 (each / left)", (payable / 4) + " / " + (payable % 4));
    }
}
```

**Output**

```text
a + b / a - b / a * b         : 9 / 5 / 14
a / b  (int division)         : 3
a % b  (remainder)            : 1
a / 2.0  (one double)         : 3.5
-7 % 3  (sign of dividend)    : -1
7.5 % 2  (works on doubles)   : 1.5
7.0 / 0  (no exception)       : Infinity
0.0 / 0                       : NaN
7 / 0  (both int)             : ArithmeticException: / by zero
a > b / a == b / a != b       : true / false / true
a >= 7 / a <= 6               : true / false
t && f / t || f / !t          : false / true / false
zero != 0 && 10/zero > 1      : false
zero != 0 & 10/zero > 1       : ArithmeticException (both sides run)
x += 5                        : 15
x -= 3                        : 12
x *= 2                        : 24
x /= 5  (int division)        : 4
x %= 3                        : 1
byte small += 5               : 15
post / pre / i                : 5 / 7 / 7
k = k++                       : 5
larger of 7 and 2             : 7
nested ternary (score 65)     : Pass
10 - 2 * 3 + 8 / 4            : 6
(10 - 2) * (3 + 8) / 4        : 22
1 + 2 > 2 && 3 < 5            : true
1 + 2 + "3"                   : 33
"1" + 2 + 3                   : 123
"a" + (1 + 2)                 : a3
'a' + 1                       : 98
(char) ('a' + 1)              : b
5 & 3 / 5 | 3 / 5 ^ 3         : 1 / 7 / 6
5 << 1 / 5 >> 1               : 10 / 2
2 ^ 3  (XOR, not a power!)    : 1
Math.pow(2, 3)                : 8.0
0.1 + 0.2 == 0.3              : false
s1 == s2 / s1.equals(s2)      : false / true
discount / total              : 120 / 1080
free delivery / payable       : true / 1080
split among 4 (each / left)   : 270 / 0
```

> [!NOTE]
> A few lines to look at twice: `k = k++` stays `5` — the `++` produced the old value `5` and the assignment then stored it back; `7.0 / 0` gives `Infinity` but `7 / 0` with two `int`s throws an exception; `zero != 0 & ...` blew up because `&` evaluated both sides while `&&` skipped the right side; and `2 ^ 3` is `1` because `^` is XOR, not a power.

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | `if (x = 5)` | `=` assigns — with an `int` it does not compile ("int cannot be converted to boolean"), and with a `boolean` (`if (done = true)`) it compiles and is always `true` | `if (x == 5)` |
| 2 | `double avg = 7 / 2;` and expecting `3.5` | both operands are `int`, so the division is done first and gives `3` | `7 / 2.0` or `(double) 7 / 2` |
| 3 | `2 ^ 3` for "2 to the power 3" | `^` is XOR and gives `1` | `Math.pow(2, 3)` |
| 4 | `1 + 2 + "3"` expected to be `"123"` | `+` works left to right: `1 + 2` is added first → `"33"` | use parentheses or put the text first: `"" + 1 + 2 + 3` |
| 5 | `0 < x < 10` | comparisons cannot be chained → "bad operand types for binary operator '<'" | `x > 0 && x < 10` |
| 6 | `i = i++;` and expecting `i` to grow | `i++` gives the old value and the assignment stores it back — `i` does not change | just `i++;` — and do not mix `++` into larger expressions |

## 🎤 Interview Questions

<details>
<summary><b>1. What are the types of operators in Java?</b></summary>

Arithmetic (`+ - * / %`), relational (`== != < > <= >=`), logical (`&& || !`), assignment (`= += -= *= /= %=`), unary (`+ - ++ -- !`), ternary (`? :`), bitwise and shift (`& | ^ ~ << >>`), and `instanceof` for type checks. By operand count they are unary (one operand), binary (two) or ternary (three).

</details>

<details>
<summary><b>2. What is the difference between <code>/</code> and <code>%</code>, and what happens when you divide by zero?</b></summary>

`/` gives the quotient — for two `int`s the fraction is cut off (`7 / 2` is `3`) — and `%` gives the remainder (`7 % 2` is `1`). Dividing an `int` by zero throws an `ArithmeticException`; dividing a `double` by zero does not throw: `7.0 / 0` is `Infinity` and `0.0 / 0` is `NaN` (not a number).

</details>

<details>
<summary><b>3. What is the difference between <code>i++</code> and <code>++i</code>?</b></summary>

Both add `1` to `i`. **Post-increment** `i++` gives the **old** value and then increases; **pre-increment** `++i` increases first and gives the **new** value. With `a = 5`, `b = a++;` makes `b = 5` and `a = 6`; `c = ++a;` makes `a = 7` and `c = 7`. As a statement on its own the two behave the same.

</details>

<details>
<summary><b>4. What is the difference between <code>&&</code> and <code>&</code>?</b></summary>

`&&` is the **short-circuit** AND: if the left side is `false`, the right side is **not evaluated**, so `x != 0 && 10 / x > 1` is safe. `&` on booleans always evaluates **both** sides (and on integers it is a bitwise AND). `||` and `|` behave the same way for OR.

</details>

<details>
<summary><b>5. What is operator precedence? Give an example.</b></summary>

Precedence decides which operator is evaluated first when an expression has several. `*`, `/` and `%` come before `+` and `-`, comparisons come before `&&`, and `&&` comes before `||`. So `10 - 2 * 3` is `4`, not `24`. Operators of the same precedence are evaluated left to right (except assignment, the ternary and unary operators). When in doubt, add parentheses.

</details>

<details>
<summary><b>6. What does <code>+</code> do with Strings and chars?</b></summary>

If one operand is a `String`, `+` **joins** the text, working from left to right: `"a" + 1 + 2` is `"a12"`, but `1 + 2 + "a"` is `"3a"`. With two numbers it adds, and a `char` takes part as a number: `'a' + 1` is the `int` `98`; cast it back with `(char) ('a' + 1)` to get `'b'`.

</details>

<details>
<summary><b>7. What is the ternary operator, and when should you use it?</b></summary>

`condition ? valueIfTrue : valueIfFalse` is a short `if / else` that **gives a value**: `int max = (a > b) ? a : b;`. Use it for simple choices between two values. Nested ternaries get hard to read, so switch to `if / else` when the logic grows.

</details>

## 🏁 Summary

- An **operator** works on **operands**; operators plus operands form an **expression** that produces a value.
- The families: **arithmetic**, **relational** (give a `boolean`), **logical**, **assignment**, **unary**, **ternary** and **bitwise**.
- **`int` with `int` gives `int`** — `7 / 2` is `3`; `%` is the remainder; `int / 0` throws, `double / 0` gives `Infinity`.
- **`&&` and `||` short-circuit**; **`i++`** gives the old value, **`++i`** the new one; **`=` assigns**, **`==` compares**.
- **Precedence**: parentheses → unary → `* / %` → `+ -` → relational → `== !=` → `&&` → `||` → `?:` → `=`; `+` joins text from left to right.
- `^` is **XOR** — use `Math.pow` for a power, and write comparison chains as `x > 0 && x < 10`.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Arithmetic | `+ - * / %` — `7 / 2` → `3` · `7 % 2` → `1` · `7 / 2.0` → `3.5` |
| Compare | `== != < > <= >=` → `boolean` — never chain like `0 < x < 10` |
| Combine conditions | `&&` (and) · `\|\|` (or) · `!` (not) — `&&` and `\|\|` short-circuit |
| Update a variable | `x += 3` · `i++` (old value) · `++i` (new value) |
| Pick one of two | `condition ? a : b` |
| Text | `"a" + 1 + 2` → `"a12"` · `1 + 2 + "a"` → `"3a"` |
| Power | `Math.pow(2, 3)` — `^` is XOR |
| Precedence | `( )` → unary → `* / %` → `+ -` → relational → `== !=` → `&&` → `\|\|` → `? :` → `=` |

> [!IMPORTANT]
> **When in doubt, use parentheses:** they cost nothing, they make the order of evaluation obvious to the next reader — and to you — and they remove the most common operator bugs.
