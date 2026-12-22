## Random Variables: Numbers Attached to Outcomes

### Advance Organizer

So far you have listed **outcomes** (the detailed results of an experiment), grouped them into **events** (sets of outcomes) and given events probabilities. Many questions, though, are about a *number* taken from the result: how far you move in a board game, or how many heads appeared.

This unit builds the bridge from outcomes to numbers. The next unit organizes the probabilities of those numbers.

Three refreshers:

- **Function notation:** $f(x)$ means "feed $x$ into the rule $f$ and get the result", and $x \le 4$ means "4 or anything smaller".
- **Sample space:** a list of every outcome, with no gaps or overlaps.
- **Probability model:** outcomes plus a weight (probability) for each, with the weights totalling 1.

**Running experiment.** Roll a red die and a blue die and write the outcome as (red, blue). We **assume** both dice are fair and neither affects the other, so all 36 pairs have weight $1/36$.

> [!question] Entry Prediction  
> Add the two dice. The possible sums are 2 through 12, which is 11 different numbers. What is the probability that the sum is at most 4?
>
> (A) $3/11$ (B) $6/36$ (C) $4/36$
>
> Commit to one and write down your reason.

> [!check]- Answer & Why  
> **(B), $6/36$.** The sums 2, 3 and 4 are three of the 11 numbers, but those 11 numbers are not equally likely. The equally likely things are the 36 dice pairs. Six pairs give a sum of at most 4. Choosing (A) counts *numbers* where you need to count *outcomes* with their weights.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: write a number on every outcome

Picture 36 cards, one for each dice pair. On each card, write the sum. The grid below is that stack of cards laid out.

| red \ blue | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | **2** | **3** | **4** | 5 | 6 | 7 |
| **2** | **3** | **4** | 5 | 6 | 7 | 8 |
| **3** | **4** | 5 | 6 | 7 | 8 | 9 |
| **4** | 5 | 6 | 7 | 8 | 9 | 10 |
| **5** | 6 | 7 | 8 | 9 | 10 | 11 |
| **6** | 7 | 8 | 9 | 10 | 11 | 12 |

Now keep the same 36 outcomes but write a different number: the **larger** of the two dice (for a double, use the shared number).

| red \ blue | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | **1** | **2** | **3** | **4** | 5 | 6 |
| **2** | **2** | **2** | **3** | **4** | 5 | 6 |
| **3** | **3** | **3** | **3** | **4** | 5 | 6 |
| **4** | **4** | **4** | **4** | **4** | 5 | 6 |
| **5** | 5 | 5 | 5 | 5 | 5 | 6 |
| **6** | 6 | 6 | 6 | 6 | 6 | 6 |

The cells are identical outcomes in both grids. Only the rule for writing the number changed. Bold marks the cells with a number at most 4.

#### Worked Example: translate "sum at most 4" back into outcomes

Call the sum rule $X$.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. State the model | 36 pairs, each $1/36$ | Probability weights sit on outcomes |
| 2. State the rule | $X(\text{red}, \text{blue}) = \text{red} + \text{blue}$ | It says which number each outcome gets |
| 3. Find qualifying values | 2, 3, 4 | "At most 4" includes 4 |
| 4. Collect outcomes | (1,1), (1,2), (2,1), (1,3), (2,2), (3,1) | An event is a set of outcomes |
| 5. Add their weights | $6 \times 1/36 = 1/6$ | The outcomes do not overlap |

For the larger-die rule, call it $Y$, the statement "$Y \le 4$" collects the whole 4-by-4 bold square: 16 outcomes, so the probability is $16/36 = 4/9$. The words "at most 4" are the same, but the rule differs, so the event differs.

#### Experiment: let the computer apply the rules

