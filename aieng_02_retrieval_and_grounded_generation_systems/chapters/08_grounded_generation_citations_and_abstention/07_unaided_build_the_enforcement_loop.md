## Unaided Build: The Enforcement Loop

> **[Inference] Label for the whole unit:** it contains some unverified statements about how models behave, marked where they appear. The scenarios and numbers are invented for teaching. I ran the code with scripted stand-ins for the model and the support checker, not with a real model.

### Advance Organizer

**Goal.** Build the last gate between a language model and a user: **generate, validate, repair once, else abstain**, and record why anything was blocked.

**When it applies.** Use it when an answer must be backed by retrieved evidence and showing a wrong answer is worse than showing none. Retrieval and permission filtering have already run.

**What you need first.** The loop only *decides what to do* with check results, so the checks come before the loop.

| Earlier unit | One-sentence refresher |
| --- | --- |
| Latency budgets and timeouts (ch06.it07) | A request has a time limit, slow calls get timeouts, and some stages must block rather than be skipped. |
| Mechanical citation checks (ch08.it03) | Plain code confirms that cited IDs were supplied, claims are cited, and quotes and numbers appear in the cited text. |
| Claim-level support (ch08.it04) | Each small factual claim is checked against only the text it cites. |
| Abstention threshold (ch08.it06) | An evidence score below a tuned cutoff means "do not answer". |

**Words used here.** A **draft** is model output that nobody has seen yet. The **judge** is your support checker, which can be wrong. A **repair** is a second draft, written after telling the model what failed.

> [!question] Entry Prediction  
> A teammate writes: `while not passes(draft): draft = generate(question, context)`.  
> A user asks something the retrieved documents do not cover. What can happen?

> [!check]- Answer & Why  
> There are two bad endings. The loop may never finish, so cost and waiting grow without limit. Or some draft eventually gets past an imperfect check and is shown. "Keep trying until it passes" searches for text that the checker accepts, which is not the same as text that is true.

### Conceptual Why + Worked Example

#### Start with the failure

A user asks: **"What is the warranty on pump PX-410?"** Retrieval returns two permitted chunks:

- `C1`: "Warranty > PX-400 pumps: warranty is 24 months from delivery."
- `C2`: "Warranty > PX-410 pumps: warranty is 12 months from delivery."

The model writes: "The PX-410 warranty is **24** months from delivery. [C1]"

The answer is fluent and cited, and it is wrong. This is look-alike identifier confusion. If your code shows text first and checks it later, the user has already read "24".

#### The shape of the fix

```mermaid
flowchart TD
    A["Permission-filtered evidence"] --> G{"Evidence score high enough?"}
    G -- no --> Z["Abstain and record why"]
    G -- yes --> P{"Still permitted and enough time?"}
    P -- no --> Z
    P -- yes --> D["Generate a draft"]
    D --> M{"Model says it cannot answer?"}
    M -- yes --> Z
    M -- no --> V{"All checks pass?"}
    V -- yes --> F{"Still permitted and in time?"}
    F -- yes --> S["Show answer"]
    F -- no --> Z
    V -- no --> R{"Was this the repair?"}
    R -- yes --> Z
    R -- "no, send hint" --> P
```

Any timeout or crash along the way also ends at **Abstain**.

#### Three new ideas

1. **Validation before display.** A draft stays hidden until every check passes. A check run after display can only report damage.
2. **Bounded repair attempt.** A failed draft gets exactly one more try, and only if time remains. The second draft faces the same full checks.
3. **Fail-closed fallback to abstention.** "Fail closed" means that when you cannot confirm a pass, you treat it as a block. A crashed judge has not approved anything.

> [!question] Checkpoint  
> The judge times out. A teammate says, "The draft is probably fine, show it." Which idea does this break?

> [!check]- Answer & Why  
> It breaks fail-closed, and also validation before display. "Probably fine" means unchecked. A timeout tells you nothing about whether the claim is supported.

#### Step 1: the checks

We run cheap, predictable checks first. If code can already see a missing number, there is no reason to pay for the judge.

In the code, `context` is a dictionary from chunk ID to text. A **regular expression** (`re`) is a text pattern, used here to find numbers and quoted words.

