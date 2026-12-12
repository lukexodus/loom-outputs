## The whole journey at low resolution (the skeleton narrative)

### Advance Organizer

**Where this sits.** The last five units gave you separate parts: packets that are stored and forwarded, four kinds of delay, layers that wrap data in headers, identifiers with different scopes, and the system-call boundary between your program and the kernel. This unit uses all of them in one continuous story, an HTTPS request from your program's memory to a server and back. The next unit (ch01.it07) shows how to observe such a story directly on the wire.

**Refreshers (one line each).**

- **Delays (it03):** each hop costs transmission, propagation, processing, and queuing time, so more hops or more round trips means a slower trip.
- **Layering (it04):** each layer wraps what the layer above gave it in its own header, and the receiver unwraps in reverse order.
- **Identifiers (it05):** a MAC names a device on one link, an IP names a place on the internet, a port names a process, and a hostname is a human-friendly name. DNS and ARP translate between them.
- **Kernel boundary (ch00.it06):** your program cannot touch the network hardware, so it makes system calls and the kernel does the work.
- **Spiral link (it02):** a router receives a whole packet, stores it, and then forwards it. We now ask what exactly it changes before forwarding.

**The problem this solves.** "The website won't load" hides at least six separate jobs. If you cannot say what the six are, in order, you cannot say which one broke. This unit builds a low-resolution skeleton of those six jobs. Later chapters zoom into one piece at a time, and every refinement attaches to this skeleton.

**By the end you can:**

- narrate the six phases of a web fetch from a blank page, naming the layer, identifier, and boundary in each
- say what a router changes per hop and what it leaves alone
- say which responsibilities belong to the two ends and which to each hop

**Defaults used throughout.** We use IPv4, assume nothing is cached, and assume no address translation along the path (a caveat appears later).

> [!question] Entry Prediction  
> You press Enter on `https://www.example.com/index.html`. Your browser starts with only that text. Before the first byte of the page can arrive, the laptop must learn or set up several things it does not have yet. Commit to a prediction before opening the answer:
>
> 1. List, in order, what the laptop must obtain or establish.
> 2. For each item, say which identifier it depends on (hostname, IP address, port, or MAC).

> [!check]- Answer & Why  
> **Expected order:**
>
> 1. **An IP address for the hostname.** The URL contains a name, which says *what*, but a packet needs an address, which says *where*.
> 2. **A connection** to that IP address on port 443. Both kernels must agree they are talking so bytes reach the right process in order.
> 3. **A shared secret key and the server's proof of identity.** The path crosses routers run by strangers, so the bytes must be unreadable to them.
> 4. **Only then, the request itself.**
>
> **Why this order:** each step needs the previous one. You cannot connect without an address, you cannot run a key exchange without a connection to carry it, and you should not send the request before it can be protected.
>
> The most common omissions are items 1 and 3, because browsers hide them. Nobody lists MAC addresses here, and that is correct at this resolution: MACs are rebuilt at every hop and never travel end to end.

### Concrete-to-Abstract Model

#### The concrete case: what one URL contains

The string `https://www.example.com/index.html` has three parts:

- **`https`** is the scheme. It tells the browser to use secured HTTP, and its default port is 443.
- **`www.example.com`** is the hostname. It is a name only, with no address and no route.
- **`/index.html`** is the path. It means something only to the server's HTTP software.

Our laptop has IP address `198.51.100.7`. The server will turn out to be `203.0.113.10`. Both come from ranges reserved for documentation examples. Between them sit three routers.

#### Phases 1–3: finding, reaching, protecting

**Phase 1, Resolve.** The browser asks the operating system (OS) for the address of `www.example.com`. The OS sends a small DNS query message to a DNS resolver, a server whose job is to look names up. The query goes to port 53 and travels in a lightweight transport protocol (UDP) that needs no setup. The answer is `203.0.113.10`.

- **Identifier:** hostname → IP address.
- **Boundary:** program → kernel through a system call, then out onto the first link.

**Phase 2, Connect.** The browser asks the kernel for a connection to (`203.0.113.10`, port 443). The kernel picks a temporary port for our side, say 50712. The two ends exchange a few small messages (the transport protocol TCP) so each side holds state: the other is there, it is ready, and byte counting starts from agreed positions. A conversation is thereby identified by four numbers: both IP addresses and both ports.

- **Boundary:** the system call hands the program a file descriptor, an integer handle to the kernel's connection state.

**Phase 3, Secure.** The secure protocol TLS runs over the new connection, in two parts:

- **Key agreement:** the two ends agree on a secret key using the modular-exponentiation idea (easy forward, infeasible to reverse). An eavesdropper who sees every message still cannot derive the key.
- **Identity proof:** the server presents a *certificate*, a signed identity document saying "this public key belongs to `www.example.com`." The client checks that the name matches and that the signer is one it trusts.

