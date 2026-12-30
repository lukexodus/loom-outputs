## Chapter 0 Synthesis: Pretraining: Counting, Comparing, and Tracing Cause

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Name the whole: of whom?"] --> B["Picture a crowd and count heads"]
    B --> C["Groups inside groups: of those"]
    C --> D["Compare: subtract for the gap, divide for the ratio"]
    D --> E["Track over time: fixed step or fixed multiplier?"]
    D --> F["Luck check: out of how many?"]
    E --> F
    F --> G["Trace cause: is this a fair comparison, and what changed?"]
    H["Prices and rules"] --> I["Rewards and costs change"]
    I --> J["People adapt"]
    J --> K["Flows change, then stocks"]
    K -->|"feedback"| I
    J -->|"can change who is counted"| A
    K -->|"produces new counts"| G
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** share of sick who ate it **B:** share of eaters who got sick | You start with sick people and look back at what they did | You start with eaters and ask what happened to them | Swapping the bottom number |
| **A:** gap **B:** ratio | You need how many more or fewer people | You need how many times as large | "Twice the risk" hides whether it is 1 extra in 10,000 or 200 extra in 1,000 |
| **A:** percentage points **B:** percent change | Subtracting one percentage from another | Describing the change relative to the old value | Going from 10% to 15% is 5 points higher, but 50% higher |
| **A:** fixed step **B:** fixed multiplier | Differences over equal time gaps stay the same | Ratios over equal time gaps stay the same | Drawing a straight line through repeated multiplication |
| **A:** flow **B:** stock | Counting what enters or leaves during a period | Counting what is there now | "New cases fell, so fewer people are sick" |
| **A:** reinforcing loop **B:** balancing loop | A change feeds itself | A change meets pushback | Assuming growth continues with nothing pushing back |
| **A:** luck **B:** unfair comparison | Small counts could produce the gap by chance | The groups differ, or are measured differently | Expecting a bigger sample to repair unfairness |

### Interleaved Practice Set

> [!question] 1. The two villages  
> A poster says: "Flu risk in Village A is 100% higher than in Village B!" In Village A, 4 of 20 people got flu. In Village B, 200 of 2,000 did.
>
> Rewrite the claim as a report sentence per 1,000. Then say how much you would trust it.

> [!check]- Answer & Why
>
> - Village A: $4 \div 20 = 20\%$, or 200 per 1,000.
> - Village B: $200 \div 2{,}000 = 10\%$, or 100 per 1,000.
>
> **Report sentence:** "200 per 1,000 instead of 100 per 1,000: 100 more per 1,000, or 2 times the risk."
>
> The arithmetic is right, but Village A is small. Each person there is worth 5 percentage points, or 50 per 1,000 in the pictured crowd. With 2 cases instead of 4, the two villages would match.
>
> If each of 20 people had a separate 10% chance, 4 or more cases would happen about 1 time in 8. Luck alone is a believable explanation. Picturing 1,000 people did not add any observed people to Village A.

> [!question] 2. The water station  
> At a fair, 1,000 people attended and 800 drank from a new water station. Later, 50 people had stomach illness, and 40 of them had drunk from the station. An organizer says, "80% of the sick drank there, so the station made people sick."
>
> Test the claim.

> [!check]- Answer & Why
>
|  | Sick | Not sick | Total |
| --- | --- | --- | --- |
| Drank | 40 | 760 | 800 |
| Did not drink | 10 | 190 | 200 |
| Total | 50 | 950 | 1,000 |
>
> - Among drinkers: $40 \div 800 = 5\%$
> - Among non-drinkers: $10 \div 200 = 5\%$
>
> The gap is 0 and the ratio is 1. Most sick people drank there because **most people** drank there. These counts give no sign that the station raised the risk.

> [!question] 3. Two towns  
> Town X has 10 new cases in week 1, then 20, 40 and 80. Town Y has 100, then 150, 200 and 250.
>
> a) If both rules hold, in which week does Town X first have more new cases than Town Y?  
> b) In week 8, Town X actually reports 500 new cases, and 300 sick people recover. No one else enters or leaves the sick group. New cases were 640 in week 7. Is the number currently sick falling?

> [!check]- Answer & Why  
> **a) Week 7.** Town X doubles, while Town Y adds 50.
>
| Week | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- |
| Town X | 80 | 160 | 320 | 640 |
| Town Y | 250 | 300 | 350 | 400 |
>
> **b) No, it rises by 200.** Inflow is 500 and outflow is 300. The inflow fell from 640, but it is still larger than the outflow.
>
> The doubling rule predicted 1,280 new cases in week 8, so it has stopped holding. The counts alone do not tell you why.

> [!question] 4. The clinic fee  
> A clinic adds a small fee per visit. Monthly visits fall from 500 to 400. Within those totals, blood pressure follow-ups fall from 100 to 70, and visits for mild colds fall from 200 to 150. A manager says, "Visits are down 20%, so we removed the unnecessary ones."
>
> Is that supported? What percent increase would bring visits back to 500?

> [!check]- Answer & Why  
> **Not supported.**
>
> - Follow-ups fell by 30 out of 100, which is 30%.
> - Mild cold visits fell by 50 out of 200, which is 25%.
>
> Follow-ups, which may matter a great deal for health, fell by a larger share than cold visits. A price can discourage useful care as well as less useful care. Patients may not be able to judge which is which.
>
> Returning from 400 to 500 takes $100 \div 400 = 25\%$ more visits, not 20%, because the starting number is now 400.
>
> These before-and-after counts also do not prove the fee caused the whole drop. Check what else changed, and how much visits usually vary from month to month.

### Novel Transfer Challenge

> [!question] The bonus that "improved" blood pressure  
> A health department pays clinics a bonus based on the share of listed patients whose blood pressure is controlled. A clinic may remove patients from its list.
>
> At the start of the year, a clinic has 500 controlled patients out of 1,000 listed. At the end, it has 480 controlled out of 800 listed. The headline reads: "Blood pressure control up 20%!"
>
> 1. Is the arithmetic right?
> 2. Did more people get their blood pressure controlled?
> 3. How could the rule produce this result?
> 4. What would you change or check?

> [!check]- Answer & Why  
> **1. The arithmetic is right.** The share rose from 50% to 60%. That is 10 percentage points, or $60 \div 50 = 1.2$ times as large, so 20% higher.
>
> **2. The counts do not show that.** Controlled patients fell from 500 to 480. The whole also shrank, from 1,000 to 800.
>
> Suppose all 200 removed patients had uncontrolled blood pressure, and nobody's health changed. The clinic would show $500 \div 800 = 62.5\%$. So a rise to 60% can happen with no health improvement at all.
>
> **3. The rule rewards a share.** A clinic can raise a share by helping more patients (the top) or by removing hard-to-treat patients (shrinking the bottom). The second route can feed itself: removals raise the share, the share earns a bonus, and the bonus rewards more removals. That would be a reinforcing loop.
>
> This is a possible mechanism, not proof of what the clinic did. Patients may have moved or left for other reasons.
>
> **4. Checks and changes:**
>
> - Follow the **original 1,000 people**, including those removed.
> - Report counts along with percentages.
> - Audit reasons for removal, which adds pushback against gaming.
> - Compare with similar clinics that had no bonus.
> - If a clinic is tiny, expect its share to swing widely by luck.
>
> **The chapter in one pass:** name the whole, count the people, compare both ways, watch the change over time, consider luck, and ask who had a reason to change what got counted.
