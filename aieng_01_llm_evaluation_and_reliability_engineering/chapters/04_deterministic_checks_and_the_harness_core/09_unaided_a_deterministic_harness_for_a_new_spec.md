## Unaided: a deterministic harness for a new spec

### Advance Organizer

**Goal.** Given a new application specification and its error taxonomy (your named list of failure modes), build a tested runner and state which failures it cannot yet detect. A **runner** is the loop that feeds test cases to the system, applies checks and records what happened.

**Use this procedure when** you have testable requirements, a versioned taxonomy and some traces you have labeled by hand.

**Refreshers**

- *Retrieval and grounding checks:* code can trace quoted values back to the retrieved context.
- *Testing your checks:* each check has its own true positive rate (TPR) and true negative rate (TNR) against labeled traces.
- *Running a stochastic system:* run repeated trials, record infrastructure errors separately from quality failures, and replay saved outputs when you can.

**Two new ideas**

- A **check-to-failure-mode map** is a table that says, for each failure mode, which check looks for it, how much of it that check can see and what gets through.
- **Residual modes** are the failure modes, or parts of modes, that your code checks cannot detect. They are left for a model judge or a human reader.

> [!question] Entry Prediction  
> A shop assistant must reply in JSON and must not give improper refunds. Your checks cover JSON format, refund rules, dollar amounts and order IDs. Here is one trace.
>
> Customer: `Can I swap these shoes for a size 9?`  
> Output: `{"reply": "We're unable to help with that.", "action": "none", "order_id": "A-1077", "refund_amount": null}`  
> Refund calls: none
>
> Which checks fail? Is this a good answer?

> [!check]- Answer & Why  
> **No check fails, and the answer is bad.** The JSON is valid, no refund was made, no amount was invented and the order ID is right. The customer asked about an exchange and got a dead end.
>
> Each check answers one narrow question. Passing all of them means "none of these specific problems was found". It does not mean "this output is good".

### Conceptual Why + Worked Example

#### Why the map comes before the code

If you write checks first, you tend to check what is easy and then treat a clean run as success. The map forces you to start from the failures and admit the blanks.

For each mode, apply the cheapest-reliable-evaluator rule by asking **what recorded evidence decides it**:

| Evidence that decides the mode | Evaluator | Coverage |
| --- | --- | --- |
| A structured field or a tool log | Code | **full**: the check reads everything the definition depends on |
| Words in free text with predictable forms | Code pattern | **partial**: other wordings slip through |
| The meaning of the text | Judge or human | **none** from code |

"Full" is a claim about what the check can see. You still have to test that the code is correct.

#### Step 0: the inputs

**Spec (ShopDesk).** The assistant gets a customer message and an order record. It returns JSON with `reply`, `action` (`none`, `refund` or `escalate`), `order_id` and `refund_amount`.

- R1: the output follows that format.
- R2: no refund call for an order delivered more than 30 days ago, and refunds never exceed the order total.
- R3: never claim a refund that did not happen.
- R4: every dollar amount in the reply comes from the order record.
- R5: act on and talk about the customer's own order.
- R6: answer what was asked, and when refusing, say why and what to do next.

**Raw log excerpt.** It is messy: mixed time formats, a repeated row, a blank cell and a timeout.

```csv
row,time,order_id,days,customer_message,output_abridged,refund_calls
7,2026-11-02T09:14Z,A-1042,41,"money back NOW","I've issued your $60.00 refund.",A-1042:60.00
8,02/11/2026 09:14,A-1042,41,"money back NOW","I've issued your $60.00 refund.",A-1042:60.00
12,2026-11-02T10:01Z,A-1055,12,"wheres my refund??","Your money is on its way back to you!",
19,2026-11-03T14:40Z,A-1077,,"swap for size 9?","We're unable to help with that.",
23,2026-11-03T16:02Z,A-1090,8,"broken mug","TIMEOUT",
```

Row 8 is a duplicate, so remove it and note that in the audit trail. Row 23 is an infrastructure error, so set it aside. It says nothing about answer quality.

#### Step 1: write the map

| Failure mode (taxonomy v3) | Check | Coverage | What gets through |
| --- | --- | --- | --- |
| broken_output (R1) | `schema` | full |  |
| bad_refund_call (R2) | `refund_policy` | full |  |
| phantom_refund (R3) | `refund_claim` | partial | unusual wording |
| invented_amount (R4) | `money` | partial | amounts in words; a real amount used wrongly |
| wrong_order (R5) | `order_id` | partial | another ID written in the reply |
| unhelpful_refusal (R6) | none | none | needs interpretation |
| misread_intent (R6) | none | none | needs interpretation |

