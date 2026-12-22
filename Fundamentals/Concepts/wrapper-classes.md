<a id="readme-top"></a>

# Wrapper Classes

> **Wrapper classes are the object versions of the primitive types — `Integer` for `int`, `Double` for `double` and so on — needed wherever Java asks for an object, such as in collections.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Wrapper_Classes-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)

| Quick Facts | Details |
|---|---|
| **Category** | Fundamentals — objects for primitive values (`java.lang`) |
| **Prerequisites** | Variables and data types, type casting, methods |
| **Key keywords** | `Integer` · `Double` · `Character` · `Boolean` · autoboxing · `parseInt` · `valueOf` |
| **Works with** | Java 8 and above |
| **At a glance** | 8 wrappers, one per primitive · boxing is automatic · compare wrappers with `equals()` · a wrapper can be `null` |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

A **wrapper class** is a class whose object **holds one primitive value**. Java has one wrapper for each of the 8 primitive types, and they live in `java.lang`. They are needed because many parts of Java — collections such as `ArrayList`, generics, `null` — work **only with objects**, not with primitives.

Java converts between a primitive and its wrapper **automatically**: putting an `int` into an `Integer` is **autoboxing**, taking it out again is **unboxing**. A wrapper also comes with useful methods and constants — `Integer.parseInt`, `Integer.MAX_VALUE`, `Character.isDigit`.

| Primitive | Wrapper | Example |
|---|---|---|
| `byte` | `Byte` | `Byte b = 10;` |
| `short` | `Short` | `Short s = 100;` |
| `int` | `Integer` | `Integer n = 5;` |
| `long` | `Long` | `Long l = 5L;` |
| `float` | `Float` | `Float f = 1.5f;` |
| `double` | `Double` | `Double d = 3.14;` |
| `char` | `Character` | `Character c = 'A';` |
| `boolean` | `Boolean` | `Boolean ok = true;` |

| Term | Meaning | Example |
|---|---|---|
| **Wrapper class** | An object version of a primitive type | `Integer` |
| **Autoboxing** | Java turns a primitive into its wrapper automatically | `Integer n = 5;` |
| **Unboxing** | Java turns a wrapper back into a primitive automatically | `int x = n;` |
| **Parsing** | Reading a primitive out of text | `Integer.parseInt("42")` |
| **Integer cache** | Shared `Integer` objects for the values `-128` to `127` | `Integer.valueOf(127)` |
| **Immutable** | A wrapper object never changes after it is created | `n + 1` makes a new `Integer` |

> [!TIP]
> **Real-life analogy:** a gift box around a gift. The primitive `5` is the gift; the `Integer` is the same gift in a box with a label on it. Some places — a parcel shelf (a collection) — accept only boxes, so Java boxes the gift for you when you put it there and unboxes it when you take it out. And an empty box (`null`) is possible; an empty gift is not.

## 📌 Key Points

1. **One wrapper per primitive** — `Integer`, `Double`, `Character`, `Boolean`, `Long`, `Short`, `Byte`, `Float`.
2. **Collections and generics need objects** — `List<Integer>` is allowed, `List<int>` is not.
3. **Boxing and unboxing are automatic** — `Integer n = 5;` and `int x = n;`.
4. **A wrapper can be `null`** — and unboxing a `null` throws a `NullPointerException`.
5. **Compare wrappers with `equals()`** — `==` compares references, and it only works by accident for the cached values `-128` … `127`.
6. **Wrappers are immutable** — like `String`, a wrapper object never changes; `n + 1` creates a new object.
7. **Wrappers bring useful methods and constants** — `Integer.parseInt`, `Integer.MAX_VALUE`, `Integer.compare`, `Character.isDigit` and more.
8. **They cost memory and time** — a boxed `Integer` is a separate object on the heap, so use primitives and `int[]` in heavy loops.

> [!IMPORTANT]
> **Never compare two `Integer` objects with `==`.** `Integer a = 127, b = 127;` gives `a == b` as `true` — because small values come from a shared cache — but `Integer c = 128, d = 128;` gives `c == d` as `false`. Use `equals()`, or unbox one side first (`c == 128` compares the values).

## ⚙️ How It Works

### Boxing and unboxing

```text
Integer boxed = 5;          Step 1  autoboxing: Java calls Integer.valueOf(5) and stores the reference
int x = boxed;              Step 2  unboxing: Java calls boxed.intValue() and stores the number
Integer sum = boxed + 10;   Step 3  unbox boxed → add 10 → box the result 15 again
```

