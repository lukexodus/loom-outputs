## Abstracting the AEAD Guarantee (IND-CCA)

### Advance Organizer

You have watched encryption fail in several ways: a ciphertext edited in transit, a server leaking plaintext through its error messages, and two messages sealed under one nonce. This unit turns those separate failures into one **checklist of promises**. You can then look at unfamiliar code and say *which promise is missing*.

| Where you are | What it gives you |
| --- | --- |
| Earlier: the guessing game (IND-CPA) | A test for secrecy against an attacker who can request encryptions |
| Earlier: AEAD `seal` / `open` | A tool that claims both secrecy and integrity |
| Earlier: nonce reuse | Evidence that the claim has conditions |
| **This unit** | The exact statement of the claim, its conditions and its limits |
| Next: Audit Drill (ch03.it08) | Finding nonce and tag bugs in code |

**Refreshers**

- **IND-CPA:** an attacker who can request encryptions of chosen messages still cannot tell which of two messages was encrypted.
- **Padding oracle:** different reactions to bad padding let an attacker recover plaintext byte by byte.
- **AEAD:** `seal` encrypts and attaches a tag, and `open` returns either the plaintext or a rejection.
- **Nonce reuse:** repeating a nonce under one key can break forgery protection as well as secrecy.

> [!question] Entry Prediction  
> A service uses AES-256-GCM through `seal` and `open`. Which of these attacks does the AEAD guarantee stop? Commit to an answer for each.
>
> 1. An attacker flips one bit of a message in transit.
> 2. An attacker re-sends yesterday's genuine "pay 100" message, unchanged.
> 3. An attacker reads two messages that the service sealed with the same nonce.

> [!check]- Answer & Why  
> Only **1** is stopped. The changed bytes no longer match the tag, so `open` rejects.
>
> **2** is not stopped. The message is genuine, so its tag is valid.
>
> **3** is not covered, because the guarantee *assumes* nonces never repeat. A 256-bit key does not help here. The reused keystream leaks the XOR of the two plaintexts whatever the key length.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete broken service

```python
# transfer service: BROKEN
def make_instruction(key, amount):          # amount is e.g. b"0100"
    nonce = next_reserved_nonce()           # never repeats: this part is fine
    ct = aes_ctr_encrypt(key, nonce, b"AMT=" + amount)
    return nonce + ct                       # no tag

def worker(key, blob):
    nonce, ct = blob[:12], blob[12:]
    plaintext = aes_ctr_decrypt(key, nonce, ct)   # never rejects
    pay(parse_amount(plaintext))
```

The attacker knows the message layout and can change bytes in the queue. In ASCII, `'0'` is `0x30` and `'9'` is `0x39`, and `0x30 XOR 0x39 = 0x09`. So:

```python
blob[12 + 4] ^= 0x09      # "AMT=0100" now decrypts as "AMT=9100"
```

No key was needed. The secrecy of this scheme can pass the IND-CPA game, yet the worker just paid 9100 instead of 100. **IND-CPA never asked what happens when the attacker sends ciphertexts *to* the receiver.**

#### Step 2: Give the game that power

An **oracle** is a function the attacker may call and watch, without ever seeing the key. IND-CPA gave the attacker an *encryption* oracle. The **chosen-ciphertext game (IND-CCA)** adds a *decryption* oracle.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant C as Challenger (holds key and secret bit b)
    A->>C: Seal these chosen messages (fresh nonce each time)
    C-->>A: Ciphertexts
    A->>C: Open these chosen ciphertexts
    C-->>A: Plaintext, or one plain "rejected"
    A->>C: Two equal-length messages m0 and m1
    C-->>A: Challenge = sealed m_b (nonce, AAD, ciphertext, tag)
    A->>C: More seal and open requests
    Note over A,C: Only forbidden request: open the exact challenge
    A->>C: My guess for b
