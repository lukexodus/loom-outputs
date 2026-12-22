## Lamport Clocks

### Advance Organizer

**Goal.** By the end of this unit you can write the Lamport clock rules from a blank file, stamp a trace by hand, and show two unrelated events whose stamps make one *look* earlier than the other.

**Refreshers**

- **Toy unreliable network (ch00.it04):** messages between processes can be delayed, lost, duplicated, or reordered.
- **Happens-before (ch02.it03):** $a \to b$ ("$a$ happens before $b$") if $a$ comes earlier in the same process, or $a$ sends a message that $b$ receives, or a causal chain of those steps links them. If neither $a \to b$ nor $b \to a$, the events are **concurrent**.

**Words used here**

- A **process** is one running program with its own memory.
- An **event** is one step it takes: a local step, a send, or a receive.
- A **stamp** is a label attached to an event.

**When the procedure applies.** Use it when you need numbers that never contradict cause and effect, and wall clocks cannot be trusted because of skew and drift.

**Spiral link (ch00.it01, State and Handlers).** The whole algorithm is one variable of state and one handler per kind of event.

---

> [!question] Entry Prediction  
> Machine B's wall clock runs behind A's, so B's log can show a message arriving *before* A sent it. A teammate proposes: "Drop wall clocks. Each process keeps a counter and adds 1 for every event."
>
> A does two local events and then sends a message. B has done nothing yet, and receives it. What stamps do the send and the receive get? What is wrong?

> [!check]- Answer & Why  
> The send is stamped **3** and the receive is stamped **1**. The effect is numbered earlier than its cause.
>
> Each counter only knows about its own process. The fix is for the message to **carry the sender's number**, and for the receiver to jump **past** it.

---

### Conceptual Why + Worked Example

#### The three rules

A **logical counter** is an integer that counts steps and knows nothing about seconds. Every process starts its counter $C$ at 0.

| Event | Rule | Why |
| --- | --- | --- |
| Local step | $C = C + 1$, stamp the event with $C$ | A later step in one process must get a bigger number |
| Send | $C = C + 1$, stamp it, and put $C$ in the message | The message carries how far the sender had counted |
| Receive a message carrying $t$ | $C = \max(C, t) + 1$, stamp it | The receive must exceed **both** this process's past and the send |

The third row is the **max-then-increment receive rule**. $\max$ means "the larger of the two".

#### Why this works

Write $L(a)$ for the Lamport stamp of event $a$. The promise is:

$$
a \to b \implies L(a) < L(b)
$$

Read $\implies$ as "guarantees". Every direct causal step raises the number:

1. **Same process:** the counter never goes down, and every event adds 1.
2. **Send to receive:** the receive gets $\max(C, t) + 1$, which is greater than $t$.

A causal chain is a series of such steps. The number rises at every step, so it is higher at the end than at the start.

#### Worked trace

Three processes, P1, P2, and P3. The rows are listed in the real-time order seen by an imaginary outside observer. No process can see that order.

| Order | Process | Event | Calculation | Stamp | Rationale |
| --- | --- | --- | --- | --- | --- |
| 1 | P1 | a: local | 0 + 1 | 1 | First step |
| 2 | P1 | b: local | 1 + 1 | 2 | Same process, so bigger |
| 3 | P1 | c: send m1 to P2 | 2 + 1 | 3 | m1 carries 3 |
| 4 | P3 | d: local | 0 + 1 | 1 | P3 has heard from nobody |
| 5 | P2 | e: local | 0 + 1 | 1 | P2 has heard from nobody yet |
| 6 | P2 | f: receive m1 | max(1, 3) + 1 | 4 | Jumps past the send |
| 7 | P2 | g: send m2 to P3 | 4 + 1 | 5 | m2 carries 5 |
| 8 | P3 | h: receive m2 | max(1, 5) + 1 | 6 | Jumps past the send |
| 9 | P1 | i: local | 3 + 1 | 4 | P1 learned nothing from P2 or P3 |

**Causal structure of the trace.** You can follow arrows from x to y exactly when $x \to y$. Stamps are in brackets.

```mermaid
flowchart LR
  subgraph P1
    a["a local [1]"] --> b["b local [2]"] --> c["c send m1 [3]"] --> i["i local [4]"]
  end
  subgraph P2
    e["e local [1]"] --> f["f receive m1 [4]"] --> g["g send m2 [5]"]
  end
  subgraph P3
    d["d local [1]"] --> h["h receive m2 [6]"]
  end
  c -- m1 --> f
  g -- m2 --> h
```

#### Misconception: "a smaller stamp means it caused the other"

Look at **d [1]** and **c [3]**. No arrow path leads from d to c or from c to d, so they are concurrent. The stamps suggest d came first, yet in real time d happened *after* c.

Now imagine P3 had done 10 unrelated local steps before d. Then d would be stamped 11, "after" c. No message and no cause changed, only how busy P3 was.

