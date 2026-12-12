## Framing: turning a bit stream into frames

### Advance Organizer

Chapter 2 showed how a sender turns bits into a signal and how a receiver samples that signal back into bits. Chapter 0 showed that a run of bytes has no built-in boundaries, so something must mark where one message ends, such as a delimiter, a length prefix, or a fixed size. This unit solves that problem on a real wire. The receiver has a continuous trickle of bits and needs to find *messages* in it.

Three terms to pre-train:

- **Link:** one direct connection between two neighboring devices, such as a cable from your laptop to a switch.
- **Frame:** the unit the link layer sends over one link. It is a small header, then the payload, then a few bytes after the payload (a *trailer*). The next units open the header and trailer up. For now they are just "link overhead".
- **Payload:** the bytes the frame is carrying on behalf of the layer above.

This unit introduces three ideas:

1. How a receiver finds where a frame starts and ends.
2. Why frames have a minimum and a maximum size.
3. Why a frame lives on exactly one link, while a packet travels end to end.

> [!question] Entry Prediction  
> A cable carries a nonstop signal that sits idle between messages. A message can begin at any instant. In one sentence, say how the receiver could find the exact bit where a message begins. Also say why it cannot just start reading the instant it detects any signal. (Hint: recall clock recovery from chapter 2.)

> [!check]- Answer & Why  
> The sender first transmits a known, repetitive pattern, then a distinct "data starts here" marker. The receiver's sampling clock is not aligned with the sender's at the instant a signal appears. It needs a few signal transitions to lock on, so the first bits it samples cannot be trusted. A pattern of alternating 1s and 0s gives it many transitions. A marker that breaks the pattern then tells it exactly where trustworthy data begins.

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario: a walkie-talkie.** A radio operator says "ready, ready, ready, ready... begin:" then reads the message, then falls silent. The listener half-hears the first "ready", has the rhythm by the third, and hears "begin" as the exact starting point. Silence tells the listener the message is over. The next speaker also waits a moment before keying the radio, so everyone is ready.

| Walkie-talkie | Ethernet wire |
| --- | --- |
| "ready, ready, ready..." | **Preamble:** 7 bytes (56 bits) of alternating 1s and 0s |
| "begin:" | **Start frame delimiter (SFD):** 1 byte, 8 bits, whose last two bits break the alternation |
| the message | **Frame** |
| silence | return to idle, or a special end symbol, depending on the cable type |
| polite pause before the next speaker | **Inter-frame gap:** at least 96 bit times of quiet |

A **bit time** is how long one bit occupies the wire, which is $1/\text{rate}$. At 100 Mbit/s, one bit time is $10\ \text{ns}$. So the 96-bit-time gap is $96 \times 10\ \text{ns} = 0.96\ \mu\text{s}$.

