## Filter, Then Recount

### Advance Organizer

In Chapter 1 you counted favorable outcomes over total outcomes, and in Chapter 2 you gave outcomes unequal weights. This unit answers the next problem: **you learn something partial about a result. What are the chances now?**

For example, two dice have been rolled, you haven't seen them, and someone tells you the first one shows 5. Some outcomes are now impossible, so your "total" has to change. This is the old question **"Out of what?"** from the proportions unit.

Three quick refreshers:

- **Trial functions, tallies and seeds:** a simulation repeats a random trial many times and counts what happens, and a seed makes the run repeatable.
- **NOT and OR:** $P(\text{not } A) = 1 - P(A)$, and when adding for "A or B" you must not count the overlap twice.
- **Unequal outcomes:** a model is a list of outcomes with weights of zero or more that total 1.

Three new words:

- A **condition** is the thing you have learned ("the first die is 5").
- A **conditional probability** is a probability worked out after taking the condition into account.
- We write it $P(A \mid B)$ and read it "the probability of $A$ **given** $B$". The bar $\mid$ means "given". It is not a division sign.

> [!question] Entry Prediction  
> Two fair dice are rolled. Across all 36 outcomes, the chance that the sum is at least 8 is $15/36 \approx 0.42$. You now learn that **the first die shows 5**. What is the chance that the sum is at least 8?
>
> (a) $15/36$ (b) $4/36$ (c) $4/6$ (d) something else
>
> Commit to one, and say what you counted "out of".

> [!check]- Answer & Why  
> **(c), $4/6 \approx 0.67$.** Only 6 outcomes still fit the news: $(5,1)$ through $(5,6)$. Four of them have a sum of at least 8.
>
> (a) ignores what you learned. (b) counts the right 4 outcomes but still divides by all 36, including 30 that you know did not happen.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Run the experiment

The script below rolls two dice 36,000 times. It **keeps** only the rolls whose first die is 5, then recounts among those.

```python
import random

random.seed(7)

kept = 0      # rolls that pass the filter (first die is 5)
hits = 0      # kept rolls whose sum is at least 8

for trial in range(36000):
    first = random.randint(1, 6)
    second = random.randint(1, 6)
    if first == 5:                   # the filter
        kept = kept + 1
        if first + second >= 8:      # asked only of kept rolls
            hits = hits + 1

print("kept:", kept)
print("hits:", hits)
print("share among kept:", hits / kept)
print("share among all rolls:", hits / 36000)
```

> [!question] Predict the output  
> Roughly what will `kept` be? Which of the two shares will be near $0.67$?

> [!check]- Answer & Why
>
> 
>
```
kept: 6023
hits: 3955
share among kept: 0.6566495102108584
share among all rolls: 0.10986111111111112
```
>
> `kept` is near $36000 \times 1/6 = 6000$. The share **among kept** settles near $4/6$. The share among all rolls settles near $4/36 \approx 0.11$, which answers a different question: how often are *both* things true?
>
> Notice that only 6,023 trials helped answer the conditional question. The other 29,977 were thrown away.

#### Step 2: Picture the shrinking world

