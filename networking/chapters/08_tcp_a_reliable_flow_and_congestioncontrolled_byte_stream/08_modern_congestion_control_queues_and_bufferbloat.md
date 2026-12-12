## Modern congestion control, queues, and bufferbloat

### Advance Organizer

**Where this fits.** In the previous unit, you saw that a TCP sender finds the right sending speed by probing. Slow start doubles the congestion window (cwnd, the amount of data allowed in flight) until a threshold. Then AIMD (additive increase, multiplicative decrease) adds a little each round trip and cuts the window sharply when it detects loss. That unit left open one question: where does the loss happen, and what does the traffic go through before it is lost? This unit looks at the **egress queue**, the waiting line in front of a router's outgoing link that you met in "What a router does to one packet."

**The problem it solves.** A saturated home uplink can make an interactive ping jump from about 20 ms to hundreds of milliseconds. Throughput looks perfect while the connection feels broken.

**Prerequisites, and why we need them first.** We need three ideas from earlier chapters, because every number below is built from them:

| Prerequisite | One-line refresher |
| --- | --- |
| Delay = size / rate | Time to push $S$ bits through a link of rate $R$ is $S/R$. |
| Bandwidth-delay product (BDP) | Rate × round-trip time = the bits "in flight" needed to keep the link busy. |
| cwnd and AIMD | A sender may have at most cwnd unacknowledged bytes in flight, and raises it until it sees loss. |

**New terms, defined as we go.**

- **Bottleneck**: the slowest link on a path.
- **Standing queue**: a queue that never fully empties, so every packet waits.
- **Buffer**: the memory that holds queued packets. Its size caps the queue.

**Concepts introduced here (budget of four):**

1. Loss-based (CUBIC) versus model-based (BBR) control.
2. ECN (marking instead of dropping).
3. Bufferbloat.
4. Queue management and pacing, the levers that change the outcome.

The numbers below are teaching numbers chosen to make the arithmetic clean. They are not measurements.

---

> [!question] Entry Prediction  
> A home connection has a 10 Mbit/s uplink and a 20 ms ping to a nearby server when idle. The router has a 1 MB (1,000,000-byte) buffer in front of the uplink. You start one long upload and, while it runs, ping the same server.
>
> Predict the ping time, and say what you think is happening to the ping packets.
>
> > [!check]- Answer & Why  
> > In this setup the ping will typically land in the hundreds of milliseconds (we compute roughly 575–820 ms below), not 20 ms.
> >
> > The ping packets are not slowed by the wire. They join the same first-in-first-out queue as the upload's packets and wait for everything ahead of them to be transmitted. That waiting is *queuing delay*, one of the four delays from ch01. With a big buffer and a sender that keeps filling it, queuing delay becomes the dominant term.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the sink

Picture a bathroom sink. The **tap** is the sender. The **drain** is the bottleneck link, which has a fixed rate. The **basin** is the buffer.

The sender's rule is "keep turning the tap up until water overflows, then turn it down a bit." Overflow is the only signal it understands, which is how loss-based TCP works. What does the basin look like most of the time? Nearly full. A drop of water that falls in (your ping) has to wait for all the water ahead of it to drain.

A bigger basin does not drain faster. It only takes longer to overflow, so the water level sits near the top, and the wait for a new drop grows with it.

#### Representational: buffer size becomes worst-case wait

At a 10 Mbit/s bottleneck, a full queue of $B$ bytes adds this much delay:

$$
\text{queue delay} = \frac{B \times 8}{R}
$$

| Buffer size | Bits | Delay when full at 10 Mbit/s |
| --- | --- | --- |
| 25,000 B (= BDP at 20 ms RTT) | 200,000 | 20 ms |
| 100,000 B | 800,000 | 80 ms |
| 1,000,000 B | 8,000,000 | 800 ms |
| 4,000,000 B | 32,000,000 | 3,200 ms (seconds) |

Check the first row: BDP = $10^7 \text{ bit/s} \times 0.02 \text{ s} = 200{,}000$ bits $= 25{,}000$ bytes. A buffer of about one BDP adds about one extra base RTT at worst. A buffer of 40 BDPs adds 40 base RTTs.

```mermaid
flowchart LR
  S["Sender (cwnd grows)"] -->|packets| Q["Bottleneck queue (pings wait here too)"]
  Q -->|"drained at link rate"| R["Receiver"]
  Q -.->|"queue full: drop = missing data"| R
  Q -.->|"AQM: CE mark (ECN)"| R
  R -->|"ACKs (dup ACKs or ECE)"| S
```

The feedback loop is long. A signal born at the queue has to travel to the receiver, then back to the sender in ACKs, before cwnd reacts. Meanwhile the sender keeps sending.

#### Abstract: the invariant

