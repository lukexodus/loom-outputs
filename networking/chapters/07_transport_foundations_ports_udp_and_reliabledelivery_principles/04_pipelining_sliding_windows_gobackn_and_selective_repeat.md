## Pipelining: sliding windows, Go-Back-N, and selective repeat

### Advance Organizer

**Goal.** By the end you can do three things:

1. Compute how many packets a sender must keep "in the air" to fill a path.
2. Simulate two recovery schemes, **Go-Back-N** and **selective repeat**, on a trace where one packet is lost.
3. State how much memory each scheme needs at the sender and at the receiver.

**Prerequisites (one-line refreshers).**

- *Reliability from first principles (ch07.it03):* with stop-and-wait, the sender transmits one numbered packet, starts a timer, and waits for an acknowledgment (ack). If the timer expires first, it resends. Sequence numbers let the receiver spot duplicates.
- *Four delays (ch01.it03):* the bandwidth-delay product (BDP) is $\text{rate} \times \text{RTT}$, the number of bits that fit "in flight" on a path. The round-trip time (RTT) is how long a packet takes to arrive plus how long its ack takes to return.

**When this applies.** Any reliable scheme on a path where RTT is much longer than the time to push one packet onto the wire. Short windows waste the path, and the way you recover from loss decides how much extra traffic you create.

**Simulation conventions (defaults used throughout).**

- Packets are numbered $0, 1, 2, \dots$.
- The sender transmits back-to-back whenever its window allows.
- An ack takes one RTT to return, and we ignore the ack's own transmission time.
- Only a packet's *first* transmission can be lost.
- The window size $W$ is a fixed number chosen by the designer. How real protocols *choose* it is not part of this unit.

**Units check (spiral from ch00.it07).** Convert everything to bits and seconds before dividing. Mixing bytes with bit/s or milliseconds with seconds is the most common arithmetic slip here.

---

> [!question] Entry Prediction  
> A link runs at 100 Mbit/s. Packets are 1000 bytes. The RTT is 40 ms. The sender uses plain stop-and-wait: send one packet, wait for its ack, send the next. Roughly what fraction of the link's capacity does the sender use? Is it about 50%, about 5%, or about 0.2%?

> [!check]- Answer & Why  
> About **0.2%**. One packet is $8000$ bits, so it takes $8000 / 100{,}000{,}000 = 80\ \mu\text{s}$ to transmit. Then the sender sits idle for roughly the 40 ms RTT. The link is busy for 80 µs out of about 40,080 µs. Intuition says "fast link, fast transfer", but the limit here is *waiting*, not rate. The fix is to stop waiting after every packet.

---

### Conceptual Why + Worked Example

**The idea: pipelining.** Instead of one outstanding packet, let the sender have up to $W$ **unacknowledged** packets outstanding at once. $W$ is the **window**. The set of packets the sender is currently allowed to have outstanding is a range of sequence numbers. When the oldest one is acked, the range slides forward and new packets become sendable. That is why it is called a *sliding window*.

**Why it works.** The first ack cannot return until one RTT after the packet goes out. If the sender has more packets to send during that wait, the wire stays busy instead of idle. The window must be large enough to cover the whole wait.

#### Worked Example A: How big must the window be?

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Transmit time of one packet | $T_{tx} = L/R = 8000 / 10^8 = 80\ \mu\text{s}$ | Delay = size / rate (units: bits ÷ bit/s). |
| 2. Wait before the first ack returns | $T_{tx} + \text{RTT} = 0.00008 + 0.040 = 0.04008\ \text{s}$ | The ack arrives after the packet is fully sent, plus the round trip. |
| 3. Packets the sender can emit in that time | $0.04008 / 0.00008 = 501$ | One packet every 80 µs fills the wait exactly. |
| 4. Cross-check with BDP | $R \times \text{RTT} = 4{,}000{,}000$ bits $= 500$ packets | BDP counts the bits in flight; the "+1" is the packet being transmitted at that moment. |

