## Loss recovery: RTT estimation, RTO, fast retransmit, and SACK

### Advance Organizer

**Goal.** By the end you can do three things:

1. Update TCP's retransmission timer from a stream of round-trip measurements.
2. Look at a packet trace and say whether a retransmission was triggered by a **timeout** or by **duplicate ACKs**.
3. Predict how long the sender waits when the same segment keeps getting lost.

**Prerequisites, one line each.**

- *Sequence and ACK arithmetic (ch08.it03):* sequence numbers count bytes, and an ACK number is the next byte the receiver expects, so ACKs are cumulative ("everything before this arrived").
- *Reliability from first principles (ch07.it03):* a sender starts a timer when it sends, retransmits if no ACK arrives in time, and sequence numbers let the receiver discard duplicates.

**Terms we will use.**

- **RTT** (round-trip time): the time from sending a segment to receiving the ACK for it.
- **RTO** (retransmission timeout): how long the sender waits for an ACK before resending.
- **Duplicate ACK:** an ACK repeating the same ACK number as the one before it.
- **SACK** (selective acknowledgment): a TCP option in which the receiver lists the ranges of bytes it holds beyond the cumulative ACK point.

**When this applies.** Any time TCP has sent data and is waiting for an ACK. This unit covers how the sender *notices* loss and *what it resends*. How fast it sends afterward is a separate question, taken up in the next unit.

> [!question] Entry Prediction  
> A sender uses a **fixed** 200 ms retransmission timer. The path normally has a 40 ms RTT. One afternoon the RTT rises to 250 ms because queues are longer, but **no packet is actually lost**. Predict what the sender does, and what the receiver sees. Then consider the opposite choice: a fixed 5 s timer on the normal 40 ms path, with one real loss.

> [!check]- Answer & Why  
> With the 200 ms timer, every segment's ACK arrives at 250 ms, after the timer fires at 200 ms. The sender resends **every segment** even though nothing was lost. The receiver gets each segment twice and discards the copy using its sequence number. This refutes the belief that every retransmission means a loss: the packet was merely late.
>
> With the 5 s timer, one real loss leaves the connection idle for 5 s when about 40 ms would have been enough.
>
> A constant is too short on slow paths and too long on fast ones, so **the timeout cannot be a constant**. It must be computed from measured RTTs, and that is the procedure below.

---

### Conceptual Why + Worked Example

#### Step A: Turn RTT samples into a timeout

Each time an ACK arrives for a segment, the sender has one **RTT sample** $R$, the elapsed time since that segment was sent. Recall the delay arithmetic from earlier units: a sample is the sum of propagation, transmission, and queuing delay in *both* directions. For a 3,000 km fibre path with signals travelling about 200,000 km/s, propagation alone is $3000 / 200000 = 0.015$ s one way, so at least 30 ms round trip. Queuing delay varies from packet to packet, so samples wobble.

The sender keeps two numbers:

- **SRTT** (smoothed RTT): a running average that moves slowly, so one odd sample does not dominate.
- **RTTVAR** (RTT variance): a running average of how far samples stray from SRTT, so the timer leaves a safety margin proportional to the wobble.

The standard rules (RFC 6298) are:

$$
\text{RTTVAR} \leftarrow \tfrac{3}{4}\,\text{RTTVAR} + \tfrac{1}{4}\,\lvert \text{SRTT} - R \rvert
$$

$$
\text{SRTT} \leftarrow \tfrac{7}{8}\,\text{SRTT} + \tfrac{1}{8}\,R
$$

$$
\text{RTO} = \text{SRTT} + 4 \cdot \text{RTTVAR}
$$

Two details matter:

- Update RTTVAR **first**, using the *old* SRTT.
- The very first sample is special: SRTT $= R$, RTTVAR $= R/2$.

Before any sample exists, the initial RTO is 1 s. Real stacks also enforce a floor on RTO (RFC 6298 suggests 1 s; Linux uses 200 ms). **We ignore the floor below so the arithmetic stays visible.**

