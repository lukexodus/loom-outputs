## Functions, Scope, and Closures

The examples are plain JavaScript, which TypeScript is built on; type annotations come later. To run an example, save it as its own `.js` file and use `node filename.js`.

### Advance Organizer

| Previous unit | **This unit** | Next unit |
| --- | --- | --- |
| Values, bindings, control flow | **Functions, scope, closures** | Objects, arrays, references |

**Refresher:** a *binding* is a name attached to a value (`let` allows reassignment, `const` does not), and a *state trace* records what each name holds as the program runs.

A **function** is a named set of steps that you can run whenever you want. Running it is **calling** it. This unit solves two problems:

1. How do you reuse steps with different inputs?
2. How can a function remember something between calls, without other lines in your file being able to change it by name?

Web applications are full of functions that you hand to other code to run later. To predict what they will do, you need to know which variables they can see.

> [!question] Entry Prediction  
> `return x` means "hand `x` back to whoever called". What does this print, `30` or `60`? Write down your answer and your reason.
>
> 
>
```js
let rate = 10;

function makeCharger() {
  function charge(hours) {
    return hours * rate;
  }
  return charge;
}

const chargeFor = makeCharger();
rate = 20;
console.log(chargeFor(3));
```

> [!check]- Answer & Why  
> It prints **`60`**. `charge` did not store the number 10 when it was created. It kept access to the *variable* `rate`, and it reads that variable when it is called. By then, `rate` holds 20.
>
> If you said 30, you are in good company. The rest of the unit builds the model that gives 60.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Parameters and return values

A shop adds a fee of 10 to any price:

```js
function addFee(price) {
  return price + 10;
}

const total = addFee(100);
console.log(total); // 110
```

| Term | Meaning | Here |
| --- | --- | --- |
| Parameter | A name the function uses for an input | `price` |
| Argument | The actual value you supply in a call | `100` |
| Return value | The value the call hands back | `110` |

**Worked trace of `addFee(100)`:**

| Step | What happens | Why |
| --- | --- | --- |
| 1 | A fresh set of bindings is created for this call | Each call needs its own workspace |
| 2 | `price` is bound to `100` | The argument fills the parameter |
| 3 | `price + 10` becomes `110` | The body runs using those bindings |
| 4 | `return` ends the call with `110` | The result goes back to the caller |
| 5 | `total` is bound to `110` | The call `addFee(100)` now stands for its return value |

#### Step 2: Scope (who can see which name)

The **scope** of a name is the part of the code where that name can be used.

```js
const shop = "Luna Cafe";

function makeLine(item) {
  const price = 120;
  return shop + ": " + item + " " + price; // + joins text
}

console.log(makeLine("Latte")); // Luna Cafe: Latte 120
```

Picture each set of bindings as a box, called an **environment**. Each box has an arrow to its **parent**: the environment that surrounds it.

```mermaid
flowchart BT
  C["Environment for the call makeLine('Latte')<br/>item = 'Latte'<br/>price = 120"]
  F["File environment<br/>shop = 'Luna Cafe'<br/>makeLine = function"]
  C -->|parent| F
```

To find a name, JavaScript looks in the current box first, then follows the parent arrows outward. The search never goes inward.

| Name used inside `makeLine` | Found in |
| --- | --- |
| `item`, `price` | The call's own box |
| `shop` | The parent box |

If you add `console.log(price)` at the bottom of the file, you get `ReferenceError: price is not defined`. The file environment cannot look into a call's box.

This rule is called **lexical scope**. *Lexical* means "decided by the written text": a function's parent is determined by **where the function is written**.

#### Step 3: Functions are values

A function is a value, like a number or a string. You can bind it to another name or pass it as an argument.

```js
function addFee(price) {
  return price + 10;
}

function applyTwice(action, value) {
  return action(action(value));
}

console.log(applyTwice(addFee, 100)); // 120
```

| You write | You get |
| --- | --- |
| `addFee` | The function itself; nothing runs |
| `addFee(100)` | The function runs, and you get `110` |

**Worked trace:** `action` is bound to the function `addFee`. The inner `action(value)` runs first and returns `110`. The outer `action(110)` returns `120`.

> [!question] Quick check: who calls what?  
> What appears on screen?
>
> 
>
```js
function shout(word) {
  console.log(word + "!");
}

function run(action) {
  return action("go");
}

const result = run(shout);
console.log(result);
```

