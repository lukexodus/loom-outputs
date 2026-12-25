## Broken Snippet: The Master Key in the Config File

### Advance Organizer

**Where you are.** So far you have built the sealing operation itself: AEAD (encryption that also detects tampering), safe nonces, context binding, and separate keys for separate purposes. This chapter moves to a different question: **where do the key bytes live, and what happens when someone else gets them?**

**Prerequisite refresher (ch04.it03).** One key reused across purposes or tenants gives a large *blast radius*: a single leak damages everything that key touches.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Repository | A folder of source code plus the saved history of every earlier version |
| Config file | A file holding a program's settings |
| Environment variable | A named text value handed to a program when it starts |
| Database row | One record in a table |
| Database backup | A saved copy of the database as it was at one moment |
| Master key | The single top-level secret that protects the data, directly or through keys derived from it |

**The snippet.** A clinic application (TypeScript on Node.js) seals patient fields before storing them.

```ts
// config.ts  (committed to the repository)
export const masterKey = Buffer.from(
  process.env.MASTER_KEY ??
    // sample value; imagine 32 bytes from a secure random generator
    "000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f",
  "hex",
);
```

```ts
// seal.ts
import { createCipheriv, randomBytes } from "node:crypto";
import { masterKey } from "./config";
import { encodeContext } from "./context"; // canonical, length-prefixed

export function sealField(
  tenantId: string, recordId: string, field: string, plaintext: string,
): Buffer {
  const nonce = randomBytes(12);
  const cipher = createCipheriv("aes-256-gcm", masterKey, nonce);
  cipher.setAAD(encodeContext(tenantId, recordId, field));
  const body = Buffer.concat([cipher.update(plaintext, "utf8"), cipher.final()]);
  return Buffer.concat([nonce, body, cipher.getAuthTag()]); // 12 | n | 16 bytes
}
```

The call to AES-GCM is reasonable. The flaw is in where the key comes from.

> [!question] Entry Prediction  
> An attacker obtains an 8-month-old copy of the repository and last night's database backup. They never touch a running server. The key has never changed.
>
> 1. Which rows can they read?
> 2. If you move the key into an environment variable tomorrow, what happens to the data they already hold?

> [!check]- Answer & Why
>
> 1. **Every row sealed under that key, including rows written last night.** The old repository copy contains the key, and the key has not changed since.
> 2. **Nothing happens to it.** Their backup and their copy of the key are on their machine. Your change edits only your system.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the attacker's four steps

| Step | Action | Why it works |
| --- | --- | --- |
| 1 | Read the 64 hex characters in `config.ts` and decode them to 32 bytes | Hex is a keyless encoding, so decoding needs no secret |
| 2 | Take one stored value from the backup and cut it into nonce (12), ciphertext, tag (16) | The layout is written in `seal.ts` |
| 3 | Rebuild the associated data from the tenant ID, record ID and field name | These are identifiers, not secrets |
| 4 | Run AEAD open, then loop over every row | The attacker holds exactly what your application holds |

Context binding still does its job against someone who swaps ciphertexts *without* the key. It does nothing to stop a key holder from reading.

#### Representational: how the two leaks combine

```mermaid
flowchart TD
    R["Leaked repository<br/>config file and history"] --> K["Master key bytes"]
    R --> F["Source code<br/>byte layout and AAD rule"]
    B["Leaked database backup"] --> C["Every sealed value"]
    B --> I["Tenant and record IDs"]
    K --> O["AEAD open in a loop"]
    F --> O
    C --> O
    I --> O
    O --> P["All plaintext"]
```

#### Abstract: two names and one rule

- **Static key exposure:** a key that never changes protects all data, past and future, for as long as it is used. Any copy of it, however old, stays useful.
- **Key stored beside its data:** one theft, or one set of thefts the same attacker can realistically make, yields both the key and the ciphertext. "Beside" is about who can reach both, not physical distance.

> **Invariant:** ciphertext stays confidential only while nobody who holds it can also obtain its key. Check **every copy** of both.

#### Third concept: cost of rotation

**Rotation** means replacing a key with a new one. In this design each sealed value depends directly on the master key, so replacing the key means that every row must be read, opened with the old key, sealed with the new key, and written back.

$$
t = \frac{N}{r}
$$

