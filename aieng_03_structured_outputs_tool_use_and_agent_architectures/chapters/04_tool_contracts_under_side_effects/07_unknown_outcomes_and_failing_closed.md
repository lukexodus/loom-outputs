## Unknown Outcomes and Failing Closed

*AIEng 03 · Chapter 4: Tool Contracts Under Side Effects · Unit 43 of 75 (ch04.it07)*

### Advance Organizer

**Where you are.** This chapter is about tools that change things outside your program: money, database rows, emails.

**Refresher (ch04.it06).** You recorded each intended write in a journal before sending it and recorded its outcome afterwards, so a half-finished run could resume or be undone with compensating actions.

**The problem solved here.** Sometimes you cannot fill in the outcome, because you do not know it.

**Links back.** In ch00.it03, a request and its reply were separate trips: the side effect happens at the far end whether or not the reply gets back. In ch01.it05, that gap produced a silent duplicate write. This unit repairs the decision that causes it.

> [!question] Entry Prediction  
> A support agent is processing return `R-88`. It must refund $40 through an outside payments service, mark the return as refunded in the shop's database, then email the customer.
>
> 
>
```text
step 3  tool_call    create_refund {"return_id": "R-88", "amount_cents": 4000}
step 3  observation  {"ok": false, "error": "no reply after 10 s"}
```
>
> Commit to three answers. (a) Did the money move? (b) What should step 4 be? (c) Is anything wrong with the observation itself?

> [!check]- Answer & Why  
> (a) You cannot tell from this trace. (b) A read that asks the payments service what it has on record for this refund. (c) Yes: `"ok": false` is a claim the harness cannot support. It saw silence and wrote down failure.

### Concrete-to-Abstract Model

#### The run that goes wrong

```text
step 4  model        "The refund failed. I'll try again."
step 4  tool_call    create_refund {"return_id": "R-88", "amount_cents": 4000}
step 4  observation  {"ok": true, "refund_id": "rf_902"}
step 5  tool_call    send_email "Your $40 refund is on its way."
final   success

payments service records, checked later
rf_901   R-88   4000   succeeded
rf_902   R-88   4000   succeeded
```

The run reports success, and the shop paid $80. The second refund is the **later symptom**. The **first divergence** is the observation at step 3, where the harness turned "I heard nothing" into "it did not happen". The model then reasoned sensibly from a false statement.

#### Why silence proves nothing

```mermaid
sequenceDiagram
    participant H as Harness
    participant P as Payments service
    Note over H,P: History 1, request lost on the way
    H-xP: create refund
    Note over H: 10 s pass, timeout
    Note over H,P: History 2, reply lost on the way back
    H->>P: create refund
    P->>P: refund recorded
    P--xH: reply
    Note over H: 10 s pass, timeout
    Note over H,P: History 3, service is slow
    H->>P: create refund
    Note over H: 10 s pass, timeout
    P->>P: refund recorded at second 14
```

The harness observes the same thing in all three: ten seconds and no reply. The money has moved in history 2, will move in history 3, and never moves in history 1. History 3 is the trap, because a check at second 11 finds nothing and the refund appears afterwards.

#### New concept 1: three outcomes

Every write ends in one of three outcomes, not two.

| Outcome | What you have evidence of | What the run may do |
| --- | --- | --- |
| **Success** | The change happened | Continue |
| **Failure** | The change did not happen and will not | Fix, retry, or take the failure branch |
| **Unknown** | Neither of the above | Find out first |

Classify by **what the signal proves**:

| What the harness saw | Outcome |
| --- | --- |
| A reply saying the refund succeeded | success |
| A reply the service documents as "refused, nothing changed" (often status 400, 401 or 403) | failure |
| The connection never opened, so nothing was sent | failure |
| Timeout after sending, or the connection dropped | unknown |
| Server-side errors such as 500, 502, 503 or 504, unless the service documents that nothing changed | unknown |
| A success status with a cut-off or unreadable body | unknown |
| The journal shows intent but no outcome after a crash | unknown |

