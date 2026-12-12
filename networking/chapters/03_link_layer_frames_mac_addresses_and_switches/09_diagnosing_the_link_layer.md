## Diagnosing the link layer

### Advance Organizer

**Goal.** Two symptoms bring you here: "two hosts on the same switch cannot talk" and "the whole LAN crawled." By the end you will pick the one test that separates four suspects (VLAN mismatch, loop, bad port, duplicate MAC), back it with Ethernet header evidence from a capture, and retell the web-fetch skeleton with the link layer expanded.

**When it applies.** Use this procedure when the failing hosts share a switch or a few switches. The symptom is either *nothing arrives* (one pair of hosts fails) or *the right thing arrives late* (everything is slow).

| Prerequisite | One-sentence refresher |
| --- | --- |
| Learning and forwarding (ch03.it05) | A switch records each frame's *source* MAC against the arrival port, then forwards, filters, or floods by *destination* MAC. |
| VLANs and trunks (ch03.it06) | A VLAN is a separate broadcast domain on shared hardware; an access port belongs to one VLAN, and a trunk carries several, each frame carrying a 4-byte 802.1Q tag. |
| Loops and spanning tree (ch03.it07) | Ethernet has no TTL, so a looped frame circulates forever; spanning tree blocks redundant ports to prevent that. |
| Wi-Fi (ch03.it08) | Wi-Fi is a shared, lossy link that uses per-frame acknowledgments and retries, so poor signal looks like slowness. |
| Layered diagnosis (ch01.it08) | Form a hypothesis, run a test that discriminates between hypotheses, and treat a clean result as negative evidence. |

**New in this unit:** (1) reading MAC-table and VLAN evidence from both the switch and the host, (2) loop and storm signatures, (3) capturing *with* link-layer headers to see who talked to whom.

> [!question] Entry Prediction  
> Two PCs are plugged into the same switch, and both link lights are green. Each has IP settings that look correct, yet `ping` between them fails. A teammate suggests re-checking the IP settings and rebooting both PCs. Predict where that plan fails, and what you would look at instead.
>
> > [!check]- Answer & Why  
> > The plan fails because a green light only proves the *physical* layer agreed on a signal. It says nothing about which VLAN each port belongs to, and that is switch configuration that never appears in a host's IP settings. Rebooting changes nothing about it. Two hosts with perfect IP settings can sit in different broadcast domains, so the frames that would carry their traffic never reach each other. Look at the link layer instead: whether the host's request for the other's MAC gets an answer, and what the switch has learned about both MACs.

### Conceptual Why + Worked Example

#### Why one test can separate four suspects

Each suspect leaves a different *footprint*, measured by **scope** (how many hosts suffer) and **shape** (what changes over time). You read the footprint in two places: the switch's tables and counters, and the frames on the wire.

The most useful witness is the host's attempt to find the other host's MAC. Before any IP packet can leave, the host must map the destination to a MAC (ARP, from the identifier-mapping unit). That request is a *broadcast*, so it travels only within the sender's VLAN. A broadcast that gets no reply is a clean "the link layer said no" signal, and you do not need any IP knowledge to read it.

| Suspect | Scope | Switch-side footprint | Wire-side footprint |
| --- | --- | --- | --- |
| VLAN mismatch | One pair or group | Two MACs learned in *different* VLANs; links up, counters clean | ARP requests repeat, no replies |
| Loop / storm | Whole LAN | Many MACs flapping between ports; broadcast counters and utilization huge | Identical frames repeating at impossible rates |
| Bad port or cable | One host | CRC/error counters climbing, or link up/down events | Intermittent loss; frames vanish silently (FCS mismatch means silent discard) |
| Duplicate MAC | Two hosts | *One* MAC alternating between two ports, slowly | Replies seem to come from whichever host spoke last |

