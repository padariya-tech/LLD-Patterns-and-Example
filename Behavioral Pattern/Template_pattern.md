# Template Method Pattern 📋

## 🗣️ "Explain this pattern"

> Template Method is a behavioral pattern. The base class defines the steps of an algorithm in a fixed order, and subclasses fill in the steps that are different.
>
> For example, tea and coffee have the same process: boil water, brew, and pour. Only the brewing is different. Without this pattern, I copy the whole process into both classes.
>
> With it, the process is written once in the base class. I would use it for data pipelines or test frameworks. The downside is that it uses inheritance, so subclasses depend on the base class.

## 🔴 "What goes wrong without it?"

```python
class Tea:
    def prepare(self):
        print("Boil water")
        print("Steep tea")                    # different
        print("Pour into cup")

class Coffee:
    def prepare(self):
        print("Boil water")                   # 😬 copied
        print("Brew coffee")                  # different
        print("Pour into cup")                # 😬 copied
```

> Boiling and pouring are copied into both classes. If I change the boiling step, I must change it everywhere. Nothing stops someone from writing a drink with the steps in the wrong order.

## 💻 "Write the code"

```python
from abc import ABC, abstractmethod

class HotDrink(ABC):
    def prepare(self):                        # 1. template method: fixed order
        self.boil()
        self.brew()
        self.pour()

    def boil(self): print("Boil water")       # 2. shared steps
    def pour(self): print("Pour into cup")

    @abstractmethod
    def brew(self): ...                       # 3. subclass must fill this in

class Tea(HotDrink):
    def brew(self): print("Steep tea")

class Coffee(HotDrink):
    def brew(self): print("Brew coffee")

Tea().prepare()
# → Boil water
# → Steep tea
# → Pour into cup
```

## 🗣️ "Explain your code"

> `prepare()` is the template method, and it fixes the order. `boil()` and `pour()` are shared, so they are in the base class. `brew()` is abstract, so each subclass must write its own. When I call `prepare()` on `Tea`, the base class runs the steps and calls Tea's `brew()`.

## ✏️ "Draw it"

```
HotDrink.prepare():  boil() ─► brew() ─► pour()
                    (shared)     ▲      (shared)
                                 │ filled in by
                          ┌──────┴──────┐
                         Tea          Coffee
```

## 🏢 "Give me a real project example"

> Importing data. Every import reads, checks and saves the data. Only the reading is different for CSV and JSON.

```python
from abc import ABC, abstractmethod
import json

class DataImporter(ABC):
    def run(self, raw):                       # template method
        rows = self.parse(raw)
        rows = [row for row in rows if self.is_valid(row)]
        self.save(rows)

    @abstractmethod
    def parse(self, raw): ...                 # must be written by the subclass

    def is_valid(self, row): return True      # hook: may be overridden

    def save(self, rows): print(f"Saved {rows}")

class CSVImporter(DataImporter):
    def parse(self, raw): return raw.split(",")
    def is_valid(self, row): return row != ""

class JSONImporter(DataImporter):
    def parse(self, raw): return json.loads(raw)

CSVImporter().run("a,,b")        # → Saved ['a', 'b']
JSONImporter().run('["x"]')      # → Saved ['x']
```

## 🧩 "What kinds of steps are there?"

| Step | Who writes it | In the example |
|---|---|---|
| Template method | Base class, not overridden | `run()` |
| Concrete step | Base class, shared | `save()` |
| Abstract step | Subclass **must** write it | `parse()` |
| Hook | Subclass **may** change it | `is_valid()` |

## ⚖️ "What are the pros and cons?"

> The advantages are no repeated code, a fixed order, and one place to change the process. The disadvantages are that it uses inheritance, the subclass cannot change the order, and a change in the base class can break every subclass.

## ✅ "When would you use it, and when not?"

> I use it when several classes follow the same steps and only a few differ. I avoid it when the whole algorithm changes, or when I need to change it at runtime. Then I use Strategy.

## ⚠️ Mistakes to avoid

- Overriding the template method itself in a subclass.
- Too many abstract steps, so subclasses become hard to write.
- Forgetting to call `super()` when a hook extends the default.
- Using it only to share code. If the order of steps isn't fixed, a helper is enough.

## ❓ Follow-up questions

**What is the Hollywood Principle?**

> It means "Don't call us, we'll call you." The base class controls the flow and calls the subclass methods.

**What is the difference between Template Method and Strategy?**

> Template Method changes some steps using inheritance. Strategy swaps the whole algorithm using composition, and it can change at runtime.

**How do you stop a subclass from changing the order?**

> In Java, I make the template method `final`. In Python, I can mark it with `typing.final`, which type checkers check but Python does not enforce at runtime.

**Can you give a real example?**

> Python's `unittest`, which runs `setUp`, then the test, then `tearDown`. A data pipeline with load, transform and save is another.

**Why is it called a template?**

> Because the base class is like a form with blanks. The structure is fixed, and each subclass fills in the blanks.

**Can you write it without inheritance?**

> Yes. I can pass the changing step as a function or an object. At that point it becomes Strategy.

**What is the relation with Factory Method?**

> A factory method is often one step in a template method: the step that creates an object.

**What is the fragile base class problem?**

> It means that a small change in the base class can break subclasses. I reduce the risk by keeping the base class small and testing each subclass.

**How do you test it?**

> I create a small test subclass that records which steps are called, and I check the order. Then I test the special steps of each real subclass.

**Which SOLID principles are related?**

> Open/Closed, because I add a new type with a subclass. Liskov Substitution is also important: a subclass must not break what the base class promises.

**Which LLD problems use it?**

> Report generation, data import, payment processing with common steps, and game turns in board games.
