## Chapter 12 Synthesis: Security Foundations and TLS

TLS combines several small tools, each fixing a gap the previous one left open. The threat is an active attacker, a MITM. Encryption and AEAD give confidentiality and integrity. Key exchange gives a fresh shared secret. Signatures and certificates answer *who* you are talking to. The handshake and record layer assemble all of this on a TCP byte stream. Resumption and the diagnosis rules cover speed and failure.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Threat model: active MITM can read, change, impersonate"]
  B["Need all three together: confidentiality, integrity, authenticity"]
  C["Checksums and CRCs: public recipe, detect accidents only"]
  D["Symmetric encryption and AEAD: key, unique nonce, tag"]
  E["Hash: public keyless fingerprint"]
  F["MAC/HMAC and key derivation: keyed tag, separate keys per direction"]
  G["Diffie-Hellman: secret derived never sent, fresh per connection gives forward secrecy"]
  H["Plain DH is unauthenticated: MITM runs two exchanges"]
  I["Signatures: private key signs the hash, public key verifies"]
  J["Identity gap: whose public key is this?"]
  K["Certificates and chain to a root the client already holds"]
  L["TLS 1.3 handshake: key shares, Certificate, CertificateVerify, Finished, key schedule"]
  M["Record layer: 5-byte header plus AEAD body, close_notify"]
  N["Resumption: ticket, PSK, binder; 0-RTT early data is replayable"]
  O["Diagnosing failures: certificate family, negotiation family, no alert"]

  A --> B
  A -->|"why not enough"| C
  C -->|"attacker can recompute, so add a secret"| F
  B -->|"hiding content"| D
  E -->|"add a key"| F
  E -->|"sign the hash of the message"| I
  F -->|"derives keys for"| D
  G -->|"raw secret feeds key derivation"| F
  G -->|"but alone is unauthenticated"| H
  H -->|"fix: prove identity"| I
  I --> J
  J -->|"signed name-to-key binding"| K
  G -->|"key shares in hellos"| L
  K -->|"Certificate"| L
  I -->|"CertificateVerify"| L
  F -->|"Finished and key schedule"| L
  L -->|"traffic keys"| M
  D -->|"seals every record"| M
  L --> N
  L --> O
  K --> O
  M -->|"truncation and close_notify"| O
