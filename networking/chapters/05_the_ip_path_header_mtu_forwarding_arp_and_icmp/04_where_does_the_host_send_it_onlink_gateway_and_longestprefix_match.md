## Where does the host send it? On-link, gateway, and longest-prefix match

### Advance Organizer

**Goal.** Given a host's address, mask, and routing table, decide for any destination IP address (1) whether to deliver the packet directly or hand it to a gateway, (2) which gateway and which interface to use, and (3) write the code that makes that choice from a plain list of prefixes.

**Two terms first.** A **gateway** is a router on your own network that you give packets to when the destination is somewhere else. An **interface** is one network connection point on the host, such as a Wi-Fi card or an Ethernet port (`eth0`, `wlan0`).

**Prerequisites, in one sentence each.**

- *Subnet arithmetic (ch04.it03):* two addresses are on the same subnet when each ANDed with the mask gives the same network address.
- *IPv4 header anatomy (ch05.it01):* the destination-address field is written by the sender, and a router does not change it as the packet crosses the internet.

**When this applies.** Every time a host sends an IP packet, including replies. Applications never see this decision; the kernel makes it on every send.

**Spiral link (ch01.it05).** A name says *what*, an address says *where*, and a route says *how to get there*. This unit is the "how" for a host.

> [!question] Entry Prediction  
> Your laptop is `192.168.1.37` with mask `255.255.255.0`. It sends a packet to `10.20.5.9`, a server on a different network. Its table has these entries, written in this order:
>
> 1. `0.0.0.0/0` via `192.168.1.1`
> 2. `10.20.0.0/16` via `192.168.1.253`
>
> (a) What destination MAC address goes in the Ethernet frame: the server's, or someone else's? (b) The default route is listed first and matches everything. Which entry does the host use?

> [!check]- Answer & Why  
> **(a)** It is not the server's MAC. A MAC address only has meaning on one link (one physical or Wi-Fi segment), and the server is not on your link. The frame's destination MAC is the MAC of the chosen **next hop**, the gateway. The IP destination field still says `10.20.5.9`. This is the "per-hop link header changes, IP addresses stay" rule from the earlier chapters.
>
> **(b)** Entry 2 is used, via `192.168.1.253`. The host does not stop at the first match; it compares all matching entries and prefers the **most specific** one, the one with the longest prefix. Entry 1 matches too, but it is the least specific route possible. List order does not decide.

### Conceptual Why + Worked Example

#### What a routing table entry holds

A **routing table entry** has three parts:

| Part | Meaning |
| --- | --- |
| **Prefix** (with length) | Which destination addresses this entry covers, e.g. `10.20.0.0/16` |
| **Next hop** | The IP address of the gateway to hand the packet to, or *none*, meaning the destination is directly reachable |
| **Interface** | Which connection point to transmit from |

"Directly reachable" is called **on-link**: the destination is on the same subnet, so the host can put the packet on the wire addressed straight to it. When your host is configured with an address and mask, the operating system adds an on-link entry for that subnet automatically. Here that is `192.168.1.0/24` on `eth0`, with no next hop.

**Why a gateway exists.** Your host cannot know where every network on the internet is. Because addresses are hierarchical, it only needs to know "this subnet is mine; for everything else, ask the gateway." That short list is the table.

A **default route**, written `0.0.0.0/0`, has prefix length 0. Zero leading bits must agree, so it matches every address. It is the fallback: "if nothing more specific applies, use this gateway."

#### Why "longest" is the right winner

Every prefix that matches a destination agrees with its leading bits, so the matching prefixes are *nested*: the `/16` covers a smaller set of addresses than the `/8`, which covers a smaller set than `/0`. The longest match is the narrowest, most deliberately configured claim about that destination. It acts as an exception to the broader rule.

Destination `10.20.5.9` is `00001010.00010100.00000101.00001001` in binary:

| Route | Length | Leading bits that must agree | Matches? |
| --- | --- | --- | --- |
| `192.168.1.0/24` | 24 | `11000000.10101000.00000001` | No (starts `00001010`) |
| `10.0.0.0/8` | 8 | `00001010` | Yes |
| `10.20.0.0/16` | 16 | `00001010.00010100` | Yes |
| `0.0.0.0/0` | 0 | (none) | Yes |

The longest matching prefix is the `/16`.

```mermaid
flowchart TD
  A["Destination IP D"] --> B["For each route: does D AND mask equal the route prefix?"]
  B --> C["Keep only the routes that match"]
  C --> D2["Pick the match with the longest prefix length"]
  D2 --> E{"Does the chosen route have a next-hop gateway?"}
  E -- "No: on-link" --> F["Next hop is D itself. Frame goes to D's MAC."]
  E -- "Yes: via gateway G" --> G["Next hop is G. Frame goes to G's MAC. IP destination stays D."]
```

#### Worked example: one table, four destinations

The host is `192.168.1.37/24`. The table:

| # | Prefix | Next hop | Interface |
| --- | --- | --- | --- |
| 1 | `192.168.1.0/24` | none (on-link) | `eth0` |
| 2 | `10.0.0.0/8` | `192.168.1.254` | `eth0` |
| 3 | `10.20.0.0/16` | `192.168.1.253` | `eth0` |
| 4 | `0.0.0.0/0` | `192.168.1.1` | `eth0` |

**Destination `192.168.1.80`.** AND with `255.255.255.0` gives `192.168.1.0`, which matches entry 1 (length 24). Entry 4 also matches, but 24 beats 0. Entry 1 has no next hop, so the host deals with `192.168.1.80` itself. *Rationale: same-subnet test from ch04.*

**Destination `10.20.5.9`.** Entries 2, 3, and 4 match, with lengths 8, 16, and 0. Entry 3 wins, so the next hop is `192.168.1.253`. *Rationale: the narrowest claim wins.*

**Destination `10.99.1.1`.** AND with `255.255.0.0` gives `10.99.0.0`, which does not equal `10.20.0.0`, so entry 3 fails. Entries 2 and 4 match, and entry 2 wins. The next hop is `192.168.1.254`.

**Destination `8.8.8.8`.** Only entry 4 matches. The next hop is `192.168.1.1`. *Rationale: the default route catches everything nothing else claims.*

#### What the frame looks like

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="(svg_diagram) Frame destination MAC names the next hop; IP destination names the final target">  
<title>(svg_diagram) Same IP destination field, different frame destination MAC</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor" stroke="currentColor">  
<text x="10" y="20" stroke="none">On-link: destination 192.168.1.80</text>  
<rect x="10" y="30" width="330" height="44" fill="none" />  
<text x="175" y="57" text-anchor="middle" stroke="none">Ethernet dst MAC: MAC of 192.168.1.80</text>  
<rect x="340" y="30" width="290" height="44" fill="none" />  
<text x="485" y="57" text-anchor="middle" stroke="none">IP dst: 192.168.1.80</text>  
<text x="10" y="110" stroke="none">Off-link: destination 10.20.5.9, chosen next hop 192.168.1.253</text>  
<rect x="10" y="120" width="330" height="44" fill="none" />  
<text x="175" y="147" text-anchor="middle" stroke="none">Ethernet dst MAC: MAC of gateway 192.168.1.253</text>  
<rect x="340" y="120" width="290" height="44" fill="none" />  
<text x="485" y="147" text-anchor="middle" stroke="none">IP dst: 10.20.5.9</text>  
<text x="10" y="205" stroke="none">The MAC names the next hop on this link. The IP field names the final destination.</text>  
</g>  
</svg>

The routing decision picks *which IP address* is the next hop. How the host finds that next hop's MAC address is the next unit's topic. This unit ends once the next hop is chosen.

#### The same logic as code

Read this at audit level. Each route is `(prefix, length, nexthop, interface)`, and `None` as the next hop means on-link.

