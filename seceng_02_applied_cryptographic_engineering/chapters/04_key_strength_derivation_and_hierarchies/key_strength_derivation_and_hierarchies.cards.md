---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Password-derived keys] Why can an AES-256 key computed as `SHA-256(password)` be far weaker than 256 bits?
A: The attacker only has to guess passwords, so only keys from plausible passwords need testing.
Extra: A public, deterministic hash maps each candidate to its key without adding any uncertainty.

---

Q: [Ch04 / Effective entropy] A key is `SHA-256(millisecond timestamp)`, and the attacker knows which day it was made. Roughly how many bits of strength remain?
A: About 26 bits, since $\log_2(86{,}400{,}000) \approx 26.4$.
Extra: Strength follows the number of possible origins, not the 256-bit output length.

---

Q: [Ch04 / Fast-hash boundary] `SHA-256(x)` is used as a key. Why can this be sound when `x` is 32 CSPRNG bytes but not when `x` is a human password?
A: The random bytes are infeasible to guess, while the password comes from a searchable set.
Extra: The weakness lies in the input, and hashing cannot repair it.

---

Q: [Ch04 / Offline guessing] An attacker copies an AES-GCM file encrypted under a password-derived key. What tells them a guess is correct?
A: The authentication tag verifies under the key derived from that guess.
Extra: A public derivation plus copied ciphertext and tag gives a complete local test.

---

Q: [Ch04 / Online vs offline] Why does a five-attempt login lockout fail to protect a stolen encrypted backup?
A: Guesses run on the attacker's machines, so the lockout code never executes.
Extra: Server limits apply only when each guess has to pass through the server.

---

Q: [Ch04 / Logged MAC] A log leaks one webhook message and its HMAC tag, keyed by a human-chosen phrase. What attack is now possible without contacting you?
A: Offline guessing: compute the HMAC under candidate phrases until the tag matches.
Extra: One valid message and tag pair is enough to check guesses.

---

Q: [Ch04 / Entropy estimates] Why can a secret's true strength be lower than its entropy estimate?
A: The estimate assumes a guessing model, and a smarter attacker may reach the secret in fewer guesses.
Extra: $H = \log_2 G$ is only as accurate as the value chosen for $G$.

---

Q: [Ch04 / Fast vs slow hash] Why does a stored login password need Argon2id, while a random 32-byte API token can use a fast hash?
A: The password is guessable, but the random token's search space is already infeasible.
Extra: A slow hash raises cost per guess, which matters when guessing is realistic.

---

Q: [Ch04 / Hashing boundary] Your service must later send a stored third-party password to that provider. Should you store it with Argon2id?
A: No. The original must be recovered, so use encryption with a properly managed key.
Extra: Password hashing supports verification only.

---

Q: [Ch04 / Salt] What attacker advantage does a fresh salt per record remove?
A: Sharing guessing work across records.
Extra: Different salts make the same password hash differently, so each record needs its own computation.

---

Q: [Ch04 / Salted SHA-256] An attacker targets one user's leaked salted SHA-256 password hash. How much does the salt slow them?
A: Essentially not at all, because they know the salt and each guess is still one fast hash.
Extra: Salt separates targets, while a work factor makes guesses expensive.

---

Q: [Ch04 / Salt secrecy] What property does a password salt need in place of secrecy?
A: It must be unique per record and unpredictable in advance.
Extra: The verifier stores it beside the hash, so a database leak exposes it by design.

---

Q: [Ch04 / Memory-hardness] What does memory-hardness add beyond making one password guess slower?
A: It limits how many guesses can run at once.
Extra: Each parallel guess must occupy its own substantial block of memory.

---

Q: [Ch04 / Argon2id limits] A stolen Argon2id hash protects a 4-digit PIN at 0.5 s per guess. About how long does trying every PIN take, one guess at a time?
A: About 83 minutes (10,000 × 0.5 s).
Extra: Argon2id raises the price of each guess but does not enlarge the guess space.

---

Q: [Ch04 / Cost upgrades] Why must each password record keep its own algorithm settings and cost?
A: So old hashes can still be verified after the current settings are raised.
Extra: `verify` follows the record, while `store` follows current policy.

---

Q: [Ch04 / Shared HMAC key] You give a partner your HMAC key so they can verify your messages. What extra power did they get?
A: They can create valid tags for messages of their choosing.
Extra: HMAC creation and verification use the same secret; verify-only access calls for signatures.

---

Q: [Ch04 / Cross-job reuse] A partner holds your webhook HMAC key, and the same bytes also encrypt internal records. What new harm can the partner do to those records?
A: Decrypt any of them they can obtain.
Extra: Sharing a key for one job hands over every other job using those bytes.

---

Q: [Ch04 / Tenant keys] All tenants encrypt with one AES-GCM key. Besides widening a leak, what limit are they now sharing?
A: The key's nonce budget.
Extra: Encryptions by every tenant count against the same key.

---

Q: [Ch04 / AAD vs separate keys] Why can't a tenant ID in AAD replace per-tenant keys against someone who holds the shared key?
A: The key holder can produce a valid tag for any tenant ID they choose.
Extra: AAD binds context to a ciphertext but does not restrict who may create one.

