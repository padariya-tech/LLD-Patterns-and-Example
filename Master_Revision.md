# Design Patterns: Master Revision Sheet 🎯

Short answers to say in the interview. Open a pattern's file for the full answer, the code and the follow-up questions.

| Category | Question it answers |
|---|---|
| 🏗️ **Creational** (4) | How is the object **created**? |
| 🧩 **Structural** (7) | How are objects **put together**? |
| 🎭 **Behavioral** (11) | How do objects **work together**? |

---

## ⚡ Clue → Pattern

### 🏗️ Creational

| Clue in the question | Pattern | Picture it |
|---|---|---|
| "Only one, shared by all" | [Singleton](Creational%20Pattern/Singleton_pattern.md) 🔒 | One president |
| "Create by type or config" | [Factory](Creational%20Pattern/Factory_pattern.md) 🏭 | Ordering a pizza in an app |
| "Many optional parameters" | [Builder](Creational%20Pattern/Builder_pattern.md) 🧱 | Building a Subway sandwich |
| "Copy an existing object" | [Prototype](Creational%20Pattern/Prototype_pattern.md) 🧬 | Photocopying a filled-in form |

### 🧩 Structural

| Clue in the question | Pattern | Picture it |
|---|---|---|
| "Interface doesn't match" | [Adapter](Structural%20Pattern/Adapter_pattern.md) 🔌 | Travel plug |
| "Two things vary: M × N classes" | [Bridge](Structural%20Pattern/Bridge_pattern.md) 🌉 | Any remote with any TV |
| "Tree, nested, part and whole" | [Composite](Structural%20Pattern/Composite_pattern.md) 🌳 | Files and folders |
| "Optional add-ons in any mix" | [Decorator](Structural%20Pattern/Decorator_pattern.md) 🎁 | Coffee with milk and caramel |
| "Simplify many classes" | [Facade](Structural%20Pattern/Facade_pattern.md) 🏛️ | Car start button |
| "Millions of similar objects" | [Flyweight](Structural%20Pattern/Flyweight_pattern.md) 🪶 | Forest sharing one oak model |
| "Lazy load, permission, cache" | [Proxy](Structural%20Pattern/Proxy_pattern.md) 🛡️ | Bank card for your account |

### 🎭 Behavioral

| Clue in the question | Pattern | Picture it |
|---|---|---|
| "Different ways to do one job" | [Strategy](Behavioral%20Pattern/Strategy_pattern.md) 🎯 | Maps: drive, walk, or cycle |
| "Notify everyone on change" | [Observer](Behavioral%20Pattern/Observer_pattern.md) 👀 | YouTube subscribers |
| "Undo, queue, history" | [Command](Behavioral%20Pattern/Command_pattern.md) 🎮 | Restaurant order slip |
| "Behavior depends on status" | [State](Behavioral%20Pattern/State_pattern.md) 🚦 | Traffic light |
| "Same steps, some differ" | [Template Method](Behavioral%20Pattern/Template_pattern.md) 📋 | Making tea or coffee |
| "Escalate, middleware" | [Chain of Responsibility](Behavioral%20Pattern/Chain_of_responsibility_pattern.md) ⛓️ | Customer support levels |
| "Loop without seeing inside" | [Iterator](Behavioral%20Pattern/Iterator_pattern.md) 🔁 | Playlist "next" button |
| "Everyone talks to everyone" | [Mediator](Behavioral%20Pattern/Mediator_pattern.md) 🎛️ | Air traffic control tower |
| "Snapshot and restore" | [Memento](Behavioral%20Pattern/Memento_pattern.md) 💾 | Saved game |
| "New operations, fixed classes" | [Visitor](Behavioral%20Pattern/Visitor_pattern.md) 🧑‍⚕️ | Visiting tax auditor |
| "Evaluate a mini language" | [Interpreter](Behavioral%20Pattern/Interpreter_pattern.md) 🗣️ | Calculator tree |