Rows are the first die, columns are the second, and each cell shows the sum.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 330" style="max-width:420px;width:100%;font-family:sans-serif;font-size:14px">  
<title>Two-dice grid filtered to first die 5 (svg_diagram)</title>  
<rect x="150" y="210" width="160" height="40" fill="`#f59e0b`" fill-opacity="0.4" />  
<g stroke="currentColor" stroke-opacity="0.3" fill="none">  
<path d="M70 50H310M70 90H310M70 130H310M70 170H310M70 210H310M70 250H310M70 290H310" />  
<path d="M70 50V290M110 50V290M150 50V290M190 50V290M230 50V290M270 50V290M310 50V290" />  
</g>  
<rect x="70" y="210" width="240" height="40" fill="none" stroke="currentColor" stroke-width="3" />  
<g fill="currentColor" text-anchor="middle">  
<text x="190" y="18">second die</text>  
<text x="25" y="170" transform="rotate(-90 25 170)">first die</text>  
<text x="90" y="42">1</text><text x="130" y="42">2</text><text x="170" y="42">3</text><text x="210" y="42">4</text><text x="250" y="42">5</text><text x="290" y="42">6</text>  
<text x="55" y="75">1</text><text x="55" y="115">2</text><text x="55" y="155">3</text><text x="55" y="195">4</text><text x="55" y="235">5</text><text x="55" y="275">6</text>  
<g opacity="0.35">  
<text x="90" y="75">2</text><text x="130" y="75">3</text><text x="170" y="75">4</text><text x="210" y="75">5</text><text x="250" y="75">6</text><text x="290" y="75">7</text>  
<text x="90" y="115">3</text><text x="130" y="115">4</text><text x="170" y="115">5</text><text x="210" y="115">6</text><text x="250" y="115">7</text><text x="290" y="115">8</text>  
<text x="90" y="155">4</text><text x="130" y="155">5</text><text x="170" y="155">6</text><text x="210" y="155">7</text><text x="250" y="155">8</text><text x="290" y="155">9</text>  
<text x="90" y="195">5</text><text x="130" y="195">6</text><text x="170" y="195">7</text><text x="210" y="195">8</text><text x="250" y="195">9</text><text x="290" y="195">10</text>  
<text x="90" y="275">7</text><text x="130" y="275">8</text><text x="170" y="275">9</text><text x="210" y="275">10</text><text x="250" y="275">11</text><text x="290" y="275">12</text>  
</g>  
<text x="90" y="235">6</text><text x="130" y="235">7</text><text x="170" y="235">8</text><text x="210" y="235">9</text><text x="250" y="235">10</text><text x="290" y="235">11</text>  
<text x="190" y="315">outline = kept world; shading = hits (svg_diagram)</text>  
</g>  
</svg>

**Worked example: $P(\text{sum} \ge 8 \mid \text{first die} = 5)$**

| Step | Do | Why |
| --- | --- | --- |
| 1. Name the condition | "First die is 5" | It decides which outcomes survive. |
| 2. Filter and count | 6 outcomes survive | This is the new denominator. |
| 3. Say it aloud | "Out of the **6** outcomes with first die 5…" | It stops you from reaching for 36. |
| 4. Count hits among survivors | Sums 8, 9, 10, 11 give **4** | A crossed-out outcome cannot be a hit. |
| 5. Divide | $4/6 = 2/3$ | Favorable over total, inside the smaller world. |
| 6. Cross-check | Simulation gave $0.657$ | It is close to $0.667$, as expected from random trials. |

This is **conditioning as restricting the sample space**: cross out every outcome that contradicts the condition, then measure within what is left. It relies on the assumption that all 36 ordered pairs are equally likely (fair dice).

#### Step 3: Put the counts in a table

A **two-way frequency table** sorts one collection of items by two questions at once and shows how many land in each combination. Here are the same 36 outcomes:

|  | sum ≥ 8 | sum ≤ 7 | Row total |
| --- | --- | --- | --- |
| **first die is 5** | **4** | **2** | **6** |
| first die is not 5 | 11 | 19 | 30 |
| Column total | 15 | 21 | 36 |

Conditioning on "first die is 5" means **keep that row and ignore the rest**. The row total, 6, is the denominator.

#### Step 4: The general rule

Start with the counts and divide both top and bottom by 36. The value of the fraction stays the same:

$$
\frac{4}{6} = \frac{4/36}{6/36}
$$

The top is the probability that both things happen. The bottom is the probability of the condition. So:

$$
P(A \mid B) = \frac{P(A \text{ and } B)}{P(B)}, \qquad \text{provided } P(B) > 0
$$

Here $B$ is the condition and $A$ is what you are asking about. In words: **the weight of the hits inside $B$, as a share of all the weight in $B$.**

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart TD
    S["All outcomes, total weight 1"] --> F{"Is the outcome in B?"}
    F -- "No" --> X["Cross it out"]
    F -- "Yes" --> K["Kept world, total weight P(B)"]
    K --> Z{"Is P(B) above 0?"}
    Z -- "No" --> U["Undefined: nothing to measure inside"]
    Z -- "Yes" --> H["Weight of kept outcomes also in A"]
    H --> D["Divide by P(B)"]
