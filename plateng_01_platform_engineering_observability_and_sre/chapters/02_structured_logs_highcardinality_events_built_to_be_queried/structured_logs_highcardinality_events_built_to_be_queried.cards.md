---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Structured events] Why can rewording a log message silently break a saved search?
A: The value is buried in a sentence, so the search depends on the exact text and can stop matching without raising an error.
Extra: A filter on a named field doesn't depend on how the sentence is phrased.

---

Q: [Ch2 / Structured events] Rewrite `"Payment of 500 pesos failed for user 42"` as a structured event.
A: `event=payment_failed user_id=42 amount_php=500`
Extra: Fixed meaning goes in `event`, variables get their own fields, units go in names and numbers stay numbers.

---

Q: [Ch2 / Stable fields] One service logs `duration_ms=900` and another logs `duration="0.9s"`. What happens to a filter for `duration_ms > 500`?
A: It silently misses the second service's slow requests.
Extra: A stable field keeps the same name, type, unit and meaning everywhere and over time.

---

Q: [Ch2 / Group] Ten equally loaded instances show a 2% total error rate. What could grouping by `instance` reveal that the total hides?
A: One instance could be failing 20% of its requests while the other nine fail none.
Extra: Totals average away a failing subset.

---

Q: [Ch2 / Request IDs] Two log lines are 3 ms apart. Why is that not enough to say they belong to the same request?
A: Concurrent requests interleave, so closeness in time is not membership.
Extra: A shared request ID on every related event establishes the link.

---

Q: [Ch2 / Request IDs] A downstream service receives a request that already has an ID. Why must it not create a new one?
A: A new ID splits one request's evidence into two unconnected sets.
Extra: Accept an incoming ID, create one only if none exists, and forward it on every call and retry.

---

Q: [Ch2 / Request context] Why is a global variable unsafe for holding the current request ID?
A: Concurrent requests share the slot, so one can overwrite another's ID.
Extra: The result is misattributed events, which can mislead more than a missing ID.

---

Q: [Ch2 / Request context] A reused worker logs a new background job under the previous request's ID. What was missed?
A: Resetting the context when the earlier work ended.
Extra: Reused threads and workers can retain state between units of work.

---

Q: [Ch2 / Request context] A request enqueues a job, but the worker's events have no request ID. What is the fix?
A: Put the ID in the job message and restore it into context in the worker.
Extra: Context must be carried explicitly across queues and threads.

---

Q: [Ch2 / Missing evidence] A search for a request ID in Service B returns nothing. What can you conclude?
A: Only that no matching events were found, not that B never received the request.
Extra: The ID may not have been forwarded, or the events may be delayed, dropped or sampled out.

---

Q: [Ch2 / Cardinality] A field can take millions of values, but only 3 appear in the last minute's events. What is its cardinality for that set?
A: 3.
Extra: Cardinality counts distinct values within a chosen set of events.

---

Q: [Ch2 / Identifiers] For finding patterns across requests, how does `user_id` differ from `request_id`?
A: `user_id` can group many requests, while `request_id` isolates one and forms no groups by itself.
Extra: Higher cardinality is not automatically more useful.

---

Q: [Ch2 / Wide events] Why put `build_id`, `region` and `outcome` on the same event?
A: So their conditions can be combined in one filter or grouping.
Extra: Fields on separate events can be combined only if the events can be joined.

---

Q: [Ch2 / Failed shares] Build B accounts for 80% of failed requests. Why does this not yet implicate B?
A: B may also serve 80% of all requests, so compare each build's failed share.
Extra: That needs `build_id` on successes too. Even an unusual share is a lead, not a proven cause.

---

Q: [Ch2 / Recording cost] Why is "a field with millions of values is too costly to record anywhere" wrong?
A: A value in an event costs its bytes, and any extra cost depends on how it is indexed and compressed.
Extra: Recording a high-cardinality value and indexing it are separate decisions.

---

Q: [Ch2 / Log volume] At 1,000 requests/s, 5 lines per request and 400 bytes per line, what is the log output rate?
A: 2 MB/s.
Extra: $P = \lambda \times n \times s$, which is about 172.8 GB per day at this rate.

---

Q: [Ch2 / Backlog] An empty 60 MB buffer receives 2 MB/s and drains 1.5 MB/s. When does it fill?
A: After 120 s.
Extra: Time to fill is $B/(P-C)$, so only the excess over drain capacity accumulates.

---

Q: [Ch2 / Backlog] With output at 2 MB/s, capacity at 1.5 MB/s and a full, discarding buffer, what fraction of output is lost?
A: 25%.
Extra: $(P-C)/P$. The loss leaves holes in the evidence.

