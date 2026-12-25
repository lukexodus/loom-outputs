---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Static Master Key] A developer deletes a committed master key in a new commit. Why is the key still exposed?
A: It survives in repository history and in existing clones and copies.
Extra: Anyone holding the key can open matching ciphertext obtained later, so replace the key and migrate the data.

---

Q: [Ch5 / Static Master Key] A config secret is moved into an environment variable. What problem remains unsolved?
A: Key management: the variable only delivers the key, with no lifecycle, usage control, or rotation.
Extra: A process or operator able to read the environment can still copy the key.

---

Q: [Ch5 / Leak Impact] A thief has a database backup and its AEAD key. What does additional *write* access to the live database put at risk?
A: Integrity, because the thief can create forged values that pass tag verification.
Extra: The backup plus key already breaks confidentiality; AEAD authenticity depends on the key staying secret.

---

Q: [Ch5 / Rotation Cost] One key directly encrypts 90 million rows, and migration handles 5,000 rows/s. What is the ideal time to re-encrypt everything?
A: 18,000 seconds, or 5 hours.
Extra: $t = N/r$; throttling, retries, and verification make the real migration longer.

---

Q: [Ch5 / Envelope Roles] How do the jobs of a DEK and a KEK differ?
A: A DEK encrypts data; a KEK encrypts only DEKs.
Extra: This keeps the long-lived key away from bulk data and lets the KEK remain in a separate trust boundary.

---

Q: [Ch5 / Wrapped DEKs] Why can a wrapped DEK safely be stored beside its ciphertext?
A: It is itself ciphertext and cannot be opened without access to the KEK.
Extra: The protection fails if the attacker gets the KEK or permission to unwrap.

---

Q: [Ch5 / Multiple Readers] Three recipients with separate KEKs need the same 20 GB object. How can you avoid three encrypted copies of the body?
A: Encrypt the body once under one DEK, then wrap that DEK separately for each recipient.
Extra: Removing one wrapped copy does not revoke a recipient who already obtained the DEK.

---

Q: [Ch5 / Nonce Safety] A system uses envelope encryption but reuses one DEK with a fixed AEAD nonce. Why is it still broken?
A: Different messages repeat the same key–nonce pair.
Extra: Wrapping the key does nothing to repair unsafe use of that key on the data.

---

Q: [Ch5 / KMS Boundary] What does a non-exportable KEK protect against when an attacker compromises the application?
A: Copying the KEK itself, but not misusing whatever unwrap permission the application has.
Extra: Narrow permissions, rate limits, and audit logs help limit or detect that use.

---

Q: [Ch5 / Data-Key Generation] Why does a KMS data-key request return both plaintext and wrapped forms of the new DEK?
A: The plaintext form encrypts the data now; the wrapped form is stored for later decryption.
Extra: The plaintext DEK must never be persisted in the envelope.

---

Q: [Ch5 / Policy vs Audit] How does a KMS policy differ from its audit log?
A: Policy decides who may ask; the audit log records who asked.
Extra: A log supports detection and scoping but does not by itself block a request.

---

Q: [Ch5 / Data-Key Cache] What security cost comes with reusing a cached DEK to reduce KMS calls?
A: One stolen DEK or memory snapshot can expose more data.
Extra: Bound age, use, and entry count; fewer KMS calls also mean less detailed usage evidence.

---

Q: [Ch5 / Envelope Header] Why must an algorithm ID read from the header be checked against an allow-list?
A: The application acts on it before the AEAD tag has been verified.
Extra: AAD detects header changes only when verification runs, so untrusted choices need prior constraints.

---

Q: [Ch5 / Key ID] An envelope names a valid key ID belonging to another tenant. Why must the application not simply use it?
A: A key ID is a lookup hint, not authorization.
Extra: The caller's trusted context must determine which keys are permitted.

---

Q: [Ch5 / Context Binding] Why must expected tenant, record, and field come from the application rather than the stored envelope?
A: An attacker who moves or edits the envelope could also supply matching context.
Extra: The check must compare the ciphertext with what the application intended to fetch.

---

Q: [Ch5 / Context Binding] What additional movement is blocked by binding context to the DEK wrap as well as the data ciphertext?
A: Transplanting the wrapped DEK into another context.
Extra: Data AAD binds the body; wrap AAD separately binds the key.

---

