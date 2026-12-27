## Chapter 8 Synthesis: Natural Experiments: Borrowing the World's Coin Flips

The chapter comes down to one move. When people choose their own treatment, find something **outside that choice** that sorted them, then try hard to break the story that it was as good as a coin flip.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Hidden traits"] --> C["Who gets the treatment"]
    H --> O["Outcome"]
    C -->|"effect we want to learn"| O

    C --> Q{"What sorted people, apart from their own choice?"}

    Q -->|"a draw"| L["Lottery<br/>compare within ticket type"]
    Q -->|"a firm line"| R["Cutoff<br/>just above vs just below"]
    Q -->|"a policy in one place"| D["Twin town<br/>change minus change"]
    Q -->|"an outside nudge"| I["Instrument<br/>outcome gap / uptake gap"]

    L -->|"not every winner takes it up"| I
    R -->|"crossing only raises the chance"| I

    L --> S["Rival: what else split the same way at the same time?"]
    R --> S
    D --> S
    I --> S

    S --> P["Placebo: where should nothing happen?"]
    P --> K["Scope: who, where, when, what change?"]
    K --> V["A claim no wider than the evidence"]
```

### Side-by-Side Discrimination Table

**Which design?**

| Design | Use it when | It works only if | Typical failure | Whom it tells you about |
| --- | --- | --- | --- | --- |
| **Lottery** | A draw decided who got the offer | The draw was fair and you compare like tickets | Comparing across ticket types; comparing users with non-users | People who entered the draw |
| **Cutoff** | A firm score, age or size line decides | Nobody can precisely push across, and nothing else switches at the line | Gaming, or a second benefit at the same line | People near the line |
| **Twin town** | A policy starts in one place and not another | Without the policy, both would have **changed** alike | A bad-year start, different trends, spillover | The treated place, in that period |
| **Instrument** | A nudge shifts uptake but does not force it | It moves uptake, is as-if random and has one door | A side door, or hidden traits linked to the nudge | People the nudge moved |

**Which check?**

| Check | What it asks | What passing does **not** show |
| --- | --- | --- |
| **Balance check** | Were the groups alike on traits fixed beforehand? | That unmeasured traits match, or that nothing else happened afterwards |
| **Gaming check** | Are counts and earlier traits smooth at the line? | That no other rule uses the same line |
| **Earlier-trends check** | Did treated and twin move alike before? | That they would have kept doing so |
| **Placebo test** | With treatment absent and the suspect present, is the gap about zero? | Much, if the test is small or cannot see the suspect |
| **p-value** | Would a gap this large be surprising if luck alone were at work? | That the comparison is free of bias |

### Interleaved Practice Set

> [!question] Problem 1: The gym voucher  
> A city gives gym vouchers by lottery to 1,000 of 2,000 applicants. Among winners, 60% go regularly; among losers, 20% do. Winners average 6.0 sick days a year and losers 6.8.
>
> A report compares regular gym-goers with everyone else and finds a gap of 3 sick days. What is your estimate of the effect, and whom does it describe?

> [!check]- Answer & Why  
> **Do not use the 3-day gap.** People chose whether to go, so health and motivation are mixed into it.
>
> Start with the draw:
>
> - Outcome gap: $6.0 - 6.8 = -0.8$ sick days
> - Uptake gap: $0.60 - 0.20 = 0.40$
> - Ratio: $-0.8 / 0.40 = -2.0$ sick days
>
> Regular gym use cuts about 2 sick days **for people who go regularly because they won**. It says little about people who would go anyway or would never go.
>
> This needs one door. If the voucher also came with a free health check, winning could reduce sick days without any gym visits, and the ratio would no longer measure the gym alone.

> [!question] Problem 2: Laptops below 50  
> This year, students scoring below 50 get a laptop **and** tutoring. Those at 45–49 later score 7 points higher than those at 50–54, despite starting just below them. Last year the same line gave tutoring but no laptops, and the gap was 4 points in the same direction.
>
> What can you say about laptops?

> [!check]- Answer & Why  
> The 7-point gap belongs to the **package**, since two things switch at the same line.
>
> Last year works as a placebo: laptops absent, tutoring present. The expected gap for "it was all laptops" reasoning would be zero, but it was 4.
>
> A working estimate for laptops is $7 - 4 = 3$ points. It assumes that tutoring would have produced the same 4 points this year, that the two effects simply add, and that nothing else changed at the line. If laptops make tutoring work better, the 3 points includes that teamwork.
>
> Before believing it, check for scores bunching just below 50, especially once laptops were announced. The result concerns students near 50, not top scorers.

> [!question] Problem 3: The helmet campaign  
> Town A started a helmet campaign in 2024, right after a terrible 2023. Town B had no campaign.
>
| Head injuries | 2021 | 2022 | 2023 | 2024 |
| --- | --- | --- | --- | --- |
| Town A | 52 | 50 | 80 | 50 |
| Town B | 40 | 40 | 40 | 30 |
>
> The mayor says the campaign prevented 20 injuries. Do you agree?

> [!check]- Answer & Why  
> The mayor's arithmetic is $(50 - 80) - (30 - 40) = -20$. The **starting point** is the problem.
>
> The campaign was a response to an unusual spike, so much of the fall may be regression to the mean. Against A's 2021–22 average of 51, A changed by $-1$ while B changed by $-10$. That version gives $-1 - (-10) = +9$.
>
> This does not show that the campaign caused injuries. It shows that the answer swings widely with the baseline, so these data give no solid support for a benefit.
>
> Also ask why B fell in 2024. If A's campaign reached B's residents, B is no longer an untreated twin. If something unrelated happened only in B, it is a poor stand-in.

> [!question] Problem 4: "The placebo passed"  
> A study uses living near a college as a nudge toward attending. Nearby residents attend more and earn 3,000 more per year. As a placebo, the authors compare near and far among 40 people who left school too early to attend. The gap is 200, with a plausible range of $-4{,}800$ to $5{,}200$. They report "no significant side door." Are you reassured?

> [!check]- Answer & Why  
> **No.** The placebo's range includes zero, but it also includes 3,000, which is the whole gap being explained. A side door from better local jobs could account for all of it, and this test could easily miss that.
>
> "Not significant" is not the same as "shown to be about zero." You need a larger placebo group whose range is narrow around zero. You would also ask whether early leavers work in the same job market as the people who could attend.
>
> A huge main sample would not help: it shrinks luck in the 3,000, not bias from where people live.

### Novel Transfer Challenge

> [!question] The fertilizer coupon  
> In early 2024, Province X announces fertilizer coupons for farms **under 2 hectares**. Neighbouring Province Y offers none. In both provinces, an older irrigation rule also favours farms under 2 hectares. It was assigned from the 2023 land registry and has not been updated.
>
> Yield gaps are "just under minus just over," in tonnes per hectare.
>
> **Using current registered size:**
>
> - X's gap was 0.2 in 2023 and 0.8 in 2024.
> - In 2024, coupon use is 50% just under the line and 0% just over.
> - Farms just under rose from 400 to 520; farms just over fell from 400 to 280.
>
> **Using each farm's 2023 size:**
>
> - X's 2024 gap is 0.55.
> - Coupon use is 50% for farms originally under and 15% for farms originally over.
> - Y's gap was 0.2 in both years.
>
> The minister says: "Coupons raise yields by 1.2 tonnes per hectare on every farm." What do you conclude?

> [!check]- Answer & Why  
> **1. Find the minister's number.** The gap changed by $0.8 - 0.2 = 0.6$, and $0.6 / 0.5 = 1.2$.
>
> **2. Check for gaming.** The counts show about 120 farms moving under the line, probably by splitting or re-registering land. Current size is now partly a choice, so the two sides may differ in hidden ways.
>
> **3. Go back to a sorting they could not steer.** The 2023 sizes were recorded before the announcement. Use them as the nudge, even though some farms later moved.
>
> **4. Remove the rival.** The irrigation rule uses the same line. Its 2023 gap was 0.2, so the change linked to coupons is $0.55 - 0.2 = 0.35$. Y's steady 0.2 supports, but cannot prove, that the irrigation gap would have stayed put.
>
> **5. Divide by the uptake gap.** $0.35 / (0.50 - 0.15) = 0.35 / 0.35 = 1.0$ tonne per hectare.
>
> **6. Limit the claim.** A better estimate is about 1.0, for Province X farms near 2 hectares that used coupons because of their original size, in 2024. It does not cover every farm.
>
> **What could still break it:** splitting a farm might change yields by itself, which would be a second door. Compare farms that split without using coupons, remembering that they chose this and may differ from other farms.

**Carry out of this chapter:** *Who could choose, what else moved with the split, and whom does the answer describe?*