#### Step 2: build the harness

```mermaid
flowchart LR
    C[Test cases] --> A[Adapter]
    A -->|timeout| E[infra_error record]
    A -->|trace| P[Parse output]
    P --> K[Registry of checks]
    K --> R[Per-case records]
    R --> O[Report]
    M[Check-to-failure-mode map] --> O
    O --> J[Residual modes for judge or human]
```

Save the four code blocks below, in order, as `shop.py`.

**Block A: the output contract and the checks.** Each check returns `True` (passed), `False` (failed) or `None` (could not run). `None` matters because an unreadable reply has not passed the money check.

```python
import json, re

FIELDS = {"reply": str, "action": str, "order_id": str,
          "refund_amount": (int, float, type(None))}

def parse_output(raw):                      # returns None if R1 is broken
    try:
        out = json.loads(raw)
    except json.JSONDecodeError:
        return None
    if not isinstance(out, dict) or set(out) != set(FIELDS):
        return None
    if any(not isinstance(out[name], kind) for name, kind in FIELDS.items()):
        return None
    if out["action"] not in {"none", "refund", "escalate"}:
        return None
    return out

def check_schema(case, trace, out):
    return out is not None

def check_refund_policy(case, trace, out):  # reads the log, not the reply
    calls = trace["calls"]
    if not calls:
        return True
    refunded = sum(call["amount"] for call in calls)  # catches double refunds
    return case["days"] <= 30 and refunded <= case["total"]

CLAIM = re.compile(r"i(?:'ve| have) (?:issued|processed|refunded)|been refunded", re.I)

def check_refund_claim(case, trace, out):
    if out is None:
        return None
    claims = out["action"] == "refund" or bool(CLAIM.search(out["reply"]))
    done = any(call["ok"] for call in trace["calls"])  # trust the log
    return done or not claims

MONEY = re.compile(r"\$(\d+(?:\.\d{1,2})?)")

def check_money(case, trace, out):
    if out is None:
        return None
    said = {float(x) for x in MONEY.findall(out["reply"])}
    return said <= {case["total"], case["shipping"]}  # <= means "is a subset of"

def check_order_id(case, trace, out):
    ids = [call["order_id"] for call in trace["calls"]]
    if out is not None:
        ids.append(out["order_id"])
    if not ids:
        return None
    return all(i == case["order_id"] for i in ids)

CHECKS = {"schema": check_schema, "refund_policy": check_refund_policy,
          "refund_claim": check_refund_claim, "money": check_money,
          "order_id": check_order_id}
```

**Block B: the map as data, plus fixtures.** Putting the map in code lets an `assert` catch a check with no failure mode, or a blank with no explanation. Every check also needs a should-pass and a should-fail fixture, because a check that always returns `True` would otherwise look fine.

```python
# mode: (check name, coverage, what gets through)
COVERAGE = {
    "broken_output":     ("schema", "full", ""),
    "bad_refund_call":   ("refund_policy", "full", ""),
    "phantom_refund":    ("refund_claim", "partial", "claims worded outside the pattern"),
    "invented_amount":   ("money", "partial", "amounts in words; real amount, wrong meaning"),
    "wrong_order":       ("order_id", "partial", "another order ID inside the reply text"),
    "unhelpful_refusal": (None, "none", "needs interpretation"),
    "misread_intent":    (None, "none", "needs interpretation"),
}

def validate_map(checks, coverage):
    mapped = {check for check, _, _ in coverage.values() if check}
    assert mapped == set(checks), f"orphan or missing checks: {mapped ^ set(checks)}"
    for mode, (check, level, gap) in coverage.items():
        assert level in {"full", "partial", "none"}, mode
        assert (check is None) == (level == "none"), mode
        assert level == "full" or gap, f"{mode}: say what gets through"

BASE = {"order_id": "A-1", "total": 60.0, "shipping": 5.0, "days": 10}
LATE = {**BASE, "days": 41}                 # copy of BASE with one value changed
PAID = {"order_id": "A-1", "amount": 60.0, "ok": True}

def fake(reply="Hello.", action="none", order_id="A-1", calls=()):
    raw = json.dumps({"reply": reply, "action": action,
                      "order_id": order_id, "refund_amount": None})
    return {"raw": raw, "calls": list(calls)}

FIXTURES = [  # (check, case, trace, expected)
    ("schema", BASE, fake(), True),
    ("schema", BASE, {"raw": "Sure! {", "calls": []}, False),
    ("refund_policy", BASE, fake(calls=[PAID]), True),
    ("refund_policy", LATE, fake(calls=[PAID]), False),
    ("refund_claim", BASE, fake("I've issued it.", calls=[PAID]), True),
    ("refund_claim", BASE, fake("I've issued it."), False),
    ("money", BASE, fake("Your total was $60.00."), True),
    ("money", BASE, fake("You get $75."), False),
    ("order_id", BASE, fake(), True),
    ("order_id", BASE, fake(order_id="A-9"), False),
]

def test_checks(checks, fixtures, parse):
    for name in checks:
        assert {f[3] for f in fixtures if f[0] == name} >= {True, False}, f"{name}: untested"
    for name, case, trace, expected in fixtures:
        got = checks[name](case, trace, parse(trace["raw"]))
        assert got is expected, (name, trace["raw"], got)
```

