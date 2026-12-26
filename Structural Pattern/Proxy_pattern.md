# Proxy Pattern 🛡️

> **Say it in one line:** A **stand-in** with the same interface as the real object that **controls access** to it.

- **Category:** Structural
- **Picture it:** A bank card stands in for your account. You pay with it, but it checks before money moves.
- **Spot it when you hear:** "lazy load", "check permission first", "cache", "remote object".

---

## 🔴 Problem

Expensive objects are created even if nobody uses them.

```python
class RealImage:
    def __init__(self, name):
        self.name = name
        print(f"Loading {name} (slow)")

    def display(self):
        print(f"Showing {self.name}")

gallery = [RealImage("a.png"), RealImage("b.png")]   # 😬 both load immediately
gallery[0].display()                                 # but only one is viewed
```

## 🟢 Fix

The proxy creates the real object only when it is needed.

```python
from abc import ABC, abstractmethod

class Image(ABC):                             # 1. shared interface
    @abstractmethod
    def display(self): ...

class RealImage(Image):                       # 2. the expensive object
    def __init__(self, name):
        self.name = name
        print(f"Loading {name} (slow)")

    def display(self):
        print(f"Showing {self.name}")

class ImageProxy(Image):                      # 3. the stand-in
    def __init__(self, name):
        self.name = name
        self._real = None

    def display(self):
        if self._real is None:                # 4. load on first use
            self._real = RealImage(self.name)
        self._real.display()

gallery = [ImageProxy("a.png"), ImageProxy("b.png")]   # nothing loads yet
gallery[0].display()
# → Loading a.png (slow)
# → Showing a.png
gallery[0].display()
# → Showing a.png
```

## 🗺️ Diagram

```
Client ── display() ──► ImageProxy ── only when needed ──► RealImage
                        (same interface)
```

## ✍️ Write it from memory

1. Shared interface
2. Proxy holds the real object, or creates it later
3. Do the check, then forward the call

---

## 🧩 Types of proxy

| Type | What it does before forwarding |
|---|---|
| **Virtual** | Creates the object lazily (code above) |
| **Protection** | Checks permission |
| **Caching** | Returns a saved result if there is one |
| **Remote** | Sends the call to another machine (gRPC stub) |
| **Logging** | Records the call |

A protection proxy has the same shape:

```python
class Report:
    def read(self): print("Secret report")

class ReportProxy:
    def __init__(self, report, role):
        self._report = report
        self._role = role

    def read(self):
        if self._role != "admin":             # check first, then forward
            print("Access denied")
            return
        self._report.read()

ReportProxy(Report(), "guest").read()   # → Access denied
ReportProxy(Report(), "admin").read()   # → Secret report
```

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Decorator** | Same structure, but *adds features*. Proxy decides *if and when* the call happens. |
| **Adapter** | Changes the interface. Proxy keeps it. |
| **Facade** | Simplifies many classes. Proxy stands in for one. |

## 🎤 Interview notes

- **Proxy vs Decorator:** a proxy often creates or manages the real object itself. A decorator is always handed the object to wrap.
- **Trade-off:** an extra layer, and the first call to a lazy proxy is slow.
- **Real examples:** lazy-loaded ORM relationships, gRPC client stubs, Python's `weakref.proxy`, Spring's `@Transactional`.

## ✅ Use / ❌ Skip

- ✅ You need laziness, permission checks, caching, or logging without changing the real class.
- ❌ You don't need any control. Use the object directly.
