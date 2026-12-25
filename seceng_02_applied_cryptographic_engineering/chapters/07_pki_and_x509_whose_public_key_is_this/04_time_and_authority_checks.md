## Time and Authority Checks

### Advance Organizer

**Goal.** Given a certificate chain or a piece of verification code, decide whether to accept it, and name the exact rule that fails.

**What you already have (ch07.it03).** A verifier accepts a server's public key by following issuer signatures from the server's certificate, through any intermediate CAs, to a root it already trusts.

**When this applies.** Use it whenever software decides whether to trust a certificate: a client connecting to a server, or a server demanding a client certificate (mutual TLS, or mTLS).

**Three terms before we start:**

- The **leaf** is the certificate at the bottom of the chain, belonging to the server or client itself.
- An **extension** is a labelled extra field inside a certificate. It is covered by the issuer's signature, so the certificate's holder cannot edit it without breaking that signature.
- **UTC** is the shared world reference clock, independent of local time zones.

**Link to "One Key for Everything" (ch04.it03).** You saw that a key should have one job. A certificate can write that job down, but the rule only works if the verifier enforces it.

> [!question] Entry Prediction  
> This verifier checks every signature and insists on a trusted root.
>
> 
>
```python
def verify_chain(chain, trusted_roots):
    # chain[0] is the leaf; chain[-1] should be a root
    for child, parent in zip(chain, chain[1:]):
        if child.issuer != parent.subject:
            raise Reject("names do not link")
        if not signature_ok(child, parent.public_key):
            raise Reject("bad signature")
    if chain[-1] not in trusted_roots:
        raise Reject("untrusted root")
    return True
```
>
> An attacker legitimately owns `blog.example`, with its certificate and private key. They use that private key to sign a new certificate that names `bank.example` and holds a second public key of theirs. They send the chain: forged certificate, blog certificate, intermediate, root.
>
> Does the function accept or reject it?

> [!check]- Answer & Why  
> **It accepts.** The blog's private key really did sign the forged certificate. The intermediate really did sign the blog's certificate. The root really did sign the intermediate. Every check the code makes is true.
>
> A signature shows **which key signed**. It does not show that the signer **was allowed** to issue certificates. An attacker on the network path can now substitute their key for the bank's and intercept the connection.

### Conceptual Why + Worked Example

#### Why signatures are not enough

```mermaid
flowchart TD
    R["Root (trusted)<br/>CA: yes, no depth limit"] -->|signs| I["Public TLS CA<br/>CA: yes, path length 0"]
    I -->|signs| B["blog.example (attacker owns it)<br/>CA: no"]
    B -->|"signs: math is valid, authority is missing"| F["Forged bank.example<br/>attacker's second key"]
```

It is **false** that any certificate chaining to a trusted root may issue others or serve any purpose. The verifier has to ask further questions:

| Question | Certificate field |
| --- | --- |
| Is the statement in force **now**? | Validity period |
| Was the signer allowed to **issue certificates**? | CA flag, key usage |
| How **far down** may that permission be passed? | Path length |
| May the leaf's key do **this job**? | Key usage, extended key usage |

A stronger key does not help here. The forger signs with their own perfectly sound Ed25519 or RSA key, at any length you like.

#### Check 1: Validity period

Every certificate carries two times, `notBefore` and `notAfter`. It is valid from the first through the second, both ends included.

**Why:** an issuer vouches for a key for a limited time, much like the cryptoperiods you set for your own keys.

**Apply it to every certificate in the chain.** A fresh leaf under an expired intermediate is still a rejected chain. The check also depends on the verifier's clock being right.

#### Check 2: CA flag and path length

The extension called **basic constraints** holds two things:

- **CA flag:** may this certificate's key issue other certificates? If the flag is false, or the extension is **absent**, the answer is no.
- **Path length** (optional): the maximum number of intermediate CA certificates allowed **below** this one. The leaf is not counted. A value of 0 means "you may issue leaves, but no further CAs."

