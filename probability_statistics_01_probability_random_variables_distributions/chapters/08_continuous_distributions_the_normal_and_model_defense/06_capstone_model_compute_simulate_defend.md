## Capstone: Model, Compute, Simulate, Defend

### Advance Organizer

**Where you are.** This is the last unit. You already have the tools: counting, conditional probability, Bayes' rule, distributions, expectation, variance and simulation. Here you use them together on one problem and then defend the answer.

**Refreshers**

- **Monty Hall:** what you learn from evidence depends on the process that produced it.
- **Sequential updating:** an old posterior can become the new prior, but multiplying evidence requires conditional independence.
- **Choosing a model:** pick a distribution whose assumptions match how the data arise.
- **Central Limit Theorem:** averages of many independent values with finite variance are roughly bell-shaped.

**The problem solved.** Someone asks, "How often will this go wrong?" A bare number is not a sufficient answer. You need to say what the number assumes, show that the arithmetic is right, and report what happens if an assumption is false.

**The case.** You support an online payment service. All numbers are invented for practice.

| Term | Plain meaning |
| --- | --- |
| Incident | A real fault that needs a person |
| Alert | A warning raised by the monitoring software |
| Retry | Trying a failed request again |
| Arrivals | Alerts landing in the on-call person's queue |
| Latency | How long a request takes, in milliseconds (ms) |

> [!question] Entry Prediction  
> Each attempt at a payment fails 10% of the time. The system tries at most 3 times. A teammate computes $0.1^3 = 0.001$, runs a million simulated payments, and also gets about 0.001.
>
> 1. Has the teammate shown that the real service loses 1 payment in 1,000?
> 2. Suppose failures tend to come in bad spells, while the overall per-attempt rate stays 10%. Will the loss rate stay about the same, double, or grow more than tenfold?

> [!check]- Answer & Why
>
> 1. **No.** The hand calculation and the simulation both assumed that attempts are independent. Their agreement never tested that assumption.
> 2. **It can grow more than tenfold.** In the bad-spell model below it is about 17 times larger. If the first attempt failed, you are probably in a bad spell, so the next attempt is more likely to fail too.

---

### Concrete-to-Abstract Model

#### Start concrete: 1,000 payments, two possible worlds

In both worlds, 100 of 1,000 first attempts fail.

- **World A (independent).** A failure says nothing about the next attempt. Of the 100 first failures, 10 fail again, and of those, 1 fails a third time.
- **World B (bad spells).** 10% of payments arrive during a bad spell, where each attempt fails with probability 0.55. The other 90% fail with probability 0.05. The overall rate is $0.1(0.55) + 0.9(0.05) = 0.10$, as before. But about 17 of 1,000 payments fail all three times.

A log that records only the single-attempt failure rate cannot tell these worlds apart.

#### Three new tools

**1. A written model with listed assumptions.** Before calculating, write down four things:

- the **question**, as one probability or average;
- the **inputs**, which are measured numbers;
- the **assumptions**, which are claims about the world that could be false;
- the **calculation** that follows from them.

**2. Simulation as an independent check of hand arithmetic.** Write code that acts out the story one step at a time, without typing your formula into it. It is then a second route to the same answer. Here "independent check" means *a separate route*. It does not mean probabilistic independence.

**3. Stress-testing an assumption.** Change one assumption to a believable alternative, keep the measured inputs the same, and recompute. Report how far the answer moves.

```mermaid
flowchart TD
    W["Real system"] -->|"measure"| I["Inputs"]
    A["Assumptions"] --> M["Written model"]
    I --> M
    M --> H["Hand arithmetic"]
    M -->|"act out the story in code"| S["Simulation"]
    H --> K{"Agree within noise?"}
    S --> K
    K -->|"yes"| Y["Arithmetic and code are consistent"]
    K -->|"no"| N["Look for a slip, a bug or a rough approximation"]
    A -->|"change one"| T["Stressed model"]
    I --> T
    T --> R["Report how the answer moves"]
    W -->|"collect new observations"| V["Test which assumptions hold"]
    R -->|"shows what to observe"| V
```

