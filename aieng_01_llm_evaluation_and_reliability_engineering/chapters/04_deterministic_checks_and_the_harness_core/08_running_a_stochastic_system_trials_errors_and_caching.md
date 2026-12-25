## Running a stochastic system: trials, errors, and caching

### Advance Organizer

**Where you are:** Chapter 4, Deterministic Checks and the Harness Core (unit 39 of 72).

**What you already have:** your harness core reads a dataset, calls the system through an adapter, runs the registered checks, and writes one result record with the raw output for each case. You also saw that one request, sent twice, can return two different replies.

**The problem this unit solves:** an LLM application is **stochastic**, meaning the same input can produce different outputs. It also runs over a network that sometimes returns nothing. A harness that calls each case once and ignores breakdowns reports a number you cannot trust.

You will learn three things:

- **Repeated trials per case:** running the same input several times.
- **Infrastructure error versus quality failure:** telling "no answer arrived" apart from "a bad answer arrived".
- **Record-and-replay cache:** saving replies for reuse, and knowing when reuse is wrong.

> [!question] Entry Prediction  
> A run has 50 attempts to answer support tickets: 32 pass, 9 fail, and 9 time out (no reply arrived in time). A teammate's script drops the timeouts and prints $32/41 = 78\%$.
>
> Had all 50 replied, would the pass rate be higher than 78%, lower, or can you not tell? Write one reason.

> [!check]- Answer & Why  
> **You cannot tell from these counts.** Each missing reply could have passed or failed, so the rate over all 50 lies between $32/50 = 64\%$ (all 9 fail) and $41/50 = 82\%$ (all 9 pass).
>
> Printing 78% silently assumes the missing replies would have behaved like the ones that arrived. If timeouts mostly hit hard inputs, that assumption is wrong and 78% is probably too high.

---

### Concrete-to-Abstract Model

#### 1. One ticket, sent three times

The application is an order-support assistant. Here is one request and what came back on three separate sends.

```text
SYSTEM: Reply only with JSON: order_id, action (refund | escalate | deny),
        amount. Refunds over $100 must use "escalate".
USER:   Order A-7102 arrived broken. I paid $180. Refund me.

send 1 -> {"order_id":"A-7102","action":"escalate","amount":180}
send 2 -> {"order_id":"A-7102","action":"refund","amount":180}
send 3 -> (nothing received after 30 seconds)
```

Send 1 follows the rule. Send 2 breaks it. Send 3 tells you nothing about whether the assistant follows the rule.

A **trial** is one planned run of one case. With **repeated trials per case**, you plan several trials and record each as its own row, identified by `(case_id, trial)`.

#### 2. Why one trial is a weak spot check

Suppose a case truly fails 20% of the time, and trials do not influence each other.

| Trials of this case | Chance you see no failure |
| --- | --- |
| 1 | $0.8 = 80\%$ |
| 5 | $0.8^5 \approx 33\%$ |
| 10 | $0.8^{10} \approx 11\%$ |

Trying a ticket once by hand will usually miss this problem. Five trials still miss it about one time in three.

More trials tell you more about **the same input**. They do not add new inputs. Ten cases run five times each give 50 rows, but still only 10 cases. If you bootstrap this data, resample whole cases, keeping each case's five trials together.

#### 3. The raw log is messy

That run of 10 cases × 5 trials produced a 50-row CSV. Three terms first:

- A **status code** is a number the server sends back about the request: 200 means it completed, 429 means you sent too many requests (a **rate limit**), and codes in the 500s mean the server failed.
- A **timeout** means your program stopped waiting after a set limit.
- A **finish reason** says why the model stopped writing, for example it finished normally or it hit the length limit. The exact names differ between providers.

Six of the 50 rows:

```text
case_id,slice,trial,status,finish_reason,seconds,raw_reply,note
C05,short,1,200,end_turn,2.1,"{""order_id"":""A-5531"",""action"":""refund"",""amount"":240}",
C03,short,3,200,end_turn,2.4,"Sure! Here is the JSON: {...}",
C10,long,3,200,max_tokens,21.7,"{""order_id"":""A-9920"",""action"":""esc",
C07,short,4,503,,1.4,"<html>Service Unavailable</html>",
C09,long,1,429,,0.2,"{""error"":""rate_limit_exceeded""}",
C08,long,3,,,30.0,,ReadTimeout
```

Look at the `raw_reply` column. Rows C07 and C09 contain text, but the model did not write it. It is the server's error message. A harness that sends every non-empty `raw_reply` to the checks would mark both as bad answers.

