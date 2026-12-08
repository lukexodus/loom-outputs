---
deck: Learning::ctf_07_osint_reconnaissance
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Source independence] Why does agreement between two websites add no independent check when both trace back to the same upstream?
A: A shared upstream passes its error to both, so the agreement is one claim seen twice.
Extra: Shared upstream → shared error → agreement carries no new information about whether the claim is true.

---

Q: [Ch06 / Source independence] How does an independent source differ from a separately published copy of a claim?
A: An independent source is a distinct collection path to the claim. A copy is a new publication whose path runs through the original.
Extra: Independence is a property of the origin chain, not of the domain, outlet, or byline.

---

Q: [Ch06 / Source independence] Why does fixing the claim come before tracing the chains in the independence test?
A: Each chain is traced for one specific claim, and two chains can overlap on one claim yet diverge on a nearby one.
Extra: An unfixed claim lets a chain that supports a related statement pass as support for yours.

---

Q: [Ch06 / Circular reporting] What makes a chain circular reporting rather than ordinary repetition?
A: The claim returns through other sources to support itself, so the "extra" support descends from the claim you are checking.
Extra: Spotting it requires checking origins and shared nodes, because the loop is invisible at the surface of each citation.

---

Q: [Ch06 / Circular reporting] Why does press or reference-work repetition make a claim look more widely supported without adding evidence?
A: Each repeat adds a citation to count, but none adds a new observation, so the apparent breadth is only copying.
Extra: Outlets and reference works copy each other, so volume tracks diffusion of the claim, not verification of it.

---

Q: [Ch06 / Circular reporting] In the fabricated Wikipedia quote that appeared in newspaper obituaries, why did the later press pieces not corroborate the quote?
A: Their origin was the planted wiki edit, so each obituary was a descendant of the hoax rather than a check on it.
Extra: A reputable outlet can still be a downstream node, so reputation does not substitute for tracing where it got the claim.

---

Q: [Ch06 / Circular reporting] How does an archived capture of a page differ from a second witness to the fact it states?
A: A capture shows that the page said this at a given time. It adds no observation of the fact itself.
Extra: Archives preserve a source's statement, so they can establish what was published but not whether it was true.

---

Q: [Ch06 / Independence test] You cannot trace one of two supporting sources back to an origin. What status does the independence check return?
A: UNDETERMINED. Do not count the untraced source as independent.
Extra: An untraced chain might share upstream with the other source, so treating it as separate assumes the very thing you cannot see.

---

Q: [Ch06 / Independence test] Two articles support your claim. What question should you ask of each before counting them as two?
A: Where did each one get this?
Extra: The answer exposes either distinct origins or a shared node, which is the whole independence test in one move.

---

Q: [Ch06 / Confidence labels] You have a candidate answer and several supporting sources. What comes before writing the confidence label?
A: Trace each source to its origin and count the distinct origins.
Extra: The label is computed from the number and quality of independent origins, so counting sources before tracing inflates it.

---

Q: [Ch06 / Confidence labels] Why must the label be computed from criteria rather than from how sure you feel?
A: Felt certainty rises with familiarity and effort, not with independent verification, so it can run high on a single-origin claim.
Extra: A criteria-based label can be audited by someone else, while a feeling cannot.

---

Q: [Ch06 / Confidence labels] Source reliability and item credibility are separate columns. What does each rate?
A: Reliability rates the source's track record. Credibility rates this specific item on its own merits.
Extra: A usually reliable source can pass a bad item, and a weak source can pass a good one, so merging them hides both cases.

---

Q: [Ch06 / Confidence labels] What does a "high" confidence label actually assert, and what does it not?
A: It asserts the claim is wrong only if several independent things failed, not that the claim is certain.
Extra: This keeps high falsifiable, which is why every high row still needs an overturn condition.

---

Q: [Ch06 / Confidence labels] You have two origins but cannot name any recorded feature that separates the competing hypotheses. What is the highest label you can give?
A: Moderate.
Extra: Two origins that cannot discriminate between hypotheses leave the answer undecided between them, even though the source count looks strong.

