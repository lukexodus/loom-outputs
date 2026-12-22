## Does Knowing B Change A?

### Advance Organizer

You can already **filter, then recount**: to find $P(A \mid B)$, keep only the outcomes where $B$ happened, then find the share of those where $A$ happens. You can also **multiply along the branches**: $P(A \text{ and } B) = P(B) \times P(A \mid B)$.

This unit asks one question about that filtering step: **did it change anything?**

```mermaid
flowchart LR
    C["Count outcomes"] --> F["Filter, then recount"]
    F --> M["Multiply along branches"]
    M --> I["HERE: did the filter change the share?"]
    I --> N["Next: many independent trials"]
```

The answer matters because "these two things don't affect each other" is easy to say and often left unchecked. Here you learn to check it.

> [!question] Entry Prediction  
> Roll two fair dice, a first and a second. For each pair, you are told that $B$ happened. Does the chance of $A$ stay the same? Write yes or no for each before reading on.
>
> 1. $A$ = "sum is 7", $B$ = "first die is 3"
> 2. $A$ = "sum is 6", $B$ = "first die is 3"
> 3. $A$ = "sum is 7", $B$ = "sum is 11"

> [!check]- Answer & Why
>
> 1. **Yes.** The chance is $1/6$ both before and after, even though the sum is built from the first die.
> 2. **No.** It moves from $5/36$ to $1/6$.
> 3. **No.** It drops from $1/6$ to $0$, because one roll cannot have both sums.
>
> If you answered from how connected the descriptions *sound*, you probably missed the first one. The rest of the unit replaces that instinct with a count.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a fully worked count

**Is "sum is 7" affected by learning "first die is 3"?**

**Step 1: State the model.** There are 36 ordered pairs (first, second), each with weight $1/36$. *Why:* every later number depends on these weights. "Fair dice, neither one steering the other" is the assumption being made.

**Step 2: Find the share of $A$ with no information.** The sum-7 pairs are (1,6), (2,5), (3,4), (4,3), (5,2), (6,1), so $P(A) = 6/36 = 1/6$. *Why:* this is the starting value, or base rate, to compare against.

**Step 3: Filter to $B$, then recount.** The first die is 3 in (3,1) through (3,6), which is 6 pairs. Only (3,4) sums to 7, so $P(A \mid B) = 1/6$. *Why:* learning $B$ throws away the other 30 pairs.

**Step 4: Compare.** $1/6 = 1/6$. Learning $B$ did not move the chance of $A$.

Now run the same steps for $C$ = "sum is 6". The starting share is $P(C) = 5/36$. Inside the first-die-3 row, only (3,3) works, so $P(C \mid B) = 1/6 = 6/36$. The chance moved.

#### Representational: see why

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" role="img" aria-label="(svg_diagram) Two dice grids comparing sum 7 and sum 6 inside the first-die-3 row" style="max-width:100%;height:auto">  
<title>(svg_diagram) Sum 7 meets every row once; sum 6 skips row 6</title>  
<rect x="0" y="0" width="520" height="300" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`">  
<text x="130" y="18" text-anchor="middle" font-weight="bold">A: sum is 7 (svg_diagram)</text>  
<text x="390" y="18" text-anchor="middle" font-weight="bold">C: sum is 6</text>  
<text x="130" y="36" text-anchor="middle">columns: second die</text>  
<text x="390" y="36" text-anchor="middle">columns: second die</text>  
<rect x="40" y="120" width="180" height="30" fill="`#bcd7f5`" />  
<rect x="300" y="120" width="180" height="30" fill="`#bcd7f5`" />  
<g fill="`#f2a13a`">  
<rect x="190" y="60" width="30" height="30" /><rect x="160" y="90" width="30" height="30" /><rect x="130" y="120" width="30" height="30" /><rect x="100" y="150" width="30" height="30" /><rect x="70" y="180" width="30" height="30" /><rect x="40" y="210" width="30" height="30" />  
<rect x="420" y="60" width="30" height="30" /><rect x="390" y="90" width="30" height="30" /><rect x="360" y="120" width="30" height="30" /><rect x="330" y="150" width="30" height="30" /><rect x="300" y="180" width="30" height="30" />  
</g>  
<path d="M40 60H220M40 90H220M40 120H220M40 150H220M40 180H220M40 210H220M40 240H220M40 60V240M70 60V240M100 60V240M130 60V240M160 60V240M190 60V240M220 60V240M300 60H480M300 90H480M300 120H480M300 150H480M300 180H480M300 210H480M300 240H480M300 60V240M330 60V240M360 60V240M390 60V240M420 60V240M450 60V240M480 60V240" stroke="`#666666`" stroke-width="1" fill="none" />  
<g text-anchor="middle">  
<text x="55" y="54">1</text><text x="85" y="54">2</text><text x="115" y="54">3</text><text x="145" y="54">4</text><text x="175" y="54">5</text><text x="205" y="54">6</text>  
<text x="315" y="54">1</text><text x="345" y="54">2</text><text x="375" y="54">3</text><text x="405" y="54">4</text><text x="435" y="54">5</text><text x="465" y="54">6</text>  
<text x="28" y="79">1</text><text x="28" y="109">2</text><text x="28" y="139">3</text><text x="28" y="169">4</text><text x="28" y="199">5</text><text x="28" y="229">6</text>  
<text x="288" y="79">1</text><text x="288" y="109">2</text><text x="288" y="139">3</text><text x="288" y="169">4</text><text x="288" y="199">5</text><text x="288" y="229">6</text>  
<text x="130" y="262">Rows: first die. Blue row: B.</text>  
<text x="390" y="262">Row 6 has no orange cell.</text>  
<text x="130" y="282">Row share 1/6 = grid share 6/36</text>  
<text x="390" y="282">Row share 1/6, grid share 5/36</text>  
</g>  
</g>  
</svg>

