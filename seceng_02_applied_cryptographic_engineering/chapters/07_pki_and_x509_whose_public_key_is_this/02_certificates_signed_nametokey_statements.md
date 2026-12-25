## Certificates: Signed Name-to-Key Statements

### Advance Organizer

**Where you are:** Chapter 7 asks, "Whose public key is this?"

**What you already have:**

- **Ed25519:** the private key signs exact bytes, and the matching public key verifies them but cannot create signatures.
- **`verify=False`:** this setting made a client skip the check on the other side's certificate, so a man in the middle could substitute his own key.

**The problem this unit solves:** you have 50 services that must recognize each other. You could copy all their public keys into every service and keep those copies current. Or each service could hold **one** public key, belonging to a party that signs statements about the others. Such a signed statement is a **certificate**. **X.509** is the standard format for certificates, including those used by HTTPS.

> [!question] Entry Prediction  
> An attacker has an exact copy of the genuine certificate for `billing.internal`. He sends it to your server, and your server correctly checks the signature on it. Should the server now believe it is talking to `billing.internal`? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The signature check shows that the certificate is genuine. It shows nothing about who is sending it. A certificate is public and can be copied like any file. The sender must also show that he holds the private key that matches the public key inside it.

---

### Concrete-to-Abstract Model

#### A broken production snippet

An invoice service lets the billing service export all invoices:

```python
def export_endpoint(request):
    cert = parse_cert(request.headers["X-Client-Cert"])
    if cert.subject == b"billing.internal":   # BROKEN
        return export_all_invoices()
    raise Reject("not billing")
```

The request arrives over HTTPS, so it looks protected. But HTTPS only protected the header while it travelled. The **sender chose** what to put in it.

An attacker can type any certificate with the name `billing.internal` into that header. Nothing checks who wrote the certificate, and nothing checks who is sending it.

#### What a certificate holds

Here is a simplified one:

```text
issuer name        : acme-issuer
subject name       : billing.internal
subject public key : 3f a9 1c ... (32 bytes)
issuer signature   : 8b 02 e4 ... (64 bytes, covers the three fields above)
```

| Term | Plain meaning |
| --- | --- |
| **Subject name** | Who the certificate is about |
| **Subject public key** | The public key that goes with that name |
| **Issuer** | The party making the statement |
| **Issuer signature** | The issuer's signature over the name and key together |

The issuer is saying: **"The owner of the private key matching this public key may be called `billing.internal`."**

The statement is only as good as the issuer's care. The issuer must check that the name and key belong together before signing.

#### Two different key pairs

Keep these separate. Most confusion comes from mixing them up.

| Key pair | Private key held by | Public key held by | Used to sign |
| --- | --- | --- | --- |
| Issuer's | The issuer only | The verifier, **in advance** | Certificates |
| Subject's | The subject only (`billing.internal`) | Anyone, since it is in the certificate | Proofs that "I am here now" |

The **verifier** is whoever is deciding whether to believe the claim. Here it is the invoice service.

#### Structure

```mermaid
sequenceDiagram
    participant I as Issuer
    participant S as billing.internal
    participant V as Invoice service (verifier)
    Note over V: Already holds the issuer public key
    I->>S: Issues certificate (name, public key, issuer signature)
    S->>V: Presents certificate (public and copyable)
    V->>V: Check 1, issuer signature using issuer public key
    V->>S: Sends a fresh random challenge
    S->>V: Signs the challenge with its private key
    V->>V: Check 2, signature using public key from certificate
    Note over V: Both pass, so the peer is billing.internal
```

**Proof of private-key possession** means the peer signs something new with the private key, without ever revealing that key.

#### The invariant

An **invariant** is a rule that must always hold. Accept "this peer is N" only if **both** are true:

1. A certificate linking name N to public key K verifies under an issuer key **you already held**.
2. The peer signs **fresh bytes tied to this exchange**, and that signature verifies under K.

Check 1 answers "Which key belongs to N?" Check 2 answers "Is the holder of that key here now?"

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: repairing the invoice service

