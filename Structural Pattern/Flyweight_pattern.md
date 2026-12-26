# Flyweight Pattern 🪶

## 🗣️ "Explain this pattern"

> Flyweight is a structural pattern. It saves memory by sharing common data between many objects, instead of storing it in every object.
>
> For example, a game has a million trees. If every tree stores the same one-megabyte texture, that is about one terabyte.
>
> With Flyweight, the name and texture are stored once and shared, and each tree stores only its position. I would use it only for a very large number of similar objects, because it adds complexity.

## 🔴 "What goes wrong without it?"

```python
class Tree:
    def __init__(self, x, y):
        self.x, self.y = x, y                 # different for each tree
        self.name = "Oak"
        self.texture = bytearray(1_000_000)   # 😬 same 1 MB, copied per tree

# 1,000,000 trees × 1 MB = about 1 TB
```

> Every tree stores the same name and the same 1 MB texture. Only x and y are different. A million trees need about 1 TB, so the game runs out of memory.

## 💻 "Write the code"

```python
class TreeType:                               # 1. flyweight: shared data
    def __init__(self, name):
        self.name = name
        self.texture = bytearray(1_000_000)
        print(f"Loaded {name}")

class TreeTypeFactory:                        # 2. cache: one object per name
    _cache = {}

    @classmethod
    def get(cls, name):
        if name not in cls._cache:
            cls._cache[name] = TreeType(name)
        return cls._cache[name]

class Tree:                                   # 3. unique data + shared reference
    def __init__(self, x, y, name):
        self.x, self.y = x, y
        self.type = TreeTypeFactory.get(name)

forest = [Tree(i, i, "Oak") for i in range(1000)]   # → Loaded Oak
print(forest[0].type is forest[999].type)           # → True
```

## 🗣️ "Explain your code"

> `TreeType` is the flyweight, and it holds the shared data. `TreeTypeFactory` keeps a cache and creates each type only once. `Tree` stores its own x and y and a reference to the shared type. I create 1,000 trees, but "Loaded Oak" prints only once.

## ✏️ "Draw it"

```
Tree (1,1) ──┐
Tree (5,2) ──┼──► TreeType "Oak"   (name + texture, stored once)
Tree (9,7) ──┘
```

## 🏢 "Give me a real project example"

> A text editor. A document can have millions of characters, but only a few styles. I store each style once, and each character keeps only its letter and a reference to the style.

```python
class Style:                                  # flyweight: shared
    def __init__(self, font, size):
        self.font, self.size = font, size

class StyleFactory:
    _styles = {}

    @classmethod
    def get(cls, font, size):
        key = (font, size)
        if key not in cls._styles:
            cls._styles[key] = Style(font, size)
        return cls._styles[key]

class Character:
    def __init__(self, letter, style):
        self.letter = letter                  # unique
        self.style = style                    # shared

document = [Character(c, StyleFactory.get("Arial", 12)) for c in "hello" * 1000]
document.append(Character("T", StyleFactory.get("Arial", 24)))

print(len(document))               # → 5001
print(len(StyleFactory._styles))   # → 2
```

## 🧩 "How do you make a flyweight immutable in Python?"

> I use a frozen dataclass. If someone tries to change a shared object, Python raises an error.

```python
from dataclasses import dataclass, FrozenInstanceError

@dataclass(frozen=True)
class Style:
    font: str
    size: int

style = Style("Arial", 12)
try:
    style.size = 20
except FrozenInstanceError:
    print("Cannot change a shared style")   # → Cannot change a shared style
```

## ⚖️ "What are the pros and cons?"

> The advantage is a large saving in memory. The disadvantages are more complex code, a small lookup cost, and shared objects that must never change.

## ✅ "When would you use it, and when not?"

> I use it when there are thousands or millions of objects, memory is a real problem, and most of the data is the same. I avoid it for a small number of objects. I would measure memory first.

## ⚠️ Mistakes to avoid

- Storing unique data, such as position, in the shared object.
- Making the flyweight mutable.
- Creating flyweights directly instead of through the factory, so nothing is shared.
- Mixing up the two terms: **in**trinsic is **in**side, **ex**trinsic is **ex**ternal.

## ❓ Follow-up questions

**What are intrinsic and extrinsic state?**

> Intrinsic state is shared and stored inside the flyweight, such as the texture. Extrinsic state is different for each object and stays outside, such as the position.

**Why should a flyweight be immutable?**

> Because many objects share it. If one changes it, it changes for all of them.

**What is the difference between Flyweight and Singleton?**

> Singleton has one instance in total. Flyweight has one instance per unique key, such as one for Oak and one for Pine.

**What is the difference between Flyweight and Object Pool?**

> In a pool, one user borrows an object and returns it. A flyweight is shared by many users at the same time.

**Can you give a real example?**

> Characters in a text editor, map tiles in games, and Java's `Integer` cache for small numbers.

**How much memory does it save? Give me numbers.**

> A million trees with a 1 MB texture need about 1 TB. With 10 tree types, the textures need only about 10 MB, plus the small position data for each tree.

**Is the factory thread-safe?**

> Not completely. Two threads can create the same flyweight at the same time. I add a lock around the check and the creation.

**What if the cache grows forever?**

> I can use weak references, such as `weakref.WeakValueDictionary`, so unused flyweights are removed from memory.

**How is Flyweight different from normal caching?**

> A cache mainly saves time by keeping results. Flyweight saves memory by sharing parts of objects. It uses a cache to do it.

**Where does Python itself use this idea?**

> CPython reuses small integers from -5 to 256, and it interns some strings, so equal values can share one object.

**Design a chess game. Where can you use it?**

> The piece type, with its color and image, can be shared between boards. The position is unique, so it stays on the board. This helps when a server runs thousands of games.
