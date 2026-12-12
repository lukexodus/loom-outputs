## IPv6 neighbor discovery, autoconfiguration, and dual stack

### Advance Organizer

**Where this fits.** In the last two units you met two ideas that collide here:

- **IPv6 addresses and header** (ch06.it03): 128-bit addresses, a fixed 40-byte header, a hop limit that works like TTL, and no broadcast in the header design.
- **ARP** (ch05.it05): an IPv4 host broadcasts "who has this IP?", and the owner replies with its MAC so the sender can build the Ethernet frame.

**The problem.** ARP is an IPv4-only protocol, so an IPv6 host still has to do three jobs without it:

1. Find a neighbor's MAC address. A **neighbor** is any node on the same link.
2. Get its own address and find its gateway, ideally with no server to configure it.
3. Keep working while its IPv4 and IPv6 paths may not be equally healthy. A host with both is called **dual stack**.

**Terms to pre-train:**

- **ICMPv6:** ICMP for IPv6, identified by Next Header value 58 in the IPv6 header. It carries errors, ping, and the new messages below.
- **Multicast group:** an address that many nodes can choose to listen to, so a message reaches only those who subscribed, not everyone.
- **On-link:** a destination reachable directly on the same link, with no router in between.

> **Accuracy note.** The message types, constants, and recommended timer values below come from my recall of RFC 4861 (Neighbor Discovery), RFC 4862 (SLAAC), RFC 8305 (Happy Eyeballs v2), and RFC 4890 (ICMPv6 filtering). I did not retrieve them in this session, so I cannot verify them against the documents. Statements about specific operating-system behavior are labeled where I am less sure.

> [!question] Entry Prediction  
> A laptop joins a network. It has no address, there is no broadcast to shout on, and no one has typed in a gateway. Predict how it could (a) get an address, (b) learn who the gateway is, and (c) learn a neighbor's MAC. Commit to a guess before opening the answer.

> [!check]- Answer & Why  
> The host can invent a private, link-only address from its own MAC or a random number. It then asks "any routers here?" to a multicast group that only routers listen to. A router answers with the network prefix to use and its own address as the gateway. For a neighbor's MAC, the host sends a question to a multicast group derived from the target address, so only a few machines wake up. Every step uses ICMPv6 messages that stay on one link.

---

### Intuition to Formalism (Concreteness Fading)

**Concrete: a new employee on an office floor.**

- There is no building-wide loudspeaker, because broadcast is gone.
- Each desk listens to a small intercom channel named after the last digits of its desk number. To reach desk 4217 you call channel "17", and only desks ending in 17 hear it. This is the **solicited-node multicast** idea.
- The floor manager posts notices on a board every few minutes, and a newcomer can also ask the manager directly. The notice says "this floor's street name is X". The newcomer then picks a desk number and writes street name plus desk number as their address. This is the router advertisement and autoconfiguration idea.

**Representational: the five Neighbor Discovery messages.** Together these are **Neighbor Discovery Protocol (NDP)**, built on ICMPv6.

| Type | Name | Typically sent to | Meaning | ARP analogue |
| --- | --- | --- | --- | --- |
| 133 | Router Solicitation (RS) | all-routers group `ff02::2` | "Any routers here?" | none |
| 134 | Router Advertisement (RA) | all-nodes group `ff02::1`, or the asker directly | "Prefix is P, I am a gateway, here are the flags" | none |
| 135 | Neighbor Solicitation (NS) | solicited-node group (or the neighbor itself, to recheck) | "Who owns this address? Tell me your MAC" | ARP request |
| 136 | Neighbor Advertisement (NA) | the asker (or all-nodes if unsolicited) | "That is me, my MAC is M" | ARP reply |
| 137 | Redirect | the host | "There is a better first hop for that destination" | none |

**The solicited-node address.** Take the fixed prefix `ff02::1:ff00:0/104` and append the **last 24 bits** (the last 6 hex digits) of the unicast address.

