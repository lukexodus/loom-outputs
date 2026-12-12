## Data transfer: sequence and acknowledgment arithmetic

### Advance Organizer

**Goal.** Given a TCP transcript with blanks, you will fill in the sequence number, ACK number and data length of each segment. You will also predict the ACK a receiver sends next. A **segment** is one TCP header plus the data it carries.

**Prerequisite refreshers.**

- **Three-way handshake:** SYN, SYN-ACK and ACK establish each side's initial sequence number (ISN), and each SYN uses up one sequence number.
- **Units:** all data lengths here are in bytes (8 bits each), not bits.

**Use this procedure when** you read a packet capture and need to know which bytes arrived, which are missing, and what each side is still waiting for.

> [!question] Entry Prediction  
> A sends three segments of 100 data bytes each. The first byte of the first segment is number 1001. The second segment is lost, and the first and third arrive. What ACK number does B send after the third arrives: 2, 1100, 1101 or 1301?

> [!check]- Answer & Why  
> **1101.** B has bytes 1001 through 1100 with no holes, so the next byte it needs is 1101.
>
> - **2** counts packets, but TCP numbers bytes.
> - **1100** names the last byte received, but the ACK names the next byte expected.
> - **1301** would claim that everything through 1300 arrived, although 1101 through 1200 are missing.

### Conceptual Why + Worked Example

#### Why number bytes?

TCP delivers a **byte stream**, with no message boundaries. A sender that resends data may also cut the bytes into different-sized pieces. A packet number would then stop meaning anything fixed, while "byte 1101" always names the same byte.

Each direction has its own independent numbering. Every segment can carry two numbers:

| Field | Meaning | Describes |
| --- | --- | --- |
| **seq** | Number of the first data byte in this segment | My outgoing stream |
| **ack** | Number of the next byte I expect from you | Your stream |

#### The arithmetic

First find the data length from the IP and TCP headers:

$$
\text{len} = \text{IP total length} - \text{IP header length} - \text{TCP header length}
$$

Then find where the sender's next segment starts:

$$
\text{next seq} = (\text{seq} + \text{len} + \text{SYN}) \bmod 2^{32}
$$

Here SYN is 1 if the SYN flag is set and 0 otherwise. A segment carrying only an ACK has len 0, so it does not advance seq.

#### Where the numbers sit in the bytes

Both numbers are 4-byte, big-endian (network byte order) fields. These are the first 14 bytes of a TCP header:

```text
offset  0-1    2-3    4-7         8-11        12-13
bytes   c000   0050   000003e9    00001389    5018
field   sport  dport  seq         ack         header length + flags
value   49152  80     1001        5001        20 bytes, ACK + PSH
```

#### Cutting data into segments

The **maximum segment size (MSS)** is a limit on the data in one segment. Each side announces in its SYN the MSS it is willing to receive. The sending TCP cuts the stream to fit, also respecting the path's size limit.

With a 1500-byte MTU, IPv4 and no options, the MSS is $1500 - 20 - 20 = 1460$. TCP options take space from the data. For example, 12 bytes of timestamp options leave 1448 data bytes.

The **PSH** (push) flag is usually set on the last segment of a batch of data the application handed to TCP. It asks the receiver to pass the data up promptly. It uses no sequence number and does **not** mark a reliable message boundary.

#### Worked example: a request and a response

Client A uses ISN 1000 and server B uses ISN 5000. A sends a 200-byte request, and B returns 3000 bytes. Assume MSS 1460 and no options on data segments.

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Server B
    A->>B: SYN seq=1000
    B->>A: SYN-ACK seq=5000 ack=1001
    A->>B: ACK seq=1001 ack=5001
    A->>B: PSH seq=1001 ack=5001 len=200
    B->>A: S1 seq=5001 ack=1201 len=1460
    B->>A: S2 seq=6461 ack=1201 len=1460
    A->>B: ACK seq=1201 ack=7921
    B->>A: S3 PSH seq=7921 ack=1201 len=80
    A->>B: ACK seq=1201 ack=8001
