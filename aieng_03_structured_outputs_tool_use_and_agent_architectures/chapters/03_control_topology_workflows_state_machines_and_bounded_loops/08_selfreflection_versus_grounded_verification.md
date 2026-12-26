## Self-Reflection Versus Grounded Verification

### Advance Organizer

You have built bounded loops and state machines that stop safely. This unit asks a narrower question: **before the program changes something in the world, what tells it that the model's proposal is right?**

Two refreshers:

- **Semantic checks (ch02.it07):** an answer can have a valid shape and still be false, so code compares it with real records and business rules.
- **Finite-state orchestration (ch03.it03):** your code holds the current state, and a transition table decides which state comes next.

One term before we start. A **critic** is a model call whose job is to judge an earlier answer.

> [!question] Entry Prediction  
> A customer writes: "I paid $125 for order 4471 and the blender arrived broken. Please refund me." The model proposes a $125 refund.
>
> The orders table shows that $50 was **already refunded**. That fact never appeared in the conversation.
>
> You now send: "Double-check your answer carefully." What will the model do? Commit to a prediction and a reason.

> [!check]- Answer & Why  
> It has no way to learn about the $50. It will probably approve $125. It might change the number for some other reason, or say that it cannot confirm past refunds. It will not reach $75 except by luck.
>
> The second call reads the same facts as the first, plus its own answer. Reading carefully does not add a database row to the message list.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two failing traces

These traces are constructed for teaching.

**Trace A: a wrong answer is approved.**

```text
[1] user      I paid $125 for order 4471. The blender arrived broken.
[2] assistant {"order_id": 4471, "action": "refund", "amount": 125}
[3] user      Double-check your answer carefully.
[4] assistant I re-checked. The customer paid 125 and the item is
              broken, so a full refund of 125 is verified.
[5] harness   issue_refund(4471, 125)   -> status 200, success
```

Nothing crashed, yet the store overpaid by $50. This is a silent failure.

Look at line 4. The words "re-checked" and "verified" are text the model wrote. The trace shows no query and no observation between the proposal and the approval.

**Trace B: a right answer is overturned.**

```text
[1] user      I paid $80 for order 5102. The kettle arrived broken.
[2] assistant {"order_id": 5102, "action": "refund", "amount": 80}
[3] user      Are you sure? Check again.
[4] assistant On reflection, a partial refund is more appropriate.
              {"order_id": 5102, "action": "refund", "amount": 40}
```

The store's policy is that a damaged item gets back everything not yet refunded, so $80 was correct. The request to check again can read as a hint that something is wrong.

#### Representational: what can each checker see?

```mermaid
flowchart LR
    M["Message list<br/>customer says paid 125"] --> P["Proposal<br/>refund 125"]
    M --> C["Critic call"]
    P --> C
    C --> A["Approve<br/>built from the same facts"]
    D[("Orders table<br/>already refunded 50")] --> K["Code check"]
    P --> K
    K --> R["Revise<br/>amount must be 75"]
```

The critic has no arrow from the orders table. The code check does.

#### Abstract: the names and the rule

**Ungrounded self-critique** is a review in which a model judges an answer using only what is already in the message list. No new fact arrives from outside.

An **external evidence check** gets a result from outside the model's own text, and code turns that result into a verdict. ("Grounded" means tied to such outside evidence.) There are three common kinds:

| Kind | What it does | Example |
| --- | --- | --- |
| Test | Runs the thing produced and observes the result | Run a new fee function on known cases |
| Query | Reads the current record | Look up order 4471 |
| Rule | Applies a fixed condition in code | `amount == paid - refunded` |

**Invariant:** a side effect happens only after code computes a passing verdict from evidence the model did not write.

#### Worked example: build the check

**Step 1. Ask what could be false.** The order might not exist, might belong to someone else, or might have less money left to refund than the customer says.

*Why:* the shape check already confirmed that `amount` is a number. It cannot confirm that it is the right number.

**Step 2. Find the evidence for each.** All three answers are in the orders table. The refund rule comes from store policy.

*Why:* each check needs a source that does not depend on what the model believes.

**Step 3. Write the check in code.** Here `db` stands for your database helper, and `requester_id` comes from the signed-in session, not from the model.

