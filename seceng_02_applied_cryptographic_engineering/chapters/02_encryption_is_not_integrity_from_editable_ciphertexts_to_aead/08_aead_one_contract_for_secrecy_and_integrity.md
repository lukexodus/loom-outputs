## AEAD: One Contract for Secrecy and Integrity

### Advance Organizer

**Where you are:** Chapter 2, *Encryption Is Not Integrity*. You have seen ciphertexts edited without the key, and you have repaired that by combining a cipher with a MAC.

**Two refreshers:**

- **CTR mode** turns a block cipher into a keystream that is XORed with the plaintext.
- **Composition order:** encrypt first, MAC the ciphertext, and verify the tag before decrypting, using separate keys.

**The problem this unit solves:** encrypt-then-MAC works, but you must assemble it correctly every time. This unit replaces the hand assembly with one standard operation that has two calls.

### Entry Prediction

A payment service hands out encrypted payout instructions and later executes whatever comes back.

```python
# BROKEN: provides secrecy only
KEY = load_secret("payout-key")            # 32 random bytes, so AES-256

def make_token(note: bytes) -> bytes:      # e.g. b"amount=0100&to=A17"
    nonce = unused_nonce(KEY)              # public, never repeated under KEY
    return nonce + aes_ctr_encrypt(KEY, nonce, note)

def handle_token(token: bytes):
    nonce, ct = token[:NONCE_LEN], token[NONCE_LEN:]
    note = aes_ctr_decrypt(KEY, nonce, ct)
    execute_payout(note)
```

> [!question] Entry Prediction  
> An attacker has no key but knows the message format. They run:
>
> 
>
```python
token[NONCE_LEN + 7] ^= 0x09      # token is a mutable bytearray
```
>
> What does `handle_token` do: raise an error, produce garbage, or something else? Does using a 256-bit key change your answer?

> [!check]- Answer & Why  
> It executes a payout of **9100**. Byte 7 of the plaintext is the first `0` of the amount, which is `0x30`. CTR decryption is XOR, so flipping bits in the ciphertext flips the same bits in the plaintext: `0x30 ^ 0x09 = 0x39`, which is the character `9`.
>
> No error occurs, because CTR decryption has nothing to check against. The key length does not matter: the attacker never tries to guess the key. A 256-bit key makes guessing harder and does nothing to stop editing.

### Concrete-to-Abstract Model

#### Step 1: From two tools to one operation

You could repair the token with encrypt-then-MAC. Your code would then be responsible for all of these:

| Your job with hand-built encrypt-then-MAC | What goes wrong if you miss it |
| --- | --- |
| Keep two separate keys | The two jobs can interfere with each other |
| MAC the ciphertext and every value that affects its meaning | Unprotected values can be edited |
| Keep field boundaries unambiguous | Different inputs can produce the same MAC input |
| Compare tags in constant time | Timing leaks information about the correct tag |
| Verify before decrypting or using anything | Forged data gets processed |

**AEAD** (Authenticated Encryption with Associated Data) is a standardized primitive that does this work behind one interface. "Authenticated encryption" means it hides the message and detects changes. "Associated data" is explained next.

#### Step 2: The two calls

```text
ciphertext, tag = seal(key, nonce, aad, plaintext)

plaintext       = open(key, nonce, aad, ciphertext, tag)     # or ERROR
```

- **seal** is the protect operation (libraries often call it `encrypt`).
- **open** is the check-and-recover operation (often `decrypt`).
- The **authentication tag** is a short check value, 16 bytes in the standard setups here. It works like a MAC tag: only a key holder can compute the right one.
- **Associated data (AAD)** is data that must stay **readable** but must not be **changed**, such as a message header that a router needs to see. The tag covers it, and seal does **not** encrypt it.

```mermaid
flowchart TD
    subgraph BOTH["Needed by both calls"]
        K["key (secret)"]
        N["nonce (public)"]
        A["AAD (public, readable)"]
    end
    P["plaintext (secret)"] --> S["seal"]
    BOTH --> S
    S --> C["ciphertext"]
    S --> T["tag"]
    BOTH --> O["open"]
    C --> O
    T --> O
    O --> V{"tag check passes?"}
    V -->|yes| R["return the plaintext"]
    V -->|no| E["error, no plaintext at all"]
```

#### Step 3: The invariant

