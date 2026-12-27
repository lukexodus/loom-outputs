---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Trace Autopsy: symptom, trigger, root cause] A traffic spike makes a service stall because it holds a lock across a slow call. Which part is the root cause, and which is the trigger?
A: Holding the lock across the slow call is the root cause. The spike is the trigger.
Extra: Removing today's trigger leaves the flaw in place for another trigger to expose. The stall you observed is the symptom.

---

Q: [Ch1 / Trace Autopsy: layer hypothesis] You suspect a particular layer and can name the mechanism and the evidence you expect. What must you add before testing it?
A: An observation that would rule the hypothesis out.
Extra: Without one, almost any result can be read as support.

---

Q: [Ch1 / Trace Autopsy: transport vs application] A client's request bytes were acknowledged by TCP, but no application reply arrived. What can you conclude about whether the request was handled?
A: Nothing. It may or may not have been handled.
Extra: A TCP acknowledgment comes from the receiving transport stack. Only the application can report the outcome of its work.

---

Q: [Ch1 / Trace Autopsy: early OK] A leader replies OK before a majority has stored a write, then a network partition cuts it off. Why can the acknowledged write disappear?
A: The majority side can continue without ever having the write, and it can later be discarded from the old leader.
Extra: An OK should be sent only once the write meets the durability condition it promises.

---

Q: [Ch1 / Trace Autopsy: replicas vs durability] A server replies OK while the data exists only in volatile memory. Which failure exposes this even with no network fault?
A: Power loss.
Extra: "Accepted by the process" and "on durable storage" are different states.

---

Q: [Ch1 / Load Harness: closed loop] Why can a load tool that waits for each reply before sending the next hide a server stall?
A: The stall also pauses the sending, so requests that should have arrived during it are never issued or measured.
Extra: The server ends up controlling when it gets measured. This can show a tiny p99 beside a huge maximum.

---

Q: [Ch1 / Load Harness: due vs sent] A request is due at 2.0 s, is sent at 5.0 s because earlier requests stalled, and gets its reply at 5.01 s. What latency do you record?
A: 3.01 s (done − due).
Extra: Timing from the send would report 10 ms and erase the time the request spent waiting to be sent.

---

Q: [Ch1 / Load Harness: reading counters] What differs between "`sent` and `completed` fall together" and "`sent` stays steady while `completed` falls"?
A: The first suggests a closed loop pacing the client. The second shows the server stalling or slowing under a load that keeps arriving.
Extra: Note when `completed` falls so you can match it with server-side evidence.

---

Q: [Ch1 / Load Harness: threads] Why does adding threads to a wait-for-reply load generator not make it open-loop?
A: Each thread still waits for its reply, so more threads only raise the cap on outstanding requests.
Extra: Once all threads are blocked, arrivals again depend on the server.

---

Q: [Ch1 / Load Harness: request accounting] Your harness computes percentiles from successful replies only and silently drops timeouts. What is wrong?
A: Every planned request must be counted, as a reply or an error.
Extra: Dropping timeouts can remove the worst experiences and make a failing run look faster.

---

Q: [Ch1 / Triage: utilization vs saturation] What does saturation tell you that utilization alone does not?
A: Whether work is waiting because it cannot yet be served.
Extra: Utilization is how much capacity is in use. An average can also hide short bursts that queue work.

---

Q: [Ch1 / Triage: averages] An 8-core host averages 12.5% CPU. Why does this not rule out a CPU limit?
A: One core could be 100% busy while the other seven are idle.
Extra: A serialized or single-threaded path is limited by one core, so check per-core usage.

---

Q: [Ch1 / Triage: throughput ceiling] Each request needs 20 ms of CPU on a 4-core host and holds one of 10 database connections for 100 ms. What limits throughput, and at what ceiling?
A: The connection pool, at 100 requests/s. The CPU ceiling is 200 requests/s.
Extra: Take the smallest $c/D$. It is an upper bound, not a forecast, because $D$ can grow under contention.

---

