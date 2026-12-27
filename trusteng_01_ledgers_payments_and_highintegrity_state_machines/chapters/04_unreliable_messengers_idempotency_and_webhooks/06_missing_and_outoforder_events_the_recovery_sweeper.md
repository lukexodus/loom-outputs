## Missing and Out-of-Order Events: The Recovery Sweeper

### Advance Organizer

**Where you are.** This unit sits in "Unreliable Messengers." It builds on two ideas:

- **Three Outcomes, Not Two:** an outside call can succeed, definitively fail, or leave you not knowing.
- **The Webhook Inbox:** verify a webhook, store it, then apply it once, using the provider's event ID to spot repeats.

**The problem left over.** The inbox protects you against the *same* message arriving twice. It does not help when *different* messages arrive in the wrong order, or when no message arrives at all.

In Crime Scene 3 you met the orphaned charge: the provider took the money, but your records don't show it. This unit builds the part of the system that goes looking for it.

The login and signature boundary stays fixed here. Webhooks are already verified with a keyed hash (HMAC), and your calls to the provider use your own credentials.

> [!question] Entry Prediction  
> Your app records each wallet top-up as `pending` before asking the payment provider to charge the user.
>
> 1. **Top-up A:** the charge request timed out. Twenty minutes later, no webhook has arrived. What status should A have, and what should your system do?
> 2. **Top-up B:** you receive `succeeded`, and then `processing`. A handler copies each message's status into the row. What does the row say at the end?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. A stays `pending`, and your system **asks the provider**. A timeout and silence are both missing information. Neither one is evidence of failure.
> 2. The row ends as `pending` (that is what `processing` means to us), even though the money was taken. The handler assumed that the last message to *arrive* described the latest thing that *happened*.

### Concrete-to-Abstract Model

#### Case 1: the messages cross

Each webhook is a separate HTTP request. If one delivery fails, the provider may send it again later, while a newer message gets through immediately.

```mermaid
sequenceDiagram
    participant P as Provider
    participant A as Our app
    Note over P: 10.00.00 charge is processing (event 1)
    P--xA: deliver event 1, fails while app restarts
    Note over P: 10.00.05 charge succeeded (event 2)
    P->>A: deliver event 2, succeeded
    P->>A: 10.02.00 retry event 1, processing
```

This is **out-of-order delivery**: messages arrive in a different order from the events they describe. The two messages have different event IDs, so your duplicate check correctly lets both through.

#### Case 2: the silence

You send a ₱500.00 charge. The provider completes it, but the reply times out. The webhook is then lost, perhaps because your endpoint was down for longer than the provider kept retrying.

Nothing will happen next by itself. The row stays `pending`, the user is ₱500.00 poorer, and no error appears anywhere.

#### The two moves that fix both

**Authoritative state fetch:** instead of trusting what a message said some time ago, ask the provider what its record of this charge says *now*. It is "authoritative" because the provider is the one moving the money. A webhook becomes a doorbell: it tells you to go and look.

**Recovery sweeper:** a scheduled job that finds records which have been `pending` too long and performs that same fetch for each. It needs no doorbell.

```mermaid
flowchart TD
    W["Webhook stored in inbox"] --> F["Authoritative state fetch by our reference"]
    S["Recovery sweeper selects old pending rows"] --> F
    F --> D{"Definitive answer?"}
    D -- "succeeded or failed" --> A["One apply function, one transaction"]
    D -- "anything else" --> K["Stay pending and stay visible"]
    K -. "next sweep" .-> S
```

#### The invariant

> Every `pending` record past its age limit is asked about again and again until a definitive answer is applied, and it appears in a report for as long as it remains unresolved.

The sweeper cannot promise that every record gets resolved, because the provider may be down or still working. It can promise that **none is silently forgotten**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a ₱500.00 top-up

**Step 1: Write down the intent before calling.**

```sql
CREATE TABLE topups (
  reference       text PRIMARY KEY,   -- ours; also the idempotency key
  user_id         bigint NOT NULL REFERENCES users(id),
  amount_minor    bigint NOT NULL CHECK (amount_minor > 0),
  currency        text   NOT NULL,
  status          text   NOT NULL
                  CHECK (status IN ('pending','succeeded','failed')),
  created_at      timestamptz NOT NULL DEFAULT now(),
  last_checked_at timestamptz          -- when the sweeper last asked
);
```

*Why:* the sweeper can only search for what you wrote down. After a timeout you may have no provider ID, so you need your own `reference`, sent with the original request, to look the charge up. Check that your provider supports this lookup.

**Step 2: Ask, outside any database transaction.**

```ts
type Answer =
| { kind: "succeeded"; amountMinor: bigint; currency: string }
| { kind: "failed" }
| { kind: "processing" | "not_found" | "no_reply" };

async function fetchAnswer(ref: string): Promise<Answer> {
  try {
    return await provider.getByReference(ref);
  } catch {
    return { kind: "no_reply" }; // tells us nothing about the charge
  }
}
```

