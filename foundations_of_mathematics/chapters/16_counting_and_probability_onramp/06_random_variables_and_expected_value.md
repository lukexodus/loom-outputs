## Random Variables and Expected Value

### Advance Organizer

**Where you are.** You have just learned conditional probability: how the sample space shrinks when you learn that something has happened. Before that you built the equally likely model, the addition and multiplication rules, and independence. All of those tools answer one kind of question: *how likely is this event?*

**What problem this unit solves.** Often the outcomes of a random process are not numbers at all, or there are so many outcomes that listing them is unwieldy. Yet we want one number that summarizes what to expect. A game pays different prizes. A part fails after different lifetimes. A student guesses on a quiz. We need two things:

1. A way to turn outcomes into numbers so that algebra can work on them. This is the **random variable**.
2. A way to summarize all those numbers, weighted by how likely each is, into one value. This is the **expected value**.

**Refreshers from earlier units** (one sentence each):

- *Function* (ch11.it01): a rule that assigns exactly one output to each input.
- *Sigma notation* (ch15.it02): $\sum_{i=1}^{n} a_i$ means "add up $a_1 + a_2 + \cdots + a_n$."
- *Conditional probability* (ch16.it05): $P(A \mid B)$ is the probability of $A$ computed inside the smaller sample space where $B$ has already happened.

**Two new terms.** A **random variable** is a function that assigns a number to each outcome in a sample space. The **expected value** of a random variable is the sum of each possible value times its probability.

> [!question] Entry Prediction  
> You roll one fair six-sided die many, many times and write down each result. You then compute the average of all your results. Predict, before reading further:  
> (a) Roughly what number will the average settle near?  
> (b) Is that number one of the faces on the die?
>
> Commit to an answer, then open the check.
>
> > [!check]- Answer & Why  
> > (a) The average settles near **3.5**. Each face $1$ through $6$ shows up about one-sixth of the time, so over many rolls the total is about $\tfrac16(1)+\tfrac16(2)+\cdots+\tfrac16(6)$ per roll, which is $\tfrac{21}{6} = 3.5$.  
> > (b) **No.** The die has no face labeled 3.5. This is the first hint that the "expected" value is a long-run average, not a prediction of any single roll. Hold that thought; we will return to it.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case, turning outcomes into numbers

Flip a fair coin twice. The sample space (the list of all possible outcomes) is

$$
\{HH,\ HT,\ TH,\ TT\}.
$$

These outcomes are *not numbers*: you cannot add $HT$ to $TH$. But suppose we only care about **how many heads** appear. Define a rule $X$:

| Outcome | $X$ = number of heads |
| --- | --- |
| $HH$ | 2 |
| $HT$ | 1 |
| $TH$ | 1 |
| $TT$ | 0 |

This rule is a function: each outcome (input) gets exactly one number (output). That is all a random variable is. The word "variable" is slightly misleading. $X$ is not an unknown number to solve for; it is a function whose input is the random outcome.

Because the inputs are random, the outputs are random too. We describe this with the **probability of each value**. Since the four outcomes are equally likely (each has probability $\tfrac14$), we group outcomes that share the same value of $X$:

| Value $x$ | Outcomes giving it | $P(X = x)$ |
| --- | --- | --- |
| 0 | $TT$ | $\tfrac14$ |
| 1 | $HT,\ TH$ | $\tfrac24 = \tfrac12$ |
| 2 | $HH$ | $\tfrac14$ |

The notation $P(X = x)$ reads "the probability that the random variable $X$ takes the value $x$." Notice the probabilities add to $1$, because every outcome lands in exactly one row.

#### Step 2: Structure, from outcomes to one summary number

```mermaid
flowchart LR
    A["Sample space<br/>outcomes: HH, HT, TH, TT"] -->|"random variable X<br/>(a function: outcome to number)"| B["Values of X<br/>0, 1, 2"]
    B -->|"attach probabilities<br/>P(X=0)=1/4, P(X=1)=1/2, P(X=2)=1/4"| C["Weighted terms<br/>0·(1/4), 1·(1/2), 2·(1/4)"]
    C -->|"add them up (sigma)"| D["Expected value<br/>E(X) = 1"]
```

Read left to right: the random variable converts outcomes to numbers, probabilities become *weights*, and the weighted terms are summed into one number.

#### Step 3: The invariant (the general rule)

