## Chapter 3 Synthesis: Spillovers and Shared Resources

[Inference] This entire sheet is my synthesis of your unit anchors and introductory economics. The scenarios and numbers are invented for practice, and the causal links are simplified models that depend on their assumptions.

### Cross-Unit Mental Model Map

**Check these words first**, because the whole map depends on them:

- **Marginal:** the next one unit (one more hour, ton or boat).
- **Spillover:** an effect on someone who isn't making the decision.
- **Rival:** my use leaves less for you.
- **Excludable:** non-payers can be kept out at reasonable cost.

**Start concrete:** a neighbor runs a noisy generator. They count their fuel and their comfort, but may leave out your lost sleep. The map extends that one idea.

```mermaid
flowchart TD
    A["Decider weighs own benefit and own cost"] --> B{"Does part of the effect land on others?"}
    B -->|No| C["Private and social margins match, if nothing else is wrong"]
    B -->|Harm| D["External cost: tends to be over-done"]
    B -->|Benefit| E["External benefit: tends to be under-done"]
    D --> F["Rival and non-excludable resource: overuse"]
    E --> G["Non-rival and non-excludable good: free riding"]
    D --> H{"Clear rights, and gain bigger than deal cost?"}
    E --> H
    F --> H
    G --> H
    H -->|Yes| I["Bargaining can move toward the efficient level"]
    H -->|No| J["Consider shared rules"]
    J -->|Harmful releases| K["Per-unit charge or tradable cap"]
    J -->|Overused resource| L["Access rules, quotas, tradable shares"]
    J -->|Shared benefit| M["Collective funding"]
    K --> N["Needs measurement and enforcement"]
    L --> N
```

**The principle:** look for what the decider leaves out, then ask which tool gets it counted. The goal is the right amount, which is not always zero.

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **External cost vs external benefit** | A bystander is harmed | A bystander gains | Assuming every spillover means "too much" |
| **Private vs social margin** | Predicting what someone will do | Judging whether it should be done | Expecting people to act on costs they don't bear |
| **Common resource vs public good** | Use is rival and hard to exclude | Use is non-rival and hard to exclude | Calling anything government-provided a public good |
| **Per-unit charge vs tradable cap** | You want to fix the price of releasing | You want to fix the total released | A charge set wrong, or a cap too loose or tight |
| **Uniform rule vs common price** | Each site must meet its own limit | Cutting costs differ and location matters little | Uniform rules can cost more; trading can concentrate harm |
| **Bargaining vs charge or cap** | Rights are clear and dealing is cheap | Many parties make dealing costly | Assuming the starting right never matters |
| **Total quota vs tradable individual shares** | Protecting the stock is the main aim | You also want to avoid a race and extra boats | Unenforced limits of either kind |

### Interleaved Practice Set

Answer each one in your own words before opening it. If you can't explain *why*, go back to the unit named at the end of the answer.

> [!question] 1. The well and the streetlight (warm-up)  
> A village has an open well that is running low. It also needs a streetlight costing $200 a month. Each of 20 households values the light at $15 a month.  
> (a) Classify each. (b) What goes wrong with each? (c) Is the light worth providing?

> [!check]- Answer & Why  
> **(a)** The well is a **common resource** (rival, non-excludable). The light is a **public good** (non-rival, non-excludable).
>
> **(b)** The well tends to be overused, since each household's draw leaves less for others. The light tends to be underfunded, since each household can enjoy it without paying.
>
> **(c)** Yes. Total value is 20 × $15 = $300, which exceeds $200. No household would buy it alone, because $15 is less than $200.
>
> **Backtrack to:** *Public Goods and Free Riding* if you mixed up the two types.

> [!question] 2. Drums next to the tutor  
> A drum studio practices beside a tutor's room.
>
| Evening hour | Studio's benefit | Tutor's harm |
| --- | --- | --- |
| 1st | $60 | $25 |
| 2nd | $40 | $35 |
| 3rd | $20 | $45 |
>
> (a) What is the efficient number of hours?  
> (b) Making any deal costs $30 in total. What happens if the studio holds the right to play? What if the tutor holds the right to quiet?  
> (c) If no deal is possible, what charge per hour gives the efficient level?

> [!check]- Answer & Why  
> **(a) Two hours.** The first two have benefit above harm. The third does not ($20 against $45).
>
> **(b) Studio's right:** the starting point is 3 hours. Cutting the third gains $45 − $20 = $25, less than the $30 deal cost, so it stays at **3 hours**.
>
> **Tutor's right:** the starting point is 0 hours. Allowing two hours gains ($60 − $25) + ($40 − $35) = $40, more than $30, so a deal gives **2 hours**.
>
> Here the assignment changes the level because dealing is costly.
>
> **(c)** Any charge above $20 and below $40. For example, $35 matches the harm of the second hour. The studio plays two hours and skips the third.
>
> **Backtrack to:** *The Generator Next Door* for (a), *Bargaining over Spillovers* for (b).