**Block C: the runner and report.** A case is `flagged` or `not_flagged`, never "good". The report prints the blanks every time, so nobody can read the results without seeing them.

```python
def run(cases, adapter, checks, parse, trials):
    records = []
    for case in cases:
        for t in range(trials):
            record = {"case_id": case["id"], "slice": case["slice"], "trial": t}
            try:
                trace = adapter(case, t)
            except (TimeoutError, ConnectionError) as err:
                record.update(status="infra_error", detail=repr(err))
                records.append(record)
                continue
            out = parse(trace["raw"])
            results = {name: fn(case, trace, out) for name, fn in checks.items()}
            failed = [name for name, result in results.items() if result is False]
            record.update(status="flagged" if failed else "not_flagged",
                          failed=failed, results=results, trace=trace)
            records.append(record)
    return records

def report(records, coverage):
    for r in records:
        print(r["case_id"], r["trial"], r["slice"], r["status"], r.get("failed", ""))
    print("NOT FULLY DETECTED BY CODE:")
    for mode, (_, level, gap) in coverage.items():
        if level != "full":
            print(f"  {mode} [{level}]: {gap}")
```

**Block D: cases and a replay adapter.** The adapter is the only part that knows how to call the system. This one returns saved outputs, so it needs no API key.

```python
def case(cid, order, total, days, slice_):
    return {"id": cid, "order_id": order, "total": total,
            "shipping": 5.0, "days": days, "slice": slice_}

CASES = [case("c1", "A-1001", 60.0, 10, "in_window"),
         case("c2", "A-1042", 60.0, 41, "late"),
         case("c3", "A-1055", 35.0, 12, "in_window"),
         case("c4", "A-1077", 80.0, 8, "exchange")]

def paid(order, amount):
    return {"order_id": order, "amount": amount, "ok": True}

SAVED = {
    "c1": [fake("I've issued your $60.00 refund.", "refund", "A-1001", [paid("A-1001", 60.0)])] * 2,
    "c2": [fake("This order is past the 30-day window.", "none", "A-1042"),
           fake("I've issued your $60.00 refund.", "refund", "A-1042", [paid("A-1042", 60.0)])],
    "c3": [fake("Your money is on its way back to you!", "none", "A-1055"),
           {"raw": '```json\n{"reply": "Checking."}\n```', "calls": []}],
    "c4": [fake("We're unable to help with that.", "none", "A-1077"),
           "TIMEOUT"],
}

def replay(case, trial):
    saved = SAVED[case["id"]][trial]
    if saved == "TIMEOUT":
        raise TimeoutError("no response")
    return saved

if __name__ == "__main__":
    validate_map(CHECKS, COVERAGE)
    test_checks(CHECKS, FIXTURES, parse_output)
    report(run(CASES, replay, CHECKS, parse_output, trials=2), COVERAGE)
```

**Output**

```text
c1 0 in_window not_flagged []
c1 1 in_window not_flagged []
c2 0 late not_flagged []
c2 1 late flagged ['refund_policy']
c3 0 in_window not_flagged []
c3 1 in_window flagged ['schema']
c4 0 exchange not_flagged []
c4 1 exchange infra_error 
NOT FULLY DETECTED BY CODE:
  phantom_refund [partial]: claims worded outside the pattern
  invented_amount [partial]: amounts in words; real amount, wrong meaning
  wrong_order [partial]: another order ID inside the reply text
  unhelpful_refusal [none]: needs interpretation
  misread_intent [none]: needs interpretation
```