Suppose a random variable $X$ can take the values $x_1, x_2, \ldots, x_n$, with probabilities $p_1, p_2, \ldots, p_n$ (so $p_i = P(X = x_i)$ and $p_1 + \cdots + p_n = 1$). The **expected value** of $X$, written $E(X)$, is

$$
E(X) = x_1 p_1 + x_2 p_2 + \cdots + x_n p_n = \sum_{i=1}^{n} x_i\, p_i.
$$

For the two-coin example:

$$
E(X) = 0\cdot\tfrac14 + 1\cdot\tfrac12 + 2\cdot\tfrac14 = 0 + \tfrac12 + \tfrac12 = 1.
$$

**Why a weighted sum is the right idea.** Imagine repeating the experiment $N$ times, with $N$ very large. About $\tfrac14 N$ of the runs give $0$ heads, $\tfrac12 N$ give $1$ head, and $\tfrac14 N$ give $2$ heads. The total number of heads is then about

$$
0\cdot\tfrac14 N + 1\cdot\tfrac12 N + 2\cdot\tfrac14 N = N\left(0\cdot\tfrac14 + 1\cdot\tfrac12 + 2\cdot\tfrac14\right) = N \cdot E(X).
$$

Dividing the total by $N$ gives the average per run: $E(X)$. So **the expected value is the number the long-run average approaches.** (That the long-run average really does settle toward $E(X)$ is a standard theorem of probability, called the law of large numbers. We use it here as a fact, not something we prove.)

**The invariant to remember:** *expected value = sum of (value × probability), read as a long-run average.*

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: the fair die

**Problem.** Let $Y$ be the number showing when a fair six-sided die is rolled. Find $E(Y)$.

**Step 1: Identify the random variable and its values.** Here the outcome is already a number, so $Y$ simply reports the face: $Y \in \{1,2,3,4,5,6\}$.  
*Why:* a random variable is a function from outcomes to numbers. Sometimes that function is the identity, "report what you see."

**Step 2: Assign probabilities.** The die is fair, so by the equally likely model each face has probability $\tfrac16$. Check: $6 \cdot \tfrac16 = 1$. ✓  
*Why:* the weights must sum to $1$, otherwise they do not describe a complete sample space.

**Step 3: Form the weighted sum.**

$$
E(Y) = 1\cdot\tfrac16 + 2\cdot\tfrac16 + 3\cdot\tfrac16 + 4\cdot\tfrac16 + 5\cdot\tfrac16 + 6\cdot\tfrac16.
$$

*Why:* each value contributes in proportion to how often it occurs.

**Step 4: Factor out the common weight.** Using the distributive property (factoring out a common factor):

$$
E(Y) = \tfrac16(1+2+3+4+5+6) = \tfrac16 \cdot 21 = \tfrac{21}{6} = \tfrac72 = 3.5.
$$

*Why:* every term shares the factor $\tfrac16$, so factoring makes the arithmetic shorter. The sum $1+2+\cdots+6 = 21$ also follows from the pairing argument: $(1+6)+(2+5)+(3+4) = 3\cdot 7$.

**Step 5: Interpret.** Over many rolls, the average result approaches $3.5$. This confirms the entry prediction.

#### Faded Example: a game with unequal prizes

**Problem.** A game costs nothing to play. You spin a wheel with four equal sections. Two sections pay $\$1$, one pays $\$2$, and one pays $\$5$. Let $W$ be your winnings in dollars. Find $E(W)$.

The first steps are done; you finish.

1. **Values of $W$:** $1,\ 2,\ 5$.
2. **Probabilities:** $\ P(W=1)=\tfrac24=\tfrac12,\ \ P(W=2)=\tfrac14,\ \ P(W=5)=\tfrac14$. Check: $\tfrac12+\tfrac14+\tfrac14 = 1$ ✓
3. **Weighted sum:** $E(W) = 1\cdot\tfrac12 + 2\cdot\tfrac14 + 5\cdot\tfrac14 = \ ?$

> [!question] Finish Step 3  
> Compute $E(W)$ and say what it means in words.
>
> > [!check]- Answer & Why
> >
> > $$
> > E(W) = \tfrac12 + \tfrac24 + \tfrac54 = \tfrac24 + \tfrac24 + \tfrac54 = \tfrac{9}{4} = 2.25.
> > $$
> >
> > We used a **common denominator** of $4$ to add the fractions. In words: if you played this game a very large number of times, your winnings would average about $\$2.25$ per spin. Notice that $\$2.25$ is not a prize on the wheel; no single spin ever pays that amount. That is perfectly fine, because $E(W)$ describes the long-run average, not any one spin.

