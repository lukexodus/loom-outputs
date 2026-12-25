## When Verifiers Must Not Forge: Signatures

### Advance Organizer

In this chapter you have protected service messages by checking their exact bytes, authenticating their metadata, and rejecting replays. This unit asks a question those checks do not answer: **who else could have made a message that passes them?**

Two refreshers:

- **Real keys (ch01.it03):** a key must be unpredictable bytes from a cryptographically secure random generator.
- **MACs and HMAC (ch02.it05):** a MAC (message authentication code) is a tag computed from a secret key and a message, and only holders of that key can make it.

The word *only* is useful, but it can cover more parties than you intended.

> [!question] Entry Prediction  
> A payments service tells three other services about approved replacements. The **warehouse** ships goods, the **email** service notifies customers, and **analytics** draws charts. This receiver code runs in all three.
>
> 
>
```python
# Payments holds the same key and uses it to make tags.
KEY = load_secret("events-hmac-key")   # strong random key

def handle(headers, raw_body):
    ts, msg_id, tag = read_headers(headers)
    framed = frame(ts, msg_id, raw_body)      # length-prefixed fields
    if not constant_time_equal(hmac_sha256(KEY, framed), tag):
        raise Reject
    if not within_window(ts):
        raise Reject
    if not reserve_once(msg_id):              # atomic duplicate check
        raise Reject
    act_on(parse(raw_body))
```
>
> An attacker **compromises** analytics, meaning they now control it and can read its secrets. They can also send requests to the warehouse. What is the worst they can do?
>
> - **A.** Corrupt the charts, but nothing more.
> - **B.** Resend old messages to the warehouse.
> - **C.** Make the warehouse ship goods that payments never approved.

> [!check]- Answer & Why  
> **C.** Analytics holds `KEY`, so the attacker can write a new message, give it a current time and a fresh ID, and compute a correct tag. Every check passes.
>
> **A** is tempting because analytics only *receives* messages in normal operation. The attacker is not limited to what your code normally does. **B** misses that they can create new messages, not only repeat old ones.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the forgery

The attacker needs no flaw in HMAC and no bug in the warehouse code:

```python
body       = b'{"event":"replacement_approved","order":"8812"}'
ts, msg_id = now(), fresh_random_id()
tag        = hmac_sha256(KEY, frame(ts, msg_id, body))   # KEY read from analytics
send_to(warehouse, ts, msg_id, body, tag)
```

Every line of the receiver does its job. The mistake is in the **design**: a service that only needed to *check* messages was given the power to *create* them.

Picture four offices sharing copies of one rubber stamp. Any office that can compare a stamp can also make one. What you want is for one office to hold the stamp while the others hold only a way to check its marks.

#### The tool that does this

A **private and public key pair** is two linked keys, generated together using secure randomness:

- The **private key** is secret and stays with the one party allowed to create messages.
- The **public key** can be copied to anyone who needs to check them. It does not need to be secret, and there is no known practical way to work out the private key from it.

A **digital signature** is a value made with the private key for one exact message. It is used through two operations:

```text
sign(private_key, message)             -> signature
verify(public_key, message, signature) -> accept or reject
```

This gives **verification without forging power**: a party can check messages while being unable to make new valid ones.

Throughout this unit, assume each verifier already holds the sender's genuine public key.

#### Representational: who holds what

```mermaid
flowchart TB
  subgraph MAC["Design 1: one shared MAC key"]
    P1["Payments holds K"] -->|"real message and tag"| W1["Warehouse holds K"]
    A1["Compromised analytics holds K"] -->|"forged message, ACCEPTED"| W1
  end
  subgraph SIG["Design 2: signature key pair"]
    P2["Payments holds private key"] -->|"real message and signature"| W2["Warehouse holds public key"]
    A2["Compromised analytics holds public key"] -->|"forged message, REJECTED"| W2
  end
```

| Question | Shared MAC key | Signature |
| --- | --- | --- |
| What does a verifier hold? | The secret key | The public key |
| Can a verifier check messages? | Yes | Yes |
| Can a verifier create valid ones? | **Yes** | **No** |
| What if a verifier's key leaks? | Attacker can forge to everyone sharing it | Attacker gains no signing power |

#### Abstract: the invariant

An **invariant** is a rule that must always hold. For each verifier $V$:

$$
\{\text{parties able to make } V \text{ accept}\} \subseteq \{\text{parties allowed to author the message}\}
$$

The symbol $\subseteq$ means "is entirely contained in." On the left, count everyone who **holds** a creating key, can **steal** it, or can **ask a key holder to use it** on content they choose.

To test a design, compromise one verifier on paper and ask: **who can now create messages that the other verifiers accept?**

#### Worked example: repairing the warehouse

**Step 1: Name the allowed authors.** Only payments may approve a replacement. This fixes the right side of the invariant.

**Step 2: Trace the creating key.** `KEY` is in payments, warehouse, email, and analytics. Four parties can author, although only one is allowed to.

