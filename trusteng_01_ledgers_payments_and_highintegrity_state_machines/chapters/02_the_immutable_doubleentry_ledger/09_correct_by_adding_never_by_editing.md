## Correct by Adding, Never by Editing

### Advance Organizer

**Where you are.** You can post a multi-party sale as balanced journal entries, and your database can refuse unbalanced or edited history. This unit answers the next question: **what do you do when committed history is wrong, late, or followed by something new?**

**Two refreshers.**

- *Posting a sale:* one event becomes one **journal entry** with several **posting lines** that sum to zero in each currency (debit `+`, credit `−`).
- *Database refusal:* the application may add entries through the single posting function, but has no privilege to `UPDATE` or `DELETE` them.

**The connection to "The Balance That Forgot Its History".** Overwriting a balance destroys the story of how it got there. Editing a posting line does the same thing one level down.

**Three new ideas:** the **reversing entry**, the **refund as a new event**, and **effective time versus recorded time**.

**Assumptions used throughout:** PostgreSQL, times in UTC, and amounts as integers in minor units (US cents unless stated). Permission to post corrections is assumed to be enforced already.

---

> [!question] Entry Prediction  
> A marketplace sale on **March 31** was posted with the wrong split: the seller got $80 and the platform kept $20. The correct split is $90 and $10. You sent the March report on **April 1**. You find the bug on **April 3**.
>
> 1. Which fix lets you show both *what you reported on April 1* and *what is actually correct*: edit the lines, delete and repost, or add new entries?
> 2. If you delete the entry and the payment provider then resends its original webhook, what could happen?

> [!check]- Answer & Why
>
> 1. **Add new entries.** Editing or deleting removes the rows that the April 1 report was calculated from. Adding keeps them, and each row's recording time lets you leave out rows added later.
> 2. Deleting also deletes the entry's **unique business reference**. The database no longer remembers this payment, so the redelivered webhook can post it again, possibly with the same wrong split.

---

### Concrete-to-Abstract Model

#### Concrete: the tempting edit

A buyer pays $100.00 through a **payment provider** (the outside company that moves card money). Entry 1001 records it:

| Account | Meaning | Signed cents |
| --- | --- | --- |
| Provider receivable | Money the provider owes us | `+10000` |
| Seller payable | Money we owe the seller | `−8000` ❌ |
| Platform fee revenue | What we earned | `−2000` ❌ |

The lines sum to zero, so the commit-time balance check accepted them. **A balanced entry can still be false.**

Suppose someone with owner-level database access "fixes" the two bad lines with `UPDATE`. The current numbers look right. But the April 1 report said the platform earned $20, and no query can now produce that figure. The seller, your accountant, or an auditor may already have acted on it.

#### Representational: three entries, one truth

Instead, leave 1001 alone. Add a **reversing entry**: a new entry that copies the original's lines with every sign flipped, and points back to the original. Then add the correct version.

| Account | 1001 original | 1002 reversal | 1003 replacement | Net |
| --- | --- | --- | --- | --- |
| Provider receivable | `+10000` | `−10000` | `+10000` | `+10000` |
| Seller payable | `−8000` | `+8000` | `−9000` | `−9000` |
| Platform fee revenue | `−2000` | `+2000` | `−1000` | `−1000` |
| **Sum of lines** | `0` | `0` | `0` | `0` |

The reversal cancels the mistake, and the replacement states the truth. The mistake stays visible.

#### Two clocks

Every entry now carries two times:

| Field | Question it answers | Who supplies it |
| --- | --- | --- |
| `effective_at` (**effective time**) | When did this count in the real world? | The caller, from the business event |
| `recorded_at` (**recorded time**) | When did our ledger write it down? | The database, never the caller |

Entries 1002 and 1003 are *effective* March 31, because they correct what was true then. They are *recorded* April 3, because that is when you wrote them.

