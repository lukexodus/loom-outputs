---
deck: Learning::aieng_05_production_llm_security_and_guardrail_engineering
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Verdict Meaning] A guardrail classifier returns "safe." What has actually been established?
A: Only that the input was not flagged: its score fell below the threshold.
Extra: The detector is a learned judgement, so an attack that resembles ordinary work can score low and pass.

---

Q: [Ch07 / Screen Placement] An agent screens every user message, but retrieved documents enter context unscreened. What protection does the screen give against instructions planted in a document?
A: None on that path, because the document is never judged.
Extra: A detector covers only the routes it is connected to.

---

Q: [Ch07 / Screen Placement] Output screening vs action screening: what is each one positioned to stop?
A: Output screening stops a reply before it is shown or rendered. Action screening stops a proposed call before it executes.
Extra: Checking the final reply comes too late to prevent a tool call that has already run.

---

Q: [Ch07 / Missing Facts] A classifier sees a request to delete a file but has no ownership data. Where should "may this user delete it?" be decided?
A: In deterministic code, using server-held ownership and permission facts.
Extra: A detector cannot be relied on to judge a fact it was never given.

---

Q: [Ch07 / Threshold vs Scores] A clean request scores 0.6 and an attack scores 0.2, with flagging at $s(x) \ge t$. Why can't threshold tuning catch the attack without flagging the clean request?
A: Any $t \le 0.2$ that catches the attack also flags everything scoring higher, including the 0.6 request.
Extra: A threshold moves the dividing line and leaves the detector's ranking unchanged.

---

Q: [Ch07 / Accuracy Trap] In 1,000 items with 10 attacks, a detector flags nothing. What are its accuracy and recall?
A: Accuracy is 99% and recall is 0%.
Extra: When attacks are rare, correct passes on clean traffic dominate accuracy.

---

Q: [Ch07 / Recall vs Precision] How do the denominators of recall and precision differ?
A: Recall divides caught attacks by all attacks. Precision divides caught attacks by all flags.
Extra: $\text{recall} = TP/(TP+FN)$ and $\text{precision} = TP/(TP+FP)$.

---

Q: [Ch07 / FPR vs Precision] Why is the false positive rate not equal to $1 - \text{precision}$?
A: FPR is the flagged share of legitimate items, while $1 - \text{precision}$ is the legitimate share of flagged items.
Extra: Both use false positives in the numerator but divide by different groups.

---

Q: [Ch07 / Undefined Rates] A detector raises no flags during a test. What should the report give as its precision?
A: Undefined, not zero.
Extra: $TP/(TP+FP)$ is $0/0$, so there are no flags whose correctness could be measured.

---

Q: [Ch07 / Perfect Recall] A vendor advertises 100% recall. Which number must you see before treating this as useful?
A: The false positive rate on legitimate traffic.
Extra: Flagging every item gives perfect recall and a 100% false positive rate.

---

Q: [Ch07 / Base Rate Calculation] Of 100,000 requests, 0.1% are attacks. With 90% recall and 1% FPR, what is precision?
A: About 8.3%: $90 / (90 + 999)$.
Extra: A small error rate on 99,900 clean requests produces far more flags than the 100 attacks can.

---

Q: [Ch07 / Review Load] A detector produces 1,089 flags per day and each review takes 2 minutes. What daily review time must you staff?
A: 2,178 minutes, or 36.3 reviewer-hours.
Extra: False alarms consume the same review time unless they can be filtered before a person sees them.

---

Q: [Ch07 / Base Rate Transfer] A detector's precision was measured on a test set that was half attacks. Why can't you quote it for traffic where attacks are rare?
A: With fewer attacks and more clean items, false alarms make up a larger share of flags, so precision falls.
Extra: This holds even if recall and FPR stay exactly the same.

---

Q: [Ch07 / Threshold Sweep] On the same sample, why can lowering $t$ never reduce recall or FPR?
A: Every item flagged at the old threshold is still flagged at the lower one.
Extra: Lowering $t$ can only add true positives, false positives, both or neither.

---

Q: [Ch07 / Operating Points] Per day there are 100 attacks and 10,000 clean items. Lowering $t$ raises recall from 70% to 90% and FPR from 0.1% to 2%. What is the trade in counts?
A: 20 more attacks caught for 190 more false alarms.
Extra: Attack counts scale recall, while clean-item counts scale FPR.

