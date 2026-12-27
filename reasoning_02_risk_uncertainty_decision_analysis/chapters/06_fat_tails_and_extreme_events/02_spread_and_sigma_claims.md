## Spread and Sigma Claims

### Advance Organizer

**Where you are:** Chapter 6, *Fat Tails and Extreme Events*. The last unit explained why many small, separate pushes tend to add up to a bell-shaped pattern. This unit shows how that bell gets turned into dramatic statements such as "a five-sigma event" or "once in 10,000 years".

**Two refreshers:**

- **Bell pattern:** when an outcome is the sum of many small independent effects, its histogram tends to pile up in the middle and thin out on both sides.
- **Mean and median:** the mean is the total divided by the count, and the median is the middle value of the sorted list.

**The problem this solves:** a memo says ruin is "essentially impossible". You need to work out which part of that statement was *measured* and which part was *assumed*.

> [!question] Entry Prediction  
> A fund's memo says: "Our daily result has a typical spread of $2 million. Our reserve is $10 million. Losing it in one day is a five-sigma event, about once in 14,000 years."
>
> Suppose the true typical spread is $2.5 million, which is 25% larger. On the memo's own method, the ruin day now arrives:
>
> - **A.** about 25% more often
> - **B.** about twice as often
> - **C.** about 100 times more often
>
> Choose one, and write one sentence saying why.

> [!check]- Answer & Why  
> **C.** The figure falls from about once in 14,000 years to about once in 126 years, roughly 110 times more often.
>
> **Why:** far out on a bell, the chances shrink extremely steeply. Moving the danger line slightly closer, when measured in units of spread, changes the chance enormously. If you chose A, you assumed the chance changes in proportion to the spread. It does not.

### Concrete-to-Abstract Model

#### Step 1: A concrete list

Here are eight days of a fund's results, in millions of dollars (made-up teaching data):

$$
-3,\ -1,\ -1,\ -1,\ 0,\ 0,\ 2,\ 4
$$

The mean is $0/8 = 0$. The median is halfway between $-1$ and $0$, which is $-0.5$. Both describe the **centre**. Neither says how far results stray from it, and ruin depends on straying.

#### Step 2: Build the spread

A **deviation** is a value minus the mean: how far that day landed from the centre.

| Day | Result | Deviation | Deviation squared |
| --- | --- | --- | --- |
| 1 | −3 | −3 | 9 |
| 2 | −1 | −1 | 1 |
| 3 | −1 | −1 | 1 |
| 4 | −1 | −1 | 1 |
| 5 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 |
| 7 | 2 | 2 | 4 |
| 8 | 4 | 4 | 16 |
| **Total** | **0** | **0** | **32** |

- **Why not just average the deviations?** They always total zero, because the highs and lows cancel around the mean.
- **Why square them?** Squaring removes the minus signs. It also gives large misses extra weight.
- **Average the squares:** $32/8 = 4$.
- **Why take the square root?** The 4 is in "squared millions". The root brings it back to millions: $\sqrt{4} = 2$.

The result, $2 million, is the **standard deviation**, written $\sigma$ (the Greek letter *sigma*). It measures a typical distance from the mean:

$$
\sigma=\sqrt{\frac{(x_1-\text{mean})^2+\dots+(x_n-\text{mean})^2}{n}}
$$

Here $x_1 \dots x_n$ are the recorded values and $n$ is how many there are.

This unit divides by $n$. A spreadsheet's "sample" standard deviation divides by $n-1$, which gives about 2.14 here. The difference matters less with long records.

#### Step 3: Measure the danger in sigmas

A **k-sigma claim** says that some outcome lies $k$ standard deviations from the mean:

$$
k=\frac{|\text{danger line}-\text{mean}|}{\sigma}
$$

The vertical bars mean "ignore the minus sign". Losing the $10 million reserve is a result of $-10$, so $k = 10/2 = 5$. That is "five sigma".

So far this is only a **distance**. It becomes a **chance** only after you assume a shape.

