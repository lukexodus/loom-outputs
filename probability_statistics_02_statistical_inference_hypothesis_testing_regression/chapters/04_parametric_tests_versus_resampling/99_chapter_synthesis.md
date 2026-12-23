## Chapter 4 Synthesis: Parametric Tests Versus Resampling

[Inference] This whole sheet is my synthesis of your unit anchors and standard statistics, so treat its explanations as unverified against your course materials. All scenarios and data are invented, I worked the arithmetic by hand, and I ran no simulations.

### Cross-Unit Mental Model Map

**Before you start**, check that you can explain these in your own words:

- **Null hypothesis:** the "nothing is going on" claim you test against.
- **p-value:** if the null and the test's assumptions are true, the chance of a result at least this extreme.
- **Standard error (SE):** how much an estimate typically varies from sample to sample.
- **Parametric test:** gets the p-value from a mathematical model, often a named curve.
- **Resampling:** gets the p-value by rearranging or regenerating data in a way the null allows.

```mermaid
flowchart TD
    A["Question and how data were collected"] --> B["Find the independent unit"]
    B --> C{"What is the data structure?"}
    C -->|"yes or no, one group, claimed rate"| D["One proportion"]
    C -->|"numbers, one list or paired differences"| E["One mean or mean difference"]
    C -->|"numbers, two separate groups"| F["Difference in two means"]
    C -->|"two categories, separate units"| G["Table of counts"]
    D --> H["Null hypothesis describes a no-effect world"]
    E --> H
    F --> H
    G --> H
    H --> I["Formula route: binomial, z, t, Welch, chi-square curve"]
    H --> J["Resampling route: simulate, sign-flip, shuffle"]
    I --> K["p-value"]
    J --> K
    K --> L["Add effect size, check assumptions, state limits"]
```

**Checkpoint:** why does "find the independent unit" come before choosing a calculator? If you can't answer, revisit *Choose a Test and Defend It*.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode to watch |
| --- | --- | --- | --- |
| **A:** exact binomial / **B:** z for a proportion | Expected successes or failures are few (exact also works for larger samples) | Both expected counts are reasonably large and you want a shortcut | The bell curve can be far off for rare events |
| **A:** paired t / **B:** Welch | The same or matched units give both readings | The two groups are separate units | Using Welch on pairs throws away the matching |
| **A:** t-test / **B:** sign-flip | A t model is reasonable for the mean | Differences are plausibly symmetric but normal shape is doubtful | Sign-flip still needs symmetry and independence |
| **A:** Welch / **B:** label shuffle | You are comparing means and spreads may differ | Labels are swappable under the null (same distribution in both groups) | A plain shuffle of mean differences can mislead with unequal spreads and sizes |
| **A:** chi-square curve / **B:** table shuffle | Expected counts are adequate | Some expected counts are small | Neither one repairs repeated rows from the same unit |
| **A:** p-value / **B:** effect size | You ask how surprising the data are under the null | You ask how big the difference is | A small p-value is not a large effect |
| **A:** more simulation runs / **B:** more data | You want a steadier simulated p-value | You want more information about the world | Extra runs cannot fix a small or biased sample |

### Interleaved Practice Set

For each problem, name the **unit**, the **structure** and the **method** before opening the answer.

> [!question] Problem 1: The faulty batch  
> A machine has a claimed defect rate of 2%. In 50 independent items, you find 4 defects. Before looking, you chose a two-sided rule: count results at least as far from the expected number as yours.
>
> A classmate uses z. Another runs 9,999 simulations and gets 176 qualifying results. Find all the p-values you can and say which you trust.

> [!check]- Answer & Why  
> **Expected defects:** $50 \times 0.02 = 1$. You saw 4, a distance of 3. Only counts of 4 or more qualify, because counts can't be negative.
>
> **Exact:** $p = 1 - [P(0)+P(1)+P(2)+P(3)] \approx 1 - 0.9822 = 0.018$
>
> **Simulated:** $(176+1)/(9999+1) = 0.0177$
>
> **z:** $SE = \sqrt{0.02 \times 0.98/50} \approx 0.0198$, so $z = (0.08-0.02)/0.0198 \approx 3.03$ and $p \approx 0.0024$.
>
> **Trust the exact value**, with the simulation as a close match. With only 1 expected defect, the binomial bars are lopsided. Here z makes the evidence look about 7 times stronger in p-value terms.

> [!question] Problem 2: Typing course  
> Six people are timed before and after a typing course. Their gains in words per minute are $+4, +6, +3, +5, +7, -1$.
>
> Run a t-test (the df 5 cutoff for two-sided 0.05 is 2.571) and an exact sign-flip test. What do you report?

