## Packets and store-and-forward switching

### Advance Organizer

**Where this fits.** In ch01.it01 you saw that a network is nodes joined by links, speaking an agreed protocol. In ch00.it05 you saw that a stream of bytes needs framing so a receiver knows where one message ends and the next begins. This unit asks what happens when a message must cross several links, and many conversations want the same links at once.

**The problem.** A link can carry only so many bits per second. A big message crosses several links, and other people's messages need those links too. How should the network divide up the work and the capacity?

**Three new ideas** (everything else in this unit uses what you already know):

1. **Packet** = header + payload
2. **Store-and-forward** at each hop
3. **Packet switching vs circuit switching** (shared vs reserved capacity)

**Words to pre-train:**

- A **router** is a node with several links whose job is to receive packets on one link and send them out on another.
- A **hop** is one link crossing, so a path of 3 links has 3 hops.
- A **buffer** is a block of memory holding bytes (you met these in ch00.it04).
- A **queue** is a waiting line of packets in a buffer.

**Teaching assumptions** (chosen for clean arithmetic, not measurements of any real network):

- Every link runs at 1 Mbit/s, which is $1{,}000{,}000$ bit/s.
- We use 1 KB = 1,000 bytes.
- We ignore the time signals take to travel along each wire. The next unit treats that properly.
- Our header layout is invented for this unit and is not the layout of any real protocol.

> [!question] Entry Prediction  
> Sender A must deliver a 3,000-byte file to receiver B. The path is A → router R1 → router R2 → B (3 links). A router must **receive an entire unit before sending any of it onward**. Predict:  
> (a) Would cutting the file into three 1,000-byte pieces and sending them one after another finish sooner than, later than, or at about the same time as sending the file as one lump?  
> (b) Must all three pieces take the same path to B?  
> Commit to both answers before reading on.

> [!check]- Answer & Why  
> (a) **Sooner.** With one lump, each router waits for all 3,000 bytes before passing anything on, so the three links work strictly one after another. With pieces, link 1 can start piece 2 while link 2 is still busy with piece 1, so the links work at the same time. We compute the numbers below: 40.8 ms vs 72.48 ms.  
> (b) **No.** Nothing in the design forces it, as the misconception section shows. If you predicted "same path", you were assuming something the design does not promise.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: mailing a manuscript

You must mail a 300-page manuscript. A single crate that size is awkward to handle. So you pack three boxes of 100 pages and write on each box's outside label:

- the destination
- "box 1 of 3" (its position)
- how many pages are inside

A sorting office reads only the **label** and never opens the box. It picks the truck toward the destination.

| Mail world | Network world |
| --- | --- |
| Box contents (pages) | **Payload** |
| Label on the outside | **Header** |
| Whole labeled box | **Packet** |
| Sorting office | **Router** |

The analogy has limits. Real boxes move on trucks in whole units, which happens to look like store-and-forward. It says nothing about shared link rate, which comes later.

#### Representational: a toy packet and a toy path

Remember "fixed header as named fields at fixed offsets and widths" and "length prefix" framing. Our toy header is exactly that: five 4-byte fields, then the payload. Below is the header of **piece 1** (the second piece, counting from 0) of message 42. Multi-byte integers use network byte order (big-endian).

| Offset | Width | Field | Bytes (hex) | Meaning |
| --- | --- | --- | --- | --- |
| 0 | 4 | destination | `00 00 00 07` | node number 7 (receiver B) |
| 4 | 4 | source | `00 00 00 03` | node number 3 (sender A) |
| 8 | 4 | message ID | `00 00 00 2A` | message 42 |
| 12 | 4 | sequence | `00 00 00 01` | piece number 1 (counting from 0) |
| 16 | 4 | payload length | `00 00 03 E8` | 1,000 bytes ($3 \times 256 + 232$) |
| 20 | 1,000 | payload | … | file bytes |

Header = 20 bytes, so one **packet = 1,020 bytes = 8,160 bits**.

