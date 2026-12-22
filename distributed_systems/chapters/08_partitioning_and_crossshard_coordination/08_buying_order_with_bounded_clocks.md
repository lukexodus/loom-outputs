## Buying Order With Bounded Clocks

### Advance Organizer

This unit is part of **partitioning and cross-shard coordination**. A *shard* (partition) holds one slice of the data, and different shards run on different machines with different clocks.

**Problem:** transaction T1 finishes on one shard. Later, T2 runs on another. You want timestamps to say "T1 first", even though the two shards never exchange a message.

Three refreshers:

- **Wall clocks lie (ch02.it01):** a machine's time-of-day clock can be wrong, and correction can make it jump.
- **Linearizability (ch04.it02):** if one operation finishes before another starts, the system's order must put the finished one first.
- **Replicated commit versus sagas (ch08.it07):** a replicated commit hides a transaction's changes until one commit decision, while a saga exposes each step as it goes.

Two terms used throughout:

- **True time** $t$ is what a perfect clock would show. No machine can read it, but we can when drawing a trace.
- A **commit timestamp** $s$ is the number stored with a transaction's writes to say where it falls in the order.

---

> [!question] Entry Prediction  
> Nodes A and B each have a clock within 5 ms of true time. A commits T1, stamps it with A's clock, and replies at once. After receiving the reply, a client sends T2, which reaches B $g$ ms after that reply was sent. B stamps T2 with B's clock.
>
> Can T2 get a smaller timestamp than T1? How large must $g$ be to make that impossible?

> [!check]- Answer & Why  
> Yes. Call each clock's error its **offset** $e$ (clock reading minus true time). If T1 happens at true time $t_0$:
>
> $$
> s_2 - s_1 = (t_0 + g + e_B) - (t_0 + e_A) = g + e_B - e_A
> $$
>
> The worst case is A fast ($e_A = +5$) and B slow ($e_B = -5$), giving $g - 10$. You need $g > 10$ ms.
>
> You cannot force clients to be slow. But the server can create that gap itself by **delaying its own reply**. That delay is what "buying order" means.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the failure

A user removes a coworker's access to a folder (**T1**, on node A). After seeing "done", the user adds a confidential file to that folder (**T2**, on node B).

A's clock is 4 ms fast. B's clock is 3 ms slow.

| True time | Event | Node's clock | Timestamp |
| --- | --- | --- | --- |
| 100 | A commits T1 (revoke) and replies | 104 | $s_1 = 104$ |
| 102 | B commits T2 (add file) | 99 | $s_2 = 99$ |

Each stored value keeps its timestamp as a version number. A read "as of 101" returns the newest values stamped 101 or earlier. It sees **the confidential file** (99) but **not the revocation** (104). The coworker can read the file.

This breaks consistent-prefix reads: the reader sees an effect without the step that came before it.

#### First new concept: clock uncertainty interval

Suppose a node knows its offset is never larger than $\varepsilon$ (epsilon) in either direction: $|e| \le \varepsilon$. It still does not know the true time, but it knows a range that contains it.

A **clock uncertainty interval** is that range:

$$
[\text{earliest},\ \text{latest}] = [C - \varepsilon,\ C + \varepsilon]
$$

Here $C$ is the node's clock reading. The promise is $\text{earliest} \le t \le \text{latest}$.

With $\varepsilon = 5$, node A reading 104 does not say "it is 104". It says "true time is somewhere from 99 to 109".

#### Second new concept: commit wait

**Commit wait** means picking a timestamp at the top of the interval, then holding the transaction back until that timestamp is certainly in the past.

1. When the commit request arrives, set $s = \text{latest}$.
2. Keep reading the clock until $\text{earliest} > s$.
3. Only then make the writes visible and reply.

```python
s = now().latest
while now().earliest <= s:
    sleep_briefly()
make_visible_and_reply(s)
```

#### Worked example

Same clocks, with $\varepsilon = 5$. Both offsets (+4 and −3) are inside the bound. Clocks tick in whole milliseconds.