**The invariant (what always holds):** an answer comes from inputs *plus* assumptions. A simulation built on those assumptions can check the calculation. Only observations of the real system can check the assumptions.

#### How close is "close enough"?

A simulated proportion wobbles from run to run. Its standard deviation is $\sqrt{p(1-p)/n}$, the $\sigma/\sqrt{n}$ rule applied to success/failure trials. Here $p$ is your hand answer and $n$ is the number of trials. A gap within about 3 or 4 of these is ordinary noise. A larger gap needs an explanation.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: Is this alert real?

**Model card**

| Part | Content |
| --- | --- |
| Question | $P(\text{incident} \mid \text{alert})$ for one checked time window |
| Inputs | $P(I)=0.02$, $P(A \mid I)=0.95$, $P(A \mid \text{not } I)=0.05$ |
| Assumption 1 | These rates still describe the current period |
| Assumption 2 | Past windows were correctly labelled incident or not |

**Step 1: count out of 10,000 windows.** Counts keep the base rate visible.

|  | Alert | No alert | Total |
| --- | --- | --- | --- |
| Incident | 190 | 10 | 200 |
| No incident | 490 | 9,310 | 9,800 |
| Total | 680 | 9,320 | 10,000 |

**Step 2: restrict to the alert column**, because an alert is what you observed.

$$
P(I \mid A) = \frac{190}{680} = \frac{19}{68} \approx 0.279
$$

**Why this is not 0.95.** The value 0.95 is $P(A \mid I)$, the share of *incidents* that alert. You want the share of *alerts* that are incidents. Swapping them is the inversion error. Ignoring the 9,800 quiet windows, which produce 490 false alerts, is base-rate neglect.

**Step 3: mean and variance.** Take 20 alerts and assume each is independently real with probability $19/68$. The number of real ones, $X$, is then binomial.

- $E[X] = 20 \times 19/68 \approx 5.59$
- $\text{Var}(X) = 20 \times (19/68) \times (49/68) \approx 4.03$, so the standard deviation is about 2.01.

**Step 4: simulate the story.**

```python
import random

random.seed(2)
alerts = 0
real = 0
for _ in range(1_000_000):
    incident = random.random() < 0.02
    if incident:
        alert = random.random() < 0.95
    else:
        alert = random.random() < 0.05
    if alert:
        alerts += 1
        if incident:
            real += 1
print(real / alerts)
```

About 68,000 trials end in an alert, so expect a result between roughly 0.272 and 0.286. The code never uses Bayes' rule. It generates windows and counts.

**Step 5: stress Assumption 1.** In a quiet month, suppose $P(I)=0.005$. Out of 10,000 windows there are 47.5 true alerts on average and 497.5 false ones. The posterior is $47.5/545 \approx 0.087$. The same monitor and the same alert now mean much less.

#### Faded step: a second warning

A separate health check also fails. It has $P(F \mid I)=0.90$ and $P(F \mid \text{not } I)=0.10$. Return to the 0.02 base rate. The odds after the first alert are $19:49$.

> [!question] Complete the two calculations
>
> 1. Assume the alert and the health check are independent once you know whether there is an incident. Find $P(I \mid A, F)$.
> 2. Now a network glitch can trigger both. Among windows with **no incident but an alert**, the health check fails 50% of the time. Keep $P(F \mid I, A)=0.90$. Find $P(I \mid A, F)$ again.

> [!check]- Answer & Why
>
> 1. The likelihood ratio is $0.90/0.10 = 9$. The odds become $19 \times 9 : 49 = 171:49$, so the probability is $171/220 \approx 0.777$.
> 2. The ratio is now $0.90/0.50 = 1.8$. The odds become $34.2:49$, so the probability is $34.2/83.2 \approx 0.411$.
>
> **Why it falls:** once a false alert has occurred, a glitch is a likely explanation, and it also explains the failed check. The second warning partly repeats the first. The health check's overall false-failure rate can still be 0.10 if it fails less often in windows without an alert.