> [!question] 3. Two smoky workshops  
> Workshops A and B each release 4 tons of smoke. Each ton of harm costs neighbors $45. The costs of cutting successive tons are:
>
> - A: $10, $20, $30, $40
> - B: $50, $60, $70, $80
>
> (a) Compare "each cuts 2 tons" with a tradable cap of 4 permits (one permit per ton).  
> (b) New equipment lowers B's costs to $5, $15, $25, $35. What happens under a $45 charge, and under the 4-permit cap?

> [!check]- Answer & Why  
> **(a)** Uniform cuts cost ($10 + $20) + ($50 + $60) = **$140**. With trading, A makes all four cuts for **$100**, and B buys permits. Total cutting is the same, and $40 is saved. The permit price falls between $40 and $50.
>
> **(b) Charge:** every cut now costs less than $45, so both cut all 4 tons, for 8 tons in total.
>
> **Cap:** total cutting stays at 4 tons. The cheapest cuts are $5, $10, $15 and $20, so each cuts 2. The permit price falls to between $20 and $25.
>
> Since harm is $45 per ton, the old cap is now **too loose**. Cutting everything is right here only because every cut costs less than the harm it prevents.
>
> **Backtrack to:** *Pricing or Capping the Harm*.

> [!question] 4. The bay and the guard  
> Each boat trip costs $50, including the wage given up elsewhere. Treat this as a single season.
>
| Boats | Catch value per boat | Total catch value |
| --- | --- | --- |
| 1 | $100 | $100 |
| 2 | $90 | $180 |
| 3 | $70 | $210 |
| 4 | $55 | $220 |
| 5 | $40 | $200 |
>
> (a) How many boats go under open access, and how many would be best?  
> (b) What happens with a total quota worth $180 and open entry?  
> (c) Two owners instead get enforced shares of $90 each. Enforcement needs a $50 guard. Without the guard, open access returns. Will either owner pay for the guard alone?

> [!check]- Answer & Why  
> **(a)** **4 boats** go, because the 4th still earns $55 against a $50 cost. A 5th would not. Net gain is $220 − $200 = **$20**. The best is **2 boats**, with net gain $180 − $100 = **$80**. A 3rd boat adds only $30 of catch for $50 of cost.
>
> **(b)** Three boats share $180, getting $60 each. A 4th would get $45, so it stays out. Net gain is only **$30**: the stock limit holds, but an extra boat wastes much of the gain.
>
> **(c)** Each owner gets $40 net with enforcement and $5 without, a gain of $35. That is less than $50, so neither pays alone. Together they gain $70, so sharing the cost helps both. Each may still hope the other pays, which is **free riding on enforcement**.
>
> **Backtrack to:** *The Crowded Fishing Bay* for (a) and (b), *Public Goods* for (c).

### Novel Transfer Challenge

> [!question] The crowded orbit  
> Imagine many companies from many countries launching satellites into one band of orbit. Each launch raises collision risk for everyone there. Collisions create debris that adds more risk. Risk is assumed to climb sharply beyond a certain number of satellites. A cleanup craft could remove old debris, making the band safer for all users.
>
> 1. Classify the safe orbital space and the cleanup.
> 2. Would private bargaining be enough?
> 3. Design a policy, and say whether you would use a charge or a cap.
> 4. Name two ways your design could fail.

> [!check]- Answer & Why  
> **1.** Safe orbital space acts as a **common resource**: it is hard to keep users out, and crowding by one reduces safety for others. Cleanup acts as a **public good** for users of that band. Added collision risk is an **external cost**.
>
> **2.** Probably not. Many parties and unclear rights mean high deal costs, and some may free ride on any cleanup agreement.
>
> **3.** One reasonable design combines:
>
> - A **tradable cap** on satellites in the band, because staying below the risky number matters.
> - **Permit sales or a launch fee** to fund cleanup, since the cap alone does not remove old debris.
> - **Monitoring and enforcement** agreed among the countries.
>
> A charge is also defensible, especially if the danger rose gradually. But with uncertain launch costs, a charge could let the number pass the risky point.
>
> **4.** Possible failures include:
>
> - Some countries stay outside the system.
> - The cap is set too loose.
> - Satellites or debris cannot be tracked and attributed.
> - Permits trade across bands with different risks, concentrating harm. Separate caps per band would address this.
>
> **Mastery check:** you have this chapter if you can explain why limiting new launches and cleaning old debris solve **different** problems.
