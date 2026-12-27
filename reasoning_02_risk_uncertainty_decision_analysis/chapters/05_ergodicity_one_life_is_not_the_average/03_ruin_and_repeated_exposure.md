## Ruin and Repeated Exposure

### Advance Organizer

**Where you are.** This is Chapter 5, on why one life is not the average of many lives.

**What you bring.**

- **Crowd average versus lifetime average:** what happens across many players in one round can differ sharply from what happens to one player across many rounds.
- **Paths:** you multiply probabilities along a path and add across separate paths.

**The problem this solves.** A risk memo says, "The chance of disaster is only 1% per year." The system it describes will run for decades. You need to work out what that sentence means over the whole period being decided on.

Four terms you will use:

| Term | Plain meaning |
| --- | --- |
| **Exposure** | One occasion on which the bad event can happen, such as a year, a launch or a step |
| **Absorbing state** | A situation you can enter but can never leave |
| **Survival probability** | The chance you have *not yet* been caught after a given number of exposures |
| **Cumulative risk** | The chance the event has happened *at least once* over all those exposures |

### Entry Prediction

> [!question] Commit before reading on  
> A flood barrier protects a town's historic quarter. Each year there is a 1% chance that a flood gets over it and destroys the quarter for good. The barrier is meant to serve for 50 years.
>
> What is the chance the quarter is destroyed at some point in those 50 years: **about 1%, 10%, 40% or 50%**?
>
> Write your answer, one sentence on *why*, and your confidence level (0 to 100%).

> [!check]- Answer & Why  
> **About 40%** (more precisely, 39.5%).
>
> - **1%** answers a question about one year. The decision covers 50.
> - **10%** senses that risk builds up but guesses the amount.
> - **50%** adds 1% fifty times. Addition counts some futures that cannot occur, such as destroying a quarter that is already gone.
>
> If you were very confident and wrong, note that for your calibration record. Feeling sure did not make the answer right.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

A walker must take 50 steps across a frozen lake. The surface looks the same everywhere, but some patches are thin. Suppose each step has a 1% chance of breaking through.

Any single step is very likely to be fine. But the crossing succeeds only if **every** step is fine. If the walker falls at step 12, steps 13 to 50 never happen.

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![Cutaway of a frozen lake showing a walker, a trail of safe footprints, hidden thin patches ahead, another trail ending at a hole, and the far shore.](Attachments/ch05_it03_v1.jpg)
*Safe steps do not build up protection: one break ends the crossing.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

**How the picture maps to the idea:**

- Each **step** is one exposure.
- A **hidden thin patch** is the small chance attached to each exposure.
- The **hole** is the absorbing state.
- The **far shore** is the end of the period you care about.

**Where the analogy breaks:** a real walker can test the ice, learn its look and change route. Our simple model gives every step the same 1% chance, whatever happened before. Real catastrophes also differ in that some can be recovered from. The model applies in full only when there is no way back.

#### Step 2: Draw the paths

Shorten the lake to three steps. Each fork is a chance event.

```mermaid
flowchart LR
    S((Step 1)) -->|0.01| F1["Fell at step 1: 0.01"]
    S -->|0.99| A((Step 2))
    A -->|0.01| F2["Fell at step 2: 0.0099"]
    A -->|0.99| B((Step 3))
    B -->|0.01| F3["Fell at step 3: 0.009801"]
    B -->|0.99| C["Crossed: 0.970299"]
```

Notice the shape: **a "fell" leaf has no branches after it.** Only the surviving branch keeps splitting.

You can get the chance of falling in two ways:

- **Add the three fall paths:** $0.01 + 0.0099 + 0.009801 = 0.029701$
- **Use the complement rule:** $1 - 0.99^3 = 1 - 0.970299 = 0.029701$

The second way is far shorter. With 50 steps there are 50 fall paths but only **one** all-safe path. So find the all-safe path and subtract it from 1.

#### Step 3: See it as a share of futures

Now return to the flood barrier and imagine 10,000 possible futures for the town.

| Year | Quarter still standing at start | Destroyed this year (1% of those) | Still standing at end |
| --- | --- | --- | --- |
| 1 | 10,000 | 100 | 9,900 |
| 2 | 9,900 | 99 | 9,801 |
| 3 | 9,801 | about 98 | about 9,703 |
| … | … | … | … |
| 50 | about 6,111 | about 61 | about 6,050 |

After 50 years, about **3,950 of the 10,000 futures** have lost the quarter.

The yearly *number* of losses shrinks, from 100 to about 61. The risk has not fallen. It is still 1% of whatever remains, but fewer futures remain to lose.

#### Step 4: The general rule

A **state** is simply the situation you are in. Here there are two: standing or destroyed.

```mermaid
flowchart LR
    A((Still standing)) -->|"1 - p: survive"| A
    A -->|"p: catastrophe"| R((Destroyed: absorbing))
    R -->|"1: stays destroyed"| R
```

No arrow leads back. That makes "destroyed" an **absorbing state**.

