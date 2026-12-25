## Composing Cipher and MAC: Order Matters

### Advance Organizer

**Where you are.** In Chapter 2 you have seen that a cipher hides bytes but does not stop anyone editing them (the unauthenticated CBC snippet). You have also met HMAC, which detects edits. This unit joins the two.

**The problem.** A **blob** is the bundle of bytes you store or send as one unit: a cookie, a database field, a queue message. You need its contents to stay secret, and you need your code to refuse any blob that someone else made or changed. Having both a cipher and a MAC is not enough. You must decide:

1. In what **order** to apply them.
2. Which **bytes** the MAC covers.
3. Which **keys** each one uses.
4. What the receiver does **first**.

**Two refreshers.**

- **Padding oracle:** if a receiver reveals, by its error or its timing, whether decrypted padding was valid, an attacker can recover plaintext byte by byte without the key.
- **Constant-time comparison:** an early-exit tag comparison leaks through timing how many leading bytes matched, so tags are compared in constant time.

**Defaults used here.** AES-CBC with PKCS#7 padding, HMAC-SHA-256, 32-byte keys, and Python. `cbc_encrypt` and `cbc_decrypt` stand for a vetted library's AES-CBC with padding. They are not part of Python's standard library.

> [!question] Entry Prediction  
> This code is in production. It uses a random IV, HMAC, constant-time comparison, and checks the tag before decrypting.
>
> 
>
```python
# BROKEN
def protect(k, plaintext):
    iv = secrets.token_bytes(16)
    ct = cbc_encrypt(k, iv, plaintext)
    tag = hmac.new(k, ct, hashlib.sha256).digest()
    return iv + ct + tag

def open_token(k, blob):
    iv, ct, tag = blob[:16], blob[16:-32], blob[-32:]
    expected = hmac.new(k, ct, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):
        raise ValueError("rejected")
    return cbc_decrypt(k, iv, ct)
```
>
> The plaintext is `amount=00100;to=alice`. An attacker holds one valid blob, knows this layout, and has no key. They XOR `blob[7]` with `0x09`. What happens?
>
> A. The tag check rejects the blob.  
> B. The blob is accepted, but a block of plaintext turns to garbage.  
> C. The blob is accepted and reads `amount=90100;to=alice`.

> [!check]- Answer & Why  
> **C.** `blob[7]` is byte 7 of the IV. The tag is computed over `ct` only, so the tag check never sees the change. CBC then XORs the IV into the first plaintext block, turning `'0'` (`0x30`) into `'9'` (`0x39`). The IV is not decrypted by the block cipher, so no other block is damaged.

### Concrete-to-Abstract Model

#### Concrete: trace the forgery

To **forge** means to produce a new or altered blob that the receiver accepts. In CBC, the first plaintext block is:

$$
P_1 = D_K(C_1) \oplus IV
$$

Here $D_K(C_1)$ is the block cipher's decryption of the first ciphertext block. Suppose byte 7 of the IV happens to be `0x5c`.

| Byte 7 of each value | Original | Forged |
| --- | --- | --- |
| IV | `5c` | `5c ⊕ 09 = 55` |
| $D_K(C_1)$ (untouched) | `6c` | `6c` |
| Plaintext $= D_K(C_1) \oplus IV$ | `30` = `'0'` | `39` = `'9'` |
| Bytes fed to HMAC (`ct`) | `ct` | `ct`, identical |
| Tag check | passes | **passes** |

The MAC did its job perfectly on the bytes it was given. It was not given all the bytes that decide the result.

#### Representational: the three orderings

Let $P$ be plaintext and $C$ ciphertext. There are three ways to combine encryption and a MAC.

```mermaid
flowchart TB
  subgraph EAM["1. Encrypt-and-MAC"]
    direction LR
    P1["P"] --> E1["encrypt"] --> C1["send IV, C"]
    P1 --> M1["MAC"] --> T1["send tag of P"]
  end
  subgraph MTE["2. MAC-then-encrypt"]
    direction LR
    P2["P"] --> M2["MAC"] --> J2["P ‖ tag"]
    P2 --> J2
    J2 --> E2["encrypt"] --> C2["send IV, C"]
  end
  subgraph ETM["3. Encrypt-then-MAC"]
    direction LR
    P3["P"] --> E3["encrypt"] --> J3["header ‖ IV ‖ C"] --> M3["MAC"] --> T3["send header, IV, C, tag"]
  end
```

