## Chapter 4 Synthesis: Delegation Gaps and Oversight

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Principal gives a task"] --> A["Agent must act"]

    T["Hidden traits before choice"] -->|adverse selection| W["Poor choice of agent"]
    W --> A

    A --> D["Different aims"]
    D --> H["Hidden action"]
    H -->|moral hazard| G["Gap between order and result"]

    A --> C["Demand exceeds time"]
    C -->|coping routines| G

    M["Multiple principals disagree"] --> Z["Wider discretion zone"]
    D --> Z
    Z -->|agency moves and reversal is blocked| DR["Lasting bureaucratic drift"]
    DR --> G

    S["High stakes on a shapeable score"] --> F["Report looks better than reality"]
    F --> N["Gap is harder to notice"]
    G --> N

    G --> O["Oversight: patrols and fire alarms"]
    R["Advance procedures"] -->|limit action beforehand| A
    O --> Q{"Can someone respond and enforce?"}
    Q -->|yes| X["Correction possible"]
    Q -->|no| K["Gap persists"]
```

**The spine of the chapter:** an order passes to someone else, a gap can open at several points, and each kind of gap needs a different remedy. Seeing a gap is only the first step, because someone still has to be able and willing to act.

A gap does not require bad intentions. A worker who fully shares your aim can still fall short when there isn't enough time.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Quick test | If you mix them up |
| --- | --- | --- | --- | --- |
| **A:** Adverse selection **B:** Moral hazard | The problem is a hidden *kind of agent* before choosing | The problem is hidden *action* after agreeing | What was unseen, and when? | You tighten hiring when conduct needed checking, or the reverse |
| **A:** Hidden slack **B:** Bureaucratic drift | The agent gains from effort or conduct you cannot see | The agency moves policy away from lawmakers' intent | Would full visibility end it? | You add monitoring to a change everyone can already see |
| **A:** Ignorance **B:** Coping or incentives | The worker cannot state or apply the rule | The worker knows it, but time or rewards push elsewhere | Can they do it correctly when time and pressure allow? | You retrain people who already know |
| **A:** Proxy gaming **B:** Effort substitution | The score improves without the real result | Real effort moves to scored work and other duties wither | Is the scored work itself real? | You audit the numbers but still neglect unscored duties |
| **A:** Information problem **B:** Principal disagreement | Overseers would act if they knew | Overseers know but cannot agree on a replacement | If all facts were public, what happens next? | You collect reports that lead nowhere |

**Choosing an oversight tool**

| Tool | Works well when | Main failure mode |
| --- | --- | --- |
| **Police patrol** | Harm is hidden from those affected but an inspector can detect it | Costly, and it may look in the wrong places |
| **Fire alarm** | Affected people can notice harm and safely report it | Silence may reflect fear, delay or invisibility |
| **Advance procedure** | Risks can be foreseen and required steps can shape action | Misses surprises, or becomes box-ticking |

### Interleaved Practice Set

> [!question] 1. Same bad result, different causes  
> In three towns, road repairs are poor. Name the main problem in each.
>
> - **Alder:** The contractor had never been able to lay asphalt properly, but the town couldn't tell when hiring.
> - **Birch:** The contractor is skilled but secretly uses thinner asphalt to save money.
> - **Cedar:** The road agency openly shifts funds from village roads to highways, against the council majority's original intent. The council and mayor cannot agree on a reversal, and each must approve one.

> [!check]- Answer & Why
>
> - **Alder: adverse selection.** The hidden fact was what kind of contractor this was, before the choice. Test skills or check past work before hiring.
> - **Birch: moral hazard.** The hidden fact is what the contractor does after agreeing. Sample the road thickness and attach consequences.
> - **Cedar: bureaucratic drift.** The move is visible, so better information alone will not reverse it. Look at who must agree and whether advance rules on spending could limit the next move.
>
> Careful hiring might solve Alder's problem, but it would not remove the need to check conduct in Birch.

> [!question] 2. The perfect visit log  
> A nurse has 6 hours a day for home visits. Her instructions require 20 visits of 30 minutes each, ignoring travel. Her log shows all 20 completed every day. The ministry checks only the number logged. A manager says, "She needs training on the visit rule." What do you conclude?

> [!check]- Answer & Why  
> The rule requires 20 × 30 minutes = **10 hours**. In 6 hours, at most **12 full visits** fit.
>
> At least 8 of the logged visits each day cannot all have been full visits as described. Visits may be shortened, or entries may be false. The log alone cannot tell you which.
>
> Training does not create the missing 4 hours. The likely chain is excess demand, then coping, then a score that records occurrence and hides quality.
>
> A better remedy is to match the workload to the time (more staff, or priority for high-risk households) and check a sample of visits with patients. The **side effect** is that lower-priority households may get less attention, and checks cost time.

> [!question] 3. Will the new limit stick?  
> Strictness of a pollution limit runs from 0 to 10. Chamber A most prefers 3 and Chamber B most prefers 8. Each prefers options closer to its favorite. Both must agree to replace an agency rule.
>
> 1. The agency publicly sets the limit at 7. Can the chambers replace it?
> 2. What if it sets 9.5?
> 3. An election moves Chamber B's favorite to 6. What happens to the rule at 7?

> [!check]- Answer & Why
>
> 1. **No.** A wants it lower, while B would rather raise it toward 8. They cannot agree on a direction, so 7 stays.
> 2. **Yes.** Both prefer some lower limits to 9.5, for example 8.
> 3. **It can now be replaced.** Both chambers prefer some options between 5 and 7, such as 6.
>
> The discretion zone was **3 to 8** and becomes **3 to 6**. The agency's conduct at 7 did not change, but the positions of its overseers did. Public information did not prevent the earlier drift, because disagreement was the obstacle.

> [!question] 4. The quiet hotline  
> Food safety offices are now ranked by how *few* complaints they receive. Complaints fall by half. Some contamination causes illness only weeks later. Has safety improved? What would you change?

> [!check]- Answer & Why  
> **You cannot tell from this figure.** Food may be safer, but offices also now have a reason to discourage complaints. Diners may also fail to link a delayed illness to a meal.
>
> - Stop rewarding low complaint counts.
> - Add patrols that test food, with more sampling where risk is higher and some random checks elsewhere.
> - Name who must answer each complaint, by when, and what happens if they do not.
>
> **Side effects:** testing costs money, and offices may learn to prepare for predictable inspections. Surprise timing helps with the second problem.

### Novel Transfer Challenge

> [!question] The wells that exist on paper  
> A district water agency receives money from two donors. Donor A pays for each new well. Donor B requires that wells keep working. Each donor can stop only its own funding, and neither can change the other's terms.
>
> - The technician team has **80 workdays** a month.
> - The agency plans **6 new wells** a month at **12 workdays** each.
> - There are **100 existing wells**, each due for a half-day check every month.
> - Reports show the construction target being met.
> - A random check of 20 completed wells finds only 12 working.
> - The complaint line is silent. Complaints go through village heads, who also influence where new wells are built.
>
> Where is the failure, what types of gap are present, and what would you do?

> [!check]- Answer & Why  
> **Draw the chain:** donors → district agency → technicians → wells → villagers, with village heads sitting between villagers and the agency on complaints.
>
> **Compare the order with reality:** construction is reported on target, but only 12 of 20 sampled wells (60%) work. A small sample gives a rough estimate, yet it is enough to justify a closer look.
>
> **Check the time:**
>
> - Construction needs 6 × 12 = **72 days**.
> - Monthly checks need 100 × 0.5 = **50 days**.
> - The total is **122 days**, against 80 available.
>
> If construction comes first, only 8 days remain, enough for **16 of the 100 checks**.
>
> **Type the gaps:**
>
> - **Capacity and coping:** all the work cannot fit.
> - **Effort substitution:** paid construction is protected and maintenance is likely to wither.
> - **Multiple principals:** the donors reward tasks that compete for the same days.
> - **Blocked fire alarm:** villagers may fear that complaining will affect future wells.
>
> The evidence does not establish corruption. It also does not show whether poor construction, weak maintenance or both caused the failures, so inspect the broken wells.
>
> **Match remedies to causes:**
>
| Remedy | Who runs it | Likely side effect |
| --- | --- | --- |
| Agree a feasible joint plan, or add technicians | Donors and agency | Fewer new wells, or higher cost |
| Pay partly for wells still working after a year | Donor A, if it agrees | Agency may avoid hard-to-serve villages |
| Random independent well checks | An inspector reporting to both donors | Takes money and staff |
| Complaint route that bypasses village heads | Independent contact with a response deadline | False or duplicate reports need checking |
>
> At 3 new wells a month, construction takes 36 days and checks take 50, for a total of **86 days**. That is still too many. At **2 new wells**, the total is 74 days, leaving only 6 for travel and repairs. Even this plan may be too tight.
>
> **The trap:** adding a hotline alone would reveal more broken wells without giving anyone the time to fix them.
