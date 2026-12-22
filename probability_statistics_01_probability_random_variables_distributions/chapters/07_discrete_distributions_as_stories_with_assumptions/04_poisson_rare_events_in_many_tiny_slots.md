## Poisson: Rare Events in Many Tiny Slots

### Advance Organizer

**Where you are.** Chapter 7 treats each distribution as a story with assumptions. The binomial story counts successes in a fixed number of trials, $n$. This unit handles counts where no natural $n$ exists, such as calls to a help line in one minute. You can count the calls that happened, but not the "calls that could have happened."

**Three refreshers**

- **Powers and factorials:** $3^2 = 3\times3 = 9$, $3! = 3\times2\times1 = 6$, and $0! = 1$.
- **At least one:** with independent trials, $P(\text{at least one}) = 1 - P(\text{none})$.
- **Binomial mean and spread:** adding $n$ independent success/failure indicators, each with success chance $p$, gives mean $np$ and variance $np(1-p)$.

**Two words.** A **window** is the stretch you count over (one minute, one page). A **rate** is the *average* count per window.

Our running case is a help line that averages **3 calls per minute**.

> [!question] Entry Prediction  
> Chop one minute into more and more tiny time slots, keeping the average at 3 calls per minute. What happens to the chance of **no calls** in the whole minute?
>
> - (A) It shrinks toward 0, because there are more slots where a call could happen.
> - (B) It grows toward 1, because each slot almost never has a call.
> - (C) It settles at some number strictly between 0 and 1.
>
> Commit to one and give your reason.

> [!check]- Answer & Why  
> **(C).** It settles near **0.0498**.
>
> More slots give more chances for a call, but each chance is proportionally smaller. Argument (A) notices only the first change, and argument (B) notices only the second. The two changes balance.

### Concrete-to-Abstract Model

#### Grounded case: one minute, chopped finer

Cut the minute into 60 one-second slots. Assume:

1. Each slot holds either 0 calls or 1 call.
2. Every slot has the same chance $p$ of a call.
3. Slots are independent.

That is a binomial setting. To average 3 calls we need $np = 3$, so $p = 3/60 = 0.05$.

The weak point is assumption 1: two calls can arrive in the same second. Finer slots make that less of a problem.

| Slots $n$ | Slot length | $p = 3/n$ | Mean $np$ | Variance $np(1-p)$ |
| --- | --- | --- | --- | --- |
| 60 | 1 s | 0.05 | 3 | 2.85 |
| 600 | 0.1 s | 0.005 | 3 | 2.985 |
| 6,000 | 0.01 s | 0.0005 | 3 | 2.9985 |

Here is $P(X = k)$, where $X$ is the number of calls in the minute. The last column is the formula you are about to build.

| $k$ | $n=60$ | $n=600$ | $n=6{,}000$ | **Poisson** |
| --- | --- | --- | --- | --- |
| 0 | 0.04607 | 0.04941 | 0.04975 | **0.04979** |
| 1 | 0.14548 | 0.14899 | 0.14932 | **0.14936** |
| 2 | 0.22588 | 0.22423 | 0.22406 | **0.22404** |
| 3 | 0.22985 | 0.22460 | 0.22410 | **0.22404** |
| 4 | 0.17238 | 0.16845 | 0.16807 | **0.16803** |
| 5 | 0.10162 | 0.10090 | 0.10083 | **0.10082** |
| 6 | 0.04903 | 0.05028 | 0.05040 | **0.05041** |
| 7 | 0.01990 | 0.02144 | 0.02159 | **0.02160** |

Each row settles. In natural frequencies, out of 1,000 minutes you expect about 50 with no calls, 149 with one, and 224 with two.

#### Run it: simulate and compute

```python
import math, random

def binom(n, p, k):
    return math.comb(n, k) * p**k * (1 - p)**(n - k)

def poisson(lam, k):
    return math.exp(-lam) * lam**k / math.factorial(k)

lam = 3
print(" k   n=60     n=600    n=6000   Poisson")
for k in range(8):
    row = [binom(n, lam/n, k) for n in (60, 600, 6000)]
    print(f"{k:2d}  " + "  ".join(f"{x:.5f}" for x in row) + f"  {poisson(lam,k):.5f}")

for lam in (3, 1):
    probs = [poisson(lam, k) for k in range(60)]
    total = sum(probs)
    mean = sum(k*pr for k, pr in enumerate(probs))
    var = sum((k-mean)**2*pr for k, pr in enumerate(probs))
    print(f"lambda={lam}: total={total:.6f} mean={mean:.6f} variance={var:.6f}")

def one_minute():
    calls = 0
    for slot in range(600):
        if random.random() < 3/600:
            calls += 1
    return calls

random.seed(1)
trials = 20000
tally = {}
for t in range(trials):
    c = one_minute()
    tally[c] = tally.get(c, 0) + 1
print("simulated shares")
for k in range(8):
    print(k, f"{tally.get(k,0)/trials:.4f}")
```