---

Q: [Ch04 / AEAD tag meaning] What does a successfully verified AEAD tag establish about the author?
A: Only that the author held the key.
Extra: It points to your server alone only if no one else holds those bytes.

---

Q: [Ch04 / Verified identity] A server verifies a request with tenant A's key, then acts on the `tenant_id` in the body, which says B. What is the fix?
A: Authorise the action for the tenant whose key verified, and reject a mismatch.
Extra: Separate keys give no wall if the action ignores which key succeeded.

---

Q: [Ch04 / HKDF Extract] In HKDF Extract, which input serves as the HMAC key?
A: The salt, giving `PRK = HMAC(salt, IKM)`.
Extra: The input keying material is the HMAC message, so swapping the two changes the output.

---

Q: [Ch04 / HKDF Expand] Besides `info` and the counter, what goes into block `T(i)` to chain it to the earlier output?
A: The previous block, `T(i-1)`.
Extra: `T(0)` is empty, and every block is an HMAC keyed by the PRK.

---

Q: [Ch04 / HKDF counter] An implementation appends the text `"1"` as the first Expand counter. What should it append?
A: The single byte `0x01`.
Extra: The text character is byte `0x31`, which produces a different output.

---

Q: [Ch04 / HKDF length] Why is HKDF-SHA-256 output capped at 8160 bytes?
A: The counter is one byte starting at 1, allowing 255 blocks of 32 bytes.
Extra: $255 \times 32 = 8160$.

---

Q: [Ch04 / Key slicing] Code calls HKDF twice with the same secret, salt and `info`, each time for 32 bytes, to get two keys. What does it get?
A: The same key twice.
Extra: Derive 64 bytes and take separate slices, or give each purpose its own `info`.

---

Q: [Ch04 / Output length] With the same PRK and `info`, how does a 16-byte HKDF output relate to a 32-byte one?
A: It is the first 16 bytes of the longer output.
Extra: Asking for a different length does not separate keys.

---

Q: [Ch04 / Ambiguous info] With `info = tenant + "-" + purpose`, why can two different jobs receive the same key?
A: Different field pairs, such as (`a-b`, `c`) and (`a`, `b-c`), produce identical bytes.
Extra: Length-prefix each field so the boundaries can be recovered.

---

Q: [Ch04 / Info vs AAD] HKDF `info` binds a key to its job. What does AEAD associated data bind?
A: A ciphertext to its context.
Extra: Both need unambiguous field framing, but they protect different objects.

---

Q: [Ch04 / Canonical bytes] Two services derive different keys for a tenant displayed as `Peña`, despite sharing the secret and code logic. What is a likely cause?
A: They encode `ñ` with different Unicode normalisation forms.
Extra: HKDF compares bytes, so normalise names or use a restricted stable ID.

---

Q: [Ch04 / Parent compromise] A parent key leaks and the derivation fields are public or guessable. What can the attacker compute below it?
A: Every descendant key.
Extra: The secrecy of the whole subtree rests on the parent, not on its labels.

---

Q: [Ch04 / Child compromise] Why does one leaked leaf key not reveal its random parent or its siblings?
A: Derivation is one-way, so the parent cannot be recovered to compute them.
Extra: A guessable root would defeat this, because it could be found by search.

---

Q: [Ch04 / Reversible derivation] A design uses `child = parent XOR SHA-256(public_label)`. What happens if one child leaks?
A: XOR with the label hash recovers the parent.
Extra: From the parent, the attacker can then compute every other child.

---

Q: [Ch04 / Least key] A worker handles only one tenant's files. Should it receive the root key or that tenant's node key?
A: The tenant's node key.
Extra: A leak then exposes only that subtree.

---

Q: [Ch04 / Inner vs leaf keys] Why should a key that derives children not also seal data?
A: Every component that seals with it could also compute all its descendants.
Extra: Keeping inner keys for derivation and leaf keys for use limits each holder's reach.

---

Q: [Ch04 / Reused object ID] A deleted object's ID is reused, and its new encryption counter restarts at zero. Why is this dangerous under AES-GCM?
A: The same key is derived again, so earlier key and nonce pairs repeat.
Extra: A new record is a new key only if its derivation inputs are new.

---

Q: [Ch04 / Root compromise] Why doesn't changing every `info` label repair a leaked root key?
A: The attacker can use the same root to derive keys under the new labels.
Extra: Recovery needs a new secret root and migration of the protected data.

---

Q: [Ch04 / Public origin] A device key is derived with HKDF from its printed serial number and a detailed `info` label. What is the basic flaw?
A: The input is not secret, so others can rebuild the key.
Extra: Salt and `info` can be public, but they cannot supply missing secrecy.

---

Q: [Ch04 / HKDF vs Argon2id] A reviewer says password-derived keys are safe because the code uses HKDF. What essential protection is missing?
A: A slow, memory-hard password derivation step such as Argon2id before HKDF.
Extra: HKDF separates keys but does not make password guesses expensive.

---

Q: [Ch04 / Test limits] Why can encryption round-trip tests pass even when the key is trivially guessable?
A: They check that both sides agree on the key, not that outsiders cannot find it.
Extra: Key strength has to be audited from the secret's origin.
