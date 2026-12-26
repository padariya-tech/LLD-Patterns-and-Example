# Builder Pattern 🧱

> **Say it in one line:** Build a complex object **step by step** with readable methods, then call `build()` to get the finished object.

- **Category:** Creational
- **Picture it:** Ordering at Subway: pick bread, add filling, add sauce, and get the sandwich at the end.
- **Spot it when you hear:** "many optional parameters", "constructor is too long", "build in steps".

---

## 🔴 Problem

A constructor with many options is hard to read and easy to get wrong.

```python
class Pizza:
    def __init__(self, size, cheese, olives, mushrooms, stuffed_crust):
        ...

pizza = Pizza("large", True, False, True, False)   # 😬 what does each flag mean?
```

This is called a **telescoping constructor**: it grows with every new option.

## 🟢 Fix

One small method per option, and a final `build()`.

```python
class Pizza:                                  # 1. the finished product
    def __init__(self, size, toppings, stuffed_crust):
        self.size = size
        self.toppings = toppings
        self.stuffed_crust = stuffed_crust

class PizzaBuilder:                           # 2. collects the options
    def __init__(self):
        self._size = None
        self._toppings = []
        self._stuffed_crust = False

    def size(self, size):
        self._size = size
        return self                           # 3. return self → allows chaining

    def topping(self, name):
        self._toppings.append(name)
        return self

    def stuffed_crust(self):
        self._stuffed_crust = True
        return self

    def build(self):                          # 4. validate, then create
        if self._size is None:
            raise ValueError("Size is required")
        return Pizza(self._size, list(self._toppings), self._stuffed_crust)

pizza = (
    PizzaBuilder()
    .size("large")
    .topping("olives")
    .topping("mushrooms")
    .build()
)
print(pizza.size, pizza.toppings)   # → large ['olives', 'mushrooms']
```

**Adding an option:** add one builder method with a default. Existing calls keep working.

## 🗺️ Diagram

```
PizzaBuilder() ─► .size() ─► .topping() ─► .topping() ─► .build() ─► Pizza
                 └──── each step returns self ────┘      validates
```

## ✍️ Write it from memory

1. Builder stores the options, with defaults
2. Each method sets one option and does `return self`
3. `build()` validates and returns the product

---

## 🐍 Simpler option in Python

Keyword arguments with defaults already solve the readability problem.

```python
from dataclasses import dataclass, field

@dataclass
class Pizza:
    size: str
    toppings: list = field(default_factory=list)
    stuffed_crust: bool = False

pizza = Pizza(size="large", toppings=["olives"])
print(pizza.size)   # → large
```

Choose a real Builder when construction has several steps, conditions, or validation.

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Factory** | Picks a class and creates it in *one call*. Builder takes *many steps*. |
| **Prototype** | Copies a finished object. Builder starts from nothing. |

## 🎤 Interview notes

- **Fluent interface:** the name for chaining methods with `return self`.
- **Director (optional):** a class that stores common recipes, such as `make_margherita(builder)`.
- **Trade-off:** more code, because the builder repeats the product's fields.
- **Real examples:** SQLAlchemy queries (`select(...).where(...).limit(...)`), Java's `StringBuilder` and `HttpRequest.newBuilder()`.

## ✅ Use / ❌ Skip

- ✅ Many optional parts, or parts added conditionally.
- ✅ You want all validation in one place.
- ❌ Only a few fields. Use a constructor or `@dataclass`.
