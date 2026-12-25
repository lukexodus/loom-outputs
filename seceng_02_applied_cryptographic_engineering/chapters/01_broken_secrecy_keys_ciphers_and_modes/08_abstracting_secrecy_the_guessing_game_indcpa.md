## Abstracting Secrecy: The Guessing Game (IND-CPA)

### Advance Organizer

You have seen three ways to encrypt data longer than one block:

- **ECB (ch01.it05):** each block is encrypted on its own, so equal plaintext blocks show up as equal ciphertext blocks.
- **CBC (ch01.it06):** each plaintext block is XORed with the previous ciphertext block, starting from an IV, and PKCS#7 padding fills the last block.
- **CTR (ch01.it07):** the block cipher encrypts counter blocks to make a keystream, which is XORed with the plaintext.

"The ciphertext looks random" is not a test you can apply in a design review. This unit gives you one that a scheme either passes or fails. It covers **secrecy only**. Detecting tampering is a separate problem, taken up next.

> [!question] Entry Prediction  
> A clinic stores each lab outcome, `"positive"` or `"negative"`, in an encrypted database column.
>
> 
>
```python
KEY = load_key()          # 32 random bytes from a secure generator
FIXED_IV = bytes(16)      # sixteen zero bytes

def encrypt_outcome(value: str) -> bytes:
    padded = pkcs7_pad(value.encode("utf-8"))
    return aes_cbc_encrypt(KEY, FIXED_IV, padded)
```
>
> A contractor can read the database but has no key. They can also create a test patient in the app and enter that patient's outcome. Can they learn Maria's outcome?
>
> **A.** No, because AES-256 has $2^{256}$ possible keys.  
> **B.** Only if they first recover the key.  
> **C.** Yes, using one test record.

> [!check]- Answer & Why  
> **C.** The contractor enters `"positive"` for the test patient and compares the stored bytes with Maria's. Equal bytes mean Maria is positive, and different bytes mean she is negative.
>
> The key is the same, the IV is the same, and AES gives the same output for the same input. The attack never searches for the key, so key length does not help. A long key protects against **guessing the key**, not against a design that leaks without it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (the attack on the clinic)

The byte values below are made up for illustration.

| Row | Who chose the value? | Stored ciphertext (first bytes) |
| --- | --- | --- |
| Maria | the clinic (secret) | `9f2c 41d8 07ba …` |
| Test patient | the contractor: `"positive"` | `9f2c 41d8 07ba …` |

**Worked example**

| Step | Action | Why it works |
| --- | --- | --- |
| 1 | List what the attacker can do: read ciphertexts and get chosen values encrypted. | As in ch01.it01, name the attacker before judging the algorithm. |
| 2 | List the possible secrets: two words. | Real fields often have very few possible values. |
| 3 | Have the app encrypt one candidate. | The app applies the secret key on the attacker's behalf. |
| 4 | Compare with Maria's bytes. | Encryption here is deterministic, so equal inputs give equal outputs. |

The contractor is a **chosen-plaintext attacker**: someone who can get messages of their choosing encrypted under the secret key and see the results, without ever seeing the key.

This capability is common in production. Any user-typed field that is stored encrypted can give it, and so can a username placed inside an encrypted cookie.

#### Step 2: Representational (the attack as a game)

To test any scheme, we give the attacker the best reasonable setup and ask one small question. This is an **indistinguishability game**: can the attacker tell which of two messages was encrypted?

There are two players. The **challenger** is a referee who holds the key. The **attacker** tries to guess a secret coin flip $b$, which is 0 or 1.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant C as Challenger (key K, coin b)
    Note over C: Pick random key K and random bit b
    loop Before the challenge, as often as wanted
        A->>C: any message m
        C->>A: Enc(K, m)
    end
    A->>C: two messages m0 and m1 of EQUAL length
    C->>A: challenge C* = Enc(K, m_b)
    loop After the challenge, as often as wanted
        A->>C: any message m, even m0 or m1
        C->>A: Enc(K, m)
    end
    A->>C: guess b'
    Note over A,C: Attacker wins if b' equals b
