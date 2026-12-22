---
deck: Learning::distributed_systems
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / State and Handlers] A handler may refuse a request. Why must it run its checks before its first write?
A: So a refused request returns with state unchanged.
Extra: Returning a refusal does not undo writes that already happened.

---

Q: [Ch00 / State and Handlers] `a = {"u": {"n": 1}}`, then `b = dict(a)` and `b["u"]["n"] = 2`. What is `a["u"]["n"]`, and why?
A: `2`, because `dict(a)` copies only the outer dictionary, so both share the inner one.
Extra: Use `copy.deepcopy(a)` when the old nested contents must survive.

---

Q: [Ch00 / Crashes] A server calls `write` and `flush`, then replies "saved". Which failure is the data protected against, and which not?
A: It survives a process crash, but may be lost in a power failure.
Extra: `flush` moves data to the OS cache; `fsync` asks for it to reach durable storage.

---

Q: [Ch00 / Crashes] Why must `flush` come before `fsync` when writing through a buffered file object?
A: `fsync` acts on what the OS has received, not on bytes still in the program's buffer.
Extra: Closing the file flushes the buffer but does not replace `fsync`.

---

Q: [Ch00 / Crashes] A new file's contents were successfully `fsync`ed. Why might the file still be missing after power loss on a POSIX system?
A: The directory entry naming the file may not be durable yet.
Extra: Syncing the containing directory covers the name; the guarantee still assumes honest storage.

---

Q: [Ch00 / Messages] A client's request times out. What does it know about whether the server acted?
A: Nothing definite: the action may have happened, may not have, or may still happen.
Extra: A timeout is the sender's decision to stop waiting, not a report from the server.

---

Q: [Ch00 / Messages] A payment request is retried after a timeout. How can one intended payment be applied twice over a working server?
A: The first attempt succeeded but its reply was lost or slow, so the retry ran the handler again.
Extra: Retrying protects against missing work at the risk of repeating it.

---

Q: [Ch00 / Messages] Why does using TCP not guarantee that your handler processes each request exactly once?
A: TCP's delivery and ordering apply within one connection, not to application retries or handler effects.
Extra: After a reconnect, a resent request can repeat work already done.

---

Q: [Ch00 / Toy Network] Which message fault threatens an "overwrite value" handler in a way a single in-order copy would not: an old message arriving last. What goes wrong?
A: The stale value replaces the newer one.
Extra: Delay or reordering is enough; no message needs to be lost.

---

Q: [Ch00 / Toy Network] A handler numbers messages and ignores old or repeated numbers. Which fault does this still leave unsolved?
A: Loss: a message that never arrives stays missing.
Extra: Filtering decides what to accept; it cannot create a delivery.

---

Q: [Ch00 / Toy Network] A test sends ten "+1" messages and the receiver's total is 10. Why is that not proof each was handled once?
A: One lost message and one duplicated message cancel out in the total.
Extra: Check which message IDs were handled, not only the sum.

---

Q: [Ch00 / Toy Network] A randomized network test fails once. What makes it possible to rerun that exact schedule?
A: The recorded seed, with the same code, inputs and starting state.
Extra: Reusing receiver state from an earlier run breaks the reproduction.

---

Q: [Ch00 / Logs] Why must a change be durably logged before the table is updated?
A: If the table update is interrupted, the log still holds what is needed to repair it.
Extra: Updating the table first can leave a partial change with no record of the intent.

---

Q: [Ch00 / Atomicity] Replay finds two of a transaction's changes in the log but no commit record. What should it apply?
A: Neither change.
Extra: The commit record is the single point at which the whole transaction starts to count.

---

Q: [Ch00 / Atomicity] A client times out while waiting for "commit OK". Why is blindly resubmitting a transfer unsafe?
A: The commit may already be durable, so resubmitting can transfer twice.
Extra: An `fsync` before "OK" protects acknowledged commits but cannot deliver a lost reply.

---

Q: [Ch00 / Lost Update] Two clients each read 5, add 1 and write back. Why is the final value 6?
A: Both computed from the same old value, so the second write ignores the first change.
Extra: The dangerous gap is between the read and the write.

---

Q: [Ch00 / Compare-and-Set] A client's compare-and-set is rejected. What must it do before trying again?
A: Read the current value and recompute the new one from it.
Extra: Retrying with the old computed value either fails again or can discard others' work.

---

