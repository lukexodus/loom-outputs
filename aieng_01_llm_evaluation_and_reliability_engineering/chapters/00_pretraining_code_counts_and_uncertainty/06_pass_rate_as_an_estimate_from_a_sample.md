## Pass rate as an estimate from a sample

### Advance Organizer

**Where you are.** You can loop over a batch of replies and count the good ones (lists, dictionaries and `for` loops). You have also seen that rerunning the same model request can produce a different reply (sampling randomness).

**The problem this unit solves.** You grade some replies and get "80% passed". How much does that number tell you about how the system will behave on the replies you have not seen?

**Three ideas to learn:**

1. A pass rate is a proportion, meaning a part divided by a whole.
2. The rate you *observe* can differ from the system's *true* rate.
3. A probability is a long-run fraction, which you can find by simulation (a program that imitates a chance process).

> [!question] Entry Prediction  
> A system passes 80% of replies over the long run. You test it on 10 cases. Then you repeat that whole 10-case test 100 times, with new cases each time.
>
> 1. In about how many of the 100 tests do you see exactly 8 passes?
> 2. In about how many do you see 6 passes or fewer?
>
> Write down two numbers before opening the answer.

> [!check]- Answer & Why  
> Exactly 8 passes: about **30** of 100. Six or fewer: about **12** of 100.
>
> **Why:** each case passes or fails by its own chance. "80%" describes the long run and does not force every group of 10 to contain exactly 8 passes. You will reproduce these numbers below.

### Concrete-to-Abstract Model

#### One request, two outcomes

A shop's assistant gets this request twice. A grader marks each reply **pass** if it answers correctly under the 30-day return rule.

```text
SYSTEM: You answer questions for an online shop.
        Returns are accepted within 30 days of delivery.
USER:   I got my blender 3 weeks ago. Can I still send it back?

RUN 1:  Yes. Three weeks is inside the 30-day return window.      -> pass
RUN 2:  Our return window is 14 days, so it has closed, sorry.    -> fail
```

Nothing in the request changed. The model sampled a different reply, so one run of one input cannot tell you how often the system gets it right.

#### A messy 50-row log

Here are six rows pulled from different places in a 50-row log of graded replies. One row is one **case**: an input, the reply it got, and a verdict.

```csv
row,user_message,reply,verdict
3,Can I return a blender after 3 weeks?,"Yes, you have 30 days.",pass
14,RETURN WINDOW??,30 days from delivery.,PASS
23,"bought it 40 days ago, refund?","Sure, I've started your refund!",fail
31,can i send back a toaster,,fail
38,Is day 30 still ok?,Yes. Day 30 is inside the window., pass 
47,how long do i have,You have 30 days after delivery.,pass
```

The mess is typical: `PASS` in capitals, stray spaces around `pass`, and an empty reply.

The **pass rate** is the part that passed divided by all the graded cases:

$$
\text{pass rate} = \frac{\text{passes}}{\text{graded cases}}
$$

The full log has 39 passes in 50 cases, so the rate is $39/50 = 0.78$, or 78%. Now split the same log into groups of ten:

| Rows | Passes | Pass rate in that group |
| --- | --- | --- |
| 1–10 | 9 | 90% |
| 11–20 | 7 | 70% |
| 21–30 | 8 | 80% |
| 31–40 | 6 | 60% |
| 41–50 | 9 | 90% |

Someone who read only rows 31–40 would report 60%. Someone who read only rows 41–50 would report 90%.

#### Observed rate and true rate

| Term | Meaning | Can you see it? |
| --- | --- | --- |
| **Observed rate** | Passes divided by cases in the sample you actually graded | Yes |
| **True rate** | The pass fraction over an endless stream of cases from the same source | No, you can only estimate it |

A **sample** is the limited set of cases you graded. The true rate belongs to one fixed setup: the same system version, the same kind of inputs and the same grading rule. Change any of these and you are estimating a different number.

```mermaid
flowchart TD
    A["Fixed setup: system, input source, grading rule"] --> B["True rate (hidden)"]
    B -->|"draw 10 cases"| C["Sample 1: 9 of 10"]
    B -->|"draw 10 cases"| D["Sample 2: 7 of 10"]
    B -->|"draw 10 cases"| E["Sample 3: 6 of 10"]
    C --> F["Each observed rate is one estimate of the true rate"]
    D --> F
    E --> F
```

