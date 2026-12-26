# Memento Pattern 💾

## 🗣️ "Explain this pattern"

> Memento is a behavioral pattern. It saves a snapshot of an object's state, so I can restore it later without exposing the object's internal details.
>
> For example, a text editor needs undo. If outside code copies every field, it depends on the internals, and it breaks when I add a new field.
>
> With Memento, the editor creates and restores its own snapshot, and a history object only stores it. It is like a saved game. The downside is memory, if there are many large snapshots.

## 🔴 "What goes wrong without it?"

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

> The outside code copies each field by hand. If I add a `font` field and forget to copy it, undo gives a wrong result. All the fields must also stay public.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> There are three parts. `Editor` is the originator, and it has `save()` and `restore()`. `Memento` holds the saved text and cursor. `History` is the caretaker, and it keeps the snapshots in a stack without looking inside. I save before the change, and to undo I pop the last snapshot and restore it.

## ✏️ "Draw it"

```
Editor ── save() ──► Memento ── push ──► History
(originator)        (snapshot)          (caretaker)
   ▲                                        │
   └──────────── restore(pop()) ◄───────────┘
```

## 🏢 "Give me a real project example"

> Game checkpoints. The state has a list, so I use a deep copy. I also limit the history, so that memory does not grow forever.

```python
import copy
from collections import deque

class Game:                                   # originator
    def __init__(self):
        self._state = {"level": 1, "items": []}

    def play(self, level, item):
        self._state["level"] = level
        self._state["items"].append(item)

    def save(self):
        return copy.deepcopy(self._state)     # the snapshot is independent

    def restore(self, snapshot):
        self._state = copy.deepcopy(snapshot)

    def show(self): print(self._state["level"], self._state["items"])

checkpoints = deque(maxlen=10)                # caretaker: keeps the last 10

game = Game()
game.play(2, "sword")
checkpoints.append(game.save())
game.play(3, "cursed ring")
game.show()                                   # → 3 ['sword', 'cursed ring']

game.restore(checkpoints.pop())
game.show()                                   # → 2 ['sword']
```

> Here the snapshot is a simple dictionary. A separate `Memento` class is better when I want to hide the data.

## 🧩 "Add redo with mementos"

> I use two stacks. Before I undo, I save the current state to the redo stack.

```python
class Editor:
    def __init__(self):
        self.text = ""
        self._undo, self._redo = [], []

    def type(self, words):
        self._undo.append(self.text)          # save before the change
        self._redo.clear()
        self.text += words

    def undo(self):
        if self._undo:
            self._redo.append(self.text)
            self.text = self._undo.pop()

    def redo(self):
        if self._redo:
            self._undo.append(self.text)
            self.text = self._redo.pop()

editor = Editor()
editor.type("Hello")
editor.type(" World")
editor.undo()
print(editor.text)   # → Hello
editor.redo()
print(editor.text)   # → Hello World
```

> This is a short version. The state is one immutable string, so the string itself is the snapshot.

## ⚖️ "What are the pros and cons?"

> The advantages are simple and reliable undo, and internal details that stay hidden. The disadvantages are memory use, and the time needed to copy a large state.

## ✅ "When would you use it, and when not?"

> I use it for undo, checkpoints and rollback, especially when an action is hard to reverse. I avoid it when the state is very large or the reverse action is easy. Then I use Command.

## ⚠️ Mistakes to avoid

- Saving after the change instead of before it.
- A shallow copy of a list or dictionary, so the snapshot changes too.
- A caretaker that reads or edits the snapshot.
- An unlimited history.

## ❓ Follow-up questions

**What is the difference between Memento and Command?**

> Memento undoes by restoring the old state. Command undoes by running the reverse action. They can also work together, with a command storing a memento.

**How do you reduce memory use?**

> I limit the history size, for example to the last 50 snapshots, or I store only the differences.

**What if the state contains a list?**

> I make a deep copy when saving. Otherwise the snapshot shares the list and changes with it.

**Is the memento really private in Python?**

> No, the underscore is only a convention. In Java, I can enforce it with a private nested class.

**Can you give a real example?**

> Undo in editors, checkpoints in games, and savepoints in databases.

**What are the three roles?**

> The Originator creates and restores snapshots. The Memento holds the state. The Caretaker stores the mementos and never looks inside.

**Should a memento be immutable?**

> Yes. A snapshot should never change after it is created. In Python I can use a frozen dataclass.

**How do you save it to disk?**

> I convert the state to JSON and add a version number. The version helps me to load old files after the format changes.

**How do you store only the differences?**

> I save a full snapshot sometimes, and only the changes between them. To restore, I start from the nearest full snapshot and apply the changes. This uses less memory but restoring is slower.

**When do you choose Memento over Command for undo?**

> I choose Memento when the state is small or the action is hard to reverse, such as an image filter. I choose Command when the state is large and the reverse action is simple.

**What about external effects, like a sent email?**

> Memento restores only the object's own state. It cannot undo external effects. Those need a compensating action.

**Which LLD problems use it?**

> Text editor undo, game save, drawing app, and form drafts.
