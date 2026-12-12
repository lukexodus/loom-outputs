## Collision and broadcast domains: from hubs to switches

### Advance Organizer

**Where this fits.** Earlier in this chapter you saw how a stream of bits becomes **frames** (ch03.it01: a frame is a header, a payload, and a check value, marked off by a preamble and a gap). In ch02.it03 you saw **duplex**: *half duplex* means a link carries one direction at a time, *full duplex* means both directions at once, and autonegotiation picks which. This unit asks a wiring question that those two ideas set up: **when many devices are cabled together, who shares a wire with whom, and who hears whose frames?**

**The problem it solves.** Two things can go wrong when devices are connected:

1. Two devices **transmit at the same moment on the same wire**, and the signals corrupt each other.
2. A message meant for *everyone* (a broadcast) **reaches more devices than you intended**, so every one of them must spend effort on it.

Each problem has its own boundary, and different devices move those boundaries differently. Being able to say where each boundary sits, and count them on a diagram, is the skill of this unit.

**Terms used here.** A *station* is any device with an Ethernet interface. A *port* is one socket on a device. The *medium* is the physical channel the signal travels on. A *segment* is a stretch of medium that signals travel across as one piece.

**Next unit.** ch03.it05 explains how a switch decides which port a frame goes out of. This unit only needs the *wiring consequences* of a switch, not that decision.

> [!question] Entry Prediction  
> Four computers (A, B, C, D) are cabled to a simple box that **repeats every bit it receives out of all its other ports**. A and C both start sending a frame at the same instant.
>
> 1. What happens on the wires?
> 2. Now replace the box with one that **stores each whole frame, checks it, and sends it out on a separate cable** to its destination. A and C again both send to D at the same instant. What happens now?
>
> Write down your guesses before opening the answer.

> [!check]- Answer & Why
>
> 1. **The two signals overlap on the shared wire and both frames are garbled.** The repeating box has no way to keep them apart: it just copies electrical signal to every port. Both A and C must stop and try again later.
> 2. **No garbling.** Each computer has its own private cable to the box. The box receives A's frame and C's frame on different ports, holds them in memory, and sends them to D one after the other. This is the store-and-forward idea from ch01.it02. The cost shifts from corruption to *waiting*: one frame sits in a queue.
>
> The rest of the unit turns these two intuitions into precise vocabulary.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one open room vs. private booths

Picture two buildings.

- **Building 1: one open room.** Four people stand in one room. If two talk at once, neither can be understood, and everyone hears every conversation. This is a **hub**.
- **Building 2: private booths.** Each person sits in a soundproof booth with their own phone line to a front desk. Two people can talk at the same time without interfering. The desk passes each message along to the right booth. This is a **switch**.

Now the twist. In Building 2, if someone at the desk announces "**EVERYONE, attention!**", the desk repeats it into *every* booth. Private booths stopped people from *talking over each other*, but they did not stop the announcement from reaching everyone.

- Talking over each other is a **collision**. The region where it can happen is a **collision domain**.
- The announcement reaching everyone is a **broadcast**. The region it reaches is a **broadcast domain**.

#### Representational: the three devices side by side

| Device | What it does with a signal | Reads frame headers? | Layer |
| --- | --- | --- | --- |
| **Hub (repeater)** | Regenerates the bits on every other port, immediately | No, it only sees electrical signal | 1 (physical) |
| **Switch (bridge)** | Receives a whole frame, checks it, sends it out of a port | Yes: destination MAC and the frame check sequence | 2 (link) |
| **Router** | Receives a frame, strips it, reads the IP packet, builds a new frame on another link | Yes, and the IP header too | 3 (network) |

*Bridge* is the older name for a switch. A switch is essentially a bridge with many ports and fast hardware, and the two words appear interchangeably in textbooks.

Because the hub never reads a frame, it cannot tell a good frame from a collision fragment or a corrupted frame. It repeats all of them. A switch checks each frame's **frame check sequence (FCS)** and silently discards a frame that fails, so damage stops at the first switch instead of spreading.

