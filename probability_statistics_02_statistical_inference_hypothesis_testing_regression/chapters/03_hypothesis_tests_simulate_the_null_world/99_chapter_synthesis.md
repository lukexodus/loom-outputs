## Chapter 3 Synthesis: Hypothesis Tests: Simulate the Null World

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Research question"] --> H["H0 and H1: claims about the process"]
    Q --> T["Statistic T and direction, fixed in advance"]
    D["How the data were collected"] --> NW["Null world"]
    H --> NW
    C["Candidate value being tested"] --> NW
    NW -->|"simulate many times"| ND["Null distribution of T"]
    T --> ND
    DATA["Observed data"] --> OBS["Observed T"]
    T --> OBS
    ND --> P["p-value: tail proportion"]
    OBS --> P
    A["alpha, chosen in advance"] --> DEC{"Is p at or below alpha?"}
    P --> DEC
    DEC -->|"no: keep the candidate"| CI["Confidence set: all kept candidates"]
    DEC -->|"yes: reject it"| OUT["Candidate left out of the set"]
    DATA --> ES["Effect size"]
    TH["Threshold that matters"] --> R["Report: how big, how uncertain, how surprising, does it matter"]
    ES --> R
    CI --> R
    P --> R
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Shuffle** vs **bootstrap** | You ask whether chance assignment alone could explain a gap | You ask how uncertain an estimate is | Reading a bootstrap tail share as a p-value |
| **One-sided** vs **two-sided** | Only one direction answers the question, decided beforehand | A departure either way matters | Picking the side after seeing the data |
| **p-value** vs **α** | You describe how surprising this data set is | You state the rule fixed before looking | Moving α to fit the p-value |
| **p-value** vs **P(H₀ is true)** | You can compute it from the null model | This chapter's tools do not give it | Saying "p = 0.03, so 3% chance the claim is true" |
| **p-value** vs **effect size** | You ask "how surprising?" | You ask "how much?" | Treating a smaller p as a bigger effect |
| **Statistical** vs **practical** significance | You check whether the null value is rejected | You compare the estimate and interval with a threshold | Acting on a real but tiny effect |
| **Not rejected** vs **shown to be equal** | The test failed to rule out no effect | The interval lies wholly within a margin chosen as "too small to matter" | Reporting silence as "no effect" |
| **Random shuffles** vs **all arrangements** | There are too many to list, so report (extreme + 1) / (shuffles + 1) | You can list them all, so report extreme / total | Forgetting that a random estimate has Monte Carlo error |
| **Single test** vs **confidence set** | One claimed value is on trial | You want every value the data cannot rule out | Believing each kept value is true |

### Interleaved Practice Set

> [!question] Problem 1: The queue layout  
> An office randomly assigns 40 days to a new or old ticket layout, 20 days each. Mean waits are 18.2 minutes (new) and 19.6 minutes (old). The plan, written beforehand, was to test whether the new layout is shorter at α = 0.05.
>
> In 9,999 shuffles, 199 gave a difference (new − old) of −1.4 or lower. The 95% interval for the difference is −2.7 to −0.1. Switching is worthwhile only if it saves at least 3 minutes.
>
> State what gets shuffled, compute p, and give a recommendation.

> [!check]- Answer & Why
>
> - **Shuffle the day labels**, keeping 20 new and 20 old. Days were assigned by chance, so individual visitors are not the unit.
> - **p = (199 + 1) / (9999 + 1) = 0.02.** This is at or below 0.05, so reject the no-effect null.
> - **Do not switch on these grounds.** The interval supports savings of about 0.1 to 2.7 minutes, all short of 3.
>
> The result is statistically significant and, by the office's own threshold, not practically important.

> [!question] Problem 2: The supplier's claim (write the code yourself)  
> A supplier claims a 10% defect rate. You inspect 50 independent items and find 10 defective. The question is two-sided.
>
> 1. Without looking below, write `p_value(k, n, p0)` by simulation, using only Python's standard library.
> 2. A run gives these results:
>
| Candidate p0 | 0.10 | 0.15 | 0.20 | 0.30 | 0.35 |
| --- | --- | --- | --- | --- | --- |
| p-value | 0.03 | 0.43 | 1.00 | 0.16 | 0.04 |
>
> Which candidates are in the 95% set? What happens to 0.10 at α = 0.01?
>
> 3. A manager says, "There is only a 3% chance the supplier is right." Correct this.

