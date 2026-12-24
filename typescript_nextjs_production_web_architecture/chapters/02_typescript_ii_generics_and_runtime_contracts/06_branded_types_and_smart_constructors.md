## Branded Types and Smart Constructors

### Advance Organizer

**Where you are.** This is the last step of "generics and runtime contracts". In the previous unit (Schema-First Contracts), you wrote a schema once, used it to check `unknown` data while the program ran, and derived the TypeScript type from it.

**The problem.** After a check succeeds, you often hold a plain `string` again. The checker (`tsc`) does not remember that you checked it, or whether it is a user id, an order id, or an email.

**Why it can happen.** TypeScript uses *structural typing*: it compares what types are made of, not what you named them.

| New term | Plain meaning |
| --- | --- |
| **Brand** | A label that exists only in the type, used to tell apart values that look identical |
| **Smart constructor** | A function that checks a value and, only on success, hands it back with the brand |
| **Invariant** | A fact that stays true about a value everywhere it goes |
| **Intersection `A & B`** | A type whose values must satisfy `A` and also satisfy `B` |

> [!question] Entry Prediction  
> Under strict settings, does `tsc` reject this program? If you run it, what prints?
>
> 
>
```ts
type UserId = string;
type OrderId = string;

function cancelOrder(userId: UserId, orderId: OrderId): string {
  return `user ${userId} cancels order ${orderId}`;
}

const userId: UserId = "u_42";
const orderId: OrderId = "o_7";

console.log(cancelOrder(orderId, userId)); // look closely
```

> [!check]- Answer & Why  
> `tsc` reports **no error**. The program prints `user o_7 cancels order u_42`.
>
> `type UserId = string` creates a second *name* for `string`, not a new set of values. Both parameters accept every string, so swapping them is legal.
>
> In a real app, the swapped values would reach a database `WHERE` clause. The query might match zero rows and silently do nothing, which is harder to notice than a crash.

### Concrete-to-Abstract Model

#### Step 1: Attach a different label to each type

```ts
type UserId  = string & { readonly __brand: "UserId" };
type OrderId = string & { readonly __brand: "OrderId" };
```

Read the first line as "a string that also carries the label `UserId`". The labels are two different literal types, so neither branded type fits where the other is required.

| Can a value of this type (row) go where this is required (column)? | `string` | `UserId` | `OrderId` |
| --- | --- | --- | --- |
| `string` | yes | **no** | **no** |
| `UserId` | yes | yes | **no** |
| `OrderId` | yes | **no** | yes |

In set terms, every `UserId` is a `string`, but not every `string` is a `UserId`. You can write the pattern once with type parameters:

```ts
type Brand<T, Name extends string> = T & { readonly __brand: Name };
```

#### Step 2: Ask where a branded value can come from

No real string has a `__brand` property. The label is a claim that only the checker sees, so an ordinary string never matches it. To create a branded value yourself, you use an assertion (`as`), which tells the checker to trust you without testing anything.

That makes `as` risky, so you put it in **one place, directly after a real test**. That function is the smart constructor. It is the hand-written parser you already know (`unknown` in, trusted value out), except that the output type now remembers the check.

```mermaid
flowchart LR
    raw["unknown input<br/>request body, URL, database row"] --> check{"parseEmail<br/>does the test pass?"}
    check -->|no| fail["Result with ok: false"]
    check -->|yes, then as Email| email["Email"]
    email --> send["sendWelcome needs an Email"]
    plain["plain string"] -.->|type error| send
    forged["wrong cast, or any"] -.->|skips the test| send
```

#### Step 3: State the invariant

> **If** every `Email` in the program was produced by `parseEmail`, **then** any function that receives an `Email` may rely on whatever `parseEmail` tested.

The *if* matters. TypeScript enforces "you cannot pass a `string` here". It does not prove that every `Email` came from your parser. Your code organisation has to guarantee that part.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: ids and email in one runnable file

In a new empty folder, using Node 24 or newer (which runs `.ts` files directly):

```bash
npm init -y
npm install --save-dev typescript
```

Save this as `brands.ts`. The comment `// @ts-expect-error` tells `tsc` that the next line **must** have a type error, and to complain if it does not. It lets you test that a mistake is rejected.

