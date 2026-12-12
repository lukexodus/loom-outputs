## Versions, resumption, and 0-RTT

### Advance Organizer

**Where this fits.** In ch12.it07 you followed the TLS 1.3 handshake: hellos, an ephemeral key exchange, the server proving who it is with `Certificate`, `CertificateVerify` and `Finished`, then a switch to application keys. In ch12.it08 you saw the record layer, where every protected chunk travels as a record with a type, version, length and encrypted payload. This unit asks a cost question about that machinery: *how many times must the client wait for the server before it may send its first request, and can a returning client wait less?*

**The problem.** A *round trip* (RTT) is the time for a message to reach the server and the reply to return. On long paths, propagation delay (distance / signal speed, from ch01.it03) dominates the RTT, and no faster hardware changes it. The only way to speed up setup is to **wait for fewer replies**. Three ideas do this, and each one moves a security promise:

1. **Newer version (TLS 1.3 vs 1.2):** fewer round trips and a smaller menu of options.
2. **Session resumption:** reuse a secret from an earlier handshake.
3. **0-RTT early data:** send the first request inside the very first message.

**Conventions used throughout.** We count only round trips and ignore transmission, processing and queuing time. We assume RTT = 100 ms. "First response byte" means the time from the first TCP SYN until the first byte of the reply arrives.

> [!question] Entry Prediction  
> A phone is 100 ms (RTT) from a server. The TCP three-way handshake costs 1 RTT, as in ch08.it02. From ch12.it07 you know a full TLS 1.3 handshake takes 1 RTT after TCP. Commit to two numbers before reading on:  
> (a) How long until the first response byte on a **first-ever** TLS 1.3 visit?  
> (b) What is the **lowest conceivable** time for a **returning** visitor, if the first request could ride along with the first TLS message?
>
> > [!check]- Answer & Why  
> > (a) **300 ms.** TCP takes 100 ms. The TLS handshake takes another 100 ms, because the client must wait for the server's reply before it can send encrypted data. The request and response take a final 100 ms.  
> > (b) **200 ms.** TCP still takes 100 ms, because TLS runs on top of a TCP byte stream and the stream must exist first. If the request travels inside the first TLS message, the TLS wait disappears. Only the request and response round trip remains, which is the 100 ms. This is "0-RTT": zero *extra* round trips on top of TCP.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a coffee-shop loyalty card

Ana uses a coffee shop's app. On her first visit the barista checks her ID (like authentication) and hands her a sealed, stamped envelope. Only the shop can open that envelope, and it records "this person was verified." On later visits she hands over the envelope, and the barista opens it and recognizes the shop's own seal. Nobody re-checks her ID. Two questions follow:

- Was she *authenticated* on the second visit? Yes, by proof that she holds something only a verified visit could have produced.
- If she orders by shouting a request over the counter together with the envelope, and a thief copies exactly what she handed over and hands it to a second barista, what happens? That is the replay problem we meet later.

#### Representational: round trips to first response

The invariant is $n_{\text{TLS}}$, the number of server replies the client must wait for before it may send its first request.

| Path | $n_{\text{TCP}}$ | $n_{\text{TLS}}$ | Request/response | Total RTTs | Time at 100 ms |
| --- | --- | --- | --- | --- | --- |
| TLS 1.2, full handshake | 1 | 2 | 1 | 4 | 400 ms |
| TLS 1.2, resumed | 1 | 1 | 1 | 3 | 300 ms |
| TLS 1.3, full handshake | 1 | 1 | 1 | 3 | 300 ms |
| TLS 1.3, resumed (PSK) | 1 | 1 | 1 | 3 | 300 ms |
| TLS 1.3, resumed with 0-RTT | 1 | 0 | 1 | 2 | 200 ms |

#### Abstract rule

$$
T_{\text{first byte}} \approx (n_{\text{TCP}} + n_{\text{TLS}} + 1)\times \text{RTT}
$$

Look at the fourth row. **TLS 1.3 resumption does not save a round trip over a TLS 1.3 full handshake.** It saves bytes and computation: no certificate chain to send, no signature to verify. The round trip is saved only when the first request rides along (0-RTT) or, in TLS 1.2, when resumption shortens the 2-round-trip handshake to 1.

#### Worked Example: TLS 1.2 full handshake, 100 ms RTT

