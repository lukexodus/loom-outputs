## What Does OK Promise?

**Scope of claims:** this unit uses a toy model with invented names and timings. Its results follow from the rules stated below, and the script output shown comes from an actual run. It makes no claim about any particular database product.

### Advance Organizer

In the previous unit, a leader shipped its log to followers. Now one question remains: **when may the leader tell the client "OK"?** The answer decides what you can lose and what can get stuck.

Three refreshers:

- **Shipping the log (ch03.it01):** the leader appends each write to its log and sends the entries in order to followers, and a follower's log position says how far it has got.
- **What a crash erases (ch00.it02):** a crash erases memory, while data written to disk and `fsync`ed (forced onto durable storage) survives a process crash or power cut, as long as the disk itself survives.
- **Safety and liveness (ch01.it05):** safety says a bad thing never happens, and liveness says a good thing eventually happens.

Two terms for today:

- An **acknowledgement** is a message saying "I have it."
- A **confirmed write** is one for which the client was told OK.

> [!question] Entry Prediction  
> Ana books seat 12. The leader saves the booking to its disk, `fsync`s, and replies "OK". One millisecond later the leader's machine is destroyed. Two followers are healthy. Is the booking safe?
>
> (a) Yes, it was `fsync`ed. (b) Yes, there are followers. (c) It depends. If so, on what?

> [!check]- Answer & Why  
> **(c).** It depends on whether the follower you continue from had the booking on its disk. `fsync` protects against losing memory, not against losing the disk. Followers help only with entries that have actually reached them.

### Intuition to Formalism (Concreteness Fading)

#### The toy model

1. One leader **L** takes all writes. **F1** and **F2** are followers.
2. A node "has" a write only after it is `fsync`ed there.
3. "L is lost" means L and its disk are gone for good. Anything not yet on a follower's disk never arrives.
4. The service then continues from one follower's log. This switch is often called **failover**. How the follower is chosen is outside this unit.

Ana's write reaches L at time 0:

| Node | Has it on disk | L hears its acknowledgement |
| --- | --- | --- |
| L | 2 ms | not needed |
| F1 | 7 ms | 10 ms |
| F2 (slow) | 497 ms | 500 ms |

L must choose what to wait for:

| Policy | L replies OK after | OK sent at |
| --- | --- | --- |
| Wait for no follower | its own disk | 2 ms |
| Wait for any one | its own disk and the first follower report | 10 ms |
| Wait for all | its own disk and both reports | 500 ms |

Now the names. **Synchronous acknowledgement** means L holds back OK until a follower reports the entry is on disk. The policy says which followers, or how many. **Asynchronous acknowledgement** means L replies without waiting for followers, although it still sends them the entry. Here "asynchronous" describes *waiting for replies*, not the asynchronous timing model you met earlier.

#### One trace as a picture: no waiting, L lost at 5 ms

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1
    participant F2
    C->>L: book seat 12 (0 ms)
    L->>L: fsync done (2 ms)
    L-->>C: OK (2 ms)
    L--xF1: entry never lands (needed until 7 ms)
    L--xF2: entry never lands (needed until 497 ms)
    Note over L: L and its disk lost (5 ms)
    Note over F1,F2: Neither follower has seat 12
```

#### Worked example: run all the cases

Save this as `ack.py` and run `python3 ack.py`.

```python
LEADER_DISK = 2                   # ms: leader has the write on disk
ON_DISK = {"F1": 7, "F2": 497}    # ms: follower has it on disk
ACK     = {"F1": 10, "F2": 500}   # ms: leader hears "I have it"

def ok_time(policy):
    if policy == "async":
        return LEADER_DISK
    if policy == "any-one":
        return min(ACK.values())
    return max(ACK.values())      # policy "all"

def outcome(policy, crash_at, survivor):
    if crash_at < ok_time(policy):
        return "no OK sent"
    if ON_DISK[survivor] < crash_at:
        return "OK, kept"
    return "OK, LOST"

for crash_at in [5, 100, 600]:
    print("leader lost at", crash_at, "ms")
    for policy in ["async", "any-one", "all"]:
        print(" ", policy,
              "| from F1:", outcome(policy, crash_at, "F1"),
              "| from F2:", outcome(policy, crash_at, "F2"))
```

Output:

```text
leader lost at 5 ms
  async | from F1: OK, LOST | from F2: OK, LOST
  any-one | from F1: no OK sent | from F2: no OK sent
  all | from F1: no OK sent | from F2: no OK sent
