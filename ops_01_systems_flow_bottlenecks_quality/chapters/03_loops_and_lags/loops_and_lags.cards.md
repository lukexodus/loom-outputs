---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch03]
status: draft
---

Q: [Loops and Lags / Signed links] More rain leads to less outdoor work getting done. Is this a + link or a − link, and what decides it?
A: A − link, because the effect moves in the opposite direction to its cause.
Extra: The sign describes direction, not whether the result is good. Judge it with other factors held equal.

---

Q: [Loops and Lags / Loop type] How do you test whether a loop is reinforcing or balancing?
A: Nudge one variable and trace the effect all the way around. If it returns in the same direction, the loop is reinforcing. If it returns in the opposite direction, it is balancing.
Extra: As a check on your tracing, an even number of − links (including zero) means reinforcing and an odd number means balancing.

---

Q: [Loops and Lags / Reinforcing is not "good"] A team's falling morale raises turnover, which lowers morale further. Why is this a reinforcing loop even though everything is getting worse?
A: The initial drop in morale comes back as a further drop, so the change is amplified in its original direction.
Extra: "Reinforcing" refers to amplification, which can drive growth or decline.

---

Q: [Loops and Lags / Rushing loop] Why can rushing to clear a backlog make the backlog bigger?
A: Rushing raises failed checks, and failed work returns to the pile, which invites still more rushing.
Extra: The symptom feeds its own cause, so treating the failures as isolated human errors misses the loop.

---

Q: [Loops and Lags / Competing loops] A growing pile triggers both rushing (which adds rework) and overtime (which passes more jobs). What determines whether the pile grows or shrinks?
A: The relative strength of the two loops.
Extra: The presence of a balancing loop does not guarantee control. It must outweigh the reinforcing loop and any incoming work.

---

Q: [Loops and Lags / Human error] An investigation concludes "the operator entered the wrong code." What loop-based questions should come next?
A: What conditions shaped the error, and where did its effects go, including back into those conditions?
Extra: If an error adds workload or time pressure, it can make the next error more likely.

---

Q: [Loops and Lags / Overshoot mechanism] Why does feedback delay cause a corrective action to overshoot?
A: The information still shows a gap that earlier actions have not yet closed, so you correct the same gap again.
Extra: The extra corrections arrive later and carry the system past its target.

---

Q: [Loops and Lags / Reaction strength] In a slow-responding shower, why can turning the tap harder make you settle later?
A: Each larger correction is made before the earlier one is felt, which widens the overshoot and the following swings.
Extra: A gentler reaction reduces swings, but one that is too gentle makes progress needlessly slow.

---

Q: [Loops and Lags / Gentle vs faster feedback] You want to correct firmly without large swings. What should you change first: reaction strength or feedback delay?
A: Shorten the feedback delay, so firmer reactions can be used safely.
Extra: If the delay cannot be shortened, soften the reaction and allow time for earlier changes to show.

---

Q: [Loops and Lags / Pipeline check] A manager is still short-staffed two weeks after approving new hires who take eight weeks to become productive. What should she ask before approving more?
A: "What have we already changed that has not shown up yet?"
Extra: Hires in the pipeline count against the gap. Ignoring them risks overstaffing later.

---

Q: [Loops and Lags / Source of swings] Orders from customers are steady, yet inventory keeps swinging. What loop mechanism should you test for?
A: Delayed correction: restocking decisions that react to old information or ignore stock already on order.
Extra: A system can create its own oscillation without any swing in demand.

---

Q: [Loops and Lags / Retry amplification] A service receives 50 real requests per minute but processes 150 attempts for them. What is the retry amplification $a$, and what does it measure?
A: $a = 3$: the number of attempts per real piece of work.
Extra: Attempt count is not useful output, since repeated work can consume capacity without serving anyone new.

---

Q: [Loops and Lags / Collapse loop] How do timeouts and retries turn a long queue into a self-feeding one?
A: Waits exceed the timeout, so people resend work that is still queued, and the repeats lengthen the wait further.
Extra: Throughput is lost when the duplicates still get processed.

---

Q: [Loops and Lags / Trap condition] A desk can handle 100 jobs per hour, 70 new jobs arrive per hour, and each now generates 2 attempts. Why can it stay stuck after a surge ends?
A: Attempts arrive at 140 per hour, above capacity 100, even though new work (70) is below capacity.
Extra: This is $\lambda < C < \lambda \times a$. The trap persists while waits stay long enough to sustain that retry level.

---

Q: [Loops and Lags / Collapse vs ordinary overload] What distinguishes congestion collapse from simply being very busy?
A: In collapse, the system is fully busy but produces little useful output, and the condition feeds itself.
Extra: Utilisation alone cannot tell them apart. Check how much completed work is still wanted and not a repeat.

---

Q: [Loops and Lags / Admission limit] Why can turning some requests away increase the number of people actually served?
A: It keeps waits below the timeout, so capacity goes to useful work instead of duplicates and abandoned requests.
Extra: Rejection must be cheap and immediate, or it consumes capacity or leaves people waiting long enough to retry.

---

Q: [Loops and Lags / Queue cap] A desk completes 4 jobs per minute and people retry after 15 minutes. What is a starting estimate for the cap on waiting work?
A: About $4 \times 15 = 60$ jobs ($C \times$ timeout).
Extra: This is near the tipping level, where the last person waits about the full timeout, so leave some headroom.

---

Q: [Loops and Lags / Reading curves] Two lines are both rising. What feature helps separate a reinforcing loop from a balancing loop approaching a higher goal?
A: Step sizes: growing steps suggest reinforcement, while shrinking steps suggest balancing toward a level.
Extra: Direction alone identifies neither, and curve shape is a clue rather than proof.

---

Q: [Loops and Lags / Levelling off] A defect rate has stopped improving and is flattening at 6%, while the target is 2%. What should you investigate?
A: What the balancing process is actually steering toward, and why that effective goal or limit sits near 6%.
Extra: A stable line shows the system is settling, not that it is settling where you want.

---

Q: [Loops and Lags / Estimating lag] Temperature crosses its goal at 10:04 and keeps rising until 10:07. What is the approximate feedback lag, and why?
A: About 3 minutes: the time from the goal crossing to the turning point, when the correction for that crossing takes effect.
Extra: Do not use the full swing period, which spans several lags.

---

Q: [Loops and Lags / Turning points] Sales turn downward the day after a new manager starts. Why is it risky to blame the manager if the line has been oscillating?
A: The turn may be the delayed effect of an earlier correction, not of the latest event.
Extra: Look back over the system's response time for actions that could have caused the turn.

---

Q: [Loops and Lags / Falsifiability] You diagnose a growing backlog as a rushing loop. What observation would count against this?
A: Failed checks and returned work staying flat while the backlog grows.
Extra: Each proposed link predicts a movement you can check. A diagnosis that fits every possible observation explains nothing.
