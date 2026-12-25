## Broken Snippet: The Home-Made XOR Cipher

A payroll service encrypts its export files before copying them to a shared storage folder. Code in this unit is Python 3.

```python
# payroll_export.py
# INTERNAL: do not share. Our custom cipher stays secret, so our data stays safe.

def xor_repeating(data: bytes, key: bytes) -> bytes:
    if len(key) == 0:
        raise ValueError("empty key")
    out = bytearray()                          # an editable byte string
    for i in range(len(data)):
        out.append(data[i] ^ key[i % len(key)])  # reuse the key from the start
    return bytes(out)
```

Every exported file begins with the same line, `id,name,salary`. The code runs, the output looks like garbage, and applying the function twice restores the file. **None of that shows the data is protected.**

### Advance Organizer

**Where you are:** Chapter 1, Broken Secrecy. You will attack a cipher before learning what a sound one needs.

**What you bring:**

- **Remainders and XOR (ch00.it02):** `i % L` cycles through 0 to L−1, and `x ^ k ^ k` gives back `x`.
- **Byte functions (ch00.it03):** a loop can transform a byte string one position at a time and raise an error on bad input.
- **Name the attacker (ch01.it01):** state what the attacker can see and do before judging a defence.

**Words for this unit:**

| Term | Meaning |
| --- | --- |
| Plaintext | The readable bytes you want to protect |
| Ciphertext | The scrambled bytes you store or send |
| Cipher | The method that turns one into the other |
| Key | The secret value the method uses |
| File header | The predictable opening bytes of a file (not the same as request headers) |

**The attacker here** can copy files from the shared folder and knows what a payroll export usually looks like. They do **not** have the key. The property at risk is confidentiality.

> [!question] Entry Prediction  
> The key is 6 bytes long and you don't know it. You have one ciphertext file, you know it starts with `id,name,salary` plus a newline, and you suspect repeating-key XOR. What is the cheapest way to read the salaries?
>
> - **A.** Try all $2^{48}$ possible keys.
> - **B.** Steal the source code first.
> - **C.** Combine the ciphertext with the header you already know.

> [!check]- Answer & Why  
> **C.** XOR cancels itself, so `ciphertext ^ plaintext` leaves the key. Wherever you know the plaintext, the file hands you key bytes with no guessing.
>
> **A** would work but does far more work than needed. **B** is unnecessary because you already suspect the method, and the source code (without the key) adds nothing to the calculation.

### Concrete-to-Abstract Model

#### Concrete: one stolen file

These are the 32 bytes of a small export, written in hex:

```text
04 05 42 09 0e 5a 08 4d 1d 06 03 56 1f 18 64 56
43 76 03 00 4e 24 1d 42 17 4d 5b 55 5f 07 5d 6b
```

The first byte is `0x04`. You know the first plaintext byte is `i`, which is `0x69`.

$$
\texttt{0x04} \oplus \texttt{0x69} = \texttt{0x6d} = \text{'m'}
$$

That is the first byte of the key. Repeat for the next byte: `0x05 ^ 0x64 = 0x61`, which is `a`.

