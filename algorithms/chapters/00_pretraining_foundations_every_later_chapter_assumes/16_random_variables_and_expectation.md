## Random variables and expectation

### Advance Organizer

**Where this sits.** This is the last unit of Chapter 0, the foundations chapter. It takes the chance experiments from the previous unit and attaches **numbers** to them.

**Prerequisite refreshers.**

- **Summation notation:** $\sum_{i=0}^{n-1} a_i$ means $a_0 + a_1 + \dots + a_{n-1}$, and you may split sums and pull out constant factors.
- **Discrete probability:** the *sample space* is the set of all possible outcomes, an *event* is a subset of it, and probabilities of *independent* events multiply.

**Problem solved.** A program that flips coins can behave differently on each run. We still want to say something exact, such as how many heads it counts "on balance", without listing all $2^n$ possible runs of $n$ flips.

> [!question] Entry Prediction  
> Two machines each show 10 fair coins per run.
>
> - **Machine A** flips all 10 coins separately.
> - **Machine B** flips one coin, then sets the other 9 to match it.
>
> You run each machine a huge number of times and average the number of heads per run. Which machine gives the larger average? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Both give 5.** Machine A usually shows something like 4, 5 or 6 heads. Machine B shows only 0 or 10, each half the time, which also balances at 5.
>
> The linking between coins changes *which totals occur*, but not the balance point of the total. The rest of this unit shows why.

### Concrete-to-Abstract Model

#### Concrete: two fair flips

Flip a fair coin twice and write down the number of heads.

| Outcome $\omega$ | Probability | Number of heads $X(\omega)$ |
| --- | --- | --- |
| HH | $1/4$ | 2 |
| HT | $1/4$ | 1 |
| TH | $1/4$ | 1 |
| TT | $1/4$ | 0 |

Here $\omega$ (the Greek letter "omega") is just a name for one outcome.

A **random variable** is a rule that attaches a number to every outcome. In the table, $X$ is that rule: $X(\text{HH}) = 2$ and $X(\text{TT}) = 0$.

The name is misleading. $X$ is a **function** from outcomes to numbers. The rule itself is fixed. What is random is which outcome you hand to it.

#### Representational: the balance point

To summarise $X$ in one number, average its values, letting likelier outcomes count for more. This is a **weighted average**: each value is multiplied by its weight (here, its probability), and the products are added.

$$
\tfrac14\cdot 2 + \tfrac14\cdot 1 + \tfrac14\cdot 1 + \tfrac14\cdot 0 = 1
$$

#### Abstract: expected value

For a finite sample space $S$, the **expected value** (or *expectation*) of $X$ is

$$
E[X] = \sum_{\omega \in S} \Pr(\omega)\, X(\omega)
$$

where $\Pr(\omega)$ is the probability of outcome $\omega$, and all these probabilities add to 1.

You may also collect outcomes that share a value $v$:

$$
E[X] = \sum_{v} v \cdot \Pr(X = v)
$$

For two flips this gives $0\cdot\tfrac14 + 1\cdot\tfrac12 + 2\cdot\tfrac14 = 1$, the same result.

#### A special random variable: the indicator

An **indicator variable** for an event $A$ records whether $A$ happened:

$$
I_A(\omega) = \begin{cases} 1 & \text{if } \omega \text{ is in } A \\ 0 & \text{otherwise} \end{cases}
$$

Its expectation is immediate:

$$
E[I_A] = 1\cdot \Pr(A) + 0 \cdot (1 - \Pr(A)) = \Pr(A)
$$

**The expected value of an indicator is the probability of its event.** This turns a probability you know into an expectation you can add.

#### Splitting a count into indicators

Let $I_0$ indicate "flip 0 is heads" and $I_1$ indicate "flip 1 is heads" (numbering from zero, like array positions).

| Outcome | Weight | $I_0$ | $I_1$ | $X = I_0 + I_1$ |
| --- | --- | --- | --- | --- |
| HH | $1/4$ | 1 | 1 | 2 |
| HT | $1/4$ | 1 | 0 | 1 |
| TH | $1/4$ | 0 | 1 | 1 |
| TT | $1/4$ | 0 | 0 | 0 |
| **Weighted total** |  | $1/2$ | $1/2$ | $1$ |

Each row adds *across* to give $X$. Each column averages *down* to give an expectation. The column results also add across: $\tfrac12 + \tfrac12 = 1$.

#### The rule: linearity of expectation

For any random variables $X$ and $Y$ on the same sample space, and any constant $c$:

$$
E[X + Y] = E[X] + E[Y] \qquad E[cX] = c\,E[X]
$$

This property is called **linearity**: expectation passes through addition and through constant factors. The proof is splitting a sum:

$$
\begin{aligned}
E[X+Y] &= \sum_{\omega} \Pr(\omega)\,\big(X(\omega) + Y(\omega)\big) && \text{definition} \\
&= \sum_{\omega} \Pr(\omega) X(\omega) + \sum_{\omega} \Pr(\omega) Y(\omega) && \text{expand, then split the sum} \\
&= E[X] + E[Y] && \text{definition, twice}
\end{aligned}
$$

The constant rule follows by pulling $c$ out of the sum. By induction on the number of terms, the addition rule extends to any finite number of variables:

$$
E\Big[\sum_{i=0}^{n-1} X_i\Big] = \sum_{i=0}^{n-1} E[X_i]
$$

**Look for where the proof used independence. It never did.** It only regrouped additions.

#### Structural picture

```mermaid
flowchart TD
    W["One outcome: the full record of n flips"]
    W --> I0["I_0: is flip 0 heads? (1 or 0)"]
    W --> I1["I_1: is flip 1 heads? (1 or 0)"]
    W --> In["I_(n-1): is the last flip heads? (1 or 0)"]
    I0 -->|"expectation"| E0["1/2"]
    I1 -->|"expectation"| E1["1/2"]
    In -->|"expectation"| En["1/2"]
    E0 --> S["E[X] = sum of all n terms = n/2"]
    E1 --> S
    En --> S
```

The diagram draws three of the $n$ branches. The others have the same shape.

**Invariant to carry forward:** the expectation of a total equals the total of the expectations, however the parts are linked.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: heads in $n$ fair flips

```python
count = 0
for i in range(n):          # i = 0, 1, ..., n-1
    if fair_flip() == "H":
        count = count + 1   # this pass contributes 1, otherwise 0
```

**Claim.** The expected final value of `count` is $n/2$.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the quantity | $X$ = final value of `count` | An expectation needs a specific random variable. |
| 2. Cut it into yes/no pieces | $I_i = 1$ if flip $i$ is H, else $0$ | Each loop pass adds exactly this amount. |
| 3. Rebuild the total | $X = \sum_{i=0}^{n-1} I_i$ | This holds in *every* outcome, because it is what the accumulator does. |
| 4. Solve one piece | $E[I_i] = \Pr(\text{flip } i \text{ is H}) = \tfrac12$ | One indicator involves only one fair flip. |
| 5. Add the pieces | $E[X] = \sum_{i=0}^{n-1} \tfrac12 = \tfrac{n}{2}$ | Linearity. The summand is constant, with $n$ terms. |

**Sanity check.** $n = 2$ gives $1$, matching the table. $n = 0$ gives $0$, matching a loop that never runs.

**What we avoided.** We never counted how many of the $2^n$ outcomes have 0 heads, 1 head, 2 heads and so on.

#### Faded step 1: counting sixes

> [!question] Complete the last two steps  
> Roll $n$ fair six-sided dice. Let $X$ be the number of sixes.
>
> 1. $I_i = 1$ if die $i$ shows a six, else $0$. (given)
> 2. $X = \sum_{i=0}^{n-1} I_i$. (given)
> 3. $E[I_i] = \;?$
> 4. $E[X] = \;?$

> [!check]- Answer & Why  
> $E[I_i] = \Pr(\text{die } i \text{ shows six}) = \tfrac16$, because an indicator's expectation is its event's probability.
>
> $E[X] = \sum_{i=0}^{n-1} \tfrac16 = \tfrac{n}{6}$, by linearity.

#### Faded step 2: neighbouring heads

> [!question] Build the whole argument  
> Flip a fair coin $n$ times, with $n \ge 1$ and independent flips. Let $X$ count the positions $i$ where flips $i$ and $i+1$ are **both** heads. In HHH, $X = 2$.
>
> Choose the indicators, say how many there are, and find $E[X]$.

> [!check]- Answer & Why  
> Let $I_i = 1$ if flips $i$ and $i+1$ are both H, for $i = 0, \dots, n-2$. That is $n-1$ indicators, since the last flip has no right-hand neighbour.
>
> The two flips are independent, so $E[I_i] = \tfrac12 \cdot \tfrac12 = \tfrac14$. By linearity, $E[X] = \tfrac{n-1}{4}$.
>
> **The subtle point:** $I_0$ and $I_1$ are *not* independent, because both look at flip 1. The probability that both equal 1 is $\Pr(\text{HHH}) = \tfrac18$, not $\tfrac1{16}$. Linearity still applies. We used independence of the *flips* to find each $\tfrac14$, and needed nothing about the *indicators* to add them.

