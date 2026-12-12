## Intermediaries: proxies, CDNs, and load balancers

### Advance Organizer

**Where this fits.** So far we have drawn the web as one line, a client on the left and a server on the right. That is the skeleton from chapter 1: resolve, connect, secure, request, respond, close. Real sites put machines in the middle, and each one changes the answer to "who is on the other end of my connection?" This unit redraws the line with those middle boxes.

**Two refreshers.** Last unit, persistent connections let one TCP (and TLS) connection carry many requests, and HTTP/2 and HTTP/3 multiplex streams over it. Earlier, NAT rewrote the address and port in packets using a translation table, so a server saw the NAT's address instead of the real host's.

**Vocabulary, pre-trained:**

- **Origin:** the server that actually owns the content or runs the application.
- **Intermediary (proxy):** a machine between client and origin that receives an HTTP request and passes it onward. It acts as a *server* toward one side and a *client* toward the other.
- **CDN (content delivery network):** many intermediaries called *edges*, spread around the world, each close to some users and keeping cached copies of responses.
- **Load balancer:** an intermediary that spreads incoming work across several identical origin servers.

**The four ideas this unit introduces:**

1. Forward vs reverse proxy, and TLS termination.
2. Layer-4 vs layer-7 load balancing, and health checks.
3. Preserving client identity (`X-Forwarded-For`, the PROXY protocol).
4. Hop-by-hop vs end-to-end headers.

**Problem solved.** One origin machine cannot serve the whole planet, survive its own failures, or hold every certificate safely. Intermediaries buy speed, capacity, and protection. The price is that the simple picture of "one connection from browser to server" stops being true.

> [!question] Entry Prediction  
> You open `https://shop.example/cart`. The path is: your browser → a CDN edge → a load balancer → the origin application server. Commit to two guesses before reading on. (1) How many separate TCP connections carry this one request? (2) The origin writes the peer address of each incoming connection into its access log. Which address does it log, and why?

> [!check]- Answer & Why  
> (1) Three: browser↔edge, edge↔load balancer, load balancer↔origin. Each intermediary must read the request, so it ends the connection it received and opens a new one to send the request onward. (2) The *load balancer's* address, not yours. A connection's peer address is whoever is on the other end of *that* connection, and the origin's only connection is with the box directly in front of it. The rest of this unit explains why and how the real client address can still be recovered.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one click with real addresses

We use documentation-reserved addresses. The client is `203.0.113.50` (ephemeral port 51514). The CDN edge is `198.51.100.10`, and its outgoing traffic uses `198.51.100.11`. The company's load balancer is public `192.0.2.20` and private `10.0.0.5`. The origin app is `10.0.1.21:8080`.

1. DNS: `shop.example` is a CNAME to the CDN's name, so resolution returns the *edge's* address, `198.51.100.10`. The browser never learns the origin's address.
2. The browser runs TCP and TLS with the edge, then sends `GET /cart` with `Host: shop.example` and a session cookie (shown as HTTP/1.1 text for readability).
3. The edge decrypts and reads the request. A personal cart is not cacheable, so it opens a **new** TCP and TLS connection to `192.0.2.20` and sends a **new** request.
4. The load balancer decrypts, reads the request, picks a healthy origin, and sends a third request over plain HTTP to `10.0.1.21:8080`.
5. The response retraces the path, written onto each connection in turn.

#### Representational: the three conversations

```mermaid
flowchart LR
  C["Browser<br/>203.0.113.50"] -- "Conn A: own TCP + own TLS<br/>cert shown: shop.example" --> E["CDN edge<br/>198.51.100.10"]
  E -- "Conn B: own TCP + own TLS<br/>edge is the TLS client" --> L["Load balancer<br/>192.0.2.20 / 10.0.0.5"]
  L -- "Conn C: own TCP, plain HTTP" --> O["Origin app<br/>10.0.1.21:8080"]
```