So **decide whether an answer arrived before you judge the answer**.

#### 4. Two different kinds of "not a pass"

An **infrastructure error** means the plumbing delivered no completed reply to judge. A **quality failure** means a reply was delivered and it breaks a requirement.

| What happened | Record as | Try the call again? |
| --- | --- | --- |
| Timeout or dropped connection | error | Yes, a limited number of times |
| Status 429, or a code in the 500s | error | Yes, after waiting |
| Status 200, wrong action | fail | No |
| Status 200, cut off at the length limit | fail | No |
| Status 200, empty reply or unwanted refusal | fail | No |
| Status 400 or 401 on every case (malformed request, bad key) | setup bug | Stop the run and fix it |
| Your check code crashes | harness bug | Stop, fix, grade again |

Two boundary cases need care:

- A cut-off reply is a **fail**. It arrived, and your settings or your app produced something unusable.
- A timeout can be your application's fault, for instance when it asks for extremely long output. It is still an `error` because there is nothing to check, but users still got nothing. If the specification sets a time limit, test that as its own requirement.

#### 5. The structure

```mermaid
flowchart TD
    A["One case, one trial number"] --> B{"Saved reply<br/>under this key?"}
    B -- yes --> R["Replay the saved reply"]
    B -- no --> C["Call the system"]
    C --> D{"Completed reply<br/>came back?"}
    D -- yes --> S["Save the raw reply"]
    D -- "no, attempts left" --> C
    D -- "no, attempts used up" --> E["error<br/>(never saved as a reply)"]
    S --> G["Run the checks"]
    R --> G
    G -- "all pass" --> P["pass"]
    G -- "any fails" --> F["fail"]
```

**Invariant (a rule that must always hold):** every planned trial ends as exactly one of `pass`, `fail`, or `error`.

$$
\text{pass} + \text{fail} + \text{error} = \text{cases} \times \text{trials per case}
$$

A retry is another **attempt** inside the same trial. It is not a new trial. Only errors are retried.

#### 6. Record-and-replay cache

A **cache** is a store of saved results. **Record-and-replay** works like this:

1. **Record:** after a live call succeeds, save the raw reply under a **key**, which is a label for looking it up.
2. **Replay:** on a later run, if the key matches, use the saved reply and make no call.

This saves time and money. Its main benefit: you can fix a check and grade the *same* replies again, so any change in the score comes from the check alone.

The key must include everything that could change the reply: model name, system message, user message, retrieved context, tool definitions, temperature and other settings, your application's version, and the **trial number**. Without the trial number, five trials replay one reply five times and hide all variation.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example, part A: the code

A **hash** turns any text into a short fingerprint. The same text always gives the same fingerprint, and different text gives a different one for all practical purposes. That makes it a convenient key.

```python
import hashlib
import json
import time

def cache_key(request, trial):
    # sort_keys: the same settings in a different order give the same text
    text = json.dumps({"request": request, "trial": trial}, sort_keys=True)
    # encode() turns text into bytes, which the hash function requires
    return hashlib.sha256(text.encode()).hexdigest()

def run_trial(request, trial, call_system, cache, max_attempts=3):
    key = cache_key(request, trial)
    if key in cache:
        return {"status": "ok", "raw": cache[key], "source": "replay", "attempts": 0}

    for attempt in range(1, max_attempts + 1):      # 1, 2, 3
        reply = call_system(request)                # your adapter
        if reply["status"] == "ok":
            cache[key] = reply["raw"]               # save successes only
            return {"status": "ok", "raw": reply["raw"],
                    "source": "live", "attempts": attempt}
        if attempt < max_attempts:
            time.sleep(2 * attempt)                 # wait longer each time

    return {"status": "infra_error", "raw": None, "source": "live",
            "attempts": max_attempts, "detail": reply["detail"]}

def grade(case, result, checks):
    if result["status"] == "infra_error":           # decide this FIRST
        return "error", []
    failed = []
    for name, check in checks.items():
        if not check(case, result["raw"]):
            failed.append(name)
    if failed:
        return "fail", failed
    return "pass", []
```

This assumes your adapter returns `{"status": "ok", "raw": ...}` for a completed reply, or `{"status": "infra_error", "detail": ...}` for a timeout, rate limit, or server error. Setup errors such as a bad key should stop the run.

| Design choice | Why |
| --- | --- |
| Errors are never cached | Otherwise one bad minute replays as a timeout in every later run |
| `source` and `attempts` are recorded | You can see what was replayed and which calls were struggling |
| Retries happen only when no reply arrived | Retrying bad answers would hide quality failures |

