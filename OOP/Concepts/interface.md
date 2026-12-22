<a id="readme-top"></a>

# Interface

> **An interface is a contract: it lists what a class must be able to do — and leaves the "how" to the classes that sign it.**

![Language](https://img.shields.io/badge/Language-Java-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Interface-blue)
![Level](https://img.shields.io/badge/Level-Beginner_to_Intermediate-green)

| Quick Facts | Details |
|---|---|
| **Category** | OOP — contracts and loose coupling |
| **Prerequisites** | Class and object, inheritance, polymorphism, abstraction |
| **Key keywords** | `interface` · `implements` · `extends` · `default` · `static` · `@FunctionalInterface` |
| **Works with** | Java 8 and above (`private` interface methods need Java 9+) |
| **At a glance** | a class can implement many interfaces · methods are `public abstract` · fields are `public static final` · depend on the interface, not on the class |

## 🔰 Table of Contents

| Level | Sections |
|---|---|
| 🟢 **Level 1 — Understand** | [Definition](#-definition) · [Key Points](#-key-points) · [How It Works](#-how-it-works) |
| 🟡 **Level 2 — Use It** | [Syntax & Variations](#-syntax--variations) · [When to Use](#-when-to-use) · [Example](#-example) · [Code](#-code) |
| 🔴 **Level 3 — Wrap-up** | [Common Mistakes](#-common-mistakes) · [Interview Questions](#-interview-questions) · [Summary](#-summary) |

## 📍 Definition

An **interface** is a reference type that declares **what** a class can do — a list of method signatures — without saying **how**. A class that **`implements`** the interface promises to provide every one of those methods. The interface is the **contract**; each implementing class is one way of keeping it.

An interface cannot be instantiated and holds no per-object state. It can contain **abstract methods** (the contract), **constants**, **`default` methods** and **`static` methods** (both since Java 8). Because a class may implement **many** interfaces, interfaces are how Java gives a class several "types" at once.

| Term | Meaning | Example |
|---|---|---|
| **Interface** | A contract of methods that classes can sign | `interface PaymentMethod { … }` |
| **Implementing class** | A class that provides the methods of an interface | `class UpiPayment implements PaymentMethod` |
| **Contract** | The set of methods every implementing class must offer | `name()` and `pay(int)` |
| **Abstract method** | A method signature without a body — implicitly `public abstract` | `String pay(int amount);` |
| **Constant** | An interface field — implicitly `public static final` | `int MAX_AMOUNT = 100000;` |
| **Default method** | A method with a body that implementing classes inherit | `default String receipt(int a) { … }` |
| **Static method** | A helper that belongs to the interface itself | `PaymentMethod.isValidAmount(500)` |
| **Functional interface** | An interface with exactly **one** abstract method | `Runnable`, `Comparator<T>` |
| **Marker interface** | An interface with **no** methods that only tags a class | `Serializable` |
| **Programming to an interface** | Declaring variables and parameters with the interface type | `List<String> list = new ArrayList<>();` |

**Class, abstract class and interface at a glance**

| Feature | Class | Abstract class | Interface |
|---|---|---|---|
| **Create objects with `new`** | yes | no | no |
| **Instance fields (state)** | yes | yes | no — constants only |
| **Constructors** | yes | yes | no |
| **How many can you extend or implement?** | `extends` one | `extends` one | `implements` **many** |
| **Method bodies** | yes | some | only `default`, `static` (and `private`) |

> [!TIP]
> **Real-life analogy:** a USB port. The standard says "a plug must have this shape and these signals" — it does not say what the device is. A laptop that depends only on the **standard** works with a keyboard, a pen drive or a phone charger, including devices that have not been invented yet. The laptop is the code that uses the interface; every device is an implementing class.

## 📌 Key Points

1. **`interface` declares, `implements` signs** — and one class can implement several interfaces: `class Report implements Printable, Savable`.
2. **Methods are `public abstract` automatically** — so every implementing method must be declared `public`.
3. **Fields are `public static final`** — an interface can only hold constants, never per-object state.
4. **Java 8 added `default` and `static` methods** — a default method has a body that every implementing class inherits (and may override); a static method is called through the interface name and is not inherited. Java 9 added `private` methods.
5. **An interface can extend one or more interfaces** — `interface Pet extends Animal`; a class implementing `Pet` must provide the methods of both.
6. **You cannot create an interface object** — `new PaymentMethod()` does not compile; but a **variable** may have the interface type and hold any implementing object.
7. **A default-method clash must be resolved** — if two interfaces offer the same default method, the class overrides it and chooses with `Walker.super.move()`.
8. **Program to the interface** — declare variables, parameters and return types with the interface type, so the code keeps working when the implementation changes.

> [!IMPORTANT]
> **Depend on the interface, not on the class.** `List<String> list = new ArrayList<>();` can later become a `LinkedList` by changing one word, and `checkout(PaymentMethod m, …)` works for a payment method written next year. Every time you write a class name in a declaration where an interface would do, you tie your code to one implementation.

## ⚙️ How It Works

### One contract, many implementations

```mermaid
classDiagram
    class PaymentMethod {
        <<interface>>
        +name() String
        +pay(int amount) String
        +receipt(int amount) String
    }
    PaymentMethod <|.. UpiPayment
    PaymentMethod <|.. CardPayment
    PaymentMethod <|.. CashPayment
```

The calling code knows only `PaymentMethod`; which class stands behind it is decided when the program runs:

```text
PaymentMethod m = new UpiPayment();
m.pay(500);

Step 1  compile time   the compiler checks that PaymentMethod has pay(int)         → the call compiles
Step 2  run time       the JVM looks at the REAL object: it is a UpiPayment
Step 3  dispatch       UpiPayment.pay(500) runs                                    → "Paid 500 via UPI"
```

### Which method runs when defaults are involved?

| Situation | What Java does |
|---|---|
| The class (or its superclass) declares the method | **the class wins** — its version runs |
| Only one interface offers a `default` version | that default runs |
| One interface extends another and both offer a default | the **more specific** interface's default runs |
| Two **unrelated** interfaces offer the same default | **compile error** until the class overrides the method and chooses: `Walker.super.move()` |

### Why a class can implement many interfaces but extend only one class

```text
class Duck extends Bird implements Walker, Swimmer      ← one parent class, any number of interfaces

An interface adds a TYPE, not state — so there is nothing to clash: no duplicate fields, no constructor order.
Only default methods can clash, and then the class must decide (see the table above).
```

> [!NOTE]
> The basics — abstract classes versus interfaces and a first look at default and static methods — are in abstraction.md; run-time method selection is explained in polymorphism.md. Lambdas, which implement functional interfaces, get their own file later (lambda-expressions.md), and the interfaces of the collections framework — `List`, `Set`, `Map` — in the Collections folder.

## 🔄 Syntax & Variations

### Declaring and implementing

```java
interface PaymentMethod {
    int MAX_AMOUNT = 100000;                        // constant: public static final

    String name();                                  // abstract: public abstract
    String pay(int amount);

    default String receipt(int amount) {            // default method: has a body
        return "Receipt: " + amount + " paid by " + name();
    }

    static boolean isValidAmount(int amount) {      // static method: PaymentMethod.isValidAmount(500)
        return amount > 0 && amount <= MAX_AMOUNT;
    }
}

class UpiPayment implements PaymentMethod {
    public String name() { return "UPI"; }          // must be public
    public String pay(int amount) { return "Paid " + amount + " via UPI"; }
}
```

### What an interface can contain

| Member | Written as | Implicit modifiers | Note |
|---|---|---|---|
| **Abstract method** | `String pay(int amount);` | `public abstract` | the contract — implementing classes must define it as `public` |
| **Constant** | `int MAX_AMOUNT = 100000;` | `public static final` | must be given a value; cannot be changed |
| **`default` method** | `default String receipt(int a) { … }` | `public` | has a body; inherited; may be overridden |
| **`static` method** | `static boolean isValidAmount(int a) { … }` | `public` | called as `PaymentMethod.isValidAmount(…)`; not inherited |
| **`private` method** (Java 9+) | `private void helper() { … }` | `private` | a helper shared by default methods |
| **Constructor · instance field** | — not allowed | — | an interface holds no per-object state |

### Implementing several interfaces

```java
interface Printable { String print(); }
interface Savable { String save(); }

class Report implements Printable, Savable {        // a class can sign many contracts
    public String print() { return "printing"; }
    public String save() { return "saving"; }
}

Printable p = new Report();                         // the same object seen as Printable ...
Savable s = new Report();                           // ... or as Savable
```

### Interface inheritance

```java
interface Animal { String sound(); }
interface Pet extends Animal { String owner(); }    // an interface can extend one or more interfaces

class Dog implements Pet {                          // must implement sound() AND owner()
    public String sound() { return "Woof"; }
    public String owner() { return "Asha"; }
}
```

### Resolving a default-method clash

```java
interface Walker  { default String move() { return "walking"; } }
interface Swimmer { default String move() { return "swimming"; } }

class Duck implements Walker, Swimmer {
    public String move() {                          // without this override: compile error
        return Walker.super.move() + " and " + Swimmer.super.move();
    }
}
```

### Functional interfaces and lambdas

```java
@FunctionalInterface
interface Operation { int apply(int a, int b); }    // exactly ONE abstract method

Operation add = (a, b) -> a + b;                    // a lambda implements it
Operation subtract = new Operation() {              // the older way: an anonymous class
    public int apply(int a, int b) { return a - b; }
};
```

### Well-known interfaces of the JDK

| Interface | Its contract | Implemented by |
|---|---|---|
| **`Comparable<T>`** | `compareTo(T other)` — a natural order | `String`, `Integer`, your own classes |
| **`Comparator<T>`** | `compare(T a, T b)` — a custom order | lambdas and small classes |
| **`Runnable`** | `run()` — a task | threads, lambdas |
| **`Iterable<T>`** | `iterator()` — can be walked by a for-each loop | every collection |
| **`List` · `Set` · `Map` · `Queue`** | the collection operations | `ArrayList`, `HashSet`, `HashMap`, … |
| **`CharSequence`** | `length()` · `charAt(i)` | `String`, `StringBuilder` |
| **`Serializable` · `Cloneable`** | no methods — **marker** interfaces | many classes |

## 🎯 When to Use

| Need | Use | Watch out |
|---|---|---|
| A capability shared by **unrelated** classes — `Comparable`, `Printable` | **an interface** | it carries no state or constructor |
| Several interchangeable implementations — payment methods, sorting rules | **an interface + polymorphism** | callers must use the interface type, not the class |
| One class that plays several roles | **implement several interfaces** | a clash of default methods must be resolved |
| Add a method to an existing interface without breaking its implementers | **a `default` method** | two unrelated defaults with one name clash |
| Related classes that share fields or code | **an abstract class** instead | a class can extend only one |
| A short piece of behavior passed as an argument | **a functional interface + a lambda** | it needs exactly one abstract method |
| Code that is easy to test and to change | **program to the interface** | a different class can replace the real one in a test |
| Only a bundle of constants | **a `final` class** with `static final` fields | a "constant interface" is considered poor design |

## 🎲 Example

**Problem:** an online shop must accept **UPI**, **card** and **cash** payments — and tomorrow possibly a wallet. Write the `checkout` code once, so that adding a new payment method does **not** change it.

**Dry run — step by step**

| Step | Code | Result |
|---|---|---|
| 1 | `PaymentMethod m = new UpiPayment();` | the variable has the **interface** type, the object is a `UpiPayment` |
| 2 | `checkout(m, 500)` → `method.pay(500)` | compile time: `PaymentMethod` has `pay`; run time: `UpiPayment.pay` → `"Paid 500 via UPI"` |
| 3 | the same `checkout` with a `CardPayment` | `"Paid 500 + fee 10 via Card"` — no change in `checkout` |
| 4 | `m.receipt(500)` for UPI | the `default` method of the interface → `"Receipt: 500 paid by UPI"` |
| 5 | `receipt(500)` for the card | `CardPayment` **overrides** the default → `"Card receipt: 500 (fee included)"` |
| 6 | tomorrow: `class WalletPayment implements PaymentMethod` | `checkout` works with it **unchanged** |

✅ The calling code depends on the **contract** only. New implementations plug in without editing it — the main reason interfaces exist.

## 💻 Code

> Save it as `InterfaceDemo.java`, then run `javac InterfaceDemo.java` followed by `java InterfaceDemo`.

```java
import java.io.Serializable;
import java.util.ArrayList;
import java.util.List;

public class InterfaceDemo {

    // Helper: prints "label : value" in neat columns
    static void show(String label, Object value) {
        System.out.printf("%-30s: %s%n", label, value);
    }

    // This method knows ONLY the contract: it works for every present and future PaymentMethod
    static String checkout(PaymentMethod method, int amount) {
        return method.pay(amount);
    }

    public static void main(String[] args) {

        // ----- One contract, several implementations -----
        PaymentMethod[] methods = { new UpiPayment(), new CardPayment(), new CashPayment() };
        for (PaymentMethod m : methods) {
            show("checkout via " + m.name(), checkout(m, 500));
        }

        // ----- default method: inherited, and it may be overridden -----
        show("UPI receipt (default)", methods[0].receipt(500));
        show("Card receipt (overridden)", methods[1].receipt(500));

        // ----- static method and constant: reached through the interface name -----
        show("isValidAmount(0) / (500)", PaymentMethod.isValidAmount(0) + " / " + PaymentMethod.isValidAmount(500));
        show("PaymentMethod.MAX_AMOUNT", PaymentMethod.MAX_AMOUNT);
        // PaymentMethod.MAX_AMOUNT = 5;                // compile error: cannot assign a value to static final variable
        // new PaymentMethod();                         // compile error: PaymentMethod is abstract; cannot be instantiated

        // ----- A class can implement several interfaces -----
        Report report = new Report();
        Printable printable = report;                   // the same object seen through different "types"
        Savable savable = report;
        show("as Printable / as Savable", printable.print() + " / " + savable.save());
        show("report instanceof Printable", report instanceof Printable);

        // ----- An interface can extend other interfaces -----
        Pet dog = new Dog();
        show("Pet: sound() / owner()", dog.sound() + " / " + dog.owner());
        Animal animal = dog;                            // a Pet is an Animal
        show("as Animal: sound()", animal.sound());

        // ----- Two interfaces with the same default method: the class must choose -----
        show("Duck.move()", new Duck().move());

        // ----- A functional interface: one abstract method, implemented by a lambda -----
        Operation add = (a, b) -> a + b;
        Operation multiply = (a, b) -> a * b;
        Operation subtract = new Operation() {          // the older way: an anonymous class
            public int apply(int a, int b) {
                return a - b;
            }
        };
        show("add / multiply / subtract", add.apply(3, 4) + " / " + multiply.apply(3, 4) + " / " + subtract.apply(3, 4));

        // ----- A marker interface: no methods, it only tags the class -----
        show("Tag is Serializable?", new Tag() instanceof Serializable);

        // ----- Program to the interface: the variable has the interface type -----
        List<String> names = new ArrayList<>();         // List is an interface, ArrayList is the class
        names.add("Asha");
        show("List<String> object is a", names.getClass().getSimpleName());
    }
}

interface PaymentMethod {
    int MAX_AMOUNT = 100000;                            // a constant: public static final

    String name();                                      // abstract: public abstract
    String pay(int amount);

    default String receipt(int amount) {                // default method (Java 8): has a body
        return "Receipt: " + amount + " paid by " + name();
    }

    static boolean isValidAmount(int amount) {          // static method (Java 8)
        return amount > 0 && amount <= MAX_AMOUNT;
    }
}

class UpiPayment implements PaymentMethod {
    public String name() { return "UPI"; }              // must be public

    public String pay(int amount) { return "Paid " + amount + " via UPI"; }
}

class CardPayment implements PaymentMethod {
    public String name() { return "Card"; }

    public String pay(int amount) { return "Paid " + amount + " + fee " + (amount / 50) + " via Card"; }

    @Override
    public String receipt(int amount) { return "Card receipt: " + amount + " (fee included)"; }
}

class CashPayment implements PaymentMethod {
    public String name() { return "Cash"; }

    public String pay(int amount) { return "Paid " + amount + " in cash"; }
}

interface Printable {
    String print();
}

interface Savable {
    String save();
}

class Report implements Printable, Savable {            // one class, two interfaces
    public String print() { return "printing"; }

    public String save() { return "saving"; }
}

interface Animal {
    String sound();
}

interface Pet extends Animal {                          // an interface extends an interface
    String owner();
}

class Dog implements Pet {                              // must implement BOTH sound() and owner()
    public String sound() { return "Woof"; }

    public String owner() { return "Asha"; }
}

interface Walker {
    default String move() { return "walking"; }
}

interface Swimmer {
    default String move() { return "swimming"; }
}

class Duck implements Walker, Swimmer {
    public String move() {                              // the same default in two interfaces: choose explicitly
        return Walker.super.move() + " and " + Swimmer.super.move();
    }
}

@FunctionalInterface
interface Operation {
    int apply(int a, int b);                            // exactly one abstract method
}

class Tag implements Serializable { }                   // Serializable has no methods: a marker interface
```

**Output**

```text
checkout via UPI              : Paid 500 via UPI
checkout via Card             : Paid 500 + fee 10 via Card
checkout via Cash             : Paid 500 in cash
UPI receipt (default)         : Receipt: 500 paid by UPI
Card receipt (overridden)     : Card receipt: 500 (fee included)
isValidAmount(0) / (500)      : false / true
PaymentMethod.MAX_AMOUNT      : 100000
as Printable / as Savable     : printing / saving
report instanceof Printable   : true
Pet: sound() / owner()        : Woof / Asha
as Animal: sound()            : Woof
Duck.move()                   : walking and swimming
add / multiply / subtract     : 7 / 12 / -1
Tag is Serializable?          : true
List<String> object is a      : ArrayList
```

> [!NOTE]
> The first three lines show the point of the whole topic: one `checkout` method served three different classes. `UPI receipt` comes from the `default` method, `Card receipt` from an override of it. `Duck.move()` shows the clash of two defaults, resolved with `Walker.super.move()` and `Swimmer.super.move()`. And the last line proves that `List<String>` is only the **interface type** — the object behind it is an `ArrayList`.

## 🚨 Common Mistakes

| # | Mistake | Why it is a problem | Fix |
|---|---|---|---|
| 1 | implementing an interface method without `public` (`String pay(int a) { … }`) | interface methods are `public`, and an override cannot reduce access → "attempting to assign weaker access privileges; was public" | write `public String pay(int a)` |
| 2 | not implementing every abstract method | "C is not abstract and does not override abstract method g() in P" | implement all of them, or declare the class `abstract` |
| 3 | `new PaymentMethod()` | an interface cannot be instantiated → "PaymentMethod is abstract; cannot be instantiated" | create an implementing class — or a lambda or anonymous class for a functional interface |
| 4 | `PaymentMethod.MAX_AMOUNT = 5;` | interface fields are `static final` → "cannot assign a value to static final variable" | an interface holds only constants — keep changing data in a class |
| 5 | two interfaces with the same `default` method and no override | "types W and S are incompatible" | override the method in the class and choose: `W.super.move()` |
| 6 | `ArrayList<String> list = new ArrayList<>();` and `void print(ArrayList<String> list)` | the code is tied to one implementation | `List<String> list = new ArrayList<>();` and `void print(List<String> list)` |

## 🎤 Interview Questions

<details>
<summary><b>1. What is an interface and why do we use it?</b></summary>

An interface is a contract — a list of methods that a class promises to provide — declared with the `interface` keyword and signed with `implements`. We use it to separate **what** from **how**: callers depend on the interface, and the implementation can be replaced. It also lets a class have several types, because a class can implement many interfaces, and it enables polymorphism across unrelated classes.

</details>

<details>
<summary><b>2. Can a class implement multiple interfaces? How does Java avoid the diamond problem?</b></summary>

Yes — `class Report implements Printable, Savable`. The diamond problem comes from inheriting **state and code** from two parents; an interface has no state, so the only possible clash is two `default` methods with the same signature. In that case the compiler forces the class to **override** the method and choose explicitly, for example with `Walker.super.move()`.

</details>

<details>
<summary><b>3. Why were default and static methods added to interfaces in Java 8?</b></summary>

So that interfaces can **evolve without breaking** the classes that already implement them. Adding a normal abstract method to a widely used interface would break every implementer; a `default` method comes with a body, so old classes keep working. That is how methods such as `forEach` were added to collections in Java 8. A `static` method lets an interface hold its own helper methods.

</details>

<details>
<summary><b>4. What is the difference between an interface and an abstract class?</b></summary>

An abstract class can have fields, constructors and any mix of abstract and concrete methods, and a class can extend only **one** of them; an interface has no instance fields or constructors, its methods are public, and a class can implement **many**. Use an abstract class for related classes that share state and code (IS-A), an interface for a capability that unrelated classes can share (CAN-DO). See abstraction.md for the full table.

</details>

<details>
<summary><b>5. What is a functional interface?</b></summary>

An interface with exactly **one abstract method** (it may still have `default` and `static` methods). It can be implemented with a **lambda expression** — `Operation add = (a, b) -> a + b;`. The optional `@FunctionalInterface` annotation makes the compiler check that there is only one abstract method. `Runnable` and `Comparator<T>` are examples.

</details>

<details>
<summary><b>6. What is a marker interface?</b></summary>

An interface with **no methods** that only "tags" a class so that other code can test for it — for example `Serializable` or `Cloneable`. The check is made with `instanceof`. Today annotations are often used for the same purpose.

</details>

<details>
<summary><b>7. Can an interface have a constructor, instance variables or a method body?</b></summary>

No constructor and no instance variables — its fields are always `public static final` constants. A method body is allowed only for `default`, `static` and (since Java 9) `private` methods. An interface can extend other interfaces, but it cannot extend a class.

</details>

<details>
<summary><b>8. What does "program to an interface, not to an implementation" mean?</b></summary>

Declare variables, parameters and return types with the **interface** type — `List<String> list = new ArrayList<>();` — and use the concrete class only where the object is created. The rest of the code then works with any implementation, so you can swap `ArrayList` for `LinkedList`, or a real payment method for a test one, by changing a single line.

</details>

## 🏁 Summary

- An **interface** is a **contract**: it declares what a class can do, and classes **implement** it; it cannot be instantiated and holds no per-object state.
- Its methods are **`public abstract`**, its fields are **`public static final`** constants; since Java 8 it can also have **`default`** and **`static`** methods.
- A class can **implement many** interfaces, and an interface can **extend many** interfaces; a clash of two default methods must be resolved with `X.super.method()`.
- An interface with **one abstract method** is a **functional interface** (lambdas); one with **no** methods is a **marker interface**.
- Variables of the interface type can hold **any implementing object** — so **program to the interface** and the code stays flexible.
- Use an interface for **capabilities and interchangeable implementations**, an abstract class for **related classes that share state**.

### 📝 Cheat Sheet

| Question | Answer |
|---|---|
| Declare / implement | `interface P { … }` · `class C implements P, Q { … }` |
| Interface methods | implicitly `public abstract` — implement them as `public` |
| Interface fields | implicitly `public static final` — constants |
| Since Java 8 | `default` (a body that is inherited) · `static` (called as `P.method()`) |
| Interface extends interface | `interface Pet extends Animal, Other` |
| Default clash | override and choose: `Walker.super.move()` |
| One abstract method | a functional interface — a lambda can implement it |
| No methods | a marker interface — `Serializable`, `Cloneable` |
| Best practice | `List<String> list = new ArrayList<>();` — declare with the interface type |

> [!IMPORTANT]
> **Sign the contract, depend on the contract:** write the interface for **what** must be done, let each class decide **how**, and let the rest of the program talk only to the interface — then every new implementation is a plug-in, not a rewrite.
