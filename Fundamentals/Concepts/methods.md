<a id="readme-top"></a>

# Methods

> **A method is a named block of code that you write once and run whenever you need it — it takes inputs (parameters), does a job and can give back a result.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Methods-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Fundamentals — reusing code |
| **Prerequisites** | Variables and data types, operators, conditional statements |
| **Key keywords** | `static` · `void` · `return` · parameters · overloading · varargs |
| **Works with** | Java 8 and above |
| **At a glance** | `returnType name(parameters) { body }` · Java passes everything **by value** · name + parameter types = the signature |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

A **method** (also called a function) is a **named block of code** that performs one task. You **define** it once and **call** it as often as you like. It can take **parameters** — the inputs — and it can **return** a value — the output — or return nothing (`void`).

Methods remove repetition, split a big problem into small, named steps that are easy to read and test, and they are the basis of **recursion**, where a method calls itself.

| Term | Meaning | Example with `static int add(int a, int b) { return a + b; }` |
|---|---|---|
| **Method** | A named block of reusable code | `add` |
| **Parameter** | A variable in the definition that receives a value | `int a`, `int b` |
| **Argument** | The actual value you pass in a call | `add(3, 4)` → `3` and `4` |
| **Return type** | The type of the value given back (`void` = nothing) | `int` |
| **`return`** | Sends a value back and ends the method | `return a + b;` |
| **Call** | Running the method | `int s = add(3, 4);` |
| **Signature** | The name plus the parameter types — not the return type | `add(int, int)` |
| **Overloading** | Several methods with the same name and different parameters | `max(int, int)` and `max(double, double)` |
| **Stack frame** | The memory block for one call: its parameters and local variables | created at the call, removed at the return |

**The parts of a method**

```java
public static int add(int a, int b) {       // header: modifiers  return type  name  (parameters)
    return a + b;                           // body: the code that runs
}
```

| Part | Meaning | In the example |
|---|---|---|
| **Access modifier** | who may call the method | `public` |
| **`static`** | belongs to the class — it can be called without creating an object | `static` |
| **Return type** | what the method gives back | `int` |
| **Name** | a verb in `camelCase` | `add` |
| **Parameters** | the inputs, each with a type | `(int a, int b)` |
| **Body** | the statements between `{` and `}` | `return a + b;` |

> [!TIP]
> **Real-life analogy:** a coffee machine. You press a button (the **call**), put in coins (the **arguments**), the machine does its work (the **body**) and hands you a cup (the **return value**). You do not need to know how it works inside — and you can use it as many times as you like.

## 📌 Key Points

1. **Define once, call many times** — `returnType name(parameters) { body }`, and then `name(arguments)`.
2. **`static` methods belong to the class** — `main` can call other `static` methods directly; a non-`static` method needs an object (see class-and-object.md).
3. **Return on every path** — a method with a return type must return a value of that type however the code runs; a `void` method returns nothing (it may use a bare `return;` to stop early).
4. **Java always passes by value** — a parameter receives a **copy** of the argument; for an array or an object the copy is the **reference**, so the method can change the contents but cannot re-point the caller's variable.
5. **Overloading** — the same name with a different parameter list; the return type alone does not make an overload.
6. **Parameters and local variables live only during the call** — they exist in the method's stack frame and vanish when the method returns.
7. **Varargs** — `int... nums` accepts any number of arguments; inside the method it is an array.
8. **One task per method** — a clear name and a short body make a method easy to read, reuse and test.

> [!IMPORTANT]
> **Java passes everything by value.** A method receives a **copy** of each argument: it can never change the caller's `int` variable — and `swap(a, b)` on two `int`s therefore does not swap anything. With an array or an object, the copy is the **address**, so the method **can** change the contents — but assigning a new array to the parameter changes only the method's own copy.

## ⚙️ How It Works

### What happens when you call a method

```text
int s = add(3, 4);

Step 1  call           the arguments 3 and 4 are evaluated
Step 2  new frame      Java creates a stack frame for add:  a = 3,  b = 4   (COPIES of the arguments)
Step 3  run            the body runs: a + b = 7
Step 4  return         7 is sent back, the frame is removed — a and b vanish
Step 5  assign         s = 7
```

### The call stack

Every call puts a new frame on top of the stack; a return removes it. While `sum` runs, the frames of the methods that called it are waiting below:

