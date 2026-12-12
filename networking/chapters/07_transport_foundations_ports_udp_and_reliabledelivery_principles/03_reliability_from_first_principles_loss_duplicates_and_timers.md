## Reliability from first principles: loss, duplicates, and timers

### Advance Organizer

**Where this fits.** Earlier in this chapter, ports let many programs share one machine. UDP gave each program a thin datagram service: an 8-byte header, message boundaries kept, and no handshake, no retransmission and no ordering. Two older ideas return here:

- A checksum or CRC *detects* damage, and the receiver then silently throws the damaged piece away.
- A state machine describes behavior as states, events and transitions, and a timeout counts as an event.

**The problem.** Many programs need a stronger contract: *every message I hand in comes out the other side exactly once, undamaged, in the order I sent it.* Call this **reliable delivery**. The path in between (links, switches, routers) cannot promise it. We will build the promise from three cheap tools (replies, a clock and labels) and then measure what it costs.

**Why it matters for diagnosis.** When a capture shows "the same datagram twice" or "a reply that came late", you need to know what a *working* reliability mechanism looks like. Only then can you tell it from a fault.

**Words you will need.**

| Term | Plain meaning |
| --- | --- |
| Channel | Everything between the sender's network code and the receiver's: links, switches, routers |
| ACK (acknowledgment) | A tiny reply meaning "I received message number k" |
| Timer / timeout | A countdown the sender starts when it sends; reaching zero is the *timeout* event |
| Retransmit | Send the same message again |
| RTT (round-trip time) | Time for a tiny message to go to the receiver and a tiny reply to come back |
| Stale | An old message or reply that answers something earlier, arriving late |

**Defaults used throughout** (a unit-level choice, not a law of networking):

- One message is outstanding at a time.
- We number whole messages, not bytes.
- The timer is a fixed number chosen by the designer. Choosing it well on a real network is a separate problem for later.
- The channel never reorders messages.

> [!question] Entry Prediction  
> Ana sends Ben the text `add 100 to my balance` over a channel that sometimes loses messages. Ben's phone sends back `got it` as soon as it has the message. Ana starts a 10-second timer when she sends. It expires with no `got it`, so she sends the identical text again. In truth, Ben's phone received *both* copies.  
> (1) If Ben's phone applies every message it receives, what is the balance change? (2) What small addition to every message would let the phone do the right thing, and what should the phone do with the second copy?

> [!check]- Answer & Why  
> (1) +200. The phone cannot tell a repeat from a genuinely new message, because the text is identical.  
> (2) Give each message a label, such as a number, chosen by the sender. The phone remembers the last label it applied. A copy with the same label is a repeat, so it skips applying it. It should still reply `got it`. Ana is still waiting, and if the phone stayed silent she would resend forever.  
> Content cannot identify repeats, because Ana might really want to add 100 twice. The label must be separate information attached by the sender.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what can a channel do wrong?

Think of a courier who carries envelopes between two friends. They go missing, arrive with smudged ink, get delivered twice, overtake each other, or show up days late. A **failure model** is the explicit list of such misbehaviors you assume. A protocol is only correct *relative to its model*. This is the contract idea from earlier: say what is promised and what is not.

| Failure | What happens | Real cause on a network | Tool that handles it |
| --- | --- | --- | --- |
| **Loss** | Never arrives | A router's egress queue is full and drops it | ACK + timer + resend |
| **Corruption** | Arrives with bits changed | Noise on a link | Checksum/CRC detects it, the receiver discards it, so it *becomes loss* |
| **Duplication** | Arrives twice | A link-layer retry after a lost link ACK; or *our own* resend | Sequence number |
| **Reordering** | A later message overtakes an earlier one | Route change, parallel paths | Assumed absent in this unit |
| **Delay** | Arrives, but late | Queuing delay | Makes timers fallible (see below) |

