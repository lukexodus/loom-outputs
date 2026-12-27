## Deriving Bayes' Rule

*All scenarios and numbers in this unit are invented for practice. You can check every result by counting.*

### Advance Organizer

**Where you are:** Chapter 4, Bayesian Updating from Counts. In *Among the Alarms, How Many Are Real?* you counted real alarms and false alarms. Here you turn that counting into a general rule.

**The problem it solves:** A risk memo often tells you how often a warning appears *when trouble is coming*. A decision needs the reverse: how often trouble is coming *when the warning appears*.

**What you need first:**

- **Alarm counting:** the share of alarms that are real is real alarms divided by all alarms, both real and false.
- **Rearranging an equation:** if you do the same thing to both sides, they stay equal.

**Notation we will use:**

| Symbol | Read it as | Meaning in counts |
| --- | --- | --- |
| $P(A)$ | probability of A | share of all cases where A is true |
| $P(A \text{ and } B)$ | probability of A and B | share of all cases where both are true |
| $P(A \mid B)$ | probability of A given B | among only the B cases, the share where A is true |

> [!question] Entry Prediction  
> Two plants use the same leak detector. It sounds on 99% of checks where there is a leak, and on 1% of checks where there is no leak.
>
> - At Plant A, a leak is present in 1 of every 10,000 checks.
> - At Plant B, a leak is present in 1 of every 10 checks.
>
> The detector sounds. Write down your estimate of the chance of a real leak at each plant before opening the answer.

> [!check]- Answer & Why  
> Imagine 1,000,000 checks at each plant.
>
|  | Real leaks that sound | False alarms | Share of alarms that are real |
| --- | --- | --- | --- |
| Plant A | 99 | 9,999 | 99 / 10,098 ≈ **0.98%** |
| Plant B | 99,000 | 9,000 | 99,000 / 108,000 ≈ **91.7%** |
>
> **Why:** The detector is the same, but the mix of cases it examines is different. At Plant A there are so many leak-free checks that even a small false-alarm rate produces far more false alarms than real ones.

### Concrete-to-Abstract Model

#### A case you can count

A memo says: "This supplier has a late-payment flag. Most suppliers that fail show this flag first."

Suppose you have 1,000 comparable suppliers (your **reference class**):

- 50 of them fail within a year, a base rate of 5%.
- Of those 50, 80% were flagged.
- Of the 950 that do not fail, 10% were also flagged.

|  | Flagged | Not flagged | Total |
| --- | --- | --- | --- |
| Fails | **40** | 10 | 50 |
| Does not fail | 95 | 855 | 950 |
| Total | 135 | 865 | 1,000 |

#### Two routes to the same 40 firms

We need to see both routes first, because Bayes' rule is the statement that they meet. You can split the suppliers by **what happens** and then by flag, or by **flag** and then by what happens.

```mermaid
flowchart TD
    A["All suppliers: 1,000"]
    A -->|"Route 1: outcome first"| B["Fail: 50"]
    A -->|"Route 2: evidence first"| C["Flagged: 135"]
    B -->|"80% are flagged"| D["Fail AND flagged: 40"]
    C -->|"40 of 135 fail"| D
```

- **Route 1:** $1000 \times 0.05 \times 0.80 = 40$
- **Route 2:** $1000 \times 0.135 \times \frac{40}{135} = 40$

Both routes count the **same firms**, so the two products must be equal.

#### From counts to the rule

Let $F$ mean "the supplier fails" and $E$ mean "the supplier is flagged."

**Step 1.** Set the two routes equal:

$$
1000 \times P(F) \times P(E \mid F) = 1000 \times P(E) \times P(F \mid E)
$$

**Step 2.** Divide both sides by 1,000. The size of the group does not matter, only the shares:

$$
P(F) \times P(E \mid F) = P(E) \times P(F \mid E)
$$

**Step 3.** We want $P(F \mid E)$, so divide both sides by $P(E)$. This works as long as $E$ can happen at all:

$$
P(F \mid E) = \frac{P(F) \times P(E \mid F)}{P(E)}
$$

That is **Bayes' rule**. For the suppliers:

$$
P(F \mid E) = \frac{0.05 \times 0.80}{0.135} \approx 0.296
$$

