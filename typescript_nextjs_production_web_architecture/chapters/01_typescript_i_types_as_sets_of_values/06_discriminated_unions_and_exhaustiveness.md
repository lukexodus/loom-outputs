## Discriminated Unions and Exhaustiveness

### Advance Organizer

**Where you are:** You know that a type is a set of values, and that a union such as `"idle" | "loading"` combines sets.

**Refresher (narrowing):** `tsc` follows your `if` and `switch` statements and shrinks a variable's type inside each branch.

**The problem:** A web page that requests data passes through several *states* (situations it can be in): not started, waiting, succeeded, failed. This sequence is the request's *lifecycle*. If your type allows nonsense such as "waiting and also failed", some code will eventually produce it.

**What you will be able to do:**

- Write a type that allows only the sensible states.
- Make `tsc` point at code you forgot to update when a new state appears.
- Say where that protection stops.

---

### Entry Prediction

> [!question] Commit before reading on  
> A *flag* is a `true`/`false` property. This code uses two flags. A request failed, and the user pressed "Retry".
>
> 
>
```ts
type Flags = {
  isLoading: boolean;
  isError: boolean;
  data?: string;
  errorMessage?: string;
};

function view(s: Flags): string {
  if (s.isError) return `Error: ${s.errorMessage}`;
  if (s.isLoading) return "Loading...";
  return `Data: ${s.data}`;
}

const failed: Flags = { isLoading: false, isError: true, errorMessage: "timeout" };
const retrying: Flags = { ...failed, isLoading: true };
console.log(view(retrying));
```
>
> 1. Does `tsc` report an error?
> 2. What is printed?

> [!check]- Answer & Why
>
> 1. **No error.** `retrying` has two booleans and optional strings, which is all `Flags` asks for.
> 2. **`Error: timeout`**, although a retry is in progress. The spread copied `isError: true`, and nothing required you to reset it.
>
> The type never said that loading and failed exclude each other. That rule existed only in the programmer's head.

---

### Concrete-to-Abstract Model

#### Count what the flags allow

`Flags` has four independent choices: two booleans, and two properties that are each present or absent.

$$
2 \times 2 \times 2 \times 2 = 16 \text{ combinations}
$$

Assume this screen never keeps old data or old errors while reloading. Then only four combinations make sense:

| State | `isLoading` | `isError` | `data` | `errorMessage` |
| --- | --- | --- | --- | --- |
| idle (not started) | false | false | absent | absent |
| loading | true | false | absent | absent |
| success | false | false | present | absent |
| failure | false | true | absent | present |

The other 12 are **illegal states**: combinations the type accepts but your program has no meaning for.

#### The lifecycle you actually mean

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> loading : start
    loading --> success : data arrives
    loading --> failure : request fails
    failure --> loading : retry
    success --> loading : reload
```

The page is in exactly **one** box at a time. The type should say the same thing.

#### One object type per box

```ts
type RequestState =
| { status: "idle" }
| { status: "loading" }
| { status: "success"; data: string }
| { status: "failure"; errorMessage: string };
```

(The `|` before the first line is optional and keeps the list tidy.)

New terms:

- A **variant** is one member of the union. There are four here.
- A **discriminant** is a property that every variant has, with a different literal type in each. Here it is `status`. It works like a label on a box.
- A union with a discriminant is a **discriminated union**.

Recall that the literal type `"success"` is a set holding one value. Because the four `status` sets do not overlap, checking `status` tells `tsc` which variant you have.

**Invariant** (a rule that always holds): a value matches one of the listed variants, and the type offers a property only in the variants where that property has a meaning.

This design idea is called **making illegal states unrepresentable**: you choose types so that nonsense cannot be written down.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example, step 1: try to write nonsense

```ts
const a: RequestState = { status: "success" };
// Error: property 'data' is missing

const b: RequestState = { status: "loading", data: "old" };
// Error: 'data' is not a known property here
```

**Why:** `tsc` reads `status`, picks the matching variant, and checks the object you wrote against it.

#### Step 2: narrow with the discriminant

Reading `state.data` straight away is an error, because three of the four variants have no `data`. You must check the label first.

```ts
function renderMessage(state: RequestState): string {
  switch (state.status) {
    case "idle":
      return "Press Load to start.";
    case "loading":
      return "Loading...";
    case "success":
      return `Got: ${state.data}`;            // data exists here
    case "failure":
      return `Failed: ${state.errorMessage}`; // errorMessage exists here
    default: {
      const unhandled: never = state;         // the check (step 3)
      throw new Error("Unhandled request state");
    }
  }
}
```

**Why `state.data` is allowed under `case "success"`:** only one variant has that label, so `tsc` narrows `state` to it.

#### Step 3: understand `never`

`never` is the type with **no values**: the empty set. Each `case` that returns removes one variant from what is left.

```mermaid
flowchart TD
    A["state: idle, loading, success, failure"] -->|"case idle returns"| B["left: loading, success, failure"]
    B -->|"case loading returns"| C["left: success, failure"]
    C -->|"case success returns"| D["left: failure"]
    D -->|"case failure returns"| E["left: nothing, so the type is never"]
