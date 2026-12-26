# Iterator Pattern 🔁

## 🗣️ "Explain this pattern"

> Iterator is a behavioral pattern. It lets me go through a collection one item at a time, without knowing how the collection stores its data.
>
> For example, if the client loops over a library's internal list directly, that code breaks when I change the list to another structure.
>
> With Iterator, the collection returns an iterator object that knows how to move to the next item. Python has this built in through `__iter__` and `__next__`, so in practice I usually write a generator.

## 🔴 "What goes wrong without it?"

```python
class Library:
    def __init__(self):
        self._books = ["Dune", "1984"]

library = Library()
for i in range(len(library._books)):          # 😬 breaks if _books stops being a list
    print(library._books[i])
```

> The client uses `_books` directly and assumes it is a list. If I change it to a set or a tree, every loop breaks. The client also has to manage the index.

## 💻 "Write the code"

```python
class Library:                                # 1. collection
    def __init__(self):
        self._books = ["Dune", "1984"]

    def __iter__(self):
        return BookIterator(self._books)      # new iterator for each loop

class BookIterator:                           # 2. iterator: tracks the position
    def __init__(self, books):
        self._books = books
        self._index = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self._index == len(self._books):
            raise StopIteration               # 3. signals the end
        book = self._books[self._index]
        self._index += 1
        return book

for book in Library():
    print(book)
# → Dune
# → 1984
```

## 🗣️ "Explain your code"

> `Library` is the collection. Its `__iter__` returns a new `BookIterator`. The iterator keeps the current position. `__next__` returns the current book and moves forward, and at the end it raises `StopIteration`. The `for` loop calls these methods automatically.

## ✏️ "Draw it"

```
for book in library
        │ __iter__()
        ▼
   BookIterator ── __next__() ──► "Dune"
                ── __next__() ──► "1984"
                ── __next__() ──► StopIteration (loop ends)
```

## 🏢 "Give me a real project example"

> Walking through a binary search tree in sorted order. The client uses a normal `for` loop and doesn't know there is a tree inside. This is also a common coding question.

```python
class Node:
    def __init__(self, value, left=None, right=None):
        self.value, self.left, self.right = value, left, right

class InOrderIterator:
    def __init__(self, root):
        self._stack = []
        self._push_left(root)

    def _push_left(self, node):               # go down to the smallest value
        while node:
            self._stack.append(node)
            node = node.left

    def __iter__(self):
        return self

    def __next__(self):
        if not self._stack:
            raise StopIteration
        node = self._stack.pop()
        self._push_left(node.right)
        return node.value

root = Node(5, Node(3, Node(1)), Node(8))
print(list(InOrderIterator(root)))   # → [1, 3, 5, 8]
```

> It uses O(h) memory, where h is the height of the tree. Each `next` takes O(1) time on average.

## 🧩 "Show me lazy loading with a generator"

> A paginated API. The generator requests the next page only when the client needs it. The client sees one simple list of users.

```python
PAGES = {1: ["asha", "ben"], 2: ["chen"], 3: []}

def fetch_page(number):
    print(f"Fetching page {number}")
    return PAGES[number]

def all_users():
    page = 1
    while True:
        users = fetch_page(page)
        if not users:
            return
        yield from users
        page += 1

users = all_users()
print(next(users))
# → Fetching page 1
# → asha
print(next(users))
# → ben
```

## ⚖️ "What are the pros and cons?"

> The advantages are that the structure stays hidden, one loop style works for every collection, and items can be loaded lazily. The disadvantages are an extra class for simple collections, and possible problems if the collection changes during the loop.

## ✅ "When would you use it, and when not?"

> I use it for custom collections, trees, large files, paginated APIs, or several ways to traverse. I avoid writing my own when a list or dictionary already works.

## ⚠️ Mistakes to avoid

- Returning `self` from the collection's `__iter__`. Then two loops share one position.
- Forgetting `StopIteration`, which gives an infinite loop or an index error.
- Using a generator twice. It is empty after the first loop.
- Changing a collection while looping over it.

## ❓ Follow-up questions

**What is the difference between an iterable and an iterator?**

> An iterable is something I can loop over, like a list. An iterator does the looping: it remembers the position and runs out at the end.

**Why is the iterator a separate class?**

> So that each loop has its own position. Two loops can go over the same collection at the same time.

**What is the benefit for large data?**

> Items can be produced one at a time, so I don't need to load everything into memory. Reading a file line by line works like this.

**What is the difference between Iterator and Visitor?**

> Iterator is about how to reach each item. Visitor is about what to do with it.

**What does a `for` loop do internally?**

> It calls `iter()` on the object to get an iterator. Then it calls `next()` again and again until it gets `StopIteration`.

**What is the difference between `yield` and `return`?**

> `return` ends the function. `yield` gives one value and pauses the function, which continues from the same place on the next call.

**What happens if the collection changes during a loop?**

> A Python dictionary raises an error if its size changes. A list raises no error but may skip items. I loop over a copy to be safe.

**What is the difference between internal and external iterators?**

> With an external iterator, the client asks for the next item. With an internal one, I give a function to the collection and it runs the loop, like `forEach`.

**How do you support several traversal orders?**

> I create one iterator for each order, such as `in_order()` and `level_order()`. The collection's `__iter__` returns the default one.

**How does a database cursor use this?**

> The cursor fetches rows in small groups as I loop, so a million rows don't have to fit in memory.

**Which LLD problems use it?**

> A playlist, a file system walk, a BST iterator, a nested list iterator, and paginated results.
