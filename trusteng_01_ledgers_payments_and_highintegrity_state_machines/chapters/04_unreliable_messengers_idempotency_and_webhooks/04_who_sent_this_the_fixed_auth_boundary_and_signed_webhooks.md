## Who Sent This? The Fixed Auth Boundary and Signed Webhooks

### Advance Organizer

In the last unit your server claimed an idempotency key, compared request fingerprints and replayed stored responses. All of that assumed the request came from someone entitled to send it. This unit adds the gate in front of that logic.

| Order | Question the server asks | Where you learn the answer |
| --- | --- | --- |
| 1 | **Who sent this, and did it arrive unchanged?** | This unit |
| 2 | Have I already done it? | Idempotency keys (last unit) and the next unit |
| 3 | Does it fit my records? | Constraints and the ledger's posting function |

Here is the failure that makes question 1 matter. A **webhook** is an HTTP request a payment provider sends to your server to say something happened. It arrives at an **endpoint**, which is a URL on your server, such as `/webhooks/payments`.

```json
{"type": "payment.succeeded", "payment_id": "pay_81",
 "user_id": "u_42", "amount_minor": 5000, "currency": "USD"}
```

> [!question] Entry Prediction  
> Your handler credits `u_42` with USD 50.00 whenever this JSON arrives. It uses your single posting function, so the entry sums to zero and carries `pay_81` as a unique business reference. A stranger who has learned the URL sends this request. Which of your protections stops them?

> [!check]- Answer & Why  
> **None of them.** The entry debits provider receivable and credits the user's wallet, so it balances perfectly. The unique reference blocks a second `pay_81`, but the stranger can invent `pay_82`, `pay_83` and so on.
>
> Ledger invariants check that records agree *with each other*. They cannot check that a real payment happened. Comparing against the provider's settlement records would expose the fake later, but that is detection, and the money may already be spent. Prevention has to happen at the door.

### Chunked Structure & Dual Coding

#### Chunk 1: The authenticated-caller boundary

The **authenticated-caller boundary** is the line in your server past which code may treat "who is calling" as a settled fact. Nothing before that line is trusted.

Two kinds of caller cross it, with different proofs:

|  | Your user's request | Provider's webhook |
| --- | --- | --- |
| Who is calling | A person using your app | A machine at the provider |
| Proof | A login token or session | A signature on the message |
| What you get | A `user_id` | "This came from a holder of our shared secret" |

A short recap on the user side. **OAuth** is a standard for giving an app limited access by issuing it a **token**, a credential it presents with requests. **OpenID Connect (OIDC)** builds on OAuth to tell the app *who* logged in. A **session** is your server's record that a login already happened.

In this course, that login machinery is **held fixed**: assume it hands you a correct `user_id`. Take the ID from there, never from a field in the request body. You must still check that this user may touch this particular wallet.

A webhook has no logged-in user. **HTTPS**, the encrypted form of HTTP, protects messages in transit, but anyone can open an HTTPS connection to your public URL. The message needs its own proof.

#### Chunk 2: The keyed-hash (HMAC) signature

Your request fingerprint was a **hash**: a function that turns any input into a short, fixed-length value, where changing one character changes the result completely. A plain hash proves nothing about the sender, because anyone can compute it.

**HMAC** (hash-based message authentication code) is a hash that also takes a **secret key**. Here the key is a random value known only to you and the provider. Without it, a stranger cannot produce the right output. That output is the **signature**.

```mermaid
sequenceDiagram
    participant P as Provider (has secret)
    participant S as Your server (has secret)
    P->>P: sig = HMAC(secret, time + "." + body)
    P->>S: body, time, sig
    S->>S: recompute HMAC from received bytes
    S->>S: compare with sig
    S->>S: check how old the time is
    S-->>P: reject if either check fails
    S->>S: only then parse the body
```

The secret never travels with the message. You prove a match by computing the same thing on your side. Keep the secret out of source code, just as you would a password.

#### Chunk 3: Sign and verify the raw bytes

