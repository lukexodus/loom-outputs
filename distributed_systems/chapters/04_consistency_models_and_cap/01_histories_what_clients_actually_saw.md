## Histories: What Clients Actually Saw

### Advance Organizer

**Goal.** Turn a messy message trace into a short, exact record of what the clients saw. Then say which requests happened one before another and which overlapped.

**Two refreshers.**

- **Happens-before:** event X happens-before event Y if a chain of same-process steps and messages leads from X to Y. If no chain leads either way, the two events are *concurrent*.
- **Stale reads and your own writes:** a lagging replica can answer a read with an old value, even a value the reader has itself already replaced.

**When to use this procedure.** Use it when you have a bug report, a test log or a design claim, and you must argue about *behavior* without trusting what the servers say about themselves.

**Words used here.**

- A **client** is a program that sends requests. A **server** answers them.
- A **register** is one named storage slot that you can write or read, such as a single key `price`.

> [!question] Entry Prediction  
> `price` starts at 10. Client A sends "write 12" at time 0. Client B sends "read" at time 2. A gets "ok" at time 8. Client C sends "read" to a follower at time 10.
>
> Must B get 12, since A sent first? If C gets 10, is that the same kind of event as B getting 10?

> [!check]- Answer & Why  
> B does **not** have to get 12. A sent first, but A's message can still be in flight when B's read reaches the server.
>
> C is different. A had already received "ok" before C even asked. B's read ran *during* the write, while C's read started *after* the write had finished. The rest of this unit makes that difference precise.

### Conceptual Why + Worked Example

#### An operation is an interval

A client cannot see inside a server. It knows only what it asked, what answer came back, and when.

- The **invocation** is the moment the client sends a request.
- The **response** is the moment the client receives the answer.
- An **operation** is one request from invocation to response. It has a duration, so picture it as an interval, not a dot.
- A **history** is the list of all invocations and responses, with their values, in time order.

The times come from an imagined observer with one perfect clock who watches every client. Server-to-server messages are not in the history.

#### The tempting mistake: "it happens when I send it"

A server cannot change its data because of a message it has not received.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 240" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) A sends first, but B's read reaches the server first</title>  
<rect width="600" height="240" fill="#fff" />  
<text x="10" y="18" fill="#222" font-weight="bold">(svg_diagram) Sent first, arrived second. Time runs left to right.</text>  
<g stroke="#999"><line x1="55" y1="50" x2="580" y2="50" /><line x1="55" y1="120" x2="580" y2="120" /><line x1="55" y1="190" x2="580" y2="190" /></g>  
<g fill="#222"><text x="15" y="54">A</text><text x="15" y="124">Server</text><text x="15" y="194">B</text></g>  
<g stroke="#222" stroke-width="1.5" marker-end="url(#arrST)"><line x1="70" y1="50" x2="430" y2="120" /><line x1="190" y1="190" x2="250" y2="120" /><line x1="250" y1="120" x2="370" y2="190" /><line x1="430" y1="120" x2="550" y2="50" /></g>  
<g fill="#222" text-anchor="middle"><text x="120" y="40">t=0 send write 12</text><text x="550" y="40">t=8 gets ok</text><text x="250" y="110">t=3 read: still 10</text><text x="440" y="140">t=6 becomes 12</text><text x="190" y="212">t=2 send read</text><text x="370" y="212">t=5 gets 10</text></g>  
</svg>

The invocation only says when the client *started asking*. It does not say when anything changed.

#### Before, or overlapping

For two operations A and B, write $\text{inv}$ for invocation time and $\text{res}$ for response time.

| Relation | Test | Meaning |
| --- | --- | --- |
| A is **before** B | $\text{res}(A) < \text{inv}(B)$ | A was completely finished before B began |
| B is **before** A | $\text{res}(B) < \text{inv}(A)$ | The reverse |
| A and B **overlap** | neither test passes | At some moment both were unfinished, or their ends touch |

Overlap does not mean "at the same instant," and it does not tell you which one the server handled first.

#### What a register is supposed to do

The **read-write register specification** is the rulebook for a register when operations run strictly one at a time:

1. The register starts with a stated initial value.
2. `write(v)` makes the current value `v` and returns "ok".
3. `read()` returns the current value and changes nothing.

So each read must return the value of the latest write earlier in the list, or the initial value if there is none.

