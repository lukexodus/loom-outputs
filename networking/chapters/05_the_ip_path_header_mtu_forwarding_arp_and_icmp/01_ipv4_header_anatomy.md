## IPv4 header anatomy

### Advance Organizer

**Where this sits.** You already know that an Ethernet frame carries a destination MAC, a source MAC, and an **EtherType** (a 2-byte label naming what the frame holds). When EtherType is `0x0800`, the bytes after the Ethernet header are an IPv4 packet. This unit opens that packet.

**Three refreshers you need:**

- An IPv4 address is a 32-bit number, written as four **octets** (8-bit bytes) such as `192.168.0.104`.
- An Ethernet frame is a fixed header followed by a variable-length payload.
- Memory is a row of numbered bytes, and a header is a set of named fields at fixed **offsets** (distance in bytes from the start of the buffer).

**The problem.** A receiver is handed a raw run of bytes. Before it can do anything, it must answer three questions from the first few bytes alone:

1. Where does the IP header end and the payload begin?
2. How long is the whole IP packet?
3. Which program should receive the payload?

The IPv4 header exists to answer exactly these, plus who sent the packet and who it is for.

> [!question] Entry Prediction  
> An IPv4 header has to say how long it is. Suppose its length were always exactly 20 bytes. What could a receiver *not* do if a sender ever wanted to add extra optional information to the header? Commit to a guess before opening the answer.

> [!check]- Answer & Why  
> It could not find the payload reliably. If the header can grow, the receiver cannot simply skip 20 bytes. It needs a field that states the actual header length, or it would read optional bytes as if they were payload. IPv4 solves this with a 4-bit field called **IHL** (Internet Header Length), which you will decode in a moment. A fixed 20 bytes would be simpler, but then no optional extras could ever be added.

### Concrete-to-Abstract Model

#### Concrete: one real header as hex

Here are the first 20 bytes of an IPv4 packet, shown as a **hex dump** (each byte written as two hexadecimal digits). The bytes are numbered from offset 0:

```
offset:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
bytes:  45 00 00 3c 1c 46 40 00 40 06 b1 e6 c0 a8 00 68 5d b8 d8 22
```

#### Representational: the layout table

Every IPv4 header begins with this same 20-byte layout. The last column says whether we use the field now.

| Offset | Size | Field | Meaning | This unit? |
| --- | --- | --- | --- | --- |
| 0 | high 4 bits | **Version** | always 4 for IPv4 | yes |
| 0 | low 4 bits | **IHL** | header length in 4-byte units | yes |
| 1 | 1 byte | traffic-priority byte | marks how urgently to treat the packet | skip |
| 2–3 | 2 bytes | **Total length** | header + payload, in bytes | yes |
| 4–7 | 4 bytes | three packed fields (including a 3-bit and a 13-bit field, in bytes 6–7) | decoded in a later unit | skip |
| 8 | 1 byte | TTL | next unit | skip |
| 9 | 1 byte | **Protocol** | which handler gets the payload | yes |
| 10–11 | 2 bytes | header checksum | next unit | skip |
| 12–15 | 4 bytes | **Source address** | sender | yes |
| 16–19 | 4 bytes | **Destination address** | intended receiver | yes |
| 20 onward | 0 to 40 bytes | **Options** | present only if IHL is greater than 5 | yes |

Two fields sit in a single byte, offset 0. Half a byte (4 bits) is called a **nibble**. Version is the high nibble and IHL is the low nibble.

#### Abstract: three rules that hold for every IPv4 packet

$$
\text{header length} = \text{IHL} \times 4 \text{ bytes}
$$

$$
\text{payload starts at offset } \text{IHL} \times 4, \qquad \text{payload length} = \text{total length} - \text{IHL} \times 4
$$

The third rule is that the **protocol** byte at offset 9 picks the handler. A **demultiplexer** is a lookup that sends one shared stream to one of several receivers. The protocol byte does for IP what EtherType does for Ethernet:

| Protocol value | Handler |
| --- | --- |
| 1 | ICMP |
| 6 | TCP |
| 17 | UDP |

