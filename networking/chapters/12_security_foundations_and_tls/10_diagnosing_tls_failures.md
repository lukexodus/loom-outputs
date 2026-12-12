## Diagnosing TLS failures

### Advance Organizer

**Goal.** When a secure connection fails with text like `certificate verify failed` or `handshake failure`, you will read the message and name the exact mechanism that failed. You will also predict what a packet capture shows and say which side must fix it. Then you will retell the whole web-fetch journey with TLS expanded, including its cost in round trips. A **round trip (RTT)** is the time for a message to reach the other side and its answer to return.

**Prerequisites (one-line refreshers).**

- *TLS record layer (ch12.it08):* every TLS message rides inside a record with a type byte (21 = alert, 22 = handshake, 23 = application data), a version, and a length.
- *Versions, resumption, 0-RTT (ch12.it09):* TLS 1.3 adds one round trip after TCP, TLS 1.2 adds two, and resumption or early data can save more.
- *Diagnosing name resolution (ch10.it04):* resolution failures look like NXDOMAIN, SERVFAIL, or a timeout before any connection is attempted.
- *Diagnosing the transport layer (ch08.it10):* TCP failures look like refused, timed out, reset, or stalled.

**When this procedure applies.** You have an address and TCP connected (a SYN-ACK came back), but the secure setup did not finish. If DNS or TCP failed first, use those units' procedures instead.

**Three new ideas.** (1) Certificate failures. (2) Negotiation failures. (3) Three tools for seeing them: `openssl s_client`, `curl -v`, and a capture of hellos and alerts.

> [!question] Entry Prediction  
> A teammate runs `curl https://shop.example.test/` and sees:  
> `curl: (60) SSL certificate problem: unable to get local issuer certificate`  
> They say: "The network is flaky. Just add `-k`." Before reading on, predict:
>
> 1. Did packets travel to the server and back?
> 2. What exactly does `-k` stop doing?
> 3. What is a better first move?

> [!check]- Answer & Why
>
> 1. **Yes.** A program can only complain about a certificate after the server has sent one. So DNS worked, TCP connected, the ClientHello went out, and the server's reply came back. A dead network produces timeouts or refusals, never a message that analyzes a certificate.
> 2. **It stops checking who answered.** `-k` skips certificate verification. The connection is still encrypted, but the client no longer confirms that the party it reached is the server it asked for. That removes server authentication. It does not merely hide a warning.
> 3. **Look at what the server sent.** Print the certificate chain (with `openssl s_client`) and compare it with the five certificate failure mechanisms below. The error text narrows it to one family, and the chain decides which member.

---

### Conceptual Why + Worked Example

#### Concrete picture: the doorkeeper

Imagine entering a building where a doorkeeper must be sure you reached the right office before you hand over anything private. The office shows an ID card, which is the **certificate**. The doorkeeper asks four questions:

1. Is today inside the dates printed on the card?
2. Does the name on the card match the office I asked for?
3. Was the card stamped by an issuer I recognize?
4. Are the stamps connected, with no missing link between the card and that issuer?

If any answer is no, the doorkeeper refuses and says why. In TLS that refusal is a short message called an **alert**: a severity (warning or fatal) plus a description number saying why. A fatal alert ends the handshake.

Separately, both sides must agree how to talk: protocol version, cipher suite (the bundle of encryption and authentication algorithms), and which application protocol runs inside. That agreement is **negotiation**. The two families fail differently, and the procedure below separates them.

#### Representational picture: an alert in bytes

An alert is a record with type 21 and a 2-byte body:

```
15 03 03 00 02   02 28
|  |     |       |  |
|  |     |       |  description 0x28 = 40 = handshake_failure
|  |     |       level 2 = fatal
|  |     length = 2
|  version bytes (can vary by implementation)
type 21 = alert
```

`curl -v` prints an alert as one number, 256 × level + description. A fatal handshake_failure prints as `(552)`, because $2 \times 256 + 40 = 552$. `(IN)` means it came from the server and `(OUT)` means curl sent it.

| Number | Name | Usually means |
| --- | --- | --- |
| 0 | close_notify | orderly end of the connection |
| 40 | handshake_failure | no acceptable set of parameters (often no shared cipher suite) |
| 42 / 45 / 46 | bad_certificate / certificate_expired / certificate_unknown | the receiver rejected the certificate it was shown |
| 48 | unknown_ca | the issuer is not trusted |
| 70 | protocol_version | no shared version |
| 112 | unrecognized_name | the requested name is not hosted here |
| 120 | no_application_protocol | no shared application-protocol label |

