## Fat Tails and Power Laws

### Advance Organizer

You have seen that a **sum of many small independent effects** tends to make a bell-shaped pattern, and that the bell's far edges (its **tails**) vanish fast. This unit covers quantities whose tails do **not** vanish fast. It answers a question that sits inside many risk memos: *"If something twice as big as our worst case arrived, how unlikely is that really?"*

Two quick refreshers:

- **Sigma claims:** a "4-sigma" case lies 4 **standard deviations** (the standard measure of spread around the mean) away from the mean.
- **Compounding:** halving six times divides by $2^6 = 64$.

> [!question] Entry Prediction  
> Answer both, and write down your confidence in each (from 50% to 99%).
>
> **A. Heights.** Adult heights in one group follow a bell, with mean 170 cm and standard deviation 7 cm (simplified numbers). Out of 1,000,000 adults, 22,750 are at least 184 cm (2 sigma above). How many are at least 198 cm (4 sigma above): about 11,000, about 1,000, or about 30?
>
> **B. Insurance claims.** Out of 1,024 large claims, all 1,024 are at least $1 million, 512 are at least $2 million, and 256 are at least $4 million. If the pattern holds, how many are at least $64 million?

> [!check]- Answer & Why  
> **A: about 30** (32 in the model). Going twice as far above the mean made the case roughly 700 times rarer, not 2 times.
>
> **B: 16.** Each doubling of size halves the count. From $4 million to $64 million is four doublings: $256 / 2^4 = 16$.
>
> Compare your confidence with your result. A feeling of certainty is not a track record. If you were sure and wrong, that is a calibration gap worth noticing.

---

### Intuition to Formalism

#### Step 1: Two crowds (concrete)

Picture a crowd of adults. The tallest person stands a little above everyone else. Now picture a second crowd where each figure's height stands for that person's **wealth**. Most figures are tiny, and one towers over all of them.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Left: a crowd of adults of similar height, the tallest only slightly above the rest. Right: a crowd where height stands for wealth, with mostly tiny figures and one giant figure towering over everyone.](Attachments/ch06_it03_v1.jpg)
*Same number of people, very different relative scale. Illustrative, not to scale.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

In **Adult heights**, the **tallest barely stands out**. In **wealth drawn as height**, **one figure dwarfs all**.

The picture has limits. Height here stands for money, not body size. It is also far too gentle: a fortune a million times the middle one would need a figure about 1,700 km tall. And wealth can be negative (debt), while height cannot.

#### Step 2: Count the cases (representational)

A picture shows the contrast. Counting shows the rule. For each size, ask: **how many cases are at least this big?**

**Heights (bell model), out of 1,000,000 adults**

| Distance above mean | Height | People at least this tall | Times rarer than the row above |
| --- | --- | --- | --- |
| 1 sigma | 177 cm | 158,655 |  |
| 2 sigma | 184 cm | 22,750 | about 7 |
| 4 sigma | 198 cm | 32 | about 700 |
| 8 sigma | 226 cm | 0.0000000006 | about 50 billion |

Each row is **twice as far above the mean** as the one before. The penalty for doubling keeps growing, enormously.

**Claims (invented data with clean numbers), out of 1,024**

| Claim at least | $1M | $2M | $4M | $8M | $16M | $32M | $64M | $128M | $256M | $512M | $1,024M |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Number of claims | 1,024 | 512 | 256 | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Each column is **twice as large** as the one before. The penalty for doubling is always 2.

#### Step 3: The rule (abstract)

Let $N(\ge x)$ mean "the number of cases at least as big as $x$". The **power-law doubling rule** says that, above some starting size, every doubling divides the count by the same number $k$:

$$
N(\ge 2x) = \frac{N(\ge x)}{k} \qquad \text{so after } d \text{ doublings:} \qquad N(\ge 2^d x) = \frac{N(\ge x)}{k^d}
$$

It is called a **power law** because this is what you get when the count is proportional to $1/x^{a}$, a power of the size. In that case $k = 2^{a}$. The claims table has $a = 1$ and $k = 2$.

A **fat tail** is a tail where very large cases remain far more likely than a bell would allow. A power-law tail is the standard example.

