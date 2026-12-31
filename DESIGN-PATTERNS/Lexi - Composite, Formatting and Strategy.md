---
tags: [design-patterns, case-study, lexi, composite, strategy]
source: "GoF — Design Patterns, Ch. 2: Composite Pattern / Formatting / Strategy Pattern"
---
# Lexi: Composite, Formatting & Strategy

## Composite pattern (named)

> **Composite:** compose objects into **trees**; treat **single objects and groups the same way**.

| Role | Meaning | In Lexi | Folder analogy |
|---|---|---|---|
| **Component** | Common interface | `Glyph` | item on disk |
| **Leaf** | No children | `Character`, `Rectangle` | file |
| **Composite** | Holds children, passes requests down | `Row`, `Column` | folder |

Other uses: menus/submenus, org charts, nested UI panels, file systems.

## Problem 2: Formatting

- **Representation** (solved) = how the document is stored → Glyph tree
- **Formatting** (new) = deciding where lines break → building the *right* tree

"Formatting" here = **line breaking** (same ideas apply to columns and pages).

| Algorithm | Speed | Quality |
|---|---|---|
| Simple (greedy fill) | ⚡ Fast | OK |
| TeX (balanced whitespace) | 🐢 Slower | ✨ Beautiful |

Goals:
- Swap the algorithm, ideally at **run-time**
- New glyphs don't touch algorithms; new algorithms don't touch glyphs

## Solution: Compositor + Composition

*Encapsulate what varies* → the algorithm gets its own class hierarchy.

```
Composition (a Glyph) ──has a──▶ Compositor (abstract)
holds the content                    │ Compose()
                            ┌────────┴────────┐
                  SimpleCompositor     TeXCompositor
```

| Compositor operation | Purpose |
|---|---|
| `SetComposition(Composition*)` | **what** to format |
| `Compose()` | **when** to format |

Swap at run-time: `composition->SetCompositor(new TeXCompositor());`

> **Analogy:** Google Maps routes. The map (glyphs) stays; the route-finding method (compositor) is swappable.

## What the Composition holds

**Before `Compose()`:** a flat list of visible glyphs only (letters, pictures). No Rows/Columns.

**After `Compose()`:** the compositor **inserts Row and Column glyphs**, giving a tree:

```
Composition
 └── Column            ← inserted by compositor
      ├── Row          ← inserted
      │    └── 'H' 'e' 'l' 'l' 'o' [picture]
      └── Row          ← inserted
           └── 'W' 'o' 'r' 'l' 'd'
```

- It still holds **every glyph**, but **indirectly**, through the tree
- Content glyphs come from the user; structural glyphs come from the **compositor**
- Reformatting rebuilds Rows/Columns; the **characters stay the same objects**, which is why swapping is cheap

> **Analogy:** a box of loose photos (composition) put into an album by a person (compositor). A different person arranges the same photos differently.

## Q: Why not `SimpleRow` / `TeXRow` subclasses?

1. **Class explosion:** structures × algorithms (3 × 3 = 9 classes) vs composition's structures + algorithms (3 + 3 = 6). New algorithm = 1 class, not 3. *Subclassing multiplies, composition adds.*
2. **No run-time switching:** an object can't change its class. You'd have to rebuild every row. With a compositor it's one `SetCompositor` call.
3. **Two jobs in one class:** `TeXRow` mixes structure and algorithm. Separate classes change independently.

> Charger analogy: built-in charger (subclass) vs charging port (compositor).

## Strategy pattern (named)

> **Strategy:** put each algorithm in its own object so algorithms can be swapped without changing the code that uses them.

| Role | In Lexi |
|---|---|
| **Strategy** | `Compositor` (Simple, TeX) |
| **Context** | `Composition` |

**Key rule:** both interfaces must be general enough that a new algorithm needs **no interface change**.
- Strategy → Context: compositors rebuild the tree using only standard Glyph ops (`Child`, `Insert`, `Remove`)
- Context → Strategy: the composition only needs `Compose()`

Table 1.2: Strategy varies **"an algorithm"**. It's the three principles in one pattern: encapsulate what varies, favor composition, program to an interface.

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - Glyphs]] · Next: [[Lexi - Embellishments and Decorator]]