```

The single restriction is necessary. If the attacker could open the challenge itself, every scheme would lose. Changing *anything* (one bit, the nonce or the associated data) makes it a different request, which is allowed.

The attacker's **advantage** is how much better than a coin flip the guess is:

$$
\text{Advantage} = \left| \Pr[\text{guess} = b] - \tfrac{1}{2} \right|
$$

A scheme is IND-CCA secure if no realistic attacker gets more than a negligible (practically irrelevant) advantage.

#### Worked Example: the broken service loses the game

| Step | Attacker's move | Why it works |
| --- | --- | --- |
| 1 | Submits `m0 = "AMT=0100"`, `m1 = "AMT=0200"` | Equal lengths, as the rules require |
| 2 | Receives the challenge for one of them | The attacker cannot read it directly |
| 3 | XORs the last ciphertext byte with `0x01` | This is now a *different* ciphertext, so opening it is allowed |
| 4 | Asks the oracle to open it | CTR has no tag, so nothing is rejected |
| 5 | Sees `AMT=0101` or `AMT=0201` | The flip passed straight into the plaintext |
| 6 | Guesses `b` from the second digit | Correct every time |

**Lesson:** malleability alone defeats IND-CCA. The oracle that hands back plaintext is deliberately generous. Real systems leak the same information through receipts, logs, errors and behaviour, and a definition that survives the generous version covers those leaks of the decrypted result.

#### Step 3: The abstract rule

The missing property is **ciphertext integrity**: an attacker who has seen many sealed messages still cannot produce *any new* (nonce, AAD, ciphertext, tag) combination that `open` accepts.

> **The AEAD invariant**
>
> **If** the key is random and secret,  
> **and** no (key, nonce) pair ever seals twice,  
> **and** `open` releases no plaintext until the tag passes, with one indistinct failure,  
> **and** use stays within the per-key message budget,  
> **then** you get chosen-plaintext secrecy **and** ciphertext integrity, and therefore chosen-ciphertext secrecy.

---

### First-Principles Mechanism & Misconceptions

#### Why integrity upgrades CPA secrecy to CCA secrecy

Look at what the decryption oracle can tell the attacker:

- **A ciphertext the challenger produced earlier:** the attacker already chose that plaintext, so nothing new is learned. (The challenge itself is forbidden.)
- **Any new or altered ciphertext:** integrity means the answer is "rejected", which the attacker could have predicted.

The decryption oracle is therefore useless, and the CCA game collapses back into the CPA game:

$$
\text{IND-CPA} + \text{ciphertext integrity} \Rightarrow \text{IND-CCA}
$$

The padding oracle shows the boundary. If rejection comes in two distinguishable flavours, the oracle is informative again and this argument no longer applies.

#### The nonce-uniqueness precondition

The **nonce-uniqueness precondition** says the guarantee covers only executions in which the *sealing* side never repeats a nonce under one key. It is a rule of the game itself. An attacker who gets a repeated nonce is outside what was proved.

The algorithm cannot enforce this for you. `seal` will accept a repeated nonce and return normal-looking output.

#### Misconception 1: "AEAD also stops replayed or reordered messages"

**Predict:** `open` accepted a message an hour ago. The identical bytes arrive again. What happens?

**Refute:** it accepts again. `open` has no memory. A **replay** (re-sending a genuine message) is not a forgery, because the keyholder really did produce it. Reordering two genuine messages is the same.

**Repair:** put a message ID or sequence number in the AAD, **and** have the receiver remember which IDs it has processed. The AAD stops the attacker from changing the ID. The receiver's memory is what rejects the duplicate.

#### Misconception 2: "The guarantee holds even if nonces repeat"

**Predict:** a restored server snapshot reuses one AES-256-GCM nonce. Is only that pair's secrecy affected?

**Refute:** no. The pair leaks the XOR of its plaintexts. It can also expose the per-key authentication subkey, letting the attacker forge messages under nonces whose tags they have observed. (With ChaCha20-Poly1305, forgery is confined to the repeated nonce.)

**Repair:** make uniqueness a property of the system, using durably reserved counter ranges and unique writer identities. A nonce-misuse-resistant mode such as AES-GCM-SIV softens the failure to equality leakage, but that is a different, weaker-precondition guarantee.

#### How to classify a break

Ask these in order and stop at the first "yes":

1. **Precondition:** did the design use something that *does* promise the property, then break a condition of that promise?
2. **Chosen-plaintext secrecy:** can the attacker learn about plaintext without submitting anything to the receiver's decryption?
3. **Chosen-ciphertext secrecy:** does learning the plaintext require submitting altered ciphertexts?
4. **Integrity:** does the receiver accept something no keyholder produced?

A scheme that fails question 2 also fails CCA, so report the *weakest attacker* who wins.

#### Faded Example

> [!question] Complete the last two steps  
> A webhook receiver computes HMAC-SHA-256 over the raw body correctly, then compares tags with an early-exit loop.
>
> - Step 1: What was promised? *HMAC makes tags infeasible to forge without the key.*
> - Step 2: What does that promise assume about the verifier? *______*
> - Step 3: Classification, and which property falls as a result? *______*

> [!check]- Answer & Why  
> **Step 2:** the verifier reveals only accept or reject. An early-exit loop also reveals, through timing, how many leading bytes matched.
>
> **Step 3:** a **precondition** failure, whose consequence is loss of **integrity**, since a tag can be recovered byte by byte. HMAC itself is sound. The repair is constant-time comparison, not a longer key.

---

### Contrasting Cases

| Case | What the attacker does | Classification | Why |
| --- | --- | --- | --- |
| ECB-encrypted records | Spots equal ciphertext blocks | **CPA secrecy** | Watching ciphertexts is enough |
| CBC, no MAC, distinct padding error | Submits altered blocks and reads the errors | **CCA secrecy** | Plaintext leaks only through decryption. CBC alone never promised otherwise |
| Editing an encrypted amount | Flips bits, and the worker obeys | **Integrity** | A new ciphertext is accepted. Nothing need be learned |
| Two messages, one AES-GCM nonce | XORs ciphertexts and may forge | **Precondition** | GCM promises both properties only with unique nonces |
| **Non-example:** genuine message replayed | Re-sends identical bytes | **None of the four** | AEAD never promised freshness. This is an application-level gap |

Compare rows 2 and 4. Both leak plaintext, but the repairs differ. Row 2 needs a **different construction** (AEAD). Row 4 already has the right construction and needs **correct nonce management**.

**Also outside the guarantee:**

- **Length:** the game requires equal-length messages, so length is never promised to be hidden.
- **Deletion:** nothing detects a message that never arrives.
- **Which keyholder sent it:** anyone holding the shared key can seal a valid message.

---

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why ciphertext integrity plus IND-CPA gives IND-CCA. What implementation behaviour would invalidate your argument?

> [!check]- Answer & Why  
> Integrity means the attacker cannot create a new ciphertext that is accepted, so every new decryption query returns "rejected". The decryption oracle gives nothing useful, leaving only the CPA attacker.
>
> The argument fails if rejection leaks information (distinct errors or timing) or if plaintext is used before the tag check, because the oracle then answers more than accept or reject.

> [!question] 2. Discrimination  
> Classify each.
>
> - (a) A key comes from a random generator seeded with the server's start time, then is used with AES-GCM.
> - (b) Encrypted profile rows use AEAD with empty AAD. An attacker copies Alice's row over Bob's, and it is accepted.

> [!check]- Answer & Why  
> **(a) Precondition.** The guarantee assumes an unpredictable secret key. Guessing the seed recovers the key, and then secrecy and integrity both fall. The nominal key length is irrelevant.
>
> **(b) None of the four at the primitive level; it is a missing context binding in the design.** The copied ciphertext is genuine, so ciphertext integrity is not violated. The application needed the tenant, record and field in canonical AAD, rebuilt by the receiver from where it is reading, so the moved row is rejected. At the application level, record integrity is broken even though AEAD kept its contract.

> [!question] 3. Novel transfer  
> A door controller receives AES-GCM commands. Nonces come from a durably reserved counter, and failures give one identical error. Audit this:
>
> 
>
```python
def handle(key, msg):
    stream = open_stream(key, msg.nonce, aad=msg.door_id)
    for chunk in msg.chunks:
        execute(stream.decrypt(chunk))     # act as data arrives
    stream.verify(msg.tag)                 # raises if invalid