#### Worked Example 2: Do retries save the payment?

**Model card**

| Part | Content |
| --- | --- |
| Questions | $P(\text{all 3 attempts fail})$; mean and variance of attempts $N$ |
| Input | Each attempt fails with overall probability 0.10 |
| Assumption 1 | Attempts are independent |
| Assumption 2 | Stop at the first success, or after 3 attempts |

**Hand arithmetic.** You reach attempt 2 only if attempt 1 fails. You reach attempt 3 only if the first two fail.

| $n$ | How it happens | $P(N=n)$ |
| --- | --- | --- |
| 1 | succeed | 0.90 |
| 2 | fail, succeed | $0.1 \times 0.9 = 0.09$ |
| 3 | fail, fail, then either result | $0.1 \times 0.1 = 0.01$ |

- All three fail: $0.1^3 = 0.001$
- $E[N] = 1(0.90) + 2(0.09) + 3(0.01) = 1.11$
- $\text{Var}(N) = 0.90(1-1.11)^2 + 0.09(2-1.11)^2 + 0.01(3-1.11)^2 = 0.1179$

**Stress Assumption 1 with World B.** Attempts share one state (good or bad). Within a state they are independent, so calculate each state and weight by its share.

- All three fail: $0.1(0.55^3) + 0.9(0.05^3) = 0.01675$
- First two fail: $0.1(0.55^2) + 0.9(0.05^2) = 0.0325$
- So $P(N=1)=0.90$, $P(N=2)=0.10-0.0325=0.0675$, and $P(N=3)=0.0325$
- $E[N] = 1.1325$
- $\text{Var}(N) = 0.90(1-1.1325)^2 + 0.0675(2-1.1325)^2 + 0.0325(3-1.1325)^2 \approx 0.180$

**Simulate both worlds.** Notice where the state is drawn: **once per payment**, outside the attempt loop.

```python
import random

def one_payment(fail_prob):
    for attempt in range(1, 4):
        if random.random() >= fail_prob:    # success
            return attempt, False
    return 3, True                          # lost

def run(trials, bad_spells):
    values = []
    lost = 0
    for _ in range(trials):
        p = 0.10
        if bad_spells:
            if random.random() < 0.10:      # one state per payment
                p = 0.55
            else:
                p = 0.05
        attempts, failed = one_payment(p)
        values.append(attempts)
        if failed:
            lost += 1
    mean = sum(values) / trials
    total = 0
    for v in values:
        total += (v - mean) ** 2
    print(lost / trials, mean, total / trials)

random.seed(1)
run(1_000_000, False)
run(1_000_000, True)
```

**What to expect**

| Quantity | World A | World B | Change |
| --- | --- | --- | --- |
| Lost payment | 0.001 (sim. about 0.0009 to 0.0011) | 0.01675 (sim. about 0.0162 to 0.0173) | **16.75 times** |
| Mean attempts | 1.11 | 1.1325 | about 2% higher |
| Variance | 0.118 | 0.180 | about 53% higher |

**The defense, in three sentences:**

> If attempts are independent, we lose 1 payment in 1,000. If failures cluster as in World B, we lose about 17 in 1,000. To decide, I would check in the logs how often attempt 2 fails *given that attempt 1 failed*.

That check works because independence predicts 0.10, while World B predicts $0.0325/0.10 = 0.325$.

#### Misconception Repair

**Misconception 1: "The simulation matches, so the model is right."**

The World A code gives 0.001 even if the real service behaves like World B. The code never looks at the real service. It can expose a slip such as computing $3 \times 0.1$, but it cannot expose a false assumption that you typed into both routes.

**Misconception 2: "The number is precise, so I can trust it."**

You could run 100 million trials and pin World A's loss rate down to about 0.00100. More trials reduce the wobble around *that model's* answer. They do nothing to close the gap to 0.01675. Writing $19/68$ as 0.2794118 has the same problem: the extra digits say nothing about whether the base rate is still 0.02.

#### Faded Example: Will the queue overflow?

