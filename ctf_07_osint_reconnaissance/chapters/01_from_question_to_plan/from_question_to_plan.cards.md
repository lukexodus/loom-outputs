---
deck: Learning::ctf_07_osint_reconnaissance
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Planning Order] You have just read a challenge prompt and no browser is open. What do you write first?
A: The answer form: what the final answer must look like.
Extra: Fixing the target shape first keeps collection from drifting toward whatever a tool happens to return.

---

Q: [Ch1 / Decomposition] A leaf in your question tree reads "learn more about the organisation", and you cannot say what you would see once it was answered. What do you do?
A: Rewrite it around a describable observable, or drop it.
Extra: Without an observable, you cannot tell a result from background reading.

---

Q: [Ch1 / Stop Conditions] "Stop after 20 minutes" vs "stop when the record shows the effective date": which is a leaf's stop condition?
A: "When the record shows the effective date", because it is an evidence state.
Extra: The clock belongs to the timebox (CTF 00). Running out of time does not answer the leaf.

---

Q: [Ch1 / Tool-First Trap] You already hold a persona's handle, but your first move is a Shodan search. What is the planning error?
A: Starting from a tool instead of from the sub-question and the evidence already in hand.
Extra: The question and its observable should select the source type.

---

Q: [Ch1 / Negative Results] A profile URL returns 403. Why can you not record "no such user"?
A: A 403 shows that the request was refused, not that the account is absent.
Extra: Compare with a control or use a second permitted route before writing Confirmed. Do not try to get around the access restriction.

---

Q: [Ch1 / Controls] One page returns exactly the status code your hypothesis predicts. What is needed before you mark it Confirmed?
A: A control or a second route.
Extra: A single response cannot show whether the same result would appear even if your hypothesis were false.

---

Q: [Ch1 / Site History] The current version of a website does not contain the item you need. Why is "the site never had it" unjustified?
A: The live site shows only its present state, not its whole history.
Extra: "Not there now" and "never there" are separate claims that need separate evidence.

---

Q: [Ch1 / Absence of Evidence] An agency website says nothing about a suspected incident. What may you conclude about whether it happened?
A: Nothing from the silence alone.
Extra: Silence is not diagnostic unless you have grounds to expect the site would report such an event.

---

Q: [Ch1 / Scope] A retired target looks likely to settle your leaf with one live request. Do you send it?
A: No. Live requests go only to targets that are in scope and not retired.
Extra: Usefulness of the evidence does not grant permission to collect it.

---

Q: [Ch1 / Hypotheses] Why write at least two competing hypotheses instead of testing your best guess alone?
A: A rival forces you to look for evidence that distinguishes between explanations.
Extra: Collecting only support can make almost any first guess look established.

---

Q: [Ch1 / Diagnostic Evidence] Several Debian-looking files turn up in a container, and your hypotheses are "Debian" and "Ubuntu". Why do they not settle it?
A: Such files can also exist in an Ubuntu container, so they do not separate the two hypotheses.
Extra: More consistent evidence is not more proof when the rival predicts it too.

---

Q: [Ch1 / Overturn Condition] "I will reconsider if something seems off" vs an overturn condition: what must the latter name?
A: A specific, observable finding that would count against the hypothesis.
Extra: A hypothesis that nothing could contradict cannot be tested.

---

Q: [Ch1 / Hypothesis Timing] When must H1, H2 and the overturn condition be written?
A: Before opening any source.
Extra: Written afterwards, they can be shaped to fit what you have already seen.

---

Q: [Ch1 / Source Lineage] Five pages state the same figure, all copied from one press release. How many independent sources do you have?
A: One.
Extra: Repetition within a lineage adds copies, not independent observation.

---

Q: [Ch1 / Ledger] You saved a page's URL and a capture. Why must the ledger also hold the retrieval time?
A: It fixes which point in time the observation describes.
Extra: Page content can change, so an undated observation may not be separable from an earlier or later state.

---

Q: [Ch1 / Confidence] Two hypotheses differ only in when something was true, and your evidence cannot separate them in time. What label do you assign?
A: Unverified.
Extra: Do not promote one hypothesis just because it was your first guess or the budget is ending.

---

Q: [Ch1 / Re-triage] The leaf's budget is spent and nothing diagnostic has appeared. Why is "more of the same searching" the wrong default?
A: The spent budget is a trigger to change source type, reorder, or abandon.
Extra: Feeling close is not progress unless you can name the observable that shows it.

---

Q: [Ch1 / Conflicting Sources] Three pages give one value and one page gives another. What do you compare instead of counting votes?
A: Each source's origin, role and label.
Extra: The three may share a single origin, or the sources may be answering different questions.

---

Q: [Ch1 / Agreeing Sources] Two sources report matching dates. Besides independent origin, what must you check before treating them as corroboration?
A: That both describe the same event.
Extra: Approval, publication and effectivity are different events even when they concern one document.

---

Q: [Ch1 / Approval vs Effectivity] Sources agree on a measure's approval date, but the question asks when it took effect. Where do you look?
A: The measure's effectivity provision, read with the publication date where the provision depends on it.
Extra: In the chapter's case, Section 45 and the publication date exposed an approval date submitted as effectivity.

---

Q: [Ch1 / First Figure] You find `184m` within budget and it matches the required format. What error is it to submit it as established on that basis?
A: Treating the first well-formed figure as a verified one.
Extra: In the chapter's case, other origins and then the retired scorer list showed that this path was wrong.

---

Q: [Ch1 / Validation Layers] A candidate passes the shape check. What has been tested?
A: Only its form.
Extra: Evidence tests truth and a scorer tests acceptance; passing one layer does not pass the others.

---

Q: [Ch1 / Transformation] You round coordinates by the usual rule and the answer is rejected. Why keep the raw finding, transformation and answer string as separate records?
A: So you can isolate whether the failure lies in the finding, the conversion or the formatting.
Extra: A customary rounding rule is still an assumption about what the challenge expects.

---

Q: [Ch1 / Rejected Answer] Your answer is rejected once. How should you build the next attempt?
A: Change one named assumption.
Extra: Changing several at once hides which assumption affected the result.

---

Q: [Ch1 / Ethics Stop] The next step in a reconnaissance chain would touch a real, non-consenting person's data. What do you do?
A: Stop.
Extra: This boundary holds even if the step is technically easy or would complete the challenge.