```mermaid
flowchart LR
  A["Sender A"] -- "link 1" --> R1["Router R1"] -- "link 2" --> R2["Router R2"] -- "link 3" --> B["Receiver B"]
```

#### Abstract: the rules

1. **Packet = header + payload.** The header carries what the network needs to handle the packet by itself, and the payload is the sender's data. A router decides where to send a packet using **only its header**.
2. **Store-and-forward.** A router first receives **all** bits of a packet into a buffer, and only then starts sending it out. On each hop, the time to send is $T = \dfrac{\text{packet size}}{\text{link rate}}$.
3. **Pipelining.** For $n$ equal packets over $L$ equal-rate links with no waiting, the last packet arrives at $(n + L - 1)\,T$. The next section derives this.
4. **Sharing.** Packets from many conversations take turns on a link. Capacity is not reserved, so when packets arrive faster than the link can send them, the extras wait in a queue.

---

### Worked Example: the 3 KB file, step by step

**Step 1: split.** $3{,}000 \div 1{,}000 = 3$ payloads: pieces 0, 1, 2. *Why:* a smaller unit lets the next link start working earlier.

**Step 2: add headers.** Each piece gets a 20-byte header, giving $1{,}020$ bytes $= 8{,}160$ bits. *Why:* routers handle each packet independently, so each must carry its own destination and its own position number. A packet cannot rely on its neighbors for information.

**Step 3: time per hop.**

$$
T = \frac{8{,}160 \text{ bits}}{1{,}000{,}000 \text{ bit/s}} = 0.00816 \text{ s} = 8.16 \text{ ms}
$$

*Why:* this is delay = size / rate from earlier, applied to one packet on one link.

**Step 4: timeline.** Store-and-forward means a packet can use link $k+1$ only after it has fully crossed link $k$.

| Time window (ms) | Link 1 (A→R1) | Link 2 (R1→R2) | Link 3 (R2→B) |
| --- | --- | --- | --- |
| 0 – 8.16 | piece 0 | – | – |
| 8.16 – 16.32 | piece 1 | piece 0 | – |
| 16.32 – 24.48 | piece 2 | piece 1 | piece 0 |
| 24.48 – 32.64 | – | piece 2 | piece 1 |
| 32.64 – 40.80 | – | – | piece 2 |

**Step 5: read off the pattern.** Piece 0 needs $L = 3$ windows to arrive. Each later piece finishes one window after the previous one. That gives $(n + L - 1) = 3 + 3 - 1 = 5$ windows, and $5 \times 8.16 = 40.8$ ms.

**Step 6: compare with no splitting.** One lump is $3{,}000 + 20 = 3{,}020$ bytes $= 24{,}160$ bits, so $24.16$ ms per hop. Each router must receive all of it before sending, so the hops cannot overlap: $3 \times 24.16 = 72.48$ ms. Splitting sent *more* total bytes (three headers instead of one), yet it finished sooner because the links worked in parallel.

#### Faded Example: your turn

Same links (1 Mbit/s, 3 links) and a 20-byte header. The 3,000-byte file is now cut into **six** payloads of 500 bytes.

> [!question] Faded steps  
> (a) How many bits are in one packet?  
> (b) What is $T$ for one packet on one link?  
> (c) How many $T$ windows until the last packet is fully received by B, and what is that in ms?

> [!check]- Answer & Why  
> (a) $500 + 20 = 520$ bytes, and $520 \times 8 = 4{,}160$ bits.  
> (b) $T = 4{,}160 / 1{,}000{,}000 = 4.16$ ms.  
> (c) $n = 6$, $L = 3$, so $6 + 3 - 1 = 8$ windows, and $8 \times 4.16 = 33.28$ ms.  
> *Why:* smaller packets make each window shorter, and the "ramp-up" of $L - 1$ windows costs less time. This beats the 40.8 ms from three pieces. The price is six headers (120 bytes) instead of three (60 bytes).

