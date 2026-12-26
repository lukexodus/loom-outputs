---
deck: Learning::aieng_05_production_llm_security_and_guardrail_engineering
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Request audit] A colleague says a prompt segment is safe because "it's from our database." What must you trace before accepting that?
A: Every route that writes that column, and who feeds each route.
Extra: Storage location says where text sits, not who authored it.

---

Q: [Ch01 / Request audit] A model summarizes a customer's email, and the summary is pasted into a later model call. Who counts as a writer of the summary?
A: Everyone who could write anything the summarizing model read, including the email sender.
Extra: Passing text through a model does not remove outside influence.

---

Q: [Ch01 / Request audit] During an audit, you cannot determine who can write to one segment's source. What is the correct move?
A: Stop, and resolve the writer list before treating the audit as complete.
Extra: Unknown writers are not the same as trusted writers.

---

Q: [Ch01 / Request audit] A query is correctly tenant-filtered. Why can its rows still carry an injection?
A: The filter limits which rows may be read, not who wrote their contents.
Extra: An outsider's message can be legitimately stored inside the correct tenant's records.

---

Q: [Ch01 / Planes] In a RAG agent, what is the difference between the control plane and the data plane?
A: The control plane chooses the operation, target and limits. The data plane is the content being worked on.
Extra: A shared token stream lets data-plane text influence control decisions.

---

Q: [Ch01 / Planes] Why are prompt delimiters not equivalent to SQL query parameters?
A: Parameters keep values from being parsed as commands, while delimiters are just more tokens the model reads.
Extra: Delimiters may help the model interpret content, but they enforce no separation.

---

Q: [Ch01 / Roles] A chat request has separate `system` and `user` messages. Why does that separation not create a permission boundary?
A: The chat template flattens them into one token sequence processed by the same network.
Extra: A role is a label that training teaches the model to weigh.

---

Q: [Ch01 / Roles] Trained instruction priority vs an authorization check: what differs when a forbidden request arrives?
A: Priority makes the model less likely to comply. The check refuses the forbidden action in code.
Extra: The check holds only on the routes that actually pass through it.

---

Q: [Ch01 / Roles] An injection succeeds with probability 1% per independent attempt. Roughly how likely is at least one success in 100 attempts?
A: About 63%.
Extra: $1-(0.99)^{100} \approx 0.63$. Small per-attempt odds add up when an attacker can retry.

---

Q: [Ch01 / Indirect injection] What distinguishes indirect from direct prompt injection?
A: In indirect injection, a third party's words reach the model through content that someone else's request or workflow brings in.
Extra: The attacker does not need access to the chat session.

---

Q: [Ch01 / Indirect injection] An outsider files a ticket with hidden instructions. A support lead asks an agent to summarize it, and the agent has the lead's CRM access. Which authority does the attack borrow?
A: The support lead's CRM permissions, as exercised through the agent.
Extra: The attacker is the ticket writer and the ticket is the carrier.

---

Q: [Ch01 / Indirect injection] An injected action passes the user's authorization check. Why is that not evidence the user wanted it?
A: Authorization shows the user is allowed to do it, not that the user asked for it.
Extra: Intent needs its own control, such as confirmation of the exact action and target.

---

Q: [Ch01 / Rendering sink] An assistant has no send tool, but its UI auto-loads Markdown images. How can private data still leave?
A: The model puts data in an image URL, and the renderer sends it when fetching the image.
Extra: Block or allowlist remote fetches in code. A renderer is an action sink.

---

Q: [Ch01 / Defense evaluation] A stricter system prompt is proposed to stop a harmful action. What one question exposes whether it is a boundary?
A: "What happens if the model does it anyway?"
Extra: If the effect still occurs, the wording changed the odds but enforced nothing.

---

Q: [Ch01 / Defense evaluation] A defense records 0 successes in 20 attacks. Why is "the success rate is 0%" wrong?
A: A small sample with no successes is still compatible with a substantial true success rate.
Extra: With independent, identically distributed trials, the one-sided 95% upper bound is about 14%.

---

Q: [Ch01 / Defense evaluation] All attack wordings were written before a defense was added. What important attacker behavior is untested?
A: Adapting the attack after seeing how the defense behaves.
Extra: The attacker moves second.

---

Q: [Ch01 / Defense evaluation] Why run a positive control before trusting an injection test that reports zero successes?
A: To show the test setup can produce and detect a success at all.
Extra: A broken retrieval path or detector can look exactly like a working defense.

---

Q: [Ch01 / Output handling] Why should model output be handled like a stranger's form submission?
A: People who can write into the context may have influenced it, so it carries no authority of its own.
Extra: Validate it where it becomes an action, query, rendered page or further spending.

---

Q: [Ch01 / Gates] A permission check covers the chat UI but not a background job that runs the same tool call. Which gate requirement is broken?
A: The gate must cover every route to the effect.
Extra: One unguarded path is enough to bypass a correct check elsewhere.

---

Q: [Ch01 / Gates] A tool checks access using a `tenant_id` argument generated by the model. Where should the tenant come from instead?
A: The server-held authenticated session.
Extra: Text in the context must not be able to change whose data is in scope.

---

Q: [Ch01 / Gates] A model proposes an operation that no policy rule covers. What should the gate do?
A: Refuse it.
Extra: A default of deny keeps a newly added operation from being permitted by accident.

---

Q: [Ch01 / Tenant isolation] Prompt instruction vs query filter: which can isolate tenants, and why?
A: The query filter, bound to the session, because other tenants' rows never enter the context.
Extra: The model cannot repeat rows it never received, assuming no other path supplies them.

---

Q: [Ch01 / Model as guard] What may a second model safely contribute to a permission decision?
A: A veto that can only block, never a grant that overrides code.
Extra: Its misses remain possible, so required rules still need code checks.

---

Q: [Ch01 / Gate testing] How can you test a code gate against a fully compromised model without calling any model?
A: Feed hostile tool calls or outputs directly to the gate and assert that the effect is refused.
Extra: This tests enforcement separately from how often the model can be fooled.

---

Q: [Ch01 / Blast radius] Model behavior vs granted capabilities: which mainly affects how often harm occurs, and which bounds how much?
A: Behavior affects how often. Capabilities bound how much.
Extra: Narrowing targets, amounts and call counts limits damage even when the model obeys an attacker.

---

Q: [Ch01 / Blast radius] An agent is strictly read-only. Why can it still cause consequential harm?
A: Its output can still disclose information, mislead a person or consume resources.
Extra: "Read-only" describes data writes, not every effect.

---

Q: [Ch01 / Tool chaining] A document search tool and a URL fetch tool each look low-risk alone. Why evaluate them together?
A: Private search results can be placed into the fetched URL and sent outside.
Extra: One tool's output can become another tool's input.

---

Q: [Ch01 / Blast radius] You are assessing a new untrusted source. What should you assume about the model before tracing the sinks?
A: Assume it obeys the source's writer.
Extra: This finds the worst case that code limits must contain, without relying on model refusal.
