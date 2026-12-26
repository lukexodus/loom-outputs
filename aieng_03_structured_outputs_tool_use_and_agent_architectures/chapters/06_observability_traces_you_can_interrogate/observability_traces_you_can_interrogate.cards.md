---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Spans] A log prints "search started" and then "send email". Why can't you conclude that the email was sent from inside the search step?
A: Order is not containment. Only a parent link records that one step happened inside, or was launched by, another.
Extra: The same printed lines can come from different trees that need different fixes.

---

Q: [Ch06 / Spans] Two runs write spans into one log at the same time. What separates them: the trace ID or the parent link?
A: The trace ID.
Extra: The trace ID groups one run. Parent links arrange the steps within it.

---

Q: [Ch06 / Spans] A write-to-database span ends in `error`. What can you conclude about whether the database changed?
A: Nothing yet. The outcome is unknown until you check.
Extra: A write can succeed and its reply can then be lost.

---

Q: [Ch06 / Instrumentation] Why does a span's outcome start as `crashed` instead of `ok`?
A: So that `ok` must be earned. An unexpected exit is then not recorded as success.
Extra: [Inference] The `finally` block can only record the right outcome if the default is safe.

---

Q: [Ch06 / Instrumentation] A log contains a span's START record but no END record. Why is it useful that START was written before the work?
A: It still shows that the step was attempted.
Extra: [Inference] A hard process kill can stop `finally` from running, so treat the outcome as unknown.

---

Q: [Ch06 / Instrumentation] You add a permission check before `send`, but only `send` is wrapped in a span. What goes missing from the trace?
A: Calls that the check rejects.
Extra: Put the check inside the span, because rejected calls never reach `send`.

---

Q: [Ch06 / Instrumentation] A tool returns normally with `isError` set. Should the wrapper mark the span `ok` because nothing was raised?
A: No. The wrapper must inspect the result for failure signals.
Extra: `False` or an unexpected zero rows can signal failure in the same quiet way.

---

Q: [Ch06 / Instrumentation] A call fails and is retried. One span for both tries, or one span each?
A: One span each.
Extra: [Inference] A shared span would hide what happened on each attempt.

---

Q: [Ch06 / Redaction] You need to tell whether two runs emailed the same address, without storing the address. What do you record?
A: A keyed fingerprint of the address.
Extra: It is still linkable, so it is not anonymous. Record the key version too.

---

Q: [Ch06 / Redaction] Two payments to different accounts have identical fingerprints because both account numbers were first replaced with `[REDACTED]`. What was done in the wrong order?
A: Redaction happened before fingerprinting.
Extra: Fingerprint the original value with the key, then drop the raw text.

---

Q: [Ch06 / Redaction] A developer adds a new field that nobody has classified. Why is an allowlist safer here than a list of banned fields?
A: The allowlist drops the new field by default.
Extra: [Inference] A banned list lets it through until someone remembers to add it.

---

Q: [Ch06 / Replay] A replay uses all the recorded model replies and tool results, yet takes a different branch at an expiry check. What was probably not recorded?
A: The clock value the check used, or the check's verdict.
Extra: [Inference] A code change between the run and the replay could also cause this, so compare versions.

---

Q: [Ch06 / Replay] A code replay with recorded model replies passes. Does this show the model would reply the same way today?
A: No. It tests your harness code.
Extra: [Inference] Based on observed patterns, model replies can differ between calls, and replay never asks the model again.

---

Q: [Ch06 / Write links] Two write spans have different span IDs. Which identifier tells you whether they were one intent retried or two intents?
A: The idempotency key.
Extra: The span ID names the attempt, and the journal ID names the durable record.

---

Q: [Ch06 / Latency] Nine calls take 1 s each and one takes 21 s. Why is "the average is 3 s" a poor description of a typical call?
A: One slow call pulls the average up. The median is 1 s.
Extra: Ask for the count, median and p95 (the time that about 95% of calls finish within).

---

