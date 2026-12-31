---
tags: [design-patterns, introduction, oop]
source: "GoF — Design Patterns, Ch. 1: Specifying Object Implementations"
---
# Specifying Object Implementations

## Class vs Instance

- **Class** = blueprint (defines data + operations)
- **Object** = an instance of a class (created by instantiating it)
- Many objects can be created from one class; each gets its own data

## Inheritance

A **subclass** extends a parent — gets all its data and operations, can add more.
- Subclass **overrides** a parent operation → handles the request itself instead of the parent
- Makes it easy to define families of related objects

## Abstract vs Concrete

| | Abstract class | Concrete class |
|---|---|---|
| **Can be instantiated?** | ✗ No | ✓ Yes |
| **Purpose** | Define the interface/contract for subclasses | Fill in all operations and do the actual work |
| **Operations** | May declare operations without implementing them (**abstract operations**) | Implements all abstract operations |

> Almost every pattern has an abstract class (or interface) at the top and concrete classes underneath.

## Mixin class

A small package of optional behaviour bolted onto another class via multiple inheritance. Not meant to be instantiated on its own. Similar to abstract class but focused on **adding one specific capability**.

## The core idea

> *"An abstract class defers some or all of its implementation to subclasses."*

**Deferring** = defining the shape now, letting subclasses fill in the detail later. This is the move that makes designs flexible, and it appears in nearly every pattern.

---
Back to [[DESIGN PATTERNS]] · Prev: [[Finding Objects and Interfaces]] · Next: [[Reuse Principles]]