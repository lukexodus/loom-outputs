## Chains of Evidence and Echoes

### Advance Organizer

**Where you are.** In this chapter you turn counts into updated beliefs. So far, you have updated a belief using **one** piece of evidence. Real memos pile up many reports, and this unit shows how to combine them without fooling yourself.

**Two quick refreshers:**

- **Odds and likelihood ratios (ch04.it03):** new odds = old odds × likelihood ratio (LR), where LR is how many times more likely the evidence is if the claim is true than if it is false.
- **Paths (ch02.it02):** multiply the chances along a path, and add the totals of separate paths that lead to the same result.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Sequential updating** | Updating on one report, then using that answer as the starting point for the next |
| **Independent evidence** | A new report that checks the claim in its own way, without leaning on the earlier report |
| **Double counting** | Taking credit twice for the same underlying observation |

All scenarios and numbers below are invented for teaching.

> [!question] Entry Prediction  
> Among suppliers in a certain position, 1 in 10 fail within a year. A report saying "this supplier is in trouble" appears for 80% of suppliers that do fail, and for 20% of those that do not.
>
> Your inbox holds **five** such reports about one supplier. Write down your estimate of the chance of failure:
>
> 1. if the five come from five separate investigations;
> 2. if one analyst investigated and four others repeated the analyst.

> [!check]- Answer & Why  
> The starting odds are 1 : 9, and each separate investigation has LR = 0.80 / 0.20 = 4.
>
> 1. **Five separate investigations:** $1:9$ times $4^5 = 1024$ gives $1024:9$, about **99.1%**.
> 2. **One analyst, four repeats:** $1:9$ times $4$ gives $4:9$, about **30.8%**.
>
> The inbox looks the same in both cases. What differs is how many times reality was actually checked.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two inspectors and 1,000 bridges

Among bridges flagged for review, 1 in 10 has a serious crack.

- **Inspector A** looks at the surface. She flags 80% of cracked bridges and 20% of sound ones.
- **Inspector B** uses ultrasound and does not see A's notes. He flags 90% of cracked bridges and 15% of sound ones.

Both flag your bridge. Count it out with 1,000 bridges.

```mermaid
flowchart TD
  S["1,000 bridges"] --> C["100 cracked"]
  S --> N["900 sound"]
  C --> CA["A flags 80"]
  N --> NA["A flags 180"]
  CA --> CAB["B also flags 72"]
  NA --> NAB["B also flags 27"]
```

After A alone, 80 of the 260 flagged bridges are cracked: **30.8%**.

After both, 72 of the 99 flagged bridges are cracked: **72.7%**.

#### Representational: the answer becomes the next starting point

Your belief after A (the **posterior**) becomes your **prior** for B.

```mermaid
flowchart LR
  P0["Prior odds 1 : 9 (10%)"] -->|"A flags: x 4"| P1["Odds 4 : 9 (30.8%)"]
  P1 -->|"B flags: x 6"| P2["Odds 24 : 9 (72.7%)"]
```

B's likelihood ratio is $0.90 / 0.15 = 6$. The odds give $24/(24+9) = 72.7\%$, which matches the count.

#### A check you must not skip

Why was it fair to use B's usual rates **after** A had already flagged? Split B's results by what A said:

| True state | What A said | Bridges | B flags | B's flag rate |
| --- | --- | --- | --- | --- |
| Cracked | flag | 80 | 72 | 90% |
| Cracked | clear | 20 | 18 | 90% |
| Sound | flag | 180 | 27 | 15% |
| Sound | clear | 720 | 108 | 15% |

Once you fix whether the bridge is really cracked, A's answer makes **no difference** to B's flag rate. That is what **independent evidence** means here.

#### Abstract: the invariant rule

Write $R_1$ for the first report and $R_2$ for the second. Write $T$ for "the claim is true" and $F$ for "the claim is false".

$$
\text{posterior odds} = \text{prior odds} \times LR_1 \times LR_{2\mid 1}
$$

