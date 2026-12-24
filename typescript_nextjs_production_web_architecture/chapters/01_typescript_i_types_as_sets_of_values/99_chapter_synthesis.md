## Chapter 1 Synthesis: TypeScript I: Types as Sets of Values

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SETS["A type is a set of allowed values"] --> ASSIGN["Assignable when the source set fits inside the target set"]
    SETS --> UNION["A union allows values from any of its members"]

    ASSIGN --> SHAPE["Object shapes: more required members means a smaller set"]
    ASSIGN --> FUNC["Functions: accept same or wider input, return same or narrower output"]
    FUNC --> ASYNC["An async call yields a Promise, and its type omits rejection"]

    UNION --> NARROW["A check narrows the set on that path"]
    SHAPE --> DISC["A shared literal property tags each variant"]
    NARROW --> DISC
    DISC --> NEVER["All variants handled leaves never"]

    ERASE["Types are erased before the code runs"] --> OUTSIDE["Outside data is not checked for you"]
    ERASE --> EXTRA["Extra object members survive"]
    SHAPE --> EXTRA

    OUTSIDE --> UNKNOWN["Take it in as unknown and write real checks"]
    UNKNOWN --> NARROW
    OUTSIDE --> HATCH["any or as skips the proof"]
    HATCH --> LATE["Failure appears far from its source, or output is silently wrong"]
```

The chapter rests on two ideas. **Sets** explain what `tsc` accepts, and **erasure** explains what that acceptance cannot promise once the program runs.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode if confused |
| --- | --- | --- | --- |
| Annotation vs. runtime check | You control the code that produces the value | The value comes from outside (network, file, user) | Bad data passes through under a good-looking type |
| `unknown` vs. `any` | You want to be forced to check before use | Rarely, as a deliberate and contained opt-out | `any` spreads through property reads and silences errors |
| `satisfies` vs. `as` | You want the value verified while keeping its specific type | You have evidence the compiler cannot see | `as` can hide a missing property |
| Excess property check vs. ordinary assignability | An object literal is written where a type is expected | An existing value is passed or assigned | You assume extra fields were rejected or removed |
| `readonly` vs. a local copy | You want to block reassignment through this type | You need a value that stays put across an `await` | Another reference changes the object underneath you |
| `??` vs. `||` | Only `null` or `undefined` should trigger the fallback | Every falsy value should trigger it | A real `0`, `""` or `false` gets replaced |
| `typeof` vs. `in` vs. discriminant | `typeof` for primitive kinds | `in` for untagged object shapes, a discriminant for tagged ones | `typeof null` is `"object"`, and `in` says nothing about the value's type |
| `=> void` vs. `=> Promise<void>` | The caller ignores the result and the work is synchronous | The caller must wait and handle failure | An `async` callback's rejection goes unhandled |
| `never` check vs. plain `default` | Every variant needs its own decision | One fallback is truly right for all future variants | A new variant is silently absorbed |

### Interleaved Practice Set

Predict each result before opening the answer.

> [!question] Problem 1: The profile endpoint
>
> 
>
```ts
type PublicUser = { id: number; name: string };

const row = { id: 1, name: "Ana", passwordHash: "x9f" };
const user: PublicUser = row;
console.log(JSON.stringify(user));
```
>
> Does `tsc` accept this? What prints? How would you fix any problem?

> [!check]- Answer & Why  
> `tsc` accepts it. `row` has at least the required members, and it is not a fresh literal at the point of assignment, so there is no excess property check.
>
> It prints `{"id":1,"name":"Ana","passwordHash":"x9f"}`. The annotation is erased and never removes a field, so the hash leaks.
>
> Build a new object with only the safe members:
>
> 
>
```ts
const user: PublicUser = { id: row.id, name: row.name };
```

> [!question] Problem 2: The discount label
>
> 
>
```ts
type Discount = number | "none" | null;

function label(d: Discount): string {
  if (!d) return "not set";
  if (d === "none") return "no discount";
  return `${d}% off`;
}

let choice = "none";
console.log(label(choice));
console.log(label(0));
```
>
> What does `tsc` reject? If you run the file anyway with type stripping, what prints?

> [!check]- Answer & Why  
> `tsc` rejects `label(choice)`. Because `let` can be reassigned, `choice` is inferred as `string`, and `string` does not fit inside `Discount`. Using `const` would infer the literal type `"none"`.
>
> Node strips the types and runs it, printing:
>
> 
>
```
no discount
not set
```
>
> The second line is a logic bug that the checker does not report. `0` is falsy, so `!d` treats a real discount as missing. Test `d === null` instead.

> [!question] Problem 3: The save hook
>
> 
>
```ts
type OnSave = (id: string) => void;

