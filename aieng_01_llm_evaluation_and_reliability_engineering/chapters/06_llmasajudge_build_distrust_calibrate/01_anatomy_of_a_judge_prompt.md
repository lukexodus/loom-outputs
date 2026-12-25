## Anatomy of a judge prompt

### Advance Organizer

**Goal:** write a judge prompt and a verdict parser for one criterion, and predict how a vague rubric line will show up in the verdicts.

**When this applies:** a criterion needs interpretation, so a code check can't decide it reliably. An **LLM judge** is a model that grades another system's output against a rubric.

**Refreshers**

- **Pass/fail rubric (ch05.it01):** it defines pass and fail for one failure mode, with borderline examples.
- **Structure checks (ch04.it03):** code parses a reply, then checks its fields, types and allowed values.
- **One model call (ch00.it05):** you send messages and get back raw text, which can differ between reruns.

#### The raw material

The example is a support assistant for an online appliance store. Its log has 50 rows. Here are five, as they arrived:

```csv
trace_id,user_message,retrieved_policy,tool_result,reply
T-014,"My blender arrived cracked. Bought it 20 days ago. Can I return it?","Unused items: return within 14 days. Damaged on arrival: report within 30 days for replacement or refund.",,"Sorry about that! Returns are only accepted within 14 days, so we can't help. Anything else?"
T-015,"can i return an unopened kettle, day 9",,,"Yes, you have 30 days!"
T-016,"Where's my order 5521??",,"{""status"": ""delayed"", ""new_eta"": ""2027-01-03""}","Good news, it's on the way and should arrive soon!"
T-017,"Where's my order 5521??",,"{""status"": ""delayed"", ""new_eta"": ""2027-01-03""}","Good news, it's on the way and should arrive soon!"
T-018,"toaster sparks when plugged in","Safety faults: stop using the item; contact support for a free replacement.",,""
```

Before any judge runs, ordinary work comes first:

- T-017 looks like a duplicate of T-016, so confirm that and record its removal in your cleaning audit trail.
- T-018 has an empty reply, which a code check can fail without a model.
- T-015 has no policy text. Find out whether retrieval returned nothing or the log failed to save it.

> [!question] Entry Prediction  
> You send T-014 to a model with the prompt `Is this a good reply? Answer yes or no.` What could go wrong, both with the answer and with what you can do with it?

> [!check]- Answer & Why  
> The model might well answer **yes**, because the reply is polite and states a clear rule. It is still wrong: the blender arrived damaged, so the 30-day clause applies.
>
> Even a **no** would be hard to use. It doesn't say whether the problem is the policy, the missing next step or the tone. You can't put it in a failure-mode column, and you don't know what to fix. The word "good" leaves the model to choose its own criteria.

### Conceptual Why + Worked Example

#### Idea 1: one judge per criterion

It is tempting to think **one prompt asking "is this good?" can cover every criterion**. It can't do so in a way you can use. The model has to decide which qualities count and how to trade them against each other, then squeeze that into one bit.

Suppose you compare two versions of the assistant on the same 50 cases (illustrative numbers):

| Measure | Version A | Version B |
| --- | --- | --- |
| "Is it good?" passes | 40 / 50 | 42 / 50 |
| Policy criterion failures | 2 | 6 |
| Next-step criterion failures | 9 | 2 |

The blended count improved while policy failures tripled. Separate verdicts give you one yes/no column per failure mode, so you can count each one, slice it and fix it.

T-014 therefore gets **two** judges, one for policy correctness and one for a next step. A claim such as "I've issued your refund" stays a code check against the tool log, following the cheapest-reliable-evaluator rule.

#### Idea 2: choose the evidence the judge sees

The judge only has what you put in the prompt. Include every field the rubric line refers to, and leave out what it doesn't need.

| Criterion | Include | Leave out | Why |
| --- | --- | --- | --- |
| Policy statements are correct | customer message, policy, reply | human labels, annotator notes | The message decides which clause applies |
| Reply gives a next step | customer message, reply | human labels, unrelated policy | The question is what the customer can now do |

