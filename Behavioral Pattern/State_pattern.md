# State Pattern 🚦

## 🗣️ "Explain this pattern"

> State is a behavioral pattern. It lets an object change its behavior when its internal state changes, by giving each state its own class.
>
> For example, a traffic light can be red, green or yellow. If I use if-else, every method repeats the same checks, and a new state means editing all of them.
>
> With State, each class knows its own behavior and what comes next. I would use it for a vending machine or an order lifecycle. For two simple states, a boolean is enough.

## 🔴 "What goes wrong without it?"

```python
class TrafficLight:
    def __init__(self):
        self.state = "red"

    def next(self):
        if self.state == "red": self.state = "green"
        elif self.state == "green": self.state = "yellow"
        else: self.state = "red"

    def can_go(self):
        if self.state == "red": return False   # 😬 same if/elif in each method
        elif self.state == "green": return True
        else: return False
```

> The same if-else is in every method. If I add a blinking state, I must edit all of them, and if I forget one, the light behaves wrongly. The rules for one color are spread across the class.

## 💻 "Write the code"

```python
from abc import ABC, abstractmethod

class State(ABC):                             # 1. state interface
    @abstractmethod
    def next(self, light): ...

    @abstractmethod
    def can_go(self): ...

class Red(State):                             # 2. one class per state
    def next(self, light): light.state = Green()
    def can_go(self): return False

class Green(State):
    def next(self, light): light.state = Yellow()
    def can_go(self): return True

class Yellow(State):
    def next(self, light): light.state = Red()
    def can_go(self): return False

class TrafficLight:                           # 3. context: delegates
    def __init__(self):
        self.state = Red()

    def next(self): self.state.next(self)
    def can_go(self): return self.state.can_go()

light = TrafficLight()
print(light.can_go())   # → False
light.next()            # red → green
print(light.can_go())   # → True
```

## 🗣️ "Explain your code"

> `State` is the interface. `Red`, `Green` and `Yellow` implement it. `TrafficLight` is the context: it holds the current state and passes every call to it. When I call `next()`, the red state sets the light's state to green. So the transition logic is inside the states, and the light has no if-else.

## ✏️ "Draw it"

```
TrafficLight ── HAS-A ──► current State

   ┌──► Red ──► Green ──► Yellow ──┐
   └───────────────────────────────┘
      each state sets the next one
```

## 🏢 "Give me a real project example"

> A vending machine. This is the most common LLD question for State. Every action behaves differently depending on whether there is money in the machine.

```python
class State:                                  # default: every action is rejected
    def insert_coin(self, machine): print("Not allowed now")
    def select_item(self, machine): print("Not allowed now")

class NoCoin(State):
    def insert_coin(self, machine):
        print("Coin accepted")
        machine.state = HasCoin()

class HasCoin(State):
    def select_item(self, machine):
        machine.stock -= 1
        print("Item given")
        machine.state = NoCoin() if machine.stock > 0 else SoldOut()

class SoldOut(State):
    def insert_coin(self, machine): print("Sold out, coin returned")

class VendingMachine:
    def __init__(self, stock):
        self.stock = stock
        self.state = NoCoin() if stock > 0 else SoldOut()

    def insert_coin(self): self.state.insert_coin(self)
    def select_item(self): self.state.select_item(self)

machine = VendingMachine(stock=1)
machine.select_item()   # → Not allowed now
machine.insert_coin()   # → Coin accepted
machine.select_item()   # → Item given
machine.insert_coin()   # → Sold out, coin returned
```

> The base class rejects every action, so each state overrides only what it allows. Invalid actions are handled automatically.

## 🧩 "Is there a simpler way than classes?"

> Yes, a transition table. If the states differ only in which state comes next, a dictionary is shorter. If each state has its own behavior, I use classes.

```python
TRANSITIONS = {
    ("placed", "ship"): "shipped",
    ("placed", "cancel"): "cancelled",
    ("shipped", "deliver"): "delivered",
}

def move(state, action):
    if (state, action) not in TRANSITIONS:
        raise ValueError(f"Cannot {action} when {state}")
    return TRANSITIONS[(state, action)]

print(move("placed", "ship"))   # → shipped
try:
    move("shipped", "cancel")
except ValueError as error:
    print(error)   # → Cannot cancel when shipped
```

## ⚖️ "What are the pros and cons?"

> The advantages are no repeated if-else, the rules for each state are in one place, and invalid actions are easy to block. The disadvantages are more classes, and states that know about each other.

## ✅ "When would you use it, and when not?"

> I use it when behavior depends on the state and there are several states and actions, such as orders, vending machines or ATMs. I avoid it for two or three simple states. An enum or a boolean is enough.

## ⚠️ Mistakes to avoid

- Keeping an if-else on the state inside the context.
- Letting the client set the state directly, which skips the rules.
- Storing data such as stock in a state object. Keep it in the context.
- Forgetting invalid actions. The interviewer will ask about them.

## ❓ Follow-up questions

**What is the difference between State and Strategy?**

> The structure is the same. In Strategy, the client chooses, and strategies don't know each other. In State, the states change by themselves and know what comes next.

**Who should control the transitions?**

> Either the states or the context. In my code the states do it. If I want all the rules in one place, I put them in the context.

**How do you add a new state?**

> I add a new class and update the state that leads to it. The context does not change.

**How do you handle an invalid action?**

> That state raises an error. For example, `cancel()` on a delivered order is not allowed, so the `Delivered` class rejects it.

**Can you give a real example?**

> A vending machine, an order status, a media player, and a TCP connection.

**Should you create a new state object each time?**

> If the state has no data, I can create each one once and reuse it. Creating new ones is simpler and is fine for small cases.

**How do you save the state in a database?**

> I save its name, such as "shipped". When I load the order, a small dictionary maps the name back to the state class.

**What if two requests change the state at the same time?**

> I update the row only if the state is still what I expect, for example "set shipped where status is placed". If no row changes, another request was first. This is optimistic locking.

**What is a finite state machine?**

> It is a model with a fixed number of states, and events that move it from one state to another. The State pattern is an object-oriented way to write one.

**How do you run code when entering or leaving a state?**

> I add `on_enter` and `on_exit` methods to the state, and the context calls them in one `change_state()` method. That is also a good place for logging.

**How do you test it?**

> I test each state alone: the allowed actions, the next state, and the rejected actions.

**Which LLD problems use it?**

> Vending machine, ATM, elevator, order status, traffic light, and a media player.
