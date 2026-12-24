## Literals, Unions, and Assignability

### Advance Organizer

In a web application, many values have only a few legal choices: a user's role, an order's state, a request's method. If your code only says "this is some text", a typo such as `"admn"` is accepted. This unit teaches you to say exactly which values are allowed, and to predict what TypeScript will accept.

Two refreshers:

- **Checker vs. runtime:** `tsc` checks types before the program runs, then the types are erased, so the running JavaScript never sees them.
- **Boolean logic:** "A OR B" is true when at least one side is true, while "A AND B" requires both.

The path through this unit is **precise values → sets of values → which assignments are safe**. The next unit applies similar reasoning to objects.

### Entry Prediction

> [!question] Commit before reading on  
> Read `type Size = ...` as "`Size` is a name for this type", and read `|` as "or". Which of lines 1–4 will the checker accept?
>
> 
>
```ts
type Size = "small" | "large";

function demo(word: string, size: Size) {
  const a: string = size;   // 1
  const b: Size = word;     // 2
  const c: Size = "medium"; // 3
  const d: Size = "small";  // 4
}
```

> [!check]- Answer & Why  
> Lines **1 and 4** are accepted. Lines **2 and 3** are rejected.
>
> - Line 1: every `Size` is a piece of text, so it is a `string`.
> - Line 2: `word` could be any text, such as `"banana"`.
> - Line 3: `"medium"` is not one of the two listed choices.
> - Line 4: `"small"` is one of them.
>
> If you accepted line 2, note that the checker cannot assume `word` happens to hold a suitable value.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a drink order that accepts nonsense

Set up a new, empty practice folder (with no `tsconfig.json` file in it):

```bash
mkdir type-sets
cd type-sets
npm init -y
npm install --save-dev typescript
```

Create `order.ts`:

```ts
function order(size: string) {
  console.log("Cup: " + size);
}

order("small");
order("smol"); // typo
```

Check it, then run it (running a `.ts` file directly needs Node.js 22.18 or newer):

```bash
npx tsc --noEmit --strict order.ts
node order.ts
```

Here `--noEmit` means "check only, and write no output files". The checker reports nothing, and the program prints `Cup: smol`. The checker did its job: `"smol"` really is a string. The type you wrote was too broad for your intention.

Now replace the file's contents:

```ts
type Size = "small" | "large";

function order(size: Size) {
  console.log("Cup: " + size);
}

order("small");
order("smol"); // typo
```

The checker now rejects the last line:

```text
error TS2345: Argument of type '"smol"' is not assignable to parameter of type 'Size'.
```

**Why this works, step by step:**

1. `"small"` used as a type means "exactly the text `small`". This is a **literal type**: a type for one specific value.
2. `"small" | "large"` means "either of these". This is a **union type**: a combination of types.
3. `type Size = ...` gives that union a name you can reuse.
4. At each call, the checker asks whether the argument's type fits inside `Size`. `"smol"` does not.

#### Representational: draw the values

A **set** is a collection of distinct items. **A type can be pictured as the set of values it allows.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Nested sets: literal types small and large inside Size, inside string (svg_diagram)" width="100%" style="max-width:640px">  
<title>Set picture of Size (svg_diagram)</title>  
<text x="10" y="18" font-size="15" font-weight="bold" fill="currentColor">Set picture of Size (svg_diagram)</text>  
<rect x="10" y="30" width="620" height="260" rx="20" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="30" y="58" font-size="14" fill="currentColor">string: every possible text</text>  
<rect x="35" y="78" width="420" height="190" rx="18" fill="currentColor" fill-opacity="0.06" stroke="currentColor" stroke-width="2" />  
<text x="55" y="106" font-size="14" fill="currentColor">Size = "small" | "large"</text>  
<ellipse cx="140" cy="190" rx="85" ry="50" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="140" y="195" font-size="15" text-anchor="middle" fill="currentColor">"small"</text>  
<ellipse cx="345" cy="190" rx="85" ry="50" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="345" y="195" font-size="15" text-anchor="middle" fill="currentColor">"large"</text>  
<text x="545" y="130" font-size="15" text-anchor="middle" fill="currentColor">• "medium"</text>  
<text x="545" y="180" font-size="15" text-anchor="middle" fill="currentColor">• "smol"</text>  
<text x="545" y="230" font-size="15" text-anchor="middle" fill="currentColor">• "banana"</text>  
</svg>