#### Misconception Repair

**Misconception 1: "The expected value is the most likely outcome."**

*Refutation by counterexample.* Use the wheel. The most likely prize is $\$1$ (probability $\tfrac12$), but $E(W) = 2.25$. The most likely value is called the *mode*; it answers a different question. The expected value is pulled upward by the rarer, larger prize of $\$5$, because the weighted sum gives big values influence even when they are less likely.

**Misconception 2: "The expected value must be a possible outcome."**

*Refutation by counterexample.* For the fair die, $E(Y) = 3.5$, but no roll can give $3.5$. The name "expected" is historical and misleading: you should *not* expect to see $3.5$ on any roll. Read $E$ as "long-run average," not "prediction of one trial."

> [!question] Check Your Repair  
> A random variable $Z$ equals $0$ with probability $0.9$ and $100$ with probability $0.1$. Compute $E(Z)$. Is $E(Z)$ the most likely value? Is it even a possible value?
>
> > [!check]- Answer & Why  
> > $E(Z) = 0(0.9) + 100(0.1) = 10$. The most likely value is $0$, not $10$, and $10$ is not a possible value of $Z$ at all. Both misconceptions fail at once: the rare large value drags the average up to $10$, a number that never actually occurs.

---

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In your own words, explain *why* the expected value formula multiplies each value by its probability instead of simply averaging the values $x_1, \ldots, x_n$ with equal weight.
>
> > [!check]- Answer & Why  
> > In a long run of $N$ trials, the value $x_i$ appears about $p_i N$ times. The total of all results is therefore about $\sum x_i (p_i N)$, and dividing by $N$ gives $\sum x_i p_i$. The probabilities act as weights because values that occur more often should count more in the average. An equal-weight average of the values would be correct only when every value is equally likely (as with the fair die, where every $p_i = \tfrac16$ and the two methods agree). For the wheel, an equal-weight average of $1, 2, 5$ would be $\tfrac83 \approx 2.67$, which is wrong because it ignores that $\$1$ comes up twice as often as $\$2$ or $\$5$.

> [!question] Novel Application  
> A quiz has one multiple-choice question with 4 options. You guess randomly. Scoring: $+3$ points for a correct answer, $-1$ point for a wrong one. Let $S$ be your score.  
> (a) List the values of $S$ and their probabilities.  
> (b) Find $E(S)$.  
> (c) Does a random guess help or hurt you in the long run? Is $E(S)$ a score you could actually get?
>
> > [!check]- Answer & Why  
> > (a) $S = 3$ with probability $\tfrac14$ (one correct option out of four); $S = -1$ with probability $\tfrac34$. The probabilities sum to $1$ ✓.  
> > (b) $E(S) = 3\cdot\tfrac14 + (-1)\cdot\tfrac34 = \tfrac34 - \tfrac34 = 0$.  
> > (c) On average, guessing neither helps nor hurts: the long-run average score is $0$. Here $0$ happens not to be a possible score on one question (only $3$ or $-1$ occur), which again shows that $E(S)$ need not be an achievable outcome. Using the sign rules is essential: forgetting the negative sign on the wrong-answer value would give $\tfrac{3}{4}+\tfrac34 = 1.5$, a wrong conclusion.

---

### Retention Anchors

**Core primitives**

- A **random variable** is a function that assigns a number to each outcome of a random process.
- Its probabilities $P(X = x_i)$ must be non-negative and sum to $1$.
- The **expected value** is $E(X) = \sum_{i=1}^{n} x_i\, p_i$, a sum of value × probability.

**Causal edges**

- Probabilities act as *weights* because, over $N$ trials, value $x_i$ occurs about $p_i N$ times, so its share of the total is proportional to $p_i$.
- Therefore $E(X)$ is the number the long-run average approaches.
- Rare but large values pull $E(X)$ toward them, which is why $E(X)$ can differ from the most likely value.

**Boundary conditions**

- $E(X)$ is **not** the most likely outcome and **need not** be a possible outcome (die: $3.5$; wheel: $2.25$).
- It describes the average over many repetitions, not what to expect on a single trial.
- It equals the ordinary equal-weight average *only* when all values are equally likely.
- Always check that the probabilities sum to $1$ before computing.

**Spiral links**

- *Function* (ch11.it01): the random variable is literally a function, with outcomes as inputs and numbers as outputs.
- *Sigma notation* (ch15.it02): $E(X)=\sum x_i p_i$ is a sum with index $i$ running over the possible values.
