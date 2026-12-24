## Conditional Types and infer

### Advance Organizer

You can already build one type from another. *From the previous unit:* `keyof T` gives the key names of an object type, `T[K]` looks up the type stored at a key, and a mapped type builds a new object type by visiting each key.

Those tools transform objects key by key. They do not ask a question such as "**is** this a Promise? If so, what is inside it?" This unit adds that ability, using three ideas:

| New term | Plain meaning |
| --- | --- |
| **Conditional type** | A type that picks one of two types based on a test |
| **`infer`** | A named blank in that test, which TypeScript fills in for you |
| **Distribution** | Running the test once per member of a union (a union is an "A or B" type) |

In a web app, this lets you describe a data-loading function **once** and derive the type of the data it delivers. If the function changes, the derived type changes with it, and `tsc` points at code that no longer fits.

> [!question] Entry Prediction  
> Read `A extends B ? X : Y` as "if `A` fits inside `B`, then `X`, otherwise `Y`".
>
> 
>
```ts
type Label<T> = T extends string ? "text" : "other";

type A = Label<string>;
type B = Label<number>;
type C = Label<string | number>;
```
>
> Write down your answers for `A`, `B`, and `C` before reading on.

> [!check]- Answer & Why  
> `A` is `"text"`. `B` is `"other"`. `C` is `"text" | "other"`.
>
> Many people answer `"other"` for `C`, because `string | number` as a whole does not fit inside `string`. That reasoning about fitting is correct. The surprise is that TypeScript does not test the whole union here. It tests `string` and `number` separately, then combines the two answers.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a choice between two values, then between two types

JavaScript has a one-line form of `if`/`else` called the **ternary**: `condition ? whenTrue : whenFalse`.

```ts
const age = 20;
const group = age >= 18 ? "adult" : "child"; // "adult"
```

A conditional type borrows that shape, but works on types:

```ts
type Group<T> = T extends number ? "numeric" : "non-numeric";
```

Here `extends` asks the **assignability** question you already know: is every value of the left type also a value of the right type? In set terms, is the left set inside the right set?

#### Concrete: the problem that needs a blank

Suppose a function that loads a user returns `Promise<User>`. You want the type you get *after* `await`, which is `User`.

```ts
type User = { id: string; name: string };
type Unwrap<T> = T extends Promise<infer V> ? V : T;

type Loaded = Unwrap<Promise<User>>; // User
```

Read `Promise<infer V>` as a **pattern with a blank**: "Does `T` look like a Promise of *something*? If it does, call that something `V`."

#### Worked Example 1: `Unwrap<Promise<User>>`

| Step | What happens | Why |
| --- | --- | --- |
| 1 | Substitute: `Promise<User> extends Promise<infer V> ? V : Promise<User>` | `T` is replaced by the argument, as a parameter is in a function call |
| 2 | Compare the shapes: `Promise<User>` against `Promise<___>` | The test is an assignability test with one blank |
| 3 | Fill the blank: `V = User` | `User` sits where the blank is |
| 4 | Take the true branch: `V` | The shapes matched |
| 5 | Result: `User` |  |

Now try `Unwrap<number>`. A `number` is not a Promise, so the test fails and you get the false branch, `T`, which is `number`.

#### Worked Example 2: taking apart a two-shape union

In this unit, `Result` is just a name for a union of two object shapes. The field `ok` is the discriminant that tells them apart.

```ts
type Result<V, E> =
| { ok: true; value: V }
| { ok: false; error: E };
```

Indexed access cannot get the value out. `Result<number, string>["value"]` is an error, because only one of the two members has a `value` key. A conditional type can do it:

```ts
type OkValue<R> = R extends { ok: true; value: infer V } ? V : never;

type N = OkValue<Result<number, string>>; // number
```

| Step | Member 1 | Member 2 |
| --- | --- | --- |
| 1. Split the union | `{ ok: true; value: number }` | `{ ok: false; error: string }` |
| 2. Matches `{ ok: true; value: infer V }`? | Yes | No: `ok` is `false` and there is no `value` |
| 3. Branch taken | `V`, with `V = number` | `never` |
| 4. Combine | `number | never` |  |
| 5. Simplify | `number` |  |

