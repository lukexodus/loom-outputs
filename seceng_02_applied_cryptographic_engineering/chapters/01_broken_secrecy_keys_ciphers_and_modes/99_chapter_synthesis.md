## Chapter 1 Synthesis: Broken Secrecy: Keys, Ciphers, and Modes

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Attacker's position"] --> B["Capabilities: read, change, resend, forge"]
    B -->|read| C["Need: confidentiality"]
    B -->|change| D["Need: integrity"]
    B -->|forge| E["Need: authenticity"]
    B -->|resend| F["Need: act-only-once rule"]

    C --> G["Key: unpredictable random bytes"]
    C --> X["Home-made repeating-key XOR"]
    X --> X2["Key bytes reused: known plaintext exposes them"]
    G -->|"guessable source"| H["Attacker replays key creation"]
    G --> I["AES: deterministic, one 16-byte block"]

    I -->|"longer data"| J["Mode of operation"]
    J --> K["ECB: blocks independent"]
    J --> L["CBC: chained from an IV, padded"]
    J --> M["CTR: keystream XOR"]

    K --> K2["Equal blocks visible, blocks movable"]
    L -->|"IV predictable or repeated"| L2["Guesses testable, equality leaks"]
    M -->|"counter block repeated"| M2["Keystream cancels out"]

    X2 --> N["IND-CPA: can the attacker tell two equal-length messages apart?"]
    K2 --> N
    L2 --> N
    M2 --> N
    N --> O["Passing covers secrecy of content only"]
    O --> P["Still open: length, tampering, forgery, replay"]
    D --> P
    E --> P
    F --> P
