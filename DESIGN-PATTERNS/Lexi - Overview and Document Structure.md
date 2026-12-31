---
tags: [design-patterns, case-study, lexi]
source: "GoF — Design Patterns, Ch. 2: A Case Study — Design a Document Editor (intro, Document Structure, Recursive Composition)"
---
# Lexi: Overview & Document Structure

Chapter 2 designs a real app step by step. Patterns appear **when a problem needs them**, so you see the *why* before the *what*. 8 patterns by the end.

**Lexi** = a WYSIWYG document editor (like a simple MS Word): text and graphics mixed freely, with menus, scroll bars and page icons.

## The 7 design problems

| # | Problem | In plain words |
|---|---|---|
| 1 | **Document structure** | How do we store the document internally? |
| 2 | **Formatting** | How do we arrange text into lines and columns? |
| 3 | **Embellishing the UI** | Add/remove scroll bars and borders easily |
| 4 | **Multiple look-and-feels** | Support different visual styles (Windows vs Mac look) |
| 5 | **Multiple window systems** | Run on different OS windowing systems |
| 6 | **User operations** | Buttons/menus trigger actions, with **undo** |
| 7 | **Spell check & hyphenation** | Add new analyses without editing lots of classes |

Most are "change X without breaking everything", i.e. [[Designing for Change]] applied to a real app.

## Problem 1: Document Structure

**Goal:** the internal structure should **mirror the physical structure** (lines, columns, tables, figures), so users can work with a diagram or table as one unit.

The representation must support:
- Keeping the physical structure (text/graphics in lines, columns, tables)
- Drawing the document on screen
- Mapping a screen position → the element the user clicked

**Constraints**
1. **Treat text and graphics the same**, otherwise everything gets duplicated
2. **Treat a single item and a group the same.** The 10th thing in a line could be one letter or a whole diagram. If it can **draw itself** and **report its size**, the line doesn't care.

**Tension:** sometimes you *do* care what something is. You can't spell-check a polygon. (Solved later in problem 7.)

## Solution: Recursive Composition

> Build complex things from simpler things, and repeat.

```
Characters + pictures  →  Row (line)
Rows                   →  Column
Columns                →  Page
Pages                  →  Document
```

> **Analogy:** folders on a computer. A folder holds files *or other folders*, and you move/copy/delete one file or a whole folder the same way.

**Two consequences**
1. **Every element is an object**, including invisible structural ones (Row, Column)
2. **All share one interface** → they inherit from a common parent class (`Glyph`)

```
        Glyph  (draw(), size, ...)
       /   |   \
Character Picture Row   ← Row contains other Glyphs
```

A Row holds "Glyphs" and never checks the kind: *program to an interface* ([[Reuse Principles]]) in action.

**Leads to:** the **Composite** pattern: treat individual objects and groups uniformly, in a tree.

---
Back to [[DESIGN PATTERNS]] · Next: [[Lexi - Glyphs]]
