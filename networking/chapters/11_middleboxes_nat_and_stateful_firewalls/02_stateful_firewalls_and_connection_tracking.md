## Stateful firewalls and connection tracking

### Advance Organizer

**Where this fits.** So far you have followed a packet from the wire up through Ethernet, IP routing, TCP and the host stack. Chapter 11 covers *middleboxes*: devices that sit on the path between two endpoints, look at packets, and sometimes change or discard them. The previous unit covered NAT, which keeps a translation table that rewrites an inside address and port to an outside one and remembers the mapping so replies can be rewritten back. This unit covers the **firewall**, a middlebox that decides which packets may pass.

**The problem it solves.** A network wants its inside hosts to start conversations with the outside world (a laptop fetching a web page) without letting outsiders start conversations with inside hosts (a stranger probing for an open login service). The reply to your web request is itself an "inbound" packet, so a firewall cannot just ban everything arriving from outside. It has to tell *replies to our conversations* apart from *unsolicited arrivals*.

**New ideas (three):**

1. Stateless filtering vs stateful tracking
2. Tracking states (new, established, related) and their timeouts
3. Default-deny policy and rule order

You will also need one earlier fact: a TCP connection ends politely with a FIN in each direction (followed by the TIME_WAIT wait) or abruptly with an RST.

> [!question] Entry Prediction  
> A home router has exactly one rule: "allow packets going from inside to outside." No rule mentions packets coming in. Your laptop (192.168.1.10) opens a web page on a server (203.0.113.5, port 443). Will the server's reply packets get through? And what, if anything, must the router *remember* for your answer to be true?

> [!check]- Answer & Why  
> Yes, the replies get through, provided the router remembers something. It must keep a record of the conversation your laptop started: which two addresses and which two ports are involved. A reply is accepted because it *matches that record in reverse*, not because any rule mentions inbound traffic. Without the record, a reply would look identical to a stranger's unsolicited packet. The rest of the unit makes this record precise.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (a mailroom)

Picture a company mailroom with a clerk who guards the door.

- **Stateless clerk.** The clerk has a card of rules and judges each envelope alone: "Admit letters whose return address says *Acme, box 443*." Anyone can write that return address on an envelope. The clerk cannot tell a real reply from a forgery, because nothing is remembered.
- **Stateful clerk.** The clerk keeps a log. When an outgoing letter leaves, the clerk writes: "Sent to Acme box 443, expecting a reply to our slot 50000." An incoming letter is admitted only if it matches a log line in reverse: it comes *from* Acme box 443 and is addressed *to* slot 50000. Lines are crossed out after a while, and a letter that arrives after its line was crossed out is refused.

Everything else in this unit is this clerk with real packets.

#### Step 2: Representational (the table and the decision path)

The clerk's log is the **connection-tracking table**. A **flow** is all the packets belonging to one conversation. Each entry is named by five values, the **5-tuple**: protocol, source address, source port, destination address, destination port. For the web request the entry is:

| Protocol | Inside side | Outside side | State | Time left |
| --- | --- | --- | --- | --- |
| TCP | 192.168.1.10 : 50000 | 203.0.113.5 : 443 | ESTABLISHED | countdown |

This is the same idea as the NAT translation table. Many devices, including Linux's, use one table for both jobs.

Every packet then follows this path:

```mermaid
flowchart TD
  A["Packet arrives"] --> B{"Matches a tracked flow? Same 5-tuple, reversed 5-tuple, or an ICMP error quoting one"}
  B -- yes --> C["Label ESTABLISHED or RELATED"]
  B -- no --> D["Label NEW if it could start a flow, else INVALID"]
  C --> E["Walk the rules top to bottom"]
  D --> E
  E --> F{"First rule that matches"}
  F -- ACCEPT --> G["Forward the packet, create or refresh the table entry"]
  F -- DROP or REJECT --> H["Discard it. REJECT also sends an error back"]
  F -- none match --> I["Default policy applies, normally DROP"]
```

#### Step 3: Abstract (the invariant)

> **Invariant.** A stateful firewall first *labels* each packet by comparing it with its table of remembered flows. It then applies its rules to the label plus the header fields. Only a packet that some rule ACCEPTs can *create* an entry. Packets that match an existing entry (in either direction) or that an entry explains (a related error) get the entry's label. Entries disappear when they age out or when the conversation visibly ends.

The labels are:

- **NEW:** a packet that matches nothing in the table and could start a conversation (for TCP, a SYN).
- **ESTABLISHED:** a packet of a flow the firewall has seen go both ways.
- **RELATED:** a packet that is not part of a flow but is explained by one (here, an ICMP error about it).

> [!question] Self-test before the example  
> Using only the invariant, say whether a rule "ACCEPT NEW packets from inside to outside" can ever let in an unsolicited packet from outside.
>
> > [!check]- Answer & Why  
> > No. The rule only matches packets labeled NEW *and* travelling inside→outside. An unsolicited arrival from outside is NEW but travels outside→inside, so the rule does not match it. An arrival could only be labeled ESTABLISHED if an entry already existed, and entries are created only by packets an ACCEPT rule let through.

#### Worked example (complete)

**Rule set** (first match wins, top to bottom). "Inside" is the protected network, "outside" is everything else.

1. ACCEPT any packet labeled ESTABLISHED or RELATED.
2. ACCEPT any packet labeled NEW that travels inside → outside.
3. *Default policy:* DROP everything else.

**Packet sequence and reasoning:**

| # | Packet | Table lookup | Label | Rule that decides | Verdict |
| --- | --- | --- | --- | --- | --- |
| P1 | in→out: TCP 192.168.1.10:50000 → 203.0.113.5:443, SYN | no entry | NEW | Rule 1 no (not established). Rule 2 yes | ACCEPT, **entry created** |
| P2 | out→in: TCP 203.0.113.5:443 → 192.168.1.10:50000, SYN-ACK | reversed 5-tuple matches | ESTABLISHED | Rule 1 | ACCEPT |
| P3 | in→out: same flow, ACK | matches | ESTABLISHED | Rule 1 | ACCEPT |
| P4 | in→out: same flow, a full-size data segment with the DF bit set | matches | ESTABLISHED | Rule 1 | ACCEPT |
| P5 | out→in: ICMP "fragmentation needed" from a router on the path. It carries a copy of P4's IP header plus the first 8 bytes of P4's payload, which include the ports | the ICMP packet has no entry of its own, but the quoted header matches P4's flow | RELATED | Rule 1 | ACCEPT |
| P6 | out→in: TCP 198.51.100.77:51515 → 192.168.1.10:22, SYN | no entry | NEW | Rule 1 no. Rule 2 no (wrong direction). Rule 3 | DROP |

**Why each step goes this way.**

- P1 passes only because rule 2 allows it. P1 *creates* the entry, which is the memory that makes P2 possible.
- P2 never reaches rule 2 or rule 3, because the label already says "reply to something we allowed."
- P5 matters. The router that sent it is not the web server, so its source address matches nothing. The firewall looks *inside* the ICMP message at the quoted header, recognizes P4's flow, and labels the error RELATED. This is how path-MTU discovery keeps working through the firewall. If ICMP errors were dropped, you would get the PMTU black hole you met earlier.
- P6 is stopped by the default policy. No rule ever said "block port 22." Nothing said "allow" either.

#### Faded example 1 (fill in the verdicts)

Same rules. UDP is used for a DNS lookup, and the firewall's UDP entry timeout is 30 s (each packet seen in either direction restarts the countdown). UDP has no handshake and no closing, so a timer is the only way the entry can end.

- t = 0 s: in→out UDP 192.168.1.10:53211 → 198.51.100.53:53 (query)
- t = 1 s: out→in UDP 198.51.100.53:53 → 192.168.1.10:53211 (answer)
- t = 45 s: out→in the same answer arrives a second time (a late duplicate)

> [!question] Give the label and verdict for each of the three packets.
>
> > [!check]- Answer & Why
> >
> > - t = 0: NEW, inside→outside, so rule 2 ACCEPTs and creates the entry.
> > - t = 1: matches the entry in reverse, so ESTABLISHED, and rule 1 ACCEPTs. This packet also restarts the countdown, so the entry now expires at 1 + 30 = 31 s.
> > - t = 45: the entry expired at 31 s. The packet finds no match, so it is NEW and travels outside→inside. Rule 2 does not match, and the default policy DROPs it.
> >
> > The firewall's memory is bounded by a timer. A packet that would have been a valid reply 15 seconds earlier is now indistinguishable from an unsolicited arrival.

#### Faded example 2 (rule order)

A technician writes the rules in this order:

1. DROP any packet whose destination port is 443.
2. ACCEPT any packet labeled ESTABLISHED or RELATED.
3. ACCEPT NEW inside → outside.
4. *Default policy:* DROP.

> [!question] Your laptop sends the SYN from P1 above. What happens, and what does the laptop's program eventually see?
>
> > [!check]- Answer & Why  
> > The SYN is going *to* port 443, so rule 1 matches first. First match wins, and rules 2 and 3 are never consulted. The SYN is dropped and no entry is created. The laptop's TCP retransmits the SYN with growing gaps and finally gives up, so the program reports a timeout. A correct rule can be defeated by an earlier, broader rule. Specific exceptions must come *before* general rules.

### First-Principles Mechanism & Misconceptions

#### Why a stateless filter cannot do this job

A **stateless filter** judges each packet using only the fields in that one packet. To let web replies in, the only available rule is something like "ACCEPT TCP from source port 443 to any port above 1023." That rule admits *any* packet with source port 443, including a hostile one that was never a reply. It also stays open permanently, even if no conversation exists. A stateful firewall removes that gap by adding one input to the decision: *does an entry exist that explains this packet?*

#### Entries are created by permission, kept alive by traffic, and removed by evidence or by time

The firewall sits in the middle and cannot read either endpoint's mind. It can only infer how a conversation is going from the packets it sees.

- **Created:** only by a packet an ACCEPT rule let through.
- **Promoted:** NEW becomes ESTABLISHED once a packet comes back the other way.
- **Refreshed:** every packet in *either* direction resets the countdown. If the last packet was at time $t_{last}$ and the timeout is $T$, the entry expires at $t_{expire} = t_{last} + T$.
- **Removed by evidence (TCP):** after both FINs the entry lingers briefly, mirroring TIME_WAIT (about 2 minutes by default on Linux), so late stray packets of the closed connection are recognized and not mistaken for new ones. An RST ends the entry quickly.
- **Removed by time:** UDP has no closing at all, and a TCP peer can vanish without sending anything, so a timer is the only cleanup that always works.

```mermaid
stateDiagram-v2
  [*] --> NEW : first packet allowed by a rule, entry created
  NEW --> ESTABLISHED : a packet comes back the other way
  NEW --> [*] : no reply before the timer runs out
  ESTABLISHED --> ESTABLISHED : any packet either way resets the timer
  ESTABLISHED --> CLOSING : FIN seen
  CLOSING --> [*] : short wait ends
  ESTABLISHED --> [*] : RST seen or idle timer runs out
```

Timeout values are device-specific. Linux's tracker defaults to 5 days for established TCP. Many home and carrier devices use minutes to an hour, and UDP entries often last from tens of seconds to a few minutes.

#### Why an idle connection can break

Take the web connection from the worked example with an entry timeout of $T = 60$ minutes.

| Time | Event | What the firewall does |
| --- | --- | --- |
| 0:00 | last data exchanged | timer reset to 60 min |
| 1:00 | nothing sent for an hour | entry **removed** (0:00 + 60 min) |
| 1:30 | server sends data to the laptop (outside→inside) | no entry, NEW in the wrong direction, so the default policy DROPs it |

During that hour, **both endpoints still consider the connection ESTABLISHED**, since TCP state lives in the endpoints. Only the firewall forgot. The server retransmits and receives no ACK. If the laptop sends first instead, its mid-conversation ACK or data packet is not a SYN. A *strict* tracker refuses to adopt it (labeling it INVALID), so rule 2 does not match and it is dropped. Some trackers can be configured to adopt such packets mid-stream, and then the connection recovers. This unit assumes the strict behavior.

The repair is to send *something* before the timer runs out, such as an application keepalive, or to raise $T$. A keepalive interval $k$ must satisfy $k < T$, and $k \le T/2$ leaves room for one lost keepalive.

#### Default deny and rule order

- **Default deny** means that anything no rule explicitly allows is dropped. The opposite, default allow, forces you to list everything dangerous, and you will forget something. Default deny forces you to list what is needed.
- **First match wins.** Rules are read top to bottom and the first match ends the search, as in faded example 2.
- **Common layout:** ESTABLISHED/RELATED accept first (most packets are replies, so most are decided at once), then specific allows for NEW, then the default policy last.

#### Misconception 1: "Return traffic needs its own allow rule"

