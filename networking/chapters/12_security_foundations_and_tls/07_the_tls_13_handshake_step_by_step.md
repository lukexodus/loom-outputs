## The TLS 1.3 handshake, step by step

### Advance Organizer

**Where you are.** In Security Foundations and TLS you now have all the parts: a key exchange, certificates, and a TCP connection. This unit puts them in order, message by message.

**Quick refreshers.**

- *Key exchange and forward secrecy:* each side makes a throwaway (ephemeral) key pair, they swap public halves, and both compute the same secret. Because the private halves are discarded, recorded traffic cannot be decrypted later.
- *Certificates and chains:* a certificate binds a public key to a name, and it is trusted if a chain of signatures leads to a root in the client's trust store.
- *The three-way handshake:* TCP's SYN, SYN-ACK, ACK exchange costs one round trip before either side can send data.

**The problem solved.** After TCP connects, the two machines share no secret and the client does not know who answers. TLS 1.3 fixes both in **one extra round trip**. The cost to the learner is that the order of messages must be exact. Each message does one of two jobs: it *creates* key material, or it *uses* that material to prove something.

**By the end of this unit you can**

- narrate the handshake from memory,
- say what is encrypted from which point,
- count round trips from a cold start,
- list what an on-path observer can still see.

> [!question] Entry Prediction  
> A phone has never talked to a server before. It already knows the server's IP address (DNS is done). Counting from the moment it sends the TCP SYN, how many full round trips pass before the phone may send its first *encrypted* application bytes? Also, why can't the very first TLS message already be encrypted?
>
> > [!check]- Answer & Why  
> > **Two round trips:** one for TCP's three-way handshake and one for the TLS exchange. The first TLS message cannot be encrypted because encryption needs a shared key, and the key only exists after both sides have swapped key-exchange values. The first message is where the client's value travels, so it must go in the clear.

### Concrete-to-Abstract Model

**Concrete case.** You open `example.org`. TCP is connected. Here is each message, with an **extension** meaning an optional labeled field attached to a message.

**1. ClientHello (plaintext).** The client announces what it can do:

- *Versions it supports*, listed in an extension, where TLS 1.3 appears.
- *A 32-byte random value*, fresh every time.
- *Cipher suites*: each names the authenticated-encryption method and the hash function it would use.
- *SNI* (Server Name Indication): the hostname `example.org` as text. A server hosting many names uses it to pick which certificate to send.
- *Key share*: the client's ephemeral public value for a key-exchange group it *guesses* the server accepts. Sending it immediately is what lets the exchange finish in one trip.
- *ALPN* (Application-Layer Protocol Negotiation): labels of the application protocols it can speak, such as `h2` or `http/1.1`. The server will pick one.

**2. ServerHello (plaintext).** The server answers with its chosen version, its chosen cipher suite, its own random value, and **its key share**. Both sides can now compute the same shared secret. For this unit we assume the server accepts the client's guess.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP three-way handshake (1 RTT)
    C->>S: ClientHello - versions, random, suites, SNI, key share, ALPN
    S->>C: ServerHello - chosen version and suite, server key share
    Note over C,S: Both derive handshake keys. Everything below is encrypted
    S-->>C: EncryptedExtensions - includes chosen ALPN label
    S-->>C: Certificate - leaf plus intermediates
    S-->>C: CertificateVerify - signature over the transcript
    S-->>C: Finished - keyed hash over the transcript
    Note over C: Checks chain, name, signature, Finished
    C-->>S: Finished
    Note over C,S: Application keys in use (1 RTT of TLS after TCP)
    C-->>S: First application data
