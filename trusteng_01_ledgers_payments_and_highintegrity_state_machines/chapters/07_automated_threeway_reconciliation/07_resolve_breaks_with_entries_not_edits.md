## Resolve Breaks with Entries, Not Edits

### Advance Organizer

**Goal.** Clear each reconciliation **break** (a disagreement between your ledger and the provider report or bank statement) with a journal entry you can trace, or deliberately with no entry. You will also decide which resolutions are safe to run without a person.

**What you build on**

- **Correct by adding (ch02.it09):** you fix a wrong entry by posting a new one, never by changing old rows.
- **State and money together (ch05.it03):** a state change and its journal entry commit in one database transaction.
- **Reconciliation states (ch07.it06):** an item is `unmatched`, `matched`, `break` or `resolved`.

**When this applies.** An item is in `break`, and settlement lag no longer explains it.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Suspense account** | A temporary holding account for money you know moved but cannot yet explain |
| **Adjusting entry linked to its break** | A new journal entry that deals with a break and stores that break's ID |
| **Approval before write-off** | To *write off* is to accept a difference as a loss or gain and stop pursuing it; a second person must agree first |

Amounts below are integer cents. Debits are positive, credits are negative, and every entry sums to zero in each currency.

> [!question] Entry Prediction  
> Your ledger shows a deposit of 10000 cents. The bank statement shows 9700. A teammate proposes:
>
> 
>
```sql
UPDATE postings SET amount_minor = 9700 WHERE id = 8812;
```
>
> Name at least two things that go wrong.

> [!check]- Answer & Why
>
> - If you applied ch02.it08 (make the database refuse bad history), your application's database role has no `UPDATE` permission on postings, so the statement is refused. That refusal is the design working.
> - If an administrator forces it through, the entry no longer sums to zero. The other lines still assume 10000.
> - A stored (materialized) balance still includes the old amount, so it disagrees with the recomputed one.
> - No account shows where the missing 300 cents went.
> - Nobody can see what the ledger said before.
> - You have assumed the bank figure is correct without finding out why the two differ.

### Conceptual Why + Worked Example

#### Why add an entry?

A break is a **question**: why do two records disagree? Editing the ledger removes the disagreement without answering the question.

There are several possible answers. You may have missed an event, you may have booked something wrong, the other party may be wrong, or the money may still be in transit. Each calls for a different action.

You also cannot commit your database and a bank's records as one all-or-nothing transaction. Two-phase commit needs every participant to support it, which external payment APIs and bank statements generally do not. So disagreements will happen, and you need a safe way to repair them afterward.

#### The five-step procedure

1. **Read the evidence, change none of it.** Look at the raw file line, the ledger entries and, if useful, the provider's current state.
2. **Diagnose.** Decide what the evidence proves and what it leaves unknown.
3. **Choose** a resolution: wait, apply a missed event, correct your own entry, park in suspense, dispute, or propose a write-off.
4. **Post and update state together,** in one transaction, with a unique business reference and the break ID.
5. **Verify.** Recompute the affected balances and check that nothing is left parked on a resolved break.

#### Worked example A: money arrives and you do not know whose it is

The bank statement shows a 4500-cent deposit with the reference `ORDR 5I2`. No ledger entry matches. After the aging window, it becomes break 41.

**Diagnose.** Order 512 costs 4500, and the reference looks like a typo for it. That is a clue, not proof, because other orders can cost 4500 too.

**Park it.** The statement proves that cash arrived. It does not prove who paid. Record only what is proven, under reference `break:41:park`:

| Account | Amount | Why |
| --- | --- | --- |
| `bank` | +4500 | The cash really is there |
| `suspense` | −4500 | We may owe this to someone, not yet known |
| **Sum** | **0** |  |

Break 41 **stays in `break`**. Parking fixes the cash figure. It does not answer the question.

**Clear it.** Later the customer supplies a transfer receipt. Its bank transaction ID equals the one on your statement line, and it names order 512. Post under `order:512:paid`:

| Account | Amount | Why |
| --- | --- | --- |
| `suspense` | +4500 | Empties what was parked |
| `seller_payable` | −4050 | We now owe the seller their share |
| `fee_revenue` | −450 | The platform earned its fee |
| **Sum** | **0** |  |

Both entries store `break_id = 41`. Suspense for this break nets to zero, so the break can become `resolved`.

The second reference names the **fact** (order 512 was paid), not the break that discovered it. If another part of the system later tries to record the same payment under that reference, the database refuses it.

#### Worked example B: the amounts differ

A 10000-cent charge was booked expecting a 290 fee, so `provider_receivable` (what the provider owes you) rose by 9710. The bank received only 9680, which leaves 30 outstanding. This is break 52.

Do not decide by asking which number is external. Check the **contract**:

| Contract says | Who is wrong? | Action |
| --- | --- | --- |
| 2.9% + 30 = **320** | Your code forgot the fixed 30 | Post `provider_cost` +30, `provider_receivable` −30, then resolve. Fix the code. |
| 2.9% = **290** | The provider deducted too much | **Post nothing.** The 30 remaining in `provider_receivable` is your claim. Dispute it and keep the break open. |

The bank figure is identical in both rows, yet the actions are opposite. External data is evidence of what the other party **did**, not proof that they did it correctly.

#### The code for step 4

Entries gain one column:

```sql
ALTER TABLE journal_entries
  ADD COLUMN break_id bigint REFERENCES recon_items(id);
```

```python
SUSPENSE_LEFT = """
SELECT p.currency
FROM journal_entries e
JOIN postings p ON p.entry_id = e.id
JOIN accounts a ON a.id = p.account_id
WHERE e.break_id = %s AND a.name = 'suspense'
GROUP BY p.currency
HAVING SUM(p.amount_minor) <> 0
"""

def resolve_break(conn, break_id, business_ref, lines, closes):
    with conn.transaction():
        # Lock the item so two resolvers take turns.
        item = conn.execute(
            "SELECT state FROM recon_items WHERE id = %s FOR UPDATE",
            (break_id,)).fetchone()
        done = conn.execute(
            "SELECT 1 FROM journal_entries WHERE business_ref = %s",
            (business_ref,)).fetchone()
        if done:
            return "already_applied"
        if item is None or item[0] != "break":
            return "illegal"

        # The same single posting function as every other entry.
        post_entry(conn, business_ref, lines, break_id=break_id)

        if closes:
            if conn.execute(SUSPENSE_LEFT, (break_id,)).fetchall():
                raise ValueError("money still parked")  # rolls back all
            conn.execute(
                "UPDATE recon_items SET state = 'resolved' WHERE id = %s",
                (break_id,))
        return "posted"
```

The unique constraint on `business_ref` is the backstop. A webhook handler does not lock the reconciliation item, so it could insert the same reference at the same moment. One transaction then fails and rolls back completely.

If the missed event changes a payment's state, call your existing guarded transition and pass it the `break_id`. Posting the money alone would leave the payment state wrong.

#### Write-offs need a second person

Suppose 3 cents will never be recovered. The entry would be `writeoff_expense` +3, `provider_receivable` −3. First it needs approval:

```sql
CREATE TABLE writeoff_approvals (
  break_id     bigint PRIMARY KEY REFERENCES recon_items(id),
  amount_minor bigint NOT NULL CHECK (amount_minor <> 0),
  currency     text   NOT NULL,
  proposed_by  text   NOT NULL,
  approved_by  text,
  CHECK (approved_by <> proposed_by)
);
```

- The check allows an empty `approved_by` (not yet approved) but refuses self-approval.
- Both names must come from the authenticated caller, never from a field the client typed.
- The posting transaction must find an approved row with the **same break, amount and currency**. Approval for 3 cents must not authorize 300.
- Do not let the amount be edited after approval.