```mermaid
flowchart LR
    subgraph STACK["Stack"]
        N["int n = 5<br/>(the value)"]
        B["Integer boxed<br/>(reference)"]
    end
    subgraph HEAP["Heap"]
        O["Integer object<br/>5"]
    end
    B --> O
```

### The Integer cache — why `==` is unreliable

```text
Integer a = 127, b = 127;     Step 1  valueOf(127): the value is inside -128 … 127 → taken from the CACHE
                                      a and b are the SAME object → a == b is true
Integer c = 128, d = 128;     Step 2  valueOf(128): outside the cache → two NEW objects
                                      c == d is false — but c.equals(d) is true
```

### Why unboxing `null` fails

```text
Integer missing = null;
int x = missing;              Step 1  unboxing calls missing.intValue()
                              Step 2  missing is null → NullPointerException
```

> [!NOTE]
> The primitive types themselves are explained in variables-and-data-types.md, and the conversions between them in type-casting.md. Wrappers are what makes the collections in the Collections folder work, and the text methods are in string-methods.md.

## 🔄 Syntax & Variations

### Creating a wrapper

| Way | Example | Note |
|---|---|---|
| **Autoboxing** | `Integer n = 5;` | the usual way |
| **`valueOf`** | `Integer.valueOf(5)` · `Integer.valueOf("42")` | uses the cache for small values; also accepts text |
| **`new`** | `new Integer(5)` | deprecated — do not use it |

### Converting

| Need | Use | Example | Result |
|---|---|---|---|
| Text → primitive | `parseXxx` | `Integer.parseInt("42")` | `42` (an `int`) |
| Text → wrapper | `valueOf` | `Integer.valueOf("42")` | `42` (an `Integer`) |
| Primitive → text | `toString` | `Integer.toString(255)` | `"255"` |
| Text in another base → number | `parseInt(text, base)` | `Integer.parseInt("1010", 2)` | `10` |
| Number → binary or hex text | `toBinaryString` · `toHexString` | `Integer.toBinaryString(10)` | `"1010"` |
| Wrapper → primitive | `intValue()` · `doubleValue()` | `boxed.intValue()` | `5` |
| Bad text | — | `Integer.parseInt("12abc")` | `NumberFormatException` |

### Useful methods

| Class | Methods | Example |
|---|---|---|
| **`Integer` · `Long`** | `compare` · `max` · `min` · `sum` · `signum` · `bitCount` | `Integer.compare(3, 7)` → `-1` |
| **`Double`** | `parseDouble` · `compare` · `isNaN` · `isInfinite` | `Double.parseDouble("3.5")` → `3.5` |
| **`Character`** | `isLetter` · `isDigit` · `isLetterOrDigit` · `isUpperCase` · `toUpperCase` · `getNumericValue` | `Character.isDigit('7')` → `true` |
| **`Boolean`** | `parseBoolean` | `Boolean.parseBoolean("TRUE")` → `true` |

### Constants

| Constant | Value | Note |
|---|---|---|
| `Integer.MAX_VALUE` · `Integer.MIN_VALUE` | `2147483647` · `-2147483648` | often used as "infinity" and "minus infinity" — adding to `MAX_VALUE` overflows |
| `Long.MAX_VALUE` | `9223372036854775807` | |
| `Double.MAX_VALUE` | `1.7976931348623157E308` | the largest `double` |
| `Double.MIN_VALUE` | `4.9E-324` | the smallest value **above zero** — not the most negative number |

### Comparing wrappers

| Way | Example | Result |
|---|---|---|
| **`equals`** | `b1.equals(b2)` | compares the values — use this |
| **`compareTo`** · `compare` | `Integer.compare(3, 7)` | `-1`, `0` or `1` |
| **`==` with two wrappers** | `b1 == b2` | compares references — unreliable above `127` |
| **`==` with one primitive** | `b1 == 128` | the wrapper is unboxed — compares the values |
| **`equals` across types** | `Long.valueOf(127).equals(127)` | `false` — `127` is boxed as an `Integer`, not a `Long` |

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| Numbers or characters in a collection or a map | **a wrapper** — `List<Integer>`, `Map<Character, Integer>` | each element is a separate object |
| A value that may be missing | **a wrapper** (`null`) | check for `null` before it is unboxed |
| Text ↔ number conversion | **`parseInt` · `valueOf` · `toString`** | `NumberFormatException` for bad text |
| "Infinity" as a starting value, or a limit | **`Integer.MAX_VALUE`** | `MAX_VALUE + 1` overflows |
| Compare two numbers safely | **`Integer.compare(a, b)`** | `a - b` can overflow |
| Tell letters from digits, change the case | **`Character.isLetter` · `isDigit` · `toUpperCase`** | `Character` methods work on one `char` |
| A big loop or a large array of numbers | **primitives and `int[]`** | every boxed `Integer` is an extra object |

