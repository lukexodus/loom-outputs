## IPv4 addresses as 32-bit numbers

### Advance Organizer

Earlier you met four identifiers: MAC (one link), IP (the internet), port (a process), and hostname (a human). This unit opens the **IP address**, specifically the version called **IPv4**.

The problem it solves is scale. Roughly four billion addresses exist ($2^{32} = 4{,}294{,}967{,}296$). A router cannot keep a separate note for each one. By the end you will convert an address between its familiar written form and its real binary form, and explain why splitting an address into a **network part** and a **host part** lets one router entry cover thousands of devices.

Refreshers: a *bit* is one binary digit and a *byte* is 8 bits (ch00.it01). Multi-byte numbers have an order in which their bytes are sent, and the network sends the most significant byte first (ch00.it03). An IP address says *where on the internet* a device is, while a MAC address says *which device on this link* (ch01.it05).

> [!question] Entry Prediction  
> A router could be asked to forward a packet to any of about 4.3 billion IPv4 addresses. Which design lets the router's list stay small?  
> A. One entry per individual address, stored in a very fast memory.  
> B. One entry per *group* of addresses that share some leading bits.  
> C. Ask the sender which way to go.
>
> Commit to an answer, then open the check.

> [!check]- Answer & Why  
> **B.** A has 4.3 billion entries, which is impractical. C breaks the premise: a sender has no map of every router's connections. B works only if addresses are *structured* so that nearby devices share leading bits. That structure is the network/host split, which is the subject of this unit.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a postal address

Take the address "12 Mabini St, Quezon City, Philippines". A sorting center in Germany reads only "Philippines" and forwards the parcel to the Philippines. It keeps no list of streets in Quezon City. The country is the *coarse* part, and the house is the *fine* part. Each sorting stage reads only as much of the address as it needs.

IP addresses work the same way. The leading bits are coarse (which network) and the trailing bits are fine (which device).

#### Representational: one number, written four ways

An IPv4 address is **one 32-bit unsigned integer**. People write it as four **octets** (an octet is just 8 bits, a byte), each shown in decimal and separated by dots. This is called *dotted decimal*. Eight bits give $2^8 = 256$ values, which is why each octet runs 0 to 255.

| Octet | 1st | 2nd | 3rd | 4th |
| --- | --- | --- | --- | --- |
| Bit positions (31 = leftmost) | 31–24 | 23–16 | 15–8 | 7–0 |
| Weight of octet | $2^{24}$ | $2^{16}$ | $2^{8}$ | $2^{0}$ |
| Decimal | 192 | 168 | 10 | 37 |
| Binary | 11000000 | 10101000 | 00001010 | 00100101 |

The leftmost octet is the most significant. On the wire it is sent first, which is network byte order.

#### Abstract invariant

$$
\text{address} = o_1\cdot 2^{24} + o_2\cdot 2^{16} + o_3\cdot 2^{8} + o_4
$$

The dots are only a reading aid. The address is a single integer in $[0,\ 2^{32}-1]$.

#### Worked Example: dotted decimal to binary and to one integer

Convert **192.168.10.37**.

1. **Convert each octet separately.** Each octet is 8 bits, so use the place values 128, 64, 32, 16, 8, 4, 2, 1. Keeping octets separate means each conversion is small.
2. **192** = 128 + 64, so bits 128 and 64 are on: `11000000`.
3. **168** = 128 + 32 + 8, so `10101000`.
4. **10** = 8 + 2, so `00001010`. Pad with leading zeros to a full 8 bits, because each octet occupies exactly 8 bit positions.
5. **37** = 32 + 4 + 1, so `00100101`.
6. **Concatenate:** `11000000 10101000 00001010 00100101`, which is 32 bits. In hexadecimal this is `C0 A8 0A 25`.
7. **As one integer:** $192\cdot 16{,}777{,}216 + 168\cdot 65{,}536 + 10\cdot 256 + 37 = 3{,}232{,}238{,}117$.