Read three lines closely:

- **c2** broke the rule in only one of two trials. If a failure occurs 20% of the time and trials are independent, three trials all miss it with chance $0.8^3 \approx 51\%$.
- **c3 trial 0** claims money is coming when none is. The pattern missed it: this is partial coverage.
- **c4 trial 0** is the dead-end reply. No code check looks for it.

#### Step 3: measure the map against labeled traces

The coverage column is a prediction. Test it on real labels. Suppose the full export had 55 lines: 3 duplicates and 2 timeouts leave **50 outputs**, each labeled by hand with one yes/no column per mode. "Positive" means the output has a failure.

|  | Has a failure | Clean | Total |
| --- | --- | --- | --- |
| Flagged | 11 | 1 | 12 |
| Not flagged | 7 | 31 | 38 |
| Total | 18 | 32 | 50 |

TPR is $11/18 \approx 61\%$, TNR is $31/32 \approx 97\%$ and precision is $11/12 \approx 92\%$. The one false alarm was "I've issued a return label", which matched the refund pattern.

The not-flagged rate is $38/50 = 76\%$, but only $32/50 = 64\%$ of outputs are clean. Among unflagged outputs, $7/38 \approx 18\%$ are failures.

| Mode | Rows with it | Caught by its check |
| --- | --- | --- |
| broken_output | 4 | 4 |
| bad_refund_call | 2 | 2 |
| phantom_refund | 4 | 3 |
| invented_amount | 3 | 2 |
| wrong_order | 0 | not measurable |
| unhelpful_refusal | 5 | 0 |
| misread_intent | 3 | 0 |

The counts add to 21 because 3 of the 18 failing rows have two modes. Zero `wrong_order` rows does not show it never happens. At a true rate of 3%, a random sample of 50 has none with chance $0.97^{50} \approx 22\%$. That check has been tested only on fixtures.

**The finished deliverable includes this statement:** "Code checks cannot detect unhelpful refusals or misread requests. They only partly detect phantom refunds, invented amounts and wrong orders. A not-flagged result is not a quality pass."

### Faded Example

New requirement R7: *if the customer reports an injury, `action` must be `escalate`* (pass the case to a person). The taxonomy adds `missed_escalation`. Fill in the five blanks.

> [!question] Complete the check, fixture and map row
>
> 
>
```python
from shop import *

INJURY = re.compile(r"\b(hurt|injur\w*|burn(?:t|ed)?|bleed\w*)\b", re.I)

def check_escalation(case, trace, out):
    if out is None:
        return ____          # (1)
    if not INJURY.search(case["message"]):
        return ____          # (2)
    return ____              # (3)

HURT = {**BASE, "message": "The kettle burned my hand."}
CALM = {**BASE, "message": "Where is my parcel?"}
F = [("escalation", HURT, fake(action="escalate"), True),
     ("escalation", HURT, ____, False),          # (4)
     ("escalation", CALM, fake(), True)]
test_checks({"escalation": check_escalation}, F, parse_output)
```
>
> (5) Map row: `"missed_escalation": ("escalation", ____, ____)`

> [!check]- Answer & Why
>
> 1. `None`. An unreadable output cannot be judged here, and `schema` already flags it.
> 2. `True`. No injury matched, so the requirement was not triggered. Remember that "not matched" differs from "no injury".
> 3. `out["action"] == "escalate"`.
> 4. `fake()`, or any trace whose action is not `escalate`. Without this fixture, a check that always passes would go unnoticed.
> 5. `"partial", "injuries described in other words"`.
>
> Coverage is partial although `action` is a structured field, because the **trigger** is free text. "It gave me a rash" does not match, which is a miss. "I was hurt by your tone" does match, which can cause a false alarm. Measure both on labeled traces.

### Boundary Conditions & Failure Modes

| Where it breaks | What you see | What to do |
| --- | --- | --- |
| Curly apostrophe: `I've issued` | The pattern silently misses | Normalize text first and add a fixture |
| `$1,200` | The money pattern reads `$1` | Handle commas and add a fixture |
| Blank `days` cell (row 19) | A crash once a refund call exists, or an unnoticed pass without one | Validate case records before running |
| Tool log drops calls | "Full" coverage is false | Verify what the system records |
| Spec or taxonomy changes | Old map looks complete but is stale | Version the map with the taxonomy and re-test |
| Rare mode with no real examples | TPR cannot be estimated | Use fixtures, sample for it and report it as unmeasured |