**Karn's rule.** Never take a sample from a segment that was retransmitted. If an ACK arrives after a retransmission, you cannot tell whether it answers the original or the copy, so the measured time could be wrong by a whole RTO.

#### Worked example: three samples

Samples arrive in order: 100 ms, 140 ms, 100 ms.

| Step | Computation | Result | Why |
| --- | --- | --- | --- |
| 1. First sample $R=100$ | SRTT $=100$, RTTVAR $=100/2$ | SRTT 100, RTTVAR 50 | No history, so seed directly. |
|  | RTO $=100 + 4\cdot 50$ | **300 ms** | Large margin because we have no evidence about wobble yet. |
| 2. Sample $R=140$ | RTTVAR $=0.75\cdot 50 + 0.25\cdot\lvert 100-140\rvert = 37.5 + 10$ | 47.5 | Old SRTT (100) used; deviation is 40. |
|  | SRTT $=0.875\cdot 100 + 0.125\cdot 140 = 87.5+17.5$ | 105 | Average nudged up by one eighth of the surprise. |
|  | RTO $=105 + 4\cdot 47.5$ | **295 ms** | Slightly lower: the first guess at variance was too pessimistic. |
| 3. Sample $R=100$ | RTTVAR $=0.75\cdot 47.5 + 0.25\cdot\lvert 105-100\rvert = 35.625 + 1.25$ | 36.875 | Small deviation, so variance shrinks. |
|  | SRTT $=0.875\cdot 105 + 0.125\cdot 100 = 91.875+12.5$ | 104.375 |  |
|  | RTO $=104.375 + 4\cdot 36.875$ | **≈ 252 ms** | Calm samples tighten the timer. |

The timer now tracks the path instead of being a constant.

#### Step B: Exponential backoff when the timer fires

