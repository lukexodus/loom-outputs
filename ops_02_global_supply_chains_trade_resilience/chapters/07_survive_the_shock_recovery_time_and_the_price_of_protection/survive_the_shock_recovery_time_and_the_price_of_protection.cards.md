---
deck: Learning::ops_02_global_supply_chains_trade_resilience
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Recovery Clocks] A supplier says, "We'll be repaired in 4 weeks." Why can't you use that as your time-to-recover?
A: $T_R$ is measured at your line, so it includes the stages that follow their repair, such as restart and transit.
Extra: Repair restores the failed point; recovery requires usable supply to reach you again.

---

Q: [Ch07 / Recovery Clocks] Why must time-to-survive and time-to-recover start at the same failure?
A: Their difference measures an uncovered period only if both share a starting point.
Extra: A stock estimate dated today and a repair estimate dated last week cannot be subtracted without adjustment.

---

Q: [Ch07 / Exposure Gap] Your line survives 3 weeks. Supplier repair takes 4 weeks, followed by 2 weeks of restart and transit. How long is the exposure gap?
A: 3 weeks.
Extra: $T_R = 4 + 2 = 6$ weeks, so the gap is $6 - 3$.

---

Q: [Ch07 / Exposure Gap] $T_S$ is 8 weeks and $T_R$ is 5 weeks. What exposure gap do you record?
A: Zero.
Extra: The gap is $\max(0, T_R - T_S)$; surplus cover is not a negative loss.

---

Q: [Ch07 / Lost Margin] Why can a very cheap missing part cause a very large loss?
A: The loss is the margin on the products you cannot sell without it, not the price of the part.
Extra: This applies to sales that are actually lost, not merely delayed and later recovered.

---

Q: [Ch07 / Insurance vs. Supply Cover] A cargo policy pays in full for a lost shipment. What does this leave unchanged about time-to-survive?
A: It adds no days of supply.
Extra: Money can offset a financial loss but cannot feed the line until replacement goods arrive.

---

Q: [Ch07 / Stress Tests] What distinguishes worst-case loss from expected loss for a node?
A: Worst-case loss is the loss if the failure happens; expected loss weights it by yearly frequency.
Extra: "Worst case" here is conditional on the assumed recovery time, not the worst conceivable event.

---

Q: [Ch07 / Survival Threshold] A failure would lose ₱50 million, has an estimated frequency of once in 100 years, and the firm can absorb ₱10 million. Do you flag it?
A: Yes, because the loss if it happens exceeds the survival threshold.
Extra: The expected ₱0.5 million per year hides a loss the firm cannot absorb.

---

Q: [Ch07 / Node Removal] Every supplier passes when removed one at a time. Why test groups that share a cause?
A: One event can remove several suppliers at once, including the backups that made each single test pass.
Extra: A shared region, port or sub-tier supplier can define such a group.

---

Q: [Ch07 / Unknown Sub-Tiers] A stress test flags nothing, but one supplier's source is unmapped. How should that branch be reported?
A: As an open question, not a pass.
Extra: The test covers only the dependencies represented in the map.

---

Q: [Ch07 / Sensitivity] A node's estimated loss is just below the survival threshold. What should you do before clearing it?
A: Rerun it with less favorable estimates of $T_R$ and weekly loss.
Extra: A small estimation error can reverse a result near the line.

---

Q: [Ch07 / Resilience Levers] Which recovery clock does additional usable buffer stock directly move?
A: It lengthens time-to-survive.
Extra: Stock that is held for quality checks or cannot reach the line in time is not usable cover.

---

Q: [Ch07 / Backup Capacity] A second supplier is approved but needs 10 weeks to deliver, while your stock lasts 4. Why are you still exposed?
A: Backup supply arrives 6 weeks after the stock runs out.
Extra: Qualification protects continuity only as fast as the backup can actually deliver.

---

