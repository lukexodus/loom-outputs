## Exponential: Waiting in Continuous Time

### Advance Organizer

**Where you are.** You have counted *how many trials* until a first success and *how many arrivals* land in a window of time. Now you measure *how long* until the next arrival, where the time can be any positive number, such as 0.7 or 3.1416 minutes.

**Three refreshers**

- **Geometric:** with success chance $p$ on each independent trial, the chance that the first $n$ trials all fail is $(1-p)^n$, and the mean wait is $1/p$ trials.
- **Poisson:** many tiny independent time slots, each with a small chance of an arrival, give a Poisson count of arrivals.
- **Uniform and CDF:** the CDF $F(t)=P(T\le t)$ is the accumulated probability up to $t$, and an interval's probability is a difference of two CDF values.

**Calculator tools you need**

| Tool | Meaning | Example |
| --- | --- | --- |
| $e$ | the settling number, about 2.71828 | the $e^x$ button |
| Negative exponent | "one divided by" | $e^{-2}=1/e^2\approx 0.1353$ |
| Multiplying powers | add the exponents, because you are counting repeated factors | $e^2\times e^3=e^5$ |
| $\ln$ | the button that undoes $e^x$: it finds the exponent | $\ln(0.5)\approx -0.6931$ |

**Problem solved.** By the end you can find the chance that a wait exceeds a given time or lands between two times, and judge whether the model fits a real situation.

> [!question] Entry Prediction  
> Messages arrive at random moments, at a steady average of one every 2 minutes. Write down both answers before reading on.
>
> 1. What share of waits last longer than 2 minutes: less than half, half, or more than half?
> 2. You have waited 6 minutes with nothing. Is the chance of a message in the next minute now higher, lower, or the same as when you started?

> [!check]- Answer & Why
>
> 1. **Less than half**, about 37%. Many waits are short and a few are very long, so the average is not the halfway point.
> 2. **The same**, about 39% both times, *if* arrivals have a constant rate and do not influence each other. The 6 empty minutes do not change what the coming minute is made of. The sections below build both results.

### Concrete-to-Abstract Model

#### Concrete: chop time into slices

Let $T$ be the number of minutes until the next message. The **rate** is $\lambda = 0.5$ messages per minute.

Cut time into short slices. Treat each slice as one independent success-or-failure trial, where "success" means a message arrives. A slice of width $w$ gets success chance $p=\lambda w$, so a half-length slice gets half the chance.

"Still waiting after 2 minutes" means **every slice in those 2 minutes was empty**.

| Slice width $w$ (min) | Slices in 2 min, $n$ | Chance per slice, $p$ | $(1-p)^n$ |
| --- | --- | --- | --- |
| 1 | 2 | 0.5 | 0.2500 |
| 0.5 | 4 | 0.25 | 0.3164 |
| 0.1 | 20 | 0.05 | 0.3585 |
| 0.01 | 200 | 0.005 | 0.3670 |
| 0.001 | 2,000 | 0.0005 | 0.3678 |

The answers settle near $0.3679$, which is $e^{-1}$. This is the same settling you saw with many slots and small $p$.

#### Watch it happen

Run this script. It waits slice by slice, 20,000 times.

```python
import random

random.seed(7)
rate = 0.5          # messages per minute
width = 0.01        # minutes per slice
p = rate * width    # chance of a message in one slice

def one_wait():
    slices = 1
    while random.random() >= p:   # this slice was empty
        slices += 1
    return slices * width

trials = 20000
over_2 = 0
total = 0
for _ in range(trials):
    wait = one_wait()
    total += wait
    if wait > 2:
        over_2 += 1

print("share longer than 2 min:", over_2 / trials)
print("average wait:", total / trials)
```

Expect a share near 0.37 and an average near 2 minutes. Small differences come from random variation.

#### Representation: two routes to one formula

For any time $t$, cut it into $n$ slices. Each has $p=\lambda t/n$, so the chance that all are empty is $(1-\lambda t/n)^n$, which settles at $e^{-\lambda t}$.