Corruption detection is what shrinks five failures to essentially four. Wi-Fi uses the same idea on one hop: a per-frame ACK, a retry, and a number so repeats can be dropped. A transport protocol has to do it *end to end*, because a drop inside a router is invisible to any single link.

#### The sender's blind spot

The sender sends a message, starts its timer, and the timer expires with no ACK. What happened?

```mermaid
flowchart LR
  A[World A: data lost on the way] --> O[Sender observes: timer expired, no ACK]
  B[World B: data arrived, ACK lost] --> O
  C[World C: both delivered, just slower than the timer] --> O
```

Three different worlds produce the same observation. The sender can only pick an action and hope it is acceptable in all three.

| Sender's option | World A (data lost) | World B (ACK lost) | World C (just slow) |
| --- | --- | --- | --- |
| Wait forever | stuck ✗ | stuck ✗ | works eventually ✓ |
| Give up, report failure | correct ✓ | wrong, it *was* delivered ✗ | wrong, it *was* delivered ✗ |
| Resend the same message | repairs it ✓ | creates a repeat ⚠ | creates a repeat ⚠ |

**Resend is the only action that is never fatally wrong.** Its side effect is repeats in worlds B and C. So the fix for repeats must live at the *receiver*, which needs a way to recognize one. That is the sequence number, as in the Entry Prediction.

#### Representational: the lost-data timeline

One-way trip = 15 ms (RTT = 30 ms). Timer = 40 ms, which is longer than the RTT with some slack. The channel drops the first copy.

| t (ms) | Event | Sender | Receiver |
| --- | --- | --- | --- |
| 0 | App gives "add 100". Send DATA0, start timer | waiting for ACK0 | expects 0 |
| 15 | Copy 1 is lost, nothing arrives | waiting | expects 0 |
| 40 | **Timeout** fires. Resend DATA0, restart timer | waiting | expects 0 |
| 55 | DATA0 arrives. 0 = expected, so deliver once. Send ACK0 | waiting | expects 1 |
| 70 | ACK0 arrives. 0 = awaited, so stop timer | ready for the next message | expects 1 |

Delivered once. The receiver never knew a loss occurred, because from its side the message simply arrived.

#### Worked Example: the lost ACK (the dangerous case)

This is the timeline that makes sequence numbers necessary. Same timings, but now the *ACK* is lost.

```mermaid
sequenceDiagram
  participant S as Sender
  participant R as Receiver
  S->>R: DATA0 add 100 (copy 1)
  Note over R: expects 0, matches, deliver, now expects 1
  R--xS: ACK0 lost
  Note over S: timer expires, no ACK seen
  S->>R: DATA0 add 100 (copy 2)
  Note over R: expects 1, sees 0, so a repeat, discard
  R->>S: ACK0 again
  Note over S: ACK0 matches, move on to number 1
```

| t (ms) | Event | Why the machine does this |
| --- | --- | --- |
| 0 | Sender sends DATA0, starts the 40 ms timer | The timer is the only defense against silence |
| 15 | Receiver gets DATA0, expects 0, so it matches. It **delivers** "add 100" and now expects 1. It sends ACK0 | The label equals the expectation, so this is new |
| 15–30 | ACK0 is lost | The model allows loss in *either* direction |
| 40 | Timeout. Sender resends DATA0, restarts the timer | World A, B or C? Unknown. Resend is safe in all |
| 55 | Receiver gets DATA0 but expects 1. 0 ≠ 1, so it is a **repeat**. It does **not** deliver. It still sends ACK0 | Discarding avoids the double deposit. Re-ACKing frees the sender, who is still waiting |
| 70 | Sender gets ACK0. Awaited 0, so it matches. It stops the timer and moves on | Done: delivered **once**, and the sender knows |

#### Abstract: the stop-and-wait rules

**Stop-and-wait** means: send one message, *stop*, and *wait* for its ACK before sending the next. A message is `[type: DATA or ACK][number: 0 or 1][payload, DATA only]`, protected by a checksum as in UDP. A message that fails its check is discarded, so it simply never happened.

