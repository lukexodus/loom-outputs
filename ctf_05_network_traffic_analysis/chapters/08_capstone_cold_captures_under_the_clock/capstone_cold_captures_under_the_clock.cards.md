---
deck: Learning::ctf_05_network_traffic_analysis
tags: [weave, ch08]
status: draft
---

[Ch08 / Signature-to-technique table]  
Q: What are the three links in each row of the decision table?
A: Signature (observable fact) → first test (cheapest discriminating check) → exit (chapter or re-triage).
Extra: Starting from an observable fact keeps you from picking a technique by hunch.

---

[Ch08 / Signature-to-technique table]  
Q: Two branches both fit the signature. Which do you test first, and why?
A: The cheaper test.
Extra: A cheap test can close a branch fast, so the expensive branch may never be needed.

---

[Ch08 / Signature-to-technique table]  
Q: Why does a cheap test with zero hits count as progress rather than a wasted step?
A: It closes that branch.
Extra: The search space shrinks without any expensive work.

---

[Ch08 / Signature-to-technique table]  
Q: You find no matching signature in the table. What do you do?
A: Rerun the three triage tables.
Extra: No signature means the triage picture is incomplete, so don't force a technique onto it.

---

[Ch08 / Signature-to-technique table]  
Q: Decision tree vs top-to-bottom checklist: which describes the technique list, and what goes wrong if you treat it the other way?
A: It is a decision tree; run as a checklist, it makes you spend clock time on branches no signature supports.
Extra: Signatures select which branch you enter, and you don't visit every branch.

---

[Ch08 / Signature-to-technique table]  
Q: Which holds up under the clock: a table you re-read, or one you rebuild from your own logs? Why?
A: The rebuilt one.
Extra: Re-reading is storage. Rebuilding from your own logs is retrieval, and it exposes weak entries.

---

[Ch08 / Cold drill A: stream-based extraction]  
Q: Tiny requests, large responses, and `http` in the hierarchy. What is your first move?
A: `--export-objects http`.
Extra: Asymmetric streams with HTTP point to file or object transfer, and the exporter pulls the objects directly.

---

[Ch08 / Cold drill A: stream-based extraction]  
Q: A response has a missing or odd `Content-Type`, or has `Content-Encoding` present. What should you expect, and how should you extract?
A: Expect the dissector's labels to under-report, and script with the exporter instead of raw follow.
Extra: The label may not match the bytes, so you confirm against bytes and don't rely on the label.

---

[Ch08 / Cold drill A: stream-based extraction]  
Q: You extracted an object but cannot validate it. What do you do with the hypothesis?
A: Kill it and move on. Never submit an unvalidated response.
Extra: An unvalidated object is not evidence, so submitting it risks a wrong answer with no support.

---

[Ch08 / Cold drill A: stream-based extraction]  
Q: When is your extraction script "done"?
A: When its output matches your manual hash.
Extra: The manual extraction is only the reference. The script is finished when it reproduces that hash.

---

[Ch08 / Cold drill A: stream-based extraction]  
Q: The exporter lists 9 objects. Why is "9" the wrong count to report?
A: You count distinct hashes, and here that gives 8.
Extra: Duplicate objects inflate the count, and hashes show which ones are really the same.

---

[Ch08 / Cold drill A: stream-based extraction]  
Q: Why is "take the first or largest stream" an error trap?
A: Position or size says nothing about content, so the answer may be in neither stream.
Extra: Choose the stream by a signature and validate it against bytes.

---

[Ch08 / Cold drill A: stream-based extraction]  
Q: A magic-number check at offset 0 finds nothing. What mistake could that be hiding?
A: The signature may live at offset 4.
Extra: A check at the wrong offset gives a false negative, so confirm where the format puts its signature.

---

[Ch08 / Cold drill B: encrypted or covert channel]  
Q: A key file sits beside the pcap. What do you check before decrypting?
A: The cipher suite and version.
Extra: The key file only helps if the session's cipher suite and version are ones you can decrypt.

---

[Ch08 / Cold drill B: encrypted or covert channel]  
Q: How do you verify that decryption actually worked?
A: By a hit count change.
Extra: The count changes only if new readable content appeared, so a different count is the check.

---