1. **TCP (0 to 100 ms).** SYN goes out and SYN-ACK returns. The client's final ACK carries the `ClientHello`. *Why it matters:* TLS needs a byte stream, so TCP's round trip is always paid first.
2. **First TLS round trip (arrives at 200 ms).** The `ClientHello` lists versions and a menu of cipher options but **no key share**. The server's reply contains `ServerHello` (its choices), `Certificate`, `ServerKeyExchange` (its Diffie-Hellman public value) and `ServerHelloDone`. *Why the client sent no key share:* TLS 1.2 lets the server choose the key-exchange method, and the client cannot compute a public value before knowing it.
3. **Second TLS round trip (arrives at 300 ms).** The client sends `ClientKeyExchange`, `ChangeCipherSpec` and `Finished`. The server verifies and answers with its own `ChangeCipherSpec` and `Finished`. *Why this round trip exists:* the client's key material could not be sent until the server's choices were known.
4. **Request and response (arrives at 400 ms).** Only now can the encrypted request go out.

> [!question] Faded Example 1 (partial)  
> Same setup, TLS 1.3 full handshake. Fill in the blanks: TCP completes at ___ ms. The `ClientHello` already contains a ___ , so the server's single reply can include `ServerHello`, the certificate material, and `Finished`. The client sends its own `Finished` plus the request at ___ ms, and the response arrives at ___ ms.
>
> > [!check]- Answer & Why  
> > TCP completes at **100 ms**. The `ClientHello` contains a **key share**, so the server can compute keys immediately. The reply arrives at **200 ms**, the client sends `Finished` and the request then, and the response arrives at **300 ms**. TLS 1.3 removed one round trip by having the client *guess* a key-exchange group up front instead of waiting to be told.

> [!question] Faded Example 2 (unassisted)  
> A returning phone has a valid ticket and RTT = 60 ms. It uses TLS 1.3. Request A views a shop's public opening hours. Request B pays for an order. Compute the first-response time for each request under (i) waiting for the handshake and (ii) 0-RTT early data. Then say which option you would allow for each request.
>
> > [!check]- Answer & Why  
> > (i) Waiting: $(1+1+1)\times 60 = 180$ ms for either request. (ii) 0-RTT: $(1+0+1)\times 60 = 120$ ms. Allow 0-RTT for **A**: running it twice just shows the same hours twice. For **B**, wait the 180 ms: an attacker who replays the early message could cause the payment to run twice. The 60 ms saved is not worth a duplicate charge.

### First-Principles Mechanism & Misconceptions

#### Why 1.2 needed two round trips, and what else changed

In TLS 1.2 the client only learned the key-exchange parameters from the server's reply. TLS 1.3 reverses this: the client sends a key share in the `ClientHello` and the server adapts. If the client guessed a group the server does not support, the server sends a `HelloRetryRequest` and the handshake costs one extra round trip. That is the boundary condition on "1-RTT."

The second change is the option menu. A negotiation menu is only as safe as its weakest item the server still accepts. TLS 1.2 *permits* weak items, although a well-configured server can avoid them. TLS 1.3 *cannot* select them.

| Property | TLS 1.2 | TLS 1.3 |
| --- | --- | --- |
| Key exchange | Static RSA allowed (no forward secrecy: a stolen server key decrypts recorded traffic) or ephemeral DH | Ephemeral (EC)DH only |
| Bulk encryption | Includes CBC-mode ciphers and RC4 | AEAD only |
| Renegotiation, compression | Present (both later caused attacks) | Removed |
| Certificate visible to a passive observer | Yes (plaintext) | No (encrypted after `ServerHello`) |
| Hostname (SNI) visible | Yes | Yes (sent in the `ClientHello`, before any key exists) |
| Version selection | `ClientHello` version field | `supported_versions` extension; legacy fields frozen at 1.2 values |

A TLS 1.3 server that falls back to an older version plants a marker in its random value. A TLS 1.3-capable client that sees the marker knows someone forced the downgrade and aborts.

#### What resumption actually does

At the end of a full handshake the server sends a **ticket**, which is the loyalty-card envelope. It is the server's saved state, encrypted under a *ticket key* only the server holds, so the client stores it but cannot read it. The client also keeps a secret derived from the handshake. In TLS 1.3 that secret is the **PSK** (pre-shared key: a secret both sides already know before the new handshake starts).

On the next connection:

1. The client puts the ticket and a **binder** in its `ClientHello`. The binder is a keyed hash (an HMAC) over the hello, computed with the PSK. It proves the client holds the PSK.
2. The server opens the ticket, recovers the same PSK, and checks the binder.
3. Both sides' `Finished` messages can only be computed by someone holding the PSK, so each proves itself to the other.
4. No certificate is sent and no signature is made. If the client also sends a fresh Diffie-Hellman share (the usual mode), the new traffic keys keep **forward secrecy**.