- Unicast address `2001:db8:1::5e:7f21` ends in the hex digits `5e7f21`.
- Its solicited-node group is `ff02::1:ff5e:7f21`.
- Ethernet maps IPv6 multicast addresses to MACs beginning `33:33`, followed by the last 32 bits of the group address. Here that is `33:33:ff:5e:7f:21`, so only network cards subscribed to that MAC pay attention.

Few hosts share any given 24-bit tail, so this is far quieter than ARP's "interrupt everyone".

---

### First-Principles Mechanism & Misconceptions

**Worked Example: one host from cable-in to first off-link packet.** Assume Ethernet, a MAC of `00:1a:2b:3c:4d:5e`, and a router that advertises `2001:db8:1::/64`.

```mermaid
sequenceDiagram
    participant H as Host
    participant R as Router
    Note over H: 1. Build tentative link-local address fe80::...
    H->>R: 2. NS for own tentative address (source unspecified, DAD)
    Note over H: silence for about 1 s means address is unique
    H->>R: 3. RS to all-routers group ff02::2
    R->>H: 4. RA with prefix, flags, router lifetime, router MAC
    Note over H: 5. SLAAC = prefix + interface ID, then DAD again
    Note over H: 6. Default gateway = router's link-local source address
    H->>R: 7. NS for a neighbor's MAC (only when needed)
    R->>H: 8. NA with the MAC, cached in neighbor cache
```

**Step 1: invent a link-local address.** A **link-local address** is valid only on one link and is never forwarded by routers. It is `fe80::` plus a 64-bit **interface identifier**. One classic way to build the identifier is **EUI-64**:

- Split the MAC in half and insert `ff:fe` in the middle: `00:1a:2b : ff:fe : 3c:4d:5e`.
- Flip the "universal/local" bit with XOR. That is the bit of value `0x02` in the first byte, next to the unicast/multicast bit you already know: $0x00 \oplus 0x02 = 0x02$.
- The result is `021a:2bff:fe3c:4d5e`, so the address is `fe80::21a:2bff:fe3c:4d5e`.

Many modern systems use random or hashed identifiers instead, to avoid exposing the MAC (RFC 7217 and RFC 8981 describe such schemes). [Unverified] Which one a given OS uses by default depends on the OS and its configuration.

**Step 2: Duplicate Address Detection (DAD).** The host cannot be sure no one else picked the same address. It sends an NS with source `::` (the unspecified address, because it does not own an address yet) to the solicited-node group of the address it wants to check.

- If anyone answers, or someone else sends an NS for the same target, the address is a duplicate and is not used.
- If there is silence for the default wait (RFC 4861 timer: 1000 ms, one probe), the address becomes usable.

**Steps 3 to 6: find the router and form the global address.**

- The host sends an RS and gets an RA back. Routers also send RAs periodically without being asked.
- The RA's **prefix option** carries the prefix and two key flags:
  - **A (autonomous):** the host may build its own address from this prefix.
  - **L (on-link):** destinations in this prefix are directly reachable on this link.
- The RA header carries the **router lifetime**, how long this router may serve as a default gateway. Zero means it is not a gateway.
- It also carries the **M** and **O** flags, which tell the host to use a separate configuration service (DHCPv6) for addresses (M) or for other settings (O).
- This is **SLAAC** (Stateless Address Autoconfiguration): on Ethernet the host appends its 64-bit interface identifier to the 64-bit prefix and runs DAD on the result.
- The **default gateway is the router's link-local address**, taken from the RA's source address. So the gateway is an `fe80::` address, not a global one.

