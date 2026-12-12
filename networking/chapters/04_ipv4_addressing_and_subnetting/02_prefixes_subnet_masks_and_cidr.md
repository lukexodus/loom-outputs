## Prefixes, subnet masks, and CIDR

### Advance Organizer

**Goal.** Given an IPv4 address and a prefix length such as `/26`, you will compute three things by hand and in code: the **network address**, the **broadcast address**, and the **usable host range**.

**Two things you already have.**

- From ch04.it01: an IPv4 address is one 32-bit number, written as four bytes in dotted decimal. Here a byte is often called an **octet**, meaning "8 bits". The first octet is the most significant, which is network byte order.
- From ch00.it02: AND with a mask keeps the bits where the mask has a 1 and forces the other bits to 0. OR with a 1 forces a bit to 1.

**When you use this procedure.** You use it whenever you read `10.0.0.0/16` in a cloud console, `192.168.10.150/26` in an interface configuration, or an address range in a firewall rule. It answers one question: *where does the network part of this address end and the host part begin?*

> [!question] Entry Prediction  
> An interface is configured with address `192.168.10.150` and mask `255.255.255.192`. AND the two numbers octet by octet, writing the last octet in binary. Which octets change, and what is the result?

> [!check]- Answer & Why  
> The result is `192.168.10.128`. Only the last octet changes.
>
> The first three mask octets are `255`, which is `11111111`. AND with all ones keeps every bit, so `192`, `168`, and `10` survive unchanged.
>
> The last octet is the interesting one:
>
|  | binary | decimal |
| --- | --- | --- |
| address | `10010110` | 150 |
| mask | `11000000` | 192 |
| AND | `10000000` | 128 |
>
> You cannot get this by subtracting or rounding in decimal. The mask works on individual bits, so you have to work in binary. The rest of this unit explains what that AND result means.

### Conceptual Why + Worked Example

#### Concrete: a phone number has a built-in split

In a phone number, the leading digits pick a region or exchange, and the remaining digits pick one line inside it. Everyone in the same region shares the same leading digits.

An IPv4 address works the same way. The leading bits say *which network*, and the remaining bits say *which device on that network*. You met this split as "network part vs host part". The one thing you were missing is a way to say exactly where the split is.

#### Representational: prefix length and mask

The **prefix length** `/n` says that the **first n bits** are the network part. The remaining $32 - n$ bits are the host part.

A **subnet mask** is the same information written as a 32-bit number: $n$ ones followed by $32 - n$ zeros. For `/26` the mask is 26 ones and 6 zeros:

```
11111111.11111111.11111111.11000000  =  255.255.255.192
```

A mask octet that is only partly filled with ones takes one of a few values:

| leading ones in the octet | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| octet value | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |

Some common prefixes:

| prefix | mask | where the split falls |
| --- | --- | --- |
| `/8` | 255.0.0.0 | after octet 1 |
| `/16` | 255.255.0.0 | after octet 2 |
| `/20` | 255.255.240.0 | 4 bits into octet 3 |
| `/24` | 255.255.255.0 | after octet 3 |
| `/26` | 255.255.255.192 | 2 bits into octet 4 |

**CIDR** (Classless Inter-Domain Routing) is the name for letting `n` be *any* number from 0 to 32. Earlier addressing schemes fixed the split at 8, 16, or 24. CIDR, introduced in the early 1990s, made the split point free so that address space could be handed out in better-fitting pieces.

> **Misconception check: "the mask hides hosts."** The mask hides nothing. Every bit of the address is still there, fully visible. The mask is a **stencil** that marks which bit positions belong to the network name. A 1 means "this position is part of the network", and a 0 means "this position is for telling hosts apart".
>
> Doing AND with the mask is just a calculation. It zeroes the host positions so that what is left is the network's name.

#### Worked example: `192.168.10.150/26`