**Step 3: Compromise each verifier on paper.** Losing any one of the three lets the attacker forge to the other two. The weakest service therefore decides how safe the warehouse is.

**Step 4: Choose the construction.** There is one author and several verifiers, so payments signs. It keeps the private key, ideally non-exportable inside a KMS (key management service) that performs the signing. Verifiers receive only the public key.

**Step 5: Keep the other checks.** A signature changes who can create a message. It does not replace exact-byte checking, framing, time windows, or duplicate rejection.

```python
# Payments only
framed = frame(ts, msg_id, raw_body)
sig    = sign(PAYMENTS_PRIVATE, framed)

# Each verifier
def handle(headers, raw_body):
    ts, msg_id, sig = read_headers(headers)
    framed = frame(ts, msg_id, raw_body)
    if not verify(PAYMENTS_PUBLIC, framed, sig):
        raise Reject
    if not within_window(ts):
        raise Reject
    if not reserve_once(msg_id):
        raise Reject
    act_on(parse(raw_body))
```

Some libraries report a failed `verify` by raising an error instead of returning false. Either way, a failure must stop processing.

#### Faded example: your turn

A control server sends price updates to 200 shop kiosks. The server and all kiosks share one HMAC key. Only the server may set prices.

> [!question] Faded steps 2 and 3  
> **Step 1 (given):** the only allowed author is the control server.  
> **Step 2:** who can currently create an update that a kiosk accepts?  
> **Step 3:** a thief takes one kiosk and extracts its key. What can they forge?

> [!check]- Answer & Why  
> **Step 2:** the server and all 200 kiosks, because each holds the creating key.
>
> **Step 3:** price updates that all the other kiosks accept, if the thief can deliver them. Physical theft of one device has become authority over every device sharing the key.

> [!question] Faded steps 4 and 5  
> Choose a construction, say what each party holds, and name one check the new construction does not replace.

> [!check]- Answer & Why  
> **Step 4:** the server signs with a private key that only it can use. Each kiosk holds the public key. A stolen kiosk then yields nothing that can sign updates.
>
> **Step 5:** replay protection, for example. An old, genuinely signed price list still has a valid signature, so the kiosk must still reject stale or repeated updates.
>
> A separate HMAC key for each kiosk would also contain the theft, at the cost of managing 200 secrets and making 200 tags per update.

---

### First-Principles Mechanism & Misconceptions

#### Why the two tools differ

To verify an HMAC tag, you **recompute the correct tag** and compare. Verification therefore contains creation. No permission setting inside your code removes that ability from someone who has stolen the key.

A longer key does not help either. It makes guessing harder, but analytics does not need to guess a key it already holds. **Key length does not fix a key that is in the wrong place.**

To verify a signature, you do not recompute it. `verify` uses the public key to test whether the signature fits this message. The promise of a sound signature scheme is that an attacker with the public key, and many earlier signed messages, still cannot feasibly produce a valid signature for a new message. "Feasibly" means with any realistic amount of computation.

#### Where the promise stops

| A valid signature does not give you | Why |
| --- | --- |
| Secrecy | The message can still be read by whoever sees it |
| Freshness | A copied message and signature remain valid |
| Safety after signer compromise | A stolen private key, or unrestricted access to signing, lets the attacker author |
| Truth of the content | A faulty or deceived signer can sign something false |
| Safety for a compromised verifier | An attacker controlling it can simply skip its check |

HTTPS does not replace a signature here. Treating it as an encrypted pipe, it protects data while it travels through that connection. It does not attach proof of authorship to a message that is later stored or passed on. A signature stays with the message and can be checked again.

#### Misconception 1: "A valid MAC shows which party sent it"

> [!question] Predict  
> A shop and a supplier share an HMAC key. The shop shows an auditor an order for 500 units with a valid tag and says, "The supplier sent this." Does the tag prove it?

> [!check]- Answer & Why  
> **Refute:** no. The shop holds the same key and could have made identical tag bytes itself. Nothing in the tag records which holder computed it. Giving the auditor the key to check it would also let the auditor make tags.
>
> **Repair:** a valid MAC means "made by someone able to use this key." Between two parties, a receiver who knows it did not create the message can infer that the other did, provided the key has not leaked. A third party cannot make that distinction. If the supplier signs, the auditor can check with the public key, and the shop cannot manufacture that signature.

Even then, the signature shows that the private key was used. It does not by itself show which person pressed a button, or that the key was never stolen.

#### Misconception 2: "Signing is just encrypting with the private key"

This idea comes from simplified descriptions of RSA, an older public-key method. You do not need to learn RSA to test the idea.

> [!question] Predict  
> A toy design says a signature `s` is valid for a number `m` when the remainder of $s^3$ divided by 33 equals `m`. The numbers 3 and 33 are public. Can you produce an accepted pair without knowing any private key?

