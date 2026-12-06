<a id="readme-top"></a>

# Input and Output

> **Input and output are how a program talks to the outside world — `System.out` prints results, and `Scanner` or `BufferedReader` read what the user types.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Input_and_Output-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Fundamentals — talking to the user |
| **Prerequisites** | Variables and data types, methods |
| **Key keywords** | `System.out.println` · `printf` · `Scanner` · `BufferedReader` · `nextInt` · `nextLine` |
| **Works with** | Java 8 and above |
| **At a glance** | `System.in` is the keyboard · `System.out` is the screen · `Scanner` is easy, `BufferedReader` is fast |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

**Output** means sending data **from** the program to the outside — normally to the screen (the console) with `System.out`: `print`, `println` and `printf`. **Input** means getting data **into** the program — normally from the keyboard through `System.in`, wrapped in a `Scanner` (convenient) or a `BufferedReader` (fast).

Java gives every program three **standard streams**: `System.in` for input, `System.out` for output and `System.err` for error messages.

| Term | Meaning | Example |
|---|---|---|
| **Stream** | A flow of data into or out of the program | `System.in`, `System.out` |
| **Standard input** | The keyboard | `new Scanner(System.in)` |
| **Standard output** | The screen | `System.out.println("Hi")` |
| **Standard error** | A separate stream for error messages | `System.err.println("Error")` |
| **Token** | A word or a number, separated from the next one by white space | the input `12 abc` has the tokens `12` and `abc` |
| **Delimiter** | The white space between tokens — a space, a tab or a new line | the space in `12 abc` |
| **Format specifier** | A placeholder in `printf` that says how to show a value | `%d`, `%s`, `%.2f` |
| **Buffer** | A block of memory that holds data read ahead, for speed | used by `BufferedReader` |
| **End of input** | There is nothing more to read | `hasNext()` is `false`, `readLine()` is `null` |

**Two ways to read input**

| Tool | Style | Best for |
|---|---|---|
| **`Scanner`** | easy — reads numbers and words directly (`nextInt()`) | learning, small inputs, interactive programs |
| **`BufferedReader`** | fast — reads whole lines (`readLine()`), and you parse them | large inputs, coding contests |

> [!TIP]
> **Real-life analogy:** a conversation. `System.out` is the program **speaking** — it tells you the result. `System.in` is the program **listening** — it waits for you to type an answer. `Scanner` is a careful listener who understands numbers and words as you say them; `BufferedReader` is a fast note-taker who writes down a whole line and leaves the understanding to you.

## 📌 Key Points

1. **`println` prints and moves to the next line, `print` stays on the line** — `printf` prints a formatted text (use `%n` for the new line).
2. **One `Scanner` for the keyboard** — `Scanner sc = new Scanner(System.in);` with `import java.util.Scanner;`.
3. **Tokens versus lines** — `nextInt()`, `nextDouble()` and `next()` read one token; `nextLine()` reads the rest of the current line, spaces included.
4. **The newline trap** — `nextInt()` leaves the new line behind, so a `nextLine()` straight after it returns an **empty** string; call `nextLine()` once to consume it.
5. **Check before you read** — a wrong type throws `InputMismatchException`, and reading past the end throws `NoSuchElementException`; `hasNextInt()` and `hasNext()` tell you in advance.
6. **`BufferedReader` is much faster** — `readLine()` returns `null` at the end of the input, you parse the text yourself, and `readLine()` throws a checked `IOException`.
7. **`printf` specifiers must match the value** — `%d` for whole numbers, `%f` for decimals, `%s` for text; a mismatch throws an exception.
8. **Large outputs** — many separate `println` calls are slow; build the text in a `StringBuilder` and print it once.

> [!IMPORTANT]
> **`nextInt()` leaves the new line behind.** After `int n = sc.nextInt();` the Enter key you pressed is still waiting in the input, so the next `sc.nextLine()` returns `""` and seems to be "skipped". Read and ignore it with one extra `sc.nextLine();` — or always read whole lines with `nextLine()` and convert them yourself.

