---
deck: Learning::ops_02_global_supply_chains_trade_resilience
tags: [weave, ch06]
status: draft
---

Q: [Mapping Past Tier 1 / Hidden dependency] You have two approved tier-1 suppliers for a required part. What must you learn before counting them as two sources?
A: What stands behind both, meaning whether their paths meet at a shared site or link.
Extra: An approved-supplier list shows who you buy from, not everything that must work for goods to arrive.

---

Q: [Mapping Past Tier 1 / Site vs company] Three suppliers buy from three differently named distributors, all shipping from one physical plant. How many times does that plant appear on your map?
A: Once, with all three paths running into it.
Extra: A site stoppage hits every path through it, however many company names sit in between.

---

Q: [Mapping Past Tier 1 / What to list] A solvent used to clean parts never ends up in your product, but production cannot run without it. Does it belong on the map?
A: Yes. It is a required item, so its source and route must be mapped.
Extra: Different required items must all arrive, whether or not they remain in the finished product.

---

Q: [Mapping Past Tier 1 / Nodes vs links] Every plant on your map has an alternative, yet all inbound goods use one bridge into your warehouse. What did a plant-only check miss?
A: A single point of failure in a link.
Extra: Links into your own sites count, because a working plant is no help if its output cannot reach you.

---

Q: [Mapping Past Tier 1 / Unknowns] A tier-1 supplier will not say where it buys a resin. How should that upstream node be recorded?
A: As "unknown", not as a separate or safe source.
Extra: It stays unknown until someone names the physical site, because it could be shared with another branch.

---

Q: [Measuring Concentration / HHI meaning] What probability does HHI represent for the sourcing shares of one item?
A: The chance that two randomly drawn units, with replacement, come from the same source.
Extra: That is why it sums squared shares: each square is the chance both draws hit that source.

---

Q: [Measuring Concentration / Uneven split] You split one part 80/20 between two independent sources. What is the effective number of sources?
A: About 1.47, since $HHI = 0.8^2 + 0.2^2 = 0.68$ and $N_{\text{eff}} = 1/0.68$.
Extra: Two names act like two sources only at 50/50.

---

Q: [Measuring Concentration / Count vs effective count] When does $N_{\text{eff}}$ equal the actual number of suppliers?
A: Only when all their shares are equal.
Extra: With unequal shares, $N_{\text{eff}}$ is smaller than the headcount because large sources dominate the squares.

---

Q: [Measuring Concentration / Rebalancing] Why does moving an item from a 20/80 split to 90/10 raise concentration, even though volume moved away from the larger source?
A: It overshoots into a more uneven split, so HHI rises from 0.68 to 0.82.
Extra: Shifting from larger to smaller lowers HHI only if the resulting split is not more uneven.

---

Q: [Measuring Concentration / Consolidation] A buyer proposes moving a 50/50 part entirely to one supplier for a lower unit price. What two before-and-after comparisons should you request?
A: HHI (here 0.5 to 1.0) and total cost of ownership.
Extra: A unit-price saving can be outweighed by higher ownership costs, including expected disruption cost.

---

Q: [Measuring Concentration / Pooling error] Why can one HHI calculated across several different required parts hide a serious risk?
A: Pooling can make purchases look diversified while one part is sole-sourced.
Extra: Calculate by item, because plentiful supply of one required part cannot replace a missing different one.

---

Q: [Diamond / Recalculation] One item is bought 40% from A, 35% from B and 25% from C, and A and B depend entirely on upstream plant X. C is independent. What is $N_{\text{eff}}$ by upstream source?
A: 1.6, since X has 75% and $1/(0.75^2 + 0.25^2) = 1.6$.
Extra: Merge shares before squaring; the tier-1 view would suggest about 2.9 effective sources.

---

Q: [Diamond / Common cause vs independence] What distinguishes a common-cause failure from independent failures?
A: In common cause, one event produces several failures. With independence, one failure does not change the odds of another.
Extra: Separate company names are no evidence of independence if both rely on the same site, hazard or permission.

---

Q: [Floods, Straits, and Export Controls / Shared ground] Two suppliers are in different countries but draw power from the same grid. Why might you group them for a grid-failure scenario?
A: One grid outage can stop both, so their shares should be merged for that scenario.
Extra: Group by the shared condition, not by national border: two sites in one country need not share a hazard.

---

Q: [Floods, Straits, and Export Controls / Passage boundary] How does losing a strait with a detour differ from losing a passage with no other way out?
A: A detour permits movement with delay, extra cost and more ships needed; no way out blocks that movement.
Extra: A detour is not free capacity, since longer voyages tie up ships for more time.

---

Q: [Floods, Straits, and Export Controls / Classification] Two independent factories in separate regions both need an export licence from the same government. Which chokepoint do they share?
A: A policy chokepoint (permission).
Extra: Physical separation does not protect against a rule change that applies to both, and dated permission overlays need rechecking.

---

Q: [Floods, Straits, and Export Controls / HHI limit] Grouping suppliers by flood zone gives a high HHI. What two things about a flood does that number still not tell you?
A: How likely it is and how long the disruption would last.
Extra: HHI measures how much supply shares a condition, not the behaviour of the event.

---

Q: [Floods, Straits, and Export Controls / Incoterms] Your contract says the seller bears transit risk. Why can your production line still be exposed to a closed passage?
A: Allocating risk and cost does not make the goods arrive.
Extra: Incoterms divide delivery tasks, costs and risk, but remove no physical or policy chokepoint.

---

Q: [Mapping Past Tier 1 / Insurance] A shipment is fully insured. What separate question must you still ask for resilience?
A: Can replacement goods actually arrive in time to keep operating?
Extra: Financial compensation and physical supply are different protections.

---

Q: [Floods, Straits, and Export Controls / TCO application] Supplier A charges $10 per unit and supplier B $9, for 100,000 units a year. Expected annual disruption cost is $20,000 for A and $150,000 for B, with other costs equal. Which is cheaper in total?
A: A, at $1.02 million against $1.05 million for B.
Extra: B's $100,000 price saving is smaller than its $130,000 extra expected disruption cost.

---

Q: [Diamond / Reshoring] Why should a proposal to reshore a part be mapped again from end to end?
A: The new path may still share upstream sources, routes or permissions, or may concentrate supply in the new site.
Extra: Your own plant counts as a source share too, so bringing work home does not guarantee lower risk.

---

Q: [Criticality Is Not Spend / Spend vs consequence] A $0.50 custom chip and a $500 readily replaceable enclosure both go into one product. Why can the chip be more critical?
A: Losing it could stop production for longer because no replacement is quickly available.
Extra: Spend measures money paid; criticality measures what stops, and for how long.

---

Q: [Criticality Is Not Spend / Recovery time] A replacement supplier needs 12 weeks to qualify, followed by an 8-week lead time. With no other supply or stock, how long is the wait for parts?
A: 20 weeks.
Extra: Lead time comes on top of qualification when ordering cannot start until approval.

---

Q: [Criticality Is Not Spend / Substitutability] Another company sells the same part you just lost. What three facts determine whether it can cover you?
A: Whether it is approved, how much it can supply and when that supply arrives.
Extra: A seller's existence is not usable substitute capacity.

---

Q: [Criticality Is Not Spend / Supplier leverage] Why can supplier-specific tooling increase that supplier's bargaining leverage?
A: It slows switching, so walking away means a longer and costlier interruption.
Extra: The same switching delay also raises the criticality of the node if the input is required.