#### Step 4: Add the bell

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" width="100%" role="img" aria-label="Bell curve marked in standard deviations, with the reserve line at minus five" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Bell curve with sigma marks (svg_diagram)</title>  
<text x="360" y="20" text-anchor="middle" font-size="14">Daily result on an assumed bell (svg_diagram)</text>  
<polygon points="307,230 307,121 333,71 360,50 387,71 413,121 413,230" opacity="0.15" />  
<polyline points="40,230 93,230 147,230 173,230 200,228 227,222 253,206 280,172 307,121 333,71 360,50 387,71 413,121 440,172 467,206 493,222 520,228 547,230 573,230 627,230 680,230" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="40" y1="230" x2="680" y2="230" stroke="currentColor" />  
<line x1="93" y1="130" x2="93" y2="236" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<text x="93" y="104" text-anchor="middle">Reserve gone</text>  
<text x="93" y="120" text-anchor="middle">1 in 3.5 million days</text>  
<line x1="200" y1="190" x2="200" y2="236" stroke="currentColor" stroke-dasharray="2 3" />  
<text x="195" y="182" text-anchor="middle">−3 SD or worse: 1 in 741</text>  
<text x="360" y="170" text-anchor="middle">68%</text>  
<text x="93" y="250" text-anchor="middle">−5 SD</text><text x="200" y="250" text-anchor="middle">−3 SD</text><text x="253" y="250" text-anchor="middle">−2</text><text x="307" y="250" text-anchor="middle">−1</text><text x="360" y="250" text-anchor="middle">mean</text><text x="413" y="250" text-anchor="middle">+1</text><text x="467" y="250" text-anchor="middle">+2</text><text x="520" y="250" text-anchor="middle">+3 SD</text><text x="627" y="250" text-anchor="middle">+5 SD</text>  
<text x="93" y="268" text-anchor="middle">−10M</text><text x="200" y="268" text-anchor="middle">−6M</text><text x="253" y="268" text-anchor="middle">−4M</text><text x="307" y="268" text-anchor="middle">−2M</text><text x="360" y="268" text-anchor="middle">0</text><text x="413" y="268" text-anchor="middle">+2M</text><text x="467" y="268" text-anchor="middle">+4M</text><text x="520" y="268" text-anchor="middle">+6M</text><text x="627" y="268" text-anchor="middle">+10M</text>  
</svg>

On a bell, about 68% of outcomes fall within 1 SD of the mean, 95% within 2, and 99.7% within 3. (SD is short for standard deviation.) These percentages belong to the **bell shape**. You can compute an SD for any list, but that does not make the list a bell.

Look at the picture beyond 3 SD: the curve cannot be told apart from the floor. This is the property of **vanishing bell tails**, and the numbers show how fast it happens.

| Loss of at least | Chance per day (one side) | Shrinks from the row above by | Average wait, at 250 trading days a year |
| --- | --- | --- | --- |
| 1 SD | 1 in 6.3 |  | about 6 trading days |
| 2 SD | 1 in 44 | 7 times | about 2 months |
| 3 SD | 1 in 741 | 17 times | about 3 years |
| 4 SD | 1 in 31,600 | 43 times | about 126 years |
| 5 SD | 1 in 3.5 million | 110 times | about 14,000 years |
| 6 SD | 1 in 1.0 billion | 290 times | about 4 million years |

Each extra sigma divides the chance by a **bigger** factor than the one before. A bell therefore treats very large misses as practically nonexistent.

#### The structure of a sigma claim

```mermaid
flowchart TD
    A["Recorded results"] --> B["Mean: the centre"]
    B --> C["Deviations from the mean"]
    C --> D["Square, average, square root"]
    D --> E["Standard deviation"]
    E --> F["k = distance to danger line / standard deviation"]
    F --> H["Chance per day"]
    G["ASSUMED: bell shape holds far beyond the data"] --> H
    H --> J["'Once in N years'"]
    I["ASSUMED: same spread and same kind of day in future"] --> J
```

**Invariant:** a "once in N years" sigma claim is a **measured spread** combined with an **assumed shape**. The data informs the first. The model supplies the second, especially far from the centre.

### Worked → Faded Practice + Misconception Repair

#### Worked example: auditing the five-sigma memo