```text
  Call stack while sum() is running                (top = the method running now)
  ┌───────────────────────┐
  │ sum      (a=3, b=4)   │  ← running now
  ├───────────────────────┤
  │ average  (x=3, y=4)   │  ← waiting for sum to return
  ├───────────────────────┤
  │ main     (args)       │  ← waiting for average to return
  └───────────────────────┘
```

### Pass by value — a primitive and an array

```text
static void change(int n, int[] arr) { n = 99; arr[0] = 99; }

int a = 1;  int[] x = {1, 2};  change(a, x);

Step 1  n gets a COPY of 1        n = 99 changes only the copy        → a is still 1
Step 2  arr gets a COPY of the ADDRESS of the array   → both names reach the same array
        arr[0] = 99 changes that array                                → x[0] is 99 too
Step 3  arr = new int[]{7, 7, 7}  would re-point only the copy        → x is unaffected
```

```mermaid
flowchart LR
    subgraph STACK["Stack"]
        X["main: x<br/>(reference)"]
        ARR["change: arr<br/>(copy of the reference)"]
    end
    subgraph HEAP["Heap"]
        A["int[2] array<br/>99 | 2"]
    end
    X --> A
    ARR --> A
```

> [!NOTE]
> How the stack and the heap store variables is shown in fundamentals.md and variables-and-data-types.md. Overloading is explained further in polymorphism.md, and a method that calls itself has its own folder later on (recursion).

## 🔄 Syntax & Variations

### Defining and calling

```java
static int add(int a, int b) {      // definition: takes two ints, returns an int
    return a + b;
}

int s = add(3, 4);                  // call: 3 and 4 are the arguments
```

### Kinds of methods

| Kind | Example | Note |
|---|---|---|
| **Returns a value** | `static int square(int n) { return n * n; }` | the call is used as a value: `int s = square(5);` |
| **Returns nothing** | `static void greet(String name) { … }` | `void` — the method only does something |
| **No parameters** | `static void printLine() { … }` | called as `printLine();` |
| **Several parameters** | `static double area(double w, double h)` | the order and the types of the arguments must match |
| **Answers a yes / no question** | `static boolean isEven(int n)` | named `is…` or `has…` |
| **Returns an array** | `static int[] range(int n)` | a method returns **one** value — use an array to hand back several |
| **Takes an array** | `static int largest(int[] arr)` | the method sees the same array as the caller |
| **Varargs** | `static int sum(int... nums)` | `sum(1, 2, 3)` — must be the last parameter |

### Rules

| Rule | Detail |
|---|---|
| **Return type** | always written — use `void` when nothing is returned |
| **`return`** | must give a value of the return type on **every** path; code after it is unreachable |
| **Parameters** | each one needs a type, separated by commas — the arguments must match in number, type and order |
| **Name** | a verb in `camelCase`: `calculateTotal`, `isPrime` |
| **Where** | inside a class, never inside another method |
| **Entry point** | `public static void main(String[] args)` |

### Overloading

```java
static int max(int a, int b)            { return (a > b) ? a : b; }
static double max(double a, double b)   { return (a > b) ? a : b; }
static int max(int a, int b, int c)     { return max(max(a, b), c); }
```

| Rule | Detail |
|---|---|
| **Must differ in** | the number, the types or the order of the parameters |
| **Return type alone** | not enough — two methods that differ only in return type do not compile |
| **Chosen by** | the compiler, from the arguments of the call |

### `static` and non-`static`

| | `static` method | Instance (non-`static`) method |
|---|---|---|
| **Belongs to** | the class | an object |
| **Called as** | `square(5)` or `MathHelper.square(5)` | `obj.method()` |
| **From `main`** | can be called directly | needs an object first — otherwise "non-static method cannot be referenced from a static context" |

### Using the result

