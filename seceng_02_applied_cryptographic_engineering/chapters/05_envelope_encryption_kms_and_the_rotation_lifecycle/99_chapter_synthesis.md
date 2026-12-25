## Chapter 5 Synthesis: Envelope Encryption, KMS, and the Rotation Lifecycle

**Quick glossary:** a **DEK** (data encryption key) encrypts data. A **KEK** (key encryption key) wraps, meaning encrypts, DEKs. A **KMS** (key management service) holds the KEK. **AEAD** is encryption that also detects tampering. **AAD** (associated data) is context that is authenticated but not encrypted.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Static key beside data: one leak opens everything"] --> E["Envelope: DEK seals data, KEK wraps DEK"]
    E --> K["KMS: non-exportable KEK, policy, audit log"]
    E --> C["Stored envelope: header, ciphertext, tag"]
    A["Context from the application: tenant, record, field"] --> C
    K --> L["Lifecycle: active, decrypt-only, destroyed"]
    C --> M["Migration: readers first, then writers"]
    L --> M
    M --> RW["Re-wrap: retire a healthy KEK"]
    M --> RE["Re-encrypt: leaked DEK or changed body design"]
    K --> X["Compromised app can still use its permissions"]
    X --> R["Contain, switch writes, mark, scope"]
    R --> RE
    RW --> D["Prove no dependencies, then destroy"]
    RE --> D
    D --> CS["Crypto-shredding: every usable key and plaintext copy gone"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean A when | Use or mean B when | Failure if confused |
| --- | --- | --- | --- |
| **DEK** vs **KEK** | Encrypting data | Encrypting DEKs only | One key does all the work, so one leak has a wide reach |
| **Config key** vs **KMS KEK** | A config value only *delivers* a secret | A KMS keeps the key and performs operations on request | Believing an environment variable is key management |
| **Re-wrap** vs **re-encrypt** | Retiring a healthy KEK | DEK leaked, or body cryptography or context changed | The leaked DEK stays in service |
| **Rotation** vs **revocation** vs **destruction** | Rotation: new writes use a new key | Revocation: stop honoring a secret. Destruction: remove the key | Old data is lost, or a leaked credential keeps working |
| **Decrypt-only** vs **compromised** | Retired but still trusted | Trust is lost and exposure must be scoped | A leak is handled as routine retirement |
| **Random per-user DEK** vs **derived user key** | Each user must be erasable on their own | Re-creating the key is acceptable | "Shredded" keys are rebuilt from the surviving master |
| **Valid tag** vs **correct, current record** | The bytes verify under this key and AAD | The expected context and version came from trusted state | A transplanted or old value is accepted |
| **Key ID** vs **permission** | A hint for finding a key | Policy decides who may use it | Attacker-edited headers steer key choice |

> [!info] Source check
>
> - **AWS KMS as one example:** its key rotation does not rotate generated data keys or re-encrypt protected data. For old ciphertext, it decrypts with the key material version that encrypted it. So "rotate" in a KMS console is not the same as re-wrapping your stored DEKs.
> - **Naming:** this chapter's "decrypt-only" corresponds closely to NIST's *deactivated* state, where keys no longer apply protection but may, in some cases, still process it.
> - **AES-GCM with random nonces:** rekeying is required after 2^32 encryptions under one key. NIST has been revising SP 800-38D, so check its current status before quoting it in a design.
> - **Not independently verified:** everything else comes from this chapter's unit anchors or my reasoning from them. [View a markdown version of this page +4](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html?tag=howpremium-20)

### Interleaved Practice Set

> [!question] 1. The backup and the debug line  
> An outsider copied a database backup. The KEK is non-exportable in a KMS, and you have no sign the outsider could call it. You then find that a debug log printed plaintext DEKs for **one tenant's** records. Log access records are incomplete. A teammate says: "Rotate the KEK, re-wrap everything, done."
>
> What is exposed, and what do you do?

> [!check]- Answer & Why  
> **Exposure**
>
> - Assume the outsider may have the logged DEKs, because incomplete evidence means assuming the wider case.
> - Records in the backup that use those DEKs are treated as disclosed. No key operation recalls them.
> - Other records stay protected, as long as the outsider has neither their DEKs nor permission to unwrap.
> - If the outsider also had write access, forged values under a leaked DEK could pass tag checks.
>
> **Response**
>
> 1. **Contain:** stop the logging and restrict every copy of the log.
> 2. **Switch writes** to new DEKs.
> 3. **Mark** the exposed DEKs and records.
> 4. **Scope** what was reachable.
> 5. **Re-encrypt** the live records and verify.
> 6. **Destroy** old material once nothing retained needs it.
> 7. **Handle the irreversible:** notification and follow-up for disclosed data.
>
> **Why the teammate is wrong:** re-wrapping changes the protection around a DEK. The DEK and ciphertext stay the same.

> [!question] 2. The two-hour migration  
> You must re-encrypt 3,600,000 records at a steady 500 records per second. The plan is:
>
> 1. Writers switch to envelope version 2.
> 2. Readers are upgraded.
> 3. A job reads each record, re-encrypts it, and writes it back.
> 4. If the log shows no errors, delete the old key.
>
> How long does the job take, and what is wrong with the plan?

> [!check]- Answer & Why  
> **Time:** $t = N/r = 3{,}600{,}000 / 500 = 7{,}200$ seconds, or **2 hours**. This is a floor at that rate. Throttling and retries add to it.
>
> **Faults**
>
> - **Order:** readers must understand version 2 *before* writers produce it. Rollback-eligible versions must understand it too.
> - **Lost updates:** a user may edit a record between the job's read and write. Use a conditional write that fails if the record changed, then retry.
> - **Weak proof:** unread data makes no noise. Count the remaining old-version records and test that migrated records open.
> - **Early destruction:** check backups, queues, caches, and rollback paths. Keep the old key decrypt-only until nothing retained depends on it.
>
> **A design point to check:** if the data's AAD covers the key ID and wrapped DEK, a later re-wrap would break the data tag. For body-preserving re-wrap, the data AAD should cover only stable fields and context. The wrap operation then protects the wrapped DEK. This is my inference; the anchor "header is in the AAD" does not say which header fields are included.

> [!question] 3. Three edits by someone with database write access  
> The expected tenant, record, and field come from the authorized request. The service allow-lists key IDs.
>
> - (a) Tenant A's envelope is copied into tenant B's row.
> - (b) Last month's envelope is restored into the **same** record and field.
> - (c) The key ID is changed to an unlisted key.
>
> Which edits are caught? What changes if the service reads the context from columns stored beside the envelope?

> [!check]- Answer & Why
>
> - **(a) Caught.** The context expected for B does not match what A's DEK and data were bound to.
> - **(b) Not caught.** The old envelope is authentic for that record and field. You need a freshness check, such as a version number held in trusted state and included in the context.
> - **(c) Rejected** by the allow-list before the key is used. A key ID is only a lookup hint.
>
> **With stored context:** the attacker can copy the envelope *and* its context columns. The check then compares attacker data with attacker data. Edit (a) can succeed wherever the service does not independently confirm which tenant the row should belong to.

> [!question] 4. The busy shared DEK  
> Twelve writers cache the same tenant DEK. Each performs 2,000 AES-GCM encryptions per second with random 96-bit nonces. Each process is configured to stop using the DEK after $2^{32}$ encryptions.
>
> How soon is the key's total budget reached? What is wrong with the limit?

> [!check]- Answer & Why  
> **Combined rate:** $12 \times 2{,}000 = 24{,}000$ per second.
>
> **Time:** $2^{32} / 24{,}000 \approx 178{,}957$ seconds, or about **2.07 days**.
>
> **Fault:** the budget belongs to the **key**, not to the process. Twelve separate limits of $2^{32}$ allow twelve times the intended total.
>
> **Better:** use short-lived DEKs with bounded age and use count, and account for all writers and restarts. A new DEK per encryption removes the sharing altogether, at the cost of more KMS calls.
>
> **Related conflict:** if each wrap is bound to one record, that DEK cannot simply be shared across records. Choose per-record binding, or define a wider wrap context and keep record binding in the data AAD.

### Novel Transfer Challenge

> [!question] The sealed-bid tender portal  
> A portal accepts bid documents. The rules are:
>
> - No one should read a bid before the opening time.
> - A bidder may replace their bid before the deadline, and the old one must not be accepted afterward.
> - Losing bids must become unreadable 90 days after the award, including in backups.
> - The winning bid must remain readable for 10 years.
>
> Assume your KMS can permit "generate data key" separately from "unwrap". Design the key arrangement and state what it **cannot** guarantee.

> [!check]- Answer & Why  
> **One workable design** (others can pass if they meet the same requirements)
>
> - **KEK per tender.** A random DEK per bid submission.
> - **Sealing:** the upload service may generate data keys but not unwrap. It encrypts, stores only the wrapped DEK, and discards the plaintext DEK.
> - **Opening:** unwrap permission goes to a separate opening service, only after the opening time. Requests and policy changes are logged.
> - **Binding:** tender, bidder, document, and submission version go in the context. The current version number lives in trusted state, so an older bid fails the check.
> - **Retention:** before day 90, **re-wrap** the winner's DEK under an archive KEK and verify that the bid opens. Then remove the old wrapped copy, confirm nothing else needs the tender KEK, and **destroy** it.
>
> **Why this boundary works:** deleting losing bids' wrapped DEKs from the live database is not enough. An old backup plus a living tender KEK can recover them. Destroying the tender KEK reaches those backups. The winner has a path under the archive KEK, so it survives. Make sure that new wrapped copy is itself backed up reliably.
>
> **What it cannot guarantee**
>
> - The upload service sees plaintext and the DEK while sealing. If it is compromised then, the KMS does not save the bid.
> - Someone who can change KMS policy may be able to unwrap early. Separate that role and alert on changes.
> - Crypto-shredding does not reach downloads, printouts, extracted text, or other plaintext copies.
> - It fails if any usable DEK or KEK copy survives.
> - Some services delay key destruction, so schedule it early enough to meet day 90. Check your provider's behavior.