---

### First-Principles Mechanism & Misconceptions

#### What one router does

```mermaid
flowchart TD
  A["Bits of one packet arrive on an incoming link"] --> B["Store: all bits copied into a buffer in the router's memory"]
  B --> C["Read the destination field from the header"]
  C --> D["Look up which outgoing link leads toward that destination"]
  D --> E{"Is that outgoing link busy sending another packet?"}
  E -- "yes" --> F["Wait in a queue (a waiting line in memory)"]
  F --> E
  E -- "no" --> G["Forward: send all bits out on that link"]
```

Nothing in this procedure refers to earlier or later packets. The router keeps no list of "conversations in progress". It reads a header and acts. That independence is the root of both misconceptions below.

**Boundary conditions:**

- **Why store first?** A damaged packet can be detected only after all of it has arrived, for example by a check value computed over the whole packet. Storing lets the router drop a damaged packet instead of spending link time forwarding it. Some devices use "cut-through" instead and start sending once the header has arrived. They trade that safety for speed, and we study store-and-forward as the baseline.
- **Splitting too finely backfires.** A 1-byte payload with a 20-byte header is $20/21 \approx 95\%$ header. More packets means more header bytes, so there is a trade-off.

#### Misconception 1: "All packets of a message follow one path and arrive in order"

> [!question] Predict  
> True or false: if A sends pieces 0, 1, 2 in that order, the network guarantees they travel the same path and arrive at B in the order 0, 1, 2.

> [!check]- Answer & Why (Refute → Repair)  
> **False as a guarantee.**  
> **Refute.** Each router forwards each packet independently using only its header. Suppose R1 has two links leading toward B and updates its lookup table between pieces 0 and 1. Piece 1 then takes a different path, and if that path is shorter or emptier, it can arrive first. Even on a single path, a damaged or dropped packet that is sent again arrives after later ones.  
> **Repair.** In practice, consecutive packets often do share a path. The error is believing it is *promised*. The contract is only that the network tries to deliver each packet, with no promise about path, order, or delivery. This is why our header carries a **sequence** field: it lets the receiver put the pieces back in order. Who does that reordering is a later unit.

#### Misconception 2: "The network reserves capacity for each conversation"

Setup: a 1 Mbit/s link, ten users. Each user sends at 500 kbit/s while active and is active 10% of the time (average 50 kbit/s). Assume users act independently, which is a simplification.

> [!question] Predict  
> (a) If the network **reserved** 500 kbit/s per user, how many users could share the link?  
> (b) If packets simply **take turns**, what is the link's average utilization with all ten users?  
> (c) What goes wrong when three users are active at once?

> [!check]- Answer & Why (Refute → Repair)  
> (a) $1{,}000 / 500 = 2$ users. The reserved capacity sits idle 90% of the time.  
> (b) $10 \times 50 = 500$ kbit/s on average, so $500/1{,}000 = 50\%$ utilization.  
> (c) Three active users offer $1{,}500$ kbit/s to a link that sends $1{,}000$ kbit/s. The excess $500$ kbit/s accumulates in a queue: in 10 ms that is $500{,}000 \times 0.01 = 5{,}000$ bits $= 625$ bytes. Buffers are finite, so a full queue forces packets to be dropped.  
> **Refute.** Nothing in the router procedure above sets aside space for a conversation.  
> **Repair.** Reserving capacity is a real design, **circuit switching**, used by traditional telephone calls. Packet switching shares one pool of capacity. The gain is that many conversations fit. The cost is waiting and loss when bursts coincide. How long the waiting takes is the next unit's subject.

---

### Contrasting Cases

