<a id="readme-top"></a>

# Conditional Statements

> **Conditional statements let a program choose — it runs one block of code or another, depending on whether a condition is true.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Conditional_Statements-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Fundamentals — decision making |
| **Prerequisites** | Variables and data types, operators |
| **Key keywords** | `if` · `else if` · `else` · `switch` · `case` · `break` · `default` · `? :` |
| **Works with** | Java 8 and above |
| **At a glance** | `if (condition) { … } else { … }` · the condition must be a `boolean` · the first true branch wins · a `switch` case needs `break` |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

**Conditional statements** (decision-making statements) control **which code runs**. Each one looks at a **condition** — an expression that is `true` or `false` — and chooses a **branch**: a block of code that runs only when its condition holds.

Java has the **`if`** family (`if`, `if-else`, the `if-else-if` ladder, nested `if`), the **`switch`** statement, and the **ternary operator** `? :`, which picks one of two values.

| Term | Meaning | Example |
|---|---|---|
| **Condition** | A `boolean` expression that decides | `marks >= 40` |
| **Branch** | One path the program can take | the block under `if`, or under `else` |
| **`if`** | Runs a block when the condition is `true` | `if (x > 0) { … }` |
| **`else`** | Runs when the `if` condition is `false` | `else { … }` |
| **`else if`** | Tests a further condition when the earlier ones were `false` | `else if (x < 0) { … }` |
| **`switch`** | Picks a branch by comparing **one value** with fixed cases | `switch (day) { case 1: … }` |
| **`case` · `default`** | One possible value · the fallback for everything else | `case 3:` · `default:` |
| **Fall-through** | Running on into the next case because there is no `break` | `case 2:` without `break` |
| **Nested `if`** | An `if` inside another `if` | `if (age >= 18) { if (hasId) { … } }` |

**Which statement for which job?**

| Job | Statement |
|---|---|
| Do something only when a condition holds | `if` |
| Two alternatives | `if` / `else` |
| Several ranges or conditions — the first match wins | `if` / `else if` / `else` ladder |
| One variable against a few fixed values | `switch` |
| Pick one of two values inside an expression | ternary `? :` |

> [!TIP]
> **Real-life analogy:** a traffic light. Green: go. Otherwise, yellow: slow down. Otherwise, red: stop. You check the signals in order, and the first one that matches decides what you do — exactly like an `if / else if / else` ladder.

## 📌 Key Points

1. **The condition must be a `boolean`** — Java does not accept `0` or `1`; `if (x = 5)` does not compile.
2. **Write the braces** — they are optional for one statement, but without them the next line quietly stays outside the `if`.
3. **The first true branch wins** — in an `if / else if / else` ladder the conditions are tested from the top, the first `true` one runs, and all the rest are skipped.
4. **Order matters** — put the most specific (or highest) condition first, otherwise a general one catches everything.
5. **`else` belongs to the nearest `if`** — braces make the pairing clear.
6. **`switch` works on `int`, `char`, `byte`, `short`, `String` and `enum`** (and the wrapper types) — not on `long`, `float`, `double` or `boolean`.
7. **Every `case` needs a `break`** — otherwise execution falls through into the next cases; `default` handles everything that matched no case.
8. **Case labels are constants** — each one must be a fixed value, and no value may appear twice; a `switch` cannot test ranges.
9. **A `switch` on `null` throws** a `NullPointerException`.

> [!IMPORTANT]
> **In a ladder the first true condition wins — so test the most specific condition first.** If you check `marks >= 40` before `marks >= 90`, a student with `95` gets the lowest grade that passes, because the first test is already `true` and everything below it is skipped.

## ⚙️ How It Works

```mermaid
flowchart TD
    A(["Start"]) --> B{"Condition 1<br/>true?"}
    B -- yes --> C["Block 1"]
    B -- no --> D{"Condition 2<br/>true?"}
    D -- yes --> E["Block 2"]
    D -- no --> F["else block"]
    C --> G(["Continue after the if"])
    E --> G
    F --> G
```

### The ladder — the first true condition wins

```text
int marks = 85;

if (marks >= 90)         85 >= 90 → false → try the next one
else if (marks >= 80)    85 >= 80 → TRUE  → this block runs: grade = "A"
else if (marks >= 70)    skipped — a branch has already run
else                     skipped
```

### `switch` — jump to the matching case

```text
switch (2) { case 1: …  case 2: …  case 3: …  default: … }

Step 1  Java jumps straight to the case that matches 2
Step 2  it runs the statements of that case
Step 3  break → leave the switch
        (without a break it keeps going: into case 3 and default — fall-through)
```

