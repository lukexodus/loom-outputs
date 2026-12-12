## TTL, header checksum, and per-hop mutation

### Advance Organizer

**Goal.** By the end you can compute an IPv4 header checksum by hand, verify a header you received, and predict exactly which parts of the same packet differ on the two sides of a router.

**Prerequisites (one line each).**

- **IPv4 header anatomy (ch05.it01):** the fixed header is 20 bytes of named fields at fixed offsets, and IHL says how many 4-byte words the header occupies (5 means 20 bytes).
- **Bitwise operations (ch00.it02):** NOT flips every bit of a pattern, and each hex digit stands for 4 bits.

**Three ideas introduced here.**

1. **TTL (Time To Live)** is a countdown that each router decrements, so a packet cannot circulate forever.
2. **The Internet checksum** is a 16-bit check value computed from the header words.
3. **Per-hop changes vs end-to-end invariants** separate the few things a router rewrites from everything it must leave alone.

**Use this procedure when** you read a hex dump from a capture, when you must decide whether a header is corrupt or was edited, when you compare captures taken on both sides of a router, or when you must explain why a looping packet eventually disappears.

> [!question] Entry Prediction  
> Host A (10.0.1.5) sends a packet to Host B (10.0.9.20) through one router. You capture the IP header just before the router and just after it.
>
> 1. Which IP header fields do you expect to be identical in the two captures, and which do you expect to differ?
> 2. Suppose the router subtracted 1 from TTL but did not touch the checksum field. What would the next device that checks the header conclude?

> [!check]- Answer & Why
>
> 1. **Identical:** source address, destination address, protocol, total length, and the payload. These describe the end-to-end conversation, and no router has a reason to change them. **Different:** TTL (the router subtracts 1) and the checksum field. Outside the IP header, the Ethernet header and its frame check sequence also differ, because the router builds a new frame for the next link.
> 2. The checksum is a summary of the header bytes, and TTL is one of those bytes. If TTL changes but the summary does not, the next device's recomputation will not match. It would conclude the header was corrupted and discard the packet. This is why changing TTL forces a new checksum.

### Conceptual Why + Worked Example

**Concrete picture.** Imagine a parcel stamped with a *pass-through budget*. Each depot subtracts one and re-stamps it, and a depot that would drop the budget to zero bins the parcel instead of forwarding it. Even if depots mistakenly pass the parcel in a circle, it cannot travel forever. Now imagine a receipt with a total at the bottom. If anyone edits a line item, the total must be re-added, or the next person who re-adds the column sees a mismatch.

**IPv4 mapping.** The budget is the **TTL** field (1 byte, offset 8). The receipt total is the **header checksum** (2 bytes, offsets 10–11). The line items are all the other header bytes. Because TTL is a line item, every router that changes TTL must also change the checksum.

**Why TTL exists.** Ethernet frames carry no countdown, so a layer-2 loop keeps frames circulating (ch03.it07). IP adds TTL so a loop drains itself. With a starting TTL of 64, a looping packet is discarded after at most 64 router passes. Whether anything is sent back to the sender is a later unit.

> **Misconception check: TTL does not count seconds.** The original specification phrased it in seconds. But every router must subtract at least 1, and in practice exactly 1, so it behaves as a **hop budget** (a hop is one link crossing). TTL limits a packet's lifetime, but a loop still wastes capacity until the countdown ends.

**Why a checksum exists.** The Ethernet CRC (ch03.it03) protects a frame on one link, but the router discards that frame and builds a new one with a fresh CRC. So the CRC cannot vouch for what happened inside the router. The IP header checksum is a cheap extra check on the one part every router must trust: the header.

> **Misconception check: the header checksum does not protect the payload.** It covers only the header (IHL × 4 bytes). Payload integrity is left to link CRCs and to checks inside the protocols above IP, which later chapters cover.

**How the checksum is defined.** "One's complement" here just means "flip every bit" (NOT). The checksum is the NOT of the sum of all 16-bit header words, where addition uses **end-around carry**: a carry that overflows past 16 bits is added back into the bottom. This works because $2^{16} \equiv 1 \pmod{2^{16}-1}$. A carry is worth $2^{16}$, which is 1 more than the modulus, so adding it back as 1 keeps the sum correct modulo $65535$.

If $s$ is the folded sum and $c = \text{NOT}\,s = \texttt{FFFF} - s$, then $s + c = \texttt{FFFF}$. That is why a receiver who adds all words, *including* the checksum, expects all ones.

**Procedure.**

