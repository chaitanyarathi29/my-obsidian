---
tags: [design-patterns, creational, abstract-factory, object-creational]
source: "GoF — Design Patterns, Ch. 3: Abstract Factory (Intent → Implementation)"
---
# Abstract Factory

> **Intent:** provide an interface for creating **families of related objects** without specifying their concrete classes.
> **Also known as:** Kit

**In one line:** one object (the factory) makes a whole **matching set** of parts. Swap the factory and the whole set changes at once.

**Analogy:** IKEA furniture lines. Order from "Modern" and the chair, table and lamp all match. You never get a modern chair with a rustic table.

First seen in [[Lexi - Look-and-Feel and Abstract Factory]] (`GUIFactory`).

## Applicability
Use it when:
- the system should be independent of **how its products are created**
- the system is configured with **one of several families**
- products are designed to be **used together**, and you must enforce that
- you want to ship a library that reveals **only interfaces**

## Participants

| Role | Example | Plain words |
|---|---|---|
| **AbstractFactory** | `WidgetFactory` | The menu: `CreateScrollBar()`, `CreateWindow()` |
| **ConcreteFactory** | `MotifWidgetFactory`, `PMWidgetFactory` | One kitchen per style |
| **AbstractProduct** | `Window`, `ScrollBar` | The type of a dish |
| **ConcreteProduct** | `MotifWindow`, `MotifScrollBar` | The actual dish |
| **Client** | The application | Uses **only** the abstract types |

```cpp
void BuildUI(WidgetFactory& f) {        // the client doesn't know which factory it has
    ScrollBar* sb = f.CreateScrollBar();
    Window*    w  = f.CreateWindow();
}
BuildUI(*new MotifWidgetFactory);       // the one place a concrete class is named
```

**Collaborations:** usually **one** ConcreteFactory exists at run time. To get a different family, use a different factory. Creation is **deferred** to the ConcreteFactory subclass.

## Consequences

| # | Consequence | Meaning |
|---|---|---|
| 1 ✅ | Isolates concrete classes | Product class names appear only inside factories |
| 2 ✅ | Easy to swap families | The factory is named in one place; change it and the whole family changes |
| 3 ✅ | Consistency | You can't mix families |
| 4 ❌ | Hard to add a new **kind** of product | `CreateSlider()` means editing AbstractFactory **and every subclass** |

> Mirror of [[Lexi - Analysis and Visitor|Visitor]]. Abstract Factory: a new family is easy, a new product type is hard. Visitor: a new operation is easy, a new element class is hard.

## Implementation

### 1. Factories as Singletons
Only one factory per family is needed, so it's usually a **Singleton**.

### 2. Creating the products

**(a) Factory Method style (common):** each `CreateX()` is a virtual function, overridden per family.

```cpp
class DarkFactory : public WidgetFactory {
    Button*    CreateButton()    override { return new DarkButton(); }
    ScrollBar* CreateScrollBar() override { return new DarkScrollBar(); }
};
class DarkBlueFactory : public DarkFactory {      // a whole class...
    Button* CreateButton() override { return new DarkButton(Blue); }  // ...just for a color
};
```
❌ A **new subclass for every family**, even if families differ only slightly (10 colors means 10 classes, plus a recompile).

**(b) Prototype style:** the factory holds **sample objects** and **clones** them.

