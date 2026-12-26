---
deck: Learning::aieng_05_production_llm_security_and_guardrail_engineering
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / CFI vs DFI] An agent must read an invoice and make one payment. Injected text changes the account number, but the calls stay the same. What failed?
A: [Inference] Data-flow integrity. Control-flow integrity held.
Extra: CFI protects which calls happen; DFI protects what goes into protected arguments.

---

Q: [Ch05 / Plan timing] Why must the plan be fixed before any untrusted content is read?
A: So that content cannot influence which calls happen, in what order, or how many.
Extra: If the planner reads untrusted content, the CFI claim is void.

---

Q: [Ch05 / Prompt vs enforcement] Why does "Stick to your plan" in a system prompt not provide CFI?
A: [Inference] The model may still deviate, and the prompt cannot reject an off-plan call.
Extra: [Inference] CFI needs code that checks each call against the fixed list.

---

Q: [Ch05 / Action selector vs plan-then-execute] In which pattern does the model get no feedback from the actions it chooses?
A: Action selector. Plan-then-execute lists the calls first and may read results afterwards.
Extra: [Inference] Those later results can still shape argument values, even when the call list is enforced.

---

Q: [Ch05 / Dual LLM vs checker] Model B reviews Model A's tool calls, and both read the raw incoming email. Is this dual-LLM?
A: [Inference] No. Untrusted text still reaches the context that causes actions.
Extra: The test is who receives untrusted text and who can cause actions, not how many models there are.

---

Q: [Ch05 / Quarantined reader] Why does the quarantined reader get no powers?
A: It reads attacker-writable text, so a hijacked reader must be unable to act directly.
Extra: Its output is still untrusted and needs controls downstream.

---

Q: [Ch05 / Feedback paths] The planner never sees document bodies, but its history includes titles the reader extracted from them. Is the split intact?
A: [Inference] No. Those titles carry untrusted content back to the planner.
Extra: Check history, titles, errors and summaries as return paths.

---

Q: [Ch05 / Rendering] The planner/reader split is intact, but the chat UI auto-fetches an image URL found in reader output. Why can data still leak?
A: [Inference] Rendering acts as an outbound send that the split does not control.
Extra: Treat an auto-fetching renderer as a tool that needs its own policy.

---

Q: [Ch05 / Tenant isolation] What must isolate tenants instead of "Only use tenant A's data" in a prompt?
A: Authorization in code before retrieval, using the identity from the login session.
Extra: [Inference] Once another tenant's text is in context, the model may disclose it.

---

Q: [Ch05 / Handles: move vs know] A workflow must branch on what an untrusted invoice says. How can this work without showing the planner the value?
A: [Inference] The reader returns a narrow, validated value, and code takes the branch.
Extra: The attacker may still steer which allowed branch runs.

---

Q: [Ch05 / Handles as destinations] A handle holds an email address extracted from an untrusted document. May it fill `send.to`?
A: No. Take the destination from a trusted source.
Extra: A handle hides a value from the planner; it does not make the value trustworthy.

---

Q: [Ch05 / Handle naming] Why name handles from a counter instead of from the document's title?
A: [Inference] A content-derived name would expose untrusted text to the planner.
Extra: Nothing derived from untrusted content should reach the planner.

---

Q: [Ch05 / Error paths] A tool fails and `str(e)`, containing document text, is returned to the planner. What security property broke?
A: [Inference] Planner isolation: the exception became a path for untrusted text.
Extra: Return redacted errors, and cap retries if the planner repairs plans.

---

Q: [Ch05 / Closed types] A reader field is declared `"type": "string"` but only needs to say whether a refund was requested. What should replace it?
A: A boolean.
Extra: A schema enforces only what it says; an open string can carry instructions.

---

Q: [Ch05 / Patterns] A field's regex allows any run of letters, spaces and punctuation. Is the channel closed?
A: [Inference] No. It can still carry whole sentences.
Extra: Flag remaining free text and keep it away from models with tools or private data.

---

Q: [Ch05 / Valid vs true] A reader's invoice amount passes validation. Why is it still unsafe to assume it is correct?
A: Validation checks shape, and the attacker may have chosen a well-formed false value.
Extra: A trusted second source, such as a purchase order, can make some claims checkable.

