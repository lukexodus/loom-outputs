## Chapter 4 Synthesis: Key Strength, Derivation, and Hierarchies

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A{"Who or what chose the secret?"}
    A -->|"a human"| B["Small guess list"]
    A -->|"secure random generator"| C["32 unpredictable bytes"]

    B --> D["Copied tag or ciphertext allows offline guessing"]
    B -->|"must pass through first"| E["Argon2id: salt, time cost, memory cost"]
    E -.->|"raises price per guess, adds no entropy"| D

    E -->|"to check a password"| F["Record: algorithm, version, cost, salt, hash"]
    E -->|"to get a key"| G["32 bytes of key material"]

    C --> H["HKDF Extract gives PRK"]
    G --> H
    H --> I["HKDF Expand with framed info"]

    I --> J["One key per job per owner"]
    J --> K["Hierarchy: root, tenant, purpose, object"]
    K -->|"a lower node leaks"| L["Damage stays in that subtree"]
    K -->|"the root leaks"| M["Every descendant is computable"]

    N["Ambiguous or repeated info"] --> O["Two jobs share one key"]
    O --> P["A leak or tag crosses between jobs"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you confuse them |
| --- | --- | --- | --- |
| **Argon2id** vs **HKDF** | The input is human-chosen | The input is already hard to guess | HKDF on a password leaves every guess cheap |
| **Argon2id** vs **fast hash** | You check a password | You fingerprint a 32-byte random token | A fast hash lets attackers test passwords quickly |
| **Salt** vs **info** | You randomize Extract or a password hash | You select which key Expand produces | One fresh salt per password record is required; an info label does not replace it |
| **Extract** vs **Expand** | You turn input secret material into a PRK | You turn the PRK into output keys | Swapping salt and IKM gives wrong, incompatible output |
| **Info** vs **AAD** | You bind a *key* to its job | You bind a *ciphertext* to its context | AAD does not separate keys or restrain a key holder |
| **Key length** vs **guess count** | You describe the size of the key space used by the algorithm | You judge how hard *this* key is to rebuild | "AES-256" hides a key made from a weak password |
| **Password verifier** vs **password-derived key** | The server stores it to check logins | It encrypts or tags data, and is not stored | If both are the same bytes, the database holds the key |
| **Independent random keys** vs **derived keys** | You want no shared parent, and can store each key | You want to store one root and rebuild the rest | A derived tree has one point, the root, that exposes everything |
| **Key separation** vs **AEAD or MAC** | You limit what one key can reach | You detect modification | Separate keys alone do not detect edits |

### Interleaved Practice Set

Answer each one before opening it. For code, write yours in an empty file first.

> [!question] Problem 1: The signed export link  
> A server signs download links with HMAC. Its key is:
>
> 
>
```ts
const key = hkdfSync("sha256", officePassphrase, tenantId, "dms:v1:export-link", 32);
```
>
> An attacker holds one valid link (message and tag) and knows the code. The passphrase comes from about 1,000,000 likely candidates.
>
> 1. How can the attacker test a guess?
> 2. Roughly how much entropy is this?
> 3. A teammate says, "Put Argon2id in front and we're done." Assume 0.5 s per guess and 100 guesses in parallel. Is that enough?

> [!check]- Answer & Why
>
> 1. `tenantId` and the label are public. The attacker guesses a passphrase, runs HKDF, computes HMAC over the message, and compares it with the tag. This is entirely offline, so server rate limits never apply.
> 2. $H = \log_2 10^6 \approx 19.9$ bits, despite the 32-byte output.
> 3. No. The worst case is $10^6 \times 0.5 / 100 = 5{,}000$ seconds, about 83 minutes. Argon2id raises the price of each guess, but the list is still short.
>
> **Fix:** generate the signing secret as 32 bytes from a secure random generator. No human needs to remember a server key. Then use HKDF with the label. Links signed with the old key should stop being accepted.

> [!question] Problem 2: Write the derivation yourself  
> This builds the `info` for a per-document key:
>
> 
>
```ts
const info = `v1:${req.body.tenant}:${req.body.docId}`;
```
>
> 1. Give two different `(tenant, docId)` pairs that produce the same key.
> 2. Name the second bug.
> 3. Without looking back, write `frame(fields)` and `deriveKey(parent, fields)` in TypeScript.

> [!check]- Answer & Why
>
> 1. `("a", "b:c")` and `("a:b", "c")` both give `v1:a:b:c`. Same PRK and same info means the same key.
> 2. The tenant comes from an unchecked request field. A caller can ask for another tenant's key. Take it from the authenticated identity, and check that the caller may access that document.
> 3. One correct version:
>
> 
>
```ts
import { hkdfSync } from "node:crypto";

function frame(fields: string[]): Buffer {
  const parts: Buffer[] = [];
  for (const field of fields) {
    const bytes = Buffer.from(field.normalize("NFC"), "utf8");
    const length = Buffer.alloc(2);
    length.writeUInt16BE(bytes.length);
    parts.push(length, bytes);
  }
  return Buffer.concat(parts);
}

function deriveKey(parent: Buffer, fields: string[]): Buffer {
  const okm = hkdfSync("sha256", parent, Buffer.alloc(0), frame(fields), 32);
  return Buffer.from(okm);
}
```
>
> Call it as `deriveKey(root, ["dms", "v1", "doc-encryption", tenantId, docId])`. Node's `hkdfSync` runs both Extract and Expand. That is a sound derivation step, but its output differs from calling Expand alone, so every side must use the same construction. The total info must stay within 1024 bytes.

> [!question] Problem 3: Four events in one tree
>
> 
>
```plaintext
root (random)
└── tenant A
    ├── doc-encryption
    │   ├── object 101
    │   └── object 102
    └── link-mac
```
>
> 1. A worker must open only object 101. What do you give it?
> 2. Tenant A's `doc-encryption` key leaks. What is exposed?
> 3. The root leaks. A teammate changes every label from `v1` to `v2`. Does that help?
> 4. Object 101 is deleted, and a new document is later given ID 101. What is the problem?

> [!check]- Answer & Why
>
> 1. The object 101 key only. Giving a higher node also gives away everything below it.
> 2. Every object key under that node, past and future, so those documents can be read and forged. Tenant A's `link-mac` key and other tenants stay safe.
> 3. No. The attacker has the root and can compute `v2` keys too. You need a new random root, then re-encryption under keys derived from it. Ciphertext the attacker already copied stays exposed.
> 4. The same path recreates the same key. The new document shares the old key and its nonce count. Never reuse object IDs.

> [!question] Problem 4: The login table that does two jobs  
> The database stores `SHA-256(salt ‖ password)` for login. The app also encrypts each user's private files with a key computed as `SHA-256(salt ‖ password)`.
>
> The database leaks. What can the attacker do? Which of these fixes it: (a) SHA-512, (b) hiding the salt, (c) replacing SHA-256 with HKDF? If none, design the fix.

> [!check]- Answer & Why  
> **The attacker needs no guessing to get the file keys.** The stored login hash *is* the encryption key. Any user's encrypted files that the attacker also holds can be decrypted.
>
> None of the three fixes it. (a) is still fast, and both jobs still share bytes. (b) relies on a value that is not designed to be secret, and reuse remains. (c) is still fast on passwords.
>
> **Fix:**
>
> 1. Run Argon2id once on the password with a fresh per-user salt.
> 2. Expand the result into two keys with different labels: `login-verify` and `file-encryption`.
> 3. Store only the verification value, with algorithm, version, cost and salt. Never store the encryption key.
> 4. Compare in constant time.
>
> **Migration:** at each user's next successful login, create the new record and re-encrypt their files. For inactive users, replace the stored value with Argon2id over the old hash and mark the record's version. The live database then no longer holds the raw file key. Their files stay under the old key until they log in, and old leaked copies cannot be repaired.

### Novel Transfer Challenge

> [!question] The ferry gate scanners  
> A ferry operator sells QR tickets. Gate scanners work **offline**. The design is:
>
> 
>
```plaintext
master    = SHA-256(passphrase typed by the operations manager)
ticketKey = HKDF(master, info = "ticket")
logKey    = HKDF(master, info = "ticket")    // encrypts the passenger log, AES-256-GCM
ticket    = payload ‖ HMAC(ticketKey, payload)
```
>
> Every scanner is shipped with `master` so that "it can derive whatever it needs."
>
> 1. Find two independent ways to forge tickets for every route.
> 2. Find the other separation bugs.
> 3. Redesign the hierarchy and say what each scanner holds.
> 4. Name one forgery risk your redesign **cannot** remove, and why.

> [!check]- Answer & Why  
> **1. Two routes to total forgery**
>
> - **Photograph any ticket.** It gives a payload and a tag. Guess a passphrase, run SHA-256, HKDF and HMAC, and compare. Every step is fast and offline.
> - **Steal one scanner.** It holds `master`, so no guessing is needed. Every key, route and future label is computable.
>
> **2. Separation bugs**
>
> - The two `info` values are identical, so `ticketKey` and `logKey` are the same key. Anyone who can check tickets can decrypt logs.
> - All scanners share the log key. One leak opens every log, and all scanners pool one AES-GCM nonce budget.
>
> **3. Redesign**
>
> 
>
```plaintext
root = 32 random bytes                  (stays on the ticket server)
├── ticketKey(route, date) = derive(root, "ferry", "v2", "ticket-mac", route, date)
└── logKey(scannerId)      = derive(root, "ferry", "v2", "log-enc", scannerId)
```
>
> Each scanner holds only the ticket keys for its own route and the next few service dates, plus its own log key. It never holds the root. The scanner must also check that the payload's route and date match the key that verified the tag. Otherwise the wall can be bypassed.
>
> **4. What remains**  
> A stolen scanner can still forge tickets for its route and its loaded dates. With HMAC, whoever can verify a tag can also create one. The hierarchy shrinks the blast radius but cannot separate verifying from forging. That needs digital signatures, where scanners hold only a public key.
>
> Copied genuine tickets are a different problem. Offline scanners that cannot share a "used" list may accept the same ticket at two gates, and key derivation does not address that.