Here $N$ is the number of rows, $r$ is rows rewritten per second, and $t$ is the time in seconds. Measure $r$ on the whole read, open, seal, write cycle, because the database may be much slower than the cipher.

#### Worked Example: trace, then estimate

**Given:** 400,000 patient rows, 3 sealed fields each. The repository and a backup have leaked. A test run rewrites 250 rows per second. Assume the application is offline during the job, so nothing else changes the rows.

1. **Name the attacker.** They hold the source, the key and a backup. *Why first:* this decides what is already lost.
2. **Count the exposure.** $400{,}000 \times 3 = 1{,}200{,}000$ sealed values are readable. *Why all:* one key sealed all of them.
3. **Make a new key** with a secure random generator and keep it out of the repository. *Why new:* moving the old key does not remove the attacker's copy, or the copy in repository history.
4. **Count the work.** 1,200,000 opens, 1,200,000 seals (each with a fresh nonce), and 400,000 row writes.
5. **Estimate the time.** $t = 400{,}000 / 250 = 1{,}600$ seconds, about 27 minutes.
6. **State what recovery achieves.** Your live rows no longer open with the old key. The stolen backup still does, permanently. So do your own older backups, for anyone holding the old key.

Step 6 is the hard lesson: **re-encryption protects your current copy. It cannot make leaked data secret again.**

If the attacker could also *write* to the database, they could have sealed false values with valid tags. Re-encrypting would then carry those forgeries forward under the new key.

#### Faded Example

> [!question] Complete the trace  
> A utility company has 3,000,000 rows with one sealed field each, under one static key committed 8 months ago. An old repository copy and last night's backup leak. The job rewrites 400 rows per second.
>
> 1. How many rows are exposed?
> 2. How long does re-encryption take?
> 3. What rate would finish it within 1 hour?

> [!check]- Answer & Why
>
> 1. **All 3,000,000 rows in the backup.** The key's age in the leaked copy is irrelevant because the key never changed.
> 2. $3{,}000{,}000 / 400 = 7{,}500$ seconds, which is **2 hours 5 minutes**.
> 3. $r = N / t = 3{,}000{,}000 / 3{,}600 \approx 833.3$, so **at least 834 rows per second**.

### First-Principles Mechanism & Misconceptions

#### Why the cipher cannot save you

AES-GCM turns the problem of protecting much data into the problem of protecting 32 bytes. It does not solve that second problem.

- **Key length:** a random 256-bit key has $2^{256}$ possibilities for someone guessing. Someone who has read the key needs one try.
- **Integrity:** the authentication tag proves a value was sealed by *a holder of the key*. Once an attacker holds it, their forgeries verify.
- **Transport:** HTTPS protects bytes while they travel. It does not protect stored rows or prove who created a stored value.

#### Misconception 1: "Environment variables are a key-management system"

> [!question] Predict  
> The key now exists only in an environment variable. An attacker manages to run their own code inside the application process. Can they get the key?

> [!check]- Answer & Why  
> **Yes.** Their code can read `process.env.MASTER_KEY` just as yours does.

**Refute.** An environment variable only *delivers* a value to a program. Child programs inherit it by default, a sufficiently privileged user on the machine can read it, and diagnostic dumps may capture it. It also gives you no way to replace the key without rewriting the data.

**Repair.** An environment variable can remove the key from the repository. That is a real but narrow gain. Key management covers the key's whole life: where it lives, who can obtain it, how it is replaced, and what happens after a leak.

A safer interim loader fails closed and has no fallback:

```ts
export function loadMasterKey(): Buffer {
  const hex = process.env.MASTER_KEY;
  // require exactly 64 hex characters (32 bytes)
  if (hex === undefined || !/^[0-9a-f]{64}$/i.test(hex)) {
    throw new Error("MASTER_KEY missing or malformed");
  }
  return Buffer.from(hex, "hex");
}
```

This closes the repository path **only if** the value is new and never written into committed files or backups. It does not reduce the cost of rotation.

#### Misconception 2: "Database encryption at rest protects against a compromised application"

**Encryption at rest** means the storage or database layer encrypts files on disk and decrypts them automatically for normal use.

> [!question] Predict  
> Encryption at rest is switched on. An attacker controls the application, which is logged in to the database. What does a query return to them?

> [!check]- Answer & Why  
> **Normal, decrypted database values.** The storage layer cannot tell the attacker's query from the application's. Fields sealed by the application come back sealed, but the attacker controls the program that holds the key.

