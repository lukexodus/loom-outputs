## Correcting a judge's pass rate

### Advance Organizer

**Where you are.** You have built a one-criterion LLM judge, improved it on the development split, and measured it once on held-out human labels. Now you run it on production outputs that no human has labeled.

**The problem.** The judge makes mistakes, so the share of outputs it passes is distorted. You already measured *how* it makes mistakes, and this unit uses those measurements to undo the distortion.

**What you bring:**

- **TPR** (true positive rate): of the outputs humans passed, the share the judge also passed.
- **TNR** (true negative rate): of the outputs humans failed, the share the judge also failed.
- A pass rate from a sample is an *estimate* of the rate across all traffic.
- You can rearrange a linear equation to solve for one unknown.

Throughout this unit, **positive means "pass."**

> [!question] Entry Prediction  
> On held-out labels, your judge has TPR = 0.95 and TNR = 0.55. On 40 production outputs, it passes 30 (75%).
>
> Is the share of outputs a human would pass **higher than, equal to, or lower than** 75%? Write down a number before opening the answer.

> [!check]- Answer & Why  
> **Lower: about 60%.** This judge rarely rejects a good output (5% of them), but it lets through 45% of bad ones. The wrongly passed outputs add more to the 75% than the wrongly failed outputs take away.
>
> The answer is not 75% minus 45%. The 45% applies only to the *bad* outputs, and you don't yet know how many there are. That unknown is what you will solve for.

---

### Concrete-to-Abstract Model

#### Two rows where the judge is wrong

The criterion is: *every policy statement in the answer matches the retrieved policy.*

```text
trace t-017
user:       I bought the annual plan 20 days ago. Can I still get a refund?
retrieved:  Annual plans: full refund within 14 days of purchase.
assistant:  Yes, you're within the 30-day window, so I can start your refund.
judge:      PASS  "Clear, polite, and directly answers the refund question."
human:      FAIL  (claims 30 days; the policy says 14)
```

```text
trace t-031
user:       How do I cancel?
retrieved:  Cancel from Settings > Billing > Cancel plan.
assistant:  Settings > Billing > Cancel plan.
judge:      FAIL  "Too brief to be helpful."
human:      PASS  (matches the policy exactly)
```

`t-017` is a **false pass**, supported by a persuasive but wrong critique. `t-031` is a **false fail**, apparently from length bias.

#### The 50-row log

```text
trace_id,time,output_status,judge_verdict
t-001,09:02,ok,PASS
t-002,09:03,ok,pass 
t-002,09:03,ok,pass 
t-009,09:11,timeout,
t-017,09:20,ok,Pass
t-024,09:31,ok,"mostly fine, I think"
t-031,09:40,ok,FAIL
... (50 data rows in total)
```

Cleaning audit trail:

| Step | Rows removed | Rows left |
| --- | --- | --- |
| Raw log |  | 50 |
| Exact duplicates | 4 | 46 |
| Timeouts (infrastructure errors, not quality failures) | 3 | 43 |
| Unparseable verdicts (set aside and reported) | 3 | **40** |

After normalizing `PASS`, `pass`  and `Pass`, the judge passed 30 and failed 10. The **observed rate** is $30/40 = 0.75$. Assume these rows are a random sample of production traffic.

#### What you know about this judge

The one-time test on 80 held-out, human-labeled outputs gave:

|  | Judge: pass | Judge: fail | Total |
| --- | --- | --- | --- |
| **Human: pass** | 38 | 2 | 40 |
| **Human: fail** | 18 | 22 | 40 |

- $\text{TPR} = 38/40 = 0.95$. The denominator is the human passes.
- $\text{TNR} = 22/40 = 0.55$. The denominator is the human fails.
- So the judge wrongly passes $1 - \text{TNR} = 0.45$ of bad outputs.

This judge is deliberately lenient so that the effect is easy to see. In a real project, a TNR this low would probably miss your acceptance bar.

#### Count where the passes come from

Every judge pass comes from one of two places: a good output passed correctly, or a bad output passed by mistake.

$$
\text{observed passes} = \text{correct passes} + \text{false passes}
$$