```

A blind guess wins half the time, so winning half the time proves nothing. What counts is the **advantage**, meaning how far the attacker does from a coin toss:

$$
\text{advantage} = \left|\Pr[b' = b] - \tfrac{1}{2}\right|
$$

Here $\Pr[b'=b]$ is the fraction of games the attacker wins over many fresh games. Winning 50 of 100 games suggests an advantage of $0$. Winning 100 of 100 suggests $0.5$, the maximum.

#### Step 3: Abstract (the invariant)

**IND-CPA** stands for *indistinguishability under chosen-plaintext attack*.

> **Rule:** A scheme is IND-CPA secure if no attacker with a realistic computing budget can get more than a negligible advantage in this game.

*Negligible* means too small to matter in practice, such as around $2^{-64}$.

Note the asymmetry. **One** winning strategy proves a scheme insecure. Failing to find a strategy proves nothing. Positive security claims come from mathematical proofs, which rest on the assumption that AES behaves like an unpredictable keyed mapping.

---

### First-Principles Mechanism & Misconceptions

#### Why every deterministic scheme loses

Suppose encrypting the same message under the same key always gives the same ciphertext. The attacker does this:

1. Ask for the encryption of $m_0$ and call it $C_0$.
2. Submit $m_0$ and $m_1$ (different, equal length) and receive $C^*$.
3. If $C^* = C_0$, guess $0$. Otherwise guess $1$.

This wins **every** game. $m_1$ cannot also encrypt to $C_0$, because decrypting $C_0$ would then have two correct answers. The strategy never looks inside AES, so a stronger cipher or a longer key changes nothing.

#### The repair: randomized encryption

**Randomized encryption** mixes a fresh random value into every call, so one message can produce many different ciphertexts.

```python
def encrypt_outcome(value: str) -> bytes:
    iv = secure_random_bytes(16)      # new on EVERY call
    padded = pkcs7_pad(value.encode("utf-8"))
    return iv + aes_cbc_encrypt(KEY, iv, padded)   # IV is public
```

The contractor's test record now gets a different IV from Maria's, so comparing the two tells them nothing.

A random 16-byte IV can repeat, but rarely. After $2^{32}$ encryptions there are about $2^{63}$ pairs, so the chance of any repeat is about $2^{63}/2^{128} = 2^{-65}$. This counts only IV repeats. The full security limit also depends on the total number of blocks encrypted under one key.

#### Faded example: "The output changes every time, so we're fine"

A developer replaces the random IV with a counter.

```python
iv = next_counter().to_bytes(16, "big")   # ..., 41, 42, 43, ...
```

Equal values now encrypt differently. You complete the attack. Assume the app accepts any UTF-8 characters, including invisible control characters.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Submit `"positive"` and `"negative"` as $m_0, m_1$. Receive $IV^* = 41$ and $C^*$. | This is the challenge. |
| 2 | Predict that the next IV is $42$. | A counter is predictable. |
| 3 | **You:** what should the first 16-byte block of your next query be? |  |
| 4 | **You:** how do you decide $b$? |  |

> [!question] Complete steps 3 and 4  
> Recall that CBC's first block is $C_1 = \text{AES}_K(P_1 \oplus IV)$. Choose $P_1$ so that AES receives the same input it would have received if the challenge were `"positive"`.

> [!check]- Answer & Why  
> **Step 3.** Submit
>
> $$
> P_1 = \text{pad}(\texttt{''positive''}) \oplus 41 \oplus 42
> $$
>
> The app will XOR in $42$, which cancels your $42$ (XOR self-cancellation) and leaves $\text{pad}(\texttt{''positive''}) \oplus 41$.
>
> In bytes, the padded word is `positive` followed by eight `08` bytes. Since $41 \oplus 42 = 3$, only the last byte changes: `08` becomes `0B`. So you submit `positive`, then seven `08` bytes, then one `0B` byte. All are valid UTF-8. The app's padding adds a second block, which you ignore.
>
> **Step 4.** If your first ciphertext block equals the first block of $C^*$, guess $0$ (`positive`). Otherwise guess $1$. You win every time.
>
> **Why it matters:** CBC needs an IV that is **unpredictable**, not merely different each time. CTR needs only counter blocks that **never repeat**, because your plaintext never enters AES there. It is XORed with the keystream afterward.

#### Misconception 1: "Encryption hides message length"

> [!question] Predict  
> A survey answer, `"yes"` or `"no"`, is encrypted with CTR using a fresh nonce each time. The scheme is IND-CPA secure. Can someone who sees only the stored data learn the answer?

> [!check]- Answer & Why  
> **Yes.** A 3-byte ciphertext (not counting the nonce) means `"yes"`, and a 2-byte one means `"no"`.
>
> **Refute:** The game *requires* $m_0$ and $m_1$ to have equal length. The definition deliberately gives up on length, so passing it promises nothing about length. This exposure is **length leakage**.
>
> **Repair:** Pad to a fixed size *before* encrypting, with a length prefix so the padding can be removed unambiguously.
>
> 
>
```python
def pad_to_32(value: bytes) -> bytes:
    if len(value) > 31:
        raise ValueError("value too long")      # fail closed
    return bytes([len(value)]) + value + bytes(31 - len(value))