The diagram shows the split. The three octets before the last one are entirely network bits. In the last octet, the first 2 bits are network bits and the remaining 6 are host bits.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 245" role="img" aria-label="(svg_diagram) Address 192.168.10.150 split at bit 26 into network and host parts, with last-octet mask, network, and broadcast rows" font-family="monospace" font-size="13" fill="currentColor">  
 <title>(svg_diagram) 192.168.10.150/26: network bits vs host bits, and how the last octet changes</title>  
   
 <text x="262" y="18" text-anchor="middle">network part: first 26 bits</text>  
 <text x="557" y="18" text-anchor="middle">host part: last 6 bits</text>  
 <line x1="20" y1="28" x2="505" y2="28" stroke="currentColor" stroke-width="2" opacity="0.7" />  
 <line x1="505" y1="28" x2="610" y2="28" stroke="currentColor" stroke-width="2" opacity="0.7" />  
   
 <rect x="20" y="40" width="140" height="36" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="170" y="40" width="140" height="36" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="320" y="40" width="140" height="36" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="470" y="40" width="35" height="36" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="505" y="40" width="105" height="36" fill="`#f59e0b`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <text x="90" y="63" text-anchor="middle">192</text>  
 <text x="240" y="63" text-anchor="middle">168</text>  
 <text x="390" y="63" text-anchor="middle">10</text>  
 <text x="540" y="63" text-anchor="middle">150</text>  
   
 <line x1="470" y1="76" x2="470" y2="100" stroke="currentColor" stroke-opacity="0.4" />  
 <line x1="610" y1="76" x2="610" y2="100" stroke="currentColor" stroke-opacity="0.4" />  
   
 <rect x="470" y="100" width="35" height="28" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="505" y="100" width="105" height="28" fill="`#f59e0b`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="470" y="134" width="35" height="28" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="505" y="134" width="105" height="28" fill="`#f59e0b`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="470" y="168" width="35" height="28" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="505" y="168" width="105" height="28" fill="`#f59e0b`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="470" y="202" width="35" height="28" fill="`#3b82f6`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
 <rect x="505" y="202" width="105" height="28" fill="`#f59e0b`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.6" />  
   
 <text x="478.75 496.25 513.75 531.25 548.75 566.25 583.75 601.25" y="119" text-anchor="middle">10010110</text>  
 <text x="478.75 496.25 513.75 531.25 548.75 566.25 583.75 601.25" y="153" text-anchor="middle">11000000</text>  
 <text x="478.75 496.25 513.75 531.25 548.75 566.25 583.75 601.25" y="187" text-anchor="middle">10000000</text>  
 <text x="478.75 496.25 513.75 531.25 548.75 566.25 583.75 601.25" y="221" text-anchor="middle">10111111</text>  
   
 <text x="20" y="119">last octet of address (150)</text>  
 <text x="20" y="153">last octet of mask (192)</text>  
 <text x="20" y="187">address AND mask = 128</text>  
 <text x="20" y="221">host bits set to 1 = 191</text>  
</svg>

**Step 1: Write the mask.** Here $n = 26$, so there are 26 ones. Three full octets use 24 ones, and 2 more ones start the fourth octet: `11000000`, which is 192. The mask is `255.255.255.192`.  
*Why:* the mask has to mark exactly the first 26 bit positions, so you count ones from the left.

**Step 2: Network address = address AND mask.** The first three octets are unchanged, and the last octet is `10010110 AND 11000000 = 10000000`, which is 128. The network address is `192.168.10.128`.  
*Why:* AND clears the 6 host bits and keeps the 26 network bits. Every address with the same 26 leading bits therefore produces the same result, and that result is the network's name. It is also the lowest address in the block.

**Step 3: Broadcast address = network address with all host bits set to 1.** The last octet becomes `10` followed by `111111`, which is `10111111 = 191`. The broadcast address is `192.168.10.191`.  
*Why:* this is the highest address with the same 26 network bits. A packet sent to it is addressed to **every host on this network**. It is reserved for that meaning, so it is not a single device.

**Step 4: Usable host range = everything strictly between them.** The range is `192.168.10.129` through `192.168.10.190`.  
*Why:* the network address names the network, and the broadcast address means "everyone". Neither one identifies a single device, so neither can be given to one. This refutes the second misconception: **not every address in a block can be assigned to a host.**

