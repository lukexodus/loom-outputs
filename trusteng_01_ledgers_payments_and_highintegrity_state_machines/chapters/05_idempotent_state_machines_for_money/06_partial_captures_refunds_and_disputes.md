## Partial Captures, Refunds and Disputes

### Advance Organizer

**Where you are.** You have a payment state machine in which a state change and its money entry happen together. Three earlier ideas carry this unit:

- **State Change and Money Move Together:** a transition and its journal entry commit in one transaction, or neither does.
- **Correct by Adding, Never by Editing:** a posted entry is never changed. You record what happened next as a new entry.
- **Write Skew in Money:** two transactions each check a shared limit, write *different* rows, and together break it.

**The problem.** One payment is rarely one money movement. It can be collected in pieces, returned in pieces, and pulled back by someone else weeks later.

| Term | Plain meaning |
| --- | --- |
| **Authorize** | The customer's bank sets money aside. Nothing has moved yet. |
| **Partial capture** | You collect only some of the authorized amount, for example for the items you shipped. |
| **Partial refund** | *You* choose to return some of the captured amount. |
| **Dispute** | The customer challenges the payment through their own bank. |
| **Chargeback** | The money is pulled back from you because of a dispute. You did not choose this. |

**Assumptions for this unit.** The database is PostgreSQL at READ COMMITTED. Callers are already authenticated and webhook signatures already verified. Amounts are integer US cents. The provider allows several captures per authorization (many setups allow only one, so check yours).

> [!question] Entry Prediction  
> A $100 payment is captured. Two support agents each submit a $60 refund at the same moment. Each request runs in its own transaction: it adds up the existing refund rows, checks `sum + 60 <= 100`, then inserts a new refund row.
>
> What happens? Would locking the existing refund rows fix it?

> [!check]- Answer & Why  
> Both can be approved, committing $120 of refunds against $100. Each transaction reads a sum of 0 before the other has committed.
>
> Locking existing refund rows does not help, because there are none to lock, and a lock on existing rows never stops a *new* row from being inserted. Both requests must be forced through **one shared row**.
>
> Your provider may reject the second refund. Treat that as a backstop, not as your control: by then your own records have already approved it.

---

### Concrete-to-Abstract Model

#### One order, many movements

A customer orders three items costing $45, $25 and $30.

| Step | What happens | Authorized | Captured | Refunded | Refund pending |
| --- | --- | --- | --- | --- | --- |
| 1 | Checkout | 100 | 0 | 0 | 0 |
| 2 | Two items ship | 100 | 70 | 0 | 0 |
| 3 | Third item ships | 100 | 100 | 0 | 0 |
| 4 | $20 refund succeeds | 100 | 100 | 20 | 0 |
| 5 | $15 refund sent, no answer yet | 100 | 100 | 20 | 15 |

