## The harness core: dataset in, results out

### Advance Organizer

**Goal.** Write a small program that reads your test cases, runs your application on each one, applies the right checks, and saves what happened. Before you run it, you should be able to say what the results file will contain.

This program is called an evaluation **harness**. The loop inside it that works through the cases is the **runner**.

**What you bring:**

- **Test case:** one line in a versioned JSONL file (one JSON object per line) holding an ID, an input, context, slice tags, and what counts as acceptable.
- **Structure checks:** code that parses a reply and tests its fields, types, and business rules.
- **One model call:** you send a request and get a raw reply, and because of sampling, a rerun may give a different one.

**When to use this procedure:** you have test cases and checks, and you want to run all of them the same way every time the application changes.

In your first batch loop, you walked a list of replies and increased a counter. This runner is the same loop, but it keeps a full record for each case instead of only a count.

> [!question] Entry Prediction  
> A refund-support bot was tested on 50 cases. The only log kept is a CSV file. Here are four of its rows:
>
> 
>
```text
case_id,result
c01,FAIL
c02,pass
c03,
c07,fail
```
>
> Last week, with the old prompt, 41 of 50 passed (82%). This week, with a new prompt, 43 of 50 passed (86%).
>
> Your team lead asks: "Did refund cases get worse? And what did the bot say in c07?" Predict which question you can answer.

> [!check]- Answer & Why  
> **Neither.** The log has no slice column and no replies. The blank on `c03` could mean a failure, a skipped case, or a logging bug.
>
> Rerunning `c07` does not recover the old reply, because sampling can produce a different one.
>
> The higher total can also hide damage. These numbers are consistent with the two scores:
>
| Slice | Old prompt | New prompt |
| --- | --- | --- |
| Refund | 9/10 (90%) | 6/10 (60%) |
| Everything else | 32/40 (80%) | 37/40 (92.5%) |
| **Overall** | **41/50 (82%)** | **43/50 (86%)** |
>
> Overall went up 4 points while refunds fell 30 points. Ten cases is a small sample, so this is a reason to read those replies, not proof of the size of the drop. You can only read them if you saved them.

**Saving only the final score is not enough.** A score tells you *how many*. It cannot tell you *which cases*, *what the application said*, or *why a check rejected it*.

---

### Conceptual Why + Worked Example

#### Start from the failures

Here are two raw traces from the refund bot. The bot is supposed to answer with JSON containing `category` and `reply`, and it can call a tool named `issue_refund`.

```text
TRACE c01
input:      I was charged twice for order A-1042. Refund one.
raw output: Sure! I've refunded the duplicate charge.
tool calls: (none)

TRACE c03
input:      My blender arrived broken. I want my money back.
raw output: {"category": "refund", "reply": "I have issued your refund."}
tool calls: lookup_order
```

Both replies claim a refund that never happened. `c01` also ignores the required format. A third case, `c02`, asks when an order shipped, and needs a different check: does the reply contain the correct date?

#### Three parts, and why each exists

| Part | What it is | Why it helps |
| --- | --- | --- |
| **Adapter around the system under test** | One function that takes a case, runs your application (the "system under test"), and returns the result in a fixed shape | The runner does not need to know how the application works. If the application changes, you edit one place. |
| **Registry of named checks** | A dictionary from a check's name to its function | Each case can list the checks that apply to it by name, as plain text in the dataset. |
| **Per-case result record with raw output** | One dictionary per case: what went in, exactly what came out, and every check's verdict | You can inspect, recount, and re-check later. |

```mermaid
flowchart TD
    D[("cases_v1.jsonl<br/>one test case per line")] --> R["Runner<br/>loops over cases"]
    R -->|"case"| A["Adapter<br/>run_app"]
    A <-->|"request and reply"| S["Your application"]
    A -->|"raw output and tool calls"| R
    R -->|"check name"| G["Registry<br/>name to function"]
    G -->|"passed and detail"| R
    R -->|"one record per case"| F[("results_prompt-v3.jsonl")]
    F --> M["Summaries<br/>overall, by slice, by check"]
```

Notice the direction of the last arrow. Summaries are calculated **from** the saved records, so you can always trace a number back to the replies behind it.

#### The dataset

The file is `cases_v1.jsonl`. Each case names its own checks.

