## Chapter 6 Synthesis: p-Values Without Superstition

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    DES["How people got their labels,<br/>and who is missing"] --> BIAS["Bias: confounding,<br/>reverse arrow, selection"]
    TRUE["True effect, if any"] --> GAP["Observed gap"]
    BIAS --> GAP
    N["Sample size"] --> NOISE["Luck noise"]
    NOISE --> GAP
    GAP --> P["p-value: share of shuffles<br/>at least as extreme"]
    NOISE --> P
    NOISE --> RANGE["Compatible range"]
    GAP --> RANGE
    RANGE --> DECIDE["Compare both ends<br/>with the worth-it line"]
    N --> POWER["Power to catch an effect<br/>of a stated size"]
    P --> FILTER["Significance filter:<br/>p under 0.05"]
    CHANCES["Extra chances: subgroups,<br/>peeking, forking paths"] --> FILTER
    FILTER --> REPORT["Reported finding"]
    PLAUS["Plausibility of the idea"] --> TRUST["How much to believe<br/>the finding"]
    POWER --> TRUST
    CHANCES --> TRUST
    BIAS --> TRUST
    REPORT --> TRUST
    POWER -->|"low power plus filter"| CURSE["Winner's curse:<br/>reported size runs high"]
    FILTER --> CURSE
    CURSE --> REPORT
