# Interpreter Pattern 🗣️

> **Say it in one line:** Turn each **grammar rule into a class**, build a tree from them, and evaluate it with `interpret()`.

- **Category:** Behavioral
- **Picture it:** A calculator reads `(3 + 4) * 2` as a small tree and works it out from the bottom up.
- **Spot it when you hear:** "rules engine", "expression", "mini language", "search filter syntax".

---

## 🔴 Problem

One function reads the text and calculates at the same time.

```python
def evaluate(text):
    tokens = text.split()
    result = int(tokens[0])
    for op, num in zip(tokens[1::2], tokens[2::2]):
        if op == "+": result += int(num)
        elif op == "*": result *= int(num)
    return result

print(evaluate("3 + 4 * 2"))   # 😬 14, but the correct answer is 11
```

It ignores precedence and brackets, and every new rule makes it messier.

## 🟢 Fix

Every rule is a small class with the same method.

```python
from abc import ABC, abstractmethod

class Expression(ABC):                        # 1. shared interface
    @abstractmethod
    def interpret(self): ...

class Number(Expression):                     # 2. terminal: a plain value
    def __init__(self, value):
        self.value = value

    def interpret(self):
        return self.value

class Add(Expression):                        # 3. non-terminal: combines others
    def __init__(self, left, right):
        self.left, self.right = left, right

    def interpret(self):
        return self.left.interpret() + self.right.interpret()

class Multiply(Expression):
    def __init__(self, left, right):
        self.left, self.right = left, right

    def interpret(self):
        return self.left.interpret() * self.right.interpret()

# 3 + 4 * 2
print(Add(Number(3), Multiply(Number(4), Number(2))).interpret())   # → 11

# (3 + 4) * 2
print(Multiply(Add(Number(3), Number(4)), Number(2)).interpret())   # → 14
```

**Adding subtraction:** one new class. The others stay the same.

## 🗺️ Diagram

```
3 + 4 * 2                    (3 + 4) * 2

    Add = 11                    Multiply = 14
   ╱   ╲                         ╱    ╲
  3   Multiply = 8           Add = 7   2
        ╱  ╲                  ╱  ╲
       4    2                3    4

The shape of the tree decides the order.
```

## ✍️ Write it from memory

1. `Expression` interface with `interpret()`
2. **Terminal** returns its value
3. **Non-terminal** interprets its children and combines the results

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Composite** | Same tree structure. Interpreter uses it to *evaluate a language*. |
| **Visitor** | Adds other operations to the tree, such as printing it. |

## 🎤 Interview notes

- **It is not a parser:** turning the text into the tree is a separate step.
- **Context (optional):** holds variable values for expressions like `x + 2`, passed in as `interpret(context)`.
- **Trade-off:** one class per rule gets out of hand for a large grammar.
- **How often is it used?** Rarely by hand. Know the idea and a small example.
- **Real examples:** rules engines, search filters, regular expressions, SQL `WHERE` conditions.

## ✅ Use / ❌ Skip

- ✅ The language is small and simple, and evaluated often.
- ❌ The grammar is complex. Use a parser library.
