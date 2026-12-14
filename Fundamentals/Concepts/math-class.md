<a id="readme-top"></a>

# Math Class

> **The `Math` class is a toolbox of ready-made static methods for numbers — absolute value, powers, roots, rounding, minimum and maximum, safe remainders and overflow-checked arithmetic.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Math_Class-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Fundamentals — working with numbers (`java.lang.Math`) |
| **Prerequisites** | Variables and data types, operators, type casting, methods |
| **Key keywords** | `Math.abs` · `Math.pow` · `Math.sqrt` · `Math.floorMod` · `Math.addExact` · `Math.max` |
| **Works with** | Java 8 and above |
| **At a glance** | every method is `static` — no object, no import · most return a `double` · `%` can be negative, `floorMod` is not |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

The **`Math` class** (in `java.lang`) holds the most common mathematical operations as **static methods** — `Math.sqrt(16)`, `Math.max(3, 8)`, `Math.abs(-7)` — and two constants, `Math.PI` and `Math.E`. You do not create a `Math` object and you do not need an `import`: `java.lang` is available in every program.

For DSA the class matters for more than calculators: it gives you **safe remainders** for wrapping around an array, **overflow-checked arithmetic**, correct **rounding** and the building blocks for prime and square checks.

| Term | Meaning | Example |
|---|---|---|
| **Static method** | Called on the class name, not on an object | `Math.sqrt(16)` |
| **Constant** | A fixed value stored in the class | `Math.PI` |
| **Floor / ceiling** | Round down / round up | `Math.floor(-2.5)` → `-3.0` · `Math.ceil(-2.5)` → `-2.0` |
| **Round** | Round to the nearest whole number | `Math.round(2.5)` → `3` |
| **Radians** | The angle unit that the trigonometric methods use | `Math.toRadians(180)` → `π` |
| **Floor modulus** | A remainder that takes the sign of the divisor | `Math.floorMod(-7, 3)` → `2` |
| **Overflow** | A result outside the range of its type | `Integer.MAX_VALUE + 1` |
| **Exact method** | An arithmetic method that throws on overflow | `Math.addExact(a, b)` |

**What type does a method return?**

| Method | Returns |
|---|---|
| `abs`, `max`, `min` | the same type as the arguments (`int`, `long`, `double`) |
| `pow`, `sqrt`, `cbrt`, `floor`, `ceil`, `log`, `random` | always `double` |
| `round` | `long` for a `double`, `int` for a `float` |
| `floorMod`, `floorDiv`, `addExact`, `multiplyExact` | the same integer type as the arguments |

> [!TIP]
> **Real-life analogy:** a scientific calculator on your desk. You do not have to know how it finds a square root — you press the key and read the result — but you do have to know what each key does with negative numbers, decimals and numbers that are too big.

## 📌 Key Points

1. **No object, no import** — `Math.sqrt(25)` works anywhere, because the methods are `static` and `java.lang` is always imported.
2. **Most methods return a `double`** — `Math.sqrt(16)` is `4.0` and `Math.pow(2, 10)` is `1024.0`; cast with `(int)` when you need a whole number.
3. **Rounding has four faces** — `(int) x` cuts towards zero, `Math.floor` goes down, `Math.ceil` goes up, `Math.round` goes to the nearest (a `.5` goes up: `2.5` → `3`, `-2.5` → `-2`).
4. **`%` can be negative** — `-7 % 3` is `-1`; `Math.floorMod(-7, 3)` is `2`, which is what you want for wrapping an index around a circle.
5. **`Math.abs(Integer.MIN_VALUE)` is still negative** — the positive value does not fit in an `int`.
6. **`Exact` methods refuse to overflow** — `addExact`, `multiplyExact` and `toIntExact` throw an `ArithmeticException` instead of wrapping around silently.
7. **`Math.pow` is a `double` calculation** — exact only up to about `2⁵³`; for large integer powers use a loop (or fast power with a modulus).
8. **Compute the midpoint safely** — `(lo + hi) / 2` can overflow; `lo + (hi - lo) / 2` cannot.

