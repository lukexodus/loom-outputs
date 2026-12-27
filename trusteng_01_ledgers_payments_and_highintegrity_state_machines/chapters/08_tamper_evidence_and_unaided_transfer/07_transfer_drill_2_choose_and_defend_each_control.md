## Transfer Drill 2: Choose and Defend Each Control

### Advance Organizer

**Position:** Chapter 8, Unit 71 of 72. You can already find what must stay true and where it can break. This unit decides what protects each rule, what notices when protection fails, and what stays exposed.

| Prerequisite | What you bring from it |
| --- | --- |
| ch06.it08 Crash-Injection Drill | You stop a workflow at chosen points and assert that it recovers. |
| ch07.it08 Automate the Three-Way Run | A scheduled job matches your ledger, the provider report and the bank statement. |
| ch08.it04 Chain under Concurrency | Writers must extend a hash chain one at a time, or in batches, so it does not fork. |
| ch08.it06 Transfer Drill 1 | You turn a story into an invariant inventory and a failure-point inventory. |

Three new terms:

| Term | Meaning |
| --- | --- |
| **Layered preventive and detective controls** | A *control* is a mechanism that protects a rule. A *preventive* control rejects a bad write before it is recorded. A *detective* control finds a bad state after it exists. Layering means each important rule gets both. |
| **Invariant-to-control map** | A table linking each invariant to its preventive control, its detective control and its remaining exposure. |
| **Residual risk statement** | A plain sentence saying what can still go wrong, for how long, at what cost, and who handles it. |

> [!question] Entry Prediction  
> Every database transaction in a tutoring marketplace runs at SERIALIZABLE, with retries on serialization failure. Which of these can still happen?
>
> - **A.** Two concurrent bookings both spend a student's last lesson credit.
> - **B.** A payment webhook arrives twice, five minutes apart, and a handler that posts on every delivery grants credits twice.
> - **C.** The server crashes after the provider accepts a payout but before recording the result, and the payout is later sent again.
> - **D.** A booking commits, then the process dies before publishing its message.

> [!check]- Answer & Why  
> **B, C and D can still happen.**
>
> SERIALIZABLE makes committed database transactions behave as if they ran one at a time. It prevents A, provided the check and the write share one transaction.
>
> - **B:** two deliveries processed one after the other are already "one at a time". The logic is wrong, not the interleaving.
> - **C:** the provider is outside your transaction. A database rollback cannot recall money.
> - **D:** the message broker is also outside the transaction.

### Concrete-to-Abstract Model

#### The unseen workflow

A student pays USD 100.00 for a pack of 3 lessons. The payment provider confirms by webhook. Booking reserves one lesson credit, and completing the lesson consumes it. The platform keeps a 15% fee and owes the rest to the tutor, who is paid in Philippine pesos (PHP). The provider later delivers a settlement file.

The authentication boundary is fixed: users sign in through OAuth/OIDC (delegated sign-in), and webhooks must pass an HMAC signature check and a replay time window. This drill concerns what happens to value *after* a caller is accepted.

```mermaid
flowchart LR
  S["Student pays USD 100.00"] -->|"F2: webhook repeated or lost"| G["Grant 3 lesson credits"]
  G -->|"F1: two bookings race"| R["Reserve 1 credit"]
  R --> C["Lesson done: consume and split"]
  C -->|"F4: rounding drift"| P["Tutor payable"]
  C -->|"F3: message lost after commit"| N["Downstream work"]
  P --> O["Payout call to provider"]
  O -.->|"days later"| F["Settlement file and bank statement"]
```

#### Four failures, concretely

**F1: double-spend under READ COMMITTED.** The student has 1 credit.

| Step | Request X | Request Y |
| --- | --- | --- |
| 1 | reads available = 1 |  |
| 2 |  | reads available = 1 |
| 3 | books, writes available = 0, commits |  |
| 4 |  | books, writes available = 0, commits |

The result is two bookings for one credit. The stored balance reads 0, so it looks healthy.

**F2: unreliable confirmation.** The same success webhook arrives twice and the student receives 6 credits. A related case: your server creates the charge, then crashes before saving the result. The student is charged and your records show nothing (an orphaned charge).

**F3: dual write.** The lesson completion commits, then the process dies before publishing "lesson completed". The ledger is right, but the work that depends on the message never starts.

**F4: rounding drift.** USD 100.00 is 10000 cents, and $10000 = 3 \times 3333 + 1$. Releasing 3333 per lesson strands 1 cent forever.

