## Using Ed25519 Correctly

### Advance Organizer

**Where you are.** You already know *when* a signature is needed: the receiver must check who made a message without gaining the power to make one. This unit covers *how* to make that check with **Ed25519**, a standard digital signature algorithm.

**Two refreshers.**

- **Failing closed:** if a security check does not clearly succeed, the protected action does not happen.
- **Signatures:** the private key signs, the public key verifies, and holding the public key does not let you sign.

**The problem solved.** A service must reject forged or altered messages. The algorithm can be sound and the code around it can still let them through.

**Defaults used here.** Code is Python with the `cryptography` package (version 40 or later). The receiver already holds the sender's correct public key in its own configuration.

> [!question] Entry Prediction  
> A service signs the bytes `b"pay 100"` twice with the same Ed25519 private key, passing in nothing but the message. It then signs a 5 MB file.
>
> 1. Are the first two signatures identical or different?
> 2. Is the file's signature longer than the others?

> [!check]- Answer & Why
>
> 1. **Identical.** Ed25519 computes everything it needs from the private key and the message. The same inputs give the same output.
> 2. **No.** Every Ed25519 signature is 64 bytes. It is a fixed-size proof about the message, not a copy of it.

### Concrete-to-Abstract Model

#### A broken handler

A warehouse service releases shipments when the order service tells it to.

```python
def handle(raw_body: bytes, signature: bytes) -> None:
    try:
        public_key.verify(signature, raw_body)
    except Exception:
        log.warning("signature check failed")
    release_shipment(raw_body)   # runs even after a failed check
```

The cryptography works: `verify` detects the forgery and raises an error. The handler catches the error, writes a log line, and ships anyway. This is **fail-open** code, the opposite of failing closed.

#### The contract

A **contract** here means what you hand a function and what you get back.

| Operation | You provide | On success | On failure |
| --- | --- | --- | --- |
| Generate | nothing | a new private key | an error |
| Sign | private key, message bytes | a 64-byte signature | an error |
| Verify | public key, signature, message bytes | returns `None` (nothing) | raises `InvalidSignature` |

`verify` does **not** return `True` or `False`. Silence means success, and an exception means rejection.

| Item | Raw size | As Base64 text | Who holds it |
| --- | --- | --- | --- |
| Private key | 32 bytes | 44 characters | signer only |
| Public key | 32 bytes | 44 characters | any verifier |
| Signature | 64 bytes | 88 characters | travels with the message |

#### The flow

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 310" role="img" aria-label="Ed25519 sign and verify flow (svg_diagram)" font-family="sans-serif" font-size="13">  
 <title>Ed25519 sign and verify flow (svg_diagram)</title>  
 <rect x="0" y="0" width="720" height="310" fill="`#ffffff`" />  
 <text x="360" y="24" text-anchor="middle" font-weight="bold" fill="`#111111`">Ed25519 sign and verify (svg_diagram)</text>  
 <rect x="10" y="50" width="200" height="150" rx="8" fill="`#e8f0fe`" stroke="`#222222`" />  
 <text x="110" y="75" text-anchor="middle" font-weight="bold" fill="`#111111`">Sender</text>  
 <text x="110" y="105" text-anchor="middle" fill="`#111111`">private key: 32 bytes</text>  
 <text x="110" y="140" text-anchor="middle" fill="`#111111`">sign(message)</text>  
 <text x="110" y="162" text-anchor="middle" fill="`#111111`">makes the signature</text>  
 <rect x="510" y="50" width="200" height="150" rx="8" fill="`#e6f4ea`" stroke="`#222222`" />  
 <text x="610" y="75" text-anchor="middle" font-weight="bold" fill="`#111111`">Receiver</text>  
 <text x="610" y="105" text-anchor="middle" fill="`#111111`">public key: 32 bytes</text>  
 <text x="610" y="140" text-anchor="middle" fill="`#111111`">verify(signature, message)</text>  
 <text x="610" y="162" text-anchor="middle" fill="`#111111`">cannot sign</text>  
 <line x1="210" y1="100" x2="508" y2="100" stroke="`#222222`" stroke-width="2" marker-end="url(#ah)" />  
 <text x="360" y="90" text-anchor="middle" fill="`#111111`">message (signing does not hide it)</text>  
 <line x1="210" y1="160" x2="508" y2="160" stroke="`#222222`" stroke-width="2" marker-end="url(#ah)" />  
 <text x="360" y="150" text-anchor="middle" fill="`#111111`">signature: 64 bytes</text>  
 <line x1="585" y1="200" x2="490" y2="238" stroke="`#222222`" stroke-width="2" marker-end="url(#ah)" />  
 <line x1="635" y1="200" x2="645" y2="238" stroke="`#222222`" stroke-width="2" marker-end="url(#ah)" />  
 <rect x="420" y="240" width="140" height="52" rx="8" fill="`#e6f4ea`" stroke="`#222222`" />  
 <text x="490" y="262" text-anchor="middle" fill="`#111111`">returns None</text>  
 <text x="490" y="280" text-anchor="middle" fill="`#111111`">so act</text>  
 <rect x="575" y="240" width="140" height="52" rx="8" fill="`#fce8e6`" stroke="`#222222`" />  
 <text x="645" y="262" text-anchor="middle" fill="`#111111`">raises error</text>  
 <text x="645" y="280" text-anchor="middle" fill="`#111111`">so stop</text>  
