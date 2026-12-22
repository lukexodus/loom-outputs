## Quorum Reads and Writes

### Advance Organizer

**Goal:** Build a replicated register (one named value kept on several machines) where a read is guaranteed to see the last write that finished. You will write the read and write functions yourself and predict, for any set of responding machines, whether the read sees that write.

**Quick refreshers:**

- *ch00.it04:* messages on an unreliable network can be delayed, lost, duplicated or reordered, so a sender can only count the replies that actually arrive.
- *ch00.it10:* any two majorities of the same group share at least one member.
- *ch03.it03:* a read that lands on a replica that has not yet received your write returns a stale value.

**Three new ideas** (all defined below):

1. **N, W, R:** the number of replicas, how many must acknowledge a write, and how many must answer a read.
2. **The overlap rule:** $W + R > N$.
3. **Version numbers:** a counter stored with each value so a reader can pick the newest.

**When this applies:** one logical value, $N$ copies of it, no single leader deciding. **Scope (stated default):** one writer at a time, who increments a version counter on every write. Later units relax this.

> [!question] Entry Prediction  
> There are $N = 5$ replicas, A through E. A write is sent to all five, but only A, B and C acknowledge it before the client is told "done" ($W = 3$). The other two messages are still delayed. Later a reader asks only two replicas, D and E ($R = 2$). Does the reader see the completed write? Is there any choice of which two it asks that *guarantees* it does?

> [!check]- Answer & Why  
> No. D and E never received the write, so the reader returns the old value, which is exactly the stale read from ch03.it03. No choice of two replicas guarantees it: the reader could always happen to pick the two that are missing the write. The fix is not to ask smarter, but to ask *enough* replicas. Two sets of replicas that are guaranteed to share a member must be big enough that they cannot avoid each other, which is the idea behind "majorities must overlap."

### Conceptual Why + Worked Example

#### Concrete first: one trace

Each replica stores a pair `(version, value)`. The rules are:

- **Write:** the client picks the next version number, sends `(version, value)` to all replicas, and treats the write as **complete** once $W$ replicas have acknowledged it. A replica only overwrites its pair if the incoming version is *higher*.
- **Read:** the client collects answers from $R$ replicas and returns the pair with the **highest version**.

```python
from collections import Counter

N, W, R = 5, 3, 3
replicas = {name: (0, "init") for name in "ABCDE"}   # name -> (version, value)

def write(version, value, reachable):
    assert len(reachable) >= W, "this unit only runs writes that complete"
    for name in reachable:
        if version > replicas[name][0]:
            replicas[name] = (version, value)

def read(responders):
    assert len(responders) >= R, "read cannot complete"
    answers = [replicas[name] for name in responders]
    return max(answers, key=lambda pair: pair[0])     # newest version wins

write(1, "blue", {"A", "B", "C"})      # D and E have not received it yet
print(replicas)
print(read({"C", "D", "E"}))                                          # version rule
print(Counter(replicas[n] for n in {"C", "D", "E"}).most_common(1)[0][0])  # vote rule
```

Run it with `python quorum.py`. Expected output:

```plaintext
{'A': (1, 'blue'), 'B': (1, 'blue'), 'C': (1, 'blue'), 'D': (0, 'init'), 'E': (0, 'init')}
(1, 'blue')
(0, 'init')
</parameter>
```

**Step-by-step rationale:**

1. The write reached A, B and C, so $W = 3$ acknowledgements arrived and the write is complete. D and E still hold the old pair.
2. The reader happened to ask C, D and E. Two of the three responders (D, E) hold the old value, so a **vote** returns `init`, which is wrong.
3. The **version rule** returns `blue`. C is the one replica the reader and the writer both touched, and its higher version number outranks the two older answers.

The version number is what makes the overlap useful. Without it, the reader would see conflicting answers and have no way to tell which is newer.

