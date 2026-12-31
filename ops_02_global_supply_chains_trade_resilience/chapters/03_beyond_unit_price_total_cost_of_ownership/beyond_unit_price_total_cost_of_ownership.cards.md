---
deck: Learning::ops_02_global_supply_chains_trade_resilience
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Landed Cost] Why can the supplier with the lowest unit price have the higher landed cost?
A: Its quote may stop earlier in the journey, leaving the buyer to pay more of the remaining costs.
Extra: Compare the same goods, quantity and destination, counting every buyer-paid line once.

---

Q: [Ch3 / Duty Base] An invoice of $21,000 includes $1,000 of international freight and insurance. The importing country excludes both from customs value. What is the duty at 5%?
A: $1,000.
Extra: The base is $20,000 because customs law sets the valuation basis, which may differ from the invoice total.

---

Q: [Ch3 / DDP Boundary] You have a DDP quote to your warehouse. Which physical handling cost normally still needs adding?
A: Unloading at the destination.
Extra: The DDP price already includes import duty, so adding it again double-counts.

---

Q: [Ch3 / Cost vs Risk] A supplier quotes CIF to your port and the cargo is lost mid-voyage. Who bore the risk of that loss?
A: The buyer.
Extra: Under CIF the seller pays freight and insurance to the destination port, but risk passes once the goods are on board at the origin port.

---

Q: [Ch3 / Money on the Water] Why does a longer voyage cost a buyer who has already paid, even if the freight charge is unchanged?
A: The buyer's cash stays tied up in the goods for longer.
Extra: The clock starts when cash leaves, which may be before the goods even exist.

---

Q: [Ch3 / One Shipment] You pay $73,000 for goods that spend 30 days in transit. At a 20% annual rate, what is the cost of tying up that money for those days?
A: $1,200.
Extra: $73,000 × 0.20 × 30 ÷ 365; this counts the cost of money only, not other carrying costs.

---

Q: [Ch3 / Steady Pipeline] A paid-for pipeline carries $5,000 of goods per day with 40 days in transit. At 15% a year, what is the yearly cost of the money tied up?
A: $30,000.
Extra: $200,000 is the cash tied up, not the cost; do not apply days ÷ 365 again.

---

Q: [Ch3 / Longer Transit] A paid-for pipeline carries $8,000 of goods per day. What is the added yearly money cost of 5 permanent extra sailing days at 20%?
A: $8,000 per year.
Extra: The extra days tie up $40,000 more; check separately whether the safety buffer must grow too.

---

Q: [Ch3 / Cost of Poor Quality] A part has a 3% defect rate and each defect costs an extra $40. What expected quality cost does this add per unit?
A: $1.20.
Extra: Defect rate × extra cost per defect; an expected value, not the cost of any particular batch.

---

Q: [Ch3 / Inspection] Why is testing every unit charged differently from replacing defective units?
A: Testing is incurred on every unit, while replacement is incurred only on defective ones.
Extra: A lower defect rate does not reduce testing cost unless the testing policy also changes.

---

Q: [Ch3 / Delay Fees] What separates demurrage from detention once free time is exceeded?
A: Demurrage applies to a container held in the terminal; detention typically applies to one held outside it.
Extra: Check the carrier's or terminal's terms for the exact clock and definitions.

---

Q: [Ch3 / Setup Cost] A $12,000 setup was planned over 4,000 units, but only 1,000 will be ordered. What happens to setup cost per unit?
A: It rises from $3 to $12.
Extra: The same one-time spending is spread over fewer units.

---

Q: [Ch3 / Sunk Cost] You already paid a nonrefundable, unrecoverable $5,000 fee to Supplier A. Should it count when deciding whether to switch now?
A: No.
Extra: The fee is the same whichever way you decide; any recoverable portion would be relevant.

---

Q: [Ch3 / Exchange Exposure] A dollar-based buyer owes €10,000, not yet converted. The euro moves from $1.10 to $1.20. How does the dollar cost change?
A: It rises by $1,000.
Extra: The exposure runs both ways; a weaker euro would have lowered the cost.

---

Q: [Ch3 / Deposit Timing] Why might paying a foreign-currency deposit early end up cheaper than paying everything later?
A: That portion is converted before the foreign currency rises.
Extra: It wins only if the exchange saving exceeds the cost of paying early.

---

Q: [Ch3 / Price Adjustment] A home-currency price passes through 50% of the whole index change once it exceeds 5%. The index rises 8%. How much does the price rise?
A: 4%.
Extra: Invoicing in your own currency does not fix the price when a clause can change it.

---

Q: [Ch3 / Payment Trigger] An unhedged foreign-currency bill is due 30 days after arrival. What does a shipping delay do to your exchange-rate exposure?
A: It lasts longer because the payment and conversion date move later.
Extra: If payment were triggered by shipment instead, an arrival delay would not move the due date.

---

Q: [Ch3 / Payment vs Risk] Do 60-day payment terms mean the seller bears the risk of loss for 60 days?
A: No. Payment timing does not decide when risk passes.
Extra: Check the delivery term and contract for the risk transfer point.

---

Q: [Ch3 / TCO Assumptions] A colleague says, "Supplier A's total cost of ownership is lower." What should you ask before accepting the ranking?
A: Which assumptions is it based on, and what change would reverse it?
Extra: A TCO figure is conditional on inputs such as defect rate, transit time and exchange rate.

---

Q: [Ch3 / Break-even] Supplier A costs $11 per unit plus defect rate × $50. Supplier B costs $12 all-in. At what defect rate for A do they tie?
A: 2%.
Extra: Solve 11 + 50d = 12; above 2%, A costs more if all other inputs stay fixed.

---

Q: [Ch3 / Impossible Break-even] Solving for the defect rate at which two suppliers tie gives −2%. What does this tell you?
A: No feasible defect rate makes them tie, so the ranking does not flip on that input.
Extra: This holds only with the other inputs fixed; a defect rate must lie between 0% and 100%.

---

Q: [Ch3 / Scenario Analysis] Why is a defect-rate break-even insufficient when transit time and exchange rate have also changed?
A: It holds those other inputs at values that are no longer valid.
Extra: Update all changed inputs and recalculate both suppliers over the same time span.

---

Q: [Ch3 / Resilience] You add a second supplier, but both buy a critical chip from one plant. Which risk remains?
A: A single upstream point of failure.
Extra: A domestic or nearby supplier can share the same hidden dependency, so trace inputs and routes.

---

Q: [Ch3 / Average vs Severe Loss] Why can a low average annual delay loss still hide an unacceptable supplier risk?
A: A rare bad year can be far costlier than the average.
Extra: Examine severe scenarios as well as expected cost.
