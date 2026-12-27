## When the Compensation Fails

### Advance Organizer

**Where you are.** Chapter 6, on sagas and the transactional outbox. You can already run a multi-step workflow and undo it when a later step fails.

**What you bring** (one-line refreshers):

- **Retry discipline:** retry after growing, randomly varied delays (backoff with jitter), and escalate work that runs out of attempts.
- **Orchestrated saga:** one coordinator runs the steps, saves progress, and on definitive failure runs compensating (undo) actions in reverse order.

**The problem this unit solves.** A compensating action is not a database rollback. It is a *new action* that can time out, be refused, or keep failing. You will design what happens then, using three ideas:

| New idea | Plain meaning |
| --- | --- |
| Retriable idempotent compensation | An undo that is safe to run again, because repeating it cannot apply it twice |
| Stuck-saga state | A saved state meaning "automation cannot finish this, and a named owner now must" |
| Human intervention runbook | Written steps telling that owner what to check, what is allowed, and how to record it |

> [!question] Entry Prediction  
> A customer has paid USD 50.00, stored as `5000` cents. A later step failed, so this code runs. The refund call **times out**.
>
> 
>
```python
def compensate(saga):
    try:
        provider.refund(saga.charge_id, saga.amount_minor)
    except Exception as err:
        log.error("refund failed: %s", err)
    saga.state = "COMPENSATED"
    save(saga)
```
>
> Write down: (a) what your database claims, (b) what happened to the money, (c) who will find out.

> [!check]- Answer & Why  
> **(a)** The database claims `COMPENSATED`.  
> **(b)** Unknown. A timeout means no answer arrived. The refund may or may not have happened.  
> **(c)** Possibly nobody, until the customer complains.
>
> **Why:** the code writes the success state on *every* path, including the path with no evidence of success. The call also carries no idempotency key, so running it again could refund twice.

### Concrete-to-Abstract Model

#### Concrete case

Saga `S-881` sells a workshop pass:

1. Charge the customer's card USD 50.00. **This succeeds.**
2. Issue the pass through a partner's API. **The partner definitively answers "sold out".**
3. Compensate step 1 by refunding the card. **No answer arrives.**

```mermaid
sequenceDiagram
    participant S as Saga runner
    participant P as Card provider
    S->>P: Refund 5000 USD, key refund:S-881
    alt Request was lost
        Note over P: No refund exists
    else Reply was lost
        Note over P: Refund exists
    end
    P--xS: No answer before timeout
```

The runner sees the same thing in both branches. It cannot choose "done" or "failed". It can only **ask the provider**, or **send the same request with the same key**.

Two-phase commit (prepare, then commit) does not rescue you here: the card provider offers no "prepare" step for your database to coordinate with.

#### What the books say meanwhile

The ledger uses debit positive, credit negative. `customer_prepayment` is a liability account: money you owe the customer, either as a service or as a return.

| Account | Charge entry | Refund entry (**only once confirmed**) |
| --- | --- | --- |
| `provider_receivable` (asset) | `+5000` | `-5000` |
| `customer_prepayment` (liability) | `-5000` | `+5000` |

While the refund is unconfirmed, only the first column exists. The books show that you still owe 50.00, which is the truth as far as you know it. Never "fix" this by editing a balance or deleting the charge entry.

#### Structure: the saga's states

```mermaid
stateDiagram-v2
    [*] --> RUNNING
    RUNNING --> COMPLETED: all steps confirmed
    RUNNING --> COMPENSATING: definitive step failure
    RUNNING --> STUCK: cannot finish forward
    COMPENSATING --> COMPENSATING: temporary or unknown, retry later
    COMPENSATING --> COMPENSATED: every undo confirmed
    COMPENSATING --> STUCK: permanent refusal or attempts exhausted
    STUCK --> COMPENSATING: cause fixed, queued again
    STUCK --> COMPENSATED: evidence or runbook action
    STUCK --> COMPLETED: runbook finishes forward
    COMPLETED --> [*]
    COMPENSATED --> [*]
```

`STUCK` has **no exit to the end marker**. It is not terminal. It is a waiting state whose resolver is a person.

The `RUNNING --> STUCK` arrow matters after the point of no return: if a step must go forward and cannot, there is nothing to undo, but someone must still own it.

#### The invariant

At every moment, each saga is exactly one of these:

$$
\text{completed} \;\mid\; \text{compensated} \;\mid\; \text{scheduled to move} \;\mid\; \text{stuck with an owner}
$$

