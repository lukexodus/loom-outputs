## Broken Snippet: Unauthenticated CBC

A web service stores a user's role inside an encrypted cookie, a small value the server gives to the browser and receives back with later requests. The function names are illustrative.

```python
def issue_cookie(key, note):
    if len(note) != 10:
        raise ValueError("note must be 10 bytes")
    record = b"note=" + note + b";role=user;qty=01"   # exactly 32 bytes
    iv = secure_random(16)
    return iv + aes_cbc_encrypt(key, iv, pkcs7_pad(record))

def handle_request(key, cookie):
    iv, body = cookie[:16], cookie[16:]
    record = pkcs7_unpad(aes_cbc_decrypt(key, iv, body))  # raises on bad padding
    # "Safe: CBC chains the blocks, so any tampering wrecks the message."
    if record[21:25] == b"root":
        grant_admin()
```

The comment is false. The code is **unauthenticated**, meaning the receiver never checks that the returned bytes are the ones it originally sent.

### Advance Organizer

**Goal.** When one byte of an IV or ciphertext is altered, predict exactly which plaintext bytes change, and which block, if any, is scrambled.

**Refreshers.**

- CBC decryption turns each ciphertext block back into plaintext by block-cipher decrypting it and then XORing with the previous ciphertext block, using the IV for the first block.
- Malleability means someone without the key can edit ciphertext and cause a useful change in the plaintext, as with the encrypted amount you edited earlier.

**When this procedure applies.** Use it whenever data is encrypted with CBC, someone else can modify the stored or transmitted bytes, and nothing separate checks integrity.

**The attacker here** is a logged-in user. They hold their own cookie and know the record layout, but they do not know the key.

> [!question] Entry Prediction  
> The cookie is `IV ‖ C1 ‖ C2 ‖ C3`, where `‖` means concatenation. The user flips the lowest bit of cookie byte 21 (counting from 0), which lies inside `C1`. What does the server decrypt?
>
> - **A.** Everything from the first block onward is garbage.
> - **B.** Decryption always raises an error.
> - **C.** Something more selective happens. If so, describe it.

> [!check]- Answer & Why  
> **C.** The first plaintext block is scrambled. In the second block, exactly one byte changes: `role=user` becomes `role=tser`, because `u` (0x75) XOR 0x01 is `t` (0x74). The third block, which holds the padding, is untouched, so no error occurs at the unpadding step.
>
> Decryption of any block looks at only **two** ciphertext blocks: its own and the one before it. Damage cannot travel further.

### Conceptual Why + Worked Example

#### Why one edit has two different effects

Write $P_i$ for plaintext block $i$, $C_i$ for ciphertext block $i$, $C_0$ for the IV, and $D_K$ for block-cipher decryption under key $K$:

$$
P_i = D_K(C_i) \oplus C_{i-1}
$$

So $C_1$ is used **twice** during decryption:

```mermaid
flowchart TB
    IV["IV (unchanged)"]
    C1["C1 with one byte edited"]
    C2["C2 (unchanged)"]
    C3["C3 (unchanged)"]
    D1["decrypt with K"]
    D2["decrypt with K"]
    D3["decrypt with K"]
    X1(("XOR"))
    X2(("XOR"))
    X3(("XOR"))
    P1["P1: whole block scrambled"]
    P2["P2: exactly one byte changed"]
    P3["P3: unchanged"]
    C1 --> D1 --> X1 --> P1
    IV --> X1
    C2 --> D2 --> X2 --> P2
    C1 ==>|"edit passes straight through XOR"| X2
    C3 --> D3 --> X3 --> P3
    C2 --> X3
```

**Use 1: as an XOR ingredient for $P_2$.** Let $\Delta$ ("delta") be the pattern of bits you flip. Then:

$$
P_2' = D_K(C_2) \oplus (C_1 \oplus \Delta) = P_2 \oplus \Delta
$$

The prime mark means "after the edit". XOR works on each bit position separately, so only the positions you flipped change. This is **editing the previous ciphertext block** to control the next plaintext block.

**Use 2: as the input to the block cipher for $P_1$.** Now $D_K$ receives a different 16-byte block, and its output is unrelated to the old one. Without the key, nobody can predict it. This is the **collateral corruption**: the price of the controlled change.

**The IV is special.** It is only ever an XOR ingredient and never goes through $D_K$. Editing it changes $P_1$ precisely and damages nothing.

#### The prediction table

Here $n$ is the number of the last ciphertext block.

| You alter byte $j$ of | Controlled change | Scrambled block | All other bytes |
| --- | --- | --- | --- |
| IV | byte $j$ of $P_1$ | none | unchanged |
| $C_i$, not last | byte $j$ of $P_{i+1}$ | $P_i$ | unchanged |
| $C_n$, last | none | $P_n$ | unchanged |