```

### Side-by-Side Discrimination Table

**The three modes**

| Question | ECB | CBC | CTR |
| --- | --- | --- | --- |
| How it works | Each block encrypted alone | Each plaintext block XORed with the previous ciphertext block, then encrypted | Counter blocks encrypted to make a keystream, then XORed with the data |
| Extra value needed | None | IV: fresh and unpredictable | Nonce: counter blocks never repeat under one key |
| Padding | Needed for partial blocks | Needed (PKCS#7 adds 1 to 16 bytes) | Not needed |
| Signature failure | Equal blocks look equal | Predictable or repeated IV | Repeated counter block |
| Passes IND-CPA when used correctly? | No | Yes | Yes |
| Detects tampering? | No | No | No |
| When to use | Not for protecting data | Where an existing format requires it, with separate integrity protection | As a keystream building block, with separate integrity protection |

**Values that are easy to mix up**

| Value | Must be secret? | Must be unpredictable? | May repeat under one key? |
| --- | --- | --- | --- |
| Key | **Yes** | **Yes** | It *is* the key; never derive it from a guessable seed |
| CBC IV | No | **Yes** | No, use a fresh one per message |
| CTR nonce | No | Not required | **Never** in a way that repeats a counter block |

**Near-twins**

| Pair | What separates them | Failure if confused |
| --- | --- | --- |
| Repeating-key XOR vs CTR | Both XOR. XOR reuses a short key; CTR makes new keystream for each counter block. | CTR with a reused nonce brings keystream reuse back. |
| Seeded generator vs secure generator | A seed reproduces the output; `secrets` is built to be unguessable. | A 32-byte key with only a few million possible values. |
| Deterministic vs randomized encryption | Whether the same message gives the same output again. | Anyone watching learns when messages repeat. |
| Confidentiality vs integrity | Who can learn it vs whether it was changed. | "It's encrypted" gets treated as "it's genuine." |

### Interleaved Practice Set

> [!question] 1. The notes backup  
> An app encrypts each note with AES-256-CTR. The key is built once using `random.Random(int(time.time())).randbytes(32)`. The nonce is the note's ID, and the counter starts at zero. Editing a note re-encrypts it under the same ID. An attacker can read the stored ciphertexts and knows the key was created some time in a particular 30-day window.
>
> Find the two independent breaks. How long would the key search take at a million guesses per second?

> [!check]- Answer & Why  
> **Break 1: guessable key.** There is one seed per second, so there are $30 \times 86{,}400 = 2{,}592{,}000$ candidate keys, about $2^{21.3}$. At a million guesses per second, trying all of them takes about **2.6 seconds**. The key is 256 bits long but has only about 21 bits of uncertainty. The attacker checks each guess by looking for sensible plaintext.
>
> **Break 2: repeated counter blocks.** Editing reuses the ID, so both versions use the same keystream:
>
> $$
> C_1 \oplus C_2 = P_1 \oplus P_2
> $$
>
> This needs no key at all, only both versions of the ciphertext.
>
> **Fix:** generate the key with `secrets.token_bytes(32)`, and use a fresh nonce on **every encryption**, stored beside the ciphertext. Replace the exposed key and re-encrypt. Ciphertexts the attacker has already copied stay exposed.
>
> **Why both matter:** fixing either one leaves the other break in place.

> [!question] 2. Name that mode  
> Three systems each use AES in one of this chapter's modes. You submit the same message, 48 bytes of `A`, twice to each. The sizes below exclude any IV or nonce.
>
| System | Output size | Blocks within one output | Two outputs |
| --- | --- | --- | --- |
| X | 64 bytes | First three identical | Identical |
| Y | 48 bytes | All different | Identical |
| Z | 64 bytes | All different | Identical |
>
> Identify each system. Which of them pass IND-CPA?

> [!check]- Answer & Why
>
> - **X is ECB.** Equal plaintext blocks give equal ciphertext blocks. The fourth block is a full block of padding.
> - **Y is CTR with a repeating nonce.** There is no padding, and each counter value gives different keystream. The whole keystream repeats on the second call.
> - **Z is CBC with a fixed IV.** Padding adds a block, and chaining hides repetition *inside* a message but not *between* identical messages.
>
> **None pass.** All three are deterministic here, so an attacker can encrypt one of the two candidate messages and compare. Blocks that look different within one output are not evidence of security.

> [!question] 3. "But the key is random"  
> A payroll export is XORed with a repeating 32-byte key from `secrets.token_bytes(32)`. Every file begins with the same publicly documented 40-byte header. A teammate says, "The key is cryptographically secure, so we're fine." Are they right?

> [!check]- Answer & Why  
> **No.** The key source is good, but the construction is broken. The attacker XORs the first 32 ciphertext bytes with the known header and gets every key byte:
>
> $$
> k_{i \bmod 32} = c_i \oplus p_i
> $$
>
> The remaining 8 header bytes confirm that the key repeats every 32 positions. The whole file, and any other file under that key, can then be decrypted.
>
> **Why:** unpredictability stops the attacker from *guessing* the key. It does nothing when the design *hands the key over*.

> [!question] 4. The locker command  
> A server sends `UNLOCK locker 17` to a controller, encrypted with AES-CTR using a securely generated key and a fresh random nonce each time. An attacker on the network can capture, change, and resend messages, and knows the message format. What is protected, and what is not?

> [!check]- Answer & Why
>
> - **Read:** the content is protected. The length is still visible.
> - **Resend:** not protected. A captured message will unlock the locker again. The controller needs an act-only-once rule, and the information that rule relies on must be protected against changes.
> - **Change:** not protected. If the attacker knows or guesses that the message ends in `17`, XORing the last ciphertext byte with `'7' ⊕ '9' = 0x0E` makes it decrypt as `19`.
> - **Forge:** they cannot build a message for unknown keystream from nothing, but they can turn a captured message into a new one that the controller accepts.
>
> **Why:** this design can be IND-CPA secure and still open the wrong door.

### Novel Transfer Challenge

> [!question] The paper meal voucher  
> A school prints meal vouchers as QR codes. Each code holds `IV ‖ AES-CBC ciphertext` of exactly this 16-character text, padded with PKCS#7:
>
> 
>
```plaintext
value=0050;no=17
```
>
> The key and each IV come from `secrets`. Canteen scanners are offline and share the key. A scanner accepts any voucher that decrypts with valid padding into the expected format. Students know the format and hold their own vouchers.
>
> 1. Who is the attacker, and which capabilities do they have?
> 2. Can a student turn a value of 50 into 9050 without the key?
> 3. Would a longer key, ECB, or CTR fix it?
> 4. Which property did the team protect, and which did they need?

> [!check]- Answer & Why  
> **1. The voucher holder.** They can read the QR bytes, change them and print a new code, resend by photocopying, and attempt to forge.
>
> **2. Yes.** CBC decrypts the first block as $P_1 = D_K(C_1) \oplus IV$, and the student controls the IV. Counting positions from 0, the thousands digit is at position 6. XOR `IV[6]` with `'0' ⊕ '9' = 0x09`, and that digit becomes `9`:
>
> 
>
```plaintext
value=9050;no=17
```
>
> No other plaintext byte changes. The 16-character message was followed by a full block of padding, which depends on $C_1$ and $C_2$, not the IV, so it stays valid.
>
> **3. No.**
>
> - **A longer key:** the attack never touches the key.
> - **CTR:** flipping a ciphertext bit flips the same plaintext bit, so editing is even more direct.
> - **ECB:** there is no IV to edit, but whole blocks can be swapped or reused between vouchers, and equal blocks leak.
>
> **4. They protected confidentiality and needed authenticity and integrity.** The holder learning their own voucher's value is probably harmless. Changing it is the real damage. Valid padding and a sensible format do not prove who created the message. The scanner needs a cryptographic authenticity check and must reject anything that fails it.
>
> **Replay is a separate problem.** Even an unforgeable voucher can be photocopied. Using it only once requires a record of spent voucher numbers, and offline scanners that never synchronize cannot share that record. The school must add synchronization, tie each voucher to a particular scanner, or accept and limit the risk.
>
> **The lesson:** this design uses a sound key and a fresh unpredictable IV, and can meet IND-CPA, yet still fails at its actual job. Name the attacker before the algorithm.
