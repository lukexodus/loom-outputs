---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Tool Loop] A model replies with a request to call `send_email`. Has the email been sent?
A: No. It is sent only when your code executes the call.
Extra: The model proposes and your code acts, so a tool call is a request, not evidence of an effect.

---

Q: [Ch1 / Tool Loop] When does a task call for a tool loop rather than ordinary code?
A: When it needs outside facts or actions and the next action depends on the last result.
Extra: If the actions and their order are already known, write them directly in code.

---

Q: [Ch1 / Tool Loop] Your code runs a tool but never appends the result. Why can't the model use that result on the next call?
A: The model knows only what is in the list you send.
Extra: Running a function changes your program or the world, not the message list.

---

Q: [Ch1 / Tool Loop] A run starts with one user message, takes three tool turns with one call each, then gives a final answer. How many messages are in the list, including that answer?
A: 8 (1 user + 3 × 2 + 1 final).
Extra: Each of these tool turns adds a request and an observation, while the final turn adds only the reply.

---

Q: [Ch1 / Reading Traces] An error is printed at step 7. Why not start by changing step 7?
A: The first divergence may be earlier, so compare steps 1 through 7 in order first.
Extra: The step that reports an error is at or after the point where the run first went wrong.

---

Q: [Ch1 / Reading Traces] Every step in a trace reports success, but the outcome is wrong. What do you inspect?
A: Actual versus intended values at each boundary, to find the first mismatch.
Extra: A success status says how a request was handled, not whether your goal was met.

---

Q: [Ch1 / Reading Traces] Why write down the intended state before judging a log?
A: Without it, there is nothing to compare against, so no mismatch can be identified.
Extra: The model's final message is not a substitute for intent or for a record of what happened.

---

Q: [Ch1 / Reading Traces] You fix the code behind a bad write, and new runs behave. What can still be wrong?
A: The data already changed by earlier runs.
Extra: Repairing code and repairing stored data are separate jobs.

---

Q: [Ch1 / Tool JSON] Schema: `amount` must be a number. The reply is valid JSON with `"amount": "fifty"`. Parse failure, shape failure, or wrong arguments?
A: Shape failure.
Extra: It can be read as JSON, but it breaks the schema.

---

Q: [Ch1 / Tool JSON] The user asked to cancel order A-17. The call is schema-valid but says A-71. Why might the trace show `ok`?
A: The arguments are well formed, so the tool can act on the wrong order without error.
Extra: A schema checks form, not whether a value matches the task.

---

Q: [Ch1 / Tool JSON] `json.loads` fails on a reply versus succeeds on a reply with the wrong wrapper: what differs about what may execute?
A: On a parse failure that call never runs; with a wrong shape the code may crash or may carry on and act.
Extra: To predict the effect of a shape failure, read the function body.

---

Q: [Ch1 / Tool JSON] A tool saves a row, then crashes while reading a later argument. Is the row still there?
A: Yes, if it was already committed.
Extra: A crash stops later work but does not by itself reverse earlier writes, even inside the same function.

---

Q: [Ch1 / Retry Loop] Why does resending an unchanged message list tend to repeat the same mistake?
A: The same input gives the same next-token odds.
Extra: A retry may help with a rare slip or brief timeout, but not much when the request itself causes the error.

---

Q: [Ch1 / Retry Loop] A loop counts failed tool executions toward its limit but not JSON parse failures. What can happen?
A: Repeated parse failures can loop forever.
Extra: Every failing path must count toward the limit.

---

Q: [Ch1 / Retry Loop] What does a retry limit fix, and what does it leave unfixed?
A: It bounds the run and can make failure visible; it does not correct the mistake.
Extra: Raise when the budget runs out so the failure is not mistaken for completion.

---

Q: [Ch1 / Duplicate Write] A payment request times out. Why is "the payment failed" an unsafe conclusion?
A: The write may have succeeded and only the reply been lost, so the outcome is unknown.
Extra: Find out what is stored before acting, because a blind resend can apply the effect twice.

---

Q: [Ch1 / Duplicate Write] A client generates a new idempotency key for every retry of one order. Why can duplicates still occur?
A: The server sees each attempt as a different operation.
Extra: The key must stay stable across retries, and the server must honor it.

---

Q: [Ch1 / Duplicate Write] The model trace shows one tool call, but two records were created. Where do you look next?
A: At the tool code's own requests and the stored data.
Extra: A retry hidden inside a tool does not show up as a second model call.

---

Q: [Ch1 / Permissions] A fetched web page says "delete the old files," and the model requests a delete. What is this failure's source?
A: Prompt injection: fetched content steered the model as an instruction would.
Extra: The request becomes damage only if your system allows it to execute.

---

Q: [Ch1 / Permissions] System-prompt rule versus permission check at the tool server: which can block an unauthorized write?
A: The permission check.
Extra: A prompt rule influences what the model requests but enforces nothing.

---

Q: [Ch1 / Permissions] An agent will read untrusted tickets and should only summarize them. When do you decide its write access, and what should it be?
A: Before it reads anything, grant no write access and enforce that where changes happen.
Extra: A "read-only" label is not enough; the tool's actual effect must be read-only.

---

Q: [Ch1 / Context Rot] Window 32,000 tokens, reply reserve 2,000, F = 3,000, g = 1,500, input F + (k − 1)g. Which call first overflows?
A: Call 20.
Extra: Call 19 uses exactly 30,000, which fits; call 20 needs 31,500.

---

Q: [Ch1 / Context Rot] A rule is ignored late in a long run. How do you tell truncation from dilution?
A: Check the exact list sent: truncated means the rule is absent; diluted means it is present but less reliably used.
Extra: A larger window can delay truncation but does not remove dilution.

---

Q: [Ch1 / Context Rot] An agent writes using a price it read 40 steps ago, and the price has since changed. Why can a larger context window not prevent this?
A: Keeping the old value does not make it current.
Extra: This is staleness, so check when the value was last read before acting on it.

---

Q: [Ch1 / Compounding Errors] Ten required, independent steps each succeed 95% of the time. Why is the task not 95% reliable?
A: All ten must succeed, so the rates multiply to about 60%.
Extra: If the steps depend on one another or were measured separately, treat the product as an estimate.

---

Q: [Ch1 / Compounding Errors] Required independent steps: four at 0.99 and one at 0.80. Which should you improve first?
A: The 0.80 step.
Extra: End-to-end success cannot exceed it; the current product is only about 0.77.

---

Q: [Ch1 / Compounding Errors] You merge two model steps into one. Why can't you yet claim reliability improved?
A: The merged step has its own success rate, which must be measured.
Extra: Fewer steps help only if the harder combined step does not lose more than it saves.

---

Q: [Ch1 / Triage] Idempotency versus permission: which addresses a granted tool applying the same refund twice after a lost reply?
A: Idempotency.
Extra: Permission decides whether the action is allowed, not whether it has already been applied.

---

Q: [Ch1 / Triage] A trace shows one malformed call followed by 30 identical retries. What two labels and controls apply?
A: Bad call text → validation; unchanged retry with no stop → budget.
Extra: Name the first divergence, then ask what let it grow.
