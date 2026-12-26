# Singleton Pattern 🔒

> **Say it in one line:** A class that allows **only one instance** and gives everyone the same access point to it.

- **Category:** Creational
- **Picture it:** A country has one president. Whoever asks for "the president" gets the same person.
- **Spot it when you hear:** "only one", "shared across the app", "config / logger / connection pool".

---

## 🔴 Problem

Each caller creates its own object, so their states drift apart.

```python
class Config:
    def __init__(self):
        self.debug = True

a = Config()
b = Config()
a.debug = False
print(b.debug)   # 😬 True: b never saw the change
```

## 🟢 Fix

Remember the first instance and keep returning it.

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

## 🗺️ Diagram

```
Config() ──┐
Config() ──┼──► _instance   (one shared object)
Config() ──┘
```

## ✍️ Write it from memory

1. Class variable `_instance = None`
2. Override `__new__`: if it is `None`, create it
3. Return `_instance`

---

## 🧰 Other ways in Python

**Module-level object:** the simplest and most Pythonic, because Python caches imports.

```python
# config.py
class _Config:
    def __init__(self):
        self.debug = True

config = _Config()        # elsewhere: from config import config
```

**Metaclass:** best when several classes need to be singletons.

```python
class SingletonMeta(type):
    _instances = {}

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Logger(metaclass=SingletonMeta):
    pass

print(Logger() is Logger())   # → True
```

**Thread-safe version:** two threads can both see `None` and create two objects, so add a lock.

```python
import threading

class Config:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls):
        if cls._instance is None:             # fast check, no lock
            with cls._lock:
                if cls._instance is None:     # check again inside the lock
                    cls._instance = super().__new__(cls)
        return cls._instance

print(Config() is Config())   # → True
```

Checking twice like this is called **double-checked locking**.

A class decorator that caches the instance also works, but the class name then points to a function, which breaks `isinstance`.

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Factory** | Decides *which class* to create. Singleton limits *how many*. |
| **Flyweight** | Shares *many* objects, one per unique key. Singleton has one in total. |
| **Monostate (Borg)** | Many objects that share one state. Singleton is one object. |

## 🎤 Interview notes

- **`__new__` vs `__init__`:** `__new__` creates the object, `__init__` initializes it.
- **Trap:** with the `__new__` version, `__init__` still runs on *every* `Config()` call and can reset your state. That is why `debug` is set inside `__new__`.
- **Why some call it an anti-pattern:** it is global state, it hides dependencies, and tests can affect each other.
- **Usual alternative:** Dependency Injection. Create one object and pass it in.
- **Real examples:** loggers, app config, connection pools, caches.

## ✅ Use / ❌ Skip

- ✅ Exactly one shared instance is truly required.
- ✅ Setup is expensive and should happen once.
- ❌ You only want easy global access. Pass the object in instead.
- ❌ You may need several later, such as one config per tenant.