---

Q: [Ch06 / Confidence labels] At the 10-minute mark you have only one origin. What do you write, and what comes next?
A: Write a low label with its overturn condition, then re-triage.
Extra: Recording low plus the overturn keeps the ledger honest and tells you what evidence would move the label.

---

Q: [Ch06 / Overturn condition] Why does "if something new comes up" fail as an overturn condition, and what shape replaces it?
A: It names no place and no observable, so nothing could test it. Use "If [where + what you'd see], then [label]."
Extra: A testable overturn tells a later reader exactly which check would change the label.

---

Q: [Ch06 / Confidence and precision] A source pins a photo to a city. Why must the label state precision as well as level?
A: Confidence attaches to a claim at a stated precision, and support for "this city" is not support for "this street."
Extra: Without a stated precision, a label earned at city level can be mistaken for support at a finer grain.

---

Q: [Ch06 / Confidence traps] A page title is in a particular language, and another page shows a matching name. Why is it an error to read these as a location or an identity?
A: A title's language says nothing about where the subject is, and a matching name can belong to a different person or thing, so neither supports the claim.
Extra: This is collision in the label-matching sense: a surface match is not a confirmed link.

---

Q: [Ch06 / Confidence traps] Why is collecting more personal information to reach a "high" label a failure, not diligence?
A: The stated purpose limits what you may collect, and exceeding it trades the scope of the task for a label.
Extra: High has to be earned with independent evidence inside the purpose, otherwise a lower label with a clear overturn is the correct outcome.

---

Q: [Ch06 / Failure-mode matrix] Why can a decoy in file metadata not be detected from inside the file?
A: Metadata fields are self-asserted, so a faked value looks the same as a true one.
Extra: The catch is to check the scene against the claim, since only something outside the file can contradict it.

---

Q: [Ch06 / Failure-mode matrix] IP-based location fails by default placeholder. What catches it?
A: Check the block holder, which shows whether the location is a real position or a registrant's default.
Extra: A placeholder location reflects how the data was filled in, not where the host sits.

---

Q: [Ch06 / Failure-mode matrix] Why does matching on a name or handle cause collisions, and what resolves one?
A: A label matches anything that shares the label, so unrelated holders merge. Check a third-party attribute that ties the account to the intended subject.
Extra: The attribute must come from outside the matched label, since otherwise it only restates the match.

---

Q: [Ch06 / Failure-mode matrix] A registry record names a holder, and you want to rely on it. What two failure shapes does it have, and what catches them?
A: It can lapse (be out of date) and be limited in scope (not cover the claim). Check a different registry.
Extra: Another registry has a different update path and coverage, so it can disagree where the first is stale or silent.

---

Q: [Ch06 / Failure-mode matrix] Why does unknown data age cause stale-data failures?
A: Without a known capture date you cannot tell whether the data describes the present, so an outdated value passes as current.
Extra: Recording the age, or checking against something dated, turns the unknown into a stated limit.

---

Q: [Ch06 / Failure-mode matrix] Two methods agree, but both lean on the same upstream provider. Why is that fake independence, and what does a valid second path require?
A: They inherit the same provider error, so agreement is one origin counted twice. A valid second path differs in both origin and failure mode.
Extra: A different origin that fails the same way, such as two label-matching lookups, still shares a blind spot.

---

Q: [Ch06 / Failure-mode matrix] What is the scope of the matrix itself?
A: It describes failure shapes, not a full list of sources, and some rows rest on patterns rather than archived cases. It applies only to retired material and fictional or consenting personas, with registry rows about a person bounded by RA 10173.
Extra: Treat unlabeled rows as patterns to test, and stay inside the stated scope when applying them.

---

Q: [Ch06 / Spiral links] How does the independence test (ch06.it01) feed the confidence label written later in the chapter?
A: It gives the count of distinct origins, which is the first input to the label.
Extra: Source counts that skip the trace overstate the origin count and push the label too high.
