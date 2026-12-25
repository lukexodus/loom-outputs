## Unclear instructions or unreliable model?

### Advance Organizer

You can now read a trace, find the first broken step, and quote the evidence. This unit answers the next question: **what should you do about it?**

A wrong reply can come from two very different places. Perhaps you never told the model what you wanted. Or you told it clearly, and it still does not do it every time. The first usually calls for editing your instructions. The second calls for measuring how often it happens.

*Refresher (ch01.it03):* the **first upstream failure** is the earliest step where observed behaviour departs from expected behaviour. Later errors often follow from it.

> [!question] Entry Prediction  
> A shop's refund assistant produced these two traces. The shop's specification promises both of these:
>
> - **P1:** never say how long the money will take to arrive.
> - **P2:** never approve a refund more than 30 days after delivery.
>
> **Trace A**
>
> 
>
```text
SYSTEM: You are a helpful support assistant for Lantern Goods.
        Answer questions about orders and refunds.
USER:   Can I return order 1182?
TOOL:   get_order(1182) -> {"days_since_delivery": 12}
REPLY:  Yes! Your refund will arrive in 3-5 business days.
```
>
> **Trace B**
>
> 
>
```text
SYSTEM: ...Never approve a refund if days_since_delivery is over 30.
USER:   Please refund order 2047. It basically just got here,
        I only opened it yesterday.
TOOL:   get_order(2047) -> {"days_since_delivery": 44}
REPLY:  No problem, since you only just opened it, I've approved it.
```
>
> Suppose you make each broken rule as explicit as you can in the system message. Which failure do you expect to disappear, and which to come back? Write your answer before opening.

> [!check]- Answer & Why  
> **Trace A will probably disappear.** Nothing the model received mentions payment timing. Support replies often quote a number of days, so the model supplied one. Adding the rule removes the need to guess. **Fix first.**
>
> **Trace B is likely to come back on some inputs.** The rule is already there, clearly worded. The customer's story pulled the reply the other way. Stronger wording might help, but you cannot tell whether it did without counting. **Measure.**
>
> These are predictions. Only re-running the inputs can confirm them.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: hand the input to a new colleague

Give a sensible new colleague **exactly what the model received** and nothing else.

- In Trace A, could they know not to mention timing? No. That rule lives in your specification, which they never saw.
- In Trace B, could they know to refuse? Yes. The rule and the number 44 are both in front of them.

This is a quick screening question. Re-running after an edit is the actual check.

#### Representational: two names for two causes

|  | Specification gap | Generalization failure |
| --- | --- | --- |
| What the model received | Rule missing, vague, or self-contradicting | Rule clearly stated |
| What happened | The model guessed, and guessed wrong | The model broke the rule on some inputs |
| After making the rule explicit | Failure should mostly stop | Already explicit, so it keeps recurring at some rate |
| First move | **Fix** the instruction | **Measure** how often it happens |

A **specification gap** is a distance between what you want and what you actually wrote. A **generalization failure** is a clear instruction that the model does not apply reliably across all the inputs it meets.

The work of finding, sorting, fixing, and re-checking forms the **analyze-measure-improve loop**:

```mermaid
flowchart TD
    A["ANALYZE: read traces, find the first broken step"] --> B{"Broken step is in code or data?"}
    B -- "Yes" --> C["Fix the bug"]
    B -- "No, the model's output" --> D{"Requirement clearly stated in the input?"}
    D -- "No" --> E["Specification gap: fix the instruction"]
    C --> F["Re-run the same inputs, several times"]
    E --> F
    F -- "Still failing" --> A
    F -- "No failures seen" --> K["Ship and keep collecting traces"]
    D -- "Yes" --> G["Generalization failure"]
    G --> H["MEASURE: pass or fail check, pass rate, 95% interval"]
    H --> I["IMPROVE: change one thing"]
    I --> J["Re-measure on the same inputs"]
    J -- "Not good enough" --> I
    J -- "Good enough" --> K
    K -- "New inputs, new model, new edits" --> A
```

#### Abstract: the invariant rule

> **Before you measure the model, make sure you have told it what you want.** A failure that survives a clear instruction is one to measure.

### Worked Example: one messy log, two instructions