Sum 7 appears **exactly once in every row**, so whichever first die you learn, the share is still $1/6$. Sum 6 misses row 6, because a first die of 6 leaves no way to reach 6. Learning "first die is 3" rules out that dead row, so the chance rises.

#### Abstract: the rule

Two events are **independent** when learning that one happened leaves the probability of the other unchanged:

$$
P(A \mid B) = P(A) \qquad \text{(needs } P(B) > 0)
$$

Otherwise they are **dependent**.

Substitute this into the multiplication rule, $P(A \text{ and } B) = P(B) \times P(A \mid B)$, and you get the **product test**:

$$
P(A \text{ and } B) = P(A) \times P(B)
$$

For sum 7: $\tfrac{1}{36} = \tfrac{1}{6} \times \tfrac{1}{6}$, so they are independent. For sum 6: $\tfrac{1}{36} \ne \tfrac{5}{36} \times \tfrac{1}{6} = \tfrac{5}{216}$, so they are dependent.

#### Faded example: you fill the gaps

> [!question] Faded Step 1  
> $A$ = "sum is even", $B$ = "first die is even". The model is two fair dice.
>
> - $P(A) = 18/36$ (given)
> - $P(B) = $ ____
> - $P(A \text{ and } B)$: the first die is even, so for an even sum the second must be ____. That gives ____ pairs out of 36.
> - Product $P(A) \times P(B) = $ ____
> - Verdict: ____

> [!check]- Answer & Why  
> $P(B) = 1/2$. The second die must be even, giving $3 \times 3 = 9$ pairs, so $P(A \text{ and } B) = 1/4$. The product is $1/2 \times 1/2 = 1/4$. **Independent.**
>
> *Why:* whether the first die is even or odd, exactly half the second-die faces make the sum even.

> [!question] Faded Step 2  
> Change only $A$, to "**product** is even" (the two dice multiplied). Do the whole test yourself.

> [!check]- Answer & Why  
> The product is odd only when both dice are odd (9 pairs), so $P(A) = 27/36 = 3/4$. If the first die is even, the product is certainly even, so $P(A \mid B) = 1$. Since $1 \ne 3/4$, they are **dependent**.
>
> *Why:* one even factor settles the matter, so learning $B$ tells you everything about $A$.

---

### First-Principles Mechanism & Misconceptions

#### Why the test works

Picture the unit square. Split its width into "$B$" and "not $B$". Inside each column, shade the fraction where $A$ happens.

- **Independent:** the shading in the $B$ column reaches the same height as the shading across the whole square. The overlap is then a plain rectangle of width $P(B)$ and height $P(A)$.
- **Dependent:** the $B$ column is shaded higher or lower than the overall share.

The product test also treats $A$ and $B$ identically. So if both have positive probability and $P(A \mid B) = P(A)$, then $P(B \mid A) = P(B)$ too.

This does **not** say $P(A \mid B) = P(B \mid A)$. Each direction returns to its own starting value, and those two values can differ.

#### Misconception 1: "They can't both happen, so they're independent"

**Predict:** One fair die. $A$ = "roll is even", $B$ = "roll is odd". The two share no outcome. Independent?

**Refute:** $P(A) = 1/2$, but $P(A \mid B) = 0$. Learning $B$ changes the chance of $A$ as much as it possibly can here.

