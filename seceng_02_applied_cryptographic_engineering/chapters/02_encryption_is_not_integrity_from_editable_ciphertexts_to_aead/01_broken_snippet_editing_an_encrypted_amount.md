## Broken Snippet: Editing an Encrypted Amount

### Advance Organizer

**Goal.** Given an encrypted field whose position and original value you know, change it without the key and predict exactly what the receiver will decrypt.

**Refreshers.**

- **Branches and failing closed (ch00.it04):** code fails closed when anything unexpected leads to rejection instead of continuing.
- **CTR mode (ch01.it07):** CTR turns a key, a nonce and a counter into a keystream, then XORs that keystream with the plaintext.

**When this applies.** The data is encrypted by XOR with a keystream, the receiver runs no separate check for changes, and someone can modify the ciphertext before the receiver reads it.

#### The broken snippet

A shop server puts a payment order in an encrypted **token** (a blob of data handed to the browser, which sends it back later).

```python
import os, base64
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

KEY = os.urandom(32)                      # 256-bit secret, never leaves the server

def ctr_xor(nonce, data):                 # CTR: the same call encrypts and decrypts
    counter_block = nonce + bytes(4)      # 12-byte nonce, then 4-byte counter from 0
    enc = Cipher(algorithms.AES(KEY), modes.CTR(counter_block)).encryptor()
    return enc.update(data) + enc.finalize()

def make_order_token(recipient, amount):  # recipient is already checked: no ";" or "="
    order = f"to={recipient};amt={amount};cur=PHP".encode("utf-8")
    nonce = os.urandom(12)                # fresh for every token
    return base64.b64encode(nonce + ctr_xor(nonce, order))

def pay(token):
    try:
        raw = base64.b64decode(token, validate=True)
        nonce, ciphertext = raw[:12], raw[12:]
        order = ctr_xor(nonce, ciphertext).decode("utf-8")
        fields = dict(part.split("=", 1) for part in order.split(";"))
        charge(fields["to"], int(fields["amt"]))
    except (ValueError, KeyError):
        reject()
```

AES is the block cipher used here. The key is strong, the nonce is fresh, and errors lead to rejection. The code is still broken.

### Name the Attacker First

As in ch01.it01, state what the attacker can do before judging the algorithm. Here the attacker is the customer.

| The attacker can | The attacker cannot |
| --- | --- |
| Read the token stored in their own browser | Read the key |
| **Change** the token before sending it back | Run code on the server |
| See the price (100) and recipient (maria) on screen | See the keystream directly |
| Learn or guess the message layout |  |

An attacker who only reads is **passive**. One who can also change data is **active**.

> [!question] Entry Prediction  
> The order is `to=maria;amt=100;cur=PHP`. The customer flips a single bit in one byte of the token's ciphertext and submits it. What does `pay()` do?
>
> 1. Decryption raises an error, so the order is rejected.
> 2. The whole order decrypts to random-looking garbage.
> 3. Something else. Say what.

> [!check]- Answer & Why  
> **3.** With the right bit, `pay()` charges **900**.
>
> - Not 1: CTR decryption is only XOR. Any ciphertext of any length "decrypts". It has no step that can fail, so it has nothing to fail closed on.
> - Not 2: each keystream byte is XORed with one ciphertext byte at the same position. A change at one position stays at that position.

### Conceptual Why + Worked Example

#### Step 1: One byte by hand

The character `1` is the byte `0x31`. The character `9` is `0x39`. To reproduce the numbers below, this example uses a fixed demo key (`bytes(range(32))`) and nonce (`5e1f9c0a7b3d42e8916fc4d2`). Never fix these in real code.

| Stage | Hex | Bits | Who can compute it |
| --- | --- | --- | --- |
| Plaintext byte `1` | `31` | `0011 0001` | Server, and attacker (saw the price) |
| Keystream byte | `AD` | `1010 1101` | Server |
| Ciphertext byte | `9C` | `1001 1100` | Visible to attacker |
| Difference `31 XOR 39` | `08` | `0000 1000` | **Attacker**, no key needed |
| Edited ciphertext `9C XOR 08` | `94` | `1001 0100` | **Attacker** |
| Server decrypts `94 XOR AD` | `39` | `0011 1001` | The character `9` |