```

#### Why divide by $P(B)$? A worked example with weights

A loaded die (one that is not fair) has these model weights:

| Face | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Weight | 0.1 | 0.1 | 0.1 | 0.2 | 0.2 | 0.3 |

Find $P(\text{even} \mid \text{at least } 4)$.

1. **Filter:** faces 4, 5, 6 survive.
2. **New denominator:** $0.2 + 0.2 + 0.3 = 0.7$. The survivors no longer total 1.
3. **Hits among survivors:** faces 4 and 6, with weight $0.2 + 0.3 = 0.5$.
4. **Divide:** $0.5 / 0.7 = 5/7 \approx 0.71$.

Dividing by 0.7 rescales the survivors to $2/7, 2/7, 3/7$, which total 1 again. Face 6 was 1.5 times as heavy as face 4 before, and it still is. The news removes outcomes, but in this model it gives no reason to favor one survivor over another.

You cannot just count faces here: "2 out of 3" would be wrong because the faces do not have equal weights.

#### Faded examples

> [!question] Faded 1: a table  
> A shelf survey of 200 library books:
>
|  | borrowed | not borrowed | Total |
| --- | --- | --- | --- |
| **paperback** | 90 | 60 | 150 |
| **hardcover** | 20 | 30 | 50 |
| **Total** | 110 | 90 | 200 |
>
> One book is picked at random, each equally likely. Find $P(\text{borrowed} \mid \text{paperback})$.  
> Step 1 is done: the condition is "paperback". Now give the new denominator, the hits, and the answer.

> [!check]- Answer & Why  
> Out of the **150** paperbacks, **90** are borrowed: $90/150 = 0.6$. The hardcover row is crossed out. The formula agrees: $(90/200) / (150/200) = 0.45/0.75 = 0.6$.

> [!question] Faded 2: weights  
> A spinner has weights red 0.1, blue 0.2, green 0.3, yellow 0.4. You learn it did **not** land on yellow. Find the chance it landed on green. State $P(B)$ first.

> [!check]- Answer & Why  
> $P(B) = 1 - 0.4 = 0.6$ by the complement rule. The hit weight is 0.3, so the answer is $0.3/0.6 = 0.5$. As a check, the rescaled weights $1/6, 1/3, 1/2$ total 1.

#### Misconception 1: "$P(A \mid B)$ is the same as $P(A \text{ and } B)$"

> [!question] Predict  
> Someone claims $P(\text{sum} \ge 8 \mid \text{first} = 5) = 4/36$. If that were true, what would $P(\text{sum} \le 7 \mid \text{first} = 5)$ be, using the same method? What should the two add up to?

> [!check]- Refute & Repair  
> **Refute:** the same method gives $2/36$, so the two add to $6/36$. But every roll with first die 5 has a sum that is *either* at least 8 *or* at most 7, so they must add to 1.
>
> An even sharper test: $P(\text{first}=5 \mid \text{first}=5)$ must be 1, but $P(\text{first}=5 \text{ and first}=5)$ is only $1/6$.
>
> **Repair:** "and" is measured against the **whole world**. "Given" is measured against the **kept world**. The two values are equal only if $P(B) = 1$ or $P(A \text{ and } B) = 0$.

#### Misconception 2: "Conditioning on $B$ means $B$ caused $A$"

> [!question] Predict  
> Find $P(\text{first die} = 6 \mid \text{sum} \ge 10)$. Then decide: did the large sum *make* the first die come up 6?

> [!check]- Refute & Repair  
> The kept world is $(4,6), (5,5), (6,4), (5,6), (6,5), (6,6)$. Three of these six start with 6, so the answer is $3/6 = 0.5$, up from $1/6$.
>
> **Refute:** the sum is calculated *from* the dice after they land. It cannot have pushed the first die anywhere.
>
> **Repair:** "given $B$" means "among the cases where $B$ is true". It is a filter on records, and you can filter using something that happened or was calculated later. A changed probability tells you what the news lets you infer, not what caused what.

#### Where the model breaks

Ask for $P(\text{first} = 5 \mid \text{sum} = 13)$. No outcome survives, so you get $0/0$. The conditional probability is **undefined**, which is different from being zero. In a script, `hits / kept` with `kept = 0` stops with a `ZeroDivisionError`.

A simulation can also have very few survivors even when $P(B) > 0$. The estimate then rests on only those few trials and can be far from the true value.

In this unit, "given $B$" always means that the only thing you learned is that the outcome is in $B$.

### Contrasting Cases

All rows use two fair dice. Without any condition, $P(\text{sum} \ge 8) = 15/36 \approx 0.42$.

| Question | World you measure in | Hits | Result |
| --- | --- | --- | --- |
| Sum ≥ 8 **given** first die is 5 | 6 outcomes | 4 | $\approx 0.67$, goes up |
| Sum ≥ 8 **given** first die is 2 | 6 outcomes | 1, namely $(2,6)$ | $\approx 0.17$, goes down |
| Sum ≥ 8 **given** at least one die is 6 | 11 outcomes | 9 | $\approx 0.82$ |
| *Non-example:* first die is 5 **and** sum ≥ 8 | all 36 | 4 | $\approx 0.11$, no filter |
| *Boundary:* sum ≥ 8 **given** sum is 13 | 0 outcomes | none | undefined |

The "at least one 6" world has 11 outcomes, not 12, because $(6,6)$ must be counted only once.

Wording to watch: "given that", "among those who" and "of the ones that" signal a filter. A plain "both … and …" asks about the whole world.

### Exit Check (Unassisted Production)

Work each one without looking back. Say the denominator before you divide.

> [!question] 1. Mechanism recall  
> Explain in your own words why the formula divides by $P(B)$. What goes wrong if you skip that step?

> [!check]- Answer & Why  
> After learning $B$, only outcomes in $B$ remain, and their total weight is $P(B)$, not 1. Dividing by $P(B)$ rescales them to total 1 while keeping their sizes relative to each other. Without it you have $P(A \text{ and } B)$, which is still measured against the whole world.

> [!question] 2. Discrimination  
> Records of 500 commutes, one picked at random:
>
|  | late | on time | Total |
| --- | --- | --- | --- |
| **bus** | 60 | 240 | 300 |
| **bike** | 20 | 180 | 200 |
| **Total** | 80 | 420 | 500 |
>
> (a) Find the chance of "late, given bus". (b) Find the chance of "bus and late". (c) A colleague says conditioning shows that taking the bus *causes* lateness. Respond.

> [!check]- Answer & Why  
> (a) Out of **300** bus commutes, 60 were late: $0.20$.  
> (b) Out of **all 500**, 60 were both: $0.12$.  
> (c) Filtering shows that lateness is more common among bus records (0.20) than bike records (0.10). It does not show why. For instance, bus riders might live farther away.

> [!question] 3. Novel transfer  
> Cards numbered 1 to 4 are shuffled, and two are drawn **without replacement**, in order.  
> (a) Find $P(\text{first card} = 4 \mid \text{sum} \ge 5)$, and state your model assumption.  
> (b) What is $P(\text{first card} = 4 \mid \text{sum} = 9)$?

> [!check]- Answer & Why  
> (a) Assume all $4 \times 3 = 12$ ordered pairs are equally likely, which a thorough shuffle justifies. The pairs with sum at least 5 are $(1,4), (4,1), (2,3), (3,2), (2,4), (4,2), (3,4), (4,3)$: **8** survivors. Three of them start with 4, so the answer is $3/8 = 0.375$, up from $0.25$.  
> (b) The largest possible sum is $4 + 3 = 7$. $P(B) = 0$, so it is undefined.

> [!question] 4. Spiral link: equally likely counting  
> A fair coin is flipped three times. Given **at least one head**, what is the chance of **exactly two heads**? What lets you use counting here?

> [!check]- Answer & Why  
> By symmetry, all 8 sequences are equally likely. "At least one head" removes only TTT, leaving **7** (total minus the complement). HHT, HTH and THH are hits, so the answer is $3/7 \approx 0.43$, compared with $3/8$ before the news.

### Retention Anchors

**Primitives**

- **Conditioning:** cross out what contradicts the news, then recount.
- **Formula:** $P(A \mid B) = P(A \text{ and } B) / P(B)$, with $P(B) > 0$.
- **Two-way table:** conditioning on a row category keeps that row, and its total is the denominator.

**Causal edges**

- Learning $B$ → outcomes outside $B$ are removed → remaining weight is $P(B)$ → divide to restore a total of 1.
- Smaller world → the probability of $A$ may change.
- Fewer surviving trials → a less reliable simulation estimate.

**Refuted misconceptions**

- ✗ "Given" means "and". They use different reference wholes.
- ✗ "Given $B$" means $B$ caused $A$. It only says which cases you are counting.

**Habit:** before dividing, say "Out of the ___ where $B$ is true, ___ also have $A$."
