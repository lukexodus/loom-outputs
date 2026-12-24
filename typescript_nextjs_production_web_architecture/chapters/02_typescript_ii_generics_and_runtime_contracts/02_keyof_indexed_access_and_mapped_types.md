## keyof, Indexed Access, and Mapped Types

### Advance Organizer

In **ch02.it01**, a type parameter such as `T` let a function keep a link between its input type and its output type. In this unit you use `T` to **build new object types from existing ones**.

| Step in the map | Question it answers |
| --- | --- |
| Generics (ch02.it01) | How do I keep "what goes in" connected to "what comes out"? |
| **This unit** | How do I compute a related object type without retyping it? |
| Full-stack goal | How do I keep a database row and an API response in step, without leaking secrets? |

**The problem.** A database row for a user has a `passwordHash` (a scrambled fingerprint of the password, kept secret). The browser should receive the user *without* it. If you write both types by hand, they drift apart when the table changes. Deriving one from the other reduces that drift, but it introduces a trap that this unit makes visible.

A **record type** here simply means an object type with named properties.

> [!question] Entry Prediction  
> `Omit<User, "passwordHash">` is a type meaning "`User` without the `passwordHash` property". What do the two `console.log` lines print?
>
> 
>
```ts
type User = { id: number; email: string; displayName: string; passwordHash: string };
type PublicUser = Omit<User, "passwordHash">;

const user: User = { id: 7, email: "ada@example.com", displayName: "Ada", passwordHash: "x9f3-secret" };
const view: PublicUser = user;

console.log(view === user);
console.log(JSON.stringify(view));
```
>
> Write down your answer before reading on.

> [!check]- Answer & Why
>
> 
>
```
true
{"id":7,"email":"ada@example.com","displayName":"Ada","passwordHash":"x9f3-secret"}
```
>
> `view` is the **same object** as `user`. The type annotation changes what the checker lets you *access* through the name `view`. It does not change the object. The secret is still there, and `JSON.stringify` includes it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: `keyof` lists the property names

```ts
type User = { id: number; email: string; displayName: string; passwordHash: string };

type UserKey = keyof User;
// "id" | "email" | "displayName" | "passwordHash"
```

`keyof User` reads as "the union of the property names of `User`". A **union** is a set of allowed alternatives, so `UserKey` accepts exactly those four strings.

#### Step 2: Indexed access looks up a property's type

`T[K]` means "the type stored in `T` under key `K`". It looks like reading a property, but it happens only in the type checker.

```ts
type Id = User["id"];              // number
type IdOrEmail = User["id" | "email"]; // number | string
type AnyValue = User[keyof User];  // number | string
type Nope = User["age"];           // error: no property 'age'
```

#### Worked example: joining the two with generics

```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

Trace the call `getProp(user, "id")`:

| Step | What the checker does | Why |
| --- | --- | --- |
| 1 | Infers `T` = `User` | From the first argument |
| 2 | Requires `K` to be within `keyof User` | The `extends` constraint |
| 3 | Infers `K` = `"id"` | From the second argument |
| 4 | Computes return type `User["id"]` = `number` | Indexed access |

`getProp(user, "age")` fails at step 2. Note that `getProp(user, "passwordHash")` is perfectly legal. `keyof` describes which keys **exist**, not which keys someone is **allowed** to see.

#### Step 3: A mapped type writes one property per key

A **mapped type** is a loop that runs inside the type checker: "for each key in this union, write one property line".

```ts
type Flags<T> = { [K in keyof T]: boolean };
//                 ^ each key      ^ what to write for it