Going back is the reverse. Cut the 32 bits into four groups of 8 and read each group as a decimal.

> [!question] Faded Example  
> Convert **203.0.113.9** to 32-bit binary. The first octet is done for you: 203 = 128 + 64 + 8 + 2 + 1 → `11001011`. Do the other three.

> [!check]- Answer & Why  
> **0** → `00000000`. **113** = 64 + 32 + 16 + 1 → `01110001`. **9** = 8 + 1 → `00001001`.  
> Full address: `11001011 00000000 01110001 00001001`.  
> The 0 octet must still be written as eight zeros. Dropping them would shift every later octet and change the number.

### First-Principles Mechanism & Misconceptions

#### The network/host split

Cut the 32 bits at some position. The bits to the left are the **network part**, which names a group of devices that are close together. The bits to the right are the **host part**, which names one device within that group. Every device in the same group has an identical network part and a different host part.

Because of this, a router does not need to remember each device. It remembers *"anything whose leading bits are X goes this way"*, and one such entry covers every host part beneath it. This is the second job of hierarchy: **routers store network parts, not hosts**.

```mermaid
graph TD
  R["Router list: one entry per network part"]
  R --> N1["Network part 10101100.00010000.0000"]
  R --> N2["Network part 11000000.10101000.00001010"]
  N1 --> H1["Host part 0101 10000010 - address 172.16.5.130"]
  N1 --> H2["Host part 0000 00000001 - address 172.16.0.1"]
  N1 --> H3["... 4096 host-part values in all"]
  N2 --> H4["Host part 00100101 - address 192.168.10.37"]
  N2 --> H5["... 256 host-part values in all"]
```

Here the router holds two entries but can reach thousands of devices. The number of host-part values is $2^{\text{host bits}}$: 12 host bits give $2^{12} = 4096$ combinations, and 8 host bits give $2^{8} = 256$. Which of those values are actually handed to devices is a later topic. How a device is told where the cut falls is also next unit's job. In this unit the cut position is simply stated.

#### Misconception 1: "The four octets are four unrelated numbers"

> [!question] Predict  
> What address comes immediately after **10.0.0.255**? Is **10.0.0.256** a valid address?

> [!check]- Answer & Why  
> The next address is **10.0.1.0**, and 10.0.0.256 is not valid.  
> **Refute.** If the octets were independent, 255 + 1 would just be 256. It cannot be, because 256 needs 9 bits and an octet has only 8.  
> **Repair.** The address is one integer, so addition carries across octets like an odometer. $10\cdot2^{24}+255 = 167{,}772{,}415$, and adding 1 gives $167{,}772{,}416 = 10\cdot2^{24}+1\cdot2^{8}$, which is 10.0.1.0. Consecutive addresses differ by 1 as integers, and the dots do not break that.

#### Misconception 2: "The network/host boundary always falls between octets"

> [!question] Predict  
> Suppose the network part of **172.16.5.130** is its first 20 bits. Does the boundary fall on a dot? Write the 32 bits and mark the cut.

> [!check]- Answer & Why  
> `10101100 00010000 0000|0101 10000010`. The cut falls **inside** the third octet, after its first 4 bits.  
> **Refute.** Dots are a writing convenience for humans. Nothing about the hardware or the routing logic respects them.  
> **Repair.** The boundary is a position among the 32 bits, anywhere from 1 to 31. The network part here is `10101100 00010000 0000` and the host part is the 12 bits `0101 10000010` (decimal 1410). Notice that **172.16.5.x and 172.16.9.x look different in decimal but share this network part**. Both have third octets whose top four bits are `0000` (5 = `00000101`, 9 = `00001001`).

### Contrasting Cases

