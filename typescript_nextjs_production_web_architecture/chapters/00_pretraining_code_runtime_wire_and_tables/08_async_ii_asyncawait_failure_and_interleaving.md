## Async II: async/await, Failure, and Interleaving

### Advance Organizer

**Goal.** By the end you can:

- Draw a timeline of several operations that are waiting at once.
- Predict how long they take and what shared data holds afterwards.
- Rewrite a slow chain of waits so that independent waits overlap, with failures handled.

**Refresher (ch00.it07).** A promise is *pending* until it *settles* as *fulfilled* (with a value) or *rejected* (with a reason), and queued code runs only after the currently running code has finished.

**When this applies.** Use it whenever your program must wait for something that finishes later, such as a timer or a file being read.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| ms | Millisecond, one thousandth of a second |
| Latency | Time from starting something to having its result |
| Shared state | Data that more than one operation can read or change |

Every example uses this helper. It returns a pending promise, then a timer fulfills it after *at least* `ms` milliseconds. It stands in for slow work.

```js
// sleep.mjs
export function sleep(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}
```

Put all files in one folder and run them with `node filename.mjs`. The `.mjs` ending tells Node the file uses `import` and `export`, and it lets you write `await` outside any function.

[Inference] The outputs and timings in this unit are traced from JavaScript's execution rules, not measured on your machine. Real timings will differ by a few milliseconds or more.

> [!question] Entry Prediction  
> A theatre has one seat left. Write down the printed lines, in order, and the final value of `seats`.
>
> 
>
```js
// predict.mjs
import { sleep } from "./sleep.mjs";

let seats = 1;

async function book(name) {
  if (seats > 0) {
    await sleep(100); // pretend: taking payment
    seats = seats - 1;
    console.log(`${name} booked`);
  } else {
    console.log(`${name} sold out`);
  }
}

console.log("start");
book("Ana");
book("Ben");
console.log("end");
await sleep(200);
console.log("seats:", seats);
```

> [!check]- Answer & Why  
> `start`, `end`, `Ana booked`, `Ben booked`, `seats: -1`
>
> - `end` prints before any booking because `await` pauses only `book`, not the whole program.
> - Ben is not told "sold out" because he checks `seats` while Ana is paused, before she has subtracted anything.
> - One seat was sold twice, even though only one line of JavaScript ever runs at a time.
>
> If you predicted something else, the next sections build the model that explains it.

### Conceptual Why + Worked Example

#### Part 1: `await` is a suspension point

To **suspend** a function means to pause it, remember where it was, and continue from there later. An `async` function is one that is allowed to use `await`, and it always returns a promise.

```js
// pause.mjs
import { sleep } from "./sleep.mjs";

async function brew() {
  console.log("B: kettle on");
  await sleep(200);               // suspension point
  console.log("D: pour water");
  return "tea";
}

console.log("A: before call");
const order = brew();             // runs brew up to its first await
console.log("C: order is", order);
setTimeout(() => console.log("heartbeat"), 100);
const drink = await order;        // pauses the rest of this file
console.log("E: got", drink);
```

| Moment | What runs | Why |
| --- | --- | --- |
| 0 ms | A, then B | Calling an `async` function starts it immediately |
| 0 ms | C, showing `Promise { <pending> }` | `brew` suspended, so its caller got a promise and carried on |
| 100 ms | `heartbeat` | Nothing is on the call stack, so the timer callback can run |
| 200 ms | D | The sleep fulfilled, so `brew` resumes |
| 200 ms | E, showing `tea` | `order` fulfilled, so the file resumes |

**Misconception: "`await` freezes the whole program."** The `heartbeat` line disproves it. The program keeps running other work while `brew` is suspended.

**The general rule** for `const x = await something`:

1. Evaluate `something`. This is where the work starts.
2. Suspend the surrounding `async` function (or the module, at top level).
3. Let other code run.
4. After the promise settles, resume through the **microtask queue**, either producing the value or throwing the rejection reason.

Code *before* the first `await` runs immediately. An `await` on an already fulfilled promise still suspends briefly.

#### Part 2: Rejection handling

`await` turns a rejected promise into a `throw` at that line. This means the `try/catch` you already know works, **as long as the `await` is inside the `try`**.