|  | **Case A:** one 3 KB message, 3 hops | **Case B:** two conversations on one link | **Non-example:** reserved circuit |
| --- | --- | --- | --- |
| Unit sent | Three packets, each with its own header | Packets from X and Y, each with its own header | A continuous stream in a reserved slice, with no per-piece header |
| Who decides where each unit goes? | Each router, from the header | Each router, from the header | Fixed when the call is set up |
| Capacity | Shared with others | Interleaved, e.g. X0, Y0, X1, Y1 | Reserved, even when idle |
| If demand exceeds capacity | Packets wait or are dropped | Packets wait or are dropped | New call refused up front |
| Same path guaranteed? | No | No | Yes, by design |

**What varies:** message size, number of senders, number of hops.  
**What stays invariant:** in the two packet cases, the header alone drives forwarding, and the packet is fully stored at each hop. The non-example breaks both: there is no header, and capacity is reserved.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Without looking back, list in order what a router does with an arriving packet, and name the part of the packet it reads to choose the outgoing link.

> [!check]- Answer & Why  
> It receives all bits into a buffer (store), reads the destination field in the header, looks up the outgoing link, waits in a queue if that link is busy, then sends all bits out (forward). It reads **only the header**. *Why:* the router keeps no per-conversation memory, so the header must carry everything needed to forward.

> [!question] Discrimination  
> Label each statement **packet switching**, **circuit switching**, or **both/neither**:  
> (i) A new conversation can be refused at the start because capacity is fully reserved.  
> (ii) Pieces of two conversations alternate on one link.  
> (iii) Every sent packet is guaranteed to be delivered.  
> (iv) Pieces of one message can arrive out of order.

> [!check]- Answer & Why  
> (i) Circuit switching: reservation is what creates refusal. (ii) Packet switching: units are tagged, so they can be interleaved. (iii) Neither, and in particular **not** packet switching: a full queue drops packets. (iv) Packet switching: independent forwarding allows different paths and waits.

> [!question] Novel transfer  
> A 2,000-byte file is cut into 500-byte payloads with a 20-byte header. The path has 3 links of 1 Mbit/s each. (a) How long until the last packet fully arrives? (b) How long would one unsplit lump (2,000 + 20 bytes) take?

> [!check]- Answer & Why  
> (a) $n = 4$ packets of 520 bytes $= 4{,}160$ bits, so $T = 4.16$ ms. Time $= (4 + 3 - 1) \times 4.16 = 6 \times 4.16 = 24.96$ ms.  
> (b) $2{,}020 \times 8 = 16{,}160$ bits $= 16.16$ ms per hop, and $3 \times 16.16 = 48.48$ ms.  
> *Why:* the lump cannot overlap hops, while the split version pipelines them.

> [!question] Spiral link (ch00.it04)  
> A router's buffer holds one of our toy packets starting at address `0x3000`. (a) At what address does the destination field begin? (b) The sequence field? (c) The payload? (d) Write the four bytes of a payload length of 1,000 in network byte order.

> [!check]- Answer & Why  
> (a) `0x3000` (offset 0). (b) `0x300C` (offset 12). (c) `0x3014` (offset 20, since $20 = \text{0x14}$). (d) `00 00 03 E8`.  
> *Why:* a fixed header means fields sit at fixed offsets from the buffer start, and the router can read the destination without parsing anything else. The length field is the length-prefix framing idea from ch00.it05: it tells the receiver where the payload ends.

---

### Retention Anchors

**Primitives**

- Packet = header + payload; the header is read by the router, the payload is not.
- Store-and-forward: the whole packet is received before it is forwarded.
- Packet switching shares capacity; circuit switching reserves it.

**Causal edges**

- Independent forwarding from the header alone → different packets can take different paths or arrive out of order.
- Store at each hop + splitting into packets → hops overlap, finishing in $(n + L - 1)\,T$ instead of $L \times$ (whole-message time).
- No reservation + bursts that coincide → arrivals exceed the link rate → a queue forms, then drops if the buffer fills.
- Smaller packets → shorter $T$ but a larger header share.

**Refuted misconceptions**

- ❌ "All packets of a message take one path and arrive in order." The design does not promise it.
- ❌ "The network reserves capacity for each conversation." That is circuit switching, not packet switching.