> [!question] Predict  
> A colleague says: "The firewall allows my outbound web request, but I also had to add an inbound rule for source port 443, or the page won't load." Is the extra rule needed on a stateful firewall? What does it cost?
>
> > [!check]- Answer & Why  
> > **Refute.** It is not needed. In the worked example, P2 was accepted by rule 1 (the ESTABLISHED label), and no inbound rule mentioned port 443.
> >
> > **Repair.** The one outbound ACCEPT does double duty. It permits the first packet *and* creates the entry that makes the reversed packets ESTABLISHED. The extra rule is harmful: it reintroduces the stateless hole, because *any* packet with source port 443 now passes, whether or not a conversation exists.
> >
> > **Where this belief comes from:** stateless filters really did need the extra rule, so the habit carries over.

#### Misconception 2: "DROP and REJECT look the same to the client"

> [!question] Predict  
> Server A's firewall DROPs connection attempts to port 8080. Server B's firewall REJECTs them. A client program calls `connect()` to each. What does it report, and how long does each take?
>
> > [!check]- Answer & Why  
> > **Refute.** They differ sharply.
> >
> > - **DROP** discards the packet and sends nothing back. The client's TCP retransmits the SYN with growing gaps and eventually fails, so the program reports a **timeout** after many seconds.
> > - **REJECT** discards the packet *and* sends an error back immediately. With a TCP reset, the client reports **connection refused** at once. With ICMP "administratively prohibited" (type 3, code 13), the client typically reports "no route to host" or similar, also at once.
> >
> > **Repair.** The *verdict* (the packet does not pass) is the same, but the *evidence the sender receives* is different. Use the error-to-cause map you already know: refused means "something answered no," while a timeout means "nothing answered," which could be a drop, a dead host, or a lost path.

### Contrasting Cases

| Case | Packet arriving from outside | Entry it must match | Label | Verdict | Why |
| --- | --- | --- | --- | --- | --- |
| **A. TCP reply** | 203.0.113.5:443 → 192.168.1.10:50000, SYN-ACK | TCP 192.168.1.10:50000 ↔ 203.0.113.5:443 | ESTABLISHED | ACCEPT | reversed 5-tuple matches |
| **B. UDP reply** | 198.51.100.53:53 → 192.168.1.10:53211, 1 s after the query | UDP 192.168.1.10:53211 ↔ 198.51.100.53:53 | ESTABLISHED | ACCEPT | no handshake, but the same matching works inside the timer |
| **C. ICMP error** | router → inside host, "fragmentation needed" quoting the inside host's own packet | the quoted header matches a flow | RELATED | ACCEPT | an entry *explains* it, though the packet is not part of the flow |
| **Non-example 1: unsolicited probe** | 198.51.100.77:51515 → 192.168.1.10:22, SYN | none | NEW, wrong direction | DROP | nothing inside ever asked for it |
| **Non-example 2: forged "reply"** | 203.0.113.5:**80** → 192.168.1.10:50000 | none (the entry is for port 443) | NEW, wrong direction | DROP | one field differs, so the reversed 5-tuple does not match |
| **Non-example 3: expired flow** | the real server's packet, 90 minutes after the last traffic with a 60-minute timeout | entry removed | NEW, wrong direction | DROP | a genuine reply, but the explaining entry no longer exists |

**What varies in A, B and C:** the protocol, the presence of a handshake, and whether the packet is a reply or an error. **What stays the same:** an existing entry explains the packet, so it passes without any inbound rule. **What the non-examples share:** no entry explains the packet. Non-example 3 is the important one, because the packet is *innocent* but the memory has expired.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, describe what a stateful firewall does when it sees (a) the first packet of a new outbound connection, and (b) the first reply. Name what it stores, what makes the reply match, and what ends the entry.
>
> > [!check]- Answer & Why  
> > (a) The packet is labeled NEW and judged by the rules. If an ACCEPT rule matches, the firewall forwards it and creates an entry keyed by the 5-tuple (protocol, both addresses, both ports). (b) The reply has the *reversed* 5-tuple, so it matches the entry. It is labeled ESTABLISHED and passes under the "ESTABLISHED, RELATED" rule, with no inbound rule needed. Every packet in either direction resets the timer. The entry ends when FIN or RST shows the conversation ended, or when the idle timer expires. The timer exists because a firewall cannot see an endpoint disappear.

