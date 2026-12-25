## Broken Snippet: Two Messages, One AES-GCM Nonce

A notes service encrypts each note before storing it.

```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

KEY = bytes.fromhex(os.environ["NOTE_KEY_HEX"])   # 32 secret random bytes
NONCE = b"prod-record1"                           # 12 bytes, never changes

def encrypt_note(plaintext: bytes, note_id: str) -> bytes:
    aad = note_id.encode("utf-8")                 # binds ciphertext to its record
    return AESGCM(KEY).encrypt(NONCE, plaintext, aad)   # ciphertext + 16-byte tag
```

A quick review finds a lot to like. It uses AES-256, a secret random key, an AEAD mode and context binding. It is still broken: **every note is encrypted with the same key and the same nonce.**

### Advance Organizer

**Goal.** Given two ciphertexts made under one key and nonce, plus the plaintext of one, write code that recovers the other up to the shared length.

**Refreshers**

- **XOR (ch00.it02):** XOR, written $\oplus$ (`^` in Python), is reversible because $x \oplus x = 0$ and $x \oplus 0 = x$.
- **AEAD (ch02.it08):** AEAD seals a plaintext under a key and nonce, with optional associated data (AAD), and produces a ciphertext and an authentication tag.

**When this procedure applies.** You are auditing code, and two encryptions could use the same key *and* the same nonce.

| Term | Plain meaning |
| --- | --- |
| Invariant | A rule that must hold every single time |
| Known plaintext | A message whose content the attacker already knows |
| Leakage | Information that escapes even though nobody was meant to learn it |

> [!question] Entry Prediction  
> Mallory saves her own note through this service, so she knows its plaintext. She also copies the stored bytes of her note and of Alice's note from the database. She never sees the key. What can she learn about Alice's note?
>
> A. Nothing, because AES-256 is unbroken  
> B. A few statistical hints  
> C. Every byte, up to the length the two notes share  
> D. Everything, but only after computing the key

> [!check]- Answer & Why  
> **C.** Mallory needs only XOR. She does not need the key, and she does not attack AES at all.
>
> A and D assume that secrets can only leak through the key. B assumes reuse is a small weakening. In fact, each shared byte position is exposed completely.

### Conceptual Why + Worked Example

#### Step 1: AES-GCM hides data with a keystream

As in CTR mode (ch01.it07), AES does not process your plaintext directly. It encrypts **counter blocks**, each built from the nonce and a block number. The output is the **keystream**, and the ciphertext is plaintext XOR keystream.

Look at what goes into the keystream: the key, the nonce and the block position. The plaintext and the AAD are **not** inputs.

```mermaid
flowchart LR
    K["Same key"] --> A["AES applied to counter blocks"]
    N["Same nonce"] --> A
    A --> S["Same keystream S"]
    P1["Plaintext P1"] --> X1(("XOR"))
    S --> X1
    S --> X2(("XOR"))
    P2["Plaintext P2"] --> X2
    X1 --> C1["C1 = P1 XOR S"]
    X2 --> C2["C2 = P2 XOR S"]
```

This gives the rule the snippet breaks.

> **Unique (key, nonce) invariant:** for the whole life of a key, no two encryptions may use the same nonce with it.

The rule is about the **pair**:

| Key | Nonce | Result |
| --- | --- | --- |
| Same | Different | Fine: different keystreams |
| Different | Same | Fine: different keystreams |
| **Same** | **Same** | **Broken: identical keystream** |

#### Step 2: See it with one byte

**Keystream reuse** means two messages are XORed with the same keystream. Suppose one shared keystream byte is `0x5A`.

|  | Message 1 | Message 2 |
| --- | --- | --- |
| Plaintext byte | `0x48` (`H`) | `0x4E` (`N`) |
| Keystream byte | `0x5A` | `0x5A` |
| Ciphertext byte | `0x12` | `0x14` |

Now XOR the two ciphertext bytes: `0x12 ^ 0x14 = 0x06`. XOR the two plaintext bytes: `0x48 ^ 0x4E = 0x06`. They match.

#### Step 3: Why they must match

$$
C_1 \oplus C_2 = (P_1 \oplus S) \oplus (P_2 \oplus S) = P_1 \oplus P_2
$$

The two copies of $S$ cancel. This is **plaintext XOR leakage**: anyone holding both ciphertexts gets $P_1 \oplus P_2$. If they also know $P_1$, one more XOR removes it:

$$
(P_1 \oplus P_2) \oplus P_1 = P_2
$$

#### Step 4: Worked example on real AES-GCM output

