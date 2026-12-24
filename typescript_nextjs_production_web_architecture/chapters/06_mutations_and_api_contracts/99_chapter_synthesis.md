## Chapter 6 Synthesis: Mutations and API Contracts

### Cross-Unit Mental Model Map

Read it from the top. Every request comes from a caller you don't control, passes the same checks, and returns to a caller who may retry.

```mermaid
flowchart TD
    A["Caller you do not control<br/>(browser, script, old tab, mobile app)"]
    A --> B{"How does it call in?"}
    B -->|"Plain HTTP"| C["Route Handler<br/>status codes, Problem Details"]
    B -->|"Your React UI"| D["Server Action<br/>still a public POST"]
    C --> E["Who is calling?"]
    D --> E
    E --> F["What arrived?<br/>parse unknown input"]
    F --> G["May they do it?<br/>check server data"]
    G -->|"write"| H["Idempotency key and unique constraint<br/>claim and effect in one transaction"]
    G -->|"list read"| I["Cursor contract<br/>unique order, parsed cursor"]
    H --> J["Explicit contract type<br/>never the raw row"]
    I --> J
    J --> K["Client renders the outcome<br/>pending, optimistic, confirmed"]
    K -->|"Timeout: outcome unknown,<br/>retry with the same key"| A
    K -->|"Next page:<br/>send the cursor back"| A
    L["Rolling deploys, rollbacks, old tabs"] --> M["Version skew"]
    M -.->|"old request shapes arrive"| F
    M -.->|"old code reads new responses"| J
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | If you mix them up |
| --- | --- | --- | --- |
| **Route Handler** vs **Server Action** | Another program needs an HTTP contract | Your own React UI triggers a mutation | External callers depend on framework internals, or you treat an action as private |
| **Returned result** vs **thrown error** | The user can reasonably cause the outcome | Something unexpected broke | The form disappears, or a real bug looks like bad input |
| **Type annotation** vs **runtime parser** | Checking code at compile time | Checking data that arrives at runtime | Malformed input reaches your logic |
| **Valid input** vs **permission** | Asking "is this a well-formed order ID?" | Asking "may *this user* change that order?" | Users act on other people's data |
| **`isPending`** vs **idempotency key** | Giving feedback and discouraging double clicks | Preventing a repeated effect on the server | Retries create duplicates despite a disabled button |
| **Optimistic state** vs **confirmed state** | Showing a likely result early | Recording what the server said | A failed write still looks successful |
| **Safe** vs **idempotent** | The request only asks to read | Repeating it has the same intended effect as once | You assume every retryable request changes nothing, or that every write can be retried |
| **Row type** vs **contract type** | Describing storage | Promising a shape to callers | Private columns leak, and schema changes break clients |
| **Offset pages** vs **cursor pages** | Users need numbered pages and some drift is acceptable | The list changes while people read it | Rows repeat or go missing, or you can't jump to page 7 |

### Interleaved Practice Set

Try each one before opening the answer. The code assumes helpers such as `getSession`, `db.query` and `db.transaction`.

> [!question] 1. The cancel button  
> The page showing this button already checks that the user owns the order. Order status is `'paid'`, `'shipped'` or `'cancelled'`. What can go wrong?
>
> 
>
```ts
'use server'

