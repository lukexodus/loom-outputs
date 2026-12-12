## Loops, broadcast storms, and spanning tree

### Advance Organizer

**Where this fits.** Earlier in this chapter you learned how a switch works: it reads the *source* MAC address of every arriving frame and records "this address lives behind this port" in its MAC table. For a *destination* it knows, it forwards out one port. For a broadcast or unknown destination, it **floods**, meaning it sends a copy out every port except the one the frame arrived on.

**The problem this unit solves.** Network designers like redundancy: if one cable or switch dies, another path should take over. But redundant switch-to-switch cables create a **loop**, a closed circle of links. Flooding plus a loop is dangerous because Ethernet frames carry no expiry counter. This unit shows why that combination breaks a network and how switches avoid it by agreeing to switch off some ports on purpose.

**Next.** The following unit moves from wired switches to Wi-Fi, a shared and lossy link.

> [!question] Entry Prediction  
> Three switches A, B, C are joined in a triangle (A–B, B–C, C–A). A host on A sends **one** broadcast frame (for example, an ARP request asking "who has this address?"). All MAC tables behave as normal. Commit to a guess: when does the network become quiet again?
>
> - (a) Immediately, after each switch has seen the frame once.
> - (b) After a few hops, when the frame "expires".
> - (c) Never, unless something is unplugged.
>
> > [!check]- Answer & Why  
> > **(c).** Each switch floods the broadcast out every port except the arrival port, so the frame keeps passing around the triangle. Nothing in an Ethernet frame counts hops or expires, and no switch remembers "I already forwarded this one". The sections below trace this step by step.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: tracing one frame around a triangle

Host H is attached to switch A. H sends one broadcast. Trace each flood:

1. A floods it out its ports toward B and toward C (and to its host ports, not back to H).
2. B received it from A, so B floods it out its other inter-switch port, toward C. C does the same toward B.
3. B receives C's copy. It arrived on the port facing C, so B floods it out the port facing A. C does the same toward A.
4. A receives both copies and floods each one onward again. Back to step 2.

**Result:** one original frame became **two copies**, one circling clockwise and one counter-clockwise. Neither ever stops. Every lap also floods a copy out every host port on every switch.

#### Representational: the same trace as a diagram

```mermaid
graph LR
H["Host H"] -->|"1 broadcast in"| A["Switch A"]
A -->|"copy 1 clockwise"| B["Switch B"]
B -->|"copy 1 clockwise"| C["Switch C"]
C -->|"copy 1 clockwise"| A
A -->|"copy 2 counter-clockwise"| C
C -->|"copy 2 counter-clockwise"| B
B -->|"copy 2 counter-clockwise"| A
```

#### Abstract: the invariant

> **Rule.** A frame that is flooded into a cycle of switches has no mechanism that ever destroys it. Each switch is a store-and-forward hop that receives a whole frame, queues it, and sends it on. In a cycle, "send it on" never reaches a destination that discards it.

**Why IP is different.** An IP packet carries a TTL (time to live), a counter that every router decrements, so a looping packet dies. The Ethernet header has only destination MAC, source MAC, and EtherType. A switch does not look inside the payload at an IP TTL. An ARP broadcast has no IP header at all.

**What loops.** Only frames a switch floods: broadcasts, multicasts, and unicasts to a destination not yet in the MAC table. A unicast to a *known* address goes out one port and does not circulate.

### First-Principles Mechanism & Misconceptions

#### Why it gets worse: the arithmetic

Use the delay equation from earlier. Assume 1 Gb/s links and a 1,500-byte frame, which is $12{,}000$ bits:

$$
t_{\text{transmit}} = \frac{12{,}000\ \text{bits}}{10^{9}\ \text{bits/s}} = 12\ \mu s
$$

One lap of the triangle is 3 hops, so about $36\ \mu s$. This ignores propagation, processing, and queuing, so it is an approximation. A single copy therefore occupies a given link direction for $12$ of every $36\ \mu s$, about **one third** of its capacity. Each new broadcast adds another immortal copy in each direction. With about **three** copies circling each way, the links are full. Legitimate traffic now competes with the copies, queues fill, and frames are dropped. This is a **broadcast storm**.

