## The DNS hierarchy and recursive resolution

### Advance Organizer

You have met three identifier scopes: MAC addresses (one link), IP addresses (the internet), and ports (a process). A fourth scope, the **hostname**, exists for humans: `www.example.com` is easy to remember, but a router cannot forward a packet to it. Routers only understand IP addresses.

In the web-fetch phases you learned (resolve, connect, secure, request, respond, close), **resolve** is the first one. Nothing else can start until it finishes, because the connect phase needs a destination IP address. This unit explains how a hostname becomes an address.

In the previous unit, DHCP delivered the address of a **DNS server** to your host along with its own address, mask, and gateway. That delivered server is the one your computer will ask, and this unit explains what it does with the question.

Two refreshers:

- **UDP** is a minimal datagram transport: no handshake, no retransmission, boundaries kept. Name questions are small and fit in a single datagram, which is why UDP suits them.
- **Names, addresses, ports, and routes** answer different questions: a name says *what*, an address says *where*, and a route says *how to get there*. DNS is the system that maps a name to an address.

This unit introduces four ideas (hierarchical namespace and zones, three kinds of resolver behavior, and caching with TTLs), plus one supporting term (the **name server**, defined below). It deliberately leaves the format of the messages for the next unit.

> [!question] Entry Prediction  
> Suppose a brand-new computer, whose memory holds no earlier answers, asks its configured DNS server for `www.example.com`. About how many separate servers do you think must be consulted, and which one do you think holds the final answer?
>
> - (a) One: a single giant server that knows every name on the internet.
> - (b) Three or more, each knowing only part of the answer.
> - (c) Thousands: every server on the internet is asked until one replies.
>
> Commit to a guess before you read on.
>
> > [!check]- Answer & Why  
> > **(b).** The knowledge is split across a tree of servers, so a lookup from nothing walks down the tree: one server that knows the top of the tree, one that knows the `.com` level, and one that is responsible for `example.com` itself and holds the final answer. (a) fails because no single machine could hold, update, and serve every name on earth. (c) fails because the tree tells the asker exactly where to go next, so there is no need to ask at random.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: finding a person in a large country

Imagine you want to reach "Dr. Reyes at the cardiology clinic of St. Luke's hospital in Quezon City." You do not own a directory of every person in the country. You do this instead:

1. You call a national operator who knows only which *city* directories exist. The operator says "call the Quezon City directory."
2. The city directory knows only which *institutions* exist. It says "call St. Luke's switchboard."
3. St. Luke's switchboard knows its own staff and gives you Dr. Reyes's extension.

No one in the chain knew everything. Each knew **who to ask next**, and only the last one knew the real answer. DNS works this way.

#### Representational: the tree of names

A hostname is read **right to left**, and each dot-separated piece is called a **label**.

```mermaid
graph TD
    R["root (the empty label, written as a trailing dot)"]
    R --> COM[".com"]
    R --> ORG[".org"]
    R --> PH[".ph"]
    COM --> EX["example.com"]
    COM --> OTH["other.com"]
    EX --> WWW["www.example.com"]
    EX --> MAIL["mail.example.com"]
```

Read the diagram top-down. The **root** is the single top of the tree. Directly under it are the **top-level domains** (TLDs), such as `.com`, `.org`, and `.ph`. Under `.com` sit names that organizations registered, such as `example.com`. Under those, the organization creates whatever names it likes, such as `www.example.com`.

#### Abstract: zones and name servers

A **zone** is one contiguous piece of the tree that a single administrator is responsible for. A **name server** is a program that answers questions about names in the zones it is responsible for. A name server that holds the real, final data for a zone is called **authoritative** for that zone.

The tree gives three levels of authority in our example:

| Level | Zone it is responsible for | What it actually knows |
| --- | --- | --- |
| Root | the top ("."), the root zone | Which servers handle each TLD |
| TLD | `com` | Which servers handle each registered name under `.com` |
| Authoritative | `example.com` | The real data for names inside `example.com` |

Notice the pattern: **the root and TLD levels hold directions (referrals), and the authoritative level holds answers.** A **referral** is a reply that says "I don't have it, but these servers are closer; ask them."