$$
LR_{2\mid 1} = \frac{P(R_2 \mid T,\ R_1)}{P(R_2 \mid F,\ R_1)}
$$

Read $LR_{2\mid 1}$ as "how much report 2 tells me **now that I already have** report 1".

- If the reports are independent once the truth is fixed, then $LR_{2\mid 1} = LR_2$.
- If report 2 simply copies report 1, then $LR_{2\mid 1} = 1$. Multiplying by 1 changes nothing.

---

### First-Principles Mechanism & Misconceptions

#### Why the ratios multiply

The chance of seeing both reports is a path: first $R_1$, then $R_2$ **given** $R_1$. You multiply along it, once for the "true" world and once for the "false" world. Dividing the two gives:

$$
\frac{P(R_1 \mid T)\times P(R_2 \mid T, R_1)}{P(R_1 \mid F)\times P(R_2 \mid F, R_1)} = LR_1 \times LR_{2\mid 1}
$$

So the rule is the path rule applied twice. The condition "given $R_1$" is where echoes get caught. If $R_2$ is certain to appear whenever $R_1$ appears, then both $P(R_2 \mid T, R_1)$ and $P(R_2 \mid F, R_1)$ equal 1, and their ratio is 1.

#### Misconception: "Five reports saying the same thing are five pieces of evidence"

> [!question] Predict  
> One analyst flags a supplier. Four websites then repeat the analyst, word for word, every time. Out of 1,000 suppliers, how many healthy ones does the fourth repeat rule out?

> [!check]- Answer & Why  
> **None.** See the count below. A repeat appears exactly when the original appears, so it cannot separate any failing supplier from any healthy one.

**Refute it by counting:**

| Stage | Failing suppliers left | Healthy suppliers left | Chance of failure |
| --- | --- | --- | --- |
| Start | 100 | 900 | 10% |
| Analyst flags | 80 | 180 | 30.8% |
| Repeat 1 | 80 | 180 | 30.8% |
| Repeat 4 | 80 | 180 | 30.8% |

**Repair:** evidence works by **filtering**. A report moves you only if it removes a larger share of one group than of the other. So count **origins**, not messages.

#### Misconception: "I feel surer, so I am more accurate"

Counting all five as separate makes you say 99.1%. Among suppliers with that inbox, only 30.8% fail. Your confidence rose by about 68 points and your hit rate did not move. That is a large **calibration gap**, created entirely by bookkeeping.

#### Boundary conditions

**1. Independent reports still tend to agree.** In the bridge example, B flags 22.5% of all bridges, but about 38% of bridges A flagged. That happens because both inspectors respond to the same real cracks. Agreement alone does **not** prove copying. The test is whether A's answer changes B's flag rate **after the truth is fixed**.

**2. Partial copying earns partial credit.** Suppose a second reporter copies the first with chance $c$, and otherwise checks alone (80% detection, 20% false alarm). Given that the first said "trouble":

$$
LR_{2\mid 1} = \frac{c + (1-c)\times 0.80}{c + (1-c)\times 0.20}
$$

| Chance of copying, $c$ | 0 | 0.5 | 0.9 | 1 |
| --- | --- | --- | --- | --- |
| LR of the second "trouble" | 4.00 | 1.50 | 1.07 | 1.00 |

Copying half the time cuts the LR from 4 to 1.5, well below the halfway figure of 2.5. So do not discount by guessing "half as much".

**3. Disagreement from a sometime-copier counts in full.** If the $c = 0.5$ reporter says "no trouble" after the first said "trouble", that cannot be a copy. It must be a real check, so it carries the full LR for a "no": $0.20 / 0.80 = 0.25$.

**4. Two people can share one source.** Two engineers who read the same faulty gauge did separate work, but the gauge's error reaches both. Trace back to the **observation**, not the author.

#### Worked Example: the supplier memo

**Situation.** A memo says: "Six reports indicate our supplier will fail. Switch now." Switching to a backup costs $40,000. If the supplier fails and you have not switched, you lose $100,000. Assume switching prevents that loss entirely. The base rate of failure is 10%.

