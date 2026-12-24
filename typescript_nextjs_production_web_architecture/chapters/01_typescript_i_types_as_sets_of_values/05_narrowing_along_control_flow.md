## Narrowing Along Control Flow

### Advance Organizer

**Goal.** By the end, you can write the type of a variable at every line of a function and fix unsafe accesses without forcing the compiler to trust you.

**What you already have**

- **Literals, unions, assignability:** a type is a set of values, `A | B` holds the values of both sets, and a value fits a type if it belongs to that set.
- **Structural typing:** TypeScript compares object shapes, so an object may carry extra properties and still fit a type (fresh object literals get a stricter check).

**When this procedure applies.** Use it when a variable has a union type and your next operation is safe for only some members of that union.

**Words for this unit**

| Term | Plain meaning |
| --- | --- |
| Declared type | The type written on the variable or parameter |
| Narrowed type | The smaller set the compiler knows applies at a particular line |
| Guard | A runtime test, such as an `if` condition, that rules some values out |
| Control-flow analysis | The compiler following each possible path through your code to work out narrowed types |

> [!question] Entry Prediction  
> Your project uses strict settings. Predict all three results.
>
> 
>
```ts
function greet(name: string | null): string {
  return name.toUpperCase();            // 1. What does tsc say?
}

function forced(name: string | null): string {
  return name!.toUpperCase();           // 2. What happens on forced(null)?
}

function stock(count: number | null): string {
  if (!count) return "not counted";     // 3. What does stock(0) return?
  return `${count} left`;
}
```

> [!check]- Answer & Why
>
> 1. `tsc` reports `'name' is possibly 'null'`. One value in the declared set has no `toUpperCase`.
> 2. It compiles, then throws `TypeError` when run. The `!` only silences the compiler and adds no check.
> 3. It returns `"not counted"`, which is wrong. `0` is a real count, but `!count` treats it like a missing one.

### Conceptual Why + Worked Example

#### Absence is a value

JavaScript has two values that commonly stand for "nothing here":

- `undefined` usually means nothing was supplied, such as an omitted optional property.
- `null` usually means code deliberately returned or stored "no value".

The compiler setting `strictNullChecks`, included in `strict`, makes each one its own type. So `string` contains only strings, and `string | null` contains all strings plus `null`. With the setting off, `null` and `undefined` slip silently into other types, and the error in prediction 1 disappears while the crash remains.

#### Worked example 1: equality guards

A web address such as `/items?limit=0` carries text settings after the `?`. Reading one with `url.searchParams.get("limit")` gives `string | null`, where `null` means the setting is absent. Our function also accepts `undefined`, for callers that pass an omitted optional value.

```ts
function readLimit(raw: string | null | undefined): number {
  // raw: string | null | undefined
  if (raw === undefined) {
    // raw: undefined
    return 20;               // this path ends here
  }
  // raw: string | null      (undefined already left)
  if (raw === null) {
    // raw: null
    return 20;
  }
  // raw: string             (only strings can reach this line)
  if (raw.trim() === "") {   // safe: every string has trim
    // raw: string           (this test checks content, not type)
    return 20;
  }
  const limit = Number(raw); // limit: number
  if (!Number.isInteger(limit) || limit < 0) {
    throw new RangeError("limit must be a whole number, 0 or more");
  }
  return limit;
}

console.log(readLimit(null)); // 20
console.log(readLimit("0"));  // 0, a valid request preserved
```

Why each step works:

1. `raw === undefined` can be true for exactly one value, so the true path holds only `undefined`.
2. The `return` closes that path. Everything below it can exclude `undefined`.
3. The second test removes `null` the same way, leaving `string`.
4. `Number("abc")` produces `NaN` ("not a number"), which still has type `number`. The integer check is needed because the type cannot express "whole number".

```mermaid
flowchart TD
    A["Entry: raw is string, null or undefined"] --> B{"raw === undefined"}
    B -- true --> C["raw is undefined: return 20"]
    B -- false --> D["raw is string or null"]
    D --> E{"raw === null"}
    E -- true --> F["raw is null: return 20"]
    E -- false --> G["raw is string: trim is safe"]
```

