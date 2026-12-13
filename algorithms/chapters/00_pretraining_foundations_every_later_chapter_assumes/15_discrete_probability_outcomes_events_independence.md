## Discrete probability: outcomes, events, independence

### Advance Organizer

So far this chapter has given you logic, proof, sums, and recursion. It has not yet given you a precise way to talk about *uncertainty*: shuffling a list, picking something at random, or reasoning about many possible situations at once. Later chapters need that language.

Probability is bookkeeping in three moves:

1. **List** everything that could happen.
2. **Count** the possibilities, without listing them one by one when there are too many.
3. **Measure** the share that belongs to the part you care about.

A fourth idea tells you when two uncertain things do not influence each other, so their chances can be multiplied.

"Discrete" means every possible result can be written down as a separate item in a finite list. Everything in this unit is finite.

Defaults used throughout: a "coin" or "die" is *fair* (every face is equally likely) unless stated otherwise.

> [!question] Entry Prediction  
> You flip a fair coin twice. Commit to answers before reading on:  
> (a) What is the chance of getting **two heads**?  
> (b) What is the chance of getting **one head and one tail** (in either order)?  
> A friend says: "There are three kinds of results: two heads, one of each, two tails. So each has chance 1/3." Do you agree?

> [!check]- Answer & Why  
> (a) $1/4$. (b) $1/2$. The friend is wrong. "One of each" is not a single result: it happens in two different ways, head-then-tail and tail-then-head. Listing results at the finest level of detail gives four results, HH, HT, TH, TT, and "one of each" owns two of them. The rest of this unit explains why the four-item list is the right one.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: flip a coin twice and write down what can happen

Record each flip in order as H or T. The complete record is a pair such as HT, meaning "first flip heads, second flip tails". An **outcome** is one complete, specific result of the experiment. Exactly one outcome happens each time. The **sample space** is the *set* of all possible outcomes (this is the set idea from ch00.it03):

$$
S = \{HH,\ HT,\ TH,\ TT\}
$$

Each outcome is a *sequence* of length 2 (the sequence idea from the same unit), so the sample space is a set of sequences.

HT and TH are different outcomes because the order of the flips is part of the record. Each flip is a separate act, and the coin has no way of "merging" them.

#### Representational: the same space as a tree

```mermaid
graph TD
  S["Start"] -->|"1/2"| H1["Flip 1: H"]
  S -->|"1/2"| T1["Flip 1: T"]
  H1 -->|"1/2"| HH["HH"]
  H1 -->|"1/2"| HT["HT"]
  T1 -->|"1/2"| TH["TH"]
  T1 -->|"1/2"| TT["TT"]
```

Read the tree left to right. Each path from Start to a leaf is one outcome. The first flip splits the picture in two, and each branch splits again, so there are $2 \times 2 = 4$ leaves.

#### Abstract: counting without listing

Listing works for 2 flips. For 10 flips there are 1024 outcomes, which is too many to list. The tree shape gives a shortcut.

**Product rule.** Suppose an outcome is built in $k$ steps. Step 1 can be done in $n_1$ ways. Then, *whatever you chose*, step 2 can be done in $n_2$ ways, and so on. The total number of outcomes is

$$
n_1 \cdot n_2 \cdots n_k.
$$

*Why:* each of the $n_1$ branches at the first step splits into the same number $n_2$ of sub-branches, and so on. Repeated equal splitting is repeated multiplication.

- 10 flips: $2^{10} = 1024$ outcomes.
- 3 shirts and 4 pairs of pants: $3 \cdot 4 = 12$ outfits.
- Binary strings of length 3: $2 \cdot 2 \cdot 2 = 2^3 = 8$ (the powers-of-two link).

**Arrangements and $n!$.** Put $n$ *distinct* items in a row. The first spot has $n$ choices, the second has $n-1$ (one item is used), then $n-2$, down to 1:

$$
n! = n \cdot (n-1) \cdots 2 \cdot 1.
$$

Three books can be shelved in $3! = 6$ orders. The *number* of choices shrinks at each step, but it does not depend on *which* item you picked earlier, so the product rule still applies. By convention $0! = 1$, since there is exactly one way to arrange nothing.

### Event and probability: measuring a share

An **event** is any set of outcomes you care about, that is, a subset of $S$. "Both flips match" is the event $\{HH, TT\}$. An event *happens* when the outcome that occurred is one of its members.

The same event can be described with *and* and *or*. "A and B" means the outcomes in both sets (written $A \cap B$). "A or B" means the outcomes in at least one.

**Probability when all outcomes are equally likely:**

$$
P(E) = \frac{\text{number of outcomes in } E}{\text{number of outcomes in } S} = \frac{|E|}{|S|}.
$$

*Why:* the total chance is 1, and it is split into equal slices, one per outcome. An event owns $|E|$ slices out of $|S|$.

The condition "all outcomes equally likely" is essential. The general rule, which always works, gives each outcome $\omega$ a weight $P(\omega) \ge 0$ with all weights adding to 1:

$$
\sum_{\omega \in S} P(\omega) = 1, \qquad P(E) = \sum_{\omega \in E} P(\omega).
$$

The sigma here is the sigma you know from summation notation. The index runs over the *members of a set* instead of over numbers from 1 to $n$: add one term per outcome in the set. When every weight is $1/|S|$, the general rule collapses to $|E|/|S|$.

#### Worked example: exactly two heads in three flips

**Step 1: sample space size.** Three flips with 2 options each gives $2 \cdot 2 \cdot 2 = 8$ equally likely outcomes. They are equally likely because the coin is fair and each flip is a separate act.

**Step 2: collect the event.** Exactly two heads means the single tail sits in position 1, 2, or 3:

$$
E = \{THH,\ HTH,\ HHT\}, \quad |E| = 3.
$$

*Why list rather than guess:* writing the tail's position makes sure none are missed or double-counted.

**Step 3: ratio.** $P(E) = 3/8$.

> [!question] Faded Example 1 (steps 2 to 3 are yours)  
> Roll two dice, one red and one blue. An outcome is a pair (red face, blue face).  
> Step 1 (done for you): $|S| = 6 \cdot 6 = 36$, all equally likely.  
> Step 2: list every outcome where the two faces add to 7.  
> Step 3: compute the probability.

> [!check]- Answer & Why  
> Step 2: $(1,6),(2,5),(3,4),(4,3),(5,2),(6,1)$, so 6 outcomes. Notice that (1,6) and (6,1) are different outcomes because the dice are different. Step 3: $6/36 = 1/6$. Counting pairs, not totals, matters: the totals 2 through 12 are *not* equally likely (total 2 has one pair, total 7 has six).

> [!question] Faded Example 2 (all steps are yours)  
> Three distinct books are shuffled so every order is equally likely. What is the probability they end up in alphabetical order?

> [!check]- Answer & Why  
> $|S| = 3! = 6$ orders, all equally likely by the shuffling assumption. Exactly one order is alphabetical, so $|E| = 1$ and $P = 1/6$. The product rule for arrangements gave the denominator, so no listing was needed.

### Independence: when probabilities multiply

> [!question] Predict first  
> Flip a coin and roll a die. Let A = "coin shows heads" and B = "die shows 6". Does knowing the coin landed heads make a six more likely, less likely, or the same?

> [!check]- Answer & Why  
> The same. The coin and die are separate physical acts, so neither can push on the other. The computation below confirms this.

#### The computation

The sample space has $2 \cdot 6 = 12$ equally likely outcomes, from H1 through T6.

- $P(A) = 6/12 = 1/2$.
- $P(B) = 2/12 = 1/6$ (outcomes H6 and T6).
- "A and B" is just $\{H6\}$, so $P(A \text{ and } B) = 1/12$.