#### Step 4: How much can one case hold?

**Dominance by the largest case** means a single case makes up a large part of the total. Measure it like this:

$$
\text{largest share} = \frac{\text{largest case}}{\text{total of all cases}}
$$

Compare it with an **equal share**, which is 1 divided by the number of cases.

**Worked Example 1: the largest claim's share**

1. **Split the counts into bands.** 1,024 claims are at least $1M and 512 are at least $2M, so 512 lie from $1M up to $2M. *Why:* each claim must be counted exactly once.
2. **Count each claim at the bottom of its band.** *Why:* the table does not give exact sizes. This is a simplification, so treat the result as approximate.
3. **Multiply and add.**

| Band ($M) | Claims | Band total ($M) |
| --- | --- | --- |
| 1 to under 2 | 512 | $512 \times 1 = 512$ |
| 2 to under 4 | 256 | $256 \times 2 = 512$ |
| 4 to under 8 | 128 | $128 \times 4 = 512$ |
| Each of the next seven bands, up to under 1,024 | 127 altogether | $7 \times 512 = 3{,}584$ |
| The top claim | 1 | 1,024 |
| **All** | **1,024** | **6,144** |

4. **Divide.** $1{,}024 / 6{,}144 \approx 17\%$. *Why:* this is the part of all money paid that one claim accounts for.

An equal share would be about 0.1%. One claim holds about **170 times** its equal share.

Now take 1,024 adults averaging 170 cm, with a tallest of about 193 cm. The total is 174,080 cm, and the tallest holds $193 / 174{,}080 \approx 0.11\%$. That is barely above an equal share.

---

### First-Principles Mechanism & Misconceptions

#### Why the bell's tail vanishes

To land far out in a bell, many small independent pushes must nearly all point the same way. Think of coins: 10 heads in 10 tosses has a chance of 1 in 1,024. Twenty heads in 20 tosses has a chance of about 1 in a million. Asking for twice as many pushes to agree *multiplies the rarity by itself*. So extreme cases become absurdly rare.

A fat-tailed quantity is not limited in this way. A very large case need not be many small pushes that happen to agree. One storm over a dense city can produce an enormous loss.

The key difference is a **conditional probability**: given that a case has already reached $x$, what is the chance it reaches $2x$?

| Model | Chance of doubling, having got this far |
| --- | --- |
| Bell, from 2 to 4 sigma above the mean | about 1 in 700 |
| Bell, from 4 to 8 sigma above the mean | about 1 in 50 billion |
| Claims power law, from $4M | 1 in 2 |
| Claims power law, from $512M | still 1 in 2 |

Under this power law, a claim that has already reached $512M has an even chance of reaching $1,024M. **Being huge already gives no protection against being twice as huge.**

#### What this does to a decision

An insurer holds a cash buffer. A single large claim at least as big as the buffer ruins the firm. Assume 20 independent large claims follow the pattern above, and that premiums cover everything below the buffer between claims.

```mermaid
flowchart LR
    D["Decision: size of buffer"] -->|16M| A(("Each large claim"))
    D -->|32M| B(("Each large claim"))
    A -->|"6.25%: at least 16M"| R1["Ruin, game over"]
    A -->|"93.75%: smaller"| S1["Survive, face next claim"]
    B -->|"3.125%: at least 32M"| R2["Ruin, game over"]
    B -->|"96.875%: smaller"| S2["Survive, face next claim"]
```

**Worked Example 2: does doubling the buffer make the firm safe?**

1. **Read the chance per claim.** For $16M it is $64/1{,}024 = 6.25\%$. *Why:* 64 of the 1,024 claims are that big.
2. **Require survival every time.** $0.9375^{20} \approx 28\%$. *Why:* ruin is absorbing, so one bad claim ends the game.
3. **Double the buffer.** For $32M: $0.96875^{20} \approx 53\%$.
4. **Double again.** For $64M: $(63/64)^{20} \approx 73\%$.

Even a buffer four times as large leaves about a 27% chance of ruin. Doubling the buffer only halves the risk *per claim*. A memo that assumes a bell would expect each doubling to make the risk nearly disappear.