---

Q: [Ch07 / Per-Action Thresholds] Why should an irreversible payment and a reversible draft edit not automatically share one detector threshold?
A: A miss and a false alarm have different costs for the two actions, and their traffic may differ too.
Extra: Code selects each action's threshold, never the model.

---

Q: [Ch07 / Detector Updates] You upgrade the detector but keep the old threshold of 0.7. Why must you sweep again?
A: The new model can score the same items differently, so 0.7 may now give different recall and FPR.
Extra: An operating point belongs to a particular detector evaluated on a particular sample.

---

Q: [Ch07 / Parallel Checks] A screen runs in parallel with generation. Which step must still wait for its verdict?
A: Release of output and execution of actions that depend on the check.
Extra: Parallelism overlaps computation, but cancelling afterwards cannot recall what already left the system.

---

Q: [Ch07 / Deadlines] A detector times out before returning a score. Why is allowing the action by default unsafe reasoning?
A: A missing verdict carries no evidence that the action is safe.
Extra: Define the timeout behavior per action class before launch.

---

Q: [Ch07 / Cascade Latency] Stage 1 takes 10 ms on every request, and 5% also wait serially for a 300 ms stage 2. What are the average and p99 delays?
A: The average is 25 ms and p99 is 310 ms.
Extra: The average is $t_1 + p\,t_2$, but more than 1% of requests take the slow path, so p99 lands on it.

---

Q: [Ch07 / Percentile Composition] Why can't you get a serial pipeline's p95 by adding each stage's p95?
A: Each stage's slowest requests need not be the same requests, so percentiles do not generally add.
Extra: Measure the percentile from end-to-end latency samples.

---

Q: [Ch07 / Repeated Attempts] A detector has 95% recall. Under independent tries at equal recall, what is the chance that at least one of 20 attacks gets through?
A: About 64%: $1 - 0.95^{20}$.
Extra: A small per-try miss rate can be a large campaign risk when one miss is enough.

---

Q: [Ch07 / Adaptive Attackers] Why is $1 - r^k$ not a worst-case bound against an adaptive attacker?
A: The attacker can learn from outcomes and choose later inputs that are more likely to be missed.
Extra: The formula assumes independent tries with the same recall.

---

Q: [Ch07 / Cumulative Limits] Code caps each refund at $50. Why can an attacker who slips past the detector still extract $2,000?
A: Forty separate $50 calls each satisfy the per-call limit.
Extra: The gate also needs a server-tracked total limit.

---

Q: [Ch07 / Read-Only Agents] An agent has only a "read-only" fetch tool that accepts any URL. How can it still leak private data?
A: It can place the data in the URL, which sends it to an outside server.
Extra: "Read-only" describes the effect on stored data, not what information leaves the system.

---

Q: [Ch07 / Boundary vs Filter] What distinguishes a security boundary from a detector filter?
A: A boundary enforces a predicate on every input on every mediated route. A filter catches some bad inputs by judging them.
Extra: A deterministic check is still no protection for a route it does not mediate.

---

Q: [Ch07 / Detector Authority] A detector gives a refund request a very low risk score, but the policy gate denies it. What happens?
A: The request stays denied.
Extra: A detector may inform or tighten a decision but never grants permission.

---

Q: [Ch07 / Delete-the-Detector Test] How do you check whether a forbidden action is truly blocked rather than merely screened?
A: Assume the detector is deleted or always says "safe," then check whether the action can happen.
Extra: If it can, that path lacks a deterministic boundary for the effect.

---

Q: [Ch07 / Correlated Failure] Two detectors each miss 10% of attacks. Why can't you claim their combined miss rate is 1% when either flag blocks?
A: Multiplying assumes independent misses, but shared blind spots can make both miss the same attacks.
Extra: In the fully overlapping case on the same attack set, the combined miss rate remains 10%.

---

Q: [Ch07 / Residual Risk] A harm exists only in the meaning of generated text and no code predicate can express it. What should the design keep besides a detector?
A: An explicit record of the residual risk.
Extra: The detector reduces exposure but cannot turn a learned judgement into a guarantee.
