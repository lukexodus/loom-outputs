## Choose a Test and Defend It

### Advance Organizer

You can already run several tests. This unit is about deciding **which one fits a situation you haven't seen before**, and saying what would make your answer wrong.

**Refreshers**

- **One-sample and paired t-tests:** a t-test compares a mean with a fixed value in estimated standard errors, and the paired version does this to within-unit differences.
- **Welch versus the shuffle:** Welch's t-test compares two separate groups by formula, while the shuffle builds the null distribution by reassigning group labels.
- **Chi-square:** this compares observed counts in a table with the counts expected under independence.
- **When the bell curve fails:** strong skew makes the Central Limit Theorem slow, heavy tails can break it, and dependence shrinks the effective sample size.

**Three new ideas**

1. **Matching a test to the design.** The *design* means how the data were produced: who was measured, how often, and which measurements are linked.
2. **Checking assumptions with plots.** An *assumption* is something a method takes for granted.
3. **A second-method sensitivity check.** You rerun the question a different way to see whether the answer depends on your first choice.

> [!question] Entry Prediction  
> Two app layouts are compared. Each layout is tried by 4 users, and each user is timed 5 times, giving 40 rows. A Welch test on 20 rows against 20 rows gives $p \approx 0.0003$. Shuffling the 40 row labels also gives a very small p-value.
>
> Is this strong evidence that the layouts differ? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** There are only 8 users. Five timings from one user resemble each other, so they are not 5 separate pieces of evidence.
>
> Both methods treated the rows as independent, so they agree because they share the same mistake. The analysis below gives $p$ around 0.15 to 0.20.

### Concrete-to-Abstract Model

#### A grounded case: 40 rows, 8 people

Times are in seconds.

| User | Layout | Five timings | User mean |
| --- | --- | --- | --- |
| 1 | A | 18, 19, 20, 21, 22 | 20 |
| 2 | A | 22, 23, 24, 25, 26 | 24 |
| 3 | A | 26, 27, 28, 29, 30 | 28 |
| 4 | A | 30, 31, 32, 33, 34 | 32 |
| 5 | B | 24, 25, 26, 27, 28 | 26 |
| 6 | B | 28, 29, 30, 31, 32 | 30 |
| 7 | B | 32, 33, 34, 35, 36 | 34 |
| 8 | B | 36, 37, 38, 39, 40 | 38 |

Timings from the same user sit close together. Users differ a lot from each other. Knowing one of a user's timings tells you much about the other four, which is **dependence**.

An **independent unit** is the thing that brings new, separate information. Here it is the user. So we reduce each user to one mean and compare 4 numbers with 4 numbers.

| Analysis | Claimed sample size per layout | Difference (B − A) | Standard error | p-value |
| --- | --- | --- | --- | --- |
| Welch on rows (wrong) | 20 | 6 | 1.52 | about 0.0003 |
| Welch on user means | 4 | 6 | 3.65 | about 0.15 |
| Shuffle whole users | 4 | 6 | (not needed) | 0.20 |

The shuffle of whole users can be listed completely. There are 70 ways to choose which 4 of the 8 means are called B, and 14 of them give a gap of at least 6 in either direction. So $p = 14/70 = 0.20$.

The difference is 6 seconds in every analysis. Only the claimed amount of information changed.

#### The structure

```mermaid
flowchart TD
    A["What is one independent unit?"] --> B{"Several rows per unit in the same condition?"}
    B -- Yes --> C["Reduce to one number per unit per condition"]
    B -- No --> D{"What type is the outcome?"}
    C --> D
    D -- "Numeric" --> E{"How are the measurements arranged?"}
    D -- "Yes/No, one group vs a fixed proportion" --> F["Exact binomial test"]
    D -- "Category counts, each unit counted once" --> G["Chi-square test"]
    E -- "One group vs a fixed value" --> H["One-sample t"]
    E -- "Same unit in both conditions" --> I["Paired t on differences"]
    E -- "Two separate groups" --> J["Welch t"]
    F --> K["Plot, run a second method, state what breaks it"]
    G --> K
    H --> K
    I --> K
    J --> K
```

