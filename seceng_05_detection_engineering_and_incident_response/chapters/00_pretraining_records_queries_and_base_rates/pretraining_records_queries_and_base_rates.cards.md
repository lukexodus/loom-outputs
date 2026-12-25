---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Log records] A search finds no record of an action. What must you establish before "no record" counts as evidence that the action did not happen?

A: That the event would have been seen, selected, written and delivered to where you searched, and that enough time has passed for it to arrive.

Extra: A break at any link produces the same empty result as a quiet system.

---

Q: [Ch0 / Timestamps] A connection record is stamped `10:05:00Z`. Why can't you yet say that the connection began then?

A: You don't know which moment the reporter stamps. It could be the start, the end or the time the record was written.

Extra: A shared clock makes times comparable but does not say what each time marks.

---

Q: [Ch0 / Named fields] Two components both log a field called `user`. Why might matching on equal values be wrong?

A: Each reporter sets the meaning of its own fields. One may mean the logged-in account and the other the account currently acting.

Extra: Confirm what a field means for each source before comparing across sources.

---

Q: [Ch0 / Program vs process] A running process's program file is deleted from disk. What happens to the process, and why?

A: It can keep running, because the process is a live run that is separate from the stored file.

Extra: A missing file therefore does not show that its code has stopped running.

---

Q: [Ch0 / Process creation] What differs between copying a parent process and loading a new program into an existing process, in terms of PID?

A: Copying creates a new PID. Loading a program keeps the same PID.

Extra: One PID can therefore appear with different programs over its lifetime.

---

Q: [Ch0 / `auid` vs `euid`] A record shows `auid=1000` and `euid=0`. What does this tell you?

A: The login session belongs to account 1000, and the action used root's powers.

Extra: It does not show who was physically in control of that account.

---

Q: [Ch0 / Parent processes] You ask a service manager to start a program. Why won't the new process's parent chain lead back to your shell?

A: The service manager creates the process, so the manager is the parent.

Extra: To find who asked, you need evidence of the request, not only the PPID.

---

Q: [Ch0 / Listener vs caller] One end of a connection uses a known service port and the other a temporary port. What may you conclude about direction?

A: The known-port end is *probably* the listener and the temporary-port end the caller.

Extra: A `listen`, `accept` or `connect` record is stronger evidence, because ports are only conventions.

---

Q: [Ch0 / IP addresses] Why is an IP address seen in last week's log not enough to identify a machine today?

A: Addresses are lent and changed over time, so the same address may now belong to another machine.

Extra: Sharing and relaying can also hide the true origin, even at the time of the event.

---

Q: [Ch0 / Ports] Traffic goes to port 443. What further claim would be unjustified from the port alone?

A: That the traffic is actually HTTPS.

Extra: A program can ignore port conventions.

---

Q: [Ch0 / Principal vs actor] A login to Ana's account succeeds with the correct password. What is established, and what is still open?

A: A credential for Ana's account was accepted. Who presented it is still open.

Extra: A copied credential passes the same test as the owner's use of it.

---

Q: [Ch0 / Credential vs permission] A principal authenticates successfully, but its request to read a file is denied. Why is this not a contradiction?

A: Accepting the credential establishes the principal. A separate permission check decides that action on that resource.

Extra: Record the two outcomes separately in an investigation.

---

Q: [Ch0 / Containment] You shut down a compromised machine that held an access key. Why might the intruder's access continue?

A: A copy of the key can be used from elsewhere.

Extra: Ending the access requires dealing with the credential itself, such as by revoking it.

---

Q: [Ch0 / Parsing] `record["dest_port"]` crashes with `KeyError` partway through a file. What does this most likely indicate?

A: At least one record lacks that field.

Extra: Decide explicitly how your filter treats missing values.

---

Q: [Ch0 / Missing fields] Why can the test `record.get("user") != "root"` keep records that you did not intend to keep?