## ⚙️ How It Works

```mermaid
flowchart LR
    K["Keyboard"] --> IN["System.in<br/>(a stream of bytes)"]
    IN --> SC["Scanner or BufferedReader<br/>(cuts it into tokens or lines)"]
    SC --> V["Your variables"]
    V --> P["Your program"]
    P --> OUT["System.out"]
    OUT --> S["Screen"]
```

### Reading tokens and lines

```text
Typed:   3⏎ 85 90 78⏎ Asha Rao⏎

sc.nextInt()     → 3                 token 1
sc.nextInt()     → 85                the tokens are separated by white space
sc.nextInt()     → 90
sc.nextInt()     → 78                the ⏎ after 78 is still in the input
sc.nextLine()    → ""                the rest of that line is empty — this consumes the ⏎
sc.nextLine()    → "Asha Rao"       a whole line, spaces included
```

### The newline trap

```text
Typed:   42⏎ Asha⏎

int n = sc.nextInt();         Step 1  reads the token 42 — the ⏎ after it stays in the input
String a = sc.nextLine();     Step 2  reads up to the next ⏎ → "" (an empty line!)
String b = sc.nextLine();     Step 3  now it reads "Asha"
```

> [!NOTE]
> The conversions that follow reading — `Integer.parseInt` for `BufferedReader` lines — are covered in type-casting.md, and the methods used for text in string-methods.md. For speed, `BufferedReader` together with a `StringBuilder` for the output is the usual choice when a program has to handle a very large amount of data.

## 🔄 Syntax & Variations

### Output

| Method | Example | What it does |
|---|---|---|
| **`println(x)`** | `System.out.println("Hi");` | prints `x` and moves to a new line |
| **`print(x)`** | `System.out.print("Hi ");` | prints `x` and stays on the same line |
| **`println()`** | `System.out.println();` | prints an empty line |
| **`printf(format, args…)`** | `System.out.printf("%s is %d%n", "Asha", 23);` | prints a formatted text — no new line unless you write `%n` |
| **`String.format(format, args…)`** | `String.format("%.2f", 3.14159)` | returns the formatted text as a `String` |
| **`System.err.println(x)`** | `System.err.println("Error");` | prints to the error stream |

**Escape sequences** inside a text:

| Write | Result |
|---|---|
| `\n` | a new line |
| `\t` | a tab |
| `\"` | a double quote |
| `\\` | a backslash |

### `printf` format specifiers

| Specifier | Meaning | Example | Output |
|---|---|---|---|
| `%d` | a whole number | `"%d"` with `42` | `42` |
| `%5d` | width 5, right-aligned | `"[%5d]"` with `42` | `[   42]` |
| `%-5d` | width 5, left-aligned | `"[%-5d]"` with `42` | `[42   ]` |
| `%05d` | padded with zeros | `"%05d"` with `42` | `00042` |
| `%,d` | with thousands separators | `"%,d"` with `1234567` | `1,234,567` |
| `%f` | a decimal number, 6 digits after the point | `"%f"` with `3.14159265` | `3.141593` |
| `%.2f` | 2 digits after the point | `"%.2f"` with `3.14159265` | `3.14` |
| `%10.2f` | width 10, 2 digits after the point | `"[%10.2f]"` | `[      3.14]` |
| `%s` | a `String` (or any object) | `"%s"` with `"text"` | `text` |
| `%c` | one character | `"%c"` with `'x'` | `x` |
| `%b` | a `boolean` | `"%b"` with `true` | `true` |
| `%n` | a new line (the same on every system) | `"%n"` | a line break |
| `%%` | a percent sign | `"100%%"` | `100%` |

The decimal point and the thousands separator come from the computer's **locale** — in Germany `%.2f` prints `3,14`. Pass `Locale.US` as the first argument (`String.format(Locale.US, …)`) when the output must look the same everywhere.

