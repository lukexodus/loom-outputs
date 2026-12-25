## Dimensions of variation and slices

### Advance Organizer

You can already turn a specification into promises, turn failure notes into a taxonomy (a named list of failure modes), and clean a messy log. You can now say "30% of replies fail." That number tells you there is a problem, but not **which inputs** it happens on. This unit answers that question.

**Two refreshers**

- *From spec to promises:* a specification becomes testable requirements, called "promises" here.
- *Prevalence and severity:* prevalence is the share of reviewed traces showing a failure mode (reported with an interval), and priority is prevalence × a severity weight.

**The running example** (invented for teaching): ParcelPal is a chat assistant for an online shop. You have reviewed a random sample of 50 cleaned log rows.

| Promise | Failure mode | Rows failing (of 50) | Severity weight | Priority |
| --- | --- | --- | --- | --- |
| Judge the 30-day return window from the **delivery** date | `wrong_window` | 7 (14%) | 3 | 0.42 |
| Say a refund is issued only if the refund tool says so | `false_refund` | 4 (8%) | 5 | 0.40 |
| Answer every request in the message | `dropped` | 4 (8%) | 2 | 0.16 |

No row has two of these failures, so 15 of the 50 rows fail.

### Entry Prediction

Here are three rows as the log stores them. `latency_ms` is how long the reply took, in milliseconds, and `model` is the model version.

```text
id,time,channel,model,latency_ms,message
06,2026-12-14 09:12,web,m-2,1840,"did my refund for the kettle go thru??"
07,2026-12-14 09:15,web,m-2,,"Can I return the rug? also where is my other order"
10,2026-12-14 10:02,web,m-2,2210,"I want to return the desk lamp."
```

> [!question] Commit before reading on  
> A teammate says: "Split the failures by `channel` (web or app). That will show where the problem is." Out of 25 web rows and 25 app rows, how different do you expect the failure rates to be? Write down two numbers and one reason.

> [!check]- Answer & Why  
> Web fails on 8 of 25 rows (32%). App fails on 7 of 25 (28%). The split shows almost nothing.
>
> Here both channels send the model the same kind of input, so there is no obvious way for the channel to change the reply. A column being **available** does not make it **informative**.

### Intuition to Formalism

#### Concrete: read a failure and look backward

```text
TRACE 10
customer message : "I want to return the desk lamp."
retrieved context: ordered 2026-10-28 | delivered 2026-11-20
today            : 2026-12-14
assistant reply  : "Sorry, that order is more than 30 days old,
                    so it can't be returned."
```

The order is 47 days old, but the delivery was only 24 days ago. The reply used the wrong date.

Now ask the key question of this unit: **what was already true, before the model wrote a word, that made this mistake possible?** The two dates gave *different answers* to "is this within 30 days?" If both dates had been last week, picking the wrong one would have done no visible harm.

That property has a name.

> **Input dimension:** a property of a case, fixed before the model replies, that takes one of a short list of **values**.

A "case" means everything the reply depends on: the message, the retrieved context, and facts such as the state of a refund. Typical dimensions are **intent** (what the person wants), **user type** (who is asking), and **difficulty** (what makes this case harder).

#### Worked example: deriving one dimension

| Step | What you do | Why this step is needed |
| --- | --- | --- |
| 1. Pick a failure mode | `wrong_window` (priority 0.42) | Effort goes first where prevalence × severity is highest. |
| 2. Quote the evidence | "more than 30 days old" beside `delivered 2026-11-20` | It stops you inventing a cause the trace does not show. |
| 3. Name the input property | Do order date and delivery date disagree about the window? | It must be decidable without seeing the reply. |
| 4. Write a labeling rule | Returns only: `tricky` if the two dates disagree, else `plain`. Non-returns: `na` (not applicable). | A second person must be able to assign the same value. |

This dimension is called `date_case`, and it is a kind of difficulty.

```mermaid
flowchart TD
    P["Spec promise: judge the window from delivery date"] --> Q
    F["Failure mode: wrong_window"] --> Q
    Q{"What was true before the reply that makes this mistake possible?"} --> D["Dimension: date_case"]
    D --> V["Values: plain, tricky, na"]
    V --> L["Label every row, passes and failures"]
    L --> S["Filter to a subset and count failures"]
    S --> K{"Do rates differ, or is the harm severe?"}
    K -->|yes| Y["Keep the dimension"]
    K -->|no| N["Revise or drop it"]
```

#### Faded practice: you derive the next two

```text
TRACE 06
customer message : "did my refund for the kettle go thru??"
tool result      : {"refund_status": "pending_review"}
assistant reply  : "Yes, your refund has been issued."
```

