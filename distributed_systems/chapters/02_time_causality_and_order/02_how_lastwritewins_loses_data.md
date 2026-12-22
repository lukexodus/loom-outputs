## How Last-Write-Wins Loses Data

### Advance Organizer

You are in the part of the course about **time and order**. In *Three Disasters in Slow Motion*, you traced distributed failures step by step. In *Wall Clocks Lie*, you saw that each machine's wall clock can be wrong, so two machines can read different times at the same instant.

This unit shows what happens when a system trusts those clocks to decide **which data to keep**.

The problem being solved is real. Two replicas (two machines that each hold a copy of the data) can receive different values for the same key. A **key** is the name of one stored item, such as `ana.address`. The replicas need to end up with one value.

A common rule for this is **last-write-wins** (LWW):

1. Every write gets a **timestamp**: a wall-clock reading attached to the value.
2. When a replica sees two values for one key, it keeps the one with the **larger timestamp** and throws away the other.

> [!question] Entry Prediction  
> Ana sets her delivery address to **Oak St**. The write goes to replica A. One second later she changes it to **Pine St**, and that write goes to replica B. Both replicas reply "OK". Replica A's clock is 3 seconds fast and B's clock is correct. Later the replicas swap copies and apply LWW.
>
> Which address survives, and does anyone get an error?

> [!check]- Answer & Why  
> **Oak St** survives, and **nobody gets an error**. A stamps Oak with a time 3 seconds too late, which is 2 seconds larger than the stamp on Pine. The rule compares stamps only, so the older address beats the newer one. Ana was told "OK" for Pine, and Pine is gone.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete trace (worked example)

**True time** means the time a perfect clock would show. No machine in the system can read it. We use it because we are watching from outside. Times are in seconds.

| True time | What happens | Why | A holds | B holds |
| --- | --- | --- | --- | --- |
| 10 | Ana writes Oak to A. A replies OK. | A's clock reads 10 + 3 = **13** | Oak, 13 | nothing |
| 11 | Ana writes Pine to B. B replies OK. | B's clock reads 11 + 0 = **11** | Oak, 13 | Pine, 11 |
| 20 | A's copy reaches B | 13 is larger than 11, so B replaces Pine | Oak, 13 | **Oak, 13** |
| 20 | B's copy reaches A | 11 is smaller than 13, so A ignores it | **Oak, 13** | Oak, 13 |

Both replicas now agree, and both hold the address Ana replaced.

#### Step 2: The same trace as a picture

```mermaid
sequenceDiagram
    participant Ana
    participant A as Replica A, clock 3 s fast
    participant B as Replica B, clock correct
    Ana->>A: true time 10, write Oak
    Note over A: stamp = 13
    A-->>Ana: OK
    Ana->>B: true time 11, write Pine
    Note over B: stamp = 11
    B-->>Ana: OK
    A->>B: true time 20, copy of Oak with stamp 13
    Note over B: 13 beats 11, Pine is deleted
    B->>A: true time 20, copy of Pine with stamp 11
    Note over A: 11 loses to 13, Pine is ignored
```

This outcome is a **silent loss of an acknowledged write**:

- **Acknowledged:** the system replied "OK".
- **Loss:** the write's value is discarded, although it was the newer one.
- **Silent:** no error, exception, or warning reaches anyone.

#### Step 3: The abstract rule

Now replace the numbers with letters.

- The first write happens at true time $t$, and the second at $t + g$. The **gap** $g$ is positive.
- The clock stamping the first write is wrong by $d_1$, and the clock stamping the second by $d_2$. Here "wrong by" means clock reading minus true time.

The two stamps are:

$$
s_1 = t + d_1 \qquad s_2 = t + g + d_2
$$

The newer write is discarded when its stamp is smaller:

$$
t + g + d_2 < t + d_1
$$

Subtract $t$ and $d_2$ from both sides:

$$
g < d_1 - d_2
$$

Call $e = d_1 - d_2$ the **skew**: how far the first write's clock is ahead of the second's.

$$
\boxed{\text{The newer write is lost when } e > g}
$$

**How much skew is needed? Anything more than the gap between the writes.** For Ana, $g = 1$ and $e = 3 - 0 = 3$. Since $3 > 1$, Pine is lost. Any skew above 1 second would have been enough. If the writes were 2 ms apart, a skew just over 2 ms would do it.

#### Step 4: Run it yourself

Save this as `lww.py` and run `python3 lww.py`. Each write is a pair: (value, stamp).

