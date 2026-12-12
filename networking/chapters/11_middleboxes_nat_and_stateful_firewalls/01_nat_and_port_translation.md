## NAT and port translation

### Advance Organizer

**Where you are.** Chapter 11 is about *middleboxes*: devices in the middle of a path that do more than forward packets, because they also rewrite or judge them. This unit covers the first one, **NAT** (Network Address Translation). The next unit (stateful firewalls and connection tracking) covers devices that make allow-or-block decisions on purpose. NAT is not that, and this unit shows why.

**Three refreshers you need.**

- **Ports** (ch07.it01): a 16-bit port number says which process on a host should receive a packet. A connection is named by source IP, source port, destination IP, destination port, and the protocol (TCP or UDP).
- **Private addresses** (ch04.it04): ranges such as 192.168.0.0/16 can be reused by any home or office network and are never routed across the public internet.
- **What a router does to one packet** (ch05.it06): validate, look up the route, decrement TTL, re-encapsulate in a new link header.

**The problem.** IPv4 has $2^{32}$ (about 4.3 billion) addresses, fewer than the world's internet-connected devices. So a household typically gets *one* public address, meaning one that internet routers will route. Everything inside uses private addresses. But a packet leaving your laptop says "from 192.168.1.10", and a server's reply to that address has no route back across the internet. NAT is the repair. A router at the edge rewrites the packet on the way out and remembers how to undo the rewrite on the way back.

**By the end** you will be able to write a packet before and after NAT and the table entry it creates. You will also be able to predict what happens to a reply, to *unsolicited* inbound traffic (traffic nobody inside asked for), and to a protocol that writes addresses inside its data.