**Step 1. Write down exactly what the issuer signed.**

```python
def lp(x):                      # length-prefix: 2-byte length, then the bytes
    return len(x).to_bytes(2, "big") + x

def cert_body(cert):
    return (b"toy-cert-v1"      # label: these bytes are a certificate
            + lp(cert.issuer)
            + lp(cert.subject)
            + lp(cert.subject_key))
```

*Why:* this is "What exactly was signed?" again. The name and key must be under **one** signature, or an attacker could pair a genuine name with his own key. Length prefixes stop field boundaries from shifting. Real X.509 also signs one exact byte encoding of the certificate body, though its format differs from this toy one.

**Step 2. Check the issuer signature with your own copy of the issuer key.**

```python
ISSUER_KEYS = {b"acme-issuer": ACME_PUBLIC_KEY}   # from your configuration

def check_cert(cert):
    issuer_key = ISSUER_KEYS.get(cert.issuer)
    if issuer_key is None:
        raise Reject("unknown issuer")
    ed25519_verify(issuer_key, cert_body(cert), cert.signature)  # raises if bad
    return cert.subject, cert.subject_key
```

*Why:* the issuer name in the certificate only **selects** a key you already trust. The peer never supplies that key.

**Step 3. Demand proof of possession.**

```python
# Verifier
subject, subject_key = check_cert(cert)
challenge = csprng(32)                  # new for every connection
send(challenge)
proof = receive()

# Peer (the only side with the private key)
msg = b"toy-possession-v1" + lp(b"invoice-service") + lp(challenge)
send(ed25519_sign(my_private_key, msg))

# Verifier
msg = b"toy-possession-v1" + lp(b"invoice-service") + lp(challenge)
ed25519_verify(subject_key, msg, proof)  # raises if bad
# Only now: the peer is `subject`
```

*Why each part is there:*

- **Fresh challenge:** a recorded old proof will not match the new challenge.
- **Label:** this signature cannot be passed off as some other kind of signed message.
- **Verifier's name:** a proof made for a different service is rejected here.

**Step 4. Test against attacks.**

| Attacker's move | What stops it |
| --- | --- |
| Writes his own certificate for `billing.internal` and signs it himself | Check 1: no issuer key you hold verifies it |
| Swaps his public key into the genuine certificate | Check 1: the signed bytes changed |
| Copies the genuine certificate | Check 2: he lacks the private key |
| Replays an old proof | Check 2: the challenge is different |
| Uses his own genuine certificate for `reporting.internal` | Both checks pass, **as `reporting.internal`**. Your code must then deny the export to that name |

The last row matters: these checks establish **who** the peer is. What that peer may do is a separate decision.

#### Where the toy protocol stops

A man in the middle could pass your challenge to the real billing service, then pass its answer back to you. The proof is genuine, but the connection belongs to the attacker. The proof must also be tied to the **specific connection**.

**TLS 1.3** (the current version of the protocol under HTTPS) does this: a side presenting a certificate signs a hash of the setup messages of that connection. In ordinary HTTPS only the server presents a certificate. In **mutual TLS (mTLS)** the client presents one too. In production, use mTLS rather than writing your own challenge protocol.

#### Faded practice

> [!question] Fill the five blanks  
> A backup server must identify an agent that uploads database backups.
>
> 
>
```python
ISSUER_KEYS = {b"ops-issuer": OPS_PUBLIC_KEY}

def authenticate(conn):
    cert = conn.receive_cert()
    issuer_key = ____A____
    if issuer_key is None:
        raise Reject("unknown issuer")
    ed25519_verify(issuer_key, ____B____, cert.signature)
    challenge = ____C____
    conn.send(challenge)
    proof = conn.receive_proof()
    msg = b"backup-possession-v1" + lp(b"backup-server") + lp(challenge)
    ed25519_verify(____D____, msg, proof)
    return ____E____
```