---

## 🗣️ "What is ___?": answers to say

**[Singleton Pattern 🔒](Creational%20Pattern/Singleton_pattern.md)**

> Singleton is a creational pattern. It makes sure a class has only one instance, and it gives the whole application one way to access it.

**[Factory Pattern 🏭](Creational%20Pattern/Factory_pattern.md)**

> Factory is a creational pattern. It keeps object creation in one place, so the client says what it wants and the factory decides which class to create.

**[Builder Pattern 🧱](Creational%20Pattern/Builder_pattern.md)**

> Builder is a creational pattern. It creates a complex object step by step, and then a `build()` method returns the finished object.

**[Prototype Pattern 🧬](Creational%20Pattern/Prototype_pattern.md)**

> Prototype is a creational pattern. It creates a new object by cloning an existing one, instead of building it from scratch.

**[Adapter Pattern 🔌](Structural%20Pattern/Adapter_pattern.md)**

> Adapter is a structural pattern. It lets two classes with incompatible interfaces work together, by translating one interface into the other.

**[Bridge Pattern 🌉](Structural%20Pattern/Bridge_pattern.md)**

> Bridge is a structural pattern. When a class varies in two independent ways, Bridge splits it into two hierarchies and connects them with a reference.

**[Composite Pattern 🌳](Structural%20Pattern/Composite_pattern.md)**

> Composite is a structural pattern. It lets me treat a single object and a group of objects in the same way, through one interface.

**[Decorator Pattern 🎁](Structural%20Pattern/Decorator_pattern.md)**

> Decorator is a structural pattern. It adds behavior to an object at runtime by wrapping it in another object with the same interface.

**[Facade Pattern 🏛️](Structural%20Pattern/Facade_pattern.md)**

> Facade is a structural pattern. It gives one simple interface to a complex group of classes.

**[Flyweight Pattern 🪶](Structural%20Pattern/Flyweight_pattern.md)**

> Flyweight is a structural pattern. It saves memory by sharing common data between many objects, instead of storing it in every object.

**[Proxy Pattern 🛡️](Structural%20Pattern/Proxy_pattern.md)**

> Proxy is a structural pattern. It is a stand-in with the same interface as the real object, and it controls access to that object.

**[Strategy Pattern 🎯](Behavioral%20Pattern/Strategy_pattern.md)**

> Strategy is a behavioral pattern. It puts each version of an algorithm in its own class behind a common interface, so I can swap them at runtime.

**[Observer Pattern 👀](Behavioral%20Pattern/Observer_pattern.md)**

> Observer is a behavioral pattern. When one object changes, all the objects that subscribed to it are notified automatically.

**[Command Pattern 🎮](Behavioral%20Pattern/Command_pattern.md)**

> Command is a behavioral pattern. It turns an action into an object, so I can store it, queue it, log it or undo it.

**[State Pattern 🚦](Behavioral%20Pattern/State_pattern.md)**

> State is a behavioral pattern. It lets an object change its behavior when its internal state changes, by giving each state its own class.

**[Template Method Pattern 📋](Behavioral%20Pattern/Template_pattern.md)**

> Template Method is a behavioral pattern. The base class defines the steps of an algorithm in a fixed order, and subclasses fill in the steps that are different.

**[Chain of Responsibility Pattern ⛓️](Behavioral%20Pattern/Chain_of_responsibility_pattern.md)**

> Chain of Responsibility is a behavioral pattern. It passes a request along a chain of handlers until one of them handles it.

**[Iterator Pattern 🔁](Behavioral%20Pattern/Iterator_pattern.md)**

> Iterator is a behavioral pattern. It lets me go through a collection one item at a time, without knowing how the collection stores its data.

**[Mediator Pattern 🎛️](Behavioral%20Pattern/Mediator_pattern.md)**