Anything else is **silently half-done**.

#### A compensation you can retry

| Rule | What it prevents |
| --- | --- |
| Same key on every attempt, such as `refund:S-881` | A second refund |
| Mark done only on evidence of success | A false `COMPENSATED` |
| Limited attempts, with backoff and jitter | Hammering a failing provider |
| When automation must stop, move to `STUCK` | Work disappearing |

"Retriable" here means **safe to retry**, not **guaranteed to succeed**. Some saga texts use the word for steps assumed to succeed eventually, so check which meaning an author intends.

### Worked → Faded Practice + Misconception Repair

#### Worked example, step 1: make the half-done state unsavable

```sql
CREATE TABLE saga (
  saga_id         text PRIMARY KEY,
  state           text NOT NULL CHECK (state IN
                  ('RUNNING','COMPENSATING','STUCK','COMPLETED','COMPENSATED')),
  charge_id       text,          -- filled only when the charge succeeded
  refund_ref      text,          -- evidence of the return payment
  amount_minor    bigint NOT NULL CHECK (amount_minor > 0),
  currency        text NOT NULL,
  attempts        integer NOT NULL DEFAULT 0,
  next_attempt_at timestamptz,
  owner           text,
  stuck_reason    text,
  CHECK (
       state IN ('COMPLETED','COMPENSATED')
    OR (state = 'STUCK' AND owner IS NOT NULL AND stuck_reason IS NOT NULL)
    OR (state IN ('RUNNING','COMPENSATING') AND next_attempt_at IS NOT NULL)
  )
);
```

**Why:** the last check turns the invariant into prevention. The database rejects an unowned stuck saga, and an unfinished saga with no next attempt.

#### Step 2: claim, record intent, then call

In this code, `db.one` returns one row or nothing, and `db.execute` returns rows-affected. A recovery sweeper calls this function for due sagas.

```python
MAX_ATTEMPTS = 5   # illustrative; choose per operation

def run_refund_attempt(saga_id):
    with db.transaction():                      # commits before any outside call
        saga = db.one("""
            UPDATE saga SET attempts = attempts + 1,
                   next_attempt_at = now() + interval '5 minutes'
             WHERE saga_id = %s AND state = 'COMPENSATING'
               AND next_attempt_at <= now()
         RETURNING charge_id, amount_minor, currency, attempts""", (saga_id,))
    if saga is None:
        return                                  # not due, or already moved

    outcome = ask_provider(saga, key=f"refund:{saga_id}")

    with db.transaction():
        if outcome.kind == "SUCCEEDED":
            confirm_refund(saga_id, outcome.ref)
        elif outcome.kind == "FAILED_PERMANENT":
            mark_stuck(saga_id, f"refund refused: {outcome.code}")
        elif saga.attempts >= MAX_ATTEMPTS:
            mark_stuck(saga_id, f"unconfirmed after limit: {outcome.kind}")
        else:
            db.execute("""UPDATE saga SET next_attempt_at = now() + %s
                           WHERE saga_id = %s AND state = 'COMPENSATING'""",
                       (backoff_with_jitter(saga.attempts), saga_id))
```

**Why each move:**

- The conditional update lets only one worker claim a due attempt.
- Setting `next_attempt_at` *before* calling means a crashed worker's saga becomes due again.
- If a slow worker and a later one overlap, the shared key still protects the money.

#### Step 3: ask before acting

`ask_provider` first looks up a refund carrying our reference (we assume the provider supports this). Only if none is found does it send the refund, using the same key. It returns one of these:

| Outcome | Meaning | Response |
| --- | --- | --- |
| `SUCCEEDED` | Evidence the refund happened | Confirm |
| `PENDING` | Accepted, not finished | Check later |
| `FAILED_TEMPORARY` | Not done; may work later | Retry later |
| `FAILED_PERMANENT` | Retrying cannot help, such as a closed or disputed payment route | Stuck now |
| `UNKNOWN` | Timeout, lost connection, unrecognised reply | Retry later, looking first |

Providers differ in how long they remember keys and what a repeated key returns after a failure. Read their documentation, keep automatic retries inside the key's lifetime, and never switch keys while an earlier attempt is unresolved.

#### Step 4: the two exits

