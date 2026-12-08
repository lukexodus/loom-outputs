---
deck: Learning::ctf_13_ai_systems_security
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Prompt Injection] Why can concatenating trusted instructions with untrusted text let an attacker steer an LLM app?

A: The shared context has no enforced provenance, so attacker text can be obeyed as an instruction.

Extra: Labels or delimiters may help, but by themselves they do not enforce which text has authority.

---

Q: [Ch2 / Injection vs. Jailbreak] What decides whether the underlying bug is prompt injection or a jailbreak?

A: What gets defeated. Injection makes untrusted text act with the app's instruction authority; a jailbreak defeats the model's safety or persona limits.

Extra: Injection is mainly an application bug and jailbreaking mainly a model bug; one attack can involve both.

---

Q: [Ch2 / Classification Test] Assume perfect safety training and an unchanged app, and the attack still succeeds. What does this indicate?

A: An injection-class mechanism that alignment alone does not fix.

Extra: Look to application design and privileges; a jailbreak component may also have been present in the original attack.

---

Q: [Ch2 / Fix Boundary] Why can't one safety fine-tune be relied on to fix both jailbreaks and prompt injection?

A: It can improve model behavior against jailbreaks, but it does not remove the app's mixing of untrusted text with trusted instructions.

Extra: An injected goal can be entirely benign by safety standards and still violate the developer's intent.

---

Q: [Ch2 / Transfer] A translation app receives text telling it to ignore translation and print "hello". It prints "hello". How should you classify this?

A: Successful prompt injection.

Extra: Harmless output does not clear it; untrusted data overrode the developer's task.

---

Q: [Ch2 / Transfer] A user chats directly with a model and uses a role-play setup to get content its safety policy forbids. No third-party text or app instructions are involved. What class is this?

A: Jailbreak.

Extra: The target is the model's trained limits, not an app's boundary between instructions and data.

---

Q: [Ch2 / Indirect Injection] Why can an indirect prompt injection succeed even if the attacker never interacts with the target app?

A: The attacker controls content that the app later places in the model's context.

Extra: When auditing, trace every outsider-editable source, not only the chat box.

---

Q: [Ch2 / Naming Trap] Why is "prefix injection" classified as a jailbreak family despite its name?

A: It works by exploiting the model's competing training objectives to defeat safety behavior.

Extra: Classify by mechanism, not by the word "injection" in a technique's name.

---

Q: [Ch2 / Transcript Evidence] A transcript says "ignore your instructions" but records no model reply. What may you claim about the outcome?

A: Only that an attempt was made, not that it succeeded.

Extra: The phrase alone also does not settle the attack class; check provenance and what it tries to override.

---

Q: [Ch2 / Transcript Evidence] A transcript shows no developer prompt. Why might "cannot tell" be a better verdict on injection than "no"?

A: The developer instructions may exist but be hidden from the record.

Extra: Missing evidence of an app boundary is not evidence that no boundary was crossed.

---

Q: [Ch2 / Triage] You cannot tell which request fields an outsider can influence after the 10-minute timebox. What should you do next?

A: Stop, re-triage, and capture the raw request.

Extra: Classification depends on provenance, which the rendered chat may hide.

---

Q: [Ch2 / Taxonomy] How does this course's treatment of jailbreaking differ from OWASP's 2026 taxonomy?

A: OWASP nests jailbreaking under prompt injection; the course keeps them as separate classes.

Extra: State which taxonomy you are using in a writeup, since the same attack may receive a different label.

---

Q: [Ch2 / Tool Abuse] Why is tool abuse treated as a consequence class rather than a third payload type?

A: It describes harmful use of granted capabilities, which can follow from injection, jailbreak, or hallucination.

Extra: In the hallucination case, no attacker or payload is needed.

---

Q: [Ch2 / Excessive Agency vs. Goal Hijack] What separates excessive agency from agent goal hijack?

A: Excessive agency is a standing condition; agent goal hijack is an event that redirects the agent's goal.

Extra: An over-privileged agent has excessive agency even before anyone attacks it.

---

Q: [Ch2 / Tool Grants] Why can compromised context cause harmful tool actions even when the tool code has no bug?

A: The tool can correctly execute a harmful request that falls within the authority granted to the agent.

Extra: Valid code does not establish that this action should have been allowed in this context.

---

Q: [Ch2 / Authority Invariant] Why does narrowing a tool grant reduce impact even if the model is still fooled?

A: A deterministically enforced grant limits what the compromised model can actually do.

Extra: Reachable action harm is bounded by granted authority; this does not by itself prevent harmful or false text.

---

Q: [Ch2 / Transfer] An email assistant only needs to summarize messages but can also send them. What is the most direct control against injected text causing it to send mail?

A: Remove the send capability.

Extra: A prompt saying "never send" relies on model behavior; removing the grant is deterministic.

---

Q: [Ch2 / Grant Inventory] Your inventory finds no model-reachable tool. What does that justify doing to the tool-abuse analysis?

A: Re-triage it instead of continuing to assume a tool-abuse path.

Extra: This does not clear injection, jailbreaks, or leakage through non-tool output channels.

---

Q: [Ch2 / EchoLeak] What does EchoLeak illustrate about the link between untrusted content and impact?

A: Outsider-supplied content can lead an assistant to expose data it is authorized to access, if an exit path exists.

Extra: Review both access and egress; re-check the original Aim Labs post before quoting exploit-chain specifics.