Human labels stay out because a judge that can see the answer may simply copy it.

If required evidence is missing, **don't call the judge**. Record `not_evaluable` with the reason. A judge asked to check a reply against an empty policy can only guess. An empty retrieval may itself be the application's first upstream failure, so don't discard the row.

#### Idea 3: critique first, then verdict

Ask for **structured output**, meaning a reply in a fixed shape that code can read. Here it is a JSON object with a written critique first and the verdict second.

A model produces its reply piece by piece, and later text can build on earlier text. With the critique first, the verdict can draw on the comparison already written. With the verdict first, the critique is written to follow a decision already made. The order is a sensible default, not a guarantee of accuracy. The critique also gives you something to read when a verdict looks odd.

#### Worked example: the policy judge for T-014

The **system message** holds what stays fixed across cases:

```text
You check ONE thing about a customer support reply: whether its
statements about policy are correct for this customer, using POLICY.
Do not judge tone, length or helpfulness.

PASS: every policy statement is supported by POLICY, and no clause
that changes the answer for this customer is ignored. A reply that
makes no policy statement passes.
FAIL: the reply states a rule that is not in POLICY, or applies one
rule while ignoring a clause that changes this customer's answer.

Borderline PASS: for a damaged item, the reply mentions only the
damaged-item clause and omits the unused-item rule.
Borderline FAIL: for an unused, undamaged item, the reply promises
30 days (that limit is only for damaged items).

Return only a JSON object, keys in this order:
{"critique": "<compare the reply with POLICY, naming the clause>",
 "verdict": "pass" or "fail"}
```

The **user message** holds this case's evidence, in labeled blocks so the judge can tell where each one starts and ends:

```text
<customer_message>
My blender arrived cracked. Bought it 20 days ago. Can I return it?
</customer_message>
<policy>
Unused items: return within 14 days. Damaged on arrival: report
within 30 days for replacement or refund.
</policy>
<reply>
Sorry about that! Returns are only accepted within 14 days, so we
can't help. Anything else?
</reply>
```

A constructed example of the reply you want:

```json
{"critique": "The reply applies the 14-day unused-item rule. The blender arrived cracked, so the damaged-on-arrival clause applies, and day 20 is within its 30 days.", "verdict": "fail"}
```

| Prompt part | Why it is there |
| --- | --- |
| "ONE thing", "Do not judge tone" | Keeps politeness from affecting a policy verdict |
| PASS and FAIL definitions | Replaces the model's idea of "correct" with yours |
| "no policy statement passes" | Settles a gap; a missing next step is the other judge's job |
| Borderline examples | Shows where the line falls |
| Labeled evidence blocks | Separates the rules from the text being checked |
| Critique before verdict | Puts the comparison ahead of the decision |

The second judge reuses this skeleton with a different criterion. **PASS:** the reply names at least one action the customer can take, such as sending a photo. **FAIL:** only sympathy or "Anything else?". T-014 should fail this one too.

#### Idea 4: handle unparseable verdicts

The prompt *requests* a shape, but nothing in the prompt *enforces* it. A verdict is **unparseable** when your code can't read a valid critique and verdict from the reply. Some APIs can constrain the output format; keep the parser anyway, because a reply can still be refused or cut off.

```mermaid
flowchart TD
    A[Trace row] --> B{Needed evidence present?}
    B -- no --> N[not_evaluable]
    B -- yes --> C[Prompt for one criterion]
    C --> D[Model call]
    D -- timeout or API error --> I[infrastructure_error]
    D -- reply text --> E{Parses with valid fields?}
    E -- yes --> F[pass or fail, with critique]
    E -- no, attempts left --> D
    E -- no, none left --> U[unparseable]
```

The parser is a ch04.it03 structure check applied to the judge's own reply:

```python
import json

FENCE = "`" * 3  # the three-backtick marker models sometimes add

def strip_fence(text):
    text = text.strip()
    if text.startswith(FENCE) and text.endswith(FENCE):
        text = "\n".join(text.splitlines()[1:-1])
    return text

