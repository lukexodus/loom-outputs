## CTR: A Block Cipher as a Keystream

### Advance Organizer

**Goal.** Given a block encryption function, write CTR (Counter mode) encryption and decryption, explain why both are the same XOR, and spot the mistake that destroys its secrecy.

**What you already have**

- **XOR and remainders (ch00.it02):** $x \oplus x = 0$ and $x \oplus 0 = x$, and `i % 16` gives a byte's position inside its 16-byte block.
- **AES as a black box (ch01.it04):** AES takes a secret key and a 16-byte block and returns a 16-byte block, always the same output for the same key and input.

**Three new words**

- A **keystream** is a run of secret-looking bytes, as long as your message, that you XOR with it.
- A **counter block** is a block-sized input built from a message label and a block number (0, 1, 2, …).
- A **nonce** ("number used once") is that message label. It is public, and it must never repeat under the same key.

**When this applies.** CTR turns a block cipher into a way to hide any number of bytes. It gives confidentiality only, not integrity.

---

> [!question] Entry Prediction  
> This code is broken. `ctr_encrypt` XORs `note` with a keystream computed from `KEY` and `NONCE` only.
>
> 
>
```python
NONCE = bytes(12)   # twelve zero bytes, the same on every call

def store_note(note):
    return ctr_encrypt(aes256_block, KEY, NONCE, note)
```
>
> An attacker copies the database. They do not have `KEY`, but they know one stored note's plaintext because they wrote it. What can they learn about another user's note? Does using AES-256 protect it?

> [!check]- Answer & Why  
> They can read the other note, up to the length of their own.
>
> Both notes were XORed with the **same** keystream $S$. XORing the two ciphertexts cancels it:
>
> $$
> C_{mine} \oplus C_{theirs} = (P_{mine} \oplus S) \oplus (P_{theirs} \oplus S) = P_{mine} \oplus P_{theirs}
> $$
>
> XOR that result with $P_{mine}$ and only $P_{theirs}$ is left.
>
> AES-256 does not help. The attacker never guesses or uses the key, so **key length alone does not determine security**. How the key is used matters too.

---

### Conceptual Why + Worked Example

#### Worked example: encrypt `PAY 90`

To keep the arithmetic small, use a **toy** block cipher with 4-byte blocks (AES uses 16). Its counter block is a 2-byte nonce followed by a 2-byte block number. The symbol `‖` means "joined end to end".

You are given these outputs of the black box $E_K$ (block encryption under key $K$):

| Input (nonce ‖ counter) | Output |
| --- | --- |
| `A7 3C ‖ 00 00` | `1F 8A 62 D4` |
| `A7 3C ‖ 00 01` | `B3 07 5E C9` |
| `A7 3D ‖ 00 00` | `6C F1 29 84` |
| `A7 3D ‖ 00 01` | `D5 4A 90 13` |

**Step 1. Turn the message into bytes.** `PAY 90` is `50 41 59 20 39 30`, which is 6 bytes. *Why:* XOR works on bytes.

**Step 2. Choose a nonce not yet used with this key:** `A7 3C`. *Why:* it gives this message its own keystream.

**Step 3. Build enough counter blocks.** Six bytes need two 4-byte blocks: `A7 3C 00 00` and `A7 3C 00 01`. *Why:* the changing counter gives each stretch of the message a different cipher input.

**Step 4. Encrypt the counter blocks, not the message.** The keystream is `1F 8A 62 D4 B3 07 5E C9`. *Why:* the secret key turns predictable inputs into unpredictable-looking outputs.

**Step 5. Keep 6 keystream bytes and discard `5E C9`.** *Why:* XOR works one byte at a time, so there is no block to fill up.

**Step 6. XOR position by position.**

| Position | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Plaintext | `50` | `41` | `59` | `20` | `39` | `30` |
| Keystream | `1F` | `8A` | `62` | `D4` | `B3` | `07` |
| Ciphertext | `4F` | `CB` | `3B` | `F4` | `8A` | `37` |