The simulated shares for $k = 0,1,2,3$ are **0.0492, 0.1447, 0.2302, 0.2240**. They are close to the table but not identical, because 20,000 random minutes still carry chance variation.

#### A new number: $e$

A **settling value** is a number that a calculation gets closer and closer to as you push it further. Watch $(1 + 1/n)^n$:

| $n$ | 1 | 10 | 100 | 1,000 | 1,000,000 |
| --- | --- | --- | --- | --- | --- |
| $(1+1/n)^n$ | 2 | 2.59374 | 2.70481 | 2.71692 | 2.71828 |

That settling value is called $e \approx 2.71828$.

Our "no calls" chance has a similar shape. Every one of the $n$ slots must be empty, so it is $(1 - 3/n)^n$:

| $n$ | 60 | 600 | 6,000 | settles at |
| --- | --- | --- | --- | --- |
| $(1-3/n)^n$ | 0.04607 | 0.04941 | 0.04975 | 0.04979 |

That value is $1/e^3$, written $e^{-3}$. A negative exponent means "1 divided by the positive power." In general:

$$
\left(1-\frac{\lambda}{n}\right)^n \text{ settles toward } e^{-\lambda} = \frac{1}{e^{\lambda}}
$$

The symbol $\lambda$ ("lambda") stands for the average count in the window. For a decimal $\lambda$, use your calculator's $e^x$ key or `math.exp(-lam)`.

The tables *support* this pattern but do not prove it. The general proof uses calculus, and we take the result as given.

#### From slots to a formula

Start with the binomial PMF, using $p = \lambda/n$, and regroup it into four pieces:

$$
P(X=k) = \underbrace{\frac{n(n-1)\cdots(n-k+1)}{n^k}}_{A}\times\underbrace{\frac{\lambda^k}{k!}}_{B}\times\underbrace{\left(1-\frac{\lambda}{n}\right)^{n}}_{C}\times\underbrace{\frac{1}{(1-\lambda/n)^{k}}}_{D}
$$

Check it with $k=2$, $\lambda=3$, $n=6000$:

| Piece | Value here | As $n$ grows, with $k$ fixed |
| --- | --- | --- |
| $A$ | 0.999833 | settles to 1 |
| $B$ | 4.5 | does not change |
| $C$ | 0.049750 | settles to $e^{-\lambda}$ |
| $D$ | 1.001001 | settles to 1 |
| Product | 0.224060 | settles to $B \times e^{-\lambda}$ |

```mermaid
flowchart TD
  W["One window with average count λ"] --> S["Cut into n independent slots"]
  S --> B["Binomial with p = λ/n"]
  B --> L["Make n large, so p is small and np stays λ"]
  L --> E["All-slots-empty chance settles to e^(−λ)"]
  L --> R["Pieces A and D settle to 1"]
  E --> P["Poisson PMF"]
  R --> P
```

#### The invariant: the Poisson PMF

$$
\boxed{P(X=k) = e^{-\lambda}\,\frac{\lambda^k}{k!}}\qquad k = 0, 1, 2, 3, \ldots
$$

- $\lambda$ is the average count **for the window you are asking about**.
- $k$ has no upper limit, although large values become extremely unlikely.
- **Mean $= \lambda$ and variance $= \lambda$.** The slot model has mean $np=\lambda$ and variance $np(1-p) = \lambda(1-p)$. As $p$ shrinks, $(1-p)$ settles to 1. The standard deviation is therefore $\sqrt{\lambda}$.

The script confirms this numerically. For $\lambda=3$ it prints mean 3.000000 and variance 3.000000. For $\lambda=1$ both are 1.000000. It adds only the first 60 values of $k$, since the rest are negligible here.

**The story it assumes**

| Assumption | Help-line meaning |
| --- | --- |
| Events arrive one at a time | A fine enough slot almost never holds two calls |
| Separate stretches are independent | A call now does not change the chance of a call later |
| The rate is constant | Equal-length stretches have equal chances |

"Rare" describes **each tiny slot**, not the whole window. A window can average 30 events.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: probabilities by hand

**Problem.** With $\lambda = 3$ per minute, find $P(\text{at least 3 calls})$.

