## Hand-Written Parsers: From unknown to Trusted

### Advance Organizer

**Goal.** Given a JSON request body typed `unknown`, you will write a function that returns either a correctly typed value or a precise error message, and you will test it with hostile input.

**Words used in this unit**

- A **trust boundary** is the line where data enters your code from somewhere your code does not control.
- **Hostile input** is data that is broken, strange, or deliberately crafted to misbehave.
- A **parser** here means a function that takes unverified data and either builds a value of a known shape or explains why it cannot.

**Prerequisite refreshers**

- **Generics:** a type parameter such as `<T>` is a blank that gets filled in at each use, so one definition stays precise for many types.
- **`unknown`:** it accepts any value but lets you do almost nothing with it until a check narrows it (gives it a more specific type), while `any` and `as` can bypass that protection.
- **HTTP:** a request body is text that any program can send, so the server cannot assume your web page produced it.

**When this procedure applies:** request bodies, responses from other services, files read from disk, and anything else your type checker did not watch being created.

---

> [!question] Entry Prediction  
> A customer's request body arrives. Before reading on, predict two things. Does `tsc` report an error? What does the program print?
>
> 
>
```ts
type Order = { sku: string; quantity: number }; // sku = product code

const body = '{"sku":"MUG-01","quantity":"2"}';
const order: Order = JSON.parse(body);
console.log(order.quantity + 1, typeof order.quantity);
```

> [!check]- Answer & Why  
> `tsc` reports **no error**, and the program prints `21 string`.
>
> `JSON.parse` returns `any`, and `any` is allowed to flow into every type. The annotation `: Order` checks nothing. It only tells the compiler what to assume from here on.
>
> Types are erased before the program runs, so nothing inspects the data at run time either. `"2" + 1` joins text and gives `"21"`.
>
> **Misconception refuted:** "Annotating the output of `JSON.parse` guarantees its shape." It guarantees nothing.

---

### Conceptual Why + Worked Example

#### Why a browser check is not enough

Your order page may refuse to submit a negative quantity. But a terminal program such as `curl`, which sends HTTP requests directly, never loads your page:

```bash
curl -X POST http://localhost:3000/orders \
  -H 'content-type: application/json' \
  -d '{"sku":"MUG-01","quantity":-5}'
```

If the server multiplies -5 by a price, it has created a negative bill.

**Misconception refuted:** "Client-side validation makes server validation redundant." Browser checks give honest users fast feedback. Only server checks protect the server.

```mermaid
flowchart LR
  B["Browser form<br/>(has checks)"] --> S
  C["curl or a script<br/>(skips those checks)"] --> S
  subgraph SERVER["Your server, inside the trust boundary"]
    S["body: string"] --> J{"JSON.parse"}
    J -- "throws" --> E["ok: false"]
    J -- "gives unknown" --> P{"parseOrder"}
    P -- "a check fails" --> E
    P -- "all checks pass" --> V["ok: true, value: Order"]
    E --> R["400 response with reason"]
    V --> L["order logic"]
  end
```

Both senders reach the same entry point, so the check has to sit after that point.

#### Three tools

**1. Parsing at the trust boundary.** Receive outside data as `unknown`, check it once where it enters, and pass only the checked result onward.

**2. Type predicates.** A **predicate** is a function that answers yes or no. A **type predicate** also tells the compiler what a "yes" means:

```ts
function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null && !Array.isArray(value);
}
```

The return type `value is ...` says: "if I return `true`, treat `value` as this type." `Record<string, unknown>` means an object whose property names are strings and whose property values are still unverified.

Each part of the body has a job:

| Check | What it keeps out |
| --- | --- |
| `typeof value === "object"` | text, numbers, booleans |
| `value !== null` | `null`, which `typeof` also calls `"object"` |
| `!Array.isArray(value)` | lists such as `[]` |

**3. Result values for expected failure.** Bad input from a client is normal, so return it as data instead of throwing:

```ts
type Result<T> =
| { ok: true; value: T }
| { ok: false; error: string };
```

This is a discriminated union with `ok` as the discriminant (the field that says which case you have). The compiler will not let a caller read `value` until it has checked `ok`. A `throw` gives no such reminder, because a function's type does not list what it throws.

#### Worked example: `parse-order.ts`

The business rules are: `sku` is 1 to 40 characters, and `quantity` is a whole number from 1 to 100.

