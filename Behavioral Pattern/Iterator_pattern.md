# Iterator Pattern 🔁

> **Say it in one line:** Go through a collection **one item at a time** without knowing how it stores its items.

- **Category:** Behavioral
- **Picture it:** The "next" button on a playlist. You don't know how the songs are stored.
- **Spot it when you hear:** "loop over", "traverse", "hide the internal structure".

---

## 🔴 Problem

The client depends on the collection's internals.

```python
class Library:
    def __init__(self):
        self._books = ["Dune", "1984"]

library = Library()
for i in range(len(library._books)):          # 😬 breaks if _books stops being a list
    print(library._books[i])
```

## 🟢 Fix

The collection hands out an iterator that knows how to move.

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

### 🐍 The short way in Python

A generator writes the iterator class for you.

```python
class Library:
    def __init__(self):
        self._books = ["Dune", "1984"]

    def __iter__(self):
        yield from self._books

print(list(Library()))   # → ['Dune', '1984']
```

## 🗺️ Diagram

```
for book in library
        │ __iter__()
        ▼
   BookIterator ── __next__() ──► "Dune"
                ── __next__() ──► "1984"
                ── __next__() ──► StopIteration (loop ends)
```

## ✍️ Write it from memory

1. Collection: `__iter__` returns a new iterator
2. Iterator: `__next__` returns an item and moves forward
3. At the end, `raise StopIteration`

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Visitor** | *What to do* at each item. Iterator is *how to reach* each item. |
| **Composite** | The tree itself. An iterator can walk it. |

## 🎤 Interview notes

- **Iterable vs iterator:** an iterable (a list) can be looped over many times. An iterator remembers its position and runs out.
- **Why a separate object?** Two loops over the same collection each get their own position.
- **Lazy:** items can be produced on demand, so huge data doesn't need to fit in memory.
- **Principle:** Single Responsibility. The collection stores, the iterator traverses.
- **Real examples:** Python's `for`, reading a file line by line, database cursors, Java's `Iterator`.

## ✅ Use / ❌ Skip

- ✅ You have a custom collection and want to hide its structure.
- ✅ You want several ways to traverse, such as forward and reverse.
- ❌ A built-in list or dict already does the job.
