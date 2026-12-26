# Flyweight Pattern 🪶

> **Say it in one line:** Save memory by **sharing the common data** between many objects instead of storing it in each one.

- **Category:** Structural
- **Picture it:** A forest in a game. A million trees share one "Oak" model, and each stores only its position.
- **Spot it when you hear:** "millions of objects", "running out of memory", "mostly the same data".

---

## 🔴 Problem

Every tree stores its own copy of the same heavy data.

```python
class Tree:
    def __init__(self, x, y):
        self.x, self.y = x, y                 # different for each tree
        self.name = "Oak"
        self.texture = bytearray(1_000_000)   # 😬 same 1 MB, copied per tree

# 1,000,000 trees × 1 MB = about 1 TB
```

## 🟢 Fix

Split the data into two parts:

| Part | Meaning | Here | Stored |
|---|---|---|---|
| **Intrinsic** | Same for many objects | name, texture | Once, shared |
| **Extrinsic** | Different for each object | x, y | In each tree |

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

1,000 trees, but the texture was loaded once.

## 🗺️ Diagram

```
Tree (1,1) ──┐
Tree (5,2) ──┼──► TreeType "Oak"   (name + texture, stored once)
Tree (9,7) ──┘
```

## ✍️ Write it from memory

1. Separate shared data from unique data
2. Shared data goes in the flyweight class
3. Factory with a dict cache returns the existing one
4. Each object keeps its unique data and a reference

**Memory hook:** **in**trinsic = stored **in**side the flyweight, **ex**trinsic = kept **ex**ternal.

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Singleton** | One instance in total. Flyweight has one *per unique key*. |
| **Object Pool** | Objects are borrowed and returned. Flyweights are shared at the same time. |
| **Prototype** | Makes copies. Flyweight avoids them. |

## 🎤 Interview notes

- **Must be immutable:** changing a shared flyweight changes it for everyone.
- **Trade-off:** more complexity in exchange for less memory.
- **Real examples:** characters in a text editor, map tiles and particles in games, string interning (`sys.intern`), Java's `Integer` cache.

## ✅ Use / ❌ Skip

- ✅ A huge number of objects, with most of their data identical.
- ❌ Few objects, or little shared data.