```python
import json
import re
import time

ABSTAIN = "I can't answer that from the documents available to you."

def numbers(text):
    return set(re.findall(r"\d+(?:\.\d+)?", text))

def parse(draft):
    """Return a list of (text, cites), or None if the model itself abstained."""
    data = json.loads(draft)
    if not isinstance(data, dict):
        raise ValueError("not an object")
    if data.get("abstain") is True:
        return None
    claims = [(c["text"], c["cites"]) for c in data["claims"]]
    if not claims:                       # an empty list must not "pass"
        raise ValueError("no claims")
    for text, cites in claims:
        if not isinstance(text, str) or not isinstance(cites, list):
            raise ValueError("wrong types")
    return claims

def check(claims, context, judge, time_left):
    """Return None if every claim passes, else (reason, claim_no, hint)."""
    for n, (text, cites) in enumerate(claims, 1):    # cheap checks first
        if not cites:
            return "UNCITED", n, f"claim {n} has no citation"
        if any(i not in context for i in cites):
            return "UNKNOWN_ID", n, f"claim {n} cites an ID you were not given"
        cited = " ".join(context[i] for i in cites)
        missing = numbers(text) - numbers(cited)
        if missing:
            return "NUMBER_MISMATCH", n, f"claim {n}: {sorted(missing)} not in its cited text"
        if any(q not in cited for q in re.findall(r'"([^"]+)"', text)):
            return "QUOTE_MISMATCH", n, f"claim {n} quotes words not in its cited text"
    for n, (text, cites) in enumerate(claims, 1):    # costly check last
        ok = judge(text, [context[i] for i in cites], timeout_s=time_left())
        if ok is not True:                           # "no" or None must not pass
            return "UNSUPPORTED", n, f"claim {n} is not supported by its cited text"
    return None
```

#### Step 2: the loop

`generate` calls your model and puts instructions, evidence, question and any hint in separate parts of the prompt. `allowed(id)` asks the source of truth whether this user may still read a chunk. `clock` is a **monotonic clock**, a timer that never jumps backwards.

```python
def answer(question, context, evidence_score, threshold, generate, judge,
           allowed, budget_s=8.0, min_attempt_s=3.0, clock=time.monotonic):
    record = {"context_ids": list(context), "blocked": [], "outcome": None}
    deadline = clock() + budget_s

    def time_left():
        return deadline - clock()

    def still_allowed():    # EVERY chunk the model reads, not only cited ones
        return all(allowed(i) is True for i in context)

    def abstain(outcome):
        record["outcome"] = outcome
        return ABSTAIN, record

    try:
        if evidence_score < threshold:
            return abstain("LOW_EVIDENCE")           # no model call at all
        feedback = None
        for attempt in (1, 2):                       # first draft + ONE repair
            if not still_allowed():
                return abstain("NOT_AUTHORIZED")     # never repaired
            if time_left() < min_attempt_s:
                return abstain("NO_TIME_TO_GENERATE")
            draft = generate(question, context, feedback, timeout_s=time_left())
            try:
                claims = parse(draft)
            except (ValueError, KeyError, TypeError):
                problem = "BAD_FORMAT", None, "reply was not the required JSON"
            else:
                if claims is None:
                    return abstain("MODEL_ABSTAINED")    # do not push it to answer
                problem = check(claims, context, judge, time_left)
            if problem is None:                      # last gates before display
                if not still_allowed():
                    return abstain("NOT_AUTHORIZED")
                if time_left() < 0:
                    return abstain("DEADLINE_PASSED")
                record["outcome"] = "SHOWN"
                return " ".join(f"{t} [{', '.join(c)}]" for t, c in claims), record
            reason, claim_no, feedback = problem
            record["blocked"].append(
                {"attempt": attempt, "reason": reason, "claim": claim_no})
        return abstain("REPAIR_FAILED")
    except TimeoutError:
        return abstain("TIMEOUT")
    except Exception as error:                       # a broken check is not a pass
        return abstain("ERROR_" + type(error).__name__)
```

Why does `still_allowed` check uncited chunks too? The model read all of them, so any of them may have shaped the wording.

#### Step 3: trace the pump question

The budget is 8 seconds for drafting and checking. A repair needs at least 3.

| Moment | What happens | Time used |
| --- | --- | --- |
| Draft 1 | Says 24 months, cites `C1` | 2.4 s |
| Mechanical check | "410" is not in `C1`, so `NUMBER_MISMATCH` | about 0 s |
| Repair allowed? | 5.6 s left, which is at least 3 |  |
| Draft 2 | Says 12 months, cites `C2` | 4.8 s |
| All checks | Pass, including the judge (0.6 s) | 5.4 s |

