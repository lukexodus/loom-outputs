---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch08]
status: draft
---

Q: [Ch08 Diagnose / Complaint Intake] A manager says, "The records team is the problem." What should this become before you diagnose anything?
A: A measurable statement: what is piling up or late, how much, where, and since when.
Extra: Naming a team assigns blame but gives no observation you can test.

---

Q: [Ch08 Diagnose / Premature Fixes] A complaint arrives as "We need one more encoder." How should you treat the request?
A: As a hypothesis that encoding capacity is the constraint, with a predicted observation to test it.
Extra: If encoding often waits for work, that counts against the hypothesis.

---

Q: [Ch08 Diagnose / Rival Hypotheses] Why develop a rival explanation before collecting evidence?
A: It helps you choose evidence that can separate the explanations, not merely support your favorite.
Extra: An observation that every hypothesis predicts has little diagnostic value.

---

Q: [Ch08 Diagnose / Measuring Capacity] A checker completed 30 files yesterday. When is it wrong to call 30 per day the checker's capacity?
A: When the checker did not have enough work waiting all day.
Extra: Output from a starved step reflects its supply, not its limit.

---

Q: [Ch08 Diagnose / Backlog Growth] Requests arrive at 50 per day. Sequential steps can process A: 70, B: 45, and C: 60. Where does backlog build, and how fast?
A: Before B, at about 5 requests per day.
Extra: This assumes steady rates, every request needing all three steps, and no rework or abandonment.

---

Q: [Ch08 Diagnose / Loud Spot vs Constraint] Why can the step receiving the most complaints be different from the constraint?
A: Complaints show where pain is noticed, which may be downstream of the step limiting flow.
Extra: Locate the constraint using waiting work, idle time, arrivals and capacity.

---

Q: [Ch08 Diagnose / Release Control] Work is released faster than the bottleneck can finish it. Why does releasing even more fail to raise output?
A: The bottleneck still sets the completion rate, so the extra release becomes unfinished work.
Extra: More work in progress usually means longer flow time.

---

Q: [Ch08 Diagnose / Coupled Loop] How does a self-worsening bottleneck differ from a simple capacity shortage?
A: In the self-worsening case, the backlog itself reduces capacity or creates more work.
Extra: Status follow-ups about late files can consume the time needed to finish those files.

---

Q: [Ch08 Diagnose / Retry Loop] Why can a long wait cause arrivals to rise even when the number of customers has not?
A: Customers retry or follow up, creating extra arrivals from the same original need.
Extra: Count unique requests separately from repeat contacts.

---

Q: [Ch08 Diagnose / Sustaining Loop] Demand spiked, then returned to normal, but the backlog stays high. What structure should you investigate?
A: A feedback loop or lasting capacity loss that now sustains the problem without the original spike.
Extra: A backlog can also remain simply because there is too little spare capacity to drain it.

---

Q: [Ch08 Diagnose / Recovery] A process handles 100 items per day and has a backlog of 50. How much faster does it clear with arrivals of 80 per day than with 95?
A: Four times faster: 2.5 days instead of 10.
Extra: Only spare capacity drains backlog, assuming steady arrival and processing rates.

---

Q: [Ch08 Diagnose / Little's Law Application] A stable process averages 120 unfinished cases and completes 30 per day. What is the average time in the process?
A: About 4 days.
Extra: Little's Law relates long-run averages, so use care when the queue is rapidly growing.

---

Q: [Ch08 Diagnose / Order Swings] Why can reordering based only on stock on hand cause large swings when deliveries are delayed?
A: Stock already on order is ignored, so the same shortage gets ordered for repeatedly.
Extra: The repeated orders later arrive on top of one another and can create excess stock.

---

Q: [Ch08 Diagnose / Delay] You correct an ordering rule today, but excess stock still arrives next week. Why does this alone not prove the fix failed?
A: Orders placed before the change were already in the delay pipeline.
Extra: Judge the fix using orders it could actually affect and a review date that allows for the delay.

---

Q: [Ch08 Diagnose / Parallel Dependencies] Approval needs two independent checks, each on time 80% of the time. What is the chance both are on time?
A: 64%.
Extra: The next step needs both; multiplication is invalid if the two paths are not independent.

---

Q: [Ch08 Diagnose / Late Detection] Why does a defect often cost more when it is detected several steps after it occurs?
A: More work has been built on it and may need to be traced or redone.
Extra: Checking near the source also shortens feedback to whatever caused the defect.

---

Q: [Ch08 Diagnose / Human Error] A clerk selected the wrong document type. What question moves the diagnosis beyond "human error"?
A: "What made this mistake likely, and what let it pass?"
Extra: Similar labels or missing validation are testable design causes.

---

Q: [Ch08 Diagnose / Leverage] Why can a cheap information change outperform an expensive capacity increase?
A: It can change the decision that is creating the problem, while added capacity may only absorb its effects.
Extra: This is not guaranteed; a true capacity shortage may require more capacity.

---

Q: [Ch08 Diagnose / Rule vs Design] Staff are told to reject incomplete forms, or the form is changed so it cannot be submitted incomplete. Which is the design fix?
A: Changing the form to block incomplete submission.
Extra: A rule asks people to act correctly; this design removes that particular route to error, though it cannot ensure entries are accurate.

---

Q: [Ch08 Diagnose / Buffer Boundary] What must be true for adding a buffer to be a sound fix?
A: Its protection against a known risk, in the right form and place, must justify its cost.
Extra: A buffer in the wrong place can add waiting without protecting flow.

---

Q: [Ch08 Diagnose / Verification] A proposed fix aims to reduce turnaround time. What distinguishes its failure line from a guardrail?
A: The failure line says how much turnaround must improve; the guardrail says what else must not worsen.
Extra: Faster processing with a much higher error rate would break the guardrail.

---

Q: [Ch08 Diagnose / Falsifiability] Why set the failure line and review date before applying a fix?
A: To prevent redefining success after seeing the result.
Extra: A baseline is also needed to tell how much the result changed.

---

Q: [Ch08 Diagnose / Moving Constraint] A fix successfully raises the old bottleneck's capacity. What should you check next?
A: Where the system's constraint is now.
Extra: Another step or outside demand may now limit output.

---

Q: [Ch08 Diagnose / Structural Matching] A clinic queue and a software review queue look similar. What shows they share a structure rather than only a symptom?
A: The same causal diagram and fix logic still work after swapping the industry labels.
Extra: Treat the match as a hypothesis until evidence rules out rival structures.

---

Q: [Ch08 Diagnose / Multiple Mechanisms] Your first fix explains most of a backlog, but one recurring delay does not fit. What should you do?
A: Investigate the leftover delay as evidence of a second mechanism or a flawed diagnosis.
Extra: A successful partial fix does not prove that the original explanation was complete.
