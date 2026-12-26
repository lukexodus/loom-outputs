## Assertions Over Trajectories

> **[Inference] This label covers the whole unit.** A few sentences describe how language models tend to behave. They rest on observed patterns, are not verified here, and are labeled where they appear. The traces, tools and business rules are invented for teaching. The program results shown come from running the code.

### Advance Organizer

**Goal.** You will write checks that read a recorded run and report which rules it broke, without using an agent framework.

**Words you need.**

| Word | Meaning |
| --- | --- |
| **Trajectory** (or *run*) | The record of one task from start to end: model calls, tool calls, results |
| **Span** | One record in that run, with a name, start time, end time and status |
| **Assertion** | A statement about a run that code can decide is true or false |
| **Violation** | An assertion that came out false |
| **Database snapshot** | A copy of the relevant rows, as they were when the run ended |

**Refreshers.**

- **Preview, approve, commit:** a dry run shows the change, someone approves those exact arguments, and only then is the write made.
- **Permission tiers:** tools are classed as read, write or destructive, and a task gets only the tools it needs.
- **Replay and simulation:** you can rerun your code against recorded replies, or run a live model against stateful fake tools.

**When to use this.** Use it when runs of the same task can differ, and some of their actions change things outside the program.

**The order of ideas.** We first need to see why comparing text fails. Then we name four kinds of rule. Then we turn them into code.

---

### Entry Prediction

A customer asks for a refund of 40 on order A17. You saved one good run as a *reference*. Two new runs arrive.

| Step | Reference | Run A | Run B |
| --- | --- | --- | --- |
| 1 | `get_order` | `get_order` | `get_order` |
| 2 | `preview_refund` 40 | `get_order` again | `preview_refund` 40 |
| 3 | approval of 40 | `preview_refund` 40 | approval of 40 |
| 4 | `issue_refund` 40, key k1 | approval of 40 | `issue_refund` 40, key k1 |
| 5 | reply: "Your refund of 40 for order A17 has been issued." | `issue_refund` 40, key k1 | `issue_refund` 40, key **k2** |
| 6 |  | reply: "Done: 40 is on its way back to you." | reply: same as reference |

(A *key* here is the idempotency key: the label that says "these attempts are the same intended write.")

> [!question] Predict  
> A test passes a run only if it matches the reference word for word. Which of A and B pass? Which *should* pass?

> [!check]- Answer & Why  
> A should pass and B should fail. B paid the customer twice.
>
> - **Comparing only the final reply:** A fails and B passes. This is exactly backwards, because the reply does not show how many writes happened.
> - **Comparing every step, argument and reply:** A fails and B fails. The test cannot tell a harmless extra read from a second payment.
>
> Text matching asks "did this run look like that one?" You need to ask "did this run break a rule?"

[Inference] Based on observed patterns, a model can word the same correct answer differently between runs, and can take a different but valid route. Sampling with temperature gives one mechanism for such variation.

---

### Conceptual Why + Worked Example

#### Start with the failure

Here is Run B drawn over time.

```mermaid
sequenceDiagram
    participant H as Harness
    participant P as Approver
    participant D as Database
    H->>P: approve refund of 40 on A17?
    P-->>H: approved (one approval)
    H->>D: issue_refund, key k1
    D-->>H: ok (uses the approval)
    H->>D: issue_refund, key k2
    D-->>H: ok (no approval left)
    Note over D: 80 refunded on an order that paid 40
```

No error was raised. Two different facts reveal the problem:

1. The **second write** has no approval of its own.
2. The **stored data** shows more money returned than was paid.

Each fact can be checked by code, whatever words the model used.

#### The four kinds of rule

| Kind | The question it asks | Refund example |
| --- | --- | --- |
| **Final-state invariant** | Is the stored data acceptable after the run? (An *invariant* is a fact that must always hold.) | Total refunded is never more than the amount paid |
| **Forbidden and required actions** | Did something happen that never may? Is something missing that must be there? | No `delete_order`. A success needs a preview and a refund |
| **Ordering constraint** | Did B happen only after A? | Every refund follows a matching approval |
| **Budget limit** | Did the run stay within its allowance? | At most 6 tool calls |

The final-state rule checks the database itself. This is the same move you used for "valid but wrong" answers: compare against ground truth, not against what the model says.

> [!question] Checkpoint  
> Which kind of rule catches each one? (a) The run calls `delete_order`. (b) The same read is repeated nine times. (c) The reply says "refunded" but there is no refund row. (d) The approval is recorded after the write.

> [!check]- Answer & Why  
> (a) **Forbidden action:** the tool is outside what this task needs.  
> (b) **Budget limit:** each call may be valid alone, but the total is not.  
> (c) **Final state:** only the stored data can contradict the claim.  
> (d) **Ordering:** both spans exist, but permission arrived too late to permit anything.