#### Worked example: turn `user` into `root`

The record splits into these blocks:

```text
P1 = note=gift-order;     offsets  0–15
P2 = role=user;qty=01     offsets 16–31
P3 = sixteen bytes 0x10   (PKCS#7 padding)
```

**Step 1: locate the target.** `user` starts at offset 21. The block number is (21 ÷ 16, whole part) + 1 = 2. The position inside the block is the remainder, 5. *Why:* the table works in blocks and positions, so convert first. The target is positions 5–8 of $P_2$.

**Step 2: choose what to edit.** To control $P_2$, edit $C_1$. *Why:* $C_1$ is the block XORed into $P_2$.

**Step 3: compute each delta,** $\Delta = \text{old} \oplus \text{wanted}$. *Why:* XORing old with $\Delta$ cancels the old value and leaves the wanted one.

**Step 4: XOR each delta into the matching byte of $C_1$.** The $C_1$ values below are sample data. All values are hexadecimal.

| $j$ | Old | Wanted | $\Delta$ | $C_1[j]$ | New $C_1[j]$ |
| --- | --- | --- | --- | --- | --- |
| 5 | `u` 75 | `r` 72 | 07 | 3A | 3D |
| 6 | `s` 73 | `o` 6F | 1C | C4 | D8 |
| 7 | `e` 65 | `o` 6F | 0A | 19 | 13 |
| 8 | `r` 72 | `t` 74 | 06 | 8F | 89 |

*Check position 5:* the hidden value $D_K(C_2)[5]$ must be 75 ⊕ 3A = 4F. After the edit, 4F ⊕ 3D = 72, which is `r`. The attacker never needed the key to arrange this.

**Step 5: check the collateral damage.** $P_1$ is now unpredictable, but the server never reads the note. It reads `root` at offsets 21–24 and grants admin.

```python
def edit(cookie, offset, old, new):
    out = bytearray(cookie)          # a byte string we can modify
    for k in range(len(old)):        # old and new have equal length
        out[offset + k] ^= old[k] ^ new[k]
    return bytes(out)

forged = edit(cookie, 21, b"user", b"root")
```

Notice the offset. **When the cookie is `IV ‖ ciphertext`, XORing cookie byte $x$ changes plaintext byte $x$**, because the prepended IV shifts every ciphertext block along by exactly one block. This function is meant for a target that sits inside one block.

### Faded Example

A different service sends `IV ‖ C1 ‖ C2 ‖ C3 ‖ C4` and encrypts this record:

```text
P1 = acct=0041;cur=EU     offsets  0–15
P2 = memo=lunch-money     offsets 16–31
P3 = ;limit=0100;ok=1     offsets 32–47
P4 = padding
```

The server reads only the account (offsets 5–8) and the limit (offsets 39–42). Your aim is to change the limit from `0100` to `9100`.

> [!question] Fill in the blanks
>
> 1. The first limit digit is at offset 39, so it is in block ____ at position ____.
> 2. Edit block ____ at that position, which is cookie byte ____.
> 3. $\Delta$ = `0` (0x30) ⊕ `9` (0x39) = ____.
> 4. If the current ciphertext byte is 0x5C, the new byte is ____.
> 5. Plaintext block ____ is scrambled. Does the server accept the cookie? Why?

> [!check]- Answer & Why
>
> 1. **Block 3, position 7**, since 39 ÷ 16 is 2 remainder 7, and 2 + 1 = 3.
> 2. **$C_2$**, **cookie byte 39**. The block before $P_3$ is the one XORed into it.
> 3. **0x09**.
> 4. 0x5C ⊕ 0x09 = **0x55**.
> 5. **$P_2$** is scrambled. **Yes, it is accepted.** $C_2$ is the block-cipher input for $P_2$, which holds only the memo. The server reads nothing there. The account is unchanged, and the padding in $P_4$ depends only on $C_3$ and $C_4$.

### Boundary Conditions & Failure Modes

#### When the controlled edit is limited

- **The IV is out of reach.** If the attacker cannot modify it, they cannot make a controlled change to $P_1$. Later blocks remain editable.
- **The old value is unknown.** You can still flip chosen bits, but you cannot know what value will result.
- **The target crosses a block boundary.** Controlling the later block means editing a ciphertext block that scrambles the earlier one. You cannot control two adjacent plaintext blocks this way.
- **The edit hits the last ciphertext block.** You get only scrambling, including the padding bytes. This usually causes a padding error, although random bytes occasionally form valid padding.
- **The scrambled block is checked.** A required prefix or a UTF-8 decoding step will probably reject the result. That stops this particular edit because of the record layout, but it does not give the whole message integrity.

