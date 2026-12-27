## Flip Points: How Wrong Can a Number Be?

### Advance Organizer

**Goal.** By the end, you can take a recommendation based on expected value and say how wrong each number would have to be before the recommendation changes.

**What you already have.** To fold back a tree, you work from the outcomes toward the first choice, taking the expected value at each chance node and the best option at each decision node. To rearrange an equation, you do the same thing to both sides until the unknown stands alone.

**When to use this.** Use it whenever a memo says "choose A, because its expected value is higher" and at least one number in the calculation is an estimate.

An **input** is any number you put into the tree: a chance, a payoff or a cost.

> [!question] Entry Prediction  
> A memo compares two options for a new food product.
>
> - **Launch it:** a 60% chance of strong sales (net +$10M) and a 40\% chance of weak sales (net −$8M). Expected value: **$2,800,000**.
> - **License the recipe** to another firm: **$2,000,000** for certain.
>
> Launching looks 40% better. About how far would the 60% have to fall before licensing wins: 30 percentage points, 15, or less than 5?

> [!check]- Answer & Why  
> **Less than 5.** The choice changes at about 55.6%, only 4.4 points below the estimate.
>
> The tempting reasoning is "the gap is large and the figure is exact, so the advice is solid." But the exactness of $2,800,000 comes from the arithmetic. It says nothing about how well anyone knows the 60%.

### Conceptual Why + Worked Example

#### Why one expected value is not enough

Compare the launch above (Memo A) with a second, safer product (Memo B). Both are set against the same $2M license offer.

|  | Strong sales | Weak sales | EV at 60% | Licensing wins if the chance is below |
| --- | --- | --- | --- | --- |
| Memo A | +$10M | −$8M | $2.8M | 55.6% |
| Memo B | +$4M | +$1M | $2.8M | 33.3% |

The two expected values are identical. Yet Memo A's advice survives an error of only 4.4 points, while Memo B's survives an error of almost 27 points. **The expected value tells you which option is ahead at your estimates. It does not tell you how easily that lead disappears.**

A **flip point** is the value of one input at which two options have equal expected value. On one side you prefer the first option, and on the other side you prefer the second. The break-even probability you already know is one example. A flip point can also be found for a payoff or a cost.

**One-input-at-a-time sensitivity** means finding the flip point for each input in turn, while all the other inputs stay at their best estimates. ("Sensitivity" means how strongly the answer reacts when an input changes.)

#### The procedure

1. **Fold back** with best estimates. Note the winner and the runner-up.
2. **Write a plausible range** for each input: the lowest and highest values the current evidence does not let you rule out. Do this *before* solving, so the answer you want cannot shape the range.
3. **Solve** for one flip point: replace that input with a letter, set the two expected values equal, and rearrange.
4. **Judge:** does the range reach past the flip point?
5. **Repeat** for every other input.

#### Worked example: launch or license

```mermaid
flowchart LR
    D{"Which option?"} -->|Launch| C(("Sales?"))
    D -->|License| L["+2M for certain"]
    C -->|"Strong: p = 0.60"| S["+10M"]
    C -->|"Weak: 1 - p = 0.40"| W["-8M"]
```

**Step 1: fold back.** Launch is $0.60 \times 10 + 0.40 \times (-8) = 2.8$ million. License is 2.0 million. Launch leads.

**Step 2: ranges.** Suppose the evidence is this:

- A trial run and two forecasters put the chance of strong sales anywhere from 0.45 to 0.70. This is a contested chance, not a known one like a die roll.
- The strong-sales payoff could be 9 to 11 million.
- The weak-sales payoff could be −9 to −7 million.
- The license fee is a signed offer of 2 million.

**Step 3: solve for the chance, $p$.** The weak-sales chance must be $1-p$, because the two branches cover every case exactly once.

$$
10p + (-8)(1-p) = 2
$$

$$
10p - 8 + 8p = 2
$$

$$
18p = 10 \quad\Rightarrow\quad p = \tfrac{5}{9} \approx 0.556
$$

In natural frequencies: launching beats licensing only if **more than 5 in 9** launches like this one would sell strongly.

