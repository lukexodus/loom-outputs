---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Span Tree] Spans from several services arrive at the backend out of order. Why can it still rebuild who called whom?

A: Each span carries its trace ID, its own span ID and its parent's span ID.

Extra: Causality is written into the records, so neither arrival order nor timestamp order is needed to build the tree.

---

Q: [Ch04 / Missing Spans] Why is a lost leaf span harder to notice than a lost parent span?

A: A lost parent leaves orphaned children, while a lost leaf leaves nothing pointing to it.

Extra: A cleanly printed tree therefore does not prove the trace is complete.

---

Q: [Ch04 / Retry Amplification] Three nested layers each make up to 3 total attempts. If the bottom dependency always fails, how many calls can one request send to it?

A: 27 (3 × 3 × 3).

Extra: Attempts multiply across layers, so a trace full of repeated leaf spans is a sign of load amplification.

---

Q: [Ch04 / Self Time] A parent runs from 0 to 100 ms. Its children run from 10 to 60 ms and from 30 to 80 ms. What is the parent's self time?

A: 30 ms.

Extra: The children jointly cover 10 to 80 ms, so subtract 70 ms. Adding their durations would count the overlap twice.

---

Q: [Ch04 / Self Time vs CPU Time] A span has 200 ms of self time. Why can't you conclude that it used 200 ms of CPU?

A: Self time only means that no child span covers that period.

Extra: The time could be computation, lock or pool waiting, or work that was never instrumented.

---

Q: [Ch04 / Critical Path] Two calls start together and take 300 ms and 250 ms. The parent waits for both. You cut the slower one by 100 ms and nothing else changes. How much does the parent save?

A: 50 ms.

Extra: After the change the 250 ms branch finishes last and becomes the critical path.

---

Q: [Ch04 / One Trace vs p99] A fix would save 80 ms in one slow trace. Why might p99 improve by much less?

A: Other slow requests may have different critical paths.

Extra: One trace explains one request, while p99 depends on the whole distribution.

---

Q: [Ch04 / traceparent] One trace passes from service A to service B. Which ID stays the same, and which one does B newly create?

A: The trace ID stays the same, and B creates its own span ID.

Extra: The incoming parent ID names A's outbound span, so B records it as its parent.

---

Q: [Ch04 / Sampled Flag] What does a set sampled flag in an incoming `traceparent` tell the callee, and what does it not guarantee?

A: It says the caller recommends recording. It does not guarantee that the trace will be recorded or kept.

Extra: The callee's sampling policy and later export or storage failures still apply.

---

Q: [Ch04 / Header Forwarding] A service copies the incoming `traceparent` unchanged onto its outbound call. What breaks in the tree?

A: The downstream span gets the wrong parent: the upstream caller's span instead of this service's outbound span.

Extra: The matching trace ID hides the fault, so inspect parent links as well.

---

Q: [Ch04 / Extract] The header arrives correctly and the service calls `extract`, yet its span starts a new trace. What should you check?

A: Check that the extracted context is passed to the span start, for example with `context=`.

Extra: `extract` returns a context; calling it does not by itself make that context current.

---

Q: [Ch04 / Test Isolation] Why can a single-process propagation test pass even though no header is sent?

A: The receiver can inherit the sender's current context directly in memory.

Extra: Isolate the receiver from the sender's context so that the carrier is the only link.

---

Q: [Ch04 / Span End] Why can an early-return path that never ends its span distort latency percentiles?

A: That span is never exported, so its whole class of requests is missing from the data.

Extra: Use a context manager or `finally` so every exit path ends the span.

---

Q: [Ch04 / API vs SDK] An application calls the OpenTelemetry tracing API correctly, but no SDK is configured. What gets recorded?

A: Nothing.

Extra: By default the API is a no-op; the SDK supplies recording and export.

---

Q: [Ch04 / HTTP Status] A server returns 404 to a client. How should the status differ between the SERVER span and the CLIENT span?

A: The SERVER span stays `Unset`; the CLIENT span should be `Error`.

Extra: Status is judged from the span's role: the server handled the request, while the client's operation failed.

---

Q: [Ch04 / Span Name vs Attribute] Where should a specific order ID go, in the span name or in an attribute, and why?

A: In an attribute, so that span names stay low-cardinality.

