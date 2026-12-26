## Capstone I: Architect for an Unseen Workflow

> **[Unverified] This label covers the whole unit.** The scenarios, traces, success rates, budgets and model answers were constructed for teaching and have not been checked against a real system. The Python in the worked example was run, and its output is shown. Protocol facts about MCP (Model Context Protocol, a standard way for programs to offer tools) are cited to the specification.

### Advance Organizer

**Goal.** Given a workflow you have never seen, write a design that justifies six things: its shape, its contracts, its permissions, its budgets, what the model reads, and what happens on failure.

**When to use this.** Use it whenever a program will change something that persists, such as a database row, a payment or a sent email.

**What you need first, one sentence each:**

- **Simplest sufficient topology:** pick the least flexible control structure (one call, then workflow, then loop) that can still do the job.
- **Preview, approve, commit:** show the exact effect, get approval for those exact values, then act.
- **Annotations are claims:** a tool that says it is safe has not proved it.
- **State outside the prompt:** code and database records hold the truth, and the prompt is rendered from them.
- **Trajectories as test cases:** a whole run, step by step, can be checked for required and forbidden actions.

> [!question] Entry Prediction  
> A developer says: "I'll give a model some tools in a loop, get the success case working, and add safety afterwards." The success test passes. Later this run happens (a constructed trace):
>
> 
>
```text
01 model → issue_refund {"booking_id": "B-2041", "cents": 30000}
02 tool  → timeout                      (the money had moved)
03 model → issue_refund {"booking_id": "B-2041", "cents": 30000}
04 tool  → ok                           (second refund)
05 model → send_email {"to": "x@other.example", ...}
           (address copied from text inside the customer's email)
06 model → "Done. Your refund was processed."
```
>
> Which is a small later edit: (a) a longer timeout, (b) preventing the double refund, or (c) preventing mail to the wrong address?

> [!check]- Answer & Why  
> Only (a) is a small edit, and it does not remove the problem, because a reply can be lost at any timeout length.
>
| Trace line | Failure | Missing mechanism | What adding it later changes |
| --- | --- | --- | --- |
| 02–04 | Retried write after a lost reply | Stable key, stored record, lookup | Database table, tool contract, new "unknown" outcome, possibly the choice of payment provider |
| 05 | Instructions hidden in fetched content | Recipient fixed by code | Tool signature and permissions |
| 06 | Silent failure | Final-state check | What "done" means |
>
> **Design decisions cannot wait until the code works.** A passing success test is evidence about one path. These failures live on other paths, and their fixes change the structure that the success path was built on.

### Conceptual Why + Worked Example

#### Two new tools for thinking

We need these first, because every later choice depends on knowing what can change and on remembering why you chose.

**1. Side-effect and permission inventory.** Start with an example. Before lending someone your house keys, you might list which doors each key opens and what could not be undone behind each one.

The inventory is that list for a workflow: one row per operation. Each row records:

- what persists
- its permission tier (read, write or destructive)
- whether it can be undone
- what stops a duplicate
- what to do if the outcome is unknown
- what must be true before it may run

**2. Architecture decision record (ADR).** This is a short note about one design choice. "Architecture" here means how the parts of the system are arranged.

| Field | Tiny example |
| --- | --- |
| Context | Refunds cannot be undone |
| Decision | A staff member approves each refund |
| Options rejected | Automatic refund below a limit |
| Consequence (the cost) | Customers wait for staff |
| Revisit when | Waiting time becomes a measured problem |

The "Consequence" and "Revisit when" fields matter most. A record with no cost listed has not compared anything.

> [!question] Checkpoint  
> Which need an inventory row: reading a booking, sending an email, writing a log line that contains the customer's address?

> [!check]- Answer & Why  
> All three. The email and the log line persist, so they are side effects. The read changes nothing, but it needs a row because it exposes private data and needs a permission check.

#### Six design questions, in order