```
>
> Name two distinct problems, classify each and give the repair.

> [!check]- Answer & Why  
> **Problem 1: commands run before verification.** This is a **precondition** failure. AEAD's promise applies to plaintext released *after* a successful tag check, and here a forged command has already executed when `verify` raises. Repair: decrypt everything, verify, and only then execute. Discard all output on failure.
>
> **Problem 2: replay.** A genuine "unlock" can be re-sent later and will verify. This is **outside the AEAD guarantee**. Repair: authenticate a command ID or sequence number in the AAD, and have the controller durably remember what it has accepted.
>
> The `door_id` must also be compared with this controller's own identity. Otherwise a command for another door that shares the key would be accepted.

> [!question] 4. Spiral link  
> In *Editing an Encrypted Amount*, would switching from a 128-bit to a 256-bit key have helped? Which game would expose the problem, and why did the IND-CPA game not?

> [!check]- Answer & Why  
> No. The attack never guesses or uses the key, so key length has no effect.
>
> The **IND-CCA** game and the **ciphertext integrity** requirement expose it, because both let the attacker submit altered ciphertexts to the receiver. IND-CPA only lets the attacker ask for encryptions, so it has no move that represents tampering.

---

### Retention Anchors

**Primitives**

- **IND-CPA:** the guessing game with an encryption oracle.
- **IND-CCA:** the same game plus a decryption oracle for everything except the exact challenge.
- **Ciphertext integrity:** no new accepted ciphertext can be created without the key.
- **Nonce-uniqueness precondition:** one seal per (key, nonce), or the standard guarantee is void.

**Causal edges**

- Malleable → loses the CCA game.
- CPA secrecy + ciphertext integrity → CCA secrecy.
- Informative rejection or early plaintext release → the decryption oracle becomes useful again.
- Repeated GCM nonce → leaked plaintext XOR and possible forgery.

**Refuted**

- ~~Encryption guarantees integrity.~~
- ~~A longer key covers nonce or design mistakes.~~
- ~~AEAD stops replay and reordering.~~
- ~~The guarantee survives repeated nonces.~~

**One-line audit question:** *What was promised, on what conditions, and did this code keep them?*