> [!IMPORTANT]
> **`Math.pow` and `Math.sqrt` work on `double`s.** They are perfect for small numbers, but a `double` has only about 15 correct digits: `(long) Math.pow(3, 39)` is **not** `3³⁹`. For exact integer results beyond about 9 × 10¹⁵, or for powers with a modulus, write an integer loop instead.

## ⚙️ How It Works

### Four ways to turn a decimal into a whole number

| `x` | `(int) x` — cut | `Math.floor(x)` — down | `Math.ceil(x)` — up | `Math.round(x)` — nearest |
|---|---|---|---|---|
| `2.7` | `2` | `2.0` | `3.0` | `3` |
| `2.5` | `2` | `2.0` | `3.0` | `3` |
| `2.1` | `2` | `2.0` | `3.0` | `2` |
| `-2.1` | `-2` | `-3.0` | `-2.0` | `-2` |
| `-2.5` | `-2` | `-3.0` | `-2.0` | `-2` |
| `-2.7` | `-2` | `-3.0` | `-2.0` | `-3` |

For positive numbers `(int)` and `floor` agree; for negative numbers they differ.

### `%` versus `floorMod`

```text
-7 % 3             Java divides toward zero:  -7 = 3 × (-2) + (-1)     → the remainder is -1
Math.floorMod(-7, 3)   floor division:        -7 = 3 × (-3) + 2        → the remainder is 2

A ring of 10 seats, you stand on seat 2 and move 5 seats back:
(2 - 5) % 10                = -3     ✘ not a valid index
Math.floorMod(2 - 5, 10)    =  7     ✔ wraps around to seat 7
```

### Ceiling division — the trap

```text
Math.ceil(47 / 10)       Step 1  47 / 10 is an INTEGER division → 4        Step 2  ceil(4) → 4.0     ✘ you wanted 5
Math.ceil(47 / 10.0)     Step 1  47 / 10.0 → 4.7                           Step 2  ceil(4.7) → 5.0   ✔
(47 + 10 - 1) / 10       Step 1  56 / 10 is an integer division → 5                                    ✔ no Math needed
```

### Overflow — silent or exact

```text
Integer.MAX_VALUE + 1             → -2147483648         wraps around, no error
Math.addExact(Integer.MAX_VALUE, 1)   → ArithmeticException: integer overflow
```

> [!NOTE]
> Why `int` wraps around, and how a cast loses data, is explained in variables-and-data-types.md and type-casting.md; the operators `/` and `%` are in operators.md. The wrapper classes with their own `MAX_VALUE` constants come next, in wrapper-classes.md.

## 🔄 Syntax & Variations

### Constants

| Constant | Value |
|---|---|
| `Math.PI` | `3.141592653589793` |
| `Math.E` | `2.718281828459045` |

### Basics

| Method | Example | Result | Note |
|---|---|---|---|
| **`abs(x)`** | `Math.abs(-7)` | `7` | `Math.abs(Integer.MIN_VALUE)` is still negative |
| **`max(a, b)`** | `Math.max(3, 8)` | `8` | for three values: `Math.max(a, Math.max(b, c))` |
| **`min(a, b)`** | `Math.min(3, 8)` | `3` | |
| **`signum(x)`** | `Math.signum(-4.2)` | `-1.0` | `-1.0`, `0.0` or `1.0` |
| **clamp a value** | `Math.max(0, Math.min(100, x))` | `100` for `x = 120` | keeps `x` within `0` … `100` |

### Powers, roots and logarithms (all return `double`)

| Method | Example | Result |
|---|---|---|
| **`pow(a, b)`** | `Math.pow(2, 10)` | `1024.0` |
| **`sqrt(x)`** | `Math.sqrt(16)` | `4.0` — and `NaN` for a negative `x` |
| **`cbrt(x)`** | `Math.cbrt(27)` | `3.0` |
| **`hypot(a, b)`** | `Math.hypot(3, 4)` | `5.0` — the length of the hypotenuse |
| **`log10(x)`** · **`log(x)`** | `Math.log10(1000)` | `3.0` · `log` is the natural logarithm |
| **`exp(x)`** | `Math.exp(0)` | `1.0` — `e` to the power `x` |

