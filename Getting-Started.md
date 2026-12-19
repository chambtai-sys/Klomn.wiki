# Getting Started

Klomn has **zero dependencies** and no build step. You need Node 20+ for the CLI and tests; the core (`index.js` + `lib/`) also runs in any modern browser.

## Install

Download `klomn-v2.0.0.zip` from the [latest release](https://github.com/chambtai-sys/Klomn/releases/latest) and unzip it, or clone the repository:

```bash
git clone https://github.com/chambtai-sys/Klomn.git
cd Klomn
npm test        # node --test, no install needed
```

## CLI

```bash
node bin/klomn.js examples/hello.py   # run a file
node bin/klomn.js -c "print(2 ** 10)"  # run a snippet
node bin/klomn.js --version           # klomn 2.0.0
node bin/klomn.js                     # REPL (also: npm run repl)
```

![Klomn CLI](https://raw.githubusercontent.com/chambtai-sys/Klomn/main/docs/screenshots/cli-terminal.png)

The REPL keeps state between lines, echoes expression results, understands multi-line blocks (`def`, `class`, `for`, `try`, …) and exits with `exit()`, `quit()` or Ctrl-D. Errors print Python-style tracebacks and set exit code 1.

![Klomn REPL](https://raw.githubusercontent.com/chambtai-sys/Klomn/main/docs/screenshots/repl.png)

## JavaScript API

```js
import { run, Interpreter } from './index.js';

run('print("hello from Klomn")');

const interp = new Interpreter({
  stdout: (text) => console.log(text), // default: console.log
  input: (prompt) => 'Ada',            // or an array used as a queue
  maxSteps: 100_000,                   // infinite-loop guard
  seed: 42,                            // deterministic random
});
interp.run('name = input("name? ")\nprint(f"hi {name}")');
```

In the browser, serve the folder over HTTP and `import { run } from './index.js'` from a module script — no bundler needed. You can also vendor `index.js` and `lib/` into your own project (MIT).

## Next steps

- [[Language Reference]] — everything the language supports
- [[FAQ]] — subset limits and differences from CPython
- Back to [[Home]]