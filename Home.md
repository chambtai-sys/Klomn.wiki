# Klomn

**Klomn** is a lightweight, zero-dependency Python-like interpreter written in plain ES-next JavaScript. It runs in the browser and in Node (20+) with no build step — a modern, elegant alternative to Skulpt for teaching, playgrounds and embedded scripting.

![Klomn CLI](https://raw.githubusercontent.com/chambtai-sys/Klomn/main/docs/screenshots/cli-terminal.png)

## Klomn 2.0

Version 2.0 grows the original beta into a much fuller language:

- **Dicts and sets**, with methods, `in`, comprehensions and `**` unpacking
- **Classes** with `__init__`, methods, single inheritance, `super()` and `__str__`/`__repr__`
- **f-strings** with format specs, conversions and debug `=`
- **`try`/`except`/`else`/`finally`**, `raise`, and Python-style tracebacks with line numbers
- List/dict/set **comprehensions**, starred unpacking, `global`/`nonlocal`
- A real **CLI** (`klomn run.py`, REPL, `-c`, `--version`) and a programmatic **API** (`run`, `Interpreter`)
- `math` and `random` modules, seeded deterministic randomness

![Klomn REPL](https://raw.githubusercontent.com/chambtai-sys/Klomn/main/docs/screenshots/repl.png)

## Documentation

- [[Getting Started]] — install, CLI, REPL and the JavaScript API
- [[Language Reference]] — supported syntax, builtins and methods
- [[FAQ]] — limits of the subset, differences from CPython, vendoring

## Honest limits

Klomn is a deliberate **subset** of Python, not a full implementation: no generators/`yield`, decorators, `with`, `async`/`await`, walrus or `match`; modules are limited to `math` and `random`; there is no file I/O. See the [[FAQ]] for the full list.

## Credits

Klomn was originally built by **Jules** (Google's coding agent) from Perseu's direction. **Klomn 2.0** is part of **Project P.J — Peace, Jules 🖐😌**, PawOps' rescue of Jules-era projects. MIT licensed.