> [!check]- Answer & Why  
> **Structure:** paired, so analyze the six gains.
>
> **t-test:** mean $= 4$, $s = \sqrt{40/5} \approx 2.83$, $SE \approx 1.155$, so $t \approx 3.46$. This exceeds 2.571 ($p \approx 0.018$).
>
> **Sign-flip:** there are $2^6 = 64$ sign patterns. Only 4 give a total at least as far from 0 as the observed $+24$: totals of $+26, +24, -24, -26$. So $p = 4/64 = 0.0625$. No "+1" is needed because every pattern was counted.
>
> **Report both.** They fall on different sides of 0.05. Say that the evidence depends on the method's assumptions and the sample is very small. Don't pick the smaller one afterward.
>
> **Cause:** even a clear gain would not show the course caused it. With no comparison group, practice on the test itself could contribute.

> [!question] Problem 3: Checkout times  
> Separate customers use a new or old checkout.
>
| Checkout | n | Mean (seconds) | SD (seconds) |
| --- | --- | --- | --- |
| New | 8 | 52 | 20 |
| Old | 50 | 40 | 8 |
>
> A colleague pools the spreads and announces a clear difference. Check this. The two-sided 0.05 cutoff is about 2.34 for Welch here.

> [!check]- Answer & Why  
> **Welch:** $SE = \sqrt{20^2/8 + 8^2/50} = \sqrt{51.28} \approx 7.16$, so $t = 12/7.16 \approx 1.68$. This is below 2.34.
>
> **Pooled:** the pooled SD is about 10.3, the SE about 3.92, and $t \approx 3.06$, which looks strongly significant.
>
> **Why they differ:** the large, steady group dominates the pooled SD and hides how noisy the small group is. A plain label shuffle of the mean difference can have the same problem.
>
> **Report:** the new checkout averaged 12 seconds slower, with Cohen's $d = 12/10.3 \approx 1.17$. Welch does not show a clear difference at 0.05. That does not prove the checkouts are equal. Also plot the 8 values, since one extreme time could drive the result.

> [!question] Problem 4: The table that grew  
> Sixty different students are split into two study times.
>
|  | Pass | Fail |
| --- | --- | --- |
| Morning | 18 | 12 |
| Evening | 12 | 18 |
>
> Later, someone logs 10 quizzes per student. Suppose each student gets the same result every time, giving counts of 180, 120, 120 and 180. Compare the two analyses. The df 1 cutoff at 0.05 is 3.84.

> [!check]- Answer & Why  
> **Original:** every expected count is 15, so $\chi^2 = 4 \times 3^2/15 = 2.4$. This is below 3.84.
>
> **Inflated:** $\chi^2 = 24$, ten times larger.
>
> **Effect size is unchanged:** 60% versus 40% passed, a 20-point difference.
>
> **The second test is invalid.** There are still 60 students. The repeated rows add no new students, and here they add no new information at all.

### Novel Transfer Challenge

> [!question] Two jar lids  
> Forty volunteers each try to open **both** an old and a new jar lid, in random order. Each try is recorded as opened or not.
>
|  | New: opened | New: not opened |
| --- | --- | --- |
| **Old: opened** | 22 | 1 |
| **Old: not opened** | 9 | 8 |
>
> 1. Why is an ordinary chi-square comparison of "lid type by opened" wrong here?
> 2. Which volunteers tell you about a difference between the lids?
> 3. Build a test from tools you already know, and report the effect size.
>
> **Hint:** if the lids are equally easy, and someone opens only one of them, which one should it be?

> [!check]- Answer & Why  
> **1. The readings are paired.** Each person appears under both lids, so 80 tries are not 80 independent units.
>
> **2. The 10 people whose results differ** carry the information about which lid is easier: 9 opened only the new one and 1 opened only the old one.
>
> **3. Use an exact binomial test on those 10.** Under the null, each direction has probability 0.5. The results at least as uneven as 9 to 1 are 0, 1, 9 or 10:
>
> $$
> p = \frac{1 + 10 + 10 + 1}{2^{10}} = \frac{22}{1024} \approx 0.021
> $$
>
> This is called the **exact McNemar test**. It combines *pairing* with the *exact proportion test*.
>
> **Effect size:** the new lid was opened by $31/40 = 77.5\%$ and the old by $23/40 = 57.5\%$, a 20-point difference.
>
> **Contrast:** wrongly treating the groups as separate gives $\chi^2 \approx 3.65$, below 3.84. A z shortcut on the 10 differing people gives $p \approx 0.011$, smaller than the exact value.
>
> **Limits:** this assumes volunteers are independent. Random order helps balance practice or tiredness. The result may not apply to people unlike these volunteers.

**Final checkpoint:** explain to someone else why Problem 4 and the jar lids both involve repeated units but need different fixes. In Problem 4, repeats are within the same condition. With the lids, each person links the two conditions.