```js
// reject.mjs
import { sleep } from "./sleep.mjs";

async function weigh(item) {
  await sleep(50);
  throw new Error(`scale offline for ${item}`); // rejects the promise
}

async function safe() {
  try {
    await weigh("flour");         // rejection is thrown here
  } catch (err) {
    console.log("caught:", err.message);
  }
}

async function unsafe() {
  try {
    weigh("sugar");               // no await
  } catch (err) {
    console.log("this never runs");
  }
}

await safe();
await unsafe();
await sleep(100);
console.log("this never prints either");
```

The first line of output is `caught: scale offline for flour`. Then the program crashes on the sugar error.

In `unsafe`, the call hands back a pending promise and the `try` block ends normally. The failure happens 50 ms later, when nobody is listening. This is an **unhandled rejection**, and Node 15 and later end the program for it by default.

| Written inside `try` | Does this `catch` see the failure? |
| --- | --- |
| `await weigh("x")` | Yes |
| `return await weigh("x")` | Yes |
| `return weigh("x")` | No. The caller receives the rejected promise |
| `weigh("x")` | No. It is unhandled unless something else handles it |

Inside a `catch`, choose on purpose: recover with a fallback value, or add context and `throw` again. An empty `catch` hides the failure.

#### Part 3: Sequential vs concurrent awaits

**Sequential** means the next operation starts after the previous one finishes. **Concurrent** means their waiting periods overlap. A **waterfall** is a sequential chain that includes steps that did not need to wait for each other.

The procedure:

1. List the operations and their durations.
2. For each one, ask: "Does it need an earlier result to *start*?"
3. Keep dependent steps in order. Start independent chains together.
4. Use `Promise.all` to wait for them. It takes a list of promises and fulfills with their values **in list order**.
5. Decide what a failure should do.
6. Predict latency: add durations along each chain, then take the longest chain.

```js
// receipt.mjs
import { sleep } from "./sleep.mjs";

async function getCustomer() { await sleep(100); return "Mia"; }
async function getDiscount(name) { await sleep(200); return `10% for ${name}`; }
async function getStock() { await sleep(250); return "3 left"; }

// BEFORE: a waterfall
async function waterfall() {
  const customer = await getCustomer();
  const discount = await getDiscount(customer); // truly needs customer
  const stock = await getStock();               // needs nothing above
  return `${discount}; ${stock}`;
}

// AFTER: the dependent pair becomes one chain
async function discountChain() {
  const customer = await getCustomer();
  return getDiscount(customer);
}

async function concurrent() {
  try {
    const [discount, stock] = await Promise.all([
      discountChain(), // called now, so it starts now
      getStock(),      // also starts now
    ]);
    return `${discount}; ${stock}`;
  } catch (err) {
    // add context, and keep the original error attached as `cause`
    throw new Error("receipt failed", { cause: err });
  }
}

for (const build of [waterfall, concurrent]) {
  const start = performance.now(); // ms clock built into Node
  const text = await build();
  console.log(build.name, Math.round(performance.now() - start), "ms:", text);
}
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 255" role="img" font-family="sans-serif" font-size="13">  
<title>Waterfall versus concurrent timeline (svg_diagram)</title>  
<rect width="720" height="255" fill="`#ffffff`" />  
<g fill="`#111111`">  
<text x="10" y="22" font-weight="bold">Waterfall: 550 ms</text>  
<text x="10" y="49">customer</text><text x="10" y="73">discount</text><text x="10" y="97">stock</text>  
<text x="10" y="132" font-weight="bold">Concurrent: 300 ms</text>  
<text x="10" y="159">customer</text><text x="10" y="183">discount</text><text x="10" y="207">stock</text>  
</g>  
<g fill="`#2b6cb0`">  
<rect x="120" y="35" width="100" height="18" /><rect x="120" y="145" width="100" height="18" />  
</g>  
<g fill="`#805ad5`">  
<rect x="220" y="59" width="200" height="18" /><rect x="220" y="169" width="200" height="18" />  
</g>  
<g fill="`#c05621`">  
<rect x="420" y="83" width="250" height="18" /><rect x="120" y="193" width="250" height="18" />  
</g>  
<g stroke="`#555555`" stroke-dasharray="4 3">  
<line x1="670" y1="30" x2="670" y2="225" /><line x1="420" y1="140" x2="420" y2="225" />  
</g>  
<line x1="120" y1="225" x2="690" y2="225" stroke="`#111111`" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="120" y="244">0</text><text x="220" y="244">100</text><text x="320" y="244">200</text><text x="420" y="244">300</text><text x="520" y="244">400</text><text x="620" y="244">500</text><text x="670" y="244">550</text>  
</g>  
</svg>