### Rounding

| Method | Example | Result |
|---|---|---|
| **`floor(x)`** | `Math.floor(-2.7)` | `-3.0` |
| **`ceil(x)`** | `Math.ceil(2.1)` | `3.0` |
| **`round(x)`** | `Math.round(2.5)` | `3` — a `long`, so write `(int) Math.round(x)` for an `int` |
| **`rint(x)`** | `Math.rint(2.5)` · `Math.rint(3.5)` | `2.0` · `4.0` — a tie goes to the even number |

### Remainders and division

| Expression | Example | Result | Note |
|---|---|---|---|
| **`a % b`** | `-7 % 3` | `-1` | takes the sign of `a` |
| **`Math.floorMod(a, b)`** | `Math.floorMod(-7, 3)` | `2` | takes the sign of `b` — never negative for a positive `b` |
| **`a / b`** | `-7 / 3` | `-2` | cuts towards zero |
| **`Math.floorDiv(a, b)`** | `Math.floorDiv(-7, 3)` | `-3` | rounds down |

### Exact arithmetic (throws `ArithmeticException` on overflow)

| Method | Example | Result |
|---|---|---|
| **`addExact(a, b)`** · `subtractExact` | `Math.addExact(2, 3)` | `5` — `Math.addExact(Integer.MAX_VALUE, 1)` throws |
| **`multiplyExact(a, b)`** | `Math.multiplyExact(100000L, 100000L)` | `10000000000` — with two `int`s it would throw |
| **`incrementExact(a)`** · `negateExact(a)` | `Math.incrementExact(5)` | `6` |
| **`toIntExact(long)`** | `Math.toIntExact(3000000000L)` | throws — the value does not fit an `int` |

### Angles

| Method | Example | Result |
|---|---|---|
| **`toRadians(deg)`** | `Math.toRadians(90)` | `1.5707963267948966` |
| **`toDegrees(rad)`** | `Math.toDegrees(Math.PI)` | `180.0` |
| **`sin`** · `cos` · `tan` | `Math.sin(Math.toRadians(90))` | `1.0` — the angle is in **radians** |

### Random numbers

| Way | Example | Result |
|---|---|---|
| **`Math.random()`** | `Math.random()` | a `double` with `0.0 <= r < 1.0` |
| **A whole number in a range** | `(int) (Math.random() * 6) + 1` | `1` … `6` — a dice roll |
| **`java.util.Random`** | `new Random().nextInt(100)` | `0` … `99` |
| **A repeatable sequence** | `new Random(42)` | the same seed always gives the same numbers |

### Patterns you will use again and again

| Task | Code |
|---|---|
| Integer ceiling division | `(a + b - 1) / b` |
| Safe midpoint (binary search) | `lo + (hi - lo) / 2` |
| Wrap an index around `n` slots | `Math.floorMod(i, n)` |
| Is `n` a perfect square? | `int r = (int) Math.sqrt(n); r * r == n` |
| Prime check limit | `for (int i = 2; i * i <= n; i++)` — no `sqrt` needed |
| Distance between two numbers | `Math.abs(a - b)` |

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| The larger or smaller of two values | **`Math.max` · `Math.min`** | a nest of calls for three or more |
| The size of a difference, ignoring the sign | **`Math.abs`** | `Math.abs(Integer.MIN_VALUE)` stays negative |
| A square root, a small power | **`Math.sqrt` · `Math.pow`** | the result is a `double` — cast if needed |
| A large exact power, or a power with a modulus | **a loop or fast power** | `Math.pow` loses precision beyond about 15 digits |
| Wrapping an index around an array or a circle | **`Math.floorMod`** | `%` gives a negative index for negative values |
| Rounding to the nearest | **`Math.round`** | returns a `long` — cast it for an `int` |
| Rounding up an integer division | **`(a + b - 1) / b`** | `Math.ceil(a / b)` divides as integers first |
| An addition or multiplication that might overflow | **`Math.addExact` · `Math.multiplyExact`** | throws instead of continuing — catch it if you expect it |
| A random number | **`Math.random()`** · `Random` | use a seed when you need the same numbers again |

