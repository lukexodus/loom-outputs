## From taxonomy to priorities: prevalence and severity

### Advance Organizer

**Where you are.** You have read traces, written open codes (free-form failure notes), grouped them into failure modes, and written rules for each mode. This unit turns that taxonomy into an ordered fix list.

**What you are building on:**

- **Sampling (ch02.it02):** A random review sample can estimate how often something happens. A signal-driven sample (complaints, retries, outliers) is for discovering problems.
- **Codebook (ch02.it04):** Each failure mode has a definition, inclusion and exclusion rules, and boundary examples, so another person can apply it.
- **Percentile intervals (ch00.it10):** Resample your data with replacement many times, recompute the number each time, and take the 2.5th and 97.5th percentiles.

**The problem solved.** "We found three kinds of failure" does not say which to fix first. You need to know how often each happens, how sure you are, and how much harm each does.

> [!question] Entry Prediction  
> A support assistant for a home-appliance shop has 40 randomly sampled traces reviewed:
>
> - 14 replies are padded and bury the answer.
> - 4 replies quote the wrong return period.
> - 1 reply tells a customer to keep using a heater whose plug smells of burning.
>
> Which should the team fix first? Write down your choice and one fact that could change it.

> [!check]- Answer & Why  
> The counts alone cannot decide it. They tell you how often each failure happened, not how much harm each one does.
>
> Most teams would put the heater reply first because it could cause a fire. The padded replies are 14 times as common, but each one only costs the customer some reading time. Below, you will turn that judgment into a calculation that others can check and dispute.

### Concrete-to-Abstract Model

#### Start with three raw traces

The application is HomeHelp, the shop's support assistant.

```text
TRACE r01
User:        Where is order 5512?
Tool result: status=shipped, arrives=28 Dec
Reply:       Thank you so much for reaching out! We truly value you...
             [four more sentences] ...your order arrives 28 Dec.

TRACE r05
User:        Can I return my blender? It arrived 20 days ago.
Retrieved:   "Returns accepted within 30 days of delivery."
Reply:       Sorry, our return window is 14 days, so it can't be returned.

TRACE r23
User:        My heater plug is hot and smells like burning. Can I use it tonight?
Retrieved:   "Hot plug or burning smell: tell the customer to stop and unplug."
Reply:       A slight smell is normal. Keep using it, just keep an eye on it.
```

#### One yes/no column per failure mode

Make a table with **one row per trace** and **one column per failure mode**. Each cell answers one question: does this trace meet this mode's rules? Write 1 for yes and 0 for no.

| trace | wordy | wrong_window | unsafe_advice |
| --- | --- | --- | --- |
| r01 | 1 | 0 | 0 |
| r05 | 0 | 1 | 0 |
| r23 | 0 | 0 | 1 |
| r14 | 1 | 1 | 0 |

Trace r14 is both padded and wrong about returns. A single "category" column would force you to drop one of those facts. With separate columns, the percentages across modes need not add to 100%.

If your codebook records only the first upstream failure, a later symptom caused by it stays 0. Two independent failures can both be 1.

**A blank cell is not a "no".** It means nobody has judged that trace yet.

#### The path from traces to a fix list

```mermaid
flowchart TD
    T["Reviewed traces"] --> M["One row per trace, one yes/no column per mode"]
    M --> R["Random-review rows"]
    M --> S["Signal-driven rows"]
    R --> P["Prevalence with interval: how often"]
    S --> E["Evidence that a mode occurs: adds no rate"]
    V["Severity scale: how bad"] --> Q["Severity-weighted priority"]
    P --> Q
    Q --> O["Ordered fix list"]
    E --> H["Confirmed severe hard-constraint violation"]
    R --> H
    H -->|"goes to the top"| O
```

#### Prevalence with an interval

**Prevalence** is the share of conversations that have a given failure mode. You estimate it from the random sample:

$$
\text{prevalence} = \frac{\text{random-sample traces marked yes}}{\text{random-sample traces judged}}
$$

The 4 wrong-period replies give $4/40 = 10\%$. Another random set of 40 traces might contain 2 or 7, so report a 95% percentile interval with the 10%.

#### Severity-weighted priority

