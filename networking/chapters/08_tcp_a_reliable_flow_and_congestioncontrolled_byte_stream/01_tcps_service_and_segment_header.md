## TCP's service and segment header

### Advance Organizer

**Where you are.** Chapter 7 gave you the ideas for reliable delivery over an unreliable channel: acknowledgments, timeouts, sequence numbers, and sliding windows. UDP, by contrast, gave you almost nothing beyond ports and a checksum. TCP (Transmission Control Protocol, IP protocol number 6) is the protocol that applies those ideas so that programs don't have to.

**Quick refreshers.**

- *Sliding windows (ch07.it04):* a sender may have several unacknowledged pieces in flight, and the receiver's feedback decides what gets resent.
- *UDP (ch07.it02):* an 8-byte header (ports, length, checksum) in front of one message, with each datagram delivered whole or not at all.
- *Byte order (ch00.it03):* multi-byte numbers on the wire are big-endian ("network byte order").

**The problem this unit solves.** An application wants to say "here are some bytes, get them there intact and in order." IP can lose, duplicate, and reorder packets. This unit defines two things:

1. **The service** TCP promises to the program above it.
2. **The segment header**, the fixed-position fields TCP adds to each chunk of data. A *segment* is TCP's name for one header plus the chunk of data it carries.

Today you will learn to read the header, not to run the protocol. How the fields behave (connection setup, counting, windows, loss recovery) is the work of the next several units. When a field's behavior is not explained here, that is deliberate.

> [!question] Entry Prediction  
> A program calls `send()` three times, each with 100 bytes. Nothing is lost on the network. The receiving program then calls `recv()` with a 1000-byte buffer. Commit to a prediction: which outcomes are possible for what `recv()` returns?  
> (a) always exactly 100 bytes, three times  
> (b) 300 bytes at once, or some other split, but always the same 300 bytes in the same order  
> (c) the three 100-byte pieces in any order

> [!check]- Answer & Why  
> **(b).** TCP delivers a *stream*: the same bytes in the same order. It does not remember where each `send()` ended. The receiver may get 300 bytes in one `recv()`, or 100 then 200, or 37 then 263. Option (a) is what UDP would do, since it keeps datagram boundaries. Option (c) is ruled out because ordering is part of TCP's promise. The mechanism is below.

### Concrete-to-Abstract Model

**Concrete case: a garden hose, not a mailbox.** Mailing three letters delivers three separate envelopes. Pouring three cups of water into a hose delivers water at the other end, and nobody can tell where one cup ended. TCP is the hose. Your three 100-byte writes become 300 bytes in one sequence, and TCP cuts that sequence into segments however it finds convenient.

**Structural picture.**

```mermaid
flowchart LR
  W1["write 100 B"] --> S["Sender stream: 300 bytes in order"]
  W2["write 100 B"] --> S
  W3["write 100 B"] --> S
  S -->|"TCP cuts wherever it likes"| G1["segment A: 140 B"]
  S --> G2["segment B: 160 B"]
  G1 --> R["Receiver stream: same 300 bytes, same order"]
  G2 --> R
  R --> RD1["read returns 220 B"]
  R --> RD2["read returns 80 B"]
```

The write boundaries on the left, the segment boundaries in the middle, and the read boundaries on the right are three unrelated sets of cut points. Only the byte sequence is preserved end to end.

**Invariant 1, the service contract.**

| TCP promises | TCP does not promise |
| --- | --- |
| Bytes arrive **in order** | Message boundaries |
| No byte is missing or duplicated, or you get an error instead | Delivery within any time bound |
| The sender is slowed if the receiver or the network cannot keep up (**flow control** and **congestion control**; details later) | Confidentiality or protection against an attacker |

**Spiral link (ch00.it05).** Text-as-bytes needed *framing*: a delimiter such as CRLF, or a length prefix, so a reader could tell where one message ended. TCP gives you no boundaries, so every protocol on top of it must supply its own. HTTP does this with CRLF line endings and a `Content-Length` header, which is a length prefix.

