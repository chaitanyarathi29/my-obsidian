---
tags: [design-patterns, introduction]
source: "GoF — Design Patterns, Ch. 1: Application Programs / Toolkits / Frameworks"
---
# Applications, Toolkits & Frameworks

## Three kinds of software

| | **Application** | **Toolkit** (library) | **Framework** |
|---|---|---|---|
| What | A finished program for users | Reusable helper classes | Reusable *skeleton* for a type of app |
| Examples | Text editor, spreadsheet | Java Collections, math library | Spring, Django, Android, React |
| Reuses | Its own code internally | **Code** | **Design** (architecture) |
| Difficulty | Hard | Harder | **Hardest** |

Harder each step because more unknown people depend on it, so patterns matter more.
- **Application:** priorities are internal reuse, maintainability, extension
- **Toolkit:** must avoid assumptions, since the author can't know which apps will use it
- **Framework:** one architecture for a whole domain; any change ripples to every app → needs **loose coupling**

## Inversion of Control

> **Toolkit = you call it. Framework = it calls you.**
> "Don't call us, we'll call you."

- **Toolkit** = a toolbox. You build the house and grab a hammer when needed.
- **Framework** = a pre-built house frame. You choose paint and furniture; walls and layout are fixed.

Framework trade-off:
- ✅ Faster builds, consistent and maintainable apps
- ❌ Less creative freedom; framework changes force app changes

## Patterns vs Frameworks

| | Design pattern | Framework |
|---|---|---|
| 1. Abstract vs concrete | An idea, implemented fresh each time | Real code, run and reused directly |
| 2. Size | Small, one design element | Big, **contains several patterns** (never the reverse) |
| 3. Specialized? | Usable in almost any app | Built for one domain |

> **A pattern is a recipe. A framework is a meal kit that uses several recipes.**

Bonus: frameworks have steep learning curves. Knowing the patterns helps you recognize them inside frameworks and learn faster.

---
Back to [[DESIGN PATTERNS]] · Prev: [[Designing for Change]] · Next: [[Selecting and Using Patterns]]