**Model card.** Alerts from many services arrive at an average of 4 per hour. The on-call person can handle 7 per hour. Assume a Poisson model: arrivals occur independently at a steady rate. Find $P(X \ge 8)$.

**Given steps.** $P(X=0)=e^{-4}=0.01832$. Each next term is the previous one times $4/k$, which follows from the Poisson formula.

| $k$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $P(X=k)$ | 0.01832 | 0.07326 | 0.14653 | 0.19537 |

The simulation builds each hour from random gaps between arrivals, so it is a separate route from the formula.

```python
import random

def one_hour(rate):
    t = random.expovariate(rate)     # time of first arrival, in hours
    count = 0
    while t <= 1.0:
        count += 1
        t += random.expovariate(rate)
    return count

random.seed(3)
trials = 200_000
over = 0
for _ in range(trials):
    rate = 4                         # YOU change this for step 3
    if one_hour(rate) >= 8:
        over += 1
print(over / trials)
```

> [!question] Finish it
>
> 1. Compute the terms for $k=4$ to $7$, then $P(X \ge 8)$.
> 2. If this queue's alerts are each real with probability $19/68$, how many real ones do you expect per hour? Does this need independence?
> 3. **Stress steady arrivals.** Half of hours are quiet (rate 1) and half are stormy (rate 7). Use $P(X \ge 8) \approx 0.00001$ when quiet and $0.4013$ when stormy. Find the overall mean, the overflow probability and the variance, then edit the code.

> [!check]- Answer & Why
>
> 1. The terms are 0.19537, 0.15629, 0.10420 and 0.05954. The sum from 0 to 7 is about 0.94887, so $P(X \ge 8) \approx 0.0511$. The simulation should land near 0.049 to 0.053.
> 2. $4 \times 19/68 \approx 1.12$. Linearity of expectation does **not** need independence. It does assume that this precision applies to the mixed queue.
> 3. The mean is $0.5(1)+0.5(7)=4$, unchanged. Overflow is $0.5(0.00001)+0.5(0.4013) \approx 0.201$, about four times larger.
>
>    For variance, measure each state from the overall mean 4. If a state has mean $m$, write $X-4=(X-m)+(m-4)$ and square it. The middle term averages to zero, leaving the state's variance plus $(m-4)^2$. Quiet gives $1+9=10$ and stormy gives $7+9=16$. The average is **13**, compared with 4 under the Poisson model.
>
>    Code change, inside the loop:
>
>    
>
   ```python
   if random.random() < 0.5:
       rate = 1
   else:
       rate = 7
   ```
>
>    Expect about 0.197 to 0.204. **Why:** storms make arrivals in the same hour occur together. Hourly counts with a variance far above their mean are a warning against a single steady-rate Poisson model.

---

### Exit Check (Production & Transfer)

Close the examples above. Use a calculator and a **blank code file**.

> [!question] Part 1: Explain the cause  
> A colleague says, "Our million-run simulation matched the hand answer to three digits, so independence is confirmed." Explain why this is wrong, and name one observation that could actually test independence.

> [!check]- Answer & Why  
> The simulation was told to draw outcomes independently, so it reproduces the consequences of independence. A match checks that the code and arithmetic agree. It uses no new information about the real system.
>
> A useful test compares, in real logs, the failure rate of attempt 2 after a failed attempt 1 with the overall attempt failure rate. A large gap, beyond sampling noise, is evidence against independence. Similar rates support it for these data but do not prove that it will always hold.

> [!question] Part 2: Model, compute, simulate, defend  
> Single-request latency is modelled as exponential with mean 200 ms. For this distribution, the standard deviation also equals the mean. A dashboard raises a warning when the **average of 100 requests** exceeds 240 ms.
>
> 1. Write a model card with its assumptions.
> 2. By hand, find $P(\text{one request} > 600)$.
> 3. By hand, assuming independent requests, find the mean, variance and SD of the 100-request average. Approximate $P(\text{average} > 240)$.
> 4. A colleague suggests a normal curve with mean 200 and SD 200 for a single request. Judge that choice.
> 5. Now all 100 requests in a batch share one condition: half of batches have mean latency 100 ms and half have 300 ms. Within a batch, requests are independent. Recompute parts 2 and 3.
> 6. From a blank file, simulate the batch warning in both worlds. Report what changed and what data you would collect.

