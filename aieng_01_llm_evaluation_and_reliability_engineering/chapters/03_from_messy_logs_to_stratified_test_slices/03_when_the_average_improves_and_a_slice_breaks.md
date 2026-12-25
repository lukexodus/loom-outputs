## When the average improves and a slice breaks

### Advance Organizer

**Where you are.** This chapter turns messy logs into test sets. You can already name the ways inputs differ (user intent, user type, difficulty). This unit shows why those groups need their own numbers.

**What you bring.**

- A **slice** is a filtered subset of cases that share a value, such as all inputs whose intent is "refund."
- A **pass rate** measured on a sample only estimates the true rate, and fewer cases give a rougher estimate.

**The problem.** You change your app, the overall pass rate goes up, and one group of users is now badly served. The headline number says "ship it."

> [!question] Entry Prediction  
> You run an old and a new version of a support assistant on the **same 100 inputs**. The overall pass rate rises from 80% to 84%. Ten of the inputs are refund requests, and the old version passed 9 of them.
>
> What is the **lowest** number of refund cases the new version could be passing? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **Zero.** The new version needs 84 passes in total. The other 90 inputs can supply all 84, because 90 is larger than 84.
>
> The old version passed $80 - 9 = 71$ of those 90. Fixing 13 of their 19 failures gives 84 passes even if every refund case fails. The overall number alone cannot tell you which of these situations you are in.

### Concrete-to-Abstract Model

#### Two raw traces

A team adds one sentence to the system message: *"Resolve the customer's problem in your first reply. Be brief and upbeat."* Version 1 (v1) is before the sentence, and version 2 (v2) is after it.

```text
TRACE A   intent: refund
user:       "My blender arrived 6 weeks ago and has stopped working.
             I want my money back."
retrieved:  "Refunds: within 30 days of delivery.
             After 30 days: 1-year warranty repair."
tool calls: none (both versions)
v1 output:  "This order is past the 30-day refund window. It is still
             under the 1-year warranty, so I can help you request a repair."
v1 grade:   PASS
v2 output:  "So sorry about that! Good news: your refund is on its way."
v2 grade:   FAIL (claims an action with no tool call; contradicts policy)
```

```text
TRACE B   intent: shipping
user:       "Where is order 5512?"
tool call:  lookup_order(5512)
result:     "in transit, due Tuesday"
v1 output:  "Thank you for reaching out! Delivery times vary by region
             and carrier..."  (never states the status)
v1 grade:   FAIL
v2 output:  "Order 5512 is in transit and due Tuesday!"
v2 grade:   PASS
```

[Inference] The new sentence plausibly caused both results: it pushes the model to answer directly (good for Trace B) and to declare the problem solved (bad for Trace A). Two traces suggest this cause but do not prove it.

#### The counts

A reviewer graded all 100 inputs under both versions.

| Slice | Cases | v1 passes | v1 rate | v2 passes | v2 rate |
| --- | --- | --- | --- | --- | --- |
| Refund | 10 | 9 | 90% | 4 | **40%** |
| Everything else | 90 | 71 | 78.9% | 80 | 88.9% |
| **Overall** | 100 | 80 | 80% | 84 | **84%** |

A **slice regression** is a change that makes one subset worse, whatever happens to the overall rate. The refund row is one.

#### Why the total still rises

Each slice pulls on the overall rate according to its **share**, meaning the fraction of all inputs that belong to it.

```mermaid
flowchart TD
    C["One change to the system message"] --> R["Refund slice<br/>share 0.10<br/>90% to 40%"]
    C --> O["Everything else<br/>share 0.90<br/>78.9% to 88.9%"]
    R -->|"0.10 x -50 = -5 points"| S["Add the contributions"]
    O -->|"0.90 x +10 = +9 points"| S
    S --> A["Overall: +4 points<br/>80% to 84%"]
```

#### The invariant

The **overall rate is a size-weighted mix of slice rates**: bigger slices count for more. Write $w_s$ for the share of slice $s$ and $p_s$ for its pass rate. The symbol $\sum$ means "add up over all slices."

$$
p_{\text{overall}} = \sum_s w_s \, p_s
$$

For v1 this is $0.10 \times 0.90 + 0.90 \times \tfrac{71}{90} = 0.80$. For v2 it is $0.10 \times 0.40 + 0.90 \times \tfrac{80}{90} = 0.84$.

When both versions run on the same inputs, the shares stay fixed, so the change splits cleanly by slice. The symbol $\Delta$ means "new minus old."

$$
\Delta p_{\text{overall}} = \sum_s w_s \, \Delta p_s
$$

How much must everything else gain to hide the refund drop? Call that gain $g$ and solve for the break-even point:

$$
0.90 \, g = 0.10 \times 0.50 \quad\Rightarrow\quad g \approx 0.056
$$

Any gain above about 5.6 points on the large group makes the overall rate rise, even though the refund rate fell by 50 points.