---

Q: [Ch05 / Loop bounds] A reader returns an integer that sets how many emails to send. What must code enforce besides the type?
A: An upper bound.
Extra: A valid integer can still cause an unacceptable number of actions.

---

Q: [Ch05 / Record access] A reader returns a correctly formatted customer ID. What must code confirm before the lookup?
A: That this session is allowed to access that record.
Extra: Correct format is not permission.

---

Q: [Ch05 / Model-produced data] Your model rewrites an untrusted email into a clean summary. What labels does the summary carry?
A: Every label of every input to that model call.
Extra: Rewriting text does not remove its origin.

---

Q: [Ch05 / Stored taint] A summary of an untrusted email is saved in your database and loaded next week. Is it now trusted?
A: No. Its labels must be saved and restored with it.
Extra: Where a value is stored does not tell you who could write it.

---

Q: [Ch05 / Labels vs enforcement] A value is correctly labeled as untrusted. Why might a dangerous send still happen?
A: No code checks the label before the tool runs.
Extra: A label records information; a policy acts on it.

---

Q: [Ch05 / Integrity vs confidentiality] A salary comes from a database only HR can write. It is about to be emailed to an outside vendor. Which label should block it?
A: [Inference] Confidentiality: the vendor is not a permitted reader.
Extra: A trustworthy value can still be private.

---

Q: [Ch05 / Combining readers] Value X is readable by {Ana, Ben}; value Y by {Ben, Cy}. Who may read a result derived from both?
A: Only Ben.
Extra: Readers intersect, while sources union.

---

Q: [Ch05 / Choice dependency] An untrusted email determines which document is fetched from a trusted store. Does the result depend on the email?
A: Yes. The choice of document is part of the dependency.
Extra: Influence can pass through selection even when no text is copied.

---

Q: [Ch05 / Policy vs tracking] Dependency tracking is perfect, but the policy check returns "allow" too early. What happens?
A: A forbidden value can still be sent.
Extra: Tags only describe the value; the policy decides what may happen.

---

Q: [Ch05 / Unchecked tools] In the lab's toy interpreter, you add a send tool with no entry in `policies`. What happens?
A: It runs freely.
Extra: Test every tool that sends or changes something.

---

Q: [Ch05 / Branches] Why is adding `if` to a straight-line plan interpreter more than a syntax change?
A: [Inference] The condition influences which calls run, so that dependency must be tracked too.
Extra: Tracking only copied values would miss influence through control flow.

---

Q: [Ch05 / Side channels] A later request is sent only if an earlier step on private data succeeds. What can an outside observer learn despite hidden values?
A: [Inference] Whether that step succeeded, which may reveal something about the private data.
Extra: Capability tags do not remove all side channels.

---

Q: [Ch05 / Trace replay] After a redesign, an old injection payload fails. Why is that weak evidence of safety?
A: [Inference] The payload may never have reached a model, leaving new paths untested.
Extra: Replay old traces and write payloads aimed at the current design.

---

Q: [Ch05 / Non-model paths] A system splits planner from reader, but its answer cache is shared across tenants and keyed only by question. Are tenants isolated?
A: [Inference] No. The cache can return one tenant's answer to another.
Extra: Model separation does not close leaks in caches or search.

---

Q: [Ch05 / Content-only deception] All calls and recipients are correct, but an untrusted document makes the user's summary state a false deadline. What attack remains?
A: Content-only deception.
Extra: CFI constrains actions; it does not establish truth.

---

Q: [Ch05 / Data-dependent control flow] A fixed plan escalates a ticket if the reader returns `urgent=true`. Can ticket text still influence actions?
A: Yes. It can steer which planned branch runs.
Extra: The plan and checks limit that influence but do not remove it.

---

Q: [Ch05 / Utility tradeoff] Why does "Do whatever this email asks" conflict with strict isolation?
A: [Inference] The task requires untrusted text to choose actions, which isolation is meant to prevent.
Extra: Restricting influence also gives up some useful tasks.

---

Q: [Ch05 / Exceptions] A team lets one untrusted value influence an action to recover a useful feature. What two things must they do about the risk?
A: Bound the worst case and test that the bound holds.
Extra: An exception should have a known limit on the damage it allows.
