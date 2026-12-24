## Idempotency and Safe Retries

### Advance Organizer

**Where you are:** Chapter 6, Mutations and API Contracts, unit 48 of 69. A **mutation** is any request that changes stored data.

**What you build on:**

- **Server Actions are public endpoints (ch06.it02):** anyone can send that POST with any arguments, any number of times.
- **Transactions and concurrent writes (ch05.it05):** a transaction makes several writes commit together or not at all, while other requests can run at the same time.

**The problem:** a shopper presses **Buy**. The screen spins, then says "request timed out". Did the order happen? Should the app send it again? By the end of this unit you can make "send it again" safe for database writes.

---

> [!question] Entry Prediction  
> The shop has 10 mugs. The browser sends `POST /api/orders` for 1 mug and waits at most 2 seconds. The server saves the order and lowers the stock within 50 ms, but its reply takes 5 seconds. The browser gives up and sends the same POST again. The server code just inserts an order and lowers the stock.
>
> How many orders exist, and what is the stock? Write down both numbers and why.

> [!check]- Answer & Why  
> **2 orders, stock 8.**
>
> The timeout ended the browser's *waiting*. It did not undo the server's *work*. The first order was already committed. The second POST looks like a brand-new purchase, because nothing in it says "this is the one I already sent".

---

### Concrete-to-Abstract Model

#### 1. What a timeout tells you

A **timeout** is the client deciding to stop waiting. These three histories look identical from the browser:

| What really happened | Database changed? | What the browser sees |
| --- | --- | --- |
| The request never reached the server | No | Timeout |
| The server failed before `COMMIT` | No | Timeout, if no error reply gets back |
| The server committed, but the reply was late or lost | **Yes** | Timeout |

So a timeout means **"outcome unknown"**. A **retry** (sending the request again) is needed for the first two rows and dangerous for the third, unless the server can recognize it.

#### 2. The repair, as a picture

The client attaches a label, here `K`, that means "this particular purchase". It sends the same label on every attempt.

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as Server
    participant D as Postgres
    C->>S: Attempt 1, POST order, key K
    S->>D: BEGIN, insert order with K, stock 10 to 9, COMMIT
    D-->>S: committed
    S--xC: reply arrives too late
    Note over C: Timeout, outcome unknown
    C->>S: Attempt 2, same order, same key K
    S->>D: insert order with K
    D-->>S: K already exists, no row inserted
    S->>D: read the order that has K
    D-->>S: the original order
    S-->>C: 201 with the original order
