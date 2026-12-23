## Chapter 6 Synthesis: The p-Value and Multiple-Testing Traps

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["One p-value: how surprising is this if there is no effect?"]

    P --> Q["Question: is this hit real?"]
    R["Low prior share of real effects"] --> FS["Larger false share among hits"]
    LP["Low power"] --> FS
    A["Higher false-alarm rate"] --> FS
    Q --> FS

    MT["Many tests in one family"] --> A
    PK["Peeking: data decide when to stop"] --> A
    FP["Forking paths: data steer the analysis"] --> A

    LP --> WC["Winner's curse: selected effects look too big"]
    SF["Keeping results only if they pass a filter"] --> WC

    MT --> C{"What must be controlled?"}
    C -->|"Chance of any false rejection"| F["FWER: Holm or Bonferroni"]
    C -->|"Average share of false discoveries"| D["FDR: BH or BY"]

    PK --> S["Fix: sequential thresholds set in advance"]
    FP --> PL["Fix: plan first, then confirm on fresh data"]
    SF --> PL

    F --> T["Stricter bar: fewer false alarms"]
    D --> T
    S --> T
    T --> COST["Trade-off: less power at the same sample size"]
    COST --> LP
```

**The chapter in one line:** a p-value can only be judged once you know how many chances it had, how it was chosen, and how plausible the idea was to begin with.

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | Failure mode if mixed up |
| --- | --- | --- |
| **$\alpha$** vs **false share** | $\alpha$ is counted among no-effect ideas. False share is counted among hits. | Saying "only 5% of our wins are false." |
| **p-value** vs **chance the finding is false** | The p-value is computed *assuming* no effect. The second also depends on prior share and power. | Reading $p = 0.04$ as "96% likely real." |
| **FWER** vs **FDR** | FWER: use when even one false rejection is unacceptable. FDR: use when a few false leads are tolerable. | Using FDR for a costly, irreversible decision, or FWER for a broad screen and missing many leads. |
| **Bonferroni** vs **Holm** | Both control FWER under any dependence. Holm relaxes the bar step by step and stops at the first failure. | Losing power by using Bonferroni when you only need reject or don't-reject decisions. |
| **Holm** vs **BH** stopping rule | Holm stops at the **first failure**. BH looks for the **last pass**. | Stopping BH early and losing discoveries. |
| **BH** vs **BY** | BH needs independence or suitable positive dependence. BY works under any dependence but is stricter. | Claiming an FDR guarantee that the dependence does not support. |
| **Peeking** vs **planned sequential testing** | Ask whether the looks and their bars were fixed beforehand. | Using 0.05 at every look and calling it early stopping. |
| **Multiple testing** vs **forking paths** | Multiple testing: you can list the tests run. Forking paths: the data could have led you to different tests, even if you ran only one. | Correcting for one reported test when many choices were open. |
| **False discovery** vs **winner's curse** | The first is about whether an effect exists. The second is about how big it appears after selection. | Expecting a real but selected effect to repeat at full size. |

### Interleaved Practice Set

> [!question] Problem 1: The impatient product team  
> A team tests 1,000 ideas, of which 100 are real. With a planned analysis, $\alpha = 0.05$ and power is 0.80.
>
> The team then switches to checking five times and stopping at the first $p < 0.05$. Suppose this raises the false-alarm rate to 14.5% and power to 90%.
>
> What is the false share before and after? Why doesn't the extra power make up for the peeking?

> [!check]- Answer & Why  
> **Planned:** $100 \times 0.80 = 80$ true hits and $900 \times 0.05 = 45$ false hits. False share $= 45/125 = 36\%$.
>
> **Peeking:** $100 \times 0.90 = 90$ true hits and $900 \times 0.145 = 130.5$ false hits. False share $= 130.5/220.5 \approx 59\%$.
>
> **Why:** power only acts on the 100 real ideas, while the higher false-alarm rate acts on the 900 others. You gain 10 true hits and 85.5 false ones.

> [!question] Problem 2: One list, three answers  
> A team runs 10 independent tests, planned in advance. The sorted p-values are:
>
> 0.001, 0.0052, 0.012, 0.022, 0.024, 0.029, 0.11, 0.24, 0.51, 0.83
>
> 1. How many are rejected by Bonferroni, Holm and BH, each at level 0.05?
> 2. The team wants a shortlist for cheap follow-up experiments. Which method fits?

> [!check]- Answer & Why  
> **Bonferroni:** the bar is $0.05/10 = 0.005$. **1 rejection.**
>
> **Holm:** $0.001 \le 0.005$ passes, $0.0052 \le 0.00556$ passes, and $0.012 > 0.00625$ fails. Stop. **2 rejections.**
>
> **BH:** the bars are 0.005, 0.010, 0.015, 0.020, 0.025, 0.030 and so on. Rank 4 fails ($0.022 > 0.020$), but ranks 5 and 6 pass. Rank 6 is the last pass, so reject the first six. **6 rejections.**
>
> **Choice:** BH, because a few false leads are tolerable when follow-up is cheap. This does not mean exactly 5% of these six (0.3 of a finding) are false. FDR is an average over many studies.

> [!question] Problem 3: The one that worked  
> A researcher could analyze 4 outcomes in 3 user groups. She looks at all 12 combinations and reports only the best one: $p = 0.012$, with a large lift.
>
> 1. For intuition, treat the 12 tests as independent with no real effects. What is the chance of at least one $p < 0.05$?
> 2. Does the result pass Bonferroni for 12 tests?
> 3. What should you think about the size of the lift?

> [!check]- Answer & Why
>
> 1. $1 - 0.95^{12} \approx 0.46$. A "significant" result would turn up nearly half the time from noise alone. Real overlapping analyses are not independent, so the exact figure would differ.
> 2. The bar is $0.05/12 \approx 0.0042$. Since $0.012 > 0.0042$, it **does not pass**.
> 3. It is probably overstated, because it was picked for looking best. This is the winner's curse.
>
> **Next step:** treat it as exploratory. Specify that one outcome and group in advance, then test it on fresh data.

> [!question] Problem 4: Just lower the bar?  
> Only 10% of a lab's ideas are real. Its small studies have 20% power at $\alpha = 0.05$.
>
> A colleague proposes $\alpha = 0.005$ to solve the problem. At the same sample size, suppose power falls to 5%. Per 1,000 ideas, what happens to the false share? Is the problem solved?

> [!check]- Answer & Why  
> **At 0.05:** $100 \times 0.20 = 20$ true hits and $900 \times 0.05 = 45$ false hits. False share $= 45/65 \approx 69\%$.
>
> **At 0.005:** $100 \times 0.05 = 5$ true hits and $900 \times 0.005 = 4.5$ false hits. False share $= 4.5/9.5 \approx 47\%$.
>
> **Not solved.** Nearly half the hits are still false, and 95 of the 100 real effects are missed. The few that pass are likely to have badly inflated estimates. A larger sample is needed to restore power.

### Novel Transfer Challenge

> [!question] The asthma alarm  
> A city monitors asthma clinic visits in 60 neighborhoods. Every week for 8 weeks, an analyst tests each neighborhood for a rise, using all data collected so far. Any $p < 0.05$ raises a flag, and that neighborhood's monitoring stops.
>
> In week 6, one small neighborhood shows visits up from 4 to 8, with $p = 0.03$. A press release says: "Asthma has doubled. There is only a 3% chance this is a false alarm."
>
> 1. Name the problems with this claim.
> 2. If there were no real rises anywhere, what would happen with just **one** look per neighborhood? Assume independent tests that each reject with chance 0.05.
> 3. A false citywide alarm would be very costly. Propose a valid flagging rule.
> 4. What should happen next for this neighborhood?

> [!check]- Answer & Why  
> **1. Problems**
>
> - **Misread p-value:** 0.03 is not the chance of a false alarm. It is computed assuming there is no rise.
> - **Many tests:** 60 neighborhoods give 60 chances for noise to cross the bar.
> - **Peeking:** up to 8 looks each adds more chances.
> - **Winner's curse:** "doubled" comes from a flagged result with small counts, so the size is likely exaggerated.
> - **Unknown prior share:** we don't know how often real rises occur, so we can't say how likely this flag is to be false.
>
> **2. One look each:** we expect $60 \times 0.05 = 3$ false flags. The chance of at least one is $1 - 0.95^{60} \approx 95\%$.
>
> **3. A valid rule:** fix the 8 looks in advance and apply Bonferroni over all $60 \times 8 = 480$ tests. The bar is $0.05/480 \approx 0.0001$. This keeps FWER at or below 5% even though the looks and neighborhoods are dependent, provided each p-value is valid. The cost is lower power, so real rises may be caught later or missed. Sequential methods designed for repeated monitoring may do better.
>
> If the goal were only a list of places to inspect, FDR control could be reasonable. Dependence would need care (BY rather than assuming BH is safe), and running it afresh each week would not automatically control FDR across all weeks.
>
> **4. Next:** investigate, without announcing a doubling. Check the records, then test this one neighborhood on **new** weeks with a rule set in advance. Waiting has a health cost, so low-cost precautions can start while evidence is collected.
