# Chain of Responsibility Pattern ⛓️

> **Say it in one line:** Pass a request along a **line of handlers** until one of them handles it.

- **Category:** Behavioral
- **Picture it:** Customer support. Level 1 tries, then Level 2, then the manager.
- **Spot it when you hear:** "escalate", "approval levels", "middleware", "pass it on".

---

## 🔴 Problem

One method knows every handler and every rule.

```python
def handle_ticket(severity):
    if severity == "low":
        print("Level 1 solved it")
    elif severity == "medium":
        print("Level 2 solved it")
    elif severity == "high":
        print("Manager solved it")
    # 😬 a new level or a new order means editing this again
```

## 🟢 Fix

Each handler either handles the ticket or passes it on.

```python
class Handler:                                # 1. base: knows the next handler
    def __init__(self):
        self._next = None

    def set_next(self, handler):
        self._next = handler
        return handler                        # allows a.set_next(b).set_next(c)

    def handle(self, severity):               # default: pass it on
        if self._next:
            self._next.handle(severity)
        else:
            print("Nobody could solve it")

class Level1(Handler):                        # 2. handle it, or pass it on
    def handle(self, severity):
        if severity == "low":
            print("Level 1 solved it")
        else:
            super().handle(severity)

class Level2(Handler):
    def handle(self, severity):
        if severity == "medium":
            print("Level 2 solved it")
        else:
            super().handle(severity)

class Manager(Handler):
    def handle(self, severity):
        if severity == "high":
            print("Manager solved it")
        else:
            super().handle(severity)

support = Level1()                            # 3. build the chain
support.set_next(Level2()).set_next(Manager())

support.handle("low")       # → Level 1 solved it
support.handle("high")      # → Manager solved it
support.handle("unknown")   # → Nobody could solve it
```

**Adding a Director:** one new class, linked in with `set_next()`.

## 🗺️ Diagram

```
              Handler
    ┌─────────────────────────┐
    │ _next                   │
    │ set_next()   handle()   │
    └────────────▲────────────┘
                 │ inherits
       ┌─────────┼─────────┐
    Level1     Level2    Manager

At runtime:
request ─► Level1 ──next──► Level2 ──next──► Manager ──► nobody
             │                │                 │
          handled?         handled?          handled?
```

## ✍️ Write it from memory

1. Base handler with `_next` and `set_next()`
2. Each handler: my job? handle it. Otherwise pass it on
3. Link them, and send requests to the **first** one

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Decorator** | Every layer normally adds something. A handler may stop the request. |
| **Observer** | Tells *everyone*. A chain goes one by one. |
| **Command** | Wraps the request as an object. A chain finds who handles it. |

## 🎤 Interview notes

- **Two styles:** *stop at the first match* (support tickets), or *everyone does a bit* (web middleware).
- **Trap:** a request can reach the end unhandled. Always define what happens then.
- **`return handler` in `set_next()`** is what makes `a.set_next(b).set_next(c)` work.
- **Trade-off:** long chains are harder to debug.
- **Real examples:** Express and Django middleware, expense approvals, DOM event bubbling, ATM cash dispensing.

## ✅ Use / ❌ Skip

- ✅ Several handlers are possible, and the sender shouldn't choose.
- ✅ The order or set of handlers may change.
- ❌ There is always exactly one known handler.