| Type | Values in its set |
| --- | --- |
| `"small"` | just `"small"` |
| `"small" | "large"` | `"small"`, `"large"` |
| `string` | every text value, endlessly many |
| `1 | 2 | 3` | the numbers `1`, `2`, `3` |
| `boolean` | `true`, `false` |
| `number` | all JavaScript number values |

#### Where literal types appear without annotations

You have seen that the checker can infer a type when you write none. The keyword you choose changes the result:

```ts
const exact = "small"; // inferred type: "small"
let loose = "small";   // inferred type: string
```

`exact` can never be reassigned, so one value is enough to describe it. `loose` may be reassigned later, so the checker infers the broader `string`. As a result, `exact` fits where a `Size` is expected and `loose` does not.

#### Abstract: the assignability rule

A type `S` is **assignable** to a type `T` when a value of type `S` may be placed where a `T` is expected. A set `S` is a **subset** of `T`, written $S \subseteq T$, when every item in `S` is also in `T`.

For the types in this unit:

$$
S \text{ is assignable to } T \quad \text{exactly when} \quad S \subseteq T
$$

To use the rule, hunt for a **witness**: one value that `S` allows but `T` does not. If you find one, the assignment is rejected. If none can exist, it is accepted.

A union combines sets, so a value belongs to `A | B` if it belongs to `A` **OR** to `B`.

#### Worked example: two directions

```ts
type ReadMethod = "GET" | "HEAD";
type Method = "GET" | "HEAD" | "POST" | "DELETE";
```

Can a `ReadMethod` go where a `Method` is expected?

| Step | Result | Why do this |
| --- | --- | --- |
| 1. List the source | `"GET"`, `"HEAD"` | These are all the values that might arrive. |
| 2. List the target | `"GET"`, `"HEAD"`, `"POST"`, `"DELETE"` | These are all the values the receiver accepts. |
| 3. Seek a witness | none | Both source values are in the target. |
| 4. Decide | **accepted** | $\text{ReadMethod} \subseteq \text{Method}$ |

#### Faded example: your turn

> [!question] Reverse the direction  
> Can a `Method` go where a `ReadMethod` is expected?
>
> 1. Source: `"GET"`, `"HEAD"`, `"POST"`, `"DELETE"`
> 2. Target: `"GET"`, `"HEAD"`
> 3. Witness: ______
> 4. Verdict, and why: ______

> [!check]- Answer & Why  
> 3. `"POST"` (or `"DELETE"`).  
> 4. **Rejected.** Code expecting a `ReadMethod` was promised a reading request. Passing any `Method` could hand it `"DELETE"`. One witness is enough, even though two source values would be fine.

### First-Principles Mechanism & Misconceptions

#### Why the checker demands a subset

The checker does not run your program to discover which value arrives. At a boundary such as a function parameter, it works from the declared types. The receiving code relies on getting a value from `T`, so the promise must hold for **every** value that `S` allows, not merely some of them.

Arrows below mean "is assignable to":

```mermaid
graph BT
    A["'small'"] --> S["Size: 'small' or 'large'"]
    B["'large'"] --> S
    S --> T["string"]
    M["'medium'"] --> T
```

You can follow arrows upward, from narrow to broad. There is no automatic route back down.

#### Misconception 1: "`A | B` gives me the abilities of both"

A **method** is a function attached to a value and called with a dot, as in `"hi".toUpperCase()`.

> [!question] Predict, then repair  
> Does this pass the checker? If not, change the function body so it returns uppercase text for either kind of ID.
>
> 
>
```ts
function label(id: string | number) {
  return id.toUpperCase();
}
```