```ts
type Brand<T, Name extends string> = T & { readonly __brand: Name };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;
type Email = Brand<string, "Email">;

type Result<T> = { ok: true; value: T } | { ok: false; error: string };

// Smart constructors: the only places that write `as` for these brands
function parseUserId(input: unknown): Result<UserId> {
  if (typeof input !== "string" || !input.startsWith("u_") || input.length < 3) {
    return { ok: false, error: "not a user id" };
  }
  return { ok: true, value: input as UserId };
}

function parseOrderId(input: unknown): Result<OrderId> {
  if (typeof input !== "string" || !input.startsWith("o_") || input.length < 3) {
    return { ok: false, error: "not an order id" };
  }
  return { ok: true, value: input as OrderId };
}

function parseEmail(input: unknown): Result<Email> {
  if (typeof input !== "string") return { ok: false, error: "not a string" };
  const text = input.trim();
  const parts = text.split("@"); // "a@b.co" becomes ["a", "b.co"]
  const local = parts[0];
  const domain = parts[1];
  if (parts.length !== 2 || !local || !domain ||
      !domain.includes(".") || text.includes(" ")) {
    return { ok: false, error: "not email-shaped" };
  }
  return { ok: true, value: text as Email };
}

function cancelOrder(userId: UserId, orderId: OrderId): string {
  return `user ${userId} cancels order ${orderId}`;
}

const u = parseUserId("u_42");
const o = parseOrderId("o_7");

if (u.ok && o.ok) {
  console.log(cancelOrder(u.value, o.value));
  // @ts-expect-error: swapped ids must not type-check
  cancelOrder(o.value, u.value);
  console.log(typeof u.value, JSON.stringify(u.value), u.value.__brand);
}

console.log(parseEmail("  ada@example.com "));
console.log(parseEmail("ada.example.com"));
console.log(parseEmail("nobody@no-such-domain.invalid"));
console.log(parseEmail("x@."));
```

Check first, then run:

```bash
npx tsc --noEmit --strict --target es2022 brands.ts   # silence means it passed
node brands.ts
```

```plaintext
user u_42 cancels order o_7
string "u_42" undefined
{ ok: true, value: 'ada@example.com' }
{ ok: false, error: 'not email-shaped' }
{ ok: true, value: 'nobody@no-such-domain.invalid' }
{ ok: true, value: 'x@.' }
```

#### Why each decision was made

| Decision | Reason |
| --- | --- |
| Input is `unknown` | The parser must accept anything and is forced to test before using it |
| Return a `Result` | Bad input is expected, so the caller has to handle it |
| Return `text`, not `input` | The branded value is exactly the trimmed text that was tested |
| `as` comes after the `if` | Only values that survived the test get the label |
| `cancelOrder` takes branded types | It does not repeat the tests, and it rejects unparsed strings |

To keep this discipline in a project, put the `Email` type and `parseEmail` together in `email.ts`. Other files import them and never write `as Email`. TypeScript cannot forbid that cast, so search for it during review. `grep`, a terminal command that searches file contents, does this: `grep -rn "as Email" --include="*.ts" --exclude-dir=node_modules .`

#### The same idea with a schema library

Zod can create the brand for you:

```ts
import { z } from "zod";

const EmailSchema = z.email().brand<"Email">();
type Email = z.infer<typeof EmailSchema>;

const checked = EmailSchema.safeParse("ada@example.com");
if (checked.success) {
  const email: Email = checked.data;
}
```

