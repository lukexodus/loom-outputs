## Many Independent Trials and 'At Least One'

### Advance Organizer

**Goal.** For a set of repeated trials, you will find three things by hand: the probability that the event **never** happens, that it happens **at least once**, and that one **particular sequence** of results occurs. You will also defend the assumption that makes the multiplication legal.

**Running example.** A program sends 50 **requests** (messages asking another computer, the **server**, for something). Each request **fails** (gets no successful answer) with probability 0.02. What is the chance that at least one of the 50 fails?

**Refreshers**

- **Powers:** $0.98^3$ means $0.98 \times 0.98 \times 0.98$.
- **Birthday experiment:** you found "at least one match" by computing "no match" and subtracting from 1.
- **Independence:** A and B are independent when learning that B happened leaves the chance of A unchanged, $P(A \mid B) = P(A)$.

**Use this procedure when** you have a fixed number of trials and you can defend that earlier results do not change the chances for later ones.

> [!question] Entry Prediction  
> Commit to an answer before reading on.
>
> 1. Since $50 \times 0.02 = 1$, is at least one failure among the 50 requests certain?
> 2. A fair coin is flipped six times. Which exact sequence is more likely: HHHHHH or HTHTTH?

> [!check]- Answer & Why
>
> 1. **No.** The probability is about 0.64. All 50 requests can succeed, and that happens about 36% of the time. Multiplying $50 \times 0.02$ counts some batches more than once.
> 2. **They are equally likely**, each $1/64$. HTHTTH *looks* more typical because it resembles the large group of mixed sequences, but it is only one member of that group.

### Conceptual Why + Worked Example

#### Start with only two requests

Picture 10,000 pairs of requests that split exactly in these proportions. The first request fails in 2% of pairs. Assume the first result tells you nothing about the second, so the second fails in 2% of **each** group.

```mermaid
flowchart TD
    A["10,000 pairs of requests"]
    A -->|"1st fails: 0.02"| B["200 pairs"]
    A -->|"1st succeeds: 0.98"| C["9,800 pairs"]
    B -->|"2nd fails: 0.02"| D["4 pairs: both fail"]
    B -->|"2nd succeeds: 0.98"| E["196 pairs: only 1st fails"]
    C -->|"2nd fails: 0.02"| F["196 pairs: only 2nd fails"]
    C -->|"2nd succeeds: 0.98"| G["9,604 pairs: neither fails"]
```

Read the bottom row:

- **Neither fails:** 9,604 pairs. This is 98% of 98%, so $0.98 \times 0.98 = 0.9604$.
- **At least one fails:** $10{,}000 - 9{,}604 = 396$ pairs, so the probability is 0.0396.
- **The shortcut $2 \times 0.02$** gives 0.04, or 400 pairs. It counts the 4 "both fail" pairs twice: once for the first request and once for the second.

#### Why multiplying works for more trials

Let $S_1, S_2, S_3$ mean "request 1, 2, 3 succeeds". The multiplication rule for joint events always says:

$$
P(S_1 \text{ and } S_2 \text{ and } S_3) = P(S_1) \times P(S_2 \mid S_1) \times P(S_3 \mid S_1 \text{ and } S_2)
$$

**Independent trials** means that knowing any combination of earlier results leaves the chance for the next one unchanged. Every conditional factor then becomes plain 0.98:

$$
P(\text{all three succeed}) = 0.98 \times 0.98 \times 0.98 = 0.98^3
$$

In the birthday experiment the factors kept changing, because each new person had fewer unused birthdays available. Here the factor stays the same.

#### Worked example: all 50 requests

**Step 0. State the assumption.** Every request fails with probability 0.02, whatever happened to the others.  
*Why:* steps 3 and 5 are only valid if this holds.

**Step 1. Turn the question around.** "At least one fails" covers exactly 1 failure, exactly 2, and so on up to 50. Its complement, "none fail", is a single case.  
*Why:* one case is much easier to compute than fifty.

