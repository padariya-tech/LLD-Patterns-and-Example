# Composite Pattern 🌳

> **Say it in one line:** Treat a **single object** and a **group of objects** the same way, through one shared interface.

- **Category:** Structural
- **Picture it:** Files and folders. Ask either one for its size. A folder just asks everything inside it.
- **Spot it when you hear:** "tree", "nested", "folder in a folder", "part and whole".

---

## 🔴 Problem

The client must check the type at every step.

```python
class File:
    def __init__(self, size): self.size = size

class Folder:
    def __init__(self, items): self.items = items

def total_size(item):
    if isinstance(item, File):                # 😬 repeated for size, print, delete...
        return item.size
    return sum(total_size(child) for child in item.items)
```

## 🟢 Fix

Both classes get the same method. The folder passes the call to its children.

```python
from abc import ABC, abstractmethod

class FileSystemItem(ABC):                    # 1. shared interface
    @abstractmethod
    def get_size(self): ...

class File(FileSystemItem):                   # 2. leaf: does the real work
    def __init__(self, size):
        self.size = size

    def get_size(self):
        return self.size

class Folder(FileSystemItem):                 # 3. composite: asks its children
    def __init__(self):
        self.children = []

    def add(self, item):
        self.children.append(item)

    def get_size(self):
        return sum(child.get_size() for child in self.children)

pictures = Folder()
pictures.add(File(30))
pictures.add(File(20))

root = Folder()
root.add(File(50))
root.add(pictures)                            # a folder inside a folder

print(root.get_size())   # → 100
```

## 🗺️ Diagram

```
root.get_size() = 100
 ├── File 50
 └── pictures.get_size() = 50
      ├── File 30
      └── File 20
```

## ✍️ Write it from memory

1. Shared interface with the operation
2. **Leaf** returns its own value
3. **Composite** holds a list and calls the same method on each child

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Decorator** | Wraps *one* object to add behavior. Composite holds *many* children. |
| **Iterator** | Walks through a structure. Composite *is* the structure. |
| **Interpreter** | A Composite used to evaluate a grammar. |

## 🎤 Interview notes

- **Roles:** Component (interface), Leaf, Composite.
- **Why it works:** recursion. The leaf is the base case.
- **Common question:** where does `add()` go? On the composite only is safer. On the shared interface is more uniform, but then `File.add()` makes no sense.
- **Real examples:** HTML DOM, UI components, org charts, nested menus.

## ✅ Use / ❌ Skip

- ✅ Your data is a tree and operations apply at any level.
- ❌ The data is flat.
- ❌ Leaves and groups need very different methods.