**1. Extract the ingredients.** Mean 0, SD 2, ruin at −10.  
*Why:* every later number depends on these three.

**2. Recompute the claim.** $k=5$, so the bell gives 1 in 3.5 million days. Then $3{,}488{,}556/250 \approx 14{,}000$ years.  
*Why:* the arithmetic may be perfectly correct. Check it first so you can separate calculation errors from assumption errors.

**3. Ask what the records could show.** Suppose the fund has 10 years of data, or 2,500 days, with no ruin day. If the true chance were 1 in 2,500 per day, about 1,400 times the claimed chance, a clean record would still happen with probability

$$
(1-1/2500)^{2500}\approx 0.37
$$

*Why:* zero observed failures cannot tell "practically never" apart from "quite possible".

**4. Check calibration where data exists.** A 3 SD loss here means losing $6 million or more. The bell expects $2500/741 \approx 3.4$ such days. Suppose the records show 12. Under the bell claim, 12 or more would have a chance below 1 in 1,000.  
*Why:* if the model is badly off where you *can* check it, you have no grounds to trust it further out, where you cannot. Passing this check would still not certify the 5 SD figure.

**5. Vary one input.**

| SD used ($M) | k | Average wait for ruin day |
| --- | --- | --- |
| 2.00 | 5.0 | about 14,000 years |
| 2.14 (divide by $n-1$) | 4.7 | under 3,000 years |
| 2.50 | 4.0 | about 126 years |
| 3.33 | 3.0 | about 3 years |

*Why:* eight days give a noisy estimate of spread, and the conclusion is extremely sensitive to it.

**6. Add the missing branch.** Earlier you learned to ask whether a decision tree covers every case. The memo has one kind of day. Suppose 1 day in 100 is a "stressed" day with SD 5, still with mean 0 and bell-shaped. These are illustrative, contestable numbers.

```mermaid
flowchart LR
    S(("Which kind of day?")) -->|"calm: 0.99"| C(("Calm, SD 2M"))
    S -->|"stressed: 0.01"| T(("Stressed, SD 5M"))
    C -->|"lose 10M+: 0.000000287"| R1["Path: 0.000000284"]
    T -->|"lose 10M+: 0.02275"| R2["Path: 0.0002275"]
```

On a stressed day, −10 is only $10/5 = 2$ SD away. Multiply along each path, then add:

$$
0.000000284+0.0002275\approx 0.000228
$$

That is about 1 day in 4,390, or once in about **18 years**.

**7. Turn it into a decision.** Ruin is an absorbing state: once the reserve is gone, later good days do not help. So look at the chance of at least one ruin day over 10 years, treating days as independent:

| Model | $1-(1-p)^{2500}$ |
| --- | --- |
| Memo's single bell | about 0.07% |
| With 1% stressed days | about 43% |

Here $p$ is the daily chance of ruin. The mean daily result is zero in both models, but an average across days does not tell you whether this one fund survives its particular sequence. **Verdict:** do not accept "14,000 years" as a basis for keeping the reserve at $10 million. Either enlarge the reserve or reduce the size of the positions, and report ruin chances under more than one model.

#### Faded example: the oxygen buffer

A clinic's daily oxygen use over five days, in cylinders, was 44, 48, 50, 52, 56. It receives 62 each day, and leftovers are not carried over. A memo says: "Our buffer is so large that shortage is practically impossible."

> [!question] Complete the audit  
> The mean is 50. The deviations are −6, −2, 0, 2, 6.
>
> 1. Find the standard deviation, dividing by $n$.
> 2. How many sigmas above the mean is 62?
> 3. Using the bell table, how often would use exceed 62, over 365 days a year?
> 4. Name two things the answer assumes.

> [!check]- Answer & Why
>
> 1. Squares: 36, 4, 0, 4, 36, totalling 80. Then $80/5=16$ and $\sigma=4$.
> 2. $k=(62-50)/4=3$.
> 3. About 1 day in 741, so $741/365\approx 2$. A shortage is expected about **once every 2 years**. With independent days, the chance of at least one in a year is $1-(1-0.00135)^{365}\approx 39\%$.
> 4. Any two of: use follows a bell even beyond the recorded values; five days capture the true spread; the future resembles those days; days are independent (needed for the 39%).
>
> **Why it matters:** "three sigma" sounds safe for one day. The clinic faces that exposure every day, so small daily chances build up. The memo's "practically impossible" fails even on its own bell.

