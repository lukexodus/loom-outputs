## Authenticity That Survives the Middle

### Advance Organizer

**Where you are:** Chapter 8, unit 69 of 72. You know how TLS and mTLS protect a connection. This unit asks what happens to a message after it leaves that connection.

**What you are building on:**

- **Context binding:** associated data (AAD) makes a ciphertext fail to open when it is moved to the wrong tenant, record or field.
- **What exactly was signed:** a signature protects exactly the bytes that were verified, and nothing next to them.
- **Forwarded identity headers:** a header saying who called is only text, and anyone who can reach the receiver may be able to write it.

**Four plain terms:**

- A **hop** is one connection between two machines.
- An **intermediary** is anything between the message's author and the service that acts on it.
- A **message queue** is a service that stores messages until a worker picks them up. Senders *publish* to it.
- **End-to-end** means checked by the final actor against something the original author produced.

**The problem solved:** deciding when mTLS is enough, and when the message needs its own protection.

> [!question] Entry Prediction  
> `support-service` sends a refund request over mTLS to a gateway. The gateway publishes it to a queue over mTLS. A worker reads it over mTLS. A compromised `reporting-service`, which is legitimately allowed to publish to that queue, adds its own refund job labeled as coming from `support-service`.
>
> Does mTLS stop this? What exactly did the worker's mTLS connection prove?

> [!check]- Answer & Why  
> **No.** The worker's connection proved that it was talking to the real queue, and the queue could check that the worker was a permitted client. `reporting-service` also passed its own mTLS check, because it *is* `reporting-service`.
>
> None of those connections states **who wrote this particular job**. Once the queue stores the message, the author's connection is gone, and so is the proof that came with it.

---

### Concrete-to-Abstract Model

#### Case 1: trusting the pipes

```python
# refunds-worker: may run hours after the request was accepted
def handle(job):
    # "Safe: every connection in our system uses mTLS."
    if job.headers["X-Caller"] != "support-service":   # written by the gateway
        raise PermissionError
    order = json.loads(job.body)
    refund(order["order_id"], order["amount_cents"])
```

Anyone who can write to the queue can set `X-Caller` and the body. That includes other publishers, a queue administrator and a buggy gateway.

```mermaid
flowchart LR
  S["support-service<br/>author, holds private key"] -- "mTLS hop 1" --> G["gateway<br/>opens the traffic"]
  G -- "mTLS hop 2" --> Q["queue<br/>stores the message"]
  Q -- "mTLS hop 3" --> W["refunds-worker<br/>acts"]
  X["reporting-service<br/>allowed to publish"] -- "mTLS: forged job" --> Q
  S -. "message signature, checked by the worker itself" .-> W
```

Each solid arrow is protected separately. Only the dotted line connects the **author** to the **actor**. That dotted line is **message-level protection**: a signature or AEAD tag that travels *with* the message through every intermediary.

#### Case 2: signing only the body

```python
def handle(job):
    if not ed25519_verify(SUPPORT_PUBLIC_KEY, job.body, job.signature):
        raise ValueError("bad signature")
    order = json.loads(job.body)
    refund(order["order_id"], order["amount_cents"])
```

The forged job now fails. Suppose, though, that `support-service` also signs charge jobs with the same key, and both look like this:

```json
{"order_id": "A17", "amount_cents": 4000}
```

Someone who can write to the queues copies a genuine **charge** job into the **refund** queue. The signature verifies. The same person can copy a genuine refund job five times, or next month, and it verifies every time. This is "verify one thing, act on another" again: the worker verified *a body* and acted on *a refund, here, now*. Only the body was signed.

#### The invariant

> **The service that acts must itself verify that the true author approved this operation, on this target, with this body, for this recipient, and that the approval is still fresh and unused.**

| Binding | Question it answers | Example value | Stops |
| --- | --- | --- | --- |
| Operation | Do what? | `refund.create` | Charge reused as refund |
| Target | To which thing? | `tenant-7/order/A17` | Redirection to another order |
| Body | With what details? | exact bytes received | Amount editing |
| Audience | Who should act? | `prod/refunds-worker` | Staging or other-service reuse |
| Freshness | Still valid, and unused? | message ID, created, expires | Replay |

This is the AAD idea applied to a whole request. AAD binds a ciphertext to its place; here the signature binds a command to its meaning.

---

### Worked → Faded Practice + Misconception Repair

#### When is mTLS enough?

mTLS alone can be enough when **all three** are true:

1. The service that acts is the other end of the mTLS connection, with nothing in between that opens the traffic.
2. It acts on the request as it arrives, and the request is not replayable TLS early data (0-RTT).
3. Nobody needs to check later who asked.

If any is false, ask: *would I let every component that can touch these bytes write this request itself?* If not, protect the message.

#### Choosing the protection

| Construction | Intermediaries can read? | Who can create a valid message? | Use when |
| --- | --- | --- | --- |
| Ed25519 signature | Yes | Only the private-key holder | Consumers must verify but never forge |
| HMAC | Yes | Every holder of the shared key | Both ends may safely have forging power |
| AEAD (envelope encryption) | No | Anyone able to use a suitable data key | Contents must be hidden, and all key users are trusted as authors |
| AEAD **plus** Ed25519 | No | Only the private-key holder | Contents hidden **and** a specific author proven |