</svg>

#### Why you supply no per-signature random value

Inside every signature, the algorithm needs a **one-time secret number**, called $r$. It works like a mask over the private key. Part of the signature is, in simplified form:

$$
s = r + k \times a
$$

- $a$ is the secret number taken from your private key.
- $k$ is a number anyone can calculate from the public information, including the message.
- $s$ is sent inside the signature.

Suppose $r$ were reused for two different messages. With toy numbers, an observer sees:

| Message | Public $k$ | Sent $s$ |
| --- | --- | --- |
| first | 3 | 57 |
| second | 8 | 92 |

Subtracting one equation from the other cancels the mask: $92 - 57 = (8 - 3) \times a$, so $35 = 5a$ and $a = 7$. The secret is gone. Real Ed25519 uses very large numbers and remainder arithmetic, but the same cancellation applies.

This is the lesson of **two messages, one AES-GCM nonce** again: a value meant to be used once was used twice. The damage differs. Here the signing key itself is exposed, so the attacker can sign anything.

#### How Ed25519 removes that risk

Ed25519 does not ask you for $r$. It computes it:

$$
r = \text{hash}(\text{secret bytes from the private key} \,\|\, \text{message})
$$

Here $\|$ means "joined end to end".

- **Different message:** the hash output differs, so $r$ differs (a repeat is negligibly unlikely).
- **Same message:** $r$ repeats, but so does the whole signature. There is no second, different equation to subtract.
- **Outsider:** cannot compute $r$ without the secret bytes.

This is **deterministic signing**: the same key and message always give the same signature.

|  | AES-GCM encryption | Ed25519 signing |
| --- | --- | --- |
| One-time value | nonce, public | $r$, secret |
| Who produces it | your system | the algorithm |
| Your duty | never repeat it under one key | none per signature |

Randomness is still required **once**, when generating the private key. A predictable private key breaks everything.

**Invariant:** act on message bytes only after `verify` has accepted a signature over those exact bytes.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Requirement:** the warehouse must confirm that release orders came from the order service. A compromised warehouse must not be able to create orders.

| Step | Decision | Why |
| --- | --- | --- |
| 1 | Use Ed25519, not HMAC | HMAC would give the warehouse the key that creates tags. |
| 2 | Generate the key with the library, once | It uses a secure random generator. |
| 3 | Give the warehouse only the public key | It can check but cannot sign. |
| 4 | Sign and verify the raw body bytes | Parsing and rewriting could change the bytes. |
| 5 | Let failure stop the handler | No code path may reach the shipment after a rejection. |

```python
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import (
    Ed25519PrivateKey,
    Ed25519PublicKey,
)

# Sender, once. Keep private_key in protected secret storage.
private_key = Ed25519PrivateKey.generate()
public_bytes = private_key.public_key().public_bytes_raw()    # 32 bytes

# Sender, for each message
raw_body = b'{"order":"A-1042","action":"release"}'
signature = private_key.sign(raw_body)                        # 64 bytes

# Receiver: public_bytes comes from its own configuration
public_key = Ed25519PublicKey.from_public_bytes(public_bytes)

def handle(raw_body: bytes, signature: bytes) -> None:
    try:
        public_key.verify(signature, raw_body)    # signature FIRST
    except InvalidSignature:
        raise PermissionError("bad signature")    # leaves the function
    release_shipment(raw_body)                    # only after success
```

The `try` block only renames the error. Calling `public_key.verify(...)` with no `try` also fails closed, because the exception leaves the function by itself.