#### Representational: the picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" aria-labelledby="qt qd" style="max-width:100%;height:auto;font-family:sans-serif">  
 <title id="qt">Write set and read set overlapping at replica C (svg_diagram)</title>  
 <desc id="qd">Five replicas A to E. The write set is A, B, C. The read set is C, D, E. They share only C, which holds the newest version.</desc>  
 <text x="200" y="46" text-anchor="middle" font-size="14" fill="currentColor">write set, W = 3 (acked)</text>  
 <path d="M50 66 V58 H350 V66" fill="none" stroke="currentColor" stroke-width="2" />  
 <g stroke="currentColor" fill="none" stroke-width="2">  
 <circle cx="80" cy="110" r="28" />  
 <circle cx="200" cy="110" r="28" />  
 <circle cx="320" cy="110" r="28" stroke-width="5" />  
 <circle cx="440" cy="110" r="28" />  
 <circle cx="560" cy="110" r="28" />  
 </g>  
 <g fill="currentColor" font-size="18" text-anchor="middle">  
 <text x="80" y="117">A</text><text x="200" y="117">B</text><text x="320" y="117">C</text>  
 <text x="440" y="117">D</text><text x="560" y="117">E</text>  
 </g>  
 <g fill="currentColor" font-size="13" text-anchor="middle">  
 <text x="80" y="160">(1, blue)</text><text x="200" y="160">(1, blue)</text><text x="320" y="160">(1, blue)</text>  
 <text x="440" y="160">(0, init)</text><text x="560" y="160">(0, init)</text>  
 </g>  
 <path d="M290 178 V186 H590 V178" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="440" y="208" text-anchor="middle" font-size="14" fill="currentColor">read set, R = 3 (responders)</text>  
 <text x="320" y="244" text-anchor="middle" font-size="14" fill="currentColor">C is in both sets: it holds version 1, so the read sees it</text>  
</svg>

#### Abstract: why it always works

Let $S_W$ be the set of replicas that acknowledged the write and $S_R$ the set that answered the read. Both are subsets of the $N$ replicas, so $|S_W \cup S_R| \le N$. Counting members of the two sets:

$$
|S_W| + |S_R| = |S_W \cup S_R| + |S_W \cap S_R|
$$

Rearranging gives

$$
|S_W \cap S_R| = W + R - |S_W \cup S_R| \;\ge\; W + R - N.
$$

If $W + R > N$, the right side is at least 1, so the two sets share a replica. That replica holds the write's version, and it outranks every older version in the reader's answers.

**Spiral link to ch00.it10:** a majority quorum is the special case $N = 2f+1$, $W = R = f+1$. Then $W + R = 2f + 2 > N$, which is exactly "two majorities overlap."

The table shows which $(W, R)$ choices satisfy the rule for $N = 5$:

| W | R | W + R | Overlap guaranteed? | Crashes tolerated (writes / reads) |
| --- | --- | --- | --- | --- |
| 3 | 3 | 6 | Yes | 2 / 2 |
| 5 | 1 | 6 | Yes | 0 / 4 |
| 1 | 5 | 6 | Yes | 4 / 0 |
| 2 | 3 | 5 | **No** (equal is not enough) | n/a |
| 2 | 2 | 4 | **No** | n/a |

An operation that needs $k$ replicas can survive $N - k$ crashed ones.

### Faded Example

Setup: $N = 5$, $W = 4$, $R = 2$. Every replica starts at `(2, teal)`. A write `(3, green)` completes by reaching A, B, C and D. Only E still holds `(2, teal)`.

> [!question] Fill in steps 2 to 4
>
> 1. **Check the rule (given):** $W + R = 6 > 5$, so the rule holds.
> 2. **Smallest possible overlap:** compute $W + R - N$. ___
> 3. **Worst case for the reader:** the reader wants to dodge the write. Which two replicas should it ask, and what does it get? ___
> 4. **Answer:** what does the reader return in the worst case, and which replica saves it? ___

> [!check]- Answer & Why  
> 2. $W + R - N = 4 + 2 - 5 = 1$, so the sets are guaranteed to share at least one replica.  
> 3. Only E lacks the write. The reader needs two replicas, so it can ask E plus one more, and that one more is necessarily one of A, B, C or D.  
> 4. The reader gets answers `(2, teal)` from E and `(3, green)` from the other replica, and returns `(3, green)` because 3 > 2. The single shared replica is what makes the read correct. Even at the worst case the overlap is exactly 1, so the guarantee is tight but sufficient.

### Boundary Conditions & Failure Modes

