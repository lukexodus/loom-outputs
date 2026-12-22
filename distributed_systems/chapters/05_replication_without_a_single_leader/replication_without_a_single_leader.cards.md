---
deck: Learning::distributed_systems
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Quorum Overlap] With $N=7$, $W=5$, $R=4$, how many replicas must any read set share with any write set?
A: At least 2.
Extra: The minimum overlap is $W+R-N$, because two sets larger than $N$ in total cannot be disjoint.

---

Q: [Ch05 / Quorum Boundary] Why is $W+R=N$ insufficient for a read to see the latest completed write?
A: The read and write sets can be completely disjoint.
Extra: The inequality must be strict: $W+R>N$.

---

Q: [Ch05 / Quorum Sizing] $N=5$ and writes must survive 2 crashes. What is the smallest $R$ that still guarantees overlap, using the largest permitted $W$?
A: $R=3$, with $W=3$.
Extra: Crash tolerance gives $W \le 5-2=3$, and overlap then requires $R>5-3$.

---

Q: [Ch05 / Version Selection] Two of three read responses return version 7 and one returns version 8. Which value should the reader choose, and why?
A: Version 8, because newness is decided by version, not by vote count.
Extra: Lagging replicas can be the majority. This assumes monotonic versions.

---

Q: [Ch05 / Quorums vs Linearizability] What case does quorum overlap alone leave open that linearizability must rule out?
A: A later read returning an older value than an earlier, non-overlapping read, while a write is incomplete.
Extra: The overlap guarantee covers reads that start after a write has completed.

---

Q: [Ch05 / Failed Writes] A write gets fewer than $W$ acks and reports failure. What can you conclude about the stored value?
A: Its outcome is unknown, and some replicas may still hold it.
Extra: Failure to reach a quorum does not roll back the copies already written.

---

Q: [Ch05 / New-Then-Old Inversion] $N=3$, $R=2$, and a partial write reached only replica A. Which two successive read sets can return new and then old?
A: First {A, B}, then {B, C}.
Extra: Uneven copies make the result depend on which replicas answer.

---

Q: [Ch05 / Read Write-Back] Why must a reader ensure the chosen value is on $N-R+1$ home replicas before returning it?
A: Every later set of $R$ home replicas will then include at least one holder.
Extra: Only $R-1$ replicas can lack the value, and replicas must never go backward.

---

Q: [Ch05 / Strict vs Sloppy Quorum] What does a sloppy quorum give up, compared with a strict quorum, in exchange for accepting more writes?
A: Guaranteed overlap between read and write sets.
Extra: Stand-in acks count toward $W$, but reads of the home replicas may not contact those stand-ins.

---

Q: [Ch05 / Hinted Handoff] Why can read write-back not repair a value that currently sits only on stand-in nodes the reader does not contact?
A: The reader never sees the value, so it has nothing to write back.
Extra: Hinted handoff must first deliver it to its home replica.

---

Q: [Ch05 / Read Repair vs Anti-Entropy] A rarely read key is stale on one replica. Which mechanism can be relied on to repair it, and why?
A: Anti-entropy, because it compares data in the background without waiting for a read.
Extra: Read repair reaches only the keys and replicas that a read contacts.

---

Q: [Ch05 / Merkle Trees] Why can two replicas find their differences without exchanging every entry?
A: Matching subtree hashes are skipped, and only differing branches are explored.
Extra: The trees need the same hash function, leaf boundaries and entry order to be comparable.

---

Q: [Ch05 / Tombstones] Why must a deletion be stored as a versioned tombstone instead of erasing the entry?
A: Without evidence of the delete, a stale replica's old value can win and return.
Extra: Purging the tombstone too early recreates the same problem.

---

Q: [Ch05 / Tombstones and Clocks] A delete is issued through a node whose wall clock lags. How can the acknowledged delete be silently lost?
A: The tombstone gets a lower version than the value, so the old value wins.
Extra: Clock skew can make version order disagree with the actual order of operations.

---

Q: [Ch05 / Multi-Leader Conflicts] Why does confirming a write before replicating it to other leaders permit write conflicts?
A: Another leader can accept a concurrent write to the same item before learning of the first.
Extra: Longer lag or a partition widens this window.

---

Q: [Ch05 / Home Leader Handoff] Why is "only one home leader at a time" not enough to prevent conflicts when the home moves?
A: The new home must also have all of the old home's writes before accepting its own.
Extra: Forcing a move while the old home is unreachable risks a conflict, while waiting costs availability.

---

Q: [Ch05 / Cross-Item Rules] A rule limits the combined value of two items homed on different leaders. Why can it break even with no write-write conflict?
A: Each leader can approve its own write without seeing the other, and together they exceed the limit.
Extra: A home per item orders that item's writes, not decisions spanning several items.

---

Q: [Ch05 / Version Vectors] Vectors $(2,1)$ and $(1,3)$ arrive for the same key. What should the store do with their values?
A: Keep both as siblings.
Extra: Each is ahead in one position, so neither writer had seen all that the other had.

---

Q: [Ch05 / Causal Context] Why must a client send the read context back when it writes a merged value?
A: It tells the store which versions this write has seen and may replace.
Extra: A write must not discard a concurrent version its writer never saw.

---

Q: [Ch05 / Dotted Versions] Two clients with stale contexts write through the same replica. What can go wrong with only one counter per replica?
A: The second write can appear to supersede the first even though its writer never saw it.
Extra: A dot identifies the individual write separately from the history its writer had seen.

---

Q: [Ch05 / Sibling Merging] Why can a set union be an unsafe way to merge two shopping-cart siblings?
A: An item removed in one sibling can reappear from the other.
Extra: Union alone cannot tell "removed" from "not yet seen".

---

Q: [Ch05 / Siblings vs Coordination] Only one user may claim a username. Why is detecting concurrent claims with siblings not enough?
A: Both claims may already have been acknowledged, so coordination must happen before confirming either.
Extra: Detecting a conflict after the fact does not enforce uniqueness.

---

Q: [Ch05 / CRDT Counter] In a grow-only counter, replica states are $[3,1]$ and $[2,4]$. What is the value after merging?
A: 7, from the merged state $[3,4]$.
Extra: Take the maximum in each owner's slot, then sum the slots.

---

Q: [Ch05 / Slot Max vs Total Max] Why does keeping the larger of two replicas' total counts lose increments?
A: Each total may contain increments the other has not seen.
Extra: Per-owner slots preserve each replica's contribution separately.

---

Q: [Ch05 / Merge Laws] Why does an idempotent CRDT merge not make a client's retried increment harmless?
A: The retry creates a new increment rather than redelivering the same state.
Extra: The operation itself needs deduplication, for example by request ID.

---

Q: [Ch05 / Convergence vs Invariants] Two replicas each approve a withdrawal that is safe locally. Why can a converged balance still be wrong?
A: Merging includes both withdrawals, which together can overdraw the account.
Extra: Convergence means replicas agree, not that a global limit was enforced.

---

Q: [Ch05 / Strong Eventual vs Strong Consistency] What may a read do under strong eventual consistency that strong (linearizable) consistency forbids?
A: Return stale data after a newer write has completed elsewhere.
Extra: The guarantee is only that replicas with the same updates have the same state.
