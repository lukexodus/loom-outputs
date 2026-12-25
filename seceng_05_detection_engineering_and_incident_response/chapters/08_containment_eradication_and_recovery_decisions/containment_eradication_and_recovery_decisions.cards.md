---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Declaring an Incident] An activity log shows a policy violation that nobody can explain. Why declare before the cause is known?
A: Declaration starts coordinated work, with one named lead and a severity, which is what's needed to find the cause without fragmented effort.

Extra: Severity follows what the records show and is revised as they change.

---

Q: [Ch8 / Response Phases] During recovery, you find the attacker reached a second account. What happens to the phase you are in?
A: Return to analysis for the new finding, then revise severity and the containment plan.

Extra: Phases group activities by purpose. They loop and are not a one-way checklist.

---

Q: [Ch8 / Volatile Evidence] A malicious process is running from a deleted program file. Why capture it before killing it?
A: While a process still holds the deleted file, you can recover it through `/proc`. When the last holder exits, that route is gone.

Extra: Exit also destroys the process's memory, handles and `/proc` entry.

---

Q: [Ch8 / Volatile Evidence] Event logs vs a memory capture: what can the memory capture give you that the logs cannot?
A: Machine state that was never recorded as an event, such as contents held only in memory.

Extra: A complete event log is still not a picture of the machine.

---

Q: [Ch8 / Evidence Integrity] A memory image still matches its recorded hash. What has that established?
A: The file has not changed since it was hashed.

Extra: It says nothing about whether the capture was complete or truthful. Record the hash separately from the file.

---

Q: [Ch8 / Volatile Evidence] You have just captured evidence onto the suspect host's own disk. What makes it safer to rely on?
A: Copy it off that disk, hash it, and record the hash somewhere separate.

Extra: Evidence left on a suspect system can be altered or lost with that system.

---

Q: [Ch8 / Host Containment] A process is actively damaging local files. Why is network isolation alone insufficient?
A: Isolation cuts communication, but local execution continues. Suspend to stop it while keeping its state.

Extra: Suspension pauses execution. Termination loses in-memory state.

---

Q: [Ch8 / Host Containment] You suspect an implant will react to losing network contact. What comes first, isolation or suspension?
A: Suspension, then isolation.

Extra: A paused implant cannot respond to the loss of contact.

---

Q: [Ch8 / Host Containment] Why is a network block enforced outside the host stronger than a firewall rule set on the compromised host?
A: Software on the host cannot edit a rule enforced outside it.

Extra: Still verify it, since old connections or unfiltered provider paths may survive.

---

Q: [Ch8 / Host Containment] An isolated host stops producing new records. What must you check before reading that as "activity stopped"?
A: That the collector path is still allowed and ingestion has caught up.

Extra: Isolation without a collector exception cuts off your own evidence stream.

---

Q: [Ch8 / Disk Snapshot] A responder says, "I snapshotted the disk, so the host is contained." What is wrong?
A: A snapshot preserves one volume at one moment and stops nothing.

Extra: Processes and connections carry on, and the snapshot does not capture memory.

---

Q: [Ch8 / Cloud Credentials] An attacker used an `AKIA` key to create role sessions. You deactivate the key. What remains to be done?
A: Trace every session it created, including chained role sessions, and put an issue-time deny on the identities behind them.

Extra: Deactivating a key does not end the sessions it created.

---

Q: [Ch8 / Cloud Credentials] A stolen `ASIA` credential came from `GetSessionToken`. Where does the issue-time deny go?
A: On the IAM user who obtained it.

Extra: The same applies to `GetFederationToken`. For role-derived credentials, the deny goes on the role.

---

Q: [Ch8 / Issue-Time Deny] A deny covers sessions issued before time $T$. A healthy application and an attacker both hold such sessions. Who is affected?
A: Both. Sessions dated after $T$ are unaffected, whoever holds them.

Extra: Healthy servers may need a forced credential refresh.

---

Q: [Ch8 / Cloud Credentials] An attacker controls a server that has a role. Why revoke with a cutoff later than the moment you cut off the server?
A: A still-connected attacker can obtain fresh credentials dated after an earlier cutoff.

Extra: Close the source first, so the cutoff covers everything it issued.

---

