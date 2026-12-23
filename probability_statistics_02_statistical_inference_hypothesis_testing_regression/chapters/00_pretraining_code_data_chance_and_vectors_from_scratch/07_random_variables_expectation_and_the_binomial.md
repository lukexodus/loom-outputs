## Random Variables, Expectation and the Binomial

### Advance Organizer

**Where you are.** You can find the probability of an event, tell when two events are independent, and measure the spread of a list of data. This unit joins those skills: you will describe a numerical result **before** any data exist.

**Three refreshers:**

- **Spread:** variance is the average squared distance from the mean, and standard deviation is its square root, in the original units.
- **Area:** in a histogram drawn so that bar area equals proportion, all the areas add to 1.
- **Independence:** if knowing that one event happened does not change the chance of the other, then the chance of both is the two chances multiplied.

**The problem this solves.** Suppose a process produces a count, such as heads, correct guesses or faulty items. Which counts are possible, how often does each occur, what do they average, and how far do they typically vary? Answering this tells you whether an observed count is ordinary or surprising.

**Words used here:** a *trial* is one attempt (one flip). An *outcome* is one complete record of what happened (such as HTH). A *model* is the set of assumptions you calculate from.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. You flip a fair coin 3 times and count the heads. You repeat this thousands of times. What is the average count, and how often does a single run give exactly that average?
> 2. A bag holds 2 red and 2 blue balls. You draw 2 and do not put the first one back. Is the chance of two reds the same as the chance of two heads in two coin flips?

> [!check]- Answer & Why
>
> 1. The average is 1.5, and **no** run ever gives 1.5 heads. An average describes many runs together, so it need not be a result that one run can produce.
> 2. No. Two heads has chance $1/2 \times 1/2 = 1/4$. Two reds has chance $2/4 \times 1/3 = 1/6$, because removing a red ball changes what is left in the bag.

---

### Concrete-to-Abstract Model

#### 1. A concrete case: every outcome of three flips

A fair coin flipped three times has 8 equally likely outcomes. Let $X$ be the number of heads. Each outcome gets exactly one number.

```mermaid
flowchart LR
    TTT --> X0["X = 0, probability 1/8"]
    HTT --> X1["X = 1, probability 3/8"]
    THT --> X1
    TTH --> X1
    HHT --> X2["X = 2, probability 3/8"]
    HTH --> X2
    THH --> X2
    HHH --> X3["X = 3, probability 1/8"]
```

A **random variable** is a rule that gives a number to every outcome. Here the rule is "count the H's". Capital $X$ names the rule, and small $x$ names one particular value, such as 2.

Its **distribution** is the list of possible values with their probabilities:

| Value $x$ | 0 | 1 | 2 | 3 | Total |
| --- | --- | --- | --- | --- | --- |
| $P(X=x)$, "chance that $X$ equals $x$" | 1/8 | 3/8 | 3/8 | 1/8 | 1 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 290" role="img" style="max-width:420px;width:100%">  
<title>Distribution of heads in three fair flips, with its balance point (svg_diagram)</title>  
<text x="210" y="20" text-anchor="middle" font-size="14" fill="currentColor">Heads in 3 fair flips (svg_diagram)</text>  
<rect x="50" y="167" width="80" height="53" fill="`#5b8def`" fill-opacity="0.55" stroke="currentColor" />  
<rect x="130" y="60" width="80" height="160" fill="`#5b8def`" fill-opacity="0.55" stroke="currentColor" />  
<rect x="210" y="60" width="80" height="160" fill="`#5b8def`" fill-opacity="0.55" stroke="currentColor" />  
<rect x="290" y="167" width="80" height="53" fill="`#5b8def`" fill-opacity="0.55" stroke="currentColor" />  
<line x1="40" y1="220" x2="380" y2="220" stroke="currentColor" />  
<g font-size="13" fill="currentColor" text-anchor="middle">  
<text x="90" y="159">1/8</text>  
<text x="170" y="52">3/8</text>  
<text x="250" y="52">3/8</text>  
<text x="330" y="159">1/8</text>  
<text x="90" y="237">0</text>  
<text x="170" y="237">1</text>  
<text x="250" y="237">2</text>  
<text x="330" y="237">3</text>  
<text x="210" y="261">▲ balance point 1.5</text>  
<text x="210" y="280">number of heads (bar area = probability)</text>  
</g>  
</svg>

