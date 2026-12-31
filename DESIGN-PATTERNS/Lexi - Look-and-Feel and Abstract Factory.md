---
tags: [design-patterns, case-study, lexi, abstract-factory, creational]
source: "GoF — Design Patterns, Ch. 2: Supporting Multiple Look-and-Feel Standards / Abstract Factory Pattern"
---
# Lexi: Look-and-Feel & Abstract Factory

(Motif / Presentation Manager = 1990s UI styles. Read as **Windows vs Mac** or **light vs dark theme**.)

## Problem 4: Multiple look-and-feel standards

- Match each platform's style
- Easy to add new styles
- Ideally switch style at run-time

Two layers of widget classes:

```
     ScrollBar (abstract)            Button (abstract)
      /          \                    /         \
MotifScrollBar  PMScrollBar     MotifButton   PMButton
```

## The real problem: `new`

```cpp
ScrollBar* sb = new MotifScrollBar;   // ❌ style hard-coded
```

- Can't switch at run-time
- Porting = hunting down hundreds of `new MotifXxx`
- Miss one → Motif menu inside a Mac app

= Cause of redesign #1 in [[Designing for Change]]

## Solution: ask a factory

```cpp
ScrollBar* sb = guiFactory->CreateScrollBar();   // ✅ no style named
```

```
          GUIFactory (abstract)
          CreateScrollBar() / CreateButton() / CreateMenu()
           /           \
   MotifFactory      PMFactory
   → MotifScrollBar  → PMScrollBar
   → MotifButton     → PMButton
```

| Term | Meaning |
|---|---|
| **Factory** | Object whose job is creating other objects |
| **Products** | What it creates |
| **Product family** | Products that belong together (all Motif) |

One factory makes a **whole matching family**, so **mixed styles are impossible**.

> **Analogy:** furniture showroom. Pick "Modern" once; every chair/table/sofa you order matches.

### Where does `guiFactory` come from?

Anywhere convenient (global, static, local). Usually one → hints at **Singleton**. Rule: set it **before** any widget is created, **after** the style is known.

```cpp
if (style == "Motif")   guiFactory = new MotifFactory;
else if (style == "PM") guiFactory = new PMFactory;
else                    guiFactory = new DefaultGUIFactory;
```

The **only** place that names concrete styles. Better: a **registry** (string → factory), so new factories need no if/else edits.

## Abstract Factory pattern (named)

> **Abstract Factory:** create **families of related objects** without naming their concrete classes.

| Role | In Lexi |
|---|---|
| **Abstract Factory** | `GUIFactory` |
| **Concrete Factory** | `MotifFactory`, `PMFactory` |
| **Abstract Product** | `ScrollBar`, `Button`, `Menu` |
| **Concrete Product** | `MotifScrollBar`, `PMButton`... |

- **Best when:** product *kinds* are fixed; *families* vary
- **Swap a family:** replace the concrete factory
- **Weak spot:** a new product *kind* (e.g. `Slider`) means changing `GUIFactory` + every concrete factory
- **Unique among creational patterns:** deals with a **family**, not one product

Table 1.2: varies **"families of product objects."**

---

## Q1: Why a factory instead of `new ConcreteClass`?

```
WITHOUT FACTORY                         WITH FACTORY
Screen1 ──▶ MotifButton                 Screen1 ─┐
Screen2 ──▶ MotifButton                 Screen2 ─┼──▶ guiFactory ──▶ Motif/PM/Mac...
Screen3 ──▶ MotifScrollBar              Screen3 ─┘
Style decided in 50 places              Style decided in 1 place
```

| | `new MotifButton` | `guiFactory->CreateButton()` |
|---|---|---|
| Style decided | Every creation line | One line |
| Change style | Edit 100s of lines | Edit 1 line |
| Add a style | Edit 100s of lines | Add 1 factory class |
| Mixed styles? | Possible | Impossible |
| Switch while running? | Practically impossible | Swap factory + rebuild |

> `new` forces code to know **which exact class**. A factory lets code say **what kind of thing**.

> **Analogy:** waiters say "one main course" to the kitchen window; the manager decides once which kitchen is behind it.

## Q2: The startup `if/else` doesn't switch at run-time?

Correct, it picks **once at startup**.

| When chosen | Change while running? |
|---|---|
| Compile-time (`new MotifFactory` in code) | ❌ Recompile |
| Startup (`if/else` on a setting) | ❌ Restart |
| Mid-run (reassign `guiFactory` + **rebuild UI**) | ✅ |

**Why rebuild?** A factory only affects objects created **after** the switch. Existing `MotifScrollBar` objects stay Motif, because objects can't change class.

| | Strategy (Compositor) | Abstract Factory |
|---|---|---|
| Swap takes effect | Immediately (asked every time) | Only for **new** objects |
| Full switch | `SetCompositor(...)` | Swap factory **+ rebuild** |

## Q3: Why not one `Button` class holding a swappable Style object?

```cpp
class Button {
    Style* style;                          // composition
    void Draw() { style->DrawButton(...); }
    void SetStyle(Style* s) { style = s; }
};
```

**Better at:** one `Button` class, **instant** live switching, no rebuild (how modern themes work).

**Harder because:**
1. `Style` needs `DrawButton`, `DrawScrollBar`, `DrawMenu`... → **the same family shape** as `GUIFactory`, just drawing instead of creating
2. Look-and-feel = **look AND feel**. If styles differ in **structure, behavior, state**, `Style` becomes a giant class and `Button` an empty shell
3. Still need one central `currentStyle`, or styles get mixed

| Situation | Better choice |
|---|---|
| Mostly **appearance** differs, want instant switching | Style object (Strategy / **Bridge**) |
| **Structure and behavior** differ (truly different classes) | **Abstract Factory** |
| Both | Combine: factory creates widgets that hold a swappable style |

> Abstract Factory answers *which classes do I create?* The style object answers *how does an existing object look/behave?* The style-object idea reappears in problem 5 as **Bridge**.

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - Embellishments and Decorator]] · Next: [[Lexi - Window Systems and Bridge]]
