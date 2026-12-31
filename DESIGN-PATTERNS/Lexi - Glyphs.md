---
tags: [design-patterns, case-study, lexi]
source: "GoF — Design Patterns, Ch. 2: Glyphs"
---
# Lexi: Glyphs

**Glyph** = abstract class for *anything that can appear in a document*: letter, picture, row, column.

```
               Glyph  (abstract)
        ┌────────┼─────────┬──────────┐
    Character  Rectangle  Polygon    Row
   (primitive) (primitive)(primitive) (structural: holds children)
```

- **Primitive glyphs:** single visible things (character, shape)
- **Structural glyphs:** containers holding other glyphs (Row, Column)
- Both share **one interface**

## The 3 responsibilities (Table 2.1)

| Job | Operations | In plain words |
|---|---|---|
| **Appearance** | `Draw(Window*)`, `Bounds(Rect&)` | Draw yourself; how much space do you take? |
| **Hit detection** | `Intersects(Point&)` | Did the user click on you? |
| **Structure** | `Insert(Glyph*, int)`, `Remove(Glyph*)`, `Child(int)`, `Parent()` | Manage children, know your parent |

## Draw: each glyph draws itself

```cpp
void Rectangle::Draw(Window* w) {
    w->DrawRect(_x0, _y0, _x1, _y1);
}
```

Glyph decides **what** to draw; `Window` knows **how** to put it on screen (matters later for problems 4 & 5).

A container just delegates to its children:

```cpp
void Row::Draw(Window* w) {
    for each child c:
        c->Draw(w);     // child may be a letter... or another Row
}
```

> Call `Draw` on the Page → it flows down the whole tree by **recursion**. Nobody needs to know the depth.

## Bounds & Intersects

- **`Bounds`:** smallest rectangle containing the glyph. Parents use it to lay out children without overlap.
- **`Intersects`:** on a click, Lexi asks "is this point inside you?" to find the clicked glyph. Containers can ask their children to find the exact one.

## Structure

- `Insert` / `Remove`: add or remove a child
- `Child(i)`: get the i-th child
- `Parent()`: each glyph stores a reference to its parent and returns it

> **Tip:** a Row should use `Child(i)` **even internally**, not its array directly. Switching array → linked list then changes only `Child()`, not `Draw` etc. Encapsulation inside one class; grows into the **Iterator** pattern later.

## Trade-off: uniformity vs safety

`Insert`/`Remove` are on *every* glyph, even `Character`, which can't have children.
- ✅ **Uniformity:** same interface everywhere, no type checks
- ❌ **Safety:** meaningless calls possible (inserting into a letter)

The book picks **uniformity**. A core trade-off of the **Composite** pattern.

## Summary

> One interface for everything. Each glyph **draws itself**, **reports its space**, **detects clicks**, **manages children**. Containers pass requests down, so the whole tree works by simple recursion.

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - Overview and Document Structure]] · Next: [[Lexi - Composite, Formatting and Strategy]]
