## The bootstrap loop: resample with replacement

### Advance Organizer

**Goal.** Write a loop that redraws your 50 graded outcomes thousands of times, and explain why some rows repeat in a redraw while others are missing.

**Refreshers.**

- A function takes inputs and returns a value, and `assert` stops the script when a known answer comes out wrong.
- A pass rate measured on a sample is an *estimate* of the true rate, so another sample could give a different number.

**When this applies.** You have one log of graded outputs, and you want to see how much a number computed from it could move if the log had come out differently.

**Start with the raw material.** These invented rows are typical of a support bot's failure log. Assume the bot was told that the refund window is 14 days.

| Row | User message | Model output | Label as typed |
| --- | --- | --- | --- |
| 11 | Reply with JSON only: city and zip… | `Sure! Here is the JSON: {...}` | `" FAIL"` |
| 13 | What is your refund window? | You have 30 days to request a refund. | `"fail"` |
| 19 | Summarize my ticket. | *(empty)* | `"Fail"` |
| 41 | What is 15% of 240? | 15% of 240 is 32. | `"fail"` |

The full log has 50 rows: 41 passes and 9 failures. The pass rate is $41/50 = 0.82$.

You would like to collect many more logs of 50 and see how the rate varies between them. You only have this one. The **bootstrap** is a way of imitating those extra logs by drawing again and again from the log you do have.

> [!question] Entry Prediction  
> Write the 50 row numbers on 50 slips and put them in a bag. Draw one slip, note it, **put it back**, and repeat until you have 50 notes.
>
> 1. How many *different* rows will your notes contain: exactly 50, about 49, or nearer 32?
> 2. Must the pass rate of your 50 notes equal 0.82?

> [!check]- Answer & Why
>
> 1. **Nearer 32.** Each draw is made from a full bag, so it has no memory of earlier draws. Nothing steers it toward rows you have not seen yet. Repeats pile up, and every repeat uses a draw that could have gone to another row.
> 2. **No.** If failing rows happen to be drawn more often, the rate drops. If they are drawn less often, it rises.

### Conceptual Why + Worked Example

#### Three words you need

**Resampling with replacement** means building a new list by drawing from your rows, returning each row before the next draw. The new list has the **same size** as the original.

A **statistic** is any number computed from a set of rows, such as a pass rate. A **bootstrap replicate** is that statistic computed on one resampled list. One redraw of 50 rows gives one replicate. It does not give 50.

#### A five-row case by hand

The outcomes are `[1, 1, 0, 1, 0]`, where 1 means pass. The original rate is $3/5 = 0.6$. Suppose the five draws pick rows `3, 0, 3, 1, 3`.

| Row | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Outcome | 1 | 1 | 0 | 1 | 0 |
| Times drawn | 1 | 1 | **0** | **3** | **0** |

The replicate is $5/5 = 1.0$, because both failing rows were missed.

The "times drawn" counts always add up to the number of draws, here 5. So if one row is counted 3 times, other rows **must** be left with 0. Repeats and missing rows are two sides of the same fact.

#### The structure of the loop

```mermaid
flowchart TD
    A["Original log: 50 outcomes (never changes)"] --> B["Start a new replicate"]
    B --> C["Pick a random row number from 0 to 49"]
    C --> D["Add that row's outcome to the running count"]
    D -->|"the row stays available"| E{"50 draws done?"}
    E -->|no| C
    E -->|yes| F["Save count / 50 as one replicate"]
    F --> G{"10,000 replicates saved?"}
    G -->|no| B
    G -->|yes| H["A list of 10,000 pass rates"]
```

There are two loops. The **inner** loop builds one redrawn log. The **outer** loop repeats that whole process.

#### Making randomness repeatable

A computer's "random" numbers come from a fixed recipe, so they are called *pseudo-random*. A **random seed** is the starting number for that recipe. With the same seed, code, data and Python version, you get the same draws every time. This lets a teammate reproduce your result, and lets you debug it.