The safe coding rule is to list the signals that prove success or failure, and to treat **everything else as unknown**.

#### New concept 2: reconcile by reading before writing again

To **reconcile** is to find out what really happened by reading the service's own records. A read changes nothing, so you can repeat it safely.

Reconciling needs preparation. Before sending, choose a **reference**: a label unique to this intent, such as `refund-R-88`. Save it in the journal and send it with the write, so you can search for it later. Searching by customer and amount could match some other refund.

The read can also leave you not knowing:

| The read says | Conclusion |
| --- | --- |
| Record found, completed | success |
| Record found, rejected | failure |
| Record found, still pending | unknown for now; wait and read again |
| No record | **not proof by itself**: the request may still be on its way, or the search results may update late |
| The read itself fails | unknown; read again within a limit |

#### New concept 3: fail closed and escalate

To **fail closed** means that when you cannot establish what happened, you take no further action that depends on the answer. It is like a lock that stays shut when the power fails. To **escalate** means handing the case to a person, with the evidence. This is your needs-human terminal state.

```mermaid
stateDiagram-v2
    [*] --> IntentRecorded
    IntentRecorded --> Sent: send write with reference
    Sent --> Success: proof it happened
    Sent --> Failure: proof it did not
    Sent --> Unknown: anything else
    Unknown --> Reconciling: read by reference
    Reconciling --> Success: completed record
    Reconciling --> Failure: rejected record
    Reconciling --> Reconciling: no answer yet, reads left
    Reconciling --> Sent: resend is duplicate-safe
    Reconciling --> NeedsHuman: still cannot tell
    Success --> [*]
    Failure --> [*]
    NeedsHuman --> [*]
```

A resend also counts against the retry budget, so this cycle cannot run forever.

> **Invariant.** No step that depends on a write's outcome runs until there is evidence for that outcome. A write is never sent again while the first attempt might still take effect, unless the receiver is guaranteed to treat both attempts as one.

**Why automate the check?** Suppose, for illustration, that each write ends unknown 0.5% of the time, independently, and a run makes four writes. The chance of at least one unknown is $1 - 0.995^4 \approx 2\%$. At 10,000 runs a day, that is about 200 runs. Code should settle as many as it can, leaving people only the rest.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the refund step in plain Python

The fake service below lets you cause each history on purpose. It has **no duplicate protection**, which is the hardest case.

```python
class Rejected(Exception):
    """The service replied: request refused, nothing changed."""

class FakePayments:
    def __init__(self, fault=None, read_fault=False):
        self.fault, self.read_fault = fault, read_fault
        self.records = {}                      # reference -> status
        self.paid_cents = 0

    def create_refund(self, reference, cents):
        if self.fault == "reject":
            raise Rejected("refund not allowed")
        if self.fault == "lose_request":
            raise TimeoutError()               # never arrived
        self.records[reference] = "succeeded"
        self.paid_cents += cents
        if self.fault == "lose_reply":
            raise TimeoutError()               # done, but you never hear
        return "succeeded"

    def find_refund(self, reference):
        if self.read_fault:
            raise TimeoutError()
        return self.records.get(reference)     # None = no record seen

def send_once(payments, reference, cents):
    try:
        status = payments.create_refund(reference, cents)
    except Rejected:
        return "failure"                                        # (1)
    except Exception:
        return "unknown"                                        # (2)
    return "success" if status == "succeeded" else "unknown"    # (3)

def reconcile(payments, reference, max_reads=3):
    for _ in range(max_reads):
        try:
            status = payments.find_refund(reference)
        except Exception:
            continue                                            # (4)
        if status == "succeeded":
            return "success"
        if status == "failed":
            return "failure"
        # None or "pending" is not proof. Real code waits here.
    return "unknown"

def refund_step(payments, journal, return_id, cents):
    reference = "refund-" + return_id                           # (5)
    previous = journal.get(reference)
    if previous in ("success", "failure"):
        return previous                                         # (6)
    if previous is None:
        journal[reference] = "intent"                           # (7)
        outcome = send_once(payments, reference, cents)
    else:
        outcome = "unknown"                                     # (8)
    if outcome == "unknown":
        outcome = reconcile(payments, reference)
    if outcome == "unknown":
        outcome = "needs_human"                                 # (9)
    journal[reference] = outcome
    return outcome

for fault in [None, "reject", "lose_reply", "lose_request"]:
    payments = FakePayments(fault)
    print(fault, refund_step(payments, {}, "R-88", 4000), payments.paid_cents)
```

