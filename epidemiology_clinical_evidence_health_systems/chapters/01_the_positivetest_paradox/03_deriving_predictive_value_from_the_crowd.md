## Deriving Predictive Value From the Crowd

### Advance Organizer

**Goal.** Starting from a crowd of people, you will build the formulas that answer the question a patient actually asks: *"My result came back. How likely is it to be right?"* You will derive them, so there is nothing to memorise.

**What you already have**

- **Naming a test's hits and misses:** sick people split into true positives and false negatives, and healthy people split into false positives and true negatives. **Sensitivity** is the share of sick people who test positive, and **specificity** is the share of healthy people who test negative.
- **Two ways to compare:** subtracting gives the gap between two numbers, while dividing gives how big one is relative to the other.
- **The "of those" move:** every share is *of* some particular group.

**When this procedure applies.** Use it when you know three things: the test's sensitivity, its specificity and the **prevalence** (the share of the tested crowd that has the condition). Earlier you saw that a "99% accurate" test can usually be wrong when it says positive. Now you will build the machinery that shows why.

> [!question] Entry Prediction  
> A **screening test** (a test offered to people who have no symptoms) has 90% sensitivity and 95% specificity. In the crowd being screened, 2% have the disease. These are invented teaching numbers.
>
> Of the people who test **positive**, roughly what share are sick: 95%, 90%, 50% or 27%? Commit to one before opening.

> [!check]- Answer & Why  
> **About 27%.** Choosing 90% swaps two different groups. The 90% is a share *of sick people*, but the question asks for a share *of positive results*. Healthy people vastly outnumber sick people here, so even a small slice of them testing positive produces more positives than the sick group does.

### Conceptual Why + Worked Example

#### Why count heads first

Sensitivity and specificity start from the **truth**: "Take people who are sick (or healthy). What does the test say?"

A person holding a result has the opposite problem. They know what the test said and want the truth. So the group underneath the division line has to change from *a truth group* to *a result group*. A head count lets you make that switch, because you can sort the same people both ways.

#### Step 1: Build the crowd

Screen 10,000 imaginary people with the test above.

| Step | Head count | Why this step |
| --- | --- | --- |
| Sick | 2% of 10,000 = **200** | Prevalence splits the crowd first |
| Healthy | 10,000 − 200 = **9,800** | Everyone else |
| True positives | 90% of 200 = **180** | Sensitivity acts only on the sick |
| False negatives | 200 − 180 = **20** | The sick people it missed |
| True negatives | 95% of 9,800 = **9,310** | Specificity acts only on the healthy |
| False positives | 9,800 − 9,310 = **490** | The healthy people it flagged |

#### Step 2: Regroup by result

```mermaid
flowchart TD
    A["10,000 people screened"] --> S["200 sick"]
    A --> H["9,800 healthy"]
    S -->|"90%"| TP["180 true positives"]
    S -->|"10%"| FN["20 false negatives"]
    H -->|"5%"| FP["490 false positives"]
    H -->|"95%"| TN["9,310 true negatives"]
    TP --> POS["All positives: 670"]
    FP --> POS
    FN --> NEG["All negatives: 9,330"]
    TN --> NEG
```

The top half of the diagram sorts people by truth. The bottom half takes the same four groups and pools them by result.

#### Step 3: Read across results, not down truth

|  | Truly sick | Truly healthy | **Row total** |
| --- | --- | --- | --- |
| **Test positive** | 180 | 490 | **670** |
| **Test negative** | 20 | 9,310 | **9,330** |
| **Column total** | **200** | **9,800** | **10,000** |

In this layout:

- **Reading down a truth column** fixes what is true. 180 of 200 is sensitivity, and 9,310 of 9,800 is specificity.
- **Reading across a result row** fixes what the test said. This gives the two new measures.

**Positive predictive value (PPV):** of those who test positive, the share who really have the condition.

$$
\text{PPV} = \frac{180}{180 + 490} = \frac{180}{670} \approx 26.9\%
$$

**Negative predictive value (NPV):** of those who test negative, the share who really do not have it.

$$
\text{NPV} = \frac{9{,}310}{9{,}310 + 20} = \frac{9{,}310}{9{,}330} \approx 99.8\%
$$

So in this crowd a positive result is wrong about 73 times in 100, while a negative result is wrong only about 2 times in 1,000.

#### Step 4: Replace the numbers with names

Now repeat the same head count with symbols. Let $N$ be the crowd size and "prev" the prevalence.

