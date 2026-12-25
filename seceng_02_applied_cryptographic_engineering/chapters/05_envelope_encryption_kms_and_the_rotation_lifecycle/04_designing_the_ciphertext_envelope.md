## Designing the Ciphertext Envelope

### Advance Organizer

**Position.** This is Chapter 5, unit 44 of 72. You can already encrypt a record with a **data encryption key (DEK)** and protect that DEK with a **key-encryption key (KEK)**. This unit decides what gets written to disk and how it is read back safely.

**Refreshers.**

- **Unambiguous framing:** variable-length fields need length prefixes, so that two different field lists can never produce the same bytes.
- **Associated data (AAD):** extra bytes that an AEAD (authenticated encryption with associated data) checks for tampering but does not encrypt.
- **KMS trust boundary:** the key management service (KMS) keeps the KEK inside and hands your service a DEK only through an authorized request.

**Problem solved.** An **envelope** is the stored package holding the ciphertext, the wrapped (KEK-encrypted) DEK, and the facts needed to open them. Those facts sit in storage that an attacker may be able to edit. HTTPS protects bytes while they travel, but says nothing about whether a database row was changed after it arrived.

> [!question] Entry Prediction  
> An attacker can edit database rows. They hold no keys and cannot call the KMS. This decryptor is in production (`b64` decodes Base64):
>
> 
>
```python
# BROKEN
def decrypt(row, kms):
    env = json.loads(row.blob)
    dek = kms.unwrap(env["key_id"], b64(env["wrapped_dek"]))
    iv, ct = b64(env["iv"]), b64(env["ct"])
    if env["alg"] == "A256GCM":
        return gcm_open(dek, iv, ct, aad=b"")
    if env["alg"] == "A256CBC":      # old rows
        return cbc_decrypt(dek, iv, ct)
    if env["alg"] == "NONE":         # local testing
        return ct
```
>
> What is the cheapest way to make `decrypt` return a bank account number of the attacker's choice?
>
> - **A.** Break AES-256.
> - **B.** Steal the KEK from the KMS.
> - **C.** Edit two text fields in the row.
> - **D.** Intercept the HTTPS connection.

> [!check]- Answer & Why  
> **C.** Set `alg` to `"NONE"` and put the Base64 of the chosen number in `ct`. The key ID and wrapped DEK are untouched, so the unwrap succeeds, and the code then returns the attacker's bytes.
>
> - AES-256 never runs, so **key length is irrelevant** here.
> - The edit happens in storage, so HTTPS is not involved.
> - Deleting `NONE` is not enough. The CBC branch still lets a stored row choose a path with no tag, where **encryption gives no integrity**.
> - An unrecognized `alg` falls off the end and returns `None` instead of raising an error. That does not fail closed.

### Concrete-to-Abstract Model

#### A grounded envelope

We need to store the 10-byte account number `0012345678`. The **header** is the readable front part of the envelope that says how to process the rest. A **parser** is the function that cuts the stored bytes into these fields.

| Offset | Length | Field | Example | Meaning |
| --- | --- | --- | --- | --- |
| 0 | 1 | `version` | `01` | which layout rules apply |
| 1 | 1 | `alg` | `01` | AES-256-GCM |
| 2 | 1 | `kid_len` | `07` | 7 bytes of key ID follow |
| 3 | 7 | `kid` | `6b 65 6b 2d 70 61 79` | the text `kek-pay` |
| 10 | 2 | `wdk_len` | `00 3c` | 60, most significant byte first ("big-endian") |
| 12 | 60 | `wrapped_dek` | opaque | returned by the KMS |
| 72 | 12 | `nonce` | random | public, used once |
| 84 | 10 | ciphertext | opaque | the account number, encrypted |
| 94 | 16 | tag | opaque | authentication tag |

The header is bytes 0–83, and the whole envelope is 110 bytes. The 60-byte wrapped DEK is an example, since its size depends on the KMS.

#### Four ideas in this layout

