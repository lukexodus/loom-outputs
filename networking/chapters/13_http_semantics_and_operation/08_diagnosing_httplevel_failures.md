## Diagnosing HTTP-level failures

### Advance Organizer

**Goal.** Given a request that is slow or failing, use two pieces of evidence to say which phase and which hop is responsible, and choose the next test. The evidence is (1) a **timing breakdown**, meaning how long each phase of the fetch took, and (2) the **status code and headers** of the response.

**Refreshers on prerequisites.**

- *Status codes (ch13.it03):* the first digit tells you who the server claims is at fault: 4xx means the request, 5xx means the server side.
- *Intermediaries (ch13.it07):* a proxy, CDN (a network of caching servers near users), or load balancer can sit between you and the **origin**, the server that holds the real content, and can answer on the origin's behalf.
- *TLS failures (ch12.it10):* certificate and handshake problems show up before any HTTP is exchanged.

**When this procedure applies.** Use it when you can reach a web service and get either a slow answer or an unwanted answer (an error, a redirect, old content). If nothing arrives at all, go back to the lower-layer checks from earlier chapters, such as DNS, routes, and ports.

**Two beliefs to drop.**

1. "A slow page means the network is slow."
2. "A 5xx means the origin application crashed."

> [!question] Entry Prediction  
> A page takes 8 seconds to load. A colleague says "the network is slow, call the ISP." You may run one command first. Ping to the site's address replies in 20 ms. What does that tell you, and what would you rather measure?

> [!check]- Answer & Why  
> Ping only proves the address is reachable and that packets make the round trip quickly. It says nothing about the DNS lookup, the TLS handshake, or how long the server took to produce a response. The better measurement is the time spent in each phase of the fetch, because that shows where the 8 seconds went. The "network is slow" idea fails when the network phases are a small share of the total.

### Conceptual Why + Worked Example

#### Why a timing breakdown works

A web fetch has ordered phases: resolve the name, connect, secure, send the request, wait for the response, receive the body. Each phase finishes before the next begins, so each one has its own clock. If you record when each phase *ends*, subtracting neighbouring marks gives the length of each phase, and the long one tells you where to look.

`curl` can print those end marks. They are **cumulative**: each one counts from the start of the command, not from the start of its own phase.

```
curl -s -o /dev/null \
  -w 'dns %{time_namelookup}\nconnect %{time_connect}\ntls %{time_appconnect}\nfirstbyte %{time_starttransfer}\ntotal %{time_total}\n' \
  https://shop.example.com/cart
```

| Phase | Length = | Where to look next |
| --- | --- | --- |
| Name lookup | `dns` | Resolver tests (ch10.it04) |
| TCP connect | `connect` − `dns` | Is something listening, and is the path open? |
| TLS handshake | `tls` − `connect` | Certificate, SNI, clock (ch12.it10) |
| Waiting | `firstbyte` − `tls` | The intermediary or origin, via status and headers |
| Transfer | `total` − `firstbyte` | Body size and path throughput |

"Waiting" is the time between sending the request and the first response byte arriving, often called time to first byte. For a plain `http://` URL, `tls` prints 0 because there is no handshake.

#### Worked example

A user reports that the cart page takes about 2.5 seconds. Your command prints:

```
dns 0.004   connect 0.031   tls 0.098   firstbyte 2.412   total 2.430
```

**Step 1: subtract the marks.** Subtracting adjacent marks gives the length of each phase:

| Phase | Calculation | Length |
| --- | --- | --- |
| DNS | 0.004 | 0.004 s |
| Connect | 0.031 − 0.004 | 0.027 s |
| TLS | 0.098 − 0.031 | 0.067 s |
| Waiting | 2.412 − 0.098 | 2.314 s |
| Transfer | 2.430 − 2.412 | 0.018 s |

*Rationale:* the lengths sum to 2.430 s, which checks the arithmetic. About 0.1 s is name, connection, and handshake, and 2.3 s is waiting. The network was not the slow part, which refutes belief 1.

