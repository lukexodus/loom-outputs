## Ethernet frame anatomy and MAC addresses

### Advance Organizer

**Where you are.** This is the second unit of the link-layer chapter. Last unit, *framing* turned a stream of bits into discrete frames with clear start and end points. Here we look inside one frame, at the first 14 bytes that tell every device on the link who the frame is for, who sent it, and what kind of data it carries.

**Three refreshers you will use:**

- *Framing (ch03.it01):* a frame is a bounded chunk of bytes cut out of the bit stream, and it has a start and a length.
- *Byte order (ch00.it03):* a number spread over several bytes is read in network byte order, which is big-endian (most significant byte first).
- *Header layouts (ch00.it04):* a header is a set of named fields at fixed offsets and widths in a byte buffer, with the payload starting right after it.

**The problem this unit solves.** Many devices can sit on one link, and each one connects through a **NIC** (network interface card, the hardware or virtual hardware that attaches a device to a link). A frame arriving at a NIC must answer three questions: *Is this for me? Who sent it? What is inside, so the right software gets it?* The 14-byte Ethernet header answers all three. This unit does not cover how bit errors are noticed or how devices on the link decide where frames go. Those come in the next units.

> [!question] Entry Prediction  
> Imagine a frame format with *only* a payload and no header at all. Predict two things that would go wrong: one for the **NIC** receiving the frame, and one for the **operating system** after the NIC hands the bytes upward.
>
> > [!check]- Answer & Why
> >
> > 1. **The NIC can't tell whether the frame is meant for it.** On a shared link every device can hear many frames, and nothing in the bytes says whom a frame is for. Every NIC would have to pass everything upward.
> > 2. **The OS can't tell what the payload is.** A payload is just bytes. The same bytes could be an IPv4 packet, an IPv6 packet, or an ARP message, and each must go to different code. Guessing from content is unreliable, so the header carries an explicit label.
> >
> > The sender's address is a third gap: with no source, nobody could reply. The header exists to close all three gaps.

### Concrete-to-Abstract Model

#### Concrete: a real frame as hex

Here are the first 16 bytes of a frame, as a capture tool shows them. In a capture (ch01.it07), the decoded "Ethernet" layer maps to bytes 0 to 13 of the hex pane.

```plaintext
offset:  00 01 02 03 04 05 | 06 07 08 09 10 11 | 12 13 | 14 15
bytes:   01 00 5e 00 00 fb | a4 83 e7 12 34 56 | 08 00 | 45 00
```

Capture tools normally begin at the destination address. The preamble and start delimiter from the framing unit are not part of the 14-byte header and aren't normally shown. The frame also ends with a 4-byte trailer, which the next unit explains.

#### Representational: the layout

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 110" role="img" aria-labelledby="eth-t">  
<title id="eth-t">Ethernet header byte layout (svg_diagram)</title>  
<text x="280" y="10" text-anchor="middle" font-size="13" fill="currentColor">14-byte header</text>  
<line x1="0" y1="16" x2="560" y2="16" stroke="currentColor" />  
<rect x="0" y="26" width="240" height="50" fill="`#3b82f6`" fill-opacity="0.2" stroke="currentColor" />  
<rect x="240" y="26" width="240" height="50" fill="`#10b981`" fill-opacity="0.2" stroke="currentColor" />  
<rect x="480" y="26" width="80" height="50" fill="`#f59e0b`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="560" y="26" width="120" height="50" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="120" y="48" text-anchor="middle" font-size="13" fill="currentColor">Destination MAC</text>  
<text x="120" y="66" text-anchor="middle" font-size="12" fill="currentColor">6 bytes</text>  
<text x="360" y="48" text-anchor="middle" font-size="13" fill="currentColor">Source MAC</text>  
<text x="360" y="66" text-anchor="middle" font-size="12" fill="currentColor">6 bytes</text>  
<text x="520" y="48" text-anchor="middle" font-size="12" fill="currentColor">EtherType</text>  
<text x="520" y="66" text-anchor="middle" font-size="12" fill="currentColor">2 bytes</text>  
<text x="620" y="56" text-anchor="middle" font-size="13" fill="currentColor">Payload…</text>  
<text x="2" y="98" font-size="12" fill="currentColor">offset 0</text>  
<text x="240" y="98" text-anchor="middle" font-size="12" fill="currentColor">6</text>  
<text x="480" y="98" text-anchor="middle" font-size="12" fill="currentColor">12</text>  
<text x="560" y="98" text-anchor="middle" font-size="12" fill="currentColor">14</text>  
</svg>

#### Abstract: the invariant

> **Invariant:** An Ethernet header is always 14 bytes with fixed offsets: destination at 0 to 5, source at 6 to 11, and EtherType at 12 to 13 (big-endian). The payload always begins at offset 14.

