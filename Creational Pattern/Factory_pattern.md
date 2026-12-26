# Factory Pattern 🏭

## 🗣️ "Explain this pattern"

> Factory is a creational pattern. It keeps object creation in one place, so the client says what it wants and the factory decides which class to create.
>
> The problem it solves is repeated if-else. If checkout and refund both check whether the method is UPI or card and create the object themselves, then adding PayPal means changing every place.
>
> With a factory, I add one class and register it once. I would use it for payment methods, notification types, or choosing a database driver. The downside is an extra layer, which is not worth it if there is only one class.

## 🔴 "What goes wrong without it?"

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

> The same if-else is in both `checkout` and `refund`. If I add PayPal, I must find and edit every copy, and if I miss one, I create a bug. The client also depends on every concrete class.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> `Payment` is the common interface. `UPI` and `Card` implement it. `PaymentFactory` has a dictionary from name to class, and `create()` looks up the class and returns an object. The client only knows the `Payment` interface, not the concrete classes.

## ✏️ "Draw it"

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

## 🏢 "Give me a real project example"

> A notification service. The user's preference can be email, SMS or push. Here each class registers itself, so I add a new type without editing the factory at all.

```python
from abc import ABC, abstractmethod

class Notification(ABC):
    @abstractmethod
    def send(self, message): ...

class NotificationFactory:
    _types = {}

    @classmethod
    def register(cls, name):                  # used as a decorator
        def wrapper(klass):
            cls._types[name] = klass
            return klass
        return wrapper

    @classmethod
    def create(cls, name):
        if name not in cls._types:
            raise ValueError(f"Unknown type: {name}")
        return cls._types[name]()

@NotificationFactory.register("email")
class Email(Notification):
    def send(self, message): print(f"Email: {message}")

@NotificationFactory.register("sms")
class SMS(Notification):
    def send(self, message): print(f"SMS: {message}")

for preference in ["email", "sms"]:
    NotificationFactory.create(preference).send("Order shipped")
# → Email: Order shipped
# → SMS: Order shipped
```

## 🧩 "Explain Simple Factory, Factory Method and Abstract Factory"

> In a Simple Factory, one class creates the object based on a name or type. In Factory Method, the parent class defines the steps, and each subclass decides which object to create. In Abstract Factory, one factory creates a whole family of related objects that match each other.

**Remember it with food:** 🍕

| | Real life | You get | Who decides |
|---|---|---|---|
| **Simple Factory** | One shop counter: you say "cheese pizza" | One item | The name you give |
| **Factory Method** | Delhi and Mumbai branches: same order steps, each makes its own pizza | One item | The subclass |
| **Abstract Factory** | Combo meal: Italian gives pizza + tiramisu, Indian gives curry + gulab jamun | A matching set | The factory you pass |

The code at the top of this page is a Simple Factory. The other two are below.

### 1. Factory Method

> Factory Method is used when a parent class has common steps, but the object used in those steps is different. The child class decides which object to create. For example, road logistics creates a truck and sea logistics creates a ship.

**Situation:** every delivery is planned the same way: get a vehicle, load it, deliver. Only the vehicle is different.

**Without it,** `plan()` must know every vehicle:

```python
def plan(kind):
    if kind == "road": vehicle = Truck()
    elif kind == "sea": vehicle = Ship()      # 😬 a new vehicle means editing this
    print("Loading goods")
    vehicle.deliver()
```

**With it,** the parent keeps the common steps and each child chooses the vehicle:

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def deliver(self): ...

class Truck(Vehicle):
    def deliver(self): print("Truck delivers by road")

class Ship(Vehicle):
    def deliver(self): print("Ship delivers by sea")

class Logistics(ABC):
    @abstractmethod
    def create_vehicle(self): ...             # the factory method

    def plan(self):                           # common steps
        vehicle = self.create_vehicle()       # the child decides
        print("Loading goods")
        vehicle.deliver()

class RoadLogistics(Logistics):
    def create_vehicle(self): return Truck()

class SeaLogistics(Logistics):
    def create_vehicle(self): return Ship()

RoadLogistics().plan()
# → Loading goods
# → Truck delivers by road
SeaLogistics().plan()
# → Loading goods
# → Ship delivers by sea
```

**What happens in `RoadLogistics().plan()`:**

1. `RoadLogistics` has no `plan()`, so the parent's version runs.
2. The parent calls `self.create_vehicle()`.
3. `self` is a `RoadLogistics` object, so its version runs and returns a `Truck`.
4. The parent loads the goods and calls `deliver()`, without knowing it is a truck.

**To add air delivery:** write `Plane` and `AirLogistics`. `plan()` doesn't change.

### 2. Abstract Factory

> Abstract Factory is used when I need several related objects that must match. I pass one factory, and it creates the whole family. For example, a Mac factory creates a Mac button and a Mac checkbox.

**Situation:** an app runs on Mac and Windows. The button and checkbox on a screen must have the same style.

**Without it,** each item is chosen separately, so they can be mixed by mistake:

```python
class MacButton: ...
class WindowsCheckbox: ...