About **29.6%** of flagged suppliers fail, which matches $40/135$ from the table.

#### Naming the parts

Now replace "fails" with any claim $H$ that might be true (your **hypothesis**), and let $E$ be what you observed (your **evidence**).

| Name | Symbol | Plain meaning | Supplier case |
| --- | --- | --- | --- |
| **Prior** | $P(H)$ | probability of the claim before using this evidence | 5% |
| **Likelihood** | $P(E \mid H)$ | how often this evidence appears if the claim is true | 80% |
| **Posterior** | $P(H \mid E)$ | probability of the claim after using this evidence | 29.6% |

The bottom of the fraction, $P(E)$, is all the ways the evidence can show up. You get it by multiplying along each path and then adding across paths:

$$
P(E) = P(H)\,P(E \mid H) + P(\text{not }H)\,P(E \mid \text{not }H)
$$

Here $P(E \mid \text{not }H)$ is the false-alarm rate. It is the likelihood of the evidence if the claim is false. For the suppliers:

$$
P(E) = 0.05 \times 0.80 + 0.95 \times 0.10 = 0.040 + 0.095 = 0.135
$$

**The invariant (what always holds):** the posterior is the true-claim path to the evidence, as a share of all paths to that evidence.

> [!question] Checkpoint  
> Why is the 80% likelihood alone not enough to find the chance that a flagged supplier fails?

> [!check]- Answer & Why  
> The 80% only looks inside the group of failing firms. It says nothing about how large that group is, or how many healthy firms are also flagged. You need the prior and the false-alarm rate to know everyone who ends up in the flagged group.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a strategic bet

A firm may launch a product. Among comparable launches, 20% were profitable. A pilot test met its target in 75% of launches that later proved profitable, and in 25% of those that did not. **This pilot met its target.**

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. State the claim and evidence | $H$: profitable. $E$: pilot met target | Fixes which direction you need |
| 2. Prior | $P(H) = 0.20$ | Start from the reference class |
| 3. True-claim path | $0.20 \times 0.75 = 0.15$ | Profitable **and** pilot passes |
| 4. False-claim path | $0.80 \times 0.25 = 0.20$ | Unprofitable **and** pilot passes |
| 5. All paths to $E$ | $0.15 + 0.20 = 0.35$ | Everyone who passes the pilot |
| 6. Posterior | $0.15 / 0.35 \approx 0.429$ | True-claim share of the passers |

**What it does to the decision:** suppose a launch gains $6M if profitable and loses $3M if not. The break-even probability is $1/3$.

- Before the pilot: $0.20 \times 6 - 0.80 \times 3 = -1.2$, an expected loss of $1.2M.
- After the pilot: using the unrounded posterior $3/7$, $\tfrac{3}{7} \times 6 - \tfrac{4}{7} \times 3 \approx +0.86$, an expected gain of about $0.86M.

The posterior crossed the flip point. Still, if losing $3M would ruin the firm, a positive expected value is not enough to justify the launch.

#### Your turn: faded example

> [!question] Complete steps 3 to 6  
> A drought occurs in 10% of comparable seasons. A certain ocean-temperature signal appeared before 70% of drought seasons and before 20% of non-drought seasons. **The signal has appeared.**
>
> 1. $H$: drought. $E$: signal appears.
> 2. Prior: $P(H) = 0.10$
> 3. True-claim path: ___
> 4. False-claim path: ___
> 5. $P(E)$: ___
> 6. Posterior: ___

> [!check]- Answer & Why  
> 3. $0.10 \times 0.70 = 0.07$  
> 4. $0.90 \times 0.20 = 0.18$. Use $0.90$ because these are the seasons **without** drought.  
> 5. $0.07 + 0.18 = 0.25$  
> 6. $0.07 / 0.25 = 0.28$
>
> **Why:** The signal raises the probability of drought from 10% to 28%. Drought is still less likely than not, because most appearances of the signal come from the much larger group of non-drought seasons.

#### Misconception repair: "Striking evidence makes the prior irrelevant"

The tempting thought is: "The detector is 99% accurate and it sounded, so forget the background rate."

