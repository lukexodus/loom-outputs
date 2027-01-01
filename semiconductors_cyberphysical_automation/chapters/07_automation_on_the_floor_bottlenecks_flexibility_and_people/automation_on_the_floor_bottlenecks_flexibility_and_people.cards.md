---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Removing robots] A robot handles identical parts well but keeps failing once parts arrive slightly bent or misplaced. Which property of the job changed?
A: Task variability: differences between units now change the motion needed.
Extra: Variability raises the exception rate only when the machine cannot cope with it.

---

Q: [Ch07 / Break-even] A robot costs more up front. Its running cost is $v_r = 0.40$ per unit, a share $e = 0.05$ of units need rescue at $R = 8$ each, and a person costs $c_p = 0.75$ per unit. Does it ever break even?
A: No. Its real unit cost is $0.40 + 0.05 \times 8 = 0.80$, which is above 0.75.
Extra: When $v_r + eR \ge c_p$, more volume never repays the extra one-time cost.

---

Q: [Ch07 / Exception cost] Why can two cells with the same exception rate have very different economics?
A: The cost of each rescue, $R$, can differ, and each unit carries $eR$ on average.
Extra: A rare failure can still dominate cost if fixing and restarting are expensive.

---

Q: [Ch07 / Standardisation] Why can standardising parts and handovers make rigid automation more attractive without changing the robot?
A: It produces fewer exceptions, so less rescue cost is added to each unit.
Extra: Changing the task can be a better fix than buying a more capable machine.

---

Q: [Ch07 / Simulation limits] A simulated gripper never fails, but the real one keeps snagging a floppy cable. The model treats the cable as rigid. Will running more simulations of this model fix it?
A: No. The model omits the physics that causes the failure.
Extra: More runs explore the model's assumptions, not behaviour that is missing from it.

---

Q: [Ch07 / Bottleneck] A vendor doubles the speed of a station that is not the bottleneck. What happens to line output?
A: No extra output.
Extra: The bottleneck still sets how fast finished units can leave.

---

Q: [Ch07 / Release rate] Why does releasing work faster than the bottleneck can process it lengthen waits without raising long-run output?
A: The surplus piles up as work in progress ahead of the bottleneck.
Extra: Releasing a unit earlier does not give the bottleneck more capacity.

---