## 🎲 Example

**Problem:** a school has **47** students and every bus seats **10**; a student on seat **2** of a ring of **10** seats moves **5** seats back; check whether **144** is a perfect square; and add `Integer.MAX_VALUE` and `1` **safely**.

**Dry run — step by step**

| Task | Wrong way | Right way |
|---|---|---|
| Buses needed (`47 / 10`, rounded up) | `Math.ceil(47 / 10)` → `4.0` — the division is done on integers first | `(47 + 10 - 1) / 10` → `5` |
| Seat after moving 5 back on a ring of 10 | `(2 - 5) % 10` → `-3` — not a seat | `Math.floorMod(2 - 5, 10)` → `7` |
| Is 144 a perfect square? | comparing `Math.sqrt(144) == 12` works here, but breaks for large numbers | `int r = (int) Math.sqrt(144);` then `r * r == 144` → `true` |
| `Integer.MAX_VALUE + 1` | `+` → `-2147483648`, no warning | `Math.addExact(Integer.MAX_VALUE, 1)` → `ArithmeticException` |

✅ Every `Math` helper has a small trap next to it — rounding, negative remainders, floating-point precision and overflow — and each trap has a one-line fix.

## 💻 Code

> Save it as `MathClassDemo.java`, then run `javac MathClassDemo.java` followed by `java MathClassDemo`.