```ts
export type Order = { sku: string; quantity: number };
export type Result<T> =
| { ok: true; value: T }
| { ok: false; error: string };

function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null && !Array.isArray(value);
}

export function parseOrder(input: unknown): Result<Order> {
  // Step A: is it an object at all? Reading a property of null would crash.
  if (!isRecord(input)) {
    return { ok: false, error: "body must be a JSON object" };
  }
  // Step B: copy two properties into constants. Both are still unknown.
  const { sku, quantity } = input;

  // Step C: type first, then range. After this `if`, sku is a string.
  if (typeof sku !== "string" || sku.length < 1 || sku.length > 40) {
    return { ok: false, error: "sku must be a string of 1 to 40 characters" };
  }
  // Step D: same pattern. isInteger rejects 1.5 and Infinity.
  if (typeof quantity !== "number" || !Number.isInteger(quantity) ||
      quantity < 1 || quantity > 100) {
    return { ok: false, error: "quantity must be a whole number from 1 to 100" };
  }
  // Step E: build a NEW object containing only the checked fields.
  return { ok: true, value: { sku, quantity } };
}

export function parseOrderBody(body: string): Result<Order> {
  let data: unknown; // Step F: refuse the `any` from JSON.parse
  try {
    data = JSON.parse(body);
  } catch {
    return { ok: false, error: "body is not valid JSON" };
  }
  return parseOrder(data);
}
```

Step E matters for security. If a client adds `"priceCents": 1`, returning `input` would carry that field into your program. Building a new object leaves it behind.

#### Using the result

A status of 400 means "your request was wrong", and 201 means "created".

```ts
function createOrderResponse(body: string) {
  const result = parseOrderBody(body);
  if (!result.ok) {
    return { status: 400, body: JSON.stringify({ error: result.error }) };
  }
  // Only here does result.value exist.
  const totalCents = result.value.quantity * 450; // price set by the server
  return { status: 201, body: JSON.stringify({ totalCents }) };
}
```

#### Attack it with tests: `parse-order.test.ts`

Each case checks the **exact error**, so a test cannot pass because some unrelated check happened to fail.

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { parseOrderBody } from "./parse-order.ts";

const skuError = "sku must be a string of 1 to 40 characters";
const qtyError = "quantity must be a whole number from 1 to 100";

const hostile = [
  { body: "quantity=2", error: "body is not valid JSON" },
  { body: "null", error: "body must be a JSON object" },
  { body: "[]", error: "body must be a JSON object" },
  { body: '{"quantity":2}', error: skuError },
  { body: '{"sku":"MUG-01","quantity":"2"}', error: qtyError },
  { body: '{"sku":"MUG-01","quantity":-5}', error: qtyError },
  { body: '{"sku":"MUG-01","quantity":1.5}', error: qtyError },
  { body: '{"sku":"MUG-01","quantity":1e999}', error: qtyError }, // Infinity
];

for (const { body, error } of hostile) {
  test(`rejects ${body}`, () => {
    assert.deepEqual(parseOrderBody(body), { ok: false, error });
  });
}

test("copies only the listed fields", () => {
  const body = '{"sku":"MUG-01","quantity":2,"priceCents":1}';
  assert.deepEqual(parseOrderBody(body), {
    ok: true,
    value: { sku: "MUG-01", quantity: 2 },
  });
});
```

Run it in an empty folder containing both files, using Node 22.18 or later:

```bash
npm init -y
npm pkg set type=module
npm install -D typescript @types/node
npx tsc --noEmit --strict --target es2022 --module nodenext \
  --allowImportingTsExtensions --types node parse-order.ts parse-order.test.ts
node --test parse-order.test.ts
```

You should see no type errors and 9 passing tests. `node` runs the file by stripping the types, so only the `tsc` line checks them.

---

### Faded Example

A comment endpoint has these rules:

- `postId` is a positive whole number.
- `text` has 1 to 500 characters **after** removing surrounding spaces.
- `visibility` is exactly `"public"` or `"private"`.

> [!question] Fill in Steps 1, 2, and 3
>
> 
>
```ts
import type { Result } from "./parse-order.ts"; // `import type`: types only

type Visibility = "public" | "private";
type Comment = { postId: number; text: string; visibility: Visibility };

// isRecord is the same function as above; copy it here.

function isVisibility(value: unknown): value is Visibility {
  // STEP 1: return true exactly when value is a Visibility
}