---

Q: [Ch2 / Backlog] A new error line enters behind a 60 MB backlog draining at 1.5 MB/s. How long is its wait?
A: 40 s.
Extra: Wait is backlog divided by $C$, so evidence can be complete but too late to act on.

---

Q: [Ch2 / Amplification] How can logging amplify an overload when a full buffer makes writers wait?
A: Requests slow down, clients time out and retry, and the retries produce still more lines.
Extra: Log lines are work done by the service.

---

Q: [Ch2 / Full buffer] A logger avoids both discarding and blocking by queuing everything in memory. What is the risk under sustained $P > C$?
A: Memory grows until the process can be killed for running out of memory.
Extra: A larger buffer only delays the problem while output still exceeds capacity.

---

Q: [Ch2 / Levels] Why can leaving debug logging on cause *error* events to go missing?
A: The extra lines can create a backlog that delays or discards everything behind it, errors included.
Extra: The level describes seriousness; the threshold decides what gets written.

---

Q: [Ch2 / Sampling order] Why check whether an event is an error before checking whether it wins the 1-in-N slot?
A: So errors are never sampled out.
Extra: This protects only events marked as errors that also reach storage.

---

Q: [Ch2 / Sample weights] You store all 200 errors and 1,000 successes sampled at 1 in 10. What is the estimated error rate?
A: About 2% (200 of an estimated 10,200).
Extra: Counting stored events directly gives about 16.7%, because errors and successes had unequal keep chances.

---

Q: [Ch2 / Sampling limits] At 1-in-10 random sampling, why might a user's 5 successful requests be invisible?
A: The chance that none is stored is $0.9^5$, about 59%.
Extra: Weighting gives estimates, which are unreliable for small groups.

---

Q: [Ch2 / Allow-list] Only allowed fields are written. Can a password typed into an allowed `reason` text field still leak?
A: Yes, because an allow-list checks field names, not values.
Extra: Restrict fields such as `reason` to short, fixed codes.

---

Q: [Ch2 / Sensitive data] Why is a secret in an error event especially exposed under "keep every error" sampling?
A: It is stored on every such failure that reaches storage.
Extra: Sampling is not a protection for sensitive data.

---

Q: [Ch2 / Canonical event] You want to add `log("cache miss")` inside a request handler. What should you consider first?
A: Recording it as a field, such as `cache_hit=false`, on the request's canonical event.
Extra: One request in one service yields one event that can be queried across all those fields.

---

Q: [Ch2 / Canonical event] Why is a single "request started" line not enough?
A: It cannot say how long the work took, how it ended or what error occurred.
Extra: Wrap the unit of work and emit when it ends.

---

Q: [Ch2 / Outcome default] Why must `outcome` never start as success?
A: A skipped or swallowed failure would then be reported as success.
Extra: Set success only on evidence. The units use both `unknown` and `failed` as the starting value, so pick one vocabulary and keep it stable.

---

Q: [Ch2 / Emit path] What are the separate jobs of `except` and `finally` in the request wrapper?
A: `except` records the failure; `finally` emits the event.
Extra: Emitting from `finally` covers both success and failure paths.

---

Q: [Ch2 / Hung calls] A downstream call hangs with no timeout. Why is there no canonical event yet?
A: Execution has not reached `finally`.
Extra: Give each downstream call a timeout, and time it in `finally`.

---

Q: [Ch2 / Killed processes] How can you detect requests whose process was killed before it could emit an event?
A: Compare the number of events with an independent count of requests sent.
Extra: A killed process does not run `finally`, so the absence has to be checked separately.

---

Q: [Ch2 / Server vs client] The server's event says success, but the user saw a timeout. How can both be true?
A: The server finished after the client had already given up.
Extra: Server-side success does not prove the response was received.

---

Q: [Ch2 / Semantic failure] Every event says `ok`, but users report empty search results. What instrumentation is missing?
A: A record of what the result contained, such as `result_count`.
Extra: Technical completion does not show that the user got a useful result.

---

Q: [Ch2 / Deploy diagnosis] The new build looks worse than the old one. Why also group by request properties?
A: To see whether the failures are confined to certain requests, or whether the builds received different traffic.
Extra: "The new build is bad" is a starting point for diagnosis.

---

Q: [Ch2 / Done criterion] Log lines now appear after you instrument a service. What shows the instrumentation is done?
A: The target query returns the known correct answer.
Extra: First check event counts against requests sent, and confirm queried fields are present with consistent names and types.
