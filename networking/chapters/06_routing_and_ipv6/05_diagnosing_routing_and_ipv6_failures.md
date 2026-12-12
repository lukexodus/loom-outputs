## Diagnosing routing and IPv6 failures

### Advance Organizer

**Goal.** Take a symptom such as "works over IPv4 but stalls over IPv6" or "works from site A but not from site B", choose tests that separate one explanation from another, read route and path output, and name the layer-3 mechanism that failed. You will also retell the web-fetch journey from memory with routing and IPv6 expanded.

**One-sentence refreshers.**

- **BGP (ch06.it02):** Networks called autonomous systems announce address prefixes to each other, and policy (customer, provider, peer) decides which route wins, not shortest distance.
- **IPv6 neighbor discovery (ch06.it04):** IPv6 hosts use ICMPv6 messages instead of ARP to find neighbors, and routers advertise a prefix and themselves as gateway so hosts can build their own address (SLAAC) and default route.
- **IPv4 forwarding failures (ch05.it08):** Check the host's address, mask, gateway, route lookup, and neighbor table, then follow the packet hop by hop.

**When this procedure applies.** Use it when the failure is *selective*: one address family fails while the other works, one location fails while another works, or small things work and big things stall. If nothing works for any family or location, go back to the link-layer checks from earlier chapters.

**New tools in this unit** (all three are ways of asking a narrower question):

1. Asking the kernel which route a destination would use.
2. Reading traceroute and mtr output without over-reading it, including asymmetric paths.
3. Separating IPv4 reachability from IPv6 reachability on a dual-stack host (one with both address families).

**The procedure at a glance:**

```mermaid
flowchart TD
  A["Symptom: fails over IPv6 only, or from site B only"] --> B["Pin the family: curl -4 vs curl -6, ping -4 vs ping -6"]
  B --> C["Ask the kernel: ip route get destination"]
  C -->|"no route, or wrong next hop"| D["Route-selection fault: missing default route, no router advertisement, more specific route points the wrong way"]
  C -->|"route looks right"| E["Small probe: ping and traceroute"]
  E -->|"no reply"| F["Forward or return path fault: trace from both ends, inspect the return route"]
  E -->|"reply"| G["Large probe: ping with do-not-fragment at full size"]
  G -->|"fails silently"| H["Path MTU fault: Packet Too Big or fragmentation needed is being dropped"]
  G -->|"works"| I["Layer 3 looks healthy: move up to TLS and HTTP"]
```

> [!question] Entry Prediction  
> From site A, a traceroute to a server prints routers R1, R2, R3 and then the server. A teammate says: "Good, so the server's replies come back to us through R3, R2, R1." Before reading on, decide whether traceroute proves that. What would you need to see to be sure?

> [!check]- Answer & Why  
> It does not prove it. Traceroute sends probes with growing TTL, and each router that discards an expired probe sends its own ICMP "time exceeded" message back to the sender. That message is routed by the router's own table. The list you see is therefore the *forward* path only. The return path may use entirely different routers, because forward and return decisions are made independently, router by router, and BGP policy often picks different exits for each direction. To learn the return path you need a traceroute run from the other end, or a capture or route lookup on a machine in the return path.

### Conceptual Why + Worked Example

#### Why the steps work: four questions about one packet

A packet exchange succeeds only if four things hold. Every selective failure breaks exactly one of them, so each test below is chosen to separate the four.

| Question | What fails if "no" | Tool that answers it |
| --- | --- | --- |
| 1. Does the sender choose a sensible route? | Packets leave by the wrong interface, or never leave | `ip route get` |
| 2. Does the packet get *there*? | Forward path drops it | traceroute, mtr |
| 3. Does the answer get *back*? | Return path drops it, though the forward path is fine | trace from the other end, capture at the destination |
| 4. Does it *fit*? | Small packets pass, large ones vanish | pings at chosen sizes with fragmentation forbidden |

IPv4 and IPv6 are separate tracks at layer 3. They have separate addresses, separate route tables, separate neighbor mechanisms (ARP vs ICMPv6 neighbor discovery), often separate upstream providers, and separate firewall rules. They share only the layers below (cable, frames) and above (TLS, HTTP). So "IPv4 works" says almost nothing about IPv6, and the first move is always to force each family separately and compare.