button = MacButton()
checkbox = WindowsCheckbox()                  # 😬 the styles don't match
```

**With it,** one factory makes the full matching set:

```python
from abc import ABC, abstractmethod

class MacButton:
    def draw(self): print("Mac button")

class MacCheckbox:
    def draw(self): print("Mac checkbox")

class WindowsButton:
    def draw(self): print("Windows button")

class WindowsCheckbox:
    def draw(self): print("Windows checkbox")

class UIFactory(ABC):                         # every factory must make both
    @abstractmethod
    def create_button(self): ...

    @abstractmethod
    def create_checkbox(self): ...

class MacFactory(UIFactory):
    def create_button(self): return MacButton()
    def create_checkbox(self): return MacCheckbox()

class WindowsFactory(UIFactory):
    def create_button(self): return WindowsButton()
    def create_checkbox(self): return WindowsCheckbox()

class Screen:
    def __init__(self, factory: UIFactory):
        self.button = factory.create_button()
        self.checkbox = factory.create_checkbox()

    def show(self):
        self.button.draw()
        self.checkbox.draw()

Screen(MacFactory()).show()
# → Mac button
# → Mac checkbox
```

**What happens in `Screen(MacFactory())`:**

1. I choose the factory **once**.
2. `Screen` asks that factory for a button and gets a Mac button.
3. It asks the **same** factory for a checkbox and gets a Mac checkbox.
4. `Screen` never names a Mac or Windows class, so it can't mix them.

**To add Linux:** write `LinuxButton`, `LinuxCheckbox` and `LinuxFactory`. `Screen` doesn't change.

### 3. Factory Method vs Abstract Factory

| | Factory Method | Abstract Factory |
|---|---|---|
| Creates | One object (a vehicle) | A matching set (button + checkbox) |
| It is | One **method** that a child overrides | An **object** with several create methods |
| Uses | Inheritance: the child decides | Composition: I pass the factory in |
| Easy to add | A new type (`Plane`) | A new family (Linux) |

**How they connect:** `create_button()` in `MacFactory` is a method that a child class overrides. So an Abstract Factory is often a group of factory methods in one object.

**To choose, ask:** do I need **one object** or a **matching set**? One object → Factory Method. Matching set → Abstract Factory.

## ⚖️ "What are the pros and cons?"

> The advantages are that creation is in one place, the client depends only on an interface, and new types are easy to add. The disadvantages are more classes and one more step to follow when reading the code.

## ✅ "When would you use it, and when not?"

> I use it when the class depends on input or config, when more types are likely, or when creation needs setup logic. I avoid it when there is only one class, because calling the constructor is simpler.

## ⚠️ Mistakes to avoid

- Calling a Simple Factory a "Factory Method". Explain the difference first.
- Returning `None` for an unknown type. Raise a clear error.
- Putting business logic inside the factory. It should only create objects.
- Having the client check the type after creation. That defeats the purpose.

## ❓ Follow-up questions

**How do you add a new type?**

> I write a new class, such as `PayPal`, and add one entry to the dictionary. The client code does not change.

**What is the difference between Factory and Builder?**

> Factory decides which class to create, in one call. Builder creates one complex object, step by step.

**What is the difference between Factory and Strategy?**

> Factory is about creating an object. Strategy is about how the work is done. They work well together: the factory creates the strategy and the context uses it.

**Which SOLID principle does it follow?**

> Mainly Dependency Inversion, because the client depends on an interface and not on concrete classes. It also supports Open/Closed, because client code does not change when I add a type.

**Does a factory with if-else break Open/Closed?**

> Strictly, yes, because I edit the factory for each new type. But the change is in only one place. With registration, I don't have to edit even the factory.

**When do you choose Abstract Factory over Factory Method?**

> Abstract Factory is for several related objects that must match. Factory Method is for one object.

**What is the disadvantage of Abstract Factory?**

> Adding a new family is easy, but adding a new product, such as a slider, means changing every factory.

**What if the classes need different constructor arguments?**

> I register a small creation function for each type instead of the class, or I pass a config object. If construction is complex, I use a builder.

**Should the factory be static or an object?**

> Static is fine for simple cases. I use an object when the factory has its own dependencies, or when I want to replace it in a test.

**How do you test it?**

> I check that each name returns the correct class and that an unknown name raises an error.