export function parseComment(input: unknown): Result<Comment> {
  if (!isRecord(input)) return { ok: false, error: "body must be a JSON object" };
  const { postId, text, visibility } = input;

  // isSafeInteger: a whole number small enough for JavaScript to hold exactly
  if (typeof postId !== "number" || !Number.isSafeInteger(postId) || postId < 1) {
    return { ok: false, error: "postId must be a positive whole number" };
  }
  if (typeof text !== "string") return { ok: false, error: "text must be a string" };
  const trimmed = text.trim(); // removes surrounding spaces
  // STEP 2: reject a bad length

  if (!isVisibility(visibility)) {
    return { ok: false, error: 'visibility must be "public" or "private"' };
  }
  // STEP 3: return the success result
}
```

> [!check]- Answer & Why
>
> 
>
```ts
// STEP 1
return value === "public" || value === "private";

// STEP 2
if (trimmed.length < 1 || trimmed.length > 500) {
  return { ok: false, error: "text must be 1 to 500 characters" };
}

// STEP 3
return { ok: true, value: { postId, text: trimmed, visibility } };
```
>
> **Step 1:** compare against each allowed value. `typeof value === "string"` alone would accept `"Public"` or `"everyone"`, and the compiler would still believe your claim.
>
> **Step 2:** measure `trimmed`, or a comment of three spaces would pass.
>
> **Step 3:** store `trimmed`, the value you actually checked. Listing the fields also drops extras such as a client-supplied `authorId`.

---

### Boundary Conditions & Failure Modes

#### 1. The compiler believes a predicate that lies

This is the most important limit in the unit. The following passes `tsc` and then crashes:

```ts
type Order = { sku: string; quantity: number };

function isOrder(value: unknown): value is Order {
  return true; // a complete lie
}

const data: unknown = JSON.parse("{}");
if (isOrder(data)) {
  console.log(data.sku.toUpperCase()); // TypeError at run time
}
```

The compiler checks that the function returns a boolean, not that the boolean proves your claim. A type predicate is **your promise**, much like `as`. Keep predicates small and test them.

#### 2. A "no" is believed too

A predicate must return `true` **exactly** when the value has the stated type. This one is stricter than its claim:

```ts
function isShort(value: unknown): value is string {
  return typeof value === "string" && value.length <= 5;
}

function show(id: string | number) {
  if (isShort(id)) return id;
  const n: number = id;      // compiles: "not a string, so a number"
  return n.toFixed(2);       // crashes for "abcdefgh"
}
```

Put type questions in predicates. Put length and range rules in the parser, as separate checks.

#### 3. `Array.isArray` on `unknown` gives `any[]`

It proves the value is a list, but it leaves the items as `any`, which switches checking off for them. Check every item. `every` returns `true` only if all items pass:

```ts
function isStringArray(value: unknown): value is string[] {
  return Array.isArray(value) && value.every((item) => typeof item === "string");
}
```

#### 4. What a parser does not do

| Question | Answered by this parser? |
| --- | --- |
| Is `quantity` a whole number in range? | Yes |
| Does product `MUG-01` exist? | No, ask the database |
| May this user place the order? | No, that is a permission check |
| Is the body too large to read safely? | No, limit size before reading and parsing it |

#### 5. The type and the parser can drift apart

If you add a **required** field to `Order`, the success `return` stops compiling until you handle it. If you add an **optional** field, the compiler stays silent and your parser drops it. Likewise, adding a third `Visibility` value will not update `isVisibility`. When a type changes, update its parser and tests together.

#### 6. Return or throw?

Return `ok: false` for failures you expect from outside, such as bad input. Let `throw` report bugs and faults the function cannot handle. Do not parse the same value again in every inner function: once it is checked at the boundary, pass the typed value along.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Problem 1: Booking parser  
> Write `parseBooking(input: unknown): Result<Booking>` for:
>
> 
>
```ts
type Booking = { guest: string; nights: number; extras: string[] };
```
>
> Rules: `guest` is 1 to 60 characters after trimming, `nights` is a whole number from 1 to 14, and `extras` is a list of at most 5 strings. Then write at least four hostile tests that check exact errors, including one with a bad item **inside** `extras`.

> [!check]- Answer & Why
>
> 
>
```ts
function isStringArray(value: unknown): value is string[] {
  return Array.isArray(value) && value.every((item) => typeof item === "string");
}