```

**The invariant** (a rule that must always hold): *each key produces at most one committed effect, and repeating the request reports that same effect.*

An **effect** is the change left behind in the world: a new row, lower stock, a sent email.

#### 3. Safe and idempotent methods

HTTP already has words for how repeatable a request is meant to be.

- **Safe:** the client is only asking to read. It requests no state change.
- **Idempotent:** sending the same request many times has the same *intended effect* on the server as sending it once.

| Method | Safe? | Idempotent? | Example |
| --- | --- | --- | --- |
| `GET` | Yes | Yes | Read an order |
| `PUT` | No | Yes | Set the cart quantity to 3 |
| `DELETE` | No | Yes | Remove cart item 7 |
| `POST` | No | Not by default | Place a new order |
| `PATCH` | No | Not by default | Apply a partial change |

Compare two pieces of SQL:

```sql
UPDATE cart_items SET quantity = 3 WHERE id = $1;            -- run twice: still 3
UPDATE cart_items SET quantity = quantity + 1 WHERE id = $1; -- run twice: added 2
```

Three boundaries matter here:

- **The method name is a promise, not a mechanism.** A `PUT` handler that runs `quantity + 1` breaks the promise, and nothing stops you from writing it.
- **Idempotent does not mean "same reply".** A first `DELETE` might return 204 and a second 404. The item is gone either way.
- **Idempotent does not mean "order does not matter".** A delayed retry of "set to 3" can overwrite a newer "set to 5".

#### 4. Idempotency keys

An **idempotency key** is a unique value the client creates for one intended action, so the server can recognize retries of it. `crypto.randomUUID()` produces a suitable value (a **UUID**, a long random identifier that will not realistically repeat).

The rule is **one key per intent**, not one key per attempt:

| Situation | Key |
| --- | --- |
| Retry of the same purchase | Same key |
| The shopper deliberately buys a second mug later | New key |
| The shopper changes the quantity before resending | New key |

The usual carrier is an `Idempotency-Key` request header. As of this writing, the IETF (the body that standardizes internet protocols) still has it as an active Internet-Draft, revision 09, last updated 21 November 2026, so it is not yet a finished standard. The draft writes the value as a quoted string. Many APIs send it bare, and this unit does too. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)

#### 5. Why "check first, then insert" fails

The tempting code is: `SELECT` for the key, and if nothing is found, `INSERT`. Now let a retry arrive while attempt 1 is still running:

| Time | Request A | Request B (same key) |
| --- | --- | --- |
| 1 | `SELECT` finds nothing |  |
| 2 |  | `SELECT` finds nothing |
| 3 | `INSERT` order |  |
| 4 |  | `INSERT` order. **Duplicate** |

The fix is a **unique constraint used for deduplication** (deduplication means discarding repeats). You met `UNIQUE` in ch05.it01 as a schema rule. Here it becomes the referee:

```sql
INSERT INTO orders (idempotency_key, sku, quantity)
VALUES ($1, $2, $3)
ON CONFLICT (idempotency_key) DO NOTHING
RETURNING id, sku, quantity;
```

`ON CONFLICT ... DO NOTHING` means "if this key is taken, insert nothing instead of raising an error". So **one returned row** means you are first, and **zero rows** means someone else was.

If A has inserted the key but not yet committed, B's `INSERT` **waits**. If A commits, B gets zero rows. If A rolls back, B's insert goes ahead. The database decides the winner, even across several app server processes.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example, step 1: the schema

```sql
CREATE TABLE products (
  sku   text PRIMARY KEY,               -- sku: a product code
  stock integer NOT NULL CHECK (stock >= 0)
);

CREATE TABLE orders (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  idempotency_key uuid NOT NULL UNIQUE, -- one order per key
  sku             text NOT NULL REFERENCES products (sku),
  quantity        integer NOT NULL CHECK (quantity > 0)
);

INSERT INTO products (sku, stock) VALUES ('mug', 10);
```

**Why put the key on the order row?** The record "K was used" and the order itself are then the same row. One cannot exist without the other.

#### Step 2: one transaction, one effect

```ts
// lib/orders.ts
import "server-only";
import { z } from "zod";
import { pool } from "@/lib/db";

export const IdempotencyKey = z.uuid().brand<"IdempotencyKey">();
export type IdempotencyKey = z.infer<typeof IdempotencyKey>;

export const OrderInput = z.object({
  sku: z.string().min(1),
  quantity: z.int().positive().max(10),
});
export type OrderInput = z.infer<typeof OrderInput>;

const Order = z.object({ id: z.string(), sku: z.string(), quantity: z.number() });
type Order = z.infer<typeof Order>;

export type CreateOrderResult =
| { kind: "created"; order: Order }
| { kind: "replayed"; order: Order }
| { kind: "key_reused" }
| { kind: "out_of_stock" }
| { kind: "unknown_item" };

export async function createOrder(
  key: IdempotencyKey,
  input: OrderInput,
): Promise<CreateOrderResult> {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");

    // A. Claim the key by inserting the order.
    const inserted = await client.query(
      `INSERT INTO orders (idempotency_key, sku, quantity)
       VALUES ($1, $2, $3)
       ON CONFLICT (idempotency_key) DO NOTHING
       RETURNING id, sku, quantity`,
      [key, input.sku, input.quantity],
    );

    // B. No row back: an earlier committed request owns this key.
    if (inserted.rows.length === 0) {
      const found = await client.query(
        `SELECT id, sku, quantity FROM orders WHERE idempotency_key = $1`,
        [key],
      );
      await client.query("ROLLBACK"); // nothing to save
      const order = Order.parse(found.rows[0]);
      const same = order.sku === input.sku && order.quantity === input.quantity;
      return same ? { kind: "replayed", order } : { kind: "key_reused" };
    }

    // C. First time: apply the second change.
    const updated = await client.query(
      `UPDATE products SET stock = stock - $2
       WHERE sku = $1 AND stock >= $2`,
      [input.sku, input.quantity],
    );
    if (updated.rowCount === 0) {
      await client.query("ROLLBACK"); // also removes the order and its key
      return { kind: "out_of_stock" };
    }

    const order = Order.parse(inserted.rows[0]);
    await client.query("COMMIT");
    return { kind: "created", order };
  } catch (error) {
    await client.query("ROLLBACK");
    if (isForeignKeyViolation(error)) return { kind: "unknown_item" };
    throw error;
  } finally {
    client.release();
  }
}