**Representational view.** Time runs left to right.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 215" width="100%" role="img" aria-label="(svg_diagram) One transmission on the wire">  
 <title>(svg_diagram) One transmission on the wire, left to right in time</title>  
 <g font-family="sans-serif" font-size="12" fill="currentColor">  
 <rect x="10" y="70" width="70" height="50" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
 <text x="45" y="92" text-anchor="middle">Idle</text>  
 <text x="45" y="108" text-anchor="middle" font-size="10">(no frame)</text>  
 <rect x="80" y="70" width="150" height="50" fill="currentColor" fill-opacity="0.10" stroke="currentColor" />  
 <text x="155" y="92" text-anchor="middle">Preamble</text>  
 <text x="155" y="108" text-anchor="middle" font-size="11">56 bits: 1010…10</text>  
 <rect x="230" y="70" width="60" height="50" fill="currentColor" fill-opacity="0.22" stroke="currentColor" />  
 <text x="260" y="92" text-anchor="middle">SFD</text>  
 <text x="260" y="108" text-anchor="middle" font-size="11">8 bits: …11</text>  
 <rect x="290" y="70" width="260" height="50" fill="currentColor" fill-opacity="0.05" stroke="currentColor" stroke-width="2" />  
 <text x="420" y="92" text-anchor="middle">Frame</text>  
 <text x="420" y="108" text-anchor="middle" font-size="11">64 to 1518 bytes</text>  
 <rect x="550" y="70" width="110" height="50" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
 <text x="605" y="92" text-anchor="middle">Inter-frame gap</text>  
 <text x="605" y="108" text-anchor="middle" font-size="11">≥ 96 bit times idle</text>  
 <rect x="660" y="70" width="50" height="50" fill="currentColor" fill-opacity="0.10" stroke="currentColor" />  
 <text x="685" y="92" text-anchor="middle" font-size="11">Next</text>  
 <text x="685" y="108" text-anchor="middle" font-size="10">preamble…</text>  
 <text x="155" y="60" text-anchor="middle">①</text>  
 <text x="260" y="60" text-anchor="middle">②</text>  
 <text x="420" y="60" text-anchor="middle">③</text>  
 <text x="605" y="60" text-anchor="middle">④</text>  
 <line x1="80" y1="130" x2="290" y2="130" stroke="currentColor" />  
 <text x="185" y="146" text-anchor="middle" font-size="11">not counted in the frame size</text>  
 <line x1="290" y1="130" x2="550" y2="130" stroke="currentColor" stroke-width="2" />  
 <text x="420" y="146" text-anchor="middle" font-size="11">counted: this is "the frame"</text>  
 <text x="10" y="168" font-size="11">① Alternating bits give the receiver transitions to lock its clock onto.</text>  
 <text x="10" y="184" font-size="11">② The last two bits break the alternation: data begins right after this bit.</text>  
 <text x="10" y="200" font-size="11">③ The frame ends when the signal returns to idle or an end symbol arrives. ④ The sender stays quiet before the next frame.</text>  
 </g>  
</svg>

**Abstract invariant.** A link-layer receiver is a small state machine:

| State | Event | Next state | Why |
| --- | --- | --- | --- |
| IDLE | signal appears | SYNC | something is arriving, but the clock is not trustworthy yet |
| SYNC | SFD pattern seen | IN_FRAME | the exact first data bit is now known |
| IN_FRAME | end-of-frame signal | IDLE | frame complete, bytes are handed up |

This answers the escaping problem from chapter 0. While in IN_FRAME, the receiver is not hunting for the SFD pattern, so data that happens to look like the SFD cannot confuse it. The end of the frame comes from the signal itself (idle or an end symbol), not from a byte value inside the data. No escaping is needed.

#### Worked Example: wire time for the biggest frame

**Goal:** How long does one maximum-size frame occupy a 100 Mbit/s link, counting everything the wire must carry?

1. **Count bytes.** Preamble and SFD are $7 + 1 = 8$ bytes. The maximum frame is 1518 bytes. The gap is 12 bytes of quiet ($96 \div 8$). The next frame cannot begin until the gap has passed, so the gap is part of this frame's cost. Total: $8 + 1518 + 12 = 1538$ bytes.
2. **Convert to bits** (rates are in bit/s): $1538 \times 8 = 12{,}304$ bits.
3. **Apply delay = size / rate:** $12{,}304 \div 100{,}000{,}000 = 0.00012304\ \text{s} = 123.04\ \mu\text{s}$.
4. **Efficiency.** Only 1500 of those bytes are payload, so $1500 \div 1538 \approx 97.5\%$ of the link time carries useful data.

> [!question] Faded Example 1  
> Now the *minimum* frame at 100 Mbit/s. Step 1 is done for you: $8 + 64 + 12 = 84$ bytes. Do steps 2 to 4. For step 4, the minimum frame carries 46 bytes of payload.