$$
\text{RTT} = \text{base RTT} + \frac{\text{queued bytes} \times 8}{R}
$$

A loss-based sender gets its first signal only when the queue is full. So the queue tends to hover near **full**, and the added delay is roughly $\text{buffer} \times 8 / R$ no matter how fast the sender is. This condition (oversized buffers that stay filled, producing delay far beyond the base RTT) is **bufferbloat**.

#### Worked example: one CUBIC upload, 1 MB buffer

CUBIC is the loss-based algorithm that is the default in Linux. Like AIMD, it grows cwnd until loss and then cuts it, to about 70% of its former value. Unlike AIMD, it regrows along a cubic curve in time since the last loss: fast far from the old peak, slow near it, then probing beyond.

*Simplified model: one flow, steady state, ignoring slow start and fine timing.*

1. **BDP**: $10^7 \times 0.02 = 200{,}000$ bits $= 25{,}000$ bytes. *Why: this is all the data the link needs in flight to stay busy.*
2. **Peak cwnd before a drop**: the data in flight can fill the link's pipe plus the whole buffer, so it is about $25{,}000 + 1{,}000{,}000 = 1{,}025{,}000$ bytes. *Why: loss only happens when the buffer is full.*
3. **Queue at the peak**: about $1{,}000{,}000$ bytes, which is $8{,}000{,}000 / 10^7 = 0.8$ s. So RTT is about $20 + 800 = 820$ ms.
4. **cwnd after the cut**: $0.7 \times 1{,}025{,}000 \approx 717{,}500$ bytes. *Why: multiplicative decrease.*
5. **Queue right after the cut**: in flight minus BDP is about $692{,}500$ bytes, which is $5{,}540{,}000 / 10^7 \approx 0.554$ s. RTT is about $574$ ms.
6. **Conclusion**: cwnd is still far above the BDP, so the queue never drains. RTT swings between roughly 575 and 820 ms, and the link stays 100% utilized. The delay costs no throughput, which is why the problem hid for years.

---

### First-Principles Mechanism & Misconceptions

#### Why loss is a late, blunt signal

Loss-based control (Reno-style AIMD, and CUBIC) has two weaknesses, both visible in the worked example:

1. **It needs a full queue to learn anything.** Buffer capacity decides how long the queue gets before the signal arrives.
2. **It cannot tell congestion from other causes of loss.** On a flaky radio link with a few percent random loss, the sender keeps cutting cwnd even though no queue is full, and runs far below the link rate.

#### Model-based control: BBR

BBR (introduced by Google in 2016) does not wait for loss. It builds a small model of the path from measurements:

- **Bottleneck bandwidth**: the highest delivery rate recently seen.
- **Minimum RTT**: the lowest RTT recently seen, a proxy for the empty-queue delay.

It then aims to keep about one BDP in flight and sends at the estimated bottleneck rate. It periodically probes: briefly faster to see if bandwidth grew, and with less data in flight to see if the minimum RTT is lower.

**Pacing** is the key mechanical difference. Instead of sending a window's worth of packets back-to-back in a burst, the sender spaces them at the target rate. Bursts are themselves tiny queues, so spacing reduces them.

For our example, BBR targets about 25,000 bytes in flight (the BDP) at 10 Mbit/s, so the queue stays near zero and ping stays near 20 ms.

> [!question] Faded Example: BBR vs CUBIC on the same link  
> Steps 1–2 are given. Complete 3–4.
>
> 1. BBR measures bottleneck ≈ 10 Mbit/s and min RTT ≈ 20 ms.
> 2. Target in flight = BDP = 25,000 bytes.
> 3. Queue size ≈ ? (Hint: in flight minus BDP.)
> 4. Approximate ping during the upload?
>
> > [!check]- Answer & Why  
> > 3. In flight ≈ BDP, so the queue ≈ 0 bytes.  
> > 4. Ping ≈ 20 ms (base RTT + about 0 queuing).
> >
> > The sender chose its in-flight data from a *model of the path*, not from a loss event. The buffer size no longer decides the delay, because the sender never tries to fill the buffer.

**Caveat.** [Unverified] From my memory of published measurement studies, the first BBR version could take an unfair share of bandwidth from CUBIC flows or cause heavy retransmission when buffers are shallow, and later revisions aim to address this. I did not re-check current deployment details, so treat BBR's real-world behavior as version-dependent.

**Check which one your machine uses (Linux example):**

```bash
sysctl net.ipv4.tcp_congestion_control
# typical output: net.ipv4.tcp_congestion_control = cubic
```

#### ECN: marking instead of dropping

Dropping a packet is an awkward way to say "slow down." It wastes the packet's earlier journey and forces a retransmission. **ECN** (Explicit Congestion Notification) lets a router say it in-band.

