## Naming a Test's Hits and Misses

**Quick refresher:** in the last unit, a test advertised as "99% accurate" was wrong about most of the people it flagged, because the healthy crowd was so much larger than the sick one.

### Advance Organizer

That paradox used two boxes you already know: **true positives** and **false positives**. This unit names the other two boxes, then builds two numbers that describe how the test behaves.

- **Where you are:** Chapter 1, The Positive-Test Paradox.
- **Problem solved:** "This test is very good" is vague. You need to ask, "Good at catching sick people, or good at leaving healthy people alone?"
- **Two plain terms first:** **Screening** means testing people who have no symptoms. A **positive** result means "the test says it found the condition", which is usually unwelcome news. A **negative** result means "the test says it found nothing".

All numbers below are invented for practice. In each example, assume we somehow know who is truly sick.

> [!question] Entry Prediction  
> A clinic screens 1,000 people, and 20 of them have a certain infection. The test comes up positive for 90 of every 100 people who have it. It also comes up positive for 5 of every 100 people who don't.
>
> 1. A woman tests positive. Is her chance of being infected closest to **90%**, **50%**, or **25%**?
> 2. Could a test that catches *every* infected person still raise hundreds of false alarms?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **About 25%.** There are 18 infected positives and 49 healthy positives, so only 18 of 67 positives are infected, about 27%. The "90%" starts from infected people, not from positive results.
> 2. **Yes.** Catching every infected person says nothing about what the test does to everyone else.

### Intuition to Formalism

#### Concrete: two rooms

Picture the 1,000 people split by the truth into two rooms. Room one holds the 20 who are infected. Room two holds the 980 who are not. You test each room separately and count.

This is the "of those" move from Groups Inside Groups: first split by truth, then split each group by result.

```mermaid
flowchart TD
    A["1,000 people screened"] --> S["Truly infected: 20"]
    A --> W["Truly not infected: 980"]
    S --> TP["Positive: 18<br/>true positive"]
    S --> FN["Negative: 2<br/>false negative"]
    W --> FP["Positive: 49<br/>false positive"]
    W --> TN["Negative: 931<br/>true negative"]
```

Two of these boxes are new:

- **False negative:** the person *is* infected, but the test says negative. This is a miss.
- **True negative:** the person is *not* infected, and the test says negative. This is a correct all-clear.

To decode any of the four names, read the **second word** as what the test said, and the **first word** as whether the test was right.

#### Representational: the two-way table

Put the **truth in the columns** and the **test result in the rows**.

|  | Truly infected | Truly not infected |
| --- | --- | --- |
| **Test positive** | 18 (true positive) | 49 (false positive) |
| **Test negative** | 2 (false negative) | 931 (true negative) |
| **Column total** | **20** | **980** |

Now read **down** one column at a time.

- Down the infected column: 18 of 20 were caught, which is **90%**.
- Down the not-infected column: 931 of 980 were cleared, which is **95%**.

#### Abstract: the rule

**Sensitivity** is the share of truly sick people whom the test marks positive. It answers, "How often does it catch the disease?"

$$
\text{sensitivity} = \frac{\text{true positives}}{\text{true positives} + \text{false negatives}}
$$

**Specificity** is the share of truly not-sick people whom the test marks negative. It answers, "How often does it clear the healthy?"

$$
\text{specificity} = \frac{\text{true negatives}}{\text{true negatives} + \text{false positives}}
$$

Each bottom number is simply a **column total**. It follows that:

- The share of sick people **missed** is $100\% - \text{sensitivity}$.
- The share of healthy people **falsely alarmed** is $100\% - \text{specificity}$.

Here, "healthy" is shorthand for "does not have *this* condition". Such a person may still be ill with something else.

### Worked Example

A study screens 1,000 people, of whom 100 have a condition. In total, 144 test positive, and 85 of those truly have it. Find the sensitivity and specificity.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Split by truth | 100 sick, $1000 - 100 = 900$ not sick | Both numbers are measured inside truth groups |
| 2. Fill the catches | True positives = 85 | These are sick and flagged |
| 3. Find the misses | $100 - 85 = 15$ false negatives | Every sick person was either caught or missed |
| 4. Find the false alarms | $144 - 85 = 59$ false positives | Positives who aren't sick must be healthy |
| 5. Find the all-clears | $900 - 59 = 841$ true negatives | Every healthy person was either alarmed or cleared |
| 6. Sensitivity | $85 / 100 = 85\%$ | Read down the sick column |
| 7. Specificity | $841 / 900 \approx 93\%$ | Read down the healthy column |

### Your Turn: Faded Example

> [!question] Fill the gaps  
> 1,000 people are tested and 50 have the condition. The test is positive for 40 of those 50. Of the people without it, 855 test negative.
>
> 1. People without the condition = ?
> 2. False negatives = ?
> 3. False positives = ?
> 4. Sensitivity = ?
> 5. Specificity = ?

> [!check]- Answer & Why
>
> 1. $1000 - 50 = 950$, because truth splits everyone into two groups.
> 2. $50 - 40 = 10$, the sick people the test did not catch.
> 3. $950 - 855 = 95$, the healthy people who were not cleared.
> 4. $40 / 50 = 80\%$, using the sick column only.
> 5. $855 / 950 = 90\%$, using the healthy column only.

### First-Principles Mechanism & Misconceptions

#### Why there are two separate numbers

A test usually does not see "disease" directly. It reacts to a **sign**, such as a particular protein or a shadow on a scan.

- A **miss** can happen when a sick person's sign is too faint to register.
- A **false alarm** can happen when something else in a healthy person looks like the sign.

These are different events in different people, so knowing one number does not tell you the other.