|  | Conn A | Conn B | Conn C |
| --- | --- | --- | --- |
| Who connects → who listens | browser → edge | edge → load balancer | load balancer → origin |
| Source IP the listener sees | 203.0.113.50 | 198.51.100.11 | 10.0.0.5 |
| TLS | session 1, certificate for `shop.example` | session 2, certificate from the load balancer | none (plain HTTP) |
| `Host` header (typical) | `shop.example` | `shop.example` (usually copied) | `shop.example` (copied) |
| `X-Forwarded-For` in the request | absent | `203.0.113.50` | `203.0.113.50, 198.51.100.11` |

#### Abstract: the invariant

> **Each receiver knows only (a) the peer of its *own* connection, plus (b) whatever the previous hop chose to write into the message.**

Everything else, including sequence numbers, windows, TLS keys, and certificates, is private to one connection. Whether method, path, headers, and body survive a hop is a *copying decision* by the intermediary, not a property of the network.

### First-Principles Mechanism & Misconceptions

#### Worked Example 1: what does the origin know?

Given the table above, the origin receives on Conn C a request with `X-Forwarded-For: 203.0.113.50, 198.51.100.11`.

1. **Peer address.** The origin's `accept()` returns the peer of the connection it accepted: `10.0.0.5`. That is the load balancer, not the user.
2. **Header content.** Each proxy appended the address of the peer *it* saw. The edge saw the client (`203.0.113.50`). The load balancer saw the edge (`198.51.100.11`).
3. **Whom to trust.** The origin trusts `10.0.0.5` (its own balancer) and knows the CDN's published address ranges. It reads the list **right to left**. `198.51.100.11` is a trusted CDN address, so skip it. `203.0.113.50` is not a trusted proxy, so that is the client.
4. **Why right to left.** Suppose an attacker's browser sends `X-Forwarded-For: 1.2.3.4`. The header becomes `1.2.3.4, 203.0.113.50, 198.51.100.11`. Walking from the right still stops at `203.0.113.50`. The forged entry sits to the left of the first untrusted address and is ignored. Only entries written by hops *you control or trust* are believable, and those are always on the right.

#### Worked Example 2: hop-by-hop vs end-to-end headers

The edge receives this on Conn A:

```
POST /checkout HTTP/1.1
Host: shop.example
Connection: keep-alive
Keep-Alive: timeout=5
Content-Type: application/json
Transfer-Encoding: chunked
Cookie: session=abc123
```

- **End-to-end** headers describe the message or the client for the *final* recipient, and a proxy forwards them: `Host`, `Content-Type`, `Cookie`.
- **Hop-by-hop** headers describe only *one connection*. `Connection` and `Keep-Alive` say how long Conn A may stay open, which means nothing for Conn B, so the edge removes them and applies its own policy for B.
- `Transfer-Encoding: chunked` is also hop-by-hop. It is the *framing* for this connection. The edge reassembles the body and re-frames it for B, with `Content-Length` or its own chunking. Framing is decided per hop, even though the body bytes arrive intact.

Other hop-by-hop names are `TE`, `Upgrade`, `Trailer`, `Proxy-Authorization`, and `Proxy-Authenticate`. HTTP/2 and HTTP/3 forbid connection-specific headers entirely, because their framing and connection management are built into the protocol.

> [!question] Faded Example 1 (L4 balancer and the PROXY protocol)  
> An **L4 balancer** at `192.0.2.30` fronts an origin at `10.0.1.40:8443`. It is in TCP-proxy mode with TLS *passed through* untouched. The client is `203.0.113.50:51514`. Steps 1 and 2 are done for you.
>
> 1. *Connections:* two TCP connections, client↔balancer and balancer↔origin. The TLS session runs end to end through both, because the balancer never decrypts.
> 2. *Origin's `accept()` peer:* `192.0.2.30`.
> 3. Can this balancer add an `X-Forwarded-For` header? Why or why not?
> 4. PROXY protocol v1 is enabled. Write the single text line the balancer sends on the second connection before any other byte.