> **Illustrative output** (constructed for teaching, not captured from a real machine; commands are Linux):
>
> 
>
```
$ ip -6 addr show dev eth0
    inet6 2001:db8:1:0:b1c2:3d4e:5f60:7182/64 scope global
    inet6 fe80::21a:2bff:fe3c:4d5e/64 scope link
$ ip -6 neigh show dev eth0
fe80::1 lladdr 00:11:22:33:44:55 router REACHABLE
```
>
> The global address carries a random-looking identifier. The neighbor cache lists the router with its MAC and a state.

**Why the neighbor cache has states.** ARP entries simply age out. NDP also confirms that a neighbor is still reachable. A freshly confirmed entry is `REACHABLE` (the base timer is 30 s). It then goes `STALE`, meaning "usable, but recheck when traffic needs it". It then waits briefly (`DELAY`) and probes with a unicast NS (`PROBE`). If there is no answer, the entry is removed.

**Why NDP is trustworthy-ish: hop limit 255.** Every NDP message is sent with hop limit 255, and receivers discard anything else. Routers decrement the hop limit, so a message that crossed a router can never arrive as 255. This proves the sender is on the same link.

**Faded Example 1 (solicited-node group).** Address `2001:db8:1::abcd:1234`. Step 1 is done for you: the last two groups are `abcd` and `1234`, so the last 6 hex digits are `cd1234`. Now write the solicited-node group.

> [!question] Your turn: complete the address  
> Using the prefix `ff02::1:ff00:0/104`, write the solicited-node multicast address, then the Ethernet multicast MAC.

> [!check]- Answer & Why  
> The group is `ff02::1:ffcd:1234`. The prefix supplies the `ff`, and the 24 bits `cd1234` fill the rest, giving the final 32 bits `ffcd:1234`. The MAC is `33:33` plus the last 32 bits, `ff:cd:12:34`, so `33:33:ff:cd:12:34`. Only cards subscribed to that MAC wake up, which is why this is quieter than broadcast.

**Faded Example 2 (EUI-64).** MAC `52:54:00:12:34:56`. Step 1 is done for you: insert `ff:fe` in the middle, giving `52:54:00:ff:fe:12:34:56`. Now flip the universal/local bit.

> [!question] Your turn: finish the link-local address  
> Compute $0x52 \oplus 0x02$, assemble the 64-bit identifier, and write the compressed `fe80::` address.

> [!check]- Answer & Why  
> $0x52 = 01010010_2$. XOR with $00000010_2$ gives $01010000_2 = 0x50$. The identifier is `5054:00ff:fe12:3456`. Dropping leading zeros in each group gives `fe80::5054:ff:fe12:3456`. XOR works because it toggles exactly one bit and is reversible: XORing again recovers the original byte.

**Misconception 1: "Filtering all ICMPv6 is safe hardening."**

- **Predict.** Many administrators block IPv4 ICMP out of habit, so the natural prediction is that blocking ICMPv6 is the same harmless move.
- **Refute.** NDP is ICMPv6. Block types 133 to 137 and hosts cannot resolve neighbors, learn the gateway, or run DAD. IPv6 routers never fragment, so a router that finds a packet too big for the next link must send an ICMPv6 **Packet Too Big** (type 2) message. If it is filtered, the sender never learns to shrink its packets. This is the PMTU black hole from earlier, made more likely because there is no fragmentation fallback. Destination Unreachable (type 1) is also ICMPv6, so filtering it removes the fast failures that make fallback quick (next section).
- **Repair.** Filter selectively. RFC 4890 is the IETF guidance on which ICMPv6 messages a firewall should let through. As I recall it, NDP on the local link, Packet Too Big, Destination Unreachable, Time Exceeded, and Parameter Problem must pass. Echo (ping) is the one that is more of a local policy choice.

---

### Contrasting Cases

**Cases for autoconfiguration.** The same host hears different RAs:

| Case | RA contents | Result |
| --- | --- | --- |
| A | prefix `2001:db8:1::/64`, A=1, L=1, router lifetime > 0 | Host builds a global address and uses the router as default gateway |
| B | same prefix, A=1, L=1, **M=1** | Host is told to use DHCPv6 for addresses (it may still be told to run SLAAC for the prefix, depending on the A flag and OS) |
| C | prefix with **A=0**, L=1 | No SLAAC address is built, but that prefix is on-link, so neighbors in it are reached directly |
| D (non-example) | no RA ever arrives | Host has only `fe80::`. It can talk to on-link neighbors but has no global address and no default gateway |

Case D is not "IPv6 turned off". The host is functioning, but only on its own link.

**Cases for dual stack.**

| Case | What the IPv6 path does | What a naive try-IPv6-first client sees |
| --- | --- | --- |
| X | works | connects normally |
| Y | fails **loudly**: a router returns ICMPv6 Destination Unreachable, or the OS reports no route | immediate error, so fallback is fast |
| Z | fails **silently**: packets vanish and nothing comes back | waits for its own timeout (varies by OS and settings, often many seconds) before trying IPv4 |
| non-example | IPv4-only host | there is no second option to fall back to, so nothing to race |

---

### First-Principles Mechanism & Misconceptions (dual stack)

**Concrete idea.** A name can map to both IPv6 addresses (**AAAA** records) and IPv4 addresses (**A** records). A dual-stack host has to pick, and picking wrongly is costly when IPv6 is broken in a silent way.

**Happy Eyeballs (RFC 8305)** turns the choice into a short race instead of a sequential wait:

1. Send the AAAA and A queries at once.
2. If the A answer arrives first, wait a small **Resolution Delay** (recommended 50 ms) for the AAAA answer before proceeding without it.
3. Order the addresses, preferring IPv6 first and interleaving families.
4. Start an attempt with the first address. If it has not succeeded within the **Connection Attempt Delay** (recommended 250 ms), start the next attempt **without cancelling the first**.
5. The first attempt to succeed wins and the others are cancelled.

**Worked Example: silent IPv6 failure (case Z).** Assume both DNS answers arrive by $t = 40$ ms, the IPv4 connect takes 20 ms, and the delay is 250 ms.

| Time (ms) | Event |
| --- | --- |
| 0 | both DNS queries sent |
| 40 | answers in, IPv6 attempt starts, nothing comes back |
| 290 | $40 + 250$: the delay timer fires, the IPv4 attempt starts |
| 310 | IPv4 connect completes |

So the user waits about 310 ms instead of about 60 ms. That is a slow connect, not a failure. With loud failure (case Y), an ICMPv6 error at 45 ms would start IPv4 at once and finish near 65 ms. The silent version is slower precisely because nothing tells the client to give up.

**Misconception 2: "A host with a broken IPv6 path fails immediately and visibly."**

- **Predict.** A broken path means errors and a failed page.
- **Refute.** On a dual-stack host with Happy Eyeballs, the IPv4 attempt rescues the connection, so nothing fails. The only visible symptom is delay. A client that tries addresses one after another without racing can wait far longer, and whether a program races is a property of that program and its library.
- **Repair.** Model it as "silence plus a timer". Broken IPv6 on a dual-stack host often shows up as **slow connects**, intermittent sluggishness, or long pauses, rather than clean failure. Telling which family is at fault is the diagnosis work of the next unit (ch06.it05).

> [!question] Faded Example: change one number  
> Same setup, but the A answer arrives at 10 ms and the AAAA answer is slow, arriving at 100 ms. The IPv4 connect takes 30 ms and the Resolution Delay is 50 ms. When does the first connection succeed, and which family wins?

> [!check]- Answer & Why  
> The host waits up to $10 + 50 = 60$ ms for the AAAA answer. It has not arrived, so the IPv4 attempt starts at 60 ms and completes at $60 + 30 = 90$ ms. IPv4 wins and the AAAA answer is irrelevant. The Resolution Delay stops a slow IPv6 DNS answer from holding up the connection.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From cable-in to the first packet to an off-link destination, list the NDP messages in order and say what each accomplishes. Where does the default gateway's address come from, and what kind of address is it?