The **header** is a few readable bytes at the front that tell the receiver how to interpret the rest, such as the format version.

The order of sending decides what the receiver must do before it can check anything:

```mermaid
flowchart TB
  subgraph LATE["Encrypt-and-MAC or MAC-then-encrypt receiver"]
    direction LR
    A1["untrusted bytes"] --> D1["decrypt"] --> U1["strip padding"] --> V1["check tag"] --> X1["use"]
  end
  subgraph EARLY["Encrypt-then-MAC receiver"]
    direction LR
    A2["untrusted bytes"] --> V2{"tag valid?"}
    V2 -- "no" --> R2["reject, one error"]
    V2 -- "yes" --> D2["decrypt and strip padding"] --> X2["use"]
  end
```

#### Hazard 1: MAC-then-encrypt

```python
# BROKEN
def open_mte(k_enc, k_mac, blob):
    iv, ct = blob[:16], blob[16:]
    data = cbc_decrypt(k_enc, iv, ct)        # may raise PaddingError
    message, tag = data[:-32], data[-32:]
    expected = hmac.new(k_mac, message, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):
        raise BadTag()
    return message
```

The tag is locked inside the ciphertext, so the receiver **must** decrypt and remove padding on bytes nobody has checked. `PaddingError` versus `BadTag` is a padding oracle. Giving both the same message helps, but a padding failure still skips the HMAC and returns sooner.

MAC-then-encrypt can be implemented safely in particular designs, but only if every failure looks and times the same. TLS used it with CBC, and the 2013 Lucky Thirteen attack exploited small timing differences there. A 2014 extension (RFC 7366) added encrypt-then-MAC to TLS.

#### Hazard 2: encrypt-and-MAC

It shares the problem above, because the tag describes the plaintext and so decryption comes first. It adds a second one. HMAC is deterministic: the same key and input always give the same tag.

Play the indistinguishability game. The chosen-plaintext attacker first gets `yes` protected and records its tag. Then they submit `yes` and `no`, and receive one of them protected. If the tag matches the recorded one, it was `yes`. The random IV randomized the ciphertext, but the tag gave the answer away.

#### Abstract: the invariant

|  | Encrypt-and-MAC | MAC-then-encrypt | Encrypt-then-MAC |
| --- | --- | --- | --- |
| MAC covers | plaintext | plaintext | bytes actually sent |
| Decrypts unchecked bytes? | yes | yes | **no** |
| Tag reveals repeated plaintext? | yes | no | no |
| Verdict | avoid | fragile | **use** |

**Encrypt-then-MAC** means encrypt first, then compute the MAC over the header, IV, and ciphertext:

$$
C = \text{Enc}(K_{enc}, IV, P) \qquad T = \text{HMAC}(K_{mac},\; header \,\|\, IV \,\|\, C)
$$

**Verify before decrypt** means the receiver checks $T$ before any decryption, padding removal, or action based on the contents.

> **Invariant:** every byte that can influence what the receiver does is covered by the tag, and is not acted on until the tag has verified.

**Separate keys** means $K_{enc}$ and $K_{mac}$ are independent. Here, generate each with its own `secrets.token_bytes(32)` call. The security arguments for the composition assume independence. No practical attack is known from sharing one key between AES-CBC and HMAC-SHA-256 specifically, but sharing relies on an interaction that the design does not analyze, and a leak of that one key loses both secrecy and integrity.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: an encrypt-then-MAC opener

**Requirement:** protect a payment instruction stored on the client's side.

**Layout:**

| Field | header | IV | ciphertext | tag |
| --- | --- | --- | --- | --- |
| Bytes | 2 | 16 | 16, 32, 48, … | 32 |