**Step 4: judge.** The range runs down to 0.45, which is past 0.556. The choice can flip.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" aria-label="Expected value of launching rises with p and crosses the license value at p equals 0.556, inside the plausible range 0.45 to 0.70" font-family="sans-serif" font-size="13">  
<title>Launch versus license across values of p (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="370" fill="`#ffffff`" />  
<rect x="145.7" y="30" width="378.6" height="270" fill="`#fff0c2`" />  
<text x="335" y="46" text-anchor="middle" fill="`#6b5200`">Plausible range: 0.45 to 0.70</text>  
<line x1="70" y1="30" x2="70" y2="300" stroke="`#333333`" />  
<line x1="70" y1="300" x2="600" y2="300" stroke="`#333333`" />  
<line x1="70" y1="261.4" x2="600" y2="261.4" stroke="`#cccccc`" />  
<text x="62" y="265" text-anchor="end" fill="`#333333`">0</text>  
<text x="62" y="188" text-anchor="end" fill="`#333333`">2M</text>  
<text x="62" y="111" text-anchor="end" fill="`#333333`">4M</text>  
<text x="62" y="34" text-anchor="end" fill="`#333333`">6M</text>  
<line x1="70" y1="184.3" x2="600" y2="184.3" stroke="`#c0504d`" stroke-width="3" />  
<text x="596" y="202" text-anchor="end" fill="`#a03330`">License: always 2M</text>  
<line x1="70" y1="292.3" x2="600" y2="49.3" stroke="`#1f5fa8`" stroke-width="3" />  
<text x="590" y="44" text-anchor="end" fill="`#1f5fa8`">Launch: 18p − 8</text>  
<line x1="305.6" y1="184.3" x2="305.6" y2="300" stroke="`#333333`" stroke-dasharray="4 4" />  
<circle cx="305.6" cy="184.3" r="6" fill="`#111111`" />  
<text x="296" y="170" text-anchor="end" fill="`#111111`">Flip point</text>  
<circle cx="372.9" cy="153.4" r="6" fill="`#1f5fa8`" />  
<text x="384" y="160" fill="`#1f5fa8`">Best estimate</text>  
<text x="145.7" y="318" text-anchor="middle" fill="`#333333`">0.45</text>  
<text x="305.6" y="318" text-anchor="middle" fill="`#111111`">0.556</text>  
<text x="372.9" y="318" text-anchor="middle" fill="`#333333`">0.60</text>  
<text x="524.3" y="318" text-anchor="middle" fill="`#333333`">0.70</text>  
<text x="335" y="350" text-anchor="middle" fill="`#333333`">p = chance of strong sales</text>  
</svg>

*Figure (svg_diagram): to the left of the black dot, licensing is higher. The shaded range extends to that side.*

**Step 5: repeat.** Each row solves for one input with the others held at best estimates. For example, for the weak-sales payoff $w$: $0.6(10) + 0.4w = 2$, so $w = -10$.

| Input | Best estimate | Flip point | Plausible range | Reaches past it? |
| --- | --- | --- | --- | --- |
| Chance of strong sales | 0.60 | 0.556 | 0.45 to 0.70 | **Yes** |
| Strong-sales payoff | +$10M | +$8.67M | $9M to $11M | No |
| Weak-sales payoff | −$8M | −$10M | −$9M to −$7M | No |
| License fee | $2M | $2.8M | signed at $2M | No |

**Verdict to write in the memo:** "Launch leads at our best estimates, but licensing is better if the chance of strong sales is below 5 in 9. Our evidence allows values as low as 0.45. Learn more about that chance before committing."

A choice is **robust** to an input if it stays the same across that input's whole plausible range, and **fragile** if it does not. Fragile does *not* mean "choose the other option." It means the recommendation depends on something you have not pinned down.

#### Optional machine check

```python
def launch_value(p):
    return p * 10 + (1 - p) * (-8)

for p in [0.45, 0.50, 0.55, 0.56, 0.60, 0.70]:
    value = launch_value(p)
    if value > 2:
        best = "launch"
    else:
        best = "license"
    print(p, round(value, 2), best)
```

The printed choice changes between 0.55 and 0.56, as the algebra says it should.

### Faded Example

A warehouse manager can rent flood barriers for the season for $30,000. Assume they prevent all flood damage. Without them, there is an estimated 0.10 chance of a flood costing $500,000.

**Step 1 (done).** Renting is worth −30,000. Not renting is worth $0.10 \times (-500{,}000) = -50{,}000$. Renting leads.

**Step 2 (done).** Ranges: flood chance 0.05 to 0.15; damage $400,000 to $700,000; the rental price is a fixed quote.

> [!question] Your turn: Steps 3 to 5
>
> 1. Flood chance $p$: complete $\;-500{,}000 \times \underline{\quad} = \underline{\quad}$, then solve.
> 2. Flood damage $D$: write your own equation and solve.
> 3. For each, is the flip point inside the range? State the verdict in one sentence.

> [!check]- Answer & Why
>
> 1. $-500{,}000p = -30{,}000$, so $p = 0.06$. Below a 6% flood chance, the expected loss without barriers is smaller than the rent.
> 2. $0.10 \times (-D) = -30{,}000$, so $D = 300{,}000$.
> 3. The chance flip point (0.06) **is inside** 0.05 to 0.15. The damage flip point ($300,000) **is outside** $400,000 to $700,000.
>
> **Verdict:** renting is robust to the damage estimate but fragile to the flood chance, although only near the bottom of its range.
>
> **Why report "near the bottom":** it tells the reader that the advice changes only if the chance is between 0.05 and 0.06. That share of the range is *not* the probability that the advice is wrong, because nothing says every value in the range is equally likely.

### Boundary Conditions & Failure Modes

**1. Two inputs can be wrong together.** In the launch example, take a chance of 0.57 and a weak-sales loss of $9M. Neither one alone flips the choice. Together they give $0.57(10) + 0.43(-9) = 1.83$, which is below the $2M license. Passing every one-at-a-time test is therefore not proof of robustness. If two inputs could plausibly go bad for the same reason, move them together and fold back again.

**2. A third option can take over first.** Add a partner deal worth +$4.5M if sales are strong and −$0.5M if weak. Its expected value is $5p - 0.5$.

| Chance of strong sales | Best option |
| --- | --- |
| Above about 0.577 | Launch |
| Between 0.50 and 0.577 | Partner |
| Below 0.50 | License |

Launch now loses its lead at 0.577, not 0.556. Check every rival, not just the runner-up at your best estimate.

**3. Flip points only test numbers that are in the tree.** A missing branch, such as a product recall, has no input to vary. A wrong tree structure is model error, and this procedure will not reveal it.

**4. A narrow range can manufacture robustness.** Writing "0.59 to 0.61" without evidence makes any advice look safe. Give the source of each range. Under deep uncertainty, where you cannot defend any narrow range, say so. The flip point still sharpens the question from "What is the chance?" to "Is there good reason to think it exceeds 5 in 9?"

**5. It inherits the limits of expected value.** Expected value is the long-run average over repeated plays. A one-off launch pays +$10M or −$8M, never $2.8M. A flip point tests the inputs, but not whether that average is the right yardstick or whether you could afford the bad result.

**6. Sometimes there is no flip point.** If solving for a chance gives a value below 0 or above 1, no possible chance changes the choice between those two options.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A farm cooperative can plant its usual crop (treat it as $120,000 for certain) or a new crop. The new crop earns $200,000 in a good season and loses $40,000 in a bad one. The estimated chance of a good season is 0.70.
>
> Plausible ranges: chance 0.60 to 0.80; good-season payoff $180,000 to $220,000; bad-season payoff −$60,000 to −$20,000.
>
> Which option leads? Find three flip points. Which inputs need more investigation?

> [!check]- Answer & Why  
> **Expected value of the new crop:** $0.7(200{,}000) + 0.3(-40{,}000) = 128{,}000$. It leads by $8,000.
>
| Input | Equation | Flip point | Inside range? |
| --- | --- | --- | --- |
| Chance $p$ | $200{,}000p - 40{,}000(1-p) = 120{,}000$ | 0.667 | Yes |
| Good payoff $G$ | $0.7G - 12{,}000 = 120{,}000$ | about $188,600 | Yes |
| Bad payoff $B$ | $140{,}000 + 0.3B = 120{,}000$ | about −$66,700 | No |
>
> Investigate the **chance** and the **good-season payoff**. More study of the bad-season payoff, within its stated range, cannot by itself change the choice. That is the practical value of the method: it shows where better information could matter.

> [!question] Transfer: a policy memo  
> A memo says: "A vaccination drive costs an expected $3,500,000, against $4,000,000 for doing nothing. The drive is clearly better."
>
> The drive costs $2.5M and leaves a 0.05 chance of an outbreak. Doing nothing leaves a 0.20 chance. An outbreak costs $20M.
>
> Plausible ranges: drive cost $2.3M to $2.7M; outbreak cost $12M to $30M; outbreak chance with the drive 0.03 to 0.10; without it 0.18 to 0.30.
>
> Test "clearly better." Note that one input appears in **both** options.

> [!check]- Answer & Why  
> Work in millions, with costs as negative payoffs.
>
| Input | Equation | Flip point | Drive loses if | Inside range? |
| --- | --- | --- | --- | --- |
| Outbreak cost $K$ | $-2.5 - 0.05K = -0.20K$ | 16.7 | $K$ is lower | **Yes** |
| Chance with drive $q$ | $-2.5 - 20q = -4$ | 0.075 | $q$ is higher | **Yes** |
| Chance without drive $r$ | $-3.5 = -20r$ | 0.175 | $r$ is lower | No, but close |
| Drive cost $C$ | $-C - 1 = -4$ | 3.0 | $C$ is higher | No |
>
> **"Clearly" is not supported.** The drive leads at best estimates, but the lead depends on the outbreak cost and on how well the drive works.
>
> **Why $K$ goes on both sides:** changing the outbreak cost changes both options at once. Holding one side at $20M would mean using two different values for the same thing.
>
> **Still untested:** inputs moving together, and missing branches such as side effects or an outbreak of varying size.

### Retention Anchors

**Decision triggers**

- "The expected value of A is higher, so choose A" → ask, *"At what input values would B win?"*
- A very exact figure built from estimates → find the flip points before trusting the advice.
- A debate over a disputed number → first ask whether the dispute crosses a flip point.

**Invariants**

- A flip point is where two expected values are **equal**.
- When you vary a two-branch chance $p$, the other branch is always $1-p$.
- An input that appears in several places takes the same value in all of them.
- A flip point comes from the tree. A plausible range comes from the evidence. You need both to judge.

**Common error traps**

- Treating a large gap or many digits as proof of robustness.
- Choosing the range after seeing the flip point.
- Reading "fragile" as "wrong," or "robust" as "guaranteed to turn out well." A sound decision can still have a bad outcome.
- Declaring the whole decision safe after testing inputs only one at a time.
