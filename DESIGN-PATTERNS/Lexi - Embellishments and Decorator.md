---
tags: [design-patterns, case-study, lexi, decorator]
source: "GoF — Design Patterns, Ch. 2: Embellishing the User Interface / Transparent Enclosure / MonoGlyph / Decorator Pattern"
---
# Lexi: Embellishments & Decorator

## Problem 3: Embellishing the UI

Add a **border** and **scroll bars** around the document.
- Add/remove easily, ideally at **run-time**
- Other classes shouldn't even know they exist

## Attempt 1: Inheritance ❌

`BorderedComposition`, `ScrollableComposition`, `BorderedScrollableComposition`...
1. **Class explosion:** one class per *combination* (up to 2ⁿ)
2. **Fixed at compile-time:** can't toggle while running

(Same as the coffee example in [[Designing for Change]].)

## Attempt 2: Composition ✅ (who holds whom?)

| Option | Result |
|---|---|
| Glyph contains Border | ❌ Every Glyph class must change |
| **Border contains Glyph** | ✅ Border code stays in `Border`; matches the screen (border surrounds content) |

**Border is a Glyph**, so clients treat bordered and plain glyphs the same: `glyph->Draw(w)` works for both.

## Transparent Enclosure

| Part | Meaning |
|---|---|
| **Single-child composition** | Wraps exactly **one** component |
| **Compatible interface** | Looks identical to what it wraps |

"Transparent" = clients can't see the wrapper. The enclosure can:
- **Pass through** every call
- **Add behavior** before/after delegating
- **Add state** (border width, scroll position)

> **Analogy:** gift wrapping. Box → paper → ribbon: each layer adds something, and it's still "a gift".

## MonoGlyph: base class for wrappers

```
             Glyph
           /       \
     (others)     MonoGlyph ──has one──▶ _component (Glyph)
                  /        \
              Border     Scroller
```

Forwards everything by default (fully transparent):

```cpp
void MonoGlyph::Draw(Window* w) { _component->Draw(w); }
```

Subclasses override only what they change:

```cpp
void Border::Draw(Window* w) {
    MonoGlyph::Draw(w);   // let the component draw
    DrawBorder(w);        // then add the border
}
```

> **Extend, don't replace.** Skipping `MonoGlyph::Draw` would draw only the border and the content would vanish.

**Scroller:** draws its component shifted by the scroll position and **clips** to its bounds.

## Putting it together

```
Border
  └── Scroller
        └── Composition → Column → Rows → characters
```

**Order matters:**

| Wrapping | Result |
|---|---|
| `Border(Scroller(Composition))` | Border fixed, text scrolls inside |
| `Scroller(Border(Composition))` | Border scrolls with the text |

Same classes, different order, different behavior, no code changes.

**Why only one child?** Grouping is already done by Row/Column. Keep jobs separate: **composites group, decorators embellish**. Fewer classes, no duplication.

## Decorator pattern (named)

> **Decorator:** attach extra **responsibilities** to an object by **wrapping** it in an object with the **same interface**. A flexible alternative to subclassing.

| Role | In Lexi |
|---|---|
| **Component** | `Glyph` |
| **Concrete component** | `Composition` |
| **Decorator** (abstract) | `MonoGlyph` |
| **Concrete decorators** | `Border`, `Scroller` |

"Embellishment" = adding **any** responsibility (logging, caching, validation), not just visuals.

> **Real world:** Java I/O
> `new BufferedReader(new InputStreamReader(new FileInputStream("f.txt")))`

Table 1.2: Decorator varies **"responsibilities of an object without subclassing."**

## Composite vs Decorator

| | Composite (Row) | Decorator (Border) |
|---|---|---|
| Children | **Many** | **Exactly one** |
| Purpose | **Group** into a structure | **Add** behavior |

Similar diagrams, different intent (see [[Organizing the Catalog]]).

## Lexi patterns so far

| Problem | Pattern | Key idea |
|---|---|---|
| 1. Document structure | **Composite** | Many children, parts and wholes treated alike |
| 2. Formatting | **Strategy** | Swappable algorithm objects |
| 3. Embellishments | **Decorator** | One child, same interface, adds behavior |

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - Composite, Formatting and Strategy]] · Next: [[Lexi - Look-and-Feel and Abstract Factory]]
