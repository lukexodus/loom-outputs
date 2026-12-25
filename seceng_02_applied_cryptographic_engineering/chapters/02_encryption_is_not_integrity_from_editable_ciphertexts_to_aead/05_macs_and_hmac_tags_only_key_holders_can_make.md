## MACs and HMAC: Tags Only Key Holders Can Make

### Advance Organizer

**Where you are:** Chapter 2, *Encryption Is Not Integrity*. You have edited ciphertexts without knowing the key, so you know that hiding bytes does not stop someone changing them.

**What you bring:**

- **Real keys** (ch01.it03) are unpredictable bytes from a cryptographically secure random generator.
- **Hashes** (ch02.it04) are fixed-size fingerprints that *anyone* can compute, because no key is involved.

**The problem:** your server receives some bytes. Before acting on them, it must decide two things: did someone holding our secret make these bytes, and are they unchanged?

Code here uses Python 3's standard library. The symbol `‖` means "joined end to end".

---

> [!question] Entry Prediction  
> A payment provider sends your server a webhook. You and the provider share a random 32-byte `SECRET`. This handler is in production:
>
> 
>
```python
def handle_webhook(headers, raw_body):
    expected = hashlib.sha256(SECRET + raw_body).hexdigest()
    if headers.get("X-Tag") != expected:
        return 401
    pay(parse_form(raw_body))   # e.g. b"amount=10&to=alice"
    return 200
```
>
> An attacker sees one real body and its `X-Tag`, but never sees `SECRET`. Can they make a **different** body that passes?
>
> - **A.** No. Preimage resistance hides the secret, so no other tag can be made.
> - **B.** Only by guessing the 256-bit secret.
> - **C.** Yes, for certain longer bodies, without ever learning the secret.

> [!check]- Answer & Why  
> **C.** A is right that the secret stays hidden, but wrong about what follows: the attacker does not need it. B assumes that forging requires the key. The next section shows that SHA-256 lets anyone who holds a digest **keep hashing from where it stopped**.

---

### Concrete-to-Abstract Model

#### Four ways to check a webhook

| What the receiver checks | Can an outsider forge a message? | Why |
| --- | --- | --- |
| Nothing, "it came over HTTPS" | Yes | Anyone can open their own HTTPS connection to your URL |
| `SHA-256(body)` | Yes | Anyone can change the body and recompute the hash |
| `SHA-256(key ‖ body)` | Yes, by extending the body | The digest reveals where hashing stopped |
| `HMAC-SHA-256(key, body)` | No known practical way without the key | The key wraps the hashing in two layers |

The first row matters. HTTPS protects the bytes while they travel through one encrypted pipe. It does not tell your application that the *sender at the other end* is your payment provider.

#### Inside SHA-256: a running value

SHA-256 does not process its input all at once:

1. It adds **padding**, which is filler that makes the total length a multiple of 64 bytes.
2. It starts with a fixed, public 32-byte **running value**.
3. It mixes in one 64-byte block at a time, and each step produces a new running value.
4. The digest it outputs **is the last running value**, with nothing hidden.

This padding is different from PKCS#7. It is the byte `0x80`, then zero bytes, then 8 bytes holding the original length in bits. The padding depends only on the **length** of the input, not on its contents.

So a published `SHA-256(key ‖ body)` is a save point. Anyone can load it and continue. This is **length extension**.

```mermaid
flowchart LR
    S["Public start value"] --> M1["Mix"]
    B1["Block 1: key, body, padding"] --> M1
    M1 --> T["Running value = published tag"]
    T --> M2["Mix (attacker runs this)"]
    B2["Block 2: extra bytes, new padding"] --> M2
    M2 --> F["Valid tag for the longer body"]
```

#### Worked forgery, byte by byte

The key is 32 bytes and unknown. The body `amount=10&to=alice` is 18 bytes and known.

| Step | Attacker action | Why it works |
| --- | --- | --- |
| 1 | Compute the hashed length: $32 + 18 = 50$ bytes, which is $400$ bits | Only the key's *length* is needed |
| 2 | Rebuild the padding: `0x80`, then 5 zero bytes, then `400` written in 8 bytes (14 bytes in all) | $50 + 14 = 64$, exactly one block |
| 3 | Form the new body: `amount=10&to=alice ‖ padding ‖ &to=mallory` | The server will put the key in front, recreating block 1 exactly |
| 4 | Load the old tag as the running value, then mix in `&to=mallory` plus padding for the new total of 75 bytes | After block 1, the server's running value **equals** the old tag |
| 5 | Send the new body with the new tag | The server computes the same digest and accepts it |

If the form parser keeps the **last** value of a repeated field (parsers differ), the money goes to Mallory. The odd padding bytes simply sit inside the first, ignored `to` value.

If the attacker does not know the key length, they try 16, 17, 18 and so on. Each guess costs one request.

SHA-256 has not been broken here. No preimage or collision was found. The design relied on a promise that a hash never made.

#### The abstraction: a MAC

