---
deck: Learning::networking
tags: [weave, ch13]
status: draft
---

Q: [Ch13 / HTTP messages] Why can't a server treat one `recv` call as one HTTP request?
A: TCP is a byte stream with no message boundaries, so one `recv` may return part of a message or several messages. The HTTP parser must supply the framing.
Extra: Boundaries must therefore be recovered from the bytes themselves (blank line, then length information).

---

Q: [Ch13 / HTTP messages] Why must a parser find the end of the headers before it can know how many body bytes to read?
A: Length information (`Content-Length`, `Transfer-Encoding`) lives inside the headers, so the `CRLF CRLF` that ends them must be found first.
Extra: Parsing is two-phase: delimiter-based for headers, count-based for the body.

---

Q: [Ch13 / HTTP messages] Why is a body sized by a byte count (`Content-Length` or chunk sizes) instead of an end delimiter?
A: A body can contain any byte sequence, so no delimiter is guaranteed to be absent from the data.
Extra: A count is the only framing that works for arbitrary binary content.

---

Q: [Ch13 / HTTP messages] Contrast: how is body length decided for a request versus a response with no length headers?
A: A request with no length has no body. A response with no length ends only when the connection closes.
Extra: Chunked is checked first, then `Content-Length`, then close (responses only).

---

Q: [Ch13 / HTTP messages] Contrast the symptoms of a `Content-Length` that is too small versus too large.
A: Too small: the body is silently truncated and the leftover bytes are misread as the start of the next message. Too large: the reader waits for bytes that never come, hanging until close or timeout.
Extra: Both come from the same cause: the declared count and the real byte count disagree.

---

Q: [Ch13 / HTTP messages] Why do careful servers reject a message carrying both `Transfer-Encoding` and `Content-Length`?
A: The message disagrees with itself about its length, and two parsers may pick different answers and frame the same bytes differently.
Extra: This parser mismatch is the classic source of request-smuggling-style bugs, so a parser must check `Transfer-Encoding` first.

---

Q: [Ch13 / HTTP messages] A hand-written server looks up the header `Content-Length` case-sensitively, but a client sends `content-length: 12`. What goes wrong?
A: The server finds no length and treats the request as bodyless. The 12 body bytes are left over and parsed as the start of the next message.
Extra: Header names are case-insensitive, so lookups must normalize case.

---

Q: [Ch13 / HTTP messages] Why does HTTP/1.1 require a `Host` header when TCP already connected to the right server?
A: TCP and IP carry only an address and port, not the site name, and many sites share one IP.
Extra: A missing `Host` on an HTTP/1.1 request is a client fault answered with `400`.

---

Q: [Ch13 / Methods] Contrast safe and idempotent, and give a method that is idempotent but not safe.
A: Safe means the client requests no state change. Idempotent means repeating the request leaves the same state as sending it once. PUT and DELETE are idempotent but not safe.
Extra: Safe implies idempotent, but not the reverse.

---

Q: [Ch13 / Methods] Why may a client auto-retry a timed-out GET or PUT but not a POST?
A: Silence cannot distinguish a lost request from a lost response, so the server may already have acted. Repeating is harmless only if the method is idempotent.
Extra: Retrying a non-idempotent POST can create a duplicate order or double charge.

---

Q: [Ch13 / Methods] Why do browsers and crawlers prefetch only GET links, never POST forms?
A: Prefetching adds requests the user never made, which is acceptable only for safe methods.
Extra: A GET endpoint that deletes data breaks this promise, and HTTP cannot enforce it.

---

Q: [Ch13 / Methods] Refute: "POST is more secure than GET."
A: Method choice does not provide confidentiality. TLS does, and secrets should stay out of URLs.
Extra: POST only keeps parameters out of the URL, so they stay out of logs and history.

---

Q: [Ch13 / Methods] DELETE /items/7 returns `204` the first time and `404` the second. Is DELETE still idempotent?
A: Yes. Idempotent means the same server state after one or many requests, not the same response.
Extra: In both cases item 7 is gone.

---

Q: [Ch13 / Methods] What does the request line carry from a URL, and what does it leave out?
A: The request line carries only the path and query. The scheme and authority are used to connect and fill `Host`, and the fragment is never sent.
Extra: The fragment is client-only, so the server cannot see it.

---