export function parseBooking(input: unknown): Result<Booking> {
  if (!isRecord(input)) return { ok: false, error: "body must be a JSON object" };
  const { guest, nights, extras } = input;

  if (typeof guest !== "string" || guest.trim().length < 1 || guest.trim().length > 60) {
    return { ok: false, error: "guest must be 1 to 60 characters" };
  }
  if (typeof nights !== "number" || !Number.isInteger(nights) || nights < 1 || nights > 14) {
    return { ok: false, error: "nights must be a whole number from 1 to 14" };
  }
  if (!isStringArray(extras) || extras.length > 5) {
    return { ok: false, error: "extras must be a list of at most 5 strings" };
  }
  return { ok: true, value: { guest: guest.trim(), nights, extras } };
}
```
>
> `Result`, `Booking`, and `isRecord` must also be defined or imported.
>
> Useful hostile inputs include `null`, `guest: " "`, `nights: "2"`, `nights: 0`, `extras: "parking"`, `extras: ["parking", 5]`, and a list of six strings.
>
> **Why:** `Array.isArray` alone would let `5` through as a "string". The predicate is true exactly for lists of strings, while the maximum of 5 is a business rule checked outside it.

> [!question] Problem 2 (Transfer): A file your own program saved  
> No browser and no HTTP are involved. Your program reads back a settings file that it wrote last month:
>
> 
>
```ts
type Settings = { theme: "light" | "dark"; pageSize: number };

function isSettings(value: unknown): value is Settings {
  return typeof value === "object" && value !== null &&
    "theme" in value && "pageSize" in value;
}
```
>
> 1. Give file contents that pass this predicate but are wrong.
> 2. Will `tsc` warn you?
> 3. Why is "we wrote the file ourselves" not enough?
> 4. Replace it with `parseSettings(fileText: string): Result<Settings>`, with `pageSize` a whole number from 1 to 100.

> [!check]- Answer & Why
>
> 1. `{"theme":7,"pageSize":"all"}` passes, because `in` only asks whether a property exists.
> 2. No. The compiler accepts the predicate's claim.
> 3. A person may have edited the file, an older version of the program may have written a different shape, or a save may have been cut off halfway. Your type checker saw none of this happen.
> 4. Here is one solution:
>
> 
>
```ts
function parseSettings(fileText: string): Result<Settings> {
  let data: unknown;
  try {
    data = JSON.parse(fileText);
  } catch {
    return { ok: false, error: "settings file is not valid JSON" };
  }
  if (!isRecord(data)) return { ok: false, error: "settings must be a JSON object" };
  const { theme, pageSize } = data;
  if (theme !== "light" && theme !== "dark") {
    return { ok: false, error: 'theme must be "light" or "dark"' };
  }
  if (typeof pageSize !== "number" || !Number.isInteger(pageSize) ||
      pageSize < 1 || pageSize > 100) {
    return { ok: false, error: "pageSize must be a whole number from 1 to 100" };
  }
  return { ok: true, value: { theme, pageSize } };
}
```
>
> **Why it transfers:** the boundary is defined by what your code can verify, not by the network. A caller might respond to `ok: false` by using default settings. That is a decision for the caller, which is why the parser reports the failure and leaves the response to it.

**Pass standard:** you wrote both parsers without looking, `tsc` accepts them, and every hostile case returns the error you predicted. If not, redo the worked example from a blank file.

---

### Retention Anchors

**Decision triggers**

- You see `JSON.parse`: store the result as `unknown`.
- Data came from outside what the compiler checked: parse it before using it.
- You write `value is T`: test both the "yes" and the "no" answers.
- A failure is expected: return a `Result`.

**The procedure**

1. Receive `unknown`.
2. Confirm it is an object.
3. Check each field's type, then its rules.
4. Build a new object from the checked fields.
5. Return `ok: true` with the value, or `ok: false` with a specific error.
6. Test with hostile input.

**Common traps**

| Trap | Correction |
| --- | --- |
| `const order: Order = JSON.parse(body)` | Parse from `unknown` |
| "The form already checks it" | The server checks it too |
| "It is a type predicate, so it is verified" | Its body is trusted, not proven |
| `Array.isArray` and stop | Check every item |
| `return input` after checking | Return a new object with listed fields |

Writing these checks by hand shows exactly what has to be proven. It also shows the cost: the type and the parser are two descriptions that you must keep in step. The next unit, on schema-first contracts, takes up that problem.