**The rule to keep:** within one fixed setup, the true rate stays put while the observed rate moves from sample to sample.

Two things move it: which inputs you happened to draw, and which reply the model happened to sample for each input.

#### Probability by simulation

With a real system you don't know the true rate. In a simulation you *choose* it, then watch what samples of 10 do.

```python
import random   # Python's built-in tools for chance

def run_sample(true_rate, n_cases):
    passes = 0
    for case in range(n_cases):          # repeat n_cases times
        if random.random() < true_rate:  # a random number from 0 up to 1
            passes = passes + 1
    return passes

# counts[k] = how many samples had exactly k passes (k from 0 to 10)
counts = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

for sample_number in range(10000):
    k = run_sample(0.8, 10)
    counts[k] = counts[k] + 1

for k in range(11):
    print(k, counts[k] / 10000)
```

`random.random()` gives a new number each time, with every value from 0 up to 1 equally likely. It therefore lands below 0.8 in 80% of draws over the long run, which imitates a system with a true rate of 80%.

The **probability** of a result is the fraction of repeats in which it happens, as the number of repeats grows very large. Your printed shares will differ a little on every run. With 10,000 samples they will usually be within about 1 percentage point of these long-run values:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 260" role="img" aria-label="Long-run share of each pass count in 10-case samples when the true rate is 80 percent (svg_diagram)" style="max-width:100%;font-family:sans-serif">  
<title>Scatter of 10-case results at a true rate of 80% (svg_diagram)</title>  
<text x="230" y="18" text-anchor="middle" font-size="13" fill="currentColor">10-case samples, true rate 80% (svg_diagram)</text>  
<line x1="20" y1="210" x2="445" y2="210" stroke="currentColor" />  
<g fill="`#4a86c5`">  
<rect x="30" y="207" width="40" height="3" />  
<rect x="90" y="197" width="40" height="13" />  
<rect x="150" y="166" width="40" height="44" />  
<rect x="210" y="109" width="40" height="101" />  
<rect x="270" y="59" width="40" height="151" />  
<rect x="330" y="76" width="40" height="134" />  
<rect x="390" y="156" width="40" height="54" />  
</g>  
<g font-size="12" text-anchor="middle" fill="currentColor">  
<text x="50" y="201">0.6%</text>  
<text x="110" y="191">2.6%</text>  
<text x="170" y="160">8.8%</text>  
<text x="230" y="103">20.1%</text>  
<text x="290" y="53">30.2%</text>  
<text x="350" y="70">26.8%</text>  
<text x="410" y="150">10.7%</text>  
<text x="50" y="227">0–4</text>  
<text x="110" y="227">5</text>  
<text x="170" y="227">6</text>  
<text x="230" y="227">7</text>  
<text x="290" y="227">8</text>  
<text x="350" y="227">9</text>  
<text x="410" y="227">10</text>  
<text x="230" y="250">passes out of 10</text>  
</g>  
</svg>

The most common result is 8 of 10, yet it happens less than a third of the time. About 77% of samples land between 7 and 9 passes, and the rest fall outside that range.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: from raw log to honest claim

**Step 1: clean the verdicts, then count.**

```python
import csv

passes = 0
cases = 0
with open("returns_log.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        # strip() removes outer spaces; lower() makes letters lowercase
        verdict = row["verdict"].strip().lower()
        assert verdict == "pass" or verdict == "fail"
        if verdict == "pass":
            passes = passes + 1
        cases = cases + 1

print(passes, cases, passes / cases)
```

On the six rows shown above, this prints `4 6 0.6666666666666666`. On the full log it gives 39, 50 and 0.78.

*Why:* without cleaning, `PASS` and `pass` would not equal `pass`. The `assert` stops the script on a blank or unknown verdict instead of silently counting it.

**Step 2: decide what belongs in the denominator** (the bottom number). The log has two empty replies, both marked fail. Keep them, because a user who gets nothing has been failed.

*Why:* dropping them would give $39/48 \approx 81\%$. The data would be identical and the headline number higher, so state your counting rule.