It uses the low two bits of the IPv4 header's second byte, which you can extract with `byte AND 0b00000011`:

| Bits | Meaning |
| --- | --- |
| `00` | Sender is not ECN-capable |
| `10` | Sender is ECN-capable |
| `11` | **CE**: congestion experienced |

The steps are:

1. During the TCP handshake, both ends agree to use ECN, and the sender then sets `10` on its packets.
2. A router whose queue management decides the queue is too long rewrites `10` to `11` instead of dropping. Because a header byte changed, it must also recompute the IPv4 header checksum, one of the per-hop changes from ch05.
3. The packet still arrives. The receiver sets the **ECE** flag in its ACKs.
4. The sender reduces cwnd as if it had seen a loss and sets the **CWR** flag to say it acted.

The sender slows down without any lost data or retransmission. ECN only helps if **both endpoints** and the **bottleneck router** cooperate. If the router never marks, it falls back to drops.

> [!question] Faded Example: ECN or no ECN?  
> A bottleneck router starts signaling when packets have waited too long. Flow A is ECN-capable (`10`). Flow B is not (`00`). For each flow, what does the router do, and what does the receiver see?
>
> > [!check]- Answer & Why  
> > **Flow A**: the router rewrites `10` to `11`. The packet is delivered, and ECE appears in ACKs. The sender slows down.
> >
> > **Flow B**: the router has no marking option and must drop the packet. The receiver sees a gap in the data, and the sender learns about the congestion later through duplicate ACKs or a timeout.
> >
> > Both flows get the "slow down" message, but only A gets it without losing data.

#### Levers: queue management and pacing

**Active Queue Management (AQM)** makes the router signal *before* the buffer is full, using either a drop or an ECN mark. The best-known is **CoDel** (RFC 8289), which watches how long packets actually wait in the queue. By default it reacts if the wait stays above about 5 ms for about 100 ms, instead of watching queue length. **fq_codel** (RFC 8290) additionally gives each flow its own small queue, so a bulk upload does not sit in front of your ping. CAKE is a related scheme that bundles rate shaping and per-flow fairness. Some home-router firmware offers these as "smart queue management."

A common rule-of-thumb fix is to set the router's rate limit slightly below the true link rate, so the queue forms in the device that manages it well. People often start around 90–95% and tune by experiment.

**The three levers**, then, are queue management (the router), ECN (router and endpoints together), and pacing plus the sender's algorithm (the endpoint).

#### Misconception 1: "More router buffering is always better, because it reduces loss"

> [!question] Predict  
> A friend says: "My router drops packets during uploads, so I should buy one with 10× more buffer." What do you predict happens to loss, and to ping, with a CUBIC sender?
>
> > [!check]- Answer & Why  
> > **Refute.** Loss may go down, but the sender still grows cwnd until the (now larger) buffer fills. So the standing queue, and the ping, get *worse*. In the table above, 4 MB at 10 Mbit/s means up to 3.2 s.
> >
> > **Repair.** Buffers have a legitimate job: absorbing short bursts so the link is not left idle. The right size is on the order of a BDP, and the real fix is signaling congestion early with AQM or ECN. Loss was never the disease. It was the only message the sender understood, and a bigger buffer just delays that message.

#### Misconception 2: "TCP throughput depends only on link bandwidth"

> [!question] Predict  
> A 100 Mbit/s link has random loss from a noisy radio hop and a 200 ms RTT. A friend says TCP will "obviously" achieve about 100 Mbit/s. What goes wrong?
>
> > [!check]- Answer & Why  
> > **Refute.** A sender can only have cwnd bytes in flight per RTT, so throughput is at most about cwnd / RTT. Reaching 100 Mbit/s at 200 ms RTT needs a BDP of $10^8 \times 0.2 = 2 \times 10^7$ bits, which is 2.5 MB in flight. A loss-based sender that reads random loss as congestion keeps cutting cwnd below that.
> >
> > **Repair.** Throughput depends on bandwidth, RTT, the loss signal, and the algorithm. A model-based sender like BBR, which does not treat every loss as congestion, can behave differently on such a path. [Inference] How much better is path- and version-dependent.

---

### Contrasting Cases

| Case | Algorithm and queue | Idle ping | Ping under upload | Why |
| --- | --- | --- | --- | --- |
| A | CUBIC, 1 MB plain buffer | 20 ms | ~575–820 ms | Loss is the only signal, so the queue stays near full. |
| B | CUBIC, fq_codel (optionally with ECN) | 20 ms | ~25–40 ms [Inference: depends on settings] | AQM signals when waiting exceeds a few ms. Per-flow queues keep pings out from behind the bulk flow. |
| C | BBR, 1 MB plain buffer | 20 ms | ~20–30 ms (single flow) [Inference] | In-flight data targets the BDP, so the queue barely forms. |
| **Non-example** | Satellite link, empty queue, 600 ms RTT | 600 ms | 600 ms | High delay, but it comes from propagation, which does not change with load. **This is not bufferbloat.** |