```python
import random

random.seed(1)                  # makes the run repeatable

def one_trial():
    red = random.randint(1, 6)  # whole number from 1 to 6
    blue = random.randint(1, 6)
    return (red, blue)          # the outcome

def X(outcome):                 # rule: the sum
    red, blue = outcome
    return red + blue

def Y(outcome):                 # rule: the larger die
    red, blue = outcome
    return max(red, blue)       # max picks the larger

trials = 100000
x_hits = 0
y_hits = 0
for i in range(trials):
    outcome = one_trial()
    if X(outcome) <= 4:
        x_hits += 1
    if Y(outcome) <= 4:
        y_hits += 1

print(x_hits / trials)
print(y_hits / trials)
```

> [!question] Predict before running  
> Roughly what two decimals should print? Then run the script and compare.

> [!check]- Answer & Why  
> The first should be near $6/36 \approx 0.167$ and the second near $16/36 \approx 0.444$. They will not match exactly, because a finite number of trials gives a relative frequency that wobbles around the model's probability. Notice the order in the code: first an **outcome** is produced by chance, then a fixed **rule** turns it into a number.

#### Abstract: the invariant rule

Let $S$ be the sample space and $s$ one outcome in it.

**1. A random variable** $X$ is a rule that gives *every* outcome $s$ in $S$ *exactly one* number, $X(s)$.

```mermaid
flowchart LR
    subgraph Outcomes
        A["(1,3)"]
        B["(2,2)"]
        C["(3,1)"]
        D["(2,5)"]
        E["(6,1)"]
    end
    subgraph Values["Values of X = sum"]
        F["4"]
        G["7"]
    end
    A --> F
    B --> F
    C --> F
    D --> G
    E --> G
```

Each outcome sends out one arrow. A number may receive many arrows.

**2. $\{X = x\}$ is an event.** Curly braces mean "the set of". It is the set of all outcomes that the rule sends to the number $x$:

$$
\{X = x\} = \{\text{all outcomes } s \text{ in } S \text{ with } X(s) = x\}
$$

In the diagram, you follow the arrows **backward** from $x$. Its probability is the sum of the weights of those outcomes ($\sum$ means "add them all up"):

$$
P(X = x) = \sum_{s \text{ in } \{X = x\}} \text{weight of } s
$$

The same backward lookup works for $\{X \le x\}$, $\{X > x\}$ and other conditions.

**3. The support** is the set of possible values of $X$: the numbers it can actually take with probability above 0 under the model. Here the support of the sum is $\{2, 3, \dots, 12\}$, and the support of the larger die is $\{1, 2, \dots, 6\}$.

#### Faded Example: you finish it

A bag holds two red marbles (R1, R2) and one blue marble (B). Draw two, one after the other, **without replacement**. Assume every ordered draw is equally likely. Let $N$ be the number of red marbles drawn.

- **Step 1, model (done):** R1R2, R2R1, R1B, BR1, R2B, BR2, each with weight $1/6$.
- **Step 2, rule (done):** $N(s)$ counts the red marbles in draw $s$.

> [!question] Complete steps 3–5  
> 3. Write the value of $N$ for each of the six outcomes.  
> 4. Give the support.  
> 5. List the outcomes in $\{N \le 1\}$ and find its probability.

> [!check]- Answer & Why  
> 3. R1R2 → 2, R2R1 → 2, and the other four → 1.  
> 4. The support is $\{1, 2\}$. The value 0 is impossible because there is only one blue marble, so two draws must include a red one. The support comes from the experiment, so do not assume a count starts at 0.  
> 5. $\{N \le 1\} = \{\text{R1B, BR1, R2B, BR2}\}$, with probability $4/6 = 2/3$.

---

### First-Principles Mechanism & Misconceptions

#### Why "exactly one number"?

A random variable keeps the detail you care about and drops the rest. The probabilities still live on the outcomes, so every question about $X$ must be traced back to them.

For that tracing to work, the events $\{X = x\}$ must split the sample space into separate pieces that cover all of it (a **partition**).

