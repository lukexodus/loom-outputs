## Probability from Counting

### Advance Organizer

You can already describe what *might* happen (sets and events) and count how many ways it can happen (the multiplication principle, permutations, combinations). This unit joins the two to answer a new question: **how much of the total possibility does an event take up?**

```mermaid
flowchart LR
    A["Sets and events:<br/>what can happen"] --> C["Probability:<br/>what share of it"]
    B["Counting:<br/>how many ways"] --> C
    D["Fractions:<br/>common denominators"] --> C
```

**Quick refreshers**

- **Combinations:** $\binom{n}{k}=\dfrac{n!}{k!\,(n-k)!}$ counts the ways to choose $k$ items from $n$ when order does not matter.
- **Percent:** a percent is a multiplier out of 100, so $25\% = \frac{25}{100} = \frac14 = 0.25$.

**Words used throughout**

| Term | Meaning | Die example |
| --- | --- | --- |
| Experiment | An action with an uncertain result | Roll a die once |
| Outcome | One complete result | Rolling a 4 |
| Sample space $S$ | The set of all outcomes | $\{1,2,3,4,5,6\}$ |
| Event | A subset of $S$ | "Even" $=\{2,4,6\}$ |
| $n(A)$ | The number of outcomes in $A$ | $n(\text{Even})=3$ |
| Fair | Assumed to have no preference among its sides | Each face is on equal footing |

> [!question] Entry Prediction  
> Write down both answers before reading on.
>
> 1. Two fair coins are flipped. A friend says: "There are three results (no heads, one head, two heads), so each has probability $\frac13$." What do **you** think the probability of exactly one head is?
> 2. A fair coin has just landed heads four times in a row. On the next flip, is tails more likely than heads?

> [!check]- Answer & Why
>
> 1. It is $\frac12$. Label the coins first and second. The outcomes are HH, HT, TH, TT. Two of these four have exactly one head, so the probability is $\frac24=\frac12$. "One head" can happen in two ways, while "two heads" can happen in only one.
> 2. No. The five-flip sequences HHHHH and HHHHT are each one of $2^5=32$ equally likely sequences. The run of heads gives the T ending no extra weight.
>
> If either answer surprised you, the sections below show where the intuition goes wrong.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one fair die

You win if the roll is even. The die is a symmetric cube, so no face has a reason to come up more than another. Split one whole unit of "certainty" into six equal shares:

| Outcome | 1 | 2 | 3 | 4 | 5 | 6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Share | $\frac16$ | $\frac16$ | $\frac16$ | $\frac16$ | $\frac16$ | $\frac16$ | $1$ |
| Even? |  | ✓ |  | ✓ |  | ✓ |  |

Winning collects three shares: $\frac16+\frac16+\frac16=\frac36=\frac12$.

#### Representational: two events at once

Let $A$ be "even" and $B$ be "greater than 3".

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 240" width="100%" style="max-width:420px" role="img">  
<title>Venn diagram of the events even and greater than 3 on one die (svg_diagram)</title>  
<rect x="10" y="10" width="380" height="220" fill="none" stroke="currentColor" stroke-width="1.5" />  
<circle cx="160" cy="125" r="75" fill="`#3b82f6`" fill-opacity="0.18" stroke="`#3b82f6`" stroke-width="2" />  
<circle cx="240" cy="125" r="75" fill="`#f59e0b`" fill-opacity="0.18" stroke="`#f59e0b`" stroke-width="2" />  
<g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
<text x="373" y="30">S</text>  
<text x="120" y="38">A: even</text>  
<text x="280" y="38">B: greater than 3</text>  
<text x="120" y="130">2</text>  
<text x="200" y="115">4</text>  
<text x="200" y="148">6</text>  
<text x="280" y="130">5</text>  
<text x="45" y="70">1</text>  
<text x="45" y="200">3</text>  
</g>  
</svg>

Read three facts from the picture:

- **Not $A$** is everything outside the left circle: $\{1,3,5\}$.
- **$A$ and $B$**, written $A\cap B$, is the overlap: $\{4,6\}$.
- **$A$ or $B$** (one or both), written $A\cup B$, is everything inside either circle: $\{2,4,5,6\}$.

Adding $n(A)+n(B)=3+3=6$ counts 4 and 6 **twice**. The true count is $6-2=4$.

#### Abstract: the invariant rules

Write $P(A)$ for "the probability of event $A$". A **probability model** gives each outcome a share (also called a **weight**) that is zero or more, with all weights totaling $1$. $P(A)$ is the total weight of the outcomes in $A$.

**1. Equally likely model.** If $S$ is finite, nonempty, and every outcome has the same weight, each weight is $\frac{1}{n(S)}$, so