```

Read the map as three separate questions: could luck do this (p), how big could it be (range), and is the comparison fair (design). A good answer to one does not answer the others.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if you swap them |
| --- | --- | --- | --- |
| **p-value** vs **chance there is no effect** | If nothing were going on, how often would a gap this extreme appear? | Given this result, how likely is it that nothing is going on? (p cannot tell you) | Reading p = 0.03 as "97% likely to be real" |
| **5% threshold** vs **false share of findings** | Among tests of nothing, how many clear the bar? | Among results that cleared the bar, how many are tests of nothing? | Claiming only 5% of significant findings are false |
| **p-value** vs **effect size and range** | Is this gap hard for random labels to produce? | How big is it, and does that matter? | Treating a tiny, useless gap as important |
| **Luck noise** vs **bias** | Would a new random draw move the result? | Would the result stay wrong even with far more people? | Trusting a huge but unfair comparison |
| **Not significant** vs **no meaningful effect** | Did the gap fail to clear the bar? | Does the whole compatible range sit below what matters? | Dropping something that may work |
| **Many subgroups** vs **peeking** vs **forking paths** | Were many groups or outcomes tested? | Did the data decide when to stop, or which analysis to report? | Counting one reported test as one chance |
| **Pre-registration** vs **random assignment** | Was the question fixed before looking? | Were the groups made comparable by chance? | Believing a written plan removes confounding |

### Interleaved Practice Set

> [!question] Problem 1: The tutoring verdict  
> A school assigns 200 students by coin flip: 100 get tutoring and 100 do not. Pass rates are 60% with tutoring and 50% without, with p ≈ 0.16. The principal says, "Tutoring doesn't work." The school would pay for it if it raised pass rates by at least 5 points.
>
> What does the study show, and about how many students per group would shrink the luck margin to 5 points?

> [!check]- Answer & Why  
> The study is inconclusive. The luck margin is about $1.4/\sqrt{100} = 0.14$, or 14 points, so the compatible range is roughly **−4 to +24 points**. That includes no effect, slight harm and a very large benefit.
>
> The coin flip makes this a fair comparison, but it cannot make a small study precise.
>
> For a 5-point margin: $n = (1.4/0.05)^2 = 28^2 = 784$ per group. This is still not generous. If the true effect were exactly 5 points, a study of that size would clear the bar only about half the time.

> [!question] Problem 2: The Tuesday breakthrough  
> A new sign-up button shows no clear gain overall. The team then tests 12 separate, non-overlapping user groups. One group, with 50 users per version, shows a 22-point gain with p = 0.03. The report mentions only that group.
>
> What does p = 0.03 mean here, and why should you doubt both the discovery and its size?

> [!check]- Answer & Why  
> **Meaning:** if the button made no difference in that group, about 3% of shuffles would give a gap at least this extreme.
>
> **The discovery:** that 3% describes one test, but there were 12 chances. If nothing were going on anywhere, the chance of at least one false alarm would be $1 - 0.95^{12} \approx 46\%$.
>
> **The size:** with 50 per group, the rough bar is $1.4/\sqrt{50}$, about 20 points. Only a very large gap could be called significant, so a small real gain could appear in the report only if luck inflated it. The range is also wide, about 2 to 42 points.
>
> The group is a lead. Test it again with the group and outcome fixed in advance.

> [!question] Problem 3: The very confident sleep app  
> A company compares 40,000 people who chose to use its app with 40,000 who did not. "Felt rested" is 52% among users and 50% among non-users, with a tiny p-value. You would pay for the app only if it helped by at least 5 points.
>
> Should you buy it?

> [!check]- Answer & Why  
> This study gives no good reason to buy it.
>
> - The margin is about $1.4/\sqrt{40{,}000} = 0.7$ points, so the range is roughly **1.3 to 2.7 points**. Both ends fall below your 5-point line.
> - The tiny p says random labels would rarely produce this gap. But the labels were not random, because people chose them.
> - Users may already care more about sleep. That could create some or all of the gap, and a larger sample would not remove it.
>
> The range does not settle what the app truly causes. It describes luck around an observed difference that may be biased.

> [!question] Problem 4: One thousand ideas  
> A lab tests 1,000 ideas, of which 100 are true. It uses p < 0.05 and has 80% power for the true ones. A colleague says, "So only 5% of our significant results are false."
>
> Find the expected false share. What happens if power drops to 40%?

> [!check]- Answer & Why
>
| Power | True finds | False alarms | False share of significant results |
| --- | --- | --- | --- |
| 80% | 80 | 900 × 0.05 = 45 | 45 / 125 = **36%** |
| 40% | 40 | 45 | 45 / 85 ≈ **53%** |
>
> The colleague used the wrong denominator. The 5% applies to the 900 false ideas, not to the list of significant results. Lower power loses true finds while the expected number of false alarms stays the same. The true finds that survive the filter will also tend to look bigger than they are.

### Novel Transfer Challenge

> [!question] The beekeepers' winter syrup  
> A beekeeping club tries a new winter syrup. Members choose which hives get it, and many pick their healthiest-looking ones. Spring survival is 32 of 40 hives with syrup and 24 of 40 without.
>
> Members also checked honey yield and mite counts, split hives into shaded and sunny, and looked at results at four inspections. The newsletter announces: "Syrup cuts mites in shaded hives, p = 0.01!"
>
> The club would use the syrup if it improved survival by at least 10 points.
>
> 1. What can you say about survival?
> 2. How much weight should the headline get?
> 3. What study would you run next?

> [!check]- Answer & Why  
> **1. Survival.** The rates are 80% and 60%, a 20-point gap. The rough margin is $1.4/\sqrt{40} \approx 22$ points, giving a range of about **−2 to +42 points**. It runs from no benefit to a huge one, and crosses your 10-point line.
>
> There is a bigger problem: healthier hives were more likely to get syrup. They might have survived more often anyway. Also, hives in the same yard share weather and disease, so they are not fully separate and the real luck margin may be wider.
>
> **2. The headline.** Treat it as a lead only. Three outcomes, three views (all, shaded, sunny) and four inspections allow up to 36 looks. These tests overlap, so $1 - 0.95^{36}$ is not the exact false-alarm chance. Still, p = 0.01 was picked from many opportunities, and the unfair assignment affects mite counts too.
>
> **3. Next study.**
>
> - Assign syrup by coin flip, separately within each yard.
> - Write down one main outcome (spring survival), one analysis and one end date before starting.
> - Plan the size around the 10-point line. A margin of 10 points needs about $(1.4/0.10)^2 = 196$ hives per group, and reliably catching a 10-point effect needs considerably more, roughly double.
> - Report the gap and its range, whatever p turns out to be.
>
> If the club cannot reach that many hives, it could join with other clubs. A smaller trial can still be reported honestly, but it should not be expected to settle the question.