> [!question] Misconception 1: Predict  
> A colleague says: "Resumption skips authentication entirely: the server just takes the client's word that it's the same visitor." Predict whether this is right, and what could go wrong if it were.
>
> > [!check]- Answer & Why  
> > **Refute.** Authentication still happens, by a different proof. Only a party that completed a verified handshake (or decrypted the ticket with the ticket key) can derive the PSK, and `Finished` must be computed with keys derived from it. A stranger holding a copied ticket but not the PSK fails the binder check.  
> > **Repair.** Resumption *inherits* authentication from the earlier handshake instead of redoing the certificate check. The boundary condition is that if something about the server's certificate or key changed since the ticket was issued, the resumed session does not re-examine it. That is why tickets carry a limited lifetime. TLS 1.3 caps it at 7 days.

### 0-RTT early data and the replay problem

With a PSK in hand, the client can derive an **early key** from the PSK and the `ClientHello` alone. It encrypts its first request with that key and sends it immediately after the hello, before any server reply. This is **early data**. The server may accept or reject it. If it rejects, the client re-sends the data after the handshake completes, which costs bandwidth but no correctness.

A **replay** is when an attacker records bytes and later sends the identical bytes again. Normal TLS data resists replay because every connection's keys include a fresh random value from the server, so recorded bytes from connection A fail the `Finished` check in connection B. The early key has no such server contribution. A recorded first flight decrypts correctly every time it is sent.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Observer on path
    participant S as Server
    C->>S: ClientHello with ticket, binder, early_data
    C->>S: Early data (request R), encrypted with early key
    A-->>A: Copies the whole first flight
    S->>C: ServerHello, Finished
    Note over S: Executes R once
    A->>S: New TCP connection, same recorded first flight
    Note over S: Decrypts fine, nothing fresh to reject it
    Note over S: Executes R again unless anti-replay state exists
```

The attacker cannot read or change `R`. It can only repeat it. TCP does not help: sequence numbers deduplicate within one connection, but the attacker opens a *new* connection (the three-way handshake from ch08.it02 happens again), so TCP sees a new conversation. Servers can add anti-replay defenses such as single-use tickets or a recorded-hellos window, but they need shared state across every machine that holds the ticket key. [Inference] Many deployments therefore disable 0-RTT or allow it only for narrow request types; practice varies by operator.

Early data also lacks forward secrecy: its key comes from the PSK alone, so a later theft of the ticket key exposes it.

```mermaid
flowchart TD
    A["Client wants to send a request"] --> B{"Holds a valid ticket?"}
    B -- No --> C["Full 1-RTT handshake, then send"]
    B -- Yes --> D{"Harmless if the server runs it twice?"}
    D -- Yes --> E["May send as 0-RTT early data"]
    D -- No --> F["Resume with PSK, wait for handshake, then send"]
