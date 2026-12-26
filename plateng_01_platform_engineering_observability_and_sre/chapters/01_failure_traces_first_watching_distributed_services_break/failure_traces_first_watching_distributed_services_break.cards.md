---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Running vs Succeeding] Every process in a checkout path is up, yet users cannot buy. Why is this not a contradiction?
A: Running does not mean replying correctly and in time.
Extra: A live process can return errors, wrong results, or replies that arrive after the caller has left.

---

Q: [Ch1 / Reliability vs Security] What separates a reliability fault from a security incident?
A: A reliability fault fails legitimate users; a security incident is a violation of the rules of access or use.
Extra: Either can occur without the other, and one event can also be both.

---

Q: [Ch1 / Dependencies] A recommendation call fails during checkout, but checkout is designed to proceed without it. Should the request fail?
A: No. The dependency is optional.
Extra: This holds only if the caller handles the failure and stops waiting soon enough to stay within its own deadline.

---

Q: [Ch1 / Timeout Budget] Three sequential calls take 200 ms each, each under its 300 ms limit, but the outer timeout is 500 ms. What does the user see?
A: A timeout error.
Extra: Sequential waits add to 600 ms, so passing every inner limit does not guarantee meeting the outer one.

---

Q: [Ch1 / Unknown Outcome] A payment call times out at the caller. Why is "the payment failed" an unsafe conclusion?
A: The callee may still finish the work after the caller stops waiting.
Extra: The outcome is unknown to the caller, so a blind retry can repeat the effect unless the operation is safe to repeat.

---

Q: [Ch1 / Request vs Attempt] 100 checkout requests produce 260 sends to the payment service. What is the amplification?
A: 2.6
Extra: Amplification is attempts sent divided by requests wanted, so count distinct requests separately from `sent` lines.

---

Q: [Ch1 / Retry Storm] Why can retries turn a temporary slowdown into a sustained overload?
A: Timeouts create retries, which lengthen the line and cause more timeouts.
Extra: The loop can outlast its trigger when waits exceed the timeout and $N\lambda \ge \mu$ ($N$ attempts per request, $\lambda$ arrival rate, $\mu$ completion rate).

---

Q: [Ch1 / Cancellation] Why does a timeout without cancellation worsen an overloaded service?
A: The service keeps spending capacity on work whose caller has stopped waiting.
Extra: The retry then competes with the abandoned attempt it was meant to replace.

---

Q: [Ch1 / Layered Retries] Three nested layers each allow 3 total attempts, and the deepest dependency always fails. How many attempts can one request cause there?
A: 27
Extra: Limits multiply across layers ($3 \times 3 \times 3$); they do not add.

---

Q: [Ch1 / Retry Boundary] When are retries likely to help rather than harm?
A: When failures are rare and random, and there is spare capacity.
Extra: Under overload, each retry adds to the load that is causing the failures.

---

Q: [Ch1 / Stampede] A popular cache entry expires. Requests arrive at 200 per second and a refill takes 0.5 s. About how many backend queries result without refill sharing?
A: About 100.
Extra: Every request arriving during the refill window misses, giving roughly $R \times W$ queries, assuming the slowdown does not stretch $W$.

---

Q: [Ch1 / Shared Refill] How does sharing one refill protect the backend when a hot entry expires?
A: One request fetches the value while the other misses wait for or reuse that result.
Extra: It collapses duplicate work for one key; it does not by itself spread expiries across many keys.

---

Q: [Ch1 / Synchronized Clients] A service recovers and every waiting client returns at once. What property of their retries should change?
A: Their timing: spread the arrivals.
Extra: Independent clients become synchronized by a shared moment, and the combined burst can knock the service down again.

---

Q: [Ch1 / Average vs Peak] Average database load is well within capacity. Why can an expiry still overload it?
A: The database must survive the short burst, and an average hides that burst.
Extra: Capacity that is idle before or after the spike cannot serve queries arriving during it.

---

Q: [Ch1 / OOM Loop] Why can a freshly restarted worker be OOM-killed for the same reason as its predecessor?
A: The unacknowledged work or incoming traffic that filled memory is delivered again.
Extra: A restart clears process memory, not the external source of the load.

---

Q: [Ch1 / Bounded Intake] A worker accepts jobs faster than it finishes them. How does a cap on held work prevent this from filling memory?
A: Excess jobs wait outside the process.
Extra: Memory is bounded only if per-job size is also bounded, and the external backlog can still grow.