```java
import java.util.Random;

public class MathClassDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    public static void main(String[] args) {

        // ----- Constants -----
        show("Math.PI / Math.E", Math.PI + " / " + Math.E);

        // ----- Basics: abs, max, min, signum -----
        show("abs(-7) / abs(7.5)", Math.abs(-7) + " / " + Math.abs(7.5));
        show("max(3, 8) / min(3, 8)", Math.max(3, 8) + " / " + Math.min(3, 8));
        show("signum(-4.2) / (0) / (9)", Math.signum(-4.2) + " / " + Math.signum(0.0) + " / " + Math.signum(9.0));
        show("clamp 120 into 0..100", Math.max(0, Math.min(100, 120)));
        show("abs(Integer.MIN_VALUE)", Math.abs(Integer.MIN_VALUE));        // still negative!

        // ----- Powers and roots: they return double -----
        show("pow(2, 10)", Math.pow(2, 10));
        show("(int) pow(2, 10)", (int) Math.pow(2, 10));
        show("sqrt(16) / cbrt(27)", Math.sqrt(16) + " / " + Math.cbrt(27));
        show("sqrt(-1)", Math.sqrt(-1));                                    // NaN: not a number
        show("hypot(3, 4)", Math.hypot(3, 4));
        show("log10(1000) / log(Math.E)", Math.log10(1000) + " / " + Math.log(Math.E));

        // ----- Rounding: floor, ceil, round and the cast -----
        show("floor(2.7) / floor(-2.7)", Math.floor(2.7) + " / " + Math.floor(-2.7));
        show("ceil(2.1) / ceil(-2.1)", Math.ceil(2.1) + " / " + Math.ceil(-2.1));
        show("round(2.4) / round(2.6)", Math.round(2.4) + " / " + Math.round(2.6));
        show("round(2.5) / round(-2.5)", Math.round(2.5) + " / " + Math.round(-2.5));
        show("(int) 2.7 / (int) -2.7", (int) 2.7 + " / " + (int) -2.7);
        show("rint(2.5) / rint(3.5)", Math.rint(2.5) + " / " + Math.rint(3.5));

        // ----- Remainders: % can be negative, floorMod never is (for a positive divisor) -----
        show("-7 % 3 / floorMod(-7, 3)", (-7 % 3) + " / " + Math.floorMod(-7, 3));
        show("-7 / 3 / floorDiv(-7, 3)", (-7 / 3) + " / " + Math.floorDiv(-7, 3));
        int ring = 10;
        int seat = 2;
        show("(2 - 5) % 10", (seat - 5) % ring);                            // -3: not a valid index
        show("floorMod(2 - 5, 10)", Math.floorMod(seat - 5, ring));         // 7: wraps around the ring

        // ----- Ceiling division: the classic trap -----
        show("Math.ceil(47 / 10)", Math.ceil(47 / 10));                     // integer division happens first
        show("Math.ceil(47 / 10.0)", Math.ceil(47 / 10.0));
        show("(47 + 10 - 1) / 10", (47 + 10 - 1) / 10);                     // integer ceiling division

        // ----- Overflow: silent versus exact -----
        show("MAX_VALUE + 1", Integer.MAX_VALUE + 1);
        try {
            Math.addExact(Integer.MAX_VALUE, 1);
        } catch (ArithmeticException e) {
            show("addExact(MAX_VALUE, 1)", "ArithmeticException: " + e.getMessage());
        }
        try {
            Math.multiplyExact(100000, 100000);
        } catch (ArithmeticException e) {
            show("multiplyExact(100000, 100000)", "ArithmeticException: " + e.getMessage());
        }
        show("multiplyExact with longs", Math.multiplyExact(100000L, 100000L));
        try {
            Math.toIntExact(3000000000L);
        } catch (ArithmeticException e) {
            show("toIntExact(3000000000L)", "ArithmeticException: " + e.getMessage());
        }
        int lo = 2000000000;
        int hi = 2100000000;
        show("(lo + hi) / 2  (overflow)", (lo + hi) / 2);
        show("lo + (hi - lo) / 2", lo + (hi - lo) / 2);

        // ----- A perfect square, and the limits of pow -----
        int num = 144;
        int root = (int) Math.sqrt(num);
        show("144 is a perfect square?", root * root == num);
        long exact = 1;
        for (int i = 0; i < 39; i++) {
            exact *= 3;
        }
        show("3^39 by a loop (exact)", exact);
        show("(long) Math.pow(3, 39)", (long) Math.pow(3, 39));

        // ----- Trigonometry works in radians -----
        show("sin(90 degrees)", Math.sin(Math.toRadians(90)));
        show("toDegrees(Math.PI)", Math.toDegrees(Math.PI));

        // ----- Random numbers -----
        double r = Math.random();                                           // 0.0 <= r < 1.0
        show("random is in [0, 1) ?", r >= 0.0 && r < 1.0);
        int dice = (int) (Math.random() * 6) + 1;                           // 1 .. 6
        show("dice is in 1..6 ?", dice >= 1 && dice <= 6);
        Random seeded = new Random(42);                                     // the same seed gives the same numbers
        show("new Random(42).nextInt(100)", seeded.nextInt(100));
    }
}
```

**Output**

