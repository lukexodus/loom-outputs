## Chapter 13 Synthesis: HTTP Semantics and Operation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["TCP gives a byte stream<br/>(no message boundaries)"] --> B["Framing: blank line, then<br/>chunked or Content-Length"]
  B --> C["HTTP message =<br/>start line + headers + body"]
  C --> D["Methods: safe / idempotent / cacheable"]
  C --> E["Status codes: class + detail"]
  C --> F["Context headers:<br/>Host, Accept*, Cookie"]
  D -->|"safe: may prefetch and cache"| G["Caching + conditional requests"]
  D -->|"idempotent: may retry"| H["Retry decisions"]
  E -->|"5xx or timeout"| H
  E -->|"3xx plus Location"| I["Follow redirects<br/>(307/308 keep the method)"]
  F -->|"Vary names request headers"| G
  F -->|"many sites share one IP"| J["Name travels in the traffic<br/>(SNI, then Host)"]
  C --> K["Connections: persistent, HTTP/2, HTTP/3"]
  K -->|"fewer round trips"| L["Delay = (H + R) x RTT"]
  G -->|"fresh = zero network"| L
  K --> M["Intermediaries: proxy, CDN, balancer"]
  M -->|"separate connections"| N["Hop-by-hop headers removed;<br/>client IP re-added in-band"]
  M -->|"gateway role"| O["502 / 503 / 504 minted<br/>by the box, not always the app"]
  M --> G
  O --> P["Diagnose: measure phases,<br/>then bypass the intermediary"]
  L --> P
  H --> P
  I --> P