The two tests can be merged. `raw == null`, with two equals signs, is true for exactly `null` and `undefined`, and false for `0` and `""`.

**Run it.** Save the code as `narrow.ts`, check it with `npx tsc --noEmit` in your strict project, and run it with `node narrow.ts` (Node 22.18 or newer removes the types for you). To make the compiler reveal a narrowed type, add `const probe: boolean = raw;` on any line. The error message names the type of `raw` there. Delete the probe afterward.

#### The general procedure

Narrowing is the set operation behind what you just traced. If $T$ is the set before a test and $P$ is the set of values that pass it, the true path keeps $T \cap P$ (values in both) and the false path keeps $T \setminus P$ (values in $T$ but not in $P$). The compiler applies this for the test forms it recognizes.

To trace any function:

1. Start with the declared type.
2. At each guard, split the set into a true path and a false path.
3. Drop a path when it hits `return` or `throw`.
4. When a variable is assigned, update its type to match the new value.
5. Where paths rejoin, take the union of what each path carries.

Steps 4 and 5 look like this:

```ts
function normalize(input: string | number): string {
  let value: string | number = input; // value: string | number
  if (typeof value === "number") {
    value = value.toString();         // after this line: string
  }
  // true path: string. false path: string. Joined: string
  return value;
}
```

The same logic works inside one expression. In `name !== null && name.length > 0`, the right side runs only when the left is true, so `name` is `string` there.

#### Worked example 2: `typeof` and `in`

`typeof x` asks JavaScript what kind of value `x` is at runtime. `"email" in x` asks whether object `x` has a property called `email`.

```ts
type EmailContact = { email: string };
type PhoneContact = { phone: string };

function destination(r: EmailContact | PhoneContact | string | null): string {
  // r: string | EmailContact | PhoneContact | null
  if (r === null) return "nobody";
  // r: string | EmailContact | PhoneContact
  if (typeof r === "string") {
    return r.toLowerCase();      // r: string
  }
  // r: EmailContact | PhoneContact
  if ("email" in r) {
    return r.email;              // r: EmailContact
  }
  return r.phone;                // r: PhoneContact
}
```

The order matters. `in` needs an object on its right side, so `null` and strings must leave first.

| Guard | Narrows by | Watch for |
| --- | --- | --- |
| `===`, `!==` | Specific values: `null`, `undefined`, `"asc"` | `=== null` leaves `undefined` in place |
| `== null`, `!= null` | Both absent values together | Use `==` deliberately, only for this |
| `typeof` | Runtime kind: `"string"`, `"number"`, `"boolean"`, `"function"`, `"object"` and others | `typeof null` is `"object"`; arrays are too |
| `"p" in x` | Which object types declare `p` | A type where `p` is optional stays on both paths |

#### Misconception 1: "A truthiness check is a null check"

An `if (x)` test asks whether `x` is **truthy**. These values are **falsy**: `false`, `0`, `-0`, `0n`, `""`, `NaN`, `null`, `undefined`. So `if (!x)` rejects far more than absence.

Two shortcuts test for absence only:

- `a ?? b` gives `b` only when `a` is `null` or `undefined`.
- `a?.p` gives `undefined` when `a` is `null` or `undefined`, and reads `p` otherwise.

| `x` | `x || 20` | `x ?? 20` |
| --- | --- | --- |
| `null` | `20` | `20` |
| `undefined` | `20` | `20` |
| `0` | `20` | `0` |
| `""` | `20` | `""` |

```ts
type Profile = { displayName?: string };

function heading(profile: Profile | null): string {
  const name = profile?.displayName;        // string | undefined
  return name?.toUpperCase() ?? "ANONYMOUS";
}
```

Truthiness is fine when you truly want to reject every falsy value. Decide that on purpose.

#### Misconception 2: "`!` checks for null"

The `!` written after an expression is called the **non-null assertion**. It tells the compiler to remove `null` and `undefined` from the type. Like all type syntax, it is erased:

```ts
// TypeScript you write
return name!.toUpperCase();
```

```js
// JavaScript that runs
return name.toUpperCase();
```

No test remains. A guard produces runtime behavior that protects you; `!` only removes the warning.

### Faded Example