With `chain[0]` as the leaf, the CA at position $i$ has $i - 1$ CA certificates below it, so when a limit is present you require:

$$
i - 1 \le \text{pathLen}
$$

(The standard does not count a special kind called self-issued certificates; none appear in this unit.)

Ignoring the CA flag is a real bug, not a thought experiment. Microsoft's validation had it in 2002 (bulletin MS02-050), and Apple's iOS had it in 2011 (CVE-2011-0228).

#### Check 3: Key usage and extended key usage

**Key usage** limits the cryptographic operation:

- `keyCertSign`: this key may sign certificates. Require it on every issuer.
- `digitalSignature`: this key may sign other data, such as the live proof that a server holds its private key.

**Extended key usage (EKU)** limits the application job:

- `serverAuth`: may identify a TLS server.
- `clientAuth`: may identify a TLS client, as in mTLS.

So a certificate issued only to run a web server should not be able to log in to your payment service as a client.

**Standard versus policy.** The base standard (RFC 5280) treats a missing key usage or EKU extension as "no restriction." This unit's verifier is deliberately stricter and **rejects** a missing one. A missing basic constraints extension on an issuer is rejected under both.

The standard also leaves the trusted root's own fields to the verifier's configuration. Our policy checks the root too.

#### Worked example, part 1: the repaired verifier

This is a model for auditing. In production, use your platform's maintained X.509 verifier.

```python
def verify_chain(chain, trusted_roots, now, purpose):
    if len(chain) < 2:
        raise Reject("no issuer")            # a leaf needs someone vouching
    if chain[-1] not in trusted_roots:
        raise Reject("untrusted root")       # trust starts from our own list

    for i, cert in enumerate(chain):
        # TIME: every certificate, both ends
        if now < cert.not_before or now > cert.not_after:
            raise Reject("outside validity period")
        if i == 0:
            continue

        child = chain[i - 1]                 # cert claims to have issued child
        if child.issuer != cert.subject:
            raise Reject("names do not link")
        if not signature_ok(child, cert.public_key):
            raise Reject("bad signature")
        # AUTHORITY: "absent" (None) must fail, so test for "is not True"
        if cert.ca is not True:
            raise Reject("issuer is not a CA")
        if cert.key_usage is None or "keyCertSign" not in cert.key_usage:
            raise Reject("key may not sign certificates")
        # DEPTH: i - 1 CA certificates sit below this one
        if cert.path_len is not None and i - 1 > cert.path_len:
            raise Reject("path too long")

    leaf = chain[0]
    # JOB: the caller says which purpose it needs
    if leaf.key_usage is None or "digitalSignature" not in leaf.key_usage:
        raise Reject("key may not sign")
    if leaf.eku is None or purpose not in leaf.eku:
        raise Reject("wrong purpose")
    return True
```

Every test must pass, and any single failure rejects the chain.

#### Worked example, part 2: two candidate chains

The time now is 2026-12-25 and the required purpose is `serverAuth`. Each row is signed by the row below it, names link, and all signatures verify.

**Candidate A (the attack)**

| $i$ | Subject | Valid | CA | Path length | Key usage | EKU |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | bank.example (forged) | 2026-12-01 to 2027-12-01 | no | n/a | digitalSignature | serverAuth |
| 1 | blog.example | 2026-10-01 to 2027-01-01 | **no** | n/a | digitalSignature | serverAuth |
| 2 | Public TLS CA | 2024-01-01 to 2029-01-01 | yes | 0 | keyCertSign | none |
| 3 | Root | 2020-01-01 to 2040-01-01 | yes | no limit | keyCertSign | none |

- **Time:** all four are in date. Forged certificates can carry any dates the forger likes.
- **Authority at $i = 1$:** the blog is not a CA, and its key lacks `keyCertSign`. **Reject.**
- **Depth at $i = 2$:** one certificate now sits in a CA position below the intermediate, and $1 > 0$. This would also reject.

The second barrier exists only because this intermediate set a limit. Without it, the authority checks would be doing all the work.