> [!check]- Answer & Why  
> **1. Model card.** The question is the chance of a slow request or a slow batch average. The input is a mean of 200 ms. The assumptions are exponential latency, the same distribution for every request, and independence between requests.
>
> **2.** $P(T>600)=e^{-600/200}=e^{-3}\approx 0.050$.
>
> **3.** The mean is 200. The variance is $200^2/100=400$, so the SD is 20 ms. Then $z=(240-200)/20=2$, and the normal approximation gives about **0.023**.
>
> **4.** A poor choice for one request. It gives $P(T<0)=P(Z<-1)\approx 0.16$, and latency cannot be negative. It also gives $P(T>600)=P(Z>2)\approx 0.023$, less than half the exponential value. Matching mean and SD does not match the shape.
>
> **5.** One request: $0.5e^{-6}+0.5e^{-2}\approx 0.069$.
>
> For the batch average:
>
> - Slow batches have mean 300 and SD $300/10=30$. Here $z=-2$, so the chance of a warning is about 0.977.
> - Fast batches have mean 100 and SD 10. Here $z=14$, so the chance is essentially 0.
> - Overall the chance is about **0.49**.
>
> The mean is still 200. The variance is the average within-batch variance, $0.5(900)+0.5(100)=500$, plus the squared distance of each batch mean from 200, which is $10{,}000$. That gives 10,500, an SD of about 102 ms instead of 20.
>
> **6.**
>
> 
>
```python
import random

def batch_average(mean_ms):
    total = 0
    for _ in range(100):
        total += random.expovariate(1 / mean_ms)
    return total / 100

def run(trials, shared):
    slow = 0
    for _ in range(trials):
        mean_ms = 200
        if shared:
            if random.random() < 0.5:    # once per batch
                mean_ms = 100
            else:
                mean_ms = 300
        if batch_average(mean_ms) > 240:
            slow += 1
    print(slow / trials)

random.seed(4)
run(100_000, False)    # about 0.028
run(100_000, True)     # about 0.49
```
>
> **Why the first result is about 0.028 and not 0.023:** the gap is larger than simulation noise. The 0.023 came from a normal *approximation*. With 100 skewed values, the average is still slightly skewed to the right. Here the simulation of the stated model is the better estimate.
>
> **Defense.** With independent requests, about 3% of batches raise a warning. With the shared condition, about 49% do. The single-request tail moves much less, from 5% to 7%, because a shared condition matters most when you average: it does not cancel out across the batch. I would record latency by batch and check whether requests in the same batch tend to be slow together.
>
> **You pass** if you listed your assumptions, got the hand values, drew the shared condition once per batch, and stated both the change and a way to test it.

---

### Retention Anchors

**Core primitives**

- **Written model:** question, inputs, assumptions, calculation.
- **Simulation check:** act out the story in code and compare within noise.
- **Stress test:** change one assumption, keep the measured inputs, report the movement.

**Causal edges**

- Rare condition → false alerts can outnumber true ones → $P(I \mid A)$ can be far below $P(A \mid I)$.
- Shared cause → failures or delays occur together → joint and tail probabilities can change greatly.
- Same assumptions in formula and code → agreement, whether or not those assumptions are true.
- More trials → less simulation wobble, with no repair to a wrong model.

**Boundary conditions**

- Multiply probabilities only when independence, or the stated conditional independence, is justified.
- Linearity of expectation works with or without independence. Adding variances does not work in general without it.
- A Poisson model needs a steady rate and independent arrivals.
- A normal approximation can be inaccurate with skew, strong dependence or far tails.
- A stress test covers only the alternatives you tried. An answer that survives it can still fail in another way.
- Using simulation as evidence *about the real world* breaks down when it is built on the very assumptions in question.

**The habit to keep:** say what you assumed, what you computed, how you checked it, and what would change your answer.
