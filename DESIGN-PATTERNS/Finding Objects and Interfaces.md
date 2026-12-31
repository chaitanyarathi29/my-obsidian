---
tags: [design-patterns, introduction, oop]
source: "GoF — Design Patterns, Ch. 1: Finding Appropriate Objects / Granularity / Interfaces"
---
# Finding Objects & Interfaces

## Finding Appropriate Objects

An **object** = data + the methods that operate on that data.
- Only way to make it act: send it a **request** (call a method)
- Only way to change its data: through its methods → that's **encapsulation**

**The hard part:** deciding what the objects should be. No single right method.

> Key insight: modeling only the real world gives you a design that fits today but breaks tomorrow. Flexible designs need objects that **don't exist in the real world** (e.g. "a strategy for calculating discount", "a state of a workflow").

Design patterns help you find these **hidden, less-obvious abstractions**.

## Determining Object Granularity

Objects can be tiny (a character) or huge (a whole subsystem). Patterns help at both ends:
- Wrap an entire subsystem behind one object → **Facade**
- Handle millions of tiny objects cheaply → **Flyweight**
- Some objects have one job: creating other objects (Abstract Factory, Builder) or carrying a request (Command, Visitor)

> Objects don't have to be "things". Sometimes an object is just **a job**.

## Specifying Object Interfaces

| Term | Meaning |
|---|---|
| **Signature** | method name + parameters + return type |
| **Interface** | all signatures an object offers — everything you can ask it to do |
| **Type** | a name for an interface (e.g. "Window") |
| **Subtype** | a type whose interface includes another's (inherits the interface) |

**Dynamic binding:** which implementation runs is decided at run-time, not compile-time.

**Polymorphism:** swap any object that has the correct interface — the calling code doesn't change. Keeps objects **decoupled**.

> Depend on the **interface**, not the **implementation**.

Patterns also tell you:
- What *should* go in an interface
- What *shouldn't* (Memento: two interfaces — limited for outsiders, full for the owner)
- When two classes *must* share an interface (Decorator must look identical to the object it wraps)

---
Back to [[DESIGN PATTERNS]] · Next: [[Specifying Object Implementations]]