Fill the six blanks. Here `null` means the user has no discount program, while `0` means they are enrolled at 0%. An empty nickname is a deliberate choice to show no name.

```ts
type User = { id: string; nickname?: string; discountPercent: number | null };

function receiptLine(user: User | undefined): string {
  if (/* (1) */) {
    return "guest";
  }
  // user: (2)
  const name = user.nickname /* (3) */ user.id;
  // name: (4)
  if (/* (5) */) {
    return `${name}: no discount program`;
  }
  // user.discountPercent: (6)
  return `${name}: ${user.discountPercent.toFixed(0)}% off`;
}
```

> [!question] Complete the blanks  
> Your version must satisfy these cases:
>
> - `receiptLine(undefined)` returns `"guest"`.
> - `receiptLine({ id: "u1", nickname: "", discountPercent: 0 })` returns `": 0% off"`.
> - `receiptLine({ id: "u2", discountPercent: null })` returns `"u2: no discount program"`.

> [!check]- Answer & Why
>
> 1. `user === undefined`, the only absent value in this union.
> 2. `User`, because the `undefined` path returned.
> 3. `??`, which keeps `""`. Using `||` would replace the chosen blank name with the id.
> 4. `string`. The left side contributes a string when present, and otherwise `user.id` does.
> 5. `user.discountPercent === null`. Using `!user.discountPercent` would also reject `0`.
> 6. `number`, so `toFixed` is safe.

### Boundary Conditions & Failure Modes

Narrowing is a **static approximation**: the compiler reasons about your code without running it. It can be too trusting or too cautious.

#### Failure 1: another reference changes the value

Objects are shared by reference, so other code can change what you already checked.

```ts
type Session = { userId: string | null };

function logout(s: Session): void {
  s.userId = null;
}

function banner(session: Session): string {
  if (session.userId !== null) {
    // session.userId: string
    logout(session);
    // compiler still says string; the actual value is null
    return session.userId.toUpperCase(); // compiles, then throws
  }
  return "guest";
}

console.log(banner({ userId: "ada" }));
```

```mermaid
sequenceDiagram
    participant B as banner
    participant S as session object
    participant L as logout
    B->>S: check userId, finds ada
    Note over B: Compiler records string
    B->>L: pass the same object
    L->>S: set userId to null
    Note over B: Compiler still records string
    B->>S: read userId, gets null
    Note over B: toUpperCase throws TypeError
```

The compiler does not inspect `logout` for this. Forgetting every property check after every function call would make ordinary code painful, so it accepts this risk.

If you want the value as it was at check time, copy the primitive into a `const`: `const userId = session.userId;`. Then check and use `userId`. Later changes to the object cannot change your copy.

#### Failure 2: `in` meets structural typing

```ts
type EmailContact = { email: string };
type PhoneContact = { phone: string };

function contactLine(c: EmailContact | PhoneContact): string {
  if ("email" in c) return c.email.toLowerCase(); // treated as EmailContact
  return c.phone;
}

const row = { phone: "555-0100", email: 42 };
contactLine(row); // compiles, then throws
```

`row` fits `PhoneContact` because extra properties are allowed. It also has a property named `email`, so it takes the email path carrying a number. The `in` guard checks that a name exists, not what type its value has.

#### Failure 3: the compiler is too cautious

| Situation | What happens | Repair |
| --- | --- | --- |
| You check `obj.prop`, a changeable property, then use it inside a callback | The narrowing is dropped, since the callback might run after a change | Copy to a `const` before checking |
| You move the check into a helper declared to return `boolean` | The caller's variable is not narrowed | Keep the guard inline for now |

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. Do not use `!`.

> [!question] Problem: trace and repair
>
> 
>
```ts
type CardPayment = { cardLast4: string; tip: number | null };
type VoucherPayment = { voucherCode: string };

function summarize(
  p: CardPayment | VoucherPayment | string | null | undefined,
): string {
  // A
  if (typeof p === "object") {
    // B
    if ("cardLast4" in p) {
      // C
      if (p.tip) {
        return `card ${p.cardLast4}, tip ${p.tip}`;
      }
      return `card ${p.cardLast4}, no tip recorded`;
    }
    // D
    return `voucher ${p.voucherCode}`;
  }
  // E
  return p.toUpperCase();
}
```
>
> 1. Write the type of `p` at lines A to E.
> 2. Find the two compile errors and the one logic bug.
> 3. Rewrite the function. Both absent values must give `"no payment"`, a string is returned in capitals, and a tip of `0` counts as recorded.

