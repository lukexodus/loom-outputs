## Shared Contracts and Version Skew

### Advance Organizer

You have built route handlers and Server Actions, and you have changed database tables without breaking running code. This unit applies the same discipline to the messages between your server and the code that calls it.

**Two refreshers:**

- A Server Action is a public HTTP endpoint, so its arguments can be anything and must be parsed.
- A safe migration goes **expand** (add the new form), **migrate** (move everyone to it), then **contract** (remove the old form).

**Terms used here:**

| Term | Plain meaning |
| --- | --- |
| **Client** | Any code that sends a request and reads the answer, such as your browser code or another program |
| **Contract** | The shape and meaning of what two sides send each other |
| **Build** | The frozen output that `next build` produces from one version of your source |
| **Deploy** | Putting a new build into service |

**The problem this solves:** you can change the server in seconds, but you can't instantly change every copy of the client that is already running.

---

> [!question] Entry Prediction  
> Your API returns `{ total: 450 }` (in cents). In **one commit** you rename the field to `totalCents` in the shared type, the server and the browser code. `tsc` passes. You deploy.
>
> A customer's tab, opened before the deploy and never reloaded, now fetches the order. What appears?
>
> A. Nothing changes, because the shared type kept both sides in step  
> B. The tab crashes with a type error  
> C. `Total: $NaN`  
> D. The browser automatically receives the new code

> [!check]- Answer & Why  
> **C**, for a plain `fetch` call like this one. The tab still runs the old JavaScript, which reads `order.total`. That property no longer exists, so it is `undefined`, and `undefined / 100` is `NaN`.
>
> No type error can occur in the browser because types are erased before the code runs. `tsc` checked the **new** client against the **new** server, a pair that did not include this tab.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: run the failure

Save this as `skew.mjs` and run `node skew.mjs`. One file stands in for two builds.

```js
// The NEW server (build B)
const serverB = () => JSON.stringify({ id: "o1", totalCents: 450 });

// The OLD browser code (build A), still open in a tab
function clientA(body) {
  const order = JSON.parse(body);
  return `Total: $${(order.total / 100).toFixed(2)}`;
}

console.log(clientA(serverB())); // Total: $NaN
```

Nothing throws and the status would be `200`. The customer just sees nonsense.

#### 2. Representational: draw time

```mermaid
sequenceDiagram
    participant T as Browser tab (build A code)
    participant S as Server
    Note over S: Server runs build A
    T->>S: GET /api/orders/o1
    S-->>T: total 450
    Note over S: Deploy, server now runs build B
    Note over T: Tab not reloaded, still build A
    T->>S: GET /api/orders/o1
    S-->>T: totalCents 450
    Note over T: order.total is undefined, shows NaN
```

This mismatch between the versions of two communicating sides is **version skew**. It arises in at least three ways:

| Source | Who talks to whom |
| --- | --- |
| A tab left open across a deploy | Old client → new server |
| A **rolling deploy** (servers are replaced a few at a time) | Old and new clients → old and new servers, in any mix |
| A **rollback** (you return to the previous build) | New client → old server |

So a change has four pairings to check:

|  | Old server | New server |
| --- | --- | --- |
| **Old client** | Worked before | Open tabs |
| **New client** | Rolling deploy, rollback | What `tsc` and your tests usually check |

#### 3. Abstract: the invariant

A change is **backward-compatible** when clients built before it keep working correctly with the server after it. To stay safe across every pairing that can be alive:

1. **Before anyone sends something new,** every receiver must be able to handle it.
2. **Before anyone depends on something,** every sender must supply it.
3. **Before anything is removed,** nobody may still depend on it.

"Something" can be a field, a value, a status code, an error body or a **meaning**.

---

### First-Principles Mechanism & Misconceptions

#### Why shared types can't protect you

A shared type is a fact that `tsc` checks while reading your source files together. It is then erased. What ships is JavaScript that *assumes* the check still holds. A tab downloaded that JavaScript at one moment in time, and editing your repository afterwards does not reach it.

