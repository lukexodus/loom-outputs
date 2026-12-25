---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Blocklists] An attacker appends one byte to their malware and it still runs. Why does your hash blocklist miss it?

A: The file's bytes changed, so its hash changed, and blocklist matching needs exact equality.

Extra: The behavior can stay identical while the indicator rotates.

---

Q: [Ch5 / Blocklists] An attacker moves to a new server IP but keeps the same domain. Which match survives: the IP or the domain?

A: The domain match.

Extra: It survives only where the domain is recorded and mapped, such as in DNS or SNI fields.

---

Q: [Ch5 / Blocklists] Why does making a blocklist much bigger not make it durable against indicator rotation?

A: It still contains only values that have already been seen.

Extra: A freshly generated value is absent however long the list is.

---

Q: [Ch5 / Containment] You isolate a compromised host, but the attacker already copied an access token from it. What must containment also do?

A: Revoke or invalidate the token and any sessions derived from it.

Extra: Issued credentials can remain valid away from the host that leaked them.

---

Q: [Ch5 / Pyramid of Pain] What does a higher position on the Pyramid of Pain say about an indicator?

A: Changing it while still reaching the goal generally costs the attacker more.

Extra: It says nothing certain about precision, which you have to count.

---

Q: [Ch5 / Pyramid of Pain] A hash has already rotated. Why can it still be worth searching for?

A: Intact historical logs may show which hosts saw the old value.

Extra: Low-level indicators are weak for lasting prevention but useful for scoping an incident.

---

Q: [Ch5 / Base rates] A day has 1,000,000 events, 10 of them malicious. A rule catches all 10 and has a 0.1% false positive rate. What is its approximate precision?

A: About 1%: 10 true alerts against about 1,000 false ones.

Extra: When attacks are rare, benign volume turns a small error rate into most of the queue.

---

Q: [Ch5 / Behavioral invariants] Why is "the attacker must do this" incomplete without naming a goal and a range of methods?

A: A step is required only relative to those; changing either may make it avoidable.

Extra: A behavioral invariant is a scoped claim, not a universal one.

---

Q: [Ch5 / Required-step analysis] A web-shell rule watches for the web server starting a shell. What kind of route avoids it?

A: Doing the work inside the server process, such as reading files with the language's own functions.

Extra: The child process is required for some goals and methods, not all.

---

Q: [Ch5 / Generalization] What is the usual cost of broadening a rule from one tool to the behavior shared by many tools?

A: More benign matches and often more state to keep.

Extra: Broader coverage is worthwhile only if the alert volume remains workable.

---

Q: [Ch5 / Generalization] A behavior rule is noisy. How can you reduce false matches without collecting any more events?

A: Join the existing events using better linking information.

Extra: For example, a process lineage relates two actions more tightly than a shared host does.

---

Q: [Ch5 / Sensor limits] Your chosen behavior is truly required, but no sensor records it. What detection does it give you?

A: None.

Extra: A rule can only judge data that reaches it in usable form.

---

Q: [Ch5 / Rule logic] A rule's selection is true, the first exclusion block is false and the second is true. Does it alert?

A: No. Any one true exclusion block suppresses the alert.

Extra: Separate exclusion blocks are OR, while conditions inside a block are AND.

---

Q: [Ch5 / Rule logic] Why is an accidentally empty exclusion block dangerous?

A: It is true for every record, so it suppresses every alert.

Extra: An AND over zero conditions has no condition that can fail.

---

Q: [Ch5 / Exclusions] You exclude domains ending in `example-cdn.com`. How could an attacker exploit this suffix test?

A: Register a lookalike such as `evilexample-cdn.com`.

Extra: Match exact names or dot boundaries, and remember that provider subdomains may still be attacker-controlled.

---

Q: [Ch5 / Exclusions] What should you write down before excluding activity from a rule?

A: The legitimate activity being excluded, with evidence that it is legitimate.

Extra: A noisy match alone does not show that it is safe.

---

Q: [Ch5 / Rule results] A required field is missing. Why is reporting `NO_MATCH` misleading?

A: `NO_MATCH` implies the data was judged and did not match, but no such judgment was possible.

Extra: Even a real `NO_MATCH` does not mean the host is safe.

---

Q: [Ch5 / Sequence rules] Two suspicious events occur close together on one host. Why is that not yet a sequence detection?

A: Nothing establishes that they belong to the same activity in the required order.

Extra: A sequence needs a link, an order and a window.

---

Q: [Ch5 / Event time] Why should a sequence rule order steps by event time rather than arrival time?

A: Delivery delays can reorder records after the actions happened.

Extra: Event clocks can also disagree across sources, so allow for skew.

---

Q: [Ch5 / Stored state] Why keep "descends from a service" as stored state instead of a timed step in a sequence?

A: The service may have started long before the detection window.

Extra: Ancestry is lasting context, not an event that has to happen recently.

---

Q: [Ch5 / Detection testing] A new rule fires on the attack sample. What has this not tested?

A: Whether it stays quiet on legitimate activity.

Extra: One alert case also says little about other attack variants.

---

Q: [Ch5 / Detection testing] Why can a rule that never matches pass every quiet case?

A: Quiet cases expect no alert, which is exactly what it always produces.

Extra: A suite needs alert cases as well as quiet cases.

---

Q: [Ch5 / Condition coverage] How can you tell that a test suite actually exercises a particular condition?

A: At least one case changes its result if that condition is removed or broken.

Extra: Running a condition is weaker than showing that an outcome depends on it.

---

Q: [Ch5 / Regression cases] You find a missed attack. What should you do before editing the rule?

A: Save the captured records as a new test case.

Extra: The case reproduces the miss and guards against its return.

---

Q: [Ch5 / Rollout] All tests pass. Why deploy to shadow before paging?

A: Tests cover saved cases, while shadow shows what the rule matches on live data.

Extra: Promotion from shadow is itself a reviewed change.

---

Q: [Ch5 / Shadow mode] A shadow rule produces zero matches. What is its observed precision?

A: Undefined, because there are no matches to divide by.

Extra: Check that the feed is working before reading anything into the silence.

---

Q: [Ch5 / Evasion mutations] When does a changed attack sample count as a successful evasion?

A: When it avoids the rule and still achieves the attacker's goal.

Extra: A mutation that breaks the attack proves nothing about evasion.

---

Q: [Ch5 / Process ancestry] Why can a double fork defeat a rule based on `ppid`?

A: The intermediate process exits and the grandchild is reparented.

Extra: Creation records preserve ancestry that the current parent no longer shows.

---

Q: [Ch5 / Encoded commands] An attacker encodes a shell command. What telemetry may still reveal the activity?

A: Later `execve` records for the programs the decoded command starts.

Extra: Shell builtins create no new `execve` record.

---

Q: [Ch5 / Windows] A rule alerts on 5 events within 10 minutes. Roughly how far apart must evenly spaced events be to evade it?

A: More than 2.5 minutes apart.

Extra: Five events span four intervals; a 60-minute window only moves the limit to 15 minutes.

---

Q: [Ch5 / Group splitting] A rule counts actions per identity. How can an attacker evade it without slowing down?

A: Split the actions across several identities so each stays below the threshold.

Extra: This works only if the attacker can use those identities and nothing links them.

---

Q: [Ch5 / Residual risk] Your hardened rule passes every attack, mutant and benign replay. What should you still state?

A: The known ways it can still be evaded or be blind, for its goal, procedure and sensor.

Extra: Passing tests show behavior on those cases, not that evasion is impossible.