| Way | Example |
|---|---|
| Store it | `int s = add(3, 4);` |
| Use it in an expression | `int total = add(1, 2) * 10;` |
| Pass it to another method | `add(add(1, 2), 3)` |
| Ignore it | `add(3, 4);` — allowed, but pointless for a method whose only job is the result |

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| The same steps in several places | **a method** | name it after the task |
| Break a big problem into small steps | **short methods, one task each** | a method that does too much is hard to test |
| Calculate a value | **a method that `return`s it** | return the value — let the caller decide whether to print it |
| Check a condition | **a `boolean` method** `isEven`, `isPrime` | the name should read like a question |
| Do an action with no result — print, fill, sort an array | **a `void` method** | it can still change an array or an object you pass in |
| The same task for different types | **overloading** | the arguments must make the choice clear |
| A variable number of arguments | **varargs** | it must be the last parameter |
| Change a value in the caller | **return the new value and assign it** | a method cannot change the caller's `int` |
| Hand back several values | **an array, an object, or several methods** | a method returns only one value |

## 🎲 Example

**Problem:** write three small methods that are used again and again in DSA problems — `isPrime(n)`, `max(arr)` and `swap(arr, i, j)` — and call them from `main`.

**Dry run — step by step**

| Call | What happens | Result |
|---|---|---|
| `isPrime(7)` | `i = 2`: `7 % 2` is `1`; `i = 3`: `3 * 3 = 9 > 7`, the loop stops | `true` |
| `isPrime(9)` | `i = 2`: `9 % 2` is `1`; `i = 3`: `9 % 3` is `0` → `return false` at once | `false` |
| `largest({4, 9, 2})` | start with `4`; `9 > 4` → best is `9`; `2 > 9`? no | `9` |
| `swap(arr, 0, 2)` on `{4, 9, 2}` | `temp = 4`; `arr[0] = 2`; `arr[2] = 4` | `arr` is `{2, 9, 4}` |

✅ The three methods work on their parameters and **return** a result or change the **shared array** — and `swap` works on array elements precisely because swapping two `int` variables inside a method would only swap copies.

## 💻 Code

> Save it as `MethodsDemo.java`, then run `javac MethodsDemo.java` followed by `java MethodsDemo`.

```java
import java.util.Arrays;

public class MethodsDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    // A method that returns a value
    static int add(int a, int b) {
        return a + b;
    }

    // A void method: it does something and returns nothing
    static void greet(String name) {
        show("greet(\"" + name + "\")", "Hello, " + name + "!");
    }

    // boolean methods read like a question
    static boolean isEven(int n) {
        return n % 2 == 0;
    }

    static boolean isPrime(int n) {
        if (n < 2) {
            return false;
        }
        for (int i = 2; i * i <= n; i++) {
            if (n % i == 0) {
                return false;                           // return ends the method at once
            }
        }
        return true;
    }

    // Overloading: the same name, different parameters
    static int max(int a, int b) {
        return (a > b) ? a : b;
    }

    static double max(double a, double b) {
        return (a > b) ? a : b;
    }

    static int max(int a, int b, int c) {
        return max(max(a, b), c);                       // one overload calls another
    }

    // Varargs: any number of arguments (inside the method it is an array)
    static int sum(int... nums) {
        int total = 0;
        for (int n : nums) {
            total += n;
        }
        return total;
    }

    // An array as a parameter, and an array as the result
    static int largest(int[] arr) {
        int best = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > best) {
                best = arr[i];
            }
        }
        return best;
    }

    static int[] range(int n) {
        int[] result = new int[n];
        for (int i = 0; i < n; i++) {
            result[i] = i + 1;
        }
        return result;
    }

    static int[] minMax(int[] arr) {                    // a method returns ONE value: use an array for two
        int min = arr[0];
        int max = arr[0];
        for (int value : arr) {
            if (value < min) {
                min = value;
            }
            if (value > max) {
                max = value;
            }
        }
        return new int[]{min, max};
    }

    // Pass by value: a primitive parameter is a COPY of the argument
    static void tryToChange(int n) {
        n = 99;
    }

    // An array parameter holds a copy of the REFERENCE: both names reach the same array
    static void changeFirst(int[] arr) {
        arr[0] = 99;
    }

    // ... but re-pointing the copy does not affect the caller
    static void replaceArray(int[] arr) {
        arr = new int[]{7, 7, 7};
    }

    // Swapping two ints does NOT work: a and b are copies
    static void brokenSwap(int a, int b) {
        int temp = a;
        a = b;
        b = temp;
    }

    // Swapping two ARRAY ELEMENTS works: the method changes the shared array
    static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }

    // A method can call itself: recursion (it has its own folder later)
    static int factorial(int n) {
        if (n <= 1) {
            return 1;
        }
        return n * factorial(n - 1);
    }

    public static void main(String[] args) {

        // ----- Calling a method that returns a value -----
        int s = add(3, 4);
        show("add(3, 4)", s);
        show("add(add(1, 2), 3)", add(add(1, 2), 3));   // a call can be the argument of another call

        // ----- A void method -----
        greet("Asha");

        // ----- boolean methods -----
        show("isEven(10) / isEven(7)", isEven(10) + " / " + isEven(7));
        show("isPrime(7) / (9) / (2) / (1)",
                isPrime(7) + " / " + isPrime(9) + " / " + isPrime(2) + " / " + isPrime(1));

        // ----- Overloading: the compiler picks by the arguments -----
        show("max(3, 8)", max(3, 8));
        show("max(2.5, 1.5)", max(2.5, 1.5));
        show("max(4, 9, 6)", max(4, 9, 6));

        // ----- Varargs -----
        show("sum()", sum());
        show("sum(5)", sum(5));
        show("sum(1, 2, 3, 4)", sum(1, 2, 3, 4));

        // ----- Arrays as parameters and as results -----
        int[] data = {4, 9, 2};
        show("largest(data)", largest(data));
        show("range(5)", Arrays.toString(range(5)));
        show("minMax(data)", Arrays.toString(minMax(data)));

        // ----- Pass by value -----
        int a = 1;
        tryToChange(a);
        show("a after tryToChange(a)", a);
        int[] x = {1, 2};
        changeFirst(x);
        show("x after changeFirst(x)", Arrays.toString(x));
        replaceArray(x);
        show("x after replaceArray(x)", Arrays.toString(x));
        int p = 1;
        int q = 2;
        brokenSwap(p, q);
        show("p / q after brokenSwap", p + " / " + q);
        swap(data, 0, 2);
        show("data after swap(data, 0, 2)", Arrays.toString(data));

        // ----- A method that calls itself -----
        show("factorial(5)", factorial(5));
    }
}
```