export async function cancelOrder(orderId: string) {
  const order = await db.order.findById(orderId)
  if (order.status === 'shipped') throw new Error('Already shipped')
  await db.order.setStatus(orderId, 'cancelled')
  await db.refund.create({ orderId, amount: order.total })
  return order
}
```

> [!check]- Answer & Why  
> **Problems**
>
> - The action has no session or ownership check. The page's check does not protect it.
> - `orderId: string` checks nothing at runtime, and a missing order is not handled.
> - "Already shipped" is an expected outcome, so it should be returned.
> - Two calls can both read `'paid'` and both create a refund.
> - It returns the whole row, read *before* the update, so it may expose private fields and shows a stale status.
>
> **One fix**
>
> 
>
> ```ts
> 'use server'
>
> type CancelResult =
| { status: 'cancelled' }
| { status: 'already_shipped' }
| { status: 'not_found' }
| { status: 'signed_out' }
>
> export async function cancelOrder(input: unknown): Promise<CancelResult> {
>   const session = await getSession()
>   if (!session) return { status: 'signed_out' }
>
>   const orderId = parseOrderId(input) // string | null
>   if (!orderId) return { status: 'not_found' }
>
>   return db.transaction(async (tx): Promise<CancelResult> => {
>     const [changed] = await tx.query(
>       `UPDATE orders SET status = 'cancelled'
>        WHERE id = $1 AND owner_id = $2 AND status = 'paid'
>        RETURNING total`,
>       [orderId, session.userId],
>     )
>     if (changed) {
>       await tx.query(
>         `INSERT INTO refunds (order_id, amount) VALUES ($1, $2)`,
>         [orderId, changed.total],
>       )
>       return { status: 'cancelled' }
>     }
>
>     const [order] = await tx.query(
>       `SELECT status FROM orders WHERE id = $1 AND owner_id = $2`,
>       [orderId, session.userId],
>     )
>     if (order?.status === 'cancelled') return { status: 'cancelled' }
>     if (order?.status === 'shipped') return { status: 'already_shipped' }
>     return { status: 'not_found' }
>   })
> }
> ```
>
> **Why it works:** only one call can move the order from `'paid'` to `'cancelled'`, so only one creates the refund. A repeat gets the same success answer. This records the refund in your database. Sending money through a payment provider is an external effect and needs its own protection.
>
> *Combines: public actions, typed results, contracts, safe retries.*

> [!question] 2. One new status  
> `GET /api/orders/{id}` returns `status: 'paid' | 'shipped'`. The web app and a mobile app both use a `switch` that crashes on anything else. You want to add `'returned'`. A teammate says, "It's only an addition, and we share the type." What order do you ship in?

> [!check]- Answer & Why  
> Both claims fail. A new union value can break old code, and a shared type only checks code compiled together.
>
> 1. **Make receivers ready.** Ship clients that handle `'returned'` and have a fallback for unknown values. Make every server version that might run able to read it too.
> 2. **Wait for old code to go away.** Think about open tabs, rolling deploys, rollback targets and installed mobile apps.
> 3. **Then send.** Start writing and returning `'returned'`.
>
> If old mobile apps may never update, you need another plan, such as a new contract version, or mapping the value to something old apps understand *if* that is still truthful enough for users.
>
> *Combines: version skew, shared contracts, HTTP contracts.*

> [!question] 3. Two gift cards  
> A gift card form uses `useActionState` and disables its button while `isPending`. Some users still send two cards after a network failure. A teammate adds `const key = crypto.randomUUID()` as the first line of the Server Action. Does this help? What would?

> [!check]- Answer & Why  
> **It does not help.** Each attempt gets a new key, so the server sees two different intents. `isPending` only affects the current UI. It cannot tell you whether a lost request succeeded.
>
> **What works**
>
> - Create **one key per intent** on the client's side of the request, and send it with the form (for example, in a hidden field).
> - Keep it across retries. Store it somewhere that survives the form being replaced by `error.tsx`, such as `sessionStorage` or a parent above the error boundary. Replace it only after a confirmed success.
> - On the server, parse the key and scope it to the signed-in user, with a unique constraint.
> - Claim the key and record the gift card in **one transaction**. On a repeat, return the original result.
> - Reject the same key with a different amount or recipient.
>
> The email is outside the transaction. Database deduplication alone does not stop it being sent twice.
>
> *Combines: pending state, public actions, idempotency.*

> [!question] 4. The invoice feed  
> Find at least five bugs.
>
> 
>
```ts
export async function GET(request: Request) {
  const raw = new URL(request.url).searchParams.get('cursor')!
  const cursor = JSON.parse(atob(raw)) as { userId: string; createdAt: string }
  const rows = await db.query(
    `SELECT * FROM invoices WHERE user_id = $1 AND created_at < $2
     ORDER BY created_at DESC LIMIT 21`,
    [cursor.userId, cursor.createdAt],
  )
  return Response.json({
    items: rows.slice(0, 20),
    nextCursor: btoa(JSON.stringify({
      userId: cursor.userId,
      createdAt: rows.at(-1).created_at,
    })),
  })
}
```

> [!check]- Answer & Why
>
> 1. There is no authentication.
> 2. `userId` comes from the cursor, so a caller can read another user's invoices.
> 3. The first request has no cursor and fails.
> 4. A bad cursor causes a 500 or a bad query. It should be a 400.
> 5. The sort has no unique tiebreaker, so rows with equal timestamps can be skipped.
> 6. The next cursor comes from row 21, which was not returned, so that row is skipped.
> 7. `nextCursor` is built even on the last page, and an empty result crashes.
> 8. `SELECT *` sends storage rows as the public contract.
>
> **One fix** (`problem` builds your Problem Details response; `parseCursor` returns `null` when invalid):
>
> 
>
```ts
export async function GET(request: Request) {
  const session = await getSession()
  if (!session) return problem(401, 'Sign in required')

  const raw = new URL(request.url).searchParams.get('cursor')
  const cursor = raw === null ? undefined : parseCursor(raw)
  if (cursor === null) return problem(400, 'Invalid cursor')

  const rows = await db.query(
    `SELECT id, amount_cents, created_at::text AS created_at
     FROM invoices
     WHERE user_id = $1
       AND ($2::timestamptz IS NULL OR (created_at, id) < ($2, $3))
     ORDER BY created_at DESC, id DESC
     LIMIT 21`,
    [session.userId, cursor?.createdAt ?? null, cursor?.id ?? null],
  )

  const page = rows.slice(0, 20)
  const last = page.at(-1)

  return Response.json({
    items: page.map((r) => ({
      id: r.id,
      amountCents: r.amount_cents,
      createdAt: r.created_at,
    })),
    nextCursor:
      rows.length > 20 && last
        ? encodeCursor({ createdAt: last.created_at, id: last.id })
        : null,
  })
}
```
>
> *Combines: HTTP contracts, untrusted input, contract types, cursor pagination.*

### Novel Transfer Challenge

> [!question] The warehouse scanner  
> Workers share handheld scanners running a native app. Each scan means "add this quantity to stock." The building has dead zones, so scans are queued on the device and may be sent hours later.
>
> Design the contract:
>
> 1. Route Handler or Server Action?
> 2. What must each queued scan store?
> 3. What should the device do after each kind of response?
> 4. You need a new required `locationId`. How do you roll it out?
> 5. A worker loses permission while scans are still queued. What happens?
> 6. Supervisors view a live list of receipts, newest first. What do you sort by?

> [!check]- Answer & Why  
> **1. Route Handler.** A native app needs a stable HTTP contract.
>
> **2. Stored with each scan:** the payload, plus an idempotency key created **at scan time** and saved with it. Adding stock is not naturally idempotent. On shared devices, scope the key to something stable that the server gets from authentication, such as the warehouse. If you scope it to the worker, a retry after a shift change could count twice.
>
> **3. Device behavior**
>
| Response | Device action |
| --- | --- |
| Success, including a replayed result | Remove from the queue |
| 400 or 422 | Stop retrying and flag it for a person |
| 401 | Keep it and ask the worker to sign in |
| 403 | Keep it for supervisor review |
| 429, 5xx or timeout | Retry later with the **same key** and payload, waiting longer each time |
>
> Never silently discard a scan. The goods are physically there.
>
> **4. Rollout:** first make the server accept requests with *or without* `locationId`, storing a missing one as "unassigned". Then ship the new app. Require the field only after old app versions and their queued scans are gone, and no rollback would reintroduce them.
>
> **5. Permission:** check it when the request arrives, using current server data. The device's record of who was allowed at scan time is untrusted. If the business wants to honor earlier scans, make that an explicit review step.
>
> **6. Sort key:** use the server-assigned `(receivedAt, id)` and show `scannedAt` as ordinary data. If you sort by scan time, a late upload can land behind a supervisor's cursor and be missed in later pages. Device clocks can also be wrong. New arrivals appear when the supervisor reloads the first page.
>
> **The thread through the chapter:** the sender may be late, repeated, outdated or no longer allowed. Your contract must give a correct answer in each case.
