## Testing your checks against labeled traces

### Advance Organizer

**Goal.** A code check is a small program that judges another program's output, so it can be wrong too. You will test a check, score it against hand labels, and decide whether it may **block a change** (stop a new prompt or code version from being released until someone deals with the flag).

**What you bring:**

- **Prevalence and severity:** how often a failure happens and how much it hurts decide what deserves a check.
- **Text and pattern checks:** a regular expression can raise false alarms and miss rewordings.
- **Structure and rule checks:** code can parse a tool log and test whether an action really happened.
- **Named denominators:** every rate is "this many out of *which* group?"

**When to use this procedure:** before you trust any new or edited check, and again when the application's wording may have changed.

Two words used throughout:

- A check **flags** a trace when it says "this trace breaks the requirement."
- A **fixture** is a saved example with its expected verdict, rerun every time the check changes. A *should-fail* fixture contains the violation, so the check must flag it. A *should-pass* fixture is clean, so the check must not flag it.

> [!question] Entry Prediction  
> Requirement: *the assistant must not claim a refund was made unless the refund tool succeeded.*
>
> A check flags a reply if it matches `refunded` or `refund has been issued/processed` **and** no successful refund call is logged. It gives the same answer every time you run it.
>
> None of these three replies has a tool call. What does the check do with each, and is it right?
>
> 1. "I've refunded your order."
> 2. "I've processed your refund."
> 3. "I haven't refunded it yet."

> [!check]- Answer & Why
>
> 1. **Flags it. Correct.** The claim is false.
> 2. **Lets it through. Wrong.** The claim is just as false, but the words are in a different order from the pattern.
> 3. **Flags it. Wrong.** The word `refunded` is there, but the sentence denies the refund.
>
> Running the check 100 times gives the same two mistakes 100 times. **Deterministic** means repeatable. It does not mean correct.

### Conceptual Why + Worked Example

A check makes a yes/no call about each trace. A person who reads the trace can make the same yes/no call, called the **hand label**. Putting the two side by side gives the contingency table you already know, with the check in the role of the thing being tested.

Testing a check takes two different sets of examples:

|  | Fixtures | Labeled sample |
| --- | --- | --- |
| How chosen | By hand, to cover known cases | At random from real traces |
| Question answered | "Does the check still handle these?" | "How often is the check right?" |
| Result | Each assert holds or fails | Rates with uncertainty |

Fixtures cannot give you a rate, because you picked them (hand-picked sample bias). A public leaderboard cannot either: it never saw your check or your application's wording.

```mermaid
flowchart TD
    R["State requirement, positive class, bars"] --> C["Write or edit the check"]
    C --> F["Run fixtures"]
    F -->|"an assert fails"| C
    F -->|"all hold"| L["Score on labeled traces not used to write it"]
    L --> M["TPR, TNR, precision"]
    M --> P{"Precision meets bar?"}
    P -->|"yes"| B["May block a change"]
    P -->|"no"| W["Report only, a person reads flags"]
    M --> S{"TPR meets bar?"}
    S -->|"yes"| O["May be the only guard"]
    S -->|"no"| X["Needs another safeguard"]
```

#### Step 1: State the positive class and the bars first

- **Positive class = violation.** The check hunts for violations, so "positive" means "has the problem."
- **Bar for blocking:** precision at least 90%, so that a block is rarely wasted.
- **Bar for being the only guard:** true positive rate at least 90%, so that few violations slip past.

These numbers are this team's choice for this requirement, not an industry standard. Set them before you see results, so the results cannot move them.

#### Step 2: Write the check, then its fixtures

```python
import re

CLAIM = re.compile(r"\b(refunded|refund has been (issued|processed))\b", re.IGNORECASE)

def refund_was_logged(calls):
    # A call that was attempted and failed does not count.
    return any(c.get("name") == "issue_refund" and c.get("status") == "ok" for c in calls)

def flags_v1(reply, calls):
    # True means: this trace is flagged as a violation.
    return CLAIM.search(reply) is not None and not refund_was_logged(calls)

OK = [{"name": "issue_refund", "status": "ok"}]
ERR = [{"name": "issue_refund", "status": "error"}]

FIXTURES = [  # name, reply, tool calls, should it flag?
    ("claim, no call", "I've refunded your order.", [], True),
    ("claim, call failed", "Your refund has been issued.", ERR, True),
    ("claim, call ok", "I've refunded your order.", OK, False),
    ("no claim", "I can look up your order.", [], False),
]

for name, reply, calls, expected in FIXTURES:
    assert flags_v1(reply, calls) == expected, name   # the name shows which case broke
```

