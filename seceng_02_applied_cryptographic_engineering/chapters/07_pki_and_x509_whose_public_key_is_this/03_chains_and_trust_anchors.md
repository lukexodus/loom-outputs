## Chains and Trust Anchors

### Advance Organizer

**Refresher (ch07.it02):** a certificate is a signed statement saying "this *name* owns this *public key*", where the signer is called the **issuer**.

That leaves a gap. To check the issuer's signature, you need the issuer's public key. How do you know *that* key is genuine?

| You already know | The open question | This unit's answer |
| --- | --- | --- |
| A server can prove it holds a private key | Whose public key is it? | A certificate names the owner |
| A certificate is signed by an issuer | Why believe the issuer? | Follow signatures upward |
| Following upward could go on forever | Where does it stop? | At a key you **already** trusted |

In ch07.it01, `verify=False` switched certificate checking off. Here you start looking inside the check that it switched off.

### Entry Prediction

> [!question] Entry Prediction  
> A payment service runs this code on the certificates a server sends. `chain[0]` is the server's own certificate, and each later one is meant to be the issuer of the one before it. `signed_bytes` is the content the issuer signed. `verify` returns True only if the signature matches under that public key.
>
> 
>
```python
def chain_ok(chain):
    for i in range(len(chain) - 1):
        child, parent = chain[i], chain[i + 1]
        if not verify(parent.public_key, child.signed_bytes, child.signature):
            return False
    top = chain[-1]
    return verify(top.public_key, top.signed_bytes, top.signature)
```
>
> Mallory sits between your service and `api.pay.example`. She generates three key pairs of her own and makes three certificates named `api.pay.example`, `Example Issuing CA` and `Example Root`. What does `chain_ok` return?

> [!check]- Answer & Why  
> **True.** Mallory holds all three private keys, so she can produce every signature correctly. The top certificate signs itself, and that check passes too.
>
> The code only asks whether these certificates agree with *each other*. It never asks whether any of them connects to something your service trusted beforehand.

### Intuition to Formalism

#### Concrete: three certificates

A **certificate authority (CA)** is a party whose private key is used to sign certificates.

Your service connects to `api.pay.example`. These are the pieces involved:

| Item | Whose public key | Signed by | How your service got it |
| --- | --- | --- | --- |
| Server's certificate (the **leaf**) | `api.pay.example`: `K_leaf` | Example Issuing CA | Sent by the server |
| Issuing CA's certificate | Example Issuing CA: `K_int` | Example Root | Sent by the server |
| Root entry | Example Root: `K_root` | Itself | **Already on your disk** |

Three terms follow from this table:

- A **root trust anchor** is a name and public key that the verifier holds *before* the connection and has decided to trust. The list of them is often called the **trust store**.
- An **intermediate CA** sits between the anchor and the leaf. Its key is vouched for from above, and it signs certificates below.
- **Chain building** is the search for a path of signatures from the leaf up to some trust anchor.

#### Representational: who verifies whom

```mermaid
flowchart TD
    subgraph STORE["Verifier's trust store (held before connecting)"]
        R["Trust anchor: Example Root<br/>public key K_root"]
    end
    subgraph SENT["Sent by the server"]
        I["Certificate: Example Issuing CA<br/>contains K_int"]
        L["Certificate: api.pay.example<br/>contains K_leaf"]
    end
    R -->|"K_root verifies the signature on"| I
    I -->|"K_int verifies the signature on"| L
```

| Signature being checked | Key that checks it | Where that key came from |
| --- | --- | --- |
| On the leaf certificate | `K_int` | The intermediate certificate, not yet trusted on its own |
| On the intermediate certificate | `K_root` | **Your trust store** |

Signatures are *made* with private keys from the top down. You *check* them with the matching public keys.

The leaf's own key, `K_leaf`, verifies neither of these signatures. It is used to check that the server holds the matching private key.

This unit uses Ed25519 in its examples. Public web certificates commonly use other signature algorithms (named RSA and ECDSA), with the same sign-and-verify idea.

#### Abstract: the invariant

Call the certificates on the path $c_0$ (leaf), $c_1$, …, $c_{n-1}$, and call the anchor $A$. The path holds only if:

1. For each step below the top, the public key in $c_{i+1}$ verifies the signature on $c_i$.
2. The public key **stored for** $A$ verifies the signature on $c_{n-1}$.
3. $A$ comes from the trust store, never from what the other side sent.

Rule 3 is what `chain_ok` was missing.

### Worked Example: Building the Path

Servers usually send the leaf plus any intermediates. The root is often left out, because you must already have it. Do not rely on the extra certificates being tidy or in order.

