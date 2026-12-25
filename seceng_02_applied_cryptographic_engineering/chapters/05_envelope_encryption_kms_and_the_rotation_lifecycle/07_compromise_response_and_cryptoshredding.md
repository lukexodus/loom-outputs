## Compromise Response and Crypto-Shredding

### Advance Organizer

**Where you are.** Chapter 5 has built envelope encryption, a key management service (KMS) and planned key rotation. This unit covers the unplanned case: a secret has reached someone who should not have it.

**What you bring.**

- **Key hierarchy (ch04.it06):** a leaked key exposes what sits *below* it in the tree, not its parents or siblings.
- **Re-wrap or re-encrypt (ch05.it06):** re-wrapping changes only the wrapper around a data encryption key (DEK), while re-encrypting uses a new DEK and produces new data ciphertext.
- **KMS trust boundary (ch05.it03):** the key-encryption key (KEK) stays inside the KMS, but whoever is allowed to call "unwrap" can still *use* it.

**Problems solved.** First, when something leaks, what is exposed, what do you do in what order, and what is lost for good? Second, how can destroying keys be used deliberately to delete data?

**Words used here.**

- **Compromise:** someone unauthorized has, or may have, a secret.
- **Credential:** a secret a program presents to prove who it is, for example to the KMS.
- **Database dump:** a full copy of a database's contents.
- **Backup:** a saved copy kept for recovery.
- **Replica:** a second, continuously updated copy of a database.

> [!question] Entry Prediction  
> An attacker copied your database (encrypted records and wrapped DEKs). From a debug log, they also got Tenant A's plaintext DEK. The next morning you rotate the KEK and re-wrap every DEK. What can the attacker still read?
>
> - **A.** Nothing, because the KEK is new.
> - **B.** Nothing, provided you also re-encrypt Tenant A under a new DEK.
> - **C.** Every Tenant A record in their copy that was encrypted under that DEK, whatever you do now.

> [!check]- Answer & Why  
> **C.** The attacker holds two things: the ciphertext and the key that opens it. Decrypting happens on their own machine, with no call to your KMS or database.
>
> **A** fails because the KEK only protects the *wrapped* DEK, and they already have the unwrapped one. **B** is a worthwhile action, but it changes *your* copy of the data, not theirs.

---

### Concrete-to-Abstract Model

#### A broken response script

An application server's KMS credential has appeared in a public log. Someone runs this:

```python
def handle_leak(kms, db, incident):
    kms.rotate_kek("records-kek")          # line 1
    db.rewrap_all_deks()                   # line 2
    incident.close("Data is secure again") # line 3
```

| Line | What the author believed | What actually happens |
| --- | --- | --- |
| 1 | "The old key is dead." | The stolen credential still has permission to unwrap. Rotation typically keeps old KEK versions usable for unwrapping. |
| 2 | "Every record has a fresh key." | Only the wrappers changed. Any DEK the thief already unwrapped still opens its records. |
| 3 | "The problem is over." | Nobody checked what the thief unwrapped or copied. The claim has no evidence behind it. |

The script performed a **rotation** when the situation needed a **scoping** and a **revocation**.

#### Idea 1: Compromise scoping

**Compromise scoping** means working out exactly which data and which guarantees a leak affects. Two conditions must both hold for data to be readable:

$$
\text{Exposed data} = \text{what the leaked secret can open} \;\cap\; \text{what the attacker can obtain}
$$

The symbol $\cap$ means "the overlap of". If you cannot *show* that the attacker could not obtain some ciphertext, count it as obtained.

| What leaked | What it can open | Evidence that narrows the scope |
| --- | --- | --- |
| Stored data only (ciphertext and wrapped DEKs) | No contents, if the construction is sound. Lengths and unencrypted fields are visible. | Confirm that no key or credential leaked with it. |
| One plaintext DEK | Everything encrypted under that DEK | Which ciphertext could they reach? |
| A credential allowed to unwrap (KEK stays in the KMS) | Every DEK they unwrapped with it | Access policy, audit log, time window |
| The KEK bytes themselves (software-held or exported) | Every DEK wrapped under those bytes | Which wrapped DEKs, including old backup copies, could they reach? |
| The root of a derivation tree | Every key derived beneath it | Which ciphertext under any descendant could they reach? |

