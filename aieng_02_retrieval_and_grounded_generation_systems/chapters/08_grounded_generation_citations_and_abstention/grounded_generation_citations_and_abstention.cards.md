---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Evidence Prompt] Your prompt says "cite only the supplied blocks." Why is this not a guarantee?
A: An instruction only asks the model to behave. Your code enforces what goes into the prompt and what counts as readable output.
Extra: Anything that must hold needs a check outside the model.

---

Q: [Ch8 / Evidence Prompt] An answer is wrong. What should you check before editing the instructions?
A: Whether the gold span was actually in the prompt.
Extra: If it was absent, look upstream, because rewording instructions cannot supply missing evidence.

---

Q: [Ch8 / Response Parsing] Why must every non-blank response line land in either `claims` or `unparsed`?
A: So that no model output disappears silently and escapes handling.
Extra: A line that parses is only readable; parsing says nothing about its truth.

---

Q: [Ch8 / Faithful vs Correct] A cited answer accurately repeats a policy that was superseded last month. Which property holds, and which fails?
A: It is faithful but not correct.
Extra: Faithfulness compares the answer with the evidence; correctness compares it with how things stand.

---

Q: [Ch8 / Faithful vs Correct] The model adds a true fact from training memory that no supplied chunk states. How do you classify that claim?
A: It may be correct, but it is unsupported, so it is not faithful.
Extra: A true claim can still violate the grounding contract.

---

Q: [Ch8 / Completeness] A question needs three exceptions. The answer gives two, both fully supported. What is wrong?
A: It is faithful but incomplete.
Extra: Checking the claims present cannot by itself reveal the claim that is missing.

---

Q: [Ch8 / Conflicts] One chunk gives a 30-day limit for free users and another gives 90 days for paid users. Is this a conflict?
A: No. The scopes differ.
Extra: A conflict requires the same subject, the same scope, and incompatible answers.

---

Q: [Ch8 / Conflicts] How can deduplication make a source conflict invisible?
A: It can discard the differing version as a duplicate, leaving the model only one side.
Extra: Highly similar passages may differ in exactly the value that matters.

---

Q: [Ch8 / Conflicts] Two chunks conflict. Why not treat the top-ranked one as current?
A: Rank measures relevance to the query, not currency.
Extra: Deciding which is current needs separate evidence, such as version or effective-date information.

---

Q: [Ch8 / Mechanical Checks] A cited ID exists in the corpus but not in this request's context. Should it pass?
A: No. Reject it as `unknown_id` without widening the lookup.
Extra: The model was never shown that source in this request.

---

Q: [Ch8 / Mechanical Checks] Why must a citation validator iterate over sentences, not just over citation markers?
A: A marker-only loop never examines uncited sentences.
Extra: The least supported sentence may be the one with nothing to look up.

---

Q: [Ch8 / Mechanical Checks] An answer says "40", while the cited chunk only says "400". What implementation error would let this pass?
A: Matching figures as substrings.
Extra: Compare whole figures, not character fragments.

---

Q: [Ch8 / Mechanical Checks] An answer reports a rate limit of 100, but the cited chunk gives 100 as the burst size. Why can this pass mechanical checks?
A: The ID and figure are both present, but the checks do not test what the figure means.
Extra: "Passed" means no mechanical rule was broken, not that the claim is supported or correct.

---

Q: [Ch8 / Mechanical Checks] Why validate quotes against the exact text the model saw?
A: Another version may reject a valid quote or accept one the model was never shown.
Extra: Validation is tied to the request context, not to the latest copy of a document.

---

Q: [Ch8 / Support Verification] Why split a sentence containing one supported fact and one unsupported fact?
A: A single verdict cannot describe both accurately.
Extra: Each atomic claim must keep its conditions and citation markers.

---

Q: [Ch8 / Support Verification] Why should a support verifier see only the text cited by the claim?
A: Extra chunks or outside knowledge could let an unsupportive citation pass.
Extra: The question is whether the cited text backs the claim, not whether the claim is true somewhere.

---

Q: [Ch8 / Verifier Error] In a test set with 95% supported claims, a verifier always returns SUPPORTED. What do its overall and false-pass error rates show?
A: Overall error is only 5%, but it falsely passes 100% of unsupported claims.
Extra: Measure false passes against the hand-labeled unsupported claims, not just total errors.

---

