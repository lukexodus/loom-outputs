# Course Blueprint: SecEng 02 — Applied Cryptographic Engineering

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen production data-protection or service-authentication requirement, specify a sound cryptographic construction from standard primitives (AEAD, HKDF, envelope encryption, Ed25519, TLS/mTLS), design its key-management and rotation lifecycle, and audit a flawed implementation for composition bugs unaided, without consulting cryptography libraries or cheat sheets.
- **Assumed Prerequisites:** Everyday computer use (files, web browser, typing), Whole-number arithmetic with division remainders, Rearranging a single equation for one unknown, Reading technical English
- **Detected Pre-Training Gaps:** Bits, bytes, hexadecimal, and keyless encodings, XOR and remainder (clock) arithmetic, Writing small byte-handling functions from a blank page, Conditionals, errors, and fail-closed control flow, Fixed-size blocks and unambiguous length-prefixed framing, Client/server requests, domain names, webhooks, and HTTPS as a black box, Exponents, powers of two, and brute-force search cost, Birthday-bound collision arithmetic by pair counting

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Bytes, Hex, and Encodings That Hide Nothing"]
    ch00_it02["ch00.it02: Reversible Mixing: Remainders and XOR"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Writing Your First Byte Functions"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Branches, Errors, and Failing Closed"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Blocks and Unambiguous Framing"]
    ch00_it01 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Programs Talking: Requests, Webhooks, and HTTPS"]
    ch00_it01 --> ch00_it06
    ch00_it07["ch00.it07: Powers of Two and Brute-Force Cost"]
    ch00_it01 --> ch00_it07
    ch00_it08["ch00.it08: Collisions by Counting Pairs (Birthday Bound)"]
    ch00_it07 --> ch00_it08
    ch01_it01["ch01.it01: Name the Attacker Before the Algorithm"]
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: Broken Snippet: The Home-Made XOR Cipher"]
    ch00_it02 --> ch01_it02
    ch00_it03 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Real Keys: Bytes Nobody Can Predict"]
    ch00_it07 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: AES as a Black Box"]
    ch00_it05 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Broken Snippet: ECB Leaks Structure"]
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: CBC: Chaining, IVs, and Padding"]
    ch00_it02 --> ch01_it06
    ch00_it05 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: CTR: A Block Cipher as a Keystream"]
    ch00_it02 --> ch01_it07
    ch01_it04 --> ch01_it07
    ch01_it08["ch01.it08: Abstracting Secrecy: The Guessing Game (IND-CPA)"]
    ch01_it05 --> ch01_it08
    ch01_it06 --> ch01_it08
    ch01_it07 --> ch01_it08
    ch02_it01["ch02.it01: Broken Snippet: Editing an Encrypted Amount"]
    ch00_it04 --> ch02_it01
    ch01_it07 --> ch02_it01
    ch02_it02["ch02.it02: Broken Snippet: Unauthenticated CBC"]
    ch01_it06 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: The Padding Oracle"]
    ch00_it04 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Hashes: Fingerprints Anyone Can Compute"]
    ch00_it08 --> ch02_it04
    ch02_it01 --> ch02_it04
    ch02_it05["ch02.it05: MACs and HMAC: Tags Only Key Holders Can Make"]
    ch01_it03 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Broken Snippet: The Webhook Check That Leaks Through Time"]
    ch00_it03 --> ch02_it06
    ch00_it06 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Composing Cipher and MAC: Order Matters"]
    ch02_it03 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch02_it08["ch02.it08: AEAD: One Contract for Secrecy and Integrity"]
    ch01_it07 --> ch02_it08
    ch02_it07 --> ch02_it08
    ch02_it09["ch02.it09: Binding Context with Associated Data"]
    ch00_it05 --> ch02_it09
    ch02_it08 --> ch02_it09
    ch03_it01["ch03.it01: Broken Snippet: Two Messages, One AES-GCM Nonce"]
    ch00_it02 --> ch03_it01
    ch02_it08 --> ch03_it01
    ch03_it02["ch03.it02: Reuse Also Breaks Forgery Protection"]
    ch02_it05 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Counter Nonces and the Restart Problem"]
    ch00_it04 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Many Writers, One Key"]
    ch00_it07 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Random Nonces and the Birthday Budget"]
    ch00_it08 --> ch03_it05
    ch03_it01 --> ch03_it05
    ch03_it06["ch03.it06: Designs That Reduce Nonce Risk"]
    ch02_it08 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Abstracting the AEAD Guarantee (IND-CCA)"]
    ch01_it08 --> ch03_it07
    ch02_it03 --> ch03_it07
    ch02_it08 --> ch03_it07
    ch03_it02 --> ch03_it07
    ch03_it08["ch03.it08: Audit Drill: Find the Nonce and Tag Bugs"]
    ch03_it04 --> ch03_it08
    ch03_it06 --> ch03_it08
    ch03_it07 --> ch03_it08
    ch04_it01["ch04.it01: Broken Snippet: AES-256 Keyed by a Password"]
    ch00_it07 --> ch04_it01
    ch01_it03 --> ch04_it01
    ch02_it08 --> ch04_it01
    ch04_it02["ch04.it02: Slow, Salted Password Hashing"]
    ch02_it04 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Broken Snippet: One Key for Everything"]
    ch02_it07 --> ch04_it03
    ch02_it09 --> ch04_it03
    ch03_it05 --> ch04_it03
    ch04_it04["ch04.it04: HKDF from First Principles: Extract, Then Expand"]
    ch00_it03 --> ch04_it04
    ch02_it05 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Domain Separation with Info Labels"]
    ch00_it05 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Designing a Key Hierarchy"]
    ch03_it05 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Audit Drill: Derivation and Strength Bugs"]
    ch04_it02 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: Broken Snippet: The Master Key in the Config File"]
    ch04_it03 --> ch05_it01
    ch05_it02["ch05.it02: Envelope Encryption: Wrapped Data Keys"]
    ch02_it08 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: The KMS Trust Boundary"]
    ch00_it06 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Designing the Ciphertext Envelope"]
    ch00_it05 --> ch05_it04
    ch02_it09 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Key Lifecycle States and Cryptoperiods"]
    ch03_it04 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Zero-Downtime Rotation: Re-wrap or Re-encrypt"]
    ch00_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: Compromise Response and Crypto-Shredding"]
    ch04_it06 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch05_it08["ch05.it08: Design Drill: A Multi-Tenant Personal-Data Store"]
    ch04_it06 --> ch05_it08
    ch05_it07 --> ch05_it08
    ch06_it01["ch06.it01: Broken Snippet: Verify One Thing, Act on Another"]
    ch00_it05 --> ch06_it01
    ch02_it06 --> ch06_it01
    ch06_it02["ch06.it02: Replay: A Valid Tag Can Arrive Twice"]
    ch01_it01 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: When Verifiers Must Not Forge: Signatures"]
    ch01_it03 --> ch06_it03
    ch02_it05 --> ch06_it03
    ch06_it04["ch06.it04: Using Ed25519 Correctly"]
    ch00_it04 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: What Exactly Was Signed?"]
    ch04_it05 --> ch06_it05
    ch06_it02 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Publishing, Rotating, and Revoking Message Keys"]
    ch05_it05 --> ch06_it06
    ch06_it04 --> ch06_it06
    ch06_it07["ch06.it07: Build-and-Audit Drill: A Webhook Receiver"]
    ch06_it05 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch07_it01["ch07.it01: Broken Snippet: verify=False"]
    ch00_it06 --> ch07_it01
    ch06_it03 --> ch07_it01
    ch07_it02["ch07.it02: Certificates: Signed Name-to-Key Statements"]
    ch06_it04 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Chains and Trust Anchors"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Time and Authority Checks"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Name Matching: Is This Who I Meant to Call?"]
    ch00_it06 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Revocation and Short-Lived Certificates"]
    ch07_it04 --> ch07_it06
    ch07_it07["ch07.it07: Running a Private CA"]
    ch05_it05 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch07_it08["ch07.it08: Audit Drill: Broken Certificate Validation"]
    ch00_it04 --> ch07_it08
    ch07_it05 --> ch07_it08
    ch07_it06 --> ch07_it08
    ch08_it01["ch08.it01: Agreeing on a Secret in Public"]
    ch00_it02 --> ch08_it01
    ch00_it07 --> ch08_it01
    ch07_it01 --> ch08_it01
    ch08_it02["ch08.it02: The TLS 1.3 Handshake"]
    ch02_it05 --> ch08_it02
    ch07_it08 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Traffic Keys, Records, and Early Data"]
    ch03_it04 --> ch08_it03
    ch04_it06 --> ch08_it03
    ch06_it02 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Mutual TLS: Identity Is Not Permission"]
    ch07_it07 --> ch08_it04
    ch07_it08 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it05["ch08.it05: Broken Snippet: Trusting a Forwarded Identity Header"]
    ch00_it06 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Authenticity That Survives the Middle"]
    ch02_it09 --> ch08_it06
    ch06_it05 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone I: From Requirement to Construction"]
    ch03_it07 --> ch08_it07
    ch05_it08 --> ch08_it07
    ch06_it07 --> ch08_it07
    ch08_it06 --> ch08_it07
    ch08_it08["ch08.it08: Capstone II: Key Lifecycle for an Unseen System"]
    ch05_it07 --> ch08_it08
    ch06_it06 --> ch08_it08
    ch07_it07 --> ch08_it08
    ch08_it07 --> ch08_it08
    ch08_it09["ch08.it09: Capstone III: Unaided Composition Audit"]
    ch03_it08 --> ch08_it09
    ch04_it07 --> ch08_it09
    ch07_it08 --> ch08_it09
    ch08_it08 --> ch08_it09
```

## Chapter 0: Pre-training: Bytes, XOR, Code, Framing, and Counting *(Pre-Training)*

Build the concrete byte, code, messaging, and counting skills that every later attack and design relies on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Bytes, Hex, and Encodings That Hide Nothing | `mixed` | Bits and bytes (values 0–255), Hexadecimal notation, Keyless encodings (UTF-8, Base64) | Everyday computer use (files, web browser, typing), Whole-number arithmetic with division remainders | Base64 output looks scrambled, so it is encrypted; A 32-character hex string is a 32-byte key |
| `ch00.it02` | Reversible Mixing: Remainders and XOR | `procedural` | Remainder (clock) arithmetic, XOR as add-without-carry on bits, XOR self-cancellation | ch00.it01 | XOR destroys information the way AND or OR can; XOR with any key is secure however that key is used |
| `ch00.it03` | Writing Your First Byte Functions | `procedural` | Variables holding byte strings, Functions with inputs and return values, Loops over byte positions | ch00.it01, ch00.it02 | Following correct code means I could write it myself; Text strings and byte strings are interchangeable |
| `ch00.it04` | Branches, Errors, and Failing Closed | `procedural` | Conditional checks, Raising and handling errors, Fail-closed control flow | ch00.it03 | Returning an empty or default value on failure is harmless; Catching every error and continuing makes code robust |
| `ch00.it05` | Blocks and Unambiguous Framing | `mixed` | Fixed-size blocks, Concatenation ambiguity, Length-prefixed fields | ch00.it01, ch00.it04 | Joining fields preserves where each one ended; Any separator character is safe even if the data can contain it |
| `ch00.it06` | Programs Talking: Requests, Webhooks, and HTTPS | `factual` | Client, server, and domain name, Request headers and raw body, Webhook callback, HTTPS as an encrypted pipe (black box for now) | ch00.it01, Everyday computer use (files, web browser, typing) | A request arriving at a secret URL must come from the expected sender; HTTPS on my endpoint proves who is calling it |
| `ch00.it07` | Powers of Two and Brute-Force Cost | `procedural` | Exponents as repeated multiplication, Search-space size (2^n), Guess-rate time estimate | ch00.it01, Whole-number arithmetic with division remainders, Rearranging a single equation for one unknown | Doubling the key length merely doubles the attack work |
| `ch00.it08` | Collisions by Counting Pairs (Birthday Bound) | `procedural` | Collision, Pair count n(n−1)/2, Small collision chance ≈ pairs ÷ space size | ch00.it07, Rearranging a single equation for one unknown | Repeats only become likely after roughly N picks |

## Chapter 1: Broken Secrecy: Keys, Ciphers, and Modes

Starting from leaking snippets, learn what an attacker can do and what hiding a message actually requires.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Name the Attacker Before the Algorithm | `conceptual` | Attacker capabilities, Confidentiality, Integrity, Authenticity | ch00.it06 | 'Secure' is a single property that adding encryption provides; Traffic inside a company network needs no threat model |
| `ch01.it02` | Broken Snippet: The Home-Made XOR Cipher | `mixed` | Repeating-key weakness, Known-plaintext key recovery, Public algorithm, secret key | ch00.it02, ch00.it03, ch01.it01 | Keeping the algorithm secret is what protects the data; A longer repeating key fixes the design |
| `ch01.it03` | Real Keys: Bytes Nobody Can Predict | `mixed` | Secret key as random bytes, Cryptographically secure random generator, Predictable seeded generators | ch00.it07, ch01.it02 | A 256-bit key is 256 bits strong however it was made; Output that looks random is unpredictable |
| `ch01.it04` | AES as a Black Box | `conceptual` | Block cipher, Keyed reversible mapping of 16-byte blocks, Determinism under a fixed key | ch00.it05, ch01.it03 | AES alone safely encrypts messages of any length; Encrypting the same block twice under one key gives different outputs |
| `ch01.it05` | Broken Snippet: ECB Leaks Structure | `mixed` | Mode of operation, ECB equal-block leakage, Ciphertext block splicing | ch01.it04 | A strong cipher such as AES-256 makes the mode irrelevant; Random-looking ciphertext reveals nothing |
| `ch01.it06` | CBC: Chaining, IVs, and Padding | `procedural` | Initialization vector (IV), CBC block chaining, PKCS#7 padding | ch00.it02, ch00.it05, ch01.it05 | The IV must be kept secret; A fixed IV is fine because the key is secret |
| `ch01.it07` | CTR: A Block Cipher as a Keystream | `procedural` | Counter blocks, Keystream, Nonce as a public, never-repeating input | ch00.it02, ch01.it04 | A nonce is a second secret key; CTR needs padding like CBC |
| `ch01.it08` | Abstracting Secrecy: The Guessing Game (IND-CPA) | `conceptual` | Chosen-plaintext attacker, Indistinguishability game, Randomized encryption, Length leakage | ch01.it05, ch01.it06, ch01.it07 | IND-CPA security implies tamper detection; Encryption hides message length |

## Chapter 2: Encryption Is Not Integrity: From Editable Ciphertexts to AEAD

Tamper with ciphertexts and tags, then repair each failure until AEAD emerges as the necessary contract.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Broken Snippet: Editing an Encrypted Amount | `procedural` | Malleability, Targeted bit-flipping without the key | ch00.it04, ch01.it07 | Encryption guarantees integrity; Tampered ciphertext always decrypts to obvious garbage |
| `ch02.it02` | Broken Snippet: Unauthenticated CBC | `procedural` | Editing the IV or previous ciphertext block, Controlled change with collateral block corruption | ch01.it06, ch02.it01 | CBC chaining detects any modification |
| `ch02.it03` | The Padding Oracle | `procedural` | Padding oracle, Leakage through distinct errors or timing, Byte-by-byte plaintext recovery | ch00.it04, ch02.it02 | A yes/no error leaks too little to matter; Missing integrity lets attackers alter data but never read it |
| `ch02.it04` | Hashes: Fingerprints Anyone Can Compute | `conceptual` | Cryptographic hash function, Preimage resistance, Collision resistance | ch00.it08, ch02.it01 | Appending a SHA-256 checksum stops deliberate tampering; Hashing is a form of encryption |
| `ch02.it05` | MACs and HMAC: Tags Only Key Holders Can Make | `mixed` | Message authentication code (MAC), HMAC, Tag verification, Length extension of hash(key‖message) | ch01.it03, ch02.it04 | hash(key‖message) is as safe as HMAC; A MAC tag also keeps the message secret |
| `ch02.it06` | Broken Snippet: The Webhook Check That Leaks Through Time | `procedural` | Early-exit comparison, Timing side channel, Constant-time comparison | ch00.it03, ch00.it06, ch02.it05 | Network noise makes timing leaks impossible to exploit; A random delay before replying closes the leak |
| `ch02.it07` | Composing Cipher and MAC: Order Matters | `mixed` | Encrypt-then-MAC, MAC-then-encrypt and encrypt-and-MAC hazards, Verify before decrypt, Separate encryption and MAC keys | ch02.it03, ch02.it06 | Any mix of encryption and MAC is equally safe; The IV does not need to be authenticated |
| `ch02.it08` | AEAD: One Contract for Secrecy and Integrity | `mixed` | AEAD seal and open, Authentication tag, Associated data (AAD), AES-GCM and ChaCha20-Poly1305 | ch01.it07, ch02.it07 | Associated data is encrypted; Plaintext may be used before the tag check finishes |
| `ch02.it09` | Binding Context with Associated Data | `procedural` | Ciphertext swapping between records, Context binding (tenant, record, field), Canonical AAD encoding | ch00.it05, ch02.it08 | A valid AEAD tag proves the ciphertext belongs where it was found; AAD alone stops an older valid value from being restored |

## Chapter 3: Nonce-Management Invariants

AEAD collapses when nonces are mishandled, so derive uniqueness invariants from failures before stating the formal guarantee.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Broken Snippet: Two Messages, One AES-GCM Nonce | `procedural` | Unique (key, nonce) invariant, Keystream reuse, Plaintext XOR leakage | ch00.it02, ch02.it08 | Reusing a nonce only slightly weakens security; Nonces need to be secret rather than unique |
| `ch03.it02` | Reuse Also Breaks Forgery Protection | `conceptual` | Per-key authentication subkey, Per-nonce tag mask, Forgery after nonce reuse | ch02.it05, ch03.it01, Rearranging a single equation for one unknown | After nonce reuse the GCM tag still protects integrity |
| `ch03.it03` | Counter Nonces and the Restart Problem | `procedural` | Counter nonce, Durably reserved counter ranges, Restart and snapshot-restore hazards | ch00.it04, ch03.it01 | An in-memory counter is unique because it only increases; Saving the counter after encrypting is safe enough |
| `ch03.it04` | Many Writers, One Key | `mixed` | Fixed-field plus counter nonce layout, Unique writer identity, Exhaustion as a rekey trigger | ch00.it07, ch03.it03 | Hostname or process ID is a reliably unique writer identity; Each server only needs uniqueness among its own messages |
| `ch03.it05` | Random Nonces and the Birthday Budget | `procedural` | Random 96-bit nonce strategy, Per-key message budget, Accepted collision risk | ch00.it08, ch03.it01 | 96 bits is so large that random nonces never need a limit; The budget applies per server instead of per key |
| `ch03.it06` | Designs That Reduce Nonce Risk | `conceptual` | Extended-nonce AEAD (XChaCha20-Poly1305), Nonce-misuse-resistant AEAD (AES-GCM-SIV), Residual equality leakage | ch02.it08, ch03.it05 | A misuse-resistant mode makes nonces unnecessary; A longer nonce makes reuse harmless |
| `ch03.it07` | Abstracting the AEAD Guarantee (IND-CCA) | `conceptual` | Chosen-ciphertext game (IND-CCA), Ciphertext integrity, Nonce-uniqueness precondition | ch01.it08, ch02.it03, ch02.it08, ch03.it02 | AEAD also stops replayed or reordered messages; The security guarantee holds even if nonces repeat |
| `ch03.it08` | Audit Drill: Find the Nonce and Tag Bugs | `procedural` | Nonce-source tracing, Key lifetime versus nonce-state lifetime | ch03.it04, ch03.it06, ch03.it07 | Deriving the nonce from the record ID guarantees uniqueness |

## Chapter 4: Key Strength, Derivation, and Hierarchies

A key is only as strong as its origin and only as safe as its scope, so derive separated keys from a sound root.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Broken Snippet: AES-256 Keyed by a Password | `mixed` | Entropy as effective guess count, Low-entropy secrets, Offline guessing | ch00.it07, ch01.it03, ch02.it08 | Key length alone determines security; Hashing a weak password turns it into a strong key |
| `ch04.it02` | Slow, Salted Password Hashing | `procedural` | Per-user salt, Tunable work factor, Memory-hard password hashing (Argon2id) | ch02.it04, ch04.it01 | A salt has to be secret; A fast hash plus a salt is enough for passwords |
| `ch04.it03` | Broken Snippet: One Key for Everything | `conceptual` | Key separation, Blast radius, Cross-purpose and cross-tenant reuse | ch02.it07, ch02.it09, ch03.it05 | Reusing a strong key is harmless |
| `ch04.it04` | HKDF from First Principles: Extract, Then Expand | `procedural` | Input keying material and salt, Extract step, Expand step, Output length | ch00.it03, ch02.it05, ch04.it03 | HKDF can rescue a guessable password; The salt and info inputs are interchangeable |
| `ch04.it05` | Domain Separation with Info Labels | `mixed` | Info parameter, Domain-separation labels, Unambiguous context encoding | ch00.it05, ch04.it04 | Asking for a longer output under the same label gives an unrelated key; Any string concatenation yields a unique label |
| `ch04.it06` | Designing a Key Hierarchy | `mixed` | Derivation tree from a root, Downward-only spread of compromise, Per-object subkeys that reset nonce budgets | ch03.it05, ch04.it05 | Changing a child label protects data after the root has leaked; Compromise of one derived key exposes its siblings |
| `ch04.it07` | Audit Drill: Derivation and Strength Bugs | `procedural` | Secret-origin tracing, Purpose-to-key mapping | ch04.it02, ch04.it06 | Passing encrypt-decrypt tests show the key derivation is sound |

## Chapter 5: Envelope Encryption, KMS, and the Rotation Lifecycle

Move from a master key in a config file to an architecture where keys can be controlled, rotated, revoked, and destroyed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Broken Snippet: The Master Key in the Config File | `conceptual` | Static key exposure, Key stored beside its data, Cost of rotation | ch04.it03 | Environment variables are a key-management system; Database encryption at rest protects against a compromised application |
| `ch05.it02` | Envelope Encryption: Wrapped Data Keys | `procedural` | Data encryption key (DEK), Key-encryption key (KEK), Key wrapping | ch02.it08, ch05.it01 | Storing the wrapped DEK beside the data defeats the encryption; Envelope encryption means encrypting the data twice |
| `ch05.it03` | The KMS Trust Boundary | `conceptual` | Non-exportable KEK in a KMS or hardware security module, Data-key generate and unwrap requests, Access policy and audit log, Bounded data-key caching | ch00.it06, ch05.it02 | A KMS makes application compromise harmless |
| `ch05.it04` | Designing the Ciphertext Envelope | `mixed` | Versioned self-describing header, Key identifier, Context bound to both data and wrapped key, Algorithm allow-list | ch00.it05, ch02.it09, ch05.it03 | The decryptor should run whatever algorithm the header requests; Header fields are safe to trust because they are not secret |
| `ch05.it05` | Key Lifecycle States and Cryptoperiods | `factual` | States: pre-active, active, decrypt-only, compromised, destroyed, Cryptoperiod, Rotation triggers | ch03.it04, ch05.it04 | Rotating a key means deleting the old one immediately; A key that never leaked never needs rotation |
| `ch05.it06` | Zero-Downtime Rotation: Re-wrap or Re-encrypt | `procedural` | Read-old, write-new migration, KEK re-wrap, DEK re-encryption, Backfill verification | ch00.it04, ch05.it05 | Re-wrapping protects data whose plaintext DEK already leaked; All readers and writers can switch keys at the same instant |
| `ch05.it07` | Compromise Response and Crypto-Shredding | `mixed` | Compromise scoping, Revocation versus rotation, Crypto-shredding | ch04.it06, ch05.it06 | Rotation retroactively protects ciphertext an attacker already copied; Destroying one key copy shreds data even if caches or backups hold others |
| `ch05.it08` | Design Drill: A Multi-Tenant Personal-Data Store | `mixed` | Requirement-to-key-hierarchy mapping, Written lifecycle specification | ch04.it06, ch05.it07 | Naming AES-256-GCM amounts to a complete design |

## Chapter 6: Authenticating Service Messages: Exact Bytes, Replay, and Ed25519

Turn a webhook tag check into a full contract covering exact bytes, freshness, forging power, and key rollover.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Broken Snippet: Verify One Thing, Act on Another | `procedural` | Raw-body verification, Parse-and-reserialize mismatch, Framed authenticated metadata | ch00.it05, ch02.it06 | Two JSON documents with the same meaning have the same bytes; Authenticating a few important fields is enough |
| `ch06.it02` | Replay: A Valid Tag Can Arrive Twice | `procedural` | Replay attack, Authenticated timestamp window, Atomic message-ID deduplication | ch01.it01, ch06.it01 | A valid MAC proves the message is new; A timestamp window alone prevents replay |
| `ch06.it03` | When Verifiers Must Not Forge: Signatures | `conceptual` | Private and public key pair, Digital signature, Verification without forging power | ch01.it03, ch02.it05 | A shared-secret MAC proves which party sent a message; Signing is just encrypting with the private key |
| `ch06.it04` | Using Ed25519 Correctly | `mixed` | Ed25519 sign and verify contract, 32-byte keys and 64-byte signatures, Deterministic signing | ch00.it04, ch06.it03 | Verification decrypts the signature to recover the message; A signed message is also secret |
| `ch06.it05` | What Exactly Was Signed? | `mixed` | Signed token with a header, Purpose and audience binding, Verifier-pinned algorithm and key | ch04.it05, ch06.it02, ch06.it04 | A valid signature means the message was meant for this service; The token header is a trustworthy place to choose verification rules |
| `ch06.it06` | Publishing, Rotating, and Revoking Message Keys | `procedural` | Key ID lookup, Overlapping verification window, Authenticated public-key distribution, Emergency revocation | ch05.it05, ch06.it04 | Public keys can be fetched from anywhere because they are public; Sender and receiver can swap keys at the same instant |
| `ch06.it07` | Build-and-Audit Drill: A Webhook Receiver | `procedural` | Verification pipeline ordering, Rejection-path testing | ch06.it05, ch06.it06 | Passing the happy-path test shows the verifier is sound |

## Chapter 7: PKI and X.509: Whose Public Key Is This?

Start from a disabled certificate check and derive every validation rule from the impersonation it prevents.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Broken Snippet: verify=False | `conceptual` | Man-in-the-middle interception, Public-key substitution, Endpoint authentication | ch00.it06, ch06.it03 | An encrypted connection is automatically to the right server; Skipping verification is fine on a private network |
| `ch07.it02` | Certificates: Signed Name-to-Key Statements | `mixed` | Subject name and public key, Issuer signature, Proof of private-key possession | ch06.it04, ch07.it01 | Presenting a certificate alone proves identity; A certificate contains the private key |
| `ch07.it03` | Chains and Trust Anchors | `conceptual` | Root trust anchor, Intermediate certificate authority (CA), Chain building | ch07.it02 | A chain is trustworthy because every certificate in it is signed |
| `ch07.it04` | Time and Authority Checks | `procedural` | Validity period, CA flag and path length (basic constraints), Key usage and extended key usage | ch07.it03 | Any certificate chaining to a trusted root may issue others or serve any purpose |
| `ch07.it05` | Name Matching: Is This Who I Meant to Call? | `mixed` | Subject Alternative Name, Wildcard matching rules, Expected identity chosen by the caller | ch00.it06, ch07.it04 | A trusted chain is enough and the name is cosmetic; *.example.com also covers a.b.example.com |
| `ch07.it06` | Revocation and Short-Lived Certificates | `conceptual` | Revocation lists and online status checks, Soft-fail versus hard-fail, Short certificate lifetimes | ch07.it04 | Revocation takes effect everywhere immediately |
| `ch07.it07` | Running a Private CA | `procedural` | Certificate signing request, Automated issuance and renewal, Trust-bundle overlap for root rotation | ch05.it05, ch07.it06 | Replacing a root is a single switch; A CA should sign any well-formed signing request |
| `ch07.it08` | Audit Drill: Broken Certificate Validation | `procedural` | Unsafe trust-callback patterns, Ordered validation decision, Certificate or key pinning | ch00.it04, ch07.it05, ch07.it06 | A custom verification callback can only add checks; Certificate pinning is a safe reason to remove validation |

## Chapter 8: TLS 1.3, mTLS, End-to-End Authenticity, and Capstones

Assemble earlier primitives into TLS and mTLS, mark where transport protection ends, then design and audit unaided.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Agreeing on a Secret in Public | `procedural` | Toy Diffie-Hellman exchange, Ephemeral keys (X25519) and forward secrecy, Interception of an unauthenticated exchange | ch00.it02, ch00.it07, ch07.it01 | Diffie-Hellman by itself authenticates the other side; Forward secrecy protects a session while an endpoint is compromised |
| `ch08.it02` | The TLS 1.3 Handshake | `mixed` | Key shares in the hello messages, Certificate and CertificateVerify over the transcript, Finished check | ch02.it05, ch07.it08, ch08.it01 | The certificate's key encrypts all the application data |
| `ch08.it03` | Traffic Keys, Records, and Early Data | `conceptual` | HKDF key schedule, Sequence-number record nonces, 0-RTT early-data replay | ch03.it04, ch04.it06, ch06.it02, ch08.it02 | Early (0-RTT) data has the same replay protection as the rest of the connection; One traffic key protects both directions |
| `ch08.it04` | Mutual TLS: Identity Is Not Permission | `procedural` | Client certificate authentication, Workload identity named in the certificate, Authentication versus authorization | ch07.it07, ch07.it08, ch08.it02 | Any certificate from our CA may call any service; Optionally requesting a client certificate still enforces it |
| `ch08.it05` | Broken Snippet: Trusting a Forwarded Identity Header | `mixed` | TLS termination at proxies, Hop-by-hop protection, Identity-header spoofing | ch00.it06, ch08.it04 | Transport TLS provides end-to-end application authenticity; Only the proxy can ever reach the backend |
| `ch08.it06` | Authenticity That Survives the Middle | `mixed` | Message-level signature or AEAD across intermediaries, Binding operation, target, body, and freshness, Layering message protection over mTLS | ch02.it09, ch06.it05, ch08.it05 | With mTLS everywhere, message signatures are always redundant; A signed body is safe to accept at any endpoint or time |
| `ch08.it07` | Capstone I: From Requirement to Construction | `mixed` | Threat-model-first decision procedure, Explicit non-guarantees | ch03.it07, ch05.it08, ch06.it07, ch08.it06 | Picking the strongest-sounding primitives is the design |
| `ch08.it08` | Capstone II: Key Lifecycle for an Unseen System | `mixed` | Key inventory, Rotation and compromise runbook | ch05.it07, ch06.it06, ch07.it07, ch08.it07 | Key management can be added after the cryptography ships |
| `ch08.it09` | Capstone III: Unaided Composition Audit | `procedural` | Layered audit pass (primitive, composition, key, protocol), Exploit-based severity ranking | ch03.it08, ch04.it07, ch07.it08, ch08.it08 | Standard libraries and 256-bit keys mean the system is probably safe |
