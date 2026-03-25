# Python Design Patterns — Detailed Examples

> Source: Brandon Rhodes' [python-patterns.guide](https://python-patterns.guide/)

## Table of Contents

1. [Composition Over Inheritance](#composition-over-inheritance)
2. [Global Object Pattern](#global-object-pattern)
3. [Prebound Method Pattern](#prebound-method-pattern)
4. [Sentinel Object Pattern](#sentinel-object-pattern)
5. [Abstract Factory](#abstract-factory)
6. [Builder Pattern](#builder-pattern)
7. [Factory Method](#factory-method)
8. [Prototype Pattern](#prototype-pattern)
9. [Singleton Pattern](#singleton-pattern)
10. [Composite Pattern](#composite-pattern)
11. [Decorator Pattern](#decorator-pattern)
12. [Flyweight Pattern](#flyweight-pattern)
13. [Iterator Pattern](#iterator-pattern)

---

## Composition Over Inheritance

**Problem — Subclass Explosion:** Every combination of behaviors requires a
new subclass. N axes of variation = exponentially many subclasses.

**Solution:** Compose behaviors at runtime instead of baking them into a class
hierarchy. The key patterns that enable this:

- **Adapter** — make an incompatible interface compatible by wrapping it
- **Bridge** — separate abstraction from implementation; combine at runtime
- **Decorator** — add behavior to an existing object without subclassing

**Dodges to avoid:**

- `if` statements that special-case behavior — couples all variants together
- Multiple inheritance / mixins — fragile MRO-dependent coupling
- Dynamic class building with `type()` — hard to reason about and debug

---

## Global Object Pattern

Use modules as namespaces for shared state and constants.

**Safe patterns:**

```python
# Constants — always fine
import math
pi = 3.141592653589793

# Import-time computation — fine when cheap and pure
import re
_PATTERN = re.compile(r'\d+')
```

**Risky patterns:**

```python
# Mutable globals — creates hidden coupling between callers
settings = {'debug': False}  # any module can mutate this

# Import-time I/O — NEVER do this
config = json.load(open('/etc/myapp.conf'))  # breaks tests, other environments
```

---

## Prebound Method Pattern

Offer module-level callables that share state via a pre-instantiated object.

```python
# random.py (simplified)
class Random:
    def seed(self, a=None): ...
    def randint(self, a, b): ...

_inst = Random()
seed = _inst.seed       # prebound — callers use random.seed()
randint = _inst.randint  # prebound — callers use random.randint(1, 6)
```

No magic `__getattr__` needed. Just explicit assignment. Used throughout the
stdlib: `random`, `calendar`.

---

## Sentinel Object Pattern

Use when `None` is a valid argument value and you need to distinguish "not
provided" from "provided as None".

```python
_MISSING = object()  # unique; will never equal anything else

def get(self, key, default=_MISSING):
    try:
        return self[key]
    except KeyError:
        if default is _MISSING:
            raise
        return default
```

Always detect with `is`, never `==`.

**Null Object alternative:** Return an object with safe no-op behavior instead
of `None`:

```python
class NullLogger:
    def log(self, msg): pass

logger = NullLogger()  # no need to check `if logger:` before calling
```

---

## Abstract Factory

**Verdict:** Rarely needed. Python classes are first-class objects.

```python
# GoF way: create a factory class hierarchy
# Python way: just pass the class itself
def render(widget_factory=Button):
    btn = widget_factory(label="OK")
```

Any callable works — class, function, lambda, `partial`.

---

## Builder Pattern

**Convenience Builder (legitimate):** Multi-step construction where the API
accumulates state.

```python
# matplotlib.pyplot is a convenience builder
import matplotlib.pyplot as plt
plt.figure()
plt.plot([1, 2, 3], [4, 5, 6])
plt.xlabel('X')
plt.title('My Chart')
plt.show()
```

**Degenerate Builder (unnecessary in Python):**

```python
# Java: new PersonBuilder().setName("Bob").setAge(30).build()
# Python: just use keyword arguments
person = Person(name="Bob", age=30)
```

---

## Factory Method

Three alternatives, from most to least Pythonic:

### Dependency Injection (best when objects are known upfront)

```python
import json
with open('data.json') as f:
    data = json.load(f)  # caller controls the file object
```

Benefits: decoupling, efficiency (reuse open files), flexibility (StringIO,
sockets, pipes).

### Instance Attribute Factory (most Pythonic for customization)

```python
class JSONDecoder:
    def __init__(self, parse_float=None):
        self.parse_float = parse_float or float

from decimal import Decimal
decoder = JSONDecoder(parse_float=Decimal)
```

Any callable works — class, function, `partial`:

```python
from functools import partial
from decimal import Decimal, Context, ROUND_DOWN
parse = partial(Decimal, context=Context(2, ROUND_DOWN))
decoder = JSONDecoder(parse_float=parse)
```

### Class Attribute Factory (for rare customization)

```python
class HTTPConnection:
    response_class = HTTPResponse  # override in subclass or instance

    def getresponse(self):
        return self.response_class(self.sock)

# Override via subclass
class SpecialConn(HTTPConnection):
    response_class = SpecialHTTPResponse

# Or override via instance attribute (works too!)
conn = HTTPConnection()
conn.response_class = SpecialHTTPResponse
```

**Rule of thumb:** Instance attribute > class attribute > subclass override.

---

## Prototype Pattern

**Verdict:** Unnecessary. Use `partial`, `lambda`, or tuples.

```python
from functools import partial

menu = {
    'whole note':   partial(Note, fraction=1),
    'half note':    partial(Note, fraction=2),
    'quarter note': partial(Note, fraction=4),
    'sharp':        Sharp,   # no args needed, class is already callable
    'flat':         Flat,
}

# Framework instantiates: obj = menu[choice]()
```

The GoF `clone()` approach is only needed in languages without first-class
functions:

```python
# GoF Prototype (for reference only)
class Note:
    def __init__(self, fraction):
        self.fraction = fraction
    def clone(self):
        return type(self)(self.fraction)
```

---

## Singleton Pattern

**Preferred: Global Object Pattern**

```python
# logger.py
import logging
log = logging.getLogger(__name__)  # one instance, used everywhere
```

**`__new__` implementation (when you must preserve call syntax):**

```python
class Logger:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            # initialization here, not in __init__
        return cls._instance
```

**Why to avoid the Singleton Pattern:**

- `Logger()` misleads readers — looks like it creates a new object
- Prevents creating separate instances for testing
- `__new__` is unfamiliar to many Python programmers
- Forces a design commitment the Global Object Pattern doesn't

---

## Composite Pattern

Give containers and their contents a shared interface to eliminate `isinstance`
checks in callers.

**Tkinter example** — every widget has `winfo_children()`, not just containers:

```python
def print_tree(widget, indent=0):
    print(f"{'':>{indent * 4}} * {widget!r}")
    for child in widget.winfo_children():  # no isinstance check needed
        print_tree(child, indent + 1)
```

**Implementation without inheritance (duck typing):**

```python
class Frame:
    def __init__(self, children):
        self.child_widgets = children
    def children(self):
        return self.child_widgets

class Label:
    def __init__(self, text):
        self.text = text
    def children(self):
        return []  # leaf node — same interface, no base class needed
```

**With inheritance (also fine):**

```python
class Widget:
    def children(self): return []

class Frame(Widget):
    def __init__(self, children):
        self.child_widgets = children
    def children(self):
        return self.child_widgets

class Label(Widget):
    def __init__(self, text):
        self.text = text
```

**Key insight:** Break symmetry only where operations return fundamentally
different types. If forcing symmetry requires callers to use `if`/`isinstance`
on the return value, the symmetry has gone too far.

---

## Decorator Pattern

> ⚠️ Not the same as Python's `@decorator` syntax.

Use when you need to adjust behavior of an object you can't subclass — only
wrap at runtime.

### Static Wrapper (verbose but complete)

Implement every method, property getter/setter/deleter:

```python
class WriteLoggingFile:
    def __init__(self, file, logger):
        self._file = file
        self._logger = logger

    def write(self, s):
        self._file.write(s)
        self._logger.debug('wrote %s bytes to %s', len(s), self._file)

    def read(self, *args): return self._file.read(*args)
    def close(self): return self._file.close()
    # ... ~90 more lines for a complete file wrapper
```

### Tactical Wrapper (pragmatic, narrow)

Only wrap what you actually need:

```python
class WriteLoggingFile:
    def __init__(self, file, logger):
        self._file = file
        self._logger = logger

    def write(self, s):
        self._file.write(s)
        self._logger.debug('wrote %s bytes', len(s))
```

Risk: code that calls unwrapped methods will fail.

### Dynamic Wrapper (preferred — via `__getattr__`)

```python
class WriteLoggingFile:
    def __init__(self, file, logger):
        self.__dict__['_file'] = file
        self.__dict__['_logger'] = logger

    def write(self, s):
        self._file.write(s)
        self._logger.debug('wrote %s bytes', len(s))

    def __iter__(self):
        return self.__dict__['_file'].__iter__()

    def __next__(self):
        return self.__dict__['_file'].__next__()

    def __getattr__(self, name):
        return getattr(self.__dict__['_file'], name)

    def __setattr__(self, name, value):
        if name in ('_file', '_logger'):
            self.__dict__[name] = value
        else:
            setattr(self.__dict__['_file'], name, value)

    def __delattr__(self, name):
        delattr(self.__dict__['_file'], name)
```

**Caveat:** Introspection (`dir()`, `__dict__`, `__class__`) will reveal the
wrapper. The Decorator Pattern supports programming but not metaprogramming.

---

## Flyweight Pattern

Share immutable, context-free objects compared by value (`==`), not identity
(`is`).

**Python builtins are Flyweights:**

```python
>>> bool(0) is False       # True — only two bool instances exist
>>> 1 + 4 is 2 + 3         # True — small integers (-5 to 256) are cached
>>> 100 + 400 is 200 + 300  # False — large integers are not
>>> str() is ''             # True — empty string is a flyweight
>>> tuple([]) is ()         # True — empty tuple is a flyweight
```

**Custom Flyweight via factory (recommended):**

```python
_strings = {}

def my_intern(string):
    return _strings.setdefault(string, string)
```

**Custom Flyweight via `__new__` (possible but discouraged):**

```python
class Grade:
    _instances = {}

    def __new__(cls, percent):
        letter = 'FDCBA'[(max(50, min(99, percent)) - 50) // 10]
        if letter not in cls._instances:
            self = object.__new__(cls)
            self.letter = letter
            cls._instances[letter] = self
        return cls._instances[letter]
```

Discouraged because `Grade(95)` looks like "new object" but returns a cached
one. A factory function is more honest.

For large flyweight populations, use `weakref.WeakValueDictionary` to allow
garbage collection.

---

## Iterator Pattern

Built into Python's syntax. The `for` loop, `iter()`, `next()`, and
comprehensions are all Iterator Pattern implementations.

### Under the hood of `for`

```python
# What `for item in container:` actually does:
it = iter(container)       # calls container.__iter__()
while True:
    try:
        item = next(it)    # calls it.__next__()
    except StopIteration:
        break
    # process item
```

### Implementing a custom iterable + iterator

```python
class OddNumbers:
    """An iterable container."""
    def __init__(self, maximum):
        self.maximum = maximum

    def __iter__(self):
        return OddIterator(self)


class OddIterator:
    """The iterator — holds traversal state."""
    def __init__(self, container):
        self.container = container
        self.n = -1

    def __next__(self):
        self.n += 2
        if self.n > self.container.maximum:
            raise StopIteration
        return self.n

    def __iter__(self):
        return self  # iterators return themselves
```

Works with the full ecosystem:

```python
for n in OddNumbers(7):
    print(n)                          # 1, 3, 5, 7

list(OddNumbers(5))                  # [1, 3, 5]
{n for n in OddNumbers(7) if n > 4}  # {5, 7}
```

### Self-iterating objects (state-preserving)

File objects return themselves from `iter()` — useful for multi-phase parsing:

```python
def parse_email(f):
    for line in f:           # phase 1: envelope
        envelope = line
        break
    headers = {}
    for line in f:           # phase 2: headers (picks up where phase 1 stopped)
        if line == '\n':
            break
        name, value = line.split(':', 1)
        headers[name.strip()] = value.strip()
    body = []
    for line in f:           # phase 3: body
        body.append(line)
    return envelope, headers, body
```

For lists (which restart on each `iter()` call), wrap in `iter()` first:

```python
lines = list(open('email.txt'))
it = iter(lines)  # now parse_email(it) works correctly
```