| Step | Calculation | Why |
| --- | --- | --- |
| 1 | $e^{-3} = 0.0498$ | The chance of an empty minute |
| 2 | $P(0) = 0.0498\times 3^0/0! = 0.0498$ | $3^0=1$ and $0!=1$ |
| 3 | $P(1) = 0.0498\times 3/1 = 0.1494$ | One call |
| 4 | $P(2) = 0.0498\times 9/2 = 0.2240$ | Two calls |
| 5 | $P(\le 2) = 0.4232$ | Different counts are mutually exclusive, so add |
| 6 | $P(\ge 3) = 1 - 0.4232 = 0.5768$ | The complement avoids an endless sum |

**Shortcut.** Each term is the previous one times $\lambda/k$. For example, $P(3) = P(2)\times 3/3 = 0.2240$.

#### Worked example 2: change the window

**Problem.** Find the chance of no calls in **20 seconds**.

1. A 20-second window is $20/60 = 1/3$ of a minute.
2. It holds one third as many slots, each with the same $p$. So $np$ is one third as large: $\lambda_{20} = 3\times\frac13 = 1$.
3. $P(0) = e^{-1} = 0.3679$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 110" width="100%" role="img" aria-label="Rate splits across windows" fill="none" stroke="currentColor">  
 <title>Splitting a one-minute rate into three windows (svg_diagram)</title>  
 <text x="300" y="18" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">One minute: λ = 3 (svg_diagram)</text>  
 <rect x="30" y="32" width="180" height="40" />  
 <rect x="210" y="32" width="180" height="40" />  
 <rect x="390" y="32" width="180" height="40" />  
 <text x="120" y="57" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">20 s: λ = 1</text>  
 <text x="300" y="57" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">20 s: λ = 1</text>  
 <text x="480" y="57" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">20 s: λ = 1</text>  
 <text x="300" y="96" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">An empty minute means all three blocks are empty</text>  
</svg>

#### Misconception 1: "λ stays the same when the window changes"

Test it. An empty minute means three independent empty 20-second blocks, so their probabilities must multiply to $P(\text{empty minute}) = 0.0498$.

| Choice for a 20 s block | $P(\text{empty block})$ | Three blocks multiplied | Matches 0.0498? |
| --- | --- | --- | --- |
| Wrong: keep $\lambda=3$ | 0.0498 | 0.00012 | No |
| Right: use $\lambda=1$ | 0.3679 | 0.0498 | Yes |

**Repair:** first write down the window, then compute $\lambda = \text{rate}\times\text{window length}$. Rescale $\lambda$, not the final probability.

#### Faded example: your turn

A book averages **0.4 typos per page**. Assume the Poisson story holds. A chapter has 5 pages. The window is now a stretch of paper instead of time.

> [!question] Fill the blanks
>
> 1. $\lambda$ for the chapter $= 0.4 \times$ ____ $=$ ____
> 2. $P(\text{exactly 1 typo}) = e^{-\square}\times$ ____ $/$ ____ $=$ ____
> 3. $P(\text{at least 1 typo}) = 1 -$ ____ $=$ ____

> [!check]- Answer & Why
>
> 1. $\lambda = 0.4\times5 = 2$. The question asks about 5 pages, so the average must be for 5 pages.
> 2. $P(1) = e^{-2}\times 2^1/1! = 0.2707$.
> 3. $P(\ge1) = 1 - e^{-2} = 1 - 0.1353 = 0.8647$. "No typos" is the single case to subtract.

#### Misconception 2: "Any count of events over time is Poisson"

Both counterexamples below average 3 calls per minute.

**Bursts.** Every caller rings twice in quick succession. The number of *callers* is Poisson with $\lambda=1.5$, and calls $= 2\times$ callers. An odd number of calls is now impossible.

**Varying rate.** Half of all minutes are quiet ($\lambda=1$) and half are busy ($\lambda=5$). You do not know which kind you have. By the law of total probability:

$$
P(0) = 0.5\,e^{-1} + 0.5\,e^{-5} = 0.1873
$$

| Model, mean 3 | $P(0)$ | $P(1)$ |
| --- | --- | --- |
| Poisson | 0.0498 | 0.1494 |
| Bursts in pairs | 0.2231 | 0 |
| Quiet/busy mix | 0.1873 | Not Poisson either |

- **Bursts break independence:** one call guarantees a partner.
- **Mixing creates dependence:** an empty first half suggests a quiet minute, which changes the chance for the second half.
- **Spread changes too:** with pairs, the variance is $2^2\times1.5 = 6$, not 3.

If you **know** a minute is busy, and the Poisson assumptions hold within it, use $\lambda=5$. If the rate follows a known schedule within a window, do not split the window's $\lambda$ in proportion to time. A slow first half and a busy second half need different values.