**Candidate B (the real bank)**

| $i$ | Subject | Valid | CA | Path length | Key usage | EKU |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | bank.example | 2026-11-15 to 2027-05-15 | no | n/a | digitalSignature | serverAuth |
| 1 | Public TLS CA | 2024-01-01 to 2029-01-01 | yes | 0 | keyCertSign | none |
| 2 | Root | 2020-01-01 to 2040-01-01 | yes | no limit | keyCertSign | none |

- **Time:** all in date.
- **Authority:** both issuers are CAs with `keyCertSign`.
- **Depth:** the intermediate has $1 - 1 = 0$ CAs below it, and $0 \le 0$. The root has no limit.
- **Job:** the leaf has `digitalSignature` and `serverAuth`. **Accept.**

### Faded Example

> [!question] Complete the checks  
> Your payments service requires mTLS client certificates. The time now is 2026-12-25. Names link and signatures verify.
>
| $i$ | Subject | Valid | CA | Path length | Key usage | EKU |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | batch-worker | 2026-12-01 to 2027-03-01 | no | n/a | digitalSignature | serverAuth |
| 1 | Team CA | 2026-01-01 to 2028-01-01 | yes | 0 | keyCertSign | none |
| 2 | Corp Issuing CA | 2025-01-01 to 2030-01-01 | yes | 0 | keyCertSign | none |
| 3 | Corp Root (trusted) | 2020-01-01 to 2040-01-01 | yes | no limit | keyCertSign | none |
>
> 1. Required purpose: ______
> 2. Time: all in date? ______
> 3. Authority: every issuer allowed to sign certificates? ______
> 4. Depth: Team CA has ___ CAs below it (pass or fail). Corp Issuing CA has ___ CAs below it (pass or fail).
> 5. Job: ______
> 6. Verdict, and what must be reissued: ______

> [!check]- Answer & Why
>
> 1. **`clientAuth`**, because the certificate is identifying a caller.
> 2. **Yes**, all four.
> 3. **Yes.** All three issuers have the CA flag and `keyCertSign`.
> 4. Team CA has $0$ below it, and $0 \le 0$ **passes**. Corp Issuing CA has $1$ below it, and $1 > 0$ **fails**. Its limit says it may issue leaves only, so Team CA should never have existed beneath it.
> 5. **Fails.** The leaf allows `serverAuth` only.
> 6. **Reject.** Either issue the leaf directly from an authorized CA, or have the root issue a new Corp Issuing CA certificate with a path length of at least 1. The leaf also needs a new certificate with `clientAuth`. No field can be edited in place, because that breaks the signature.

### Boundary Conditions & Failure Modes

These checks can all pass and the connection can still be unsafe:

- **Wrong party.** A perfectly valid certificate for `attacker.example` passes, even if you meant to reach your bank. The next unit, on name matching, handles that.
- **Stolen key.** A thief using a leaked private key inside the validity period passes every check here.
- **Misbehaving trusted CA.** If an authorized CA issues a wrong certificate, the chain is still formally valid.
- **Wrong clock.** A slow clock can accept expired certificates. A fast one can reject good ones.
- **Verifier differences.** Real verifiers enforce more rules than this model. Some also treat an EKU on a CA certificate as limiting the certificates below it.
- **Beyond the connection.** A valid chain helps authenticate the other end of **one TLS connection**. If a proxy ends TLS and forwards the request, this check says nothing about who wrote the request body. Application messages may still need their own MAC or signature, as with your webhook.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Judge the chain  
> The time now is 2026-12-25 and the purpose is `serverAuth`. Names link, signatures verify, and the root is trusted. Accept or reject, and why?
>
| $i$ | Subject | Valid | CA | Path length | Key usage | EKU |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | api.shop.example | 2026-11-01 to 2027-02-01 | no | n/a | digitalSignature | serverAuth |
| 1 | Intermediate 2 | 2022-01-01 to 2026-12-20 | yes | 0 | keyCertSign | none |
| 2 | Intermediate 1 | 2021-01-01 to 2031-01-01 | yes | 1 | keyCertSign | none |
| 3 | Root | 2020-01-01 to 2040-01-01 | yes | no limit | keyCertSign | none |