With more cables, copies multiply. A switch with three or more inter-switch ports turns one arriving copy into two or more outgoing copies, so the count grows with every hop. In the triangle, each switch has only two such ports, so a copy only moves on.

#### Second symptom: MAC-table flapping

A switch **learns** from each frame's source address, overwriting the old entry. In a loop, a frame from H reaches switch C by two routes: directly from A, and the long way via B. C records "H is behind port toward A", then "H is behind port toward B", then back again within microseconds. This is **MAC-table flapping**. Frames addressed to H may now be sent the wrong way, so even ordinary unicast traffic becomes unreliable.

#### The fix: spanning tree

A loop-free set of links that still touches every switch is called a **tree**. The **Spanning Tree Protocol** (STP, IEEE 802.1D) makes switches build one automatically. Each switch periodically sends a small control frame called a **BPDU** (Bridge Protocol Data Unit, every 2 seconds by default) to a reserved multicast address, announcing its identity and its distance to the believed root. Using those announcements, the switches agree on three things:

1. **Elect a root.** Every switch has a **bridge ID**: a priority number (default 32768) followed by its MAC address. The **lowest** bridge ID becomes the **root**. With equal priorities, the lowest MAC address wins.
2. **Each non-root switch picks one root port**, the port with the lowest total path **cost** to the root. Slower links cost more. This unit assumes the classic 802.1D value of 4 for each 1 Gb/s link.
3. **Each link picks one designated port**, the end closest to the root. Every remaining port is **blocked**. It sends and receives no ordinary frames and learns no MAC addresses, but it still listens for BPDUs so it can notice a failure.

**Tie-breakers, in order:** lowest cost to root, then lowest bridge ID of the sender, then lowest port number on the sender.

#### Misconception refutation

> [!question] Predict, then check  
> **Claim 1:** "Adding a second cable between switches always adds resilience *and* capacity automatically."  
> **Claim 2:** "A frame stuck in a loop eventually expires, like an IP packet with its TTL reaching zero."  
> Are these true? What would you predict for each?
>
> > [!check]- Answer & Why  
> > **Both are false.**
> >
> > - **Claim 1.** Without spanning tree, the extra cable creates a loop, so the result is a storm, not capacity. With spanning tree, the extra cable gives **resilience only**: one end is blocked and idle until the active path fails. Redundancy that adds capacity needs other mechanisms. This unit's switches use none.
> > - **Claim 2.** The TTL belongs to IP, inside the payload, and switches do not decrement it. The Ethernet header has no hop counter, so a flooded frame circulates until someone removes a link or the switches block a port.
> >
> > **Repair:** replace "extra cable = better" with "extra cable = loop, unless spanning tree blocks one port." Replace "frames expire" with "only IP packets have a TTL, and switches never touch it."

### Worked Example: Triangle

Switches A, B, C, all priority 32768, MAC addresses ending ...0A, ...0B, ...0C. All links 1 Gb/s, cost 4.

| Step | Reasoning | Outcome |
| --- | --- | --- |
| 1. Root | Equal priority, so lowest MAC wins | **A is root** |
| 2. Root port of B | Direct to A costs 4. Via C costs $4+4=8$. | B's port facing A |
| 3. Root port of C | Direct to A costs 4. Via B costs 8. | C's port facing A |
| 4. Link A–B | A is root, so its ends are designated | A's port designated, B's root port forwards |
| 5. Link A–C | Same logic | A's port designated, C's root port forwards |
| 6. Link B–C | Both ends have cost 4 to root. Tie on cost, so lower bridge ID wins: B < C. | B's port designated, **C's port toward B is blocked** |

**Result:** active links are A–B and A–C, and B–C is a standby. The tree has 3 switches and 2 active links, so $N-1$ links for $N$ switches. If A–C fails, C unblocks its port toward B and traffic reroutes through B. Classic 802.1D can take 30 to 50 seconds to do this. Rapid STP (802.1w) usually takes a few seconds.

### Faded Example: Square