Notice that $\tfrac12 \cdot \tfrac16 = \tfrac1{12}$. Equivalently: among the 6 outcomes where the coin is heads, 1 has a six, which is $1/6$, the same share as in all of $S$. Learning A changed nothing about B.

**Definition.** Events A and B are **independent** when

$$
P(A \text{ and } B) = P(A) \cdot P(B).
$$

Compare **mutually exclusive**: A and B share no outcomes, so they can never both happen. These are different properties. Independence is about multiplication of chances, while exclusiveness is about an empty overlap.

### First-Principles Mechanism & Misconceptions

#### Why each rule holds

- **Favorable over total** holds because the total chance 1 is cut into equal slices, one per outcome, and an event owns some of them.
- **Product rule** holds because a tree splits every branch the same number of ways.
- **Independence multiplies** because "A and B" means taking a fraction $P(B)$ *of* the fraction $P(A)$. A fraction of a fraction is a product. This works only when restricting to A leaves B's share unchanged, which is exactly what independence says.

**Boundaries.**

- Favorable over total fails if outcomes are not equally likely.
- The product rule for counting needs the *number* of options at each step to be fixed.
- Multiplying probabilities needs independence. Without it, the product is simply the wrong number.

#### Misconception 1: "Outcomes are always equally likely"

> [!question] Predict, then check  
> A weighted coin lands heads with probability $0.7$. You flip it twice. Someone computes $P(HH) = 1/4$ because "there are four outcomes". What is wrong, and what is the right value?

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** the sample space still has four outcomes, but they carry different weights. Heads is more likely, so HH carries more than a quarter.  
> **Repair:** before using $|E|/|S|$, ask for a *reason* the outcomes are equally likely (a symmetry such as a fair coin, fair die, or perfect shuffle). If there is none, use the weights. Here the flips are independent, so $P(HH) = 0.7 \cdot 0.7 = 0.49$. The four weights are $0.49,\ 0.21,\ 0.21,\ 0.09$, and they sum to 1 as they must.  
> A second trap: if you list results as "0, 1, or 2 heads" for a fair coin, those three results are *not* equally likely ($1/4, 1/2, 1/4$). Fix this by listing outcomes at the finest level of detail, as the opening prediction showed.

#### Misconception 2: "Independent events cannot both happen"

> [!question] Predict, then check  
> In the coin-and-die example, A (heads) and B (six) were independent. Can both happen on the same trial?

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** yes. H6 is an outcome in both events, and $P(A \text{ and } B) = 1/12 > 0$.  
> **Repair:** the confusion is with *mutually exclusive*. If two events with positive probability cannot both happen, then learning that one happened tells you the other did not. That is strong dependence, the opposite of independence. So independence means "no influence", and exclusiveness means "total, negative influence".

### Contrasting Cases

| # | Experiment | Event A | Event B | $P(A)$ | $P(B)$ | $P(A\text{ and }B)$ | $P(A)P(B)$ | Independent? | Can both happen? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Coin + die | heads | six | $1/2$ | $1/6$ | $1/12$ | $1/12$ | Yes | Yes |
| 2 | Two fair flips | first is H | second is H | $1/2$ | $1/2$ | $1/4$ | $1/4$ | Yes | Yes |
| 3 | Two fair flips | first is H | first is T | $1/2$ | $1/2$ | $0$ | $1/4$ | **No** | **No** |
| 4 | Two fair flips | at least one H | both flips match | $3/4$ | $1/2$ | $1/4$ | $3/8$ | **No** | Yes |
| 5 | Two flips, $P(H)=0.7$ | first is H | second is H | $0.7$ | $0.7$ | $0.49$ | $0.49$ | Yes | Yes |

What the table shows:

- **Case 3** is the exclusive non-example: exclusive implies dependent here.
- **Case 4** is dependent yet overlapping. Dependence does not require exclusiveness. Check it: "at least one H" is $\{HH,HT,TH\}$, "match" is $\{HH,TT\}$, and the overlap is $\{HH\}$.
- **Case 5** is independent without equal likelihood. Independence and equal likelihood are separate questions.

**Counting contrast.** Three-digit codes from the digits 0 to 9:

| Rule | Step options | Total |
| --- | --- | --- |
| Repeats allowed | $10 \cdot 10 \cdot 10$ | $1000$ |
| No repeats | $10 \cdot 9 \cdot 8$ | $720$ |

In the second row the number of options shrinks, but it is 9 no matter which digit came first, so the product rule applies.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why the number of ways to shelve 5 distinct books is $5!$, and why the product rule applies even though the available choices shrink.

> [!check]- Answer & Why  
> The first spot has 5 choices, the second 4, then 3, 2, 1, giving $5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120$. The product rule needs the *number* of options at each step to be the same no matter what was chosen earlier. Whichever book you place first, 4 remain for the second spot. Only the identity of the remaining books changes, not their count.

> [!question] 2. Discrimination  
> Roll one fair die. Let A = "the result is even" and B = "the result is at most 2". Are A and B mutually exclusive? Are they independent? Decide by computation.

> [!check]- Answer & Why  
> $A = \{2,4,6\}$, $B = \{1,2\}$. They share the outcome 2, so they are *not* exclusive. $P(A) = 1/2$, $P(B) = 1/3$, $P(A \text{ and } B) = 1/6 = \tfrac12 \cdot \tfrac13$, so they *are* independent. This shows independence can occur inside a single experiment and is checked by arithmetic, not by intuition about "physical separation".

> [!question] 3. Novel transfer  
> A 4-bit binary string is chosen so that all strings are equally likely. What is the probability that it is a palindrome (reads the same forwards and backwards)?

> [!check]- Answer & Why  
> $|S| = 2^4 = 16$. A palindrome is determined by its first two bits, since bit 4 must equal bit 1 and bit 3 must equal bit 2. By the product rule there are $2 \cdot 2 \cdot 1 \cdot 1 = 4$ palindromes. So $P = 4/16 = 1/4$. No listing was needed, only the product rule with forced choices counted as 1.

> [!question] 4. Spiral link (sets, sequences, sigma)  
> Use the weighted coin with $P(H) = 0.7$, flipped twice. Each outcome is a length-2 sequence. Write $P(\text{at least one head})$ as $\sum_{\omega \in E} P(\omega)$ for the right set $E$, then evaluate it. Check by a second route using "not".

> [!check]- Answer & Why  
> $E = \{HH, HT, TH\}$ with weights $0.49,\ 0.21,\ 0.21$, so $P(E) = 0.49 + 0.21 + 0.21 = 0.91$. Second route: the only outcome *not* in $E$ is TT, with weight $0.09$. Since all weights sum to 1, $P(E) = 1 - 0.09 = 0.91$. The two routes agree because "in $E$" and "not in $E$" together cover $S$ exactly once.

### Retention Anchors

- **Primitives:** outcome (one complete specific result), sample space (set of all outcomes), event (a subset of the sample space), probability (the share of total chance an event owns).
- **Counting edges:** equal splitting at every step leads to the product rule $n_1 \cdots n_k$. Placing distinct items in a row leads to $n!$.
- **Measuring edge:** equally likely outcomes lead to $P(E) = |E|/|S|$. Otherwise use weights: $P(E) = \sum_{\omega \in E} P(\omega)$, and all weights sum to 1.
- **Independence edge:** B's share is unchanged inside A, so $P(A \text{ and } B) = P(A)P(B)$. A fraction of a fraction is a product.
- **Refuted:** outcomes are *not* always equally likely, so check for a reason before dividing. Independent events *can* both happen. Exclusive events with positive probability are dependent.
- **Habit:** list outcomes at the finest level (HT and TH are different), then count.