- An outcome with **no** number would fall in no piece, and its weight would go missing.
- An outcome with **two** numbers would fall in two pieces, and its weight would be counted twice.

#### Misconception 1: "$X$ is an unknown number to solve for"

> [!question] Predict  
> $X$ is the sum of two dice. You see $\{X = 7\}$. Does this tell you that $X$ has been solved and equals 7?

> [!check]- Refute & Repair  
> **No.** In algebra, $x + 3 = 10$ has one solution to find. Here, 6 of the 36 outcomes are sent to 7 and the other 30 are not. There is nothing to solve.
>
> **Repair:** read $\{X = 7\}$ as "the collection of outcomes that the rule sends to 7": (1,6), (2,5), (3,4), (4,3), (5,2), (6,1). The name "random variable" misleads. $X$ is a fixed rule, and the chance lies in *which outcome happens*.

#### Misconception 2: "$X$ and $x$ are the same thing"

> [!question] Predict  
> Three rolls give (2,5), (6,6) and (1,3). With $X$ as the sum, what changes from roll to roll: the rule $X$, the observed number, or both?

> [!check]- Refute & Repair  
> Only the **observed number** changes: 7, then 12, then 4. The rule "add the dice" is identical every time.
>
> **Repair:** capital $X$ is the rule. Lowercase $x$ stands for one particular number, either a value you observed or a value you are asking about. So $P(X = x)$ reads "the chance that the rule's output equals this chosen number".

#### Boundary: the rule and the probability model are separate

Suppose the blue die is rigged to **always copy** the red die. Now each double has weight $1/6$ and every other pair has weight 0.

The sum rule has not changed, but its support is now $\{2, 4, 6, 8, 10, 12\}$. Also, $P(X = 7) = 0$, and $P(X \le 4) = P\big((1,1) \text{ or } (2,2)\big) = 2/6$.

The earlier answer of $1/6$ depended on the dice not affecting each other. Here they are dependent: $P(\text{red}=1 \text{ and blue}=2) = 0$, while the product of the separate probabilities is $1/36$. Always state the model before computing.

---

### Contrasting Cases

#### A case with unequal weights

Flip a coin with $P(\text{heads}) = 0.7$ twice, assuming the flips are independent. Let $H$ be the number of heads.

| Outcome | HH | HT | TH | TT |
| --- | --- | --- | --- | --- |
| Weight | 0.49 | 0.21 | 0.21 | 0.09 |
| $H(s)$ | 2 | 1 | 1 | 0 |

The support is $\{0, 1, 2\}$. The event $\{H = 1\}$ is $\{\text{HT}, \text{TH}\}$, with probability $0.21 + 0.21 = 0.42$. Three values do **not** mean $1/3$ each.

#### Examples and non-examples

| Proposed rule | Sample space | Random variable? | Reason |
| --- | --- | --- | --- |
| Sum of the dice | 36 pairs | Yes | One number per outcome |
| Larger die | 36 pairs | Yes | Doubles are covered |
| "A number showing on one die" | 36 pairs | **No** | (2,5) could give 2 or 5 |
| Red ÷ (red − blue) | 36 pairs | **No** | Doubles require dividing by 0, so they get no number |
| "Colour of the larger die" | 36 pairs | **No** | A colour is not a number, and doubles have no larger die |
| Larger die | Sums only: 2 to 12 | **No** | Sum 6 could come from (1,5), (2,4) or (3,3), giving 5, 4 or 3 |

The last row shows that the sample space must record enough detail for the rule to work. A broken rule can often be repaired. "Red ÷ (red − blue), but 0 for doubles" is a valid random variable.

---

### Exit Check (Unassisted Production)

Close the material above and write each answer before opening its key.

> [!question] 1. Mechanism recall  
> In your own words, define a random variable and $\{X = x\}$. Why must each outcome receive exactly one number?