| Case | Address | Where the cut falls | Network part | Host part | Lesson |
| --- | --- | --- | --- | --- | --- |
| A | 192.168.10.37 | After bit 24 (a dot) | `11000000 10101000 00001010` | `00100101` | Looks like "three octets plus one", the easy case |
| B | 172.16.5.130 | After bit 20 (inside an octet) | `10101100 00010000 0000` | `0101 10000010` | Cut ignores the dots |
| C | 10.1.2.3 | After bit 8 (a dot) | `00001010` | `00000001 00000010 00000011` | Big network, huge host part ($2^{24}$ values) |
| **Non-example** | MAC 00:1A:2B:3C:4D:5E | MAC has a vendor prefix of 24 bits | Prefix says *who made the card* | Rest says *which card* | Leading bits carry no location, so there is nothing to summarize |

Cases A and C show that a boundary on a dot is possible but not required. Case B shows it can fall anywhere. The non-example is the spiral link to ch03.it02: a MAC's leading bits name the manufacturer, and two cards from one vendor can sit in opposite cities. That is why a switch must learn each MAC individually, while a router can summarize many IP addresses with one entry.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Convert **10.20.30.40** to 32-bit binary, and state why each octet cannot exceed 255.

> [!check]- Answer & Why  
> 10 = `00001010`, 20 = `00010100`, 30 = `00011110`, 40 = `00101000`. The address is `00001010 00010100 00011110 00101000`.  
> An octet is 8 bits, so it holds $2^8 = 256$ values, 0 to 255. 256 would need a ninth bit.

> [!question] 2. Discrimination  
> The network part is the first 20 bits. Which of these share a network part with **172.16.5.130**: (a) 172.16.12.1, (b) 172.16.17.1, (c) 172.16.0.200? Hint: only the top 4 bits of the third octet matter.

> [!check]- Answer & Why  
> **(a) and (c) share it; (b) does not.**  
> The top 4 bits of 5 (`00000101`) are `0000`. For 12 (`00001100`) they are `0000`, a match. For 17 (`00010001`) they are `0001`, no match. For 0 (`00000000`) they are `0000`, a match. The first two octets match in all three cases (172.16).

> [!question] 3. Novel transfer  
> A site's addresses share their first 16 bits and vary in the last 16. (a) How many distinct host-part values exist? (b) How many router entries are needed to reach all of them if the router uses the network part? (c) How many if it stored every host?

> [!check]- Answer & Why  
> (a) $2^{16} = 65{,}536$. (b) **One** entry, covering the shared first 16 bits. (c) **65,536** entries, one per host.  
> The hierarchy turns a count that grows with the number of hosts into a count that grows with the number of networks.

> [!question] 4. Spiral link  
> Why can a switch not use one table entry to cover "all MACs from the same vendor" the way a router covers a whole network?

> [!check]- Answer & Why  
> A MAC's first 24 bits name the manufacturer, not a place. Devices sharing that prefix may be on different links in different locations, so no single "go this way" answer fits them. The switch therefore learns and stores each MAC separately. IP addresses are assigned by location, so shared leading bits mean "nearby", and a router can summarize.

### Retention Anchors

- **Primitive:** an IPv4 address is one 32-bit integer. Dotted decimal is four octets, each 0–255, with the first octet most significant.
- **Conversion:** each octet is 8 bits, so convert octet by octet (place values 128 to 1), keep eight digits each, and concatenate. Reverse by cutting into groups of 8.
- **Causal edge:** shared leading bits (network part) + differing trailing bits (host part) → one router entry covers many hosts → the router's list tracks the number of networks, not the number of devices.
- **Contrast:** MAC leading bits = vendor (no location, flat). IP leading bits = network (location, hierarchical).
- **Refuted:** the octets are *not* independent numbers (carries cross dots: 10.0.0.255 + 1 = 10.0.1.0). The network/host boundary does *not* have to fall on a dot (172.16.5.130 can cut inside the third octet).
- **Next:** ch04.it02 shows how a device is told where the cut falls.