A report therefore needs two cutoffs: **which period** and **as known when**. The picture below also shows entry 1004, an April 5 refund explained later.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 370" width="100%" role="img" aria-label="Entries plotted by recorded time and effective time. The April 1 report contains only entry 1001. March as known today contains entries 1001, 1002 and 1003. The April 5 refund, entry 1004, lies outside March.">  
<title>Two clocks: which entries each report sees (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="370" fill="`#ffffff`" />  
<text x="20" y="24" font-size="14" font-weight="bold" fill="`#111827`">Two clocks (svg_diagram), not to scale</text>  
<rect x="80" y="200" width="570" height="110" fill="`#eef2ff`" />  
<rect x="80" y="200" width="170" height="110" fill="`#bfdbfe`" />  
<line x1="80" y1="310" x2="650" y2="310" stroke="`#111827`" stroke-width="1.5" />  
<line x1="80" y1="310" x2="80" y2="45" stroke="`#111827`" stroke-width="1.5" />  
<line x1="250" y1="45" x2="250" y2="310" stroke="`#1d4ed8`" stroke-width="1.5" stroke-dasharray="6 4" />  
<line x1="80" y1="200" x2="650" y2="200" stroke="`#6b7280`" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="258" y="58" font-size="12" fill="`#1d4ed8`">known as of Apr 1, 09:00</text>  
<text x="645" y="194" font-size="12" text-anchor="end" fill="`#374151`">end of March</text>  
<circle cx="160" cy="255" r="7" fill="`#b91c1c`" />  
<text x="165" y="236" font-size="12" text-anchor="middle" fill="`#111827`">1001 sale (wrong)</text>  
<circle cx="380" cy="245" r="7" fill="`#6b7280`" />  
<text x="393" y="249" font-size="12" fill="`#111827`">1002 reversal</text>  
<circle cx="380" cy="275" r="7" fill="`#047857`" />  
<text x="393" y="279" font-size="12" fill="`#111827`">1003 replacement</text>  
<circle cx="520" cy="100" r="7" fill="`#7c3aed`" />  
<text x="533" y="104" font-size="12" fill="`#111827`">1004 refund</text>  
<text x="88" y="302" font-size="11" fill="`#1e3a8a`">April 1 report sees this box</text>  
<text x="645" y="302" font-size="11" text-anchor="end" fill="`#374151`">March as known today: whole lower band</text>  
<text x="160" y="328" font-size="12" text-anchor="middle" fill="`#111827`">Mar 31</text>  
<text x="380" y="328" font-size="12" text-anchor="middle" fill="`#111827`">Apr 3</text>  
<text x="520" y="328" font-size="12" text-anchor="middle" fill="`#111827`">Apr 5</text>  
<text x="72" y="259" font-size="12" text-anchor="end" fill="`#111827`">Mar 31</text>  
<text x="72" y="104" font-size="12" text-anchor="end" fill="`#111827`">Apr 5</text>  
<text x="365" y="355" font-size="13" text-anchor="middle" fill="`#111827`">recorded time: when we wrote it →</text>  
<text x="20" y="180" font-size="13" text-anchor="middle" fill="`#111827`" transform="rotate(-90 20 180)">effective time: when it counted →</text>  
</svg>

#### Abstract: the invariants

An **invariant** is a rule that must always hold.

1. Committed entries and lines never change.
2. A reversal negates the **stored** lines: same accounts, same currencies, same magnitudes, opposite signs.
3. An entry can be reversed at most once.
4. The database sets `recorded_at`; the caller cannot backdate it.

The balance of account $a$ in currency $c$, for events before time $T$, as known at time $K$, is:

$$
B(a,c,T,K)=\sum \text{amount over lines of } a \text{ in } c \text{ with } \texttt{effective\_at}<T \text{ and } \texttt{recorded\_at}\le K
$$

Old rows do not change, and new rows receive later recording times. So the same $T$ and $K$ give the same answer. One timing limit on this appears under Retention Anchors.

Which kind of addition do you need?

```mermaid
flowchart TD
    Q1{"Does an existing entry<br/>state something false?"}
    Q1 -->|Yes| R["Post a reversal<br/>effective_at copied from original"]
    R --> Q3{"Is there a true version?"}
    Q3 -->|Yes| P["Post a replacement<br/>same transaction"]
    Q3 -->|"No, e.g. a duplicate"| D["Reversal alone"]
    Q1 -->|No| Q2{"What is missing?"}
    Q2 -->|"Something new happened,<br/>such as a refund"| N["New event entry<br/>effective when the new event counted"]
    Q2 -->|"An old true event<br/>was never written"| L["Late posting<br/>effective when the old event counted"]
```

A **late posting** needs no reversal. If a March 31 charge succeeded but your system missed it (an **orphaned charge**) and you discover it on April 2, post it with `effective_at` March 31. The database records April 2.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: repair the wrong split

**Step 1: Diagnose.** Entry 1001 states a split that was never agreed. The *record* is false, so reverse and replace.

**Step 2: Make room for the two clocks and the back-pointer.** `timestamptz` is PostgreSQL's type for a point in time.

```sql
CREATE TABLE entries (
  id                bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  business_ref      text        NOT NULL UNIQUE,
  description       text        NOT NULL,
  effective_at      timestamptz NOT NULL,
  recorded_at       timestamptz NOT NULL DEFAULT now(),
  reverses_entry_id bigint      UNIQUE REFERENCES entries(id)
);
```

`UNIQUE` on `reverses_entry_id` enforces "reversed at most once". Ordinary entries leave it empty (`NULL`), and PostgreSQL by default allows many empty values in a unique column.

**Step 3: Write both entries in one transaction.** In this sketch, `post_entry` is your single posting function. It accepts no `recorded_at` argument.

```python
def correct_entry(tx, wrong_id, correct_lines, reason):
    original = load_entry(tx, wrong_id)        # header plus stored lines
    mirrored = [(line.account_id, -line.amount_minor, line.currency)
                for line in original.lines]    # negate; do not recompute

    post_entry(tx,
               business_ref=f"reversal:{wrong_id}",
               description=reason,
               effective_at=original.effective_at,
               reverses_entry_id=wrong_id,
               lines=mirrored)

    if correct_lines:                          # none for a pure duplicate
        post_entry(tx,
                   business_ref=f"correction:{wrong_id}",
                   description=reason,
                   effective_at=original.effective_at,
                   lines=correct_lines)
    # The caller commits once.
```

Why each choice matters:

- **Negate stored lines.** Suppose a 10% fee on 1005 cents was originally rounded half-up to 101. If today's code rounds half-even, recomputing gives 100 and leaves 1 cent behind.
- **Commit once.** Atomicity means readers see both new entries or neither. No report sees the sale reversed but not yet replaced.
- **Fixed references.** Running the correction twice collides on `reversal:1001`, and the second transaction rolls back completely.
- **Keep the original reference.** Entry 1001 still holds its business reference, so a redelivered sale webhook is still refused.

**Step 4: Verify both views.** A `JOIN` matches rows through their foreign keys, here connecting each line to its entry and account.

```sql
SELECT a.name, p.currency, SUM(p.amount_minor) AS balance_minor
FROM postings p
JOIN entries  e ON e.id = p.entry_id
JOIN accounts a ON a.id = p.account_id
WHERE e.effective_at <  '2026-04-01T00:00:00Z'   -- which period
  AND e.recorded_at  <= %(known_as_of)s          -- as known when
GROUP BY a.name, p.currency;
```

| Account | Known Apr 1, 09:00 | Known today |
| --- | --- | --- |
| Provider receivable | `+10000` | `+10000` |
| Seller payable | `−8000` | `−9000` |
| Platform fee revenue | `−2000` | `−1000` |

Both answers come from the same unedited rows.

#### Worked example: a refund is its own event

On April 5 the buyer receives a **$40 partial refund**. In this marketplace's policy, the platform gives back its 10% on the refunded amount.

The original sale was real, so **do not reverse it**. Post a new entry:

| Field or account | Entry 1004 |
| --- | --- |
| `business_ref` | `refund:re_55` (the provider's refund ID) |
| `effective_at` | April 5 |
| `reverses_entry_id` | empty |
| Seller payable | `+3600` |
| Platform fee revenue | `+400` |
| Provider receivable | `−4000` |

March still shows the sale, and April shows the refund. The unique reference uses the **refund's ID**, so two webhook deliveries about one refund cannot post it twice.

#### Faded practice: right amount, wrong person

> [!question] Complete the repair  
> On **June 30 at 23:50**, entry 2001 records a EUR ticket sale. The money belongs to Organizer A, but it was credited to Organizer B.
>
| Account | 2001 (stored) | Reversal | Replacement |
| --- | --- | --- | --- |
| Provider receivable | `+5000` | `−5000` | ? |
| Organizer A payable | none | none | ? |
| Organizer B payable | `−4500` | ? | none |
| Fee revenue | `−500` | ? | ? |
>
> The June report was sent July 1. You correct the entry on July 2.
>
> 1. Fill in the blanks.
> 2. Give `effective_at` and `reverses_entry_id` for the reversal.
> 3. What does each organizer's end-of-June balance show as known July 1, and as known today?

> [!check]- Answer & Why
>
| Account | Reversal | Replacement |
| --- | --- | --- |
| Provider receivable | `−5000` | `+5000` |
| Organizer A payable | none | `−4500` |
| Organizer B payable | `+4500` | none |
| Fee revenue | `+500` | `−500` |
>
> The reversal is effective **June 30 at 23:50**, with `reverses_entry_id = 2001`. Its recorded time is July 2.
>
| Organizer | Known July 1 | Known today |
| --- | --- | --- |
| A | `0` | `−4500` |
| B | `−4500` | `0` |
>
> **Why:** the replacement changes *who* is owed, while the totals stay the same. The zero-sum check could not detect this error. If B had already been paid, these entries would not retrieve the money. A's payable would show what is owed to A, and B's account would show a debit balance, meaning B owes you.

#### Misconception repair

**"Deleting a wrong entry keeps the books cleaner."** It makes them look simpler by removing evidence:

- The earlier report can no longer be rebuilt.
- The business reference is freed, so a redelivery can post the event again.
- Nobody can see why a payout or decision was based on the old figure.

If readers want a tidy view, hide reversed pairs on the screen and keep every row in the ledger.

**"A refund rolls the original sale back."** A database **rollback** discards work that has *not committed*. The sale committed, and money moved. A refund is a second movement with its own time, ID, and possibly a different amount. Even a full refund leaves both the sale and the refund in history.

**Two related traps:**

- **"A mutable `balance` column is enough."** Changing a number from 80 to 90 records no reason, no event, and no earlier belief.
- **"Floating-point amounts are fine if I reverse them."** In common binary floating point, `0.1 + 0.2 - 0.1 - 0.2` leaves about `2.8e-17`, not zero. Integer minor units cancel exactly.

---

### Exit Check (Production & Transfer)

> [!question] Lesson credits, an entitlement ledger  
> A tutoring platform tracks lesson credits under the unit code `LSN` (exponent 0). The user's wallet is a platform liability, so holding credits appears as a negative signed balance. The wallet starts empty.
>
> - **May 29:** a 10-credit order (`grant:ord_7`) is posted as **100** credits, with lines `issued +100`, `wallet −100`.
> - **June 1:** you run the end-of-May report.
> - **June 3:** you discover the grant error.
> - **June 4:** the user returns 3 unused credits.
> - **June 5:** you discover that a lesson taken on **May 30** was never posted. It used 1 credit, moving it from `wallet` to `redeemed`.
>
> **Produce:**
>
> 1. The entries you add, with lines, effective date, and recorded date.
> 2. The end-of-May wallet as known June 1 and as known June 10, plus the current wallet.
> 3. A causal explanation of why the June 1 figure survives, and what happens if the `grant:ord_7` webhook returns on June 6.
>
> Ignore the money lines for the return.

> [!check]- Answer & Why  
> **1. Entries**
>
| Entry | Lines | Effective | Recorded |
| --- | --- | --- | --- |
| Reversal of grant | `issued −100`, `wallet +100` | May 29 | June 3 |
| Replacement grant | `issued +10`, `wallet −10` | May 29 | June 3 |
| Return (new event) | `wallet +3`, `issued −3` | June 4 | June 4 |
| Lesson (late posting) | `wallet +1`, `redeemed −1` | May 30 | June 5 |
>
> **2. Wallet**
>
> - End of May, known June 1: $-100$, or **100 credits**.
> - End of May, known June 10: $-100+100-10+1=-9$, or **9 credits**.
> - Current: $-9+3=-6$, or **6 credits**. Check: $10-1-3=6$.
>
> **3. Why it works**
>
> The June 1 query includes only rows recorded by June 1. None of those rows changed, and all four additions have later recording times. The redelivered grant is refused because the original entry still holds `grant:ord_7`.
>
> **If you missed one:** ask whether the old statement was *false* (grant), whether something *new* happened (return), or whether something *old and true* was missing (lesson).

---

### Retention Anchors

**Core primitives**

- **Reversing entry:** a new, linked entry that negates the stored lines.
- **Refund:** a new business event, not an undo.
- **Effective time:** when it counts. **Recorded time:** when the ledger wrote it.

**Causal edges**

- Rows never change → earlier views remain calculable.
- Stored lines are negated → the mistake cancels exactly.
- Original references remain → redeliveries are still refused.
- Reversal and replacement commit together → no half-corrected view.

**Boundary conditions**

- **Commit delay:** PostgreSQL's `now()` is the time the transaction *started*. An entry stamped just before a cutoff may commit after your report runs, then appear in a rerun. Use a cutoff older than the longest allowed posting transaction, and save the figures you issue.
- **Closed periods:** some accounting policies forbid changing a closed month's figures. The correction is then made effective in an open period and linked to the original. Choose this rule explicitly.
- **Real money:** a ledger correction does not send or recover funds. A real payout or provider refund is a separate action with its own entry.
- **External providers:** your database transaction cannot undo their action. Two-phase commit (everyone promises first, then all commit together) requires every party to take part, and an ordinary payment API gives you no such step.
- **Append-only privileges:** they stop the application from editing history, but not a database owner. Detecting that kind of tampering needs more protection.

**Next:** adding up every line gets slower as history grows. The next unit builds a fast copy of balances that can be checked against these entries.