These bytes come from real AES-256-GCM, using the snippet's nonce and a demo key.

- Mallory's plaintext: `my test note 123` (16 bytes)
- Mallory's stored blob: 32 bytes (16 ciphertext + 16 tag)
- Alice's stored blob: 48 bytes (32 ciphertext + 16 tag)

```text
Mallory ct : 51 b5 9f 3a ca ff 47 a7 7e 10 a2 49 78 85 ee 2f
Alice ct   : 4e a9 cc 2b db ac 50 e8 74 1a ec 0c 6f 87 e5 2e  (first 16 bytes)
XOR (leak) : 1f 1c 53 11 11 53 17 4f 0a 0a 4e 45 17 02 0b 01
```

Check the first byte: `0x51 ^ 0x4e = 0x1f`. Mallory's first plaintext byte is `m` (`0x6d`), and `0x1f ^ 0x6d = 0x72`, which is `r`.

#### Step 5: The procedure as code

```python
TAG_LEN = 16

def xor_bytes(a: bytes, b: bytes) -> bytes:
    n = min(len(a), len(b))              # only positions that BOTH inputs have
    out = bytearray()                    # an empty, growable list of bytes
    for i in range(n):                   # i = 0, 1, ..., n-1
        out.append(a[i] ^ b[i])          # same position in each input
    return bytes(out)

def recover_other(blob_known: bytes, known_plaintext: bytes,
                  blob_target: bytes) -> bytes:
    if len(blob_known) < TAG_LEN or len(blob_target) < TAG_LEN:
        raise ValueError("blob too short to contain a tag")   # fail closed
    c1 = blob_known[:-TAG_LEN]           # all but the last 16 bytes
    c2 = blob_target[:-TAG_LEN]          # the tag is not keystream XOR plaintext
    leak = xor_bytes(c1, c2)             # equals P1 XOR P2
    return xor_bytes(leak, known_plaintext)                   # removes P1
```

Applied to the bytes above, this returns `reset code: 7392`.

Alice's note is 32 bytes, but Mallory's known text is only 16, so recovery stops there. Because the nonce never changes, Mallory can simply save a longer note and recover more.

Notice that the code never mentions `KEY`, `NONCE` or AES.

#### Two tempting beliefs, refuted

- **"Reuse only weakens security a little."** The example recovered 16 of 16 shared bytes exactly. There was no guessing and no heavy computation.
- **"We should have kept the nonce secret."** A nonce needs to be **unique**, not secret. `recover_other` never reads it, so hiding it changes nothing.

### Faded Example

The same service holds two more notes. You know that the first plaintext is `ping from mallory` (17 bytes).

```text
known blob  (33 bytes): 4c a5 d1 29 8f ea 41 e8 7d 5f bb 4d 34 d8 b3 6e 69
                        bd f2 f3 f9 7a 17 1f bd 29 69 43 85 85 9b fa 09
target blob (31 bytes): 58 a3 d0 3c 8f ef 5c e3 75 45 f6 19 6d 85 e5
                        e5 54 93 11 f5 ba da 6b fc 23 7b fb c8 fa 39 6d
```

> [!question] Fill the blanks
>
> 
>
```python
c1 = blob_known[____]
c2 = blob_target[____]
leak = xor_bytes(____, ____)
return xor_bytes(____, ____)
```
>
> Then answer:
>
> 1. How many target bytes can you recover?
> 2. By hand, what are the first 4 recovered characters? (`p`=`70`, `i`=`69`, `n`=`6e`, `g`=`67`, all hex)

> [!check]- Answer & Why
>
> 
>
```python
c1 = blob_known[:-TAG_LEN]
c2 = blob_target[:-TAG_LEN]
leak = xor_bytes(c1, c2)
return xor_bytes(leak, known_plaintext)
```
>
> 1. **15 bytes.** The target ciphertext is $31 - 16 = 15$ bytes, shorter than the 17 known bytes.
> 2. **`door`**
>
| Known ct | Target ct | Leak | Known plaintext | Recovered |
| --- | --- | --- | --- | --- |
| `4c` | `58` | `14` | `70` | `64` = `d` |
| `a5` | `a3` | `06` | `69` | `6f` = `o` |
| `d1` | `d0` | `01` | `6e` | `6f` = `o` |
| `29` | `3c` | `15` | `67` | `72` = `r` |
>
> The full result is `door code: 5519`. If you forget to strip the tags, you get 17 bytes, and the last 2 are junk because they come from the target's tag.

### Boundary Conditions & Failure Modes