Q: [Ch07 / Little's law] A steady line holds 600 units and finishes 50 units per hour, with no scrap. What is the average time a unit spends inside?
A: 12 hours, from $T = I / \text{throughput} = 600 / 50$.
Extra: All three quantities must cover the same boundary and the same kind of unit.

---

Q: [Ch07 / Little's law limits] A manager says, "Halve the WIP and the time inside will halve." What condition must hold for this to be true?
A: Throughput must stay the same.
Extra: Little's law links the quantities but does not say which one a change will move.

---

Q: [Ch07 / Series uptime] Five stations in series each have 95% uptime, with independent stops and no buffers. What is the line's uptime?
A: About 77%, from $0.95^5 \approx 0.774$.
Extra: Multiply rather than average, because every station must be up for the line to run.

---

Q: [Ch07 / Shared failure] Three stations in series each have 98% own uptime, and one shared power supply with 99% uptime stops all three at once. With independent failures and no buffers, what is line uptime?
A: About 93.2%, from $0.98^3 \times 0.99$.
Extra: Count the shared failure once, not once for every station it stops.

---

Q: [Ch07 / OEE vs line] A machine reports a high OEE. Why does this not show that the line ships a lot?
A: OEE describes that machine, while line output depends on the bottleneck and on how stops spread.
Extra: OEE is good output divided by ideal output in the machine's planned time.

---

Q: [Ch07 / Buffers] What can a buffer between stations do for output, and what limit can it never pass?
A: It can raise output toward the weakest segment's limit, but never beyond it.
Extra: Buffers are not free, because they add work in progress and waiting.

---

Q: [Ch07 / Bypass] A station is up 90% of the time. During every stop, a manual bypass runs at half speed. What is its effective uptime?
A: 95%, from $0.90 + 0.10 \times 0.5$.
Extra: This holds only if the bypass is actually available and staffed during the stop.

---

Q: [Ch07 / Volume and variety] Option A has USD 20,000 fixed cost, USD 5,000 tooling per design and USD 5 per unit. Option B has USD 100,000, USD 20,000 and USD 2. For 3 designs, above what volume is B cheaper?
A: About 41,667 units.
Extra: One-time costs are 35,000 versus 160,000, and the 125,000 gap is repaid at 3 per unit.

---

Q: [Ch07 / Design count] Why does adding designs push up the crossover volume for an option with a lower unit cost but higher tooling cost per design?
A: Each new design widens the one-time cost gap that unit savings must repay.
Extra: Test more than one design count, since a roadmap's number is only a forecast.

---

Q: [Ch07 / Middle option] The manual-to-flexible crossover is 50,000 units and the flexible-to-dedicated crossover is 30,000. Is there any volume where flexible is cheapest?
A: No. Flexible has a winning range only if $V_1 < V_2$.
Extra: Here $V_1 = 50{,}000$ and $V_2 = 30{,}000$, so the range is empty.

---

Q: [Ch07 / Changeovers] A shift has 480 minutes, the line makes 1 unit per minute, and there are 8 changeovers of 30 minutes. Can it meet a target of 300 units?
A: No. Only 240 production minutes remain, so it makes 240 units.
Extra: A cheaper option is ruled out if it misses the required pace.

---

Q: [Ch07 / Batch size] What is the trade-off when batches are made bigger to reduce the burden of changeovers?
A: Less changeover time per unit, in exchange for more work in progress and waiting.
Extra: The changeover itself is no shorter; its time is spread over more units.

---

Q: [Ch07 / Catch chain] A fault alarm is visible and the operator notices it, but mistakes it for a routine warning. Which link of the catch chain broke?
A: Recognition.
Extra: Having a person present does not ensure the fault is acted on in time.

---

Q: [Ch07 / Skill fade] Why can making faults rarer leave operators worse at handling the ones that remain?
A: They watch passively and practise less, so noticing and diagnosis weaken.
Extra: Automation changes which skills are needed and can make them harder to keep.

---

Q: [Ch07 / Digital twin] Why is a digital twin not an independent check on a controller when both read the same sensor?
A: A bad reading can mislead both at once.
Extra: A second view needs to avoid the shared input or model that could fail.

---

Q: [Ch07 / Backlog recovery] Units arrive at 60 per hour. After a 2-hour outage covered by hand at 40 per hour, the robot returns at 66 per hour. How long to clear the backlog?
A: About 6.7 hours: a 40-unit backlog cleared at 6 units per hour.
Extra: A small recovery margin turns a short outage into a long recovery.

---

Q: [Ch07 / Recovery time] A machine runs 100 minutes on average between faults. Why does uptime fall if recovery grows from 2 to 10 minutes, though the machine is unchanged?
A: Each fault now stops it longer, so uptime drops from about 98% to 91%.
Extra: Ask who was nearby when an uptime figure was measured.

---

Q: [Ch07 / Automation reversal] A team proposes simply deleting an automated step that serves no purpose. Does this count as automation reversal, even though no person takes over?
A: Yes. Reversal includes deleting or simplifying a job, not only returning it to people.
Extra: First ask whether the job is needed at all.

---

Q: [Ch07 / Audit] A pitch says, "Our robot is faster than your workers, so output will rise." What must you find out first?
A: Whether that task is the line's bottleneck.
Extra: Also compare real rates, not the robot's top speed.

---

Q: [Ch07 / Audit] A pitch says, "AI handles the exceptions." What is the decisive follow-up question?
A: "Which exceptions were tested?"
Extra: Untested cases still need a named fallback: hand work or a safe stop.

---

Q: [Ch07 / Judgement] After finding one failed lights-out factory, why is "so this task should stay manual" still not a sound conclusion?
A: Each task must be judged on its own, and some really must be automated.
Extra: A higher automation share is not the goal, and neither is a lower one.
