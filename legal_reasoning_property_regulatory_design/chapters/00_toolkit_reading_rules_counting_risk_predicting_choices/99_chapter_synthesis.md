## Chapter 0 Synthesis: Toolkit: Reading Rules, Counting Risk, Predicting Choices

This chapter gave you one chain of questions: **What does the rule require? Who can make that matter? What happens across many cases? What will people choose?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  S["Source: agreement, statute, regulation or court decision"] --> R["Read the rule: must or may"]
  R --> T["Test the trigger: definitions, AND, OR"]
  T --> E["Test exceptions: UNLESS, EXCEPT"]
  E --> G{"Do the words settle it?"}
  G -- "No" --> P["Compare past decisions using the court's reason"]
  G -- "Yes" --> Q["Result: duty, permission or consequence"]
  P --> Q
  Q --> F["Who must act first, who decides, what order"]
  Q --> B["Who bears the loss in each case"]
  B --> X["Expected loss = chance x size"]
  F --> C["Expected cost of breaking"]
  X --> I["Compare options at the margin"]
  C --> I
  I --> H["Behavior changes only if the comparison flips"]
  Q --> D["Limits and deal costs can shape or block trades"]
  D --> V["Trade happens if a workable price exists: surplus = WTP - WTA, less deal costs"]
  I --> V
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Permission** vs **duty with a missing consequence** | The rule says *may* | The rule says *must* or *must not* but states no result | Calling every empty consequence slot a flaw, or treating a duty as optional |
| **AND** vs **OR** | Every condition is needed | Any one condition is enough | Firing an AND rule on one "yes" |
| **Condition** vs **exception** | It helps switch the rule on | It switches the rule off for a case that otherwise fires | Stopping before the *unless* |
| **Fine** vs **compensation** | Money goes to the government | Money goes to the harmed person | Assuming an annoyed neighbor collects the fine |
| **Broken rule** vs **enforced rule** | You ask whether the duty was met | You ask who acts and what gets ordered | Assuming an order appears by itself |
| **Follow** vs **distinguish** | The facts that matter to the court's reason match | A difference in those facts matters to the reason | Matching surface details, or assuming distinguishing wins the case |
| **Expected loss** vs **actual loss** | You plan across many cases | You ask what happened in one case | Saying each parcel loses the average |
| **Total** vs **marginal** comparison | You ask whether the whole plan beats doing nothing | You ask whether to take one more step | Taking a losing step because the total still looks good |
| **Surplus** vs **price** | You measure the joint gain | You decide how that gain is split | Calling the smaller share a loss |

### Interleaved Practice Set

Try each one before opening the answer. All rules and cases here are invented.

> [!question] 1. The broken lamps  
> A sale agreement says: *"Seller must refund the price if the lamp arrives damaged and Buyer reports it within 3 days, unless Buyer chose uninsured shipping."*
>
> Out of 200 lamps sold at $40 each, 10 arrive broken and worthless. Of those 10, 2 buyers chose uninsured shipping. Of the other 8, 6 report in time and 2 report late. Seller pays every refund owed.
>
> Who bears how much, in total and per order on average?

> [!check]- Answer & Why
>
> - **Total loss:** 10 × $40 = $400, or $2 per order.
> - **Seller:** 6 refunds × $40 = $240, or $1.20 per order.
> - **Buyers:** (2 uninsured + 2 late) × $40 = $160, or $0.80 per order.
> - **Check:** $240 + $160 = $400, and $1.20 + $0.80 = $2.
>
> The uninsured buyers meet the main conditions, but the exception removes them. The late reporters fail an AND condition, so the rule never fires for them. No single buyer loses $0.80: each buyer of a broken lamp ends up out $0 or $40.

> [!question] 2. The loading zone  
> A city ordinance says drivers must not park in a loading zone, with a $60 fine. Diego's other choice is a $12 garage. He believes he would be ticketed 1 time in 10. Only money matters to him.
>
> (a) What does he likely choose?  
> (b) Would raising the fine to $90 change that? Would raising the ticket chance to 3 in 10, with the fine still $60?  
> (c) A nearby shop owner is annoyed. Can she collect the $60?

> [!check]- Answer & Why  
> **(a)** The expected fine is 1/10 × $60 = $6, which is less than $12. He likely parks in the zone. The duty still exists and he still breaks it.
>
> **(b)** A $90 fine gives an expected $9, still below $12, so the choice does not flip. A 3 in 10 chance gives $18, above $12, so he likely uses the garage.
>
> **(c)** No. A fine goes to the government. Her annoyance does not give her a claim. These facts state no compensation rule for her, and someone with authority must still act to ticket him.