**Step 1: Start from the reference class.** Prior odds are 1 : 9. *Why:* the outside view comes before the details of this case.

**Step 2: Trace every report to its origin.** *Why:* the number of messages tells you nothing until you know who actually observed something.

```mermaid
flowchart LR
  O1["Analyst's own study"] --> W["Trade website"]
  W --> NP["Newspaper"]
  NP --> CS["Consultant slide"]
  CS --> CM["Colleague's message"]
  O2["Your staff's warehouse visit"] --> V["Visit note: shelves half empty"]
```

There are six messages but only **two origins**.

**Step 3: Give one LR to each origin.** The analyst has LR 4. Half-empty shelves appear for 60% of failing suppliers and 20% of healthy ones, so LR = 3. Each pure repeat gets LR 1.

**Step 4: Check that the two origins are separate.** Your staff counted stock themselves, and among suppliers with the same true fate, the analyst's warning does not change what is on the shelves (our assumption). *Why this matters:* a visit **prompted** by a report is not a copy of it, as long as the finding comes from fresh observation.

**Step 5: Chain the updates.**

$$
1:9 \;\xrightarrow{\times 4}\; 4:9 \;\xrightarrow{\times 3}\; 12:9
$$

The chance of failure is $12/21 = 57.1\%$.

**Step 6: Decide.** The break-even probability is $40{,}000 / 100{,}000 = 40\%$. Since 57.1% is above it, **switch**. The expected loss from staying is about $57,100, compared with $40,000 to switch.

**What the echoes would have done.** Before the visit, the honest figure was 30.8%, below break-even, so the right choice was to stay. Counting all five analyst-derived messages gives 99.1% and says switch. Here double counting does more than inflate a number: it **flips the decision**.

#### Faded Example: the freezer alarm

A vaccine freezer may have failed overnight. The prior is 1 in 20. You have three reports:

- A temperature sensor alarm, which sounds in 90% of real failures and 10% of normal nights.
- A guard's note, "the alarm went off", based only on hearing that alarm. Assume he writes it whenever it sounds.
- A separate chemical indicator on the vials, which changes colour in 75% of real failures and 5% of normal nights.

> [!question] Fill the blanks  
> Prior odds = ___ : ___. Sensor LR = ___. Guard's LR given the alarm = ___. Indicator LR = ___. Posterior probability = ___.

> [!check]- Answer & Why
>
> - Prior odds are **1 : 19**, because 1 in 20 means 1 failure for every 19 normal nights.
> - Sensor LR = $0.90/0.10 =$ **9**.
> - Guard's LR = **1**. His note is certain once the alarm sounds, whether or not the freezer failed.
> - Indicator LR = $0.75/0.05 =$ **15**. It reacts to heat through its own chemistry.
> - Posterior odds = $1 \times 9 \times 15 : 19 = 135 : 19$, so the probability is $135/154 =$ **87.7%**.
>
> Treating the guard as a second alarm would give $1215:19$, about 98.5%.

---

### Contrasting Cases

| Case | What you see | What is underneath | How to update |
| --- | --- | --- | --- |
| **A.** Two auditors each sample different files | Two findings | Two separate observations | Multiply both LRs, after checking independence |
| **B.** Twelve outlets reprint one press release | Twelve headlines | One origin | Apply one LR |
| **C.** Two analysts build models from the same survey | Two different-looking reports | Shared data, partly separate judgement | First LR in full, a smaller $LR_{2\mid 1}$ for the second |
| **Non-example of echo:** two witnesses at different windows give matching accounts | Suspiciously similar stories | Both saw the same real event | Agreement is not copying; check whether they talked first |

**When you cannot tell**, compute it both ways: once with one origin, once with two independent origins. If both answers fall on the same side of break-even, act. If they straddle it, tracing the source is worth the effort before you decide.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> A colleague says, "I updated on report 1, so now I just multiply by report 2's usual likelihood ratio." What must you ask first, and why?