**Step 2. Find the chance one request succeeds.** $1 - 0.02 = 0.98$.  
*Why:* "none fail" means "every request succeeds".

**Step 3. Multiply across the 50 trials.**

$$
P(\text{none fail}) = 0.98^{50} \approx 0.3642
$$

*Why:* independence gives the same factor 50 times.

**Step 4. Subtract from 1.**

$$
P(\text{at least one fails}) = 1 - 0.3642 = 0.6358
$$

*Why:* "none" and "at least one" do not overlap, and together they cover every batch.

**Step 5. Price one specific sequence:** only request 3 fails.

$$
0.98 \times 0.98 \times 0.02 \times \underbrace{0.98 \times \cdots \times 0.98}_{47 \text{ factors}} = 0.02 \times 0.98^{49} \approx 0.0074
$$

*Why:* each position contributes the probability of the result named for that position.

"Exactly one failure, **anywhere**" is a different event. It contains 50 such sequences that cannot happen together, so add them: $50 \times 0.02 \times 0.98^{49} \approx 0.3716$.

#### The general pattern

With $n$ independent trials, each having probability $p$ of the event:

| Question | Calculation |
| --- | --- |
| It never happens | $(1-p)^n$ |
| It happens at least once | $1-(1-p)^n$ |
| One specific sequence with the event in $k$ named positions | $p^k (1-p)^{n-k}$ |

#### Why $n \times p$ fails

| $n$ (with $p = 0.02$) | $n \times p$ | $1 - 0.98^n$ |
| --- | --- | --- |
| 1 | 0.02 | 0.0200 |
| 5 | 0.10 | 0.0961 |
| 50 | 1.00 | 0.6358 |
| 100 | 2.00 | 0.8674 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="520" style="max-width:100%;height:auto" role="img" aria-label="At least one failure compared with n times p (svg_diagram)" font-size="12" font-family="sans-serif">  
<title>At least one failure compared with n times p (svg_diagram)</title>  
<path d="M60 30 V270 H480" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 70 H480" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<path d="M60 270 L312 30" fill="none" stroke="`#ea580c`" stroke-width="2.5" />  
<polyline points="60,270 102,233.4 144,203.5 186,179.1 228,159.1 270,142.8 312,129.5 375,114 480,96.5" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<circle cx="270" cy="70" r="4" fill="`#ea580c`" />  
<circle cx="270" cy="142.8" r="4" fill="`#3b82f6`" />  
<g fill="currentColor">  
<text x="50" y="274" text-anchor="end">0</text>  
<text x="50" y="174" text-anchor="end">0.5</text>  
<text x="50" y="74" text-anchor="end">1.0</text>  
<text x="60" y="288" text-anchor="middle">0</text>  
<text x="165" y="288" text-anchor="middle">25</text>  
<text x="270" y="288" text-anchor="middle">50</text>  
<text x="375" y="288" text-anchor="middle">75</text>  
<text x="480" y="288" text-anchor="middle">100</text>  
<text x="270" y="310" text-anchor="middle">number of requests n</text>  
<text x="18" y="150" text-anchor="middle" transform="rotate(-90 18 150)">value</text>  
<text x="480" y="62" text-anchor="end">1 = certain</text>  
<text x="320" y="36">n × p</text>  
<text x="278" y="86">1.00</text>  
<text x="276" y="161">0.64</text>  
<text x="350" y="142">1 − 0.98ⁿ</text>  
</g>  
</svg>

The straight line passes 1, which no probability can do. The true curve climbs more slowly and stays below 1. The value $n \times p$ is a ceiling on the answer, not the answer. It is close only when it is small.

#### Why HHHHHH is not special

Six flips give $2^6 = 64$ equally likely sequences. HHHHHH is one of them, and so is HTHTTH. Each has probability $(1/2)^6 = 1/64$.

The event "3 heads and 3 tails in **any** order" contains $\binom{6}{3} = 20$ sequences, so its probability is $20/64$. A large group being likely does not make any one member more likely.

#### Check the arithmetic by simulation