Q: [Ch8 / Cloud Credentials] Credentials were copied from a server, which you then terminate. Does that contain the copy?
A: No. The copy works independently of the server, so it must be revoked at the identity side.

Extra: Terminating first also destroys evidence held on the server.

---

Q: [Ch8 / Containment Sequencing] An attacker controls identity M, which can create new access keys, and also holds key K made by M. Why is revoking only K first unsafe?
A: M can make a replacement. Close M before K, or close both together.

Extra: Order by which foothold **can** create which, even if it has not yet done so.

---

Q: [Ch8 / Coordinated Cutover] When do you prepare several actions and execute them in one burst?
A: When footholds depend on each other, so closing them one by one would let the survivors restore access.

Extra: The cutover covers only known footholds, so state the gaps.

---

Q: [Ch8 / Watch or Act] An attacker is still active and a teammate proposes watching longer. What makes waiting defensible?
A: It should answer a question that changes the plan, while harm stays limited and you can see the activity.

Extra: Set a tripwire that forces action and a stop time before you start watching.

---

Q: [Ch8 / Business Impact] You estimated containment cost using spare capacity that has since disappeared. What should you do with the decision?
A: Re-estimate the impact and check whether the logged change trigger now calls for a different action.

Extra: An estimate is only as good as its stated inputs.

---

Q: [Ch8 / Reversibility] "The action is reversible, so it is the safe choice." What does this miss?
A: A reversible action still costs something and may let permanent harm continue.

Extra: Compare how you get back with what is lost for good while you wait.

---

Q: [Ch8 / Decision Log] Why record rejected options and change triggers at the time of a containment decision?
A: They show what was known and what new evidence should reopen the choice.

Extra: A reconstruction written later is shaped by knowing the outcome.

---

Q: [Ch8 / Eradication] You delete the identity that created a malicious scheduled function. Why is eradication incomplete?
A: The function is a persisting change of its own and needs its own removal action.

Extra: Deleting a creator does not undo what it created.

---

Q: [Ch8 / Rebuild vs Clean] An attacker had root on a host. Why rebuild from known-good sources instead of removing the files you found?
A: Root allows unrecorded changes, so removing known artifacts cannot show the host is clean.

Extra: The rebuild source must be one the attacker could not alter, and the original weakness must be fixed.

---

Q: [Ch8 / Secret Rotation] A new database password is deployed, but the old one still works. Is rotation complete?
A: No. The copied secret keeps its power until the old value stops working.

Extra: Also keep the new value away from compromised systems.

---

Q: [Ch8 / Rotation Scope] A controlled identity could read a secret, but no read record exists. Do you rotate it?
A: Yes. It is in scope because the identity could read it.

Extra: An observed read raises priority. A missing record alone does not remove the secret from scope.

---

Q: [Ch8 / Recovery] Customers are being served normally again. Why does that not show the incident is over?
A: Service restoration shows that the service works, not that the attacker is gone.

Extra: Exit needs evidence against stated claims, from sensors proven able to see, over a set window.

---

Q: [Ch8 / Exit Criteria] A re-entry alert has stayed silent for the whole window. What must be shown before the silence counts?
A: That the sensor was tested and was receiving usable data throughout.

Extra: A blind period restarts the window for whatever was unobserved, and a quiet window never proves absence.

---

Q: [Ch8 / Re-entry Monitoring] Why watch for attacker behavior as well as known indicators after eradication?
A: A returning attacker can change addresses or names while still doing the same kind of thing.

Extra: Cover every foothold type. A confirmed re-entry sends you back to containment.

---

Q: [Ch8 / Post-Incident Review] A review concludes, "The analyst should have been more careful." How would a blameless review improve this?
A: Find the system conditions that allowed the outcome, then assign an owned action with a test.

Extra: The test is what shows that the fix works.

---

Q: [Ch8 / Lessons into Detection] During review, the record needed for a new rule turns out to arrive too late. What is the follow-up?
A: Raise a data requirement to fix delivery before treating the rule as tested coverage.

Extra: The same applies when records are absent or incomplete.

---

Q: [Ch8 / Rule Replay] A tightened rule raises zero false alerts across 300 independent, representative benign cases. What can you claim at 95% confidence?
A: The false-alert rate per case is below about 1%, not that it is zero.

Extra: With zero events in $n$ trials, the approximate upper bound is $3/n$.
