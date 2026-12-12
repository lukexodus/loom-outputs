## How a switch learns and forwards

### Advance Organizer

**Goal.** Given a topology and a sequence of frames, you will be able to:

- write down the switch's **MAC table** (its memory of which address lives behind which port) after every frame;
- state which ports each frame leaves from;
- write the switch's decision procedure as code from a blank file.

**What you already have.**

- From *Ethernet frame anatomy*: a frame starts with a 6-byte destination MAC (bytes 0-5), then a 6-byte source MAC (bytes 6-11), then a 2-byte EtherType.
- From *collision and broadcast domains*: a hub repeats every signal out of every other port, while a switch is a bridge that can keep traffic on the ports where it belongs.

**What is new.** Three ideas:

1. **Source-address learning**: filling the MAC table from the source field of arriving frames.
2. **The forward / filter / flood decision**: choosing the output ports for each frame.
3. **Entry aging and unknown-unicast flooding**: forgetting stale entries, and what to do with a destination you have no entry for.

**Vocabulary note.** In this unit, a *port* is a physical socket on the switch where one cable plugs in. It is not the TCP/UDP port number that identifies a process.

**When this applies.** Whenever frames cross a layer-2 switch, which is almost every wired office, home, and datacenter network.

> [!question] Entry Prediction  
> A brand-new switch is powered on. Nobody has configured it, and its MAC table is empty. Host A (on port 1) sends a frame to host B (on port 2). The switch has never heard of B. What does it do with the frame?  
> (a) Drops it, because it does not know where B is. (b) Sends it out port 2 only. (c) Sends it out every port except port 1.

> [!check]- Answer & Why  
> **(c).** A switch that dropped frames to unknown destinations could never start working, because the table only fills when frames are *sent*. It cannot send to port 2 only, because nothing has told it B is there. So it floods: it copies the frame out every port except the one it arrived on. Every host except B ignores the frame because the destination MAC isn't theirs. B accepts it and can reply, and that reply is what teaches the switch where B is. Naive plans such as "configure the table first" or "read the IP address" fail because the switch never needed either.

### Conceptual Why + Worked Example

#### Why the steps work

The switch is given no map. It makes one inference per arriving frame: **a frame that arrived on port $p$ with source MAC $X$ proves that $X$ is reachable through $p$.** It records "X → p" in the MAC table. For each frame it then reads only the destination MAC and does a table lookup, and it never looks at an IP header.

That answers both misconceptions. The switch does not know the topology in advance, because it learns it from the source addresses of frames. It does not forward by IP address, because the destination MAC is at bytes 0-5 of every frame, and that is all it needs.

The decision after learning has three outcomes:

| Situation | Action | Reason |
| --- | --- | --- |
| Destination is in the table, on a *different* port | **Forward** out that one port | Only that segment needs the frame |
| Destination is in the table, on the *same* port the frame arrived on | **Filter** (discard) | The destination already heard it on that shared segment |
| Destination is unknown, or is broadcast/multicast | **Flood** out all ports except the arrival port | Correctness first: no frame gets lost for lack of knowledge |

Group addresses (broadcast and multicast) are flooded in this basic procedure. They can never appear as a *source*, so they never enter the table. The multicast bit is the least significant bit of the first address byte. In `ff:ff:ff:ff:ff:ff` it is 1, which is why broadcast counts as a group address.

```mermaid
flowchart TD
  A[Frame arrives on port p] --> B[Learn: table src = p, record time]
  B --> C{dst is broadcast or multicast?}
  C -- yes --> F[FLOOD: all ports except p]
  C -- no --> D{dst in table and not aged out?}
  D -- no --> F
  D -- yes --> E{table port equals p?}
  E -- yes --> G[FILTER: discard]
  E -- no --> H[FORWARD: that one port]
```

#### Worked example: topology and frames

Addresses are abbreviated to single letters (each stands for a full 48-bit MAC). The table starts empty. Port 4 connects to a hub, with D and E both plugged into the hub.

```mermaid
flowchart LR
  S[Switch] -- port 1 --- A[Host A]
  S -- port 2 --- B[Host B]
  S -- port 3 --- C[Host C]
  S -- port 4 --- H[Hub]
  H --- D[Host D]
  H --- E[Host E]
```

