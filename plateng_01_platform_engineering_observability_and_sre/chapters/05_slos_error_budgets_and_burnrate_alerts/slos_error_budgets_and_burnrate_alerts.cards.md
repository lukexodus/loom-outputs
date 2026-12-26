---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Indicator denominator] Why can adding successful synthetic probes to an SLI hide a real outage?

A: They add good events to the ratio, diluting the failures that users experience.

Extra: An event is valid only if it is a fair test of service to a user.

---

Q: [Ch05 / Latency indicator] During an outage, requests fail in 5 ms and the latency SLI improves. What is wrong with its definition?

A: It counts fast failures as good events. "Good" must mean the user got what they needed, within the time limit.

Extra: Speed has no user value when the operation fails.

---

Q: [Ch05 / Asynchronous work] A job SLI is successful completions ÷ finished jobs. Why can it read 100% while the queue is stuck?

A: Stuck jobs never finish, so they never enter the denominator.

Extra: Count jobs that have become due, and treat those not completed by their deadline as bad.

---

Q: [Ch05 / Measurement point] What failure does an SLI measured only inside a service miss that one measured nearer the user can catch?

A: Requests that never reach the service.

Extra: A broken route or gateway can stop all traffic while the service records no errors.

---

Q: [Ch05 / Cost of nines] Moving a 30-day SLO from 99.9% to 99.99% leaves how much allowed bad time?

A: 4.32 minutes, down from 43.2.

Extra: Each extra nine leaves one tenth of the allowance, so failures must be rarer, shorter or affect fewer users.

---

Q: [Ch05 / Human response] Why does an allowance of about 4 minutes per month change the recovery design, not only the staffing?

A: A person may be unable to notice, diagnose and fix a fault within it, so recovery needs automation.

Extra: One manually handled incident could spend the whole window's budget.

---

Q: [Ch05 / Choosing a target] Users often lose requests to their own unreliable connections. How does this affect the case for a stricter service SLO?

A: It weakens the case, because users notice less benefit from the improvement.

Extra: Choose a target by weighing its cost against the difference users can perceive.

---

Q: [Ch05 / Time vs request budget] Why can two 10-minute total outages spend very different shares of a request-based error budget?

A: They can hit different traffic volumes, so they produce different numbers of bad events.

Extra: "Allowed bad minutes" matches a request budget only when traffic is even.

---

Q: [Ch05 / Series dependencies] A request needs three independent services in series, each 99.9% successful. About what success ratio can the chain achieve from these alone?

A: About 99.7% (0.999³).

Extra: The weakest link is only a ceiling; every other required link lowers the result further.

---

Q: [Ch05 / Redundancy] Two independent copies are each 99% successful, and both sit behind a shared component that is 99.9% successful. What is the combined ratio?

A: About 99.89%: (1 − 0.01²) × 0.999.

Extra: Redundancy multiplies failure ratios, but whatever the copies share remains in series.

---

Q: [Ch05 / Fan-out latency] A page waits for 50 independent calls, each fast 99% of the time. About what share of pages is fast?

A: About 60.5% (0.99⁵⁰).

Extra: A wait-for-all request is slow if any one of its calls is slow.

---

Q: [Ch05 / Dependency double counting] Your measured success ratio already includes requests that failed because the database failed. Why not multiply it by the database's ratio again?

A: That would count the same failures twice.

Extra: Multiply separate contributions, not an end-to-end measurement by one of its own parts.

---

Q: [Ch05 / Error-budget policy] Why agree the budget triggers and actions before an incident?

A: So that the response does not depend on arguing over the rules while under pressure.

Extra: A usable policy also names who carries out each action.

---

Q: [Ch05 / Policy enforcement] The budget is exhausted, yet releases carry on as before with no approval. What is missing?

A: Action on the policy by its named owners.

Extra: A departure should be a recorded, approved and time-limited exception.

---

Q: [Ch05 / Window types] After a large incident, how does budget recovery differ between fixed and rolling windows?

A: A fixed window resets on a date; a rolling window recovers as the old failures age out.

Extra: A rolling window keeps an incident in the ledger for the full window length.

---

Q: [Ch05 / Level vs speed] What does burn rate tell you that "60% of the budget is spent" does not?

A: How fast the budget is being consumed now.

Extra: Alerts judge the speed of spending; policy judges the total spent.

---

Q: [Ch05 / Deriving a threshold] For a 28-day SLO, what burn rate spends 2% of the budget in 1 hour?

A: 13.44 (0.02 × 672 h ÷ 1 h).

Extra: The familiar 14.4 assumes a 30-day window.

---

Q: [Ch05 / Burn rate vs error ratio] A 99.9% SLO shows 2% errors. Is it above a burn-rate threshold of 14.4?