> [!NOTE]
> The conditions are built with the relational and logical operators from operators.md, and the overview of all building blocks is in fundamentals.md. Newer Java versions (14 and later) add an arrow form, `case 1 -> …`, and `switch` expressions; this page uses the classic form that works in every version from Java 8.

## 🔄 Syntax & Variations

### `if`, `if-else` and the ladder

```java
if (condition) {
    // runs when the condition is true
}

if (condition) {
    // runs when it is true
} else {
    // runs when it is false
}

if (condition1) {
    // ...
} else if (condition2) {
    // ...
} else {
    // runs when none of the conditions was true
}
```

### Nested `if`

```java
if (age >= 18) {
    if (hasId) {
        // both conditions are true
    }
}

if (age >= 18 && hasId) {       // the same decision — flatter and easier to read
    // ...
}
```

### `switch`

```java
switch (expression) {
    case value1:
        // statements
        break;
    case value2:
    case value3:                // two cases share one block
        // statements
        break;
    default:
        // statements for everything else
}
```

| Rule | Detail |
|---|---|
| **Allowed types** | `int`, `char`, `byte`, `short`, `String`, `enum` and the wrapper types — not `long`, `float`, `double` or `boolean` |
| **Case labels** | constants only, and each value only once ("duplicate case label" otherwise) |
| **`break`** | leaves the `switch`; without it execution **falls through** into the next case |
| **`default`** | optional, runs when no case matches — usually written last |
| **Sharing a block** | write the cases one after another with no statements between them |
| **`String` cases** | compared with `equals()`, so they are **case-sensitive** |
| **Ranges** | not possible — use an `if / else if` ladder |
| **`null`** | a `switch` on a `null` `String` throws `NullPointerException` |

### The ternary operator

```java
String result = (marks >= 40) ? "Pass" : "Fail";       // condition ? valueIfTrue : valueIfFalse
```

### Common conditions

| Check | Condition |
|---|---|
| A range | `x >= 0 && x <= 100` |
| A multiple of 3 | `n % 3 == 0` |
| Either of two values | `c == 'y' \|\| c == 'Y'` |
| Even or odd | `n % 2 == 0` |
| Text equals a value | `answer.equals("yes")` — never `==` |
| Text equals a value, `null`-safe | `"yes".equals(answer)` |
| A decimal is "equal" | `Math.abs(a - b) < 1e-9` |

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| One yes or no decision | **`if`** | write the braces |
| Two alternatives | **`if / else`** | — |
| Several ranges — grades, tax slabs, age groups | **`if / else if / else`** | put the highest or most specific condition first |
| One variable against a few fixed values — menu choice, day number, command text | **`switch`** | end each case with `break`; no ranges, no `double` |
| One of two values inside an expression | **ternary `? :`** | keep it short — nested ternaries are hard to read |
| Two conditions that must both hold | **`&&` in a single `if`** | flatter than a nested `if`; short-circuit protects the right side |
| Comparing text | **`equals()`** | `==` compares references |

## 🎲 Example

**Problem:** a cinema charges by age — **under 5 free**, **5 to 17 child (50)**, **60 and above senior (40)**, everybody else **adult (100)** — and adds a **20 surcharge on weekends** (day `6` or `7`). What does a `25`-year-old pay on day `6`?

**Dry run — step by step**

| Step | Check | Result |
|---|---|---|
| 1 | `customerAge < 5` | `25 < 5` → `false` |
| 2 | `customerAge <= 17` | `25 <= 17` → `false` |
| 3 | `customerAge >= 60` | `25 >= 60` → `false` |
| 4 | `else` | adult → `price = 100` |
| 5 | `switch (ticketDay)` with `case 6:` and `case 7:` sharing one block | day `6` matches → `surcharge = 20` |
| 6 | `price + surcharge` | `100 + 20` → **`120`** |

✅ An `if / else if` ladder handles the **age ranges**, a `switch` handles the **fixed day values** — each statement used for the job it is best at.

## 💻 Code

> Save it as `ConditionalDemo.java`, then run `javac ConditionalDemo.java` followed by `java ConditionalDemo`.

