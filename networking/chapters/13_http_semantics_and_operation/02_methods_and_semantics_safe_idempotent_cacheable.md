## Methods and semantics: safe, idempotent, cacheable

### Advance Organizer

The last unit showed what an HTTP message looks like: a start line, headers, and an optional body, framed by CRLF and by `Content-Length` or chunked encoding. In a request, the start line is `METHOD target version`. This unit explains what the **method** (the first word) and the **target** (the second) promise.

The problem is that a network drops things. When a request gets no answer, the sender cannot tell whether the server never saw it or saw it and acted. The software in between (browsers, crawlers, caches) must decide whether it can quietly repeat or skip a request. It can only decide that if the method carries a published promise about side effects. Those promises are **safe**, **idempotent**, and **cacheable**.

> [!question] Entry Prediction  
> A client sends a request, then the connection breaks before any response arrives. The client cannot tell whether the server processed it. Which of these could a library resend automatically, without asking the user?
>
> 1. `GET /orders/42`
> 2. `PUT /orders/42` (replace order 42 with the enclosed data)
> 3. `POST /orders` (create a new order)
> 4. `DELETE /orders/42`
>
> Commit to a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > Requests 1, 2, and 4 can be resent. Repeating them leaves the server in the same state as sending them once. Request 3 cannot: if the first copy was processed, a resend creates a second order, and the customer is charged twice. The rest of the unit explains where that guarantee comes from and what it does not cover.

### Intuition to Formalism (Concreteness Fading)

**Concrete: a thermostat.** Three things you can do with one:

- *Read* the temperature. Nothing changes, and doing it ten times is harmless.
- *Set* it to 20°C. Doing it once or ten times leaves it at 20°C.
- *Raise* it by 1°C. Ten presses leave it at 30°C, not 21°C.

The first is **safe**. The second is **idempotent** but not safe. The third is neither. The same split drives web APIs.

**Representational: what HTTP names things with.** HTTP uses two words for this.

- A **resource** is the thing a URL names, such as "order 42". It lives on the server.
- A **representation** is a snapshot of that resource's current state written as bytes, such as a JSON text describing the order. Clients receive and send representations, never the resource itself.

A URL splits into parts, each answering a different question:

`https://shop.example.com:8443/orders/42?expand=items&lang=en#details`

| Part | Value here | Role | In the request line? |
| --- | --- | --- | --- |
| scheme | `https` | Which protocol stack to use (here TCP, then TLS, then HTTP) | No |
| authority | `shop.example.com:8443` | Host name (resolved by DNS) plus optional port; where to connect. If the port is omitted, the scheme's default applies (443 for `https`) | No |
| path | `/orders/42` | Which resource on that server | Yes |
| query | `expand=items&lang=en` | `key=value` pairs joined by `&`, adjusting how the resource is read or selected | Yes |
| fragment | `details` | A position inside the result, used only by the client | Never sent |

Characters that would break the syntax, such as a space or `&` inside a value, are escaped as `%20`, `%26`, and so on, the same escaping idea you saw for delimiters. The request line for the URL above is `GET /orders/42?expand=items&lang=en HTTP/1.1`.

**Abstract: the rules.** Let a request's *intended effect* be a change to server state $S$.

- **Safe:** the client neither asks for nor is responsible for any state change. The server may still write a log line or bump a counter, but that is not the client's doing.
- **Idempotent:** applying the intended effect twice leaves the same state as applying it once, written $\text{effect}(\text{effect}(S)) = \text{effect}(S)$. Every safe method is idempotent, because a no-change effect repeated is still no change.
- **Cacheable:** a stored copy of the response may be reused to answer a later, equivalent request without contacting the server. (How long a copy stays acceptable is a separate topic for a later unit.)

### First-Principles Mechanism & Misconceptions

#### Why retries depend on idempotency