The Poisson count gives the same result directly. A window of length $t$ holds on average $\lambda t$ arrivals, and waiting longer than $t$ means the count is zero:

$$
P(\text{count}=0)=\frac{e^{-\lambda t}(\lambda t)^0}{0!}=e^{-\lambda t}
$$

```mermaid
flowchart TD
  A["Constant rate and independent time slices"] --> B["Slice route: all n slices empty"]
  A --> C["Count route: zero Poisson arrivals by time t"]
  B -->|"make slices finer"| D["Still waiting: P(T > t) = e^(−λt)"]
  C --> D
  D --> E["Arrived by t: 1 − e^(−λt)"]
  D --> F["Past empty time leaves the remaining wait unchanged"]
```

#### Abstract: the exponential waiting time

A waiting time with this pattern is called **exponential** with rate $\lambda$. The chance of still waiting is called the **survival probability**:

$$
P(T>t)=e^{-\lambda t}\qquad (t\ge 0)
$$

From it you get two more results:

- **CDF:** $P(T\le t)=1-e^{-\lambda t}$
- **Interval:** $P(a<T\le b)=e^{-\lambda a}-e^{-\lambda b}$

Any single exact time has probability zero, so $<$ and $\le$ give the same answers.

#### Gaps between arrivals

After a message arrives, the next slices are fresh trials with the same $p$. So **every gap between Poisson arrivals** follows this same exponential pattern.

The mean gap follows from the geometric mean. It takes $1/p$ slices on average, each $w$ minutes long:

$$
\frac{1}{p}\times w=\frac{w}{\lambda w}=\frac{1}{\lambda}
$$

The slice width cancels. At 0.5 messages per minute, the mean gap is $1/0.5=2$ minutes.

#### The invariant: each minute keeps the same fraction

Picture 1,000 separate waits. The counts below are the expected numbers, rounded.

| Minutes passed | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Still waiting | 1,000 | 607 | 368 | 223 | 135 |

Each minute keeps about 60.7% of **those who were still waiting**.

Now restrict attention to the 368 still waiting at minute 2. About 135 of them are still waiting 2 minutes later: $135/368\approx 0.37$. A brand-new wait lasts over 2 minutes with that same chance, $368/1000$.

In symbols, anyone waiting past $s+t$ has also waited past $s$, so:

$$
P(T>s+t\mid T>s)=\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=\frac{e^{-\lambda s}\,e^{-\lambda t}}{e^{-\lambda s}}=e^{-\lambda t}
$$

This is **continuous memorylessness**: given that you are still waiting, the extra wait behaves like a new wait.

Keep the conditional direction straight:

| Statement | In words | Value |
| --- | --- | --- |
| $P(T>4)$ | from the start, wait passes minute 4 | 0.135 |
| $P(T>4\mid T>2)$ | already at minute 2, wait passes minute 4 | 0.368 |
| $P(T>2\mid T>4)$ | passed minute 4, so did it pass minute 2? | 1 |

### Worked -> Faded Practice + Misconception Repair

#### Worked example

A dispatch desk receives calls at a steady average of 12 per hour, independently of one another. Find:

- (a) the chance of no call for more than 10 minutes
- (b) the chance the next call comes between minute 5 and minute 10
- (c) after 10 quiet minutes, the chance of at least 5 more

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Match units | $\lambda=12/60=0.2$ per minute | $\lambda$ and $t$ must use the same time unit. |
| 2. Mean gap | $1/0.2=5$ minutes | This gives a sense of scale. |
| 3. Part (a) | $P(T>10)=e^{-2}\approx 0.1353$ | "No call for more than 10 minutes" is survival. |
| 4. Part (b) | $e^{-1}-e^{-2}\approx 0.3679-0.1353=0.2326$ (0.2325 before rounding) | Take those still waiting at 5 and remove those still waiting at 10. |
| 5. Part (c) | $P(T>15\mid T>10)=P(T>5)=e^{-1}\approx 0.3679$ | Constant rate and independence give memorylessness. |

#### Faded practice