> [!check]- Answer & Why
>
> - **A:** `ISSUER_KEYS.get(cert.issuer)`. The key comes from your configuration. A key sent by the peer would let the peer approve himself.
> - **B:** `cert_body(cert)`. It must be the exact bytes the issuer signed, covering issuer, name and key.
> - **C:** `csprng(32)`. A predictable or reused challenge lets an attacker reuse a proof.
> - **D:** `cert.subject_key`. Possession is proved with the **subject's** key pair, not the issuer's.
> - **E:** `cert.subject`. Take the identity from the signed certificate, never from a separate unsigned field.

#### Misconception repair

**"Presenting a certificate proves identity."** It does not. A server sends its certificate to clients that connect, so a copy is easy to get. The evidence of presence is the fresh signature. A longer key would not help here, because someone replaying a copy never needs to break any key.

**"A certificate contains the private key."** It does not. It contains the **public** key. If it held the private key, everyone who received it could impersonate the subject. Deployments usually keep two items:

| Item | Example file | May be shared? |
| --- | --- | --- |
| Certificate | `billing.crt` | Yes |
| Private key | `billing.key` | **No** |

Some file formats package both together. That file is a container holding a certificate **and** a key, and it must be protected as a secret.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> State what the issuer asserts. Then explain what goes wrong if a verifier does check 1 without check 2, and check 2 without check 1.

> [!check]- Answer & Why  
> **Assertion:** the holder of the private key matching this public key may be called by this subject name.
>
> - **Check 1 only:** anyone with a copy of the certificate is accepted, because certificates are public.
> - **Check 2 only:** an attacker makes a key pair, writes any name beside the public key, and signs the challenge successfully. He has proved that he holds *a* key, with nothing trustworthy linking it to the name.

> [!question] 2. Audit unfamiliar code  
> Sensors send one-way reports, so there is no challenge round trip. Find three flaws, give the attack for each, and repair it.
>
> 
>
```python
def accept_report(req):
    cert = parse_cert(req.header_bytes("Cert"))
    issuer_key = req.header_bytes("Issuer-Key")
    ed25519_verify(issuer_key, cert_body(cert), cert.signature)
    ed25519_verify(cert.subject_key, req.body, req.header_bytes("Signature"))
    store_reading(device=req.header("Device-Name"), data=req.body)
```

> [!check]- Answer & Why
>
| Flaw | Attack | Repair |
| --- | --- | --- |
| Issuer key comes from the request | The attacker supplies his own issuer key and certificate, so any name passes | Look up the issuer key in the server's configuration |
| Only the body is signed, with nothing showing freshness or purpose | A captured report is sent again and accepted | Sign a label, recipient name, message ID, timestamp and body, with length prefixes |
| Device name comes from a separate header | A genuine sensor files readings under another sensor's name | Use `cert.subject` |
>
> For freshness, verify the signature first, reject timestamps outside a short window, then record the message ID for that sender in one atomic step and reject repeats. The signature still proves possession here, while the timestamp and ID replace the job of the challenge.
>
> This repair limits replay to one acceptance per message. It does not show that the sensor's readings are true: a stolen private key would pass every check.

---

### Retention Anchors

**Core pieces**

- **Certificate:** subject name, subject public key and issuer information, signed by the issuer.
- **Private key:** stays with the subject and is not in the certificate.
- **Proof of possession:** a fresh, context-bound signature made with that private key.

**Causal edges**

- Issuer key already held → certificate can be checked → name is linked to a public key.
- Fresh signature verifies under that key → the key holder took part in this exchange.
- Either link missing → impersonation.

**Boundary conditions**

- A certificate is a public statement, **not a password**.
- Identity is not permission.
- If a proxy (a middle server that receives HTTPS and forwards requests) checks certificates for you, your application is relying on the proxy's word. That is sound only if requests cannot bypass the proxy and the proxy overwrites any identity header sent by the client.
- The simplified certificate here is **not a complete production check**. Real X.509 certificates carry more conditions, which later units add. Use a maintained TLS implementation.

**Next:** how a verifier comes to hold an issuer key, and what happens when one issuer vouches for another.
