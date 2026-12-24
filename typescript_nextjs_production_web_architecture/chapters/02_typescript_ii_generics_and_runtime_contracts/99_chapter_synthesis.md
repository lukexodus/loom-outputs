## Chapter 2 Synthesis: TypeScript II: Generics and Runtime Contracts

The chapter in one sentence: **types describe and connect values in code the compiler can see, and runtime checks establish the facts about data it cannot see.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph COMPILE["Compile time: describe and connect"]
        G["Generics link inputs to outputs"]
        K["keyof and T[K] read property names and value types"]
        M["Mapped types build one property per key"]
        C["Conditional types and infer choose or extract types"]
    end

    subgraph RUN["Runtime: check and construct"]
        U["Outside data is unknown"]
        P["Hand-written parser tests and rebuilds"]
        S["Schema supplies both check and type"]
        B["Brand records that a test passed"]
        R["Result holds a value or an error"]
        V["Allowlist copy builds the response"]
    end

    E["Types are erased"]

    G --> K
    K --> M
    G --> C
    E -->|"so a type cannot check data"| U
    U --> P
    U --> S
    P -->|"two descriptions can drift, so unify them"| S
    P -->|"after a real test"| B
    S -->|"transform after validation"| B
    P --> R
    S --> R
    G -->|"T is the success type"| R
    S -->|"z.infer derives the type"| M
    M -->|"describes a view but removes no data"| V
    E -->|"so removal needs code"| V
```

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | What goes wrong if you confuse them |
| --- | --- | --- | --- |
| Generic `T` vs `unknown` | Relating types the checker already knows | A value's shape has not been checked | `getJson<Order>()` claims a shape nobody tested |
| `keyof T` vs `T[K]` | You need property **names** | You need the **value type** under a name | A helper accepts or returns a key where a value belongs |
| `Pick` vs `Omit` | Listing what is allowed (public views) | Listing the few things to drop | With `Omit`, a new secret field joins the public type automatically |
| Derived type vs allowlist copy | Describing a shape | Removing data at runtime | Secret fields are still sent |
| Mapped vs conditional type | Producing a property for each key | Choosing a type by assignability | You transform the whole object when you meant to test it, or the reverse |
| Bare `T` vs `[T]` | Testing each union member | Testing the union as one whole | Unexpected union or `never` |
| Type predicate vs `Result` parser | A yes/no narrowing is enough | You need a rebuilt value or an error reason | Extra fields survive, or the failure cause is lost |
| Hand-written parser vs schema | Learning, or a very small custom check | Object contracts that will change | The type and the checks drift apart |
| `z.object` vs `z.strictObject` | Unknown keys should be dropped | Unknown keys should be an error | Typos are silently ignored, or harmless extras are rejected |
| `z.input` vs `z.infer` | Typing what may go **into** a schema | Typing what comes **out** | Transformed or defaulted fields get the wrong type |
| `safeParse` vs `parse` | Failure is expected | Failure should throw | Bad user input becomes an unhandled exception |
| Plain alias vs brand | A readable name is enough | Same-shaped values must not be swapped | A `UserId` is passed as an `OrderId` |
| Schema check vs database constraint | Checking shape and local rules | Enforcing rules such as uniqueness at write time | Two requests both pass the check and create duplicates |

### Interleaved Practice Set

Predict before opening each answer. The problems use this shape, and the schema examples assume Zod 4.

```ts
type Result<T> = { ok: true; value: T } | { ok: false; error: string };
```

> [!question] Problem 1: The hidden field  
> Does this compile, and what does `body` contain? Fix it. Then write a generic `pick` helper that accepts only real property names.
>
> 
>
```ts
type User = { id: string; email: string; passwordHash: string };
type PublicUser = Omit<User, "passwordHash">;

const user: User = { id: "u1", email: "a@example.com", passwordHash: "x9f" };
const view: PublicUser = user;
const body = JSON.stringify(view);
```

> [!check]- Answer & Why  
> It compiles, and `body` **includes `passwordHash`**. `user` has everything `PublicUser` requires, and an existing object with extra properties is structurally compatible. `Omit` changed only the type.
>
> Build a new object instead:
>
> 
>
```ts
const view: PublicUser = { id: user.id, email: user.email };
```
>
> A generic version:
>
> 
>
```ts
function pick<T, K extends keyof T>(obj: T, keys: readonly K[]): Pick<T, K> {
  const out = {} as Pick<T, K>;
  for (const key of keys) out[key] = obj[key];
  return out;
}

const safe = pick(user, ["id", "email"]);
```
>
> `K extends keyof T` rejects misspelled keys. The `as` is still a claim: it holds only if the array really contains every key that `K` allows. The copy is also shallow, so nested objects need their own handling.

> [!question] Problem 2: The confident fetch  
> The server sends `{"id": 42, "total": "19.90"}`. Where does this fail, and why did the compiler allow it? Redesign `getJson`.
>
> 
>
```ts
type OrderId = string & { readonly __brand: "OrderId" };
type Order = { id: OrderId; total: number };

async function getJson<T>(url: string): Promise<T> {
  const res = await fetch(url);
  return res.json();
}

const order = await getJson<Order>("/api/orders/1");
order.total.toFixed(2);
```

> [!check]- Answer & Why  
> It fails at `toFixed` with a `TypeError`, because `total` is a string. `res.json()` produces `any`, which the compiler lets you return as `T`. Here `T` appears only in the result, so it is an unchecked claim, and it even "forges" the `OrderId` brand.
>
> Pass a runtime value that can do the checking:
>
> 
>
```ts
import * as z from "zod";

