## Flow control: the receive window

### Advance Organizer

**Where this fits.** In earlier units you built TCP's byte stream. Sequence numbers count bytes, and an ACK number names the next byte the receiver expects (ch08.it03). Sliding windows let a sender keep many unacknowledged bytes in flight instead of waiting after every segment (ch07.it04).

**The problem.** A sender may be able to produce data faster than the receiving program can consume it. The receiving side keeps a *buffer*, a fixed-size holding area for bytes that have arrived but have not yet been read by the application. If the sender ignored that buffer, arriving bytes would have nowhere to go.

**What this unit adds.** The receiver tells the sender, in every segment, how much room is left. This is called **flow control**. It protects the receiver from being overrun. It is also the first of several limits on a sender's speed. Later units add a different limit that reacts to the network itself, so keep the two questions apart as you read.

You will learn three ideas:

1. The **advertised window**: how much buffer space the receiver has free.
2. **Zero window and window updates**: how a slow reader stalls a sender, and how it restarts.
3. **Window scaling**: why a 16-bit field is not the end of the story on long, fast paths.

---

### Entry Prediction

> [!question] Entry Prediction  
> A fast sender is uploading a large file to a receiver whose application reads incoming bytes slowly. The network between them is perfect: no loss, plenty of capacity. Which outcome do you predict?  
> **(a)** The sender keeps going at full speed and the receiver silently discards bytes it has no room for.  
> **(b)** The sender is slowed, down to a complete stop if necessary, until the application catches up.  
> **(c)** The connection is reset because the receiver cannot keep up.
>
> Commit to an answer, then open the check.
>
> > [!check]- Answer & Why  
> > **(b).** TCP promises reliable, in-order delivery, so it must not discard bytes just because the receiver is slow (ruling out a). Slowness is not an error condition (ruling out c). Instead, the receiver reports its free buffer space to the sender with every ACK. As the application falls behind, that number shrinks. When it reaches zero, the sender is not allowed to send new data. Nothing is lost, because the sender is simply waiting.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the in-tray

Picture a clerk with an in-tray that holds exactly 4 letters. A courier delivers letters. The clerk handles them one at a time, slowly. Each time the courier hands over a letter, the clerk calls out how many empty slots remain: "3 free", then "2 free", and so on. The courier is not allowed to hand over more letters than there are free slots. When the clerk says "0 free", the courier waits. When the clerk finishes a letter, a slot frees up, and the clerk calls out the new count.

Three things matter here:

- The count is about the **clerk's tray**, not about the road the courier drives on.
- The count is repeated with every acknowledgment, so the courier always has a recent number.
- A stopped courier needs a call that says "a slot is free again".

#### Representational: the same story in TCP bytes

In TCP, the tray is the receive buffer, the letters are bytes, and the clerk's call is the **window** field in the TCP header. The window is the number of bytes the receiver is currently willing to accept, starting from the byte named in the ACK number.

The sender's rule, stated with numbers: it may send bytes from the ACK number up to the **right edge**:

$$
\text{right edge} = \text{ACK} + \text{window}
$$

Bytes at or beyond the right edge are off limits for now.

(svg_diagram) The sender's view of the byte stream, with ACK = 3001 and window = 3000:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 175" role="img" aria-label="(svg_diagram) Sender's view of the byte stream: acknowledged bytes, bytes in flight, bytes still allowed, and bytes beyond the right edge">  
 <title>(svg_diagram) Sender's view of the byte stream with ACK = 3001 and window = 3000</title>  
 <g font-family="sans-serif" font-size="12" fill="currentColor" text-anchor="middle">  
 <text x="320" y="18" font-size="13">Window = 3000 bytes (advertised by the receiver)</text>  
 <path d="M160 28 L160 36 L520 36 L520 28" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <rect x="20" y="50" width="140" height="44" fill="`#4a9d5b`" fill-opacity="0.35" stroke="currentColor" />  
 <rect x="160" y="50" width="120" height="44" fill="`#d9a21b`" fill-opacity="0.45" stroke="currentColor" />  
 <rect x="280" y="50" width="240" height="44" fill="`#3b7dd8`" fill-opacity="0.35" stroke="currentColor" />  
 <rect x="520" y="50" width="100" height="44" fill="`#999999`" fill-opacity="0.35" stroke="currentColor" />  
 <text x="90" y="70">Acknowledged</text>  
 <text x="90" y="85">bytes 1-3000</text>  
 <text x="220" y="70">Sent, not yet</text>  
 <text x="220" y="85">ACKed: 3001-4000</text>  
 <text x="400" y="70">Allowed, not yet sent</text>  
 <text x="400" y="85">bytes 4001-6000</text>  
 <text x="570" y="70">Not allowed</text>  
 <text x="570" y="85">6001 and up</text>  
 <line x1="160" y1="94" x2="160" y2="118" stroke="currentColor" />  
 <line x1="520" y1="94" x2="520" y2="118" stroke="currentColor" />  
 <text x="160" y="134">ACK number = 3001</text>  
 <text x="520" y="134">Right edge = 3001 + 3000 = 6001</text>  
 <text x="320" y="162" font-size="11">Each new ACK can move the left side; each new window value can move the right edge.</text>  
 </g>  