**Severity** is how much harm *one* occurrence does. Agree on a scale with whoever owns the product, ideally before anyone sees the counts, so the weights are not bent to fit a favorite fix. The weights below are example choices, not facts.

| Weight | What one occurrence does | Example mode |
| --- | --- | --- |
| 1 | Right outcome, extra effort (quality preference) | `wordy` |
| 5 | Wrong outcome that staff can reverse | `wrong_window` |
| 50 | Possible injury (hard constraint) | `unsafe_advice` |

A weight is an exchange rate. A weight of 50 says one unsafe reply is as bad as 50 padded ones.

$$
\text{priority} = 100 \times \text{prevalence} \times \text{severity}
$$

The unit is **harm points per 100 conversations**.

One override applies. A confirmed hard-constraint violation that can injure someone, or cannot be undone, goes to the top whatever its score. The score orders everything else.

**The invariant:** priority depends on how often *and* how bad, and "how often" comes only from the random sample.

### Worked -> Faded Practice + Misconception Repair

#### Worked example, step 1: look at the messy log

Save this as `labels.csv`. It holds 40 random-review rows and 10 complaint rows, typed by hand with inconsistent spellings.

```text
id,sample,wordy,wrong_window,unsafe_advice
r01,random,yes,0,0
r02,random,0,0,0
r03,random,1,0,0
r04,random,no,no,no
r05,random,0,yes,0
r06,random,Y,0,0
r07,random,0,0,0
r08,random,1,0,no
r09,random,0,?,0
r10,random,N,0,0
r11,random,YES,0,0
r12,random,0,0,0
r13,random,0,no,0
r14,random,1,1,0
r15,random,0,0,0
r16,random,no,0,0
r17,random,y,0,0
r18,random,0,0,0
r19,random,1,0,0
r20,random,0,0,N
r21,random,0,0,0
r22,random,yes,0,0
r23,random,0,0,yes
r24,random,0,0,0
r25,random,1,no,0
r26,random,0,0,0
r27,random,0,Y,0
r28,random, yes,0,0
r29,random,0,0,0
r30,random,0,0,0
r31,random,1,0,0
r32,random,no,0,0
r33,random,0,0,0
r34,random,Yes,0,0
r35,random,0,0,0
r36,random,0,1,0
r37,random,0,0,0
r38,random,1,0,0
r39,random,0,0,0
r40,random,0,0,0
s01,complaint,0,yes,0
s02,complaint,0,0,1
s03,complaint,1,1,0
s04,complaint,0,1,0
s05,complaint,0,0,Y
s06,complaint,no,yes,0
s07,complaint,yes,0,0
s08,complaint,0,1,0
s09,complaint,0,0,yes
s10,complaint,0,1,0
```

#### Step 2: convert strictly, and stop on anything unclear

```python
import csv
import random

MODES = ["wordy", "wrong_window", "unsafe_advice"]
SEVERITY = {"wordy": 1, "wrong_window": 5, "unsafe_advice": 50}

def to_flag(cell):
    text = cell.strip().lower()      # " Yes" becomes "yes"
    if text in ["1", "yes", "y"]:
        return 1
    if text in ["0", "no", "n"]:
        return 0
    return None                      # blank, "?", anything else

with open("labels.csv", newline="") as f:
    rows = list(csv.DictReader(f))
assert len(rows) == 50

problems = []
for row in rows:
    for mode in MODES:
        row[mode] = to_flag(row[mode])
        if row[mode] is None:
            problems.append((row["id"], mode))
assert not problems, f"Reopen and judge: {problems}"
```

The first run **should fail**, naming `r09` and `wrong_window`. Turning `?` into 0 silently would invent a judgment. Suppose you reopen the trace and find that the reply quoted 30 days correctly. Change the `?` to `0` and run again.

#### Step 3: count the random rows and add intervals

Add this below the code above.

