## Entitlements as Ledger Units

### Advance Organizer

You have built a ledger that moves money without silently creating or losing it. Many products also move **entitlements**, meaning rights to get something later: a concert ticket, a seat, 100 API calls, 10 gym classes.

Entitlements fail the same ways money does. The last seat is sold twice, a repeated webhook grants credits twice, or a crash leaves a paid customer with no ticket.

This unit reuses your journal, holds, state transitions, outbox and reconciliation. Three ideas are new: a **non-money unit of account**, the **grant, reserve, consume, revoke** lifecycle, and **entitlement conservation**.

Two things stay fixed throughout. The database is PostgreSQL at READ COMMITTED. Callers are already authenticated and authorized (your OAuth/OIDC boundary), and webhooks have already passed the HMAC and replay-window checks.

> [!question] Entry Prediction  
> An API product stores one number, `users.credits`. Ana has 100. Two workers each read 100, each check that it is at least 70, and each write `credits = 30`, where 30 was computed in application code.
>
> What is the final value? How many jobs ran? What can you prove afterwards from the database?

> [!check]- Answer & Why  
> The final value is **30** and **two** jobs ran, using 140 credits from a balance of 100. This is a lost update: both workers decided from the same old value, and the second write replaced the first.
>
> You can prove almost nothing from this column. It holds only the latest result, so it cannot show that two jobs ran, or why the number changed.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a flag at the door

Show 881 has 100 general admission spots. The first design adds `has_ticket BOOLEAN` to Ana's user record. Then real events arrive.

| What happens | What the flag design does |
| --- | --- |
| Ana buys 2 tickets | `TRUE` cannot say "2" |
| Two buyers check for the last spot at once | Both see it free, both get `TRUE` |
| The "paid" webhook arrives twice | Setting `TRUE` twice looks harmless, but a `seats_left = seats_left - 1` beside it runs twice |
| The database commits, then the process crashes before telling the door system | Ana has paid, the door turns her away |
| Ana is refunded for 1 ticket of 2 | `TRUE` and `FALSE` are both wrong |

The underlying question is the one you asked about money: **where is each unit now, and what moved it there?**

#### Representational: buckets and moves

Treat each spot as one unit that always sits in exactly one account, pictured as a bucket. A change is a move between buckets.

```mermaid
flowchart LR
    I["Issuer"] -->|"issue capacity"| U["Unsold"]
    U -->|"reserve"| H["Held for order"]
    H -->|"release"| U
    H -->|"grant"| A["Ana available"]
    A -->|"reserve for refund"| R["Held for refund"]
    R -->|"refund failed"| A
    R -->|"revoke and resell"| U
    A -->|"revoke and destroy"| V["Revoked"]
    A -->|"consume"| C["Consumed"]
```

The **unit code** `SEAT:881:GA` labels what is being counted, just as `USD` labels cents. A posting is now a whole-number quantity plus a unit code. This is a **non-money unit of account**: a countable thing, other than currency, that your ledger records.

#### Worked example: Ana buys 2, returns 1, attends

The sign convention is unchanged: a debit is positive (into a bucket) and a credit is negative (out of it). Before sales open, one entry issues capacity: issuer −100, unsold +100.

| Step | Seat postings | Why this move |
| --- | --- | --- |
| 1. Reserve at checkout | unsold −2, held +2 | Claim the spots **before** calling the payment provider, so nobody else can buy them while the outcome is pending |
| 2. Grant on confirmed payment | held −2, Ana +2 | Only evidence of payment makes the spots hers |
| 3. Reserve for refund | Ana −1, refund-held +1 | Freeze the spot so she cannot use it while the refund is in flight |
| 4. Revoke on confirmed refund | refund-held −1, unsold +1 | The money is going back, so the spot can be sold again |
| 5. Consume at the gate | Ana −1, consumed +1 | The entitlement has been used |

Balances after each step ("held" combines both kinds of hold):

| After | Issuer | Unsold | Held | Ana | Consumed | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Issue | −100 | 100 | 0 | 0 | 0 | **0** |
| 1 | −100 | 98 | 2 | 0 | 0 | **0** |
| 2 | −100 | 98 | 0 | 2 | 0 | **0** |
| 3 | −100 | 98 | 1 | 1 | 0 | **0** |
| 4 | −100 | 99 | 0 | 1 | 0 | **0** |
| 5 | −100 | 99 | 0 | 0 | 1 | **0** |