```

**How to read it:** The top three boxes are the foundation: bytes need framing before they become messages. Methods, status codes, and context headers add meaning to those messages. Caching and connection reuse then reduce the number of round trips. Intermediaries change who is talking to whom, and diagnosis ties it all together by asking which hop and which phase is responsible.

### Side-by-Side Discrimination Table

| Confusable pair | Meaning / when it applies | Contrast | Failure mode if confused |
| --- | --- | --- | --- |
| **`Content-Length` vs chunked vs close** | `Content-Length`: size known up front, so count bytes. | Chunked: size unknown, so chunk sizes plus a final zero chunk. Close-delimited: responses only, last resort. | Too small: silent truncation, and leftover bytes become the "next message". Too large: hang until timeout. Two headers that disagree: careful servers reject. |
| **Safe vs idempotent vs cacheable** | Safe: no client-requested state change. Idempotent: repeating leaves the same state as once. Cacheable: a stored response may answer a later request. | GET/HEAD are all three. PUT/DELETE are idempotent only. POST is none. | Auto-retrying or prefetching a non-idempotent or unsafe request creates duplicate orders or surprise actions. |
| **GET vs POST "security"** | Neither is more secure by itself. | Confidentiality comes from TLS and from keeping secrets out of URLs. | Putting a token in a URL because "GET is fine" leaks it into logs and history. |
| **301/302 vs 303 vs 307/308** | 301/308 permanent, 302/307 temporary. | 307/308 keep the method. 301/302 don't guarantee it. 303 always becomes GET. | A POST silently turns into a GET, or a permanent move is treated as temporary. |
| **4xx vs 5xx** | 4xx: the request must change before retrying. | 5xx: may be transient, and a retry is safe only for safe or idempotent methods. | Retrying a 4xx unchanged fails again. Retrying a 5xx POST can duplicate work. |
| **502/504 vs 503** | 502/504: a gateway reporting on its upstream. | 503: either an intermediary or the origin may say it. | Blaming "the app crashed" when the failing hop is between the proxy and the origin. |
| **200 vs "it worked"** | 200 means success at the HTTP level only. | The body may still say "failed". | Monitoring only the status code misses application-level errors. |
| **Host vs SNI** | SNI: the name sent during the TLS handshake, used to pick the certificate. | `Host`: the name inside the HTTP request, used to pick the site. | Using a raw IP sends the wrong name, so you get a default site or the wrong certificate. Fix: `--resolve`. |
| **`Accept*` vs `Content-*`** | `Accept*`: the client's weighted preferences (q-values). | `Content-Type`, `-Language`, `-Encoding`: what the server actually chose. | Assuming your preference was honored. Read the response labels (or expect a 406). |
| **`no-cache` vs `no-store` vs `max-age`** | `no-cache`: store, but revalidate before reuse. `no-store`: do not store. | `max-age`: reuse without asking until it expires. | Using `no-cache` for secrets (it still stores). Using a shared cache for a logged-in page without `private`. |
| **Stale vs changed** | Stale: age has reached lifetime, so the cache must ask. | Changed: the origin's content differs. | Thinking stale content is wrong. Often the answer is a `304` and the stored copy is reused. |
| **304 vs 200 on revalidation** | 304: no body, reuse the stored copy. | 200: new body replaces the stored copy. | Believing a 304 avoids the round trip (it only saves transmission). Only freshness avoids the round trip. |
| **HTTP/2 vs HTTP/3** | HTTP/2: many streams over one TCP byte stream. | HTTP/3: streams over QUIC (UDP), each with independent loss recovery. | On a lossy link, one TCP loss stalls every HTTP/2 stream. HTTP/3 stalls only the affected stream. |
| **L4 vs L7 balancer** | L4: picks per connection, from addresses and ports. | L7: picks per request, from parsed HTTP (path, headers). | Expecting path-based routing from an L4 box. Expecting a health check to prove every URL works. |
| **`X-Forwarded-For` vs PROXY protocol** | `X-Forwarded-For`: an HTTP header added by HTTP-aware hops. | PROXY protocol: bytes prepended to the connection by byte-level hops. | Trusting entries not written by your own hops (read right to left), or looking for the header behind an L4 box. |
| **Hop-by-hop vs end-to-end headers** | Hop-by-hop (`Connection`, `Transfer-Encoding`, `Upgrade`...) describe one connection and are removed. | End-to-end headers are forwarded. | Expecting a connection-level header to reach the origin. |
| **Cumulative marks vs phase lengths** | Timing marks are running totals. | A phase's length is the difference between adjacent marks. | Blaming "total 2.4 s" on the network when the real cost is one subtracted phase. |

### Interleaved Practice Set

> [!question] **Problem 1: The mystery timeout**  
> A shop's phone app sends `POST /orders` through a CDN. After 10 seconds it receives `504`. The app's code automatically sends the same request again. Is that a good idea? Who most likely produced the `504`, and what should happen next?

> [!check]- Answer & Why  
> **Don't retry automatically.** Three ideas combine here:
>
> - **Methods:** POST is neither safe nor idempotent, so a repeat can create a second order.
> - **Status codes:** 504 means "an upstream didn't answer in time," so it was produced by a machine acting as a gateway (the CDN), not by the client.
> - **Silence is ambiguous:** the order may have been created and only the reply lost, or the request may never have arrived. The 504 doesn't say which.
>
> The right next step is to check state first (for example, `GET` the user's order list), then resubmit only if the order doesn't exist. Check the hop between the CDN and the origin before blaming the app.

> [!question] **Problem 2: Someone else's name on my page**  
> A CDN caches `/home` with `Cache-Control: max-age=600`. The page greets the logged-in user by name and is also available in English and French. Users report seeing another person's name, and some French users get English. Explain both problems and fix them.

> [!check]- Answer & Why  
> **Two separate bugs:**
>
> - **Personalized page in a shared cache.** The cache key is method + URL + `Vary` headers. Nothing in it separates users, so one person's page is served to the next. Fix: mark personalized responses `private` or `no-store`, and keep them out of the shared cache.
> - **Language varies but the cache wasn't told.** The server picks a language from `Accept-Language`, but without `Vary: Accept-Language` the cache treats all requests for the URL as equivalent. Fix: send `Vary: Accept-Language`.
>
> Notice that `Accept*` headers are only preferences. The `Content-Language` in the response tells you what was actually served.

> [!question] **Problem 3: The garbled second response**  
> A server reuses one persistent connection. It sends a response with `Content-Length: 500` but writes 520 bytes of body. The client's next response on that connection looks like garbage. Why? What would have happened if the header said 540 and only 520 bytes were sent?

> [!check]- Answer & Why  
> **Framing is by byte count, and TCP has no message boundaries.**
>
> - **Too small (500 vs 520):** the client reads exactly 500 bytes as the body. The remaining 20 bytes are leftover and belong to the *next* message, so the parser tries to read them as a status line and fails. Persistent connections make this worse, because the damage carries into every later message.
> - **Too large (540 vs 520):** the client keeps waiting for 20 more bytes that never come. It hangs until a timeout or the connection closes.
>
> This is why length errors matter more once connections are reused, and why a message that contradicts itself about length should be rejected.

> [!question] **Problem 4: Slow page, wrong site**  
> You run `curl` against `https://shop.example/` and get these cumulative marks (seconds): name lookup 0.02, TCP connect 0.05, TLS done 0.15, first byte 2.35, total 2.40. The response is `200` and has a `Via` header. Then you try `curl https://203.0.113.10/` to hit the origin directly and get a default "Welcome" page with a certificate warning. (a) Which phase is slow? (b) What is your next test? (c) Why did the direct-IP attempt go wrong, and how do you fix it?