> [!question] 2. Discrimination  
> Using the rule set from the worked example (rule 1 ESTABLISHED/RELATED, rule 2 NEW inside→outside, default DROP), the entry for 192.168.1.10:50000 ↔ 203.0.113.5:443 exists and is fresh. Give the verdict and the reason for each:  
> (a) out→in, 203.0.113.5:443 → 192.168.1.10:50000, data  
> (b) out→in, 203.0.113.5:80 → 192.168.1.10:50000, data  
> (c) out→in, ICMP "time exceeded" quoting a packet 192.168.1.10:50000 → 203.0.113.5:443  
> (d) in→out, SYN from 192.168.1.10:50001 → 203.0.113.9:25
>
> > [!check]- Answer & Why  
> > (a) ACCEPT: the reversed 5-tuple matches, so it is ESTABLISHED. (b) DROP: the source port differs, so no entry matches. It is NEW in the wrong direction and falls to the default policy. (c) ACCEPT: the quoted header matches the flow, so it is RELATED. (d) ACCEPT: a NEW packet travelling inside→outside matches rule 2. This rule set puts no limit on *which* outside destinations are allowed. If you wanted to block port 25, you would need a rule for it *above* rule 2.

> [!question] 3. Novel transfer  
> A remote login session passes through a firewall whose TCP entry timeout is $T = 300$ s. A user steps away for 10 minutes, returns, and types a character. The screen freezes. Using the entry's lifetime, explain why. Then give one repair, with a number that satisfies your own inequality.
>
> > [!check]- Answer & Why  
> > After the last packet, the entry expired at $t_{last} + 300$ s, about 5 minutes before the user returned. The client and server still believe the connection is ESTABLISHED, but the firewall has no entry. The typed character is a mid-conversation packet, not a SYN. A strict tracker will not adopt it, so it is dropped, and the client's TCP keeps retransmitting without receiving an ACK. The user sees a stall. **Repair:** have the session send a keepalive every $k < T$. Choosing $k = 60$ s satisfies $k \le T/2 = 150$ s, so one lost keepalive still leaves a refresh before expiry. Raising $T$ on the firewall also works but holds table memory longer.

> [!question] 4. Spiral link: diagnosing the host stack  
> On a Linux server, clients time out connecting to port 8080. `ss -ltn` shows the service listening, and the application never logs an accept. `tcpdump` on the server shows the SYNs arriving. Where in the stage-by-stage drop map from the host-stack unit is the packet most likely lost, which counter would confirm it, and what would the client have seen if the same rule had been REJECT?
>
> > [!check]- Answer & Why  
> > The packet passed the NIC ring and was captured, but is lost at the **host firewall hook** that sits before the socket lookup. The listening socket never sees it, which is why the application logs nothing. The host-side capture point sees packets before that hook can discard them, so seeing the SYN in `tcpdump` does not prove the socket received it. The drop counter on the firewall rule (for example, packet counts on a DROP rule) confirms the stage. Linux's own firewall uses the same connection-tracking idea from this unit. With REJECT the client would have received an immediate error, "connection refused" for a TCP reset, instead of waiting through SYN retransmissions to a timeout.

### Retention Anchors

**Primitives**

- **Stateless filter:** judges each packet alone from its header fields.
- **Stateful tracker:** also asks "does a remembered flow explain this packet?"
- **Entry key:** the 5-tuple (protocol, source address and port, destination address and port).
- **Labels:** NEW (could start a flow), ESTABLISHED (flow seen both ways), RELATED (explained by a flow, such as an ICMP error quoting it).
- **Policy:** default deny, with rules read top to bottom and the first match wins.

**Causal edges**

- An ACCEPT on an outbound NEW packet creates the entry, and the entry is what lets the reply match in reverse.
- Every packet in either direction resets the timer, so $t_{expire} = t_{last} + T$.
- No entry means the packet is NEW. An outside-originated NEW packet matches no allow rule, so default deny drops it.
- A timer is needed because UDP never closes and a TCP peer can vanish without a FIN or RST.
- If the entry expires while both endpoints still think the connection is open, later packets no longer match, and the connection stalls until something refreshes or recreates the state.
- A broad rule placed above a specific rule shadows it.

**Refuted misconceptions**

- *"Return traffic needs its own allow rule."* No. The entry created by the outbound ACCEPT makes replies ESTABLISHED. An extra source-port rule reopens the stateless hole.
- *"DROP and REJECT look the same to the client."* No. DROP produces a slow timeout. REJECT produces an immediate "refused" or ICMP "administratively prohibited" error.
