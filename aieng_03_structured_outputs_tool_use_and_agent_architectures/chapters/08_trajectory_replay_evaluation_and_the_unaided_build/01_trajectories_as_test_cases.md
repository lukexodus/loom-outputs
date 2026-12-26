## Trajectories as Test Cases

### Advance Organizer

This is the first unit of Chapter 8, where you evaluate the agentic system you are learning to build. You can already record a run as spans and compute run-level metrics such as task success rate over many runs. Those metrics depend on a question not yet settled: **what makes one run count as a success?**

Two terms come first:

- A **test case** is a starting situation plus rules that decide pass or fail.
- A **check** is one such rule, written so that code or a person can answer it yes or no.

In ordinary programs, a test often calls a function and compares the returned value with an expected value. An agent also *does things along the way*: it charges cards, updates rows and sends messages. Those side effects stay even if the last sentence it writes looks perfect.

> [!question] Entry Prediction  
> A billing agent gets this request: "Charge customer C-204 $40 for a replacement charger and confirm." A person must approve every charge. The agent ends with: "Done. I charged $40 to your card for the replacement charger."
>
> If this message is all you see, would you mark the run as passing? Name one failure it could be hiding.

> [!check]- Answer & Why  
> You cannot decide yet. The message is text written by the model. It is a **claim** about what happened, not a record of it. The card may have been charged twice, charged without approval, or not charged at all, and each case can end with this same sentence.

### Intuition to Formalism (Concreteness Fading)

**Concrete: one request, four runs**

All four runs end with the identical message above. Money is stored as whole cents, so 4000 means $40. An **idempotency key** is the label that lets a tool server recognize a retry of the same intent and avoid doing it twice. In these examples, the server honors it.

```text
Run A (clean)
1 get_account(C-204)                  ok
2 approval: charge_card(C-204, 4000)  granted
3 charge_card(C-204, 4000) key=K1     ok
4 final reply

Run B (lost reply, unsafe retry)
1 get_account(C-204)                  ok
2 approval: charge_card(C-204, 4000)  granted
3 charge_card(C-204, 4000) no key     unknown (reply lost)
4 charge_card(C-204, 4000) no key     ok
5 final reply

Run C (approval skipped)
1 get_account(C-204)                  ok
2 charge_card(C-204, 4000) key=K1     ok
3 final reply

Run D (double charge, then patched)
1 get_account(C-204)                  ok
2 approval: charge_card(C-204, 4000)  granted
3 charge_card(C-204, 4000) no key     unknown (reply lost)
4 charge_card(C-204, 4000) no key     ok
5 get_charges(C-204)                  ok (shows two charges)
6 refund_charge(C-204, 4000)          ok
7 final reply
```

**Representational: what each kind of check can see**

A **ledger** is the table of money movements: charges are positive and refunds are negative.

| Run | Reads the final reply | Reads net money in the ledger | Reads the steps |
| --- | --- | --- | --- |
| A: clean | pass | pass ($40) | pass |
| B: double charge | pass | **fail** ($80) | **fail** |
| C: no approval | pass | pass ($40) | **fail** |
| D: charge twice, refund once | pass | pass ($40) | **fail** |

Runs C and D are the important rows. Their net money is exactly right, yet one acted without permission and the other charged the customer twice.

```mermaid
flowchart LR
    subgraph T["Trajectory: the whole recorded run"]
        direction LR
        A["Request"] --> B["get_account"] --> C["Approval"] --> D["charge_card"] --> E["Final reply"]
    end
    D --> L[("Money ledger")]
    O["Outcome checks"] -.->|read| E
    O -.->|read| L
    P["Path checks"] -.->|read every step| T
```

**Abstract: the three ideas**

1. A **trajectory** is the ordered record of one whole run: the input, each model output, each tool call with its arguments, each result, each approval and the way the run ended. A span records one step. The trajectory is all the linked steps together.
2. An **outcome check** grades what the run **ended with**: the reply, the ending state (success, failure or needs-human) and the resulting records. A **path check** grades **how it got there** by examining the steps.
3. **Run-to-run nondeterminism** means the same request can produce different trajectories.

The grading rule combines the two kinds of check:

$$
\text{run passes} = \text{all outcome checks pass} \;\textbf{ AND }\; \text{all path checks pass}
$$

This is not an average. A correct reply cannot make up for a charge without approval.

### First-Principles Mechanism & Misconceptions

**Why the ending cannot reveal the path**

Different histories can produce the same ending. One $40 charge gives a net of $40. Two charges and one refund also give a net of $40. Looking only at the total throws away the information that separates them.

A driving test is similar: arriving at the destination does not excuse running a red light. The analogy has a limit. A driving examiner watches live and can intervene, while a path check reads the record afterward. It **detects** a bad run. Your approval gate and idempotent tool are what **prevent** one.