**Sender** (holds a bit `s`, starts at 0):

- **S1.** Given a message and idle: send DATA(s, payload) and start the timer.
- **S2.** ACK(k) arrives while waiting: if k = s, cancel the timer and set `s ← s XOR 1` (flipping a bit is XOR with 1). If k ≠ s, it is stale, so ignore it.
- **S3.** Timeout: resend the *same* DATA(s, payload) and restart the timer.

**Receiver** (holds a bit `e`, the number it expects, starts at 0):

- **R1.** DATA(k) arrives: if k = e, give the payload to the application once and set `e ← e XOR 1`. If k ≠ e, it is a repeat, so do not deliver.
- **R2.** In both cases, reply ACK(k), echoing the number just seen.

```mermaid
stateDiagram-v2
  [*] --> READY0
  READY0 --> WAIT0: app gives data / send DATA0, start timer
  WAIT0 --> WAIT0: timeout / resend DATA0, restart timer
  WAIT0 --> WAIT0: ACK1 arrives / ignore as stale
  WAIT0 --> READY1: ACK0 arrives / stop timer
  READY1 --> WAIT1: app gives data / send DATA1, start timer
  WAIT1 --> WAIT1: timeout / resend DATA1, restart timer
  WAIT1 --> WAIT1: ACK0 arrives / ignore as stale
  WAIT1 --> READY0: ACK1 arrives / stop timer
```

Receiver transition table:

| State | Event | Action | Next state |
| --- | --- | --- | --- |
| EXPECT0 | DATA0 arrives | deliver, send ACK0 | EXPECT1 |
| EXPECT0 | DATA1 arrives | repeat: discard, send ACK1 | EXPECT0 |
| EXPECT1 | DATA1 arrives | deliver, send ACK1 | EXPECT0 |
| EXPECT1 | DATA0 arrives | repeat: discard, send ACK0 | EXPECT1 |

#### Faded Example: an early timeout

Here the timer fires although nothing was lost. A one-time queueing delay makes copy 1 of DATA0 take 35 ms instead of 15 ms. Timer = 40 ms, normal one-way = 15 ms. The first part is worked for you:

| t (ms) | Event |
| --- | --- |
| 0 | Sender sends DATA0 (copy 1), timer set to expire at 40 |
| 35 | Receiver gets copy 1, expects 0, so it delivers. Sends ACK0. Now expects 1 |
| 40 | **Timeout.** Sender resends DATA0 (copy 2), timer set to expire at 80 |
| 50 | ACK0 (answering copy 1) reaches the sender. It matches, so the sender moves on, sends DATA1 for "add 50", and sets a timer to expire at 90 |

> [!question] Faded step 1 (t = 55)  
> Copy 2 of DATA0 reaches the receiver. What state is the receiver in, what does it deliver, and what does it send?

> [!check]- Answer & Why  
> It is in EXPECT1, because it accepted DATA0 at t = 35. The arriving number is 0 ≠ 1, so it is a repeat. It delivers nothing and sends ACK0. Deliveries so far: "add 100" once.

> [!question] Faded step 2 (t = 65 and t = 70)  
> At t = 65, DATA1 reaches the receiver. At t = 70, the *second* ACK0 (answering copy 2) reaches the sender, which is now waiting for ACK1. What does each machine do? What would go wrong at t = 70 if ACKs carried no number?

> [!check]- Answer & Why  
> At 65 the receiver is in EXPECT1 and gets 1, so it matches. It delivers "add 50", moves to EXPECT0, and sends ACK1. At 70 the sender is in WAIT1 and sees ACK0. 0 ≠ 1, so by S2 it is stale and is ignored. Without numbers, the sender would take this ACK as "DATA1 acknowledged" and move on. If DATA1 had been lost, nobody would ever resend it: a silent loss. So ACKs need numbers too.