$$
P(A)=\frac{n(A)}{n(S)}
$$

**2. Complement rule.** The **complement** $A^c$ is the event "not $A$".

$$
P(A^c)=1-P(A)
$$

**3. Addition rule.**

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

If $A$ and $B$ share no outcomes (they are called **disjoint**), then $P(A\cap B)=0$ and the rule becomes $P(A)+P(B)$.

#### Worked Example 1: "or" with a deck of cards

A standard deck has 52 cards: 4 suits (hearts, diamonds, clubs, spades) of 13 cards each, with one king per suit. One card is drawn from a well-shuffled deck. Find $P(\text{heart or king})$.

| Line | Reason |
| --- | --- |
| $n(S)=52$ | Shuffling puts every card on equal footing, so count cards. |
| $P(H)=\frac{13}{52}$ | There are 13 hearts. |
| $P(K)=\frac{4}{52}$ | There are 4 kings. |
| $P(H\cap K)=\frac{1}{52}$ | The king of hearts is in both events. |
| $P(H\cup K)=\frac{13}{52}+\frac{4}{52}-\frac{1}{52}$ | Addition rule: remove the second count of that card. |
| $=\frac{16}{52}=\frac{4}{13}$ | Same denominator, so add numerators, then reduce by 4. |
| $0\le\frac{4}{13}\le 1$ | Range check passes. |

#### Worked Example 2: "at least one" with combinations

A bag holds 3 red and 4 blue marbles. Two are taken at once, with every pair equally likely. Find $P(\text{at least one red})$.

| Line | Reason |
| --- | --- |
| $n(S)=\binom72=21$ | Order does not matter. Treat all 7 marbles as distinct objects. |
| Opposite of "at least one red" is "no red" | These two events split $S$ with no overlap. |
| $n(\text{no red})=\binom42=6$ | Both marbles must come from the 4 blue ones. |
| $P(\text{no red})=\frac{6}{21}$ | Equally likely model. |
| $P(\text{at least one red})=1-\frac{6}{21}$ | Complement rule. |
| $=\frac{15}{21}=\frac57$ | $1=\frac{21}{21}$, subtract, then reduce by 3. |

**Check by direct count:** one red and one blue gives $3\cdot4=12$ pairs, and two reds gives $\binom32=3$ pairs. Then $\frac{12+3}{21}=\frac{15}{21}$ ✓. The three cases also total 1: $\frac{6}{21}+\frac{12}{21}+\frac{3}{21}=1$.

> [!question] Faded Example: you supply the missing steps  
> One card is picked at random from cards numbered 1 to 30, each equally likely. Find the probability that the number is divisible by 2 or by 3, and then the probability that it is divisible by neither.
>
| Line | Your reason or value |
| --- | --- |
| $n(S)=30$ | One outcome per card |
| $n(A)=\;?$ (divisible by 2) | ? |
| $n(B)=\;?$ (divisible by 3) | ? |
| $n(A\cap B)=\;?$ | Which single number must divide these? |
| $P(A\cup B)=\;?$ | ? |
| $P(\text{neither})=\;?$ | ? |

> [!check]- Answer & Why
>
> - $n(A)=15$, because every second number is even.
> - $n(B)=10$, because every third number is a multiple of 3.
> - $n(A\cap B)=5$. A number divisible by both 2 and 3 is divisible by their least common multiple, 6. These are 6, 12, 18, 24, 30.
> - $P(A\cup B)=\frac{15}{30}+\frac{10}{30}-\frac{5}{30}=\frac{20}{30}=\frac23$. The multiples of 6 were counted twice, so one copy is removed.
> - $P(\text{neither})=1-\frac23=\frac13$. "Neither" is the complement of "at least one of them".

---

### First-Principles Mechanism & Misconceptions

#### Why the rules must be true

**Range $[0,1]$.** An event is a subset of $S$, so $0\le n(A)\le n(S)$. Dividing all three parts by the positive number $n(S)$ preserves the order:

$$
0\le P(A)\le 1
$$

An empty event has probability $0$. The whole sample space has probability $\dfrac{n(S)}{n(S)}=1$.

**Complement.** Every outcome is in exactly one of $A$ or $A^c$.

$$
n(A)+n(A^c)=n(S)
$$

$$
P(A)+P(A^c)=1 \quad\text{(divide every term by } n(S))
$$

$$
P(A^c)=1-P(A)\quad\text{(subtract } P(A) \text{ from both sides)}
$$

**Addition.** Cut $A\cup B$ into three pieces that do not overlap: $x$ outcomes only in $A$, $z$ in both, and $y$ only in $B$.

$$
n(A)+n(B)=(x+z)+(y+z)=(x+y+z)+z=n(A\cup B)+n(A\cap B)
$$

