---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Graceful Shutdown] An instance has stopped accepting new connections after being told to terminate, but the router still lists it as ready. What ordering error occurred?
A: It closed before becoming not ready. Withdraw readiness first, then close.
Extra: Requests routed during the propagation delay would otherwise hit a closed door.

---

Q: [Ch7 / Graceful Shutdown] Routing removal takes 8 s, the drain deadline is 25 s and the grace period is 30 s. What can go wrong?
A: The process can be killed with work still in flight, because 8 + 25 = 33 s exceeds 30 s.
Extra: Routing delay plus drain deadline must be less than the grace period.

---

Q: [Ch7 / Health Checks] Why should a draining instance fail readiness but keep passing liveness?
A: It should receive no new traffic, but it must not be restarted while finishing its work.
Extra: Readiness controls routing, while liveness failure asks for a restart.

---

Q: [Ch7 / Rolling Updates] A rolling update shuts down every instance cleanly, yet old instances fail on records written by new ones. What did clean shutdown not protect against?
A: Version skew between releases that run at the same time.
Extra: Before release, check that the old version can read what the new one writes.

---

Q: [Ch7 / Blue-Green vs Canary] A severe bug appears just after release. How does the limit on harm differ between blue-green and canary?
A: Blue-green limits how long everyone is exposed. Canary also limits what share of traffic is exposed.
Extra: Blue-green's short duration depends on someone or something switching back promptly.

---

Q: [Ch7 / Canary Share] Why can shrinking a canary from 10% to 1% make a fault harder to catch?
A: The canary gets fewer requests and failures, so evidence builds more slowly.
Extra: A smaller share reduces harm per second but can delay the verdict.

---

Q: [Ch7 / Feature Flags] A team ships new checkout code to production with its flag off. Has the feature been deployed, released or both?
A: Deployed but not released.
Extra: Deployment puts code in place; release gives users its behaviour.

---

Q: [Ch7 / Rollback Limits] A flag is switched off after the new code sent incorrect invoices. What remains to be done?
A: Separately repair the data and side effects already produced.
Extra: Reverting routing or behaviour does not undo past writes or sent messages.

---

Q: [Ch7 / Live Baseline] Canary errors are higher than yesterday's. What comparison should you make before blaming the release?
A: Compare it with the old version over the same window on comparable requests.
Extra: A historical baseline mixes your change with traffic, dependency and environment changes.

---

Q: [Ch7 / Aggregation] Instance A has 1 error in 10 requests and instance B has 9 in 990. What is the version's error ratio?
A: 10 / 1,000 = 1%.
Extra: Sum counts before dividing; averaging the two ratios gives a misleading 5.45%.

---

Q: [Ch7 / Latency Judgement] Why should canary latency be judged on successful requests, with errors judged separately over all requests?
A: Fast failures can make a broken version look faster.
Extra: A good latency result must not offset a failed error check.

---

Q: [Ch7 / Live Baseline] Canary and baseline both fail 8% of requests against a 1% limit. Why is a passing relative comparison not enough?
A: It only shows the canary is not measurably worse; the service is still unhealthy.
Extra: Check the baseline's own health and whether both sides degraded.

---

Q: [Ch7 / Rollback Gates] The canary is burning budget past the abort line, but the old version is burning just as fast. Why not treat this as proof against the release?
A: A shared cause is likely, so rolling back may not help.
Extra: The rollback condition also requires v2 to be much worse than v1; do not promote meanwhile.

---

Q: [Ch7 / Rollback Gates] Why require both a long and a short burn-rate window to exceed the abort line?
A: The long window shows the damage is significant; the short window shows it is still happening.
Extra: This reduces rollbacks triggered by brief spikes or already-ended faults.

---

Q: [Ch7 / Missing Telemetry] Why is `errors or 0` dangerous in a canary gate?
A: It turns unknown data into apparent health.
Extra: Promotion needs positive evidence, and a missing measurement provides none.

---

Q: [Ch7 / Missing Telemetry] A canary was sent 5,000 requests but its telemetry reports only 600. What should the controller do first?
A: Halt the rollout, then roll back if the gap persists.
Extra: The missing requests may be the ones that crashed or timed out.

---

Q: [Ch7 / Partial Evidence] Why may partial canary data justify a rollback but not a promotion?
A: Observed severe harm is evidence of a problem; the unseen data prevents establishing health.
Extra: Partial data can convict but cannot clear.

---

