## Congestion control: slow start and AIMD

### Advance Organizer

**Where this fits.** The last two units gave TCP two protections. The receiver's advertised window (rwnd) protects the *receiver's buffer*, and loss recovery repairs packets the network dropped. Nothing so far protects the *network in the middle*. This unit adds that protection.

**The problem.** Routers have finite egress queues (ch05.it06: a router looks up a route, decrements TTL, and places the packet on an output queue, and when that queue is full the packet is dropped). If every sender transmits as fast as the receiver allows, queues overflow. Dropped packets trigger retransmissions, which add *more* load. This spiral is called **congestion collapse**: the links stay busy, but most of the traffic is repeated copies, so useful delivery rate (goodput) falls toward zero. It happened on the early Internet in October 1986, when one well-known link between two California sites fell from about 32 kbit/s to about 40 bit/s (reported in Van Jacobson's 1988 paper *Congestion Avoidance and Control*).

**The fix.** Each sender keeps a private number, the **congestion window (cwnd)**: the most unacknowledged data it will allow itself to have in flight. It grows cwnd while things go well and shrinks it when a loss suggests a queue overflowed.

**Prerequisite refresher.** From ch08.it06: the sender detects loss through a retransmission timeout (RTO) or three duplicate ACKs, and then retransmits.

> [!question] Entry Prediction  
> A new connection starts on an idle path with a 100 ms round-trip time (RTT). The sender has 1 MB to send and the receiver advertises a very large window. The sender does not know the path's capacity. Which opening strategy would you choose?  
> (a) Send the first 1 MB immediately. (b) Send one small segment, then send *more* each time ACKs come back. (c) Send at a fixed modest rate forever.
>
> > [!check]- Answer & Why  
> > (b). Option (a) can overflow a router queue within the first round trip, because the sender has no evidence of how much the path holds. Option (c) wastes capacity on fast paths and still overloads slow ones. Option (b) *probes*: returning ACKs are evidence that the path is delivering data, so the sender uses them to justify sending more. This is the idea behind slow start.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one toy path

Every number below is a toy chosen for clean arithmetic.

- MSS (maximum segment size) = 1000 bytes. We count in "segments", so cwnd = 10 means 10,000 bytes.
- RTT = 100 ms. A **round** is one RTT: send a window's worth of segments, then receive their ACKs.
- The bottleneck link runs at 1.28 Mbit/s. Its bandwidth-delay product (ch01.it03) is $1{,}280{,}000 \times 0.1 = 128{,}000$ bits = 16,000 bytes = **16 segments** in flight.
- The router's queue holds 3 more segments. So the path absorbs 19 segments in flight, and the **20th is dropped**.
- The sender starts with cwnd = 1 segment and ssthresh = 16 segments.

**Pre-trained terms.**

- **ssthresh** (slow-start threshold) is the sender's current guess of a "safe" window. Below it the sender grows aggressively, and at or above it the sender grows cautiously.
- **Slow start** is the aggressive phase. The name is historical: before 1988, senders sent a full window at once, and this phase was "slow" by comparison.
- **Additive increase** is the cautious phase. Textbooks call it *congestion avoidance*.

#### Representational: the cwnd trace

| Round | Segments sent (cwnd) | Phase | What happens at the end of the round |
| --- | --- | --- | --- |
| 1 | 1 | slow start | all ACKed, cwnd doubles |
| 2 | 2 | slow start | doubles |
| 3 | 4 | slow start | doubles |
| 4 | 8 | slow start | doubles to 16 = ssthresh |
| 5 | 16 | additive increase | +1 |
| 6 | 17 | additive increase | +1 |
| 7 | 18 | additive increase | +1 |
| 8 | 19 | additive increase | +1 |
| 9 | 20 | additive increase | the 20th segment is dropped, and 3 duplicate ACKs come back |
| 10 | 10 | additive increase | ssthresh = 20/2 = 10, cwnd = 10 |
| 11 | 11 | additive increase | +1 |
| 12 | 12 | additive increase | +1 |

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 330" width="660" role="img" aria-label="Congestion window per round (svg_diagram)">  
<title>Congestion window per round: slow start, additive increase, loss, halving (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="60" y1="270" x2="620" y2="270" />  
<line x1="60" y1="30" x2="60" y2="270" />  
<line x1="55" y1="170" x2="60" y2="170" />  
<line x1="55" y1="70" x2="60" y2="70" />  
<line x1="60" y1="110" x2="240" y2="110" stroke-dasharray="5 4" />  
<line x1="420" y1="170" x2="600" y2="170" stroke-dasharray="5 4" />  
<polyline stroke-width="2.5" points="60,260 105,250 150,230 195,190 240,110 285,100 330,90 375,80 420,70 465,170 510,160 555,150 600,140" />  
<circle cx="420" cy="70" r="6" />  
</g>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="40" y="274" text-anchor="end">0</text>  
<text x="40" y="174" text-anchor="end">10</text>  
<text x="40" y="74" text-anchor="end">20</text>  
<text x="60" y="288" text-anchor="middle">1</text>  
<text x="150" y="288" text-anchor="middle">3</text>  
<text x="240" y="288" text-anchor="middle">5</text>  
<text x="330" y="288" text-anchor="middle">7</text>  
<text x="420" y="288" text-anchor="middle">9</text>  
<text x="510" y="288" text-anchor="middle">11</text>  
<text x="600" y="288" text-anchor="middle">13</text>  
<text x="340" y="312" text-anchor="middle">round (one RTT each)</text>  
<text x="70" y="22">cwnd (segments)</text>  
<text x="66" y="102">ssthresh = 16</text>  
<text x="470" y="188">ssthresh = 10</text>  
<text x="70" y="212">slow start</text>  
<text x="250" y="135">additive increase</text>  
<text x="430" y="58">loss: 3 duplicate ACKs</text>  
<text x="472" y="122">cwnd halves</text>  
</g>  
</svg>

#### Worked example 1: why each row follows from the one before

1. **Round 1 to 4, doubling.** In slow start the sender adds 1 MSS to cwnd *for every ACK*. A round with $n$ segments produces $n$ ACKs, so cwnd grows by $n$ and **doubles each round**. The name "slow" is relative, since this is exponential growth. After 4 rounds cwnd has gone $1 \to 16$.
2. **Round 5, crossing ssthresh.** At cwnd = ssthresh = 16 the sender stops doubling. In this teaching model, growth is capped at ssthresh and the phase switches.
3. **Rounds 5 to 9, adding one.** Past ssthresh each ACK adds only $1/\text{cwnd}$ of an MSS. A round of $n$ ACKs therefore adds $n \times (1/n) = 1$ segment per round. That is **additive increase**: linear, one segment per RTT.
4. **Round 9, the loss.** With 20 segments in flight, the pipe holds 16 and the queue holds 3, so one segment is dropped. Later segments still arrive, so the receiver sends duplicate ACKs. The third duplicate triggers fast retransmit (ch08.it06).
5. **Round 10, multiplicative decrease.** The sender sets ssthresh = cwnd / 2 = 10 and cwnd = 10. Duplicate ACKs prove that packets are *still getting through*, so the network is congested but not dead, and halving is enough. Then additive increase resumes from 10.

> [!note] Simplification (teaching model)  
> Real stacks differ in detail, and many start with an initial window of 10 segments (RFC 6928) rather than 1. The *shape* is the same: exponential growth, then linear growth, then a halving at loss. We keep 1 so the arithmetic stays visible.

#### Worked example 2: throughput from the window

The sender may have at most $\min(\text{cwnd},\ \text{rwnd})$ unacknowledged. Each round delivers that much data, so:

$$
\text{throughput} \le \frac{\min(\text{cwnd},\ \text{rwnd})}{\text{RTT}}
$$

At round 10, with cwnd = 10 and rwnd large, the sender gets $10 \times 1000 \text{ B} / 0.1 \text{ s} = 100{,}000 \text{ B/s} = 0.8 \text{ Mbit/s}$. The link can do 1.28, so it is under-used right after the halving. Across the sawtooth, cwnd swings between about 10 and 20, averaging near 15, which is close to the 16-segment capacity.

> [!question] Faded Example A: a loss at a different window  
> Same rules. The sender is in additive increase with cwnd = 24 when three duplicate ACKs arrive. (1) What are ssthresh and cwnd for the next round? (2) What is cwnd two rounds after that?
>
> > [!check]- Answer & Why  
> > (1) ssthresh = 24 / 2 = 12 and cwnd = 12. Multiplicative decrease halves the window that was in flight when loss was detected. (2) cwnd is 12 in the next round, then 13, then 14. Since 12 is already at ssthresh, growth is *additive*, not doubling. Starting again from 1 is reserved for silence (a timeout).

> [!question] Faded Example B: two limits  
> RTT = 100 ms, MSS = 1000 bytes, cwnd = 12 segments, rwnd = 8 segments. What is the throughput ceiling, and which limit is binding?
>
> > [!check]- Answer & Why  
> > $\min(12, 8) = 8$ segments, so $8000 \text{ B} / 0.1 \text{ s} = 80{,}000 \text{ B/s} = 640 \text{ kbit/s}$. The binding limit is the *receiver's* window, not congestion. cwnd could grow further, and it would not change the rate until rwnd rises.

#### Abstract: the rules

1. In flight $\le \min(\text{cwnd},\ \text{rwnd})$ at all times.
2. Below ssthresh: cwnd doubles per round (slow start).
3. At or above ssthresh: cwnd grows by 1 MSS per round (additive increase).
4. Loss signalled by three duplicate ACKs: ssthresh = cwnd / 2, cwnd = ssthresh (multiplicative decrease).
5. Loss signalled by a timeout: ssthresh = cwnd / 2, cwnd = 1 MSS, and slow start again.

```mermaid
stateDiagram-v2
  [*] --> SlowStart: connection opens, cwnd is 1 MSS
  SlowStart --> SlowStart: round fully ACKed, cwnd doubles
  SlowStart --> AdditiveIncrease: cwnd reaches ssthresh
  AdditiveIncrease --> AdditiveIncrease: round fully ACKed, cwnd plus 1 MSS
  AdditiveIncrease --> AdditiveIncrease: three duplicate ACKs, halve ssthresh and cwnd
  AdditiveIncrease --> SlowStart: timeout, halve ssthresh and cwnd back to 1 MSS
```

### First-Principles Mechanism & Misconceptions

**Why the sender must do it.** The router that is overloaded is not told to slow anyone down, and nothing in the TCP header carries "the queue is full." The only evidence available is what the sender *observes*: ACKs arriving (the path is delivering), or duplicate ACKs and timeouts (something was dropped). So cwnd lives only in the sender's memory. It is never put on the wire. rwnd, by contrast, is a header field the *receiver* writes.

**Why drops are the signal.** A full router queue discards the packet that does not fit (ch05.it06). A discarded packet never produces an ACK, which the sender sees as a missing ACK. This inference is imperfect, as the second misconception below shows.

**Why halve, and why add one?** Consider two flows sharing one bottleneck. Flow A has 20 segments and flow B has 4, a gap of 16.

- *Additive increase*: both gain 1 per round, so the gap stays at 16. It does not grow.
- *Multiplicative decrease*: both halve at a loss, so the gap halves to 8, then 4, then 2.

Repeated rounds of "+1 for everyone, ÷2 for everyone" squeeze the gap toward zero, so flows converge to **fair shares**. The halving also cuts a window that is too big *quickly*, while the +1 probes for spare capacity *gently*.

> [!question] Misconception 1: Predict  
> The receiver advertises rwnd = 1,000,000 bytes on a slow shared path. Does that keep the network safe from this sender?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** No. rwnd says only "my buffer has room." It says nothing about router queues between the hosts, which the receiver cannot see. A huge rwnd is exactly the case where an unconstrained sender would flood the path.  
> > **Repair:** There are two independent limits with two different owners. The receiver protects *itself* (flow control, rwnd). The sender protects *the network* (congestion control, cwnd). Both apply at once, as $\min(\text{cwnd},\ \text{rwnd})$.

> [!question] Misconception 2: Predict  
> A segment is lost. The sender halves cwnd. Did the segment have to be corrupted in transit for that to be the right move?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** No. On wired paths, most loss is a router queue overflow, not bit errors. Corrupted frames are discarded silently at the link layer by the frame check (ch04), so a bit error also looks like "a packet went missing," and the sender cannot tell the two apart.  
> > **Repair:** TCP *assumes* loss means congestion, because that is the common case. On links with frequent random loss, such as weak wireless, that assumption can make TCP back off needlessly. [Confirmed: this is a known limitation of the design.]

### Contrasting Cases

| Case | What the sender sees | What cwnd does | Lesson |
| --- | --- | --- | --- |
| **A. Long download** (many MB) | Repeated queue overflows | Slow start once, then the sawtooth (+1 per round, ÷2 at each loss) | Steady state is a cycle of probing and backing off |
| **B. Small fetch** (20 KB = 20 segments) | No loss at all | Rounds send 1, 2, 4, 8, then the last 5 → done after 5 rounds | Never leaves slow start, never reaches ssthresh or a loss |
| **C. Timeout** (all ACKs go silent) | Nothing returns | ssthresh = cwnd/2, cwnd = **1**, slow start again | Silence is read as worse than duplicate ACKs, so the reset is harsher |
| **Non-example: receiver-limited flow** (rwnd = 8, empty path) | No loss | cwnd keeps growing, but rate is stuck at 8 segments / RTT | Flat throughput here is flow control, not congestion control |

**Why short flows never leave slow start.** In Case B the segments sent are $1 + 2 + 4 + 8 + 5 = 20$, so the transfer takes 5 rounds = 500 ms. At the link's full 1.28 Mbit/s, 20 KB would take about 125 ms. The delay comes from the ramp-up, not from capacity. This is why connection setup and the first few round trips dominate small web requests. (Add one more RTT for the handshake in both cases.)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: what is cwnd, who maintains it, where is it stored, and what three events change it in the model from this unit?
>
> > [!check]- Answer & Why  
> > cwnd is the sender's private limit on unacknowledged data. The sender maintains it in its own memory, and it is never carried in a header. It changes on: (1) a fully ACKed round (doubles in slow start, +1 in additive increase), (2) three duplicate ACKs (ssthresh = cwnd/2, cwnd = ssthresh), and (3) a timeout (ssthresh = cwnd/2, cwnd = 1). If you missed that it is sender-only, revisit "Why the sender must do it."

> [!question] 2. Discrimination  
> Two flows show a throughput of 400 kbit/s for a long time. Flow X has cwnd growing past 40 segments with rwnd = 6. Flow Y's cwnd saws between 5 and 10, with rwnd = 100. Which flow is limited by congestion control, and which by flow control?
>
> > [!check]- Answer & Why  
> > Flow X is limited by *flow control*: rate is capped at $\min(40, 6) = 6$ segments/RTT, and its cwnd growth is irrelevant. Flow Y is limited by *congestion control*: cwnd is the smaller limit, and the sawtooth means it is hitting losses. The test is which term of $\min(\text{cwnd}, \text{rwnd})$ is smaller.

> [!question] 3. Novel transfer  
> A new path has RTT = 200 ms, MSS = 1000 bytes, and the sender starts with cwnd = 1 and ssthresh = 8. (a) List cwnd per round until it is first at ssthresh and then three more rounds, assuming no loss. (b) At the 3rd of those later rounds, a timeout occurs. What are ssthresh and cwnd afterward?
>
> > [!check]- Answer & Why  
> > (a) 1, 2, 4, 8, then 9, 10, 11 (doubling until ssthresh = 8, then +1 per round). (b) The last cwnd was 11, so ssthresh = 11 / 2 = 5 (rounded down) and cwnd = 1, then slow start up to 5. Timeouts reset to 1 because no ACKs came back, unlike three duplicate ACKs, which would have set cwnd to ssthresh = 5 directly.

> [!question] 4. Spiral link (ch07.it04, ch01.it03)  
> In ch07.it04 a sliding window kept several packets in flight so a sender did not idle for one RTT per packet. How does that relate to cwnd, and where in the four delays (ch01.it03) does the queue the sender is trying not to overflow show up?
>
> > [!check]- Answer & Why  
> > cwnd is the *size of that same sliding window*, now chosen dynamically instead of fixed. A bigger window means more pipelining, but past the bandwidth-delay product the extra segments only sit in router queues. That waiting appears as **queuing delay**, which inflates the RTT, and when the queue is full the surplus is dropped, which is the congestion signal.

### Retention Anchors

- **Primitives:** cwnd (sender-only limit) · ssthresh (switch point) · round = 1 RTT · in flight $\le \min(\text{cwnd}, \text{rwnd})$ · rate $\le \min(\text{cwnd}, \text{rwnd}) / \text{RTT}$.
- **Causal edges:** too much sending → router queue full → drops → retransmissions → *more* load → collapse. Fix: ACKs/loss → sender adjusts cwnd.
- **Rule of thumb:** double until ssthresh, then +1 per round. Three duplicate ACKs halve, and a timeout restarts at 1.
- **Why AIMD:** +1 keeps flows' gaps constant, ÷2 shrinks gaps, so flows converge toward fair shares.
- **Short flows:** a small transfer finishes while still doubling, so the ramp-up is its main cost.
- **Refuted:** "Congestion control is the receiver's job" (rwnd is the receiver's; cwnd is the sender's). "Loss always means corruption" (usually a full queue; the sender cannot tell).