#### Abstract: the invariant rules

- **Collision domain**: the set of interfaces whose simultaneous transmissions can corrupt each other. It exists only where several stations share one medium in half duplex.
- **Broadcast domain**: the set of interfaces that receive a frame whose destination MAC is the broadcast address (all 48 bits set to 1, written `FF:FF:FF:FF:FF:FF`).

| Device | Effect on collision domains | Effect on broadcast domains |
| --- | --- | --- |
| Hub | **Enlarges**: everything attached joins one domain | **Enlarges**: it passes broadcasts on |
| Switch | **Splits**: each port is its own domain | **Keeps joined**: it copies a broadcast out of every other port |
| Router | **Splits** | **Splits**: a link-layer broadcast is never carried across a router |

---

### First-Principles Mechanism & Misconceptions

#### How CSMA/CD works on shared media

Hub networks used a rule so shared wires stayed usable: **CSMA/CD**, short for *Carrier Sense, Multiple Access with Collision Detection*.

- **Multiple Access**: many stations share one medium.
- **Carrier Sense**: before sending, *listen*. If a signal (the "carrier") is already on the wire, wait.
- **Collision Detection**: while sending, keep listening. If what you hear differs from what you sent, another station overlapped you. A collision is an expected, recoverable event on shared media, not a hardware fault.

```mermaid
flowchart TD
    A["Frame ready to send"] --> B{"Wire idle?"}
    B -- "No: wait" --> B
    B -- "Yes" --> C["Transmit and keep listening"]
    C --> D{"Collision detected?"}
    D -- "No" --> E["Frame sent successfully"]
    D -- "Yes" --> F["Stop and send a short jam signal"]
    F --> G["Wait a random backoff time"]
    G --> B
```

**Why the wait is random.** Suppose both stations waited the same fixed time. They would restart together and collide again, forever. A random wait breaks the symmetry. The rule, called *binary exponential backoff*, uses powers of two. After the $n$-th collision on a frame, a station picks a random whole number of *slot times* from $0$ to $2^n - 1$ and waits that long:

- 1st collision: 0 or 1 slot times, so two colliders pick the same value with probability $1/2$.
- 2nd collision: 0 to 3.
- 3rd collision: 0 to 7. Waits get longer, and ties get rarer, as contention persists.

(The exponent is capped at 10, and after 16 failed attempts the station gives up on that frame.)

#### Worked Example A: why a frame must be at least 64 bytes

A **slot time** is the time to send 512 bits, which is 64 bytes. Take 10 Mbit/s Ethernet and ignore the preamble and inter-frame gap.

1. **State the risk.** Station A starts sending. B, far away, has not yet heard A, so B begins sending just before A's signal arrives. The collision happens near B. The news must travel back to A.
2. **Find what A needs.** A can only *detect* the collision if A is **still transmitting** when the overlapping signal returns. So the frame's transmit time must be at least the **round-trip time** across the network.
3. **Compute the transmit time** using delay = size / rate:

$$
t = \frac{512\ \text{bits}}{10\,000\,000\ \text{bit/s}} = 51.2\ \mu\text{s}
$$

4. **Convert to distance.** Signals in cable travel at roughly $2 \times 10^8$ m/s. A round trip of $2d$ must fit in $51.2\ \mu\text{s}$, so:

$$
d \le \frac{(51.2\times10^{-6})(2\times10^{8})}{2} = 5120\ \text{m}
$$

This is an *upper bound*. Repeaters and electronics add delay, so real designs were much shorter.  
5. **Conclusion.** The 64-byte minimum (from ch02) is what lets a sender still be talking when collision news arrives. At 100 Mbit/s the same 512 bits take only $5.12\ \mu\text{s}$, so the allowed diameter shrinks tenfold. That is one reason shared media stopped scaling as speeds rose.

#### Why full-duplex switching removes collisions

A collision needs two transmitters on **one** medium. On modern twisted pair, a cable has separate wire pairs for each direction. When a switch port and a host negotiate **full duplex** (ch02.it03), the situation looks like this:

- The host transmits on its own pair, and only the switch listens.
- The switch transmits on the other pair, and only the host listens.
- Nobody else is on that cable. Each direction has exactly one transmitter, so **there is nothing to collide with**.

So both stations switch CSMA/CD *off*: they send whenever they have a frame. Every switch-to-host cable, and every switch-to-switch cable, is its own one-link collision domain. Ethernet standards from 10 Gbit/s upward define only full duplex, so there CSMA/CD is not even part of the standard.

When two hosts send to the same destination at once, the switch *queues* one frame. That is queuing delay (ch01.it02), not a collision.

#### Misconception 1: "Modern switched Ethernet still has collisions on every link"

> [!question] Predict  
> A network engineer says: "Every Ethernet link has collisions, that's how Ethernet works." You see a 24-port switch with 24 hosts, all negotiated at full duplex. How many collisions can occur on a link between a host and the switch? Then: under what condition *could* you see a collision counter rise on one of those ports?

> [!check]- Answer & Why  
> **Refute.** On a full-duplex link there is exactly one transmitter per direction, so zero collisions are possible. CSMA/CD is the rule for *shared half-duplex* media; the engineer is describing 1990s hub networks.
>
> **Repair.** Collisions are not a property of "Ethernet" but of **sharing a half-duplex medium**. They can reappear on a switched network in two cases: a hub is plugged into a switch port (then that port plus the hub's hosts is one shared domain), or the two ends disagree on duplex (a *duplex mismatch*, ch02.it03). In a mismatch, the half-duplex end sees the full-duplex end's unannounced transmissions as collisions and logs collision or *late collision* counters, while the full-duplex end logs FCS/CRC errors. So a non-zero collision counter on a switch port is a **diagnostic clue** that something is half duplex.

#### Misconception 2: "A switch stops broadcasts"

> [!question] Predict  
> Host A, on port 1 of a switch, sends a frame to `FF:FF:FF:FF:FF:FF`. Hosts B, C, D are on ports 2, 3, 4, each in its own private booth. Does D receive the frame? Does a host cabled to a *different* switch, which is cabled to this one, receive it?

> [!check]- Answer & Why  
> **Refute.** Both receive it. "Stop talking over each other" and "limit who hears an announcement" are different jobs, and a switch only does the first. A frame addressed to everyone is, by definition, for everyone. So the switch copies it out of every port except the one it arrived on, and the next switch does the same.
>
> **Repair.** Separate the two ideas. Private booths (full duplex, one link per port) *split collision domains*. They do not change who is in the **broadcast domain**. Only a **router** ends a broadcast domain, because a router rebuilds the frame on its other link instead of passing the link-layer broadcast across. Broadcasts matter because every station in the domain must receive and examine each one; the next chapters' mapping requests such as ARP ride on exactly this mechanism.

---

### Counting Domains: Worked and Faded Examples

#### Worked Example B: count both domains on a topology

Router R has two interfaces. Interface e0 connects to switch S1, and e1 to switch S2. S1 also connects to hosts A and B and to a hub H1, which has hosts C and D. S2 connects to hosts E and F. All switch and router links run full duplex, and the hub is half duplex. Each link is labeled with its collision domain (CD).

```mermaid
flowchart LR
    R["Router R"]
    subgraph BD1["Broadcast domain 1"]
        S1["Switch S1"]
        A["Host A"]
        B["Host B"]
        H1["Hub H1"]
        C["Host C"]
        D["Host D"]
    end
    subgraph BD2["Broadcast domain 2"]
        S2["Switch S2"]
        E["Host E"]
        F["Host F"]
    end
    R ---|"CD1 (e0)"| S1
    S1 ---|"CD2"| A
    S1 ---|"CD3"| B
    S1 ---|"CD4"| H1
    H1 ---|"CD4"| C
    H1 ---|"CD4"| D
    R ---|"CD5 (e1)"| S2
    S2 ---|"CD6"| E
    S2 ---|"CD7"| F
```

**Collision domains: step by step.**

1. Start with the switch ports; each is one domain *unless* a hub hangs off it.
2. S1 has four ports. R, A, and B each reach exactly one device by their own cable, giving **CD1, CD2, CD3**.
3. S1's fourth port leads to the hub. The hub repeats everything to everyone, so that S1 port, the hub, C, and D all share one medium. That is **one domain (CD4)**, not three.
4. S2 has three ports (R, E, F), giving **CD5, CD6, CD7**.
5. **Total: 7 collision domains.**

**Broadcast domains: step by step.**

1. Hubs and switches pass broadcasts on, so S1, H1, A, B, C, D, and R's e0 interface are in **one** domain.
2. R does not carry link-layer broadcasts across. S2, E, F, and R's e1 are a **second** domain.
3. **Total: 2 broadcast domains.**

**The counting recipe.** Collision domains = one per point-to-point full-duplex link, plus one per hub cluster. Broadcast domains = one per set of devices joined without crossing a router.

#### Faded Example 1

> [!question] Faded: one step removed  
> Four hosts all connect to a **single hub** (nothing else). Count collision domains and broadcast domains.
>
> Fill in: the hub joins all four into **___** shared medium(s), so collision domains = **___**. Nothing separates them, so broadcast domains = **___**.

> [!check]- Answer & Why  
> **1 collision domain, 1 broadcast domain.** A hub enlarges both: the four hosts and the hub share one medium, and a broadcast reaches all of them. This is Building 1 from the analogy.

#### Faded Example 2

> [!question] Faded: more steps yours  
> Replace the hub with a **switch**. Count both domains. Then add a **second switch**, cabled to the first, with two more hosts on it. Count again. (Hint: each cable is a domain; ask which devices separate broadcasts.)

> [!check]- Answer & Why  
> **One switch, four hosts:** 4 collision domains (one per host cable), 1 broadcast domain.
>
> **Two switches, six hosts:** 4 host cables on the first switch's side plus 2 on the second, plus **1 cable between the switches**, makes **7 collision domains**... but check the hosts: with 4 + 2 = 6 hosts there are 6 host cables, plus 1 inter-switch cable = **7**. The broadcast domain count stays **1**, since neither switch separates broadcasts. Adding switches multiplies collision domains but never adds broadcast domains.

---

### Contrasting Cases

| Case | Collision domains | Broadcast domains | Can collisions occur? | Why |
| --- | --- | --- | --- | --- |
| **1. Four hosts on a hub** | 1 | 1 | **Yes**, routinely | One shared half-duplex medium; CSMA/CD manages it |
| **2. Four hosts on a switch, all full duplex** | 4 | 1 | **No** | One transmitter per direction per cable; a broadcast still reaches all four |
| **3. Hosts on two switches joined by a router** | One per link | 2 | **No** | The router splits broadcasts as well; each side has its own domain |
| **Non-example: switch port in half duplex with a hub on it** | The port and hub hosts form **1 shared** domain | 1 | **Yes** | The "switch removes collisions" claim holds only for full-duplex point-to-point links |

**What to notice.** Case 1 vs. Case 2 changes *only* the device, and collision domains go from 1 to 4 while broadcast domains stay at 1. Case 3 shows that a different kind of device, a router, is what changes the broadcast count. The non-example is the trap: the word "switch" alone does not guarantee zero collisions, since the *port's duplex and what is attached to it* decide.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, describe the sequence of events when two hub-connected stations collide, and explain (a) why the wait before retrying is random and (b) why the same two stations on full-duplex switch ports never run this sequence.

> [!check]- Answer & Why  
> Both stations sensed an idle wire and began sending. Their signals overlap, so each detects that what it hears differs from what it sent. Each stops, sends a short jam signal so everyone knows, then waits a random number of slot times between $0$ and $2^n - 1$ (where $n$ is the collision count) and re-listens.
>
> (a) If both used the same fixed wait they would collide again forever; randomness breaks the tie, and the range doubles with each collision so congestion thins out.
>
> (b) On a full-duplex switch port the cable has one transmitter per direction, so no overlap is possible and CSMA/CD is not used.

> [!question] 2. Discrimination  
> For each, say whether it is **possible** or **impossible**, and why: (a) a rising *collisions* counter on a full-duplex PC-to-switch port that negotiated normally; (b) a host on switch port 3 receiving a broadcast sent by a host on port 5 of the same switch; (c) a host on the far side of a router receiving that same broadcast; (d) a collision between two hosts on separate ports of one switch.

> [!check]- Answer & Why  
> (a) **Impossible** while the link is truly full duplex; a rising counter means a mismatch or a hub on that port, so check duplex. (b) **Possible, and expected**: a switch keeps the broadcast domain joined. (c) **Impossible**: a router does not carry a link-layer broadcast across. (d) **Impossible**: each port is its own collision domain; the two hosts never share a medium.

> [!question] 3. Novel transfer  
> A switch S has ports to hosts P1 and P2, to router R, and to a hub H with hosts Q1, Q2, Q3. R's *other* interface connects to a second hub H2 with hosts Z1 and Z2. All non-hub links are full duplex. Count collision domains and broadcast domains.

> [!check]- Answer & Why  
> **Collision domains = 5.** On S: P1, P2, and R each have a dedicated cable (3), and the hub port joins H, Q1, Q2, Q3 into one shared domain (1), making 4. R's other interface plus H2, Z1, Z2 form one shared domain (1). Total 5.
>
> **Broadcast domains = 2.** Everything reached from S (including hub H) is one domain; the second router interface and H2's hosts are the other. The router, not either hub or switch, is the divider.

> [!question] 4. Spiral link (packets and store-and-forward, ch01.it02)  
> Hosts X and Y, each on a 100 Mbit/s full-duplex switch port, both send a 1500-byte frame to host Z at the same instant. Z's port is also 100 Mbit/s. (a) Is there a collision? (b) How long does the *second* frame wait in the switch's queue before it begins leaving, ignoring preamble and gap? (c) What happens if the switch's buffer is too small to hold it?

> [!check]- Answer & Why  
> (a) **No collision**: X, Y, and Z each have their own private cable, so the frames arrive on separate ports.
>
> (b) Transmission time for one frame: $1500 \times 8 = 12\,000$ bits, so $12\,000 / 100\,000\,000 = 120\ \mu\text{s}$. Z's link can carry only one frame at a time, so the second frame waits about **120 µs**. This is queuing delay.
>
> (c) If the buffer fills, the switch **drops** the frame. This is packet loss from congestion, a different cause than a collision, and it will matter again when you see how higher layers detect and repair loss.

---

### Retention Anchors

**Primitives**

- **Collision domain**: interfaces whose simultaneous transmissions corrupt each other (a shared half-duplex medium).
- **Broadcast domain**: interfaces that receive a frame sent to the all-ones MAC address.
- **CSMA/CD**: listen before sending, listen while sending, jam and back off randomly (wait $0$ to $2^n-1$ slot times) after a collision.
- **Slot time**: 512 bits; $512 / 10\,000\,000 = 51.2\ \mu\text{s}$ at 10 Mbit/s.
- **Device roles**: hub = repeater (layer 1), switch = bridge (layer 2), router (layer 3).

**Causal edges**

- Shared medium + half duplex → simultaneous transmitters → collisions → CSMA/CD needed.
- 64-byte minimum frame → sender still transmitting when collision news returns → collisions are detectable.
- Full duplex on a point-to-point cable → one transmitter per direction → no collisions, no CSMA/CD.
- Two frames for one output port on a switch → the second waits in a buffer (queuing delay) → dropped if the buffer is full.
- Hub: enlarges both domains. Switch: splits collision domains, keeps the broadcast domain. Router: splits both.

**Refuted misconceptions**

- ~~"Switched Ethernet has collisions on every link."~~ Collisions need a shared half-duplex medium; a non-zero counter points to a hub or a duplex mismatch.
- ~~"A switch stops broadcasts."~~ A switch copies a broadcast out of every other port; only a router ends a broadcast domain.
