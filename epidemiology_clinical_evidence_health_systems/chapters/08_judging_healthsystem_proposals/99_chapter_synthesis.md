## Chapter 8 Synthesis: Judging Health-System Proposals

A proposal **changes a rule**, people **respond to the new rule**, and that response affects **health, spending and who gets care**. Judge the whole chain, not only the stated goal.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Proposal: what rule changes, compared with what?"] --> B["Who pays, buys, provides, waits?"]
    B --> C["Coverage and enrolment rules"]
    B --> D["Payment method"]
    B --> E["Price to patient and capacity"]

    C -->|"voluntary, same price"| F["Healthier people may leave the pool"]
    F --> G["Premiums may rise"]

    D -->|"fee-for-service"| H["Pull to do more"]
    D -->|"fixed payment"| I["Pull to save, skimp or select patients"]
    D -->|"bonus on a score"| J["Pull to move the number"]

    E -->|"demand exceeds capacity"| K["Queues or rules ration care"]

    G --> L["Who actually gets care"]
    H --> M["Volume and total spending"]
    I --> L
    I --> M
    J --> N["Score may rise with or without health gain"]
    K --> L

    L --> O["Health gain minus harms"]
    N -->|"check outcomes and who was counted"| O
    M --> P["Extra cost"]
    O --> Q["Extra cost divided by extra health"]
    P --> Q
    P --> R["Total budget impact and what is displaced"]
    Q --> S["Verdict: rating, number, assumptions, what would change it"]
    R --> S
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you are asking... | Use B when you are asking... | Failure mode |
| --- | --- | --- | --- |
| **A: Funding** vs **B: Provision** | Where does the money come from? | Who delivers the care? | Thinking tax funding requires government hospitals |
| **A: Capitation** vs **B: Global budget** | Is payment set per registered person? | Is there one fixed total for an organisation? | Treating every "fixed payment" as the same rule |
| **A: Capitation** vs **B: Bundled payment** | Is payment per person per period? | Is payment per episode, such as one operation and its recovery? | Missing that bundles can reward *more episodes* |
| **A: Adverse selection** vs **B: Risk selection** | Do *people* decide whether to join based on expected need? | Does an *insurer or provider* pick favorable people? | Applying a fix for one and assuming it solves the other |
| **A: Lower price** vs **B: Lower spending** | What is paid per service? | What is price × number of services? | Forgetting that volume can rise |
| **A: Cost-saving** vs **B: Cost-effective** | Is total net spending lower? | Is the extra health worth the extra cost against a stated bar? | Saying "cost-effective, so it saves money" |
| **A: Cost per QALY** vs **B: Budget impact** | What is the price of each extra unit of health? | What is the whole bill, and when is it due? | Approving a good-value plan that cannot be afforded |
| **A: Better score** vs **B: Better health** | Did the measured number improve? | Did patients do better on outcomes that matter? | Ignoring exclusions, recording changes and patient mix |
| **A: Survival after diagnosis** vs **B: Death rate** | How long do diagnosed people live after diagnosis? | How many in the whole group die over a set period? | Reading earlier diagnosis as lives saved |

### Interleaved Practice Set

All numbers below are invented for practice.

> [!question] 1. The improving clinic  
> A clinic moves from fee-for-service to capitation and gets a bonus for the share of diabetes patients whose blood sugar is controlled. Before, 200 of 400 patients were controlled. A year later, 175 of 250 are controlled. The clinic announces "much healthier patients." What do you conclude?

> [!check]- Answer & Why
>
> - The score rose from **50% to 70%**, but the number of controlled patients **fell from 200 to 175**.
> - The group being counted shrank by 150. Ask where those people went: moved, died, left the clinic, were removed, or were reclassified.
> - Capitation can pull towards avoiding costly patients, and the bonus adds a reason to drop people with poor control.
> - These numbers do **not prove** gaming or worse health. They show that the higher percentage cannot carry the claim.
> - **What would settle more:** follow the original 400 people, including those who left.

> [!question] 2. Free and cheaper  
> A specialist visit costs $100: the patient pays $10 and the government $90. The government makes visits free to patients and cuts the fee to $90, still paid per visit. Monthly capacity is 1,300 visits. Demand was 1,000 and is expected to become 1,400. What happens to spending and waiting?

> [!check]- Answer & Why
>
| Per month | Before | After |
| --- | --- | --- |
| Visits delivered | 1,000 | 1,300 |
| Government spending | $90,000 | $117,000 |
| Patient spending | $10,000 | $0 |
| Total spending on fees | $100,000 | $117,000 |
>
> - The price per visit fell 10%, yet total spending **rose 17%**. Government spending rose **30%**.
> - Demand exceeds capacity by 100 a month. If that continues and nobody drops off, the queue reaches **1,200 after a year**.
> - More people are seen, which may be a real benefit. Whether health improves depends on who gets the extra visits, who waits and whether the visits help.
> - This assumes the clinics will supply all 1,300 visits at the lower fee.