> [!check]- Answer & Why  
> Bits: $84 \times 8 = 672$. Time: $672 \div 10^8 = 6.72\ \mu\text{s}$. Payload share: $46 \div 84 \approx 54.8\%$. Small frames waste more link time because the fixed costs (preamble, SFD, gap, link overhead) are paid regardless of how little data rides along.

> [!question] Faded Example 2  
> At 1 Gbit/s ($10^9$ bit/s), how many minimum-size frames per second can one sender push, back to back, with the gap between them? Set up the division yourself.

> [!check]- Answer & Why  
> Each minimum frame costs 672 bits on the wire (from Example 1). Frames per second $= 10^9 \div 672 \approx 1{,}488{,}095$, about 1.49 million. This is the link's ceiling for tiny frames. Rates are defined in bit/s, so dividing the rate by the bits per frame gives frames per second.

### First-Principles Mechanism & Misconceptions

**Why each piece exists**, from cause to effect:

- The receiver's clock is not aligned at first, so a **preamble** gives it transitions to lock on.
- Locking tells it *rhythm* but not *position*, so the **SFD** marks the exact first data bit.
- The receiver needs to know where the frame ends and to be ready for the next one, so the sender leaves an **inter-frame gap** [Inference: this recovery time is the gap's main purpose].

**Why a maximum of 1500 payload bytes.** A larger limit would let one sender occupy a link longer before anyone else's frame gets a turn, which is queuing delay for everyone else. It would also mean more work to redo when something goes wrong, and bigger buffers in every device. [Inference] The exact number 1500 is a historical engineering compromise, not a law of physics. Some links can be configured with larger limits, but 1500 is the standard default.

**Why a minimum of 64 bytes.** This is a fixed rule of the Ethernet standard: no frame on the wire may be shorter than 64 bytes. At 10 Mbit/s, 64 bytes is $512 \div 10^7 = 51.2\ \mu\text{s}$ of transmission time. The reason for choosing that length comes from how the original shared cable worked. That reason is covered in a later unit, so treat 64 as a given for now. The practical consequence is **padding**. If a message is too short, the sender adds filler bytes to reach the minimum.

**The overhead arithmetic.** The link header and trailer add 18 bytes (14 in front, 4 behind). The minimum payload is therefore $64 - 18 = 46$ bytes, and the maximum frame is $1500 + 18 = 1518$ bytes. The preamble, SFD, and gap are never counted in the 64 or 1518.

**MTU** (maximum transmission unit) is the largest *payload* one frame may carry on a link: 1500 bytes for standard Ethernet.

**Misconception 1**

> [!question] Predict  
> Your laptop sends a web request to a server across the internet. The path is laptop → home router → several other routers → server. Does the server's network card receive the same frame your laptop transmitted, byte for byte?

> [!check]- Refute & Repair  
> **Refute:** No. The first router's network card receives the frame, strips the link header and trailer (decapsulation), and reads the packet inside. It decides where to send it next and wraps the packet in a brand-new frame for the next link. That link may even be a different technology, such as Wi-Fi on one hop and fiber on the next. This is the "what changes per hop" idea from chapter 1: the link header is rebuilt every hop, and the TTL ticks down.  
> **Repair:** A *frame* is created and destroyed on one link. A *packet* has network scope: its addresses and payload ride through every hop inside a succession of different frames.

**Misconception 2**

> [!question] Predict  
> A link has MTU 1500. What is the largest *frame* that can appear on it, and what is the largest number of bytes that can appear in total on the wire for one transmission?

> [!check]- Refute & Repair  
> **Refute:** MTU is not the frame size. The frame can be up to 1518 bytes, because MTU counts only the payload. Counting preamble and SFD, the wire carries up to 1526 bytes for one transmission, and 1538 with the gap's time reserved.  
> **Repair:** Ask *what is being counted*. MTU counts payload. Frame size counts header + payload + trailer. Wire time also counts preamble, SFD, and gap.

### Contrasting Cases

| Case | Payload | + 18 overhead | Padding needed | Frame size | Verdict |
| --- | --- | --- | --- | --- | --- |
| A: tiny message | 20 B | 38 B | $64 - 38 = 26$ B | 64 B | Legal, padded |
| B: exact threshold | 46 B | 64 B | 0 | 64 B | Legal |
| C: full-size | 1500 B | 1518 B | 0 | 1518 B | Legal |
| **Non-example** | 1600 B | 1618 B | not applicable | 1618 B | **Not allowed** |

The non-example cannot be sent as one frame on a standard link, because the 1600-byte payload exceeds the 1500-byte MTU. It is never sent as an oversized frame. The layer above must hand the link smaller pieces.

**Frame vs packet across a path:**

|  | Link 1 (laptop → router) | Link 2 (router → router) | Link 3 (router → server) |
| --- | --- | --- | --- |
| Frame | frame F1, built by laptop | frame F2, built by router 1 | frame F3, built by router 2 |
| Packet inside | same packet, same addresses | same packet (TTL lowered by 1) | same packet (TTL lowered again) |
| Lifetime | one link | one link | one link |

Three different frames carry one packet.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Name the job of each of the preamble, the SFD, and the inter-frame gap. Say how a receiver learns that a frame has ended.

> [!check]- Answer & Why  
> The preamble gives the receiver transitions to lock its clock. The SFD marks the exact first data bit. The gap gives quiet time between frames so the receiver can finish and get ready. The end of the frame is signalled by the physical layer (return to idle or a special end symbol), not by a byte inside the data. That is why no escaping is needed while IN_FRAME.

> [!question] 2. Discrimination  
> On a standard link, which of these frames are legal? (i) 30 bytes in total. (ii) 1500-byte payload, 1518 bytes in total. (iii) 1501-byte payload, 1519 bytes in total.

> [!check]- Answer & Why  
> Only (ii) is legal. (i) is under the 64-byte minimum, so a sender pads instead of sending 30. (iii) exceeds the 1500-byte payload limit (MTU). The common mistake is to apply 1500 to the whole frame.

> [!question] 3. Novel transfer  
> A packet capture on a laptop shows a frame of 1514 bytes. Is the link breaking the 1500-byte limit? Explain, using what the capture point can see.

> [!check]- Answer & Why  
> No. $1514 = 1500 + 14$, which is the payload plus the 14-byte link header. Capture tools typically do not show the 4 trailing bytes, because the network card commonly strips them before the capture software sees the frame [Inference: this depends on card and driver]. Neither the preamble nor the SFD is shown either. The payload is still within the 1500-byte MTU.

> [!question] 4. Spiral link (ch01.it04: layering and encapsulation)  
> Explain MTU as a contract between the network layer and the link layer. What does the network layer have to do because of it?

> [!check]- Answer & Why  
> Encapsulation puts the network layer's packet inside a frame as its payload. The link layer promises to carry up to MTU payload bytes per frame, and makes no promise beyond that. The network layer must hand it packets no larger than that limit. This is a leaky abstraction: the layer above has to know a number from the layer below. The network-layer chapters cover how packets are kept within it.

### Retention Anchors

- **Delimiting:** preamble (clock lock) → SFD (exact start) → frame → idle/end signal → gap (≥ 96 bit times).
- **Receiver as state machine:** IDLE → SYNC → IN_FRAME → IDLE. No escaping is needed inside the frame.
- **Sizes:** the minimum frame is 64 B (padding fills the gap), the maximum is 1518 B, and the MTU is 1500 B of payload only. Overhead is 18 B. Preamble, SFD, and gap are not part of the frame size.
- **Wire time:** (8 + frame + 12) bytes × 8 ÷ rate, which gives 123.04 µs for the maximum frame at 100 Mbit/s.
- **Frame vs packet:** a frame lives for one link and is rebuilt at each hop. A packet has network scope and travels end to end.
- **Refuted:** "the frame arrives unchanged at the destination" and "MTU is the max frame size."
