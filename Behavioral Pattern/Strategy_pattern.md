# Strategy Pattern 🎯

> **Say it in one line:** Put each version of an algorithm in its own class behind one interface, so you can **swap them at runtime**.

- **Category:** Behavioral
- **Picture it:** Google Maps. Same destination, but you choose drive, walk, or cycle.
- **Spot it when you hear:** "different ways to do the same thing", "choose at runtime", "long if/elif on type".

---

## 🔴 Problem

One method knows every option and grows forever.

```python
class PaymentProcessor:
    def pay(self, method, amount):
        if method == "upi":
            print(f"Paid {amount} by UPI")
        elif method == "card":
            print(f"Paid {amount} by Card")
        # 😬 every new method means editing this tested code
```

## 🟢 Fix

Each branch becomes a class. The main class just calls the one it holds.

```python
from abc import ABC, abstractmethod

class PaymentStrategy(ABC):                   # 1. common interface
    @abstractmethod
    def pay(self, amount): ...

class UPIPayment(PaymentStrategy):            # 2. one class per option
    def pay(self, amount): print(f"Paid {amount} by UPI")

class CardPayment(PaymentStrategy):
    def pay(self, amount): print(f"Paid {amount} by Card")

class PaymentProcessor:                       # 3. context: holds and delegates
    def __init__(self, strategy: PaymentStrategy):
        self.strategy = strategy

    def set_strategy(self, strategy: PaymentStrategy):
        self.strategy = strategy

    def pay(self, amount):
        self.strategy.pay(amount)

processor = PaymentProcessor(UPIPayment())
processor.pay(100)   # → Paid 100 by UPI

processor.set_strategy(CardPayment())
processor.pay(200)   # → Paid 200 by Card
```

**Adding PayPal:** one new class. `PaymentProcessor` stays the same.

## 🗺️ Diagram

```
PaymentProcessor ── HAS-A ──► PaymentStrategy   (interface)
   (context)                        ▲
                         ┌──────────┼──────────┐
                        UPI        Card      PayPal

Key idea: composition + delegation
```

## ✍️ Write it from memory

1. Strategy interface
2. One class per algorithm
3. Context holds a strategy and calls it

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **State** | Same code shape. In Strategy the *client* chooses. In State the object *moves by itself*. |
| **Template Method** | Changes some *steps* by inheritance. Strategy swaps the *whole* algorithm by composition. |
| **Factory** | Decides which object to *create*. Strategy decides how work is *done*. |

## 🎤 Interview notes

- **Interface** = what operations are required. **Composition** = one object using another.
- **Principles:** Open/Closed, and composition over inheritance.
- **Works well with Factory:** the factory picks the strategy, the context runs it.
- **In Python:** a plain function is often enough, as in `sorted(items, key=len)`.
- **Real examples:** payment methods, discount rules, route planning, Java's `Comparator`.

## ✅ Use / ❌ Skip

- ✅ Several algorithms do the same job in different ways.
- ✅ You want to test each one alone.
- ❌ There is only one algorithm, or each option is a one-line function.
