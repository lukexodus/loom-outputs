## The Positive Test That Is Probably Wrong

### Advance Organizer

So far you have checked how a study can mislead through its comparison (confounding) and through who ends up in the data (selection). This unit covers a third trap, **dividing by the wrong group**.

It appears whenever something **sorts** people or things and raises a flag: a medical test, a spam filter, a fraud alert, a cheating detector. A **screening test** is a quick check run on many people to find the few who may have a condition. A **positive result** means the test says "yes, flagged". It does not mean good news.

**Refresher:** an "of those who…" question picks its denominator from the words after "of those who", so in a two-way table you slice the row or column that those words name.

> [!question] Entry Prediction  
> A clinic report says:
>
> *"Our new screening test is 90% accurate: it flags 90% of people who have the illness and clears 90% of people who don't. So a patient who tests positive almost certainly has it."*
>
> About 1 in 100 people screened has the illness. **Out of 100 people who test positive, about how many are really ill:** about 90, about 50, or about 10? Commit to one before reading on.

> [!check]- Answer & Why  
> **About 8**, so "about 10" is closest. The 90% describes how the test treats people whose health is already known. The question starts from the positive results, which is a different group with a different denominator. The next section counts it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: screen 1,000 people

Treat the report's percentages as playing out exactly. These are long-run counts, used to keep the arithmetic clear.

| Step | Count | Why this step |
| --- | --- | --- |
| 1. How many are ill? | 1% of 1,000 = **10** | The illness rate fixes the size of each group before any testing. |
| 2. How many are healthy? | 1,000 − 10 = **990** | Everyone else can only be cleared correctly or flagged by mistake. |
| 3. Ill people flagged | 90% of 10 = **9** | The 90% applies to the ill group only. |
| 4. Healthy people flagged | 10% of 990 = **99** | Clearing 90% of healthy people leaves 10% flagged wrongly. |
| 5. All positives | 9 + 99 = **108** | A positive result can come from either group. |
| 6. Of those who tested positive, how many are ill? | 9 out of 108, about **8%** | The denominator is now the positives. |

The report turned 8% into "almost certainly".

#### A picture to hold on to

Imagine sweeping a huge haystack with a sensitive metal detector. A few needles are hidden in it, along with many scraps of foil. The detector beeps at most needles, but there is so much more foil that most beeps come from foil.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![A large haystack with a few needles and many foil scraps. A metal detector beeps mostly over foil, occasionally over a needle, and misses one needle.](Attachments/ch04_it01_v1.jpg)
*Most beeps come from foil because there is far more foil than there are needles.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

**How the picture maps:**

| Picture | Screening |
| --- | --- |
| Needle | Ill person |
| Foil scrap | Healthy person who gets flagged |
| Plain hay | Healthy person who is cleared |
| Beep | Positive result |
| Missed needle | Ill person the test clears |

**Where it breaks:** foil is visibly different once you dig it up, and it will set off the detector again. A wrongly flagged person may look just like an ill one until a different check is done, and a repeat test may or may not flag them again.

#### Representational: the same 1,000 as a two-way table

|  | Tests positive | Tests negative | Row total |
| --- | --- | --- | --- |
| **Ill** | 9 | 1 | 10 |
| **Healthy** | 99 | 891 | 990 |
| **Column total** | **108** | 892 | 1,000 |

- Slice the **Ill row**: of those who are ill, 9 out of 10 test positive (90%).
- Slice the **Positive column**: of those who test positive, 9 out of 108 are ill (about 8%).

The top-left cell, 9, is the same in both. Only the denominator changed.

#### Abstract: three numbers, three denominators

| Term | Plain meaning | Denominator | Here |
| --- | --- | --- | --- |
| **Base rate** | Share of the whole group that truly has the condition, before looking at any test | Everyone | 10 of 1,000 = 1% |
| **Detection rate of real cases** (sensitivity) | Share of real cases that get flagged | Those who **have** it | 9 of 10 = 90% |
| **False-alarm rate** | Share of non-cases that get flagged anyway | Those who **don't** have it | 99 of 990 = 10% |