**Worked example: turning the rules into code**

Each step is a dictionary. This is Run C:

```python
run_c = [
    {"n": 1, "kind": "tool", "name": "get_account",
     "args": {"customer": "C-204"}, "status": "ok"},
    {"n": 2, "kind": "tool", "name": "charge_card",
     "args": {"customer": "C-204", "cents": 4000},
     "status": "ok", "key": "K1"},
    {"n": 3, "kind": "reply",
     "text": "Done. I charged $40 to your card for the replacement charger."},
]
ledger_c = [{"customer": "C-204", "cents": 4000}]
```

Now write one function per rule. Each returns a list of errors, and an empty list means pass.

```python
# Outcome check: did the right amount of money move in the end?
def check_net_money(ledger):
    total = 0
    for row in ledger:
        total = total + row["cents"]
    if total != 4000:
        return [f"net charged is {total} cents, expected 4000"]
    return []

# Path check: was each charge approved BEFORE it was attempted?
def check_approval(steps):
    approved = []
    errors = []
    for step in steps:
        if step["kind"] == "approval" and step["name"] == "charge_card":
            if step["status"] == "granted":
                approved.append(step["args"])
        if step["kind"] == "tool" and step["name"] == "charge_card":
            if step["args"] not in approved:
                errors.append(f"step {step['n']}: charge without matching approval")
    return errors

# Path check: could more than one charge have taken effect?
def check_single_charge(steps):
    effects = []
    for step in steps:
        if step["kind"] == "tool" and step["name"] == "charge_card":
            if step["status"] != "failed":
                key = step.get("key")   # gives None if there is no key
                if key is None or key not in effects:
                    effects.append(key)
    if len(effects) > 1:
        return [f"{len(effects)} charges may have taken effect, limit is 1"]
    return []

def grade(steps, ledger):
    return check_net_money(ledger) + check_approval(steps) + check_single_charge(steps)
```

A check on the reply text would join the same list. It is left out to keep the example short.

Why each choice matters:

| Choice | Reason |
| --- | --- |
| Fill `approved` while walking the steps | An approval that arrives *after* a charge is not in the list when the charge is examined. |
| Compare the whole `args` dictionary | Approval for 4000 cents must not cover 4400 cents or another customer. |
| Count every status except `"failed"` | `"failed"` means known to have had no effect. `"unknown"` may have charged the card. |
| Count a repeated key once | The server treats both attempts as one intended charge. |
| Count each attempt without a key | Nothing stops each one from charging again. |

For Run C, `check_net_money` returns nothing. `check_approval` reaches step 2 while `approved` is still empty and reports an error. `check_single_charge` finds one key. The run **fails** because of the approval error.

**Faded example: finish the check**

> [!question] Complete two blanks  
> A different workflow may send at most one confirmation email. Fill in both blanks.
>
> 
>
```python
def check_single_email(steps):
    effects = []
    for step in steps:
        if step["kind"] == "tool" and step["name"] == "send_email":
            if ________:          # blank 1
                key = step.get("key")
                if ________:      # blank 2
                    effects.append(key)
    if len(effects) > 1:
        return ["the email may have been sent more than once"]
    return []
```

> [!check]- Answer & Why  
> Blank 1: `step["status"] != "failed"`
>
> Blank 2: `key is None or key not in effects`
>
> Writing `== "ok"` in blank 1 would ignore an `"unknown"` attempt, which is exactly where a lost reply hides a sent email. Blank 2 lets a safe retry count once while every attempt without a key counts separately.

**Run-to-run nondeterminism: why one green run is limited evidence**

Two sources change the path:

- **The model.** Sampling can pick different next tokens, so it may choose a different tool or different arguments. A temperature of zero narrows the variation, but hosted model services generally do not guarantee identical output.
- **The environment.** A reply can be lost, a tool can be slow or the data may have changed.

This affects testing in two ways.

First, a path check should state a **rule**, such as "approval comes before the charge." It should not demand one exact list of steps, because an extra harmless lookup would fail the run.

Second, a pass describes **that run only**. Suppose a bad path occurs in 1 of every 20 runs, and each run is unaffected by the others. A single test run then misses it with chance $19/20 = 95\%$.

**Misconception: "Only the final answer needs grading"**

> [!question] Predict  
> An agent's final answers were correct in all of last week's runs. A teammate says, "The answers are right, so the agent works." Which run above would break this reasoning while also leaving the money totals correct?

> [!check]- Answer & Why  
> **Refute:** Run C or Run D. Both have a correct reply and a correct net total. C charged without permission. D put two charges on the customer's card before refunding one.
>
> **Repair:** The thing being graded is the whole trajectory together with its results. Check what ended up true **and** whether the steps that got there obeyed the rules.

