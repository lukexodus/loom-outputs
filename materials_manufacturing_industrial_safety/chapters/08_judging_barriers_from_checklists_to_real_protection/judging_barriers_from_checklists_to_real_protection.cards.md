---
deck: Learning::materials_manufacturing_industrial_safety
tags: [weave, ch08]
status: draft
---

Q: [Safeguard Strength / Elimination vs Engineering] A plant can fit a high-integrity interlock around a toxic intermediate, or change the chemistry so the intermediate is never made. Why does the second sit higher?

A: It removes the hazard, while the interlock leaves it present and must keep working.

Extra: The ranking assumes the new chemistry does not bring in a comparable hazard of its own.

---

Q: [Inherently Safer Design / Minimize vs Moderate] A site stores the same amount of a gas, but refrigerated instead of under high pressure. Is this "minimize" or "moderate"?

A: Moderate: the material is held under less hazardous conditions, and the quantity is unchanged.

Extra: Minimize reduces how much is there to be released.

---

Q: [Safeguard Strength / Passive vs Active] Why does a containment wall usually have fewer ways to fail on demand than a sensor-driven shutoff valve?

A: The wall works by being there, while the valve system must detect, signal and move.

Extra: Passive is not failure-proof: a cracked wall or an open drain valve defeats it.

---

Q: [Safeguard Strength / Active vs Procedural] A high-level trip closes a feed valve automatically. A high-level alarm asks an operator to close it. What extra things must go right for the alarm version?

A: A person must notice, understand and act correctly in the time available.

Extra: More requirements at the moment of need mean more ways to fail.

---

Q: [Safeguard Strength / Failure Mechanism] A bracket cracked from weld fatigue. The proposed fix is a higher-strength plate with the same weld detail. Why may the failure recur?

A: The weld still governs fatigue life, and a stronger plate does not remove that weakness.

Extra: A material change is only a strong fix if it acts on the mechanism that caused the failure.

---

Q: [Manufacturing Choice / Printing vs Molding] Why does unit cost fall much further with volume for injection molding than for 3D printing?

A: Molding spreads a large tooling cost over many parts, while much of printing's cost repeats for every part.

Extra: Printing's variable cost per part sets a floor that volume does not remove.

---

Q: [Independence / Meaning] What two conditions should you test before calling a safeguard independent in a given scenario?

A: Its failure is not linked to another safeguard's failure, and the initiating trouble does not disable it.

Extra: Separate boxes on a diagram do not show either condition.

---

Q: [Independence / Calculation] Two independent safeguards each fail on demand with probability 0.1. What is the chance both fail?

A: 0.01.

Extra: Multiplication is justified only if no shared cause or dependence links the two failures.

---

Q: [Common Cause / Redundancy Floor] Why can adding more identical sensors stop improving protection?

A: A shared cause can defeat all of them at once, however many there are.

Extra: If that cause occurs on 2% of demands, joint failure cannot fall below 0.02 by adding copies.

---

Q: [Common Cause / Transfer] A pump and its "standby" pump sit side by side in the same flood-prone pit. What makes the standby doubtful against flooding?

A: One flood can disable both.

Extra: The standby may still be independent against other threats, such as a single motor failure.

---

Q: [Common Cause / Maintenance] Two different transmitters are calibrated by the same technician with the same reference gauge. How can both become wrong together?

A: A faulty reference or a repeated calibration mistake shifts both.

Extra: Different hardware does not remove shared people, procedures or tools.

---

Q: [Dormant Faults / Why Hidden] Why can a stuck relief valve go unnoticed through months of normal production?

A: Normal operation never asks it to open, so the fault produces no symptom.

Extra: A proof test or a real demand is what reveals this kind of fault.

---

Q: [Proof Testing / Completeness] A trip test confirms that the control-room signal changes but never moves the valve. What has it failed to show?

A: That the safeguard can actually stop the flow.

Extra: Test the whole function, then restore it and confirm the restoration.

---

Q: [Proof Testing / Test Interval] A safeguard has a dangerous undetected failure rate of 0.02 per year. About what is its average unavailability if the test interval goes from 1 year to 3 years?

A: It rises from about 0.01 to about 0.03.

Extra: Uses λT/2, which assumes small λT, a test that finds the fault and full restoration.

---

Q: [Bow-Tie / Preventive vs Mitigating] A gas detector starts a water deluge after a flammable release. With "loss of containment" as the top event, which side is it on?

A: The mitigating side.

Extra: It may prevent ignition or escalation, but the release has already happened.

---

Q: [Bow-Tie / Top Event] Why can the same safeguard sit on different sides in two bow-ties of one plant?

A: Its placement depends on which top event each diagram chooses.

Extra: Ignition control mitigates a "release" top event but can prevent a "fire" top event.

---

Q: [Bow-Tie / Threat Paths] A vessel has a sound high-pressure trip. Why does this say nothing about protection against corrosion perforation?