> [!check]- Answer & Why  
> (1) The host forms a tentative link-local address. (2) It sends an NS with source `::` to the solicited-node group of that address (DAD), and silence for about 1 s makes the address usable. (3) It sends an RS to the all-routers group. (4) A router replies with an RA carrying the prefix, A/L flags, router lifetime, and its MAC. (5) The host builds a global address by SLAAC and runs DAD on it. (6) The gateway is the RA sender's source address, which is link-local (`fe80::...`). (7) NS/NA resolve a neighbor's MAC on demand. The order matters: each step supplies what the next needs, since no router is found before a usable source address exists.

> [!question] 2. Discrimination  
> A capture shows two NS packets. One has source `::` and destination `ff02::1:ff3c:4d5e`. The other has source `2001:db8:1::10` and destination `ff02::1:ff5e:7f21`. Which is DAD and which is address resolution? Separately, an NS arrives with hop limit 64. What should the receiver do?

> [!check]- Answer & Why  
> The first, with source `::`, is DAD: the sender has no address yet, so it uses the unspecified address. The second, from a real address, is ordinary resolution asking who owns the target. The hop-limit-64 message should be discarded. NDP messages must arrive with hop limit 255, and any value lower means the message was forwarded by a router and did not originate on this link.

> [!question] 3. Novel transfer  
> An RA arrives with a valid prefix, A=1, and **router lifetime 0**. What can the host reach over IPv6, and how would a try-IPv6-first client behave when it needs an off-link IPv6 destination?

> [!check]- Answer & Why  
> The host builds a global address and, if L=1, reaches on-link neighbors in that prefix. With lifetime 0 the router is not a default gateway, so there is no path to off-link destinations. [Inference, from standard host behavior] The OS typically reports "network unreachable" locally and instantly, so this is a loud failure like case Y and the client falls back to IPv4 quickly. The point is that "no path configured" and "path configured but silently dropping" produce very different symptoms.

> [!question] 4. Spiral link (ICMP: errors, echo, ping, traceroute)  
> A site filters all ICMPv6 except echo. Pings to a server succeed, but large downloads stall. Explain why, using what you know about IPv6 fragmentation.

> [!check]- Answer & Why  
> A ping reply only proves that small echo packets get through in both directions. IPv6 routers do not fragment, so a router facing a packet too big for the next link must return Packet Too Big (type 2). The filter drops it, so the sender never learns the smaller size and keeps sending packets that die silently. Small packets work and large ones hang, which is the PMTU black hole.

---

### Retention Anchors

**Primitives**

- NDP = five ICMPv6 messages: RS (133), RA (134), NS (135), NA (136), Redirect (137).
- Solicited-node group = `ff02::1:ff` + last 24 bits of the address.
- Link-local = `fe80::` + 64-bit identifier. It is valid on one link only.
- RA = prefix + A/L flags + router lifetime + M/O flags.
- SLAAC = prefix + own interface identifier, then DAD.
- Happy Eyeballs = parallel DNS, staggered attempts (Resolution Delay 50 ms, Connection Attempt Delay 250 ms), first success wins.

**Causal edges**

- No broadcast in IPv6, so ARP is replaced by NS/NA on small multicast groups.
- Routers decrement the hop limit, so NDP at 255 proves the sender is on-link.
- RA gives the prefix and the gateway, so SLAAC needs no server.
- No router fragmentation, so Packet Too Big must get through.
- Silent IPv6 loss plus a staggered timer means slow connects, not errors.

**Refuted misconceptions**

- "Filtering all ICMPv6 is safe" is wrong. It breaks NDP, path MTU discovery, and fast failure signals.
- "Broken IPv6 fails immediately and visibly" is wrong. On a dual-stack host it more often appears as delay, because the IPv4 fallback hides the break.
