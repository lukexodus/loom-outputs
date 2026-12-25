## HKDF from First Principles: Extract, Then Expand

### Advance Organizer

**Goal.** Rebuild HKDF (the HMAC-based Key Derivation Function) on a blank page using only HMAC calls, and say what every input is for. A *key derivation function* turns secret starting bytes into the keys your program needs.

**Use it when** you have one hard-to-guess secret and need one or more keys of chosen lengths from it.

**What you need first:**

- **Byte functions (ch00.it03):** a function takes byte strings, works on them, and returns byte strings.
- **HMAC (ch02.it05):** `HMAC(key, message)` produces a tag only key holders can compute, and with SHA-256 the tag is 32 bytes.
- **One key for everything (ch04.it03):** reusing one key for two jobs lets trouble in one job spread to the other, so each job gets its own key.

**Your path:** we need HMAC first because HKDF is nothing but HMAC calls. Then you learn Extract (make one good key), Expand (make as many bytes as needed), and output length. After that come the limits.

**Notation.** `‖` means "glue end to end". `0x01` is a single byte with value 1. $\lceil x \rceil$ means "round up to the next whole number". This unit uses SHA-256 throughout.

> [!question] Entry Prediction  
> This service encrypts, then MACs. It needs two keys but its configuration holds only one secret.
>
> 
>
```python
secret  = load_master_secret()      # 32 random bytes
enc_key = secret[:32]
mac_key = secret[32:64]             # "the second half"
# ... encrypt with enc_key ...
tag = hmac.new(mac_key, iv + ciphertext, sha256).digest()
```
>
> What is `mac_key`? Does the program crash? What can an attacker do?

> [!check]- Answer & Why  
> `mac_key` is `b""`, an empty byte string. A 32-byte value has no second half past position 32, and Python returns an empty slice without an error. HMAC also accepts an empty key, so nothing crashes.
>
> Anyone can now compute a valid tag for any message. The "MAC" has become a fingerprint anyone can compute (ch02.it04), so authenticity is gone. Encryption still works, so a round-trip test passes.
>
> A tempting patch is `mac_key = sha256(enc_key)`. That fails too: whoever obtains `enc_key` can compute `mac_key`. We need to stretch one secret into 64 bytes where **seeing one 32-byte piece does not reveal the other**.

### Conceptual Why + Worked Example

#### The starting secret may have an awkward shape

Suppose the configuration stores the secret as text: 32 random bytes written as 64 hexadecimal characters.

```text
3f9a1c0e7b52d4a86e1f0c9b2a7d5e4481c6f30a9d2b7e5c14a8f6d0b3e9172c
```

As text, this is 64 bytes, but each byte can take only 16 values (`0`–`9`, `a`–`f`). Each byte therefore carries 4 bits of uncertainty, and $64 \times 4 = 256$ bits are spread thinly across 64 bytes. It is hard to guess, but it does not look like a random key.

HKDF handles this in two jobs:

1. **Extract:** condense the secret into one compact 32-byte key.
2. **Expand:** use that key to produce as many bytes as you need.

#### Step 1: Extract

Extract has two inputs.

- **Input keying material (IKM):** the secret bytes you start with. It must be hard to guess, though it may be unevenly shaped like the hex text above.
- **Salt:** a second byte string that need not be secret. Ideally it is 32 random bytes, generated once and saved.

The whole step is one HMAC call:

$$
\text{PRK} = \text{HMAC}(\text{key}=\text{salt},\ \text{message}=\text{IKM})
$$

**PRK** means *pseudorandom key*: 32 bytes that should look random to someone who does not know the IKM. This relies on the security of HMAC-SHA-256.

Note the order, which can feel backwards: the salt goes in HMAC's key slot, and the secret IKM is the message. The salt can be reused, and if you have none, HKDF uses 32 zero bytes. A random salt still adds significantly to its strength. [ietf](https://www.ietf.org/rfc/rfc5869.txt)

**Worked values.** The salt here is the bytes 0, 1, 2, …, 31. It is a demo value chosen so you can reproduce the results. In production, use the secure random generator.