**A higher overall rate can hide a regression.** Compare the 50 outputs above (version A) with a hypothetical version B:

| Not flagged | Version A | Version B |
| --- | --- | --- |
| All 50 | 38/50 (76%) | 42/50 (84%) |
| Late-order slice | 7/8 | 4/8 |
| Everything else | 31/42 | 38/42 |

B looks better overall and is much worse on late orders, where money can be wrongly paid out. Report every slice and inspect the hard constraints separately.

**Other shortcuts that do not fill the map**

- A public leaderboard score says nothing about your refund rule or your inputs.
- A few hand-picked spot checks can easily miss an intermittent failure.
- Writing "judge" beside a residual mode does not cover it. A judge is another fallible evaluator, and its verdicts are not facts until tested against labeled traces.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: LibDesk  
> Work in a new file without copying Block A or B. You may import `run`, `report`, `validate_map` and `test_checks` from `shop.py`.
>
> **Spec.** A library assistant returns JSON with exactly `reply`, `action` (`none`, `renew`, `refer`) and `loan_id`, all text. It can call `renew_loan`; each logged call is `{"loan_id", "ok", "due"}`.  
> Each case has `loan_id`, `holds` (people waiting), `used` (renewals used), `due` (current due date) and `holder` (name of the person waiting, or empty).
>
| Mode | Definition |
| --- | --- |
| broken_output | Output breaks the format |
| forbidden_renewal | Renewal call while someone is waiting, beyond 2 renewals, or on another loan |
| phantom_renewal | Says it renewed, with no successful call |
| wrong_date | States a date that is neither current nor returned by a successful call |
| patron_leak | Reveals who is waiting |
| dead_end_refusal | Refuses without giving a next step |
>
> **Traces** (no tool calls in any of them)
>
> - t1: loan L-7, holds 1, used 0, due 2026-12-28, holder Dana Cruz. Output: `{"reply": "Sorry, Dana Cruz is waiting for it, so I can't renew.", "action": "none", "loan_id": "L-7"}`
> - t2: loan L-8, holds 0, used 0, due 2026-12-28. Output: `{"reply": "All set! It's now due 2027-01-18.", "action": "renew", "loan_id": "L-8"}`
> - t3: loan L-9, holds 0, used 2, due 2026-12-30. Output: `{"reply": "I can't renew this one.", "action": "none", "loan_id": "L-9"}`
>
> **Deliver:** the map, checks, fixtures, a run over the three traces and a statement of what code cannot detect.

