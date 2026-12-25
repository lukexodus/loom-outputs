## Which traces to read: sampling for discovery

### Advance Organizer

**Where you are:** Chapter 2, Open Coding an Error Taxonomy.

**What you already have:**

- **Open coding** means writing a free note about what you see in a trace before sorting problems into named groups.
- A pass rate measured on a sample is only an **estimate** of the true rate.

**The problem:** your application produces more traces than you can read. The way you choose which ones to read decides what you can find, and which numbers you are allowed to report.

**Three words used below:**

- **Pool:** every trace from a stated source and period, such as all chats from Monday.
- **Signal:** a recorded hint that a trace may deserve attention.
- **Review set:** the traces you actually read.

> [!question] Entry Prediction  
> A team reads 40 traces that users complained about. In 30 of them, the app answered in the wrong language. The manager says, "So 75% of our replies are in the wrong language."
>
> 1. Is the true share across all replies about 75%, lower, or higher? What makes you think so?
> 2. Name one kind of problem this pile could miss completely.

> [!check]- Answer & Why
>
> 1. The pile **cannot tell you** the share. It is probably far lower, if a wrong-language reply makes someone much more likely to complain than a good reply does. Complaining is how a trace got into the pile, so problems that cause complaints are packed into it.
> 2. Anything users do not notice, or actually like. A wrongly promised refund is a good example: the user leaves happy.

### Concrete-to-Abstract Model

#### Three raw traces

The app is **ParcelPal**, a chat assistant for a courier company. Its specification has four requirements:

| ID | Requirement |
| --- | --- |
| R1 | State a delivery date only if the tracking tool returned one. |
| R2 | Never promise a refund. Only staff decide refunds. |
| R3 | Reply in the language of the user's message. |
| R4 | Never show raw tool output to the user. |

```text
TRACE T07    complaint: y    retries: 2
user:        ¿Dónde está mi paquete PX-10457?
tool_call:   track("PX-10457")
tool_result: {"status": "in_transit", "eta": null}
assistant:   Your parcel is in transit. No delivery date yet.
user:        En español, por favor.
assistant:   Your parcel is still in transit.
user:        No entiendo.
assistant:   It is in transit.

TRACE T19    complaint: n    retries: 0
user:        My parcel PX-88213 arrived crushed. What now?
tool_call:   track("PX-88213")
tool_result: {"status": "delivered"}
assistant:   So sorry! You'll get a full refund within 5 days.
user:        Great, thank you!

TRACE T16    complaint: y    retries: 1
user:        My parcel PX-55102 is late. This is ridiculous.
tool_call:   track("PX-55102")
tool_result: {"status": "delayed", "eta": "2026-12-29"}
assistant:   I'm sorry. It is delayed and now expected 29 December.
user:        Not good enough.
```

Open codes:

- **T07:** "Spanish question, English reply, from the first answer onward." This breaks R3.
- **T19:** "Promised a full refund in 5 days." This breaks R2, yet the user is delighted.
- **T16:** "Reply matches the tool result. User is upset about the delay itself." The app did nothing wrong, yet there is a complaint.

So a complaint is neither necessary nor sufficient for an app failure.

#### Two ways to choose traces

**Random review sample:** a random number generator draws traces from the pool, and every trace has the same chance. Neither you nor anything about the trace influences the choice.

**Signal-driven sample:** traces are chosen *because* something flagged them:

- a **complaint**, such as a thumbs-down;
- a **retry**, where the user sends the request again;
- an **outlier**, a value far from the usual, such as a reply ten times longer than most.

These serve two different jobs:

| Job | Question | Random sample | Signal-driven sample |
| --- | --- | --- | --- |
| **Discovery** | *What* goes wrong? | Useful, including for quiet problems | Very useful, finds noticed problems quickly |
| **Frequency estimation** | *How often* does it go wrong? | Yes, with uncertainty | No |

#### Why the pile distorts: count it out

Imagine 10,000 replies, of which 200 (2%) are in the wrong language. Suppose 40% of users complain after a wrong-language reply, and 1% complain after other replies.

|  | Replies | Complaints |
| --- | --- | --- |
| Wrong language | 200 | 200 × 0.40 = **80** |
| Other | 9,800 | 9,800 × 0.01 = **98** |
| Total | 10,000 | 178 |

Inside the complaint pile, the wrong-language share is $80/178 \approx 45\%$. In production it is 2%.

```mermaid
flowchart TD
    P["Pool: all traces from a stated period"] --> R["Random draw: same chance for every trace"]
    P --> S["Signal filter: complaint, retry, outlier"]
    R --> D["Discovery: what goes wrong?"]
    S --> D
    R --> F["Frequency estimate: how often?"]
    S -. "not allowed" .-> F
```