```

*Reading the diagram:* solid arrows are plaintext, dashed arrows are encrypted. The sequence is the structure, so the two hello messages are the only plaintext TLS messages.

### The next three messages and the key schedule

**3. EncryptedExtensions.** This holds the remaining negotiated settings, including the chosen ALPN label. Like everything after ServerHello, it is encrypted with the handshake keys.

**4. Certificate.** This is the server's chain: its own (leaf) certificate plus intermediates. It is public information, but it is now hidden from observers.

**5. CertificateVerify.** This is a *signature*, made with the server's private key, over a **transcript hash**. The transcript is every handshake message so far, and its hash is a fixed-size fingerprint of that whole conversation. This closes the *identity gap*: a certificate only says "this key belongs to this name", and the signature shows the server holds that key *now, in this conversation*.

**6. Finished.** This is a keyed hash (an HMAC) over the transcript, using a key derived from the shared secret. It proves the server computed the same keys *and* saw the same messages, so any tampering with the plaintext hellos is detected.

**Key schedule.** This is how one secret becomes many keys.

```mermaid
flowchart TD
    DH["Shared secret from the two key shares"] --> HS["Handshake secret"]
    T1["Transcript hash: ClientHello + ServerHello"] --> HS
    HS --> HK["Handshake keys - one per direction"]
    HK --> ENC["Protect: EncryptedExtensions, Certificate, CertificateVerify, Finished, client Finished"]
    HS --> AS["Application secret"]
    T2["Transcript hash through server Finished"] --> AS
    AS --> AK["Application keys - one per direction"]