#### 2. Expected value: the long-run average

Imagine 8,000 runs that split exactly as the probabilities say: 1,000 zeros, 3,000 ones, 3,000 twos and 1,000 threes. Take the ordinary mean:

$$
\frac{0(1000)+1(3000)+2(3000)+3(1000)}{8000}=\frac{12000}{8000}=1.5
$$

Divide each count by 8,000 and the same sum becomes:

$$
0\left(\tfrac18\right)+1\left(\tfrac38\right)+2\left(\tfrac38\right)+3\left(\tfrac18\right)=1.5
$$

The number of runs has disappeared. This is the **expected value**, written $E[X]$: each value weighted by (multiplied by) its probability, then added.

$$
E[X]=\sum_x x\,P(X=x)
$$

Read $\sum_x$ as a loop over every possible value $x$. In the picture, $E[X]$ is where the bars would balance on a pivot.

A **sample mean** comes from data you collected and changes from one batch of runs to another. An **expected value** comes from the model and stays fixed.

#### 3. Variance of a distribution: spread around the balance point

Use the same recipe on squared distances from 1.5.

| $x$ | $P(X=x)$ | $x-1.5$ | squared | squared × probability |
| --- | --- | --- | --- | --- |
| 0 | 1/8 | −1.5 | 2.25 | 0.28125 |
| 1 | 3/8 | −0.5 | 0.25 | 0.09375 |
| 2 | 3/8 | 0.5 | 0.25 | 0.09375 |
| 3 | 1/8 | 1.5 | 2.25 | 0.28125 |
| **Total** | **1** |  |  | **0.75** |

So the variance is $0.75$ and the standard deviation is $\sqrt{0.75}\approx 0.87$ heads.

$$
\mathrm{Var}(X)=\sum_x \big(x-E[X]\big)^2\,P(X=x)
$$

This is your earlier variance with one change: probabilities from a model take the place of proportions seen in data.

**What always holds:** probabilities are never negative and add to 1, $E[X]$ is their balance point, and variance is never negative.

#### 4. Bernoulli: one yes-or-no trial

Now shrink to a single trial. Record 1 for "success" and 0 for "failure". *Success* only means "the thing being counted", even if it is a fault. This is a **Bernoulli** random variable, and $p$ is the chance of a 1.

Take $p=0.2$:

- $E[X] = 0(0.8)+1(0.2)=0.2$
- $\mathrm{Var}(X) = (0-0.2)^2(0.8)+(1-0.2)^2(0.2)=0.032+0.128=0.16$

Notice that $0.16 = 0.2\times0.8$. The pattern is general:

$$
E[X]=p,\qquad \mathrm{Var}(X)=p(1-p)
$$

#### 5. Binomial: counting successes over several trials

A **binomial** random variable counts successes in several Bernoulli trials. **All four conditions** must hold:

1. The number of trials $n$ is fixed in advance.
2. Each trial is success or failure.
3. The success chance $p$ is the same on every trial.
4. The trials are independent.

To find $P(X=k)$, the chance of exactly $k$ successes, ask two questions.

- **What is the chance of one particular ordering?** By independence, multiply along it: one $p$ for each success and one $(1-p)$ for each failure.
- **How many orderings have $k$ successes?** Call this $C(n,k)$. Each ordering has the same chance, and they cannot happen together, so add them.

$$
P(X=k)=C(n,k)\times\underbrace{p\times\cdots\times p}_{k\text{ copies}}\times\underbrace{(1-p)\times\cdots\times(1-p)}_{n-k\text{ copies}}
$$

If there are zero copies of a factor, leave that factor out.

