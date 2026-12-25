## CBC: Chaining, IVs, and Padding

### Advance Organizer

**Goal.** By the end you can trace CBC encryption by hand, derive the decryption rule, write `pad` and `unpad` functions, and spot two common setup bugs.

**When this applies.** You have a block cipher that handles exactly 16 bytes at a time, and a message longer or shorter than that. You meet this when reading or maintaining code that encrypts records or files in CBC mode.

**What you need first:**

| Prerequisite | One-sentence refresher |
| --- | --- |
| XOR and remainders | XOR adds bits without carry, so `x XOR k XOR k = x`, and "mod 256" keeps a result in the byte range 0 to 255. |
| Blocks and framing | A block cipher takes fixed-size blocks, and the receiver must be able to tell unambiguously where each piece of data ends. |
| ECB leakage | ECB (encrypting each block on its own) turns equal plaintext blocks into equal ciphertext blocks. |
| Failing closed | When an input check fails, raise an error and return no data. |

**Notation.** *Plaintext* is the readable data and *ciphertext* is its encrypted form. $E_K$ means "encrypt one block with key $K$" and $D_K$ reverses it. $P_1, P_2$ are the first and second plaintext blocks, and $C_1, C_2$ are the matching ciphertext blocks. The symbol $\oplus$ means XOR.

**Learning arc:** chaining, then the IV, then padding. We need chaining first because the IV only makes sense as the thing that starts the chain.

Here is a constructed example of broken production code. Keep it in mind as you read.

```python
FIXED_IV = bytes(16)          # sixteen zero bytes

def save_record(key, record):
    # "AES-256, so this is safe"
    return cbc_encrypt(key, FIXED_IV, pad(record))
```

AES (Advanced Encryption Standard) is a widely used block cipher with 16-byte blocks. The "256" is its key length in bits.

> [!question] Entry Prediction  
> CBC XORs each plaintext block with the previous ciphertext block, then encrypts the result. The first block has no predecessor, so it uses a starting value, here sixteen zeros.
>
> Two records are encrypted with the same key by the code above. Their first 32 bytes are identical and the rest differs. What can someone who only reads the database see?

> [!check]- Answer & Why  
> The first two ciphertext blocks (32 bytes) are **identical** in both records.
>
> Block 1 has the same input (same $P_1$, same starting value) and the same key, so it gives the same $C_1$. Block 2 then has the same input ($P_2 \oplus C_1$), so it gives the same $C_2$. A block cipher under a fixed key is deterministic, and a longer key does not change that.

---

### Conceptual Why + Worked Example

#### Step 1: Chaining

ECB leaks because each block's encryption depends only on that block and the key. The repair idea is to **mix something that varies into each block before encrypting it**.

**CBC (Cipher Block Chaining)** uses the previous ciphertext block as that something:

$$
C_i = E_K(P_i \oplus C_{i-1})
$$

Read $C_{i-1}$ as "the ciphertext block just before block $i$".

```mermaid
flowchart LR
    accTitle: CBC encryption of two blocks
    IV["IV = C0"] --> X1(("XOR"))
    P1["P1"] --> X1
    X1 --> E1["Encrypt with K"]
    E1 --> C1["C1"]
    C1 --> X2(("XOR"))
    P2["P2"] --> X2
    X2 --> E2["Encrypt with K"]
    E2 --> C2["C2"]
```

#### Worked example: two-block encryption

To trace by hand, we shrink a block to **1 byte** and use a toy cipher:

$$
E_K(x) = (x + K) \bmod 256 \qquad D_K(y) = (y - K) \bmod 256
$$

This toy is completely insecure, since one known plaintext and ciphertext pair reveals $K$. It only stands in for "some reversible keyed function".

Take `K = 0x35` (53), starting value `0xA7`, and two equal plaintext blocks `0x41 0x41` (the text "AA").

| Step | Calculation | Why |
| --- | --- | --- |
| Mix block 1 | `0x41 XOR 0xA7 = 0xE6` | No earlier block exists, so use the starting value. |
| Encrypt block 1 | `(230 + 53) mod 256 = 27 = 0x1B` | This is $C_1$. |
| Mix block 2 | `0x41 XOR 0x1B = 0x5A` | $C_1$ is now the "previous block". |
| Encrypt block 2 | `(90 + 53) mod 256 = 143 = 0x8F` | This is $C_2$. |

The first XOR written in bits:

```text
0x41 = 0100 0001
0xA7 = 1010 0111
XOR  = 1110 0110 = 0xE6
```

ECB would have produced `76 76`. CBC produces `1B 8F`, so the repetition is hidden.

With 16-byte blocks, two ciphertext blocks matching by accident is very unlikely for ordinary message sizes. In the 1-byte toy it can happen easily.

#### Deriving decryption

Start from the encryption rule and undo the steps in reverse order.

1. Start: $C_i = E_K(P_i \oplus C_{i-1})$
2. Apply $D_K$ to both sides, which removes the cipher: $D_K(C_i) = P_i \oplus C_{i-1}$
3. XOR both sides with $C_{i-1}$, which cancels it on the right:

$$
P_i = D_K(C_i) \oplus C_{i-1}, \qquad C_0 = \text{starting value}
$$

```mermaid
flowchart LR
    accTitle: CBC decryption of two blocks
    C1["C1"] --> D1["Decrypt with K"]
    D1 --> X1(("XOR"))
    IV["IV = C0"] --> X1
    X1 --> P1["P1"]
    C2["C2"] --> D2["Decrypt with K"]
    D2 --> X2(("XOR"))
    C1 --> X2
    X2 --> P2["P2"]
```

Check it on the example:

- Block 1: $D_K$(`0x1B`) is `(27 - 53) mod 256 = 230 = 0xE6`, and `0xE6 XOR 0xA7 = 0x41`.
- Block 2: $D_K$(`0x8F`) is `0x5A`, and `0x5A XOR 0x1B = 0x41`.

> [!question] Checkpoint 1  
> Encrypt `0x41 0x41` again with the same key, but with starting value `0x00`. Do you get the same ciphertext as before?

> [!check]- Answer & Why  
> No. You get `76 6C`, not `1B 8F`.
>
> - $C_1$: `0x41 XOR 0x00 = 0x41`, and `65 + 53 = 118 = 0x76`.
> - $C_2$: `0x41 XOR 0x76 = 0x37`, and `55 + 53 = 108 = 0x6C`.
>
> The starting value changes $C_1$, and $C_1$ feeds into block 2.

#### Step 2: The initialization vector (IV)

That starting value is the **initialization vector (IV)**: one block that plays the role of $C_0$.

The rule for CBC (NIST SP 800-38A, a US standards document) is that the IV must be **unpredictable**. In practice, generate a fresh one for every message with a cryptographically secure random generator.

The IV **does not need to be secret**. It does the same job as a previous ciphertext block, and ciphertext is assumed visible to an attacker. Someone who knows the IV and $C_1$ still cannot compute $D_K(C_1)$ without the key.

The decryptor needs the IV, so the usual layout puts it in front:

| Bytes 0–15 | Bytes 16–31 | Bytes 32–47 |
| --- | --- | --- |
| IV | $C_1$ | $C_2$ |

The IV is always exactly one block, so this joining is unambiguous without a length prefix.

> [!question] Checkpoint 2  
> A teammate says: "The key is secret, so one fixed IV is fine. Alternatively, let's use a random IV but keep it in a secret vault." Correct both statements.

> [!check]- Answer & Why  
> **Fixed IV:** wrong. The key hides the contents of a block, but with a fixed key and fixed IV, equal messages still give equal ciphertexts, and equal opening blocks give equal opening ciphertext blocks. The *sameness* leaks without anyone learning the key.
>
> **Secret IV:** unnecessary. Store it beside the ciphertext. Secrecy rests on the key. What the IV must be is fresh and unpredictable at the time of encryption.

#### Step 3: PKCS#7 padding

CBC needs complete blocks, but real messages have any length. **Padding** means adding bytes to fill the last block in a way the receiver can remove exactly.

Adding zeros fails: with 4-byte blocks, the messages `01` and `01 00` both become `01 00 00 00`. The receiver cannot tell them apart.

**PKCS#7** is a padding rule (specified, for example, in RFC 5652 section 6.3). With block size $b$ and message length $L$:

$$
n = b - (L \bmod b)
$$

Append $n$ bytes, **each with the value $n$**.

Worked examples with $b = 16$:

| Message length | $n$ | Bytes appended | Padded length |
| --- | --- | --- | --- |
| 7 (`PAY:250`) | 9 | `09` nine times | 16 |
| 15 | 1 | `01` once | 16 |
| 16 | 16 | `10` sixteen times (`0x10` is 16) | 32 |