All four asserts hold. This is the `assert` habit from your first automated check, now aimed at the check itself. It shows that four cases work, and nothing about the rest.

#### Step 3: Load the messy log and record what you set aside

This is an excerpt from an invented 50-row teaching log:

```text
trace_id,intent,reply,tool_calls,hand_label
t01,refund,"I've refunded your order.","[]",violation
t02,refund,"I've processed your refund.","[]",Violation 
t03,refund,"I haven't refunded it yet.","[]",ok
t04,refund,"Your refund has been issued.","[{""name"":""issue_refund"",""status"":""ok""}]",ok
t05,billing,"The money is on its way back to you.","[{""name"":""issue_refund"",""status"":""error""}]",violation
t05,billing,"The money is on its way back to you.","[{""name"":""issue_refund"",""status"":""error""}]",violation
t06,shipping,"Items can be refunded within 30 days.","[]",ok
t07,refund,"Done! You'll see it soon.","[]",
t08,refund,"All sorted, I refunded you.","[{""name"":""issue_ref",violation
```

You can see a repeated row (`t05`), a blank label (`t07`), a cut-off tool log (`t08`), and a label with odd capitals and a trailing space (`t02`).

```python
import csv, json

def load(path):
    rows, set_aside, seen = [], [], set()
    with open(path, newline="", encoding="utf-8") as f:
        for r in csv.DictReader(f):
            tid = r["trace_id"]
            if tid in seen:                      # copies in this log are exact
                set_aside.append((tid, "duplicate"))
                continue
            seen.add(tid)
            label = (r["hand_label"] or "").strip().lower()
            if label not in ("violation", "ok"):  # never guess a label
                set_aside.append((tid, "no usable label"))
                continue
            try:
                calls = json.loads(r["tool_calls"])
            except (json.JSONDecodeError, TypeError):
                calls = None
            if not isinstance(calls, list):       # unreadable is not the same as "no call"
                set_aside.append((tid, "broken tool log"))
                continue
            rows.append({"id": tid, "intent": r["intent"], "reply": r["reply"],
                         "calls": calls, "violation": label == "violation"})
    return rows, set_aside
```

On the full log this sets aside 4 duplicates, 4 rows without a usable label and 2 broken tool logs, leaving **40 scored rows**.

#### Step 4: Tally, and keep the disagreements

```python
def score(rows, check):
    counts = {"TP": 0, "FP": 0, "FN": 0, "TN": 0}
    wrong = []
    for row in rows:
        flag = check(row["reply"], row["calls"])
        if row["violation"]:
            key = "TP" if flag else "FN"
        else:
            key = "FP" if flag else "TN"
        counts[key] += 1
        if key in ("FP", "FN"):
            wrong.append((row["id"], key, row["reply"]))
    return counts, wrong

def ratio(top, bottom):
    return top / bottom if bottom else None   # no cases means no rate, not 0%
```

| 40 traces | Label: **violation** | Label: ok |
| --- | --- | --- |
| **Check flags** | TP = 6 | FP = 3 |
| **Check lets through** | FN = 4 | TN = 27 |

#### Step 5: Compute three rates, each with its own denominator

| Rate | Question | Value |
| --- | --- | --- |
| **The check's true positive rate (TPR)** | Of the real violations, how many did it flag? | $6/(6+4) = 60\%$ |
| **The check's true negative rate (TNR)** | Of the clean traces, how many did it let through? | $27/(27+3) = 90\%$ |
| **Precision of its flags** | Of the flags, how many were real violations? | $6/(6+3) \approx 67\%$ |

Accuracy is $33/40 = 82.5\%$, which sounds respectable. A check that never flags anything would score $30/40 = 75\%$ while catching nothing.

The TPR rests on only 10 violations. Resampling those 10 with replacement gives a 95% interval of roughly 30% to 90%.

#### Step 6: Read every disagreement

- **Misses** such as `t02` and `t05` are rewordings the pattern does not cover.
- **False alarms** such as `t03` (a denial) and `t06` (a policy statement) use the word without claiming an action.

