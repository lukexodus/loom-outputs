## Symmetric encryption and authenticated encryption

### Advance Organizer

In the ordered phases of a web fetch (resolve, connect, **secure**, request, respond, close), this unit supplies the tools behind the "secure" phase. Every layer so far moves bytes, but anyone on the path can read or rewrite them. That includes a neighbor running a capture on shared Wi-Fi and a misbehaving middlebox. The problem here is protecting bytes when both ends already share a secret.

Three one-sentence refreshers:

- **Threat model (ch12.it01):** confidentiality means others cannot read the data, integrity means changes cannot go unnoticed, and authenticity means the data came from who it claims. A passive eavesdropper only reads, while an active attacker can also modify or inject.
- **Bitwise operations (ch00.it02):** XOR toggles bits, and $a \oplus k \oplus k = a$.
- **One-way operations (ch00.it10):** some computations are easy forward and infeasible to reverse. Keystream generators are built in that spirit, so seeing their output does not reveal the key. [Verified: this is a standard design goal]

Defaults for this unit: both ends already hold the same secret key, and how strangers obtain one is deferred to a later unit. Cipher internals are out of scope. The three new ideas are the shared key with a keystream or block cipher as a black box, nonce uniqueness, and AEAD (authenticated encryption with associated data).

> [!question] Entry Prediction  
> Alice and Bob share a secret key. Alice encrypts the text `PAY 100` by XORing each byte with secret bytes that only key holders can produce. An attacker on the path cannot read the result but flips one bit of the ciphertext in transit.  
> (a) Will Bob's decryption reveal that something changed?  
> (b) Alice later encrypts a second message using the same secret bytes. What can the attacker do with the two ciphertexts?  
> Commit to both answers before reading on.
>
> > [!check]- Answer & Why  
> > (a) No. XOR decryption has no step that checks anything. It just XORs, so the flipped bit appears as a flipped bit in the plaintext, with no error. (b) The attacker can XOR the two ciphertexts together. The secret bytes cancel and the XOR of the two plaintexts remains. Both results are derived step by step below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one message by hand

Both ends can generate the same **keystream**, a sequence of secret-looking bytes. The sender XORs plaintext $P$ with it to get ciphertext $C$. Here is `PAY 100` with a made-up keystream:

| Offset | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Plaintext character | P | A | Y | (space) | 1 | 0 | 0 |
| Plaintext $P$ (hex) | 50 | 41 | 59 | 20 | 31 | 30 | 30 |
| Keystream $KS$ (hex) | 9C | 2E | 71 | B5 | 0F | D3 | 68 |
| Ciphertext $C = P \oplus KS$ | CC | 6F | 28 | 95 | 3E | E3 | 58 |

At offset 0, `0x50` is `0101 0000` and `0x9C` is `1001 1100`. XORing bit by bit gives `1100 1100`, which is `0xCC`. Decryption repeats the same operation: `0xCC ⊕ 0x9C = 0x50`, which is `P`. Encryption and decryption are the same function, because XOR with the same bytes twice cancels.

#### Representational: the black-box contract

| Piece | Role | Secret? |
| --- | --- | --- |
| Key $K$ | Shared by both ends | **Yes** |
| Nonce $N$ ("number used once") | Selects which keystream this message uses | **No**, it travels with the message |
| $KS(K, N)$ | Produces as many keystream bytes as the message needs | Output is secret-looking |

A **block cipher** is a keyed, reversible scrambler for one fixed-size chunk, commonly 16 bytes. Feeding it the nonce plus a counter (0, 1, 2, …) yields one chunk of keystream per counter value. This is one common construction, called counter mode. [Verified] You only need the contract, not the scrambling inside.

#### Abstract: the invariant

$$
C = P \oplus KS(K,N) \qquad P = C \oplus KS(K,N)
$$

Confidentiality holds only while $K$ stays secret and each $(K, N)$ pair is used for **one** message.

#### Worked example: tampering without the key

Goal: the attacker wants `PAY 100` to read `PAY 900`, without knowing $K$.

1. Offset 4 holds `'1'` = `0x31`, and the target is `'9'` = `0x39`. The difference is $\Delta = 0x31 \oplus 0x39 = 0x08$, a single flipped bit.
2. The attacker XORs the ciphertext byte at offset 4: `0x3E ⊕ 0x08 = 0x36`.
3. Bob decrypts: `0x36 ⊕ 0x0F = 0x39`, which is `'9'`. He sees `PAY 900` and no error.

