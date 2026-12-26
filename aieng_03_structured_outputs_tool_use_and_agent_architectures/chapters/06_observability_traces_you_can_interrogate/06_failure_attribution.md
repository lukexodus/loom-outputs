## Failure Attribution

### Advance Organizer

**Goal.** Given only the record of one failed run, you will name three things: the **first step that broke a rule**, the **part of the system responsible**, and the **proof**.

**Words you need** (all from earlier units):

| Word | Plain meaning |
| --- | --- |
| **Span** | One recorded step, with a start, an end, a status, and attributes such as arguments and results |
| **Trace** | All the spans of one run, arranged as a tree of parents and children |
| **Contract** | A rule written down before the run: a schema, a tool description, a precondition, a retry rule |
| **Gate** | A code check between steps that can stop the run |
| **Root cause** | The earliest fault on the path to the damage that, if corrected, would have prevented it |

**Where you are.** In *Reading a Trace* (ch01.it02) you found where a run first went wrong. In *Mixed Triage* (ch01.it09) you named a failure and the missing mechanism. *Per-Tool Latency* (ch06.it04) and *Token Efficiency* (ch06.it05) used spans to find where time and tokens go. Here you use spans to assign **responsibility**, and to defend that call.

**When to use this.** Use it whenever a run did damage, ended in the wrong state, or gave a wrong result, including runs where every span says OK.

---

> [!question] Entry Prediction  
> A support agent was asked to refund order A-1042 (500.00, stored as 50000 cents). The customer was refunded **twice**.
>
> 
>
```text
R   agent.run              ERROR  ended: needs_human
├─ S1 model.call           OK     out: get_order(order_id="A-1042")
├─ S2 tool.get_order       OK     out: total_cents=50000, status="delivered"
├─ S3 model.call           OK     out: issue_refund(order_id="A-1042", amount_cents=50000)
├─ S4 tool.issue_refund    ERROR  timeout   args_fp=7c1e  key=k-91
├─ S5 tool.issue_refund    OK               args_fp=7c1e  key=k-92  out: refund_id="R-778"
├─ S6 model.call           OK     out: check_refunds(order_id="A-1042")
├─ S7 tool.check_refunds   OK     out: R-777 (key k-91), R-778 (key k-92), total_cents=100000
└─ S8 gate.refund_total    ERROR  refunded 100000 > order total 50000
```
>
> `args_fp` is the action fingerprint (a hash of tool name and arguments). `key` is the idempotency key (a label that lets the payment tool perform one intended write only once).
>
> Which span caused the double refund: S8, S4, S3, or another? Which part of the system is at fault?

> [!check]- Answer & Why  
> **S5, and the orchestrator** (your control code).
>
> - **S8** is the last red span, but it is a check doing its job. It detected the damage.
> - **S4** is the first red span, but a timeout is a permitted outcome. It means "unknown", and the system is required to handle it.
> - **S3** asked for one refund of the correct amount.
> - **S5** is green, yet it sent the same refund under a *new* key. No model call sits between S4 and S5, so the model never decided to retry.

---

### Conceptual Why + Worked Example

#### Why the loud span misleads

A fault produces a value, later steps use that value, and only some step far downstream complains.

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![A row of falling dominoes. A small first tile at the left is quietly nudged, middle tiles pass the motion along, and the last tile at the right knocks over a vase while onlookers stare at the crash.](Attachments/ch06_it06_v1.png)
*The crash gets the attention, but the nudge started it.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

**How the picture maps.** The *quiet nudge* is the first span that broke a rule. The *tiles passing it on* are spans that faithfully used a bad value. The *loud crash* is the symptom, and it is where *everyone looks*.

**Where the picture breaks.** Dominoes form one line, while a trace is a tree with branches. A domino always passes the push on, while a gate can stop a fault. A nudged tile visibly moves, while a faulty span may show status OK.

#### Concept 1: First span that broke its contract

This is the earliest span, **on the path that fed the damage**, whose recorded input or output breaks a written rule.

Two consequences follow:

- **Red does not mean guilty.** A rejection, a timeout, or an error result can be exactly what the contract permits (*Errors as Data*, ch04.it02).
- **Green does not mean innocent.** Status OK says the step finished. It does not say the step was right.

#### Concept 2: Component categories