**Invariant 2, the header.** Every segment starts with a header laid out at fixed offsets, with all multi-byte fields in network byte order. Each row below is 32 bits wide, as in the figure.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-labelledby="tcphdr" font-family="sans-serif" font-size="12">  
<title id="tcphdr">TCP segment header layout, rows of 32 bits (svg_diagram)</title>  
<text x="40" y="20" fill="currentColor">bit 0</text>  
<text x="320" y="20" fill="currentColor" text-anchor="middle">16</text>  
<text x="600" y="20" fill="currentColor" text-anchor="end">31</text>  
<text x="34" y="54" fill="currentColor" text-anchor="end">byte 0</text>  
<text x="34" y="94" fill="currentColor" text-anchor="end">4</text>  
<text x="34" y="134" fill="currentColor" text-anchor="end">8</text>  
<text x="34" y="174" fill="currentColor" text-anchor="end">12</text>  
<text x="34" y="214" fill="currentColor" text-anchor="end">16</text>  
<text x="34" y="254" fill="currentColor" text-anchor="end">20</text>  
<rect x="40" y="30" width="280" height="40" fill="none" stroke="currentColor" />  
<text x="180" y="55" fill="currentColor" text-anchor="middle">Source port (2 B)</text>  
<rect x="320" y="30" width="280" height="40" fill="none" stroke="currentColor" />  
<text x="460" y="55" fill="currentColor" text-anchor="middle">Destination port (2 B)</text>  
<rect x="40" y="70" width="560" height="40" fill="none" stroke="currentColor" />  
<text x="320" y="95" fill="currentColor" text-anchor="middle">Sequence number (4 B)</text>  
<rect x="40" y="110" width="560" height="40" fill="none" stroke="currentColor" />  
<text x="320" y="135" fill="currentColor" text-anchor="middle">Acknowledgment number (4 B)</text>  
<rect x="40" y="150" width="70" height="40" fill="none" stroke="currentColor" />  
<text x="75" y="175" fill="currentColor" text-anchor="middle">Offset</text>  
<rect x="110" y="150" width="70" height="40" fill="none" stroke="currentColor" />  
<text x="145" y="175" fill="currentColor" text-anchor="middle">Rsv+NS</text>  
<rect x="180" y="150" width="140" height="40" fill="none" stroke="currentColor" />  
<text x="250" y="175" fill="currentColor" text-anchor="middle">Flags (8 bits)</text>  
<rect x="320" y="150" width="280" height="40" fill="none" stroke="currentColor" />  
<text x="460" y="175" fill="currentColor" text-anchor="middle">Window (2 B)</text>  
<rect x="40" y="190" width="280" height="40" fill="none" stroke="currentColor" />  
<text x="180" y="215" fill="currentColor" text-anchor="middle">Checksum (2 B)</text>  
<rect x="320" y="190" width="280" height="40" fill="none" stroke="currentColor" />  
<text x="460" y="215" fill="currentColor" text-anchor="middle">Urgent pointer (2 B)</text>  
<rect x="40" y="230" width="560" height="40" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="320" y="255" fill="currentColor" text-anchor="middle">Options: 0 to 40 bytes, whole 4-byte words</text>  
<rect x="40" y="270" width="560" height="40" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="320" y="295" fill="currentColor" text-anchor="middle">Payload: the stream bytes carried (length not stored in TCP)</text>  
</svg>

### Reading the Fields

The first 20 bytes are always present. The table gives each field's offset, width, and role. "Later" means the field's behavior is deferred to a later unit.

| Offset | Field | Size | What you need today |
| --- | --- | --- | --- |
| 0 | Source port | 2 B | The sender's process, as in UDP |
| 2 | Destination port | 2 B | The receiving service, as in UDP |
| 4 | Sequence number | 4 B | A 32-bit label placing this segment's data in the stream; rules later |
| 8 | Acknowledgment number | 4 B | A 32-bit feedback value going the other way; rules later |
| 12 (high 4 bits) | Data offset | 4 bits | Header length in **4-byte words** |
| 12 (low 4 bits) + 13 | Reserved, NS, and 8 flag bits | 12 bits | One-bit switches |
| 14 | Window | 2 B | A 16-bit size value from the sender of this segment; meaning later |
| 16 | Checksum | 2 B | Same one's-complement method as UDP, but **mandatory**, covering the pseudo-header (IP addresses), TCP header, and data |
| 18 | Urgent pointer | 2 B | Rarely used; read it, ignore it |

**Data offset sets the header length.** Because the options are variable-length, a reader needs to know where the payload starts:

$$
\text{header bytes} = 4 \times \text{data offset}
$$

The minimum offset is 5, which gives 20 bytes. The maximum is 15, which gives 60 bytes, so options fill at most 40 bytes. Extract it with a shift: `byte12 >> 4`.

**TCP stores no payload length.** The receiver calculates it from IP:

$$
\text{payload} = (\text{IP total length}) - (\text{IP header bytes}) - (\text{TCP header bytes})
$$

**Flag bits (byte 13).** Test each with an AND mask. Their behaviors come in later units, so today you only need to *recognize which are set*.

| Bit value | Name | Bit value | Name |
| --- | --- | --- | --- |
| `0x80` | CWR | `0x08` | PSH |
| `0x40` | ECE | `0x04` | RST |
| `0x20` | URG | `0x02` | SYN |
| `0x10` | ACK | `0x01` | FIN |