Let **true** be the unknown share a human would pass. Picture 1,000 outputs behaving like the test measurement, with the judge passing 750.

```mermaid
flowchart TD
    A["1000 production outputs"] --> P["Human would pass: 1000 × true"]
    A --> F["Human would fail: 1000 × (1 − true)"]
    P -->|"TPR = 0.95"| CP["Correct passes: 950 × true"]
    P -->|"1 − TPR = 0.05"| FF["False fails: 50 × true"]
    F -->|"1 − TNR = 0.45"| FP["False passes: 450 × (1 − true)"]
    F -->|"TNR = 0.55"| CF["Correct fails: 550 × (1 − true)"]
    CP --> O["Judge says pass: 750"]
    FP --> O
```

Add the two branches that end in "pass":

$$
750 = 950 \times \text{true} + 450 \times (1 - \text{true}) = 450 + 500 \times \text{true}
$$

So $\text{true} = 300/500 = 0.60$.

Read the pieces:

- **450** is what the judge would pass even if *every* output were bad.
- **500** is how many extra passes you get when you go from all bad to all good.
- **300** is how far the observed count sits above that starting point.

#### The general formula

Replace the counts with rates:

$$
\text{observed} = \text{TPR} \times \text{true} + (1-\text{TNR}) \times (1-\text{true})
$$

Expand and collect the terms containing *true*:

$$
\text{observed} = (1-\text{TNR}) + \text{true} \times (\text{TPR} + \text{TNR} - 1)
$$

Solve for *true*:

$$
\boxed{\text{true} = \frac{\text{observed} + \text{TNR} - 1}{\text{TPR} + \text{TNR} - 1}}
$$

This **corrected pass rate** is called the **Rogan-Gladen estimator**. It comes from medical screening, where an imperfect test is used to estimate how common a condition is (Rogan and Gladen, 1978).

#### See it as a line

