## Escape Hatches: any, unknown, and Assertions

### Advance Organizer

In the last unit you used **narrowing**: a runtime check such as `typeof x === "string"` lets the checker treat `x` as a smaller set of values inside that branch.

This unit covers what happens when a value arrives and the checker knows nothing about it. This is normal in web programs, because text from a network request can contain anything. As you saw with HTTP, a server cannot trust what the client sends.

You have three ways to respond:

| Response | What you are saying to the checker | Safety |
| --- | --- | --- |
| `any` | "Stop checking this." | None |
| `unknown` | "I know nothing yet. Make me check." | Safe |
| `value as User` (an **assertion**) | "Believe me, this is a `User`." | Only as good as your evidence |

A fourth tool, `satisfies`, looks like an assertion but does the opposite job: it asks the checker to **verify**.

Two words used throughout:

- **Static type:** what the checker believes about an expression before the program runs.
- **Runtime value:** what is actually in memory while the program runs.

**Setup for the experiments.** In a fresh folder, run `npm install --save-dev typescript`. Save each example as its own `.ts` file. Check it with `npx tsc --noEmit --strict --target es2022 file.ts`, then run it with `node file.ts`. This assumes Node 22.18 or later in the 22 line, or Node 24 or later, which can run TypeScript files by removing the type annotations.

> [!question] Entry Prediction
>
> 
>
```ts
type User = { id: number; email: string };

const wire = '{"id": 7, "mail": "ada@example.com"}';
const user = JSON.parse(wire) as User;
console.log("loaded user", user.id);
console.log(user.email.toUpperCase());
```
>
> (`wire` stands for text received over the network. Note the key is `mail`.)
>
> Write down: (1) does `tsc` report an error, and (2) what happens when you run it?

> [!check]- Answer & Why
>
> 1. `tsc` reports **nothing**.
> 2. It prints `loaded user 7`, then throws `TypeError: Cannot read properties of undefined (reading 'toUpperCase')`.
>
> `as User` changed only the checker's belief. It was erased before the program ran, so nothing compared the parsed object with `User`. The object has no `email`, and the failure appears at the first line that relies on it.

---

### Intuition to Formalism (Concreteness Fading)

#### Worked Example, Part 1: watch one `any` spread

`JSON.parse` is declared to return `any`. There is only one source of `any` in this program. A **call chain** means one function handing a value to the next.

```ts
function loadBody(raw: string) {
  return JSON.parse(raw); // the only source of any
}
function normalizeEmail(address: string): string {
  return address.toLowerCase();
}
function welcomeLine(address: string): string {
  return "Welcome, " + normalizeEmail(address);
}

const raw = '{"customer": {"id": 7, "mail": "ada@example.com"}}';
const body = loadBody(raw);
const customer = body.customer;
const address = customer.email;
console.log("customer", customer.id);
console.log(welcomeLine(address));
```

`tsc --strict` accepts all of it. Trace it one step at a time:

| Step | Expression | Static type | Runtime value |
| --- | --- | --- | --- |
| 1 | `loadBody(raw)` | `any` | the parsed object |
| 2 | `body.customer` | `any` | `{ id: 7, mail: ... }` |
| 3 | `customer.email` | `any` | `undefined` |
| 4 | `welcomeLine(address)` | `any` accepted as `string` | `undefined` |
| 5 | inside `normalizeEmail` | `string` (false) | `undefined` |
| 6 | `address.toLowerCase()` | allowed | **`TypeError`** |

Two things happen here:

- **Steps 1 to 3, spreading:** reading a property of an `any` gives another `any`.
- **Step 4, disguise:** `any` is accepted by a `string` parameter. From then on the checker is confident and wrong.

