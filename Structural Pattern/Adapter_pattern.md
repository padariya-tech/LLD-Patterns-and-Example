# Adapter Pattern 🔌

## 🗣️ "Explain this pattern"

> Adapter is a structural pattern. It lets two classes with incompatible interfaces work together, by translating one interface into the other.
>
> For example, my code calls `pay()` with dollars, but the PayPal SDK has `send_payment()` with cents. I cannot change the SDK, and I don't want to change my checkout code.
>
> So I write an adapter class between them, like a travel plug adapter. I would use it for third-party SDKs and legacy code. If I own both sides, I would just make the interfaces match.

## 🔴 "What goes wrong without it?"

```python
class PayPalSDK:                              # third-party: you can't edit it
    def send_payment(self, cents):
        print(f"PayPal sent {cents} cents")

def checkout(processor, dollars):
    processor.pay(dollars)

# checkout(PayPalSDK(), 50)   # 😬 AttributeError: no pay() method
```

> `checkout()` calls `pay()`, but the SDK has only `send_payment()`, so the call fails. The unit is also different: dollars and cents. If I add an if-else to `checkout()` for each provider, it grows with every new provider.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> `PaymentProcessor` is the interface my code expects. `PayPalSDK` is the class I cannot change. `PayPalAdapter` implements my interface and holds the SDK object. Its `pay()` method converts dollars to cents and calls `send_payment()`. Neither `checkout()` nor the SDK has to change.

## ✏️ "Draw it"

```
checkout() ── pay(50) ──► PayPalAdapter ── send_payment(5000) ──► PayPalSDK
 (client)                  (translates)                          (adaptee)
```

## 🏢 "Give me a real project example"

> Supporting two payment gateways. Their method names, units and results are different. Each one gets an adapter, so the rest of the application sees the same interface and the same result.

```python
from abc import ABC, abstractmethod

class StripeSDK:                              # third-party
    def charge(self, cents): return {"status": "succeeded"}

class RazorpaySDK:                            # third-party
    def create_payment(self, amount): return "OK"

class PaymentGateway(ABC):                    # our interface
    @abstractmethod
    def pay(self, amount) -> bool: ...

class StripeAdapter(PaymentGateway):
    def __init__(self, sdk): self._sdk = sdk

    def pay(self, amount):
        return self._sdk.charge(round(amount * 100))["status"] == "succeeded"

class RazorpayAdapter(PaymentGateway):
    def __init__(self, sdk): self._sdk = sdk

    def pay(self, amount):
        return self._sdk.create_payment(amount) == "OK"

for gateway in [StripeAdapter(StripeSDK()), RazorpayAdapter(RazorpaySDK())]:
    print(gateway.pay(50))
# → True
# → True
```

## 🧩 "Show me a class adapter"

> A class adapter inherits from the class it adapts, instead of holding it. It is shorter, but it is tied to that one class and exposes all of its methods.

```python
class PayPalSDK:
    def send_payment(self, cents): print(f"PayPal sent {cents} cents")

class PayPalAdapter(PayPalSDK):               # inherits instead of holding
    def pay(self, dollars):
        self.send_payment(round(dollars * 100))

PayPalAdapter().pay(50)   # → PayPal sent 5000 cents
```

## ⚖️ "What are the pros and cons?"

> The advantages are that I don't change existing code, the translation is in one place, and I can change vendors easily. The disadvantages are an extra class for each integration and one more layer.

## ✅ "When would you use it, and when not?"

> I use it for third-party SDKs, legacy code, or moving slowly from an old API to a new one. I avoid it when I own both sides, because then I can simply change the interface.

## ⚠️ Mistakes to avoid

- Putting business logic, such as discounts, in the adapter. It should only translate.
- Translating only method names. Also translate units, results and **errors**.
- Using `int(19.99 * 100)`, which gives 1998. Use `round()`, or `Decimal` for real money.
- Letting vendor objects leak out to the client.

## ❓ Follow-up questions

**What is the difference between an object adapter and a class adapter?**

> An object adapter holds the other class as a field, so it uses composition. A class adapter inherits from both. I prefer the object adapter because it is more flexible.

**What is the difference between Adapter and Decorator?**

> Adapter changes the interface. Decorator keeps the same interface and adds behavior.

**What is the difference between Adapter and Facade?**

> Adapter makes one class fit an interface I already expect. Facade gives a new, simpler interface over many classes.

**What is the difference between Adapter and Bridge?**

> Adapter fixes a mismatch between classes that already exist. Bridge is planned from the start.

**Can you give a real example?**

> Wrapping Stripe and PayPal behind one payment interface. In Java, `InputStreamReader` adapts a byte stream to a character stream.

**How do you handle errors from the SDK?**

> The adapter catches the vendor's exceptions and raises my own, such as `PaymentFailed`. The client should not know about vendor errors.

**How do you test it?**

> I pass a fake SDK to the adapter and check that it is called with the correct values, for example 5000 for 50 dollars.

**What is a two-way adapter?**

> It supports both interfaces, so each side can use the other. It is rare, but useful during a migration.

**Which SOLID principles does it follow?**

> Open/Closed, because I add a vendor with a new class. Single Responsibility, because the translation is separate. And Dependency Inversion, because the client depends on my interface.

**What is the difference between Adapter and Proxy?**

> Adapter changes the interface. Proxy keeps the same interface and controls access.

**What if the vendor lacks a feature that your interface needs?**

> If I can build it from other calls, I do that in the adapter. If not, I raise a clear error, or split my interface into smaller ones.
