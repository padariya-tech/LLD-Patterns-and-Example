# Visitor Pattern 🧑‍⚕️

## 🗣️ "Explain this pattern"

> Visitor is a behavioral pattern. It lets me add new operations to a group of classes without changing those classes each time.
>
> For example, I have circle and square, and I need area, JSON export and XML export. Normally, every new operation adds a method to every shape.
>
> With Visitor, each shape has only an `accept()` method, and each operation is a separate visitor class. Compilers use it on syntax trees. The trade-off is that new operations are easy, but a new shape means changing every visitor.

## 🔴 "What goes wrong without it?"

```python
class Circle:
    def area(self): ...
    def to_json(self): ...
    def to_xml(self): ...                     # 😬 what does XML have to do with a circle?

class Square:
    def area(self): ...
    def to_json(self): ...
    def to_xml(self): ...                     # 😬 and again in each shape
```

> Each new operation changes every shape. After some time, a circle contains JSON, XML and printing code that has nothing to do with being a circle. The code for one operation is also spread over many files.

## 💻 "Write the code"

```python
from abc import ABC, abstractmethod

class Visitor(ABC):                           # 1. one method per shape type
    @abstractmethod
    def visit_circle(self, circle): ...

    @abstractmethod
    def visit_square(self, square): ...

class Circle:                                 # 2. shapes only "let the visitor in"
    def __init__(self, radius):
        self.radius = radius

    def accept(self, visitor):
        return visitor.visit_circle(self)

class Square:
    def __init__(self, side):
        self.side = side

    def accept(self, visitor):
        return visitor.visit_square(self)

class AreaVisitor(Visitor):                   # 3. one class per operation
    def visit_circle(self, circle): return 3.14 * circle.radius ** 2
    def visit_square(self, square): return square.side ** 2

class NameVisitor(Visitor):
    def visit_circle(self, circle): return "circle"
    def visit_square(self, square): return "square"

for shape in [Circle(10), Square(4)]:
    print(shape.accept(NameVisitor()), shape.accept(AreaVisitor()))
# → circle 314.0
# → square 16
```

## 🗣️ "Explain your code"

> `Visitor` has one method for each shape. Every shape has `accept()`, which calls the matching method and passes itself. For example, circle calls `visit_circle(self)`. `AreaVisitor` and `NameVisitor` are two operations. For XML export, I add one more visitor, and the shapes don't change.

## ✏️ "Draw it"

```
circle.accept(area_visitor)
      │  "I'm a circle"
      ▼
area_visitor.visit_circle(circle)  ──► 314.0

             visit_circle   visit_square
AreaVisitor       ✔              ✔        ◄ new operation = new row (easy)
NameVisitor       ✔              ✔
                  ▲
                  new shape = new column (edit every visitor)
```

## 🏢 "Give me a real project example"

> A shopping cart with different tax rules. Books have no tax and electronics have 20 percent. The tax rules stay in one visitor, not in the products.

```python
from abc import ABC, abstractmethod

class CartVisitor(ABC):
    @abstractmethod
    def visit_book(self, book): ...

    @abstractmethod
    def visit_electronics(self, item): ...

class Book:
    def __init__(self, price): self.price = price
    def accept(self, visitor): return visitor.visit_book(self)

class Electronics:
    def __init__(self, price): self.price = price
    def accept(self, visitor): return visitor.visit_electronics(self)

class TaxVisitor(CartVisitor):
    def visit_book(self, book): return 0
    def visit_electronics(self, item): return item.price * 20 // 100

class ShippingVisitor(CartVisitor):
    def visit_book(self, book): return 10
    def visit_electronics(self, item): return 50

cart = [Book(100), Electronics(1000)]
print(sum(item.accept(TaxVisitor()) for item in cart))        # → 200
print(sum(item.accept(ShippingVisitor()) for item in cart))   # → 60
```

> If the government changes the tax rules, I change only `TaxVisitor`.

## 🧩 "Is there a simpler way in Python?"

> Yes, `functools.singledispatch`. It chooses the function by the type of the first argument, so the classes don't need an `accept()` method. It also works for classes I cannot edit.

```python
from functools import singledispatch

class Circle: ...
class Square: ...

@singledispatch
def describe(shape):
    raise TypeError("Unknown shape")

@describe.register
def _(shape: Circle): return "round"

@describe.register
def _(shape: Square): return "four sides"

print(describe(Circle()))   # → round
print(describe(Square()))   # → four sides
```

## ⚖️ "What are the pros and cons?"

> The advantages are that new operations are easy, the code for one operation is in one class, and a visitor can collect results as it moves. The disadvantages are that a new class means changing every visitor, visitors may need access to private data, and the pattern is harder to understand.

## ✅ "When would you use it, and when not?"

> I use it when the classes are stable and new operations come often, such as syntax trees, documents or tax rules. I avoid it when new classes are added often, or when there are only one or two operations.

## ⚠️ Mistakes to avoid

- Using it when the classes change often. That is its weak side.
- Using `isinstance` checks in the visitor instead of `accept()`.
- Forgetting to return the result from `accept()`.
- Forgetting to visit the children when the structure is a tree.

## ❓ Follow-up questions

**What is double dispatch?**

> It means that the method that runs depends on two types: the shape and the visitor. `accept()` selects the shape, and the visitor object selects the operation.

**What is the difference between Visitor and Strategy?**

> Strategy swaps one algorithm. A visitor has separate logic for each class in a group.

**Can you use it on classes you cannot change?**

> Not in the classic form, because each class needs an `accept()` method. In Python, I could use `functools.singledispatch` instead.

**Can you give a real example?**

> Compilers and linters. Python's `ast.NodeVisitor` uses this idea to walk through code, although it finds the method by class name instead of using `accept()`.

**Why not just use `isinstance` checks?**

> It works, but it is a long if-else, and nothing warns me when I forget a type. With an abstract visitor, Python raises an error when I create a visitor that is missing a method.

**Why does Python need `accept()`? Why not overload the method?**

> Python has no method overloading by type. Java has it, but it chooses the method at compile time from the declared type. `accept()` gives the correct method at runtime.

**How does Visitor work with a tree?**

> The visitor handles the current node and then calls `accept()` on each child. This is Visitor with Composite.

**What is the expression problem?**

> It is the difficulty of adding both new types and new operations easily. Normal classes make new types easy. Visitor makes new operations easy.

**Does it break encapsulation?**

> It can, because the visitor needs data from the object, so the object must expose it. I expose only what is needed.

**Can a visitor keep state?**

> Yes. For example, it can add up a total while it visits each item. I then create a new visitor for each run.

**Which LLD problems use it?**

> Shopping cart tax and shipping, file system reports, document export, and compilers.
