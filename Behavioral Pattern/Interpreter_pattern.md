# Interpreter Pattern 🗣️

## 🗣️ "Explain this pattern"

> Interpreter is a behavioral pattern. It represents each grammar rule as a class, builds a tree from them, and evaluates it with an `interpret()` method.
>
> For example, take `3 + 4 * 2`. A simple function that reads left to right gives 14, but the correct answer is 11.
>
> With Interpreter, the expression becomes a tree, and the shape of the tree decides the order. I would use it for small languages, such as rules engines or search filters. For a complex grammar, I would use a parser library.

## 🔴 "What goes wrong without it?"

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

> The function goes from left to right, so it adds before it multiplies and gives 14 instead of 11. If I add brackets, minus and variables here, it becomes difficult to read and test.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> `Expression` is the common interface. `Number` is a terminal expression, and it returns its own value. `Add` and `Multiply` are non-terminal: they interpret the left and right sides and combine the results. In the first example, multiply is inside add, so it is calculated first and the answer is 11.

## ✏️ "Draw it"

```
3 + 4 * 2                    (3 + 4) * 2

    Add = 11                    Multiply = 14
   ╱   ╲                         ╱    ╲
  3   Multiply = 8           Add = 7   2
        ╱  ╲                  ╱  ╲
       4    2                3    4

The shape of the tree decides the order.
```

## 🏢 "Give me a real project example"

> A rules engine for discounts. The rule is: the customer is an adult and is a member. The context holds the customer's data. The business can build new rules by combining small ones.

```python
class GreaterThan:                            # terminal
    def __init__(self, field, value):
        self.field, self.value = field, value

    def interpret(self, context): return context[self.field] > self.value

class IsTrue:                                 # terminal
    def __init__(self, field):
        self.field = field

    def interpret(self, context): return context[self.field]

class And:                                    # non-terminal
    def __init__(self, left, right):
        self.left, self.right = left, right

    def interpret(self, context):
        return self.left.interpret(context) and self.right.interpret(context)

class Or:                                     # non-terminal
    def __init__(self, left, right):
        self.left, self.right = left, right

    def interpret(self, context):
        return self.left.interpret(context) or self.right.interpret(context)

rule = And(GreaterThan("age", 17), IsTrue("member"))
print(rule.interpret({"age": 25, "member": True}))   # → True
print(rule.interpret({"age": 15, "member": True}))   # → False
```

## 🧩 "How do you build the tree from text?"

> That is the parser's job. For plus and multiply, I split on plus first and then on multiply. Multiply ends up deeper in the tree, so it is calculated first.

```python
class Number:
    def __init__(self, value): self.value = value
    def interpret(self): return self.value

class Add:
    def __init__(self, left, right): self.left, self.right = left, right
    def interpret(self): return self.left.interpret() + self.right.interpret()

class Multiply:
    def __init__(self, left, right): self.left, self.right = left, right
    def interpret(self): return self.left.interpret() * self.right.interpret()

def parse(text):
    if "+" in text:                           # lowest precedence first
        left, right = text.split("+", 1)
        return Add(parse(left), parse(right))
    if "*" in text:
        left, right = text.split("*", 1)
        return Multiply(parse(left), parse(right))
    return Number(int(text))

print(parse("3 + 4 * 2").interpret())   # → 11
```

> This small parser doesn't support brackets or minus. For those I would write a recursive descent parser or use a library.

## ⚖️ "What are the pros and cons?"

> The advantages are that each rule is a small class, new rules are easy to add, and rules can be combined and tested alone. The disadvantages are too many classes for a large grammar, and slower evaluation than compiled code.

## ✅ "When would you use it, and when not?"

> I use it for small languages that change often, such as discount rules, search filters or alerts. I avoid it for complex grammars. There I use a parser library or an existing language.

## ⚠️ Mistakes to avoid

- Saying that Interpreter parses text. It evaluates a tree that already exists.
- Using Python's `eval()` on user input. It can run any code, so it is a security risk.
- Using it for a large language.
- Building the tree in the wrong shape, which gives the wrong precedence.

## ❓ Follow-up questions

**What are terminal and non-terminal expressions?**

> A terminal has no children, like a number. A non-terminal contains other expressions, like add.

**Does this pattern parse the text?**

> No. It only evaluates the tree. Converting the text into a tree is the job of a parser.

**How would you support variables?**

> I pass a context to `interpret()`, usually a dictionary of names and values. A `Variable` class looks up its value there.

**What is the difference between Interpreter and Composite?**

> The tree structure is the same. Interpreter uses it specifically to evaluate a language.

**What is an abstract syntax tree?**

> It is a tree that represents the structure of an expression or program. The objects in this pattern form such a tree.

**How do you evaluate an expression without this pattern?**

> I use two stacks, one for numbers and one for operators, or I convert it to postfix with the shunting-yard algorithm. This is the common answer when the question is only "build a calculator".

**Why not use `eval()`?**

> Because it can run any Python code, including harmful code from a user. With Interpreter, only the rules I created are possible.

**What is the time complexity?**

> O(n), where n is the number of nodes, because each node is evaluated at most once.

**How do you make it faster if the same rule runs many times?**

> I parse the rule once, keep the tree, and run it with different contexts. I can also share the same terminal objects, which is Flyweight.

**How do you let business users create rules?**

> I store the rules as JSON in a database, and a small function builds the tree from it. Then a rule can change without a new release.

**How do you add another operation, like printing the expression?**

> I add a method to each class, or I use Visitor so the classes don't change.

**Which LLD problems use it?**

> Rules engine, search filters, a simple calculator, and alert conditions such as "CPU is above 80 and memory is above 70".
