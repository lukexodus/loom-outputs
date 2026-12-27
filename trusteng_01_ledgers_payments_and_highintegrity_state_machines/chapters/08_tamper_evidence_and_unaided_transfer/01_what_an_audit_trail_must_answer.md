## What an Audit Trail Must Answer

### Advance Organizer

Your system can already move money correctly. It records **journal entries** (one complete, balanced money event), made of **posting lines** (one account's share of that event). This unit adds the layer that explains **who caused each entry, and why**.

Two ideas you already have carry over:

- **State change and money move together:** a status change (such as *pending* → *succeeded*) and its posting commit in one database transaction, so both happen or neither does.
- **Resolve breaks with entries, not edits:** when your records disagree with a provider's, you add a linked correcting entry and leave the old rows alone.

The problem to solve: a customer disputes a balance weeks later. The numbers add up, but can you explain them?

> [!question] Entry Prediction  
> Your marketplace has an append-only journal (entries, posting lines, times) and detailed **debug logs** (text messages programs print to help developers), kept for 14 days. On day 30, a customer asks why USD 30.00 left her wallet.
>
> Which can you answer with certainty: **what** moved, **who** caused it, **why**?

> [!check]- Answer & Why  
> Only **what** moved, and when it was recorded. The journal says an amount went from one account to another. Unless someone deliberately stored it, the journal does not say whether the customer, a staff member or a program caused it, or for what reason. The logs that might have hinted are gone.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Maya's dispute

Maya says: *"I got a USD 30.00 refund. Why do I only have USD 20.00?"*

Here is every entry that touched her wallet:

| Entry | Date | Change to her wallet | Balance after |
| --- | --- | --- | --- |
| E-101 | 2 Dec | +50.00 | 50.00 |
| E-102 | 3 Dec | −30.00 | 20.00 |
| E-117 | 5 Dec | +30.00 | 50.00 |
| E-131 | 9 Dec | −30.00 | 20.00 |

The arithmetic is right. It does not tell Maya (or you) why E-131 exists.

#### Representational: add one explanation per change

An **audit record** is a permanent row that states the **actor** (who), the **action** (did what), the **time** (when) and the **reason** (why) for one change. We also store a **cause** (the specific thing that triggered it) and a **correlation ID** (a label shared by everything in one flow of work, explained below).

| Entry | Actor | Action | Reason | Cause | Correlation ID |
| --- | --- | --- | --- | --- | --- |
| E-101 | `provider:payco` | `topup.confirm` | Card charge ch_71 succeeded | Webhook evt_9A | c-a1 |
| E-102 | `user:maya` | `order.pay` | Checkout of order ORD-88 | Her request, key K-b2 | c-b2 |
| E-117 | `job:order-cancel` | `order.refund_to_wallet` | Seller cancelled ORD-88 | Message msg-340 | c-c3 |
| E-131 | `agent:lee` | `break.resolve` | Card refund re_55 was paid but not in our ledger (ticket T-9) | Break BR-12 | c-d4 |

(A **webhook** is a message a provider sends to your server. A **break** is a mismatch found when comparing your records with outside records.)

Now the answer is visible. The USD 30.00 was returned **twice**: once to her wallet (E-117) and once to her card (re_55). E-131 records the card refund. She has 30.00 on her card and 20.00 in her wallet, which totals the 50.00 she paid in.

#### Abstract: the rule

> **Every change to money, or to a money-related status, has an audit record that commits with it. The record names the actor, action, time and reason, and links to its cause.**

The audit time is the **recorded time** (when your system wrote the change). The **effective time** (when it counts for business purposes) stays on the journal entry.

The rule lets you walk backwards from any number:

```mermaid
flowchart TD
    B["Disputed balance: USD 20.00"] --> P["Posting lines on the wallet account"]
    P --> E["Journal entry E-131"]
    E --> A["Audit record: actor, action, time, reason"]
    A --> C{"What was the cause?"}
    C --> R["A request: stored key and response"]
    C --> V["An event: inbox row or settlement line"]
    C --> D["A decision: break and approval"]
    A -. "same correlation ID" .-> F["Other records in the same flow"]
```

#### Worked example: walking back E-131

| Step | What you look up | What you learn | Why this step |
| --- | --- | --- | --- |
| 1 | Posting lines for Maya's wallet | E-131 took 30.00 | A balance is a sum, so start with its parts |
| 2 | All lines of E-131 | Wallet debited 30.00, provider receivable (money the provider owes you) credited 30.00 | The other side shows where the value went |
| 3 | Audit record for E-131 | Lee resolved BR-12, with a reason | The entry says *what*, this row says *who* and *why* |
| 4 | Break BR-12 | A provider **settlement file** (its list of money actually moved) shows refund re_55 | A decision should rest on evidence you can inspect |
| 5 | Records with correlation ID c-d4 | A second staff member, `agent:ana`, approved the adjustment | Approval is its own action by its own actor |
| 6 | Ticket T-9, named in the reason | Jo, a support agent, issued the card refund in the provider's own dashboard | This explains why your system never saw the request |

Step 6 shows a limit. **Your audit trail records only what passes through your system.** Jo acted outside it, so no audit record of her click exists on your side. Reconciliation (comparing ledger, provider and bank records) is what brought it to light.

#### Faded example: you complete the record

A top-up is stuck in *pending* because its webhook never arrived. Your **recovery sweeper** (a scheduled program that chases unfinished work) asks the provider, learns that charge ch_88 succeeded, and posts the money. The pending row was created under correlation ID c-e5.

> [!question] Fill in actor, action, reason, cause and correlation ID  
> Then say what should happen if the missing webhook arrives an hour later.

> [!check]- Answer & Why
>
> - **Actor:** `job:recovery-sweeper`. It made the decision to post. The provider supplied a fact when asked, and the customer did not perform this step.
> - **Action:** `topup.confirm`, the same business action as the webhook path.
> - **Reason:** "Webhook overdue, provider query returned succeeded for ch_88." This states the rule that fired and the evidence.
> - **Cause:** a reference to the stored provider query result.
> - **Correlation ID:** c-e5, read from the pending row, because this is the same flow.
>
> The late webhook finds the status is no longer *pending*. The guarded update changes zero rows, so there is no second posting and no second `topup.confirm` record. A second record would claim a change that did not happen.

---

### First-Principles Mechanism & Misconceptions

#### Why the record must commit with the change

Suppose you write the explanation separately from the money:

| Order | Failure | Result |
| --- | --- | --- |
| Write record, then commit money | Commit fails | The record claims something that never happened |
| Commit money, then write record | Process crashes in between | Money moved with no explanation |
| Both in **one transaction** | Failure at any point before commit | Neither exists |
| Both in **one transaction** | Failure after commit | Both exist |

This is the **dual write** problem again: two separate writes cannot be relied on to succeed together. Here both rows are in one database, so one transaction solves it.

#### Worked example: making the record unavoidable

This sketch uses PostgreSQL and the Python library `psycopg`.

```sql
CREATE TABLE audit_records (
  id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  recorded_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  actor          TEXT NOT NULL CHECK (actor <> ''),
  action         TEXT NOT NULL CHECK (action <> ''),
  subject        TEXT NOT NULL,          -- what was acted on
  entry_id       BIGINT REFERENCES journal_entries(id),  -- empty if no money moved
  reason         TEXT NOT NULL CHECK (reason <> ''),
  cause          TEXT NOT NULL,
  correlation_id TEXT NOT NULL
);
-- app_role does not own the table, and gets no UPDATE or DELETE
GRANT SELECT, INSERT ON audit_records TO app_role;
```

```python
def post_entry(conn, reference, lines, *, actor, action, reason,
               cause, correlation_id):
    with conn.transaction():
        entry_id = conn.execute(
            "INSERT INTO journal_entries (reference) VALUES (%s) RETURNING id",
            (reference,)).fetchone()[0]
        for account_id, amount_minor, currency in lines:
            conn.execute(
                "INSERT INTO posting_lines "
                "(entry_id, account_id, amount_minor, currency) "
                "VALUES (%s, %s, %s, %s)",
                (entry_id, account_id, amount_minor, currency))
        conn.execute(
            "INSERT INTO audit_records (actor, action, subject, entry_id, "
            "reason, cause, correlation_id) VALUES (%s,%s,%s,%s,%s,%s,%s)",
            (actor, action, reference, entry_id, reason, cause, correlation_id))
    return entry_id
```

Why each choice matters:

1. The audit values are **required arguments**, so a caller that omits one fails immediately.
2. The insert sits in the **single posting function**, the only permitted route to the ledger.
3. If the audit insert fails, the money does not move.
4. When a status change calls this function, both belong to the same outer transaction.

Take the actor from the **authenticated-caller boundary** (the point where sign-in, for example through OAuth/OIDC, has verified identity), never from a name typed into the request body. For webhooks, name the provider only after checking its signature. When staff act on a customer's account, the staff member is the actor and the account is the subject.

To check the rule, write it as a violation query. It should return no rows:

```sql
SELECT e.id FROM journal_entries e
WHERE NOT EXISTS (SELECT 1 FROM audit_records a WHERE a.entry_id = e.id);
```

This checks that a record **exists**, not that its reason is true. It also covers only money entries. Status changes and staff decisions that move no money (requests, approvals, rejections) need records too.

#### Correlation ID: keeping one flow connected

A **correlation ID** is created once when a flow of work starts, then copied into every record that flow produces, including queued messages. The hard part is the round trip to a provider, because its webhook may know nothing about your ID. You therefore store it on your own pending row and read it back.

```mermaid
sequenceDiagram
    participant M as Maya app
    participant S as Your service
    participant D as Your database
    participant P as Payment provider
    M->>S: Top up USD 50.00
    S->>S: Create correlation ID c-a1
    S->>D: Commit pending top-up T-5 and audit record with c-a1
    S->>P: Charge, quoting your reference T-5
    P-->>S: Webhook evt_9A says T-5 succeeded
    S->>D: Look up T-5 and read back c-a1
    S->>D: Commit status, posting, inbox mark and audit record with c-a1
```

A retry of the same top-up reuses the stored flow and its c-a1. A refund three days later is a **new** flow with a new correlation ID. It connects to the original through business references such as ORD-88.

Do not confuse these identifiers:

| Identifier | Question it answers | Shared by many records? |
| --- | --- | --- |
| Idempotency key | Have I already carried out this intent? | It guards one operation |
| Provider event ID | Have I already processed this event? | It names one provider event |
| Correlation ID | What else belongs to this flow? | Yes, deliberately |

#### Audit trail versus debug log

An **audit trail** is the complete collection of audit records. It serves a different job from a debug log.

| Property | Audit trail | Debug log |
| --- | --- | --- |
| Purpose | Explain business changes | Diagnose program behaviour |
| Commits with the change | Yes | No |
| Coverage | Every required change | Whatever developers chose to print |
| Editing | Application can only add | Depends on the logging setup |
| Lifetime | As long as disputes and rules require | Often short |
| Form | Structured, linked, queryable | Often free text |

#### Misconception 1: "Our debug logs already are an audit trail"

> [!question] Predict  
> Code logs `refund succeeded user=maya amount=3000`, then commits. The commit fails. What will an investigator conclude?

> [!check]- Answer & Why  
> **Refute:** the investigator will believe a refund happened, although no money moved. Moving the log line after the commit does not fix this: a crash can then leave a refund with no line at all. Logs can also be dropped, filtered by verbosity settings, or deleted on schedule. Adding more detail changes none of these.
>
> **Repair:** insert a structured audit record in the refund's transaction. Keep the debug log for diagnosis, and include the correlation ID in it so developers can connect the two.

#### Misconception 2: "We can bolt auditing on after launch"

> [!question] Predict  
> Six months after launch you add `audit_records` and plan to **backfill** it (fill in rows for old events). What can you recover?

> [!check]- Answer & Why  
> **Refute:** you can recover what you stored: amounts, accounts, recorded times, and perhaps some causes from inbox or idempotency rows that still exist. An actor or reason that was never captured cannot be derived from a balance or an amount. Matching old log lines by timestamp is guesswork when many requests run at once.
>
> **Repair:** design the audit fields into the posting function and message formats before launch. If you are already live, start now, record the start date, and label older history as unexplained where evidence is missing. Invented reasons are worse than admitted absence.

#### Boundaries to remember

- A timestamp helps you order events roughly, but it does not prove cause. Follow stored references. In PostgreSQL, `now()` gives the transaction's **start** time, which can differ from commit order.
- `actor = "system"` and `reason = "update"` fill the columns without answering anything.
- Keep card numbers, passwords and access tokens out of audit records, which are built to last.
- Permissions stop the application from editing rows. Someone with owner-level database access could still change them. The next unit takes up how you would find out.

---

### Contrasting Cases

| Case | Actor | Reason and cause | Commits with change? | Explains who and why? |
| --- | --- | --- | --- | --- |
| **Request:** customer pays an order | `user:maya` | Checkout ORD-88, request key | Yes | Yes |
| **Event:** provider confirms a charge | `provider:payco` | Charge succeeded, inbox row | Yes | Yes |
| **Decision:** staff write off a mismatch | `agent:lee`, approval by `agent:ana` | Written explanation, break ID | Yes, the write-off entry | Yes |
| **Non-example:** `INFO refund ok` in a log | Not stated | Not stated | No | No |
| **Near miss:** an audit table row | `system` | "balance changed" | Yes | **No** |

The last row has the right storage and useless content. An audit record needs both **reliable writing** and **meaningful fields**.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Name the four core parts of an audit record. Then explain why neither "log first" nor "log after commit" is safe.

> [!check]- Answer & Why  
> Actor, action, time and reason. Logging first can leave a claim about a change that was rolled back. Writing after commit can leave a change with no record if the process crashes. One transaction makes the change and its explanation succeed or fail together.

> [!question] 2. Discrimination  
> A customer's payment request is retried twice, produces one charge, one webhook, two queued messages and one posting. Which identifier gathers the whole story, and why not the provider event ID?

> [!check]- Answer & Why  
> The correlation ID, because you copy it into every record of the flow. The provider event ID names only the provider's event, so it cannot find your original request or the later messages. The idempotency key prevents the retries from charging again, which is a different job.

> [!question] 3. Novel transfer  
> A rental platform sends a landlord USD 900.00. The tenant's rent is already in the ledger. A scheduled job starts the payout, the provider call times out, a sweeper later learns it was accepted, and the bank then returns it. A week later the landlord asks, "Why is the money back in my platform balance?"
>
> List the audit records and describe your walk back.

> [!check]- Answer & Why  
> One strong design (your names may differ):
>
| Action | Actor | Reason | Money moves? |
| --- | --- | --- | --- |
| `payout.request` | `job:payout-scheduler` | Scheduled payout due | Funds reserved |
| `payout.mark_unknown` | `job:payout-worker` | Provider call timed out | No |
| `payout.confirm` | `job:recovery-sweeper` | Provider query shows accepted | Payout posted |
| `payout.return` | `provider:payco` | Bank returned the transfer, with its return code | New entry restores the balance |
>
> All share the flow's correlation ID, since the return belongs to this payout and can be looked up by its reference. A timeout is not a failure, so the reserved funds are not released at that point.
>
> **Walk back:** balance → posting line for the restored 900.00 → its entry → `payout.return` audit record → inbox event and return code → earlier records with the same correlation ID → the original scheduled payout. You can then tell the landlord that the payout was sent and returned by the bank.

> [!question] 4. Spiral link  
> (a) *The Balance That Forgot Its History* showed why a stored balance alone is not enough. What can the journal answer that the balance cannot, and what can the audit trail add?
>
> (b) Lee notices a wrong ticket number in an audit reason. Using *Correct by Adding, Never by Editing*, what should happen?

> [!check]- Answer & Why  
> (a) A balance says **how much**. The journal says **which movements** produced it. The audit trail says **who caused them and why**. Each layer answers a question the one before it cannot.
>
> (b) Add a new audit record, with Lee as actor, that points to the old record and states the correct ticket number and why it is being corrected. Do not update the old row. It shows what was believed at the time, and the new row shows what was learned later. No journal entry is needed because no money was wrong.

---

### Retention Anchors

**Primitives**

- **Audit record:** actor, action, time, reason, linked to what changed and what caused it.
- **Correlation ID:** one label carried through one flow of work.
- **Audit trail versus debug log:** business evidence versus diagnostic notes.

**Causal edges**

- Same transaction → no change without its record, and no record of a rolled-back change.
- Required arguments in the single posting function → callers cannot silently skip the explanation.
- Correlation ID stored before the provider call → recoverable when the webhook returns.
- Balance → posting lines → entry → audit record → cause.

**Refuted misconceptions**

- "Debug logs are an audit trail." They can be missing, false after a rollback, or deleted.
- "Add auditing later." A reason never captured cannot be reliably reconstructed.
