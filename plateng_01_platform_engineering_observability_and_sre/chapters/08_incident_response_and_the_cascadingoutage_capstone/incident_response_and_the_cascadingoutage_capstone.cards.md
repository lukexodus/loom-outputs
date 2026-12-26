---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Incident Roles] During an incident, a responder restarts a service on their own while Operations is testing a config change. Why is this harmful even if the restart is a reasonable idea?
A: The two effects overlap, so neither result can be clearly attributed.
Extra: Unclear attribution leads to more guessing and longer harm, so production changes go through one path.

---

Q: [Ch08 / Commander vs Operations] Who approves a proposed production change, and through whom is it carried out?
A: The incident commander approves it, and Operations carries it out.
Extra: Keeping the overall picture separate from hands-on work lets someone watch for colliding actions.

---

Q: [Ch08 / Mitigate First] A plausible mitigation would reduce harm, but it cannot be undone and its effect if wrong is wide. Does "mitigate first" justify it?
A: No. It is not safe enough to apply on the strength of urgency.
Extra: A safe mitigation is supported by current evidence, reversible, limited if wrong and observable.

---

Q: [Ch08 / Live Log] Why write the expected result before making an incident change?
A: It sets the basis for deciding whether to keep or undo the change.
Extra: Without a prior expectation, almost any later movement can be read as success.

---

Q: [Ch08 / Observation Window] A leak usually takes 20 minutes to kill an instance. Five minutes after a fix, no instance has died. What can you conclude?
A: Very little, because the failure has not had time to reappear.
Extra: Watch for at least as long as the failure takes to show itself.

---

Q: [Ch08 / Mitigated vs Resolved] A temporary rate limit has restored the SLI. Why is the incident mitigated but not yet shown to be resolved?
A: Harm is reduced only while a temporary protection may still be hiding the fault.
Extra: Keep the limit in the live log until it is removed and recovery is verified without it.

---

Q: [Ch08 / Symptom First] An SLO is burning and six dashboards show anomalies. What do you produce before opening detailed views?
A: A one-sentence statement of the user-facing symptom.
Extra: The symptom gives the search a question, whereas the loudest alert may only be a side effect.

---

Q: [Ch08 / Self Time] A request spends 2.0 s in service A, including a 1.9 s sequential call to service B. Where should the search narrow next, and why?
A: To B, because A's self time is only 0.1 s.
Extra: A slow parent span does not show that the parent's own work is slow.

---

Q: [Ch08 / Trace Gaps] A 3 s span has only 0.2 s of child spans, and CPU is low. What do you investigate?
A: What the request was waiting on, using events and resource signals.
Extra: Pools, queues, disks and unmeasured downstream calls can consume time without consuming CPU.

---

Q: [Ch08 / Version Split] Two versions are serving traffic and errors have risen. Why compare them in the same time window?
A: It separates a version difference from changes over time in load or dependencies.
Extra: A before-and-after comparison mixes the deploy with everything else that changed then.

---

Q: [Ch08 / Caller Disagreement] Service B reports low latency, but its callers see slow calls to B. Why not clear B yet?
A: B's measurement may miss time the callers experience, such as queueing before its timer starts.
Extra: A service's own metrics cover only the boundary where they are recorded.

---

Q: [Ch08 / Missing Evidence] A search finds no log of the suspected timeout. What must you check before saying it did not happen?
A: Whether that event would have been recorded and retained.
Extra: Sampling, restarts, expiry or a missing log statement can all produce silence.

---

Q: [Ch08 / Change Correlation] A deploy lands one minute before errors begin. What status does this give the deploy?
A: A suspect that has earned a test.
Extra: A verdict also needs exposure, a path to the symptom and persistence evidence, not just order in time.

---

Q: [Ch08 / Cause vs Effect] A new signal rose with the outage. What path pattern marks it as a dead-end effect rather than a cause?
A: A path leads from the symptom to it, but none leads from it to the symptom.
Extra: Signals that move together can have very different places in the mechanism.

---

Q: [Ch08 / Trigger vs Loop] A bad change is rolled back, but timeouts and retries keep the service overloaded. Why does this not clear the change?
A: It may have triggered a loop that now sustains itself.
Extra: Stopping such an outage can require braking the loop as well as removing the trigger.

---

Q: [Ch08 / Loop vs Leftover Damage] The trigger is gone and a backlog remains. What observation favors leftover damage over a sustaining loop?
A: The backlog steadily drains without new failures replenishing it.
Extra: Persistence alone fits both; a loop keeps creating the conditions for more failure.

---

Q: [Ch08 / Cache Loop] After a cache empties, database calls begin failing. Why can the cache stay empty?
A: Failed database answers cannot refill it, so later requests keep hitting the database.
Extra: The continued database load causes more failed fills, closing the loop.

