## How Big, and How Sure?

### Advance Organizer

**Where you are:** Chapter 6, *p-Values Without Superstition*. A p-value helps you ask whether luck alone could easily produce a gap. It does not tell you **how big** the gap is, or whether anyone should care.

**What you bring:**

- **Shuffle test:** shuffle the group labels many times; the share of shuffles with a gap at least as extreme as the real one is the p-value.
- **Square-root noise:** the typical wiggle of a coin-step walk grows like $\sqrt{n}$, so a percentage's rough luck margin is about $1/\sqrt{n}$.
- **Two ways to report a change:** subtract for the gap (percentage points), or divide for the multiple (relative change).

**The problem solved:** A headline says "significant improvement!" You will learn to reply, "Improvement of what size, within what range, and is that enough to act on?"

> [!question] Entry Prediction  
> A school can adopt one of two programs. They cost the same, and you may assume both comparisons are fair. The school wants at least **5 extra passes per 100 students**.
>
| Program | Students per group | Pass rate without → with | p-value |
| --- | --- | --- | --- |
| A | 250,000 | 60.0% → 60.5% | below 0.001 |
| B | 100 | 50% → 66% | about 0.02 |
>
> Which gives the stronger reason to believe it helps *at all*? Which might help *enough*?

> [!check]- Answer & Why  
> **A** gives stronger evidence of *some* gain, because its p-value is far smaller. But that gain is about half a student per 100, well short of 5.
>
> **B** might help enough. Its best guess is 16 per 100, but with only 100 students per group, the true figure could be much smaller or larger.
>
> If you picked A because of its p-value, you used a "could this be luck?" number to answer a "how big?" question.

### Concrete-to-Abstract Model

#### Step 1: Size (count the extra people)

Picture 200 students using Program A. Compared with no program, about **1** extra student passes. Picture 200 using Program B: about **32** extra pass.

This is the **effect size**: how big the difference is, in units a decision-maker cares about, such as percentage points, days, kilograms, or cases per 1,000.

|  | Gap in points | Relative change | Students per extra pass |
| --- | --- | --- | --- |
| A | 0.5 | under 1% more passes | 200 |
| B | 16 | 32% more passes | about 6 |

Lead with the gap in real units. A multiple alone can mislead: "doubles" might mean 1 in 100,000 became 2 in 100,000.

The name "effect size" does not prove there is an effect. If the comparison is confounded, it is only the size of a gap.

#### Step 2: Range (how far could luck have moved it?)

One percentage has a luck margin of about $1/\sqrt{n}$. A gap involves **two** noisy percentages, so it wiggles more.

Think of each group as its own coin-step walk of $n$ steps. Subtracting the second walk means taking its steps backwards, and a backwards coin step is still a fair coin step. So the gap wiggles like one walk of $2n$ steps. Since $\sqrt{2n}$ is about $1.4 \times \sqrt{n}$, a rough margin for the gap is:

$$
\text{gap margin} \approx \frac{1.4}{\sqrt{n}} \qquad (n = \text{people in each group})
$$

| People per group | 100 | 400 | 2,500 | 10,000 | 40,000 | 250,000 |
| --- | --- | --- | --- | --- | --- | --- |
| Margin (points) | 14 | 7 | 2.8 | 1.4 | 0.7 | 0.28 |

Now write **estimate ± margin**, meaning "from estimate minus margin up to estimate plus margin":

- **A:** 0.5 ± 0.28, so about **0.2 to 0.8** points
- **B:** 16 ± 14, so **2 to 30** points

This is the **compatible range**: the values of the true gap that fit reasonably well with the data. Reports often call it a "95% confidence interval."

- Values near the middle fit better than values near the ends. The ends are fuzzy, not walls.
- In fair studies, ranges built this way capture the true value about 95 times in 100. That describes the method, and is not a guarantee about any one range.
- A range that stays clear of zero usually goes with p below 0.05.

#### Step 3: Does it matter? (draw the line)

**Practical importance** asks whether the effect is big enough to change a decision. Choose the smallest gain worth acting on, ideally **before** seeing results. Call it the **worth-it line**. It comes from costs, harms and goals, not from the data.

