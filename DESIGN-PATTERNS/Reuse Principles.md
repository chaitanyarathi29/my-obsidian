---
tags: [design-patterns, introduction, oop, principles]
source: "GoF — Design Patterns, Ch. 1: Class vs Interface Inheritance / Program to an Interface / Putting Reuse Mechanisms to Work"
---
# Reuse Principles

> Running example: **a phone charger**

## Class vs Type

- **Type (interface)** = *what it can do*. "Can charge a phone."
- **Class** = *how it's built inside*. Wires, chip, brand.

Two chargers from different brands = different **classes**, same **type**. The phone only cares about the type.

## Class inheritance vs Interface inheritance

| | You get | Charger example |
|---|---|---|
| **Class inheritance** | Parent's **code** → reuse | New model reuses old model's circuit |
| **Interface inheritance** (subtyping) | Parent's **promise** → swappable | Any USB-C charger fits the phone |

Languages often mix them. Keep them separate in your head: many patterns need only the *swappable* part (e.g. [[Chain of Responsibility]]: handlers share a type, not code).

## Principle #1: Program to an interface, not an implementation

The phone is designed for "a USB-C charger", not "Samsung model X123".

```java
List<String> names = new ArrayList<>();   // code only knows "List"
```

- Clients don't know the specific class, only what it can do
- Swap implementations without breaking anything
- Creational patterns exist to hide the one place you must write `new ConcreteClass()`

## Principle #2: Favor composition over inheritance

| | Inheritance (IS-A) | Composition (HAS-A) |
|---|---|---|
| Charger example | Built-in, non-removable cable | Charging port, plug in any charger |
| Decided | Compile-time (fixed) | Run-time (swappable) |
| Reuse style | White-box (sees parent's insides) | Black-box (sees only interface) |
| Downside | **Breaks encapsulation**: parent changes break the child | More objects, behavior spread out |

Not "never inherit", but **reach for composition first**.

## Delegation

"I got the job, I pass it to my helper."

- ❌ `Window` **is a** `Rectangle`
- ✅ `Window` **has a** `Rectangle` and asks it for `area()`
- Round window? Swap in a `Circle` at run-time.
- Cost: harder to follow. Use it when it simplifies more than it complicates.
- Heavily used by State, Strategy, Visitor.

## Generics (side note)

`List<Integer>`, `List<String>`: a third reuse technique, fixed at compile-time. None of the 23 patterns rely on it.

## In two lines

> 1. **Depend on what something can do, not how it's built.**
> 2. **Plug things in rather than building them in.**

---
Back to [[DESIGN PATTERNS]] · Prev: [[Specifying Object Implementations]] · Next: [[Designing for Change]]