```mermaid
flowchart TD
  S["Symptom on the LAN"] --> Q1{"One pair or the whole LAN?"}
  Q1 -->|"One pair or one host"| Q2{"Link up and counters clean?"}
  Q2 -->|"No: errors or flapping"| BP["Bad port or cable: swap cable, port, transceiver"]
  Q2 -->|"Yes"| Q3{"Both MACs learned in the same VLAN?"}
  Q3 -->|"No"| VM["VLAN mismatch"]
  Q3 -->|"Yes"| Q5{"Does one MAC move between ports?"}
  Q5 -->|"Yes, slowly"| DM["Duplicate MAC"]
  Q5 -->|"No"| UP["Link layer looks clean: move up a layer"]
  Q1 -->|"Whole LAN"| Q4{"Broadcast counters huge and many MACs flapping?"}
  Q4 -->|"Yes"| LP["Loop"]
  Q4 -->|"No"| BW["Genuine congestion or Wi-Fi signal trouble"]
```

#### Worked example: host A cannot reach host B

Host A (MAC `52:54:00:aa:00:01`) is on switch port Gi0/1. Host B (MAC `52:54:00:aa:00:02`) is on Gi0/2. A's `ping` to B gets no reply. The dotted numbers such as `192.168.10.20` are opaque labels here; chapter 4 explains their structure.

**Step 1: rule out the physical layer.**

```
$ ip -br link show eth0
eth0   UP   52:54:00:aa:00:01 <BROADCAST,MULTICAST,UP,LOWER_UP>
```

`ip -s link show eth0` shows 0 receive errors and 0 drops. The switch's `show interfaces status` lists both ports as `connected`, full duplex, 1000 Mbit/s.

*Why:* this is the divide-and-conquer split. Clean counters mean frames are not being corrupted and discarded (the FCS check), so a bad port is unlikely, and you can ask a higher question.

**Step 2: ask the host what the link layer said.**

```
$ ip neigh show 192.168.10.20
192.168.10.20 dev eth0  FAILED
```

*Why:* `FAILED` means A broadcast "who has this address?" and nobody answered. The failure sits between "A wants B's MAC" and "B replies," which is the link layer.

**Step 3: capture with link-layer headers.** The `-e` flag prints the Ethernet header, and `-n` skips name lookups.

```
$ sudo tcpdump -e -n -i eth0 arp
10:14:02 52:54:00:aa:00:01 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.10.20 tell 192.168.10.10, length 28
10:14:03 52:54:00:aa:00:01 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.10.20 tell 192.168.10.10, length 28
```

*Reading it, field by field:* the destination `ff:ff:ff:ff:ff:ff` is broadcast, the source is A, and EtherType `0x0806` says the payload is ARP. The length 42 is a 14-byte header plus a 28-byte ARP message. The NIC pads this to 60 bytes and appends the 4-byte FCS to reach the 64-byte minimum, which captures usually do not show. The key observation is that the request repeats and **no `is-at` reply ever appears**.

**Step 4: read the switch's evidence.**

```
SW1# show mac address-table dynamic
Vlan  Mac Address       Type     Ports
10    5254.00aa.0001    DYNAMIC  Gi0/1
20    5254.00aa.0002    DYNAMIC  Gi0/2
```

*Why:* the table shows A in VLAN 10 and B in VLAN 20. A's broadcast is flooded only inside VLAN 10, so B never hears it. This is a VLAN mismatch (command names are Cisco-style; other vendors show the same evidence under other words).

**Step 5: fix and verify.** Move Gi0/2 into VLAN 10. A's next ARP request gets an `is-at` reply from `52:54:00:aa:00:02`, and the ping succeeds. A discriminating test earns its keep when its result changes after the fix.

#### Loops are a different shape

Because Ethernet has no TTL, a looped frame is never discarded. Whenever a copy arrives at a switch with more than one onward path, the switch floods it out more than one port. In an idealized loop where each pass doubles the copies, $n$ passes give $2^n$ copies: after 10 passes there are $2^{10} = 1024$ copies, and after 20 passes more than a million. The links fill with useless copies of a few frames, so a loop *looks* like a bandwidth shortage while carrying almost no legitimate traffic.