```mermaid
flowchart TD
    A["JSON.parse(raw)<br/>static: any"] -->|"property read stays any"| B["body.customer<br/>static: any"]
    B -->|"property read stays any"| C["customer.email<br/>static: any<br/>runtime: undefined"]
    C -->|"any is accepted as string"| D["welcomeLine(address: string)"]
    D --> E["normalizeEmail(address: string)"]
    E --> F["TypeError at toLowerCase"]
    A -.->|"cause is here"| F
```

The stack trace names `normalizeEmail`, then `welcomeLine`. Neither function is wrong. The stack trace shows where the bad value was **used**, not where it got in.

#### Worked Example, Part 2: the same program with `unknown`

Change one thing first:

```ts
function loadBody(raw: string): unknown {
  return JSON.parse(raw);
}
```

Now `tsc` rejects `body.customer` with `'body' is of type 'unknown'`. The problem appears before the program runs, at the place where unchecked data entered. To continue, you must supply checks:

```ts
function loadBody(raw: string): unknown {
  return JSON.parse(raw);
}
function readEmail(body: unknown): string {
  if (typeof body !== "object" || body === null || !("customer" in body)) {
    throw new Error("body.customer is missing");
  }
  const customer = body.customer; // unknown
  if (typeof customer !== "object" || customer === null || !("email" in customer)) {
    throw new Error("body.customer.email is missing");
  }
  if (typeof customer.email !== "string") {
    throw new Error("body.customer.email must be a string");
  }
  return customer.email; // string, and checked
}
function normalizeEmail(address: string): string {
  return address.toLowerCase();
}
function welcomeLine(address: string): string {
  return "Welcome, " + normalizeEmail(address);
}

const raw = '{"customer": {"id": 7, "mail": "ada@example.com"}}';
console.log(welcomeLine(readEmail(loadBody(raw))));
```

Why each check exists:

| Check | What goes wrong without it |
| --- | --- |
| `typeof body !== "object"` | The text `5` is valid JSON, and `in` throws on a number |
| `body === null` | `typeof null` is `"object"`, so `null` slips through |
| `"customer" in body` | The key may be absent |
| `typeof customer.email !== "string"` | The key may exist but hold `42` |

The program still throws for this input, but the message now names the missing field at the point of entry. Change `mail` to `email` and it prints `Welcome, ada@example.com`.

#### Worked Example, Part 3: annotation, `satisfies`, and `as`

Now take values you write yourself in source code.

```ts
type Role = "admin" | "member";
type PageConfig = { role: Role; pageSize: number | "all" };

const a: PageConfig = { role: "member", pageSize: 20 };
const b = { role: "member", pageSize: 20 } satisfies PageConfig;
const c = { role: "member" } as PageConfig; // pageSize is missing!

console.log(b.pageSize + 1);          // OK: b.pageSize is number
// console.log(a.pageSize + 1);       // error: a.pageSize is number | "all"
console.log(c.pageSize.toString());   // compiles, then throws TypeError
```

| Form | Verifies the value fits? | Static type afterwards |
| --- | --- | --- |
| `const x: T = value` | Yes | `T` (specific detail about properties is lost) |
| `value satisfies T` | Yes | The value's own, more specific type |
| `value as T` | **No.** It rejects only clearly unrelated types | `T`, on your word |

All three produce no runtime code. "Verifies" means verification by the checker, using what it already knows about the value.

#### The abstract rule

Think of types as sets of values.

- `unknown` is the **top type**: the set containing every value. Anything can go in. Since the value could be anything, you can do almost nothing with it until you narrow it.
- `any` does not behave like a set. It accepts every value **and** is accepted almost everywhere (`never` is the exception). It switches checking off.
- `as` replaces proof with your claim.
- `satisfies` requests proof and keeps the detail.

> **Invariant:** data the checker has no evidence about enters as `unknown`, and becomes a specific type only through runtime checks.

---

### First-Principles Mechanism & Misconceptions

#### Why no type syntax can check a value

Type erasure removes annotations, `as`, and `satisfies`. This line:

```ts
const user = JSON.parse(wire) as User;
```

runs as:

```js
const user = JSON.parse(wire);
```