// 23503 is the Postgres error code for a broken foreign key.
function isForeignKeyViolation(error: unknown): boolean {
  return typeof error === "object" && error !== null
    && "code" in error && error.code === "23503";
}
```

#### Why each step is there

| Step | Reason |
| --- | --- |
| Branded `IdempotencyKey` | Only a checked value can be passed as a key. |
| A comes **before** the stock update | A retry must be recognized before any stock rule is applied. If the first order took the last mug, checking stock first would wrongly answer "out of stock". |
| B compares `sku` and `quantity` | The same key with a different order is a client bug. Returning the old order would hide it. |
| C shares A's transaction | Order and stock change together or not at all. |
| Conditional `UPDATE` | The check and the subtraction happen atomically, so concurrent buyers cannot oversell. |

#### Step 3: the HTTP contract

```ts
// app/api/orders/route.ts
import { createOrder, IdempotencyKey, OrderInput } from "@/lib/orders";

function problem(status: number, slug: string, title: string): Response {
  return Response.json(
    { type: `https://example.com/problems/${slug}`, title, status },
    { status, headers: { "Content-Type": "application/problem+json" } },
  );
}

export async function POST(request: Request): Promise<Response> {
  const key = IdempotencyKey.safeParse(request.headers.get("Idempotency-Key"));
  if (!key.success) return problem(400, "bad-key", "Idempotency-Key must be a UUID");

  const body: unknown = await request.json().catch(() => null);
  const input = OrderInput.safeParse(body);
  if (!input.success) return problem(400, "bad-order", "Invalid order");

  const result = await createOrder(key.data, input.data);
  switch (result.kind) {
    case "created":
      await demoDelay(); // the commit has already happened
      return Response.json(result.order, { status: 201 });
    case "replayed":
      return Response.json(result.order, {
        status: 201,
        headers: { "Idempotent-Replayed": "true" }, // a debugging aid, not a standard
      });
    case "key_reused":
      return problem(422, "key-reused", "Key already used for a different order");
    case "out_of_stock":
      return problem(409, "out-of-stock", "Not enough stock");
    case "unknown_item":
      return problem(422, "unknown-item", "No such item");
    default: {
      const unreachable: never = result;
      return unreachable;
    }
  }
}

// Demo only: delays the first successful reply.
async function demoDelay(): Promise<void> {
  const ms = Number(process.env.DEMO_DELAY_MS ?? 0);
  await new Promise((resolve) => setTimeout(resolve, ms));
}
```

The draft uses a payload mismatch check like step B (we answer 422). It also suggests replying 409 when a retry arrives while the original is still running. Our version does not need that case, because Postgres makes the retry wait and then replay. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)[ietf](https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-09.html)

#### Step 4: run the failure yourself

Save this as `retry-demo.mts`:

```ts
const key = crypto.randomUUID(); // ONE key for ONE intent

async function attempt(n: number): Promise<boolean> {
  try {
    const res = await fetch("http://localhost:3000/api/orders", {
      method: "POST",
      headers: { "Content-Type": "application/json", "Idempotency-Key": key },
      body: JSON.stringify({ sku: "mug", quantity: 1 }),
      signal: AbortSignal.timeout(2000), // give up after 2 seconds
    });
    console.log(n, res.status, res.headers.get("Idempotent-Replayed"), await res.json());
    return true;
  } catch (error) {
    console.log(n, "no answer:", error instanceof Error ? error.name : error);
    return false;
  }
}

if (!(await attempt(1))) await attempt(2);
```

1. Start the app with `DEMO_DELAY_MS=5000 npm run dev`.
2. Run `curl -i -X POST http://localhost:3000/api/orders`. Expect a 400. This also gets the route compiled, so compile time does not distort the demo.
3. Run `node retry-demo.mts` (this needs a Node version that runs TypeScript directly, such as Node 24).

