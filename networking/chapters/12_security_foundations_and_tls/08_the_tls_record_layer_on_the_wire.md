## The TLS record layer on the wire

### Advance Organizer

**Where this fits.** The last unit ended with both sides holding fresh keys from the TLS 1.3 handshake. This unit covers what happens to every byte after that. The bytes ride inside TCP, whose service is a byte stream with no message boundaries. Yet encryption and integrity checking must work on whole units. So TLS cuts its own stream into **records**.

**The problem it solves.** Two questions are left over from the handshake:

1. Where does each protected unit start and stop inside a stream that has no boundaries?
2. How does a receiver tell "the sender finished on purpose" from "the connection was cut short"?

**Three terms, pre-trained.**

- A **record** is TLS's unit of data: a 5-byte header followed by a body of bytes.
- An **alert** is a tiny TLS message that signals an error or a closing.
- **close_notify** is the alert meaning "I am done sending."

**Quick refreshers.**

- The handshake produced keys, and an AEAD cipher (encrypt plus authenticate, with a per-message nonce) uses them.
- TCP numbers bytes and delivers them in order, but `recv` returns whatever has arrived, not "one message."
- Framing means marking where one unit ends, using a delimiter, a fixed size, or a length prefix.

> [!question] Entry Prediction  
> A server application calls `send` once with 16,000 bytes of data. TLS (using AES-GCM, so a 16-byte authentication tag) wraps it. The TCP maximum segment size (MSS, the largest payload per segment) is 1,460 bytes. TLS may put up to 16,384 bytes of plaintext in one record, and this library uses the maximum.
>
> 1. How many TLS records are sent, and how many TCP segments?
> 2. When the first segment arrives, can the client already hand plaintext to its application?
> 3. Later the client sees a TCP FIN. What can it conclude about whether all 16,000 bytes arrived?
>
> > [!check]- Answer & Why
> >
> > 1. **One record, eleven segments.** The data fits under the 16,384-byte limit. Wrapping adds a 1-byte inner type and the 16-byte tag, so the body is 16,017 bytes. With the 5-byte header, the record is 16,022 bytes on the wire. TCP slices that by MSS: $10 \times 1460 + 1422 = 16022$.
> > 2. **No.** The tag at the very end covers the whole body. Releasing plaintext before the tag is verified would break the integrity promise.
> > 3. **Nothing about completeness.** A FIN only says the sender's TCP stopped sending. It does not say the sender intended to stop there. Whether it proves completeness depends on a TLS-level signal, covered below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: bytes from one TCP payload

Here is an 82-byte TCP payload from a capture taken after the handshake. Offsets are within the payload, and `..` means omitted bytes.

```
0x0000: 17 03 03 00 35 8e 51 c2 0b 7d 94 f0 3a 66 d1 29
  ..    (more ciphertext, continuing up to offset 0x0039)
0x003a: 17 03 03 00 13 c4 08 5e 77 1b a2 90 3d e6 4f 0c
0x004a: 9a 21 b8 d3 66 f5 07 e2
```

Both lines starting `17 03 03` look like headers, but a header is only a header if you arrived at it by counting.

#### Representational: the first header, field by field

| Offset | Width | Field | Value | Meaning |
| --- | --- | --- | --- | --- |
| 0 | 1 byte | content type | `0x17` = 23 | outer label: "application data" |
| 1–2 | 2 bytes | version | `0x0303` | fixed label; the real version was negotiated in the handshake |
| 3–4 | 2 bytes | length $L$ | `0x0035` = 53 | how many body bytes follow (big-endian) |
| 5–57 | $L$ bytes | protected body | ciphertext plus tag | unreadable without the key |

The next header starts at $0 + 5 + 53 = 58 = \texttt{0x3a}$, which is exactly where the second `17 03 03` sits. The second record has $L = \texttt{0x0013} = 19$ and ends at offset 81, the last byte of the payload.

The content types you will meet are:

- `0x14` change_cipher_spec (a compatibility leftover)
- `0x15` alert
- `0x16` handshake
- `0x17` application data

Once keys are active, TLS 1.3 labels nearly every record `0x17`. The true type travels as one byte inside the encrypted part, so an observer cannot see it.

#### Abstract: the invariant

$$
\text{next header offset} = \text{this header offset} + 5 + L, \qquad L \le 2^{14} + 256 = 16640
$$