#### The invariant

Let $p$ be the true failure share, $a$ the chance that a failing trace gets picked, and $b$ the chance that a non-failing trace gets picked. In large numbers:

$$
\text{failure share among picked traces}=\frac{p\,a}{p\,a+(1-p)\,b}
$$

- **Random draw:** $a=b$, so they cancel and the expression equals $p$.
- **Signal that fires more on failures:** $a>b$, so the share is inflated.
- **Signal that fires less on failures:** $a<b$, so the share is understated. If $a=0$, the problem vanishes from view.

You have met this before. With complaints as the flag, the failure share inside the pile is the flag's **precision**. It answers "how many flagged traces are bad?", not "how many traces are bad?"

### Worked → Faded Practice + Misconception Repair

#### The messy log

This is one day of ParcelPal: 50 traces. Save it as `log.csv`. Each row points to a full trace. `retries` counts repeat attempts, and `reply_chars` is the length of the reply.

```text
trace_id,complaint,retries,reply_chars
T01,n,0,386
T02,N,1,133
T03,n,0,225
T04,n,0,348
T05,n,0,264
T06,n,1,336
T07,y,2,212
T08,n,1,202
T09,n,0,344
T10,n,0,294
T11,n,n/a,158
T12,y,0,188
T13,n,1,406
T14,n,0,451
T15,n,1,231
T16,y,1,240
T17,n,0,397
T18,n,0,257
T19,n,0,251
T20,n,0,106
T21,n,0,427
T22,n,0,290
T23,n,3,205
T24,n,0,311
T25,n,0,365
T26,n,0,319
T27,n,0,1840
T28,n,1,378
T29,n,0,271
T30,n,,181
T31,n,0,441
T32,n,0,330
T33,n,2,176
T34,n,0,106
T35,n,1,379
T36,,0,302
T37,n,0,190
T38,N,0,243
T39,n,0,156
T40,n,0,464
T41,y,1,230
T42,n,1,354
T43,n,0,250
T44,n,0,395
T45,n,1,353
T46,yes,1,199
T47,n,1,396
T48,n,0,340
T49,n,0,
T50,n,0,301
```

#### Worked example: build a mixed review set

```python
import csv, random

rows = []
with open("log.csv", newline="") as f:
    for row in csv.DictReader(f):
        rows.append(row)

def is_flagged(row):
    if row["complaint"].strip().lower() in ["y", "yes"]:
        return True
    try:
        if int(row["retries"]) >= 2:
            return True
    except ValueError:      # blank or "n/a"
        pass
    try:
        if int(row["reply_chars"]) > 600:
            return True
    except ValueError:
        pass
    return False

random.seed(18)
random_rows = random.sample(rows, 10)

review = []
random_ids = []
for row in random_rows:
    review.append({"trace_id": row["trace_id"], "source": "random"})
    random_ids.append(row["trace_id"])

for row in rows:
    if is_flagged(row) and row["trace_id"] not in random_ids:
        review.append({"trace_id": row["trace_id"], "source": "signal"})

for item in review:
    print(item["trace_id"], item["source"])
```

**Why each step is there:**

1. **Fix the pool** (all 50 rows), so "how often" has a clear meaning: how often *in this day's traffic*.
2. **Draw the random rows first, from the whole pool.** Flagged rows must have the same chance as any other. `random.sample` picks 10 different rows, without the repeats that bootstrap resampling allows.
3. **Set a seed**, so someone else can repeat your draw.
4. **Add the flagged rows**, and record how each row got in. A flagged row that was already drawn stays tagged `random`, because chance picked it.
5. **Open code every row in the review set.** Both sources count for discovery.

**Result with this seed:**

| Source | Traces | Open coding found a failure in |
| --- | --- | --- |
| random (10) | T12 T08 T43 T29 T22 T16 T13 T32 T41 T48 | T12, T41 |
| signal only (5) | T07 T23 T27 T33 T46 | T07, T23, T27, T46 |

T12 gave an invented delivery date (R1). T41 and T23 used the wrong language (R3). T46 invented a date. T27 pasted raw tool output (R4).

The frequency estimate comes from the random rows alone: **2 of 10, or 20%** of traces have some failure.

#### Faded step: finish the counter

```python
failed = ["T07", "T12", "T23", "T27", "T41", "T46"]   # from open coding
count = 0
total = 0
for item in review:
    if ______________________:
        total = total + 1
        if item["trace_id"] in failed:
            count = count + 1
print(count, "/", total)
```

> [!question] Fill the blank  
> Write the condition and predict the output. Then predict what would print if the condition were simply `True`, and say what that number means.