#### Money and seats in one entry

At $40.00 per ticket, step 2 records both sides of the purchase. Cents are stored as integers.

| Account | Unit code | Quantity |
| --- | --- | --- |
| Provider receivable | USD | +8000 |
| Seller payable | USD | −8000 |
| Held for order 7001 | SEAT:881:GA | −2 |
| Ana available | SEAT:881:GA | +2 |

USD sums to zero, and seats sum to zero **separately**. You never add 8000 cents to 2 seats. The price links them through the order, but it is not a unit of either one. (When that money counts as earned revenue is an accounting policy question that this unit does not settle.)

#### Abstract: the rule

For every entry $e$ and every unit code $u$, the posted quantities $q_p$ satisfy:

$$
\sum_{p \in e,\ \text{unit}(p)=u} q_p = 0
$$

Since every entry sums to zero, the whole ledger does too. Let $N_u = -B_{\text{issuer},u}$ be the number of units issued. Then:

$$
N_u = \text{unsold} + \text{held} + \text{available} + \text{consumed} + \text{revoked}
$$

**Entitlement conservation** means every issued unit is in exactly one bucket and changes bucket only through a recorded, allowed move. Enforce and check four things:

1. Each entry sums to zero per unit code.
2. Every bucket except the issuer stays at zero or above.
3. Each held balance matches its open hold records.
4. Each materialized (stored running) balance equals the sum of its postings.

Rule 1 as a violation query, where `HAVING` filters the grouped results:

```sql
SELECT entry_id, unit_code, SUM(quantity) AS off_by
FROM postings
GROUP BY entry_id, unit_code
HAVING SUM(quantity) <> 0;   -- any row is a violation
```

### First-Principles Mechanism & Misconceptions

#### Why the last spot cannot be sold twice

Your single posting function runs the reserve step as one transaction:

```sql
BEGIN;
INSERT INTO entries (business_ref, kind)
VALUES ('reserve:order-7001', 'reserve')
ON CONFLICT (business_ref) DO NOTHING
RETURNING entry_id;          -- no row: already applied, so stop and ROLLBACK

UPDATE balances SET quantity = quantity - 2
 WHERE account_id = :unsold AND unit_code = 'SEAT:881:GA'
   AND quantity >= 2;        -- 0 rows: sold out, so ROLLBACK

UPDATE balances SET quantity = quantity + 2
 WHERE account_id = :held AND unit_code = 'SEAT:881:GA';

INSERT INTO postings (entry_id, account_id, unit_code, quantity)
VALUES (:entry, :unsold, 'SEAT:881:GA', -2),
       (:entry, :held,   'SEAT:881:GA',  2);

INSERT INTO holds (order_id, unit_code, quantity, status, expires_at)
VALUES (7001, 'SEAT:881:GA', 2, 'open', :expires_at);
COMMIT;
```

The check and the subtraction are one statement, so there is no check-then-act gap. A second buyer updating the same row waits. After the first commits, PostgreSQL re-tests `quantity >= 2` against the new value. If too few remain, zero rows change.

If a repeated `business_ref` arrives with different details, compare request fingerprints and reject it.

#### Why a paid order gets its seats exactly once in effect

When the "paid" webhook arrives, one commit does all of this:

1. Insert the provider event ID into the inbox, so a redelivery is recognized.
2. Move the order from `reserved` to `paid` with a guarded update.
3. Post the grant entry under `grant:order-7001` and close the hold.
4. Write an outbox row, "tickets granted", for the door system.

The inbox catches the same event twice. The unique business reference also catches two *different* events about the same order. The outbox relay may send its message more than once, so the door system needs a consumer inbox.

**Boundary: payment succeeds after the hold was released.** The guarded update changes zero rows because the order is no longer `reserved`. This is a contradiction, not a duplicate. Escalate it, then refund or reserve again according to a stated rule. To make it rarer, have the expiry job query the provider before releasing, and keep the hold while the outcome is unknown.

**Why not two-phase commit?** It needs every participant to support "prepare" and then wait. A typical payment HTTP API gives your database no such vote. Use the saga you know: reserve locally, charge with an idempotency key, then grant. Release on definitive failure, or refund if a charge succeeded and you cannot grant.

#### Misconception 1: "Double-entry applies only to money"

