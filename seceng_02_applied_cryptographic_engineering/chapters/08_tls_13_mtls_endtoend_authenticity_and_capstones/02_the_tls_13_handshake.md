## The TLS 1.3 Handshake

### Advance Organizer

A **handshake** is the short exchange of messages that two programs complete before trusting a connection with real data. In this course you have treated HTTPS as an encrypted pipe. Here you open the pipe and see how it is built.

| You already have | One-line refresher |
| --- | --- |
| ch02.it05, HMAC | Only holders of the secret key can make or check the tag. |
| ch07.it08, broken certificate validation | Skipping any certificate check can let an impostor in. |
| ch08.it01, agreeing on a secret in public | Diffie-Hellman gives two parties a shared secret, but by itself does not say who the other party is. |

**Problem solved:** create fresh secret keys over a hostile network, and prove they are shared with the server you meant to call.

TLS 1.3 is now specified in RFC 9846 (July 2026), which replaces RFC 8446. It is a minor update that keeps the version number and remains backward compatible. This unit covers the full handshake in which only the server presents a certificate. [mailarchive.ietf.org](https://mailarchive.ietf.org/arch/msg/ietf-announce/saMiKaxaZQdG9mwSzeCL5jNyUzM/)[datatracker.ietf.org](https://datatracker.ietf.org/doc/html/rfc9846)

> [!question] Entry Prediction  
> Mallory sits on the network and can read, change, drop and inject messages. She replaces the server's Diffie-Hellman public value with her own, but forwards the server's **real** certificate untouched.
>
> Will the client's chain and name checks pass? If they do, what could still stop her? Commit to an answer before reading on.

> [!check]- Answer & Why  
> The chain and name checks **pass**, because the certificate is genuine and names the right server. A certificate says which public key belongs to a name. It says nothing about who sent this copy of it, or where the Diffie-Hellman value came from. She is stopped only if the server signs something that includes its own value, and the client verifies that signature.

---

### Concrete-to-Abstract Model

#### A broken "secure channel"

A team writes its own channel between two services:

```python
# BROKEN
my_private, my_public = x25519_generate()
send(my_public)
server_share, cert_chain = receive()

validate_chain_and_name(cert_chain, "payments.internal")  # passes
shared = x25519(my_private, server_share)                 # whose share is this?
key = derive_key(shared)
send_encrypted(key, api_token)
```

The certificate is validated correctly and then **never connected to the key exchange**. Mallory forwards the real chain, swaps `server_share` for her own, and receives the API token under a key she knows. A stronger cipher or a longer certificate key would change nothing, because the bug is a missing link between two correct steps.

#### The TLS 1.3 message flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello: offered options, random bytes, key share A, server name
    S->>C: ServerHello: chosen options, random bytes, key share B
    Note over C,S: Both compute the shared secret. Nobody is authenticated yet.
    Note over C,S: All handshake messages below are encrypted
    S->>C: EncryptedExtensions: remaining settings
    S->>C: Certificate: chain for the server name
    S->>C: CertificateVerify: signature over the transcript so far
    S->>C: Finished: HMAC over the transcript so far
    Note over C: Verify chain and name, then signature, then Finished
    C->>S: Finished: HMAC over the transcript so far
    Note over S: Verify the client's Finished
    C->>S: Application data
    S->>C: Application data
```

#### Idea 1: Key shares travel in the hello messages

A **key share** is one side's public Diffie-Hellman value. Each side generates a new, **ephemeral** (used for this connection, then thrown away) private key and sends the matching share in its first message.

- `ClientHello` carries the client's share, plus the options it supports, such as which AEAD algorithms.
- `ServerHello` carries the server's share and the server's choices.

After these two messages both sides can compute the same secret and start encrypting. Encryption at this point could still be encryption **to Mallory**.

#### Idea 2: Certificate and CertificateVerify over the transcript

The **transcript** is the ordered list of all handshake messages so far, exactly as *this side* sent or received them. Each message carries its type and length, so the boundaries are unambiguous. Both sides hash it.

- `Certificate` delivers the certificate chain. It is public information that anyone can copy.
- `CertificateVerify` is a signature, made with the certificate's private key, over a fixed context label plus the transcript hash.

The signed bytes are 64 space characters, the label `TLS 1.3, server CertificateVerify`, a zero byte, then the hash. The label stops this signature from being reused for another purpose.

The signature makes one statement: *"I hold the private key for this certificate, and this is the conversation I saw, including both key shares."* The examples here use Ed25519. ECDSA and RSA-PSS signatures play the same role.

#### Idea 3: The Finished check

`Finished` is an HMAC over the transcript hash, keyed with a value derived from the shared secret (the derivation is the next unit). **Each side sends one**, and each side recomputes the other's and compares in constant time.

It makes the statement: *"I hold the same secret, and I saw the same messages."*

The client never signs anything in this handshake. The client's `Finished` is therefore how the server learns that both ends saw the same negotiation.

#### The invariant

> **Rely on the connection only after checking who holds the key (certificate chain and name), that the holder vouches for this conversation (CertificateVerify), and that both ends share the secret and the history (Finished). Any failure aborts.**

For the client:

```python
send(client_hello)                                   # includes share A
server_hello = receive()                             # includes share B
keys = derive_keys(my_private, server_hello, transcript)
ee, cert, cert_verify, finished = receive_encrypted(keys)

require(chain_and_name_ok(cert, expected_name))      # whose public key?
require(verify(cert.public_key, cert_verify,         # did the owner see this?
               CONTEXT + H(client_hello, server_hello, ee, cert)))
require(constant_time_equal(finished,                # same secret, same history?
        HMAC(keys.server_finished,
             H(client_hello, server_hello, ee, cert, cert_verify))))

send_client_finished()                               # covers server's Finished too
```

Here `require` raises an error and closes the connection when its check is false.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Mallory substitutes the key shares

**Step 1. Mallory runs two exchanges.** She sends the client her share `M` in place of `B`, and sends the server her own share `M2` in place of `A`.  
*Why it matters:* she now has one secret with each side. She can decrypt the server's messages and re-encrypt them for the client, so encrypting the certificate does not stop her.

**Step 2. Write down what each side saw.**

| Client's transcript | Server's transcript |
| --- | --- |
| ClientHello with `A` | ClientHello with `M2` |
| ServerHello with `M` | ServerHello with `B` |
| EncryptedExtensions, Certificate | EncryptedExtensions, Certificate |

*Why:* every later check compares these two histories.

**Step 3. The certificate check passes.** Mallory forwarded the real chain.  
*Why:* validation answers "whose public key is this?", and that answer is still correct.

**Step 4. CertificateVerify fails.** Mallory has three options, and none works.

| Her option | Result |
| --- | --- |
| Forward the server's signature | It covers `M2` and `B`, but the client hashes `A` and `M`. Verification fails. |
| Sign the client's transcript with her own key | It does not verify under the public key in the real certificate. |
| Send her own certificate and sign with its key | Chain or name validation fails, assuming she cannot get a trusted certificate for this name. |

**Step 5. Notice what Finished could not do here.** Mallory shares a secret with the client, so she *can* compute a `Finished` the client accepts.  
*Why it matters:* Finished proves possession of the shared secret, not identity. The signature is what ties that secret's exchange to the named server.

#### Faded example: Mallory edits the negotiation

Mallory leaves both key shares alone. In `ClientHello` she deletes one of the client's offered algorithms, hoping to push the server toward a different choice. Fill in the blanks:

1. The client's transcript contains ______, while the server's contains ______.
2. On the client, the signature check ______ because ______.
3. If a buggy client skipped that check, ______ would still fail.
4. The server's own protection against accepting an edited negotiation is ______.
5. Mallory cannot repair the Finished values because ______.

> [!check]- Answer & Why
>
> 1. The client has the **original** ClientHello. The server has the **edited** one.
> 2. It **fails**, because the server signed a hash of the edited history and the client verifies against the original.
> 3. The **server's Finished** would fail, because its HMAC also covers the server's version of the history.
> 4. The **client's Finished**. The client sends no signature, so this is the server's proof that both saw the same messages. A client that noticed the problem aborts and never sends a valid one.
> 5. She changed no key share and knows neither ephemeral private key, so she **does not have the shared secret** that keys the HMAC.
>
> In real TLS 1.3 the first visible symptom is usually a decryption failure, because the encryption keys also depend on the hellos. CertificateVerify and Finished still state the guarantee explicitly.

#### Which message stops which attack

| Attack | Stopped by | Reason |
| --- | --- | --- |
| Substituted key share | **CertificateVerify** | The signature covers the shares each honest side saw. |
| Copied certificate | **CertificateVerify** | Copying a certificate does not copy its private key. |
| Edited negotiation | **Finished** (both directions) | The two histories differ. On the client, CertificateVerify catches it too. |

#### Misconception repair: "The certificate's key encrypts all the application data"

It encrypts **none** of it. An Ed25519 key cannot encrypt at all: it only signs.

| Key | Lifetime | Job |
| --- | --- | --- |
| Certificate private key | As long as the certificate is in use | Signs CertificateVerify in each full handshake |
| Ephemeral private keys | One connection | Produce the shared secret |
| Symmetric traffic keys | One connection or less | Encrypt and authenticate the data with AEAD |

The test that separates the two beliefs: an attacker records traffic today and steals the certificate key next month. If the certificate key encrypted the data, the recording would open. In TLS 1.3 with ephemeral Diffie-Hellman it stays closed, provided the ephemeral and traffic secrets were discarded and not leaked. This property is **forward secrecy**.

A related limit: CertificateVerify signs the *handshake*, not your application data. TLS protects data on this connection. It does not leave you a signature on an order or a webhook body that someone else can check later.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causes  
> Without looking back, write the handshake messages in order. Then explain why TLS needs **both** CertificateVerify and Finished.

> [!check]- Answer & Why  
> ClientHello (share) → ServerHello (share) → EncryptedExtensions → Certificate → CertificateVerify → server Finished → client Finished → application data. The client may send data right after its Finished.
>
> - **CertificateVerify** binds the certified identity to this exchange. Without it, a man in the middle holds valid secrets with both sides and can produce valid Finished values.
> - **Finished** confirms that the peer actually holds the shared secret and saw the same history. The client's Finished is the server's only such check here.
>
> Chain and name validation sit underneath both. A valid signature from the wrong certificate proves nothing you care about.

> [!question] 2. Audit an unfamiliar protocol  
> A device vendor describes its "TLS-style" protocol. The server sends its key share, its certificate, and `sign(cert_private_key, server_share)`. The client checks the chain, the name and the signature. There are no Finished messages. Find the flaws and specify the fix.

> [!check]- Answer & Why
>
> - **The signature is not tied to this connection.** It covers no client value, so an old `(server_share, signature)` pair can be replayed. If the matching ephemeral private key ever leaks, the attacker can impersonate the server with that pair while the client still accepts the certificate.
> - **The negotiation is unprotected.** Offered and chosen options can be edited without either signature or client noticing.
> - **There is no key confirmation.** Neither side verifies that the other holds the secret and saw the same history.
>
> **Fix:** sign a context label plus the hash of the whole transcript (both hellos, their shares and options, and the certificate). Add a Finished HMAC in each direction over the transcript, compare in constant time, and abort on any failure. For production, use a maintained TLS 1.3 library instead of repairing a custom protocol.

> [!question] 3. A stolen key  
> Your server's certificate private key is stolen today. The thief holds a recording of last month's TLS 1.3 traffic and can intercept tomorrow's connections. What is exposed, and what do you do?

> [!check]- Answer & Why  
> **Last month's recording:** the certificate key does not decrypt it, because it never encrypted the data or produced the shared secret.
>
> **Tomorrow's connections:** exposed. The thief can sign a valid CertificateVerify over their own exchange, so the client sees a fully correct handshake with an impostor.
>
> **Response:** issue a certificate with a **new** key pair, deploy it, and revoke the old certificate. Replacing your server's certificate does not stop the thief from presenting the old one. Clients stay exposed until it expires or they learn of the revocation and reject it, which soft-fail checking may not guarantee. Short certificate lifetimes limit this window.

---

### Retention Anchors

**Core primitives**

- **Key shares** in ClientHello and ServerHello create a fresh shared secret.
- **Certificate** says which public key belongs to the name.
- **CertificateVerify** is a signature over the transcript, proving possession of the private key for *this* exchange.
- **Finished** is an HMAC over the transcript, confirming the same secret and the same history.

**Causal edges**

- Swapped share → histories differ → signature fails.
- Copied certificate → no private key → cannot produce CertificateVerify.
- Edited hello → histories differ → Finished fails.
- Ephemeral shares → a later certificate-key theft does not open old recordings.

**Boundary conditions**

- A client that skips chain, name or CertificateVerify checks has no server authentication, however strong the algorithms are.
- A stolen certificate key still allows impersonation going forward.
- Resumed sessions can authenticate with a previously established secret and skip the certificate messages.
- TLS protects the connection. It does not by itself prove the authenticity of application data after it leaves that connection.