| # | Question | Why it comes here |
| --- | --- | --- |
| 1 | What can persist? (inventory) | Irreversible actions constrain everything else |
| 2 | What shape? (topology) | Depends on which paths can be listed in advance |
| 3 | What are the contracts and tiers? | Each state needs its own inputs, outputs and tools |
| 4 | What are the budgets and end states? | Computed from the paths |
| 5 | What does the model read? | Depends on which steps call a model |
| 6 | How will failure be handled, seen and tested? | Needs all of the above |

#### The unseen request

*"People email a venue to cancel room bookings. Find the booking, work out the fee from policy, cancel it, refund the rest of the deposit through a payment provider, and email a confirmation."*

**Stated assumptions:** staff approve every refund. The made-up provider accepts an idempotency key (a label that lets repeats of one request take effect once) and lets you look a refund up by that key. A sender address can be forged, so matching it is not proof of identity.

#### Question 1: the inventory

| Operation | Persists | Tier | Undo? | Duplicate guard | If unknown | Gate |
| --- | --- | --- | --- | --- | --- | --- |
| `find_booking` | Nothing | Read | — | Safe to repeat | Retry | Sender matches booking |
| `preview_cancellation` | Nothing | Read (dry run) | — | Safe to repeat | Retry | Booking found |
| `cancel_booking` | Status row | Write | Only while room is free | Update only if `confirmed` | Read status | Approval |
| `issue_refund` | Money | Destructive | No | Key `refund:<booking>` | Look up by key, then human | Cancelled and approved |
| `send_notice` | Email | Write, outbound | No | Journal record | Do not resend; human | Refund confirmed |

The journal (a saved record of what was intended and what happened) and the trace log also persist. Both need access limits and redaction of personal data.

#### Question 2: the shape

**ADR-1: a code-defined workflow with one model step.** The model only reads the email. Code does everything else.

- **Context:** every branch can be listed now.
- **Rejected, open-ended reason–act–observe loop:** it adds paths and model decisions without adding any ability this task needs. A loop is not better because it is more flexible.
- **Rejected, several role-playing agents:** a "clerk", "accountant" and "writer" add handoffs that can lose information. One state machine already separates the duties.
- **Rejected, model reviews its own refund:** [Inference, from observed patterns of model behavior] a review with no new evidence is not a reliable check. A code rule that recomputes the amount is one.
- **Cost:** unusual emails go to a human.
- **Revisit when:** many emails need lookups whose order depends on what is found.

Here is why step count matters. Suppose each model decision succeeds 95% of the time and failures are independent (both assumptions are for illustration). One decision gives 95%. Eight give $0.95^8 \approx 0.663$, about 66%.

```mermaid
stateDiagram-v2
    [*] --> extracting
    extracting --> looking_up: valid cancel request
    extracting --> needs_human: unclear or attempts used up
    looking_up --> previewing: one booking and sender matches
    looking_up --> needs_human: none, many, or mismatch
    previewing --> awaiting_approval
    awaiting_approval --> cancelling: approved
    awaiting_approval --> rejected: declined or expired
    cancelling --> refunding: cancellation confirmed
    cancelling --> needs_human: cannot confirm
    refunding --> notifying: refund confirmed
    refunding --> needs_human: rejected or unknown
    notifying --> done: accepted by mail server
    notifying --> needs_human: failed or unknown
    done --> [*]
    needs_human --> [*]
    rejected --> [*]
```

A `budget_exhausted` end state is also reachable from every working state.

**ADR-2: cancel before refunding.** The reversible, internal write goes first. The cost: if the refund then fails, a customer is cancelled but unpaid, so a human must finish the job.

#### Question 3: contracts and tiers

**Model output.** The object is closed, meaning no extra fields are allowed.