#### Worked example: the refund job

**Step 1: turn the fields into unambiguous bytes.** Length prefixes prevent two different field lists from producing the same byte string. The first field is a domain-separation label, so these bytes cannot pass as some other kind of signed message.

```python
def lp(b):                                   # 4-byte length, then the bytes
    return len(b).to_bytes(4, "big") + b

def signed_bytes(kid, audience, operation, target, msg_id, created, expires, body):
    text = ["acme/job-sig/v1", kid, audience, operation, target,
            msg_id, str(created), str(expires)]
    return b"".join(lp(t.encode("utf-8")) for t in text) + lp(body)
```

**Step 2: sign at the author.** `support-service` signs, not the gateway. A gateway signature would only prove what the gateway claims.

```python
body = json.dumps({"amount_cents": 4000}).encode()     # serialize exactly once
now = unix_time()
meta = {"kid": CURRENT_KID, "target": "tenant-7/order/A17",
        "msg_id": random_bytes(16).hex(), "created": now, "expires": now + 3600}

data = signed_bytes(meta["kid"], "prod/refunds-worker", "refund.create",
                    meta["target"], meta["msg_id"],
                    meta["created"], meta["expires"], body)
publish(meta, body, ed25519_sign(PRIVATE_KEY, data))
```

The target appears **once**, in signed metadata, so the worker cannot check one order ID and act on another.

**Step 3: verify at the actor.**

```python
MY_AUDIENCE, MY_OPERATION = "prod/refunds-worker", "refund.create"
MAX_LIFETIME, SKEW = 3600, 60          # SKEW: allowed clock difference, seconds

def handle(job):
    m = job.meta
    entry = TRUSTED_KEYS.get(m["kid"])           # kid -> (public key, signer name)
    if entry is None:
        raise Rejected("unknown key")
    public_key, signer = entry

    data = signed_bytes(m["kid"], MY_AUDIENCE, MY_OPERATION, m["target"],
                        m["msg_id"], m["created"], m["expires"], job.body)
    if not ed25519_verify(public_key, data, job.signature):
        raise Rejected("bad signature")

    now = unix_time()
    if not (m["created"] <= now + SKEW and now <= m["expires"] + SKEW
            and 0 < m["expires"] - m["created"] <= MAX_LIFETIME):
        raise Rejected("not fresh")
    if not may(signer, MY_OPERATION, m["target"]):
        raise Rejected("not allowed")
    amount = parse_amount(job.body)              # positive integer, or raise

    with db.transaction():                       # both writes happen, or neither
        if not db.insert_if_absent("processed", (signer, m["msg_id"])):
            return                               # already done
        db.insert_refund(m["target"], amount)
```

**Why each choice matters:**

- **Audience and operation are the worker's own constants.** A charge job fails verification here because the rebuilt bytes differ. The message never gets to declare what it means to this worker.
- **The key comes from a pinned list.** `kid` only selects from keys the worker already trusts.
- **Signature before everything else.** A forged message cannot use up a real message ID or reach the body parser.
- **Authorization is separate.** A valid signature identifies the signer. It does not grant that signer every order.
- **Deduplication and the refund share one transaction.** Queues often deliver a message more than once. If the ID were saved first and the worker then crashed, the retry would be discarded and the refund lost.
- **Keep processed IDs** at least until `expires + SKEW`. Forgetting them sooner reopens replay.

#### Keys must outlive the waiting time

A message may sit in the queue while you rotate keys.

- **Planned rotation:** distribute the new public key, then switch signing, and keep the old key verify-only for at least the maximum message lifetime plus skew.
- **Compromise:** remove the old public key immediately. Waiting messages signed with it are rejected, and the author must reissue the legitimate ones.

#### Layering over mTLS

Adding signatures does **not** mean removing mTLS.

| Property | mTLS on each hop | Message protection |
| --- | --- | --- |
| Hides traffic on the network | Yes | Only if the message is encrypted |
| Limits who may connect or publish (with authorization rules) | Yes | No |
| Detects changes made *inside* an intermediary | No | Yes, for covered bytes |
| Identifies the original author after storage | No | Yes |

#### Faded example: a request through a TLS-terminating edge

> [!question] Fill in the missing fields  
> A partner sends `POST /v1/accounts/acct-9/payouts?currency=PHP`. An edge server (a front-end run by another company) ends TLS and forwards the request to your payouts service. The current code signs only the method and body.
>
> 
>
```python
fields = [b"partner-api/v1", kid,
          ____,          # (a) which system should act
          method,
          ____,          # (b) which resource and options
          ____,          # (c) which particular message
          ____, ____,    # (d) time limits
          raw_body]
signature_input = b"".join(lp(f) for f in fields)
```
>
> Also decide: where should the payouts service get (a), the method, and (b) when it verifies?

