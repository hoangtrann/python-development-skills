---
name: python-style-guide
description: >
  Python code style guide based on patterns from CPython's standard library.
  Covers module layout, naming, docstrings, imports, comments, error handling,
  class design, and common design patterns for writing clean, idiomatic Python.
  Use this skill whenever writing, reviewing, or refactoring Python code —
  including new modules, classes, functions, scripts, or library code. Also use
  when the user asks about Python conventions, best practices, code style, or
  how to structure a Python project. For architectural decisions and design
  patterns (Singleton, Factory, Decorator pattern, Composite, etc.), see the
  python-design-patterns skill instead.
---

# Python Style Guide

A practical style guide for writing clean, idiomatic Python, extracted from the
conventions used in CPython's standard library.

This guide uses **"prefer X because Y"** framing — these are strong
recommendations with reasoning, not inflexible mandates.

---

## Module Layout

Prefer this ordering at the top of every module, because it creates a
predictable structure that readers can navigate without scanning the whole file:

```python
'''One-line summary of what this module provides.

Optional longer description of the module's purpose, scope, and usage.
'''

# Standard library imports
import os
import sys

# Selective imports
from pathlib import Path
from operator import itemgetter

# Optional dependency with graceful fallback
try:
    import msgpack
except ImportError:
    msgpack = None  # fall back to json

# Lazy import placeholder (for expensive modules)
_heavy_module = None  # imported on first use
```

### Why each piece matters

- **Module docstring first** — it's the primary documentation artifact.
  Describe what the module does and when you'd use it.
- **`try/except ImportError`** — wrap optional dependencies so the module still
  works without them. Provide a fallback or set to `None` and check at usage.
- **Lazy imports** — for expensive modules that aren't always needed, assign
  `None` at module level and import inside the function that first uses it:

```python
def most_common(self, n=None):
    global heapq
    if heapq is None:
        import heapq
    return heapq.nlargest(n, self.items(), key=itemgetter(1))
```

This improves startup time because the import only happens when actually needed.

### `__all__` (for package `__init__.py` files)

`__all__` is primarily useful in `__init__.py` files to declare the public API
of a package. Regular modules generally don't need it — the naming conventions
(underscore prefix for private names) are sufficient.

When writing an `__init__.py`, prefer defining `__all__` right after the
docstring, sorted alphabetically. In this context, also prefer
underscore-aliasing imports that are implementation details
(`from foo import bar as _bar`) to keep them out of the package's public
namespace.

### Section separators

For large files (300+ lines) containing multiple substantial classes or
function groups, prefer visual separators because they make it easy to scan
and jump between sections:

```python
###############################################################################
### ClassName
###############################################################################

class ClassName:
    ...
```

For smaller modules this is unnecessary — the structure is already clear.

---

## Naming

| Entity | Convention | Example | Rationale |
|---|---|---|---|
| Public class | `CamelCase` | `OrderedDict` | PEP 8 standard |
| Public function | `snake_case` | `namedtuple` | PEP 8 standard |
| Internal helper class | `_LeadingUnderscore` | `_Link` | Signals "not part of the public API" |
| Internal method | `_leading_underscore` | `_keep_positive` | Same — private by convention |
| Name-mangled attribute | `__double_underscore` | `self.__root` | Use sparingly; only when subclass collision is a real concern |
| Constants | `UPPER_CASE` | `MAX_RETRIES` | PEP 8 standard |

### When to use name mangling (`__attr`)

Prefer name mangling only when a class is explicitly designed for subclassing
and an attribute collision would cause subtle bugs. The stdlib uses it in
`OrderedDict` (`self.__root`, `self.__map`) because those internal structures
must not be accidentally overwritten by subclass attributes. For most classes,
a single underscore (`_attr`) is sufficient.

---

## Docstrings

### One-line docstrings

Prefer single-quoted one-line docstrings for simple methods, because they're
compact and read cleanly:

```python
def clear(self):
    'Remove all items from the container.'

def copy(self):
    'Return a shallow copy.'
```

### Multi-line docstrings

Prefer triple-quoted multi-line docstrings with embedded examples for methods
that need explanation, because the examples serve as both documentation and
testable specifications:

```python
def most_common(self, n=None):
    '''List the n most common elements and their counts from the most
    common to the least.  If n is None, then list all element counts.

    >>> Counter('abracadabra').most_common(3)
    [('a', 5), ('b', 2), ('r', 2)]

    '''
```

### Class docstrings

Prefer an extensive class docstring with usage examples when the class is a
primary public API:

```python
class Counter(dict):
    '''Dict subclass for counting hashable items.

    >>> c = Counter('abcdeabcdabcaba')  # count elements from a string

    >>> c.most_common(3)                # three most common elements
    [('a', 5), ('b', 4), ('c', 3)]
    >>> sorted(c)                       # list all unique elements
    ['a', 'b', 'c', 'd', 'e']

    '''
```