```python
import random

P_FAIL = 0.02
N_REQUESTS = 50
N_BATCHES = 100_000

def one_batch():
    failures = 0
    for request in range(N_REQUESTS):
        if random.random() < P_FAIL:
            failures = failures + 1
    return failures

random.seed(7)
none_failed = 0
for batch in range(N_BATCHES):
    if one_batch() == 0:
        none_failed = none_failed + 1

print("P(none), simulated:        ", none_failed / N_BATCHES)
print("P(at least one), simulated:", (N_BATCHES - none_failed) / N_BATCHES)
print("P(none), by multiplying:   ", round(0.98 ** 50, 5))
```

Output:

```text
P(none), simulated:         0.36283
P(at least one), simulated: 0.63717
P(none), by multiplying:    0.36417
```

The relative frequency lands close to the calculation, as in your long-run flip and roll experiments. Note what this does **not** show. The script never lets one draw depend on an earlier result, so independence is built in. It checks your arithmetic, not whether a real server behaves this way.

### Faded Example

A program uploads 20 files. Each upload fails with probability 0.05.

> [!question] Fill the blanks  
> **Step 0.** Assumption: each upload fails with probability 0.05, ______.
>
> **Step 1.** $P(\text{one upload succeeds}) =$ ______
>
> **Step 2.** $P(\text{none of the 20 fail}) =$ ______ $\approx$ ______
>
> **Step 3.** $P(\text{at least one fails}) =$ ______ $\approx$ ______
>
> **Step 4.** $P(\text{only the first upload fails}) =$ ______ $\approx$ ______
>
> **Step 5.** Why is $20 \times 0.05$ not the answer to step 3?

> [!check]- Answer & Why  
> **Step 0.** "whatever happened to the other uploads." Without this, the later factors could differ from the first.
>
> **Step 1.** $1 - 0.05 = 0.95$. Success is the complement of failure.
>
> **Step 2.** $0.95^{20} \approx 0.3585$. "None fail" means 20 successes in a row, one factor each.
>
> **Step 3.** $1 - 0.3585 = 0.6415$. "At least one" is the complement of "none".
>
> **Step 4.** $0.05 \times 0.95^{19} \approx 0.0189$. There is one failure factor and 19 success factors.
>
> **Step 5.** It equals 1, which would mean certainty, yet all 20 succeed about 36% of the time. Adding counts batches with several failures several times.

### Boundary Conditions & Failure Modes

#### When one failure raises the chance of the next

Two common causes of this:

- A **retry** (resending a failed request right away) often reaches a server that is still in trouble.
- An **outage** (a stretch of time when the server is down) makes neighboring requests fail together.

Consider a made-up model where only the previous result matters:

- The first request fails with probability 0.02.
- After a failure, the next request fails with probability 0.50.
- After a success, the next request fails with probability $1/98$.

Each request still fails 2% of the time overall: $0.02 \times 0.50 + 0.98 \times \tfrac{1}{98} = 0.02$. Yet the pairs look very different:

| Out of 10,000 pairs | Independent | Failures clump |
| --- | --- | --- |
| Both fail | 4 | 100 |
| Exactly one fails | 392 | 200 |
| Neither fails | 9,604 | 9,700 |

"Both fail" is now 25 times as likely. For 50 requests, the multiplication rule still works if you use the correct conditional factors:

$$
P(\text{none fail}) = 0.98 \times \left(\tfrac{97}{98}\right)^{49} \approx 0.593
$$

So "at least one fails" drops from 0.636 to about **0.407**. Failures are packed into fewer batches. Knowing the 2% rate alone is not enough to answer the question.

#### Test the assumption with a log

A **log** is a recorded history of what happened. Here are 10,000 recorded pairs of back-to-back requests.

|  | Next failed | Next succeeded | Total |
| --- | --- | --- | --- |
| Previous failed | 90 | 110 | 200 |
| Previous succeeded | 110 | 9,690 | 9,800 |
| Total | 200 | 9,800 | 10,000 |

> [!question] Can you defend independence here?