*Why:* a network call can take many seconds. Holding a transaction or row lock while waiting blocks other work.

**Step 3: Apply through one shared function.**

In this code, `tx.execute` returns the number of rows affected.

```ts
async function applyAnswer(ref: string, answer: Answer) {
  if (answer.kind !== "succeeded" && answer.kind !== "failed") {
    return "left pending";
  }
  return db.transaction(async (tx) => {
    const row = await tx.one(
      `SELECT user_id, amount_minor, currency
         FROM topups WHERE reference = $1`, [ref]);

    if (answer.kind === "succeeded" &&
        (answer.amountMinor !== BigInt(row.amount_minor) ||
         answer.currency !== row.currency)) {
      return "mismatch: left pending";
    }

    const won = await tx.execute(
      `UPDATE topups SET status = $2
        WHERE reference = $1 AND status = 'pending'`,
      [ref, answer.kind]);
    if (won === 0) return "already resolved";

    if (answer.kind === "succeeded") {
      await postEntry(tx, `topup:${ref}`, row.currency, [
        { account: "provider_receivable",
          amountMinor: answer.amountMinor },
        { account: `wallet:${row.user_id}`,
          amountMinor: -answer.amountMinor },
      ]);
    }
    return answer.kind;
  });
}
```

| Line of defence | What it prevents |
| --- | --- |
| Only `succeeded` or `failed` gets written | A late or slow "processing" answer undoing a result |
| Amount and currency compared as integer and code | Posting a figure you never asked for |
| `WHERE status = 'pending'` | Two workers both resolving the row |
| Status and journal entry in one transaction | "Marked succeeded, but no money recorded" |
| Unique business reference `topup:…` | A second posting, even if other code has a bug |

The entry is $+50000 + (-50000) = 0$ centavos. The provider now owes you ₱500.00, and you owe the user ₱500.00. No balance is overwritten by hand.

**Step 4: Sweep.**

```ts
async function sweep() {
  const stale = await db.query(
    `SELECT reference FROM topups
      WHERE status = 'pending'
        AND created_at < now() - interval '10 minutes'
      ORDER BY last_checked_at ASC NULLS FIRST
      LIMIT 100`);

  for (const { reference } of stale) {
    try {
      await db.execute(
        `UPDATE topups SET last_checked_at = now()
          WHERE reference = $1`, [reference]);
      await applyAnswer(reference, await fetchAnswer(reference));
    } catch (err) {
      console.error("sweep failed for", reference, err); // keep going
    }
  }
}
```

*Why each choice:*

- **Age limit:** it should be comfortably longer than your request timeout and the provider's usual completion time. Ten minutes is an example, not a rule.
- **Least recently checked first:** if you always took the oldest 100, then 100 stuck rows would block every newer row forever.
- **`try` inside the loop:** one bad record must not stop the rest.

**Step 5: Report what is still open.**

```sql
SELECT reference, amount_minor, currency, created_at, last_checked_at
  FROM topups
 WHERE status = 'pending'
   AND created_at < now() - interval '1 hour';
```

*Why:* this is your invariant written as a query. Run it separately from the sweeper, so that rows still show up if the sweeper itself has stopped. A person should look at what it returns, including amount mismatches.

#### The race, traced

The webhook worker and the sweeper both fetch `succeeded` for the same row.

| Order | Webhook worker | Sweeper |
| --- | --- | --- |
| 1 | `UPDATE` affects 1 row and locks it |  |
| 2 |  | `UPDATE` waits on that row |
| 3 | Posts the entry, commits |  |
| 4 |  | Rechecks `status`, affects 0 rows, posts nothing |

#### The `not_found` trap

`not_found` does **not** automatically mean "failed." Your original request may still be on its way to the provider, or the lookup may lag behind.

The safe default is to leave the row `pending` and let it appear in the report. Sending the charge again is safe only with the **same** idempotency key, and only while the provider still remembers that key. A new key, or a forgotten one, can create a second charge.

> [!question] Faded step: a payout backed by a hold  
> A seller withdraws ₱2,000.00. You placed a hold on that amount, recorded the payout as `pending`, and called the provider. Your sweeper now handles it. For each answer, choose **capture the hold**, **release the hold**, or **keep the hold**:
>
| Answer | Action |
| --- | --- |
| `succeeded` | ? |
| `failed` (definitive) | ? |
| `processing` | ? |
| `not_found` | ? |
| `no_reply` | ? |
>
> Then: the hold reaches its expiry time while the payout is still `pending`. Should the clock release it?

