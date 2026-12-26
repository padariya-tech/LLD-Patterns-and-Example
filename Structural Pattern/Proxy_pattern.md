# Proxy Pattern 🛡️

## 🗣️ "Explain this pattern"

> Proxy is a structural pattern. It is a stand-in with the same interface as the real object, and it controls access to that object.
>
> For example, a gallery has many large images. Loading all of them at the start is slow, and the user may open only one.
>
> So I give the gallery proxies, and each proxy loads the real image only when it is displayed. Proxies are also used for permission checks, caching and remote calls. The downside is an extra layer.

## 🔴 "What goes wrong without it?"

```python
class RealImage:
    def __init__(self, name):
        self.name = name
        print(f"Loading {name} (slow)")

    def display(self):
        print(f"Showing {self.name}")

gallery = [RealImage("a.png"), RealImage("b.png")]   # 😬 both load immediately
gallery[0].display()                                 # but only one is viewed
```

> Both images load as soon as the gallery is created, but the user views only one. With 500 photos, the page is slow and uses a lot of memory for nothing.

## 💻 "Write the code"

```python
from abc import ABC, abstractmethod

class Image(ABC):                             # 1. shared interface
    @abstractmethod
    def display(self): ...

class RealImage(Image):                       # 2. the expensive object
    def __init__(self, name):
        self.name = name
        print(f"Loading {name} (slow)")

    def display(self):
        print(f"Showing {self.name}")

class ImageProxy(Image):                      # 3. the stand-in
    def __init__(self, name):
        self.name = name
        self._real = None

    def display(self):
        if self._real is None:                # 4. load on first use
            self._real = RealImage(self.name)
        self._real.display()

gallery = [ImageProxy("a.png"), ImageProxy("b.png")]   # nothing loads yet
gallery[0].display()
# → Loading a.png (slow)
# → Showing a.png
gallery[0].display()
# → Showing a.png
```

## 🗣️ "Explain your code"

> `Image` is the common interface. `RealImage` is expensive because it loads when it is created. `ImageProxy` stores only the name. On the first `display()`, it creates the real image and then forwards the call. The second time, it reuses the same image, so there is no loading.

## ✏️ "Draw it"

```
Client ── display() ──► ImageProxy ── only when needed ──► RealImage
                        (same interface)
```

## 🏢 "Give me a real project example"

> A caching proxy for a slow weather API. The first call goes to the real service, and later calls for the same city come from the cache. The client doesn't know the difference.

```python
from abc import ABC, abstractmethod

class WeatherService(ABC):
    @abstractmethod
    def get(self, city): ...

class RealWeather(WeatherService):
    def get(self, city):
        print(f"Calling API for {city}")
        return 30

class CachedWeather(WeatherService):          # proxy
    def __init__(self, service: WeatherService):
        self._service = service
        self._cache = {}

    def get(self, city):
        if city not in self._cache:
            self._cache[city] = self._service.get(city)
        return self._cache[city]

weather = CachedWeather(RealWeather())
print(weather.get("Pune"))
# → Calling API for Pune
# → 30
print(weather.get("Pune"))
# → 30
```

## 🧩 "Show me a protection proxy"

> It checks permission before it forwards the call. The real class has no security code.

```python
class Document:
    def delete(self): print("Deleted")

class DocumentProxy:
    def __init__(self, document, role):
        self._document = document
        self._role = role

    def delete(self):
        if self._role != "admin":
            raise PermissionError("Only an admin can delete")
        self._document.delete()

DocumentProxy(Document(), "admin").delete()   # → Deleted

try:
    DocumentProxy(Document(), "guest").delete()
except PermissionError as error:
    print(error)   # → Only an admin can delete
```

| Type | What it controls |
|---|---|
| Virtual | *When* the object is created |
| Protection | *Who* can use it |
| Caching | *How often* the real call happens |
| Remote | *Where* the object lives |
| Logging | *What* is recorded about the call |

## ⚖️ "What are the pros and cons?"

> The advantages are that I add control without changing the real class or the client, and I can delay expensive work. The disadvantages are an extra layer, a slow first call with lazy loading, and possibly old data with a cache.

## ✅ "When would you use it, and when not?"

> I use it for lazy loading, permissions, caching, logging or remote calls. I avoid it when I don't need any control, because then it is only an extra class.

## ⚠️ Mistakes to avoid

- Creating the real object in the proxy's constructor when the goal is lazy loading.
- Giving the proxy a different interface. Then it is not a drop-in replacement.
- Caching without any expiry, so users see old data.
- Hiding a network call so well that callers use it in a loop.

## ❓ Follow-up questions

**What is the difference between Proxy and Decorator?**

> Proxy controls whether and when the real object is used. Decorator adds features to it. The structure is similar, but the intent is different.

**What is the difference between Proxy and Adapter?**

> Proxy keeps the same interface. Adapter changes it.

**Can you give a real example?**

> Lazy-loaded relationships in an ORM, gRPC client stubs, and Spring's `@Transactional`.

**How do you handle old data in a caching proxy?**

> I store the time with each value and refresh it after a limit, called a TTL. I also clear the entry when the data is updated.

**Is a lazy proxy thread-safe?**

> No. Two threads can both see `None` and load twice. I add a lock, the same as in a lazy singleton.

**How do you write a generic proxy in Python?**

> I use `__getattr__`, which is called when an attribute is not found. It can forward any call to the real object, so I don't write each method by hand.

**What is a dynamic proxy in Java?**

> It is a proxy class created at runtime. Spring uses it for `@Transactional`: the proxy starts a transaction, calls the method, and then commits or rolls back.

**Is a proxy server the same idea?**

> Yes. A reverse proxy such as Nginx stands in front of the real servers. It can add caching, security and load balancing.

**What is the difference between Proxy and Facade?**

> Proxy stands in for one object with the same interface. Facade gives a new, simpler interface over many objects.

**Can you combine several proxies?**

> Yes, because they share the interface. For example, a permission proxy can wrap a caching proxy. I check permission first, so nobody gets cached data without access.