type UserFlags = Flags<User>;
```

Expand it by hand, one key at a time:

```ts
type UserFlags = {
  id: boolean;           // K = "id"
  email: boolean;        // K = "email"
  displayName: boolean;  // K = "displayName"
  passwordHash: boolean; // K = "passwordHash"
};
```

The `in` here is a type-level loop. It is different from the runtime `in` guard you used for narrowing.

If you write `T[K]` on the right side, each property keeps its original type. Adding `?` makes each property optional. When the loop runs over `keyof T`, any `?` or `readonly` already on `T` is carried across.

#### Step 4: Utility types are ready-made derivations

A **utility type** is a generic type that ships with TypeScript.

| Utility | Meaning | Applied to `User` |
| --- | --- | --- |
| `Partial<T>` | Every top-level property becomes optional | `{ id?: number; email?: string; displayName?: string; passwordHash?: string }` |
| `Pick<T, K>` | Keep only the keys in `K` | `Pick<User, "id" | "email">` gives `{ id: number; email: string }` |
| `Omit<T, K>` | Keep every key except those in `K` | `Omit<User, "passwordHash">` gives `{ id: number; email: string; displayName: string }` |

Two of them are short mapped types you can now read:

```ts
type MyPartial<T> = { [K in keyof T]?: T[K] };
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
```

`Omit` behaves like a `Pick` of "all the other keys".

#### Faded example: you finish the expansion

> [!question] Expand `TicketPatch`
>
> 
>
```ts
type Ticket = { id: number; subject: string; open: boolean; internalNote: string };
type TicketPatch = Partial<Pick<Ticket, "subject" | "open">>;
```
>
> Work from the inside out.
>
> 1. `keyof Ticket` is `"id" | "subject" | "open" | "internalNote"` (done for you).
> 2. `Pick<...>` is `{ subject: ______ ; open: ______ }`.
> 3. After `Partial`, write the full object type yourself.

> [!check]- Answer & Why  
> Step 2: `{ subject: string; open: boolean }`. `Pick` copies each chosen value type using `Ticket[P]`.
>
> Step 3: `{ subject?: string; open?: boolean }`. `Partial` adds `?` and leaves the value types alone. `id` and `internalNote` never return, because `Partial` only sees what `Pick` produced.

#### The representation: two separate worlds

```mermaid
flowchart TB
  subgraph CHECK["Check time: tsc reads types, then they are erased"]
    U["type User: 4 keys"] -->|"Pick 3 keys"| P["type PublicUser: 3 keys"]
  end
  subgraph RUN["Run time: Node holds real objects"]
    R["user object: 4 properties"] -->|"annotation only: same reference"| V["view: still 4 properties"]
    R -->|"copy 3 fields: new object"| S["safe: 3 properties"]
    V --> L["JSON.stringify: hash leaks"]
    S --> O["JSON.stringify: no hash"]
  end
  U -. "describes" .-> R
  P -. "describes" .-> S
```

#### The invariant rule

> **Deriving a type changes what the checker knows. Only code that runs changes what an object contains.**  
> To publish a view, do both: derive the type, then **build a new object that names each allowed field**.

```ts
type PublicUser = Pick<User, "id" | "email" | "displayName">;

function toPublicUser(user: User): PublicUser {
  return { id: user.id, email: user.email, displayName: user.displayName };
}
```

---

### First-Principles Mechanism & Misconceptions

#### Why the type cannot remove anything

Two facts you already know combine here:

1. **Type erasure.** Types are removed before the program runs. No `Omit` exists at run time to delete a property.
2. **Structural typing (ch01.it03).** A `User` has every property a `PublicUser` needs, plus one more. So a `User` value is assignable to `PublicUser`.

The extra-property error you have seen applies to **fresh object literals** (an object written right there with `{ ... }`). An existing variable is not checked that way.

#### Misconception 1: "`Omit` removes the hash from the object"

**Predict.** Does copying with spread fix the leak?

> [!question] Spread it first
>
> 
>
```ts
const copy: PublicUser = { ...user };
console.log(JSON.stringify(copy));
```
>
> Does it compile? Does the output contain the hash?

> [!check]- Answer & Why  
> It compiles, and the hash is printed. Spread copies **every** property the object has at run time. The excess property check does not inspect properties that arrive through a spread.

**Refute.** Neither an annotation nor a spread removes a field.

**Repair.** Name the fields you allow, as `toPublicUser` does. Then test the runtime object, because the test sees what actually exists:

```ts
// public-user.ts (place User, PublicUser, and toPublicUser above this)
import { test } from "node:test";
import assert from "node:assert/strict";

