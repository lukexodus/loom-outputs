## Waiting States, Late Events and Contradictions

### Advance Organizer

**Where you are.** You can write a transition table, guard each state update, and post money in the same transaction as the state change. This unit covers what happens when reality does not follow your arrows.

**Refreshers.**

- **Recovery sweeper:** a scheduled job that finds rows stuck without an answer and asks the provider what happened.
- **State change and money move together:** the new state and its journal entry commit in one transaction, or neither does.

**The problem.** A transition table lists what *should* happen. A payment provider can answer late, answer twice, answer out of order, never answer, or say something that clashes with your records. Each of these needs a decision made in advance.

**Four terms used below.**

| Term | Plain meaning |
| --- | --- |
| **In-flight state** | A state where you are still waiting for something to happen |
| **Resolver** | The specific job or person responsible for ending that wait |
| **Contradiction** | A report that cannot be true if your record is also true |
| **Escalate** | Save the problem and put it in front of a person |

> [!question] Entry Prediction  
> Your database says a top-up is `failed`. A correctly signed webhook now says the same top-up `succeeded`. `failed` is a terminal state. What should your handler do?
>
> A. Ignore it, because terminal states never change.  
> B. Change the state to `succeeded` and credit the wallet.  
> C. Something else (say what).

> [!check]- Answer & Why  
> **C. Keep the event, change no state or money automatically, and open a case for a person.**
>
> A throws away evidence that a customer may have been charged. B trusts the newer message without knowing why the two disagree. "Terminal" means the machine makes no further automatic move. It does not mean later information is worthless.

### Concrete-to-Abstract Model

#### A grounded failure

Maya tops up her wallet by $50.00 (stored as `5000`, `USD`) through a provider we will call PayCo.

| Time | What happens | Your database | At PayCo |
| --- | --- | --- | --- |
| 14:00:00 | You save the intent and call PayCo | top-up #1 `submitting` | Charge #1 starts |
| 14:00:10 | No reply. Your code writes "failed" | #1 `failed` | Charge #1 still processing |
| 14:00:30 | Maya taps "Try again", creating a new intent and key | #2 `succeeded`, wallet +$50 | Charge #2 succeeds |
| 14:04:00 | Webhook: charge #1 succeeded. Handler sees `failed` and drops it | unchanged | **Maya has paid $100** |

Maya paid $100 and received $50 of wallet credit. No error was raised and no constraint was broken. Every journal entry still sums to zero, because the missing money never got an entry.

Two decisions caused this:

1. At 14:00:10, **"I don't know" was recorded as "no"**. A timeout is the third outcome, *unknown*.
2. At 14:04:00, **the only message that could expose the mistake was discarded**.

#### The structure: waiting is a real state

```mermaid
stateDiagram-v2
    [*] --> submitting : intent saved
    submitting --> submitting : no answer, ask later
    submitting --> pending : accepted
    submitting --> succeeded : succeeded, post money
    submitting --> failed : definite decline
    pending --> pending : no answer, ask later
    pending --> succeeded : succeeded, post money
    pending --> failed : definite decline
    succeeded --> [*]
    failed --> [*]
```

`submitting` means "the request may or may not have reached PayCo". `pending` means "PayCo has it but has not finished". Both are honest records of not knowing yet.

Notice that `submitting` can go straight to `succeeded`. A webhook can overtake the reply to your own API call.

#### Concept 1: every in-flight state names its resolver

A webhook is a hoped-for shortcut. It might never arrive, so it cannot be the thing you depend on. Each waiting state needs something **that you run**, on a clock, with a way to give up.

| In-flight state | Fast path | Named resolver | First check | If resolver exhausts its retries |
| --- | --- | --- | --- | --- |
| `submitting` | API reply | Recovery sweeper asks PayCo using your key | after 2 min | Case for payments operations |
| `pending` | Webhook | Recovery sweeper fetches the charge | after 30 min | Case for payments operations |

The times are illustrative. Choose them from how long your provider normally takes.

The database can enforce part of this rule:

```sql
-- A row that is still waiting must have a time when someone will look again.
CHECK (state IN ('succeeded', 'failed') OR next_check_at IS NOT NULL)
```

If the sweeper gets "PayCo has no record of that key", the top-up is **still not failed**. The request may be delayed. Check again later. If you resend, use the *same* key and only within the provider's promised idempotency rules.

#### Concept 2: a complete state-by-event table

Your transition table lists only the legal arrows. A **complete** table also fills every blank. Each pair of current state and incoming event gets exactly one **verdict**:

| Verdict | Meaning | What gets written |
| --- | --- | --- |
| **Apply** | New, legal information | New state (and money, if due), event marked processed |
| **Ignore** | Already reflected, or older news that fits | Event marked processed *with the reason*. Nothing deleted |
| **Defer** | Cannot act on it yet | Retry time and attempt count. **Always capped** |
| **Escalate** | Clashes with records, or not understood | Review case, event marked processed |