Q: [Ch07 / Early Warning] When does earlier detection fail to shorten time-to-recover?
A: When it does not cause the response to start or finish sooner.
Extra: A warning needs a ready action and someone authorized to take it.

---

Q: [Ch07 / Independent Paths] You buy from two different suppliers. What would show that they are not independent protection?
A: Both depend on a source or route that can fail and stop them together.
Extra: Trace upstream; supplier count alone does not establish independence.

---

Q: [Ch07 / Total Cost] Why can the supplier with the lowest unit price have a higher total cost of ownership?
A: Costs outside the purchase price can outweigh the unit-price saving.
Extra: Compare all relevant ownership and supply costs over the same period.

---

Q: [Ch07 / Nearshoring] A proposed supplier is much closer. What must you establish before calling the move safer?
A: That it lowers disruption frequency or loss for the failures of concern.
Extra: Distance alone says nothing about shared inputs, local hazards or recovery ability.

---

Q: [Ch07 / Break-Even Frequency] A measure costs ₱60,000 a year and cuts loss per event from ₱2,000,000 to ₱500,000. What is the break-even frequency?
A: $f^* = 0.04$ events per year, or once in 25 years.
Extra: $60{,}000 / (2{,}000{,}000 - 500{,}000)$; on average it pays if the relevant frequency is higher.

---

Q: [Ch07 / Premium] You hold ₱1,000,000 of buffer stock at a yearly carrying cost of 20%. What is $P$?
A: ₱200,000 per year.
Extra: The stock's full value is not the premium because you still own the stock.

---

Q: [Ch07 / Relevant Frequency] Why should fire history be excluded when pricing a measure that only protects against port closures?
A: The measure avoids no loss from fires.
Extra: Counting events it cannot work against overstates its benefit.

---

Q: [Ch07 / Quiet Record] A measure breaks even at once in 25 years. Why are 5 quiet years weak evidence against buying it?
A: Five quiet years are very likely even if the event occurs at the break-even rate.
Extra: With a 4% independent chance each year, the probability of 5 quiet years is about 82%.

---

Q: [Ch07 / Return Period] A disruption is estimated at "once in 16 years" and happened last year. Why is it wrong to expect 15 safe years?
A: The figure is an average frequency, not a schedule.
Extra: If years are independent with a constant rate, the chance remains about 1 in 16 next year.

---

Q: [Ch07 / Survival vs. Average Cost] Protection does not pay on average. Why might a firm still need it?
A: The unprotected loss may exceed what the firm can survive.
Extra: The measure must also bring the remaining loss within the survival threshold.

---

Q: [Ch07 / First 72 Hours] Your only supplier has an incident and gives no confirmed restart date. What kind of action is justified before the facts are complete?
A: Start the response with a named owner and take low-cost, reversible steps.
Extra: Waiting for confirmation can let short-lived options expire.

---

Q: [Ch07 / Expiring Options] Reserving capacity costs ₱20,000 and yields a ₱200,000 net gain if disruption continues, with estimated probability 25%. Should you reserve it?
A: Yes, because 25% exceeds the 10% break-even probability.
Extra: The threshold is $\text{fee} / \text{net gain}$, using the gain before subtracting the reservation fee.

---

Q: [Ch07 / Sunk Fee] You paid a non-refundable reservation fee, and the disruption has now ended. Why does the fee not justify buying the reserved capacity?
A: It is sunk and cannot be recovered by either choice.
Extra: Buy only if the future gain exceeds the future cost.

---

Q: [Ch07 / Scarce-Unit Allocation] After must-keep commitments, product X earns ₱900 using 3 scarce chips and Y earns ₱500 using 1. Which gets chips first?
A: Product Y.
Extra: Y earns ₱500 per chip, compared with ₱300 for X.

---

Q: [Ch07 / Triage Planning] Why should triage use the late-case recovery estimate when the restart date is uncertain?
A: A plan built on an early restart can leave the line uncovered if recovery slips.
Extra: Decisions with long lead times may no longer be available once the delay is confirmed.
