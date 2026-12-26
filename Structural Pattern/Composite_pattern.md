# Composite Pattern 🌳

## 🗣️ "Explain this pattern"

> Composite is a structural pattern. It lets me treat a single object and a group of objects in the same way, through one interface.
>
> The best example is a file system. A folder contains files and other folders. Without Composite, the client keeps checking whether each item is a file or a folder.
>
> With Composite, both have a `get_size()` method, and a folder simply asks its children. I would use it for any tree, such as menus, org charts or UI components. If the data is flat, I don't need it.

## 🔴 "What goes wrong without it?"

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

> The client checks the type every time. I need the same check again for print, delete and search. If I add a new type, such as a shortcut, I must change all these functions.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> `FileSystemItem` is the common interface. `File` is the leaf, and it returns its own size. `Folder` is the composite. It holds a list of children and adds up their sizes. A child can also be a folder, so the call goes down the tree by recursion.

## ✏️ "Draw it"

```
root.get_size() = 100
 ├── File 50
 └── pictures.get_size() = 50
      ├── File 30
      └── File 20
```

## 🏢 "Give me a real project example"

> An org chart. A developer has a salary, and a manager has a salary and a team. I want the total cost for one person or for a whole department, with the same call.

```python
from abc import ABC, abstractmethod

class Employee(ABC):
    @abstractmethod
    def total_salary(self): ...

    @abstractmethod
    def show(self, level=0): ...

class Developer(Employee):                    # leaf
    def __init__(self, name, salary):
        self.name, self.salary = name, salary

    def total_salary(self): return self.salary
    def show(self, level=0): print("-" * level + self.name)

class Manager(Employee):                      # composite
    def __init__(self, name, salary, team):
        self.name, self.salary, self.team = name, salary, team

    def total_salary(self):
        return self.salary + sum(member.total_salary() for member in self.team)

    def show(self, level=0):
        print("-" * level + self.name)
        for member in self.team:
            member.show(level + 1)

lead = Manager("Lead", 80, [Developer("Dev1", 50), Developer("Dev2", 50)])
head = Manager("Head", 100, [lead])

print(head.total_salary())   # → 280
head.show()
# → Head
# → -Lead
# → --Dev1
# → --Dev2
```

## 🧩 "Transparent or safe Composite?"

| Style | Where is `add()`? | Trade-off |
|---|---|---|
| **Safe** | Only on the composite | No wrong calls, but the client must know it has a composite before adding |
| **Transparent** | On the common interface | All objects look the same, but `File.add()` must raise an error |

> I normally choose the safe style, because a method that always fails on a leaf breaks the Liskov Substitution Principle.

## ⚖️ "What are the pros and cons?"

> The advantages are simple client code, new types that are easy to add, and support for any depth. The disadvantages are that it is hard to limit what a group can contain, and a very deep tree can reach the recursion limit.

## ✅ "When would you use it, and when not?"

> I use it when the data is a tree and I want the same operation at every level. I avoid it for flat data, or when single items and groups need very different operations.

## ⚠️ Mistakes to avoid

- Using `isinstance` inside the composite. Just call the method on each child.
- Allowing a folder to contain itself, which causes infinite recursion.
- Forgetting that an empty folder must work. `sum()` of nothing is 0, so it does.

## ❓ Follow-up questions

**What are the main parts?**

> Component is the common interface, Leaf is a single object, and Composite is a group that holds children.

**Where should `add()` go?**

> I keep it only on the composite, because adding a child to a file makes no sense. Putting it on the common interface is more uniform but less safe.

**What is the difference between Composite and Decorator?**

> A composite holds many children. A decorator wraps one object to add behavior.

**What is the time complexity of `get_size()`?**

> O(n), where n is the number of items in that folder's tree, because it visits each one once.

**Can you give a real example?**

> The HTML DOM, nested menus, and an org chart where a manager has employees and other managers.

**How do you prevent cycles?**

> In `add()`, I check that the new child is not the folder itself or one of its ancestors. A parent reference makes this check easy.

**How would you make `get_size()` faster?**

> I cache the size in each folder. When something changes, I clear the cache for that folder and all its parents.

**What if the tree is very deep?**

> Recursion can reach Python's limit, which is 1000 by default. I would use a loop with my own stack.

**How do you add a new operation?**

> I add the method to the interface, the leaf and the composite. If I add operations often, I use the Visitor pattern.

**How would you delete a folder?**

> I call `delete()` on each child first, and then remove the folder itself.

**Design a file system. Which patterns do you use?**

> Composite for files and folders, Iterator to walk through them, and Visitor if there are many operations, such as search, size and export.