> [!check]- Answer & Why  
> **Refute:** yes. Pick the signature first, say $s = 4$. Then $4^3 = 64$, and 64 divided by 33 leaves 31. So message 31 with signature 4 is accepted. You ran only the public check and got a forgery, although you did not get to choose the message.
>
> **Repair:** a signature is its own operation with its own security goal, which is to resist forgery. Secure RSA signature schemes hash the message and apply a carefully designed format before the private-key arithmetic. Many other signature schemes cannot encrypt anything at all. Think `sign` and `verify`, use a standard scheme, and never build one from encryption parts.

Encryption aims to hide content. A signature aims to show that an authorized key holder approved these exact bytes. Encryption alone does not guarantee that data was not altered.

---

### Contrasting Cases

The right tool depends on who must verify and what a verifier must be unable to do.

| Situation | Who could forge after a verifier compromise? | Suitable choice |
| --- | --- | --- |
| A server tags a download link that only it later checks | Creator and verifier are the same service | **MAC** |
| One sender, one receiver, a key unique to that pair | Only messages to that receiver, which is already compromised | **MAC** is reasonable if no third party needs proof |
| One sender, three receivers, a different MAC key for each | Only messages to the compromised receiver | **Pairwise MACs** can work |
| One publisher sends software updates to thousands of customer machines | With signatures, a compromised machine cannot sign updates | **Signature** |

A signature is not automatically an upgrade. MACs are generally faster and produce shorter tags.

**Non-examples that can look secure:**

| Design | Why it fails to remove forging power |
| --- | --- |
| An `X-Signature` header containing an HMAC | Services often call this a "signature," but every verifier still needs the creating key |
| One AEAD key shared by sender and receivers | Any holder can seal a new message that others can open |
| A signature scheme whose private key is copied to every verifier | Every verifier can sign, so the key pair's separation is lost |

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Why does an HMAC verifier necessarily have creating power, while a signature verifier need not?

> [!check]- Answer & Why  
> HMAC verification recomputes the tag with the same secret key that creates it. Signature verification uses the public key to test a signature, while creating one requires the private key.

> [!question] 2. Discrimination  
> In which designs can one compromised receiver forge messages that **another** receiver accepts?
>
> - **A.** One very long HMAC key shared by all
> - **B.** A separate HMAC key per receiver
> - **C.** Only the sender can sign, and receivers hold the public key
> - **D.** The signing private key is included in every receiver's settings file

> [!check]- Answer & Why  
> **A and D.** In both, receivers hold a creating key. Length does not rescue A, and using a signature scheme does not rescue D. B confines forgery to the compromised receiver's own channel. C gives receivers no signing power.

> [!question] 3. Novel transfer  
> A laboratory sends results to pharmacy, billing, and a patient website. A regulator must later be able to check that a stored result came from the laboratory, without gaining power to create results. Results are private. Outline the construction and its key placement.

> [!check]- Answer & Why
>
> - The laboratory signs the exact, unambiguously framed result bytes, including the result ID and time. Only the laboratory can use the private key.
> - Receivers and the regulator get the public key. Stored records keep the signature and the exact signed bytes.
> - Privacy needs separate encryption, such as AEAD with properly managed keys, because signing hides nothing.
> - Live receivers still reject repeated or stale deliveries. A regulator checking an old record is examining history, so its age alone is no reason to reject it.
>
> A shared MAC fails because every verifier, including the regulator, would be able to create results. Separate MAC keys would still not let a third party tell whether the laboratory or the key-sharing receiver made a record.

> [!question] 4. Spiral link: one key for everything  
> A reviewer asked for separate keys, and a developer wrote this. Is it fixed? If not, repair it while still using MACs.
>
> 
>
```python
ROOT = load_secret("events-root")
for service in receivers:
    deploy(service, secret=ROOT)
    # each service then uses hkdf(ROOT, info=service.name)
```

> [!check]- Answer & Why  
> **Not fixed.** The labels produce different keys, but every receiver holds `ROOT` and can derive every other receiver's key. Compromise travels downward from a root to all its children.
>
> Keep `ROOT` with the sender. The sender derives each child using an unambiguous, service-specific label and gives each receiver **only its own child key**. Because `ROOT` was already distributed, generate a new one and replace the derived keys. If a receiver may have been compromised, treat the old root as compromised and stop accepting tags made under its children.

---

### Retention Anchors

**Primitives**

- **MAC:** one secret key creates and verifies.
- **Signature:** a private key signs, and a public key verifies.

**Causal edges**

- Verifier holds the MAC key → its compromise gives forging power.
- Key shared by many verifiers → one compromise affects them all.
- Verifier holds only a public key → its compromise gives no signing power.
- Signing key stolen or signing access abused → signatures no longer limit authorship to the intended party.

**Refuted misconceptions**

- A shared-key tag does not identify which key holder made it.
- Signing is not "encryption with the private key."
- A longer shared key does not remove any holder's forging power.
- HTTPS does not give a stored or forwarded message lasting proof of authorship.

**The question to carry forward:** after one verifier is compromised, **who can now create messages that others will accept?**
