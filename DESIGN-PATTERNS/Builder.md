---
tags: [design-patterns, creational, builder, object-creational]
source: "GoF — Design Patterns, Ch. 3: Builder"
---
# Builder

> **Intent:** separate the **construction** of a complex object from its **representation**, so the same construction process can create different representations.

**In one line:** the **director** knows the *steps*, and the **builder** decides *what each step produces*. Swap the builder and the same steps give a different result.

**Analogy: dictation.** A manager dictates a letter the same way every time. Typist A writes plain text and ignores "bold". Typist B writes LaTeX. Typist C builds a Word doc. A new format means hiring a new typist, and the manager doesn't change.

## Motivation: the RTF reader

An RTF reader must convert to an **open-ended** list of formats (ASCII, TeX, an editable text widget). Split the work:

| Job | Who | Knows about |
|---|---|---|
| Parsing RTF tokens | `RTFReader`, the **director** | RTF syntax, not output formats |
| Building the output | `TextConverter`, the **builder** | One output format, not RTF |

```cpp
class TextConverter {                        // Builder: empty defaults
public:
    virtual void ConvertCharacter(char) {}
    virtual void ConvertFontChange(Font) {}
    virtual void ConvertParagraph() {}
};
class ASCIIConverter : public TextConverter {
    string text;
public:
    void ConvertCharacter(char c) override { text += c; }   // ignores the rest
    string GetASCIIText() { return text; }
};

class RTFReader {                            // Director
    TextConverter* builder;
public:
    void ParseRTF() {
        while (token t = NextToken())
            switch (t.type) {
                case CHAR: builder->ConvertCharacter(t.c);     break;
                case FONT: builder->ConvertFontChange(t.font); break;
                case PARA: builder->ConvertParagraph();        break;
            }
    }
};

ASCIIConverter ascii;
RTFReader reader(&ascii);
reader.ParseRTF();
string result = ascii.GetASCIIText();   // product comes FROM THE BUILDER
```

## Applicability
- The algorithm for creating a complex object should be **independent of its parts** and how they're assembled
- The construction process must allow **different representations**

## Participants

| Role | Example | Plain words |
|---|---|---|
| **Builder** | `TextConverter` | Interface for "build this part" |
| **ConcreteBuilder** | `ASCIIConverter`, `TeXConverter`, `TextWidgetConverter` | Builds one format, tracks it, hands it back (`GetASCIIText()`) |
| **Director** | `RTFReader` | Knows the **order of steps** |
| **Product** | `ASCIIText`, `TeXText`, `TextWidget` | The finished complex object |

**Collaborations:**
1. The client creates the director and configures it with a builder
2. The director tells the builder whenever a part should be built
3. The builder adds parts to the product
4. The client retrieves the product **from the builder**

## Consequences
1. **Vary the product's representation:** a new format is a new builder, and the director is untouched
2. **Isolates construction from representation:** both sides are reusable. A new `SGMLReader` can reuse the same converters
   ```
   RTFReader  ─┐      ┌─ ASCIIConverter
   SGMLReader ─┼──────┼─ TeXConverter
   HTMLReader ─┘      └─ TextWidgetConverter
   ```
3. **Finer control:** built **step by step**, retrieved only at the end (other creational patterns make things in one shot)

## Implementation
The abstract Builder has **one method per part**, and they **do nothing by default**. Concrete builders override only what they care about.