Only JavaScript that survives erasure can inspect a value: `typeof`, `in`, `===`. Narrowing is safe because it is built from that surviving code. The checker reads your `if` statements and draws conclusions the running program will really enforce.

#### Misconception 1: "`as User` converts or verifies the data"

> [!question] Predict
>
> 
>
```ts
type User = { id: number };
const user = JSON.parse('{"id": "7"}') as User;
console.log(user.id + 1);
```
>
> What is printed?

> [!check]- Answer & Why  
> **Refute:** it prints `71`, not `8`. The value is still the string `"7"`, so `+` joins text. Nothing converted it and nothing rejected it. There is also **no crash**, so wrong data could be saved or sent onward unnoticed.
>
> **Repair:** `as` changes a belief. To verify, run a check (`typeof data.id !== "number"`). To convert, call code that converts (`Number(data.id)`), and check the result, because `Number("abc")` gives `NaN`.

#### Misconception 2: "`any` and `unknown` are interchangeable"

> [!question] Predict  
> Which numbered lines does `tsc --strict` reject?
>
> 
>
```ts
function compare(a: any, u: unknown) {
  const s1: string = a; // 1
  const s2: string = u; // 2
  a.run();              // 3
  u.run();              // 4
  const v1: unknown = a; // 5
  const v2: any = u;     // 6
}
```

> [!check]- Answer & Why  
> **Only lines 2 and 4.**
>
> **Refute:** both types *accept* every value, which is why they look alike. They differ on the way **out**. `any` may be used in any way, while `unknown` must be narrowed first.
>
> **Repair:** choose `unknown` for "I don't know yet". Line 6 shows a trap: moving an `unknown` into an `any` slot switches checking off again.

#### Where `any` hides without you typing it

| Source | What to do |
| --- | --- |
| `JSON.parse(text)` | `const data: unknown = JSON.parse(text);` |
| `await response.json()` (typed `any` by the browser type definitions) | Store it in an `unknown` variable |
| `Array.isArray(x)` on an `unknown` gives `any[]` | `const first: unknown = x[0];` |
| A library whose type declarations say `any` | Catch the result as `unknown` |

Strict mode rejects an `any` that arises from a *missing* annotation, such as an unannotated parameter. It does **not** reject the declared `any` values above. Strict mode does make `catch (err)` give you `unknown`, because `throw` can throw any value at all.

Annotating does not help either. `const user: User = JSON.parse(text);` compiles with no check, so it is the same unproven claim as `as User`.

#### Boundary: when an assertion is justified

Assert only when **you hold evidence the compiler cannot see**. The compiler does not read your HTML file, for example:

```ts
// Browser code. The page's HTML contains: <input id="email" type="email">
const field = document.querySelector("#email");
if (field === null) throw new Error("#email is missing from the page");

// Evidence: our HTML defines #email as an <input>.
const emailInput = field as HTMLInputElement;
console.log(emailInput.value);
```

Before writing `as`, ask:

1. **What is my evidence?** Write it in a comment. "I expect it to be" is not evidence.
2. **Could a runtime check replace the claim?** If it reasonably can, write the check.
3. **What would make the evidence false?** Here, someone editing the HTML.

Two relatives deserve the same suspicion:

- `value!` (the **non-null assertion**) claims "this is not `null` or `undefined`". It checks nothing.
- `value as unknown as T` (a **double assertion**) gets around the checker's "these types are unrelated" error. Treat it as a warning sign that needs very strong evidence.

---

### Contrasting Cases

The right tool depends on **where the value came from**.

| Case | Source of value | Evidence available | Tool |
| --- | --- | --- | --- |
| A. Request body | A client you do not control | None until you check | `unknown` + narrowing |
| B. Page settings | A literal in your source | The checker can see all of it | `satisfies` |
| C. Page element | Your own HTML | You can see it, the checker cannot | `as`, with a comment |
| **Non-example** | Request body | None | ~~`as SignupRequest`~~ |

