---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / Cold Triage] You receive an unfamiliar evidence bundle. Why hash it before exploring it?
A: The hashes give a baseline for showing that the evidence did not change during analysis.
Extra: A matching hash shows integrity since collection of the hash, not that the data was complete or truthful before then.

---

Q: [Ch9 / Cold Triage] A process's outbound connection is timestamped three minutes before the request that apparently triggered it. What do you check first?
A: The clock offset between the two sources.
Extra: Reject or keep the causal link only after both events are on one clock.

---

Q: [Ch9 / Cold Triage] Two log sources agree on an event time but share one clock. Why is this not a check of that time?
A: Both inherit the same clock error, so their agreement is not independent.
Extra: Verify against a separately synchronized source or an event whose time is known.

---

Q: [Ch9 / Cold Triage] Login events drop to exactly zero right after a logging agent upgrade. What do you suspect before concluding that logins stopped?
A: Lost records or a renamed or changed field.
Extra: A query on an old field name can return nothing without raising an error.

---

Q: [Ch9 / Evidence of Absence] When can "no record of X" count as evidence that X did not happen?
A: Only when that source would have recorded X and lost nothing in the period.
Extra: Disabled logging, filtering, and delivery delay each break this condition.

---

Q: [Ch9 / Priority] An older alert shows an active data transfer, and a newer one shows a blocked scan. Which ranks first?
A: The active transfer.
Extra: Priority follows ongoing harm, evidence strength, and reach, not recency.

---

Q: [Ch9 / Priority] A blocklist hit competes with a web server unexpectedly spawning a shell. Which deserves attention first, assuming the hit shows no successful activity?
A: The shell spawn.
Extra: Observed behaviour shows what happened, while a list match only shows a resemblance to something seen elsewhere.

---

Q: [Ch9 / Timeline] A cloud identity's API call was denied. What should you search for next?
A: Earlier calls by that identity that succeeded.
Extra: The denial marks one limit of its access, not the absence of access.

---

Q: [Ch9 / Timeline] An attacker starts calling from a new outside address. Which identifiers should carry your pivot?
A: The access key ID and the instance ID.
Extra: Addresses are cheap to change, while these link activity back to the credential and its source.

---

Q: [Ch9 / Root Cause] What separates an entry point from a root cause?
A: The entry point is where the attacker got in. The root cause is why that attempt worked.
Extra: Closing one entry point can leave the same weakness exposed elsewhere.

---

Q: [Ch9 / Scoping] Why must an unchecked entity be marked "unknown" instead of left off the report?
A: An omitted entity reads as cleared, which hides a gap in the investigation.
Extra: Each unknown should remain visible until evidence assigns it another status.

---

Q: [Ch9 / Grading Claims] A record shows credentials were read on a host, and no database logs exist. How should you grade "the database was breached"?
A: Unknown.
Extra: Credential access shows an opportunity, not its use.

---

Q: [Ch9 / Scoping] Only a few bytes left a compromised host after its cloud keys were read. Why can't you rule out large data theft?
A: The keys may be used from elsewhere to pull data directly, never passing through the host.
Extra: Check the cloud and data service records for that credential.

---

Q: [Ch9 / Dwell Time] Why report dwell time as "at least" a given duration?
A: Undiscovered activity may predate the earliest event you have found.
Extra: The measured span runs from that earliest known event to detection.

---

Q: [Ch9 / Detection Rules] Why is "web server starts a shell that reaches for keys" a more durable detection target than the attacker's IP address?
A: The behaviour is required by this attack path, while the address is easy to replace.
Extra: Durable does not mean unevadable, so the rule memo still states bypasses.

---

Q: [Ch9 / False-Alert Bound] A rule raises zero false alerts in 150 independent, representative host-days. What is the approximate 95% upper limit on its false-alert rate?
A: 2% per host-day (3/150).
Extra: Zero observed does not mean a zero rate.

---