After this, all bytes are scrambled with the shared key, a stronger cousin of XOR with a key.

- **Identifier:** the hostname again, this time checked against the certificate.
- **Boundary:** typically none new. TLS runs inside the browser's own memory, and the kernel only ever sees scrambled bytes.

#### Phases 4–6: asking, answering, finishing

**Phase 4, Request.** The browser builds an HTTP request, which is plain text with CRLF line endings. A blank line ends the headers:

```text
GET /index.html HTTP/1.1
Host: www.example.com
(blank line)
```

TLS scrambles it, and the program hands the result to the kernel with `write()`. The hostname appears yet again in the `Host` header, because one server address can host many sites.

- **Identifier:** the path (plus the hostname in the `Host` header).
- **Boundary:** program memory → kernel → wire.

**Phase 5, Respond.** The server's HTTP software reads the request and replies with a status line (`HTTP/1.1 200 OK`), headers including `Content-Length` (a length prefix, so the reader knows where the body ends), a blank line, and the body. A large body is split across many packets. The transport layer reassembles them in order and re-sends any that were lost. Your program receives the result with `read()`.

- **Identifier:** the status code and length.
- **Boundary:** kernel → program memory, on both machines.

**Phase 6, Close.** Either side announces it is finished. Both kernels discard the connection state and the browser closes its file descriptor. Browsers often keep the connection open for the next request instead, but conceptually the conversation still ends here.

| # | Phase | Layer doing the work | Identifier in play | Boundary crossed |
| --- | --- | --- | --- | --- |
| 1 | Resolve | Application (DNS), carried by a transport protocol | hostname → IP | program → kernel (system call), then out the first link |
| 2 | Connect | Transport (TCP) | IP + port, both ends | system call yields a file descriptor; kernel holds the state |
| 3 | Secure | Between transport and application (TLS) | hostname checked against certificate | typically none new; scrambling happens in the program's memory |
| 4 | Request | Application (HTTP) | path, plus hostname in `Host` | `write()`: program → kernel → wire |
| 5 | Respond | Application (HTTP); transport reorders data | status code, length | `read()`: kernel → program, on both machines |
| 6 | Close | Transport | the same IP + port pairs | `close()` on the file descriptor; kernel discards state |

```mermaid
sequenceDiagram
    participant C as Client program and OS
    participant D as DNS resolver
    participant S as Web server
    Note over C,D: 1 Resolve
    C->>D: Where is www.example.com
    D-->>C: 203.0.113.10
    Note over C,S: 2 Connect
    C->>S: TCP setup to port 443
    S-->>C: TCP setup reply
    Note over C,S: 3 Secure
    C->>S: TLS hello and key material
    S-->>C: certificate and key material
    Note over C,S: 4 Request
    C->>S: GET /index.html
    Note over C,S: 5 Respond
    S-->>C: 200 OK and body
    Note over C,S: 6 Close
    C->>S: finished
    S-->>C: finished
```

TLS does not fit neatly into the five-layer picture. It sits on top of TCP and underneath HTTP, so which layer it "belongs" to depends on which model you use. That is a small, honest leak in the model.

#### What changes per hop, and what does not

Between the client and the server, the packet crosses four links and three routers. At each router the same routine runs:

1. Receive the whole frame (store-and-forward) and strip the link header.
2. Read the **destination IP address** and look up which neighbor is next.
3. Subtract 1 from **TTL** (Time To Live), a small counter in the IP header. If it reaches 0, the router discards the packet. This stops a packet circling forever if routes loop by mistake.
4. Build a **new link header**: the router's own MAC on the outgoing link as source, the next neighbor's MAC as destination.
5. Send the frame.

The next neighbor's MAC comes from ARP, which asks on that link "who owns this IP address?", unless the router already knows. A router has one MAC per link it connects to, so `R1a` faces the laptop and `R1b` faces Router 2.

```mermaid
flowchart LR
    C["Laptop 198.51.100.7"] -->|"link 1, TTL 64"| R1["Router 1"]
    R1 -->|"link 2, TTL 63"| R2["Router 2"]
    R2 -->|"link 3, TTL 62"| R3["Router 3"]
    R3 -->|"link 4, TTL 61"| S["Server 203.0.113.10"]
```

Here is the same request packet as it appears on each link:

| Hop | Link header (src → dst) | IP (src → dst) | Ports (src → dst) | TTL |
| --- | --- | --- | --- | --- |
| Laptop → R1 | MAC-C → MAC-R1a | 198.51.100.7 → 203.0.113.10 | 50712 → 443 | 64 |
| R1 → R2 | MAC-R1b → MAC-R2a | *unchanged* | *unchanged* | 63 |
| R2 → R3 | MAC-R2b → MAC-R3a | *unchanged* | *unchanged* | 62 |
| R3 → Server | MAC-R3b → MAC-S | *unchanged* | *unchanged* | 61 |