**Step 2: read the response headers** (`curl -s -D - -o /dev/null URL`). Suppose they show `HTTP/2 200`, `Via: 1.1 edge-cache`, and `Age: 0`. *Rationale:* 200 means the request was fine, so the question is who was slow. `Via` shows a cache sat in the path, and `Age: 0` means this copy was freshly fetched rather than served from its store, so the cache probably had to ask the origin.

**Step 3: state the hypothesis.** "The origin took about 2.3 s to produce the page, and the cache waited for it."

**Step 4: run a test that separates the two suspects.** Send the same request straight to the origin, skipping the cache. You can pin the name to the origin's address with `curl --resolve shop.example.com:443:203.0.113.10 https://shop.example.com/cart`, which keeps the correct hostname for TLS and the `Host` header. *Rationale:* if waiting is still about 2.3 s, the origin is slow. If it is about 0.05 s, the cache or its connection to the origin is the problem, and the origin is exonerated.

```mermaid
flowchart TD
  A["Run curl with timing variables"] --> B{"Which phase is the long one?"}
  B -->|"dns"| C["dig against specific resolvers"]
  B -->|"connect"| D["Is anything listening? Is the path open?"]
  B -->|"tls"| E["openssl s_client: certificate, SNI, clock"]
  B -->|"waiting"| F["Read status and headers"]
  B -->|"transfer"| G["Body size and path throughput"]
  F --> H{"Who produced this response?"}
  H -->|"Via header or 502, 503, 504"| I["Bypass intermediary: pin name to origin address"]
  H -->|"Origin headers, 4xx or 5xx"| J["Origin logs and application"]
  H -->|"3xx"| K["Follow Location one hop at a time"]
```

### Faded Example

A different user reports that checkout "just hangs, then errors." You measure:

```
dns 0.003   connect 0.020   tls 0.071   firstbyte 30.081   total 30.081
```

The response is `HTTP/1.1 504 Gateway Timeout` with `Via: 1.1 lb-1`.

> [!question] Fill in the missing steps
>
> 1. Compute the length of the waiting phase.
> 2. Who most likely *generated* the 504, and what did that party fail to get?
> 3. Does this show the origin application crashed? Name one test that would tell you.

> [!check]- Answer & Why
>
> 1. Waiting = 30.081 − 0.071 = **30.010 s**. The earlier phases total 0.071 s, so DNS, connect, and TLS were all fine.
> 2. A 504 is produced by an **intermediary**, here the load balancer named in `Via`. It forwarded the request, waited about 30 s for the origin, and gave up. It failed to get a timely response from its upstream. The client-to-proxy path worked, since TLS completed and a well-formed answer came back.
> 3. No, the 504 does not prove a crash. The origin might be alive but stuck, for example waiting on a database. It might be unreachable from the load balancer, or it might be overloaded. A discriminating test is to send the request straight to the origin with `--resolve`. A fast answer means the load balancer's path or health settings are suspect. A hang means the origin itself is slow. This is the refutation of belief 2: a 5xx says *an intermediary or server could not complete the job*, not *the application died*.

### Boundary Conditions & Failure Modes

- **One sample is noise.** Repeat the measurement three to five times. A single slow waiting phase may be a cache miss that the next request will not repeat.
- **Reused connections hide phases.** A browser that reuses an open connection shows near-zero connect and TLS. `curl` opens a fresh connection each run, so the two tools can disagree for good reasons.
- **Headers are hints, not proof.** Intermediaries can add, rewrite, or strip `Server`, `Via`, and cache headers. Cache-status headers (often `X-Cache` or similar) are vendor-specific. Treat them as evidence to confirm with a bypass test.
- **Do not measure with `-L` when diagnosing redirects.** Following redirects blends several requests into one result. Look at one hop at a time with `-D - -o /dev/null` and no `-L`.
- **Wrong name, wrong site.** `curl https://203.0.113.10/` sends no hostname, so the server cannot choose the right certificate (SNI) or the right virtual host (`Host` header). You may get a default site or a certificate mismatch that real users never see. Use `--resolve` to pin the address while keeping the name.
- **Redirect loops.** If every response is a 3xx whose `Location` leads back to the same URL, curl stops with "Maximum (50) redirects followed." This is a logic fault in whoever generates the redirect, not a network fault. Remember that browsers may cache a 301 (permanent), so a fixed server can still look broken until the cache is cleared.
- **HEAD is not GET.** `curl -I` asks for headers only. Some servers or caches answer it differently, so use a GET with the body discarded when the exact headers matter.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the endless redirect  
> A browser shows "too many redirects" for `https://shop.example.com/cart`. You run `curl -s -D - -o /dev/null https://shop.example.com/cart` and see `HTTP/2 301`, `Location: https://shop.example.com/cart`, and `Via: 1.1 lb-1`. The load balancer terminates TLS and talks plain HTTP to the origin. (1) Who is most likely generating the redirect? (2) Why does it loop? (3) What would you check or change?