Record boundaries come from length fields only. They are independent of TCP segment boundaries.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 200" role="img" aria-label="(svg_diagram) Record boundaries versus segment boundaries on one byte stream">  
<title>(svg_diagram) TCP segment boundaries versus TLS record boundaries on one byte stream</title>  
<text x="20" y="22" font-size="13" fill="currentColor">TCP segments (cut by MSS)</text>  
<rect x="20" y="30" width="180" height="40" fill="none" stroke="currentColor" />  
<rect x="200" y="30" width="180" height="40" fill="none" stroke="currentColor" />  
<rect x="380" y="30" width="180" height="40" fill="none" stroke="currentColor" />  
<rect x="560" y="30" width="140" height="40" fill="none" stroke="currentColor" />  
<text x="110" y="55" font-size="13" text-anchor="middle" fill="currentColor">S1</text>  
<text x="290" y="55" font-size="13" text-anchor="middle" fill="currentColor">S2</text>  
<text x="470" y="55" font-size="13" text-anchor="middle" fill="currentColor">S3</text>  
<text x="630" y="55" font-size="13" text-anchor="middle" fill="currentColor">S4</text>  
<line x1="200" y1="70" x2="200" y2="150" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="380" y1="70" x2="380" y2="150" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="560" y1="70" x2="560" y2="150" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="20" y="102" font-size="13" fill="currentColor">TLS records (cut by length fields; dark = 5-byte header)</text>  
<rect x="20" y="110" width="110" height="40" fill="none" stroke="currentColor" />  
<rect x="130" y="110" width="340" height="40" fill="none" stroke="currentColor" />  
<rect x="470" y="110" width="230" height="40" fill="none" stroke="currentColor" />  
<rect x="20" y="110" width="14" height="40" fill="currentColor" fill-opacity="0.4" />  
<rect x="130" y="110" width="14" height="40" fill="currentColor" fill-opacity="0.4" />  
<rect x="470" y="110" width="14" height="40" fill="currentColor" fill-opacity="0.4" />  
<text x="80" y="135" font-size="13" text-anchor="middle" fill="currentColor">R1</text>  
<text x="300" y="135" font-size="13" text-anchor="middle" fill="currentColor">R2</text>  
<text x="590" y="135" font-size="13" text-anchor="middle" fill="currentColor">R3</text>  
<text x="20" y="180" font-size="13" fill="currentColor">R2 starts inside S1, crosses all of S2, ends inside S3. S1 holds one whole record plus a start.</text>  
</svg>

### First-Principles Mechanism & Misconceptions

#### Why TLS needs its own framing

TCP gives TLS a byte stream, and `recv` may return 1 byte or 4,000. Three needs force TLS to build framing above it:

- **Whole-unit protection.** An AEAD tag authenticates one unit. The receiver must know exactly which bytes form that unit to check it.
- **Bounded memory.** The cap $L \le 16640$ means a receiver never buffers more than about 16 KiB before it can verify and release data. Without a cap, a sender could demand unbounded buffering.
- **No way to resynchronize.** A length prefix has no delimiter to hunt for. If one length is wrong, every later boundary is lost. So a bad header or bad tag is fatal, not skippable.

The third point differs from Ethernet. An Ethernet frame with a bad check sequence is silently discarded, because the sender can resend a later frame. A TLS record with a bad tag cannot be skipped, since TCP already delivered it in order and nothing can resend it.

Each record also uses a nonce built from a hidden per-direction counter. The counter is XORed into a fixed starting value and never sent. If an attacker deletes, duplicates, or reorders a middle record, the receiver's counter no longer matches. Every following tag then fails to verify.

#### The reader's state machine

```mermaid
stateDiagram-v2
  [*] --> NeedHeader
  NeedHeader --> NeedBody : 5 bytes arrived, read L
  NeedBody --> NeedBody : fewer than L bytes so far
  NeedBody --> CheckTag : L bytes arrived
  CheckTag --> NeedHeader : tag OK, data record, deliver plaintext
  CheckTag --> CleanClosed : tag OK, inner type is alert close_notify
  CheckTag --> Failed : tag wrong, send bad_record_mac
  NeedHeader --> Failed : L over 16640, send record_overflow
  NeedHeader --> Truncated : TCP FIN, no close_notify seen
  NeedBody --> Truncated : TCP FIN or RST mid-record
```

#### Worked example: one 16,017-byte body arriving in pieces

