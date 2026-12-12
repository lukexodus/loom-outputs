## Routing: how forwarding tables get filled

### Advance Organizer

**Where this fits.** In chapter 5 you followed one packet through one router: validate it, look up the destination in the routing table, decrement the TTL, and re-encapsulate it for the next link (ch05.it06). In chapter 4 you learned that addresses come in prefixes, so one table entry can cover a whole block of hosts and adjacent blocks can merge into one entry (ch04.it03). Both skills assume the table already exists. This unit asks the missing question: **who writes the entries, and what happens while they are being written?**

**The problem it solves.** A router's table has to be correct for every prefix in the network. It also has to change when a cable is cut at 3 a.m. with no human present. Two jobs are involved:

- The **data plane** is the per-packet work you already know: look up, decrement, forward.
- The **control plane** is the separate software that builds and repairs the table so the data plane has something correct to read.

**Scope.** This unit covers routers inside one organization's network, where one operator controls every router. How separate organizations exchange reachability is the next unit. The graphs below treat each node as a router that also stands for the prefix behind it, so "destination E" means "the prefix attached to E".

**Defaults used.** Each link has a **cost**, a small whole number the administrator sets, where lower is better. No ties arise in the examples.

> [!question] Entry Prediction  
> Five routers (A to E) are joined as in the diagram below. At the start, each router knows only its own directly attached links. In every **round**, all routers simultaneously send their current best-known costs to their direct neighbors, and each router adopts any cheaper path it hears about. Round 0 is the starting state, before anything is sent. A and E are four links apart.
>
> 1. After how many rounds does A have *any* route to E?
> 2. Is that first route the best one?
> 3. What happens to a packet for E that reaches A before then?

> [!check]- Answer & Why
>
> 1. **After round 2.** News moves one link per round. D knows E at the start (they share a link). C and B learn E in round 1. A, which only talks to B and C, learns in round 2.
> 2. **No.** In round 2, A hears about E only through paths of at most three links, which cost 9. The best path has four links and costs 7. A finds it in round 3.
> 3. Before round 2, A has no entry for E and no default route, so it drops the packet. The sender typically gets an ICMP "network unreachable" (the error-to-cause map from ch05). The network is not broken. The information simply hasn't arrived.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways to fill a table

**Way 1: a human types it.** On a Linux router, one line adds a **static route**, which is an entry that stays exactly as typed until a human changes it:

```
ip route add 10.5.0.0/24 via 10.0.0.2 dev eth0
```

Read it field by field. `10.5.0.0/24` is the prefix. `via 10.0.0.2` is the next hop. `dev eth0` is the interface to send out of. These are the three table-entry fields from ch05. A host's default gateway is the simplest static route: the entry `0.0.0.0/0 via <gateway>` (ch05.it04).

**Way 2: routers talk to each other.** A **dynamic route** is learned from messages that routers exchange using a **routing protocol**, a set of agreed message formats and rules for building tables. The protocol notices failures and recomputes without a human.

```mermaid
flowchart LR
  subgraph CP["Control plane: builds the table"]
    S["Static route typed by an administrator"]
    P["Messages from neighbor routers"] --> C["Compute best paths"]
  end
  S --> T["Routing table: prefix, next hop, interface"]
  C --> T
  subgraph DP["Data plane: uses the table per packet"]
    L["Longest-prefix match"] --> F["Forward out the chosen interface"]
  end
  T --> L
```

**Static is not "worse".** It costs nothing, sends no messages, and cannot be confused by a faulty neighbor. Its weakness is that nothing watches the world. If the next hop dies, the entry stays and packets keep going to it.

Now the town analogy for dynamic routing. Five towns are joined by roads, and no driver has a map. There are two ways to give the towns knowledge:

- **Signposts by phone.** Each town keeps a signpost, "Eastport: 9 km, take the north road". It updates it by phoning *neighbor towns only*: "your sign says Eastport is 7 km via you, and your road to me is 2 km, so for me it is 9 km via you." This is the **distance-vector** idea.
- **A full copy of the map.** Every town sends a description of its own roads to *every* town. Each clerk assembles the whole map and works out the shortest routes alone. This is the **link-state** idea.

#### Representational: one five-node network