A 256-bit key that has leaked offers **no** protection. Key length limits guessing, and this attacker does not need to guess.

===MERMAID_DIAGRAM=== below shows scoping for a stolen credential where the KEK itself never left the KMS.

```mermaid
flowchart TD
    C["Stolen KMS credential"] -->|"asks to unwrap"| K["KEK stays inside KMS"]
    K -->|"audit log: unwrapped"| DA["DEK A: exposed"]
    K -.->|"audit log: never requested"| DB["DEK B: not exposed"]
    DA --> RA["Tenant A records the thief copied: readable forever"]
    DA --> FA["New Tenant A writes: at risk until DEK is replaced"]
    DB --> RB["Tenant B records: still closed"]
```

**Scope integrity too.** An AEAD tag shows only that *someone holding the key* produced the ciphertext. If the attacker had a leaked DEK **and** could write to storage, they could have created forged records that pass verification. Encryption with a tag protects integrity only while the key stays secret.

#### Idea 2: Revocation versus rotation

- **Rotation** changes which key *new* writes use.
- **Revocation** withdraws trust: the system stops honoring a credential or key for some or all operations.

| Question | Rotation | Revocation |
| --- | --- | --- |
| What happens to the old secret? | A key usually becomes decrypt-only and is still honored. | A credential is refused. A key is marked compromised and limited to the migration job. |
| Does it stop the thief's further use of your systems? | Not by itself | Yes, on the paths you control |
| Does it affect copies the thief already holds? | **No** | **No** |

Revoking a KMS credential also leaves DEKs sitting in any process's memory. Flush data-key caches or restart the affected processes.

#### The ordered response

| Order | Action | Why it goes here |
| --- | --- | --- |
| 1. **Contain** | Close the leak and revoke the exposed credential. Give the real service a new one and flush caches. Keep the logs. | A new key created while the hole is open can leak the same way. |
| 2. **Switch writes** | Create fresh keys for new data: new DEKs, and a new KEK if KEK bytes leaked. | Stops the exposed set from growing. |
| 3. **Mark compromised** | Only the migration job may decrypt with the exposed keys. | You still need them to move your own data. |
| 4. **Scope** | Use logs, permissions and copy locations. You can start this alongside steps 1–3. | Decides what must be migrated. |
| 5. **Re-encrypt and verify** | Move exposed data to fresh DEKs, then confirm no record still names an old key identifier. | Proves your live data no longer depends on the exposed key. |
| 6. **Destroy** | Destroy the compromised keys, after verification and a decision about old backups. | Destroying early can lose your own data. |
| 7. **Handle the irreversible** | Record what the attacker can read forever. Change any passwords or tokens found inside it and notify those responsible. | Cryptography cannot take back a disclosure. |

#### Idea 3: Crypto-shredding

Now turn key destruction into a tool. Here is a deletion function that does not do what it says:

```python
def delete_user(user_id, key_table):
    key_table.delete(user_id)      # removes the live wrapped DEK
    return "User data destroyed"
```

The live row is gone, but last night's backup of `key_table` still holds the wrapped DEK, and the KEK can still unwrap it. A server may also have the plaintext DEK cached.

**Crypto-shredding** means making data permanently unreadable by destroying *every* copy of *every* key that can open it, instead of hunting down every copy of the ciphertext.

```mermaid
flowchart LR
    L["Live wrapped DEK + KEK"] --> P["User's plaintext"]
    B["Backup wrapped DEK + KEK"] --> P
    M["Cached plaintext DEK"] --> P
    H["Master key that can re-derive the DEK"] --> P
    E["Plaintext export, log or search index"] --> P
```

**Invariant:** data is shredded only when **every** arrow into the plaintext is gone.

This gives the design rules:

1. **Give each deletion unit its own random DEK.** If users must be deletable one at a time, each user needs a separate key.
2. **Do not derive that DEK from a surviving master key.** With `HKDF(master, user_id)`, you can always compute it again, so there is nothing to destroy. Deriving *below* a random per-user DEK is fine.
3. **Control the copies of the wrapped DEK.** For example, put the key table in a separate store with a short, stated backup lifetime.
4. **Bound caches** and flush them on deletion.
5. **Keep plaintext and keys out of logs and exports.** Any plaintext copy needs its own deletion.
6. **Keep a list of deleted user IDs outside the key store,** and apply it after any restore before serving traffic. Otherwise a restore brings deleted keys back.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: a DEK in a debug log

**Facts.** A notes service gives tenants A, B and C one DEK each, wrapped by a KMS KEK. From 1 to 9 March, a debug log containing **B's plaintext DEK** was readable by a contractor. The contractor could also read database backups. Storage permissions show they could not write to the database.

| Step | Decision | Why |
| --- | --- | --- |
| Contain | Stop logging the key, remove the contractor's log and backup access, restrict the log copies, flush B's cached DEK. | Closes the known path while keeping evidence. |
| Switch writes | Create a new DEK for B. | New notes must not use a key the contractor may hold. |
| Mark | Old B DEK is compromised and usable only by the migration job. | Existing notes still have to be migrated. |
| Scope: confidentiality | Treat all B data under that DEK in reachable backups as exposed. | Key and ciphertext were both obtainable. |
| Scope: integrity | Forgery through the database is ruled out. | The contractor had no write access. |
| Scope: neighbors | A and C are unaffected. | Their DEKs are independent of B's. |
| Re-encrypt | Re-encrypt B's records and check that the count under the old key ID is zero. | Re-wrapping would keep the leaked DEK. |
| KEK | No emergency rotation needed. | Neither KEK bytes nor permission to use the KEK leaked. |
| Destroy | Destroy the old DEK's copies once migration is verified. | Old backups of B then need a deliberate decision: give up their old records, or retain the key under tight restriction until they expire. |
| Irreversible | Tell the responsible people that B's backed-up notes may be disclosed. Replace any tokens stored in them. | The contractor's copies are beyond your control. |

#### Faded example: you finish it

> [!question] A stolen worker credential  
> A worker's KMS credential could unwrap the DEKs of all 500 tenants. The thief also copied the database. An audit log the thief could not edit, confirmed complete, shows unwrap calls for tenants **7, 19 and 44** only. You have already revoked the credential.
>
> 1. Which tenants are exposed?
> 2. What key work do those tenants need?
> 3. Must the other 497 be re-encrypted?
> 4. What would rotating the KEK achieve?
> 5. What cannot be undone?

> [!check]- Answer & Why
>
> 1. **Tenants 7, 19 and 44.** Their DEKs were obtained and their ciphertext was copied, so both sides of the overlap hold.
> 2. **New DEKs and re-encryption,** then verification, then destruction of the old DEKs. Re-wrapping is useless because the thief holds the DEKs themselves.
> 3. **No.** The thief has their wrapped DEKs but can no longer ask the KMS to unwrap them. If the log could be incomplete or altered, treat all 500 as exposed.
> 4. **Nothing for 7, 19 and 44.** It can be useful hardening for the other 497: move their wrappers to a new KEK and then destroy the old KEK. The wrapped DEKs in the thief's dump could then never be unwrapped, even with a future stolen credential. The cost is that your own old backups depend on the old KEK too. Some KMS products cannot destroy a single old version, so this may require a separate new KEK.
> 5. **The thief's copy of those three tenants' data.**

#### Worked example 2: when is the deletion finished?

**Facts.** A user requests deletion on 1 April at 12:00. Each user has a random DEK. Caches live 10 minutes. The key store's backups are kept 30 days. Data backups are kept 1 year.

| Path to plaintext | When it disappears | Why |
| --- | --- | --- |
| Live wrapped DEK and replicas | 1 April, shortly after 12:00 | Deleted, then confirmed on replicas |
| Cached plaintext DEK | By 12:10 | Cache lifetime expires, sooner if flushed |
| Wrapped DEK in key-store backups | By 1 May | The last backup containing it expires |
| Data backups (ciphertext only) | Does not delay completion | Without the DEK they cannot be opened |