```python
def confirm_refund(saga_id, ref, paid_from="provider_receivable"):
    row = db.one("""
        UPDATE saga SET state = 'COMPENSATED', refund_ref = %s,
               next_attempt_at = NULL
         WHERE saga_id = %s AND state IN ('COMPENSATING','STUCK')
     RETURNING amount_minor, currency""", (ref, saga_id))
    if row is None:
        seen = db.one("SELECT refund_ref FROM saga WHERE saga_id = %s", (saga_id,))
        if seen.refund_ref != ref:
            open_contradiction_case(saga_id, ref, owner="payments-oncall")
        return
    post_entry(business_ref=f"refund:{saga_id}", lines=[
        ("customer_prepayment", +row.amount_minor, row.currency),
        (paid_from,             -row.amount_minor, row.currency)])

def mark_stuck(saga_id, reason):
    changed = db.execute("""
        UPDATE saga SET state = 'STUCK', owner = 'payments-oncall',
               stuck_reason = %s, next_attempt_at = NULL
         WHERE saga_id = %s AND state = 'COMPENSATING'""", (reason, saga_id))
    if changed == 1:
        add_to_outbox("saga.stuck", saga_id, reason)
```

**Why:**

- The state change and ledger posting commit together.
- The unique `business_ref` allows one refund entry per saga, whichever route paid it.
- The alert goes through the **outbox**, so you cannot save `STUCK` and then lose the notification.
- `payments-oncall` must resolve to a specific person at any moment (whoever is on duty). "The team" is not an owner.

#### Step 5: the runbook

**Runbook: refund stuck after a failed booking.** Owner: `payments-oncall`. Acknowledge within one hour (an illustrative target).

1. **Gather:** the saga row and its history, its ledger entries, and the provider's current view of the charge, refunds and any dispute.
2. **Decide from evidence:**

| What you find | Allowed action |
| --- | --- |
| Refund succeeded | Call `confirm_refund` with its reference; send no money |
| Refund pending | Wait; record when you will check again |
| Charge disputed | Do not refund; follow the chargeback path |
| Provider confirms no refund exists and none can follow | With a second approver, record the intent, pay by bank transfer, then call `confirm_refund` with `paid_from="cash_at_bank"` |
| Still unclear | Move no money; escalate to the provider |

3. **Never:** edit saga or journal rows by hand, or close the case while the saga is still `STUCK`.
4. **Done when:** the saga has left `STUCK` through a legal transition and the queries below return no rows for it.

#### Step 6: detect what constraints cannot

```sql
-- Automation has quietly stopped: work is long overdue
SELECT saga_id, state FROM saga
 WHERE state IN ('RUNNING','COMPENSATING')
   AND next_attempt_at < now() - interval '15 minutes';

-- Marked compensated after a charge, but no refund entry exists
SELECT s.saga_id FROM saga s
 WHERE s.state = 'COMPENSATED' AND s.charge_id IS NOT NULL
   AND NOT EXISTS (SELECT 1 FROM journal_entry e      -- no matching row
                    WHERE e.business_ref = 'refund:' || s.saga_id);
```

Both should return nothing. Also show `STUCK` sagas, oldest first, where their owners will see them.

#### Faded practice 1: a different compensation

> [!question] Fill blanks A to D  
> Saga `S-902` reserved software licences from a vendor. A later approval was definitively rejected, so the reservation must be released.
>
> 
>
```python
key = ____A____
outcome = ask_vendor(reservation_id, key)
with db.transaction():
    if outcome.kind == "SUCCEEDED":
        confirm_release(saga_id, outcome.ref)
    elif ____B____:
        mark_stuck(saga_id, reason, owner=____C____)
    else:
        ____D____
```

> [!check]- Answer & Why  
> **A:** `f"release:{saga_id}"`. It names the business intent, so every attempt shares it. A random key per attempt would make each retry look like a new request.
>
> **B:** `outcome.kind == "FAILED_PERMANENT" or attempts >= MAX_ATTEMPTS`. One means retrying cannot help; the other means automation has used its allowance.
>
> **C:** a specific duty role such as `"licensing-oncall"`. An empty or "system" owner leaves nobody responsible.
>
> **D:** set `next_attempt_at` using backoff with jitter, guarded by `state = 'COMPENSATING'`. Without a next time the saga is orphaned; without the guard a delayed worker could overwrite a newer state.

#### Faded practice 2: late evidence

A verified provider message can arrive long after your workers gave up. As with other late events, every state needs an answer.

