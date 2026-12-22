## The Rare-Condition Test in 10,000 People

All conditions, tests and numbers in this unit are invented for practice.

### Advance Organizer

**Where you are.** You can already restrict a sample space to compute $P(A \mid B)$, and you know that $P(A \mid B)$ and $P(B \mid A)$ can differ. This unit uses both to answer one practical question: **a test came back positive, so what is the chance the condition is really there?**

**The problem it solves.** A test maker can tell you how often the test says "positive" for people who have a condition. A person holding a positive result wants the reverse: how often people with a positive result have the condition.

**Three refreshers, one sentence each:**

- A fraction of a fraction is a multiplication: 99% of 1% of a group is $0.99 \times 0.01$ of the group.
- $P(A \mid B)$ and $P(B \mid A)$ have the same overlap on top but divide by different reference wholes.
- A total rate across groups is each group's rate weighted by that group's share.

**Words for this unit.** A test is **positive** when it says "the condition is here" and **negative** when it says it is not.

| Term | Plain meaning | Reference whole (what you divide by) | Symbol |
| --- | --- | --- | --- |
| **Prior** (base rate) | Share who have the condition *before* seeing any test result | Everyone in the population | $P(C)$ |
| **Sensitivity** | Share who test positive, among those **with** the condition | People with the condition | $P(+ \mid C)$ |
| **False-positive rate** | Share who test positive, among those **without** it | People without the condition | $P(+ \mid \text{no } C)$ |
| **Posterior** | Share who have the condition, among those **who tested positive** | People with a positive result | $P(C \mid +)$ |

> [!question] Entry Prediction  
> In a population, 1 in 100 people has a condition. A leaflet calls its test "99% accurate", which here means two things:
>
> - It is positive for 99 of every 100 people who have the condition.
> - It is positive for 1 of every 100 people who do not.
>
> One person is picked at random from this population, tested, and gets a positive result. Write down your guess for the chance that they have the condition.

> [!check]- Answer & Why  
> **50%.** Many people answer 99%. But 99% describes people who *have* the condition. The people with a positive result also include healthy people flagged by mistake, and there are far more healthy people to begin with. Keep your guess and compare it with the count below.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Worked example by counting

Imagine exactly 10,000 people who match the rates perfectly.

**Step 1. Split by the truth first.**  
1% of 10,000 = **100 have the condition**, so **9,900 do not**.  
*Why first:* the prior applies to everyone, while each test rate applies only inside one of these two groups.

**Step 2. Apply the test inside each group.**

- With the condition: 99% of 100 = **99 positive**, and 1 negative.
- Without it: 1% of 9,900 = **99 positive**, and 9,801 negative.

*Why:* each rate has its own reference whole. The 1% is 1% of 9,900, not of 10,000.

**Step 3. Keep only the positive results.**  
$99 + 99 = 198$ people.  
*Why:* you have learned that the result is positive, so the 9,802 negative people are no longer possible cases.

**Step 4. Ask what share of those left have the condition.**

$$
P(C \mid +) = \frac{99}{198} = 0.5
$$

*Why:* this is $P(A \mid B) = P(A \text{ and } B) / P(B)$, written in head counts.

#### Stage 2: See it three ways

**Count tree**

```mermaid
flowchart TD
  A["10,000 people"] -->|"1% have it"| B["100 with condition"]
  A -->|"99% do not"| C["9,900 without"]
  B -->|"99% positive"| D["99 positive and have it"]
  B -->|"1% negative"| E["1 negative, missed"]
  C -->|"1% positive"| F["99 positive by mistake"]
  C -->|"99% negative"| G["9,801 negative"]
  D --> H["198 positives"]
  F --> H
  H --> I["99 of 198 have it = 50%"]
```