#### What would invalidate each choice

| Test | It is in trouble if... | A reasonable second method |
| --- | --- | --- |
| One-sample t | units are dependent, or a small sample is strongly skewed or has an extreme value | bootstrap percentile interval |
| Paired t | pairs are mislinked, people affect each other, or the differences are badly shaped for the sample size | swap labels within pairs |
| Welch t | the same units are in both groups, units are dependent, or the shape is bad for the sample size | shuffle group labels |
| Exact binomial | trials are dependent or do not share one success probability | z test (only with enough expected successes and failures) |
| Chi-square | one unit lands in several cells, units are dependent, or expected counts are small | shuffle labels and recompute chi-square |

**Invariant:** the independent unit sets your sample size, and the links between measurements pick the test. No formula or simulation can repair a wrong answer to either.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

Eight workers each do the same data-entry task on an old screen and a new screen. The question is whether task times differ.

| Person | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Old (min) | 22 | 18 | 25 | 20 | 17 | 27 | 19 | 23 |
| New (min) | 18 | 16 | 20 | 17 | 18 | 21 | 17 | 20 |
| Old − New | 4 | 2 | 5 | 3 | −1 | 6 | 2 | 3 |

**Step 1: Name the data and the unit.** Times are numeric, and the unit is a person. We assume the eight people worked separately, because nothing in the numbers can establish that.

**Step 2: Name the links.** Each person appears under both screens, so the data are paired. Analyzing differences removes each person's general speed from the comparison.

**Step 3: Choose before seeing any p-value.** We choose the paired t-test. The null hypothesis is that the mean difference is 0.

**Step 4: Plot the differences.** A **dot plot** puts one dot per value on a number line. Look for strong lopsidedness (skew) and for **outliers**, meaning values far from the rest. These eight form one loose cluster, with no extreme value (top row of the picture further down).

Also plot values in the order they were collected, if you know it. A drift or long streaks suggest dependence. A patternless plot does not prove independence.

**Step 5: Compute.**

$$
\bar d = 3,\quad s \approx 2.14,\quad SE = \frac{s}{\sqrt 8} \approx 0.756,\quad t \approx 3.97
$$

With 7 degrees of freedom, $p \approx 0.005$. The 95% interval is $3 \pm 2.365 \times 0.756$, or about 1.2 to 4.8 minutes. Cohen's $d$ is $3/2.14 \approx 1.4$.

**Step 6: Run a second method.** If the screen made no difference, swapping one person's "old" and "new" labels would be just as plausible. A swap flips the sign of that person's difference. There are $2^8 = 256$ sign patterns.

The observed sum is 24. Only two patterns give a sum of 24 or more: all positive, or only the 1 negative. Counting both directions, $p = 4/256 \approx 0.016$.

(If you sample patterns at random instead of listing them all, use the add-one p-value.)

**Step 7: Defend it.**

> "Times were lower on the new screen by 3 minutes on average (95% interval about 1.2 to 4.8). The paired t-test and the label swap both count against no difference. This relies on the eight people being independent. It would not survive if, for example, they had copied shortcuts from each other."

The two p-values are not identical, and they need not be. What matters is whether your conclusion changes.

#### Faded example

