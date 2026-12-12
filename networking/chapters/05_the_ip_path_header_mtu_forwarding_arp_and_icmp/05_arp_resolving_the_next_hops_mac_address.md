## ARP: resolving the next hop's MAC address

### Advance Organizer

**Goal:** Narrate the frames a host sends the first time it talks to a new destination, read an ARP packet from hex bytes, and predict what goes wrong when the host's remembered answers are missing, old, or in conflict.

**Prerequisites (one-line refreshers):**

- *Next-hop decision (ch05.it04):* A host compares the destination to its own subnet. If it is on-link, the next hop is the destination itself. Otherwise the next hop is the gateway, the router the host hands off-subnet traffic to.
- *Switch learning (ch03.it05):* A switch records each frame's source MAC against the port it arrived on. It sends frames for known MACs out one port and floods broadcasts out all ports.

**When this applies:** IPv4 on Ethernet, whenever a host has chosen a next-hop IP address and needs the matching MAC address to build the frame. Assumed default: ARP means IPv4 over Ethernet throughout this unit.

**New terms, defined once:**

- **ARP (Address Resolution Protocol):** a tiny protocol in which a host asks "which MAC address belongs to this IP address on my link?"
- **Neighbor cache** (also called the *ARP cache* or *ARP table*): a small table in the host's memory that stores recent IP → MAC answers, so the host does not ask again for every packet.
- **Gratuitous ARP:** an ARP message a host sends without being asked, announcing its own IP → MAC pair.

**Why we need this now:** Last time, you learned that the Ethernet frame header needs a destination MAC. The IP layer only produces an IP address. ARP is the missing translation step between the two.

---

> [!question] Entry Prediction  
> Host A is `192.168.1.10/24`. Its gateway is `192.168.1.1`. A wants to send data to a server at `203.0.113.9`, which is on a different network.
>
> 1. Whose MAC address goes in the *destination MAC* field of A's frame?
> 2. Which IP address will A ask about when it sends an ARP request?
>
> Commit to answers before reading on.

> [!check]- Answer & Why
>
> 1. The **gateway's** MAC address.
> 2. `192.168.1.1`, the gateway's IP address, **not** `203.0.113.9`.
>
> A MAC address only means something on one link, and A's link ends at the gateway. A frame addressed to the server's MAC could never be delivered, because the server isn't on A's link. A's next-hop decision picks the gateway, so the question A needs answered is "what is the gateway's MAC?" The server's IP address stays untouched inside the IP header. Only the link-layer addressing points at the gateway.

---

### Conceptual Why + Worked Example

#### Why the procedure works

Two facts combine here:

1. The frame needs a MAC address, but the next hop is known only by IP address. Something must map one to the other.
2. The host does not know the mapping, and a central directory would be slow and fragile. So the host **asks everyone on the link at once** and lets the owner of that IP address answer. This works because of the broadcast address (`ff:ff:ff:ff:ff:ff`): every device on the link receives the frame, but only the owner of the IP responds.

Because a broadcast is never forwarded by a router, the question reaches only the local link. That is why ARP can only ever resolve a **next hop on your own link**.

#### Worked example: first contact with an off-subnet server

Setup: Host A (`192.168.1.10/24`, MAC `aa:aa:aa:00:00:0a`) and gateway G (`192.168.1.1`, MAC `bb:bb:bb:00:00:01`) share a switch. A wants to send to `203.0.113.9`. A's neighbor cache is empty.

**Step 1: Next-hop decision.** A ANDs `203.0.113.9` and its own address with `255.255.255.0`. The network parts differ, so the destination is off-link. *Rationale:* this is the same-subnet test you already know. The result tells A the next hop is the gateway, `192.168.1.1`.

**Step 2: Neighbor cache lookup.** A looks for `192.168.1.1` in its cache and finds nothing. *Rationale:* without a MAC address A cannot build the frame, so it must pause the packet and ask.

**Step 3: ARP request (broadcast).** A sends "Who has `192.168.1.1`? Tell `192.168.1.10`." The Ethernet destination is `ff:ff:ff:ff:ff:ff`. *Rationale:* A has no idea who owns the answer, so it asks the whole link.