Conversion drifts too. At 57.35 PHP per USD, converting tutor shares of 2834, 2833 and 2833 cents one by one gives $162530 + 162473 + 162473 = 487476$ centavos. Converting the 8500-cent total once gives $487475$.

#### From failures to a structure

```mermaid
flowchart TB
  I["Invariant with violation query"] --> W["Write attempted"]
  W --> P["Preventive control at write time"]
  P -->|"breaks rule"| X["Rejected, nothing recorded"]
  P -->|"passes"| L["Ledger and state tables"]
  L --> D["Detective control, run later"]
  E["Separate source: provider file, bank, anchor"] --> D
  D -->|"mismatch"| B["Break, owner, correcting entry"]
  D -->|"match"| Q["No violation visible"]
  Q --> RR["Residual risk: what both can miss"]
```

**The design invariant:** every value rule has a preventive control, a detective control and a residual risk statement. A missing cell must be written down as missing.

**The independence rule:** a detective control should not depend on the thing it is checking. If the guard trusts a `balance` column, a detector that reads only that column repeats its mistake. Recompute from postings, or compare with an outside record.

#### The accounts

Signed convention: debit positive, credit negative. Every journal entry sums to zero for each unit.

| Account | Type | Unit |
| --- | --- | --- |
| `provider_receivable` | Asset | USD |
| `student_unearned` (lessons owed to students) | Liability | USD |
| `tutor_payable` | Liability | USD |
| `fee_revenue` | Revenue | USD |
| `fx_position_usd`, `fx_position_php` | Foreign-exchange position | USD, PHP |
| `payout_in_flight` | Liability | PHP |
| `bank_php` | Asset | PHP |
| `lessons_issued`, `lessons_available`, `lessons_reserved`, `lessons_consumed` | Entitlement accounts | LESSON |

Lesson credits are not money, but the same zero-sum rule applies. A grant posts +3 to `lessons_available` and −3 to `lessons_issued`.

### Worked -> Faded Practice + Misconception Repair

#### The method: five steps per invariant

1. **State** the rule as a query that returns zero rows when it holds.
2. **List** the failure points that can break it.
3. **Prevent** each one. Prefer controls that still hold when new code forgets the rule: constraints and privileges, then one posting function with conditional writes, then locks or isolation levels.
4. **Detect** using a separate derivation or source, on a stated schedule.
5. **State the residual:** what passes both controls.

#### Worked example: I1, no student spends credits they do not have

**Step 1: violation query.** It derives from postings, not from the stored balance.

```sql
SELECT p.account_id, SUM(p.amount) AS available
FROM posting p
JOIN account a ON a.id = p.account_id
WHERE a.kind = 'lessons_available'
GROUP BY p.account_id
HAVING SUM(p.amount) < 0;
```

**Step 2: failure points.** Concurrent bookings, a retried booking request, and a new code path that skips the check.

**Step 3: preventive controls,** one for each failure point.

```sql
CREATE TABLE account (
  id          bigint  PRIMARY KEY,
  kind        text    NOT NULL,
  unit        text    NOT NULL,
  normal_side int     NOT NULL CHECK (normal_side IN (1, -1)),
  may_reverse boolean NOT NULL DEFAULT false,
  balance     bigint  NOT NULL DEFAULT 0,
  CHECK (may_reverse OR balance * normal_side >= 0)   -- backstop for forgetful code
);

CREATE TABLE journal_entry (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  business_ref text NOT NULL UNIQUE                    -- one entry per intent
);

CREATE TABLE posting (
  entry_id   bigint NOT NULL REFERENCES journal_entry(id),
  account_id bigint NOT NULL REFERENCES account(id),
  unit       text   NOT NULL,
  amount     bigint NOT NULL CHECK (amount <> 0)
);
```

The booking runs as one transaction inside the posting function:

```sql
BEGIN;

INSERT INTO journal_entry (business_ref)
VALUES ('booking:' || :booking_id || ':reserve')
RETURNING id;                       -- a retry collides here

UPDATE account SET balance = balance - 1
WHERE id = :available_id AND balance >= 1;
-- 0 rows affected: ROLLBACK and answer "no credit"

UPDATE account SET balance = balance + 1
WHERE id = :reserved_id;

INSERT INTO posting (entry_id, account_id, unit, amount)
VALUES (:entry_id, :available_id, 'LESSON', -1),
       (:entry_id, :reserved_id,  'LESSON',  1);

COMMIT;
```

Why this stops F1: request Y's `UPDATE` waits for X's row lock. After X commits, PostgreSQL rechecks `balance >= 1` against the new row and changes nothing.

**Step 4: detective control.** Run the Step 1 query on a schedule, plus a check that the stored balance still equals the postings:

```sql
SELECT a.id, a.balance, COALESCE(SUM(p.amount), 0) AS derived
FROM account a
LEFT JOIN posting p ON p.account_id = a.id
GROUP BY a.id, a.balance
HAVING a.balance <> COALESCE(SUM(p.amount), 0);
```

**Step 5: residual risk statement.**

> Someone with owner-level database access could change postings and balances consistently, and both queries would pass. The hash chain exposes changes to entries already covered by an external anchor. Entries written since the last anchor are not covered. The database administrator role is the named trust assumption.

**Defending the choice:**

| Alternative | Verdict for I1 |
| --- | --- |
| `if` check in application code | Rejected: check-then-act gap. |
| `SELECT ... FOR UPDATE`, then update | Valid. Use it when the decision needs logic between read and write. |
| Version column with compare-and-swap | Valid. Suits low contention; needs re-read and retry. |
| SERIALIZABLE | Valid with a retry wrapper. Better suited to rules spanning several rows, including rows not yet inserted. |
| Atomic conditional update | Chosen: the rule concerns one row, and one statement decides it. |

#### The map for the other invariants

| Invariant | Preventive control | Detective control | Residual risk |
| --- | --- | --- | --- |
| **I2** Each paid charge grants exactly once | Signature check; durable inbox unique on provider event ID; unique `charge:{id}:grant` reference; effect and processed mark in one transaction | Sweeper queries pending charges; compare lessons granted per student with 3 × charges in the provider report | A wrongly confirmed grant can be used before the report arrives |
| **I3** Every entry sums to zero per unit | Single posting function; commit-time balance check | Trial balance | A balanced entry to the **wrong account** passes both |
| **I4** Splits and conversions lose nothing | Integer minor units; remainder allocation; tutor share = price − fee; convert the total once with exact decimals and capture the rate | For each fully used pack, releases sum to the charged amount; match PHP paid to the bank statement | A wrong rate captured consistently conserves value and is still wrong until compared externally |
| **I5** A committed change reaches downstream work | Outbox row in the same commit; relay claims with SKIP LOCKED; consumer inbox | Alert on the age of the oldest unfinished outbox row | Delivery is delayed during relay outages; an external email or text may repeat |
| **I6** History is not altered unnoticed | Append-only privileges; corrections by reversing entry | Independent verifier recomputes the hash chain against an external anchor | Tamper-evident, not tamper-proof; a false entry written the normal way is chained faithfully |

**Why I2 needs two unique keys.** The inbox stops the same *event* twice. The business reference stops the same *charge* being granted by two different paths, such as the webhook handler and the sweeper.

**Why the I2 detector counts charges.** It does not rely on the unique reference it is meant to back up. If a code change altered the reference format, the count would still expose a double grant.

#### Making the external detector trustworthy

A settlement file is an input that can be wrong or loaded twice. Fingerprint the file, verify its control totals, parse amounts exactly, keep the raw rows unchanged, and match each item at most once. Each item moves through this lifecycle:

`unmatched → matched`, or `unmatched → break (after the aging window) → resolved`

Resolution uses an adjusting entry linked to the break, with approval before any write-off. Unidentified money waits in a suspense account.

#### Faded step: complete I7

> [!question] I7: what the platform owes a tutor is paid at most once and never disappears  
> The tutor is owed 8500 USD cents, to be paid as 487475 PHP centavos.
>
> Failure points: two payout jobs run together; the process dies between commit and provider call; the call times out; the provider rejects the payout.
>
> Write (1) the preventive sequence, (2) two detective controls and (3) the residual risk statement.

> [!check]- Answer & Why  
> **1. Preventive sequence**
>
> - In one transaction: insert unique reference `payout:{id}:reserve`; run `UPDATE account SET balance = balance + 8500 WHERE id = :tutor_payable AND balance <= -8500`; require 1 row.
> - Post USD: `tutor_payable` +8500, `fx_position_usd` −8500. Post PHP: `fx_position_php` +487475, `payout_in_flight` −487475. Update stored balances in the same transaction.
> - In that transaction, also save the payout intent, its idempotency key and an outbox row. Commit before calling.
> - The worker calls the provider with the saved key. A timeout is an **unknown** outcome, so query before deciding.
> - On confirmed success: `payout_in_flight` +487475, `bank_php` −487475. On definitive failure only: post a reversing entry at the captured rate. Each transition is a guarded state update with its own posting.
>
> **Why:** reserving first removes the money from what another job can pay. The outbox survives the crash. Releasing on a timeout could make paid money payable again.
>
> **2. Detective controls**
>
> - Alert on payouts left in flight past a threshold, with a named resolver.
> - Three-way match of ledger, provider payout report and bank statement. A second provider line for one payout intent, or a line with no intent, is a break.
>
> **3. Residual risk**
>
> "A provider may retain idempotency keys for a limited period, or contain its own duplicate bug. A second transfer is then possible and is found only at the next provider query or reconciliation. It cannot be undone from our database. Exposure is limited by a per-run payout cap (an added control); finance recovers it from the tutor or a later payout."