#### Misconception: "A normal (bell) distribution fits extreme events well enough"

> [!question] Predict  
> An analyst fits a bell to the 1,024 claims, using their mean (about $6M) and standard deviation (about $39M). The data contain 4 claims of at least $256M. Roughly how many does the fitted bell expect: about 4, about 1, or far less than 1?

> [!check]- Answer & Why  
> **Far less than 1: about 0.00000005.** $256M is about 6.5 standard deviations above the mean, where a bell has almost nothing left.

**Refute.** The fitted bell fails in several places:

| Claim at least | In the data | Bell expects (of 1,024) |
| --- | --- | --- |
| $16M | 64 | about 400 |
| $128M | 8 | under 1 |
| $256M | 4 | about 0.00000005 |

It also puts about 44% of claims *below zero*, which is impossible.

A real case points the same way. On 19 October 1987 the S&P 500, a major US share index, fell about 20% in one day. With a typical daily spread of about 1%, that is roughly a 20-sigma fall. A bell gives it a chance of about $3 \times 10^{-89}$. When such a thing happens, the sensible conclusion is that the model is wrong, not that the world was astonishingly unlucky.

**Repair.** A mean and a standard deviation do not tell you the tail's shape. Run the **doubling test**: count cases at least $x$, $2x$, $4x$ and $8x$, then divide each count by the next.

- A roughly **steady** factor points to a power-law tail.
- A factor that **climbs steeply** points to a thin, bell-like tail.

#### Boundary conditions

- A power law usually holds only **above some starting size**. City populations, top wealth and earthquake energy are common approximate examples.
- Real quantities have ceilings. A ceiling far above your buffer does not protect you.
- Not every fat tail is an exact power law, so an unsteady factor does not prove a bell.
- The far tail holds very few observations (4, 2, 1). Small-sample noise is large, and extending the pattern beyond the data is an inference.
- Even heights stray from one simple bell at the far edge, because rare medical conditions and differences between populations add very tall people. Still, no one has been recorded at twice 170 cm.

---

### Contrasting Cases

|  | Adult heights | Claims, $k=2$ | Claims, $k=4$ | **Non-example:** fixed-prize raffle |
| --- | --- | --- | --- | --- |
| Setup | Bell model | Doubling halves count | Doubling quarters count | 999 tickets pay $0, one pays $1M |
| Twice as large is... | vastly rarer | 2 times rarer | 4 times rarer | impossible above $1M |
| Largest share (about 1,000 cases) | about 0.1% | about 17% | work it out below | 100% |
| Fat tail? | No | Yes | Yes, thins faster | **No:** hard ceiling |

The raffle shows that one case holding the whole total does **not** by itself prove a fat tail. Check what happens beyond the largest size.

> [!question] Faded Example: a faster-thinning tail  
> Now $k = 4$. Out of 1,024 claims, the numbers at least $1M, $2M, $4M, $8M, $16M and $32M are 1,024, 256, 64, 16, 4 and 1.
>
| Band ($M) | Claims | Band total ($M) |
| --- | --- | --- |
| 1 to under 2 | 768 | 768 |
| 2 to under 4 | 192 | 384 |
| 4 to under 8 | ? | ? |
| 8 to under 16 | ? | ? |
| 16 to under 32 | ? | ? |
| The top claim (32) | 1 | 32 |
>
> 1. Fill the gaps and find the largest claim's share.
> 2. Find the chance of surviving 20 large claims with a $16M buffer, then with $32M.

> [!check]- Answer & Why
>
> 1. The bands hold 48, 12 and 3 claims, with totals 192, 96 and 48. The overall total is 1,520, so the largest share is $32/1{,}520 \approx 2.1\%$. That is about 20 times an equal share, but far below 17%. Faster thinning means less dominance.
> 2. For $16M: $(1 - 4/1{,}024)^{20} \approx 92\%$. For $32M: $(1 - 1/1{,}024)^{20} \approx 98\%$. Each doubling now cuts the risk per claim to a quarter, so a bigger buffer buys much more safety. The value of $k$ matters for the decision.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why is "twice as large" so much rarer far out under a bell, but not under a power law?