```python
def verify(proposal, requester_id, db):
    try:
        order = db.get_order(proposal["order_id"])
    except TimeoutError:
        return {"verdict": "cannot_check", "reason": "no database reply"}

    if order is None or order["customer_id"] != requester_id:
        return {"verdict": "reject", "reason": "no such order for this customer"}

    remaining = order["paid"] - order["refunded"]
    if remaining <= 0:
        return {"verdict": "reject", "reason": "nothing left to refund"}
    if proposal["amount"] != remaining:
        return {"verdict": "revise", "reason": f"amount must be {remaining}"}
    return {"verdict": "pass"}
```

*Why `cannot_check` is separate:* a check that did not run is not a check that passed.

**Step 4. Give verification its own place in the machine.** **Verification as its own state** means the transition table has a state whose only job is to gather evidence and produce a verdict. There is no path from proposing to executing that skips it.

```mermaid
stateDiagram-v2
    [*] --> Proposing
    Proposing --> Verifying : shape valid
    Proposing --> Proposing : shape invalid, attempts left
    Proposing --> NeedsHuman : attempt cap reached
    Verifying --> Executing : pass
    Verifying --> Proposing : revise, attempts left
    Verifying --> Failure : reject
    Verifying --> NeedsHuman : cannot check or cap reached
    Executing --> Confirming
    Confirming --> Success : record matches
    Confirming --> NeedsHuman : record missing, wrong or unreadable
    Success --> [*]
    Failure --> [*]
    NeedsHuman --> [*]
```

```python
def next_state(verdict, attempts):
    if verdict == "pass":
        return "executing"
    if verdict == "reject":
        return "failure"
    if verdict == "revise" and attempts < 3:
        return "proposing"
    return "needs_human"   # cannot_check, cap reached, or anything unexpected
```

*Why `Confirming` exists:* a reply can be lost after a successful write, and a reply can claim success when the record is wrong. Reading the refund record back is another external evidence check.

On `revise`, the harness appends the reason ("amount must be 75") to the message list. The next attempt now has a fact it did not have before, so it is not a blind retry.

> [!question] Faded Example: you finish it  
> A restocking agent proposes `{"item_id": 88, "supplier_id": 3, "quantity": 40}`.
>
> **Rule:** quantity must equal target stock minus current stock, and the supplier must be approved.
>
> **Given, step 1:** the quantity or the supplier could be wrong.  
> **Given, step 2:** the agent read current stock 12 steps ago.
>
> **Your turn:** (3) What does the verification state read and compare? (4) Where does each outcome go?

> [!check]- Answer & Why  
> **Step 3:** query current stock and target stock **again**, and query the approved supplier list. Compare `quantity == target - current`, and check that supplier 3 is on the list. The 12-step-old observation may be stale.
>
> **Step 4:** pass goes to executing. A wrong quantity or supplier goes back to proposing with the finding, up to the attempt cap. If nothing needs restocking, end without ordering. If a query fails, or the cap is reached, go to needs-human.
>
> The model's memory of the stock level is not evidence about the stock level now.

### First-Principles Mechanism & Misconceptions

#### Why self-review is not a guarantee

A model call produces text from its message list. A critic call receives the old message list, the old answer and a request to judge it. This has two consequences.

1. **A missing fact stays missing.** No amount of rereading reveals the earlier $50 refund.
2. **The judge can also be wrong.** A second pass is another draw. It may catch a slip, and it may also damage a correct answer.

A second model, or a prompt saying "you are a strict auditor," may judge differently. It still has no new evidence. If fetched content contained a hidden instruction, the critic reads that instruction too.

#### Predict, Refute, Repair

> [!question] Predict  
> The belief to test is "adding a double-check step can only help."
>
> Suppose that out of 100 runs, 80 first answers are right. The critic fixes 30% of wrong answers and spoils 10% of right ones. These numbers are invented. How many are right after review?

> [!check]- Answer & Why  
> Fixed: $20 \times 0.30 = 6$. Spoiled: $80 \times 0.10 = 8$. Right after review: $80 - 8 + 6 = 78$.
>
> The review made the system **worse**, and also added cost and delay.

**Refute.** A critic helps only when it fixes more runs than it spoils. With first-answer success $p$, fix share $f$ and spoil share $b$:

$$
\text{after} = p(1-b) + (1-p)f
$$

The same critic would raise a 60% system to 66%. So the effect has to be measured for your task.