> **open returns plaintext only if the nonce, AAD, ciphertext and tag all match what a holder of that key produced with seal. Otherwise it returns an error and nothing else.**

A forger could in principle guess a valid tag, but with a full 16-byte tag the chance is negligibly small. The guarantee also depends on your side of the contract: the key stays secret, and a nonce is never repeated under that key.

| Value | Size | Secret? | seal | open |
| --- | --- | --- | --- | --- |
| key | 16 or 32 bytes (see below) | **Yes** | input | input |
| nonce | 12 bytes | No | input | input |
| AAD | any length, may be empty | No | input | input |
| plaintext | any normal message length | **Yes** | input | output, only on success |
| ciphertext | same length as plaintext | No | output | input |
| tag | 16 bytes | No | output | input |

The AAD is **not part of seal's output**. You must send or store it yourself, or both sides must already know it. open needs exactly the same bytes.

#### Step 4: The two standard choices

|  | AES-GCM | ChaCha20-Poly1305 |
| --- | --- | --- |
| Hides the data with | AES in counter mode | ChaCha20, a *stream cipher* (it produces a keystream directly from key, nonce and counter) |
| Detects changes with | GCM's built-in authenticator (GCM means Galois/Counter Mode) | Poly1305 authenticator |
| Key | 16 or 32 bytes | 32 bytes |
| Nonce / tag | 12 / 16 bytes | 12 / 16 bytes |
| Typical reason to choose | Processor has AES hardware support | Fast in software without that hardware |

Both are sound standard choices with the same seal/open shape. You do not need the internal math to use them correctly.

Notice that both still hide data by XORing it with a keystream. **The ciphertext is still editable.** What changes is that open refuses to hand you the edited result.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: repairing the payout message

**Requirement:** a queue router must read the priority. The amount and recipient must be hidden. Nobody without the key may change any of them.

```python
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

# KEY: 32 bytes from a secure random generator, shared by sender and worker

def send(note: bytes):                        # b"amount=0100&to=A17" (18 bytes)
    header = b"v1;priority=low"               # 1. router must read this
    nonce  = unused_nonce(KEY)                # 2. 12 bytes, never repeated
    sealed = AESGCM(KEY).encrypt(nonce, note, header)   # 3. ciphertext ‖ tag
    queue.put(header, nonce, sealed)          # 4. all three travel

def receive(header, nonce, sealed):
    try:
        note = AESGCM(KEY).decrypt(nonce, sealed, header)   # 5. check + recover
    except InvalidTag:
        reject()                              # 6. fail closed
        return
    execute_payout(note)                      # 7. reached only on success
```

**Why each step:**

1. **Sort the data first.** The router needs the priority, so it goes in AAD. The amount and recipient are secret, so they go in the plaintext.
2. **Supply the nonce.** It is public but must be new for this key. Treat `unused_nonce` as a trusted black box here.
3. **One call, one key.** This library takes `(nonce, plaintext, aad)` in that order and glues the tag to the end of the ciphertext. `sealed` is 18 + 16 = 34 bytes.
4. **Send what open will need.** The key is never sent with the message.
5. **Check and recover together.** You write no tag comparison of your own.
6. **One generic failure.** As in *Branches, Errors, and Failing Closed*, the failure path does nothing risky. It also gives the attacker no detail about which part was wrong.
7. **Act only after success.**

This is the ordering lesson from *Composing Cipher and MAC*, packaged: no plaintext is released unless authentication succeeds.

#### Predict the tampering

> [!question] What does `receive` do in each case?
>
> 1. One ciphertext bit is flipped.
> 2. The header is changed to `v1;priority=high`.
> 3. The nonce is changed.
> 4. One tag bit is flipped.
> 5. The last byte of `sealed` is cut off.
> 6. An old, untouched message is delivered a second time.

> [!check]- Answer & Why  
> Cases 1 to 5 all **reject**, and no plaintext is returned.
>
> 1. The tag no longer matches the ciphertext.
> 2. The header is readable, but the tag covers it.
> 3. The tag depends on the nonce.
> 4. The supplied tag differs from the correct one.
> 5. The bytes treated as ciphertext and tag are now wrong.
>
> Case 6 **succeeds and pays again**. Every input is genuine. AEAD detects alteration, but it does not remember which messages it has already opened. Preventing a second payout needs a separate check in the application.

#### Faded practice: find and fix the early release