Why this works: an operation starts when its function is **called**, not when it is awaited. Calling both before waiting lets their timers run together. Latency drops from $100 + 200 + 250 = 550$ ms to $\max(100 + 200,\ 250) = 300$ ms.

#### Part 4: Interleaving

**Interleaving** means that independent async operations take turns: part of one runs, then part of another, then the first again. (Here "operation" means a job such as one booking, not a single entry in the task queue.)

Run-to-completion still holds. No other JavaScript can cut into a stretch of code that has no `await`. At an `await`, however, other code can run and change shared state.

A **race condition** is a bug where the result depends on how those turns happen to be ordered. Here is the entry prediction as a timeline:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 210" role="img" font-family="sans-serif" font-size="13">  
<title>Two bookings interleaving across await (svg_diagram)</title>  
<rect width="720" height="210" fill="`#ffffff`" />  
<g fill="`#111111`">  
<text x="10" y="55">Ana</text><text x="10" y="110">Ben</text><text x="10" y="165">seats</text>  
<text x="100" y="22">about 0 ms</text><text x="470" y="22">about 100 ms</text><text x="570" y="200">time (not to scale)</text>  
</g>  
<g fill="`#bee3f8`" stroke="`#2b6cb0`">  
<rect x="100" y="38" width="70" height="26" /><rect x="180" y="93" width="70" height="26" />  
</g>  
<g fill="`#fed7d7`" stroke="`#c53030`">  
<rect x="470" y="38" width="70" height="26" /><rect x="550" y="93" width="70" height="26" />  
</g>  
<g stroke="`#555555`" stroke-dasharray="6 4">  
<line x1="170" y1="51" x2="470" y2="51" /><line x1="250" y1="106" x2="550" y2="106" />  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="135" y="56">sees 1</text><text x="215" y="111">sees 1</text><text x="505" y="56">1 → 0</text><text x="585" y="111">0 → -1</text>  
<text x="320" y="44">suspended</text><text x="400" y="99">suspended</text>  
<text x="300" y="165">1</text><text x="545" y="165">0</text><text x="650" y="165">-1</text>  
</g>  
<g stroke="`#111111`">  
<line x1="100" y1="175" x2="505" y2="175" /><line x1="505" y1="175" x2="505" y2="150" /><line x1="505" y1="150" x2="585" y2="150" /><line x1="585" y1="150" x2="585" y2="175" /><line x1="585" y1="175" x2="690" y2="175" />  
</g>  
</svg>

**Misconception: "Single-threaded code cannot have race conditions."** *Single-threaded* means one piece of JavaScript runs at a time. It does not mean one operation finishes before another begins. Ana's check and Ana's update are separated by an `await`, so her check can be out of date when she acts on it.

**The fix:** check and claim in one stretch with no `await`, then give the claim back if the later step fails.

```js
// booking.mjs
export function createBooking(initialSeats) {
  let seats = initialSeats; // shared state, kept private by a closure

  return {
    async book(name, charge) {
      if (seats === 0) return `${name}: sold out`;
      seats -= 1;           // claim: no await since the check
      try {
        await charge();
        return `${name}: booked`;
      } catch (err) {
        seats += 1;         // undo the claim
        return `${name}: payment failed`;
      }
    },
    seats: () => seats,
  };
}
```

As in ch00.it05, turn the prediction into an executable check. Run this with `node booking.test.mjs`.

```js
// booking.test.mjs
import test from "node:test";
import assert from "node:assert/strict";
import { sleep } from "./sleep.mjs";
import { createBooking } from "./booking.mjs";

test("two buyers, one seat: only one gets it", async () => {
  const shop = createBooking(1);
  const charge = () => sleep(10);
  const results = await Promise.all([
    shop.book("Ana", charge),
    shop.book("Ben", charge),
  ]);
  assert.deepEqual(results, ["Ana: booked", "Ben: sold out"]);
  assert.equal(shop.seats(), 0);
});
```