> [!check]- Answer & Why  
> Ask: **"Once I know whether the claim is true or false, does report 1 change the chance of getting report 2?"**
>
> The correct multiplier is $LR_{2\mid 1}$, which conditions on report 1. It equals the usual LR only when the answer is no. If report 2 leans on report 1, the usual LR claims credit for information you already used.

> [!question] 2. Discrimination  
> Which pairs deserve two **full** likelihood ratios?  
> (a) A lab test, and a doctor's letter quoting that lab test.  
> (b) A soil sample and an aerial photo, analyzed by teams that did not confer.  
> (c) Two forecasters who both rely entirely on one government dataset.  
> (d) Two customers who each tested the product and never spoke.

> [!check]- Answer & Why  
> **(b) and (d)**, assuming the methods share no hidden source of error.
>
> (a) is a pure repeat, so the letter has LR 1. (c) shares its underlying observation: the second forecaster may add some judgement, but cannot add a second look at the world.

> [!question] 3. Novel transfer: judge this risk memo  
> "**Four sources say the borrower will default, plus payment data. Sell the loan.**"
>
> - Base rate of default: 1 in 25.
> - An audit of the borrower's cash accounts raises a flag (LR 8).
> - A ratings newsletter cites the audit, a news article cites the newsletter, and a board member repeats the article.
> - A supplier's own records show late payments (LR 3), gathered separately.
>
> Selling now costs you $600,000. Holding a loan that defaults costs $1,000,000. You can absorb either loss.
>
> What is the probability of default, what should you do, and how much independent content would the newsletter need to change your choice?

> [!check]- Answer & Why  
> **Origins:** two (the audit and the supplier records).
>
> **Update:** $1:24 \;\times 8 \times 3 = 24:24$, so the probability is **50%**.
>
> **Decision:** break-even is $600{,}000/1{,}000{,}000 = 60\%$. Since 50% is below it, **hold**. The expected loss from holding is $500,000, less than the $600,000 cost of selling.
>
> **The memo's error:** treating all four as full evidence gives $1:24 \times 8^4 \times 3 = 512:1$, about 99.8%, and says sell.
>
> **Flip point:** 60% means odds of 1.5 : 1, and you are at 1 : 1. The newsletter would need $LR_{2\mid 1}$ above **1.5**. So ask whether its authors checked anything themselves.
>
> **Why "you can absorb either loss" matters:** if losing $1,000,000 would ruin you, comparing expected losses would not be enough.

> [!question] 4. Spiral link: paths and combined forecasts  
> (a) Using paths, find the chance that **both** bridge inspectors flag a randomly chosen bridge.  
> (b) Five forecasters say 30%, but four copied the first. A sixth, working separately, says 60%. What is wrong with a plain average of all six, and what would be better?

> [!check]- Answer & Why  
> **(a)** Cracked path: $0.10 \times 0.80 \times 0.90 = 0.072$. Sound path: $0.90 \times 0.20 \times 0.15 = 0.027$. Add the two paths: **0.099**, or 99 bridges in 1,000.
>
> **(b)** The plain average is $(5 \times 30 + 60)/6 = 35\%$, which gives one view five votes. Averaging **by origin** gives $(30 + 60)/2 = 45\%$. The same question, "where did this come from?", protects both averaging and updating.
>
> Note that you average several **probability forecasts** of one question, while you multiply likelihood ratios for separate **observations**.

---

### Retention Anchors

**Primitives**

- Today's posterior is the next report's prior.
- The second multiplier is $LR_{2\mid 1}$: what report 2 adds beyond report 1.
- A pure repeat has LR 1.

**Causal edges**

- Separate observation → filters the cases again → belief moves.
- Copied report → filters nothing new → belief should stay put.
- Counting copies → confidence rises, accuracy does not → decisions can flip.

**Refuted**

- ✗ "Five matching reports are five pieces of evidence." Count origins.
- ✗ "Agreement proves copying." Honest, separate checks of a real thing also agree.
- ✗ "Two different authors means independent." Trace to the observation.
- ✗ "Feeling surer means being more accurate."

**Memo habit:** *Who actually looked, and at what?*