| Line | Group | Head count | Where it comes from |
| --- | --- | --- | --- |
| 1 | Sick | $\text{prev} \times N$ | Share sick, of the crowd |
| 2 | Healthy | $(1-\text{prev}) \times N$ | The rest of the crowd |
| 3 | True positives | $\text{sens} \times \text{prev} \times N$ | Of the sick, those caught |
| 4 | False negatives | $(1-\text{sens}) \times \text{prev} \times N$ | Of the sick, those missed |
| 5 | True negatives | $\text{spec} \times (1-\text{prev}) \times N$ | Of the healthy, those cleared |
| 6 | False positives | $(1-\text{spec}) \times (1-\text{prev}) \times N$ | Of the healthy, those flagged |

**Line 7.** PPV is true positives over all positives, so put line 3 over lines 3 plus 6:

$$
\text{PPV} = \frac{\text{sens} \times \text{prev} \times N}{\text{sens} \times \text{prev} \times N + (1-\text{spec}) \times (1-\text{prev}) \times N}
$$

**Line 8.** Every term has $N$ in it. Dividing top and bottom by $N$ leaves the share unchanged:

$$
\boxed{\text{PPV} = \frac{\text{sens} \times \text{prev}}{\text{sens} \times \text{prev} + (1-\text{spec}) \times (1-\text{prev})}}
$$

The crowd of 10,000 was only scaffolding. Screening 500 or 5 million people with the same mix gives the same PPV.

**Lines 9 and 10.** NPV is true negatives over all negatives, so put line 5 over lines 5 plus 4, then cancel $N$:

$$
\boxed{\text{NPV} = \frac{\text{spec} \times (1-\text{prev})}{\text{spec} \times (1-\text{prev}) + (1-\text{sens}) \times \text{prev}}}
$$

**Check against the head count:** $\frac{0.90 \times 0.02}{0.90 \times 0.02 + 0.05 \times 0.98} = \frac{0.018}{0.067} \approx 26.9\%$. It matches.

#### A tempting idea that fails: "the kit has a predictive value"

It is natural to think PPV is printed into the test, like the volume of a medicine bottle. Keep the same kit (90% and 95%) and change only the crowd, so that 20% are sick instead of 2%.

| Out of 10,000 | 2% sick | 20% sick |
| --- | --- | --- |
| True positives | 180 | 1,800 |
| False positives | 490 | 400 |
| **PPV** | **26.9%** | **81.8%** |
| **NPV** | **99.8%** | **97.4%** |

PPV rose by about 55 percentage points, roughly tripling, although nothing about the kit changed. The formula shows why: **prev** appears inside it. A predictive value belongs to **a test used on a particular crowd**.

### Faded Example

A pharmacy offers a rapid test for an infection (invented numbers). Sensitivity is 80%, specificity is 90%, and 10% of the people who come in for it are infected.

> [!question] Fill in blanks ① to ⑨  
> Use a crowd of 1,000. The first split is done: **100 infected** and **900 not infected**.
>
|  | Infected | Not infected | Row total |
| --- | --- | --- | --- |
| **Positive** | ① | ② | ⑤ |
| **Negative** | ③ | ④ | ⑥ |
| **Column total** | 100 | 900 | 1,000 |
>
> ⑦ PPV = ___ / ___ = ___%
>
> ⑧ NPV = ___ / ___ = ___%
>
> ⑨ In symbols, using sens, spec and prev: NPV = ___ / (___ + ___)

> [!check]- Answer & Why
>
> - **① 80:** 80% of the 100 infected.
> - **③ 20:** the infected people who were missed, 100 − 80.
> - **④ 810:** 90% of the 900 not infected.
> - **② 90:** the rest of that group, 900 − 810.
> - **⑤ 170 and ⑥ 830:** add *across*, because a result group contains both infected and uninfected people.
> - **⑦** 80 / 170 ≈ **47.1%**. A positive result here is slightly more likely to be wrong than right.
> - **⑧** 810 / 830 ≈ **97.6%**.
> - **⑨** spec × (1 − prev) over [spec × (1 − prev) + (1 − sens) × prev]. The first piece is the true negatives and the second is the false negatives, each per person in the crowd.

### Boundary Conditions & Failure Modes

**The arithmetic is exact, but its inputs may not fit**

- **Wrong crowd.** The prevalence must describe people like those actually being tested. A figure for a whole country may be far from the share among people who walk into one clinic.
- **Assumed test performance.** The method takes sensitivity and specificity as given for these people. It cannot check that for you.
- **Small studies.** A PPV counted from a handful of positive results can swing widely through random variation.