NS is a ninth flag bit, the lowest bit of byte 12, and it is rarely used.

**Options.** After byte 20 come **options**: optional extra fields that endpoints use to announce or enable features. Each option is one of two shapes:

- **Single-byte:** kind `1` (NOP, "no operation") is padding that keeps later fields word-aligned, and kind `0` marks the end of the options.
- **Kind, length, value:** one byte of *kind*, one byte of *length* (counting the kind and length bytes themselves), then the value.

| Kind | Length | Name | Recognize it as |
| --- | --- | --- | --- |
| 2 | 4 | MSS (maximum segment size) | A size limit for chunks of stream data; 2-byte value |
| 3 | 3 | Window scale | A 1-byte shift count that reinterprets the window field; why comes later |
| 4 | 2 | SACK permitted | A bare flag announcing that selective reporting is understood; no value |
| 8 | 10 | Timestamps | Two 4-byte clock readings |

### Worked → Faded Practice + Misconception Repair

**Worked example.** A capture shows this 32-byte segment start, in hex. Parse it.

```
01 BB D2 F4 00 01 E2 40 00 01 86 A0 80 10 FA F0
3A 7C 00 00 01 01 08 0A 0A 1B 2C 3D 0A 1B 2C 00
```

| Step | Bytes | Calculation and reason |
| --- | --- | --- |
| 1. Source port | `01 BB` | $1\times256 + 187 = 443$. A well-known port, so this sender is probably a server. |
| 2. Destination port | `D2 F4` | $210\times256 + 244 = 54004$. A high ephemeral port, so this is the client's process. |
| 3. Sequence number | `00 01 E2 40` | Big-endian, so read left to right: $0x0001E240 = 123456$. |
| 4. Acknowledgment number | `00 01 86 A0` | $0x000186A0 = 100000$. |
| 5. Offset and flags | `80 10` | Byte 12 is `0x80`, and `0x80 >> 4 = 8`, so the header is $8\times4 = 32$ bytes. That leaves 12 option bytes (bytes 20 to 31). Byte 13 is `0x10`, and `0x10 AND 0x10` is nonzero, so only the **ACK** bit is set. |
| 6. Window | `FA F0` | $0xFAF0 = 64240$. |
| 7. Checksum, urgent | `3A 7C`, `00 00` | Checksum `0x3A7C` (we do not verify it here). Urgent pointer is 0. |
| 8. Options | `01 01 08 0A …` | Two NOPs (kind 1, one byte each), then kind 8, length 10: timestamps. That is $2 + 10 = 12$ bytes, matching step 5. |
| 9. Payload start | byte 32 | If the IP total length were 1500 with a 20-byte IP header, the payload is $1500-20-32 = 1448$ bytes. |

The **cross-check** is the key habit. The offset says 12 option bytes, and the options you actually decoded add up to 12. If those two disagree, you have misparsed.

> [!question] Faded Step  
> Parse this 40-byte header start. Report: both ports, the header length in bytes, which flag bits are set, and each option you can identify.
>
> 
>
```
E1 A4 00 50 3B 9A CA 00 00 00 00 64 A0 18 FF FF
9D 2E 00 00 02 04 05 B4 04 02 08 0A 00 00 03 E8
00 00 00 00 01 03 03 07
```
>
> (Which segments carry which options is a later topic. Only practice the parsing.)

> [!check]- Answer & Why
>
> - **Ports:** `E1 A4` = $225\times256+164 = 57764$ (source, ephemeral); `00 50` = 80 (destination, the well-known web port).
> - **Header length:** byte 12 = `0xA0`, and `0xA0 >> 4 = 10`, so $10 \times 4 = 40$ bytes. That leaves 20 option bytes.
> - **Flags:** byte 13 = `0x18` = `0x10 + 0x08`, so the **ACK** and **PSH** bits are set. Each bit is tested separately because several can be on at once.
> - **Options:** `02 04 05 B4` is MSS with value $0x05B4 = 1460$ (4 bytes). `04 02` is SACK permitted (2 bytes). `08 0A` plus 8 value bytes is timestamps (10 bytes). `01` is a NOP used for alignment (1 byte). `03 03 07` is window scale with shift count 7 (3 bytes).
> - **Cross-check:** $4+2+10+1+3 = 20$ bytes, which matches the offset-implied 20 bytes. The NOP exists so the 3-byte window-scale option ends exactly on a 4-byte word boundary.

**Misconception repair.**

**Misconception 1: "One `send()` equals one `recv()`."**