Let $p$ be the chance of catastrophe in one exposure, *given that you have survived so far*. Let $n$ be the number of exposures. Surviving is a chain of required conditions: you must get through the first, and the second, and so on. With the same $p$ each time, the **survival probability** is

$$
S_n = (1-p)^n
$$

and the **cumulative risk** is

$$
R_n = 1 - (1-p)^n
$$

For the barrier: $R_{50} = 1 - 0.99^{50} = 1 - 0.605 = 0.395$.

If the risk changes from one exposure to the next, do not use a power. Multiply each survival factor separately: $(1-p_1)\times(1-p_2)\times\cdots\times(1-p_n)$. If exposures are dependent, each $p$ must be the conditional chance given survival up to that point.

#### What the curve looks like

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" width="100%" role="img" aria-label="(svg_diagram) Cumulative risk compared with simple adding">  
<title>(svg_diagram) Cumulative risk at 1% per year compared with simple adding</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.25">  
<line x1="70" y1="170" x2="560" y2="170" />  
<line x1="70" y1="40" x2="560" y2="40" />  
<line x1="315" y1="40" x2="315" y2="300" />  
</g>  
<path d="M70 40 L70 300 L560 300" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="300" x2="560" y2="40" stroke="`#d97706`" stroke-width="2.5" stroke-dasharray="8 6" />  
<polyline points="70,300 119,275.1 168,252.7 217,232.3 266,213.9 315,197.3 364,182.3 413,168.6 462,156.4 511,145.2 560,135.2" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<circle cx="315" cy="197.3" r="5" fill="`#3b82f6`" />  
<circle cx="315" cy="170" r="5" fill="`#d97706`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="62" y="304" text-anchor="end">0%</text>  
<text x="62" y="174" text-anchor="end">50%</text>  
<text x="62" y="44" text-anchor="end">100%</text>  
<text x="70" y="320" text-anchor="middle">0</text>  
<text x="315" y="320" text-anchor="middle">50</text>  
<text x="560" y="320" text-anchor="middle">100</text>  
<text x="315" y="345" text-anchor="middle">Years of exposure</text>  
<text x="326" y="216">True risk at 50 years: 39.5%</text>  
<text x="307" y="160" text-anchor="end">Adding: 50%</text>  
<text x="548" y="125" text-anchor="end">63.4% at 100 years</text>  
<text x="430" y="75" text-anchor="end">Simple adding (wrong)</text>  
</g>  
</svg>

The solid curve bends because each year's 1% applies only to futures still standing. The dashed line charges it to all of them, including those already lost.

#### Why one life is not the average

At year 50, about 60.5% of the 10,000 towns still have their quarter. That is a **crowd** figure. No single town has "60.5% of a quarter": each has all of it or none.

Follow one town with no end date, keeping the risk at 1% a year, and its survival probability gets as close to zero as you like. At 500 years it is under 1%. The process is **non-ergodic**: looking across many towns at one moment does not describe one town's path through time.

This also sharpens the ruin bet you met earlier. Wealth multiplies round by round, so a single factor of zero is absorbing:

$$
100 \times 1.5 \times 1.5 \times 0 \times 1.5 = 0
$$

Later gains multiply nothing. The order of the factors does not matter; one zero anywhere is enough.

### Worked → Faded Practice + Misconception Repair

#### Worked example

> *Memo: "A major spill would permanently close our storage site. The chance is only 2% per year, which is small. We plan to operate for 25 years."*

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the absorbing state | Permanent closure | If the site could reopen, a spill would not end the sequence. |
| 2. Count exposures | 25 years | Match the count to the period being decided on. |
| 3. State the assumption | 2% every year, given no earlier closure | Ageing equipment or better safety would change the factors. |
| 4. Survival | $0.98^{25} \approx 0.603$ | Every year must be survived. |
| 5. Cumulative risk | $1 - 0.603 = 0.397$ | "At least once" is the complement of "never". |
| 6. Translate | About 397 of 1,000 such sites close | A natural frequency makes the size easy to see. |
| 7. Test one input | At 1% per year: 22%. At 4%: 64%. | The 2% is an estimate, so see how much it matters. |

**Verdict:** "small" described one year. The plan accepts roughly a **40% chance** of permanent closure.

The same calculation as a loop:

```python
survival = 1.0
for year in range(25):
    survival = survival * (1 - 0.02)
print(1 - survival)   # about 0.3965
```

#### Faded step 1: finish the calculation

> [!question] Your turn  
> An archive holds the only copy of a seed collection. Each year there is a 0.5% chance that a fire destroys it. The archive plans to keep it on this site for 80 years.
>
> - Absorbing state: the collection is destroyed.
> - Exposures: 80 years, with the same risk each year.
> - **You supply:** the survival probability, the cumulative risk and a natural-frequency sentence.

> [!check]- Answer & Why
>
> - Survival: $0.995^{80} \approx 0.670$
> - Cumulative risk: $1 - 0.670 = 0.330$
> - About **330 of 1,000** such archives would lose the collection.
>
> **Why:** 0.5% is 0.005 as a decimal, so each year's survival factor is 0.995. Using 0.95 would mean a 5% risk, ten times too large.