```

| Step | Calculation | Why |
| --- | --- | --- |
| SYN-ACK | ack = 1000 + 1 = 1001 | A's SYN used number 1000 |
| Handshake ACK | ack = 5000 + 1 = 5001 | B's SYN used number 5000 |
| Request | seq = 1001 | The bare ACK before it used no numbers |
| S1 | ack = 1001 + 200 = 1201 | B has the whole request. The ACK rides along with data (**piggybacking**) |
| S2 | seq = 5001 + 1460 = 6461 | S2 starts right after S1 |
| S3 | len = 3000 − 2 × 1460 = 80 | The remainder goes last, with PSH |
| A's first ACK | 6461 + 1460 = 7921 | One ACK covers S1 and S2 |
| A's final ACK | 7921 + 80 = 8001 | Sent after a short delay |

In the capture tool `tcpdump`, the request looks like this (with `-S`, which shows the actual numbers instead of numbers counted from the ISN):

```text
Flags [P.], seq 1001:1201, ack 5001, length 200
```

`P` means PSH and `.` means ACK. In `1001:1201`, the second number is **one past** the last byte.

#### Cumulative and delayed ACKs

A **cumulative ACK** says "I have every byte before this number." You met this idea in Go-Back-N. If A's ACK 7921 were lost but ACK 8001 arrived, B would lose no information, because 8001 covers everything 7921 did.

A **delayed ACK** means the receiver waits briefly before acknowledging. This allows one ACK to cover more data, or to ride on outgoing data. The standard requires the wait to be under 0.5 s. In a stream of full-sized segments, it recommends an ACK at least every second segment.

Delay is not appropriate when something is unusual. TCP receivers also normally hold data that arrives early, as in selective repeat, while still sending cumulative ACKs.

```mermaid
flowchart TD
    S["Data segment arrives. R is the next byte expected"] --> O{"Does it contain any byte numbered R or later?"}
    O -- No --> D["Old duplicate: discard it and send ACK R now"]
    O -- Yes --> G{"Does it start after R?"}
    G -- Yes --> H["Gap: hold the data and send ACK R now"]
    G -- No --> N["Advance R past all bytes now contiguous"]
    N --> F{"Did it fill all or part of a gap?"}
    F -- Yes --> I["Send ACK R now"]
    F -- No --> L["ACK may be delayed"]
```

#### Same example, with S2 arriving late

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img">  
<title>(svg_diagram) Receiver byte line with a gap</title>  
<rect x="0" y="0" width="640" height="170" fill="`#ffffff`" />  
<text x="20" y="25" font-size="14" fill="`#111111`">(svg_diagram) A's received bytes after S1 and S3 (not to scale)</text>  
<rect x="20" y="45" width="250" height="44" fill="`#bfe3c0`" stroke="`#111111`" />  
<text x="145" y="72" font-size="13" text-anchor="middle" fill="`#111111`">5001–6460 received</text>  
<rect x="270" y="45" width="210" height="44" fill="`#ffffff`" stroke="`#111111`" stroke-dasharray="6 4" />  
<text x="375" y="72" font-size="13" text-anchor="middle" fill="`#111111`">6461–7920 missing</text>  
<rect x="480" y="45" width="140" height="44" fill="`#f6dfa4`" stroke="`#111111`" />  
<text x="550" y="72" font-size="13" text-anchor="middle" fill="`#111111`">7921–8000 held</text>  
<line x1="270" y1="130" x2="270" y2="98" stroke="`#111111`" stroke-width="2" />  
<polygon points="270,91 264,103 276,103" fill="`#111111`" />  
<text x="270" y="150" font-size="13" text-anchor="middle" fill="`#111111`">ACK = 6461, the first missing byte</text>  
</svg>

| Arrival at A | ACK sent | Why |
| --- | --- | --- |
| S1 | (delayed) | In order, nothing unusual yet |
| S3 | 6461, now | Gap. This also acknowledges S1 |
| S2 | 8001, now | Gap filled, so R jumps past the held S3 |
| Another copy of S2 | 8001, now | Old data. Repeating the ACK tells B where A stands |

### Faded Example

B sends 5000 bytes starting at seq 40001, with 1000 data bytes per segment. They arrive at A in the order **S1, S2, S4, S5, S3, S4 again**. A starts by expecting 40001.

> [!question] Fill the blanks  
> Number of segments: ____. PSH is expected on: ____.
>
| Arrival | seq | len | ACK sent |
| --- | --- | --- | --- |
| S1 | 40001 | 1000 | (delayed) |
| S2 | 41001 | 1000 | 42001 |
| S4 | ____ | 1000 | ____ |
| S5 | ____ | 1000 | ____ |
| S3 | ____ | 1000 | ____ |
| S4 again | ____ | 1000 | ____ |

