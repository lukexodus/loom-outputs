## VLANs and trunks

### Advance Organizer

In the last unit you saw how a **switch** (a device that connects computers and sends each frame only where it needs to go) learns which MAC address lives behind which port, and then forwards, filters, or floods frames. One rule from that unit still matters here: a **broadcast** frame (destination MAC `FF:FF:FF:FF:FF:FF`, meaning "everyone") and any **unknown-unicast** frame (destination not in the MAC table yet) get flooded out of every port except the one they arrived on.

That creates a problem. On one big switch, every device shares a single broadcast domain, so one noisy device bothers everyone, and the finance office hears the guest Wi-Fi's chatter. You could buy a separate switch for each group, but that wastes hardware and cabling.

This unit introduces three ideas that solve it:

1. **VLAN** (Virtual LAN): one physical switch split into several separate broadcast domains.
2. **802.1Q tag**: a 4-byte label added to a frame so a shared cable can say which VLAN the frame belongs to.
3. **Access vs trunk ports**: the two kinds of switch port that make this work.

Recall from ch03.it04 that a switch already shrinks collision domains, while the **broadcast domain** (the set of devices that receive each other's broadcasts) stays one big blob. A VLAN is how you cut that blob into pieces without buying more switches.

> [!question] Entry Prediction  
> A single 8-port switch has two hosts in the "Office" group (ports 1 and 2) and two hosts in the "Guest" group (ports 3 and 4). All four are plugged into the same switch, and the switch has been configured to keep Office and Guest apart. Host A on port 1 sends a broadcast frame. Which ports do you predict it is flooded to: (a) all other ports, (b) only port 2, or (c) none?
>
> > [!check]- Answer & Why  
> > **(b) only port 2.** Normally a broadcast is flooded to every port except the one it came in on. But once the switch assigns ports to separate VLANs, "every port" shrinks to "every port in the same VLAN." Ports 3 and 4 are in a different broadcast domain, so they never see the frame. If you picked (a), you were using last unit's rule without the VLAN scoping.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Picture an office building with one mail room. Every envelope goes through it. The mailroom stamps each envelope with a **colored sticker**: blue for Accounting, red for Guests. A clerk delivering to floor 2 hands over only blue envelopes to Accounting desks and only red ones to Guest desks. Same mail room, same corridors, but two separate mail systems.

A switch does the same with frames. Each port is given a color (a VLAN ID). A frame that enters a blue port is only ever delivered to other blue ports.

#### Step 2: Representational view

Here is one switch with four ports split into two VLANs.

| Port | Host | VLAN |
| --- | --- | --- |
| 1 | Host A | 10 (Office) |
| 2 | Host B | 10 (Office) |
| 3 | Host C | 20 (Guest) |
| 4 | Host D | 20 (Guest) |

The switch keeps a **separate MAC table per VLAN**. When Host A's frame arrives on port 1, the switch learns "A's MAC is on port 1" *inside VLAN 10's table*, and later floods or forwards only among VLAN 10's ports.

```mermaid
flowchart TB
  subgraph SW["One physical switch"]
    subgraph V10["VLAN 10 (Office): one broadcast domain"]
      P1["Port 1"]
      P2["Port 2"]
    end
    subgraph V20["VLAN 20 (Guest): one broadcast domain"]
      P3["Port 3"]
      P4["Port 4"]
    end
  end
  A["Host A"] --- P1
  B["Host B"] --- P2
  C["Host C"] --- P3
  D["Host D"] --- P4
```

The picture shows two groups that happen to share a box. No path inside the switch connects the VLAN 10 group to the VLAN 20 group.

#### Step 3: Abstract rule

> **Invariant:** A switch forwards or floods a frame only among ports that belong to the same VLAN as the port the frame arrived on. Each VLAN is one broadcast domain, and each VLAN has its own MAC table.

#### Worked Example: Two switches, one cable

Now the building has two floors, each with a switch. Accounting people sit on both floors, and Guests sit on both floors. We want VLAN 10 and VLAN 20 to span both switches. One option is to run two cables between the switches, one per VLAN. With ten VLANs that means ten cables. There is a better option: put **both VLANs on one cable**, and mark each frame so the receiving switch knows which VLAN it belongs to.

That cable is a **trunk**, and the mark is the **802.1Q tag**.

**The 802.1Q tag.** It is a 4-byte (32-bit) block inserted into the Ethernet header, right after the source MAC address. Its fields:

| Field | Size | Meaning |
| --- | --- | --- |
| TPID (Tag Protocol Identifier) | 16 bits | Fixed value `0x8100`, which says "a VLAN tag follows" |
| Priority bits | 3 bits | Optional "this frame is urgent" marker |
| Drop-eligible bit | 1 bit | Optional marker for frames that may be dropped first under congestion |
| VLAN ID | 12 bits | Which VLAN, as a number from 0 to 4095 |

Recall that EtherType normally sits right after the source MAC and tells the receiver which protocol is inside (for example `0x0800` for IPv4). With a tag, the 2 bytes at that spot read `0x8100` instead, which means "I'm a VLAN tag; the real EtherType comes after me."

An untagged frame, in hex, begins like this:

```
ff ff ff ff ff ff  00 1a 2b 3c 4d 5e  08 00  ...payload...
```

The same frame carrying VLAN 20 on a trunk:

```
ff ff ff ff ff ff  00 1a 2b 3c 4d 5e  81 00  00 14  08 00  ...payload...
```

Step by step:

1. Bytes 0–5 (`ff ff ff ff ff ff`): destination MAC, a broadcast.
2. Bytes 6–11: source MAC, unchanged.
3. Bytes 12–13 (`81 00`): this is where the EtherType used to be. Seeing `0x8100` means a tag follows. **This is how you spot a tagged frame in a hex dump.**
4. Bytes 14–15 (`00 14`): the tag's control fields. Priority and drop-eligible bits are 0, and the 12-bit VLAN ID is `0x014`. Converting hex to decimal: $1 \times 16 + 4 = 20$. This frame belongs to VLAN 20.
5. Bytes 16–17 (`08 00`): the real EtherType, IPv4, pushed 4 bytes later than before.

**Effect on frame size.** The tag adds 4 bytes. A frame that carried a 1500-byte payload used to total 1518 bytes (6 + 6 + 2 header, 1500 payload, 4-byte check sequence). With a tag it totals 1522 bytes. The 1500-byte MTU (the largest payload) does not change, but the maximum on-wire frame grows. The 64-byte minimum also becomes 68 bytes when tagged. Equipment that cannot handle the larger tagged size may drop frames as "too big."

**Access vs trunk ports.** Every switch port plays one of two roles:

|  | Access port | Trunk port |
| --- | --- | --- |
| Connects to | An ordinary host (laptop, printer) | Another switch (or a router) |
| VLANs carried | Exactly one | Many |
| Frames on the wire | **Untagged** | **Tagged** with 802.1Q |
| Who adds/removes the tag | The switch, on the host's behalf | Both ends of the trunk understand tags |

A laptop on an access port knows nothing about VLANs. Its frames arrive untagged, and the switch *internally* labels them with the port's VLAN. When the frame leaves through a trunk, the switch adds the tag. When it leaves through an access port to another host, the switch strips the tag first.

```mermaid
flowchart LR
  A["Host A<br/>(VLAN 10)"] -- "untagged" --> S1["Switch 1<br/>access port, VLAN 10"]
  S1 == "trunk: tagged VLAN 10 and VLAN 20" ==> S2["Switch 2"]
  S2 -- "untagged" --> B["Host B<br/>(VLAN 10)"]
  C["Host C<br/>(VLAN 20)"] -- "untagged" --> S1
  S2 -- "untagged" --> D["Host D<br/>(VLAN 20)"]
```

A's frame leaves A untagged, gets tag `VLAN 10` at Switch 1's trunk, travels the shared cable, and loses the tag at Switch 2's access port before reaching B. Host B sees an ordinary frame. Frames from C (VLAN 20) share the same cable but carry a different tag, so Switch 2 delivers them only to D.

#### Faded Example 1

Switch 1 has Host E on an access port in VLAN 20, and the trunk to Switch 2 carries VLANs 10 and 20. Host E sends a frame to a MAC address that Switch 1 has not learned yet. Fill in what happens.

> [!question] Where does Switch 1 send the frame, and what does the frame look like on each link?
>
> > [!check]- Answer & Why  
> > Unknown-unicast means **flood**, but only within VLAN 20. So Switch 1 sends it out every VLAN 20 access port (untagged) and out the trunk (tagged with VLAN ID 20). It does **not** send it to VLAN 10 ports. On the trunk the bytes 12–13 read `81 00` and the VLAN ID field reads 20. Switch 2 receives the tag, learns E's MAC inside VLAN 20's table, and floods only to its own VLAN 20 ports. The flooding rule from ch03.it05 is unchanged; it is just scoped to one VLAN.

#### Faded Example 2

A frame on a trunk has bytes 12–17 equal to `81 00 00 0a 08 06`. Fill in the VLAN and what is inside.

> [!question] Which VLAN is this, and which protocol does the payload use?
>
> > [!check]- Answer & Why  
> > `81 00` is the VLAN tag marker. `00 0a` holds the VLAN ID: `0x00a` is 10 in decimal, so VLAN 10. The next 2 bytes, `08 06`, are the real EtherType, which is ARP. So this is an ARP frame in VLAN 10. The tag came first, so the inner EtherType is read 4 bytes later than in an untagged frame.

### First-Principles Mechanism & Misconceptions

#### Why it works

A switch decides where to send a frame using only link-layer information: the destination MAC and the MAC table. A VLAN adds one more input, the **VLAN ID of the frame**, taken from the port (access) or the tag (trunk). The MAC table is then keyed by (VLAN, MAC) instead of MAC alone. Frames never cross VLANs because the lookup and flood list are always restricted to one VLAN's ports.

**Boundary conditions:**

- A port has exactly one *untagged* VLAN on a trunk (often called the native VLAN) in some setups; if the two ends of a trunk disagree about it, frames land in the wrong VLAN. [Inference: exact native-VLAN behavior varies by vendor, so check your equipment's documentation.]
- Both ends of a trunk must agree which VLANs are allowed. A VLAN missing from one end's list simply stops crossing that link.
- A VLAN ID is 12 bits, so $2^{12} = 4096$ values exist; IDs 0 and 4095 are reserved, so ordinary VLANs use 1 through 4094.

#### Misconception 1: "VLANs encrypt or secure traffic by themselves"

> [!question] Predict  
> An attacker plugs a laptop into an access port in VLAN 10 and captures traffic. Does the VLAN encrypt what the other VLAN 10 hosts send? Would the attacker see it?
>
> > [!check]- Refute & Repair  
> > **Refute:** No encryption happens anywhere. VLAN tagging is only a label; the frame bytes (including the payload) travel in readable form. Everyone in VLAN 10 shares one broadcast domain, so a host in it can see broadcasts and flooded frames of that VLAN, exactly as before.
> >
> > **Repair:** A VLAN gives **separation of broadcast domains**, which reduces who *receives* a frame by default. That is useful as one layer of a security design, but it is not confidentiality. For that you need encryption at a higher layer (you will meet TLS later in the course). Also, a misconfigured trunk or access port can put a host in the wrong VLAN, so the separation is only as good as the configuration.

#### Misconception 2: "Hosts in different VLANs on one switch can talk without a layer-3 device"

> [!question] Predict  
> Host A (VLAN 10, port 1) and Host C (VLAN 20, port 3) are on the same switch, inches apart. Host A knows C's MAC address and sends a frame straight to it. Does the frame arrive?
>
> > [!check]- Refute & Repair  
> > **Refute:** It does not. The switch looks up the destination only inside VLAN 10's MAC table, where C's MAC was never learned (C lives in VLAN 20). So the frame is treated as unknown-unicast and flooded only to other VLAN 10 ports. It never reaches port 3. Being on the same hardware is irrelevant.
> >
> > **Repair:** Two separate broadcast domains behave like two separate switches that happen not to be connected. To move data from VLAN 10 to VLAN 20, a frame must leave VLAN 10, enter a **router** (a device that forwards between separate networks, covered fully in the next chapter), and be re-framed by that router into VLAN 20. The router receives the frame on one VLAN, removes the old link header, and builds a new link header for the other VLAN. The router might be a separate box with one cable per VLAN, or a single cable to the router configured as a trunk. Either way, a layer-3 device is what joins the VLANs.

### Contrasting Cases

|  | Case A: Two hosts, same VLAN, same switch | Case B: Two hosts, same VLAN, different switches joined by a trunk | Case C: Two hosts, different VLANs, same switch |
| --- | --- | --- | --- |
| Frame tagged on the wire? | No (access ports only) | Yes, on the trunk link only | No (never leaves its VLAN) |
| Does it arrive? | Yes | Yes | **No** (not without a router) |
| Why | Same broadcast domain; ordinary forwarding | Tag carries the VLAN across the shared cable | Different broadcast domains; lookup is per VLAN |

**Non-example:** Two hosts on different VLANs connected through a trunk. The tag still says "VLAN 10" or "VLAN 20," so the trunk does not merge them. A trunk carries many VLANs but keeps each one separate.

> [!question] Contrast  
> Why does Case B show an `81 00` tag in a capture taken on the trunk, but Case A shows none in a capture taken on a host's cable?
>
> > [!check]- Answer & Why  
> > A host's cable plugs into an access port, which strips the tag before sending and adds it on arrival. The tag exists only on trunk links. This ties back to **capture point determines what you can see**: the same frame looks different depending on which cable you capture on.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words what a switch does with a broadcast frame that arrives on an access port in VLAN 20, on a switch that also has VLAN 10 ports and a trunk.
>
> > [!check]- Answer & Why  
> > It floods the frame out every other VLAN 20 access port (untagged) and out the trunk if VLAN 20 is allowed on it (tagged with VLAN ID 20). It sends nothing to VLAN 10 ports. The flood decision is the same as in ch03.it05, but the candidate ports are limited to one VLAN. That is exactly what makes each VLAN its own broadcast domain.

> [!question] 2. Discrimination  
> Which of these is **access** and which is **trunk**: (a) the port a printer is plugged into, (b) the port linking two switches that must carry VLANs 10, 20, and 30? Then state whether frames are tagged on each.
>
> > [!check]- Answer & Why  
> > (a) is **access**: one VLAN, untagged frames, the printer knows nothing of VLANs. (b) is **trunk**: many VLANs, so frames must be tagged to say which VLAN each belongs to. If the trunk were untagged, the receiving switch could not tell VLAN 10 frames from VLAN 30 frames.

> [!question] 3. Novel transfer  
> You capture the first 18 bytes of a frame on a link:  
> `ff ff ff ff ff ff 00 50 56 aa bb cc 81 00 00 1e 08 00`  
> (a) Is it tagged? (b) Which VLAN? (c) How many bytes longer is this frame than the untagged version? (d) Should the link it was captured on be access or trunk?
>
> > [!check]- Answer & Why  
> > (a) Yes: bytes 12–13 are `81 00`. (b) The tag control bytes are `00 1e`; $\texttt{0x01e} = 1 \times 16 + 14 = 30$, so VLAN 30. (c) 4 bytes longer, since the tag is 4 bytes. (d) A trunk, because tags appear only on trunk links. The real EtherType `08 00` (IPv4) comes after the tag. The destination is broadcast (`ff` × 6), so this is a VLAN 30 broadcast.

> [!question] 4. Spiral link (ch03.it04)  
> In ch03.it04 you saw that replacing a hub with a switch shrinks collision domains but leaves one broadcast domain. What does adding VLANs change, and what does it leave unchanged?
>
> > [!check]- Answer & Why  
> > VLANs split the single **broadcast domain** into several, so a broadcast stays inside its VLAN. They leave the **collision-domain** picture unchanged: each switch port was already its own collision domain, and tagging does not alter that. So the progression is: hub = one collision domain and one broadcast domain; switch = many collision domains, one broadcast domain; switch with VLANs = many collision domains, many broadcast domains.

### Retention Anchors

- **Primitives:** VLAN = separate broadcast domain on shared hardware. 802.1Q tag = 4 bytes (`81 00` marker, then 12-bit VLAN ID) inserted after the source MAC. Access port = one VLAN, untagged, faces hosts. Trunk port = many VLANs, tagged, faces switches or routers.
- **Causal edges:** Port or tag gives the VLAN ID, so the MAC lookup and flood list are limited to that VLAN, so broadcasts and unknown-unicast stay inside it. The tag adds 4 bytes, so tagged frames reach 1522 bytes while the MTU stays 1500. Different VLANs are different broadcast domains, so crossing between them needs a router.
- **Refuted misconceptions:** VLANs do not encrypt or secure traffic on their own; they only separate broadcast domains. Same switch does not mean same network; hosts in different VLANs cannot exchange frames without a layer-3 device.
- **Spot the tag:** in a hex dump, `81 00` at bytes 12–13, with the VLAN ID in the low 12 bits of the next two bytes.