**Non-example.** This server function returns an HTTP status code.

```ts
type SignupRequest = { email: string };

function handleSignup(rawBody: string): number {
  const body = JSON.parse(rawBody) as SignupRequest; // unsupported claim
  return body.email.trim().includes("@") ? 201 : 400;
}
```

A client sends `{"email": 42}`. The function throws `body.email.trim is not a function`. A client's mistake, which deserves a `400`, becomes a server failure (typically a `500`).

**Repaired.**

```ts
function handleSignup(rawBody: string): number {
  let body: unknown;
  try {
    body = JSON.parse(rawBody);
  } catch {
    return 400; // not valid JSON
  }
  if (typeof body !== "object" || body === null ||
      !("email" in body) || typeof body.email !== "string") {
    return 400; // wrong shape
  }
  return body.email.trim().includes("@") ? 201 : 400;
}
```

The `SignupRequest` label was never what protected the server. The checks are.

#### Faded Example: fill in the blanks

This module has a silent bug:

```ts
type Order = { id: number; totalCents: number };

function loadOrder(raw: string): any {
  return JSON.parse(raw);
}
function formatTotal(order: Order): string {
  return "$" + (order.totalCents / 100).toFixed(2);
}

console.log(formatTotal(loadOrder('{"id": 1, "total_cents": 500}')));
```

> [!question] Step 1: predict  
> What does it print?

> [!check]- Answer & Why  
> `$NaN`. The key is misspelled, so `order.totalCents` is `undefined`, and `undefined / 100` is `NaN` ("not a number"). Nothing throws, so a customer could see this on a receipt.

> [!question] Step 2: complete the repair
>
> 
>
```ts
function loadOrder(raw: string): Order {
  const data: ______ = JSON.parse(raw);                 // blank 1
  if (typeof data !== ______ || data === ______) {      // blanks 2, 3
    throw new Error("order must be an object");
  }
  if (!("id" in data) || typeof data.id !== "number") {
    throw new Error("id must be a number");
  }
  if (______) {                                         // blank 4
    throw new Error("totalCents must be a number");
  }
  return { id: data.id, totalCents: data.totalCents };
}
```

> [!check]- Answer & Why
>
> 1. `unknown`: it forces every later use to be justified.
> 2. `"object"`: only objects can have the fields.
> 3. `null`: `typeof null` is also `"object"`.
> 4. `!("totalCents" in data) || typeof data.totalCents !== "number"`: the key must exist **and** hold a number.
>
> No `as` is needed in the `return`, because the checker has followed every check. These checks prove the *kind* of value, not that it is sensible. A negative total would still pass unless you added a comparison.

---

### Exit Check (Unassisted Production)

Close the sections above before answering.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why `as User` cannot stop a bad value from reaching your code.

> [!check]- Answer & Why  
> Assertions are erased before the program runs, so no instruction exists to inspect the value. `as` only changes the static type the checker uses. Rejecting a bad value takes runtime code such as `typeof`, `in`, or `===`.

> [!question] 2. Discrimination  
> For each line, say whether the type is **verified**, merely **claimed**, **unchecked**, or **rejected** by `tsc`.
>
> 
>
```ts
type Invite = { email: string; role: "admin" | "member" };
declare const raw: string; // "assume raw exists"; for type-checking only

const a = JSON.parse(raw) as Invite;                           // 1
const b: Invite = JSON.parse(raw);                             // 2
const c = JSON.parse(raw) satisfies Invite;                    // 3
const d = { email: "a@x.io", role: "admin" } satisfies Invite; // 4
const e: unknown = JSON.parse(raw);
const f: Invite = e;                                           // 5
```