#### What may run automatically?

Ask four questions. All four answers must be **yes**.

1. Is everything the entry **claims** proven by stored evidence?
2. Does that evidence determine every line, with no judgment call?
3. Does it give up no value and send no money outside?
4. Is it safe to run twice, and can a later entry undo it?

Parking passes because it claims only that cash moved and is unexplained. A write-off fails question 3.

```mermaid
flowchart TD
    A["Item in break"] --> L{"Could lag still explain it?"}
    L -- "Yes" --> W["Wait, no entry"]
    L -- "No" --> E{"What does the evidence show?"}
    E -- "Missed event, confirmed" --> M["Apply the normal transition and its entry"]
    E -- "Our entry is wrong" --> C["Post a linked correction"]
    E -- "Their side is wrong" --> D["No entry, dispute, stay open"]
    E -- "Cash moved, cause unknown" --> S["Park in suspense, stay open, assign a person"]
    E -- "Difference cannot be recovered" --> O{"Second person approves?"}
    O -- "Yes" --> P["Post write-off and resolve"]
    O -- "No" --> H["Stay open for investigation"]
    E -- "No cash moved, cause unknown" --> H
```

The diagram picks the **action**. The four questions decide whether software may take it alone. For corrections, automate only a specific, tested rule such as the fee formula in example B.

### Faded Example

> [!question] Complete steps 3 to 5  
> **1. Evidence.** Your ledger has two capture entries for one charge, `ch_90`: entry 9001 and entry 9002. The provider's current state and settlement file both show one charge.
>
> **2. Diagnosis.** The provider sent two events with different IDs. Your code used the event ID as the business reference, so both were posted.
>
> Entry 9002 contains:
>
| Account | Amount |
| --- | --- |
| `provider_receivable` | +1912 |
| `provider_cost` | +88 |
| `seller_payable` | −1800 |
| `fee_revenue` | −200 |
>
> **3.** Write the correcting entry: ______
>
> **4.** Choose the business reference, and say whether the break closes: ______
>
> **5.** May this run automatically? What else must change? ______

> [!check]- Answer & Why  
> **3.** Post a reversing entry, which flips every sign and leaves 9002 untouched.
>
| Account | Amount |
| --- | --- |
| `provider_receivable` | −1912 |
| `provider_cost` | −88 |
| `seller_payable` | +1800 |
| `fee_revenue` | +200 |
>
> **4.** Use `reverse:entry:9002` and `closes=True`. The reference names the fact "9002 has been undone", so two different breaks cannot both reverse it.
>
> **5.** It may be automatic under a tested rule requiring the same charge ID, identical lines, and a provider confirmation of exactly one charge. Without such a rule, a person decides.
>
> Also fix prevention: future captures need a reference such as `charge:ch_90:capture`, so a second event ID cannot post the same charge again.
>
> If the seller has already withdrawn the money, your non-negative balance constraint may refuse the reversal. Escalate it to a person. Do not switch off the constraint.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A missed event is posted as `break:88:fix`, then its webhook arrives | The references differ, so money is posted twice | Use the event's normal business reference |
| Two unrelated suspense items of +5000 and −5000 | The total is zero and hides two problems | Track parked money per break |
| The same problem appears in many breaks | Fixing them one by one hides a bug | Find and fix the common cause |
| The provider sends a corrected file | Editing the old staged rows destroys evidence | Import it as new raw rows |
| The event happened last week | Backdating the record hides when you learned of it | Set the earlier effective time and keep today's recorded time |
| Currencies differ | A numeric match can be meaningless | Balance each currency separately; use your FX position accounts |
| A conversion is a cent off | A loose "close enough" comparison hides rounding errors | Compare integer minor units exactly, then check the declared rounding rule |
| The matcher runs again | It may treat your correction as a new unexplained item | Use `break_id` to recognize lines that belong to an existing break |
| Unknown money is never claimed | Calling it revenue may be unlawful | Keep it visible and get finance or legal direction; rules vary by place |