#### Misconception repair

**"SERIALIZABLE covers every failure."** It controls interleaving among database transactions. Match the control to the failure:

| Failure | Control that addresses it |
| --- | --- |
| Concurrent spend | Conditional update, row lock, version check or SERIALIZABLE |
| Repeated request or webhook | Unique keys and inbox |
| Crash around an external call | Persisted intent, idempotency key, query, sweeper |
| Lost message | Outbox |
| Rounding drift | Allocation rule |
| Altered history | Privileges, hash chain, anchor |
| Provider disagrees with you | Reconciliation |

**"Good reconciliation makes prevention optional."** Suppose the file arrives two days after a payout. A duplicate PHP 4,874.75 transfer is already with the tutor. Reconciliation can report it but cannot retrieve it. It also proves only that records *agree*: if your code requested the wrong amount, ledger, provider and bank may all match.

**Three related traps:**

- **"A `balance` column is enough."** An overwritten number cannot explain itself. Keep append-only postings as the record and treat the balance as a guarded, recomputable copy.
- **"Use two-phase commit with the payment provider."** It requires every participant to support prepare and commit under a coordinator. A typical payment API does not offer that to your database. Authorize and capture are separate business operations, each able to end unknown. Use persisted saga steps.
- **"Floating point is fine if we round at the end."** Binary fractions cannot represent many decimal amounts exactly, and errors can accumulate or change a rounding result. Use integer minor units and exact decimal rates.

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> A team's guard and nightly check both read `account.balance`. A support script inserts a posting but forgets to update that column. Why does the nightly check stay silent, and what one change fixes detection?

> [!check]- Answer & Why  
> The check reads the value the script failed to change, so the true record and the checked value have separated unseen. Compare `balance` with `SUM(posting.amount)`. To also *prevent* recurrence, remove the script's direct insert privilege and route writes through the single posting function.
>
> **Why:** detection needs a second derivation; prevention needs the bad write path closed.

> [!question] 2. Transfer: meal vouchers  
> A sponsor funds meal credits through a payment provider. Students redeem them at several canteens. Scanners keep accepting while offline and upload later.
>
> For the rule "a student never redeems more meals than granted", give the preventive control, the detective control and the residual risk. State any assumption.

> [!check]- Answer & Why  
> **Assumption:** each offline scanner allows one meal per student per outage, and there are $k$ offline scanners.
>
> - **Preventive, online:** unique redemption ID plus a conditional decrement of the student's credit.
> - **Preventive, offline:** only a limit is possible. The per-device cap bounds use, because devices cannot see each other's redemptions.
> - **Detective:** on upload, a redemption with no remaining credit becomes an exception. Record the served meal and the cost in an explicit over-redemption expense account, with an owner. Do not discard it. Per-device sequence numbers reveal missing uploads.
> - **Residual:** "A student with 1 credit can receive up to $k$ meals during an outage, exposing $k - 1$ meal costs. A scanner destroyed before upload may leave served meals unrecorded; if nothing later arrives from it, sequence gaps cannot reveal them."
>
> **Why:** the business chose to serve meals during outages, so prevention cannot be complete. A sound design bounds the loss, records what happened and says so plainly.

### Retention Anchors

**Core primitives**

- Preventive control: rejects the bad write.
- Detective control: finds the bad state through a separate derivation or source.
- Invariant-to-control map: rule, prevention, detection, residual.
- Residual risk statement: what, how long, how much, who acts.

**Causal edges**

- Constraint or conditional write → concurrent overspend is rejected.
- Unique intent key → a retry cannot post twice.
- State change and outbox in one commit → a crash cannot separate them.
- Unknown outcome → query before release or resend.
- Separate source → mistakes the guard cannot see become visible.

**Boundary conditions**

- No isolation level reaches into a provider or message broker.
- Reconciliation detects late and cannot reverse an external transfer.
- Matching sources can agree on the wrong amount.
- A hash chain reveals alteration against an anchor; it does not stop it or judge truth.
- Where prevention is impossible, bound the loss and write the gap down.