> [!check]- Answer & Why  
> **Types**
>
> - A: `string | CardPayment | VoucherPayment | null | undefined`
> - B: `CardPayment | VoucherPayment | null`, because `typeof null` is `"object"`
> - C: `CardPayment`
> - D: `VoucherPayment`
> - E: `string | undefined`, because `null` went into the object path
>
> **Bugs**
>
> - `in` is applied to a possibly `null` value: compile error.
> - `p.toUpperCase()` is applied to a possibly `undefined` value: compile error.
> - `if (p.tip)` treats a tip of `0` as missing: logic bug that `tsc` accepts.
>
> **Repair**
>
> 
>
```ts
function summarize(
  p: CardPayment | VoucherPayment | string | null | undefined,
): string {
  if (p == null) return "no payment";
  // p: string | CardPayment | VoucherPayment
  if (typeof p === "string") return p.toUpperCase();
  // p: CardPayment | VoucherPayment
  if ("cardLast4" in p) {
    if (p.tip !== null) {
      return `card ${p.cardLast4}, tip ${p.tip}`; // p.tip: number
    }
    return `card ${p.cardLast4}, no tip recorded`;
  }
  return `voucher ${p.voucherCode}`; // p: VoucherPayment
}
```
>
> Removing absent values first makes every later set smaller and easier to reason about.

> [!question] Transfer: a check, then an `await`
>
> 
>
```ts
type Session = { userId: string | null };

async function writeAuditLog(): Promise<void> {
  await new Promise((resolve) => setTimeout(resolve, 10));
}

async function exportData(session: Session): Promise<string> {
  if (session.userId === null) return "401";
  await writeAuditLog();
  return `export for ${session.userId.toUpperCase()}`;
}

const session: Session = { userId: "ada" };
const pending = exportData(session);
session.userId = null; // logout happens while the export waits
pending.then(console.log, (error) => console.log(error.message));
```
>
> Status `401` means the request is not authenticated.
>
> 1. Does `tsc` accept this? What prints?
> 2. A teammate proposes copying `session.userId` into a `const` before the `await`. Is that good enough?
> 3. Write your fix.

> [!check]- Answer & Why
>
> 1. It compiles. It prints an error saying `toUpperCase` cannot be read from `null`. `await` suspends the function, other code runs, and the compiler keeps the old narrowing.
> 2. No. The crash disappears, but a logged-out user still gets the export. The copy is type-safe and **out of date**, which is a security defect here.
> 3. Read and check again after the wait:
>
> 
>
```ts
async function exportData(session: Session): Promise<string> {
  if (session.userId === null) return "401";
  await writeAuditLog();
  const userId = session.userId; // fresh read: string | null
  if (userId === null) return "401";
  return `export for ${userId.toUpperCase()}`;
}
```
>
> The first check avoids logging work for logged-out callers. The second decides whether to release data. This fixes the case where the shared object changes during the wait; a real server must also confirm the session against its session store.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| `possibly 'null'` or `possibly 'undefined'` | Guard it, or supply a fallback with `??` |
| `0`, `""` or `false` is meaningful | Test for absence explicitly |
| A union of primitive kinds | Use `typeof` |
| A union of object shapes | Use `in`, after removing non-objects |
| A check, then a call or `await`, then a use | Ask whether the object could have changed |

**Invariants**

- The declared type is where tracing starts. A narrowed type belongs to a particular line.
- A `return` or `throw` removes that path from the lines below.
- Where paths join, their types combine.

**Error traps**

- `!` performs no runtime check.
- `typeof null` is `"object"`.
- `in` proves a property name exists, not that its value has the right type.
- A successful compile does not prove a checked value is still current.

**Recall tomorrow, from memory:** write one function that narrows `string | number | null` to all three members, and label the type on every line. Then explain why `if (value)` would be the wrong first test.
