## Designs That Reduce Nonce Risk

### Advance Organizer

You already know two ways to satisfy the **unique (key, nonce) invariant**, which says one key must never seal two different messages with the same nonce. You can **count** (and protect the counter's saved state), or you can pick **random 96-bit nonces** (and cap the number of messages per key).

Both can fail in production. This unit adds two designs that change the risk in different ways, so always ask two separate questions:

1. **How likely** is a repeated nonce?
2. **What does it cost** if one happens anyway?

**Refreshers**

- **AEAD** (authenticated encryption with associated data): `seal(key, nonce, plaintext, AAD)` returns ciphertext plus a tag, and `open` returns the plaintext only if the ciphertext, tag, nonce and AAD all check out.
- **Birthday budget:** the chance that random nonces collide is about (number of message pairs) ÷ (number of possible nonces), so random 96-bit nonces are capped at $2^{32}$ messages per key.

#### The broken service

This code stores medical notes. The service runs on a virtual machine (VM) that operators sometimes snapshot and later restore.

```python
counter = load_counter_from_local_disk()

def save_note(record_id, note_bytes):
    global counter
    counter += 1
    write_local_disk(counter)
    nonce = counter.to_bytes(12, "big")          # 12 bytes = 96 bits
    aad = encode_fields("note", record_id)       # length-prefixed fields
    blob = aes_128_gcm_seal(KEY, nonce, note_bytes, aad)
    db.put(record_id, nonce + blob)              # database is NOT on this VM
```

A snapshot is taken at counter 41,000. The service runs on to 41,500, then the VM is restored. The disk goes back to 41,000, but the database and `KEY` stay as they were. The next 500 saves reuse nonces 41,001 to 41,500 on different notes.

> [!question] Entry Prediction  
> Three teammates each propose a patch. After the same snapshot restore, which patches stop an attacker who reads the database from learning the XOR of two different notes?
>
> - **A:** Use AES-256-GCM in place of AES-128-GCM.
> - **B:** Use XChaCha20-Poly1305, an AEAD with a 24-byte nonce, with `counter.to_bytes(24, "big")`.
> - **C:** Use AES-GCM-SIV, a "misuse-resistant" AEAD, with the same 12-byte counter.
>
> Commit to an answer before reading on.

> [!check]- Answer & Why  
> **Only C.**
>
> - **A fails.** A longer key makes guessing the key harder. Nobody is guessing the key here. The same (key, nonce) still produces the same keystream, so key length alone does not determine security.
> - **B fails.** The number 41,001 written in 24 bytes is still the number 41,001. The nonce repeats exactly as before.
> - **C works.** The counter still repeats, but in AES-GCM-SIV the keystream also depends on the message, so two different notes get different keystreams.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete bytes

Two tiny notes, `PAY` and `RUN`, are sealed under the same key and nonce. The keystream bytes below are made up for illustration.

**Ordinary AES-GCM: one (key, nonce) gives one keystream**

|  | byte 1 | byte 2 | byte 3 |
| --- | --- | --- | --- |
| `PAY` | 50 | 41 | 59 |
| keystream | A7 | 13 | C4 |
| ciphertext 1 | F7 | 52 | 9D |
| `RUN` | 52 | 55 | 4E |
| **same** keystream | A7 | 13 | C4 |
| ciphertext 2 | F5 | 46 | 8A |
| ciphertext 1 XOR ciphertext 2 | **02** | **14** | **17** |
| `PAY` XOR `RUN` | **02** | **14** | **17** |

The keystream cancels itself out, so the attacker gets the XOR of the two plaintexts.

**AES-GCM-SIV: different messages give different keystreams**

|  | byte 1 | byte 2 | byte 3 |
| --- | --- | --- | --- |
| ciphertext 1 (keystream A7 13 C4) | F7 | 52 | 9D |
| ciphertext 2 (keystream 3B E8 71) | 69 | BD | 3F |
| ciphertext 1 XOR ciphertext 2 | 9E | EF | A2 |

Nothing cancels. The result is not `PAY` XOR `RUN`.

#### Step 2: Picture the dependency

```mermaid
flowchart TD
    subgraph G["AES-GCM: keystream ignores the message"]
        A["key + nonce"] --> B["keystream"]
        B --> C["XOR with plaintext gives ciphertext"]
    end
    subgraph S["AES-GCM-SIV: keystream depends on the message"]
        D["key + nonce"] --> E["fresh keys for this nonce"]
        E --> F["tag"]
        P["plaintext + AAD"] --> F
        F --> H["keystream starts from the tag"]
        H --> I["XOR with plaintext gives ciphertext"]
    end
```

**SIV** stands for **synthetic initialization vector**: the starting value for the keystream is *synthesized* from the message, not taken from the nonce alone.

#### Step 3: The abstract rule

> Under one key, a nonce design can **lower the chance** of a repeat, or **limit the damage** of a repeat. Neither removes the need for fresh nonces.

| Design | Where uniqueness comes from | If a repeat happens anyway |
| --- | --- | --- |
| AES-GCM with counter | Saved state and a unique writer identity | XOR of plaintexts leaks, and forgery protection breaks |
| AES-GCM with random 12 bytes | Chance, within a message budget | Same as above |
| XChaCha20-Poly1305 with random 24 bytes | Chance, in a far larger space | XOR of plaintexts leaks, and forgeries become possible under that nonce |
| AES-GCM-SIV with a fresh nonce | Counter or randomness, as above | Only reveals whether the sealed inputs were identical |

---

### First-Principles Mechanism & Misconceptions

#### Extended-nonce AEAD: XChaCha20-Poly1305

An **extended-nonce AEAD** accepts a nonce long enough that random choice is comfortable. XChaCha20-Poly1305 takes 24 bytes (192 bits).

It is a wrapper around ChaCha20-Poly1305, which only accepts 12 bytes. A function called HChaCha20 mixes the main key with the first 16 nonce bytes to make a **subkey**, a one-off key used in place of the main one. The other 8 nonce bytes, with 4 zero bytes in front, form the inner 12-byte nonce.

```mermaid
flowchart LR
    K["main key, 32 bytes"] --> H["HChaCha20"]
    N1["nonce bytes 1 to 16"] --> H
    H --> SK["subkey, 32 bytes"]
    N2["nonce bytes 17 to 24"] --> IN["4 zero bytes + 8 bytes = inner nonce"]
    SK --> C["ChaCha20-Poly1305"]
    IN --> C
    M["plaintext + AAD"] --> C
    C --> O["ciphertext + tag"]
```

**Why this works:** two messages share a keystream only if they share both the subkey *and* the inner nonce. In practice that requires all 24 bytes to match.

**What it buys** for $2^{32}$ messages (about $2^{63}$ pairs):

$$
\text{96-bit: } \frac{2^{63}}{2^{96}} = 2^{-33} \qquad \text{192-bit: } \frac{2^{63}}{2^{192}} = 2^{-129}
$$

**What it does not buy:** any protection once all 24 bytes repeat.

On standards status, XChaCha20-Poly1305 is widely implemented, but its IETF draft lapsed without becoming an RFC. Check whether your compliance rules allow it. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-irtf-cfrg-xchacha/03/)