Q: [Ch06 / Latency] A run does A (2 s), then B (5 s) and C (3 s) in parallel, waiting for both, then D (1 s), with no gaps. B drops to 1 s. How much time does the run save?
A: 2 s. It falls from 8 s to 6 s.
Extra: C becomes the slowest branch, so the critical path (the chain that sets total time) moves.

---

Q: [Ch06 / Latency] Why does removing timed-out calls from latency statistics make a tool look better than it is?
A: It removes some of the longest waits that runs actually experienced.
Extra: [Inference] A timeout's recorded duration is only a lower bound on how long the work might have taken.

---

Q: [Ch06 / Tokens] With append-only history, three model calls have inputs of 1,000, 1,500 and 2,500 tokens. How many input tokens were re-sent?
A: 2,500.
Extra: Total input (5,000) minus the last input (2,500).

---

Q: [Ch06 / Tokens] Why can a smaller block added early cost more than a larger block added late?
A: The early block is re-sent on more later calls.
Extra: [Inference] In s × (n − j), read s as block size, n as total model calls and j as the step that added the block.

---

Q: [Ch06 / Cost] Over the same 100 requests, setup X costs $10 with 80 verified successes, and setup Y costs $6 with 40. Which is cheaper per success?
A: X, at $0.125 against $0.15 for Y.
Extra: Spend includes failed runs, while the success count includes only verified successes.

---

Q: [Ch06 / Caching] Your request starts with a timestamp that changes on every call, and cached tokens are zero. Why is the timestamp the first suspect?
A: It changes the start of the request, so the prefix never matches.
Extra: [Inference] Based on observed patterns of provider caching. Confirm any fix from recorded usage.

---

Q: [Ch06 / Cost] A proposed reviewer model sees only the worker's own answer. What should you ask for before paying for it?
A: Outside evidence it can check against, followed by proof that verified successes rise.
Extra: [Inference] Based on observed patterns, a reviewer without new evidence may accept the same mistakes.

---

Q: [Ch06 / Attribution] A permission check shows red because it blocked a forbidden delete. Is this span the failure?
A: No. It correctly blocked the action.
Extra: Ask which rule was broken, and by which component.

---

Q: [Ch06 / Attribution] Every span is green but the final total is wrong. Where do you start looking?
A: Where the bad value first appears.
Extra: `ok` means a step ended normally, not that its value was correct.

---

Q: [Ch06 / Attribution] A model chose the wrong date. What must you check before blaming the model?
A: That it actually received the information it needed, under a clear rule.
Extra: Passing this check does not prove the model was at fault. You still need the broken rule and the record.

---

Q: [Ch06 / Attribution] A tool returned bad data, and a required validator let it through. You fix the tool. Why is the job unfinished?
A: The barrier that missed the bad data is still broken.
Extra: [Inference] The next bad value from any source could pass the same way.

---

Q: [Ch06 / Attribution] Why not ask the model to explain what went wrong and accept its answer as the root cause?
A: A plausible explanation is not proof. Use the recorded values.
Extra: [Inference] Based on observed patterns, a model can give a convincing account that does not match what happened.

---

Q: [Ch06 / Run metrics] Of 100 runs started, 70 are verified successes, 20 claim "done" but fail the check, and 10 run out of budget. What is the task success rate?
A: 70%.
Extra: The denominator is all runs started, and a claim of "done" does not count.

---

Q: [Ch06 / Run metrics] Task success is steady, but retries, cost and exhaustion are rising. What kind of step errors would you suspect?
A: Caught errors that trigger more attempts.
Extra: [Inference] This is a hypothesis to check in traces. A normal success rate does not show the steps are healthy.

---

Q: [Ch06 / Alerts] An alert reads "task success below 80% over one hour". What essential part is missing?
A: The first action to take.
Extra: A shorter window would react faster but wobble more.

---

Q: [Ch06 / Alerts] The failure-rate graph has received no data for an hour. Why is this not the same as zero failures?
A: Missing data says nothing about whether runs succeeded.
Extra: [Inference] The service or the logging may have stopped, so check both.