```python
ikm  = b"3f9a1c0e7b52d4a86e1f0c9b2a7d5e4481c6f30a9d2b7e5c14a8f6d0b3e9172c"
salt = bytes(range(32))
prk  = hmac.new(salt, ikm, sha256).digest()   # hmac.new(key, message, hash)
```

```text
PRK = 2e5204af07c285438be47802e980bffe0021e7f06fe85b2e4db85136ada39299
```

> [!question] Checkpoint 1  
> An attacker knows the salt but not the IKM. Can they compute the PRK? If you keep the IKM and change the salt, what happens to the PRK?

> [!check]- Answer & Why  
> They cannot compute it, because the message of that HMAC call is the secret IKM. Knowing the key slot alone is not enough, which is why the salt may be public.
>
> A different salt gives a different, unrelated-looking PRK, because the HMAC key changed.

#### Step 2: Expand

The PRK is only 32 bytes, and our service needs 64. Expand produces 32-byte blocks named T(1), T(2), and so on. The PRK is the HMAC key every time.

Expand also takes a byte string called **`info`**. In this unit, treat it as a fixed, non-secret value handed to you by the protocol description. We use `b"demo-info"`. How to choose it is the next unit.

| Block | HMAC message | Message length |
| --- | --- | --- |
| T(1) | `info ‖ 0x01` | 9 + 1 = 10 bytes |
| T(2) | `T(1) ‖ info ‖ 0x02` | 32 + 9 + 1 = 42 bytes |
| T(3) | `T(2) ‖ info ‖ 0x03` | 42 bytes |

Why does each part exist?

- **PRK as key:** without it, nobody can compute a block. Seeing T(1) does not let you work out the PRK or T(2).
- **Counter byte:** it makes each block's message different. It starts at **1**.
- **Previous block:** each block feeds into the next, so blocks are computed in order. T(1) has no previous block, so it uses the empty string.

```text
T(1) = c5130cddd6fc9d5f45324fb76486712445233dee302bdf4449eba24ff26927e9
T(2) = 3f6d4d7c2c82dfa337b5a660977e844483e1036f6bc9581d34ff1b01d7fedf32
```

The **output keying material (OKM)** is T(1) ‖ T(2). Here `enc_key` is T(1) and `mac_key` is T(2).

#### The whole shape

```mermaid
flowchart TD
    S["salt: not secret"] -->|"HMAC key"| E["Extract: one HMAC call"]
    K["IKM: the secret"] -->|"HMAC message"| E
    E --> P["PRK: 32 secret bytes"]
    P -->|"HMAC key"| A["T1 = HMAC of info, 0x01"]
    P -->|"HMAC key"| B["T2 = HMAC of T1, info, 0x02"]
    F["info"] -->|"in message"| A
    F -->|"in message"| B
    A -->|"starts the next message"| B
    A --> O["OKM = first L bytes of T1 then T2"]
    B --> O
```

#### Output length

**Output length (L)** is the number of bytes you ask for. Compute $N = \lceil L/32 \rceil$ blocks, then keep the first L bytes.

| L asked | Blocks N | Bytes kept from last block | Total HMAC calls (Extract + N) |
| --- | --- | --- | --- |
| 16 | 1 | 16 | 2 |
| 42 | 2 | 10 | 3 |
| 64 | 2 | 32 | 3 |