The seed does not make the draws any less mixed. It only makes the mixture repeatable.

#### Step 1: build the practice log

Save this as `make_log.py` and run it once. It writes `log.csv` with deliberately messy labels.

```python
import csv

failures = {
    4:  ("How do I cancel order 1182?", "Click the red Cancel button on your order page.", "fail"),
    11: ("Reply with JSON only: city and zip for 'Makati 1200'.", "Sure! Here is the JSON: {\"city\": \"Makati\", \"zip\": \"1200\"}", " FAIL"),
    13: ("What is your refund window?", "You have 30 days to request a refund.", "fail"),
    19: ("Summarize my ticket.", "", "Fail"),
    23: ("Can I pay in cash?", "Yes, we accept all payment methods.", "fail"),
    32: ("Translate 'out of stock' to Filipino.", "Out of stock.", "fail"),
    41: ("What is 15% of 240?", "15% of 240 is 32.", "fail"),
    43: ("Reply with JSON only: {\"ok\": true or false}", "{'ok': True}", " FAIL"),
    48: ("Where is my parcel?", "It was delivered yesterday.", "fail"),
}

with open("log.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["row_id", "user_message", "model_output", "label"])
    for i in range(50):
        if i in failures:
            message, output, label = failures[i]
        else:
            message, output = "routine question " + str(i), "acceptable answer " + str(i)
            label = "pass"
            if i in (2, 27, 36):
                label = "PASS"
            if i in (7, 30):
                label = "Pass "
        writer.writerow([i, message, output, label])
```

#### Step 2: the bootstrap script

Save this as `boot.py` in the same folder.

```python
import csv
import random

def load_outcomes(path):
    outcomes = []
    with open(path, newline="") as f:
        for row in csv.DictReader(f):
            # Clean first: " FAIL" and "Fail" both mean fail.
            label = row["label"].strip().lower()
            # Stop on anything unknown instead of silently calling it a fail.
            assert label in ("pass", "fail"), "bad label in row " + row["row_id"]
            outcomes.append(1 if label == "pass" else 0)   # 1 for pass, else 0
    return outcomes

def one_replicate(outcomes):
    n = len(outcomes)              # draw as many rows as the log has
    times_drawn = {}               # row number -> how often it was picked
    passes = 0
    for draw in range(n):
        i = random.randrange(n)    # any of 0..n-1, every time: WITH replacement
        times_drawn[i] = times_drawn.get(i, 0) + 1   # .get gives 0 if unseen
        passes = passes + outcomes[i]
    return passes / n, times_drawn  # hands back two values

outcomes = load_outcomes("log.csv")
assert len(outcomes) == 50         # known answers, checked before any randomness
assert sum(outcomes) == 41

# Look inside one replicate
random.seed(7)
rate, times_drawn = one_replicate(outcomes)
missing = []
for i in range(50):
    if i not in times_drawn:
        missing.append(i)
print("first replicate:", rate)
print("different rows drawn:", len(times_drawn))
print("rows never drawn:", missing)
print("times row 37 drawn:", times_drawn.get(37, 0))

# Now make 10,000 replicates
random.seed(7)                     # seed ONCE, before the outer loop
replicates = []
for r in range(10000):
    rate, times_drawn = one_replicate(outcomes)
    replicates.append(rate)
assert len(replicates) == 10000

tally = {}
for rate in replicates:
    tally[rate] = tally.get(rate, 0) + 1
print("first five:", replicates[:5])
for value in [0.68, 0.74, 0.78, 0.82, 0.86, 0.9, 0.96]:
    print(value, tally.get(value, 0))
```

#### Step 3: read the output

Run with Python 3.13, the script gives these results. Another Python version may draw different rows.

```text
first replicate: 0.82
different rows drawn: 27
rows never drawn: [0, 1, 10, 12, 16, 17, 21, 22, 24, 28, 29, 30, 31, 33, 38, 39, 42, 44, 45, 46, 47, 48, 49]
times row 37 drawn: 4
first five: [0.82, 0.78, 0.84, 0.84, 0.86]
0.68 77
0.74 462
0.78 1037
0.82 1474
0.86 1191
0.9 512
0.96 26
```