A second group of 8 people compares an old and new report tool. The differences (old − new, in minutes) are **1, 1, 1, 2, 2, 2, 3, 28**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" aria-label="Dot plots of paired differences (svg_diagram)" width="100%">  
<title>Dot plots of paired differences (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<line x1="40" y1="80" x2="616" y2="80" />  
<line x1="40" y1="170" x2="616" y2="170" />  
<line x1="76" y1="25" x2="76" y2="175" stroke-dasharray="4 4" />  
</g>  
<g fill="currentColor">  
<circle cx="58" cy="72" r="6" /><circle cx="112" cy="72" r="6" /><circle cx="112" cy="58" r="6" /><circle cx="130" cy="72" r="6" /><circle cx="130" cy="58" r="6" /><circle cx="148" cy="72" r="6" /><circle cx="166" cy="72" r="6" /><circle cx="184" cy="72" r="6" />  
<circle cx="94" cy="162" r="6" /><circle cx="94" cy="148" r="6" /><circle cx="94" cy="134" r="6" /><circle cx="112" cy="162" r="6" /><circle cx="112" cy="148" r="6" /><circle cx="112" cy="134" r="6" /><circle cx="130" cy="162" r="6" /><circle cx="580" cy="162" r="6" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="230" y="50">Worked example: one loose cluster</text>  
<text x="230" y="140">Faded example: one value far away</text>  
<text x="72" y="194">0</text><text x="162" y="194">5</text><text x="250" y="194">10</text><text x="340" y="194">15</text><text x="430" y="194">20</text><text x="520" y="194">25</text><text x="610" y="194">30</text>  
<text x="240" y="214">Difference, old − new (minutes)</text>  
</g>  
</svg>

Done for you:

- The unit is a person, and the data are paired.
- The plot shows one extreme value.
- Paired t-test: $\bar d = 5$, $SE \approx 3.30$, $t \approx 1.52$, $p \approx 0.17$, and the 95% interval is about −2.8 to 12.8.

> [!question] Your steps
>
> 1. Find the two-sided p-value from swapping labels within pairs, using the sum of the differences.
> 2. The two methods now disagree. What do you report?

> [!check]- Answer & Why  
> **1.** All eight differences are positive, so the observed sum of 40 is the largest possible. Only the all-positive pattern reaches it, plus its mirror image in the other direction: $p = 2/256 \approx 0.008$.
>
> **2.** Report **both**, and say that the conclusion depends on the method. The swap test notices that all eight people moved the same way. The t-test asks about the mean, whose size is very uncertain because the single 28 inflates $s$.
>
> A defensible statement: "All 8 people were faster with the new tool, but the average saving is poorly pinned down and depends heavily on one person."
>
> Next, check the record for the 28. It could be a typing mistake or a real case. Do not delete it just because it is inconvenient. Showing the result without it is fine if labeled as an extra check: the mean falls from 5 to about 1.7 minutes, which shows how much that one value matters.

#### Misconception repair 1: "It passed a normality test, so the t-test is safe"

A **normality test** (Shapiro–Wilk is one) is a hypothesis test whose null says the values come from a normal curve. A large p-value is a **failure to reject**, not proof. With only a handful of values, clearly skewed sources can pass.

It also cannot see dependence. It receives a bare list of numbers. Reassign every timing in the layout table to a different user, and the list is unchanged, so the test result is unchanged. Yet who is linked to whom has completely changed.

The t-test also does not require perfectly normal raw data. It needs the sampling distribution of the mean to be close enough to normal. Use plots, the sample size and your knowledge of the data source to judge that. Even then, heavy tails can defeat you.

#### Misconception repair 2: "Try tests until one is significant"

A p-value of 0.05 describes an extreme result for **one procedure chosen in advance**. "Try several and keep the smallest" is a different procedure.

Suppose there is no real difference, and you take five independent tries, each with a 5% chance of giving $p \le 0.05$. The chance that at least one does is

$$
1 - 0.95^5 \approx 0.23
$$

Tests run on the same data overlap, so the increase is usually smaller than this. But "at least one succeeds" can never be less likely than any single one succeeding. Reporting the winner as if it were your only try overstates the evidence.

| Sensitivity check | Test shopping |
| --- | --- |
| Main method named before seeing results | Main method chosen after seeing results |
| Every method run is reported | Only the favorable one is reported |
| Disagreement is treated as a finding | Disagreement is hidden |

A p-value is also **not** the probability that the null is true. It is computed *assuming* the null and the method's other assumptions.

### Exit Check (Production & Transfer)

> [!question] Explain the failure  
> A colleague compares two clinics using 60 blood-pressure readings: 12 patients, 6 per clinic, 5 visits each. They say: "The normality test gave $p = 0.40$, and shuffling the 60 readings agrees with Welch at $p = 0.002$. It's solid."
>
> Explain why neither fact rescues the analysis, and say what you would do.

> [!check]- Answer & Why  
> The unit is the patient, because readings from one patient resemble each other. Treating 60 readings as independent claims more information than exists, which typically makes the standard error too small.
>
> The normality test looks only at the shape of the values, not at who produced them. The 60-reading shuffle also breaks the links between a patient's visits, so it shares the same false assumption. Agreement between them is no protection.
>
> Instead, average each patient's 5 readings, then run Welch on 6 against 6. Plot those 12 means. As a second method, shuffle whole patients between clinics (924 possible splits). The p-value of 0.002 should be withdrawn, and the new one can't be known without the data.

> [!question] New situation  
> Ten support agents each answer 30 tickets with an old reply template and 30 with a new one, giving 600 handling times. After averaging by agent and template, the differences (old − new, minutes) are **5, 3, 4, 6, 2, 4, 3, 5, 1, −2**.
>
> A colleague says: "If the p-value isn't small enough, label each ticket fast or slow and run chi-square."
>
> 1. Name the unit, the structure and your main test.
> 2. Say what you would plot.
> 3. Compute a two-sided p-value by a second method.
> 4. State your conclusion, what would invalidate it, and your reply to the colleague.

> [!check]- Answer & Why  
> **1.** The unit is the agent. The data are numeric and paired, so use a paired t-test on the 10 differences. Using 600 rows would ignore that tickets from one agent are linked.
>
> **2.** A dot plot of the 10 differences, checking for skew and extreme values. Also plot ticket times in collection order to look for drift or streaks.
>
> **3.** The observed sum is 31, and the sizes without signs add to 35. A sum of at least 31 means the negative values total at most 2 in size. That happens with no negatives, only the 1, or either one of the two 2s: 4 patterns. Two-sided, $p = 8/1024 \approx 0.008$.
>
> **4.** The mean saving is 3.1 minutes. The paired t-test gives $p \approx 0.002$, with a 95% interval of about 1.4 to 4.8, so both methods point the same way. This does not by itself say *why* the times differ, and one agent was slower with the new template.
>
> It would be invalidated by agents who were not independent, for instance if they worked as partners and shared answers. Then the pair of partners, not the agent, might be the unit.
>
> To the colleague: no. Switching until the p-value looks good is test shopping. That chi-square is also wrong here, since each agent supplies many tickets, it ignores the pairing, and fast/slow throws away how large the differences are.

### Retention Anchors

**Core primitives**

- **Independent unit:** what supplies separate information. Count these, not rows.
- **Pairing:** the same unit under both conditions. Analyze the differences.
- **Plot check:** look for skew, outliers and, using collection order, drift.
- **Sensitivity check:** a second method, chosen for different assumptions, with every result reported.

**Causal edges**

- Repeated rows treated as independent → claimed sample size too large → standard error usually too small → evidence overstated.
- An extreme value in a small sample → mean and $s$ pulled strongly → t-based answer may be fragile.
- Choosing the smallest of several p-values → a different procedure → the reported number overstates the evidence.

**Boundary conditions**

- Two methods that share a wrong assumption can agree and both be wrong.
- Averaging per person does not help if people are linked through teams, classrooms or shared days. The larger group may be the real unit.
- Very few units give weak checks. Plots and bootstraps have little to work with.
- The test map does not cover every case, such as paired yes/no outcomes or long time series. Say that it doesn't fit instead of forcing a test.

**Defense sentence to reuse:** "The unit is ___, the measurements are (paired / separate), I chose ___ before looking, the second method (agrees / disagrees), and this would be invalid if ___."
