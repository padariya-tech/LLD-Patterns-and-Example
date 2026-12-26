# Facade Pattern 🏛️

> **Say it in one line:** Give a complex subsystem **one simple entry point**.

- **Category:** Structural
- **Picture it:** A car's start button. One press, and many hidden steps happen in order.
- **Spot it when you hear:** "too many classes to call", "always the same sequence", "simplify".

---

## 🔴 Problem

Every client must know all the classes and the right order.

```python
class Projector:
    def on(self): print("Projector on")

class Speakers:
    def set_volume(self, level): print(f"Volume {level}")

class Player:
    def play(self, movie): print(f"Playing {movie}")

# 😬 every caller repeats these steps, in this order
Projector().on()
Speakers().set_volume(7)
Player().play("Dune")
```

## 🟢 Fix

One class runs the steps for you.

```python
class Projector:                              # 1. subsystem: unchanged
    def on(self): print("Projector on")

class Speakers:
    def set_volume(self, level): print(f"Volume {level}")

class Player:
    def play(self, movie): print(f"Playing {movie}")

class HomeTheater:                            # 2. the facade
    def __init__(self):
        self.projector = Projector()
        self.speakers = Speakers()
        self.player = Player()

    def watch(self, movie):                   # 3. one simple method
        self.projector.on()
        self.speakers.set_volume(7)
        self.player.play(movie)

HomeTheater().watch("Dune")
# → Projector on
# → Volume 7
# → Playing Dune
```

## 🗺️ Diagram

```
Client ── watch("Dune") ──► HomeTheater
                                │
                    ┌───────────┼───────────┐
                    ▼           ▼           ▼
                Projector    Speakers     Player
```

## ✍️ Write it from memory

1. Leave the subsystem classes as they are
2. Facade holds them
3. One method calls them in the right order

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Adapter** | Makes *one* class fit an expected interface. Facade simplifies *many*. |
| **Mediator** | Objects talk to each other *through* it, both ways. Facade calls go one way. |
| **Proxy** | Same interface as one object. Facade offers a new, simpler one. |

## 🎤 Interview notes

- **It doesn't lock anything:** advanced callers can still use the subsystem classes directly.
- **Principle:** loose coupling. The client depends on one class instead of many.
- **Risk:** it can grow into a "God object". Split it if it does too much.
- **Real examples:** `requests.get(url)`, an `OrderService.place_order()` that calls stock, payment, and shipping.

## ✅ Use / ❌ Skip

- ✅ A common task needs many classes in a set order.
- ✅ You want to change the internals without breaking clients.
- ❌ The subsystem is already simple.