> [!check]- Answer & Why  
> There are **5** segments, with PSH expected on **S5**, the last of the batch.
>
| Arrival | seq | ACK sent | Why |
| --- | --- | --- | --- |
| S4 | 43001 | 42001 | S3 is missing. S4 is held |
| S5 | 44001 | 42001 | The same gap remains, so the same ACK repeats (a **duplicate ACK**) |
| S3 | 42001 | 45001 | It fills the gap, and held S4 and S5 now count |
| S4 again | 43001 | 45001 | All its bytes are old. The ACK never moves backward at the receiver |

### Boundary Conditions & Failure Modes

| Situation | What can mislead you | What to do |
| --- | --- | --- |
| **Wraparound** | seq 4294967000 with len 1000 is followed by 704, which looks smaller | Add modulo $2^{32}$. "Later" is judged around the circle, not by plain size |
| **Relative numbering** | Capture tools often show numbers starting near 0 or 1 | Check whether values are relative or actual before comparing captures |
| **Segmentation offload** | A capture on the sending host may show one segment far larger than the MSS, because the network card does the cutting later | Capture on the wire or at another point. Receiving hosts can also merge segments before capture |
| **Partial overlap** | A resent segment may contain both old and new bytes | Keep the new bytes and ACK past the contiguous end |
| **ACK timing** | Real systems vary in when they delay | Predict the ACK **number** firmly and its **timing** cautiously |
| **PSH** | One send by the application may look like one segment | Never use segments or PSH to find message boundaries. Use delimiters or length prefixes |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Client ISN is 7999 and server ISN is 2999. After the handshake, the client sends one request packet: IP total length 352, IP header 20 bytes, TCP header 32 bytes. The server replies with 3000 bytes, at most 1448 per segment.
>
> 1. Give seq, ack and len for the request.
> 2. Give seq, ack and len for each response segment.
> 3. The client receives response segments 1, 3, then 2. What ACK numbers does it send?

> [!check]- Answer & Why
>
> 1. seq **8000**, ack **3000**, len $352 - 20 - 32 = $ **300**. Each SYN used one number, so both streams start at ISN + 1.
> 2. All have ack **8300**, because the server has bytes 8000 through 8299.
>
| Segment | seq | len |
| --- | --- | --- |
| 1 | 3000 | 1448 |
| 2 | 4448 | 1448 |
| 3 | 5896 | 104 |
>
> 3. Segment 1's ACK may be delayed. Segment 3 reveals a gap, so **4448** is sent at once. Segment 2 fills it, so **6000** is sent at once ($5896 + 104$).

> [!question] Transfer: a new case  
> A receiver expects byte 4294966296. These segments arrive in order:
>
> - X: seq 4294966296, len 1000
> - Z: seq 1000, len 500
> - W: seq 0, len 1500 (resent data, cut differently from the original)
>
> What is the ACK number after each? Can the receiving application conclude that the sender made three sends?

> [!check]- Answer & Why
>
> - **After X: 0** (possibly delayed). $4294966296 + 1000 = 2^{32}$, which wraps to 0.
> - **After Z: 0**, sent at once. Bytes 0 through 999 are missing, so Z is held.
> - **After W: 1500**, sent at once. W covers bytes 0 through 1499, filling the gap and overlapping Z. The overlapping bytes are delivered only once.
>
> **No.** Segment count and sizes reveal nothing reliable about the application's sends. TCP can split, combine and re-cut the stream.

### Retention Anchors

**Decision triggers**

- Blank **len**: subtract both header lengths from the IP total length.
- Blank **seq**: take the previous seq + len in the same direction, adding 1 for a SYN.
- Blank **ack**: find the first missing byte of the opposite stream.
- Gap, gap filled, or old data: expect an immediate ACK.

**Invariants**

- seq and ack count **bytes**, modulo $2^{32}$.
- ACK $N$ means every byte before $N$ has arrived.
- A bare ACK advances no sequence number.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Segment 3 means seq 3" | seq is a byte position |
| "ACK 1100 means 1100 is the next one sent back as received" | ACK 1100 means byte 1099 is the last in the unbroken run, and 1100 is still needed |
| "A later segment arrived, so the ACK advances" | It cannot advance past a gap |
| "PSH ends a message" | It is only a delivery hint |