You can list orderings, or build the counts row by row. Each entry is the sum of the two nearest entries in the row above, because the last trial is either a failure or a success.

| $n$ | $C(n,k)$ for $k=0,1,\dots,n$ |
| --- | --- |
| 2 | 1, 2, 1 |
| 3 | 1, 3, 3, 1 |
| 4 | 1, 4, 6, 4, 1 |
| 5 | 1, 5, 10, 10, 5, 1 |

**Shortcuts for a binomial:**

$$
E[X]=np,\qquad \mathrm{Var}(X)=np(1-p)
$$

The total is a sum of $n$ Bernoulli results. Expected values of parts always add, giving $np$. Variances also add **when the parts are independent**, giving $np(1-p)$. That second fact is stated here without proof. Check both on three flips: $3(0.5)=1.5$ and $3(0.5)(0.5)=0.75$, matching the tables. Standard deviations do **not** add.

#### 6. Two routes to the same answer: simulate or calculate

Read this script, then run it. It needs Python 3.8 or newer.

```python
import random
import math

def prob_formula(n, k, p):
    value = math.comb(n, k)          # C(n, k): how many orderings
    for i in range(k):
        value = value * p            # one p per success
    for i in range(n - k):
        value = value * (1 - p)      # one (1 - p) per failure
    return value

def simulate(n, p, runs, seed):
    random.seed(seed)
    counts = [0] * (n + 1)           # a list of n + 1 zeros
    for r in range(runs):
        successes = 0
        for t in range(n):
            if random.random() < p:  # happens with chance p
                successes = successes + 1
        counts[successes] = counts[successes] + 1
    return counts

runs = 100000
counts = simulate(3, 0.5, runs, seed=7)
for k in range(4):
    print(k, counts[k] / runs, prob_formula(3, k, 0.5))
```

Each line shows $k$, the simulated proportion, then the formula value. The last column is 0.125, 0.375, 0.375, 0.125. The middle column should be close, typically within 0.005. Changing the seed changes only the middle column.

|  | Simulation | Formula |
| --- | --- | --- |
| What you get | An estimate that wobbles | The exact value under the model |
| Strength | Works even when you lack a formula | Fast, and shows how $n$ and $p$ matter |
| What can go wrong | Coding errors, too few runs | Used where its conditions fail |

Agreement shows that the two calculations match **the same model**. It does not show that the model matches the real world.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: blind guessing on a quiz

A quiz has 4 questions, each with 4 options. A student guesses every answer at random. Let $X$ be the number correct.

**Step 1: check the conditions.** There are 4 questions (fixed $n$), each right or wrong, each with $p=0.25$, and one blind guess does not affect another. So $X$ is binomial. *Why first:* the formula returns a number even when it does not apply.

**Step 2: count orderings for $X=2$.** With C = correct and W = wrong: CCWW, CWCW, CWWC, WCCW, WCWC, WWCC. That is 6.

**Step 3: price one ordering.** $0.25\times0.25\times0.75\times0.75\approx0.0352$. *Why multiply:* the guesses are independent.

**Step 4: combine.** $P(X=2)=6\times0.03515625\approx0.211$.

**Step 5: repeat for every value.**

| $k$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $P(X=k)$ | 0.3164 | 0.4219 | 0.2109 | 0.0469 | 0.0039 |

*Why bother:* the total is 1 (apart from rounding), which catches counting mistakes.

**Step 6: summarize.** $E[X]=4(0.25)=1$. $\mathrm{Var}(X)=4(0.25)(0.75)=0.75$, so the standard deviation is about 0.87 questions.

#### What a surprising score can and cannot show

Suppose a student scores 4 out of 4. Under pure guessing, that has chance about 0.0039.

- It **does** say that such a score is rare for a guesser.
- It **does not** say there is a 0.0039 chance that this student guessed. The number was calculated by *assuming* guessing, so it cannot also be the chance that the assumption is true.
- If 500 students all guess, the expected number with a perfect score is $500\times0.0039\approx2$. Searching a large group for the most impressive result will often turn up "rare" ones by luck alone.