This design has a cost. If Ana's payment fails, Ben has already been told "sold out", although the seat comes back.

**A hidden version of the same bug:** `total += await getAmount()` reads the old `total` *before* suspending. Write `const amount = await getAmount();` and then `total += amount;`.

### Faded Example

> [!question] Fill the blanks, part A: remove the waterfall  
> The three steps need nothing from each other. Fill in every `____`, then predict the latency before and after.
>
> 
>
```js
import { sleep } from "./sleep.mjs";

async function findBox()    { await sleep(200); return "box"; }
async function printLabel() { await sleep(300); return "label"; }
async function pickItem()   { await sleep(100); return "mug"; }

async function packOrder() {
  ____ {
    const [box, label, item] = ____ Promise.all([ ____, ____, ____ ]);
    return `${item} in ${box} with ${label}`;
  } catch (err) {
    console.log("packing failed:", ____);
    return null;
  }
}

console.log(await packOrder());
```

> [!check]- Answer & Why  
> The blanks are `try`, `await`, `findBox()`, `printLabel()`, `pickItem()`, and `err.message`.
>
> - The parentheses matter. `findBox()` starts the work and gives a promise. `findBox` without them is only the function itself.
> - `await` must be inside `try`, so that a rejection is thrown where `catch` can see it.
> - The list order matches the names on the left, whichever step finishes first.
> - Latency goes from $200 + 300 + 100 = 600$ ms to $\max(200, 300, 100) = 300$ ms.

> [!question] Fill the blanks, part B: protect the balance  
> Fill in the two missing lines so that two purchases cannot spend the same money. Then predict the output.
>
> 
>
```js
import { sleep } from "./sleep.mjs";

let balance = 100;

async function spend(cost) {
  if (balance < cost) return "declined";
  // ____ (line 1)
  try {
    await sleep(50); // ask the payment machine
    return "paid";
  } catch (err) {
    // ____ (line 2)
    return "failed";
  }
}

const results = await Promise.all([spend(80), spend(80)]);
console.log(results, balance);
```

> [!check]- Answer & Why  
> Line 1 is `balance -= cost;` and line 2 is `balance += cost;`.
>
> Output: `[ 'paid', 'declined' ] 20`
>
> The first call checks and subtracts before it suspends, so the second call sees 20. If you subtract *after* the `await`, both calls see 100 and the balance ends at -60. Line 2 refunds the claim when the payment step fails.

### Boundary Conditions & Failure Modes

**1. `Promise.all` fails fast but cancels nothing.** It rejects as soon as any input rejects. The other operations keep running and can still change things.

```js
// failfast.mjs
import { sleep } from "./sleep.mjs";

async function fail() { await sleep(100); throw new Error("no paper"); }
async function send() { await sleep(300); console.log("parcel sent anyway"); }

try {
  await Promise.all([fail(), send()]);
} catch (err) {
  console.log("caught:", err.message); // about 100 ms
}
// "parcel sent anyway" still prints at about 300 ms
```

If one step must not happen when another fails, make them sequential.

**2. You need every outcome.** `Promise.allSettled` waits for all inputs. Each result is either `{ status: "fulfilled", value }` or `{ status: "rejected", reason }`. Check each `status`, because `allSettled` does not reject just because an input did.

**3. Starting now and awaiting later can crash.**

```js
const slow = sleep(300);
const bad = fail();   // rejects at 100 ms
await slow;           // nothing is handling `bad` yet
await bad;            // too late
```

A surrounding `try/catch` does not save this. `Promise.all([slow, bad])` does, because it attaches handling to every input immediately.

**4. Loops change the timeline.**

| Code shape | Behaviour |
| --- | --- |
| `for (const x of list) { await work(x); }` | One at a time |
| `await Promise.all(list.map((x) => work(x)))` | All started together |
| `list.forEach(async (x) => { await work(x); })` | Starts all but waits for none, because `forEach` ignores the returned promises |

Starting thousands of operations at once can overload whatever does the work. In that case, process smaller groups one group after another.

**5. Overlap helps waiting, not calculating.** A long calculation loop inside an `async` function still occupies the call stack. `Promise.all` does not make two such loops run at the same time in ordinary JavaScript code like this.