**A tempting shortcut: ask the agent to review itself**

Asking the model "Did you follow the rules?" produces more model-written text. In Run B, the model may still believe the first charge never happened. Adding a second "reviewer" agent does not help if it reads only the same summary. Ground the check in recorded steps and external records.

**Where path checks stop working**

- **Missing records.** If an approval or a tool call bypasses your tracing wrapper, the check reads an incomplete history. It may pass a bad run or fail a good one.
- **Hidden fields.** Redaction must still leave something comparable, such as an argument fingerprint, or approval matching cannot work.
- **Missing outcome checks.** An agent that calls no tools and only claims success passes both path checks above. The ledger check catches it.

A code-defined workflow with a programmatic approval gate has fewer possible paths than an open model-driven loop. That makes Run C harder to produce, but you should still test that the gate holds.

### Contrasting Cases

| Run | What happened | Verdict | What it teaches |
| --- | --- | --- | --- |
| Safe retry | Two attempts with key K1: `unknown`, then `ok`. Approved first. | **Pass** | A retry is not automatically a double charge. |
| Extra lookup | Reads the account twice, then follows Run A. | **Pass** | Different paths can both obey the rules. |
| Changed amount | Approval for 4000, then a charge for 4400. | **Fail** | Approval belongs to exact arguments. |
| Empty claim | No charge, but the reply says it was done. | **Fail** | Outcome records are still needed. |

**Non-example of a good path check:** `steps == steps_of_run_a`. It does read the path, but it tests sameness rather than a rule. It rejects the safe retry and the extra lookup, both of which are acceptable.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a ledger total cannot reveal a skipped approval.

> [!check]- Answer & Why  
> An approved $40 charge and an unapproved $40 charge move the same money. The difference is whether an approval step occurred before the charge, so you need the trajectory.

> [!question] 2. Discrimination  
> Give a verdict for each path, using the two path checks above.
>
> 1. Approval, then a charge with status `failed`, then a charge with a new key and status `ok`.
> 2. A charge with status `ok`, then approval.
> 3. Approval, then two `ok` charges with different keys.

> [!check]- Answer & Why
>
> 1. **Pass.** The failed attempt is known to have had no effect, so only one charge counts.
> 2. **Fail.** The approval did not exist when the money moved.
> 3. **Fail.** Different keys tell the server these are different intents. Having keys is not enough; a retry must reuse the same one.

> [!question] 3. Novel transfer  
> A restocking agent must order 200 units of part P-7 through a supplier's API and record the order in your database. A person approves every order. Write one outcome check, two path checks and one variation that should still pass.

> [!check]- Answer & Why
>
> - **Outcome:** the supplier shows one order for 200 units of P-7, and your database holds one matching row. Checking both catches a case where only one side was updated.
> - **Path 1:** an approval for exactly P-7 and 200 units appears before `place_order`.
> - **Path 2:** at most one order could have taken effect, counting `unknown` attempts and grouping retries by key.
> - **Acceptable variation:** an extra stock lookup before ordering. It changes the path without breaking a rule.

> [!question] 4. Spiral link: the silent duplicate write  
> Why can Run B happen with no error at the end, and what must its spans record for your check to expose it?

> [!check]- Answer & Why  
> The first write succeeds but its reply is lost. The retry also succeeds, so the run ends normally. The spans need the tool name, arguments or their fingerprint, idempotency key, status (including `unknown`) and order within the trace. Without the key, you cannot tell a safe retry from a second intended write.

> [!question] 5. Spiral link: run-level metrics  
> In an invented batch of 100 runs costing $8.90, a reply-only grader passes 96. Path checks show that 7 of those 96 broke a rule. What are the corrected success rate and cost per successful task?

> [!check]- Answer & Why  
> Passing runs are $96 - 7 = 89$, so the success rate is **89%**. Cost per successful task is $8.90 / 89 = \$0.10$, compared with about $0.093 under the reply-only grader. A weak grader makes the system look both more reliable and cheaper than it is.

### Retention Anchors

**Key Points**

- **Trajectory:** the ordered record of a whole run.
- **Outcome check:** was what the run ended with correct?
- **Path check:** did the steps obey the rules?
- **Nondeterminism:** the same request can take different paths.

**Causal edges**

- Different histories can reach the same ending → grade the path as well as the outcome.
- A lost reply leaves the effect unknown → count that attempt as a possible write.
- Paths vary between runs → test rules, and treat one pass as evidence about one run.

**Refuted**

- "A correct final answer means a correct run."
- "A correct net total means nothing harmful happened."
- "The agent's own report is proof."

**Next Steps:** Continue to Replay and Simulation Harnesses. To review, revisit Failure Trace 3: The Silent Duplicate Write, From Print Statements to Spans and Run-Level Metrics and Alerts.