**Write-off policy used here:** every write-off needs individual approval. A team might instead approve a rule for tiny amounts in advance, but repeated small losses can conceal a software fault or theft, so that is a deliberate policy decision and not a coding shortcut.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: a short settlement  
> You expected 19400 cents from a provider batch. The bank received 16900, already posted against `provider_receivable`. The provider file shows a 2500 chargeback (money taken back after a customer dispute) for `pay_91`. Your system still says `pay_91` is `captured`.
>
> The original payment credited the seller 2250 and platform revenue 250. Policy says a chargeback reverses both, with no extra fee. The seller's current balance is 5000.
>
> Give the resolution, entry, business reference and automation decision. Then say what happens when the chargeback webhook finally arrives.

> [!check]- Answer & Why  
> **Resolution.** Confirm the chargeback with an authoritative state fetch. Then apply the missed event through the guarded transition `captured → charged_back`, with its posting and the break ID in one transaction.
>
| Account | Amount |
| --- | --- |
| `seller_payable` | +2250 |
| `fee_revenue` | +250 |
| `provider_receivable` | −2500 |
>
> The receivable is now 19400 − 16900 − 2500 = 0.
>
> **Reference.** `payment:pay_91:chargeback`, the same one the webhook handler uses.
>
> **Automation.** Yes, provided the provider confirms it and the transition is legal. The policy determines every line, and recording the event sends no new money. The seller's 5000 balance covers the debit.
>
> **Late webhook.** It finds the change already applied and posts nothing. The break becomes resolved once the items match.

> [!question] Transfer: money leaves twice  
> A donation platform recorded one 50000-cent payout to a charity. Its bank statement shows two outgoing transfers of 50000.
>
> A teammate says: "The bank is the truth. Automatically debit `charity_payable` for the second one."
>
> What do you check, post now and post later?

> [!check]- Answer & Why  
> **Check first** that this is not an import duplicate, using the file fingerprint, line-level natural key and control totals. Two distinct bank transaction IDs point to two statement movements.
>
> **Post now**, if the second line is real and unexplained:
>
| Account | Amount |
| --- | --- |
| `suspense` | +50000 |
| `bank` | −50000 |
>
> Parking may be automatic, but assign a person urgently. The break stays open.
>
> **Why the teammate is wrong.** The statement shows that money left. It does not show that the charity received it, that the second transfer was owed, or that you may deduct it from a later payout.
>
> **Post later**, according to evidence:
>
> - **The bank returns the money:** `bank` +50000, `suspense` −50000.
> - **The charity received it and agrees to offset it:** `charity_payable` +50000, `suspense` −50000. A person confirms the agreement and that your balance rules allow it. If the charity will return it instead, keep the item open until the cash arrives.
> - **It is confirmed unrecoverable:** `writeoff_expense` +50000, `suspense` −50000, only after a second person approves.
>
> In every case, also investigate why two transfers occurred.

### Retention Anchors

**Decision triggers**

| When you see... | Think... |
| --- | --- |
| Normal settlement lag | Wait |
| A confirmed event you missed | Apply the normal transition, under the normal reference |
| Your own wrong entry | Add a correction |
| Their wrong amount | Keep your claim and dispute it |
| Cash with no proven cause | Park it and keep the break open |
| A loss or gain you want to accept | Get a second person's approval |

**Invariants**

- Posted history is never edited.
- Every resolution entry balances per currency and links to its break.
- One economic fact gets one business reference.
- A resolved break has zero left in suspense.
- A write-off posts only with approval for that exact amount and currency.

**Error traps**

- "Make the ledger agree with the bank." First find out why they disagree.
- "External data wins." Banks, providers and files can be wrong.
- "It is in suspense, so it is fixed." It is only recorded.
- "Just update the balance column." That changes a total without recording any movement of value.
