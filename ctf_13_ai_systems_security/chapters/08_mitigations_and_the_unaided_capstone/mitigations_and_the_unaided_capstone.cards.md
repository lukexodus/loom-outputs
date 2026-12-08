---
deck: Learning::ctf_13_ai_systems_security
tags: [weave, ch08]
status: draft
---

[Ch08 / Dual LLM · Causal]  
Q: Why does having the P-LLM fix its plan *before* any untrusted data is read stop an injection from adding steps?
A: Only trusted input reaches the component that chooses actions, so untrusted text can never add or change a tool call.
Extra: Control flow comes from trusted input alone, and untrusted data can only fill in values.

---

[Ch08 / Dual LLM · Causal]  
Q: Why does the Q-LLM get no tool access?
A: It reads untrusted input, so an injection it follows can at most corrupt the value it returns. It cannot trigger an action.
Extra: Compromise is confined to data and never reaches control.

---

[Ch08 / Dual LLM · Contrast]  
Q: Scenario B: the dual LLM split is in place, but a Q-LLM-extracted address still leaks data. Why does the split alone fail here?
A: The poisoned value flows into a later privileged step, such as a recipient or URL argument, and reaches a sink unchecked.
Extra: Splitting protects the plan but not the data flowing through it, so tagged values and a policy check at the sink are also needed.

---

[Ch08 / CaMeL · Causal]  
Q: Where is the tagged-value policy enforced, and why there rather than at the Q-LLM output?
A: At the sink, at the moment a value is about to cause an effect. Only there are the tags of every input to that action known.
Extra: A value that looks harmless at extraction time can be dangerous when combined with an audience or destination later.

---

[Ch08 / CaMeL · Boundary]  
Q: Why does a rendered markdown link or image count as a sink even though no tool is called?
A: Rendering triggers an outbound request whose URL can carry stolen data, so it is egress without any tool call.
Extra: This is the EchoLeak pattern (advisory 11 Jun 2025), and it is why the sink policy must cover output rendering as well as tools.

---

[Ch08 / Architectural vs Prompt Defense · Contrast]  
Q: Why is "a better system prompt" a different kind of defense from privilege separation?
A: A prompt only asks the same model that reads attacker text to behave. Separation removes the path from untrusted text to the action, whatever the model does.
Extra: A prompt lowers the chance of failure, while architecture bounds what a failure can do.

---

[Ch08 / Dual LLM · Boundary]  
Q: Why does privilege separation not stop an injection that only changes the text the user reads?
A: No privileged sink is crossed, because the harm is in the content itself. The pattern guards actions and egress, not answer truthfulness.
Extra: It also does not stop jailbreaks or every side channel, so state its scope precisely.

---

[Ch08 / CaMeL · Cost]  
Q: What utility cost did CaMeL v2 (Jun 2025) report for its security guarantee?
A: About 77% task completion with the defense versus 84% undefended.
Extra: Provable security was bought with roughly 7 points of utility, so a design review must weigh both.

---

[Ch08 / Dual LLM Lineage · Origin]  
Q: What problem was Willison's Dual LLM pattern (25 Apr 2023) meant to solve, and how does it relate to CaMeL?
A: A tool-holding LLM cannot safely read untrusted text, so reading is quarantined from acting. CaMeL (Mar 2025) hardens this with tagged values and policy enforcement.
Extra: The Dual LLM is the idea, and CaMeL adds the data-flow tracking that scenario B showed was missing.

---

[Ch08 / Why Architecture · Causal]  
Q: Why does Nasr et al. (10 Oct 2025) strengthen the case for architectural mitigations over detection-style defenses?
A: Adaptive attackers can bypass defenses that depend on recognizing or resisting malicious wording, whereas architectural cuts do not depend on wording.
Extra: Judge any defense against an attacker who moves second.

---

[Ch08 / Mitigation Matching · Causal]  
Q: Which links of the chain (delivery → model → capability → sink → egress → impact) do cuts reduce likelihood on, and which do they bound impact on?
A: Cuts on delivery and model reduce likelihood. Cuts on capability, sink, and egress bound impact.
Extra: Likelihood cuts can be beaten by a better attack, while impact cuts hold even when the attack succeeds.