> [!check]- Answer & Why
>
> 1. **Claimed.** The assertion is your word only.
> 2. **Claimed.** `any` is accepted by the annotation without a check.
> 3. **Unchecked.** `any` passes `satisfies`, and `satisfies` keeps the value's own type, so `c` is still `any`.
> 4. **Verified.** The checker can see the whole literal.
> 5. **Rejected.** `unknown` is not assignable to `Invite` without narrowing.
>
> `satisfies` can verify only what the checker knows. It is not a runtime check.

> [!question] 3. Transfer: rewrite a module  
> Rewrite this with **no `any` and no `as`**. Bad input must be rejected with a clear message. `role` must be exactly `"admin"` or `"member"`.
>
> 
>
```ts
type Invite = { email: string; role: "admin" | "member" };

function getPayload(raw: string): any {
  return JSON.parse(raw);
}
function inviteLine(invite: Invite): string {
  return invite.role.toUpperCase() + ": " + invite.email.toLowerCase();
}

const cases = [
  '{"email": "Ada@X.io", "role": "admin"}',
  '{"email": "bo@x.io", "role": "owner"}',
  '{"email": 5, "role": "member"}',
  "null",
  "not json",
];
for (const raw of cases) {
  try {
    console.log(inviteLine(getPayload(raw) as Invite));
  } catch (err: any) {
    console.log("rejected:", err.message);
  }
}
```
>
> **Pass condition:** `tsc --strict` is clean, the first case prints `ADMIN: ada@x.io`, and the other four each print `rejected:` with a reason.

> [!check]- Answer & Why  
> Replace `getPayload` and the loop with:
>
> 
>
```ts
function readInvite(raw: string): Invite {
  const data: unknown = JSON.parse(raw);
  if (typeof data !== "object" || data === null) {
    throw new Error("invite must be an object");
  }
  if (!("email" in data) || typeof data.email !== "string") {
    throw new Error("email must be a string");
  }
  if (!("role" in data) || (data.role !== "admin" && data.role !== "member")) {
    throw new Error('role must be "admin" or "member"');
  }
  return { email: data.email, role: data.role };
}

for (const raw of cases) {
  try {
    console.log(inviteLine(readInvite(raw)));
  } catch (err) {
    if (typeof err === "object" && err !== null &&
        "message" in err && typeof err.message === "string") {
      console.log("rejected:", err.message);
    } else {
      console.log("rejected: unrecognized error");
    }
  }
}
```
>
> Why it works:
>
> - `JSON.parse` output is held as `unknown`, so no `any` escapes.
> - The equality checks narrow `role` to `"admin" | "member"`. A `typeof ... === "string"` check would be too weak, because `"owner"` is a string.
> - `err` is `unknown`, since anything can be thrown.
> - `"not json"` makes `JSON.parse` throw, and the same `catch` handles it.

> [!question] 4. Spiral link: the untrusted client  
> A teammate says: "Our browser code is TypeScript and always sends a `SignupRequest`, so `as SignupRequest` on the server is safe." Is this enough evidence?

> [!check]- Answer & Why  
> **No.** The server receives bytes over HTTP, not TypeScript types, which were erased. Anyone can send a request without using your browser code. An old copy of your own page could also send an outdated shape. The evidence covers one well-behaved sender, not everything that can arrive, so the server must check.

---

### Retention Anchors

**Primitives**

- `any`: checking off.
- `unknown`: every value goes in, nothing specific comes out without narrowing.
- `as`: your claim, with no verification.
- `satisfies`: the checker verifies and keeps the specific type.

**Causal edges**

- `any` → property reads produce more `any` → accepted as a specific type → failure far from the source, or silently wrong output.
- Type erasure → assertions leave no runtime code → only real checks can reject a value.
- `unknown` → `tsc` blocks use → you write checks → narrowing supplies a justified type.

**Refuted**

- "`as` converts or verifies." It does neither.
- "`any` equals `unknown`." They accept the same values but permit very different uses.
- "An annotation on `JSON.parse` checks it." It does not.

**Rule of thumb:** untrusted data enters as `unknown`. Assert only with evidence you can write down and the compiler cannot see.