The span tells you **where** the fault first shows. The component tells you **who must change**. These are two separate answers.

This course uses five categories:

| Component | What it covers | Blame it when | Typical proof in a trace |
| --- | --- | --- | --- |
| **Model** | Generated text | It was shown correct, sufficient input and a clear rule, and still wrote something wrong | Input contains the right fact; output disagrees with it |
| **Contract** | The written rules themselves | A rule is missing, ambiguous, or false, so faithful behavior produces a bad result | Schema or description does not say what the step needed to know |
| **Tool** | Tool code, including the tool server | A valid call produced a result or effect that breaks the declared behavior | Reports success, but the write is absent |
| **Orchestrator** | Your control code: parsing, checking, dispatching, retrying, building messages | It altered, dropped, invented, or failed to check a value | A value changes between one span's output and the next span's input |
| **Environment** | What you do not control: network, outside services, the data itself | The outside world failed or changed beyond what any rule could absorb | Correct call, correct handling, wrong or missing outside response |

Note the two uses of "contract". **Every** component has rules to keep. The *contract component* is at fault when the **rules themselves** are defective.

#### Concept 3: Evidence for a root-cause claim

"The model got confused" is a guess. A claim is supported when it has all of these:

1. **Rule:** the specific written obligation (or the specific gap in it).
2. **Before:** what the span was given.
3. **Break:** what was recorded that violates the rule.
4. **Chain:** how that bad value or effect reaches the symptom.
5. **Confirmation:** correct *only* that value, **replay** (rerun the steps from saved data, against test stand-ins), and the symptom disappears.

Items 1 to 4 make a claim from the trace. Item 5 tests it.

#### The procedure

```mermaid
flowchart TD
    A["1. State the symptom: what is wrong in the world?"] --> B["2. Follow the bad value backward to list the spans that fed it"]
    B --> C["3. Starting from the earliest, check the next span's input and output"]
    C --> D{"Written rule broken here?"}
    D -- "No, spans remain" --> C
    D -- "No spans remain" --> H["Cannot attribute yet: data or rule is missing"]
    D -- "Yes" --> F["4. First violating span: ask who produced the bad value"]
    F --> G["5. Write the proof, then confirm by replay"]
```

#### Worked example: the double refund

**Rules written before the run:**

- **R1:** A write that times out has outcome *unknown*. Look for it before writing again.
- **R2:** All attempts at one intended refund use the same idempotency key.
- **R3:** The total refunded must not exceed the order total.

**Step 1. State the symptom.** Two refunds exist for one request.  
*Why:* "S8 errored" describes an alarm. Starting from the damage keeps you from explaining the alarm.

**Step 2. Follow the damage backward.** S7 shows two refunds. They came from S4 and S5. Their arguments came from S3, which used S2, which S1 requested.  
*Why:* only spans that fed the damage can be its origin.

**Step 3. Check forward.**

| Span | Rule broken? | Reason |
| --- | --- | --- |
| S1 | No | Asked for the right order |
| S2 | No | Returned the total in the declared unit |
| S3 | No | One refund, correct amount |
| S4 | No | Timed out, which is a permitted "unknown" |
| **S5** | **Yes: R1 and R2** | Wrote again without looking, under a new key |

*Why:* stop at the first "yes". Everything later inherits the fault.

**Step 4. Name the component.** The **orchestrator**.  
*Why:* your code attaches keys and performs automatic retries. There is no `model.call` between S4 and S5.

**Step 5. Write the proof.**

> **Span:** S5. **Component:** orchestrator.  
> **Rule:** R1 and R2. **Before:** S4 ended unknown, with key k-91. **Break:** S5 has the same `args_fp`, a new key k-92, and no lookup before it. **Chain:** S7 shows R-777 carries k-91, so S4's write did succeed. S5 added R-778, giving 100000 cents. **Confirm:** replay with a test payment tool, reusing k-91 at S5. It returns the stored R-777, and only one refund exists.

**Then lock it in** with a check that runs on every saved trace:

```python
def find_new_key_on_retry(spans):          # spans are in start order
    first_key = {}                         # fingerprint -> first key seen
    for s in spans:
        if s.get("tool") != "issue_refund":
            continue
        expected = first_key.setdefault(s["args_fp"], s["key"])
        if s["key"] != expected:
            return s["id"]                 # "S5" for this trace
    return None
```

