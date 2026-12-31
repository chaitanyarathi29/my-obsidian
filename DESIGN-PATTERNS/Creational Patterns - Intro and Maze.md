---
tags: [design-patterns, creational, catalog, maze]
source: "GoF — Design Patterns, Ch. 3: Creational Patterns (intro)"
---
# Creational Patterns: Intro & the Maze

> Creational patterns **hide how objects get created**, so the system only knows **interfaces**.

## Two recurring themes
1. Hide **which concrete classes** are used
2. Hide **how instances are created and assembled**

This gives flexibility in **what** gets created, **who** creates it, **how**, and **when** (compile-time or run-time).

| Kind | How it varies the created class | Patterns |
|---|---|---|
| **Class creational** | **Inheritance**: a subclass decides | Factory Method |
| **Object creational** | **Delegation**: another object decides | Abstract Factory, Builder, Prototype, Singleton |

**Why they matter more over time:** composition over inheritance → objects are built from many small parts → creating one is **choosing and assembling** parts, not just `new X`.

- **Competitors:** Prototype vs Abstract Factory
- **Teammates:** Builder can use another creational pattern inside it; Prototype can use Singleton

## The maze example

A maze is a set of rooms. Each room has 4 sides (N/S/E/W), and each side is a **Wall**, a **Door**, or another **Room**.

```
            MapSite (abstract)
            Enter()
         /     |      \
      Room    Wall    Door
   _sides[4]          _room1, _room2, _isOpen
   _roomNumber

   Maze: a collection of Rooms (AddRoom, RoomNo)
```

`Enter()` is polymorphic:

| Enter a... | Result |
|---|---|
| Room | Your location changes |
| Open door | You go into the next room |
| Closed door / Wall | You bump your nose |

"Go East" = get the East side and call `Enter()` on it.

## The problem: `CreateMaze` hard-codes classes

```cpp
Maze* MazeGame::CreateMaze() {
    Maze* aMaze = new Maze;
    Room* r1 = new Room(1);
    Room* r2 = new Room(2);
    Door* theDoor = new Door(r1, r2);
    aMaze->AddRoom(r1);
    aMaze->AddRoom(r2);
    r1->SetSide(North, new Wall);
    r1->SetSide(East,  theDoor);
    // ...
    return aMaze;
}
```

The real issue isn't length. It's that **`new Room` / `new Wall` / `new Door` are hard-coded** (cause of redesign #1 in [[Designing for Change]]).

**Test case, an enchanted maze:** same layout, but with `EnchantedRoom` (holds spells/keys) and `DoorNeedingSpell`. `CreateMaze` can't be reused, so you'd have to copy it or edit it. ❌

> The patterns make the design **more flexible**, not necessarily shorter.

## Preview: 5 ways to fix `CreateMaze`

| Pattern | Change | Enchanted maze via... | One-liner |
|---|---|---|---|
| **Factory Method** | Call virtual `MakeRoom()`, `MakeDoor()`... instead of `new` | **Subclass** `MazeGame`, override them | "Subclass, tell me what to make" |
| **Abstract Factory** | **Pass in a factory** that makes rooms/walls/doors | A **different factory** | "Factory, make me matching parts" |
| **Builder** | **Pass in a builder** that builds the whole maze (`BuildRoom`, `BuildDoor`) | A different builder (can change assembly too) | "Assemble it step by step" |
| **Prototype** | **Pass in sample objects** and copy them | **Different samples** | "Copy this sample" |
| **Singleton** | Not about which class | Ensures **one maze**, globally reachable, no global variable | "Only one, here's how to reach it" |

Abstract Factory was already seen in [[Lexi - Look-and-Feel and Abstract Factory]] (`GUIFactory`).

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - Analysis and Visitor]] · Next: [[Abstract Factory]]