> [!check]- Answer & Why  
> **Reject.** Intermediate 2 expired on 2026-12-20. A leaf that is still in date does not rescue it, because the chain depends on every link.
>
> Everything else passes. The depths are $0 \le 0$ and $1 \le 1$, both issuer permissions are present, and the leaf's job fields are right.

> [!question] Problem 2: Audit the code  
> A colleague wrote this mTLS verifier. A missing extension is represented as `None`. Find the flaws against this unit's policy, and give an input that exposes each one.
>
> 
>
```python
def verify_client_chain(chain, trusted_roots, now):
    if chain[-1] not in trusted_roots:
        raise Reject("untrusted root")
    if now > chain[0].not_after:
        raise Reject("expired")
    for i in range(1, len(chain)):
        child, parent = chain[i - 1], chain[i]
        if child.issuer != parent.subject or not signature_ok(child, parent.public_key):
            raise Reject("broken link")
        if parent.ca is False:
            raise Reject("not a CA")
        if parent.path_len is not None and i > parent.path_len:
            raise Reject("path too long")
    leaf = chain[0]
    if leaf.eku is not None and "clientAuth" not in leaf.eku:
        raise Reject("wrong purpose")
    return True
```

> [!check]- Answer & Why
>
| Flaw | Exposing input | Why it happens |
| --- | --- | --- |
| Time is checked only on the leaf | Expired intermediate is accepted | Each certificate has its own period |
| `notBefore` is never checked | Leaf dated to start next year is accepted | Only one end of the period is tested |
| `ca is False` | Issuer with no basic constraints is accepted | `None` is not `False`; use `is not True` |
| No `keyCertSign` check | CA-flagged issuer whose key usage is only `digitalSignature` is accepted | The key's permitted operation is ignored |
| `i > path_len` | Valid leaf under a path length 0 CA is **rejected** | Off by one; use `i - 1` |
| Missing EKU passes | Leaf with no EKU is accepted | The guard skips the check when the field is absent |
| No leaf key usage check | Leaf without `digitalSignature` is accepted | The leaf's permitted operation is ignored |
>
> There is also no minimum chain length, so a trusted root with no EKU, presented alone, is accepted as a client.
>
> The off-by-one matters for security too. When good chains fail, someone is tempted to delete the depth check altogether.

> [!question] Transfer: Specify the certificates  
> An internal `reports` service receives mTLS requests and also calls a `ledger` service over mTLS. Your issuing CA should create leaf certificates only. Specify the fields for the CA and for the certificates that `reports` uses.

> [!check]- Answer & Why  
> **Issuing CA:** CA flag true, path length 0, key usage `keyCertSign`, and a defined validity period. Path length 0 stops it from creating further CAs, including by mistake.
>
> **For `reports`:** two leaves with **separate key pairs**, each with CA false, key usage `digitalSignature`, and a defined validity period.
>
> - The receiving certificate has EKU `serverAuth`.
> - The calling certificate has EKU `clientAuth`.
>
> One leaf listing both purposes would pass the verifier. Two keys give better key separation, so a leak of one does not automatically hand over the other role. The cost is a second key to manage and rotate.

### Retention Anchors

**Decision trigger.** When you see "the chain leads to a trusted root," ask: *in date, allowed to issue, within depth, right job?*

**Invariants**

- Every certificate in the chain must be in its validity period.
- Every issuer must be explicitly a CA and permitted to sign certificates.
- A CA at position $i$ with a limit needs $i - 1 \le \text{pathLen}$.
- The leaf must be permitted to do the job you are asking of it.

**Error traps**

- Treating a valid signature as permission to sign.
- Treating a missing CA flag as anything other than "no."
- Checking only the leaf's expiry date.
- Counting the leaf in the path length.
- Accepting a server certificate as a client identity.