The key point is that **the sender of an alert is the side that detected the problem.** Certificate verdicts come from the client, because the client does the checking. Negotiation refusals mostly come from the server, because the server holds the final say on what it accepts.

#### The procedure

1. **Place the failure.** Confirm resolution and TCP succeeded, so you know this is a TLS problem.
2. **Read the message.** Find the alert description or the verify code, and note who sent it.
3. **Classify.** Certificate family, negotiation family, or no TLS verdict at all (silence, reset, or abrupt close).
4. **Run one discriminating test.** Change a single variable and see whether the symptom moves.
5. **Predict the capture, then fix on the correct side.**

```mermaid
flowchart TD
    A["Secure fetch fails"] --> B{"DNS answer and TCP connect OK?"}
    B -- "no" --> L["Use the DNS or transport procedure"]
    B -- "yes" --> C{"What does the error text or capture show?"}
    C -- "verify error or certificate alert" --> D["Certificate failure: check dates, name, chain"]
    C -- "handshake_failure, protocol_version, no_application_protocol, unrecognized_name" --> E["Negotiation failure: compare ClientHello offers with server settings"]
    C -- "silence, RST, or EOF with no alert" --> F["No TLS verdict: middlebox, crash, or timeout. Capture both sides"]
```

#### The five certificate failures

The client's four questions give five distinct failures. The "Verify code" column shows what `openssl s_client` prints, and the next column shows typical `curl` wording.

