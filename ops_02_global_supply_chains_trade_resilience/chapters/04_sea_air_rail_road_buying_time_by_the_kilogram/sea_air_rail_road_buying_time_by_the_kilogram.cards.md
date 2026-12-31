---
deck: Learning::ops_02_global_supply_chains_trade_resilience
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Door to Door] A carrier quotes 25 days port to port. Why can't you use 25 days as the replenishment transit time?
A: The journey also includes the other legs and the handoffs between them.
Extra: The clock that matters runs from the supplier's door until the goods reach yours and are usable.

---

Q: [Ch4 / FCL vs LCL] What do you give up when you share a container (LCL) instead of renting the whole box (FCL)?
A: You accept more handling, because your cargo is combined with other shippers' goods and later separated.
Extra: LCL can suit small loads, but compare the all-in cost and time, including the extra handoffs.

---

Q: [Ch4 / Mode Choice] Sea takes 35 days for USD 2,000, rail 22 days for USD 4,000, and air 6 days for USD 9,000, all door to door. The goods are needed in 25 days. Which do you choose on these facts?
A: Rail.
Extra: Screen by deadline first, then compare the feasible options; here rail is the cheaper of the two. Check reliability before committing.

---

Q: [Ch4 / Small Shipments] Why can air be competitive for a very small shipment even when its per-kg rate is far higher than sea's?
A: Minimum charges and fixed fees can dominate the total bill at small volumes.
Extra: Compare total quotes for that shipment size; this does not mean air is always cheaper for small loads.

---

Q: [Ch4 / Disruption] Cargo is damaged at a transfer terminal. Why does knowing where it broke not settle who pays?
A: Location is a physical fact; liability depends on the contracts, trade terms, and insurance.
Extra: Trace the event and the allocation of risk as two separate questions.

---

Q: [Ch4 / Chargeable Weight] A carton measures 60 × 50 × 40 cm and weighs 15 kg. With a divisor of 5,000 cm³/kg, what weight is billed (ignoring rounding and minimums)?
A: 24 kg.
Extra: Volumetric weight is 120,000 ÷ 5,000 = 24 kg, which exceeds the 15 kg actual weight.

---

Q: [Ch4 / Tonne or m³] A shipment is 900 kg and 2.4 m³. The quote is "per tonne or m³, whichever is greater". How many units are billed (ignoring minimums)?
A: 2.4.
Extra: Compare 0.9 tonne with 2.4 m³ and bill the larger number; never add them.

---

Q: [Ch4 / Volumetric Divisor] Why does a smaller volumetric divisor hurt a shipper of bulky goods?
A: It turns the same volume into a higher volumetric weight.
Extra: The density threshold is 1,000,000 ÷ divisor kg/m³, so a smaller divisor makes more cargo bill by space.

---

Q: [Ch4 / Repacking] A load is 100 kg actual and 180 kg volumetric. Repacking halves its volume. What is the new chargeable weight?
A: 100 kg.
Extra: Volumetric weight falls to 90 kg, so actual weight takes over; the saving is 80 billed kg, not 90.

---

Q: [Ch4 / Air vs Sea] Air costs USD 4 more per actual kg, saves 30 days, and the annual carrying rate is 25%. The goods are worth USD 60/kg. Which mode wins on this cost ledger?
A: Sea.
Extra: $v^* = 365 \times 4 / (0.25 \times 30) \approx 195$ USD/kg, far above 60 USD/kg.

---

Q: [Ch4 / Value Density] Why can a USD 40,000 shipment have a stronger case for air than a USD 500,000 shipment?
A: It can have a much higher value per actual kg.
Extra: For example, 50 kg gives USD 800/kg, while 20,000 kg gives USD 25/kg; compare each with its own $v^*$.

---

Q: [Ch4 / Break-Even Value] Why does saving more days lower the value per kg needed to justify air (other inputs fixed)?
A: Each kg avoids carrying cost for longer, so less value is needed to repay the same air premium.
Extra: Use door-to-door days saved, not port-to-port days.

---

Q: [Ch4 / Bulky Cargo] Two products have the same value per actual kg, but one is much bulkier. Why can the bulky one be harder to justify by air?
A: Volumetric billing can raise its air premium per actual kg, which raises $v^*$.
Extra: This assumes the other inputs match and the sea cost does not rise enough to offset the difference.

---

Q: [Ch4 / Reliability] Lane A averages 30 days and 95% of shipments arrive within 33. Lane B averages 27 days and 95% arrive within 41. To cover 95% of shipments, which needs fewer planning days?
A: Lane A.
Extra: It needs 33 days against B's 41, despite being slower on average.

---

Q: [Ch4 / Planning Days] Ten past transit times were 20, 21, 21, 22, 22, 23, 23, 24, 30, and 34 days. What planning time would have covered 90% of them?
A: 30 days.
Extra: Nine of the ten arrived within 30 days; a small historical sample is only a rough guide to future risk.

---

Q: [Ch4 / Schedule Reliability] A lane reports 70% on-time vessel arrivals. What missing information determines how serious the other 30% are?
A: How late those arrivals are.
Extra: Being one day late and three weeks late both count as "not on time".

---

Q: [Ch4 / Total Cost] Lane X costs USD 10,000 in freight, 6,000 in buffer carrying, and 5,000 in expected rescue. Lane Y costs 14,000, 3,000, and 500 respectively. Which is cheaper overall?
A: Lane Y.
Extra: Y totals USD 17,500 against X's 21,000, assuming all other costs are equal.

---

Q: [Ch4 / Shared Chokepoint] Why might adding a second supplier fail to protect against a port closure?
A: Both suppliers may depend on that port, so their shipments can be delayed at the same time.
Extra: Diversify the dependency that can fail, not just the supplier names; a domestic supplier may still rely on it too.

---

Q: [Ch4 / Shock Response] Stock covers the next 10 days. A delayed shipment, originally due in 6 days, will now be usable after 22 days. How long is the gap to manage?
A: 12 days.
Extra: The gap runs from stockout to usable arrival (22 − 10), not from the original due date.

---

Q: [Ch4 / Air Bridge] Stock covers days 1–10. Air goods would be usable from day 13, and the delayed shipment from day 23. Which days can the air bridge cover?
A: Days 13–22.
Extra: The option's lead time leaves days 11–12 exposed unless another measure covers them.

---

Q: [Ch4 / Air Bridge] A 3-day gap needs 100 units per day, and each stopped day loses USD 5,000 in margin. Air costs a USD 2,000 fixed fee plus USD 30 extra per unit. Is covering all 3 days worthwhile?
A: Yes, it is better than waiting by USD 4,000.
Extra: It avoids 15,000 of loss for 11,000 of added cost, assuming timely arrival and no recoverable output or penalties.

---

Q: [Ch4 / Cost of Waiting] A stopped day forgoes USD 20,000 in margin, but 60% is recovered later using USD 3,000 of overtime. What is the net cost of that day?
A: USD 11,000.
Extra: Unrecovered margin is 8,000, plus 3,000 overtime; this assumes no penalties or other costs.

---

Q: [Ch4 / Partial Air-Bridge] Why should you avoid automatically air-freighting an entire delayed order?
A: Units beyond those needed during the gap may add air cost without preventing any loss.
Extra: Size the bridge to the days it can cover, then check that avoided loss exceeds the added cost, including fixed fees.