**Refute.** At-rest encryption defends the stored media, not an authorized connection.

**Repair.** Name the attacker, then check which layer stands in their way.

| Attacker obtains | At-rest encryption only | App sealing, key in repository | App sealing, key only on app server |
| --- | --- | --- | --- |
| Database disk alone | Protected | Protected | Protected |
| Database export (readable copy of the rows) | **Exposed** | Protected | Protected |
| That export plus the repository | **Exposed** | **Exposed** | Protected |
| Control of the running application | **Exposed** | **Exposed** | **Exposed** |

The table assumes the at-rest key is not on the stolen disk and that the database disk holds no application files.

### Contrasting Cases

| Case | Arrangement | Repository and backup stolen | Verdict |
| --- | --- | --- | --- |
| A | Key written in a committed config file | All data readable | Key beside data, through two leaks |
| B | Repository is clean, but the nightly job archives the app folder (with its `.env` settings file) together with the database export | The backup **alone** reveals all data | Key beside data, through one leak |
| C | Key set on the app server only, never in the repository or backups | Nothing decrypts | Survives this attacker, not a server takeover |
| D (non-example) | Source code leaks, but it contains no secret; key held as in C | Attacker learns the algorithm and layout only | Not key exposure: the algorithm may be public |

A and B differ in *where* the mistake is. Scanning the repository would find A and miss B.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: why does a single leak of a static master key endanger rows written both before and after the leak? Why does replacing the key cost work proportional to the number of rows here?

> [!check]- Answer & Why  
> The same bytes open everything sealed under them, and they do not change over time. Rows written later are readable if the attacker also obtains those later ciphertexts. Replacement costs work per row because every stored value was sealed directly under that key, so each must be opened and sealed again.

> [!question] 2. Discrimination  
> Which designs let a theft of repository and/or database backup expose the data?
>
> - P: Key set as an environment variable by a startup script that is committed.
> - Q: Key in a file only on the app server; database backups are stored elsewhere and exclude that file.
> - R: Key kept in a `secrets` table in the same database.

> [!check]- Answer & Why  
> **P and R.** In P the repository holds the key even though the program reads an environment variable. In R the backup carries both key and data. **Q** resists these two thefts, although taking over the app server would still expose everything.

> [!question] 3. Novel transfer  
> A photo service seals 90,000,000 files, averaging 2 MB each, under one static key. The key is found inside a publicly downloadable copy of the program. The job processes 300 MB per second (1 TB = 1,000,000 MB). Assume the job is limited by bytes and new uploads are paused. Estimate the time, and state what finishing it does not fix.

> [!check]- Answer & Why  
> Total data is $90{,}000{,}000 \times 2 = 180{,}000{,}000$ MB, or 180 TB. Time is $180{,}000{,}000 / 300 = 600{,}000$ seconds, about **6.9 days**. Large objects make bytes the limit, so counting files alone would mislead you. Finishing does not protect any copy of the old ciphertext the attacker already took.

> [!question] 4. Spiral link (ch01.it01 and ch04.it03)  
> A team says: "We derive a separate subkey per tenant with HKDF, so a leaked repository exposes only one tenant." The HKDF input key is in the committed config, and the `info` strings are built from tenant IDs. Name the attacker, then judge the claim.

> [!check]- Answer & Why  
> **Attacker:** holds the source and root key, plus a database backup. **The claim is false.** They can run the same HKDF steps for every tenant ID. Compromise spreads *downward* from the root to all subkeys. Separation limits the damage from a leaked subkey, not from a leaked root. Changing the root also changes every subkey, so all rows still need re-encryption.

### Retention Anchors

**Primitives**

- **Static key exposure:** one unchanged key means one leak reaches everything it protects.
- **Key stored beside its data:** the same attacker can get both.
- **Cost of rotation:** here it is every row, with $t = N/r$ (or total bytes divided by byte rate).

**Causal edges**

- Committed key → survives in history and old copies → opens any matching ciphertext obtained later.
- Key plus backup → AEAD open succeeds → confidentiality lost.
- Key plus write access → forged values verify → integrity lost.
- New key plus re-encryption → protects current data → does not recall stolen data.

**Refuted misconceptions**

- An environment variable delivers a key; it does not manage one.
- Encryption at rest does not stop a compromised application.
- A 256-bit key gives no protection once it can simply be read.