```mermaid
flowchart TD
  A["Ethernet frame<br/>EtherType 0x0800"] --> B["IPv4 header<br/>offset 0: version + IHL"]
  B --> C["payload starts at<br/>IHL x 4"]
  B --> D["offset 9:<br/>protocol"]
  D -->|1| E["ICMP handler"]
  D -->|6| F["TCP handler"]
  D -->|17| G["UDP handler"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: decode the header above

Each step has a reason, so you can repeat it on any header.

1. **Split byte 0, which is `0x45`.**
   - Version is the high nibble. Shifting right by 4 drops the low nibble: `0x45 >> 4 = 0x4 = 4`. That is IPv4.
   - IHL is the low nibble. Masking with `0x0F` keeps only the low 4 bits: `0x45 & 0x0F = 0x5 = 5`.
   - These are the shift and mask tools you already know. A nibble sits inside a byte, so you need them to pull it out.
2. **Compute the header length.** IHL counts 4-byte units, so $5 \times 4 = 20$ bytes. The payload starts at offset 20.
3. **Read total length at offsets 2–3, which are `00 3c`.** Network byte order is big-endian, so the first byte is the high one: $0x003c = 3 \times 16 + 12 = 60$. The whole IP packet is 60 bytes.
4. **Compute the payload length.** $60 - 20 = 40$ bytes.
5. **Read the protocol at offset 9, which is `06`.** Value 6 means TCP, so the 40 payload bytes go to the TCP handler.
6. **Read the addresses.** Each octet is one byte, so convert byte by byte.
   - Source, offsets 12–15: `c0 a8 00 68` is $192.168.0.104$.
   - Destination, offsets 16–19: `5d b8 d8 22` is $93.184.216.34$.

For this unit, ignore the bytes in the "skip" and "next unit" rows. The example's checksum bytes are illustrative and are not verified here.

#### Faded example: your turn on a header with options

The first 20 bytes of another packet:

```
46 00 00 54 a1 b2 00 00 40 01 00 00 0a 00 00 02 0a 00 00 01
```

> [!question] Faded step  
> Fill in each line. Version, IHL, and the header length are given as a start. (a) What is the header length in bytes? (b) At what offset does the payload start? (c) What is the total length? (d) How long is the payload? (e) Which handler gets it? (f) How many of the header's bytes are options?

> [!check]- Answer & Why
>
> - Byte 0 is `0x46`, so version is 4 and IHL is $0x6 = 6$.
> - (a) $6 \times 4 = 24$ bytes.
> - (b) The payload starts at offset 24, not 20. The extra 4 bytes after offset 19 are options.
> - (c) Offsets 2–3 are `00 54`, which is $5 \times 16 + 4 = 84$.
> - (d) $84 - 24 = 60$ bytes.
> - (e) Offset 9 is `01`, so protocol 1 goes to the ICMP handler.
> - (f) The options are the bytes between the fixed 20 and the header end: $24 - 20 = 4$ bytes.
>
> The reasoning is the same as in the worked example. IHL tells you where the header ends, and total length tells you where the packet ends. A parser that assumed 20 would start reading at offset 20 and misread option bytes as the beginning of the payload.

#### The IHL range

IHL is 4 bits, so it holds 0 to 15. The smallest valid header is 20 bytes, so values below 5 are malformed. The largest is $15 \times 4 = 60$ bytes, which leaves at most 40 bytes of options. A receiver should drop any packet whose IHL is below 5.

#### Misconception repair

**Misconception 1: "The IP header is always 20 bytes."** It is *at least* 20 bytes. Most packets you capture have IHL 5, which is why the belief feels true. Options are what make it longer, and IHL is the only reliable source of the real length. The faded example above had a 24-byte header.

**Misconception 2: "Total length equals the Ethernet frame length."** Total length counts only the IP header plus the IP payload. The frame also has a 14-byte Ethernet header and a 4-byte frame check sequence. Short packets can also be padded, as this case shows.

> [!question] Misconception probe  
> A packet has IHL 5 and an 8-byte payload. Its IP total length is 28. Ethernet requires a 64-byte minimum frame. Using the frame layout you already know (14-byte header, payload, 4-byte frame check sequence), how many padding bytes does the sender add, and which field lets the receiver ignore them?

> [!check]- Answer & Why  
> A 64-byte frame minus the 14-byte header and 4-byte frame check sequence leaves a 46-byte minimum payload. The IP packet is only 28 bytes, so the sender adds $46 - 28 = 18$ padding bytes. The receiver ignores them because **total length** says the IP packet ends at byte 28. IP therefore trusts its own length field, not the size of what the link layer delivered. The slice `buf[header_len:total_len]` in the parser below does exactly this.

#### The parser, written from a blank file

Here it is in code, at audit-reading level. Each line mirrors one step of the worked example.

```python
PROTOCOLS = {1: "ICMP", 6: "TCP", 17: "UDP"}

