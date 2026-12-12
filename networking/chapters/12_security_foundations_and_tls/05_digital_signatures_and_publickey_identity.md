## Digital signatures and public-key identity

### Advance Organizer

In the last two units you built two tools. Hashes, MACs, and key derivation (ch12.it03) let two parties who already share a secret check that data was not altered. Key exchange (ch12.it04) let two parties who share nothing create a shared secret over a public channel.

Both tools leave a hole. Suppose a software vendor wants thousands of customers to check a firmware download that arrives from any mirror, including a hostile one. A shared-secret MAC cannot do this safely, because every customer would hold the secret. And key exchange creates a secret with *someone*, but it never says *who*.

This unit introduces three ideas that fill the hole:

- **Key pair:** two linked keys, a private key that creates signatures and a public key that checks them.
- **Signature:** a short value that binds a message's hash to one key.
- **Identity gap:** a public key does not say whose it is.

It revisits the threat model from ch12.it01: confidentiality, integrity, authenticity, and the difference between a passive eavesdropper and an active man-in-the-middle (an attacker who can alter packets, not just read them).

> [!question] Entry Prediction  
> A vendor wants every customer to detect a tampered firmware file, using any mirror, with no secret shared between vendor and customer beforehand. A colleague suggests: "Give every customer the same HMAC key and publish an HMAC tag next to the file." What goes wrong?
>
> > [!check]- Answer & Why  
> > Anyone who can *check* an HMAC tag holds the same key that *creates* tags. A hostile mirror operator is also a customer, so they can alter the file and compute a fresh valid tag. The fix needs two different capabilities: a key that can only check, which is safe to hand to everyone, and a key that can create, which only the vendor holds. That split is the key pair.

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario.** A router downloads `fw-2.1.bin` (600 MB) over plain HTTP from a mirror. Next to it sits `fw-2.1.sig`, a small file. The router already has the vendor's **public key** burned into its software at the factory. The vendor keeps the matching **private key** locked in a signing server. The mirror and every network hop along the path are untrusted.

**Representational view.** Two things travel in the clear: the file and the signature. Nothing is hidden.

```mermaid
flowchart LR
  subgraph Signer["Signer: holds PRIVATE key"]
    m1["message m"] --> h1["hash H(m)"]
    h1 --> sg["Sign with private key"]
    sg --> sig["signature (fixed size)"]
  end
  subgraph Verifier["Verifier: holds PUBLIC key"]
    m2["message m as received"] --> h2["hash H(m as received)"]
    h2 --> vf["Verify with public key"]
    sig2["signature as received"] --> vf
    vf --> out["valid or invalid"]
  end
  m1 -. "untrusted path, in the clear" .-> m2
  sig -. "untrusted path, in the clear" .-> sig2
```

**Abstract invariant.** Two operations form a black-box contract (an interface whose inner math you do not need):

