## Geometric: Waiting for the First Success

### Advance Organizer

**Where you are.** A *distribution* is the list of values a random variable can take, with the probability of each. This chapter treats each named distribution as a story with assumptions. The **binomial** story fixes the number of tries and counts successes. Today's **geometric** story reverses that: keep trying until the first success and count how long it took.

**What you bring.**

- **At least one (ch05.it02):** for independent tries with the same success chance $p$, $P(\text{at least one success in } k \text{ tries}) = 1-(1-p)^k$.
- **Expectation (ch06.it03):** $E[X]$ is the probability-weighted average, which is also what the average of many repetitions settles near.
- **Algebra:** you can rearrange an equation to find one unknown.

**The problem.** A script calls an unreliable server. It retries until one call works. How many calls should you expect, and how likely is a very long wait?

**The story's assumptions:**

1. Each try ends in success or failure.
2. Every try has the same success probability $p$, with $p>0$.
3. Tries are **independent**: earlier results do not change the chance on a later try.
4. You keep going until the first success.

> [!question] Entry Prediction  
> Each call succeeds with probability $0.2$, and the assumptions above hold. Write down an answer and a reason for each.
>
> 1. The script has failed 5 times in a row. Is the chance that call 6 succeeds **higher than**, **equal to**, or **lower than** $0.2$?
> 2. The average wait turns out to be 5 calls. What share of runs needs **more than** 5 calls: almost none, about a third, or about half?

> [!check]- Answer & Why
>
> 1. **Equal to $0.2$.** Assumptions 2 and 3 say call 6 has the same chance no matter what happened before. A failure streak does not build up any "credit".
> 2. **About a third** ($0.8^5 \approx 0.328$). An average of 5 is not a deadline. Some runs finish on call 1, and others take 15 or more.
>
> If you chose differently, keep your reason in mind. The tables below test it directly.

---

### Concrete-to-Abstract Model

#### Step 1: Simulate the retries

Run this script. `random.random()` draws a pseudo-random number from 0 up to 1, so it falls below `0.2` about 20% of the time.

```python
import random

def tries_until_success(p):
    tries = 0
    while True:
        tries = tries + 1
        if random.random() < p:      # this try succeeds
            return tries             # stop at the FIRST success

random.seed(7)
p = 0.2
runs = 100000

results = []
for i in range(runs):
    results.append(tries_until_success(p))

for k in range(1, 6):
    print("first success on try", k, ":", results.count(k) / runs)

over_5 = 0
for x in results:
    if x > 5:
        over_5 = over_5 + 1

print("needed more than 5 tries:", over_5 / runs)
print("of those, succeeded on try 6:", results.count(6) / over_5)
print("average tries:", sum(results) / runs)
```

Your output should be close to these values:

| Quantity | Expect about |
| --- | --- |
| First success on tries 1, 2, 3, 4, 5 | 0.20, 0.16, 0.128, 0.102, 0.082 |
| Needed more than 5 tries | 0.328 |
| Of those, succeeded on try 6 | 0.20 |
| Average tries | 5.0 |

#### Step 2: Count it by hand

Picture 3,125 runs that behave *exactly* in proportion. Real runs wobble around these counts. At each try, 20% of the runs **still waiting** succeed and leave.

| Try $k$ | Waiting before try $k$ | Succeed on try $k$ | Share of **all 3,125** | Share of **those still waiting** |
| --- | --- | --- | --- | --- |
| 1 | 3,125 | 625 | 0.2 | 0.2 |
| 2 | 2,500 | 500 | 0.16 | 0.2 |
| 3 | 2,000 | 400 | 0.128 | 0.2 |
| 4 | 1,600 | 320 | 0.1024 | 0.2 |
| 5 | 1,280 | 256 | 0.08192 | 0.2 |

After try 5, there are 1,024 runs still waiting.

The last two columns answer different questions because they use different reference wholes. The share of all runs **falls**, since fewer runs survive to reach later tries. The share among survivors **stays at 0.2**.

#### Step 3: See the structure

