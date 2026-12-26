# Observer Pattern 👀

> **Say it in one line:** When one object changes, **all its subscribers are notified automatically**.

- **Category:** Behavioral
- **Picture it:** A YouTube channel. It uploads once and every subscriber gets notified.
- **Spot it when you hear:** "notify", "subscribe", "when X changes, update Y and Z".

---

## 🔴 Problem

The order must know everyone who cares about it.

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

## 🟢 Fix

The order keeps a list and notifies whoever is on it.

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

**Adding a dashboard:** one new class plus `subscribe()`. `Order` stays the same.

## 🗺️ Diagram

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

## ✍️ Write it from memory

1. Observer interface with `update()`
2. Subject has a list, `subscribe()`, and `unsubscribe()`
3. On change, loop and call `update()`

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Pub-Sub** | A broker sits in between, so the two sides never meet. In Observer the subject holds its observers. |
| **Mediator** | Coordinates *many-to-many*. Observer is *one-to-many*. |
| **Chain of Responsibility** | Goes to handlers one by one and may stop. Observer tells *everyone*. |

## 🎤 Interview notes

- **Push:** the subject sends the data, as in `update(status)`.
- **Pull:** the subject only says "changed", and observers ask for what they need.
- **Trap 1:** forgetting to unsubscribe causes memory leaks (the "lapsed listener" problem).
- **Trap 2:** one failing or slow observer can block the rest.
- **Real examples:** `addEventListener` in JavaScript, Django signals, stock price alerts.

## ✅ Use / ❌ Skip

- ✅ Several objects react to one object's changes.
- ✅ Listeners come and go at runtime.
- ❌ There is one fixed listener. Call it directly.