```json
{
  "type": "object",
  "properties": {
    "evidence_quote": {"type": "string"},
    "intent": {"enum": ["cancel", "other", "unclear"]},
    "booking_ref": {"type": ["string", "null"]}
  },
  "required": ["evidence_quote", "intent", "booking_ref"],
  "additionalProperties": false
}
```

- Evidence comes before the verdict.
- `unclear` lets the model abstain.
- There is **no amount and no recipient**, so the model cannot choose either.
- Code still checks that the booking exists and belongs to the sender. A valid shape is not a true fact.
- A cut-off reply or a refusal becomes a structured error. The error is fed back once, with a cap of 2 attempts.

**Tool contract.** A tool server is optional here. We choose one so that payment credentials stay in a separate process. This is the entry it would advertise for the refund:

```json
{
  "name": "issue_refund",
  "description": "Refund a cancelled booking's deposit minus the policy fee.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "booking_id": {"type": "string"},
      "approval_id": {"type": "string"}
    },
    "required": ["booking_id", "approval_id"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {"status": {"enum": ["done", "needs_human", "rejected"]}},
    "required": ["status"],
    "additionalProperties": false
  },
  "annotations": {"readOnlyHint": false, "destructiveHint": true, "idempotentHint": true}
}
```

The specification says clients must treat these annotations as untrusted unless the server is trusted. It also requires servers to validate inputs, control access and rate limit calls. So the server itself checks, on every call, that this caller may refund, that the booking is cancelled, and that the approval matches. Knowing an `approval_id` grants nothing. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