Text crosses the network as **bytes** (numbers), and every space counts. The **raw body** is the exact bytes you received, before any code has interpreted them.

Many web frameworks **parse** JSON for you, turning text into program objects. Turning those objects back into text is called **re-serializing**. Watch what that does:

```python
import json

raw = b'{"payment_id":"pay_81","amount_minor":5000}'
again = json.dumps(json.loads(raw)).encode()

print(again)         # b'{"payment_id": "pay_81", "amount_minor": 5000}'
print(raw == again)  # False
```

Python added a space after each colon and comma. The *meaning* is identical, but the *bytes* differ, so the HMAC differs and a genuine webhook is rejected. Other tools may also reorder keys or write characters differently.

Do not try to guess the provider's formatting. Capture the raw bytes, verify them, then parse those same bytes.

#### Chunk 4: The replay time window

Suppose an attacker captures one genuine signed request. They can send it again, unchanged, and the signature is still valid. This is a **replay attack**.

The defence has two parts:

1. The provider includes the signing time `t` **inside the signed message**, so nobody can change it without breaking the signature.
2. You reject a message whose `t` is too far from your clock:

$$
|\text{now} - t| \le \text{tolerance}
$$

With a tolerance of 300 seconds, a copy sent an hour later fails. A copy sent 40 seconds later **still passes**. The window limits how long a captured message stays usable. It does not make the message single-use.

