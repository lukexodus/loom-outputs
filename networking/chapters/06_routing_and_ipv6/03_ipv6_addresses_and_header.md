## IPv6 addresses and header

### Advance Organizer

**Where this sits.** You have taken apart the IPv4 header (ch05.it01): a fixed block of named fields at fixed offsets, plus IHL (header length) and options that make its length vary. You have also read hex as bytes (ch00.it01): one hex digit is 4 bits, so two hex digits are one byte. This unit rebuilds the same layer, the packet header that routers read, with two goals.

**The problem.** IPv4 has $2^{32} \approx 4.3 \times 10^{9}$ addresses, which is too few for every device. Its header also makes each router do extra per-packet work: parse a variable length, recompute a checksum, and sometimes split a packet. IPv6 fixes the address shortage and also redesigns the header so routers do less.

**Four ideas to learn:**

1. **128-bit addresses** written in hex, with *zero-compression* (shortening runs of zeros).
2. A **fixed 40-byte header** with a **hop limit** (IPv6's name for TTL).
3. **No header checksum.**
4. **No fragmentation by routers.** Only the source host may fragment.

The next unit covers how IPv6 hosts discover neighbors and configure addresses. Here you only need the addresses and the header.

> [!question] Entry Prediction  
> For every packet, an IPv4 router validates the header checksum, finds a route, decrements TTL, **recomputes the checksum** (because TTL changed), and may **fragment** the packet. Suppose you must design IPv6 so a router's per-packet work is smaller and more predictable.
>
> Which steps would you remove, and who has to take over the work?

> [!check]- Answer & Why  
> Remove the checksum recomputation and router fragmentation, and drop the variable header length so every field sits at a known offset.
>
> **Why:** TTL changes at every hop, so an IPv4 header checksum must be recomputed at every hop. That is pure per-hop cost, and the frame check sequence you met in ch03 and the checksums in higher-layer protocols already catch corruption. Fragmenting needs buffering and extra header work inside the router.
>
> **Who takes over:** the *endpoints*. The source learns the path's size limit and chooses packet sizes accordingly. Higher layers verify their own data. This is the end-to-end versus hop-by-hop split from ch01, applied to header design.

### Concrete-to-Abstract Model

**Concrete: one address, written out in full.**

`2001:0db8:0000:0000:0000:0000:0000:0001`

This is eight groups of four hex digits, separated by colons. Each group is 16 bits, so $8 \times 16 = 128$ bits (32 hex digits $\times$ 4 bits each). The count of possible addresses is $2^{128} \approx 3.4 \times 10^{38}$. That is $2^{96}$ times the IPv4 space, because $2^{128} = 2^{32} \cdot 2^{96}$.

The prefix `2001:db8::/32` is reserved for documentation, so examples never collide with a real network (RFC 3849). Prefix length `/n` works as in IPv4: the first $n$ bits are the network part.

Writing 32 hex digits is painful, so there are two shortening rules:

| Rule | What you may do | What you may **not** do |
| --- | --- | --- |
| Drop leading zeros | `0db8` → `db8`, `0000` → `0` | Drop trailing zeros: `2000` is not `2` |
| Zero-compression | Replace **one** run of consecutive all-zero groups with `::` | Use `::` twice in one address |

For a consistent *canonical* form (RFC 5952), use lowercase hex. Compress the **longest** zero run, and the **leftmost** one if there is a tie. Never use `::` for just one zero group.

**To expand any address:**

1. Count the groups you can see. Treat `::` as a separator.
2. Missing groups $= 8 - \text{visible groups}$.
3. Insert that many `0000` groups where `::` was.
4. Pad every group to 4 digits.

**Representational: the header as a map.** IPv6's base header is always 40 bytes. Each row below is 32 bits wide:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 290" role="img" font-family="sans-serif" font-size="13">  
<title>IPv6 fixed 40-byte header layout (svg_diagram)</title>  
<text x="80" y="20" fill="currentColor">bit 0</text>  
<text x="720" y="20" text-anchor="end" fill="currentColor">bit 31</text>  
<g stroke="currentColor" fill="none">  
<rect x="80" y="30" width="80" height="40" />  
<rect x="160" y="30" width="160" height="40" />  
<rect x="320" y="30" width="400" height="40" />  
<rect x="80" y="70" width="320" height="40" />  
<rect x="400" y="70" width="160" height="40" />  
<rect x="560" y="70" width="160" height="40" />  
<rect x="80" y="110" width="640" height="70" />  
<rect x="80" y="180" width="640" height="70" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="120" y="55">Version (4)</text>  
<text x="240" y="55">Traffic Class (8)</text>  
<text x="520" y="55">Flow Label (20)</text>  
<text x="240" y="95">Payload Length (16)</text>  
<text x="480" y="95">Next Header (8)</text>  
<text x="640" y="95">Hop Limit (8)</text>  
<text x="400" y="150">Source Address (128 bits)</text>  
<text x="400" y="220">Destination Address (128 bits)</text>  
</g>  
<g fill="currentColor" text-anchor="end">  
<text x="70" y="55">byte 0</text>  
<text x="70" y="95">byte 4</text>  
<text x="70" y="145">byte 8</text>  
<text x="70" y="215">byte 24</text>  
<text x="70" y="262">byte 40</text>  
</g>  
<text x="80" y="268" fill="currentColor">payload (or an extension header) starts here</text>  
</svg>

Compare it with IPv4, field by field:

| IPv4 field | IPv6 counterpart | What changed |
| --- | --- | --- |
| IHL, options | *(none)*; Next Header can chain optional **extension headers** | Base header length is fixed |
| Total Length | Payload Length | Excludes the 40-byte header, but counts extension headers |
| Identification, flags, fragment offset | *(none in base header)* | Moved to a **Fragment header**, present only if the source fragments |
| TTL | **Hop Limit** | Same job, honest name |
| Protocol | Next Header | Same numbers (RFC 8200) |
| Header checksum | *(removed)* | Nothing to recompute per hop |

**Abstract invariant.** IPv6 spends 24 extra bytes on bigger addresses ($2 \times (16-4)$) and wins back bytes by removing fields. IPv4's non-address fields total 12 bytes. IPv6's total 8. So the header grows from 20 to 40 bytes, not to 44.

### Fragmentation: the work moves to the source

When a packet is bigger than the next link's MTU, an IPv6 router does **not** split it. It drops the packet and returns an ICMPv6 *Packet Too Big* message that carries the smaller MTU. This revisits path MTU discovery (ch05.it03), but now it is the only mechanism, not a fallback.

```mermaid
sequenceDiagram
    participant S as Source host
    participant R as Router (next link MTU 1400)
    participant D as Destination
    S->>R: IPv6 packet, 1500 bytes
    Note over R: Too big: drop, do not fragment
    R-->>S: ICMPv6 Packet Too Big (MTU = 1400)
    S->>R: Packet resent, at most 1400 bytes
    R->>D: Forwarded (Hop Limit minus 1, nothing else changed)
```

Two supporting rules from RFC 8200:

- Every link must carry at least **1280-byte** packets.
- If a source wants to send more data than fits, *it* adds a Fragment header (8 bytes, identified by Next Header = 44) and sends the pieces. Only the **destination** reassembles them.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: compress and expand

**Compress** `2001:0db8:0000:0000:0001:0000:0000:0001`.

1. Drop leading zeros: `2001:db8:0:0:1:0:0:1`.
2. Find zero runs. Groups 3–4 are a run of two, and groups 6–7 are another run of two.
3. Tie, so choose the leftmost: `2001:db8::1:0:0:1`.
4. `2001:db8:0:0:1::1` also parses correctly. It is just not the canonical choice.

**Expand** `2001:db8::1`.

1. Visible groups: `2001`, `db8`, `1`, so 3.
2. Missing: $8 - 3 = 5$ zero groups.
3. Result: `2001:0db8:0000:0000:0000:0000:0000:0001`.

> [!question] Faded Step 1  
> Expand `2001:db8:a::53` to all 8 groups, 4 digits each. Show how many zero groups `::` stands for.

> [!check]- Answer & Why  
> Visible groups: `2001`, `db8`, `a`, `53`, so 4. Missing: $8 - 4 = 4$. Result: `2001:0db8:000a:0000:0000:0000:0000:0053`.
>
> Pad `a` to `000a` and `53` to `0053` on the *left*. Leading zeros are the droppable ones, so padding goes in front.

#### Worked example 2: parse a header from hex

```plaintext
offset  bytes
0       60 00 00 00  00 10 3a 40
8       20 01 0d b8  00 00 00 00  00 00 00 00  00 00 00 01
24      20 01 0d b8  00 00 00 00  00 00 00 00  00 00 00 02
```

| Bytes | Calculation | Value |
| --- | --- | --- |
| 0 | Version = `0x60 >> 4` | **6**. The low nibble `0` starts Traffic Class, and Traffic Class and Flow Label are `0` here |
| 4–5 | `0x0010`, big-endian (network byte order) | Payload Length = **16** bytes. Total packet is $40 + 16 = 56$ bytes |
| 6 | `0x3a` | Next Header = **58**, the ICMPv6 number |
| 7 | `0x40` | Hop Limit = **64** |
| 8–23 | Pair bytes into groups, then compress | Source `2001:db8::1` |
| 24–39 | Same method | Destination `2001:db8::2` |

The ICMP *type* (echo request versus reply) is in the payload, so you cannot tell it from the header alone. That is negative evidence: the header supplies the protocol, not the message type.

> [!question] Faded Step 2  
> The first 8 bytes of another header are `60 00 00 00 00 08 11 3f` (addresses omitted).
>
> (a) Payload Length, Next Header, and Hop Limit in decimal? (b) How many bytes is the whole packet? (c) A router receives it. What happens to Hop Limit, and what happens if it had arrived as `01`?

> [!check]- Answer & Why  
> (a) `0x0008` = **8**; `0x11` = **17** (the UDP number); `0x3f` = **63**.
>
> (b) $40 + 8 = 48$ bytes. Payload Length does not count the fixed header.
>
> (c) The router decrements 63 to **62** and forwards. If Hop Limit had been `01`, decrementing gives 0, so the router discards the packet. RFC 8200 says a forwarded packet is discarded if Hop Limit is decremented to zero. Routers normally also send ICMPv6 *Time Exceeded* (RFC 4443), the same signal traceroute exploits in IPv4.

#### Misconception repair

**"IPv6 is just IPv4 with longer addresses."** The header arithmetic above refutes it. Addresses quadrupled (4 to 16 bytes each), yet the header only doubled, because the checksum, IHL, and fragmentation fields left the base header. Router fragmentation is also gone, so the *division of labor* changed, not only the address width.

**"`::` can be used several times."** It cannot. Take `2001::1::1`: three groups are visible, so 5 zero groups are missing. A parser could split them 1+4, 2+3, 3+2, or 4+1, which gives four different addresses. Allowing `::` once is what keeps the text unambiguous. The unambiguous version of an address with two zero runs is `2001:0:0:1::1`, where the longer run gets the `::`.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **(1) Causal explanation.** Explain why IPv6 can omit a header checksum and router fragmentation. Say what each omission saves a router and which other part of the system inherits the job.
>
> **(2) Transfer: compress.** Write `2001:0db8:0000:0000:0000:ff00:0042:8329` in canonical shortest form.
>
> **(3) Transfer: fragment.** A source must send 3000 bytes of upper-layer data over a path whose smallest link MTU is 1280. Assume no extension headers other than the Fragment header. What is the maximum data per fragment, how many fragments are needed, and how large is the last packet?
>
> **(4) Transfer: diagnose.** A firewall silently drops all ICMPv6. Small transfers across a path with a 1400-byte link work, but large ones stall. Explain why this is harsher in IPv6 than in IPv4.

> [!check]- Answer & Why  
> **(1)** *Checksum:* TTL-style fields change at every hop, so a header checksum would be recomputed per hop. Corruption is already caught by the link-layer frame check sequence and by checksums in the protocols above IP, so the router's recomputation was redundant. *Fragmentation:* splitting means buffering and building new headers inside the router. IPv6 moves it to the **source**, which learns the limit from Packet Too Big and reassembles at the **destination**. The work moved to the endpoints (end-to-end design).
>
> **(2)** Run of three zero groups, drop leading zeros: `2001:db8::ff00:42:8329`.
>
> **(3)** Per fragment: $1280 - 40 - 8 = 1232$ bytes of data (a multiple of 8, as fragment data must be, except for the last piece). $3000 = 1232 + 1232 + 536$, so **3 fragments**. The last packet is $40 + 8 + 536 =$ **584 bytes**.
>
> **(4)** Packets larger than 1400 bytes are dropped by the router, and the Packet Too Big message that would tell the source to shrink never arrives. This is a PMTU black hole (ch05.it03). In IPv4, routers could also fragment, giving a second way through when DF was clear. In IPv6 there is *no* router-side fallback, so the ICMPv6 message is the only feedback the source gets. Small packets, such as connection setup, still fit, which is why only large transfers stall.

### Retention Anchors

**Core primitives**

- An IPv6 address is 128 bits, written as 8 groups of 4 hex digits. Drop leading zeros, and use `::` **once** for one run of all-zero groups.
- The base header is a fixed 40 bytes. Fields: Version, Traffic Class, Flow Label, Payload Length, Next Header, Hop Limit, Source, Destination.
- Hop Limit is TTL by another name: decrement per hop, discard at zero.

**Causal edges**

- Fixed header length means a router reads every field at a known offset.
- A per-hop-changing field forces per-hop checksum work, so dropping the checksum saves that work. Integrity moves to the link CRC and higher-layer checksums.
- Routers never fragment, so the source must obey Packet Too Big and the 1280-byte minimum, and the destination reassembles.

**Boundary conditions**

- `::` twice is ambiguous and invalid. Trailing zeros cannot be dropped.
- Payload Length excludes the 40-byte header but includes extension headers.
- If ICMPv6 Packet Too Big is filtered, large packets silently black-hole.

**Sources and verification status**

- *Checked this session against RFC 8200:* header layout, Next Header using IPv4 Protocol values, Hop Limit discard rule, extension headers counted in Payload Length, existence of the Fragment header, and the 1280 figure in related errata text. RFC 8200 also points to RFC 4291 (address semantics) and RFC 4443 (ICMPv6).
- *Stated from prior knowledge, not re-fetched this session:* the "`::` only once" rule (RFC 4291, section 2.2), canonical text form (RFC 5952), the documentation prefix (RFC 3849), the Packet Too Big mechanism (RFC 4443 and RFC 8201), and the Next Header values 44 and 58. [Unverified here: exact section numbers beyond those named.]
