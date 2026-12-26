# Prototype Pattern 🧬

> **Say it in one line:** Create a new object by **cloning an existing one** instead of building it from scratch.

- **Category:** Creational
- **Picture it:** Photocopy a filled-in form and change just the name, instead of filling in a new one.
- **Spot it when you hear:** "copy", "duplicate", "expensive to create", "almost the same as this one".

---

## 🔴 Problem

The second document repeats slow setup to get values the first one already has.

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

## 🟢 Fix

Give the object a `clone()` method.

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

## 🗺️ Diagram

```
report ──clone()──► draft      (tweak the title)
       ──clone()──► final      (tweak the title)
  ▲
  └─ slow setup happened once, here
```

## ✍️ Write it from memory

1. Add a `clone()` method
2. `copy.deepcopy(self)`
3. Change what differs and return it

---

## ⚠️ Shallow vs deep copy (always asked)

```python
import copy

original = {"tags": ["a"]}
shallow = copy.copy(original)       # new outer object, SAME inner list
deep = copy.deepcopy(original)      # new outer object, NEW inner list

original["tags"].append("b")
print(shallow["tags"])   # → ['a', 'b']
print(deep["tags"])      # → ['a']
```

**Remember:** shallow *shares* what's inside, deep *duplicates* it.

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Factory** | Creates a new object through a class. Prototype copies an instance. |
| **Builder** | Assembles from parts. Prototype starts from a finished object. |
| **Memento** | Copies state to *restore it later*. Prototype copies to get a *new working object*. |

## 🎤 Interview notes

- **Extra benefit:** you can clone an object without knowing its exact class.
- **Trap:** some things can't be copied sensibly, such as open files, sockets, and locks.
- **Trade-off:** deep-copying a very large object can itself be slow.
- **Real examples:** "Duplicate" in design tools, spawning game enemies from a template, JavaScript's `Object.create()`.

## ✅ Use / ❌ Skip

- ✅ Setup is expensive and you need many similar objects.
- ✅ The exact class is only known at runtime.
- ❌ Creating the object is cheap. Use the constructor.
