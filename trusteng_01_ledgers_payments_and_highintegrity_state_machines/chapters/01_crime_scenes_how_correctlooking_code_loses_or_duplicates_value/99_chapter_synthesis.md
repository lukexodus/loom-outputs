## Chapter 1 Synthesis: Crime Scenes: How Correct-Looking Code Loses or Duplicates Value

Each crime in this chapter comes from a gap: between a **check and an action**, between **two deliveries**, between **two commits**, or between **exact arithmetic and whole centavos**.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["One order, many parties<br/>Records make claims, providers move money"]
    A --> B["Two channels<br/>Request/response and webhook"]
    A --> C["Shared balances and limits"]
    A --> D["One total, many shares"]
    A --> E["Separate systems commit separately"]

    B --> F["No answer<br/>Outcome unknown"]
    B --> G["Repeated or late delivery"]
    F -->|"careless retry or assumed failure"| H["Double charge or orphaned charge"]
    G -->|"unguarded effect"| I["Value credited twice"]
    C -->|"overlap in a check-then-act gap"| J["Double-spend or lost update"]
    D -->|"each share rounded on its own"| K["Penny drift"]
    E -->|"crash between charge and COMMIT"| H
    E -->|"crash between COMMIT and publish"| L["Missing announcement"]
    E -->|"publish before COMMIT"| M["False or premature announcement"]

    H --> N["Value-integrity invariant broken"]
    I --> N
    J --> N
    K --> N
    L --> N
    M --> N
    N --> O["Invariant check returns the broken cases<br/>Detects damage, does not prevent it"]
```

### Side-by-Side Discrimination Table

**Ideas that are easy to mix up**

| Pair | First | Second | How to tell them apart |
| --- | --- | --- | --- |
| Lost update vs double-spend | A write overwrites another write | The same money authorises two spends | Ask whether a *record* vanished or a *permission* was used twice. One bug can do both. |
| Repeated delivery vs overlapping delivery | The second arrives after the first finished | The second runs while the first is still running | A separate "already done?" read can stop the first kind, but not the second. |
| Failed vs unknown | You have evidence it did not happen | You got no answer | On unknown, look up the status before deciding. |
| `200` vs paid | The message was handled at the HTTP level | The payment succeeded | Read the payment status in the payload. |
| Orphaned charge vs missing announcement | Money moved, but your database has no record | Your database has the record, but another service never heard | Find which side is missing the fact. |
| False vs premature announcement | The change never commits | The change commits later, but the reader came too early | Ask whether the data ever becomes true. |
| Rollback vs refund | Undoes uncommitted database changes | Asks the provider to move money back | Rollback cannot reach the provider. |
| Balanced vs correct | The two sides agree with each other | The records match what really happened | A sale recorded twice can balance perfectly. |

**Defences and their limits**

| Defence | Use it against | It does **not** cover |
| --- | --- | --- |
| Relative update (`balance = balance - x`) | Overwritten updates | Overspending, repeats |
| Condition inside `UPDATE` (`AND balance >= x`) | A check-then-act gap on one row | Rules spanning several rows, repeats you can still afford |
| `CHECK` constraint | A row crossing its limit | Duplicates that stay within the limit |
| Conditional status update, with the credit in the same transaction | Repeated or overlapping deliveries | Announcements, provider-side effects |
| Floor, then assign the leftover | Penny drift | Duplicate splits |
| Reference saved first, then status lookup | Unknown outcomes, untraceable charges | Repeating the charge without checking |
| Invariant check | Finding damage | Preventing it |

### Interleaved Practice Set

> [!question] Problem 1: The order that paid twice  
> An order totals `10005` centavos and starts as `PENDING`. The handler below runs in one transaction at READ COMMITTED. The credits are relative updates. The provider delivers the "paid" webhook twice, and the two runs overlap.
>
> 
>
```text
BEGIN
  status = SELECT status FROM orders WHERE id = 42
  if status != 'PAID':
      UPDATE orders SET status = 'PAID' WHERE id = 42
      credit platform round_half_up(total * 10%)
      credit seller   round_half_up(total * 90%)
COMMIT
```
>
> How much is credited in total? Name every defect and fix it.

> [!check]- Answer & Why  
> **Total credited: `20012` centavos for a `10005` order.**
>
> **Defect 1: check-then-act.** Both runs can read `PENDING` before either commits. B's `UPDATE` waits for A, but it has no status condition, so it still succeeds and B credits again.
>
> **Defect 2: penny drift.** The shares are `1001 + 9005 = 10006`, so each run creates one extra centavo. Half-even does not repair this: it gives `1000 + 9004 = 10004`.
>
> **Fix**
>
> 1. Start with `UPDATE orders SET status = 'PAID' WHERE id = 42 AND status = 'PENDING'`.
> 2. Credit only if that changed one row, in the same transaction.
> 3. Compute `platform = floor(10005 × 10 / 100) = 1000`, then `seller = 10005 - 1000 = 9005`. The written rule here is that the seller gets the leftover.
> 4. Check `sum(parts) === total` before saving.

> [!question] Problem 2: "Please try again"  
> Your server saves order 77 as `PENDING` with its reference, then asks the provider to charge the buyer. The request times out. The code marks the order `FAILED` and tells the buyer to try again. A minute later, a "paid" webhook arrives for that first reference. The handler runs `... SET status = 'PAID' WHERE id = 77 AND status = 'PENDING'`, changes no rows, and replies `200`.
>
> What does each system believe, and what should change?

> [!check]- Answer & Why  
> **The provider** believes the buyer paid and that you received the news. **Your database** says the order failed. **The buyer** was charged and may now pay a second time.
>
> - A timeout means **unknown**, not failed. Keep the order pending or mark it unknown, then use a status lookup with the saved reference.
> - Do not start a new charge until the first one is resolved.
> - "No rows changed" does not always mean "harmless duplicate". Read the current status. `PAID` is a repeat, but `FAILED` plus a paid notice is a contradiction that must be recorded and investigated.
> - Replying `200` is reasonable only after that contradiction has been durably saved.
>
> The status guard stopped a double credit, but it also silently discarded real news.

> [!question] Problem 3: The report that is always clean  
> This nightly check has returned no rows for three months. Can you conclude that payments are correct?
>
> 
>
```sql
SELECT o.id
FROM orders o
JOIN provider_charges p ON p.order_ref = o.id
WHERE o.status = 'PAID'
  AND p.status = 'succeeded'
  AND o.amount <> p.amount;
