# Command Pattern 🎮

> **Say it in one line:** Turn an **action into an object**, so you can store it, queue it, log it, or **undo** it.

- **Category:** Behavioral
- **Picture it:** A restaurant order slip. The waiter passes it on without knowing how to cook the dish.
- **Spot it when you hear:** "undo / redo", "queue", "history", "replay", "macro".

---

## 🔴 Problem

The button is tied to one action, and nothing remembers what happened.

```python
class Light:
    def on(self): print("Light on")

class Button:
    def __init__(self, light):
        self.light = light

    def press(self):
        self.light.on()                       # 😬 only works for lights, no undo
```

## 🟢 Fix

Wrap the action in an object with `execute()` and `undo()`.

```python
from abc import ABC, abstractmethod

class Command(ABC):                           # 1. command interface
    @abstractmethod
    def execute(self): ...

    @abstractmethod
    def undo(self): ...

class Light:                                  # 2. receiver: does the work
    def on(self): print("Light on")
    def off(self): print("Light off")

class LightOn(Command):                       # 3. command: receiver + action
    def __init__(self, light):
        self.light = light

    def execute(self): self.light.on()
    def undo(self): self.light.off()

class Remote:                                 # 4. invoker: runs and remembers
    def __init__(self):
        self.history = []

    def press(self, command):
        command.execute()
        self.history.append(command)

    def undo(self):
        if self.history:
            self.history.pop().undo()

remote = Remote()
remote.press(LightOn(Light()))   # → Light on
remote.undo()                    # → Light off
```

`Remote` never mentions `Light`, so it works with any command.

## 🗺️ Diagram

```
Remote ── execute() ──► LightOn ── on() ──► Light
(invoker)               (command)          (receiver)
   │
   └── history: [LightOn, ...]  ── pop + undo() ──► reversed
```

## ✍️ Write it from memory

1. Command interface: `execute()` and `undo()`
2. Concrete command holds the receiver
3. Invoker calls `execute()` and saves it in a history list
4. Undo = pop the last command and call `undo()`

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Strategy** | *How* to do something. Command is *what* to do, stored as an object. |
| **Memento** | Undo by restoring *saved state*. Command undoes by running the *reverse action*. |
| **Chain of Responsibility** | Looks for a handler. A command already knows its receiver. |

## 🎤 Interview notes

- **Redo:** keep a second stack. Undo moves a command onto it, and redo runs it again.
- **Macro command:** a command that holds a list of commands (Command + Composite).
- **Hard to reverse?** Let the command save a Memento before it runs.
- **Trade-off:** one class per action adds up.
- **Real examples:** editor undo, job queues such as Celery, GUI menu actions.

## ✅ Use / ❌ Skip

- ✅ You need undo, queueing, scheduling, or an action log.
- ✅ The trigger should not know the action's details.
- ❌ It is a simple direct call with no undo or history.
