---
tags: [design-patterns, case-study, lexi, bridge, structural]
source: "GoF — Design Patterns, Ch. 2: Supporting Multiple Window Systems / Bridge Pattern"
---
# Lexi: Window Systems & Bridge

## Problem 5: Multiple window systems

A **window system** = the OS part that draws overlapping windows, manages screen space, routes keyboard/mouse input. Each OS (Mac, Windows, X, PM) has a **different API**. Lexi should run on all of them.

> Modern equivalent: one app on Windows, macOS and Linux.

## Why not Abstract Factory (at first)?

Abstract Factory needs products with a **common abstract parent** (`MotifScrollBar`, `PMScrollBar` → `ScrollBar`).

|                        | Look-and-feel (problem 4) | Window systems (problem 5) |
| ---------------------- | ------------------------- | -------------------------- |
| Who wrote the classes? | **We did** ✅              | **Other vendors** ❌        |
| Common parent?         | Yes                       | No, APIs totally different |
| Can we change them?    | Yes                       | No (can't rewrite the OS)  |

**Saving grace:** all window systems do roughly the same things → define **our own common interface** and slide each OS underneath.

> **Analogy:** universal travel adapter. One plug for the laptop, a different back per country.

## The `Window` class: how much to include?

| Philosophy | Problem |
|---|---|
| **Intersection** (only what every OS has) | As weak as the weakest OS |
| **Union** (everything from every OS) | Huge, messy, changes with every vendor |

Book's choice: **in between**: popular features + drawing ops for glyphs.

| Responsibility | Operations |
|---|---|
| Window management | `Redraw`, `Raise`, `Lower`, `Iconify`, `Deiconify` |
| Graphics | `DrawLine`, `DrawRect`, `DrawPolygon`, `DrawText` |

Kinds of windows are subclasses: `ApplicationWindow`, `IconWindow`, `DialogWindow`.

## Where does OS-specific code go?

Two things vary: **kind** of window × **OS**.

❌ Subclass both: `MacIconWindow`, `XIconWindow`, `PMDialogWindow`... → **3 × 3 = 9 classes**, fixed at compile-time, multiple executables.

✅ **Encapsulate what varies** → OS code in its own object, `WindowImp`:

```
  Window  ───── _imp ─────▶  WindowImp  (abstract)
    ├── ApplicationWindow       ├── MacWindowImp
    ├── IconWindow              ├── XWindowImp
    └── DialogWindow            └── PMWindowImp
  "WHAT a window is"          "HOW the OS does it"
```

**3 + 3 = 6 classes.** New OS → 1 class. New window kind → 1 class. Can even configure at run-time.

## How a draw call flows

```cpp
void Rectangle::Draw(Window* w) { w->DrawRect(x0, y0, x1, y1); }   // no OS
void Window::DrawRect(...)      { _imp->DeviceRect(x0, y0, x1, y1); } // no OS
void XWindowImp::DeviceRect(...)  { XDrawRectangle(...); }            // X: has a rect call
void PMWindowImp::DeviceRect(...) { /* build 4-point path, stroke */ } // PM: no rect call
```

> `Rectangle` → `Window` → `WindowImp` → OS. Only the last step is OS-specific.

## Who gives each Window its `_imp`? Abstract Factory

```cpp
class WindowSystemFactory {
    virtual WindowImp* CreateWindowImp() = 0;
    virtual ColorImp*  CreateColorImp()  = 0;
    virtual FontImp*   CreateFontImp()   = 0;
};
// XWindowSystemFactory, PMWindowSystemFactory ...

Window::Window() { _imp = windowSystemFactory->CreateWindowImp(); }
```

Global `windowSystemFactory`, set at startup like `guiFactory`. All OS resources match (a family).

> Abstract Factory failed earlier because OS APIs had no common parent. Now **we created one** (`WindowImp`). **Bridge makes the common interface; Abstract Factory picks which one.**

## Bridge pattern (named)

> **Bridge:** separate an **abstraction** from its **implementation** so both can vary independently.

| Role | In Lexi | Designed for |
|---|---|---|
| **Abstraction** | `Window` | App programmer (clean) |
| **Refined abstraction** | `ApplicationWindow`, `IconWindow` | Kinds of windows |
| **Implementor** | `WindowImp` | What OSes provide ("warts and all") |
| **Concrete implementor** | `XWindowImp`, `PMWindowImp` | One OS each |

- **Two interfaces, two audiences**, each with its own rules
- The **bridge** = the `_imp` reference joining the two hierarchies
- `WindowImp` can lean toward intersection or union, whatever suits the OSes

> **Analogy:** TV remote (abstraction: basic/advanced) and TV (implementation: Sony/Samsung/LG). Any remote works with any TV.

### Bridge vs Strategy

| | Strategy | Bridge |
|---|---|---|
| Swapped | One algorithm | Whole implementation of an abstraction |
| Hierarchies | Mostly one | **Two**, growing independently |
| Goal | Swap behavior | Avoid abstraction × implementation explosion |

Table 1.2: Bridge varies **"implementation of an object."**

> This is the "style object" idea from Q3 in [[Lexi - Look-and-Feel and Abstract Factory]].

## Lexi patterns so far

| Problem | Pattern | Key idea |
|---|---|---|
| 1. Document structure | **Composite** | Tree; parts and wholes alike |
| 2. Formatting | **Strategy** | Swappable algorithm |
| 3. Embellishments | **Decorator** | One-child wrapper, same interface |
| 4. Look-and-feel | **Abstract Factory** | Create matching families |
| 5. Window systems | **Bridge** (+ Abstract Factory) | Abstraction and implementation vary independently |

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - Look-and-Feel and Abstract Factory]] · Next: [[Lexi - User Operations and Command]]