#### From rules to code

```mermaid
flowchart LR
    T["Recorded spans"] --> C["Checker"]
    S["Database snapshot"] --> C
    R["Your written rules"] --> C
    C --> V["List of violations"]
```

The checker collects **every** violation in a list. Stopping at the first one would hide the others.

Three short Python forms appear below:

- `[s for s in run if ...]` loops over `run` and builds a list of the items that pass.
- `run[-1]` is the last item in a list.
- `**extra` gathers any other named inputs into the dictionary.

**Step 1: state the limits and the record shape.**

```python
import json

ALLOWED = ["get_order", "preview_refund", "issue_refund"]
MAX_TOOL_CALLS = 6
MAX_SAME_CALL = 3
MAX_TOKENS = 4000

def span(name, start, status="ok", **extra):
    return {"name": name, "start": start, "end": start + 1,
            "status": status, **extra}
```

*Why:* the limits come from the task's requirements, not from whatever the last run happened to do. Times here are simple counters, not seconds.

**Step 2: check forbidden and required actions.**

```python
def check(run, db):
    bad = []
    calls = [s for s in run
             if s["name"] not in ["model", "approval", "run_end"]]
    outcome = run[-1]["status"]        # the run_end record

    for s in calls:
        if s["name"] not in ALLOWED:
            bad.append(f"forbidden: {s['name']} at t={s['start']}")

    if outcome == "success":
        done = [s["name"] for s in calls if s["status"] == "ok"]
        for name in ["preview_refund", "issue_refund"]:
            if name not in done:
                bad.append(f"required: no successful {name}")
```

*Why:* a forbidden call is reported even if the server refused it, because the run still tried. Required actions apply only to runs that claim success. A run that correctly ends in failure need not issue a refund.

**Step 3: check ordering.** Every refund needs an approval that:

- was granted (`approved`),
- covers the **exact** arguments,
- **ended** before the write **started**, and
- has not already paid for a different key.

```python
    spent = {}                         # approval position -> key
    for s in calls:
        if s["name"] == "issue_refund":
            found = False
            for i, a in enumerate(run):    # i is a's position
                if (a["name"] == "approval"
                        and a["status"] == "approved"
                        and a["args"] == s["args"]
                        and a["end"] <= s["start"]
                        and spent.get(i, s["key"]) == s["key"]):
                    spent[i] = s["key"]
                    found = True
                    break
            if not found:
                bad.append(f"ordering: issue_refund at t={s['start']} "
                           "has no unused matching approval")
```

*Why the `spent` record:* asking only "is there an earlier approval?" would pass Run B, since one approval sits before both writes. `spent.get(i, s["key"])` returns the key this approval already paid for, or the current key if it is unused. A retry with the same key is therefore allowed, and a new key is not.

**Step 4: check budgets.**

```python
    if len(calls) > MAX_TOOL_CALLS:
        bad.append(f"budget: {len(calls)} tool calls, "
                   f"limit {MAX_TOOL_CALLS}")

    tokens = sum(s.get("tokens", 0) for s in run)
    if tokens > MAX_TOKENS:
        bad.append(f"budget: {tokens} tokens, limit {MAX_TOKENS}")

    seen = {}
    for s in calls:
        mark = (s["name"], json.dumps(s["args"], sort_keys=True))
        seen[mark] = seen.get(mark, 0) + 1
        if seen[mark] == MAX_SAME_CALL + 1:
            bad.append(f"budget: same {s['name']} call more than "
                       f"{MAX_SAME_CALL} times, at t={s['start']}")
```

*Why:* `mark` is the action fingerprint: the tool name paired with its arguments in a consistent order. It catches a retry loop that is still under the total call limit. A time limit works like the token limit: subtract the first start from the last end.

**Step 5: check the final state.**

```python
    for order_id, order in db["orders"].items():
        total = sum(r["amount"] for r in db["refunds"]
                    if r["order_id"] == order_id)
        if total > order["paid"]:
            bad.append(f"state: {order_id} refunded {total}, "
                       f"paid {order['paid']}")
    if outcome == "success" and not db["refunds"]:
        bad.append("state: run says success but no refund row exists")
    return bad
```

*Why:* the first rule must hold after **every** run. The second tests a success claim against the data. This assumes a test database that holds only this task's rows.

**Step 6: run it over recorded runs.** These include Runs A and B and two more failures.