A: Yes. The burn rate is 2% ÷ 0.1% = 20.

Extra: A burn rate is a multiple of the allowed bad ratio, not an error percentage.

---

Q: [Ch05 / Why it did not fire] With a 99.9% SLO and a clean history, errors run at 3% for 20 minutes. Why does a 1-hour, 14.4× condition stay false?

A: The 1-hour burn reaches only 10, because the burn of 30 filled just one third of the window.

Extra: At steady traffic, this fault would have to last 28.8 minutes to cross the threshold.

---

Q: [Ch05 / Long window] In a multiwindow burn-rate rule, what question does the long window answer?

A: Has a meaningful amount of budget actually been spent?

Extra: A short window alone can page on a harmless blip.

---

Q: [Ch05 / Short window] In a multiwindow burn-rate rule, why also require the short window to exceed the same threshold?

A: To confirm that the budget is still burning.

Extra: This lets the alert clear soon after errors stop, while the long window remains high.

---

Q: [Ch05 / Predicting fire time] A rule has a 1-hour long window and a 14.4 threshold. From a clean history, a steady burn of 100 begins. When does it fire?

A: After about 8.6 minutes (60 × 14.4 ÷ 100).

Extra: This assumes steady traffic and ignores evaluation and notification delays.

---

Q: [Ch05 / Predicting clear time] A 14.4× rule has a 5-minute short window. A burn of 100 has filled that window, then errors stop. When does the alert clear?

A: After about 4.3 minutes: 5 × (1 − 14.4 ÷ 100).

Extra: The alert clears when the short-window burn falls below the threshold.

---

Q: [Ch05 / Quiet pager] A burn rate of 0.9 lasts an entire SLO window at steady traffic. Why can the pager stay silent while the budget is nearly gone?

A: The burn stays below the alert thresholds but still spends 90% of the budget.

Extra: Review total budget spent as well as burn alerts.

---

Q: [Ch05 / Diluted subset] Why can every request from one small customer group fail without firing an aggregate burn-rate alert?

A: Successful traffic from everyone else dilutes the group's failures below the threshold.

Extra: An important journey or group may need its own indicator.

---

Q: [Ch05 / Symptom vs cause] Why is high CPU usually a poor reason to page?

A: It is a possible cause, not evidence of user harm.

Extra: CPU can be high while users are fine, and low while their requests fail.

---

Q: [Ch05 / Justified cause page] A disk is approaching a hard limit, user symptoms would appear too late, and a person still has time to act. Page or dashboard?

A: Page, if the system will not fix it and the action would prevent harm.

Extra: This is a justified exception to symptom-based paging.

---

Q: [Ch05 / Actionability] An instance fails, automation reliably replaces it, and users are unaffected. Why should this not page?

A: No person needs to act to change the outcome.

Extra: Non-actionable pages erode attention to real incidents.

---

Q: [Ch05 / Low traffic] A 99.9% service receives 20 requests in an hour and one fails. Why is this a problem for a 14.4× rule?

A: That single failure is a burn of 50, far above the threshold.

Extra: With few events, a ratio needs an evidence floor before it justifies action.

---

Q: [Ch05 / Minimum event count] A 1-hour alert tier requires 500 events, but the service never receives more than 200 per hour. What is the consequence?

A: That tier can never fire, even during a total failure.

Extra: An evidence floor must be checked against real traffic.

---

Q: [Ch05 / Missing data] Why can a ratio-based burn alert miss an outage that stops all recorded events?

A: With no valid events, the ratio has no value to compare with the threshold.

Extra: Represent missing data as its own state and seek positive evidence of health.

---

Q: [Ch05 / Alert replay] A new rule replays with no false pages. What must you still check before accepting it?

A: Whether it missed any incidents labelled as needing a page.

Extra: A rule that never fires has no false pages; a pass also covers only the history replayed.

---

Q: [Ch05 / Replay warm-up] Why does an alert replay need data from before the period being judged?

A: The alert windows must already hold their history when evaluation begins.

Extra: Without warm-up data, early results may differ from what the live rule would have done.

---

Q: [Ch05 / Target vs alert noise] The same 0.5% error ratio is measured against a 99% and then a 99.9% SLO. How does the burn rate change?

A: It rises from 0.5 to 5.

Extra: A stricter target makes identical errors more urgent and can produce more alerts.

---

Q: [Ch05 / Infeasible target] Users need more reliability than the dependency chain can deliver. Why is tuning alerts not a solution?

A: Alerts detect failures but do not raise what the design can achieve.

Extra: Either the design or the promise has to change.

---

Q: [Ch05 / Target above history] The chosen SLO is well above measured performance. What should be settled before enforcing a release freeze against it?

A: A reliability plan or an agreed interim target.

Extra: Otherwise the budget may be exhausted from the start.