#### The same procedure as code

Spiral back to ch00.it04. An address is 4 bytes at offsets 0 to 3 of a buffer, most significant first. Shifting byte 0 left by 24, byte 1 by 16, byte 2 by 8, and byte 3 by 0 places each byte at its offset in one 32-bit integer. That is the same big-endian layout as network byte order.

```python
def to_int(addr_str):
    a, b, c, d = (int(x) for x in addr_str.split("."))
    return (a << 24) | (b << 16) | (c << 8) | d

def to_dotted(x):
    return ".".join(str((x >> shift) & 0xFF) for shift in (24, 16, 8, 0))

def subnet_info(addr_str, n):
    addr = to_int(addr_str)
    mask = (0xFFFFFFFF << (32 - n)) & 0xFFFFFFFF
    network = addr & mask
    broadcast = network | (~mask & 0xFFFFFFFF)
    return (to_dotted(mask), to_dotted(network), to_dotted(broadcast),
            to_dotted(network + 1), to_dotted(broadcast - 1))

print(subnet_info("192.168.10.150", 26))
# ('255.255.255.192', '192.168.10.128', '192.168.10.191',
#  '192.168.10.129', '192.168.10.190')
```

**Audit notes:**

- `0xFFFFFFFF << (32 - n)` pushes $32 - n$ zeros in from the right, which gives $n$ ones followed by zeros.
- Python integers have no fixed width, so `& 0xFFFFFFFF` keeps only the low 32 bits. This is remainder-and-wraparound arithmetic modulo $2^{32}$.
- `~mask` flips every bit, which is the host-bit stencil. Without the `& 0xFFFFFFFF`, Python would give a negative number.
- `(x >> shift) & 0xFF` is the shift-and-mask field extraction you already know. Here it extracts one octet.

### Faded Example

Now work a case where the split falls **inside the third octet**, so the changing octet is not the last one.

> [!question] Faded Example: `172.20.77.9/20`  
> **Step 1 (done for you).** $20 = 8 + 8 + 4$, so octets 1 and 2 are all ones and octet 3 has 4 leading ones: `11110000` = 240. Octet 4 is all zeros. The mask is `255.255.240.0`.
>
> **Step 2.** Write 77 in binary: `________`. AND it with `11110000`: `________`. That is ____ in decimal.
>
> **Step 3.** Write the network address: `172.20.___.___`.
>
> **Step 4.** Set the host bits to 1. In octet 3 that means the last 4 bits. Octet 4 is entirely host bits. Write the broadcast address: `172.20.___.___`.
>
> **Step 5.** Write the usable range, first to last: `____________` to `____________`.

> [!check]- Answer & Why
>
> - **Step 2:** $77 = 64 + 8 + 4 + 1 = $ `01001101`. AND `11110000` gives `01000000`, which is 64.
> - **Step 3:** The network address is `172.20.64.0`. The last octet's mask is all zeros, so AND clears it.
> - **Step 4:** In octet 3 the host bits become 1: `0100` followed by `1111` is `01001111 = 79`. Octet 4 becomes 255. The broadcast address is `172.20.79.255`.
> - **Step 5:** The range is `172.20.64.1` to `172.20.79.254`.
>
> *Why the result matters:* this block runs across **many** third-octet values, from 64 to 79. An address such as `172.20.65.0` or `172.20.70.255` lies strictly between the network address and the broadcast address, so it is a perfectly usable host. Ending in `.0` or `.255` does **not** make an address a network or broadcast address. Only the bit pattern in the host bits decides that.

### Boundary Conditions & Failure Modes