| Step | What happens | Why |
| --- | --- | --- |
| 1 | T1 reaches A at $t = 100$. A reads 104, so its interval is [99, 109]. | A cannot tell where in this range the truth lies. |
| 2 | A sets $s_1 = 109$. | No true time up to now can be later than 109. |
| 3 | A waits until its clock reads 115, so earliest = 110. This happens at $t = 111$. | Now even the most pessimistic reading says 109 has passed. |
| 4 | A makes T1 visible and replies. | Everything that learns of T1 does so after true time 109. |
| 5 | The client sends T2, which reaches B at $t = 113$. B reads 110, interval [105, 115]. | B's clock is slow but within the bound. |
| 6 | B sets $s_2 = 115$, then does its own commit wait. | 115 is at least the true time, 113. |

Result: $s_2 = 115 > s_1 = 109$. No "as of" timestamp can include T2 while leaving out T1.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 280" width="100%" role="img" aria-label="(svg_diagram) Commit wait drawn against true time">  
<text x="10" y="18" font-size="14" font-weight="bold" fill="currentColor">(svg_diagram) Commit wait, drawn against true time</text>  
<text x="10" y="84" font-size="13" fill="currentColor">Node A</text>  
<text x="10" y="184" font-size="13" fill="currentColor">Node B</text>  
<line x1="80" y1="80" x2="720" y2="80" stroke="currentColor" stroke-opacity="0.4" />  
<line x1="80" y1="180" x2="720" y2="180" stroke="currentColor" stroke-opacity="0.4" />  
<rect x="110" y="70" width="418" height="20" fill="`#d97706`" fill-opacity="0.35" stroke="`#d97706`" />  
<text x="319" y="108" font-size="12" text-anchor="middle" fill="currentColor">commit wait, 11 ms: T1 invisible, no reply</text>  
<circle cx="110" cy="80" r="5" fill="`#2563eb`" />  
<text x="110" y="42" font-size="12" fill="currentColor">T1 arrives, A's clock = 104</text>  
<text x="110" y="58" font-size="12" fill="currentColor">interval [99, 109], s1 = 109</text>  
<circle cx="528" cy="80" r="5" fill="`#16a34a`" />  
<text x="528" y="58" font-size="12" text-anchor="middle" fill="currentColor">T1 visible + reply</text>  
<line x1="528" y1="80" x2="604" y2="180" stroke="currentColor" stroke-dasharray="5 4" />  
<polygon points="604,180 592.7,173.4 600.7,167.4" fill="currentColor" />  
<text x="580" y="130" font-size="12" fill="currentColor">client's next request</text>  
<circle cx="604" cy="180" r="5" fill="`#2563eb`" />  
<text x="604" y="205" font-size="12" text-anchor="middle" fill="currentColor">T2 arrives, B's clock = 110</text>  
<text x="604" y="221" font-size="12" text-anchor="middle" fill="currentColor">interval [105, 115], s2 = 115</text>  
<line x1="80" y1="248" x2="720" y2="248" stroke="currentColor" />  
<line x1="110" y1="243" x2="110" y2="253" stroke="currentColor" />  
<line x1="528" y1="243" x2="528" y2="253" stroke="currentColor" />  
<line x1="604" y1="243" x2="604" y2="253" stroke="currentColor" />  
<text x="110" y="268" font-size="12" text-anchor="middle" fill="currentColor">t = 100</text>  
<text x="528" y="268" font-size="12" text-anchor="middle" fill="currentColor">t = 111</text>  
<text x="604" y="268" font-size="12" text-anchor="middle" fill="currentColor">t = 113</text>  
<text x="319" y="268" font-size="12" text-anchor="middle" fill="currentColor">true time →</text>  
</svg>

#### Abstract: the rule and why it holds

**Assumption:** every interval, on every node, contains true time.

**Guarantee:** if T1 became visible or was acknowledged before T2's commit request was made, then $s_1 < s_2$. This is the real-time order constraint applied to transactions. Spanner, Google's distributed database, calls it *external consistency*.

Let $t_{\text{vis}}$ be when T1 first becomes visible and $t_{\text{req}}$ be when T2's request reaches B:

$$
s_1 < \text{earliest}_A \le t_{\text{vis}} \le t_{\text{req}} \le \text{latest}_B \le s_2
$$