- **Why it feels true:** on a quiet local network with small messages, the segments often happen to match your writes, so tests pass.
- **Why it fails:** TCP's contract is a byte sequence. Segment cuts depend on sizes and timing that your program does not control. Any `recv()` can return part of a message, several messages, or part of two.
- **The fix is the spiral concept:** frame your own messages. Use a length prefix (read 4 bytes, then exactly that many more) or a delimiter (read until CRLF), looping on `recv()` until you have a full frame.

**Misconception 2: "TCP guarantees delivery within a time bound."**

- **What TCP actually promises:** if bytes arrive, they arrive in order and intact. Otherwise you eventually get an error. There is no clause saying *by when*.
- **Why:** reliability is built from retrying, and a retry cannot make a dead cable deliver. During a loss burst, the stream simply stalls.
- **The fix:** applications that need deadlines (a payment call, a health check) must set their own timeouts above TCP.

**Related boundary: TCP is not secure.** The checksum catches accidental corruption, not tampering. Payload and header travel readable. Confidentiality and authentication come from TLS, a layer above, which you reach later in this book.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> A chat app calls `send()` once per message and does no framing on the receiving side: each `recv()` is treated as one chat message. It works perfectly on `localhost`. Over the internet, users sometimes see two messages glued together, or half a message followed by the rest. Explain the cause in terms of TCP's service, and give the fix.

> [!check]- Answer & Why  
> TCP delivers an ordered byte stream with **no message boundaries**. The sender's `send()` calls are not recorded anywhere in the protocol. On localhost the segments tend to match the writes, so the bug stays hidden. Over a real path, TCP may merge bytes from several sends into one segment, or split one send across segments, and a `recv()` returns whatever is available. No bytes are lost or reordered. Only the cut points differ from what the app assumed. The fix is application-level framing: prefix each message with its length (or end it with a delimiter) and have the receiver loop on `recv()` until it has one whole frame.

> [!question] Exit Check 2: Novel application  
> You capture a segment whose TCP header begins:  
> `1F 90 A8 3C 00 00 0F A0 00 00 07 D0 50 18 10 00 BE EF 00 00`  
> The IP header has IHL = 5 and total length = 1500.  
> (a) What are the ports, sequence number, and acknowledgment number?  
> (b) What is the header length, and are options present?  
> (c) Which flag bits are set?  
> (d) How many payload bytes does it carry?  
> (e) Can you tell from this header where the application's message ends? Why or why not?

> [!check]- Answer & Why  
> (a) Source `1F 90` = 8080; destination `A8 3C` = 43068 (so the sender is likely the server). Sequence number `0x00000FA0` = 4000; acknowledgment number `0x000007D0` = 2000.  
> (b) Byte 12 = `0x50`, and `0x50 >> 4 = 5`, so the header is $5\times4 = 20$ bytes. Offset 5 is the minimum, so **no options** are present.  
> (c) Byte 13 = `0x18` = `0x10 + 0x08`, so ACK and PSH are set.  
> (d) IHL 5 means a 20-byte IP header, so the payload is $1500 - 20 - 20 = 1460$ bytes. TCP has no length field of its own, so this had to come from IP.  
> (e) **No.** Nothing in the header marks an application message boundary. It only describes this segment's slice of the stream. Boundaries live in the application protocol (length prefix or delimiter), inside the payload bytes themselves.

### Retention Anchors

**Core primitives**

- TCP offers an **ordered, reliable byte stream** with flow and congestion control. It does **not** offer message boundaries, time bounds, or security.
- A **segment** is a TCP header followed by a chunk of stream bytes. The cut points are TCP's choice.
- The header has a fixed 20-byte core: ports (2+2), sequence (4), acknowledgment (4), offset plus flags (2), window (2), checksum (2), urgent pointer (2). All multi-byte fields are big-endian.
- **Options** are kind-length-value entries (MSS 2, window scale 3, SACK permitted 4, timestamps 8), with kind 1 as padding and kind 0 as end of list.

**Causal edges**

- Options are variable-length, so the header needs a **data offset** field. Header bytes = $4\times$ offset, and the payload starts at that byte.
- The stream has no boundaries, so applications must frame their own messages. This is the same framing problem as in ch00.it05.
- TCP stores no payload length, so the payload size is $\text{IP total length} - \text{IP header} - \text{TCP header}$.
- Reliability works by retrying, so delivery has no guaranteed time bound. Applications that need deadlines add their own timeouts.

**Boundary conditions**

- Offset ranges from 5 to 15, giving a header of 20 to 60 bytes and at most 40 option bytes.
- Several flag bits can be set at once, so test each bit with its own mask.
- Parsing cross-check: the option bytes you decode must add up to exactly $4\times\text{offset}-20$.
- What the sequence number, acknowledgment number, flag bits, window, and each option *do* is deferred to ch08.it02 onward. Connection setup, the three-way handshake, is next.
