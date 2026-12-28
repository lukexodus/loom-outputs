## Chapter 8 Synthesis: The Full Diagnosis

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Pin the outcome: what failed, for whom, by when"] --> B["Read the case shape: choose where to start"]
    B --> V["Blocker: who can say no?"]
    B --> S["Survival: whose support keeps a leader in office?"]
    B --> P["Delegation: would the agents do it?"]
    B --> I["Delivery: could the agents do it?"]
    S -. "can motivate" .-> V
    I -. "shortfall can invite gaming" .-> P
    V --> R["Triage each lens: binds, shapes, slack or parked"]
    S --> R
    P --> R
    I --> R
    R --> C{"Change one thing: does the result change?"}
    C -->|"No"| D["Demote it: clue, trigger or background"]
    C -->|"Yes"| E["Candidate binding constraint"]
    E --> F["Pit the best rival from another lens"]
    F -->|"Rival explains more"| R
    F -->|"Candidate survives"| G["Verdict, plus evidence that would break it"]
    G --> H["Remedy the named gap"]
    H -->|"Design changed, so test again"| R
```

### Side-by-Side Discrimination Table

| Confusable pair | Question that separates them | Failure if you mix them up |
| --- | --- | --- |
| **Trigger** vs **underlying cause** | Why now? / Why did this move make sense? | You blame the latest quarrel |
| **Clue** vs **binding constraint** | If this alone changed, would the result change? | The most visible fact wins |
| **Delegation** vs **delivery** | *Would* they do it? / *Could* they do it? | You punish people who lack means, or fund people who won't act |
| **Formal** vs **effective power** | Who is named in the rules? / Whose refusal actually stops things? | You trust the text on paper |
| **Passing** vs **delivering** | Can it be adopted? / Can each later step happen? | A new law is counted as success |
| **Blocker** vs **survival** | Who can stop this? / Whom must the leader keep happy? | You count vetoes but miss why they are used |
| **Responsibility** vs **cause** | Who should answer for it? / What would make it recur? | A resignation is treated as a repair |
| **"Unknown"** vs **"everything matters"** | Can you name the evidence that would decide? | A list replaces a diagnosis |

### Interleaved Practice Set

> [!question] 1. The Four-Hour Miracle  
> A hospital must treat 95% of emergency patients within four hours of entering the building. In three months it rises from 60% to 95%, with no new staff or beds. Ambulances now wait outside with patients still on board. After complaints, the director resigns.
>
> Rank the causes. What does the resignation fix?

> [!check]- Answer & Why  
> **Check how the number was produced.** The clock starts at the door, so holding patients outside improves the figure without improving care.
>
> **Likely verdict: a linked pair.** Limited capacity means staff struggle to meet the target (delivery). A high-stakes, narrow measure rewards hiding that shortfall (delegation). The provisional part is capacity, since "no new staff or beds" does not prove the existing ones were fully used.
>
> **Replacement test:** a new director facing the same beds and the same clock would face the same pressure. The resignation may settle some responsibility but shows no repair.
>
> **Remedy:** start the clock at ambulance arrival *and* address the bottleneck. The first change alone reveals the problem without solving it.
>
> **Breaker:** evidence of idle beds and staff throughout the delays would weaken the capacity explanation.

> [!question] 2. The Dog Park Exit  
> An 80-seat city council needs 41 votes to pass anything. The government is A (22 seats), B (14) and C (10). The others are D (30) and E (4). The government can be removed only if 41 members agree on a named replacement.
>
> C quits over a dog park rule. Its polling has risen from 10% to 17%, and an election is eight months away. C has ruled out working with E.
>
> Explain the exit and forecast what happens next.

> [!check]- Answer & Why  
> **Trigger:** the dog park rule. **Likely underlying cause:** C's better polls make distance from the government more attractive before the election. Confirm this by checking whether C accepted similar disputes when its polls were weak.
>
> **Check the removal rule first.** D + C = 40, one short. D + C + E = 44, but C refuses E.
>
> **Forecast:** A + B continue as a minority government with 36 seats, assuming C keeps its refusal and nobody in A or B defects.
>
> **Surviving is not governing.** Each bill needs five more votes. C or D can supply them, but E cannot, since 36 + 4 = 40.
>
> Minority governments are a real outcome, under rules that differ from this fictional council. In the Netherlands, D66, VVD and CDA planned a minority cabinet holding 66 of 150 lower-house seats, and it was sworn in on 23 February 2026. [global.chinadaily.com.cn](https://global.chinadaily.com.cn/a/202602/23/WS699c2e2da310d6866eb39d59.html)[government](https://www.government.nl/government)

> [!question] 3. Meters Nobody Installs  
> Experts back water meters on farms. The legislature passes the law easily. Registration is run by irrigation boards elected by local landholders, mostly heavy water users. The boards have staff, yet after a year only 10% of meters are in. The ministry proposes an awareness campaign.
>
> Is the campaign well aimed?

> [!check]- Answer & Why  
> **Probably not.** The likely problem is that boards answer to people who lose from metering. Telling them again about its benefits does not change that.
>
> **Ranking:** delegation binds (boards *won't*), and survival explains why (board members need landholders' support). The national blocker lens is slack for *passing* the law, but boards hold effective power over *delivering* it.
>
> **Park delivery, with a reason:** boards have staff. Reopen it if meters or installers prove unavailable.
>
> **Possible redesign:** guarantee registered farms a baseline water share. Ask whether that compensation is valuable, believed and affordable.
>
> **Re-run the checks:** if past use sets the baseline, farmers may inflate their claims. The fix can open a new delegation gap.

> [!question] 4. Perfect Fridge Logs  
> Vaccines from rural clinics keep failing potency tests. Every fridge log, filled in by clinic staff, shows a perfect temperature. The fridges run on diesel. One official says fuel never arrives. Another says staff sell it.
>
> What is your verdict?

> [!check]- Answer & Why  
> **Not yet knowable.** Missing fuel points to delivery. Sold fuel points to delegation. Doses could also be damaged before they reach the clinic.
>
> **The logs are weak evidence** because the people being checked produce them.
>
> **Deciding tests:** temperature recorders that staff cannot edit, fuel receipts checked at both ends, and potency tests on arrival.
>
> - Failed on arrival: look upstream.
> - Fuel missing before arrival: inspect the supply chain.
> - Fuel arrives, then disappears with fridges off: investigate diversion, including why it happens (unpaid wages, for example).

### Novel Transfer Challenge

> [!question] The Roof That Never Gets Fixed  
> A 40-flat building has had a leaking roof for three years.
>
> - A replacement charge needs **30 yes votes** out of all 40 owners. Not voting counts as no.
> - 16 flats belong to absentee investors who rarely vote.
> - The board president is elected at a meeting that about 12 owners attend, mostly from lower floors without leaks.
> - The building manager is paid per repair ticket closed. He patches leaks and closes tickets.
> - Two contractors have offered to start within a month of approval.
>
> Residents say, "Replace the president." Give your full diagnosis: outcome, four lenses, ranking, rival, breaker and remedy.

> [!check]- Answer & Why  
> **Outcome:** no roof replacement approved after three years.
>
| Lens | Rating | Reason |
| --- | --- | --- |
| Blocker | **Binds** | Without investors there are at most 24 yes votes, so at least 6 investors must say yes |
| Survival | Shapes | The president may need only about 7 of 12 attendees, who have little reason to pay |
| Delegation | Shapes | Ticket pay rewards patching and makes the problem look handled |
| Delivery | Parked | Contractors are available; reopen after approval |
>
> **Change one thing:** a new president, with everything else fixed, still needs 30 votes. Replacement alone is not enough, although a president who successfully gathered investor votes could matter.
>
> **Best rival:** "Residents oppose the cost, so investor turnout is beside the point." This could be true. Even with all 16 investors voting yes, 14 residents would also have to agree.
>
> **Verdict:** the voting threshold combined with investor non-participation binds. Resident support is still untested.
>
> **Breaker:** if at least 30 owners were already willing but the vote failed for another reason, or if residents alone had enough opposition to block it under any realistic investor turnout (more than 10 flats firmly against), revise the ranking.
>
> **Remedy:** allow proxy or online voting if the rules permit, and offer payment by instalments. Ask investors directly, since reaching them does not guarantee a yes.
>
> **Re-run:** instalments raise a delivery question (can the building collect them and pay the contractor on time?). Pay the manager for leaks that stay fixed, verified by someone independent.

**Chapter rule:** *Outcome, shape, four lenses, rank, rival, breaker.* The first lens you test is only your starting point.
