# Mediator Pattern 🎛️

## 🗣️ "Explain this pattern"

> Mediator is a behavioral pattern. Objects don't talk to each other directly. They talk to one central object, and it coordinates them.
>
> For example, in a group chat without a mediator, every user needs a reference to every other user. Ten users can need 90 references.
>
> With a chat room as the mediator, each user knows only the room, and the room delivers the messages. Air traffic control is the classic example. The main risk is that the mediator becomes too big, a God object.

## 🔴 "What goes wrong without it?"

```python
class User:
    def __init__(self, name):
        self.name = name
        self.friends = []                     # 😬 everyone must know everyone

    def send(self, text):
        for friend in self.friends:
            print(f"{friend.name} got '{text}' from {self.name}")

# 10 users → up to 90 references to maintain
```

> Every user keeps a list of all other users. When someone joins or leaves, I must update every list. Rules such as mute or block would be repeated in each user.

## 💻 "Write the code"

```python
class ChatRoom:                               # 1. mediator: knows everyone
    def __init__(self):
        self.users = []

    def join(self, user):
        self.users.append(user)
        user.room = self

    def broadcast(self, sender, text):        # 2. all coordination lives here
        for user in self.users:
            if user is not sender:
                user.receive(sender.name, text)

class User:                                   # 3. colleague: knows only the room
    def __init__(self, name):
        self.name = name
        self.room = None

    def send(self, text):
        self.room.broadcast(self, text)

    def receive(self, sender, text):
        print(f"{self.name} got '{text}' from {sender}")

room = ChatRoom()
asha, ben, chen = User("Asha"), User("Ben"), User("Chen")
for user in (asha, ben, chen):
    room.join(user)

asha.send("Hi")
# → Ben got 'Hi' from Asha
# → Chen got 'Hi' from Asha
```

## 🗣️ "Explain your code"

> `ChatRoom` is the mediator, and it holds all the users. `User` holds only a reference to the room. When a user sends a message, it calls the room's `broadcast()`, and the room gives the message to everyone except the sender. If I want to add a mute rule, I change only `ChatRoom`.

## ✏️ "Draw it"

```
Before: many-to-many          After: everyone → mediator

  Asha ◄──► Ben                 Asha      Ben
    ▲  ╲  ╱  ▲                      ╲    ╱
    │   ╳    │                     ChatRoom
    ▼  ╱  ╲  ▼                      ╱    ╲
  Chen ◄──► Dia                 Chen      Dia
```

## 🏢 "Give me a real project example"

> A ride booking app. Riders and drivers don't know each other. The dispatcher receives a request, finds a free driver, and tells both sides.

```python
class Dispatcher:                             # mediator
    def __init__(self):
        self.drivers = []

    def register(self, driver):
        self.drivers.append(driver)
        driver.dispatcher = self

    def request_ride(self, rider):
        for driver in self.drivers:
            if driver.free:
                driver.assign(rider.name)
                rider.notify(f"{driver.name} is coming")
                return
        rider.notify("No driver available")

class Driver:                                 # colleague
    def __init__(self, name):
        self.name, self.free, self.dispatcher = name, True, None

    def assign(self, rider_name):
        self.free = False
        print(f"{self.name} picks up {rider_name}")

class Rider:                                  # colleague
    def __init__(self, name, dispatcher):
        self.name, self.dispatcher = name, dispatcher

    def book(self): self.dispatcher.request_ride(self)
    def notify(self, text): print(f"{self.name}: {text}")

dispatcher = Dispatcher()
dispatcher.register(Driver("Ravi"))
Rider("Asha", dispatcher).book()
# → Ravi picks up Asha
# → Asha: Ravi is coming
Rider("Ben", dispatcher).book()
# → Ben: No driver available
```

> If I want to choose the nearest driver, I change only the dispatcher. I would add that as a Strategy.

## 🧩 "Show me the UI form example"

> The checkbox doesn't know the button. It only tells the form that something changed, and the form decides what to do.

```python
class Form:                                   # mediator
    def __init__(self):
        self.terms = Checkbox(self)
        self.submit_enabled = False

    def changed(self, sender):
        if sender is self.terms:
            self.submit_enabled = self.terms.checked

class Checkbox:
    def __init__(self, form):
        self.form, self.checked = form, False

    def click(self):
        self.checked = not self.checked
        self.form.changed(self)

form = Form()
form.terms.click()
print(form.submit_enabled)   # → True
```

## ⚖️ "What are the pros and cons?"

> The advantages are fewer connections, reusable objects, and all interaction rules in one place. The disadvantages are that the mediator can become very large, and it is a single point of failure.

## ✅ "When would you use it, and when not?"

> I use it when many objects affect each other, such as chat, UI forms, auctions or dispatching. I avoid it when only two or three objects communicate in a simple way.

## ⚠️ Mistakes to avoid

- Objects that still keep direct references to each other.
- Moving all the business logic into the mediator. It should only coordinate.
- One mediator for the whole application.
- Loops, where A's change triggers B and B's change triggers A again.

## ❓ Follow-up questions

**What is the difference between Mediator and Observer?**

> Observer is one object notifying many. Mediator coordinates many objects with each other, and it contains the interaction rules.

**What is the difference between Mediator and Facade?**

> A facade simplifies a subsystem for an outside client, and the subsystem doesn't know about it. With Mediator, the objects know the mediator and communicate through it.

**How do you stop it from becoming a God object?**

> I split it by feature, and I keep only coordination logic inside it. Business logic stays in the objects.

**What is the main benefit?**

> Loose coupling. The objects don't depend on each other, so I can reuse and test them separately.

**Can you give a real example?**

> Chat servers, air traffic control, and a form where ticking a checkbox enables a button.

**How many connections does it save?**

> Without it, n objects can have up to n times n minus 1 references. With a mediator, each object has only one, so it grows linearly.

**Can Mediator and Observer work together?**

> Yes. The objects can publish events, and the mediator subscribes to them and coordinates the response.

**Is a message broker like Kafka a mediator?**

> It is similar, because the services don't know each other. But a broker mainly delivers messages. A classic mediator also contains the coordination rules.

**What is the difference between Mediator and Chain of Responsibility?**

> In a chain, a request moves in one line until someone handles it. A mediator is in the center and decides who should react.

**How do you scale a chat room to many servers?**

> Users are connected to different servers, so the servers share messages through Pub-Sub, such as Redis. Each server then sends them to its own users.

**How do you test it?**

> I test the mediator with fake colleagues and check who gets called. I test each colleague with a fake mediator.

**Which LLD problems use it?**

> Chat application, air traffic control, ride dispatching, online auction, and UI dialogs.