> [!check]- Answer & Why
>
> 
>
```python
import random

def p_value(k, n, p0, reps=10_000):
    expected = n * p0
    observed_gap = abs(k - expected)
    extreme = 0
    for _ in range(reps):
        count = sum(random.random() < p0 for _ in range(n))
        if abs(count - expected) >= observed_gap - 1e-9:  # ties count
            extreme += 1
    return (extreme + 1) / (reps + 1)
```
>
> - **95% set among these:** 0.15, 0.20 and 0.30. The endpoints lie between 0.10 and 0.15, and between 0.30 and 0.35.
> - **At α = 0.01:** 0.10 is kept, because 0.03 > 0.01. The set gets at least as wide.
> - **Correction:** if the rate really were 10%, a count this far from 5 would occur about 3% of the time. That is a statement about the data given the claim, not about the claim given the data.
>
> A p-value of 1.00 at 0.20 does not prove 0.20. It only means the observed count sits exactly where that candidate expects it.

> [!question] Problem 3: The quiet tutoring study  
> Twelve students are randomly split into tutoring and control groups of 6. The tutored mean is 7 points higher. The 95% interval is −6 to 20, and a gain of 5 points would justify the program. The planned test is one-sided.
>
> A colleague resampled each group **with replacement**, found that 51% of differences were at least 7, and wrote "p = 0.51, so tutoring does nothing."
>
> Of all 924 possible group splits, 139 give a difference of at least 7. Find both errors and write the correct conclusion.

> [!check]- Answer & Why
>
> - **Error 1:** that was a bootstrap. It centres near the observed 7, so about half the results land above 7 whatever the truth is. It does not describe the null world.
> - **Error 2:** even a correct large p-value would not show that there is no effect.
> - **Correct p:** 139 / 924 ≈ 0.15. All splits were listed, so no +1 correction is needed.
> - **Conclusion:** "The estimated gain is 7 points, but the study is inconclusive. The interval allows harm, no effect and gains well above 5."

> [!question] Problem 4: The winning outcome  
> A team tests a study app on four outcomes: score, attendance, confidence and time spent. The plan said "two-sided, α = 0.05" but named no primary outcome. After seeing the results, they report only time spent, switch to one-sided, and get p = 0.03.
>
> What is wrong? If the four tests were independent and all four nulls true, what is the chance of at least one two-sided rejection at 0.05?

> [!check]- Answer & Why
>
> - **Outcome picked after looking:** one α covers one planned test. Here the chance is 1 − 0.95⁴ ≈ **0.19**, not 0.05.
> - **Side picked after looking:** the two-sided p was about 0.06 (assuming a symmetric null distribution), which does not pass 0.05.
> - **Repair:** report all four outcomes, label this analysis exploratory, and test time spent on new data with the outcome and direction fixed in advance.
>
> The 0.19 figure does not include the extra false-alarm routes from switching sides.

### Novel Transfer Challenge

> [!question] One child, two shoes  
> A company tests a new sole material. Each of 10 children wears one shoe with the new material and one with the old. A coin flip decides which foot gets which. The wear saved (old wear − new wear, in mm) is:
>
> `0.9, 0.7, 1.1, 0.5, 0.8, -0.1, 0.6, 1.0, 0.4, 0.3`
>
> 1. What is the null world? Why is shuffling all 20 measurements wrong?
> 2. Find the exact one-sided p-value for "the new material wears less" without running code.
> 3. Write a function that tests any candidate saving `delta`, two-sided, by listing every possibility.
> 4. The company needs a mean saving of at least 0.5 mm. The function gives 4/1024 at `delta = 0` and 368/1024 at `delta = 0.5`. What can you claim at α = 0.05?

> [!check]- Answer & Why  
> **1. Null world.** The material makes no difference, so the coin flip only decided the **sign** of each child's difference. Flip signs within each child. Shuffling all 20 values would break the pairs, which is not how the data were collected, and would mix differences between children into the noise.
>
> **2. Exact p.** There are 2¹⁰ = 1,024 equally likely sign patterns. Only two give a total at least as large as observed: the observed one, and the one where −0.1 becomes +0.1. So **p = 2/1024 ≈ 0.002**.
>
> **3. Code.** If the true saving is `delta` for every child, subtracting it leaves differences with no effect.
>
> 
>
```python
from itertools import product

def sign_flip_p(diffs, delta=0.0):
    shifted = [d - delta for d in diffs]
    observed = abs(sum(shifted))
    extreme = total = 0
    for signs in product([1, -1], repeat=len(shifted)):
        total += 1
        stat = sum(s * abs(x) for s, x in zip(signs, shifted))
        if abs(stat) >= observed - 1e-9:
            extreme += 1
    return extreme / total
```
>
> **4. Claim.** The estimate is 6.2 / 10 = **0.62 mm**. A saving of 0 is rejected (p ≈ 0.004), but 0.5 is kept (p ≈ 0.36). You can claim evidence that the material reduces wear. You **cannot** claim the data establish a saving of at least 0.5 mm.
>
> **Assumption to state:** this inversion treats the saving as the same constant for every child. If savings vary a lot between children, read the set with more caution.
>
> **Chapter links:** the design builds the null world, counting gives p, the estimate gives size, test inversion gives uncertainty, and the threshold decides importance.