> [!question] Complete steps 3 to 5  
> Customers reach a kiosk at a steady average of 3 per 10 minutes, independently.
>
> 1. Rate: $\lambda=3/10=0.3$ per minute.
> 2. Chance of waiting more than 5 minutes: $e^{-0.3\times 5}=e^{-1.5}\approx 0.2231$.
> 3. Chance the next customer arrives between minute 2 and minute 5: ______
> 4. After 4 quiet minutes, chance someone arrives within the next 2: ______
> 5. The **median** wait $m$ is the time that half of all waits exceed. Solve $e^{-0.3m}=0.5$ for $m$: ______

> [!check]- Answer & Why  
> 3. $e^{-0.6}-e^{-1.5}\approx 0.5488-0.2231=0.3257$. It is a difference of two survival values.  
> 4. $1-e^{-0.6}\approx 0.4512$. Memorylessness lets you restart the clock. "Within" asks for arrival, so take 1 minus survival.  
> 5. Apply $\ln$ to both sides: $-0.3m=\ln 0.5\approx -0.6931$, so $m\approx 2.31$ minutes. This is shorter than the mean of 3.33 minutes.

#### Misconception 1: "It has lasted so long that it is overdue"

Under the exponential model, nothing builds up during an empty stretch. It is the same reason a run of failed independent trials does not make the next success more likely.

Real parts can behave differently. Compare two parts that both have a mean life of 5 years:

- **Part A** is exponential.
- **Part B** has a life spread uniformly from 0 to 10 years.

| Current age | A: chance of 2 more years | B: chance of 2 more years |
| --- | --- | --- |
| New | $e^{-0.4}\approx 0.67$ | $8/10=0.80$ |
| 5 years | 0.67 | $3/5=0.60$ |
| 8 years | 0.67 | $0/2=0$ |

Part B really does become riskier with age, because its life cannot exceed 10 years. So "old means due" needs a reason in how the thing works. A long wait alone is not that reason. An exponential model **breaks when components wear out or age**.

#### Misconception 2: "The mean wait is also the typical halfway wait"

The mean is $1/\lambda$. The median solves $e^{-\lambda m}=0.5$, which gives:

$$
m=\frac{\ln 2}{\lambda}\approx\frac{0.693}{\lambda}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 270" width="100%" role="img" aria-label="Survival curve showing median and mean (svg_diagram)">  
<title>Median and mean on the survival curve (svg_diagram)</title>  
<text x="300" y="20" text-anchor="middle" font-size="14" fill="currentColor">Share still waiting at rate 0.5 per minute (svg_diagram)</text>  
<path d="M60 40 V220 H540" fill="none" stroke="currentColor" stroke-width="1.5" />  
<polyline points="60,40 90,79.8 120,110.8 150,135 180,153.8 210,168.4 240,179.8 270,188.7 300,195.6 360,205.2 420,211 480,214.6 540,216.7" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M60 130 H143.2 V220" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
<path d="M180 153.8 V220" fill="none" stroke="currentColor" stroke-dasharray="2 3" />  
<text x="155" y="122" font-size="12" fill="currentColor">median 1.39 min: share 0.50</text>  
<text x="192" y="150" font-size="12" fill="currentColor">mean 2 min: share 0.37</text>  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="42" y="44">1.0</text><text x="42" y="134">0.5</text><text x="42" y="224">0</text>  
<text x="60" y="238">0</text><text x="180" y="238">2</text><text x="300" y="238">4</text><text x="420" y="238">6</text><text x="540" y="238">8</text>  
<text x="300" y="260">minutes waited</text>  
</g>  
</svg>

Out of 1,000 waits, about 500 end by 1.39 minutes and about 632 end by 2 minutes. A few very long waits pull the balance point, the mean, to the right.

### Exit Check (Production & Transfer)

Work these without looking back. Write your reasoning before opening each key.

> [!question] A. Explain the cause  
> Using time slices, explain why 6 empty minutes do not change the chance of a message in the next minute. Name the assumptions your explanation needs.

