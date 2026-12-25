## AES as a Black Box

### Advance Organizer

This unit starts your toolbox of standard parts. You will treat **AES** (Advanced Encryption Standard, published by the US standards body NIST in 2001) as a sealed box: you learn what goes in, what comes out and what it promises, not its internal steps.

**Refresher:** data can be handled in fixed-size blocks with unambiguous field boundaries, and a secret key must be unpredictable bytes from a cryptographically secure random generator.

Here is the problem. A service hands each logged-in client a "ticket", which the client sends back in a request header.

```python
# BROKEN. "AES encrypts it, so nobody can read or change it."
def seal_ticket(key, ticket):
    return aes_encrypt_block(key, ticket)

def open_ticket(key, sealed):
    return aes_decrypt_block(key, sealed)   # result is trusted as-is
```

`aes_encrypt_block` and `aes_decrypt_block` are stand-in names for the bare box, with nothing added around it. By the end of this unit you can say exactly what this code gets wrong.

> [!question] Entry Prediction  
> The service seals `ROLE=user;ID=042` and then `ROLE=user;ID=043` with the same key. The characters `2` and `3` differ by **one bit**.
>
> 1. How many of the 16 output bytes differ: one, about half, or nearly all?
> 2. If it seals `ROLE=user;ID=042` a second time, is the output new or the same?

> [!check]- Answer & Why
>
> 1. **Nearly all.** In the real run below, 15 of 16 bytes differ. AES mixes every input bit into the whole output block.
> 2. **The same, byte for byte.** The box takes a key and a block, and nothing else. It keeps no memory and adds no chance, so identical inputs give identical outputs.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, watch the real box

A **block cipher** is a box that takes a secret key and a block of one fixed size, and returns a scrambled block of the same size. The readable input is the **plaintext** (P), and the scrambled output is the **ciphertext** (C). AES is a block cipher whose block is always **16 bytes (128 bits)**.

The key below is the bytes `00 01 02 … 0f`. It is for demonstration only, since anyone could guess it.

[Verified] These values come from running AES-128 (AES with a 16-byte key).

| Run | Plaintext | Key | Ciphertext |
| --- | --- | --- | --- |
| 1 | `ROLE=user;ID=042` | demo | `33460d24f6f689b305324cef83e148ef` |
| 2 | `ROLE=user;ID=042` | demo | `33460d24f6f689b305324cef83e148ef` |
| 3 | `ROLE=user;ID=043` | demo | `63e15cd3de3921336fa84ca106171b98` |
| 4 | `ROLE=user;ID=042` | demo, last bit flipped | `f8025ed75c085f3581e4c8196378 5f91` |

- **Runs 1 and 2:** same key and same block give the same output. This is **determinism under a fixed key**.
- **Runs 1 and 3:** one input bit changed, and 60 of the 128 output bits changed.
- **Runs 1 and 4:** one key bit changed, and 68 of the 128 output bits changed.

This spreading of a tiny change across the whole output is called the **avalanche effect**. Expect *roughly* half the bits to change, not exactly 64, and you cannot tell in advance which ones. One byte (`4c`) matches between runs 1 and 3 by coincidence.

#### Step 2: Representational, shrink the box

Imagine a toy cipher with 2-bit blocks, so only four blocks exist. Each key selects a different shuffled lookup table.

| Input | Output under key A | Output under key B |
| --- | --- | --- |
| `00` | `10` | `01` |
| `01` | `00` | `11` |
| `10` | `11` | `00` |
| `11` | `01` | `10` |

No output appears twice within a column. That is why you can read a column backwards: under key A, output `11` came from input `10`.