The attacker never used `AD`. They only needed to know **what the byte is now** and **what they want it to be**.

#### Step 2: See the byte lanes

Each column is independent. XOR has no carry (ch00.it02), so nothing spills into a neighbor.

**Byte lanes for the amount digits (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 250" width="100%" role="img" font-family="monospace" font-size="14" fill="currentColor">  
<title>Byte lanes: only the edited column changes (svg_diagram)</title>  
<rect x="205" y="8" width="90" height="232" fill="none" stroke="currentColor" stroke-width="2" rx="6" />  
<text x="10" y="28">plaintext offset</text><text x="250" y="28" text-anchor="middle">13</text><text x="350" y="28" text-anchor="middle">14</text><text x="450" y="28" text-anchor="middle">15</text>  
<line x1="10" y1="38" x2="500" y2="38" stroke="currentColor" />  
<text x="10" y="62">P (original)</text><text x="250" y="62" text-anchor="middle">31 "1"</text><text x="350" y="62" text-anchor="middle">30 "0"</text><text x="450" y="62" text-anchor="middle">30 "0"</text>  
<text x="10" y="94">K (keystream)</text><text x="250" y="94" text-anchor="middle">AD</text><text x="350" y="94" text-anchor="middle">A1</text><text x="450" y="94" text-anchor="middle">AE</text>  
<text x="10" y="126">C = P XOR K</text><text x="250" y="126" text-anchor="middle">9C</text><text x="350" y="126" text-anchor="middle">91</text><text x="450" y="126" text-anchor="middle">9E</text>  
<text x="10" y="158">Δ (attacker's edit)</text><text x="250" y="158" text-anchor="middle">08</text><text x="350" y="158" text-anchor="middle">00</text><text x="450" y="158" text-anchor="middle">00</text>  
<text x="10" y="190">C' = C XOR Δ</text><text x="250" y="190" text-anchor="middle">94</text><text x="350" y="190" text-anchor="middle">91</text><text x="450" y="190" text-anchor="middle">9E</text>  
<line x1="10" y1="202" x2="500" y2="202" stroke="currentColor" />  
<text x="10" y="228">P' = C' XOR K</text><text x="250" y="228" text-anchor="middle">39 "9"</text><text x="350" y="228" text-anchor="middle">30 "0"</text><text x="450" y="228" text-anchor="middle">30 "0"</text>  
</svg>

#### Step 3: The general rule

Let $P$ be the original plaintext, $K$ the keystream and $C = P \oplus K$ the ciphertext, where $\oplus$ means XOR. The attacker picks a difference $\Delta$ and sends $C' = C \oplus \Delta$. The server computes:

$$
P' = C' \oplus K = (P \oplus K \oplus \Delta) \oplus K = P \oplus \Delta
$$

The two copies of $K$ cancel (XOR self-cancellation). To turn an old value into a new one, choose:

$$
\Delta = P_{\text{old}} \oplus P_{\text{new}}
$$

Then $P' = P_{\text{old}} \oplus \Delta = P_{\text{new}}$ at those positions, and $\Delta = 0$ everywhere else.

Two names for what you just saw:

- **Malleability:** someone without the key can change a ciphertext so the plaintext changes in a predictable way.
- **Targeted bit-flipping:** choosing exactly which ciphertext bits to flip, using $\Delta$, to get a chosen plaintext change.

#### Step 4: The tampering code

```python
import base64

def tamper(token, offset, old, new, header_len=12):
    if len(old) != len(new):               # XOR cannot insert or remove bytes
        raise ValueError("old and new must have equal length")
    raw = bytearray(base64.b64decode(token, validate=True))  # edit bytes, not Base64 text
    start = header_len + offset            # skip the nonce at the front
    if offset < 0 or start + len(old) > len(raw):
        raise ValueError("edit falls outside the ciphertext")
    for i in range(len(old)):
        raw[start + i] ^= old[i] ^ new[i]  # apply the difference
    return base64.b64encode(bytes(raw))

forged = tamper(token, offset=13, old=b"100", new=b"900")
```

The code has no key and no cipher.

**Finding the offset** (position counted from 0): `to=maria;` takes 9 bytes and `amt=` takes 4, so the first digit is at plaintext offset $9 + 4 = 13$. In the token it sits at $12 + 13 = 25$.

**Result with the demo values:**

|  | Value |
| --- | --- |
| Original token | `Xh+cCns9QuiRb8TS2uIDVltIee0PopR/i5yRntoqp6tdYM6y` |
| Forged token | `Xh+cCns9QuiRb8TS2uIDVltIee0PopR/i5SRntoqp6tdYM6y` |
| Server decrypts | `to=maria;amt=900;cur=PHP` |

```mermaid
flowchart LR
    A["Server encrypts<br/>amt=100"] --> B["Customer holds token"]
    B --> C["XOR byte 25 with 0x08<br/>(no key)"]
    C --> D["Server decrypts<br/>amt=900"]
    D --> E["No change check exists"]
    E --> F["charge 900"]
```

Here the customer raised their own payment to make the effect visible. The same method turns 900 into 100.

### Faded Example

Same server design, new order: `item=tv;price=4999;qty=1`. Make the server read the price as `0001`. Digits `0` to `9` are bytes `0x30` to `0x39`.

> [!question] Fill the blanks
>
> 
>
```python
raw = bytearray(base64.b64decode(token, validate=True))
offset = ____              # (1) first price digit, in the PLAINTEXT
old, new = b"4999", b"0001"
start = ____ + offset      # (2)
for i in range(len(old)):
    raw[start + i] ^= ____ # (3)
```
>
> (4) Write the four difference bytes in hex.  
> (5) Write the full decrypted order the server will see.

> [!check]- Answer & Why
>
> 1. `14`. `item=tv;` is 8 bytes and `price=` is 6.
> 2. `12`. The nonce comes before the ciphertext, so the edit starts at token index 26.
> 3. `old[i] ^ new[i]`. XORing with this removes the old byte and puts in the new one.
> 4. `04 09 09 08`, from `34^30`, `39^30`, `39^30`, `39^31`.
> 5. `item=tv;price=0001;qty=1`. Every position outside the four digits has a difference of zero, so it is unchanged.

### Boundary Conditions & Failure Modes

#### Where the precise edit breaks

| Situation | What happens |
| --- | --- |
| Original value unknown | The flip still applies, but the result is (unknown value XOR $\Delta$), so you generally cannot predict it |
| Header forgotten (`header_len=0`) | Byte 13 of the token is plaintext offset 1. The order becomes `tg=maria;amt=100;cur=PHP`, and `pay()` rejects it by luck |
| New value is longer (`100` to `1000`) | XOR cannot insert a byte. The layout must be rewritten |
| Bytes appended past the known keystream | They decrypt to values the attacker cannot predict |
| Different mode of operation | This recipe does not carry over. In ECB, one flipped bit scrambles its whole 16-byte block. CBC gets its own unit next |

#### The damage can be larger than one field

This attacker knows the **entire** plaintext, so known-plaintext recovery gives the keystream: $K = C \oplus P$. They can then write any message of up to 24 bytes under that nonce. For example, `to=eve;amt=99999;cur=PHP` is exactly 24 bytes. The recipient and the amount both change.

#### Defenses that do not help

| Proposal | Why it fails |
| --- | --- |
| "Use a longer key" | The key is already 256 bits. The attack never guesses or uses it |
| "Use a fresh nonce" | Already done. It protects secrecy across messages, not against edits |
| "We use HTTPS" | The HTTPS pipe blocks outsiders between browser and server. The customer sits at one end and edits before the data enters the pipe |
| "Check the decrypted format" | `900` is a perfectly valid number |
| "Catch decryption errors" | CTR decryption raises none for edited bytes |

**Encryption does not guarantee integrity.** CTR with fresh nonces can keep an attacker from telling which of two equal-length messages was encrypted (the indistinguishability game) and still let them edit the message. Confidentiality and integrity are separate goals.

#### A safe design with what you know now

Do not let the client hold the order. Keep it on the server and hand out a random reference.

```python
import secrets
ORDERS = {}                                  # server-side storage

def make_order_ref(recipient, amount):
    ref = secrets.token_hex(16)              # 128 random bits
    ORDERS[ref] = (recipient, amount)
    return ref

def pay(ref):
    order = ORDERS.pop(ref, None)            # each reference works once
    if order is None:
        return reject()                      # fail closed
    charge(*order)
```

Editing the reference only produces an unknown reference. When data must travel with the client, the receiver needs a check that detects changes before using anything. This chapter builds that check later.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A school portal sends a **hex** token laid out as: 1 version byte, 12-byte nonce, then CTR ciphertext. The plaintext is `grade=71;student=20931`. You know your grade is 71 and want the server to read 95. The bytes are `0x37` = `7`, `0x31` = `1`, `0x39` = `9`, `0x35` = `5`.
>
> a. Which token byte indexes (counted from 0) do you change?  
> b. Those two bytes are currently `A6 3D`. What do you replace them with?  
> c. Write the tampering code.

> [!check]- Answer & Why  
> **a.** `grade=` is 6 bytes, so the digits are at plaintext offsets 6 and 7. The header is $1 + 12 = 13$ bytes, so change token indexes **19 and 20**. Using offsets 6 and 7 directly would hit the nonce, change the keystream and decrypt to junk.
>
> **b.** $\Delta$ is `37^39 = 0E` and `31^35 = 04`. New bytes: `A6^0E = A8` and `3D^04 = 39`.
>
> **c.**
>
> 
>
```python
def tamper_grade(token_hex):
    raw = bytearray.fromhex(token_hex)   # decode first: edit bytes, not hex characters
    start = 1 + 12 + 6
    old, new = b"71", b"95"
    if start + len(old) > len(raw):
        raise ValueError("token too short")
    for i in range(len(old)):
        raw[start + i] ^= old[i] ^ new[i]
    return raw.hex()
```
>
> The server reads `grade=95;student=20931`.

> [!question] 2. Transfer  
> A database stores each user record encrypted with CTR under a fresh nonce. Plaintext byte 4 is an admin flag: `0x00` or `0x01`. An attacker has **write access to the database** but no key.
>
> a. What one-byte edit to the ciphertext grants admin to their own non-admin record?  
> b. They apply the same edit to a stranger's record without knowing its flag. What can they predict?  
> c. A teammate proposes: "Reject any flag that is not 0 or 1, and encrypt the database connection." Does that stop (a)?

> [!check]- Answer & Why  
> **a.** XOR ciphertext byte 4 (after skipping any header) with $\Delta = 00 \oplus 01 = 01$.
>
> **b.** The flag **toggles**: 0 becomes 1, or 1 becomes 0. They know it is now the opposite, but not which value it was. This works because only two values are possible and they differ in one bit.
>
> **c.** No. The new flag `0x01` is valid, so the range check passes. Connection encryption protects data moving to and from the database, while this attacker changes what is stored there. The record needs a change check that the reader performs. Restricting write access also reduces exposure, but it does not make the ciphertext any harder to edit.

### Retention Anchors

**Decision triggers**

- "It's encrypted, so the client can't change it." Stop and ask what detects a change.
- Ciphertext returns from a browser, cookie, queue or database and then drives a decision. Treat it as attacker-editable.
- A review finds CTR, or any XOR-with-keystream encryption, with no change check. Report it as malleable.

**Invariants**

- $C' = C \oplus \Delta$ always gives $P' = P \oplus \Delta$ under the same key and nonce.
- To change old to new: $\Delta = \text{old} \oplus \text{new}$.
- Token index = header length + plaintext offset.
- Key length and nonce freshness do not add integrity.

**Common error traps**

- **Adding instead of XORing:** `9C + 8 = A4` decrypts to `0x09`, a tab, not `9`.
- **XORing with only the new byte:** the old byte stays mixed in, giving the wrong result.
- **Editing Base64 or hex characters:** decode, edit the bytes, then encode again.
- **Expecting garbage:** in CTR, one flipped ciphertext bit flips exactly one plaintext bit.