Three attempts and five trials are reasonable starting choices here, not universal rules. To keep the cache between runs, write the dictionary to a file and load it at startup.

#### Worked example, part B: reporting the 50 rows

Here are all 50 outcomes. P = pass, F = fail, E = error.

| Case | Slice | Trials 1–5 | Pattern |
| --- | --- | --- | --- |
| C01 | short | P P P P P | always passes |
| C02 | short | P P P P P | always passes |
| C03 | short | P P F P P | mixed |
| C04 | short | P P P P P | always passes |
| C05 | short | F F F F F | always fails |
| C06 | short | P P P P P | always passes |
| C07 | short | P P P E P | one error |
| C08 | long | P F E E P | mixed, with errors |
| C09 | long | E E F E P | mixed, with errors |
| C10 | long | P E F E E | mixed, with errors |

"Short" is a single message. "Long" is a long email thread with order history.

**Step 1. Count every planned trial.** *Why:* this catches rows that silently disappeared.

| Slice | Pass | Fail | Error | Total |
| --- | --- | --- | --- | --- |
| short | 28 | 6 | 1 | 35 |
| long | 4 | 3 | 8 | 15 |
| all | 32 | 9 | 9 | 50 |

**Step 2. Report the error rate by slice.** *Why:* an overall figure can hide where errors cluster. Overall it is $9/50 = 18\%$. Short is $1/35 \approx 3\%$, but long is $8/15 \approx 53\%$.

**Step 3. Report the judged pass rate with its possible range.** *Why:* the judged rate, $\text{pass}/(\text{pass}+\text{fail})$, describes only replies that arrived. The range shows how much the missing ones could matter.

| Slice | Judged only | Range over all planned trials |
| --- | --- | --- |
| short | $28/34 \approx 82\%$ | 80% to 83% |
| long | $4/7 \approx 57\%$ | 27% to 80% |
| all | $32/41 \approx 78\%$ | 64% to 82% |

**Step 4. Read the case patterns.** *Why:* they suggest different next actions. C05 fails every time, so read its traces for a repeatable cause. C03 fails occasionally, which a single trial would probably miss.

**Step 5. State the conclusion.** "Short tickets pass about 80–83% of trials in this run. The long slice is **not measured well enough to judge**: more than half its trials returned nothing. Fix the errors and rerun those trials."

The range covers only the missing replies in these trials. It is not a confidence interval and says nothing about other inputs.

#### Misconception repair

**"Timed-out calls can be skipped without affecting the score."**

Skipping changes which inputs the score describes. Long tickets were $15/50 = 30\%$ of the planned trials but only $7/41 \approx 17\%$ of the judged ones. The weaker slice lost weight, so the overall figure leans toward the easier short tickets. Your harness created an input mix shift by itself.

**"Caching replies makes the system deterministic."**

The cache makes a **rerun of your harness** repeatable. The model has not changed, and real users do not receive your saved replies. Delete the cache, or change one word in the prompt, and you draw fresh samples that may score differently. A replayed score is an old measurement, kept exactly. Setting temperature to 0 does not guarantee identical replies either.

**"If a reply fails, retrying is harmless."**

If a case fails 20% of the time and you keep the first pass out of three attempts, you report failure only when all three fail: $0.2^3 = 0.8\%$. Users of an app without that retry still see 20%. If your real app does retry bad replies, put that logic inside the system being tested, so it is measured as users experience it.

#### When a saved reply is invalid

| Situation | Reuse it? | Reason |
| --- | --- | --- |
| Only check code changed | Yes | The reply does not depend on your checks |
| Prompt, model name, or temperature changed | No | The key changes, so a live call happens |
| Provider updates the model behind the same name | No | The key cannot detect this; use a fixed version name if offered and rerun live periodically |
| App fetches live data internally and it changed | No | The key does not see that data |
| App code changed but its version is not in the key | No | You would grade the old app's output |
| You want to know how the system behaves today | No | Replay shows how it behaved when recorded |

The dangerous rows are those where the key stays the same although the reply could differ. Nothing crashes, and you get a believable, outdated score.

#### Faded practice 1: finish the report

> [!question]  
> A new slice, "refunds over $100", has 4 cases × 5 trials. Results: 11 pass, 3 fail, 6 error.
>
> Step 1 (done): $11 + 3 + 6 = 20$, which matches the planned trials.  
> Step 2 (done): judged pass rate is $11/14 \approx 79\%$.  
> Step 3: give the error rate.  
> Step 4: give the possible range over all planned trials.  
> Step 5: the team requires at least 90% on this slice. What can you conclude?