leader lost at 100 ms
  async | from F1: OK, kept | from F2: OK, LOST
  any-one | from F1: OK, kept | from F2: OK, LOST
  all | from F1: no OK sent | from F2: no OK sent
leader lost at 600 ms
  async | from F1: OK, kept | from F2: OK, kept
  any-one | from F1: OK, kept | from F2: OK, kept
  all | from F1: OK, kept | from F2: OK, kept
```

Read the 100 ms block step by step:

1. **async:** OK went out at 2 ms. F1 had the entry by 7 ms, so it is kept there. F2 did not have it yet, so it is lost there.
2. **any-one:** OK went out at 10 ms. The result matches async here, because *some* follower has the entry but not necessarily the one you continue from.
3. **all:** no OK yet, so no promise is broken. The client is **unsure**, not refused. F1 already has the booking, so it may still appear. A retry therefore needs the same request ID.

#### The general rule

The **data-loss window** is the stretch during which a write is confirmed but not yet on the disk of the follower you would continue from. Losing the leader inside that stretch can lose the write.

$$
\text{window for follower } f = \text{from } t_{OK} \text{ until } t_f
$$

Here $t_{OK}$ is when OK is sent and $t_f$ is when $f$ has the write on disk. If $t_f \le t_{OK}$, the window is empty.

| Policy | Window if you continue from F1 | Window if you continue from F2 |
| --- | --- | --- |
| async | 2 to 7 ms (5 ms long) | 2 to 497 ms (495 ms long) |
| any-one | empty | 10 to 497 ms (487 ms long) |
| all | empty | empty |

**Invariant:** a confirmed write is on disk at the leader and at every follower whose report the leader waited for before saying OK.

**Checkpoint:** before going on, say why "any-one" has an empty window for F1 but not for F2 in *this* example. If F2 had been the fast one, the two columns would swap for that policy.

### First-Principles Mechanism & Misconceptions

**Why waiting matters.** L cannot see F1's disk. Its only evidence is a message from F1. Until that arrives, L cannot know that a second copy exists. Waiting for proof costs at least a message to the follower, a disk write, and a message back.

#### Misconception 1

> [!question] Predict  
> "We `fsync` and we have two followers, so every write that got OK survives a leader crash." True or false with asynchronous acknowledgement?

> [!check]- Answer & Why  
> **False.** In the 5 ms case the write is confirmed and then lost from either follower.
>
> **Repair:** a confirmed write survives losing the leader *if it was durable on the copy you continue from*. If the leader only restarts with its disk intact, and you wait for it, the `fsync`ed write is still there. The danger comes from continuing without that disk.

#### Misconception 2

> [!question] Predict  
> "Waiting for every follower is strictly better." What happens to new writes if F2 becomes very slow? What if F2 dies and never returns?

> [!check]- Answer & Why  
> **Slow F2:** every write waits for it, even though L and F1 finished long ago. **Dead F2:** if L keeps insisting on F2, no new write ever gets OK. Safety holds, but liveness fails.
>
> **Repair:** each required follower adds a protected copy and also adds something that can stall you.

**Put a number on it.** Suppose each follower is unreachable 1% of the time, *independently*, and the leader is fine. New writes cannot be confirmed for this fraction of the time:

| Followers | Wait for all | Wait for any one |
| --- | --- | --- |
| 2 | $1 - 0.99^2 = 0.0199$ (about 2%) | $0.01^2 = 0.0001$ (0.01%) |
| 5 | $1 - 0.99^5 \approx 0.049$ (about 4.9%) | $0.01^5 = 10^{-10}$ |

With "all", adding followers makes stalls *more* likely. Independence matters: followers sharing one rack or power supply can fail together.

#### Boundary conditions

- **"I have it" must mean on disk.** A report sent from memory can be undone by a power cut.
- **Copies can fail together.** If every disk is destroyed, no acknowledgement policy saves the write.
- **A window means "can be lost", not "will be lost".** A real message already in flight might still arrive. Rule 3 of the toy model takes the worst case.
- **One leader is assumed.** Two nodes both acting as leader (split-brain) is a separate problem that waiting rules alone have not been shown to solve here.

### Contrasting Cases

|  | A: sensor readings | B: payment record | Non-example: "I sent it, so it's safe" |
| --- | --- | --- | --- |
| L says OK after | its own disk | its own disk and a follower's disk report | its own disk and handing the message to the network |
| Synchronous acknowledgement? | No | Yes, for that follower | **No** |
| Slow follower delays OK? | No | Yes, if it is one you wait for | No |
| Confirmed write can vanish with the leader? | Yes | Not if you continue from a follower that reported it | Yes |
| When it might be chosen | Small gaps are tolerable | Losing a confirmed write is unacceptable | It gives no extra guarantee |

Sending is not receiving: a sent message can still be delayed or dropped.

> [!question] Faded example: count the lost entries  
> L's log is at position 120. F1 has durably reached 118 and F2 has reached 90, and L knows both positions. L has sent every OK its policy allows. Then L is lost.
>
> **Step 1 (done for you), async:** confirmed through 120. Continuing from F1 loses $120 - 118 = 2$ entries. Continuing from F2 loses $120 - 90 = 30$.
>
> **Step 2 (yours), any-one:** what is the highest confirmed entry? How many confirmed entries are lost from F1, and from F2?
>
> **Step 3 (yours), all:** answer the same questions. What were the writes above that position doing?

> [!check]- Answer & Why  
> **any-one:** confirmed through **118**, the furthest any follower got. From F1, lose **0**. From F2, lose $118 - 90 = 28$. Entries 119 and 120 may disappear too, but they were never confirmed.
>
> **all:** confirmed through **90**, the position *both* have reached. Lose **0** confirmed entries from either. Entries 91 to 120 were still waiting for OK. Protection was bought with 30 waiting writes.

### Exit Check (Unassisted Production)

Answer all four without scrolling up, and give a reason for each.

> [!question] 1. Mechanism recall  
> Explain how a write can be `fsync`ed, confirmed, and still vanish.

> [!check]- Answer & Why  
> The `fsync` was on the leader's disk only. The leader replied before the follower you later continue from had the entry. The leader and its disk were then lost inside that window.

> [!question] 2. Discrimination  
> L waits for both followers to say "received". They say it once the entry is in memory, and `fsync` a moment later.
>
> (a) L's disk is destroyed and both followers keep running. Is a confirmed write still there?  
> (b) Right after OK, both followers lose power before `fsync`, and L's disk is destroyed. Is it still there?

> [!check]- Answer & Why  
> (a) **Yes**, both followers still hold it in memory and can write it to disk.  
> (b) **No**, every copy is gone. L waited, but it waited for *receipt*, not durability. "Synchronous" alone does not tell you what was promised. Ask what the follower did before replying.

> [!question] 3. Novel transfer  
> There are five followers, and L waits for **any two**. L's disk takes 2 ms. Reports arrive at 8, 12, 15 and 40 ms, and the fifth follower is dead.
>
> (a) When is OK sent?  
> (b) How many dead followers make writes stall?  
> (c) L is then lost, and no follower has lost its disk. How many followers must you inspect to be sure of finding a given confirmed write?

> [!check]- Answer & Why  
> (a) **12 ms**, when the second report arrives.  
> (b) **Four or more.** With three dead, two can still report.  
> (c) **Four.** You are guaranteed only two holders, so three followers might lack the write. Any four of five must overlap the two holders. This is set intersection.

> [!question] 4. Spiral link: safety and liveness  
> P: "Every confirmed write is in the copy we continue from."  
> Q: "Every write eventually gets OK."
>
> Classify P and Q. Which is broken by (a) wait-for-all with F2 permanently dead, and (b) Ana's write under async with L lost at 5 ms?

> [!check]- Answer & Why  
> P is **safety** and Q is **liveness**.  
> (a) **Q** is broken, because new writes wait forever. P still holds, since anything confirmed reached both followers. If F2 were merely slow, Q would hold: the OK is late but arrives.  
> (b) **P** is broken, at the definite moment the service continues from a copy without seat 12.

**Gate:** move on when you can answer all four and explain why. If 1 or 2 was hard, revisit *What a crash erases*, because the window depends on knowing which copies are durable. If 3 was hard, revisit majority quorum and set intersection. If 4 was hard, revisit *Safety and Liveness*.

### Retention Anchors

**Primitives**

- **Synchronous acknowledgement:** wait for a follower's report before OK.
- **Asynchronous acknowledgement:** say OK without waiting for it.
- **Data-loss window:** confirmed, but not yet on the copy you would continue from.

**Causal edges**

- Reply earlier → less waiting → confirmed writes may exist on the leader alone.
- Require more followers → more protected copies → more things that can delay or stall a write.
- No OK → outcome unknown → retry with the same request ID.

**Refuted**

- "An acknowledged write always survives failover." It depends on what was durable, and where, before the OK.
- "Waiting for every follower is strictly better." One dead required follower can stop all new confirmations.

**Next:** followers can be behind the leader. What does a client see when it *reads* from one?