| Failure | Question that failed | Verify code (s_client) | curl text (typical) | Usual fix |
| --- | --- | --- | --- | --- |
| Expired | Time: now is after the end date | 10 certificate has expired | certificate has expired | Server renews the certificate (or fix a client clock that runs ahead) |
| Not yet valid | Time: now is before the start date | 9 certificate is not yet valid | certificate is not yet valid | Almost always a client clock that is behind (**clock skew**: a machine's clock differing from real time) |
| Name mismatch | Name: requested name is not among the certificate's subject alternative names | 62 Hostname mismatch (only if you pass `-verify_hostname`) | no alternative certificate subject name matches | Server presents the right certificate, or the client asks for the right name |
| Unknown issuer | Issuer: the signing CA is not in the client's **trust store** (its list of trusted root CAs) | 20, or 18/19 if self-signed | unable to get local issuer certificate | Add the CA to the client, or use a publicly trusted certificate |
| Missing intermediate | Chain: server sent only the leaf, so the link to a trusted root is absent | usually 20 and/or 21 | unable to get local issuer certificate | Server sends leaf plus intermediate |

Two of these look identical from the client's seat: unknown issuer and missing intermediate. Telling them apart is the skill the worked example practices.

Wildcard names match exactly one label. `*.example.test` covers `shop.example.test` but not `a.b.example.test` or bare `example.test`.

#### Worked example: "unable to get local issuer certificate"

Representative output (wording varies by version), with lines unrelated to TLS omitted:

```
$ curl -v https://shop.example.test/
* Trying 203.0.113.10:443...
* Connected to shop.example.test (203.0.113.10) port 443
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* TLSv1.3 (IN), TLS handshake, Encrypted Extensions (8):
* TLSv1.3 (IN), TLS handshake, Certificate (11):
* TLSv1.3 (OUT), TLS alert, unknown CA (560):
* SSL certificate problem: unable to get local issuer certificate
curl: (60) SSL certificate problem: unable to get local issuer certificate
```

**Step 1: place the failure.** The line `Trying 203.0.113.10` shows resolution worked, and `Connected` shows TCP worked. *Why:* these two lines rule out the DNS and transport procedures, so the fault is in TLS.

**Step 2: read the message.** The last handshake line is `(OUT)`, so curl sent the alert. It is `unknown CA (560)`, and $560 - 512 = 48$, which is unknown_ca. *Why:* an `(OUT)` alert means the client is the complainer, which fits the certificate family.

**Step 3: classify.** Certificate family, and specifically an issuer or chain problem. Dates and names are not implicated.

**Step 4: discriminating test.** Print what the server actually sent:

```
$ openssl s_client -connect shop.example.test:443 \
    -servername shop.example.test -showcerts </dev/null
depth=0 CN = shop.example.test
verify error:num=20:unable to get local issuer certificate
verify error:num=21:unable to verify the first certificate
---
Certificate chain
 0 s:CN = shop.example.test
   i:CN = Example Issuing CA 1
...
Verify return code: 21 (unable to verify the first certificate)
```

*Why `</dev/null`:* `s_client` waits for typed input, and end-of-input lets it exit. *Why the chain matters:* only one certificate (depth 0) was sent. Its issuer `Example Issuing CA 1` has a different name from its subject, so it is not a self-signed root. That is an intermediate the server should have supplied. Now save the leaf as `leaf.pem`, download the CA's intermediate as `intermediate.pem`, and test:

```
$ openssl verify -untrusted intermediate.pem leaf.pem
leaf.pem: OK
```

*Why this discriminates:* `-untrusted` supplies the missing link while keeping your normal trust store. `OK` means the chain then reaches a root you already trust, so only the intermediate was absent. If instead the CA were private, verification would still fail one level higher, at the intermediate's issuer.

**Step 5: capture signature and fix.**

| # | Direction | What a capture shows (TLS 1.3) |
| --- | --- | --- |
| 1-3 | both | SYN, SYN-ACK, ACK |
| 4 | client → server | ClientHello, plaintext, SNI readable |
| 5 | server → client | ServerHello (plaintext), then records of type 23 that hide the certificate |
| 6 | client → server | One type-23 record of length 19 (24 bytes on the wire) |
| 7 | client → server | FIN or RST |

*Why length 19:* the hidden alert is 2 bytes, plus 1 byte for the inner type, plus a 16-byte authentication tag. A short, lone, encrypted record followed by a close is how an encrypted fatal alert looks. In TLS 1.2 the Certificate message and the alert are plaintext. You would see a Certificate message listing one certificate, then `15 03 03 00 02 02 30`, where $0x30 = 48$ is unknown_ca.

The server operator must send the leaf plus the intermediate. The root is not sent, because the client already holds it. Some browsers can repair a missing intermediate silently, so "it works in my browser" is weak evidence that the server is fine.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S->>C: SYN-ACK
    Note over C,S: 1 RTT elapsed
    C->>S: ACK
    C->>S: ClientHello (SNI, key share, ALPN)
    S->>C: ServerHello (plaintext)
    S->>C: encrypted: Certificate, CertificateVerify, Finished
    Note over C,S: 2 RTT elapsed. Client checks dates, name, chain
    C->>S: encrypted fatal alert (24 bytes on wire)
    C->>S: FIN or RST
```

#### What `-k` really removes

If verification is off, the handshake finishes whether or not the certificate is acceptable. Consider an active attacker (or an interception device) sitting on the path and answering with its own certificate:

| Client setting | Result when an interceptor answers | What you have |
| --- | --- | --- |
| Verification on | Fails: unknown issuer or name mismatch | No connection, correct |
| Verification off (`-k`) | Succeeds | Encrypted channel **to the interceptor**, who reads everything and re-encrypts onward |

The server's proof of key ownership (CertificateVerify) is still computed, but it proves only that the answerer holds the key for the certificate it showed. With verification off, nobody asks whose certificate that is. This is the identity gap from earlier: encryption without authentication is a private conversation with an unknown party.

The one legitimate use of `-k` is a deliberate, temporary experiment. If `-k` makes the failure vanish, you have learned the fault lives in verification and not in the network. Nothing more.

#### Negotiation failures

The ClientHello is a menu and the ServerHello is an order. Failures occur when the menu and the kitchen do not overlap.

| Mismatch | What happens | Alert or evidence |
| --- | --- | --- |
| **Version** (client's maximum below server's minimum) | No shared version | `protocol_version` (70) |
| **Cipher suite** (no overlap in lists) | No shared algorithms | `handshake_failure` (40) |
| **ALPN** (**application-layer protocol negotiation**: the client lists short labels naming the protocol to speak inside the secure channel) | A strict server with no matching label aborts | `no_application_protocol` (120) |
| **Missing or wrong SNI** (the hostname the client puts in the ClientHello so one address can host many certificates) | The server falls back to a default certificate | Handshake completes, then the client's name check fails (name mismatch). Strict servers send `unrecognized_name` (112) or `handshake_failure` |

Because these refusals happen while the server reads the ClientHello, no keys exist yet, so the alert is usually **plaintext**: `15 03 03 00 02 02 46` for protocol_version, with 0x46 = 70. [Inference] An ALPN refusal in TLS 1.3 most likely arrives the same way, before keys, though an implementation could delay it until after the ServerHello, in which case it would be encrypted.

**Reading OpenSSL error codes.** A code like `0A000410` ends in hex `410` = $4 \times 256 + 16 = 1040$. Subtract 1000 to get alert 40, handshake_failure. The same pattern decodes `42E` to 1070, so alert 70, protocol_version.

**Testing the SNI case.** Connect once with `-servername shop.example.test` and once to the bare IP with no `-servername`. If the two certificates' subjects differ, the server chooses its certificate by SNI. Some OpenSSL versions infer SNI from a hostname given to `-connect`, so always pass `-servername` explicitly when you mean it.

#### Tools at a glance

| Tool | Command | What it shows |
| --- | --- | --- |
| Handshake probe | `openssl s_client -connect HOST:443 -servername HOST </dev/null` | Handshake outcome, chain sent, final `Verify return code` |
| Show all certificates | add `-showcerts` | Each certificate the server sent |
| Pin a version | add `-tls1_2` or `-tls1_3` | Whether the server accepts that version |
| Offer a label | add `-alpn LABEL` | Whether the server accepts that application protocol |
| Check the name | add `-verify_hostname HOST` | Name check (not done by default) |
| Trace | `curl -v https://HOST/` | Handshake lines and alerts as 256 × level + description |
| Test one address | `curl -v --resolve HOST:443:IP https://HOST/` | One server address with the right name and SNI |
| Capture | `tcpdump -i any -w tls.pcap 'tcp port 443'` | Packets, using a capture filter |

Read certificate fields with:

```
openssl s_client -connect HOST:443 -servername HOST </dev/null 2>/dev/null \
| openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

In Wireshark, use display filters `tls.handshake.type == 1` (ClientHello) and `tls.record.content_type == 21` (alerts). `s_client` prints verification errors but keeps going, so read the final `Verify return code` line.

#### The whole journey, retold with TLS expanded

| Phase | What happens | Cost | Failure signature |
| --- | --- | --- | --- |
| Resolve | Name becomes an address | 0 if cached, else at least 1 RTT | NXDOMAIN, SERVFAIL, timeout |
| Connect | SYN, SYN-ACK, ACK | 1 RTT | Refused, timed out |
| Secure | ClientHello, then the server's flight, then the client's Finished | 1 RTT (TLS 1.3) or 2 (TLS 1.2) | Alerts, verify errors |
| Request and respond | Application data in protected records | 1 RTT | Next chapter |
| Close | `close_notify`, then FIN | Not on the critical path | Abrupt close without `close_notify` |

$$
t_{\text{first byte}} = t_{\text{DNS}} + (1 + n_{\text{TLS}} + 1)\times \text{RTT}, \quad n_{\text{TLS}} = 1 \text{ (1.3) or } 2 \text{ (1.2)}
$$

With RTT = 80 ms and a cached DNS answer, TLS 1.3 gives $3 \times 80 = 240$ ms and TLS 1.2 gives $4 \times 80 = 320$ ms. A certificate failure surfaces after connect plus one hello exchange, so at $2 \times 80 = 160$ ms. A failure that arrives with text at about 2 RTT points to TLS. A TCP refusal arrives at 1 RTT, and a timeout takes seconds.

---

### Faded Example

A legacy script runs `curl -v --tls-max 1.1 https://api.example.test/` against a server whose minimum version is TLS 1.2. Representative output:

```
* Connected to api.example.test (203.0.113.20) port 443
* TLSv1.1 (OUT), TLS handshake, Client hello (1):
* TLSv1.1 (IN), TLS alert, protocol version (582):
curl: (35) ... error:0A00042E:SSL routines::tlsv1 alert protocol version
```

Step 1 is done for you: DNS and TCP worked (`Connected`), so this is a TLS problem. Fill in steps 2-6, assuming RTT = 80 ms and a cached DNS answer.

> [!question] Complete the diagnosis  
> 2. Who sent the alert, and how do you know? Decode `582`.  
> 3. Which family and which mechanism is this?  
> 4. What bytes would a capture show for the alert, and in what form (plaintext or encrypted)?  
> 5. How long after the start does the failure appear?  
> 6. Would `-k` help? Why or why not?

> [!check]- Answer & Why  
> 2. **The server.** The line is marked `(IN)`. $582 = 2 \times 256 + 70$: level 2 (fatal), description 70 (protocol_version).  
> 3. **Negotiation, version mismatch.** The client's maximum (1.1) is below the server's minimum (1.2), so no shared version exists and the server cannot form a ServerHello.  
> 4. **Plaintext**, since no keys exist yet: roughly `15 03 03 00 02 02 46` (the version bytes may differ), right after the plaintext ClientHello, followed by a close.  
> 5. **About 160 ms:** 1 RTT for TCP plus 1 RTT for the ClientHello and the server's answer, so $2 \times 80 = 160$ ms.  
> 6. **No.** The abort happens before the server sends any certificate, so there is nothing to skip verifying. Fix the client's version limit or library, or, only if unavoidable, change the server's minimum and accept the security trade-off.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure misleads | What to do |
| --- | --- | --- |
| TLS 1.3 capture | The certificate and later alerts are encrypted, so a passive capture cannot show *which* certificate error | Use the client's own error text or `s_client` from the client's machine |
| No alert, just RST or "unexpected EOF" | TCP closed without a TLS verdict, so something other than TLS ended it (a middlebox, a crash, a timeout) | Capture on both sides and compare (see the middlebox unit, ch11.it03) |
| Works in `s_client`, fails in your app | The app may use a different trust store, versions, or ALPN labels | Compare the app's TLS settings and trust store |
| Name has several addresses | One server may carry an old certificate | Test each address with `curl --resolve` |
| Connecting by IP address | The certificate is for names, so the name check fails | Connect by name |
| Many unrelated sites fail at once | A client-side cause (clock, trust store, interception), not a server fault | Check `date` and compare with another network |
| Revoked certificates | A different failure from the five here | Note it and escalate to the certificate issuer |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Machine A, clock reading Sat Dec 12 09:30 UTC 2026, runs the command below, which prints:
>
> 
>
```
notBefore=Jul  1 00:00:00 2026 GMT
notAfter=Sep 30 23:59:59 2026 GMT
```
>
> and `s_client` ends with `Verify return code: 10 (certificate has expired)`. Machine B, whose clock is stuck at Sep 1, 2026, connects fine.  
> (a) Name the mechanism, the alert A's client would send, and what curl would print for it.  
> (b) Which machine is right, and who must act?  
> (c) Why is B's success poor evidence of health?  
> (d) With RTT = 50 ms, TLS 1.3, and a cached DNS answer, when does A's failure appear?

> [!check]- Answer & Why  
> (a) **Expired certificate.** The client sends certificate_expired, description 45, so curl prints $512 + 45 = 557$.  
> (b) **A is right.** The certificate's end date is September 30, and the verifier's clock decides validity. The server operator must renew it.  
> (c) **B's clock is wrong, and that error hides the problem.** B would also accept other expired certificates.  
> (d) **About 100 ms:** connect (1 RTT) plus one hello exchange (1 RTT), so $2 \times 50 = 100$ ms.

> [!question] Transfer  
> On an office network, a laptop gets `unable to get local issuer certificate` for *every* HTTPS site. `s_client` shows the issuer as `CN = Corp Inspection CA`, even for `www.example.test`. A phone on cellular data works fine.  
> (a) What mechanism explains this, and why does everything fail at once?  
> (b) How would captures on the two sides of the office middlebox differ?  
> (c) What is the proper fix, and what would `-k` give up?

> [!check]- Answer & Why  
> (a) **An interception device is answering for each site.** It presents certificates issued by its own CA, which this laptop's trust store does not contain, so every verification fails at the issuer step. The phone bypasses the office path entirely.  
> (b) **Two separate TLS sessions.** The laptop-side capture shows a handshake with a certificate from `Corp Inspection CA`. The far-side capture shows a different handshake between the middlebox and the real server, with the real server's certificate. The SNI is the same in both ClientHellos.  
> (c) **Install the corporate CA in the laptop's trust store, if your organization intends that interception.** Then verification succeeds, and it is trusting an issuer you accepted. `-k` would accept *any* answerer, so it gives up server authentication entirely.

---

### Retention Anchors

**Decision triggers**

- Text mentions certificate or verify → certificate family. Check dates, name, chain.
- Alert 40, 70, 112, or 120 → negotiation family. Compare the ClientHello offers with the server's settings.
- No alert, just RST or EOF → not a TLS verdict. Capture both sides.
- Many sites fail at once → client side (clock, trust store, interception). One site fails → server side, SNI, or DNS.
- Failure at about 2 RTT with text → TLS verification, not TCP.

**Invariants**

- The alert's sender is the side that detected the problem.
- Validity is judged by the *verifier's* clock.
- The name is checked against the certificate's subject alternative names.
- The server sends the leaf plus intermediates, never the root.
- Cost: TCP 1 RTT, plus TLS 1 RTT (1.3) or 2 (1.2).
- Verification off means authentication off.

**Common error traps**

- "A TLS error means the network is down." The alert itself arrived over a working network.
- "`-k` just silences a warning." It removes server authentication.
- Trusting browser success when a command-line client fails, since a browser may repair a missing intermediate.
- Running `s_client` without `-servername` and misreading the default certificate.
- Reading `Verify return code: 0` as proof of the right name, when `s_client` checks names only with `-verify_hostname`.
- Testing one address of a multi-address name.