function save(onSave: OnSave) {
  try {
    onSave("a1");
    console.log("done");
  } catch {
    console.log("save failed");
  }
}

save(async (id) => {
  throw new Error("disk full for " + id);
});
```
>
> Does it compile? Does the `catch` run? What should change?

> [!check]- Answer & Why  
> It compiles, because a `void` return slot accepts an `async` callback.
>
> The `catch` does **not** run. Calling the callback returns a rejected Promise instead of throwing synchronously, so `done` prints. Node then reports an unhandled rejection, which by default ends the process.
>
> Make the type say that the caller must wait, then actually wait:
>
> 
>
```ts
type OnSave = (id: string) => Promise<void>;

async function save(onSave: OnSave) {
  try {
    await onSave("a1");
    console.log("done");
  } catch {
    console.log("save failed");
  }
}
```

> [!question] Problem 4: Logged out mid-request
>
> 
>
```ts
type Session = { readonly token: string | null };

async function send(session: Session, wait: () => Promise<void>) {
  if (session.token !== null) {
    await wait();
    console.log(session.token.length);
  }
}

const live: { token: string | null } = { token: "abc123" };
send(live, async () => {
  live.token = null; // user logs out
});
```
>
> The property is `readonly` and was checked. Is line `session.token.length` safe?

> [!check]- Answer & Why  
> No. `tsc` keeps the narrowed type across the `await`, but the program throws a `TypeError` when it reads `length` of `null`.
>
> `readonly` only blocks writes through `session`. The `live` reference points to the same object and can still change it.
>
> Capture the value with `const token = session.token`, then check and use `token`. That prevents the crash. If a logged-out token must never be used, you also need to check `session.token` again after the `await`.

### Novel Transfer Challenge

> [!question] The parcel locker  
> A locker's hardware sends JSON messages to your server. Newer firmware has started sending a message your code has never seen.
>
> 
>
> ```ts
> type LockerEvent =
| { kind: "deposited"; locker: number }
| { kind: "collected"; locker: number; code: string };
>
> function describe(e: LockerEvent): string {
>   switch (e.kind) {
>     case "deposited":
>       return `Parcel in ${e.locker}`;
>     case "collected":
>       return `Locker ${e.locker} opened with ${e.code.toUpperCase()}`;
>     default: {
>       const unhandled: never = e;
>       return unhandled;
>     }
>   }
> }
>
> const raw = '{"kind":"jammed","locker":0}';
> const event = JSON.parse(raw) as LockerEvent;
> console.log(describe(event));
> ```
>
> 1. Does `tsc` report an error, and what prints?
> 2. Write `parseEvent(v: unknown): LockerEvent | null` to guard the boundary.
> 3. You later add a `"jammed"` variant to `LockerEvent`. Which code will `tsc` flag, and which will it miss?

> [!check]- Answer & Why  
> **1.** There is no error. The `as` is an unverified claim. At runtime neither case matches, so `default` returns the whole object despite the `string` return type, and it prints `{ kind: 'jammed', locker: 0 }`. The `never` line checks your source code, not incoming data.
>
> **2.** Narrow step by step, then build a clean object:
>
> 
>
```ts
function parseEvent(v: unknown): LockerEvent | null {
  if (typeof v !== "object" || v === null) return null;
  if (!("kind" in v) || !("locker" in v)) return null;
  if (typeof v.locker !== "number") return null;

  if (v.kind === "deposited") {
    return { kind: "deposited", locker: v.locker };
  }
  if (v.kind === "collected" && "code" in v && typeof v.code === "string") {
    return { kind: "collected", locker: v.locker, code: v.code };
  }
  return null;
}
```
>
> Testing `typeof v.locker` keeps locker `0` valid, where `!v.locker` would reject it. Building new objects also drops unexpected fields. `JSON.parse` can still throw on malformed text, so the caller needs a `try`/`catch`.
>
> **3.** `tsc` flags the `never` assignment in `describe`, because the `jammed` variant is now left over. It does not flag `parseEvent`: returning `null` is still legal, so real jam messages would keep being rejected. Update the parser and the union together.
