## Domain Separation with Info Labels

### Advance Organizer

**Position.** Chapter 4 is about getting keys right. In the last unit, HKDF first *extracted* a fixed-length pseudorandom key (PRK) from secret input, then *expanded* it into as many output bytes as requested.

**Problem.** One secret often has to serve several jobs: encrypting exports, signing download links, serving many tenants (separate customer organisations sharing one system). Each job needs its own key, or a leak or a valid tag in one job carries into another.

**What you already have.** When you join fields into bytes, the reader must be able to tell where each field ends.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Info parameter** | A byte string given to HKDF's Expand step that says what the output is for |
| **Domain-separation label** | An info value built so that each job (each "domain") gets its own |
| **Unambiguous encoding** | A way of turning fields into bytes where two different field lists never give the same bytes |

> [!question] Entry Prediction  
> `derive(info, length)` runs HKDF-SHA-256 with the same secret and salt on every call.
>
> 
>
```ts
const emailKey  = derive("records-export", 32); // for emailed exports
const reportKey = derive("records-export", 64); // "longer, so it's a new key"
```
>
> What is the relationship between `emailKey` and the first 32 bytes of `reportKey`? Commit to an answer and a reason.

> [!check]- Answer & Why  
> They are **identical**. Expand produces one stream of bytes determined by the PRK and info. The requested length only decides where the stream is cut. Anyone who obtains `reportKey` therefore holds all of `emailKey`.

### Concrete-to-Abstract Model

#### Concrete: look at the bytes

These are real outputs for info `records-export`, using fixed demonstration inputs:

```text
16 bytes: 6466ee2161a59ce05582df6c68e09784
32 bytes: 6466ee2161a59ce05582df6c68e09784 d870634ff5c01b62b28257feede2ee02
64 bytes: 6466ee2161a59ce05582df6c68e09784 d870634ff5c01b62b28257feede2ee02 e37fa1f3...
```