test("public view has exactly the allowed keys", () => {
  const user: User = { id: 7, email: "ada@example.com", displayName: "Ada", passwordHash: "x9f3-secret" };
  const keys = Object.keys(toPublicUser(user)).sort(); // real property names, alphabetized
  assert.deepEqual(keys, ["displayName", "email", "id"]);
});
```

Run it in a new folder that has no `tsconfig.json` (recent `tsc` versions refuse file names on the command line when one is present). This was checked with TypeScript 7.1 and Node 22.24.

```bash
npm install --save-dev typescript @types/node   # compiler and Node's type descriptions
npx tsc --noEmit --strict --types node public-user.ts
node public-user.ts                             # Node 22.18+ strips types and runs
```

#### Misconception 2: "`Partial` makes nested objects optional too"

```ts
type Preferences = {
  theme: "light" | "dark";
  alerts: { email: boolean; sms: boolean };
};
type PreferencesPatch = Partial<Preferences>;
```

> [!question] Which lines compile?
>
> 
>
```ts
const a: PreferencesPatch = {};
const b: PreferencesPatch = { alerts: { email: true } };
```

> [!check]- Answer & Why  
> `a` compiles. `b` fails because `sms` is missing. The expansion is:
>
> 
>
```ts
{ theme?: "light" | "dark"; alerts?: { email: boolean; sms: boolean } }
```
>
> The loop runs over the **top-level** keys only. `alerts` may be absent, but if present it must be complete.

This matches how references work (**ch00.it04**). In `{ ...prefs, ...patch }`, a supplied `alerts` object **replaces** the old one as a whole. Spread does not merge inside it.

#### Boundary conditions

| Situation | What breaks | What to do |
| --- | --- | --- |
| `Omit<User, "passwordhash">` (typo) | Compiles with no error and omits nothing | Prefer `Pick`, which rejects unknown keys |
| A new secret column is added to `User` | An `Omit`-based view includes it automatically | Use an **allowlist** (`Pick`: name what is allowed) rather than a **denylist** (`Omit`: name what is banned) |
| A picked property is an object | `Pick` keeps its whole nested type, and copying it copies a reference to the whole object | Copy the nested fields one by one |
| `keyof` on a union of object types | Yields only the keys **all** members share | Derive from each member separately |
| `Partial<User>` given `{ displayName: undefined }` | Accepted under `--strict`, and spreading it overwrites the name with `undefined` | Check for `undefined` when applying; the `exactOptionalPropertyTypes` compiler setting also rejects it |

---

### Contrasting Cases

**Case A: a public view (allowlist plus copy).** This is `toPublicUser` above. The type and the runtime object agree.

**Case B: an update request.** A PATCH request is one that changes only some fields.

```ts
type TicketPatch = Partial<Pick<Ticket, "subject" | "open">>;

