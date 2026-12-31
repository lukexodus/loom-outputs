---
deck: Learning::ops_02_global_supply_chains_trade_resilience
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Suez / Propagation] A blocked canal has just reopened. Why can a distant port that was quiet during the blockage become congested afterwards?
A: Delayed ships reach it bunched together, and arrivals can exceed what it can handle.
Extra: The disruption travels with the cargo, so it shows up after the onward travel time.

---

Q: [Ch01 / Suez / Spare capacity] Why can a chokepoint running at full capacity still fail to clear its backlog?
A: If normal arrivals equal capacity, nothing is left over to work down the queue.
Extra: The backlog shrinks only when capacity exceeds new arrivals.

---

Q: [Ch01 / Suez / Backlog clearance] A canal has 120 ships queued, can pass 80 a day, and still receives 70 new ships a day. How long does the queue take to clear?
A: 12 days.
Extra: 120 ÷ (80 − 70); this assumes capacity and arrivals stay constant.

---

Q: [Ch01 / Suez / Chokepoint boundary] What separates a true chokepoint from a route that is merely busy?
A: A chokepoint is shared and has no quick substitute.
Extra: A busy route with a ready alternative can shed traffic when it fails.

---

Q: [Ch01 / Suez / Externalities] A firm has no cargo on the ship blocking a canal. Why might its factory still stop?
A: Its parts can be caught in the resulting queue or crowded ports and arrive after its stock runs out.
Extra: The harm spreads through shared capacity, beyond the stuck cargo.

---

Q: [Ch01 / Detours / Service capacity] A weekly service has a 70-day round trip. A detour makes it 84 days. How many more similar ships keep it weekly?
A: 2 more ships.
Extra: Ships needed rise from 70 ÷ 7 = 10 to 84 ÷ 7 = 12.

---

Q: [Ch01 / Detours / Rounding] A service has a 45-day round trip and sails every 7 days. Why does it need 7 ships rather than 6?
A: Six ships would stretch the average sailing interval to 7.5 days.
Extra: 45 ÷ 7 is about 6.4, and a fraction of a ship means rounding up.

---

Q: [Ch01 / Detours / Fixed fleet] Every ship survives a rerouting and sails at the same speed. Why does weekly shipping space still fall if no ships are added?
A: Each ship takes longer to return, so departures become less frequent.
Extra: Effective capacity depends on turnaround time as well as fleet size.

---

Q: [Ch01 / Detours / Speed trade-off] A carrier sails faster on a longer route to avoid adding ships. What is it paying instead?
A: Higher fuel use.
Extra: Speed shortens the round trip, trading fuel for ships.

---

Q: [Ch01 / Detours / Spillover mechanism] Why can a detour on one trade lane raise freight rates on a lane that never uses the blocked route?
A: The lanes share ships and switching cargo, so pressure in one reaches the other.
Extra: Spillover needs a link between the markets; geography alone does not isolate them.

---

Q: [Ch01 / Detours / Spillover boundary] The same detour hits a market with many idle ships and one with few. Where should spillover be stronger, and why?
A: In the tight market, because it has little spare shipping to absorb the lost capacity.
Extra: Spare ships act as a buffer against rate pressure.

---

Q: [Ch01 / Detours / Model limits] An analyst uses only the detour model to predict a rate rise of exactly 18%. What is wrong with that claim?
A: The model supports the direction of pressure, not the exact size of the change.
Extra: Demand and other disruptions also move rates.

---

Q: [Ch01 / Nokia–Ericsson / Recovery time] Why can a fire that is put out in minutes interrupt supply for months?
A: Damage must be repaired, and new output must then pass through the full production lead time.
Extra: The length of the trigger does not measure the length of the supply gap.

---

Q: [Ch01 / Nokia–Ericsson / Unequal loss] Two customers lose the same supplier on the same day. Why might the one that recognizes the seriousness first lose far less?
A: It can start responding sooner and may claim alternative supply before it is gone.
Extra: Late detection costs time and can also narrow the options.

---

Q: [Ch01 / Nokia–Ericsson / Lag boundary] A supplier fails on day 0, managers grasp that it is serious on day 10, and replacement parts arrive on day 31. What is the response lag?
A: 21 days.
Extra: Days 0–10 are detection lag; response lag starts once decision makers know.

---

Q: [Ch01 / Nokia–Ericsson / Idle time] A line holds 900 parts and uses 150 a day. After a supplier fails, detection takes 4 days and response takes 5. How long is the line idle?
A: 3 days.
Extra: Cover is 6 days against a 9-day wait, assuming no other deliveries arrive.

---

Q: [Ch01 / Nokia–Ericsson / False redundancy] A firm has two suppliers, but both ship through the same canal. Which risk has the second supplier failed to remove?
A: Loss of the shared route.
Extra: Redundancy protects only against failures the two sources do not share.

---

Q: [Ch01 / Nokia–Ericsson / Total cost] Why can the supplier with the lowest unit price be the more expensive choice?
A: Its greater disruption losses may outweigh the purchase savings.
Extra: This depends on the risk and consequences; a low price alone does not prove high risk.

---

Q: [Ch01 / Nokia–Ericsson / Reshoring] A firm moves all production of a part from an overseas plant to one domestic plant. Why might its risk not fall?
A: It still depends on a single site, which can fail for local reasons.
Extra: A shorter distance does not create redundancy, and upstream inputs may still be foreign.

---

Q: [Ch01 / Missing Chip / Capacity reallocation] Why can cancelling a chip order and restoring it soon afterwards cause a long delay?
A: The production slot may go to another customer, putting the new order in a queue.
Extra: Demand can rebound faster than capacity can be won back.

---

Q: [Ch01 / Missing Chip / Stacked lead time] Sequential steps take 12, 4 and 2 weeks. You order today with 6 weeks of stock and nothing else in transit. How long is the gap?
A: 12 weeks.
Extra: The sequential times add to 18 weeks, and the buffer covers only 6.

---

Q: [Ch01 / Missing Chip / Backlog] A chip supplier restores weekly output to exactly the current weekly demand. Why are old orders still waiting?
A: All output goes to current demand, leaving none to reduce the backlog.
Extra: Supply must exceed ongoing need for the backlog to shrink.

---

Q: [Ch01 / Missing Chip / Sub-tier visibility] Two direct suppliers look independent. What should you check before relying on one to back up the other?
A: Whether they depend on the same upstream source.
Extra: A shared sub-tier source can stop both at once.

---

Q: [Ch01 / Missing Chip / Criticality] Why can a very cheap component justify a larger buffer than an expensive one?
A: Its absence may stop more output, or it may take longer to replace.
Extra: Judge criticality by what stops and for how long, not by unit price.

---

Q: [Ch01 / Synthesis / Recovery] A supplier announces that its damaged plant has reopened. What should you estimate before assuming your line is safe?
A: Whether your stock lasts until usable parts actually reach you.
Extra: Reopening ends the trigger, while production, queues and transit can still delay recovery.