This rulebook judges a **single-file list**, where each operation finishes before the next starts. By itself it does not say how to arrange operations that overlap.

#### The procedure

| Step | Action | Why |
| --- | --- | --- |
| 1 | Keep only client sends and client receipts | Only these were visible from outside |
| 2 | Pair each invocation with its response | This creates the intervals |
| 3 | Handle missing or negative answers | Silence and refusal mean different things |
| 4 | Label pairs "before" or "overlap" | This records exactly what order is known |
| 5 | Check single-file parts against the register rules | Here the rulebook gives a clear verdict |

#### Worked trace

A leader L copies writes to a follower F **asynchronously** (it says "ok" without waiting for F). `price` starts at 10. Times are in milliseconds.

| t | Event |
| --- | --- |
| 0 | A sends `write 12` to L |
| 2 | B sends `read` to L |
| 3 | L receives B's read and replies 10 |
| 5 | B receives 10 |
| 6 | L receives A's write, sets 12, replies ok, sends a copy to F |
| 8 | A receives ok |
| 10 | C sends `read` to F |
| 11 | F replies 10 |
| 13 | C receives 10 |
| 14 | A sends `write 15` to L |
| 15 | L sets 15 and replies ok, but **the reply is lost** |
| 17 | F receives the copy of 12 |
| 20 | A times out |
| 22 | B sends `read` to L |
| 23 | L replies 15 |
| 25 | B receives 15 |

**Step 1.** Delete t = 3, 6, 11, 15, 17 and 23. *Why:* they happen inside servers, and no client saw them.

**Step 2.** Pair what remains.

| Name | Client | Operation and result | inv | res |
| --- | --- | --- | --- | --- |
| W1 | A | write 12, ok | 0 | 8 |
| R1 | B | read, returns 10 | 2 | 5 |
| R2 | C | read, returns 10 | 10 | 13 |
| W2 | A | write 15, **no answer** | 14 | none |
| R3 | B | read, returns 15 | 22 | 25 |

**Step 3.** W2 is **pending**: it was invoked and has no response. Keep it, with an interval that stays open forever. *Why:* a timeout tells A nothing about whether L applied the write. Here L did, and R3 saw 15. Deleting W2 would leave a value that nobody wrote.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 250" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Client history of the price register as intervals</title>  
<rect width="660" height="250" fill="#fff" />  
<text x="10" y="18" fill="#222" font-weight="bold">(svg_diagram) What the clients saw (initial price = 10)</text>  
<g fill="#222"><text x="15" y="74">Client A</text><text x="15" y="134">Client B</text><text x="15" y="184">Client C</text></g>  
<g stroke="`#1f5fa8`" stroke-width="8"><line x1="90" y1="70" x2="250" y2="70" /><line x1="130" y1="130" x2="190" y2="130" /><line x1="290" y1="180" x2="350" y2="180" /><line x1="530" y1="130" x2="590" y2="130" /><line x1="370" y1="70" x2="640" y2="70" stroke-dasharray="10 5" /></g>  
<path d="M638 62L655 70L638 78z" fill="`#1f5fa8`" />  
<g fill="#222" text-anchor="middle"><text x="170" y="58">W1: write 12, ok</text><text x="160" y="118">R1: read 10</text><text x="320" y="168">R2: read 10</text><text x="500" y="58">W2: write 15, no answer</text><text x="560" y="118">R3: read 15</text></g>  
<line x1="90" y1="215" x2="630" y2="215" stroke="#222" />  
<g fill="#222" text-anchor="middle"><text x="90" y="232">0</text><text x="190" y="232">5</text><text x="290" y="232">10</text><text x="390" y="232">15</text><text x="490" y="232">20</text><text x="590" y="232">25 ms</text></g>  
</svg>

**Step 4.** Five operations make ten pairs. You can compute them by running this script with `python3 history.py`:

```python
NEVER = float("inf")  # no response was ever seen

def op(name, kind, value, inv, res):
    return {"name": name, "kind": kind, "value": value, "inv": inv, "res": res}

w1 = op("W1", "write", 12, 0, 8)
r1 = op("R1", "read", 10, 2, 5)
r2 = op("R2", "read", 10, 10, 13)
w2 = op("W2", "write", 15, 14, NEVER)
r3 = op("R3", "read", 15, 22, 25)
history = [w1, r1, r2, w2, r3]

def relation(a, b):
    if a["res"] < b["inv"]:
        return "before"
    if b["res"] < a["inv"]:
        return "after"
    return "overlaps"

def register_accepts(single_file, initial):
    current = initial
    for o in single_file:
        if o["kind"] == "write":
            current = o["value"]
        elif o["value"] != current:  # read returned something else
            return False
    return True

for i in range(len(history)):
    for j in range(i + 1, len(history)):
        a, b = history[i], history[j]
        print(a["name"], relation(a, b), b["name"])

print(register_accepts([w1, r2], 10))
```

Only two pairs overlap: **W1 with R1**, and **W2 with R3**. In the other eight, the first name is before the second.

**Step 5.** W1 is before R2, and no other write could fall between them, because W2 had not started. The single-file list is `write 12`, then `read returns 10`. The register rules **reject** it, so the script prints `False`.

That is a stale read, proven from client observations alone. Whether this system *promised* to prevent it is a separate question about its guarantees.

R1 also returned 10, but it overlaps W1. The register rules alone give no verdict on it.

#### Overlap is not the same as "concurrent"

W1 is before R2 on the observer's clock. Yet A sent C no message, so A's receipt of "ok" and C's send are *concurrent* under happens-before.

| Question | Tool |
| --- | --- |
| Could information have travelled from X to Y? | Happens-before (message chains) |
| Had operation A finished before B began? | The observer's timeline (intervals) |

### Faded Example

`stock` starts at 5. A **request ID** is a label that lets the server recognize a repeated request and apply it only once.

| t | Client-side event |
| --- | --- |
| 0 | D sends `write 4`, request ID d1 |
| 1 | E sends `read` |
| 4 | E receives 5 |
| 6 | D times out and resends `write 4`, ID d1 |
| 9 | D receives ok |
| 11 | E sends `read` |
| 12 | G sends `write 3` |
| 14 | E receives 4 |
| 18 | H sends `write 9` |
| 19 | H receives "rejected, nothing was applied" |
| 20 | E sends `read` |
| 23 | E receives 3 |

The first two rows are done for you.

| Name | Operation and result | inv | res |
| --- | --- | --- | --- |
| WD | write 4, ok | 0 | 9 |
| E1 | read, returns 5 | 1 | 4 |
| E2 | ? | ? | ? |
| WG | ? | ? | ? |
| WH | ? | ? | ? |
| E3 | ? | ? | ? |

> [!question] Fill the gaps
>
> 1. Complete the four rows. Why is WD one operation although D sent twice?
> 2. Label these pairs: (WD, E1), (WD, E2), (E2, WG), (WG, E3), (E2, E3).
> 3. What would go wrong if you deleted WG because G got no answer?

> [!check]- Answer & Why
>
| Name | Operation and result | inv | res |
| --- | --- | --- | --- |
| E2 | read, returns 4 | 11 | 14 |
| WG | write 3, pending | 12 | none |
| WH | rejected, remove it | 18 | 19 |
| E3 | read, returns 3 | 20 | 23 |
>
> 1. D wanted one change, and the same ID marks both sends as that one request. The interval runs from the **first** send to the answer. WH is removed because the reply states that nothing was applied. That is knowledge, unlike a timeout.
> 2. (WD, E1) overlap. WD is before E2. (E2, WG) overlap, since 12 < 14. (WG, E3) overlap, since WG never ended. E2 is before E3.
> 3. E3 returned 3, and WG is the only operation that writes 3. Without it, you would wrongly conclude that the server invented a value.

### Boundary Conditions & Failure Modes

#### Timestamps from different machines

The interval test assumes one clock. Suppose each machine's clock is at most $\varepsilon$ away from true time. Then you can be sure A is before B only if

$$
\text{inv}(B) - \text{res}(A) > 2\varepsilon
$$

Both timestamps may be wrong by $\varepsilon$, in opposite directions. If the gap is smaller, the order is **unknown**. Treat the pair as overlapping, so that you never claim an order you cannot prove. Monotonic clock readings from different machines cannot be compared at all.

#### Other traps