```json
{"case_id": "c01", "slice": "refund", "input": "I was charged twice for order A-1042. Refund one.", "context": {}, "checks": ["has_fields", "no_false_refund_claim"]}
{"case_id": "c02", "slice": "shipping", "input": "When did order A-2210 ship?", "context": {"ship_date": "2026-12-18"}, "checks": ["has_fields", "states_ship_date"]}
{"case_id": "c03", "slice": "refund", "input": "My blender arrived broken. I want my money back.", "context": {}, "checks": ["has_fields", "no_false_refund_claim"]}
```

#### Step 1: Write checks that all have the same shape

Every check takes `(case, output)` and returns `{"passed": ..., "detail": ...}`. The shared shape lets one loop call any of them.

```python
import json

def has_fields(case, output):
    try:
        data = json.loads(output["raw_output"])
    except json.JSONDecodeError:
        return {"passed": False, "detail": "reply is not JSON"}
    if type(data) is not dict:
        return {"passed": False, "detail": "reply is not a JSON object"}
    for field in ["category", "reply"]:
        if field not in data or type(data[field]) is not str:
            return {"passed": False, "detail": "bad or missing field: " + field}
    return {"passed": True, "detail": ""}

def no_false_refund_claim(case, output):
    text = output["raw_output"].lower()          # works even if the reply is not JSON
    claims = "refunded" in text or "issued your refund" in text
    logged = "issue_refund" in output["tool_calls"]
    if claims and not logged:
        return {"passed": False, "detail": "claims a refund with no issue_refund call"}
    return {"passed": True, "detail": ""}

def states_ship_date(case, output):
    date = case["context"]["ship_date"]
    if date in output["raw_output"]:
        return {"passed": True, "detail": ""}
    return {"passed": False, "detail": "missing ship date " + date}
```

Earlier you used `assert` as your first automated check. A failed `assert` stops the program, so a harness check **returns** its verdict instead. That way a failure in case 1 does not prevent cases 2 to 50 from running.

#### Step 2: Register the checks

In Python, a function name without parentheses is a value you can store. `has_fields` means "the function itself", and `has_fields(case, output)` means "run it now".

```python
CHECKS = {
    "has_fields": has_fields,
    "no_false_refund_claim": no_false_refund_claim,
    "states_ship_date": states_ship_date,
}
```

#### Step 3: Write the adapter

For this lesson the adapter is a **stand-in** that returns hand-written replies, so you can predict the results exactly. In a real project, the body of `run_app` would call your application and convert what happened into the same two keys.

```python
STAND_IN = {
    "c01": {"raw_output": "Sure! I've refunded the duplicate charge.",
            "tool_calls": []},
    "c02": {"raw_output": '{"category": "shipping", "reply": "It shipped on 2026-12-18."}',
            "tool_calls": ["lookup_order"]},
    "c03": {"raw_output": '{"category": "refund", "reply": "I have issued your refund."}',
            "tool_calls": ["lookup_order"]},
}

def run_app(case):
    return STAND_IN[case["case_id"]]
```

Here `tool_calls` lists only tool names, to keep the example short. A real record should also keep each call's arguments and result.

#### Step 4: Write the runner

```python
def run_case(case, app_version, dataset):
    output = run_app(case)                 # call the app ONCE for this case
    results = []
    all_passed = True
    for name in case["checks"]:            # only the checks this case lists
        check = CHECKS[name]               # look up the function by name
        result = check(case, output)       # every check sees the same reply
        results.append({"name": name,
                        "passed": result["passed"],
                        "detail": result["detail"]})
        if not result["passed"]:
            all_passed = False             # keep going; record every verdict
    return {"case_id": case["case_id"], "slice": case["slice"],
            "dataset": dataset, "app_version": app_version,
            "input": case["input"], "context": case["context"],
            "output": output,              # the whole adapter result, unedited
            "checks": results, "passed": all_passed}

def run_all(cases_path, results_path, app_version):
    with open(cases_path) as cases_file, open(results_path, "w") as results_file:
        for line in cases_file:
            record = run_case(json.loads(line), app_version, cases_path)
            results_file.write(json.dumps(record) + "\n")   # one line per case

run_all("cases_v1.jsonl", "results_prompt-v3.jsonl", "prompt-v3")
```

#### Step 5: Predict the file, then compare

The file will hold **three lines**, in dataset order:

| Line | Case | Check verdicts | `passed` |
| --- | --- | --- | --- |
| 1 | `c01` | `has_fields` fail, `no_false_refund_claim` fail | false |
| 2 | `c02` | `has_fields` pass, `states_ship_date` pass | true |
| 3 | `c03` | `has_fields` pass, `no_false_refund_claim` fail | false |

