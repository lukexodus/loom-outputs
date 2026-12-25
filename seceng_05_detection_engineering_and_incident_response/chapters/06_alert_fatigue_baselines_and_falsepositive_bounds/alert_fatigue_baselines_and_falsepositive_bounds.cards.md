---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Daily Budget] Someone says a rule has "only a 0.1% false positive rate." What must you ask before judging the workload?

A: How many benign events it judges per day.

Extra: A rate becomes workload only after multiplying by volume: 0.1% of 2,000,000 is 2,000 alerts.

---

Q: [Ch06 / Daily Budget] A queue receives 10 true alerts per day, plus false alerts from a rule with a 0.01% FPR on 400,000 benign events per day. Capacity is 30 alerts per day. How fast does the backlog grow?

A: By 20 alerts per day (10 + 40 − 30).

Extra: While arrivals stay above capacity, the backlog grows without limit.

---

Q: [Ch06 / Daily Budget] Average daily alerts are below capacity. Why can a single burst still delay detection for days?

A: The burst's backlog drains only through the spare capacity left after normal arrivals.

Extra: With capacity 40, normal arrivals of 30 and an empty queue, a 100-alert day leaves 60 queued, which takes 6 normal days to clear.

---

Q: [Ch06 / Daily Budget] You are about to add a new host group to a live rule. Which budget figure must you recompute first?

A: Expected alerts per day, A.

Extra: A new host group adds events. A change in staffing or triage time instead changes capacity, C.

---

Q: [Ch06 / Unit of Analysis] Why can one set of records need a different FPR when judged per host-day instead of per process event?

A: Changing the unit changes the counts and the prevalence, which changes the required FPR.

Extra: Never carry a rate across units; recount from the records.

---

Q: [Ch06 / False Positive Budget] A rule catches 20 true positives and must reach 25% precision. What is the most false positives it can produce?

A: 60.

Extra: FP_max = TP × (1 − P) / P = 20 × 0.75 / 0.25.

---

Q: [Ch06 / False Positive Budget] The precision target and benign volume stay fixed, but recall halves. What happens to the required FPR?

A: It must also halve.

Extra: Fewer true positives can support proportionally fewer false positives at the same precision.

---

Q: [Ch06 / Precision vs Capacity] A rule meets its 50% precision target with 500 true and 500 false alerts per day. Capacity is 100. Is it operationally acceptable?

A: No. It produces 1,000 alerts, ten times capacity.

Extra: Precision describes the mix of alerts, not how many there are.

---

Q: [Ch06 / Unit of Analysis] Why can the same number of false events yield very different host-day precision?

A: They may pile onto a few host-days or spread across many, changing the number of false host-day verdicts.

Extra: 50 false events on one host-day make one false positive; on 50 otherwise benign host-days they make 50.

---

Q: [Ch06 / First-Seen] When is a first-seen check a useful alternative to a blocklist?

A: When you cannot list the bad values but can record which values each entity has shown before.

Extra: It detects novelty, so maliciousness still needs to be judged.

---

Q: [Ch06 / Baselines] A report says a service account's login source is "first seen." Why must it state the baseline's start and end?

A: "First seen" means new only within the records counted during that window.

Extra: A monthly job can look new if the window was too short to include it.

---

Q: [Ch06 / Baselines] A first-seen rule is silent about an intruder's repeated action. What baseline failure should you check?

A: Whether the activity was already inside the baseline window.

Extra: Being in history does not make an action safe.

---

Q: [Ch06 / Baselines] Why should the records being judged fall outside the window that built the baseline?

A: Otherwise their own values are already counted as previously seen and can hide their novelty.

Extra: Keep the history that defines "normal" separate from the activity under test.

---

Q: [Ch06 / First-Seen] A first-seen rule suddenly alerts across the fleet just after a software release. What is a likely benign explanation to test?

A: The release introduced new values that the baseline has never recorded.

Extra: Also check whether values repeat and whether history is missing; new does not mean malicious or harmless.

---

Q: [Ch06 / Threshold Sweep] With a fixed scoring rule and dataset, which is guaranteed when you tighten the cutoff: non-increasing TP and FP counts, or non-decreasing precision?

A: Non-increasing TP and FP counts.

Extra: Precision can rise or fall, depending on which alerts the tighter cutoff removes.

---

Q: [Ch06 / Threshold Costs] A loose cutoff gives TP 9 and FP 40; a strict one gives TP 7 and FP 5. At what miss cost, relative to a false alert, do the two cost the same?

