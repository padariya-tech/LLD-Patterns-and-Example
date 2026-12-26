# Adapter Pattern 🔌

> **Say it in one line:** Wrap a class whose interface doesn't fit, and **translate** calls into the interface your code expects.

- **Category:** Structural
- **Picture it:** A travel plug adapter. You change neither the charger nor the wall socket.
- **Spot it when you hear:** "third-party / legacy class", "different method names", "can't change that code".

---

## 🔴 Problem

Your code calls `pay(dollars)`, but the library offers `send_payment(cents)`.

```python
class PayPalSDK:                              # third-party: you can't edit it
    def send_payment(self, cents):
        print(f"PayPal sent {cents} cents")

def checkout(processor, dollars):
    processor.pay(dollars)

# checkout(PayPalSDK(), 50)   # 😬 AttributeError: no pay() method
```

## 🟢 Fix

Put a small translator class in between.

```python
from abc import ABC, abstractmethod

class PaymentProcessor(ABC):                  # 1. what your code expects
    @abstractmethod
    def pay(self, dollars): ...

class PayPalSDK:                              # 2. what you have
    def send_payment(self, cents):
        print(f"PayPal sent {cents} cents")

class PayPalAdapter(PaymentProcessor):        # 3. the translator
    def __init__(self, sdk):
        self._sdk = sdk

    def pay(self, dollars):
        self._sdk.send_payment(round(dollars * 100))

def checkout(processor: PaymentProcessor, dollars):
    processor.pay(dollars)

checkout(PayPalAdapter(PayPalSDK()), 50)   # → PayPal sent 5000 cents
```

Neither `checkout()` nor `PayPalSDK` had to change.

## 🗺️ Diagram

```
checkout() ── pay(50) ──► PayPalAdapter ── send_payment(5000) ──► PayPalSDK
 (client)                  (translates)                          (adaptee)
```

## ✍️ Write it from memory

1. Adapter implements the **expected** interface
2. It holds the **incompatible** object
3. Each method translates the call and forwards it

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Decorator** | Same interface, *adds behavior*. |
| **Proxy** | Same interface, *controls access*. |
| **Facade** | New, simpler interface over *many* classes. |
| **Bridge** | Planned up front. Adapter fixes a mismatch afterwards. |

**Memory hook:** Adapter *changes* the interface, Decorator *adds* to it, Proxy *guards* it, Facade *simplifies* it.

## 🎤 Interview notes

- **Roles:** Client → Target (`PaymentProcessor`) → Adapter → Adaptee (`PayPalSDK`).
- **Object adapter:** holds the adaptee (code above). Preferred, because it uses composition.
- **Class adapter:** inherits from both target and adaptee. Less flexible.
- **Real examples:** wrapping a payment or SMS SDK, Java's `InputStreamReader` (bytes → characters).

## ✅ Use / ❌ Skip

- ✅ You need a class you can't change, and its interface doesn't match.
- ✅ You want to swap vendors without touching client code.
- ❌ You own both sides. Just make the interfaces match.
