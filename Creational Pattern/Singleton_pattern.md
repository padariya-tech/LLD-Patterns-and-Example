# Singleton Pattern 🔒

## 🗣️ "Explain this pattern"

> Singleton is a creational pattern. It makes sure a class has only one instance, and it gives the whole application one way to access it.
>
> The problem it solves is shared resources. For example, if every module creates its own config object, one module changes a setting and the others never see it.
>
> So the class remembers its first instance and returns the same one every time. I would use it for a logger, app config, or a connection pool. The main downside is that it is global state, which makes testing harder.

## 🔴 "What goes wrong without it?"

```python
class Config:
    def __init__(self):
        self.debug = True

a = Config()
b = Config()
a.debug = False
print(b.debug)   # 😬 True: b never saw the change
```

> Every call creates a separate object. I change `debug` on one, and the other still has the old value. In a real application this also wastes resources, for example by opening many connection pools.

## 💻 "Write the code"

```python
class Config:
    _instance = None                          # 1. a place to remember it

    def __new__(cls):
        if cls._instance is None:             # 2. create only the first time
            cls._instance = super().__new__(cls)
            cls._instance.debug = True
        return cls._instance                  # 3. always return the same one

a = Config()
b = Config()
a.debug = False
print(b.debug)   # → False
print(a is b)    # → True
```

## 🗣️ "Explain your code"

> `_instance` is a class variable that stores the single object. `__new__` is the method that creates objects in Python, so I override it. The first call finds `None` and creates the object. Every later call returns the same one. That is why `a is b` is True.

## ✏️ "Draw it"

```
Config() ──┐
Config() ──┼──► _instance   (one shared object)
Config() ──┘
```

## 🏢 "Give me a real project example"

> A logger. The whole application should write to one logger, so all messages stay together. I use a metaclass here because then `__init__` runs only once, and I can reuse the same metaclass for other singletons.

```python
import threading

class SingletonMeta(type):
    _instances = {}
    _lock = threading.Lock()

    def __call__(cls, *args, **kwargs):       # runs when we write Logger()
        with cls._lock:
            if cls not in cls._instances:
                cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Logger(metaclass=SingletonMeta):
    def __init__(self):
        self.messages = []

    def log(self, message):
        self.messages.append(message)

Logger().log("Order created")
Logger().log("Payment done")
print(Logger().messages)   # → ['Order created', 'Payment done']
```

## 🧩 "What are the different ways to implement it?"

| Way | Good | Bad |
|---|---|---|
| Override `__new__` | Easy to write in an interview | `__init__` runs on every call |
| Metaclass | `__init__` runs once, reusable | Harder to explain |
| Module-level object | Simplest in Python | Created on import, not enforced |
| Class decorator | Short | The class name becomes a function, so `isinstance` breaks |

> There is also eager and lazy creation. Eager creates the object at startup, which is simple and avoids the race. Lazy creates it on first use, which saves resources but needs a lock.

**The alternative, dependency injection:**

```python
class Config:
    def __init__(self, debug):
        self.debug = debug

class OrderService:
    def __init__(self, config):               # the dependency is visible
        self.config = config

config = Config(debug=True)                   # created once, at startup
service = OrderService(config)
print(service.config.debug)   # → True
```

> I still create only one object, but I pass it in. In a test I can easily pass a different config.

## ⚖️ "What are the pros and cons?"

> The advantages are one shared state, setup that runs only once, and easy access. The disadvantages are global state, hidden dependencies, harder testing, and extra care with threads. It also breaks Single Responsibility a little, because the class does its own job and also controls its own creation.

## ✅ "When would you use it, and when not?"

> I use it when there must be exactly one shared object, such as a logger, config, cache or connection pool. I avoid it when I only want easy access, when tests need separate objects, or when I may need several instances later, such as one config per tenant.

## ⚠️ Mistakes to avoid

- Putting data in `__init__` with the `__new__` version, so every call resets it.
- Forgetting thread safety. Mention the lock before the interviewer asks.
- Saying that Python's GIL makes it safe. It doesn't: a thread can switch between the check and the creation.
- Calling a class with only static methods a singleton. It has no instance at all.

## ❓ Follow-up questions

**Is this thread-safe?**

> No. Two threads can both see `None` and create two objects. I fix it with a lock, and I check again inside the lock. This is called double-checked locking.

```python
import threading

class Config:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
        return cls._instance

print(Config() is Config())   # → True
```

**What is the difference between `__new__` and `__init__`?**

> `__new__` creates the object, and `__init__` fills in its data. In a singleton, `__init__` still runs on every call and can reset the data. So I set the data inside `__new__`, or guard `__init__` with a flag.

**Is there a simpler way in Python?**

> Yes, a module-level object. Python caches imports, so every file that imports it gets the same object.

**Why do people call it an anti-pattern?**

> Because it is global state. It hides dependencies, and one test can affect another. The usual alternative is dependency injection: create one object and pass it in.

**Why check `None` twice in double-checked locking?**

> The first check avoids taking the lock on every call. The second check is needed because another thread may have created the object while I was waiting for the lock.

**How do you test code that uses a singleton?**

> I reset the instance between tests, or better, I inject the object so that the test can pass a fake one.

**Is a singleton shared between processes or servers?**

> No. Each process has its own instance. If several servers must share state, I use an external store such as Redis or a database.

**What happens if you subclass a singleton?**

> With the simple `__new__` version, a subclass can get the parent's instance if the parent was created first, because it inherits `_instance`. The metaclass version avoids this, because it keeps one instance per class.

**How can a singleton be broken?**

> In Python, `copy.deepcopy` or pickle can create a second object. In Java, reflection, serialization and cloning can. An enum singleton in Java protects against these.

**What is the difference between Singleton and a static class?**

> A singleton is a real object. I can pass it around, it can implement an interface, and it can be created lazily. A static class is only a group of functions.

**What is the Monostate or Borg pattern?**

> It allows many objects, but they all share the same state. Singleton has only one object.