```

Each direction gets its own key. Application keys come out of the same chain, so they still depend on the Diffie-Hellman secret, but they are *independent* of the handshake keys.

**The invariant.**

| After this point | Client knows | Server knows |
| --- | --- | --- |
| ServerHello processed | A secret shared with *someone* | A secret shared with *someone* |
| Server's CertificateVerify + Finished checked | The peer holds the named private key and saw the same transcript | Nothing new yet |
| Client's Finished checked | Nothing new | The client saw the same transcript and shares the keys |

Nothing is trusted until a Finished message is verified.

### Worked -> Faded Practice + Misconception Repair

**Worked example A: counting round trips.** Assume a round-trip time (RTT) of 60 ms, so one-way delay is 30 ms. Ignore processing time.

| Time (ms) | Event | Why |
| --- | --- | --- |
| 0 | Client sends SYN | Start of TCP |
| 60 | Client gets SYN-ACK, sends ACK **plus ClientHello** | One RTT used by TCP, and the ACK can carry the hello |
| 120 | Client receives ServerHello through Finished, verifies, sends client Finished **plus first application data** | Server flight left at 90, arrived at 120 |
| 150 | Server receives and can reply | Half an RTT of travel |
| 180 | First response bytes arrive | Three RTTs total |

The client may send application data after **2 RTT** (1 for TCP, 1 for TLS). The earliest reply arrives after **3 RTT**.

**Is bandwidth the bottleneck?** Assume the server's flight is about 4,000 bytes (a rough figure) on a 100 Mbit/s link. Using delay = size / rate:

$$
\frac{32{,}000\ \text{bit}}{100{,}000{,}000\ \text{bit/s}} = 0.00032\ \text{s} = 0.32\ \text{ms}
$$

That is tiny next to a 30 ms one-way propagation delay. Cutting *rounds* matters, not raw speed. This is the latency-versus-bandwidth idea from ch01.it03. In a cold start, a name lookup (ch10.it02) happens *before* time 0 and adds its own delay.

> [!question] Faded step: same method, new numbers  
> RTT is 100 ms and DNS is already cached. Fill in: (a) the time when the client may send its first application data, and (b) the time when the first response bytes could arrive back.
>
> > [!check]- Answer & Why  
> > (a) **200 ms**: 100 ms for TCP plus 100 ms for the TLS exchange, with the client's Finished and data leaving together. (b) **300 ms**: the request needs half an RTT to arrive (250 ms), and the reply needs another half (300 ms). The pattern is 2 RTT before sending, 3 RTT before the first reply.

**Worked example B: what the client checks.** When the server's flight arrives, the client checks four things, in order:

1. *The chain.* The leaf's signature leads through intermediates to a root in the trust store. This shows a trusted authority vouched for the key-to-name binding.
2. *The name.* The leaf's subject alternative names must include the hostname the user *intended* to reach. A valid certificate for another site must not be accepted.
3. *CertificateVerify.* The signature over the transcript must verify with the leaf's public key. This shows the server holds the private key right now.
4. *Finished.* The client recomputes the keyed hash itself and compares. This shows both sides have the same keys and the same message history.

> [!question] Faded step: the stolen certificate  
> An attacker copies the real server's entire Certificate message (it is public) and replays it. Which of the four checks fails, and why?
>
> > [!check]- Answer & Why  
> > **CertificateVerify (check 3).** Checks 1 and 2 pass because the certificate is genuine. The attacker lacks the matching private key and cannot produce a signature that verifies. A signature over *this* handshake's transcript also cannot be copied from another handshake.

**Misconception 1: "TLS authenticates the client too, by default."** No. By default only the *server* proves its identity. A server may optionally ask the client for a certificate, using a CertificateRequest message. The client then adds its own Certificate and CertificateVerify before its Finished. Without that request, the server knows only that *some* client completed the handshake. Proving *who* the user is happens later, above TLS.

**Misconception 2: "The server name is always hidden."** No. The ClientHello travels before any key exists, so SNI is readable by anyone on the path. The name also leaks earlier if the DNS lookup was in plaintext. An optional extension called Encrypted Client Hello can hide it, but it needs support from both sides, so do not assume it.

**What an on-path observer can still see:**

| Stage | Visible to an observer |
| --- | --- |
| DNS (if unprotected) | The name being resolved |
| TCP handshake | IP addresses, ports, timing |
| ClientHello | Offered versions, suites, SNI, offered ALPN labels, client key share |
| ServerHello | Chosen suite and version, server key share |
| Everything after | Only that encrypted bytes flowed: their sizes and timing. The certificate, chosen ALPN label, and any client certificate are hidden |

### Exit Check (Production & Transfer)

> [!question] Production  
> In 3 to 4 sentences, explain why the Certificate message can be encrypted but the ClientHello cannot, and state what that means for what an observer learns about *which site* you are visiting.
>
> > [!check]- Answer & Why  
> > Encryption needs a key, and the key comes from the two key shares. The client's share travels in ClientHello and the server's in ServerHello, so those two must be plaintext. After both are processed, both sides derive handshake keys, and everything from EncryptedExtensions onward can be encrypted, including the certificate. Because SNI sits in the plaintext ClientHello, an observer can usually read the hostname even though the certificate is hidden.

> [!question] Transfer  
> An office server has turned on client certificates. A laptop on a link with a 40 ms RTT connects cold (DNS cached). (a) Does the handshake need extra round trips, and when can the laptop send its first application data? (b) What does an observer learn about the laptop's certificate?
>
> > [!check]- Answer & Why  
> > (a) **No extra round trips.** The laptop's Certificate and CertificateVerify go in the same flight as its Finished, so TLS still costs 1 RTT. First application data can be sent at **80 ms** (2 × 40). (b) **Nothing about its contents.** It is sent under the client's handshake key, so the observer sees only encrypted bytes of some size. The observer can still read the SNI and everything else from the plaintext hellos.

### Retention Anchors

**Core primitives**

- ClientHello carries versions, random, suites, SNI, key share, and ALPN, all in plaintext.
- ServerHello carries the chosen parameters and the server's key share.
- Server authentication is the trio Certificate (who it claims to be), CertificateVerify (it holds the key now), and Finished (same keys, same transcript).
- The key schedule turns the shared secret and transcript hashes into handshake keys, then application keys, one per direction.

**Causal edges**

- Key shares exchanged in the hellos lead to a shared secret, which leads to handshake keys, which let everything afterward be encrypted.
- The transcript hash inside signatures and Finished ties every message to one specific conversation.
- Guessing the key-exchange group in ClientHello is what keeps TLS to 1 RTT after TCP.
- Cold start: 2 RTT before the client sends data and 3 RTT before the first reply, with name lookup extra.

**Boundary conditions**

- Server-only authentication is the default, and client certificates are optional.
- SNI is visible by default, while the certificate is not.
- The handshake's cost is dominated by round trips, since a few kilobytes take well under a millisecond on a fast link.
- How these encrypted messages are wrapped for the TCP byte stream is the next unit's subject (ch12.it08).