**Repair:** **Mutually exclusive** means the events never happen together: $P(A \text{ and } B) = 0$. **Independent** means the overlap has one particular size: $P(A) \times P(B)$. If both events have positive probability, that product is above zero, so exclusive events must be dependent.

*Boundary:* if one event has probability 0, both sides of the product test are 0. Such a pair can be exclusive and pass the test.

#### Misconception 2: "The descriptions are unrelated, so the events are independent"

**Predict:** Pick one of 40 students, each equally likely. Is "takes the bus" independent of "wears glasses"?

|  | Bus | No bus | Total |
| --- | --- | --- | --- |
| Glasses | 12 | 4 | 16 |
| No glasses | 8 | 16 | 24 |
| Total | 20 | 20 | 40 |

**Refute:** $P(\text{bus}) = 20/40 = 0.50$, but $P(\text{bus} \mid \text{glasses}) = 12/16 = 0.75$. In this group, they are dependent.

**Repair:** words and stories can suggest an assumption, but the counts or weights decide whether it holds in the model. Dependence also does not say that glasses *cause* bus riding. It only says that knowing one changes the share of the other.

#### Boundary: simulated counts are not proof

This script estimates the two dice comparisons:

```python
import random

random.seed(2026)
N = 36000
count_B = count_A = count_AB = count_C = count_CB = 0

for trial in range(N):
    d1 = random.randint(1, 6)
    d2 = random.randint(1, 6)
    B = (d1 == 3)
    A = (d1 + d2 == 7)
    C = (d1 + d2 == 6)
    if B:
        count_B += 1
    if A:
        count_A += 1
    if C:
        count_C += 1
    if A and B:
        count_AB += 1
    if C and B:
        count_CB += 1

print("sum 7:", count_A / N, "given first=3:", count_AB / count_B)
print("sum 6:", count_C / N, "given first=3:", count_CB / count_B)
```

Expect the two sum-7 numbers to be close to each other, both near $0.167$. Expect the sum-6 numbers to sit apart, near $0.139$ and $0.167$. Run it, then change the seed and watch the digits move.

Two limits apply:

1. **The script builds in the dice assumption.** It draws `d2` without looking at `d1`. It cannot tell you whether two physical dice behave that way.
2. **A small gap proves nothing exact.** Independent events usually show a small nonzero gap by chance, and slightly dependent events can show an equally small one.

For the second limit, imagine 1,000 equally likely tickets: 500 have property $A$, 500 have property $B$, and 251 have both. Then $P(A \mid B) = 0.502$ while $P(A) = 0.5$. The events are **dependent**, but a simulation of 1,000 draws typically wobbles by more than that gap.

#### How to defend an independence claim

1. **Name the model:** the outcomes and their weights.
2. **Compute both sides** of the test exactly, if the model allows it.
3. **State the scope:** "independent in this model". If you only have samples, say "the counts show little or no gap", and say what you are assuming.

---

### Contrasting Cases

All four cases use one six-sided die and $A$ = "roll is even". The loaded die has weight $2/7$ on face 6 and $1/7$ on each other face.

| Case | $B$ | $P(A)$ | $P(A \mid B)$ | $P(A \text{ and } B)$ | $P(A) \times P(B)$ | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Fair die | more than 4 | $1/2$ | $1/2$ | $1/6$ | $1/6$ | Independent |
| Fair die | more than 3 | $1/2$ | $2/3$ | $1/3$ | $1/4$ | Dependent, overlapping |
| Fair die | roll is odd | $1/2$ | $0$ | $0$ | $1/4$ | Dependent, exclusive |
| Loaded die | more than 4 | $4/7$ | $2/3$ | $2/7 = 14/49$ | $12/49$ | Dependent |

- **Rows 1 and 2:** moving the cutoff by one face destroys independence.
- **Row 3:** this is the non-example. Exclusive events sit at an extreme of dependence.
- **Rows 1 and 4:** the event descriptions are identical and only the weights differ. Independence belongs to **events inside a model**, not to the sentences describing them.

```mermaid
flowchart TD
    M["Write the model: outcomes and weights"] --> K["Find P(A), P(B), P(A and B)"]
    K --> T{"Is P(A and B) exactly P(A) × P(B)?"}
    T -->|Yes| I["Independent in this model"]
    T -->|No| D{"Is P(A and B) zero?"}
    D -->|Yes| X["Dependent and exclusive"]
    D -->|No| O["Dependent and overlapping"]
```

---

### Exit Check (Unassisted Production)

Close the sections above. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Starting from the multiplication rule, show why independence gives the product test. Which form of the definition cannot be used when $P(B) = 0$, and why?