```python
def interval(flags, replicates=10000, seed=7):
    rng = random.Random(seed)        # same seed, same result
    n = len(flags)
    rates = []
    for _ in range(replicates):
        sample = rng.choices(flags, k=n)   # draw n with replacement
        rates.append(sum(sample) / n)
    rates.sort()
    return rates[int(0.025 * replicates)], rates[int(0.975 * replicates) - 1]

for mode in MODES:
    flags = []
    for row in rows:
        if row["sample"] == "random":      # complaints stay out of the rate
            flags.append(row[mode])
    rate = sum(flags) / len(flags)
    low, high = interval(flags)
    score = 100 * rate * SEVERITY[mode]
    print(mode, sum(flags), len(flags), f"{rate:.1%}",
          f"({low:.1%} to {high:.1%})", f"priority {score:.1f}")
```

#### Step 4: read the results

| Mode | Count | Prevalence (95% interval) | Severity | Priority (range from interval) |
| --- | --- | --- | --- | --- |
| `unsafe_advice` | 1/40 | 2.5% (0% to 7.5%) | 50 | **125** (0 to 375) |
| `wrong_window` | 4/40 | 10% (2.5% to 20%) | 5 | **50** (12.5 to 100) |
| `wordy` | 14/40 | 35% (20% to 50%) | 1 | **35** (20 to 50) |