Q: [Ch7 / Exposure] A service receives 200 requests/s, the canary takes 5% and traffic is removed after 120 s. How many requests were exposed?
A: 200 × 0.05 × 120 = 1,200 requests.
Extra: Exposed is not the same as failed; multiply by the failure ratio to estimate failures.

---

Q: [Ch7 / Automated Rollback] Why should human approval not sit between a met abort condition and rollback?
A: Waiting extends exposure and spends more error budget.
Extra: Automate only within the rollback safety window, where reverting is known to be safe.

---

Q: [Ch7 / SLO Gates] A team tightens its SLO target. Which parts of its canary gate must be recalculated?
A: The abort line and the minimum request count.
Extra: Both depend on the error budget that the target defines.

---

Q: [Ch7 / Message Evolution] A new message format is being introduced. Which side must be upgraded first?
A: Consumers, before any producer sends the new format.
Extra: Every consumer that could run, including a rollback version, must be able to read it.

---

Q: [Ch7 / Schema Migration] Why should backfill wait until all writers are dual writing?
A: An old-only writer could change rows after they were copied, leaving the new shape stale or incomplete.
Extra: Verify the backfilled data before switching readers.

---

Q: [Ch7 / Rollback Window] A release stops writing the old column after readers move to the new one. Why can rolling back the code now be unsafe?
A: The old version may read missing or stale values from the old column.
Extra: Stopping old writes can close the window before the column is ever deleted.

---

Q: [Ch7 / Shared State] Why can a 5% canary's bad writes affect far more than 5% of users?
A: Other users and versions can read the shared rows or consume the messages.
Extra: Traffic share does not bound damage that escapes into shared state.

---

Q: [Ch7 / Message Compatibility] A queue is empty. Why might consumer support for the old format still be needed?
A: Replayed or set-aside failed messages may still use it.
Extra: Judge compatibility by everything that could arrive, not only current queue depth.

---

Q: [Ch7 / Reconciliation] An operator hand-edits a replica count and it soon reverts. Why?
A: The reconciler restores the value in the declaration.
Extra: For a lasting change, edit the declared desired state.

---

Q: [Ch7 / Reconciliation] Instances crash because of a bad declared setting. Why will replacing them not fix it?
A: Each replacement receives the same bad value.
Extra: Reconciliation enforces the declaration, not the service's SLO.

---

Q: [Ch7 / Config Rollout] Why can readiness gating fail to contain a bad value that running instances read live?
A: The value reaches existing instances without any replacement to gate.
Extra: Canary the config, label metrics by config version and define an abort rule.

---

Q: [Ch7 / Toil] An engineer performs the same automatable certificate renewal for every new service, leaving nothing improved. What kind of work is this?
A: Toil.
Extra: Faster ticket handling does not remove work that grows with the number of services.

---

Q: [Ch7 / Safe Defaults] A setting is essential, but only the owning team can know its correct value. How should the golden path handle it?
A: Require the team to provide it.
Extra: Enable universal answers automatically; give service-dependent settings a starting value.

---

Q: [Ch7 / Escape Hatch] A service needs one setting outside the golden path. Why prefer a scoped exception over copying and freezing the whole template?
A: The service keeps receiving shared fixes for everything else.
Extra: The exception needs a reason, owner and expiry.

---

Q: [Ch7 / Golden Paths] Why should a shared template change be rolled out gradually?
A: One mistake can otherwise spread to every service that adopts it.
Extra: Sharing multiplies defects as well as fixes.

---

Q: [Ch7 / Controller Data] A controller counts successful data from the 5% step when judging the 25% step. Why is this unsafe?
A: Old success can hide a fault that appears under the new exposure.
Extra: Each verdict should use only data from the current step.

---

Q: [Ch7 / Rollback Verification] The rollback command returns OK. What must the controller verify before recording success?
A: That traffic is actually going to the intended version.
Extra: Accepting a command does not prove the resulting state.

---

Q: [Ch7 / Controller Testing] A controller passes every test against fake metrics and a fake router. What still needs rehearsal?
A: The wiring to the real telemetry and traffic controls.
Extra: Fakes test decision logic, not queries, permissions or integrations.

---

Q: [Ch7 / Rollout Limits] A version passes a 30-minute rollout, then runs out of memory two days later. Why does this not contradict the pass?
A: The verdict covered only the behaviour observed during the rollout.
Extra: Slow failures such as leaks need continued monitoring after promotion.