> [!question] Faded step 3 (t = 80)  
> ACK1 arrives. State the final tally of deliveries and the sender's state.

> [!check]- Answer & Why  
> ACK1 matches the awaited 1 (and arrives before the 90 ms timer), so the sender cancels it and becomes READY0. The application received "add 100" once and "add 50" once, in order. The sender did the right thing even though its timer misjudged the situation. Early timeouts cost extra traffic, not correctness.

### First-Principles Mechanism & Misconceptions

#### Why re-ACK a repeat?

A repeat arriving at the receiver is *evidence* that the sender did not hear the previous ACK (world B) or did not wait long enough (world C). If the receiver stayed silent, the sender in world B would never receive the ACK it needs. The receiver's R2 rule is therefore necessary, not politeness.

#### Why does one bit suffice? An argument by cases

Let message *n* be the one the sender is currently working on. Because only one message is outstanding, only two messages can still have copies around: *n* and *n − 1*. Their numbers, n mod 2 and (n − 1) mod 2, always differ, so one bit tells them apart. Check every arrival at the receiver:

| Receiver expects | DATA arriving carries | Meaning | Receiver does | Correct? |
| --- | --- | --- | --- | --- |
| n mod 2 (has not accepted *n*) | n mod 2 | a copy of *n* | deliver | ✓ |
| n mod 2 | other bit | a late copy of *n − 1* | discard, re-ACK | ✓ |
| other bit (has accepted *n*) | n mod 2 | another copy of *n* | discard, re-ACK | ✓ |
| other bit | other bit | would look *new*, but is a stale *n − 1* | **cannot happen** | needs "no reordering" |

The last row is where the assumption is spent. Every copy of *n − 1* was sent before the first copy of *n*. With no reordering, all of them arrive (or are lost) before *n* does. By the time the receiver has accepted *n*, none remain. The same argument run in the reverse direction covers ACKs at the sender: a stale ACK from *n − 1* has the wrong bit and is ignored by S2.

**Boundary condition.** Let the channel reorder. An old copy of message 0 could linger. After messages 0 and 1 finish, message 2 reuses number 0, and the old copy then arrives while the receiver expects 0. It is accepted as fresh, and the wrong payload is delivered. One bit relies on "old copies are gone". Real networks do reorder, so later units need more than this.

#### Misconception 1: "An ACK means the application consumed the data"

> [!question] Predict  
> The receiver's machine accepts a message and sends its ACK. One millisecond later the receiving *program* crashes before ever reading it. Has the sender been told anything false? What exactly does the ACK certify?

> [!check]- Answer & Why  
> **Refute.** The ACK was produced by the receiving machine's protocol code (in the operating system, in kernel mode) the moment the message passed its checks. The application reads it later, across the system-call boundary, if at all. The ACK certified "the receiver's transport accepted message k". It says nothing about the program having read it, understood it, or acted on it.  
> **Repair.** Read an ACK as a statement about *transport receipt only*. To learn that the application acted, you need a reply from the application itself, such as an HTTP status code. That is a different layer making a different promise. Also, the absence of an ACK does not prove non-receipt (world B).

#### Misconception 2: "Retransmitting on timeout is always safe without sequence numbers"

> [!question] Predict  
> Remove the numbers. The sender sends `flip the light switch` (light starts off), the ACK is lost, the timer fires, and the sender resends. The light is off at the start. Where is it at the end, and how many times did the sender *intend* to flip it?

> [!check]- Answer & Why  
> **Refute.** The receiver acts on both copies, so the light flips twice and ends **off**, though one flip was intended. This is the XOR fact: a XOR k XOR k = a, and the second action undoes the first. The "add 100" example showed the other flavor, a double effect.  
> **Repair.** Give each message a label and have the receiver act once per label. Some messages, like "set volume to 5", are harmless to repeat, but the transport cannot know which are, so it must treat every message as dangerous.

#### The cost of waiting: utilization