1. **Header parse.** Segment S1 carries 1,460 payload bytes. The first 5 are `17 03 03 3e 91`, so $L = \texttt{0x3e91} = 16017$. *Reason:* the length is big-endian (network byte order), so the high byte `3e` comes first.
2. **Count what is in hand.** S1 holds $1460 - 5 = 1455$ body bytes. The reader still needs $16017 - 1455 = 14562$ more. *Reason:* the state is `NeedBody`, and the remaining count is the only thing it tracks.
3. **Keep buffering.** Segments S2 to S10 each add 1,460 bytes. *Reason:* the tag is the last 16 bytes of the body, so nothing can be verified yet.
4. **Final segment.** S11 delivers the last 1,422 bytes, which completes the body. *Check:* $1455 + 9 \times 1460 + 1422 = 16017$. ✓
5. **Verify, then release.** The reader checks the tag over the header and body, decrypts, removes the inner type byte, and hands 16,000 bytes to the application. *Reason:* releasing earlier would let unverified bytes into the program.

> [!question] Faded Example  
> Segment $k$ ends with the bytes `17 03 03 00`. Segment $k+1$ begins `1a 7f 22 ...`. (a) What is $L$? (b) How many body bytes does the reader still need after `1a`? (c) How far after this record's first byte does the next header begin?
>
> > [!check]- Answer & Why  
> > (a) The header is `17 03 03 00 1a`, so $L = \texttt{0x001a} = 26$. A TCP segment boundary fell inside the 5-byte header, and the reader simply keeps waiting in `NeedHeader` until it has all 5 bytes. (b) The body starts at `7f`, so all 26 body bytes are still needed. `1a` was the last header byte. (c) $5 + 26 = 31$ bytes after the record's first byte.

#### Closing: alerts and close_notify

An **alert** body is 2 bytes: a level and a description. close_notify has description 0. Its value in these protections:

- It is encrypted and authenticated like any record, so only a key holder can produce it. Anyone on the path can fake a TCP FIN or RST, but not a valid close_notify.
- Each side sends one before closing its sending direction. Everything before it is therefore complete.
- In a capture with keys unavailable, it looks like a short `0x17` record. With a 16-byte tag and no padding, an alert is 2 + 1 + 16 = 19 body bytes, so length `0x0013` (24 bytes on the wire) near the end is a likely close_notify. [Inference: padding or a different cipher would change the size.]

Other alerts tell you which layer failed. `bad_record_mac` (20) means a tag failed, `record_overflow` (22) means $L > 16640$, and `unexpected_message` (10) means a record of the wrong kind. Before keys exist, alerts are readable, for example `15 03 03 00 02 02 0a` is a fatal unexpected_message.

> [!question] Misconception 1 — Predict  
> A coworker says: "One TCP segment is one TLS record, so if I count segments in the capture, I have counted records." What does this predict about the 16,022-byte record above, and where does it fail?
>
> > [!check]- Answer & Why  
> > **Refute.** It predicts 1 segment, but the record needs 11. It also fails the other way: S1 in the diagram holds one whole record plus the start of another, so counting segments undercounts records. TCP cuts by MSS and TLS cuts by length fields, so the two never coordinate.  
> > **Repair.** Count records by walking length fields from the first header. Segment boundaries are irrelevant to record boundaries, and a header can even be split across two segments.

> [!question] Misconception 2 — Predict  
> A client receives all of the server's bytes, then a TCP FIN with no preceding close_notify. A teammate says: "FIN means the response is complete." Name two ways the data could still be incomplete.
>
> > [!check]- Answer & Why  
> > **Refute.** FIN only says TCP's sending side stopped. It could come from the server process crashing (the kernel closes its descriptors and sends FIN), a middlebox ending an idle or unwanted connection, or an attacker on the path forging FIN. In each case the sender never finished its message.  
> > **Repair.** A complete, intentional end needs an authenticated close_notify before the FIN. A missing one makes the end *suspicious*, not proven bad: some applications know their message length and can verify completeness themselves. Treat missing close_notify as a prompt to verify, not a verdict.

### Contrasting Cases

| Case | Records | TCP segments | What the reader sees | Lesson |
| --- | --- | --- | --- | --- |
| A: small write, e.g. a 36-byte message | 1 record, 58 bytes | 1 | one header, one body, done | boundaries *can* line up, but only by luck |
| B: large write, 16,000 bytes | 1 record, 16,022 bytes | 11 | waits in `NeedBody` across ten segments | one record spans many segments |
| C: two small writes close together | 2 records, 58 + 24 bytes | 1 (the capture above) | two headers found by counting | many records can share one segment |
| Non-example: UDP datagram | n/a | n/a | each datagram arrives as a unit | boundary-preserving services need no length field. Assuming this for TCP+TLS is the mistake |