| Concept | Job | Failure without it |
| --- | --- | --- |
| **Versioned self-describing header** | Carries every non-secret value needed to parse and open, starting with a layout version | Readers guess the layout from lengths or trial and error |
| **Key identifier** (`kid`) | A short label saying which KEK wrapped this DEK | Readers try several keys, or cannot tell which to use |
| **Context bound to both data and wrapped key** | Ties the DEK *and* the ciphertext to one tenant, record, and field | Valid pieces can be moved to another place |
| **Algorithm allow-list** | A fixed list in code of accepted algorithms; everything else is refused | Stored data chooses how it is checked |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 270" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Envelope coverage and context binding</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="10" y="80" width="55" height="45" />  
<rect x="65" y="80" width="45" height="45" />  
<rect x="110" y="80" width="60" height="45" />  
<rect x="170" y="80" width="65" height="45" />  
<rect x="235" y="80" width="65" height="45" />  
<rect x="300" y="80" width="110" height="45" />  
<rect x="410" y="80" width="80" height="45" />  
<rect x="500" y="80" width="120" height="45" />  
<rect x="620" y="80" width="80" height="45" />  
<path d="M10 70 V55 H490 V70" />  
<path d="M500 70 V55 H620 V70" />  
<rect x="200" y="200" width="310" height="50" />  
<path d="M355 200 V130 M349 140 L355 128 L361 140" />  
<path d="M510 225 H660 V130 M654 140 L660 128 L666 140" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="37" y="107">ver</text>  
<text x="87" y="107">alg</text>  
<text x="140" y="107">kid_len</text>  
<text x="202" y="107">kid</text>  
<text x="267" y="107">wdk_len</text>  
<text x="355" y="107">wrapped DEK</text>  
<text x="450" y="107">nonce</text>  
<text x="560" y="107">ciphertext</text>  
<text x="660" y="107">tag</text>  
<text x="250" y="45">header: readable, fed to the data AEAD as AAD</text>  
<text x="560" y="45">encrypted</text>  
<text x="355" y="222">Context from the application</text>  
<text x="355" y="240">tenant, record, field (not stored here)</text>  
<text x="420" y="170">wrap context</text>  
<text x="600" y="190">data AAD</text>  
</g>  
</svg>

#### Why the header cannot protect itself

The decryptor must read `alg` and `kid` to learn **how** to check the tag. So it uses them *before* any tag has been checked. This gives two separate duties:

1. **Before use:** compare each choice against a list the code owns.
2. **After use:** verify the tag over the whole header, which shows that the header matches what was sealed under that DEK.

The data AEAD receives:

$$
\text{AAD} = \text{label} \,\|\, \text{header} \,\|\, \text{context}
$$

Here $\|$ means "joined end to end". The label is a fixed string naming this purpose, the header marks its own field boundaries with lengths, and each context field is length-prefixed.

```mermaid
flowchart TD
    A["Stored bytes (untrusted)"] --> B{"Known version and algorithm, lengths fit?"}
    B -- no --> X["Reject with one generic error"]
    B -- yes --> C{"Key ID listed for this tenant?"}
    C -- no --> X
    C -- yes --> D["KMS unwraps DEK using wrap context"]
    D -- failure --> X
    D -- success --> E["AEAD open with label, header, context"]
    E -- tag invalid --> X
    E -- tag valid --> F["Release plaintext"]
    S["Application state: tenant, record, field"] --> C
    S --> D
    S --> E
```

**Envelope invariant:** stored bytes may only *select* from choices the code already permits; tenant, record, and field come from the application; no plaintext is released until the tag verifies.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: repair the decryptor

**Step 1: the code owns the choices.** The KMS calls below are an illustrative interface. Real services differ; some take the context as name–value pairs instead of bytes.

```python
ALLOWED = {                       # version -> algorithm ID -> AEAD
    0x01: {0x01: AES_256_GCM, 0x02: CHACHA20_POLY1305},
}
KEY_TABLE = {                     # tenant -> key ID -> KMS key
    "tenant-a": {b"kek-pay": KMS_KEY_A},
}
LABEL_DATA = b"envelope/data"
LABEL_WRAP = "envelope/wrap"

def lp(text):                     # 2-byte length, then the bytes
    raw = text.encode("utf-8")
    return len(raw).to_bytes(2, "big") + raw

def context_bytes(tenant, record, field):
    return lp(tenant) + lp(record) + lp(field)
```

*Why:* there is no entry for "none" or CBC, so no stored byte can reach them. `KEY_TABLE` stops a row from naming any KMS key it likes.

