## Chapter 5 Synthesis: SLOs, Error Budgets and Burn-Rate Alerts

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    J["User journey"] --> SLI["SLI: good events / valid events"]
    SLI --> SLO["SLO: indicator + target + window"]
    COST["User need, history, cost of each nine"] --> SLO
    DEP["Dependency chain and shared parts"] -->|"caps what is achievable"| SLO
    SLO --> EB["Error budget: 1 - target"]
    EB --> SPENT["Share of budget spent"]
    EB --> BR["Burn rate: bad ratio / allowed bad ratio"]
    SPENT --> POL["Policy: triggers, owners, exceptions"]
    BR --> MW["Long and short windows both over threshold"]
    MW -->|"fast spend"| PAGE["Page: act now"]
    MW -->|"slow spend"| TICKET["Ticket: act later"]
    GUARD["Low traffic and missing data checks"] --> PAGE
    CAUSE["Cause signals"] -->|"usual case"| DASH["Dashboard or delete"]
    CAUSE -->|"hard limit, late symptom, time to act"| PAGE
    PAGE --> REPLAY["Replay against labelled incidents"]
    TICKET --> REPLAY
    POL --> FIX["Reliability work and release changes"]
    FIX -->|"slows future spend"| SPENT
    REPLAY -->|"revise rules"| MW
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first for | Use the second for | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **SLI** vs **SLO** | Measuring what users got | Stating how good it must be, over what window | A number with no target or window cannot drive a decision |
| **Error ratio** vs **burn rate** | The fraction of valid events that were bad | How many times faster than allowed you are spending | Treating 14.4 as 14.4% errors. At 99.9%, it means 1.44% |
| **Burn rate** vs **budget spent** | Alerting on speed | Policy decisions on the total | A slow leak stays quiet while the budget drains |
| **Long window** vs **short window** | Showing that significant spend happened | Showing that it is still happening | Long alone clears late. Short alone pages on blips |
| **Page** vs **ticket** | Harm or budget loss that needs action now | Work that can wait | Fatigue from needless pages, or urgent harm left waiting |
| **Symptom alert** vs **cause alert** | Broad coverage of user harm | A hard limit with a late symptom and time to act | Noise when users are fine, silence when they are not |
| **Series** vs **redundancy** | Required links: multiply success ratios | Independent copies: multiply failure ratios | An overstated or understated ceiling |
| **Small counts** vs **missing data** | Guarding a ratio built on too few events | Detecting that events stopped arriving | An event floor does not detect silence. It can suppress the alert |
| **One call's percentile** vs **page percentile** | Judging one dependency | Judging what the user waits for | A fast-looking service map with a slow page |

### Interleaved Practice Set

Unless a problem says otherwise, the SLO window is 30 days and the rules are:

- **Fast page:** burn above 14.4 over both 1 h and 5 min
- **Slower page:** burn above 6 over both 6 h and 30 min
- **Ticket:** burn above 1 over both 3 days and 6 h

> [!question] Problem 1: The calm graph  
> A photo upload service has a 99.9% SLO. Its SLI is "non-error responses ÷ all requests". Each hour it receives 10,000 real uploads, of which 200 fail, plus 30,000 synthetic probes, all of which succeed. These rates are steady, starting from a clean history.
>
> 1. What burn rate do the alerts see, and what is the real one?
> 2. Which rule fires, and when, compared with a correct SLI?
> 3. Uploads return "accepted" before the image is processed. What else is wrong with this SLI?

> [!check]- Answer & Why
>
> 1. **Measured:** $200/40{,}000 = 0.5\%$, a burn of **5**. **Real:** $200/10{,}000 = 2\%$, a burn of **20**.
> 2. At burn 5, neither page ever fires. Only the ticket does, after $1 \times 4320/5 = 864$ min (**14.4 hours**). With probes removed, the fast page fires after $14.4 \times 60/20 =$ **43.2 min**.
> 3. "Accepted" is not what the user wanted. A better **good** event is "image viewable within a stated time". **Valid** should include every real upload whose deadline has passed, so stuck work counts as bad.
>
> **Why:** the alert arithmetic can be correct while the answer is wrong, because the denominator decides what the burn rate means.

> [!question] Problem 2: The jumpy export job  
> A report export service has a 99.9% SLO and about 40 jobs finish per hour. The SLI is "successful jobs ÷ finished jobs". One failed job pages someone at 3 a.m. A colleague proposes requiring at least 500 events in the 1 h window before paging.
>
> 1. Why does one failure page?
> 2. What does the proposed floor do?
> 3. The worker then stops completely. What does the alert see? Redesign it.

> [!check]- Answer & Why
>
> 1. One failure in 40 is 2.5%, a burn of **25**, which is above 14.4. The 5 min window holds that same failure among very few jobs, so it is over the threshold too. The short window shows the failure is **recent**, not that it is repeated.
> 2. Traffic is about 40, so a floor of 500 is never met. The fast page is **disabled**.
> 3. No jobs finish, so there is no ratio and **no alert**. A sound redesign:
>    - Count submitted jobs whose deadline has passed. Good means finished successfully in time.
>    - Require a small minimum number of **bad** events (for example, 3) as well as the burn thresholds. This delays detection slightly.
>    - Alert separately on the age of the oldest pending job.
>    - Detect missing submissions with an expected-traffic check or a test job, kept out of the user ratio.