The signatures are:

- **Switch log:** `%SW_MATM-4-MACFLAP_NOTIF: Host 5254.00aa.0003 in vlan 10 is flapping between port Gi0/3 and port Gi0/24`, repeated for many different MACs.
- **Capture:** the same broadcast frame arriving over and over within microseconds, including frames whose source MAC is *your own* NIC coming back at you (`tcpdump -Q in` shows only inbound frames).
- **Counters:** broadcast and multicast input counters climbing by orders of magnitude, with utilization near 100%.

#### Re-narrating the skeleton with the link layer expanded

In the low-resolution story (resolve, connect, secure, request, respond, close), every packet leaves the host and crosses the LAN. Expanded:

1. **Link up.** The NIC and switch port autonegotiate speed and duplex. *Fails as:* no light, flapping, rising CRC counters.
2. **Next-stop MAC.** The host broadcasts an ARP request inside its VLAN and learns the MAC of the next stop. *Fails as:* repeated `who-has`, no `is-at`.
3. **Framing.** The NIC builds destination MAC, source MAC, EtherType `0x0800` (IPv4), the packet as payload, and the FCS.
4. **Switching.** The switch learns the source MAC, then forwards, filters, or floods by destination. On a trunk it adds a 4-byte VLAN tag. *Fails as:* wrong VLAN, flapping entries, storms.
5. **Each router hop.** The link header is stripped and rebuilt; IP addresses and ports persist.
6. **Return path.** The same story, mirrored. TLS and HTTP sit above all of this. If their bytes arrive intact, a failure there looks different (a certificate error or a bad status code, not silence).

### Faded Example

**Scenario.** Monday 09:05: video calls stutter, and `ping` to the office router shows 300 ms delays and loss. A small desk switch was added under a desk on Friday afternoon. Evidence collected:

- Switch log: MAC-flap messages for *seven different* MACs between Gi0/3 and Gi0/24.
- Gi0/24 utilization is 98%, but the largest legitimate flows add up to a few Mbit/s.
- A capture on a desktop shows one ARP broadcast from one source MAC, repeated many times within a millisecond.

**Step 1 (done).** Scope is the whole LAN, so pairwise suspects (VLAN mismatch, one bad port) are unlikely.

**Step 2 (done).** The two remaining candidates are loop and duplicate MAC; "genuine congestion" is a third explanation to eliminate.

**Step 3 (yours).** Decide between loop, duplicate MAC, and congestion, citing the specific evidence items that settle it.

**Step 4 (yours).** Say what you do first to restore service, and what you ask afterwards.

