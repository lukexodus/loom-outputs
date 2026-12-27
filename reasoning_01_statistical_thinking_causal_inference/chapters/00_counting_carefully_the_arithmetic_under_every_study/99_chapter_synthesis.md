## Chapter 0 Synthesis: Counting Carefully: The Arithmetic Under Every Study

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Decide who or what is being counted"] --> B["Share or rate = count ÷ group size"]
    S["Squares and roots: side and area scale differently"] -->|"area can be the group size"| B

    B --> C["Compare rates: gap and relative change"]
    B --> D["Two-way table: the words after 'of' set the denominator"]
    D -->|"group sizes give the mix"| E["Overall rate = weighted average of group rates"]
    E -->|"mixes differ"| F["Overall comparison can mislead or reverse"]
    E --> G["One summary number can hide spread"]
    S -.->|"tool used later to measure spread"| G

    B -->|"over many repeats"| H["Chance = long-run share"]
    D -->|"does knowing one result change the other share?"| I["Independent or not"]
    H --> I
    I -->|"if independent"| J["All: multiply. At least one: 1 − none"]
    H --> K["More repeats: share usually settles closer to the chance"]

    A --> L["Scatterplot: one dot per unit"]
    G -->|"group averages as dots lose individual pairings"| L
    L --> M["Association between variables"]
    M -.->|"not enough by itself to show"| N["Cause"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode | Quick check |
| --- | --- | --- | --- | --- |
| **Count** vs **rate** | You need the number of people affected, such as beds needed | You are comparing groups of different sizes | The bigger group looks worse only because it is bigger | "Out of how many, over what time?" |
| **Percentage points** vs **percent change** | Reporting new − start | Reporting (new − start) ÷ start | Calling 2% → 3% "a 1% increase" | "Than what starting rate?" |
| **Of A, share that are B** vs **of B, share that are A** | The group in question is A | The group in question is B | "Most late students walk" becomes "most walkers are late" | Put the words after "of" underneath |
| **Midpoint** vs **weighted average** | Groups are the same size | Group sizes differ | A small group counts as much as a large one | Total successes ÷ total people |
| **Overall rate** vs **group-by-group rates** | You want what happened to everyone together | You want like compared with like | A difference in mix is read as a difference in performance | "What was the mix?" |
| **Average** vs **spread** | You want total ÷ number | You want to know how far values sit from it | Assuming most people are near the average | Look for extreme values |
| **Scaling the side** vs **scaling the area** | A length is multiplied by $k$, so area is multiplied by $k^2$ | Area is multiplied by $m$, so side is multiplied by $\sqrt{m}$ | Thinking double side means double area | Picture the four copies |
| **All of** vs **at least one** | Every event must happen: multiply if independent | One success is enough: 1 − chance of none | Adding chances and passing 100% | "What does 'none' look like?" |
| **Independent** vs **linked events** | Learning one result leaves the other's chance unchanged | A shared cause or influence changes it | Multiplying chances for two things that fail together | Compare "B given A happened" with "B overall" |
| **Group dots** vs **individual dots** | The claim is about places, classes or other groups | The claim is about people | A town-level trend is read as a person-level trend | "Who is each dot?" |
| **Association** vs **cause** | Describing what tends to go together | Claiming that changing one would change the other, which needs more evidence | "Linked to" is read as "produces" | "What did the data actually record?" |

### Interleaved Practice Set

> [!question] 1. The fountain notice  
> A school notice says: "82% of the students who got stomach aches this week drank from the old fountain."
>
|  | Stomach ache | No stomach ache | Total |
| --- | --- | --- | --- |
| Drank from fountain | 36 | 264 | 300 |
| Did not drink | 8 | 92 | 100 |
>
> Is the 82% correct? How much more common were stomach aches among drinkers? Does this show the fountain caused them?

> [!check]- Answer & Why
>
> - **The 82% is correct.** Of the 44 students with aches, 36 drank: $36 \div 44 \approx 82\%$.
> - **The fair comparison runs the other way.** Drinkers: $36 \div 300 = 12\%$. Non-drinkers: $8 \div 100 = 8\%$.
> - **Gap:** 4 percentage points. **Relative change:** $4 \div 8 = 50\%$ more. At the non-drinkers' rate, 300 students would give 24 cases, so there are 12 extra.
> - **Cause is not shown.** This is an association. Drinkers may differ in other ways, such as being the students who play outside at lunch.
>
> **Why it matters:** 82% sounds huge partly because most students (300 of 400) drank from the fountain.

> [!question] 2. Two pumps  
> A building has two water pumps. Over 100 stormy days, pump A failed on 10, pump B failed on 10, and **both** failed on 8. A manager says: "Each fails 10% of the time, so both fail only 1% of the time." What is wrong, and on how many days did at least one fail?

> [!check]- Answer & Why
>
> - **The pumps are not independent.** B failed on $10 \div 100 = 10\%$ of all stormy days, but on $8 \div 10 = 80\%$ of the days when A failed.
> - **Multiplying does not apply.** $0.1 \times 0.1 = 0.01$ would mean about 1 day in 100. The record shows 8 days, which is 8 times as many (a gap of 7 points).
> - **At least one failed:** $10 + 10 - 8 = 12$ days. Subtract 8 because those days were counted twice.
>
> **Why it matters:** a backup protects less when it tends to fail at the same time as the thing it backs up. A shared power line would be one thing to check.

> [!question] 3. The review center's big year  
> A review center advertises: "Our pass rate jumped from 46% to 64%. Our teaching improved!"
>
|  | First-time takers | Repeat takers |
| --- | --- | --- |
| Year 1 | 80 people, 40% passed | 20 people, 70% passed |
| Year 2 | 20 people, 40% passed | 80 people, 70% passed |
>
> Check the numbers, describe the change two ways, and judge the claim.

> [!check]- Answer & Why
>
> - **Year 1:** $32 + 14 = 46$ passes out of 100. **Year 2:** $8 + 56 = 64$ out of 100. Both figures are correct.
> - **Change:** +18 percentage points, or $18 \div 46 \approx 39\%$ more.
> - **The claim is not supported.** Neither group's rate moved. Only the mix moved, toward the group with the higher rate.
> - **Midpoint trap:** $(40\% + 70\%) \div 2 = 55\%$ is neither year's result, because the groups were not equal in size.

> [!question] 4. Two square districts  
> In the same month, North District (a square with 2 km sides, 8,000 residents) had 60 fever cases. South District (a square with 6 km sides, 36,000 residents) had 180. A headline says: "South hit three times harder." Do you agree?

> [!check]- Answer & Why
>
| Measure | North | South |
| --- | --- | --- |
| Cases | 60 | 180 |
| Cases per 1,000 residents | $60 \div 8{,}000 = 7.5$ per 1,000 | $180 \div 36{,}000 = 5$ per 1,000 |
| Area | $2^2 = 4$ km² | $6^2 = 36$ km² |
| Cases per km² | 15 | 5 |
>
> - **South has three times the count**, but "hit harder" suggests risk to a resident, and that is higher in North: 2.5 more per 1,000, or 50% more.
> - **South's side is 3 times as long, so its area is 9 times as large**, not 3 times.
> - **The question picks the measure.** Use counts to plan medicine supplies, cases per resident to compare risk, and cases per km² to see how closely packed the cases are.

### Novel Transfer Challenge

> [!question] The seed flyer  
> A flyer promotes a new rice seed, "SunRise." Judge each claim.
>
> **Claim A.** "Our square test plot with 20 m sides gave 150 kg. The old seed's square plot with 10 m sides gave only 50 kg. Triple the harvest!"
>
> **Claim B.** "25% of SunRise farms had an excellent harvest, against 15% of old-seed farms."
>
| Excellent / total farms | SunRise | Old seed |
| --- | --- | --- |
| Irrigated | 24 / 80 | 7 / 20 |
| Rain-fed | 1 / 20 | 8 / 80 |
>
> **Claim C.** "We planted 3 showcase plots, and at least one had a bumper crop. With old seed, a plot has only a 20% chance of that."
>
> **Claim D.** A scatterplot with one dot per village shows that villages using more SunRise tend to have higher average income. "SunRise makes farmers richer."

> [!check]- Answer & Why  
> **A: the comparison reverses per square metre.**
>
> - Areas are $20^2 = 400$ m² and $10^2 = 100$ m², so the SunRise plot is 4 times as large.
> - SunRise gave $150 \div 400 = 0.375$ kg per m². Old seed gave $50 \div 100 = 0.5$ kg per m².
> - SunRise produced **25% less** for each square metre.
>
> **B: the totals are correct, but the mix drives them.**
>
> - Overall: $25 \div 100 = 25\%$ against $15 \div 100 = 15\%$.
> - Irrigated: **30%** against **35%**. Rain-fed: **5%** against **10%**. SunRise is 5 points lower in both.
> - Most SunRise farms were irrigated, where excellent harvests were more common with either seed.
> - With half of each land type, SunRise would give 17.5% and old seed 22.5%.
>
> **C: this result is unremarkable.**
>
> - If old-seed plots are independent, the chance of no bumper crop in 3 plots is $0.8^3 = 0.512$.
> - The chance of at least one is $1 - 0.512 = 0.488$, **about half**.
> - The flyer compares a three-plot result with a one-plot chance. Neighbouring plots may also share weather and soil, so ask how independent they are and how many of the 3 succeeded.
>
> **D: the plot shows a village-level association only.**
>
> - Each dot is a village, so it cannot show that the farmers who planted SunRise are the ones earning more.
> - Even farm-by-farm data showing the same link would not by itself show cause. Irrigation or existing wealth could be connected to both seed choice and income.
>
> **Bottom line:** the flyer does not show that SunRise is better. A and B point the other way in these numbers, although that alone does not prove SunRise is worse. A stronger test would compare the two seeds on plots of equal size and similar land under the same conditions, repeated many times.
