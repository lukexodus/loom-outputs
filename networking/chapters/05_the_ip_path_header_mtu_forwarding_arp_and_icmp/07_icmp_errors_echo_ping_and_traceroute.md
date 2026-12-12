## ICMP: errors, echo, ping, and traceroute

### Advance Organizer

**Where you are.** Chapter 5 has followed one IPv4 packet through a router: validate, look up, decrement TTL, re-encapsulate. Three earlier facts matter here:

- A router that decrements TTL to 0 discards the packet (ch05.it02).
- A router that cannot fit a packet marked DF (Don't Fragment) onto a smaller-MTU link discards it instead of fragmenting (ch05.it03).
- A router's per-packet steps can fail at several points, such as an empty lookup result (ch05.it06).

In each case the packet vanishes, and the sender is left with silence.

**The problem this unit solves.** IP promises only best effort, but it ships with a small companion protocol, **ICMP** (Internet Control Message Protocol). ICMP messages ride inside IP packets (protocol number 1). The IP layer itself uses them to report problems and to answer simple questions. Two everyday tools are built on ICMP:

- **ping**, which asks "are you there?"
- **traceroute**, which asks "who is along the way?"

You will learn what is inside an ICMP message, what a ping reply proves and what silence does not, and how traceroute turns the TTL loop-breaker into a path-discovery trick.

*Scope defaults: this unit covers IPv4 only, and sample output is Linux-style. Windows `ping` and `tracert` differ in layout, not in meaning.*

> [!question] Entry Prediction  
> A router receives a packet whose TTL is 1. It decrements TTL to 0 and must discard the packet. The packet's sender may be many hops away. (a) What would you expect the router to send so the sender finds out, and to which address? (b) Suppose you deliberately send a series of packets with TTL set to 1, then 2, then 3, and so on. What would you collect?

> [!check]- Answer & Why  
> (a) The router builds a **new** IP packet containing an ICMP "time exceeded" message and addresses it to the **source address of the discarded packet**. That is the only address on the dead packet that says who to tell. The message also copies the dead packet's IP header plus the first 8 bytes of its payload, so the sender can tell *which* of its packets died.
>
> (b) The probe with TTL=1 dies at router 1, TTL=2 dies at router 2, and so on. Each death produces a message whose source address is the router that killed the probe. A list of those source addresses, in order, is a list of the routers along the path. That list is exactly what traceroute collects.

### Concrete-to-Abstract Model

#### Concrete: two commands you can run now

Open a terminal and run both commands against any address you like. These examples use `192.0.2.10`, an address reserved for documentation.

```
$ ping -c 3 192.0.2.10
PING 192.0.2.10 (192.0.2.10) 56(84) bytes of data.
64 bytes from 192.0.2.10: icmp_seq=1 ttl=57 time=21.4 ms
64 bytes from 192.0.2.10: icmp_seq=2 ttl=57 time=20.9 ms
64 bytes from 192.0.2.10: icmp_seq=3 ttl=57 time=21.1 ms
3 packets transmitted, 3 received, 0% packet loss
```

```
$ traceroute -n 192.0.2.10
traceroute to 192.0.2.10, 30 hops max, 60 byte packets
 1  192.168.1.1   1.1 ms   0.9 ms   1.0 ms
 2  10.20.0.1     7.9 ms   8.1 ms   8.0 ms
 3  * * *
 4  203.0.113.9  20.2 ms  20.5 ms  20.1 ms
 5  192.0.2.10   21.3 ms  21.0 ms  21.2 ms
```

Two small arithmetic checks tie the numbers to the bytes. The ping line says `56(84)`: $56$ data bytes $+\ 8$ ICMP header bytes $+\ 20$ IP header bytes $= 84$ bytes on the wire at the IP layer. The reply says `ttl=57`. Hosts commonly start TTL at 64, 128, or 255, so if this one started at 64, the reply crossed $64 - 57 = 7$ routers on its way back **[Inference: the starting value is not visible to you]**.

#### Representational: an ICMP message as bytes

An ICMP message is a fixed header at fixed offsets followed by a variable payload, which is the same pattern you have used for other headers. Multi-byte fields use network byte order.

| Offset | Width | Field | Meaning |
| --- | --- | --- | --- |
| 0 | 1 byte | Type | Kind of message |
| 1 | 1 byte | Code | Subtype of that kind |
| 2 | 2 bytes | Checksum | Internet checksum over the whole ICMP message |
| 4 | 4 bytes | Depends on type | Echo: 2-byte identifier + 2-byte sequence number. Fragmentation needed: 2 unused bytes + 2-byte next-hop MTU |
| 8 | variable | Data | Echo: arbitrary bytes, copied back. Errors: the offending packet's IP header + first 8 bytes of its payload |

The four families you need are:

| Type | Code | Name | Sent by | Says |
| --- | --- | --- | --- | --- |
| 8 | 0 | Echo request | Anyone (ping) | "Please answer this." |
| 0 | 0 | Echo reply | The target's IP layer | "Answering." |
| 3 | 0 | Destination unreachable: net | A router | No route matches the destination |
| 3 | 1 | Destination unreachable: host | A router | The destination's own subnet was reached but the host did not answer (typically, ARP got no reply) |
| 3 | 3 | Destination unreachable: port | The destination host | No process there claimed the identifier carried by the probe |
| 3 | 4 | Fragmentation needed (DF set) | A router | "Too big for my next link; here is its MTU" |
| 3 | 13 | Administratively prohibited | A router or filter | "A rule here refuses this packet" |
| 11 | 0 | Time exceeded in transit | A router | TTL reached 0 |

Two rules keep this channel from backfiring:

- An error message is never generated about another ICMP *error*, so errors cannot chain into a storm.
- Routers commonly **rate-limit** ICMP errors, meaning they cap how many they send per second.

Rate limiting matters later, because it is one reason a reply can be missing.

#### Ping mechanics: what happens in the packets

1. The `ping` program asks the operating system to send an echo request (type 8) inside an IP packet with protocol field 1. It stores an identifier, a sequence number, and a send timestamp in the message.
2. Routers forward it like any other packet.
3. At the destination, the **IP layer in the kernel** recognizes type 8 and answers on its own. No application is involved. It swaps source and destination addresses and copies the identifier, sequence, and data back as echo reply (type 0).
4. The reply returns. `ping` matches it by identifier and sequence number, then computes the round-trip time (RTT):

$$
\text{RTT} = t_{\text{reply arrives}} - t_{\text{request sent}}
$$

Because only the IP layer of the target answers, a reply carries narrow evidence:

| A reply **does** show | A reply **does not** show |
| --- | --- |
| That address's IP layer is alive and reachable | That any service (a web server, TLS) is working |
| The request path and the reply path both worked, for that packet | That *other* kinds or sizes of packet will get through |
| Link and IP layers worked along the way at that moment | That the path is the same for later traffic |

#### Traceroute mechanics: TTL as a probe

Traceroute sends probes at TTL 1, 2, 3, and so on. Each probe expires at the router one step further along, and that router reports itself.

```mermaid
sequenceDiagram
    participant S as Source
    participant R1 as Router 1
    participant R2 as Router 2
    participant D as Destination
    S->>R1: probe TTL=1
    Note over R1: TTL becomes 0, discard
    R1-->>S: ICMP type 11, source address = Router 1
    S->>R1: probe TTL=2
    R1->>R2: same probe TTL=1
    Note over R2: TTL becomes 0, discard
    R2-->>S: ICMP type 11, source address = Router 2
    S->>R1: probe TTL=3
    R1->>R2: TTL=2
    R2->>D: TTL=1
    D-->>S: answer from the destination itself
```

The probe with TTL $= n$ expires at the $n$-th router. If the destination is reached, it answers differently than a router does:

- With **UDP probes** (the common default on Linux and macOS), the destination replies with type 3 code 3, port unreachable. The probe was addressed to a number that no process there had claimed.
- With **ICMP echo probes** (the Windows default, and `traceroute -I` on Linux), the destination replies with a normal echo reply.

Either way, the destination's answer tells traceroute to stop. By default traceroute sends three probes per hop, which is why each row has three timings. Each router puts one of *its own* addresses as the source of its time-exceeded message, and which one it picks is its own choice.

**Invariant.** *An ICMP message is the reporter's own statement about one packet it saw. A message shows what the reporter chose to say, and silence shows nothing about why.*

### Worked → Faded Practice + Misconception Repair

#### Worked example: reading the traceroute above, row by row

1. **Row 1, `192.168.1.1`, about 1 ms.** The TTL=1 probe died at the first router. It is a private address, and it sits one link away, so 1 ms is plausible.
2. **Row 2, `10.20.0.1`, about 8 ms.** The TTL=2 probe crossed router 1 (TTL 2→1) and died at router 2. This is another private address, one more step out.
3. **Row 3, `* * *`.** Three TTL=3 probes were sent and nothing came back before the timeout, so each `*` means "no reply." Rows 4 and 5 answered. A TTL=4 probe could only reach router 4 by passing through router 3, so **router 3 forwarded traffic fine**. It simply did not send, or could not deliver, a time-exceeded message. Plausible reasons are a rule against sending them, rate limiting, or the message being lost on the way back.
4. **Row 5, `192.0.2.10`.** The destination answered, so traceroute stopped. The path had 4 routers before the destination, so the TTL=5 probe arrived with TTL 1, which is still deliverable.
5. **Timings.** Each RTT covers the trip to router $k$, the router generating the ICMP message, and the trip back. A router's own message-generating work can be slower than its forwarding of ordinary packets, so a single large intermediate number is weak evidence about the path.

> [!question] Faded step  
> A different run ends like this:
>
> 
>
```
 2  10.20.0.1   8.0 ms   8.1 ms   7.9 ms
 3  10.20.0.1   8.3 ms !X  8.1 ms !X  8.2 ms !X
```
>
> (a) Who generated the `!X` message, and which type and code is it? (b) What does it prove? (c) What does it *not* prove?

> [!check]- Answer & Why  
> (a) The same router, `10.20.0.1`, answered both the TTL=2 probe (time exceeded) and the TTL=3 probe. For the TTL=3 probe it did not forward the packet. It answered with type 3 **code 13**, administratively prohibited, which `traceroute` prints as `!X`. The probe arrived at that router with TTL 3, so TTL was not the problem. A rule refused it.
>
> (b) A policy at that router rejected this probe, and the router told you so openly. That is more informative than silence.
>
> (c) It does not show that the destination is down. It also does not show that *every* kind of traffic is refused, because a rule can match on protocol or other features of the probe, and the message does not say which feature matched.

#### Misconception 1: "No ping reply proves the host is down"

Silence is the *absence* of a message, and many things can remove an echo request or an echo reply. Each has a test that separates it from the others.

| Hypothesis | Discriminating test |
| --- | --- |
| Target is really down | Other evidence: a web page from it loads, or its neighbors report it up |
| A filter drops echo requests | Capture at the target: does the request arrive? |
| Target ignores echo by configuration | Capture at the target: request arrives, no reply leaves |
| Reply is rate-limited or lost | Repeat the ping; check for intermittent replies |
| Return path drops the reply | Capture at the target: reply leaves; capture at your side: it never arrives |

Reasoning "no reply, so down" skips all five tests. Blocking *all* ICMP at the edge as a "security measure" also silences type 3 code 4, which is the message that powers path MTU discovery. That produces the black holes you met in ch05.it03.

#### Back to the layered method (ch01.it08)

In a bottom-up diagnosis, a ping reply is a clean positive. It shows that links, addressing, and forwarding at least *work* for that packet between you and that address. A missing reply is only **negative evidence**, and weak evidence unless a control test (a known-good target that normally answers) shows ICMP itself passes. Pinging nearer targets first and moving outward is the divide-and-conquer step applied to IP.

#### Misconception 2: "Traceroute shows the route of all later traffic, in both directions"

Three observations refute this:

- **Forward only.** Each time-exceeded message returns to you by whatever route the router chooses. Those return routes are never shown.
- **One sample.** Each probe is its own packet. Routers can spread packets across several equal links or change their routes between probes, so adjacent rows may not even belong to one single path.
- **Probe-shaped.** The path shown is what *those* probes did. Rules or handling can differ for later traffic of another kind, as the `!X` example showed.

Traceroute is a snapshot of the forward path of its own probes, not a contract about future traffic. Reading such output carefully is the focus of later units.

### Exit Check (Production & Transfer)

> [!question] Question 1 (production)  
> In a traceroute, hop 6 shows `* * *` but hops 7 and 8 answer normally. Explain from the packets why this does not show that router 6 drops transit traffic.

> [!check]- Answer & Why  
> Probes at TTL=6 expire at router 6, which must *generate* a type 11 message and send it back. Silence means no such message arrived. Probes at TTL=7 and 8 had to pass **through** router 6 to reach routers 7 and 8, and they did. So router 6 forwards transit packets. It either does not generate time-exceeded messages (a rule or rate limit), or those particular messages were lost. Generating a message and forwarding a packet are separate jobs, and silence about the first says nothing about the second.

> [!question] Question 2 (transfer)  
> You ping server S and get no reply. A web page from S loads fine in your browser. You then capture on S's network interface and see echo requests arriving but no echo replies leaving. What do you conclude, and what do you *not* conclude?

> [!check]- Answer & Why  
> **Conclude:** the path to S works, S is up, and the requests reach S. The echo reply was never produced. S's own configuration or a local filter is suppressing echo replies, or something on S is filtering the replies after S's IP layer made them.
>
> **Do not conclude:** that S is down (the web page loads), or that the network is dropping anything. The capture point at S rules out the path.
>
> The ping failure is a fact about ICMP echo specifically. It is not a general fact about S or the path, because echo is just one narrow kind of probe.

> [!question] Question 3 (transfer)  
> A router must forward a 1500-byte DF packet onto a link with a 1400-byte MTU. Exactly what does it send back, to whom, and which fields carry the key information?

> [!check]- Answer & Why  
> It discards the packet and sends an ICMP **type 3, code 4** (fragmentation needed, DF set) to the **source address of the discarded packet**. Bytes 6–7 of the ICMP header carry the next-hop MTU, $1400$. The data section holds the original IP header plus the first 8 bytes of its payload, so the sender can match the message to its own packet. The sender should then reduce packet size to at most 1400. If a filter drops this message, the sender never learns the limit and the connection stalls (a PMTU black hole).

### Retention Anchors

**Core primitives**

- ICMP rides inside IP (protocol 1). Its header is Type (1 byte), Code (1 byte), Checksum (2 bytes), then a 4-byte type-dependent field and data.
- Echo request is type 8 and echo reply is type 0. Time exceeded is type 11. Destination unreachable is type 3, with codes for net (0), host (1), port (3), fragmentation needed (4), and administratively prohibited (13).
- Error messages carry the original IP header plus the first 8 bytes of its payload, and go to the source of the offending packet.

**Causal edges**

- TTL hits 0, so the router discards the packet and sends a time-exceeded message to the source.
- Traceroute probes at TTL $n$, so the probe expires at router $n$, so that router's address appears in row $n$.
- The destination's own answer (echo reply or port unreachable) ends the trace.
- The target's IP layer answers echo, so a reply proves reachability at layers 1 to 3 and nothing above.

**Boundary conditions**

- No ping reply is negative evidence only. Test with a capture at the target or a different protocol before concluding anything.
- `* * *` means "no message returned." It does not mean "dropped here."
- Traceroute shows the forward path of its own probes at one moment. It does not show return routes or the route of later traffic.
- Routers rate-limit and filters block ICMP, so missing messages are common and ambiguous.

**Next:** ch05.it08 applies these tools to diagnosing IPv4 forwarding failures end to end.