#### Misconception 1: "Shared types keep client and server permanently in sync"

> [!question] Predict  
> The old client has this exhaustive switch, and `tsc` accepted it. The new server starts sending `status: "refunded"`. What happens in the old tab?
>
> 
>
```ts
function label(status: "open" | "paid"): string {
  switch (status) {
    case "open": return "Awaiting payment";
    case "paid": return "Paid";
    default: {
      const unreachable: never = status;
      throw new Error(`Unknown status: ${unreachable}`);
    }
  }
}
```

> [!check]- Answer & Why  
> It reaches `default` and **throws**. `never` was a claim about the values known when this code was built. A newer server is not bound by that claim.

**Refute:** the "impossible" branch ran.

**Repair:** shared types guarantee agreement **only among code checked and built together**. Across a network boundary between builds, treat incoming data as `unknown`, parse it, and decide what an unrecognized value should do. For a label, showing "Status unavailable" is better than crashing the page.

Your parsing choice affects which changes are safe:

| Parser behavior | A new extra field arrives | Consequence |
| --- | --- | --- |
| Zod `z.object` | Dropped from the result | Additions are tolerated, but a server can silently ignore new input |
| Zod `z.strictObject` | Parse fails | Mistakes are loud, but every addition needs the receiver updated first |

#### Misconception 2: "Database row types make good API responses"

> [!question] Predict  
> What does this print, and does `tsc` accept it?
>
> 
>
```ts
type OrderResponse = { id: string; status: string };

const row = { id: "o1", status: "open", internalNote: "Disputes every bill" };
const out: OrderResponse = row;
console.log(JSON.stringify(out));
```

> [!check]- Answer & Why  
> `tsc` accepts it, and the output **includes `internalNote`**. Compatibility is structural, so an object with extra properties is assignable. The excess property check applies only to fresh object literals. `JSON.stringify` knows nothing about your types and serializes the actual object.

**Refute:** the type did not filter anything.

**Repair:** a **row type** describes storage, and a **contract type** describes your promise to clients. They change for different reasons, so write them separately and connect them with a function that names each field.

```ts
// Storage shape: free to change with migrations
type OrderRow = {
  id: string;
  total_cents: number;
  status: "open" | "paid";
  internal_note: string | null;
};

// Promise to clients: change only with a rollout plan
export type OrderResponse = {
  id: string;
  totalCents: number;
  status: "open" | "paid";
};

export function toOrderResponse(row: OrderRow): OrderResponse {
  return { id: row.id, totalCents: row.total_cents, status: row.status };
}
```

Your route handler returns `Response.json(toOrderResponse(row))`. If a migration renames `total_cents`, only the mapper changes and clients see nothing. Avoid `{ ...row }`, which carries extra columns along without an excess property error.

This is the DTO (the plain object handed out by your data layer) with one added rule: **code you cannot rebuild right now depends on it**.

#### What Next.js does and does not cover