#### Representational: the key shows through

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 290" role="img" font-family="monospace" font-size="14">  
<title>Known header exposes a repeating key (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="290" fill="`#ffffff`" />  
<text x="10" y="20" fill="`#111111`" font-weight="bold">Known header exposes a repeating key (svg_diagram)</text>  
<g fill="`#555555`" text-anchor="middle"><text x="142" y="48">0</text><text x="186" y="48">1</text><text x="230" y="48">2</text><text x="274" y="48">3</text><text x="318" y="48">4</text><text x="362" y="48">5</text><text x="406" y="48">6</text><text x="450" y="48">7</text><text x="494" y="48">8</text><text x="538" y="48">9</text><text x="582" y="48">10</text><text x="626" y="48">11</text></g>  
<g fill="`#111111`"><text x="10" y="48">position</text><text x="10" y="80">ciphertext</text><text x="10" y="118">⊕ known</text><text x="10" y="166">= key byte</text></g>  
<g fill="`#eeeeee`" stroke="`#666666`"><rect x="120" y="60" width="528" height="30" /><rect x="120" y="98" width="528" height="30" /></g>  
<g fill="`#111111`" text-anchor="middle"><text x="142" y="80">04</text><text x="186" y="80">05</text><text x="230" y="80">42</text><text x="274" y="80">09</text><text x="318" y="80">0e</text><text x="362" y="80">5a</text><text x="406" y="80">08</text><text x="450" y="80">4d</text><text x="494" y="80">1d</text><text x="538" y="80">06</text><text x="582" y="80">03</text><text x="626" y="80">56</text><text x="142" y="118">i</text><text x="186" y="118">d</text><text x="230" y="118">,</text><text x="274" y="118">n</text><text x="318" y="118">a</text><text x="362" y="118">m</text><text x="406" y="118">e</text><text x="450" y="118">,</text><text x="494" y="118">s</text><text x="538" y="118">a</text><text x="582" y="118">l</text><text x="626" y="118">a</text></g>  
<rect x="120" y="146" width="264" height="30" fill="`#ffe3a3`" stroke="`#8a5a00`" />  
<rect x="384" y="146" width="264" height="30" fill="`#bfe0ff`" stroke="`#1d5c99`" />  
<g fill="`#111111`" text-anchor="middle" font-weight="bold"><text x="142" y="166">m</text><text x="186" y="166">a</text><text x="230" y="166">n</text><text x="274" y="166">g</text><text x="318" y="166">o</text><text x="362" y="166">7</text><text x="406" y="166">m</text><text x="450" y="166">a</text><text x="494" y="166">n</text><text x="538" y="166">g</text><text x="582" y="166">o</text><text x="626" y="166">7</text></g>  
<g fill="`#111111`" text-anchor="middle"><text x="252" y="195">first cycle (6 bytes)</text><text x="516" y="195">same 6 bytes again</text></g>  
<rect x="120" y="220" width="528" height="54" fill="`#dff3df`" stroke="`#2f6f2f`" />  
<g fill="`#111111`" text-anchor="middle"><text x="384" y="242">Past the header, byte 17: key slot 17 % 6 = 5, which holds '7'</text><text x="384" y="262">0x76 ⊕ 0x37 = 0x41 = 'A'</text></g>  
</svg>

#### Abstract: the invariant

For a key of length $L$, byte $i$ is encrypted as:

$$
c_i = p_i \oplus k_{i \bmod L}
$$

XOR both sides with $p_i$:

$$
k_{i \bmod L} = c_i \oplus p_i
$$

This gives two facts that hold for every repeating-key XOR file:

1. **One known byte exposes one key slot** (a slot is one position inside the key).
2. **One exposed slot decrypts every $L$-th byte** in the whole file.

#### The repeating-key weakness

Even without a header, two bytes exactly $L$ positions apart use the same key byte, so the key cancels:

$$
c_i \oplus c_{i+L} = p_i \oplus p_{i+L}
$$

In the file above, positions 2 and 8 give `0x42 ^ 0x1d = 0x5f`, which equals `',' ^ 's'`. The ciphertext leaks a relationship between two plaintext bytes without anyone knowing the key.

#### Public algorithm, secret key

The snippet's comment relies on hiding the method. A method can leak through a shared repository, a copied program, or a departing employee, and a method this simple can also just be guessed.

The design rule, known as **Kerckhoffs's principle** (1883), is that data must stay safe even when the attacker knows everything about the system **except the key**. A leaked key can be replaced. A leaked secret method forces you to redesign and redeploy the system.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: break the file in code

```python
def recover_key(ciphertext: bytes, known_header: bytes) -> bytes:
    if len(ciphertext) < len(known_header):
        raise ValueError("ciphertext shorter than the known header")

    # Step 1: cancel the known plaintext
    leaked = bytearray()
    for i in range(len(known_header)):
        leaked.append(ciphertext[i] ^ known_header[i])

    # Step 2: find the shortest length at which the leaked bytes repeat
    for length in range(1, len(known_header)):
        fits = True
        for i in range(len(leaked)):
            if leaked[i] != leaked[i % length]:
                fits = False
        if fits:
            return bytes(leaked[:length])      # the first `length` bytes

    # Step 3: fail closed
    raise ValueError("no repeat visible: need a longer known header")

blob = bytes.fromhex(                          # hex text to bytes
    "040542090e5a084d1d0603561f186456"
    "437603004e241d42174d5b555f075d6b"
)
key = recover_key(blob, b"id,name,salary\n")   # b"..." is text as bytes
print(key)                        # b'mango7'
print(xor_repeating(blob, key))   # b'id,name,salary\n1,Ana Cruz,52000\n'
```

**Why each step works:**

1. **Cancel.** `ciphertext ^ header` removes the plaintext and leaves `mango7mango7man`.
2. **Find the length.** Lengths 1 to 5 each hit a mismatch. Length 5 fails at position 5, where `7` differs from `m`. Length 6 matches all 15 bytes.
3. **Stop before the header's own length.** A length of 15 would "fit" automatically because nothing is left to compare against it. `range(1, 15)` ends at 14.
4. **Decrypt.** The same function that encrypted the file now decrypts it, including the salary that was never in the header.

A short overlap can match by coincidence. Treat the recovered length as a hypothesis, and confirm it by checking that the rest of the file reads sensibly.

#### Faded practice: you finish it

> [!question] Recover a session file  
> A different service uses the same cipher. The file is known to start with `{"user":"` (9 bytes: `7b 22 75 73 65 72 22 3a 22`). The full ciphertext is:
>
> 
>
```text
19 4e 00 16 07 1e 57 5f 40 00 1c 1f 40
```
>
> 1. XOR the first 9 ciphertext bytes with the known bytes.
> 2. Find the key length.
> 3. Decrypt the last 4 bytes.
> 4. Fill in the two blanks:
>
> 
>
```python
leaked.append(______)                  # blank A
plaintext = xor_repeating(blob, ______)  # blank B
```

> [!check]- Answer & Why
>
> 1. The result is `62 6c 75 65 62 6c 75 65 62`, which reads `blueblueb`.
> 2. The length is **4**. The group `blue` starts again at position 4, and all 9 bytes agree.
> 3. Positions 9 to 12 use key slots 1, 2, 3, 0:
>    - `00 ^ 6c = 6c` (`l`)
>    - `1c ^ 75 = 69` (`i`)
>    - `1f ^ 65 = 7a` (`z`)
>    - `40 ^ 62 = 22` (`"`)
>
>    The hidden text is `liz"`.
> 4. Blank A is `ciphertext[i] ^ known_header[i]`. Blank B is `key`, the value returned by `recover_key`.
>
> The slot number comes from the position in the **whole file** (`i % 4`). Restarting the key at position 9 would give wrong bytes.

#### Misconception 1: "Keeping the algorithm secret protects the data"

**Why it feels right:** an attacker who knows less seems weaker.

**What actually happens:** the attack needed a guess about the method, which is cheap to test. Try "repeating XOR", and readable output confirms it. Hiding the source code may delay someone, but it gives no protection you can measure or rely on. Ask instead: *if the attacker reads this file of code tonight, what still stops them?* For a sound design the answer is "they don't have the key." For this design, not even the missing key stops them.

#### Misconception 2: "A longer repeating key fixes the design"

**Why it feels right:** each added byte multiplies the search space by 256.

| Key length | Guessing every key | With enough known bytes |
| --- | --- | --- |
| 6 bytes | $2^{48}$ guesses, about 3.3 days at $10^9$ per second | 6 XORs recover it |
| 32 bytes | $2^{256}$ guesses, out of reach | 32 XORs recover it |

The large number measures the cost of an attack the attacker **doesn't use**. Key length tells you about strength only when nothing cheaper than guessing exists.

A longer key does raise one requirement, because the attacker needs more known bytes. With a 15-byte header and a 32-byte key, they immediately read 15 of every 32 positions, about 47% of the file. Guessing likely names or words in the readable gaps then exposes more slots.

`recover_key` raises an error in that case, since no repeat is visible. **That error is a limit of this particular tool, not evidence that the file is safe.**

**What to do about the payroll export:** treat every copied file as readable. Changing the key doesn't protect files already copied, and new files under a new key fall to the same attack. Replace the cipher with a publicly studied standard construction, which later units build up. Never invent your own.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate proposes: "Use a 200-byte key and obfuscate the program (deliberately make its code hard to read)." The export header is still 15 bytes. Explain what each change does and does not achieve.

> [!check]- Answer & Why
>
> - **200-byte key:** the header still exposes 15 key slots, so 15 of every 200 positions (7.5%) are readable throughout each file. More known or guessed text exposes more. The key still repeats in any file longer than 200 bytes, and across files that reuse it.
> - **Obfuscation:** it only slows discovery of the method. The attack depends on the relationship $k = c \oplus p$, which unreadable source code does not change.
>
> The cause of the failure is **reuse of key bytes combined with a reversible, byte-by-byte operation**. Neither proposal removes it.

> [!question] 2. Transfer: the known text is in the middle  
> A log file is encrypted with a repeating key of length 4. It has no known header, but you know that offsets 6 to 9 contain the text `2026` (`32 30 32 36`). The ciphertext at those offsets is `51 5b 5e 59`, and at offsets 0 and 1 it is `25 2b`.
>
> Recover the key, decrypt offsets 0 and 1, and write a function that performs the key recovery for any offset.

> [!check]- Answer & Why  
> XOR gives `63 6b 6c 6f`, which reads `cklo`. This is the key **rotated**, because offset 6 lands in slot $6 \bmod 4 = 2$. Offsets 6, 7, 8, 9 fill slots 2, 3, 0, 1, so the key is `lock` (`6c 6f 63 6b`).
>
> Offset 0: `25 ^ 6c = 49` (`I`). Offset 1: `2b ^ 6f = 44` (`D`).
>
> 
>
```python
def key_from_fragment(ciphertext: bytes, known: bytes,
                      offset: int, length: int) -> bytes:
    if length < 1 or len(known) < length:
        raise ValueError("need at least one known byte per key slot")
    if offset < 0 or offset + len(known) > len(ciphertext):
        raise ValueError("fragment falls outside the ciphertext")
    key = bytearray(length)            # `length` zero bytes to fill in
    for i in range(length):
        slot = (offset + i) % length
        key[slot] = ciphertext[offset + i] ^ known[i]
    return bytes(key)
```
>
> The essential line is `slot = (offset + i) % length`. The key's cycle is counted from the start of the file, not from the start of your known text.

### Retention Anchors

**Core ideas**

- **Repeating-key weakness:** the same key byte is used every $L$ positions.
- **Known-plaintext key recovery:** $k_{i \bmod L} = c_i \oplus p_i$.
- **Public algorithm, secret key:** assume the attacker knows the method.

**Causal chain**

Predictable bytes → key slots exposed → every position sharing those slots decrypted → confidentiality lost.

**Boundary conditions**

- You need at least $L$ correctly placed known bytes, covering every slot, to recover the whole key directly.
- You need more than $L$ consecutive known bytes to see any evidence of the length from the header alone.
- Fewer than $L$ known bytes still leak part of the file.
- A key that does not repeat removes this particular pattern, but that alone does not make a design safe.
- This unit attacked **confidentiality** only. Nothing in this cipher checks integrity or authenticity either, and scrambled output is no evidence of any of the three.

**Next:** *Real Keys: Bytes Nobody Can Predict* asks what a key must be made of, since `mango7` is something a person could guess.