A fixed layout means no scanning or guessing. A receiver reads bytes 0 to 5 and knows immediately whether the frame is for it. Size check against the 64-byte minimum from before: 14 header bytes, plus a minimum payload of 46, plus the 4-byte trailer, gives 64. The payload can grow up to the 1500-byte MTU.

#### Inside a MAC address

A **MAC address** (Media Access Control address) is 48 bits, which is 6 bytes. It is written as six hex pairs, such as `a4:83:e7:12:34:56`. That allows $2^{48}$ (about 281 trillion) distinct values.

| Part | Bytes | Meaning |
| --- | --- | --- |
| Vendor prefix (OUI, *organizationally unique identifier*) | first 3 | Assigned to a manufacturer by a public registry |
| Device part | last 3 | Numbered by that manufacturer; $2^{24} = 16{,}777{,}216$ values per prefix |

Two flag bits sit inside the **first byte**. Bit 0 is the least significant bit, with value `0x01`. Bit 1 has value `0x02`.

| Bit | Mask | If 0 | If 1 |
| --- | --- | --- | --- |
| Bit 0 | `first_byte & 0x01` | **Unicast**: one specific NIC | **Group**: many NICs |
| Bit 1 | `first_byte & 0x02` | Vendor-assigned (*universal*) | Assigned by software or an administrator (*locally administered*) |

Three kinds of destination result:

- **Unicast:** the group bit is 0. The frame is for one NIC.
- **Multicast:** the group bit is 1. The frame is for a subscribed group of NICs.
- **Broadcast:** `ff:ff:ff:ff:ff:ff`, all 48 bits set to 1. It is the special group address meaning *everyone on this link*.

A *source* address must be unicast, because a frame comes from one sender.

#### EtherType: naming the next layer

The 2-byte **EtherType** says which protocol's data the payload holds. This is demultiplexing: one header field routes the payload to the right code.

```mermaid
flowchart LR
  F["Frame arrives, header parsed"] --> E{"EtherType<br/>bytes 12-13"}
  E -->|0x0800| A["IPv4 code"]
  E -->|0x86DD| B["IPv6 code"]
  E -->|0x0806| C["ARP code"]
  E -->|0x8100| D["VLAN tag: the real type follows it"]
```

A value of `0x8100` means a **VLAN tag** sits at this position and the real EtherType comes after it. This unit only teaches you to recognize it. Why it exists comes later in the chapter. Values of `0x0600` (1536) and above are types. Smaller numbers belong to an older length-based variant that you will rarely meet.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: parse a header by hand

Input: `01 00 5e 00 00 fb a4 83 e7 12 34 56 08 00 45 00`

| Step | Action | Why |
| --- | --- | --- |
| 1 | Bytes 0 to 5: `01 00 5e 00 00 fb` | The layout is fixed, so the first 6 bytes are the destination. |
| 2 | First byte `0x01` is `0000 0001`. `0x01 & 0x01 = 1`, so it is a group address. | The group bit decides unicast versus group. |
| 3 | Not all `ff`, so it is **multicast**, not broadcast. | Broadcast is the one all-ones case. (The `01:00:5e` prefix is reserved for IPv4 multicast.) |
| 4 | Bytes 6 to 11: `a4 83 e7 12 34 56`. First byte `0xa4` is `1010 0100`, so bit 0 = 0 and bit 1 = 0. | Unicast, as a source must be, and vendor-assigned. The prefix `a4:83:e7` can be looked up in the registry. |
| 5 | Bytes 12 to 13: `08 00`, read big-endian, is `0x0800`. | EtherType `0x0800` means **IPv4**. |
| 6 | Payload starts at offset 14 (`45 00 …`). | Those bytes belong to the IPv4 code the EtherType named. |

#### Faded step

> [!question]  
> Parse the first 14 bytes of this frame: `ff ff ff ff ff ff 02 42 ac 11 00 02 08 06`. Step 1 is done for you: the destination is `ff ff ff ff ff ff`. Finish the job:  
> (a) Classify the destination.  
> (b) Classify the source: unicast or group, and vendor-assigned or locally administered?  
> (c) Name the next-layer protocol.
>
> > [!check]- Answer & Why  
> > (a) **Broadcast.** All 48 bits are 1, so the group bit is set and it's the all-ones address.
> >
> > (b) First source byte `0x02` is `0000 0010`. Bit 0 is 0, so it is **unicast**, which a source must be. Bit 1 is 1, so it is **locally administered**. Software or an administrator assigned it, and a vendor lookup of the prefix wouldn't identify the real manufacturer.
> >
> > (c) `08 06` is `0x0806`, which is **ARP**.

#### Worked example: build a header from fields

