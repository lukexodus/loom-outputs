## Typing Functions and Async Results

### Advance Organizer

**Where you are.** You can describe strings, numbers, and objects as types, meaning *sets of allowed values*. This unit does the same for **functions** and for **results that arrive later**.

**What you bring:**

- **Structural typing** (ch01.it03): TypeScript judges compatibility by a value's shape, not by the name of its type.
- **`async`/`await`** (ch00.it08): `await` pauses the surrounding `async` function until a Promise fulfills or rejects.

**The problem this solves.** A web server constantly hands functions to other code ("when the payment finishes, run this") and waits for slow work such as database queries. If those handoffs are described wrongly, the wrong value reaches the wrong code while your app is running.

**Terms used here:**

| Term | Plain meaning |
| --- | --- |
| **callback** | A function you pass to other code so that it can call it |
| **caller** | The code that does the calling |
| **parameter** | A named input that a function declares |
| **argument** | The actual value sent in during a call |
| **compiles** | Here: `tsc` reports no type error |

> [!question] Entry Prediction  
> Under strict mode, which of `a`, `b`, and `total` compile? Write down your guess and one reason for each.
>
> 
>
```ts
type Notify = (userId: string, attempt: number) => void;

const a: Notify = (userId: string) => { console.log(userId); };
const b: Notify = (userId: string, attempt: number, channel: string) => {};

async function getTotal(): Promise<number> { return 1200; }
const total: number = getTotal();
```

> [!check]- Answer & Why
>
> - `a` **compiles**. The caller sends two arguments, and the function simply ignores the second.
> - `b` **fails**. It requires a third input that a `Notify` caller never sends.
> - `total` **fails**. Calling an `async` function gives you a Promise immediately, not the number inside it.

---

### Concrete-to-Abstract Model

#### Step 1: A concrete case

A receipt builder lets you choose how each line is formatted.

```ts
type LineFormatter = (cents: number, position: number) => string;

function buildReceipt(prices: number[], format: LineFormatter): string[] {
  return prices.map((cents, index) => format(cents, index + 1));
}

const numbered: LineFormatter = (cents, position) => `${position}. ${cents} cents`;

console.log(buildReceipt([500, 250], numbered));
// [ '1. 500 cents', '2. 250 cents' ]
```

(`number[]` means "a list of numbers".)

| Call made by `buildReceipt` | `cents` | `position` | Result sent back |
| --- | --- | --- | --- |
| first | 500 | 1 | `"1. 500 cents"` |
| second | 250 | 2 | `"2. 250 cents"` |

Notice that `buildReceipt` decides **what goes in**. The callback decides **what comes out**.

#### Step 2: Read the function type expression

A **function type expression** is a type that describes how a function can be called:

```ts
(cents: number, position: number) => string
// inputs, each with a name and type  => output type
```

- To the left of `=>` are the parameters. To the right is the return type.
- Parameter names are required in the type, but your function may use different names. Position is what matters.
- In a **type**, `=>` means "returns this type". In a **value**, `=>` introduces the function body.
- Because `numbered` has a declared type, TypeScript can infer `cents` and `position` without annotations.

As a set: `LineFormatter` is the set of all functions that are safe to call this way.

#### Step 3: Follow the values

```mermaid
flowchart LR
  subgraph IN["Input: the callback may accept MORE"]
    S["Caller sends<br/>string"] -->|argument| A["Callback accepts<br/>string | number"]
  end
  subgraph OUT["Output: the callback may return LESS"]
    R["Callback returns<br/>'open'"] -->|result| E["Caller handles<br/>'open' | 'closed'"]
  end
```

#### Step 4: The invariant

An **invariant** is a rule that stays true in every case. Here it is:

> **Along every arrow, everything the sender may send must be something the receiver can accept.**

This is your "assignability as subset" rule, applied once per direction. For inputs the caller is the sender. For outputs the callback is the sender.

**Callback compatibility** (whether one function can be used where another function type is expected) follows from it:

| What is checked | The callback may… | The callback may not… |
| --- | --- | --- |
| Number of parameters | declare the same or fewer | require more |
| Parameter type | accept the same or a wider set | accept only a narrower set |
| Return type | return the same or a narrower set | return something outside the set |

```ts
type OnId = (id: string) => void;
const wider: OnId = (id: string | number) => {};  // compiles
const narrower: OnId = (id: "admin") => {};       // error TS2322: not assignable

type GetState = () => "open" | "closed";
const inside: GetState = () => "open";            // compiles
const outside: GetState = () => "paused";         // error TS2322
```

**One special return type: `void`.** In a function type, `=> void` means "the caller will ignore whatever comes back". So a callback that returns a value still fits:

```ts
const seen: string[] = [];
const record: (id: string) => void = (id) => seen.push(id); // compiles, although push returns a number
```

This relaxation is about fitting a function into a *function type*. A function that you directly declare as `function f(): void` still cannot `return 42`.

#### Step 5: `Promise<T>` results

An `async` function always hands its caller a **Promise**. The type `Promise<number>` reads as "a Promise that, *if it fulfills*, delivers a number". The `T` in `Promise<T>` is a blank that you fill with a concrete type, such as `Promise<string>`.

```mermaid
sequenceDiagram
  participant C as Caller
  participant F as async getTotal
  C->>F: call getTotal()
  F-->>C: a Promise of a number (right away)
  Note over C: await pauses the caller's async function here
  alt Promise fulfills
    F-->>C: await produces a number
  else Promise rejects
    F-->>C: await throws the error
  end
```

| Expression | Type |
| --- | --- |
| `getTotal` | `() => Promise<number>` |
| `getTotal()` | `Promise<number>` |
| `await getTotal()` | `number` |

Two consequences:

- An `async` function annotated `: number` is an error (TS1064). Write `: Promise<number>`.
- The type describes only the success value. It does **not** say whether, or why, the Promise might reject. You still need rejection handling.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: from a spec to types

**Spec.** Charge a list of orders one at a time. `charge` receives an order id (text) and an amount in cents, works asynchronously, and produces a receipt code (text). After each charge, `onCharged` receives the receipt, and its result is ignored. The whole operation produces the total cents charged.

```ts
type Order = { id: string; cents: number };
type Charge = (orderId: string, cents: number) => Promise<string>;   // ①
type OnCharged = (receipt: string) => void;                          // ②

async function chargeAll(
  orders: Order[],
  charge: Charge,
  onCharged: OnCharged,
): Promise<number> {                                                 // ③
  let total = 0;
  for (const order of orders) {
    const receipt = await charge(order.id, order.cents);             // ④
    onCharged(receipt);
    total = total + order.cents;
  }
  return total;
}

const receipts: string[] = [];
const fakeCharge: Charge = async (orderId) => `R-${orderId}`;        // ⑤
const remember: OnCharged = (receipt) => receipts.push(receipt);     // ⑥

async function main(): Promise<void> {
  const total = await chargeAll(
    [{ id: "a1", cents: 500 }, { id: "b2", cents: 250 }],
    fakeCharge,
    remember,
  );
  console.log(total, receipts); // 750 [ 'R-a1', 'R-b2' ]
}
main();
```

**Why each step:**

1. "Works asynchronously and produces text" becomes `=> Promise<string>`.
2. "Result is ignored" becomes `=> void`.
3. `chargeAll` uses `await`, so it is `async` and its total arrives inside a Promise.
4. `await` turns `Promise<string>` into `string`. Sequential awaits mean that a rejected charge stops the later ones. Earlier charges are **not** undone.
5. A test stand-in may ignore `cents`, because declaring fewer parameters is safe.
6. `remember` is a closure over `receipts`. Its number result is dropped by the `void` slot.

`Promise<void>` on `main` means "tells you when it finishes, but delivers no useful value".

