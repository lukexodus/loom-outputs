---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch04]
status: draft
---

Q: [Inventory Whiplash / Ordering Game] A mill receives a huge jump in orders. Why is this weak evidence that shoppers are buying much more?
A: The mill sees its customer's orders, which other stages' delays and ordering rules may have amplified.
Extra: Trace the signal back one stage at a time, comparing weekly ranges of orders and final sales.

---

Q: [Inventory Whiplash / Ordering Game] Shopper demand changed once and has been flat for weeks. Why can the mill's workload still be swinging?
A: Earlier orders and backorders are still working through the delays in the chain.
Extra: Steady final demand does not instantly make upstream stages steady.

---

Q: [Inventory Whiplash / Stock on Order] You ordered 10 crates. Your supplier shipped 6 and backordered 4; none have arrived. How much is still on order?
A: 10 crates: 6 in transit plus 4 owed to you.
Extra: Dropping the unshipped 4 from your count invites a duplicate order.

---

Q: [Inventory Whiplash / Bullwhip] Why can a long lead time plus an ordering rule that ignores pipeline stock produce a glut followed by sharp order cuts?
A: The same shortage is reordered every period until goods arrive, then the duplicate orders all land.
Extra: The longer the delay, the more times the same gap can be ordered.

---

Q: [Inventory Whiplash / Order Batching] Shoppers buy the same amount every week, but every store orders monthly in the same week. What does the supplier see?
A: A large burst in one week, then little or nothing until the next cycle.
Extra: Batching can create upstream swings without any change in final demand.

---

Q: [Inventory Whiplash / Order Batching] With monthly ordering, how does staggering stores across different weeks change the supplier's demand compared with ordering in the same week?
A: Their lumps partly or fully offset, so the supplier's total demand is smoother.
Extra: Each store's own orders can remain just as lumpy.

---

Q: [Inventory Whiplash / Shortage Gaming] A supplier rations scarce goods in proportion to current orders. Why would a sensible retailer order more than it needs?
A: A bigger order wins a bigger share of the limited supply.
Extra: The padded orders then look like real demand, although they reflect the allocation rule.

---

Q: [Inventory Whiplash / Shortage Gaming] A supplier expects a shortage and wants to remove the reward for padded orders. What basis for allocation should replace current order size?
A: A measure that current padding cannot inflate, such as each customer's past sales.
Extra: This changes the incentive; a warning not to over-order leaves it in place.

---

Q: [Inventory Whiplash / Inventory Position] Target is 45. You have 0 on the shelf, 30 on order and 5 units backordered to customers. Under full correction, how much do you order?
A: 20 units, since position is $0 + 30 - 5 = 25$.
Extra: Ordering the whole shelf gap would ignore goods already coming.

---

Q: [Inventory Whiplash / Position vs Shelf] Your inventory position is high but the shelf is empty. Can you serve a customer now?
A: No. Position includes goods that have not arrived; only shelf stock can be sold today.
Extra: Position guides ordering, while shelf stock determines immediate availability.

---

Q: [Inventory Whiplash / Target Stock] With weekly ordering and a 3-week lead time, why must the target cover 4 weeks of demand, plus safety stock?
A: After this order, the next chance to order is 1 week away and its goods take 3 more weeks to arrive.
Extra: Protection time is lead time plus order interval, not lead time alone.

---

Q: [Inventory Whiplash / Order Amplification] Weekly demand steps from 10 to 12. Lead time is 3 weeks, ordering is weekly, safety stock is fixed. Starting on target, what is the first order under full correction if the estimate updates at once?
A: 20 units: replace 12, plus raise the target by $2 \times 4 = 8$.
Extra: A 20% demand rise briefly doubles the order.

---

Q: [Inventory Whiplash / Partial Correction] In a damped ordering rule, why apply the fraction $f$ only to the correction and not to routine replacement?
A: Expected demand must be replaced in full; only the extra gap should be closed gradually.
Extra: Scaling the whole order by $f < 1$ leaves position settling permanently below the intended level when demand is steady.

---

Q: [Inventory Whiplash / Timing Boundary] A shortage will occur next week, but the lead time is 3 weeks. Can raising today's order prevent it?
A: No. Today's new order arrives after the shortage has begun.
Extra: It can help later weeks; the immediate gap needs stock already held or on the way, or another response.

---

Q: [Inventory Whiplash / Forecasting] How does averaging several weeks of demand change an ordering rule's response to one unusual week, compared with using that week alone?
A: The response is weaker because the unusual week gets only part of the weight.
Extra: Smoothing does not remove amplification caused by delay or batching, and it is slower to follow a real shift.

---

Q: [Inventory Whiplash / Flow Time] A first-in, first-out queue holds 600 units and drains at 50 units per day. How long before a newly added unit is used?
A: $600 / 50 = 12$ days.
Extra: If use is the first quality check, a defect can go unnoticed for that long while more bad items are made.

---

Q: [Inventory Whiplash / Stock Buffer] A process uses 50 units per day and must keep running through a 4-day supply interruption. How much usable stock covers the gap?
A: $50 \times 4 = 200$ units.
Extra: This is $d \times T$; a longer gap or faster use would need more.

---

Q: [Inventory Whiplash / Buffer Trade-off] Why can adding stock reduce visible stoppages while weakening improvement?
A: It hides supply problems, so there is less pressure to fix their causes.
Extra: The protection is real, but so are carrying cost, delay and obsolescence risk.

---

Q: [Inventory Whiplash / Buffer Forms] A repair service cannot stockpile completed repairs. How does a capacity buffer protect it from a demand surge, compared with a time buffer?
A: Capacity absorbs the surge with spare ability to work; time absorbs it by letting customers wait.
Extra: The better choice depends on the cost of idle capacity and of delay.

---

Q: [Inventory Whiplash / Bottleneck] Why does running a machine harder upstream of a bottleneck fail to raise system output?
A: The bottleneck cannot process the extra work any faster, so it piles up as stock.
Extra: This holds while that bottleneck remains the limit on output.

---

Q: [Inventory Whiplash / Buffer Transition] A retailer suddenly decides to hold much less stock. Why might supplier orders collapse even though shopper demand is unchanged?
A: The retailer serves sales from the surplus and orders less until it reaches the new level.
Extra: A sudden buffer change sends a temporary signal that can be mistaken for lower demand.

---

Q: [Inventory Whiplash / Advance Forecast] A future demand increase is announced well ahead. What must happen for that notice to smooth upstream orders?
A: The ordering rule must use it to build the needed stock gradually.
Extra: Sharing information has little effect if order decisions ignore it.

---

Q: [Inventory Whiplash / Choosing Fixes] Shortening lead time ranked as the best fix in one chain's ledger. Why re-run the comparison before copying it to another chain?
A: The ranking depends on that chain's delays, signals, order lumps, stage and chosen outcome.
Extra: Ask which signal, delay or loop the fix changes, then check what the ledger shows.

---

Q: [Inventory Whiplash / Diagnosis] A clerk places a duplicate order, and the excess spreads through the chain. Why is "careless clerk" an incomplete diagnosis?
A: It does not explain what let the error happen and spread before anyone noticed.
Extra: Inspect the delay, the visible information and the ordering rule.