A: The trip does not act on the corrosion path.

Extra: Give each threat path its own barriers, unless one truly acts on several.

---

Q: [Bow-Tie / Barrier vs Non-Barrier] Why is a "stay alert" poster not counted as a barrier?

A: It cannot by itself detect, stop or limit anything on a threat path.

Extra: A barrier needs a defined function that can be checked.

---

Q: [Inspection / Detectability] Visual inspection is assigned to catch cracking beneath a coating. Why is this barrier illusory?

A: The method cannot see the damage it is meant to find.

Extra: Inspection also needs a detectable flaw smaller than the critical one, with time left to act.

---

Q: [Compliance / vs Barrier Health] A detector's monthly checklist is complete, but the detector is bypassed. Which is satisfied: compliance with the form, or barrier health?

A: Only compliance with the form.

Extra: Barrier health asks whether the safeguard can do its job when called on.

---

Q: [Leading Indicators / vs Injury Rate] Why is "overdue proof tests on critical safeguards" more useful than a low injury rate for judging major-accident protection?

A: It can show protection decaying before any harm occurs.

Extra: Frequent minor injuries and rare major accidents can have quite different causes.

---

Q: [Field Verification / Evidence] A supervisor signs that a fire damper is "OK". What question tests whether this is evidence of protection?

A: What did someone actually see the damper do, and when?

Extra: Recording the as-found condition keeps a fault from vanishing when it is quietly fixed before testing.

---

Q: [Normalization of Deviance / Mechanism] A seal shows unexpected damage on several successful missions. Why is that success weak evidence that the damage is acceptable?

A: Without an understood mechanism and limits, success does not show what margin remains under other conditions.

Extra: Repeated survival can quietly widen what a team calls "normal."

---

Q: [Challenger / Cold Seal] Why did low temperature threaten the O-ring's ability to seal a moving joint?

A: Cold rubber recovers more slowly, so it may fail to follow the opening gap.

Extra: The backup seal shared the cold condition, so it was not fully independent.

---

Q: [Stop-Work / Burden of Proof] An engineer cannot prove that an untested condition is dangerous. What should the go/no-go question be instead?

A: Can the team show that proceeding is safe under this condition?

Extra: Demanding proof of danger lets unclear evidence default to proceeding.

---

Q: [Accident Audit / Operator Error] A report ends with "operator opened the wrong valve." What should you ask next?

A: Which conditions made the error likely, and which barriers should have prevented or contained it?

Extra: A systemic cause survives a change of crew.

---

Q: [Accident Audit / Weak Actions] A report lists six actions: retraining, reminders, discipline and new forms. Why does the number six not show a strong response?

A: All six can leave the physical or design gap open.

Extra: Judge each action by what it changes about the hazard or the failure path.

---

Q: [Accident Audit / Temporary Change] A bypass is labelled "temporary." Which two controls stop the label from hiding a permanent unreviewed risk?

A: A competent review before use and a defined expiry.

Extra: These form one gate, and extending the bypass should require a fresh review.

---

Q: [Material Selection / Screen vs Cost] A cheaper alloy fails a required toughness limit but wins on total price. How should it be ranked?

A: It should not be ranked; it is screened out.

Extra: Cost compares only options that pass the must-meet limits.

---

Q: [Capstone / Below Yield] A shaft breaks although its calculated nominal stress was well below yield. Why is the case not closed?

A: Repeated loading at a stress concentration can grow a fatigue crack below yield.

Extra: Also check peaks, existing cracks, temperature and environment.

---

Q: [Capstone / Strength vs Cracking] Why should switching to a stronger steel grade trigger a fresh check in a hydrogen-bearing environment?

A: Higher-strength steels are generally more susceptible to hydrogen-assisted cracking.

Extra: Actual susceptibility depends on the alloy, heat treatment, stress and environment.

---

Q: [Capstone / Tolerance Chain] Every part in an assembly meets its drawing, yet some assemblies jam. What should you examine?

A: How the variations add along the whole dimension chain.

Extra: Check the drawing limits themselves, and whether each process stays capable and centred.

---

Q: [Capstone / Trigger vs Root Cause] A spark ignites vapor from a long-leaking seal. Why is "the spark" an incomplete explanation?

A: It explains the final ignition but not why fuel was there or why the barriers failed.

Extra: Trace back through the leak, its detection and the decision to keep operating.

---

Q: [Capstone / Confidence] One link in your causal chain is essential but only weakly supported. How confident can the overall verdict be?

A: No more confident than that weak link allows.

Extra: Name the evidence that would confirm or overturn it.

---

Q: [Capstone / Action Under Uncertainty] The failure cause is unconfirmed, but similar equipment is still running. What should the verdict include besides the open questions?

A: A proportionate interim protective action.

Extra: Waiting for a certain diagnosis leaves people exposed, and interim measures should preserve evidence where safe.
