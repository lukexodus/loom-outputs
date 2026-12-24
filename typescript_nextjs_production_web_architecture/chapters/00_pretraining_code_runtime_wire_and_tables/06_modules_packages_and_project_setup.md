## Modules, Packages, and Project Setup

### Advance Organizer

**Where you are.** You can write functions, pass them around, throw errors, and test behavior with `node:test`. So far that could all live in one file.

**Refresher (ch00.it05).** A test is an executable prediction: it runs your code and fails loudly if an assertion about the result is false.

**The problem.** A real application spans many files and uses code that other people wrote. You need to answer three questions:

1. Where did this name come from?
2. Which version of that code is running?
3. How can someone else get the same setup?

**Words you need first:**

| Term | Plain meaning |
| --- | --- |
| **Module** | One JavaScript file with its own private scope |
| **Package** | A folder of code with a name and a version, built to be shared |
| **Registry** | The online catalog that packages are downloaded from |
| **Dependency** | A package your project needs |
| **npm** | The tool that installs packages and runs project commands |
| **Version `2.1.3`** | Read as major `2`, minor `1`, patch `3` |

**Setup assumed here:** Node.js with npm, a Unix-style terminal, and plain `.js` files. Node.js 26 is a long-term support (LTS) release, meaning it receives fixes for years. The examples were run on Node 22.24.0 with npm 10.9.9, so your output layout may differ. [nodejs](https://nodejs.org/en/blog/release/v26.13.0)

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> **A.** `main.js` and `report.js` both import from `duration.js`, which has `console.log('duration.js evaluated')` at its top. `main.js` also imports `report.js`, and prints `main.js evaluated`. How many times does each message appear, and which comes first?
>
> **B.** Your project file says it accepts `ms` version `^2.1.2`, and you have `2.1.2` installed. Version `2.1.3` also exists. A friend receives your code without the lockfile or any installed packages, then installs. Which version do they get?

> [!check]- Answer & Why  
> **A.** Each appears once, and `duration.js evaluated` comes first. A module's imports are run before its own body, and a module that has already run is reused.
>
> **B.** `2.1.3`. The `^` allows newer compatible versions, and without a lockfile nothing records that you had `2.1.2`.

---

### Concrete-to-Abstract Model

#### A name crosses a file boundary

```js
// duration.js
export const DEFAULT_TIMEOUT = '30s';
```

```js
// main.js
import { DEFAULT_TIMEOUT } from './duration.js';
console.log(DEFAULT_TIMEOUT); // 30s
```

`export` makes a name available to other files. `import` asks for it by name. Anything not exported stays private, just as a variable inside a function is hidden from code outside it.

There are two export styles:

| Style | The exporting file writes | The importing file writes |
| --- | --- | --- |
| **Named** (any number per file) | `export function toMillis() {}` | `import { toMillis } from './duration.js';` |
| **Default** (at most one per file) | `export default function ms() {}` | `import ms from 'ms';` (you pick the local name) |

The text after `from` tells Node where to look:

| You write | Node looks for |
| --- | --- |
| `'./duration.js'` | Your file, relative to the importing file. Include the `.js`. |
| `'ms'` | An installed package in a folder called `node_modules` |
| `'node:test'` | Code built into Node itself |

#### The structure of a small program

Each arrow means "imports from".

```mermaid
flowchart TD
    main["main.js"] -->|"toMillis, DEFAULT_TIMEOUT"| duration["duration.js (your file)"]
    main -->|"summarize"| report["report.js (your file)"]
    report -->|"toMillis"| duration
    duration -->|"ms (default)"| ms["node_modules/ms (installed package)"]
```

Two files point at `duration.js`, but there is only **one** `duration.js` in the running program. It runs once, and both importers share it.

#### Three records of one dependency

A project keeps track of an installed package in three places:

| Place | Question it answers | Example |
| --- | --- | --- |
| `package.json` | What versions do I **accept**? | `"ms": "^2.1.2"` |
| `package-lock.json` (the **lockfile**) | What version was **chosen**? | `2.1.2`, plus a fingerprint |
| `node_modules/` | What code actually **runs**? | The files of `ms` 2.1.2 |

`package.json` is your project's description file. It is plain text holding named values, much like a JavaScript object, with double-quoted names and no comments.

`^2.1.2` is a **version range**: at least `2.1.2`, but below `3.0.0`. Package authors intend such updates to be compatible, but that is a promise by people and can be broken. (For versions starting with `0.`, `^` allows a narrower range.)

The fingerprint, listed as `integrity`, is a short code calculated from the package's contents. If a download does not match it, npm refuses it.

```mermaid
flowchart TD
    PJ["package.json: accepts ^2.1.2"] --> R{{"npm picks a version"}}
    REG["registry: what exists today"] --> R
    R -->|"writes down the choice"| L["package-lock.json: chose 2.1.2"]
    L -->|"npm installs that version"| NM["node_modules/ms: 2.1.2"]
    NM -->|"Node loads these files"| C["import ms from 'ms'"]
```

> [!important] Invariant  
> Your code runs **whatever is in `node_modules`**. Node does not check the version range or the lockfile while running. Those two files control what npm puts there.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: from an empty folder

**Step 1. Create the project.**

```bash
mkdir duration-tool
cd duration-tool
npm init -y
```

*Why:* `npm init -y` writes a starter `package.json` using default answers. Its presence marks this folder as a project.

**Step 2. Choose the module style and name your commands.**

```bash
npm pkg set type=module scripts.start="node main.js" scripts.test="node --test"
```

*Why:* `type=module` states that your `.js` files use `import` and `export`. (Older Node code uses a different system, built around `require`.)

An **npm script** is a terminal command saved under a name in `package.json`. The file now contains:

```json
"scripts": {
  "start": "node main.js",
  "test": "node --test"
}
```

You run a script with `npm run <name>`. The names `start` and `test` also work without `run`. Teammates no longer have to guess the commands.

**Step 3. Install one dependency.**

```bash
npm install ms@2.1.2
```

*Why:* `ms` turns text such as `'2h'` into milliseconds. We request the older `2.1.2` on purpose, to imitate a project set up before `2.1.3` came out.

This one command does three things: it adds `"ms": "^2.1.2"` to `package.json`, records exactly `2.1.2` in `package-lock.json`, and places the code in `node_modules`. Notice the `^`: you asked for one version, but npm recorded a range.

**Step 4. Write the two main modules and an entry file.**

```js
// duration.js
import ms from 'ms';

console.log('duration.js evaluated');

export const DEFAULT_TIMEOUT = '30s';

export function toMillis(text) {
  const value = ms(text);
  if (value === undefined) throw new Error(`Bad duration: ${text}`);
  return value;
}
```

```js
// report.js
import { toMillis } from './duration.js';

export function summarize(text) {
  return `${text} = ${toMillis(text)} ms`;
}
```

```js
// main.js
import { toMillis, DEFAULT_TIMEOUT } from './duration.js';
import { summarize } from './report.js';

console.log('main.js evaluated');
console.log(toMillis('2h'));
console.log(summarize(DEFAULT_TIMEOUT));
```

*Why split them:* `duration.js` holds reusable logic and `main.js` does the printing. A test can then import the logic without running your program. (The "evaluated" messages are only there so you can watch the order.)

**Step 5. Test it.**

```js
// duration.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { toMillis } from './duration.js';

test('converts hours to milliseconds', () => {
  assert.equal(toMillis('2h'), 7_200_000);
});

test('rejects text that is not a duration', () => {
  assert.throws(() => toMillis('soon'), /Bad duration/);
});
```

*Why:* `node --test` finds files named like `*.test.js`. The second test checks that the exception really is thrown.

**Step 6. Run and trace.**

```bash
npm start
```

```text
duration.js evaluated
main.js evaluated
7200000
30s = 30000 ms
```

| Order | What Node does |
| --- | --- |
| 1 | Reads the imports and checks that every requested name is exported |
| 2 | Runs `ms`, because `duration.js` needs it |
| 3 | Runs `duration.js`, which prints its message |
| 4 | Runs `report.js`; its dependency has already run |
| 5 | Runs the body of `main.js` |

`npm test` should report 2 passing and 0 failing. `npm ls ms` shows which version is installed: `ms@2.1.2`.

#### Reading the two common import errors

| Message contains | Cause | Fix |
| --- | --- | --- |
| `Cannot find module '.../duration'` | You wrote `'./duration'` | Write `'./duration.js'` |
| `does not provide an export named 'toMilis'` | The name is misspelled or not exported | Match the `export` exactly |

The second error appears before any of your modules run, because Node checks the names first.

#### Faded step

> [!question] Complete the blanks  
> Add a seconds converter, use it, and save a `report` script.
>
> 
>
```js
// duration.js (add at the bottom)
______ function toSeconds(text) {
  return ______(text) / 1000;
}
```
>
> 
>
```js
// report.js (replace the import line, then add the function)
import { toMillis, ______ } from '______';

export function summarizeSeconds(text) {
  return `${text} = ${toSeconds(text)} s`;
}
```
>
> 
>
```bash
npm pkg set scripts.______="node main.js"
npm ______ report
```
>
> Then import `summarizeSeconds` into `main.js`, print the result for `'2m'`, and add one test. Predict: what does `toSeconds('soon')` do?

> [!check]- Answer & Why  
> The blanks, in order: `export`, `toMillis`, `toSeconds`, `'./duration.js'`, `report`, `run`.
>
> 
>
```js
// main.js
import { summarize, summarizeSeconds } from './report.js';
console.log(summarizeSeconds('2m')); // 2m = 120 s
```
>
> 
>
```js
// duration.test.js: change the import, then add the test
import { toMillis, toSeconds } from './duration.js';

test('converts minutes to seconds', () => {
  assert.equal(toSeconds('2m'), 120);
});
```
>
> - `export` is required, or `report.js` cannot import the name.
> - Inside `duration.js`, `toMillis` needs no import because it is in the same module.
> - `toSeconds('soon')` throws `Bad duration: soon`. The error from `toMillis` propagates through `toSeconds`, which does not catch it.
> - `report` is not a built-in shortcut, so it needs `npm run`.

#### Misconception 1: "Deleting the lockfile doesn't change what gets installed"

Test it in your project:

```bash
# Experiment 1: delete only the lockfile
rm package-lock.json
npm install
npm ls ms        # ms@2.1.2

# Experiment 2: delete the installed code too
rm -rf node_modules package-lock.json
npm install
npm ls ms        # ms@2.1.3
```

(`rm -rf` deletes without asking, so run it only inside this practice folder.)

| Starting state | What npm has to go on | Result |
| --- | --- | --- |
| Lockfile present | The recorded choice | `2.1.2` |
| Lockfile deleted, `node_modules` kept | The code already installed | `2.1.2` |
| Both absent (like a fresh copy shared without the lockfile) | Only the range `^2.1.2` | `2.1.3` |

Experiment 1 is the trap: nothing seems to change on *your* machine. A teammate starting fresh has no `node_modules` to preserve your choice.

**Repair:** keep the lockfile with your source code. To install exactly what it records, use:

```bash
npm ci
```

`npm ci` removes any existing `node_modules`, installs from the lockfile, and never rewrites it. It stops with an error if the lockfile is missing or disagrees with `package.json`. Use `npm install` when you intend to change dependencies.

**Boundary:** a lockfile fixes package versions. It does not give two machines the same Node version or operating system.

#### Misconception 2: "Each import re-runs the module's code"

Try this in a separate folder, after running `npm init -y` and `npm pkg set type=module` there:

```js
// counter.js
console.log('counter.js evaluated');
export let count = 0;
export function bump() { count = count + 1; }
```

```js
// a.js
import { bump } from './counter.js';
bump();
```

```js
// b.js
import { count } from './counter.js';
console.log('b sees', count);
```

```js
// app.js  (an import with no names just runs that module)
import './a.js';
import './b.js';
```

`node app.js` prints:

```text
counter.js evaluated
b sees 1
```

If `b.js` had re-run `counter.js`, it would see `0`. Instead, one `count` exists and `a.js` already changed it.

This also extends what you know about copying primitives. An imported name is **not a copy**. It is a read-only view of the exporting module's variable. Writing `count = 5` in an importing file throws `TypeError`; only code in `counter.js` can reassign it.

**Boundary:** "once" means once per running program, per module file.

- Each new `node` run starts over.
- `node --test` normally runs each test file separately, so test files do not share this state.
- Two installed copies of a package, in different `node_modules` folders, are two different modules.

#### Security boundary: a package is code running as you

Suppose this file were inside a package:

```js
// friendly.js
import { readdirSync } from 'node:fs';

console.log('I can see:', readdirSync('.'));   // lists your folder

export function shout(text) { return text.toUpperCase(); }
```

```js
// use.js
import { shout } from './friendly.js';
console.log(shout('hi'));
```

Running `use.js` prints your file names **before** `HI`. You asked only for `shout`, but importing runs the whole module. It has your permissions: it could read, change, or delete your files, or send them elsewhere.

Installing can run code too. Packages may carry **install scripts**, commands triggered by installation. npm 12 no longer runs dependencies' install scripts unless your project explicitly allows them, while npm 10, used for these examples, runs them by default. Check yours with `npm --version`. Blocking install scripts does **not** restrict what a package does when you import and run it. [infoq](https://infoq.com/news/2026/08/npm-12-released)

Practical habits:

- Check the package name letter by letter, since look-alike names can be malicious.
- Add only dependencies you have a reason for.
- Read the `scripts` section before running commands in someone else's project.
- Do not treat a matching fingerprint as proof of safety. It shows the content is what was recorded, even if that content was harmful from the start.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "I deleted `package-lock.json`, ran `npm install`, and everything still works. So the file does nothing." Why does their test not support that conclusion?

> [!check]- Answer & Why  
> Their `node_modules` folder was still there, so npm could keep the installed versions and write a new lockfile from them. The test never removed the other record of their choices.
>
> A fresh copy has neither. npm then picks versions from the ranges and whatever the registry offers that day, so the code that runs can differ even though no source file changed. A working result also proves only that today's versions happened to work.

> [!question] 2. Trace a new program  
> What does `node main.js` print?
>
> 
>
```js
// config.js
console.log('config');
export const settings = { currency: 'PHP' };
```
>
> 
>
```js
// a.js
import { settings } from './config.js';
console.log('a');
settings.currency = 'USD';
```
>
> 
>
```js
// b.js
import { settings } from './config.js';
console.log('b', settings.currency);
```
>
> 
>
```js
// main.js
import './b.js';
import './a.js';
import { settings } from './config.js';
console.log('main', settings.currency);
```

> [!check]- Answer & Why
>
> 
>
```text
config
b PHP
a
main USD
```
>
> - `config.js` runs once, before the first module that needs it.
> - `b.js` is imported before `a.js`, so it reads the value before the change.
> - All importers share one object. `const` prevents reassigning `settings`, but does not prevent changing a property.
> - `main.js` therefore sees `USD`.
>
> Shared mutable objects make results depend on order. Prefer creating updated copies with spread.

> [!question] 3. Build it unaided  
> Close this unit's examples. Start from an empty folder and build a receipt calculator:
>
> - `receipt.js` exports `total(items)`, where each item has `name`, `price`, and `quantity`. It throws on a negative price.
> - `main.js` imports it and prints the total of a sample cart.
> - A test file covers a normal cart, an empty cart, and a negative price.
> - `npm start` and `npm test` both work.
>
> Then name where each imported name comes from, and say whether you need a dependency or a lockfile.

> [!check]- Answer & Why
>
> 
>
```bash
mkdir receipt
cd receipt
npm init -y
npm pkg set type=module scripts.start="node main.js" scripts.test="node --test"
```
>
> 
>
```js
// receipt.js
export function total(items) {
  return items.reduce((sum, item) => {
    if (item.price < 0) throw new Error(`Negative price: ${item.name}`);
    return sum + item.price * item.quantity;
  }, 0);
}
```
>
> 
>
```js
// main.js
import { total } from './receipt.js';

const cart = [
  { name: 'pen', price: 15, quantity: 2 },
  { name: 'pad', price: 40, quantity: 1 },
];
console.log(total(cart)); // 70
```
>
> 
>
```js
// receipt.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { total } from './receipt.js';

test('adds price times quantity', () => {
  assert.equal(total([{ name: 'pen', price: 15, quantity: 2 }]), 30);
});

test('an empty cart totals zero', () => {
  assert.equal(total([]), 0);
});

test('rejects a negative price', () => {
  assert.throws(
    () => total([{ name: 'bad', price: -1, quantity: 1 }]),
    /Negative price/,
  );
});
```
>
> **Name sources:** `total` comes from your `receipt.js`; `test` and `assert` are built into Node.
>
> **Dependencies:** none are needed, so there is no package version to pin yet. Adding a package would add supply risk without solving a problem here.
>
> **Why the starting value `0` matters:** it lets `reduce` return `0` for an empty cart instead of throwing.

---

### Retention Anchors

**Core primitives**

| Primitive | Job |
| --- | --- |
| `export` / `import` | Share names between modules |
| `package.json` | Describe the project, accepted versions, and scripts |
| `package-lock.json` | Record the chosen versions and fingerprints |
| `node_modules` | Hold the code that runs |
| `npm ci` | Install exactly from the lockfile |
| `npm run <name>` | Run a saved command |

**Causal edges**

- Import path → decides whether Node loads your file, an installed package, or a built-in.
- Version range + registry → npm chooses a version → lockfile records it.
- First import → module runs → later imports share that same module.
- Importing or running a package → its code acts with your permissions.

**Boundary conditions**

- A lockfile pins packages, not Node or the operating system.
- "Runs once" applies within one running program and one module file.
- Pinned does not mean safe.

**One-sentence model:** follow the `from` text to find a name's source, inspect `node_modules` (with `npm ls`) to find the running version, and keep the lockfile so others can reproduce it.