> [!question] Fill the six cells
>
| Saga state | "Refund succeeded" arrives | "Refund failed" arrives |
| --- | --- | --- |
| `STUCK` | ? | ? |
| `COMPENSATED` by that same provider refund | ? | ? |
| `COMPENSATED` by bank transfer | ? | ? |

> [!check]- Answer & Why
>
| Saga state | "Refund succeeded" | "Refund failed" |
| --- | --- | --- |
| `STUCK` | Confirm: move to `COMPENSATED` and post | Stay `STUCK`; add to history |
| `COMPENSATED` by that refund | Already applied; do nothing | **Contradiction:** open an owned case |
| `COMPENSATED` by bank transfer | **Contradiction:** customer may be paid twice; open an owned case | Consistent with the runbook finding; record it |
>
> **Why:** evidence can resolve a stuck saga without a human doing anything further. Evidence that disagrees with a final state must never be ignored as a "duplicate". The ledger's unique reference stops a second *entry*, but it cannot stop a second *real payment* outside your database.

#### Misconception repair

**"Compensating actions always succeed."** They do not. An undo depends on the world still allowing it:

- A refund can be refused, disputed, or left unanswered.
- A provider can be unavailable for longer than your retry limit.
- A credit you want to take back may already have been spent.

Designing only the successful undo leaves the failure with no state.

**"After retries run out, log it and drop it."** A log line records that something happened. It has no owner, allowed transitions, or database constraint, and it can be deleted as logs age. Running out of retries ends the **automation**, not the **obligation**. The customer is still owed 50.00.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A colleague's worker catches the fifth refund failure, logs it, and deletes the retry job. Explain the chain from that choice to a harmed customer. Then name two parts of this unit's design that would block or expose it.

> [!check]- Answer & Why  
> Deleting the job removes the only thing that would act again. The saga stays `COMPENSATING`, no person is assigned, and the customer stays unrefunded while the liability remains on the books.
>
> **Exposure:** the overdue-work query finds it, because `next_attempt_at` slips into the past. **Prevention in the code path:** exhaustion calls `mark_stuck`, which saves an owner and reason and writes the alert in the same commit. The table constraint also rejects clearing `next_attempt_at` while the saga is still `COMPENSATING`.
>
> The constraint alone cannot stop someone deleting an external job, so you need the query as well.

> [!question] Transfer to an entitlement  
> Saga `S-950` grants 500 bonus points, then charges a card. The charge is definitively declined. By then the customer has spent 300 points. The compensation tries to remove 500, and the non-negative balance constraint rejects it.
>
> Design the outcome: state, retry behaviour, records, owner, first runbook actions, and one change that prevents this case.

> [!check]- Answer & Why  
> **State and retries:** move to `STUCK` immediately. The balance is 200, so repeating the same removal of 500 is not a sound recovery plan. The customer could receive more points, but waiting for that is a business decision, not a retry policy.
>
> **Records:** leave the grant and spend entries untouched. Post no reversal that did not happen. Save the reason, such as "revoke 500 refused: 200 available", and write the alert through the outbox.
>
> **Owner:** a specific duty role, such as `rewards-oncall`.
>
> **Runbook:** verify the declined charge, the grant, the spending and the current balance. Then apply an approved policy: for example, recover 200 and either record the remaining 300 as owed or write it off. Each choice is a new balanced entry through the posting function, with its own unique reference and a guarded saga transition. Do not edit the balance or relax the constraint.
>
> **Prevention:** grant points only after the charge is confirmed, or keep them unspendable until then.
>
> **Why this transfers:** a compensation can fail permanently even when it runs entirely inside your own database, with no network involved.

### Retention Anchors

**Core primitives**

- **Retriable idempotent compensation:** one key per intent, success only on evidence, limited backoff with jitter.
- **Stuck-saga state:** saved, non-terminal, with owner and reason.
- **Human intervention runbook:** gather evidence, decide, act through guarded paths, verify.

**Causal edges**

- No answer → outcome unknown → look, or repeat with the same key.
- Permanent refusal or exhausted attempts → `STUCK` + owner + outbox alert, in one commit.
- Confirmed return → state change + ledger entry, in one commit.
- Evidence that disagrees with a final state → owned contradiction case.

**Boundary conditions**

- A ledger constraint cannot prevent a duplicate payment made outside the database.
- A provider's idempotency key protection may expire.
- `PENDING` is not success.
- A stuck saga is visible, **not resolved**. Someone still has to finish it.

**One sentence to keep:** every saga is completed, compensated, scheduled to move, or stuck with a named owner.