#### Faded practice: your turn

> [!question] Three free throws  
> A player makes each throw with chance 0.8. Assume the throws are independent. Let $X$ be the number made.
>
> - Given: $P(X=0)=0.2\times0.2\times0.2=0.008$
> - Fill in: $P(X=1)=\_\_$, $P(X=2)=\_\_$, $P(X=3)=\_\_$
> - Fill in: $E[X]=\_\_$, $\mathrm{Var}(X)=\_\_$
> - Which count is most likely? Is it equal to $E[X]$?

> [!check]- Answer & Why
>
> - $P(X=1)=3\times0.8\times0.2\times0.2=0.096$. There are 3 places for the single make.
> - $P(X=2)=3\times0.8\times0.8\times0.2=0.384$. There are 3 places for the single miss.
> - $P(X=3)=0.8\times0.8\times0.8=0.512$. There is only 1 ordering.
> - The total is $0.008+0.096+0.384+0.512=1$.
> - $E[X]=3(0.8)=2.4$ and $\mathrm{Var}(X)=3(0.8)(0.2)=0.48$.
> - The most likely count is 3, not 2.4. The lower counts pull the balance point below the tallest bar.

#### Misconception 1: "The expected value is the most likely outcome"

**It is not.** It is a weighted average. You have seen it be impossible (1.5 heads, 2.4 makes). Even when it **is** possible, it can be the *least* likely value:

| Points | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Probability | 0.45 | 0.10 | 0.45 |

Here $E[X]=0(0.45)+1(0.10)+2(0.45)=1$, yet 1 occurs only 10% of the time.

**Use instead:** "most likely" means the tallest bar, and "expected" means the balance point, or the average over very many runs.

#### Misconception 2: "Any count of successes is binomial"

**It is not.** Return to the bag with 2 red and 2 blue balls. Draw 2 **without replacement** (without putting the first back), and let $X$ be the number of reds.

```mermaid
flowchart LR
    S["Start: 2 red, 2 blue"] -->|"2/4"| R["First is red: 1 red, 2 blue left"]
    S -->|"2/4"| B["First is blue: 2 red, 1 blue left"]
    R -->|"1/3"| RR["X = 2, path chance 1/6"]
    R -->|"2/3"| RB["X = 1, path chance 2/6"]
    B -->|"2/3"| BR["X = 1, path chance 2/6"]
    B -->|"1/3"| BB["X = 0, path chance 1/6"]
```

|  | $P(0)$ | $P(1)$ | $P(2)$ | $E[X]$ | $\mathrm{Var}(X)$ |
| --- | --- | --- | --- | --- | --- |
| Actual, without replacement | 1/6 | 4/6 | 1/6 | 1 | 1/3 |
| Binomial, $n=2$, $p=0.5$ | 1/4 | 2/4 | 1/4 | 1 | 1/2 |

**What broke:** independence. Before you see anything, each draw has a 1/2 chance of red. After a red first draw, the chance for the second falls to 1/3.

**Why the spread shrinks:** drawing one colour makes the other more likely next, so two of a kind becomes rarer. The matching expected values would not reveal the error.

**When is binomial close enough?** With 500 red and 500 blue, the second chance after a red is $499/999\approx0.4995$, hardly different from 0.5. A common rule of thumb accepts the binomial as an approximation when you draw under 10% of the pool. Putting each ball back and remixing gives independent draws for any bag size.

> [!question] Binomial or not?  
> Name the failed condition, if any.
>
> 1. Roll a fair die 10 times and count the sixes.
> 2. Flip a coin until the first tail and count the heads.
> 3. Deal 13 cards from a 52-card deck and count the hearts.
> 4. Count the rainy days in one particular week.

> [!check]- Answer & Why
>
> 1. Binomial, with $n=10$ and $p=1/6$.
> 2. Not binomial. The number of flips is not fixed in advance.
> 3. Not binomial. Each card removed changes the chances for the rest, and 13 is a quarter of the deck.
> 4. Not safely binomial. Rain on one day can change the chance for the next, and the chance may differ between days.