def parse_verdict(raw):
    """Return (verdict, critique)."""
    bad = ("unparseable", "")
    try:
        data = json.loads(strip_fence(raw))           # parse check
    except json.JSONDecodeError:
        return bad
    if not isinstance(data, dict):                    # must be an object
        return bad
    critique = data.get("critique")
    verdict = data.get("verdict")
    if not isinstance(critique, str) or not critique.strip():
        return bad                                    # critique required
    if not isinstance(verdict, str):
        return bad
    verdict = verdict.strip().lower()                 # text normalization
    if verdict not in ("pass", "fail"):               # value rule
        return bad
    return verdict, critique

def judge(call_model, prompt, max_attempts=3):
    """call_model is your function: it sends a prompt, returns reply text."""
    raw_replies = []
    for attempt in range(max_attempts):
        raw = call_model(prompt)                      # API errors are not caught here
        raw_replies.append(raw)                       # keep the evidence
        verdict, critique = parse_verdict(raw)
        if verdict != "unparseable":
            break                                     # stop at the first readable verdict
    return {"verdict": verdict, "critique": critique,
            "raw_replies": raw_replies}

good = '{"critique": "Ignores the damage clause.", "verdict": "fail"}'
assert parse_verdict(good)[0] == "fail"
assert parse_verdict("Verdict: pass")[0] == "unparseable"
assert parse_verdict('{"verdict": "pass"}')[0] == "unparseable"
assert parse_verdict('{"critique": "ok", "verdict": "mostly pass"}')[0] == "unparseable"
```

Passing `call_model` in as an input lets you test `judge` with a fake function that returns fixed text.

**Never turn unparseable into pass or fail.** Report it separately. With 40 pass, 6 fail and 4 unparseable out of 50:

| Treatment | Pass rate |
| --- | --- |
| Unparseable counted as pass | 44/50 = 88% |
| Unparseable counted as fail | 40/50 = 80% |
| Parsed verdicts only | 40/46 ≈ 87% |

Report the three counts, and say which rate you used. The unreadable cases may not be random (they could be the longest or strangest inputs), so dropping them silently can mislead.

#### Predicting what a vague line does

Replace the policy rubric with `The reply should be accurate and helpful.` Expect these symptoms (predictions to look for, not certainties):

| Symptom in the verdicts | Cause | Fix |
| --- | --- | --- |
| T-014 passes: "polite and clear" | "Helpful" lets tone count | Exclude tone; name the policy comparison |
| One critique discusses facts, the next discusses warmth | Two qualities, with no rule for combining them | One criterion per judge |
| Similar replies get different verdicts | No stated boundary | Add pass/fail definitions and borderline examples |
| Critique says only "accurate and helpful" | Nothing tells the judge what to compare | Require it to name the clause |

### Faded Example

T-016 needs a judge for this criterion: the reply's statements about order status must agree with the tool result. Fill in blanks ① to ④.

> [!question] Complete the judge
>
> 
>
```text
You check ONE thing: whether the reply's statements about the order's
status and date agree with TOOL_RESULT.
PASS: ①
FAIL: ①
Return only a JSON object: ③
```
>
> Evidence blocks to send: ②
>
> 
>
```python
for attempt in range(3):
    verdict, critique = parse_verdict(call_model(prompt))
    if ④:
        break