Step 5 works because `never` is the empty set. Adding an empty set to a union adds nothing. So **returning `never` for a member removes that member**.

#### Representational: the evaluation procedure

```mermaid
flowchart TD
    A["A conditional type receives an argument"] --> B{"Is the type left of extends a bare T, AND is the argument a union?"}
    B -- "Yes" --> C["Split the union into its members"]
    B -- "No" --> D["Keep the argument whole"]
    C --> E{"For each piece: is it assignable to the pattern?"}
    D --> E
    E -- "Yes" --> F["Fill any infer blanks, take the true branch"]
    E -- "No" --> G["Take the false branch"]
    F --> H["Union the answers (never disappears)"]
    G --> H
```

A **bare** type parameter is `T` written on its own, with nothing around it. `T` is bare. `T[]`, `Promise<T>`, and `[T]` are not.

#### Faded Example: you finish the trace

> [!question] Fill in the blanks
>
> 
>
```ts
type ErrorOf<R> = R extends { ok: false; error: infer E } ? E : never;

type X = ErrorOf<Result<User, "not_found" | "forbidden">>;
```
>
> 1. `R` is bare, so the union splits into ______ members.
> 2. The `ok: true` member gives ______.
> 3. The `ok: false` member fills `E` with ______.
> 4. After combining, `X` is ______.

> [!check]- Answer & Why
>
> 1. **Two** members. Distribution splits only the top-level union. The union inside `error` is part of one member.
> 2. `never`, because `ok: true` does not fit `ok: false`.
> 3. `"not_found" | "forbidden"`. The blank captures whatever type sits in that position, including a union.
> 4. `"not_found" | "forbidden"`, because adding `never` changes nothing.

#### Abstract: the rule

> **`T extends P ? X : Y`** yields `X` if `T` is assignable to the pattern `P`, and `Y` otherwise. Each `infer` name in `P` is filled from `T` and can be used in `X`. If the checked type is a bare type parameter and receives a union, the whole rule runs once per member and the results are unioned.

### First-Principles Mechanism & Misconceptions

#### Why distribution exists

A value of type `string | number` is, at any moment, **either** a string **or** a number. So a useful question is: "for each possibility, what type comes out?" Testing member by member answers that. It is also what lets `OkValue` keep the success member and drop the other one.

#### Misconception 1: "A conditional type branches while the program runs"

> [!question] Predict  
> You save this as `erase.ts`, compile it, and open the JavaScript output. What is left of the conditional type?
>
> 
>
```ts
type Label<T> = T extends string ? "text" : "other";
const a: Label<number> = "other";
console.log(a);
```

> [!check]- Answer & Why  
> **Nothing.** The output is essentially:
>
> 
>
```js
const a = "other";
console.log(a);
```
>
> **Refute:** there is no test left to run. Types are erased, so no `?` or `extends` from the type survives.
>
> **Repair:** a conditional type is a calculation `tsc` performs **while checking** your code. To branch on a real value, you need JavaScript that exists at runtime:
>
> 
>
```ts
function label(x: unknown) {
  return typeof x === "string" ? "text" : "other";
}
```
>
> The type-level `?` chooses a **type**. The runtime `?` chooses a **value**.

To run it yourself, in an empty folder with TypeScript installed:

```bash
npx tsc --strict --target es2022 erase.ts
node erase.js
```

#### Misconception 2: "A union is always tested as one whole"

> [!question] Predict  
> Which of these three lines does `tsc` reject?
>
> 
>
```ts
type Label<T> = T extends string ? "text" : "other";
type Direct = (string | number) extends string ? "text" : "other";

const c1: Label<string | number> = "text";
const c2: Label<string | number> = "other";
const c3: Direct = "text";
```