```mermaid
graph LR
  A((A)) ---|2| B((B))
  A ---|5| C((C))
  B ---|1| C
  B ---|5| D((D))
  C ---|1| D
  D ---|3| E((E))
```

Numbers on links are costs. The cheapest path from A to E is A→B→C→D→E, with cost $2+1+1+3 = 7$. That path has *four* links, while A→C→D→E has only three but costs 9. **Fewest links is not lowest cost**, so routers must add numbers, not count hops.

#### Distance-vector: Worked Example, two rounds by hand

A router's **vector** is its list of (destination, cost) pairs. Each cell below reads `cost (next hop)`. The update rule for router $x$ and destination $y$ is, over all direct neighbors $n$:

$$
D_x(y) = \min_{n}\Big(c(x,n) + D_n(y)\Big)
$$

In words: *the cost of my link to a neighbor, plus what that neighbor says it costs from there.* The rule is named after Bellman and Ford.

**Round 0 (starting state, own links only):**

| Router | to A | to B | to C | to D | to E |
| --- | --- | --- | --- | --- | --- |
| A | 0 | 2 (B) | 5 (C) | ∞ | ∞ |
| B | 2 (A) | 0 | 1 (C) | 5 (D) | ∞ |
| C | 5 (A) | 1 (B) | 0 | 1 (D) | ∞ |
| D | ∞ | 5 (B) | 1 (C) | 0 | 3 (E) |
| E | ∞ | ∞ | ∞ | 3 (D) | 0 |

**Round 1** (using round-0 vectors):

| Router | to A | to B | to C | to D | to E |
| --- | --- | --- | --- | --- | --- |
| A | 0 | 2 (B) | 3 (B) | 6 (C) | ∞ |
| B | 2 (A) | 0 | 1 (C) | 2 (C) | 8 (D) |
| C | 3 (B) | 1 (B) | 0 | 1 (D) | 4 (D) |
| D | 6 (C) | 2 (C) | 1 (C) | 0 | 3 (E) |
| E | ∞ | 8 (D) | 4 (D) | 3 (D) | 0 |

**Round 2** (using round-1 vectors):

| Router | to A | to B | to C | to D | to E |
| --- | --- | --- | --- | --- | --- |
| A | 0 | 2 (B) | 3 (B) | 4 (B) | 9 (C) |
| B | 2 (A) | 0 | 1 (C) | 2 (C) | 5 (C) |
| C | 3 (B) | 1 (B) | 0 | 1 (D) | 4 (D) |
| D | 4 (C) | 2 (C) | 1 (C) | 0 | 3 (E) |
| E | 9 (D) | 5 (D) | 4 (D) | 3 (D) | 0 |

**One cell, with the reasoning.** Take A's cost to D.

- *Round 1.* A has two neighbors. B's round-0 vector says "D costs 5". C's says "D costs 1". Via B: $2+5 = 7$. Via C: $5+1 = 6$. A picks **6 via C**.
- *Round 2.* In round 1, B discovered the shortcut B→C→D and now advertises "D costs 2". Via B: $2+2 = 4$. Via C: $5+1 = 6$. A switches to **4 via B**.

A's answer changed because news about B's improvement took one round to travel one link. **Next hops can change while the protocol is still running.**

Round 3 changes only two cells: A→E becomes 7 (B), and E→A becomes 7 (D). Round 4 changes nothing, so the network has **converged**: every router's table has stopped changing and agrees with the others.

#### Faded Example 1: finish a cell yourself

> [!question] Faded Step  
> Round-2 vectors say B's cost to E is 5 and C's cost to E is 4. Links: A–B = 2, A–C = 5. Compute A's round-3 entry for E.  
> Step 1: cost via B = ?  
> Step 2: cost via C = ?  
> Step 3: pick the smaller and name the full path.

> [!check]- Answer & Why  
> Via B: $2+5 = 7$. Via C: $5+4 = 9$. A picks **7 via B**, giving the path A→B→C→D→E.  
> In round 2, A saw B's *round-1* figure for E (8, the direct B–D route), which made C look better (9 versus 10). B only fixed its own route (5, through C) in round 2, so A could not use that news until round 3. The best four-link path reaches A one round later than the three-link paths do.

#### Link-state: what each router learns instead