**Icon grid**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 540" width="100%" style="max-width:480px" role="img" aria-label="Grid of 10,000 people where the positives with and without the condition form two strips of equal size">  
<title>Icon grid of 10,000 people (svg_diagram)</title>  
<text x="40" y="22" font-size="15" fill="`#888888`">10,000 people, one dot each (svg_diagram)</text>  
<text x="40" y="42" font-size="12" fill="`#888888`">Left column: 100 with condition. Other 99 columns: 9,900 without.</text>  
<rect x="40" y="50" width="400" height="400" fill="url(#people10k)" stroke="`#888888`" />  
<rect x="40" y="50" width="4" height="396" fill="`#e8710a`" />  
<rect x="40" y="446" width="4" height="4" fill="`#9334e6`" />  
<rect x="44" y="50" width="396" height="4" fill="`#1a73e8`" />  
<rect x="40" y="466" width="12" height="12" fill="`#e8710a`" />  
<text x="60" y="477" font-size="13" fill="`#888888`">99 positive, have the condition (vertical strip)</text>  
<rect x="40" y="488" width="12" height="12" fill="`#1a73e8`" />  
<text x="60" y="499" font-size="13" fill="`#888888`">99 positive, do not have it (horizontal strip)</text>  
<rect x="40" y="510" width="12" height="12" fill="`#9334e6`" />  
<text x="60" y="521" font-size="13" fill="`#888888`">1 negative, has the condition (bottom-left dot)</text>  
</svg>

The two coloured strips are the same size. A positive result puts you somewhere on those strips, and half of that area is orange.

**Two-way table**

|  | Positive | Negative | Row total |
| --- | --- | --- | --- |
| **Has condition** | **99** | 1 | 100 |
| **Does not** | 99 | 9,801 | 9,900 |
| **Column total** | 198 | 9,802 | 10,000 |

Look at the top-left cell, 99:

- As a **row share**, $99/100 = 99\%$. That is the sensitivity.
- As a **column share**, $99/198 = 50\%$. That is the posterior.

#### Stage 3: Run the experiment

The counts above assumed the rates come out exactly. Random draws will not be exact, so check what happens with them. This script creates one simulated person at a time.

```python
import random

random.seed(7)                      # same draws each time you run it

def one_person():
    has_condition = random.random() < 0.01
    if has_condition:
        positive = random.random() < 0.99
    else:
        positive = random.random() < 0.01
    return has_condition, positive  # returns two True/False values

positives = 0
positives_with_condition = 0

for trial in range(200_000):
    has_condition, positive = one_person()
    if positive:                    # ignore everyone who tested negative
        positives += 1
        if has_condition:
            positives_with_condition += 1

print(positives_with_condition, positives)
print(positives_with_condition / positives)
```

> [!question] Predict before running  
> Roughly how many positives will there be, and what will the last line be close to? Which line of code does the job of "restrict the sample space"?

> [!check]- Answer & Why  
> Expect roughly **4,000 positives** (198 per 10,000, times 20), about half of them with the condition. The last line should be close to **0.50**, typically within about 0.02. The line `if positive:` restricts the sample space, because only positive people reach either counter. If you change 200,000 to 500, the share can wander much further from 0.50, since only about 10 people would test positive.

#### Stage 4: The invariant rule

Whatever the numbers, the method is the same:

1. Split the population using the **prior**.
2. Apply **sensitivity** to the group with the condition and the **false-positive rate** to the group without.
3. Keep only the positives.
4. Divide:

$$
P(C \mid +) = \frac{\text{positives with the condition}}{\text{positives with the condition} + \text{positives without it}}
$$

#### Faded example: you finish it

> [!question] Fill the blanks  
> Prior 2%, sensitivity 95%, false-positive rate 10%, in 10,000 people.
>
> 1. With the condition: **200**. Without: **9,800**. *(done for you)*
> 2. Positive with the condition: ____
> 3. Positive without it: ____
> 4. All positives: ____
> 5. Posterior: ____

> [!check]- Answer & Why  
> 2. $0.95 \times 200 = 190$, because sensitivity applies only to the 200.  
> 3. $0.10 \times 9{,}800 = 980$, because the false-positive rate applies only to the 9,800.  
> 4. $190 + 980 = 1{,}170$, which is every route to a positive result.  
> 5. $190 / 1{,}170 \approx 16.2\%$. Most positives are mistakes here, although the test catches 95% of real cases.

### First-Principles Mechanism & Misconceptions

#### Why the prior matters so much

The test does not create the two groups. It only takes a slice out of each one. The prior decides how big each group is **before** the slicing.

In the worked example, each set of positives is a fraction of a fraction:

- With condition: 99% of 1% = 0.99% of everyone.
- Without condition: 1% of 99% = 0.99% of everyone.

A large slice of a small group equals a small slice of a large group. That is why the answer is exactly half.

#### Predicting the direction

| Change (others held fixed) | Effect on the counts | Posterior |
| --- | --- | --- |
| Prior goes up | More real positives, fewer false ones | Goes **up** |
| False-positive rate goes up | More false positives, real ones unchanged | Goes **down** |
| Sensitivity goes up | More real positives, false ones unchanged | Goes **up** |

These directions assume the prior is strictly between 0% and 100% and both test rates are above 0%.

Two edge cases help check your intuition:

- If the false-positive rate is **0%**, every positive is real, so the posterior is 100% (as long as some real positives exist).
- If the false-positive rate **equals** the sensitivity, the test flags both groups at the same rate. The posterior then equals the prior, so the result told you nothing.

#### Misconception 1: "99% accurate, so a positive is 99% likely to be right"

> [!question] Predict  
> Keep sensitivity at 99% and the false-positive rate at 1%, but make the prior **0.1%**. Use 100,000 people. Is a positive result still right about half the time, more often, or less often? Compute it.

> [!check]- Answer & Why  
> **Much less often: about 9%.**
>
> - **Refute:** 100 people have the condition, giving 99 positives. The other 99,900 give 999 positives. So the share is $99/1{,}098 \approx 9.0\%$. The test did not change at all, yet the answer moved from 50% to 9%. No single "accuracy" number can be the posterior.
> - **Repair:** always ask "how common was the condition in the first place?" Ignoring that question is called **base-rate neglect**.

#### Misconception 2: "Sensitivity is the chance I have it, given a positive result"

> [!question] Predict  
> A useless "test" says positive for **everyone**. The prior is 1%. What is its sensitivity, and what is $P(C \mid +)$?

> [!check]- Answer & Why  
> Sensitivity is **100%**, and the posterior is **1%**.
>
> - **Refute:** all 100 people with the condition test positive, so none are missed. But all 9,900 others test positive too, so the posterior is $100/10{,}000 = 1\%$. This counterexample breaks the claim that the two are always equal.
> - **Repair:** sensitivity reads **along the row** of people who have the condition. The posterior reads **down the column** of people who tested positive.

#### Boundary: when the model breaks

The method needs a prior that describes **the group this person was actually drawn from**. It also assumes that the two test rates hold for that group.

A person who already shows symptoms is not a random member of the general population.

> [!question] Different starting group  
> Suppose that among people **with symptoms**, 20% have the condition. Assume the test rates stay at 99% and 1%. What is the posterior after a positive result?

> [!check]- Answer & Why  
> In 10,000 symptomatic people, 2,000 have it, giving 1,980 positives. The other 8,000 give 80 positives. So the posterior is $1{,}980/2{,}060 \approx 96.1\%$. Using the general 1% prior would have given 50% and badly understated the case. In real testing, the test rates can also differ between groups, so "rates stay the same" is an assumption to check.

This unit also covers **one test result per person**. Do not reuse these numbers for a repeat test, which needs an extra assumption you have not met yet.

### Contrasting Cases

Cases A to C use a randomly picked person. Case D does not.

| Case | Situation | Prior used | Sensitivity | False-positive rate |
| --- | --- | --- | --- | --- |
| A | Original | 1% | 99% | 1% |
| B | More common condition | **10%** | 99% | 1% |
| C | Noisier test | 1% | 99% | **5%** |
| D (non-example) | Person has symptoms, but someone applies A's prior | 1% (wrong group) | 99% | 1% |

> [!question] Direction first, then numbers  
> Without calculating, is the posterior in B higher or lower than in A? What about C? Then compute both. Finally, say what is wrong with D.

> [!check]- Answer & Why
>
| Case | Real positives | False positives | Posterior | Why |
| --- | --- | --- | --- | --- |
| A | 99 | 99 | 50% | Equal-sized strips |
| B | 990 | 90 | $990/1{,}080 \approx 91.7\%$ | Higher prior: more real, fewer false |
| C | 99 | 495 | $99/594 \approx 16.7\%$ | Five times as many false positives |
| D | Not valid | Not valid | Not valid | The arithmetic is fine, but 1% does not describe this person's group |
>
> All counts are out of 10,000.

