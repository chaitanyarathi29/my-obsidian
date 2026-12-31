---
tags: [design-patterns, introduction]
source: "GoF — Design Patterns, Ch. 1: Organizing the Catalog"
---
# Organizing the Catalog

There are 23 patterns: too many to learn as a flat list. The book sorts them by **two questions**.

## 1. Purpose: what kind of problem does it solve?

| Purpose | About | In one line |
|---|---|---|
| **Creational** | Making objects | *How do objects get created?* |
| **Structural** | Putting pieces together | *How are classes/objects composed?* |
| **Behavioral** | Communication & responsibility | *How do objects interact and share work?* |

## 2. Scope: how is it built?

| Scope | Mechanism | When it's decided |
|---|---|---|
| **Class** | Inheritance (class ↔ subclass) | Fixed at compile-time (static) |
| **Object** | One object holds/uses another | Can change at run-time (dynamic) |

> **Analogy:** Class scope = being *born* with a skill (can't change it). Object scope = *hiring* someone with the skill (can swap them anytime).

- Almost every pattern uses *some* inheritance. "Class pattern" only means the pattern's **focus** is on class relationships.
- **Most patterns are Object scope** (19 of 23). The authors favour flexibility, a theme that recurs through the book.

## The design pattern space (Table 1.1)

| Scope \ Purpose | Creational | Structural | Behavioral |
|---|---|---|---|
| **Class** | Factory Method | Adapter (class) | Interpreter, Template Method |
| **Object** | Abstract Factory, Builder, Prototype, Singleton | Adapter (object), Bridge, Composite, Decorator, Facade, Flyweight, Proxy | [[Chain of Responsibility]], Command, Iterator, Mediator, Memento, Observer, State, Strategy, Visitor |

> **Tip:** This table is a **map**, not something to memorize. When starting a new pattern, check where it sits first: it tells you what kind of problem it solves before you read it.

## Combining the two criteria

| | Class version | Object version |
|---|---|---|
| **Creational** | Defers creation to *subclasses* | Defers creation to *another object* |
| **Structural** | Uses inheritance to compose classes | Assembles objects together |
| **Behavioral** | Uses inheritance for algorithms / flow of control | A group of objects cooperate on a task no single one can do |

## Other ways to organize (revisit later)

These make more sense after learning several patterns:
- **Used together:** e.g. Composite with Iterator or Visitor
- **Alternatives:** e.g. Prototype vs Abstract Factory
- **Similar structure, different intent:** e.g. Composite vs Decorator
- **"Related Patterns" references:** Figure 1.1 in the book

Having several ways to think about patterns deepens understanding of what they do, how they compare, and when to use them.

---
Back to [[DESIGN PATTERNS]] · See also [[Structural Patterns]]