A: A missing field returns `None`, which is not equal to `"root"`, so the record passes.

Extra: Test that the field exists if the question is about known non-root users.

---

Q: [Ch0 / Silent failures] A filter prints nothing and raises no error. Why shouldn't you report "no matching activity" yet?

A: A misspelled field, a wrong value type or an overly narrow test can also produce empty output.

Extra: Check the filter against a record that you know should match.

---

Q: [Ch0 / Grouping] "What does each host usually connect to?" What is the grouping key, and why?

A: The host, because "each" names the unit that needs its own tally of destinations.

Extra: Pooling all hosts can hide behavior that is unusual for one of them.

---

Q: [Ch0 / Distinct counts] "How many different accounts were tried from each source address?" Why is adding one per record wrong?

A: It counts attempts, not accounts. Group by source address and collect the distinct accounts for each.

Extra: A set ensures that repeated attempts on one account count once.

---

Q: [Ch0 / Rarity] A program ran only once in your data. What does its rarity justify?

A: Reading the underlying record and investigating it. It does not prove an attack.

Extra: Rarity is relative to the lines and time span that you counted.

---

Q: [Ch0 / Join keys] Why join process and network records on `(host, pid)` instead of `pid` alone?

A: Different hosts can use the same PID for unrelated processes.

Extra: PIDs are also reused on one host, so time constraints are still needed.

---

Q: [Ch0 / Join time window] A connection should be matched only to an earlier process start within 60 seconds. What test should the gap pass?

A: With `gap = connection_time - start_time` in seconds, require `0 <= gap <= 60`.

Extra: Testing only the upper limit accepts negative gaps, where the process started after the connection.

---

Q: [Ch0 / Join index] Why should a join index store a list under each key instead of a single record?

A: Several records can share a key, and single assignment keeps only the last one.

Extra: The lost candidates may include the correct match, and no error is raised.

---

Q: [Ch0 / Row multiplication] After a join, the total bytes sent is much higher than in the network log alone. What should you check first?

A: Whether the same network record `id` appears in more than one joined row.

Extra: One-to-many matches repeat values, so summing rows can count them more than once.

---

Q: [Ch0 / FP vs FN] A rule stays silent on a real attack. Which outcome is this, and why?

A: False negative: the rule said "negative", and that answer was wrong.

Extra: The second word gives the rule's output, and the first says whether it was correct.

---

Q: [Ch0 / Precision vs recall] An analyst complains that most alerts waste time. Which measure does this directly describe?

A: Low precision.

Extra: It says nothing by itself about how many attacks the rule missed.

---

Q: [Ch0 / Newly found misses] A later investigation finds attacks that a rule never alerted on. Which measured value must fall, assuming TP was above zero?

A: Recall, because FN increases while TP stays the same.

Extra: Precision is unchanged, since its calculation does not include FN.

---

Q: [Ch0 / Base rates] Of 100,000 events, 0.1% are attacks. Recall is 90% and FPR is 1%. About what is the precision?

A: About 8%: 90 true alerts and 999 false alerts give $90 / 1089$.

Extra: A small FPR applied to a very large benign population can outnumber the true alerts.

---

Q: [Ch0 / Prevalence] A rule moves to an environment where attacks are rarer, with the same recall and FPR. What happens to precision, and why?

A: It falls, because there are fewer true positives relative to false positives.

Extra: Precision depends on the population, so it does not transfer as a fixed property of a rule.

---

Q: [Ch0 / Adding a condition] A second required condition is added to a rule. When does precision improve?

A: When it removes a proportionally larger share of false alerts than of true alerts.

Extra: Recall can only stay equal or fall, since requiring more cannot catch new attacks.

---

Q: [Ch0 / Testing FPR] A rule raises no alert on 1,000 benign events. Why can't you claim that its FPR is zero?

A: A nonzero FPR can easily produce a clean run of that size.

Extra: At 0.1% FPR with independent events, the chance of no false positives is about 37%.