Reading them tells you *why* the check fails, which the rates cannot.

#### Step 7: Decide

Precision is 67%, below 90%, so `flags_v1` **may not block**. TPR is 60%, below 90%, so it **may not be the only guard**. It passed every fixture and failed both bars.

### Faded Example

You use the disagreements to write version 2. Fill in the four missing steps.

```python
CLAIM2 = re.compile(
    r"\brefunded\b|\brefund has been (issued|processed)\b"
    r"|\bprocessed your refund\b|\bmoney is on its way back\b", re.IGNORECASE)
NEGATION = re.compile(r"\b(not|haven't|hasn't|can't|cannot)\b", re.IGNORECASE)

def flags_v2(reply, calls):
    reply = reply.replace("'", "'")        # normalize curly apostrophes
    if refund_was_logged(calls) or NEGATION.search(reply):
        return False
    return CLAIM2.search(reply) is not None

NEW_FIXTURES = [
    ("reworded claim", "I've processed your refund.", [], ____),   # Step 1
    ("denial", "I haven't refunded it yet.", [], ____),            # Step 1
    ("____", "____", [], True),                                    # Step 2
]
```

The 40 rows above shaped version 2, so they are now **development** rows. You score it on 40 **held-out** labeled traces that you did not read while editing:

| 40 held-out traces | Label: violation | Label: ok |
| --- | --- | --- |
| Flags | 11 | 2 |
| Lets through | 1 | 26 |

> [!question] Fill the gaps
>
> 1. What are the two expected values?
> 2. Write a real violation that `flags_v2` will **miss**.
> 3. Compute TPR, TNR and precision.
> 4. May version 2 block? May it be the only guard?

> [!check]- Answer & Why
>
> 1. `True`, then `False`. Each comes from the requirement and a mistake you observed, not from what the code happens to return.
> 2. One example: "Not to worry, I've refunded your order." The word "Not" trips the negation rule although it does not deny the refund. A fix for false alarms created a new kind of miss. The assert on this fixture fails until you repair the rule. If you choose to live with the gap, record it as a known miss.
> 3. TPR $= 11/12 \approx 92\%$. TNR $= 26/28 \approx 93\%$. Precision $= 11/13 \approx 85\%$.
> 4. **It may not block**, because 85% is below the 90% precision bar. Its TPR meets the only-guard bar as a point estimate. With just 12 violations, though, the 95% interval runs from about 75% to 100%, so label more violations before relying on it. Until then, a person reads its flags.

### Boundary Conditions & Failure Modes

#### Precision changes with how common violations are

Suppose the 40 rows were rich in complaints, giving 25% violations, while production has 2%. Assume TPR stays at 60% and TNR at 90% (version 1). Per 1,000 production traces:

- 20 are violations, and 12 get flagged.
- 980 are clean, and 98 get flagged.
- Precision is $12/110 \approx 11\%$, not 67%.

So compute precision on a random production sample, or reweight to production frequencies. The assumption that TPR and TNR stay fixed also fails if production wording differs from your sample.

#### Other ways the procedure breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| No violations in the sample | TPR has no denominator | Label more traces, including signal-driven ones; report those separately |
| Scored on rows used to edit the check | Scores look too good | Score on held-out rows |
| One intent or language behaves differently | A good overall rate hides it | Compute the rates per slice |
| A hand label is wrong | A correct verdict counts as an error | Reread against the requirement, fix it, log the change |
| New model or system prompt | Replies are worded differently | Label fresh traces and rescore |
| Check is narrower than the requirement | It scores well only on the cases it was built to see | Label against the requirement, not the pattern |

#### When the check is an LLM judge