</svg>

#### Worked Example 1: a slow reader stalls the sender

**Setup.** The receiver's buffer holds 4000 bytes. Segments carry 1000 bytes each. The application is busy and reads nothing for a while. In the SYN-ACK, the receiver advertised window 4000.

| Step | Event | Receiver's unread bytes | ACK / window sent back | Right edge |
| --- | --- | --- | --- | --- |
| 1 | Sender may use bytes 1 to 4000, so it sends four segments back to back | 0 | (SYN-ACK said window 4000) | 4001 |
| 2 | Segment with bytes 1-1000 arrives | 1000 | ACK 1001, window 3000 | 4001 |
| 3 | Bytes 1001-2000 arrive | 2000 | ACK 2001, window 2000 | 4001 |
| 4 | Bytes 2001-3000 arrive | 3000 | ACK 3001, window 1000 | 4001 |
| 5 | Bytes 3001-4000 arrive | 4000 | ACK 4001, **window 0** | 4001 |
| 6 | Application reads 2000 bytes | 2000 | ACK 4001, window 2000 (a **window update**) | 6001 |
| 7 | Sender sends 4001-5000 and 5001-6000 | 4000 again | ACK 6001, window 0 | 6001 |

**Why each step happens.**

- In steps 2 to 5, the ACK number rises by 1000 each time, because it names the next byte expected. The window falls by 1000 each time, because the buffer is filling and nobody is emptying it. The right edge stays fixed at 4001 because ACK + window is unchanged while the application reads nothing.
- In step 5, the sender may not send anything new. This is a **zero window**: the receiver is full.
- In step 6, the application finally reads. Free space exists again, so the receiver sends a **window update**: an ACK that repeats the same ACK number but a larger window. The right edge moves to 6001.

> [!question] Faded Example 1  
> Continue from step 7. The application then reads exactly 1000 bytes. Use the simplest rule: the receiver advertises all of its free space. What ACK number and window does the receiver send? Which bytes may the sender now transmit, and what is the new right edge?
>
> > [!check]- Answer & Why  
> > The ACK number stays **6001**, because no new bytes arrived and 6001 is still the next byte expected. Reading 1000 bytes frees 1000 bytes of the 4000-byte buffer, so the window is **1000**. The sender may send bytes **6001 to 7000** (one segment), and the right edge is 6001 + 1000 = **7001**. The window is a function of free buffer space, so reading is the only thing that grows it. Real receivers sometimes wait for a larger chunk to free up before announcing it, which avoids announcing tiny windows. This unit uses the simplest rule.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

1. **Data arrives** and is parked in the connection's buffer. The operating system holds it there until the application process asks for it with a read request across the system-call boundary (ch00.it06).
2. **Free space** = buffer capacity minus bytes parked and unread.
3. **Every outgoing segment** carries that free space in the 16-bit window field.
4. **The sender** keeps its unacknowledged bytes within ACK + window.
5. **If the application stops reading**, step 2 shrinks toward zero, and so does the sender's allowance.

The receiver's window therefore measures the receiver's remaining capacity. It does not measure the network.

#### Zero window and the lost update

When the window hits zero, the sender has stopped. Only a window update can restart it. A window update is a pure ACK, a segment with no data, and a pure ACK is not itself retransmitted. If that one ACK is lost, both sides wait forever: the sender waits for permission, and the receiver believes it already granted it.

TCP avoids this deadlock with **zero-window probes**. While the window is zero, the sender periodically sends a tiny probe segment. The receiver's reply carries its current window. If the window has reopened, the sender resumes. If not, it keeps probing at intervals.

#### Misconception 1: "The window tells the sender how congested the network is"

> [!question] Predict → Refute → Repair  
> **Predict.** A sender-receiver pair shares a perfectly idle path. The receiving application is slow and the buffer is nearly full. A second pair shares a heavily overloaded path, but its receiver reads instantly. Which pair advertises the *smaller* window?
>
> > [!check]- Answer & Why (Refute)  
> > The **first pair** advertises the small window, even though its network is idle. The second pair's receiver advertises a big window despite the overloaded path. The window field is computed from one quantity: free buffer space at the receiver. Router queues, link speed, and loss never enter that calculation. If the window really measured congestion, the first pair would show a large window.