| Link, left to right | What justifies it |
| --- | --- |
| $s_1 < \text{earliest}_A$ | A finished its commit wait |
| $\text{earliest}_A \le t_{\text{vis}}$ | A's clock is within its bound |
| $t_{\text{vis}} \le t_{\text{req}}$ | T2 really did come later |
| $t_{\text{req}} \le \text{latest}_B$ | B's clock is within its bound |
| $\text{latest}_B \le s_2$ | B picked its timestamp by the rule |

No step uses a message from A to B.

---

#### Faded example: you finish the trace

> [!question] Fill in the blanks  
> $\varepsilon = 3$. A's offset is +2 and B's is −2. T1 reaches A at $t = 200$. T2 reaches B 1 ms after A replies. Clocks tick in whole milliseconds.
>
> 1. A reads ____, so its interval is [____, ____], and $s_1 =$ ____.
> 2. A's wait ends at true time ____.
> 3. T2 arrives at $t =$ ____. B reads ____, so $s_2 =$ ____.
> 4. Is the order preserved?

> [!check]- Answer & Why
>
> 1. A reads **202**, interval **[199, 205]**, $s_1 =$ **205**.
> 2. Earliest is $(t + 2) - 3 = t - 1$. It first exceeds 205 at $t =$ **207**.
> 3. $t =$ **208**, B reads **206**, $s_2 =$ **209**.
> 4. **Yes**, since $209 > 205$.
>
> The wait lasted 7 ms, which is $2\varepsilon$ plus one tick. It is about $2\varepsilon$ because $s$ starts $\varepsilon$ *above* the clock reading, while earliest trails $\varepsilon$ *below* it.

> [!question] Now break the bound  
> Change only A's offset, to +10. A still *declares* $\varepsilon = 3$. Find $s_1$, the reply time and $s_2$. Which link in the chain fails?

> [!check]- Answer & Why  
> A reads 210, so $s_1 = 213$. Earliest is $t + 7$, which first exceeds 213 at $t = 207$. T2 arrives at 208, and $s_2 = 209$.
>
> **$209 < 213$: the order is violated.** The failed link is $\text{earliest}_A \le t_{\text{vis}}$: A believed earliest was 214 when true time was only 207.
>
> The wait still lasted 7 ms. A wait measures a *duration*, so a steady offset cancels out of it. It cannot cancel out of the timestamp.

#### Run it yourself

Save this as `commit_wait.py` and run `python commit_wait.py`.

```python
def interval(true_t, offset, eps):
    c = true_t + offset
    return c - eps, c + eps          # (earliest, latest)

def run(eps, e_a, e_b, gap, t=100):
    s1 = interval(t, e_a, eps)[1]
    while interval(t, e_a, eps)[0] <= s1:
        t += 1                       # commit wait on A
    s2 = interval(t + gap, e_b, eps)[1]
    print(f"s1={s1} reply_at={t} s2={s2}", "OK" if s2 > s1 else "VIOLATION")

run(eps=5, e_a=4,  e_b=-3, gap=2)    # s1=109 reply_at=111 s2=115 OK
run(eps=5, e_a=12, e_b=-3, gap=2)    # s1=117 reply_at=111 s2=115 VIOLATION
```

---

### First-Principles Mechanism & Misconceptions

#### Where $\varepsilon$ comes from

A node sets its clock by asking a **time server**, a machine with a high-quality reference clock. Two things leave it uncertain.

**1. The reply takes an unknown time to arrive.** Say the round trip is 2 ms and the server's reply says 500. The node sets its clock to 501, assuming the reply took half the round trip. In fact the reply may have taken anywhere from 0 to 2 ms. True time is in [500, 502], so the error can be up to 1 ms.

**2. The local clock then drifts.** *Drift* means it ticks slightly too fast or too slow. With an assumed drift limit of 200 µs per second and a sync every 30 s:

$$
200\ \mu s/s \times 30\ s = 6\ ms
$$

So $\varepsilon$ starts at 1 ms, grows to 7 ms, and drops back at the next sync. This rise-and-reset shape is called a *sawtooth*.