Notice the blank `>>>` line separating logical groups of examples, and inline
comments aligned at column 40+ that explain the *intent* of each example.

### Dunder docstrings

Prefer giving dunder methods a brief docstring that describes their behavior
in plain terms:

```python
def __setitem__(self, key, value):
    'Set self[key] to value, creating a new entry if key is absent.'

def __iter__(self):
    'Iterate over keys in insertion order.'
```

---

## Comments

### Inline comments

Prefer inline comments that explain **why**, not **what**, because the code
already shows what it does:

```python
# Good — explains a non-obvious design choice
self.maps = list(maps) or [{}]          # always at least one map
return len(set().union(*self.maps))     # reuses stored hash values

# Bad — restates the code
self.count += 1  # increment count
```

Align inline comments at column 40+ with at least two spaces before the `#`.

### Block comments before complex logic

Prefer block comments that explain the algorithm or design decision before the
code block, because readers need context before they read implementation:

```python
# Setting a new item creates a new link at the end of the linked list,
# and the inherited dictionary is updated with the new key/value pair.
if key not in self:
    self.__map[key] = link = Link()
    ...
```

### Reference comments

When implementing a known algorithm or following a specification, prefer
including references:

```python
# References:
#   http://en.wikipedia.org/wiki/Multiset
#   Knuth, TAOCP Vol. II section 4.6.3
```

---

## Error Handling

### Pick the right exception type

```python
# TypeError — wrong type passed
if type(name) is not str:
    raise TypeError('Type names and field names must be strings')

# ValueError — right type, invalid value
if not name.isidentifier():
    raise ValueError(f'Type names and field names must be valid '
                     f'identifiers: {name!r}')

# KeyError — missing key
raise KeyError(f'Key not found in the first mapping: {key!r}')
```

### Error message formatting

Prefer f-strings with `!r` for user-supplied values, because `repr()` adds
quotes and escapes special characters, making the message unambiguous:

```python
raise ValueError(f'Encountered duplicate field name: {name!r}')
```

For long messages, prefer implicit string concatenation across lines:

```python
raise ValueError('Field names cannot start with an underscore: '
                 f'{name!r}')
```

### Blocking inherited methods

When inheriting a method that doesn't make sense for your class, prefer raising
`NotImplementedError` with a clear explanation and alternative:

```python
@classmethod
def fromkeys(cls, iterable, v=None):
    raise NotImplementedError(
        'Counter.fromkeys() is undefined.  Use Counter(iterable) instead.')
```

### Graceful handling of missing items

When it makes sense for the class's semantics, prefer silently handling missing
items instead of raising:

```python
def __missing__(self, key):
    'The count of elements not in the Counter is zero.'
    return 0

def __delitem__(self, elem):
    'Does not raise KeyError for missing values.'
    if elem in self:
        super().__delitem__(elem)
```

---

## Class Design

### Choosing how to inherit

| Situation | Approach | Example |
|---|---|---|
| Extending a built-in's behavior | Inherit the built-in directly | `class Counter(dict)` |
| New storage model with dict/list/set interface | Inherit from an ABC | `class ChainMap(MutableMapping)` |
| Making a built-in easier to subclass | Use a wrapper class with `.data` attribute | `class UserDict(MutableMapping)` — stores data in `self.data` |

### Use `__slots__` for internal data-only classes

Prefer `__slots__` on internal helper classes that exist only to hold a few
attributes, because it reduces memory usage and prevents accidental attribute
creation:

```python
class _Link(object):
    __slots__ = 'prev', 'next', 'key', '__weakref__'
```

### Sentinel objects

Prefer a private sentinel over `None` when `None` is a valid user value,
because it eliminates ambiguity in "was a value provided?" checks:

```python
_MISSING = object()

def pop(self, key, default=_MISSING):
    ...
    if default is _MISSING:
        raise KeyError(key)
    return default
```

The stdlib often makes this a class attribute (`__marker = object()`) to keep
it scoped to the class.

### Subclass-friendly construction

Prefer `self.__class__(...)` over hardcoding the class name, because it ensures
subclasses produce instances of the correct type:

```python
# Good
def copy(self):
    return self.__class__(self)

def __or__(self, other):
    new = self.__class__(self)
    new.update(other)
    return new

# Avoid
def copy(self):
    return MyClass(self)  # breaks subclasses
```

### Positional-only parameters

Prefer marking parameters as positional-only with `/` when the parameter name
is an implementation detail or could conflict with `**kwargs`:

```python
def __init__(self, other=(), /, **kwds):
    ...

def sort(self, /, *args, **kwds):
    ...
```

This prevents callers from depending on internal parameter names (which may
change) and avoids name collisions with keyword arguments.

---

## Operators

### Return `NotImplemented`, don't raise