```

Assignability means "is a subset of":

- In `default`, nothing is left, so `state` has type `never`. Assigning it to a `never` variable is fine.
- If even one variant is left, its set is not empty. A non-empty set is not a subset of the empty set, so the assignment is an error.

A `switch` that handles every variant is called **exhaustive**. The `never` line asks `tsc` to prove it. The braces `{ }` keep the variable `unhandled` local to this branch.

#### Step 4: add a variant and predict the error

Add a fifth line to the union:

```ts
| { status: "cancelled" };
```

(Move the final `;` to this new line.)

Reasoning: no `case` removes `"cancelled"`, so it survives to `default`. The error therefore appears **on the `unhandled` line**:

```text
error TS2322: Type '{ status: "cancelled"; }' is not assignable to type 'never'.
```

The message names the forgotten variant. The fix is to add the missing case above `default`:

```ts
    case "cancelled":
      return "Cancelled.";
```

Every `switch` over `RequestState` that has this check will report its own error, which gives you a to-do list.

To try it, save the code as `state.ts` in a folder without a `tsconfig.json`, then run:

```bash
npx tsc --noEmit --strict state.ts
```

#### Faded practice

> [!question] Fill the blanks, then predict  
> Here the discriminant is named `kind`. Any property name works.
>
> 
>
> ```ts
> type Upload =
| { kind: "queued" }
| { kind: "uploading"; percent: number }
| { kind: "done"; /* BLANK A */ };
>
> function label(u: Upload): string {
>   switch (u.kind) {
>     case "queued":
>       return "Waiting";
>     case "uploading":
>       return `${u.percent}%`;
>     case "done":
>       return `Saved at ${u.url}`;
>     default: {
>       const unhandled: /* BLANK B */ = u;
>       throw new Error("Unhandled upload");
>     }
>   }
> }
> ```
>
> **C.** A teammate adds `| { kind: "rejected"; reason: string }`. Which line fails, and what does the message say?

> [!check]- Answer & Why  
> **A:** `url: string`. The `"done"` branch reads `u.url`, so that variant must carry it.
>
> **B:** `never`. It states that no variant should reach this line.
>
> **C:** The `unhandled` line fails with `Type '{ kind: "rejected"; reason: string; }' is not assignable to type 'never'.` No `case` removed `"rejected"`, so the set left in `default` is no longer empty.

#### Misconception 1: "Separate `isLoading` and `isError` flags model state safely"

They do not. Independent flags multiply into combinations, including contradictory ones. Careful `if` ordering only decides which contradiction wins. Every place that updates the state must still remember to reset every other property.

With the union, build each new state from scratch:

```ts
const next: RequestState = { status: "loading" };
```

Avoid spreading the old state into the new one, since that can carry leftover properties with it.

#### Misconception 2: "A `default` branch proves every variant is handled"

A `default` branch only **catches** whatever is left. It proves nothing.

```ts
function shortText(state: RequestState): string {
  switch (state.status) {
    case "success":
      return state.data;
    case "failure":
      return state.errorMessage;
    default:
      return "Loading...";
  }
}
```

> [!question] What happens to a `"cancelled"` state here?

> [!check]- Answer & Why  
> It compiles with no error and shows `Loading...`, possibly forever. The plain `default` accepts any remaining variant. Only an assignment to `never` demands that nothing remains.

If you remove `default` entirely from a function declared to return `string`, a missed variant still causes an error (`TS2366`, "Function lacks ending return statement..."). That backup does not work for functions that return nothing, and its message does not name the variant.

#### Boundary: data from outside is not checked

Types are erased before the program runs. `JSON.parse` turns text into a value that `tsc` cannot inspect, and `tsc` accepts your annotation on trust.

> [!question] Predict both results
>
> 
>
```ts
const first: RequestState = JSON.parse('{"status":"success"}');
console.log(renderMessage(first));

