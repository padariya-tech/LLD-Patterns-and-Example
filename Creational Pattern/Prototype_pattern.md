# Prototype Pattern 🧬

## 🗣️ "Explain this pattern"

> Prototype is a creational pattern. It creates a new object by cloning an existing one, instead of building it from scratch.
>
> The problem it solves is expensive creation. If a document loads its styles slowly, I don't want to load them again just to make a similar document.
>
> So I give the object a `clone()` method, copy it, and change only what is different. Examples are a Duplicate button, or creating many game enemies from one template. The main thing to be careful about is shallow copy versus deep copy.

## 🔴 "What goes wrong without it?"

```python
def load_styles():
    print("Loading styles... (slow)")
    return {"font": "Arial"}

class Document:
    def __init__(self, title):
        self.title = title
        self.styles = load_styles()

report = Document("Report")
copy1 = Document("Report copy")   # 😬 slow load runs again for the same styles
```

> The second document needs exactly the same styles, but the constructor loads them again. With hundreds of similar documents, this becomes very slow.

## 💻 "Write the code"

```python
import copy

def load_styles():
    print("Loading styles... (slow)")
    return {"font": "Arial"}

class Document:
    def __init__(self, title):
        self.title = title
        self.styles = load_styles()

    def clone(self, title):
        new = copy.deepcopy(self)             # 1. copy everything (skips __init__)
        new.title = title                     # 2. change what differs
        return new

report = Document("Report")                   # → Loading styles... (slow)
draft = report.clone("Draft")                 # no slow load this time

draft.styles["font"] = "Times"
print(draft.title, draft.styles["font"])      # → Draft Times
print(report.title, report.styles["font"])    # → Report Arial
```

## 🗣️ "Explain your code"

> The slow loading happens only once, when I create the first document. `clone()` uses `copy.deepcopy`, which copies the object without calling `__init__`, so nothing loads again. Then I change the title and return the copy. Changing the draft's font does not affect the original, because it is a deep copy.

## ✏️ "Draw it"

```
report ──clone()──► draft      (tweak the title)
       ──clone()──► final      (tweak the title)
  ▲
  └─ slow setup happened once, here
```

## 🏢 "Give me a real project example"

> A game that creates many enemies. I keep one ready example of each type in a registry, and I clone it each time. This is called a prototype registry.

```python
import copy

class Enemy:
    def __init__(self, kind, health, weapons):
        self.kind = kind
        self.health = health
        self.weapons = weapons

    def clone(self):
        return copy.deepcopy(self)

class EnemyRegistry:
    def __init__(self):
        self._prototypes = {}

    def register(self, name, enemy):
        self._prototypes[name] = enemy

    def create(self, name):
        return self._prototypes[name].clone()

registry = EnemyRegistry()
registry.register("orc", Enemy("orc", 100, ["axe"]))

first = registry.create("orc")
second = registry.create("orc")
first.weapons.append("bow")
print(first.weapons)    # → ['axe', 'bow']
print(second.weapons)   # → ['axe']
```

## 🧩 "How do you control what gets copied?"

> I override `__deepcopy__`. For example, I copy the data but share the database connection, because a connection cannot be copied properly.

```python
import copy

class Report:
    def __init__(self, rows, connection):
        self.rows = rows
        self.connection = connection

    def __deepcopy__(self, memo):
        return Report(copy.deepcopy(self.rows, memo), self.connection)

original = Report([1, 2], object())
clone = copy.deepcopy(original)
print(clone.rows is original.rows)               # → False
print(clone.connection is original.connection)   # → True
```

## ⚖️ "What are the pros and cons?"

> The advantages are that I skip expensive setup, I can copy an object without knowing its class, and I need fewer subclasses for different configurations. The disadvantages are that deep copies can be slow, and objects with connections or complex references are hard to copy.

## ✅ "When would you use it, and when not?"

> I use it when creation is expensive, when I need many similar objects, or when the class is known only at runtime. I avoid it when the constructor is cheap, or when the object holds files, sockets or locks.

## ⚠️ Mistakes to avoid

- Using a shallow copy when the object has lists or dictionaries inside.
- Forgetting to change unique fields, such as an ID, after cloning.
- Writing `b = a` and calling it a copy. That is only a second name for the same object.

## ❓ Follow-up questions

**What is the difference between shallow and deep copy?**

> A shallow copy creates a new outer object but shares the inner objects. A deep copy also copies the inner objects, so the two are independent.

```python
import copy

original = {"tags": ["a"]}
shallow = copy.copy(original)
deep = copy.deepcopy(original)

original["tags"].append("b")
print(shallow["tags"])   # → ['a', 'b']
print(deep["tags"])      # → ['a']
```

**What is the difference between Prototype and Factory?**

> Factory creates a new object from a class. Prototype copies an object that already exists.

**Does `deepcopy` call `__init__`?**

> No, not by default. It creates the object and copies its attributes. That is why the expensive setup does not run again.

**What does `deepcopy` do with circular references?**

> It handles them. It keeps a `memo` dictionary of objects it has already copied, so it does not loop forever.

**When is a shallow copy enough?**

> When all the fields are immutable, such as numbers and strings, or when I want to share the inner objects.

**Why use `clone()` instead of calling `deepcopy` directly?**

> The object knows best how to copy itself. With `clone()`, the client doesn't need to know what to share, what to copy, or which ID to reset.

**What is the difference between Prototype and Memento?**

> A prototype clone is a new working object. A memento is only a saved state for restoring the same object later.

**Can you give a real example?**

> The Duplicate button in a design tool, cloning game enemies, and JavaScript, where objects inherit directly from other objects.