> [!question] 3. "It saves money and lives"  
> A screening plan is compared with usual care in 10,000 adults over 10 years. Screening costs $500,000, extra follow-up and treatment cost $300,000, and avoided late treatment saves $200,000. It gains 30 QALYs after harms. The bar is $25,000 per QALY. The country wants to offer it to 2,000,000 adults with $50 million over the same 10 years. Judge both claims.

> [!check]- Answer & Why
>
> - Extra cost: $500,000 + $300,000 − $200,000 = **$600,000**. It does **not** save money.
> - Cost per extra QALY: $600,000 ÷ 30 = **$20,000**. It is cost-effective against this bar.
> - National cost: $600,000 × 200 = **$120 million**. The $50 million covers only about **833,000 adults**, if costs scale evenly.
> - "Saves lives" is **not yet shown**. QALYs can rise through better quality of life. Ask for deaths in randomized groups.
> - **Possible verdict:** good value on these assumptions, but unaffordable at full scale. Consider a phased or higher-risk group, then recalculate, because cost and benefit may change.

> [!question] 4. Two kinds of selection  
> A voluntary plan charges everyone the average expected cost. It has 100 healthier people expected to cost $200 each and 100 sicker people expected to cost $1,000 each. Half the healthier people leave. The insurer then advertises only at gyms and puts its sign-up office up a flight of stairs. Explain what is happening.

> [!check]- Answer & Why
>
> - Starting premium: ($20,000 + $100,000) ÷ 200 = **$600**.
> - After 50 healthier people leave: ($10,000 + $100,000) ÷ 150 = **about $733**.
> - People leaving because the price is poor value *to them* is **adverse selection**. It can repeat as the premium rises.
> - Gym advertising and hard-to-reach sign-up favor healthier applicants. That is **risk selection** by the insurer.
> - Required enrolment or subsidies can keep people in the pool. Accessible open enrolment and risk adjustment target insurer selection. One fix does not automatically do the other's job.

### Novel Transfer Challenge

> [!question] The island eye-check offer  
> A company offers eye-photo screening to 10,000 rural residents. Enrolment is voluntary. The company receives a fixed $8 per enrolled person per year, plus a bonus for the **share of positive results that are referred**.
>
> - In this group, 2% have the eye disease. The test detects 90% of cases and correctly clears 90% of people without it.
> - The region has 600 specialist appointments a year.
> - Without screening, 5 per 1,000 lose vision over five years. The company says screening "cuts vision loss by 30%."
> - Over five years, assume all 10,000 enrol: fees are $400,000 and other extra costs, after savings, are $200,000.
>
> Should the ministry accept? Use **Rule, Size, Trace, Split, Flip**.

> [!check]- Answer & Why  
> **Rule.** A private company provides screening for a fixed fee per person, with a bonus on a process score. Compare it with current care and, ideally, with other ways of reaching these residents.
>
> **Size: first screening round**
>
|  | Disease | No disease | Total |
| --- | --- | --- | --- |
| Test positive | 180 | 980 | 1,160 |
| Test negative | 20 | 8,820 | 8,840 |
| Total | 200 | 9,800 | 10,000 |
>
> - A positive result means disease only **180 ÷ 1,160 ≈ 16%** of the time.
> - There are at least **560 more referrals than appointments** in the year, even if all 600 slots are free for this program.
>
> **Size: claimed benefit and cost**
>
> - A 30% cut takes vision loss from 5 to 3.5 per 1,000, so **15 fewer cases** per 10,000 over five years.
> - $600,000 ÷ 15 = **$40,000 per case of vision loss avoided**. You cannot compare this directly with a per-QALY bar.
>
> **Trace.** The cheapest ways to raise the bonus score may include flagging fewer people, labelling hard cases "unreadable", or counting a referral that nobody attends. The fixed fee may also reward enrolling easy-to-reach people and offering little follow-up.
>
> **Split.** The company is paid, and some residents may keep their sight. Others face false alarms, travel costs or long waits. Existing eye patients may be displaced, and remote residents may be missed.
>
> **Flip. Rating: not ready to fund as written.** The 30% effect is unproven for this population, and referral capacity is too small. Support could change with:
>
> - comparative evidence of less vision loss in similar communities;
> - funded specialist capacity or a reliable second-stage check;
> - payment tied to completed follow-up, with everyone invited, unreadable photos and missed appointments reported;
> - a full budget and cost per QALY that meet the ministry's limits.
>
> This verdict rejects **this contract on current evidence**, not rural eye screening in general.

**Carry forward:** compared with what, for whom, over how long, and what would change your mind?