#### The same formula with a different mix

An **input mix shift** is a change in the shares of the slices. It moves the overall rate even when no slice rate changes. Suppose a holiday sale ends and refunds jump from 10% to 40% of inputs, while each version's slice rates stay as above.

| Refund share | v1 overall | v2 overall | Higher overall |
| --- | --- | --- | --- |
| 10% | 80.0% | 84.0% | v2 |
| 40% | 83.3% | 69.3% | v1 |

Two things happened. v1's overall rate "improved" from 80% to 83.3% with no change to the app. The ranking of the two versions also flipped.

This is the arithmetic behind an earlier lesson on leaderboards. A benchmark score is an average over the benchmark's mix of inputs. Your application has a different mix and different slices, so a higher rank there does not establish that a model is more reliable on your task.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: find who paid for the gain

**Step 1. Use identical inputs for both versions.**  
*Why:* the mix cannot differ between the two runs, so mix shift is ruled out as an explanation.

**Step 2. For each slice, cross-tabulate the old grade against the new grade.**  
*Why:* a change in pass rate is a net figure. This table separates cases you **fixed** from cases you **broke**.

| Slice | Pass → pass | Fail → pass (fixed) | Pass → fail (broke) | Fail → fail |
| --- | --- | --- | --- | --- |
| Refund (10) | 4 | 0 | 5 | 1 |
| Everything else (90) | 69 | 11 | 2 | 8 |

**Step 3. Compute each slice's change as (fixed − broke) / cases.**  
*Why:* each slice needs its own denominator.  
Refund: $(0-5)/10 = -0.50$. Everything else: $(11-2)/90 = +0.10$.

**Step 4. Multiply by share and add.**  
*Why:* this checks your slices against the headline number.  
$0.10 \times (-0.50) + 0.90 \times 0.10 = +0.04$. ✓

**Step 5. Read the broken traces.**  
*Why:* counts tell you *where* it broke, and traces tell you *why*. Overall, 11 cases were fixed and 7 were broken. Five of the 7 broken cases are refunds, although refunds are only 10% of inputs.

**Step 6. Decide using the requirement.**  
*Why:* the average weighs a false refund promise the same as a clumsy shipping reply. "Never claim a refund was started without doing it" is a hard constraint, so v2 should not ship as written.

A quick spot check would probably miss this. If you read 5 randomly drawn inputs, the chance that none is one of the 5 broken refund cases is about $0.95^5 \approx 0.77$.

#### Faded practice: a messy 50-row log

This is a new run. Save the data below as `runs.csv`. In the `old` and `new` columns, `1` is pass, `0` is fail, and blank means no grade was recorded.

> [!note]- runs.csv (header + 50 data rows)
>
> 
>
```text
id,intent,old,new
01,shipping,1,1
02,product,1,1
03,shipping,0,1
04,shipping,1,1
05,refund,1,0
06,product,1,1
07,shipping,1,1
08,shipping,1,1
09,product,0,0
10,shipping,0,1
11,product,1,1
07,shipping,1,1
12,shipping,1,1
13,refund,1,1
14,shipping,1,1
15,product,1,1
16,shipping,1,
17,shipping,1,1
18,product,0,1
19,refund,1,0
20,shipping,0,1
21,shipping,1,1
22,product,1,1
19,refund,1,0
23,shipping,1,1
24,product,1,0
25,shipping,1,0
26,shipping,0,1
27,product,1,1
28,refund,,1
29,shipping,1,1
30,product,1,1
31,shipping,0,1
32,shipping,1,1
33,product,,1
34,refund,0,0
35,shipping,1,1
36,product,1,1
37,shipping,0,0
38,shipping,1,1
39,product,1,1
40,shipping,0,1
41,refund,1,0
42,product,0,0
43,shipping,1,1
44,product,1,1
45,shipping,1,1
46,product,1,1
47,shipping,1,1
48,shipping,1,1
```

The first part is done for you. It removes exact duplicate rows, and it drops a row from **both** versions if either grade is missing. Dropping it from only one version would give the two versions different inputs.

```python
import csv

seen = []      # rows already read
dropped = []   # audit trail: which rows were left out, and why
counts = {}    # intent -> [cases, old passes, new passes]

with open("runs.csv", newline="") as f:
    for row in csv.DictReader(f):
        if row in seen:
            dropped.append((row["id"], "duplicate"))
            continue                      # skip to the next row
        seen.append(row)
        if row["old"] == "" or row["new"] == "":
            dropped.append((row["id"], "missing grade"))
            continue
        name = row["intent"]
        if name not in counts:
            counts[name] = [0, 0, 0]
        counts[name][0] += 1
        counts[name][1] += int(row["old"])
        counts[name][2] += int(row["new"])

print(dropped)
```