**Rule of thumb:** $W \approx \dfrac{\text{BDP}}{L}$ packets, plus one.

**Sender memory:** the sender must keep a copy of every unacknowledged packet, in case it has to resend. A **buffer** is memory used to hold data temporarily. Here the sender needs about $501 \times 1000 \approx 0.5$ MB of buffer.

#### Worked Example B: One loss, two recovery schemes

Setup: $W = 4$, packets $0$–$7$, and packet **2** is lost on its first try.

**Scheme 1: Go-Back-N (GBN).** Two rules:

- The receiver accepts packets **only in order**. It discards anything out of order and re-sends the ack for the last in-order packet.
- Acks are **cumulative**. "Ack $k$" means "every packet up to and including $k$ has arrived in order." One ack can therefore cover many packets, and a lost ack is repaired by any later ack.

The sender keeps one timer, for the oldest unacked packet. On expiry it **goes back** and resends *everything* from that packet on.

| Event | Receiver | Sender window afterward |
| --- | --- | --- |
| Sender sends 0, 1, 2, 3 |  | 0–3 (full) |
| 0, 1 arrive; 2 is lost | deliver 0, 1; ack 0, ack 1 |  |
| 3 arrives | out of order → **discard**, repeat ack 1 |  |
| ack 0 reaches sender |  | 1–4; sends 4 |
| ack 1 reaches sender |  | 2–5; sends 5 |
| 4, 5 arrive | discard both, repeat ack 1 each time |  |
| Repeated ack 1s arrive |  | still 2–5 (no progress) |
| Timer for 2 expires |  | resends **2, 3, 4, 5** |
| 2–5 arrive in order | deliver all; acks 2–5 | slides to 6–9; sends 6, 7 |

*Why 3, 4, 5 are resent:* the receiver threw them away, so the sender has no ack for them. Cumulative acks carry no information about packets beyond the gap.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: data 0
    S->>R: data 1
    S-xR: data 2 (lost)
    S->>R: data 3
    R-->>S: ack 0
    R-->>S: ack 1
    R-->>S: ack 1 (3 discarded)
    Note over S: window slides, sender sends 4 and 5
    S->>R: data 4
    S->>R: data 5
    R-->>S: ack 1 (4 discarded)
    R-->>S: ack 1 (5 discarded)
    Note over S: timer for 2 expires
    S->>R: data 2 (resend)
    S->>R: data 3 (resend)
    S->>R: data 4 (resend)
    S->>R: data 5 (resend)
