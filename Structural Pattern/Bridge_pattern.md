# Bridge Pattern 🌉

> **Say it in one line:** When something varies in **two independent ways**, split it into two hierarchies and connect them with a reference.

- **Category:** Structural
- **Picture it:** TV remotes and TVs. Any remote works with any brand, with no special class for each pair.
- **Spot it when you hear:** "shape × color", "device × platform", "a class for every combination".

---

## 🔴 Problem

Inheritance needs one class per combination.

```python
class RedCircle: ...
class BlueCircle: ...
class RedSquare: ...
class BlueSquare: ...
# 😬 3 shapes × 3 colors = 9 classes, 10 × 10 = 100
```

## 🟢 Fix

A shape **has a** color instead of **being** a colored shape.

```python
from abc import ABC, abstractmethod

class Color(ABC):                             # 1. first hierarchy
    @abstractmethod
    def name(self): ...

class Red(Color):
    def name(self): return "red"

class Blue(Color):
    def name(self): return "blue"

class Shape(ABC):                             # 2. second hierarchy
    def __init__(self, color: Color):
        self.color = color                    # 3. this reference is the bridge

    @abstractmethod
    def draw(self): ...

class Circle(Shape):
    def draw(self): print(f"Drawing a {self.color.name()} circle")

class Square(Shape):
    def draw(self): print(f"Drawing a {self.color.name()} square")

Circle(Red()).draw()    # → Drawing a red circle
Square(Blue()).draw()   # → Drawing a blue square
```

**Adding Green:** one new class, and every shape can use it.

## 🗺️ Diagram

```
   Shape ───── has a ─────► Color
     ▲       (the bridge)     ▲
  ┌──┴───┐                 ┌──┴──┐
Circle  Square            Red   Blue

Inheritance: M × N classes      Bridge: M + N classes
```

## ✍️ Write it from memory

1. Find the two things that vary
2. Make one hierarchy for each
3. One side holds a reference to the other

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Adapter** | Fixes a mismatch *after* the classes exist. Bridge is planned *before*. |
| **Strategy** | Swaps *one* algorithm. Bridge lets *two hierarchies* grow separately. |
| **Decorator** | Stacks extra behavior. Bridge connects two dimensions. |

## 🎤 Interview notes

- **Roles:** Abstraction (`Shape`) holds an Implementor (`Color`).
- **Principle:** favor composition over inheritance.
- **Number to quote:** M × N classes become M + N.
- **Real examples:** notification type × channel (alert or reminder, by email or SMS), GUI toolkit × operating system, JDBC API × database driver.

## ✅ Use / ❌ Skip

- ✅ Two dimensions both vary and both will grow.
- ❌ Only one dimension varies. Use Strategy or plain inheritance.