```text
Math.PI / Math.E              : 3.141592653589793 / 2.718281828459045
abs(-7) / abs(7.5)            : 7 / 7.5
max(3, 8) / min(3, 8)         : 8 / 3
signum(-4.2) / (0) / (9)      : -1.0 / 0.0 / 1.0
clamp 120 into 0..100         : 100
abs(Integer.MIN_VALUE)        : -2147483648
pow(2, 10)                    : 1024.0
(int) pow(2, 10)              : 1024
sqrt(16) / cbrt(27)           : 4.0 / 3.0
sqrt(-1)                      : NaN
hypot(3, 4)                   : 5.0
log10(1000) / log(Math.E)     : 3.0 / 1.0
floor(2.7) / floor(-2.7)      : 2.0 / -3.0
ceil(2.1) / ceil(-2.1)        : 3.0 / -2.0
round(2.4) / round(2.6)       : 2 / 3
round(2.5) / round(-2.5)      : 3 / -2
(int) 2.7 / (int) -2.7        : 2 / -2
rint(2.5) / rint(3.5)         : 2.0 / 4.0
-7 % 3 / floorMod(-7, 3)      : -1 / 2
-7 / 3 / floorDiv(-7, 3)      : -2 / -3
(2 - 5) % 10                  : -3
floorMod(2 - 5, 10)           : 7
Math.ceil(47 / 10)            : 4.0
Math.ceil(47 / 10.0)          : 5.0
(47 + 10 - 1) / 10            : 5
MAX_VALUE + 1                 : -2147483648
addExact(MAX_VALUE, 1)        : ArithmeticException: integer overflow
multiplyExact(100000, 100000) : ArithmeticException: integer overflow
multiplyExact with longs      : 10000000000
toIntExact(3000000000L)       : ArithmeticException: integer overflow
(lo + hi) / 2  (overflow)     : -97483648
lo + (hi - lo) / 2            : 2050000000
144 is a perfect square?      : true
3^39 by a loop (exact)        : 4052555153018976267
(long) Math.pow(3, 39)        : 4052555153018976256
sin(90 degrees)               : 1.0
toDegrees(Math.PI)            : 180.0
random is in [0, 1) ?         : true
dice is in 1..6 ?             : true
new Random(42).nextInt(100)   : 30
```

> [!NOTE]
> Four lines to look at twice: `abs(Integer.MIN_VALUE)` is **negative**; `(lo + hi) / 2` went **negative** because the sum overflowed, while `lo + (hi - lo) / 2` is right; `(long) Math.pow(3, 39)` ends in `...256`, while the exact value ends in `...267` — the `double` ran out of digits; and `Math.ceil(47 / 10)` is `4.0` because `47 / 10` was an integer division before `ceil` ever saw it.

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | `Math.ceil(a / b)` with two `int`s | `a / b` is an integer division, so the fraction is gone before `ceil` runs | `(a + b - 1) / b`, or `Math.ceil(a / (double) b)` |
| 2 | `Math.abs(Integer.MIN_VALUE)` | the positive value does not fit in an `int` — the result is still negative | use a `long`, or handle that value separately |
| 3 | `(lo + hi) / 2` | the sum can overflow and the midpoint turns negative | `lo + (hi - lo) / 2` |
| 4 | `(i - 1) % n` to step back around an array | for `i = 0` the result is `-1` → `ArrayIndexOutOfBoundsException` | `Math.floorMod(i - 1, n)` |
| 5 | `(long) Math.pow(3, 39)` or any large exact power | `Math.pow` works on `double`s with about 15 correct digits | a loop, or fast power with a modulus |
| 6 | `int r = Math.round(2.5);` | `Math.round(double)` returns a `long` → "possible lossy conversion from long to int" | `int r = (int) Math.round(2.5);` |

## 🎤 Interview Questions

<details>
<summary><b>1. Do you create an object of the <code>Math</code> class?</b></summary>

No. `Math` is a `final` class in `java.lang` with a private constructor, and all of its methods and constants are `static` — you call them as `Math.sqrt(16)`. It needs no `import`, because everything in `java.lang` is imported automatically.

</details>

<details>
<summary><b>2. What is the difference between <code>Math.round</code>, <code>Math.floor</code>, <code>Math.ceil</code> and a cast to <code>int</code>?</b></summary>

`(int) x` cuts the fraction towards zero. `Math.floor(x)` rounds down and `Math.ceil(x)` rounds up — both return a `double`. `Math.round(x)` rounds to the nearest whole number (a `.5` goes up) and returns a `long`. For positive numbers `(int)` and `floor` agree; for negative numbers they do not: `(int) -2.7` is `-2`, `Math.floor(-2.7)` is `-3.0`.

</details>

<details>
<summary><b>3. What is the difference between <code>%</code> and <code>Math.floorMod</code>?</b></summary>