```

> [!check]- Answer & Why  
> **No.** It compares only charges that already match a `PAID` order. It misses:
>
> - a successful charge with no order, or with an order still `PENDING` or `FAILED`
> - two successful charges for one order, each with the correct amount
> - a `PAID` order with no successful charge
> - a matching number in the wrong currency
>
> Start from the money that must be accounted for:
>
> 
>
```sql
SELECT p.charge_id
FROM provider_charges p
LEFT JOIN orders o
       ON o.id = p.order_ref AND o.status = 'PAID'
WHERE p.status = 'succeeded'
  AND (o.id IS NULL
       OR o.amount <> p.amount
       OR o.currency <> p.currency);
```
>
> Then add a duplicate check (`GROUP BY order_ref HAVING COUNT(*) > 1` on successful charges) and the reverse check from `PAID` orders to charges. Plant each failure to confirm it is caught, and confirm the provider data was actually loaded.

> [!question] Problem 4: The rider's withdrawal
>
> 
>
```text
BEGIN
  UPDATE wallets SET balance = balance - 8000
   WHERE rider_id = 7 AND balance >= 8000
  if one row changed:
      INSERT the withdrawal record
      queue.publish("send payout", 8000)
COMMIT
```
>
> The starting balance is `10000`. Which crime from this chapter is prevented, and which remains? Does moving `publish` after `COMMIT` solve it?

> [!check]- Answer & Why  
> **Prevented: the double-spend from two overlapping withdrawals.** The second `UPDATE` waits, rechecks the condition against `2000`, and changes no rows. (This is at READ COMMITTED.)
>
> **Remaining: a dual write.** A worker may act on the message before `COMMIT`. If the commit then fails, the payout can be sent with no deduction.
>
> **Moving `publish` after `COMMIT` is not a complete fix.** A crash between the two leaves the money deducted and the payout never requested. You trade a false or premature announcement for a missing one.
>
> A useful check: every committed withdrawal has exactly one payout request received, and every payout request has a committed withdrawal. A safe resend also requires the receiver to avoid paying twice.

### Novel Transfer Challenge

> [!question] The electric scooter charging station  
> Drivers hold a prepaid balance that pays for charging and for station vending machines. When charging ends, the station sends "session S ended, cost `33335` centavos". It resends until it receives `200`. Your handler does this:
>
> 1. Read the balance and check that it covers the cost.
> 2. Write `balance = <value computed from step 1>`.
> 3. Save the station owner's share (70%) and your share (30%), each rounded half-up.
> 4. `COMMIT`.
> 5. Publish "unlock the cable".
> 6. Reply `200`.
>
> Find the ways value or service can be lost or duplicated. Then redesign the handler. Be careful: one obvious fix creates a new problem.

> [!check]- Answer & Why  
> **The crimes**
>
| Where | What goes wrong |
| --- | --- |
| Steps 1–2 | A vending purchase overlaps. An update can be lost and the same balance spent twice. |
| Step 3 | `23335 + 10001 = 33336`, one centavo more than the cost. |
| Steps 4–5 | A crash leaves the driver charged and the cable locked. |
| Steps 4–6 | A crash or lost reply causes redelivery, and the driver is charged again. |
>
> **The redesign**
>
> 1. In one transaction, move session S from `CHARGING` to `ENDED` with a conditional update. Apply money effects only if one row changed.
> 2. Deduct with `balance = balance - 33335 ... AND balance >= 33335`. The vending code must also update safely.
> 3. Compute `owner = floor(33335 × 70 / 100) = 23334` and give your company the leftover: `10001`. Write that rule down.
> 4. If the balance is too low, the electricity has **already been used**. Save an unpaid amount instead of discarding the event, and do not record it as paid.
> 5. Commit, then publish the unlock, then reply `200`.
>
> **The trap:** a guard that replies `200` as soon as it sees `ENDED` stops the double charge, but after a crash it also means the unlock is **never sent**. A repeat must not charge again, yet must still make sure the unlock happened. One option is to resend the unlock for an ended session, provided unlocking session S twice is harmless and cannot unlock a later driver's session.
>
> A crash can still happen with no further delivery to rescue you, for example if the station stops resending. So also check that **every ended session has a confirmed unlock**, and follow up on those that do not.
>
> **Other checks:** shares equal the cost for each session, each session is charged at most once, every station session has a local record, and each balance matches its underlying transactions.