The sender transmits for only **L/R** seconds (message size L in bits, rate R in bit/s), then idles until the ACK returns. One cycle lasts L/R + RTT. We treat the ACK as tiny and fold all other delays into RTT. **Utilization** is the fraction of each cycle the sender spends sending:

$$
U = \frac{L/R}{L/R + \text{RTT}}
$$

**Worked example.** One 1500-byte message over a 10 Mbit/s link with RTT = 30 ms.

1. Size in bits: $L = 1500 \times 8 = 12{,}000$ bits.
2. Send time: $L/R = 12{,}000 / 10^7 = 1.2$ ms. This is the only productive part of the cycle.
3. Cycle time: $1.2 + 30 = 31.2$ ms.
4. Utilization: $U = 1.2 / 31.2 \approx 3.8\%$. Throughput is $L/\text{cycle} = 12{,}000 / 0.0312 \approx 0.38$ Mbit/s.

Now upgrade the link to 1 Gbit/s, 100× faster. Then $L/R = 12$ µs, so $U = 0.012/30.012 \approx 0.04\%$. Throughput is only about 0.40 Mbit/s, roughly 4% better for a 100× faster link. The slowness comes from the RTT, not from bandwidth. Equivalently, the bandwidth-delay product is $10^9 \times 0.03 = 3\times10^7$ bits in flight, while stop-and-wait keeps only 12,000 of them there: $12{,}000/3\times10^7 = 0.04\%$.

**Faded example.** A local network at 100 Mbit/s, 1500-byte messages, RTT = 0.2 ms.

> [!question] Faded step 1  
> Compute L in bits and the send time L/R.

> [!check]- Answer & Why  
> $L = 12{,}000$ bits, and $L/R = 12{,}000 / (100\times10^6) = 0.12$ ms. Same steps as above; only the numbers changed.

> [!question] Faded step 2  
> Compute U and say what it implies for stop-and-wait here.

> [!check]- Answer & Why  
> $U = 0.12/(0.12 + 0.2) = 0.375 = 37.5\%$. When the RTT is comparable to the send time, stop-and-wait wastes little. It is a wide-area RTT, 100× or more the send time, that makes the idle gap crippling. That gap is what the next unit attacks.

### Contrasting Cases

Three protocols face each failure. The first column is a non-example: UDP has no promise to break, so nothing is repaired.

| Failure | UDP (non-example: no ACK, no timer) | Timer + resend, **no numbers** | Stop-and-wait, **1-bit numbers** |
| --- | --- | --- | --- |
| Data lost | Gone forever, and nobody knows | Resend works, delivered once | Resend works, delivered once |
| ACK lost | No ACKs exist | Delivered **twice** | Repeat discarded and re-ACKed, **once** |
| Early timeout | No timers | Delivered **twice**. The stale ACK may be taken for the next message's ACK, which could be lost silently | Repeat discarded, stale ACK ignored, **once** |
| Channel itself duplicates a packet | Delivered twice | Delivered twice | Second copy discarded, **once** |

What each case looks like in a capture (clocks assumed to agree):

| Case | Capture at the sender | Capture at the receiver |
| --- | --- | --- |
| Lost data | DATA0 sent twice, about one timer apart. One ACK0 comes back | **One** DATA0 arrives |
| Lost ACK | DATA0 sent twice. **One** ACK0 comes back, after the second send | **Two** DATA0 arrive, two ACK0 sent |
| Early timeout | DATA0 sent twice. **Two** ACK0 come back, the first soon after the resend | Two DATA0 arrive, two ACK0 sent |

The sender's *decision* is identical in all three: resend. Only the receiver's numbers, and your capture point, tell them apart.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, list the five rules (S1–S3 and R1–R2, with checksum discarding counted as the fifth defense) and name the single failure or situation each one exists for.

