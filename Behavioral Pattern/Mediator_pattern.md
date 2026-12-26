# Mediator Pattern 🎛️

> **Say it in one line:** Objects don't talk to each other directly. They talk to **one central object** that coordinates them.

- **Category:** Behavioral
- **Picture it:** An air traffic control tower. Planes talk to the tower, not to each other.
- **Spot it when you hear:** "everyone talks to everyone", "chat room", "form fields that affect each other".

---

## 🔴 Problem

Each user must hold a reference to every other user.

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

## 🟢 Fix

Users know only the chat room, and the chat room knows the users.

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

**Adding a mute rule:** change only `ChatRoom`. `User` stays the same.

## 🗺️ Diagram

```
Before: many-to-many          After: everyone → mediator

  Asha ◄──► Ben                 Asha      Ben
    ▲  ╲  ╱  ▲                      ╲    ╱
    │   ╳    │                     ChatRoom
    ▼  ╱  ╲  ▼                      ╱    ╲
  Chen ◄──► Dia                 Chen      Dia
```

## ✍️ Write it from memory

1. Mediator holds all the objects
2. Each object holds only the mediator
3. An object tells the mediator, and the mediator decides who reacts

---

## ⚖️ Don't confuse with

| Pattern | Difference |
|---|---|
| **Observer** | One subject broadcasts to its subscribers. A mediator *coordinates* many objects and contains the rules. |
| **Facade** | Calls go one way, and the subsystem doesn't know the facade. Colleagues *do* know the mediator. |

## 🎤 Interview notes

- **Roles:** Mediator (`ChatRoom`), Colleagues (`User`).
- **Main risk:** the mediator becomes a "God object". Split it by feature.
- **Benefit:** the objects are reusable because they don't depend on each other.
- **Real examples:** chat servers, air traffic control, dialog boxes where a checkbox enables a button.

## ✅ Use / ❌ Skip

- ✅ Many objects interact and the links are tangled.
- ✅ Interaction rules are scattered and you want them in one place.
- ❌ Only two or three objects interact simply.
