---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Wrong Station] Every item passes through cutting (30/h), assembly (12/h) and packing (20/h). Packing is upgraded to 40/h. What is the system capacity in the steady model?
A: Still 12/h.
Extra: Assembly is the smallest-capacity step every item must pass, so packing speed adds nothing.

---

Q: [Ch02 / Wrong Station] Why is a line's capacity set by its minimum step capacity rather than the average?
A: Every item must pass the slowest step, and faster steps cannot do its work for it.
Extra: This assumes a serial line where spare capacity cannot be shifted to the bottleneck.

---

Q: [Ch02 / Wrong Station] A bottleneck's capacity is raised. What must also be true on the demand side for throughput to rise?
A: There must be enough demand or backlog to use the added capacity.
Extra: Capacity is what the system can do, while throughput is what it actually does.

---

Q: [Ch02 / Busy Trap] Why can a station running at full capacity upstream of the bottleneck make the system worse?
A: It releases work faster than the bottleneck can finish it, so WIP and waiting grow without extra output.
Extra: High local utilization can simply be overproduction.

---

Q: [Ch02 / Busy Trap] Throughput stays the same while WIP doubles. What happens to average flow time?
A: It doubles.
Extra: Little's law (WIP = throughput × flow time) applies to long-run averages in a stable system.

---

Q: [Ch02 / Busy Trap] Why does a large pile between a faulty step and its inspection increase the number of defective items?
A: The fault is seen later, so the step makes more bad items before anyone corrects it.
Extra: This applies to a continuing fault, such as a wrong machine setting.

---

Q: [Ch02 / Busy Trap] Pacing: what goes wrong if work is released *below* the bottleneck's capacity while demand is waiting?
A: The bottleneck runs out of work and system output falls.
Extra: Pacing means matching the bottleneck's rate, not starving it to keep piles small.

---

Q: [Ch02 / Busy Trap] A non-bottleneck worker is idle part of each hour. Why is this not automatically waste?
A: Unequal capacities mean some steps must have spare time if they follow the bottleneck's pace.
Extra: Filling that time by making unneeded items adds WIP, though other useful work is fine.

---

Q: [Ch02 / Messy Evidence] The largest pile sits before a step that only processes at 4 p.m. daily. What is the likely reason for the pile?
A: A scheduling rule is holding the work, not necessarily a slow worker.
Extra: Ask whether work is waiting for capacity, permission or a set time.

---

Q: [Ch02 / Messy Evidence] A step has 480 minutes a day and must handle 60 simple jobs (4 min each) and 30 complex jobs (10 min each). What is its load ratio?
A: 540 ÷ 480 = 1.125.
Extra: Above 1, the demand cannot be sustained without unfinished or lost work.

---

Q: [Ch02 / Messy Evidence] Total daily jobs stay constant, yet a new step becomes overloaded. What demand-side change could explain it?
A: A shift in work mix toward jobs that take more time at that step.
Extra: Load depends on both how many jobs arrive and what each requires.

---

Q: [Ch02 / Messy Evidence] Why is "this step is the busiest" weak evidence that it is the constraint?
A: It may be busy overproducing or clearing old work.
Extra: Compare required work with available capacity before naming the constraint.

---

Q: [Ch02 / Messy Evidence] You diagnose step B as the constraint. What should you state alongside the diagnosis so it can be tested?
A: The observation that would prove it wrong.
Extra: For example, B regularly waiting for work despite open demand would count against it.

---

Q: [Ch02 / Theory of Constraints] What separates *exploiting* a constraint from *elevating* it?
A: Exploiting gets more useful work from existing capacity, while elevating adds capacity.
Extra: Elevating usually costs money or staff time.

---

Q: [Ch02 / Theory of Constraints] Upstream staff change their release rate to match the constraint. Which focusing step is this?
A: Subordinate.
Extra: Other steps serve the constraint even if their own utilization falls.

---

Q: [Ch02 / Theory of Constraints] A bottleneck takes 6 minutes per item and loses 30 recoverable minutes per shift. How many extra items could recovering that time produce?
A: 5 items per shift.
Extra: This requires waiting demand, downstream capacity and no recovery through cutting breaks or safety steps.

---

Q: [Ch02 / Theory of Constraints] Capacities are A = 20/h, B = 12/h and C = 15/h, with demand of 25/h. B is elevated to 18/h. What is the new system capacity?
A: 15/h, with C now the limit.
Extra: The gain is 3/h, not B's added 6/h, so identify the constraint again.

---

Q: [Ch02 / Theory of Constraints] Orders are below what every step can handle. Why will buying faster equipment not raise sales output?
A: Demand is the constraint.
Extra: More capacity does not create orders.

---

Q: [Ch02 / Theory of Constraints] Why can a queue form when capacity is only slightly above *average* demand?
A: Arrivals and work times vary, so work temporarily arrives faster than it can be processed.
Extra: A small capacity margin clears these bursts slowly.

---

Q: [Ch02 / Protecting the Bottleneck] A feeder stops for 20 minutes and the bottleneck takes 4 minutes per item. What minimum buffer keeps the bottleneck working through the stop?
A: 5 items.
Extra: This assumes steady times and no other supply during the stop.

---

Q: [Ch02 / Protecting the Bottleneck] A feeder can make 20/h and the bottleneck 15/h. After the 5-item buffer is emptied, how long does rebuilding it take while the bottleneck keeps running?
A: 1 hour.
Extra: Only the feeder's 5/h spare capacity rebuilds the buffer, assuming it has enough input.

---

Q: [Ch02 / Protecting the Bottleneck] How does a *starved* bottleneck differ from a *blocked* one?
A: A starved bottleneck lacks input, while a blocked one has nowhere to send output.
Extra: A buffer before the bottleneck guards against starvation, not blocking.

---

Q: [Ch02 / Protecting the Bottleneck] Where should a quality check go to avoid spending bottleneck time on items that are already defective?
A: Just before the bottleneck, or earlier.
Extra: A check there cannot catch defects created at or after the bottleneck.

---

Q: [Ch02 / Protecting the Bottleneck] Why is scrapping an item after the bottleneck costlier to output than rejecting it before?
A: It has already used scarce bottleneck time that could have made a good item.
Extra: The output is lost when demand is waiting and there is no later slack to recover it.