`%` keeps the sign of the **left** operand, so `-7 % 3` is `-1`. `Math.floorMod(-7, 3)` keeps the sign of the **divisor**, so it is `2`, and it is never negative when the divisor is positive. Use `floorMod` to wrap an index around an array or a circular buffer, and for modular arithmetic with negative numbers.

</details>

<details>
<summary><b>4. Why can <code>Math.abs(Integer.MIN_VALUE)</code> be negative?</b></summary>

An `int` ranges from `-2,147,483,648` to `2,147,483,647` — there is one more negative value than positive ones. The absolute value of `MIN_VALUE` would be `2,147,483,648`, which does not fit, so it overflows back to `MIN_VALUE`. Use a `long` when this value is possible.

</details>

<details>
<summary><b>5. What are the <code>Exact</code> methods and when do you use them?</b></summary>

`addExact`, `subtractExact`, `multiplyExact`, `incrementExact`, `negateExact` and `toIntExact` do the normal arithmetic but throw an `ArithmeticException` when the result overflows, instead of wrapping around silently. Use them when a wrong answer is worse than a crash — for example when multiplying large values, or when you narrow a `long` to an `int`.

</details>

<details>
<summary><b>6. How do you round up an integer division, and how do you compute a safe midpoint?</b></summary>

Integer ceiling division: `(a + b - 1) / b` — `Math.ceil(a / b)` does not work because `a / b` is already truncated. Safe midpoint for binary search: `lo + (hi - lo) / 2` — the expression `(lo + hi) / 2` overflows when `lo + hi` is larger than `Integer.MAX_VALUE`.

</details>

<details>
<summary><b>7. Is <code>Math.pow</code> good for integer powers?</b></summary>

Only for small ones. It returns a `double`, which has about 15–16 correct digits (53 bits), so exact integer results beyond about 9 × 10¹⁵ are wrong — `(long) Math.pow(3, 39)` differs from the real value. For exact powers write a loop; for powers with a modulus use fast (binary) exponentiation.

</details>

## 🏁 Summary

- The **`Math` class** is a toolbox of **static** methods in `java.lang` — no object and no import — plus the constants `Math.PI` and `Math.E`.
- Most methods return a **`double`**; `abs`, `max` and `min` keep the argument type, and `Math.round` returns a **`long`**.
- **Rounding** has four faces: `(int)` cuts, `floor` goes down, `ceil` goes up, `round` goes to the nearest.
- **`%` can be negative** — use `Math.floorMod` for circular indexes; **`Exact`** methods throw on overflow instead of wrapping around.
- Watch out for **`Math.abs(Integer.MIN_VALUE)`**, the midpoint **`(lo + hi) / 2`**, the integer ceiling trap `Math.ceil(a / b)`, and **`Math.pow`** for large exact numbers.
- Handy DSA patterns: `(a + b - 1) / b`, `lo + (hi - lo) / 2`, `Math.floorMod(i, n)`, and `i * i <= n` for prime checks.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Larger / smaller / absolute value | `Math.max(a, b)` · `Math.min(a, b)` · `Math.abs(x)` |
| Power / square root | `Math.pow(a, b)` · `Math.sqrt(x)` — both `double` |
| Round | `(int) x` cut · `Math.floor(x)` down · `Math.ceil(x)` up · `Math.round(x)` nearest (`long`) |
| Remainder that is never negative | `Math.floorMod(a, b)` |
| Integer ceiling division | `(a + b - 1) / b` |
| Safe midpoint | `lo + (hi - lo) / 2` |
| Detect overflow | `Math.addExact` · `Math.multiplyExact` · `Math.toIntExact` |
| Perfect square | `int r = (int) Math.sqrt(n); r * r == n` |
| Random | `Math.random()` for `[0, 1)` · `new Random(seed).nextInt(bound)` |

> [!IMPORTANT]
> **Know the trap next to each helper:** `Math` makes the calculation short, but rounding, negative remainders, `double` precision and `int` overflow each have a classic mistake — and in DSA problems these are exactly the places where solutions fail.
