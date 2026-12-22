## Unequal Outcomes: Build a Model, Then Test It

### Advance Organizer

**Where you are.** So far you have mostly found probabilities by *counting*: favorable outcomes over total outcomes. That works when symmetry gives every outcome the same chance, as with a fair coin or a fair die.

**The problem.** Many real things are lopsided. A **loaded die** has been altered so that some faces come up more often. A **router** (a program that picks which server handles each incoming request) may be set to send more traffic to a stronger server. Counting the names of the outcomes no longer gives the right answer.

**What you will be able to do:**

1. Write down the outcomes and how much chance each one gets.
2. Find the chance of any event by adding.
3. Test your description against data without being fooled by ordinary luck.

**Three refreshers**

- **Notation:** $f(x)$ means "the value $f$ gives for input $x$", $\ge$ means "at least", and $\Sigma$ means "loop through and add".
- **Simulation:** a trial function returns one outcome, a tally counts the outcomes over many trials, and a seed makes the pseudo-random run repeatable.
- **The three axioms:** no probability is negative, the whole sample space has probability 1, and probabilities of non-overlapping events add.

> [!question] Entry Prediction  
> A router is set to send 50% of requests to server A, 30% to B and 20% to C. Write down your answers before reading on.
>
> 1. What is the probability that a request does **not** go to A?
> 2. In 1,000 requests, will A get exactly 500?
> 3. If A gets 520, is the router broken?

> [!check]- Answer & Why
>
> 1. **0.5.** "Not A" means B or C. One request cannot go to both, so their chances add: $0.3 + 0.2 = 0.5$. Answering $2/3$ would treat the three servers as equally likely.
> 2. **Probably not.** 500 is the center of what the setting predicts, but each request is routed by chance, so totals vary from run to run.
> 3. **520 alone gives no good reason to think so.** You will see below that this gap is well within ordinary variation for 1,000 requests.

### Concrete-to-Abstract Model

#### Concrete: a loaded die as a bag of tickets

Suppose a loaded die behaves like drawing one ticket from a bag of 20 identical tickets, each labelled with a face:

| Face | 1 | 2 | 3 | 4 | 5 | 6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tickets | 2 | 2 | 2 | 3 | 3 | 8 | 20 |
| Share of tickets | 0.10 | 0.10 | 0.10 | 0.15 | 0.15 | 0.40 | 1.00 |

The **tickets** are equally likely, but the **faces** are not. What is the chance of an even face?

Count favorable tickets: faces 2, 4 and 6 hold $2 + 3 + 8 = 13$ tickets, so the chance is $13/20 = 0.65$.

Adding the shares gives the same result: $0.10 + 0.15 + 0.40 = 0.65$.

This is your old favorable-over-total rule, with the results grouped by face.

#### The general idea

- A **probability model** is a list of outcomes plus a **weight** (the probability) for each one. The outcomes must have no gaps or overlaps. The weights must be zero or more and add to 1.
- An **event** is a set of outcomes. Its probability is the sum of the weights inside it:

$$
P(E)=\sum_{o \in E} P(o)
$$

Here $o$ stands for one outcome and $P(o)$ for its weight. Adding is allowed because one trial produces only one outcome, so different outcomes never overlap.

```python
die = {1: 0.10, 2: 0.10, 3: 0.10, 4: 0.15, 5: 0.15, 6: 0.40}

def prob(model, event):
    total = 0.0
    for outcome in event:          # visit each outcome in the event
        total += model[outcome]    # add its weight
    return total

print(round(prob(die, {2, 4, 6}), 2))   # 0.65
```

`round` hides the tiny leftover digits that computer decimals can produce.

A fair die is the special case where all six weights are $1/6$. Adding three of them gives $3/6$, which is favorable over total again.

#### Predicted versus observed

A **predicted frequency** is what the model points to before you collect data:

$$
\text{predicted count} = \text{number of trials} \times P(E)
$$

For 1,000 rolls of the loaded die, the predicted count of even faces is $1000 \times 0.65 = 650$. An **observed frequency** is what actually happened. The two usually differ a little. The range of counts that a correct model produces from run to run is its **wobble**.

```mermaid
flowchart TD
    M["Model: outcomes plus weights"] --> E["Event probability: add the weights"]
    E --> P["Predicted count: trials times probability"]
    M --> S["Simulate the same number of trials, many times"]
    S --> B["Band of ordinary counts, centered near the prediction"]
    D["Observed count from the real system"] --> C{"Inside the band?"}
    P --> B
    B --> C
    C -->|Yes| Y["Consistent with the model, not proof of it"]
    C -->|No| N["Evidence against: check weights, drift, code"]
```

**The invariant** (what stays true in every model here): weights are never negative, they total 1, and an event gets exactly the weight of its outcomes.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the router

**Situation.** The router splits traffic in the ratio $5 : 3 : 2$ among A, B and C. In a log of 1,000 requests, 786 went to A or B. Does that fit the setting?