> [!check]- Answer & Why  
> Timer + resend (S3) handles **loss**. The number on DATA plus the receiver's check (R1) handles **duplicates**, including those the resend itself creates. Re-ACKing repeats (R2) handles the **lost ACK**, which would otherwise leave the sender stuck. Ignoring a stale ACK number (S2) handles the **early timeout / duplicate ACK**. The checksum discard turns **corruption** into loss. Each rule is there because one world in the failure model would otherwise break the contract.

> [!question] 2. Discrimination  
> Receiver-side capture: DATA0 arrives at t = 15, ACK0 sent at 15, DATA0 arrives at 55, ACK0 sent at 55. Sender-side capture: DATA0 sent at 0 and at 40, ACK0 arrives once, at 70. Which failure occurred, and which capture gave the decisive evidence?

> [!check]- Answer & Why  
> **Lost ACK.** Two copies reached the receiver, so data loss is ruled out. Only one ACK0 reached the sender, at 70 (30 ms after the resend), and nothing at around 30 ms, so the first ACK never arrived. In an early timeout, *two* ACK0s would reach the sender, the first around t = 50. The receiver-side capture looks the same for lost ACK and early timeout. Only the sender-side capture discriminates, which is the capture-point lesson.

> [!question] 3. Novel transfer  
> Change the receiver: when it sees a repeat, it now discards it and sends nothing (it breaks R2). Construct a trace where the sender never finishes a message.

> [!check]- Answer & Why  
> Use the lost-ACK trace. The receiver delivers DATA0 and sends ACK0, which is lost. The sender times out and resends DATA0. The receiver sees a repeat and stays silent. The sender times out again and resends, and the receiver stays silent again, and so on forever. No ACK ever arrives. The receiver must reply even to repeats, because the repeat is the only signal that its earlier reply did not get through.

> [!question] 4. Spiral link (latency, bandwidth, the four delays)  
> A stop-and-wait sender uses 500-byte messages on an 8 Mbit/s link with RTT = 50 ms. (a) Compute U and throughput. (b) Which delay dominates the cycle? (c) What happens to throughput if you double R? What would roughly double it instead?

> [!check]- Answer & Why  
> (a) $L = 4{,}000$ bits, so $L/R = 0.5$ ms. $U = 0.5/50.5 \approx 1.0\%$, and throughput is $4{,}000/0.0505\ \text{s} \approx 79$ kbit/s.  
> (b) The RTT dominates (about 99% of the cycle), mostly propagation. Transmission delay is only 0.5 ms.  
> (c) Doubling R gives $L/R = 0.25$ ms, a cycle of 50.25 ms, and throughput of about 79.6 kbit/s: under 1% better. Doubling the message size to 8,000 bits makes the send time 1 ms and the cycle 51 ms, so throughput is about 157 kbit/s, nearly double. Putting more bits into each RTT helps, while a faster link barely does.

### Retention Anchors

**Lean primitives**

- **Failure model:** loss, corruption, duplication, reordering, delay. A protocol is correct relative to its model.
- **Stop-and-wait:** send one, start the timer, wait for its ACK, resend on timeout.
- **Sequence number:** a sender-attached label so the receiver can recognize repeats. One bit (n mod 2) suffices *if* the channel does not reorder.
- **Utilization:** $U = \dfrac{L/R}{L/R + \text{RTT}}$.

**Causal edges**

- Silence has three causes (data lost, ACK lost, slow) → the sender can't tell them apart → resend is the only never-fatal action → resend creates repeats → the receiver needs labels.
- A repeat signals a missed ACK → the receiver must re-ACK it.
- No reordering → no stale copy of *n − 1* once *n* is accepted → one bit is enough.
- Large RTT with a small send time → a mostly idle sender → a faster link barely helps; sending more per RTT is the lever. The next unit asks whether the sender must really wait.

**Refuted misconceptions**

- An ACK certifies transport receipt only, not that the application consumed or acted on the data.
- Retransmitting on timeout without sequence numbers is not safe: a lost ACK or an early timeout makes the receiver act twice.