A **message authentication code (MAC)** takes a secret key and a message and produces a short, fixed-size **tag**.

- **Make a tag:** `tag = MAC(key, message)`
- **Verify a tag:** recompute it from the received message and your key, then accept only if it matches the received tag.

```mermaid
flowchart LR
    K["Shared secret key"] --> S["Sender computes tag"]
    K --> V["Receiver recomputes tag"]
    S -- "message in the clear, plus tag" --> V
    V -- "match" --> OK["Act on message"]
    V -- "mismatch" --> NO["Reject"]
```

> **Invariant:** without the key, an attacker cannot produce a tag that verifies for any **new** message, even after seeing many real message and tag pairs, or choosing which messages get tagged.

A new message with an accepted tag, made without the key, is called a **forgery**. `SHA-256(key ‖ message)` fails this invariant.

#### HMAC: the standard way to build a MAC from a hash

**HMAC** is a published construction that turns a hash such as SHA-256 into a MAC. It hashes twice:

$$
\text{HMAC}(K, m) = H\big((K' \oplus \text{opad}) \,\Vert\, H((K' \oplus \text{ipad}) \,\Vert\, m)\big)
$$

- $H$ is SHA-256.
- $K'$ is the key filled out with zero bytes to 64 bytes. A key longer than 64 bytes is hashed first.
- $\text{ipad}$ is the byte `0x36` repeated 64 times, and $\text{opad}$ is `0x5c` repeated 64 times. They give the inner and outer hashes different starting blocks.

```mermaid
flowchart TB
    IK["Key XOR ipad"] --> IH["Inner SHA-256"]
    MSG["Message"] --> IH
    IH --> D["Inner digest (never sent)"]
    OK["Key XOR opad"] --> OH["Outer SHA-256"]
    D --> OH
    OH --> TAG["Tag (sent)"]
```

You wrote byte-by-byte functions in ch00.it03. HMAC needs only that skill plus a hash:

```python
def xor_each(data: bytes, b: int) -> bytes:
    out = bytearray()
    for i in range(len(data)):
        out.append(data[i] ^ b)
    return bytes(out)

def hmac_by_hand(key: bytes, message: bytes) -> bytes:   # study only
    if len(key) > 64:
        key = hashlib.sha256(key).digest()
    key = key + bytes(64 - len(key))                     # zero-fill to 64
    inner = hashlib.sha256(xor_each(key, 0x36) + message).digest()
    return hashlib.sha256(xor_each(key, 0x5c) + inner).digest()
```

**Why extension fails:** the attacker sees only the *outer* result. The inner digest is hidden, so they cannot continue the message hashing. They can extend the outer hash, but the verifier never hashes an extended outer input. It always uses one key block followed by exactly one 32-byte inner digest.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked: production tag and verify

**Goal:** replace the broken handler.

```python
import hashlib, hmac, secrets

class BadTag(Exception):
    pass

def new_key() -> bytes:
    return secrets.token_bytes(32)                          # 1

def make_tag(key: bytes, message: bytes) -> bytes:
    if len(key) < 32:                                       # 2
        raise ValueError("MAC key missing or too short")
    return hmac.new(key, message, hashlib.sha256).digest()  # 3

def verify_tag(key: bytes, message: bytes, received: bytes) -> None:
    expected = make_tag(key, message)                       # 4
    if not hmac.compare_digest(expected, received):         # 5
        raise BadTag("invalid tag")

def handle_webhook(headers, raw_body: bytes, key: bytes):
    try:
        received = bytes.fromhex(headers.get("X-Tag", ""))  # 6
        verify_tag(key, raw_body, received)                 # 7
    except (ValueError, BadTag):
        return 401
    pay(parse_form(raw_body))                               # 8
    return 200
```

| Line | Reason |
| --- | --- |
| 1 | A MAC key is random bytes, not a password or a word. Generate it once, then store and share it as a secret. |
| 2 | An empty configuration value must stop the program, not silently become an empty key. |
| 3 | The library implements HMAC. The output is 32 bytes. |
| 4 | Verification is recomputation. There is nothing to "decrypt" out of a tag. |
| 5 | Use the library's tag-comparison function, not `==`. Treat this as a fixed rule for now; the next unit shows why. |
| 6 | A missing header yields an empty tag, which fails. Malformed hexadecimal raises an error. |
| 7 | Verify the **raw bytes** that arrived. Parsing and rebuilding them can change spacing or field order. |
| 8 | Parse and act only after verification succeeds: fail closed. |

The sender must apply `make_tag` to the exact body it transmits and put `tag.hex()` in `X-Tag`. Real providers often call this header a "signature", and each defines its own format, so follow theirs.

#### Faded: tag a two-field job

> [!question] Fill the blanks  
> A queue carries `user_id` and `action` as separate byte strings. Protect both, using `make_tag` from above. Recall concatenation ambiguity. `n.to_bytes(4, "big")` writes `n` as 4 bytes, largest part first.
>
> 
>
```python
def encode(user_id: bytes, action: bytes) -> bytes:
    return ______ + user_id + ______ + action

def tag_job(key, user_id, action):
    return ______

def check_job(key, user_id, action, received):
    verify_tag(key, ______, received)
```

