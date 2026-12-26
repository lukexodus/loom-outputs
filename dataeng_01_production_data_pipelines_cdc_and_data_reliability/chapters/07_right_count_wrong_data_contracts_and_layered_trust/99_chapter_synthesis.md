## Chapter 7 Synthesis: Right Count, Wrong Data: Contracts and Layered Trust

The chapter's central idea is that **each check can see only some kinds of wrong**. Trust comes from knowing what each layer proves, what it cannot prove, and what happens when it fails.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CON["Data contract<br/>shape, meaning, quality, freshness, owner"]
    SRC["Source database<br/>values may be right or wrong"]
    BRZ["Bronze<br/>append what arrived"]
    SIL["Silver candidate<br/>decode, dedupe, order by source position"]
    AUD{"Audit<br/>expectations, invariants,<br/>baselines, reconciliation"}
    PUB["Published silver<br/>audited current state and history"]
    QUA["Quarantine<br/>identified bad rows stay visible"]
    HALT["Halt publishing<br/>capture continues"]
    OWN["Named owner"]
    GOLD["Gold<br/>consumer answers"]
    ML["Training data<br/>point-in-time join"]
    IDX["Search index<br/>replace and delete"]

    CON -->|"release gate stops some bad changes"| SRC
    SRC -->|"CDC copies faithfully, right or wrong"| BRZ
    BRZ --> SIL
    SIL --> AUD
    CON -->|"clauses become checks"| AUD
    AUD -->|"pass"| PUB
    AUD -->|"isolated bad rows"| QUA
    AUD -->|"whole batch in doubt"| HALT
    QUA -->|"good rows continue"| PUB
    QUA --> OWN
    HALT --> OWN
    OWN -->|"fix source or rule, then reprocess"| SIL
    PUB --> GOLD
    PUB -->|"history with availability time"| ML
    PUB -->|"edits and deletes"| IDX
```

### Side-by-Side Discrimination Table

**Which check answers which question?**

| Check | Use it to ask | What it can miss |
| --- | --- | --- |
| Expectation query | "Does any row break this rule?" | Wrong values that satisfy the rule |
| Business invariant | "Do related tables agree with each other?" | Errors that change both sides consistently |
| Reconciliation | "Does the copy match the source at the same position?" | Errors born in the source |
| Trailing baseline | "Is this unusual compared with similar past periods?" | Small or gradual errors; unusual is also not always wrong |
| Schema compatibility | "Can these records still be decoded?" | A new unit or meaning in the same type |

**Pairs that are easy to confuse**

| A vs B | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| Quarantine vs halt | Bad rows can be identified and isolated | The whole batch's meaning or completeness is in doubt | Publishing suspect data, or stopping everything for a few rows |
| Alert vs gate | Someone should know | Consumers must not read it yet | Data is used before anyone responds |
| Idempotent apply vs duplicate check | Preventing replays from changing results | Detecting that duplicates got through | Damage is found but not prevented |
| Latest-per-key vs history | "What is it now?" | "What was it at time T?" | Present values leak into the past |
| Event time vs availability time | Asking when something happened | Asking when your system could have known it | A model trains on facts it would not have had |
| Rebuild from bronze vs source snapshot | Kept input and rules must reproduce a layer | You need the source's present state | Expecting a snapshot to restore lost history |

### Interleaved Practice Set

> [!question] 1. The totals agree  
> `orders.total_cents` is an integer. After a release, new orders store **dollars** in it, while `order_items.unit_price_cents` still stores cents. Source and silver match on row count, summed totals and row hashes at the same marker. `total_cents > 0` passes. There are no discounts, taxes or shipping.
>
> a) Why do these checks pass?  
> b) Write a query that returns the damaged orders.  
> c) Does replaying bronze fix them?

> [!check]- Answer & Why  
> **a)** The source itself is wrong, and CDC copied it faithfully, so both sides agree. A value of `30` is also a positive integer, even if it should have been `3000`.
>
> **b)** Compare each order with its items:
>
> 
>
```sql
SELECT o.order_id, o.total_cents,
       SUM(i.qty * i.unit_price_cents) AS item_cents
FROM silver.orders o
LEFT JOIN silver.order_items i ON i.order_id = o.order_id
GROUP BY o.order_id, o.total_cents
HAVING o.total_cents IS NULL
    OR SUM(i.qty * i.unit_price_cents) IS NULL
    OR o.total_cents <> SUM(i.qty * i.unit_price_cents);