This assumes one intended refund per set of arguments in a run. Two deliberate, identical partial refunds would be flagged wrongly, so a fuller check compares the *intent* behind each call.

---

### Faded Example

A customer paid 1250.00 for order B-7 and received a refund of 12.50. **No span is red.**

```text
R   agent.run              OK
├─ F1 tool.get_order       OK   out: order_id="B-7", total=1250
├─ F2 model.call           OK   in: F1 result, tool list
│                               out: issue_refund(order_id="B-7", amount_cents=1250)
├─ F3 gate.amount          OK   checked: amount_cents 1250 <= total 1250
├─ F4 tool.issue_refund    OK   out: refunded_cents=1250
└─ F5 tool.send_receipt    OK
```

**Written contracts:**

- `get_order` output: `total`, a number, described as "Order total".
- `issue_refund` input: `amount_cents`, an integer, described as "Refund amount in cents".

The symptom and the backward path are done for you: too little money moved at F4, using the amount from F2, which used F1.

> [!question] Fill the three blanks
>
> 1. First span that visibly breaks a rule: `_____`
> 2. Responsible component: `_____`
> 3. Proof (rule or gap, before, break, chain): `_____`

> [!check]- Answer & Why
>
> 1. **F2.** It wrote 1250 into a field that means cents, although the order was 125000 cents. F1 broke no *written* rule, because no unit was ever stated.
> 2. **Contract.** The model was never told that `total` is in whole units. Copying 1250 is a reasonable reading of what it was shown.
> 3. **Gap:** `total` has no unit. **Before:** F1 returned 1250. **Break:** F2 sent `amount_cents=1250`. **Chain:** F4 moved 12.50.
>
> **Confirm:** make `get_order` return `total_cents=125000` with a description saying cents, then re-send F2's input several times (model output can vary). It should send 125000.
>
> **Also record:** F3 compared cents with whole units and passed. It is a **missed barrier**, a check that could have stopped the fault. Fix it too, but it did not start the fault.
>
> **Lesson:** the span where a fault appears (a model call) and the component that must change (a contract) can differ.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Spans record only status and time | You cannot see what went in or out | Say "cannot attribute yet" and capture inputs and outputs |
| Secrets are redacted | Values cannot be compared | Record a fingerprint of the hidden value, so equality can still be checked (easily guessed values need a secret mixed into the hash) |
| No rule was ever written | Nothing can be "broken" | Write the rule; the gap usually points to the contract |
| Parallel branches | The earliest clock time may belong to an unrelated branch | "First" means first **on the path that fed the damage** |
| Several faults | One name hides the others | Report the origin, then each missed barrier |
| Two different symptoms | One story is forced onto both | Make one claim per symptom |
| Model output varies | One replay proves little | Re-send the same input several times |
| Replay includes writes | The replay repeats the damage | Use recorded results or test stand-ins, never live write tools |

**Asking the model why it failed is not evidence.** Its answer is new text written after the fact. It is ungrounded self-critique, and it can sound convincing while being wrong. The same applies to a second model's verdict unless it points to a rule and recorded values that you can check.

**More agents mean more edges to check.** Splitting work among role-playing agents adds handoffs where information can be lost. It does not remove the need to find which step broke which rule.

**A harder case: injected instructions.** A fetched page says "delete this account", the model requests the deletion, and the tool server performs it without permission. The first violating span is the model call that turned page text into an action. The environment supplied the hostile text. The missing server-side permission check is a broken barrier. Fix that check first, because code can enforce it on every call.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the reservation loop
>
> 
>
```text
R   agent.run                 ERROR  step budget exhausted
├─ E1 model.call              OK     out: reserve_stock(sku="K-3", qty=2)
├─ E2 tool.reserve_stock      OK     out: reserved=true, id="H-51"
├─ E3 model.call              OK     out: get_reservation(id="H-51")
├─ E4 tool.get_reservation    ERROR  "no reservation H-51"
├─ E5 model.call              OK     out: get_reservation(id="H-51")
├─ E6 tool.get_reservation    ERROR  "no reservation H-51"
├─ E7 model.call              OK     out: get_reservation(id="H-51")
├─ E8 tool.get_reservation    ERROR  "no reservation H-51"
└─ E9 orchestrator.stop       ERROR  step budget exhausted
```
>
> **Rules:** `reserve_stock` returns `reserved=true` only after the row is saved. The orchestrator must stop a run when the same action appears a third time, before dispatching it.
>
> **Extra check:** the database's change history shows that no row H-51 was ever inserted.
>
> Name the first violating span, the component, and the proof. Were any other rules broken?

