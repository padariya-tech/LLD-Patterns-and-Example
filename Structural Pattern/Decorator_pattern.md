# Decorator Pattern 🎁

> **Say it in one line:** Add behavior to an object by **wrapping** it in another object with the **same interface**.

- **Category:** Structural
- **Picture it:** Start with a latte, wrap it with milk, then with caramel. Each layer adds its own cost.
- **Spot it when you hear:** "optional add-ons", "any combination", "add features at runtime".

---

## 🔴 Problem

Every combination of add-ons needs its own subclass.

```python
class Latte: ...
class LatteWithMilk(Latte): ...
class LatteWithCaramel(Latte): ...
class LatteWithMilkAndCaramel(Latte): ...
# 😬 n add-ons → up to 2ⁿ classes
```

## 🟢 Fix

Each add-on is a wrapper, and wrappers can be stacked.

```python
from abc import ABC, abstractmethod

class Beverage(ABC):                          # 1. shared interface
    @abstractmethod
    def cost(self): ...

class Latte(Beverage):                        # 2. base object
    def cost(self): return 100

class AddOn(Beverage):                        # 3. decorator: IS-A and HAS-A Beverage
    def __init__(self, drink: Beverage):
        self.drink = drink

class Milk(AddOn):                            # 4. inner result + its own extra
    def cost(self): return self.drink.cost() + 10

class Caramel(AddOn):
    def cost(self): return self.drink.cost() + 20

order = Latte()
order = Milk(order)
order = Caramel(order)
print(order.cost())   # → 130
```

**Adding whipped cream:** one new class that works with every existing combination.

## 🗺️ Diagram

```
              Beverage
                 ▲
       ┌─────────┴─────────┐
     Latte               AddOn ── HAS-A ──► Beverage
  (base object)            ▲
                 ┌─────────┼───────────┐
               Milk     Caramel   WhippedCream

Wrapping at runtime:   Caramel( Milk( Latte ) )
cost():                20   +   10  + 100   = 130
```

## ✍️ Write it from memory

1. Shared interface
2. Base object
3. Decorator implements the interface **and** holds an object of it
4. Each method = inner result + something extra

**Memory hook:** IS-A + HAS-A the same type.

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Proxy** | Same structure, but *controls access* instead of adding features. |
| **Adapter** | *Changes* the interface. Decorator keeps it. |
| **Strategy** | *Replaces* one behavior. Decorator *stacks* several. |
| **Composite** | Holds many children. Decorator wraps exactly one object. |

## 🎤 Interview notes

- **Principles:** composition over inheritance, and Open/Closed.
- **Order can matter:** compress-then-encrypt is not the same as encrypt-then-compress.
- **Python's `@decorator`:** a related idea applied to functions. It is not exactly the GoF pattern.
- **Trade-off:** many layers make debugging harder.
- **Real examples:** Java I/O (`new BufferedReader(new FileReader(path))`), web middleware, scrollbars on UI widgets.

## ✅ Use / ❌ Skip

- ✅ Features are optional and combine freely.
- ✅ You want to add behavior to one object, not the whole class.
- ❌ There are only one or two fixed variants. Subclass instead.