Subtract $n(A\cap B)$ from both sides, then divide by $n(S)$. The subtraction in the rule is simply the repair for double counting.

**Boundary condition.** The formula $\frac{n(A)}{n(S)}$ needs equal weights. The complement and addition rules do not, because adding weights over non-overlapping pieces works whether or not the weights match.

#### Misconception 1: "Outcomes are equally likely by default"

**Predict.** Two fair dice are rolled and added. The possible sums are 2 through 12. Is each sum's probability $\frac1{11}$?

**Refute.** List the 36 ordered pairs, which *are* on equal footing. Each cell shows the sum.

| First \ Second | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | 2 | 3 | 4 | 5 | 6 | **7** |
| **2** | 3 | 4 | 5 | 6 | **7** | 8 |
| **3** | 4 | 5 | 6 | **7** | 8 | 9 |
| **4** | 5 | 6 | **7** | 8 | 9 | 10 |
| **5** | 6 | **7** | 8 | 9 | 10 | 11 |
| **6** | **7** | 8 | 9 | 10 | 11 | 12 |

A sum of 7 fills six cells, so $P(7)=\frac{6}{36}=\frac16$. A sum of 2 fills one cell, so $P(2)=\frac1{36}$.

**Repair.** Writing a list of results does not make them equally likely. Ask: *what symmetry makes these outcomes interchangeable?* If there is none, break them into finer outcomes that do have it, or use weights supplied by the problem. "It either rains or it does not" lists two outcomes but gives no reason for each to be $\frac12$.

#### Misconception 2: "After a run of heads, tails is due"

**Predict.** After HHH, which is more likely to complete four flips: HHHH or HHHT?

**Refute.** A fair coin flipped four times has $2^4=16$ equally likely sequences. HHHH is one of them and HHHT is one of them:

$$
P(\text{HHHH})=\frac1{16}=P(\text{HHHT})
$$

**Where the illusion comes from.** People compare "four heads" with "three heads and one tail **in any order**".

| Event | Sequences | Probability |
| --- | --- | --- |
| All four heads | HHHH | $\frac1{16}$ |
| Exactly three heads, any order | HHHT, HHTH, HTHH, THHH | $\frac4{16}$ |
| The specific order HHHT | HHHT | $\frac1{16}$ |

Once HHH has happened, HHTH, HTHH, and THHH can no longer occur. Only HHHH and HHHT remain, and they started with equal weight.

**Repair.** The coin has no mechanism for storing its past. A long run does not need to be "paid back". It can simply be diluted: start with 10 heads, and suppose the next 1000 flips split exactly 500 and 500. The fraction of heads is then $\frac{510}{1010}\approx 0.505$, close to one half without any extra tails. (This split is an illustration, not a guarantee.)

#### Choosing a method

```mermaid
flowchart TD
    S["List the sample space"] --> Q{"Reason for equal weights?"}
    Q -->|Yes| E["Use favorable count over total count"]
    Q -->|No| F["Find finer symmetric outcomes<br/>or use stated weights"]
    E --> W{"How is the event worded?"}
    F --> W
    W -->|"not, or at least one"| C["Complement rule"]
    W -->|"A or B"| A["Addition rule:<br/>check the overlap"]
    W -->|"one plain condition"| D["Total its weights directly"]
    C --> K["Check: result lies from 0 to 1,<br/>all outcome weights total 1"]
    A --> K
    D --> K
```

---

### Contrasting Cases

|  | Case 1: disjoint "or" | Case 2: overlapping "or" | Non-example: unequal spinner |
| --- | --- | --- | --- |
| Setup | Fair die: even or 5 | Fair die: even or greater than 3 | Spinner: half red, quarter blue, quarter green |
| Equal weights? | Yes | Yes | **No** across the three colors |
| Overlap | None | $\{4,6\}$ | Not the issue here |
| Correct work | $\frac36+\frac16=\frac46=\frac23$ | $\frac36+\frac36-\frac26=\frac46=\frac23$ | $P(\text{red})=\frac12$ from the sector size |
| Tempting error | Inventing an overlap to subtract | $\frac36+\frac36=1$ | $P(\text{red})=\frac13$ because there are 3 colors |

**A warning about the range check.** In Case 2, the wrong answer $1$ lies inside $[0,1]$, yet the roll of 1 shows the event is not certain. For "even or greater than 1", the same mistake gives $\frac36+\frac56=\frac86$, which is visibly impossible. A value outside $[0,1]$ **proves** an error. A value inside it does **not** prove you are right.

---

### Exit Check (Unassisted Production)

Close the sections above and write your reasoning for each.