**Output**

```text
add(3, 4)                     : 7
add(add(1, 2), 3)             : 6
greet("Asha")                 : Hello, Asha!
isEven(10) / isEven(7)        : true / false
isPrime(7) / (9) / (2) / (1)  : true / false / true / false
max(3, 8)                     : 8
max(2.5, 1.5)                 : 2.5
max(4, 9, 6)                  : 9
sum()                         : 0
sum(5)                        : 5
sum(1, 2, 3, 4)               : 10
largest(data)                 : 9
range(5)                      : [1, 2, 3, 4, 5]
minMax(data)                  : [2, 9]
a after tryToChange(a)        : 1
x after changeFirst(x)        : [99, 2]
x after replaceArray(x)       : [99, 2]
p / q after brokenSwap        : 1 / 2
data after swap(data, 0, 2)   : [2, 9, 4]
factorial(5)                  : 120
```

> [!NOTE]
> The pass-by-value lines are the important ones. `a` is still `1` and `p / q` is still `1 / 2` because the method worked on **copies**; `x` became `[99, 2]` because `changeFirst` reached the **same array** through a copy of the reference; and `replaceArray` changed nothing because it only re-pointed its own copy. `swap` works because it changes the elements of the shared array.

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | a path without a `return` (`if (n > 0) { return 1; }` and nothing else) | a method with a return type must return on every path → "missing return statement" | return on every path, for example a final `return` after the `if` |
| 2 | calling an instance method from `main` without an object | `main` is `static` → "non-static method hello() cannot be referenced from a static context" | make the method `static`, or create an object first |
| 3 | expecting `swap(a, b)` on two `int`s to swap them | the method swaps **copies** — the caller's variables are unchanged | swap the elements of an array: `swap(arr, i, j)`, or return the new values |
| 4 | `add(3, 4);` on its own | the result is thrown away — nothing is stored or used | `int s = add(3, 4);` |
| 5 | the wrong arguments — too few, the wrong type, the wrong order | "method add in class E cannot be applied to given types" | match the parameters in number, type and order |
| 6 | a method that prints its result instead of returning it | the value cannot be reused, tested or combined — the method only works for printing | `return` the value and let the caller print it |

## 🎤 Interview Questions

