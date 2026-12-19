# Language Reference

Klomn implements a teaching-sized **subset of Python**. This page lists what is supported in 2.0; anything outside it raises a clear `SyntaxError`, `NameError` or `TypeError` — never a silent wrong answer. See the [[FAQ]] for the honest limits.

## Values

- Numbers (`int`/`float` are both JavaScript doubles — `type(3.0)` is `int`), `True`, `False`, `None`
- Strings: single, double and triple quotes, escapes, raw strings, indexing, slicing, `in`, repetition
- Lists, tuples, **dicts** and **sets** (2.0), with `*`/`**` unpacking
- f-strings (2.0): `f"{name} scored {score:.1f}"`, conversions `!r`/`!s`, debug `f"{x=}"`, nested specs

## Statements

- Assignment, augmented assignment (`+=`, …), multiple targets, tuple unpacking, chained comparisons
- `if`/`elif`/`else`, `while`, `for` (with `else`), `break`, `continue`, `pass`
- `def` with defaults, keyword arguments, `*args`, `**kwargs`; `lambda`; closures; `global`/`nonlocal`
- `return`, recursion (deep recursion raises `RecursionError`)
- `import math`, `import random`, `from math import sqrt`
- **`try`/`except`/`else`/`finally`** (2.0), `raise`, `assert`, `del`
- **`class`** (2.0): `__init__`, methods, single inheritance, `super()`, `__str__`/`__repr__`/`__eq__`/`__len__`, class attributes

```python
class Dog:
    def __init__(self, name):
        self.name = name
    def speak(self):
        return f"{self.name} says woof"

scores = {"Ada": 10, "Bo": 7}
try:
    print(Dog("Rex").speak(), scores["Ada"])
except KeyError as e:
    print("missing", e)
```

## Expressions

- Arithmetic `+ - * / // % **`, unary `-`/`+`/`not`, `and`/`or` (short-circuit, value-returning)
- Comparisons `== != < <= > >=`, `in`, `not in`, `is`, `is not`, chained comparisons
- Ternary `a if cond else b`, slicing with steps, negative indices
- List, dict and set **comprehensions** with conditions and nested `for`

## Builtins

`print`, `input`, `len`, `range`, `str`, `int`, `float`, `bool`, `list`, `tuple`, `dict`, `set`, `type`, `isinstance`, `abs`, `min`, `max`, `sum`, `sorted`, `reversed`, `enumerate`, `zip`, `map`, `filter`, `round`, `ord`, `chr`, `repr`, `id`, `hasattr`, `getattr`, `setattr`, `callable`, `any`, `all`, `divmod`, `pow`, `format`, `hex`, `bin`, `oct`.

Note: `enumerate`, `zip` and `map` return **lists** (eager), not lazy iterators.

## Methods

- **str**: `upper`, `lower`, `title`, `capitalize`, `strip`, `lstrip`, `rstrip`, `split`, `rsplit`, `join`, `replace`, `startswith`, `endswith`, `find`, `index`, `count`, `format`, `isdigit`, `isalpha`, `isalnum`, `isspace`, `zfill`, `center`, `ljust`, `rjust`
- **list**: `append`, `extend`, `insert`, `remove`, `pop`, `clear`, `index`, `count`, `sort`, `reverse`, `copy`
- **dict**: `get`, `keys`, `values`, `items`, `update`, `pop`, `setdefault`, `clear`, `copy`
- **set**: `add`, `remove`, `discard`, `union`, `intersection`, `difference`, `issubset`, `issuperset`, `clear`, `copy`

## Modules

- `math`: `sqrt`, `floor`, `ceil`, `fabs`, `log`, `log2`, `log10`, `exp`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `degrees`, `radians`, `gcd`, `factorial`, `pi`, `e`, `tau`
- `random`: `seed`, `random`, `randint`, `randrange`, `choice`, `shuffle`, `uniform` — deterministic (mulberry32); `random.seed(7)` reproduces everywhere

## Errors

Errors carry Python-style names and tracebacks with line numbers: `SyntaxError`, `NameError`, `TypeError`, `ValueError`, `ZeroDivisionError`, `IndexError`, `KeyError`, `AttributeError`, `EOFError`, `RecursionError`, `RuntimeError`.

## Not supported

Generators/`yield`, decorators, `with`, `async`/`await`, walrus `:=`, `match`, metaclasses, descriptors, properties, `__slots__`, `complex`, `Decimal`, modules other than `math`/`random`, and file I/O (`open` is absent, keeping the core browser-safe).

Back to [[Home]] · [[Getting Started]] · [[FAQ]]