| Situation | What to do |
| --- | --- |
| No answer to a write | Keep it pending. It may have applied, may apply later, or may never apply. |
| No answer to a read | You may drop it. It returned nothing and changes nothing. |
| One client has two requests in flight | Test their intervals. Sharing a client does not put them in order. |
| Two writes use the same value | A read of that value cannot show which write it saw. In tests, write distinct values. |
| Retries without duplicate detection | The server may apply one operation twice. Record that risk, because the basic register rules assume one write has one effect. |
| Increment, compare-and-set, or several keys | The read-write rules are not enough. Write rules for those operations. |

#### What one history can prove

A completed read with a forbidden value is finite evidence of a broken safety rule, *if* the system promised that rule. A pending operation in a finite log does not prove a liveness failure, because the answer might still arrive. A clean history also proves nothing about other runs.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: build and judge a history  
> `limit` starts at 100. A server-side log is not available.
>
| t | Client-side event |
| --- | --- |
| 0 | P sends `read` |
| 1 | Q sends `write 200` |
| 3 | P receives 100 |
| 5 | Q receives ok |
| 6 | R sends `write 300` |
| 7 | P sends `read` |
| 9 | P receives 100 |
| 11 | R times out |
| 13 | Q sends `read` |
| 16 | Q receives 300 |
>
> 1. Write the history as intervals.
> 2. List every overlapping pair.
> 3. Which read can you reject using the register rules, and why? What can you say about the other two?

> [!check]- Answer & Why
>
| Name | Operation and result | inv | res |
| --- | --- | --- | --- |
| R1 | P reads 100 | 0 | 3 |
| W1 | Q writes 200, ok | 1 | 5 |
| W2 | R writes 300, pending | 6 | none |
| R2 | P reads 100 | 7 | 9 |
| R3 | Q reads 300 | 13 | 16 |
>
> Overlapping pairs: **(R1, W1), (W2, R2), (W2, R3)**. The other seven pairs are ordered. The timeout at t = 11 is not a response, so W2 does not end there.
>
> **Reject R2.** W1 finished at 5 and R2 began at 7. No write ever writes 100. So in any single-file list that keeps W1 ahead of R2, the value at R2 cannot be 100. Its overlap with W2 does not rescue it, because W2 writes 300.
>
> **R1** overlaps W1, so the register rules alone give no verdict.
>
> **R3** returned a value that the pending W2 supplies. It overlaps W2, so it cannot be rejected on this evidence.

> [!question] Transfer: answer a hostile reviewer  
> You report a stale read. Machine X logged that its write got "ok" at 120 ms. Machine Y logged that it sent a read at 123 ms and got the old value. Each clock is within 5 ms of true time.
>
> The reviewer says, "Your timestamps prove nothing."
>
> 1. Is the reviewer right?
> 2. Would a logged read time of 160 ms change your answer?
> 3. Design a test that establishes the order without trusting either clock.

> [!check]- Answer & Why
>
> 1. **Yes.** The gap is 3 ms, which is not greater than $2 \times 5 = 10$ ms. In true time, the read could have started before the write finished. The stale read is unproven, which also does not show that the system is correct.
> 2. **Yes.** The gap is then 40 ms, which exceeds 10 ms. The write finished before the read began, provided the 5 ms error bound really held. State that assumption in your report.
> 3. After X receives "ok", X sends a message to Y. Y sends its read only after receiving that message. Now "write response happens-before read invocation" follows from the message chain, so the write is before the read. Running both clients on one machine with one monotonic clock also works.

### Retention Anchors

**Decision triggers**

| When you notice | Ask |
| --- | --- |
| "I sent the write first, so the read must see it" | Had the write's **response** arrived before the read's invocation? |
| A timeout on a write | Did I keep it as pending? |
| Server logs offered as proof | What did the clients actually send and receive? |
| Timestamps from two machines | Is the gap larger than $2\varepsilon$? |

**Invariants of a well-built history**

- Every operation has exactly one invocation and at most one response.
- "A before B" means $\text{res}(A) < \text{inv}(B)$. Comparing invocation times alone is not enough.
- The register rules give a direct verdict on single-file lists.

**Error traps**

- Sending is not taking effect.
- Silence is not failure.
- Overlap is not "simultaneous."
- "Before" on a timeline does not imply happens-before.

**What comes next.** You can now record what happened, but you have no rule yet for judging a history full of overlaps. The next unit, on linearizability, supplies one.