---

Q: [Ch1 / OOM vs Leak] An instance is OOM-killed once during a traffic burst. Why is this insufficient to diagnose a memory leak?
A: Legitimately held work can also exceed the memory limit.
Extra: Ask what is filling the memory and whether it is released as work completes.

---

Q: [Ch1 / Canary Dilution] A canary takes 5% of traffic with a 40% error rate; the old version has 1%. What is the overall error rate?
A: 2.95%
Extra: $E = f e_{\text{new}} + (1-f)e_{\text{old}}$, so a small $f$ can hide severe harm from an alert on $E$.

---

Q: [Ch1 / Canary Comparison] What comparison exposes a bad canary that the overall error rate hides?
A: Error counts and request counts per version over the same minutes.
Extra: Matching the window separates a version difference from a change that affected both versions over time.

---

Q: [Ch1 / Readiness] A new instance passes readiness but fails every discount-code checkout. How can both be true?
A: The readiness check did not exercise that code path.
Extra: Passing means only that the check passed, so the instance stays in traffic.

---

Q: [Ch1 / Rollback Safety] A release removes a database field that the old version still reads. Why is rolling back the code now unsafe?
A: The old code returns to a schema that lacks data it needs.
Extra: Run the contract step only after no running or rollback-target version depends on the old shape.

---

Q: [Ch1 / Span Boundaries] A receiver starts its timer after a request leaves its queue. Where does queue time appear in the receiver's span?
A: Nowhere.
Extra: The caller's longer duration may include it, leaving a gap between the two measurements.

---

Q: [Ch1 / Unaccounted Gap] A caller records 900 ms and the receiver records 150 ms. What does the 750 ms difference establish?
A: That time was spent outside the receiver's timer, not where or why.
Extra: List candidates such as queueing or network delay, then time a smaller piece.

---

Q: [Ch1 / Silent Failure] Code catches an error and discards it. Why is an empty error log not evidence of success?
A: It shows only that no error line was written.
Extra: Verify the job's result and elapsed time, since both can be wrong without an error record.

---

Q: [Ch1 / Missing Span] A process is killed midway through an operation. Why might the trace contain no record of that operation?
A: A span is usually written when the operation ends, which never happened.
Extra: Look for parent spans, start logs, and restart events around the gap.

---

Q: [Ch1 / Timeline Construction] When reconstructing an incident, why tag log lines before sorting the merged set?
A: Each line keeps its origin after the sources are interleaved.
Extra: A sorted line with unknown origin cannot reliably support a causal link.

---

Q: [Ch1 / Ordering] Two services log events a few milliseconds apart. Why may the printed order be false?
A: Their clocks may differ.
Extra: Ties can also be ordered by the merge script rather than by what happened.

---

Q: [Ch1 / Timing vs Causation] A deployment appears just before errors begin. What status should it have in the timeline?
A: Candidate trigger.
Extra: Look for evidence linking the change to the failure, and mark that link shown or inferred.

---

Q: [Ch1 / Trigger vs Amplifier] A brief database slowdown ends, but client retries keep the database overloaded. Which is now sustaining the incident?
A: The retry amplifier.
Extra: Removing the trigger does not break a loop that can feed itself.

---

Q: [Ch1 / First Error] The first logged failure is a gateway timeout. What question should drive the next step backward?
A: What made the downstream work take longer than the gateway would wait?
Extra: The first report shows where the problem was noticed, not necessarily where it began.

---

Q: [Ch1 / Disconfirmation] Why name a disconfirming observation before searching the logs?
A: It fixes what result would count against the hypothesis before the evidence can bend the test.
Extra: A matching symptom permits a hypothesis; surviving one test leaves it provisional.

---

Q: [Ch1 / Absence of Evidence] When does "not found in the logs" count against a hypothesis?
A: When the logs would have recorded the event and the search would have matched it.
Extra: Missing sources, killed processes, or a wrong search pattern make absence uninformative.

---

Q: [Ch1 / Log Matching] A retry counter drops to zero after a log message is reworded. What should be suspected first?
A: The exact-phrase match stopped matching.
Extra: A silent measurement failure can look identical to the behavior disappearing.

---

Q: [Ch1 / Liveness] Why can restarting instances that fail liveness checks worsen an overload?
A: Each restart removes capacity and shifts load onto the remaining instances.
Extra: A slow but working instance can fail the check, so check failure alone does not show that restarting will help.