## 🎲 Example

**Problem:** count how many times each character appears in `"banana"` with a map, and then remove one element from a `List<Integer>` — by **index** and by **value**.

**Dry run — the counting loop `freq.put(ch, freq.getOrDefault(ch, 0) + 1)`**

| Character | `getOrDefault(ch, 0)` | New count | Map afterwards |
|---|---|---|---|
| `b` | `0` — not in the map yet | `1` | `{b=1}` |
| `a` | `0` | `1` | `{a=1, b=1}` |
| `n` | `0` | `1` | `{a=1, b=1, n=1}` |
| `a` | `1` | `2` | `{a=2, b=1, n=1}` |
| `n` | `1` | `2` | `{a=2, b=1, n=2}` |
| `a` | `2` | `3` | `{a=3, b=1, n=2}` |

✅ The `char` keys and `int` counts are boxed into `Character` and `Integer` automatically — and `getOrDefault` returns a ready value instead of the `null` that a plain `get` would give for a missing key.

## 💻 Code

> Save it as `WrapperClassesDemo.java`, then run `javac WrapperClassesDemo.java` followed by `java WrapperClassesDemo`.

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class WrapperClassesDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    public static void main(String[] args) {

        // ----- Boxing and unboxing -----
        Integer boxed = 5;                              // autoboxing: int -> Integer   (Integer.valueOf(5))
        int unboxed = boxed;                            // unboxing:   Integer -> int   (boxed.intValue())
        show("boxed / unboxed", boxed + " / " + unboxed);
        Integer sum = boxed + 10;                       // unbox, add, box again
        show("boxed + 10", sum);

        // ----- Why wrappers exist: collections hold objects, and an object can be null -----
        List<Integer> list = new ArrayList<>();
        list.add(3);                                    // the int 3 is boxed automatically
        list.add(1);
        list.add(2);
        int first = list.get(0);                        // and unboxed automatically
        show("List<Integer> / first", list + " / " + first);
        Integer missing = null;                         // "no value" -- a primitive cannot be null
        show("Integer missing", missing);
        try {
            int bad = missing;                          // unboxing null
        } catch (NullPointerException e) {
            show("int bad = missing", "NullPointerException");
        }

        // ----- == versus equals: the Integer cache (-128 .. 127) -----
        Integer a1 = 127;
        Integer a2 = 127;
        Integer b1 = 128;
        Integer b2 = 128;
        show("127 == 127  (cached)", a1 == a2);
        show("128 == 128  (not cached)", b1 == b2);
        show("128 equals 128", b1.equals(b2));
        show("b1 == 128  (one is an int)", b1 == 128);            // unboxes: compares the values
        Long big = 127L;
        show("Long 127L .equals(127)", big.equals(127));          // false: 127 is an Integer
        show("Long 127L .equals(127L)", big.equals(127L));

        // ----- Parsing and converting -----
        show("Integer.parseInt(\"42\")", Integer.parseInt("42"));
        show("Integer.valueOf(\"42\")", Integer.valueOf("42"));    // an Integer object, not an int
        show("Double.parseDouble(\"3.5\")", Double.parseDouble("3.5"));
        show("Boolean.parseBoolean(\"TRUE\")", Boolean.parseBoolean("TRUE"));
        show("Integer.toString(255)", Integer.toString(255));
        show("toBinaryString(10)", Integer.toBinaryString(10));
        show("toHexString(255)", Integer.toHexString(255));
        show("Integer.parseInt(\"1010\", 2)", Integer.parseInt("1010", 2));
        try {
            Integer.parseInt("12abc");
        } catch (NumberFormatException e) {
            show("parseInt(\"12abc\")", "NumberFormatException");
        }

        // ----- Constants -----
        show("Integer MIN / MAX", Integer.MIN_VALUE + " / " + Integer.MAX_VALUE);
        show("Long.MAX_VALUE", Long.MAX_VALUE);
        show("Double.MAX_VALUE", Double.MAX_VALUE);
        show("Double.MIN_VALUE (> 0)", Double.MIN_VALUE);                 // NOT the most negative number!

        // ----- Comparing numbers safely -----
        show("Integer.compare(3, 7)", Integer.compare(3, 7));
        show("Integer.max / Integer.sum", Integer.max(3, 7) + " / " + Integer.sum(3, 7));
        int x = Integer.MIN_VALUE;
        int y = 1;
        show("x - y  (overflows)", x - y);                                // looks positive: the wrong sign
        show("Integer.compare(x, y)", Integer.compare(x, y));              // -1: correct

        // ----- Character methods -----
        char c = 'k';
        show("isLetter / isDigit", Character.isLetter(c) + " / " + Character.isDigit(c));
        show("isUpperCase / toUpperCase", Character.isUpperCase(c) + " / " + Character.toUpperCase(c));
        show("getNumericValue / '7' - '0'", Character.getNumericValue('7') + " / " + ('7' - '0'));
        show("isLetterOrDigit('_')", Character.isLetterOrDigit('_'));

        // ----- A frequency map: boxing happens automatically -----
        Map<Character, Integer> freq = new TreeMap<>();                   // a TreeMap keeps the keys sorted
        for (char ch : "banana".toCharArray()) {
            freq.put(ch, freq.getOrDefault(ch, 0) + 1);
        }
        show("frequency of \"banana\"", freq);
        Map<Character, Integer> empty = new TreeMap<>();
        try {
            int count = empty.get('z');                                   // get returns null for a missing key
        } catch (NullPointerException e) {
            show("int count = map.get(missing)", "NullPointerException");
        }

        // ----- remove(int index) versus remove(Object) -----
        List<Integer> nums = new ArrayList<>(Arrays.asList(10, 20, 30, 1));
        nums.remove(1);                                                   // an int: removes the element at INDEX 1
        show("remove(1)  - an index", nums);
        nums.remove(Integer.valueOf(1));                                  // an Integer: removes the VALUE 1
        show("remove(Integer.valueOf(1))", nums);
    }
}
```

**Output**

```text
boxed / unboxed               : 5 / 5
boxed + 10                    : 15
List<Integer> / first         : [3, 1, 2] / 3
Integer missing               : null
int bad = missing             : NullPointerException
127 == 127  (cached)          : true
128 == 128  (not cached)      : false
128 equals 128                : true
b1 == 128  (one is an int)    : true
Long 127L .equals(127)        : false
Long 127L .equals(127L)       : true
Integer.parseInt("42")        : 42
Integer.valueOf("42")         : 42
Double.parseDouble("3.5")     : 3.5
Boolean.parseBoolean("TRUE")  : true
Integer.toString(255)         : 255
toBinaryString(10)            : 1010
toHexString(255)              : ff
Integer.parseInt("1010", 2)   : 10
parseInt("12abc")             : NumberFormatException
Integer MIN / MAX             : -2147483648 / 2147483647
Long.MAX_VALUE                : 9223372036854775807
Double.MAX_VALUE              : 1.7976931348623157E308
Double.MIN_VALUE (> 0)        : 4.9E-324
Integer.compare(3, 7)         : -1
Integer.max / Integer.sum     : 7 / 10
x - y  (overflows)            : 2147483647
Integer.compare(x, y)         : -1
isLetter / isDigit            : true / false
isUpperCase / toUpperCase     : false / K
getNumericValue / '7' - '0'   : 7 / 7
isLetterOrDigit('_')          : false
frequency of "banana"         : {a=3, b=1, n=2}
int count = map.get(missing)  : NullPointerException
remove(1)  - an index         : [10, 30, 1]
remove(Integer.valueOf(1))    : [10, 30]
```

> [!NOTE]
> Four lines to look at twice: `128 == 128` is `false` while `128 equals 128` is `true` — the Integer cache; `Long 127L .equals(127)` is `false` — the `127` is an `Integer`, so the types differ; `x - y` came out **positive** although `x` is the smallest `int` — it overflowed, so a comparator should use `Integer.compare`; and `remove(1)` removed the element at **index** `1` (the `20`), not the value `1`.

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | `a == b` for two `Integer` objects | compares references — `true` for `-128` … `127` because of the cache, `false` above | `a.equals(b)` |
| 2 | `int count = map.get(key);` for a key that may be missing | `get` returns `null` and unboxing it throws `NullPointerException` | `map.getOrDefault(key, 0)` |
| 3 | `list.remove(1)` on a `List<Integer>` meaning "remove the value 1" | `remove(int)` removes by **index** | `list.remove(Integer.valueOf(1))` |
| 4 | `Long.valueOf(127).equals(127)` | the argument is boxed as an `Integer` → different type → `false` | `equals(127L)` |
| 5 | a comparator that returns `a - b` | the subtraction overflows for large or opposite-sign values | `Integer.compare(a, b)` |
| 6 | `List<int> list = new ArrayList<>();` | generics need an object type → compile error "unexpected type" | `List<Integer>` |

## 🎤 Interview Questions

<details>
<summary><b>1. What are wrapper classes and why do we need them?</b></summary>

A wrapper class is an object version of a primitive type — `Integer`, `Double`, `Character`, `Boolean` and so on. We need them because collections and generics work only with **objects** (`List<Integer>`), because an object can be `null` to mean "no value", and because the wrappers carry useful methods and constants such as `Integer.parseInt` and `Integer.MAX_VALUE`.

</details>

<details>
<summary><b>2. What are autoboxing and unboxing? Can they cause problems?</b></summary>

**Autoboxing** converts a primitive to its wrapper automatically (`Integer n = 5;`), **unboxing** converts it back (`int x = n;`). Two problems: unboxing a `null` throws a `NullPointerException`, and boxing in a loop creates many short-lived objects, which is slower than using primitives.

</details>

<details>
<summary><b>3. Why is <code>Integer a = 127, b = 127; a == b</code> true, but false for <code>128</code>?</b></summary>

`Integer.valueOf` — which autoboxing uses — keeps a **cache** of shared `Integer` objects for the values `-128` to `127`. Both variables then point to the same cached object, so `==` is `true`. A value like `128` creates a new object each time, so `==` compares two different objects and gives `false`. Always compare wrappers with `equals()`.

</details>

<details>
<summary><b>4. What is the difference between <code>int</code> and <code>Integer</code>?</b></summary>

`int` is a primitive: it stores the number directly, can never be `null`, and is fast and compact. `Integer` is an object: it can be `null`, can be used in collections and generics, has methods, but needs a separate object on the heap (more memory, and boxing costs time). Java converts between the two automatically.

</details>

<details>
<summary><b>5. What is the difference between <code>Integer.parseInt</code> and <code>Integer.valueOf</code>?</b></summary>

`Integer.parseInt("42")` returns a primitive **`int`**; `Integer.valueOf("42")` returns an **`Integer`** object (taken from the cache for small values). Both throw `NumberFormatException` for text that is not a number.

</details>

<details>
<summary><b>6. Why can't generics use primitive types?</b></summary>

Generic type parameters stand for **reference types** — the compiler checks them and, at run time, erases them to `Object`. A primitive is not an object, so `List<int>` is a compile error; you write `List<Integer>` and Java boxes and unboxes the values for you.

</details>

<details>
<summary><b>7. Are wrapper objects mutable?</b></summary>

No. Like `String`, wrapper objects are **immutable**: `Integer n = 5; n = n + 1;` does not change the object `5` — it creates (or fetches from the cache) a different `Integer` and re-points the variable `n`.

</details>

## 🏁 Summary

- A **wrapper class** is the object version of a primitive — `Integer`, `Double`, `Character`, `Boolean`, `Long`, `Short`, `Byte`, `Float`.
- Collections and generics need objects, so `List<Integer>` works and `List<int>` does not; **autoboxing** and **unboxing** convert automatically.
- A wrapper can be **`null`** — and unboxing a `null` throws a `NullPointerException`.
- Compare wrappers with **`equals()`**, never `==` — small values are cached (`-128` … `127`), larger ones are not.
- Wrappers are **immutable**, bring methods like `parseInt`, `compare` and `Character.isDigit`, and constants like `Integer.MAX_VALUE`.
- In heavy loops use **primitives and `int[]`**; every boxed value is an extra object.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| The wrappers | `Byte` `Short` `Integer` `Long` `Float` `Double` `Character` `Boolean` |
| Box / unbox | `Integer n = 5;` · `int x = n;` — automatic |
| Text → number | `Integer.parseInt("42")` (an `int`) · `Integer.valueOf("42")` (an `Integer`) |
| Number → text | `Integer.toString(42)` · `String.valueOf(42)` |
| Binary and hex | `Integer.toBinaryString(10)` · `Integer.toHexString(255)` · `Integer.parseInt("1010", 2)` |
| Compare | `a.equals(b)` · `Integer.compare(a, b)` — never `==` for two objects, never `a - b` |
| Limits | `Integer.MAX_VALUE` · `Integer.MIN_VALUE` · `Long.MAX_VALUE` · `Double.MIN_VALUE` is the smallest **positive** value |
| Missing map key | `map.getOrDefault(key, 0)` — not an unboxed `get` |
| `remove` on a `List<Integer>` | `list.remove(1)` by index · `list.remove(Integer.valueOf(1))` by value |

> [!IMPORTANT]
> **A wrapper is an object, so treat it like one:** compare it with `equals()`, expect it to be `null`, and remember that every boxed value costs an object — use primitives where speed and memory matter.
