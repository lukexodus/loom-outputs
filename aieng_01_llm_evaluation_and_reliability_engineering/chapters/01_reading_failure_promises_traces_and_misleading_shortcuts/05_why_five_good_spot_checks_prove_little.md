## Why five good spot checks prove little

### Advance Organizer

**Where you are:** Chapter 1, unit 15 of 72. You are learning to read failures before you build tools that measure them.

**Refreshers:**

- A pass rate measured on a sample is only an estimate of the true pass rate.
- In a failure trace, you look for the first step where observed behavior departs from expected behavior.

**The problem this unit solves:** someone tries five inputs, all five look good, and they say "it works". You will calculate how little that shows.

**Three new ideas:** independent events multiply, the chance of seeing no failures, and hand-picked sample bias.

> [!question] Entry Prediction  
> An LLM application fails on 10% of its inputs. You pick 5 inputs at random and check each output. How often will **all five pass**, so that you see no failure at all?
>
> (a) About 10% of the time  
> (b) About 30% of the time  
> (c) About 60% of the time  
> (d) Almost never
>
> Write down your choice and one sentence of reasoning before opening the answer.

> [!check]- Answer & Why  
> **(c), about 59%.** A clean run of five is the *most likely* result, even though the system fails 1 input in 10. Each check has a high chance (90%) of landing on a good case, and five such chances in a row shrink that figure more slowly than most people expect. The rest of this unit derives the number and then tests it.

### Concrete-to-Abstract Model

#### The specification and two traces

The application reads a bakery customer's chat message and records the order.

**Hard constraint:** `quantity` must equal the number of items the customer finally asks for.

A trace that passes:

```text
system:     Extract the order. Reply with JSON only:
            {"item": text, "quantity": number}
            quantity is the number the customer finally asks for.
user:       Can I get 2 ube cakes for Saturday?
completion: {"item": "ube cake", "quantity": 2}
```

A trace that fails:

```text
system:     (same as above)
user:       2 ube cakes please... actually make that 3.
completion: {"item": "ube cake", "quantity": 2}
```

The first upstream failure is the completion: expected `3`, observed `2`. The JSON is well formed and looks reasonable, but the customer gets the wrong order.

#### The log

Below are 50 logged requests, each already judged against the constraint. The `kind` column describes the message:

- `simple`: one quantity, stated once
- `extra`: the message also contains another number, such as a date or an age
- `change`: the customer changes the quantity partway through

Save this as `log.csv`.

```csv
id,kind,verdict
1,simple,pass
2,simple,PASS
3,simple,pass
4,simple,pass
5,simple, pass
6,extra,pass
7,simple,pass
8,change,fail
9,simple,pass
10,simple,pass
11,simple,PASS
12,extra,PASS
13,simple,pass
14,simple, pass
15,extra,pass 
16,simple,pass
17,change,FAIL
18,simple,pass
19,simple,pass
20,simple,PASS
21,extra,pass
22,simple,pass
23,change,pass
24,simple,Pass
25,simple,pass
26,simple,pass 
27,extra,Fail
28,simple,pass
29,simple,PASS
30,simple,pass
31,change, Fail
32,simple, pass
33,extra,pass
34,simple,pass
35,simple,pass 
36,extra, pass
37,simple,pass
38,simple,PASS
39,simple,pass
40,change,PASS
41,simple, pass
42,simple,Pass
43,extra,Pass
44,simple,pass 
45,simple,pass
46,change,fail 
47,simple,PASS
48,simple,pass
49,extra,pass
50,simple, pass
```

The verdicts are messy (`PASS`,  `Fail`, trailing spaces), so code must clean them before counting.

| kind | rows | failures |
| --- | --- | --- |
| simple | 35 | 0 |
| extra | 9 | 1 |
| change | 6 | 4 |
| **total** | **50** | **5** |

To keep the arithmetic exact, treat these 50 rows as the application's whole stream of requests. Its **true failure rate** is then $5/50 = 0.10$.

#### Start with two checks

A **spot check** means trying a few inputs and looking at the outputs. Here, each check draws one row at random from all 50 and then puts it back.

Picture running a two-check routine many times. Out of every 100 runs, on average:

- The first check passes in 90 runs.
- Of those 90 runs, the second check also passes in 90%, which is 81 runs.

The diagram below shows the same count as a tree:

```mermaid
flowchart TD
    S["100 runs"] -->|"check 1 passes: 0.9"| P["90 runs"]
    S -->|"check 1 fails: 0.1"| F["10 runs: failure seen"]
    P -->|"check 2 passes: 0.9"| PP["81 runs: no failure seen"]
    P -->|"check 2 fails: 0.1"| PF["9 runs: failure seen"]
```

