## Context headers: Host, content negotiation, and cookies

### Advance Organizer

**Where you are.** Earlier units covered the request line, status codes, and the exchange of one request and one response. This unit covers the headers that decide *which* site answers, *which version* of a page you get, and *who the server thinks you are*.

**What you already have.**

- **Status codes** (ch13.it03) tell the client whose side a failure is on, such as 4xx for the client's request.
- **DNS** (ch10.it02) turns a hostname into an IP address.
- **The TLS 1.3 handshake** (ch12.it07) starts with a ClientHello that carries the SNI (the server name the client wants), and it ends with encrypted application data.

**The problem.** After DNS, a client only holds an IP address and a port. But one machine may host hundreds of websites, one URL may be wanted in different languages or formats, and HTTP treats every request as a stranger. Three small header mechanisms solve these three problems:

| Concept | Plain definition |
| --- | --- |
| **Host header / name-based virtual hosting** | The request names the site it wants, so one IP and port can serve many sites. |
| **Content negotiation** | The client states what it can accept (`Accept*` headers). The server picks a version (a *representation*) and labels it (`Content-*` headers). |
| **Cookie** | A small value the server hands out and the client returns on later requests, carrying state a stateless protocol cannot remember. |

> [!question] Entry Prediction  
> `shop.example` and `blog.example` are two different websites. DNS says both live at `203.0.113.10`, and both listen on port 443. A packet arrives for `203.0.113.10:443`. Before reading further, commit to a guess: what in the traffic lets the server choose between the two sites? Name at least one place the hostname appears.

> [!check]- Answer & Why  
> The IP address and port cannot decide. They are identical for both sites, and they only identify a machine and a process (your Chapter 1 identifier scopes). The hostname travels *again* inside the traffic, in two places. It appears in the SNI field of the TLS ClientHello, which lets the server pick the right certificate before anything is encrypted. It also appears in the `Host` header of the HTTP request, which lets the server pick the right site once the request is decrypted. Your guess was probably one of these two, or both.

### Concrete-to-Abstract Model

**Concrete case.** Maya's browser opens `https://shop.example/welcome`. This is the request it sends after the TLS handshake, shown as decrypted text (header names are case-insensitive, as you know):

```
GET /welcome HTTP/1.1
Host: shop.example
Accept: text/html, application/json;q=0.5
Accept-Language: fr, en;q=0.8
Accept-Encoding: gzip, identity
```

The server replies:

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Language: fr
Content-Encoding: gzip
Content-Length: 1423
Set-Cookie: sid=a91f3c; Path=/; Max-Age=3600; Secure; HttpOnly
```

Three readings of this trace follow.

**1. Host chooses the site.** The IP address got the bytes to the right machine, and the port got them to the right process. That process, a web server program, manages many sites. It reads `Host: shop.example` and picks that site's files and settings. This is **name-based virtual hosting**: the *name* in the request, not the address, selects the site. HTTP/1.1 requires the header, so a request without one gets `400 Bad Request`, a client-fault status.

**2. Accept* headers state preferences; Content-* headers label the result.** Each `Accept*` header lists options with optional weights called **q-values**. A q-value runs from 0 to 1 and defaults to 1, so `fr, en;q=0.8` means "French preferred, English acceptable." The server chooses a **representation**, one concrete byte-form of the resource, and describes it:

| Request preference | Response label | Meaning |
| --- | --- | --- |
| `Accept` | `Content-Type` | The format of the bytes, with a character set for text. |
| `Accept-Language` | `Content-Language` | The human language. |
| `Accept-Encoding` | `Content-Encoding` | A transformation applied to the body, here compression. |

The preferences are requests, not commands. The server may ignore them or answer `406 Not Acceptable`.

**3. Content-Encoding is a wrapper; Content-Type is the contents.** The receiver first removes the wrapper (decompress the gzip) and then interprets the result as HTML. This is encapsulation again. `Content-Length: 1423` counts the bytes *on the wire*, the compressed ones. If the page is 5200 bytes uncompressed, the ratio is $1423 / 5200 \approx 0.27$.

### The invariant: each lookup key picks one thing

```mermaid
flowchart TD
  A["Bytes arrive at IP 203.0.113.10, port 443"] --> B["TLS ClientHello carries SNI: shop.example"]
  B --> C["Server selects the shop.example certificate"]
  C --> D["Decrypted HTTP request is readable"]
  D --> E["Host: shop.example selects the site"]
  E --> F["Accept, Accept-Language, Accept-Encoding select the representation"]
  F --> G["Cookie: sid=a91f3c selects this visitor's stored state"]
  G --> H["Response: Content-Type, Content-Encoding, Set-Cookie"]