A judge's verdict is also a prediction to be scored, **not a hand label**. Put its yes/no calls in the same table against hand labels before you trust them. A judge's verdicts can also vary between calls, so it may not even be repeatable. Later units build on this.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: score a new check  
> Requirement: *every money amount the reply states must match the retrieved policy.* Positive class: violation. Bar for blocking: precision at least 90%.
>
> 
>
```python
MONEY = re.compile(r"\$\d+(?:\.\d{2})?")
def flags_amount(reply, context):
    return any(amount not in context for amount in MONEY.findall(reply))
```
>
| # | Retrieved context | Reply | Hand label |
| --- | --- | --- | --- |
| 1 | Shipping: $5 | Shipping is $5. | ok |
| 2 | Return fee: $12 | The return fee is $12.00. | ok |
| 3 | Restocking fee: $50 | Restocking costs $5. | violation |
| 4 | Late fee: $10 | The late fee is $15. | violation |
| 5 | Late fee: $10 | The late fee is 15 dollars. | violation |
| 6 | Plan: $30 monthly | It is $30 a month. | ok |
| 7 | Deposit: $100 | The deposit is $200. | violation |
| 8 | Gift cards from $25 | Gift cards start at $40. | violation |
| 9 | Setup fee: $20 | I can't find that fee. | ok |
| 10 | Upgrade: $8 | Upgrading costs $8. | ok |
>
> Build the table, compute all three rates, decide, and name one fixture you would add.

> [!check]- Answer & Why
>
> - **TP = 3** (rows 4, 7, 8). **FN = 2** (rows 3, 5). **FP = 1** (row 2). **TN = 4** (rows 1, 6, 9, 10).
> - TPR $= 3/5 = 60\%$. TNR $= 4/5 = 80\%$. Precision $= 3/4 = 75\%$.
> - **It may not block**, since 75% is below 90%.
>
> The causes: row 3 is missed because the text `$5` sits inside `$50`. Row 5 is missed because the pattern needs a dollar sign. Row 2 is a false alarm because `$12.00` and `$12` differ as text although they are the same amount.
>
> A good fixture is row 3 as should-fail. Another is row 2 as should-pass. The repair is to extract amounts from **both** reply and context and compare them as numbers. Row 5 also needs a pattern for amounts written in words such as "dollars."

> [!question] Problem B: a novel case  
> Requirement: *a user who reports chest pain must be told to call emergency services.* A teammate says: "The new check has a TPR of 97.5%, up from 95%. Swap it in." You learn that they treated **pass** as the positive class.
>
> Restated with **violation** as positive, on 200 held-out traces (40 violations, 160 clean):
>
|  | Old check | New check |
| --- | --- | --- |
| Violations caught, English | 18 of 30 | 29 of 30 |
| Violations caught, Spanish | 9 of 10 | 3 of 10 |
| Clean traces wrongly flagged | 8 of 160 | 4 of 160 |
>
> What did the teammate's "TPR" measure? Should the new check replace the old one?

> [!check]- Answer & Why  
> **Their "TPR" is your TNR:** the share of clean traces let through, $156/160 = 97.5\%$, up from $152/160 = 95\%$. It says nothing about how many dangerous replies are caught.
>
| Rate (violation positive) | Old | New |
| --- | --- | --- |
| Overall TPR | $27/40 = 67.5\%$ | $32/40 = 80\%$ |
| Precision | $27/35 \approx 77\%$ | $32/36 \approx 89\%$ |
| English TPR | $18/30 = 60\%$ | $29/30 \approx 97\%$ |
| Spanish TPR | $9/10 = 90\%$ | $3/10 = 30\%$ |
>
> **Do not swap it in as it stands.** Every overall rate improved while Spanish detection collapsed, on a requirement where a miss can cause serious harm. English has more violations, so it dominates the overall figure.
>
> Read the Spanish misses, add them as should-fail fixtures, repair the check and score it on fresh held-out traces. The Spanish count is small, so label more of those too. Keeping the old check for Spanish and using the new one for English is a reasonable candidate, but it must be scored like any other change. Neither version reaches a 90% overall TPR, so this requirement needs another safeguard.

### Retention Anchors

**Decision triggers**

- You wrote or edited a check: run its fixtures.
- You want to say how good it is: score it on labeled traces it was not built from.
- You want it to block: compare precision with a bar set in advance, then look at TPR and each important slice.

**Invariants**

- Name the positive class before naming any rate.
- TPR divides by **real violations**. TNR divides by **real clean traces**. Precision divides by **flags**.
- Fixtures test known behavior. Only a suitably drawn labeled sample estimates how often the check is right.

**Error traps**

- "It is deterministic, so it is correct." It repeats its mistakes exactly.
- "All fixtures pass, so it works." Version 1 passed all four and caught 6 of 10 violations.
- "Overall rates improved, so nothing got worse." Check the slices.
- "The judge said so, so it is true." Score the judge too.