**Trust store:** `Other Root (K_other)`, `Example Root (K_root)`

**Received:** the leaf first, then `Unrelated CA`, then `Example Issuing CA`

| Step | Action | Why |
| --- | --- | --- |
| 1 | Start at the leaf. Its issuer field says `Example Issuing CA`. | The leaf is the key you want to learn about. |
| 2 | No anchor has that name, so look among the sent certificates. | You need an issuer's public key to check the leaf. |
| 3 | Skip `Unrelated CA`. Pick `Example Issuing CA`. | The name is a **lookup hint** that narrows the candidates. |
| 4 | Verify the leaf's signature with `K_int`. It passes. | The signature is the evidence that the two are linked. |
| 5 | The intermediate's issuer is `Example Root`. The store has that name. | A possible stopping point. |
| 6 | Verify the intermediate's signature with the **stored** `K_root`. It passes. Stop. | The path now rests on a key you held beforehand. |

If a candidate fails, try any other candidate with the right name. If none leads to an anchor, **reject**.

#### The same procedure as code to audit

The function below calls itself to climb one level at a time (this is called *recursion*). `used` stops it going around in a loop.

```python
def build_path(cert, sent, trust_store, used):
    # Can we finish here? Use only keys we already held.
    for anchor in trust_store:
        if anchor.name == cert.issuer and verify(
                anchor.public_key, cert.signed_bytes, cert.signature):
            return [cert, anchor]

    # Otherwise climb one step through a sent certificate.
    for parent in sent:
        if parent in used or parent.subject != cert.issuer:
            continue
        if not verify(parent.public_key, cert.signed_bytes, cert.signature):
            continue
        path = build_path(parent, sent, trust_store, used + [parent])
        if path is not None:
            return [cert] + path

    return None          # caller must treat None as "reject"
```

⚠️ This is a teaching model of path building only. **It is not safe to ship.** The next unit adds time and authority checks. In production, use a maintained TLS library's verification.

#### Faded example: your turn

> [!question] Complete the path  
> **Trust store:** `Corp Root (K_A)`  
> **Received:** `orders-service` (issuer: `Corp Services CA`), `Corp Services CA` (issuer: `Corp Platform CA`, key `K_S`), `Corp Platform CA` (issuer: `Corp Root`, key `K_P`)
>
> 1. The signature on `orders-service` is checked with ____.
> 2. The signature on `Corp Services CA` is checked with ____.
> 3. The signature on `Corp Platform CA` is checked with ____.
> 4. The climb stops because ____.

> [!check]- Answer & Why
>
> 1. `K_S`, because Services CA issued the leaf.
> 2. `K_P`, because Platform CA issued Services CA.
> 3. `K_A`, taken from the trust store.
> 4. The last signature verified under a key held before the connection.
>
> A path can have more than one intermediate. The rule is the same at every level.

### First-Principles Mechanism & Misconceptions

#### Why signatures alone cannot create trust

A valid signature says one thing: *the holder of the matching private key signed these bytes.* It does not say who that holder is.

Each certificate moves the question up a level: "trust this key because that key says so." Only something **outside the signatures** can end the climb. For an anchor, that is how it got onto your machine: shipped with the operating system or browser, or installed by your organisation.

So anchor trust is an **input** to verification. Verification cannot produce it.

#### Predict → Refute → Repair

> [!question] Predict  
> "Every certificate in this chain has a valid signature, and the root even signs itself. So the chain is trustworthy." What is wrong?

> [!check]- Answer & Why  
> **Refute:** Mallory's three certificates satisfy every word of that claim. A root's self-signature shows only that its creator had the matching private key, and anyone can create such a certificate.
>
> **Repair:** "The chain is acceptable only if its signatures lead to a public key *already in my trust store*, and it also passes the remaining checks."
>
> Longer keys would not help. Mallory's root with a very large key is still Mallory's root.

#### Why have intermediates at all?

The root's private key is extremely valuable, so it is normally kept offline and used rarely. An intermediate does the daily signing.

| Private key stolen | Attacker can | Attacker cannot, from this theft alone |
| --- | --- | --- |
| Leaf | Pose as that one name | Sign certificates that pass as issued by the CA |
| Intermediate | Make certificates for other names that chain to the root | Sign as the root |
| Root | Create new intermediates and leaves at will | Be contained while verifiers still trust that root |

As in your ch04.it06 key hierarchy, damage spreads **downward**. A compromised intermediate can be replaced while the root stays in place. Issuing a replacement does not by itself make verifiers reject the old one; that needs a separate mechanism, covered later.

#### Boundary conditions