#### Misconception repair

**"Once in 10,000 years is an observed fact."** It is not. Nobody watched this fund, or this clinic, for 10,000 years. The figure is an **extrapolation**: a model fitted to the data you have, then extended to events you have mostly or entirely never seen.

| Tempting belief | Repair |
| --- | --- |
| "It was calculated precisely, so it is reliable." | Precision comes from the formula. Accuracy depends on whether the assumptions match the world. |
| "The bell fits ordinary days, so it fits extreme ones." | Ordinary days mostly test the middle. They say little about the far tail. |
| "Once in 10,000 years means not for a very long time." | Even if the model were right, it describes a small chance each period. The event could happen tomorrow. |
| "Five sigma happened, so we were extremely unlucky." | Possibly. A wrong spread, shape or missing branch is often a far more credible explanation, so re-examine the model. |

This is the earlier distinction between known and contested chances. A fair die gives well-founded chances. A bell stretched to five sigma over a changing world carries **model error**, and may hide deep uncertainty.

### Exit Check (Production & Transfer)

> [!question] The flood wall memo  
> A city has 30 years of records of each year's highest river level. The mean is 4.0 m and the SD is 0.5 m. The wall holds up to 6.0 m. The memo says: "Overtopping is a four-sigma event, less than once in 30,000 years. No further protection is needed."
>
> A hydrologist adds that in about 1 year in 50, an ice jam may occur, and in such a year the chance of passing 6.0 m is about 0.2.
>
> 1. Check the memo's $k$, and say which parts of its claim were measured and which were assumed.
> 2. Compute the yearly chance of overtopping with the ice-jam branch included.
> 3. Compare the two models over 50 years, treating years as independent.
> 4. Explain causally why a modest change in assumptions moved the answer so much. Then state your decision.

> [!check]- Answer & Why  
> **1.** $k=(6.0-4.0)/0.5=4$. The 30 annual peaks, their mean and their SD come from records. The bell shape far above those values, and the absence of other kinds of year, are assumptions. "1 in 31,600 years" is computed, not observed.
>
> **2.** Two paths lead to overtopping:
>
> $$
> 0.98\times 0.0000317 + 0.02\times 0.2 \approx 0.000031+0.004=0.00403
> $$
>
> That is about **1 year in 250**.
>
> **3.** The memo's model gives $1-(1-0.0000317)^{50}\approx 0.16\%$. The two-branch model gives $1-(1-0.00403)^{50}\approx 18\%$.
>
> **4. Why:** the bell's tail is nearly empty at 4 SD, so even a rare second route to flooding supplies almost all the risk. Here the ice-jam path is more than 100 times the size of the ordinary path.
>
> **Decision:** reject "no further protection is needed". The ice-jam numbers are uncertain, so investigate them and test a range of values. Compare the cost of raising the wall or adding other protection with the harm from a flood. An 18% chance over 50 years is a very different planning problem from 0.16%.
>
> A strong answer does **not** claim that 1 in 250 is now the true figure. It is another model's output, useful because it shows how fragile the first one was.

### Retention Anchors

**Core primitives**

- **Standard deviation:** deviations → square → average → square root.
- **k-sigma claim:** a distance from the mean, counted in standard deviations.
- **Vanishing bell tails:** each extra sigma cuts the chance by an even larger factor.

**Causal edges**

- Larger $\sigma$ → smaller $k$ for the same danger line → much higher tail chance.
- Small daily chance × many exposures → substantial cumulative risk.
- A rare missing branch → can supply nearly all of the extreme-event risk.

**Boundary conditions**

- An SD can be computed for any list. The 68–95–99.7 rule applies to bells.
- A sigma distance is not a probability until a shape is assumed.
- A few records can estimate a centre and a rough spread. They cannot confirm a 10,000-year event.

**Three questions for any sigma claim:** *How was the spread estimated? Why this shape, this far out? What branch is missing?*