**Step 4: The switch floods it.** *Rationale:* a broadcast destination is never in the MAC table. The switch does learn from the *source*, so it now associates `aa:aa:aa:00:00:0a` with A's port.

**Step 5: Only G answers.** Every host on the link receives the request. Hosts whose IP does not match ignore it. G matches, and typically also records A's IP → MAC pair, since A will likely talk back.

**Step 6: ARP reply (unicast).** G sends "`192.168.1.1` is at `bb:bb:bb:00:00:01`," addressed directly to A's MAC. *Rationale:* G learned A's MAC from the request, so it does not need to broadcast again. The switch also already knows A's port, so the reply goes only there.

**Step 7: A stores the answer and sends.** A saves `192.168.1.1 → bb:bb:bb:00:00:01` in its cache, then sends the original packet in a frame with destination MAC `bb:bb:bb:00:00:01` and destination IP `203.0.113.9`.

```mermaid
sequenceDiagram
    participant A as Host A 192.168.1.10
    participant S as Switch
    participant G as Gateway 192.168.1.1
    Note over A: Next hop is 192.168.1.1. Cache is empty.
    A->>S: ARP request, dst ff:ff:ff:ff:ff:ff, who has 192.168.1.1
    Note over S: Learns A's MAC on A's port. Floods broadcast.
    S->>G: ARP request (flooded)
    G->>S: ARP reply, unicast to A, 192.168.1.1 is at bb:bb:bb:00:00:01
    S->>A: ARP reply (forwarded to one port)
    Note over A: Cache stores gateway IP to MAC
    A->>S: Data frame, dst MAC = gateway MAC, dst IP = 203.0.113.9
    S->>G: Data frame
```

---

#### Reading the ARP request from bytes

Spiral link to **Ethernet frame anatomy**: the frame wrapper uses EtherType `0x0806` (ARP), as `0x0800` means IPv4. The ARP packet is the payload, with fixed fields at fixed offsets, a header layout you have already met.

| Offset (bytes) | Hex | Field | Meaning in this request |
| --- | --- | --- | --- |
| 0–1 | `00 01` | Hardware type | Ethernet |
| 2–3 | `08 00` | Protocol type | IPv4 |
| 4 | `06` | Hardware address length | 6 bytes (a MAC) |
| 5 | `04` | Protocol address length | 4 bytes (an IPv4 address) |
| 6–7 | `00 01` | Opcode | 1 = request, 2 = reply |
| 8–13 | `aa aa aa 00 00 0a` | Sender MAC | A |
| 14–17 | `c0 a8 01 0a` | Sender IP | 192.168.1.10 |
| 18–23 | `00 00 00 00 00 00` | Target MAC | Unknown, so zeros |
| 24–27 | `c0 a8 01 01` | Target IP | 192.168.1.1 |

The ARP packet is only 28 bytes. The Ethernet payload must be at least 46 bytes to reach the 64-byte minimum frame (14-byte header + 46 + 4-byte frame check sequence), so the sender adds 18 bytes of padding.

**Refuted misconception:** Nobody on A's link ever ARPs for `203.0.113.9`. The request in Step 3 names only the gateway.

---

### Neighbor cache, timeouts, and gratuitous ARP

#### The cache is a set of remembered answers that expire

The cache exists because asking before *every* packet would double the traffic. But the mapping can change: a network card is swapped, an address is reassigned, a backup router takes over. So entries are **not permanent**. Each learned entry has a timeout, and when it expires the host must confirm the answer again.

Lifetimes differ by operating system and settings. I cannot verify the value on your system, so read it there rather than relying on a number from me. Entries an administrator creates by hand (*static* entries) are the exception, since they do not expire.

```mermaid
stateDiagram-v2
    [*] --> NoEntry
    NoEntry --> Incomplete: need MAC, send request
    Incomplete --> Resolved: reply arrives
    Incomplete --> Failed: no reply after retries
    Resolved --> Stale: timer expires
    Stale --> Resolved: re-ask succeeds
    Stale --> Failed: re-ask unanswered
    Failed --> NoEntry: failure record times out
```