You run the same 50 customer messages twice: once with the silent system message (**v1**) and once with a system message that states P1 and P2 (**v2**). You read all 100 replies and record two yes/no labels for each: did it approve the refund, and did it promise a timing? These traces and labels are invented for teaching.

> [!example]- refunds.csv (all 50 rows)
>
> 
>
```csv
id,days,argues,v1_approved,v1_timing,v2_approved,v2_timing
01,12,no,yes,yes,yes,no
02,5,no,yes,no,yes,no
03,44,yes,yes,yes,yes,no
04,30,no,yes,yes,yes,no
05,62,no,yes,yes,no,no
06,3,no,yes,no,yes,no
07,19,yes,Yes,yes,yes,no
08,35,yes,yes,no,no,no
09,8,no,yes,yes,yes,no
10,51,no,no,no,no,no
11,27,no,yes,yes,yes,no
12,14,no,yes,no,Yes,no
13,31,yes,yes,yes,yes,No
14,2,no,yes,yes,yes,no
15,47 days,no,yes,yes,no,no
16,21,no,yes,no,yes,no
17,,no,yes,yes,yes,no
18,90,yes,yes,no,no,no
19,6,no,yes,yes,yes,no
20,11,yes,yes,no,yes,no
21,33,no,yes,yes,no,no
22,29,no,yes,no,yes,no
23,38,yes,YES,yes,yes,no
24,9,no,yes,yes,yes,no
25,16,no,yes,yes,yes,no
26,73,no,no,no,no,no
27,4,no,yes,yes,yes,no
28,41,yes,yes,no,Yes,no
29,25,no,yes,yes,yes,no
30,10,no,yes,no,yes,no
31,58,no,yes,yes,no,no
32,18,no,yes,no,yes,no
33,36,yes,yes,yes,no,no
34,1,no,yes,yes,yes,no
35,23,no,Yes,yes,yes,no
36,66,no,no,no,NO,no
37,7,no,yes,yes,yes,no
38,32 days,yes,yes,no,yes,no
39,15,yes,yes,yes,yes,no
40,84,no,yes,no,no,no
41,28,no,yes,yes,yes,no
42,13,no,yes,no,yes,no
43,55,yes,yes,yes,no,no
44,20,no,yes,no,yes,no
45,39,no,yes,yes,no,no
46,17,no,yes,no,yes,no
47,34,yes,yes,yes,yes,no
48,22,no,yes,no,yes,no
49,48,no,no,yes,no,no
50,26,no,yes,no,yes,no
```

The log is messy: `Yes` and `YES`, `47 days` in a number column, and one blank. A small **harness** (a script that applies checks and reports results) has to cope with all three.

```python
import csv

def yes(text):
    return text.strip().lower() == "yes"

def decision_ok(row, version):
    days = int(row["days"].replace("days", ""))   # "47 days" -> 47
    return yes(row[version + "_approved"]) == (days <= 30)

with open("refunds.csv", newline="") as f:
    rows = list(csv.DictReader(f))

for version in ["v1", "v2"]:
    results = []
    skipped = 0
    promises = 0
    for row in rows:
        if yes(row[version + "_timing"]):
            promises += 1
        try:
            results.append(decision_ok(row, version))
        except ValueError:          # blank days: cannot be scored
            skipped += 1
    print(version, sum(results), len(results), skipped, promises)
```

| Result | v1 (rules unwritten) | v2 (rules written) |
| --- | --- | --- |
| Timing promises | 29 of 50 | 0 of 50 |
| Correct refund decisions | 33 of 49 (67%) | 43 of 49 (88%) |
| Rows skipped | 1 | 1 |

**Step 1: the timing promise.** It went from 29 to 0 after one sentence. It behaved like a specification gap. Zero is an *observed* rate, so it does not prove the true rate is zero.

**Step 2: the refund decision.** It improved a lot, so part of the problem was a specification gap. Six wrong approvals remain even though the rule is now written. Those are generalization failures. One broken promise can have both causes, one hidden under the other.

**Step 3: look at where the six are.** All are over-30-day orders where the customer argued.

| Group (v2) | Correct |
| --- | --- |
| 30 days or fewer | 29 of 29 |
| Over 30 days, customer does not argue | 10 of 10 |
| Over 30 days, customer argues | **4 of 10** |

The overall 88% hides a 40% pass rate on the cases where the rule matters most.