---

### Exit Check (Production & Transfer)

Work on paper without scrolling up. You pass when your numbers match **and** you can say why.

> [!question] Exit 1: Enumerate and explain  
> A box has 5 bulbs, of which 2 are faulty. You pick 2 without replacement. Let $X$ be the number of faulty bulbs picked.
>
> 1. Find the distribution of $X$, then $E[X]$ and $\mathrm{Var}(X)$.
> 2. A classmate says it is binomial with $n=2$ and $p=0.4$. Explain what is wrong and what that error does to the spread.

> [!check]- Answer & Why
>
> 1. Follow each path:
>    - $P(0)=\frac35\times\frac24=0.3$
>    - $P(1)=\frac35\times\frac24+\frac25\times\frac34=0.6$
>    - $P(2)=\frac25\times\frac14=0.1$
>
>    $E[X]=0(0.3)+1(0.6)+2(0.1)=0.8$.
>
>    $\mathrm{Var}(X)=0.64(0.3)+0.04(0.6)+1.44(0.1)=0.36$.
> 2. The draws are dependent: after a faulty first pick, the chance of a second faulty one is 1/4, compared with 1/2 after a good one. The binomial gives 0.36, 0.48, 0.16, with variance $2(0.4)(0.6)=0.48$. It has the right average but too much spread.

> [!question] Exit 2: Transfer and judge the evidence  
> A machine seals packets. Assume each seal fails with chance 0.1, independently. A box holds 5 packets.
>
> 1. Find the chance of at least one failure, the expected number of failures, the variance and the most likely count.
> 2. One box has 3 or more failures. Calculate the chance of this under the model.
> 3. Does that box prove the model is wrong?
> 4. A factory checks 200 independent boxes and reports only the worst one, which has 3 failures. Is that alarming?

> [!check]- Answer & Why
>
> 1. $P(0)=0.9\times0.9\times0.9\times0.9\times0.9\approx0.590$, so the chance of at least one failure is about $0.410$. $E[X]=5(0.1)=0.5$ and $\mathrm{Var}(X)=5(0.1)(0.9)=0.45$. The most likely count is 0.
> 2. Add three cases:
>    - Exactly 3: $10\times0.001\times0.81=0.0081$
>    - Exactly 4: $5\times0.0001\times0.9=0.00045$
>    - Exactly 5: $0.00001$
>
>    The total is about $0.0086$.
> 3. No. Rare is not impossible. It is a reason to investigate whether the failure chance is higher than 0.1, or whether failures cluster (an overheating machine would break independence). This one count cannot tell you which, or rule out luck.
> 4. Not by itself. The expected number of such boxes is $200\times0.0086\approx1.7$, and the chance of seeing at least one is about 0.82. Choosing the worst box after looking at all 200 changes how surprising it is.

---

### Retention Anchors

**Core primitives**

| Idea | In one line |
| --- | --- |
| Random variable | A rule giving each outcome a number |
| Distribution | Possible values and their probabilities, totalling 1 |
| Expected value | Probability-weighted average, the balance point |
| Variance | Probability-weighted average squared distance from $E[X]$ |
| Bernoulli | One 0-or-1 trial: mean $p$, variance $p(1-p)$ |
| Binomial | Successes in $n$ such trials: mean $np$, variance $np(1-p)$ |

**Causal links**

- Outcomes are grouped by value, which produces the distribution.
- Independence lets you multiply along one ordering. Counting the orderings then gives the binomial probability.
- Removing items without replacement changes later chances, which breaks independence.

**Boundary conditions**

- The expected value need not be likely, or even possible.
- Binomial needs a fixed $n$, two results per trial, constant $p$ and independence.
- A small probability under a model is not the probability that the model is true.
- If you search many results for a rare one, account for how many you searched.

**Next:** you will learn a compact way to write the long chains of multiplication used here.