```java
public class ConditionalDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    // The first true condition wins: test the HIGHEST limit first
    static String grade(int marks) {
        if (marks >= 90) {
            return "A+";
        } else if (marks >= 80) {
            return "A";
        } else if (marks >= 70) {
            return "B";
        } else if (marks >= 40) {
            return "C";
        } else {
            return "Fail";
        }
    }

    // The same ladder in the WRONG order: the lowest limit comes first
    static String wrongGrade(int marks) {
        if (marks >= 40) {
            return "C";
        } else if (marks >= 70) {
            return "B";
        } else if (marks >= 80) {
            return "A";
        } else {
            return "Fail";
        }
    }

    public static void main(String[] args) {

        // ----- if / else if / else -----
        int n = -4;
        String sign;
        if (n > 0) {
            sign = "positive";
        } else if (n < 0) {
            sign = "negative";
        } else {
            sign = "zero";
        }
        show("sign of -4", sign);
        show("7 is even or odd?", (7 % 2 == 0) ? "even" : "odd");

        // ----- The first true condition wins: the order matters -----
        show("grade 95 / 85 / 72", grade(95) + " / " + grade(85) + " / " + grade(72));
        show("grade 45 / 30", grade(45) + " / " + grade(30));
        show("wrong order, marks = 85", wrongGrade(85));         // the first test is already true

        // ----- Nested if versus && -----
        int age = 20;
        boolean hasId = true;
        String entry;
        if (age >= 18) {
            if (hasId) {
                entry = "allowed";
            } else {
                entry = "show an ID";
            }
        } else {
            entry = "too young";
        }
        show("nested if (20, has ID)", entry);
        show("same decision with &&", (age >= 18 && hasId) ? "allowed" : "not allowed");

        // ----- switch: compare one value with fixed cases -----
        int day = 3;
        String dayName;
        switch (day) {
            case 1:  dayName = "Mon";   break;
            case 2:  dayName = "Tue";   break;
            case 3:  dayName = "Wed";   break;
            default: dayName = "Other"; break;
        }
        show("switch (day = 3)", dayName);

        int weekday = 6;
        String kind;
        switch (weekday) {
            case 6:                                     // two cases share one block
            case 7:
                kind = "weekend";
                break;
            default:
                kind = "weekday";
        }
        show("day 6 is a", kind);

        char ch = 'e';
        String letterType;
        switch (ch) {
            case 'a': case 'e': case 'i': case 'o': case 'u':
                letterType = "vowel";
                break;
            default:
                letterType = "consonant";
        }
        show("'e' is a", letterType);

        String command = "stop";                        // switch on a String (Java 7+), case-sensitive
        String action;
        switch (command) {
            case "go":   action = "moving";  break;
            case "stop": action = "stopped"; break;
            default:     action = "unknown";
        }
        show("switch on \"stop\"", action);

        StringBuilder fall = new StringBuilder();
        switch (2) {
            case 1:  fall.append("one ");
            case 2:  fall.append("two ");               // no break: it falls through ...
            case 3:  fall.append("three ");
            default: fall.append("end");
        }
        show("switch without break", fall);

        String nothing = null;
        try {
            switch (nothing) {
                case "a": break;
                default: break;
            }
        } catch (NullPointerException e) {
            show("switch on a null String", "NullPointerException");
        }

        // ----- A cinema ticket: an if-ladder and a switch together -----
        int customerAge = 25;
        int ticketDay = 6;
        int price;
        if (customerAge < 5) {
            price = 0;
        } else if (customerAge <= 17) {
            price = 50;
        } else if (customerAge >= 60) {
            price = 40;
        } else {
            price = 100;
        }
        int surcharge;
        switch (ticketDay) {
            case 6:
            case 7:
                surcharge = 20;
                break;
            default:
                surcharge = 0;
        }
        show("price / surcharge", price + " / " + surcharge);
        show("total to pay", price + surcharge);

        // ----- Trap: a semicolon right after the condition -----
        int count = 0;
        if (n > 0);                                     // the ; is an empty statement: the if ends here
        {
            count++;                                    // a plain block: it ALWAYS runs
        }
        show("count after if (n > 0);", count);
    }
}
```

**Output**

```text
sign of -4                    : negative
7 is even or odd?             : odd
grade 95 / 85 / 72            : A+ / A / B
grade 45 / 30                 : C / Fail
wrong order, marks = 85       : C
nested if (20, has ID)        : allowed
same decision with &&         : allowed
switch (day = 3)              : Wed
day 6 is a                    : weekend
'e' is a                      : vowel
switch on "stop"              : stopped
switch without break          : two three end
switch on a null String       : NullPointerException
price / surcharge             : 100 / 20
total to pay                  : 120
count after if (n > 0);       : 1
```