**6. The claim-first fix protects only one running program.** It works because the check and the change happen in that program's own memory. If two running copies share data kept somewhere else, it is not enough.

**7. Sequential is sometimes correct.** Keep the order when a step needs an earlier result, or when an effect must happen only after an earlier success.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: plan the trip
>
> 
>
```js
import { sleep } from "./sleep.mjs";

async function step(ms, value) { await sleep(ms); return value; }

const checkPassport = () => step(100, "passport ok");
const checkVisa = (passport) => step(300, "visa ok");
const findHotel = () => step(200, "hotel");
const bookTaxi = (hotel) => step(100, `taxi to ${hotel}`);

async function planTrip() {
  const passport = await checkPassport();
  const visa = await checkVisa(passport);
  const hotel = await findHotel();
  const taxi = await bookTaxi(hotel);
  return [visa, taxi];
}
```
>
> 1. What is the current latency?
> 2. Draw a timeline for the fastest correct version.
> 3. Rewrite `planTrip` so that any failure returns `"trip not ready"`.
> 4. In your version, suppose `findHotel` rejects after 200 ms. When does `planTrip` return, and what happens to the visa check?

> [!check]- Answer & Why  
> **1.** $100 + 300 + 200 + 100 = 700$ ms.
>
> **2.** There are two independent chains:
>
> 
>
```text
ms        0       100       200       300       400
travel    [passport][----------- visa ------------]
stay      [------ hotel -----][ taxi ]
```
>
> **3.**
>
> 
>
```js
async function travel() {
  const passport = await checkPassport();
  return checkVisa(passport);
}

async function stay() {
  const hotel = await findHotel();
  return bookTaxi(hotel);
}

async function planTrip() {
  try {
    return await Promise.all([travel(), stay()]);
  } catch (err) {
    return "trip not ready";
  }
}
```
>
> The latency is $\max(100 + 300,\ 200 + 100) = 400$ ms. Each dependency stays inside its chain. `return await` is needed, because a plain `return` would let the rejection skip this `catch`.
>
> **4.** It returns at about 200 ms. The visa check, started at 100 ms, is not cancelled. It finishes at about 400 ms and its result is ignored.

> [!question] Transfer: load the settings once  
> This function is meant to load settings one time and reuse them.
>
> 
>
```js
import { sleep } from "./sleep.mjs";

async function loadSettings() {
  console.log("loading");
  await sleep(100);
  return { theme: "dark" };
}

let settings = null;

async function getSettings() {
  if (settings === null) {
    settings = await loadSettings();
  }
  return settings;
}

await Promise.all([getSettings(), getSettings(), getSettings()]);
```
>
> How many times does `loading` print? Explain why, then fix it so it prints once and a failed load can be retried later.

> [!check]- Answer & Why  
> It prints **three times**. All three calls find `settings === null` before any load has finished.
>
> The fix is to remember the **promise**, which exists immediately, instead of the value, which arrives later.
>
> 
>
```js
let pending = null;

async function loadOrReset() {
  try {
    return await loadSettings();
  } catch (err) {
    pending = null; // allow a later retry
    throw err;      // still tell the current callers
  }
}

function getSettings() {
  if (pending === null) {
    pending = loadOrReset(); // check and claim, no await between
  }
  return pending;
}
```
>
> The first call stores the promise before anyone else can run, so later calls share it. Without the reset, one failure would be remembered and returned forever.

### Retention Anchors

**Decision triggers**

| When you see | Ask or do |
| --- | --- |
| Two `await` lines in a row | Does the second need the first result, or its success? If neither, overlap them |
| `await` between reading and writing shared data | What could change during the gap? |
| `try` around an async call | Is there an `await` inside the `try`? |
| `Promise.all` with effects | Is it acceptable for the others to continue after one fails? |

**Invariants**

- `await` suspends the current function or module, not the whole program.
- Calling starts the work. Awaiting waits for its result.
- A stretch with no `await` is not interrupted by other JavaScript in the same program.
- Across any `await`, shared state may have changed.
- Latency is the longest dependency chain, when independent chains start together.

**Error traps**

- A missing `await` lets a failure escape your `catch`.
- `Promise.all` is not a cancel button.
- `forEach` with an `async` callback does not wait.
- `x += await y` uses the old `x`.
- "One thread" does not mean "no race conditions".
