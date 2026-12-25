## Table of Contents: SecEng 02 — Applied Cryptographic Engineering

### Pre-training: Bytes, XOR, Code, Framing, and Counting

- Bytes, Hex, and Encodings That Hide Nothing
- Reversible Mixing: Remainders and XOR
- Writing Your First Byte Functions
- Branches, Errors, and Failing Closed
- Blocks and Unambiguous Framing
- Programs Talking: Requests, Webhooks, and HTTPS
- Powers of Two and Brute-Force Cost
- Collisions by Counting Pairs (Birthday Bound)

### Broken Secrecy: Keys, Ciphers, and Modes

- Name the Attacker Before the Algorithm
- Broken Snippet: The Home-Made XOR Cipher
- Real Keys: Bytes Nobody Can Predict
- AES as a Black Box
- Broken Snippet: ECB Leaks Structure
- CBC: Chaining, IVs, and Padding
- CTR: A Block Cipher as a Keystream
- Abstracting Secrecy: The Guessing Game (IND-CPA)

### Encryption Is Not Integrity: From Editable Ciphertexts to AEAD

- Broken Snippet: Editing an Encrypted Amount
- Broken Snippet: Unauthenticated CBC
- The Padding Oracle
- Hashes: Fingerprints Anyone Can Compute
- MACs and HMAC: Tags Only Key Holders Can Make
- Broken Snippet: The Webhook Check That Leaks Through Time
- Composing Cipher and MAC: Order Matters
- AEAD: One Contract for Secrecy and Integrity
- Binding Context with Associated Data

### Nonce-Management Invariants

- Broken Snippet: Two Messages, One AES-GCM Nonce
- Reuse Also Breaks Forgery Protection
- Counter Nonces and the Restart Problem
- Many Writers, One Key
- Random Nonces and the Birthday Budget
- Designs That Reduce Nonce Risk
- Abstracting the AEAD Guarantee (IND-CCA)
- Audit Drill: Find the Nonce and Tag Bugs

### Key Strength, Derivation, and Hierarchies

- Broken Snippet: AES-256 Keyed by a Password
- Slow, Salted Password Hashing
- Broken Snippet: One Key for Everything
- HKDF from First Principles: Extract, Then Expand
- Domain Separation with Info Labels
- Designing a Key Hierarchy
- Audit Drill: Derivation and Strength Bugs

### Envelope Encryption, KMS, and the Rotation Lifecycle

- Broken Snippet: The Master Key in the Config File
- Envelope Encryption: Wrapped Data Keys
- The KMS Trust Boundary
- Designing the Ciphertext Envelope
- Key Lifecycle States and Cryptoperiods
- Zero-Downtime Rotation: Re-wrap or Re-encrypt
- Compromise Response and Crypto-Shredding
- Design Drill: A Multi-Tenant Personal-Data Store

### Authenticating Service Messages: Exact Bytes, Replay, and Ed25519

- Broken Snippet: Verify One Thing, Act on Another
- Replay: A Valid Tag Can Arrive Twice
- When Verifiers Must Not Forge: Signatures
- Using Ed25519 Correctly
- What Exactly Was Signed?
- Publishing, Rotating, and Revoking Message Keys
- Build-and-Audit Drill: A Webhook Receiver

### PKI and X.509: Whose Public Key Is This?

- Broken Snippet: verify=False
- Certificates: Signed Name-to-Key Statements
- Chains and Trust Anchors
- Time and Authority Checks
- Name Matching: Is This Who I Meant to Call?
- Revocation and Short-Lived Certificates
- Running a Private CA
- Audit Drill: Broken Certificate Validation

### TLS 1.3, mTLS, End-to-End Authenticity, and Capstones

- Agreeing on a Secret in Public
- The TLS 1.3 Handshake
- Traffic Keys, Records, and Early Data
- Mutual TLS: Identity Is Not Permission
- Broken Snippet: Trusting a Forwarded Identity Header
- Authenticity That Survives the Middle
- Capstone I: From Requirement to Construction
- Capstone II: Key Lifecycle for an Unseen System
- Capstone III: Unaided Composition Audit