```mermaid
flowchart LR
    T1["Try 1"] -->|"success 0.2"| S1["X = 1<br/>0.2"]
    T1 -->|"fail 0.8"| T2["Try 2"]
    T2 -->|"success 0.2"| S2["X = 2<br/>0.8 × 0.2"]
    T2 -->|"fail 0.8"| T3["Try 3"]
    T3 -->|"success 0.2"| S3["X = 3<br/>0.8 × 0.8 × 0.2"]
    T3 -->|"fail 0.8"| R["X > 3<br/>0.8 × 0.8 × 0.8"]
```

Let $X$ be the **number of tries up to and including the first success**. Its possible values are $1, 2, 3, \dots$ with no fixed upper limit.

#### Step 4: Name the pattern

**Geometric PMF** (probability mass function: the probability of each exact value). To get $X=k$, you need $k-1$ failures and then one success:

$$
P(X=k)=(1-p)^{k-1}\,p
$$

There is only one possible order (F, F, …, F, S), so there is no "n choose k" factor. When $k=1$, there are no failures, and $(1-p)^0=1$.

**Tail** (the chance the wait is longer than $k$). $X>k$ means exactly that the first $k$ tries all failed:

$$
P(X>k)=(1-p)^k
$$

Its complement is your "at least one" rule: $P(X\le k)=1-(1-p)^k$. As $k$ grows, $(1-p)^k$ shrinks toward 0, so a run that never finishes gets no share of the probability in the limit.

#### Step 5: Memorylessness

Suppose $m$ tries have already failed. What is the chance of needing **more than $n$ further** tries?

Use $P(A\mid B)=P(A \text{ and } B)/P(B)$. Anyone waiting more than $m+n$ tries has also waited more than $m$, so "A and B" is simply $X>m+n$.

$$
P(X>m+n \mid X>m)=\frac{(1-p)^{m+n}}{(1-p)^{m}}=(1-p)^n=P(X>n)
$$

This property is called **memorylessness**: given your past failures, the remaining wait has the same distribution as a brand-new wait.

#### Step 6: The first-step equation for the mean

Go back to the 3,125 runs and count **all tries made**.

- Every run makes a first try, giving 3,125 tries.
- 2,500 runs fail it. By memorylessness, each is back at the start and needs $E[X]$ **more** tries on average.

$$
\text{total tries}=3125+2500\,E[X]
$$

Divide by 3,125 runs to get the average:

$$
E[X]=1+0.8\,E[X]
$$

```mermaid
flowchart TD
    A["Start: E of X tries expected"] --> B["Make one try: costs 1"]
    B -->|"success, chance p"| C["Stop: 0 more tries"]
    B -->|"fail, chance 1 − p"| D["Same position as the start:<br/>E of X more tries expected"]
    D -.->|"same unknown"| A
```

In general:

$$
E[X]=1+(1-p)\,E[X]\quad\Rightarrow\quad p\,E[X]=1\quad\Rightarrow\quad E[X]=\frac1p
$$

Solving this way requires $E[X]$ to be a finite number. That is true whenever $p>0$; this unit uses the fact without proving it.

**Invariant (what stays the same):** while you are still waiting, the next try succeeds with chance $p$, and the expected number of further tries is $1/p$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the server, $p=0.2$

**Check the model first.** Each call succeeds or fails. We are *assuming* a constant $p$, independent calls, and unlimited retries.

| Question | Calculation | Why this step |
| --- | --- | --- |
| First success on call 4? | $0.8^3\times0.2=0.1024$ | Three failures, then one success |
| More than 4 calls? | $0.8^4=0.4096$ | Only requires four failures |
| Success within 4 calls? | $1-0.4096=0.5904$ | Complement of the line above |
| Already failed 4; more than 3 further calls? | $0.8^3=0.512$ | Memorylessness: restart the count |
| Mean number of calls? | $E=1+0.8E$, so $E=5$ | One call, plus a restart 80% of the time |
| Mean number of **failures**? | $5-1=4$ | Exactly one of the calls is the success |

**Two counting conventions.** $X$ counts *tries* and starts at 1. Let $Y=X-1$ count *failures before success*; it starts at 0, with $P(Y=k)=(1-p)^k p$ and $E[Y]=1/p-1$. Books and software differ, so check which one is meant.

