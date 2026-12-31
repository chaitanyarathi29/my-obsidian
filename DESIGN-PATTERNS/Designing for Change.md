---
tags: [design-patterns, introduction, principles]
source: "GoF — Design Patterns, Ch. 1: Inheritance vs Parameterized Types / Run-Time vs Compile-Time / Designing for Change"
---
# Designing for Change

## Three ways to reuse behaviour

Problem: a sort routine needs to know *how to compare* items.

| Way | How comparison is supplied | Decided at |
|---|---|---|
| **Inheritance** | Subclass overrides `compare()` (Template Method) | Compile-time |
| **Composition** | Pass in a comparer object (Strategy) | **Run-time** (swappable) |
| **Generics** | Compare function as a type/template parameter | Compile-time |

Only composition can change while the program runs. (Java: `list.sort(comparator)`.) None of the 23 patterns rely on generics.

## Run-time vs Compile-time structure

- **Code (compile-time):** classes in a fixed family tree. Frozen.
- **Running program (run-time):** a changing web of objects talking to each other.

> Like a biology textbook's classification (code) vs a living forest (run-time).

| | **Aggregation** (owns) | **Acquaintance** (knows / uses) |
|---|---|---|
| Meaning | "A is made of B" | "A uses B" |
| Lifetime | Live and die together | Independent |
| Example | Car owns its engine | Driver knows a petrol pump |
| Coupling | Tight, permanent | Loose, often temporary |

In code both look the same (a reference variable). The difference is **intent**. So code alone doesn't reveal how a system runs. Knowing patterns lets you recognize the run-time shape (e.g. Observer, [[Chain of Responsibility]]).

## 8 common causes of redesign

Each pattern lets **one aspect vary independently**, protecting against one kind of change.

| # | Symptom | In plain words | Patterns |
|---|---|---|---|
| 1 | Creating objects by naming a class | `new SamsungCharger()` everywhere | Abstract Factory, Factory Method, Prototype |
| 2 | Hard-coded operations | One fixed way to handle a request | Chain of Responsibility, Command |
| 3 | Platform dependence | Tied to one OS / API | Abstract Factory, Bridge |
| 4 | Knowing an object's insides | Clients break when internals change | Abstract Factory, Bridge, Memento, Proxy |
| 5 | Algorithm dependence | Algorithm changes → users change | Builder, Iterator, Strategy, Template Method, Visitor |
| 6 | Tight coupling | Can't change one class without ten others | Abstract Factory, Bridge, CoR, Command, Facade, Mediator, Observer |
| 7 | Extending by subclassing | Class explosion | Bridge, CoR, Composite, Decorator, Observer, Strategy |
| 8 | Can't edit a class | No source / too risky | Adapter, Decorator, Visitor |

Most symptoms trace back to the two [[Reuse Principles]]:
- #1, #3, #4 → *program to an interface*
- #6, #7 → *favor composition over inheritance*

> **Class explosion example (#7):** `CoffeeWithMilk`, `CoffeeWithSugar`, `CoffeeWithMilkAndSugar`... vs wrapping: `Milk(Sugar(Coffee))`, any combo, no new classes (Decorator).

> **Tip:** Revisit this table after learning a few patterns. It's the book's best "when to use what" guide.

---
Back to [[DESIGN PATTERNS]] · Prev: [[Reuse Principles]] · Next: [[Applications, Toolkits and Frameworks]]
