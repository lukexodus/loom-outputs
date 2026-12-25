## Chapter 2 Synthesis: Encryption Is Not Integrity: From Editable Ciphertexts to AEAD

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Encryption alone hides data"] --> B["It does not detect edits"]
    B --> C["CTR: flip a bit, the same plaintext bit flips"]
    B --> D["CBC: edit the IV or previous block to flip the next plaintext"]
    D --> E["Visible padding result creates a padding oracle"]
    E --> F["Attacker recovers plaintext without the key"]

    B --> G{"How can a change be detected?"}
    G --> H["Bare hash: anyone can recompute it"]
    G --> I["MAC or HMAC: needs a secret key"]

    I --> J["Verify tag in constant time"]
    J --> K["Encrypt-then-MAC: separate keys, cover header, IV, ciphertext"]
    K --> L["Verify first, then decrypt, one rejection"]
    L --> M["AEAD packages secrecy and integrity"]

    M --> N["Nonce must never repeat under one key"]
    M --> O["AAD binds context: tenant, record, field, format"]
    O --> P["Still open: replay of old values"]
    P --> Q["Trusted version or seen-ID state"]
    M --> R["Still open: any key holder can seal"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or expect A when | Use or expect B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** Encryption **B:** MAC | You need to hide content | You need to detect changes | Ciphertext is edited and accepted |
| **A:** Hash **B:** MAC | The expected digest arrives by a protected route | The data and tag cross an untrusted route | Attacker edits data and recomputes the digest |
| **A:** SHA-256(key ‖ msg) **B:** HMAC-SHA-256 | Never use it as a MAC | You need a standard MAC | Length extension |
| **A:** `==` **B:** `compare_digest` | Comparing public values | Comparing secret-derived values | Timing reveals matching prefix |
| **A:** CTR edit **B:** CBC edit | Edit the byte at the matching ciphertext offset | Edit the same position in the previous block or IV | Wrong byte changes, or a block is scrambled |
| **A:** MAC over plaintext **B:** Encrypt-then-MAC | Avoid for new designs | Composing a cipher and MAC yourself | Decryption happens before authenticity is known |
| **A:** Hand-built composition **B:** AEAD | An existing format requires it | New designs, by default | Missed IV, key separation or framing |
| **A:** CBC IV **B:** AEAD nonce | Must be unpredictable and fresh | Must be unique per key | Predictable IV or repeated nonce |
| **A:** Plaintext **B:** AAD | The value must be secret | The value may be visible but must match | Secrets exposed in AAD |
| **A:** Context binding **B:** Freshness | Stopping a value being moved | Stopping an old value being reused | A valid old record is accepted |

**Source check** (the scenarios below are invented, and the byte arithmetic is worked by hand):

- NIST's December 2026 draft revision of SP 800-38A states that CBC, CFB, OFB and CTR are malleable. It is still a public draft, not final. [csrc.nist.gov](https://csrc.nist.gov/pubs/sp/800/38/a/r1/ipd)
- RFC 5116 defines associated data as authenticated but left unencrypted, and puts anti-replay and access control decisions outside the AEAD interface. [ietf](https://www.ietf.org/rfc/rfc5116.txt)

### Interleaved Practice Set

> [!question] 1. The token with a fingerprint  
> A token is `version (2 bytes) ‖ counter block (16 bytes) ‖ CTR ciphertext ‖ SHA-256(all preceding bytes)`. The plaintext begins `amt=100`. The ciphertext byte under the `1` is `0x5E`.
>
> Change the amount to `900`. Which token byte do you edit, what is its new value, and does the server's check stop you?

> [!check]- Answer & Why
>
> - The `1` is at plaintext offset 4, so the token index is $18 + 4 = 22$ (counting from 0).
> - $\Delta = \texttt{0x31} \oplus \texttt{0x39} = \texttt{0x08}$.
> - The new byte is $\texttt{0x5E} \oplus \texttt{0x08} = \texttt{0x56}$.
> - Recompute SHA-256 over the edited bytes and replace the digest. The check passes.
>
> **Why:** CTR gives a predictable edit, and the hash has no secret. Use AEAD, or HMAC with a separate key in an Encrypt-then-MAC design.

> [!question] 2. "But we have a MAC"  
> A cookie is `IV ‖ AES-CBC ciphertext ‖ HMAC-SHA-256(K_mac, ciphertext)`. The plaintext is `role=user` with PKCS#7 padding. The server compares tags with `==`, then answers `bad tag`, `bad padding` or `ok`.
>
> 1. Turn `user` into `root` without a key.
> 2. If `==` is replaced by `compare_digest`, is a padding oracle still possible?
> 3. What extra risk does `==` add?

> [!check]- Answer & Why
>
> 1. XOR IV bytes 5–8 (counting from 0) with `07 1C 0A 06`. The tag still passes because it does not cover the IV. The padding is unchanged.
> 2. **Yes, for one-block ciphertexts like this one.** The IV controls every byte of the only plaintext block, including the padding. The attacker keeps the ciphertext and tag, varies the IV, and reads `bad padding` against other answers. For longer messages, changing the IV alone does not reach the padding in the last block.
> 3. A timing leak may let the attacker build a valid tag for chosen ciphertext, which would reopen the oracle more widely. Whether it can be measured depends on the environment.
>
> **Fix:** tag `header ‖ IV ‖ ciphertext`, use `compare_digest`, and return one rejection. Python notes that unequal lengths could still reveal types and lengths, though not values, so fix the tag length in your code. [chromium.googlesource.com](https://chromium.googlesource.com/external/github.com/python/cpython/+/37ecbb7cdd1f930100da0f93f6b8a22cab2ad2bb/Doc/library/hmac.rst)

> [!question] 3. The salary column  
> Each salary is sealed with AES-GCM under one key. The nonce is the record ID. The AAD is built from the row's own `tenant_id`, record ID and the word `salary`, with proper length framing.
>
> What happens in each case?
>
> - A. A salary is updated, and an attacker holds both old and new ciphertexts.
> - B. The old ciphertext and tag are restored after the update.
> - C. Record 7's ciphertext and tag are copied into record 9.
> - D. A query bug loads Tenant A's row while serving Tenant B.

> [!check]- Answer & Why
>
> - **A. Serious break.** The same key and nonce were used twice. The attacker learns the XOR of the two plaintexts, and GCM's forgery protection is also endangered. RFC 5116 requires a distinct nonce for each encryption under a key when nonces are used.
> - **B. Opens.** The old value is authentic. You need a version from a source the attacker cannot roll back.
> - **C. Fails.** The nonce and AAD used to open no longer match.
> - **D. Opens and leaks.** AAD copied from the row agrees with the row. Build it from the caller's authorized tenant instead, and also fix the query.  
>   [datatracker.ietf.org](https://datatracker.ietf.org/doc/html/rfc5116)  
>   **Why:** AEAD checks exactly the inputs you supply. Use a fresh nonce for every seal.

> [!question] 4. The careful-looking webhook  
> A handler checks `SHA-256(secret ‖ body)` with `compare_digest`. It reads `account` from the URL query string and `amount` from the body. An attacker has captured one real request.
>
> Can the attacker (a) add data to the body, (b) change the account, or (c) resend the request?

> [!check]- Answer & Why
>
> - **(a) Yes, through length extension.** The attacker may need to try secret lengths, and the result includes padding bytes before the added data. The business effect depends on how the parser reads them.
> - **(b) Yes.** The account is outside the tag's input.
> - **(c) Yes.** An unchanged message keeps a valid tag.
>
> **Why:** constant-time comparison fixes only the comparison. Use HMAC, authenticate an unambiguous encoding that includes the account and a unique event ID, and record processed IDs.

### Novel Transfer Challenge

> [!question] Offline ferry gates  
> Ferry gates have no network. Each ticket is a QR code containing `IV ‖ AES-CBC(K, "class=ECO;trip=0900;seat=14") ‖ CRC32(IV ‖ ciphertext)`. The ticket server and every gate hold `K`.
>
> The operator wants:
>
> 1. No class upgrades.
> 2. No use on a different trip.
> 3. No boarding twice with copies.
> 4. No ticket forgery using a stolen gate.
>
> Show one attack on the current design. Then redesign it, and say which goals your design cannot fully meet.

> [!check]- Answer & Why  
> **Attack:** `ECO` sits at offsets 6–8 of the first block. To get `BIZ`, XOR IV bytes 6–8 with `07 0A 15`, then recompute the CRC. CRC32 has no key.
>
> **Redesign:**
>
> - Seal each ticket with AEAD, including a unique ticket ID.
> - Give every seal a unique nonce, coordinated safely if several servers issue tickets.
> - Build AAD from a constant format label and the **gate's own** current trip ID, including the date. Put the same framing into the issuing code.
> - Release no field until `open` succeeds, and show one rejection message.
> - Have each gate record used ticket IDs.
>
| Goal | Result |
| --- | --- |
| No upgrades | Met while `K` stays secret |
| No other trip | Met through AAD, given unique trip IDs and a correctly set gate |
| No double boarding | Met at one gate with durable state. **Not met** across gates that cannot share state |
| No forgery from a stolen gate | **Not met.** A gate holding `K` can seal tickets as well as open them |
>
> **Why:** AEAD detects edits but supplies neither freshness nor a split between "may verify" and "may create". Separate keys per trip would limit the damage from a stolen gate. Public-key signatures, outside this chapter, let gates verify without being able to sign. Signatures do not hide the ticket contents.
