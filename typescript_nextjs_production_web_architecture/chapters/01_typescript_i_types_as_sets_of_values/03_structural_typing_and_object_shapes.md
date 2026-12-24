## Structural Typing and Object Shapes

> **Two refreshers**
>
> - **Assignability:** a type is a set of values, and type `S` is assignable to type `T` when every value in `S` is also in `T`.
> - **References:** a variable holding an object holds a reference to it, so copying the variable does not copy the object.

### Advance Organizer

So far your types have described single values such as `number`, `"admin"`, or `"free" | "pro"`. A web application mostly moves **records**: a user row from a database, or a product sent to a browser.

| Before | **This unit** | Next |
| --- | --- | --- |
| Sets of simple values | **Sets of objects** | Typing functions and async results |

The problem to solve is how to describe a record so that `tsc` catches a missing or wrong field. You also need to know what that check does **not** protect. A secret field can reach the browser while `tsc` reports no error.

**Words used in this unit**

| Word | Meaning | Example |
| --- | --- | --- |
| Member (also "property" or "field") | One named entry in an object | `name: "Ana"` |
| Object literal | An object written out with braces in the code | `{ id: 7 }` |
| Object type (or "shape") | A description of members and their types | `{ id: number }` |
| Compiles | `tsc` reports no error |  |
| Run time | While the program is running, after checking |  |

This is the syntax for naming an object type:

```ts
type PublicUser = { id: number; name: string };
```

It reads: "a `PublicUser` is an object with a number `id` and a string `name`."

> [!question] Entry Prediction  
> Write down your answers before reading on. A **password hash** is a scrambled form of a password that a server stores in place of the password itself.
>
> 
>
```ts
type PublicUser = { id: number; name: string };

const row = { id: 7, name: "Ana", passwordHash: "h4sh-9f2" };

const view: PublicUser = row;                                                // line A
const direct: PublicUser = { id: 7, name: "Ana", passwordHash: "h4sh-9f2" }; // line B

console.log(JSON.stringify(view));                                           // line C
```
>
> 1. Which of lines A and B does `tsc` report as an error?
> 2. What does line C print when the file is run?

> [!check]- Answer & Why
>
> 1. **Only line B.** Both lines supply the same three members, but B writes the object literal directly where a `PublicUser` is expected, which triggers an extra check.
> 2. `{"id":7,"name":"Ana","passwordHash":"h4sh-9f2"}`
>
> The annotation on `view` changes what the checker lets you do with `view`. It does not remove anything from the object. The rest of the unit builds the model behind both answers.

### Intuition to Formalism (Concreteness Fading)

#### Worked Example 1: one type for a set of records

A server has three records. Its code needs to show every person's name, show a nickname when there is one, and switch `active` on and off. No code reads `team`.

```ts
const ana = { id: 1, name: "Ana", active: true };
const ben = { id: 2, name: "Ben", active: false, nickname: "Benny" };
const cam = { id: 3, name: "Cam", active: true, team: "ops" };
```

**Step 1: list every member, then decide from what the code needs.**

| Member | In which records | Decision | Reason |
| --- | --- | --- | --- |
| `id` | all | required, `readonly` | An identity should not be reassigned |
| `name` | all | required | The code always reads it |
| `active` | all | required | The code reads and changes it |
| `nickname` | Ben only | **optional** (`?`) | The code reads it, but it may be absent |
| `team` | Cam only | leave out | No code reads it |

**Step 2: write the type.**

```ts
type User = {
  readonly id: number;   // may not be reassigned through this type
  name: string;
  active: boolean;
  nickname?: string;     // may be absent; if present, must be a string
};
```

**Step 3: check all three records against it.**

```ts
const a: User = ana;
const b: User = ben;
const c: User = cam;   // compiles even though cam has `team`
```

**Step 4: see what the two markers do.**

```ts
a.id = 9;                        // error: Cannot assign to 'id' because it is a read-only property.
a.name = "Anna";                 // allowed
console.log("Hi " + a.nickname); // compiles, prints: Hi undefined
```

- **`readonly`** makes `tsc` reject reassignment of that member.
- **`?`** says the member may be missing. Reading a missing member gives `undefined` at run time. The checker remembers that it may be missing; how your code should test for that comes in a later unit.

> **Run it yourself.** In an empty folder, run `npm install --save-dev typescript`. Save your code as `shapes.ts`. Then run `npx tsc --noEmit --strict shapes.ts` to check without writing output files, and `node shapes.ts` to run. Node 22.18 or newer runs the file by deleting the type annotations. It does **not** check them, so a file with type errors can still run. The error messages in this unit come from TypeScript 7.1.

