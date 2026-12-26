# Decorator Pattern 🎁

## 🗣️ "Explain this pattern"

> Decorator is a structural pattern. It adds behavior to an object at runtime by wrapping it in another object with the same interface.
>
> For example, a coffee shop has a latte with optional milk and caramel. With inheritance, I need a class for every combination, and that number grows very fast.
>
> With Decorator, each add-on is a wrapper, and I can stack them in any combination. Java I/O streams and web middleware work like this. The downside is that many layers are harder to debug.

## 🔴 "What goes wrong without it?"

```python
class Latte: ...
class LatteWithMilk(Latte): ...
class LatteWithCaramel(Latte): ...
class LatteWithMilkAndCaramel(Latte): ...
# 😬 n add-ons → up to 2ⁿ classes
```

> Every combination needs a class. With 3 add-ons there are up to 8 classes, and with 10 add-ons more than 1000. If the price of milk changes, I must edit many of them.

## 💻 "Write the code"

```python
from abc import ABC, abstractmethod

class Beverage(ABC):                          # 1. shared interface
    @abstractmethod
    def cost(self): ...

class Latte(Beverage):                        # 2. base object
    def cost(self): return 100

class AddOn(Beverage):                        # 3. decorator: IS-A and HAS-A Beverage
    def __init__(self, drink: Beverage):
        self.drink = drink

class Milk(AddOn):                            # 4. inner result + its own extra
    def cost(self): return self.drink.cost() + 10

class Caramel(AddOn):
    def cost(self): return self.drink.cost() + 20

order = Latte()
order = Milk(order)
order = Caramel(order)
print(order.cost())   # → 130
```

## 🗣️ "Explain your code"

> `Beverage` is the common interface and `Latte` is the base object. `AddOn` is the decorator: it is a beverage and it also has a beverage inside. `Milk` calls the inner `cost()` and adds 10. `Caramel` adds 20. So the final cost is 100 plus 10 plus 20, which is 130.

## ✏️ "Draw it"

```
              Beverage
                 ▲
       ┌─────────┴─────────┐
     Latte               AddOn ── HAS-A ──► Beverage
  (base object)            ▲
                 ┌─────────┼───────────┐
               Milk     Caramel   WhippedCream

Wrapping at runtime:   Caramel( Milk( Latte ) )
cost():                20   +   10  + 100   = 130
```

## 🏢 "Give me a real project example"

> A data source that can be compressed or encrypted. I can use none, one or both, and the client code stays the same.

```python
from abc import ABC, abstractmethod

class Writer(ABC):
    @abstractmethod
    def write(self, data): ...

class FileWriter(Writer):
    def write(self, data): return f"file({data})"

class WriterDecorator(Writer):
    def __init__(self, writer: Writer):
        self._writer = writer

    def write(self, data): return self._writer.write(data)

class Compress(WriterDecorator):
    def write(self, data): return super().write(f"zip({data})")

class Encrypt(WriterDecorator):
    def write(self, data): return super().write(f"encrypt({data})")

print(FileWriter().write("hi"))                      # → file(hi)
print(Compress(FileWriter()).write("hi"))            # → file(zip(hi))
print(Compress(Encrypt(FileWriter())).write("hi"))   # → file(encrypt(zip(hi)))
```

> The outer decorator runs first, so here the data is compressed and then encrypted.

## 🧩 "Write a Python function decorator"

> This is asked often in Python interviews. A function decorator takes a function and returns a new one that adds behavior. `functools.wraps` keeps the original name and docstring.

```python
import functools

def log_call(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log_call                                     # same as: add = log_call(add)
def add(a, b):
    return a + b

print(add(2, 3))
# → Calling add
# → 5
```

**With an argument, one more level is needed:**

```python
import functools

def retry(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except ConnectionError:
                    print(f"Attempt {attempt} failed")
            raise ConnectionError("All attempts failed")
        return wrapper
    return decorator

calls = []

@retry(times=3)
def fetch():
    calls.append(1)
    if len(calls) < 2:
        raise ConnectionError
    return "data"

print(fetch())
# → Attempt 1 failed
# → data
```

## ⚖️ "What are the pros and cons?"

> The advantages are any combination at runtime, no class explosion, and one small class for each feature. The disadvantages are many small objects, harder debugging, and it is difficult to remove one layer from the middle.

## ✅ "When would you use it, and when not?"

> I use it for optional features that can be combined, such as logging, compression or add-ons. I avoid it when there are only one or two fixed versions, or when the interface is very large, because each decorator must forward every method.

## ⚠️ Mistakes to avoid

- Forgetting to call the inner object, which breaks the chain.
- Adding new public methods to a decorator. The next wrapper hides them.
- Checking the type of a wrapped object with `isinstance(order, Latte)`. It is now `Milk`.
- Ignoring the order when the order matters.

## ❓ Follow-up questions

**Why does the decorator have the same interface as the object?**

> So the client can use a wrapped object exactly like the original, and so that decorators can wrap other decorators.

**What is the difference between Decorator and Proxy?**

> The structure is similar, but the purpose is different. Decorator adds behavior. Proxy controls access.

**What is the difference between Decorator and inheritance?**

> Inheritance is fixed when I write the class and applies to all its objects. Decorator works at runtime, on a single object.

**Is it the same as Python's `@decorator`?**

> It is a related idea, but not the same. Python's syntax wraps functions or classes. The GoF pattern wraps objects that share an interface.

**Does the order matter?**

> Sometimes. For add-on prices, no. But compressing and then encrypting is different from encrypting and then compressing.

**Why have a base decorator class?**

> It holds the wrapped object and forwards calls by default. Then each decorator overrides only the method it changes.

**How do you add the same add-on twice?**

> I wrap twice, such as `Milk(Milk(Latte()))`. This is easy with Decorator and difficult with inheritance.

**What is the difference between Decorator and Strategy?**

> Decorator changes the outside of an object by adding layers. Strategy changes the inside by replacing an algorithm.

**What is the difference between Decorator and Chain of Responsibility?**

> Both link objects together. A decorator adds behavior and normally always continues. A handler can stop the request.

**What is the difference between Decorator and Adapter?**

> Decorator keeps the interface and adds behavior. Adapter changes the interface.

**Which SOLID principles does it follow?**

> Open/Closed, because I add features with new classes, and Single Responsibility, because each decorator does one thing.

**Design a pizza or coffee billing system. How do you do it?**

> The base item has a `cost()` method, and every topping is a decorator that adds its price. If the bill must list the items, I add a `description()` method in the same way.