| Frame | Arrives on | Learn | Lookup of destination | Decision | Table after |
| --- | --- | --- | --- | --- | --- |
| F1: A→B | 1 | A=1 | B absent | Flood out 2, 3, 4 | {A:1} |
| F2: B→A | 2 | B=2 | A is on 1 | Forward out 1 | {A:1, B:2} |
| F3: A→B | 1 | A=1 (refresh) | B is on 2 | Forward out 2 only | {A:1, B:2} |
| F4: C→broadcast | 3 | C=3 | Group address | Flood out 1, 2, 4 | {A:1, B:2, C:3} |

**Why each row comes out this way:**

- **F1:** The table is empty, so there is no destination to find. The switch flooded, yet it learned A from the frame's *source* field, so A's location is now known.
- **F2:** Learning B and looking up A happen in that order. A is now known, so the reply goes out port 1 only, and C and the hub see nothing.
- **F3:** Learning again just refreshes A's entry (the stored time is updated). B is known, so only port 2 is used.
- **F4:** The broadcast destination forces a flood, but C is still learned from the source field.

### Entry aging and the table as state

The table cannot grow forever. There are $2^{48}$ possible MAC addresses, far more than any switch could list, so the table is a **cache of hosts heard from recently**. Each entry stores the port and the time it was last refreshed. If no frame with that source arrives for the **aging time**, the entry is deleted. This unit assumes 300 seconds, a common default that is configurable (it varies by vendor).

After deletion, the destination is "unknown" again, and frames for it are flooded until it speaks. Flooding to a destination with no entry is called **unknown-unicast flooding**. Aging also fixes the case where a host unplugs or moves: its old entry eventually disappears instead of misdirecting frames for ever.

This ties back to the earlier unit on **state machines**. The switch's memory for one address X is a small state machine whose events are frame arrivals and a timeout:

| Current state of X | Event | Next state |
| --- | --- | --- |
| absent | frame with source X arrives on port $p$ | present($p$) |
| present($p$) | frame with source X arrives on $p$ | present($p$), timer reset |
| present($p$) | frame with source X arrives on $q \ne p$ | present($q$), timer reset |
| present($p$) | 300 s with no frame from X | absent |

Note that the timeout is an event, just like a frame arrival.

### The decision procedure as code

```python
AGING = 300  # seconds

def is_group(mac):                 # multicast/broadcast: low bit of first byte
    return int(mac.split(":")[0], 16) & 1 == 1

def handle(table, ports, in_port, src, dst, now):
    table[src] = (in_port, now)                       # 1. learn / refresh
    if not is_group(dst) and dst in table:
        out_port, seen = table[dst]
        if now - seen <= AGING:                       # 2. entry still valid
            if out_port == in_port:
                return []                             #    filter
            return [out_port]                         #    forward
    return [p for p in ports if p != in_port]         # 3. flood
```

Learning happens before the lookup, and aging is checked at lookup time, which is a simple way to implement the timeout.

### Faded Example

Continue the worked example. The table is {A:1, B:2, C:3}, and the times are in seconds. F5 is solved for you.

- **F5 (t=60):** D→E arrives on port 4. Learn D=4. E is absent, so flood out 1, 2, 3. Table {A:1, B:2, C:3, D:4}.

> [!question] Your turn  
> Work out these three frames.
>
> - **F6 (t=70):** E→D arrives on port 4.
> - **F7 (t=100):** C→E arrives on port 3.
> - **F8 (t=500):** after 400 seconds of silence, A→B arrives on port 1.
>
> For each, give the learning step, the decision with output ports, and the table afterwards. (Assume the aging time is 300 s.)

> [!check]- Answer & Why  
> **F6:** Learn E=4. D is on port 4, which is the arrival port, so **filter**. There are no output ports. D and E share the hub's segment, so D already heard the frame. Forwarding it back into port 4 would only waste capacity. Table {A:1, B:2, C:3, D:4, E:4}.
>
> **F7:** Refresh C=3. E is on port 4, so **forward** out port 4 only. A and B are spared the frame. Table unchanged apart from C's refresh time.
>
> **F8:** The last refresh of any entry was at t=100, so every entry is $500 - 100 = 400$ s old, which exceeds 300 s, and they have all aged out. Learn A=1. B is unknown, so **flood** out 2, 3, 4. Table {A:1}.
>
> Two ports can map to one segment of several hosts (D and E both → 4). Staleness is judged against refresh time, not against when a host first appeared.