[Ch08 / Cold drill B: encrypted or covert channel]  
Q: Why is "encrypted means no solution here" a trap in this drill?
A: A key file beside the pcap means decryption is the intended path.
Extra: Look for the key before writing the capture off as unreadable.

---

[Ch08 / Cold drill B: encrypted or covert channel]  
Q: Long, high-entropy labels under one parent domain. Which technique do you reach for?
A: DNS-label decode.
Extra: Data stuffed into labels is the signature of a covert channel carried in DNS names.

---

[Ch08 / Cold drill B: encrypted or covert channel]  
Q: Covert-channel traps: why is "covert means DNS" wrong?
A: Covert traffic can ride other ports, and a conversation on 53, 23 or 80 still needs a first-bytes check before you name it.
Extra: The port suggests a protocol, but the first bytes show what is actually there.

---

[Ch08 / Cold drill B: encrypted or covert channel]  
Q: An alphabet fingerprint suggests base64. What must you still do before trusting it?
A: Decode it.
Extra: Only a successful decode confirms the encoding. The alphabet alone is not proof.

---

[Ch08 / Cold drill B: encrypted or covert channel]  
Q: Why is lowercasing decoded-looking base64 an error trap?
A: Base64 is case-sensitive, so lowercasing corrupts the data.
Extra: Keep the original case when you decode.

---

[Ch08 / Cold drill B: encrypted or covert channel]  
Q: You decode a stream and find only framing bytes. Where should you stop?
A: At a banner or a magic number.
Extra: Framing bytes show the wrapper. A banner or magic number identifies the payload.

---

[Ch08 / Timing under the clock]  
Q: What two time checkpoints structure a cold capture, and what do they force?
A: A verdict sentence by minute 5, and a minute-15 checkpoint, after which you continue or re-triage.
Extra: The checkpoints stop a failing path from consuming the whole clock.

---

[Ch08 / Post-mortem log]  
Q: What are the parts of a post-mortem log row?
A: Hypothesis → killing evidence → correction, plus the rejected alternative and a stop trigger.
Extra: This turns each failure into a reusable rule.

---

[Ch08 / Post-mortem log]  
Q: Why does logging the killing evidence make the same wrong path cheaper next time?
A: The logged evidence becomes a stop trigger.
Extra: You recognize the failing signal early and abandon the path sooner.

---

[Ch08 / Post-mortem log]  
Q: Is "it didn't look right" valid killing evidence? Why or why not?
A: No. Killing evidence must come from tool output.
Extra: A feeling cannot be re-checked, while a hit count, format parse or hash can.

---

[Ch08 / Filter sheet rebuilt from memory]  
Q: How do you write a sheet entry, and under what conditions?
A: Artifact signature → command, written from a blank file with notes closed.
Extra: Writing from a blank file with notes closed forces recall.

---

[Ch08 / Filter sheet rebuilt from memory]  
Q: Why can recognition without recall pass a notes check but fail under the clock?
A: Under the clock the notes are not there to prompt you.
Extra: Retrieval on new input exposes weak entries. Recognizing an entry on the page does not.

---

[Ch08 / Filter sheet rebuilt from memory]  
Q: How do you judge whether a rebuilt entry is correct?
A: By a tool's output (a hit count, a format parse, or a hash), never by your notes.
Extra: Your notes can be wrong, and tool output is the check on them.

---

[Ch08 / Filter sheet rebuilt from memory]  
Q: How many failed sheet entries trigger a re-drill, and what do you do?
A: More than 3 failed entries means stop and re-drill the owning units. Do not patch.
Extra: That many failures points to a weak foundation, and patching entries does not fix it.

---

[Ch08 / Transfer: new capture]  
Q: Your post-mortem lists 4 failed sheet entries across different units. What is your next action?
A: Stop and re-drill the units that own those entries.
Extra: More than 3 failures is the anchor's threshold for treating the problem as a foundation gap.

---

[Ch08 / Scope boundary]  
Q: What kinds of captures may you use for this practice?
A: Retired captures and public sample archives only.
Extra: No active-competition material.

---

[Ch08 / Next steps]  
Q: Before the Gym pcap, what should you run, and what do you record?
A: The unassisted problem on a second public capture, recording your verdict time.
Extra: The recorded time gives you a baseline to compare against on the spaced re-run of your sheet.