Keep the detector from the leak example fixed and change **only the prior**:

| Prior | Posterior after the same alarm |
| --- | --- |
| 0.01% | about 0.98% |
| 1% | 50% |
| 10% | about 91.7% |
| 50% | 99% |

The evidence matters a great deal, since it raises every prior in this table. But **where you end up depends on where you started**.

This also separates confidence from accuracy. If you said "I am 99% sure" after every alarm at Plant A, you would be right less than 1% of the time. That is a very large **calibration gap**, however convincing each alarm felt.

**One limiting case:** if a piece of evidence *never* appears when the claim is false, the false-claim path is zero. Then the posterior is 100% for any prior above zero (provided the evidence can appear when the claim is true). "Very rare false alarms" is different from "no false alarms," as Plant A shows.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without copying the formula from above, explain why $P(H) \times P(E \mid H)$ must equal $P(E) \times P(H \mid E)$. Then rearrange it to get the posterior.

> [!check]- Answer & Why  
> Both products give the share of all cases where the claim is true **and** the evidence appears. One first picks the cases where the claim is true, then those with the evidence. The other picks the evidence cases first, then those where the claim is true. The order of sorting cannot change which cases are in the overlap. Dividing by $P(E)$ gives:
>
> $$
> P(H \mid E) = \frac{P(H)\,P(E \mid H)}{P(E)}
> $$

> [!question] 2. Apply it to a new memo  
> A memo says: "Our monitor flags 95% of intrusions. It flagged this server, so there is a 95% chance of an intrusion."
>
> For comparable server-days, 2% have an intrusion. The monitor also flags 5% of server-days with no intrusion.
>
> - **a.** What is the posterior?
> - **b.** An investigation costs $2,000. An intrusion that is not investigated costs $100,000. Assume investigating always prevents that loss, and compare expected costs. Should you investigate?
> - **c.** With the same monitor, what prior would make the posterior exactly 50%?

> [!check]- Answer & Why  
> **a.** True-claim path: $0.02 \times 0.95 = 0.019$. False-claim path: $0.98 \times 0.05 = 0.049$. Posterior: $0.019 / 0.068 \approx 27.9\%$.
>
> The memo confused $P(E \mid H)$, which is 95%, with $P(H \mid E)$, which is about 28%.
>
> **b.** Yes. Not investigating has an expected loss of about $0.279 \times 100{,}000 \approx 27{,}900$ dollars, far above the $2,000 cost. The flag is probably false, yet acting on it is still the better decision. "Probably false" and "safe to ignore" are different judgments.
>
> **c.** A 50% posterior means the two paths are equal. Let $p$ be the prior:
>
> $$
> 0.95p = 0.05(1 - p)
> $$
>
>
>
> $$
> 0.95p = 0.05 - 0.05p
> $$
>
>
>
> $$
> p = 0.05
> $$
>
> A prior of **5%** is needed. Below that, false flags outnumber real ones.

**Ready to move on?** You should be able to rebuild the rule from the two counting routes and solve question 2 without looking back. If the bottom of the fraction was the sticking point, redraw the four-cell table and add up everyone who shows the evidence.

### Retention Anchors

**Core primitives**

- **Prior** $P(H)$: where you start before this evidence.
- **Likelihood** $P(E \mid H)$: how expected the evidence is if the claim is true.
- **Posterior** $P(H \mid E)$: where you end up after the evidence.

**Causal links**

- Same overlap counted two ways → the two products are equal → divide by $P(E)$ → Bayes' rule.
- With both likelihoods fixed (and above zero), a lower prior gives a lower posterior, for any prior between 0 and 1.
- More false alarms, with everything else fixed, → a larger $P(E)$ → a lower posterior.

**Boundary conditions**

- $P(E)$ must be above zero.
- A prior of exactly 0 or 1 stays there, whatever possible evidence arrives.
- The prior and the likelihoods should describe the same kind of case as the one you are judging.
- The arithmetic is exact, but the answer is only as good as its inputs. A poor reference class or deep uncertainty can make a precise-looking posterior misleading.

**Memo test:** when you read "X% of bad outcomes showed this warning," ask two things: *How common is the bad outcome?* and *How often does the warning appear without it?*