const second: RequestState = JSON.parse('{"status":"paused"}');
console.log(renderMessage(second));
```

> [!check]- Answer & Why  
> Both lines type-check.
>
> - The first prints **`Got: undefined`**. The label matches, but `data` is missing, and nothing checks for it while the program runs.
> - The second **throws `Unhandled request state`**. No `case` matches, so execution reaches `default`.
>
> The `throw` catches unknown labels only. It does not validate the other properties. Exhaustiveness is a promise about values that truly match the union. Checking outside data is a separate job, covered later in the course.

Two more limits:

- **Transitions are not controlled.** The union limits which states exist, not their order. Code can still jump from `idle` directly to `success`.
- **Extra properties can exist on the object.** Because compatibility is structural, this compiles:

```ts
const draft: { status: "loading"; data: string } = { status: "loading", data: "old" };
const s: RequestState = draft;
```

Code that treats `s` as `RequestState` still cannot read `data` in the loading branch. The guarantee concerns what your code may rely on, not every byte the object holds.

---

### Exit Check (Production & Transfer)

Work without looking back. Write your answers before opening the key.

> [!question] Model a login session  
> A *session* is the server's record of who is visiting. An app currently uses:
>
> 
>
```ts
type OldSession = {
  isLoggedIn: boolean;
  isExpired: boolean;
  userId?: string;
  expiresAt?: number;
};
```
>
> The only real situations are:
>
> - **anonymous:** nobody is signed in.
> - **signed in:** has a `userId` and an expiry time `expiresAt`.
> - **expired:** keeps the `userId` to pre-fill the login form.
>
> 1. How many combinations does `OldSession` allow, and how many are meaningful?
> 2. Write a discriminated union `Session`.
> 3. Write `canViewAccount(session: Session, now: number): boolean` with an exhaustiveness check. Only an unexpired signed-in user may view.
> 4. A `"locked"` variant with `userId` and `reason` is added. Predict the error and its location.
> 5. Explain in your own words *why* that error occurs.
> 6. A teammate says: "`tsc` passes, so a session read back from stored JSON text must be valid." Are they right?

> [!check]- Answer & Why  
> **1.** $2^4 = 16$ combinations, of which 3 are meaningful. The other 13 include "expired but not logged in" and "logged in with no `userId`".
>
> **2 and 3.**
>
> 
>
> ```ts
> type Session =
| { state: "anonymous" }
| { state: "signedIn"; userId: string; expiresAt: number }
| { state: "expired"; userId: string };
>
> function canViewAccount(session: Session, now: number): boolean {
>   switch (session.state) {
>     case "anonymous":
>     case "expired":
>       return false;
>     case "signedIn":
>       return session.expiresAt > now;
>     default: {
>       const unhandled: never = session;
>       throw new Error("Unhandled session state");
>     }
>   }
> }
> ```
>
> The time comparison is still needed. A value labeled `"signedIn"` does not relabel itself when the clock passes `expiresAt`. The type describes shape, not whether the facts are still current.
>
> **4.** On the `unhandled` line: `Type '{ state: "locked"; userId: string; reason: string; }' is not assignable to type 'never'.`
>
> **5.** Each returning `case` removes a variant from the possible set. `"locked"` is never removed, so the set in `default` is not empty. A non-empty set cannot be assigned to the empty set.
>
> **6.** No. `tsc` checked your source code, not the stored text. That text could be outdated, damaged, or tampered with. A `"signedIn"` value with no `expiresAt` would make `undefined > now` evaluate to `false`, which happens to deny access here. Do not count on that luck: the data needs a check while the program runs.

**Pass standard:** you can produce items 2, 3, and 4 unaided and explain item 5 using sets. If not, redo the faded practice from a blank file.

---

### Retention Anchors

**Core primitives**

- **Variant:** one member of a union.
- **Discriminant:** a shared property with a distinct literal type in each variant.
- **`never`:** the empty set of values.
- **Exhaustiveness check:** `const unhandled: never = value;` in `default`.

**Causal edges**

- Independent flags → combinations multiply → illegal states become writable.
- One variant per real state → properties exist only where meaningful.
- Check the discriminant → `tsc` narrows to the matching variants.
- Handle every variant → nothing remains → `never`.
- Add an unhandled variant → something remains → compile error naming it.

**Boundary conditions**

- A plain `default` hides new variants.
- Outside data can break the type's promise while `tsc` stays silent.
- The union restricts states, not the order of transitions.
- A discriminant typed as plain `string` cannot tell variants apart. Use literal types.