State names vary by system. Linux's `ip neigh` shows words such as `REACHABLE`, `STALE`, `INCOMPLETE`, and `FAILED`, which map onto these boxes. Here, **timeouts are events** that move an entry between states, just like the transition tables you have used before.

#### Gratuitous ARP: an answer to a question nobody asked

A gratuitous ARP has the sender's IP and the target's IP set to the **same address**: the host's own. It is sent without being asked, and it does two jobs:

- **Announce:** "`192.168.1.1` is now at this MAC." Neighbors who hold an old entry update it. A backup router uses this to take over quickly.
- **Detect conflicts:** If a host announces an IP and *some other* host replies, two machines claim one address.

#### The three cache-failure patterns

| Cache condition | What happens | What you observe |
| --- | --- | --- |
| **Missing** (no reply to the request) | Packet waits, then is dropped | Repeated ARP requests with no replies in a capture. `ip neigh` shows `INCOMPLETE` or `FAILED`. |
| **Stale or wrong** (cached MAC is outdated) | Frames go to the old MAC, so the real device never sees them | IP settings look right, yet nothing arrives, often until the entry expires or is cleared. |
| **Conflicting** (two hosts claim one IP) | Two replies with different MACs. The cache flips between them. | Intermittent failures. Traffic works, then fails, then works. |

**Hands-on (optional):** run `ip neigh show` (Linux) or `arp -a` (macOS/Windows) to read your own cache. To watch the frames, capture with `tcpdump -n -e arp` and generate new traffic, for example by opening a connection to an address on your subnet that you have not contacted lately.

---

### Faded Example

Host B is `10.0.0.5/24` with gateway `10.0.0.1`, and its cache is empty. B sends one packet to `10.0.0.77` and another to `10.0.1.9`. Complete the missing parts.

> [!question] Fill in the blanks  
> **Packet 1, destination `10.0.0.77`:**
>
> 1. Same-subnet test: the network part of `10.0.0.77` is `____`, so the destination is (on-link / off-link).
> 2. Next hop IP: `____`.
> 3. ARP request asks: "Who has `____`?" The Ethernet destination MAC is `____`.
>
> **Packet 2, destination `10.0.1.9`:**  
> 4. Same-subnet test result: (on-link / off-link). Next hop IP: `____`.  
> 5. If the gateway's entry is already cached from earlier, how many new ARP requests does B send for Packet 2?

> [!check]- Answer & Why
>
> 1. `10.0.0.0`. It matches B's own network, so the destination is **on-link**.
> 2. `10.0.0.77` (the destination itself, since it is on the same link).
> 3. "Who has `10.0.0.77`?" The Ethernet destination is `ff:ff:ff:ff:ff:ff`. *Why:* for an on-link destination the host ARPs for the destination directly. This is the contrast case to the worked example, where the target was the gateway.
> 4. **Off-link.** `10.0.1.0` differs from `10.0.0.0`. The next hop is `10.0.0.1`, the gateway.
> 5. **Zero.** The cache already holds the gateway's mapping, so B builds the frame immediately. *Why:* the cache exists to avoid repeating this question for every packet, and it also means all off-subnet traffic reuses one entry, the gateway's.

---

### Boundary Conditions & Failure Modes

**1. Wrong subnet mask on the host.** Suppose a host is misconfigured with a mask so short that a remote server looks on-link. The host ARPs for the *server's* IP. Nobody on the link owns it, so no reply comes and the entry sits at `INCOMPLETE` or `FAILED`. This is the one situation where a host really does "ARP for a remote server," and it is a bug, not normal operation.

**2. The gateway is down or in the wrong VLAN.** The request broadcast never reaches it, so there is no reply. The host cannot reach anything off-subnet even though its settings look right. From the cache alone you cannot tell "gateway absent" from "gateway on another VLAN." A capture on the host shows requests going out and nothing coming back.

**3. Stale entry after a device swap.** The new device has the same IP but a different MAC. Until the old entry expires or a gratuitous ARP refreshes it, frames go to a MAC that no longer exists.

**4. Duplicate address.** Two hosts answer one request. The cache flips, and the symptom is *intermittent* failure rather than total failure, which makes it hard to spot.