> [!check]- Answer & Why  
> Only **`c3`** is rejected.
>
> **Refute:** `c1` and `c2` both pass, so `Label<string | number>` must be `"text" | "other"`. The union was not tested as a whole.
>
> **Repair:** distribution is a property of a **bare type parameter** being filled with a union. `Direct` has no type parameter. It tests the whole union once, the test fails, and the result is `"other"`.

Save the code as `probe.ts` and check it with `npx tsc --noEmit --strict probe.ts`. Hovering over a type name in your editor also shows what it evaluates to.

#### Turning distribution off

Square brackets around a type make a **tuple type**: `[T]` means "an array with exactly one item, of type `T`". Wrap **both sides** of `extends`:

```ts
type LabelWhole<T> = [T] extends [string] ? "text" : "other";

type W = LabelWhole<string | number>; // "other"
```

The checked type is now `[T]`, which is not bare, so nothing splits. Wrapping both sides keeps the question the same: a one-item list of `T` fits a one-item list of `string` when `T` fits `string`.

#### Boundary conditions

| Situation | Behavior | Reason |
| --- | --- | --- |
| Bare `T` receives a union | Splits | This is distribution |
| `[T]`, `T[]`, or `Promise<T>` on the left | Does not split | `T` is not bare there |
| Bare `T` receives `boolean` | Splits into `true` and `false` | `boolean` is the union `true | false` |
| Bare `T` receives `never` | Result is `never` | `never` is a union with no members, so there is nothing to test |
| `Label<any>` | `"text" | "other"` | `any` switches checking off, and TypeScript includes both branches |
| `T` not yet known, inside a generic function | Left unevaluated | `tsc` cannot choose a branch yet, so returning `"text"` as `Label<T>` is generally rejected |
| `infer` name used in the false branch | Error | The blank is filled only when the match succeeds |
| `Unwrap<Promise<Promise<string>>>` | `Promise<string>` | Your pattern removes one layer. The built-in `Awaited<T>` removes all of them |

### Contrasting Cases

#### Same branches, different splitting

```ts
type ToList<T>      = T extends unknown ? T[] : never;
type ToListWhole<T> = [T] extends [unknown] ? T[] : never;

type P = ToList<string | number>;      // string[] | number[]
type Q = ToListWhole<string | number>; // (string | number)[]
```

Every type fits `unknown`, so both tests always succeed. The only difference is splitting.

- `P` means "a list of all strings, **or** a list of all numbers".
- `Q` means "one list that may **mix** strings and numbers".

Inside a distributed branch, `T` stands for the **single member** being processed, not the original union.

#### Three jobs side by side

| Definition | Input | Result | What it shows |
| --- | --- | --- | --- |
| `T extends Promise<infer V> ? V : T` | `Promise<string> | number` | `string | number` | **Unwrap:** each member is handled on its own |
| `T extends null | undefined ? never : T` | `string | null` | `string` | **Filter:** `never` removes a member |
| `Promise<T> extends Promise<string> ? "text" : "other"` | `string | number` | `"other"` | **Non-example:** no distribution, because `T` is wrapped |

TypeScript ships filters built this way. `Exclude<T, U>` removes the members of `T` that fit `U`, and `Extract<T, U>` keeps them.

### Exit Check (Unassisted Production)

Answer on paper first. Then confirm with `tsc` or your editor's hover.

> [!question] 1. Mechanism recall  
> Without scrolling up, list the steps for evaluating `F<SomeUnion>` when `F<T>` is a conditional type with a bare `T` and an `infer`. Also state when `never` appears or disappears.

> [!check]- Answer & Why
>
> 1. Split the union into members, because `T` is bare.
> 2. Substitute one member for `T`.
> 3. Test whether it is assignable to the pattern.
> 4. If it is, fill the `infer` blank and take the true branch. If not, take the false branch.
> 5. Union all the results.
>
> A member that produces `never` vanishes from the final union, since the empty set adds nothing. If the **input** is `never`, there are no members to process, so the result is `never`.

> [!question] 2. Discrimination
>
> 
>
```ts
type A<T> = T extends number ? "n" : "x";
type B<T> = [T] extends [number] ? "n" : "x";
type C<T> = T[] extends number[] ? "n" : "x";
```
>
> Evaluate each with `number | boolean`. Then evaluate `A<never>` and `B<never>`.