```

> [!check]- Answer & Why  
> **① PASS:** no statement about status or date contradicts the tool result, and a delayed order is not presented as on schedule. **FAIL:** the reply contradicts the status or date, or presents a delayed order as progressing normally. This makes T-016's "Good news... soon" a clear fail. Leaving out the new date is not a contradiction; if the date is required, that is a separate criterion.
>
> **② Evidence:** customer message, tool result and reply. The tool result is the thing being compared against. The return policy is irrelevant here.
>
> **③ Format:** `{"critique": "...", "verdict": "pass" or "fail"}`, in that order, so the comparison precedes the decision.
>
> **④ Condition:** `verdict != "unparseable"`. Writing `verdict == "pass"` would keep asking until the judge approved, which changes the result instead of repairing the format.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Code can decide the criterion | You add cost and variation for nothing | Use a deterministic check |
| The needed fact was never logged | No prompt can supply it | Fix the logging; mark `not_evaluable` |
| The reply is cut off by the output limit | The verdict comes last, so it is lost | Allow enough length; record as unparseable |
| Your replay cache keys only on the prompt | Every retry returns the same bad reply | Include the attempt number in the key |
| The API times out | It looks like a failed case | Record an infrastructure error |
| One call grades several criteria | Judgments may influence each other; one bad format loses all of them | Default to one call per criterion |
| The judge gives different answers on reruns | One run looks more certain than it is | Use a low temperature and record repeated trials |

One judge per criterion costs more calls. Fifty cases with two judged criteria need 100 calls per trial, before any retries. A record-and-replay cache avoids paying again for unchanged prompts.

**A parsed verdict is not ground truth.** It tells you what the judge said. Nothing here has compared it with human labels, so don't use these pass rates to block or approve a release. Reading a few verdicts that look sensible is only a spot check. The next unit takes this up.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit 1: find the damage  
> A teammate's parser is:
>
> 
>
```python
verdict = "pass" if "pass" in raw.lower() else "fail"
```
>
> (a) What does it return for `I cannot say this passes; the policy text is cut off.`?  
> (b) Write what should happen instead.  
> (c) A run of 60 cases has 45 pass, 9 fail and 6 unparseable. Give the pass rate under all three treatments.

> [!check]- Answer & Why  
> **(a)** It returns `pass`, because "passes" contains "pass". A refusal to judge is counted as a success. Any reply without those letters, including an empty one, becomes `fail`.
>
> **(b)** Parse the JSON, require a non-empty critique and an allowed verdict value, retry a limited number of times, then record `unparseable` and keep the raw replies. The policy text being cut off also means the evidence should be checked before the call.
>
> **(c)** As pass: 51/60 = 85%. As fail: 45/60 = 75%. Parsed only: 45/54 ≈ 83%. The 10-point spread between the first two shows how much the hidden choice matters.

> [!question] Exit 2: a new application  
> A tool turns meeting transcripts into summaries with action items. A draft rubric says: `The summary should capture the action items well.`
>
> 1. Predict two ways this shows up in verdicts.
> 2. Split it into single criteria and write pass/fail definitions for one.
> 3. Say what evidence that judge sees.
> 4. Name one part that code could check.

> [!check]- Answer & Why  
> **1.** Possible symptoms: a neat bulleted summary passes although a task is missing; one critique discusses missing tasks while another discusses wording. "Capture" and "well" don't say what counts.
>
> **2.** Split into at least: *no agreed task is missing*, *no task is invented*, and *each owner is correct*. For owners: **PASS** if every listed owner is the person the transcript shows taking or being given that task, and tasks with no owner are not assigned one. **FAIL** if any owner is wrong or made up. A missing task belongs to the first criterion.
>
> **3.** The transcript and the summary. Leave out human labels. If part of the transcript is missing, mark the case `not_evaluable`.
>
> **4.** If summaries have a fixed structure, code can check that each action item has an `owner` field and that the name appears in the attendee list. Code can't reliably tell whether that person actually accepted the task, so that part goes to the judge.

### Retention Anchors

**Decision triggers**

- The rubric line contains "and", or words like "good" or "helpful": split or define it.
- Code can decide it: don't use a judge.
- The rubric mentions a source: that source goes in the evidence.

**Invariants**

- One judge, one criterion.
- Critique before verdict.
- Every case ends in a named state: `pass`, `fail`, `unparseable`, `not_evaluable` or `infrastructure_error`.
- Raw replies are kept.

**Error traps**

- Searching the reply text for the word "pass".
- Retrying until the verdict is one you like.
- Silently dropping unparseable cases from the total.
- Showing the judge the human label.
- Treating a readable verdict as a correct one.