Q: [Ch13 / Methods] Distinguish a resource from a representation.
A: A resource is the named thing on the server. A representation is one byte snapshot of its state in a particular form.
Extra: One resource can have many representations (JSON or HTML, gzip or not).

---

Q: [Ch13 / Status codes] Why is retrying an unchanged request after a 4xx pointless, while a retry after a 5xx may work?
A: A 4xx says the request itself must change, so repeating it fails again. A 5xx may be transient server-side trouble.
Extra: Retry after a 5xx is still only safe if the method is safe or idempotent.

---

Q: [Ch13 / Status codes] A client gets `504` after POSTing a payment. Why check instead of resending?
A: A 504 means a gateway timed out waiting on an upstream, and the upstream may have processed the POST. POST is not idempotent, so a blind repeat could double-charge.
Extra: The right move is to query the resulting state first.

---

Q: [Ch13 / Status codes] Contrast 301/302, 303, and 307/308 on whether the method is preserved.
A: 307 and 308 preserve the method. 301 and 302 do not guarantee it, and 303 always becomes GET.
Extra: Within each pair, 301/308 are permanent and 302/307 are temporary.

---

Q: [Ch13 / Status codes] Why do 502 and 504 imply the responder is acting as a gateway or proxy?
A: Both report on an upstream (a bad response or a timeout), so the speaker must have an upstream, and only a machine terminating HTTP can mint them.
Extra: They do not show that the application itself is dead.

---

Q: [Ch13 / Status codes] Why can a `200` response still represent a failed operation?
A: `200` promises success only at the HTTP level, and the body may carry an application-level error.
Extra: Clients must check the payload, not just the status line.

---

Q: [Ch13 / Context headers] Why does the server need a cookie to link requests together when HTTP is stateless?
A: HTTP keeps no memory between requests, so state lives in a server-side table and the cookie is the key that maps each request to its entry.
Extra: A bearer token grants whatever it points to, so it must be unguessable, and `Secure` keeps it off unencrypted links.

---

Q: [Ch13 / Context headers] A login works, but later requests arrive with no `Cookie` header. Name the first things to check.
A: Check the cookie's attributes (`Path`, `Max-Age`, `Secure`, `HttpOnly`), which control when it is stored and sent, and whether it was deleted or expired.
Extra: The attribute rules decide both storage and sending, so a mismatch makes the cookie silently vanish.

---

Q: [Ch13 / Context headers] Why are `Accept-Language` and `Accept-Encoding` preferences rather than commands?
A: They carry weighted q-values. The server may ignore them or answer `406`, and the response's `Content-*` labels say what it chose.
Extra: Always read the response labels instead of assuming the preference was honored.

---

Q: [Ch13 / Context headers] Contrast the roles of SNI and the `Host` header.
A: SNI sits in the TLS handshake so the server can pick the right certificate. `Host` sits in the HTTP request so the server can pick the right site.
Extra: Both exist because many sites share one IP and port.

---

Q: [Ch13 / Caching] A cached copy has age below its lifetime and no `no-cache`. What happens, and what does it cost?
A: It is reused with zero network traffic.
Extra: Only freshness avoids the round trip. A `304` still pays it.

---

Q: [Ch13 / Caching] What does a `304 Not Modified` save, and what does it not save?
A: It saves transmitting the body, since the cache reuses its stored copy. It does not save the round trip.
Extra: The `304` has no body at all.

---

Q: [Ch13 / Caching] Contrast `no-cache` with `no-store`.
A: `no-cache` allows storing but requires revalidation before each reuse. `no-store` forbids storing at all.
Extra: The name misleads: `no-cache` still caches.

---

Q: [Ch13 / Caching] Why does the cache key include the request headers named in `Vary`?
A: The server chose the representation using those headers, so a stored response is a valid answer only to requests with the same values for them.
Extra: A different `Vary` value means a miss, so the cache refetches.

---

Q: [Ch13 / Caching] Why must a personalized logged-in page use `private` or `no-store`?
A: A shared cache could otherwise store one user's response and serve it to another.
Extra: Shared caches are not safe by default for personalized content.

---

Q: [Ch13 / Caching] A response is stale. Does that mean the content changed?
A: No. Stale only means the cache must revalidate before reuse. The answer may be `304`, so the content is unchanged.
Extra: A validator (ETag or Last-Modified) makes revalidation possible. Without one, the cache refetches.