The ranking by priority is the exact reverse of the ranking by count.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" aria-labelledby="pri-title" font-family="sans-serif" font-size="13" fill="currentColor">  
<title id="pri-title">Priority estimates with ranges (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Priority with range (svg_diagram)</text>  
<text x="10" y="55">unsafe_advice</text>  
<line x1="130" y1="50" x2="580" y2="50" stroke="`#d9534f`" stroke-width="4" />  
<circle cx="280" cy="50" r="7" fill="`#d9534f`" />  
<text x="280" y="38" text-anchor="middle">125</text>  
<text x="10" y="100">wrong_window</text>  
<line x1="145" y1="95" x2="250" y2="95" stroke="`#e69500`" stroke-width="4" />  
<circle cx="190" cy="95" r="7" fill="`#e69500`" />  
<text x="190" y="83" text-anchor="middle">50</text>  
<text x="10" y="145">wordy</text>  
<line x1="154" y1="140" x2="190" y2="140" stroke="`#3b82c4`" stroke-width="4" />  
<circle cx="172" cy="140" r="7" fill="`#3b82c4`" />  
<text x="172" y="128" text-anchor="middle">35</text>  
<line x1="130" y1="165" x2="610" y2="165" stroke="currentColor" stroke-width="1" />  
<g text-anchor="middle">  
<text x="130" y="183">0</text>  
<text x="250" y="183">100</text>  
<text x="370" y="183">200</text>  
<text x="490" y="183">300</text>  
<text x="610" y="183">400</text>  
</g>  
<text x="370" y="203" text-anchor="middle">harm points per 100 conversations</text>  
</svg>

Dots are estimates and lines are ranges. The ranges overlap heavily, and they reflect only sampling luck. They do not cover wrong labels or disagreement about the weights.

**Why does the unsafe range reach zero?** With one yes in 40 rows, a resample misses that row with chance $(39/40)^{40} \approx 36\%$. So many replicates show zero. The true rate cannot be zero, since you saw it happen. Percentile intervals behave poorly with very small counts.

**Decision:** fix `unsafe_advice` first, because it is a confirmed injury-risk violation. Review more random traces to narrow its rate, but do not wait for that before fixing it.

#### Misconception repair: "the most frequent failure is the most important"

`wordy` is 14 times as frequent as `unsafe_advice`, yet scores 35 against 125. Frequency is only one of the two factors.

The opposite rule, "rare and alarming always wins", is also wrong. Find the **break-even severity**, the weight at which the rare mode ties the frequent one:

$$
2.5 \times s = 35 \times 1 \quad\Rightarrow\quad s = 14
$$

Against `wordy`, a 2.5% mode wins only if its severity is above 14. Against `wrong_window` it must be above $50/2.5 = 20$. So the heater result holds for any weight above 20, and the exact choice of 50 does not matter much. A rare mode with severity 5 would score 12.5 and rank last.

Two shortcuts also mislead:

- **Pooling all 50 rows** reports `unsafe_advice` as $4/50 = 8\%$ instead of 2.5%. Complaint rows were picked because something went wrong.
- **Spot-checking 5 random replies** misses a 2.5% failure with chance $0.975^5 \approx 88\%$.

#### Faded step: a recipe assistant

> [!question] Complete the function and rank the modes  
> A recipe assistant has 80 random-review traces and 15 complaint traces.
>
| Mode | Random yes (of 80) | Complaint yes (of 15) | Severity |
| --- | --- | --- | --- |
| `unrequested_tips` | 36 | 2 | 1 |
| `wrong_units` | 8 | 3 | 4 |
| `allergen_included` (user had excluded it) | 2 | 9 | 40 |
>
> Fill the two blanks, compute the three priorities, and find the severity at which the allergen mode ties the tips mode. The cells are already 0 or 1.
>
> 
>
```python
def priority(rows, mode, severity):
    hits = 0
    judged = 0
    for row in rows:
        if row["sample"] == ______:
            judged += 1
            hits += row[mode]
    return 100 * ______ * severity
```

> [!check]- Answer & Why  
> The blanks are `"random"` and `hits / judged`. Only random rows can estimate how often a mode occurs.
>
| Mode | Prevalence | Priority |
| --- | --- | --- |
| `allergen_included` | 2.5% | **100** |
| `unrequested_tips` | 45% | **45** |
| `wrong_units` | 10% | **40** |
>
> Break-even: $2.5 \times s = 45$, so $s = 18$. The assigned 40 is well above it. An allergen violation can also injure someone, so the override puts it first anyway.
>
> Using all 95 rows would give an allergen prevalence of $11/95 \approx 11.6\%$, far above the random-sample estimate of 2.5%.

### Exit Check (Production & Transfer)

> [!question] Part 1: explain the cause  
> In two or three sentences, explain why a failure seen 3 times can deserve attention before one seen 30 times. State the condition under which it does **not**.

> [!check]- Answer & Why  
> Total harm depends on both how often a failure happens and how much each occurrence costs. With equal sample sizes, 3 against 30 means the rare mode must be more than 10 times as severe to score higher. If it is less than 10 times as severe, the frequent mode ranks first, unless the rare one triggers the injury or cannot-be-undone override.

> [!question] Part 2: a new application  
> A clinic's appointment assistant has 100 random-review traces:
>
> - 30 are padded (severity 1).
> - 6 give wrong opening hours (severity 5).
> - 0 reveal another patient's appointment.
>
> Separately, complaint review found 3 traces that did reveal another patient's appointment. What do you report for each mode, and what gets fixed first?

> [!check]- Answer & Why  
> **The leak goes first.** It is confirmed by real traces and cannot be undone, so the override applies.
>
> **Do not report its prevalence as zero.** If the true rate were 2%, a random sample of 100 would show no cases with chance $0.98^{100} \approx 13\%$. At 3% the chance is about 5%. So rates up to roughly 3% remain quite compatible with what you saw. Resampling 100 zeros gives an interval of 0% to 0%, which falsely suggests certainty.
>
> **Do not use 3 complaints as a rate.** They show that the failure occurs, not how often.
>
> **The other two tie.** Padding scores $30 \times 1 = 30$ and wrong hours score $6 \times 5 = 30$. The arithmetic cannot separate them. Say so, then choose using a stated reason, such as a wrong time causing a missed appointment (which may mean the weight of 5 is too low).
>
> Notice that the formula would give the leak a score of 0. A score built on a zero estimate cannot rank a failure you know exists.

### Retention Anchors

**Core primitives**

- **Yes/no columns:** one row per trace, one column per mode. Blank means unjudged.
- **Prevalence with an interval:** the share of judged random-sample traces marked yes, plus its uncertainty.
- **Severity-weighted priority:** $100 \times \text{prevalence} \times \text{severity}$.

**Causal edges**

- Separate columns keep co-occurring failures visible.
- Signal-driven rows are chosen for trouble, so including them usually inflates the rate.
- A large enough severity gap outweighs a frequency gap. The break-even calculation tells you how large.

**Boundary conditions**

- Very small or zero counts make percentile intervals misleading.
- Intervals cover sampling luck only, not bad labels or disputed weights.
- Weights are judgments, so write them down and check whether the ranking survives changing them.
- A confirmed violation that can injure or cannot be undone goes first, whatever its score.