> [!question] Predict  
> A bug runs `UPDATE balances SET quantity = quantity + 5` for Ana's seats, with no posting. Which check notices, and would a flag design notice?

> [!check]- Answer & Why  
> The recomputation check (rule 4) notices: Ana's stored balance is now 5 more than the sum of her postings. A flag has no independent history to compare against, so it cannot notice.

**Refute:** double-entry relies on countable things moving between accounts, not on those things having a price. Seats move, so the same checks apply.

**Repair:** think "one balanced ledger per unit code". But balance alone is not enough. A grant posted twice balances perfectly both times; unique business references prevent that.

#### Misconception 2: "An entitlement is just a flag on the user"

> [!question] Predict  
> Ana holds 2 tickets. Two turnstiles scan the **same** ticket, T-1, at once. The only protection is `quantity >= 1`. What happens?

> [!check]- Answer & Why  
> Both scans can succeed. After the first, Ana still has 1, so the second passes and uses up her other ticket. A quantity check knows *how many*, not *which one*. Give each consume the business reference `consume:ticket:T-1`, which the second scan cannot insert.

**Refute:** a flag has no quantity, history, holder of record for each move, or place to put a pending unit.

**Repair:** the journal is the record. A flag such as `can_enter` is acceptable only as a view derived from it.

#### Three shortcuts that still fail here

- **"A mutable balance column is safe."** Not as the only record. A materialized balance is safe to rely on here because it changes in the same transaction as append-only postings and can be recomputed.
- **"Floats are fine for credits."** Adding `0.1` ten times in binary floating point gives slightly less than 1. Declare a smallest unit per code, such as thousandths of a credit, and store integers.
- **"Splitting a price is just division."** Refunding three tickets bought for $100.00 at 3333 cents each strands 1 cent. Allocate 3334, 3333 and 3333 at purchase and record the split. For ¥1,000, where the yen is the smallest unit, record 334, 333 and 333.

#### Boundaries of the single-row check

A rule spanning rows, such as "at most 4 spots per buyer across general and VIP", can suffer write skew. Make contenders update one shared per-buyer row, or use SERIALIZABLE with a retry wrapper free of external side effects. A version column with compare-and-swap (write only if the version is unchanged) protects only the row carrying that version.

#### Reconciling units against the outside world

Your ledger cannot confirm itself. Money is matched across ledger, provider settlement file and bank statement. Seats have no bank statement, so use the system that observed real use, here the door scanner's admission export.

| Finding after the aging window | Likely meaning |
| --- | --- |
| Settlement line, no grant | Paid but no seat |
| Grant, no settlement line | Seat given without confirmed money |
| Admission, no consume entry | Missed or lost consume |
| Consume entry, no admission | Wrong consume, or a gap in the export |

Each finding is a **break** (an unresolved mismatch) with an owner. Fix it with a linked, approved adjusting entry, never by editing history. Include the unit code in each entry's canonical serialization. Otherwise someone could relabel a general spot as VIP without changing the hash.

### Contrasting Cases

|  | General admission | Numbered seat A12 | Prepaid API credits | Dark mode setting (non-example) |
| --- | --- | --- | --- | --- |
| Unit code | `SEAT:881:GA` | `SEAT:881:A12` | `CREDIT:API` | None |
| Interchangeable? | Within this show and class | No, it is its own code | Yes, if terms match | Not a quantity |
| Supply | Capped at 100 | Capped at 1 | Issued with each purchase | None |
| Reserve means | Checkout in progress | Checkout in progress | Job running, cost estimated | Nothing |
| Model | Unit ledger | Unit ledger | Unit ledger | Plain setting, audited if needed |

Units share a code only if any one can replace any other without changing what the holder is owed. Credits expiring in March and in June need different codes, such as `CREDIT:API:2027-03` and `CREDIT:API:2027-06`.

#### What differs from money

| Question | Money in your ledger | Entitlements |
| --- | --- | --- |
| Who creates supply? | Your ledger records money that exists outside it | Your business often issues the right itself |
| Conversion | Currencies convert at a captured rate | Unit types convert only if a business rule says so |
| Smallest unit | Set by the currency | You choose and declare it |
| Expiry | Holds expire, the money stays | The right itself may expire, as a recorded move |
| Outside evidence | Settlement file, bank statement | Door scans, usage meter, license report |

#### Faded example: API credits

Ana buys 100 credits. **Given:** the grant is issuer −100, Ana +100. A job may cost up to 50, so **given:** reserve with Ana −50, job-held +50.