> [!check]- Answer & Why
>
> - `A<number | boolean>` is `"n" | "x"`. `T` is bare, so it splits into `number`, `true`, and `false`. The answers `"n" | "x" | "x"` simplify to `"n" | "x"`.
> - `B<number | boolean>` is `"x"`. The whole union is tested, and `boolean` does not fit `number`.
> - `C<number | boolean>` is `"x"`. `T[]` is not bare, so there is no split.
> - `A<never>` is `never`. There are no members to test.
> - `B<never>` is `"n"`. The test runs once on the whole type, and the empty set is inside every set.

> [!question] 3. Novel transfer: arrays  
> Write `ElementOf<T>`. For an array type it gives the item type, and for anything else it gives `never`. Then evaluate `ElementOf<string[] | number[] | boolean>`.

> [!check]- Answer & Why
>
> 
>
```ts
type ElementOf<T> = T extends (infer Item)[] ? Item : never;
```
>
> The result is `string | number`. The union splits, `string[]` fills `Item` with `string`, `number[]` fills it with `number`, and `boolean` (as `true` and `false`) matches nothing and yields `never`.
>
> The parentheses mark the blank as the item of an array. This pattern does not match `readonly` arrays. `readonly (infer Item)[]` matches both kinds.

> [!question] 4. Novel transfer: derive an API contract  
> A **contract** here means an agreed description of what goes into an operation and what comes out on success. Given `User`, `Result`, and `OkValue` from above:
>
> 
>
```ts
type GetUser = (input: { id: string }) => Promise<Result<User, "not_found">>;
```
>
> Write `Contract<F>` so that `Contract<GetUser>` is `{ input: { id: string }; data: User }`. Types that are not one-input async functions should give `never`.

> [!check]- Answer & Why
>
> 
>
```ts
type Contract<F> = F extends (input: infer I) => Promise<infer R>
  ? { input: I; data: OkValue<R> }
  : never;
```
>
> - The pattern has **two blanks**: `I` for the input and `R` for what the Promise delivers.
> - `R` is the whole `Result` union. Passing it to `OkValue` puts it into a bare parameter, so it splits there and only `User` survives.
> - Writing `R["value"]` instead would fail, because not every member has `value`.
>
> A note on limits: a function with **no** parameters also fits this pattern, since a callback may ignore arguments. `I` then becomes `unknown`.

> [!question] 5. Spiral link: assignability  
> For each test, written directly with no type parameter, is it true or false? Explain using sets.
>
> 1. `"admin" extends string`
> 2. `string extends "admin"`
> 3. `{ id: string; name: string } extends { id: string }`
> 4. `"admin" | "guest" extends "admin"`

> [!check]- Answer & Why
>
> 1. **True.** The one-value set `"admin"` is inside the set of all strings.
> 2. **False.** Most strings are not `"admin"`.
> 3. **True.** Under structural compatibility, every object with `id` and `name` also has the required `id`.
> 4. **False.** `"guest"` lies outside the target set. With no type parameter, nothing distributes.
>
> A conditional type adds no new notion of "fits". It uses the assignability you learned with literals and unions, then chooses a type based on the answer.

### Retention Anchors

**Primitives**

- `T extends P ? X : Y`: a choice between types, based on assignability.
- `infer V`: a named blank in the pattern `P`, usable only in the true branch.
- Bare `T` plus a union argument: one evaluation per member.
- `[T] extends [P]`: one evaluation of the whole type.

**Causal edges**

- Pattern matches → blank is filled → true branch.
- Member yields `never` → member is removed from the result.
- `T` is wrapped → no split → the union must fit as a whole.
- Input is `never` and `T` is bare → no members → result is `never`.

**Refuted misconceptions**

- ~~Conditional types branch at runtime.~~ `tsc` evaluates them, and they are erased. Runtime choices need runtime code.
- ~~A union is always tested as one whole.~~ A bare type parameter tests each member separately.