```python
def ip_to_int(s):
    a, b, c, d = (int(x) for x in s.split("."))
    return (a << 24) | (b << 16) | (c << 8) | d

def lookup(dest, routes):
    d = ip_to_int(dest)
    best = None                          # (length, nexthop, iface)
    for prefix, length, nexthop, iface in routes:
        mask = (0xFFFFFFFF << (32 - length)) & 0xFFFFFFFF
        if (d & mask) == ip_to_int(prefix):      # does it match?
            if best is None or length > best[0]: # is it more specific?
                best = (length, nexthop, iface)
    return best
```

The mask line builds `length` one-bits followed by zeros: shift all-ones left by the number of host bits, then trim to 32 bits. The comparison `length > best[0]` is why list order never matters: the loop visits every route and keeps the longest match.

### Faded Example

#### Part 1: table by hand

Host `192.168.1.37/24`, using the same four-entry table as above. Destination: `10.99.1.1`. Steps 1 and 2 are done for you; fill in the rest.

1. Entry 1 (`192.168.1.0/24`): AND with `255.255.255.0` gives `10.99.1.0`. Not equal to `192.168.1.0`, **no match**.
2. Entry 2 (`10.0.0.0/8`): AND with `255.0.0.0` gives `10.0.0.0`, **match**, length 8.
3. Entry 3 (`10.20.0.0/16`): ?
4. Entry 4 (`0.0.0.0/0`): ?
5. Winner, next hop, and the destination MAC the frame will carry: ?

> [!question] Fill in steps 3 to 5  
> Complete the three steps, then compare with the key.

> [!check]- Answer & Why  
> 3. AND with `255.255.0.0` gives `10.99.0.0`, which is not `10.20.0.0`, so **no match**. The second octet differs (99 vs 20).  
> 4. Mask `0.0.0.0` makes the AND result `0.0.0.0`, which equals the prefix, so **match**, length 0.  
> 5. Matches are entries 2 (length 8) and 4 (length 0). Entry 2 wins. The next hop is `192.168.1.254`, so the frame's destination MAC is that gateway's MAC. The IP destination remains `10.99.1.1`.
>
> The point is that matching and ranking are separate steps: collect every match, then rank by length.

#### Part 2: code

> [!question] Complete `deliver_to`  
> Using `lookup` above, fill in the two blanks. The function returns the IP address the host must hand the frame to, or `None` if there is nowhere to send it.
>
> 
>
```python
def deliver_to(dest, routes):
    best = lookup(dest, routes)
    if best is None:
        return None
    length, nexthop, iface = best
    return ____ if nexthop is None else ____
```

> [!check]- Answer & Why  
> `return dest if nexthop is None else nexthop`
>
> On-link (`nexthop is None`) means the destination itself is the next hop, so the frame goes straight to it. Otherwise the gateway is the next hop. In both cases the *next hop's* address determines the frame's destination MAC, never the final destination of an off-link packet. If `lookup` found nothing (no match and no default route), there is no next hop, so the function returns `None`.

### Boundary Conditions & Failure Modes

The procedure assumes the host's own address, mask, and table are correct. Typical breakages:

| Situation | What happens | Symptom |
| --- | --- | --- |
| Host mask too short (e.g. `/16` instead of `/24`) | Host believes off-subnet addresses are on-link and tries direct delivery; nobody answers | Nothing arrives for some destinations |
| Host mask too long (e.g. `/26` instead of `/24`) | Host sends real neighbors through the gateway | Odd, slow, or unreliable paths |
| No match and no default route | No next hop exists, so the host cannot send | Send fails immediately |
| Gateway is not itself on-link | The host cannot deliver directly to the gateway, so the route is unusable; operating systems normally refuse to install it | Route rejected, or traffic stuck |
| Two routes with the same prefix and length | Longest-prefix match cannot break the tie; a separate **metric** (lower is preferred) decides | Behavior depends on configuration |

**Coding trap.** In C, shifting a 32-bit value left by 32 is undefined. A `/0` route computes `32 - length = 32`, so special-case length 0 (mask = 0). Python's unbounded integers hide this, which is why the code above works unchanged.