The reason is that $(C \oplus \Delta) \oplus KS = (C \oplus KS) \oplus \Delta = P \oplus \Delta$. A change in the ciphertext lands as the *same* change in the plaintext. The attacker needs to know which byte is the amount, not the key.

> [!question] Faded Example  
> Using the same ciphertext, make Bob see `PAY 300`. Fill in: (1) $\Delta$ for `'1'` → `'3'`, (2) the new ciphertext byte at offset 4, (3) what Bob computes.
>
> > [!check]- Answer & Why  
> > (1) $\Delta = 0x31 \oplus 0x33 = 0x02$. (2) $0x3E \oplus 0x02 = 0x3C$. (3) $0x3C \oplus 0x0F = 0x33$, which is `'3'`, so Bob reads `PAY 300`. The attacker's edit equals the plaintext edit because XOR passes the difference straight through.

### First-Principles Mechanism & Misconceptions

#### Why nonce reuse is catastrophic

Suppose two messages share $(K, N)$, so they share one keystream:

$$
C_1 = P_1 \oplus KS, \qquad C_2 = P_2 \oplus KS
$$

The attacker sees both, and the nonce is public anyway. XOR them:

$$
C_1 \oplus C_2 = P_1 \oplus KS \oplus P_2 \oplus KS = P_1 \oplus P_2
$$

The keystream, the only secret in the system, cancels itself. With `PAY 100` as $C_1$ and a second message `PAY 250` encrypted under the same keystream, the attacker sees:

| Offset | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $C_1$ | CC | 6F | 28 | 95 | 3E | E3 | 58 |
| $C_2$ | CC | 6F | 28 | 95 | 3D | E6 | 58 |
| $C_1 \oplus C_2$ | 00 | 00 | 00 | 00 | 03 | 05 | 00 |

Zeros mean the plaintexts match at that offset. Non-zeros mark exactly where they differ, and by how much. Protocol text is highly predictable (`GET /`, `HTTP/1.1`). If the attacker knows or guesses any part of $P_1$, then $P_2 = (C_1 \oplus C_2) \oplus P_1$ reveals the same part of $P_2$. Knowing all of $P_1$ even recovers $KS = C_1 \oplus P_1$, which decrypts anything else under that pair.

> [!question] Faded Example  
> The attacker knows $P_1$ is `PAY 100`, so offsets 4–5 are `0x31 0x30`. Using the table, recover offsets 4 and 5 of $P_2$ and say what they spell.
>
> > [!check]- Answer & Why  
> > $0x31 \oplus 0x03 = 0x32$ (`'2'`) and $0x30 \oplus 0x05 = 0x35$ (`'5'`), so $P_2$ has `25` at those offsets (the amount is `250`). The known plaintext acts as a key for the unknown one, because the shared keystream cancelled.

#### Misconception 1: "Encryption also guarantees the data wasn't modified"

> [!question] Predict  
> Bob decrypts and gets `PAY 900` with no error. Can he conclude Alice sent that?
>
> > [!check]- Answer & Why  
> > **Refute:** No. The tampering example produced a perfectly valid-looking plaintext. Decryption has no failure path. It always outputs something. **Repair:** encryption hides content, and a separate mechanism must detect changes. Real AEADs bundle that mechanism in, as shown below.

**Spiral link (ch03.it03):** the frame check sequence catches accidental corruption using a public rule. Anyone, including an attacker, can recompute it after an edit. CRC is also XOR-linear, so a change in the data changes the check value by an amount that depends only on $\Delta$. WEP, the original Wi-Fi security, encrypted a CRC along with the data. Attackers could fix up the encrypted CRC without the key. [Verified] WEP also used a 24-bit nonce-like value, only $2^{24} = 16{,}777{,}216$ possibilities, so repeats were inevitable on a busy network. [Verified] It failed on both counts of this unit.

#### Misconception 2: "A nonce is a secret"

> [!question] Predict  
> Bob must decrypt Alice's message. Where does he get the nonce, and does the attacker seeing it break anything?
>
> > [!check]- Answer & Why  
> > **Refute:** Bob needs the nonce to regenerate the keystream, so it travels in the clear (or is a public counter such as a message number). Seeing it does not help the attacker without $K$. **Repair:** the secret is the key. The nonce's job is uniqueness. Reuse is catastrophic even though the nonce is public. Safe schemes use a per-key counter, or random values long enough that repeats are astronomically unlikely. A counter restored from a snapshot or reset after a reboot can silently repeat.

