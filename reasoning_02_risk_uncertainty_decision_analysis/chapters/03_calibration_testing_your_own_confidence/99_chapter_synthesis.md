## Chapter 3 Synthesis: Calibration: Testing Your Own Confidence

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Resolvable question: claim, deadline, judge"]
    RC["Reference class"] --> BR["Base rate: outside view"]
    Q --> RC
    Q --> DC["Decompose into chains and routes"]
    BR --> F["Probability written before the result"]
    DC --> F
    AV["Average of separate forecasts"] --> F
    F --> D["Decision"]
    RK["Stakes, ruin and repeated exposure"] --> D
    F --> O["Outcome resolves"]
    O --> CT["Calibration table: gap and count"]
    O --> BS["Brier score: mean penalty"]
    BR --> SK["Skill: improvement on base-rate score"]
    BS --> SK
    CT --> FB["Adjust how you forecast next time"]
    SK --> FB
    FB --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure mode |
| --- | --- | --- | --- |
| **Calibration table** vs **Brier score** | "Do my 70% claims come true about 70% of the time?" | "How large was my average penalty?" | Expecting one number to answer both questions |
| **Calibration** vs **skill** | "Do my numbers match frequencies?" | "Did I beat always saying the base rate?" | Praising a forecaster who repeats the base rate |
| **Gap sign** vs **strength of evidence** | "Which direction might I be off?" | "Could luck easily produce this, given the count?" | Treating a big gap in a tiny bin as proof |
| **Base rate** vs **decomposition** | "What happened in similar cases?" | "What must happen in this case?" | Trusting a detailed breakdown without an outside check |
| **Chain** vs **routes** | "Are all these steps required?" (multiply) | "Are these separate ways to succeed?" (add) | Adding required steps, or adding routes that overlap |
| **Chaining** vs **averaging** | "Are these parts of one path?" | "Are these separate answers to the same question?" | Multiplying two people's opinions together |
| **Expected penalty** vs **one result** | "Which report is best before I know the outcome?" | "What did this report score this time?" | Copying a lucky exaggeration |
| **Good forecast** vs **safe decision** | "Is the probability trustworthy?" | "Can I survive the bad outcome?" | Going all in because the record looks good |

### Interleaved Practice Set

> [!question] 1. The two dispatchers  
> Past records, checked beforehand, show that 20% of shipments arrive late. On the next 10 shipments, 2 are late.
>
> - **Ana** says "20% chance late" every time.
> - **Ben** says 70% for three shipments (2 of them turn out late) and 10% for the other seven (none are late).
>
> Ana's numbers match the overall late rate exactly. Is she the better forecaster? Compute both Brier scores and Ben's skill.

> [!check]- Answer & Why  
> **Ana:** two penalties of $0.64$ and eight of $0.04$ give $1.60/10 = 0.16$.
>
> **Ben:** two penalties of $0.09$, one of $0.49$ and seven of $0.01$ give $0.74/10 = 0.074$.
>
> **Ben's skill:** $1 - 0.074/0.16 \approx 0.54$.
>
> Ben did better on these shipments. Ana was calibrated here, but she could not tell risky shipments from safe ones, so her skill is zero. Ten shipments is still a short record, so treat Ben's lead as a clue.

> [!question] 2. "We're 90% sure"  
> A team is 90% sure its street fair will open on time. You learn:
>
> - It needs a permit (80%), then vendors given the permit (90%), then a stage given both (75%).
> - Of 25 similar past fairs, 10 opened on time.
> - On 20 earlier "90%" claims about event deadlines, the team was right 12 times.
>
> What would you tell them?

> [!check]- Answer & Why
>
> - **Chain:** $0.8 \times 0.9 \times 0.75 = 0.54$.
> - **Base rate:** $10/25 = 40\%$.
> - **Record:** the hit rate is 60%, so the gap is $60 - 90 = -30$ points. A calibrated forecaster would expect about 2 misses in 20. Getting 8 or more by luck has roughly a 0.04% chance, if the claims are independent.
>
> The 90% is not credible. Start at 40% and move toward 54% only as far as there is real evidence that this fair differs from the past ones. Also check whether the breakdown left out a required step, such as weather or funding.

> [!question] 3. Split opinions  
> Two analysts, working separately, give 90% and 50% for the same event. Your colleague says, "Averaging is pointless. One of them is better, and the average just waters that one down." Test this for both possible outcomes.

> [!check]- Answer & Why  
> The average is 70%.
>
| Outcome | Penalty at 0.9 | Penalty at 0.5 | Mean of the two | Penalty of average |
| --- | --- | --- | --- | --- |
| Happens | 0.01 | 0.25 | 0.13 | **0.09** |
| Does not happen | 0.81 | 0.25 | 0.53 | **0.49** |
>
> Your colleague is partly right: the average scores worse than whichever analyst turns out closer. But you don't know in advance who that will be, and the average beats their mean penalty either way. If you have a long, comparable record showing one is much better, giving that analyst more weight can be reasonable. Averaging cannot fix a mistake they share.

> [!question] 4. The bold reporter  
> You believe an event has a 60% chance. Your manager praises people who "sound certain," and you are also scored with the Brier score. Should you report 100%?

> [!check]- Answer & Why  
> Expected penalty if you report 60%: $0.6(0.16) + 0.4(0.36) = 0.24$.
>
> Expected penalty if you report 100%: $0.6(0) + 0.4(1) = 0.40$.
>
> For the score, report 60%. Saying 100% will look better 60% of the time, but its misses are costly. The manager's praise is a separate reward that can pull reports away from belief. It also damages the decision, because others may act as if failure were impossible.

### Novel Transfer Challenge

> [!question] The beekeeper's season  
> A beekeeper can move all 40 hives to a distant orchard for a pollination contract.
>
> - A warm spring has a 60% chance, and then the bloom fits the contract dates with a 90% chance. Otherwise the spring is cold, and the bloom fits with a 50% chance.
> - The hives must also arrive healthy: 90%, whatever the weather.
> - Separately, a pesticide spray could wipe out the moved hives: 5% per season.
> - With no spray, success earns €8,000 and failure loses €2,000.
> - With a spray, she loses €40,000, which would end her business.
>
> She says: "I got 9 of my last 10 '90%' honey forecasts right, and the average payoff is positive. Move everything."
>
> Find the chance of contract success without a spray and the expected value of moving all hives. Then judge her argument, including what happens if she does this for 10 seasons.

> [!check]- Answer & Why  
> **Routes, then chain**
>
> - Bloom fits: $0.6(0.9) + 0.4(0.5) = 0.74$.
> - Bloom fits and hives are healthy: $0.74 \times 0.9 = 0.666$.
>
> **Expected value**
>
> - With no spray: $0.666(8000) - 0.334(2000) = 4660$.
> - Overall: $0.95(4660) - 0.05(40000) = $ **€2,427**.
>
> **Her record**
>
> Nine of 10 raises no flag, but the sample is small. It concerns honey, so it may not carry over to bloom timing or spraying. Ask where the 5% comes from and which reference class supports it.
>
> **Ruin and repetition**
>
> A positive average does not protect her from a loss that ends the business. If the 5% risk is independent each season and she keeps moving all hives, the chance of at least one spray over 10 seasons is $1 - 0.95^{10} \approx 40\%$.
>
> **A better option to examine**
>
> Suppose moving 20 hives halves every gain and loss, and losing those 20 is survivable. The expected value is then about €1,214. She gives up about half the expected gain to avoid ruin from this hazard. The chance of a spray stays at 5%, but its consequence changes. She could also look for ways to lower that chance, such as a written spray-notice agreement with the orchard.