function applyPatch(t: Ticket, patch: TicketPatch): Ticket {
  // a ?? b means: use a, unless it is null or undefined, then use b
  return {
    id: t.id,
    subject: patch.subject ?? t.subject,
    open: patch.open ?? t.open,
    internalNote: t.internalNote,
  };
}
```

The client is outside your trust boundary. It can send `internalNote` whatever `TicketPatch` says. This function ignores it because it reads only `subject` and `open`. It does **not** verify that those two values have the right types at run time; the annotation cannot do that.

**Case C: same keys, new value type.**

```ts
type Flags<T> = { [K in keyof T]: boolean };
type TicketEdited = Flags<TicketPatch>;
// { subject?: boolean; open?: boolean }   (the ? marks carried over)
```

**Non-example: a label without a filter.**

```ts
function toPublicUserBroken(user: User): PublicUser {
  return user; // compiles; returns the hash
}
```

| Case | Derives a type? | Controls runtime fields? |
| --- | --- | --- |
| A | Yes | Yes, by naming them |
| B | Yes | Yes, by reading only allowed ones |
| C | Yes | No runtime behavior at all |
| Non-example | Yes | **No** |

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Explain in two sentences why `const view: PublicUser = user` compiles, and why `view` still holds the hash.

> [!check]- Answer & Why  
> It compiles because of structural typing: `user` has all the required properties, and extra ones are allowed on a non-fresh value. It still holds the hash because the annotation is erased and the assignment copies a reference, not a filtered object.

> [!question] 2. Discrimination  
> `User` has a `passwordHash`. Which of these guarantee that the returned object lacks it?
>
> - (a) `return user as PublicUser;`
> - (b) `return { ...user };`
> - (c) `return { id: user.id, email: user.email, displayName: user.displayName };`
> - (d) `const out: Omit<User, "passwordHash"> = user; return out;`

> [!check]- Answer & Why  
> Only (c). (a) and (d) return the same object under a different type. (b) creates a new object but copies every property, including the hash.

> [!question] 3. Novel transfer: write it from a blank file
>
> 
>
```ts
type Product = {
  id: number;
  title: string;
  priceCents: number;
  supplierCostCents: number; // secret
  dimensions: { widthMm: number; heightMm: number };
};
```
>
> 1. Derive `PublicProduct` so that a future secret column is excluded by default.
> 2. Write `toPublicProduct`. Assume `dimensions` may later gain an internal field such as `warehouseBin`.
> 3. Write a mapped type `FieldErrors<T>` with the same keys as `T`, each an optional error message string.
> 4. Expand `FieldErrors<PublicProduct>` by hand.

> [!check]- Answer & Why
>
> 
>
```ts
type PublicProduct = Pick<Product, "id" | "title" | "priceCents" | "dimensions">;

function toPublicProduct(p: Product): PublicProduct {
  return {
    id: p.id,
    title: p.title,
    priceCents: p.priceCents,
    dimensions: { widthMm: p.dimensions.widthMm, heightMm: p.dimensions.heightMm },
  };
}

type FieldErrors<T> = { [K in keyof T]?: string };

// Expansion:
// { id?: string; title?: string; priceCents?: string; dimensions?: string }
```
>
> - `Pick` is an allowlist, so new columns stay out until you name them.
> - Writing `dimensions: p.dimensions` would pass along the whole nested object, including a later `warehouseBin`.
> - `dimensions` becomes a single `string`, because the mapped type replaces each top-level value and does not descend into it.

> [!question] 4. Spiral link (ch01.it03 and ch00.it04)  
> After `const view: PublicUser = user;`, you run `user.passwordHash = "new-secret"`. What does `JSON.stringify(view)` show, and why?

> [!check]- Answer & Why  
> It shows `"new-secret"`. `view` and `user` refer to one object (ch00.it04). `PublicUser` only describes a shape that this object satisfies (ch01.it03).

---

### Retention Anchors

**Primitives**

- `keyof T`: the union of `T`'s property names.
- `T[K]`: the type of the property stored under `K`.
- `{ [K in Keys]: ... }`: one property line per key.
- `Pick` keeps named keys, `Omit` drops named keys, `Partial` makes top-level keys optional.

**Causal edges**

- Types are erased → a derived type removes no data.
- Extra properties are structurally compatible → a full record can pass as a public view.
- Allowlist copy → only named fields reach the response.
- Shallow derivation and shallow copy → nested objects need their own handling.

**Refuted misconceptions**

- ✗ "`Omit` deletes the field." ✓ It only changes the type.
- ✗ "`Partial` reaches into nested objects." ✓ It changes one level.

`` marks the close of this unit.