The destination MAC on hop 1 is Router 1's, not the server's. The MAC answers "who is next on *this* link?", while the destination IP answers "who is the final target?"

#### Who is responsible for what

| Question | Responsible | Why there |
| --- | --- | --- |
| Get this frame to the next neighbor | each hop (link layer) | only neighbors share the link |
| Choose which neighbor is next | each router (IP forwarding) | only the router knows its neighbors and routes |
| Repair lost, duplicated, or reordered bytes | the two endpoints (transport) | a router could pass a packet along and then crash, so only the ends can confirm that everything arrived |
| Confirm the right server; keep bytes secret | the two endpoints (TLS) | only the ends hold the key, and the middle is untrusted |
| Decide what the request *means* | the two endpoints (HTTP) | routers never run HTTP or TLS |

**The invariant.** Things that are *per-hop* (link header, TTL, next-neighbor choice) are rebuilt at every router. Things that are *end-to-end* (IP addresses, ports, TLS, HTTP, the bytes of the payload) are set at the ends and left alone in the middle. An ordinary router forwards using the destination IP address and nothing above it.

### Worked → Faded Practice + Misconception Repair

#### Worked example: reading a failure as a position in the story

A teammate pastes this from a terminal:

```text
$ curl https://www.example.com/index.html
curl: (6) Could not resolve host: www.example.com
```

**Step 1: What was the tool doing?** curl is the application, and the message names a *hostname*. It mentions no IP address, no port, and no connection.

**Step 2: Where does that sit in the six phases?** The first thing curl needs is an IP address, and the message says it could not get one. That is phase 1.

**Step 3: What does that rule out?** Nothing after phase 1 started. There was no connection attempt (phase 2), because a connection needs an address. There was no TLS exchange (phase 3) and no HTTP text (phase 4), because those ride on the connection. No packet addressed to the web server was ever sent.

**Step 4: What does the message *not* tell you?** The cause. Several different causes would print this same message:

- the name does not exist in DNS (an application-level cause)
- the resolver is unreachable (a network-path cause)
- the laptop's very first link cannot carry anything (a lowest-level cause)

The message reports the *earliest broken promise*, not the layer that caused it. A lower-layer failure surfaces as a failure of the first phase that needed it. Later chapters teach how to separate these causes.

The same reasoning applies to two more messages (exact wording varies by curl version):

| What the tool says | Phase | Promise that broke | Phases that must have worked |
| --- | --- | --- | --- |
| `curl: (7) Failed to connect ... port 443: Connection refused` | 2 Connect | "something at this IP and port accepts connections" | 1. Someone at the far end explicitly answered "no", which also shows packets travel in both directions. |
| `curl: (60) SSL certificate problem: certificate has expired` | 3 Secure | "this really is `www.example.com`, and the proof is current" | 1 and 2. The connection itself worked. |

> [!question] Faded step  
> Now you do the reasoning. Running `curl -i https://www.example.com/missing.html` prints the lines below, and the shell reports exit status 0 (success):
>
> 
>
```text
HTTP/1.1 404 Not Found
Content-Type: text/html
Content-Length: 153
```
>
> (a) Which phases must have completed? (b) Which promise broke, and at which layer? (c) Why does curl report success?

> [!check]- Answer & Why  
> **(a)** Phases 1 through 5 all completed. A well-formed HTTP response can only arrive if the name resolved, the connection opened, TLS finished (the URL is `https`), and the request reached the server and was understood well enough to answer. The response itself is the evidence.
>
> **(b)** The broken promise is at the top layer, HTTP semantics: the server understood the request and says no document exists at that path. Everything below delivered perfectly. Re-sending packets or checking cables would change nothing, because the network did its job.
>
> **(c)** curl's job is to carry a request and return the response. A 404 is a valid response, so curl exits 0 unless you ask it to treat HTTP errors as failures. "Delivered a valid answer" and "got the answer you wanted" are different questions at different layers.

#### Misconception repair

**Misconception 1: "The client and server are joined by a single direct link."**  
The hop table refutes it two ways. On hop 1 the destination MAC belongs to Router 1, so the server is not even on the laptop's link. The TTL falling from 64 to 61 is a counter of the three routers in between. The illusion comes from the interface: `write()` and `read()` on one file descriptor hide the path completely (interface vs implementation). The path leaks through anyway, because each hop adds its own delays, and a router that stores the whole packet before forwarding adds latency per hop.

**Misconception 2: "Routers rewrite the source and destination IP addresses at every hop."**  
Look at the IP and port columns in the table: they never change. What changes is the link header, which also has "source" and "destination" addresses (MACs), and the TTL. If routers rewrote the destination IP, no later router would know the packet's final target. If they rewrote the source IP, the server would not know whom to reply to.