```cpp
class Button {
public:
    Color color;
    Button(Color c) : color(c) {}
    virtual Button* Clone() { return new Button(*this); }   // copy myself
};

class PrototypeFactory {
    Button* buttonSample; ScrollBar* scrollSample; Window* windowSample;
public:
    PrototypeFactory(Button* b, ScrollBar* s, Window* w)
        : buttonSample(b), scrollSample(s), windowSample(w) {}
    Button*    CreateButton()    { return buttonSample->Clone(); }   // photocopy
    ScrollBar* CreateScrollBar() { return scrollSample->Clone(); }
    Window*    CreateWindow()    { return windowSample->Clone(); }
};

// each family = different samples, NOT a new class
PrototypeFactory darkBlue(new Button(Blue), new DarkScrollBar, new DarkWindow);
PrototypeFactory darkRed (new Button(Red),  new DarkScrollBar, new DarkWindow);
```
✅ A new family is **one line of data, not a new class**. Samples can even be built **at run time** (settings file, a user's color picker).
❌ Every product needs `Clone()`, and copying objects that hold pointers is tricky (deep vs shallow copy).

| | Factory Method | Prototype |
|---|---|---|
| Makes products like | A **cookie cutter** carved in code | A **photocopier** with an original on the glass |
| New variation | Carve a new cutter (a new class) | Put a different original on the glass (new data) |

**Rule of thumb:** use Factory Method when families differ in **which classes** they use, and Prototype when they differ in **settings or data** of the same classes.

The book's Smalltalk version uses a dictionary of samples:
```cpp
map<string, Widget*> partCatalog;
partCatalog["Button"] = new Button(Blue);       // addPart: named:
Widget* w = partCatalog["Button"]->Clone();     // make:  → (partCatalog at: #Button) copy
```
Variation: in languages where classes are objects (Smalltalk, Objective-C), store the **classes** and call `new` on them: `(partCatalog at: partName) new`.

### 3. Extensible factories
Replace many `CreateX()` operations with one parameterized operation:
```cpp
Widget* Make(string kind);   // Make("ScrollBar"), Make("Slider")
```
- ✅ A new product type needs **no interface change** (fixes consequence 4)
- ❌ **Less safe:** everything returns as `Widget*`, so subclass-specific methods need a `dynamic_cast`, which can fail. A typo like `Make("ScrolBar")` fails at run time, not compile time

> The classic trade-off: **flexible vs type-safe**.

## Sample code: the maze

`CreateMaze` takes a factory and never says `new`:

```cpp
class MazeFactory {                       // NOT abstract: default parts
public:
    virtual Maze* MakeMaze() const              { return new Maze; }
    virtual Wall* MakeWall() const              { return new Wall; }
    virtual Room* MakeRoom(int n) const         { return new Room(n); }
    virtual Door* MakeDoor(Room* r1, Room* r2) const { return new Door(r1, r2); }
};

Maze* MazeGame::CreateMaze(MazeFactory& factory) {
    Maze* aMaze = factory.MakeMaze();
    Room* r1 = factory.MakeRoom(1);
    Room* r2 = factory.MakeRoom(2);
    Door* aDoor = factory.MakeDoor(r1, r2);
    aMaze->AddRoom(r1); aMaze->AddRoom(r2);
    r1->SetSide(North, factory.MakeWall());
    r1->SetSide(East,  aDoor);
    // ...remaining sides
    return aMaze;
}
```

New families override **only what changes**:

```cpp
class EnchantedMazeFactory : public MazeFactory {
    Room* MakeRoom(int n) const override { return new EnchantedRoom(n, CastSpell()); }
    Door* MakeDoor(Room* r1, Room* r2) const override { return new DoorNeedingSpell(r1, r2); }
};
class BombedMazeFactory : public MazeFactory {
    Wall* MakeWall() const override { return new BombedWall; }
    Room* MakeRoom(int n) const override { return new RoomWithABomb(n); }
};

game.CreateMaze(BombedMazeFactory());     // same CreateMaze, different maze
```

Key observations:
- `MazeFactory` is **just a set of factory methods**, which is the most common implementation
- It's **not abstract**, so it acts as **both** AbstractFactory and ConcreteFactory (common for simple cases)
- **Safe downcast:** `RoomWithABomb` may cast `Wall*` → `BombedWall*`. That's safe because a `BombedMazeFactory` only ever makes `BombedWall`s (consequence 3, consistency, in action). In Smalltalk the same guarantee prevents run-time "wrong kind of wall" errors

**Smalltalk version:** one `make:` operation plus a `partCatalog` of **classes**. A new family means different classes in the catalog, **not a new subclass**:

```smalltalk
createMaze: aFactory
    room1 := (aFactory make: #room) number: 1.
    aDoor := (aFactory make: #door) from: room1 to: room2.
    room1 atSide: #north put: (aFactory make: #wall).
    ...

make: partName
    ^ (partCatalog at: partName) new

createMazeFactory    "enchanted family"
    ^ (MazeFactory new
        addPart: Wall             named: #wall;
        addPart: EnchantedRoom    named: #room;
        addPart: DoorNeedingSpell named: #door;
        yourself)
```

## Known uses
- **InterViews:** the **"Kit"** suffix (`WidgetKit`, `DialogKit`, `LayoutKit`), which is where the alias comes from. LayoutKit picks composition objects by orientation (portrait/landscape)
- **ET++:** a `WindowSystem` factory (`MakeWindow`, `MakeFont`, `MakeColor`) for X Windows vs SunView, with the concrete subclass chosen at run time (like Lexi's `WindowSystemFactory`)

## Related patterns
- Implemented with **Factory Method** (usual) or **Prototype**
- The concrete factory is often a **Singleton**

## Q&A: compile time vs run time?

**The question to ask:** *can this choice change while the program runs, without editing source and rebuilding?* If no, it's **compile time**. If yes, it's **run time**.

| Compile time (fixed in source) | Run time (data in a variable) |
|---|---|
| A class name in code: `new MotifButton()` | A pointer you can reassign: `factory = otherFactory;` |
| Inheritance / overriding | Composition: holding a swappable object |
| Templates: `List<int>` | Values from a file or user input |

**Clue:** writing a **new class** or editing a class name means compile time. Assigning a **different object or value** means run time.

| Technique | Fixed at compile time | Changeable at run time |
|---|---|---|
| Factory Method (subclass) | What each subclass makes | Nothing about what gets made |
| Abstract Factory, classic | The **set of families** (the classes) | **Which** factory is used |
| Abstract Factory, Prototype | Only the product classes | **New families** from samples or settings |
| Strategy / Bridge / Decorator | The available classes | Which one is plugged in |

Patterns aren't "compile-time" or "run-time" as a whole. Each one decides which parts are fixed and which are swappable. Composition pushes more choices to run time.

**Is the installed program "compile-time code"?**
- Everything installed is **already compiled**, so the **set of classes is frozen**. A new class (a new theme type) requires an **update**
- Run-time flexibility is *also* compiled code: code that **chooses between options while running**, based on data:
  ```cpp
  WidgetFactory* f = (settings.theme == "dark") ? darkFactory : lightFactory;
  ```
- **Vending machine:** which snacks *can* exist was fixed when it was built (compile time). Which button you press is decided when you use it (run time)
- Dark/light toggle in settings → run time · a new theme in an update → compile time · a custom color picker → run time (Prototype style)
- Partial exception: **plugins/DLLs**, which load separately compiled code while the app runs

## Q&A: Factory vs Factory Method vs Abstract Factory?

| | Simple factory | Factory Method | Abstract Factory |
|---|---|---|---|
| GoF pattern? | ❌ an idiom (`if`/`switch` + `new`) | ✅ class creational | ✅ object creational |
| Makes | Usually one product | One product per method | A **family** of products |
| Creation lives in | One function | The **class that uses** the products | A **separate factory object** |
| Varies via | Editing the `if` chain | **Subclassing** the user class | **Passing a different factory** |
| Run-time swap | Via a parameter | ❌ | ✅ |

```cpp
// Factory Method: the game IS the creator
class EnchantedMazeGame : public MazeGame { Room* MakeRoom(int) override; };
EnchantedMazeGame game;  game.CreateMaze();

// Abstract Factory: the game HAS a creator, passed in
MazeGame game;  game.CreateMaze(EnchantedMazeFactory());
```

> **Factory Method:** the user class **is** its own creator, so you change it by **inheriting**.
> **Abstract Factory:** the user class **has** a creator, so you change it by **swapping the object**.
> This is is-a vs has-a, i.e. inheritance vs composition.

Both still create inside classes and subclasses. In Abstract Factory, they're the *factory's* subclasses, and each factory method (`MakeRoom`) is itself a Factory Method. **An Abstract Factory is often built out of Factory Methods.**

## Connections
- **Factory Method** and **Prototype** are ways to *implement* it
- **Singleton** holds the one factory
- Maze: a `MazeFactory` with `MakeRoom/MakeWall/MakeDoor`. Pass an `EnchantedMazeFactory` and you get the enchanted maze ([[Creational Patterns - Intro and Maze]])

---
Back to [[DESIGN PATTERNS]] · Prev: [[Creational Patterns - Intro and Maze]] · Next: [[Builder]]