- **The first replicate** left out 23 rows and drew row 37 four times. Its rate still came to 0.82. A matching rate does not mean the same rows were drawn.
- **The tally** (selected values only) shows that 0.82 is common, but rates such as 0.74 and 0.90 occur hundreds of times each. A single log of 50 could plausibly have shown them.

#### Why do rows vanish? Measure it

You can find the long-run fraction by simulation:

```python
import random
random.seed(1)
absent = 0
different = 0
for r in range(10000):
    seen = {}
    for draw in range(50):
        seen[random.randrange(50)] = True
    different = different + len(seen)
    if 0 not in seen:
        absent = absent + 1
print(absent / 10000, different / 10000)    # 0.3632 31.7916
```

Row 0 was missing from about **36%** of redraws. A typical redraw held about **32** different rows out of 50. Row 0 is not special, so the same applies to any row. The 27 seen above was simply a lower-than-typical redraw.

#### Why this is useful, and what it cannot do

Your log stands in for the wider stream of requests. Drawing from it imitates "collect another 50", with some kinds of row turning up more or less often than before.

It creates **no new information**. No replicate can contain a failure that is absent from `log.csv`. Making 10,000 replicates, or 10 million, gives a finer picture of the redraws from the **same 50 observations**. Your sample size is still 50.

**Why not draw without replacement?** Drawing 50 from 50 without returning any picks every row exactly once. Only the order changes. Every replicate would be $41/50 = 0.82$, so you would see no variation at all.

### Faded Example

Now change the statistic. Each row has two labels, one from a human and one from an LLM judge. **Positive class = fail.** You want replicates of the judge's recall: $TP/(TP+FN)$.

| Human | Judge | Count | Meaning |
| --- | --- | --- | --- |
| fail | fail | 2 | TP |
| fail | pass | 1 | FN |
| pass | pass | 45 | TN |
| pass | fail | 2 | FP |

The observed recall is $2/3$. Fill in the blanks `A` to `D`.

```python
import random
# Each item is a pair: (human label, judge label). "* 2" repeats it twice.
rows = ([("fail", "fail")] * 2 + [("fail", "pass")] * 1
        + [("pass", "pass")] * 45 + [("pass", "fail")] * 2)

random.seed(3)
recalls = []
undefined = 0
for r in range(10000):
    tp = 0
    fn = 0
    for draw in range(____A____):
        human, judge = rows[____B____]     # unpack one whole row
        if human == "fail" and judge == "fail":
            tp = tp + 1
        if ____C____:
            fn = fn + 1
    if ____D____:
        undefined = undefined + 1
    else:
        recalls.append(tp / (tp + fn))
```

> [!question] Fill A–D, then predict  
> Can a replicate ever have no recall at all? Why is `B` a single random row number, and not one for the human label and another for the judge label?

> [!check]- Answer & Why
>
> - `A`: `len(rows)`. A replicate has the same size as the log.
> - `B`: `random.randrange(len(rows))`. Every row is available on every draw.
> - `C`: `human == "fail" and judge == "pass"`. The human found a failure and the judge missed it.
> - `D`: `tp + fn == 0`. You cannot divide by zero.
>
> **One row number, not two:** the two labels describe the *same output*. Drawing them separately would pair one output's human label with another output's judge label, destroying the agreement you are trying to measure.
>
> **Yes, recall can be undefined.** With this seed, 420 of 10,000 replicates drew none of the 3 human-failed rows. Among the other 9,580, recall was 1.0 in 3,215 and 0.0 in 821. With only 3 real failures, this recall figure is very unstable.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| All 50 rows pass | Every replicate is 1.0. This does **not** show that the true rate is 1.0. | Say that the log contains no failures to redraw. Collect more cases. |
| A kind of input is missing from the log | No replicate can ever include it. | Add such cases to the log first. |
| Only a few rows of one important kind | Some replicates contain none of them, and an overall rate can hide them. | Count and report that group separately. |
| Judge labels treated as truth | The loop shows how the judge's pass rate varies. It cannot show that the judge is right. | Compare with human labels using TPR and TNR. |
| Rows are linked, such as one user retrying 10 times | Drawing single rows treats the retries as separate evidence, so the variation can look too small. | Draw whole users or conversations instead. |
| `random.seed(7)` placed *inside* the outer loop | All 10,000 replicates are identical. | Seed once, before the loop. |
| Trying many seeds and keeping the nicest result | You are choosing the answer. | Fix the seed before looking at results. |