- Server Action IDs, which the client uses to call an action, can change between builds. An old tab may then get "Failed to find Server Action". Your function never runs, so its parsing can't help. [nextjs](https://nextjs.org/docs/messages/failed-to-find-server-action)
- With a `deploymentId` configured, a detected mismatch causes a full page reload so the client picks up matching code. [nextjs](https://nextjs.org/docs/pages/api-reference/config/next-config-js/deploymentId)
- Keeping old builds reachable is a separate job. Next.js does not route requests by deployment itself; your host or CDN has to do that. (A CDN is a network of servers in front of yours.) [nextjs](https://nextjs.org/docs/app/api-reference/config/next-config-js/deploymentId)

`[Inference]` Do not count on these features to protect a `fetch` you wrote yourself, or clients outside your Next.js app. A forced reload can also discard what a user had typed.

#### Boundary conditions

| The model matters | It matters much less |
| --- | --- |
| The sender and receiver can be from different builds | One function calls another inside the same build |
| Data is stored and read later by newer code | A value is created and consumed within one request |
| Another team or program calls your API |  |

Clients you don't control may **never** update. Removing something they use then needs notice and agreement, not just patience.

---

### Contrasting Cases

| Change | Old side | Verdict | Why |
| --- | --- | --- | --- |
| Response gains `readyAt` | Old client ignores unknown fields | ✅ Compatible | Nothing it depends on changed |
| Response status gains `"refunded"` | Old client handles two values | ❌ Breaks | "Only adding" still sends something the receiver can't handle |
| Request gains optional `note` | Old client omits it | ✅ Compatible with new server | The server has a valid path without it |
| Request gains required `note` | Old client omits it | ❌ Breaks | The server depends on what old senders don't supply |
| `total` stays `number`, cents → dollars | Old client divides by 100 | ❌ Breaks silently | Same type, different meaning |
| Rename a parameter of a helper function (**non-example**) | No older caller exists | Not a skew problem | `tsc` sees both sides, and they ship together |

#### Let `tsc` catch shape breaks

Keep a **frozen copy** of the old contract (don't import it from the file you're editing) and compare.

```ts
type ResponseOld = { status: "open" | "paid" };
type ResponseNew = { status: "open" | "paid" | "refunded" };
type RequestOld = { item: string };
type RequestNew = { item: string; note?: string };

// Brackets stop the condition distributing over unions
type Fits<A, B> = [A] extends [B] ? true : false;
type Assert<T extends true> = T;

// Responses: what NEW sends must fit what OLD expects
export type CheckResponse = Assert<Fits<ResponseNew, ResponseOld>>; // ERROR

// Requests: what OLD sends must fit what NEW accepts
export type CheckRequest = Assert<Fits<RequestOld, RequestNew>>; // OK
```

The direction **flips** between requests and responses because the sender and receiver swap. In set terms, the sender's set of values must be a subset of what the receiver can handle.

This check is a helper, not a proof. It cannot see a change in meaning, how a strict parser treats extra fields, or whether your declared types match the real runtime data.

---

### Worked Example: Rename `total` to `totalCents` Safely

| Release | Server sends | Client reads | Why this is safe |
| --- | --- | --- | --- |
| Start | `total` | `total` |  |
| **1. Expand** | `total` **and** `totalCents` | `total` | Old clients still get what they need. The extra field is ignored. |
| **2. Migrate** | both | `totalCents` | Every server now supplies the new field. |
| **3. Contract** | `totalCents` | `totalCents` | Do this only after no live client reads `total`. |

**Step 1: change the server only.**

```ts
return {
  id: row.id,
  total: row.total_cents, // old name, scheduled for removal
  totalCents: row.total_cents,
  status: row.status,
};
```

*Rationale:* finish this rollout on **every** server before release 2. If both changes shipped together in a rolling deploy, a new client could reach an old server that lacks `totalCents`.

**Step 2: switch the client to `totalCents`.** *Rationale:* rolling back release 2 is safe, because release 1 servers still send both names. Rolling back past release 1 while release 2 tabs are open would break them.

**Step 3: remove `total`.** *Rationale:* "the deploy finished" does not mean "old tabs are gone". Gather evidence, for instance by having the client send its build ID and logging which builds still call you, or force old builds to reload.

---

### Faded Example: Make `pickupName` Required

Today, creating an order takes `{ item }`. The goal is `{ item, pickupName }`, with `pickupName` required.

> [!question] Fill the blanks
>
> 1. **Release 1, server:** accepts `pickupName` as ______. When it is missing, the server ______.
> 2. **Release 2, client:** ______.
> 3. **Release 3, server:** ______, but only once ______.
>
> Also: when may the database column become `NOT NULL`?

> [!check]- Answer & Why
>
> 1. **Optional.** When missing, the server stores `NULL` or an agreed fallback. Old tabs keep working.
> 2. The form **starts sending** `pickupName`. It is safe because every server already accepts it.
> 3. The server **requires** it, only once **no live client omits it**. You can check this directly by logging requests that arrive without the field.
>
> The column becomes `NOT NULL` only after every writer supplies a value and existing `NULL` rows have been backfilled. This is the same expand, migrate, contract sequence at both boundaries.
>
> One rollback risk: if you return to a build from before release 1 and its parser is `z.object`, new tabs' `pickupName` is silently dropped.

---

### Exit Check (Unassisted Production)

Answer from memory and write your response before opening each key.

> [!question] 1. Mechanism recall  
> `tsc` and all tests passed, yet a user's open tab broke after the deploy. Explain the cause in two sentences.

> [!check]- Answer & Why  
> The checks covered the new client and new server together, and types are erased from what ships. The open tab was still running the old build's assumptions against the new server, a pairing nobody checked.

> [!question] 2. Discrimination  
> Which of these break an old client, and why?
>
> - (a) A response gains `currency: "PHP"`, and the client ignores extra fields.
> - (b) A response's `note: string` becomes `string | null`.
> - (c) A request's size options shrink from `"small" | "large"` to `"small"`.
> - (d) A response's `readyIn: number` switches from minutes to seconds.

> [!check]- Answer & Why
>
> - **(a) Compatible.** The old client depends on nothing new.
> - **(b) Breaks.** The server may send `null`, which old code such as `note.length` cannot handle.
> - **(c) Breaks.** Old clients can still send `"large"`, which is now rejected.
> - **(d) Breaks silently.** A 10-minute wait arrives as `600` and is shown as 600 minutes. The type check passes. Add a new field such as `readyInSeconds` and roll it out in three steps.

> [!question] 3. Novel transfer  
> A Server Action `setQuantity(orderId: string, quantity: number)` is to become `setQuantity(input: { orderId: string; quantity: number })`. What can an old tab experience, and how would you roll this out?

> [!check]- Answer & Why  
> **What can happen:** if the old call's ID no longer resolves, it fails before your code runs. If it does reach the new function, `input` receives a string, so parsing should return an expected error and write nothing.
>
> **Rollout:** add a new action such as `setOrderQuantity(input)`, keep the old signature as a thin wrapper around the same logic, move the client, and remove the old one later.
>
> **Limit:** the wrapper helps only if old action IDs still resolve, which you cannot assume across builds. Use deployment-aware routing to keep old builds reachable, or handle the failed call by asking the user to reload without losing their input. Calls can fail this way even when you changed no signature.

> [!question] 4. Spiral link: mapped types and migrations  
> Your contract is `type OrderResponse = Pick<OrderRow, "id" | "status">`. A migration adds `"refunded"` to the row's `status`. Will `tsc` warn you? What would you change, and in what order would you release?

> [!check]- Answer & Why  
> **It may well not.** `Pick` is a mapped type that reads each property as `OrderRow[K]`, so the contract widens automatically along with the row. Client code from the same commit might report an unhandled case, but old tabs are never rechecked.
>
> **Change:** write the contract by hand. The mapper then fails to compile when the row gains a value the contract lacks, which forces a decision.
>
> **Order:** first ship clients that handle `"refunded"` and have a fallback for unknown values. Wait until older clients are gone. Only then let the server write and send it. Allowing the value in the database is the expand step; producing it comes later.

---

### Retention Anchors

**Primitives**

- **Row type:** the shape of storage.
- **Contract type:** a promise to code that may be older or newer than yours.
- **Backward-compatible:** old clients keep working correctly after the change.
- **Version skew:** communicating sides run different builds.

**Causal edges**

- Types are erased → running code can't learn that a contract changed.
- Old tabs, rolling deploys and rollbacks → mixed versions.
- Mixed versions → make receivers ready, then send; supply everywhere, then depend; remove last.
- Row type used as contract → storage changes and private columns can reach clients.

**Refuted**

- ❌ "Shared types keep both sides in sync." ✅ They check only code that is compiled together.
- ❌ "Row types make good responses." ✅ Map rows to an explicit contract, field by field.
- ❌ "Adding is always safe." ✅ A new union value or required input can break old code.

**One question for any change:** *Who is still running the old code, what do they send, and what do they expect back?*