Q: [Ch1 / Triage: device `%util`] Why is 100% `%util` on an NVMe drive not proof that the drive is saturated?
A: It shows that some I/O was in flight throughout the interval, not that all parallel capacity was used.
Extra: Look for waiting work, such as rising latency or queue depth, alongside it.

---

Q: [Ch1 / perf: sampling] A function is very wide in an on-CPU flamegraph. Can you conclude that it is called very often?
A: No. The width estimates its share of CPU time, not its number of calls.
Extra: A few expensive calls and many cheap calls can produce the same width.

---

Q: [Ch1 / perf: broken stacks] A perf flamegraph shows `[unknown]` frames and functions under odd parents. What do you check before reading widths?
A: Whether stack unwinding works, starting with frame pointers in the machine code.
Extra: A build flag alone is not proof, and frame pointer unwinding sees only functions that left a saved pair. Missing names can instead be a symbol or runtime map problem.

---

Q: [Ch1 / perf: stack order] You are converting `perf script` output to folded stacks. What must happen to the frame order?
A: Reverse it: `perf script` lists the leaf first, while folded stacks list the root first.
Extra: Getting this wrong merges stacks from the wrong end.

---

Q: [Ch1 / On-CPU vs off-CPU] An on-CPU flamegraph shows a wide `read` frame. Does its width measure time spent waiting for data?
A: No. It measures CPU time spent in `read` and the functions below it.
Extra: A thread sleeping for data is on no core, so it yields no CPU sample. Use an off-CPU profile for the wait.

---

Q: [Ch1 / Hot path: confirming a fix] After one change, a frame's width falls. Why is that not enough to show the frame got cheaper?
A: Width is relative. You need its CPU cost per completed request, before and after.
Extra: Keep load, build, data, duration and sampling rate the same, and check the total sample count.

---

Q: [Ch1 / Hot path: share after speedup] A function takes 400 of a service's 600 CPU samples per unit of work. You make only that function twice as fast. What is its new share?
A: 50% (200 of 400).
Extra: Its cost halved, but the total also shrank, so its share did not fall to 33%.

---

Q: [Ch1 / Hot path: failed prediction] You predicted lower CPU per request and lower p99. CPU fell, but p99 did not move under the same open-loop load. What do you report?
A: The CPU claim held and the latency claim failed.
Extra: One improved number cannot rescue a different prediction.

---

Q: [Ch1 / Off-CPU: lock holder] An off-CPU profile shows a wide lock wait. Where do you look next, and why?
A: At what the lock holder is doing, because the waiting stack does not by itself show what keeps the lock held.
Extra: A slow call inside the critical section can cause a long line, high latency and idle cores.

---

Q: [Ch1 / Off-CPU: invisible queue] A request spends 300 ms queued before any thread picks it up. Why can both the on-CPU and off-CPU thread profiles miss this time?
A: No thread is yet carrying the request, so there is no thread stack to attribute the wait to.
Extra: Timestamp the request at arrival and at pickup.

---

Q: [Ch1 / Triage drill: scaling] Completed requests per second stay flat as you add workers. What should you suspect?
A: A shared limit, such as a lock, connection pool or dependency.
Extra: More workers at a serialized point make a longer line, not more completions.

---

Q: [Ch1 / Amdahl: CPU share vs request time] A request takes 100 ms of wall time, 8 ms of it on CPU. One function has 75% of CPU samples. What is the most that removing its CPU cost could save?
A: About 6 ms, or 6% of request time, if nothing else changes.
Extra: The 75% applies to the 8 ms of CPU time, not to the 100 ms request.

---

Q: [Ch1 / Amdahl: finite speedup] A change makes 80% of the old total time four times faster. What is the overall speedup?
A: 2.5×, from $1/(0.2 + 0.8/4)$.
Extra: Even with that part reduced to zero, the limit is 5× because the other 20% remains.

---

Q: [Ch1 / Amdahl: pre-optimization check] Mean latency is 200 ms, your target component accounts for 60 ms of it, and the goal is 120 ms. Is optimizing that component alone enough?
A: No. Even at zero cost, 140 ms remains.
Extra: This assumes the parts do not overlap and the remainder stays fixed. Otherwise, measure.