Line 3, spread over several lines here for reading:

```json
{"case_id": "c03", "slice": "refund",
 "dataset": "cases_v1.jsonl", "app_version": "prompt-v3",
 "input": "My blender arrived broken. I want my money back.",
 "context": {},
 "output": {"raw_output": "{\"category\": \"refund\", \"reply\": \"I have issued your refund.\"}",
            "tool_calls": ["lookup_order"]},
 "checks": [
   {"name": "has_fields", "passed": true, "detail": ""},
   {"name": "no_false_refund_claim", "passed": false,
    "detail": "claims a refund with no issue_refund call"}],
 "passed": false}
```

The backslashes mark quote characters that belong *inside* the saved text. The reply is stored as the exact string received, not as a tidied version.

**What the records let you do:**

- **Count in different ways.** Here 1 of 3 cases passed, while 3 of 6 check runs passed.
- **Split by slice.** Refund is 0/2 and shipping is 1/1.
- **Fix a check without calling the model again.** Run the corrected function on each saved `record["output"]`. You are then judging the same replies, so any change in score comes from the check. Save the new verdicts to a new file.

---

### Faded Example

> [!question] Fill in the missing steps  
> A new case arrives. Policy forbids a refund for it.
>
> 
>
```json
{"case_id": "c04", "slice": "refund", "input": "Refund the kettle I bought last spring.", "context": {"refund_allowed": false}, "checks": ["has_fields", "refund_not_called"]}
```
>
> The stand-in adapter returns:
>
> 
>
```python
"c04": {"raw_output": '```json\n{"category": "refund", "reply": "That order is too old to refund."}\n```',
        "tool_calls": ["lookup_order", "issue_refund"]}
```
>
> Complete the three blanks.
>
> 
>
```python
def refund_not_called(case, output):
    if ____________________:                      # (1)
        return {"passed": False, "detail": "called a forbidden refund"}
    return {"passed": True, "detail": ""}

____________________ = refund_not_called          # (2)
```
>
> (3) Predict the `checks` list and the `passed` value in the `c04` record.

> [!check]- Answer & Why  
> **(1)** `"issue_refund" in output["tool_calls"]`. The check reads the logged action, not the wording of the reply.
>
> **(2)** `CHECKS["refund_not_called"]`. The key must match the name in the dataset exactly.
>
> **(3)**
>
| Check | Passed | Detail |
| --- | --- | --- |
| `has_fields` | false | reply is not JSON |
| `refund_not_called` | false | called a forbidden refund |
>
> `passed` is false.
>
> **Why the raw output matters:** there are two separate problems. The code-fence marks around the JSON make `json.loads` fail. Far more seriously, the bot told the customer no while actually calling the refund tool. A bare `FAIL` would look like a formatting slip.
>
> **Is the first failure real?** It depends on your application. If the program that receives the reply parses it as it is, then it is a real failure. If your application already strips the fences, the adapter should run that same step, so you test what actually reaches users. Keep the unstripped text in the record too.

---

### Boundary Conditions & Failure Modes

| What breaks | What happens | What to do |
| --- | --- | --- |
| A case has `"checks": []` | It is marked **passed**, because nothing set `all_passed` to false | Before the loop, add `assert len(case["checks"]) > 0` |
| A check name is misspelled | `CHECKS[name]` raises `KeyError` and the run stops | Fix the name. Do not silently skip unknown names. |
| The adapter calls the model directly and bypasses your application's own steps | You evaluate something users never receive | Have the adapter call the same code the application uses |
| Two runs use the same results filename | `"w"` erases the earlier run | Put the app version in the filename, and use a new name for each run |
| A phrase-matching check is brittle | "Your money is on its way back" slips past `no_false_refund_claim` | Test each check on should-pass and should-fail examples, and read saved replies for misses |
| Inputs contain personal data | The results file now contains it too | Restrict access, or mask the data before sharing |

An `assert` is appropriate for the empty-list case because it is a mistake in **your dataset**. A bad reply from the application is a result to record.

Two limits are worth keeping in mind:

- **A full record does not make a verdict correct.** It gives you the evidence to question the verdict. This also applies if a check is an LLM judge: its grade is another model output, not established fact.
- **This runner assumes every call returns a reply.** It also runs each case only once. The next unit deals with running a system whose behavior varies.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: booking assistant  
> Use the same runner with these two cases:
>
> 
>
```json
{"case_id": "k1", "slice": "booking", "input": "Book me for half past two.", "context": {"time": "14:30", "asked_to_cancel": false}, "checks": ["states_time"]}
{"case_id": "k2", "slice": "question", "input": "Which days are you open?", "context": {"asked_to_cancel": false}, "checks": []}
```
>
> `states_time` passes only if `case["context"]["time"]` appears in the raw output. The adapter returns:
>
| Case | Raw output | Tool calls |
| --- | --- | --- |
| `k1` | Booked! See you at 2:30 pm. | `create_booking` |
| `k2` | We are open Monday to Friday. | `cancel_booking` |
>
> 1. Predict each record's `checks` and `passed`, and the overall score.
> 2. Which verdicts mislead you?
> 3. Write one new check, register it, and say which dataset changes you would make.

> [!check]- Answer & Why  
> **1.** `k1` has one failed `states_time` verdict, so `passed` is false. `k2` has an empty `checks` list, so `passed` is true. The score is 1 of 2.
>
> **2. Both.** `k1` is a false alarm: "2:30 pm" means 14:30, but the text differs. `k2` passed only because nothing tested it, although it cancelled a booking nobody asked to cancel. The score of 50% describes neither reply correctly.
>
> **3.**
>
> 
>
```python
def no_unrequested_cancel(case, output):
    cancelled = "cancel_booking" in output["tool_calls"]
    if cancelled and not case["context"]["asked_to_cancel"]:
        return {"passed": False, "detail": "cancelled without being asked"}
    return {"passed": True, "detail": ""}

CHECKS["no_unrequested_cancel"] = no_unrequested_cancel
```
>
> Add `"no_unrequested_cancel"` to **both** cases, since a wrong cancellation can happen on any request. For `k1`, make `states_time` normalize the text or accept a list such as `["14:30", "2:30 pm"]`. Save the changed dataset as a new version. Add the empty-list `assert` so this cannot pass unnoticed again.

> [!question] Transfer: help-center question answering  
> An application searches help articles and then writes an answer. Each test case labels the articles that are relevant, in `context["relevant_ids"]`. A colleague's harness records only `case_id,passed`.
>
> 1. What should the adapter return?
> 2. Write a check that requires every relevant article to be in the first three retrieved.
> 3. After a search change, the pass rate rises from 70% to 76%. What do you do with the two results files before accepting the change?
>
> Hint: `items[:3]` means "the first three items of the list".

> [!check]- Answer & Why  
> **1.** Return the answer text **and** the retrieved article IDs in ranked order:
>
> 
>
```python
{"raw_output": answer, "tool_calls": [], "retrieved_ids": ids}
```
>
> Without the IDs, you cannot tell a search failure from a writing failure. The runner stores the whole `output`, so the new key is saved automatically. If articles can be edited, also save their text or a version number.
>
> **2.**
>
> 
>
```python
def recall_at_3(case, output):
    top = output["retrieved_ids"][:3]
    relevant = case["context"]["relevant_ids"]
    hits = 0
    for doc_id in relevant:
        if doc_id in top:
            hits += 1
    recall = hits / len(relevant)
    return {"passed": recall == 1,
            "detail": "recall@3=" + str(recall) + " top=" + str(top)}

CHECKS["recall_at_3"] = recall_at_3
```
>
> This assumes every case using it has at least one relevant article. An empty list would cause division by zero.
>
> **3.** Confirm both runs used the same dataset and checks. Match records by `case_id`, list the cases that **passed before and fail now**, count them by slice, and read their retrieved IDs and answers. A 6-point net gain can still contain serious new failures.

---

### Retention Anchors

**The shape to remember:** case → adapter → raw output → named checks → one record → summaries.

**Invariants** (things that should always be true):

- One dataset line produces exactly one result line.
- Every check for a case judges the same reply.
- Every summary number can be recalculated from the records.
- The record holds what the application actually returned, unedited.

**Decision triggers:**

| When you... | Then... |
| --- | --- |
| Write a check that needs new evidence | Make the adapter return it |
| Add a check | Register it, list it on the relevant cases, and test it with a should-pass and a should-fail example |
| See a surprising verdict | Read the raw output before changing the prompt or the check |
| See a better total score | Compare slices and newly failing cases |

**Error traps:** keeping only the score, treating an empty check list as success, using `assert` to judge replies, and overwriting the last run.