Prefer returning `NotImplemented` (not raising `TypeError`) when an operator
receives an unsupported type, because it gives Python a chance to try the
reflected operation on the other operand:

```python
def __or__(self, other):
    if not isinstance(other, dict):
        return NotImplemented
    ...
```

### Implement the full operator family

When supporting a binary operator, prefer implementing all three forms:

```python
def __or__(self, other):    # self | other
    ...

def __ror__(self, other):   # other | self (when other doesn't handle it)
    ...

def __ior__(self, other):   # self |= other (in-place)
    self.update(other)
    return self             # in-place operators must return self
```

### Comparison operators

When comparisons are meaningful, prefer implementing the full set (`__eq__`,
`__ne__`, `__lt__`, `__le__`, `__gt__`, `__ge__`) rather than relying on
`@functools.total_ordering`, because explicit implementations are clearer and
avoid the performance overhead of the decorator.

---

## `__repr__`

Prefer a `__repr__` that:

1. Uses `self.__class__.__name__` (so subclasses display correctly)
2. Handles the empty case explicitly
3. Aims for `eval(repr(x)) == x` when feasible

```python
def __repr__(self):
    if not self:
        return f'{self.__class__.__name__}()'
    return f'{self.__class__.__name__}({dict(self)!r})'
```

When `__repr__` could encounter circular references (e.g., a container that can
hold itself), prefer using `@reprlib.recursive_repr()`:

```python
from reprlib import recursive_repr as _recursive_repr

@_recursive_repr()
def __repr__(self):
    return f'{self.__class__.__name__}({", ".join(map(repr, self.maps))})'
```

---

## Copying & Serialization

### `copy()`

Prefer providing a public `copy()` method that uses `self.__class__` and
produces the correct type for subclasses:

```python
def copy(self):
    'Return a shallow copy.'
    return self.__class__(self)
```

### `__copy__()` for the `copy` module

When your class has mutable internal state, prefer implementing `__copy__` so
`copy.copy()` works correctly:

```python
def __copy__(self):
    inst = self.__class__.__new__(self.__class__)
    inst.__dict__.update(self.__dict__)
    inst.__dict__["data"] = self.__dict__["data"].copy()
    return inst
```

### `__reduce__` for pickling

Prefer implementing `__reduce__` when your class holds state beyond what the
parent constructor can reconstruct:

```python
def __reduce__(self):
    return self.__class__, (dict(self),)
```

---

## Performance Considerations

These are micro-optimizations worth knowing about. Prefer them in hot paths,
but don't sacrifice readability for negligible gains in cold code.

### Cache attribute lookups in loops

```python
# Prefer in tight loops — avoids repeated attribute lookups per iteration
mapping_get = mapping.get
for elem in iterable:
    mapping[elem] = mapping_get(elem, 0) + 1
```

### Prefer built-in operations over manual loops

Built-in functions and itertools are implemented in C and significantly
outperform equivalent Python loops:

```python
# Prefer
result = list(map(transform, items))
total = sum(counts.values())

# Over
result = []
for item in items:
    result.append(transform(item))
```

### Fast-path for known states

When you can detect a simpler case upfront, prefer a fast path because it
avoids unnecessary work:

```python
def update(self, iterable=None, /, **kwds):
    if iterable is not None:
        if isinstance(iterable, Mapping):
            if self:
                # merge into existing data
                ...
            else:
                super().update(iterable)  # fast path when empty
        else:
            _count_elements(self, iterable)
```

---

## Input Validation

Prefer validating all inputs upfront with clear, specific error messages before
doing any work, because it prevents partial state mutations and gives callers
actionable feedback:

```python
def namedtuple(typename, field_names, *, rename=False):
    # Normalize input
    if isinstance(field_names, str):
        field_names = field_names.replace(',', ' ').split()
    field_names = list(map(str, field_names))

    # Validate — all checks before any construction
    for name in [typename] + field_names:
        if type(name) is not str:
            raise TypeError('Type names and field names must be strings')
        if not name.isidentifier():
            raise ValueError(f'Must be valid identifiers: {name!r}')
        if _iskeyword(name):
            raise ValueError(f'Cannot be a keyword: {name!r}')

    seen = set()
    for name in field_names:
        if name in seen:
            raise ValueError(f'Duplicate field name: {name!r}')
        seen.add(name)

    # Now safe to build the class...
```

---

## Quick Reference

Before shipping Python code, check:

- [ ] Module has a docstring describing its purpose
- [ ] Every public class/function has a docstring
- [ ] `__repr__` uses `self.__class__.__name__` and handles empty case
- [ ] Operators return `NotImplemented` for unsupported types
- [ ] In-place operators return `self`
- [ ] Error messages use f-strings with `!r`
- [ ] Comments explain *why*, not *what*
- [ ] Sentinel objects used where `None` is a valid value
- [ ] Input validation happens before state mutation
- [ ] `self.__class__(...)` used instead of hardcoded class names