| Mark | Why this line is there |
| --- | --- |
| 1 | `Rejected` is the one exception that proves nothing changed |
| 2 | Every other exception, including ones you did not foresee, is unknown |
| 3 | A reply counts as success only if it says so |
| 4 | Repeating a read is safe; the loop limit keeps it bounded |
| 5 | The same intent always produces the same reference |
| 6 | A settled write is never sent again |
| 7 | Intent is recorded before sending, so a crash leaves a trace |
| 8 | An earlier attempt may have been sent, so check and do not send |
| 9 | Fail closed |

The dictionary `journal` stands in for a database table. A real one needs a unique constraint on the reference, so that two workers cannot both record intent and send.

> [!question] Predict the four printed lines  
> Pay special attention to `lose_request`, where no money moves.

> [!check]- Answer & Why
>
> 
>
```text
None success 4000
reject failure 0
lose_reply success 4000
lose_request needs_human 0
```
>
> `lose_reply` is settled by the read. `lose_request` escalates even though nothing was paid. **You** know that because you set the fault; the program sees only a timeout and empty reads, which also fit a slow service.

#### What the trace should record

Keep the **signal** (what was observed) separate from the **outcome** (what was concluded), so you can later tell whether a bad run came from the service or from your classification.

```json
{"step": 3, "call": "create_refund", "reference": "refund-R-88", "signal": "timeout", "outcome": "unknown", "latency_ms": 10000}
{"step": 3, "call": "find_refund", "reference": "refund-R-88", "signal": "record: succeeded", "outcome": "success", "latency_ms": 120}
```

The model receives only the settled result. If the result is `needs_human`, the harness ends the run and writes an escalation record:

```json
{"state": "needs_human",
 "intent": "refund 4000 cents for return R-88",
 "reference": "refund-R-88",
 "observed": "write timed out; 3 reads found no record",
 "not_done": ["mark return refunded", "email customer"],
 "warning": "check payments records before any resend"}
```

#### Faded step: a service that ignores duplicates

Now suppose a repeated reference makes the service return the **original** result without paying again. Fill in blanks A and B. This goes just before mark 9.

```python
    if outcome == "unknown" and SERVICE_DEDUPES:
        second = send_once(payments, ___A___, cents)
        if second == ___B___:
            outcome = second
```

> [!question] Fill A and B, then explain  
> Why is `"failure"` accepted from the first send but not from this second one?

> [!check]- Answer & Why  
> A is `reference`, the same one as before. B is `"success"`.
>
> A refusal of the second send proves only that the **second** attempt changed nothing. For example, a "too many requests" refusal issued before the duplicate check says nothing about whether the first attempt paid. The outcome stays unknown and moves to mark 9.
>
> This resend is safe only while the service still remembers the reference. Check how long its documentation says that is.

> [!question] Faded check  
> What happens with `FakePayments("lose_reply", read_fault=True)` in the original code, without duplicate protection? Is the result a bug?

> [!check]- Answer & Why  
> The outcome is `needs_human` and `paid_cents` is 4000. It is not a bug. `needs_human` does not claim that the refund failed; it says the program could not determine what happened. A person can check once the service is reachable.

#### Misconception repair: "An unknown outcome can be treated as a failure"

Treating unknown as failure does damage whenever the write actually happened:

| What "it failed" leads to | What really results |
| --- | --- |
| Retry the write | A second refund |
| Take the failure branch | The customer is told no refund was made, but it was |
| Compensate earlier steps | The return is cancelled after its money was paid out |