```
>
> Only one child table is joined, so there is no fan-out from a second one. The `NULL` conditions stop missing values from slipping through.
>
> **c)** No. Replay reproduces the recorded `30`. You need a source correction, or an explicit silver rule that identifies exactly which records use dollars. Then reprocess.
>
> **Limit:** if item prices had also switched to dollars, this invariant would pass. You would need a baseline or a contract-level control.

> [!question] 2. Out of order, replayed and deleted  
> Bronze holds these events for customer 7:
>
| raw_id | event | source position | operation | email |
| --- | --- | --- | --- | --- |
| 1 | A | 100 | insert | [a@x.com](mailto:a@x.com) |
| 2 | C | 120 | delete |  |
| 3 | B | 110 | update | [b@x.com](mailto:b@x.com) |
| 4 | A | 100 | insert (replay) | [a@x.com](mailto:a@x.com) |
>
> a) What are the current state and the history?  
> b) What goes wrong if you remove delete events before ranking?  
> c) A search index applied C first. What stops B from bringing the customer back?

> [!check]- Answer & Why  
> **a)** There is **no current row**, because the delete at position 120 is newest. History has `a@x.com` from 100 up to 110, and `b@x.com` from 110 up to 120. There is no open row. The replay of A is removed by event identity.
>
> **b)** B at 110 would win the ranking, so a deleted customer would reappear. Rank first, then drop keys whose winner is a delete.
>
> **c)** The index pipeline must remember that customer 7 was deleted **at position 120**, for example in a tombstone or a separate position table. It then rejects anything at position 110. If removing the entry also removes the remembered position, the guard has nothing to compare against.

> [!question] 3. Two batches, two decisions  
> **Batch X:** 1,000 changes for 1,000 different orders. Three have a negative quantity. Everything else passes.
>
> **Batch Y:** every row passes the row rules, but the median order amount is 0.50. The previous five comparable days were 48, 50, 51, 49 and 52. The alert band is the median plus or minus 5 times the median absolute deviation.
>
> What do you do with each batch, and what happens to the cursor?

> [!check]- Answer & Why  
> **Batch X: quarantine and continue.** Publish 997 rows and record 3 rejects. All 1,000 keys are accounted for. Published data, rejects and cursor commit together. Consumers may still see the older version of those 3 orders, so the rejects need an owner and follow-up. This assumes the 3 rows can be held back without breaking related records.
>
> **Batch Y: halt and investigate.** The past median is 50 and the median absolute deviation is 1, so the band is **45 to 55**. A value of 0.50 is far outside it. Do not publish or advance the publishing cursor. Keep capturing into bronze, and keep the halt in place across restarts.
>
> The baseline shows that Y is **unusual**, not proven incorrect. A real clearance sale needs a reviewed, recorded release.

> [!question] 4. The model that knew too much  
> A customer's tier was `standard`, effective and readable on March 1. A change to `at_risk` happened on March 8 but reached silver on March 12. You are building a training example with prediction time March 10.
>
> Which value belongs in the example? Would a freshness clause in the contract change your answer?

> [!check]- Answer & Why  
> Use **`standard`**. On March 10, the live system could not read the March 8 change. Joining on event time, or taking the latest value, would leak `at_risk` into the example.
>
> A freshness clause, such as "changes reach silver within one hour", would show that the four-day delay was a violation and tell someone to act. It would **not** change what was readable on March 10. The contract sets the promise, and the point-in-time join must reflect what actually happened.

### Novel Transfer Challenge

> [!question] The lab that changed units  
> Four clinics send lab results into one pipeline. After a software upgrade, **one clinic** reports glucose in mmol/L instead of mg/dL, in the same decimal column. A reading of 90 now arrives as about 5.
>
> Current checks are: not null, value between 0 and 1,000, matching row counts and matching source-to-sink hashes. All are green. The data also feeds:
>
> - a daily dashboard,
> - a model trained on past patient records,
> - an assistant that searches report text.
>
> Separately, one report was retracted at the source because it was filed under the wrong patient.
>
> Design the containment, detection, repair and prevention.

> [!check]- Answer & Why  
> **Why everything is green:** 5 is inside the allowed range, the row exists, and the copy matches the source. The meaning changed while the shape did not.
>
> **Contain.** Hold publication of the affected clinic's results. If the pipeline cannot separate clinics safely, halt the whole feed. Keep capturing to bronze. A gate does not recall data already published, so identify affected outputs and tell the people who may have relied on them.
>
> **Detect.** Compare a trailing baseline **per clinic and per test**. A median across all four clinics might barely move and hide the change. Also require a unit field or a documented unit per source, and check it.
>
> **Repair.**
>
> - Leave bronze unedited.
> - Add a silver conversion rule limited to that clinic, test and upgrade boundary (mg/dL is about mmol/L × 18).
> - Do not guess the unit from the size of the number, because a low mg/dL value can overlap with a high mmol/L value.
> - Confirm the boundary with the clinic, then reprocess silver and overwrite the dirty windows in gold.
>
> **Protect the AI consumers.**
>
> - Rebuild affected training data and check whether the model was trained or scored on bad values.
> - Apply the unit fix consistently to training and live inputs.
> - Keep point-in-time rules for real clinical amendments: a correction not readable at time T stays out of that example.
> - Remove **all** passages of the retracted report from the search index, and guard against an older event restoring them. Deleting the source row alone does not do this.
>
> **Prevent.** Write a contract clause such as: "Glucose is reported in mg/dL. The producing clinic owns this. A unit change requires advance notice and a new version." Add a producer release test with a known sample and its expected value. A schema check alone would not catch this, and a contract change gate cannot see an undeclared change inside the vendor's software.
>
> **The chapter in one line:** for each promise, ask what would prove it broken, when you will look, who will be told, and what consumers can read in the meantime.
