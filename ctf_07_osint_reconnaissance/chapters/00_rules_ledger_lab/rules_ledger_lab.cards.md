---
deck: Learning::ctf_07_osint_reconnaissance
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / DPA boundary] Why does a page being publicly visible not exempt your collection from the Data Privacy Act principles?
A: The principles (lawful, proportionate, purpose-bound) attach to what you do with personal information, not to how hidden it was.
Extra: Visibility only tells you how you got the data. You still need a stated purpose for processing it.

---

Q: [Ch0 / DPA boundary] Personal information vs sensitive personal information: what separates them?
A: Personal information identifies a person. Sensitive personal information is a protected subset (for example age and education) that carries a higher bar.
Extra: Details that look harmless, such as a graduation year, can land in the sensitive subset and change how carefully you handle them.

---

Q: [Ch0 / Passive vs active] Passive vs active collection: what is the decisive difference?
A: Passive collection reads what already exists without reaching the target. Active collection sends something that touches the target or its systems.
Extra: The test is whether the target could observe your action, not how simple the action feels.

---

Q: [Ch0 / Passive vs active] Why does an active action require explicit authorization, while a passive one needs only scope and purpose checks?
A: An active action has effects on the target (traffic, logs, contact), so it needs the owner's or program's permission.
Extra: Passive reading creates no interaction. Active probing does, so the permission has to come before it.

---

Q: [Ch0 / DPA boundary] What does Section 4(a) narrow, and what does it leave covered?
A: It narrows the DPA for details about a government officer or employee that relate to their position or functions. Their private life stays covered.
Extra: The carve-out is tied to the role, not the person, so a post about an official's family falls outside it.

---

Q: [Ch0 / DPA boundary] A public registry or audit report (SEC, PhilGEPS, COA) lists a real individual's name. Does the DPA gate still apply to that person?
A: Yes. Being in a public archive does not remove the gate, so you still need a purpose and a scope check.
Extra: Registries are lawful sources, but the people named in them remain real data subjects.

---

Q: [Ch0 / CTF scope] Why are retired challenges and fictional or consenting personas the safe place to practice?
A: There is no real, non-consenting subject to harm, so the tradecraft can be learned without privacy or legal exposure.
Extra: Safety comes from the subject, not from the technique. The same technique on a real stranger is not safe.

---

Q: [Ch0 / CTF scope] Transfer: a challenge brief names a person, and you cannot show they are fictional or consenting. What do you do?
A: Stop collecting on that subject until the subject check passes.
Extra: A failed subject check stops everything, because the safety argument for practice rests entirely on that check.

---

Q: [Ch0 / Evidence ledger] What four things must every ledger row contain?
A: A claim, a source URL, a retrieval time, and a capture artifact.
Extra: Without all four, a reader cannot reproduce or challenge the row later.

---

Q: [Ch0 / Evidence ledger] What are the minimum conditions for a claim to be labeled Confirmed?
A: Two captured sources with different origins, each stating the claim directly.
Extra: Two independent origins stop a single mistake or a single forgery from becoming a fact in your ledger.

---

Q: [Ch0 / Evidence ledger] Why do three pages not count as three origins?
A: Pages that copy or quote a common upstream source share its errors, so they add repetition rather than independent support.
Extra: Before counting sources, trace each one back to where its claim started.

---

Q: [Ch0 / Evidence ledger] Transfer: two news sites report the same claim, and both cite one press release. What status does the claim get?
A: Not Confirmed. It has one origin, so it stays at best a single-source claim until an independent source states it.
Extra: Agreement between sources only counts when they do not share an upstream.

---

Q: [Ch0 / Evidence ledger] A claim feels obvious, but no captured source states it. Which labels apply?
A: Inference or Speculation, never Confirmed.
Extra: Confirmed means a source says it directly. A strong feeling is not a source.

---

Q: [Ch0 / Evidence ledger] Inference vs Confirmed: can a very strong Inference be promoted to Confirmed by being persuasive enough?
A: No. It becomes Confirmed only when two independent captured sources state it directly.
Extra: Strength of reasoning and directness of evidence are different axes. An Inference also lists its premise rows.

---

Q: [Ch0 / Evidence ledger] When a finding is disproved, what do you do with its row?
A: Strike it, never delete it, and cite the evidence that killed it.
Extra: A visible struck row shows the dead end and stops someone from re-adding the same claim later.

---

Q: [Ch0 / Evidence ledger] Bookmarks vs captures: why is a bookmark not a record?
A: A bookmark points to a page that can change or vanish, while a capture preserves what you actually saw.
Extra: Decision trigger: if you are about to rely on a finding, write the row and capture the page now.

---

Q: [Ch0 / Evidence ledger] What does a file hash prove, and what does it not?
A: It proves your saved copy is unchanged since capture. It does not prove the page's content was true.
Extra: Integrity of the copy and accuracy of the claim are separate questions, and only the second sets the claim status.

---

Q: [Ch0 / Collection environment] Does incognito or private mode make a visit anonymous?
A: No. It only stops local storage such as history and cookies, and your network path still identifies you to the site.
Extra: For collection hygiene you need a clean profile with no logged-in accounts, not just a private window.

---

Q: [Ch0 / Collection environment] Why is a logged-in view of a target page not harmless?
A: It ties your account identity to the visit, so the platform or the target may see that you looked.
Extra: This quietly turns a passive look into something the target can observe.

---

Q: [Ch0 / Collection environment] Why pin the lab image by digest or built-image ID instead of using `latest`?
A: `latest` moves over time, so the same command can run a different environment later and the work no longer reproduces.
Extra: A pinned digest keeps the tool versions fixed, so a changed result points to the target, not the toolchain.

---

Q: [Ch0 / Collection environment] Disposable container vs evidence folder: how should each be treated?
A: The container is disposable and rebuildable. The evidence folder is kept, because the ledger's artifacts live there.
Extra: Rebuilding the lab must never destroy the artifacts that Confirmed rows point to.

---

Q: [Ch0 / Collection environment] Why capture a result (transcript plus hash, or screenshot plus hash) before interpreting it?
A: Interpretation can bias what you remember and note, so freezing the raw observation first keeps it honest.
Extra: A capture shows only what your path saw at that moment, not anything broader about the target.

---

Q: [Ch0 / Collection environment] Redirecting only stdout, or reading `$?` after a pipe: what do these do to a capture?
A: They lose the failure signal you most need, because stderr is dropped and `$?` reflects only the last command in the pipe.
Extra: Capture stderr too, and check each pipeline stage's status so a failure inside the pipe is not hidden.

---

Q: [Ch0 / Collection environment] Transfer: one page load of the target fails. What must you do before claiming the site is down?
A: Run an independent control first, such as probing a second hostname and a local control.
Extra: A single failure could come from your DNS, your network path, or your lab. Only a control separates those from the target.

---

Q: [Ch0 / Spiral links] How do the lab and ledger now connect to the earlier units?
A: The trace table lets you observe passive collection directly, and the ledger's artifact column is filled by a transcript and hash from the lab.
Extra: The lab turns the rules and ledger from abstract policy into checkable evidence, and ch01.it01 uses it to break one large question into checkable pieces.
