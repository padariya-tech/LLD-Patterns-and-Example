# Strategy Pattern 🎯

## 🗣️ "Explain this pattern"

> Strategy is a behavioral pattern. It puts each version of an algorithm in its own class behind a common interface, so I can swap them at runtime.
>
> For example, a payment processor supports UPI and card. If I use if-else in one method, I have to edit tested code for every new payment method.
>
> With Strategy, each method is a separate class, and the processor just calls the one it holds. I would use it for payments, discounts or route planning. If there is only one algorithm, I don't need it.

## 🔴 "What goes wrong without it?"

```python
class PaymentProcessor:
    def pay(self, method, amount):
        if method == "upi":
            print(f"Paid {amount} by UPI")
        elif method == "card":
            print(f"Paid {amount} by Card")
        # 😬 every new method means editing this tested code
```

> All the logic is in one method. For every new payment type I edit code that already works, and I may break UPI while adding PayPal. I also cannot test one type alone.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> `PaymentStrategy` is the interface. `UPIPayment` and `CardPayment` are the strategies. `PaymentProcessor` is the context: it holds a strategy and calls its `pay()` method. With `set_strategy()`, I can change from UPI to card at runtime.

## ✏️ "Draw it"

```
PaymentProcessor ── HAS-A ──► PaymentStrategy   (interface)
   (context)                        ▲
                         ┌──────────┼──────────┐
                        UPI        Card      PayPal

Key idea: composition + delegation
```

## 🏢 "Give me a real project example"

> Parking lot pricing. The fee can be hourly or a flat rate, and the business may add more rules. The parking lot doesn't calculate the fee itself. It asks its strategy.

```python
from abc import ABC, abstractmethod

class PricingStrategy(ABC):
    @abstractmethod
    def fee(self, hours): ...

class HourlyPricing(PricingStrategy):
    def __init__(self, rate):
        self.rate = rate

    def fee(self, hours): return hours * self.rate

class FlatPricing(PricingStrategy):
    def __init__(self, amount):
        self.amount = amount

    def fee(self, hours): return self.amount

class ParkingLot:
    def __init__(self, pricing: PricingStrategy):
        self.pricing = pricing

    def checkout(self, hours): return self.pricing.fee(hours)

print(ParkingLot(HourlyPricing(20)).checkout(5))   # → 100
print(ParkingLot(FlatPricing(50)).checkout(5))     # → 50
```

## 🧩 "How do you choose the strategy without if-else?"

> I use a dictionary, which works as a small factory. In Python, a simple strategy can also be just a function.

```python
def regular(amount): return amount
def vip(amount): return amount * 80 // 100

DISCOUNTS = {"regular": regular, "vip": vip}

def final_price(customer, amount):
    return DISCOUNTS[customer](amount)

print(final_price("vip", 100))       # → 80
print(final_price("regular", 100))   # → 100
```

> I use classes when a strategy has its own settings or several methods. Otherwise functions are enough.

## ⚖️ "What are the pros and cons?"

> The advantages are no long if-else, each algorithm can be tested alone, and I can change it at runtime. The disadvantages are more classes, and the client must know which strategies exist.

## ✅ "When would you use it, and when not?"

> I use it when there are several ways to do the same task, such as payment, pricing, sorting or routing. I avoid it when there is one algorithm, or two simple cases that will not change.

## ⚠️ Mistakes to avoid

* Keeping the if-else inside the context. Then nothing has improved.

* Creating the strategy inside the context. Pass it in instead.

* Strategies that need very different inputs. That usually means the interface is wrong.

* Changing the context's data from inside a strategy.

## ❓ Follow-up questions

**How do you add a new payment method?**

> I add one new class, such as `PayPalPayment`. `PaymentProcessor` does not change. This follows the Open/Closed Principle.

**What is the difference between Strategy and State?**

> The code looks the same. In Strategy, the client chooses the behavior. In State, the object moves from one state to another by itself.

**What is the difference between Strategy and Template Method?**

> Strategy swaps the whole algorithm using composition. Template Method changes some steps using inheritance.

**Does Strategy remove all if-else?**

> Not always. Something still has to choose the strategy. I usually put that choice in one place, in a factory.

**Can you give a real example?**

> Java's `Comparator`. In Python, `sorted(items, key=len)` is the same idea, using a function.

**How do you pass data to a strategy?**

> I pass only what it needs as method arguments. If it needs many values, I pass a small object, such as an order.

**What if a user pays with two methods, such as wallet and card?**

> I create a `SplitPayment` strategy that holds other strategies and divides the amount. That is Strategy combined with Composite.

**How do you test it?**

> I test each strategy alone with simple inputs. For the context, I pass a fake strategy and check that it is called.

**What if no strategy is selected?**

> I use a sensible default, or require one in the constructor. I don't leave it as `None`, because it fails later.

**Is a strategy shared or created each time?**

> If it has no state, I can share one object. If it stores data for one request, I create a new one each time.

**What is the difference between Strategy and Command?**

> Strategy is a way to do a task. Command is a request that I can store, queue and undo.

**What is the difference between Strategy and Decorator?**

> Strategy replaces the behavior. Decorator adds a layer on top of it.

**Which LLD problems use it?**

> Parking lot pricing, ride fares, splitting expenses in Splitwise, payment methods, and cache eviction such as LRU and LFU.
