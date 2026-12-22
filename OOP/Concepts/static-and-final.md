<a id="readme-top"></a>

# Static and Final

> **`static` makes a member belong to the class instead of to each object, and `final` makes something impossible to change — a variable, a method or a whole class.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Static_and_Final-blue)
![Level](https://img.shields.io/badge/Level-Beginner_to_Intermediate-green)

| Quick Facts | Details |
|---|---|
| **Category** | OOP — class-level members and constants |
| **Prerequisites** | Class and object, constructors, methods, inheritance basics |
| **Key keywords** | `static` · `final` · `static final` · static block |
| **Works with** | Java 8 and above |
| **At a glance** | `static` = one copy for the whole class · `final` = cannot be changed · `static final` = a constant |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

**`static`** and **`final`** are two modifiers that you can put in front of members and classes.

A **`static`** member (a field, a method, an initializer block or a nested class) belongs to the **class**, not to any single object: there is only **one copy**, shared by all objects, and you reach it through the class name — `Student.count`, `Math.sqrt(16)` — without creating an object first.

A **`final`** element **cannot be changed once it is set**: a `final` variable can be assigned only once, a `final` method cannot be overridden, and a `final` class cannot be extended. Together, `static final` makes a **constant**, such as `Math.PI`.

| Term | Meaning | Example |
|---|---|---|
| **Static variable** (class variable) | One copy, shared by all objects of the class | `static int count;` |
| **Static method** | Belongs to the class; has no `this`; called through the class name | `Math.sqrt(16)` |
| **Static block** | Runs once, when the class is first loaded | `static { … }` |
| **Static nested class** | A nested class that needs no object of the outer class | `static class Node { … }` |
| **Final variable** | Assigned once, then constant | `final int MAX = 100;` |
| **Blank final** | A `final` field assigned later — exactly once, in the constructor | `final int id;` |
| **Final method** | Cannot be overridden | `final String greet()` |
| **Final class** | Cannot be extended | `final class String` |
| **Constant** | A `static final` variable, written in `UPPER_CASE` | `static final double PI` |

**Instance member versus `static` member**

| Feature | Instance member | `static` member |
|---|---|---|
| **Belongs to** | each object | the class |
| **Copies** | one per object | one in total |
| **Reached through** | an object — `obj.name` | the class name — `Student.count` |
| **Can use `this`** | yes | no |
| **Can use instance members directly** | yes | no — it needs an object |
| **Created** | when the object is created | when the class is loaded |

**What can be `final`?**

| Applied to | Meaning | Example |
|---|---|---|
| a **variable** or **parameter** | the variable can be assigned only once | `final int max = 100;` |
| a **reference variable** | the variable cannot point to another object — the object itself can still change | `final int[] a = {1, 2};` |
| a **method** | no subclass can override it | `final void show()` |
| a **class** | no class can extend it | `final class MathUtil` |

> [!TIP]
> **Real-life analogy:** a school. The notice board in the corridor is **`static`** — there is one, everybody shares it, and you read it without asking any student. Each student's notebook is an **instance** member — everyone has their own. A **`final`** thing is a laminated certificate: once it is made, nobody can change what is written on it.

## 📌 Key Points

1. **`static` means "belongs to the class"** — one copy, shared by all objects, reached as `ClassName.member`.
2. **A static method has no `this`** — it cannot use instance fields or call instance methods directly, because it does not know which object you mean.
3. **Static parts are set up when the class is loaded** — static fields and `static { }` blocks run once, in the order they are written, before the first object is created.
4. **Static methods are not overridden** — a subclass that declares the same static method only **hides** it (see polymorphism.md).
5. **A `final` variable is assigned exactly once** — a `final` reference cannot point to another object, but the object it points to can still change.
6. **A `final` method cannot be overridden and a `final` class cannot be extended** — `String` and the wrapper classes are `final`, which helps to keep them immutable.
7. **Constants are `static final`** — written in `UPPER_CASE`: `public static final double PI`.
8. **A `final` field must be assigned in every constructor** (or where it is declared) — otherwise the compiler reports "variable might not have been initialized".

> [!IMPORTANT]
> **`final` locks the variable, not the object it points to.** `final List<String> names = new ArrayList<>();` can never point to another list — but `names.add("Asha")` is perfectly legal. For a truly unchangeable object, the class itself must be immutable (see encapsulation.md).

## ⚙️ How It Works

### One shared copy versus one copy per object

```text
class Student { String name;  static int count = 0;  Student(String n) { name = n; count++; } }

Step 0  the class is loaded      static int count = 0 is created ONCE — it belongs to Student
Step 1  new Student("Asha")      this object gets its own name = "Asha";   count becomes 1
Step 2  new Student("Ravi")      this object gets its own name = "Ravi";   count becomes 2
Step 3  reading the values       Student.count → 2 (one shared value)
                                 a.name → "Asha" and b.name → "Ravi" (one per object)
```

```mermaid
flowchart LR
    subgraph CLASSAREA["Class area"]
        C["Student class<br/>static count = 2"]
    end
    subgraph HEAP["Heap (objects)"]
        A["Student object<br/>name = Asha"]
        B["Student object<br/>name = Ravi"]
    end
    A -.->|uses the one shared| C
    B -.->|uses the one shared| C
```

### When does the static code run?

```text
class InitDemo { static field a · static { block 1 } · static field b · static { block 2 }
                 instance field x · { instance block } · InitDemo() { … } }

new InitDemo();     Step 1  the class is loaded: static fields and static blocks, in the order written — ONCE
                    Step 2  the object is built: instance fields and { } blocks, in the order written
                    Step 3  the constructor body runs
new InitDemo();     Step 4  only steps 2 and 3 again — the static part is not repeated
```

### Why a static method cannot use an instance field

```text
class E { String name = "x";
          static void show() { System.out.println(name); } }     // compile error

name belongs to an OBJECT. show() belongs to the CLASS and can run when no object exists —
so Java cannot know whose name you mean.
```

### `final` locks the variable, not the object

```text
final int[] a = {1, 2};

a[0] = 9;           OK     — the array (the object) changes
a = new int[3];     ERROR  — the variable a (the reference) would point somewhere else
```

> [!NOTE]
> The class, its fields and constructors are explained in class-and-object.md and constructor.md, the immutable-class recipe in encapsulation.md, and the wrapper classes that are `final` in wrapper-classes.md. Helper methods such as `Math.max` are `static` — see math-class.md.

## 🔄 Syntax & Variations

### `static` members

```java
class Student {
    static int count = 0;                       // static variable: shared by all objects
    static final String SCHOOL = "Green Valley";   // a constant

    static {                                    // static block: runs once
        System.out.println("class loaded");
    }

    static boolean isValidMark(int mark) {      // static method
        return mark >= 0 && mark <= 100;
    }

    static class Node { }                       // static nested class
}

Student.count;                  // use the class name
Student.isValidMark(85);        // no object needed
```

| Member | Declared as | Used as |
|---|---|---|
| **Static variable** | `static int count;` | `Student.count` |
| **Static method** | `static int square(int n)` | `MathUtil.square(7)` |
| **Static block** | `static { … }` | runs by itself, once, when the class is loaded |
| **Static nested class** | `static class Node { … }` | `new Outer.Node()` — no outer object needed |

### Rules for `static`

| Rule | Detail |
|---|---|
| **Inside a static method** | only static members can be used directly — instance members need an object |
| **`this` and `super`** | not allowed in a static method |
| **`main`** | is `static` so that the JVM can start the program without creating an object |
| **Default values** | static fields get the same defaults as other fields (`0`, `false`, `null`) |
| **Through an object** | `obj.count` compiles but is misleading — write `Student.count` |
| **`abstract` and `static`** | cannot be combined — a static method cannot be abstract |
| **Overriding** | static methods are hidden, not overridden |

### `final` in every place

| Where | Example | Rule |
|---|---|---|
| **Local variable** | `final int max = 100;` | assigned once — `max = 200;` is a compile error |
| **Parameter** | `void f(final int n)` | cannot be reassigned inside the method |
| **Field with a value** | `final int LIMIT = 10;` | fixed at the declaration |
| **Blank final field** | `final int id;` | must be assigned exactly once — in **every** constructor |
| **Constant** | `static final double PI = 3.14159;` | one shared, unchangeable value |
| **Reference variable** | `final int[] a = {1, 2};` | the variable cannot change — the array contents can |
| **Method** | `final String greet() { … }` | cannot be overridden |
| **Class** | `final class MathUtil { … }` | cannot be extended |
| **Effectively final** | a local variable that is never reassigned | can be used inside lambdas and inner classes (Java 8) |

### Typical uses

| Use | Example |
|---|---|
| **Count the objects** | `static int count;` increased in the constructor |
| **Give every object a unique id** | `private static int nextId = 1;` · `this.id = nextId++;` |
| **Constants** | `public static final int MAX_SIZE = 100;` |
| **Utility class** | `final class MathUtil { private MathUtil() { } static int square(int n) { … } }` |
| **One-time setup of static data** | a `static { … }` block that fills a lookup table |
| **Factory method** | `static Student of(String name)` |
| **Entry point** | `public static void main(String[] args)` |

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| Data shared by all objects — a counter, a next id | **`static` field** | shared changeable state can cause bugs and is hard to test |
| A helper that needs no object data | **`static` method** | cannot be overridden and cannot use `this` |
| A constant | **`static final`** in `UPPER_CASE` | the value must not be a changeable object |
| A value set once per object | **`final` field** assigned in the constructor | every constructor must assign it |
| Prevent a method from being changed in subclasses | **`final` method** | it also blocks legitimate customization |
| Prevent a class from being extended — immutability, security | **`final` class** | nobody can subclass it, not even for testing |
| One-time setup of static data | **`static` block** | an exception inside it makes the class unusable |
| A parameter that must not be reassigned | **`final` parameter** | optional — a style choice |

## 🎲 Example

**Problem:** count how many `Student` objects exist, give every student a **unique, unchangeable id**, keep the school name as a **constant**, and offer a `isValidMark` check that works **without an object**.

**Dry run — step by step**

| Step | Code | Result |
|---|---|---|
| 1 | the class `Student` is loaded | `count = 0`, `nextId = 1`, `SCHOOL = "Green Valley"` — once |
| 2 | `new Student("Asha")` | `name = "Asha"`, `id = 1` (`nextId` becomes `2`), `count = 1` |
| 3 | `new Student("Ravi")` | `name = "Ravi"`, `id = 2` (`nextId` becomes `3`), `count = 2` |
| 4 | `new Student("Meera")` | `name = "Meera"`, `id = 3`, `count = 3` |
| 5 | `Student.count` | `3` — one value for all students |
| 6 | `a.name`, `b.name` | `"Asha"`, `"Ravi"` — one per object |
| 7 | `Student.isValidMark(85)` | `true` — called on the class, no object needed |

✅ `static` fields hold what the **whole class** shares (`count`, `nextId`, `SCHOOL`), `final` fields hold what must stay **unchanged** for one object (`name`, `id`), and a `static` method works without any object.

## 💻 Code

> Save it as `StaticFinalDemo.java`, then run `javac StaticFinalDemo.java` followed by `java StaticFinalDemo`.

```java
import java.util.Arrays;

public class StaticFinalDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    public static void main(String[] args) {

        // ----- static: ONE shared copy, versus one copy per object -----
        Student a = new Student("Asha");
        Student b = new Student("Ravi");
        Student c = new Student("Meera");
        show("a.name / b.name (per object)", a.name + " / " + b.name);
        show("Student.count (shared)", Student.count);
        show("ids (a, b, c)", a.getId() + ", " + b.getId() + ", " + c.getId());
        show("Student.SCHOOL (constant)", Student.SCHOOL);
        show("isValidMark(85) / (120)", Student.isValidMark(85) + " / " + Student.isValidMark(120));
        show("Student.table (static block)", Arrays.toString(Student.table));
        show("a.count (same shared value)", a.count);                   // legal, but misleading: use Student.count

        // ----- When do the static parts run? -----
        System.out.println("--- first object of InitDemo");
        new InitDemo();
        System.out.println("--- second object of InitDemo");
        new InitDemo();

        // ----- final variables -----
        final int max = 100;
        // max = 200;                                   // compile error: cannot assign a value to final variable max
        show("final max", max);
        final int[] fixed = {1, 2, 3};
        fixed[0] = 99;                                  // allowed: the ARRAY changes, the variable still points to it
        // fixed = new int[3];                          // compile error: the variable itself is final
        show("final array content", Arrays.toString(fixed));
        final StringBuilder text = new StringBuilder("Hi");
        text.append("!");
        show("final StringBuilder", text);

        // ----- final method and final class -----
        Base base = new Child();
        show("final method greet()", base.greet());     // Child cannot override it, it inherits it
        show("String is a final class", java.lang.reflect.Modifier.isFinal(String.class.getModifiers()));

        // ----- A utility class: only static methods, no objects -----
        show("MathUtil.square(7)", MathUtil.square(7));
    }
}

class Student {
    static final String SCHOOL = "Green Valley";        // a constant: static + final, UPPER_CASE
    static int count = 0;                               // ONE copy, shared by every Student
    private static int nextId = 1;                      // one shared counter for the ids
    static final int[] table = new int[5];

    static {                                            // static block: runs ONCE, when the class is loaded
        for (int i = 0; i < table.length; i++) {
            table[i] = i * i;
        }
    }

    final String name;                                  // blank final: assigned once, in the constructor
    private final int id;

    Student(String name) {
        this.name = name;
        this.id = nextId++;                             // every object gets the next id
        count++;
    }

    int getId() {
        return id;
    }

    static boolean isValidMark(int mark) {              // static method: needs no object, has no "this"
        return mark >= 0 && mark <= 100;
    }
}

class InitDemo {
    static int a = log("static field a");
    static {
        log("static block 1");
    }
    static int b = log("static field b");
    static {
        log("static block 2");
    }

    int x = log("instance field x");
    {
        log("instance block");
    }

    InitDemo() {
        log("constructor");
    }

    static int log(String message) {
        System.out.println("  " + message);
        return 0;
    }
}

class Base {
    final String greet() {                              // final method: no subclass may override it
        return "Hello from Base";
    }
}

class Child extends Base {
    // String greet() { ... }                           // compile error: greet() in Child cannot override greet() in Base
}

final class MathUtil {                                  // final class: nobody can extend it
    private MathUtil() { }                              // private constructor: nobody can create an object

    static int square(int n) {
        return n * n;
    }
}
```

**Output**

```text
a.name / b.name (per object)  : Asha / Ravi
Student.count (shared)        : 3
ids (a, b, c)                 : 1, 2, 3
Student.SCHOOL (constant)     : Green Valley
isValidMark(85) / (120)       : true / false
Student.table (static block)  : [0, 1, 4, 9, 16]
a.count (same shared value)   : 3
--- first object of InitDemo
  static field a
  static block 1
  static field b
  static block 2
  instance field x
  instance block
  constructor
--- second object of InitDemo
  instance field x
  instance block
  constructor
final max                     : 100
final array content           : [99, 2, 3]
final StringBuilder           : Hi!
final method greet()          : Hello from Base
String is a final class       : true
MathUtil.square(7)            : 49
```

> [!NOTE]
> Look at three things: `Student.count` is `3` for all three students, while `name` differs per object; the `InitDemo` output shows that the **static** field and block lines appear **once** — in the order written — while the instance lines appear for **every** object; and the `final` array changed to `[99, 2, 3]`, because `final` fixed the variable, not the contents of the array.

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | using an instance field or method inside a `static` method (for example `main`) | "non-static variable name cannot be referenced from a static context" — no object exists | create an object, or make the member `static` |
| 2 | thinking a `final` reference makes the object unchangeable | `final List<String> names` can still be filled with `add(...)` | make the class immutable, or use an unmodifiable collection |
| 3 | reassigning a `final` variable or parameter | compile error "cannot assign a value to final variable" | assign it once — or drop `final` if it has to change |
| 4 | overriding a `final` method or extending a `final` class | compile error "cannot override … overridden method is final" · "cannot inherit from final …" | do not override it — or remove `final` from the original |
| 5 | a `final` field that a constructor forgets to assign | "variable id might not have been initialized" | assign it in **every** constructor, or at its declaration |
| 6 | making a field `static` by accident, or keeping changeable state in `static` fields | all objects share one value, and the program becomes hard to test | `static` only for what really belongs to the whole class |

## 🎤 Interview Questions

<details>
<summary><b>1. What does the <code>static</code> keyword mean, and what is the difference between a static and an instance variable?</b></summary>

`static` makes a member belong to the **class**. A static variable has **one copy**, shared by all objects, and is reached as `ClassName.variable`; an instance variable has **one copy per object**. Static variables are created when the class is loaded, instance variables when an object is created.

</details>

<details>
<summary><b>2. Why is <code>main</code> declared <code>static</code>?</b></summary>

The JVM must start the program **before any object exists**. A `static` method belongs to the class, so the JVM can call it as `ClassName.main(args)` without creating an object first.

</details>

<details>
<summary><b>3. Can a static method be overridden? Can it use non-static members?</b></summary>

A static method cannot be **overridden** — a subclass that declares the same static method only **hides** it, and the version that runs is chosen by the variable's type at compile time. A static method also cannot use instance fields or methods directly, because it does not belong to an object; it can use them only through an object reference you give it.

</details>

<details>
<summary><b>4. What is a static block and when does it run?</b></summary>

A `static { … }` block is code that runs **once**, when the class is first loaded — before any object is created and before `main` for the starting class. Static fields and static blocks run in the order they are written. It is used for one-time setup of static data, such as filling a lookup table.

</details>

<details>
<summary><b>5. What does <code>final</code> do on a variable, a method and a class?</b></summary>

On a **variable** it can be assigned only once (a constant). On a **method** it cannot be overridden by a subclass. On a **class** it cannot be extended — `String`, `Integer` and the other wrapper classes are `final`. A `final` reference variable cannot point to another object, but the object itself can still be changed.

</details>

<details>
<summary><b>6. What is the difference between <code>final</code>, <code>finally</code> and <code>finalize</code>?</b></summary>

`final` is a modifier that prevents change, override or inheritance. `finally` is a block after `try / catch` that runs whether or not an exception occurred. `finalize()` was a method the garbage collector called before freeing an object — it is deprecated and should not be used.

</details>

<details>
<summary><b>7. Is a <code>final</code> object immutable? How do you make a class immutable?</b></summary>

No. `final` only stops the **variable** from being reassigned. To make a class immutable: declare the class `final`, make all fields `private final`, set them in the constructor, provide no setters, and return copies of any mutable fields. `String` is built this way.

</details>

<details>
<summary><b>8. What is the difference between <code>static</code>, <code>final</code> and <code>static final</code>?</b></summary>

| Modifier | Meaning | Example |
|---|---|---|
| `static` | belongs to the class — one shared copy | `static int count;` |
| `final` | cannot be changed after it is set — per object | `final int id;` |
| `static final` | one shared copy that can never change — a constant | `static final double PI = 3.14159;` |

</details>

## 🏁 Summary

- **`static`** means "belongs to the class": one shared copy, reached through the class name; a static method has no `this` and cannot use instance members directly.
- Static fields and `static { }` blocks run **once**, when the class is loaded; instance fields and blocks run for **every** object.
- **`final`** means "cannot be changed": a variable is assigned once, a method cannot be overridden, a class cannot be extended.
- A **`final` reference** cannot point elsewhere, but the object it points to can still change.
- **`static final`** makes a constant, written in `UPPER_CASE`; a **`final` field** must be assigned in every constructor.
- Use `static` only for what truly belongs to the whole class — shared changeable state is a common source of bugs.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Shared by all objects | `static int count;` → `Student.count` |
| Method without an object | `static boolean isValidMark(int m)` → `Student.isValidMark(85)` |
| Run something once at class loading | `static { … }` |
| A constant | `static final double PI = 3.14159;` |
| Set once per object | `final int id;` assigned in every constructor |
| Stop overriding / stop extending | `final void greet()` · `final class MathUtil` |
| `final` and objects | the variable is locked — the object can still change |
| Static and instance | a static method cannot use instance members without an object |
| Why `main` is `static` | the JVM calls it before any object exists |

> [!IMPORTANT]
> **Ask "whose is it?" and "may it change?":** if the whole class shares it, it is `static`; if it must never change, it is `final` — and remember that `final` locks the variable, not the object behind it.
