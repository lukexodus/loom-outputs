## Chapter 3 Synthesis: Link Layer: Frames, MAC Addresses, and Switches

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    BITS["Raw bit stream"] -->|"needs boundaries"| FRAME["Framing: preamble, SFD, gap"]
    FRAME --> ANAT["Frame: dst MAC, src MAC, EtherType, payload, FCS"]
    ANAT --> CRC{"CRC remainder 0?"}
    CRC -->|"no"| DROP["Silent drop, a higher layer may resend"]
    CRC -->|"yes"| LEARN["Switch learns source MAC on arrival port"]
    LEARN --> LOOK{"Look up destination MAC"}
    LOOK -->|"known, other port"| FWD["Forward out that port"]
    LOOK -->|"known, arrival port"| FILT["Filter"]
    LOOK -->|"unknown or group address"| FLOOD["Flood within the VLAN"]
    VLAN["VLAN from access port or 802.1Q tag"] -->|"limits lookup and flood"| FLOOD
    VLAN -->|"to cross VLANs"| ROUTER["Router needed"]
    FLOOD -->|"loop, and no TTL"| STORM["Broadcast storm and MAC flapping"]
    STP["Spanning tree blocks ports"] -->|"prevents"| STORM
    SHARED["Shared half-duplex medium"] -->|"wired hub"| CSMACD["CSMA/CD: detect and back off"]
    SHARED -->|"radio"| WIFI["Wi-Fi: avoid, ACK, retry"]
    DUPLEX["Full-duplex switch link"] -->|"removes need for"| CSMACD
    DROP --> DIAG["Diagnose: counters, MAC table, logs, captures"]
    STORM --> DIAG
    WIFI --> DIAG