There is one deliberate exception. A **NAT gateway** (network address translation), typically at the edge of a home network, rewrites addresses on purpose, once, and remembers the mapping so replies can be translated back. It is a special device doing a special job, not what ordinary routing does at every hop. Our example assumed none was present.

### Exit Check (Production & Transfer)

> [!question] Question 1: Production  
> From a blank page, narrate one HTTPS request from your program's memory to the server and back. For each of the six phases, name the layer, the identifier in play, and the boundary crossed.

> [!check]- Answer & Why
>
> 1. **Resolve:** application-layer DNS. The hostname becomes an IP address. The program makes a system call and the kernel sends the query out.
> 2. **Connect:** transport (TCP). The IP + port pairs identify the conversation. A system call yields a file descriptor, and both kernels hold connection state.
> 3. **Secure:** TLS, between transport and application. The hostname is checked against the certificate and a shared key is agreed. No new kernel boundary is crossed, since scrambling happens in the program's memory.
> 4. **Request:** application-layer HTTP. The path and `Host` are written as text, scrambled, and passed through `write()` into the kernel and onto the wire.
> 5. **Respond:** HTTP status, headers, and body. The transport layer reorders and repairs data, and `read()` moves it from kernel to program memory.
> 6. **Close:** both kernels discard the connection state and the file descriptor is closed.
>
> **Why this form:** the order follows dependencies (no address, no connection, no key, no request). Each phase pairs a layer with the identifier it relies on and the boundary where responsibility passes to someone else.

> [!question] Question 2: Transfer (hops)  
> A fourth router is added to the middle of our path, so there are now four routers and five links. The sender still starts with TTL 64.  
> (a) What TTL does the server see?  
> (b) How many link headers are built in total over the trip?  
> (c) Which fields reach the server byte-for-byte identical to what the laptop sent?  
> (d) On the *original* three-router path, a sender sets TTL to 3. Where does the packet die?

> [!check]- Answer & Why  
> **(a)** 60. Each of the four routers subtracts 1: $64 - 4 = 60$.
>
> **(b)** Five, one per link. The laptop builds the first and each router builds the next.
>
> **(c)** The source and destination IP addresses, the ports, and the payload. These are end-to-end fields, and routers neither need nor are permitted to change them.
>
> **(d)** At Router 3. Router 1 takes 3 down to 2, Router 2 takes 2 down to 1, and Router 3 takes 1 down to 0 and discards the packet. The TTL hits zero before the final hop, so the server never sees it. This shows TTL is a per-hop counter: the number of routers crossed is what drives it.

> [!question] Question 3: Transfer (delay)  
> A page is 100 ms away by round trip (to the DNS resolver and to the web server alike). Assume nothing is cached, TLS needs one round trip, and server processing time is zero. Roughly how long after pressing Enter does the first byte of the response arrive? What changes if the browser reuses an already-open connection for a second request?

> [!check]- Answer & Why  
> Each of the first four phases costs about one round trip:
>
> - resolve: 1
> - connect: 1
> - secure: 1
> - request → first response byte: 1
>
> That is $4 \times 100\ \text{ms} = 400\ \text{ms}$ before the first byte, purely from the phase structure. With a connection reused, phases 1 to 3 are already done, leaving $1 \times 100\ \text{ms} = 100\ \text{ms}$.
>
> **Why it matters:** round-trip count, not bandwidth, dominates small requests. This is why browsers keep connections open and cache DNS answers. It applies the delay ideas from it03 to the phase structure.

### Retention Anchors

**Core primitives**

- The six phases: **Resolve → Connect → Secure → Request → Respond → Close.**
- Each phase pairs a layer, an identifier, and a boundary.
- A conversation is identified by four numbers: both IPs and both ports.
- Per hop: link header (source and destination MAC) and TTL. End to end: IP addresses, ports, TLS, HTTP, payload.

**Causal edges**

- No IP address → no connection. No connection → no key exchange. No key → no protected request.
- Every router decrements TTL and rebuilds the link header. That is why the TTL counts hops and why the first destination MAC is the router's.
- Only the ends can confirm that data arrived correctly and securely, so reliability, secrecy, and meaning live at the ends.
- A failure message names the earliest broken promise, not necessarily the layer that caused it.

**Boundary conditions**

- A cached DNS answer skips phase 1, and a reused connection skips phases 2 and 3 for later requests.
- Plain HTTP (no `s`) has no Secure phase.
- A NAT gateway deliberately rewrites addresses at the network edge, which is the exception to "IPs never change."
- TLS has no tidy slot in the five-layer picture, which is a small leak in the model.
- An HTTP error such as 404 means the network worked and the application said no.

**Looking ahead.** The next unit (ch01.it07) shows how to observe these phases directly as packets, replacing inference from error messages with evidence.
