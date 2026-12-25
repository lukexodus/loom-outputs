## The Padding Oracle

### Advance Organizer

**Goal.** By the end, you can look at a server that rejects bad ciphertexts and decide whether its rejections let an attacker **read** the data. You will also recover the last bytes of an encrypted block by hand, without the key.

**When the procedure applies.** All three conditions must hold:

1. The attacker can send modified ciphertexts to the server.
2. The server decrypts them using CBC with PKCS#7 padding, and cannot tell that they were modified.
3. The server behaves observably differently when the padding is bad.

**The path so far.** Editing a previous CBC block changes chosen plaintext bits. We now add one new ingredient, the server's reaction, and *changing* data turns into *reading* it.

#### What you need first

| Idea | One-line refresher |
| --- | --- |
| Failing closed | When a check fails, the code refuses the action instead of carrying on. |
| Unauthenticated CBC | The server decrypts without any way to know whether someone edited the ciphertext. |
| CBC decryption | Each plaintext block is the block-decrypted ciphertext block XOR the previous block (the IV for the first). |
| PKCS#7 padding | A message ends in $n$ bytes that each have the value $n$, where $n$ is 1 to 16. |
| XOR cancellation | If $a \oplus b = c$, then $a = c \oplus b$. |

> [!question] Prerequisite check
>
> 1. Which of these block endings have valid padding: `41 01`, `41 02 02`, `41 03 03`?
> 2. A block cipher decrypts a block and gets last byte `A7`. The previous block's last byte is `A6`. What is the last plaintext byte?

> [!check]- Answer & Why
>
> 1. `41 01` and `41 02 02` are valid. `41 03 03` is invalid, because a final value of 3 demands **three** bytes of `03`, and the third from the end is `41`.
> 2. `A7 ⊕ A6 = 01`. The two bytes differ only in the lowest bit. This ending happens to be valid padding.

### The broken snippet

A server receives a **token** (a string of bytes the client sends back with each request). It holds an encrypted user record, including a secret PIN.

```python
def handle_request(token):
    iv, ciphertext = token[:16], token[16:]
    try:
        padded = cbc_decrypt(KEY, iv, ciphertext)
        record = pkcs7_unpad(padded)          # raises PaddingError
    except PaddingError:
        return reply(400, "bad padding")      # failure A
    if not is_valid_record(record):
        return reply(403, "invalid token")    # failure B
    return reply(200, "ok")
```

The numbers 400 and 403 are **status codes**, which the server sends back with each reply.

This code **fails closed**: every bad input is refused. It never sends plaintext back.

> [!question] Entry Prediction  
> An attacker has a copy of someone's token but not `KEY`. They can send any bytes they like to this server. What is the worst they can do?
>
> - (a) Nothing, since AES with a long key protects the token.
> - (b) Corrupt the record, but never read it.
> - (c) Read the record, including the PIN.

> [!check]- Answer & Why  
> **(c).** The two different refusals answer a question about the decrypted bytes: "was the padding valid?" Repeating that question with carefully edited inputs reveals the plaintext one byte at a time. The key is never guessed, so its length does not matter.

### Conceptual Why + Worked Example

#### The new idea: a server that answers yes or no

An **oracle** is something you can question that answers using a secret you cannot see. A **padding oracle** is a system that reveals whether a ciphertext you chose decrypts to valid padding.

Here the answers are:

- `400` means **no**, the padding is bad.
- `403` means **yes**, the padding is valid (the record is nonsense, but that does not matter).

This is **leakage through distinct errors**: the *choice of failure* carries information. Failing closed is still right, but *how* you fail also has to be considered.

#### Why the answer is useful

Take one real ciphertext block $C$ and the real block before it, $C'$. Give a name to what the block cipher produces *before* the XOR: the **intermediate block** $I$.

$$
\text{real plaintext } P = I \oplus C'
$$

The attacker sends a token made of a **fake previous block** $F$ followed by $C$. The server then computes:

$$
\text{fake plaintext} = I \oplus F
$$

$I$ depends only on the key and $C$, so it **stays the same on every request**. The attacker controls $F$, and the server reports on $I \oplus F$. If the attacker learns $I$, then $P = I \oplus C'$ follows, and $C'$ is already in the token.

```mermaid
flowchart TD
    F["Fake block F (attacker chooses)"] --> X["XOR"]
    C["Real block C (from the token)"] --> D["Block decrypt with secret key"]
    D --> I["Intermediate block I (same every time)"]
    I --> X
    X --> Q{"Is the padding of I XOR F valid?"}
    Q -- "no" --> N["400"]
    Q -- "yes" --> Y["403"]
    N --> G["Attacker changes one byte of F"]
    Y --> L["Attacker learns one byte of I"]
    G --> F
```

#### The worked example

Blocks have 16 bytes, numbered 0 to 15. The attacker sees these last four bytes of the real previous block:

| Position | 12 | 13 | 14 | 15 |
| --- | --- | --- | --- | --- |
| $C'$ (known) | `5D` | `8A` | `3F` | `C6` |
| $I$ (unknown) | ? | ? | ? | ? |
| $P$ (unknown) | ? | ? | ? | ? |