> [!check]- Answer & Why  
> $P(A \text{ and } B) = P(B) \times P(A \mid B)$. Independence says $P(A \mid B) = P(A)$, so substituting gives $P(A) \times P(B)$.
>
> The conditional form cannot be used when $P(B) = 0$: filtering to $B$ leaves nothing to take a share of. The product form is still defined and reads $0 = 0$.

> [!question] 2. Discrimination  
> Two fair dice. Classify each pair as independent, dependent and exclusive, or dependent and overlapping.
>
> - (a) "doubles" (both dice match) and "sum is 7"
> - (b) "doubles" and "sum is 8"
> - (c) "doubles" and "first die is 5"

> [!check]- Answer & Why
>
> - **(a) Dependent and exclusive.** Doubles always give an even sum, so the overlap is 0, while the product is $1/6 \times 1/6 > 0$.
> - **(b) Dependent and overlapping.** Sum 8 has 5 pairs and only (4,4) is a double. $1/36 = 6/216$, but $(6/36) \times (5/36) = 5/216$. Close is not equal.
> - **(c) Independent.** Only (5,5) is in both, and $1/36 = 1/6 \times 1/6$. Every first-die value has exactly one matching partner.

> [!question] 3. Build your own  
> Using one fair die, invent an exclusive-yet-dependent pair other than even and odd. Prove both properties with numbers.

> [!check]- Answer & Why  
> One example: $A$ = "roll is 1", $B$ = "roll is 6". No face is both, so $P(A \text{ and } B) = 0$, which makes them exclusive. But $P(A) \times P(B) = 1/36 \ne 0$, which makes them dependent.
>
> Any answer works if the events share no face **and** each contains at least one face. An empty event would pass the product test.

> [!question] 4. Novel transfer: an exact test  
> You pick one of 500 recorded orders, each equally likely. 100 were late, 150 were express, and 30 were both.
>
> - (a) Is "late" independent of "express"?
> - (b) One more order, late and express, is added. Test again.
> - (c) Does (a) show that lateness and express shipping are independent for future orders?

> [!check]- Answer & Why
>
> - **(a) Independent.** $P(\text{late} \mid \text{express}) = 30/150 = 0.2$ and $P(\text{late}) = 100/500 = 0.2$.
> - **(b) Dependent.** $31/151 \approx 0.2053$, while $101/501 \approx 0.2016$. The exact test asks for equality, and one record broke it. The dependence is very weak, but it is not zero.
> - **(c) No.** It is exact only for the model "pick one of these 500 records". Extending it to future orders is a new assumption that needs its own defense.

> [!question] 5. Reading simulated counts  
> In 1,000 simulated trials from a model you cannot inspect, $A$ occurred 300 times, $B$ 400 times, and both 128 times. What can you conclude?

> [!check]- Answer & Why  
> The estimated $P(A)$ is $0.30$ and the estimated $P(A \mid B)$ is $128/400 = 0.32$. The observed gap is small. This could come from independent events plus random wobble, or from a mild real dependence. These counts alone **cannot prove** either one.
>
> More trials would narrow the wobble, but exact proof needs the model's weights.

> [!question] 6. Spiral link: NOT and OR  
> $P(A) = 0.2$ and $P(B) = 0.3$. Find $P(A \text{ or } B)$ and $P(\text{neither})$ if the events are (a) independent and (b) mutually exclusive.

> [!check]- Answer & Why  
> Use overlap correction, $P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)$, then take the complement.
>
> - **(a)** The overlap is $0.2 \times 0.3 = 0.06$, so $P(A \text{ or } B) = 0.44$ and $P(\text{neither}) = 0.56$.
> - **(b)** The overlap is $0$, so $P(A \text{ or } B) = 0.50$ and $P(\text{neither}) = 0.50$.
>
> The individual probabilities do not fix the overlap. The relationship between the events does.

---

### Retention Anchors

**Primitives**

- Independent: $P(A \mid B) = P(A)$, meaning the filter leaves the share unchanged.
- Product test: $P(A \text{ and } B) = P(A) \times P(B)$.
- Mutually exclusive: $P(A \text{ and } B) = 0$.

**Causal edges**

- Same share of $A$ inside $B$ as overall → the overlap equals the product.
- Exclusive, with both probabilities positive → learning one rules out the other → dependent.
- Change the weights → independence may appear or vanish.
- Finite samples wobble → near-equality is evidence to weigh, not proof.

**Refuted**

- ✗ "Exclusive means independent."
- ✗ "Unrelated-sounding means independent."
- ✗ "Linked-sounding means dependent."
- ✗ "The simulated numbers nearly match, so independence is proven."