The user sees only: "The PX-410 warranty is 12 months from delivery. [C2]"

The record keeps the blocked attempt:

```python
{"context_ids": ["C1", "C2"],
 "blocked": [{"attempt": 1, "reason": "NUMBER_MISMATCH", "claim": 1}],
 "outcome": "SHOWN"}
```

It stores IDs and reason codes, **not chunk text or claim text**, so the log does not become a second copy of restricted material. The user gets the same abstention sentence for every reason. The specific reason stays internal.

#### Why only one repair?

Suppose a question has no support in the evidence, and the judge wrongly passes an unsupported draft 5% of the time. Call that chance $p = 0.05$. **Assume** each try is independent. The chance that at least one of $n$ tries slips through is:

$$
1-(1-p)^n
$$

Read $(1-p)^n$ as "0.95 multiplied by itself $n$ times", the chance that every try is caught.

| Tries allowed | Chance an unsupported answer is shown |
| --- | --- |
| 1 | 5% |
| 2 | 9.75% |
| 10 | about 40% |
| 20 | about 64% |

Even one repair has a price. You accept it because it can rescue answerable questions, like the pump example. Real tries are unlikely to be independent, so your numbers will differ. Still, adding tries can never *lower* the chance that a bad draft gets through.

[Inference] Based on observed patterns, naming the failed check often helps a model fix that item, but it can also lead the model to reword around the check. I cannot verify how often either happens with your model.

### Faded Example

A user asks about returning item K-7. The score passes the threshold, and the context is:

`C1`: "Returns > Item K-7: return within 14 days of delivery."

Draft 1 says: "Item K-7 can be returned within 30 days of delivery." and cites `C1`.

**Step 1 (done for you).** The format parses, the claim has a citation, and `C1` was supplied.

> [!question] Step 2  
> Which check blocks the draft, and what hint is produced?

> [!check]- Answer & Why  
> `NUMBER_MISMATCH`: `claim 1: ['30'] not in its cited text`. The "7" from "K-7" appears in `C1`, but "30" does not. The judge is never called.

> [!question] Step 3  
> Draft 1 took 5.5 s of the 8 s budget, and a repair needs 3 s. What does the user see, and what is recorded?

> [!check]- Answer & Why  
> Only 2.5 s remain, so there is no repair. The user sees the standard abstention. The record holds the blocked attempt, with outcome `NO_TIME_TO_GENERATE`. A repair that probably cannot finish only makes the user wait longer for the same refusal.

> [!question] Step 4  
> Now draft 1 took only 2.5 s. The repair says: "Item K-7 can be returned after delivery." and cites `C1`. Does it pass? Is it a good answer?

> [!check]- Answer & Why  
> It passes the mechanical checks, because its only number, 7, is in `C1`. [Inference] Based on observed patterns, a model-based judge may also accept it, since it is a weaker version of the source. It is still a poor answer because it dropped the 14-day limit. These checks test **support**, not **completeness**. You need a separate test for completeness.

> [!question] Step 5  
> Complete the line so that `"no"`, `None` and `"maybe"` all block: `if ______:`

> [!check]- Answer & Why  
> `if ok is not True:`. In Python, any non-empty string counts as true, so `if not ok:` would let the reply `"no"` pass.

### Boundary Conditions & Failure Modes

#### The loop cannot fix retrieval

A repair reuses the same context. Evidence that never arrived stays missing.

| Upstream failure | Fix it here, not in the loop |
| --- | --- |
| Dense search misses an exact ID | Keep BM25 alongside dense search and fuse the ranks. Dense retrieval does not replace it. |
| A fixed-size split leaves `PX-410 | 12 | 36` with no headers | Chunk by structure and repeat table headers. |
| Permission filtering after top-k removes every candidate | Filter during search. |
| Restricted text reaches the prompt | Enforce permissions before assembly. The loop's second check is only a backup. |

A reason code names **the check that fired**, not the root cause. `UNSUPPORTED` on the headerless table looks like a model problem, but chunking caused it. Using a test query with a known gold evidence span, look in the per-stage trace to see whether that span reached the context.

#### Where the loop itself breaks

