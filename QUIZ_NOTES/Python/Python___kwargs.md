In Python, `**kwargs` lets a function accept **any number of keyword arguments**, collected into a **dictionary** (argument names become keys, values become values). The name `kwargs` is just convention — the `**` is what matters.

```python
def greet(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

greet(name="Alice", age=30)  # name: Alice, age: 30
```

**Key points:**

- Inside the function, `kwargs` is a plain `dict` — use `.get()`, `.items()`, etc.
- In a signature, parameter order must be: regular params → `*args` → keyword-only params → `**kwargs`.
- `**` also **unpacks** a dict at call time: `f(**{"a": 1, "b": 2})` is equivalent to `f(a=1, b=2)`.
- Since Python 3.6, `**kwargs` preserves insertion order (PEP 468).

Common uses: decorators, wrappers, and cooperative inheritance where a subclass forwards extra keyword arguments to a parent class via `super().__init__(**kwargs)`.