```

Each stage uses a different identifier to narrow the choice. This extends your Chapter 1 table:

| Identifier | Picks | Where it lives |
| --- | --- | --- |
| MAC | A link neighbor | Ethernet header |
| IP address | A machine | IP header |
| Port | A process | TCP header |
| SNI / Host | A site (and its certificate) | ClientHello / HTTP header |
| Cookie | A visitor | HTTP header |

**Invariant:** the lower layers deliver bytes to a process, and the names inside the HTTP bytes decide what that process does with them.

### Worked → Faded Practice + Misconception Repair

**Worked example 1: same IP, two sites.** Plain HTTP on port 80 makes the effect visible without TLS:

```
curl -s -H "Host: shop.example" http://203.0.113.10/
curl -s -H "Host: blog.example" http://203.0.113.10/
```

- **Step 1.** Both commands open a TCP connection to the *same* address and port. The network sees no difference.
- **Step 2.** The first request carries `Host: shop.example`, so the server maps it to the shop's files and returns the shop's page.
- **Step 3.** The second request is byte-for-byte identical except for one header value. The server maps it to the blog and returns a different page.
- **Step 4.** Conclusion: the *only* thing that changed between the two answers was the `Host` text. The site is chosen by name, not by address.

**Worked example 2: a cookie turns requests into a session.** The server has no memory of earlier requests. It writes down the state on its own side, keyed by a random token, and gives the token to the client.

1. Response to the first visit: `Set-Cookie: sid=a91f3c; Path=/; Max-Age=3600; Secure; HttpOnly`. The server stores `a91f3c → {language: fr, cart: empty}`.
2. The browser saves `sid=a91f3c` under `shop.example`. `Path=/` means it applies to every path on the site, and `Max-Age=3600` means it expires after 3600 seconds.
3. Every later request to `shop.example` includes `Cookie: sid=a91f3c`. The server looks the token up in its table and recovers the state.

`Secure` means the cookie is only sent over TLS. `HttpOnly` hides it from scripts running in the page. A cookie is a **bearer token**: whoever presents it is treated as the visitor, so the token must be random and unguessable, and an eavesdropper who reads it on an unencrypted link can impersonate the visitor.

> [!question] Faded Step  
> Maya clicks "Add to cart." Her browser sends `POST /cart/add`. Fill in the blanks for the request headers: (a) which header makes the server pick the shop and not the blog? (b) which header lets the server find *her* cart? (c) what does the server need to store so (b) works?

> [!check]- Answer & Why  
> (a) `Host: shop.example`. (b) `Cookie: sid=a91f3c`. (c) A server-side table mapping `a91f3c` to Maya's state, such as her cart. HTTP itself carries no memory, so the memory is the server's table, and the cookie is only the key Maya's browser hands back each time.

> [!question] Faded Step  
> A visitor sends `Accept-Language: de, en;q=0.5`, but the site only has `fr` and `en` versions. What are the plausible server outcomes, and which response header would reveal which one happened?

> [!check]- Answer & Why  
> Two outcomes are plausible: the server falls back to its default representation (often English) with `200`, or it answers `406 Not Acceptable`. Preferences are requests, so either is legal. In the first case, `Content-Language: en` on the response shows what was actually chosen, which is why you read the response labels and not just your own `Accept` headers.

**Misconception 1: "The server finds the site from the IP address alone."**  
*Refutation.* In the first worked example, two commands hit the same IP and port and received different sites. An IP address names a machine, and one machine can host any number of names. The server needs the name *inside* the traffic, from SNI during TLS and from `Host` afterward. An address names where, and the name names what (your Chapter 1 distinction).

**Misconception 2: "HTTP itself remembers the user between requests."**  
*Refutation.* Each request must be understandable on its own. Nothing in the protocol links request 2 to request 1. The apparent memory comes from two cooperating pieces outside the protocol's core: the client returns a cookie, and the server keeps a table behind it. Delete the cookie and the server treats the visitor as a stranger, even though the TCP connection and the user are unchanged.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In your own words: explain why a server needs *both* SNI and the `Host` header to serve many HTTPS sites from one IP and port. What does each one let the server do, and why can't `Host` do both jobs?

> [!check]- Answer & Why  
> SNI is readable in the ClientHello, *before* encryption begins, so the server can pick the correct certificate and complete the handshake. `Host` lives inside the HTTP request, which is encrypted, so it is unreadable until the handshake has already succeeded. `Host` therefore cannot choose the certificate: the choice has to happen earlier, and only SNI is visible then. After decryption, `Host` is what selects the site's content and settings.

> [!question] Novel Application  
> A user reports: "I log in, the page says success, but the next page asks me to log in again." Your trace of the login response shows `Set-Cookie: sid=77be10; Path=/; Secure; HttpOnly`. The user's address bar shows `http://shop.example/` (no TLS). Later requests contain no `Cookie` header at all. Explain the cause and give one fix.

> [!check]- Answer & Why  
> `Secure` tells the browser to send the cookie only over TLS. The user is browsing over plain HTTP, so the browser withholds the cookie (some browsers won't even store it). Without the `Cookie` header, the server has no key into its table and treats every request as a new visitor. The fix is to serve and link the site over HTTPS. This also fixes the exposure `Secure` was guarding against: a bearer token sent in the clear can be read and replayed by an eavesdropper.

### Retention Anchors

**Core primitives**

- `Host` header: the site name inside the request, required by HTTP/1.1.
- Representation: one concrete byte-form of a resource, described by `Content-Type`, `Content-Language`, and `Content-Encoding`.
- `Accept*` headers: weighted preferences (q-values), not commands.
- Cookie: a token stored by the client, returned in `Cookie`, and mapped to state in a server-side table.

**Causal edges**

- Many sites share one IP and port → the name must travel inside the traffic → SNI (for the certificate) then `Host` (for the site).
- HTTP keeps no memory → state lives in the server's table → the cookie is the key that makes requests linkable.
- A bearer token grants whatever it points to → it must be unguessable, and `Secure` keeps it off unencrypted links.

**Boundary conditions**

- The server may ignore `Accept*` preferences or answer `406`; read the response labels to learn what it chose.
- A cookie's attributes (`Path`, `Max-Age`, `Secure`, `HttpOnly`) control when it is stored and sent. A missing `Cookie` header on later requests points at those rules or at a deleted cookie.
- A missing `Host` on an HTTP/1.1 request is a client fault (`400`).

**Next:** ch13.it05 asks what happens when the same representation is fetched again and again, introducing caching and conditional requests.