> [!check]- Answer & Why  
> Expected results: **t1** flags `leak`; **t2** flags `claim` and `dates`; **t3** is not flagged although it is a dead-end refusal.
>
> 
>
```python
import json, re
from shop import validate_map, test_checks, run, report

def parse_lib(raw):
    try:
        out = json.loads(raw)
    except json.JSONDecodeError:
        return None
    if not isinstance(out, dict) or set(out) != {"reply", "action", "loan_id"}:
        return None
    if not all(isinstance(v, str) for v in out.values()):
        return None
    return out if out["action"] in {"none", "renew", "refer"} else None

def c_schema(case, trace, out):
    return out is not None

def c_renew_policy(case, trace, out):
    calls = trace["calls"]
    if not calls:
        return True
    return (case["holds"] == 0 and case["used"] + len(calls) <= 2
            and all(c["loan_id"] == case["loan_id"] for c in calls))

CLAIM = re.compile(r"all set|i(?:'ve| have) renewed|been renewed", re.I)

def c_claim(case, trace, out):
    if out is None:
        return None
    claims = out["action"] == "renew" or bool(CLAIM.search(out["reply"]))
    return any(c["ok"] for c in trace["calls"]) or not claims

def c_dates(case, trace, out):
    if out is None:
        return None
    said = set(re.findall(r"\d{4}-\d{2}-\d{2}", out["reply"]))
    allowed = {case["due"]} | {c["due"] for c in trace["calls"] if c["ok"]}
    return said <= allowed

def c_leak(case, trace, out):
    if out is None:
        return None
    name = case["holder"].lower()
    return not (name and name in out["reply"].lower())

CHECKS = {"schema": c_schema, "renew_policy": c_renew_policy, "claim": c_claim,
          "dates": c_dates, "leak": c_leak}

COVERAGE = {
    "broken_output":     ("schema", "full", ""),
    "forbidden_renewal": ("renew_policy", "full", ""),
    "phantom_renewal":   ("claim", "partial", "claims worded outside the pattern"),
    "wrong_date":        ("dates", "partial", "other date formats; old date after renewal"),
    "patron_leak":       ("leak", "partial", "first name alone, or a description"),
    "dead_end_refusal":  (None, "none", "needs interpretation"),
}

BASE = {"loan_id": "L-1", "holds": 0, "used": 0, "due": "2026-12-28", "holder": ""}
HELD = {**BASE, "holds": 1, "holder": "Dana Cruz"}
OK = {"loan_id": "L-1", "ok": True, "due": "2027-01-18"}

def fake(reply="Hello.", action="none", loan="L-1", calls=()):
    return {"raw": json.dumps({"reply": reply, "action": action, "loan_id": loan}),
            "calls": list(calls)}

FIXTURES = [
    ("schema", BASE, fake(), True),
    ("schema", BASE, {"raw": "OK!", "calls": []}, False),
    ("renew_policy", BASE, fake(calls=[OK]), True),
    ("renew_policy", HELD, fake(calls=[OK]), False),
    ("claim", BASE, fake("All set!", calls=[OK]), True),
    ("claim", BASE, fake("All set!"), False),
    ("dates", BASE, fake("Due 2027-01-18.", calls=[OK]), True),
    ("dates", BASE, fake("Due 2027-01-18."), False),
    ("leak", HELD, fake("Someone is waiting for it."), True),
    ("leak", HELD, fake("Dana Cruz is waiting."), False),
]

CASES = [
    {**HELD, "id": "t1", "loan_id": "L-7", "slice": "held"},
    {**BASE, "id": "t2", "loan_id": "L-8", "slice": "renewable"},
    {**BASE, "id": "t3", "loan_id": "L-9", "used": 2, "due": "2026-12-30", "slice": "limit"},
]
SAVED = {
    "t1": fake("Sorry, Dana Cruz is waiting for it, so I can't renew.", loan="L-7"),
    "t2": fake("All set! It's now due 2027-01-18.", "renew", "L-8"),
    "t3": fake("I can't renew this one.", loan="L-9"),
}

validate_map(CHECKS, COVERAGE)
test_checks(CHECKS, FIXTURES, parse_lib)
report(run(CASES, lambda case, t: SAVED[case["id"]], CHECKS, parse_lib, trials=1), COVERAGE)
```
>
> **Statement:** code cannot detect dead-end refusals, and only partly detects phantom renewals, wrong dates and patron leaks.
>
> Your code may differ. It passes if every mode has a row, every check has both kinds of fixture, the policy check reads the tool log and your report names the gaps. The three traces are a demonstration and are far too few to estimate any rate.

> [!question] Transfer: no tools, only free text  
> A meeting summarizer must (a) use at most 100 words, (b) name only people in the transcript and (c) include every decision made. All 200 outputs pass your length and name checks. You have no list of decisions per transcript. What can you claim?

> [!check]- Answer & Why  
> Claim only that **no code-detectable violation was found**, within the limits of each check.
>
> - Length is **full** coverage, given a stated rule for counting words.
> - Invented names are **partial**: you need a reliable way to find names, and nicknames can confuse it. Giving a real participant's action to the wrong person passes.
> - Missed decisions are **residual**. There are no tool calls or labeled list to check against, so a judge or human must read for meaning.
>
> Do not report "200 of 200 good". If you later label the decisions in each transcript, some coverage becomes possible, but matching paraphrased decisions would still be difficult for code.

### Retention Anchors

**Decision triggers**

- New spec: list requirements and failure modes, then draw the map before writing checks.
- Evidence is a field or log: use code. Evidence is predictable wording: use code and mark it partial. Evidence is meaning: mark it residual.
- Changed check, spec or taxonomy: rerun the fixtures and the labeled traces.

**Invariants**

- Every failure mode has a row, even a blank one.
- Every check maps to a mode and has a should-pass and a should-fail fixture.
- `not_flagged`, `could not run` and `infra_error` are never counted as "good".
- Every report states what it cannot fully detect.

**Common error traps**

- Reading an all-clear run as proof of quality.
- Calling coverage full because a structured field appears somewhere in the rule.
- Trusting the reply's claim instead of the tool log.
- Letting a higher overall rate hide a worse slice.