| What you observe (two different events) | What you may conclude |
| --- | --- |
| $a \to b$ | $L(a) < L(b)$ |
| $L(a) < L(b)$ | Either $a \to b$ **or** they are concurrent |
| $L(a) = L(b)$ | They are concurrent |
| $L(a) > L(b)$ | $a$ did **not** happen before $b$ |

The promise runs one way only. Stamps can rule a causal direction out, but cannot prove one.

#### Breaking ties: a total order

A **total order** lines up *every* pair of events, with no ties. Give each process a unique ID and compare the pair `(stamp, process ID)`: the smaller stamp goes first, and the ID decides only when stamps are equal. This is **total order by tie-break**.

For the trace above:

`a(1,1), e(1,2), d(1,3), b(2,1), c(3,1), i(4,1), f(4,2), g(5,2), h(6,3)`

This order never puts an effect before its cause. Where it orders concurrent events, such as e before b, the choice is an agreed convention and says nothing about what really happened first.

#### The same trace as runnable code

State is a dictionary, and each kind of event has a handler. Python compares pairs by the first item, then by the second on a tie, which is exactly the tie-break rule.

```python
def on_local(state):
    state["counter"] += 1
    return (state["counter"], state["pid"])

def on_send(state):
    return on_local(state)          # a send is an event, so count it

def on_receive(state, msg_counter):
    state["counter"] = max(state["counter"], msg_counter) + 1
    return (state["counter"], state["pid"])

p1 = {"pid": 1, "counter": 0}
p2 = {"pid": 2, "counter": 0}
p3 = {"pid": 3, "counter": 0}

log = {}
log["a"] = on_local(p1)
log["b"] = on_local(p1)
log["c"] = on_send(p1)
log["d"] = on_local(p3)
log["e"] = on_local(p2)
log["f"] = on_receive(p2, log["c"][0])   # [0] is the counter in the pair
log["g"] = on_send(p2)
log["h"] = on_receive(p3, log["g"][0])
log["i"] = on_local(p1)

print(*sorted(log, key=log.get))         # sort event names by their pairs
```

Expected output: `a e d b c i f g h`

---

### Faded Example

Process IDs are A = 1, B = 2, C = 3. Message m1 is delayed and arrives after m2.

| Order | Process | Event | Stamp |
| --- | --- | --- | --- |
| 1 | C | w: local | 1 |
| 2 | C | x: local | 2 |
| 3 | C | y: send m0 to A | 3 |
| 4 | A | p: send m1 to B | 1 |
| 5 | A | q: receive m0 | ____ |
| 6 | A | r: send m2 to B | ____ |
| 7 | B | s: local | 1 |
| 8 | B | t: receive m2 | ____ |
| 9 | B | u: receive m1 (late) | ____ |

> [!question] Fill the gaps
>
> 1. Fill the four blank stamps and show each calculation.
> 2. Write the total order.
> 3. Name two concurrent events with *different* stamps.
> 4. A teammate writes the receive rule as `max(counter, msg_counter + 1)`. Which row goes wrong?

> [!check]- Answer & Why  
> **1.**
>
> - q = max(1, 3) + 1 = **4**
> - r = 4 + 1 = **5**
> - t = max(1, 5) + 1 = **6**
> - u = max(6, 1) + 1 = **7**
>
> At u, the old value 1 does not pull B's counter backward. Reordering cannot make a process's stamps decrease.
>
> **2.** `p, s, w, x, y, q, r, t, u`. The three events stamped 1 are ordered by process ID: p (A), s (B), w (C).
>
> **3.** One answer is s [1] and y [3]. Neither has a causal path to the other, even though s has the smaller stamp.
>
> **4.** Row 9. The faulty rule gives max(6, 1 + 1) = 6, so u gets the same stamp as t. But $t \to u$ because both are on B, so the promise $L(t) < L(u)$ is broken. The `+ 1` must be applied **after** taking the max.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| **Crash, counter only in memory** | It restarts at 0 and reuses old numbers, so later events can get smaller stamps | Keep a durable ceiling (below) |
| **Information travels outside stamped messages**, such as a person reading one screen and typing into another | A real cause is invisible to the clocks, so the effect may get a smaller stamp | Carry the stamp along every such path |
| **Loss** | Gaps appear in the numbers | Harmless to ordering |
| **Duplicate delivery** | Each copy is stamped as a new receive; the application may also repeat its action | Use durable request-ID deduplication or an idempotent operation |
| **Two processes share an ID** | Ties can remain | Enforce unique IDs |
| **Byzantine sender** puts an enormous number in a message | Honest counters jump to it | The basic rules assume honest senders |
| **You need elapsed time**, such as "30 seconds passed" | Counters cannot tell you | Use a monotonic clock for durations on one machine |

**Surviving a crash.** Before using any numbers, write "I may use up to 1000" to durable storage and fsync it. After a restart, set the counter to 1000, so the next event is 1001. Raise and fsync the ceiling before going past it. Skipped numbers are harmless, but reused numbers are not.