### Exit Check (Unassisted Problem & Transfer)

Try all three without scrolling up.

> [!question] 1. By hand  
> The outcomes are `[1, 1, 0, 1, 0]`. The draws pick rows `2, 0, 2, 4, 2`. Give the replicate pass rate, the rows that vanished, and the sum of the "times drawn" counts.

> [!check]- Answer & Why  
> The drawn outcomes are `0, 1, 0, 0, 0`, so the replicate is $1/5 = 0.2$. Rows 1 and 3 vanished. The counts are row 0 once, row 2 three times and row 4 once, which sums to **5**. The sum always equals the number of draws, so the extra copies of row 2 leave other rows at zero.

> [!question] 2. Write it unaided  
> You have a list of 20 raw model outputs, and 14 of them parse as JSON. Write code that produces 2,000 replicates of the "parses as JSON" rate with a seed you choose. Include one `assert` whose answer you know in advance.

> [!check]- Answer & Why
>
> 
>
```python
import json
import random

def parses(text):
    try:
        json.loads(text)
        return 1
    except json.JSONDecodeError:
        return 0

def bootstrap(values, n_reps, seed):
    random.seed(seed)
    n = len(values)
    replicates = []
    for r in range(n_reps):
        total = 0
        for draw in range(n):
            total = total + values[random.randrange(n)]
        replicates.append(total / n)
    return replicates

assert bootstrap([1, 1, 1], 5, 0) == [1.0, 1.0, 1.0, 1.0, 1.0]
# With your list named outputs:
# values = []
# for text in outputs:
#     values.append(parses(text))
# reps = bootstrap(values, 2000, 42)
```
>
> Grade each output **once**, then resample the 0s and 1s. The check works because redrawing from all 1s can only give 1s. The inner loop uses the list's length (20 here), and 2,000 is only the number of replicates.

> [!question] 3. Transfer: a new statistic and a doubtful claim  
> A log holds 50 response times. The longest is 41 seconds and occurs once. A colleague says: "I'll bootstrap 10,000 times. That gives me 500,000 rows, so I'll find out how bad the slowest response can really get." What will the replicates of the **maximum** show, and what is wrong with the claim?

> [!check]- Answer & Why  
> No replicate maximum can exceed **41 seconds**, because every drawn value is copied from the log. About 36% of replicates will miss the single 41-second row and report a smaller maximum, so about 64% will report 41.
>
> The 500,000 draws are copies of 50 observations. They say nothing about a 60-second response that was never recorded. To learn about slower cases, you must collect more real responses.

### Retention Anchors

**Use it when** you have one sample and a statistic computed from it, and you want to see how that statistic varies under redraws.

**The recipe**

1. Clean and check the rows.
2. Set the seed once.
3. Draw `len(rows)` row numbers, with replacement.
4. Compute the statistic, and handle the undefined case.
5. Save that one replicate, then repeat thousands of times.

**Invariants**

- Replicate size = original size.
- The "times drawn" counts add up to that size.
- One redraw gives one replicate.
- Labels from the same row stay together.

**Error traps**

- "More replicates means more data." It does not.
- "Without replacement is just as good." It only reorders the rows.
- "A seed makes the result correct." It only makes it repeatable.

You now have a list of 10,000 pass rates. What you may conclude from that list is the subject of the next unit.
