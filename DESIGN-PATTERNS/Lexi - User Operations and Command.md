---
tags: [design-patterns, case-study, lexi, command, behavioral]
source: "GoF — Design Patterns, Ch. 2: User Operations / Encapsulating a Request / Undoability / Command History / Command Pattern"
---
# Lexi: User Operations & Command

## Problem 6: User operations

Actions via menus, buttons, shortcuts: New, Open, Save, Print, Cut, Paste, Font, Quit...

| # | Requirement | Example |
|---|---|---|
| 1 | **Many UIs → one action** | "Last page" via menu, page icon, or Ctrl+End |
| 2 | **Loose coupling** | UI shouldn't depend on dozens of implementation classes |
| 3 | **Undo/redo for some actions** | Undo Delete ✅, not Save/Quit ❌ |
| 4 | **Unlimited undo levels** | No fixed limit |

## Attempt 1: MenuItem subclass per action ❌

`SaveMenuItem`, `PasteMenuItem`, `LastPageMenuItem`...
- Like a subclass per menu label
- Action **stuck to one widget**: also need `LastPageButton`, `LastPageShortcut` → **widgets × actions** explosion

## Attempt 2: pass a function ❌ (close)

`menuItem->SetAction(&goToLastPage);` fixes coupling, but:
1. **No undo:** a function can't un-run
2. **No state:** "change font" must know *which* font
3. **Hard to extend/reuse:** can't subclass a function

## Solution: wrap the request in an object ✅

*Encapsulate what varies* → the **request**.

```
              Command (abstract)
              Execute()
        ┌─────────┬──────────┬────────────┐
   PasteCommand FontCommand SaveCommand QuitCommand
```

- Each subclass = one action; does the work itself or **delegates**
- To the caller, a command is just a command (uniform)

```cpp
MenuItem* paste   = new MenuItem("Paste", new PasteCommand(doc));
Button*  pasteBtn = new Button(icon,     new PasteCommand(doc));

void MenuItem::Clicked() { command->Execute(); }
```

```
WITHOUT COMMAND                       WITH COMMAND
LastPageMenuItem   ┐                  MenuItem ─┐
LastPageButton     ├ widget × action  Button   ─┼──▶ LastPageCommand
LastPageShortcut   ┘                  Shortcut ─┘   widget + action
```

> **Analogy:** restaurant order slip. Waiter (MenuItem) writes the slip (Command, with details = state); kitchen (receiver) cooks. Slips can be queued, logged, cancelled.

Request as object → **store, pass, queue, log, reverse** it like data.

## Undo: `Unexecute()` and `Reversible()`

```
Command
  Execute()      // do it + remember how to reverse
  Unexecute()    // reverse using what Execute saved
  Reversible()   // should this be undone? (decided at run-time)
```

- **FontCommand:** `Execute` saves the text range + original fonts; `Unexecute` restores them
- A function **forgets**; a command object **remembers**, which is why it can undo
- `Reversible()` = false for Save/Quit/Print, and for **no-op** commands (Arial → Arial), so the user doesn't need pointless undos

## Command history: unlimited undo/redo

```
 [Type] [Bold] [Delete] [Paste]
                              ↑ present
```

- **Undo:** `Unexecute()` the command **left** of present, move present left
- **Redo:** `Execute()` the command **right** of present, move present right
- Left of present = undoable; right = redoable. Levels limited only by history length.

> Common practice: a **new** command after undo discards everything right of present (why redo disappears after typing).

> **Analogy:** video timeline playhead.

## Command pattern (named)

> **Command:** encapsulate a **request as an object**, so you can configure clients with requests, store/queue them, and **undo** them.

| Role | In Lexi |
|---|---|
| **Command** | `Command` (`Execute` / `Unexecute`) |
| **Concrete Command** | `PasteCommand`, `FontCommand`, `SaveCommand` |
| **Invoker** | `MenuItem`, `Button`, shortcut |
| **Receiver** | document, text... |
| **Client** | code that builds the menus |

- Uniform interface; invoker doesn't know what the action is
- May delegate all, part, or none of the work
- Ideal for centralized access to scattered functionality

Modern: Android `setOnClickListener`, VS Code actions (menu / palette / shortcut), Ctrl+Z history.

Table 1.2: Command varies **"when and how a request is fulfilled."**

## Lexi patterns so far

| Problem | Pattern | Key idea |
|---|---|---|
| 1. Document structure | **Composite** | Tree; parts and wholes alike |
| 2. Formatting | **Strategy** | Swappable algorithm |
| 3. Embellishments | **Decorator** | One-child wrapper, same interface |
| 4. Look-and-feel | **Abstract Factory** | Create matching families |
| 5. Window systems | **Bridge** | Abstraction and implementation vary independently |
| 6. User operations | **Command** | Request as an object → undo/redo |

---
Back to [[DESIGN PATTERNS]] · Prev: [[Lexi - Window Systems and Bridge]] · Next: [[Lexi - Spell Checking and Iterator]]
