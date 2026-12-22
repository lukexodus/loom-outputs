---
deck: Learning::distributed_systems
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Clock Error] One clock is 40 ms ahead of true time right now. Why does that number alone tell you nothing about its drift?
A: It is an offset at one instant. Drift is the rate at which the clock's error changes.
Extra: A clock can have a large offset with almost no drift, or zero offset now and a fast-growing one.

---

Q: [Ch2 / NTP] Two clocks agree exactly. NTP's request takes 30 ms, the reply takes 10 ms, and the server replies instantly. What server offset does the client estimate?
A: +10 ms, although the true offset is zero.
Extra: NTP assumes equal delays, so the error is half the difference between the two one-way delays.

---

Q: [Ch2 / NTP] An NTP exchange has 20 ms of round-trip network time. What is the largest error that delay asymmetry can put into the offset estimate?
A: 10 ms.
Extra: The extreme case is nearly all the delay in one direction. This bound does not include error in the server's own clock.

---

Q: [Ch2 / NTP Correction] When correcting a clock, what does slewing preserve that stepping does not?
A: Continuity: slewing changes the clock's rate gradually, while stepping jumps to a new value.
Extra: A backward step can make a later wall-clock reading smaller than an earlier one.

---

Q: [Ch2 / Monotonic Clocks] A failure detector times a 5 s heartbeat timeout with the wall clock. NTP steps the clock forward 8 s. What goes wrong?
A: A healthy peer can be suspected at once.
Extra: Local durations need a monotonic clock. A backward step would instead delay suspicion.

---

Q: [Ch2 / Monotonic Clocks] Why can't you subtract machine A's monotonic reading from machine B's to get a message's one-way delay?
A: Each monotonic clock has its own arbitrary starting point.
Extra: Only differences between readings of the same clock are meaningful.

---

Q: [Ch2 / Timestamp Order] Event X really happens before event Y on another machine. When will their wall-clock stamps be reversed?
A: When X's clock is ahead of Y's clock by more than the real time between the events.
Extra: Stamp order is evidence of real order only when the gap exceeds the stated clock-error bound.

---

Q: [Ch2 / LWW] A's clock is 80 ms fast and B's is correct. A client writes x=1 via A, then x=2 via B 50 ms later. Which value survives last-write-wins?
A: x=1, the older write.
Extra: Its stamp is 30 ms larger because the 80 ms clock lead exceeds the 50 ms real gap.

---

Q: [Ch2 / LWW] Why doesn't storing a write on a majority of replicas protect it from last-write-wins?
A: LWW later discards any copy whose timestamp loses the comparison, however many replicas held it.
Extra: Durability against crashes is different from surviving conflict resolution.

---

Q: [Ch2 / LWW] All replicas now hold the same value. Why does this not show that no acknowledged write was lost?
A: They may all have agreed to discard the same write.
Extra: Convergence is about replicas matching, not about preserving every update.

---

Q: [Ch2 / LWW] Clocks are perfect. Two clients read cart {milk}; one writes {milk, eggs}, then the other writes {milk, bread}. Why does LWW still lose data?
A: It keeps one whole value, so the later cart replaces the eggs its writer never saw.
Extra: Better clocks fix stamp reversal, not the merging of concurrent changes.

---

Q: [Ch2 / Happens-Before] What is the difference between "a and b are concurrent" and "a and b are simultaneous"?
A: Concurrent means no causal chain runs either way. Simultaneous means they occur at the same real time.
Extra: Events seconds apart can be concurrent if no information travelled between them.

---

Q: [Ch2 / Happens-Before] P sends message m to Q. Q receives m and then sends n to R. R does local event e before receiving n. Is P's send of m causally before e?
A: Not on this evidence: no forward path reaches e. They are concurrent if no other chain exists.
Extra: The path reaches R only when n is received, so it covers R's events from that point on.

---

Q: [Ch2 / Happens-Before] A system shows no causal chain from a to b, but a user saw a's result and phoned someone who then did b. Why did the model miss the influence?
A: The phone call is a path outside the modelled system.
Extra: "No chain means no influence" holds only if all communication is modelled.

---

Q: [Ch2 / Lamport Clocks] You know L(a) < L(b). What is the one causal relationship you can rule out?
A: b happens-before a.
Extra: Either a → b or a ∥ b remains possible.

---

Q: [Ch2 / Lamport Clocks] A process's counter is 12 when it receives a message stamped 9. What stamp does the receive event get?
A: 13.
Extra: max(12, 9) + 1. Using max(12, 9 + 1) would give 12 and fail to order the receive after the previous local event.

---

Q: [Ch2 / Lamport Clocks] Why can a process that loses its counter in a crash violate the clock condition?
A: A post-crash event can get a smaller number than an event that happened before it.
Extra: The counter, or a safe upper bound on it, must survive restarts.

---

Q: [Ch2 / Lamport Order] Sorting events by (stamp, process ID) gives a total order. Why is that not enough to safely execute the next event in it?
A: An event that sorts earlier may still be on its way.
Extra: Agreeing how to sort is separate from knowing you have everything that must be sorted.

---

Q: [Ch2 / Vector Clocks] Event a has vector [2,1,0] and event b has [1,3,0]. What is their relationship?
A: They are concurrent.
Extra: a is larger in position 1 and b in position 2, so neither history contains the other.

---

Q: [Ch2 / Vector Clocks] The second of three processes, at [1,3,2], receives a message stamped [4,1,2]. What is the receive event's vector?
A: [4,4,2].
Extra: Take the larger value in each position, then increment the receiver's own entry.

---

Q: [Ch2 / Clock Choice] Two offline phones edit one note. You must know whether either editor had seen the other's edit. Lamport clock or vector clock?
A: Vector clock.
Extra: Lamport stamps order the edits but cannot reveal concurrency.

---

Q: [Ch2 / Version Tags] When checking whether a writer had seen a stored value, why compare against that value's vector and not the replica's current clock?
A: The replica's clock also covers events unrelated to that value.
Extra: It can make a writer who did see the value look as if it had missed something.

---

Q: [Ch2 / Vector Entries] Two clients write concurrently through one server, which tags each write only by incrementing its own vector entry. Why can one be silently lost?
A: The second tag dominates the first, so the writes look causally ordered.
Extra: Entries must distinguish the independent actors, or the system needs extra version metadata, at a storage cost.

---

Q: [Ch2 / Conflict Handling] A vector comparison says two stored versions are concurrent. What has the clock still not told you?
A: What the correct combined value is.
Extra: Keep both and apply an application rule. Detection is not resolution.