Stripe is one real example. It signs the timestamp, a period and the unmodified body using HMAC with the SHA-256 hash function. Its libraries allow a 5-minute difference by default, and a tolerance of zero turns the age check off. Each retry gets a fresh timestamp and signature. So a genuine retry an hour later passes the window, even though it reports something you may already have handled. [docs.stripe.com](https://docs.stripe.com/webhooks.md)

Keep your server clock synchronized, or genuine messages will look too old or too new.

### Worked Example: A Complete Verifier

This uses a teaching scheme: headers carry `t` and a signature over `t + "." + raw_body`. Real providers differ in header names and details, so follow their documentation and prefer their official library.

```python
import hashlib, hmac, json, time

TOLERANCE_SECONDS = 300

def verify(raw_body: bytes, t: str, sig: str, secret: bytes, now: int) -> bool:
    signed = t.encode() + b"." + raw_body                             # step 1
    expected = hmac.new(secret, signed, hashlib.sha256).hexdigest()   # step 2
    if not hmac.compare_digest(expected.encode(), sig.encode()):      # step 3
        return False
    return abs(now - int(t)) <= TOLERANCE_SECONDS                     # step 4

def handle(request):
    raw = request.raw_body                  # bytes, exactly as received
    ok = verify(raw,
                request.headers.get("X-Pay-Timestamp", ""),
                request.headers.get("X-Pay-Signature", ""),
                SECRET, now=int(time.time()))
    if not ok:
        return 400                          # nothing parsed or written
    event = json.loads(raw)                 # step 5
    return apply_payment(event)             # your value logic
```

`SECRET`, `request` and `apply_payment` stand for parts your application supplies.

| Step | What it does | Why |
| --- | --- | --- |
| 1 | Joins time and raw body | Protects both from alteration |
| 2 | Computes the expected signature | Only a secret holder can get this value |
| 3 | Compares in **constant time** | An ordinary comparison can stop at the first mismatch, and that timing can leak clues. `compare_digest` is built to avoid this |
| 4 | Checks the age, after the signature | `t` is trustworthy only once the signature has matched |
| 5 | Parses | Unverified content never reaches your logic |

#### Faded example: your turn

> [!question] Fill the three blanks  
> A second provider sends one header such as `t=1798765432,v1=ab12...` with exactly one `v1` signature. It signs the time, a period and the raw body. Use a 300-second window.
>
> 
>
```python
def verify_shop(raw_body, header, secret, now):
    # turn "t=...,v1=..." into {"t": ..., "v1": ...}
    parts = dict(item.partition("=")[::2] for item in header.split(","))
    t = parts.get("t", "")
    signed = ______                                   # blank 1
    expected = hmac.new(secret, signed, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(______, parts.get("v1", "").encode()):  # blank 2
        return False
    return ______                                     # blank 3
```

> [!check]- Answer & Why
>
> 1. `t.encode() + b"." + raw_body`. You must rebuild exactly the bytes the provider signed. Parsed or reformatted JSON would not match.
> 2. `expected.encode()`. You compare *your* computed value with the one received, using the constant-time function.
> 3. `abs(now - int(t)) <= 300`. `abs` rejects times too far in the past *or* the future.

#### What a valid signature does and does not show

| Question | Answered by a valid signature? |
| --- | --- |
| Was it made by someone holding the secret? | **Yes.** That includes you, since the secret is shared |
| Are the signed bytes unaltered? | **Yes** |
| Is this the first time I have seen it? (**novelty**) | **No** |
| Did it happen before or after another message? (**order**) | **No.** `t` is when this delivery was signed |
| Is it still true now? (**current state**) | **No.** It is a report from the past |

A signature also does not show that the contents match your records. Before moving value, compare `payment_id`, amount and currency with the intent you persisted before calling the provider, and take the user from that record.

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| Hash vs HMAC | **Fingerprint:** anyone can compute it, and it detects a changed request under a reused key | **Signature:** needs the secret, and it shows who could have made the message |
| Two meanings of "replay" | **Stored response replay:** your server safely returns an earlier answer | **Replay attack:** someone resends a captured signed message |
| Authentic vs new | **Authentic:** the signature check passes | **New:** only your database's memory can tell |
| Signing time vs event time | **`t` in the header:** used for the age check | **When the payment happened:** a separate fact that `t` does not give you |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Accept or reject at verification?  
> Tolerance is 300 seconds and your clock reads `1798765900`. Decide each case.
>
> - **A.** Valid signature, `t = 1798765890`, for a payment you already credited.
> - **B.** `t = 1798765890`, but someone changed `5000` to `50000` and kept the old signature.
> - **C.** Valid signature, `t = 1798765432`.
> - **D.** No signature, sent by a properly logged-in user of your app.

> [!check]- Answer & Why
>
> - **A: accept.** It is 10 seconds old and authentic. Verification cannot know you credited it, so later logic must.
> - **B: reject.** The bytes changed, so the recomputed HMAC no longer matches.
> - **C: reject.** $1798765900 - 1798765432 = 468$ seconds, which exceeds 300.
> - **D: reject.** A user login proves who the *user* is. It does not make them the payment provider.

> [!question] 2. Break this claim  
> A colleague says: "We check the signature and a 5-minute window, so an event can never be credited twice." Their handler records nothing about what it has processed. Give a sequence of events that credits twice, with no attacker.

> [!check]- Answer & Why
>
> 1. The provider delivers the webhook.
> 2. Your handler credits the wallet and commits.
> 3. Your success response is lost.
> 4. The provider, seeing an unknown outcome, sends it again with a fresh `t` and signature.
> 5. Both checks pass, and the wallet is credited again.
>
> The claim confuses *authentic* with *new*. Stopping the second credit needs something your database remembers, such as the unique business reference on the posting. The next unit builds out this receiving side.

> [!question] 3. Diagnose the bug  
> Every genuine webhook is rejected. The handler verifies `json.dumps(request.json).encode()`. A teammate suggests removing the spaces from that output. What do you do instead, and why?

> [!check]- Answer & Why  
> Verify `request.raw_body` (or your framework's equivalent), then parse it. Removing spaces might work for one payload, but key order or character formatting can still differ. You would be guessing at the original bytes when you can simply keep them.

### Retention Anchors

- **Door before ledger:** a balanced entry can still record a payment that never happened.
- **User identity** comes from the login. **Provider identity** comes from the signature.
- **Raw bytes first,** parse second.
- **Signature first,** then trust `t`.
- **Authentic ≠ new ≠ in order ≠ still true.**
- **Window ≠ single use:** it shortens replay exposure but does not remove duplicates.
- **Fingerprint** has no key. **HMAC** has a secret key.