> [!check]- Answer & Why  
> The next minute is made of its own slices. Each has the same chance $p$ as any earlier slice (**constant rate**), and earlier empty slices do not affect them (**independence**). So the chance that the next minute is all empty is the same at minute 0 and at minute 6. With rate 0.5, the chance of a message in that minute is $1-e^{-0.5}\approx 0.39$. If either assumption fails, the argument fails.

> [!question] B. New calculation  
> A sensor's lifetime is modeled as exponential with a **mean of 4 years**. Find:
>
> 1. the chance it survives more than 4 years
> 2. the chance it fails between year 2 and year 6
> 3. the chance it survives past year 10, given that it works at year 6
> 4. the median lifetime

> [!check]- Answer & Why  
> Convert the mean to a rate first: $\lambda=1/4=0.25$ per year.
>
> 1. $e^{-1}\approx 0.3679$. Fewer than half last as long as the mean.
> 2. $e^{-0.5}-e^{-1.5}\approx 0.6065-0.2231=0.3834$.
> 3. $e^{-0.25\times 4}=e^{-1}\approx 0.3679$. Only the 4 additional years count under this model.
> 4. $\ln 2/0.25\approx 2.77$ years.

> [!question] C. Transfer: a mixed queue  
> Of support calls, 80% are *simple*, with exponential length of mean 2 minutes. The other 20% are *hard*, with exponential length of mean 10 minutes. You do not know which kind a call is.
>
> 1. Find $P(T>5)$.
> 2. A call has passed 5 minutes. Find the chance it is hard.
> 3. Find $P(T>10\mid T>5)$. Is the length of a randomly chosen call memoryless?

> [!check]- Answer & Why
>
> 1. Weight each kind by its share: $0.8e^{-2.5}+0.2e^{-0.5}\approx 0.0657+0.1213=0.1870$.
> 2. Bayes' rule: $0.1213/0.1870\approx 0.649$. Hard calls are only 20% at the start (the base rate) but about 65% of calls that pass 5 minutes. This is not $P(T>5\mid\text{hard})\approx 0.607$, which conditions in the other direction.
> 3. $P(T>10)=0.8e^{-5}+0.2e^{-1}\approx 0.0790$, so $P(T>10\mid T>5)=0.0790/0.1870\approx 0.422$. That is much larger than $P(T>5)\approx 0.187$, so **it is not memoryless**.
>
> Each kind of call is memoryless by itself. The mixture is not, because elapsed time is evidence about which kind you have. A long call is more likely to keep going, the opposite of "overdue to end."

> [!question] D. Judge the model  
> For which wait is memorylessness most reasonable? Defend your choice and reject the other two.
>
> 1. Time until a particular radioactive atom decays
> 2. Time until a car tyre's tread wears out
> 3. Time until a train that runs punctually every 15 minutes, when you know the last departure time

> [!check]- Answer & Why  
> **The atom.** Radioactive decay is the standard physical example: an undecayed atom does not age. The tyre accumulates wear, so its past changes its future. The punctual train follows a schedule, so after 14 minutes the next one is about 1 minute away.

### Retention Anchors

**Core primitives**

- Rate $\lambda$: average arrivals per unit of time
- Survival: $P(T>t)=e^{-\lambda t}$
- Arrived by $t$: $1-e^{-\lambda t}$
- Interval: $e^{-\lambda a}-e^{-\lambda b}$
- Mean $1/\lambda$, median $\ln 2/\lambda$

**Causal edges**

- Finer geometric trials → survival settles at $e^{-\lambda t}$.
- Zero Poisson arrivals by time $t$ → still waiting at time $t$.
- Constant rate and independent slices → memorylessness.
- Mixed rates → elapsed time becomes evidence → memorylessness is lost.

**Boundary conditions**

- **Use it** when events occur at a steady rate, with no aging, schedule, or influence from past arrivals.
- **Doubt it** when parts wear out, early defects weed out weak items, the rate changes by time of day, one arrival triggers others, or different kinds of cases are mixed.
- Among continuous positive waiting times, only the exponential is exactly memoryless. Showing that age changes the remaining-wait probabilities is therefore enough to reject it as an exact model.