These match the figures in Google's 2012 Spanner paper: $\varepsilon$ of about 1 to 7 ms. Spanner's interface for this is called **TrueTime**. [Unverified] Present-day values may well be different.

#### Misconception 1: "Atomic clocks or GPS remove clock error"

> [!question] Predict  
> You install an atomic clock or GPS receiver as the reference in every data centre. Can you now set $\varepsilon = 0$ and skip the wait?

> [!check]- Answer & Why  
> **Refute:** no. Better hardware improves the *reference*. Your database process reads a *different* clock, the one in its own machine. Getting the reference time to it still takes uncertain time, and that local clock still drifts between syncs. GPS receivers and antennas can also fail or be misconfigured.
>
> In the calculation above, the server was treated as **perfect**, and $\varepsilon$ still ran from 1 to 7 ms.
>
> **Repair:** good references and frequent syncing make $\varepsilon$ *smaller*, so the wait gets shorter. The protocol never needs a perfect clock. It needs an **honest bound**.

#### Misconception 2: "If the bound is broken, something will fail loudly"

> [!question] Predict  
> In the run with `e_a=12`, which operation returns an error?

> [!check]- Answer & Why  
> **Refute:** none. Both commits succeed and both replies are sent. Only the order of the two numbers is wrong, and you find out when a reader sees an impossible state or a newer write loses to an older one.
>
> **Repair:** $\varepsilon$ is an **assumption** of the safety argument, not something commit wait checks. A real system has to monitor clocks and remove a node whose clock it can no longer bound. Monitoring lowers the risk, but it cannot catch every failure instantly.

#### Boundary conditions

- **A violation needs enough *relative* error.** With equal $\varepsilon$ on both nodes, order flips when $e_A - e_B > 2\varepsilon + g$, where $g$ is the gap between T1's reply and T2's arrival (ignoring the one-tick margin). A broken bound removes the guarantee, but does not force a violation every time.
- **A pause is safe for this rule.** If A freezes during the wait, it replies later, which cannot make $s_1$ any less in the past.
- **Overlapping transactions get no real-time order.** If neither finished before the other started, either order is legal.
- **It is not isolation.** Conflicting transactions still need serializable execution, for example through locks held until the wait ends.
- **Reads need one more thing.** A read "as of $x$" must also know that no further commit stamped $x$ or earlier is still coming. Commit wait alone does not provide that.
- **Cross-shard commits** need one timestamp for the whole transaction, with the wait finished before any shard reveals its writes. A saga's steps are each visible separately, so commit wait cannot make the saga look like one transaction.

---

### Contrasting Cases

All cases use $\varepsilon = 5$, A's offset +5, B's offset −5, and T1 arriving at $t = 100$. Both clocks are within bounds.

| Design | $s_1$ | T1 first visible | T2 requested | $s_2$ | Result |
| --- | --- | --- | --- | --- | --- |
| **Correct commit wait** | 110 | 111 | 112 | 112 | Order kept |
| **Waits only until `clock() > s`** | 110 | 106 | 107 | 107 | Violation |
| **Delays the reply, but shows writes at once** | 110 | 100 | 102 | 102 | Violation |

- The second design compares the raw clock reading instead of **earliest**, so it waits about $\varepsilon$ instead of $2\varepsilon$.
- In the third, someone reads T1 early and then triggers T2. **Visibility**, not just the reply, has to wait.

**Non-example: logical counters.** A max-then-increment counter orders events linked by messages that carry the counter, with no waiting and no clock bound. But if the user sees T1 on one screen and then submits T2 from another device that carries no counter, nothing forces T2's number to be larger.

|  | Logical counter | Commit wait |
| --- | --- | --- |
| Orders causal chains inside the system | Yes | Yes |
| Orders events linked only outside the system | No | Yes |
| Depends on a clock error bound | No | Yes |
| Adds deliberate delay | No | About $2\varepsilon$ |

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, state the two rules of commit wait. Then explain why they give $s_1 < s_2$ when T2 starts after T1's reply.