**Step 3: report counts with the percentage.** Write "39/50 passed (78%)".

*Why:* "78%" alone hides how many cases stand behind it.

**Step 4: word the claim as an estimate.** "In this sample 78% passed, which estimates the true rate for this setup."

*Why:* 50 cases are still a sample. Another 50 could give a different number.

#### Faded step: how often does a healthy system look bad?

> [!question] Fill the two blanks  
> You want the share of 10-case samples that show 60% or lower, when the true rate is 80%. Complete the code (it reuses `run_sample`), then predict what it prints.
>
> 
>
```python
low = 0
for sample_number in range(10000):
    k = run_sample(0.8, 10)
    if ________:
        low = low + 1
print(________)
```

> [!check]- Answer & Why  
> The blanks are `k <= 6` and `low / 10000`. It prints a value near **0.12**.
>
> **Why:** 60% of 10 cases is 6 passes, and "or lower" includes 6. Dividing by the number of *samples* (10,000), not the number of cases (10), gives the long-run fraction. So roughly 1 test in 8 makes this unchanged 80% system look like a 60% system or worse.

#### Misconception repair

**Wrong idea:** "The pass rate I measured *is* the system's pass rate."

**What holds:** the measured rate is an exact fact about your sample and only an estimate about the system. In the simulation the true rate was exactly 80%, but about 70% of samples reported something else.

Two shortcuts fail for related reasons:

| Shortcut | Why it misleads |
| --- | --- |
| "I spot-checked 10 replies and all were fine." | A system that fails 1 reply in 5 still scores 10/10 in about 11% of such checks. If you also hand-picked easy inputs, the sample does not represent real use. |
| "This model scores high on a public leaderboard, so it will work for us." | A leaderboard (a public ranking on shared test questions) reports results for *its* inputs and grading rules. Your setup has its own true rate, which you have to estimate with your own cases. |

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Two engineers each test the same unchanged system on 10 fresh cases from the same source, using the same grading rule. One reports 90% and the other 70%. Did the system change? What differed, and what stayed fixed?

> [!check]- Answer & Why  
> These results give no good reason to think it changed.
>
> **Why:** the setup, and therefore the true rate, stayed fixed. The engineers drew different inputs, and the model sampled its replies separately for each. Each result is one estimate, so two honest estimates can differ by 20 points.

> [!question] Apply it to a new system  
> A model turns shop receipts into JSON. A reply passes if `json.loads` can read it. Last week it passed 7 of 10. After a prompt edit, it passed 9 of 10 on 10 new receipts from the same source. A teammate says, "The edit added 20 points."
>
> Write a simulation that tests how easily a useless edit could produce a jump this large. Assume a true rate of 80% both before and after. What do you tell the teammate?

> [!check]- Answer & Why
>
> 
>
```python
jumps = 0
for pair_number in range(10000):
    before = run_sample(0.8, 10)
    after = run_sample(0.8, 10)
    if after - before >= 2:
        jumps = jumps + 1

print(jumps / 10000)
```
>
> It prints about **0.20**.
>
> **Why:** both samples come from the same true rate, so every jump here is caused by chance alone. A gain of 2 or more passes still appears about 1 time in 5.
>
> Tell the teammate: "We observed 7/10 and then 9/10. That does not show the edit helped, and it does not show the edit did nothing." The 80% is an assumption chosen for this what-if test, not a measured fact. Also, "JSON can be read" says nothing about whether the amounts inside are correct.

### Retention Anchors

**Core primitives**

- Pass rate = passes ÷ graded cases.
- The observed rate describes your sample. The true rate describes the long run for one fixed setup.
- Probability is a long-run fraction, and simulation lets you estimate it.

**Causal edges**

- Different inputs drawn, plus different replies sampled, lead to different observed rates.
- A small sample can make an unchanged system look clearly better or worse.

**Boundary conditions**

- The simulation assumes every case has the same chance of passing and that one result does not affect another. Ten rephrasings of one question do not behave like 10 separate cases.
- A sample from the wrong source estimates the wrong rate, however carefully you count.
- One overall rate does not show which kinds of input are failing.
- The rate is only as trustworthy as the verdicts. A verdict from a person or from another model can be wrong, and the next unit shows how to check a grader's verdicts against the truth.