> [!question] 1. Mechanism recall  
> Explain why the addition rule subtracts $P(A\cap B)$, and why the complement rule starts from $1$.

> [!check]- Answer & Why  
> $P(A)+P(B)$ includes the weight of every shared outcome twice, once for $A$ and once for $B$. Subtracting $P(A\cap B)$ leaves it counted once.
>
> $A$ and $A^c$ do not overlap and together make up all of $S$. The total weight of $S$ is $1$, so $P(A)+P(A^c)=1$.

> [!question] 2. Discrimination  
> Judge each claim and give a reason.
>
> - (a) "A bag has 9 red marbles and 1 blue. There are two colors, so $P(\text{blue})=\frac12$."
> - (b) "A fair coin gave five heads, so HHHHHT is more likely than HHHHHH."
> - (c) "$P(A)=0.7$ and $P(B)=0.6$, so $P(A\cup B)=1.3$."

> [!check]- Answer & Why
>
> - (a) False. The symmetry is among the 10 marbles, not the 2 color names, so $P(\text{blue})=\frac1{10}$.
> - (b) False. Each is one of $2^6=64$ equally likely sequences, so each has probability $\frac1{64}$.
> - (c) False. A probability cannot exceed $1$. The events must overlap: $P(A\cap B)=1.3-P(A\cup B)$, and since $P(A\cup B)\le1$, the overlap is at least $0.3$.

> [!question] 3. Novel transfer  
> A 4-digit code is chosen so that all codes from 0000 to 9999 are equally likely. Find the probability that at least one digit is repeated.

> [!check]- Answer & Why  
> The opposite event, "all digits different", is easier to count than every possible pattern of repeats.
>
> - $n(S)=10^4=10000$, by the multiplication principle.
> - $n(\text{all different})=10\cdot9\cdot8\cdot7=5040$, a permutation because order matters.
> - $P(\text{repeat})=1-\frac{5040}{10000}=\frac{4960}{10000}=0.496$.
>
> The result lies in $[0,1]$, and $0.504+0.496=1$.

> [!question] 4. Rearrange and solve  
> A bag has 6 red marbles and some blue ones. One marble is drawn, each equally likely, and $P(\text{red})=\frac25$. How many blue marbles are there?

> [!check]- Answer & Why  
> Let $b$ be the number of blue marbles.
>
| Line | Reason |
| --- | --- |
| $\frac{6}{6+b}=\frac25$ | Equally likely model |
| $30=2(6+b)$ | Multiply both sides by $5(6+b)$, which is nonzero since $b\ge0$ |
| $30=12+2b$ | Distribution |
| $b=9$ | Subtract 12, then divide by 2 |
>
> Check: $\frac{6}{15}=\frac25$ ✓. The answer is a nonnegative whole number, as a marble count must be.

> [!question] 5. Spiral link: sets and fractions  
> For a randomly chosen student, $P(\text{chess})=\frac13$, $P(\text{music})=\frac14$, and $P(\text{both})=\frac16$. Find $P(\text{neither})$. Also find the probabilities of the four non-overlapping regions and check their total.

> [!check]- Answer & Why  
> Use twelfths as the shared unit.
>
> - $P(\text{chess or music})=\frac4{12}+\frac3{12}-\frac2{12}=\frac5{12}$
> - $P(\text{neither})=1-\frac5{12}=\frac7{12}$, since "neither" is the complement of the union.
> - Chess only: $\frac4{12}-\frac2{12}=\frac2{12}$
> - Music only: $\frac3{12}-\frac2{12}=\frac1{12}$
> - Total: $\frac2{12}+\frac2{12}+\frac1{12}+\frac7{12}=\frac{12}{12}=1$ ✓
>
> The four regions cover the sample space with no overlap, so they must total $1$.

---

### Retention Anchors

**Primitives**

- A probability model: outcome weights that are zero or more and total $1$.
- Event probability: the total weight of the outcomes in the event.
- Equally likely model: $P(A)=\dfrac{n(A)}{n(S)}$, only when symmetry or a stated assumption justifies equal weights.
- Complement: $P(A^c)=1-P(A)$.
- Addition: $P(A\cup B)=P(A)+P(B)-P(A\cap B)$.

**Causal edges**

- Event is a subset of $S$ → its probability lies in $[0,1]$.
- $A$ and $A^c$ split $S$ → their probabilities total $1$.
- Overlap is counted twice → subtract it once.
- "At least one" → try the complement, "none".

**Refuted misconceptions**

- ✗ "Listed outcomes are automatically equally likely." → Find the symmetry first.
- ✗ "Tails is due after heads." → HHHH and HHHT carry the same weight.
- ✗ "An answer between 0 and 1 must be right." → The range check catches only some errors.