All other bytes of $F$ start at `00`.

**Step 1: attack byte 15.** Send $F$ with byte 15 set to `00`, then `01`, `02`, and so on.

*Why:* exactly one of these 256 values makes the fake last byte equal `01`, which is valid padding on its own.

The server answers `403` at `F[15] = C5`.

- Recover the intermediate byte: $I_{15} = \texttt{C5} \oplus \texttt{01} = \texttt{C4}$. *Why:* we know the fake plaintext byte (`01`) and the byte we sent, so XOR cancellation gives the third.
- Recover the real byte: $P_{15} = \texttt{C4} \oplus \texttt{C6} = \texttt{02}$. *Why:* the real message used $C'$, not our $F$.

**Step 1b: confirm the hit.** Change `F[14]` to `FF` and resend with `F[15] = C5`. The answer is still `403`.

*Why:* a `403` could also come from an ending such as `02 02`. That ending depends on byte 14, so changing byte 14 would break it. An ending of `01` does not care.

**Step 2: attack byte 14.** Now aim for the ending `02 02`.

- First force byte 15 to become `02`: `F[15]` $= \texttt{C4} \oplus \texttt{02} = \texttt{C6}$. *Why:* we know $I_{15}$, so we can make fake byte 15 anything we want.
- Try all values of `F[14]`. The server answers `403` at `3F`.
- $I_{14} = \texttt{3F} \oplus \texttt{02} = \texttt{3D}$
- $P_{14} = \texttt{3D} \oplus \texttt{3F} = \texttt{02}$

The bytes we sent match the real $C'$ here because the real message also ends in `02 02`. So the last two bytes were padding.

**Step 3: attack byte 13.** Aim for `03 03 03`.

- Reset the known bytes for the new target: `F[15]` $= \texttt{C4} \oplus \texttt{03} = \texttt{C7}$, and `F[14]` $= \texttt{3D} \oplus \texttt{03} = \texttt{3E}$.
- Try all values of `F[13]`. The server answers `403` at `BB`.
- $I_{13} = \texttt{BB} \oplus \texttt{03} = \texttt{B8}$
- $P_{13} = \texttt{B8} \oplus \texttt{8A} = \texttt{32}$, which is the text character `2`.

The attacker has just read a real data byte.

To see that last XOR bit by bit:

```text
B8 = 1011 1000
8A = 1000 1010
XOR  0011 0010 = 32 = "2"
```

#### The procedure, abstracted

This is **byte-by-byte plaintext recovery**. For padding value $n = 1, 2, \dots, 16$, the target position is $t = 16 - n$.

| Step | Action |
| --- | --- |
| 1. Prepare | For every already-solved position $j$, set $F_j = I_j \oplus n$. |
| 2. Search | Try values $g$ for $F_t$ until the padding is accepted. |
| 3. Confirm | Only when $n = 1$: change byte 14 and check that it is still accepted. |
| 4. Solve | $I_t = g \oplus n$ |
| 5. Translate | $P_t = I_t \oplus C'_t$ |

#### "One yes/no is too little to matter"

One answer is small, but answers add up. Each byte is solved **separately**:

- Guessing a whole 16-byte block at once means up to $256^{16} = 2^{128}$ possibilities.
- With the oracle, the search takes at most $16 \times 256 = 4096$ guesses, plus a few confirmations.

If the server handles an assumed 100 requests per second, 4096 requests take about 41 seconds. In the example, three bytes took 451 requests.

### Faded Example

Continue the same attack on byte 12.

> [!question] Fill in the missing steps  
> Known so far: $I_{13} = \texttt{B8}$, $I_{14} = \texttt{3D}$, $I_{15} = \texttt{C4}$, and $C'_{12} = \texttt{5D}$.
>
> 1. What padding value are you aiming for?
> 2. What do you set `F[13]`, `F[14]`, `F[15]` to?
> 3. The server accepts `F[12] = 68`. What is $I_{12}$?
> 4. What is $P_{12}$, and what text character is it?

> [!check]- Answer & Why
>
> 1. `04`, because you are solving the fourth byte from the end, so the fake block must end in `04 04 04 04`.
> 2. `F[13] = B8 ⊕ 04 = BC`, `F[14] = 3D ⊕ 04 = 39`, `F[15] = C4 ⊕ 04 = C0`. You must recompute all three, since their old values produced `03`.
> 3. `I[12] = 68 ⊕ 04 = 6C`. The fake byte must be `04` for the padding to pass.
> 4. `P[12] = 6C ⊕ 5D = 31`, the character `1`. Use the **real** previous byte here, not your fake one.
>
> The block so far ends in `12`, followed by padding `02 02`. Continuing the loop would reveal the whole record.

### Boundary Conditions & Failure Modes