```python
def mac_to_bytes(text):
    parts = text.split(":")
    if len(parts) != 6:
        raise ValueError("a MAC address has exactly 6 bytes")
    return bytes(int(p, 16) for p in parts)

def build_header(dst, src, ethertype):
    if not 0 <= ethertype <= 0xFFFF:
        raise ValueError("EtherType must fit in 2 bytes")
    src_bytes = mac_to_bytes(src)
    if src_bytes[0] & 0x01:
        raise ValueError("source must be unicast (group bit 0)")
    return mac_to_bytes(dst) + src_bytes + ethertype.to_bytes(2, "big")

def classify(mac):
    if mac == b"\xff" * 6:
        return "broadcast"
    return "multicast" if mac[0] & 0x01 else "unicast"
```

Each check mirrors something you learned. The 6-byte length guard enforces the fixed width. The `ethertype <= 0xFFFF` guard enforces the 2-byte field. The `& 0x01` on the source rejects group addresses as senders. `to_bytes(2, "big")` writes the type in network byte order.

Check: `build_header("ff:ff:ff:ff:ff:ff", "3c:52:82:1a:2b:3c", 0x0806).hex()` gives `ffffffffffff3c52821a2b3c0806`. That is 14 bytes: 6, then 6, then 2.

#### Misconception repair

**"MAC addresses are routable across the Internet."** No. A MAC address identifies a NIC only within one link. When your frame reaches a router, the router strips the link header and builds a **new** one for the next link. The source MAC becomes the router's interface and the destination MAC becomes the next hop's. The IP addresses and ports stay put while the MACs change at every hop. A server across the Internet never sees your MAC, because it never survived the first router.

**"MAC addresses can never change or be spoofed."** The *factory* address stored in hardware is only a default. The address in a frame is just 6 bytes that software fills in. `ip link show` (Linux) displays the address under `link/ether`, and an administrator can change it with `ip link set dev <name> address <mac>`. Many phones and laptops deliberately use random, locally administered addresses for privacy. So a MAC address is a label for locating a NIC on the link, never proof of who is sending.

### Exit Check (Production & Transfer)

> [!question]  
> **Causal:** Explain why the receiver can't just inspect the payload to decide which protocol it carries, and why an explicit EtherType field is better.
>
> **Transfer:** You capture a frame starting `33 33 00 00 00 01 de ad be ef 00 01 86 dd 60 00 …`.
>
> 1. Classify the destination.
> 2. Classify the source.
> 3. Name the next-layer protocol.
> 4. A teammate calls `build_header("de:ad:be:ef:00:01", "33:33:00:00:00:01", 0x86dd)`. What happens, and why?
>
> > [!check]- Answer & Why  
> > **Causal:** Payload bytes have no self-identifying label. The same byte values could be valid in IPv4, IPv6, or ARP. Guessing would be slow and could pick the wrong protocol. A fixed 2-byte field at a known offset makes the choice a single lookup. The sender states the protocol rather than the receiver inferring it.
> >
> > 1. Destination first byte `0x33` is `0011 0011`. Bit 0 is 1, so it is a group address. It isn't all `ff`, so it is **multicast**.
> > 2. Source first byte `0xde` is `1101 1110`. Bit 0 is 0, so it is **unicast**. Bit 1 is 1, so it is **locally administered**.
> > 3. `86 dd` is `0x86DD`, which is **IPv6**.
> > 4. It raises `ValueError`. In that call the arguments are swapped, so `src` is `33:33:00:00:00:01`. Its first byte `0x33` has the group bit set, and `0x33 & 0x01 = 1`. A source address must be unicast, so the function refuses. With `dst` and `src` in the right order, the call succeeds.

### Retention Anchors

**Core primitives**

- Header = destination MAC (offset 0, 6 bytes), source MAC (offset 6, 6 bytes), EtherType (offset 12, 2 bytes, big-endian). The payload starts at offset 14.
- MAC = 48 bits: a 3-byte vendor prefix plus a 3-byte device part.
- The first byte holds two flags: `& 0x01` for group versus unicast, `& 0x02` for locally administered versus vendor-assigned.
- Broadcast is `ff:ff:ff:ff:ff:ff`.
- EtherType values: `0x0800` IPv4, `0x86DD` IPv6, `0x0806` ARP, `0x8100` a VLAN tag follows.

**Causal edges**

- Destination MAC tells a NIC whether to accept the frame. The source lets the receiver reply. EtherType tells the OS which protocol code gets the payload.
- The link header is rebuilt at every hop, so MAC addresses never travel end to end.
- The address in a frame is just software-supplied bytes, so it can be changed or faked. It is a location label on the link, not identity.

**Boundary conditions**

- A source address must have its group bit at 0.
- A locally administered address doesn't map to a real vendor, so a prefix lookup is meaningless for it.
- EtherType values below `0x0600` belong to an older length-based variant.
- A capture shows a frame as seen at the capture point, usually without the preamble.
