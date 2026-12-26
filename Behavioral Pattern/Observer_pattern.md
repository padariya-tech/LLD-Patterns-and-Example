# Observer Pattern 👀

## 🗣️ "Explain this pattern"

> Observer is a behavioral pattern. When one object changes, all the objects that subscribed to it are notified automatically.
>
> For example, when an order is shipped, we send an email and an SMS. If the order class calls both directly, I have to edit it for every new listener.
>
> With Observer, the order keeps a list of observers and notifies all of them. It is a one-to-many relationship, like YouTube subscribers. One thing to be careful about is unsubscribing, because forgotten observers cause memory leaks.

## 🔴 "What goes wrong without it?"

```python
class Email:
    def send(self, status): print(f"Email: {status}")

class SMS:
    def send(self, status): print(f"SMS: {status}")

class Order:
    def update_status(self, status):
        Email().send(status)                  # 😬 hardcoded
        SMS().send(status)                    # 😬 edit this class for each new listener
```

> The order class creates and calls every listener itself. When the dashboard team wants updates, I must edit `Order`. I also cannot turn a listener on or off at runtime, and I cannot test `Order` without sending emails.

## 💻 "Write the code"

```python
from abc import ABC, abstractmethod

class Observer(ABC):                          # 1. observer interface
    @abstractmethod
    def update(self, status): ...

class EmailObserver(Observer):                # 2. each reacts in its own way
    def update(self, status): print(f"Email: {status}")

class SMSObserver(Observer):
    def update(self, status): print(f"SMS: {status}")

class Order:                                  # 3. subject: keeps the list
    def __init__(self):
        self._observers = []

    def subscribe(self, observer):
        self._observers.append(observer)

    def unsubscribe(self, observer):
        self._observers.remove(observer)

    def update_status(self, status):          # 4. on change, notify everyone
        self.status = status
        for observer in self._observers:
            observer.update(status)

order = Order()
sms = SMSObserver()
order.subscribe(EmailObserver())
order.subscribe(sms)
order.update_status("Shipped")
# → Email: Shipped
# → SMS: Shipped

order.unsubscribe(sms)
order.update_status("Delivered")
# → Email: Delivered
```

## 🗣️ "Explain your code"

> `Observer` is the interface with an `update()` method. `EmailObserver` and `SMSObserver` implement it. `Order` is the subject. It has a list, with `subscribe()` and `unsubscribe()`. When the status changes, it loops over the list and calls `update()`. It does not know which concrete observers are there.

## ✏️ "Draw it"

```
order.update_status("Shipped")
          │
          ▼
        Order ── HAS-A list of ──► Observer   (interface)
      (subject)                       ▲
                        ┌─────────────┼─────────────┐
                  EmailObserver  SMSObserver  DashboardObserver

Key idea: the subject doesn't know the concrete observers
```

## 🏢 "Give me a real project example"

> A stock price alert. Many users watch a stock, and each one has a different target. I also catch errors here, so one failing observer doesn't stop the others.

```python
from abc import ABC, abstractmethod

class Observer(ABC):
    @abstractmethod
    def update(self, symbol, price): ...

class PriceAlert(Observer):
    def __init__(self, user, target):
        self.user, self.target = user, target

    def update(self, symbol, price):
        if price >= self.target:
            print(f"{self.user}: {symbol} reached {price}")

class BrokenObserver(Observer):
    def update(self, symbol, price):
        raise RuntimeError("no network")

class Stock:
    def __init__(self, symbol):
        self.symbol = symbol
        self._observers = []

    def subscribe(self, observer): self._observers.append(observer)

    def set_price(self, price):
        for observer in list(self._observers):   # copy: safe if someone unsubscribes
            try:
                observer.update(self.symbol, price)
            except Exception as error:
                print(f"Observer failed: {error}")

stock = Stock("ABC")
stock.subscribe(PriceAlert("Asha", 100))
stock.subscribe(BrokenObserver())
stock.subscribe(PriceAlert("Ben", 150))
stock.set_price(120)
# → Asha: ABC reached 120
# → Observer failed: no network
```

## 🧩 "Show me the pull model"

> In pull, the subject passes itself, and the observer reads what it needs.

```python
class Order:
    def __init__(self):
        self._observers = []
        self.status = "New"
        self.amount = 500

    def subscribe(self, observer): self._observers.append(observer)

    def update_status(self, status):
        self.status = status
        for observer in self._observers:
            observer.update(self)             # pass the subject, not the data

class Accounts:
    def update(self, order): print(f"Bill {order.amount}")   # reads what it needs

order = Order()
order.subscribe(Accounts())
order.update_status("Shipped")   # → Bill 500
```

| | Push | Pull |
|---|---|---|
| Subject sends | The data | Itself, or just "changed" |
| Good | Simple, observer is independent | Observer takes only what it needs |
| Bad | May send data nobody needs | Observer depends on the subject |

## ⚖️ "What are the pros and cons?"

> The advantages are loose coupling, and listeners that I can add or remove at runtime. The disadvantages are memory leaks if I forget to unsubscribe, no guaranteed order that I should rely on, and a flow that is harder to trace.

## ✅ "When would you use it, and when not?"

> I use it when one change must update several independent parts, such as notifications, UI or logs. I avoid it when there is one fixed listener, or when all the steps must succeed together. Then I use direct calls and a transaction.

## ⚠️ Mistakes to avoid

- Never unsubscribing, so old observers stay in memory.
- Changing the list while looping over it. Loop over a copy.
- Letting one exception stop all the other observers.
- An observer that changes the subject inside `update()`, which can cause an infinite loop.

## ❓ Follow-up questions

**What is the difference between push and pull?**

> In push, the subject sends the data in `update()`, which is what I wrote. In pull, the subject only says that something changed, and the observer asks for the data it needs.

**What is the difference between Observer and Pub-Sub?**

> In Observer, the subject holds its observers directly. In Pub-Sub, a broker such as Kafka sits between them, so they don't know each other.

**What is the difference between Observer and Mediator?**

> Observer is one-to-many notification. Mediator coordinates many objects with each other.

**What if one observer is slow or fails?**

> It can block the others. I would catch errors for each observer, and move slow work to a queue or a background task.

**Can you give a real example?**

> `addEventListener` in JavaScript, Django signals, and stock price alerts.

**How do you prevent memory leaks?**

> I unsubscribe when the observer is no longer needed, or I store weak references, for example with `weakref.WeakSet`.

**Is it synchronous or asynchronous?**

> The basic version is synchronous: the subject waits for each observer. For slow work such as email, the observer only adds a job to a queue.

**How do you make it thread-safe?**

> I use a lock when I add or remove observers. I copy the list inside the lock and notify outside it, so a slow observer doesn't hold the lock.

**How would you scale it to millions of users?**

> I would use Pub-Sub with a broker such as Kafka. The service publishes one event, and separate workers send the notifications.

**What if a notification must not be lost?**

> A simple observer cannot guarantee that. I save the event in the database in the same transaction as the change, and a worker sends it with retries. This is called the outbox pattern.

**Should the observers run in a specific order?**

> They should not depend on order. If one step must run before another, I call them directly in that order.

**Which LLD problems use it?**

> Order notifications, stock alerts, "notify me when available" in shopping, auctions, and a cricket score board.