Treating it as success is just as unsupported: in history 1, the customer is promised money that was never sent.

Three arguments that sound reasonable:

- **"A timeout is transient, so retry."** Transient, caller-fixable and permanent answer *could another attempt work?* The three outcomes answer *did the change happen?* A timeout is transient **and** unknown.
- **"We use idempotency keys, so this does not matter."** A honoured key makes a resend safe. It does not tell you which branch to take. If the retries run out and you report "failed", the bug is back.
- **"The model can work out whether it went through."** The message list holds only the timeout. Self-critique, or a second model reviewing the first, adds no evidence about the payments service. A read does. Make reconciliation its own state in code rather than a choice left to an open loop.

> [!question] Sort these signals  
> Success, failure or unknown?
>
> 1. Your validator rejects the arguments, so no call is made.
> 2. The service replies `{"status": "queued"}`.
> 3. The run's wall-clock deadline expires while you wait for the reply.
> 4. The reply says a refund with this reference already exists.

> [!check]- Answer & Why
>
> 1. **Failure.** Nothing was sent.
> 2. **Unknown for now.** It may still complete or be rejected.
> 3. **Unknown.** Your deadline stops your waiting, not the service's work. The journal must not say "failed".
> 4. **Not a failure.** It shows that a record exists. Read it, confirm the details match your intent, then classify.

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Why can a timed-out `find_refund` simply be repeated, while a timed-out `create_refund` cannot?

> [!check]- Answer & Why  
> A read changes nothing, so whether the first one arrived makes no difference to the world. It still needs a limit, to keep the run bounded. A write may already have changed something, so sending it again may add a second change. The deciding factor is the possible side effect, not the error message, which can be identical.

> [!question] 2. Novel application  
> A deployment agent asks a cloud provider to create a server and gets status 503. You can attach a tag at creation and list servers by tag. The list may lag by up to 60 seconds. Creation has no duplicate protection, and no maximum processing time is documented. The next steps install software and send customer traffic to the server.
>
> (a) What is the outcome of the 503? (b) What must have happened before the call? (c) What does an empty list at 2 seconds mean? (d) At 90 seconds? (e) What if the list shows two servers with your tag?

> [!check]- Answer & Why  
> (a) **Unknown**, since nothing documents that a 503 means no server was created.  
> (b) You chose a unique tag and recorded it in the journal with the intent.  
> (c) Nothing yet, because it is inside the lag window. Wait and read again.  
> (d) Lag no longer explains it, but the request may still be processing. With no time limit and no duplicate protection, do not resend. Escalate, and do not run the dependent steps. (One matching server would have been success.)  
> (e) This is a state your plan did not expect. Stop and escalate with both server IDs. Choosing or deleting one on a guess is another write based on something you do not know.

> [!question] 3. Your own database  
> Your harness commits a transaction that books a seat under a unique booking reference. The connection drops before the reply. Did the transaction roll back? What do you do?

> [!check]- Answer & Why  
> You do not know. The database may have committed and only the reply was lost. A transaction guarantees all or nothing, but it does not tell you **which** one you got. Reconnect and query by the booking reference. A matching row means success. If there is no row, running the same transaction again is protected by the unique constraint: a duplicate-reference error means a row exists, so read it and compare it with your intent. If the database stays unreachable within your limits, escalate.

### Retention Anchors

**Core primitives**

- A write ends in **success, failure or unknown**.
- Choose and journal a **reference** before sending.
- Record the **signal** and the **outcome** separately.

**Causal edges**

- Lost or late reply → the caller cannot tell the histories apart → unknown.
- Unknown → read → evidence → choose a branch.
- Unknown labelled as failure → retry or compensation → duplicate or inconsistent state.
- No evidence within the limits → fail closed → escalate.

**Boundary conditions**

- An empty read is not proof of absence while results can lag or the request can still land.
- Resending is safe when the receiver is guaranteed to treat both attempts as one, for as long as it remembers the reference.
- A refused resend does not settle the first attempt.
- Halting covers every step that depends on the unresolved write, and a restart must not send it again.