How a connection ends:

| Ending | Bytes before the end | What it means |
| --- | --- | --- |
| close_notify record, then FIN | all data, then a short record | intentional, complete close |
| FIN on a record boundary, no close_notify | complete records only | possibly truncated, so verify |
| FIN or RST mid-record | fewer than $5 + L$ bytes | definitely truncated or aborted |

At the socket, an orderly FIN shows up as `recv` returning 0, and a RST as an error such as `ECONNRESET`. The TLS library on top converts these into "clean close" or "error."

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> A reader has just parsed the header `17 03 03 01 00`. State $L$, how many bytes remain to be read, and why the reader cannot yet give any plaintext to the application even after reading 255 of them.
>
> > [!check]- Answer & Why  
> > $L = \texttt{0x0100} = 256$, so 256 body bytes follow the header. After 255 bytes the reader still lacks the last byte, which belongs to the 16-byte tag. Nothing is verified until the whole body, tag included, has arrived.

> [!question] Discrimination  
> A capture shows the last bytes of a connection: a full `0x17` record of 24 bytes on the wire, then a FIN from the server. A second connection ends with a full `0x17` record of 2,000 bytes, then a FIN. Which ending is more likely clean, and what test would settle the second?
>
> > [!check]- Answer & Why  
> > The first: a 24-byte record has a 19-byte body, which matches an alert with no padding, so it is a likely close_notify. The second ends on data with no sign of one. To settle it, compare what the server application says it sent against what the client received, and capture on both sides to see who originated the FIN.

> [!question] Novel transfer  
> A buggy peer sends a record starting `17 03 03 41 01`. Should the receiver wait to collect 16,641 body bytes? What should it do instead?
>
> > [!check]- Answer & Why  
> > $\texttt{0x4101} = 16641 > 16640 = 2^{14} + 256$, so the header alone is invalid. The receiver should not buffer anything: it sends a fatal `record_overflow` alert and closes. The size cap exists so a bad length cannot make the receiver wait on, or allocate for, an enormous body.

> [!question] Novel transfer  
> A client library reports "unexpected EOF" after downloading data, and the capture shows the server's FIN but no 24-byte record before it. Give two hypotheses and one discriminating test.
>
> > [!check]- Answer & Why  
> > (1) The server process crashed or exited without TLS shutdown, so its kernel closed the socket. (2) A middlebox or path element ended the connection, for example on an idle timeout. A discriminating test is to capture on both sides of the middlebox: if the FIN appears client-side but was never sent by the server, the middlebox made it.

> [!question] Spiral link — ch03.it01 (framing)  
> Compare Ethernet's way of delimiting a frame with TLS's way of delimiting a record, and explain why a bad check fails differently in each.
>
> > [!check]- Answer & Why  
> > Ethernet marks frame starts with a preamble and start delimiter and leaves a gap between frames, then protects each frame with a check sequence. TLS has only a length prefix because it rides a reliable, ordered stream. A bad Ethernet frame is silently discarded, since a later frame can still be found and resent. A bad TLS tag is fatal, because the bytes arrived in order, so the cause is tampering or lost sync, and without a delimiter the reader cannot find the next record.

### Retention Anchors

**Lean primitives**

- Record = 5-byte header (type 1, version 2, length 2, big-endian) + $L$ body bytes, $L \le 2^{14}+256$.
- The reader loop: read 5, parse $L$, read $L$, verify tag, deliver, repeat.
- close_notify = encrypted alert that means "I finished sending."

**Causal edges**

- TCP has no boundaries → TLS needs its own length prefix → records and segments are cut independently.
- A tag covers the whole body → plaintext is released only after the full record arrives.
- No delimiter → no resynchronization → header or tag errors are fatal.
- Hidden record counter in the nonce → middle deletions break tags → only a truncated tail can go unnoticed.
- FIN/RST can be forged or caused by crashes → authenticated close_notify is the proof of a deliberate, complete end.

**Refuted misconceptions**

- One segment ≠ one record: one record can span many segments, and one segment can hold several records.
- FIN ≠ proof of completeness: only close_notify before the FIN shows the sender finished on purpose.