> [!check]- Answer & Why  
> **No.** After a failure, the next request failed $90/200 = 45\%$ of the time. After a success, it failed $110/9{,}800 \approx 1.1\%$ of the time. The previous result changes the chance greatly.
>
> Real data rarely gives exactly equal shares, and a small gap can be chance. This gap is very large. Similar shares would *support* independence but would not prove it, since this table only compares neighboring requests.

#### Other limits

| Situation | What to do |
| --- | --- |
| Independent trials with different probabilities | Multiply each trial's own factor. A single power no longer works. |
| Drawing without replacement | Update each factor using what has already been removed. |
| Failures that affect later trials | Use conditional probabilities. Do not use $(1-p)^n$. |

To defend independence, say what could connect the trials (same server, same network, retries), what the records show, and what would make you withdraw the assumption.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A nightly job sends 12 emails. Each one bounces (is returned undelivered) with probability 0.1. Treat the emails as independent.
>
> 1. Find $P(\text{no bounces})$.
> 2. Find $P(\text{at least one bounce})$.
> 3. Find the probability that the first two bounce and the other ten are delivered.
> 4. A colleague says the answer to part 2 is $12 \times 0.1$. Give one reason this must be wrong.
> 5. Defend the independence assumption, and name one event that would break it.

> [!check]- Answer & Why
>
> 1. $0.9^{12} \approx 0.2824$. All 12 must be delivered, each with probability 0.9.
> 2. $1 - 0.2824 = 0.7176$. This is the complement of "no bounces".
> 3. $0.1^2 \times 0.9^{10} \approx 0.0035$. The sequence names a result for every position. It is not "exactly two bounces anywhere".
> 4. $12 \times 0.1 = 1.2$, and a probability cannot exceed 1. It counts nights with several bounces more than once.
> 5. A reasonable defense: the emails go to unrelated addresses on unrelated mail systems, so one bounce says little about another. It would break if the sending service were blocked, or if many addresses shared one mail server that went down. Records of past sends should be checked too.

> [!question] Transfer: a new situation  
> A box holds 10 cables, and 2 are faulty. You test 3, one after another, **without** putting any back. All selections are equally likely.
>
> 1. Before testing, each draw on its own has a 0.2 chance of being faulty. May you compute $P(\text{no faulty cable})$ as $0.8^3$?
> 2. Find $P(\text{at least one faulty cable})$.
> 3. Find the probability of the sequence faulty, good, good.

> [!check]- Answer & Why
>
> 1. **No.** The draws are not independent. Removing a good cable changes the mix left in the box. $0.8^3 = 0.512$ would apply if you put each cable back and mixed the box.
> 2. $P(\text{none faulty}) = \frac{8}{10} \times \frac{7}{9} \times \frac{6}{8} = \frac{7}{15}$, so $P(\text{at least one}) = \frac{8}{15} \approx 0.533$. The complement method still works; only the factors change.
> 3. $\frac{2}{10} \times \frac{8}{9} \times \frac{7}{8} = \frac{7}{45} \approx 0.156$. Each factor is conditional on the earlier draws.

### Retention Anchors

**Decision triggers**

- "At least one" → compute "none", then subtract from 1.
- "This exact sequence" → multiply one factor per position, in order.
- "Any order" → count the qualifying sequences and add their probabilities.
- Before raising anything to a power → check for **same probability** and **independent trials**.

**Invariants**

- $P(\text{at least one}) + P(\text{none}) = 1$.
- Every probability lies from 0 to 1.

**Error traps**

| Trap | Correction |
| --- | --- |
| At least one $= n \times p$ | It is $1-(1-p)^n$ for independent trials with the same $p$. |
| At least one $= 1 - p^n$ | That is "not **all** trials have the event". |
| A patterned sequence is less likely | All exact sequences of fair flips of the same length are equally likely. |
| Same overall failure rate means same answer | Dependence between trials can change it greatly. |
| A matching simulation proves independence | A simulation only reflects the assumptions written into it. |
