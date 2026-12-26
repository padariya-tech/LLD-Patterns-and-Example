# Design Patterns: Master Revision Sheet 🎯

**How to revise:** cover the last two columns of a table, read the clue, and name the pattern. Open the linked file for any you miss.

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