**Step 1: Write the model.** There are $5 + 3 + 2 = 10$ parts, so the weights are A = 0.5, B = 0.3 and C = 0.2. *Why:* weights must total 1, so each part is divided by the total number of parts.

**Step 2: Add the weights in the event.** $P(\text{A or B}) = 0.5 + 0.3 = 0.8$. The complement gives the same: $1 - 0.2 = 0.8$. *Why:* two routes to one answer catch arithmetic slips.

**Step 3: Predict.** $1000 \times 0.8 = 800$. *Why:* the log records counts, so the model must speak in counts.

**Step 4: Measure the wobble.** To simulate unequal weights, give each server a length on a strip from 0 to 1. A pseudo-random draw lands somewhere on the strip.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" role="img" aria-label="(svg_diagram) Router weights as lengths on a strip from 0 to 1">  
<title>(svg_diagram) Router weights as lengths on a strip from 0 to 1</title>  
<rect x="20" y="55" width="300" height="50" fill="`#2563a8`" />  
<rect x="320" y="55" width="180" height="50" fill="`#a85a18`" />  
<rect x="500" y="55" width="120" height="50" fill="`#3d7a45`" />  
<g font-family="sans-serif" font-size="16" fill="`#ffffff`" text-anchor="middle">  
<text x="170" y="86">A: weight 0.5</text>  
<text x="410" y="86">B: 0.3</text>  
<text x="560" y="86">C: 0.2</text>  
</g>  
<line x1="398" y1="30" x2="398" y2="55" stroke="`#888888`" stroke-width="2" />  
<polygon points="398,55 393,45 403,45" fill="`#888888`" />  
<g font-family="sans-serif" font-size="14" fill="`#888888`">  
<text x="398" y="22" text-anchor="middle">draw 0.63 goes to B</text>  
<text x="20" y="128">0</text>  
<text x="320" y="128" text-anchor="middle">0.5</text>  
<text x="500" y="128" text-anchor="middle">0.8</text>  
<text x="620" y="128" text-anchor="end">1</text>  
</g>  
</svg>

```python
import random

def route():                       # one trial
    u = random.random()            # from 0 up to, not including, 1
    if u < 0.5:
        return "A"
    if u < 0.8:
        return "B"
    return "C"

def a_or_b_count(n):               # one run of n requests
    count = 0
    for _ in range(n):
        if route() in {"A", "B"}:
            count += 1
    return count

random.seed(7)
runs = []
for _ in range(2000):              # repeat the whole run 2,000 times
    runs.append(a_or_b_count(1000))
runs.sort()
print(runs[50], runs[-51])         # trim 50 runs (2.5%) from each end
```

The printed pair brackets the middle 95% of simulated counts. Expect roughly **775 to 825**, with small differences between seeds.

**Step 5: Judge.** 786 is inside the band, so the log is consistent with the setting. *Why:* a router that really uses these weights often produces counts this far from 800. This does not **prove** the weights are exactly right, since nearby weights could also produce 786.

The 95% cut is a chosen convention, so choose it before looking at the data. Even a correct model lands outside this band about 1 time in 20.

#### Faded example: your turn

A help desk model says incoming tickets arrive with these relative amounts:

| Priority | low | medium | high | urgent |
| --- | --- | --- | --- | --- |
| Parts | 8 | 6 | 4 | 2 |

**Step 1 (done):** there are 20 parts, so the weights are 0.40, 0.30, 0.20 and 0.10.

**Step 2 (done):** the event is "high or urgent", written {high, urgent}.

> [!question] Complete steps 3 to 5  
> In 2,000 tickets, 690 were high or urgent. Simulating the model gives a middle-95% band of about 560 to 640.
>
> 3. Find $P(\text{high or urgent})$.
> 4. Find the predicted count.
> 5. State your verdict and what it does and does not show.

> [!check]- Answer & Why  
> 3. $0.20 + 0.10 = 0.30$. A ticket has one priority, so the two weights add.  
> 4. $2000 \times 0.30 = 600$.  
> 5. 690 is well outside 560 to 640, so this is strong evidence against the model **as applied to these tickets**. It does not say why. The weights may be wrong, the mix may have changed, or priorities may be recorded differently from what the model assumes.

#### Misconception 1: "Three outcomes, so each has probability 1/3"

The axioms require weights that are non-negative and total 1. They do **not** require equal weights. Equal weights are an extra assumption that needs a reason, such as physical symmetry.

**Test it.** Suppose A receives 500 of 1,000 requests. An equal-weights model predicts about 333, with a middle-95% band of about 304 to 363. The count of 500 is far outside, so that model fails. The number of names on a list tells you nothing about how chance is shared among them.

#### Misconception 2: "The data differ from the model, so the model is wrong"

Even when A's weight is exactly 0.5, a run of 1,000 requests gives exactly 500 only about 2.5% of the time. A rule that rejects every gap would reject a correct model in most runs.