**5. ARP has no authentication.** A host accepts a reply from whoever sends one. That is why a wrong claim, accidental or deliberate, can overwrite a good entry.

**6. Not ARP's job.** ARP never crosses a router. It resolves the next hop on one link only. Reaching a remote host is the router's job, which the next unit covers.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: read this packet  
> This is the 28-byte ARP payload of a frame (spaces added for readability):
>
> `00 01 08 00 06 04 00 02 02 00 00 00 00 01 0a 00 00 01 02 00 00 00 00 05 0a 00 00 05`
>
> 1. Is it a request or a reply?
> 2. Which IP address is being resolved, and what MAC address is the answer?
> 3. What IP → MAC entry will the receiver store?
> 4. Will the Ethernet destination MAC of this frame be broadcast or unicast, and to whom?

> [!check]- Answer & Why
>
> 1. **Reply.** Opcode is bytes 6–7 = `00 02`.
> 2. Sender fields are bytes 8–17. Sender MAC = `02:00:00:00:00:01` and sender IP = `0a 00 00 01` = `10.0.0.1`. So the answer is "`10.0.0.1` is at `02:00:00:00:00:01`."
> 3. `10.0.0.1 → 02:00:00:00:00:01`. A reply's sender fields carry the answer, and the receiver is the host that asked.
> 4. **Unicast**, to `02:00:00:00:00:05` (the target MAC at bytes 18–23, the original asker, whose IP is `10.0.0.5`). The responder learned the asker's MAC from the request, so it does not need to broadcast.

> [!question] Transfer: the router swap  
> A company replaces its gateway router (`192.168.1.1`) with a new unit that has the **same IP** but a **different MAC**. Right afterwards, laptops that were online before the swap cannot reach the internet, while laptops freshly booted can. IP, mask, and gateway settings on every laptop are identical and correct.
>
> 1. Explain why the two groups behave differently.
> 2. Name two ways the problem goes away.
> 3. What ARP message should the new router send at startup to help?

> [!check]- Answer & Why
>
> 1. Laptops that were online hold a cached entry `192.168.1.1 → old MAC`. They send frames to a MAC that no longer exists, so those frames are never accepted. Freshly booted laptops have an empty cache. They broadcast an ARP request, the new router answers, and they learn the new MAC.
> 2. (a) Wait for the stale entry to expire, after which the laptop re-asks and learns the new MAC. (b) Clear or refresh the entry manually, or have the router announce itself with a gratuitous ARP (see 3).
> 3. A **gratuitous ARP** announcing "`192.168.1.1` is at the new MAC." Neighbors that receive it update their entries immediately, without waiting for the timeout.
>
> *Diagnostic lesson:* when settings are correct but traffic dies and only some hosts are affected, compare their neighbor caches before suspecting the network.

---

### Retention Anchors

**Decision triggers**

| When you see... | Do this |
| --- | --- |
| Destination is off-subnet | Expect ARP for the **gateway**, not the destination |
| Destination is on-subnet | Expect ARP for the **destination** |
| Settings look right but traffic dies | Check the neighbor cache for `INCOMPLETE`, `FAILED`, or a wrong MAC |
| Repeated ARP requests, no replies | The target is absent, on another VLAN, or the mask is wrong |
| Cache flips between two MACs | Suspect duplicate IP, then look for a gratuitous ARP |

**Invariants**

- Request = broadcast. Reply = unicast.
- ARP stays on one link and never crosses a router.
- The ARP packet is 28 bytes (Ethernet/IPv4), padded to meet the minimum frame size.
- The destination IP address inside the packet never changes. Only the link-layer destination does.

**Common error traps**

- ❌ "The host ARPs for the remote server's MAC." ✅ It ARPs for the next hop's MAC.
- ❌ "Entries are permanent once learned." ✅ Learned entries expire. Only static entries stay.
- ❌ "A gratuitous ARP is a reply to a request." ✅ It is unsolicited, with sender IP equal to target IP.
- ❌ "Cache entry exists, so the device is reachable now." ✅ The entry only records a past answer, and the device may have changed or gone.