---

Q: [Ch08 / Escalation Signal] Traffic has tripled with no other evidence. Is this enough to call it an attack?
A: No. Volume alone does not identify intent.
Extra: Escalation rests on cited evidence about permission or accountability.

---

Q: [Ch08 / Green Dashboard] An unauthorized data export returns successfully. Why might the availability SLO stay green?
A: The SLI counts the successful response as a good event.
Extra: Reliability success says nothing about whether the action was permitted.

---

Q: [Ch08 / Evidence Preservation] A pod may hold the only record of suspicious actions, and you plan to restart it. What should you consider first?
A: Capturing the short-lived evidence before the restart destroys it.
Extra: Keep originals unchanged, restrict access and record how the information was collected.

---

Q: [Ch08 / Security Handoff] You suspect unauthorized access but cannot yet explain the attacker's actions. Do you wait to escalate?
A: No. Hand off now with the cited facts and the limits of what you know.
Extra: You still own service restoration; containment decisions and attacker reconstruction belong to security work.

---

Q: [Ch08 / Blameless Narrative] A postmortem says, "The operator carelessly disabled the cache." What explanation should replace the judgment?
A: What the operator saw, did and why the action made sense then.
Extra: That exposes the conditions that could lead another person to make the same choice.

---

Q: [Ch08 / Action Verification] A new postmortem check passes both with and without the proposed fix. What does it establish about the fix?
A: It does not show that the fix works.
Extra: A useful check fails without the safeguard and passes with it under the recreated conditions.

---

Q: [Ch08 / Golden Path] A safeguard is added to the service template. Why might an existing service still be exposed?
A: A template change may reach only services that adopt the new template.
Extra: Existing services may need their own rollout and verification.

---

Q: [Ch08 / Disproof] You propose "pool exhaustion causes the latency." What must accompany this causal arrow besides supporting evidence?
A: An observation that would prove it wrong.
Extra: Looking only for agreeing signals lets the first idea survive untested.

---

Q: [Ch08 / Rollback Verification] The deploy tool says "rollback succeeded," but errors continue. What should you verify before judging the old version ineffective?
A: Which version the serving instances are actually running.
Extra: A successful control-plane action does not by itself show that traffic is using the intended version.

---

Q: [Ch08 / Killed Requests] Instances are being killed, yet latency among completed requests looks healthy. Why is this misleading?
A: Unfinished requests are missing from the measurement.
Extra: Counting only survivors can hide the worst user outcomes.

---

Q: [Ch08 / Recovery Verification] Errors fall while load shedding rejects many users. What conditions are needed to judge recovery?
A: Normal traffic with the temporary protections removed.
Extra: Fewer errors among admitted requests can coexist with continuing user harm.

---

Q: [Ch08 / Memory Cascade] How can slow requests reduce capacity even before offered traffic increases?
A: Unfinished work accumulates memory until instances are killed.
Extra: The remaining instances then take more load, which can slow still more requests.

---

Q: [Ch08 / Rollback Capacity] Rollback restores capacity to 100 req/s, but 80 req/s of users with retries still produces 240 req/s. Is rollback sufficient?
A: No. The remaining load still exceeds capacity.
Extra: Retry reduction or load shedding is needed to bring demand below what the service can handle.

---

Q: [Ch08 / Burn Rate] The SLO target is 99.9% and the bad-event ratio is 2%. What is the burn rate?
A: 20×
Extra: 0.02 ÷ (1 − 0.999) = 20, so a sustained rate would exhaust a 30-day budget in 1.5 days.

---

Q: [Ch08 / Three Views] You know the error ratio and where time goes. Which view identifies the particular affected requests and helps explain why?
A: Events.
Extra: Metrics size the problem and traces locate time, while event context helps test the mechanism.

---

Q: [Ch08 / Canary Limits] A canary passes at light load. Why can the full rollout still fail from pool exhaustion?
A: The canary never created enough demand to expose the limit.
Extra: A canary can reveal only what its load exercises and its measurements observe.

---

Q: [Ch08 / Low CPU] During an outage, CPU is at 15%. What can this reasonably argue against?
A: CPU exhaustion in the measured components.
Extra: It does not show spare capacity, since a pool, queue, disk or dependency may be the constraint.

---

Q: [Ch08 / Unseen Failure] A familiar playbook predicts a database fault, but traces show requests waiting before any database call. What should guide the next step?
A: The trace evidence, not the playbook's assumed cause.
Extra: A playbook speeds up familiar work but cannot establish the mechanism of an unfamiliar failure.

---

Q: [Ch08 / Integrated Plan] Alerts count timeouts as bad, but rollout verification counts only HTTP errors. What should be fixed?
A: Use one definition of good events across both.
Extra: Otherwise a rollout can pass while causing the very failures the alert treats as user harm.