**Run it.** Save the code as `checkout.ts` in a folder without a `tsconfig.json`. Check it with `npx tsc --strict --noEmit --target es2022 checkout.ts`, then run it with `node checkout.ts` (Node 24 or newer). Node erases the types and does not check them.

#### Faded example: you fill the gaps

**Spec.** `lookup` takes a user id (text) and asynchronously produces a display name (text). `onProgress` receives the number finished and the total number, and its result is ignored. `loadNames` produces the list of names.

> [!question] Fill ①, ②, ③, then predict ④ and ⑤
>
> 
>
```ts
type Lookup = /* ① */;
type OnProgress = /* ② */;

async function loadNames(
  ids: string[],
  lookup: Lookup,
  onProgress: OnProgress,
): /* ③ */ {
  const names: string[] = [];
  for (const id of ids) {
    names.push(await lookup(id));
    onProgress(names.length, ids.length);
  }
  return names;
}

const bar: OnProgress = (done) => console.log(done);                        // ④
const titled: OnProgress = (done: number, total: number, title: string) => {}; // ⑤
```

> [!check]- Answer & Why
>
> - ① `(id: string) => Promise<string>`: one text input, and text delivered later.
> - ② `(done: number, total: number) => void`: two numbers in, result ignored.
> - ③ `Promise<string[]>`: an `async` function wraps its list in a Promise.
> - ④ **Compiles.** Ignoring `total` is safe.
> - ⑤ **Fails.** `onProgress` sends only two arguments, so `title` would never be supplied.

#### Misconception 1: "A callback must declare every parameter it is offered"

**False.** You have probably relied on this already:

```ts
const double = (n: number): number => n * 2;
console.log([10, 20].map(double)); // [ 20, 40 ]
```

`map` offers three arguments: the item, its position, and the whole list. `double` declares one. JavaScript ignores the extra arguments, so nothing can go wrong inside `double`. The unsafe direction is the opposite one: a callback that *requires more* than the caller sends.

#### Misconception 2: "An `async` function hands its caller a plain `T`"

**False**, even when the body is just `return 499`.

```ts
async function getPrice(): Promise<number> { return 499; }

async function show(): Promise<void> {
  console.log(getPrice());        // Promise { 499 }
  console.log(await getPrice());  // 499
  console.log(`${getPrice()}`);   // [object Promise]
}
show();
```

`return 499` sets the value that the Promise fulfills with. The caller still receives the Promise. `tsc` rejects `getPrice() + 1` (TS2365), but the text interpolation on the third line compiles, so a type check will not catch every missing `await`.

#### Boundary 1: method syntax lets unsafe callbacks through

These two types look interchangeable, but they are checked differently:

```ts
type Strict = { onId: (id: string | number) => void };  // property holding a function type
type Loose  = { onId(id: string | number): void };      // method syntax

const shout = (id: string): void => { console.log(id.toUpperCase()); };

const s: Strict = { onId: shout };  // error TS2322
const l: Loose  = { onId: shout };  // compiles
l.onId(42);                         // crashes: TypeError, toUpperCase is not a function
```

Method-syntax parameters are checked **bivariantly**: TypeScript accepts a parameter type that is *either* wider *or* narrower. The narrower direction breaks the invariant. This is a deliberate convenience trade-off in TypeScript, even with `strict` on.

It is not "anything goes": a `(id: boolean) => void` callback would still fail, because `boolean` is neither wider nor narrower than `string | number`.

**Your habit:** when declaring a callback property, write `onId: (id: …) => void`.

#### Boundary 2: an `async` callback fits a `void` slot

```ts
type OnSave = () => void;
const risky: OnSave = async () => { throw new Error("disk full"); }; // compiles
risky(); // the rejected Promise is dropped, and nothing handles it
```

The slot ignores the returned Promise, including its failure. By default, Node ends the process on an unhandled rejection. Either handle errors inside the callback:

```ts
const careful: OnSave = async () => {
  try {
    throw new Error("disk full"); // stands in for a failing save
  } catch {
    console.error("save failed");
  }
};
```