```

**The chapter in one sentence:** mark where a frame starts and ends, check that it survived, then use its addresses to deliver it as narrowly as possible without letting it circle forever.

### Side-by-Side Discrimination Table

| Confusable pair | Think of the first when... | Think of the second when... | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Frame** vs **packet** | You're discussing one link | You're discussing the end-to-end trip | You expect the sender's MAC to reach a distant server |
| **MTU (1500)** vs **max frame (1518, or 1522 tagged)** | You're limiting the payload | You're counting header and FCS too | Your size calculations are off by 18 or 22 bytes |
| **Source MAC** vs **destination MAC** | The switch is *learning* | The switch is *deciding where to send* | You build the MAC table backwards |
| **CRC** vs **authentication** | You're catching accidental damage | You're proving who sent the data | You trust a forged frame |
| **Collision domain** vs **broadcast domain** | Simultaneous sends can clash | You're asking who receives a broadcast | You think a switch stops broadcasts |
| **Flooding** vs **broadcast** | The *switch* doesn't know where a destination is | The *sender* addressed everyone | You see a unicast on extra ports and assume it was a broadcast |
| **Access port** vs **trunk port** | A host needs one VLAN, untagged | One link must carry several VLANs, tagged | Some VLANs silently fail to cross |
| **Collisions** vs **CRC errors** | The medium is half duplex | Received frames are damaged | You replace a cable when the duplex setting is wrong (or the reverse) |
| **Loop** vs **duplicate MAC** | Many addresses flap and broadcast counters soar | One address alternates between two ports | You hunt for an extra cable that doesn't exist, or miss one that does |
| **Wired CSMA/CD** vs **Wi-Fi ACK/retry** | The sender can detect a collision while sending | The sender relies on an ACK to know it worked | You expect Wi-Fi loss to show up as collision counts |

### Interleaved Practice Set

> [!question] Problem 1: Three frames, one empty table  
> A switch has an empty MAC table.
>
> - Port 1: a hub with hosts A and B (access, VLAN 10)
> - Port 2: host C (access, VLAN 10)
> - Port 3: host D (access, VLAN 20)
> - Port 4: trunk to another switch (VLANs 10 and 20)
>
> In order: (1) A sends to B. (2) B replies to A. (3) C sends a broadcast.
>
> For each frame, what does the switch learn, and which ports does it send the frame out of?

> [!check]- Answer & Why
>
> 1. **Learn A → port 1.** B is unknown, so **flood to ports 2 and 4** (tagged VLAN 10 on port 4). Port 3 is in another VLAN. B still receives the frame, because the hub repeated it.
> 2. **Learn B → port 1.** A is known on the arrival port, so **filter**. The hub already delivered it to A.
> 3. **Learn C → port 2.** Broadcast, so **flood to ports 1 and 4** (tagged on port 4). D does not receive it.
>
> **Why:** learning uses the source, forwarding uses the destination, and both happen inside one VLAN.

> [!question] Problem 2: The frame that grew  
> A host in VLAN 20 sends a 1500-byte IP packet. The switch receives it on an access port and sends it out a 100 Mbit/s trunk.
>
> a) What is the frame size on each side?  
> b) At what byte offset is the EtherType `0x0800` on the trunk?  
> c) Can the original FCS be reused?  
> d) How long does the frame occupy the trunk, including preamble, SFD, and gap?

> [!check]- Answer & Why  
> a) Access side: $14 + 1500 + 4 = 1518$ bytes. Trunk: $1518 + 4 = 1522$ bytes.  
> b) Offset **16**. The tag (`81 00` plus two bytes holding the VLAN ID) occupies offsets 12 to 15, so the payload now starts at 18.  
> c) **No.** The frame's bytes changed, so the switch must compute a new FCS.  
> d) $(8 + 1522 + 12) \times 8 = 12{,}336$ bits, and $12{,}336 / 100{,}000{,}000 = 123.36\ \mu\text{s}$.
>
> **Why:** the MTU is still 1500. The tag is extra link-layer overhead, not payload.

> [!question] Problem 3: Read the bytes  
> A capture on a trunk begins:
>
> 
>
```plaintext
ff ff ff ff ff ff  02 1a 2b 3c 4d 5e  81 00  00 14  08 06
```
>
> Who is it for? What can you say about the sender's address? Which VLAN and protocol is it? Which hosts can receive it?

> [!check]- Answer & Why
>
> - **Destination:** broadcast.
> - **Source:** `02:1a:2b:3c:4d:5e`. It is unicast (`0x02 & 0x01` is 0) and **locally administered** (`0x02 & 0x02` is set), so a vendor lookup is meaningless.
> - **VLAN:** `00 14` gives VLAN ID **20**.
> - **Protocol:** `0x0806`, which is **ARP**.
> - **Receivers:** interfaces in VLAN 20 only, including those reached through other trunks that carry VLAN 20.
>
> **Why:** a broadcast means "everyone in this broadcast domain", not everyone plugged into the switch. The source bytes also don't prove who really sent it.

> [!question] Problem 4: Slow only when busy  
> A PC pings fine, but large file transfers crawl. The PC's interface counts **late collisions**. Its switch port counts **CRC errors** and undersized frames. What is the likely cause, and why do both counters rise?

> [!check]- Answer & Why  
> **A duplex mismatch:** the PC is in half duplex and the switch port is in full duplex.
>
> The switch sends whenever it likes. The PC, being half duplex, treats incoming data during its own transmission as a collision and cuts its frame short. The switch receives that fragment, which fails the CRC and is dropped. TCP then resends, which looks like slowness.
>
> Pings are small and occasional, so the two directions rarely overlap. **Fix:** make both ends use matching settings, preferably auto-negotiation.
>
> **Clue:** a bad cable can cause CRC errors, but it does not by itself explain late collisions on a link that should be full duplex.

### Novel Transfer Challenge

> [!question] The "harmless" wireless backup  
> A farm links its office and packing shed with a fibre trunk between two switches, carrying VLAN 10 (staff) and VLAN 30 (cameras). For backup, a technician adds a point-to-point wireless bridge, which behaves like an Ethernet cable over radio. It plugs into a **VLAN 10 access port** on each switch. Spanning tree is disabled.
>
> Within a minute, staff lose service and the cameras stutter.
>
> 1. Why did a "standby" link cause an outage?
> 2. Why do the cameras suffer if VLAN 30 has no loop?
> 3. What evidence would separate this from simply weak radio signal?
> 4. The technician now enables a **single** spanning tree for all VLANs. What must they check, and what gap remains in the backup plan?

> [!check]- Answer & Why
>
> 1. **It was never on standby.** Without spanning tree, both links are active, so VLAN 10 has a loop. Broadcasts and unknown unicasts circulate, and Ethernet has no TTL to expire them. Lost radio frames remove some copies, but new traffic keeps feeding the storm.
> 2. **The VLANs share hardware.** VLAN 30 frames stay separate, but they compete with the storm for the fibre's capacity, buffers, and switch resources. A VLAN isolates who receives a frame, not how much capacity is left.
> 3. **Look for loop evidence:** very high broadcast counters and utilization on the *fibre* ports, plus MAC flap logs showing the same addresses moving between the fibre and wireless ports. Weak signal alone would cause retries, jitter, and low throughput on the radio link, not a storm on the fibre. Unplugging the wireless bridge should end the storm.
> 4. **Check which link gets blocked.** Each switch sees only the speed of its Ethernet port to the radio, so the wireless path may look as good as the fibre. Give the wireless ports a **higher path cost** so they are the ones blocked. If the fibre were blocked instead, the cameras would be cut off, because the radio carries only VLAN 10.
>
> **Remaining gap:** if the fibre fails, only VLAN 10 has a backup. To protect both, the wireless path must carry VLAN 10 and VLAN 30 as a trunk, assuming the bridge can pass tagged frames and has enough capacity.
>
> **Why it matters:** this one fault combines flooding, learning, VLAN scope, loops, spanning tree, and Wi-Fi behaviour. A link light on both paths would have told you none of it.