**Step 7. Send or store the nonce with the ciphertext:** `A7 3C` and `4F CB 3B F4 8A 37`. *Why:* the receiver needs the nonce to rebuild the same counter blocks.

**Decrypting.** Rebuild the same keystream and XOR again: `4F ⊕ 1F = 50` (`P`), `CB ⊕ 8A = 41` (`A`), and so on.

#### The same process as a picture

Here is real AES-sized CTR on a 20-byte message. This unit's default layout is a 12-byte nonce followed by a 4-byte counter starting at 0. Other layouts exist, but every one must keep all counter blocks distinct under a key.

```mermaid
flowchart TD
    B0["Counter block: nonce ‖ 0"] --> E0["AES encrypt with key K"]
    B1["Counter block: nonce ‖ 1"] --> E1["AES encrypt with key K"]
    E0 --> S0["Keystream bytes 0 to 15"]
    E1 --> S1["Keystream bytes 16 to 31"]
    P0["Plaintext bytes 0 to 15"] --> X0(("XOR"))
    S0 --> X0
    X0 --> C0["Ciphertext bytes 0 to 15"]
    P1["Plaintext bytes 16 to 19"] --> X1(("XOR"))
    S1 -->|"use first 4 bytes only"| X1
    X1 --> C1["Ciphertext bytes 16 to 19"]
```

Notice that the message **never enters AES**. It only meets AES's output at the XOR.

#### Why encryption and decryption are identical

For message number $N$ (the nonce) and block number $i$:

$$
S_i = E_K(N \,\|\, i) \qquad C = P \oplus S \qquad P = C \oplus S
$$

Here $S$ is the blocks $S_0, S_1, \dots$ placed end to end and trimmed to the message length. Decryption works because the two copies of $S$ cancel:

$$
C \oplus S = (P \oplus S) \oplus S = P \oplus (S \oplus S) = P \oplus 0 = P
$$

The receiver needs to **recreate** $S$, not undo it. So decryption calls the block **encryption** function too. CTR never uses AES decryption.

#### The code

`i // 16` is division that drops the remainder. `.to_bytes(4, "big")` writes a number as exactly 4 bytes, most significant byte first. A `bytearray` is a byte string you can append to.

```python
def ctr_xor(block_encrypt, key, nonce, data):
    if len(nonce) != 12:
        raise ValueError("nonce must be exactly 12 bytes")
    if len(data) > 16 * 2**32:          # the 4-byte counter would run out
        raise ValueError("message too long")

    out = bytearray()
    for i in range(len(data)):
        offset = i % 16                 # position inside the current block
        if offset == 0:                 # time for the next keystream block
            counter_block = nonce + (i // 16).to_bytes(4, "big")
            stream = block_encrypt(key, counter_block)
        out.append(data[i] ^ stream[offset])   # ^ is XOR
    return bytes(out)
```

Encryption passes plaintext as `data`; decryption passes ciphertext. A safer outer layer picks the nonce itself, so a caller cannot forget:

```python
import secrets   # Python's cryptographically secure random generator

def encrypt_message(block_encrypt, key, plaintext):
    nonce = secrets.token_bytes(12)     # fresh on every call
    return nonce + ctr_xor(block_encrypt, key, nonce, plaintext)

def decrypt_message(block_encrypt, key, message):
    if len(message) < 12:
        raise ValueError("too short to contain a nonce")
    nonce, ciphertext = message[:12], message[12:]
    return ctr_xor(block_encrypt, key, nonce, ciphertext)
```

This code shows the mechanism. In production, call a maintained cryptography library.

#### Watching nonce reuse happen

Suppose `BOB42` (`42 4F 42 34 32`) is also encrypted with nonce `A7 3C`. Its ciphertext is `5D C5 20 E0 81`.

| Position | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| First ciphertext ⊕ second | `12` | `0E` | `1B` | `14` | `0B` |
| ⊕ known `PAY 9` | `50` | `41` | `59` | `20` | `39` |
| Recovered bytes | `42` | `4F` | `42` | `34` | `32` |