This Node.js code uses AES-GCM through a step-by-step interface. `update` returns decrypted bytes, and `final` performs the tag check, throwing an error if it fails.

```javascript
const d = crypto.createDecipheriv('aes-256-gcm', key, nonce,
                                  { authTagLength: 16 });  // full tag only
d.setAAD(header);
d.setAuthTag(tag);

const note = d.update(ciphertext);
executePayout(note);
d.final();
```

> [!question] Faded step  
> An attacker flips the amount digit. `final` correctly throws. Has the altered payout happened? Rewrite the last three lines.

> [!check]- Answer & Why  
> **Yes, it has already happened.** `update` released the edited plaintext, the code acted on it, and only then checked the tag.
>
> 
>
```javascript
let note;
try {
  note = Buffer.concat([d.update(ciphertext), d.final()]);
} catch (err) {
  return reject();
}
executePayout(note);
```
>
> The output of `update` is **unverified**. Do not parse it, log it, forward it or act on it until `final` succeeds. Deleting the `final` call would be worse, because the tag would never be checked at all.

#### Misconception repair

**"Associated data is encrypted."** It is not. In the worked example, `header` goes onto the queue as ordinary readable bytes. "Associated" means *tied to the tag check*. Never put a password or other secret in AAD.

**"I can use the plaintext while the tag check is still running."** A library may compute decryption and authentication side by side internally. That does not make early output trustworthy. Your code may use it only after the whole check succeeds.

**"We use HTTPS, so the token cannot be altered."** HTTPS protects data while it crosses a particular connection. It does not protect a token while the client, a queue or a database holds it. The attacker may even be the client at one end of the HTTPS connection.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> From memory, write the seal and open calls with all inputs and outputs. Then explain why the bit flip worked against AES-CTR but fails against AES-GCM, even though both use counter mode.

> [!check]- Answer & Why
>
> 
>
```text
ciphertext, tag = seal(key, nonce, aad, plaintext)
plaintext or ERROR = open(key, nonce, aad, ciphertext, tag)
```
>
> In both modes, flipping a ciphertext bit would flip the matching plaintext bit. Plain CTR returns that result without any check. AES-GCM also verifies a tag that depends on the key, nonce, AAD and ciphertext. The attacker cannot produce a new valid tag without the key, so open returns only an error.

> [!question] 2. Apply it to a new case  
> A clinic sends lab results through a relay. The relay must read `urgency` to schedule delivery, and must not learn anything about the patient. A colleague proposes:
>
> 
>
```text
aad       = urgency + patient_name
plaintext = lab_result
```
>
> (a) Find the flaw and fix it.  
> (b) Under your fix, what happens if the relay changes `routine` to `urgent`?  
> (c) What happens if nobody attacks, but the receiver adds a newline to `urgency` before calling open?  
> (d) The relay holds no key. Can it read the result, or create an altered one that opens successfully?

> [!check]- Answer & Why  
> **(a)** The patient name is exposed, because AAD is readable. Use:
>
> 
>
```text
aad       = urgency
plaintext = encoding of (patient_name, lab_result), with clear field boundaries
```
>
> The boundaries, for example length prefixes, let the receiver separate the two fields unambiguously.
>
> **(b)** open returns an error, because the tag covers the AAD.
>
> **(c)** open also returns an error. It compares bytes, not intended meaning, so the AAD must be identical.
>
> **(d)** It cannot read the result without the key, although it can see its approximate size from the ciphertext length. It cannot create an altered message that passes, except with negligible probability.

### Retention Anchors

**Core primitives**

- `seal(key, nonce, aad, plaintext) → ciphertext, tag`
- `open(key, nonce, aad, ciphertext, tag) → plaintext | ERROR`
- AES-GCM and ChaCha20-Poly1305 are the two standard AEADs to know here.

**Causal edges**

- Keystream encryption alone → predictable edits → an AEAD tag check is needed.
- Any change to nonce, AAD, ciphertext or tag → open fails.
- Plaintext released before the check finishes → forged data can cause real actions.

**Boundary conditions**

- AAD is authenticated and **not** encrypted.
- Length is still visible.
- An untouched old message still opens.
- Anyone holding the key can seal valid messages, so a valid tag does not say *which* key holder made it.
- The nonce must never repeat under the same key.
- A longer key does not add integrity to an unauthenticated mode.

**Next:** *Binding Context with Associated Data*, which looks at what AAD should contain.