> [!check]- Answer & Why  
> Rules: choose $s \ge$ latest, read after the request arrives. Reveal nothing and send no reply until earliest $> s$.
>
> When T1 replies, true time is already past $s_1$, because earliest never exceeds true time. T2 starts later, and its latest is never below true time. So $s_2$ is at least that later true time, which is past $s_1$.
>
> Both halves depend on the intervals containing true time.

> [!question] 2. Discrimination  
> Every node declares $\varepsilon = 4$. For each case, does the order flip?
>
> - (a) $e_A = +9$, $e_B = +7$, $g = 0$
> - (b) $e_A = +3$, $e_B = -9$, $g = 0$
> - (c) $e_A = +3$, $e_B = -9$, $g = 6$

> [!check]- Answer & Why  
> The test is whether $e_A - e_B > 2\varepsilon + g$.
>
> - (a) $2 > 8$ is false. **No flip**, although *both* clocks break the bound, because they are wrong in the same direction.
> - (b) $12 > 8$ is true. **Flip.**
> - (c) $12 > 14$ is false. **No flip**, because the client's delay happened to cover the error.
>
> A test run that shows correct order therefore does not show that the bound held.

> [!question] 3. Novel transfer  
> A node's $\varepsilon$ is 1 ms just after each sync. It drifts at most 200 µs per second and syncs every 10 s. Every transaction updates the same hot counter and holds its lock through the commit wait.
>
> - What range does $\varepsilon$ cover?
> - Roughly what is the most commits per second on that counter?
> - What happens to this limit if you add more shards?

> [!check]- Answer & Why  
> Drift adds $200 \times 10 = 2000\ \mu s = 2$ ms, so $\varepsilon$ runs from **1 to 3 ms**, averaging 2 ms.
>
> The average wait is about $2\varepsilon = 4$ ms. The transactions conflict, so their waits cannot overlap: at most about $1000 / 4 = $ **250 commits per second**. Other work only lowers this.
>
> **More shards do not help**, because one key still lives on one shard. You could split the hot counter into several sub-counters, at the cost of reading all of them to get the total, or shrink $\varepsilon$. Transactions on unrelated keys can wait at the same time.

> [!question] 4. Spiral link: Serving Fresh Reads (ch07.it06)  
> A lease-based read and commit wait both rely on clocks. Suppose a node's time of day is one hour wrong, but it measures durations accurately. Which mechanism is endangered?

> [!check]- Answer & Why  
> **Commit wait**, unless its declared $\varepsilon$ covers the full hour (which would mean a wait of about two hours). It assumes a bounded **offset** from true time, because timestamps from different machines are compared.
>
> A **lease-based read** that times its lease on a monotonic clock assumes a bounded **drift rate**, because it only measures how much time has passed. The one-hour error does not affect it.
>
> A long process pause between checking a lease and serving the read is a separate hazard for leases.

> [!question] 5. Spiral link: How Last-Write-Wins Loses Data (ch02.it02)  
> "With commit wait, last-write-wins can no longer lose data." Correct this statement.

> [!check]- Answer & Why  
> Commit wait ensures that a write starting **after** an earlier one became visible gets the larger timestamp, as long as the bounds hold. So the older write can no longer beat the newer one.
>
> **Overlapping** writes can still overwrite each other. If two clients both read 10 and both write 11, one update is lost even with perfectly ordered timestamps. That needs serializable execution or compare-and-set.

---

### Retention Anchors

**Primitives**

- **Clock uncertainty interval:** [earliest, latest], assumed to contain true time.
- **Commit wait:** pick $s =$ latest, then hide the result until earliest $> s$. It costs about $2\varepsilon$.

**Causal edges**

- Uncertain network delay plus drift → $\varepsilon > 0$.
- Larger $\varepsilon$ → longer wait → longer lock holding → fewer conflicting commits per second.
- Commit wait plus honest bounds → timestamp order agrees with real-time order.
- Relative error beyond $2\varepsilon + g$ → order flips silently.

**Refuted misconceptions**

- ✗ "Atomic clocks or GPS give zero error." They can shrink $\varepsilon$, not eliminate it.
- ✗ "A broken bound raises an error." Commits can succeed with the wrong order.

**One sentence:** you do not need to know the exact time; you need an honest limit on how wrong you are, and the patience to wait it out.