const OrderSchema = z.object({
  id: z.string().min(1).transform((s) => s as OrderId),
  total: z.number().nonnegative(),
});
type Order = z.infer<typeof OrderSchema>; // replaces the hand-written Order

async function getJson<T>(url: string, schema: z.ZodType<T>): Promise<Result<T>> {
  const res = await fetch(url);
  if (!res.ok) return { ok: false, error: `HTTP ${res.status}` };

  const raw: unknown = await res.json();
  const parsed = schema.safeParse(raw);

  return parsed.success
    ? { ok: true, value: parsed.data }
    : { ok: false, error: parsed.error.issues[0]?.message ?? "Invalid data" };
}
```
>
> `T` is now inferred from the schema, so it relates an argument to the result. Network failures and non-JSON bodies still reject the promise. Add `try/catch` if you want those returned as `Result` errors too.

> [!question] Problem 3: Two extractors  
> What are `A` and `B`? Can either type get the number out of a result while the program runs?
>
> 
>
```ts
type ValueOf<R> = R extends { ok: true; value: infer V } ? V : never;
type WholeValueOf<R> = [R] extends [{ ok: true; value: infer V }] ? V : never;

type A = ValueOf<Result<number>>;
type B = WholeValueOf<Result<number>>;
```

> [!check]- Answer & Why  
> `A` is `number`. The bare `R` tests each member: success yields `number`, failure yields `never`, and `never` drops out of the union.
>
> `B` is `never`. The wrapped union must match as a whole, and the failure member does not fit the pattern.
>
> Neither type does anything at runtime. You need code that checks the discriminant:
>
> 
>
```ts
function unwrapOr<T>(result: Result<T>, fallback: T): T {
  return result.ok ? result.value : fallback;
}
```

> [!question] Problem 4: The settings endpoint  
> Find two bugs.
>
> 
>
```ts
const SettingsSchema = z.object({
  displayName: z.string().min(1),
  marketing: z.coerce.boolean(),
});

const body: unknown = { displayName: "Ana", marketing: "false", role: "admin" };

if (SettingsSchema.safeParse(body).success) {
  save(body as z.infer<typeof SettingsSchema>);
}
```

> [!check]- Answer & Why
>
> 1. **Coercion reverses the intent.** `Boolean("false")` is `true`, because any non-empty string is truthy. For a JSON body, use `z.boolean()`.
> 2. **The checked output is thrown away.** `save` receives the original `body`, still containing `role: "admin"` and the string `"false"`. The cast only hides this.
>
> 
>
```ts
const parsed = SettingsSchema.safeParse(body); // marketing: z.boolean()
if (parsed.success) save(parsed.data);
```
>
> With `z.boolean()`, this sample body is now rejected, which is correct. `z.object` strips `role` from accepted data. Use `z.strictObject` if sending `role` should itself be an error.

### Novel Transfer Challenge

> [!question] The veterinary clinic's devices  
> Scales and thermometers send **text** messages to your server. Each is a weight reading (`grams`) or a temperature reading (`celsius`, accepted from 30 to 45). Both carry a `petId` (like `pet_a1`) and a `deviceId` (like `dev_7`).
>
> Design the intake so that:
>
> 1. Bad text or bad data produces an error value rather than a crash.
> 2. A `deviceId` cannot be passed where a `petId` is expected.
> 3. Each message kind needs a handler, and each handler sees only its own fields.
> 4. Adding a third kind causes compile errors where work is missing.
>
> Sketch your design first. Then name one thing it still cannot prove.

> [!check]- Answer & Why
>
> 
>
```ts
import * as z from "zod";

type PetId = string & { readonly __brand: "PetId" };
type DeviceId = string & { readonly __brand: "DeviceId" };

const PetIdSchema = z.string().regex(/^pet_[a-z0-9]+$/).transform((s) => s as PetId);
const DeviceIdSchema = z.string().regex(/^dev_[a-z0-9]+$/).transform((s) => s as DeviceId);

const ids = { petId: PetIdSchema, deviceId: DeviceIdSchema };

const MessageSchema = z.discriminatedUnion("kind", [
  z.object({ kind: z.literal("weight"), ...ids, grams: z.number().positive() }),
  z.object({ kind: z.literal("temperature"), ...ids, celsius: z.number().min(30).max(45) }),
]);
type Message = z.infer<typeof MessageSchema>;

type Handlers = {
  [K in Message["kind"]]: (message: Extract<Message, { kind: K }>) => string;
};

function readMessage(text: string): Result<Message> {
  let raw: unknown;
  try {
    raw = JSON.parse(text);
  } catch {
    return { ok: false, error: "Not valid JSON" };
  }

  const parsed = MessageSchema.safeParse(raw);
  return parsed.success
    ? { ok: true, value: parsed.data }
    : { ok: false, error: parsed.error.issues[0]?.message ?? "Invalid message" };
}

function dispatch(message: Message, handlers: Handlers): string {
  switch (message.kind) {
    case "weight":
      return handlers.weight(message);
    case "temperature":
      return handlers.temperature(message);
  }
}
```
>
> **Why it works**
>
> - `unknown` plus `safeParse` turns hostile input into a `Result`.
> - The brands keep the two kinds of id apart after validation.
> - The mapped type requires one handler per `kind`.
> - `Extract` is a distributive conditional type that keeps only the matching union member.
> - A new kind makes existing `Handlers` objects incomplete. Under `strict` mode, the `switch` also reports a missing return.
>
> The explicit `switch` is deliberate. TypeScript would reject `handlers[message.kind](message)` here, because it does not track that the chosen function and the message belong to the same kind.
>
> **What remains unproven:** that the pet exists, that this device is allowed to report for it, or that the reading is not a duplicate. Those need database lookups, permission checks and constraints.