Here the line is 5 points. Program C, for comparison, raised passes from 45% to 62% with 400 students per group: 17 ± 7.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 260" role="img" aria-label="Range A lies wholly below the 5-point line, range B crosses it, range C lies wholly above it" font-family="sans-serif" font-size="13">  
<title>Three ranges against zero and a 5-point worth-it line (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="260" fill="`#ffffff`" />  
<text x="20" y="20" font-weight="bold" fill="`#111111`">Ranges vs. worth-it line (svg_diagram)</text>  
<line x1="180" y1="48" x2="180" y2="205" stroke="`#777777`" stroke-width="1.5" stroke-dasharray="4 4" />  
<line x1="255" y1="48" x2="255" y2="205" stroke="`#c2410c`" stroke-width="2.5" />  
<text x="184" y="42" text-anchor="end" fill="`#555555`">zero</text>  
<text x="250" y="42" fill="`#c2410c`">worth-it line: 5</text>  
<line x1="183" y1="75" x2="192" y2="75" stroke="`#1d4ed8`" stroke-width="8" />  
<text x="268" y="80" fill="`#111111`">A: 0.2 to 0.8, too small</text>  
<line x1="210" y1="125" x2="630" y2="125" stroke="`#1d4ed8`" stroke-width="6" />  
<circle cx="420" cy="125" r="7" fill="`#1d4ed8`" />  
<text x="420" y="113" text-anchor="middle" fill="`#111111`">B: 2 to 30, can't tell yet</text>  
<line x1="330" y1="175" x2="540" y2="175" stroke="`#1d4ed8`" stroke-width="6" />  
<circle cx="435" cy="175" r="7" fill="`#1d4ed8`" />  
<text x="435" y="163" text-anchor="middle" fill="`#111111`">C: 10 to 24, big enough</text>  
<line x1="150" y1="205" x2="660" y2="205" stroke="`#111111`" stroke-width="1" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="180" y="222">0</text>  
<text x="255" y="222">5</text>  
<text x="330" y="222">10</text>  
<text x="480" y="222">20</text>  
<text x="630" y="222">30</text>  
<text x="405" y="245">gain in pass rate (percentage points)</text>  
</g>  
</svg>

**Look at both ends of the range, not just the middle.**

#### The invariant

```mermaid
flowchart TD
    F{"Is the comparison fair?"}
    F -- "No or doubtful" --> X["Range may surround<br/>the wrong number"]
    F -- "Plausibly yes" --> E["Effect size:<br/>gap in real units"]
    E --> R["Compatible range:<br/>gap ± margin"]
    R --> W{"Where are BOTH ends<br/>vs. worth-it line?"}
    W -- "Both above" --> Y["Big enough to matter"]
    W -- "Both below" --> N["Too small to matter"]
    W -- "One each side" --> U["Cannot tell yet"]
```

The report sentence is: "The gap is about ___ (compatible range ___ to ___). We need at least ___, so ___."

This version is for gains. For harms you want to reduce, measure the size of the **reduction**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the checkout button

> **Headline:** "New button significantly boosts purchases!"  
> Old button: 12,000 purchases from 40,000 visitors. New button: 12,320 from 40,000. p ≈ 0.01.

Before testing, the team said a new button needs at least **2 extra points** to repay its upkeep. Assume the two visitor groups are comparable.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Rates | 30.0% and 30.8% | Counts need denominators. |
| 2. Effect size | +0.8 points (8 more per 1,000) | This is the size in real units. |
| 3. Margin | $\sqrt{40{,}000} = 200$, so $1.4/200 = 0.007 = 0.7$ points | This is how far luck plausibly moves the gap. |
| 4. Range | 0.1 to 1.5 points | Gives both ends to judge. |
| 5. Compare | Both ends are below 2 | The decision depends on the line. |

**Verdict:** The data suggest a real gain, but one too small to repay the upkeep. "Significant" and "not worth it" are both true.

#### Your turn: the reading program

> [!question] Faded step  
> Of 400 students in a reading program, 208 reached the target. Of 400 students not in it, 160 did. The school's worth-it line is **4 points**. Students chose whether to join.
>
> Step 1 is done: 52% − 40% = **12 points**.
>
> Find the margin, the range and the size verdict. Then say whether you would credit the program.

> [!check]- Answer & Why  
> $\sqrt{400} = 20$, so the margin is $1.4/20 = 0.07$, or **7 points**. The range is **5 to 19 points**. Both ends are above 4, so a gap this size would matter.
>
> Do not credit the program yet. Students chose to join, so keen or well-supported readers may have joined more often. That is self-selection. The range measures luck, not who walked through the door.

#### Misconception 1: "Statistically significant means large or important"

Keep the same tiny gap, 60.0% against 60.5%, and collect more data:

| Per group | p-value | Compatible range (points) |
| --- | --- | --- |
| 10,000 | about 0.47 | −0.9 to 1.9 |
| 250,000 | below 0.001 | 0.2 to 0.8 |
| 1,000,000 | far below 0.001 | 0.36 to 0.64 |

The p-value collapses and the range tightens, but the estimate stays at **0.5**. More data sharpens the picture without enlarging the thing pictured.

Importance also depends on the decision. If a change were free and reached millions of people, a worth-it line of 0.1 point might be sensible, and A would pass it.

#### Misconception 2: "p < 0.05 means the claim is true"

A small p-value says that "luck alone" explains the gap poorly. It does not say **why** the gap exists. False positives also happen, especially after many comparisons, peeking, or choosing the analysis after seeing the data.

#### Misconception 3: "A huge sample removes bias"

A coaching company reports on 20,000 students:

| Prior preparation | Coached: passed / students | Not coached: passed / students | Gap (points) |
| --- | --- | --- | --- |
| Strong | 5,600 / 8,000 = 70% | 1,500 / 2,000 = 75% | −5 |
| Weak | 600 / 2,000 = 30% | 2,800 / 8,000 = 35% | −5 |
| **Pooled** | **6,200 / 10,000 = 62%** | **4,300 / 10,000 = 43%** | **+19** |

The pooled range is 19 ± 1.4, or **17.6 to 20.4**. It is narrow, far from zero, and badly misleading. This is Simpson's paradox: mostly strong students got coached.

```mermaid
flowchart LR
    P["Prior preparation"] --> C["Joins coaching"]
    P --> S["Passes"]
    C -->|"effect in question"| S
```

Within each slice, coaching goes with **fewer** passes. Using the smaller group of 2,000 to get a cautious margin of about 3 points, each slice gives roughly **−8 to −2**.

A tight range means **precise**, not **accurate**. Other unmeasured differences, such as motivation, could still distort even the sliced result.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "The p-value is 0.0001, so the effect must be huge." Explain how a tiny gap can produce a tiny p-value.

> [!check]- Answer & Why  
> A p-value reflects how unusual the gap is **compared with luck's wiggle**. With huge groups, the wiggle is very small, so even a tiny gap can stand far outside it. The p-value can shrink because the gap is large, because the sample is large, or both. To learn the size, look at the gap and its range.

> [!question] 2. New setting: standing desks  
> "Standing desks **significantly** cut sick days (p < 0.001)." With 100,000 workers per group, yearly sick days averaged 5.9 with desks and 6.0 without. The reported range for the reduction is 0.06 to 0.14 days. The company will buy only if desks save at least 1 day. Workers chose whether to get a desk.
>
> Write your report sentence, give the verdict, and name one reason to doubt the cause.

> [!check]- Answer & Why  
> "Desk users took about 0.1 fewer sick days a year (compatible range 0.06 to 0.14). We need at least 1 day, so the gap is too small to justify buying."
>
> **Reason to doubt:** people who ask for standing desks may already be more health-conscious (healthy-user bias). Office type or job role could also affect both desk choice and sick days.
>
> Notice that the range came from the report. You do not use the percentage rule on an average number of days.

> [!question] 3. New setting: sleep course  
> In a study, 58 of 100 course users slept well, against 40 of 100 non-users. You need a gain of at least 10 points. Assume the comparison is fair. Give the range and verdict. Roughly how many people per group would halve the margin, and how would you collect them honestly?

> [!check]- Answer & Why  
> The gap is 18 points and the margin is $1.4/\sqrt{100}$, or 14 points. The range is **4 to 32**. It crosses the line at 10, so you **cannot tell yet** whether the gain is large enough.
>
> Halving the margin takes **four times** the data: 400 per group gives about 7 points. This is the square-root rule.
>
> Run a new study with its size and worth-it line fixed in advance. Adding people until the answer looks good is optional stopping.

### Retention Anchors

**Core primitives**

- **Effect size:** how big the gap is, in real units.
- **Compatible range:** estimate ± luck margin.
- **Practical importance:** where both ends fall against the worth-it line.

**Causal edges**

- More people → smaller luck wiggle → narrower range.
- More people does **not** → larger effect.
- More people does **not** → less confounding or selection bias.
- Costs, harms and goals → where the worth-it line goes.

**Boundary conditions**

| Situation | What to remember |
| --- | --- |
| Using $1.4/\sqrt{n}$ | It is a rough rule for two equal-sized groups of separate individuals, with percentages away from 0% and 100%. |
| Rare outcomes | The rule can be far too wide. Use the reported range, and state the gap per 1,000 or 100,000. |
| Regression headline (a computer method that holds chosen variables fixed) | Its range does not cover confounders that were left out or badly measured. |
| Any study design | The range describes luck. Bias needs a separate check. |
| Many tests, peeking, or chosen analyses | The reported range can make the finding look more secure than it is. |

**Carry this sentence:** *How big, how far could luck move it, and would either end change what I do?*