**Repair.** Two separate questions govern how fast a sender may go. "Can the receiver hold more?" is answered by the window, and this unit covers it. "Can the network carry more?" needs separate machinery, which later units cover. Treat the window as an upper limit imposed by the receiver, not as a gauge of the path.

#### Misconception 2: "The 64 KB window limit cannot be exceeded"

> [!question] Predict → Refute → Repair  
> **Predict.** The window field is 16 bits wide. Compute the largest value it can hold, and decide whether a connection can ever have more bytes in flight than that.
>
> > [!check]- Answer & Why (Refute)  
> > A 16-bit field holds $2^{16} - 1 = 65{,}535$. Without any extension, that caps the window, and therefore the bytes in flight, at about 64 KB. But the TCP header can carry the **window scale** option (introduced in the header-options unit). When both sides include it in their SYN segments, each window value is multiplied by $2^{s}$, where $s$ is a shift count of at most 14. So the real limit is 65,535 × 2^14 = 1,073,725,440 bytes, roughly 1 GiB. The 64 KB ceiling holds only when scaling is not negotiated.

**Repair.** The 16-bit field is a *mantissa*, not the whole number:

$$
\text{effective window} = \text{field} \times 2^{s} = \text{field} \ll s
$$

This is a left shift by $s$ bits, the same shift operation you used on bit fields. Two details matter:

- The scale option is negotiated only in the SYN and SYN-ACK. If either side omits it, neither side scales.
- The receiver must actually have a buffer that large. A scaled field cannot promise space that does not exist.

---

### Why scaling exists: the throughput ceiling

The sender may have at most $W$ bytes unacknowledged. The ACK for the first byte of a burst takes one round-trip time, **RTT**, to come back. Here RTT is the time from sending a byte to receiving its acknowledgment, built from the propagation and other delays you met in ch01.it03. So at most $W$ bytes can be sent per RTT:

$$
\text{throughput} \le \frac{W}{\text{RTT}} \quad (W \text{ in bits})
$$

This is the bandwidth-delay product viewed from the sender's side. To keep a link completely busy, $W$ must be at least the bits in flight on that link.

#### Worked Example 2: a long, fast path with an unscaled window

**Setup.** The link is 1 Gbit/s, RTT is 100 ms, and the window is capped at 65,535 bytes because scaling was not negotiated.

1. **Convert the window to bits.** 65,535 × 8 = 524,280 bits.
2. **Apply the ceiling.** 524,280 bits ÷ 0.1 s = 5,242,800 bit/s ≈ **5.2 Mbit/s**.
3. **Compare to the link.** 5.2 Mbit/s ÷ 1000 Mbit/s ≈ **0.5%** utilization. The pipe is nearly empty. Nothing is broken. The sender is simply waiting for ACKs.
4. **Find the window needed.** Bits in flight = 1,000,000,000 × 0.1 = 100,000,000 bits = **12,500,000 bytes**.
5. **Find the shift.** 12,500,000 ÷ 65,535 ≈ 190.7. The smallest power of two at or above that is $2^8 = 256$, so $s = 8$. Check: 65,535 × 256 = 16,776,960 bytes, which is at least 12,500,000.

> [!question] Faded Example 2  
> A transcontinental path has RTT 40 ms and a 1 Gbit/s link. (a) What is the ceiling with an unscaled window of 65,535 bytes? (b) What window is needed to fill the link? (c) What is the smallest shift count that provides it?
>
> > [!check]- Answer & Why  
> > (a) 524,280 bits ÷ 0.04 s = 13,107,000 bit/s ≈ **13.1 Mbit/s**. (b) 1,000,000,000 × 0.04 = 40,000,000 bits = **5,000,000 bytes**. (c) 5,000,000 ÷ 65,535 ≈ 76.3, so the shift needs $2^7 = 128$, giving **s = 7**. Check: 65,535 × 128 = 8,388,480 bytes, which is at least 5,000,000. The ceiling is window ÷ RTT, so the shorter RTT raises the cap, but not by enough to fill a gigabit link without scaling.

---

### Contrasting Cases

| Case | Receiver | Path | What limits the sender | Window field shows |
| --- | --- | --- | --- | --- |
| **A. Local fast reader** | Reads instantly | RTT 0.5 ms, 1 Gbit/s | Unscaled ceiling = 524,280 ÷ 0.0005 ≈ 1.05 Gbit/s, above the link. The window is not the limit. | Large and steady |
| **B. Slow reader** | Application busy | Any path | Free buffer space reaches zero, so the sender stops and waits for an update. | Shrinks to **0**, then jumps up on updates |
| **C. Long fat path, no scaling** | Fast, idle | RTT 100 ms, 1 Gbit/s | Ceiling ≈ 5.2 Mbit/s, set by window ÷ RTT. | Steady at 65,535, which is full but too small |
| **Non-example: drops inside the network** | Fast, buffer mostly empty | A router's queue overflows | Not the receive window. The receiver's buffer is nearly empty and the window stays wide open. | Wide open |