**Step 2: parse strictly.**

```python
class Reject(Exception):
    pass

def parse(blob):
    pos = 0
    def take(n):
        nonlocal pos
        if n > len(blob) - pos:        # slicing alone would return short data
            raise Reject
        piece = blob[pos:pos + n]
        pos += n
        return piece

    version = take(1)[0]
    if version not in ALLOWED:         # decide before reading further
        raise Reject
    alg = take(1)[0]
    if alg not in ALLOWED[version]:
        raise Reject
    kid = take(take(1)[0])
    wdk = take(int.from_bytes(take(2), "big"))
    nonce = take(12)
    header = blob[:pos]                # the stored bytes themselves
    sealed = blob[pos:]                # ciphertext + tag
    if not kid or not wdk or len(sealed) < 16:
        raise Reject
    return version, alg, kid, wdk, nonce, header, sealed
```

*Why the version comes first:* it defines what every later byte means. An unknown version gives the parser no rules to apply, so guessing is unsafe.

**Step 3: open, binding the context twice.**

```python
def open_envelope(blob, tenant, record, field, kms):
    try:
        version, alg, kid, wdk, nonce, header, sealed = parse(blob)
        kek = KEY_TABLE[tenant][kid]
        ctx = context_bytes(tenant, record, field)
        dek = kms.unwrap(kek, wdk, context=lp(LABEL_WRAP) + ctx)
        aad = LABEL_DATA + header + ctx
        return ALLOWED[version][alg].open(dek, nonce, sealed, aad)
    except Exception as error:
        log_internally(error)
        raise Reject from None
```

*Why twice:* the wrap context makes the KMS refuse a wrapped DEK presented for the wrong record, and lets access policy and audit logs see what is being opened. The data AAD ties the ciphertext to the same place and to this exact header.

*Why one error:* different error messages for different failures can become an oracle.

`tenant` must come from the authenticated session, and `record` and `field` from the row the application meant to read.

**Step 4: seal with the mirror image.**

```python
def seal_envelope(plaintext, tenant, record, field, kms):
    version, alg, kid = 0x01, 0x01, b"kek-pay"
    ctx = context_bytes(tenant, record, field)
    dek, wdk = kms.generate_data_key(
        KEY_TABLE[tenant][kid], context=lp(LABEL_WRAP) + ctx)
    nonce = secure_random(12)
    header = (bytes([version, alg, len(kid)]) + kid
              + len(wdk).to_bytes(2, "big") + wdk + nonce)
    aad = LABEL_DATA + header + ctx
    return header + ALLOWED[version][alg].seal(dek, nonce, plaintext, aad)
```

*Why the nonce is safe:* this design requests a new DEK for every seal, so each DEK encrypts one message.

#### Trace the attacks

| Attacker edit | What stops it |
| --- | --- |
| `alg` set to `00` | algorithm allow-list |
| `version` set to `09` | version check |
| `kid` renamed to another KEK | per-tenant key table |
| Whole envelope copied from another record | wrap context, then data AAD |
| Ciphertext and tag copied under this header | tag check |
| A header field changed that affects only interpretation | header inside AAD |

In version 1, many header edits would break decryption even without header AAD, because they change the key or nonce. Do not rely on that. A field that changes only the *meaning* of the plaintext would be silently editable.

> [!question] Faded step  
> Version 2 adds one byte after `alg`, called `fmt`: `01` means text and `02` means integer cents. Version 1 data is always text. Fill blanks (1)–(3).
>
> 
>
```python
ALLOWED[0x02] = {0x01: AES_256_GCM}

# inside parse, after the alg check
if version == 0x02:
    fmt = take(1)[0]
    if fmt not in ______:        # (1)
        raise Reject
else:
    fmt = ______                 # (2)
# ...kid, wdk and nonce as before...
header = blob[:______]           # (3)
```
>
> Then say when the caller may act on `fmt`.

> [!check]- Answer & Why
>
> 1. `{0x01, 0x02}`. Unknown meanings are refused, just like unknown algorithms.
> 2. `0x01`. The version fixes this value in code. Never infer it from the plaintext.
> 3. `pos`, taken after the nonce, so `fmt` is inside the AAD.
>
> The parser must also return `fmt`. The caller may act on it **only after** `open` succeeds. Without header AAD, an attacker could flip `01` to `02`, and the same authentic bytes would be read as a different value.