> [!question] 3. The window latch  
> Your lease says: *"Tenant bears water damage unless Landlord failed to repair a defect within 7 days of being notified. 'Notified' means told in writing."*
>
> You left a voice message about a broken window latch. Two weeks later, rain came in and ruined your laptop.
>
> An earlier court decision held that when a landlord had written notice of a leak and did not fix it in reasonable time, the landlord paid for the damage. The reason given was that a landlord who knows of a problem and can act is well placed to prevent harm. That case had no lease clause defining notice.
>
> What can you argue, and what is the best reply?

> [!check]- Answer & Why  
> **Start with your own clause.** "Notified" is defined as written notice. A voice message is not writing, so the exception is not met on these facts. The clause as written leaves you bearing the damage.
>
> **Your argument from the case:** the court's reason was knowledge plus the ability to act. If your landlord heard the message, both were present.
>
> **Best reply:** the holding involved written notice, and your case has an agreed definition that the old case did not. That is a material ground to distinguish it.
>
> **The gap to flag:** nothing here says whether a court may override this kind of clause. Check the statutes and decisions where you live. Do not assume that the old case beats the lease, or that it can never matter.

> [!question] 4. Polishing the desk  
> Mina would sell her desk for no less than $30. Ravi would pay up to $55 as it is. She can improve it in steps before the sale:
>
| Step | Extra cost to Mina | Extra WTP from Ravi |
| --- | --- | --- |
| Clean | $4 | $10 |
| Fix drawer | $6 | $7 |
| Repaint | $8 | $3 |
>
> (a) Which steps should she take, and what is the joint gain?  
> (b) Instead, suppose a building rule bans furniture resales above $28. She has done no work yet. What happens?

> [!check]- Answer & Why  
> **(a)** Clean and fix the drawer. Repainting costs $8 and adds only $3. All three steps together add $20 for $18, which looks worthwhile as a bundle but hides the losing last step.
>
> Ravi's new WTP is $72. The joint gain is $72 − $30 − $10 = **$32**. This assumes the sale goes through and Mina's $30 minimum for the desk itself is unchanged.
>
> **(b)** No price can be both at most $28 and at least $30, so no voluntary sale that obeys the rule occurs. The possible $25 gain from selling it as it is goes unrealized. This does not by itself tell you whether the rule is good policy.

### Novel Transfer Challenge

> [!question] The 3D printer slot  
> A community workshop's membership agreement says: *"A member must pay the workshop $15 if the member cancels late or does not show up, unless the member posted the slot on the swap board and another member took it. 'Late' means less than 24 hours ahead."*
>
> Ten hours before his slot, Omar learns that he cannot go.
>
> 1. If he simply cancels, does he owe the fee?
> 2. Posting takes effort that he values at $2. He thinks there is a 1 in 4 chance someone takes the slot. Using average cost, should he post?
> 3. He posts, and Lena, who values the slot at $9, takes it for $4. Who gains, and how much?
> 4. Suppose he had cancelled without posting. The workshop committee once waived the fee for a member whose bus broke down 20 minutes before a slot, because "nobody else could realistically have used it." Can Omar rely on this?

> [!check]- Answer & Why  
> **1. Yes.** Ten hours is "late" by definition. That satisfies one side of the OR. The exception needs both a posting *and* a taker, and neither happened.
>
> **2. Yes, on average cost.** Posting saves $15 one time in four, an expected $3.75, for a $2 effort. In any one case he saves either $15 or nothing.
>
> **3. Both gain.** Omar avoids the $15 fee, receives $4 and spends $2 of effort: he is $17 better off than if he had cancelled. Lena gets $9 of value for $4: a $5 gain. Together that is $22.
>
> Two cautions apply. The workshop no longer receives $15, so the $22 counts only Omar's and Lena's side. The quoted rule also says nothing about charging for a slot, so check the rest of the agreement before relying on that.
>
> **4. He can argue it, but it is weak on these facts.** The stated reason turns on whether anyone else could have used the slot, not on whether a bus was involved. Omar had ten hours, which left some chance of a taker. His best reply would be that those hours were overnight and nobody would realistically have seen a post. That would need evidence.
>
> This is a committee decision, not a court ruling. The agreement or the workshop's practice would determine how much weight it carries. The $15 is also a payment under an agreement, not a government fine.

**Chapter habit:** read the words, test the facts, find who must act, count the cases, then compare the next choice.