> [!check]- Answer & Why  
> `go!` and then `undefined`.
>
> `run(shout)` passes the function without running it. `run` then calls it under the name `action`, which prints `go!`. `shout` has no `return`, so its call produces `undefined` (the "no value here" value). `run` returns that, and `result` holds it.

#### Step 4: Closures (worked example)

Now combine the three ideas: write a function inside another, and return the inner one.

```js
function makePiggyBank() {
  let total = 0;
  function deposit(amount) {
    total = total + amount;
    return total;
  }
  return deposit; // no parentheses: hand back the function itself
}

const mine = makePiggyBank();
const yours = makePiggyBank();

console.log(mine(50)); // 50
console.log(mine(20)); // 70
console.log(yours(5)); // 5
```

A function that builds and returns something, as `makePiggyBank` does, is often called a **factory**.

| Step | What happens | `mine`'s `total` | `yours`'s `total` | Why |
| --- | --- | --- | --- | --- |
| `mine = makePiggyBank()` | New box with `total` and `deposit` | 0 | none yet | Every call makes a new box |
| `yours = makePiggyBank()` | A second, separate box | 0 | 0 | A second call, so a second box |
| `mine(50)` | `deposit` updates `total` | 50 | 0 | `total` is found in the parent box |
| `mine(20)` | Same parent box again | 70 | 0 | The box kept its latest value |
| `yours(5)` | Uses the other box | 70 | 5 | `yours` was created in box 2 |

Here is the chain while `mine(20)` is running:

```mermaid
flowchart BT
  C["Call mine(20)<br/>amount = 20"]
  M["Box from makePiggyBank call 1<br/>total = 50, about to become 70<br/>deposit = function"]
  Y["Box from makePiggyBank call 2<br/>total = 0<br/>deposit = function"]
  F["File environment<br/>makePiggyBank, mine, yours"]
  C -->|parent| M
  M -->|parent| F
  Y -->|parent| F
```

`makePiggyBank` has already returned, but box 1 is still there because `mine` can still use it.

A **closure** is a function together with its link to the environment where it was created. `mine` is a closure.

#### Faded example

> [!question] Complete the fuel tank  
> Each tank should remember its own remaining fuel. Fill in both blanks, then predict the three outputs.
>
> 
>
```js
function makeFuelTank(startLitres) {
  let fuel = startLitres;
  function drive(used) {
    ______________;
    return fuel;
  }
  return ________;
}

const car = makeFuelTank(40);
const van = makeFuelTank(60);

console.log(car(5));
console.log(van(20));
console.log(car(10));
```

> [!check]- Answer & Why  
> Blanks: `fuel = fuel - used` and `drive`. Outputs: `35`, `40`, `25`.
>
> - `fuel` must be declared **outside** `drive` so that it survives between calls.
> - `return drive` hands back the function. `return drive()` would run it immediately, with no amount supplied.
> - `car` and `van` came from separate factory calls, so they have separate `fuel` bindings.

#### The abstract rules

1. Each **call** creates a new environment holding its parameters and local bindings.
2. That environment's parent is the environment where the called function was **created**.
3. A name is looked up from the current environment outward, using the first match.
4. The lookup reads the binding's value **at that moment**.

---

### First-Principles Mechanism & Misconceptions

**Why do closures work?** When JavaScript creates a function, the function records *which environment* it was created in. It does not record a list of the values in that environment. Each later call follows the link and reads whatever is there now. An environment must stay available as long as some function can still use it.

#### Misconception 1: "A closure copies the value when the function is created"

> [!question] Predict
>
> 
>
```js
function makeReporter() {
  let status = "starting";
  function report() {
    return status;
  }
  status = "ready";
  return report;
}

const report = makeReporter();
console.log(report());
```

> [!check]- Answer & Why  
> **Refute:** it prints `ready`, although `status` was `"starting"` when `report` was created.
>
> **Repair:** `report` is linked to the binding `status`, not to the text `"starting"`. The binding was reassigned before anyone called `report`. A closure behaves like someone who knows where the noticeboard is, not someone holding a photograph of it.

#### Misconception 2: "Printing a result is the same as returning it"

`console.log` shows a value **to a person** reading the terminal. `return` gives a value **to the code** that made the call.