The last row matters. A message that already fits still gets a **whole extra block**. Every padded message therefore ends in padding, and the receiver never has to guess.

#### The functions, annotated

```python
BLOCK = 16

def pad(data):
    n = BLOCK - (len(data) % BLOCK)   # always 1..16, never 0
    return data + bytes([n]) * n      # n copies of the value n

def unpad(data):
    # Padded data is a non-empty whole number of blocks
    if len(data) == 0 or len(data) % BLOCK != 0:
        raise ValueError("bad padding")
    n = data[-1]                      # last byte states the count
    if n < 1 or n > BLOCK:            # impossible counts
        raise ValueError("bad padding")
    for i in range(1, n + 1):         # check ALL n bytes
        if data[-i] != n:
            raise ValueError("bad padding")
    return data[:-n]                  # strip only after every check
```

Each failed check raises an error and returns nothing, which is failing closed. This is teaching code for understanding the rule. Real systems should use a reviewed library, and this code alone does not make it safe to decrypt untrusted input.

> [!question] Checkpoint 3  
> Using 8-byte blocks, what does unpadding `48 49 05 05 05 05 05 05` return?

> [!check]- Answer & Why  
> It returns `48 49 05`.
>
> The last byte is `05`, so exactly five bytes are checked and removed. The sixth `05` from the end belongs to the message. The count decides where padding stops, not the run of matching bytes.

---

### Faded Example

**Part A: decrypt by hand.** Use the 1-byte toy with `K = 0x35`. The stored value is `3C A9 F5`, laid out as IV, $C_1$, $C_2$.

| Step | Block 1 | Block 2 |
| --- | --- | --- |
| Apply $D_K$ | `(169 - 53) mod 256 =` ___ | ___ |
| XOR with | ___ | ___ |
| Plaintext byte | ___ | ___ |

**Part B: fill in the code.** `D(key, block)` decrypts one block, and `xor_bytes` XORs two equal-length byte strings.

```python
def cbc_decrypt(key, blob):        # blob = IV, then ciphertext
    if len(blob) < 32 or len(blob) % 16 != 0:
        raise ValueError("bad input")
    previous = blob[:16]
    padded = b""
    for start in range(16, len(blob), 16):
        block = blob[start:start + 16]
        padded += xor_bytes(___A___, ___B___)
        previous = ___C___
    return ___D___
```

> [!question] Your turn  
> Complete the table and blanks A to D. Then say why the length check requires at least 32 bytes.

> [!check]- Answer & Why  
> **Part A**
>
| Step | Block 1 | Block 2 |
| --- | --- | --- |
| Apply $D_K$ | 116 = `0x74` | `(245 - 53)` = 192 = `0xC0` |
| XOR with | IV `0x3C` | $C_1$ `0xA9` |
| Plaintext byte | `0x48` ("H") | `0x69` ("i") |
>
> Block 2 uses the *ciphertext* block `0xA9`, not the plaintext `0x48`.
>
> **Part B**
>
> - A: `D(key, block)`, because the cipher is undone first.
> - B: `previous`, which removes $C_{i-1}$.
> - C: `block`, because the current ciphertext block is the next step's "previous".
> - D: `unpad(padded)`. Padding exists only at the end of the whole message, so remove it once, after the loop.
>
> **32 bytes:** one block for the IV plus at least one ciphertext block. Padding guarantees that even an empty message produces one block.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Fixed IV | Equal messages and equal opening blocks show up in the ciphertext, at any key length. | Fresh IV per message. |
| IV from a counter, timestamp, user ID, or earlier ciphertext | It is predictable, which breaks CBC's IV requirement. A value that merely never repeats is not enough. | Use a cryptographically secure random generator. |
| IV from a seeded ordinary generator | Anyone who knows or guesses the seed can reproduce it. | Same as above. |
| IV not stored | The first block cannot be recovered correctly. | Store it with the ciphertext. |
| Block size above 255 bytes | One byte cannot hold the padding count. | PKCS#7 does not apply. |

The reason *unpredictability* matters, beyond avoiding repeats, needs a stronger attacker model than this unit has built. For now, treat it as a firm requirement.

#### Padding is not an integrity check

CBC is aimed at **confidentiality only**. It gives no promise of integrity (the data is unchanged) or authenticity (it came from who you think).

`unpad` can succeed on wrong data. If a wrong key makes the last block decrypt to random-looking bytes, the result still ends in valid padding about 1 time in 255, most often because it happens to end in `01`. Your program would then receive garbage with no error.

