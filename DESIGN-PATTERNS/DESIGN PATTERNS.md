# Design Patterns

Notes from *Design Patterns: Elements of Reusable Object-Oriented Software* (GoF).

## Chapter 1: Introduction ✅

> Patterns are named, reusable solutions to design problems. They're organized by **purpose** (creational / structural / behavioral) and **scope** (class / object). They rest on three principles. Each pattern protects against one specific kind of change. Pick a pattern by asking what might change, and apply it only when that flexibility is really needed.

**The three principles**
1. Program to an interface, not an implementation
2. Favor object composition over class inheritance
3. Encapsulate what varies

**Reading order**
1. [[Organizing the Catalog]]: how the 23 patterns are classified (purpose & scope)
2. [[Finding Objects and Interfaces]]: encapsulation, polymorphism, dynamic binding
3. [[Specifying Object Implementations]]: class vs instance, abstract vs concrete, deferring
4. [[Reuse Principles]]: program to an interface; favor composition over inheritance; delegation
5. [[Designing for Change]]: 3 reuse techniques, run-time vs compile-time, 8 causes of redesign
6. [[Applications, Toolkits and Frameworks]]: inversion of control, patterns vs frameworks
7. [[Selecting and Using Patterns]]: 6 ways to choose, what each pattern varies, 7 steps, don't overuse

## Chapter 2: Case Study, Lexi Document Editor ✅

> Designing a WYSIWYG editor step by step: 7 design problems, 8 patterns. Every solution follows one idea: **find what varies, wrap it in its own object.**

| Problem | Pattern | Key idea |
|---|---|---|
| 1. Document structure | **Composite** | Tree; parts and wholes alike |
| 2. Formatting | **Strategy** | Swappable algorithm |
| 3. Embellishments | **Decorator** | One-child wrapper, same interface |
| 4. Look-and-feel | **Abstract Factory** | Create matching families |
| 5. Window systems | **Bridge** | Abstraction and implementation vary independently |
| 6. User operations | **Command** | Request as object → undo/redo |
| 7a. Access text | **Iterator** | Walk without knowing storage |
| 7b. Analyze text | **Visitor** | New operations without editing classes |

**Reading order**
1. [[Lexi - Overview and Document Structure]]: the 7 design problems, recursive composition
2. [[Lexi - Glyphs]]: Glyph interface, 3 responsibilities, recursion through the tree
3. [[Lexi - Composite, Formatting and Strategy]]: Composite roles, Compositor/Composition, Strategy
4. [[Lexi - Embellishments and Decorator]]: transparent enclosure, MonoGlyph, Decorator
5. [[Lexi - Look-and-Feel and Abstract Factory]]: factories & product families, why not `new`, factory vs style object
6. [[Lexi - Window Systems and Bridge]]: Window/WindowImp, intersection vs union, Bridge + Abstract Factory
7. [[Lexi - User Operations and Command]]: requests as objects, undo/redo, command history
8. [[Lexi - Spell Checking and Iterator]]: accessing scattered text, Iterator, PreorderIterator stack
9. [[Lexi - Analysis and Visitor]]: double dispatch, Accept/Visit, Discretionary glyph, Visitor trade-off

## Chapter 3: Creational Patterns

> Hide which classes get created and how they're assembled. One running example: building a maze.

**Reading order**
1. [[Creational Patterns - Intro and Maze]]: class vs object creational, maze classes, `CreateMaze` problem, 5-ways preview
2. [[Abstract Factory]]: families of products, participants, consequences, Factory Method vs Prototype implementation, extensible factories, maze sample code, compile vs run time ✅
3. [[Builder]]: director + builder, RTF converter, step-by-step construction, StandardMazeBuilder & CountingMazeBuilder ✅

## Patterns

- [[Structural Patterns]]
- [[Chain of Responsibility]]