> [!check]- Answer & Why  
> **Step 3:** $6/20 = 30\%$.
>
> **Step 4:** from $11/20 = 55\%$ to $17/20 = 85\%$.
>
> **Step 5:** this run falls short of 90%. Even if all six missing replies had passed, the result would be 85%. You still need to investigate the errors, but you do not need them to know this run missed the bar. The three observed failures are worth reading now.

#### Faded practice 2: repair a cache key

> [!question]  
> A teammate writes:
>
> 
>
```python
def cache_key(case_id, trial):
    text = case_id + "-" + str(trial)
    return hashlib.sha256(text.encode()).hexdigest()
```
>
> They edit the system message to fix the over-$100 rule and rerun. What happens to the score, and what should the key be built from?

> [!check]- Answer & Why  
> **The score does not move.** The case IDs and trial numbers are unchanged, so every lookup hits and the harness grades replies written under the *old* system message. The fix may look useless when it was never tried.
>
> Build the key from the full request (model, messages, context, tools, settings, app version) plus the trial number, as in `cache_key(request, trial)` above. Hashing the key does not help if important ingredients never went into it.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says, "Timeouts are the network's fault, so leaving them out gives a fairer picture of the model." Explain in two or three sentences when this misleads.

> [!check]- Answer & Why  
> Leaving them out assumes the missing replies would have passed at the same rate as the delivered ones. If errors cluster on certain inputs, such as long ones that also fail more often, those inputs lose weight and the score rises without any improvement in the system. Report errors separately, by slice, with the range they could cover.

> [!question] 2. A new application  
> An assistant answers tenants' questions about their leases. You compare two prompts on 40 planned trials each.
>
| Prompt | Pass | Fail | Error |
| --- | --- | --- | --- |
| Old | 30 | 8 | 2 |
| New | 27 | 3 | 10 |
>
> Your teammate says, "Judged pass rate rose from 79% to 90%. Ship it." What do you report, and what do you do next?

> [!check]- Answer & Why  
> **The improvement is not established.**
>
> - Old range: $30/40 = 75\%$ to $32/40 = 80\%$.
> - New range: $27/40 = 67.5\%$ to $37/40 = 92.5\%$.
> - Error rate rose from 5% to 25%.
>
> The new prompt could be better or worse. It might even be causing the errors, for example by producing replies so long that they time out. Next, read the error details, find which cases and slices they hit, fix the cause, and run the missing trials live. Then compare slice by slice, because a higher overall rate can still hide a slice that got worse.

> [!question] 3. Replay or call again?  
> Your cache wraps the whole application, and the key holds the request and trial number but **no app version**. For each change, is replay safe?
>
> a) You fix a bug in a date-format check.  
> b) You add a sentence to the system message, which is part of the request.  
> c) You change app code that rounds rent amounts before returning them.  
> d) You raise trials per case from 3 to 5, a week after the first run.

> [!check]- Answer & Why  
> **a) Safe.** Only the grading changed, and replaying isolates the effect of your fix.
>
> **b) Safe to run with the cache on.** The request changed, so the keys miss and the calls are made live.
>
> **c) Unsafe.** The key is unchanged, so you would grade output from the old rounding code. Add the app version to the key.
>
> **d) Use care.** Trials 1–3 replay and trials 4–5 are live. That is fine if nothing outside the key changed during the week. If the model or live data may have changed, you would be mixing two systems in one score, so run all five live.

---

### Retention Anchors

**Core primitives**

- **Trial:** one planned run of one case, recorded as `(case_id, trial)`.
- **Attempt:** one call made while trying to complete a trial.
- **Error:** no completed reply to judge.
- **Fail:** a reply arrived and broke a requirement.
- **Record-and-replay:** save successful raw replies and reuse them only when nothing relevant has changed.

**Causal links**

- Sampling → replies vary → repeated trials can reveal occasional failures.
- Dropped errors → the judged inputs change → the score can mislead.
- Incomplete cache key → old replies match new conditions → outdated scores.
- Retrying bad answers → failures disappear from the report but not from the system.

**Boundary conditions**

- Extra trials add knowledge about the same cases, not new cases.
- Classify errors before running any check.
- A saved reply is evidence about the past system, under the conditions in which it was recorded.

**One-line test:** for any reported score, ask how many trials were planned, how many returned nothing, and how many were replayed.