**Misconception to discard.** "The first matching route wins" comes from firewall rule lists, which stop at the first hit. Routing tables work differently. You can read a host's table with `ip route` (Linux) or `route print` (Windows), but the order printed is not the order of decision.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A host is `172.16.4.20` with mask `255.255.252.0` (a `/22`). Its table:
>
> 1. `172.16.4.0/22`, on-link, `eth0`
> 2. `172.16.0.0/16` via `172.16.4.1`
> 3. `172.16.8.0/24` via `172.16.4.2`
> 4. `0.0.0.0/0` via `172.16.4.1`
>
> For each destination, give the winning entry and the next hop (or "direct"): (a) `172.16.7.200`, (b) `172.16.8.9`, (c) `172.16.12.5`, (d) `192.0.2.7`.

> [!check]- Answer & Why  
> A `/22` mask is `255.255.252.0`, so entry 1 covers `172.16.4.0` through `172.16.7.255`.
>
> **(a)** `172.16.7.200` falls inside that range, so entry 1 matches at length 22 and beats entries 2 and 4. The next hop is **direct**.  
> **(b)** `172.16.8.9` is outside entry 1. Entries 2 (16), 3 (24), and 4 (0) match. Entry 3 wins, so the next hop is **`172.16.4.2`**.  
> **(c)** `172.16.12.5` is outside entries 1 and 3. Entries 2 and 4 match, and entry 2 wins at length 16. The next hop is **`172.16.4.1`**. Entry 4 gives the same next hop here, so entry 2 changes nothing for this destination; that kind of overlap is common and harmless.  
> **(d)** `192.0.2.7` matches only the default. The next hop is **`172.16.4.1`**.
>
> The easy slip is (a): the `/22` mask makes `172.16.7.200` a neighbor, even though its third octet differs from the host's `4`.

> [!question] Transfer  
> A host is `192.168.1.37/24` with only two entries: `0.0.0.0/0` via `192.168.1.1`, and `203.0.113.9/32` via `192.168.1.2`. (Entry order in the file is the reverse of that.) (1) Where does a packet to `203.0.113.9` go, and what is the frame's destination MAC? (2) Where does a packet to `203.0.113.10` go? (3) What does a `/32` route say about the destination set it covers?  
> (Assume the usual automatic on-link entry for `192.168.1.0/24` also exists.)

> [!check]- Answer & Why  
> **(1)** Both entries match; the `/32` has length 32 against 0. The packet goes via `192.168.1.2`, and the frame's destination MAC is the MAC of `192.168.1.2`. The IP destination stays `203.0.113.9`.  
> **(2)** `203.0.113.10` differs in the last bits, so the `/32` fails. Only the default matches, so it goes via `192.168.1.1`.  
> **(3)** A `/32` fixes all 32 bits, so it covers exactly one address. It is the narrowest possible exception: "this one host takes a different path than everything else." The file's order did not matter, which confirms again that specificity decides, not position.

### Retention Anchors

**Decision triggers**

- Need to pick the next hop? AND the destination with each route's mask, keep matches, take the **longest prefix**.
- Chosen route has no next hop? The destination is **on-link**, so the next hop is the destination itself.
- Chosen route has a gateway? The next hop is that gateway, and **the frame's destination MAC is the gateway's**.
- Nothing more specific matches? The default route (`/0`) catches it.

**Invariants**

- The IP destination address in the packet never changes because of this decision; only the next hop's identity does.
- Every matching prefix is nested inside the next shorter one, so longer means narrower.
- Table order never decides the winner. Length decides, then metric for exact ties.

| Error trap | Correction |
| --- | --- |
| "Off-link, so I use the destination's MAC" | Use the **next hop's** MAC; the destination's MAC is not on your link |
| "First match wins" | **Most specific match** wins; order is irrelevant |
| "Default route is just another entry" | It is the zero-length prefix: matches all, loses to any other match |
| "Gateway can be anywhere" | The gateway must itself be on-link |
| Mask shift by 32 in C | Special-case length 0 |