### Exit Check (Unassisted Production)

Close the notes above and write each answer before opening it.

> [!question] 1. Mechanism recall  
> A test is right for 99% of people with a condition and for 99% of people without it. Explain in your own words how a positive result can still be right only half the time.

> [!check]- Answer & Why  
> The positives come from two groups of very different sizes. When only 1% have the condition, 99% of that small group equals 1% of the large group without it. Among positives, real and false results are then equal in number. A full answer mentions **group sizes (the prior)** and that the **reference whole** changes to "people who tested positive".

> [!question] 2. Discrimination  
> Name each quantity for an email spam filter, where "flagged" plays the role of "positive".
>
> - (i) Of 10,000 emails, 800 are spam.
> - (ii) Of the 800 spam emails, 720 are flagged.
> - (iii) Of the 9,200 non-spam emails, 276 are flagged.
> - (iv) Of the 996 flagged emails, 720 are spam.

> [!check]- Answer & Why
>
> - (i) **Prior**, 8%: the reference whole is all emails.
> - (ii) **Sensitivity**, 90%: the reference whole is spam emails.
> - (iii) **False-positive rate**, 3%: the reference whole is non-spam emails.
> - (iv) **Posterior**, about 72.3%: the reference whole is flagged emails.
>
> Items (ii) and (iv) share the count 720 but divide by different totals.

> [!question] 3. Novel transfer  
> A factory sensor checks parts. 3% of parts are cracked. The alarm sounds for 90% of cracked parts and for 5% of sound parts.
>
> - (a) What share of alarms are cracked parts?
> - (b) A better supplier lowers the crack rate to 1%. Predict the direction of the change, then compute.
> - (c) Back at 3% cracked, the false-alarm rate drops to 2%. Predict the direction, then compute.

> [!check]- Answer & Why  
> Use 10,000 parts.
>
> - (a) Cracked: 300, giving 270 alarms. Sound: 9,700, giving 485 alarms. Share: $270/755 \approx 35.8\%$.
> - (b) **Down.** Cracked: 100, giving 90 alarms. Sound: 9,900, giving 495. Share: $90/585 \approx 15.4\%$. The sensor is the same, but there are fewer real cracks to find.
> - (c) **Up.** Real alarms stay at 270, while false alarms fall to 194. Share: $270/464 \approx 58.2\%$.

> [!question] 4. Spiral link: fraction of a fraction, inversion, total probability  
> Prior 4%, sensitivity 75%, false-positive rate 2%. **Without head counts**, find $P(C \text{ and } +)$, then $P(+)$, then $P(C \mid +)$. Why does $P(C \mid +)$ differ from $P(+ \mid C)$?

> [!check]- Answer & Why
>
> - $P(C \text{ and } +) = 0.04 \times 0.75 = 0.03$, a fraction of a fraction.
> - $P(+) = 0.03 + (0.96 \times 0.02) = 0.03 + 0.0192 = 0.0492$, the total across both groups.
> - $P(C \mid +) = 0.03/0.0492 \approx 61.0\%$.
>
> $P(+ \mid C)$ and $P(C \mid +)$ both have the overlap 0.03 on top. The first divides by $P(C) = 0.04$, giving 75%. The second divides by $P(+) = 0.0492$.

### Retention Anchors

**Primitives**

- **Prior:** share with the condition in the relevant group, before the result.
- **Sensitivity:** positives among those **with** the condition.
- **False-positive rate:** positives among those **without** it.
- **Posterior:** true share among the **positives**.

**Causal edges**

- Prior ↑ → more real and fewer false positives → posterior ↑
- False-positive rate ↑ → more false positives → posterior ↓
- Sensitivity ↑ → more real positives → posterior ↑

**Refuted**

- ✗ "99% accurate means a positive is 99% right." With the same test, the posterior was 9%, 50% or 92% as the prior changed.
- ✗ "Sensitivity is the posterior." The flag-everyone test has 100% sensitivity and a 1% posterior.

**One move to remember:** count 10,000 people, split by truth, then by test result, and divide within the positives.
