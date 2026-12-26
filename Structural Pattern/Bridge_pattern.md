# Bridge Pattern 🌉

## 🗣️ "Explain this pattern"

> Bridge is a structural pattern. When a class varies in two independent ways, Bridge splits it into two hierarchies and connects them with a reference.
>
> For example, with shapes and colors, inheritance needs RedCircle, BlueCircle, RedSquare and so on. Ten shapes and ten colors need 100 classes.
>
> With Bridge, a shape has a color, so I need only 20 classes: ten plus ten. I would use it when both sides will keep growing. If only one side varies, it is unnecessary.

## 🔴 "What goes wrong without it?"

```python
class RedCircle: ...
class BlueCircle: ...
class RedSquare: ...
class BlueSquare: ...
# 😬 3 shapes × 3 colors = 9 classes, 10 × 10 = 100
```

> Every shape and color pair needs its own class. If I add one color, I must add it for every shape. The number of classes multiplies, and most of the code is repeated.

## 💻 "Write the code"

```python
from abc import ABC, abstractmethod

class Color(ABC):                             # 1. first hierarchy
    @abstractmethod
    def name(self): ...

class Red(Color):
    def name(self): return "red"

class Blue(Color):
    def name(self): return "blue"

class Shape(ABC):                             # 2. second hierarchy
    def __init__(self, color: Color):
        self.color = color                    # 3. this reference is the bridge

    @abstractmethod
    def draw(self): ...

class Circle(Shape):
    def draw(self): print(f"Drawing a {self.color.name()} circle")

class Square(Shape):
    def draw(self): print(f"Drawing a {self.color.name()} square")

Circle(Red()).draw()    # → Drawing a red circle
Square(Blue()).draw()   # → Drawing a blue square
```

## 🗣️ "Explain your code"

> `Color` is one hierarchy and `Shape` is the other. The shape receives a color in its constructor, and `self.color` is the bridge between them. `draw()` asks the color for its name. If I add Green, every shape can use it without any change.

## ✏️ "Draw it"

```
   Shape ───── has a ─────► Color
     ▲       (the bridge)     ▲
  ┌──┴───┐                 ┌──┴──┐
Circle  Square            Red   Blue

Inheritance: M × N classes      Bridge: M + N classes
```

## 🏢 "Give me a real project example"

> Notifications. The type can be an alert or a reminder, and the channel can be email or SMS. These are two independent sides, so any type should work with any channel.

```python
from abc import ABC, abstractmethod

class Channel(ABC):                           # side 1: how it is sent
    @abstractmethod
    def send(self, text): ...

class Email(Channel):
    def send(self, text): print(f"Email: {text}")

class SMS(Channel):
    def send(self, text): print(f"SMS: {text}")

class Notification(ABC):                      # side 2: what is sent
    def __init__(self, channel: Channel):
        self.channel = channel                # the bridge

    @abstractmethod
    def notify(self, message): ...

class Alert(Notification):
    def notify(self, message): self.channel.send(f"URGENT {message}")

class Reminder(Notification):
    def notify(self, message): self.channel.send(f"Reminder: {message}")

Alert(SMS()).notify("Server down")        # → SMS: URGENT Server down
Reminder(Email()).notify("Pay the bill")  # → Email: Reminder: Pay the bill
```

## 🧩 "What are the roles?"

| Role | Meaning | In the example |
|---|---|---|
| Abstraction | The side the client uses | `Notification` |
| Refined Abstraction | Its versions | `Alert`, `Reminder` |
| Implementor | The interface on the other side | `Channel` |
| Concrete Implementor | Its versions | `Email`, `SMS` |

> The abstraction does not mean an abstract class here. It means the high-level side that the client uses. The implementor does the low-level work.

## ⚖️ "What are the pros and cons?"

> The advantages are fewer classes, each side can change and be tested alone, and I can choose the combination at runtime. The disadvantages are extra complexity at the start, and it can be hard to find the correct two sides.

## ✅ "When would you use it, and when not?"

> I use it when I see class names that combine two ideas, such as `RedCircle` or `EmailAlert`, and both sides will grow. I avoid it when only one side changes. Then Strategy or simple inheritance is enough.

## ⚠️ Mistakes to avoid

- Using Bridge when only one thing varies.
- Checking the concrete type of the other side, such as `if isinstance(channel, SMS)`. That breaks the separation.
- Describing it only as "composition". Always say "**two** hierarchies that grow independently".

## ❓ Follow-up questions

**What is the main benefit?**

> It turns M times N classes into M plus N classes, and each side can change on its own.

**What is the difference between Bridge and Adapter?**

> Bridge is designed up front so two sides can grow separately. Adapter is added later to fix an interface mismatch.

**What is the difference between Bridge and Strategy?**

> The code looks similar. Strategy swaps one algorithm. Bridge separates two whole hierarchies.

**Which principle does it follow?**

> Composition over inheritance. It also supports Open/Closed, because I can extend either side without changing the other.

**Can you give a real example?**

> Notifications: alert and reminder are one side, and email and SMS are the other. Any type can use any channel.

**How do you recognize that you need Bridge?**

> The class names give it away. If I see `RedCircle`, `BlueCircle` and `RedSquare`, two ideas are mixed in one hierarchy.

**What if there are three dimensions?**

> I use the same idea and hold two references, one for each extra side. The classes still add up instead of multiplying.

**Can you change the implementation at runtime?**

> Yes. It is only a reference, so I can assign another object, for example change the channel from email to SMS.

**What is the difference between Bridge and Abstract Factory?**

> Abstract Factory creates matching objects. Bridge connects two sides. A factory can be used to choose the correct pair for a bridge.

**What is the difference between Bridge and Decorator?**

> Bridge connects two different hierarchies. Decorator wraps an object of the same type to add behavior.

**How do you test it?**

> I pass a fake channel to the notification and check the text it receives. Then I test each channel separately.
