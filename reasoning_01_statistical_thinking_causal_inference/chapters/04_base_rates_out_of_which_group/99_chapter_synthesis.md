## Chapter 4 Synthesis: Base Rates: Out of Which Group?

Every percentage is a share **of some group**. In this chapter, mistakes come from losing track of that group, or from quoting a relative change without its starting point.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Ask: out of which group?"] --> BR["Base rate in the group"]
    BR --> CASES["Number of real cases"]
    BR --> NON["Number of non-cases"]
    CASES -->|"times detection rate"| TP["Real positives"]
    NON -->|"times false-alarm rate"| FP["False positives"]
    TP --> SHARE["Share of positives that are real"]
    FP --> SHARE
    SEARCH["Search more innocent people for one culprit"] --> NON
    EVID["Independent evidence narrows the group"] --> BR
    SHARE --> ACT["How many flagged people can benefit from action"]
    CAUSE["Causal support for an effect"] --> GAP["Absolute risk change"]
    BASE["Baseline risk"] --> GAP
    REL["Relative change such as doubles or halves"] --> GAP
    GAP --> NNT["NNT or NNH"]
    ACT --> NET["Real-world payoff and harm"]
    NNT --> NET
    FLIP["Flipped conditional: wrong denominator"] -.->|"misreads"| SHARE
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask… | Use B when you ask… | Failure mode |
| --- | --- | --- | --- |
| **A:** Detection rate **B:** Share of positives that are real | "Of real cases, how many get flagged?" | "Of flagged people, how many are real cases?" | Quoting "detects 90%" as "a positive is 90% likely right" |
| **A:** False-alarm rate **B:** Share of positives that are false | "Of non-cases, how many get flagged?" | "Of flagged people, how many are non-cases?" | The prosecutor's fallacy |
| **A:** Overall accuracy **B:** Share of positives that are real | "Of everyone, how many were sorted correctly?" | "How far can I trust a flag?" | A rare condition lets a useless test score high accuracy |
| **A:** Relative change **B:** Absolute change | "How many times as large is the risk?" | "How many more or fewer people per 1,000?" | "Doubles!" sounds large even when the gap is tiny |
| **A:** Base rate **B:** Baseline risk | "How common is the condition in the group tested?" | "How often does the outcome happen without the exposure?" | Plugging in a number from a different group |
| **A:** Screening more of the same population **B:** Searching more innocent people for one culprit | Cases and non-cases grow together, so the mix stays | Only non-cases grow, so the share of true matches falls | Assuming "a bigger search" always works the same way |

### Interleaved Practice Set

> [!question] Problem 1: Screen, then treat  
> A condition affects 20 in 1,000 people. A test detects 90% of cases and has a 5% false-alarm rate. In a coin-flip trial among people **with** the condition, a drug cut the 5-year risk of a complication from 10% to 5%.
>
> Everyone who tests positive gets the drug. How many people are treated for each complication prevented? Assume the drug does nothing for people without the condition.

> [!check]- Answer & Why  
> **Tree, per 1,000 screened:**
>
> - 20 have the condition, and 18 test positive.
> - 980 don't, and 49 test positive.
> - 67 are treated, of whom only 18 (about 27%) have the condition.
>
> **Benefit:** the risk gap is 5 percentage points, so 18 × 0.05 = 0.9 complications prevented.
>
> **Answer:** 67 ÷ 0.9 ≈ **74 treated per complication prevented**.
>
> **Why:** the trial's NNT is 1,000 ÷ 50 = 20, but that applies to people who **have** the condition. False positives add treated people without adding benefit. This also assumes that cases found by screening resemble the trial's patients.

> [!question] Problem 2: The database hit  
> A DNA profile matches 1 in 100,000 innocent, unrelated people. Police search 500,000 records and get a hit. The prosecutor says, "There is only a 1 in 100,000 chance this person is innocent." The defense says, "So the match is worthless."
>
> Who is right? Assume the culprit is in the database, would certainly match, and there is no other evidence.

