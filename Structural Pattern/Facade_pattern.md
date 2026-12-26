# Facade Pattern 🏛️

## 🗣️ "Explain this pattern"

> Facade is a structural pattern. It gives one simple interface to a complex group of classes.
>
> For example, to watch a movie I must turn on the projector, set the volume and start the player. Without a facade, every client has to know all these classes and the right order.
>
> So I create a `HomeTheater` class with one `watch()` method that does everything. A real example is an order service that calls inventory, payment and shipping. The risk is that a facade can become too big.

## 🔴 "What goes wrong without it?"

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

> The client must know three classes and the correct order. Every place that starts a movie repeats these steps. If I add a new step, such as dimming the lights, I must change all of them.

## 💻 "Write the code"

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

## 🗣️ "Explain your code"

> `Projector`, `Speakers` and `Player` are the subsystem, and I don't change them. `HomeTheater` is the facade. It holds all three, and `watch()` calls them in the correct order. The client makes only one call.

## ✏️ "Draw it"

```
Client ── watch("Dune") ──► HomeTheater
                                │
                    ┌───────────┼───────────┐
                    ▼           ▼           ▼
                Projector    Speakers     Player
```

## 🏢 "Give me a real project example"

> Placing an order. The controller makes one call, and the facade checks stock, takes payment and arranges shipping. It also handles a failure: if the payment fails, it releases the stock.

```python
class Inventory:
    def reserve(self, item): print(f"Reserved {item}")
    def release(self, item): print(f"Released {item}")

class Payment:
    def charge(self, amount): return amount <= 100   # pretend the limit is 100

class Shipping:
    def ship(self, item): print(f"Shipped {item}")

class OrderFacade:
    def __init__(self, inventory, payment, shipping):
        self.inventory = inventory
        self.payment = payment
        self.shipping = shipping

    def place_order(self, item, amount):
        self.inventory.reserve(item)
        if not self.payment.charge(amount):
            self.inventory.release(item)      # undo the first step
            return "Payment failed"
        self.shipping.ship(item)
        return "Order placed"

shop = OrderFacade(Inventory(), Payment(), Shipping())
print(shop.place_order("book", 50))
# → Reserved book
# → Shipped book
# → Order placed
print(shop.place_order("laptop", 900))
# → Reserved laptop
# → Released laptop
# → Payment failed
```

> I pass the subsystem objects into the constructor, so I can replace them with fakes in a test.

## 🧩 "How is it used in larger systems?"

> An API Gateway in microservices uses the same idea. The mobile app makes one call, and the gateway calls several services behind it. A service layer in a web application is also often a facade.

## ⚖️ "What are the pros and cons?"

> The advantages are simple client code, loose coupling, and one place to change the sequence. The disadvantages are that it can grow too large, and it may not offer the options that advanced clients need.

## ✅ "When would you use it, and when not?"

> I use it when a common task needs many classes, when I want a clean entry point to a module, or to hide a messy library. I avoid it when the subsystem is already simple.

## ⚠️ Mistakes to avoid

- One facade for the whole application. Create one for each area.
- Putting business rules in it. It should coordinate, and the subsystem should do the work.
- Subsystem classes that call the facade. The dependency should go one way only.
- Ignoring failures in the middle of the sequence.

## ❓ Follow-up questions

**Can the client still use the subsystem directly?**

> Yes. A facade does not block access. It is just an easier option for common tasks.

**What is the difference between Facade and Adapter?**

> Facade simplifies many classes. Adapter makes one class match an expected interface.

**What is the difference between Facade and Mediator?**

> With Facade, calls go one way, from the client to the subsystem. With Mediator, objects communicate with each other through it.

**Which principle does it follow?**

> Loose coupling. The client depends on one class instead of many, so I can change the internals safely.

**Can a system have more than one facade?**

> Yes. I can have one for orders, one for users and so on. This keeps each one small.

**Should a facade be a singleton?**

> It can be, because one object is often enough. But I prefer to create it once and inject it, which is easier to test.

**What is the difference between Facade and Proxy?**

> Proxy has the same interface as one object and controls access to it. Facade has a new, simpler interface over many objects.

**What is the Law of Demeter, and how is it related?**

> It says an object should talk only to its close friends, not to the parts inside them. A facade helps, because the client talks to only one object.

**How do you handle a failure in the middle?**

> I undo the completed steps, as I do with the stock. Inside one database I use a transaction. Across services, I use the Saga pattern, where every step has a compensating action.

**What is the difference between Facade and a simple helper function?**

> For one short sequence, a function is enough. A facade class is better when it holds several dependencies and offers a few related operations.