**Planning a retry limit.** How many calls give at least a 95% chance of success? You need $0.8^k\le0.05$. Repeated multiplication gives $0.8^{13}\approx0.055$ (not enough) and $0.8^{14}\approx0.044$ (enough). The answer is **14 calls**, far more than the mean of 5.

#### Faded example: your turn

> [!question] A sensor connects on each attempt with probability $0.25$, independently, until it succeeds  
> Fill in the blanks.
>
> 1. $P(X=3)=(\_\_\_)^{2}\times\_\_\_=\_\_\_$
> 2. $P(X>3)=\_\_\_$
> 3. $P(X>6\mid X>4)=P(X>\_\_\_)=\_\_\_$
> 4. $E[X]=\_\_\_+\_\_\_\times E[X]$, so $E[X]=\_\_\_$
> 5. Expected failed attempts $=\_\_\_$

> [!check]- Answer & Why
>
> 1. $(0.75)^2\times0.25=0.140625$. Two failures must come before the success.
> 2. $0.75^3=0.421875$. All of the first three attempts fail.
> 3. $P(X>2)=0.75^2=0.5625$. Four failures are already known, so only the **2** further attempts matter.
> 4. $E[X]=1+0.75\,E[X]$, so $0.25\,E[X]=1$ and $E[X]=4$. The "1" is the try you always make.
> 5. $4-1=3$. Remove the one successful attempt.

#### Misconception 1: "After many failures, success is due"

**Why it is wrong under this model:** try 6 uses a fresh draw. Nothing in it reads the earlier results. In the table, the survivors' success share was 0.2 on every row.

**"But the long-run frequency must settle at 0.2!"** It does, by **dilution**, with no need for compensation. Start with 10 straight failures and then continue at the normal rate:

| Later tries | Expected successes | Overall success share |
| --- | --- | --- |
| 990 | 198 | $198/1{,}000=0.198$ |
| 9,990 | 1,998 | $1{,}998/10{,}000=0.1998$ |

The early streak is never repaid. It just becomes a tiny part of a large total.

**A related reference-whole error:** $P(X=6)=0.8^5\times0.2\approx0.066$ is measured **before anything happens**. $P(X=6\mid X>5)=0.2$ is measured **among runs that already failed 5 times**.

#### Misconception 2: "The mean is 5, so 5 tries guarantees success"

$P(X>5)=0.8^5\approx0.328$, so about one run in three is still waiting. Rolling a die until the first six is similar: the mean is 6 rolls, yet $(5/6)^6\approx0.335$ of runs need more.

The mean is a **balance point**, not a limit. More than half of server runs finish within 4 calls ($0.5904$), while a few very long waits pull the average up to 5.

#### Where the model breaks: a persistent outage

Suppose 5% of retry sessions happen during an outage that lasts the whole session, so $p=0$. In the other 95%, $p=0.2$ and calls are independent.

You see 5 failures. Weight each explanation by how common it is (its **base rate**):

| Server state | Prior | Chance of 5 failures | Product |
| --- | --- | --- | --- |
| Up | 0.95 | 0.32768 | 0.3113 |
| Down | 0.05 | 1 | 0.0500 |
| Total | 1.00 |  | 0.3613 |

$$
P(\text{down}\mid 5 \text{ failures})=\frac{0.0500}{0.3613}\approx0.138
$$

$$
P(\text{next call succeeds}\mid 5 \text{ failures})\approx(1-0.138)\times0.2\approx0.172
$$

Before any calls, the success chance was $0.95\times0.2=0.19$. After 5 failures it is **lower**, and after 20 failures it is about $0.036$. The failures are evidence that something is wrong.

- **Independence:** calls are independent *once you know the server state*. When the state is unknown, this shared cause makes the calls dependent.
- **Conditional inversion:** $P(5 \text{ failures}\mid\text{down})=1$, but $P(\text{down}\mid 5 \text{ failures})\approx0.138$.
- **Base-rate neglect:** treating "up" and "down" as equally common would give about $0.75$ instead of $0.138$.

---

### Exit Check (Production & Transfer)