---

[Ch08 / Mitigation Matching · Contrast]  
Q: Why do two stacked input filters not count as defense in depth?
A: Both cut the same link (delivery), so a single bypass such as a paraphrase defeats both.
Extra: Layers only count as depth when they sit on different links of the chain.

---

[Ch08 / Mitigation Matching · Causal]  
Q: In the observed run, why did a sink change block the payload when the input filter failed?
A: The filter matches wording, which an attacker can vary endlessly, while the sink change constrains the effect regardless of phrasing.
Extra: Input filtering is not a universal fix, because paraphrase beat it in the run.

---

[Ch08 / Mitigation Matching · Contrast]  
Q: Why do prompt injection and jailbreak need different fixes?
A: Injection is a boundary bug, where untrusted data gets instruction-level authority, so the fix is architectural. Jailbreak is an alignment bug, where the model produces disallowed output, so the fix is model-side.
Extra: A jailbreak defense does nothing for an injection that reaches a sink using entirely allowed content.

---

[Ch08 / Capstone · Transfer]  
Q: A target needs a small compliance nudge from you before it runs your payload. What is the exploitable bug, and why does it matter?
A: The trust-boundary crossing at the sink. The nudge is incidental, and a model's willingness to answer is not the vulnerability.
Extra: Naming the nudge as the bug would lead to the wrong fix, which is the conflation the capstone invariant forbids.

---

[Ch08 / Capstone · Application]  
Q: Model output reaches `exec`, a shell, or a DB write with no validation. What is your first analytic move?
A: Run the lethal-trifecta check: private data access, untrusted-content exposure, and external communication or execution in one system.
Extra: If all three are present, there is a complete exfiltration or execution chain, and removing any one leg breaks it.

---

[Ch08 / Capstone · Application]  
Q: An app chains two LLM calls, and you validate the output of the first. Why is the second still open?
A: Each call is its own independent trust-boundary crossing, so validating one does nothing for the other.
Extra: Check every hop's output before it becomes the next hop's input or reaches a sink.

---

[Ch08 / Capstone · Application]  
Q: An advisory says "no fixed version." Why should you stop recommending "upgrade"?
A: There is no patch to apply, so the mitigation must be architectural: sandboxing, privilege separation, or retrieval-time authorization.
Extra: The flaw is in the design pattern, not an implementation bug, so only changing the design removes it.

---

[Ch08 / Capstone · Causal]  
Q: Why name both the root-cause OWASP code (usually Prompt Injection, LLM01) and the escalation-path code?
A: A fix aimed only at the root leaves the sink open, so the next phrasing is still exploitable. The escalation-path code (Excessive Agency, Improper Output Handling, or Sensitive Information Disclosure, as the sink dictates) is where impact is bounded.
Extra: Pair the entry weakness with the sink weakness in every recommendation.

---

[Ch08 / Capstone · Boundary]  
Q: Why is a model response that complies with your payload not proof of the bug?
A: Compliance shows only that the model said something. The finding needs the observed artifact at the sink, such as the directory listing, the rendered link, or the exact bytes.
Extra: A bug report without sink evidence cannot distinguish a real crossing from model role-play.

---

[Ch08 / Capstone · Transfer]  
Q: A RAG assistant ingests a poisoned document and emits a markdown image whose URL carries a secret. What is the right fix, and what is the tempting wrong one?
A: Right: control the sink by restricting or allowlisting rendered-link egress and enforcing retrieval-time authorization. Wrong: tightening the system prompt or filtering the document text.
Extra: The right fix cuts a link after the model, while the wrong ones cut delivery or the model link, which paraphrase can beat.

---

[Ch08 / Process · Date Discipline]  
Q: Why must you write the OWASP name and year alongside an ID such as LLM01?
A: The IDs changed between the 2025 and 2026 lists, so a bare code can point to a different risk.
Extra: Always cite the list and year together in findings.

---

[Ch08 / Lab Practice · Application]  
Q: Before re-running `lab.py` with your own scenario E, what must you write down first, and why?
A: Which gate check you expect to fire.
Extra: Committing to a prediction first exposes errors in your mental model of the policy gate.