**Reading the table.**

- Cases B and C both involve the window, for opposite reasons. In B, the *value* is changing because the receiver is full. In C, the value is large but the *maximum representable* value is too small for the path.
- Case A shows that the same 64 KB cap does not matter when RTT is tiny. The ceiling depends on RTT, not on the window alone.
- The non-example is the trap in Misconception 1. A wide-open window rules out a full receiver. It says nothing about network trouble, which needs different evidence.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Trace what happens, step by step, from the moment a receiving application stops calling read until the sender stops sending. Then describe how the sender is restarted. Name the field involved and the risk in the restart step.
>
> > [!check]- Answer & Why  
> > Arriving bytes fill the buffer, and free space falls because nothing empties it. Each ACK advertises the smaller free space in the window field. The right edge (ACK + window) stops advancing, and eventually the window is 0, so the sender may send nothing new. When the application reads again, space frees up, and the receiver sends a **window update**, an ACK with the same ACK number and a larger window. The risk is that this pure ACK can be lost and is not retransmitted, which would deadlock both sides. **Zero-window probes**, small segments the sender sends periodically while stalled, make the receiver restate its current window and break the deadlock.

> [!question] 2. Discrimination  
> Which of these symptoms are explained by the receive window?  
> **A.** A download on a 1 Gbit/s, 100 ms path crawls at about 5 Mbit/s, and the receiver is idle with a fast reader.  
> **B.** A transfer runs fast, then freezes at 0 bytes/s while the receiving program is busy doing something else.  
> **C.** Every ACK shows a window of about 65,535 bytes, yet a router along the path reports queue drops.
>
> > [!check]- Answer & Why  
> > **A** and **B**. In A, the unscaled window caps throughput at window ÷ RTT, about 5.2 Mbit/s. In B, the busy application has filled the buffer, so a zero window stalls the sender. **C** is not a receive-window problem: the window is wide open, so the receiver has room. Drops at a router are about the network's capacity, which is a different mechanism covered later.

> [!question] 3. Novel transfer  
> A server has a 1,000,000-byte receive buffer. The path RTT is 80 ms. (a) What is the maximum throughput if the window scale option is not negotiated? (b) What smallest shift count lets the server advertise its full buffer? (c) What is the maximum throughput with that shift?
>
> > [!check]- Answer & Why  
> > (a) 65,535 × 8 = 524,280 bits ÷ 0.08 s ≈ **6.55 Mbit/s**. (b) 1,000,000 ÷ 65,535 ≈ 15.3, so the smallest power of two at or above it is $2^4 = 16$, giving **s = 4**. Check: 65,535 × 16 = 1,048,560, which covers 1,000,000. (c) With the window at 1,000,000 bytes, 8,000,000 bits ÷ 0.08 s = **100 Mbit/s**. Scaling raised the ceiling more than fifteenfold, but only because the buffer really is that big. A larger shift would not help if the buffer stayed at 1,000,000 bytes.

> [!question] 4. Spiral link  
> (i) Using what you know about processes and the system-call boundary (ch00.it06), explain why a receiving process that is paused by the operating system for two seconds can shrink the window even when the network is perfect. (ii) Using bandwidth-delay product from ch01.it03, state in one sentence when the window is large enough to keep a link busy.
>
> > [!check]- Answer & Why  
> > (i) Arrived bytes wait in the connection's buffer until the process asks for them through a read system call. A paused process makes no such call, so nothing leaves the buffer, free space falls, and the advertised window shrinks. The network's quality is irrelevant, because the shrinking is driven by the application's pace. (ii) The window must be at least the **bandwidth-delay product**, the number of bits in flight on the path, or the sender runs out of permission to send before the first ACK returns and the link sits partly idle.

---

### Retention Anchors

**Lean primitives**

- Window = receiver's free buffer space, carried in every segment.
- Sender's right edge = ACK + window; it never sends at or past it.
- Zero window = receiver full; the sender stops new data.
- Window update = same ACK number, larger window, sent after the application reads.
- Throughput ≤ W ÷ RTT, with W in bits.
- Scaled window = field × 2^s, with s ≤ 14, negotiated only in the SYN exchange.

**Causal edges**

- Slow application → buffer fills → window shrinks → sender stalls.
- Application reads → space frees → window update → sender resumes.
- Lost window update → deadlock → zero-window probes break it.
- Long RTT × fast link → large bandwidth-delay product → 16-bit window too small → window scaling required.

**Refuted misconceptions**

- The window is *not* a congestion measure; it reports only the receiver's free space.
- 64 KB is *not* a hard limit; it applies only when scaling is not negotiated, and the real maximum is about 1 GiB.