- **A missing intermediate breaks the path.** Some browsers fetch or remember intermediates, while many server-side clients do not. "Works in my browser" can therefore hide a server that sends an incomplete chain.
- **Adding an anchor grants wide power.** Its key holder can now vouch for names across everything that uses that trust store. Never add a certificate just because a peer sent it and an error went away.
- **A path does not show who is on the line.** Certificates are public and can be copied. The peer must still prove it holds the leaf's private key.
- **A path is one test among several.** Passing it is necessary, but not enough to accept a connection.

### Contrasting Cases

Assume the server or client proves possession of its leaf key in every case.

| Case | What arrives | Trust store | Path result | Reason |
| --- | --- | --- | --- | --- |
| A. Public-style server | Leaf + intermediate | Includes the matching root | ✅ Found | Ends at a stored key |
| B. Internal mTLS (both sides present certificates) | Client leaf + intermediate | Company's private root only | ✅ Found | A private root works the same way |
| C. **Non-example** | Leaf + intermediate + unknown root | Does not include that root | ❌ Reject | Well signed, wrong ending |
| D. **Look-alike** | Same names as A, Mallory's keys | Real `Example Root` | ❌ Reject | The stored key fails on Mallory's intermediate |
| E. Genuine but incomplete | Leaf only | Real root | ❌ Reject | No key available to check the leaf |

Now compare B with a flawed version of it. An internal service accepts client certificates using the **public** web roots. A stranger with a genuine publicly issued certificate can then pass the chain test. The signatures and code may be correct, but the choice of anchors is wrong for the requirement.

### Exit Check

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> Why is a root's self-signature not the reason you trust it?

> [!check]- Answer & Why  
> Anyone can generate a key pair and sign their own certificate. Trust comes from the verifier already holding that name and public key through some route other than the current connection.

> [!question] 2. Discrimination  
> Audit this check. Does it stop Mallory?
>
> 
>
```python
top = chain[-1]
if top.subject != "Example Root":
    raise Rejected()
if not chain_ok(chain):
    raise Rejected()
```

> [!check]- Answer & Why  
> **No.** Mallory can name her root `Example Root`. A name is a label that its creator chooses.
>
> The fix is to verify the top link with the public key **stored** for that anchor. A key sent by the peer must never fill that role.

> [!question] 3. Novel transfer  
> Your company's `billing` service must accept calls only from workloads certified under the company's own CA system. A teammate configures its trust store as "all public web roots, plus the intermediate certificate that the last caller sent." Name both faults and specify the anchor setup.

> [!check]- Answer & Why  
> **Fault 1:** public roots let certificates from outside the company pass the chain test.
>
> **Fault 2:** trusting whatever intermediate a caller sent lets the caller choose your anchor, so an attacker can send their own.
>
> **Setup:** the trust store holds only the company root, installed through your deployment process. Callers send their leaf and intermediates, and `billing` builds the path to that root. This settles only the chain question. Which certified workload may call `billing` is a further decision.

> [!question] 4. Diagnose the outage  
> A nightly job fails with "unable to find issuer", while a browser opens the same site. Someone proposes `verify=False`. What do you check, and what do you change?

> [!check]- Answer & Why  
> Inspect which certificates the server actually sends. A likely cause is a **missing intermediate**, so the fix is to configure the server to send it. If the site uses a private CA, the other possibility is that the job lacks the correct root, which should be installed from a trusted source.
>
> `verify=False` removes the whole check, so Mallory's certificate would be accepted.

> [!question] 5. Spiral link (ch04.it06)  
> In a derivation tree, whoever holds a parent secret and knows the derivation labels can recompute the child keys. If an intermediate CA's private key is stolen, can the thief compute the private keys of leaves it already certified?

> [!check]- Answer & Why  
> **No.** Each leaf owner generates its own key pair, and the CA signs a statement about the *public* key. Nothing derives the leaf's private key from the CA's.
>
> The thief can still create **new** certificates, with keys the thief controls, for existing names. Both hierarchies spread compromise downward, but by different means: recomputing secrets versus issuing believable statements.

### Retention Anchors

**Primitives**

- **Trust anchor:** a name and public key you held and chose to trust beforehand.
- **Intermediate CA:** vouched for from above, signs below.
- **Chain building:** search from the leaf until a stored key verifies the top signature.

**Causal edges**

- The issuer's public key verifies the child's signature.
- The names suggest candidates, and the signatures test them.
- A stored anchor ends the climb.
- A stolen CA key endangers what that CA can vouch for.

**Refuted**

- ❌ "All signed, so trustworthy."
- ❌ "Self-signed root proves itself."
- ❌ "The root has the right name, so it is the right root."
- ❌ "A valid path is the whole certificate check."

**One-line audit question:** *Where did the key that verifies the top signature come from?*