```python
import hmac, hashlib, secrets

HEADER = bytes([0x01, 0x01])      # format version, algorithm identifier
IV_LEN, TAG_LEN, BLOCK = 16, 32, 16

class Rejected(Exception):
    pass

def protect(k_enc, k_mac, plaintext):
    iv = secrets.token_bytes(IV_LEN)                       # step 1
    ct = cbc_encrypt(k_enc, iv, plaintext)                 # step 2
    body = HEADER + iv + ct                                # step 3
    tag = hmac.new(k_mac, body, hashlib.sha256).digest()
    return body + tag

def open_envelope(k_enc, k_mac, blob):
    ct_len = len(blob) - len(HEADER) - IV_LEN - TAG_LEN    # step 4
    if ct_len < BLOCK or ct_len % BLOCK != 0:
        raise Rejected("rejected")

    body, tag = blob[:-TAG_LEN], blob[-TAG_LEN:]           # step 5
    expected = hmac.new(k_mac, body, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):             # step 6
        raise Rejected("rejected")

    if body[:len(HEADER)] != HEADER:                       # step 7
        raise Rejected("rejected")
    iv = body[len(HEADER):len(HEADER) + IV_LEN]
    ct = body[len(HEADER) + IV_LEN:]
    try:
        return cbc_decrypt(k_enc, iv, ct)                  # step 8
    except ValueError:
        raise Rejected("rejected") from None
```

| Step | Why it is there |
| --- | --- |
| 1 | A fresh random IV keeps equal plaintexts from producing equal ciphertexts. |
| 2 | Only the encryption key touches plaintext. |
| 3 | Fixed-length header and IV, with ciphertext last, give only one way to split the bytes. |
| 4 | Rejects impossible sizes. It uses only the length, which the attacker already knows. |
| 5 | `body` is **everything that arrived except the tag**, so no field can be forgotten. |
| 6 | Constant-time comparison. Nothing secret has been decrypted yet. |
| 7 | The header is interpreted only after it is proven unchanged. |
| 8 | All failures raise the same error. |

**Run the forgery again.** The IV now starts at offset 2, so the attacker XORs `blob[9]` with `0x09`. `body` changes, so `expected` changes, and the old tag no longer matches. The blob is rejected at step 6. Making a matching tag requires $K_{mac}$.

> [!question] Faded Step 1: fill the blanks
>
> 
>
```python
body, tag = blob[:____], blob[____:]
expected = hmac.new(____, ____, hashlib.sha256).digest()
if not ____________(tag, expected):
    raise Rejected("rejected")
plaintext = cbc_decrypt(____, body[2:18], body[18:])
```

> [!check]- Answer & Why
>
> 
>
```python
body, tag = blob[:-32], blob[-32:]
expected = hmac.new(k_mac, body, hashlib.sha256).digest()
if not hmac.compare_digest(tag, expected):
    raise Rejected("rejected")
plaintext = cbc_decrypt(k_enc, body[2:18], body[18:])
```
>
> The MAC input is `body`, so the header and IV are covered along with the ciphertext. The MAC uses `k_mac` and the cipher uses `k_enc`. Decryption comes after the check, and it reads its inputs from the same `body` that was verified.

> [!question] Faded Step 2: audit a variable-length field  
> A colleague adds a sender label, used later to decide where to route the payment:
>
> `length (1 byte) ‖ label ‖ IV (16) ‖ ct ‖ tag (32)`
>
> The tag is `HMAC(k_mac, label ‖ IV ‖ ct)`, which leaves out the length byte. It is verified before decryption.
>
> A valid blob has the label `payments-eu-primary1` (20 bytes) and a 32-byte `ct`. What happens if the attacker changes the length byte from 20 to 4?

> [!check]- Answer & Why  
> **The tag still verifies.** The receiver now splits the same bytes differently:
>
| Field | Parsed value |
| --- | --- |
| label | `paym` |
| IV | `ents-eu-primary1` (the other 16 label bytes) |
| ct | original IV ‖ original ct (48 bytes) |
>
> Joined together, `label ‖ IV ‖ ct` is byte-for-byte unchanged, so the HMAC is unchanged. Decryption yields one garbage block followed by the original plaintext with valid padding, and the label is now `paym`.
>
> **Fix:** compute the tag over everything before the tag, **including the length byte**. A length prefix removes concatenation ambiguity only if the MAC covers the prefix.

#### Misconception repair

| Claim | Why it fails |
| --- | --- |
| "Any mix of encryption and MAC is equally safe." | The same two primitives give three different behaviors. Two of them decrypt unchecked bytes, and one also reveals repeated plaintexts. |
| "The IV is random and public, so it need not be authenticated." | **Public** means it may be read. It does not mean it may be changed. In CBC the IV directly controls the first plaintext block. |
| "It's encrypted, so it can't be tampered with." | The unauthenticated CBC case and the trace above both change plaintext without any key. |
| "A longer key would have stopped this." | The forgery guessed no key at all. A $2^{256}$ search space does nothing for bytes the MAC never checks. |
| "It travels over HTTPS, so it's authentic." | HTTPS protects bytes in transit. Whoever holds the stored token can edit it **before** sending it, and HTTPS will carry the forgery faithfully. |