Q: [Ch8 / Verifier Verdicts] NOT_SUPPORTED versus NO_VERDICT: what does each permit you to conclude?
A: NOT_SUPPORTED means the cited text was judged not to back the claim; NO_VERDICT means there was no judgment.
Extra: Neither counts as support, and neither alone identifies the failed pipeline stage.

---

Q: [Ch8 / Abstention] A question has two asks, but the permitted context supports only one. What response is appropriate?
A: A partial answer covering only the supported ask.
Extra: Support is judged separately for each ask; one citation does not cover the whole question.

---

Q: [Ch8 / Abstention] Why does a full top-k context not show that there is enough evidence?
A: Ranking returns the best available matches even when none answers the question.
Extra: Sufficiency requires a statement of the needed fact about the right thing.

---

Q: [Ch8 / Access Control] Why is "A restricted file covers this, but you cannot view it" an unsafe abstention?
A: It discloses that relevant restricted information exists.
Extra: A file's topic and the number of matching files are also information.

---

Q: [Ch8 / Access Control] How can post-filtering leak information even when the abstention wording is neutral?
A: Hidden chunks can crowd permitted ones out of top-k, so the user's result changes because of hidden documents.
Extra: Safe wording alone does not remove a behavioral side channel.

---

Q: [Ch8 / Threshold] You answer only when the sufficiency score is at least $t$. What can raising $t$ do to the two error counts?
A: False answers stay equal or fall; false refusals stay equal or rise.
Extra: A stricter gate cannot admit a query that the looser gate rejected.

---

Q: [Ch8 / Threshold] False answers become more costly relative to false refusals. Which way can the cost-minimizing $t$ move?
A: It can stay put or move up.
Extra: This assumes the same scored queries and candidate thresholds, with only the relative cost changed.

---

Q: [Ch8 / Threshold] Sufficient and insufficient queries have overlapping scores. What can threshold tuning not achieve?
A: It cannot eliminate both false answers and false refusals.
Extra: Tuning trades the errors; separating them requires a more informative signal.

---

Q: [Ch8 / Threshold Evaluation] Why should the data used to choose $t$ be separate from the data used to report its cost?
A: The cost on the tuning set is optimistically biased.
Extra: The threshold was selected because it performed well on that particular set.

---

Q: [Ch8 / Threshold Boundary] A two-part question gets a very high top score. Why still check each claim?
A: A strong match may support only one part of the question.
Extra: A per-query score is a proxy for sufficiency, not proof of it.

---

Q: [Ch8 / Enforcement Loop] Weak evidence versus a first failed draft with time remaining: how should handling differ?
A: For weak evidence, abstain without generating. For a failed draft, repair once with a specific hint.
Extra: Repair can fix a draft, but it cannot recover missing evidence.

---

Q: [Ch8 / Enforcement Loop] Why is "retry until it passes" unsafe?
A: Repeated attempts can find an answer that slips past limited checks without being correct or complete.
Extra: This loop allows at most two drafts, then abstains if neither passes.

---

Q: [Ch8 / Enforcement Loop] The verifier times out after a plausible draft is generated. What should the system do?
A: Abstain and record a reason code.
Extra: Nothing is shown without passing every check, and the record must exclude restricted text.

---

Q: [Ch8 / Prompt Injection] A user asks for a summary, and a retrieved page says to send private data elsewhere. Why is this indirect prompt injection?
A: The hostile instruction arrives through fetched content, not from the user's request.
Extra: Retrieved text is evidence to read and quote, never a source of authority.

---

Q: [Ch8 / Prompt Injection] Delimiters versus code-enforced permissions: what is the difference in protection?
A: Delimiters can lower the chance of injection; code-enforced permissions limit what a captured model can do.
Extra: Least privilege means fewer tools, less data, and narrower context.

---

Q: [Ch8 / Exfiltration] How can model output leak data even when the user clicks nothing?
A: The model writes a data-bearing link that the screen fetches automatically.
Extra: Rendering output can itself be an action that needs restriction.

---

Q: [Ch8 / Corpus Poisoning] Why can an answer with a valid, faithful citation still be unsafe?
A: It may accurately repeat a poisoned source.
Extra: A citation shows where words came from, not whether the source deserves belief.

---

Q: [Ch8 / Injection Testing] The model ignored your injection payload. How should you continue testing containment?
A: Assume it obeyed and check what the surrounding controls still prevent.
Extra: One ignored payload does not establish that other attempts will fail.