#### Misconception 1: "If a route exists, forwarding must work"

A route says *where to send* a packet. It does not promise that the next hop answers, that the return route exists, or that the packet fits the narrowest link. A route table entry is a plan, not a delivery guarantee. The worked example below has a perfectly good route and still fails.

#### Tool 1: which route would this destination use?

`ip route show` prints the whole table. `ip route get <destination>` asks one question: what would the kernel do for this packet? It applies longest-prefix match (the most specific matching prefix wins) and also picks the source address.

```
$ ip route get 198.51.100.20
198.51.100.20 via 192.0.2.1 dev eth0 src 192.0.2.50

$ ip -6 route get 2001:db8:100::10
2001:db8:100::10 from :: via fe80::1 dev eth0 src 2001:db8:a::37 metric 100 pref medium
```

(Trailing fields vary by version.) Read the answer like this:

| Output shape | Meaning |
| --- | --- |
| `via <address> dev X src S` | Off-link: hand the packet to that next hop (in IPv6 it is usually the router's link-local address) |
| `dev X src S` with no `via` | On-link: the destination is a direct neighbor on that interface |
| `RTNETLINK answers: Network is unreachable` | No matching route at all, not even a default route (`0.0.0.0/0` or `::/0`) |

The `src` field matters too. A host with several IPv6 addresses may choose one that the upstream network filters.

Equivalents: Windows has `route print` and `Find-NetRoute -RemoteIPAddress`; macOS has `route -n get`. The rest of this unit uses Linux `iproute2` as the default.

#### Tool 2: reading traceroute and mtr

Traceroute (spiral link to ch05.it07) sends probes with TTL 1, 2, 3, and so on. In IPv6 the same field is called *hop limit*. The router that discards each probe reveals itself. `mtr` repeats this continuously and adds statistics.

```
$ mtr -6 -n -r -c 10 2001:db8:100::10
HOST: laptop                   Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 2001:db8:a::1            0.0%    10    0.9   1.0   0.8   1.4   0.2
  2.|-- 2001:db8:ffff::2         0.0%    10    2.1   2.3   2.0   3.0   0.3
  3.|-- 2001:db8:ffff::9        60.0%    10    9.8  10.4   9.5  12.0   0.8
  4.|-- 2001:db8:100::10         0.0%    10   11.0  11.2  10.9  11.9   0.3
```

Three reading rules:

- **Loss that does not reach the last hop is noise.** Hop 3 shows 60% loss, but hop 4 shows 0%, so traffic *through* hop 3 is fine. Many routers answer probes aimed *at* them slowly or rarely, while forwarding transit traffic at full speed.
- **Each hop's time covers a round trip.** The time at hop n is the forward trip to n plus the return trip *from n*, and that return trip may take a different path. A time jump therefore does not say which direction is slow.
- **Stars are ambiguous.** `* * *` means "no reply came back". Either the probe never arrived, or it arrived and the reply was lost (or the router is configured not to reply).

#### Misconception 2: "Traceroute also shows the return path"

It never does, as the diagram shows.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="Forward path and return path use different routers (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Forward and return paths differ (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" fill="currentColor">Solid: forward path (the one traceroute lists)</text>  
<rect x="20" y="100" width="70" height="40" rx="6" fill="none" stroke="currentColor" /><text x="55" y="125" text-anchor="middle" fill="currentColor">You</text>  
<rect x="160" y="40" width="80" height="40" rx="6" fill="none" stroke="currentColor" /><text x="200" y="65" text-anchor="middle" fill="currentColor">R1</text>  
<rect x="320" y="40" width="80" height="40" rx="6" fill="none" stroke="currentColor" /><text x="360" y="65" text-anchor="middle" fill="currentColor">R2</text>  
<rect x="500" y="100" width="90" height="40" rx="6" fill="none" stroke="currentColor" /><text x="545" y="125" text-anchor="middle" fill="currentColor">Server</text>  
<rect x="320" y="160" width="80" height="40" rx="6" fill="none" stroke="currentColor" /><text x="360" y="185" text-anchor="middle" fill="currentColor">R3</text>  
<rect x="160" y="160" width="80" height="40" rx="6" fill="none" stroke="currentColor" /><text x="200" y="185" text-anchor="middle" fill="currentColor">R4</text>  
<line x1="90" y1="112" x2="158" y2="70" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="240" y1="60" x2="318" y2="60" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="400" y1="70" x2="498" y2="112" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="500" y1="130" x2="402" y2="178" stroke="currentColor" stroke-dasharray="6 4" marker-end="url(#arr)" />  
<line x1="320" y1="180" x2="242" y2="180" stroke="currentColor" stroke-dasharray="6 4" marker-end="url(#arr)" />  
<line x1="160" y1="172" x2="92" y2="132" stroke="currentColor" stroke-dasharray="6 4" marker-end="url(#arr)" />  
<text x="320" y="230" text-anchor="middle" fill="currentColor">Dashed: return path (R3 and R4 never appear in your traceroute)</text>  
</svg>

#### Worked example: "curl -4 works, curl -6 hangs"

**Scenario.** A dual-stack laptop cannot load `https://reports.example.net`. Phones on mobile data load it. *Default assumption:* Linux host, no proxy.

**Step 1: Pin each family.** A browser hides which family it used, so force each one.

```
$ curl -4 -sS -o /dev/null -w '%{http_code}\n' https://reports.example.net/
200
$ curl -6 -v -m 10 -o /dev/null https://reports.example.net/
* Trying 2001:db8:100::10 ...
* Connected to reports.example.net (2001:db8:100::10) ...
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* Operation timed out after 10001 milliseconds with 0 bytes received
```

(Output trimmed; the number after an address in real output is a transport detail for Chapter 7.)

*Why this step:* IPv4 works, so the layers above layer 3 are fine in principle. IPv6 got through the *connect* phase and died during *secure*. That is the signature "small works, big stalls". It also explains why a browser's dual-stack fallback does not rescue the user. Fallback only races the families while connecting, and here IPv6 connected successfully and then stalled.

**Step 2: Ask the kernel.**

```
$ ip -6 route get 2001:db8:100::10
2001:db8:100::10 from :: via fe80::1 dev eth0 src 2001:db8:a::37 metric 100 pref medium
```

*Why:* There is a sane route and a sane source address, so question 1 is answered "yes". Misconception 2 does not apply here, but misconception "a route means it works" is already under strain.

**Step 3: Small probes and path.**

```
$ ping -6 -c 3 2001:db8:100::10
3 packets transmitted, 3 received, 0% packet loss
$ traceroute -6 -n 2001:db8:100::10
 1  2001:db8:a::1  0.9 ms ...
 2  2001:db8:ffff::2  2.1 ms ...
 3  2001:db8:ffff::9  9.8 ms ...
 4  2001:db8:100::10  11.0 ms ...
```

*Why:* Small packets travel the full forward path and replies return. Questions 2 and 3 are "yes" for small packets. What is left is question 4, size.

**Step 4: The size probe.** `-M do` forbids fragmentation, and `-s` sets the ICMP payload size. A full 1500-byte IPv6 packet is $1452 + 8 + 40 = 1500$ (payload, ICMPv6 header, IPv6 header).

```
$ ping -6 -c 2 -M do -s 1452 2001:db8:100::10
2 packets transmitted, 0 received, 100% packet loss
$ ping -6 -c 2 -M do -s 1352 2001:db8:100::10
2 packets transmitted, 2 received, 0% packet loss
```

Bisecting between the two sizes leads to $1352 + 48 = 1400$ as the largest packet that fits. A working path would answer the oversized probe with an error saying "Packet too big". Here there is only silence.

**Step 5: Name the mechanism.** An IPv6 router never fragments. When a packet exceeds the next link's MTU, it must discard it and send an ICMPv6 *Packet Too Big* message that tells the sender the limit. Some link on the path carries only 1400 bytes, and those messages are not arriving. This is a PMTU black hole. It bites during *secure* because the server's reply to the client's first TLS message carries a certificate chain that fills full-size packets, and the first one is discarded without a word. That the server's direction suffers the same defect as our ping test shows is an [Inference], consistent with the stall.

**Step 6: Fix and verify.** Allow ICMPv6 Packet Too Big through whichever firewall drops it. As a temporary host-side workaround, `ip link set dev eth0 mtu 1400`. Then rerun the `-6` fetch and the size probe.

#### Re-narrating the skeleton with routing and IPv6 expanded

| Phase | Expanded story | Where it breaks selectively |
| --- | --- | --- |
| Resolve | DNS returns an IPv4 address, an IPv6 address, or both | An IPv6 answer exists, but IPv6 is broken downstream |
| Choose | The host races the families (Happy Eyeballs) | Failure *after* connect is not rescued |
| Route | Longest-prefix match; on-link or via gateway; ARP or neighbor discovery finds the next hop's frame address | No default route; wrong more-specific route; neighbor never answers |
| Hop by hop | Each router validates, looks up, decrements TTL or hop limit, re-frames. Return traffic is a separate journey | Forward OK, return broken |
| Connect, secure | Small messages open the connection; larger ones carry certificates | Packet Too Big filtered: stall in secure |
| Request, respond, close | HTTP semantics ride on healthy layer 3 | Not a layer-3 fault if all tests above pass |

### Faded Example

**Scenario.** A server at `198.51.100.20` is reachable from site A but not from site B (IPv4 this time). The destination's admin runs the following. Fill in the blanks (a) to (d) before opening the answer.

```
# From site A:                         # From site B (client 203.0.113.77):
 1  10.1.0.1                            1  10.8.0.1
 2  192.0.2.9                           2  203.0.113.1
 3  192.0.2.17                          3  203.0.113.5
 4  192.0.2.30                          4  192.0.2.33
 5  198.51.100.20   (server)            5  * * *
                                        6  * * *   (and so on to the hop limit)

# On the server, while site B pings it:
$ tcpdump -ni eth1 icmp and host 203.0.113.77
IP 203.0.113.77 > 198.51.100.20: ICMP echo request ...
IP 203.0.113.77 > 198.51.100.20: ICMP echo request ...    (no replies listed)

$ ip route get 203.0.113.77
203.0.113.77 via 10.255.0.1 dev wg0 src 10.255.0.2
$ ip route show
default via 192.168.0.254 dev eth1
10.255.0.0/24 dev wg0 proto kernel scope link src 10.255.0.2
203.0.113.0/24 via 10.255.0.1 dev wg0
```

> [!question]  
> (a) A colleague blames hop 4 because B's trace dies after it. Is that the best reading? (b) What does the capture on the server prove about the forward path from B? (c) Which route entry causes the server to answer wrongly, and which rule selects it? (d) What is the fix?

> [!check]- Answer & Why  
> (a) No. Hop 4 *did* answer B's probes, so it is alive in both directions. The first silent hop is the server itself (hop 5), and only the server's replies are missing. Stars alone cannot tell "probe never arrived" from "reply never returned", so the capture decides. (b) The echo requests arrive at the server, so the forward path from B works all the way. (c) The server sends replies to B's address through `wg0` because `203.0.113.0/24 via 10.255.0.1 dev wg0` is more specific than the default route. Longest-prefix match picks the /24 over `0.0.0.0/0`, so replies leave through a tunnel that does not lead back to B. The route exists, but forwarding on it does not help. (d) Remove or correct that /24 entry (or fix the tunnel's far end) so replies follow the default route, then re-test from B. A traceroute from the server to B would have shown the broken return path directly.

