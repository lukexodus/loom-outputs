## Async I: Call Stack, Event Loop, and Promises

### Advance Organizer

**Where this fits.** You can already run a file with Node.js, pass functions as values, and rely on closures. A **closure** is a function that keeps access to the variables around the place where it was created. This unit answers the next question: when you hand a function to someone else to call, **when does it run?**

**The problem it solves.** A web server is a long-running program that serves many users. If you cannot predict execution order, you cannot explain why output appears "out of order", or why one slow function makes every user wait.

| You already know | This unit adds | The next unit builds on it |
| --- | --- | --- |
| Calls, returns, stack traces | The call stack and run-to-completion | `async`/`await` |
| Functions passed as values | Task and microtask queues | Handling failure |
| Closures | Promise states | How separate pieces of work overlap |

A **runtime** is the program that runs your JavaScript and supplies extra tools such as timers. Here the runtime is Node.js. The outputs in this unit come from runs on Node.js v22.24.0, and your millisecond numbers will differ slightly.

> [!question] Entry Prediction  
> `setTimeout(f, 0)` asks Node to call `f` after 0 milliseconds (ms, thousandths of a second). `Promise.resolve().then(g)` asks for `g` to be called by way of a *promise*, explained below. Write the four letters in the order you expect.
>
> 
>
```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
```

> [!check]- Answer & Why  
> **A, D, C, B.**  
> `A` and `D` are ordinary lines, so they run first, top to bottom. The two functions are only set aside for later. `C` waits in a higher-priority line than `B`, even though `B` was set aside first. If you guessed `A B C D`, you assumed that written order is running order. The rest of this unit replaces that assumption.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One worker, one pile of unfinished calls

A **thread** is a single worker that executes one instruction at a time. Your JavaScript runs on one **main thread**.

To remember where it is, the thread keeps the **call stack**: a pile of the calls that have started but not finished. Calling a function puts an entry on top. Returning removes it. You have seen this pile before, because a stack trace is a printout of it.

```js
function addTax(price) {
  console.log("in addTax");
  return price * 1.12;
}
function printBill(price) {
  console.log("in printBill");
  const total = addTax(price);
  console.log("total", total.toFixed(2));
}
console.log("start");
printBill(100);
console.log("end");
```

| Moment | Call stack (bottom → top) | Printed |
| --- | --- | --- |
| File begins | script | `start` |
| `printBill(100)` is called | script → printBill | `in printBill` |
| `addTax(price)` is called | script → printBill → addTax | `in addTax` |
| `addTax` returns | script → printBill | `total 112.00` |
| `printBill` returns | script | `end` |
| File ends | *(empty)* |  |

Code that runs directly like this, each line finishing before the next starts, is called **synchronous**.

**Run-to-completion** means that once a piece of your JavaScript starts, the thread finishes it (until the stack is empty) before starting any other queued piece. Nothing cuts in halfway.

#### Step 2: Setting work aside

A **callback** is a function you pass to other code so that it can call it. `setTimeout(callback, delay)` hands the callback to Node and returns at once. Node keeps track of the time *outside* your call stack.

When the delay has passed, Node does **not** push the callback onto the stack. It places it in a **queue**, a waiting line where the first in is the first out.

There are two lines that matter here:

| Queue | What goes in it (in this unit) | When it is served |
| --- | --- | --- |
| **Microtask queue** | `.then` callbacks | As soon as the stack is empty, **all of them** |
| **Task queue** | `setTimeout` callbacks | Only when the microtask queue is empty, **one at a time** |

The **event loop** is the runtime's repeating cycle that moves the next waiting callback onto the empty stack.

```mermaid
flowchart TD
    RUN["Run what is on the call stack until it is empty"] --> Q1{"Any microtask waiting?"}
    Q1 -- "yes: take the oldest" --> RUN
    Q1 -- "no" --> Q2{"Any task ready?"}
    Q2 -- "yes: take only one, the oldest" --> RUN
    Q2 -- "no, but a timer is pending" --> WAIT["Wait for it"]
    WAIT --> Q2
    Q2 -- "nothing left at all" --> EXIT["Program ends"]
```

The first thing on the stack is your file itself. So the whole script finishes before any queued callback gets a turn.

#### Step 3: What a promise is

A **promise** is an object that stands for a result that may not exist yet, like a numbered ticket at a food counter. It is always in one of three **states**:

| State | Meaning | Ticket analogy |
| --- | --- | --- |
| **pending** | No outcome yet | Food is being cooked |
| **fulfilled** | Succeeded, and holds a value | Food is ready |
| **rejected** | Failed, and holds a reason | Order cannot be made |

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> fulfilled: success with a value
    pending --> rejected: failure with a reason
```

A promise that is fulfilled or rejected is **settled**. No arrow leaves either state, so a settled promise never changes again. Handling the rejected state belongs to the next unit.

```js
const order = new Promise((resolve) => {
  console.log("executor runs now");
  setTimeout(() => resolve("noodles"), 10);
});
console.log(order);
order.then((food) => {
  console.log("got", food);
  console.log(order);
});
console.log("script done");
```

```text
executor runs now
Promise { <pending> }
script done
got noodles
Promise { 'noodles' }
```

Read it in four parts:

1. The function given to `new Promise` is called the **executor**. It runs **immediately**, on the current stack.
2. `resolve` is a function the promise hands you. Calling it with an ordinary value (not another promise) fulfills the promise.
3. `.then(callback)` registers what to do once fulfilled. It does not run the callback now.
4. When the promise is fulfilled, the registered callback joins the **microtask queue**. It receives the value as its parameter.

`Promise.resolve()` is a shortcut that creates a promise that is already fulfilled. Its `.then` callback joins the microtask queue right away, but still waits for the stack to empty.

#### Step 4: Worked example

```js
console.log("start");
setTimeout(() => console.log("timer"), 0);
Promise.resolve()
  .then(() => console.log("then-1"))
  .then(() => console.log("then-2"));