**A total order is not a complete view.** You can sort the events you *have*, but an event with a smaller pair may still be in flight. In an asynchronous network, silence does not prove that nothing is coming. A protocol that must act on the final order needs extra communication or waiting, and a partition can stall it. Lamport clocks alone do not provide agreement.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Exit 1: Implement from blank  
> In a new file, write `on_local(state)`, `on_send(state)`, and `on_receive(state, msg_counter)`. Each returns `(counter, pid)`. Then paste this test below your functions and run it.
>
> 
>
```python
a = {"pid": 1, "counter": 0}
b = {"pid": 2, "counter": 0}
s = on_send(a)
assert s == (1, 1)
assert on_local(b) == (1, 2)
assert on_receive(b, s[0]) == (2, 2)
on_local(b)
on_local(b)
assert on_receive(b, s[0]) == (5, 2)   # duplicate of an old message
assert on_receive(a, 5) == (6, 1)
print("PASS")
```

> [!check]- Answer & Why
>
> 
>
```python
def on_local(state):
    state["counter"] += 1
    return (state["counter"], state["pid"])

def on_send(state):
    return on_local(state)

def on_receive(state, msg_counter):
    state["counter"] = max(state["counter"], msg_counter) + 1
    return (state["counter"], state["pid"])
```
>
> - A failure at the first `(2, 2)` check often means you forgot the `+ 1`, so the receive tied with the send.
> - A failure at `(5, 2)` often means you overwrote the counter with the message value, or put the `+ 1` inside the max.

> [!question] Exit 2: Stamp by hand, then expose a false order  
> IDs are X = 1, Y = 2, Z = 3. In real-time order:
>
> 1. Y: j sends m1 to X
> 2. Z: k local
> 3. Z: l sends m2 to Y
> 4. X: m local
> 5. X: n local
> 6. Y: o receives m2
> 7. X: p receives m1
> 8. X: q sends m3 to Z
> 9. Z: r receives m3
>
> Stamp every event and give the total order. A colleague says, "l is 2 and q is 4, so l helped cause q." Refute or confirm this.

> [!check]- Answer & Why
>
| j | k | l | m | n | o | p | q | r |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2 | 1 | 2 | 3 | 3 | 4 | 5 |
>
> Total order: `m, j, k, n, l, p, o, q, r`
>
> **The claim is false.** The only path out of l goes to o on Y (and also along Z's own later event, r). Nothing leads from o to X, so there is no path from l to q. There is also none from q to l. They are concurrent, and $L(l) < L(q)$ does not show causation.

> [!question] Exit 3: Transfer to a hostile review  
> Two replicas store a user's screen theme. A network partition separates them. Conflicts are resolved by last-write-wins on `(Lamport stamp, replica ID)`.
>
> - R1 (ID 1) has counter 40. At 10:00 Ana writes `dark` there.
> - R2 (ID 2) has counter 7. At 10:05 Ben writes `light` there.
>
> Treat each write as one event at its replica.
>
> 1. Which value survives after the partition heals?
> 2. A reviewer says, "Lamport stamps fixed our clock problem, so no acknowledged write is silently lost." Respond.
> 3. Now suppose Ben's phone can reach both replicas. He reads `dark` from R1 and *then* writes `light` to R2, but the phone sends no stamp. What goes wrong, and what is the fix?

> [!check]- Answer & Why  
> **1.** Ana's write is stamped (41, 1) and Ben's (8, 2), so **`dark` survives**, although Ben wrote later in real time.
>
> **2.** The claim is false. In the first scenario the writes are concurrent. Last-write-wins keeps one and silently discards the other, even though both were acknowledged. Lamport stamps make the replicas choose the *same* winner, but do not preserve the loser or reveal that the writes were concurrent.
>
> **3.** Ben's write now causally depends on Ana's: he read her value first. The replicas cannot see that path, so R2 still assigns (8, 2) and Ben's newer choice loses.
>
> The fix is for the read to return stamp 41, and for Ben's phone to send 41 with the write. R2 computes max(7, 41) + 1 = **42**, and (42, 2) beats (41, 1). This repairs the causal case only. Truly concurrent writes can still be lost.

---

### Retention Anchors

**Decision triggers**

- "Effects must never be numbered before causes": Lamport clocks can do this.
- "All processes need the same way to sort these events": use `(stamp, ID)`, and ask separately how they know they have all the events.
- "Did one event cause the other, or were they concurrent?": a Lamport stamp alone is not enough. The next unit takes up this question.

**Invariant**

$$
a \to b \implies L(a) < L(b)
$$

The reverse does **not** follow.

**The procedure in one line:** count every event; on receive, take the max and *then* add 1.

**Error traps**

- Reading "smaller stamp" as "caused" or "happened earlier".
- Forgetting that a send is an event.
- Using `max(C, t + 1)`.
- Losing the counter in a crash.
- Letting causality travel through a path that carries no stamp.