> [!check]- Answer & Why  
> **Neither.**
>
> - Expected innocent matches: about 500,000 × 1/100,000 = **5**.
> - True matches: **1**.
> - With nothing else to separate the matching people, the chance that a given one is innocent is about 5/6, or **83%**.
>
> The prosecutor flipped the conditional. The defense is also wrong: the match shrank the field from 500,000 people to about 6.
>
> **Extension:** if independent evidence had already narrowed the field to 200 people including the culprit, expected innocent matches would be about 199/100,000 = 0.002. The innocent share among matches would then be about **0.2%**.

> [!question] Problem 3: "Half the false alarms!"  
> A condition affects 10 in 1,000 people. A test detects 90% of cases. An upgrade cuts its false-alarm rate from 10% to 5%, with detection unchanged. Does this halve the chance that a positive is wrong? Use a crowd of 2,000.

> [!check]- Answer & Why  
> There are 20 cases (18 flagged) and 1,980 non-cases.
>
|  | False positives | Share of positives that are real | Share that are wrong |
| --- | --- | --- | --- |
| Before | 198 | 18/216 ≈ 8% | 92% |
| After | 99 | 18/117 ≈ 15% | 85% |
>
> **No.** The number of false alarms halves, but the share of positives that are wrong falls only from 92% to 85%. "Halves" was out of the **non-cases**, not out of the positives. In absolute terms, there are 99 fewer false alarms per 2,000 screened.

> [!question] Problem 4: Same headline, two patients  
> "Drug doubles clot risk!" The finding comes from a regression study. The yearly baseline is 2 in 10,000 for a young, healthy group and 30 in 1,000 for a high-risk group. Assume the doubling holds in both. Find each NNH and say what you would still question.

> [!check]- Answer & Why
>
| Group | Risk per 1,000, without → with | Gap per 1,000 | NNH for one year |
| --- | --- | --- | --- |
| Young, healthy | 0.2 → 0.4 | 0.2 | **5,000** |
| High-risk | 30 → 60 | 30 | **about 33** |
>
> **Still question:**
>
> - **Causation:** unmeasured confounders may remain after regression, so these NNH values hold only if the effect is causal.
> - **Transfer:** "doubling in both groups" was an assumption you were given. Check it before relying on it.
> - **Benefit:** harm alone can't settle whether to take the drug.

### Novel Transfer Challenge

> [!question] The AI-writing detector  
> A school runs 2,000 essays through a detector. About 5% were AI-written. The detector catches 90% of those and falsely flags 2% of honest essays.
>
> 1. The vendor says, "A flagged student has only a 2% chance of being innocent." Check this.
> 2. For students writing in a second language, the false-alarm rate is 10%. With the same base rate and detection rate, what share of their flags are innocent?
> 3. The school adds an oral check for flagged students. It confirms AI use for 80% of actual users and wrongly confirms it for 10% of honest students. Assume its errors are independent of the detector's. Among the original 2,000, what share of **confirmed** students are innocent, and what is the cost of this step?
> 4. The vendor adds, "AI use fell from 10% to 5% the year after schools adopted our tool." Can you compute an NNT from this?

> [!check]- Answer & Why  
> **1. False.** There are 100 AI essays (90 flagged) and 1,900 honest ones (38 flagged). The innocent share is 38/128 ≈ **30%**. The 2% is the share of **honest essays** that get flagged.
>
> **2.** Picture 200 such essays: 10 AI (9 flagged) and 190 honest (19 flagged). The innocent share is 19/28 ≈ **68%**. Most flags in this group are wrong, so one overall figure hides a serious unfairness.
>
> **3.** Of the 90 real flags, 72 are confirmed. Of the 38 false flags, about 4 are confirmed. The innocent share is about 4/76, or **5%**.
>
> The cost is that 18 more AI users slip through, for 28 missed out of 100. Independent evidence makes a confirmation far more trustworthy, but catches fewer users. If the oral check also penalized second-language speakers, the independence assumption could fail and 5% would be too optimistic.
>
> **4. Not yet.** The absolute drop is 5 per 100, but a before-and-after figure with no comparison group does not show that the tool caused it. Rules or assignment formats may have changed, and you need to know how AI use was measured. If the detector itself did the measuring, students may simply have learned to evade it. Establish causal support first, then use the gap.