The client's only evidence of failure is silence. Silence looks identical whether the request or the response was lost.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    alt Request lost on the way
        C-xS: POST /orders
        Note over C: timeout, silence
        Note over S: order never created
    else Response lost on the way back
        C->>S: POST /orders
        Note over S: order created
        S--xC: response
        Note over C: timeout, silence
    end
    Note over C: Both cases look identical. Is a resend safe?
```

For `PUT /orders/42` the answer is yes: in both cases the resend leaves order 42 with the same contents. For `POST /orders` the answer is no: in the second case the resend creates a duplicate. So an automatic retry is allowed exactly when the method is idempotent.

#### Why prefetching and caching depend on safety

- **Prefetching.** A browser may load a linked page before you click, and a crawler follows every link it finds. Both only follow `GET` links, on the promise that `GET` changes nothing. If a site exposed "delete order" as `GET /orders/42/delete`, one crawler visit would erase the data.
- **Caching.** Reusing a stored copy means the server never sees the repeated request. That is harmless only if the request would not have changed anything. So caching is built around safe methods, mainly `GET` and `HEAD`.

#### The six methods

| Method | Meaning | Safe | Idempotent | Cacheable |
| --- | --- | --- | --- | --- |
| GET | Return a representation of the resource | Yes | Yes | Yes |
| HEAD | Like GET but headers only, no body | Yes | Yes | Yes |
| POST | Process the enclosed data by the resource's own rules (create, submit, trigger) | No | No | Only in narrow cases; treat as no |
| PUT | Replace the resource's state with the enclosed representation | No | Yes | No |
| PATCH | Apply a partial change | No | Not guaranteed | No |
| DELETE | Remove the resource | No | Yes | No |

PATCH depends on the patch's content. "Set `status` to `shipped`" is idempotent. "Add 1 to `quantity`" is not.

> [!question] Misconception check: "POST is more secure than GET"  
> Predict: you move a request from `GET /login?user=ana&pw=hunter2` to `POST /login` with the same data in the body. Can someone watching the network now read the password less easily?
>
> > [!check]- Answer & Why (Predict → Refute → Repair)  
> > **Refute:** No. Query and body are both bytes inside the same message. Without TLS, an eavesdropper reads either one. With TLS, both are protected equally, because TLS encrypts the whole stream. The method does not change confidentiality.  
> > **Where the belief comes from:** URLs get copied into browser history, bookmarks, and server logs, so secrets placed in a query leak in those places.  
> > **Repair:** Protect data with TLS and keep secrets out of URLs. Pick the method for its semantics (safe or not, idempotent or not), not for secrecy.

> [!question] Misconception check: "Idempotent means the same response every time"  
> Predict: you send `DELETE /orders/42` twice. The first response confirms the deletion, and the second response differs. Is DELETE therefore not idempotent?
>
> > [!check]- Answer & Why (Predict → Refute → Repair)  
> > **Refute:** DELETE is still idempotent. The definition concerns the server-side effect, not the response text. After one or two deletes, order 42 is gone, so the state is identical. The second response may well differ (it may say the order is already gone).  
> > **Repair:** Ask "does the state end up the same?", not "does the answer read the same?" Likewise, `GET /clock` returns a different time every call and is still safe, because it changes nothing.

#### Boundary conditions

These are promises, not enforcement. HTTP cannot stop a server from implementing `GET /delete`. Clients and intermediaries (any device between client and server that passes messages along, such as a cache) trust the promise anyway. When a server breaks it, prefetching, retrying, and caching quietly do damage. This is the contract idea from earlier in the course: the method is the interface, and what happens behind it is implementation. A server that breaks the contract turns it into a leaky abstraction.

### Contrasting Cases

| Case | Request | Safe? | Idempotent? | What automation may do |
| --- | --- | --- | --- | --- |
| A | `GET /orders/42` | Yes | Yes | Retry, prefetch, cache |
| B | `PUT /orders/42` with a full order body | No | Yes | Retry after silence; never prefetch or cache |
| C | `PATCH /orders/42` with `{"status":"shipped"}` | No | Yes, by the content of this patch | Retry is reasonable; the method alone does not guarantee it |
| D | `POST /orders` | No | No | Nothing automatic; a human or app logic must decide |
| **Non-example** | `GET /orders/42/delete` | Claims yes, actually no | Declares it | Breaks the contract: a prefetcher or crawler deletes data |

Cases B and C differ in only one word, but B's guarantee comes from the method while C's comes from the patch content. The non-example shows that the method name is only as trustworthy as the server's honesty.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Explain in two or three sentences why a client may automatically retry a `PUT` after a timeout but not a `POST`.
>
> > [!check]- Answer & Why  
> > After a timeout the client cannot tell whether the request or the response was lost. `PUT` replaces state with a given value, so a second copy leaves the same state as one copy, and the retry cannot do harm. `POST` runs the resource's own processing, such as creating an order, so a second copy after a lost response creates a duplicate.

> [!question] Discrimination  
> Classify each as safe / idempotent / cacheable (yes or no for each): (a) `HEAD /report.pdf`, (b) `DELETE /sessions/9`, (c) `PUT /users/7/email` with a new address.
>
> > [!check]- Answer & Why  
> > (a) safe, idempotent, cacheable: it reads headers only. (b) not safe, idempotent, not cacheable: removing an already-removed session leaves the same state. (c) not safe, idempotent, not cacheable: writing the same address twice leaves one address. A change to server state rules out safe, and a state-changing request must reach the server, so it is not cacheable.

> [!question] Novel transfer  
> A shop's "add to cart" button sends `POST /carts/9/items` with `{"item":55}`. Mobile users on flaky networks end up with two or three copies of an item. Propose a redesign using the properties from this unit, and say what remains impossible to guarantee.
>
> > [!check]- Answer & Why  
> > Redesign it as `PUT /carts/9/items/55` with `{"quantity":2}`. The client now states the desired end state ("item 55, quantity 2") instead of an increment, so a retry after silence converges on the same cart. What remains: HTTP does not enforce idempotency, so the server must implement the endpoint to genuinely set rather than add. A common workaround when `POST` is unavoidable is a unique key the client attaches to each logical operation so the server can spot duplicates. That convention is not part of the method definitions.

> [!question] Spiral link: abstraction, interfaces, and contracts  
> A developer builds `GET /reports/refresh`, which rebuilds a report from the database and takes two minutes of server time. A link-prefetching browser extension loads it every time any page links to it. Which part of the method contract was violated, and who bears the cost?
>
> > [!check]- Answer & Why  
> > The server used `GET`, which promises safety, but the operation is expensive and changes state. Prefetchers rely on that promise, so the extension behaved correctly and the server's implementation broke the interface. The server bears the cost. The fix is to expose the operation as `POST`, which makes no safety promise, so intermediaries leave it alone.

### Retention Anchors

- A URL splits into scheme (which protocol), authority (where to connect), path (which resource), query (parameters), and fragment (client-only). The request line carries only the path and query.
- A resource is the named thing on the server; a representation is a byte snapshot of its state.
- **Safe** means no client-requested state change, so a repeat is harmless. **Idempotent** means a repeated request leaves the same state as one. Safe implies idempotent. Cacheable means a stored response may answer a later equivalent request.
- GET and HEAD are safe, idempotent, and cacheable. PUT and DELETE are idempotent only. POST is neither. PATCH depends on its content.
- Silence after a request cannot distinguish a lost request from a lost response, so automatic retries are allowed only for idempotent methods.
- Prefetching and caching require safety, because they skip or add requests the user never made.
- Refuted: POST is not more secure than GET, since confidentiality comes from TLS and from keeping secrets out of URLs.
- Refuted: idempotent means the same server state, not the same response text.
- Safe and idempotent are promises the server must honor; HTTP cannot enforce them.
