## Generic Functions Keep Relationships

### Advance Organizer

**Where you are.** This is Chapter 2 of 9, *TypeScript II: Generics and Runtime Contracts* (unit 19 of 69).

**What you need from before:**

- **Typing functions (ch01.it04):** you write types for parameters and results, and the checker (`tsc`, the program that reads your types) verifies every call.
- **Discriminated unions (ch01.it06):** a shared field with a fixed value, such as `ok: true` or `ok: false`, tells the checker which variant it is looking at.

**The problem.** You often write one piece of logic that works for many kinds of data: "give me the first item", "sort these into groups". You want to write it **once** without the checker **forgetting what kind of data went in**.

**Three words used throughout:**

| Term | Plain meaning |
| --- | --- |
| **Call site** | The exact place in your code where a function is called |
| **Signature** | The function's header: its name, parameter types, and result type |
| **`T[]`** | "An array whose items all have type `T`", so `number[]` is an array of numbers |

> [!question] Entry Prediction
>
> 
>
```ts
function firstAny(items: any[]): any {
  return items[0];
}

const port = firstAny(["8080", "9090"]);
port.toFixed(2); // toFixed is a method that numbers have
```
>
> 1. Does `tsc` report an error?
> 2. What happens when Node runs it?
> 3. What information did the signature throw away?

> [!check]- Answer & Why
>
> 1. **No error.** `any` switches checking off (ch01.it07), so `port.toFixed` is accepted.
> 2. **It crashes** with `TypeError: port.toFixed is not a function`. The value is the string `"8080"`. Types are erased before the program runs (ch01.it01), so nothing converts it or guards it.
> 3. It threw away the **link between input and output**. You knew that an array of strings goes in, so a string comes out. `any[] -> any` says nothing of the kind.

---

### Concrete-to-Abstract Model

#### Step 1: Three attempts at "first item"

**Attempt A, one copy per type.** This is safe, but you need a new copy for every type.

```ts
function firstString(items: string[]): string | undefined { return items[0]; }
function firstNumber(items: number[]): number | undefined { return items[0]; }
```

**Attempt B, `unknown`.** This is one copy and still safe, but the caller gets back `unknown` and has to narrow it (check what it is) even though they already knew.

```ts
function firstUnknown(items: unknown[]): unknown { return items[0]; }
```

**Attempt C, a generic function** (a function with a blank in its types, filled in separately for each call):

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}
```

`<T>` declares a **type parameter**: a named placeholder for a type. Read the signature as: "Pick some type `T`. I take an array of `T`, and I return a `T` or `undefined`."

A normal parameter receives a **value** when the program runs. A type parameter receives a **type** while the checker reads your code. The type that fills the blank is called the **type argument**.

Why write `| undefined`? The array may be empty. With `strict` alone, the checker treats `items[0]` as just `T`, so you have to state the empty case yourself.

#### Step 2: Inference from arguments

You rarely fill in the blank by hand. The checker **infers** it (works it out) by matching the argument's type against the parameter's type.

| Call | Argument type | Inferred `T` | Result type |
| --- | --- | --- | --- |
| `first([10, 20])` | `number[]` | `number` | `number | undefined` |
| `first(["8080", "9090"])` | `string[]` | `string` | `string | undefined` |
| `first([1, "two"])` | `(string | number)[]` | `string | number` | `string | number | undefined` |
| `first([])` | `never[]` | `never` | `undefined` |

In the last row there are no items, so `T` is `never` (the empty set of values). `never | undefined` simplifies to `undefined`.

> [!question] Quick prediction  
> Given `function pair<T>(a: T, b: T): T[]`, what happens with `pair(1, "a")`?

> [!check]- Answer & Why  
> **It is a compile error:** `Argument of type 'string' is not assignable to parameter of type 'number'`. Both parameters must share one `T`. The checker takes `number` from the first argument, and then `"a"` does not fit. It does not automatically widen two separate arguments into `string | number`. A single mixed array, as in the table above, is different because the array itself already has a union item type.

#### Step 3: Constraints with `extends`

Now find an item by its `id`. Inside the function you need to read `item.id`, but a bare `T` could be a number, which has no `id`. A **constraint** states the minimum that `T` must have.

```ts
function findById<T extends { id: string }>(items: T[], id: string): T | undefined {
  for (const item of items) {
    if (item.id === id) return item; // allowed: every T has id
  }
  return undefined;
}

