# Visitor Pattern 🧑‍⚕️

> **Say it in one line:** Add **new operations** to a group of classes by putting each operation in its own **visitor** class.

- **Category:** Behavioral
- **Picture it:** A tax auditor visits a shop and a factory. Each just lets the auditor in, and the auditor does the work.
- **Spot it when you hear:** "many operations on the same classes", "export to X, Y, Z", "syntax tree".

---

## 🔴 Problem

Every new operation adds a method to every class.

```python
class Circle:
    def area(self): ...
    def to_json(self): ...
    def to_xml(self): ...                     # 😬 what does XML have to do with a circle?

class Square:
    def area(self): ...
    def to_json(self): ...
    def to_xml(self): ...                     # 😬 and again in each shape
```

## 🟢 Fix

Shapes get one method, `accept()`. Each operation becomes a visitor.

```python
from abc import ABC, abstractmethod

class Visitor(ABC):                           # 1. one method per shape type
    @abstractmethod
    def visit_circle(self, circle): ...

    @abstractmethod
    def visit_square(self, square): ...

class Circle:                                 # 2. shapes only "let the visitor in"
    def __init__(self, radius):
        self.radius = radius

    def accept(self, visitor):
        return visitor.visit_circle(self)

class Square:
    def __init__(self, side):
        self.side = side

    def accept(self, visitor):
        return visitor.visit_square(self)

class AreaVisitor(Visitor):                   # 3. one class per operation
    def visit_circle(self, circle): return 3.14 * circle.radius ** 2
    def visit_square(self, square): return square.side ** 2

class NameVisitor(Visitor):
    def visit_circle(self, circle): return "circle"
    def visit_square(self, square): return "square"

for shape in [Circle(10), Square(4)]:
    print(shape.accept(NameVisitor()), shape.accept(AreaVisitor()))
# → circle 314.0
# → square 16
```

**Adding XML export:** one new visitor class. `Circle` and `Square` stay the same.

## 🗺️ Diagram

```
circle.accept(area_visitor)
      │  "I'm a circle"
      ▼
area_visitor.visit_circle(circle)  ──► 314.0

             visit_circle   visit_square
AreaVisitor       ✔              ✔        ◄ new operation = new row (easy)
NameVisitor       ✔              ✔
                  ▲
                  new shape = new column (edit every visitor)
```

## ✍️ Write it from memory

1. Visitor interface: one `visit_x()` per class
2. Each class: `accept(v)` calls `v.visit_x(self)`
3. Each operation is a visitor class

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Strategy** | Swaps one algorithm. A visitor handles a *different case per class*. |
| **Iterator** | Reaches each item. A visitor does the work there. |

They combine well: a visitor often runs over a **Composite** tree.

## 🎤 Interview notes

- **Double dispatch:** the method that runs depends on *two* types, the shape and the visitor. `accept()` picks the shape, and the visitor object picks the operation.
- **Key trade-off:** new operations are easy, but new classes are hard, because every visitor needs another method.
- **Limit:** each class needs an `accept()` method, so classic Visitor can't be used on classes you can't edit.
- **In Python:** `functools.singledispatch` gives a similar result without `accept()`.
- **Real examples:** compilers and linters, Python's `ast.NodeVisitor` (it finds the `visit_X` method by class name, without `accept()`).

## ✅ Use / ❌ Skip

- ✅ The classes rarely change, but new operations keep coming.
- ❌ New classes are added often. Put the methods on the classes instead.