If the timer fires, the sender resends and **doubles** the RTO. If the ACK still does not come, it fires again and doubles again. A timeout is evidence that the current estimate is wrong, and repeated silence may mean the path is badly disturbed. Hammering it every 300 ms would add load to an already troubled path. The RTO stays doubled until a fresh valid sample (one that obeys Karn's rule) arrives, and a cap (commonly 60 to 120 s) limits the growth.

With RTO $=300$ ms and a segment sent at $t=0$ that is never acknowledged:

| Time | Event | RTO afterward |
| --- | --- | --- |
| 0 ms | Original sent | 300 |
| 300 ms | Timeout, resend #1 | 600 |
| 900 ms | Timeout, resend #2 | 1200 |
| 2100 ms | Timeout, resend #3 | 2400 |

The gaps between transmissions are 300, 600, 1200, ...: $\text{RTO}\cdot 2^{k}$ for the $k$-th retry.

#### Step C: Fast retransmit, noticing loss without waiting for the timer

A timeout is slow. If later segments keep arriving, the receiver already knows something is missing and says so on every arrival. It resends the same cumulative ACK, and each repeat is a duplicate ACK.

Take 1000-byte segments A (bytes 0–999), B (1000–1999), C, D, E, with **B lost**:

| Receiver gets | Receiver replies | Sender's view |
| --- | --- | --- |
| A | ACK 1000 | New data acknowledged. |
| C | ACK 1000 | Duplicate #1 |
| D | ACK 1000 | Duplicate #2 |
| E | ACK 1000 | Duplicate #3 → **resend B now** |
| B (retransmit) | ACK 5000 | Receiver had C, D, E buffered, so the cumulative ACK jumps. |

The rule is **fast retransmit on three duplicate ACKs**. Why three and not one? Networks sometimes reorder packets. A segment arriving one or two places late creates one or two duplicate ACKs even though nothing was lost. Three is a compromise between waiting too long and reacting to harmless reordering. No timer fired, so the RTO is **not** doubled.

#### Step D: SACK, telling the sender *which* bytes arrived

Duplicate ACKs say "something is missing at byte 1000" but not *what else* arrived. With SACK, each ACK carries up to a few **blocks**, each a pair (left edge, right edge exclusive) of byte ranges the receiver holds. Both sides must agree to use SACK during the handshake options.

Seven segments A–G (1000 bytes each), with **B and D lost**:

| Receiver gets | ACK number | SACK blocks (newest first) |
| --- | --- | --- |
| C | 1000 | 2000–3000 |
| E | 1000 | 4000–5000, 2000–3000 |
| F | 1000 | 4000–6000, 2000–3000 |

At the third duplicate the sender can see **two holes**: 1000–1999 and 3000–3999. It resends both at once. Without SACK it would resend only B, and only the cumulative ACK jumping to 3000 would reveal that D is also missing, costing another full round trip.

```mermaid
flowchart TD
    S["Segment sent, timer set to RTO"] --> Q{"What happens first?"}
    Q -->|"ACK arrives in time"| K{"Was the segment ever retransmitted?"}
    K -->|"No"| U["Take RTT sample R, update RTTVAR, SRTT, RTO"]
    K -->|"Yes"| X["Karn's rule: discard, no sample"]
    Q -->|"3rd duplicate ACK arrives"| F["Fast retransmit: resend missing bytes, RTO unchanged"]
    Q -->|"Timer expires"| T["Timeout: resend, double RTO"]
```

#### Spurious retransmissions

A **spurious retransmission** is a resend of data that was never lost, only delayed. It happens when a timeout fires just before a late ACK arrives, or when reordering produces three duplicate ACKs. The receiver sees the same bytes twice and discards the copy by sequence number. A receiver that supports **D-SACK** (RFC 2883) can report the duplicated range in the first SACK block, which lets the sender discover that its resend was unnecessary.

---

### Faded Example

**Part 1: update and backoff.** A connection has SRTT $=80$ ms and RTTVAR $=20$ ms, so RTO $=160$ ms. A new sample $R = 120$ ms arrives (from a segment that was *not* retransmitted).

> [!question] Fill in the steps
>
> 1. New RTTVAR $= 0.75\cdot 20 + 0.25\cdot\lvert 80 - 120\rvert = $ ___
> 2. New SRTT $= 0.875\cdot 80 + 0.125\cdot 120 = $ ___
> 3. New RTO $= $ ___
> 4. Then a segment is sent and never acknowledged. List the RTO that applies before each of the first three timeouts. (The first uses the RTO from step 3.)

> [!check]- Answer & Why
>
> 1. $15 + 10 = 25$ ms. The old SRTT (80) is used, since variance is updated first.
> 2. $70 + 15 = 85$ ms. The average moves one eighth of the way toward the new sample.
> 3. $85 + 4\cdot 25 = 185$ ms. The slow sample widened the margin.
> 4. The waits are 185 ms, then 370 ms, then 740 ms, with the next at 1480 ms. Each timeout doubles the RTO, so waits grow as $185\cdot 2^{k}$.
>
> The estimate rose after one slow sample. That is the point of tracking variance: a timer tuned to the old, calmer RTT would have been too tight.

**Part 2: classify the trace.** Segments A–E (1000 bytes each, A at byte 0) are sent. The receiver's ACKs arrive as: 1000, 2000, 2000, 2000, 2000. The sender then retransmits bytes 2000–2999 about 1 ms after the last ACK.

> [!question] Fill in the steps
>
> 1. Which segment was lost or delayed?
> 2. How many *duplicate* ACKs were there?
> 3. Timeout-driven or dup-ACK-driven? Does the RTO double?

> [!check]- Answer & Why
>
> 1. The ACK stuck at 2000 means bytes 2000 onward are missing: segment C.
> 2. The ACKs 1000 and 2000 each advanced the ACK point, so they are new. The three further "2000" ACKs repeat the previous one, so there are **three** duplicates.
> 3. **Dup-ACK-driven (fast retransmit).** The resend comes right after the third duplicate, with no RTO-length gap, so no timer fired and the RTO is not doubled. A timeout-driven resend would instead appear after a silent gap of one RTO, with later gaps doubling.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | Why |
| --- | --- | --- |
| **Tail loss:** the last segments of a burst are lost, with nothing sent after them | Fast retransmit cannot trigger | Duplicate ACKs need later segments to arrive. Only the timer can recover. |
| **Small bursts:** fewer than 4 segments in flight | Same as above | With one lost, at most 2 later segments can produce only 2 duplicates. |
| **Reordering beyond 2 positions** | Spurious fast retransmit | Three duplicates are generated though nothing was lost. |
| **Sudden RTT jump** (route change, long queue) | Spurious timeout | The estimate still reflects the old path; the first late ACK arrives after the timer. |
| **Ambiguous ACK after a resend** | A sample would be wrong | Karn's rule discards it; with a sudden RTT jump the sender may keep timing out until a clean sample arrives. |
| **The RTO floor** | Real RTOs are larger than the formula | Stacks enforce a minimum (e.g., 200 ms on Linux), so tiny RTTs still give a floor-sized timer. |
| **SACK not negotiated** | Only cumulative ACK and duplicates are available | The sender cannot see multiple holes at once. |

Note that SACK improves *what* gets resent; the *trigger* is still three duplicates or a timeout in the classic rules.

---

### Exit Check (Unassisted Problem & Transfer)

**Problem.** A connection has SRTT $=200$ ms and RTTVAR $=40$ ms. A clean sample $R = 280$ ms arrives. (a) Compute the new SRTT, RTTVAR, and RTO. (b) The next segment is sent and gets two timeouts in a row. What are the RTOs before the first, second, and third transmission waits?

> [!question] Unassisted problem  
> Work out (a) and (b) with the three update rules and the doubling rule.

> [!check]- Answer & Why  
> (a) RTTVAR $= 0.75\cdot 40 + 0.25\cdot\lvert 200-280\rvert = 30 + 20 = 50$ ms (old SRTT used). SRTT $= 0.875\cdot 200 + 0.125\cdot 280 = 175 + 35 = 210$ ms. RTO $= 210 + 4\cdot 50 = 410$ ms.
>
> (b) The first wait is 410 ms. After the first timeout it is 820 ms, and after the second it is 1640 ms. Each timeout doubles the RTO.

**Transfer.** A satellite path has a steady RTT near 600 ms. The first sample is 600 ms. A sender then transmits 4 segments, and the second is lost. Only the two later segments arrive. (a) What is the initial RTO from the first sample? (b) Will fast retransmit fire? What recovers the loss, and what does a SACK option change?

> [!question] Novel case  
> Use the first-sample rule and count duplicate ACKs.

> [!check]- Answer & Why  
> (a) SRTT $=600$, RTTVAR $=300$, RTO $= 600 + 4\cdot 300 = 1800$ ms. A long, uncertain path starts with a very large margin that shrinks as samples confirm stability.
>
> (b) Two later segments yield only **two** duplicate ACKs, below the threshold of three, so fast retransmit does not fire. The sender must wait for the RTO (about 1.8 s). SACK would tell the sender exactly which bytes are missing and which arrived, so the resend is precise and no good data is resent, but it does not lower the trigger threshold in these classic rules.

---

### Retention Anchors

**Decision triggers**

- ACK arrives for a never-retransmitted segment → take a sample, update RTTVAR, then SRTT, then RTO.
- Timer fires → resend and double RTO.
- Third duplicate ACK → resend the missing bytes at once, no doubling.
- ACK for a retransmitted segment → no sample (Karn).

**Invariants**

- $\text{RTO} = \text{SRTT} + 4\cdot\text{RTTVAR}$; RTTVAR uses the *old* SRTT.
- First sample seeds SRTT $=R$, RTTVAR $=R/2$.
- Backoff waits follow $\text{RTO}\cdot 2^{k}$.
- ACK numbers are cumulative; SACK reports ranges beyond the ACK point.

**Error traps**

- Believing the RTO is a fixed constant (it follows measured RTTs and backs off after timeouts).
- Believing every retransmission means loss (late delivery and reordering cause spurious resends).
- Counting new ACKs as duplicates (only repeats of the same ACK number count).
- Sampling RTT from a retransmitted segment.
- Doubling the RTO after a fast retransmit (only a timeout doubles it).