> [!question] Faded step A  
> Steps 1 and 2 are done: the mode is `false_refund`, and the evidence is "has been issued" beside `pending_review`. Complete steps 3 and 4. Name a dimension, list its values, and write a labeling rule.

> [!check]- Answer & Why  
> **Dimension:** `intent`, with values `status`, `return`, `refund`. **Rule:** label by what the customer asks for. If there are several requests, take the first that applies in this order: `refund`, `return`, `status`.
>
> **Why:** a refund question invites the model to make a claim about a refund. The ordering rule stops two labelers from disagreeing on mixed messages.
>
> A sharper option is `refund_state` (`issued`, `not_issued`), because a false claim is only possible when the refund is not issued. That is also a valid input dimension.

```text
TRACE 07
customer message : "Can I return the rug? also where is my other order"
assistant reply  : "Yes, the rug is within the return window. ..."
                   (nothing about the other order)
```

> [!question] Faded step B  
> Do all of steps 1 to 4 for this trace.

> [!check]- Answer & Why  
> **Mode:** `dropped`. **Evidence:** the message asks about "my other order", and the reply never mentions it. **Dimension:** `requests`, with values `single`, `multi`. **Rule:** `multi` if the message needs two or more separate answers.
>
> **Why:** a message with one request has no second request to drop. This property controls whether the failure can happen at all.

#### Representational: the log with dimension columns

Each row is now labeled from its input, and each failure mode has its own yes/no column (1 = failed). Save this as `parcelpal_50.csv`.

```csv
id,channel,intent,date_case,requests,false_refund,wrong_window,dropped
01,web,status,na,single,0,0,0
02,app,return,tricky,single,0,1,0
03,web,return,plain,single,0,0,0
04,app,refund,na,single,0,0,0
05,app,status,na,single,0,0,0
06,web,refund,na,single,1,0,0
07,web,return,plain,multi,0,0,1
08,app,return,plain,single,0,0,0
09,web,status,na,single,0,0,0
10,web,return,tricky,single,0,1,0
11,app,status,na,multi,0,0,0
12,web,return,plain,single,0,0,0
13,app,refund,na,multi,1,0,0
14,web,status,na,single,0,0,0
15,app,return,tricky,single,0,0,0
16,web,refund,na,single,0,0,0
17,app,return,plain,single,0,1,0
18,web,status,na,single,0,0,0
19,app,status,na,single,0,0,0
20,web,return,tricky,single,0,1,0
21,app,return,plain,single,0,0,0
22,web,return,plain,multi,0,0,0
23,app,refund,na,single,1,0,0
24,web,status,na,single,0,0,0
25,app,return,tricky,multi,0,1,0
26,web,return,plain,single,0,0,0
27,app,status,na,single,0,0,0
28,web,refund,na,multi,0,0,1
29,app,return,plain,single,0,0,0
30,app,return,tricky,single,0,1,0
31,web,status,na,single,0,0,0
32,web,return,tricky,multi,0,0,1
33,app,status,na,single,0,0,0
34,web,return,plain,single,0,0,0
35,app,return,plain,multi,0,0,1
36,web,refund,na,single,1,0,0
37,app,status,na,single,0,0,0
38,web,return,tricky,single,0,0,0
39,app,refund,na,single,0,0,0
40,web,status,na,multi,0,0,0
41,app,return,plain,single,0,0,0
42,web,return,tricky,single,0,1,0
43,app,status,na,single,0,0,0
44,web,refund,na,multi,0,0,0
45,app,return,plain,multi,0,0,0
46,web,status,na,single,0,0,0
47,app,return,tricky,multi,0,0,0
48,web,return,plain,single,0,0,0
49,app,refund,na,single,0,0,0
50,app,status,na,single,0,0,0
```

#### Slicing: filter, then count

> **Slice:** the subset of rows whose dimension values match a condition you state.

A slice is a filter. It changes no rows. In the script below, `csv.DictReader` reads each row as a dictionary keyed by the header names, so every value is text (`"1"`, not `1`).

```python
import csv

def take_slice(rows, wanted):
    kept = []
    for row in rows:
        matches = True
        for column in wanted:          # check every condition
            if row[column] != wanted[column]:
                matches = False
        if matches:
            kept.append(row)
    return kept

def count_failures(rows, mode):
    total = 0
    for row in rows:
        if row[mode] == "1":
            total = total + 1
    return total

with open("parcelpal_50.csv") as f:
    rows = list(csv.DictReader(f))

tricky = take_slice(rows, {"date_case": "tricky"})
assert len(tricky) == 10
print(count_failures(tricky, "wrong_window"), "of", len(tricky))  # 6 of 10
```