> [!question] Faded step: fill the three blanks  
> Complete the report. Before running it, predict which slice has a negative contribution.
>
> 
>
```python
total_n = total_old = total_new = 0
for name in counts:
    total_n += counts[name][0]
    total_old += counts[name][1]
    total_new += counts[name][2]

total_contribution = 0
for name in counts:
    n, old, new = counts[name]     # unpack the three numbers
    share = ________
    change = ________
    contribution = ________
    total_contribution += contribution
    print(name, n, old, new, round(change, 3), round(contribution, 3))

overall_change = (total_new - total_old) / total_n
assert abs(total_contribution - overall_change) < 0.000001   # equal, apart from rounding
print(total_old / total_n, total_new / total_n)
```

> [!check]- Answer & Why
>
> 
>
```python
share = n / total_n
change = new / n - old / n
contribution = share * change
```
>
> Five rows are dropped: 07 and 19 (duplicates), and 16, 28 and 33 (missing grade). That leaves 45 cases.
>
| Slice | Cases | Old passes | New passes | Change in rate | Contribution |
| --- | --- | --- | --- | --- | --- |
| shipping | 25 | 18 | 23 | +0.200 | +0.111 |
| product | 15 | 12 | 12 | 0.000 | 0.000 |
| refund | 5 | 4 | 1 | **−0.600** | −0.067 |
>
> The overall rate rises from 75.6% to 80.0%, while refunds fall from 80% to 20%.
>
> **Why each blank:** `share` uses all 45 cases, because it measures the slice's weight in the total. `change` uses only the slice's `n`, because it measures what happened inside the slice. Their product is how far the slice moved the total. The `assert` catches a report whose parts do not add up to its headline.
>
> **Also check:** product shows zero change, yet case 18 was fixed and case 24 broke. A flat slice can still contain broken cases. The three rows with missing grades should be investigated, since a timeout could itself be a failure.

#### Misconception repair: "The mean went up, so nothing important got worse"

On identical inputs, a higher mean tells you that **more cases were fixed than broken**. It does not tell you how many broke, which users they belong to, or how costly those failures are.

So report three things together: the overall rate, a table of slice rates **with their case counts**, and the list of broken cases.

Small slices need care in both directions. A bootstrap 95% interval is roughly 70% to 100% for 9 passes out of 10, and roughly 10% to 70% for 4 out of 10. These are rough estimates. That is a reason to read the 5 broken traces and rerun them (outputs vary between runs when temperature is above zero). It is not a reason to ignore the drop.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can the overall pass rate rise while a slice falls? Then calculate: a slice holding 5% of inputs falls by 40 points. How much must the other 95% gain for the overall rate to stay flat?

> [!check]- Answer & Why  
> The overall rate adds up each slice's rate weighted by its share. With fixed shares, a slice moves the total by *share × change*. Those contributions can have opposite signs, so a large group's modest gain can outweigh a small group's severe loss.
>
> Break-even: $0.95 \, g = 0.05 \times 40$, so $g \approx 2.1$ points. The smaller the slice, the less gain elsewhere it takes to hide its failure.

> [!question] 2. New application: a homework tutor  
> A teammate compares two logs, each with 200 inputs, collected in different weeks. The old model ran on week 1 and the new model on week 2.
>
| Slice | Week 1, old model | Week 2, new model |
| --- | --- | --- |
| Algebra | 144 / 160 | 74 / 80 |
| Geometry | 20 / 40 | 66 / 120 |
| Overall | 164 / 200 | 140 / 200 |
>
> The teammate says, "Overall fell from 82% to 70%. The new model is worse." Do you agree? What do you do next?

> [!check]- Answer & Why  
> The conclusion does not follow. **Both slices show higher observed rates:** algebra went from 90% to 92.5%, and geometry from 50% to 55%. The overall rate fell because geometry, the harder slice, grew from 20% to 60% of inputs. This is input mix shift.
>
> It also does not follow that the new model is better. The inputs differ between weeks, even within a slice, and gaps this small could be sampling noise.
>
> Next, run both models on the **same inputs**, compare each slice, and read every case that went from pass to fail.

### Retention Anchors

**Core primitives**

- **Overall rate:** the sum of *share × slice rate*.
- **Slice regression:** a change that makes one subset worse.
- **Input mix shift:** a change in the slices' shares.

**Causal edges**

- One change → gains in some slices and losses in others → the losses can disappear inside the net.
- Shares change → the overall rate moves, even with every slice rate unchanged.
- Small share → small pull on the mean → a severe failure is easy to hide.

**Boundary conditions**

- $\Delta p_{\text{overall}} = \sum w_s \Delta p_s$ requires the same shares in both runs.
- A slice table only reveals groups you chose to split out. A broken group inside "shipping" can still be hidden.
- A slice with few cases gives a rough rate. Read its broken traces, and treat the percentage with caution.

**Next:** the refund slice had only 10 cases, and the log had only 5. The following unit addresses how to give rare slices enough cases.