So the chance that both pass is $0.9 \times 0.9 = 0.81$.

#### Why you may multiply

Two events are **independent** when knowing the result of one does not change the chance of the other. Because each row is put back, the second draw faces the same 50 rows as the first. Its chance of passing is still 0.9, whatever happened before.

**Independent events multiply:** the chance that all of them happen is their individual chances multiplied together.

#### Extend to any number of checks

For five checks:

$$
0.9 \times 0.9 \times 0.9 \times 0.9 \times 0.9 = 0.9^5 \approx 0.590
$$

The small raised 5 is an **exponent**. It says to use 0.9 as a factor five times.

| random checks | chance of seeing no failure |
| --- | --- |
| 1 | 0.900 |
| 2 | 0.810 |
| 3 | 0.729 |
| 5 | 0.590 |
| 10 | 0.349 |
| 20 | 0.122 |
| 29 | 0.047 |

**The invariant.** Let $f$ be the true failure rate and $n$ the number of independent random checks. The **chance of seeing no failures** is:

$$
P(\text{no failure seen}) = (1-f)^n
$$

The chance of seeing at least one failure is everything else: $1 - (1-f)^n$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: derive, then simulate

**Question:** with $f = 0.10$ and $n = 5$, how often does a spot check come back clean?

| Step | Work | Why this step |
| --- | --- | --- |
| 1 | Chance one check passes: $1 - 0.10 = 0.90$ | A clean run is made of passes, so start with the pass chance |
| 2 | Confirm independence: each draw uses the full log | Multiplying is justified only if one draw does not affect the next |
| 3 | $0.9^5 = 0.59049$ | All five must pass, so the five chances multiply |
| 4 | $1 - 0.59049 = 0.40951$ | This is how often the spot check reveals anything wrong |

Now confirm it without the formula. `random.choice(passed)` picks one item at random and leaves it in the list, so every pick is independent of the others.

```python
import csv
import random

passed = []
with open("log.csv", newline="") as f:
    for row in csv.DictReader(f):
        verdict = row["verdict"].strip().lower()   # clean the messy text
        assert verdict in ("pass", "fail")         # stop on anything unexpected
        passed.append(verdict == "pass")

print("rows:", len(passed), "failures:", passed.count(False))

def all_five_pass():
    for i in range(5):
        if not random.choice(passed):
            return False
    return True

random.seed(7)          # same random draws on every run
trials = 100000
clean = 0               # running counter of clean spot checks
for t in range(trials):
    if all_five_pass():
        clean = clean + 1

print("simulated:", clean / trials)
print("derived:  ", round(0.9 ** 5, 5))
print("first five rows pass:", all(passed[:5]))   # all() is True if every item is True
```

Output:

```text
rows: 50 failures: 5
simulated: 0.58965
derived:   0.59049
first five rows pass: True
```

The simulated value is a long-run fraction from 100,000 repetitions. It differs from the derived value by less than 0.001, which is ordinary sampling randomness. The last line of output matters in the misconception repair below.

**A boundary to notice:** if you require five *different* rows, the draws are no longer fully independent, because removing a passing row slightly changes what is left. For this log the chance is about 0.577 instead of 0.590. The conclusion is the same.

#### Faded practice 1: the arithmetic

> [!question] Fill the blanks  
> A system fails 20% of the time. You run 3 independent random checks.
>
> 1. Chance one check passes: ______
> 2. Chance all three pass: ______ × ______ × ______ = ______
> 3. Chance you see at least one failure: ______

> [!check]- Answer & Why
>
> 1. $1 - 0.2 = 0.8$
> 2. $0.8 \times 0.8 \times 0.8 = 0.512$
> 3. $1 - 0.512 = 0.488$
>
> **Why:** even a system that fails 1 input in 5 gets through three random checks slightly more often than not. You subtract from 1 at the end because "at least one failure" covers every outcome except "all pass".

#### Faded practice 2: the code

> [!question] Complete the two blanks  
> This finds the smallest number of random checks at which a system failing 20% of the time gives a clean run no more than 5% of the time.
>
> 
>
```python
chance = 1.0
first_n = 0
for n in range(1, 101):
    chance = ______
    if ______ and first_n == 0:
        first_n = n
print(first_n)
```