Zod's documentation says that branding exists only for the type checker and leaves the parse result unchanged. Zod's email test differs from the hand-written one (for example, this schema does not trim spaces). Choose **one** definition of `Email` per project. [docsearch.algolia.com](https://docsearch.algolia.com/mcp/docs/repo/colinhacks/zod)

#### Faded practice: a page size

A URL asks for `20` items per page. You want to allow only whole numbers from 1 to 100 to reach the database.

> [!question] Fill the two blanks, then answer the follow-up
>
> 
>
```ts
type PageSize = Brand<number, "PageSize">;

function parsePageSize(input: unknown): Result<PageSize> {
  if (typeof input !== "string") return { ok: false, error: "missing" };
  const n = Number(input); // text from the URL becomes a number
  if (______________________) {
    return { ok: false, error: "must be a whole number from 1 to 100" };
  }
  return ______________________;
}
```
>
> Follow-up: if `size` is a `PageSize`, what is the type of `size + 1`?

> [!check]- Answer & Why
>
> 
>
```ts
if (!Number.isInteger(n) || n < 1 || n > 100) {
  return { ok: false, error: "must be a whole number from 1 to 100" };
}
return { ok: true, value: n as PageSize };
```
>
> `Number.isInteger` rejects `2.5` and also `NaN` (the result of `Number("abc")`). The lower bound rejects the empty string, because `Number("")` is `0`.
>
> `size + 1` has type **`number`**. Arithmetic produces a new value that nobody has tested; it could be 101. Losing the brand is correct, and you must parse again to get it back.

#### Misconception 1: "A brand adds a field to the value"

The output line `string "u_42" undefined` refutes this. The value is an ordinary string, its JSON is an ordinary JSON string, and the property is not there. Types are erased before the code runs.

Two consequences follow:

- You cannot test a brand at runtime. `if (value.__brand === "Email")` is always false. Run the parser instead.
- A brand does not travel through JSON, a network request, or a database. Whoever receives the value must parse it again.

Notice that `tsc` allowed `u.value.__brand`, even though nothing is there. A stricter version of the helper prevents that:

```ts
declare const brandKey: unique symbol;
type Brand<T, Name extends string> = T & { readonly [brandKey]: Name };
```

`declare const` tells the checker to assume a constant exists without creating one. `unique symbol` makes it a property key unlike any other. Since `brandKey` does not exist at runtime, use it only inside the type. Put these lines in their own module without exporting `brandKey`, and other files cannot name the property.

#### Misconception 2: "An `Email` brand means the address is real and belongs to the user"

`nobody@no-such-domain.invalid` passed, although names ending in `.invalid` are reserved and cannot receive mail. `x@.` passed too. **The brand promises what the `if` statement tested, not what the word "Email" suggests.**

| Claim | What can establish it |
| --- | --- |
| The text has an email shape | `parseEmail` |
| The address accepted a message | Sending mail and receiving evidence of delivery |
| This user can read that inbox | The user returns a secret that was sent only to that address |

The last claim deserves its own type, created only by the function that checks the returned secret against your stored record:

```ts
type VerifiedEmail = Email & { readonly __verified: true };
```

A `VerifiedEmail` works wherever an `Email` is required, but not the reverse. Use a different property name here. Applying the `__brand` helper a second time would demand two conflicting labels on one property, and the type would collapse to `never`.

#### Boundary conditions: when the guarantee breaks

| Situation | What happens | Defence |
| --- | --- | --- |
| `"junk" as Email` | Compiles; the brand is forged | Keep casts inside constructors |
| A value of type `any`, such as `JSON.parse(...)` returns | Fits any branded type, with no cast visible | Store it as `unknown`, then parse |
| A branded array or object is changed later | The label stays although the fact may be false | Brand primitives or read-only data |
| A fact can expire ("this record exists") | The brand records only the past check | Check again at the moment of use |

Brands are worth adding where mixing up values or skipping a check would cause harm. A display label used in one function usually needs none.

### Exit Check (Production & Transfer)

Answer all three without looking back. Write the code before opening each key.

> [!question] 1. Explain the leak  
> `sendWelcome` requires an `Email`. This code passes `tsc`, yet it can send `"junk"`. Why? Rewrite it safely.
>
> 
>
```ts
const body = JSON.parse(requestText);
sendWelcome(body.email);
```

> [!check]- Answer & Why  
> `JSON.parse` returns `any`, which switches checking off. So `body.email` is also `any` and fits `Email` without a test.
>
> 
>
```ts
const body: unknown = JSON.parse(requestText);
if (typeof body === "object" && body !== null && "email" in body) {
  const email = parseEmail(body.email);
  if (email.ok) sendWelcome(email.value);
}
```
>
> Annotating `unknown` restores checking, the guards narrow the shape, and the constructor earns the brand. `JSON.parse` can also throw on malformed text; production code must catch that and reject the request.

> [!question] 2. Build it from nothing  
> Money is stored as a whole number of cents. Write a `Cents` type, `parseCents`, and `addCents`. Negative and fractional amounts are invalid. Explain why `addCents` cannot simply return `a + b` as `Cents` with no further thought.

> [!check]- Answer & Why
>
> 
>
```ts
type Cents = Brand<number, "Cents">;

function parseCents(input: unknown): Result<Cents> {
  if (typeof input !== "number" || !Number.isSafeInteger(input) || input < 0) {
    return { ok: false, error: "not a valid amount" };
  }
  return { ok: true, value: input as Cents };
}

function addCents(a: Cents, b: Cents): Result<Cents> {
  return parseCents(a + b);
}
```
>
> `a + b` is a plain `number`. Two valid amounts can add up to a number too large for JavaScript to represent exactly. `Number.isSafeInteger` tests for that, so sending the sum back through the constructor preserves the invariant. Writing `(a + b) as Cents` would skip the test.

> [!question] 3. Transfer to security  
> A browser sends an order id. `parseOrderId` succeeds. Your teammate says, "It is a valid `OrderId`, so delete that order." What is missing?

> [!check]- Answer & Why  
> Permission. The parser tested the **shape** of the text. It did not establish that the order exists or that this user may delete it. The client can send any well-shaped id, including someone else's.
>
> Your server must determine who is logged in (not from a user id the browser typed into the request) and require ownership as part of the delete: delete the row where the order id matches **and** the order's user id matches the logged-in user. Treat "zero rows deleted" as a refusal or "not found".

### Retention Anchors

**Core primitives**

- Brand: `T & { label }`, a distinction that exists only in the type.
- Smart constructor: `unknown` -> real test -> `as Brand` -> `Result`.
- Invariant: the specific fact the constructor tested.

**Causal edges**

- Structural typing -> same-shaped ids can be swapped -> different brands stop the swap.
- Plain `string` does not fit `Email` -> callers must obtain one -> the parser is the intended route.
- Type erasure -> no runtime label -> parse again wherever data re-enters.

**Boundary conditions**

- A wrong cast or an `any` can forge a brand.
- A brand proves no more than its test, and a later change can make that fact false.
- A brand is not proof of existence, ownership, or permission.