const users = [{ id: "u1", name: "Ana" }, { id: "u2", name: "Ben" }];
const found = findById(users, "u2");
if (found) console.log(found.name); // name is still known
```

Read `T extends { id: string }` as "`T` must be **assignable to** `{ id: string }`". This is the subset idea you already know. It does not involve classes or inheritance.

Compare a version without the type parameter:

```ts
function findPlain(items: { id: string }[], id: string): { id: string } | undefined
```

It accepts `users`, but the result only promises `id`, so reading `.name` is an error. **The constraint sets the entry requirement, and `T` remembers everything else.**

#### The structure

```mermaid
flowchart TD
  A["Call: findById(users, 'u2')"] --> B["users has type: array of { id, name }"]
  B -->|"match against T[]"| C["Solve: T = { id, name }"]
  C --> D{"Is T assignable to { id: string }?"}
  D -->|yes| E["Result type: T or undefined, name is kept"]
  D -->|no| F["Compile error at the call site"]
```

> **Invariant:** a useful type parameter **connects at least two places** in a signature: input to output, or input to input. Each call chooses `T`, and every `T` in that call means the same type.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: `groupBy`

**Goal:** sort any list into named buckets.

**One new tool first.** A `Map` is a built-in lookup box that stores values under keys. `new Map<string, number>()` creates an empty one with string keys and number values. `.set(key, value)` stores, and `.get(key)` returns the value or `undefined`.

```ts
function groupBy<T>(
  items: T[],
  getKey: (item: T) => string,
): Map<string, T[]> {
  const groups = new Map<string, T[]>();
  for (const item of items) {
    const key = getKey(item);
    const bucket = groups.get(key);
    if (bucket === undefined) {
      groups.set(key, [item]);
    } else {
      bucket.push(item); // push adds to the end of an array
    }
  }
  return groups;
}
```

**Why it is built this way:**

| Step | Decision | Cause |
| --- | --- | --- |
| 1 | Items get type `T` | The function never cares what an item is |
| 2 | `getKey` takes a `T` | It must receive the same kind of item as the list holds |
| 3 | The key is plain `string` | The key type is fixed, so it needs no placeholder |
| 4 | Buckets are `T[]` | What goes in must come out unchanged |
| 5 | Missing bucket is checked | `.get` can return `undefined` |

**At the call site:**

```ts
type Order = { id: string; status: "open" | "paid"; total: number };
const orders: Order[] = [
  { id: "o1", status: "open", total: 40 },
  { id: "o2", status: "paid", total: 15 },
  { id: "o3", status: "open", total: 5 },
];

const byStatus = groupBy(orders, (order) => order.status);
console.log(byStatus.get("open")); // orders o1 and o3
```

The trace runs like this:

1. `orders` is `Order[]`, so `T = Order`.
2. That answer flows into the callback, so `order` is an `Order` without any annotation.
3. `byStatus` is `Map<string, Order[]>`.

Note the limit: the key type is `string`, not `"open" | "paid"`, because the signature asked only for a string.

#### Faded Example: `Result` helpers

A type alias can have a type parameter too, just as `Promise<T>` does. Here `Result<T>` is a discriminated union to practise on. When to choose it over `throw` is a later topic.

```ts
type Result<T> =
| { ok: true; value: T }
| { ok: false; error: string };

function ok<T>(value: T): Result<T> {          // done for you
  return { ok: true, value };
}
```

> [!question] Faded step  
> `mapResult` changes the value inside a successful result and passes a failure through. The value may change type, for example from string to number. Fill in the four blanks.
>
> 
>
```ts
function mapResult<T, ___>(
  result: Result<T>,
  transform: (value: ___) => U,
): Result<___> {
  if (!result.ok) return result;
  return { ok: true, value: ___ };
}
```
>
> Then predict the type of `mapResult(ok("8080"), (text) => Number(text))`.

> [!check]- Answer & Why
>
> 
>
```ts
function mapResult<T, U>(
  result: Result<T>,
  transform: (value: T) => U,
): Result<U> {
  if (!result.ok) return result;
  return { ok: true, value: transform(result.value) };
}
```
>
> - **Two parameters** are needed because two types may differ: `T` goes in and `U` comes out.
> - **`return result` is allowed** because after `!result.ok`, the checker has narrowed it to `{ ok: false; error: string }`. That variant contains no `T`, so it fits `Result<U>`.
> - **The call has type `Result<number>`.** `ok("8080")` gives `T = string`, and `Number` returns a number, so `U = number`.

> [!question] Unfaded step  
> Write `unwrapOr`: it returns the success value, or a fallback you supply. How many type parameters does it need?

> [!check]- Answer & Why
>
> 
>
```ts
function unwrapOr<T>(result: Result<T>, fallback: T): T {
  return result.ok ? result.value : fallback; // condition ? if true : if false
}
```
>
> **One.** The value inside, the fallback, and the return value must all be the same type, so one name links all three.

#### Misconception 1: "A generic `T` behaves like `any`"

```ts
function shout<T>(x: T) { return x.toUpperCase(); }
// error: Property 'toUpperCase' does not exist on type 'T'.