$$
\text{Sign}(sk,\ H(m)) \rightarrow \sigma \qquad\qquad \text{Verify}(pk,\ H(m'),\ \sigma) \rightarrow \text{valid or invalid}
$$

Here $sk$ is the private key, $pk$ the public key, and $\sigma$ the signature.

| The contract promises | The contract does **not** promise |
| --- | --- |
| A signature made with $sk$ verifies under the matching $pk$ | That $m$ is secret |
| Without $sk$, producing any pair $(m, \sigma)$ that verifies is computationally infeasible | Who the holder of $sk$ really is |
| If $m' \neq m$ (even one bit), verification fails | That the message is fresh or unreplayed |

### Worked Example: Verifying Firmware Step by Step

1. **Hash what arrived.** The router computes $H(\text{file received})$. *Why:* the signature is bound to a fingerprint of the file, so verification must start from the bytes actually received, not from what the mirror claims it sent.
2. **Run Verify.** The router feeds the hash, the signature, and the vendor's public key into Verify. *Why:* Verify checks whether this signature could only have been produced by the private key matching that public key, over exactly this hash.
3. **Honest mirror.** The hash equals what the vendor signed, so the result is **valid**.
4. **Hostile mirror flips one bit.** The new hash is unrelated to the old one. The old signature no longer matches it, so the result is **invalid**. The router rejects the file.
5. **Hostile mirror tries a new signature.** The mirror has only $pk$, and $pk$ checks signatures but cannot create them. *Why:* the two keys are linked by a one-way relationship, the same "easy forward, infeasible to reverse" flavor as modular exponentiation from ch12.it04. The exact math differs per algorithm and is not needed here.

Note what never happened: no secret crossed the network, and no hop had to be trusted. This is end-to-end authenticity, not hop-by-hop.

**Try it (OpenSSL 3.x; older or LibreSSL builds may differ).** Ed25519 does its hashing step internally.

```bash
openssl genpkey -algorithm ed25519 -out vendor.key
openssl pkey -in vendor.key -pubout -out vendor.pub
printf 'firmware v2.1\n' > fw.txt
openssl pkeyutl -sign -inkey vendor.key -rawin -in fw.txt -out fw.sig
wc -c fw.sig                      # 64
openssl pkeyutl -verify -pubin -inkey vendor.pub -rawin -in fw.txt -sigfile fw.sig
printf 'firmware v2.2\n' > fw_bad.txt
openssl pkeyutl -verify -pubin -inkey vendor.pub -rawin -in fw_bad.txt -sigfile fw.sig
```

> [!question] Faded Example 1 (one step removed)  
> Alice signs the message `pay 10 to Bob` and sends the message plus signature. Mallory, who controls the path, edits the message to `pay 100 to Bob` and keeps Alice's signature. Bob hashes the received message, then runs Verify with Alice's public key. What does Bob see, and which step causes it?
>
> > [!check]- Answer & Why  
> > Bob sees **invalid**. The hash of `pay 100 to Bob` differs from the hash Alice signed, so the signature does not match it. The hashing step is what ties the signature to the exact message bytes. Mallory cannot make a new signature because she lacks Alice's private key.

### First-Principles Mechanism & Misconceptions

**Why hash first?** Signing happens on a short fixed-size value, so a 600 MB file and a 14-byte note both produce a signature of the same length. An Ed25519 signature is 64 bytes and an RSA-2048 signature is 256 bytes. It also means the hash must be collision-resistant (ch12.it03): if Mallory could craft a second message with the same hash, the one signature would verify for both.

**What a signature cannot do**, by contract:

- **Replay:** a valid signed `pay 10 to Bob` verifies every time it is resent. Signed content needs context inside it, such as a nonce or timestamp, so a copy is recognizably old.
- **Key theft:** if the private key leaks, anyone can sign as that key. The signature proves "made with this key", never "made by the intended person".

> [!question] Misconception 1: Predict, Refute, Repair  
> **Predict:** A signature "encrypts the message with the private key", so only the key holder can read it. Is that right? Hint: the firmware file is 600 MB and the signature is 64 bytes.
>
> > [!check]- Answer & Why  
> > **Refute:** wrong. A 64-byte value cannot contain 600 MB, and the file travels in plain bytes beside it, so any eavesdropper reads it. **Repair:** a signature is a *proof tag*, not a container. It provides integrity and authenticity, never confidentiality. To hide content you use the AEAD encryption from ch12.it03 with a key from ch12.it04. Real systems often use both.

> [!question] Misconception 2: Predict, Refute, Repair  
> **Predict:** Mallory sends you `I am bank.example`, a signature, and her own public key. Verify succeeds using the key she sent. Does that prove you are talking to the bank?
>
> > [!check]- Answer & Why  
> > **Refute:** no. Mallory generated her own key pair and signed with it, so verification succeeds. Verify answers only "was this made by the holder of the private key matching this public key?" It cannot answer "is that holder the bank?" **Repair:** a public key is just a number with no name attached. This is the **identity gap**.

### Closing the Identity Gap

You need a **name-to-key binding**: a statement "the name `bank.example` uses public key $K$". But a binding you read from an untrusted path can be forged by Mallory, so it must itself be signed. Signed by whom? By a **trusted third party** $T$ whose public key you obtained some other way, such as shipped inside your device or operating system.

```mermaid
flowchart TD
  T["Trusted third party T (public key already on your device)"] -->|"signs: bank.example uses key K"| B["signed binding"]
  B --> Y["You verify with T's public key, then accept K for bank.example"]
  M["Mallory: key pair K2, claims bank.example"] -.->|"no signature from T binds this name to K2"| Y
```

The chain of reasoning is short. You trust $T$'s key because it came with your device. $T$'s signature makes the name-to-key claim checkable. Mallory cannot get $T$ to sign her key under the bank's name.

This does not remove trust; it concentrates it into a few keys you obtain out of band. The next unit (ch12.it06) studies how these signed bindings are packaged, how trust in $T$ is organized, and how a bad binding is withdrawn.

### Contrasting Cases

| Tool | Who can create | Who can check | What it proves | What it does not prove |
| --- | --- | --- | --- | --- |
| **Signature** (Case 1: vendor firmware) | Only the private-key holder | Anyone with the public key | Exact bytes were approved by that key | Who owns the key; secrecy; freshness |
| **Signature, tampered** (Case 2) | N/A | Anyone | Fails: altered bytes give a different hash | N/A |
| **Signature, wrong key** (Case 3: Mallory) | Mallory, with her own private key | Anyone using Mallory's $pk$ | Verifies under Mallory's key only; fails under the vendor's | That Mallory is the vendor |
| **HMAC** (non-example) | Anyone holding the shared key | Anyone holding the shared key | Sender held the shared key | Which of the key holders sent it; useless for public distribution |
| **AEAD encryption** (non-example) | Anyone holding the shared key | Same | Secret and unaltered, for the key holders | Who the key holders are |
| **Diffie-Hellman** (non-example) | Both parties | Both parties | A secret was agreed | With *whom*; Mallory can run it with each side separately |

The pattern: signatures are the only row where checking is public and creating is private. Every row shares the same gap about real-world identity.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> List the inputs and output of Sign and of Verify, and say why Verify gives a different answer for a one-bit change.
>
> > [!check]- Answer & Why  
> > Sign takes the private key and the message hash and outputs a signature. Verify takes the public key, the hash of the received message, and the signature, and outputs valid or invalid. A one-bit change gives an unrelated hash, and the signature only matches the hash that was signed.

> [!question] 2. Discrimination  
> Which of these does a valid signature establish? (a) The message was not altered. (b) No eavesdropper read it. (c) The signer is the person named in the message. (d) The key holder made it, whoever that is.
>
> > [!check]- Answer & Why  
> > Only (a) and (d). Signatures give no secrecy (b), and name-ownership of a key (c) needs a trusted binding. Note (a) and (d) both hold *relative to a key*.

> [!question] 3. Novel transfer  
> A client connects to a server. The server sends a public key and a signature over a random value the client chose (a fresh challenge). The signature verifies against the key the server sent. Why is the client still not sure it reached the right server, and what is missing?
>
> > [!check]- Answer & Why  
> > Verification proves only that the sender holds the private key for *the key it sent*. Mallory could send her own key and sign correctly. Missing: a name-to-key binding signed by a trusted third party whose key the client already holds. The fresh challenge does prevent *replaying* an old signature, but it does not supply identity.

> [!question] 4. Spiral link (ch12.it01 and ch12.it04)  
> Alice and Bob run Diffie-Hellman while Mallory can alter packets. She runs one exchange with Alice and another with Bob. Alice now signs her DH public value before sending it. Does this stop Mallory? What threat-model property does the signature add, and what must Bob already know?
>
> > [!check]- Answer & Why  
> > It stops Mallory only if Bob can verify the signature against a key he knows is *Alice's*. Mallory cannot forge Alice's signature, so she cannot substitute her own value without detection. The signature adds **authenticity** for the exchange, defeating the active man-in-the-middle, while the exchanged secret keeps providing confidentiality. But if Bob only has a key Mallory handed him, the identity gap reopens, so he needs a trusted binding for Alice's key.

### Retention Anchors

- **Primitives:** private key signs, public key verifies. Sign works on $H(m)$, so the signature has a fixed size and is bound to exact bytes.
- **Causal edges:** altered message → different hash → signature mismatch → invalid. Private key never leaves the signer → only the signer can create valid signatures → public key is safe to distribute.
- **Refuted misconception 1:** a signature is not encryption. The message and signature travel in the clear and the signature gives no secrecy.
- **Refuted misconception 2:** a valid signature plus a public key does not tell you whose key it is. That is the identity gap.
- **Bridge:** closing the gap needs a signed name-to-key binding from a trusted third party whose key you already hold; ch12.it06 builds on this.
- **Boundaries:** no freshness (replay), and a leaked private key means forged signatures.