The last row is `BOB42`. In the home-made XOR cipher (ch01.it02), a repeating key exposed the text. Reusing a nonce recreates that weakness **across messages**: the whole keystream repeats. The AES key itself is not revealed, but the attacker did not need it.

#### Two wrong ideas to drop

**"The nonce is a second secret key."** It is not. It normally travels in the clear. An attacker who knows it can write down the counter blocks but cannot compute $E_K$ of them without $K$. The requirement is **uniqueness**, not secrecy.

**"CTR needs padding, like CBC."** It does not. CBC (ch01.it06) feeds message blocks into the cipher, so the last one must be full. CTR trims the keystream instead.

| Question | CBC | CTR |
| --- | --- | --- |
| What enters the block cipher? | Plaintext ⊕ IV or previous ciphertext | Nonce ‖ counter |
| What does decryption call? | Block decryption | Block **encryption** |
| Is PKCS#7 padding needed? | Yes, as taught with CBC | No |
| Can block 500 be processed directly when encrypting? | No, earlier blocks come first | Yes, set the counter |

---

### Faded Example

> [!question] Complete the missing steps  
> Using the toy cipher and its table, encrypt `BOB42` (`42 4F 42 34 32`) with the **new** nonce `A7 3D`.
>
> 1. Which counter blocks do you need?
> 2. Which keystream bytes do you keep?
> 3. What is the ciphertext?
> 4. Fill the three blanks in the toy decryption code.
>
> 
>
```python
def toy_ctr_xor(block_encrypt, key, nonce, data):
    out = bytearray()
    for i in range(len(data)):
        counter = i // ____
        offset = i % ____
        block = nonce + counter.to_bytes(____, "big")
        stream = block_encrypt(key, block)
        out.append(data[i] ^ stream[offset])
    return bytes(out)
```

> [!check]- Answer & Why
>
> 1. `A7 3D 00 00` and `A7 3D 00 01`, because 5 bytes need two 4-byte blocks.
> 2. `6C F1 29 84 D5`. The bytes `4A 90 13` are discarded.
> 3. `2E BE 6B B0 E7`.
> 4. The blanks are `4`, `4`, `2`: the block size, the block size, and the counter width.
>
> This toy loop calls the cipher once per byte. It gives correct results because the same key and input give the same output, but it repeats work. `ctr_xor` above calls once per block.

---

### Boundary Conditions & Failure Modes

**The invariant:** under one key, each counter block is used to encrypt **at most once**.

#### Ways a nonce repeats

| Nonce source | Safe only if | How it breaks |
| --- | --- | --- |
| 12 random bytes from a secure generator | Message count per key stays within a set limit | A seeded generator restarts and repeats its output |
| A counter | Each number is saved as used **before** encrypting | A restart, restored backup, or second server reissues numbers |
| A record ID | That ID is encrypted exactly once per key | An update re-encrypts under the same ID |

For random nonces, use the pair estimate. With $2^{32}$ messages and 12-byte nonces, the chance of any repeat is about $2^{63} / 2^{96} = 2^{-33}$, under one in 8 billion. With only 4 random bytes, just 10,000 messages already give about a 1.2% chance.

#### Ways counter blocks collide even with "different" starting values

- **Overlapping ranges.** Code uses a message number as the whole 16-byte starting block and adds 1 per block. Message 7 (three blocks) uses 7, 8, 9. Message 8 uses 8, 9, 10. Blocks 8 and 9 are reused. Separate nonce and counter fields prevent this.
- **Ambiguous joining.** Joining the text forms of nonce `1` and counter `12` gives `112`; so does nonce `11` with counter `2`. Use fixed-width fields.
- **Counter overflow.** A 4-byte counter covers $2^{32}$ blocks, or 64 GiB (binary gigabytes) per message. Code that wraps back to 0 reuses keystream. Fail closed by refusing longer messages.

#### What CTR does not do

