---
tags: [design-patterns, introduction, principles]
source: "GoF — Design Patterns, Ch. 1: How to Select / How to Use a Design Pattern"
---
# Selecting and Using Patterns

## How to select a pattern (6 approaches)

| # | Approach | In plain words |
|---|---|---|
| 1 | How patterns solve problems | Reread ch. 1 ideas (objects, granularity, interfaces) |
| 2 | Scan **Intent** sections | Read each pattern's one-line purpose |
| 3 | Pattern relationships | Follow the map of how patterns connect |
| 4 | Patterns of like purpose | Compare within Creational / Structural / Behavioral |
| 5 | **Cause of redesign** | "What's going wrong?" → 8-symptom table in [[Designing for Change]] |
| 6 | **What should vary** | "What do I want to change freely?" → Table 1.2 below |

#5 asks *what change would hurt me?* · #6 asks *what do I want to be able to change?*

## Principle #3: Encapsulate what varies

> Find the part of the design likely to change and wrap it in its own object.

Example: payment methods (card, UPI, wallet) behind one interface. Add a new one and the rest of the app never notices.

## Table 1.2: What each pattern lets you vary

| Purpose | Pattern | Aspect that can vary |
|---|---|---|
| **Creational** | Abstract Factory | families of product objects |
| | Builder | how a composite object gets created |
| | Factory Method | subclass of object that is instantiated |
| | Prototype | class of object that is instantiated |
| | Singleton | the sole instance of a class |
| **Structural** | Adapter | interface to an object |
| | Bridge | implementation of an object |
| | Composite | structure and composition of an object |
| | Decorator | responsibilities of an object without subclassing |
| | Facade | interface to a subsystem |
| | Flyweight | storage costs of objects |
| | Proxy | how an object is accessed; its location |
| **Behavioral** | [[Chain of Responsibility]] | object that can fulfill a request |
| | Command | when and how a request is fulfilled |
| | Interpreter | grammar and interpretation of a language |
| | Iterator | how an aggregate's elements are accessed / traversed |
| | Mediator | how and which objects interact |
| | Memento | what private info is stored outside an object, and when |
| | Observer | number of dependents; how they stay up to date |
| | State | states of an object |
| | Strategy | an algorithm |
| | Template Method | steps of an algorithm |
| | Visitor | operations applied to objects without changing their classes |

> **Tip:** When learning each pattern, come back to its row. Best one-line summary.

## How to use a pattern (7 steps)

1. **Read once** for an overview. Focus on *Applicability* and *Consequences*.
2. **Study the structure**: Structure, Participants, Collaborations.
3. **Read the sample code.**
4. **Name participants for your app**, keeping the pattern name visible (`UpiPaymentStrategy`).
5. **Define the classes**: interfaces, inheritance, instance variables.
6. **Name operations** consistently (e.g. `create...` for factory methods).
7. **Implement** them, using the Implementation and Sample Code sections.

## ⚠️ Don't overuse patterns

> *"A design pattern should only be applied when the flexibility it affords is actually needed."*

Patterns add layers of indirection: more classes, harder to read, slightly slower. If nothing is likely to change, the simple solution wins. Check the **Consequences** section first.

---
Back to [[DESIGN PATTERNS]] · Prev: [[Applications, Toolkits and Frameworks]]