> [!check]- Answer & Why  
> **Rejected:**
>
> 
>
```text
error TS2339: Property 'toUpperCase' does not exist on type 'string | number'.
```
>
> The witness is `id = 42`. Numbers have no `toUpperCase` method, so running that call would throw a `TypeError`.
>
> **Repair:** both strings and numbers have `toString()`, which produces a string:
>
> 
>
```ts
function label(id: string | number) {
  return id.toString().toUpperCase();
}
```

The union `A | B` means the value may come from A **or** B. Without further information, an operation must therefore be safe for A **and** for B.

| For a parameter of type `string | number` | Allowed? | Reason |
| --- | --- | --- |
| Pass in `"a7"` | yes | it is in `string` |
| Pass in `42` | yes | it is in `number` |
| Call `.toString()` | yes | both kinds support it |
| Call `.toUpperCase()` | no | numbers lack it |
| Call `.toFixed(2)` | no | strings lack it |

A broader union gives the **caller** more choices and gives the **receiver** fewer guarantees. A later unit shows how to test which kind of value you have.

#### Misconception 2: "A broader type covers the narrower one, so it fits"

> [!question] Predict, then repair  
> Every caller you currently have passes `"member"` to `handle`. Does this pass? If not, repair the declared type.
>
> 
>
```ts
type Role = "member" | "admin";

function grant(role: Role) {
  console.log("Granted: " + role);
}

function handle(requested: string) {
  grant(requested);
}
```

> [!check]- Answer & Why  
> **Rejected:**
>
> 
>
```text
error TS2345: Argument of type 'string' is not assignable to parameter of type 'Role'.
```
>
> `string` includes `"superuser"`, `"Admin"`, and `""`. The current callers do not change what `handle` declares it can receive.
>
> **Repair:** declare `handle(requested: Role)`. Its callers must now supply a `Role`. This works when the value comes from code the checker can verify. Text from outside the program needs a check while the program runs, which is covered later.

"Covers all the needed values" is the wrong direction. The question is whether the **source can produce something extra**.

#### Boundary: where the set picture stops protecting you

Replace `order.ts` with this, then check and run it:

```ts
type Size = "small" | "large";

const body = '{"size":"gigantic"}'; // imagine a browser sent this
const chosen: Size = JSON.parse(body).size;
console.log(chosen);
```

The checker accepts it, and the program prints `gigantic`.

`JSON.parse` returns a value typed as `any`. `any` is a special type that **does not follow the subset rule**: the checker lets it into `Size`, `number`, and the other types in this unit without proof. A later unit covers it in detail.

The security rule to keep: **an annotation on outside data is a claim, not a check.** Types are erased, and a client can send whatever it likes.

One further limit applies when you experiment. Just after you assign to a variable with a union type, the checker may track something more precise than the declared type. A later unit explains this. To test the rules here, use function parameters, as the examples do.

### Contrasting Cases

In each row, a parameter of the source type is assigned to the target type.

| Source → target | Verdict | Reason or witness |
| --- | --- | --- |
| `"small"` → `Size` | ✅ | the one value is listed |
| `Size` → `string` | ✅ | both choices are text |
| `string` → `Size` | ❌ | `"banana"` |
| `true` → `boolean` | ✅ | `true` is in the set |
| `boolean` → `true` | ❌ | `false` |
| `1 | 2` → `number` | ✅ | both are numbers |
| `number` → `1 | 2` | ❌ | `3` |
| `"200"` → `200 | 404` | ❌ | the text `"200"` is not the number `200` |

A useful non-example is a union that **looks** precise but is not:

```ts
type Precise = "small" | "large";          // two values
type Loose = "small" | "large" | string;   // every string
```

`"small"` and `"large"` are already inside `string`, so listing them adds no values. `Loose` accepts `"banana"`.

### Exit Check (Unassisted Production)

Write your answers before opening any key.

> [!question] 1. Mechanism recall  
> Explain why `string` is not assignable to `"on" | "off"`, even if the value happens to be `"on"` during every test run.

> [!check]- Answer & Why  
> Assignability compares what the two types allow, not what was observed in particular runs. `string` allows values such as `"maybe"`, which the target excludes. So `string` is not a subset of `"on" | "off"`, and the receiver's assumption is not guaranteed.