### Boundary Conditions & Failure Modes

| Situation | What happens | Why |
| --- | --- | --- |
| Host moves silently (unplugged and replugged on another port, sending nothing) | Frames for it go to the *old* port and are lost until the host sends a frame or the entry ages out | The table trusts its last observation |
| Host moves and then sends | The entry is overwritten with the new port | Learning always replaces the entry with the latest source-port observation |
| Host that never sends | Frames to it are flooded every time | A host is learned only from frames it sends |
| Table full | New addresses cannot be recorded, so frames to them are flooded | The table has finite capacity (a hardware limit) |
| Destination behind a router | The frame's destination MAC is the *router's* MAC, and the switch handles it like any other | The switch never reads the IP header |

The procedure also assumes the destination MAC is the only thing that matters for forwarding. [Inference] That is why a switch can run at line rate: it needs to read only 12 bytes of the header and do a table lookup.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem and transfer  
> **Part 1 (simulate).** A 3-port switch has P on port 1, Q on port 2, and R on port 3. The table starts empty, and the aging time is 300 s. Frames, in order:
>
> - t=0: P→Q arrives on 1
> - t=10: Q→P arrives on 2
> - t=20: R→Q arrives on 3
> - t=30: Q→R arrives on 2
> - t=400: P→Q arrives on 1
>
> For each frame give the output ports and the table afterwards.
>
> **Part 2 (novel case).** Starting just after t=30 (all three hosts known), Q is unplugged from port 2 and replugged into port 3, sending nothing. At t=50, P→Q arrives on port 1. Then at t=60, Q→P arrives on port 3. At t=70, P→Q arrives on port 1 again. What happens to each of these three frames?
>
> **Part 3 (write it).** From a blank file, write the function that takes a table, the list of ports, the arrival port, source, destination, and the current time, and returns the list of output ports.

> [!check]- Answer & Why  
> **Part 1:**
>
> - t=0: learn P=1; Q unknown → flood out 2, 3. Table {P:1}.
> - t=10: learn Q=2; P is on 1 → forward out 1. Table {P:1, Q:2}.
> - t=20: learn R=3; Q is on 2 → forward out 2. Table {P:1, Q:2, R:3}.
> - t=30: refresh Q=2; R is on 3 → forward out 3. Table unchanged apart from Q's time.
> - t=400: every entry has expired (P last seen at t=0, so 400 s old; Q at t=30, 370 s; R at t=20, 380 s). Learn P=1; Q unknown → flood out 2, 3. Table {P:1}.
>
> **Part 2:** At t=50 the table still says Q is on port 2 and the entry is fresh (age 20 s), so the switch forwards out port 2, where nobody is listening. The frame is lost. At t=60, Q's frame arrives on port 3, and the switch overwrites the entry (Q=3) and forwards out port 1 to P. At t=70, the lookup finds Q on port 3 and forwards correctly. The lesson is that the table is a belief based on the last evidence, and a new source observation corrects it.
>
> **Part 3:** The code from the worked example is a correct answer. The three requirements are:
>
> - learn from the *source* before the lookup;
> - treat group destinations and expired or absent entries as "flood";
> - filter when the table port equals the arrival port, and flood to all ports except the arrival port.
>
> Any version that forwards a frame back out its arrival port, or learns from the destination, is wrong.

### Retention Anchors

**Decision triggers**

- Frame arrives → learn the source first, then look up the destination.
- Destination unknown, expired, broadcast, or multicast → flood all ports except the arrival port.
- Destination known on the arrival port → filter. Known on another port → forward there only.

**Invariants**

- The table maps MAC → (port, last-seen time) and is built only from source addresses.
- A switch never forwards a frame out the port it came in on.
- Aging turns "known" back into "unknown", and flooding is always the safe fallback.

**Common error traps**

- Learning from the destination field instead of the source.
- Thinking the switch reads IP addresses; it reads only the destination MAC (bytes 0-5) and source MAC (bytes 6-11).
- Forgetting to flood out the *other* ports when the destination is unknown.
- Forgetting that two hosts behind a hub share one port, so frames between them are filtered.
