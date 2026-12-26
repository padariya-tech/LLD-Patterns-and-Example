# Builder Pattern 🧱

## 🗣️ "Explain this pattern"

> Builder is a creational pattern. It creates a complex object step by step, and then a `build()` method returns the finished object.
>
> The problem it solves is a constructor with too many parameters. A call like `Pizza("large", True, False, True)` is hard to read and easy to get wrong. This is called a telescoping constructor.
>
> With a builder, each option has its own named method, and I validate everything in `build()`. Query builders are a good real example. The downside is extra code, so I would not use it for an object with only a few fields.

## 🔴 "What goes wrong without it?"

```python
class Pizza:
    def __init__(self, size, cheese, olives, mushrooms, stuffed_crust):
        ...

pizza = Pizza("large", True, False, True, False)   # 😬 what does each flag mean?
```

> I cannot tell what each True or False means. If I swap two of them, Python gives no error, and the customer gets the wrong pizza. Each new option makes the constructor longer.

## 💻 "Write the code"

```python
class Pizza:                                  # 1. the finished product
    def __init__(self, size, toppings, stuffed_crust):
        self.size = size
        self.toppings = toppings
        self.stuffed_crust = stuffed_crust

class PizzaBuilder:                           # 2. collects the options
    def __init__(self):
        self._size = None
        self._toppings = []
        self._stuffed_crust = False

    def size(self, size):
        self._size = size
        return self                           # 3. return self → allows chaining

    def topping(self, name):
        self._toppings.append(name)
        return self

    def stuffed_crust(self):
        self._stuffed_crust = True
        return self

    def build(self):                          # 4. validate, then create
        if self._size is None:
            raise ValueError("Size is required")
        return Pizza(self._size, list(self._toppings), self._stuffed_crust)

pizza = (
    PizzaBuilder()
    .size("large")
    .topping("olives")
    .topping("mushrooms")
    .build()
)
print(pizza.size, pizza.toppings)   # → large ['olives', 'mushrooms']
```

## 🗣️ "Explain your code"

> `Pizza` is the final product. `PizzaBuilder` stores the options with default values. Each method sets one option and returns `self`, which allows me to chain the calls. Finally, `build()` checks that the size is set and creates the pizza.

## ✏️ "Draw it"

```
PizzaBuilder() ─► .size() ─► .topping() ─► .topping() ─► .build() ─► Pizza
                 └──── each step returns self ────┘      validates
```

## 🏢 "Give me a real project example"

> An HTTP request. The URL is required, but headers, body and timeout are optional. The builder also checks a rule across fields: a GET request should not have a body here.

```python
class Request:
    def __init__(self, method, url, headers, body):
        self.method = method
        self.url = url
        self.headers = headers
        self.body = body

class RequestBuilder:
    def __init__(self, url):                  # required value goes here
        self._url = url
        self._method = "GET"
        self._headers = {}
        self._body = None

    def method(self, method):
        self._method = method
        return self

    def header(self, key, value):
        self._headers[key] = value
        return self

    def body(self, body):
        self._body = body
        return self

    def build(self):
        if self._method == "GET" and self._body:
            raise ValueError("GET cannot have a body")
        return Request(self._method, self._url, dict(self._headers), self._body)

request = (
    RequestBuilder("/orders")
    .method("POST")
    .header("Auth", "token")
    .body("pizza")
    .build()
)
print(request.method, request.url, request.headers)   # → POST /orders {'Auth': 'token'}
```

## 🧩 "What is a Director? Show me"

> A director stores common recipes. The builder knows how to add each part, and the director knows which parts to add and in what order.

```python
class PizzaBuilder:
    def __init__(self):
        self.parts = []

    def add(self, part):
        self.parts.append(part)
        return self

    def build(self):
        return " + ".join(self.parts)

class Director:
    def margherita(self, builder):
        return builder.add("base").add("tomato").add("cheese").build()

print(Director().margherita(PizzaBuilder()))   # → base + tomato + cheese
```

## ⚖️ "What are the pros and cons?"

> The advantages are readable code, optional parts in any order, and validation in one place. The final object can also be immutable. The disadvantages are more code, and the builder repeats the fields of the product.

## ✅ "When would you use it, and when not?"

> I use it when an object has many optional parts, needs several steps, or has rules across fields. I avoid it for small objects, where keyword arguments or a dataclass are enough.

## ⚠️ Mistakes to avoid

- Forgetting `return self`, so chaining fails with an error on `None`.
- Forgetting to call `build()` and using the builder as the product.
- Sharing the builder's list with the product. Copy it in `build()`.
- Skipping validation. It is one of the main reasons to use a builder.

## ❓ Follow-up questions

**Why do you return `self`?**

> So that I can chain the methods. This style is called a fluent interface.

**Do you need Builder in Python?**

> Often not. Keyword arguments with defaults or a dataclass handle simple cases. I use a builder when there are several steps, conditions, or validation.

**What is the difference between Builder and Factory?**

> Builder creates one complex object in many steps. Factory picks a class and creates the object in one call.

**Can you give a real example?**

> SQLAlchemy queries, where I chain `select`, `where` and `limit`, and Java's `HttpRequest.newBuilder()`.

**How do you handle required fields?**

> I take them in the builder's constructor, or I check them in `build()` and raise an error if one is missing.

**How does Builder help with immutability?**

> The builder is mutable while I collect values. The product gets all its values at once in the constructor, so it needs no setters.

**Can you reuse a builder?**

> Yes, if `build()` creates a new product and copies lists and dictionaries. Otherwise two products can share the same list.

**Why is Builder more common in Java than in Python?**

> Java has no named or default arguments, so long constructors are a bigger problem there. Python solves the simple cases in the language.

**What is a step builder?**

> It is a builder where each step returns a different type, so the compiler forces the correct order. It is more useful in typed languages such as Java.

**What is the difference between Builder and a setter?**

> With setters, the object exists before it is complete, so someone can use it half-ready. With a builder, I get the object only after `build()` validates it.
