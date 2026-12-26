# Chain of Responsibility Pattern ⛓️

## 🗣️ "Explain this pattern"

> Chain of Responsibility is a behavioral pattern. It passes a request along a chain of handlers until one of them handles it.
>
> For example, a support ticket goes to Level 1, then Level 2, then the manager. With if-else, one method knows every level and every rule.
>
> With a chain, each handler either handles the request or passes it to the next one, and the sender doesn't know who will handle it. Middleware and approval flows are common examples. I must also decide what happens if nobody handles it.

## 🔴 "What goes wrong without it?"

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

> One function knows all the levels and rules. If I add a director or change the order, I must edit it. I also cannot use a different chain for another type of customer.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> `Handler` is the base class. It stores the next handler, and by default it passes the request on. `Level1`, `Level2` and `Manager` check whether it is their job. If not, they call `super().handle()`, which passes it on. I connect them with `set_next()` and send every request to the first handler.

## ✏️ "Draw it"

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

## 🏢 "Give me a real project example"

> Cash dispensing in an ATM. This is a common LLD question. The 500 handler gives as many notes as it can, and passes the remaining amount to the 200 handler, and so on.

```python
class NoteHandler:
    def __init__(self, value):
        self.value = value
        self._next = None

    def set_next(self, handler):
        self._next = handler
        return handler

    def dispense(self, amount):
        count, rest = divmod(amount, self.value)
        if count:
            print(f"{count} x {self.value}")
        if rest and self._next:
            self._next.dispense(rest)
        elif rest:
            print(f"Cannot dispense {rest}")

atm = NoteHandler(500)
atm.set_next(NoteHandler(200)).set_next(NoteHandler(100))

atm.dispense(1300)
# → 2 x 500
# → 1 x 200
# → 1 x 100
```

> In a real ATM, I first check that the full amount is possible, so it never gives only part of the money. Each handler also needs its note count.

## 🧩 "Show me middleware"

> Here every handler does some work and calls the next one. Any handler can also stop the request.

```python
def logging(request, next_handler):
    print("Log request")
    return next_handler(request)

def auth(request, next_handler):
    if not request.get("user"):
        return "401 Unauthorized"             # stop the chain
    return next_handler(request)

def build_chain(middlewares, final):
    handler = final
    for middleware in reversed(middlewares):
        handler = (lambda m, n: lambda request: m(request, n))(middleware, handler)
    return handler

app = build_chain([logging, auth], lambda request: "200 OK")
print(app({"user": "asha"}))
# → Log request
# → 200 OK
print(app({}))
# → Log request
# → 401 Unauthorized
```

## ⚖️ "What are the pros and cons?"

> The advantages are that the sender doesn't know the handler, each handler has one job, and I can change the order easily. The disadvantages are that a request may not be handled, and long chains are harder to debug.

## ✅ "When would you use it, and when not?"

> I use it for approvals, support levels, middleware, validation steps and log levels. I avoid it when I already know the one correct handler. A dictionary lookup is simpler.

## ⚠️ Mistakes to avoid

- Forgetting to pass the request on, so it disappears silently.
- No plan for a request that nobody handles.
- Building a chain that loops back to itself.
- Wrong order, such as putting a general handler before a specific one.

## ❓ Follow-up questions

**Why does `set_next()` return the handler?**

> So that I can build the chain in one line, such as `a.set_next(b).set_next(c)`.

**What if nobody handles the request?**

> I need a default. In my code, the end of the chain prints a message. In a real system, I would raise an error or use a fallback handler.

**Can more than one handler process the request?**

> Yes. In web middleware, each handler does some work, such as logging or authentication, and then passes the request on.

**What is the difference between this and Decorator?**

> A decorator normally adds behavior and always calls the inner object. A handler can stop the request.

**Can you give a real example?**

> Express and Django middleware, expense approvals, and cash dispensing in an ATM.

**How do you change the order at runtime?**

> I connect the handlers from a list or a config. To change the order, I rebuild the chain from the new list.

**Can you use a list instead of linked handlers?**

> Yes. A loop goes over the list and stops when a handler returns True. It is simpler and easier to debug. Linked handlers are the classic form.

**What is the performance cost?**

> In the worst case the request visits every handler, so it is O(n). I put the most common handlers first.

**How do you debug a long chain?**

> I log the handler's name each time it handles or passes a request. A request ID connects the lines.

**What is the difference between Chain and Observer?**

> Observer tells everyone. A chain goes one by one and can stop.

**What is the difference between Chain and Command?**

> Command wraps a request as an object. Chain finds who handles a request. They can be used together.

**How would you design a logger with levels?**

> I create handlers for console, file and email, each with a minimum level. Every handler writes the message if the level is high enough, and then always passes it on.

**Which LLD problems use it?**

> ATM, logging framework, expense approval, support tickets, and request validation.