| What goes wrong | Why it happens | What to do |
| --- | --- | --- |
| Treating `.0` and `.255` as special in every network | That is true only when the split sits exactly at `/24`. The special values are "all host bits 0" and "all host bits 1", wherever the split is | Always find the host bits first, then decide |
| Reading `/26` as "26 hosts" | `n` counts **network bits**, not devices | Say it out loud: "the first 26 bits are the network" |
| Doing the AND in decimal | The mask acts on bits, and decimal hides which bits are set | Convert only the octet where the split falls; octets of 255 or 0 never need conversion |
| Assigning the network or broadcast address to a device | It is inside the block but reserved | Always check the candidate against your computed network and broadcast values |
| Mask with ones that are not contiguous, such as `255.255.0.255` | A prefix length cannot express it, and CIDR assumes $n$ ones then zeros | Treat it as invalid |
| `network + 1` and `broadcast - 1` as first and last usable | This holds only when there are at least 2 host bits, so $n \le 30$ | Prefixes `/31` and `/32` are special cases with their own rules, covered later |
| In C, `0xFFFFFFFF << 32` for `/0` | Shifting a 32-bit value by 32 is undefined behavior | Handle `n = 0` separately in languages with fixed-width integers |

A host that is configured with the wrong prefix length computes a different network address from the same address bits. Later units use this to decide which addresses count as neighbours.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> **(a)** By hand, for `192.168.44.200/27`: write the mask, the network address, the broadcast address, and the usable range.
>
> **(b)** From a blank file, write `subnet_info(addr_str, n)` so that it returns the mask, network, broadcast, first usable, and last usable addresses as dotted strings. State what it returns for part (a).

> [!check]- Answer & Why  
> **(a)**
>
> - **Mask:** 27 = 24 + 3, so the last octet has 3 leading ones: `11100000` = 224. The mask is `255.255.255.224`.
> - **Network:** $200 = 128 + 64 + 8 = $ `11001000`. AND `11100000` gives `11000000` = 192. The network address is `192.168.44.192`.
> - **Broadcast:** The 5 host bits become 1: `110` followed by `11111` is `11011111 = 223`. The broadcast address is `192.168.44.223`.
> - **Usable:** `192.168.44.193` to `192.168.44.222`.
>
> **(b)** The function is the same four steps as the worked example. Parse the address into an integer, build the mask, AND for the network, and OR with the inverted mask for the broadcast. The returned tuple is `('255.255.255.224', '192.168.44.192', '192.168.44.223', '192.168.44.193', '192.168.44.222')`.
>
> *Why:* building the mask, AND, and setting the host bits are the only three operations. Parsing and printing are just the shift layout from the byte buffer in both directions.

> [!question] Transfer  
> A ticket says: "The network address of our office block is `192.168.5.0/23`." Is `192.168.5.0` really the network address? Can a device be given that address?

> [!check]- Answer & Why  
> **No, it is not the network address, and yes, a device can use it.**
>
> $23 = 16 + 7$, so the third octet has 7 leading ones: `11111110` = 254. The mask is `255.255.254.0`.
>
> The third octet is $5 = $ `00000101`. AND `11111110` gives `00000100`, which is 4. The network address is `192.168.4.0`.
>
> The broadcast address sets the 1 host bit in octet 3 and all of octet 4: octet 3 becomes `00000101 = 5` and octet 4 becomes 255. The broadcast address is `192.168.5.255`.
>
> The usable range is `192.168.4.1` to `192.168.5.254`, and `192.168.5.0` is inside it. It is an ordinary host address.
>
> *Why:* the ticket author assumed "ends in `.0`" means "network address", which is only true when the split is at `/24`. The only reliable test is to compute AND with the mask and compare.

### Retention Anchors

**Decision triggers**

- See `/n`: the first $n$ bits are the network part. Find which octet the split falls in, and convert only that octet to binary.
- Need the network address: AND the address with the mask.
- Need the broadcast address: set all host bits of the network address to 1.
- Need a host address for a device: it must lie strictly between the network address and the broadcast address.

**Invariants**

- The mask is $n$ ones followed by $32 - n$ zeros. It is a stencil and hides nothing.
- Network address = lowest address in the block (host bits all 0). Broadcast = highest (host bits all 1).
- The network address and the broadcast address are reserved in the block. All the addresses between them are usable hosts.

**Common error traps**

- Reading `/26` as "26 hosts".
- Assuming `.0` and `.255` are always network and broadcast addresses.
- Doing the AND in decimal instead of binary on the split octet.
- Forgetting `& 0xFFFFFFFF` when inverting a mask in Python.