```

How to read the map: follow the arrows from the threat at the top. Each tool exists because an earlier one left a gap. Checksums leave the attacker able to recompute them, so a secret is added. DH leaves identity open, so signatures and then certificates are added.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when / Use B when | Key difference | Typical failure or trap |
| --- | --- | --- | --- |
| **Checksum/CRC** vs **MAC/HMAC** | A: catching accidental bit errors on a link. B: detecting deliberate changes. | A has a public recipe, so anyone recomputes it. B needs the key. | Treating a "valid" checksum as proof nobody tampered. Routers rewrite checksums honestly, so valid only means consistent now. |
| **Hash** vs **MAC** vs **Signature** | A: fingerprinting bytes. B: two parties share a key and need "a key holder made this." C: anyone must verify and only one party can create. | A has no key. B has one shared key. C has a private/public key pair. | A bare hash proves nothing about the sender. A MAC cannot prove *which* of two key holders made it. |
| **Encryption alone** vs **AEAD** | A: never alone on a network you do not trust. B: whenever you send data. | AEAD adds a key-dependent tag, so any change makes open fail. | An XOR-style cipher lets an attacker edit the ciphertext and so edit the plaintext predictably and silently. Reusing (key, nonce) leaks $P_1 \oplus P_2$. |
| **Signature** vs **Encryption** | A: proving who made exact bytes. B: hiding content. | A hides nothing. The message and signature travel in the clear. | Assuming a signed message is secret, or that a valid signature says whose key it is. |
| **Plain DH** vs **DH plus signature/certificate** | A: only against a passive eavesdropper. B: against an active attacker. | A creates a shared secret but cannot say with whom. | A MITM runs two separate exchanges, one with each side, and relays everything. |
| **Valid certificate** vs **CertificateVerify** | A: checks that a public key is bound to a name. B: proves the sender holds the matching private key *right now*. | Certificates are public, so anyone can copy one. | Accepting a chain without the live proof lets a copied certificate pass. |
| **Certificate error** vs **negotiation error** vs **no alert** | A: text about verify, dates, name, chain. B: alert 40, 70, 112, 120. C: a bare RST or EOF. | A: the verifier rejected the identity. B: the two sides offered no common settings. C: not a TLS verdict at all. | Calling any TLS error "the network is down". The alert itself crossed a working network. |
| **FIN** vs **close_notify** | A: TCP says the sender's stream ended. B: an encrypted alert saying "I finished sending on purpose". | FIN and RST can be forged or caused by a crash. close_notify is authenticated. | Treating a FIN alone as proof the data is complete. Only a truncated tail can go unnoticed, so a close_notify before the FIN matters. |
| **Resumption** vs **0-RTT** | A: reuse a past handshake's PSK to skip the certificate steps. B: also send the request in the first flight. | A inherits authentication from the PSK. B's early key depends only on PSK and hello. | Assuming resumption alone saves a round trip. It saves bytes and CPU, and saves a round trip only with 0-RTT. Early data can be replayed and is not forward-secret. |

### Interleaved Practice Set

> [!question] Problem 1: The "encrypted CRC" design  
> A hobby protocol encrypts each message by XORing it with a keystream. It then appends a CRC of the plaintext and encrypts the CRC too. Mallory sits on the path and cannot read the messages. She flips a few bits in a ciphertext and also flips bits in the encrypted CRC so the receiver's check still passes.
>
> (a) Why can she do this without the key? (b) What would you change, and what must you never repeat on the sender side?

> [!check]- Answer & Why  
> (a) Two facts combine. With an XOR cipher, flipping bits of the ciphertext flips the same bits of the plaintext, so edits are predictable and silent. A CRC has a public recipe with no secret, so Mallory can work out which CRC bits must change to match her edit. This is why checksums only detect accidents, and why encryption alone does not give integrity (WEP failed this way).
>
> (b) Use authenticated encryption (AEAD). Its tag depends on the key, so Mallory cannot recompute it and any edit makes opening fail. Never reuse the same (key, nonce) pair, because the same keystream would give $C_1 \oplus C_2 = P_1 \oplus P_2$. The nonce is public and only needs to be unique. Using separate keys per direction (from key derivation) also helps avoid accidental reuse and reflection.

> [!question] Problem 2: Timing and the safety of early data  
> A client has a round trip time (RTT) of 80 ms to a server. TLS 1.3 is used. (a) How long until the first reply arrives on a cold start, using $T \approx (n_{\text{TCP}} + n_{\text{TLS}} + 1)\times\text{RTT}$ and ignoring name lookup? (b) What if the client resumes with a ticket but does not use 0-RTT? (c) What if it uses 0-RTT? (d) The app wants to send "transfer 50 coins" as early data. Is that a good idea?

> [!check]- Answer & Why  
> (a) TCP takes 1 and TLS 1.3 takes 1, so $T \approx (1+1+1)\times 80 = 240$ ms.
>
> (b) Resumption without 0-RTT still needs the TLS round trip to confirm the PSK and binder, so it is about 240 ms. It saves bytes and CPU (no certificate steps), not a round trip.
>
> (c) With 0-RTT, $n_{\text{TLS}} = 0$, so $T \approx (1+0+1)\times 80 = 160$ ms.
>
> (d) No. The early key depends only on the PSK and hello, so recorded early data can be replayed by an attacker, and a replay could move money twice. It is also not forward-secret. Only requests that are harmless to repeat (such as a plain page fetch) should use 0-RTT.

> [!question] Problem 3: "It works in my browser"  
> A script using curl against `api.example.test` fails with "unable to get local issuer certificate" (error 20). A teammate says the browser opens the site fine and suggests adding `-k` to the script. (a) What is the likely cause? (b) Why is `-k` the wrong fix? (c) What is the correct fix, and who raised the problem?

> [!check]- Answer & Why  
> (a) The server probably sent only the leaf certificate. The leaf names its issuer but not the issuer's key, so the server must send the intermediate(s) too. The browser may have cached or fetched the missing intermediate and repaired the gap. curl did not, so it cannot build a path from the leaf to a root it holds.
>
> (b) `-k` does not just silence a warning. It turns off server authentication, so a MITM could present any certificate and the script would accept it.
>
> (c) Fix the server so it sends the leaf plus intermediates (never the root, which the client must already hold). The client's own verifier detected the problem, so this is a certificate-family failure found locally, not a network fault. "Works in my browser" is weak evidence about the server's bundle.

> [!question] Problem 4: Build it from parts, then lose a key  
> Alice and a server run plain Diffie-Hellman, feed the shared secret into key derivation, and use AEAD for all data. (a) Which attacker still wins, and what two steps close the hole? (b) Next year the server's long-term private key is stolen, and the attacker has a recording of today's traffic. Can the attacker read it? (c) Is there any case where forward secrecy does not help?

> [!check]- Answer & Why  
> (a) An active MITM wins by running two separate DH exchanges, since plain DH is unauthenticated. The fixes are a signature and a certificate. The server signs the handshake transcript with its private key (CertificateVerify), and the client checks that the key is bound to the right name through a chain to a root it holds. Finished then confirms both sides have the same keys and transcript.
>
> (b) No, as long as each side used fresh exponents per connection and erased them afterward. The long-term key only signed for identity and was never used to derive the traffic keys. This is forward secrecy.
>
> (c) It protects past sessions, not a session in which a private value is exposed while it still exists. A stolen key could also be used to impersonate the server from then on, until the certificate is revoked or expires.

### Novel Transfer Challenge

> [!question] The fleet of door cameras  
> A company ships door cameras that download firmware from `updates.cams.test`. The engineers propose:
>
> - The camera trusts a private CA whose root is built in. Server certificates last 90 days.
> - A camera boots with its clock reset to 1970 until it reaches the network.
> - Firmware is fetched over TLS 1.3, and the camera accepts the file when the TCP connection closes.
> - To save time, the camera sends the command "install the update I am downloading" as 0-RTT early data when resuming.
>
> Find the problems in each point and propose a fix for each.

> [!check]- Answer & Why
>
> 1. **Private CA and 90-day certificates.** This is fine in principle. The public lifetime caps (200, 100, 47 days) apply only to publicly trusted certificates, and a private CA sets its own rules. But the root is trusted by possession, not by its signature, so protect that root key very carefully. Revocation is soft-fail and best-effort, so short lifetimes with automated renewal (ACME or an equivalent) are the real safety net. A valid certificate also only proves control of a name, so it does not prove the server is honest.
> 2. **Clock set to 1970.** Validity is judged by the *verifier's* clock, so the camera will see every certificate as "not yet valid" and fail certificate verification, with no network fault involved. Fix the clock first (from a battery-backed clock or a trusted time source) before relying on dates, and do not "fix" it by disabling verification, which would turn authentication off.
> 3. **Accepting the file when TCP closes.** A FIN or RST can be forged or caused by a crash, and a cut-off tail can go unnoticed because only the tail of a record stream can be removed without breaking tags. Require an authenticated close_notify before the FIN. For firmware, also sign the image itself (signature over its hash), so a truncated or swapped file fails no matter how the transport ended.
> 4. **0-RTT "install" command.** Early data is replayable and not forward-secret, so an attacker could replay it and trigger installs at the wrong time. Send commands that change state only after the full handshake, and keep 0-RTT for requests that are harmless to repeat.
>
> The common thread is that each property needs its own tool. TLS gives confidentiality, integrity, and server authentication for the connection. It does not protect against a wrong clock, a cut-off stream, or a replayed command unless the design handles those separately.