#### Faded step 2: the risk changes

> [!question] Choose the structure yourself  
> A bridge has a 1% yearly chance of collapse in its first 10 years, then 3% yearly in the next 10 as it ages. What is the chance it collapses within 20 years?

> [!check]- Answer & Why
>
> $$
> S_{20} = 0.99^{10} \times 0.97^{10} \approx 0.904 \times 0.737 \approx 0.667
> $$
>
> Cumulative risk is about **33%**.
>
> **Why:** survival factors multiply even when they differ. Adding the yearly risks gives 40%, which overstates it. Averaging the two rates and stopping at "2%" answers only a one-year question.

#### Misconception repair

**"A 1% annual risk is negligible over a system's lifetime."**  
False as a general claim. Over 50 years it is about 40%, and over 100 years about 63%. "Negligible" cannot be judged from the yearly number alone. You also need the number of exposures and what is lost.

| Risk per exposure | 10 exposures | 50 exposures | 100 exposures |
| --- | --- | --- | --- |
| 0.1% | 1.0% | 4.9% | 9.5% |
| 1% | 9.6% | 39.5% | 63.4% |
| 5% | 40.1% | 92.3% | 99.4% |

**"Then just multiply 1% by the number of years."**  
Adding is close only when the total is small: 5 years gives 5% against a true 4.9%. It drifts further off as exposures grow, and after 101 years it would claim more than 100%.

**"We have had 30 safe years, so the risk must be tiny."**  
With a 1% yearly risk, $0.99^{30} \approx 74\%$ of futures see nothing in 30 years. A clean record is therefore weak evidence that the risk is far below 1%.

**"We have had 30 safe years, so we are due."**  
Also wrong in this model. If years are independent, next year is still 1%. The risk over the *remaining* 20 years is $1 - 0.99^{20} \approx 18\%$, because the 30 years already survived are no longer uncertain.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using a formula, explain why a 1% yearly risk over 50 years comes to much more than 1% but less than 50%.

> [!check]- Answer & Why  
> It exceeds 1% because there are 50 separate occasions on which the loss can happen, and avoiding it requires getting through all of them.
>
> It stays below 50% because the loss can happen only once. Each later year's 1% applies only to the futures that are still standing.
>
> A complete answer has **both** causes: repetition pushes the risk up, and the shrinking group of survivors keeps it below the simple sum.

> [!question] 2. Judge a new memo  
> *"Our trading strategy has a positive expected value every quarter. A wipeout, which would close the fund, has only a 3% chance per quarter. Our five-year plan therefore carries low risk."*
>
> Find the cumulative risk, say what the expected value leaves out, and name one assumption you would check.

> [!check]- Answer & Why
>
> - Five years is **20 quarters**.
> - Survival: $0.97^{20} \approx 0.544$
> - Cumulative risk: about **45.6%**, or roughly 456 wiped-out funds in 1,000.
>
> **What is left out:** a positive one-quarter expected value averages across many possible results. One fund has to get through all 20 quarters, and a closed fund collects no later gains. The average can be attractive while nearly half of these futures end in ruin.
>
> **Assumption to check:** is 3% the chance in *every* quarter, given survival so far? Market conditions may make quarters dependent or make the rate change. Then the factors must be estimated one by one, and 45.6% may be too high or too low.
>
> **Why not 60%?** That comes from adding 3% twenty times.

> [!question] 3. Find the boundary  
> A shop has a 3% chance each quarter of a theft that costs one month's profit. The shop carries on afterwards. Is this an absorbing state? Does the 45.6% figure still mean anything over 20 quarters?

> [!check]- Answer & Why  
> **It is not absorbing**, because the shop recovers and keeps operating.
>
> If the quarters are independent with a constant 3%, then 45.6% is still the chance of **at least one** theft. It is not a chance of ruin, and theft can happen more than once.
>
> **Why it matters:** the arithmetic for "at least once" can be the same while the consequence is very different. Check whether the event ends the sequence. If repeated thefts could drain all the shop's cash, *that* point of closure would be the absorbing state.

### Retention Anchors

**Core primitives**

- **Absorbing state:** once entered, never left.
- **Survival probability:** $S_n = (1-p)^n$ when the conditional risk $p$ is the same each time.
- **Cumulative risk:** $R_n = 1 - S_n$.

**Causal chain**  
Repeated exposure → every one must be survived → survival factors multiply → survival shrinks → cumulative risk grows.

**Boundary conditions**

- A changing risk means multiplying different factors.
- Dependent exposures require the conditional risk given survival so far.
- A recoverable loss is not absorbing.
- If the exposures stop, the accumulation stops too, so the time period matters.

**One number to remember:** 1% a year for 50 years is about **40%**.

**Memo reflex:** when you read "only $p$ per year," ask: *How many years? Is there a way back?*

**Next:** if one zero can erase every earlier gain, the amount you put at risk each round matters. That is the subject of the next unit.