### Boundary Conditions & Failure Modes

- **Filtered or rate-limited ICMP.** Many routers answer traceroute probes slowly or never, so stars and intermediate loss can be harmless. Judge by the final hop and by whether real traffic works.
- **Load balancing across equal paths.** Routers may spread flows over several paths with the same cost. Successive probes can then take different routes, and a traceroute can splice hops from different paths into one line.
- **`ip route get` shows only the host's decision.** It says nothing about what the network does next, and results depend on policy rules, VPNs, and multiple tables. It does report exactly what *this* machine would do, which is the right first question.
- **Right route, dead next hop.** If neighbor resolution fails, traffic never leaves. Check `ip neigh` and `ip -6 neigh` for `FAILED` or `INCOMPLETE`.
- **"Block all ICMP" breaks IPv6.** Neighbor discovery and Packet Too Big are ICMPv6. Filtering the whole protocol, a habit from IPv4 days, breaks basic IPv6 function.
- **Source address choice.** A second IPv6 address (for example a private one) may be picked as `src` and then rejected upstream. Compare the `src` field to what the network expects.
- **Layer-3 healthy does not mean the site is healthy.** Once all four questions are "yes", certificate errors or HTTP status codes are not routing problems.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** A laptop on Wi-Fi opens websites fine, but one tool that insists on IPv6 fails:
>
> 
>
```
$ ip -6 addr show dev wlan0 scope global
    inet6 2001:db8:a::37/64 scope global dynamic
$ ip -6 route show
2001:db8:a::/64 dev wlan0 proto ra metric 600
fe80::/64 dev wlan0 proto kernel metric 256
$ ping -6 -c 2 2001:db8:100::10
ping: connect: Network is unreachable
```
>
> Name the failing mechanism, the single command that confirms it, and why users probably never noticed in their browsers.