| Situation | What happens |
| --- | --- |
| Two values pass when $n = 1$ | One produced `01` and another a longer ending. Change byte 14 and retest. |
| Target is the first block | $C'$ is the IV. If the attacker knows the IV, the block is readable. If the IV is secret and server-held, they can learn $I$ but cannot finish $P = I \oplus IV$. |
| Target is a middle block | It still works. Send only $F$ and that block, so it becomes the last block the server sees. |
| Errors have identical text, but timing differs | Still an oracle. This is **leakage through timing**. |
| Server limits the request rate | The attack is slower, but the flaw remains. |
| A longer key is used | No effect. The attack never searches for the key. |
| The connection uses HTTPS | No effect on this attack. HTTPS protects the pipe, while the attacker is *sending through* the pipe. |
| A counter-block mode replaces CBC | This padding oracle disappears because there is no padding. Ciphertext can still be edited. |

#### Why timing counts

Suppose bad padding returns at once, while good padding goes on to search a database. Even with identical replies, a stopwatch separates "no" from "yes". Small or noisy gaps can often be exposed by repeating requests and comparing many measurements.

#### "Missing integrity only lets attackers alter data"

You have just disproved this. The attacker **altered** ciphertext in order to **read** plaintext. An integrity failure became a confidentiality failure.

Making errors look alike removes one signal but leaves the root cause: the server still processes edited ciphertext. The sound repair is to detect any edit and refuse the message before its padding is ever examined. Later units in this chapter build that tool.

### Exit Check (Unassisted Problem & Transfer)

Try both without looking back at the procedure table.

> [!question] Problem 1: two hits  
> You are attacking a block from the **middle** of a long token. The real previous block ends in `9B 27`. Your filler happens to have `F[14] = D6`.
>
> - With `F[14] = D6`, only `F[15] = 6D` and `F[15] = 6E` return `403`.
> - With `F[14] = 00`, `6D` returns `403` but `6E` returns `400`.
>
> (a) Find the real byte 15.  
> (b) Find the real byte 14 **without any more requests**.  
> (c) What do you send to attack byte 13?

> [!check]- Answer & Why  
> **(a)** `6D` survives the change to byte 14, so it produced the ending `01`. Then `I[15] = 6D ⊕ 01 = 6C`, and `P[15] = 6C ⊕ 27 = 4B`, the character `K`.
>
> **(b)** With `F[15] = 6E`, the fake byte 15 is `6C ⊕ 6E = 02`. It was accepted only when `F[14] = D6`, so fake byte 14 was also `02`. Then `I[14] = D6 ⊕ 02 = D4`, and `P[14] = D4 ⊕ 9B = 4F`, the character `O`.
>
> **(c)** Aim for `03`: set `F[14] = D4 ⊕ 03 = D7` and `F[15] = 6C ⊕ 03 = 6F`, then try all values of `F[13]`.
>
> The real bytes are `OK`, not padding. The `01` and `02 02` endings belonged to your **fake** plaintext.

> [!question] Problem 2: audit a new system  
> A payment service receives webhook callbacks. Each body is an IV followed by AES-CBC ciphertext with a 256-bit key.
>
> - Every request gets the same reply: `200 "received"`.
> - Bad padding: the handler returns after about 2 ms.
> - Good padding: it searches the order database, taking about 40 ms, then silently discards invalid orders.
>
> The team says: "One reply, a 256-bit key, and HTTPS. We are safe." Is that right? Explain the attack or the defense, and what you would change.

> [!check]- Answer & Why  
> **It is not safe.** The reply text is identical, but the response time answers "was the padding valid?" A fast reply means no, and a slow reply means yes. Anyone who holds a captured body and can reach the webhook address can run the same byte-by-byte recovery.
>
> - The **256-bit key** does not help, because the attack never guesses it.
> - **HTTPS** does not help, because the attacker is a sender at one end of the encrypted pipe.
> - **One reply text** does not help while behavior differs.
>
> **Change:** the handler must refuse edited ciphertext *before* padding is checked or any work depends on the plaintext. Unauthenticated CBC should be treated as a design flaw to replace. Adding a fixed delay is fragile, since other differences may remain and the data can still be edited.

**Explain it back:** in two sentences, say why $I$ staying fixed and $F$ being attacker-chosen are both needed. If that is hard, revisit the CBC decryption equation before moving on.

### Retention Anchors

**Decision triggers.** Start auditing for a padding oracle when you see:

- CBC decryption of data that a client or outside sender can modify.
- A separate branch, exception, message, or status code for padding failure.
- Noticeably different work after good and bad padding.

**Invariants.**

- $I$ is fixed for a given key and ciphertext block.
- Real plaintext is $I \oplus C'$, and fake plaintext is $I \oplus F$.
- To solve with padding value $n$, every solved position must be re-set to produce $n$.

**Error traps.**

| Trap | Correction |
| --- | --- |
| Computing $P$ with your fake byte | Use the real previous block $C'$. |
| Trusting the first hit on byte 15 | Confirm it by changing byte 14. |
| "Errors are generic, so we are fine" | Check timing and other visible behavior. |
| "Encrypted means unaltered" | Encryption alone does not give integrity. |
| "A bigger key fixes it" | The weakness is in how the pieces are combined. |