Q: [Ch5 / Cache Boundary] Why does a per-record wrapping context conflict with sharing one cached DEK across records?
A: Its stored wrapped copy is bound to one record and will not unwrap under another record's context.
Extra: Choose a broader wrap context or separate DEKs, and accept the resulting scope or performance tradeoff.

---

Q: [Ch5 / Replay Boundary] A record's old, valid envelope replaces its newer value. Why can context binding still accept it?
A: The record and field context are unchanged.
Extra: Freshness needs trusted state, such as an expected version included in the context.

---

Q: [Ch5 / Lifecycle States] How does an active key differ from a decrypt-only key?
A: An active key may protect new data and process old data; a decrypt-only key may only process.
Extra: Every state should also have a defined trigger for its next transition.

---

Q: [Ch5 / Retired vs Compromised] Why should a compromised key not be treated like an ordinary decrypt-only key?
A: A decrypt-only key is retired but trusted; a compromised key has lost that trust.
Extra: Any continued processing should be tightly controlled for recovery, and its results may need independent validation.

---

Q: [Ch5 / Cryptoperiod] A key has no known leak but reaches its usage limit. Should it remain active?
A: No. Stop protecting new data with it and switch to a new key.
Extra: Time, volume, and design changes can require rotation without compromise.

---

Q: [Ch5 / Usage Budget] A key allows $2^{32}$ encryptions across 16 equal writers. What can each writer safely be allocated?
A: At most $2^{28}$ encryptions.
Extra: The budget belongs to the key, so it is summed over all writers rather than reset per writer.

---

Q: [Ch5 / Deployment Order] Why deploy support for a new envelope format to readers before enabling new writes?
A: Otherwise some running reader may receive data it cannot parse or decrypt.
Extra: Rollback-eligible versions must also understand everything already stored.

---

Q: [Ch5 / Re-wrap vs Re-encrypt] You are retiring a healthy KEK. Which migration avoids rewriting data bodies?
A: Re-wrap the existing DEKs under the new KEK.
Extra: The body cryptography and bound context must remain unchanged.

---

Q: [Ch5 / Leaked DEK] Why does re-wrapping fail to remediate a leaked DEK?
A: It changes the wrapper, but the same DEK still opens the body.
Extra: Re-encrypt under a fresh DEK; copies the attacker already holds remain exposed.

---

Q: [Ch5 / Concurrent Migration] Why should a background re-encryption use an atomic conditional write?
A: To prevent migration output from overwriting a newer update or mixing incompatible envelope fields.
Extra: Ciphertext, nonce, wrapped DEK, and key ID must change consistently.

---

Q: [Ch5 / Completion Evidence] Why is an absence of decryption errors insufficient proof that an old key can be destroyed?
A: Data that nobody has read produces no error.
Extra: Count and verify migrated data, and account for backups and other retained dependencies.

---

Q: [Ch5 / Credential Compromise] A credential with KMS unwrap permission is stolen. What containment action comes before detailed scoping?
A: Revoke the credential or its relevant permissions.
Extra: Then use logs to scope what it unwrapped; missing evidence requires assuming wider exposure.

---

Q: [Ch5 / Compromise Scope] A leaked DEK has no associated evidence that the attacker reached its ciphertext. When can you narrow the disclosure assessment?
A: Only when reliable evidence shows which matching ciphertext the attacker could and could not obtain.
Extra: Absence of evidence in incomplete logs is not evidence of no access.

---

Q: [Ch5 / Crypto-Shredding] Why does deriving each user's key from a surviving master defeat per-user shredding?
A: The deleted user key can be derived again.
Extra: Independently random per-user DEKs make selective destruction possible.

---

Q: [Ch5 / Shredding Backups] A user's wrapped DEK is deleted from production but remains in a backup, and its KEK still works. Is the data shredded?
A: No. The backed-up DEK can still be unwrapped.
Extra: Every usable key path and plaintext copy must be gone.

---

Q: [Ch5 / Tenant Design] One tenant must be erasable without affecting others. What must be true of its DEKs?
A: They must not protect other tenants' data, and every usable copy must be destroyable.
Extra: Key boundaries should follow what must be exposed or erased together.

---

Q: [Ch5 / App Compromise] A tenant store has a KMS, AEAD, and context binding. Why must its threat model still include compromised application code?
A: That code can use the application's permissions and supply valid context.
Extra: Least privilege limits the reachable data, while monitoring and rate limits help detect or slow abuse.
