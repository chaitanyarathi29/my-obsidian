---
tags: [design-patterns, case-study, lexi, iterator, behavioral]
source: "GoF — Design Patterns, Ch. 2: Spelling Checking and Hyphenation / Accessing Scattered Information / Iterator Pattern"
---
# Lexi: Spell Checking & Iterator

## Problem 7: Spell checking & hyphenation

Later also: search, word count, grammar check, summing tables...
- **Multiple algorithms** per analysis (space/time/quality trade-offs)
- **Don't change `Glyph` and all subclasses** for every new analysis

| Piece | Question | Pattern |
|---|---|---|
| 1. **Access** | Walk text scattered across the glyph tree | **Iterator** (this note) |
| 2. **Analysis** | Run different analyses without editing glyphs | **Visitor** (next) |

## Why access is tricky

1. **Different storage:** list in Row, array in Column, something else elsewhere
2. **Different orders:** forward (spell check), backward (reverse search), inorder (expressions)

`Child(int index)` **favors arrays**. Item 500 in a linked list = walk past 499. The interface leaks a storage assumption.

## Attempt 1: traversal inside Glyph ❌

```cpp
for (g->First(PREORDER); !g->IsDone(); g->Next()) {
    Glyph* current = g->GetCurrent();
}
```

Removes the index, but:
- New traversal = edit the `Traversal` enum (`TEXTUAL_PREORDER`) + Glyph classes
- Can't reuse it for other structures
- **One traversal at a time:** position is stored inside the glyph

## Solution: traversal in its own object ✅

*Encapsulate what varies* → **access and traversal**.

```
              Iterator (abstract)
              First()  Next()  IsDone()  CurrentItem()
     ┌──────────┬──────────┬─────────────┬──────────────┐
ArrayIterator ListIterator PreorderIterator NullIterator ...
```

Glyph gains **`CreateIterator()`**:

```cpp
Iterator<Glyph*>* i = g->CreateIterator();
for (i->First(); !i->IsDone(); i->Next()) {
    Glyph* child = i->CurrentItem();
}
```

Each glyph picks its own iterator:

```cpp
Iterator<Glyph*>* Row::CreateIterator() {
    return new ListIterator<Glyph*>(_children);
}
```

- **Leaf glyphs** return a **`NullIterator`**: `IsDone()` always true → loop runs zero times, no special case

> **Analogy:** TV remote next/previous. Same buttons, no idea how channels are stored.

## PreorderIterator (whole tree)

**Preorder** = visit a node, then go **deep** into its children before moving sideways.

```
        Column
       /      \
    Row1      Row2
   /   \        \
  'H'  'i'      '!'
Preorder: Row1 → 'H' → 'i' → Row2 → '!'
```

Keeps a **stack of iterators**, one per level it's inside.

```cpp
void PreorderIterator::First() {
    Iterator<Glyph*>* i = _root->CreateIterator();
    if (i) { i->First(); _iterators.RemoveAll(); _iterators.Push(i); }
}

Glyph* PreorderIterator::CurrentItem() const {
    return _iterators.Size() > 0 ? _iterators.Top()->CurrentItem() : 0;
}

void PreorderIterator::Next() {
    Iterator<Glyph*>* i = _iterators.Top()->CurrentItem()->CreateIterator();
    i->First();
    _iterators.Push(i);                                   // 1. go deeper
    while (_iterators.Size() > 0 && _iterators.Top()->IsDone()) {
        delete _iterators.Pop();                          // 2. finished level → pop
        _iterators.Top()->Next();                         //    advance the one below
    }
}
```

- **Next:** push the current item's iterator (go deeper); while the top is done, pop it and advance the one below
- **CurrentItem:** item of the iterator on top
- Built **out of** simpler iterators; never knows how glyphs store children

> **Analogy:** exploring folders. Open (push), finish (pop), move to the next. The stack = breadcrumb trail `C:\Column\Row1\`.

## What we gained

| Benefit | Why |
|---|---|
| New traversal, no glyph changes | New Iterator subclass (e.g. `TextOnlyPreorderIterator`) |
| Storage stays hidden | Clients only see `First/Next/IsDone/CurrentItem` |
| Many traversals at once | Each iterator keeps its own position |
| Reusable | Templates: `PreorderIterator<T>` walks any tree |

## Iterator pattern (named)

> **Iterator:** access elements of a collection **one by one, without exposing how it's stored**.

| Role | In Lexi |
|---|---|
| **Iterator** | `Iterator` |
| **Concrete Iterator** | `ListIterator`, `ArrayIterator`, `PreorderIterator`, `NullIterator` |
| **Aggregate** | `Glyph` (`CreateIterator()`) |
| **Concrete Aggregate** | `Row`, `Column` |

Works for any collection, not just trees.

> Everyday: Java `for (String s : list)`, Python `for x in items`, `Iterator<T>` with `hasNext()`/`next()`.

Table 1.2: Iterator varies **"how an aggregate's elements are accessed, traversed."**

Connection: the `Child(i)` tip in [[Lexi - Glyphs]] said this would grow into Iterator.

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - User Operations and Command]] · Next: [[Lexi - Analysis and Visitor]]