> [!check]- Answer & Why
>
> - **(a)** The audience, such as `prod/payouts`. The service uses its **own configured value**, so sandbox requests cannot work in production.
> - **(b)** The path **and query string**. Without them, the account or currency can be changed.
> - **(c)** A unique message ID, deduplicated per partner.
> - **(d)** Created and expiry times.
>
> Take the method, path and query from **the request your code will actually execute**, not from a header such as `X-Original-Path`. Otherwise an intermediary can show the verifier the old path while routing to a different one. If the edge legitimately rewrites paths, undo that with a fixed rule configured in your service.

**In production:** HTTP Message Signatures (RFC 9421) is a standard format for this. You choose which parts of a request are covered. Two traps follow:

- The verifier must **require** its list of parts. A correct signature over too few parts is still mathematically valid.
- The body is normally covered through a `Content-Digest` header, which holds a hash of the body. Verify the signature **and** recompute the hash from the bytes you received.

#### Misconception repair

**"With mTLS everywhere, message signatures are redundant."** False. mTLS answers "who is on the other end of this connection?" A signature answers "who approved these bytes?" In a single direct connection the answers may be enough for the same decision. With a queue or a terminating proxy they are not. It does not follow that every internal call needs a signature: a direct call that meets all three conditions above may need only mTLS plus authorization.

**"A signed body is safe to accept anywhere, at any time."** False. A signature does not expire or know where it is. Unless operation, target, audience and freshness are covered **and checked**, a genuine message can be reused to do something its author never approved.

**"Just encrypt the queue with a 256-bit key."** This does not solve authorship.

- Encryption without authentication, such as bare CBC, can be altered without the key.
- AEAD detects changes, but every party able to create valid ciphertexts can still forge messages.
- A longer key changes neither who holds it nor which context it covers.

---

### Exit Check (Production & Transfer)

> [!question] Explain, then design  
> Each night, `payroll-service` writes a salary file to object storage (a service that keeps files). Hours later, `transfer-worker` reads it and pays employees. Storage staff must not read salaries. Only `payroll-service` may create payment files. A pay period must never be paid twice.
>
> A teammate says: "Storage uses mTLS and the file uses AES-256-GCM. A signature adds nothing."
>
> 1. Explain the flaw.
> 2. Specify the construction: what is protected, what is covered, the verification order, replay defense and key rotation. Assume one complete file per pay period.

> [!check]- Answer & Why  
> **1. The flaw.** mTLS ends at the storage service, so it says nothing later about who wrote the file. GCM hides the contents and detects changes, but it proves only that someone with the data key produced the ciphertext. With envelope encryption, anyone permitted to obtain a new data key under that key-encryption key (KEK) could create a complete, valid file.
>
> **2. Construction.**
>
> - **Hide:** generate a fresh data encryption key (DEK) per file through the key management service (KMS). Encrypt with AEAD and store the DEK only in wrapped form. Bind the file's context to both the AEAD and the key wrapping.
> - **Prove the author:** Ed25519-sign a length-prefixed encoding of: version label, `kid`, audience (`prod/transfer-worker`), operation (`payroll.pay`), company and pay period, file ID, created, expires, AEAD algorithm, nonce and ciphertext.
> - **Verify in this order:** pinned public key and algorithm → signature, with audience and operation taken from worker constants → expiry and authorization → check that the signed period is the one due → unwrap the DEK → AEAD open → strict parsing.
> - **Prevent double payment:** in one database transaction, record the payment instructions under a **unique (company, pay period)** rule, then send them using stable payment IDs that the bank can deduplicate. A file ID alone is too weak, because a regenerated file for the same period would have a new ID.
> - **Rotate:** keep the old public key verify-only until the last file signed with it has expired. Keep the KEK able to unwrap for as long as the file must remain readable.
>
> **Why leave the wrapped DEK outside the signature?** It lets you re-wrap the DEK under a new KEK without re-signing. Replacing it with a wrong key makes AEAD opening fail, and an outsider cannot alter the signed nonce or ciphertext.

---

### Retention Anchors

**Core primitives**

- **mTLS:** protects and authenticates one connection.
- **Ed25519:** proves authorship without giving verifiers the power to forge.
- **AEAD:** hides and protects a message among holders of the key.
- **Transaction plus unique ID:** turns "seen before?" into a reliable check.

**Causal edges**

- Intermediary opens or stores the message → the connection's proof does not reach the actor → protect the message.
- Operation or audience not covered → a genuine message can change meaning → rebuild the signed bytes from the actor's own constants.
- Signature stays valid when copied → check expiry **and** prior use.
- Messages wait → old verification keys must remain available for at least that wait.

**Boundary conditions**

- A signature covers only the bytes and fields you verify.
- A signature does not hide anything.
- It cannot save you if the author's service or private key is compromised: the forged message will verify.
- Keep mTLS and authorization underneath message protection.

**One sentence to keep:** *mTLS tells you who handed you the message; message protection tells you who authored it and what they meant.*

**Next:** Capstone I takes a new requirement from start to finished construction.