| Issue | Decision | Why |
|---|---|---|
| 1. Assembly model | Usually **append** to the product so far | Enough for RTF: convert the token, append it |
| | Sometimes **access earlier parts** | `BuildDoor(1,2)` needs rooms built earlier. Bottom-up trees: the builder **returns** child nodes, and the director passes them back to build the parent |
| 2. Abstract Product class? | **No** | Products are too different (a string vs a UI widget). The client picked the builder, so it knows the type |
| 3. Pure virtual? | **No, empty methods** | Avoids forced boilerplate (same trick as Visitor's defaults) |

```cpp
// bottom-up parse tree: builder returns parts to the director
Node* l    = builder.BuildNumber(2);
Node* r    = builder.BuildNumber(3);
Node* plus = builder.BuildPlus(l, r);
```

## Sample code: the maze

```cpp
class MazeBuilder {
public:
    virtual void BuildMaze() {}
    virtual void BuildRoom(int room) {}
    virtual void BuildDoor(int roomFrom, int roomTo) {}
    virtual Maze* GetMaze() { return 0; }
protected:
    MazeBuilder();     // only subclasses construct it
};

Maze* MazeGame::CreateMaze(MazeBuilder& builder) {   // the Director
    builder.BuildMaze();
    builder.BuildRoom(1);
    builder.BuildRoom(2);
    builder.BuildDoor(1, 2);
    return builder.GetMaze();
}
```

Compared with the original `CreateMaze`, there's **no hint of walls, `SetSide`, or directions**. The builder hides the representation *and* the assembly. Change how mazes are represented and no client changes. The same builder serves any director (e.g. `CreateComplexMaze` with 1001 rooms).

**StandardMazeBuilder** builds real mazes, tracked in `_currentMaze`:
```cpp
void StandardMazeBuilder::BuildMaze() { _currentMaze = new Maze; }
Maze* StandardMazeBuilder::GetMaze()  { return _currentMaze; }

void StandardMazeBuilder::BuildRoom(int n) {
    if (!_currentMaze->RoomNo(n)) {          // not built yet
        Room* room = new Room(n);
        _currentMaze->AddRoom(room);
        room->SetSide(North, new Wall);      // walls are the builder's business
        room->SetSide(South, new Wall);
        room->SetSide(East,  new Wall);
        room->SetSide(West,  new Wall);
    }
}

void StandardMazeBuilder::BuildDoor(int n1, int n2) {
    Room* r1 = _currentMaze->RoomNo(n1);     // look up EARLIER parts (issue 1)
    Room* r2 = _currentMaze->RoomNo(n2);
    Door* d = new Door(r1, r2);
    r1->SetSide(CommonWall(r1, r2), d);      // replace the shared wall with the door
    r2->SetSide(CommonWall(r2, r1), d);
}
```

**Why not let Maze build itself?** A smaller Maze is easier to understand. Most importantly, separate builders let you have **many builders**, each using different room/wall/door classes.

**CountingMazeBuilder** builds **nothing** and just counts:
```cpp
void CountingMazeBuilder::BuildRoom(int)      { _rooms++; }
void CountingMazeBuilder::BuildDoor(int, int) { _doors++; }

CountingMazeBuilder builder;
game.CreateMaze(builder);
builder.GetCounts(rooms, doors);   // "The maze has 2 rooms and 1 doors"
```
The "product" can be anything: a maze, a count, a string. That's why there's no common Product class.

## Known uses
- **ET++:** the RTF converter
- **Smalltalk-80:** `Parser` (director) + `ProgramNodeBuilder` → parse tree; `ClassBuilder` (a Class is both director *and* product); `ByteCodeStream` (builds a byte array, a nonstandard product)
- **ACE Service Configurator:** an LALR(1) parser (director) drives a builder to assemble network service components at run time

## Related patterns
- **Abstract Factory:** also builds complex objects, but focuses on **families** and returns each product **immediately**. Builder focuses on **step-by-step** construction and returns the product **at the end**
- **Composite:** what a builder often builds (a maze, a parse tree)

| | Abstract Factory | Builder |
|---|---|---|
| Makes | A **family** of separate products | **One complex product**, part by part |
| Returns | Immediately (`CreateX()` returns) | At the end (`GetMaze()`) |
| Focus | *Which* matching parts | *How* to assemble them |

---
Back to [[DESIGN PATTERNS]] · Prev: [[Abstract Factory]]