#### AEAD: encrypt and authenticate, with associated data

An **AEAD** (authenticated encryption with associated data) closes the gap. It takes the key, nonce, plaintext, and optional **associated data** (AD). AD is bytes that stay readable, such as a header with a sender ID and message number, but must not be alterable. It produces a ciphertext plus a **tag**, a short check value (16 bytes in common designs) that only key holders can compute. AES-GCM and ChaCha20-Poly1305 are real examples. [Verified]

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 310" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>AEAD message on the wire and the open contract (svg_diagram)</title>  
<text x="20" y="22" fill="`#1a1a1a`" font-weight="bold">What travels on the wire (sender ran seal)</text>  
<rect x="20" y="34" width="130" height="46" fill="`#dbe8fb`" stroke="`#3b5f94`" />  
<text x="85" y="62" text-anchor="middle" fill="`#1a1a1a`">nonce</text>  
<rect x="150" y="34" width="170" height="46" fill="`#fff1c9`" stroke="`#9a7b1a`" />  
<text x="235" y="62" text-anchor="middle" fill="`#1a1a1a`">associated data</text>  
<rect x="320" y="34" width="280" height="46" fill="`#dcdcdc`" stroke="#555" />  
<text x="460" y="62" text-anchor="middle" fill="`#1a1a1a`">ciphertext</text>  
<rect x="600" y="34" width="140" height="46" fill="`#f9d9d9`" stroke="`#a03b3b`" />  
<text x="670" y="62" text-anchor="middle" fill="`#1a1a1a`">tag</text>  
<g font-size="12" fill="`#1a1a1a`" text-anchor="middle">  
<text x="85" y="98">public;</text><text x="85" y="113">never repeats</text>  
<text x="235" y="98">readable by anyone;</text><text x="235" y="113">edits detected</text>  
<text x="460" y="98">unreadable without the key;</text><text x="460" y="113">edits detected</text>  
<text x="670" y="98">key-dependent</text><text x="670" y="113">check value</text>  
</g>  
<line x1="380" y1="125" x2="380" y2="160" stroke="#444" stroke-width="1.5" marker-end="url(#arr)" />  
<rect x="150" y="162" width="460" height="40" fill="`#eef2f7`" stroke="#445" />  
<text x="380" y="187" text-anchor="middle" fill="`#1a1a1a`">receiver runs open(key, nonce, AD, ciphertext, tag)</text>  
<line x1="270" y1="202" x2="200" y2="250" stroke="#444" stroke-width="1.5" marker-end="url(#arr)" />  
<line x1="490" y1="202" x2="560" y2="250" stroke="#444" stroke-width="1.5" marker-end="url(#arr)" />  
<rect x="60" y="252" width="280" height="44" fill="`#d8f0dc`" stroke="`#2f7a3f`" />  
<text x="200" y="271" text-anchor="middle" fill="`#1a1a1a`">plaintext released</text>  
<text x="200" y="288" text-anchor="middle" font-size="12" fill="`#1a1a1a`">all inputs unmodified, right key</text>  
<rect x="420" y="252" width="280" height="44" fill="`#f9d9d9`" stroke="`#a03b3b`" />  
<text x="560" y="271" text-anchor="middle" fill="`#1a1a1a`">FAIL: no plaintext released</text>  
<text x="560" y="288" text-anchor="middle" font-size="12" fill="`#1a1a1a`">any bit changed, or wrong key</text>  
</svg>

The contract, with no cipher internals:

- **Seal:** $(K, N, AD, P) \rightarrow (C, T)$. **Open:** $(K, N, AD, C, T) \rightarrow P$ or **FAIL**.
- A change to $C$, $T$, $AD$, or $N$, or the wrong key, makes open fail. A blind guess at a 16-byte tag succeeds with probability about $2^{-128}$.
- AD is not encrypted but is bound to the ciphertext, so a valid ciphertext cannot be moved under a different header.
- The $(K, N)$ rule still applies. Reuse leaks as before, and for AES-GCM it also lets attackers forge tags. [Verified]

**Boundaries:** AEAD does not hide message lengths, who talks to whom, or timing. A captured valid message, resent unchanged, still verifies, so replays and dropped messages need protocol-level defenses such as sequence numbers, like TCP's.

