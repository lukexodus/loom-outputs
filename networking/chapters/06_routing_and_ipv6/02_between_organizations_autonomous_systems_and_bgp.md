## Between organizations: autonomous systems and BGP

### Advance Organizer

In the previous unit (ch06.it01), you saw that a router's forwarding table gets filled in by routing: either someone types routes in by hand (static), or routers exchange messages and compute them (dynamic). Distance-vector and link-state methods both assume one thing, which is that every router belongs to the same organization and everyone wants the cheapest path.

The internet breaks that assumption. It is thousands of separately owned networks (universities, home-internet companies, cloud providers, long-haul carriers) that connect to each other and have to agree on how to reach every address block. No one runs them all, and they are often competitors. So the question this unit answers is: **how do independent organizations tell each other which address blocks they can reach, and what decides which route each one picks?**

Three new ideas, in order:

1. **Autonomous systems and prefix origination**: the "units" of the internet and who claims which addresses.
2. **BGP path-vector announcements and withdrawals**: the message exchange that spreads those claims.
3. **Policy over shortest path**, and the cost of trusting claims: hijacks, leaks, and the signing system (RPKI) that checks who may originate a prefix.

This unit zooms out on the nodes-links-protocols picture from ch01.it01. Each "node" in the picture below is an entire organization's network, and each "link" is a business agreement.

> [!question] Entry Prediction  
> A small university network owns the block `203.0.113.0/24`. It is connected to two internet companies. Someone far away sends a packet to an address in that block, and there are several possible routes. Before reading on, predict two things: (a) what rule decides which route the faraway networks pick, and (b) what stops a random stranger from announcing "I own `203.0.113.0/24`" to the world?
>
> > [!check]- Answer & Why  
> > (a) Most people guess fewest hops or lowest delay. In practice each network applies its own **business policy** first (prefer routes through customers who pay it, then peers, then providers it pays), and path length only breaks ties. (b) By default, **nothing**. The original protocol trusts whatever neighbors announce. Checking ownership was added later as an optional system, and it only works where networks choose to enforce it. If your guess was "shortest path" or "someone verifies ownership," this unit is about why both are wrong.

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: one campus, one announcement

Picture the university. Its network is one **autonomous system (AS)**: a set of routers and prefixes run by a single organization under one routing policy. An AS is identified by an **AS number (ASN)**, a 32-bit integer (there are $2^{32}$ possible values). We will use the numbers reserved for documentation and examples: the campus is AS64500.

The campus owns `203.0.113.0/24`, which is $2^8 = 256$ addresses. When AS64500 tells its neighbors "send me traffic for this prefix," it is **originating** the prefix. The origin AS is the one at the end of the chain that actually holds the addresses.

Neighbors relate to each other in two commercial ways:

| Relationship | Who pays whom | Plain meaning |
| --- | --- | --- |
| **Customer → provider** | Customer pays provider | The provider carries the customer's traffic to the rest of the internet |
| **Peer ↔ peer** | Usually nobody (settlement-free) | Two networks swap traffic between their own customers only |

#### Step 2. Representational: a small internet

```mermaid
graph TD
  B["AS64502 Backbone"]
  A["AS64501 RegionalISP"]
  H["AS64504 HomeISP"]
  O["AS64500 Campus<br/>originates 203.0.113.0/24"]
  A -->|"pays (customer to provider)"| B
  H -->|"pays"| B
  O -->|"pays"| A
  O -.-|"peers (free swap)"| B
```

Arrows point from customer up to provider. The dotted line is a peering link. Hold this picture; the worked example uses it.

#### Step 3. Abstract: what a BGP announcement carries

The protocol that carries these claims between ASes is the **Border Gateway Protocol (BGP)**. Neighboring ASes keep a long-lived configured session between border routers and send **UPDATE** messages. Each update either **announces** a prefix or **withdraws** one (retracts an earlier announcement). An announcement carries the prefix plus attributes, most importantly:

- **AS path**: the list of ASes the announcement has passed through, newest first, ending with the origin.
- **Next hop**: the neighbor router to hand packets to.

Because the *whole path* travels with the announcement, BGP is called a **path-vector** protocol. Compare it with what you know: distance-vector sends only "distance"; BGP sends "the route itself." Two payoffs follow. A router that sees its own ASN already in a path rejects it, which is a built-in loop breaker. And policy can be written about *who* a route passed through.

**Invariant rule:** *An AS announces what it is willing to carry, each neighbor decides what to accept and prefer by its own policy, and each AS that passes an announcement along prepends its own ASN.*