### Reading with `Scanner`

```java
import java.util.Scanner;

Scanner sc = new Scanner(System.in);         // the keyboard
int n = sc.nextInt();                        // one whole number
String word = sc.next();                     // one word
sc.nextLine();                               // consume the rest of the line after a number
String line = sc.nextLine();                 // a whole line
```

| Method | Reads |
|---|---|
| **`nextInt()`** · `nextLong()` · `nextDouble()` · `nextBoolean()` | the next token as that type |
| **`next()`** | the next token (a word) as a `String` |
| **`nextLine()`** | the rest of the current line |
| **`hasNext()`** · `hasNextInt()` · `hasNextLine()` | whether more input is available — and of the right type |

A `Scanner` can read from other sources too: `new Scanner("3 4 5")` reads from a `String`, and `new Scanner(new File("data.txt"))` from a file.

### Reading with `BufferedReader` — the fast way

```java
import java.io.*;
import java.util.StringTokenizer;

BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
int n = Integer.parseInt(br.readLine().trim());              // one number on a line
StringTokenizer st = new StringTokenizer(br.readLine());     // several numbers on a line
int a = Integer.parseInt(st.nextToken());
```

| Feature | `Scanner` | `BufferedReader` |
|---|---|---|
| **Speed** | slower | much faster for large inputs |
| **Reads** | numbers and words directly | whole lines — you parse them |
| **At the end of the input** | `hasNext()` is `false` | `readLine()` returns `null` |
| **Exceptions** | unchecked (`InputMismatchException`) | `readLine()` throws a checked `IOException` — declare `throws IOException` |
| **Use for** | learning, small inputs | big inputs, contests |

### Typical input patterns

| Input looks like | Code |
|---|---|
| one number | `int n = sc.nextInt();` |
| `n`, then `n` numbers | `int[] a = new int[n]; for (int i = 0; i < n; i++) { a[i] = sc.nextInt(); }` |
| a line of text with spaces | `String line = sc.nextLine();` |
| a number, then a line of text | `int n = sc.nextInt(); sc.nextLine(); String s = sc.nextLine();` |
| numbers until the end | `while (sc.hasNextInt()) { … sc.nextInt() … }` |
| a table of numbers | two nested loops that call `sc.nextInt()` |
| a command-line argument | `args[0]` — as in `java Hello Asha` |

### Fast output

```java
StringBuilder out = new StringBuilder();
for (int i = 1; i <= 5; i++) {
    out.append(i * i).append(' ');
}
System.out.println(out);         // one print instead of five
```

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| Show a result | **`println`** | — |
| Show numbers in a tidy table or with fixed decimals | **`printf`** · `String.format` | the specifier must match the type; the locale decides the decimal sign |
| Read a few values interactively | **`Scanner`** | the newline trap after `nextInt()` |
| Read a line with spaces | **`nextLine()`** | `next()` reads only one word |
| Read many numbers — a large file or a contest | **`BufferedReader`** with `StringTokenizer` | declare `throws IOException`, and parse the text yourself |
| Print many lines | **`StringBuilder`** and one `print`, or a `PrintWriter` | many separate `println` calls are slow |
| Read until the input ends | **`hasNext…()` loop** or `readLine() != null` | do not read past the end |
| Show an error message | **`System.err.println`** | it is a separate stream from the normal output |

## 🎲 Example

**Problem:** read the number of students `n`, then their `n` marks, and print the **total** and the **average with 2 decimals**.

| Input | Output |
|---|---|
| `3` and then `85 90 78` | Total = `253` · Average = `84.33` |

**Dry run — step by step**

| Step | Code | Value |
|---|---|---|
| 1 | `int n = sc.nextInt();` | reads the token `3` → `n = 3` |
| 2 | `total += sc.nextInt();` — three times | `85`, then `175`, then `253` |
| 3 | `(double) total / n` | `253.0 / 3` → `84.333…` — cast first, so the decimals stay |
| 4 | `fmt("%.2f", …)` | `"84.33"` |
| 5 | print the two results | `253` and `84.33` |