console.log("end");
```

One new fact is needed: each `.then` returns a **new** promise. That new promise stays pending until the callback before it has finished. So `then-2` cannot be queued until `then-1` has run.

| # | Running now | Microtasks waiting | Tasks waiting | Printed | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | script |  |  | `start` | Ordinary line |
| 2 | script |  | timer |  | `setTimeout` hands off the callback |
| 3 | script | then-1 | timer |  | First promise is already fulfilled. `then-2` is registered on a still-pending promise |
| 4 | script | then-1 | timer | `end` | The script must finish first |
| 5 | then-1 |  | timer | `then-1` | Stack emptied, so microtasks go first |
| 6 | then-2 |  | timer | `then-2` | Finishing `then-1` queued `then-2`. The queue must be fully emptied |
| 7 | timer |  |  | `timer` | No microtasks remain, so one task runs |

#### Step 5: Faded example

> [!question] Complete the trace  
> Rows 1 and 2 are done for you. Continue until both queues are empty, then write the full output.
>
> 
>
```js
setTimeout(() => {
  console.log("T");
  Promise.resolve().then(() => console.log("P"));
}, 0);
setTimeout(() => console.log("U"), 0);
Promise.resolve().then(() => console.log("Q"));
console.log("S");
```
>
| # | Running now | Microtasks waiting | Tasks waiting | Printed |
| --- | --- | --- | --- | --- |
| 1 | script | Q | T-callback, U-callback | `S` |
| 2 | Q |  | T-callback, U-callback | `Q` |
| 3 | ? | ? | ? | ? |
| 4 | ? | ? | ? | ? |
| 5 | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| # | Running now | Microtasks waiting | Tasks waiting | Printed |
| --- | --- | --- | --- | --- |
| 3 | T-callback | P | U-callback | `T` |
| 4 | P |  | U-callback | `P` |
| 5 | U-callback |  |  | `U` |
>
> **Output: S, Q, T, P, U.**  
> The key is row 4. `U` was queued long before `P` existed, yet `P` runs first. After **each single task**, the event loop empties the microtask queue before taking another task.

#### The invariant (the rule that always holds in this model)

To write the output order of any such program:

1. Run the current code to the end. Queue callbacks as you meet them, but do not run them.
2. Run **every** microtask, oldest first, including any added along the way.
3. Run **one** task, the oldest ready one.
4. Go back to step 2. Stop when nothing is left.

---

### First-Principles Mechanism & Misconceptions

#### Why it works this way

There is one stack, and a queued callback can start only when that stack is empty. This has a benefit and a cost.

- **Benefit:** while your function is running, no other callback on this thread can change your variables halfway through.
- **Cost:** while your function is running, no other callback can start at all.

Microtasks go first so that follow-up steps to a result can finish before the runtime moves on to the next separate task.

#### Misconception 1: "`setTimeout` with 0 ms runs the callback immediately"

> [!question] Predict  
> The `while` line keeps the thread busy until 2000 ms have passed. What prints, and roughly what number appears?
>
> 
>
```js
const start = Date.now();   // current time in ms
setTimeout(() => console.log("timer ran after", Date.now() - start, "ms"), 0);
while (Date.now() - start < 2000) {}
console.log("loop finished");
```

> [!check]- Answer & Why  
> **Refute.** The run printed:
>
> 
>
```text
loop finished
timer ran after 2004 ms
```
>
> The timer was due almost at once, but the script was still on the stack.
>
> **Repair.** The delay is the **earliest** time the callback may run, not a promised time. It runs once the delay has passed **and** the stack and microtask queue are clear and its turn has come. (Node also treats a 0 ms delay as 1 ms.)

#### Misconception 2: "Promises run your functions in parallel"

**Parallel** means two pieces of work progressing at the same instant.

> [!question] Predict  
> `busy` keeps the thread computing for 1000 ms. At about what times do `first` and `second` finish?
>
> 
>
```js
const start = Date.now();
function busy(label) {
  const began = Date.now();
  while (Date.now() - began < 1000) {}
  console.log(label, "done at", Date.now() - start, "ms");
}
Promise.resolve().then(() => busy("first"));
Promise.resolve().then(() => busy("second"));
console.log("both scheduled at", Date.now() - start, "ms");
```

> [!check]- Answer & Why  
> **Refute.** The run printed:
>
> 
>
```text
both scheduled at 0 ms
first done at 1005 ms
second done at 2005 ms
```
>
> Parallel work would have finished both at about 1000 ms. The total was about 2000 ms.
>
> **Repair.** A promise changes **when** your callback runs, not **who** runs it. Both callbacks use the same main thread, one after the other.

#### Boundary: one slow function stalls everyone

A **process** is one running copy of a program. A **request** is one user's ask to your server. In this sketch, two timers stand in for two users arriving 10 ms apart.

```js
const start = Date.now();
function buildReport() {
  const began = Date.now();
  while (Date.now() - began < 3000) {}
  console.log("user A: report ready at", Date.now() - start, "ms");
}
function sayHello() {
  console.log("user B: hello sent at", Date.now() - start, "ms");
}
setTimeout(buildReport, 10);
setTimeout(sayHello, 20);
```

```text
user A: report ready at 3011 ms
user B: hello sent at 3017 ms
```

User B needed almost no work but waited about 3 seconds. A **CPU-heavy** function (one that spends a long time computing) stalls every request handled by that process.

**Where this model applies, and where it stops:**

| Situation | What holds |
| --- | --- |
| *Waiting* on a timer | The stack is free, so other callbacks can run |
| *Computing* in your JavaScript | The stack is occupied, so everything else on this thread waits |
| The runtime's own internals | Node can do some work outside your main thread. Your callbacks still run on it one at a time |
| Worker threads, or several processes | Extra stacks exist, so parallel JavaScript is possible. You must set this up deliberately; promises do not do it |
| `process.nextTick`, `setImmediate` | Node-specific scheduling tools with their own ordering rules, not covered by the two-queue model |

---

### Contrasting Cases

In each column, `f` is a function you hand to something else.

|  | Case A: timer | Case B: `.then` | Case C: executor | Non-example: `map` |
| --- | --- | --- | --- | --- |
| Code | `setTimeout(f, 0)` | `Promise.resolve().then(f)` | `new Promise(f)` | `[1, 2].map(f)` |
| Where `f` goes | Task queue | Microtask queue | Called now | Called now, once per item |
| Runs before your next line? | No | No | **Yes** | **Yes** |

The non-example matters: **passing a function does not by itself mean "later"**. The thing receiving it decides.

> [!question] Predict both outputs
>
> 
>
```js
// Program 1
[1, 2].map((n) => console.log("item", n));
console.log("after");
```
>
> 
>
```js
// Program 2
setTimeout(() => console.log("slow"), 50);
setTimeout(() => console.log("fast"), 0);
console.log("script");
```

> [!check]- Answer & Why  
> **Program 1:** `item 1`, `item 2`, `after`. `map` calls its function directly on the current stack. No queue is involved.
>
> **Program 2:** `script`, `fast`, `slow`. The script finishes first. The `fast` timer becomes ready earlier, so it enters the task queue first, even though it was written second.

---

### Exit Check (Unassisted Production)

Write every answer before opening any key, without running the code and without scrolling up.

> [!question] 1. Mechanism recall  
> (a) The call stack has just become empty. Say what runs next, covering both queues.  
> (b) Name the three promise states. Which changes are possible?

> [!check]- Answer & Why  
> (a) Every microtask runs, oldest first, including newly added ones. Then one task runs. Then the microtasks are checked again. This is why a `.then` callback beats a timer that was set earlier.  
> (b) Pending, fulfilled, rejected. The only changes are pending → fulfilled and pending → rejected. A settled promise keeps its outcome, so later `.then` callbacks see the same result.

> [!question] 2. Discrimination  
> Write the output. Then say what would happen if the `if` condition were removed, so `again` always re-queued itself.
>
> 
>
```js
let n = 0;
setTimeout(() => console.log("timer, n =", n), 0);
function again() {
  n = n + 1;
  if (n < 3) Promise.resolve().then(again);
}
Promise.resolve().then(again);
console.log("script, n =", n);
```

> [!check]- Answer & Why
>
> 
>
```text
script, n = 0
timer, n = 3
```
>
> Each run of `again` adds another microtask, and the queue must be empty before any task runs. So all three runs happen before the timer. Without the condition, the queue never empties and the timer **never** runs. Microtasks are not "background work"; they can block tasks.

> [!question] 3. Spiral link: closures  
> Write the exact output.
>
> 
>
```js
let stock = 5;
console.log("open", stock);
setTimeout(() => {
  console.log("timer", stock);
}, 0);
const p = new Promise((resolve) => {
  console.log("executor", stock);
  resolve(stock);
});
p.then((seen) => {
  stock = stock - 2;
  console.log("then", seen, stock);
});
stock = 10;
console.log("close", stock);
```

> [!check]- Answer & Why
>
> 
>
```text
open 5
executor 5
close 10
then 5 8
timer 8
```
>
> - The executor runs immediately, so it prints before `close`.
> - `resolve(stock)` passed the **number 5**, a primitive copy. So `seen` stays 5.
> - The callbacks close over the **variable** `stock`, not a snapshot of it. They read its value when they run: the microtask sees 10 and changes it to 8, and the timer then sees 8.

> [!question] 4. Novel transfer: errors  
> What happens when this runs? Explain using the call stack.
>
> 
>
```js
try {
  setTimeout(() => {
    throw new Error("boom");
  }, 0);
  console.log("inside try");
} catch (error) {
  console.log("caught", error.message);
}
console.log("after try");
```

> [!check]- Answer & Why  
> It prints `inside try`, then `after try`, then the program **crashes** with an uncaught `Error: boom`. `caught` never prints.
>
> `try/catch` catches errors thrown while the `try` block is still in progress. `setTimeout` returned normally, the block ended, and the script finished. The callback ran later on a fresh stack that did not contain that `try`. To catch the error, put the `try/catch` **inside** the callback.

> [!question] 5. Novel transfer: a server  
> One process must build reports for three users who all arrive at time 0. Each report takes 2 seconds of computing. A fourth user, queued behind them, needs a greeting that takes almost no time.  
> (a) When does each of the four finish?  
> (b) A teammate wraps each report in `Promise.resolve().then(...)`. What improves?

> [!check]- Answer & Why  
> (a) The reports finish at about **2 s, 4 s, and 6 s**. The greeting finishes at about **6 s**. One thread runs each report to completion before the next begins.  
> (b) **Nothing improves.** The same 6 seconds of computing still runs on the same thread. It can even be worse for other work: the three reports would now be microtasks, so ready tasks must wait for all of them.

---

### Retention Anchors

**Primitives**

- **Call stack:** the unfinished calls. One main thread has one.
- **Run-to-completion:** current code finishes before any queued callback starts.
- **Microtask queue:** `.then` callbacks. Emptied completely.
- **Task queue:** timer callbacks. One per turn.
- **Promise:** pending → fulfilled or rejected, once.

**Causal edges**

- Script ends → all microtasks → one task → all microtasks → next task.
- `new Promise(f)` → `f` runs **now**.
- Promise fulfilled → its `.then` callback is **queued**, not called.
- Long computation → stack stays occupied → every other request in the process waits.

**Refuted misconceptions**

- ~~0 ms means immediately.~~ A delay is a minimum, and the callback still waits its turn.
- ~~Promises run functions in parallel.~~ They schedule callbacks on the same thread.
