# State Pattern 🚦

> **Say it in one line:** Give each state its own class, so an object **changes behavior when its state changes**.

- **Category:** Behavioral
- **Picture it:** A traffic light. Red knows that green comes next, and each color has its own rules.
- **Spot it when you hear:** "status", "lifecycle", "allowed only when...", "transitions".

---

## 🔴 Problem

Every method repeats the same check on the state.

```python
class TrafficLight:
    def __init__(self):
        self.state = "red"

    def next(self):
        if self.state == "red": self.state = "green"
        elif self.state == "green": self.state = "yellow"
        else: self.state = "red"

    def can_go(self):
        if self.state == "red": return False   # 😬 same if/elif in each method
        elif self.state == "green": return True
        else: return False
```

## 🟢 Fix

Each state is a class that knows its behavior **and** what comes next.

```python
from abc import ABC, abstractmethod

class State(ABC):                             # 1. state interface
    @abstractmethod
    def next(self, light): ...

    @abstractmethod
    def can_go(self): ...

class Red(State):                             # 2. one class per state
    def next(self, light): light.state = Green()
    def can_go(self): return False

class Green(State):
    def next(self, light): light.state = Yellow()
    def can_go(self): return True

class Yellow(State):
    def next(self, light): light.state = Red()
    def can_go(self): return False

class TrafficLight:                           # 3. context: delegates
    def __init__(self):
        self.state = Red()

    def next(self): self.state.next(self)
    def can_go(self): return self.state.can_go()

light = TrafficLight()
print(light.can_go())   # → False
light.next()            # red → green
print(light.can_go())   # → True
```

**Adding a state:** one new class, plus the transition that leads to it. `TrafficLight` stays the same.

## 🗺️ Diagram

```
TrafficLight ── HAS-A ──► current State

   ┌──► Red ──► Green ──► Yellow ──┐
   └───────────────────────────────┘
      each state sets the next one
```

## ✍️ Write it from memory

1. State interface with the state-dependent methods
2. One class per state, which sets `context.state` to move on
3. Context holds the current state and delegates

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Strategy** | The *client* picks it, and strategies don't know each other. States *switch themselves* and know what comes next. |

**Memory hook:** Strategy = *how* to do it. State = *what stage* I'm in.

## 🎤 Interview notes

- **Who changes the state?** Usually the state class. The context can do it if the rules are central.
- **Benefit:** invalid actions are easy to block. For example, `Delivered.cancel()` can raise an error.
- **Trade-off:** more classes, and states know about each other.
- **Real examples:** vending machine, order status, media player, TCP connection.

## ✅ Use / ❌ Skip

- ✅ Behavior depends on state, and the same `if/elif` repeats in many methods.
- ❌ There are two simple states. A boolean is enough.