**Another boundary.** In 10 fair coin flips, the mean number of heads is 5, but $p=0.5$ is not small. The binomial variance is 2.5, not 5. A Poisson model would even allow 11 heads.

### Exit Check (Production & Transfer)

Work without looking back. Write your reasoning before opening each answer.

> [!question] 1. Explain the cause  
> A classmate says, "Poisson variance equals the mean just because someone defined it that way." Use slots to explain where the equality comes from. Why is it not exact with 60 slots and $\lambda=3$?

> [!check]- Answer & Why  
> Each slot is a success/failure indicator with mean $p$ and variance $p(1-p)$. The $n$ slots are independent, so both means and variances add:
>
> - Mean $= np = \lambda$
> - Variance $= np(1-p) = \lambda(1-p)$
>
> They differ only by the factor $(1-p)$. With 60 slots, $p=0.05$, so the variance is $3\times0.95=2.85$. As slots become finer, $p$ shrinks and the factor settles to 1. The equality follows from many independent, rarely successful slots.

> [!question] 2. Produce it in a new setting  
> A sky watcher sees meteors at an average of **12 per hour**. Assume the Poisson story holds. For a **10-minute** watch:
>
> 1. Find $\lambda$.
> 2. Find $P(0)$, $P(2)$, and $P(\text{at least 3})$.
> 3. State the mean, variance, and standard deviation. Then change the script's `(3, 1)` to your $\lambda$ alone, written `(value,)`, and check the mean and variance numerically.
> 4. Out of 1,000 such watches, about how many see nothing?
> 5. Name one event that would break the model.

> [!check]- Answer & Why
>
> 1. $\lambda = 12\times10/60 = 2$, because the window is one sixth of an hour.
> 2. $P(0)=e^{-2}=0.1353$ and $P(2)=e^{-2}\times4/2=0.2707$. Also $P(1)=0.2707$, so $P(\ge3)=1-(0.1353+0.2707+0.2707)=0.3233$.
> 3. Mean 2, variance 2, standard deviation $\sqrt2\approx1.41$. The script should print 2.000000 for both mean and variance.
> 4. About 135, from $1000\times0.1353$.
> 5. Possible answers: one rock breaks into several visible streaks (bursts), or meteor activity rises sharply during the night (the rate is not constant).

> [!question] 3. Transfer: which kind of hour was it?  
> A support inbox has **calm** hours (Poisson, $\lambda=0.5$) and **outage** hours (Poisson, $\lambda=4$). Outages make up **10%** of hours. In one hour you receive exactly **3 messages**.
>
> Find $P(\text{outage}\mid 3)$. Explain why it is not the same as $P(3\mid\text{outage})$.

> [!check]- Answer & Why  
> **Likelihoods**
>
> - $P(3\mid\text{calm}) = e^{-0.5}\times0.5^3/3! = 0.0126$
> - $P(3\mid\text{outage}) = e^{-4}\times4^3/3! = 0.1954$
>
> **Bayes' rule**
>
> $$
> P(\text{outage}\mid3)=\frac{0.10\times0.1954}{0.10\times0.1954+0.90\times0.0126}\approx0.632
> $$
>
> In 1,000 hours, about 19.5 are outage hours with 3 messages and 11.4 are calm hours with 3 messages. The share of outages is $19.5/30.9\approx0.63$.
>
> **Why the two differ.** $P(3\mid\text{outage})\approx0.195$ asks how often outage hours produce 3 messages. $P(\text{outage}\mid3)\approx0.63$ asks how many of the 3-message hours are outages.
>
> **Base-rate trap.** Three messages are about 15 times as likely during an outage. If you ignored that outages are uncommon and treated both kinds as equally likely beforehand, you would get about 0.94.

### Retention Anchors

**Core primitives**

- $P(X=k)=e^{-\lambda}\lambda^k/k!$
- $\lambda$ = average count in the stated window
- Mean = variance = $\lambda$, and standard deviation = $\sqrt\lambda$
- $e\approx2.71828$

**Causal edges**

- More slots with $np$ fixed → smaller $p$ → binomial probabilities settle to Poisson.
- All slots empty → $(1-\lambda/n)^n$ → $e^{-\lambda}$.
- $(1-p)$ settles to 1 → variance matches the mean.
- Longer window at a constant rate → proportionally larger $\lambda$.

**Boundary conditions**

- **Use it** when events arrive one at a time, separate stretches are independent, and the rate is constant.
- **It breaks** with bursts, an unknown mix of rates, or too few trials with a $p$ that is not small.
- **A varying rate** means you cannot rescale $\lambda$ by window length alone.