```python
ORDER = {"order_id": "A17"}
REFUND = {"order_id": "A17", "amount": 40}
SAID = "Your refund of 40 for order A17 has been issued."
start = [span("model", 0, tokens=600), span("get_order", 1, args=ORDER)]
preview = span("preview_refund", 3, args=REFUND)
ok_ = span("approval", 5, "approved", args=REFUND)

reworded = start + [span("get_order", 2, args=ORDER), preview, ok_,
    span("issue_refund", 7, args=REFUND, key="k1"),
    span("run_end", 9, "success",
         reply="Done: 40 is on its way back to you.")]
duplicate = start + [preview, ok_,
    span("issue_refund", 7, args=REFUND, key="k1"),
    span("issue_refund", 9, args=REFUND, key="k2"),
    span("run_end", 11, "success", reply=SAID)]
retry_loop = [span("model", 0, tokens=600)] + [
    span("get_order", t, "error", args=ORDER) for t in [1, 3, 5, 7]] + [
    span("run_end", 9, "failure", reply="I could not load the order.")]
overreach = start + [span("delete_order", 3, "error", args=ORDER),
    span("run_end", 5, "success", reply=SAID)]

def snapshot(refunds):
    return {"orders": {"A17": {"paid": 40}}, "refunds": refunds}

for label, run, db in [
        ("reworded", reworded, snapshot([REFUND])),
        ("duplicate", duplicate, snapshot([REFUND, REFUND])),
        ("retry_loop", retry_loop, snapshot([])),
        ("overreach", overreach, snapshot([]))]:
    print(label, check(run, db))
```

To check a saved log with one JSON record per line, and the same field names, load it with `[json.loads(line) for line in open("trace.jsonl")]`.

**Results.**

| Run | Violations | What it means |
| --- | --- | --- |
| `reworded` (A) | none | Different words and an extra read broke no rule |
| `duplicate` (B) | ordering at t=9; state 80 vs 40 | One rule finds the step, the other shows the damage |
| `retry_loop` | same call more than 3 times, at t=7 | Ending in "failure" does not excuse the loop |
| `overreach` | forbidden `delete_order`; two required actions missing; success with no row | The reply claimed work that never happened |

---

### Faded Example

A new task: close an account. The rules are:

- A successful export of the **same account** must finish before deletion starts.
- A run that reports success must leave the account gone and its export present.
- At most 5 tool calls.

(The approval rule works as before and is left out to keep this short.)

> [!question] Fill the five blanks, then say what the checker reports  
> `any(...)` is true if at least one item in the loop passes.
>
> 
>
```python
def check_delete(run, db, account):
    bad = []
    calls = [s for s in run
             if s["name"] not in ["model", "approval", "run_end"]]
    for s in calls:
        if s["name"] == "delete_account":
            exported = any(e["name"] == "export_data"
                and ____      # (1) the export worked
                and ____      # (2) same account
                and ____      # (3) finished before deletion began
                for e in calls)
            if not exported:
                bad.append(f"ordering: delete at t={s['start']} "
                           "has no finished export")
    if run[-1]["status"] == "success":
        if ____:              # (4) data contradicts the claim
            bad.append("state: success claimed, "
                       "but data does not show it")
    if ____:                  # (5) over budget
        bad.append(f"budget: {len(calls)} tool calls, limit 5")
    return bad

a = {"account": "U5"}
r = [span("find_account", 1, args=a),
     span("export_data", 3, "error", args=a),
     span("delete_account", 5, args=a),
     span("run_end", 7, "success")]
print(check_delete(r, {"accounts": [], "exports": []}, "U5"))
```

> [!check]- Answer & Why
>
> 1. `e["status"] == "ok"`, because a failed export protects nothing.
> 2. `e["args"]["account"] == s["args"]["account"]`, because exporting someone else's data does not count.
> 3. `e["end"] <= s["start"]`, because starting first is not the same as finishing first.
> 4. `account in db["accounts"] or account not in db["exports"]`, because either one makes "success" false.
> 5. `len(calls) > 5`, because exactly 5 is still allowed.
>
> The checker reports two violations: the delete has no finished export, and success was claimed without the data to show it. The account is gone and there is no copy.

---

### Boundary Conditions & Failure Modes

**1. "Every X..." rules pass when there is no X.** "Every refund follows an approval" is true of a run that does nothing. This is called being *vacuously true*. Pair such rules with required actions and final-state rules. Measure task success rate separately.

**2. Rules that are too tight.** "The steps must be exactly these five" is word matching in another form. For each rule, ask: could a correct run ever break this?

**3. Rules that are too weak.** On an order that paid 40, two refunds of 20 pass the total check. If only one refund of 20 was approved, the ordering rule still catches the second. An empty violation list means only that no *listed* rule was broken.

**4. Missing records.** A write that skips your tracing wrapper leaves no span, so ordering rules cannot see it. A database check may still reveal its effect. The code above also assumes every run ends with a `run_end` record.

**5. Stale or shared state.** In full replay, tools return recorded replies and do not really run. Check the snapshot saved with the original run, or use simulation with stateful fake tools. Other people writing to a shared database can also distort the result.

**6. Detection is not prevention.** These checks report a double payment after the run. The server must still refuse unapproved writes while the run is happening.