The maximum is L = 255 × 32 = 8160 bytes. The counter is one byte and starts at 1, so there can be at most 255 blocks. [ietf](https://www.ietf.org/rfc/rfc5869.txt)

#### The complete function, fixing the broken service

```python
import hmac
from hashlib import sha256

def hkdf(ikm: bytes, salt: bytes, info: bytes, length: int) -> bytes:
    if not 1 <= length <= 255 * 32:            # fail closed (rejecting 0 is our choice)
        raise ValueError("bad output length")
    if not salt:
        salt = bytes(32)                       # the defined default: 32 zeros

    prk = hmac.new(salt, ikm, sha256).digest() # Extract: salt is the key

    block, okm, counter = b"", b"", 1          # T(0) is empty; count from 1
    while len(okm) < length:
        message = block + info + bytes([counter])   # bytes([1]) is 0x01, not "1"
        block = hmac.new(prk, message, sha256).digest()
        okm += block
        counter += 1
    return okm[:length]                        # trim to exactly L

okm = hkdf(ikm, salt, b"demo-info", 64)
enc_key, mac_key = okm[:32], okm[32:]          # two slices with no overlap
```

The values in this unit were computed with Python's standard `hmac` module. The same logic reproduces RFC 5869's SHA-256 test cases 1 and 3.

#### Salt and `info` are not interchangeable

Both can be public byte strings, but they do different jobs in different places.

|  | salt | `info` |
| --- | --- | --- |
| Used in | Extract, once | Expand, in every block |
| HMAC slot | key | part of the message |
| Changing it changes | the PRK, and so all output | the output blocks, while the PRK stays the same |

Swapping the two in our example changes the first 32 output bytes from `c5130cdd…` to `9da952f4…`. A correct peer would derive different keys, and decryption or tag verification would fail.

### Faded Example

Same IKM, salt and `info`. You now need **80 bytes**. Fill blanks ① to ⑥ before opening the answer.

```python
prk = hmac.new(①____, ②____, sha256).digest()
t1  = hmac.new(prk, ③____, sha256).digest()
t2  = hmac.new(prk, ④____, sha256).digest()
t3  = hmac.new(prk, ⑤____, sha256).digest()
okm = (t1 + t2 + t3)[:80]
# ⑥ How many bytes of t3 survive? ____
```

```text
T(3) = b6d513606af44e9f44f5cc4fce99eadb842004a1fa56c2b83306f38f89216069
```

> [!question] Faded Steps  
> Write ① to ⑥. Then give the last 16 bytes of the 80-byte output, and say whether the first 64 bytes differ from the 64-byte run.

> [!check]- Answer & Why
>
> 1. `salt`, because Extract keys HMAC with the salt.
> 2. `ikm`, because the secret is the message being condensed.
> 3. `info + b"\x01"`, because there is no previous block and counting starts at 1.
> 4. `t1 + info + b"\x02"`.
> 5. `t2 + info + b"\x03"`.
> 6. 16 bytes, since $80 - 64 = 16$.
>
> The last 16 bytes are `b6d513606af44e9f44f5cc4fce99eadb`. Each byte is two hex characters, so take 32 characters.
>
> The first 64 bytes are **identical** to the earlier run. L decides where you stop, and it is never fed into HMAC.

### Boundary Conditions & Failure Modes

#### HKDF cannot rescue a guessable password

```python
key = hkdf(password.encode(), salt, b"demo-info", 32)   # broken
```

The output looks random, but an attacker who has the salt, `info` and one encrypted record can guess a password, run HKDF, and check the tag. Extract can concentrate the unpredictability already in the input, but cannot add any, and HKDF has no deliberate slowdown. [ietf](https://www.ietf.org/rfc/rfc5869.txt)

Take a password with 30 bits of entropy, about $2^{30}$ effective guesses. These guess rates are assumptions for comparison:

| Method | Assumed rate | Time to try all guesses on one worker |
| --- | --- | --- |
| HKDF | $10^9$ per second | about 1.1 seconds |
| Argon2id tuned to 0.1 s | 10 per second | about 3.4 years |

For passwords, run **Argon2id first**, with a per-user salt. If you then need several keys, feed its output to HKDF. An HKDF salt adds no work factor.

#### Other ways it breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Asking for 1,000 bytes to be "stronger" | Length adds no unpredictability. Guessing the IKM or the 32-byte PRK still unlocks all of it. | Judge strength by the input and construction, not key length alone. |
| Calling with L=16 for one job and L=32 for another, other inputs equal | The 16-byte key is the start of the 32-byte key. | Derive once and cut non-overlapping slices. |
| L above 8160 | The one-byte counter runs out. | Raise an error. |
| `hmac.new(ikm, salt, …)` | Arguments are swapped, so the result is not HKDF. | Salt first, then IKM. |
| Attacker can choose the salt | The design assumes salts are independent of the IKM and not attacker-manipulated. | Generate it yourself, or authenticate it before use. |
| New random salt at decryption time | Derivation is repeatable only with identical inputs, so you get the wrong key. | Save the salt where the reader can get it. |
| Skipping Extract | Expand assumes its key is already strong and random-looking. | Skipping is allowed only for such an input. If unsure, keep Extract. [ietf](https://www.ietf.org/rfc/rfc5869.txt) |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Blank page  
> Close the unit. Write `hkdf(ikm, salt, info, length)` using only HMAC, and say in one line each what `ikm`, `salt`, `info` and `length` are for.
>
> Then, for `length = 42` and a 10-byte `info`: how many HMAC calls are made, how long is T(2)'s message, and how many bytes of T(2) are kept?
>
> To test your code, use RFC test case 1:
>
> - `ikm = b"\x0b" * 22`
> - `salt = bytes(range(13))`
> - `info = bytes(range(0xf0, 0xfa))`
> - `length = 42`
>
> Your output in hex should be `3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865`.

> [!check]- Answer & Why  
> Compare your code with the complete function above. The points that matter:
>
> - Extract is `HMAC(key=salt, message=ikm)`, with 32 zero bytes if there is no salt.
> - `T(i) = HMAC(PRK, T(i-1) ‖ info ‖ byte i)`, with T(0) empty and i starting at 1.
> - Reject lengths above 8160, and trim to `length`.
>
> **Inputs:** `ikm` is the secret and the only one of these four that supplies unpredictability here. `salt` is the non-secret key for Extract. `info` is the non-secret string mixed into every Expand block. `length` sets how many bytes you keep.
>
> **Trace:** 3 HMAC calls (1 Extract, 2 Expand). T(2)'s message is $32 + 10 + 1 = 43$ bytes. You keep $42 - 32 = 10$ bytes of T(2).

> [!question] Problem 2: Audit an unfamiliar design  
> A device-pairing feature derives keys from a 6-digit PIN typed by the user. An attacker has recorded the salt and one encrypted, tagged message. Find every defect and say which matter most.
>
> 
>
```python
def pairing_keys(pin: str, salt: bytes):
    info = b"demo-info"
    prk = hmac.new(pin.encode(), salt, sha256).digest()   # A
    t1  = hmac.new(prk, info + b"\x00", sha256).digest()  # B
    t2  = hmac.new(prk, info + b"\x01", sha256).digest()  # C
    okm = t1 + t2
    return okm[:32], okm[16:48]        # D: enc_key, mac_key
```

> [!check]- Answer & Why  
> **Most serious: the input is a PIN.** There are only $10^6$ possibilities, about 20 bits. At the assumed $10^9$ derivations per second, trying all takes about 0.001 seconds, using the recorded tag to spot the right one. Fixing every line of HKDF does not change this.
>
> Argon2id at an assumed 0.1 s per guess raises it to 100,000 seconds, about 28 hours on one worker. That is still weak. The sound fix is a high-entropy pairing secret, such as 32 random bytes transferred by scanning a code.
>
> **Also a security defect: D overlaps.** The last 16 bytes of `enc_key` are the first 16 bytes of `mac_key`. Use `okm[:32]` and `okm[32:64]`.
>
> **Not HKDF:**
>
> - A swaps salt and IKM.
> - B starts the counter at 0 instead of 1.
> - C omits `t1` from the start of the message.
>
> A correct peer would derive different keys. Two copies of this same code would agree with each other, so only a published test vector would expose A, B and C.

### Retention Anchors

**Decision triggers**

- Hard-to-guess secret, need keys: use HKDF.
- Human-chosen password: use Argon2id first.
- Several keys needed: derive enough bytes and cut separate slices.

**Invariants (rebuild from these)**

1. `PRK = HMAC(salt, IKM)`
2. `T(0) = empty`
3. `T(i) = HMAC(PRK, T(i-1) ‖ info ‖ i)`, with `i` as one byte starting at 1
4. `OKM = first L bytes of T(1) ‖ T(2) ‖ …`, with L ≤ 8160

**Memory line:** *Salt keys the Extract, PRK keys the Expand.*

**Error traps**

- Swapped salt and IKM.
- Counter starting at 0, or written as the text `"1"`.
- Previous block left out.
- Empty or overlapping slices.
- Expecting HKDF to strengthen a weak secret.

**Next:** ch04.it05 takes up what to put in `info`.