#### Misconception repair

**"The decryptor should run whatever algorithm the header requests."**

This feels right because the header is "self-describing". But the header *describes*; the code *decides*. An algorithm byte is a selection from a short menu written by you. If any menu entry lacks authentication, an attacker who can edit storage can select it, whatever the key length. Keep the menu to AEADs, scoped by version.

**"Header fields are not secret, so they are safe to trust."**

Secrecy controls who can *read* a value. Integrity concerns whether it was *changed*. A public `kid` can still be rewritten.

AAD detects changes only after a key has been chosen. If an attacker could make your service use a KEK that the attacker controls, they could build an entire envelope with a valid tag. The key table prevents that choice. A valid tag shows that a holder of the DEK sealed these bytes, so **who could have supplied that DEK matters**.

### Exit Check (Production & Transfer)

> [!question] Part 1: audit and explain  
> A service stores lab reports for several clinics. Its header holds `version`, `alg`, `kid`, `tenant_id`, `file_id`, `wrapped_dek`, and `nonce`.
>
> 
>
```python
def open_report(blob, kms):
    h = strict_parse(blob)    # versions and algorithms allow-listed
    kek = KEY_TABLE[h.tenant_id][h.kid]
    ctx = context_bytes(h.tenant_id, h.file_id, "report")
    dek = kms.unwrap(kek, h.wrapped_dek, context=lp(LABEL_WRAP) + ctx)
    aead = ALLOWED[h.version][h.alg]
    return aead.open(dek, h.nonce, h.sealed, LABEL_DATA + h.header + ctx)
```
>
> Clinic B's report can be shown to a user of clinic A. Give the attack, explain why the tag does not catch it, and give the fix.

> [!check]- Answer & Why  
> **Attack:** copy clinic B's entire envelope into the storage slot for one of clinic A's files.
>
> **Why every check passes:** the tenant and file ID are read from the envelope itself. The KMS and the AEAD receive B's original context, so the envelope is perfectly consistent with itself. The tag answers "was this altered?", not "is this the object the user asked for?".
>
> **Fix:** pass `tenant` from the authenticated session and `file_id` from the requested object into `open_report`. Build the key lookup and both contexts from those values. Remove the two IDs from the header, or require them to equal the expected values before any KMS call.

> [!question] Part 2: transfer  
> To cut KMS costs, clinics want one cached DEK to seal up to 1,000 reports of the same clinic. What must change in the context binding and in nonce handling?

> [!check]- Answer & Why
>
> - **Wrap context:** bind the tenant and a purpose label only. A single wrapped DEK shared by 1,000 files cannot be bound to one `file_id`, which would fail to unwrap for the others.
> - **Data AAD:** keep tenant, `file_id`, and field. This is now what stops one file's envelope from standing in for another's.
> - **Cache:** key it by tenant, and enforce the limit of 1,000 seals, counted across all users of that cached key.
> - **Nonces:** "one DEK, one message" no longer holds. Each seal needs a unique nonce under that DEK. A random 96-bit nonce is reasonable at this small message count.
> - **Trade-off:** a stolen DEK now exposes up to 1,000 reports instead of one, and the KMS log no longer records each file opened from cache.

### Retention Anchors

**Core primitives**

- **Header:** version, algorithm ID, key ID, wrapped DEK, nonce.
- **Body:** ciphertext and tag.
- **Outside the envelope:** plaintext DEK, KEK, tenant, record, field.

**Causal edges**

- Header is read before the tag is checked → its choices need allow-lists.
- Version defines the layout → check it first and reject unknown values.
- Header is in the AAD → changes to it are detected.
- Context comes from the application → a transplanted envelope fails.
- Context is in both wrap and data AAD → neither the DEK nor the ciphertext is free to move.

**Boundary conditions**

- A key ID is a lookup hint, never permission to use a key.
- A valid tag does not show that you fetched the right object unless the expected context came from elsewhere.
- Per-record wrap context conflicts with sharing a cached DEK across records.
- Binding context does not detect an older envelope of the *same* record and field being put back. That needs a separate freshness check, such as a version number held in trusted state and included in the context.
- A longer key repairs none of these composition bugs.
