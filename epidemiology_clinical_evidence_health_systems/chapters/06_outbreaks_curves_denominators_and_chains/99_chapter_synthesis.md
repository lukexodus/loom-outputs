## Chapter 6 Synthesis: Outbreaks: Curves, Denominators, and Chains

The chapter follows one chain: **infections happen, only some get seen, and you judge the outbreak from what was seen.** For any number, ask three questions: *Who is counted? Out of whom? Is the count finished?*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SRC["Shared source"] --> INF["All infections"]
    CON["Contacts per case × share infected"] --> R["R: average infections per case"]
    IMM["Immunity from vaccine or past infection"] -->|"fewer susceptible"| R
    LAY["Control layers"] -->|"each lets a fraction through"| R
    R --> TH{"Above or below 1?"}
    TH -->|"sets direction"| INF
    R --> SPD["Growth or decline speed"]
    INT["Generation interval: days per round"] --> SPD
    SPD --> INF
    UNE["Uneven spread and superspreading"] -->|"small numbers: fizzles and bursts"| INF
    INF -->|"testing rules and missed cases"| CONF["Confirmed cases"]
    CONF -->|"onset dates and reporting delay"| CUR["Epidemic curve"]
    CONF --> MEAS["Incidence, prevalence, attack rates"]
    INF -->|"death lag and missed deaths"| DTH["Counted deaths"]
    DTH --> CFR["CFR: deaths ÷ confirmed cases"]
    CONF --> CFR
    DTH --> IFR["IFR: deaths ÷ all infections"]
    INF -->|"estimated, e.g. antibody survey"| IFR
    CUR --> DASH["Dashboard judgment"]
    MEAS --> DASH
    CFR --> DASH
    IFR --> DASH
    DASH -->|"decides action"| LAY
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if swapped |
| --- | --- | --- | --- |
| **A:** Incidence **B:** Prevalence | You want *new* cases over a period | You want *existing* cases at a time | Longer-lasting illness looks like faster spread |
| **A:** Attack rate **B:** Secondary attack rate | You want the share of an at-risk group that got sick | You want the share of susceptible contacts infected after a first case | First cases or immune people distort household spread |
| **A:** CFR **B:** IFR | You mean risk of death among *confirmed cases* | You mean risk of death among *all infections* | Missed mild infections make risk per infection look too high |
| **A:** $R_0$ **B:** Effective $R$ | No immunity or control yet, in a stated setting | Conditions as they are now | You plan today's response with yesterday's conditions |
| **A:** $R$ **B:** Generation interval | You ask how many each case infects | You ask how long each round takes | A high-$R$, slow illness gets ranked as the faster one |
| **A:** Generation interval **B:** Serial interval | Timing infection to infection | Timing symptom onset to symptom onset | An observable stand-in is treated as exact |
| **A:** Herd immunity threshold **B:** Vaccine coverage needed | You need the share *immune* | You need the share *vaccinated* | Coverage target is set too low |
| **A:** Shared-source curve **B:** Person-to-person curve | One hump fits one exposure and the incubation range | Successive waves fit rounds of spread | You hunt for a source when you need to break chains, or the reverse |
| **A:** Average $R$ **B:** Spread of cases around it | You project large totals | You judge small clusters, events and tracing | A few fizzles get read as "it cannot spread" |
| **A:** Test positivity **B:** Prevalence | You describe results among those tested | You describe illness among everyone present | A change in who gets tested looks like a change in the town |
| **A:** Reporting delay **B:** Death lag | Recent onsets are not yet counted | Recent cases have not yet reached their outcome | You see a false decline, or falsely low deadliness |

### Interleaved Practice Set

> [!question] Problem 1: The dinner and the households  
> 120 people attend a Saturday dinner, all able to catch the illness. 30 fall ill, with onsets from Sunday to Tuesday. The usual incubation period is 1–3 days.
>
> The 30 live with 75 people who did **not** attend. Of these, 5 are already immune. 14 of the others fall ill from Thursday to Saturday.
>
> 1. What is the dinner attack rate?
> 2. What is the household secondary attack rate?
> 3. What does the two-part pattern suggest?
> 4. Is $14/30$ the value of $R$?

> [!check]- Answer & Why
>
> 1. $30/120 = 25\%$.
> 2. $14/(75-5) = 14/70 = 20\%$. Immune people leave the bottom number.
> 3. The first hump fits a shared exposure at the dinner. The later cases fit spread from person to person at home. This is suggestive, not proof.
> 4. No. $14/30 \approx 0.47$ counts only household spread from these cases. $R$ includes everyone each case infects, at home or elsewhere.