Extra: Stable names let many executions of one operation be grouped and compared.

---

Q: [Ch04 / Collector Pipelines] An exporter is defined in the Collector configuration but receives no data. It is not listed in any pipeline. Why does that explain it?

A: Only components listed in a pipeline are used.

Extra: Defining a component configures it; listing it in a pipeline connects it to the data flow.

---

Q: [Ch04 / Export Backpressure] The Collector stays unreachable while the application keeps producing spans. What happens once the export queue is full?

A: Further spans are dropped.

Extra: A bounded queue protects application memory at the cost of telemetry.

---

Q: [Ch04 / Queues] A producer publishes a job and a separate worker consumes it. What must the producer do so the worker can join the trace?

A: Inject the context into the message metadata while the producer span is current.

Extra: Across a queue, context travels only if the message carries it, and every hop must preserve or replace it.

---

Q: [Ch04 / Parent vs Link] One operation processes 50 messages from different traces. Why use span links instead of choosing a parent?

A: Links can record all 50 causes, while a span can have only one parent.

Extra: A different trace ID in batched work is therefore not proof that propagation failed.

---

Q: [Ch04 / Thread Pools] In Python, work is sent with `ThreadPoolExecutor.submit` without threading instrumentation or manual context transfer. Why is the task's trace context unreliable?

A: `submit` does not automatically carry the caller's current context to the task.

Extra: Capture the context at submission, apply it inside the task and restore it afterward so reused workers do not leak it.

---

Q: [Ch04 / Stale Context] A long-running worker's traces look connected, but new jobs appear under an old request. What is the likely cause?

A: The worker is still using context from earlier work.

Extra: Extract or attach context for each job; a connected tree can still be causally wrong.

---

Q: [Ch04 / Async Success] A request's trace is short and successful. Why does that not prove its queued work succeeded?

A: The work can run, and fail, after the request has already returned.

Extra: Check the consumer's spans and logs, including any linked trace.

---

Q: [Ch04 / Head vs Tail Sampling] You want to keep traces that end in errors. Why choose tail sampling over head sampling?

A: Tail sampling decides after it has seen the outcome.

Extra: The price is holding spans while waiting, and late or missing spans can still leave gaps.

---

Q: [Ch04 / Tail Sampling Capacity] At a steady 2,000 new traces per second, the decision wait rises from 30 s to 60 s. Roughly what happens to the number of traces held?

A: It doubles, from about 60,000 to about 120,000.

Extra: Held traces are roughly arrival rate × wait, so either increase can overflow the buffer.

---

Q: [Ch04 / Sampling Bias] A policy keeps all error traces and 1% of successful ones. Of 1,000 requests, 10 fail. Why can't the stored error share estimate the real error ratio?

A: Storage holds about 10 errors and 10 successes, so it shows about 50% errors against a real 1%.

Extra: Use metrics recorded before sampling, or correct for the known sampling rates.

---

Q: [Ch04 / Exemplar vs Label] Why attach a trace ID to a metric measurement as an exemplar instead of a label?

A: A trace ID label would create a new time series for almost every request.

Extra: An exemplar gives one sample to follow, though its trace may have been discarded or expired.

---

Q: [Ch04 / Traces vs Logs] You follow an exemplar from a slow latency bucket to a trace. What different question do the trace and its logs each help answer?

A: The trace shows where the time went; the logs can show why.

Extra: Check more requests before treating one example's cause as the general one.

---

Q: [Ch04 / Broken Trace] A trace ends at a CLIENT span although the callee handled the request. What should you search for first?

A: Search by request ID for the callee's spans in a separate trace.

Extra: Finding a second trace points to lost context; finding no spans points you to emission, sampling or export.

---

Q: [Ch04 / CLIENT vs SERVER] A CLIENT span lasts 480 ms and its SERVER child lasts 120 ms. Why not report 360 ms of network delay?

A: The difference can also include pool waits, retries and queueing before the server span starts.

Extra: Label the remainder unexplained until evidence identifies its cause.

---

Q: [Ch04 / Visibility vs Latency] You repair propagation and the trace is now whole. What has been fixed, and what may remain?

A: Visibility is fixed; the latency problem may remain.

Extra: Propagation shows where to investigate but does not by itself remove the delay.