AES has the same shape with $2^{128}$ rows. No table that large is stored; AES computes each entry from the key when asked.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 232" role="img" font-family="sans-serif" font-size="14">  
<title>AES block operation in both directions (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="20" y="20" width="150" height="44" rx="6" /><rect x="245" y="20" width="150" height="44" rx="6" /><rect x="470" y="20" width="150" height="44" rx="6" />  
<rect x="245" y="96" width="150" height="40" rx="20" />  
<rect x="20" y="168" width="150" height="44" rx="6" /><rect x="245" y="168" width="150" height="44" rx="6" /><rect x="470" y="168" width="150" height="44" rx="6" />  
<g marker-end="url(#aesarrow)"><path d="M170 42H243" /><path d="M395 42H468" /><path d="M320 96V66" /><path d="M320 136V166" /><path d="M470 190H397" /><path d="M245 190H172" /></g>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="95" y="47">P: 16 bytes</text><text x="320" y="47">AES encrypt</text><text x="545" y="47">C: 16 bytes</text>  
<text x="320" y="121">same secret key K</text>  
<text x="95" y="195">P: 16 bytes</text><text x="320" y="195">AES decrypt</text><text x="545" y="195">C: 16 bytes</text>  
<text x="320" y="229" font-size="12">AES as a keyed two-way box (svg_diagram)</text>  
</g>  
</svg>

#### Step 3: Abstract, the invariant rules

Write $E_K$ for "encrypt under key K" and $D_K$ for "decrypt under key K". For every 16-byte block P:

$$
D_K(E_K(P)) = P
$$

That is a **keyed reversible mapping of 16-byte blocks**:

- **Keyed:** the key selects which mapping you get.
- **Reversible:** under one key, two different inputs never collide.
- **Fixed size:** 16 bytes in, 16 bytes out.
- **Deterministic:** the same K and P always give the same C.

### First-Principles Mechanism & Misconceptions

#### Why it behaves this way

Reversibility is required so that the key holder can get the data back. Scrambling is required so that the output does not reveal the input or the key. AES is designed so that, without the key, its mapping looks like a randomly shuffled table. That is a heavily tested assumption, not a mathematical proof.

Recall the home-made XOR cipher: one known plaintext and ciphertext pair exposed its repeating key. For full AES, no publicly known attack makes recovering the key from such pairs practical.

Guessing the key is hopeless too. A 16-byte key has $2^{128} \approx 3.4 \times 10^{38}$ possibilities. At an assumed $10^{12}$ guesses per second, trying them all takes about $10^{19}$ years. This holds only if the key was generated unpredictably.

AES also accepts 24-byte and 32-byte keys (AES-192, AES-256). **The block stays 16 bytes.**

#### Misconception 1: "AES safely encrypts a message of any length"

> [!question] Predict  
> `open_ticket` works for `ROLE=user;ID=042`. What happens when the service seals `ROLE=admin;ID=042`?

> [!check]- Answer & Why  
> **Refute:** the new ticket is 17 bytes, so it does not fit. The box accepts exactly 16.
>
> **Repair:** "AES protects one 16-byte block." A longer message needs extra rules for how to cut it up, how to handle leftover bytes and how to combine the results. AES supplies none of those rules. A badly chosen rule can leak information even though AES itself is sound. You will study such rules separately.

#### Misconception 2: "Encrypting the same block twice gives different outputs"

Runs 1 and 2 refute this. **Repair:** equal key plus equal block means equal ciphertext, today, next year and on another server. So if a database stores single AES blocks under one key, a reader without the key can still see which records hold the same 16 bytes.

#### Misconception 3: "It's encrypted, so nobody can change it"

**Worked example.** A client changes the first ciphertext byte of its ticket from `33` to `32` (one bit) and sends it back.

| Step | What happens | Why |
| --- | --- | --- |
| 1 | The box accepts the input | It is still 16 bytes |
| 2 | Decryption raises no error | Every 16-byte block has some decryption |
| 3 | The result is `ef83bce60e6baebb8fe8372a7e257f7c` | A one-bit input change scrambles the whole output (75 bits differ from the original) |
| 4 | `open_ticket` returns it as trusted | Nothing compares it with what was sealed |

The attacker did not get to *choose* the result. But the service did not *detect* the change either. Confidentiality (hiding content) is not integrity (detecting changes).

A later parser might reject those bytes, but only because they happen to look wrong. A field where any value is acceptable, such as a 16-byte random-looking account number, would pass. HTTPS does not repair this: the pipe protects bytes in transit from outsiders, while the client at its end can send any bytes it likes.

A longer key does not repair it either. AES-256 has the same block size, the same determinism and the same lack of a change check. **Key length alone does not determine security.**

> [!question] Faded example  
> Use the toy table. A server seals block `10` under key B. A misconfigured second server opens it with key A. Fill in:
>
> 1. Ciphertext sent: ____
> 2. Block the second server recovers: ____
> 3. Does an error occur, and why?

> [!check]- Answer & Why
>
> 1. `00`, from row `10`, column B.
> 2. `01`, because under key A output `00` comes from input `01`.
> 3. **No.** Every output in column A has an input, so a wrong key still returns a block. Fail-closed code around the box never triggers, because the box reports nothing to act on.
>
> Real AES behaves the same way: decrypting run 1's ciphertext with run 4's key returns `8695f842a5e9f3ed2dafd2c1de8d34ba`, with no error.

### Contrasting Cases

| Case | Secret key? | Reversible? | Flip 1 input bit | Block cipher? |
| --- | --- | --- | --- | --- |
| **Example:** AES-128 on one block | Yes, 16 bytes | With the key | About half of 128 output bits change | Yes |
| **Example:** AES-256 on one block | Yes, 32 bytes | With the key | About half of 128 output bits change | Yes |
| **Non-example:** repeating-key XOR | Yes | With the key | Exactly 1 output bit changes | No: broken home-made scheme |
| **Non-example:** Base64 | No | By anyone | A small, predictable part changes | No: keyless encoding |

The XOR row shows that "has a key and can be reversed" is not enough. A sound block cipher must also resist working backwards from examples, and XOR with a repeated key does not.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: state AES's block size, its inputs and output, and the two facts that follow from "same key, same block" and "one input bit changed".

> [!check]- Answer & Why  
> The block is 16 bytes. A key and a 16-byte block go in, and a 16-byte block comes out. The same key and block give the same output, because nothing else influences the box. One changed input bit changes roughly half the output bits, because AES mixes each input bit throughout the block.

> [!question] 2. Discrimination  
> Which claims are true?  
> a. AES-256 can encrypt a 32-byte message in one block operation because its key is 32 bytes.  
> b. Under one key, two different blocks can never produce the same ciphertext.  
> c. A successful decryption shows that the ciphertext was not altered.

> [!check]- Answer & Why
>
> - **a is false.** Key size and block size are separate. The block is 16 bytes.
> - **b is true.** If two inputs shared an output, decryption could not know which one to return.
> - **c is false.** Any 16-byte block decrypts "successfully".

> [!question] 3. Novel transfer  
> A water utility stores each household's status as one 16-byte block under a single AES key, for example `STATUS:DELINQUNT`. An insider can read and overwrite the database but has no key. What can they learn, and what can they damage without being detected by AES?

> [!check]- Answer & Why  
> **Learn:** which households share a status, because equal blocks give equal ciphertexts. If the insider knows their own household's status, they can recognize every other household whose stored value matches it.
>
> **Damage:** they can overwrite a stored value with 16 arbitrary bytes. Decryption returns some block without complaint. The application might reject the nonsense, but AES itself detects nothing.

> [!question] 4. Spiral link: framing  
> A service builds a block as `"PARKING-PASS:" + user + zone`. User `12` in zone `3` and user `1` in zone `23` both give 16 bytes. Does AES separate them?

> [!check]- Answer & Why  
> **No.** Both produce the identical block `PARKING-PASS:123`, so AES produces identical ciphertexts. The ambiguity arose *before* encryption. Fix the layout with fixed-width or length-prefixed fields that still fit the block, or reject values that do not fit.

> [!question] 5. Spiral link: XOR cipher  
> An attacker obtains one 16-byte plaintext and its ciphertext. Compare what follows for a 16-byte repeating-key XOR and for AES-128.

> [!check]- Answer & Why  
> **XOR:** `plaintext XOR ciphertext` is the key, because the plaintext cancels itself out. Every message under that key is then exposed.
>
> **AES:** the attacker knows that one pair, and will recognize that ciphertext if it appears again, but has no practical known way to compute the key or decrypt other blocks.

### Retention Anchors

**Primitives**

- AES: a secret key plus a **16-byte** block gives a 16-byte block.
- Keys are 16, 24 or 32 bytes. The block size never changes.

**Causal edges**

- Reversible → under one key, different inputs give different outputs.
- Deterministic → equal inputs are visible as equal outputs.
- Avalanche effect → a one-bit change in input or key changes about half the output bits.
- Every block decrypts to something → no built-in detection of changes or wrong keys.

**Refuted**

- ~~AES alone handles any message length.~~ It handles exactly one block.
- ~~The same block encrypts differently each time.~~ Under one key it never does.
- ~~Encrypted means unchangeable.~~ Secrecy is not integrity.
- ~~A longer key fixes the design.~~ It does not change what the box leaves undone.