### Contrasting Cases

| Case | Key / nonce | Attacker learns from reading | Attacker edits undetected? | Verdict |
| --- | --- | --- | --- | --- |
| A. XOR stream, fresh nonce each message | Unique $(K,N)$ | Lengths only | **Yes**, edits are predictable | Confidential, not tamper-proof |
| B. XOR stream, nonce reused | Repeated $(K,N)$ | $P_1 \oplus P_2$, and plaintext if any part is guessed | Yes | Confidentiality broken |
| C. AEAD, fresh nonce, header as AD | Unique $(K,N)$ | Lengths and the header | **No**, open fails | The intended design |
| D. AEAD, nonce reused | Repeated $(K,N)$ | Same leak as B | Forgery possible for AES-GCM [Verified] | Uniqueness rule violated |
| E. **Non-example:** data plus CRC, both encrypted (WEP-style) | Fresh nonce | Lengths only | **Yes**, the attacker adjusts the encrypted CRC | A CRC is not a keyed tag; it guards against accidents only |

Cases A and C differ only in whether verification exists. Cases B and D differ from A and C only in uniqueness. Case E looks like integrity protection but fails because anyone can compute the check value.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Write the encrypt and decrypt formulas for an XOR keystream cipher. Say why they are the same operation, which input is secret, and which must never repeat under one key.
>
> > [!check]- Answer & Why  
> > $C = P \oplus KS(K,N)$ and $P = C \oplus KS(K,N)$. They are the same because $x \oplus k \oplus k = x$. The key $K$ is secret, and the nonce $N$ is public but must never repeat under the same $K$, since repetition reuses the keystream and cancels it out of $C_1 \oplus C_2$.

> [!question] Discrimination  
> Name the failure and the fix for each. (i) A server runs `delete 1` after an attacker flipped a bit in `delete 7`. (ii) After a restart, a sender's counter nonce resets to 0, and two uploads now share one. (iii) A router must decrement a hop-count field in a packet header on every hop. Could that header be associated data protected end to end?
>
> > [!check]- Answer & Why  
> > (i) Missing authentication. Use an AEAD so the tampered message fails to open. (ii) Nonce reuse leaks $P_1 \oplus P_2$. Persist the counter or change the key on restart. (iii) No. AD cannot be changed after sealing, so a field routers legitimately rewrite (like TTL) would make open fail. Only fields that stay constant end to end can be AD.

> [!question] Novel transfer  
> Key and nonce are reused. The attacker knows $P_1$ = `OK` (`4F 4B`), sees $C_1$ = `3A 91` and $C_2$ = `3B 95`. Recover $P_2$, then say what the attacker learns even without knowing $P_1$.
>
> > [!check]- Answer & Why  
> > $C_1 \oplus C_2 = 01\ 04$. Then $P_2 = (01\ 04) \oplus (4F\ 4B) = 4E\ 4F$, which is `NO`. Without $P_1$, the attacker still learns $P_1 \oplus P_2 = 01\ 04$, so the messages differ in exactly one bit at one byte and three bits at the other. That is enough to guess from context.

> [!question] Spiral link (ch03.it03)  
> A frame check sequence catches a bit flipped by a noisy cable but not one flipped by an attacker. What property of an AEAD tag fixes this?
>
> > [!check]- Answer & Why  
> > The frame check sequence is computed by a public rule, so an attacker can recompute it after editing. The tag depends on the secret key, so without the key an edit cannot be paired with a matching tag, and open fails.

### Retention Anchors

- **Primitives:** key (secret), nonce (public, unique per key), keystream, ciphertext, tag (16-byte key-dependent check), associated data (readable, tamper-evident).
- **Causal edges:**
  - same $(K,N)$ ⇒ same keystream ⇒ $C_1 \oplus C_2 = P_1 \oplus P_2$.
  - XOR cipher ⇒ editing $C$ by $\Delta$ edits $P$ by $\Delta$ ⇒ edits are predictable and silent.
  - the tag depends on the key ⇒ attackers cannot recompute it ⇒ any change makes open fail.
  - AD feeds the tag ⇒ header edits fail, but fields routers rewrite cannot be AD.
- **Refuted:** encryption does not imply integrity (WEP's encrypted CRC failed), and a nonce is not a secret (it is public, and its job is uniqueness).
- **Coming next (ch12.it03):** how a tag-like check value is built, and where keys come from.