> [!check]- Answer & Why  
> The table has an on-link /64 and the link-local prefix, but no `::/0` default route, so no destination outside the local subnet matches. The router advertisement gave the laptop its prefix but not a usable default router (the advertisement may be absent, or may advertise the router with a lifetime of zero). `ip -6 route get 2001:db8:100::10` confirms it with `RTNETLINK answers: Network is unreachable`. The error appears immediately because the lookup fails locally, before any packet is sent, unlike a "host unreachable" that comes back from a router. Browsers never noticed because the dual-stack fallback races IPv6 against IPv4, and a failing IPv6 attempt costs only a short delay before IPv4 wins.

> [!question]  
> **Transfer.** Users at site B complain the application is slow. From site B you run an mtr to the server, with a final-hop row that matches the server:
>
> 
>
```
HOST: siteB                Loss%   Snt   Avg
  1.|-- 10.8.0.1              0.0%    10   1.1
  2.|-- 203.0.113.1           0.0%    10   2.4
  3.|-- 192.0.2.9             0.0%    10   3.0
  4.|-- 192.0.2.17           40.0%    10   6.2
  5.|-- 192.0.2.30            0.0%    10   7.1
  6.|-- 198.51.100.1          0.0%    10  95.4
  7.|-- 198.51.100.20         0.0%    10  96.0
```
>
> A teammate says "hop 4 is dropping 40%, escalate there." Evaluate that, and say what the table can and cannot tell you about the real delay.