### Exit Check (Production & Transfer)

> [!question] Part A: causal explanation  
> Why does encrypt-then-MAC with verification first shut down a padding oracle for forged ciphertexts, when a MAC placed inside the ciphertext cannot?

> [!check]- Answer & Why  
> A padding oracle needs the receiver to run decryption and padding removal on bytes the attacker chose, then reveal something about the result. With encrypt-then-MAC, an altered blob fails the tag check, so the padding code never runs on it. A MAC inside the ciphertext can only be read after decryption, and the padding has to be handled to find it. The check arrives after the leak.

> [!question] Part B: audit and repair  
> A food-delivery app stores discount vouchers on the customer's phone and receives them back over HTTPS. Find every composition or verification flaw, describe one full bypass, and write the corrected opener.
>
> 
>
```python
def redeem(k, blob):
    version, iv, rest = blob[0], blob[1:17], blob[17:]
    if version == 0:                     # old vouchers had no tag
        return cbc_decrypt(k, iv, rest)
    ct, tag = rest[:-32], rest[-32:]
    voucher = cbc_decrypt(k, iv, ct)     # may raise PaddingError
    if tag != hmac.new(k, voucher, hashlib.sha256).digest():
        raise BadTag()
    return voucher
```

> [!check]- Answer & Why  
> **Flaws**
>
| Flaw | Consequence |
| --- | --- |
| An unchecked version byte decides whether to verify | The attacker can switch verification off. |
| MAC over plaintext (encrypt-and-MAC) | Identical vouchers share a tag. |
| Decrypts before verifying, with distinct errors | Padding oracle. |
| `!=` compares the tag | Timing leak. |
| One key for cipher and MAC | No independence between the two protections. |
>
> **Full bypass:** take a valid tagged voucher, set byte 0 to `0x00`, and cut off the last 32 bytes. The legacy path decrypts it with no check, and padding is still valid. Now edit the IV to change the first plaintext block. HTTPS does not help, because the customer controls the phone and is the potential attacker.
>
> **Repair:** use a new version number (`0x02`) and new independent keys, delete the untagged path, and reissue outstanding vouchers.
>
> 
>
```python
def redeem(k_enc, k_mac, blob):
    ct_len = len(blob) - 1 - 16 - 32
    if ct_len < 16 or ct_len % 16 != 0:
        raise Rejected("rejected")
    body, tag = blob[:-32], blob[-32:]
    expected = hmac.new(k_mac, body, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):
        raise Rejected("rejected")
    if body[0] != 2:
        raise Rejected("rejected")
    try:
        return cbc_decrypt(k_enc, body[1:17], body[17:])
    except ValueError:
        raise Rejected("rejected") from None
```
>
> Adding the version byte to the tag would not be enough on its own if a legacy path still skipped the check. **No unverified field may decide whether verification happens.**

### Retention Anchors

**Core primitives**

- **Encrypt-then-MAC:** encrypt, then tag `header ‖ IV ‖ ciphertext`.
- **Verify before decrypt:** length check, recompute tag, constant-time compare, and only then parse and decrypt.
- **Separate keys:** independent $K_{enc}$ and $K_{mac}$.
- **One rejection:** every failure looks the same to the sender.

**Causal edges**

- IV not covered → attacker edits the first CBC plaintext block and the tag still passes.
- Tag computed over plaintext → receiver must decrypt first → possible padding oracle.
- Deterministic tag over plaintext → repeated messages are visible.
- Length byte or other boundary not covered → same MAC input, different meaning.
- Unverified field selects a weaker path → verification is bypassed.

**Boundary conditions: what a valid tag does not give you**

- It shows that someone holding $K_{mac}$ made these bytes. It cannot say which holder, if several share the key.
- It does not stop an unchanged old blob from being sent again.
- It does not hide the plaintext's approximate length.
- It is worthless once $K_{mac}$ leaks.
- It says nothing about bytes outside its input, including values your code reads from elsewhere in the request.