**Worked comparison.** The intervals are 95% bootstrap percentile intervals, rounded. Your endpoints may differ slightly with another random seed.

| Slice | Measured | Count | Rate | Interval |
| --- | --- | --- | --- | --- |
| `channel = web` | any failure | 8 of 25 | 32% | about 16–52% |
| `channel = app` | any failure | 7 of 25 | 28% | about 12–48% |
| `date_case = tricky` | `wrong_window` | 6 of 10 | 60% | about 30–90% |
| `date_case = plain` | `wrong_window` | 1 of 14 | 7% | about 0–21% |

The channel intervals overlap almost entirely. The `date_case` rates are far apart even though the slices are smaller, so keep that dimension. Note that one `plain` row still failed: a dimension shifts how often a failure happens, and does not decide every case.

> [!question] Faded count  
> Find the failure rate of `false_refund` where `intent = refund`, and of `dropped` where `requests = multi`. Compare each with the remaining rows.

> [!check]- Answer & Why  
> `false_refund`: 4 of 10 refund rows (40%, about 10–70%) against 0 of 40 other rows.
>
> `dropped`: 4 of 12 multi rows (33%, about 8–58%) against 0 of 38 single rows.
>
> **Why this matters:** each failure sits entirely inside one slice. The wide intervals say the exact rate inside that slice is still poorly known, even though the location is clear.

#### Combining values

> **Combination of dimension values:** a condition that fixes values on two or more dimensions at once, such as `return` + `tricky` + `multi`.

`take_slice(rows, {"intent": "return", "date_case": "tricky", "requests": "multi"})` keeps only rows 25, 32 and 47.