def parse_ipv4(buf: bytes):
    version = buf[0] >> 4              # high nibble
    ihl = buf[0] & 0x0F                # low nibble
    if version != 4 or ihl < 5:
        raise ValueError("not a valid IPv4 header")
    header_len = ihl * 4               # IHL counts 4-byte units
    total_len = int.from_bytes(buf[2:4], "big")   # network byte order
    protocol = buf[9]
    src = ".".join(str(b) for b in buf[12:16])
    dst = ".".join(str(b) for b in buf[16:20])
    payload = buf[header_len:total_len]           # drops any padding
    handler = PROTOCOLS.get(protocol, "unknown")
    return src, dst, handler, payload
```

Because `payload` comes from `header_len` and `total_len`, a 20-byte assumption would be a bug. Running it on the first example gives `192.168.0.104`, `93.184.216.34`, `TCP`, and a 40-byte payload.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In your own words, explain why a receiver needs *both* IHL and total length to cut the payload out of a received buffer. What goes wrong with each one alone?

> [!check]- Answer & Why  
> IHL gives the **start** of the payload (offset $\text{IHL} \times 4$) and total length gives the **end**. With only IHL, the receiver would include any padding the link layer added after the packet. With only total length, it would not know how many header bytes, including options, to skip. Both ends are needed because the header can vary in size and the link can add bytes after the packet.

> [!question] Novel application  
> The first 20 bytes of a packet are:
>
> `48 00 00 2c ab cd 00 00 40 11 00 00 0a 00 00 05 0a 00 00 09`
>
> Give the version, the header length, the offset where the payload starts, the payload length, the handler, and the source and destination addresses. How many option bytes follow offset 19?

> [!check]- Answer & Why
>
> - Byte 0 is `0x48`, so version is 4 and IHL is 8, and the header length is $8 \times 4 = 32$ bytes. The payload starts at offset 32.
> - Total length is `00 2c`, which is $2 \times 16 + 12 = 44$, so the payload is $44 - 32 = 12$ bytes.
> - Offset 9 is `0x11`, which is 17, so the handler is UDP.
> - Source is `0a 00 00 05`, which is $10.0.0.5$, and destination is `0a 00 00 09`, which is $10.0.0.9$.
> - Option bytes: $32 - 20 = 12$, so offsets 20–31 are options, and the payload begins right after them. The key move is trusting IHL over the habit of using 20.

### Retention Anchors

**Core primitives**

- Byte 0 holds two nibbles: version (high, always 4) and IHL (low).
- Header length is $\text{IHL} \times 4$ bytes, with a minimum of 20 and a maximum of 60.
- Total length (offsets 2–3, big-endian) covers header plus payload.
- Protocol (offset 9) is the demultiplexer: 1 is ICMP, 6 is TCP, 17 is UDP.
- Source is offsets 12–15 and destination is offsets 16–19.

**Causal edges**

- IHL tells you where the payload begins, so options never get misread as data.
- Total length tells you where the packet ends, so link-layer padding is ignored.
- The protocol byte routes the payload to the right handler, as EtherType routes the frame to IP.
- Extracting nibbles uses shifts and masks (`>> 4`, `& 0x0F`).

**Boundary conditions**

- IHL below 5 means a malformed header, so drop the packet.
- Total length is not the frame length: the frame adds 14 bytes of header, 4 bytes of frame check sequence, and possible padding.
- Fields we skipped (traffic-priority byte, the packed bytes 4–7, TTL, checksum) are not unimportant. They get their own treatment starting with the next unit, which covers TTL, the header checksum, and per-hop mutation.