**Edges worth testing**

| Situation | What happens | Why |
| --- | --- | --- |
| Nobody is sick (prev = 0), spec below 100% | PPV = 0 | Every positive is false |
| Everyone is sick (prev = 1), sens below 100% | NPV = 0 | Every negative is false |
| Specificity = 100%, at least one true positive | PPV = 100% | The false-positive group is empty |
| Nobody tests positive | PPV has no value | There is no group to take a share of |

**Reading traps**

- **Flipped tables.** Some tables put truth in the rows. Then "across" and "down" swap, so check the labels. The rule that never changes: predictive values divide by a **result group**.
- **A high NPV can flatter the test.** In the 2% crowd, 98% were healthy before anyone was tested. An NPV of 99.8% is a gain of 1.8 points over that starting share.
- **Rounding.** A small crowd can produce fractions of a person. Use a bigger crowd or keep the decimals, and round at the end.

**What these numbers cannot tell you.** A high PPV or NPV does not show that screening saves lives. No line in the derivation asks what happens after the result: whether anything useful can be done, or whether false alarms cause harm. Those need separate evidence.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> Without scrolling up, take a condition with 4% prevalence and a test with 95% sensitivity and 90% specificity.
>
> 1. Build the head count.
> 2. Calculate PPV and NPV.
> 3. Derive the PPV formula in symbols, and say why the crowd size disappears.

> [!check]- Answer & Why  
> **Head count, using 1,000 people:** 40 sick and 960 healthy. True positives are 38 and false negatives 2. True negatives are 864 and false positives 96.
>
> **PPV** = 38 / (38 + 96) = 38 / 134 ≈ **28.4%**. The healthy group is 24 times the size of the sick group, so its 10% error rate outnumbers the true hits.
>
> **NPV** = 864 / (864 + 2) = 864 / 866 ≈ **99.8%**. Very few negatives come from sick people.
>
> **Derivation:** true positives = sens × prev × N, and false positives = (1 − spec) × (1 − prev) × N. PPV is the first divided by the sum of both. N is in every term, so it cancels, leaving a result that depends on the mix of the crowd and not its size.

> [!question] Problem 2: A new setting  
> A health insurer proposes software that checks clinic claims. The seller says it "catches 90% of fraudulent claims and passes 97% of honest ones." The insurer plans to **refuse payment automatically** on every flagged claim. Suppose 1% of claims are fraudulent (invented numbers).
>
> Judge the proposal. Which figure matters to a clinic whose claim was refused, and what is it? What does a passed claim tell you? Is there a problem with who gains?

> [!check]- Answer & Why  
> **Translate first:** "fraudulent" plays the role of "sick" and "flagged" the role of "positive". So sens = 90%, spec = 97% and prev = 1%.
>
> **Of 10,000 claims:** 100 are fraudulent, giving 90 flagged and 10 passed. The 9,900 honest claims give 297 flagged and 9,603 passed.
>
> **PPV** = 90 / 387 ≈ **23.3%**. This is the figure that matters after a refusal. About **77% of refused claims would be honest**. The seller's 90% is read down the fraud column, so it does not describe refusals.
>
> **NPV** = 9,603 / 9,613 ≈ **99.9%**. A passed claim is very unlikely to be fraudulent, although most claims were honest to begin with (99%).
>
> **Who gains:** if the insurer keeps the money from every refusal, including the wrong ones, it has a weak incentive to find its own mistakes, while honest clinics carry the cost. These figures do not support automatic refusal.

### Retention Anchors

**Decision triggers**

- "I got this result. Is it true?" calls for a predictive value.
- "Our test detects 90% of cases" is sensitivity, which does not answer that question.
- A predictive value quoted without a crowd should prompt you to ask: *"Among whom?"*

**The procedure**

1. Pick a crowd.
2. Split it by truth, using prevalence.
3. Split each truth group by result, using sensitivity and specificity.
4. Pool the people who share a result.
5. Divide the correct ones by everyone in that pool.

**Invariants**

- The four boxes add up to the whole crowd.
- PPV = true positives ÷ **all positives**.
- NPV = true negatives ÷ **all negatives**.
- Crowd size cancels out, but prevalence does not.

**Common error traps**

- Reading sensitivity as PPV, or specificity as NPV.
- Using (1 − sens) for false positives. False positives come from healthy people, so they need (1 − spec).
- Forgetting to multiply each error rate by the size of its own group.
- Carrying a PPV from one crowd to another.