In link-state, every router describes **only its own links**, such as "A: B at 2, C at 5". It then **floods** that description, meaning it sends a copy to every neighbor, who forward it onward so it reaches all routers (a sequence number lets routers recognize duplicates). Eventually every router holds the same six-link map. Each router then runs **Dijkstra's algorithm** on that map by itself. Dijkstra works by repeatedly *finalizing* the closest not-yet-finalized node, then using that node's links to improve **tentative** costs, which are the best costs found so far but not yet proven final.

**Worked Example: Dijkstra from A.**

| Step | Finalize | Tentative costs after the step (B, C, D, E) | Why |
| --- | --- | --- | --- |
| 1 | A (0) | B=2, C=5, D=∞, E=∞ | A's own links give the first estimates |
| 2 | B (2) | C = min(5, 2+1) = **3**, D = 2+5 = 7, E=∞ | B is closest; via B, C gets cheaper |
| 3 | C (3) | D = min(7, 3+1) = **4**, E=∞ | C has no direct link to E |
| 4 | D (4) | E = 4+3 = **7** | D's link to E reveals a route |
| 5 | E (7) | none | done |

Each router also records which neighbor of A the path starts with. For E that is B, since the path is A→B→C→D→E. The result is the same as distance-vector: A→E = 7 via B.

#### Faded Example 2: Dijkstra from E

> [!question] Faded Step  
> Run Dijkstra from E on the same graph.  
> Step 1: finalize E (0). Tentative: D = 3, everything else ∞.  
> Step 2: finalize D (3). Update C, B (and A?). What do you get?  
> Step 3: continue until all nodes are final. What are E's costs to C, B, A, and what is E's first hop for every destination?

> [!check]- Answer & Why  
> Step 2: D's links are D–C (1) and D–B (5), so C = 4 and B = 8. D has no link to A, so A stays ∞.  
> Step 3: finalize C (4). Via C, B improves to $4+1 = 5$, and A = $4+5 = 9$. Finalize B (5). Via B, A improves to $5+2 = 7$. Finalize A (7).  
> Final: C = 4, B = 5, A = 7. E's first hop for every destination is **D**, because E has only one link. This matches the distance-vector table: E→A = 7 (D) after round 3.

#### Abstract invariant

> **A routing table is the output of a computation over shared information.** Distance-vector shares *answers* (costs per destination) with neighbors. Link-state shares *facts* (who is linked to whom) with everyone. At convergence both yield the same lowest-cost next hops. Neither is correct *during* the exchange.

### First-Principles Mechanism & Misconceptions

#### Why the control plane exists and why it lags

Three causal facts explain everything below.

1. **Routers see only their own links directly.** A router can know that *its* cable is down. It cannot see a cable two hops away. Everything else must arrive as messages.
2. **Messages travel link by link.** Each exchange moves a fact at most one hop. A router far from the change keeps using its old table until the news arrives.
3. **Routers decide on partial information.** While news is in flight, different routers hold *different* versions of the truth. A router's next hop may point at a router that has already changed its mind.

Two failure shapes follow:

- A **blackhole** is a state where a router has no usable route (or a route to a dead next hop), so it silently discards traffic.
- A **transient loop** is a state where routers' next hops form a cycle. "Transient" means it lasts only until convergence.

#### Misconception 1: "Routers know the whole topology of the Internet"

> [!question] Predict  
> In the converged distance-vector tables above, can router A tell you that a link D–E exists, or that its cost is 3?

> [!check]- Answer & Why  
> **No.** A's table holds only (destination, cost, next hop). A knows "E costs 7 via B". It does not know which links make up that 7. The numbers came from neighbors who each added their own piece.

**Refute.** Even a link-state router, which *does* hold a full map, holds the map of *its own network*. A router in the global Internet's core carries a table of prefixes, on the order of a million of them, not a drawing of every cable. Flooding every link change to every router worldwide would also drown the network in updates. The hierarchy from ch04 exists so that routers store prefixes, not hosts or links.

**Repair.** A router knows *the best next hop for each prefix it is told about*. Under link-state it also knows the map of its own operator's network. The "map of the Internet" does not exist inside any router.

#### Misconception 2: "Routing changes take effect everywhere instantly"

> [!question] Predict  
> The link C–D (cost 1) fails, and C notices at once. At that instant, B still believes "E costs 5 via C". Where does a packet for E sent through B end up?