A: When one miss costs 17.5 false alerts.

Extra: Strict saves 35 false alerts but adds 2 misses; above 17.5, the loose cutoff is cheaper.

---

Q: [Ch06 / Base-Rate Transfer] A rule has 90% recall and 5% FPR. Why is its precision on a balanced test set misleading for traffic with 100 attacks and 10,000 benign items?

A: Precision falls from about 95% to about 15% because benign items now dominate.

Extra: Live traffic yields 90 true and 500 false alerts, even with unchanged recall and FPR.

---

Q: [Ch06 / Threshold Action] Why shouldn't a threshold chosen for paging be reused unchanged for automatic containment?

A: A false containment has a different, often much higher, cost than a false page.

Extra: An operating point is valid only with its action, costs and constraints.

---

Q: [Ch06 / Rule of Three] A rule raises no false alerts on 600 independent, representative benign trials, and production has 20,000 such units per day. What daily false-alert load remains plausible at the 95% bound?

A: Up to about 100 per day.

Extra: The FPR bound is 3/600 = 0.5%; zero observed does not mean zero rate.

---

Q: [Ch06 / Rule of Three] About how many clean trials are needed to support a 95% upper FPR bound of 0.01%?

A: About 30,000.

Extra: Solve 3/n = 0.0001; the trials must be independent and representative, with zero false alerts.

---

Q: [Ch06 / Trial] A benign test has 10,000 records, but the rule cannot evaluate 4,000 because a required field is missing. What n supports the FPR bound?

A: 6,000, if those evaluated trials are independent and representative.

Extra: A record the rule never evaluated gave it no chance to raise a false alert.

---

Q: [Ch06 / Independence] Why is 3/n too optimistic when thousands of clean records are copies from one scheduled job?

A: The copies carry much less information than the same number of independent trials.

Extra: Counting repeated behaviour as separate evidence makes the bound look tighter than it is.

---

Q: [Ch06 / Scope of a Bound] A rule passed a large benign test before a sensor upgrade. Why must its FPR bound be rechecked?

A: The upgraded data may no longer resemble the traffic that was tested.

Extra: State the unit, n, hosts and dates with every bound.

---

Q: [Ch06 / False Positives vs Recall] What does a tight FPR bound from clean benign traffic tell you about attack recall?

A: Nothing.

Extra: A rule that matches nothing raises no false alerts and catches no attacks.

---

Q: [Ch06 / Scoped Exclusion] Why require several facts together in an exclusion instead of excluding a process name alone?

A: It narrows the blind spot to a specific harmless behaviour.

Extra: A single easily faked condition gives an attacker cheap evasion.

---

Q: [Ch06 / Exclusion Boundary] Why can an exact command-line match still exclude malicious behaviour?

A: Settings files or environment variables can change what the program does while its arguments stay identical.

Extra: Matching arguments does not establish that the execution behaves the same.

---

Q: [Ch06 / Missing Context] An exclusion requires a trusted parent process, but the parent record is missing. Should the event be excluded or alerted?

A: Alerted.

Extra: Missing evidence does not satisfy the exclusion.

---

Q: [Ch06 / Grouping] Compare a grouping key that is too coarse with one that is too fine. What goes wrong in each?

A: Too coarse buries attacks among harmless events; too fine creates alert floods.

Extra: The key decides which events share one investigation.

---

Q: [Ch06 / Tuning Validation] A new exclusion cuts alert volume sharply. What must you replay to check that detection survived?

A: The attack and a mutation of it.

Extra: Lower volume measures workload, not detection; the mutation probes dependence on one exact form.

---

Q: [Ch06 / Field Completeness] Of 10,000 records, the rule should judge 1,000, and 800 of those have a usable required field. What is field completeness?

A: 80%.

Extra: The denominator is records the rule should judge, not every record collected.

---

Q: [Ch06 / Completeness Slices] Why can 98% average field completeness hide a complete detection gap?

A: The missing 2% may be all the records from critical hosts.

Extra: Measure completeness on the slice that matters; 0% there means the rule cannot decide there.

---

Q: [Ch06 / Schema Drift] A source update leaves event volume normal and the rule raises no alerts. Why is that not evidence of health?

A: The rule's input fields may have disappeared or changed meaning.

Extra: Check field completeness and values, not just record volume.

---

Q: [Ch06 / More Logs] When does adding a log source improve detection rather than merely add data?

A: When it makes more relevant cases newly and correctly decidable.

Extra: Extra benign records judged at a nonzero FPR also add false alerts.