> [!NOTE]
> Look at three lines: `wrong order, marks = 85` gives `C` instead of `A` because `marks >= 40` was tested first and was already `true`; `switch without break` printed `two three end` — it fell through; and `count after if (n > 0);` is `1` although `n` is negative, because the semicolon ended the `if` and the block below always runs.

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | `if (x = 5)` | `=` assigns — with an `int` it does not compile ("int cannot be converted to boolean"); with a `boolean` it compiles and is always `true` | `if (x == 5)` |
| 2 | `if (x > 0);` | the `;` is an empty statement, so the block below the `if` runs every time | remove the semicolon and always write the braces |
| 3 | no `break` at the end of a `case` | execution falls through into the next cases | end every case with `break` — unless you want the fall-through |
| 4 | a ladder in the wrong order (`>= 40` before `>= 90`) | the first true condition wins, so the general test hides the specific ones | test the highest or most specific condition first |
| 5 | `if (answer == "yes")`, or `s.equals("yes")` when `s` can be `null` | `==` compares references, and `equals()` on `null` throws | `"yes".equals(answer)` |
| 6 | `switch` on a `double` or a `long`, or `case 1..5:` | not allowed — a `switch` needs `int`-like types, `String` or `enum`, and fixed values | use an `if / else if` ladder for ranges and decimals |

## 🎤 Interview Questions

<details>
<summary><b>1. What are the conditional statements in Java?</b></summary>

`if`, `if-else`, the `if-else-if` ladder and nested `if` for conditions and ranges; `switch` for comparing one value with fixed cases; and the ternary operator `? :` for choosing between two values inside an expression. All of them decide which code runs, based on a `boolean` condition or a matching value.

</details>

<details>
<summary><b>2. When do you use <code>if-else-if</code> and when <code>switch</code>?</b></summary>

Use an **`if-else-if` ladder** for ranges and complex conditions (`marks >= 80`, `age < 18 && !hasId`). Use **`switch`** when one variable is compared with several fixed values — a menu choice, a day number, a command. A `switch` cannot test ranges, but it reads more clearly when there are many fixed alternatives.

</details>

<details>
<summary><b>3. Which data types can a <code>switch</code> use?</b></summary>

`byte`, `short`, `int`, `char` (and their wrapper classes), `String` (since Java 7) and `enum`. It cannot use `long`, `float`, `double` or `boolean`. Each case label must be a constant, and no label may appear twice.

</details>

<details>
<summary><b>4. What is fall-through, and is <code>break</code> mandatory?</b></summary>

Without a `break`, a matching `case` runs its statements and then **falls through** into the next cases (and `default`) until a `break` or the end of the `switch`. `break` is not mandatory — sometimes you want the fall-through, for example to let several cases share one block — but forgetting it by mistake is a classic bug. `default` is optional too.

</details>

<details>
<summary><b>5. Can the condition of an <code>if</code> be an integer?</b></summary>

No. The condition must be a `boolean`. `if (x)` with an `int` does not compile, and neither does `if (x = 5)` — it is an assignment that gives an `int`. (With a `boolean` variable, `if (done = true)` compiles but always runs, so always write `==` for comparisons.)

</details>

<details>
<summary><b>6. What is the dangling-else problem?</b></summary>

An `else` always belongs to the **nearest** `if` that has no `else` yet. Without braces, `if (a) if (b) x(); else y();` attaches the `else` to `if (b)`, not to `if (a)` as the indentation may suggest. Writing the braces removes any doubt.

</details>

<details>
<summary><b>7. What is the difference between <code>if-else</code> and the ternary operator?</b></summary>

`if-else` is a **statement** that runs blocks of code. The ternary operator `condition ? a : b` is an **expression** that **gives a value**, so it can be assigned or passed straight away: `String r = (marks >= 40) ? "Pass" : "Fail";`. Use it for simple choices between two values, and `if-else` when the branches need several statements.

</details>

## 🏁 Summary

- **Conditional statements** choose which code runs, based on a `boolean` condition: `if`, `if-else`, the `if-else-if` ladder, `switch` and the ternary `? :`.
- In a **ladder the first true condition wins** — test the most specific condition first; always write the braces.
- A **`switch`** compares one value (`int`-like, `String`, `enum`) with fixed cases; end each case with **`break`**, or it **falls through**.
- A semicolon after the condition (`if (x > 0);`), `=` instead of `==`, and `==` on text are the classic bugs.
- Use **`if / else if`** for ranges, **`switch`** for fixed values, **`? :`** for a quick choice between two values.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| One decision | `if (condition) { … }` |
| Two paths | `if (…) { … } else { … }` |
| Several ranges | `if / else if / else` — the first true condition wins |
| Fixed values | `switch (x) { case 1: … break; default: … }` |
| Shared block | `case 6: case 7: … break;` |
| `switch` types | `int` `char` `byte` `short` `String` `enum` — not `long` `double` `boolean` |
| One of two values | `condition ? a : b` |
| Compare text | `"yes".equals(answer)` — never `==` |
| Classic bugs | `if (x = 5)` · `if (x > 0);` · missing `break` · wrong ladder order |

> [!IMPORTANT]
> **Decide in the right order, and close every branch:** put the most specific condition first, write the braces, end each `case` with `break` — and let `if` handle ranges and `switch` handle fixed values.