**What to read from the table.** Bufferbloat is diagnosed by the *change* in RTT between idle and loaded, not by the RTT value itself. Cases A, B, and C share the same link and buffer hardware, but different controls change the outcome.

**Try it yourself.** Run `ping -c 20 <server>` while idle and note the typical time. Start a large upload in another window and repeat. If idle is 20 ms and loaded is 800 ms, the added 780 ms is about the queuing delay, and your queue is holding roughly $0.78 \times R / 8$ bytes.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why a CUBIC upload on a link with a large buffer makes pings slow, using the terms *queue*, *loss*, and *cwnd*. Then state which equation links the pieces.
>
> > [!check]- Answer & Why  
> > CUBIC raises cwnd until a packet is lost. Loss only occurs when the buffer is full, so cwnd and the queue grow until the buffer is full, and after the cut cwnd is still above the BDP, so the queue never empties. Pings join the same queue and wait.
> >
> > The equation is RTT = base RTT + (queued bytes × 8) / R. The sender's algorithm decides how many bytes are queued.

> [!question] 2. Discrimination  
> Three observations: (a) a satellite connection has a steady 600 ms ping, whether idle or busy; (b) a home connection pings at 15 ms idle and 1,800 ms during uploads; (c) a Wi-Fi link drops 3% of packets randomly, with no queue buildup. Which is bufferbloat? For each of the other two, name what *would* confirm its true cause.
>
> > [!check]- Answer & Why  
> > (b) is bufferbloat. The delay changes with load, and 1,800 ms minus 15 ms is queuing delay.
> >
> > (a) is propagation delay. It does not change with load, so the diagnostic is that idle and loaded pings are the same.
> >
> > (c) is random loss, not queue-driven. A loss-based sender treats it as congestion and slows down, but latency stays flat. The confirming check is that ping stays near baseline while loss persists.

> [!question] 3. Novel transfer  
> A 50 Mbit/s uplink has a 20 ms base RTT and a 500,000-byte buffer. (a) What is the worst-case added queue delay? (b) The ISP changes the plan to 5 Mbit/s but the modem's buffer stays 500,000 bytes. What happens to the worst case, and why does this show buffer size should be tied to rate?
>
> > [!check]- Answer & Why  
> > (a) $500{,}000 \times 8 = 4{,}000{,}000$ bits. At $50 \times 10^6$ bit/s that is $0.08$ s, or 80 ms.
> >
> > (b) At $5 \times 10^6$ bit/s it is $4{,}000{,}000 / 5{,}000{,}000 = 0.8$ s, or 800 ms. The same buffer holds ten times the *time* when the link drains ten times slower. A buffer sized in bytes is only appropriate for one link rate, so sizing by time (as CoDel's delay target does) is more robust.

> [!question] 4. Spiral link  
> From ch05.it06, list the steps a router performs per packet. At which step does this unit's queue sit, and how does ECN connect to the *re-encapsulate* step?
>
> > [!check]- Answer & Why  
> > A router validates the packet, looks up the route, decrements TTL, and re-encapsulates it. The queue sits after those steps, in front of the egress link, where the packet waits to be transmitted. Overflowing it causes drops, which ch05 called egress queues and drops.
> >
> > ECN touches the packet in the same place the router changes per-hop fields: it rewrites the ECN bits, so the IPv4 header checksum must be recomputed, just as it is for the TTL change.

---

### Retention Anchors

**Primitives**

- A queue adds delay: $\text{RTT} = \text{base RTT} + \text{queued bytes} \times 8 / R$.
- Loss-based senders (Reno, CUBIC) grow cwnd until loss, and loss needs a full buffer.
- A BDP-sized buffer absorbs bursts. Much more than that mostly adds delay.
- Bufferbloat is diagnosed by the *change* in RTT between idle and loaded.

**Causal edges**

- Big buffer + loss-based sender → standing queue → seconds of delay, with full throughput.
- BBR → in flight ≈ BDP and paced sending → small queue.
- AQM or ECN → early signal → shorter queue. ECN adds "no data lost" but needs both ends and the router to cooperate.
- Per-flow queues (fq_codel) keep a ping from waiting behind a bulk transfer.

**Refuted misconceptions**

- "More buffering is better because it reduces loss": it hides loss, delays the signal, and raises delay.
- "TCP throughput depends only on link bandwidth": it also depends on RTT, the loss signal, and the algorithm, since throughput ≲ cwnd / RTT.

**Status note.** [Unverified] BBR revisions, and newer congestion-signaling work such as L4S, are still evolving. I did not check what is currently deployed.
