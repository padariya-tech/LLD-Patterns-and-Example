# Memento Pattern 💾

> **Say it in one line:** Save a **snapshot** of an object's state so you can **restore** it later, without exposing its internals.

- **Category:** Behavioral
- **Picture it:** A saved game. You can load it, but you don't need to know what's in the file.
- **Spot it when you hear:** "undo", "rollback", "checkpoint", "restore".

---

## 🔴 Problem

Outside code must know and copy every field.

```python
class Editor:
    def __init__(self):
        self.text = ""
        self.cursor = 0

editor = Editor()
saved_text = editor.text                      # 😬 copied field by field, outside
saved_cursor = editor.cursor                  # 😬 add a field and this code is wrong
editor.text = saved_text
editor.cursor = saved_cursor
```

## 🟢 Fix

The object saves and restores **itself**. Outside code only stores the snapshot.

```python
class Memento:                                # 1. snapshot: treated as private
    def __init__(self, text, cursor):
        self._text = text
        self._cursor = cursor

class Editor:                                 # 2. originator: saves and restores itself
    def __init__(self):
        self.text = ""
        self.cursor = 0

    def type(self, words):
        self.text += words
        self.cursor = len(self.text)

    def save(self):
        return Memento(self.text, self.cursor)

    def restore(self, memento):
        self.text = memento._text
        self.cursor = memento._cursor

class History:                                # 3. caretaker: stores, never looks inside
    def __init__(self):
        self._snapshots = []

    def push(self, memento): self._snapshots.append(memento)
    def pop(self): return self._snapshots.pop()

editor = Editor()
history = History()

editor.type("Hello")
history.push(editor.save())                   # save BEFORE the change
editor.type(" oops")
print(editor.text)   # → Hello oops

editor.restore(history.pop())
print(editor.text)   # → Hello
```

## 🗺️ Diagram

```
Editor ── save() ──► Memento ── push ──► History
(originator)        (snapshot)          (caretaker)
   ▲                                        │
   └──────────── restore(pop()) ◄───────────┘
```

## ✍️ Write it from memory

1. **Memento** holds the state
2. **Originator** has `save()` and `restore()`
3. **Caretaker** keeps a stack of mementos

**Memory hook:** the *Editor* makes it, the *Memento* holds it, the *History* keeps it.

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Command** | Undoes by running the *reverse action*. Memento puts *old state back*. They are often used together. |
| **Prototype** | Copies to get a *new working object*. Memento copies only to restore. |

## 🎤 Interview notes

- **Principle:** encapsulation. Only the originator reads the snapshot.
- **In Python:** "private" is only a convention (`_text`). Java can enforce it with a nested class.
- **Trap:** if the state holds a list or dict, copy it (`copy.deepcopy`), or the snapshot will change too.
- **Trade-off:** many large snapshots use a lot of memory. Limit the history or store only the differences.
- **Real examples:** editor undo, game checkpoints, database savepoints.

## ✅ Use / ❌ Skip

- ✅ You need undo or rollback, and the state should stay private.
- ❌ The reverse action is easy. Command's `undo()` is cheaper.