> [!question] Predict every line of output
>
> 
>
```js
function showDouble(n) {
  console.log(n * 2);
}
function giveDouble(n) {
  return n * 2;
}

const a = showDouble(5);
const b = giveDouble(5);
console.log(a + 1);
console.log(b + 1);
```

> [!check]- Answer & Why  
> Output: `10`, `NaN`, `11`.
>
> **Refute:** you saw `10` on screen, but `a` does not hold 10. `showDouble` has no `return`, so `a` is `undefined`. `undefined + 1` gives `NaN` ("Not a Number", the result of arithmetic that cannot produce a number).
>
> **Repair:** if other code needs the result, `return` it. `b` holds 10, so `b + 1` is 11. `giveDouble` printed nothing by itself.

#### Boundary conditions

| Situation | What holds |
| --- | --- |
| Outer variable is reassigned after the closure is created | The closure sees the new value on its next read |
| A value is passed into a parameter | The parameter is a **new binding**; reassigning the original variable does not change it |
| A captured binding is `const` | It looks frozen only because it can never be reassigned |
| A `return` line runs | The call ends there; later lines in that call are skipped |
| The program ends | All its environments are gone; running the file again starts fresh |
| "Private" closure variables | Other code cannot name them, but this is **not** protection against someone who controls the program or the machine |

This unit uses only simple values such as numbers, strings and booleans. The next unit covers values that hold other values.

---

### Contrasting Cases

#### Current value or saved value?

**A. Reads the outer variable**

```js
let rate = 10;
function makeCharger() {
  function charge(hours) {
    return hours * rate;
  }
  return charge;
}
const chargeFor = makeCharger();
rate = 20;
console.log(chargeFor(3)); // 60
```

**B. Reads its own saved binding**

```js
let rate = 10;
function makeCharger(savedRate) {
  function charge(hours) {
    return hours * savedRate;
  }
  return charge;
}
const chargeFor = makeCharger(rate);
rate = 20;
console.log(chargeFor(3)); // 30
```

In B, the factory call created a new binding, `savedRate`, holding 10. The closure still captures a *variable*. It is simply a variable that nobody reassigns.

#### Non-example: a function that forgets

```js
function deposit(amount) {
  let total = 0;
  total = total + amount;
  return total;
}
console.log(deposit(50)); // 50
console.log(deposit(20)); // 20
```

`total` lives in the box of each `deposit` call, so every call starts again at 0. In the piggy bank, `total` lived one box further out.

#### Where it is written, not where it is called

```js
const place = "file";

function where() {
  return place;
}

function visit() {
  const place = "visit";
  return where();
}

console.log(visit()); // file
```

`where` is *called* inside `visit` but *written* at the top level of the file. Its parent is the file environment, so it never searches `visit`'s bindings.

---

### Exit Check (Unassisted Production)

Answer each one on paper before opening its answer. Run code only afterwards.

> [!question] 1. Mechanism recall: draw the chain  
> Draw the environments that exist while `scoreAna(4)` runs. Then give both outputs and explain why `player` is still available.
>
> 
>
```js
const unit = "pts";

function makeScorer(player) {
  let score = 0;
  function addPoints(points) {
    score = score + points;
    return player + ": " + score + " " + unit;
  }
  return addPoints;
}

const scoreAna = makeScorer("Ana");
console.log(scoreAna(3));
console.log(scoreAna(4));
```

> [!check]- Answer & Why  
> Chain, from the inside out:
>
> 1. Call `scoreAna(4)`: `points = 4`
> 2. Its parent, the `makeScorer("Ana")` box: `player = "Ana"`, `score` changing from 3 to 7, `addPoints`
> 3. Its parent, the file environment: `unit = "pts"`, `makeScorer`, `scoreAna`
>
> Outputs: `Ana: 3 pts`, then `Ana: 7 pts`.
>
> `player` is a parameter, so it is a binding in the factory call's box. `addPoints` was created in that box and keeps it reachable after `makeScorer` returns.

> [!question] 2. Discrimination: which one remembers?
>
> 
>
```js
function makeFirst() {
  let word = "";
  function add(letter) {
    word = word + letter;
    return word;
  }
  return add;
}

function makeSecond() {
  function add(letter) {
    let word = "";
    word = word + letter;
    return word;
  }
  return add;
}

const first = makeFirst();
const second = makeSecond();
first("h");
second("h");
console.log(first("i"));
console.log(second("i"));
```

