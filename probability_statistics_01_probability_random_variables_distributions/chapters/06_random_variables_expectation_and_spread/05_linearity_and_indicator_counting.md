## Linearity and Indicator Counting

### Advance Organizer

**Where you are.** You can find $E[X]$ from the chances of each value, and $E[g(X)]$ for a transformed value. This unit finds the expectation of a **sum**.

**Problem solved.** Some counts have many tangled parts, so listing every value and its chance is painful. You will learn to split such a count into yes/no pieces and add.

**Quick refreshers**

- **Selections:** $\binom{n}{2} = n(n-1)/2$ counts unordered pairs of $n$ things.
- **Birthday experiment:** you found the chance of *at least one* match by counting the complement, "no match".
- **Does knowing B change A?** If $P(A \mid B) \ne P(A)$, events $A$ and $B$ are dependent.
- **Transformed values:** $E[g(X)]$ is the probability-weighted average of $g(x)$, and it need not equal $g(E[X])$.

**Words for this unit.** A **hash table** is a row of numbered **slots**. A rule called a **hash function** picks a slot for each item, called a **key**. A **colliding pair** is two keys in the same slot.

> [!question] Entry Prediction  
> Put 23 keys into 365 slots, each key equally likely to get any slot.
>
> 1. Is the average number of colliding pairs closest to 0.05, 0.7 or 11?
> 2. The pairs share keys, so their collisions can be linked. Can you still add the pairs' chances: yes, no, or only approximately?
>
> Commit to both answers and one reason.

> [!check]- Answer & Why  
> **About 0.7, and yes, exactly.** One particular pair collides with chance only $1/365$, but there are 253 pairs. Adding works because an average of a sum can be regrouped into a sum of averages, whether or not the parts are linked. The table below shows why.

### Concrete-to-Abstract Model

#### Concrete: 3 keys, 2 slots

Call the slots A and B. **Assumption:** all $2^3 = 8$ assignments are equally likely. The outcome `AAB` means keys 1 and 2 are in A and key 3 is in B.

For each pair, write 1 if it collides and 0 if not. Let $N$ be the number of colliding pairs.

| Outcome | Pair 1,2 | Pair 1,3 | Pair 2,3 | $N$ |
| --- | --- | --- | --- | --- |
| AAA | 1 | 1 | 1 | 3 |
| AAB | 1 | 0 | 0 | 1 |
| ABA | 0 | 1 | 0 | 1 |
| ABB | 0 | 0 | 1 | 1 |
| BAA | 0 | 0 | 1 | 1 |
| BAB | 0 | 1 | 0 | 1 |
| BBA | 1 | 0 | 0 | 1 |
| BBB | 1 | 1 | 1 | 3 |
| **Column total** | **4** | **4** | **4** | **12** |

- **Across first:** add each row to get $N$, then average: $12/8 = 1.5$.
- **Down first:** each column gives a chance of $4/8$, and $4/8 + 4/8 + 4/8 = 1.5$.

Both routes add the same 1s in a different order.

These columns **are linked**. Normally $P(\text{2,3 collide}) = 1/2$. But if pairs 1,2 and 1,3 both collide, all three keys share a slot, so pair 2,3 collides with chance 1. The three events are dependent, and the addition still worked.

#### Representational: indicator variables

An **indicator variable** $I_A$ is a random variable that is **1 if event $A$ happens, else 0**. Each pair column above is one.

Its expectation is the chance of its event:

$$
E[I_A] = 1 \cdot P(A) + 0 \cdot (1 - P(A)) = P(A)
$$

**Counting by summing indicators** means writing a count as one indicator per thing that could be counted:

$$
N = I_{12} + I_{13} + I_{23}
$$

```mermaid
flowchart TD
    O["One outcome: AAB"] --> A["I12 = 1"]
    O --> B["I13 = 0"]
    O --> C["I23 = 0"]
    A --> N["Count in this outcome: N = 1"]
    B --> N
    C --> N
    A -. "average over all 8 outcomes" .-> PA["P(1,2 collide) = 1/2"]
    B -. "average over all 8 outcomes" .-> PB["P(1,3 collide) = 1/2"]
    C -. "average over all 8 outcomes" .-> PC["P(2,3 collide) = 1/2"]
    PA --> E["E[N] = 3/2"]
    PB --> E
    PC --> E
```

#### Abstract: linearity of expectation

First, one bridge. You know $E[X] = \sum_x x \, P(X = x)$. Each $P(X = x)$ is a sum of outcome weights. So you may instead visit every outcome, written $\omega$, and add "value times weight":

$$
E[X] = \sum_{\omega} X(\omega) \, P(\omega)
$$

Now take two random variables from the **same experiment**:

$$
E[X + Y] = \sum_{\omega} \big(X(\omega) + Y(\omega)\big) P(\omega) = \sum_{\omega} X(\omega) P(\omega) + \sum_{\omega} Y(\omega) P(\omega) = E[X] + E[Y]
$$

The only moves were multiplying out and reordering an addition. Nothing asked whether knowing $X$ changes the chances for $Y$.

**Linearity of expectation**, the invariant:

$$
E[X_1 + X_2 + \dots + X_n] = E[X_1] + E[X_2] + \dots + E[X_n]
$$

Source check: the MIT course text by Lehman, Leighton and Meyer states that this needs no independence ([section 18.5](https://eng.libretexts.org/Bookshelves/Computer_Science/Programming_and_Computation_Fundamentals/Mathematics_for_Computer_Science_(Lehman_Leighton_and_Meyer)/04%3A_Probability/18%3A_Random_Variables/18.05%3A__Linearity_of_Expectation)). [eng.libretexts.org](https://eng.libretexts.org/Bookshelves/Computer_Science/Programming_and_Computation_Fundamentals/Mathematics_for_Computer_Science_(Lehman_Leighton_and_Meyer)/04%3A_Probability/18%3A_Random_Variables/18.05%3A__Linearity_of_Expectation)

Together with your rescaling rule, this gives $E[aX + bY + c] = aE[X] + bE[Y] + c$ for fixed numbers $a$, $b$, $c$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: 23 keys, 365 slots

**1. State the model.** All $365^{23}$ assignments are equally likely. *Why:* every chance below depends on this. A real hash function follows a fixed rule, so treating its choices as random is an assumption about the keys and the function.

**2. Say what is counted.** Count colliding **pairs**. *Why:* three keys in one slot make 3 pairs, so "pairs" and "crowded slots" are different counts.

**3. Make one indicator per pair.** There are $\binom{23}{2} = 253$. *Why:* every possible colliding pair gets exactly one column, listed before any key is placed.

**4. Solve one pair alone.** Two keys have $365^2$ equally likely placements, and 365 of them match:

$$
P(\text{this pair collides}) = \frac{365}{365^2} = \frac{1}{365}
$$

*Why the other 21 keys drop out:* they do not affect whether these two match.

**5. Add.**

$$
E[N] = \frac{253}{365} \approx 0.693
$$

In general, $n$ keys and $m$ slots under this model give $E[N] = \binom{n}{2} / m$.

**6. Check by simulation.**

```python
import random

def one_trial(n_keys, n_slots):
    slots = []
    for key in range(n_keys):
        slots.append(random.randrange(n_slots))   # pick slot 0 .. n_slots-1
    pairs = 0
    for i in range(n_keys):
        for j in range(i + 1, n_keys):            # each pair exactly once
            if slots[i] == slots[j]:
                pairs += 1                        # this pair's indicator is 1
    return pairs

random.seed(1)
trials = 100_000
total_pairs = 0
trials_with_a_collision = 0
for t in range(trials):
    pairs = one_trial(23, 365)
    total_pairs += pairs
    if pairs > 0:
        trials_with_a_collision += 1

print("average colliding pairs:", total_pairs / trials)
print("share with at least one:", trials_with_a_collision / trials)
```

Output on Python 3.12.3:

```
average colliding pairs: 0.69241
share with at least one: 0.50708
```

Another Python version might give slightly different digits. The average is close to 0.693 because it equals each count times its relative frequency, added up, and relative frequencies settle as trials accumulate.

**Read the two lines carefully.** $E[N] \approx 0.693$ is an average **count**. $P(N \ge 1) \approx 0.507$ is the birthday **chance**. A trial with 3 pairs adds 3 to the first but only 1 to the second. With 100 keys, $E[N] = 4950/365 \approx 13.6$, which clearly is not a probability.

#### Faded example: shuffled keycards

Four people put their keycards in a box. Each draws one without replacement, and all $4! = 24$ orders are equally likely. Let $M$ be the number who get their own card.

Given: $I_k = 1$ if person $k$ gets their own card, so $M = I_1 + I_2 + I_3 + I_4$.

> [!question] Your steps
>
> 1. Find $P(I_1 = 1)$ by counting orders.
> 2. Are the four events independent? Give a conditional probability as evidence.
> 3. Find $E[M]$.

> [!check]- Answer & Why
>
> 1. Fix person 1's own card. The other three can be arranged in $3! = 6$ ways, so the chance is $6/24 = 1/4$. By symmetry, this holds for each person.
> 2. **No.** If persons 1, 2 and 3 get their own cards, only person 4's card remains. So $P(I_4 = 1 \mid \text{first three match}) = 1$, not $1/4$.
> 3. $E[M] = 4 \times 1/4 = 1$. Linearity uses each person's own chance and needs nothing about the links.
>
> **Full count check:** 9 orders have 0 matches, 8 have 1, 6 have 2 and 1 has 4. So $E[M] = (0 + 8 + 12 + 4)/24 = 1$.

#### Misconception repair

Flip one fair coin. Let $X$ indicate heads and $Y$ indicate tails.

| Outcome | Weight | $X$ | $Y$ | $X+Y$ | $XY$ |
| --- | --- | --- | --- | --- | --- |
| Heads | 0.5 | 1 | 0 | 1 | 0 |
| Tails | 0.5 | 0 | 1 | 1 | 0 |

**Wrong idea 1: "Expectations add only under independence."** Here, learning $X = 1$ drops the chance of $Y = 1$ from 0.5 to 0. Yet $E[X+Y] = 1 = 0.5 + 0.5$.

**Wrong idea 2: "$E[XY]$ always equals $E[X] \times E[Y]$."** $XY$ is always 0, so $E[XY] = 0$. But $E[X] \times E[Y] = 0.25$.

**Why products differ.** $\sum X(\omega) Y(\omega) P(\omega)$ cannot be split into one sum for $X$ and another for $Y$. For indicators, $I_A \times I_B$ is 1 only when both events happen, so

$$
E[I_A I_B] = P(A \text{ and } B)
$$

This equals $P(A) \times P(B)$ exactly when $A$ and $B$ are independent. It can be true, but you must check it.

#### Where the shortcut works and breaks

| You want | Combine separate expectations? |
| --- | --- |
| Sum or difference of finitely many variables | Yes, linked or not |
| Fixed multiples and added constants | Yes |
| Product $E[XY]$ | Not in general |
| Ratio $E[X/Y]$ | Not in general |
| Square $E[X^2]$ | Not in general |

Assumptions can still matter **inside** each term. Linearity needs no independence to add the chances, but finding a particular chance may need it. Sums with endlessly many terms, or a random number of terms, need extra conditions not covered here.

### Exit Check (Production & Transfer)

> [!question] Answer unaided, on paper
>
> 1. **Explain:** why does $E[X+Y] = E[X] + E[Y]$ not require independence?
> 2. **New application:** 3 keys go into 4 slots. Each key is equally likely to get any slot, and the keys are placed independently. Find the expected number of **empty slots**. Say where independence is used.
> 3. **Defend:** a bag holds 2 red and 2 blue balls. Draw two without replacement. Let $X$ indicate "first is red" and $Y$ indicate "second is red". Find $E[X+Y]$ and $E[XY]$. Compare $E[XY]$ with $E[X] \times E[Y]$.

> [!check]- Answer & Why  
> **1.** Expectation is a weighted sum over outcomes. Within each outcome, $X+Y$ is ordinary addition, so the big sum can be regrouped into one sum for $X$ and one for $Y$. No step multiplies probabilities or conditions one variable on the other.
>
> **2.** Make one indicator per **slot**. A given slot is empty when all three keys miss it:
>
> $$
> P(\text{slot empty}) = \left(\tfrac{3}{4}\right)^3 = \tfrac{27}{64}
> $$
>
>
>
> $$
> E[\text{empty slots}] = 4 \times \tfrac{27}{64} = \tfrac{27}{16} \approx 1.69
> $$
>
> Independence of the **keys** justifies multiplying $3/4$ three times. Adding the four slots uses no independence. The slot events are in fact dependent, since all four cannot be empty.
>
> **3.** $P(X=1) = 1/2$. For the second draw, add both paths: $\tfrac12 \cdot \tfrac13 + \tfrac12 \cdot \tfrac23 = \tfrac12$. So $E[X+Y] = 1$.
>
> $E[XY] = P(\text{both red}) = \tfrac12 \cdot \tfrac13 = \tfrac16$, while $E[X] \times E[Y] = \tfrac14$. They differ because drawing a red ball first lowers the chance of red second from $1/2$ to $1/3$.

### Retention Anchors

**Core primitives**

- **Indicator:** 1 if it happens, else 0, with $E[I_A] = P(A)$.
- **Counting:** count = sum of indicators.
- **Linearity:** expectation of a sum = sum of expectations.

**Causal edges**

- Expectation is a weighted sum, so additions can be regrouped.
- Regrouping never uses a link between variables, so independence is not needed.
- Each indicator's expectation is a probability, so an expected count is a sum of probabilities.

**Recipe:** name the things that could be counted → give each an indicator → find each chance under a stated model → add.

**Boundary conditions**

- Do not carry the shortcut over to products.
- An expected count is not the chance of at least one.
- Change the model and the individual chances may change.