Four switches S1, S2, S3, S4 form a ring (S1–S2, S2–S3, S3–S4, S4–S1). All have priority 32768 and MAC addresses in numerical order S1 < S2 < S3 < S4. All links cost 4.

> [!question] Step 1  
> Which switch is root, and what is each non-root switch's path cost to it along the shortest route?
>
> > [!check]- Answer & Why  
> > **S1** has the lowest MAC. S2 and S4 each cost 4 (direct). S3 costs 8 by either route.

> [!question] Step 2  
> S3 has two equal-cost routes to the root (via S2 or via S4). Which does it choose as its root port, and which rule decides?
>
> > [!check]- Answer & Why  
> > Via **S2**. Cost ties at 8, so the second tie-breaker applies: the sender with the lower bridge ID wins, and S2 < S4.

> [!question] Step 3  
> On the S3–S4 link, which port is designated and which is blocked?
>
> > [!check]- Answer & Why  
> > S4 advertises cost 4 and S3 advertises cost 8, so S4's end is **designated** (forwarding). **S3's port toward S4 is blocked.** Active links: S1–S2, S2–S3, S1–S4.

### Contrasting Cases

| Topology | Loop? | Without STP | With STP |
| --- | --- | --- | --- |
| **Case 1:** three switches in a chain (A–B–C) | No | Broadcast floods to the ends and stops | Nothing blocked, no loop to remove |
| **Case 2:** triangle (A–B–C–A) | Yes | Storm and MAC flapping | One port blocked (Worked Example) |
| **Case 3:** two switches joined by **two** cables | Yes | Storm | One of the two cable ends blocked |
| **Non-example:** a hub with a cable to a switch | No | Hubs repeat bits and do no flooding by MAC | Not applicable |

**Takeaway.** The loop is a property of the *topology* (a closed circle of links), not of the number of switches. Two parallel cables between the same two switches are already a loop. A chain is safe because every flood eventually reaches a switch with no other port to send on.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In your own words, explain why a looped broadcast frame never dies, and name the two problems it causes.
>
> > [!check]- Answer & Why  
> > Each switch floods it out all other ports, and Ethernet frames carry no hop counter, so nothing discards it. Problems: a **broadcast storm** (copies saturate links and crowd out real traffic) and **MAC-table flapping** (the same source address is learned on different ports in rapid succession).

> [!question] Discrimination  
> Which of these would cause a storm *without* STP? (a) five switches in a chain; (b) four switches in a ring; (c) two switches joined by two cables; (d) a known unicast sent between hosts on the two ends of a chain.
>
> > [!check]- Answer & Why  
> > **(b) and (c).** Each contains a closed circle of links. (a) has no circle. (d) is a known unicast that goes out one port, which is not flooded and does not circulate.

> [!question] Novel transfer  
> Switches X (lower bridge ID) and Y are joined by two 1 Gb/s cables, on X ports 1 and 2. Which Y port is blocked?
>
> > [!check]- Answer & Why  
> > X is root. Both of Y's ports have equal cost (4) and the same sender (X), so the **sender port number** decides. Y's root port faces X port 1. Y's port facing X port 2 is **blocked**.

> [!question] Spiral link (ch01.it02)  
> Store-and-forward switching receives a whole frame before sending it on. How does this explain why a loop fills queues rather than just wasting time?
>
> > [!check]- Answer & Why  
> > Each hop stores the frame in a queue and then transmits it. The 12 $\mu s$ per hop in the arithmetic above is that transmission time. In a loop, new copies keep entering queues faster than they can be drained once links reach full use, so queuing delay grows and frames are dropped.

### Retention Anchors

- **Primitives:** flood = send out all ports except arrival. Ethernet has no TTL. Bridge ID = priority + MAC, and lowest wins.
- **Causal edges:** redundant cable → loop → flooded frames never expire → copies multiply → storm. Same source MAC arriving via two paths → table flaps.
- **Spanning tree:** elect root → each non-root switch picks a root port → each link picks a designated port → all others blocked. $N$ switches have $N-1$ active links.
- **Refuted:** extra cables do not add capacity under STP, only standby resilience. Frames do not expire like IP packets, because the TTL lives in IP and switches ignore it.