✅ Whole numbers read with `nextInt()`, one loop to add them up, and `%.2f` to print two decimals — the pattern behind most practice problems.

## 💻 Code

> Save it as `InputOutputDemo.java`, then run `javac InputOutputDemo.java` followed by `java InputOutputDemo`.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.StringReader;
import java.util.InputMismatchException;
import java.util.Locale;
import java.util.NoSuchElementException;
import java.util.Scanner;
import java.util.StringTokenizer;

public class InputOutputDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    // Formats with Locale.US, so the output is the same on every computer
    static String fmt(String format, Object... args) {
        return String.format(Locale.US, format, args);
    }

    public static void main(String[] args) throws IOException {

        // ----- Output: print, println, printf -----
        System.out.print("print stays on the line; ");
        System.out.println("println ends it");
        System.out.println("tab:\tquote: \" backslash: \\");
        System.out.printf("%s is %d years old%n", "Asha", 23);

        // ----- printf format specifiers -----
        show("%d [%5d] [%-5d] %05d", fmt("%d [%5d] [%-5d] %05d", 42, 42, 42, 42));
        show("%,d", fmt("%,d", 1234567));
        show("%f / %.2f / [%10.2f]", fmt("%f / %.2f / [%10.2f]", 3.14159265, 3.14159265, 3.14159265));
        show("%s %c %b %%", fmt("%s / %c / %b / 100%%", "text", 'x', true));

        // ----- Scanner: tokens and lines -----
        // Here the Scanner reads from a String, so the demo gives the same result every time.
        // With the keyboard it is:  Scanner sc = new Scanner(System.in);
        Scanner sc = new Scanner("3\n85 90 78\nAsha Rao\n");
        int n = sc.nextInt();                           // the token 3
        int total = 0;
        for (int i = 0; i < n; i++) {
            total += sc.nextInt();                      // the tokens 85, 90, 78
        }
        show("n / total / average", n + " / " + total + " / " + fmt("%.2f", (double) total / n));
        sc.nextLine();                                  // consume the newline that nextInt() left behind
        show("nextLine() (a whole line)", sc.nextLine());

        // ----- The newline trap -----
        Scanner trap = new Scanner("42\nAsha\n");
        trap.nextInt();                                 // reads 42, but the newline after it stays
        String leftover = trap.nextLine();              // NOT "Asha": the rest of the first line is empty
        String realLine = trap.nextLine();
        show("nextLine() after nextInt()", "[" + leftover + "]");
        show("the next nextLine()", realLine);

        // ----- Reading until the end of the input -----
        Scanner numbers = new Scanner("4 8 15 16 23 42");
        int count = 0;
        int sum = 0;
        while (numbers.hasNextInt()) {
            sum += numbers.nextInt();
            count++;
        }
        show("hasNextInt loop: count / sum", count + " / " + sum);

        // ----- Wrong input -----
        try {
            new Scanner("abc").nextInt();
        } catch (InputMismatchException e) {
            show("nextInt() on \"abc\"", "InputMismatchException");
        }
        try {
            new Scanner("").nextInt();
        } catch (NoSuchElementException e) {
            show("nextInt() on empty input", "NoSuchElementException");
        }

        // ----- BufferedReader: fast, reads whole lines, you parse them -----
        // With the keyboard: new BufferedReader(new InputStreamReader(System.in))
        BufferedReader br = new BufferedReader(new StringReader("3\n85 90 78\n"));
        int m = Integer.parseInt(br.readLine().trim());             // one number on a line
        StringTokenizer st = new StringTokenizer(br.readLine());    // several numbers on a line
        int brTotal = 0;
        for (int i = 0; i < m; i++) {
            brTotal += Integer.parseInt(st.nextToken());
        }
        show("BufferedReader total", brTotal);
        show("readLine() at the end", br.readLine());                // null: no more input

        // ----- Fast output: build the text, print it once -----
        StringBuilder out = new StringBuilder();
        for (int i = 1; i <= 5; i++) {
            out.append(i * i).append(i < 5 ? " " : "\n");
        }
        System.out.print(out);

        // ----- Wrong format specifiers -----
        try {
            String.format("%d", 3.5);                   // %d needs a whole number
        } catch (java.util.IllegalFormatConversionException e) {
            show("format(\"%d\", 3.5)", "IllegalFormatConversionException");
        }
        try {
            String.format("%d %d", 1);                  // two specifiers, one argument
        } catch (java.util.MissingFormatArgumentException e) {
            show("format(\"%d %d\", 1)", "MissingFormatArgumentException");
        }
    }
}
```

**Output**

```text
print stays on the line; println ends it
tab:	quote: " backslash: \
Asha is 23 years old
%d [%5d] [%-5d] %05d          : 42 [   42] [42   ] 00042
%,d                           : 1,234,567
%f / %.2f / [%10.2f]          : 3.141593 / 3.14 / [      3.14]
%s %c %b %%                   : text / x / true / 100%
n / total / average           : 3 / 253 / 84.33
nextLine() (a whole line)     : Asha Rao
nextLine() after nextInt()    : []
the next nextLine()           : Asha
hasNextInt loop: count / sum  : 6 / 108
nextInt() on "abc"            : InputMismatchException
nextInt() on empty input      : NoSuchElementException
BufferedReader total          : 253
readLine() at the end         : null
1 4 9 16 25
format("%d", 3.5)             : IllegalFormatConversionException
format("%d %d", 1)            : MissingFormatArgumentException
```

> [!NOTE]
> The demo reads from a `String` (`new Scanner("3\n85 90 78\n…")`) so that it gives the same output on every computer — with the keyboard you only replace that with `new Scanner(System.in)`. Look at `nextLine() after nextInt()`: it printed `[]`, an empty line, and only the **next** `nextLine()` returned `Asha` — the newline trap. And `readLine() at the end` is `null`, which is how `BufferedReader` says "no more input".

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | `nextLine()` right after `nextInt()` | it returns an empty line — the new line after the number was left in the input | call `sc.nextLine();` once to consume it, or read whole lines and convert them |
| 2 | creating a new `Scanner(System.in)` in several places, or closing it too early | a second `Scanner` can swallow input that the first one had already read ahead, and closing a `Scanner` closes `System.in` for good | one `Scanner` for the whole program |
| 3 | `sc.next()` for a name with spaces | `next()` reads only one word | `sc.nextLine()` |
| 4 | not expecting bad input | a wrong type throws `InputMismatchException`, and reading past the end throws `NoSuchElementException` | check with `hasNextInt()` / `hasNext()` before reading |
| 5 | a wrong `printf` specifier — `%d` for a decimal, or too few arguments | `IllegalFormatConversionException` · `MissingFormatArgumentException` | `%d` for whole numbers, `%f` for decimals, `%s` for text — and one argument per specifier |
| 6 | `Scanner` and many `println` calls for a very large input and output | both are slow and the program can run out of time | `BufferedReader` for the input, a `StringBuilder` or `PrintWriter` for the output |

## 🎤 Interview Questions

<details>
<summary><b>1. What are <code>System.in</code>, <code>System.out</code> and <code>System.err</code>?</b></summary>

They are the three **standard streams** of every Java program. `System.in` is the standard **input** (the keyboard), `System.out` is the standard **output** (the screen) and `System.err` is the standard **error** output. `System.err` is separate from `System.out`, so error messages can be shown or saved apart from the normal output.

</details>

<details>
<summary><b>2. What is the difference between <code>Scanner</code> and <code>BufferedReader</code>?</b></summary>

`Scanner` is easy: it splits the input into tokens and offers `nextInt()`, `nextDouble()`, `next()` and `nextLine()`. `BufferedReader` is **faster**, because it reads large blocks into a buffer and does no parsing: you get whole lines with `readLine()` (which returns `null` at the end and throws a checked `IOException`) and convert them yourself with `Integer.parseInt` or `StringTokenizer`. Use `Scanner` for learning and small inputs, `BufferedReader` for big inputs.

</details>

<details>
<summary><b>3. What is the difference between <code>next()</code> and <code>nextLine()</code>? Why does <code>nextLine()</code> seem to be skipped after <code>nextInt()</code>?</b></summary>

`next()` (like `nextInt()`) reads one **token** — up to the next white space — while `nextLine()` reads the **rest of the current line**. After `nextInt()` the Enter key that ended the line is still in the input, so the next `nextLine()` reads that leftover — an empty string — instead of the new line you wanted. Call `nextLine()` once to consume it.

</details>

<details>
<summary><b>4. What is the difference between <code>print</code>, <code>println</code> and <code>printf</code>?</b></summary>

`print` writes the value and stays on the same line; `println` writes it and moves to the next line; `printf` writes a **formatted** text using specifiers such as `%d`, `%s` and `%.2f`, and moves to the next line only if you write `%n`. `String.format` does the same formatting but returns a `String` instead of printing.

</details>

<details>
<summary><b>5. Which exceptions can input operations throw?</b></summary>

`Scanner` throws the unchecked `InputMismatchException` (the token is not of the requested type) and `NoSuchElementException` (no more input). `BufferedReader.readLine()` throws the **checked** `IOException`, which you must catch or declare with `throws IOException`. Converting text with `Integer.parseInt` can throw `NumberFormatException`.

</details>

<details>
<summary><b>6. How do you read an unknown amount of input?</b></summary>

With a `Scanner`, loop while `hasNext()` (or `hasNextInt()`, `hasNextLine()`) is `true`. With a `BufferedReader`, loop while `readLine()` does not return `null`. Both signal the end of the input — when the user ends it from the keyboard (Ctrl+D on Linux and macOS, Ctrl+Z on Windows) or when the file is finished.

</details>

## 🏁 Summary

- **Output** goes through `System.out` — `println` (with a new line), `print`, and `printf` with specifiers such as `%d`, `%s` and `%.2f`; **input** comes from `System.in`.
- **`Scanner`** is easy: `nextInt()` reads a token, `nextLine()` a whole line; **`BufferedReader`** is faster: `readLine()` returns lines and `null` at the end, and you parse them yourself.
- **The newline trap:** `nextInt()` leaves the new line behind — consume it with one extra `nextLine()`.
- **Bad input** throws `InputMismatchException` or `NoSuchElementException`; check with `hasNextInt()` first. `readLine()` throws a checked `IOException`.
- The **decimal sign** in `printf` follows the locale — pass `Locale.US` for the same output everywhere.
- For **large amounts of data** use `BufferedReader` for the input and a `StringBuilder` for the output.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Print | `System.out.println(x)` · `print(x)` · `printf("%s is %d%n", s, n)` |
| Format | `%d` whole · `%.2f` decimal · `%s` text · `%c` char · `%b` boolean · `%n` new line |
| Create a `Scanner` | `Scanner sc = new Scanner(System.in);` — one for the whole program |
| Read a token | `sc.nextInt()` · `nextDouble()` · `next()` |
| Read a line | `sc.nextLine()` — after `nextInt()` call it once more first |
| Read until the end | `while (sc.hasNextInt()) { … }` |
| Fast input | `BufferedReader br = new BufferedReader(new InputStreamReader(System.in));` · `br.readLine()` |
| Parse a line | `Integer.parseInt(line.trim())` · `new StringTokenizer(line)` |
| Fast output | build a `StringBuilder`, then `System.out.print(sb)` |

> [!IMPORTANT]
> **Read the way the data looks, and match the format to the value:** tokens with `nextInt()`, whole lines with `nextLine()`, big inputs with `BufferedReader` — and remember that the Enter key after a number is still waiting in the input.
