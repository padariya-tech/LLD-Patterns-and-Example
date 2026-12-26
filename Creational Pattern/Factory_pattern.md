# Factory Pattern 🏭

> **Say it in one line:** Put object creation in **one place**, so the client says *what* it wants and the factory decides *which class* to create.

- **Category:** Creational
- **Picture it:** You order "a pizza" in a delivery app. You never pick the kitchen or the chef.
- **Spot it when you hear:** "create an object based on type / input / config".

---

## 🔴 Problem

The same creation `if/elif` is copied everywhere an object is needed.

```python
class UPI: ...
class Card: ...

def checkout(method):
    if method == "upi":
        payment = UPI()
    elif method == "card":
        payment = Card()

def refund(method):
    if method == "upi":          # 😬 same if/elif again
        payment = UPI()
    elif method == "card":
        payment = Card()
```

Adding PayPal means finding and editing every copy.

## 🟢 Fix

One factory owns the "name → class" decision.

```python
from abc import ABC, abstractmethod

class Payment(ABC):                           # 1. common interface
    @abstractmethod
    def pay(self, amount): ...

class UPI(Payment):                           # 2. concrete classes
    def pay(self, amount): print(f"Paid {amount} by UPI")

class Card(Payment):
    def pay(self, amount): print(f"Paid {amount} by Card")

class PaymentFactory:                         # 3. the only place that creates
    _types = {"upi": UPI, "card": Card}

    @classmethod
    def create(cls, method) -> Payment:
        if method not in cls._types:
            raise ValueError(f"Unknown payment method: {method}")
        return cls._types[method]()

payment = PaymentFactory.create("upi")
payment.pay(100)   # → Paid 100 by UPI
```

**Adding PayPal:** write one class and add one entry to `_types`. Client code stays the same.

## 🗺️ Diagram

```
            Client
              │  "upi"
              ▼
        PaymentFactory
              │
       ┌──────┼───────┐
       ▼      ▼       ▼
      UPI    Card   PayPal

Key question: "Which object should I create?"

Factory + Strategy together:
Client → Factory → Strategy → Context
```

## ✍️ Write it from memory

1. Common interface
2. Concrete classes
3. Factory with a `{name: Class}` dict and a `create()` method

---

## 🧩 Three kinds of factory

| Kind | What it does | Example |
|---|---|---|
| **Simple Factory** | One method picks the class (the code above) | `PaymentFactory.create("upi")` |
| **Factory Method** | Subclasses override a creation method | `EmailApp.create_sender()` returns `EmailSender` |
| **Abstract Factory** | Creates a *family* of matching objects | `MacFactory` makes `MacButton` + `MacCheckbox` |

Simple Factory is not one of the original GoF patterns. Factory Method and Abstract Factory are. Interviewers often ask about this.

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Builder** | Builds *one complex object* step by step. Factory picks *which class*. |
| **Strategy** | Decides *how work is done*. Factory often creates the strategy. |
| **Prototype** | Copies an existing object. Factory creates a new one. |

## 🎤 Interview notes

- **Principle:** the client depends on the interface (`Payment`), not on concrete classes (`UPI`).
- **Trade-off:** one extra layer, which is wasted if only one class ever exists.
- **Real examples:** `logging.getLogger()`, `document.createElement()`, picking a DB driver from config.

## ✅ Use / ❌ Skip

- ✅ The class depends on input or config, and more types may come.
- ✅ Creation has setup logic you don't want to repeat.
- ❌ There is only one type. Call its constructor.
