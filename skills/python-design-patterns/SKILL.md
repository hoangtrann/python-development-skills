---
name: python-design-patterns
description: >
  Python design patterns guide based on Brandon Rhodes' python-patterns.guide.
  Covers Gang of Four creational, structural, and behavioral patterns adapted
  for Python, plus Python-specific patterns (Global Object, Prebound Method,
  Sentinel Object). Provides Pythonic alternatives to classic patterns —
  when to use them, when to skip them, and what to use instead. Use this skill
  whenever designing module architecture, choosing between inheritance and
  composition, deciding on object creation strategies, implementing iterators,
  wrapping objects, or evaluating whether a GoF pattern is appropriate in Python.
  Also use when the user asks about Singletons, Factories, Decorators (the
  pattern, not @decorator syntax), Flyweights, Composites, Builders, or
  Prototypes in Python. For line-level code style (naming, docstrings,
  operators, error handling), see the python-style-guide skill instead.
---

# Python Design Patterns

A practical guide to design patterns in Python, distilled from Brandon Rhodes'
[python-patterns.guide](https://python-patterns.guide/).

**Core thesis:** Many GoF patterns are workarounds for limitations in
statically typed languages. Python's first-class functions, optional arguments,
duck typing, and modules-as-namespaces eliminate or dramatically simplify most
of them.

---

## Quick Decision Table

Use this table to decide whether a pattern is worth implementing in Python.

| Pattern | Use in Python? | Pythonic Alternative |
|---|---|---|
| **Composition Over Inheritance** | ✅ Core principle | Adapter, Bridge, Decorator — combine at runtime |
| **Global Object** | ✅ Use it | Module-level constants and instances |
| **Prebound Method** | ✅ Use it | Bind `inst.method` to a module-level name |
| **Sentinel Object** | ✅ Use it | `_MISSING = object()`; detect with `is` |
| **Abstract Factory** | ❌ Rarely needed | Pass the class or callable directly |
| **Builder** | ⚠️ Sometimes | Keyword args; only use for multi-step construction |
| **Factory Method** | ❌ Awkward | Dependency Injection, class/instance attribute factory |
| **Prototype** | ❌ Unnecessary | `functools.partial`, lambda, `(cls, args)` tuple |
| **Singleton** | ❌ Avoid | Module-level global object |
| **Composite** | ✅ Valuable | Duck typing; shared interface without forced inheritance |
| **Decorator (Pattern)** | ✅ Useful | Dynamic wrapper via `__getattr__` preferred |
| **Flyweight** | ✅ Use it | Factory function + dict; `WeakValueDictionary` for large sets |
| **Iterator** | ✅ Built-in | `__iter__` + `__next__`; `for`, comprehensions |

---

## Core Principles

### 1. First-class functions eliminate most creational patterns

Python classes and functions can be passed as arguments, stored in data
structures, and called with `()`. This removes the need for Abstract Factory,
Prototype, and most Factory Method uses. Prefer passing callables directly:

```python
# Instead of a factory hierarchy, just pass the class:
def connect(socket_class=Socket):
    return socket_class(host, port)
```

### 2. Favor composition over inheritance

Subclass explosion happens when every combination of behaviors requires a new
subclass. Prefer composing behavior at runtime via Adapter, Bridge, or
Decorator patterns — or simply via callable attributes.

### 3. No import-time I/O, ever

Modules should be fast and side-effect-free at import time. Constants and pure
computations are fine. File reads, network calls, and database connections are
not — they break library consumers and make testing painful.

### 4. Prefer the Global Object Pattern over Singleton

A module-level instance is simpler, more readable, and doesn't prevent creating
additional instances for testing:

```python
# logger.py — this IS the Pythonic singleton
import logging
log = logging.getLogger(__name__)
```

### 5. Use sentinels when None is a valid value

```python
_MISSING = object()

def get(self, key, default=_MISSING):
    if default is _MISSING:
        raise KeyError(key)
    return default
```

### 6. Duck typing over forced inheritance

The Composite Pattern doesn't require a shared base class in Python. Objects
just need to implement the same interface — tests verify the contract:

```python
class Frame:
    def children(self): return self.child_widgets

class Label:
    def children(self): return []  # leaf — same interface, no base class
```

### 7. functools.partial is the Swiss-army knife

Replaces Prototype, simplifies Factory Method, and parametrizes any callable:

```python
from functools import partial
from decimal import Decimal, Context, ROUND_DOWN

parse = partial(Decimal, context=Context(2, ROUND_DOWN))
```

---

## Pattern Categories

### Python-Specific Patterns

These patterns are idiomatic to Python and should be used freely:

- **Global Object** — module-level constants, pre-computed values, singleton
  instances. Avoid mutable globals (coupling) and import-time I/O.
- **Prebound Method** — instantiate a class at module level, bind its methods
  to module names (e.g., `random.randint` is `Random().randint` prebound).
- **Sentinel Object** — `_MISSING = object()` for unambiguous "not provided"
  detection with `is`.

### Creational Patterns (mostly unnecessary)

- **Abstract Factory** — pass classes/callables directly instead.
- **Builder** — use keyword arguments. Only use Builder for genuinely complex,
  multi-step construction (e.g., `matplotlib.pyplot`).
- **Factory Method** — use Dependency Injection (pass the object in), or
  class/instance attribute factories (store the callable on the class/instance).
  Instance attribute > class attribute > subclass override.
- **Prototype** — use `partial`, `lambda`, or `(cls, args)` tuples.
- **Singleton** — use the Global Object Pattern. Only use `__new__` when you
  must preserve existing `ClassName()` call syntax during a migration.

### Structural Patterns (often useful)

- **Composite** — give containers and contents a shared interface to eliminate
  `isinstance` checks. Break symmetry only where operations return
  fundamentally different types.
- **Decorator (Pattern)** — wrap objects you can't subclass. Three
  implementations: static (verbose), tactical (narrow), dynamic (`__getattr__`,
  preferred). Caveat: introspection (`dir()`, `__dict__`) reveals the wrapper.
- **Flyweight** — share immutable, context-free, value-compared objects.
  Python uses this natively for `True`/`False`, small integers, interned
  strings. Implement with a factory function + dict.

### Behavioral Patterns (built into the language)

- **Iterator** — `__iter__()` returns an iterator; `__next__()` yields items;
  `StopIteration` signals completion. Iterators return themselves from
  `__iter__()`. Use `iter()` and `next()` builtins, not dunder methods directly.

---

## Detailed Examples

For full code examples, implementation comparisons, and edge cases for each
pattern, read [`references/patterns_detail.md`](references/patterns_detail.md).

That file covers:
- Composition Over Inheritance with Adapter/Bridge/Decorator solutions
- All creational pattern implementations with Pythonic alternatives
- Static vs. tactical vs. dynamic Decorator wrappers
- Custom Flyweight factories and `__new__` implementations
- Custom iterable + iterator implementation
- File objects as self-iterators for multi-phase parsing