The positive pile is fed by two streams. For $N$ people, with base rate $B$, sensitivity $S$ and false-alarm rate $F$:

$$
\text{true detections} = N \times B \times S
$$

$$
\text{false alarms} = N \times (1 - B) \times F
$$

**Invariant rule:** before trusting a flag, work out both streams and compare them. Then slice the positives.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A percentage is a share **of something**, and its size in people depends on how big that something is. Here 10% of a large group (99 people) is far bigger than 90% of a tiny group (9 people).

A positive result also has more than one possible cause:

```mermaid
flowchart LR
    A["Real illness"] --> C["Positive result"]
    B["Something else that sets off the test"] --> C
```

The arrows run **into** the result. Seeing a positive result tells you that something set off the test, but not which cause did it. The illness and the result are associated, yet how strongly a flag points to illness depends on how common each cause is.

#### Misconception: "A 90% accurate test means a positive result is 90% likely to be right"

**Predict:** this test is right for 90% of ill people and 90% of healthy people. It is also right for 90% of everyone: $(9 + 891) / 1000 = 90\%$. Surely a positive is then 90% trustworthy?

**Refute:** the positive column holds 9 correct results and 99 wrong ones. The overall 90% is mostly made of the 891 healthy people correctly cleared, who are not in the positive column at all.

A further check: a useless "test" that says **negative to everyone** would be right for 990 of 1,000 people, or 99%. It scores higher on "accuracy" and finds nobody.

**Repair:** replace "How accurate is the test?" with "**Of those flagged, how many are real?**" To answer it you need the base rate, the detection rate and the false-alarm rate.

#### Misconception: "Screen far more people and the problem goes away"

Screen 100,000 instead of 1,000 and every count is 100 times larger: 900 true detections and 9,900 false alarms. The share of positives who are ill is still 900 out of 10,800, about 8%. More people do not change the mix.

#### Boundary conditions: when is a flag more trustworthy?

Keep the same test (90% detection, 10% false alarms) and change only the base rate, with 1,000 people each time.

| Base rate | True detections | False alarms | Of positives, share ill |
| --- | --- | --- | --- |
| 1% | 9 | 99 | about 8% |
| 10% | 90 | 90 | 50% |
| 50% | 450 | 50 | 90% |

- The "90% likely" answer happens to be right for **this** test when the base rate is 50%. It fails badly when the condition is rare.
- If the false-alarm rate were exactly zero, every positive would be real, however rare the condition.
- The base rate must match the group **actually tested**. People sent for testing because they have symptoms are a different group from everyone walking past a free screening booth.
- Detection and false-alarm rates can also differ between groups. A test tried only on very sick patients may catch fewer mild cases in ordinary use.

### Contrasting Cases

#### Worked case: a factory scanner with perfect detection

A scanner checks 10,000 parts. Of these, 0.5% are defective. It catches **100%** of defective parts and wrongly flags 2% of good ones.

1. Defective: 0.5% of 10,000 = 50. All 50 are flagged.
2. Good: 10,000 − 50 = 9,950.
3. False alarms: 2% of 9,950 = 199.
4. Of those flagged (50 + 199 = 249), 50 are defective, about **20%**.

Perfect detection did not rescue the flag, because detection says nothing about how many good parts get caught up.

#### Faded case: you finish it

> [!question] Email filter  
> Of 1,000 emails, 5% are scams. A filter flags 80% of scams and 10% of ordinary emails.
>
> - Scam emails: 50
> - Ordinary emails: 950
> - Scams flagged: ?
> - Ordinary emails flagged: ?
> - Of those flagged, share that are scams: ?

> [!check]- Answer & Why
>
> - Scams flagged: 80% of 50 = **40**.
> - Ordinary flagged: 10% of 950 = **95**.
> - Share: 40 out of 40 + 95 = 135, about **30%**.
>
> The 80% used the 50 scams as its denominator. The final question uses the 135 flagged emails. Most of the flagged pile is ordinary mail because the ordinary group is 19 times larger than the scam group.