> [!question] Problem 3: After the spike  
> An API has a 99.9% SLO. The ledger shows 48% of the budget spent, all of it more than three days ago. Errors then run at a constant 2% for exactly 60 minutes and stop. Traffic is steady.
>
> 1. Which rules fire, and when?
> 2. When does the firing alert clear?
> 3. Does anything change under a policy with 50%, 90% and 100% levels? Assume a fixed window that has not reset.

> [!check]- Answer & Why  
> The burn rate is $2\%/0.1\% = 20$.
>
> 1. Only the **fast page**, at 43.2 min. The slower page would need $6 \times 360/20 = 108$ min, and the ticket $1 \times 4320/20 = 216$ min. The errors stop first.
> 2. $S \times (1 - \theta/B) = 5 \times (1 - 14.4/20) =$ **1.4 min** after errors stop, where $\theta$ is the burn threshold.
> 3. **Yes.** The hour spends $20 \times 1/720 \approx 2.8\%$, taking the total to about **50.8%**. The 50% level is crossed, so its named owner carries out the agreed action.
>
> **Why:** a cleared alert means the fast spending has stopped. The budget it used is still spent.

> [!question] Problem 4: The checkout promise  
> Checkout requires, in series, an API (99.95%), an inventory database (99.95%) and a payment provider (99.9%). Failures are independent. The team wants a 99.9% SLO.
>
> 1. What is the ceiling, and what burn rate would running at it produce?
> 2. Does a second, independent 99.9% payment provider fix it? Assume perfect switching.
> 3. The page also waits for 5 independent parallel calls, each fast 99% of the time. What share of pages is fast?

> [!check]- Answer & Why
>
> 1. $0.9995 \times 0.9995 \times 0.999 \approx$ **99.80%**. The bad ratio is about 0.20%, so the burn is about **2**. The budget would be gone in about 15 days.
> 2. Payment becomes $1 - 0.001^2 = 99.9999\%$. The chain becomes $0.9995^2 \times 0.999999 \approx$ **99.8999%**, still just short of 99.9%. The API and database now use essentially the whole budget, with no room for switching faults or bad releases.
> 3. $0.99^5 \approx$ **95.1%**. A "99% of pages are fast" objective would be missed even though every call meets 99%.
>
> **Why:** the weakest link is only a ceiling. You must change the design or the promise, because alert tuning cannot close the gap.

### Novel Transfer Challenge

> [!question] The parcel lockers  
> You run 200 parcel locker sites. A customer receives a code by SMS, enters it at the locker, and the locker checks it with your central service before opening a door. The network gets about 2,000 collection attempts per hour, spread evenly. The proposal is:
>
> - **SLI:** successful code checks ÷ code checks received by the server
> - **SLO:** 99% over 30 days, with the three fleet-wide rules above
>
> Also known:
>
> - SMS delivery succeeds 99% of the time.
> - The locker-and-server path succeeds 99.5% of the time (SMS failures not included).
> - On mains failure, a locker runs on battery for 6 hours. A technician can restore it within 2 hours.
>
> Answer these:
>
> 1. One site's door controller fails, so every attempt there is recorded as a failure. Who finds out?
> 2. The same site instead loses its network. What changes?
> 3. Is 99% achievable for the whole journey, from code sent to door open? What could you change?
> 4. Should a mains failure page anyone, given that doors still open?

> [!check]- Answer & Why
>
> 1. **No fleet-wide rule.** The site is 10 of 2,000 attempts, a 0.5% bad ratio and a burn of **0.5**. Everyone at that site is locked out, yet even the ticket stays silent. Over 30 days this would spend half the budget.
>    - Add per-site detection. At 10 attempts an hour, one failure is a 10% bad ratio (burn 10), so require a minimum number of failures, such as several in a row, before acting.
> 2. Attempts never reach the server, so they vanish from both numerator and denominator. The SLI shows **no harm from that site**.
>    - Record attempts at the locker and upload them later for the ledger.
>    - For live detection, use a per-site heartbeat. Treat silence as its own state.
> 3. **Not as designed.** The ceiling is $0.99 \times 0.995 \approx 98.5\%$, a burn of about 1.5 against a 99% target.
>    - A second delivery channel helps if it is independent. With app notification at 98%, delivery becomes $1 - 0.01 \times 0.02 = 99.98\%$, and the journey about **99.48%**.
>    - Check what the channels share, such as the service that generates the codes.
>    - The SLI must also measure delivery, since code checks alone cannot see a lost SMS.
> 4. **Yes.** This is a justified cause page: there is a hard limit (6 hours), the user symptom arrives late (when the battery dies), and there is time to act (2 hours). Page early enough to leave a margin. No action is needed from a person if power returns quickly, so a short agreed delay is reasonable.
>
> **The chain of reasoning:** define the journey, check what the measurement can see, check what the dependencies allow, then choose alerts. A fleet average can meet its target while one site's users get no service at all.