After step 5, how much more may you refund? **$65, not $80.** The pending $15 might already have succeeded at the provider. You release it only on definitive failure.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 215" width="100%" role="img" aria-label="Nested payment amount limits (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Nested payment amount limits (svg_diagram)</title>  
<text x="10" y="42" fill="currentColor">Authorized</text>  
<rect x="130" y="22" width="500" height="32" fill="`#8888ff`" fill-opacity="0.25" stroke="currentColor" />  
<text x="380" y="43" text-anchor="middle" fill="currentColor">100.00 ceiling for captures</text>  
<text x="10" y="102" fill="currentColor">Captured</text>  
<rect x="130" y="82" width="350" height="32" fill="`#33aa66`" fill-opacity="0.30" stroke="currentColor" />  
<rect x="480" y="82" width="150" height="32" fill="`#33aa66`" fill-opacity="0.30" stroke="currentColor" />  
<text x="305" y="103" text-anchor="middle" fill="currentColor">capture 1: 70.00</text>  
<text x="555" y="103" text-anchor="middle" fill="currentColor">capture 2: 30.00</text>  
<text x="10" y="162" fill="currentColor">Refunds</text>  
<rect x="130" y="142" width="100" height="32" fill="`#dd5555`" fill-opacity="0.40" stroke="currentColor" />  
<rect x="230" y="142" width="75" height="32" fill="`#ddaa33`" fill-opacity="0.40" stroke="currentColor" />  
<rect x="305" y="142" width="325" height="32" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="180" y="163" text-anchor="middle" fill="currentColor">done 20</text>  
<text x="267" y="163" text-anchor="middle" fill="currentColor">pending 15</text>  
<text x="467" y="163" text-anchor="middle" fill="currentColor">still refundable: 65.00</text>  
<text x="380" y="202" text-anchor="middle" fill="currentColor">Each lower bar must fit inside the confirmed total above it (svg_diagram)</text>  
</svg>

#### The rule

A **cumulative amount limit** caps the *running total* of many operations, not the size of each one. Both finished and in-flight operations use up room.

$$
\text{captured} + \text{capture pending} \le \text{authorized}
$$

$$
\text{refunded} + \text{refund pending} \le \text{captured}
$$

Those running totals live as columns on the **one payment row**, so every request has to pass through it.

Each partial capture and each partial refund is also **its own record**, with its own ID, idempotency key, state (`pending → succeeded` or `failed`) and journal entry. A single payment status such as `partially_refunded` cannot say which refunds are done and which are still unknown.

The totals are a **materialized** copy (a stored total kept for fast decisions). They are safe only because they change in the same transaction as the records behind them, and can be recomputed from those records.

---

### Worked -> Faded Practice + Misconception Repair

#### Misconception 1: "Each refund is valid on its own, so approve each one"

```mermaid
sequenceDiagram
    participant A as Refund request A
    participant DB as Database
    participant B as Refund request B
    A->>DB: Sum existing refunds, gets 0
    B->>DB: Sum existing refunds, gets 0
    Note over A: 0 + 6000 is within 10000, approve
    Note over B: 0 + 6000 is within 10000, approve
    A->>DB: Insert refund 6000 and commit
    B->>DB: Insert refund 6000 and commit
    Note over DB: 12000 approved against 10000 captured
```

"Valid" is not a property of one refund. It depends on every other refund, including ones being decided right now.

#### Worked Example 1: reserve a partial refund

```python
def request_refund(db, provider, payment_id, amount, key, fingerprint):
    with db.transaction():
        if not claim_key(db, key, fingerprint):        # step 1
            return replay_or_reject(db, key, fingerprint)

        changed = db.execute("""                       -- step 2
            UPDATE payments
               SET refund_pending = refund_pending + %(amt)s
             WHERE id = %(pid)s
               AND refunded + refund_pending + disputed + %(amt)s
                   <= captured
        """, {"amt": amount, "pid": payment_id}).rowcount

        if changed == 0:
            return store_response(db, key, "rejected: over limit")

        refund_id = insert_refund(db, payment_id, amount,  # step 3
                                  state="pending", key=key)

    outcome = provider.refund(payment_id, amount, idempotency_key=key)  # step 4
    return apply_refund_outcome(db, payment_id, refund_id, amount, outcome)
```

This is Python-like pseudocode. `disputed` is the amount currently pulled back by disputes, explained below. The refunds table also needs `CHECK (amount > 0)`, because a negative "refund" would create extra room.

| Step | Why it is there |
| --- | --- |
| 1. Claim the key | A retry of the *same* intent must not reserve twice. |
| 2. Conditional update | Check and reservation are one statement, so there is no gap between them. |
| 3. Pending record | The intent survives a crash, and the recovery sweeper can find it. |
| 4. Call after commit | The room is taken before money can move. |

**Trace the two $60 requests.** A updates the row first. B's update waits on that row. When A commits, PostgreSQL re-checks B's `WHERE` against the *new* row: `0 + 6000 + 0 + 6000 <= 10000` is false. B changes zero rows and is rejected.

This works because the totals are columns of the row being updated. A `SUM` subquery over the refunds table inside `WHERE` would still use the statement's older snapshot and could miss A's refund.

> [!question] Faded step: the capture side  
> Write the reservation statement for a partial capture of `:amt`. The payment row has `status`, `expires_at`, `authorized`, `captured` and `capture_pending`. Capturing is allowed only while the status is `authorized` and the hold has not expired.

> [!check]- Answer & Why
>
> 
>
```sql
UPDATE payments
   SET capture_pending = capture_pending + :amt
 WHERE id = :pid
   AND status = 'authorized'
   AND expires_at > now()
   AND captured + capture_pending + :amt <= authorized;
```
>
> `capture_pending` counts because an unanswered capture may have succeeded. The status and expiry tests sit **inside the write**, so they cannot go stale between a check and the update. One row changed means reserved; zero means refused.

#### Worked Example 2: apply the refund's outcome

```python
def apply_refund_outcome(db, payment_id, refund_id, amount, outcome):
    if outcome.unknown:
        return "pending"              # keep the room reserved; query later

    with db.transaction():
        p = lock_payment(db, payment_id)        # SELECT ... FOR UPDATE
        new = "succeeded" if outcome.succeeded else "failed"
        if not move_refund(db, refund_id, "pending", new):   # guarded update
            return already_applied_or_escalate(db, refund_id, new)

        release_pending(db, payment_id, amount)
        if outcome.succeeded:
            post_refund_entry(db, p, refund_id, amount)   # uses p.refunded as it was
            add_refunded(db, payment_id, amount)
    return new
```

The guarded update means a duplicate webhook cannot post or count the refund twice.

**Splitting the platform fee.** Say the $100 sale gave the platform a 10% fee (1000 cents) and the seller 9000. A refund takes back a share of each. Rounding each share on its own loses pennies, so compute the **cumulative** fee share and subtract what earlier refunds already took:

```python
fee_part = fee * (refunded_before + amount) // captured \
         - fee * refunded_before // captured
seller_part = amount - fee_part
```

`//` is division that drops the remainder. Because `seller_part` is whatever is left over, the two parts always add up to the refund.

| Refund (cents) | Refunded before | Cumulative fee share | This fee part | Seller part |
| --- | --- | --- | --- | --- |
| 3333 | 0 | 333 | 333 | 3000 |
| 3333 | 3333 | 666 | 333 | 3000 |
| 3334 | 6666 | ? | ? | ? |

> [!question] Faded step: finish the last row  
> Fill in the three blanks. What would go wrong if each fee part were computed alone as `fee * amount // captured`?

> [!check]- Answer & Why  
> The cumulative share is `1000 * 10000 // 10000 = 1000`, so the fee part is `1000 - 666 = 334` and the seller part is `3334 - 334 = 3000`.
>
> Computed alone, the three fee parts would be 333 + 333 + 333 = 999. A fully refunded sale would leave 1 cent of fee revenue behind, and the seller would have paid that cent. The cumulative method returns exactly 1000 when the total reaches 100%.

#### Misconception 2: "Once captured, the money is safe"

Capture is not the end. A **chargeback path** is the separate sequence a dispute follows. In the simplified provider model used here:

```mermaid
stateDiagram-v2
    [*] --> open: opened / post clawback and fee
    open --> won: won / post reversing entry
    open --> lost: lost / no new money entry
    won --> [*]
    lost --> [*]
```

- **Opened:** the provider removes the money immediately and charges a dispute fee.
- **Won:** your evidence is accepted and the disputed amount comes back. In this model the fee does not.
- **Lost:** the money stays gone.

Real providers have more states and differ on timing and fees, so map each of theirs explicitly.

#### Worked Example 3: claw back a completed payment

The sale is captured, the provider has paid it into your bank, and you have paid the seller. Weeks later, a $100 dispute opens with a $15 fee.

**Policy chosen here:** the seller bears their share, the platform gives up its commission, and the platform pays the dispute fee. A real business must decide this and write it down.

Positive numbers are debits, negative numbers are credits, all in cents.

| Entry | Provider clearing | Bank | Seller payable | Fee revenue | Dispute fee expense |
| --- | --- | --- | --- | --- | --- |
| Capture | +10000 |  | −9000 | −1000 |  |
| Provider pays you | −10000 | +10000 |  |  |  |
| You pay seller |  | −9000 | +9000 |  |  |
| **Dispute opened** | −10000 |  | +9000 | +1000 |  |
| **Dispute fee** | −1500 |  |  |  | +1500 |
| **Balance** | **−11500** | **+1000** | **+9000** | **0** | **+1500** |

Why each result matters:

1. **Clearing is −11500.** You now owe the provider, which will typically take it from later payouts to you.
2. **Seller payable is +9000.** A liability with a debit balance means the *seller owes you*. You may never recover it.
3. **Nothing old was edited.** The capture and payout stay true, and the clawback is a new event.
4. **Every row sums to zero**, so the books still balance while you are losing money.

The same transaction creates the dispute record (unique provider dispute ID), locks the payment row, raises `disputed`, and posts both entries.

> [!question] Faded step: you win the dispute  
> Which entry do you post? What are the seller payable and fee revenue balances afterward, and is the platform back where it started?

> [!check]- Answer & Why  
> Post a **reversing entry** for the principal: provider clearing +10000, seller payable −9000, fee revenue −1000. Lower `disputed` by 10000 and move the dispute `open → won`, all in one transaction.
>
> Seller payable returns to 0 and fee revenue to −1000 (a $10 credit). The $15 fee expense remains, so the platform is $5 worse off than before it ever made the sale's $10 commission disappear and return. Winning does not undo everything.

#### When a dispute collides with a refund

A $60 refund is pending, and a $100 dispute arrives on the same $100 payment. The totals now claim $160.

**Do not reject the dispute.** The provider has already taken the money. Refusing to record it only makes your books wrong. Record it, then escalate to a person, because the customer may be paid back twice.

The design rule is **gate your decisions, record the world's facts**:

| Control | What it covers |
| --- | --- |
| Refund `WHERE` gate | Your *choice*: includes pending refunds and `disputed` |
| `CHECK (refunded <= captured)` and `CHECK (captured <= authorized)` | Confirmed totals that should never be exceeded |
| Over-commitment report | Detects collisions that prevention cannot stop |
| Non-negative balance rule | Apply it to payouts you choose to make, not to block a clawback |

Dispute webhooks can also repeat or arrive out of order:

| Current state ↓ / Event → | opened | won | lost |
| --- | --- | --- | --- |
| no record | apply opening | fetch authoritative state, then apply | fetch authoritative state, then apply |
| open | already applied | reverse, move to won | move to lost |
| won | already applied | already applied | contradiction: escalate |
| lost | already applied | contradiction: escalate | already applied |

#### Catch what webhooks miss

These two queries list payments that need attention.

```sql
-- Stored totals disagree with the refund records
SELECT p.id
  FROM payments p LEFT JOIN refunds r ON r.payment_id = p.id
 GROUP BY p.id
HAVING p.refunded <> COALESCE(SUM(r.amount) FILTER (WHERE r.state = 'succeeded'), 0)
    OR p.refund_pending <> COALESCE(SUM(r.amount) FILTER (WHERE r.state = 'pending'), 0);

-- More is promised or taken back than was ever captured
SELECT id FROM payments
 WHERE refunded + refund_pending + disputed > captured;
```

Also compare the journal with the provider's **settlement file**, its periodic list of amounts added to and removed from your balance. A dispute line with no matching entry may mean a webhook never arrived. Fetch the current state and post what is missing.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate proposes `CHECK (refunded + disputed <= captured)` "so we can never return too much." What fails in production, and why is `disputed` still in the refund gate?

> [!check]- Answer & Why  
> If a refund has already succeeded and a full dispute then arrives, the constraint rejects the dispute transaction. The provider has taken the money anyway, so your journal now overstates what you hold, and retrying the webhook fails every time.
>
> `disputed` belongs in the gate because starting a refund is **your decision**, which you can refuse. A chargeback is **an external fact**, which you can only record and respond to.

> [!question] 2. Transfer to a new domain  
> A customer pays $200 for a 10-class pass ($20 per class). Booking uses classes. Unused classes can be refunded. The row has `purchased`, `used`, `refund_pending`, `refunded` and `status`.
>
> 1. With 6 classes used, a 3-class refund and a 2-class booking arrive together. What must happen?
> 2. Write both gates.
> 3. Later, with 6 used and 4 unused, a $200 dispute opens. What do you do?

> [!check]- Answer & Why  
> **1.** Only 4 classes are free. Each request fits alone (9 and 8 of 10), but together they need 11. Exactly one must win. Bookings and refunds are different operations drawing on the **same** limit, so both go through the same row.
>
> **2.** Refund gate, followed in the same transaction by a pending refund record:
>
> 
>
```sql
UPDATE passes SET refund_pending = refund_pending + :n
 WHERE id = :id AND status = 'active'
   AND used + refund_pending + refunded + :n <= purchased;
```
>
> Booking gate, followed in the same transaction by the booking record:
>
> 
>
```sql
UPDATE passes SET used = used + :n
 WHERE id = :id AND status = 'active'
   AND used + refund_pending + refunded + :n <= purchased;
```
>
> Both require `:n > 0`.
>
> **3.** In one transaction, record the dispute, set the pass to `disputed` (which closes both gates), and post the clawback. One reasonable policy, in cents:
>
| Account | Amount |
| --- | --- |
| Liability for unused classes | +8000 |
| Dispute loss (classes already used) | +12000 |
| Provider clearing | −20000 |
>
> Post any dispute fee separately. Do not delete the 6 bookings, because those classes happened. Escalate the loss. If the dispute is won, post a reversing entry and reactivate the pass through a guarded transition.

---

### Retention Anchors

**Core primitives**

- **Cumulative limit:** confirmed + pending + requested must fit under the parent amount.
- **Partial refund:** its own record, key, state and journal entry.
- **Chargeback path:** open, then won or lost, on an already captured payment.

**Causal edges**

- Separate refund rows with a shared limit → write skew → force every request through one row.
- Unknown outcome → money may have moved → keep the amount reserved.
- Independent rounding → lost pennies → split from the cumulative total.
- Dispute opened → money already removed → post new entries, even if a balance turns negative.

**Boundary conditions**

- The conditional update protects totals stored on the locked row, not a `SUM` subquery over other rows.
- A winning dispute may not return the fee.
- Some providers allow capturing above the authorization, such as for tips. If yours does, store the permitted ceiling as its own number.
- **One sentence to keep:** *gate your decisions, record the world's facts.*