A smoke alarm works similarly. Ringing during a real fire is like sensitivity. Staying quiet when there is no fire, even while you make toast, is like specificity. The comparison has a limit: you usually find out quickly whether there was a fire, but a person may not learn for a long time whether a test result was right.

#### Why the column matters

Sensitivity uses only sick people. If you tested ten times as many healthy people, the sick column would not change, so neither would the sensitivity. This assumes the test behaves the same way on the people in each group.

It also sets a limit on what a study can tell you. If a study tests only sick people, it can estimate sensitivity but says **nothing** about specificity.

#### Misconception 1: "Sensitivity is the chance that a positive person is sick"

> [!question] Predict  
> A test has 90% sensitivity. In the two-rooms example, does that mean 90% of the positive people are infected?

> [!check]- Answer & Why  
> **Refute:** No. There were $18 + 49 = 67$ positives, and $18/67 \approx 27\%$ were infected.
>
> **Why it feels right:** both fractions have the same 18 on top.
>
> **Repair:** check the bottom number. Sensitivity is $18/20$: **of those who are infected**, how many test positive? The woman with a positive result is asking something else: **of those who test positive**, how many are infected?

#### Misconception 2: "A highly sensitive test can't raise many false alarms"

> [!question] Predict  
> A faulty test strip shows "positive" for absolutely everyone. Use the same 20 infected and 980 not infected. What are its sensitivity and specificity?

> [!check]- Answer & Why  
> **Refute:** sensitivity is $20/20 = 100\%$, since it misses nobody. Specificity is $0/980 = 0\%$, since it clears nobody. It raises 980 false alarms.
>
> **Repair:** sensitivity never looks at the healthy column. To learn about false alarms, ask for the specificity.

**One boundary to keep:** catching a disease is not the same as saving a life. A screening test can be very sensitive and still not help, for example if finding the condition earlier does not change what happens to the patient. Neither number in this unit measures benefit.

### Contrasting Cases

Two tests are used on the same 1,000 people: 20 sick and 980 not sick.

|  | Test A: catches widely | Test B: alarms rarely |
| --- | --- | --- |
| Sick: caught / missed | 19 / 1 | 14 / 6 |
| Healthy: alarmed / cleared | 196 / 784 | 10 / 970 |
| Sensitivity | $19/20 = 95\%$ | $14/20 = 70\%$ |
| Specificity | $784/980 = 80\%$ | $970/980 \approx 99\%$ |
| Main weakness | Many false alarms | More missed cases |

Neither test is "better" for every purpose. You need to weigh what a miss costs against what a false alarm costs.

**Non-example:** "In Test A, 19 of the 215 positive people were sick, about 9%." This is a correct and useful fraction, but it is **neither** sensitivity nor specificity. Its starting group is chosen by the test result, not by the truth.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Define sensitivity and specificity in your own words. Then explain why adding more healthy people (who behave like the others) leaves sensitivity unchanged.

> [!check]- Answer & Why  
> Sensitivity is the share of sick people who test positive. Specificity is the share of people without the condition who test negative. More healthy people only enlarges the healthy column, and sensitivity is calculated entirely inside the sick column.

> [!question] 2. Discrimination  
> Label each as sensitivity, specificity, or neither.
>
> - (a) "Of people without the disease, 97% test negative."
> - (b) "Of people who tested negative, 99% are free of the disease."
> - (c) "Of people with the disease, 92% test positive."
> - (d) "Of people with the disease, 8% are told they are clear."

> [!check]- Answer & Why
>
> - (a) **Specificity**, because it starts with people without the disease and counts those cleared.
> - (b) **Neither**, because it starts from a test result.
> - (c) **Sensitivity**, because it starts with sick people and counts those caught.
> - (d) **Neither directly.** It is the missed share, $100\% - \text{sensitivity}$, so sensitivity is 92%.

> [!question] 3. Novel transfer  
> An advertisement says: "Our saliva kit was tried on 150 people known to have the condition and detected 147. If it says positive, you can be sure." What can you calculate, what is missing, and is the claim supported?

> [!check]- Answer & Why  
> Sensitivity is $147/150 = 98\%$. Specificity is unknown because nobody without the condition was tested. The claim is **not supported**: the kit might also say positive for many healthy people. Even with specificity, judging a positive result would also require knowing how common the condition is among the people using the kit.

> [!question] 4. Spiral link: Groups Inside Groups  
> In a town of 10,000, 1% have a condition. A test has 80% sensitivity and 90% specificity. Use "of those" steps to fill all four boxes.

> [!check]- Answer & Why
>
> - Of 10,000 people, 1% are sick: **100** sick and **9,900** not sick.
> - Of those 100 sick, 80% test positive: **80 true positives** and **20 false negatives**.
> - Of those 9,900 not sick, 90% test negative: **8,910 true negatives** and **990 false positives**.
>
> Each percentage applies only to its own group. Applying 90% to all 10,000 would mix sick people into a number that describes only those without the condition.

### Retention Anchors

**Primitives**

- **True positive:** sick, flagged. **False negative:** sick, missed.
- **False positive:** not sick, flagged. **True negative:** not sick, cleared.
- **Sensitivity:** of the sick, the share caught.
- **Specificity:** of the not sick, the share cleared.

**Causal edges**

- Faint or absent sign in a sick person → false negative → lower sensitivity.
- Look-alike sign in a healthy person → false positive → lower specificity.

**Refuted**

- ✗ "Sensitivity is the chance a positive person is sick." It starts from sick people, not positive results.
- ✗ "High sensitivity means few false alarms." False alarms live in the other column.
- ✗ "A test that catches more disease must save lives." Detection and benefit are separate questions.