`ctr_xor` does not check whether its input is genuine. With the wrong key, the wrong nonce, or a ciphertext damaged in storage, it still returns bytes and raises no cryptographic error. **Encryption does not guarantee integrity.** A successful decrypt call is not evidence that the data is what the sender wrote. Where alteration matters, bare CTR is not enough; a separate integrity protection is required.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build it unaided  
> You are given `enc8(key, block)`, which encrypts **8-byte** blocks. A counter block is a 6-byte nonce followed by a 2-byte counter. The caller supplies the nonce.
>
> Write `encrypt` and `decrypt`, failing closed on bad inputs. Then state:  
> (a) the maximum message length,  
> (b) the ciphertext length and number of block calls for 21 bytes, and  
> (c) what the caller must guarantee.

> [!check]- Answer & Why
>
> 
>
```python
def ctr8(enc8, key, nonce, data):
    if len(nonce) != 6:
        raise ValueError("nonce must be 6 bytes")
    if len(data) > 8 * 2**16:
        raise ValueError("message too long")
    out = bytearray()
    for i in range(len(data)):
        if i % 8 == 0:
            stream = enc8(key, nonce + (i // 8).to_bytes(2, "big"))
        out.append(data[i] ^ stream[i % 8])
    return bytes(out)

def encrypt(enc8, key, nonce, plaintext):
    return ctr8(enc8, key, nonce, plaintext)

def decrypt(enc8, key, nonce, ciphertext):
    return ctr8(enc8, key, nonce, ciphertext)
```
>
> (a) $2^{16} \times 8 = 524{,}288$ bytes, since there are $2^{16}$ counter values.  
> (b) 21 ciphertext bytes and 3 calls. Only 5 bytes of the third keystream block are used.  
> (c) The nonce is never used for a second encryption under this key.
>
> Both directions share one function because XORing with the same keystream twice restores the original.

> [!question] Problem 2: audit a new case  
> A profile service runs this each time a user **saves** their profile. The team says, "User IDs are unique, so our nonces are unique." Nightly database backups are kept.
>
> 
>
```python
def encrypt_profile(user_id, profile):
    nonce = user_id.to_bytes(12, "big")
    return ctr_xor(aes_block, KEY, nonce, profile)
```
>
> Find the flaw, say what a backup thief learns, and give a fix.

> [!check]- Answer & Why  
> **Flaw.** IDs are unique per user, but the nonce must be unique per **encryption**. Every save by one user reuses the same keystream.
>
> **Exposure.** XORing an old and a new ciphertext from two backups gives old plaintext ⊕ new plaintext over their shared length. Where the thief knows one version, they recover the matching bytes of the other. Where bytes did not change, the XOR is `00`, revealing that too.
>
> **Fix.** Generate a fresh 12-byte secure random nonce on every save and store it with the ciphertext, as `encrypt_message` does. Keeping the nonce secret would not fix reuse. Neither would a longer AES key. Previously saved ciphertexts stay exposed in existing backups, even after the code changes.

> [!question] Problem 3: transfer to a large file  
> A video is encrypted with `ctr_xor` as one message. The player jumps to byte position 1,000,005, counting from 0. Which counter block and keystream offset decrypt that byte? Must earlier blocks be processed?

> [!check]- Answer & Why  
> $1{,}000{,}005 = 62{,}500 \times 16 + 5$. Use the file's nonce followed by `00 00 F4 24` (62,500 as 4 bytes), and take keystream byte 5.
>
> No earlier block is needed. Each keystream block depends only on the key, nonce, and counter.

---

### Retention Anchors

**Decision trigger.** When you see CTR, ask: *Where does the nonce come from, and can this key ever see the same counter block again?*

**Invariants**

- Keystream = block **encryption** of nonce ‖ counter.
- Encryption and decryption are the same XOR.
- Ciphertext length equals plaintext length. The nonce is extra data carried beside it.
- One key, one counter block, one encryption.

| Error trap | Correction |
| --- | --- |
| "The nonce must be secret." | It is public and must not repeat. |
| "Add PKCS#7 padding." | Trim the keystream instead. |
| "AES-256 makes reuse safe." | Reuse cancels the keystream without needing the key. |
| "IDs are unique, so we are fine." | Check whether one ID is ever encrypted twice. |
| "It decrypted, so it is genuine." | CTR performs no integrity check. |