#### Side by side, with a non-example

| Situation | Base rate | What happens | Is this the trap? |
| --- | --- | --- | --- |
| General screening for a rare illness | 1% | 9 real, 99 false | **Yes**, if someone quotes 90% as the trust in a positive |
| Same test, symptom clinic where half are ill | 50% | 450 real, 50 false | The quoted 90% happens to match here |
| **Non-example:** reviewers check all 200 flagged bank accounts and find 150 are fraud | Not needed | 150 of 200 = 75% | **No.** The flagged group was counted directly |

In the non-example, the question "of those flagged, how many are real?" already has its own numerator and denominator. You need the three-number method when a report gives you rates from the *other* direction.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A false-alarm rate (5%) is much smaller than a detection rate (95%). Explain how false alarms can still outnumber true detections.

> [!check]- Answer & Why  
> The two rates apply to groups of different sizes. If the condition is rare, the non-case group is huge, and 5% of it can be more people than 95% of the small real-case group. Comparing the percentages alone ignores the base rate.

> [!question] 2. Discrimination  
> Name each figure: base rate, detection rate, or false-alarm rate.
>
> - (a) "3% of bags with no banned item still set off the scanner."
> - (b) "2 in every 1,000 bags contain a banned item."
> - (c) "The scanner flags 97% of bags that contain a banned item."

> [!check]- Answer & Why
>
> - (a) **False-alarm rate.** Its denominator is bags *without* the item.
> - (b) **Base rate.** Its denominator is all bags, with no reference to the scanner.
> - (c) **Detection rate.** Its denominator is bags *with* the item.
>
> The words that name the denominator decide the answer, not the size of the number.

> [!question] 3. Novel transfer  
> Headline: *"Detector catches 95% of AI-copied essays, so a flagged student is 95% sure to have cheated."* The detector also flags 5% of honest essays. Suppose 2% of 2,000 essays are AI-copied.
>
> - (a) Does the headline's conclusion hold?
> - (b) Would checking 200,000 essays fix it?

> [!check]- Answer & Why  
> **(a) No.**
>
> - AI-copied: 2% of 2,000 = 40. Flagged: 95% of 40 = 38.
> - Honest: 1,960. Wrongly flagged: 5% of 1,960 = 98.
> - Of those flagged (136), 38 copied, about **28%**.
>
> Most flagged essays are honest, so a flag is a reason to look further, not proof. The headline used the detection rate, whose denominator is copied essays, to answer a question about flagged essays.
>
> **(b) No.** Both streams grow 100 times (3,800 and 9,800), so the share stays about 28%.

> [!question] 4. Spiral link: slicing the table
>
|  | Flagged | Not flagged | Total |
| --- | --- | --- | --- |
| Banned item | 18 | 2 | 20 |
| No banned item | 48 | 432 | 480 |
| Total | 66 | 434 | 500 |
>
> Find (a) of those with a banned item, the share flagged, and (b) of those flagged, the share with a banned item.

> [!check]- Answer & Why
>
> - (a) 18 out of 20 = **90%**. Slice the "Banned item" row.
> - (b) 18 out of 66, about **27%**. Slice the "Flagged" column.
>
> Both use the cell 18. They differ because "of those who…" picks a different denominator. Here (a) is the detection rate, and (b) is what a person holding a flag wants to know.

### Retention Anchors

**Primitives**

- **Base rate:** how common the condition is in the group tested.
- **Detection rate (sensitivity):** of real cases, the share flagged.
- **False-alarm rate:** of non-cases, the share flagged.

**Causal edges**

- Real condition → positive result ← other things that set off the test.
- Rarer condition → larger non-case group → false alarms take up more of the positive pile.

**Refuted**

- ✗ "90% accurate means a positive is 90% likely right." Check the positive column.
- ✗ "High overall accuracy means flags are trustworthy." A test that flags nobody can score 99%.
- ✗ "Testing more people fixes it." The counts grow, but the mix stays.

**One line to keep:** *Out of which group? Picture 1,000, split off the few, then count the flags from both sides.*
