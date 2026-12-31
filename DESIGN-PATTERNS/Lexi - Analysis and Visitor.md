---
tags: [design-patterns, case-study, lexi, visitor, behavioral]
source: "GoF — Design Patterns, Ch. 2: Traversal vs Traversal Actions / Encapsulating the Analysis / Visitor Pattern"
---
# Lexi: Analysis & Visitor

Part 2 of problem 7. Iterator **walks** the tree ([[Lexi - Spell Checking and Iterator]]); now: who **does the analysis**?

## Where does the analysis go?

| Option | Problem |
|---|---|
| Inside the **Iterator** | ❌ Same preorder walk serves spell check, hyphenation, search, word count. **Walking ≠ doing.** |
| Inside each **Glyph** (`SpellCheck()`, `Hyphenate()`...) | ❌ Every new analysis edits every glyph class; Glyph interface **bloats** and hides its real job |
| **Its own object** | ✅ *Encapsulate what varies*: the **analysis** |

The iterator **carries** the analyzer to each glyph; the analyzer accumulates info.

## The catch: knowing the glyph's type

```cpp
if      (Character* c = dynamic_cast<Character*>(g)) { ... }
else if (Row* r       = dynamic_cast<Row*>(g))       { ... }
else if (Image* i     = dynamic_cast<Image*>(g))     { ... }
```

❌ Ugly, fragile: a new glyph type means updating every `if` chain. Exactly what OOP was meant to eliminate.

## The trick: the glyph identifies itself

```cpp
void Character::CheckMe(SpellingChecker& c) { c.CheckCharacter(this); }
void Image::CheckMe(SpellingChecker& c)     { c.CheckImage(this); }

class SpellingChecker {
    void CheckCharacter(Character*);   // collect letters into words
    void CheckRow(Row*);
    void CheckImage(Image*);           // ignore
};
```

**Double dispatch:** two calls pick the code. `g->CheckMe(checker)` resolves the **glyph** type, then `checker.CheckCharacter(this)` resolves the **method**. The action depends on both glyph and analyzer types. No casts.

> **Analogy:** a doctor's ward round. Each patient says "I'm the heart patient"; the doctor does the matching check.

```cpp
void SpellingChecker::CheckCharacter(Character* c) {
    if (isalpha(c->GetCharCode()))  append to _currentWord;
    else {                                       // word ended
        if (IsMisspelled(_currentWord)) _misspellings.Append(_currentWord);
        clear _currentWord;
    }
}

PreorderIterator i(composition);
for (i.First(); !i.IsDone(); i.Next())
    i.CurrentItem()->CheckMe(spellingChecker);
spellingChecker.GetMisspellings();
```

> **Iterator walks → glyph identifies itself → checker does the work.**

`GetCharCode()` exists only on `Character`. The checker can use subclass-specific operations safely.

## Generalize: Visitor

`CheckMe(SpellingChecker&)` only fits one analysis. Give **all analyses one interface**:

```cpp
class Visitor {
    virtual void VisitCharacter(Character*) {}   // default: do nothing
    virtual void VisitRow(Row*) {}
    virtual void VisitImage(Image*) {}
};
class SpellingCheckingVisitor : public Visitor { ... };
class HyphenationVisitor      : public Visitor { ... };

void Character::Accept(Visitor& v) { v.VisitCharacter(this); }
void Image::Accept(Visitor& v)     { v.VisitImage(this); }
```

- Glyphs changed **once** (add `Accept`); every future analysis = **one new Visitor subclass**
- Empty defaults → each visitor overrides only the glyph types it cares about

## Hyphenation & the Discretionary glyph

`HyphenationVisitor` assembles words, finds hyphenation points, and inserts a **`Discretionary`** glyph at each.

- **End of a line** → appears as **"-"**
- **Elsewhere** → invisible, no space
- Asks its parent Row "am I the last child?" when drawing or computing bounds
- The Compositor treats it like whitespace → a possible line break

```
"compo·si·tion"   Middle: composition   Line end: compo-
                                                   sition
```

(Like a soft hyphen: HTML `&shy;`.)

## Visitor pattern (named)

> **Visitor:** add **new operations** to a set of classes **without changing them**, by putting each operation in a visitor object.

| Role | In Lexi |
|---|---|
| **Visitor** | `Visitor` |
| **Concrete Visitor** | `SpellingCheckingVisitor`, `HyphenationVisitor` |
| **Element** | `Glyph` (`Accept(Visitor&)`) |
| **Concrete Element** | `Character`, `Row`, `Image` |
| **Object structure** | Glyph tree (walked by an Iterator) |

Works on any structure (lists, sets, DAGs); visited classes needn't share a parent.

### Trade-off: which changes more often?

| Adding... | Cost |
|---|---|
| New **operation** | ✅ 1 visitor class |
| New **element class** (`Foo`) | ❌ Add `VisitFoo` to `Visitor` + **every** visitor |

Use when **classes are stable, operations keep growing**. Lexi adds analyses more often than glyph types → good fit. (Mirror of Abstract Factory's weak spot.)

Table 1.2: Visitor varies **"operations that can be applied to object(s) without changing their class(es)."**

## Chapter 2 complete: all 8 patterns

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

> Common thread: **find what varies, wrap it in its own object.**

## Worked example: hyphenation in C++

A small runnable version (C++17). The visitor builds words from `Char`s, looks them up in a toy dictionary, and inserts `Discretionary` glyphs **after** the walk, so the row isn't modified while being iterated.

```cpp
class Visitor {
public:
    virtual void VisitCharacter(Char*) {}
    virtual void VisitImage(Image*) {}
};

class Char : public Glyph {
    void Accept(Visitor& v) override { v.VisitCharacter(this); }  // "I'm a Character!"
};

class Discretionary : public Glyph {
    void Accept(Visitor&) override {}                             // analyses ignore it
    string Draw() override { return parent->children.back() == this ? "-" : ""; }
    bool IsBreakPoint() override { return true; }                 // like whitespace
};

class HyphenationVisitor : public Visitor {
    map<string, vector<int>> points = {{"composition", {5, 7}}, {"pattern", {3}}};
    vector<Char*> currentWord;
    vector<function<void()>> pendingInserts;

    void EndOfWord() {
        string w; for (Char* c : currentWord) w += tolower(c->code);
        if (auto it = points.find(w); it != points.end())
            for (int p : it->second) {
                Char* after = currentWord[p - 1];
                pendingInserts.push_back([after] {
                    after->parent->InsertAfter(after, new Discretionary());
                });
            }
        currentWord.clear();
    }
public:
    void VisitCharacter(Char* c) override {
        if (isalpha(c->code)) currentWord.push_back(c); else EndOfWord();
    }
    void VisitImage(Image*) override { EndOfWord(); }
    void Finish() { EndOfWord(); for (auto& f : pendingInserts) f(); }
};

// main: for (Glyph* g : snapshot) g->Accept(hyph); hyph.Finish();
// then the Compositor breaks at the first IsBreakPoint()
```

Output:
```
Whole line : composition      ← discretionaries invisible mid-line
Line 1     : compo-           ← last in its row → draws "-"
Line 2     : sition
```

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - Spell Checking and Iterator]] · Next: [[Creational Patterns - Intro and Maze]]