> [!question] Check Your Understanding (Representational)  
> Using the table above, which kind of server would be the one to ask if you want the final data for `mail.example.com`, and which kind could only point you onward?
>
> > [!check]- Answer & Why  
> > The **authoritative** server for `example.com` holds the real data, because `mail.example.com` lies inside that zone. The root and `com` servers could only point onward: the root knows who handles `com`, and the `com` servers know who handles `example.com`. Neither stores data about individual hosts inside someone else's zone, which is what keeps each server's job small.

---

### First-Principles Mechanism & Misconceptions

#### Three different jobs

Three kinds of program take part, and confusing them is the root of most DNS misunderstandings.

- **Stub resolver:** a small piece of code inside your operating system. It does no hunting. It sends one question, "what is the address of `www.example.com`?", to the DNS server your DHCP lease supplied, and waits. It is called a stub because it is deliberately minimal. Applications reach it through ordinary library calls, which in turn use the same socket machinery from the sockets-API unit: the stub opens a UDP socket (a file descriptor), sends a datagram, and reads the reply.
- **Recursive resolver:** a server, usually run by your ISP, your organization, or a public provider, that accepts your question and takes responsibility for finding the full answer. It does the hunting on your behalf.
- **Authoritative server:** the server described earlier, which holds the final data for a zone.

The word **recursive** describes your relationship to the resolver: you ask once and get back either a final answer or a failure. The word **iterative** describes what the resolver does next: it asks each server in turn, and each server answers with either the data or a referral, never doing further hunting itself. The resolver follows the referrals one by one.

#### Worked Example: a cold-cache lookup, step by step

"Cold cache" means the resolver has stored nothing from earlier lookups. We follow one question: **what is the address of `www.example.com`?**

```mermaid
sequenceDiagram
    participant S as Stub (your OS)
    participant R as Recursive resolver
    participant Root as Root server
    participant T as .com TLD server
    participant A as example.com authoritative
    S->>R: Q1: address of www.example.com?
    R->>Root: Q2: address of www.example.com?
    Root-->>R: Referral: ask the .com servers
    R->>T: Q3: address of www.example.com?
    T-->>R: Referral: ask the example.com servers
    R->>A: Q4: address of www.example.com?
    A-->>R: Answer: the IP address, valid for a stated time
    R-->>S: Final answer
```

| Step | Who asks whom | Reply | Why this step happens |
| --- | --- | --- | --- |
| 1 | Stub → recursive resolver | (waits) | The stub is minimal and hands the whole job to the resolver. |
| 2 | Resolver → a root server | Referral to the `.com` servers | The resolver knows the root servers' addresses in advance (shipped with its software), so the walk can start without any lookup. |
| 3 | Resolver → a `.com` server | Referral to the `example.com` servers | The root said where `.com` lives; `.com` knows which servers each registered name under it uses. |
| 4 | Resolver → an `example.com` server | The final address | This server is authoritative for the zone containing `www`. |
| 5 | Resolver → stub | The final address | The resolver completes the promise made in step 1. |

Two messages the resolver sent went to servers that returned no data at all. They still did useful work: each narrowed the search to a smaller part of the tree.

The question text the resolver sent was the same all three times. The change from step to step was **who** received it.

#### Caching and TTLs

Repeating this four-party walk for every lookup would be slow and would overload the root servers. DNS avoids that with **caching**: a stored copy of an earlier answer, reused instead of asking again.

Every answer carries a **TTL** (time to live), a number of seconds that the data's owner declares the copy may be kept. When a copy has been kept for its full TTL, it **expires** and is discarded, and the next question triggers a fresh lookup. This is the same idea as an ARP neighbor cache timing out, applied to names.