1. Split the header into 16-bit words, reading bytes in network byte order.
2. Set the checksum field to `0000`.
3. Add all words as ordinary hex integers. (Hex digits: a=10, b=11, c=12, d=13, e=14, f=15, and you carry at 16.)
4. **Fold:** while the sum exceeds `FFFF`, add the part above the low 16 bits back into the low 16 bits.
5. **Flip:** NOT the result, which equals `FFFF` minus it.
6. Write the result into the checksum field.

**Verify:** add all words with the checksum in place and fold. The answer must be `FFFF`.

**Worked example.** Packet from 10.0.1.5 to 10.0.9.20, before the router. Fields this unit does not need (identification, flags and fragment offset) are treated as opaque words, and later units explain them.

| # | Word | Meaning |
| --- | --- | --- |
| 1 | `4500` | version 4, IHL 5 (20 bytes), plus one byte we ignore here |
| 2 | `0054` | total length = 84 bytes |
| 3 | `e3a1` | opaque word (copied unchanged) |
| 4 | `0000` | opaque word |
| 5 | `4011` | TTL `40` = 64, protocol `11` = 17 (UDP) |
| 6 | `0000` | checksum field, **zeroed** for the calculation |
| 7–8 | `0a00 0105` | source 10.0.1.5 |
| 9–10 | `0a00 0914` | destination 10.0.9.20 |

Running sum (step 3), with the reason for each carry visible:

| After word | Running sum |
| --- | --- |
| 1 | `4500` |
| 2 | `4554` |
| 3 | `128f5` (carry out of 16 bits appears) |
| 4 | `128f5` |
| 5 | `16906` |
| 6 | `16906` |
| 7 | `17306` |
| 8 | `1740b` |
| 9 | `17e0b` |
| 10 | `1871f` |

- **Fold:** the carry `1` is added back into the low 16 bits, so `871f + 1 = 8720`. (Folding once at the end gives the same answer as folding after every step.)
- **Flip:** `ffff − 8720 = 78df`.
- **Result:** the checksum is `78df`.
- **Verify:** `1871f + 78df = 1fffe`, and folding gives `fffe + 1 = ffff`, which is correct.

**After the router.** TTL becomes 63 (`3f`), so word 5 becomes `3f11`, which is `0100` smaller. The zero-checksum sum drops from `1871f` to `1861f`. Fold: `861f + 1 = 8620`. Flip: `79df`.

Notice that TTL went *down* by `0100` and the checksum went *up* by `0100`. That follows from the NOT step, and many routers use this shortcut instead of re-adding all ten words.

| Item | Before router | After router | Reason |
| --- | --- | --- | --- |
| Ethernet MACs and frame check sequence | link A to router | router to far-side link | new frame per link (hop-by-hop) |
| TTL | 64 (`40`) | 63 (`3f`) | hop budget |
| Header checksum | `78df` | `79df` | TTL is covered |
| Source and destination IP | unchanged | unchanged | end-to-end identity |
| Protocol, total length, payload | unchanged | unchanged | end-to-end |

```mermaid
flowchart LR
    A["Host A<br/>10.0.1.5"] -->|"Frame 1<br/>MACs: A to router<br/>TTL 64, checksum 78df"| R["Router"]
    R -->|"Frame 2<br/>MACs: router to far link<br/>TTL 63, checksum 79df"| B["Host B<br/>10.0.9.20"]
    R -.- K["Unchanged across the hop:<br/>source IP, destination IP,<br/>protocol, total length, payload"]
```

### Faded Example

Another header, this time with checksum zeroed: `4500 003c 1c46 0000 8006 0000 ac10 0a63 ac10 1e07`. Here TTL `80` = 128 and protocol `06` = 6 (TCP).

> [!question] Complete the Procedure  
> Steps 1 and 2 are done. Step 3 is partly done: the sum of words 1–6 is `e188`.
>
> 1. Finish step 3 by adding words 7–10 (`ac10`, `0a63`, `ac10`, `1e07`).
> 2. Fold the result (step 4) and flip it (step 5) to get the checksum.
> 3. The packet crosses one router. Give the new TTL (decimal and hex) and the new checksum. Use the pattern from the worked example, then say how you could confirm it.

