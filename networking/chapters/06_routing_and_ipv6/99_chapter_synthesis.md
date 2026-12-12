## Chapter 6 Synthesis: Routing and IPv6

This chapter follows one idea from start to finish: **a packet can only travel as far as the information in the routers lets it, and that information is built from messages that can be late, wrong, or blocked.** Routing protocols fill the tables, BGP lets different organizations agree on paths, IPv6 changes what the packet looks like, and diagnosis means checking each of those layers in turn.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Each router sees only its own links"] --> B["Routing protocols exchange messages"]
    B --> C["Distance-vector: share costs with neighbors"]
    B --> D["Link-state: flood links, each router runs Dijkstra"]
    C --> E["Control plane builds the forwarding table"]
    D --> E
    B --> F["One hop per exchange: far routers hold stale info"]
    F --> G["Transient loops and blackholes"]
    G --> H["Hop Limit / TTL decrements, loop ends with Time Exceeded"]
    E --> I["Data plane: longest-prefix match on every packet"]

    J["Money between organizations"] --> K["Policy: customer > peer > provider"]
    K --> L["BGP: AS-path announcements between ASes"]
    L --> E
    L --> M["More-specific prefix wins wherever it spreads"]
    M --> I
    N["No ownership check by default"] --> M
    O["ROA + enforced ROV"] --> P["Invalid origin or over-long prefix dropped"]
    P --> M

    Q["IPv6 fixed 40-byte header, no checksum"] --> R["Routers never fragment"]
    R --> S["Packet Too Big must reach the sender"]
    S --> T["Filtering ICMPv6 black-holes large packets"]
    U["No broadcast in IPv6"] --> V["NDP: NS/NA on solicited-node groups"]
    W["RA gives prefix and gateway"] --> X["SLAAC: prefix + own ID, then DAD"]
    T --> Y["Also breaks NDP and fast failure signals"]
    V --> Y
    Y --> Z["Broken IPv6 shows up as delay or hangs, not clean errors"]
    Z --> AA["Diagnosis: ip route get, pin each family, size-probe, check the return route"]
    I --> AA
    H --> AA