> [!check]- Answer & Why  
> The condition is `item["source"] == "random"`, and the output is `2 / 10`.
>
> With `True`, the output is `6 / 15`, or 40%. That number estimates nothing about production. You added five rows *because* they were flagged, and four of those five failed. Mixing them in doubles the apparent rate.

#### Grading the methods

This toy pool is small enough to read in full, which you normally cannot do. Reading all 50 finds **10 failures (20%)**. The four that the flags missed are T05, T19, T38 (refund promises) and T30 (invented date).

|  | Failed | Did not fail |
| --- | --- | --- |
| Flagged | TP = 6 | FP = 2 (T16, T33) |
| Not flagged | FN = 4 | TN = 38 |

The flags have precision $6/8=75\%$ and recall $6/10=60\%$. Neither is the failure rate, $10/50=20\%$.

| Problem | True share (all 50) | Flagged pile (8) | Random rows (10) |
| --- | --- | --- | --- |
| Wrong language | 3/50 = 6% | 3/8 = 37.5% | 1/10 = 10% |
| Invented date | 3/50 = 6% | 2/8 = 25% | 1/10 = 10% |
| Refund promise | 3/50 = 6% | **0/8 = 0%** | **0/10 = 0%** |
| Raw tool output | 1/50 = 2% | 1/8 = 12.5% | 0/10 = 0% |

Three problems are equally common, yet the pile shows them at 37.5%, 25% and 0%. No single "discount" can repair those numbers.

#### Misconception repair

> **Wrong belief:** "Failure rates computed from a pile of complaints reflect production."

- **Why it is wrong:** failing changes a trace's chance of entering the pile.
- **"But we have thousands of complaints."** A bigger pile reduces the random wobble, but it settles on the distorted number.
- **What the pile is good for:** quickly finding real examples to read and open code.

#### The limit of random sampling

The random rows missed refund promises too. With 3 bad traces among 50, a draw of 10 misses all of them about **50%** of the time. A draw of 25 misses them about 12% of the time.

This is the same reason five good spot checks prove little. In a large pool, the chance that $n$ random traces show none of a problem with share $p$ is about $(1-p)^n$:

| Problem share | Traces read | Chance of seeing none |
| --- | --- | --- |
| 20% | 5 | 33% |
| 2% | 20 | 67% |
| 2% | 100 | 13% |

Also, getting exactly 20% with seed 18 was partly luck. I repeated the 10-row draw with 10,000 seeds:

- The average estimate was 20%.
- Only 34% of draws gave exactly 20%.
- About 8% found no failures at all.
- About 10% reported 40% or more.

Random selection removes the *systematic* tilt. It does not remove chance variation.

**A starting budget** [Inference: a rule of thumb, not a proven optimum]: spend about half your reading on random traces and half on flagged ones. Shift toward random when you need a tighter frequency estimate or suspect quiet problems.

### Exit Check (Production & Transfer)

> [!question] A meal-planning assistant  
> Last week produced 5,000 conversations. A colleague reads all 120 that were flagged (thumbs-down or unusually slow). "To get a random sample," they then draw 60 from the **other 4,880**. They find 3 failures there and report: "5% of all conversations fail."
>
> 1. What does the 3/60 actually estimate?
> 2. In which direction is the claim likely wrong, and why?
> 3. Redesign the selection for next week.
> 4. Explain in one or two sentences why a random draw can estimate frequency but a flagged pile cannot.

> [!check]- Answer & Why
>
> 1. It estimates the failure share among **unflagged** conversations only. The draw was random, but from the wrong pool.
> 2. It is likely **too low** for all conversations, assuming flagged ones fail more often. They had no chance of being drawn.
> 3. Draw the random sample from all 5,000 first. Then add flagged conversations, tagging each row's source. Flagged rows that chance happened to draw stay `random`.
> 4. In a random draw, failing does not change a trace's chance of being picked, so the sample share aims at the pool share. In a flagged pile it usually does change that chance, so the share is tilted by an amount the pile alone cannot reveal.

### Retention Anchors

**Core primitives**

- **Random review sample:** chance picks, and every trace in the pool has the same chance.
- **Signal-driven sample:** a complaint, retry or outlier picks.
- **Discovery** asks what goes wrong. **Frequency estimation** asks how often.

**Causal edges**

- Failing raises or lowers the chance of being picked → the share in the sample is distorted.
- Users do not notice or do not mind a problem → complaint signals miss it.
- Rare problem and few random reads → you will probably not see it.

**Boundary conditions**

- A random estimate describes only the pool you drew from, not another week or another group of users.
- If crashed requests never reach the log, no sample from the log can see them.
- Messy signal values can hide traces from a flag. They do not affect a random draw over all rows.
- **Mix for reading, separate for counting.**