> Mediator is a behavioral pattern. Objects don't talk to each other directly. They talk to one central object, and it coordinates them.

**[Memento Pattern 💾](Behavioral%20Pattern/Memento_pattern.md)**

> Memento is a behavioral pattern. It saves a snapshot of an object's state, so I can restore it later without exposing the object's internal details.

**[Visitor Pattern 🧑‍⚕️](Behavioral%20Pattern/Visitor_pattern.md)**

> Visitor is a behavioral pattern. It lets me add new operations to a group of classes without changing those classes each time.

**[Interpreter Pattern 🗣️](Behavioral%20Pattern/Interpreter_pattern.md)**

> Interpreter is a behavioral pattern. It represents each grammar rule as a class, builds a tree from them, and evaluates it with an `interpret()` method.

---

## 🔑 The one line of code to remember

If you remember this line, you can rebuild the rest.

| Pattern | Key line | What it does |
|---|---|---|
| Singleton | `if cls._instance is None: create it` | Creates only once |
| Factory | `return cls._types[name]()` | Name → class → object |
| Builder | `return self` | Allows chaining, then `build()` |
| Prototype | `copy.deepcopy(self)` | Clones instead of constructing |
| Adapter | `self._sdk.send_payment(round(dollars * 100))` | Translates the call |
| Bridge | `self.color = color` | Links two hierarchies |
| Composite | `sum(c.get_size() for c in self.children)` | Asks the children |
| Decorator | `return self.drink.cost() + 10` | Inner result + extra |
| Facade | `def watch(self, movie):` runs all the steps | Hides the sequence |
| Flyweight | `if name not in cls._cache: create it` | One shared object per key |
| Proxy | `if self._real is None: create it` | Checks, then forwards |
| Strategy | `self.strategy.pay(amount)` | Delegates to the chosen one |
| Observer | `for o in self._observers: o.update(status)` | Tells everyone |
| Command | `self.history.pop().undo()` | Reverses the last action |
| State | `light.state = Green()` | State switches itself |
| Template Method | `self.boil(); self.brew(); self.pour()` | Fixed order, open step |
| Chain of Resp. | `self._next.handle(request)` | Passes it on |
| Iterator | `yield from self._books` | One item at a time |
| Mediator | `self.room.broadcast(self, text)` | Talks only to the center |
| Memento | `history.push(editor.save())` | Stores without looking inside |
| Visitor | `return visitor.visit_circle(self)` | Double dispatch |
| Interpreter | `self.left.interpret() + self.right.interpret()` | Evaluates a tree |

---

## ⚖️ Look-alikes (favorite interview questions)

| Pair | How to tell them apart |
|---|---|
| **Strategy vs State** | The client picks a strategy. States switch themselves. |
| **Strategy vs Template Method** | Swap the whole algorithm (composition) vs change some steps (inheritance). |
| **Decorator vs Proxy** | Adds features vs controls access. |
| **Adapter vs Facade** | Makes one class fit vs simplifies many. |
| **Adapter vs Bridge** | Fixes a mismatch later vs planned from the start. |
| **Factory vs Builder** | Which class, in one call vs one complex object, in steps. |
| **Observer vs Mediator** | One tells many vs many coordinated through one. |
| **Facade vs Mediator** | One-way simplification vs two-way coordination. |
| **Command vs Memento** | Undo by reverse action vs undo by old state. |
| **Observer vs Chain** | Everyone gets it vs one by one until handled. |
| **Singleton vs Flyweight** | One in total vs one per key. |
| **Composite vs Decorator** | Many children vs one wrapped object. |

**Four wrappers in one line:** Adapter *changes* the interface, Decorator *adds* to it, Proxy *guards* it, Facade *simplifies* it.

---

## 🧱 "Explain SOLID"

> SOLID is five principles for writing classes that are easy to change.