```mermaid
flowchart TD
    E["Event or non-answer"] --> Q1{"Understood, and compatible<br/>with what is recorded?"}
    Q1 -- No --> X["ESCALATE"]
    Q1 -- Yes --> Q2{"Already reflected,<br/>or out of date?"}
    Q2 -- Yes --> I["IGNORE with a reason"]
    Q2 -- No --> Q3{"Enough information<br/>to act now?"}
    Q3 -- Yes --> A["APPLY"]
    Q3 -- No --> D["DEFER"]
    D -- "retry limit reached" --> X
```

**The invariant:** every event ends as applied, ignored with a reason, or escalated. Deferred is only temporary. Every waiting row has either a scheduled check or an open case.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: fill the table for Maya's top-up

| State ↓ / Event → | `accepted` | `succeeded` | `failed` (definite) | no answer | unrecognized type |
| --- | --- | --- | --- | --- | --- |
| `submitting` | Apply → `pending` | Apply → `succeeded` | Apply → `failed` | Defer | Escalate |
| `pending` | Ignore | Apply → `succeeded` | Apply → `failed` | Defer | Escalate |
| `succeeded` | Ignore | Ignore | **Escalate** | Ignore | Escalate |
| `failed` | Ignore | **Escalate** | Ignore | Ignore | Escalate |
| no matching row | Defer | Defer | Defer | **Escalate** | Escalate |

**Why these cells:**

- **(`submitting`, no answer) → Defer.** Silence carries no information about the charge, so the state must not claim any.
- **(`succeeded`, `accepted`) → Ignore.** "PayCo accepted it" is older news and fits with "it later succeeded".
- **(`succeeded`, `failed`) → Escalate.** One charge cannot have both final results. Something is wrong, and you do not yet know what.
- **(no row, `succeeded`) → Defer.** The event may carry only PayCo's charge ID, which you have not recorded yet. After the cap, escalate.
- **(no row, no answer) → Escalate.** This should be impossible, since you save the intent before calling. An "impossible" cell that happens means an assumption is false.

**One check comes before the table.** If the amount, currency or charge ID disagrees with your row, escalate. A second `succeeded` with a *different* charge ID is not a harmless repeat. It may be a second charge.

#### The same table as code

Start with the verdicts as data, so gaps are visible.

```python
TO_PENDING   = ("apply", "pending")
TO_SUCCEEDED = ("apply", "succeeded")
TO_FAILED    = ("apply", "failed")
IGNORE, DEFER, ESCALATE = ("ignore", None), ("defer", None), ("escalate", None)

def row_of(a, s, f):
    return {"accepted": a, "succeeded": s, "failed": f}

TABLE = {
    "submitting": row_of(TO_PENDING, TO_SUCCEEDED, TO_FAILED),
    "pending":    row_of(IGNORE,     TO_SUCCEEDED, TO_FAILED),
    "succeeded":  row_of(IGNORE,     IGNORE,       ESCALATE),
    "failed":     row_of(IGNORE,     ESCALATE,     IGNORE),
    "no_row":     row_of(DEFER,      DEFER,        DEFER),
}
```

"No answer" is absent on purpose. It never enters this function, because the caller leaves the row alone and lets the sweeper return.

```python
def handle(tx, event):          # tx = one open database transaction
    row = tx.one("SELECT * FROM topups WHERE id = %s FOR UPDATE",
                 [event.topup_id])          # None if nothing matches
    state = row.state if row else "no_row"

    if row and disagrees(row, event):       # amount, currency, charge ID
        verdict, target = ESCALATE
    else:
        verdict, target = TABLE[state].get(event.type, ESCALATE)

    if verdict == "defer":
        if event.attempts < MAX_ATTEMPTS:
            schedule_retry(tx, event)       # backoff + jitter, count + 1
            return                          # stays unprocessed for now
        verdict = "escalate"                # waiting has a limit

    if verdict == "apply":
        move(tx, row, target, event)        # guarded update + any posting
    elif verdict == "escalate":
        open_case(tx, event, state)

    mark_processed(tx, event.id, verdict)
```

For an applied `succeeded`, `move` posts `+5000 USD` (debit) to the provider receivable and `-5000 USD` (credit) to Maya's wallet liability, keyed to that transition.

The sweeper passes the provider's answers through the **same table**, so there is one decision point. A short test should loop over every state and known event type and fail if a cell is missing. The `ESCALATE` default is a safety net, not a substitute for deciding.

#### Concept 3: contradiction escalation

When records and reports clash:

1. **Keep** the event in the durable inbox.
2. **Do not overwrite** the terminal state or post money automatically.
3. **Open the case in the same transaction** that marks the event processed, so a crash cannot lose it.
4. **Gather evidence** after the commit by fetching the provider's authoritative state. Do not hold a row lock during a network call.
5. **A person resolves it** by adding records, such as a new journal entry or a refund at PayCo. History is never edited.

A case needs an owner and an age alarm. A queue nobody reads is a slower way of dropping events.

This query looks for forgotten waits. It should return no rows:

```sql
SELECT t.id FROM topups t
WHERE t.state IN ('submitting', 'pending')
  AND t.created_at < now() - interval '24 hours'
  AND NOT EXISTS (          -- nobody has been asked to look
      SELECT 1 FROM review_cases c
      WHERE c.topup_id = t.id AND c.closed_at IS NULL);
```

#### Faded practice: authorize, then capture

Now a hotel deposit. States: `authorizing` → `authorized` → `capturing` → `captured`, plus `declined`. Your system requests capture only **after** it has recorded `authorized`.

> [!question] Fill in the blanks  
> **Part 1.** Choose a verdict for each.
>
| # | State | Event | Verdict |
| --- | --- | --- | --- |
| a | `capturing` | `authorized` arrives again | ___ |
| b | `capturing` | capture request times out | ___ |
| c | `declined` | `captured` | ___ |
| d | `authorizing` | `captured` | ___ |
>
> **Part 2.** `authorized` is a waiting state, but the provider owes you nothing yet. Who is its resolver, and what is the deadline?

> [!check]- Answer & Why  
> **a. Ignore.** Authorization is already reflected, since you could not be capturing without it.
>
> **b. Defer.** The capture may have happened. Stay in `capturing` and let the sweeper ask.
>
> **c. Escalate.** A declined authorization and a captured payment cannot both be true.
>
> **d. Escalate.** You never asked for a capture. This is not ordinary late delivery, because no order of your own actions explains it. Compare `submitting` receiving `succeeded`, where your request really could have produced that result.
>
> **Part 2.** *Your own system* is the resolver: a named job or staff role that must capture or release before the authorization expires. Its deadline needs a safety margin ahead of the provider's expiry. An in-flight state can be waiting on you.

#### Misconception repair

**"Unexpected events can be discarded safely."**  
An unexpected event is exactly where your model and reality may differ. Once your endpoint has replied with success, the provider may never send it again, so your inbox copy matters. Even "Ignore" keeps the event and records why. An unrecognized type might report that money moved, so it escalates.

**"After a timeout, mark the payment failed so the user can try again."**  
A timeout says you stopped waiting. It says nothing about whether PayCo stopped working. Write `failed` only on a definite answer from the provider.

For the user, show "We're still confirming your payment". A sensible default is to offer "Check again", which reuses the same intent and key, and to block a replacement attempt until the first is resolved. An exhausted sweeper also does **not** prove failure: keep the waiting state and open a case.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "`failed` is terminal, and my guarded update changed 0 rows, so the late `succeeded` was handled correctly." What is wrong with this reasoning?

> [!check]- Answer & Why  
> The guard did its job: it prevented an illegal state change. But zero rows affected is only a fact about the database write. It does not say *why* nothing changed.
>
> It could mean the event was already applied (harmless) or that it contradicts the record (possibly lost money). The handler has to read the current state and tell these apart. Here it is a contradiction, so it must open a case.

> [!question] 2. Transfer to a new workflow  
> A course platform asks an external licensing service to grant a paid seat. States: `requesting`, `processing`, `granted`, `rejected`. Give a verdict or resolver, with a reason, for each:
>
> 1. The grant request times out in `requesting`.
> 2. `received` arrives after `granted`.
> 3. `rejected` arrives in `requesting`, before the API reply.
> 4. `granted` arrives for a `rejected` seat.
> 5. An unfamiliar `licence.transferred` event arrives for a `granted` seat.
> 6. What resolves `processing` if the webhook never comes?

> [!check]- Answer & Why
>
> 1. **Defer.** The outcome is unknown. Stay in `requesting` and have the sweeper query with the same key. Do not request a second seat under a new key.
> 2. **Ignore with a reason.** It is older news that fits with `granted`.
> 3. **Apply → `rejected`**, provided it matches this request and is definite. A webhook may overtake your API reply.
> 4. **Escalate.** A seat may exist that your records deny, so the vendor may bill for it or someone may be using it. Keep the event, leave the state, and open a case.
> 5. **Escalate.** You do not know what it means, so you cannot claim it is harmless.
> 6. **A recovery sweeper** with a next-check time, backoff and jitter. After a retry limit it opens a case with a named owner. It never turns silence into `rejected`.
>
> The same reasoning applies although no money moves in these transitions: an entitlement is also value that can be lost or duplicated.

### Retention Anchors

**Core primitives**

- **In-flight state:** an honest "not known or not done yet", with a resolver, a clock and a way to give up.
- **Complete table:** every state and event pair gets apply, ignore, defer or escalate.
- **Contradiction escalation:** keep the evidence, freeze automatic changes, assign a person.

**Causal edges**

- Timeout recorded as failure → user starts a new attempt → possible double charge.
- Unexpected event discarded → evidence lost → records stay wrong silently.
- Waiting state without a resolver → a missed webhook means waiting forever.
- Uncapped deferral → the same silent wait under another name.

**Boundary conditions**

- "Ignore" means recorded and not acted on, never deleted.
- A repeat is harmless only if it describes the same fact, including amount, currency and charge ID.
- Late is not the same as contradictory: ask whether both statements can be true.
- The table makes each decision explicit. It cannot make a wrong verdict right, so give a reason for every cell.