> [!question] Problem 2: The mayor's two claims  
> Week 1 had 2,000 tests and 200 positives. Week 4 had 8,000 tests and 480 positives.
>
> Separately, there are 1,500 confirmed cases to date and 15 deaths. 500 of those cases are too recent to have an outcome, and none of them has died. An antibody survey estimates 5,000 total infections in the *older* group, the one that contains the other 1,000 confirmed cases.
>
> The mayor says: "Infections rose 2.4 times, and the illness kills 1%." Check both claims.

> [!check]- Answer & Why  
> **Rise:** Confirmed cases rose $480/200 = 2.4$ times, but testing rose 4 times. Positivity fell from 10% to 6%. These figures cannot show how much infections changed. You need to know who was tested and under what rules, and compare like with like. Falling positivity does not prove infections fell either.
>
> **Deadliness:**
>
| Calculation | Result | Meaning |
| --- | --- | --- |
| $15/1500$ | 1.0% | Running CFR, pulled down by unfinished cases |
| $15/1000$ | 1.5% | CFR among cases with outcomes |
| $15/5000$ | 0.3% | Estimated IFR for the older group |
>
> "Kills 1%" does not say *out of whom*. The 0.3% estimate also depends on the accuracy of the survey and the completeness of the death count.

> [!question] Problem 3: Is the plan enough?  
> An illness has $R_0 = 4$. A vaccine is 80% effective against infection, and 60% of the town is vaccinated. Assume no immunity from past infection and even mixing.
>
> 1. What vaccine coverage would reach the herd immunity threshold?
> 2. What is $R$ now?
> 3. Masks let through 0.7 of transmission and faster isolation lets through 0.6. Assume they act independently. What is the new $R$?
> 4. If there are 100 cases in this generation, what do you expect next?

> [!check]- Answer & Why
>
> 1. Threshold $= 1 - 1/4 = 75\%$. Coverage $= 0.75/0.80 \approx 94\%$.
> 2. Immune share $= 0.60 \times 0.80 = 0.48$. So $R = 4 \times 0.52 = 2.08$.
> 3. $2.08 \times 0.7 \times 0.6 \approx 0.87$.
> 4. About 87 cases, then about 76. The outbreak shrinks, but slowly, so a long tail is expected. Vaccine short of the threshold still did much of the work.

> [!question] Problem 4: Which outbreak is faster?  
> Outbreak A has $R = 2$ and a 4-day generation interval. Outbreak B has $R = 3$ and a 12-day interval. Each starts with a generation of 10 cases.
>
> 1. How large is the generation reached on day 12 in each?
> 2. Later, five travellers carry B to another town and none infects anyone. Can the town conclude B will not spread there?

> [!check]- Answer & Why
>
> 1. A completes three rounds: $10 \times 2^3 = 80$. B completes one: $10 \times 3 = 30$. A is faster despite its lower $R$. Compare on equal **dates**, not equal rounds. These are idealized averages.
> 2. No. If spread is uneven, many cases infect nobody while a few infect many. Five fizzles are too few to rule out a later burst.

### Novel Transfer Challenge

> [!question] The mining camp  
> A camp houses 600 workers. 100 had this stomach illness last season and are assumed immune. The incubation period is 2–6 days.
>
> Over days 1–15 by onset date, there were 4–7 cases a day, 82 in total. Days 16, 17 and 18 show 4, 3 and 1 cases. By today, those days are usually about 80%, 50% and 20% reported.
>
| Water supply | Susceptible workers | Cases so far |
| --- | --- | --- |
| Tank A | 300 | 75 |
| Tank B | 200 | 15 |
>
> The manager says:
>
> 1. "Cases are dropping, so it's ending."
> 2. "Only 15% got sick."
> 3. "There are no waves, so it isn't passing between people."
> 4. "Nobody has died, so it's harmless."
>
> Assess each claim and say what you would do next.

> [!check]- Answer & Why  
> **1. Not supported.** Correct the recent days: $4/0.8 = 5$, $3/0.5 = 6$, and $1/0.2 = 5$. These match the earlier level. The day 18 estimate is especially rough.
>
> **2. Wrong denominator.** $90/600 = 15\%$ includes immune workers. The attack rate so far is $90/500 = 18\%$. By supply, it is $75/300 = 25\%$ for Tank A and $15/200 = 7.5\%$ for Tank B.
>
> **3. Not established.** Cases spread over 18 days are too drawn out for one exposure moment with a 2–6 day incubation period. A continuing source could explain this. So could person-to-person waves that have blurred, or both together.
>
> **4. Too strong.** Recent cases may not have had their outcomes yet, and 90 cases are too few to rule out a small risk of death.
>
> **Next steps:**
>
> - Stop use of Tank A while testing it, and supply safe water. The higher attack rate makes it a strong suspect, not a proven cause.
> - Check whether Tank A users differ in other ways, such as shift, canteen or housing.
> - Keep hygiene measures and separate sick workers, since person-to-person spread is not ruled out.
> - Keep counting by onset date and watch whether cases fall by more than reporting delay and incubation would explain.