You should see attempt 1 end in `TimeoutError`, then attempt 2 print `201 true` with the order. `SELECT count(*) FROM orders;` should give **1**, and the mug stock should be **9**.

Now move the `randomUUID()` line *inside* `attempt` and predict before running. Each attempt becomes a new intent. Attempt 2 creates a second order, and because it is a first-time creation it is delayed and times out too. You end with two more orders.

#### Where the browser keeps the key

The key must survive between attempts.

```tsx
"use client";
import { useState } from "react";

export function BuyButton() {
  const [savedKey, setSavedKey] = useState<string | null>(null);
  const [pending, setPending] = useState(false);
  const [message, setMessage] = useState("");

  async function buy() {
    const key = savedKey ?? crypto.randomUUID(); // reuse if unresolved
    setSavedKey(key);
    setPending(true);
    try {
      const res = await fetch("/api/orders", {
        method: "POST",
        headers: { "Content-Type": "application/json", "Idempotency-Key": key },
        body: JSON.stringify({ sku: "mug", quantity: 1 }),
        signal: AbortSignal.timeout(8000),
      });
      if (res.status >= 500) {
        setMessage("Not sure it worked. Press again; it will not order twice.");
      } else {
        setSavedKey(null); // a definite answer ends this intent
        setMessage(res.ok ? "Ordered" : "Order refused");
      }
    } catch {
      setMessage("No answer. Press again; it will not order twice.");
    } finally {
      setPending(false);
    }
  }

  return (
    <>
      <button onClick={buy} disabled={pending}>Buy one mug</button>
      <p>{message}</p>
    </>
  );
}
```

Disabling the button reduces double clicks. It does **not** deduplicate: it cannot help after a timeout, and other clients can ignore your button.

This key lives in component state, so a page reload loses it. A Server Action needs the same protection: pass the key as a form field or argument, validate it, and call `createOrder`.

#### When to retry

| Outcome | Retry? |
| --- | --- |
| Timeout or network error | Yes, **same key** |
| 5xx (server-side failure) | Yes, same key |
| 400 or 422 | No. The request must be fixed |
| 409 out of stock | Not automatically |

Automatic retries should stop after a few attempts and wait longer between each one, so a struggling server is not flooded.

#### Faded practice

> [!question] Fill in blanks A to D  
> Granting loyalty points must happen once per key. Assume `accounts(id, points)` exists and the `BEGIN`, error handling and release code match the worked example.
>
> 
>
```sql
CREATE TABLE point_grants (
  idempotency_key uuid NOT NULL ___A___,
  account_id      text NOT NULL REFERENCES accounts (id),
  points          integer NOT NULL CHECK (points > 0)
);
```
>
> 
>
```ts
const inserted = await client.query(
  `INSERT INTO point_grants (idempotency_key, account_id, points)
   VALUES ($1, $2, $3)
   ___B___
   RETURNING account_id`,
  [key, accountId, points],
);
if (___C___) {
  await client.query(
    `UPDATE accounts SET points = points + $2 WHERE id = $1`,
    [accountId, points],
  );
  await client.query("COMMIT");
  return { kind: "granted" };
}
// Otherwise: what must you do before answering "replayed"?  ___D___
```

> [!check]- Answer & Why
>
> - **A:** `UNIQUE`. Without it there is no conflict to detect, and Postgres rejects the `ON CONFLICT (idempotency_key)` clause because no matching unique constraint exists.
> - **B:** `ON CONFLICT (idempotency_key) DO NOTHING`. A repeat then returns zero rows instead of throwing.
> - **C:** `inserted.rows.length === 1`. Only the request that claimed the key may add points. `points + $2` is not idempotent by itself, so the key is what protects it.
> - **D:** Read the stored `account_id` and `points` for this key and compare them with this request. Same values mean "replayed", different values mean "key reused". Then roll back, since there is nothing to save.

#### Misconception repair

> **"The request timed out, so it did not happen."**

False. A timeout is a fact about the client's patience. The server may be finished, still working, or never have heard from you. Your demo produced a timeout *and* a committed order.

> **"Retrying a POST is harmless."**

False by default. `POST` carries no promise of idempotency, so each copy may create another effect. A retry becomes safe only when the server actually deduplicates it. Sending a key to a server that ignores the header protects nothing.

#### Boundary: effects outside the database