===END_MERMAID_DIAGRAM===
```

How to read the map: the top group is *how tables get filled*, the middle group is *whose rules decide the path*, and the bottom group is *what IPv6 changes and how it fails*. Everything funnels into the last box, because diagnosis is how you check each of those causes.

### Side-by-Side Discrimination Table

| Pair | Choose / it means A when… | Choose / it means B when… | Failure mode or trap |
| --- | --- | --- | --- |
| **Static vs dynamic route** | **Static:** a human typed it. Good for tiny, stable setups. | **Dynamic:** learned from a routing protocol's messages, so it adapts when things change. | Static never reacts to a failure by itself. Dynamic reacts, but only after messages propagate. |
| **Distance-vector vs link-state** | **DV:** each router shares *costs* with neighbors and applies $D_x(y)=\min_n(c(x,n)+D_n(y))$. | **LS:** each router floods *links* to everyone, then runs Dijkstra on the same map. | DV routers act on neighbors' summaries, so stale info spreads slowly. LS routers have the same map, but each still needs time to receive it. |
| **Routing inside one organization vs BGP between ASes** | **Inside:** the goal is lowest total cost. | **BGP:** the goal is business policy (customer > peer > provider). AS-path length only breaks ties. | Assuming BGP picks the shortest or fastest path. It picks the path that follows the money. |
| **Forwarding table vs the route "working"** | **Table entry:** the plan for the *forward* direction. | **Working:** the forward path, a return route, and no size or ICMP blocking. | "A route exists, so it works." The reply also needs a route back. |
| **ROA/ROV vs full path security** | **RPKI origin validation:** checks that the right AS originates the prefix and drops invalid or over-long announcements, but only where it is enforced. | **Other defenses:** needed for route leaks and forged origins. | Believing RPKI "secures BGP." It checks origin only. |
| **ARP vs NDP** | **ARP (IPv4):** uses broadcast to find a neighbor's link address. | **NDP (IPv6):** uses NS/NA on small solicited-node multicast groups, with no broadcast. | Filtering all ICMPv6 breaks NDP, because NDP *is* ICMPv6. |
| **Link-local vs address from an RA prefix** | **Link-local (`fe80::`):** valid on one link only. Used for NDP and talking to the router. | **Prefix from an RA + own ID (SLAAC):** the address used beyond the link, checked with DAD. | Expecting a link-local address to be reachable from another network. |
| **Packet Too Big vs Time Exceeded** | **Packet Too Big:** the packet is larger than a link allows, so the *sender* must shrink it. | **Time Exceeded:** the Hop Limit hit zero, usually a loop or a very long path. | A filtered Packet Too Big gives silent loss for large packets only. Time Exceeded is what lets traceroute work. |
| **Delay vs error on dual-stack** | **Error:** the failure is visible and immediate. This is less common than you'd expect. | **Delay:** IPv6 loses packets silently, and a timer (e.g., the 250 ms Connection Attempt Delay) hides it behind IPv4. | "IPv4 works, so the network is fine." The families are separate tracks. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: a table update, then a loop.**  
> Router X has two neighbors: A (link cost 2) and B (link cost 5). A tells X "my cost to Y is 6." B tells X "my cost to Y is 2."  
> (a) Using the distance-vector rule, what is X's cost to Y and which neighbor does it use?  
> (b) Later, B's link to Y fails, and B's best remaining option is to go through X. X has not heard this yet. What can happen to a packet for Y, and what ends it?

> [!check]- Answer & Why  
> **(a)** Via A: 2 + 6 = 8. Via B: 5 + 2 = 7. The minimum is **7, via B**. Note that B has the *more expensive link* but the *cheaper total*, which is why routers add costs instead of counting links.  
> **(b)** X still believes B is the way to Y, so it sends packets to B. B now sends them back to X, and X sends them to B again. This is a **transient loop**, caused by stale information plus independent decisions. Each router decrements the **Hop Limit**. When it reaches zero the packet is discarded, and an ICMPv6 "time exceeded" goes back to the sender. The loop ends when the update wave reaches X and its table changes. "Routing changes take effect instantly" is false: the change travels as a wave, one hop per exchange.

> [!question]  
> **Problem 2: a prefix, a hijack, and traceroute.**  
> Organization O owns `2001:db8::/32` and has a ROA for it with maximum length /32. A stranger AS starts announcing `2001:db8:5::/48`. A user at an ISP sends traffic to `2001:db8:5::10`.  
> (a) Which announcement does a router that has both prefers, and why? Does AS-path length matter?  
> (b) What happens at an ISP that *enforces* ROV, and at one that does not?  
> (c) The user runs traceroute and sees router addresses ending somewhere unexpected. Does that prove a hijack?

> [!check]- Answer & Why  
> **(a)** The **/48**. Longest-prefix match comes first, so a more-specific prefix wins wherever it spreads. AS-path length is only a tie-breaker between routes for the *same* prefix, so it never gets compared here.  
> **(b)** An enforcing ISP sees an origin that does not match the ROA, and a prefix longer than the allowed maximum, so it **drops the announcement as invalid** and keeps sending traffic to O. An ISP that does not enforce ROV accepts it and sends traffic to the stranger. BGP does not verify ownership by default, and RPKI protects you only as far as others enforce it.  
> **(c)** No. Traceroute shows the data path as router addresses. It cannot show ASNs, which announcement was selected, or business relationships without outside data. It is a clue, not proof.

> [!question]  
> **Problem 3: reading an address and finding the neighbor.**  
> A host has the address `2001:0db8:0000:0000:0000:ff00:0042:8329`.  
> (a) Write it in shortest legal form.  
> (b) A classmate writes `2001:db8::ff00::8329` for it. What is wrong?  
> (c) Another host on the same link wants this host's link-layer address. Which message does it send, to which multicast group, and why can a router not just forward that message to another link?

> [!check]- Answer & Why  
> **(a)** Drop leading zeros in each group, then use `::` once for the run of three all-zero groups: **`2001:db8::ff00:42:8329`**.  
> **(b)** `::` appears **twice**, which is ambiguous (you cannot tell how many zero groups each one stands for), so it is invalid. It also drops the `0042` group, which is not a run of zeros and cannot be removed.  
> **(c)** It sends a **Neighbor Solicitation (NS)** to the **solicited-node multicast group**: `ff02::1:ff` + the last 24 bits of the address. The last 32 bits are `0042:8329`, so the last 24 bits are `42:8329`, giving **`ff02::1:ff42:8329`**. IPv6 has no broadcast, so this small multicast group replaces ARP's broadcast. NDP messages are sent with Hop Limit **255**. Routers decrement the hop limit, so a message that crossed a router could not still be 255, and receivers reject it. That is how a receiver knows the sender is on-link.

> [!question]  
> **Problem 4: "It works, but some pages hang."**  
> A dual-stack laptop opens small pages fine. Large pages and downloads **hang partway** over IPv6, but work when the laptop is forced to use IPv4. The network team says "ICMP is blocked on that firewall for security."  
> (a) What is the most likely cause, in terms of how IPv6 handles packet size?  
> (b) Why does Happy Eyeballs not rescue the user here?  
> (c) Name two checks, in order, to confirm it.

> [!check]- Answer & Why  
> **(a)** Routers never fragment IPv6 packets. If a packet is too big for a link, the router discards it and sends an **ICMPv6 Packet Too Big** message so the *sender* can shrink its packets. If the firewall filters that message, small packets pass while large ones **silently black-hole**.  
> **(b)** Happy Eyeballs only helps when the *connection attempt* fails or is slow. Here the connection (small handshake packets) succeeds over IPv6, so IPv6 "wins." The trouble starts later, once big packets flow. The IPv4 fallback has already been passed over.  
> **(c)** (1) Pin each family and compare side by side. IPv4 fine and IPv6 hanging localizes the problem to the IPv6 track. (2) **Size-probe** toward the destination with fragmentation forbidden. If small sizes pass and large ones vanish with no error, suspect filtered Packet Too Big. `ip route get <destination>` is also a quick first look to confirm which `via`, `dev`, and `src` the host is really using. Blocking all ICMP also breaks NDP and fast failure signals, so "block ICMP for security" is a trap in IPv6.

### Novel Transfer Challenge

> [!question]  
> A small office opens a branch. The branch router has an IPv6 static route for HQ's prefix `2001:db8:a::/48`, pointing at the HQ router. HQ has **no** route back for the branch's prefix `2001:db8:b::/48`. HQ servers use their default route, which points toward the Internet.  
> A branch PC runs traceroute to an HQ server. **Hop 1 answers. Every hop after that is stars.** A technician says, "The link dies at hop 2," and a colleague suggests blocking all ICMPv6 on HQ's firewall "to be safe."  
> (a) What does this output actually tell you, and what does it not?  
> (b) Where is the most likely real fault, and what single command at HQ shows it?  
> (c) What is wrong with the colleague's suggestion?  
> (d) After the fix, a static route is still a risky long-term choice for this office. Why, and what would you use instead as the office grows?

> [!check]- Answer & Why  
> **(a)** Stars mid-trace and nothing else are **ambiguous**. Traceroute shows the *forward* path only, and each reply is routed back by the *replying* router using its own table. A router at hop 2 may well have received the probe, but if it has no route to `2001:db8:b::/48`, its Time Exceeded reply cannot get home. The same is true of every hop after it, so all of them look silent. "Hop N is where it dies" is only valid if N is the first silent hop *and* a capture agrees.  
> **(b)** The **return route** at HQ. The forward route exists, but "a route exists" only means the plan is half done. At HQ, `ip -6 route get 2001:db8:b::10` (from the router and from a server) would show the packet heading for the default route toward the Internet instead of back to the branch. A capture at the destination server would confirm that the probes *arrive* and the replies leave the wrong way. Fix: add a route for the branch prefix at HQ (and check the servers' gateway).  
> **(c)** Filtering all ICMPv6 would break **neighbor discovery**, **path MTU discovery** (Packet Too Big), and the failure signals traceroute depends on. The problem here is a missing route, not ICMP, and blocking ICMP would make future problems silent and harder to find.  
> **(d)** A static route never changes by itself. If a link fails or another branch is added, a human has to notice and edit tables, and the network cannot adapt. As it grows, use a **dynamic routing protocol** so routers learn changes from messages. Link-state (flood links, each router runs Dijkstra on the same map) suits an organization that wants everyone to share one map. Distance-vector (share costs with neighbors) is simpler. Either way, accept that changes arrive as a wave and brief loops or blackholes are possible while it converges.