```

For an $n$-byte plaintext, not counting the stored IV or nonce:

| Mode | Ciphertext length | What leaks |
| --- | --- | --- |
| CTR | $n$ | the exact length |
| CBC with PKCS#7 | $16 \times (\lfloor n/16 \rfloor + 1)$ | the length range, in 16-byte steps |

The symbol $\lfloor n/16 \rfloor$ means $n$ divided by 16, discarding the remainder. CBC hides `"yes"` versus `"no"` (both become 16 bytes), but 15 and 16 bytes become 16 and 32.

#### Misconception 2: "IND-CPA security means tampering is detected"

> [!question] Predict  
> The clinic now uses CBC with random IVs. The contractor gains **write** access and copies Maria's whole stored value (IV and ciphertext) into Juan's row. Does decryption raise an error?

> [!check]- Answer & Why  
> **No.** The bytes are a perfectly good ciphertext under the correct key. The app decrypts them and reports Maria's outcome as Juan's. A check that the result is `"positive"` or `"negative"` also passes.
>
> **Refute:** Look at the game diagram. The attacker never hands a ciphertext to the challenger to be decrypted and accepted. A property that the game never tests is not promised. CTR makes this especially plain: its decryption is just XOR, so it returns *some* bytes for any input.
>
> **Repair:** State secrecy and tamper detection as **two separate requirements**. IND-CPA covers only the first. The next unit starts on the second.

---

### Contrasting Cases

All five use AES with a 256-bit key.

| Design | Same message twice | Winning strategy | IND-CPA? | Length shown | Catches a swapped row? |
| --- | --- | --- | --- | --- | --- |
| **Example:** CBC, fresh random IV | differs | none known | ✅ | 16-byte steps | ❌ |
| **Example:** CTR, never-repeating counter blocks | differs | none known | ✅ | exact | ❌ |
| **Non-example:** CBC, fixed IV | identical | query, then compare | ❌ | 16-byte steps | ❌ |
| **Non-example:** CBC, counter IV | differs | predict the IV and cancel it | ❌ | 16-byte steps | ❌ |
| **Non-example:** ECB | identical | compare blocks or queries | ❌ | 16-byte steps | ❌ |

The ✅ entries assume that AES is secure and that the amount of data per key stays within limits.

Two lessons follow from the table. Changing output is **necessary but not sufficient**, as the counter-IV row shows. A ✅ for IND-CPA also leaves both of the last two columns unsolved.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Describe the strategy that beats any deterministic encryption scheme. Why is it guaranteed to be right?

> [!check]- Answer & Why  
> Query $m_0$, submit $(m_0, m_1)$, and guess $0$ exactly when the challenge matches the query result. Determinism makes $\text{Enc}(K, m_0)$ repeat. Correct decryption means $m_1$ cannot produce that same ciphertext. The advantage is $0.5$, the maximum.

> [!question] 2. Discrimination  
> Which designs are IND-CPA secure?
>
> - **A.** Output is 16 fresh random bytes followed by CBC encryption using a *fixed* IV. The random bytes are never used by the cipher.
> - **B.** CBC with a fresh secure-random IV, stored in front of the ciphertext.
> - **C.** CTR whose nonce comes from a memory counter that restarts at 0 whenever the service restarts, under the same key.

> [!check]- Answer & Why  
> **Only B.**
>
> - **A** fails because the attacker ignores the first 16 bytes and compares the rest, which is still deterministic. Randomness helps only if it changes the encryption itself.
> - **B** works because each call gets an unpredictable IV. A public IV is fine.
> - **C** fails because a restart repeats counter blocks, which repeats the keystream. XORing two ciphertexts then gives the XOR of the two plaintexts.

> [!question] 3. Novel transfer  
> An insurer encrypts each claim's status with AES-256-CTR, using the claim ID as the nonce. Every claim starts as `"received"` and later becomes `"approved"` or `"rejected"`. An attacker holds an old and a new database backup.
>
> (a) Recover the new status. (b) Is the scheme IND-CPA secure when statuses can be re-saved? (c) Specify a repair and say what it still does not protect.

> [!check]- Answer & Why  
> **(a)** Each claim reuses one keystream. Compute it from the known starting value, then apply it to the new ciphertext:
>
> $$
> S = C_{\text{old}} \oplus \texttt{''received''} \qquad P_{\text{new}} = C_{\text{new}} \oplus S
> $$
>
> All three words are 8 bytes, so $S$ is long enough. This is known-plaintext recovery of the **keystream**. The AES key stays unknown, and the attacker needs no encryption queries.
>
> **(b) No.** For a given claim ID, encryption is deterministic. The attacker can request $m_0$ under that ID and compare it with the challenge.
>
> **(c)** Generate a new nonce on **every save**, not once per claim. One option is 12 secure-random bytes followed by a 4-byte block counter, with the nonce stored beside the ciphertext. This suits moderate volumes, far below $2^{32}$ saves per key. If status words can differ in length (for example `"paid"`), pad them to one fixed size.
>
> The repair does **not** detect a ciphertext that was copied from another claim or restored from an older backup.

> [!question] 4. Spiral link (ch01.it01 and ch01.it05)  
> Can an attacker who makes **no** encryption queries, but picks $m_0$ and $m_1$, beat ECB? What does this say about naming the attacker?

> [!check]- Answer & Why  
> **Yes.** Choose $m_0$ as two identical 16-byte blocks and $m_1$ as two different blocks. If the first two blocks of $C^*$ match, guess $0$. Otherwise guess $1$. This is ECB equal-block leakage written as a game strategy.
>
> It shows that ECB fails even against an attacker weaker than the full chosen-plaintext attacker. A security claim should always name the capability it assumes. "Secure against someone who only reads" and "secure against someone who can also get chosen values encrypted" are different claims.

---

### Retention Anchors

**Primitives**

- **Chosen-plaintext attacker:** gets chosen messages encrypted without seeing the key.
- **IND-CPA game:** two equal-length messages, one encrypted, guess which.
- **Randomized encryption:** fresh randomness changes the ciphertext on every call.
- **Length leakage:** ciphertext size reveals plaintext size, exactly or approximately.

**Causal edges**

- Deterministic → query and compare → loses every time.
- CBC with a predictable IV → attacker cancels it → loses.
- CTR with a repeated counter block → repeated keystream → plaintext relationships leak.
- Game requires equal lengths → no promise about length.
- Game never tests acceptance of attacker-supplied ciphertexts → no promise about tampering.

**Refuted**

- ❌ "AES-256 makes it secure." Key length does not fix a leaking design.
- ❌ "Ciphertexts differ, so it's IND-CPA." They can differ and still be predictable.
- ❌ "Encryption hides length." Pad first if length matters.
- ❌ "IND-CPA secure means unmodified." It is a secrecy property only.