#### The picture: more members means a smaller set

```ts
type UserRow = { id: number; name: string; passwordHash: string };
```

Figure: set nesting of two object types (svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" fill="none" stroke="currentColor" font-family="sans-serif" font-size="13" role="img">  
<title>Set nesting of object types (svg_diagram)</title>  
<rect x="8" y="10" width="624" height="270" rx="20" stroke-width="2" />  
<text x="28" y="40" fill="currentColor" stroke="none" font-weight="bold">PublicUser: all objects with id: number and name: string</text>  
<circle cx="38" cy="112" r="4" fill="currentColor" />  
<text x="50" y="117" fill="currentColor" stroke="none">{ id: 1, name: "Bo" }</text>  
<rect x="240" y="70" width="374" height="185" rx="16" stroke-width="2" stroke-dasharray="6 4" />  
<text x="258" y="100" fill="currentColor" stroke="none" font-weight="bold">UserRow: also has passwordHash: string</text>  
<circle cx="262" cy="150" r="4" fill="currentColor" />  
<text x="274" y="155" fill="currentColor" stroke="none">{ id: 7, name: "Ana", passwordHash: "h4sh-9f2" }</text>  
<circle cx="38" cy="310" r="4" fill="currentColor" />  
<text x="50" y="315" fill="currentColor" stroke="none">{ id: 3 } is outside both sets: it has no name</text>  
</svg>

Every object in the inner set is also in the outer set. So a `UserRow` is assignable to `PublicUser`, but a `PublicUser` is not assignable to `UserRow`, because it may lack `passwordHash`.

#### The rule

Type `S` is assignable to object type `T` when this holds for **every member of `T`**:

| Member in `T` | What `S` must provide |
| --- | --- |
| Required | The same member name, also required, with an assignable type |
| Optional | Nothing is required. If `S` lists the member, its type must fit |

Only member names and member types are compared. **The name of the type plays no part.** This is **structural compatibility**: types are matched by their structure.

In set terms, assignability means $S \subseteq T$. One extra rule, the **excess property check**, applies on top of this for object literals.

### First-Principles Mechanism & Misconceptions

#### Why compare members?

Code that receives a `PublicUser` is only allowed to use `id` and `name`. Trying `view.passwordHash` gives the error `Property 'passwordHash' does not exist on type 'PublicUser'`. So any object that supplies a suitable `id` and `name` can serve every one of those reads. Extra members and type names make no difference to whether they work.

#### Why are literals treated differently?

When you write a literal directly where a `PublicUser` is expected, no other variable holds that new object. An unlisted member would be unreachable through the type, so it is probably a mistake. TypeScript therefore rejects it.

This catches typos in optional members, which the basic rule would let through:

```ts
const typo: User = { id: 1, name: "Bo", active: true, nickame: "b" };
// error: ... 'nickame' does not exist in type 'User'. Did you mean to write 'nickname'?
```

When the object is already in a variable, other code may rely on its extra members, so passing it along is allowed.

```mermaid
flowchart TD
  A["A value is used where type T is expected"] --> B{"Every required member of T present?"}
  B -- no --> X["Error: missing member"]
  B -- yes --> C{"Each member listed in T has a fitting type?"}
  C -- no --> Y["Error: incompatible member type"]
  C -- yes --> D{"Is the value an object literal written right here?"}
  D -- no --> OK["Compiles"]
  D -- yes --> E{"Does it have a member T does not list?"}
  E -- yes --> Z["Error: excess property"]
  E -- no --> OK
```

#### Misconception 1: "Types with different names are always incompatible"

> [!question] Predict  
> Does this compile? If so, what does it print?
>
> 
>
```ts
type Customer = { id: number; name: string };
type Product  = { id: number; name: string };

function greet(who: Customer): string {
  return "Dear " + who.name;
}

const lamp: Product = { id: 1, name: "Lamp" };
console.log(greet(lamp));
```

> [!check]- Answer & Why  
> **It compiles and prints `Dear Lamp`.**
>
> **Refuted:** `Customer` and `Product` are two names for the same set of objects. The checker compares members, finds `id` and `name` with matching types, and accepts.
>
> **Repair:** if two kinds of record must not be mixed up, their required members must differ. Adding `email: string` to `Customer` would make `greet(lamp)` an error, because `Product` has no `email`.

#### Misconception 2: "A `PublicUser` value holds only `PublicUser`'s fields"

> [!question] Predict  
> A server builds the text it will send to a browser. What is in that text?
>
> 
>
```ts
function toBody(user: PublicUser): string {
  return JSON.stringify(user);
}
const row = { id: 7, name: "Ana", passwordHash: "h4sh-9f2" };
console.log(toBody(row));
```

> [!check]- Answer & Why  
> `{"id":7,"name":"Ana","passwordHash":"h4sh-9f2"}`
>
> **Refuted:** types are erased before the code runs. `JSON.stringify` never sees `PublicUser`. It writes the members the real object has. Anyone using the browser can read what was sent to it.

The cause is visible in the references:

```mermaid
flowchart LR
  R["row: checker knows id, name, passwordHash"] --> O[("One object: id, name, passwordHash")]
  V["user: PublicUser, checker allows id, name"] --> O
  O --> J["JSON.stringify writes all three members"]
```

**Worked Example 2: repair the leak.**

1. **Find the cause.** `user` and `row` refer to one object, and that object contains the hash.
2. **Choose the fix.** You need a *different object* that never receives the hash.
3. **Build it by listing each safe member.**

```ts
const safe: PublicUser = { id: row.id, name: row.name };
console.log(toBody(safe));   // {"id":7,"name":"Ana"}
```

4. **Check the benefit.** `safe` is built from a literal, so adding `passwordHash: row.passwordHash` to it would be an error.

**A tempting fix that fails:**

```ts
const copy: PublicUser = { ...row };  // compiles, and copy still has passwordHash
```

Spread copies all of `row`'s own members. The excess property check does not reject members that arrive through `...row`.

#### Faded Example: your turn, with support

> [!question] Fill the four blanks  
> Every product has a `sku` (a stock code) that never changes. Only some have a `badge`. `costCents` is internal and must not reach the browser.
>
> 
>
```ts
const mug = { sku: "M1", title: "Mug", priceCents: 900, costCents: 300 };
const pen = { sku: "P1", title: "Pen", priceCents: 150, costCents: 40, badge: "new" };

type PublicProduct = {
  ___(1)___ sku: string;
  title: string;
  priceCents: ___(2)___;
  badge___(3)___: string;
};

const safePen: PublicProduct = {
  sku: pen.sku,
  title: pen.title,
  ___(4)___
};
```

> [!check]- Answer & Why
>
> 1. `readonly`, because the stock code is never reassigned.
> 2. `number`, matching both records.
> 3. `?`, because `mug` has no `badge`. Without `?`, `mug` would be missing a required member.
> 4. `priceCents: pen.priceCents, badge: pen.badge`
>
> `costCents` stays on the server because you never copy it. Writing `const out: PublicProduct = pen;` would compile and still carry the cost.

#### Boundary conditions: where the model stops

| You might expect | What actually happens |
| --- | --- |
| The type trims extra members | No. They remain at run time |
| Extra members always pass from a variable | Not if every member of `T` is optional and the value shares **none** of them; `tsc` rejects that as having nothing in common |
| Types check data arriving from a browser | No. Annotations are your claim about it; checking real incoming data needs code that runs |
| `readonly` freezes the object | No. It only restricts writes that `tsc` can see through that type |

### Contrasting Cases

#### Same data, different routes

With `row` and `PublicUser` as above:

| Code | Result | Extra member at run time? |
| --- | --- | --- |
| `const v: PublicUser = row;` | compiles | yes |
| `const v: PublicUser = { ...row };` | compiles | yes |
| `const v: PublicUser = { ...row, extra: 1 };` | **error** on `extra`, written right there | (fix the error) |
| `const v: PublicUser = { id: row.id, name: row.name };` | compiles | **no** |

**Non-example:** `const v: PublicUser = { id: 3 };` is not a case of extra members. It *lacks* `name`, so it fails, and putting it in a variable first would not help.

#### Member types are sets too

```ts
type ProAccount = { id: number; plan: "pro" };
type Account    = { id: number; plan: "free" | "pro" };
```

| Direction | Result | Why |
| --- | --- | --- |
| `ProAccount` to `Account` | compiles | `"pro"` is inside `"free" | "pro"` |
| `Account` to `ProAccount` | error | the plan might be `"free"` |

#### Optional versus required

```ts
type Draft = { title?: string };
type Done  = { title: string };
```

A `Done` value is assignable to `Draft`, because a present title is allowed there. A `Draft` value is **not** assignable to `Done`, because its title may be absent.

#### `readonly` covers one level

```ts
type Team = { readonly lead: { name: string } };
const t: Team = { lead: { name: "Ana" } };

t.lead = { name: "Cam" };  // error: replaces the member `lead`
t.lead.name = "Ben";       // compiles: changes the inner object
```

### Exit Check (Unassisted Production)

Answer without scrolling up. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> In your own words: why can an extra member be an error in a literal but accepted from a variable? What happens to that member at run time?

> [!check]- Answer & Why
>
> - The basic rule asks only that the required members exist with fitting types, so extras are fine.
> - A literal written where the type is expected gets an additional excess property check. No other variable holds it, so an unlisted member is likely a typo or mistake.
> - A variable's object may be used elsewhere with its extra members, so that check is not applied.
> - At run time the member stays on any object that has it. Type annotations are erased and remove nothing.

> [!question] 2. Discrimination  
> Which of A to F compile?
>
> 
>
```ts
type Point  = { x: number; y: number };
type Tagged = { x: number; y: number; tag?: string };

const p3    = { x: 1, y: 2, z: 3 };
const half  = { x: 1 };
const wrong = { x: 1, y: "2" };

const a: Point  = p3;                          // A
const b: Point  = { x: 1, y: 2, z: 3 };        // B
const c: Point  = half;                        // C
const d: Tagged = p3;                          // D
const e: Point  = wrong;                       // E
const f: Tagged = { x: 1, y: 2, tga: "a" };    // F
```

> [!check]- Answer & Why  
> **Only A and D compile.**
>
> - **A:** `x` and `y` fit; `z` is extra, from a variable.
> - **B:** `z` is an excess property in a literal.
> - **C:** required `y` is missing.
> - **D:** `tag` is optional, so it may be absent; `z` passes from a variable.
> - **E:** `y` is a string where a number is required.
> - **F:** `tga` is not listed. The literal check catches the misspelling.

> [!question] 3. Novel transfer  
> A shop server has these records:
>
> 
>
```ts
const o1 = { id: 501, totalCents: 1200, paid: true,  fraudScore: 3 };
const o2 = { id: 502, totalCents: 800,  paid: false, fraudScore: 91, coupon: "SAVE10" };
const o3 = { id: 503, totalCents: 4300, paid: true,  fraudScore: 12 };
```
>
> From a blank file:
>
> 1. Write a type `PublicOrder` that all three fit. `id` must not be reassigned, `paid` may change, code must be able to read `coupon`, and the browser must never receive `fraudScore`.
> 2. Write the code that produces safe JSON text for `o2`.
> 3. Run `tsc` and then `node` to confirm your answer.

> [!check]- Answer & Why
>
> 
>
```ts
type PublicOrder = {
  readonly id: number;
  totalCents: number;
  paid: boolean;
  coupon?: string;
};

const out: PublicOrder = {
  id: o2.id,
  totalCents: o2.totalCents,
  paid: o2.paid,
  coupon: o2.coupon,
};
console.log(JSON.stringify(out));
// {"id":502,"totalCents":800,"paid":false,"coupon":"SAVE10"}
```
>
> - `coupon` is optional because only one record has it.
> - `fraudScore` is absent from the type **and**, more importantly, never copied into `out`.
> - `JSON.stringify(o2)`, `{ ...o2 }`, or `const out: PublicOrder = o2;` would each still carry the score.

> [!question] 4. Spiral link: references  
> Does this compile? What are the two printed values?
>
> 
>
```ts
type Locked = { readonly total: number };
type Open   = { total: number };

const order: Open = { total: 100 };
const view: Locked = order;
order.total = 250;
console.log(view.total);

const back: Open = view;
back.total = 0;
console.log(view.total);
```

> [!check]- Answer & Why  
> **It compiles and prints `250`, then `0`.**
>
> `order`, `view`, and `back` all refer to **one object**. `readonly` blocks `view.total = ...`, but writes through the other two names change what `view` reads. TypeScript also lets a type with a `readonly` member be assigned to the writable version, so `readonly` is not a security barrier. If you need values that later changes cannot affect, make a separate object.

### Retention Anchors

**Primitives**

- **Object type:** the set of objects that have at least the required members, with fitting types.
- **`?`:** the member may be absent.
- **`readonly`:** `tsc` rejects reassignment through this type, one level deep.
- **Excess property check:** unlisted members are rejected in a literal written where the type is expected.

**Causal edges**

- Compatibility depends on members → type names do not separate records.
- More required members → a smaller set → assignable toward fewer requirements.
- Types are erased → extra members survive → `JSON.stringify` can send them.
- Two references, one object → a change through one is seen through the other.
- Need to hide a field → build a new object that lists only the safe members.

**Refuted**

- ~~Different type names mean incompatible types.~~
- ~~A `PublicUser` value contains only `id` and `name`.~~
- ~~`readonly` makes an object unchangeable.~~

**Next:** you will type functions and the results of asynchronous work, using these object shapes as their inputs and outputs.