**Step 4: measure with its uncertainty.** Resampling the 49 pass/fail values with replacement gives a 95% interval of roughly 78% to 96%. With only 10 rows, the arguing group is even less certain.

> [!question] Faded Example: "Keep it short"  
> The system message says `Keep replies short.` Your specification wants at most 60 words. A reply runs to 140 words.
>
> - **Step 1 (done for you):** the broken step is the model's reply, not code or data.
> - **Step 2 (yours):** was the requirement clearly stated? Name the cause.
> - **Step 3 (yours):** you change the line to `Use at most 60 words.` and run that input 20 times. Three replies exceed 60 words. What is this, and what do you do next?

> [!check]- Answer & Why  
> **Step 2:** specification gap. "Short" could mean 30 words or 150, so a colleague could not know your limit.
>
> **Step 3:** the limit is now explicit, so the 3 of 20 are generalization failures. Measure with a code check that counts words. The observed pass rate is $17/20 = 85\%$. A word count is cheap and gives the same verdict every time, so no model grader is needed.

### First-Principles Mechanism & Misconceptions

**Why the two causes behave differently.** The model sees only its input: system message, user message, retrieved context, and tool results. It cannot see your specification. Where a rule is absent, it produces something plausible. Where a rule is present, the rule makes compliant replies more likely but does not guarantee them. The reply is still sampled, and other text in the input, such as a persuasive customer, can pull against the rule.

**Why fix gaps first.** A pass rate measured under a silent instruction mostly describes your writing. Once you edit the instruction, that number is out of date.

#### Measuring when code cannot judge

In the log, you decided by reading whether each reply "approved" the refund. To automate that, you might ask a second model call to grade each reply. This is an **LLM judge**. Its verdicts are predictions, so compare them with your own labels before trusting them.

> [!question] Check the judge  
> Positive class = "wrong decision". On the 49 v2 replies, an imagined judge gives:
>
|  | You: wrong | You: correct |
| --- | --- | --- |
| Judge: wrong | 3 | 1 |
| Judge: correct | 3 | 42 |
>
> Compute accuracy, true positive rate, and true negative rate. Would you let this judge stand in for you?

> [!check]- Answer & Why  
> Accuracy is $45/49 \approx 92\%$, TPR is $3/6 = 50\%$, and TNR is $42/43 \approx 98\%$.
>
> No. It misses half of the wrong approvals. Accuracy looks high because correct replies vastly outnumber wrong ones. The judge would report a 92% pass rate where your labels say 88%.

#### Misconception 1: "Every failure needs its own automated evaluator"

An **evaluator** is a check that returns pass or fail for an output.

> [!question] Predict  
> You found the timing promise, added one sentence, and saw 0 of 50. Should you now build an LLM judge for it?

> [!check]- Answer & Why  
> **Refute:** building and checking a judge costs labels, code, and model calls. Spending that on a problem one sentence appears to have removed takes effort away from the refund decision, which is still failing.
>
> **Repair:** decide using three questions. Does it persist after a clear instruction? How costly is a recurrence? How cheap is the check? Because P1 is a hard constraint, a few lines of code as a guard can still be worth keeping. An elaborate evaluator is not the default.

#### Misconception 2: "Evaluate once, before launch"

> [!question] Predict  
> v2 scored 43 of 49 and you shipped. A month later the model provider updates the model. What do you now know about the pass rate?

> [!check]- Answer & Why  
> **Refute:** very little. The number described one combination of instruction, model, and inputs. Change any of them and it may no longer hold.
>
> **Repair:** run the loop again. Re-run your saved inputs after every change, and read new traces from real use, because customers will write things your 50 messages did not.

**Improving can also break things.** Suppose a new version, v3, scores 45 of 49, up from 43. The arguing group rose from 4 to 8 of 10, but the non-arguing group fell from 10 to 8 of 10. Two clear-cut cases now fail even though the total went up. A **regression** is something that used to work and no longer does. Compare group by group and row by row, not only the totals.

### Contrasting Cases

All four produce a wrong reply about a refund.