> [!question] 2. Discrimination  
> Mark each numbered line accepted or rejected. Give a witness for each rejection.
>
> 
>
```ts
type Plan = "free" | "pro";
type Tier = "free" | "pro" | "team";

function inspect(plan: Plan, tier: Tier, code: 1 | 2, raw: string) {
  const a: Tier = plan;    // 1
  const b: Plan = tier;    // 2
  const c: number = code;  // 3
  const d: Plan = raw;     // 4
  tier.toUpperCase();      // 5
  code.toUpperCase();      // 6
}
```

> [!check]- Answer & Why
>
> 1. **Accepted:** both plans are tiers.
> 2. **Rejected:** `"team"` is a `Tier` but not a `Plan`.
> 3. **Accepted:** `1` and `2` are numbers.
> 4. **Rejected:** `"gold"` is a string but not a `Plan`.
> 5. **Accepted:** every part of `Tier` is text, so all of them support `toUpperCase`. A union does offer what its parts share.
> 6. **Rejected:** `code` is a number, such as `1`, which has no `toUpperCase`.

> [!question] 3. Novel transfer: model a notification service  
> Requirements:
>
> - A channel is email, SMS, or push.
> - A priority is 1, 2, or 3.
> - A recipient can be any text.
> - A "message channel" is only email or SMS.
>
> Write the named types and the parameter list of a function `send`. Then answer:
>
> - (a) Can a message channel be passed where a channel is expected, and the reverse?
> - (b) A browser sends JSON containing priority `9`. Does your priority type stop it while the program runs?

> [!check]- Answer & Why  
> One good design (your names may differ):
>
> 
>
```ts
type Channel = "email" | "sms" | "push";
type MessageChannel = "email" | "sms";
type Priority = 1 | 2 | 3;

function send(channel: Channel, priority: Priority, recipient: string) {
  console.log(channel, priority, recipient);
}
```
>
> `recipient` stays `string` because its legal values are not a short fixed list.
>
> (a) `MessageChannel` fits into `Channel`, because it is a subset. The reverse is rejected, with `"push"` as the witness.
>
> (b) **No.** The type is erased before the program runs. Parsed JSON typed as `any` can reach `send` with `9` and produce no checker error. The server must check outside data while running.

> [!question] 4. Spiral link: from state trace to type  
> Earlier, you traced how a binding's value changes. Trace both `fails = true` and `fails = false`, then fill the blank with the narrowest union that works. What does your trace show that the type does not?
>
> 
>
```ts
function upload(fails: boolean) {
  let state: ______ = "queued";
  state = "sending";
  if (fails) {
    state = "failed";
  } else {
    state = "saved";
  }
  console.log(state);
}
```

> [!check]- Answer & Why  
> The traces are:
>
> - `true`: `"queued"` → `"sending"` → `"failed"`
> - `false`: `"queued"` → `"sending"` → `"saved"`
>
> The type is `"queued" | "sending" | "failed" | "saved"`, which collects every value from every path.
>
> The trace shows **order**. This type only lists which values are allowed, so assigning `"saved"` and then `"queued"` would still be accepted.

### Retention Anchors

**Primitives**

- A type can be pictured as a set of allowed values.
- A literal type allows one specific value.
- A union `A | B` combines the values of A and B.
- `S` is assignable to `T` when $S \subseteq T$, for the types practised here.

**Causal edges**

- The checker must cover every allowed value → one witness rejects an assignment.
- A union value may be any of its parts → an operation must be safe for all of them.
- `const` cannot be reassigned → a text value is inferred as a literal type.
- Types are erased → outside data needs a check while the program runs.

**Refuted misconceptions**

- ❌ "`A | B` offers everything A has and everything B has." ✅ Without a check, you get only what is safe for both.
- ❌ "A broader type fits where a narrower one is expected." ✅ Narrow fits into broad, not the reverse.

**Boundary:** `any` breaks the set picture. An accepted program is not proof that outside data has the declared type.