> [!check]- Answer & Why
>
| Answer | Action | Why |
| --- | --- | --- |
| `succeeded` | Capture | The money left, so post the entry and consume the hold in one transaction |
| `failed` | Release | The money definitely did not leave |
| `processing` | Keep | It may still leave |
| `not_found` | Keep | The request may still arrive |
| `no_reply` | Keep | You learned nothing |
>
> **The clock must not release it.** If it did, the seller could spend the ₱2,000.00 again while the first payout still completes: a double-spend. A hold that backs a payout with an unknown outcome should be excluded from automatic expiry and stay visible in the report.

#### Misconception repair

**"Events arrive in the order things happened."** They may not. Delivery order depends on network delays and retries. Sorting stored messages by timestamp is not enough either, because you cannot sort a message that hasn't arrived yet. Make arrival order irrelevant instead: fetch the current record, write only definitive answers, and write them only over `pending`.

**"No webhook means nothing happened."** Silence has several causes: the charge is still processing, delivery failed, your endpoint was down, or the request never reached the provider. These look identical from your side. Only asking can separate them, and sometimes not on the first try.

**Three shortcuts that do not rescue you:**

| Tempting idea | Why it fails |
| --- | --- |
| "Use two-phase commit (all parties promise, then all commit)" | An external payment API typically offers no way to join your database transaction. You record, call, and recover. |
| "Just add to the `balance` column" | It keeps no record of *why* the number changed, and a repeated or racing update can corrupt it. Post journal entries and derive or maintain the balance with them. |
| "Parse the amount as a decimal number" | In JavaScript, `4.35 * 100` gives `434.99999999999994`. Convert the provider's amount text into integer minor units using the currency's exponent, never through floating point. |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Your inbox verifies signatures, rejects duplicate event IDs, and applies each event exactly once. Why can you still end up with an orphaned charge, and what does the sweeper do differently?

> [!check]- Answer & Why  
> The inbox only acts **when a message arrives**. It controls what happens to received messages and has no power over lost ones. The sweeper starts from **your own unresolved records** and their age, so it acts even when nothing arrives. It asks the provider and feeds definitive answers into the same apply function, which keeps the two paths from posting twice.

> [!question] 2. Apply it to a new case  
> A ticket marketplace sells a ₱1,000.00 ticket. The organizer is owed 95% and the platform keeps 5%. A paid order should grant one ticket.
>
> - **Order X:** a `refund.completed` webhook (a full refund) arrives while the order is still `pending`. The `payment.succeeded` webhook shows up later.
> - **Order Y:** no webhook ever arrives.
>
> Design the handling, including the journal lines in centavos for X. Assume a full refund also returns the platform fee. Then name one lost event that this sweeper would **not** catch.

> [!check]- Answer & Why  
> **Order X.** Treat the refund message as a doorbell and fetch the provider's record. It shows that the payment succeeded and was then refunded. Record both, in that order.
>
| Account | Sale `order:X` | Refund `refund:<provider refund ID>` |
| --- | --- | --- |
| `provider_receivable` | +100000 | −100000 |
| `seller_payable:organizer` | −95000 | +95000 |
| `platform_fee_revenue` | −5000 | +5000 |
| **Sum** | **0** | **0** |
>
> The sale entry, the order's status change and the ticket grant commit together. The refund entry and ticket revocation commit together under their own unique reference. The sale stays in the journal, because a refund is a new event. When the late `payment.succeeded` arrives, the single-winner update affects 0 rows, so nothing is posted or granted again.
>
> **Order Y.** After the age limit, the sweeper fetches by your reference. `succeeded` posts the sale and grants the ticket, `failed` marks the order failed, and anything else leaves it `pending` and reportable.
>
> **What slips through.** A lost refund webhook on an order already marked `succeeded`: this sweeper only selects `pending` rows. Refunds that *you* start should get their own `pending` record and be swept too. Refunds started on the provider's side need a comparison against the provider's **settlement file**, its periodic list of money actually moved, matched against your ledger.

### Retention Anchors

**Core primitives**

- **Out-of-order delivery:** arrival order is not event order.
- **Authoritative state fetch:** ask the provider what is true now.
- **Recovery sweeper:** select aging `pending` records, ask, and apply definitive answers.

**Causal edges**

- Retries and delays → messages can cross → never copy a message's status blindly.
- Lost message → nothing triggers → something must start from your own records.
- Webhook and sweeper can collide → one apply function, a single-winner update and a unique reference → one posting.
- No definitive answer → no money decision → the record stays visible.

**Boundary conditions**

- The sweeper finds only intents you saved before calling.
- A sweep of `pending` rows does not discover later changes to resolved ones.
- `not_found`, `processing` and `no_reply` are not failures.
- The provider's answer describes its side. Your ledger changes only through your own transaction.

**Next:** how often to repeat an unanswered question, and what to do when repeating stops helping.