> [!check]- Answer & Why  
> It **loops** between B and C. C loses its route via D and recomputes from the last vectors it received. B's last advertisement said "E costs 5", so C concludes $1+5 = 6$ via B. B still sends E-traffic to C. But B's 5 was a path *through C*. C is now relying on a promise that depended on C's own route, which no longer exists.

The step-by-step evolution, with the simplification that all routers exchange at once each round:

| Moment | B's route to E | C's route to E | A packet for E arriving at B |
| --- | --- | --- | --- |
| Before failure | 5 via C | 4 via D | B→C→D→E: delivered |
| Failure; C reacts locally | 5 via C | 6 via B | B→C→B→C…: **loop** |
| After round 1 | 7 via C | 6 via B | **loop** |
| After round 2 | 7 via C | 8 via B | **loop** |
| After round 3 | 8 via D | 8 via B | B→D→E: delivered |
| After round 4 | 8 via D | 9 via B | delivered (C's cost number now correct) |

Round 3 fixes B because C's advertised cost has grown to 8, making "via C" cost 9, while B's direct route via D costs $5+3 = 8$. C's *cost number* still lags (the true cost is $1+5+3 = 9$), but the **next hops** C→B→D→E already form a working chain.

**Refute.** If updates were instant, there would be no loop row. With a 30-second exchange timer (the classic RIP protocol uses 30 s), this loop would last about 90 seconds. Real protocols add guards that shrink the window, but they cannot remove it.

**Repair.** A routing change is a **wave** moving hop by hop. Until it passes, routers disagree, and disagreement shows up as loops, blackholes, or traffic on suboptimal paths.

#### TTL as the safety net (spiral: ch05.it02)

A looping packet cannot be stopped by the routers, because each one is following its own table faithfully. The TTL breaks the cycle. Every router decrements it, and the router that brings it to 0 discards the packet and sends an ICMP "time exceeded" back to the source. Without TTL, looping packets would circulate forever and fill the B–C link. Even *with* it, each looping packet crosses that link dozens of times before dying, and that traffic competes with legitimate packets in the queues.

#### Boundary conditions

- **Link-state converges faster but not instantly.** Flooding takes time, and until every router has the updated map, routers can still disagree and briefly loop. They tend to converge sooner because every router sees the change directly, not only through a chain of neighbors.
- **A truly unreachable destination can make distance-vector costs creep upward** round after round, because the same stale-advertisement effect repeats. RIP stops this by treating a cost of 16 as "unreachable".
- **Static routes never loop by themselves** from stale information, but they cannot repair anything either.

### Contrasting Cases

|  | Static route | Distance-vector (5-node) | Link-state (5-node) | **Non-example:** switch MAC learning |
| --- | --- | --- | --- | --- |
| Who fills the table | Human | Each router, from neighbors' vectors | Each router, from the shared map | Switch, by watching source addresses of frames |
| What moves between devices | Nothing | Costs per destination, to neighbors only | Link facts, flooded to all routers | Nothing (no messages exchanged) |
| What A can say about D–E | n/a | Nothing; only "E costs 7 via B" | "D–E exists, cost 3" | n/a |
| Reaction to a cable cut two hops away | None; entry stays, packets blackhole | Slow: news hops through neighbors, may loop | Faster: flood, then recompute, brief disagreement possible | Entries just age out; unknown destinations flood |
| Typical use | Host default gateway, tiny networks | Small networks (e.g., RIP) | Larger single-operator networks (e.g., OSPF) | Layer-2 forwarding inside one broadcast domain |

**Why the non-example is not routing.** A switch's MAC table (ch03) *is* built automatically, but it learns "this address was last seen on this port" by observing frames. It never exchanges path costs, never computes best paths, and handles "unknown" by flooding. Routers have no flood fallback: with no route, they drop. That asymmetry is why routing needs an explicit protocol.

**What the three real cases share:** each ends in the same table format (prefix, next hop, interface), which the data plane reads identically. They differ only in who writes it and how quickly it reacts.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In one or two sentences, state what each router does in one distance-vector round. Then, using round-1 vectors (B says "D costs 2", C says "D costs 1") and links A–B = 2, A–C = 5, compute A's round-2 entry for D and explain why it differs from round 1.

> [!check]- Answer & Why  
> Each router sends its current vector to its direct neighbors, then for every destination picks the neighbor minimizing (link cost + neighbor's advertised cost). A→D in round 2: via B $2+2 = 4$; via C $5+1 = 6$; choose **4 via B**. In round 1, B had not yet advertised the shortcut B→C→D, so A saw only "D costs 5 via B" (total 7) and preferred 6 via C. The improvement reached A one round after B discovered it.

> [!question] 2. Discrimination  
> Name each failure as *static-route blackhole*, *transient loop*, or *not-yet-learned route*, and say what the source typically sees: (a) a router's static route points to a next hop that is powered off behind a switch, so the router's own port is still up; (b) B and C each point at the other for E after a link failure; (c) a newly started router running a routing protocol has not yet heard about a prefix and has no default route.

> [!check]- Answer & Why  
> (a) **Static-route blackhole.** The entry never changes because nothing monitors the next hop. The router's ARP request for the next hop goes unanswered, and the source typically gets an ICMP "host unreachable". (b) **Transient loop.** The source typically sees ICMP "time exceeded" after the TTL runs out. (c) **Not-yet-learned route.** No entry exists, the packet is dropped, and the source typically sees ICMP "network unreachable". It resolves itself once the protocol delivers the missing information.

> [!question] 3. Novel transfer  
> A new link A–E with cost 6 is added to the five-node network. After the network converges, which table entries change? Does any other router's table change?

> [!check]- Answer & Why  
> Only two entries change: **A→E becomes 6 via E**, and **E→A becomes 6 via A**. They previously cost 7 and 7 via B and D. Every other router is unaffected: B→E = 5 via C is still cheaper than via A ($2+6 = 8$). C→E = 4 and D→A = 4 stay below their alternatives ($4+...$ via E: D→E→A $= 3+6 = 9$). A new link only changes the tables that gain a cheaper path, and the two endpoints learn of it immediately from their own link.

> [!question] 4. Spiral link: TTL (ch05.it02)  
> A packet arrives at B with TTL = 10 during the B–C loop. Each router decrements the TTL on arrival, discards the packet if it reaches 0, and otherwise forwards it. How many times does the packet cross the B–C link, and which router sends the ICMP error?

> [!check]- Answer & Why  
> Sequence: B (10→9) sends to C; C (9→8) to B; B (8→7); C (7→6); B (6→5); C (5→4); B (4→3); C (3→2); B (2→1) to C; C (1→0) **discards**. That is **9 crossings**, and **C** sends "time exceeded" to the source. The TTL turns an infinite loop into a bounded one, but each looping packet still uses the link nine times.

> [!question] 5. Spiral link: longest-prefix match (ch05.it04)  
> A router has: `10.1.0.0/16 via B` (learned dynamically), `10.1.4.0/24 via C` (typed by an administrator), `0.0.0.0/0 via D`. The router behind C is powered off, but the router's own port stays up. Where does a packet for 10.1.4.77 go, and why does it not reach its destination through B?

> [!check]- Answer & Why  
> Longest-prefix match chooses the **/24 via C** because 24 matches more bits than 16 or 0. C is down, so the packet is dropped. The router never falls back to the /16 via B, because the static /24 entry stays in the table with no process to remove it. Forwarding picks among the entries that exist. Only the control plane can fix this, by a human editing the entry or a protocol replacing it.

### Retention Anchors

**Lean primitives**

- Control plane builds the table; data plane reads it per packet.
- Static route = typed by a human, never changes by itself.
- Dynamic route = learned via a routing protocol's messages.
- Distance-vector: share *costs* with neighbors; update rule $D_x(y) = \min_n (c(x,n) + D_n(y))$.
- Link-state: flood *links* to all routers; each runs Dijkstra on the same map.
- Convergence = every table has stopped changing and agrees.

**Causal edges**

- Routers see only their own links → they depend on messages for everything else.
- Messages move one hop per exchange → far routers act on stale information.
- Stale information + independent decisions → transient loops or blackholes.
- TTL decrement at every router → a loop ends with ICMP "time exceeded".
- Fewest links ≠ lowest cost → routers must add costs.

**Refuted misconceptions**

- ✗ "Routers know the whole Internet topology" → ✓ they know best next hops per prefix (plus their own operator's map under link-state).
- ✗ "Routing changes take effect instantly" → ✓ changes propagate as a wave; during it, loops and blackholes can occur.