> [!check]- Answer & Why  
> Under a bell, a far-out case needs many small independent pushes to agree, so the chance of doubling, having got this far, shrinks towards zero as you move out. Under a power law, that conditional chance stays fixed at $1/k$ at every size above the starting point.

> [!question] 2. Discrimination  
> Which tail is which? Estimate the next count for X.
>
| At least | 10 | 20 | 40 | 80 |
| --- | --- | --- | --- | --- |
| Dataset X | 8,000 | 1,000 | 125 | 16 |
| Dataset Y (distance above the mean) | 8,000 | 400 | 1 | 0 |

> [!check]- Answer & Why  
> **X is power-law-like:** the factor stays near 8. At least 160 would be about $16/8 = 2$. **Y is thin-tailed:** the factor jumps from 20 to 400. Judge by how the factor *changes*, not by how big it is. X's factor of 8 is large but steady.

> [!question] 3. Novel transfer: judge this memo  
> "In 8 years we had 16 outages costing at least $1M: 8 cost at least $2M, 4 at least $4M, and 2 at least $8M. The worst cost $11M. We hold a $16M reserve and are 99.9% confident no outage in the next 5 years will reach it."
>
> Evaluate the claim and suggest what to do.

> [!check]- Answer & Why  
> The counts halve with each doubling. If that continues, $1/16$ of large outages reach $16M. At 2 large outages a year, expect about 10 in 5 years. The chance that at least one reaches the reserve is $1 - (15/16)^{10} \approx 48\%$, not 0.1%.
>
> - **No such case yet** is weak evidence of safety with so few large outages.
> - **99.9% confidence** has no track record behind it.
> - **A bigger reserve helps slowly:** $32M still leaves about 27\%, and $64M about 15%.
>
> A sound recommendation is to also limit the exposure itself: buy insurance for the tail, or split systems so one failure cannot take everything down. State the assumptions: outages are independent, their rate is unchanged, and the pattern continues beyond the data (an inference).

> [!question] 4. Spiral link: sigma claims and updating  
> You start at odds of 99 to 1 that a quantity is bell-shaped rather than fat-tailed. Then a 6-sigma case appears. Its chance is about 1 in a billion under the bell and 1 in 1,000 under the fat-tail model. What are the new odds?

> [!check]- Answer & Why  
> The likelihood ratio favouring the fat tail is $(1/1{,}000) / (1/1{,}000{,}000{,}000) = 1{,}000{,}000$. Starting from 1 to 99 for the fat tail, the new odds are $1{,}000{,}000$ to 99, about **10,000 to 1**. One extreme case can overturn a strong prior, because the bell says it almost cannot happen. First check that the number is not a recording error.

> [!question] 5. Spiral link: mean and median  
> In Worked Example 1, the mean claim is $6M. Half the claims are below $2M. What happens to the mean if you remove the single largest claim, and what should a reader of "the average claim is $6M" understand?

> [!check]- Answer & Why  
> The mean drops to $5{,}120 / 1{,}023 \approx$ **$5M**. One claim in 1,024 supplied about $1M of the average. The median (the middle claim) is under $2M, so "average" does not mean "typical". In the height crowd, removing the tallest person changes the mean by only about 0.02 cm.

---

### Retention Anchors

**Primitives**

- **Fat tail:** very large cases stay far more likely than a bell allows.
- **Power-law doubling rule:** above a starting size, twice as large is always $k$ times rarer.
- **Dominance by the largest case:** one case holds a share of the total far above its equal share.

**Causal edges**

- Many small independent pushes → the cost of doubling explodes → the largest case barely stands out.
- Fixed chance of doubling → a doubled buffer only divides the risk per claim by $k$.
- Smaller $k$ (slower thinning) → more room for one case to dominate.

**Refuted misconceptions**

- "A bell fits extremes well enough." A good-looking mean and spread can miss the far tail by factors of millions.
- "Twice our worst case is practically impossible." That depends on the tail's shape.
- "One giant case proves a fat tail." A raffle with a fixed prize does not have one.