The size of a gap has to be judged against the number of trials. Here A receives 52% each time, under the model $P(A)=0.5$:

| Requests | A observed | Approximate middle-95% band | Verdict |
| --- | --- | --- | --- |
| 100 | 52 | 40 to 60 | Consistent |
| 1,000 | 520 | 469 to 531 | Consistent |
| 100,000 | 52,000 | 49,690 to 50,310 | Evidence against |

As you saw when flipping and rolling repeatedly, relative frequency tends to settle as trials pile up. The band, measured as a **share**, gets narrower, so a steady 2-point gap eventually stands out.

#### Where the model breaks: drifting weights

**Drift** means the weights change while you are collecting data. Imagine someone changes the router halfway through 1,000 requests:

| Period | Weights A, B, C | Typical counts A, B, C |
| --- | --- | --- |
| First 500 | 0.7, 0.2, 0.1 | 350, 100, 50 |
| Last 500 | 0.3, 0.4, 0.3 | 150, 200, 150 |
| **All 1,000** | no single setting | **500, 300, 200** |

The totals match the 0.5, 0.3, 0.2 model perfectly, yet that model describes neither half. For 500 requests it predicts A near 250, with a band of about 228 to 272. Both 350 and 150 are far outside.

So when weights might drift, split the data by time and check each piece. The simulation also assumes every request uses the same weights **regardless of where earlier requests went**. If the router keeps sending a returning user to the same server, that assumption fails and the simulated band can be too narrow.

### Exit Check (Production & Transfer)

Close the notes above. You may run Python, but write the model and code yourself.

> [!question] 1. Explain the cause  
> Why may you add weights to get an event's probability? And why can "favorable faces over total faces" fail for a loaded die when "favorable tickets over total tickets" works?

> [!check]- Answer & Why  
> One trial produces exactly one outcome, so separate outcomes cannot happen together. The additivity axiom then lets their probabilities add.
>
> Favorable over total needs **equally likely** items. In the bag model the tickets are equally likely by assumption, but the faces own different numbers of tickets. Counting faces gives a face with 8 tickets the same importance as a face with 2.

> [!question] 2. Apply it to something new  
> When a game monster is defeated, exactly one thing happens: nothing drops (0.50), a coin drops (0.30), a potion drops, or a gem drops. A potion is 3 times as likely as a gem.
>
> - (a) Write the full model.
> - (b) Find $P(\text{potion or gem})$.
> - (c) Over 400 defeats, you see 27 gems. Write a simulation and judge the model.
> - (d) Over 40,000 defeats, you see 2,700 gems. Judge again and explain any change.

> [!check]- Answer & Why  
> **(a)** Let $g$ be the gem weight, so the potion weight is $3g$. The total is 1:
>
> $$
> 0.50 + 0.30 + 3g + g = 1 \;\Rightarrow\; 4g = 0.20 \;\Rightarrow\; g = 0.05
> $$
>
> The model is nothing 0.50, coin 0.30, potion 0.15, gem 0.05.
>
> **(b)** $0.15 + 0.05 = 0.20$.
>
> **(c)** The predicted count is $400 \times 0.05 = 20$.
>
> 
>
```python
import random

def drop():
    u = random.random()
    if u < 0.50:
        return "nothing"
    if u < 0.80:
        return "coin"
    if u < 0.95:
        return "potion"
    return "gem"

def gem_count(n):
    count = 0
    for _ in range(n):
        if drop() == "gem":
            count += 1
    return count

random.seed(1)
runs = []
for _ in range(2000):
    runs.append(gem_count(400))
runs.sort()
print(runs[50], runs[-51])
```
>
> The band is roughly 12 to 29. The count of 27 is inside, so it is consistent with the model even though it is well above 20.
>
> **(d)** The predicted count is 2,000 and the band is roughly 1,915 to 2,085. The count of 2,700 is far outside. The observed share is 6.75% both times, but with many more trials a correct 5% model very rarely strays that far. Next, check the code that picks drops and whether the weights changed during the period.
>
> To simulate 40,000 defeats, use 200 runs and `print(runs[5], runs[-6])`. This is faster, though the band endpoints will be rougher.

### Retention Anchors

**Core primitives**

- **Model:** outcomes with no gaps or overlaps, plus non-negative weights totalling 1.
- **Event probability:** the sum of the weights of the outcomes in the event.
- **Predicted count:** trials times event probability. **Observed count:** what happened.

**Causal edges**

- One outcome per trial → no overlap between outcomes → weights add.
- Chance in each trial → counts wobble → a gap alone does not refute a model.
- More trials → narrower band as a share → smaller lasting gaps can be detected.

**Boundary conditions**

- Equal weights need a stated reason. A list of names is not one.
- "Inside the band" means consistent, not proven.
- One fixed model fails when weights drift. Totals can hide it, so check over time.
- The band you simulate is only as good as the assumptions in your trial function.