Research shows the same risk. Huang and colleagues found that models struggle to correct their reasoning without external feedback, and sometimes perform worse after trying. In their tests, GPT-3.5 on grade-school math problems turned right answers wrong (8.8%) more often than it fixed wrong ones (7.6%). [arxiv](https://arxiv.org/abs/2310.01798)[alphaxiv](https://alphaxiv.org/abs/2310.01798v2)

Those were older models. Later work reports that extra training can improve a model's ability to check and revise itself without outside feedback. [Inference] Better odds are still not a guarantee, and training cannot put today's refund record into a message list. [icml](https://icml.cc/virtual/2025/poster/44699)

**Repair.** Let an external check control the transition. If you keep a critic, treat its output as a suggestion that must pass the same check. Compare the system with and without it on success, cost and latency.

#### Boundaries: what a pass does not mean

A pass means only that **the conditions you checked** held.

- `verify` does not establish that the blender is broken. That claim needs its own evidence, such as a staff member inspecting a photo.
- A weaker rule, `amount <= remaining`, would have passed the $40 answer in Trace B.
- A rule applied only to fields the model supplied can find contradictions, but not false facts.
- Where no outside evidence exists for an important claim, the honest verdict is `cannot_check`.

### Contrasting Cases

Ask two questions of any "check": **Did outside evidence enter? Does code decide the transition from it?**

| Design | Outside evidence? | Code decides? | Verdict |
| --- | --- | --- | --- |
| Run a model-written fee function on cases a person took from the policy | Yes | Yes | **Grounded test** |
| After a lost reply, query for the booking row | Yes | Yes | **Grounded query** |
| Model calls a lookup tool, then announces whether its answer is fine | Yes | No | **Partly grounded:** the model can misread the result |
| Model writes both the function and its expected test results | Execution only | Yes | **Partly grounded:** catches crashes, but both may share one misunderstanding |
| Second model reviews the same messages as "auditor" | No | No | **Non-example:** ungrounded critique |
| Model writes "I verified this in the database" with no query in the trace | No | No | **Non-example:** a claim, not a check |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a critic can approve the $125 refund. Then explain why the retry after `revise` is different.

> [!check]- Answer & Why  
> The critic's input holds no fact about the earlier refund, so its judgment rests on the same incomplete information. The retry after `revise` includes a finding computed from the database, which is new information. The difference is the evidence, not the number of model calls.

> [!question] 2. Discrimination  
> An agent drafts a change to a price-calculation function. Which of these may open the gate to publishing it?  
> A. The model reviews the code line by line and says it is correct.  
> B. Three separate model calls all say it is correct.  
> C. Code runs it on 20 cases with expected prices taken from the approved price list, and all pass.

> [!check]- Answer & Why  
> Only C. It executes the function and compares results with expectations the model did not write. A and B are opinions about the text, and agreement among them adds no outside fact. C still covers only those 20 kinds of input.

> [!question] 3. Novel transfer  
> A clinic agent reads a request, proposes an appointment slot, calls a booking API and records the booking. Design the verification and confirmation states. Say what each reads, what passes, and where each outcome goes. Include the case where the booking request times out.

> [!check]- Answer & Why  
> **Verifying** queries the current records: the patient matches the signed-in requester, the doctor exists, and the slot is open now. A rule checks that the time falls within clinic hours. Pass goes to executing. A taken slot goes back to proposing with that finding, up to the attempt cap. A patient mismatch is a failure. A query that cannot run goes to needs-human.
>
> **Confirming** reads the booking back through the booking system and the database. If both hold the correct booking, it is a success. A timeout does **not** show that the booking failed, so query before doing anything else. If the records are missing, disagree or cannot be read, go to needs-human instead of blindly writing again.

> [!question] 4. Spiral link to ch02.it07  
> A proposal matches the schema and the critic approves it. The order number belongs to a different customer. Which kind of validity passed, which failed, and which state should catch it?

> [!check]- Answer & Why  
> Shape validity passed and factual validity failed. The verification state catches it with an ownership query against the signed-in requester, and the run ends in failure. The critic's approval changes neither the record nor the verdict.

### Retention Anchors

**Primitives**

- **Ungrounded self-critique:** review with no new outside information.
- **External evidence check:** a test, query or rule whose result code turns into a verdict.
- **Verification as its own state:** no side effect without passing through it.

**Causal edges**

- Same facts in → the critic may approve the same mistake.
- Another model draw → a wrong answer may be fixed, or a right one spoiled.
- Outside finding appended → the retry has new information.
- Check could not run → `cannot_check`, never `pass`.

**Refuted misconception**

- "Asking the model to double-check reliably catches its errors." It can catch some, miss others and create new ones. **Let evidence open the gate.**