---

Q: [Ch13 / Connections] Using $T \approx (H + R)\times\text{RTT}$, what do connection reuse and HTTP/2 multiplexing each reduce?
A: Reuse drives the handshake count $H$ toward 0. Multiplexing drives the request-round-trip count $R$ down to 1 for independent requests.
Extra: Delay is counted in round trips, so each saved round trip removes one RTT.

---

Q: [Ch13 / Connections] Why can HTTP/2 still stall every stream on a lossy link?
A: All streams share one TCP byte stream with in-order delivery, so one lost packet blocks delivery for all of them.
Extra: HTTP/3 avoids this with QUIC's independent streams.

---

Q: [Ch13 / Connections] Refute: "HTTP/3 is HTTP/2 over TCP."
A: HTTP/3 runs HTTP semantics over QUIC over UDP, with its own framing and stream layer.
Extra: UDP is minimal, so QUIC supplies reliability, congestion control, and TLS 1.3 itself.

---

Q: [Ch13 / Connections] Why is 0-RTT data restricted to safe requests?
A: Early data can be replayed by an attacker or by retransmission, so it must be harmless to repeat.
Extra: With 0-RTT the handshake cost $H$ drops to 0, but only for requests that are safe to replay.

---

Q: [Ch13 / Intermediaries] Why is the origin's TCP peer the proxy or load balancer, not the browser?
A: To read HTTP, an intermediary must terminate the client's TCP (and TLS) connection and open a separate one onward.
Extra: One request is a chain of independent connections, not one end-to-end pipe.

---

Q: [Ch13 / Intermediaries] How does an origin learn the real client IP, and which entries in `X-Forwarded-For` are believable?
A: A hop re-adds the identity in-band (`X-Forwarded-For` for HTTP-aware hops, the PROXY protocol for byte-level hops). Read the list right to left and trust only entries written by your own trusted hops.
Extra: A client can forge the leftmost entries.

---

Q: [Ch13 / Intermediaries] Contrast what an L4 load balancer and an L7 load balancer can base routing on.
A: L4 chooses per connection from addresses and ports. L7 chooses per request from parsed HTTP (path, headers).
Extra: Only L7 must terminate the HTTP, so only L7 can route `/api` and `/img` differently.

---

Q: [Ch13 / Intermediaries] Why are `Connection` and `Transfer-Encoding` stripped at each proxy hop?
A: They are hop-by-hop headers describing one connection, and each hop has its own connection. End-to-end headers are forwarded.
Extra: Forwarding them would describe a connection that does not exist on the next hop.

---

Q: [Ch13 / Intermediaries] A backend's health check passes, yet users get errors on `/checkout`. Why is that possible?
A: A probe proves only what it tests, so a passing check on `/health` says nothing about other URLs.
Extra: Passing is not the same as working for every URL.

---

Q: [Ch13 / Diagnosis] curl shows `time_connect=0.05`, `time_appconnect=0.15`, `time_starttransfer=0.95` (cumulative seconds). Which phase is the bottleneck?
A: Waiting for the first byte: 0.95 − 0.15 = 0.80 s, versus 0.10 s for TLS and 0.05 s for TCP.
Extra: Phases are sequential, so each phase is the difference between adjacent end marks, not the cumulative number.

---

Q: [Ch13 / Diagnosis] A `502` appears with a proxy-style header. Where do you look first and how do you confirm?
A: Look at the hop between the intermediary and the origin, then bypass the intermediary and compare the origin's answer with the proxy's.
Extra: The status code names who authored the response, not necessarily the root cause, and `Server` or `X-Cache` headers alone should not be trusted.

---

Q: [Ch13 / Diagnosis] You curl a site by IP and get the wrong certificate or site. What is the fix and why does it work?
A: Pin the name with `curl --resolve name:443:IP`, so the right SNI and `Host` are sent.
Extra: A bare IP sends the wrong (or no) name, so the server picks its default site.

---

Q: [Ch13 / Diagnosis] How do you tell whether a CDN-cached response can still be served without asking the origin?
A: It stays fresh until `max-age` minus `Age` reaches zero, unless it was explicitly purged.
Extra: `Age` is how long the response has already sat in caches.