**Misconception 1: "$W + R > N$ gives linearizability."** It does not. The rule guarantees only this: *a read that starts after a write has completed contacts at least one replica holding that write.* Linearizability demands more: every operation, including reads and writes that overlap in time, must appear to take effect at one instant consistent with real-time order. The rule says nothing about reads that run *while* a write is still in progress, so the single-copy illusion is not yet secured. The next unit (ch05.it02) shows concrete traces where quorums with $W + R > N$ still misbehave.

**Misconception 2: "the value held by most responders is newest."** The trace above refutes it: two of three responders held the old value. Count *versions*, never votes. Replicas that missed the write are simply behind, and being many does not make them right.

**Where the procedure breaks:**

- **Overlap is not enough: $W + R = N$.** With $W = 2, R = 3, N = 5$ the sets can be disjoint. Equal is not greater.
- **Versions must increase in completion order.** If a restarted writer reuses version 1, the reader prefers the older write. If the version is a wall-clock timestamp, clock skew can give a later write a *smaller* number, so "highest version wins" silently discards an acknowledged write, which is the last-write-wins loss from ch02.
- **Acknowledgements must be durable.** If a replica acks before `fsync` and then loses power, the overlap member forgets the write and the guarantee evaporates.
- **Availability costs.** Operations need $W$ or $R$ replicas reachable. With a partition that leaves fewer than $W$ (or $R$) replicas on your side, that operation stops. This is the forced choice from CAP.
- **Correlated failures.** The arithmetic assumes the overlapping replica survives. If A, B and C share a rack that burns down, the write is lost despite the rule.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Write `write(version, value, reachable)` and `read(responders)` from blank for $N = 5$, $W = 3$, $R = 3$, with all replicas starting at `(0, "init")`. Then run this scenario by hand and give the final read result and the result a majority vote would give:
>
> 1. `write(1, "a", {A, B, C})`
> 2. `write(2, "b", {C, D, E})`
> 3. `read({A, B, D})`

> [!check]- Answer & Why  
> After step 1, A, B and C hold `(1, a)`. After step 2, C, D and E hold `(2, b)`, while A and B still hold `(1, a)`. The read gets `(1, a)` from A, `(1, a)` from B and `(2, b)` from D. The version rule returns `(2, b)`, which is correct because the last completed write was `(2, b)` and D is the replica shared with its write set $\{C, D, E\}$. A majority vote returns `a` (2 votes to 1), which is wrong. Your functions should match the ones in the worked example: the write guards with `version > current`, and the read takes `max` by version.

> [!question] Novel case and reviewer challenge  
> $N = 7$. Writes must keep working with **4** replicas crashed. (a) What is the largest allowed $W$, and the smallest $R$ that keeps the overlap rule? (b) How many crashes can reads then tolerate? (c) A reviewer says "with those settings the store is linearizable." Answer in two sentences.

> [!check]- Answer & Why  
> (a) Writes survive 4 crashes only if $W \le 7 - 4 = 3$. The most generous choice is $W = 3$, and then $R > 7 - 3 = 4$, so the smallest valid $R$ is 5. (b) Reads need 5 replicas up, so they tolerate only $7 - 5 = 2$ crashes. Making writes more available makes reads less available. (c) The overlap rule only guarantees that a read starting after a completed write sees it, and says nothing about operations that overlap in time. Linearizability also constrains those, so the claim is unproven by $W + R > N$ alone.

### Retention Anchors

**Decision triggers:**

- Choosing quorum sizes? Check $W + R > N$ *strictly*, then check $W \le N - (\text{crashes writes must survive})$ and $R \le N - (\text{crashes reads must survive})$.
- Picking the answer from several responders? Compare **versions**, never counts.

**Invariants:**

- Any write set and read set with $W + R > N$ share at least $W + R - N \ge 1$ replicas.
- A shared replica holds the newest completed version, so the highest version among responders is the newest completed write (given monotonic versions and durable acknowledgements).

**Error traps:**

- "Most replicas say X, so X is newest." *Wrong: lagging replicas can be the majority.*
- "$W + R = N$ is close enough." *Wrong: disjoint sets are possible.*
- "Overlap means linearizable." *Wrong: it covers reads after completed writes only.*
- "Timestamps make fine version numbers." *Wrong under clock skew.*

**Next:** ch05.it02, where quorums break in replication without a single leader.