> [!check]- Answer & Why  
> 3. No. The HTTP request is inside TLS, which is encrypted to the origin, and the balancer holds no key. It cannot read or edit it. 4. `PROXY TCP4 203.0.113.50 192.0.2.30 51514 443\r\n`. This is a small header written at the very start of the byte stream, before the TLS ClientHello bytes. It is framed by a CRLF delimiter, and its fields are source address, destination address, source port, destination port. The origin must be configured to expect it and to accept it only from trusted balancers. If the sender doesn't send it, or the receiver doesn't expect it, the first bytes are misparsed.

> [!question] Faded Example 2 (forward proxy tunnel)  
> A laptop is configured to use a corporate **forward proxy** at `10.9.0.2`. It opens `https://shop.example`. The proxy is *not* inspecting traffic. Without looking back, answer: (a) How many TCP connections exist, and between whom? (b) What source IP does shop.example's server see? (c) Whose certificate does the browser validate? (d) Can the proxy read the URL path?

> [!check]- Answer & Why  
> (a) Two: laptop↔proxy, and proxy↔shop.example's server. The laptop first sends `CONNECT shop.example:443 HTTP/1.1`, a method asking the proxy to open a raw tunnel. The proxy opens the second connection and replies `200`, then copies bytes both ways. (b) The proxy's public address. The laptop's private address never leaves the company. (c) The *origin's* own certificate, because TLS runs end to end *through* the tunnel. (d) No. It sees only the hostname and port in the CONNECT line, and everything after is encrypted. If the company ran an *inspecting* proxy, it would terminate TLS and present its own certificate, which the laptop would accept only if the company's root were installed in its trust store.

#### Why intermediaries must end connections

To cache, route by path, or add headers, a box must *read* the HTTP request. Those bytes ride inside TLS, inside an ordered TCP byte stream. A router in the middle only forwards packets and does not reassemble streams. Reassembly happens only at a connection's endpoint. So to read HTTP the box must become a TCP endpoint, and to read inside TLS it must hold the key and become a TLS endpoint, which is **TLS termination**. It then needs a new connection to send the request onward.

**Consequences.** Loss on Conn A is repaired by the browser and edge alone, and the origin never sees it. Lifetimes differ too: Conn A may close after one page while Conn B stays open and carries other users' requests, which is the persistent-connection reuse from last unit. An edge near the user can answer the nearby leg quickly and keep warm, reusable connections on the far leg.

#### Forward vs reverse, and the three TLS stances