> [!check]- Answer & Why
>
> 1. Probably the **origin application** (or its web server), not the network. The response passed through the load balancer, but a redirect from `http` to `https` is typically an application or server rule.
> 2. The client already used HTTPS, but the load balancer forwards the request to the origin over plain HTTP. The origin sees an insecure request and answers "go to the https URL." The client does, the same thing happens again, and it repeats forever.
> 3. Make the origin aware of the original scheme. Have the load balancer pass it along (commonly `X-Forwarded-Proto`, a sibling of `X-Forwarded-For`), and have the application trust that header from the proxy. To confirm, send the request straight to the origin over HTTP with that header set. The loop should disappear. Mind the 301 cache: test with a fresh browser profile or `curl`.

> [!question] Transfer: stale content  
> Some visitors see last week's price on a product page, others see the new one. Headers on the stale response: `Cache-Control: public, max-age=86400`, `Age: 61200`, `ETag: "v7"`. A request pinned straight to the origin returns `ETag: "v8"`. What is happening, how long until the stale copy expires on its own, and what are two fixes?

> [!check]- Answer & Why  
> A shared cache (the CDN) is serving a stored copy, `v7`, that it still considers **fresh**. `Age` is how long the copy has been stored, and `max-age` is how long it may be served without checking. The remaining freshness is 86400 − 61200 = 25200 s, which is 7 hours. The origin already has `v8`, so origin and cache disagree. Some visitors differ from others because separate cache nodes may have stored the page at different times. Fixes: purge or invalidate that URL in the CDN, or shorten `max-age` or use validation (`ETag` with `If-None-Match`) for content that changes. The key diagnostic was comparing the cached response with an origin-direct response, which separates "origin is wrong" from "cache is stale."

### Retention Anchors

**Decision triggers**

- Slow or failing request: **measure phases first**. Subtract the cumulative marks, then investigate the longest phase.
- Long *waiting* phase: read the status line and `Via`-style headers, then **bypass the intermediary** to see whether origin and intermediary agree.
- 502, 503, or 504 plus a proxy header: suspect the **hop between intermediary and origin** first.
- 3xx: follow `Location` one hop at a time.
- Wrong site or certificate when using an IP address: pin the name with `--resolve` so the right `Host` and SNI are sent.

**Invariants**

- Phases are sequential, so each phase's length is the difference between adjacent end marks.
- The status code names an *author* of the response (client request, intermediary, or origin), not necessarily the true root cause.
- A cached response is fresh until `max-age` minus `Age` reaches zero, unless it is explicitly purged.

**Common error traps**

- Reading cumulative numbers as phase lengths.
- Treating ping success or a fast network phase as proof the *page* is fast.
- Reading any 5xx as "the app crashed."
- Trusting `Server` or `X-Cache` headers without a bypass test.
- Measuring a redirect chain with `-L` and learning nothing about which hop is wrong.

**Skeleton re-narration (one line each, with HTTP semantics).** Name resolves to an address → TCP connects → TLS authenticates and keys the session → the request line and headers (including `Host`) go out → the response status says who is at fault and headers describe caching and redirects → the connection closes or is reused. When something is slow or wrong, your timing breakdown tells you which line to examine.