<details>
<summary><b>1. What is a method and why do we use methods?</b></summary>

A method is a named block of code that performs one task and can be called any number of times. Methods **avoid repeating code**, break a big problem into small named steps that are easier to read, test and change, and they are the basis of recursion.

</details>

<details>
<summary><b>2. What is the difference between a parameter and an argument?</b></summary>

A **parameter** is the variable in the method **definition** that receives a value: `int a` in `add(int a, int b)`. An **argument** is the actual value you pass in the **call**: `3` in `add(3, 4)`. The arguments are copied into the parameters, in order.

</details>

<details>
<summary><b>3. Is Java pass-by-value or pass-by-reference?</b></summary>

Java is **always pass-by-value**. A primitive argument is copied, so the method cannot change the caller's variable. For an array or an object, the value that is copied is the **reference** — so the method can change the object's contents (`arr[0] = 99`) and the caller sees it, but assigning a new object to the parameter only re-points the method's copy. That is also why a method cannot swap two `int` variables.

</details>

<details>
<summary><b>4. What is method overloading? Can you overload by the return type?</b></summary>

Overloading means several methods with the **same name** and **different parameters** — in number, type or order — such as `max(int, int)` and `max(double, double)`. The compiler picks the method from the arguments. You **cannot** overload by return type alone: two methods that differ only in the return type do not compile, because the call does not say which return type you want.

</details>

<details>
<summary><b>5. What is the difference between a <code>static</code> and a non-<code>static</code> method?</b></summary>

A `static` method belongs to the **class** and can be called without an object — `square(5)` or `MathHelper.square(5)`. A non-static (instance) method belongs to an **object** and is called on it — `obj.method()`. Since `main` is `static`, it cannot call an instance method directly; it needs an object first.

</details>

<details>
<summary><b>6. What are varargs?</b></summary>

`int... nums` lets a method accept **any number** of arguments of one type — `sum()`, `sum(5)`, `sum(1, 2, 3, 4)`. Inside the method `nums` is an ordinary array. A method can have only one varargs parameter, and it must be the **last** one.

</details>

<details>
<summary><b>7. What does <code>void</code> mean, and can a <code>void</code> method use <code>return</code>?</b></summary>

`void` means the method gives back **no value** — it only does something, such as printing or changing an array. It can still contain a bare `return;`, which simply ends the method early. Using the result of a `void` method — `int n = greet();` — does not compile.

</details>

<details>
<summary><b>8. What happens in memory when a method is called?</b></summary>

Java creates a **stack frame** on the call stack that holds the method's parameters and local variables. When the method returns, its frame is removed and those variables vanish. Methods that call other methods stack up their frames; if the calls go too deep — for example a recursion with no end — the stack runs out and a `StackOverflowError` is thrown.

</details>

## 🏁 Summary

- A **method** is a named block of code: define it once, call it many times; it takes **parameters** and can **return** a value (`void` returns nothing).
- **Arguments** are copied into parameters — Java is **always pass-by-value**: a method cannot change the caller's `int`, but it can change the contents of an array or object it receives.
- **Overloading** uses the same name with different parameters (the return type alone is not enough); **varargs** (`int... nums`) accept any number of arguments.
- A method must **return on every path**; `static` methods can be called from `main` directly, instance methods need an object.
- Each call gets its own **stack frame** — parameters and locals vanish at the return; too-deep calls cause a `StackOverflowError`.
- Keep methods small, named after one task, and **return** values instead of printing them.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Define | `static int add(int a, int b) { return a + b; }` |
| Call | `int s = add(3, 4);` |
| No result | `static void greet(String name) { … }` — `void` |
| Yes / no answer | `static boolean isEven(int n)` |
| Several arguments | `static int sum(int... nums)` — `sum(1, 2, 3)` |
| Overload | same name, different parameters — not just a different return type |
| Pass by value | a primitive is copied · an array or object: the **reference** is copied |
| Swap | `swap(arr, i, j)` works · `swap(a, b)` on two `int`s does not |
| Return several values | an array or an object |
| `static` vs instance | `square(5)` · `obj.method()` — `main` needs an object for instance methods |

> [!IMPORTANT]
> **A method works on copies — return what you want to keep:** the caller's primitive variables are never changed by a method, so return the result and assign it; and give every method one clear task and a verb-like name.