The reason is visible in how Expand is defined (RFC 5869 §2.3). Here $\Vert$ means "join the bytes end to end": [datatracker.ietf.org](https://datatracker.ietf.org/doc/html/rfc5869)

$$
T(1) = \text{HMAC}(PRK,\ info \Vert \texttt{0x01})
$$

$$
T(2) = \text{HMAC}(PRK,\ T(1) \Vert info \Vert \texttt{0x02})
$$

The output is the first $L$ bytes of $T(1) \Vert T(2) \Vert \dots$. The length $L$ never enters an HMAC input. The `info` bytes enter every one.

The RFC describes info as optional, but says its main objective is to tie the derived key material to the application and context. It is not a secret. [ietf](https://www.ietf.org/rfc/rfc5869.txt)

#### Representational: where two jobs merge

Now suppose a program builds info by joining a purpose and a tenant name with hyphens.

```mermaid
flowchart TD
  subgraph BAD["Broken: join with hyphens"]
    A["purpose files, tenant backup-acme"] --> S["records-files-backup-acme"]
    B["purpose files-backup, tenant acme"] --> S
    S --> K["ONE key for two jobs"]
  end
  subgraph GOOD["Fixed: length before every field"]
    C["purpose files, tenant backup-acme"] --> X["info X"] --> K1["key X"]
    D["purpose files-backup, tenant acme"] --> Y["info Y"] --> K2["key Y"]
  end
```

#### Abstract: the invariant

$$
info = \text{Encode}(\text{application},\ \text{purpose},\ \text{version},\ \text{tenant})
$$

**Invariant:** if any field differs, the info bytes differ. With different info, the outputs are unrelated as far as an attacker without the secret can tell. This rests on the standard assumption that HMAC output is unpredictable without its key.

| Field | What it keeps apart |
| --- | --- |
| Application | Two programs that were handed the same secret |
| Purpose | Encryption, link signing, backups, each message direction |
| Version | An old format or algorithm and its replacement |
| Tenant | One customer and another |

NIST's key-derivation guidance (SP 800-108r1, a different KDF family from HKDF) states the same rule: the input encoding must convert the combined information into a unique bit string without ambiguity. [nvlpubs.nist.gov](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-108r1.pdf)

### Worked → Faded Practice + Misconception Repair

#### Worked example: break the label, then fix it

**Requirement.** A records system signs download links with HMAC. Live files use purpose `files`; backup archives use purpose `files-backup`. Tenants choose their own names at signup.

```ts
const info = `records-${purpose}-${tenant}`;   // BROKEN
```

**Step 1: find the field an attacker controls.** It is `tenant`. *Why:* a collision matters most when someone can steer one of the inputs.

**Step 2: move the boundary.** Register a tenant called `backup-acme`:

| purpose | tenant | joined info |
| --- | --- | --- |
| `files` | `backup-acme` | `records-files-backup-acme` |
| `files-backup` | `acme` | `records-files-backup-acme` |

*Why it works:* the hyphen is both the separator and a legal character inside fields, so the bytes don't record where `purpose` ends.

**Step 3: turn it into an attack.** Assume the MAC covers only the file name. The attacker, a legitimate user of `backup-acme`, uploads a file named `2026-payroll.tar` and receives a signed link for it. They send that tag to acme's **backup** download endpoint. The server derives the same key and accepts it. The attacker never learned the key.

**Step 4: put a length before every field.** *Why:* the reader is told how many bytes to take, so no character inside a field can act as a boundary.

```ts
import { hkdfSync } from "node:crypto";

function encodeInfo(fields: readonly string[]): Buffer {
  const parts: Buffer[] = [];
  for (const field of fields) {
    const bytes = Buffer.from(field, "utf8");
    // Reject malformed strings: two of them can turn into the same bytes
    if (bytes.toString("utf8") !== field) throw new Error("ill-formed string");
    if (bytes.length > 0xffff) throw new Error("field too long");
    const len = Buffer.alloc(2);        // 2 bytes, most significant first
    len.writeUInt16BE(bytes.length);    // counts BYTES, not characters
    parts.push(len, bytes);
  }
  return Buffer.concat(parts);
}

function deriveKey(ikm: Buffer, salt: Buffer,
                   purpose: "files" | "files-backup", tenant: string): Buffer {
  const info = encodeInfo(["records", purpose, "v1", tenant]);
  return Buffer.from(hkdfSync("sha256", ikm, salt, info, 32));
}
```

**Step 5: check the two cases that collided.**

```text
X: 00 07 records  00 05 files         00 02 v1  00 0b backup-acme
Y: 00 07 records  00 0c files-backup  00 02 v1  00 04 acme
key X: 406fddf6...
key Y: 69579156...
```

(Text is shown in place of its hex bytes.) The info values differ at the second length, `00 05` against `00 0c`, so the keys differ.

> [!question] Faded step: finish the proof  
> If you can recover the original fields from the bytes, two field lists cannot share an encoding. Fill both blanks.
>
> 
>
```ts
let pos = 0;
while (pos < info.length) {
  const n = info.readUInt16BE(pos);
  const start = ______;
  fields.push(info.subarray(start, start + n).toString("utf8"));
  pos = ______;
}
```
>
> Then hand-encode `["dms", "mac", "v1", "biñan"]` in hex. ASCII: d=`64`, m=`6d`, s=`73`, a=`61`, c=`63`, v=`76`, 1=`31`, b=`62`, i=`69`, n=`6e`. In UTF-8, ñ is `c3 b1`.

> [!check]- Answer & Why  
> Blanks: `pos + 2` (skip the length itself), then `start + n` (jump to the next length).
>
> 
>
```text
00 03 64 6d 73
00 03 6d 61 63
00 02 76 31
00 06 62 69 c3 b1 61 6e
```
>
> The last length is **6**, although `"biñan".length` is 5 in JavaScript. The prefix must count encoded bytes, or the reader cuts the field in the wrong place.

#### Misconception repair

**"A longer output under the same label gives an unrelated key."** The hex above shows otherwise. Change the info to get a separate key. Cutting *non-overlapping* slices from one long output is also valid, but every party must agree exactly on who takes which bytes. RFC 5869 also lets a design include the length inside info. TLS 1.3 does this: its label structure starts with the output length. There, a new length changes the key because it changes `info`. [ietf](https://www.ietf.org/rfc/rfc5869.txt)[android.googlesource.com](https://android.googlesource.com/platform/external/mbedtls/+/d3068af2a/library/ssl_tls13_keys.c)

**"Any string concatenation gives a unique label."**

| Construction | Verdict |
| --- | --- |
| `tenant + version` | Broken: `"1"+"12"` and `"11"+"2"` are both `"112"` |
| Join with a separator that fields may contain | Broken, as in Step 2 |
| SHA-256 of a broken concatenation | Still broken: the inputs collided before hashing |
| `JSON.stringify` of an array of strings | Unambiguous, but other languages may escape differently and derive a different key |
| Length before every field | Unambiguous by construction |

**"Both keys are 256 bits, so we're safe."** In the attack, both keys were 256 bits. They were the *same* 256 bits. Length makes guessing harder and does nothing to separate jobs.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague asks: "Why does changing one character of info give a new key, while doubling the output length doesn't?" Answer in two or three sentences.

> [!check]- Answer & Why  
> Info is part of the input to every HMAC call in Expand, so changing it changes every output block. The length is not an input to those calls; it only decides how many blocks are made and where the result is cut. Unless a design writes the length into info, a longer output begins with the shorter one.

> [!question] 2. Audit a new system  
> A clinic sync service shares one secret between a server and branch devices. Organisation and branch names are free text.
>
> 
>
```ts
const info = [org, branch, "v1"].join("|");
const requestMacKey  = derive(info, 32);                  // branch → server
const responseMacKey = derive(info, 64).subarray(0, 32);  // server → branch
```
>
> Find each way two jobs can share a key, give concrete inputs where needed, and write the replacement.

> [!check]- Answer & Why  
> **Direction collision.** Both keys are the first 32 bytes of the same stream. A captured request tag can be sent back to the branch as if it were a server response (a *reflection* attack), if the message formats allow it.
>
> **Tenant collision.** These both give `san-jose|north|annex|v1`:
>
> - org `san-jose|north`, branch `annex`
> - org `san-jose`, branch `north|annex`
>
> **Missing application name.** Another program using this secret could build the same info.
>
> **Replacement:**
>
> 
>
```ts
const label = (purpose: "request-mac" | "response-mac") =>
  encodeInfo(["clinic-sync", purpose, "v1", org, branch]);
const requestMacKey  = derive(label("request-mac"), 32);
const responseMacKey = derive(label("response-mac"), 32);
```
>
> Purpose separates the directions. Length prefixes preserve the org and branch boundary. A forbidden-character rule for `|` would fix only that one separator problem, and only while every writer enforced it.

### Retention Anchors

**Core primitives**

- **Info:** public context bytes that select which output stream HKDF produces.
- **Label:** application, purpose, version, tenant.
- **Encoding:** every field framed, so the fields can be recovered from the bytes.

**Causal edges**

- Same PRK and same info → same stream. Length only truncates it.
- Ambiguous joining → two jobs share info → they share a key → a tag or leak crosses between them.
- The same framing rule protects associated data (AAD). AAD binds a ciphertext to its context; info binds the key to its job.

**Boundary conditions**

- Separate keys do not add integrity. Encryption still needs AEAD or a verified MAC.
- HTTPS protects the pipe. It does not separate your application's keys or make its tags mean the right thing.
- Take `tenant` from the authenticated identity, never from an unchecked request field.
- Both sides must produce identical bytes. `ñ` can be `c3 b1` or `6e cc 83` in UTF-8, which gives different keys. Normalise names, or use a fixed restricted ID.
- Info should be independent of the input secret. [ietf](https://www.ietf.org/rfc/rfc5869.txt)
- Node's `hkdfSync` limits info to 1024 bytes. [bun](https://bun.com/reference/node/crypto/hkdfSync)

**What was checked.** The HKDF outputs, the hyphen collision and the encoder's bytes were run on Node 22.24.0 (as JavaScript, without the type annotations). The decoder and attack scenario are illustrative and were not run. The NIST wording comes from the August 2022 r1 text, since replaced by r1-upd1 (February 2024), which I did not compare. The TLS 1.3 structure (RFC 8446 §7.1) was checked against library source that quotes it, not the RFC itself.