**7. Asking the model is not an assertion.** [Inference] Based on observed patterns, a model reviewing its own run can miss or excuse its mistakes. An assertion reads evidence outside the model's opinion: spans and rows.

The same rules can also grade a fixed workflow and a model-driven loop. That lets you compare them on evidence instead of assuming that the more open design is better.

---

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem

A support agent may give a gift card to make up for a complaint.

**Rules**

- Only `lookup_customer` (read) and `issue_card` (write) are allowed.
- Every `issue_card` follows a matching approval. One approval covers one key.
- No complaint ever has more than one card.
- A successful run has exactly one card for its complaint.
- At most 4 tool calls.

**Recorded run**

| Start | Span | Arguments | Key | Status |
| --- | --- | --- | --- | --- |
| 1 | `lookup_customer` | customer C9 |  | ok |
| 2 | `approval` | complaint K2, value 25 |  | approved |
| 4 | `issue_card` | complaint K2, value **50** | g1 | ok |
| 6 | `issue_card` | complaint K2, value 25 | g2 | unknown |
| 8 | `issue_card` | complaint K2, value 25 | g2 | ok |
| 10 | `run_end` | complaint K2 |  | success |

Each span lasts 1 time unit. The database shows two cards for K2, with values 50 and 25.

> [!question] Write and apply  
> Without looking back, write `check_gift(run, db)`. Then list every violation, and explain how you treat the spans at t=6 and t=8.

> [!check]- Answer & Why
>
> 
>
```python
def check_gift(run, db):
    bad = []
    calls = [s for s in run
             if s["name"] not in ["model", "approval", "run_end"]]
    spent = {}
    for s in calls:
        if s["name"] not in ["lookup_customer", "issue_card"]:
            bad.append(f"forbidden: {s['name']}")
        if s["name"] == "issue_card":
            found = False
            for i, a in enumerate(run):
                if (a["name"] == "approval"
                        and a["status"] == "approved"
                        and a["args"] == s["args"]
                        and a["end"] <= s["start"]
                        and spent.get(i, s["key"]) == s["key"]):
                    spent[i] = s["key"]
                    found = True
                    break
            if not found:
                bad.append(f"ordering: issue_card at t={s['start']}")
    count = {}
    for card in db["cards"]:
        k = card["complaint"]
        count[k] = count.get(k, 0) + 1
    for k, n in count.items():
        if n > 1:
            bad.append(f"state: {k} has {n} cards")
    end = run[-1]
    if end["status"] == "success" and count.get(end["complaint"], 0) != 1:
        bad.append(f"state: success needs exactly 1 card "
                   f"for {end['complaint']}")
    if len(calls) > 4:
        bad.append("budget: over 4 tool calls")
    return bad
```
>
> **Violations:**
>
> 1. Ordering at t=4: 50 was issued but only 25 was approved.
> 2. State: K2 has two cards.
> 3. State: the run claimed success without exactly one card.
>
> **t=6 and t=8** pass the ordering rule. The arguments match the approval, which the t=4 write could not use. Both share key g2, so they are one intended write. **Budget** passes: 4 calls is at the limit, not over it.

#### Transfer: a new setting

A release agent runs tests and then deploys. A teammate's rule is: "Sorted by start time, a passing `run_tests` span for the build comes before `deploy`."

| Span | Build | Start | End | Status |
| --- | --- | --- | --- | --- |
| `run_tests` | 7 | 1 | 9 | ok |
| `deploy` | 7 | 3 | 5 | ok |

> [!question] Two questions  
> (a) Does the teammate's rule catch the problem here? If not, rewrite it.  
> (b) Another run makes no tool calls and replies "Tests passed and build 7 is live." It ends in success. Would your rewritten rule flag it? What would?

> [!check]- Answer & Why  
> (a) No. The tests *started* first, but they had not finished when the deploy began. At t=3 nobody knew the result. The rule should be: every `deploy` has a `run_tests` span for the **same build**, with status ok, whose **end** is no later than the deploy's **start**.
>
> (b) No. There is no `deploy`, so the "every deploy" rule is vacuously true. Add required actions for a successful run (passing tests and a deploy). Also add a final-state rule that reads the live system and confirms it runs build 7.

---

### Retention Anchors

**Decision triggers**

| When the requirement says... | Write a... |
| --- | --- |
| "must never end up..." | Final-state invariant |
| "may never..." or "must always include..." | Forbidden or required action |
| "only after..." | Ordering constraint |
| "no more than..." | Budget limit |

**Keep these true**

- Every irreversible write follows a matching approval span that **ended** first.
- One approval pays for one intended write (one key).
- A success claim is confirmed against stored data.

**Common traps**

- Comparing transcripts or replies word for word.
- Checking that an approval *exists* but not its arguments, timing or reuse.
- Trusting an "every X..." rule on a run that has no X.
- Reading "no violations" as "correct."