| Principle | Say this | Pattern that shows it |
|---|---|---|
| **S**ingle Responsibility | "A class should have only one reason to change." | Facade, Iterator, Visitor |
| **O**pen/Closed | "I should add new behavior without editing existing code." | Strategy, Decorator, Observer |
| **L**iskov Substitution | "A subclass must work anywhere its parent works." | Template Method, Composite |
| **I**nterface Segregation | "Many small interfaces are better than one large interface." | Adapter, with a small target interface |
| **D**ependency Inversion | "Depend on interfaces, not on concrete classes." | Factory, Strategy, Bridge |

**What is composition over inheritance?**

> Inheritance is an "is-a" relation and is fixed when I write the class. Composition is a "has-a" relation, and I can change it at runtime. I prefer composition because it is more flexible and avoids large class trees. Strategy, Decorator and Bridge all use it.

---

## 🏗️ LLD question → patterns to mention

| Design question | Patterns |
|---|---|
| Parking lot | Strategy (pricing), Factory (vehicles), Singleton (the lot, if asked) |
| Vending machine | State |
| ATM | State (card, PIN, cash), Chain of Responsibility (notes) |
| Elevator | State (moving, idle), Strategy (which lift to send), Observer (displays) |
| Food delivery or e-commerce | Observer (updates), State (order status), Strategy (payment), Facade (place order) |
| Ride booking | Strategy (fare, matching), Mediator (dispatch), State (trip) |
| Splitwise | Strategy (equal, exact, percent), Observer (notifications) |
| Text editor | Command (undo), Memento (snapshots), Flyweight (styles) |
| Logging framework | Singleton, Chain of Responsibility (levels), Strategy (format) |
| Notification service | Factory (channel), Bridge (type × channel), Decorator (retry, logging), Observer |
| File system | Composite, Iterator, Visitor |
| Chess | Factory (pieces), Strategy or subclasses (moves), Command (undo) |
| Cache | Strategy (LRU, LFU), Proxy (caching), Decorator |
| Chat application | Mediator, Observer |

> Don't force patterns into a design. First list the requirements and the classes, and then say: "This part changes often, so I will use Strategy here."

---

## 🤝 Patterns that work well together

- **Factory + Strategy:** the factory picks the strategy, the context runs it.
- **Command + Memento:** undo when the reverse action is hard.
- **Command + Composite:** a macro command.
- **Composite + Iterator / Visitor:** walk a tree / run operations on it.
- **Interpreter + Composite:** the expression tree is a Composite.

---

## ⚠️ Main weakness of each

| Pattern | Watch out for |
|---|---|
| Singleton | Global state, hard to test, thread safety |
| Factory | Needless layer for a single type |
| Builder | Extra code for a simple object |
| Prototype | Shallow vs deep copy bugs |
| Adapter | Pointless if you own both sides |
| Bridge | Over-design if only one thing varies |
| Composite | Leaves forced to have methods they can't support |
| Decorator | Many layers are hard to debug |
| Facade, Mediator | Can become a "God object" |
| Flyweight | Shared objects must not change |
| Proxy | Extra layer, slow first call |
| Strategy, State, Command | Many small classes |
| Observer | Forgetting to unsubscribe → memory leaks |
| Template Method | Tied to the base class |
| Chain of Responsibility | A request may go unhandled |
| Iterator | Rarely needs its own class in Python |
| Memento | Memory used by many snapshots |
| Visitor | Adding a new class means editing every visitor |
| Interpreter | Doesn't scale to a large grammar |

---

## 🧠 Answering in an interview

1. **Creating, structuring, or behaving?** This narrows the choice to one category.
2. **What varies?** The algorithm → Strategy. The state → State. The steps → Template Method. Two dimensions → Bridge.
3. **Name the principle.** Usually **Open/Closed** (add a class, don't edit old code) or **Single Responsibility**.
4. **Give one trade-off.** It shows you know when *not* to use the pattern.
5. **Two patterns look the same in code?** Explain the difference in **intent**.