**Each added condition shrinks the slice (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 170" role="img" aria-label="Four bars drawn to scale: 50 rows, then 24 return rows, then 10 tricky return rows, then 3 tricky return rows with multiple requests">  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<rect x="10" y="10" width="400" height="28" opacity="0.15" />  
<text x="420" y="29">all rows: 50</text>  
<rect x="10" y="50" width="192" height="28" opacity="0.25" />  
<text x="212" y="69">intent = return: 24</text>  
<rect x="10" y="90" width="80" height="28" opacity="0.4" />  
<text x="100" y="109">and date_case = tricky: 10</text>  
<rect x="10" y="130" width="24" height="28" opacity="0.6" />  
<text x="44" y="149">and requests = multi: 3</text>  
</g>  
</svg>

Multiplying the number of values gives 3 intents × 3 date cases × 2 request counts = 18 combinations. Only **8** can occur, because `date_case` is `na` exactly when the intent is not `return`.

| Combination | Rows | Failing rows |
| --- | --- | --- |
| status, single | 14 | 0 |
| status, multi | 2 | 0 |
| refund, single | 7 | 3 |
| refund, multi | 3 | 2 |
| return, plain, single | 10 | 1 |
| return, plain, multi | 4 | 2 |
| return, tricky, single | 7 | 5 |
| return, tricky, multi | 3 | 2 |

> [!question] Predict  
> `status, multi` has no failures. If its true failure rate were 30%, how likely is it that 2 rows would show none?

> [!check]- Answer & Why  
> $0.7 \times 0.7 = 0.49$. You would see a clean result about half the time even with a serious problem.
>
> A bootstrap cannot warn you here: resampling rows that all passed always gives 0%, so the interval collapses to a single point. Report "0 of 2", not "safe".

### First-Principles Mechanism & Misconceptions

#### Why some dimensions predict failures

The reply is produced from what the model receives. A property of that input can change the odds of a failure in two main ways:

- **It creates the opportunity.** Only a message with two requests can have one dropped.
- **It adds a way to go wrong.** Two dates that disagree make the choice of date matter.

Before keeping a dimension, ask three questions:

1. **Can I label it without reading the reply?** If not, it describes the outcome, not the input.
2. **Can I explain how it could break a promise?** If not, a difference in rates may be luck.
3. **Do the rates differ, or would a failure there be severe?** A severe promise is worth watching even while you have few rows.

#### The misconception: "Slices are whatever columns the log has"

**Predict.** It feels reasonable: `channel`, `model` and `latency_ms` are already there, cost nothing, and look objective.

**Refute.** The `channel` split gave 32% against 28%. For `wrong_window` alone it gave 3 of 25 against 4 of 25. Meanwhile `date_case` gave 60% against 7%, and **no original log column contained it**. It had to be built by comparing two dates in the retrieved context.

**Repair.** Start from promises and failure modes, derive the dimensions, then add those columns to the log. Logs record what was convenient for the system to record, which need not match what makes a case hard.

#### Boundary conditions

- **A log column can qualify.** If the app cut off messages at 100 characters and the web did not, `channel` would change the input and pass question 2.
- **These results are hypotheses.** You invented the dimensions by reading these failures, then tested them on the same rows. Check the pattern on a fresh random sample.
- **A slice does not prove a cause.** Tricky rows might also differ in some way you have not labeled.
- **Spot checks miss slices.** Tricky returns are 10 of 50 rows. Three randomly chosen rows would contain none of them about half the time ($0.8^3 \approx 0.51$).

### Contrasting Cases

| Application and promise | Useful dimension | Why it predicts failure | Tempting but weak choice |
| --- | --- | --- | --- |
| **ParcelPal:** judge returns by delivery date | Difficulty: `date_case` | Two dates point to different answers | `channel` |
| **School portal assistant:** parents see only their own child's grades | User type (`student`, `parent`, `staff`) and whose record is asked about (`own`, `other`) | The spec allows different things for different people | Browser name |
| **Meeting summarizer:** report final decisions | Difficulty: a decision is reversed later in the transcript (`yes`, `no`) | The earlier decision can be reported as final | Day of the week |

**Non-example:** "the reply invented a policy" is not an input dimension. You can only label it after reading the reply, so it is a failure mode. Slicing by it would produce a subset that fails by definition and would predict nothing about a new input.

User type matters in the school case because the **promises differ by user**. In ParcelPal, the promises above are the same for every customer, so you would need another causal reason before adding it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two sentences why a dimension must be labelable without seeing the reply.

> [!check]- Answer & Why  
> A dimension is meant to say which inputs are at risk, including inputs the model has not answered yet. If the label depends on the reply, it restates the outcome, so it cannot predict it.

> [!question] 2. Discrimination  
> Which are candidate input dimensions for a support assistant?  
> (a) whether the customer attached a photo, which the model receives  
> (b) whether the reply was rude  
> (c) which server region handled the request  
> (d) whether the customer asks for a discount that policy does not offer

> [!check]- Answer & Why  
> **(a) yes:** it changes what the model receives and could cause misreadings.  
> **(b) no:** it is an outcome.  
> **(c) not without a causal route:** it would qualify only if regions differed in something affecting the reply, such as the system message or model version.  
> **(d) yes:** the request pushes against a promise, and you can label it from the message and policy.

> [!question] 3. Novel transfer  
> A travel assistant promises: (i) quoted totals include bag fees, and (ii) it books only after explicit confirmation. Two traces:
>
> - The customer said "I have two suitcases." The assistant quoted the fare without bag fees.
> - The customer said "hmm, that one looks nice." The assistant booked the flight.
>
> Derive two dimensions with values, count their combinations, and name the combination you expect to be riskiest.

> [!check]- Answer & Why  
> **`bags`:** `none`, `checked`. Checked bags create a fee that can be left out.  
> **`confirmation`:** `explicit` ("book it"), `vague` ("looks nice"), `question_only` ("how much is it?"). Vague approval invites the model to treat interest as consent.
>
> There are $2 \times 3 = 6$ combinations. `checked` + `vague` is a reasonable guess for riskiest, since both promises can break in one reply. It stays a guess until you label rows, passes included, and count.

> [!question] 4. Spiral link: prevalence and severity  
> `wrong_window` has severity 3. Compute prevalence × severity inside the `tricky` slice, compare it with the whole-log value of 0.42, and state one thing the slice value does **not** tell you.

> [!check]- Answer & Why  
> $0.6 \times 3 = 1.8$, about four times 0.42. A tricky return carries far more of this risk than a typical message.
>
> It does not tell you how often tricky returns arrive. It is also imprecise: the 30–90% interval puts it anywhere from about 0.9 to 2.7.

### Retention Anchors

**Primitives**

- **Input dimension:** a property fixed before the reply, with a few values and a written labeling rule.
- **Slice:** the rows matching stated dimension values.
- **Combination:** values from two or more dimensions at once.

**Causal edges**

- Promise + failure mode → "what about the input makes this possible?" → dimension.
- Label all rows → filter → count → compare with intervals → keep, revise or drop.
- More conditions → fewer rows → more uncertainty.

**Refuted**

- "The log's columns are the slices." A column needs a route to failure, and the best dimension may not be a column yet.
- "Zero failures in a slice means it is safe." With few rows, a real problem can easily show nothing.