Q: [Ch00 / Serializability] Two transactions overlap in time. What must be true for the execution to be serializable?
A: Its reads and final data must match those of some one-at-a-time order.
Extra: Their steps may interleave; correct-looking final data alone is not enough.

---

Q: [Ch00 / State Machines] Two replicas apply the same log with the same code, but `apply` stamps records using the local clock. Why can they differ?
A: The clock is a hidden input that is not the same on both replicas.
Extra: Choose the time once, put it in the command, and let every replica reuse it.

---

Q: [Ch00 / State Machines] Replicas hold the same commands "set x=1" and "set x=2" but apply them in different orders. What must the design add?
A: One agreed order that every replica follows.
Extra: The same set of commands is not the same log.

---

Q: [Ch00 / State Machines] All replicas agree on a negative balance that the rules forbid. What does their agreement establish?
A: Only that they match, not that the value is correct.
Extra: Deterministic copies reproduce a logic bug faithfully.

---

Q: [Ch00 / Invariants] A transfer debits one account, then credits another. Why can't "total money is constant" be checked only when the system is idle?
A: A read or crash between the two steps can expose a state where the total is wrong.
Extra: An invariant must hold in every reachable state of the model.

---

Q: [Ch00 / Counterexamples] 1000 test runs pass. Why can an invariant still be violated?
A: The runs may cover only a few traces and miss the schedule that breaks it.
Extra: Count distinct behaviors explored, not executions.

---

Q: [Ch00 / Counterexamples] An exhaustive search of a model finds no violation, but the model has no crash step. What may you conclude about crashes?
A: Nothing: crash-induced violations were never explored.
Extra: A result applies only to the steps and assumptions that were modeled.

---

Q: [Ch00 / Proof] In an inductive proof of invariant J, why is it not circular to assume J before a step?
A: You separately prove J at the start, then show each step carries it forward.
Extra: Without the base case, the chain has nothing to begin from.

---

Q: [Ch00 / Proof] The step check for J fails from one particular state. What should you find out before calling it a system bug?
A: Whether that state is reachable from the start.
Extra: If it is unreachable, J may be too weak and need strengthening.

---

Q: [Ch00 / Majorities] Why must any two majority quorums from the same N nodes share a member?
A: Their sizes add to more than N, so they cannot be disjoint.
Extra: The argument fails if the two quorums are counted from different node lists.

---

Q: [Ch00 / Majorities] A cluster grows from 3 nodes to 4. How many more crashes can it now tolerate while still forming a majority?
A: None; both sizes tolerate one.
Extra: With 4 nodes a majority is 3, so the extra node raises the quorum too.

---

Q: [Ch00 / Majorities] Two candidates seek votes, and every pair of majorities overlaps. What must the shared node do to prevent two winners?
A: Cast only one vote and remember it durably, even across restarts.
Extra: Overlap prevents two winners but does not guarantee that anyone wins.

---

Q: [Ch00 / Hashing] Why can two Python processes disagree if each places a string key using `hash(key) % n`?
A: String hashing is salted per process by default.
Extra: Use a specified hash over canonical UTF-8 bytes when placement crosses processes.

---

Q: [Ch00 / Hashing] A byte-sum hash gives the same answer on every machine. Why is it still poor for placement?
A: It ignores byte order, so keys such as `abc` and `cba` always collide.
Extra: Stable and well-mixed are separate properties.

---

Q: [Ch00 / Modulo Placement] Buckets are `H(k) % N` with a well-mixed H. What happens to keys when N goes from 4 to 5?
A: Most move, about 80%.
Extra: N is part of the placement rule, so changing it changes the mapping.

---

Q: [Ch00 / Failure Odds] Three nodes each fail with probability 1%, independently. Why is losing the majority far less likely than 1%?
A: At least two must be down, which has probability about 0.03%.
Extra: Adding 1% + 1% + 1% approximates "at least one down," a different event.

---

Q: [Ch00 / Correlated Failures] Five nodes are split 3 and 2 across two zones. Why does this not survive the loss of either zone?
A: Losing the three-node zone leaves only two nodes, short of a majority.
Extra: A 2/2/1 split across three zones keeps a majority after any one zone fails.

---

Q: [Ch00 / Correlated Failures] Three nodes sit on separate machines but share one configuration push. Why is multiplying their failure probabilities unsafe?
A: One bad push can take down several together, so the failures are not independent.
Extra: If that event removes a majority, losing the majority is at least as likely as the event.