| Situation | What happens | Why |
| --- | --- | --- |
| Known text is shorter than the target | Only that prefix is recovered | Each position needs its own known byte |
| Only a header such as `{"user":"` is known | Those positions of the other message are exposed | Partial knowledge gives partial recovery |
| Neither plaintext is known | $P_1 \oplus P_2$ still leaks, but separating them takes guesswork about likely content | Nothing is available to cancel either message |
| The two notes have different AAD | **Still broken** | AAD does not feed the keystream |
| AES-128 is upgraded to AES-256 | **Still broken** | A longer key still produces a repeated keystream under a repeated pair |
| ChaCha20-Poly1305 replaces AES-GCM | **Still broken** | It also derives its keystream from key and nonce |
| Two servers share a key and use the same nonce | **Still broken** | The invariant covers the key everywhere it is used |
| Many messages share one pair | Knowing one exposes the shared length of each other one | They all use the same keystream |

**Repair direction.** `NONCE` must stop being a constant. Each encryption needs a value never before used with `KEY`, stored beside the ciphertext so that decryption can use it. How to produce such values reliably comes in a later unit.

Fixing the code does not protect ciphertexts that were already copied. Treat their contents as potentially disclosed.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: Write it from a blank file  
> You know the first plaintext is `ORDER 1001: 2 mugs` (18 bytes). Both blobs were sealed under one key and nonce, with different AAD.
>
> 
>
```text
known blob : 73 9e fb 0b fd ac 02 b7 20 4e ec 0c 6a 94 b1 69 77 1a
             c5 c5 b5 62 4f ba 8c 90 51 76 f3 1f 72 33 6c a0
target blob: 6e 89 f9 1b e1 c8 13 f3 7f 5f b7 4f 3b c0 fc 2b 27 44 73 d2 b4
             8c 8d 7f a7 ee c3 cb ed bf 2e d6 83 16 74 90 c5
```
>
> (a) Write code that recovers the target. (b) Compute its first 3 bytes by hand (`O`=`4f`, `R`=`52`, `D`=`44`). (c) How many bytes stay unknown?

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```python
def recover(known_blob, known_pt, target_blob):
    if len(known_blob) < 16 or len(target_blob) < 16:
        raise ValueError("blob too short")
    c1, c2 = known_blob[:-16], target_blob[:-16]
    n = min(len(c1), len(c2), len(known_pt))
    out = bytearray()
    for i in range(n):
        out.append(c1[i] ^ c2[i] ^ known_pt[i])
    return bytes(out)
```
>
> **(b)** `73^6e^4f = 52` (`R`), `9e^89^52 = 45` (`E`), `fb^f9^44 = 46` (`F`).
>
> **(c)** The target plaintext is $37 - 16 = 21$ bytes and you know 18 positions, so **3 bytes** stay unknown. The code returns `REFUND to acct 77-`. The different AAD made no difference.

> [!question] Problem 2: Transfer to a new system  
> A chat backup service uses **ChaCha20-Poly1305** with one server-wide key. For each message, `nonce = SHA256(user_id)[:12]`. A developer says: "The nonce looks random, differs between users, and we never store or publish it."
>
> Is the invariant met? Who is exposed to whom? Answer each of the developer's three points.

> [!check]- Answer & Why  
> **The invariant is violated.** The same `user_id` always gives the same nonce, so all of one user's messages share a (key, nonce) pair.
>
> Knowing one of Alice's messages exposes the shared length of each of her other messages. It does not expose Bob's this way, because his nonce, and therefore his keystream, is different.
>
> - **"Looks random":** appearance is irrelevant. Hashing the same input gives the same output every time.
> - **"Differs between users":** that is not enough. It must differ between **encryptions**.
> - **"Never published":** the XOR recovery does not use the nonce. An attacker needs only the two ciphertexts and some known plaintext.

### Retention Anchors

**Invariant:** one key, one nonce, one encryption.

**Audit triggers.** Stop and check when you see:

- A nonce written as a constant
- A nonce computed from something that can repeat, such as a user or record ID
- One key used by several processes that could choose the same nonce

**Recovery recipe**

1. Strip the tags.
2. XOR the two ciphertexts.
3. XOR the result with the known plaintext.
4. Stop at the shortest of the three lengths.

**Error traps**

- "The nonce is secret, so reuse is fine." Uniqueness is what matters.
- "The AAD differs, so the keystreams differ." They do not.
- "It's AES-256." Key length does not repair reuse.
- "The attacker would need the key." The recovery never touches it.