Or, if the caller needs to know when saving ends, type the slot as `() => Promise<void>` and `await` it.

---

### Exit Check (Production & Transfer)

Work without scrolling up.

> [!question] 1. Explain the cause  
> A caller sends `string | number`. Why is a callback that accepts only `string` unsafe, while the reverse arrangement (caller sends `string`, callback accepts `string | number`) is safe?

> [!check]- Answer & Why  
> In the first case the caller may send a number to code written only for strings, such as code calling `.toUpperCase()`. In the reverse case every value sent is already within what the callback handles. The set of values sent must be a subset of the set of values accepted.

> [!question] 2. Produce from a spec  
> Write `SendEmail`, `AuditLog`, and a complete function `notifyUser`.
>
> - `SendEmail` takes a recipient and a subject (both text) and asynchronously produces exactly `"sent"` or `"bounced"`.
> - `AuditLog` takes a message (text), and its result is ignored.
> - `notifyUser` takes an address and those two functions. It sends a subject of your choice, logs the outcome, and produces that outcome.

> [!check]- Answer & Why
>
> 
>
```ts
type Delivery = "sent" | "bounced";
type SendEmail = (to: string, subject: string) => Promise<Delivery>;
type AuditLog = (message: string) => void;

async function notifyUser(
  address: string,
  send: SendEmail,
  audit: AuditLog,
): Promise<Delivery> {
  const outcome = await send(address, "Reset your password");
  audit(outcome);
  return outcome;
}
```
>
> The literal union limits the successful results. `await` is needed because `audit` wants text, not a Promise. `notifyUser` is `async`, so its return type is `Promise<Delivery>`. A rejection from `send` passes on to whoever awaits `notifyUser`.

> [!question] 3. Transfer: compiles or not, and is it safe?  
> Use your types from question 2.
>
> 
>
```ts
const a: SendEmail = async (to) => "sent";
const b: SendEmail = async (to: string, subject: string) => "queued";
const c: SendEmail = (to, subject) => "sent";
const d: AuditLog = (message: "reset") => {};
const e: AuditLog = async (message) => { throw new Error(message); };

type Hooks = { onDone(outcome: Delivery): void };
const f: Hooks = { onDone: (outcome: "sent") => {} };
```

> [!check]- Answer & Why
>
| Line | Compiles? | Why |
| --- | --- | --- |
| `a` | Yes | Fewer parameters is safe, and `"sent"` is inside `Delivery`. |
| `b` | No | `"queued"` is outside `Delivery`. |
| `c` | No | It returns the text directly, but a Promise is required. |
| `d` | No | It accepts only `"reset"`, while callers may send any string. |
| `e` | Yes, **unsafe** | The `void` slot drops the rejected Promise. |
| `f` | Yes, **unsafe** | Method syntax allows the narrower parameter, so `"bounced"` can reach code that expects only `"sent"`. |

**Pass mark:** you produced the three definitions unaided and predicted all six lines with reasons. If you missed one, revisit its row in the Step 4 table or the matching boundary, then retry from a blank file.

---

### Retention Anchors

**Core primitives**

- `(x: A) => B`: a function that takes an `A` and returns a `B`.
- `=> void` in a function type: the caller ignores the result.
- `Promise<T>`: a result that delivers a `T` if it fulfills.

**Causal edges**

- The caller supplies arguments → a callback may accept the same or wider input.
- The caller consumes the result → a callback must return the same or narrower output.
- JavaScript ignores extra arguments → declaring fewer parameters is safe.
- A function is `async` → calling it yields a Promise → `await` yields the value or throws.

**Boundary conditions**

- Method-syntax parameters are checked bivariantly, so prefer function-type properties.
- A `void` slot accepts `async` callbacks and drops their failures.
- `Promise<T>` says nothing about rejection.
- Types are erased, so none of these annotations checks values while the program runs.

**Next:** *Narrowing Along Control Flow*, where you learn how code can safely work with a value whose type allows several possibilities.