> [!check]- Answer & Why  
> Hop 4's loss does not continue to the later hops, which show 0%, so traffic is being forwarded through hop 4 normally. The router is merely slow to answer probes addressed to it. Escalating there would waste time. The real signal is the jump from about 7 ms to about 95 ms between hops 5 and 6, which persists through the final hop. That tells you the delay is introduced on or after the link between hops 5 and 6. It cannot tell you whether the added time is on the forward leg or on the return legs of replies from hop 6 onward, because each hop's time is a round trip and the return paths are not shown. To localize the direction you need a trace from the far side, or a capture at both ends.

### Retention Anchors

**Decision triggers**

- Fails in one family or from one site only: pin each family or site, then compare outputs side by side.
- Before blaming the network: `ip route get <destination>` and read `via`, `dev`, and `src`.
- Small packets pass and large ones vanish: size-probe with fragmentation forbidden and suspect Packet Too Big filtering.
- Stars mid-trace and nothing else: ambiguous. Look at the last hop, then capture at the destination.
- Forward looks fine but nothing comes back: inspect the *return* route from the other end.

**Invariants**

- Traceroute shows the forward path only. Each reply is routed by the replying router.
- Longest-prefix match decides every lookup, in every direction, in both families separately.
- Routers never fragment IPv6. The sender must hear about a too-small link through ICMPv6.
- A single hop's loss is evidence only if it persists to the final hop.

**Common error traps**

- "A route exists, so it works." The route is only the plan.
- "Hop N is where it dies." Only if N is the first silent hop *and* the capture agrees.
- "IPv4 works, so the network is fine." The families are separate tracks.
- "Block ICMP for security." In IPv6 this breaks neighbor discovery and path MTU.