> [!question] Fill in steps 3 and 4  
> Write your answers before opening the key.
>
> > [!check]- Answer & Why  
> > **Step 3: a loop.** *Seven* MACs flapping rules out a duplicate MAC, which moves *one* MAC between two ports at a slow pace. The 98% utilization with only a few Mbit/s of real traffic rules out genuine congestion, since the links are full of something other than useful flows. The repeated identical broadcast within a millisecond confirms copies are circulating faster than any host could send them.
> >
> > **Step 4:** the flap log names the ports on the loop (Gi0/3 and Gi0/24), so unplug or shut one of those ports (or the new desk switch's second cable). A storm can make the switch's management interface unresponsive, so be ready to act at the console or physically. Afterwards, ask why spanning tree did not block the redundant path.

### Boundary Conditions & Failure Modes

**Capture point limits what you see.** A switch sends unicast frames only toward their destination port, so a capture on A never sees B-to-C traffic. To observe it, use *port mirroring* (a switch feature that copies one port's frames to a capture port) or capture at the endpoint itself.

**MAC-table evidence ages out.** Entries are removed after an idle period, commonly five minutes by default. A missing entry does not prove a dead host. Generate traffic from the host, then re-read the table.

**Spanning tree pauses are normal.** After a cable change, classic spanning tree can take roughly 30 to 50 seconds to converge, and newer variants take seconds. A brief stall right after rewiring is not by itself a loop.

**Wi-Fi mimics a slow LAN.** If wired counters are clean and only wireless clients are slow, suspect signal quality (RSSI, SNR), rate adaptation, and retries, not a storm.

**Virtual machines can duplicate MACs.** Cloning a VM without regenerating its NIC's MAC is a classic duplicate-MAC cause.

**Two traps from the misconceptions:**

- *"If the IP settings look right, the link layer is fine."* IP settings are only a *claim*. A wrong VLAN or a duplicate MAC defeats them, which is why the ARP witness matters.
- *"A slow LAN is always a bandwidth shortage."* Check *what* fills the link. Real congestion shows a few big, stable unicast flows and a stable MAC table. A storm shows near-full utilization with tiny useful traffic, broadcast counters exploding, and many flapping MACs.

**Clean link-layer evidence is a result.** If the MACs sit in the same VLAN, nothing flaps, and counters are clean, you have positive evidence to move up a layer.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: which suspect?  
> A user says pings from host P to host Q "work for a while, then stop, then work again." Both links are up, and error counters are zero. The rest of the LAN is fine, and broadcast counters are normal. The switch's MAC table shows Q's MAC alternating between Gi0/5 and Gi0/9 every few seconds. Which suspect is it, which discriminating test confirms it, and what is the fix?
>
> > [!check]- Answer & Why  
> > It is a **duplicate MAC**. Exactly *one* MAC moves, slowly, and nothing else is affected, so it is not a loop (a loop flaps many MACs and storms broadcasts). Clean counters rule out a bad port, and the hosts' ability to work part of the time rules out a VLAN mismatch. Each time either device sends a frame, the switch relearns the MAC on that device's port, so P's traffic goes to whichever one spoke last. To confirm, compare the MAC reported by each device's own interface (`ip -br link` or the vendor equivalent), or unplug the device on Gi0/9 and see whether Q's entry stays put. The fix is to give one device a unique MAC, for example by regenerating the cloned VM's NIC address.

> [!question] Transfer: a new situation  
> Two switches are joined by a trunk. Hosts R and S both belong to VLAN 20: R is on switch 1, S is on switch 2. R can reach other VLAN 20 hosts on switch 1 but never S. On switch 2, `show mac address-table` has no entry for R's MAC in any VLAN, while hosts on switch 2 reach each other normally. Name the likely fault and the single next check.
>
> > [!check]- Answer & Why  
> > The likely fault is that **VLAN 20 is not allowed on the trunk**, or is tagged differently at the two ends. R's ARP broadcast is flooded on switch 1 but never crosses the trunk, so switch 2 never sees a frame with R as the source and learns nothing. That *absence* is negative evidence pointing at the trunk. Check the trunk's allowed-VLAN list and the tag setup on both ends (for example `show interfaces trunk`). Because same-switch pairs work, VLAN membership at the access ports is probably right, so the fault is on the path between the switches.

### Retention Anchors

**Decision triggers**

| You see | Run this first | Likely verdict |
| --- | --- | --- |
| One pair fails, link lights green | ARP capture plus both MACs in the switch table | Different VLANs (or a trunk missing a VLAN) |
| Whole LAN slow, utilization high | Flap log plus broadcast counters | Loop |
| One host flaky, counters climbing | Swap cable, port, transceiver | Bad port or cable |
| One MAC alternates between two ports | Compare MACs on the devices themselves | Duplicate MAC |

**Invariants**

- Ethernet has no TTL, so only spanning tree stops a loop.
- A switch learns MACs from the *source* field only.
- A broadcast reaches only its own VLAN.
- A green light proves the physical layer and nothing more.

**Common error traps**

- Trusting IP settings as proof the link layer is healthy.
- Calling every slow LAN a bandwidth problem.
- Capturing at a point where the traffic never passes, then blaming the network.
- Reading an aged-out MAC entry as a dead host.