(Do not confuse this with the IP header's TTL field. That one counts router hops; this one counts seconds.)

**Caching happens at every level**, not just one:

- The recursive resolver caches final answers *and* the referrals it received (for example, "the `.com` servers are at these addresses").
- The stub resolver or operating system may keep a small cache of its own.
- Applications such as browsers often keep their own short-lived copy as well.

Because the resolver caches the `.com` referral, a *second* lookup for `mail.example.com` does not need to ask the root at all: the resolver already knows who handles `.com`, so it starts at step 3. A lookup for `news.other.org` after that would still skip the root, because the root's referral for `org` would be cached, and in the common case it begins with the `org` servers or fewer steps.

#### Worked prediction with TTLs

Say the final answer for `www.example.com` arrived with a TTL of 300 seconds, and the `.com` referral arrived with a TTL of 172,800 seconds (two days).

- A second lookup 60 seconds later: the resolver answers **instantly from cache**; no outside queries.
- A lookup 400 seconds later: the answer has expired, but the `.com` referral has not, so the resolver skips the root and asks the `.com` server (step 3), then the authoritative server (step 4).
- A lookup 3 days later: both have expired, so the resolver repeats the full walk from the root.

The cost of each lookup falls out of **which cached pieces are still alive**.

> [!question] Faded Example  
> Using the same TTLs (final answer 300 s, `.com` referral 172,800 s), a resolver completes a cold lookup for `www.example.com`. Ten minutes (600 s) later, a user asks it for `www.example.com` again. Which servers does it query, in order?
>
> > [!check]- Answer & Why  
> > The `.com` TLD server, then the `example.com` authoritative server, and **not** the root. After 600 s the 300-second answer has expired, so a new lookup is needed. But the `.com` referral lives for two days, so the resolver already knows where `.com` is served and can skip the root. The authoritative server is asked last because only it holds the real data.

---

#### Misconception 1: "My computer asks the root servers directly for every lookup."

> [!question] Predict  
> If your own computer queried the root servers for every name you visit, roughly what would happen to the root servers as hundreds of millions of devices browse, and what would each page load cost you in delay?
>
> > [!check]- Refute & Repair  
> > **Refute:** The root servers would be buried in traffic, and every lookup would add several network round trips before any page could start loading. Neither happens, because your computer never walks the tree. It sends one question to its configured recursive resolver and waits.
> >
> > **Repair:** The correct model has three layers of "who asks whom." The *stub* asks one resolver. The *resolver* walks the tree, but only for what its cache cannot answer. The root is consulted rarely, because referrals like "`.com` is served by these servers" stay cached for days. The root's job is to give a few directions to the resolvers of the world, not to answer your lookups.

#### Misconception 2: "DNS changes reach everyone instantly."

> [!question] Predict  
> The owner of `example.com` changes the address of `www.example.com` at 10:00. A resolver cached the old address at 9:58 with a TTL of 3,600 seconds. When does that resolver start returning the new address?
>
> > [!check]- Refute & Repair  
> > **Refute:** Not at 10:00. The resolver holds a stored copy and has no reason to ask again until that copy expires, at about 10:58 (3,600 s after 9:58). Nobody pushes the change out; the authoritative server just answers differently when next asked.
> >
> > **Repair:** A change spreads **as old copies expire**. Different resolvers cached at different moments, so different users see the new address at different times, anywhere from immediately (resolvers with no copy) up to one full TTL later. This is why operators who plan a move often **lower the TTL in advance**: once the long-lived copies have expired, every cache is refreshing in minutes, and the change spreads quickly. The tradeoff is more query traffic while the TTL is short.

---

### Contrasting Cases

| Case | What it shows | Servers queried (in order) | Key lesson |
| --- | --- | --- | --- |
| **A. Cold cache:** first-ever lookup of `www.example.com` | Full tree walk | Root → `.com` → `example.com` authoritative | Each referral narrows the search; only the last server gives data. |
| **B. Warm cache:** same name 60 s later (TTL 300 s) | Cache hit | None | The resolver answers from stored data without any outside traffic. |
| **C. Partial cache:** a *different* name, `mail.example.com`, 60 s later | Reuse of referrals | Only the `example.com` authoritative server | The `.com` and `example.com` referrals are cached, so the resolver goes straight to the authoritative server. |
| **Non-example:** a stub asks the root directly | Not how it works | n/a | The stub never walks the tree. A request sent to a root server would receive only a referral, not data, so the stub would have to do the resolver's job itself. |

What the three real cases share: **every lookup begins at the deepest point the cache already covers.** The non-example fails because it removes the recursive resolver, the one party that is built to follow referrals and keep their results.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From a cold cache, list the queries a recursive resolver makes to resolve `www.example.com`, and say what each server returns. Then state what the stub resolver contributes.
>
> > [!check]- Answer & Why  
> > The resolver asks (1) a root server, which returns a **referral** to the `.com` servers; (2) a `.com` server, which returns a **referral** to the `example.com` servers; (3) an `example.com` authoritative server, which returns the **address**. The stub contributes only the single initial question to the resolver (and receives the final answer); it never contacts the root, the TLD, or the authoritative server itself. The walk is the resolver's job, which is why it is the one that caches the referrals.

> [!question] 2. Discrimination  
> A resolver's cache holds: the `.com` referral (about 2 days left) and nothing else. A user asks for `www.example.com`. Another user, on the same resolver, asks for `www.example.org`. Which queries does each need, and why do they differ?
>
> > [!check]- Answer & Why  
> > The first needs the `.com` server and then the `example.com` authoritative server (**no root query**, because the `.com` referral is cached). The second needs the **root** (to learn who serves `.org`, which is not cached), then an `.org` server, then the `example.org` authoritative server. The difference comes entirely from which referrals the cache already holds, since `.com` is known and `.org` is not.

> [!question] 3. Novel transfer  
> A company lowers the TTL of its web server's address from 86,400 s (one day) to 60 s a week before moving the server to a new IP address, then switches the address and later raises the TTL again. Explain why lowering the TTL *first* makes the move smoother, and what it costs.
>
> > [!check]- Answer & Why  
> > Resolvers that cached the old address would keep using it for up to a full day after the switch. By lowering the TTL a week early, every cached copy has been replaced by one that expires within 60 seconds, so after the switch almost every resolver picks up the new address within about a minute. The cost is that, during the low-TTL period, resolvers re-ask the authoritative server far more often, which raises load and adds the occasional lookup delay for users. The company accepts this temporarily and raises the TTL again once the move is done.

> [!question] 4. Spiral link: sockets API  
> The stub resolver is part of your operating system, yet it needs the network. Using what you know about the sockets API as an application's contract with the kernel, describe in two or three steps how the stub might send a question to the resolver and read the reply. Which transport does it use, and which part of the contract tells it a reply never came?
>
> > [!check]- Answer & Why  
> > It creates a **UDP socket** (the kernel returns a file descriptor), sends a datagram containing the question to the resolver's address and port (using the address from the DHCP lease), and then reads from the socket to receive the reply datagram. UDP is used because the question and answer are small and a datagram keeps its boundary. UDP offers no retransmission, so the contract gives the stub no promise that an answer will arrive: it must set its own **timeout** and, if the read returns nothing in time, send the question again or try another server. That timeout is the stub's own responsibility, not something the transport provides. (The next unit looks at the actual bytes of these messages.)

---

### Retention Anchors

- **Primitives:** hostname = labels read right to left; zone = one administrator's piece of the tree; name server = program that answers about its zones; authoritative = holds the real data; referral = "ask these servers instead."
- **Three roles:** stub (asks once, hands off) → recursive resolver (walks the tree, remembers results) → root / TLD / authoritative (give referrals, then the final data).
- **Causal edges:**
  - The tree is split into zones, so no server has to know everything.
  - Each referral narrows the search, so a cold lookup costs three server visits: root, TLD, authoritative.
  - Caching makes the *next* lookup start at the deepest already-known point, so repeat lookups are cheap or free.
  - TTL is the owner's chosen limit on how long a cached copy may be reused, so changes spread only as old copies expire.
- **Refuted misconceptions:**
  - ~~"My computer asks the root for every lookup."~~ The stub asks one resolver; the resolver rarely needs the root because referrals stay cached for days.
  - ~~"DNS changes reach everyone instantly."~~ Changes appear as cached copies expire, anywhere up to one TTL later.
- **Next:** what the question and answer actually look like on the wire (ch10.it03).