|  | Forward proxy | Reverse proxy |
| --- | --- | --- |
| Acts on behalf of | clients | servers |
| Who knows it exists | the client is configured to use it | the client usually does not know |
| Typical purposes | filtering, egress control, shared caching | CDN edge, load balancing, certificate holder |
| HTTPS handling | usually a `CONNECT` tunnel | terminates TLS (it holds the site's certificate) |

A reverse proxy has three TLS stances:

- **Terminate and forward plain:** it decrypts and sends plaintext on the inside network (Conn C above).
- **Terminate and re-encrypt:** it decrypts, then opens a new TLS session to the origin (Conn B above).
- **Pass through:** it forwards the encrypted bytes untouched, so TLS ends at the origin and the box cannot read HTTP.

#### Layer 4 vs layer 7, and health checks

|  | L4 balancer | L7 balancer |
| --- | --- | --- |
| Decides using | addresses and ports (at most the SNI name in a cleartext ClientHello) | the parsed HTTP request: `Host`, path, headers, cookies |
| Unit of choice | a whole TCP connection | each request |
| Reads or edits HTTP? | no | yes (can add `X-Forwarded-For`) |
| Can mint HTTP status codes? | no, it only forwards, drops, or resets | yes |
| Backend connection reuse | none | pooled (many users' requests share connections) |

**Boundary condition.** Some L4 balancers *forward packets* with rewriting, much like NAT, so there is only one TCP connection end to end. Others act as a TCP proxy (two connections). The "request equals three connections" model depends on the box being a proxy.

A **health check** is a probe the balancer sends to each backend on a timer. An L4 check asks "does a TCP connect succeed?" An L7 check asks something like "does `GET /healthz` return 200?"

| State | Event | Next state |
| --- | --- | --- |
| healthy | probe fails or times out (e.g., 3 in a row) | unhealthy (removed from rotation) |
| unhealthy | probe succeeds (e.g., 2 in a row) | healthy (back in rotation) |
| any | probe passes, but a real URL is broken | unchanged: the probe only proves what it tested |

**Who can generate a status code.** Only a device that terminates HTTP can write an HTTP response: an origin, an L7 balancer, a reverse proxy, or a CDN edge. NAT, L4 balancers, and `CONNECT` tunnels cannot. They can only drop traffic, refuse, or reset, which is what you saw as the *refused / timed out / reset* signatures in the TCP units. The gateway codes need an upstream to talk to, so they come from intermediaries. They are typically: 502 (the upstream's reply was unusable or the connection to it failed), 503 (no healthy backend, or overloaded), and 504 (the upstream did not answer in time). Exact choices vary by product.

#### Misconception 1: "A request is one TCP connection from the browser to the origin"

- **Predict.** Run `curl -v https://shop.example/cart`. Which address does `Connected to ... port 443` show?
- **Refute.** It shows the *edge's* address (`198.51.100.10`). The origin's logs show a different peer entirely. If the edge holds a cached copy, no connection to the origin exists for that request at all.
- **Repair.** One request travels as *a chain of independent conversations*, each with its own handshake, keys, and loss recovery. Sometimes the chain is shorter (a cache hit). Occasionally it is a single connection (a packet-forwarding L4 box).

#### Misconception 2: "The origin sees the real client IP by default"

- **Predict.** The origin's access log has a remote-address column. What does it say?
- **Refute.** It says `10.0.0.5`, the peer of the origin's own connection. The client's address was lost the moment the connection was split, just as with NAT.
- **Repair.** Client identity must be carried *in-band* and treated as a claim: `X-Forwarded-For` (or the standardized `Forwarded` header) for HTTP-aware hops, the PROXY protocol for byte-level hops. The related headers `X-Forwarded-Proto` and `X-Forwarded-Host` record the original scheme and `Host` when they get rewritten or terminated. Trust only entries written by proxies you control.

### Contrasting Cases

|  | A. CDN edge / reverse proxy | B. L4 balancer, TLS pass-through | C. Forward proxy with CONNECT | Non-example: NAT router |
| --- | --- | --- | --- | --- |
| Ends client's TCP connection? | yes | yes (TCP-proxy mode) | yes | **no**: one TCP connection, packets rewritten |
| Ends TLS? | yes | no (origin does) | no (tunnel) | no |
| Reads HTTP? | yes | no | no | no |
| Server's view of the peer | the edge | the balancer | the proxy | the NAT's public address |
| How the real client is conveyed | `X-Forwarded-For` | PROXY protocol | not conveyed | not conveyed |
| Can emit 502/503/504? | yes | no | no | no |
| Can route by URL path? | yes | no | no | no |

**What the cases teach.**

- **Same effect, different mechanism.** NAT and the proxies all make the server see another address, but only the proxies *split the connection*. The shared symptom ("source IP isn't the client's") does not tell you which kind of box you have.
- **Capability follows depth.** What a box can read decides what it can do: path routing needs decrypted HTTP, and status codes need an HTTP endpoint.
- **Each case needs its own identity channel.** A, B, and C each answer "where did this come from?" with a different mechanism, or none.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, draw the client → CDN edge → load balancer → origin path. For each of the three connections, list: the source IP the listener sees, whether TLS is present, and one way the origin can learn the client's real address.

> [!check]- Answer & Why  
> Conn A (client→edge): listener sees the client's IP; TLS session 1 with the site's certificate. Conn B (edge→balancer): listener sees the edge's egress IP; a second, independent TLS session. Conn C (balancer→origin): origin sees the balancer's private IP; plain HTTP in this design. The origin recovers the client from `X-Forwarded-For`, read right to left while skipping trusted proxies, because each proxy appends the peer it saw. The separation exists because each box must end a connection to read the HTTP inside it.

> [!question] 2. Discrimination  
> For each device, say whether it can (i) route by URL path, (ii) produce a 504, (iii) insert `X-Forwarded-For`: **(a)** a home NAT router, **(b)** an L4 balancer in TCP-proxy mode with TLS pass-through, **(c)** an L7 balancer that terminates TLS, **(d)** a CDN edge.

> [!check]- Answer & Why  
> (a) No, no, no: it rewrites addresses and ports but never reads HTTP. (b) No, no, no: the HTTP is encrypted to the origin and the box is not an HTTP endpoint. It could convey the client via PROXY protocol instead. (c) Yes, yes, yes: it holds the key and parses each request. (d) Yes, yes, yes: it is a reverse proxy, and it produces 504 when *its* upstream (the origin side) fails to answer in time. The pattern is that each capability needs the box to be an endpoint at the matching layer.

> [!question] 3. Novel transfer  
> A company inserts a second proxy: browser → CDN edge (`198.51.100.11`) → security proxy (`10.0.2.9`) → origin. The origin sees peer `10.0.2.9` and the header `X-Forwarded-For: 203.0.113.50, 198.51.100.11`. It trusts only `10.0.2.9`. Which address does it treat as the client, and what goes wrong for a rate limiter that counts requests per client IP?

> [!check]- Answer & Why  
> Walking right to left, the origin skips `10.0.2.9` (its direct peer, trusted), then reaches `198.51.100.11`, which is *not* in its trusted list, so it treats the CDN edge as the client. The real client `203.0.113.50` is never reached. A per-IP rate limiter then counts every user behind that edge as one client and can block them all at once. The repair is to add the CDN's address ranges to the trusted-proxy list, so the walk continues to `203.0.113.50`.

> [!question] 4. Spiral link: the skeleton narrative  
> Chapter 1 told a web fetch as six phases: resolve, connect, secure, request, respond, close. Re-tell it for a site behind a CDN and a load balancer. Which phases happen once, and which happen once *per connection*?

> [!check]- Answer & Why  
> **Resolve** happens once, and its answer (via a CNAME) is the edge's address, not the origin's. **Connect**, **secure**, and **close** are per connection: the browser does them with the edge, and the edge and balancer do their own on Conns B and C (often already open and reused). **Request** and **respond** are re-issued hop by hop, and a cache hit short-circuits the chain, so the response comes from the edge itself. The skeleton still holds, but it runs once per link in the chain, not once end to end.

### Retention Anchors

**Primitives**

- **Intermediary:** a server toward one side and a client toward the other.
- **Forward proxy:** acts for clients. **Reverse proxy / CDN edge:** acts for servers.
- **TLS termination:** the box holds the key and ends the TLS session. The alternatives are re-encrypt and pass-through.
- **L4 balancer:** chooses per connection from addresses and ports. **L7 balancer:** chooses per request from parsed HTTP.
- **Health check:** a periodic probe that moves a backend between healthy and unhealthy states, using thresholds.
- **Client identity carriers:** `X-Forwarded-For` (HTTP-aware hops) and the PROXY protocol (byte-level hops).
- **Hop-by-hop headers** (`Connection`, `Keep-Alive`, `Transfer-Encoding`, `TE`, `Upgrade`, ...) describe one connection and are removed. **End-to-end headers** are forwarded.

**Causal edges**

- To read HTTP, a box must end the TCP (and TLS) connection, so it opens a new one onward.
- Separate connections mean separate peers, so the origin's peer is the box in front of it.
- Lost client identity must be re-added in-band, and only entries written by trusted hops are believable (read right to left).
- Only a box that terminates HTTP can mint status codes, and gateway codes need an upstream.
- A health probe proves only what it tests, so "passing" is not "working for every URL."

**Refuted misconceptions**

- ❌ "One request is one TCP connection from browser to origin." ✅ It is a chain of independent connections, and sometimes the chain is shortened by a cache.
- ❌ "The origin sees the real client IP by default." ✅ It sees its direct peer. The client's address must be carried in a header or PROXY line, and trusted selectively.

**Bridge to the next unit:** ch13.it08 builds on this chain model to diagnose HTTP-level failures.