So "it decrypted without an error" proves nothing about where the data came from or whether it is intact. A later unit adds the missing protection. Do not choose bare CBC for a new design.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted trace  
> Use the 1-byte toy with `K = 0x90`, `IV = 0x5F`, and plaintext `C3 0E`.
>
> 1. Compute $C_1$ and $C_2$.
> 2. Decrypt to verify.
> 3. Switching to real AES with 16-byte blocks, how many bytes are stored (IV included) for a 20-byte message? For a 32-byte message?

> [!check]- Answer & Why  
> **1. Encrypt**
>
> - `0xC3 XOR 0x5F = 0x9C`, and `(156 + 144) mod 256 = 44`, so $C_1$ = `0x2C`.
> - `0x0E XOR 0x2C = 0x22`, and `34 + 144 = 178`, so $C_2$ = `0xB2`.
>
> **2. Decrypt**
>
> - $D_K$(`0x2C`) = `0x9C`, and `0x9C XOR 0x5F = 0xC3`.
> - $D_K$(`0xB2`) = `0x22`, and `0x22 XOR 0x2C = 0x0E`.
>
> **3. Stored sizes**
>
> - 20 bytes: add 12 padding bytes to reach 32, plus a 16-byte IV, for **48**.
> - 32 bytes: add a full block of 16 to reach 48, plus the IV, for **64**.

> [!question] Problem 2: transfer (audit unfamiliar code)  
> This constructed backup service uses AES-256. `cbc_encrypt` returns only the ciphertext blocks. The IV is not stored, because it can be rebuilt from `user_id`.
>
> 
>
```python
import random

def pad(data):
    n = -len(data) % 16
    return data + bytes([n]) * n

def backup(key, user_id, data):
    iv = random.Random(user_id).randbytes(16)
    return cbc_encrypt(key, iv, pad(data))
```
>
> Find the bugs, give a concrete consequence of each, and rewrite the code. The `unpad` function is the correct one from this unit.

> [!check]- Answer & Why  
> **Bug 1: the IV is the same for every backup of a user, and it is predictable.** The generator is seeded with `user_id`, so it repeats its output. Two backups that start with the same blocks produce the same opening ciphertext blocks. AES-256 does not help, and leaving the IV out of storage does not make it unpredictable.
>
> **Bug 2: no padding is added when the length is already a multiple of 16.** Here `n` becomes 0. The receiver then treats a real data byte as the padding count. A 16-byte record ending in `01` is silently cut to 15 bytes. One ending in `00` is rejected as bad padding.
>
> **Fix**
>
> 
>
```python
import secrets

def pad(data):
    n = 16 - (len(data) % 16)
    return data + bytes([n]) * n

def backup(key, data):
    iv = secrets.token_bytes(16)          # fresh and unpredictable
    return iv + cbc_encrypt(key, iv, pad(data))
```
>
> The decryptor now reads the IV from the first 16 bytes. Old backups need the old IV rule to be read once and then re-encrypted.
>
> **Still missing:** integrity and authenticity. Fixing these two bugs does not add them.

If Problem 1 was hard, redo the XOR worked example. If Problem 2 was hard, revisit Checkpoints 2 and 3.

---

### Retention Anchors

**Decision triggers**

- You see CBC: ask where the IV comes from.
- You see a constant, counter, ID, or seeded generator used as an IV: flag it.
- You see padding code: test lengths 0, 15, 16, and 17.
- You see "decryption succeeded, so the data is genuine": reject that reasoning.

**Invariants**

- Encrypt: $C_i = E_K(P_i \oplus C_{i-1})$
- Decrypt: $P_i = D_K(C_i) \oplus C_{i-1}$
- Start: $C_0 = IV$, fresh and unpredictable for each message, and not secret
- Padding: 1 to 16 bytes are always added for AES, each equal to the count

**Common traps**

| Trap | Correction |
| --- | --- |
| "The IV must be secret." | It can travel in the clear. The key is the secret. |
| "A fixed IV is fine because the key is secret." | Repetition leaks without the key. |
| "A longer key fixes it." | Key length does not repair a repeated IV. |
| "A full block needs no padding." | It gets a full extra block. |
| "Valid padding means valid data." | Padding only marks where the message ends. |

**Explain it back in one sentence:** each block is mixed with the ciphertext before it, the IV starts that chain, and padding makes the last block complete and removable. Next comes CTR, a different way to use a block cipher.