> [!check]- Answer & Why
>
> 
>
```python
def encode(user_id: bytes, action: bytes) -> bytes:
    return (len(user_id).to_bytes(4, "big") + user_id
            + len(action).to_bytes(4, "big") + action)

def tag_job(key, user_id, action):
    return make_tag(key, encode(user_id, action))

def check_job(key, user_id, action, received):
    verify_tag(key, encode(user_id, action), received)
```
>
> HMAC protects the **bytes** you give it, not your idea of where the fields begin. Without lengths, `b"ab" + b"c"` and `b"a" + b"bc"` are the same message with the same tag. With exactly two fields, prefixing only the first would be enough, but prefixing every field stays safe when someone adds a third.

#### Misconception repair

**"`SHA-256(key ‖ message)` is as safe as HMAC."** It is not. Both use SHA-256 and a secret, but only HMAC stops the output from being continued. Do not invent another arrangement either; use HMAC.

**"My key is 256 bits, so the check is secure."** Key length limits *guessing*. The forgery above never guesses the key. A long key inside a flawed construction is still forgeable.

**"A MAC tag also keeps the message secret."** It does not. This is what travels:

```text
body:   amount=10&to=alice          <- fully readable
X-Tag:  <64 hexadecimal characters>  <- a check value beside it
```

A MAC gives integrity and authenticity, not confidentiality. The same key and message also give the same tag every time, so an observer can notice repeats.

**"It's encrypted, so nobody could have changed it."** You have already disproved this by flipping bits in ciphertext. Encryption alone does not report edits.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain to a teammate why `SHA-256(key ‖ message)` can be extended but HMAC-SHA-256 cannot.

> [!check]- Answer & Why  
> A SHA-256 digest is the final running value, so anyone holding it can continue hashing. With `key ‖ message`, continuing produces the correct digest for `key ‖ message ‖ padding ‖ extra`, which needs only the total length and never the key itself. HMAC publishes the result of an outer hash over a key block and a hidden inner digest. Continuing that outer value does not produce anything the verifier would compute, and the inner value is never exposed.

> [!question] 2. Audit and repair a new system  
> A file server accepts download links:
>
> 
>
```python
def check_link(key, user: str, file: str, expires: str, tag_hex: str):
    data = key + (expires + user + file).encode()
    return hashlib.sha256(data).hexdigest() == tag_hex
```
>
> List the flaws and write a replacement. `time.time()` gives the current time in seconds. Also state what your fix still does **not** prevent.

> [!check]- Answer & Why  
> **Flaws:**
>
> 1. `SHA-256(key ‖ data)` is extendable. `file` comes last, so an attacker can append bytes to the file name and compute a passing tag. Whether the file server then opens something useful depends on how it reads names, but the check has already failed.
> 2. The fields are ambiguous. User `42` with file `report.pdf` produces the same bytes as user `4` with file `2report.pdf`.
> 3. `==` breaks the tag-comparison rule.
> 4. The expiry is tagged but never enforced.
>
> 
>
```python
def link_bytes(user: str, file: str, expires: str) -> bytes:
    out = b""
    for field in (user, file, expires):
        raw = field.encode()
        out += len(raw).to_bytes(4, "big") + raw
    return out

def check_link(key, user, file, expires, tag_hex) -> None:
    received = bytes.fromhex(tag_hex)       # ValueError if malformed
    verify_tag(key, link_bytes(user, file, expires), received)
    if time.time() > int(expires):
        raise BadTag("link expired")
```
>
> The link creator must use the same `link_bytes`. The caller must treat any raised error as a rejection.
>
> **Still not prevented:** anyone who copies a valid link can reuse it until it expires. A tag says nothing about who is presenting it or how often. The file name and user are also still readable. Finally, every holder of the key can create links, so a tag cannot prove to an outsider *which* holder made one.

---

### Retention Anchors

**Core primitives**

- **MAC:** secret key plus message gives a tag.
- **HMAC-SHA-256:** the standard two-layer MAC built from SHA-256, with a random 32-byte key and a 32-byte tag.
- **Verification:** recompute over the received bytes, compare with `hmac.compare_digest`, and reject on any failure.

**Causal edges**

- A hash has no key → anyone can recompute it → a bare hash cannot authenticate.
- A SHA-256 digest is its running value → hashing can resume → `key ‖ message` can be extended.
- HMAC hides the inner digest under an outer keyed hash → the message hashing cannot be resumed.

**Boundary conditions**

- A MAC does not hide the message.
- A MAC does not stop a real message and tag from being sent again.
- A MAC does not separate your fields; encode them unambiguously first.
- A MAC does not protect against anyone who has the key.
- Length extension applies to SHA-256 and SHA-512. SHA-3, SHA-384 and SHA-512/256 resist it, but use a standard MAC such as HMAC rather than relying on that in a homemade design.