Work without looking back. A calculator is fine.

> [!question] 1. Explain the cause  
> A friend says: "My chance is 0.2 and the average wait is 5. I've failed 4 times, so try 5 has to work." Assume the geometric model holds. Identify **two** errors and explain each.

> [!check]- Answer & Why  
> **Error 1: treating the average as a guarantee.** The mean averages short and long waits. $P(X>5)=0.8^5\approx0.328$, so many runs go past it.
>
> **Error 2: thinking past failures raise the next chance.** Independence and constant $p$ mean try 5 still succeeds with probability $0.2$. After 4 failures, the expected number of *further* tries is still 5.

> [!question] 2. New setting: treasure chests  
> Each chest in a game contains a rare item with probability $0.1$, independently. You open chests until you get one.
>
> a. Find the chance the first item is in chest 3.  
> b. Find the chance you need more than 10 chests.  
> c. You have opened 20 empty chests. Find the chance you need more than 5 further chests.  
> d. Write and solve the first-step equation. State the expected number of chests **and** of empty chests.  
> e. Each chest costs 30 coins. Find the expected total cost.

> [!check]- Answer & Why  
> a. $0.9^2\times0.1=0.081$: two empty chests, then the item.
>
> b. $0.9^{10}\approx0.349$: the first 10 are all empty.
>
> c. $0.9^5\approx0.590$: memorylessness makes the 20 earlier chests irrelevant to the remaining wait.
>
> d. $E=1+0.9E$, so $E=10$ chests. Empty chests: $10-1=9$.
>
> e. Cost is $30X$, so $E[30X]=30\,E[X]=300$ coins. This is an average, not a spending limit.

> [!question] 3. Transfer: is it still geometric?  
> In 10% of login sessions, the network is down for the whole session. Otherwise each attempt succeeds with probability $0.5$, independently. A user has failed 3 times.
>
> a. Find the probability the network is down.  
> b. Find the probability the next attempt succeeds.  
> c. Which geometric assumption fails for a randomly chosen session?

> [!check]- Answer & Why  
> a. Down: $0.1\times1=0.1$. Up: $0.9\times0.5^3=0.1125$. So $P(\text{down}\mid 3 \text{ failures})=0.1/0.2125\approx0.471$. Both the evidence and the base rate matter.
>
> b. $(1-0.471)\times0.5\approx0.265$, down from $0.9\times0.5=0.45$ on the first attempt. Weight the success chance by the updated chance of each state.
>
> c. Across randomly chosen sessions, **independence** fails: each failure changes what you believe about the shared network state, and therefore the next success chance. Sessions also do not share one $p$. Within a session known to be up, the geometric model applies. In a session known to be down, no success ever arrives.

**Ready to move on** if you can solve 2(a–d) unaided and say why the answer to 3(b) changes while the answer to 2(c) does not depend on the past.

---

### Retention Anchors

**Core primitives** ($X$ counts tries, including the success)

| Idea | Formula | Meaning |
| --- | --- | --- |
| Exact wait | $P(X=k)=(1-p)^{k-1}p$ | $k-1$ failures, then success |
| Long wait | $P(X>k)=(1-p)^k$ | First $k$ tries all fail |
| Memorylessness | $P(X>m+n\mid X>m)=P(X>n)$ | Past failures do not shorten the remaining wait |
| Mean wait | $E=1+(1-p)E$, so $E=1/p$ | One try, then perhaps start again |
| Failures only | $Y=X-1$, $E[Y]=1/p-1$ | Drop the successful try |

**Causal edges**

- Constant $p$ and independence → multiply along the single failure path → PMF and tail.
- Fresh, identical future → memorylessness → first-step equation.
- Hidden shared cause → failures carry information → dependence.

**Boundary conditions.** Check these before using the formulas:

- **$p$ changes between tries** (learning, fatigue, backing off until a server recovers): these formulas do not apply as written.
- **Persistent outage or other hidden state:** update the state using base rates.
- **A retry cap** (give up after 3): the number of tries made cannot exceed 3, so it is not geometric.
- **$p=0$:** success never arrives, and $1/p$ is undefined.