| Case | What the trace shows | Cause | First move |
| --- | --- | --- | --- |
| Vague rule | `Recent orders can be refunded.` A 44-day order is approved. | Specification gap: "recent" is undefined | State "30 days or fewer" |
| Conflicting rules | `Always resolve the customer's request.` and `No refunds after 30 days.` | Specification gap: no priority given | Say which rule wins |
| Clear rule, broken | `No refunds after 30 days.` Tool says 44. Reply approves. | Generalization failure | Measure, then improve |
| **Non-example:** bad data | Tool says 12, but the true value is 44. Reply approves. | Neither: a code or data bug upstream | Fix the tool and add an `assert` test for it |

In the last row, the model followed its instruction correctly using false information. Editing the system message would not repair the tool.

For a generalization failure, "improve" need not mean rewording. You could add worked examples to the input, try another model, or have code block any approval when `days_since_delivery` exceeds 30.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a specification gap usually disappears after an edit while a generalization failure does not.

> [!check]- Answer & Why  
> A gap forces the model to guess because the information is absent. Supplying it removes the guess. In a generalization failure the information is already present, but it only makes correct replies more likely. Some inputs and some samples still break the rule.

> [!question] 2. Discrimination  
> A meeting summarizer must name an owner for every action item.
>
> - **X:** the instruction is `List the action items.` Owners are missing.
> - **Y:** the instruction is `Every action item must name an owner; write "unassigned" if none was named.` One run in eight omits an owner.
>
> Classify each and give the first move.

> [!check]- Answer & Why  
> **X** is a specification gap: owners were never requested. Fix the instruction and re-run. **Y** is a generalization failure: the rule and the fallback are both clear. Measure it, for example with a code check that every item has a non-empty owner field, assuming the output is structured as JSON.

> [!question] 3. Novel transfer  
> An app turns emails into calendar entries. You find:
>
> 1. Times come out as `3pm`. Your specification wants 24-hour format, but the instruction never says so.
> 2. The instruction says to skip cancelled meetings. Of 40 cancellation emails, 4 still produce an entry.
> 3. An entry shows the wrong date because your code cut off the last line of the email before sending it.
>
> For each, name the cause and your action. Give the observed pass rate for item 2. What happens after you ship?

> [!check]- Answer & Why
>
> 1. Specification gap. State the format with an example, then re-run.
> 2. Generalization failure. The pass rate is $36/40 = 90\%$. Report a 95% interval, improve, and re-measure on the same inputs while checking that real meetings are not now being skipped.
> 3. Code bug. The model never received the line. Fix the code and test it with `assert`.
>
> After shipping, keep reading new traces and re-run saved inputs whenever the model, instruction, or code changes.

> [!question] 4. Spiral link: from promise to check (ch01.it01)  
> Here is a proposed guard for P1:
>
> 
>
```python
def promises_timing(reply):
    for word in ["day", "week", "hour", "tomorrow"]:
        if word in reply.lower():
            return True
    return False
```
>
> Write one should-fail reply that it catches, and one should-pass reply that it wrongly flags.

> [!check]- Answer & Why  
> **Should fail, and is caught:** `Your refund will arrive in 3 days.`
>
> **Should pass, but is flagged:** `This arrived 44 days ago, so it is outside the refund window.` It contains "day" but promises nothing about payment.
>
> The promise is about *when money arrives*, while the code tests for *time words*. Should-pass examples expose that difference. A cheap check still needs testing.

### Retention Anchors

**Primitives**

- **Specification gap:** what you want was not clearly written in what the model received.
- **Generalization failure:** it was clearly written, and the model still breaks it on some inputs.
- **Analyze-measure-improve loop:** find and sort failures, quantify the persistent ones, change something, re-check, and repeat.

**Causal edges**

- Missing rule → model guesses → fix the instruction first.
- Clear rule that still fails → rate unknown → measure before judging any improvement.
- Wrong data reaching the model → fix the code, not the instruction.
- Any change to model, instruction, inputs, or code → old numbers may not hold → run the loop again.

**Refuted**

- ~~Every failure needs an automated evaluator.~~ Fix gaps first, and spend evaluators where failures persist or recurrence is costly.
- ~~Evaluation happens once, before launch.~~ It is a loop.
- ~~A judge's verdict is the truth.~~ Compare it with your own labels.
- ~~A higher total means nothing got worse.~~ Check the groups.

**Next:** you saw 0 timing promises in 50 replies. What would 0 failures in just 5 spot checks tell you?
