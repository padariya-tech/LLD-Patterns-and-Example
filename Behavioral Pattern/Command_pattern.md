# Command Pattern 🎮

## 🗣️ "Explain this pattern"

> Command is a behavioral pattern. It turns an action into an object, so I can store it, queue it, log it or undo it.
>
> For example, if a remote button calls the light directly, it works only for that light, and nothing remembers what happened, so I cannot undo it.
>
> With Command, the button runs a command object and saves it in a history list. Undo takes the last command and reverses it. I would use it for editors, job queues and macros. The downside is one class for each action.

## 🔴 "What goes wrong without it?"

```python
class Light:
    def on(self): print("Light on")

class Button:
    def __init__(self, light):
        self.light = light

    def press(self):
        self.light.on()                       # 😬 only works for lights, no undo
```

> The button works only for the light. For a fan I need another button class. There is also no record of what was pressed, so I cannot undo, repeat or log it.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> `Command` has two methods, `execute()` and `undo()`. `Light` is the receiver that does the real work. `LightOn` is the command, and it holds the light. `Remote` is the invoker. It executes the command and adds it to the history. For undo, it pops the last command and calls `undo()`.

## ✏️ "Draw it"

```
Remote ── execute() ──► LightOn ── on() ──► Light
(invoker)               (command)          (receiver)
   │
   └── history: [LightOn, ...]  ── pop + undo() ──► reversed
```

## 🏢 "Give me a real project example"

> A text editor with undo and redo. This is the most common coding question for Command. I use two stacks: one for undo and one for redo.

```python
class Document:                               # receiver
    def __init__(self):
        self.text = ""

class InsertText:                             # command
    def __init__(self, document, text):
        self.document, self.text = document, text

    def execute(self):
        self.document.text += self.text

    def undo(self):
        self.document.text = self.document.text[:-len(self.text)]

class Editor:                                 # invoker
    def __init__(self):
        self._undo, self._redo = [], []

    def run(self, command):
        command.execute()
        self._undo.append(command)
        self._redo.clear()                    # a new action cancels redo

    def undo(self):
        if self._undo:
            command = self._undo.pop()
            command.undo()
            self._redo.append(command)

    def redo(self):
        if self._redo:
            command = self._redo.pop()
            command.execute()
            self._undo.append(command)

document, editor = Document(), Editor()
editor.run(InsertText(document, "Hello"))
editor.run(InsertText(document, " World"))
print(document.text)   # → Hello World
editor.undo()
print(document.text)   # → Hello
editor.redo()
print(document.text)   # → Hello World
```

## 🧩 "Show me a macro command"

> It is a command that contains other commands. For undo, I go in reverse order.

```python
class Say:
    def __init__(self, on, off):
        self.on, self.off = on, off

    def execute(self): print(self.on)
    def undo(self): print(self.off)

class Macro:
    def __init__(self, commands):
        self.commands = commands

    def execute(self):
        for command in self.commands:
            command.execute()

    def undo(self):
        for command in reversed(self.commands):   # reverse order
            command.undo()

movie_mode = Macro([Say("TV on", "TV off"), Say("Lights off", "Lights on")])
movie_mode.execute()
# → TV on
# → Lights off
movie_mode.undo()
# → Lights on
# → TV off
```

## ⚖️ "What are the pros and cons?"

> The advantages are undo and redo, queues, logs, and a sender that doesn't know the receiver. The disadvantages are many small classes, and a history that uses memory.

## ✅ "When would you use it, and when not?"

> I use it when I need undo, a queue, scheduling, retries or an action history. I avoid it for a simple call that needs none of these.

## ⚠️ Mistakes to avoid

- Forgetting to clear the redo stack after a new action.
- Undoing with an empty history. Check first.
- Undoing a macro in the same order. It must be reversed.
- Putting the business logic in the command. The receiver should do the work.
- Not saving the old value. For "set volume to 5", undo needs the previous volume.

## ❓ Follow-up questions

**What is the difference between Command and Strategy?**

> Strategy is about how to do something. Command represents what to do, as an object that I can store and undo.

**What is the difference between Command and Memento?**

> Command undoes by running the reverse action. Memento undoes by restoring a saved state.

**Can you give a real example?**

> Undo in a text editor, menu actions in a GUI, and background jobs in Celery.

**What are the roles?**

> The Command is the interface. The Concrete Command connects an action to a Receiver. The Receiver does the work. The Invoker runs the command. The Client creates and connects them.

**What if an action cannot be reversed, like sending an email?**

> I mark it as not undoable, or I use a compensating action, such as a correction email. Another option is to delay the sending for a few seconds, like "undo send".

**How do you undo a delete?**

> The command saves the deleted data before deleting it. Undo puts the data back.

**How do you limit memory for the history?**

> I keep only the last N commands, for example with `deque(maxlen=100)`.

**How is Command used in a job queue?**

> Each job is a command with its data. The producer puts it in the queue, and a worker executes it later. If it fails, the worker can retry it.

**Why should queued commands be idempotent?**

> Because a queue may deliver the same job twice. If the command is idempotent, running it again doesn't change the result, so a customer is not charged twice.

**Can you use a function instead of a class?**

> Yes, if I need only `execute`. In Python a function or lambda works. I use a class when I need undo or stored data.

**Which LLD problems use it?**

> Text editor undo and redo, a remote control, a task scheduler, and a smart home system.