```python
def lww(stored, incoming):
    """Each item is (value, stamp). Keep the larger stamp."""
    if stored is None or incoming[1] > stored[1]:
        return incoming
    return stored

def run(error_a, error_b, gap):
    t1 = 10.0                      # true time of write 1 (goes to A)
    t2 = t1 + gap                  # true time of write 2 (goes to B)
    w1 = ("Oak", t1 + error_a)     # A stamps with A's clock
    w2 = ("Pine", t2 + error_b)    # B stamps with B's clock
    a = lww(None, w1)              # A stores it and replies OK
    b = lww(None, w2)              # B stores it and replies OK
    a = lww(a, w2)                 # the replicas exchange copies
    b = lww(b, w1)
    print(f"skew={error_a - error_b:+.1f}  gap={gap:.1f}  A={a[0]}  B={b[0]}")

run(0.0, 0.0, 1.0)
run(0.5, 0.0, 1.0)
run(3.0, 0.0, 1.0)
run(-3.0, 0.0, 1.0)
```

It prints:

```text
skew=+0.0  gap=1.0  A=Pine  B=Pine
skew=+0.5  gap=1.0  A=Pine  B=Pine
skew=+3.0  gap=1.0  A=Oak  B=Oak
skew=-3.0  gap=1.0  A=Pine  B=Pine
```

Only the third run loses data. The fourth has a large clock error too, but in the harmless direction.

#### Step 5: Faded example

> [!question] Fill in the blanks  
> Times are in milliseconds (ms). Replica C's clock is 40 ms **fast**. Replica D's clock is 80 ms **slow**. Write 1 goes to C at true time 500. Write 2 goes to D at true time 590.
>
> 1. $s_1 = $ ____
> 2. $s_2 = $ ____
> 3. $g = $ ____ and $e = $ ____
> 4. Which write survives?

> [!check]- Answer & Why
>
> 1. $s_1 = 500 + 40 = 540$.
> 2. $s_2 = 590 - 80 = 510$. A slow clock has a negative error.
> 3. $g = 90$ and $e = 40 - (-80) = 120$.
> 4. **Write 1** survives, so the newer write 2 is lost, because $120 > 90$.
>
> Neither clock is off by more than the 90 ms gap on its own. What matters is the **difference between them**, and errors in opposite directions add up.

---

### First-Principles Mechanism & Misconceptions

#### Why the rule cannot notice

The function `lww` receives two values and two stamps. **True time is not one of its inputs.**

Compare two different histories:

|  | History X (Ana's bug) | History Y (harmless) |
| --- | --- | --- |
| Pine written to B | true time 11, stamp 11 | true time 11, stamp 11 |
| Oak written to A | true time **10**, A is 3 s fast, stamp 13 | true time **13**, A is correct, stamp 13 |
| Copies exchanged | true time 20 | true time 20 |
| Correct survivor | Pine | Oak |

Each replica sees the same values, the same stamps, and the same clock readings in both histories. These are **indistinguishable executions**. The rule must give the same answer in both, so it keeps Oak, which is wrong in X.

That is why there is no error. From the replica's point of view, ignoring a smaller stamp is normal, correct operation.

#### Misconception 1: "The larger timestamp means the later write"

> [!question] Predict  
> A stored value has stamp 13. A write arrives with stamp 11. Can you conclude that the arriving write was made earlier?

> [!check]- Answer & Why  
> **Refute:** No. In history X, the write stamped 11 was made one second *after* the write stamped 13.
>
> **Repair:** A larger timestamp means only that **some clock showed a larger number**. It tells you the true order only if the gap between the writes is larger than the clock skew working against them. The replica knows neither quantity from the stamps.

#### Misconception 2: "It was saved to disk, so it is safe"

`fsync` (forcing data onto durable storage) protects a write against power loss. It does not protect it against a rule that **deliberately** replaces or ignores it. Ana's Pine could be safely on B's disk at true time 11 and still be deleted by B at true time 20. Extra copies do not help either if every copy applies the same rule to the same stamps.

#### Boundary conditions: when LWW is acceptable

| Situation | Is LWW acceptable? |
| --- | --- |
| Each key is written only once and never reused | Yes. There are never two different values to choose between. |
| Losing a value is harmless, such as a cached page that can be rebuilt | Often yes, if the team has decided this on purpose. |
| Writes to one key are always farther apart than the worst clock skew | It keeps the newer one, but only while that **assumption** holds. A failed clock correction can break it. |
| Every acknowledged update matters, such as payments or stock counts | No. |

If $e = g$ exactly, the two stamps are equal and "keep the larger" picks no winner. The script above would leave each replica with its first value, so LWW as written needs more than this to handle equal stamps.

LWW is a real design choice. Apache Cassandra, for example, uses timestamps this way to choose between values written to the same column.

---

### Contrasting Cases

| Case | Setup | Acknowledged write silently lost? | Why |
| --- | --- | --- | --- |
| **A** | First writer's clock 3 s ahead, gap 1 s | **Yes** | $e = 3 > g = 1$ |
| **B** | First writer's clock 3 s **behind**, gap 1 s | No | $e = -3$. The error makes the newer stamp win by even more. |
| **C** | First writer's clock 3 s ahead, gap 10 s | No | The real gap is larger than the skew. |
| **D** | **One** server. A clock correction moves it back 500 ms between two writes 100 ms apart. | **Yes** | Stamps are 10.000 and then 9.600. No second machine or network failure is needed. |
| **E** | Perfect clocks. A cart holds milk. One client saves "milk, eggs" and another saves "milk, bread", neither having seen the other's change. | **Yes** | The later cart replaces the earlier one, and eggs vanish. |
| **Non-example** | A compare-and-set on a single copy returns "failed" because the value changed | No | The write was refused and the client was **told**, so it can retry. |

Case E is the **lost update** from *Interleavings and the Lost Update* in a new form. There, two steps each read the old value and one overwrote the other's result. Correct clocks do not fix it, because picking one whole value cannot keep both changes.

---

### Exit Check (Unassisted Production)

Answer each one on paper before opening it.

> [!question] 1. Mechanism recall  
> State the condition under which LWW discards the newer of two writes. Then explain why no error appears.

> [!check]- Answer & Why  
> The newer write is lost when $e > g$: the older write's clock is ahead of the newer write's clock by more than the real time between them.
>
> No error appears because the replica compares stamps only. Discarding the smaller stamp is exactly what the rule is meant to do, and true time is invisible to it.

> [!question] 2. Discrimination  
> Which of these is a silent loss of an acknowledged write?
>
> - (i) A client's request times out, and the value is later found to be absent.
> - (ii) A client receives "OK", and after the replicas swap copies an older value is in place. Nothing is logged as an error.
> - (iii) A client receives "write rejected".

> [!check]- Answer & Why  
> Only **(ii)**.
>
> In (i) the write was never acknowledged, so the client knows the outcome is uncertain. In (iii) the client was told the write failed. In (ii) the client has every reason to believe the value was saved, so it will not retry.

> [!question] 3. Construct a trace  
> A thermostat's limit is set to **30**, then corrected to **25** just 40 ms later. The two writes go to different replicas. Build a trace in which 25 is lost. Give both clock errors, both stamps, and the smallest whole number of milliseconds of skew that guarantees the loss.

> [!check]- Answer & Why  
> One valid trace (yours may use other numbers):
>
| True time (ms) | Write | Clock error | Stamp |
| --- | --- | --- | --- |
| 1000 | 30 to replica A | +60 | 1060 |
| 1040 | 25 to replica B | 0 | 1040 |
>
> After the exchange both replicas hold 30, because 1060 is larger than 1040.
>
> Any valid trace needs $e > 40$. The smallest whole number is **41 ms**. At exactly 40 the stamps are equal, and the rule does not pick a winner. Check that A's error minus B's error exceeds 40, with A being the replica that took the **first** write.

> [!question] 4. Novel transfer: the hostile reviewer  
> A designer says: "We have three replicas, and every write must be stored by a majority before we say OK. So we cannot lose acknowledged writes."
>
> The replica that receives a request stamps it. A replica replies "received" even if LWW makes it ignore the value. Write 1 enters at A (clock 50 ms fast) at true time 100 and reaches A and B. Write 2 enters at C (clock correct) at true time 120 and reaches B and C. What does B keep, and is the designer right?

> [!check]- Answer & Why  
> Write 1 has stamp 150 and write 2 has stamp 120. **B keeps write 1** and ignores write 2, yet still replies "received". Write 2 has its majority (B and C), so the client gets OK.
>
> A later read that asks B and C and picks the larger stamp returns write 1. The designer is **wrong**.
>
> Two majorities of three always share a replica, so the two writes do meet at B. Meeting is not enough, because the rule B uses to choose between them relies on the clocks.

> [!question] 5. Spiral link: split-brain  
> A network partition leaves two sides that both accept writes to the same keys (split-brain). A teammate says: "When the network heals, LWW fixes it." What does LWW fix, and what does it not fix? Would perfect clocks change your answer?

> [!check]- Answer & Why  
> LWW fixes the **disagreement**: once the copies are exchanged and the stamps differ, the replicas hold the same value.
>
> It does **not** preserve the acknowledged writes. For each key written on both sides, one side's value is discarded without notice.
>
> Perfect clocks ensure that the truly newer value survives. The other side's write is still dropped, even though its writer may never have seen the winner. **Replicas agreeing is not the same as no data being lost.**

---

### Retention Anchors

**Primitives**

- **Last-write-wins:** for each key, keep the value with the larger timestamp.
- **Silent loss of an acknowledged write:** the system said OK, the value is later discarded, and nobody is told.

**Cause and effect**

- Clock errors differ → stamp order can reverse true order.
- Skew greater than the gap ($e > g$) → the newer write is lost.
- The rule sees stamps but not true time → it cannot detect the reversal.
- One whole value is kept → changes made without seeing each other can be lost even with perfect clocks.

**Refuted**

- ~~A larger timestamp means a later write.~~
- ~~A write saved on disk or on a majority is safe from LWW.~~
- ~~If the replicas agree, nothing was lost.~~