A valid signature does not show that a message is **new**. A captured message and its signature still verify later, so keep the authenticated timestamp window and atomic message-ID deduplication. The timestamp and ID must be covered by the signature, using unambiguous framing.

#### Faded practice

> [!question] Fill blanks 1–3  
> A refund service receives the signature as Base64 text.
>
> 
>
```python
def handle(raw_body: bytes, signature_b64: str) -> None:
    signature = base64.b64decode(signature_b64, validate=True)
    try:
        public_key.______(______, ______)   # blanks 1 and 2
    except InvalidSignature:
        ______                              # blank 3
    apply_refund(raw_body)
```
>
> Blank 2 covers both arguments. Also say what happens if the Base64 text is malformed.

> [!check]- Answer & Why
>
> - **Blank 1:** `verify`.
> - **Blank 2:** `signature, raw_body`, in that order. Swapping them makes valid messages fail.
> - **Blank 3:** `raise PermissionError("bad signature")`. A log line or `pass` would fall through to the refund.
>
> Malformed Base64 makes `b64decode` raise an error before verification. The function exits and no refund happens, so it still fails closed.

#### Misconception 1: "Verification decrypts the signature to recover the message"

Look at the call: the message is an **input** to `verify`, and the output is `None`. Nothing is recovered.

Size shows the same thing. A 64-byte signature has $2^{512}$ possible values, while 1,024-byte messages have $2^{8192}$ possible values. A signature cannot hold enough information to give back any such message.

Think of `verify` as a yes-or-no question: "Do this public key, this signature and these bytes fit together?"

#### Misconception 2: "A signed message is also secret"

`sign` returns only the signature. It leaves the message exactly as it was:

```plaintext
body:      {"order":"A-1042","action":"release"}    <- readable
signature: 64 bytes of binary data                  <- hides nothing
```

HTTPS can encrypt both while they travel through its pipe. That secrecy comes from HTTPS, not from Ed25519, and ends where the pipe ends. If stored or queued messages must stay secret, add encryption such as an AEAD.

### Exit Check (Production & Transfer)

> [!question] Explain, then audit  
> **A. Explain.** Why does AES-GCM make your system manage a nonce, while `sign` takes no random value at all?
>
> **B. Apply.** Kiosk devices install update packages from a vendor. A stolen kiosk must not be able to create updates, and package contents must stay confidential. A teammate writes:
>
> 
>
```python
def is_authentic(package: bytes, signature: bytes) -> bool:
    try:
        public_key.verify(signature, package)
    except InvalidSignature:
        return False
    return True

def install(package: bytes, signature: bytes) -> None:
    is_authentic(package, signature)
    flash(package)
```
>
> The teammate says: "Ed25519 also keeps the package private."  
> Find the bug, rewrite `install`, write the vendor's signing line from memory, and answer the privacy claim.

> [!check]- Answer & Why  
> **A.** AES-GCM takes the nonce as an input, so your system must guarantee it never repeats under a key. Ed25519 computes its one-time secret number inside `sign`, from secret key bytes and the message. Different messages get different numbers without any counter or random draw.
>
> **B. Bug:** the result of `is_authentic` is ignored. It turns the exception into `False`, nobody reads the `False`, and a forged package gets installed.
>
> 
>
```python
def install(package: bytes, signature: bytes) -> None:
    public_key.verify(signature, package)   # raises on failure
    flash(package)
```
>
> Writing `if not is_authentic(...): raise ...` also works, but every caller must remember it. The direct call fails closed by default.
>
> **Vendor:** `signature = private_key.sign(package)`
>
> **Privacy claim:** false. Signing hides nothing, so the package needs separate encryption. A thief who extracts a kiosk's decryption key may be able to read packages, but still cannot sign one, because the kiosk holds only the Ed25519 public key.

### Retention Anchors

**Core primitives**

- `Ed25519PrivateKey.generate()`
- `signature = private_key.sign(message)`
- `public_key.verify(signature, message)`: returns nothing or raises
- Sizes: **32-byte** keys, **64-byte** signature

**Causal edges**

- Verifier holds only the public key → it can check but not forge.
- One-time number derived from secret bytes and message → no per-signature randomness from you.
- Same key and message → same signature.
- Ignored or swallowed verification failure → forged messages are accepted.

**Boundary conditions**

- A signature gives **no secrecy**.
- A valid signature gives **no freshness**: replays verify too.
- A verifier cannot check *how* a signer produced a signature, so deduplicate on an authenticated message ID, not on signature bytes.
- Correct key sizes do not save a stolen private key or a handler that fails open.