- **Judge error.** It can pass unsupported claims and block good ones. Measure it against claims you have checked by hand.
- **Judge outage.** Everything abstains. That is intended, but raise an alert when `ERROR_` or `TIMEOUT` outcomes climb.
- **Calls that ignore `timeout_s`.** The final deadline check stops a late answer from being shown, but the user still waits. Your real calls must enforce their timeouts.
- **Streaming** (showing words as they are produced). It conflicts with validation before display. Show a progress message instead.
- **Number formats.** This simple pattern treats "1,000" and "1000" differently, and it does not see "twelve" at all.
- **Trimming failed claims.** Do not silently delete one and show the rest. Removing "except opened items" can reverse the meaning.
- **Wrong or outdated sources.** A claim can match its source faithfully and still be false in reality.
- **Caching.** Cache only shown answers, with the permission scope and index version in the key.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unaided build  
> Close the worked example. Write `answer()` and its checks in plain Python. For each case, state the outcome and the number of model calls, then test your code. Assume time is plentiful unless stated.
>
> 1. The evidence score is below the threshold.
> 2. Draft 1 cites `C9`, which was not supplied. Draft 2 is correct.
> 3. The model replies `{"abstain": true}`.
> 4. Both drafts are unsupported.
> 5. Permission for an **uncited** chunk is revoked while the model is writing.
> 6. The judge raises a `RuntimeError`.
> 7. The judge returns the string `"no"` for both drafts.

> [!check]- Answer & Why
>
| Case | Outcome | Calls | Why |
| --- | --- | --- | --- |
| 1 | `LOW_EVIDENCE` | 0 | Generating could only create risk. |
| 2 | `SHOWN`, with `UNKNOWN_ID` logged | 2 | A citation error is worth one repair. |
| 3 | `MODEL_ABSTAINED` | 1 | Retrying would pressure the model to answer. |
| 4 | `REPAIR_FAILED` | 2 | The limit is reached. |
| 5 | `NOT_AUTHORIZED` | 1 | The draft was shaped by text the user may no longer read. |
| 6 | `ERROR_RuntimeError` | 1 | No verdict from the judge means no display. |
| 7 | `REPAIR_FAILED` | 2 | Only exactly `True` passes. |

> [!question] Problem 2: find the faults  
> Find at least five. Then, if an unsupported draft slips through 10% of the time (independent tries), what is the chance of showing one after 1, 2 and 5 tries?
>
> 
>
```python
def answer(question, context):
    while True:
        draft = generate(question, context)
        try:
            claims = json.loads(draft)["claims"]
            if all(judge(c["text"], [context[i] for i in c["cites"]]) for c in claims):
                return draft
        except TimeoutError:
            return draft
        except Exception:
            continue
```

> [!check]- Answer & Why  
> Faults include:
>
> - There is no limit on tries or time.
> - A judge timeout **shows the unchecked draft**, so it fails open.
> - An empty claim list passes, because `all([])` is `True`.
> - A reply of `"no"` from the judge counts as true.
> - A model's `{"abstain": true}` raises an error and triggers endless retries.
> - There is no evidence threshold, permission recheck, mechanical check or record.
>
> The chances are 10% for one try, 19% for two, and about 41% for five.

> [!question] Transfer: nobody is waiting  
> An overnight job drafts product descriptions from specification sheets and publishes them automatically. No user is watching, and time is plentiful. What do you keep, and what do you change?

> [!check]- Answer & Why  
> **Keep** checking before publication, fail-closed behavior and reason records. "Display" now means "publish".
>
> **Keep the retry limit.** Spare time removes the waiting problem, but more tries still give bad drafts more chances to slip through, and still cost money.
>
> **Change** the time limits, which can be looser, and the fallback: hold the item unpublished and send it to a person, with the reason code. Also check that required facts, such as safety limits, are present, because support checks do not test completeness.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Weak evidence | Abstain without generating. |
| A first failed draft, with time left | Repair once with a specific hint. |
| A second failed draft | Abstain. |
| A permission failure | Abstain at once. |
| A timeout or crash | Abstain and record it. |

**Invariants** (rules that must always hold)

- Nothing is shown unless it passed every check.
- There are at most two drafts per request.
- Every block leaves a reason code, without restricted text.

**Error traps**

- "Retry until it passes" is not safe.
- A passing answer is not necessarily complete or correct.
- A repair cannot recover missing evidence.
