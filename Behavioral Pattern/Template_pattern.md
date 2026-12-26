# Template Method Pattern 📋

> **Say it in one line:** The base class fixes the **order of steps**, and subclasses fill in **the steps that differ**.

- **Category:** Behavioral
- **Picture it:** Making tea or coffee: boil, brew, pour, add extras. The order is the same, but two steps differ.
- **Spot it when you hear:** "same process, different details", "steps in a fixed order".

---

## 🔴 Problem

The whole process is copied just to change one or two steps.

```python
class Tea:
    def prepare(self):
        print("Boil water")
        print("Steep tea")                    # different
        print("Pour into cup")

class Coffee:
    def prepare(self):
        print("Boil water")                   # 😬 copied
        print("Brew coffee")                  # different
        print("Pour into cup")                # 😬 copied
```

## 🟢 Fix

Write the process once in the base class and leave the differing step open.

```python
from abc import ABC, abstractmethod

class HotDrink(ABC):
    def prepare(self):                        # 1. template method: fixed order
        self.boil()
        self.brew()
        self.pour()

    def boil(self): print("Boil water")       # 2. shared steps
    def pour(self): print("Pour into cup")

    @abstractmethod
    def brew(self): ...                       # 3. subclass must fill this in

class Tea(HotDrink):
    def brew(self): print("Steep tea")

class Coffee(HotDrink):
    def brew(self): print("Brew coffee")

Tea().prepare()
# → Boil water
# → Steep tea
# → Pour into cup
```

## 🗺️ Diagram

```
HotDrink.prepare():  boil() ─► brew() ─► pour()
                    (shared)     ▲      (shared)
                                 │ filled in by
                          ┌──────┴──────┐
                         Tea          Coffee
```

## ✍️ Write it from memory

1. Base class method calls the steps in order
2. Shared steps are written in the base class
3. Differing steps are `@abstractmethod`

---

## 🪝 Hook: an optional step

A hook has a default, so subclasses *may* override it but don't have to.

```python
class HotDrink:
    def prepare(self):
        print("Brew")
        if self.wants_sugar():                # hook
            print("Add sugar")

    def wants_sugar(self): return True        # default answer

class BlackCoffee(HotDrink):
    def wants_sugar(self): return False

BlackCoffee().prepare()   # → Brew
```

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Strategy** | Swaps the *whole* algorithm by composition, at runtime. Template Method changes *steps* by inheritance. |
| **Factory Method** | Often one step inside a template method: the step that creates an object. |

## 🎤 Interview notes

- **Hollywood Principle:** "Don't call us, we'll call you." The base class calls the subclass.
- **Abstract step vs hook:** an abstract step *must* be overridden. A hook *may* be.
- **Trade-off:** inheritance ties subclasses to the base class, so changing the skeleton affects them all.
- **Real examples:** `unittest` (`setUp` → test → `tearDown`), Django class-based views, data pipelines (load → transform → save).

## ✅ Use / ❌ Skip

- ✅ Several classes follow the same steps with small differences.
- ✅ You want to enforce the order.
- ❌ The whole algorithm changes. Use Strategy.