> [!check]- Answer & Why  
> `hi`, then `i`.
>
> Both factories return a function. The difference is where `word` lives. In the first, it is in the factory's box, which persists between calls to `add`. In the second, it is inside `add`, so every call creates a new `word`. Returning an inner function is not enough to produce memory: the state must be **outside** the function you call repeatedly.

> [!question] 3. Spiral link (ch00.it02): state trace  
> Make a table with columns `i`, `bonus`, `sum` and printed value.
>
> 
>
```js
let bonus = 1;

function makeAdder() {
  let sum = 0;
  function add(n) {
    sum = sum + n + bonus;
    return sum;
  }
  return add;
}

const add = makeAdder();

for (let i = 1; i <= 3; i = i + 1) {
  if (i === 3) {
    bonus = 10;
  }
  console.log(add(i));
}
```

> [!check]- Answer & Why
>
| `i` | `bonus` | `sum` after the call | Printed |
| --- | --- | --- | --- |
| 1 | 1 | 0 + 1 + 1 = 2 | `2` |
| 2 | 1 | 2 + 2 + 1 = 5 | `5` |
| 3 | 10 | 5 + 3 + 10 = 18 | `18` |
>
> `sum` persists in the factory's box. `bonus` is read from the file environment on every call, so the reassignment affects the third call. It does not recalculate earlier results.

> [!question] 4. Novel transfer: an attempt limit  
> Write `makeAttemptGate(limit)`. It returns a function that answers `true` for the first `limit` calls and `false` for every call after that. No line outside the factory may be able to name the count.
>
> With a limit of 2, four calls should give `true`, `true`, `false`, `false`.

> [!check]- Answer & Why
>
> 
>
```js
function makeAttemptGate(limit) {
  let used = 0;
  function tryOnce() {
    used = used + 1;
    return used <= limit;
  }
  return tryOnce;
}

const gate = makeAttemptGate(2);
console.log(gate()); // true
console.log(gate()); // true
console.log(gate()); // false
console.log(gate()); // false
```
>
> `used` must be in the factory's box, or it would reset on each attempt. `return used <= limit` hands a boolean to the caller, who can use it in an `if`. This shows the idea behind limiting attempts, but it is not a production defence: the count disappears when the program ends.

> [!question] 5. Production: write a counter factory  
> Close the examples above. Write `makeCounter(start, step)`. Each call of the returned function gives the **current** number and then advances by `step`.
>
> 
>
```js
const evens = makeCounter(0, 2);
const tens = makeCounter(100, 10);

console.log(evens()); // 0
console.log(evens()); // 2
console.log(tens());  // 100
console.log(evens()); // 4
console.log(tens());  // 110
```
>
> Then draw the chain for one call to `evens()`.

> [!check]- Answer & Why
>
> 
>
```js
function makeCounter(start, step) {
  let current = start;
  function next() {
    const value = current;
    current = current + step;
    return value;
  }
  return next;
}
```
>
> Chain: the box for this `evens()` call (`value`), then its parent, the `makeCounter(0, 2)` box (`start`, `step`, `current`, `next`), then the file environment (`makeCounter`, `evens`, `tens`).
>
> - `const value = current` saves the old number before you change `current`.
> - `return value` must come last, because `return` ends the call.
> - `current` sits outside `next`, so it persists. Each counter has its own.
>
> **You have met the goal** if your code gives all five outputs and your drawing puts `current` in the factory's box. If not, redraw the piggy bank chain, then rewrite the counter from a blank file.

---

### Retention Anchors

**Primitives**

- **Parameter:** the name for an input. **Argument:** the value supplied.
- **Return value:** what a call hands back to the code.
- **Environment:** a box of bindings with a link to its parent.
- **Lexical scope:** where a function is written decides its parent.
- **Closure:** a function plus its link to the environment where it was created.
- **Function as value:** `f` is the function; `f()` calls it.

**Causal edges**

- A call happens → a new environment is created.
- An inner function is returned → the environment it needs stays available.
- A captured variable is reassigned → later reads see the new value.
- State is declared inside the repeatedly called function → it resets every time.

**Refuted misconceptions**

- ✗ "A closure freezes a copy of the value." ✓ It keeps access to the variable.
- ✗ "Printing is returning." ✓ Printing shows a person; returning supplies the code.