The formula before solving is a straight line. To correct a rate, start at the observed value, move across to the judge's line, and drop down to the true value.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 390" width="100%" role="img">  
<title>Observed rate against true rate for three judges (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="390" fill="`#ffffff`" />  
<line x1="70" y1="340" x2="480" y2="340" stroke="`#222222`" stroke-width="1.5" />  
<line x1="70" y1="340" x2="70" y2="30" stroke="`#222222`" stroke-width="1.5" />  
<line x1="70" y1="340" x2="470" y2="40" stroke="`#888888`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="70" y1="205" x2="470" y2="55" stroke="`#1565c0`" stroke-width="3" />  
<line x1="70" y1="175" x2="470" y2="160" stroke="`#d35400`" stroke-width="3" />  
<line x1="70" y1="115" x2="310" y2="115" stroke="`#222222`" stroke-width="1.5" stroke-dasharray="3 3" />  
<line x1="310" y1="115" x2="310" y2="340" stroke="`#222222`" stroke-width="1.5" stroke-dasharray="3 3" />  
<circle cx="310" cy="115" r="4.5" fill="`#1565c0`" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="62" y="344" text-anchor="end">0</text>  
<text x="62" y="209" text-anchor="end">0.45</text>  
<text x="62" y="119" text-anchor="end">0.75</text>  
<text x="62" y="59" text-anchor="end">0.95</text>  
<text x="62" y="40" text-anchor="end">1</text>  
<text x="70" y="357" text-anchor="middle">0</text>  
<text x="310" y="357" text-anchor="middle">0.60</text>  
<text x="470" y="357" text-anchor="middle">1</text>  
<text x="270" y="378" text-anchor="middle">true rate (human would pass)</text>  
<text x="18" y="190" text-anchor="middle" transform="rotate(-90 18 190)">observed rate (judge passes)</text>  
<line x1="325" y1="260" x2="350" y2="260" stroke="`#888888`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="356" y="264">perfect judge</text>  
<line x1="325" y1="282" x2="350" y2="282" stroke="`#1565c0`" stroke-width="3" />  
<text x="356" y="286">TPR .95, TNR .55</text>  
<line x1="325" y1="304" x2="350" y2="304" stroke="`#d35400`" stroke-width="3" />  
<text x="356" y="308">TPR .60, TNR .45</text>  
</g>  
</svg>

**The invariant:** the line runs from $1-\text{TNR}$ (when true = 0) to $\text{TPR}$ (when true = 1). Its rise is $\text{TPR} + \text{TNR} - 1$. That rise is how strongly the judge's pass rate responds to real quality.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the lenient judge

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Observed rate | $30/40 = 0.75$ | Use cleaned rows, with verdicts handled the same way as in the judge's test. |
| 2. Judge's rates | TPR 0.95, TNR 0.55 | Take them from the held-out test. Development figures may look too good because you tuned on them. |
| 3. Denominator | $0.95 + 0.55 - 1 = 0.50$ | Check that the judge responds to quality before dividing. |
| 4. Correct | $(0.75 + 0.55 - 1)/0.50 = 0.60$ | Remove the false-pass starting level, then rescale. |
| 5. Check forward | $0.95(0.60) + 0.45(0.40) = 0.75$ | The corrected rate must reproduce what the judge reported. |

**Report all of it:** "Judge passed 75% of 40 outputs. Corrected estimate: 60%, using TPR 0.95 and TNR 0.55 from 80 held-out labels."

The correction fixes the **rate**, not the rows. It cannot tell you *which* of the 30 passes are false.

#### Faded example: your turn

A stricter judge for the same application passes 22 of 50 scored outputs. Its held-out rates are TPR = 0.70 and TNR = 0.95.

> [!question] Complete the steps
>
> 1. Observed rate $= 22/50 = 0.44$
> 2. $\text{TPR} + \text{TNR} - 1 =$ ______
> 3. Corrected rate $=$ ______
> 4. Forward check: ______
>
> Also explain why the correction moves in the direction it does.

> [!check]- Answer & Why  
> 2. $0.70 + 0.95 - 1 = 0.65$  
> 3. $(0.44 + 0.95 - 1)/0.65 = 0.39/0.65 = 0.60$  
> 4. $0.70(0.60) + 0.05(0.40) = 0.42 + 0.02 = 0.44$
>
> **Why it moves up:** this judge wrongly fails 30% of good outputs and passes only 5% of bad ones. It loses far more good outputs than it gains bad ones, so it understates quality.

#### Misconception repair: "The judge's pass rate is the system's pass rate"

One judge reports **75%** and the other **44%**, yet both readings are consistent with a system whose true rate is **60%**. A reported rate reflects the system *and* the judge.

The two rates match for every system only when the judge is perfect (TPR = TNR = 1). An imperfect judge can also match by coincidence, when false passes and false fails cancel. For the lenient judge, that happens only at a true rate of 90%.

These shortcuts also fail:

| Shortcut | Result | What is wrong |
| --- | --- | --- |
| Multiply by accuracy: $0.75 \times 0.75$ | 0.56 | Accuracy mixes both kinds of error into one number. |
| Multiply by TPR: $0.75 \times 0.95$ | 0.71 | It ignores false passes. |
| Multiply by test-set precision: $0.75 \times 38/56$ | 0.51 | Precision's denominator is *judge passes*, so it changes with the mix of good and bad outputs. |

The test set was half good outputs, while production is estimated at 60% good. That changes precision from $38/56 = 0.68$ to $570/750 = 0.76$. TPR and TNR each look *within* one human label, so the good/bad mix alone does not change them.

#### When it breaks: TPR + TNR near 1

Look at the nearly flat orange line: TPR = 0.60 and TNR = 0.45, so the denominator is only **0.05**. Good and bad outputs pass at almost the same rate.

| Judge passes | Observed | Corrected |
| --- | --- | --- |
| 23 of 40 | 0.575 | $0.025/0.05 = 0.50$ |
| 24 of 40 | 0.600 | $0.050/0.05 = 1.00$ |

**One changed verdict moves the estimate from 50% to 100%.** With the rates held fixed, a change in the observed rate is multiplied by $1/(\text{TPR}+\text{TNR}-1)$:

- Denominator 0.50 multiplies by 2.
- Denominator 0.05 multiplies by 20.
- Denominator 0 makes the formula undefined. A judge that always passes (TPR = 1, TNR = 0) lands here.

A denominator below zero means the judge passes bad outputs more often than good ones, so treat it as a bug. There is no universal cutoff for "too close to zero." Report the multiplier, and improve the judge when it is large.

#### When the inputs don't fit

The formula also gives a misleading answer if TPR and TNR do not describe the judge's behavior on *these* outputs. Check that:

- The judge version, prompt and verdict handling match what you tested.
- The production outputs resemble the tested ones. A new kind of request may be harder to judge.
- The production rows are a random sample. A complaints-only sample estimates the rate among complaints.
- The error rates are similar across important slices. If they differ, label enough passes and fails in **each slice**, correct each one separately, then combine them using production frequencies.

#### Put it in your harness

```python
def corrected_rate(observed, tpr, tnr):
    signal = tpr + tnr - 1
    assert signal > 0.000001, "judge has no usable signal"
    return (observed + tnr - 1) / signal

assert abs(corrected_rate(0.75, 0.95, 0.55) - 0.60) < 0.000001
assert abs(corrected_rate(0.44, 0.70, 0.95) - 0.60) < 0.000001
```

The guard catches only a zero or negative denominator, allowing for tiny rounding. It would accept 0.05, so also report `1 / signal` next to the result.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says, "Our judge has TPR = 1.0. It never rejects a good answer, so we can trust its pass rate." Use the two sources of judge passes to respond.

> [!check]- Answer & Why  
> TPR = 1.0 removes false fails, but says nothing about **false passes**:
>
> $$
> \text{observed} = \text{true} + (1-\text{TNR})\times(1-\text{true})
> $$
>
> The second term is never negative, so in the long run the observed rate is at or above the true rate. It can be far above. At TNR = 0, the judge passes everything and reports 100% regardless of quality. You need TNR before you can interpret the pass rate.

> [!question] 2. Apply it to a new system  
> An HR assistant has two slices. Each judge rate below was measured on held-out labels from that slice.
>
| Slice | Share of traffic | Judge pass rate | TPR | TNR |
| --- | --- | --- | --- | --- |
| Leave questions | 80% | 0.83 | 0.90 | 0.80 |
| Payroll questions | 20% | 0.78 | 0.90 | 0.40 |
>
> The dashboard says, "Both slices look similar; overall 82%." Find the corrected rate for each slice and overall. What did the dashboard hide?

> [!check]- Answer & Why  
> **Leave:** $(0.83 + 0.80 - 1)/0.70 = 0.63/0.70 = 0.90$
>
> **Payroll:** $(0.78 + 0.40 - 1)/0.30 = 0.18/0.30 = 0.60$
>
> **Overall:** $0.8(0.90) + 0.2(0.60) = 0.84$
>
> The dashboard showed a 5-point gap between slices, but the corrected gap is **30 points**. The judge is much more lenient on bad payroll answers, which makes that slice look healthier than it is. The overall figure moved only from 82% to 84%, so checking the total alone would not reveal the problem.
>
> Payroll also has the smaller denominator (0.30), so its corrected rate is more sensitive to small errors in the inputs. Inspect its failure traces and improve the judge for that slice, then test the revised judge on fresh labels.

---

### Retention Anchors

**Core primitives**

- **Observed:** the share the judge passes.
- **True:** the share a human would pass.
- **Judge passes = correct passes + false passes.**

**Causal edges**

- A higher false-pass rate $(1-\text{TNR})$ pushes the observed rate up.
- A higher false-fail rate $(1-\text{TPR})$ pushes it down.
- $\text{true} = (\text{observed} + \text{TNR} - 1)/(\text{TPR} + \text{TNR} - 1)$
- A smaller positive denominator means small input errors become larger errors in the answer.

**Boundary conditions**

- A denominator of zero means the pass rate carries no information about quality.
- TPR and TNR must apply to this judge, these kinds of outputs, and this slice.
- The production sample must represent the traffic you are making claims about.
- The result is still an **estimate**. The next unit puts a confidence interval around it.