```

*Structure shown: the single gap at 2 causes everything after it to be thrown away, then resent.*

**Scheme 2: Selective repeat (SR).** Three rules:

- The receiver **buffers** out-of-order packets instead of discarding them.
- Acks are **individual**: "ack $k$" means "packet $k$ itself arrived."
- The sender tracks each packet separately and resends only packets whose timer expires.

The receiver hands packets to the application strictly in order, so buffered packets wait until the gap fills.

| Event | Receiver | Sender window afterward |
| --- | --- | --- |
| Sender sends 0–3; 2 is lost | deliver 0, 1; buffer 3; ack 0, 1, 3 |  |
| ack 0, ack 1 arrive |  | 2–5; sends 4, 5 |
| ack 3 arrives |  | still 2–5 (2 is unacked, so the window cannot slide past it) |
| 4, 5 arrive | buffer both; ack 4, 5 |  |
| Timer for 2 expires |  | resends **only 2** |
| 2 arrives | now holds 2–5 contiguous → deliver 2, 3, 4, 5; ack 2 | slides to 6–9; sends 6, 7 |

**Cost comparison for this trace.**

|  | Go-Back-N | Selective repeat |
| --- | --- | --- |
| Total transmissions for 8 packets | 12 | 9 |
| Retransmissions | 4 (2, 3, 4, 5) | 1 (just 2) |
| Receiver buffer needed | none for out-of-order data (one slot suffices) | up to $W$ slots (here at most 3 were waiting behind the hole) |
| Sender buffer needed | up to $W$ packets | up to $W$ packets |
| Ack style | cumulative | individual |

The trade is **bandwidth for memory**: SR spends receiver memory to avoid resending data that already arrived. Note that both schemes still stalled until the timer fired.

---

### Faded Example

Setup: $W = 3$, packets $0$–$5$, and packet **1** is lost on its first try. Fill in the blanks.

**Go-Back-N (partly done):**

1. Sender sends 0, 1, 2. Packet 1 is lost.
2. Receiver delivers 0 and acks 0. Packet 2 is out of order, so it is ___ and the receiver repeats ack ___.
3. Ack 0 arrives, so the window becomes 1–3 and the sender sends 3. Packet 3 is also out of order, so it is ___.
4. Window 1–3 is stuck. The timer expires and the sender resends packets ___.
5. Those arrive in order. Acks return, and the sender then sends 4 and 5.
6. Total transmissions: ___.

**Selective repeat (your turn):** repeat the trace. State what the receiver holds after packet 3 arrives, what the sender resends, and the total transmissions.

> [!question] Faded Example: fill in steps 2–6 and the SR trace  
> Write your answers before opening the key.

> [!check]- Answer & Why  
> **GBN.** Step 2: packet 2 is *discarded*, and the receiver repeats *ack 0*. Step 3: packet 3 is *discarded*. Step 4: the sender resends **1, 2, 3**. Step 6: $4$ (first pass: 0, 1, 2, 3) $+ 3$ (resends) $+ 2$ (sends of 4, 5) $= \mathbf{9}$ transmissions.
>
> *Why:* the receiver kept nothing beyond the gap, so after the gap fills, everything behind it must be sent again.
>
> **SR.** After 3 arrives, the receiver has delivered 0 and **buffers 2 and 3** (acking each). The sender's window is stuck at 1–3 because 1 is unacked. On timeout it resends **only 1**. The receiver then holds 1, 2, 3 contiguous, delivers all three, and the window slides so the sender can send 4 and 5. Total: $4 + 1 + 2 = \mathbf{7}$ transmissions. Peak receiver buffering: 2 packets.
>
> *Why:* individual acks told the sender that 2 and 3 were safe, so there was nothing to resend except the hole.

---

### Boundary Conditions & Failure Modes

**1. A bigger window is not always faster.** Throughput is limited by whichever is smaller: the link rate, or what the window can deliver per RTT.

$$
\text{throughput} \approx \min\!\left(R,\ \frac{W \cdot L}{\text{RTT} + T_{tx}}\right)
$$

With $W = 100$ on the 100 Mbit/s path: $100 \times 8000 / 0.04008 \approx 20$ Mbit/s, about 20% of capacity. A window too *small* wastes the path. A window *larger* than the BDP gains nothing, because the link is already full. The surplus packets just sit in router queues, adding queuing delay and risking drops.

**2. Go-Back-N does not resend only the lost packet.** It resends the lost packet *and everything after it that was already sent*. With a window of 2000 packets, one loss can trigger up to 2000 retransmissions. That is why larger windows make GBN's loss cost worse.

**3. Reordering looks like loss to GBN.** If packet 3 simply arrives before packet 2, GBN discards 3 and forces a later resend. SR just buffers it.

**4. Sequence numbers wrap, so the number space must be big enough.** Numbers are fields of fixed width, so they repeat (modular arithmetic). Minimum number-space sizes:

| Scheme | Distinct numbers needed |
| --- | --- |
| GBN | at least $W + 1$ |
| SR | at least $2W$ |

*Why SR needs more:* take $W = 3$ and only numbers 0–3. Suppose packets 0, 1, 2 all arrive but every ack is lost. The receiver's window is now {3, 0, 1}. The sender times out and resends the *old* packet 0. The receiver sees "0", which is inside its new window, and accepts a duplicate as new data. With six numbers, the new window {3, 4, 5} cannot be confused with the old {0, 1, 2}.

**5. A bad timer hurts both schemes.** Too short causes needless resends. Too long leaves the pipe idle after a loss. Here the timeout is simply a number longer than the round trip. How real systems choose it comes later.

---

### Exit Check (Unassisted Problem & Transfer)

**Problem.** A path has rate 1 Gbit/s ($10^9$ bit/s), RTT 20 ms, and 1250-byte packets.

(a) What window fills the path?  
(b) What fraction of capacity does $W = 500$ achieve?  
(c) With $W = 4$ and packets 0–5, packet **3** is lost on its first try. Count total transmissions under GBN and under SR, and the peak number of out-of-order packets the receiver must hold.

> [!question] Exit Check: unassisted problem  
> Work (a)–(c) on paper before opening the key.

> [!check]- Answer & Why  
> **(a)** $L = 10{,}000$ bits, so $T_{tx} = 10^4/10^9 = 10\ \mu\text{s}$. BDP $= 10^9 \times 0.020 = 20{,}000{,}000$ bits $= 2000$ packets. Adding the packet being sent gives $W \approx \mathbf{2001}$.
>
> **(b)** $\dfrac{500 \times 10{,}000}{0.02001} \approx 250$ Mbit/s, about **25%** of capacity ($500/2001$). The window covers only a quarter of what the path can hold.
>
> **(c)** Sender sends 0–3; packet 3 is lost; 0, 1, 2 are acked, and acks slide the window so 4 and 5 are sent. 4 and 5 arrive out of order.
>
> - **GBN:** 4 and 5 are discarded. After the timeout the sender resends **3, 4, 5**. Total $6 + 3 = \mathbf{9}$. Peak out-of-order buffering: **0**.
> - **SR:** 4 and 5 are buffered and acked. The sender resends **only 3**. Total $6 + 1 = \mathbf{7}$. Peak buffering: **2** packets.
>
> *Why:* the only difference between the schemes is what the receiver does with packets behind a gap.

**Transfer.** A office LAN has the same 1 Gbit/s rate and 1250-byte packets, but RTT is 0.2 ms.

1. What window fills it?
2. On the 20 ms path with $W = 2001$, roughly how many retransmissions can one loss cause under GBN, and under SR?
3. How much receiver buffer must SR provision on that path?

> [!question] Exit Check: transfer  
> Answer all three before opening the key.

> [!check]- Answer & Why
>
> 1. $\text{RTT}/T_{tx} = 0.0002/0.00001 = 20$, so $W \approx \mathbf{21}$. The same link needs a window about 100 times smaller, because RTT is 100 times shorter. Window size depends on rate *and* delay, not on rate alone.
> 2. GBN: up to about **2001** retransmissions, nearly the whole pipe. SR: **1**.
> 3. $2001 \times 1250 \approx 2.5$ MB. This is the price SR pays to avoid GBN's resend cost. On the LAN, $21$ slots would suffice and the difference between the schemes barely matters.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| "Why is this fast link slow?" and RTT is large | Compute $W_{\text{needed}} \approx \text{BDP}/L + 1$ and compare with the actual window. |
| A loss in a GBN trace | Resend the lost packet *and all packets sent after it*. |
| A loss in an SR trace | Resend only the packets whose timers expire; the receiver buffers the rest. |
| "How much memory?" | Sender: $W$ packets (both). Receiver: ~0 (GBN) or $W$ slots (SR). |

**Invariants**

- The window never exceeds $W$ unacknowledged packets.
- The window's left edge only moves when the *oldest* outstanding packet is acknowledged.
- The receiver always delivers to the application in order.
- The sender keeps a copy of every packet until it is acked.

**Common error traps**

- Using bytes where bits are needed (or ms where seconds are needed) in $L/R$.
- Believing "bigger window = faster" past the BDP.
- Believing GBN resends one packet.
- Forgetting that SR's window cannot slide past an unacked hole.
- Using too few sequence numbers, so old and new packets become indistinguishable.

**Looking ahead.** Chapter 8 turns these ideas into the transport protocol most applications actually use. The sliding window, cumulative acks, and timers you practiced here return there, with further design choices that this unit deliberately left out.