> [!check]- Answer & Why
>
> 
>
```python
    chance = chance * 0.8
    if chance <= 0.05 and first_n == 0:
```
>
> It prints **14**.
>
> **Why:** each extra check multiplies the chance of a clean run by 0.8. After 13 checks it is about 0.055, still above 0.05. After 14 it is about 0.044. The test `first_n == 0` keeps only the first `n` that qualifies.

#### Misconception repair: "The examples I tried look good, so the system is reliable"

This reasoning has two separate holes.

**Hole 1: luck.** Even with random inputs, five passes are compatible with very different systems.

| true failure rate | chance of 5 passes out of 5 |
| --- | --- |
| 1% | 0.951 |
| 10% | 0.590 |
| 30% | 0.168 |
| 50% | 0.031 |

A clean run is evidence against a badly broken system: one failing half the time rarely gets through. It cannot reliably separate a 1% system from a 10% system, and even a 30% system gets through about 1 time in 6.

Read the table in the right direction. The value 0.590 is the chance of a clean run **given** a 10% failure rate. It is *not* the chance that your system has a 10% failure rate.

The observed pass rate here is $5/5 = 100\%$, but it is still only an estimate. If you bootstrap those five results by resampling with replacement, every replicate is also 100%. The 95% confidence interval becomes $[100\%, 100\%]$, with zero width. That is not certainty. Resampling cannot produce a failure that your sample never contained.

**Hole 2: hand-picked sample bias.** When you choose the inputs yourself, your choice can be linked to whether they pass. People tend to try short, clear, typical messages, which are often the easy ones.

In the simulation output, the first five rows all pass. All five are `simple` messages, and `simple` messages failed 0 times in 35. Someone who only tries messages like these will see 5 out of 5 **every time**, while customers who change their minds get wrong orders 4 times in 6.

```mermaid
flowchart LR
    L["All requests: 10% fail"] --> R["Random draw"]
    L --> H["You choose easy messages"]
    R --> R2["Each check passes with chance 0.9"]
    H --> H2["Each check passes with chance near 1.0"]
    R2 --> R3["5 of 5 about 59% of runs"]
    H2 --> H3["5 of 5 almost every run"]
```

The number $0.9^5$ applies only when each check really has a 0.9 chance of passing. Random drawing gives you that. Hand-picking does not. The bias can also run the other way: someone who picks only tricky messages will see far more failures than customers do. In both cases, the hand-picked pass rate does not estimate the true pass rate.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **(a)** A teammate says, "If the system failed 10% of the time, five tries would surely have caught it." Explain the error in two or three sentences, giving the cause as well as the number.
>
> **(b)** A meeting-notes summarizer truly fails on 5% of inputs. Your teammate checks 10 summaries drawn independently at random. How often will all 10 pass?
>
> **(c)** The same teammate instead writes 10 sets of meeting notes himself, and all 10 summaries pass. Can you use your answer from (b)? Why or why not?
>
> **(d)** Another teammate runs one saved input 10 times and gets 10 passes. What has she learned about the summarizer's other inputs?

> [!check]- Answer & Why  
> **(a)** Each random check passes with chance 0.9 and the checks are independent, so all five pass with chance $0.9^5 \approx 0.59$. Five tries miss the problem more often than they catch it, because most individual inputs are fine.
>
> **(b)** $0.95^{10} \approx 0.599$. Doubling the number of checks does not help much when failures are rarer: about 6 runs in 10 still show nothing.
>
> **(c)** No. The formula assumes each input is drawn at random from what the system really receives. Notes he writes himself may be shorter, cleaner, or about familiar topics, so their chance of passing is unknown and may be far above 0.95.
>
> **(d)** Very little. Repeating one input with sampling randomness shows how *that input* behaves. Ten passes on it say nothing about whether a different input fails. Independent repeats of one case are not independent draws from the stream of requests.

### Retention Anchors

**Core primitives**

- **Independent events:** one result does not change the chance of the other.
- **Multiplication rule:** for independent events, the chance that all happen is the product of their chances.
- **Chance of seeing no failures:** $(1-f)^n$.
- **Hand-picked sample bias:** choosing inputs yourself can tie the sample to the outcome.

**Causal edges**

- More independent random checks → smaller chance of a clean run when failures exist.
- Lower failure rate → more checks needed before a failure is likely to appear.
- Easy inputs chosen by hand → inflated pass rate → false confidence.

**Boundary conditions**

- $(1-f)^n$ needs random, independent draws from the inputs the system really receives.
- One observed failure proves that failures happen. Zero observed failures does not prove that they never do.
- A clean run of five can expose nothing and still be the expected result for a system that fails 10% of the time.