> [!check]- Answer & Why  
> **(a)** Subtract adjacent marks: DNS 0.02, TCP 0.03, TLS 0.10, **waiting 2.20** (2.35 − 0.15), download 0.05. The waiting phase dominates. Network phases are fast, so don't blame the network.
>
> **(b)** The `Via` header says an intermediary is involved. **Bypass it** and compare origin and intermediary. If the origin is also slow, investigate the origin or the hop behind the intermediary. If the origin is fast, the intermediary or the hop behind it is the problem. Don't trust headers like `Server` or `X-Cache` without this test.
>
> **(c)** With a raw IP, curl sends the IP as `Host` (and as SNI), so the server picks its default site and certificate. Because many sites share one IP, the name must travel in the traffic. Fix: `curl --resolve shop.example:443:203.0.113.10 https://shop.example/`, which sends the right name for both SNI and `Host`.

### Novel Transfer Challenge

> [!question] **The bus tracker**  
> A city runs a bus app. Riders' phones send `GET /buses/42/position` (the position updates every 10 seconds) and `POST /buses/42/report-delay`. Everything sits behind a CDN in front of one origin server. Riders are often on trains with patchy mobile signal. The team reports four problems:
>
> 1. The origin's logs show every request coming from the CDN's address, but the safety team needs riders' real IPs.
> 2. After the CDN was added, bus positions are sometimes minutes out of date.
> 3. On patchy links, when one packet is lost, every in-flight request on the phone freezes together for a moment.
> 4. Some riders' delay reports show up twice. The app retries after a timeout.
>
> For each, name the underlying cause and a fix, using ideas from this chapter.

> [!check]- Answer & Why  
> **1. Client identity lost at the CDN.**
>
> - **Cause:** to read HTTP, the CDN ends the rider's connection and opens a new one to the origin. The origin's peer is therefore the CDN. Separate connections mean separate peers.
> - **Fix:** have the CDN add the client address in-band (`X-Forwarded-For` for HTTP-aware hops, or the PROXY protocol if a byte-level hop is involved). Read the header right to left and believe only entries written by hops you trust, because anything on the left may be forged.
>
> **2. Stale positions.**
>
> - **Cause:** the response is cacheable and the CDN keeps reusing it while it is *fresh*. Freshness means zero network, so a long `max-age` (or a CDN default) serves old data without asking.
> - **Fix:** set a short lifetime on the position response (for example `max-age` of a few seconds, matching the 10-second update rate). Alternatively use `no-cache` with a validator (`ETag`) so each use is revalidated, accepting that a `304` saves bytes but not the round trip. Purge if a CDN rule overrides it.
>
> **3. Everything freezes on one lost packet.**
>
> - **Cause:** HTTP/2 multiplexes streams over a single TCP byte stream, which must be delivered in order. One loss blocks all streams behind it.
> - **Fix:** enable HTTP/3 between the phone and the CDN edge. QUIC streams recover losses independently, so only the affected stream waits. (This applies only to the phone-to-CDN hop, since the CDN-to-origin connection is separate.)
>
> **4. Duplicate reports.**
>
> - **Cause:** POST is not idempotent, and a timeout cannot tell a lost request from a lost response. A blind retry can create a second record.
> - **Fix:** don't auto-retry POST blindly. Either check state before retrying, or redesign the call as an idempotent one, such as a `PUT` to a URL containing a client-chosen report ID, so repeats leave the same state. For the same reason, if 0-RTT is enabled, allow it only for the safe `GET` position requests, never for reports.
>
> **The synthesis:** each symptom comes from a different layer: intermediaries (1), caching (2), connection management (3), and method semantics (4). The strongest habit this chapter builds is asking "which hop, which phase, and which promise is involved?" before blaming "the server."