```

**Which requests qualify?** Those that are harmless to run twice: looking something up, with no counter incremented and no one-time token consumed. A request that *looks* like a lookup but triggers logging with side effects, or burns a single-use link, does not qualify. A later unit gives the web's formal names for this "harmless to repeat" property.

> [!question] Misconception 2: Predict  
> A colleague says: "0-RTT data is encrypted, so it's exactly as safe as normal TLS data." Name one attack that works on early data but not on data sent after the handshake.
>
> > [!check]- Answer & Why  
> > **Refute.** Encryption protects *secrecy* and *tampering*. Replay is a different threat. An on-path observer copies the first flight and resends it in a new connection, and the server accepts it because the early key depends only on the PSK and the hello, both of which the copy repeats exactly.  
> > **Repair.** Normal data is safe from this because the server's fresh random value makes keys unique per connection. Early data has no such value yet. Treat 0-RTT as "encrypted, authenticated, but replayable, and without forward secrecy," and send only requests that are harmless to repeat.

### Contrasting Cases

| Case | Round trips to first response | What is sent | Replay exposure | Verdict |
| --- | --- | --- | --- | --- |
| **A.** TLS 1.2, resumed via ticket | 3 (300 ms) | Session state in ticket; no certificate; client still waits one TLS round trip | None for data (fresh server random each connection) | Resumption saves a round trip *because 1.2's full handshake was 2*. |
| **B.** TLS 1.3, resumed via PSK, request after handshake | 3 (300 ms) | Ticket and binder; no certificate, no signature | None | Saves bytes and CPU, **not** a round trip over TLS 1.3's full handshake. |
| **C.** TLS 1.3, 0-RTT, "show opening hours" | 2 (200 ms) | Request inside the first flight | Replayable, but a repeat shows the same hours | Safe use of early data. |
| **D.** TLS 1.3, 0-RTT, "pay for order" | 2 (200 ms) | Same | Replay could charge twice | **Non-example**: this request must wait for the handshake. |

The contrast to carry away is that A and B look like the same idea but save different things, while C and D have identical wire behavior but opposite safety. Safety is decided by the *meaning of the request*, not by the protocol.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why TLS 1.2's full handshake needs one more round trip than TLS 1.3's, and name the one scenario where a TLS 1.3 handshake costs an extra round trip.
>
> > [!check]- Answer & Why  
> > In 1.2 the client had to wait for the server's key-exchange choice before it could send its own key material, so key exchange took two flights. In 1.3 the client guesses a group and sends a key share in the `ClientHello`, so the server can finish its side in one reply. If the guess is wrong, the server sends a `HelloRetryRequest` and a round trip is added.

> [!question] 2. Mechanism recall  
> What does the binder in a resumed `ClientHello` prove, and why can a thief who copied only the ticket not resume?
>
> > [!check]- Answer & Why  
> > The binder is a keyed hash made with the PSK, so it proves the sender holds the PSK. The ticket alone is a sealed envelope the client cannot read, and the PSK is a separate secret the client derived during the original handshake. Without the PSK the thief cannot produce a valid binder, and `Finished` could not be computed either.

> [!question] 3. Discrimination  
> A phone on a 200 ms RTT link reconnects with a valid ticket under TLS 1.3. For each request, say whether 0-RTT is acceptable: (a) fetch a public product image, (b) submit a bank transfer, (c) request a one-time download link that expires after first use.
>
> > [!check]- Answer & Why  
> > (a) **Acceptable**: repeating it changes nothing. (b) **Not acceptable**: a replay could move money twice. (c) **Not acceptable**: a replayed copy could consume the link before the real user, even though it looks like a read. The test is "harmless if the server executes it twice," and it must hold for the real side effects, not just the look of the request. Waiting costs $(1+1+1)\times 200 = 600$ ms instead of $400$ ms.

> [!question] 4. Novel transfer  
> A site runs three servers behind one name. Each has its **own** ticket key, and none share state. A client holding a ticket issued by server 1 reconnects and lands on server 3. What happens, and what does this imply for deploying anti-replay protection for 0-RTT?
>
> > [!check]- Answer & Why  
> > Server 3 cannot decrypt the ticket because it does not hold server 1's ticket key. It falls back to a full handshake, so the client pays the full cost instead of a resumed one. Tickets still work, just with a lower hit rate. For anti-replay, state that records "this hello was already seen" lives on one machine. A replayed flight sent to a *different* server would not be recognized, which is why anti-replay for 0-RTT needs either shared state across the group or restricting 0-RTT to harmless requests.

> [!question] 5. Spiral link (ch08.it02 and ch01.it03)  
> Why can 0-RTT never reduce a connection's first-response time below $2\times\text{RTT}$ when TLS runs over TCP? And which of the four delays does resumption reduce, which does it leave unchanged?
>
> > [!check]- Answer & Why  
> > TLS rides on a TCP byte stream, so the three-way handshake (1 RTT) must complete first, and the request/response needs 1 more RTT: $1+0+1=2$. Resumption reduces **processing delay** (no certificate chain parsing or signature verification) and reduces the **number of times** you pay propagation delay. It leaves propagation delay per trip, set by distance and signal speed, unchanged.

### Retention Anchors

- **Primitives:** round trip (RTT); ticket (server's sealed state, held by client); PSK (secret derived from an earlier handshake); binder (keyed hash proving PSK possession); early data (request sent inside the first flight); replay (recorded bytes sent again).
- **Causal edges:** client guesses a key share, so TLS 1.3 needs one fewer round trip than 1.2. Server cannot be tricked into weak options because 1.3 removed them from the menu. PSK possession gives mutual proof, so resumption authenticates without a certificate. Early key depends only on PSK and hello, so early data is replayable and not forward-secret. Per-connection server randomness makes normal data replay-resistant.
- **Timing rule:** $T \approx (n_{\text{TCP}} + n_{\text{TLS}} + 1)\times\text{RTT}$. TLS 1.3 resumption saves bytes and CPU, and saves a round trip only with 0-RTT.
- **Refuted:** "Resumption skips authentication": it inherits it via the PSK. "0-RTT is as safe as normal data": it is encrypted but replayable, and so only requests harmless to repeat may use it.
