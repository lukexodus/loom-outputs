---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch05]
status: draft
---

Q: [Flow Without Waste / Follow One Order] Delivery takes six days, yet staff say the work takes only three hours. What should you trace to find the gap?
A: One order, from start to delivery, recording when it is worked on and when it sits.
Extra: Watching workers shows how busy they are, while following the order shows whether it is moving.

---

Q: [Flow Without Waste / Flow Time] An order's flow time is 40 working hours, with 2 hours of value-adding work and 2 hours of other hands-on work. How long did it wait?
A: 36 hours.
Extra: For sequential steps on one clock, waiting = flow time − all hands-on time.

---

Q: [Flow Without Waste / Flow Efficiency] An order has 40 hours of flow time, 2 hours of value-adding work and 2 hours of other hands-on work. What is its flow efficiency?
A: 5% (2 ÷ 40).
Extra: Other hands-on time is excluded from the numerator because effort alone does not make it value-adding.

---

Q: [Flow Without Waste / Value vs Necessity] A legally required check changes nothing the customer wants. Why not delete it just because it is not value-adding?
A: It may still be necessary.
Extra: "Value-adding" classifies what the customer gets from a step; removal also depends on what would break without it.

---

Q: [Flow Without Waste / Local Speed-Up] A 10-minute step has no capacity queue. Someone proposes halving it in a process with a three-day flow time. How much flow time should you expect to save?
A: About 5 minutes, the time removed directly.
Extra: Larger savings need another mechanism, such as relieving a queue caused by limited capacity.

---

Q: [Flow Without Waste / Local Speed-Up] Why can saving a few minutes per job at an overloaded step cut flow time by much more than a few minutes?
A: The added capacity can also shrink the queue of jobs waiting for that step.
Extra: The direct saving applies to a job's own work, while queue relief removes time spent behind other jobs.

---

Q: [Flow Without Waste / Diagnosing Waits] An order waits two days for a five-minute approval. You have located the longest wait. What do you still need to find?
A: The rule or capacity shortage that lets the order sit there.
Extra: A long wait shows where to investigate, not why it happens.

---

Q: [Flow Without Waste / Lean Waste] A team prints a year's worth of forms although demand is uncertain and a month's supply would cover replenishment. Which waste family is this?
A: Too much or too soon (overproduction and excess inventory).
Extra: Output made before it is needed can sit, become obsolete and delay feedback.

---

Q: [Flow Without Waste / Lean Waste] What distinguishes rework from over-processing?
A: Rework corrects something done wrong; over-processing does more than the customer or the process needs.
Extra: Preventing defects addresses rework, while revisiting requirements addresses over-processing.

---

Q: [Flow Without Waste / Overproduction] Why can producing faster than the bottleneck can absorb make customers wait longer?
A: It builds a pile ahead of the bottleneck that later jobs must wait behind.
Extra: This assumes queued work competes for the bottleneck; the pile also delays feedback on defects.

---

Q: [Flow Without Waste / Defect Travel] Why is it usually better to catch a defect at the step that creates it than several steps later?
A: Less added work has to be undone or repeated.
Extra: Earlier detection also gives faster feedback before more defective items are made.

---

Q: [Flow Without Waste / Protective Capacity] A manager wants to remove all spare capacity as waste. What ability is put at risk after a disruption?
A: The ability to recover quickly from the backlog.
Extra: Only capacity above ongoing demand is available to work the backlog down.

---

Q: [Flow Without Waste / Batch Size] A station takes 2 minutes per item and passes work on only when the whole batch is done. Ignoring changeover, how much sooner does the first item leave if the batch shrinks from 20 to 5?
A: 30 minutes sooner (10 minutes instead of 40).
Extra: The first item no longer waits for as many batch-mates, so feedback also arrives earlier.

---

Q: [Flow Without Waste / Changeover Load] A station has 480 minutes a day, needs 400 minutes of processing for 100 units, and takes 20 minutes per changeover. With one changeover per batch, can it run batches of 20?
A: No. Five changeovers raise the load to 500 minutes.
Extra: Smaller batches spread each changeover over fewer units.

---

Q: [Flow Without Waste / Changeover Reduction] You want smaller batches, but changeovers would overload the station. What should you improve to make them affordable?
A: Shorten the changeover.
Extra: Each reset then consumes less capacity, so more resets fit into the same time.

---

Q: [Flow Without Waste / Pull] How does a pull system decide when to make more, compared with a forecast-driven push schedule?
A: Downstream use signals permission to replenish; a push schedule releases work according to plan.
Extra: A kanban is such a permission signal, which keeps upstream output tied to actual use.

---

Q: [Flow Without Waste / WIP Limit] Why can lowering WIP shorten flow time without reducing output?
A: Removing excess WIP cuts queueing while the bottleneck still has work.
Extra: The condition is that the bottleneck stays fed, since it limits output.

---

Q: [Flow Without Waste / WIP Limit Boundary] After a WIP limit is lowered, the bottleneck often sits idle for lack of work and output falls. What does this indicate?
A: The limit, or the protective buffer within it, is too low.
Extra: Lost bottleneck time reduces the output of the whole process when demand needs that capacity.

---

Q: [Flow Without Waste / Busy Stations] Why can keeping every non-bottleneck station fully busy fail to raise output?
A: The bottleneck still sets the limit, so the extra work piles up as WIP.
Extra: A non-bottleneck sometimes needs to idle to avoid overproducing.

---

Q: [Flow Without Waste / Demand Leveling] How does leveling demand differ from reducing demand?
A: Leveling keeps the total work the same but spreads it more evenly over time.
Extra: Smoother arrivals reduce the peaks that create backlog.

---

Q: [Flow Without Waste / Bunched Arrivals] Why can long queues form even when average capacity exceeds average demand?
A: Bursts create backlog, and capacity left unused in quiet periods cannot be saved for later.
Extra: Backlog from one period carries into the next until spare capacity clears it.

---

Q: [Flow Without Waste / Standard Work] What keeps standard work from being a permanently fixed rulebook?
A: It is the current best-known method and is meant to be improved.
Extra: A shared baseline narrows variation in job times and makes the effect of a change easier to see.

---

Q: [Flow Without Waste / Pooled Queue] Three equally capable clerks each have a separate line. What queue change would usually cut average waiting?
A: One shared line feeding whichever clerk becomes free.
Extra: This prevents a clerk from idling while customers wait in another line.

---

Q: [Flow Without Waste / Pooling Boundary] When should you doubt that merging separate queues will deliver the usual pooling benefit?
A: When the servers cannot handle each other's jobs well.
Extra: Pooling relies on any free server being able to take the next job.

---

Q: [Flow Without Waste / Capacity Boundary] Demand consistently exceeds capacity. Why will smoothing arrivals alone not stop the queue from growing?
A: More work still enters over time than the process can finish.
Extra: Add capacity or reduce the workload; variability reduction cannot close a sustained capacity shortfall.

---

Q: [Flow Without Waste / Buffers] A team proposes a larger buffer to absorb frequent disruptions. What should it check first?
A: Whether the variability is self-made and can be reduced at its source.
Extra: A buffer can protect flow, but an oversized one can also hide the problem.

---

Q: [Flow Without Waste / Human Error] An incident review concludes that an operator entered the wrong value. What question should come next?
A: What in the work allowed or encouraged that error?
Extra: Changing the conditions can prevent recurrence by the same or another operator.