> [!question] Entry Prediction  
> A home router has one public address, 203.0.113.5. Laptop A (192.168.1.10) and laptop B (192.168.1.11) each open a connection to the same web server, 198.51.100.7 port 443, and both happen to pick source port 50000.
>
> Suppose the router's only job were to replace each packet's source **IP address** with 203.0.113.5 and leave ports alone. The server answers both, so two replies arrive addressed to 203.0.113.5, port 50000.
>
> Commit to an answer before opening the check: can the router tell which laptop each reply belongs to? What would it have to change and remember to fix this?
>
> > [!check]- Answer & Why  
> > **No.** With only the IP swapped, both connections would leave the router with identical source IP (203.0.113.5), source port (50000), destination IP and destination port. From the server's side they would be *the same connection*, with two laptops' data mixed together. The router could not separate the replies either, because nothing in them distinguishes A from B.
> >
> > The fix is to **also rewrite the port** for one of them (say B's becomes 50001) and **write the pairing in a table**: inside IP and port on one side, public port on the other. A reply to 50001 is then looked up, and B's real address and port are put back. This is *port translation*, the heart of this unit.

### Concrete-to-Abstract Model

#### Concrete: one packet before and after

The router has an **inside** (LAN) side, 192.168.1.1, and an **outside** (WAN) side, the public address 203.0.113.5. Laptop A sends the first packet of a TCP connection. Here is that packet as it leaves A and as it leaves the router:

| Field | Leaving laptop A (inside) | Leaving the router (outside) | Why |
| --- | --- | --- | --- |
| Source IP | 192.168.1.10 | **203.0.113.5** | A private source cannot receive a reply |
| Source port | 50000 | **50000** (kept, because it was free) | Rewritten only if it collides |
| Destination IP | 198.51.100.7 | 198.51.100.7 | The router does not touch where the packet is going |
| Destination port | 443 | 443 | Same |
| TTL | 64 | **63** | Ordinary per-hop decrement |
| IP header checksum | valid for old header | **recomputed** | TTL and source IP changed |
| TCP checksum | valid for old fields | **recomputed** | It covers a pseudo-header holding both IPs, plus the ports |

If the router forgot the TCP checksum, the server would see a mismatch and silently discard the packet. This is the "right-looking packet, nothing arrives" signature.

When B's packet arrives from 192.168.1.11 port 50000, public port 50000 is already taken. The router picks the next free one, 50001. The router's memory, the **translation table**, now holds:

| Protocol | Inside (private) | Outside (public) | Remote peer |
| --- | --- | --- | --- |
| TCP | 192.168.1.10:50000 | 203.0.113.5:50000 | 198.51.100.7:443 |
| TCP | 192.168.1.11:50000 | 203.0.113.5:50001 | 198.51.100.7:443 |

**Names.** Rewriting the *source* fields is **source NAT**. The version that also rewrites ports so many inside hosts share one public address is **PAT** (port address translation). Home routers call all of this simply "NAT".

#### Representational: the round trip

```mermaid
sequenceDiagram
    participant A as Laptop A 192.168.1.10
    participant B as Laptop B 192.168.1.11
    participant R as NAT router 203.0.113.5
    participant S as Server 198.51.100.7
    A->>R: src 192.168.1.10:50000 to 198.51.100.7:443
    Note over R: row 1 created, source rewritten
    R->>S: src 203.0.113.5:50000 to 198.51.100.7:443
    B->>R: src 192.168.1.11:50000 to 198.51.100.7:443
    Note over R: public port 50000 is busy, row 2 uses 50001
    R->>S: src 203.0.113.5:50001 to 198.51.100.7:443
    S-->>R: src 198.51.100.7:443 to 203.0.113.5:50001
    Note over R: row 2 found, destination rewritten
    R-->>B: src 198.51.100.7:443 to 192.168.1.11:50000
```

Read it top to bottom. An **outbound** packet creates the row and rewrites the *source*. The **reply** is the only thing that uses the row in reverse, rewriting the *destination*. The server only ever sees 203.0.113.5.

#### Abstract: the invariant

1. **Outbound, inside to outside.** Find or create a row for (protocol, inside IP, inside port). Rewrite the source to the row's public IP and port. Decrement TTL and recompute checksums.
2. **Inbound, outside to inside.** Look up a row by (protocol, public port). If found, rewrite the *destination* back to the inside IP and port, then forward.
3. **Only headers are edited.** The payload passes through byte for byte.

```mermaid
flowchart TD
    P[Packet arrives on the public side for the router public IP] --> Q{Row for this protocol and public port?}
    Q -- yes --> R[Rewrite destination to inside IP and port, fix checksums, TTL minus 1, forward]
    Q -- no --> S{Port-forward rule configured?}
    S -- yes --> R
    S -- no --> T[No inside host to choose: nothing is delivered inside]
```

**Spiral link.** In ch05.it02 you learned that a router changes the link header and TTL, while IP addresses and ports stay the same end to end. A NAT router is the deliberate exception: it edits the endpoint fields themselves. In the whole-journey skeleton of ch01.it06 (resolve, connect, secure, request, respond, close), the *connect* step quietly passes through this edit at the home router.

#### The price tag

Each cost below follows directly from rules 2 and 3:

| Cost | Why it follows | What you see |
| --- | --- | --- |
| **End-to-end addressing breaks** | The server sees the router's address, not the laptop's. Two hosts behind *different* NATs cannot start a connection to each other, because each one's first packet is unsolicited at the other's router. | Many users look like one address. Direct peer-to-peer needs workarounds such as a public relay that both sides connect out to. |
| **Protocols that write addresses in their data** | Rule 3: the payload is not edited, so a private address typed inside it leaks out unchanged. | A protocol-specific helper in the router can patch one known protocol, but it is brittle. |
| **CGNAT** (carrier-grade NAT) | An internet provider runs a *second* NAT in its own network, sharing each public address among many customers. Your router's "public" side then holds an address from the shared range 100.64.0.0/10. | Port forwards on your router cannot help. One public address has only $2^{16} = 65{,}536$ ports per protocol, so 100 customers get roughly 650 each. |

Rows are also not permanent. The router eventually removes them, and the next unit covers when and how.

### Worked -> Faded Practice + Misconception Repair

#### Worked example, part 1: the protocol is part of the key

Start from the two-row table above (the router is 203.0.113.5).

**Step 1. Laptop C sends a UDP DNS query:** source 192.168.1.12:50000, destination 192.0.2.53:53, TTL 64.

- No row exists for this inside address and port, so the router creates one.
- Public UDP port 50000 is free. The two existing rows with 50000 are *TCP*, and TCP and UDP port numbers are separate spaces. So the router keeps 50000.
- Row added: `UDP 192.168.1.12:50000 ↔ 203.0.113.5:50000, remote 192.0.2.53:53`.
- Packet sent out: source **203.0.113.5:50000**, TTL **63**, IP and UDP checksums recomputed.
- **Why:** the protocol must be part of the lookup key. Without it, UDP 50000 and TCP 50000 would be confused.

**Step 2. The reply arrives:** source 192.0.2.53:53, destination 203.0.113.5:50000, UDP, TTL 55.

- The router looks up (UDP, public port 50000). It finds C's row, *not* laptop A's TCP row, even though the number is the same.
- Destination rewritten to **192.168.1.12:50000**. TTL becomes 54. Checksums are recomputed because both the destination IP and the destination port changed.
- **Why:** the reply uses the row in reverse. The source (192.0.2.53:53) stays as is, because the router only restores the *inside* end.

#### Worked example, part 2: uninvited traffic and port forwarding

**Step 3. An unsolicited packet:** a TCP SYN from 192.0.2.99:41000 to 203.0.113.5:8080.

- The lookup for (TCP, 8080) finds no row, and no rule exists.
- The router has no inside host it could rewrite the destination to. Nothing is delivered inside. The router itself may ignore the packet or refuse it.
- **Why:** this is not a judgment about 192.0.2.99. There is simply *nowhere to send it*.

**Step 4. The administrator adds a port-forward rule:** `TCP public 8080 → 192.168.1.20:80`.

- This is a row written by hand in advance. The same SYN now matches it. The destination is rewritten to 192.168.1.20:80 and the packet is forwarded.
- **Why:** an outbound packet is no longer needed to create the mapping, because configuration supplies it. From then on, *anyone* on the internet who sends to that public port reaches that inside machine.

#### Faded practice: a protocol that writes addresses into its data

FTP (File Transfer Protocol, an older file-moving protocol) in *active mode* has the **server open a second connection back to the client**. To say where, the client types its own address into the payload as ASCII text:

`PORT 192,168,1,10,19,137`

The first four numbers are the IP. The last two are the port's high and low bytes: $19 \times 256 + 137 = 5001$. The client's control connection (192.168.1.10:50010 to 198.51.100.7:21) was translated to 203.0.113.5:50010. NAT edited those *headers* and left the text alone, so the `PORT` line crosses unchanged. **Given so far:** the server reads it as 192.168.1.10, port 5001.

> [!question] Faded step  
> (a) Where will the server try to open the data connection?  
> (b) Will it work? What does the user see?  
> (c) A protocol-specific helper in the router rewrites the text, planning to map public port 5001 to 192.168.1.10:5001. Write the `PORT` line it must put into the payload.
>
> > [!check]- Answer & Why  
> > **(a)** 192.168.1.10:5001. The server obeys the text it was given.
> >
> > **(b)** It fails. 192.168.1.10 is a private address with no route across the internet, so the server's SYN goes nowhere. The control connection still works, so login and commands succeed, but directory listings and transfers hang and then time out. It is a *partial* failure, which is typical of embedded addresses.
> >
> > **(c)** `PORT 203,0,113,5,19,137`. The port is unchanged ($19 \times 256 + 137 = 5001$), and the IP becomes the router's public address. The helper must *also* create a row for public TCP 5001 pointing to 192.168.1.10:5001. Otherwise the server's incoming SYN would be unsolicited and have no row. The text also gets one byte shorter (`192,168,1,10` is 12 characters, `203,0,113,5` is 11), which shifts later TCP sequence numbers. That is one reason such helpers are brittle.

#### Misconception repair

**Misconception 1: "NAT by itself is a security feature that blocks attacks."**

*Why it feels true:* scanning a home's public address usually finds nothing, because step 3 above delivers nothing inside.

*Why it is wrong:*

- **The block is a side effect.** Unsolicited packets are not delivered because no row names an inside host. NAT never examines whether traffic is harmful, and it makes no allow-or-block decision. That kind of deliberate decision is the next unit's topic.
- **Outbound traffic creates rows.** A laptop that visits a bad page, downloads a malicious file or runs malware that phones home sends packets out, so replies flow in through the new row.
- **Port-forward rows are open doors.** In step 4, anyone can reach the forwarded service.
- **Some routers are loose.** Strict ones require the sender to match the row's remote peer. Looser ones accept *anything* addressed to the public port. Behavior varies, so it is not a dependable barrier.
- **IPv6 shows the difference.** Home routers carrying IPv6 usually do not translate at all. Whatever protection exists there comes from deliberate filtering rules, a separate mechanism.

*Corrected model:* NAT repairs addressing. Its accidental "nothing to deliver to" behavior is not a security control.

**Misconception 2: "NAT changes only the IP address, not the port."**

*Discriminating test:* the prediction scenario. If only the IP changed, A's and B's connections (both from port 50000 to the same server) would be indistinguishable on the wire, and replies could not be separated.

*Corrected model:* the **port is what lets many inside hosts share one public IP**. Often the router keeps your port when it is free, which is why the rewrite is easy to miss. You can check it yourself. If a server's log shows a different source port than your laptop's `ss -tn` shows for the same connection, a port rewrite happened in between.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In 3 to 4 sentences, explain why a server's reply reaches laptop B even though the server never learned B's real address, and why a packet sent to the same public port by a stranger would *not* reach B. Use the words "row" and "public port".
>
> > [!check]- Answer & Why  
> > B's outbound packet made the router create a **row** pairing B's inside address and port with a **public port** (say 50001), and the server saw only the router's address and that port. The server's reply is addressed to that public port, so the router finds the row and rewrites the destination back to B's inside address. A stranger's packet to the same public port *could* match the same row on a loose router, but a stranger probing a port with no row finds nothing to rewrite to, so nothing is delivered inside. The mapping exists because B spoke first, not because the router judged anyone trustworthy. That also shows why this is not a security feature.

> [!question] Novel application: write the packet  
> The table holds this row: `UDP 192.168.1.30:40001 ↔ 203.0.113.5:62000, remote 192.0.2.53:53`. This packet arrives on the public side: source 192.0.2.53:53, destination 203.0.113.5:62000, UDP, TTL 57. Write the packet the router sends onto the LAN and say which checksums are recomputed and why. Then say what could differ if the same packet instead came from 192.0.2.99:53.
>
> > [!check]- Answer & Why  
> > **Forwarded packet:** source 192.0.2.53:53 (unchanged), destination **192.168.1.30:40001**, UDP, TTL **56**.
> >
> > **Checksums:** the IP header checksum is recomputed because TTL and the destination IP changed. The UDP checksum is recomputed because its pseudo-header contains the destination IP and its header contains the destination port, and both changed.
> >
> > **From 192.0.2.99:53:** a strict router checks the sender against the row's remote peer and drops it. A looser router matches on public port alone and forwards it. This variation is one more reason not to rely on NAT as protection.

> [!question] Novel application: diagnose a port forward  
> A friend runs a game server at 192.168.1.50 on TCP 25565 and sets a forward on the home router: `TCP public 25565 → 192.168.1.50:25565`. The server works from other laptops at home, but friends outside cannot connect. The router's status page shows its WAN address as 100.71.8.20. (a) What is the most likely cause? (b) Name one test that confirms it. (c) Name two ways around it.
>
> > [!check]- Answer & Why  
> > **(a)** 100.71.8.20 lies inside 100.64.0.0/10, the shared carrier-grade NAT range. The provider runs a second NAT in front of this router. Inbound packets hit the provider's NAT, which has no row for them (nobody inside it asked) and no forward rule, so the friend's packets never reach the home router. The forward rule there is correct but never sees them.
> >
> > **(b)** Compare the WAN address on the router's status page with what an outside service reports, for example `curl ifconfig.me` in a terminal. A WAN address in 100.64.0.0/10 that differs from the outside-reported one confirms CGNAT. Matching addresses would point away from CGNAT.
> >
> > **(c)** Ask the provider for a real public address (some offer one on request, often at extra cost). Or route the game through a relay or hosted server that both sides connect *out* to, which needs no inbound mapping. IPv6, where both ends have it, avoids translation entirely.

### Retention Anchors

**Core primitives**

- A **translation table row**: protocol, inside IP:port, public IP:port, and the remote peer.
- **Outbound:** rewrite the source and create a row. **Inbound:** look up by (protocol, public port) and rewrite the destination.
- Every rewrite also means **TTL − 1** and **recomputed IP and TCP/UDP checksums**.

**Causal edges**

- Private source address → no route back → the edge router substitutes its public address.
- Many inside hosts, one public IP → the **port** must be rewritten and remembered to tell replies apart.
- No row, or no forward rule → no inside host to choose → unsolicited traffic is not delivered inside.
- Headers edited, payload not → addresses typed inside data leak through → partial failures such as FTP's data connection.
- Many customers behind one carrier address → CGNAT → no inbound mappings you control, and a shared budget of $2^{16}$ ports.

**Boundary conditions**

- TCP and UDP port spaces are separate, so the protocol is part of the key. Ping has no ports, so routers use the ICMP echo identifier instead.
- Router strictness about sender matching varies, and NAT is **not** a security control. Deliberate allow-or-block rules are the next unit.
- IPv6 has enough addresses that translation is normally unnecessary.
- The earlier rule that addresses and ports "stay the same per hop" holds for ordinary routers, and a NAT router is the intended exception.