#### Misconception 1: "The expected value is a value I should expect to see"

**It need not be a possible value at all.** One fair flip has $E[\text{heads}] = \tfrac12$, yet every run gives 0 or 1.

For one fair die, using the arithmetic series:

$$
E[\text{roll}] = \frac{1+2+\dots+6}{6} = \frac{21}{6} = 3.5
$$

No face shows 3.5. Expected value is a **balance point** of the possible values, weighted by probability. It is not the most likely value and not a forecast of one run.

#### Misconception 2: "Linearity requires independence"

Take two coins with the strongest possible links.

| Setup | Possible outcomes (each $1/2$) | Total heads | $E[\text{total}]$ | $E[I_0] + E[I_1]$ |
| --- | --- | --- | --- | --- |
| Second coin **copies** the first | HH, TT | 2 or 0 | $1$ | $\tfrac12+\tfrac12 = 1$ |
| Second coin **opposes** the first | HT, TH | always 1 | $1$ | $\tfrac12+\tfrac12 = 1$ |

The totals behave very differently, but linearity holds in both. This explains Machine B: $X = 10\,I_0$, so $E[X] = 10\cdot\tfrac12 = 5$.

**Boundary: this freedom is for sums, not products.** With the copying coin, $I_1 = I_0$, so $I_0 \cdot I_1 = I_0$. Therefore $E[I_0 I_1] = \tfrac12$, while $E[I_0]\cdot E[I_1] = \tfrac14$. Do not move expectation through a multiplication of linked variables.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A classmate says: "You can't add those expectations, because the indicators affect each other." In two or three sentences, explain why addition is still valid.

> [!check]- Answer & Why  
> Expectation is a weighted sum over outcomes. In each outcome, the total is the sum of its parts, so the big sum can be regrouped into one weighted sum per part. Regrouping additions is valid whatever values the parts take together, so no independence is needed.
>
> A complete answer points to **regrouping the sum**. Saying only "linearity says so" names the rule without giving its cause.

> [!question] Transfer: cards in their own places  
> Cards numbered $0, 1, \dots, n-1$ (with $n \ge 1$) are shuffled into positions $0, 1, \dots, n-1$. All $n!$ orderings are equally likely. What is the expected number of cards that land in the position matching their own number? Do not list the orderings for general $n$.

> [!check]- Answer & Why  
> **The answer is 1, for every $n \ge 1$.**
>
> Let $I_i = 1$ if card $i$ lands in position $i$. Fixing that one card leaves $(n-1)!$ orderings of the others, so
>
> $$
> E[I_i] = \frac{(n-1)!}{n!} = \frac1n
> $$
>
> Then
>
> $$
> E[X] = \sum_{i=0}^{n-1} \frac1n = n \cdot \frac1n = 1
> $$
>
> **Why this works:** the indicators are linked (if $n-1$ cards are in their own places, the last one must be too), but linearity does not care.
>
> **Check with $n = 3$:** the orderings 012, 021, 102, 120, 201, 210 have 3, 1, 1, 0, 0, 1 matches. The total is 6, and $6/6 = 1$.
>
> **Notice:** with $n = 2$ the count is 0 or 2, never 1. The expected value is again not a possible value.

### Retention Anchors

**Core primitives**

| Idea | Statement |
| --- | --- |
| Random variable | A function that attaches a number to each outcome |
| Expected value | $E[X] = \sum_{\omega} \Pr(\omega) X(\omega)$, a probability-weighted average |
| Indicator | 1 if the event happens, 0 if not, with $E[I_A] = \Pr(A)$ |
| Linearity | $E[X+Y] = E[X] + E[Y]$ and $E[cX] = cE[X]$ |

**Causal edges**

- A count is a sum of indicators.
- A sum can be handled one term at a time, by linearity.
- Each term is just a probability.

**The recipe:** name the count, split it into indicators, find each probability, add.

**Boundary conditions**

- Linearity of sums needs **no** independence.
- Expectations of products cannot be split this way in general.
- $E[X]$ may be a value that $X$ never takes.
- $E[X]$ alone does not tell you how far individual runs stray from it.
- This unit's definition and proof are for finite sample spaces.