#### "CBC chaining detects any modification"

This is wrong. During **encryption**, a changed plaintext block affects every later ciphertext block, which makes chaining look like a seal over the whole message. **Decryption** is different: each plaintext block depends on only two neighboring ciphertext blocks, and nothing compares the result with what was originally sent. A padding check only asks whether the ending has the right shape.

| Tempting fix | Why it fails |
| --- | --- |
| Use a 256-bit key instead of a 128-bit key | The attacker's edit never uses or guesses the key. |
| Use a fresh, unpredictable IV | This helps confidentiality, but the receiver still accepts an edited IV or ciphertext. |
| Send the cookie over HTTPS | HTTPS protects the pipe from outsiders. Here the editor is the user at one end of it. |

A real repair needs a separate integrity mechanism covering everything the receiver relies on, including the IV. CBC does not supply one. Later units in this chapter build it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A cookie is `IV ‖ C1 ‖ C2 ‖ C3 ‖ C4`.
>
> **(a)** Someone XORs cookie byte 2 with 0x04 and cookie byte 35 with 0x01. Describe every effect on the plaintext.
>
> **(b)** Starting again from the original cookie, can an attacker who knows the old values set plaintext offsets 30–33 to four chosen values using ciphertext or IV edits? Explain.

> [!check]- Answer & Why  
> **(a)**
>
> - Byte 2 is in the IV, so plaintext offset 2 is XORed with 0x04, with no collateral damage.
> - Byte 35 is byte 3 of $C_2$ (35 − 32 = 3). Plaintext offset 35, in $P_3$, is XORed with 0x01.
> - Because $C_2$ also goes through $D_K$, all of $P_2$ (offsets 16–31) is scrambled.
> - Every other plaintext byte is unchanged.
>
> **(b)** **No.** Offsets 30–31 are in $P_2$ and offsets 32–33 are in $P_3$. Controlling offsets 32–33 requires editing $C_2$, which scrambles all of $P_2$, including offsets 30–31. Editing $C_1$ as well cannot help, because XORing a chosen delta into an unpredictable value still leaves it unpredictable.

> [!question] Transfer: an encrypted database column  
> A payroll database stores the IV and the ciphertext in **separate columns**. An insider can overwrite the ciphertext column, but not the IV column, and has no key.
>
> 
>
```text
P1 = emp=00231;team=4
P2 = ;memo=annual-rev
P3 = ;salary=050000;;
P4 = padding
```
>
> A developer says: "We reject any record that does not start with `emp=`. Tampering scrambles the record, so this catches it." The application reads the employee number and salary, but ignores the memo.
>
> 1. Can the insider change `050000` to `950000`? Give the exact byte position in the ciphertext column and the delta.
> 2. Can the insider make a chosen change to the employee number?
> 3. Write a one-sentence audit finding.

> [!check]- Answer & Why
>
> 1. **Yes.** The target is position 8 of $P_3$, so edit position 8 of $C_2$. The column begins with $C_1$, not the IV, so this is **column byte 24** (16 + 8). The delta is 0x30 ⊕ 0x39 = **0x09**. $P_2$ is scrambled, but it is only the memo. $P_1$ still begins with `emp=`, so the check passes. The "cookie byte equals plaintext offset" shortcut does not apply because the IV is not prepended.
> 2. **Not by this method.** The employee number is in $P_1$, and a controlled change there requires editing the IV.
> 3. A suitable finding: *"The CBC-encrypted payroll record has no integrity protection, so someone who can write the ciphertext can make targeted salary changes without the key, and the `emp=` check does not detect them."*

### Retention Anchors

**Decision triggers**

- You see CBC decryption followed directly by use of the fields: ask who can modify the IV or ciphertext.
- You hear "it's encrypted, so users can't change it": encryption alone has not established that.

**Invariants**

- Edit byte $j$ of $C_{i}$, not the last block: $P_i$ is scrambled, and byte $j$ of $P_{i+1}$ flips by the same delta.
- Edit byte $j$ of the IV: only byte $j$ of $P_1$ changes.
- To target a value: $\text{new ciphertext byte} = \text{old ciphertext byte} \oplus \text{old plaintext} \oplus \text{wanted plaintext}$.
- With `IV ‖ ciphertext`, the byte you edit has the same offset as the plaintext byte you want to control.

**Error traps**

- Editing the block that contains the target, when you need the block **before** it.
- Believing the damage spreads through the rest of the message.
- Forgetting to ask whether the application reads or checks the scrambled block.
- Treating a padding check, key length, random IV or HTTPS as proof that the data was not altered.