> [!check]- Answer & Why  
> A random variable is a rule giving each outcome exactly one number. $\{X = x\}$ is the set of outcomes given the number $x$. "Exactly one" makes these events separate pieces covering the whole sample space, so each weight is counted once: none lost and none doubled.

> [!question] 2. Discrimination  
> On the 36 dice pairs, which are random variables?  
> (a) Red minus blue  
> (b) The number 5, whatever is rolled  
> (c) "The value of the die that shows an even number"

> [!check]- Answer & Why  
> **(a) Yes.** Every pair gets one number, and negative numbers are allowed.  
> **(b) Yes.** Each outcome gets exactly one number, even though it is always the same one. Its support is $\{5\}$.  
> **(c) No.** (1,3) has no even die, and (2,4) has two different even values.

> [!question] 3. Novel transfer  
> A spinner has three equal sections labelled 1, 2 and 3. Spin it twice, with neither spin affecting the other. A game scores the **product** of the two spins.  
> Define a random variable, give its support, translate $\{X \le 4\}$ into outcomes and find its probability.

> [!check]- Answer & Why  
> There are 9 ordered outcomes, each $1/9$, because the sections are equal and the spins are independent. Define $X(a, b) = a \times b$.
>
> The support is $\{1, 2, 3, 4, 6, 9\}$. The value 5 is missing because no pair multiplies to 5.
>
> $\{X \le 4\} = \{(1,1), (1,2), (2,1), (1,3), (3,1), (2,2)\}$, so the probability is $6/9 = 2/3$. You count the pairs, not the four qualifying values 1, 2, 3 and 4.

> [!question] 4. Spiral link: inequalities and events  
> Cards numbered 1, 2, 3, 4 are shuffled. Draw two without replacement, keeping their order. Let $M$ be the **smaller** number. Give the support, then find $P(M \ge 2)$ and $P(M > 2)$.

> [!check]- Answer & Why  
> There are $4 \times 3 = 12$ equally likely ordered outcomes. The support is $\{1, 2, 3\}$, since 4 can never be the smaller of two different cards.
>
> $\{M \ge 2\}$ means both cards come from 2, 3, 4. That gives $3 \times 2 = 6$ outcomes, so the probability is $1/2$.
>
> $\{M > 2\}$ leaves only (3,4) and (4,3), so the probability is $2/12 = 1/6$. The strict sign removes every outcome with $M = 2$.

> [!question] 5. Spiral link: direction of conditioning  
> With two fair, unrelated dice and $Y$ the larger die, compare $P(Y = 6 \mid \text{red} = 6)$ with $P(\text{red} = 6 \mid Y = 6)$. Why do they differ?

> [!check]- Answer & Why  
> Given red $= 6$, the larger die must be 6, so the first probability is $6/6 = 1$.
>
> Given $Y = 6$, there are 11 outcomes, and 6 of them have red $= 6$, so the second is $6/11$.
>
> Both count the same 6 overlapping outcomes but divide by different reference wholes. The base rates differ: $P(\text{red} = 6) = 6/36$, while $P(Y = 6) = 11/36$. Swapping the direction of a condition changes the question.

---

### Retention Anchors

**Lean primitives**

- **Random variable:** a rule that gives every outcome exactly one number.
- **$\{X = x\}$:** the set of outcomes that the rule sends to $x$.
- **Support:** the set of values that can actually occur.
- **$X$ versus $x$:** the rule versus one particular number.

**Causal edges**

- Chance selects an outcome → the rule turns it into a number.
- Question about a number → collect the matching outcomes → add their weights.
- Change the rule → the event behind "$\le 4$" can change.
- Change the model → probabilities and support can change while the rule stays the same.

**Refuted misconceptions**

- "$X$ is an unknown to solve for." It is a rule applied to whichever outcome occurs.
- "$X$ and $x$ are the same." The rule stays fixed while observed numbers vary.
- "Each value is equally likely." Weights belong to outcomes, and values can collect different amounts.