### First-Principles Mechanism & Misconceptions

#### Worked Example: propagation, step by step

AS64500 (Campus) comes online and announces `203.0.113.0/24`. Follow it through the diagram.

1. **Origination.** Campus sends to RegionalISP: prefix `203.0.113.0/24`, AS path `64500`. *Why:* the path starts as the origin's own ASN, so everyone downstream can see where the prefix came from.
2. **Provider passes it up.** RegionalISP prepends itself and sends to Backbone: AS path `64501 64500`. *Why:* a provider is paid to carry its customer's traffic, so it wants the whole world to learn the customer's prefix.
3. **Backbone hears it two ways.** From its customer RegionalISP (path `64501 64500`, length 2) and straight from its peer Campus (path `64500`, length 1). *Why two:* Campus announced to both neighbors.
4. **Backbone chooses.** Its policy ranks "learned from a customer" above "learned from a peer," so it picks the *longer* path through RegionalISP. *Why:* customer traffic is revenue; traffic over a free peering link earns nothing.
5. **Backbone passes it to HomeISP** (its customer) as path `64502 64501 64500`. HomeISP's users can now reach Campus, and each router along the way forwards by longest-prefix match on the chosen route.
6. **Withdrawal.** If Campus's link to RegionalISP fails, RegionalISP sends a withdrawal. Backbone drops that route, falls back to the peer route, and re-announces the new path `64502 64500` to HomeISP. Convergence and temporary loops from ch06.it01 apply here too, only slower, because this is thousands of independent organizations.

[Inference] Withdrawal can also be the problem: in October 2021 a configuration change at Facebook caused routes to its address blocks to be withdrawn, and with no route to its prefixes, outside networks could not reach its servers at all.

#### Who announces what to whom

Step 3 above shows that BGP policy has two halves: which route to *prefer*, and what to *export*. The conventional rule follows the money:

| Route was learned from... | Announce it to customers? | Announce it to peers and providers? |
| --- | --- | --- |
| A customer (or the AS's own prefix) | Yes | Yes (customers want reach) |
| A peer | Yes | **No** |
| A provider | Yes | **No** |

*Why the "No" cells:* announcing a peer's or provider's routes to another peer or provider would invite *free transit* through your network, and you would pay for the capacity but get nothing.

> [!question] Faded Example  
> Backbone also has a peer, AS64510 (a network not shown in the diagram). AS64510 announces its own prefix to Backbone. Should Backbone announce AS64510's prefix to its *other* peers? To HomeISP? State the rule that decides, and why.
>
> > [!check]- Answer & Why  
> > **No** to other peers (and to providers, if it had any), **yes** to HomeISP. AS64510's route was learned from a *peer*, and the table says peer-learned routes go only to customers. Telling another peer would let that peer send traffic through Backbone toward AS64510, and Backbone would carry it for free. HomeISP is a customer who pays for broad reach, so it gets the route.

#### Misconception 1: "Internet paths are chosen by fewest hops or lowest latency"

**Predict:** In step 4, which route would you have bet on? Most learners say the one-hop peer route.

**Refute:** Backbone chose the *two-AS* path. BGP's decision process applies policy preference first (customer over peer over provider), then AS-path length, then other tie-breakers. AS-path length counts ASes, not routers and not milliseconds, so it says nothing about delay anyway.

**Repair:** Policy is the boss and path length is the tie-breaker. The chosen path is the one that best serves the chooser's business, not the best one for the packet. That is why two networks that appear to be neighbors on a map may send traffic around the world to talk to each other.

#### Misconception 2: "BGP verifies that the announcer owns the prefix"

**Predict:** A stranger's AS64666 announces `203.0.113.0/24` with path `64666`. What check does a neighbor run?

**Refute:** None, in the base protocol. A neighbor accepts announcements from its configured peers and customers. Ownership checking is not in BGP at all; it is a separate system layered on top, described next.

**Repair:** BGP spreads *claims* and has no built-in way to check *truth*. Anything stronger comes from filters operators write or from RPKI.

### Hijacks, Leaks, and RPKI

Two different failures come from trusting claims.

**Hijack (wrong origin).** An AS originates a prefix it does not hold. Two flavors:

- *Same prefix:* both the real owner and the hijacker announce `203.0.113.0/24`. Networks nearer the hijacker (by policy and path length) choose it, so the internet splits.
- *More-specific prefix:* the hijacker announces `203.0.113.0/25` and `203.0.113.128/25`, each $2^7 = 128$ addresses. By **longest-prefix match** (ch04.it03, ch05), a /25 beats the real /24 *everywhere it spreads*, regardless of path length or policy. In 2008 a Pakistani carrier announced a more-specific block inside YouTube's range, apparently to block the site locally, and it escaped to the wider internet, pulling YouTube traffic into a dead end.

What happens to the redirected packets? They may be **dropped** (a blackhole), shown a fake service, or quietly forwarded onward to the real owner after the attacker inspects them.

**Leak (right origin, wrong path).** An AS breaks the export rules above, for instance by announcing provider-learned routes to a second provider. It suddenly looks like a cheap shortcut between two big networks, and traffic crowds through a small network never built for it. In June 2019 a small network leaked routes learned from one provider to another large provider that accepted them, and a lot of traffic for major services was drawn toward it.

**RPKI (Resource Public Key Infrastructure).** The prefix owner publishes a signed statement called a **ROA (Route Origin Authorization)**: "AS64500 may originate `203.0.113.0/24`, up to /24 long." The **max length** field blocks the /25 trick: a /25 announcement exceeds /24 and is judged invalid. A router (or its validator) that enforces **ROV (Route Origin Validation)** checks each announcement's origin ASN and prefix length against the ROAs and labels it:

| Result | Meaning | Typical action |
| --- | --- | --- |
| Valid | A ROA matches origin and length | Accept |
| Invalid | ROA exists, but wrong origin or too long | Drop |
| Not found | No ROA covers this prefix | Accept (most networks) |

Three honest limits. First, a ROA only protects prefixes if *others enforce it*: signing is the owner's act, enforcing is every other network's. Second, ROV checks only the origin. An attacker who prepends the real origin ASN to a forged path (a *forged-origin* hijack) passes as valid. Third, ROV does not catch leaks, since the origin is correct.

As of mid-2026, Hurricane Electric's adoption report showed a record 67.43 percent of announced prefixes covered by a signed ROA on June 29, 2026, and about 65% of the world's IPv4 address space was in RPKI-valid routes by late September 2026. Coverage is not the same as enforcement, though: one large transit provider only began rejecting RPKI-invalid prefixes in February 2026. Leak defense is newer still. ASPA, a way to check the path relationships that route leaks violate, is described by one large operator as at about the stage RPKI was in 2015, and a July 2026 report put the share of ASNs publishing ASPA records at about 2.5%. [RPKI Covers 67% of Routes, But Four Attack Classes Slip Right Past It +4](https://ipregistry.co/blog/rpki-blind-spots)

#### What traceroute can and cannot show

You know traceroute from ch05: probes with increasing TTL, and each router that expires one answers with ICMP time exceeded. Applied to this unit's questions:

| Traceroute CAN show | Traceroute CANNOT show |
| --- | --- |
| The sequence of router addresses your probes actually crossed (the data path) | AS numbers directly; it prints addresses, and mapping addresses to ASes needs a separate lookup |
| Where probes stop or detour, such as ending inside the wrong network after a hijack | Which prefix announcement or AS path BGP *selected* (the control plane's reasoning) |
| An unexpected network on the way (a clue to a leak) | Business relationships (customer, provider, peer) |
|  | Silent hops (`* * *`) or hops hidden inside a tunnel |

One more catch: the link between two ASes is numbered from one side's address space, so the first address you see "in" the next network may be labeled with the *previous* network's ASN. Use traceroute to confirm *where packets went*; use BGP's own view (route collectors and looking-glass servers publish AS paths) to see *what was announced*.

### Contrasting Cases

| Case | What is announced | Origin correct? | Path follows export rules? | Effect | What stops it |
| --- | --- | --- | --- | --- | --- |
| **A. Normal announcement** | Campus's `/24` via RegionalISP | Yes | Yes | Traffic flows by each AS's policy | Nothing needed |
| **B. Origin hijack, more-specific** | AS64666 announces two `/25`s inside Campus's `/24` | **No** | n/a | /25s win by longest-prefix match; traffic redirected or blackholed | ROA with max length /24, enforced by ROV |
| **C. Route leak** | A customer re-announces provider-learned routes to a second provider | Yes | **No** | Traffic funnels through a small network; slowdowns or outages | Export filters; path checks such as ASPA (not ROV) |
| **D. Forged-origin hijack** | Attacker announces the `/24` with path `64666 64500` | Looks yes (forged) | n/a | Passes ROV; attracts traffic where the path looks shortest | Path validation; not stopped by origin checks alone |
| **Non-example** | A router fails and a link drops, so routes are withdrawn | n/a | n/a | An outage and re-convergence, but nobody lied | This is a *failure*, not an attack; check withdrawals in collector data |

The distinguishing questions are: *Is the origin ASN legitimate for this prefix?* and *Does the path respect customer/provider/peer export rules?* Cases B and D fail the first; C fails the second; the non-example fails neither.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Without looking back: describe, in order, what an announcement carries as it travels from Campus to HomeISP, and name what each AS adds. Then state the two things Backbone decides when it hears the prefix twice.
>
> > [!check]- Answer & Why  
> > The announcement carries the prefix, the AS path, and next hop. Campus starts the path as `64500`; each AS that passes it on prepends its own ASN (`64501 64500`, then `64502 64501 64500`). Backbone decides (1) which copy to **prefer**, by policy first (customer over peer) and path length second, and (2) where to **export** the chosen route, by the customer/peer/provider table. Policy first is why the longer customer route beat the one-AS peer route.

> [!question] Discrimination  
> A network's engineers see traffic to a major website suddenly arriving at a small, unrelated company, and the website's prefix appears in the routing table with a *different origin ASN*. Separately, another day, traffic crosses a small network with the *correct* origin ASN at the end of the path. Classify each as hijack or leak, and say whether a correctly enforced ROA would have stopped it.
>
> > [!check]- Answer & Why  
> > The first is a **hijack**: the origin ASN is wrong, which is exactly what ROV checks, so an enforced ROA would flag it invalid (unless it is a forged-origin attack, which would show the *right* origin). The second is a **leak**: the origin is right but the path violates export rules, so ROV cannot see it, since it only looks at the origin and prefix length. Defending against leaks needs path checks (such as ASPA) or export filters.

> [!question] Novel transfer  
> Campus has a ROA for `203.0.113.0/24` with max length /24. An attacker announces `203.0.113.0/24` with path `64666 64500`. A second attacker announces `203.0.113.0/25` with path `64667`. Which one does ROV catch, and why does the other get through? Which one wins on a network that does *not* enforce ROV?
>
> > [!check]- Answer & Why  
> > ROV catches the **/25** (origin AS64667 is not authorized, and /25 exceeds max length /24). The first announcement forges the authorized origin (`64500` at the end), so its origin and length both match the ROA and it is valid despite being fake. Without enforcement, the **/25 wins** wherever it spreads because longest-prefix match prefers the more specific route; the forged /24 only competes on policy and path length against the real route.

> [!question] Spiral link (ch01.it01 and ch04.it03)  
> (a) In the language of ch01.it01 (nodes, links, protocols), what is a node here, what is a link, and what is the protocol? (b) Campus announces two adjacent /24 blocks, `203.0.113.0/24` and `203.0.112.0/24`. Why might it announce a single `/23` instead, and what does that do to the other networks' tables?
>
> > [!check]- Answer & Why  
> > (a) A node is an AS (an organization's whole network), a link is a commercial relationship carried by a BGP session, and the protocol is BGP, with its own syntax (UPDATE messages), semantics (claims about reachability), and timing (announce and withdraw). (b) Two adjacent /24s can be aggregated into one /23 (512 addresses, $2^9$) by dropping one prefix bit, as in ch04.it03. Every other router then stores one entry instead of two, so tables stay smaller. The trade-off is that a /23 hides detail, and a more-specific /24 inside it could be hijacked unless ROAs and max length are set carefully.

### Retention Anchors

- **Primitives:** AS = one organization's network with one policy, named by a 32-bit ASN. Originating a prefix = being the AS at the end of the path that claims it. BGP = announcements and withdrawals of prefixes with an AS path (path-vector).
- **Causal edges:** Money → policy (customer > peer > provider) → route choice and export rules → paths that follow business, not geometry. Longest-prefix match → a more-specific prefix wins anywhere it spreads. ROA + enforced ROV → invalid origins and over-long prefixes dropped.
- **Refuted misconceptions:** Paths are *not* chosen by fewest hops or lowest latency; policy comes first and AS-path length is a tie-breaker. BGP does *not* verify ownership by default; RPKI is an optional add-on whose protection depends on others enforcing it, and it checks origin only (leaks and forged origins need other defenses).
- **Traceroute limits:** Shows the data path as router addresses; cannot give ASNs, selected announcements, or business relationships without outside data.