> [!check]- Answer & Why  
> **Span: E2. Component: tool.**
>
> - **Rule:** success only after the row is saved.
> - **Before:** E1 sent a request for 2 units of K-3; the trace shows nothing invalid about it.
> - **Break:** E2 reported `reserved=true`, but no row was ever inserted.
> - **Chain:** the model trusted the ID, the lookups failed, the run used up its steps.
> - **Confirm:** replay with a stand-in that really saves the row. E4 then finds it.
>
> **Why the history matters:** from the spans alone, E2 and E4 disagree, and either could be wrong. The independent check settles it.
>
> **Why not E4 or E9:** E4 truthfully reported a missing row. E9 is a budget doing its job.
>
> **Second broken rule:** at E7 the orchestrator should have stopped before E8. That is a real defect to fix, but it happened after the origin. The model also repeated an unchanged request, which wasted steps and did not create the missing row.

> [!question] Transfer: a clinic booking  
> A patient wrote: "Please move my Tuesday visit to Thursday at 14:00." She was moved to Thursday at **10:00** and received no confirmation.
>
> 
>
```text
R   agent.run                 ERROR
├─ T1 tool.get_message        OK     out: the patient's request
├─ (parallel)
│   ├─ T2 tool.get_insurance  ERROR  timeout (read only)
│   │  T3 tool.get_insurance  OK     retry succeeded
│   └─ T4 tool.list_slots     OK     out: S-20 = Thu 10:00, S-21 = Thu 14:00
├─ T5 model.call              OK     in: T1 and T4 results   out: book_slot("S-20")
├─ T6 gate.slot_is_free       OK
├─ T7 tool.book_slot          OK     booked S-20
├─ T8 tool.cancel_old_visit   OK
└─ T9 tool.send_confirmation  ERROR  "address rejected"
```
>
> **Rule given to the model:** book the slot matching the time the patient asked for.
>
> (a) Attribute the wrong time. (b) Is T2 involved? (c) Can you attribute the missing confirmation?

> [!check]- Answer & Why  
> **(a) Span T5, component: model.** The rule was clear, and its input held both the requested time (14:00) and the matching slot (S-21). It chose S-20. T7 and T8 carried that choice out. To confirm, replay with S-21 and check that the booking is correct. T6 is a missed barrier: it checked that the slot was free, not that it matched. One improvement is to make the model output `requested_time` before `slot_id`, then have code compare that time with the slot's time.
>
> **(b) No.** It was a read that was safely retried, and no bad value from it reached either symptom.
>
> **(c) Not yet.** This is a second symptom with its own path, and T9 being last does not connect it to the wrong time. The trace does not show which address was passed in. Compare it with the address on file. If they differ, find which component produced the change. If they match, check whether the stored address is wrong or the mail service rejected a good one; both of those are environment faults.
>
> **Why this case matters:** the model really was at fault for (a). The habit to build is not "never blame the model" but "blame whatever the evidence supports".

---

### Retention Anchors

**Decision triggers**

| When you see... | Ask... |
| --- | --- |
| A red span | Did it break a rule, or report or block something correctly? |
| All green, wrong result | Where does the bad value first appear? |
| A wrong model output | Did it actually receive what it needed, under a clear rule? |
| Two writes for one intent | Same key? Was there a lookup after the unknown outcome? |
| A value differs between two spans | What code sat between them? |
| Two spans disagree | What independent check can settle it? |

**Rules that always hold**

- Name a **span** and a **component** separately.
- No rule, no violation. No recorded value, no proof. No chain to the damage, no root cause.
- "Cannot attribute yet" is a valid finding when you say what data is missing.

**Common traps**

- Blaming the last red span, or the first red span, without checking its rule.
- Blaming the model by default, or excusing it by default.
- Stopping at the origin and leaving a missed barrier unfixed.
- Accepting an explanation because it sounds plausible.

**One sentence to keep:** *Follow the damage back, find the first broken rule, name who owns the break, and show the record that proves it.*