#### Misuse-resistant AEAD: AES-GCM-SIV

A **nonce-misuse-resistant AEAD** still keeps most of its protection when the caller breaks the nonce rule. Sealing works in three steps:

1. **Key + nonce → fresh keys.** One key is for authentication and one for encryption.
2. **Authentication key + nonce + AAD + plaintext → tag.** The last operation is a block cipher encryption.
3. **Tag → keystream.** The tag sets the starting counter block.

**Why secrecy survives:** change any byte of the plaintext or AAD and the tag changes, so the keystream changes.

**Why forgery protection survives:** recall what broke in GCM. Its tag is (a value computed with the per-key authentication subkey) XOR (a per-nonce mask). XOR two tags from the same nonce, the mask cancels, and the attacker can solve for the subkey. In AES-GCM-SIV the tag is the *output of a block cipher*, not an XOR with a mask, so there is nothing to cancel.

**Residual equality leakage** is what still leaks. Sealing has no other source of variation, so the same key, nonce, AAD and plaintext give byte-for-byte the same output. An observer learns "these two were identical." Message length is visible too, as with the other designs.

**Costs and limits**

- Sealing reads the plaintext twice (once for the tag, once to encrypt), so it cannot emit ciphertext while the data is still arriving. The specification puts sealing speed at roughly two thirds of AES-GCM. [rfc-editor](https://www.rfc-editor.org/rfc/rfc8452)
- Opening must decrypt before it can recompute the tag. This differs from the "verify before decrypt" order you learned for Encrypt-then-MAC. The safety rule becomes: **release no plaintext until the tag matches**.
- Resistance has bounds. The safe number of messages per key shrinks as nonces are repeated more often. [rfc-editor](https://www.rfc-editor.org/rfc/rfc8452)

#### Choosing a design

The default collision target here is at most $2^{-32}$ per key.

```mermaid
flowchart TD
    Q1{"Can every writer keep a unique identity and a counter that never rolls back?"}
    Q1 -->|yes| A["Counter nonce with AES-GCM or ChaCha20-Poly1305"]
    Q1 -->|no| Q2{"Is a secure random generator reliable here?"}
    Q2 -->|no| D["AES-GCM-SIV, accept equality leakage"]
    Q2 -->|yes| Q3{"At most 2^32 messages per key, reliably enforced?"}
    Q3 -->|yes| B["Random 12-byte nonce"]
    Q3 -->|no| C["XChaCha20-Poly1305 with random 24-byte nonce"]
```

This is a starting point, not a law. Platform support, speed and compliance rules can change the choice.

#### Worked Example 1: many short-lived writers

**Requirement:** hundreds of short-lived cloud function instances encrypt uploads under one shared key. There is no shared durable counter. Expect up to $2^{40}$ messages under that key.

| Step | Decision | Why |
| --- | --- | --- |
| 1 | Reject a counter | Instances appear and vanish, so none has a stable identity or saved state. |
| 2 | Reject random 96-bit | Pairs are about $2^{79}$, so the chance is $2^{79}/2^{96} = 2^{-17}$. That misses the $2^{-32}$ target. |
| 3 | Choose XChaCha20-Poly1305 | The chance is $2^{79}/2^{192} = 2^{-113}$. |
| 4 | Draw all 24 bytes from a secure random generator per seal | The calculation in step 3 holds only if all 192 bits are random. |
| 5 | Store the nonce beside the ciphertext and bind context in AAD | `open` needs the nonce, and AAD stops ciphertexts being swapped between records. |

**If a repeat happens:** that pair is fully exposed. The design relies on making repeats very unlikely.

#### Worked Example 2: cloned appliances

**Requirement:** a device image is cloned many times. Clones may start with identical saved state and, on this hardware, identical random output. All clones hold the same key. They seal small configuration secrets that are rarely written.

| Step | Decision | Why |
| --- | --- | --- |
| 1 | Reject a counter | Cloning copies the counter and the writer identity. |
| 2 | Reject relying on randomness | Clones may draw the same "random" nonce, however long it is. |
| 3 | Choose AES-GCM-SIV | Repeats are plausible, so the cost of a repeat must be small. |
| 4 | Still generate a random nonce per seal | It helps whenever the generator does behave. |
| 5 | Put device serial, setting name and version in AAD | Different context gives a different tag and keystream, even for equal secrets. |

Step 5 helps only if the serial really differs between clones, for example if it is read from hardware.

#### Faded Example: a regional ledger

**Requirement:** three regions each run one writer. All share one key and seal about $2^{20}$ rows per day. Each writer has a durable database for reserving counter ranges.

**Given, step 1:** counting is possible, so use a counter design with AES-GCM.

> [!question] Step 2: your turn  
> What nonce layout stops the three regions from colliding?

> [!check]- Answer & Why  
> Use a fixed field plus a counter, for example 4 bytes of writer identity and 8 bytes of counter. Each region's nonces live in a separate slice of the space, so no coordination between regions is needed. Each identity must belong to exactly one live writer.

> [!question] Step 3: your turn  
> Operators restore one region's reservation database from last night's backup. What happens, and what must the recovery procedure do?

> [!check]- Answer & Why  
> The record of reserved ranges rolls back, so the writer hands out used counters again. With AES-GCM this leaks plaintext XORs and breaks forgery protection. Recovery must not resume on the old values. Switch to a new key, or assign a writer identity never used under this key. Storing reservations where the backup restore cannot roll them back also works.

#### Misconception 1: "A misuse-resistant mode makes nonces unnecessary"

> [!question] Predict  
> A developer uses AES-GCM-SIV with a nonce of 12 zero bytes for a `test_result` column. Values are `POSITIVE` or `NEGATIVE`, and the AAD is just the column name. What can a database thief learn?

> [!check]- Answer & Why  
> **Refute:** nonce, AAD and key are the same on every row, so every `POSITIVE` row is byte-identical, and so is every `NEGATIVE` row. The thief sees the whole column split into two groups. Learning one real value (their own, say) labels every row. An attacker who can submit chosen values can also win the indistinguishability game: seal `POSITIVE` once, then compare.
>
> **Repair:** generate a fresh nonce for every seal and bind the row ID in AAD. Treat misuse resistance as a safety net for accidents, not as the plan.

The specification itself still advises drawing nonces at random. [rfc-editor](https://www.rfc-editor.org/rfc/rfc8452)

#### Misconception 2: "A longer nonce makes reuse harmless"

> [!question] Predict  
> A service uses XChaCha20-Poly1305 with `nonce = sha256(record_id)[:24]`. A user edits their record. What happens?

> [!check]- Answer & Why  
> **Refute:** the record ID is unchanged, so the nonce is unchanged. That gives the same subkey, the same inner nonce and therefore the same keystream. The old and new ciphertexts XOR to the XOR of the old and new plaintexts. The Poly1305 authentication key is also repeated, so an attacker holding both versions can generally work it out and forge messages under that nonce.
>
> **Repair:** draw 24 fresh random bytes on each seal and store them with the ciphertext. Keep `record_id` in the AAD, where it belongs.

A hash output *looks* random, but the same input always gives the same output. Length lowers the chance of **accidental** collisions only.

---

### Contrasting Cases

All four cases seal an edited record under the same key.

| Case | Code | Verdict | Deciding feature |
| --- | --- | --- | --- |
| Example 1 | XChaCha with `random_bytes(24)` | Sound | 192 fresh bits per seal |
| Example 2 | AES-GCM-SIV with `random_bytes(12)` | Sound, within its limits | Fresh nonce, plus a safety net |
| Softened mistake | AES-GCM-SIV with `sha256(record_id)[:12]` | Leaks equality across versions | Repeats on every edit, but only identical values show |
| **Non-example** | XChaCha with `sha256(record_id)[:24]` | Broken | Repeats on every edit, at full cost |

> [!question] Spot the flaw  
> A reviewer sees `nonce = random_bytes(8) + bytes(16)` passed to XChaCha20-Poly1305, with about $2^{32}$ messages per key. The author says, "It is a 192-bit nonce." Is it safe?

> [!check]- Answer & Why  
> No. The 16 zero bytes never vary, so only $2^{64}$ distinct nonces are possible. Pairs are about $2^{63}$, and $2^{63}/2^{64} = 1/2$. This ratio is only a rough estimate when it is this large, but it shows a collision is a serious prospect. What counts is how many values the nonce can actually take, not how long the field is.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why does a repeated nonce in AES-GCM-SIV not reveal the XOR of two different plaintexts?

> [!check]- Answer & Why  
> The keystream starts from the tag, and the tag is computed from the plaintext and AAD as well as the key and nonce. Different inputs give different tags and so different keystreams, which do not cancel when the ciphertexts are XORed.

> [!question] 2. Discrimination  
> Under one XChaCha20-Poly1305 key, which pair of nonces causes keystream reuse?
>
> - **X:** same first 16 bytes, different last 8
> - **Y:** different first 16 bytes, same last 8
> - **Z:** all 24 bytes the same

> [!check]- Answer & Why  
> **Only Z.** In X the subkey is shared but the inner nonces differ, which is ordinary safe use of one key. In Y the inner nonces match but the subkeys differ. Reuse needs both to match.

> [!question] 3. Novel transfer  
> Battery sensors each hold their own key. Power can fail at any moment, their storage sometimes rolls back, and their randomness right after startup is poor. They send short readings. Choose a design, and state exactly what leaks if a nonce repeats.

> [!check]- Answer & Why  
> **AES-GCM-SIV.** Neither counting nor randomness can be trusted, so reduce the cost of a repeat. Still vary the nonce as well as the device allows, and put the device ID and any sequence number or timestamp in the AAD.
>
> On a repeat, an observer learns whether two seals had identical plaintext *and* AAD, along with message lengths. For readings with few possible values, that can matter. If it is unacceptable, the hardware or storage must be fixed. A longer nonce would not help.

> [!question] 4. Spiral link: counting pairs  
> A key will seal $2^{44}$ messages. Estimate the collision chance for random 96-bit and random 192-bit nonces.

> [!check]- Answer & Why  
> Pairs are about $(2^{44})^2/2 = 2^{87}$. For 96 bits the chance is $2^{87-96} = 2^{-9}$, about 1 in 512, which is unacceptable. For 192 bits it is $2^{87-192} = 2^{-105}$. Pairs grow with the *square* of the message count, which is why a modest-looking volume exhausts 96 bits.

> [!question] 5. Spiral link: forgery  
> A colleague says, "Nonce reuse in AES-GCM only hurts secrecy. The tag still protects integrity." Correct them, and say whether the same flaw applies to AES-GCM-SIV.

> [!check]- Answer & Why  
> Reuse also breaks forgery protection. XORing two tags made with the same nonce cancels the mask and leaves an equation in the authentication subkey, which can lead to accepted forgeries. This applies even if only the AAD differed.
>
> AES-GCM-SIV does not have this cancellation, because its tag comes out of a block cipher and its authentication key is derived per nonce.

---

### Retention Anchors

**Primitives**

- **Counter:** unique only while state and writer identity are right.
- **Random 96-bit:** budget of $2^{32}$ messages per key.
- **XChaCha20-Poly1305:** 24-byte nonce. A repeat is still a full break of that pair.
- **AES-GCM-SIV:** keystream depends on the message. A repeat reveals equality.

**Causal edges**

- Longer random nonce → more possible values → lower collision chance.
- Same XChaCha key and full nonce → same keystream → XOR leakage and forgery.
- Plaintext or AAD changes → SIV tag changes → keystream changes.
- Identical key, nonce, AAD and plaintext → identical SIV output → **residual equality leakage**.

**Refuted**

- ✗ "Misuse-resistant means no nonce needed." A fixed nonce exposes which messages are equal.
- ✗ "A long nonce makes reuse harmless." It only makes accidental reuse rarer.
- ✗ "A bigger key would fix it." Key length does nothing against keystream reuse.
- ✗ "Encrypted means unforgeable." One reused GCM nonce can undo that.