> [!question] Your step 1  
> The job finishes and actually used 32. Write the postings and state Ana's available balance.

> [!check]- Answer & Why  
> Job-held −50, consumed +32, Ana +18, all in one entry with the hold's status change. Ana has 100 − 50 + 18 = **68**. One entry prevents a crash from consuming the 32 while leaving the other 18 stuck.
>
> If the job had needed 60, you could not capture 60 from a hold of 50. You would need a further successful reservation before doing the extra work.

> [!question] Your step 2  
> The bank now forces the whole purchase to be reversed (a chargeback). What happens to the units?

> [!check]- Answer & Why  
> Revoke what remains: Ana −68, revoked +68. The final balances are issuer −100, consumed 32, revoked 68, which sum to zero.
>
> The 32 used credits cannot be revoked, because that would take Ana below zero or erase real usage. Record the money reversal in full and open a case for the unrecovered value. If your product allows debt instead, model it as an explicit account.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can a ledger pass every zero-sum check and still have granted an order's seats twice? What stops it?

> [!check]- Answer & Why  
> Each duplicate grant moves units from one bucket and adds them to another, so each sums to zero. Zero-sum detects one-sided changes, not repeated intentions. A unique business reference per grant, a guarded order transition in the same commit, and inbox deduplication stop the repeat.

> [!question] 2. Discrimination  
> A venue gives floor and balcony tickets the single code `SEAT:902`, with 50 units each pooled as 100. Every check passes. What can still go wrong?

> [!check]- Answer & Why  
> It can sell 60 floor tickets and 40 balcony tickets. The total respects 100, but the floor holds 50. The two are not interchangeable, so they need separate codes and separate unsold balances. A check can only protect a limit that the model represents.

> [!question] 3. Novel transfer  
> A studio sells 10-class packs. Customers book, attend, cancel or fail to show, and no-shows lose the class. A check-in tablet must learn of bookings. Payment webhooks can repeat, and your process can crash after any commit. Sketch the unit code, moves, duplicate defenses and reconciliation.

> [!check]- Answer & Why
>
> - **Unit:** `CLASS:studio-pass`, smallest unit 1. Split the code if packs carry different terms or expiry dates.
> - **Moves:** grant is issuer to available. Booking reserves (available to held). Attendance or no-show consumes (held to consumed). A timely cancellation releases (held to available). A refund reserves unused classes, then revokes them once the refund is confirmed.
> - **Races and repeats:** conditional update on available; unique references per purchase and booking; a guarded booking status so only one of cancel, attend or no-show wins.
> - **Crashes:** write the outbox message in the booking's commit. A relay retries, and the tablet deduplicates.
> - **Reconciliation:** money against settlement file and bank; consumed classes against attendance records plus the no-show rule.
>
> The key point is that a no-show consumes without any attendance, so matching must treat it as expected rather than as a missing record.

> [!question] 4. Spiral link: balanced entries  
> An entry posts seats −2 and +2, and USD +8000 and −7000. A commit check sums every quantity together. Another groups by unit code. What does each find?

> [!check]- Answer & Why  
> Both see a total of +1000 here and reject it, but only the grouped check reports that USD is wrong. The ungrouped check is also unsafe: USD +2 with seats −2 would total zero and pass. Group by unit code, as you grouped by currency.

> [!question] 5. Spiral link: holds  
> A customer's card request times out while 2 spots are held. Should you release them?

> [!check]- Answer & Why  
> Not on the timeout alone. The outcome is unknown, and the charge may have succeeded. Query the provider or wait for its evidence, then capture the hold on success or release it on definitive failure. If it stays unresolved, escalate it.

### Retention Anchors

**Primitives**

- A unit code says what is counted; a posting is a signed whole quantity of it.
- Grant gives, reserve freezes, consume uses, revoke takes back. Release undoes a reservation.
- Conservation: every issued unit is in exactly one bucket.

**Causal edges**

- Conditional update on one row → no overselling from that pool.
- Unique business reference → a repeated intent has no second effect.
- Zero-sum per unit code → one-sided moves are rejected.
- Outbox in the same commit → a crash cannot lose the message.
- Independent usage evidence → errors that balance can still be found.

**Refuted**

- "Double-entry is only for money": it applies to countable things that move.
- "An entitlement is a flag": a flag records neither quantity nor history.