Q: [Ch9 / Alert Volume] A rule's 95% upper false-alert limit is 2% per host-day. What daily volume does that still permit on a comparable 400-host fleet?
A: About 8 false alerts per day.
Extra: This is an upper limit on the expected rate, not a forecast of 8 alerts or a ceiling for every day.

---

Q: [Ch9 / False-Alert Bound] Why can 100 identical hosts tested on one day give less assurance than 100 independent host-days suggests?
A: They share the same conditions, so their outcomes may be correlated.
Extra: A smaller effective sample makes the true uncertainty wider than 3/100.

---

Q: [Ch9 / Tuning] Before excluding a noisy backup process from a rule, what adversarial question must you answer?
A: What could an attacker do while matching the exclusion?
Extra: A broad exclusion by process name can become a ready-made bypass.

---

Q: [Ch9 / Containment] A stolen temporary credential came from a source that is still open. Why is revoking the issued credential alone insufficient?
A: The attacker can obtain a fresh credential from the source.
Extra: Preserve evidence, close the source, then revoke what it issued.

---

Q: [Ch9 / Containment] An attacker used one role to assume a second role, and you revoke only the first role's sessions. What access can remain?
A: The second role's active sessions.
Extra: Trace the whole assumption chain and cut each role's sessions.

---

Q: [Ch9 / Containment] A host is compromised and its cloud credential is still usable elsewhere. Why is terminating the host first a poor move?
A: It destroys memory evidence while leaving the off-host access alive.
Extra: Ask where the attacker's access lives before acting on the machine.

---

Q: [Ch9 / Containment] When can you not trust a host firewall to isolate a compromised machine?
A: When the attacker could have changed it, for example with root access.
Extra: Use a control outside the attacker's reach.

---

Q: [Ch9 / Containment] You tighten a cloud firewall rule during an active transfer. Why must you check the existing connection separately?
A: The change may block new connections without ending established ones.
Extra: Verify that the traffic actually stopped, not only that the rule changed.

---

Q: [Ch9 / Containment] An isolated cloud instance has strict outbound firewall rules. Why might DNS still be a path out?
A: Some provider resolvers are not filtered by those firewall rules.
Extra: In AWS, security groups do not filter traffic to the Amazon-provided resolver, so DNS needs its own control.

---

Q: [Ch9 / Step Verification] You apply a session-revocation policy and the console reports success. What would show that it worked?
A: An old-session request that should now be refused is observed being denied.
Extra: Silence alone proves little if the attacker stopped calling or logs are delayed.

---

Q: [Ch9 / Rollback] Why can a fully reversible containment step still be dangerous to undo?
A: Rolling it back may restore the attacker's access.
Extra: A rollback step should state what it reopens.

---

Q: [Ch9 / Containment Limits] An exposed key is revoked after data has already been copied. What has containment failed to change?
A: The attacker still has the copied data.
Extra: Containment limits further action, so exposure assessment remains necessary.

---

Q: [Ch9 / Solo Run] During containment, you find a scheduled persistence job. What does its next run represent?
A: A deadline for preserving what you need and disabling it safely.
Extra: The run could restore access that earlier steps removed.

---

Q: [Ch9 / Solo Run] Your time box expires before you can determine whether a second host was accessed. What goes in the report?
A: Record the access as unknown.
Extra: Running out of time is not evidence for or against access.

---

Q: [Ch9 / Red Team] Why split "the attacker stole the keys and exfiltrated data" into separate claims before review?
A: Evidence for the key theft could otherwise hide an unsupported exfiltration claim.
Extra: Each claim needs its own grade and record pointer.

---

Q: [Ch9 / Red Team] Your rule passes a replay of the observed intrusion. What does that result leave untested?
A: Variants of the attack that were not replayed.
Extra: Try mutations and report the ones that evade the rule.

---

Q: [Ch9 / Red Team] Why can a report score full marks on your rubric and still miss an attacker foothold?
A: The rubric only measures the checks you listed, not what you never discovered.
Extra: Keep an Unknown list and use a second reviewer when available.