> [!check]- Answer & Why
>
> 1. `e188 + ac10 = 18d98`, then `+ 0a63 = 197fb`, then `+ ac10 = 2440b`, then `+ 1e07 = 26212`.
> 2. **Fold:** `2 + 6212 = 6214`. **Flip:** `ffff − 6214 =` **`9deb`**. Verify: `26212 + 9deb = 2ffff`, which folds to `ffff`.
> 3. TTL becomes 127, which is `7f`, so word 5 becomes `7f06`, a drop of `0100`. The sum drops to `26112`, which folds to `6114` and flips to **`9eeb`**. This is the old checksum plus `0100` (`9deb + 0100 = 9eeb`), which agrees with the shortcut. To confirm, add all ten words with `9eeb` in place and check that the fold is `ffff`.
>
> **Why it works:** the checksum is the NOT of the sum, so a smaller sum gives a larger checksum by the same amount.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Remedy |
| --- | --- | --- |
| Checksum field not zeroed before summing | wrong value, because the old checksum gets added in | zero it first |
| No fold, or only one fold when the carry creates another | result larger than 16 bits | fold until the sum fits in 16 bits |
| Bytes read in host order on a little-endian machine | wrong words | read in network byte order |
| Header has IHL > 5 (options) | words skipped | sum all IHL × 4 bytes |
| Payload corrupted | **not detected** by the IP header checksum | link CRC per hop, end-to-end checks above IP |
| Two 16-bit words swapped | **not detected**, because addition ignores order | accept the weakness, since this is a cheap check |
| Deliberate tampering | trivially defeated, because anyone can recompute the checksum | it catches accidents, not attackers |
| Devices that deliberately rewrite addresses (for example address translation) | the "addresses never change" rule is broken, and the checksum changes too | treat such devices as explicit exceptions |
| Capture on the sending host shows "bad checksum" | the network card often fills in the checksum *after* the capture point, so the capture sees a placeholder | remember that the capture point determines what you can see |

- **Bit flipped inside a router.** If a bit flips in a router's memory *after* it received a frame, the next link's CRC is computed over the corrupted bytes and passes. Only a header-level or end-to-end check can notice, and only for the part it covers.
- **The shortcut has limits.** The "checksum rises by the same amount" shortcut can misbehave when the sum crosses the fold boundary. When in doubt, recompute in full.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A router receives this header: `4500 0054 e3a1 0000 3e11 7adf 0a00 0105 0a00 0914`.
>
> 1. Is the checksum valid?
> 2. Write the TTL and checksum of the header that leaves this router.
> 3. List every item that differs between the frame arriving and the frame leaving.

> [!check]- Answer & Why
>
> 1. **Valid.** Adding all ten words gives `1fffe`, and folding gives `fffe + 1 = ffff`, which is the required all-ones result.
> 2. TTL `3e` (62) becomes `3d` (61), so word 5 is `3d11`. The zero-checksum sum is `1851f`. After the decrement it is `1841f`, which folds to `8420` and flips to **`7bdf`**. This matches the old checksum plus `0100` (`7adf + 0100 = 7bdf`).
> 3. **Four items differ:** the Ethernet header (MACs), the frame check sequence, TTL, and the header checksum. Addresses, protocol, total length, and payload are identical, because they are end-to-end invariants.

> [!question] Transfer Case  
> A server's capture shows incoming packets with TTL 52. Assume the client's operating system starts packets at TTL 64.
>
> 1. Roughly how many routers did the packets cross?
> 2. A single payload bit flips inside the third router after that router has received the frame. Does the IP header checksum catch it? Does the next link's Ethernet CRC?

> [!check]- Answer & Why
>
> 1. $64 - 52 = 12$, so about **12 routers** were crossed. [Inference] This depends on the guessed starting value, since different systems start at different values, so treat it as an estimate.
> 2. **Neither catches it.** The header checksum covers only the header, and the payload is outside it. The next link's CRC is computed over the already-corrupted bytes, so it matches. Only an end-to-end check above IP can detect this, which is the end-to-end vs hop-by-hop distinction from earlier units.

### Retention Anchors

**Decision triggers.**

- Reading a header dump and unsure it is intact: add all words including the checksum, fold, and expect `FFFF`.
- Comparing captures on both sides of a router: expect the link header, TTL, and checksum to differ, and nothing else.
- Seeing a TTL in a capture: read it as hops remaining, never seconds.

**Invariants.**

- A router never changes source or destination address, protocol, total length, or payload.
- Every TTL change forces a checksum change.
- The checksum covers only the IP header.

**Error traps.**

- Forgetting to zero the checksum field, or forgetting to fold.
- Believing the checksum protects the payload.
- Treating TTL as time.
- Trusting a "bad checksum" flag on a packet captured at its sender.

**Next Steps.** The next unit (ch05.it03) covers how the 1500-byte link size limit interacts with IP packets.
