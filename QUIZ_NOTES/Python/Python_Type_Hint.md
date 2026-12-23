## The `|` (Pipe) in Type Hints

See files in intro to pythin ed 2
- example_18_type_hints.py
- challenge_5g_quiz_type_hints.py 

On line 2:

```python
def add(n1: int, n2: int | float = 0) -> int | float:
```

The pipe `|` is Python's **union type** operator (introduced in Python 3.10 via PEP 604). It means **"either type or the other"** — the value can be any one of the types separated by pipes.

### What it tells you here:

| Part | Meaning |
|------|---------|
| `n2: int \| float` | The `n2` parameter can be an `int` **or** a `float` |
| `-> int \| float` | The return value can be an `int` **or** a `float` |

### Why it matters:

This is the modern replacement for the older `typing.Union` syntax:

```python
# Old style (Python 3.9 and earlier)
from typing import Union
def add(n1: int, n2: Union[int, float] = 0) -> Union[int, float]:

# New style (Python 3.10+)
def add(n1: int, n2: int | float = 0) -> int | float:
```

The pipe syntax is shorter and more readable, which is why it's preferred in modern Python. You can see the same pattern used further down in the file on line 12: `total_2: int | float = add(1.2, 1.3)`.

One caveat: type hints are **not enforced at runtime** — they're documentation for humans and tools like `mypy` or IDEs. If you pass a string to `add`, Python won't raise an error unless you have a type checker running.