A transaction can undo rows. It cannot unsend an email or reverse a charge made at another company.

| Order of actions | Crash between them | Risk |
| --- | --- | --- |
| Send email, then record "sent" | Retry sees no record and sends again | **Duplicate** |
| Record "sent", then send email | Retry sees the record and skips | **Lost email** |

Sending only when `result.kind === "created"` prevents repeats on ordinary retries. It still loses the email if the process crashes after `COMMIT` and before sending.

Many payment services, and some other providers, accept their own idempotency key. If yours does, send a stable value such as `order-confirmation:<order id>` on every attempt, and keep retrying until it confirms. Check how long the provider remembers keys. Your database constraint alone gives no such guarantee.

#### Other limits of this design

- **Failures are not remembered.** An out-of-stock attempt rolls back its key, so the same key can succeed after restocking. Some APIs choose to store and replay failures instead.
- **Keys last as long as order rows.** If you delete key records after some period, a later retry counts as new.
- **Replays are rebuilt from the row.** This works because the returned fields never change. If they can, store the original reply.
- **Keys are unique across the whole table.** Once your app can tell callers apart, make the constraint cover caller plus key, so one caller can never receive another's result.

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> A teammate proposes: "`SELECT` the key first. If it is missing, lower the stock, then insert the order. We can skip the `UNIQUE` constraint because it is all in one transaction." Give a concrete sequence that breaks this, and state the repair.

> [!check]- Answer & Why  
> Requests A and B carry the same key. Both `SELECT` before either commits, so both see nothing. Both lower the stock and insert. Result: two orders for one intent.
>
> A transaction makes *your own* writes all-or-nothing. Under Read Committed it does not stop another transaction from also finding no row.
>
> Repair: put `UNIQUE` on the key, insert it **first** with `ON CONFLICT DO NOTHING`, and change the stock only if a row came back. B then waits for A, gets zero rows, and replays.

> [!question] 2. Build it in a new setting  
> A payment company sends your route handler a **webhook** (a POST from their server to yours). The body is `{ eventId, accountId, amountCents }`, and it means "add this credit". The company redelivers the event if your reply is slow, and two copies can arrive at once. You also want to email a receipt.
>
> Write (a) the table rule, (b) the steps of the transaction, (c) the status you return for a duplicate, and (d) what you can promise about the email. Assume the sender has already been verified as the payment company.

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```sql
CREATE TABLE credit_events (
  event_id     text PRIMARY KEY,
  account_id   text NOT NULL REFERENCES accounts (id),
  amount_cents integer NOT NULL CHECK (amount_cents > 0)
);
```
>
> A primary key is unique, so it deduplicates. The **sender's** `eventId` is the key. Generating your own ID on arrival would give every redelivery a new identity.
>
> **(b)** Validate the body. `BEGIN`. `INSERT ... ON CONFLICT (event_id) DO NOTHING RETURNING event_id`. If one row returns, run `UPDATE accounts SET credit_cents = credit_cents + $2 WHERE id = $1`, then `COMMIT`. If no row returns, compare the stored account and amount with the delivery, record any mismatch as an error, and `ROLLBACK`.
>
> **(c)** A success status such as 200 for a matching duplicate. The work is already done. An error reply would typically cause more redeliveries.
>
> **(d)** The database rule guarantees one credit per event, **not** one email. Sending after `COMMIT` can lose the email in a crash. Recording first has the same risk, and sending first can duplicate. You can get close to one email if the email provider deduplicates on a key such as `receipt:<eventId>` and you retry until it accepts. Note that a redelivery must then retry the email step too, even though it skips the credit.

---

### Retention Anchors

**Core primitives**

- **Safe:** asks only to read.
- **Idempotent:** repeating has the same intended effect as doing it once.
- **Idempotency key:** one value per intent, reused on every attempt.
- **Unique constraint:** the atomic referee that picks one winner per key.

**Causal edges**

- Timeout → outcome unknown → retry → possible duplicate.
- Same key → unique conflict → skip the effect → return the original result.
- Claim the key and apply the effect in **one transaction** → both commit or neither does.

**Boundary conditions**

- Check-then-insert without a constraint breaks under concurrency.
- A new key per attempt gives no protection.
- Same key with a different payload must be rejected.
- Database deduplication does not cover emails, payments or other external effects.