function fallback<T>(x: T): T { return "none"; }
// error: Type 'string' is not assignable to type 'T'.
```

Inside the body, you must write code that works for **every** `T` a caller could choose. A caller may choose `number`.

|  | `any` | `unknown` | `T` |
| --- | --- | --- | --- |
| Use `.toUpperCase()` directly? | Yes, unchecked | No, narrow first | No, unless a constraint promises it |
| What does the caller get back from a function returning it? | `any` | `unknown` | The type chosen for that call |

#### Misconception 2: "The function can inspect `T` at runtime"

```ts
function check<T>(x: T) {
  if (T === String) {}
  // error: 'T' only refers to a type, but is being used as a value here.
}
```

`T` is erased along with all other types. After erasure, `first` is only:

```js
function first(items) {
  return items[0];
}
```

You **can** inspect the value, as in `typeof x === "string"`. If behaviour must vary by caller, pass in something that exists at runtime. `groupBy` does this: `getKey` is a real function that the program can call.

#### Boundary: a type parameter used once

```ts
function readSettings<T>(text: string): T {
  return JSON.parse(text);
}
const settings = readSettings<{ port: number }>('{"port":"oops"}');
```

`T` appears only in the result, so there is no argument to infer it from and nothing to relate it to. The caller simply **declares** what came out, and nothing checks it. `settings.port` is typed `number` but holds `"oops"`. This is `as` in disguise. Return `unknown` instead and narrow it.

"Used once" is a warning sign rather than an absolute rule. `function emptyList<T>(): T[] { return []; }` is harmless, because an empty array contains no value that could contradict `T`.

---

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] 1. Causal explanation  
> `first<T>` and `readSettings<T>` both return something involving `T`. Why is one trustworthy and the other not? Answer in terms of where `T` comes from.

> [!check]- Answer & Why  
> In `first`, `T` is **inferred from a value you actually pass in**, and the body hands back an item from that same array. The type and the value travel together.
>
> In `readSettings`, the only input is `text: string`, which says nothing about `T`. The caller invents `T`, and `JSON.parse` returns `any`, which is accepted as anything. The claim and the value are never compared, at check time or at runtime.

> [!question] 2. Novel application  
> In a new folder with no `tsconfig.json`, create `newest.ts`. Write `newest`, which returns the item with the largest `createdAt` number, or `undefined` for an empty array. It must accept any item shape that has `createdAt`, keep the item's other fields, and use no `any` and no `as`.
>
> Then predict the types of `k` and `l`:
>
> 
>
```ts
const k = newest([{ createdAt: 5, title: "a" }, { createdAt: 9, title: "b" }]);
const l = newest([]);
console.log(k, l);
```
>
> Check your work (Node 22.18 or newer runs `.ts` files directly, without type-checking them):
>
> 
>
```bash
npm install --save-dev typescript
npx tsc --noEmit --strict --target es2022 newest.ts
node newest.ts
```

> [!check]- Answer & Why
>
> 
>
```ts
function newest<T extends { createdAt: number }>(items: T[]): T | undefined {
  let best: T | undefined = undefined;
  for (const item of items) {
    if (best === undefined || item.createdAt > best.createdAt) {
      best = item;
    }
  }
  return best;
}
```
>
> - **The constraint** is what permits reading `item.createdAt`.
> - **Returning `T`**, not `{ createdAt: number }`, keeps `title` available to the caller.
> - **`k`** is `{ createdAt: number; title: string } | undefined`. At runtime it is the item titled `"b"`.
> - **`l`** is `undefined`, because an empty literal gives `T = never`.
> - The type says `k` *may* be `undefined` even though you can see two items. The signature accepts any array, including an empty one.

**Gate:** move on only if your version type-checks, prints the expected item, and you predicted both types. If not, redraw the diagram for your `k` call and try again tomorrow from a blank file.

---

### Retention Anchors

**Core primitives**

- **Type parameter `<T>`:** a named blank for a type, filled once per call.
- **Inference:** the checker fills the blank by matching argument types to parameter types.
- **Constraint `T extends X`:** `T` must be assignable to `X`, so the body may rely on what `X` promises.

**Causal edges**

- Argument type → solves `T` → determines callback parameter types and the result type.
- `T` is opaque in the body → you may use only what every allowed `T` supports.
- Types are erased → `T` cannot drive runtime behaviour, so pass a value or function that can.

**Boundary conditions**

- A generic is worth it when it **relates two or more places**.
- A `T` that appears only in the result is usually an unchecked claim.
- Generics check code that `tsc` can see. They do not verify data arriving from JSON or the network.

**Recall tomorrow:** write `first`, `groupBy`, and `mapResult` from a blank file, and say the inferred type argument aloud for one call of each.