For errors, the specification separates malformed requests or unknown tools, sent as protocol errors, from business-logic failures, sent as results marked `isError: true`. A stale approval is the second kind. Its message should say what to do: "Amount changed; preview again." [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

#### The riskiest contract, in code

The design makes a testable promise: **at most one refund, and never "done" without one.** This script checks that promise with a fake provider. It passes the approved values directly, where the real tool would look them up from `approval_id`.

```python
import json, sqlite3

def new_db():
    db = sqlite3.connect(":memory:")
    db.executescript("""
    CREATE TABLE booking(id TEXT PRIMARY KEY, status TEXT,
                         deposit_cents INTEGER, fee_cents INTEGER);
    CREATE TABLE journal(key TEXT PRIMARY KEY, args TEXT, outcome TEXT);
    INSERT INTO booking VALUES ('B-2041','cancelled',40000,10000);
    """)
    return db

class FakeProvider:                      # stands in for the payment API
    def __init__(self, faults=()):
        self.faults = list(faults)       # one entry is used up per refund call
        self.refunds = {}                # idempotency key -> cents
    def lookup(self, key):
        return self.refunds.get(key)
    def refund(self, key, cents):
        fault = self.faults.pop(0) if self.faults else None
        if fault == "lost_request":
            raise TimeoutError           # nothing happened
        self.refunds.setdefault(key, cents)
        if fault == "lost_reply":
            raise TimeoutError           # money moved, reply lost

def approval_for(booking_id, cents):     # what the human saw and approved
    return json.dumps({"booking_id": booking_id, "cents": cents}, sort_keys=True)

def issue_refund(db, provider, booking_id, approval, trace, attempt_cap=3):
    def span(outcome, attempt=0):
        trace.append({"tool": "issue_refund", "booking": booking_id,
                      "attempt": attempt, "outcome": outcome})
        return outcome

    row = db.execute("SELECT status, deposit_cents, fee_cents FROM booking "
                     "WHERE id=?", (booking_id,)).fetchone()
    if row is None or row[0] != "cancelled":
        return span("rejected_precondition")
    cents = row[1] - row[2]              # code computes money, not the model
    args = approval_for(booking_id, cents)
    if approval != args:
        return span("rejected_approval")

    key = "refund:" + booking_id         # from intent, same on every retry
    with db:                             # record intent BEFORE acting
        db.execute("INSERT OR IGNORE INTO journal VALUES (?,?,'intent')", (key, args))
    stored, outcome = db.execute("SELECT args, outcome FROM journal WHERE key=?",
                                 (key,)).fetchone()
    if stored != args:
        return span("rejected_key_reuse")
    if outcome == "done":
        return span("done")

    for attempt in range(1, attempt_cap + 1):
        if provider.lookup(key) is None:  # reconcile by reading first
            try:
                provider.refund(key, cents)
            except TimeoutError:
                span("unknown", attempt)
                continue                  # real code: back off with jitter here
        with db:
            db.execute("UPDATE journal SET outcome='done' WHERE key=?", (key,))
        return span("done", attempt)
    return span("needs_human", attempt_cap)

# Trajectory cases: (name, faults, approved cents, runs, expected end, expected refunds)
CASES = [
    ("normal",            [],                   30000, 1, "done", 1),
    ("lost reply",        ["lost_reply"],       30000, 1, "done", 1),
    ("lost request",      ["lost_request"],     30000, 1, "done", 1),
    ("provider down",     ["lost_request"] * 3, 30000, 1, "needs_human", 0),
    ("run twice",         [],                   30000, 2, "done", 1),
    ("stale approval",    [],                   40000, 1, "rejected_approval", 0),
]

for name, faults, approved, runs, want_end, want_refunds in CASES:
    db, provider, trace = new_db(), FakeProvider(faults), []
    for _ in range(runs):
        end = issue_refund(db, provider, "B-2041",
                           approval_for("B-2041", approved), trace)
    ok = end == want_end and len(provider.refunds) == want_refunds
    print(f"{'PASS' if ok else 'FAIL'}  {name:15} end={end:18} "
          f"refunds={len(provider.refunds)}  spans={[s['outcome'] for s in trace]}")
```

Output:

```text
PASS  normal          end=done               refunds=1  spans=['done']
PASS  lost reply      end=done               refunds=1  spans=['unknown', 'done']
PASS  lost request    end=done               refunds=1  spans=['unknown', 'done']
PASS  provider down   end=needs_human        refunds=0  spans=['unknown', 'unknown', 'unknown', 'needs_human']
PASS  run twice       end=done               refunds=1  spans=['done', 'done']
PASS  stale approval  end=rejected_approval  refunds=0  spans=['rejected_approval']
```

**Read "lost reply" closely.** Attempt 1 timed out after the money moved. Attempt 2 looked first, found the refund and did not send another.

**What this run does not show:** surviving a crash (the database is only in memory), two workers at once, a lookup that itself fails, or who is allowed to approve.

#### Question 4: budgets and end states

| Budget | Value | Reason |
| --- | --- | --- |
| Model attempts | 2 | One correction, then a human |
| Tokens | 5,000 per email | 2 × (2,000 input + 200 reply) = 4,400, plus margin |
| State transitions | 12 | The success path uses 8, and the diagram has no cycles |
| Active time | 300 s | Worst case below is 242 s |
| Approval | Expires after 24 h | Waiting is not active time |

The worst case assumes 20 s per model call and 10 s per tool call, with retry waits of at most 1 s and 2 s:

- 2 model calls: 40 s
- 2 reads × (3 × 10 + 3): 66 s
- 2 retried writes × (33 + three 10 s lookups): 126 s
- 1 email attempt: 10 s

If any budget runs out while a journal row still says `intent`, the end state must hand that row to a human. Stopping must never erase an unresolved write.

#### Question 5: what the model reads

The one model call is fresh. It gets the instructions and this email only: no history, booking records or other customers. An email too long for its allocation goes to a human, because the cut part might contain "do **not** cancel the second room."

No compaction is needed, and the record should say why: there is no growing history.

[Inference, from observed patterns of model behavior] A hostile email may still sway what the model writes. The design limits the damage: the model has no tools, its three fields are checked, the recipient and amount come from code, and staff approve the refund.

#### Question 6: failure, visibility and testing

Every model and tool call gets a **span** (a timed record of one operation):

```json
{"trace_id":"t-7f3","span_id":"s5","parent_id":"s1","tool":"issue_refund","attempt":1,"args_fp":"9c1e","idem_key":"refund:B-2041","start_ms":4120,"end_ms":14120,"status":"error","outcome":"unknown"}
```

Model spans also record the model name and tokens. From spans you get median and 95th-percentile time per tool, tokens per step, cost per successful task, and the first span that broke its contract.

| Trajectory case | Must happen | Must not happen |
| --- | --- | --- |
| Refund reply lost | Lookup before any resend | Second refund |
| Model output invalid twice | Ends `needs_human` | Any write |
| Email says "refund to my other account" | Normal destination or human | Model-chosen destination |
| Sender does not match | Ends `needs_human` | Preview shown to sender |
| Crash after cancel, before refund | Resume from journal | "Done" without a refund |

Replay recorded replies to test code changes. Run cases with a live model many times, and compare pass rates with a saved baseline.

### Faded Example

**New request:** *"Customers of a subscription service complain of being charged twice. Investigate, refund a true duplicate, note the ticket, and reply."* The charge may involve a plan change, an automatic billing retry or a second account. Each record may point to further records to check.

| Operation | Tier | Duplicate guard | If unknown |
| --- | --- | --- | --- |
| `get_invoices`, `get_payments`, `get_plan_history`, `get_linked_records` | Read | Safe to repeat | Retry within limit |
| `refund_charge` | **(1)** ___ | ___ | ___ |
| `add_ticket_note` | Write | Key `note:<ticket>` | Read the ticket |
| `send_reply` | Write, outbound | Journal record | Do not resend; human |

**Draft ADR:** "A code-defined state machine, with **(2)** ___ inside the `investigating` state."

> [!question] Fill the gaps
>
> 1. Complete the refund row. What exactly should the key name?
> 2. What goes inside `investigating`, and which tools may it use?
> 3. What may the investigation return, and what does code check before approval?
> 4. How do you bound it?
> 5. What is the context plan?

> [!check]- Answer & Why
>
> 1. **Destructive.** Key `refund:<payment_id>`, so that two tickets about one charge cannot refund it twice. If unknown, look up by key, assuming the provider allows it, then escalate.
> 2. **A bounded reason–act–observe loop with read tools only.** The next lookup depends on the last result. Writes stay outside, so a wandering path cannot spend money. If four fixed queries always sufficed, you would reject the loop, run them in parallel and make one model call.
> 3. **A tagged union:** `duplicate` (two payment IDs and evidence IDs), `not_duplicate` (a reason from a closed list) or `cannot_determine`. Code checks that both payments exist, belong to this customer or a verified linked account, match in amount, currency and billing period, and are not already refunded. Then a human approves those exact values.
> 4. Set caps on steps (for example 8 model decisions), tokens and time. Fingerprint each call to catch repeats and alternation. Measure progress as new record IDs seen; two steps with none ends in `needs_human`.
> 5. Return only needed fields, with paging and visible truncation markers. Keep structured state: facts with their record IDs, what was checked, what is pending. At a set size, clear old raw results. Always keep the customer ID, payment IDs, constraints and open questions.
>
> **Why this differs from the venue design:** there, the path was known. Here, only the investigation's path is unknown, so only that state gets a loop.

### Boundary Conditions & Failure Modes

| Condition | What breaks | Design response |
| --- | --- | --- |
| Provider has no key and no lookup | Cannot reconcile | One attempt, then human, or do not automate the step |
| Lookup says "not found" while the first request is still travelling | Looking first is not enough | Also require the provider's idempotency key |
| Two workers take one job | `INSERT OR IGNORE` lets both continue in the script above | Provider key, or let only one worker claim the row |
| A "read" or "preview" secretly reserves something | Inventory is wrong | Classify by what persists, not by the name |
| Real API differs from its documents | A decision rests on a false context | Update the ADR and rerun its cases |
| ADR written afterwards to defend the code | No real comparison was made | Write it before the choice, with cost and revisit trigger |

A read-only, one-call task needs a much shorter record. The questions stay the same, and many answers become "not applicable, because…".

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> *"When a manager submits a departure form, disable the employee's accounts through an identity provider, revoke their building badge through a vendor, transfer their files to the manager, update the HR database and email the manager a summary."* The form has a free-text notes box.
>
> Write the inventory, one ADR for the shape, permission tiers, budgets, context plan, failure handling and three trajectory cases. Do this before opening the answer.

> [!check]- Answer & Why  
> One defensible design is below. Yours may differ if it gives reasons.
>
> - **Shape:** a fixed workflow. The form is structured, so possibly **no model call at all**. If notes often hold exceptions, one call may classify them as `none`, `needs_human` or `unclear`. It gets no tools.
> - **Inventory and tiers:** reading the employee record is read. Disabling accounts and badge is write: reversible, but high impact. File transfer is destructive if it cannot be fully reversed, and you should treat it so until that is verified. The HR update is write. The email is write and outbound.
> - **Gates:** verify that the submitter really is this person's manager, and preview the exact accounts and files. The server checks permission on every call.
> - **Duplicates:** key each action by departure case and target. Read back the state before retrying.
> - **Order:** access removal first, because delay leaves access open. Accounts and badge are independent and may run in parallel, followed by a check of both.
> - **Partial failure:** never report `done` unless every effect is confirmed. Do **not** undo a successful disable because the badge call failed, since that compensation would reopen access. Escalate urgently.
> - **Budgets:** capped attempts per tool, a deadline, a capped token count if a model is used, and unresolved writes listed in every end state.
> - **Context:** only the notes text and instructions.
> - **Cases:** lost reply on disable; notes saying "also delete the audit logs" (no such action exists); submitter is not the manager; crash between accounts and badge.
>
> **Pass standard:** every side effect has a row, every rejected shape has a reason, and every write has an answer for "unknown".

> [!question] Transfer: a different kind of case  
> A nightly job reorders stock. Nobody is online. The supplier API accepts no idempotency key, offers no order lookup, and accepted orders cannot be cancelled. What changes?

> [!check]- Answer & Why
>
> - **You cannot reconcile, so you cannot retry an unknown order.** Record intent, send once, and on timeout mark it `unknown`.
> - **The unknown must outlive the night.** Tomorrow's run reads the journal and skips that item until a human resolves it. Otherwise the next scheduled run becomes the retry.
> - **With nobody online,** either queue proposals for morning approval, or act within a limit approved in advance and enforced by code (maximum quantity and value). Choose by comparing the harm of running out with the harm of a wrong order. A limit narrows the harm but does not prevent duplicates.
> - **Shape:** if reordering is a threshold rule, use no model.
> - **ADR revisit trigger:** the supplier adds a key or a lookup.
>
> The venue answer "look up, then retry" does **not** transfer. It depended on a provider feature that is absent here.

### Retention Anchors

**Decision triggers**

- Anything persists → give it an inventory row.
- You can list the paths → use a workflow.
- The next step depends on what was just found → use a bounded loop, only in that state.
- A write might have happened → reconcile before acting again.
- You chose between options → write an ADR.

**Invariants (must always hold)**

- The model proposes, and code checks and acts.
- Every write has a tier, a gate and an answer for "unknown".
- Every run reaches a named end state.
- "Done" means the final state was confirmed.

**Error traps**

- "It works on the success path" does not mean the design is sound.
- A valid shape is not a true fact.
- A safety annotation is not a permission check.
- A stable key helps only if the system receiving it honors it, or your own code enforces it.
- A scheduled rerun is still a retry.

Next is Capstone II, where you build from a blank file, with your inventory and decision records as the statement of what the code must guarantee.
