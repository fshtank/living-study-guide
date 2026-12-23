# Python Classes and Functions Within Them

I looked at your course materials — you already have two good working examples: `examples/example_17_classes.py` and `challenges/solutions/challenge_5f_quiz_classes.py`. Here's how classes and their functions fit together, using your own code.

## What a Class Is

A class is a **blueprint** for creating objects that bundle **data (attributes)** and **behavior (functions)** together. From your `MyClass` example:

```python
class MyClass:
    def __init__(self, attr1='hello'):
        self.attr1 = attr1   # instance attribute
        self.attr2 = 'B'

    def a_method(self):      # method: a function that lives in the class
        print(f'Called a_method on {self}')

    def __str__(self):       # special method for string representation
        return f'Instance ({self.attr1}, {self.attr2})'
```

Key pieces:

| Piece | What it does |
|---|---|
| `class Name:` | Defines the blueprint (capitalized by convention) |
| `__init__(self, ...)` | **Constructor** — runs automatically when you create an instance (`MyClass()`, `Horse('black', 4)`) |
| `self` | Reference to the specific instance; lets each method/function access that instance's data |
| Attributes (`self.attr1`) | Data stored *per instance* |
| Methods | Functions defined inside the class — they **always take `self` as the first parameter** |

## Functions (Methods) Inside a Class

Methods are just functions, but they belong to the class and operate on instance data via `self`. Your `Horse` class shows the pattern:

```python
class Horse:
    def __init__(self, colour, age):
        self.age = age
        self.colour = colour

    def trot(self):                      # method — reads nothing, just acts
        print('clop clop clop clop')

    def __str__(self):                    # special ("dunder") method
        return f'{self.colour.capitalize()} horse, age {self.age}'
```

Your `Game` class (from challenge 5f) is a nicer example of methods **working together**:

```python
class Game:
    def __init__(self, category, answers):
        self.answers_left = answers.copy()
        self.guessed = []

    def check_guess(self, guess):     # helper method
        ...

    def get_result(self):             # helper method
        ...

    def play_game(self):              # orchestrating method
        while len(self.answers_left) > 0:
            guess = input(self.prompt)
            print(self.check_guess(guess))   # calls another method on self
        print(self.get_result())
```

Note how `play_game` calls `self.check_guess(...)` — inside the class, you call other methods via `self`, no prefix needed.

## Important Reference Concepts

1. **`self` is the link** — when you write `obj.a_method()` or `horse1.trot()`, Python actually passes the object as `self` behind the scenes. That's how a method knows *which* instance's data to touch.

2. **Binding methods to names** — functions in a class can be referenced like values:
   ```python
   f = horse1.trot          # method reference, no call yet
   f()                     # same as horse1.trot()
   MyClass.a_method(obj)    # calling via class, passing instance manually (rare)
   ```

3. **Special (dunder) methods** hook into language behavior:
   - `__init__` → construction
   - `__str__` → what `print(obj)` shows
   - Others you'll meet later: `__len__`, `__eq__`, `__repr__`

4. **Instantiating** creates an independent object each time — `horse1` and a hypothetical `horse2` have separate attributes.

## Try It

Your example file is a great starting point. A quick experiment to cement the "functions as references" idea:

```python
h = Horse('black', 4)
action = h.trot        # store a reference to the method
action()               # -> clop clop clop clop
print(type(h.trot))    # <class 'method'>
```

Want me to add an exercise (e.g., extend the `Game` class with a high-score method or `__repr__`) to your challenges folder to practice this?