The deletion is complete on **1 May**, the latest of the key-path dates. It is not complete on 1 April, and it does not take a year. This assumes there are no plaintext copies or stolen copies of the DEK.

#### Misconception repair

**"Rotating protects the data the attacker copied."** It cannot. Their copy does not change when your keys do. Rotation protects *future* writes, provided the leak is closed. Re-encryption protects *your stored copy* from the old key. Neither is retroactive.

**"I destroyed the key, so the data is shredded."** You destroyed *a copy*. A backup, cache, replica, export or derivation path may still supply it. Shredding is a claim about **all** copies, so you need to know where they are before you promise it.

**"Shredding also handles a theft."** It removes copies you control. A thief who already has the DEK keeps it.

> [!note] Technical and legal completion differ  
> NIST's media sanitization guidance (SP 800-88) recognizes a related technique called *cryptographic erase*. Whether your design satisfies a particular legal deletion duty is a separate question for legal counsel.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can destroying one tenant's DEK delete that tenant's data, while re-wrapping that same DEK does nothing against someone who stole it?

> [!check]- Answer & Why  
> The data ciphertext depends on the **DEK**, not on its wrapper. If no copy of the DEK or any way to recreate it survives, nobody can open the ciphertext. Re-wrapping keeps the DEK identical and changes only how your system stores it, so a thief's copy of the DEK still works.

> [!question] 2. Transfer to a new system  
> A company stores sensor readings from customers' devices. Each file key is `HKDF(fleet_root, device_id + file_id)`, with the two IDs unambiguously encoded. A laptop holding `fleet_root` is stolen, and it could also read the file storage but not write to it. Separately, a customer asks you to erase device 17.
>
> 1. What is exposed by the theft?
> 2. Can you crypto-shred device 17?
> 3. What design and ordered actions do you propose?
> 4. What cannot be undone?

> [!check]- Answer & Why
>
> 1. **Potentially every file of every device.** The root can derive every file key, and the laptop could reach the ciphertext. Forgery through storage is ruled out if the read-only limit is verified.
> 2. **Not by destroying a key.** There is no independent device key, and `fleet_root` can re-create every file key. Destroying the root would affect the whole fleet and would not remove the thief's copy. Until you redesign, erase device 17 by deleting its actual files, including backup copies or waiting for them to expire.
> 3. **Design:** one random DEK per device, wrapped by a KMS KEK, with per-file subkeys derived from that DEK using HKDF. **Actions:** cut the laptop's storage access and preserve logs; switch new writes to the new design; mark the root compromised; establish what was accessed; re-encrypt old files and verify; destroy all copies of the root after deciding about old backups.
> 4. **Disclosure of anything the thief copied,** including device 17's files if they were among them. Report that honestly to the affected customers.

---

### Retention Anchors

**Core primitives**

- **Compromise scoping:** what the secret opens, overlapped with what the attacker can obtain.
- **Rotation:** new writes use a new key.
- **Revocation:** the system stops honoring a secret, wholly or for particular operations.
- **Crypto-shredding:** destroy every path to the key, and the ciphertext becomes unreadable.

**Causal edges**

- Leaked parent key → descendants exposed.
- Leaked DEK → re-encrypt, because re-wrapping keeps the same DEK.
- Leaked credential → revoke first, then scope what it unwrapped.
- Leaked key plus write access → forgeries may pass tag verification.
- Per-user random DEK → per-user shredding is possible.
- Per-user key derived from a surviving master → per-user shredding fails.

**Order to remember:** contain → switch writes → mark → scope → re-encrypt and verify → destroy → handle the irreversible.

**Boundary conditions**

- Nothing you do to keys recalls data an attacker already holds in readable form, or holds with its key.
- Scope is only as narrow as your evidence. Incomplete logs mean assuming the wider exposure.
- Shredding is complete when the **last** usable key copy or plaintext copy is gone.
