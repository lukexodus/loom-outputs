## Bytes, Hex, and Encodings That Hide Nothing

### Advance Organizer

**Where this sits:** SecEng 02, Chapter 0 (pre-training), unit 1 of 72.

**Prerequisite refresher:** you can open a text file, and you can divide whole numbers into a quotient and a remainder ($83 \div 16 = 5$ remainder $3$).

**The problem:** here is an excerpt from a settings file for a payroll app running in *production* (the live system that real people depend on).

```text
# payroll app settings
db_password_encrypted: UzNjcjN0IQ==
backup_key_32_bytes:   3a7f09c2d4e81b566fa0c3199e2d47b8
```

Both lines look protected, and both are broken. The first is not encrypted, and the second holds half of what its name promises. By the end of this unit you can prove both claims by hand.

Two terms are needed to read the file:

- **Encryption:** scrambling data so that undoing it requires a secret.
- **Key:** that secret.

> [!question] Entry Prediction  
> Someone who should not have this file gets a copy. They have no other secrets from the company.
>
> 1. Can they recover the database password from line 1?
> 2. How many bytes does the value on line 2 carry: 32, or some other number?
>
> Commit to both answers and one reason each.

> [!check]- Answer & Why
>
> 1. **Yes.** The value is *Base64*, a public rewriting rule that uses no secret. The word "encrypted" in the setting's name changes nothing about the data.
> 2. **16 bytes.** The value is written in *hexadecimal*, where 2 characters stand for 1 byte, so $32 \div 2 = 16$.
>
> If you guessed otherwise, the likely cause is judging by appearance (it looks scrambled) or counting characters as if they were bytes.

### Concrete-to-Abstract Model

#### Step 1: A byte is eight switches

A **bit** is a single 0 or 1, like a switch that is off or on. A **byte** is a row of 8 bits. Files, passwords and keys are all stored as rows of bytes.

Each position in a byte has a fixed worth, and each is worth double the one to its right. A byte's value is the sum of the positions that are switched on.

| Position worth | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bits of one byte | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |

$$
128 + 64 + 8 = 200
$$

All switches off gives 0. All switches on gives 255. So a byte holds one of **256 values**, 0 through 255.

#### Step 2: Hex is a shorthand for those switches

Eight bits are tedious to read. **Hexadecimal** (hex) counts in sixteens, using sixteen digit symbols:

| Hex digit | 0–9 | a | b | c | d | e | f |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Value | 0–9 | 10 | 11 | 12 | 13 | 14 | 15 |

Four bits can show exactly the values 0 to 15, so **one hex digit = 4 bits** and **two hex digits = 1 byte**.

For 200, split the bits down the middle:

```text
bits         1100 | 1000
half value     12 |    8
hex digit       c |    8        ->  c8
```

Division gives the same result: $200 \div 16 = 12$ remainder $8$, so the digits are `c` then `8`. You will often see this written `0xc8`, where `0x` only means "what follows is hex". Upper and lower case (`C8`, `c8`) mean the same byte.

#### Step 3: Encodings write things down using public rules

An **encoding** is an agreed rule for rewriting data with a different set of symbols. It has no key. Three encodings matter here.

| Encoding | What it turns into what | Size rule |
| --- | --- | --- |
| **UTF-8** | Text characters → bytes | 1 byte for basic English letters, digits and punctuation; 2 to 4 for others |
| **Hex** | Bytes → printable text | 2 characters per byte |
| **Base64** | Bytes → printable text | 4 characters per 3 bytes |

Some UTF-8 examples, showing that **characters and bytes are different counts**:

| Character | Bytes (hex) | Byte count |
| --- | --- | --- |
| `A` | `41` | 1 |
| `a` | `61` | 1 |
| `é` | `c3 a9` | 2 |
| `₱` | `e2 82 b1` | 3 |

Hex and Base64 exist because many byte values have no printable character. They let any bytes travel safely inside a text file.

#### The structure

```mermaid
flowchart LR
    T["Text characters"] -->|"UTF-8, public rule"| B["Bytes: each 0 to 255, 8 bits"]
    B -->|"UTF-8, public rule"| T
    B -->|"2 characters per byte"| H["Hex string"]
    H -->|"reverse, no key"| B
    B -->|"4 characters per 3 bytes"| S["Base64 string"]
    S -->|"reverse, no key"| B
```

Every arrow can be followed by anyone who knows the rule, and the rules are published standards.

**Invariant:** an encoding changes how bytes are *written*. It never changes *which* bytes they are, or *who* can read them.

### Worked -> Faded Practice + Misconception Repair

#### The Base64 rule

Base64 lines up the bits of 3 bytes (24 bits) and cuts them into 4 groups of 6. Each 6-bit group is a number from 0 to 63, and each number has a character:

| Characters | `A`–`Z` | `a`–`z` | `0`–`9` | `+` | `/` |
| --- | --- | --- | --- | --- | --- |
| Numbers | 0–25 | 26–51 | 52–61 | 62 | 63 |

The positions in a 6-bit group are worth 32, 16, 8, 4, 2, 1.

If the data runs out partway through a group of 3 bytes, the spare bit positions are filled with 0, and `=` signs (**padding**) bring the output up to 4 characters. This unit assumes this standard padded form of Base64.

#### Worked example: open line 1

Target: `UzNjcjN0IQ==`. Start with the first four characters, `UzNj`.

**1. Look up each character's number.** *Why:* the characters are only labels for numbers.

`U` = 20, `z` = 51, `N` = 13, `j` = 35

**2. Write each number as 6 bits.** *Why:* each character carries exactly 6 bits.

`010100` `110011` `001101` `100011`

**3. Join the bits and re-cut them in eights.** *Why:* the original data was bytes, so the 8-bit boundaries restore it.

```text
cut in 6s    010100|110011|001101|100011      ->  U  z  N  j
joined       010100110011001101100011
cut in 8s    01010011|00110011|01100011       ->  53 33 63
```

**4. Read the bytes as UTF-8 text.** *Why:* a password is text.

`53` = `S`, `33` = `3`, `63` = `c`

Check the first byte: $64 + 16 + 2 + 1 = 83$, and $83 \div 16 = 5$ remainder $3$, giving hex `53`.

**5. Repeat for the other groups.**

| Base64 group | Bytes (hex) | Text |
| --- | --- | --- |
| `UzNj` | `53 33 63` | `S3c` |
| `cjN0` | `72 33 74` | `r3t` |
| `IQ==` | `21` | `!` |

The password is `S3cr3t!`. No secret was needed at any step.

**6. Count the bytes without decoding.** *Why:* you often need the size of a value before anything else.

$$
\text{bytes} = \frac{\text{characters}}{4} \times 3 - \text{number of } \texttt{=}
$$

Here: $(12 \div 4) \times 3 - 2 = 7$ bytes, matching `S3cr3t!`.

#### Faded example: your turn

> [!question] Complete the missing steps  
> **Part A.** A byte has the value 179. Write its 8 bits and its 2 hex digits.
>
> **Part B.** Decode `cGFzcw==`. The first group is done for you:
>
> `cGFz` → 28, 6, 5, 51 → `011100 000110 000101 110011` → `01110000 01100001 01110011` → `70 61 73` → `pas`
>
> Now finish `cw==` (look up the numbers, write the bits, take the whole bytes, read the text). Then state the total byte count using the formula.
>
> Text bytes run in alphabetical order: `61` = `a`, `62` = `b`, and so on.

> [!check]- Answer & Why  
> **Part A:** $179 = 128 + 32 + 16 + 2 + 1$, so the bits are `10110011`. The halves `1011` and `0011` are 11 and 3, so the hex is `b3`. Check: $179 \div 16 = 11$ remainder $3$.
>
> **Part B:**
>
> - `c` = 28 and `w` = 48, giving `011100` `110000`.
> - The first 8 bits are `01110011` = `73` = `s`.
> - The 4 bits left over are `0000`. They are filler, not data, which is what `==` signals.
> - The full text is `pass`.
> - Byte count: $(8 \div 4) \times 3 - 2 = 4$.
>
> If you got an extra byte, you treated the filler bits or the `=` signs as data.

#### Misconception 1: "It looks scrambled, so it is encrypted"

**Why it is tempting:** `UzNjcjN0IQ==` does not resemble `S3cr3t!`, and your eyes cannot reverse it.

**Why it is false:** you just reversed it with a public table. The test is not "can I read it at a glance?" but "**what secret would a stranger need?**" For Base64, hex and UTF-8 the answer is *none*.

**Repair for the settings file:** treat line 1 as a password written in plain view. Renaming the setting or encoding it a second time protects nothing. If the file may have been seen, change the password. How to protect stored secrets properly comes later in this course.

#### Misconception 2: "A 32-character hex string is a 32-byte key"

Line 2 has 32 hex characters, which is $32 \div 2 = $ **16 bytes**.

A second trap hides here. The same string can be turned into bytes in two different ways:

| How the program reads `3a7f` | Resulting bytes (hex) | Count |
| --- | --- | --- |
| As hex (decode it) | `3a 7f` | 2 |
| As text (UTF-8) | `33 61 37 66` | 4 |

If the whole 32-character string is read *as text*, it produces 32 bytes and appears to satisfy a "32 bytes required" setting. But each of those bytes can only be the code for one of the 16 hex symbols, instead of any of 256 values. It carries 4 bits of choice per byte, not 8. The length is right and the secret content is still only 16 bytes' worth.

**Repair:** a 32-byte key written in hex needs **64** characters, and the program must *hex-decode* it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "An attacker would need to know we used Base64. We never told anyone, so the password is safe." In two or three sentences, explain what is wrong.

> [!check]- Answer & Why  
> Base64 is a published rule with no key, and its output is easy to recognize (its limited character set, often ending in `=`). An attacker can simply try decoding. Protection has to rest on a secret that the attacker lacks, and here the only thing "secret" is which public rule was picked, from a very short list.

> [!question] 2. New application: double encoding  
> A teammate proposes hiding the password `café99` like this: convert it to UTF-8 bytes, write those bytes as hex, then Base64-encode the hex *text*.
>
> 1. How many bytes is `café99` in UTF-8?
> 2. How many hex characters result?
> 3. How many Base64 characters result, and how many `=` signs?
> 4. Is the password now protected?

> [!check]- Answer & Why
>
> 1. **7 bytes.** There are 6 characters, but `é` takes 2 bytes.
> 2. **14 characters**, at 2 per byte.
> 3. **20 characters with one `=`.** The hex text is 14 bytes. That is four full groups of 3 with 2 bytes left over, so there are 5 groups × 4 = 20 characters. Two leftover bytes need one `=`. Check: $5 \times 3 - 1 = 14$.
> 4. **No.** Each layer uses a public rule, so a stranger undoes them in reverse order. Stacking keyless steps adds length, not secrecy.

> [!question] 3. New application: review a key entry  
> A setting requires exactly 32 bytes. Which candidates carry 32 bytes once properly decoded?
>
> - **A:** 64 hex characters
> - **B:** 44 Base64 characters ending in one `=`
> - **C:** 32 Base64 characters with no `=`
> - **D:** 32 hex characters

> [!check]- Answer & Why  
> **A and B.**
>
> - A: $64 \div 2 = 32$.
> - B: $(44 \div 4) \times 3 - 1 = 32$.
> - C: $(32 \div 4) \times 3 = 24$ bytes, too few.
> - D: $32 \div 2 = 16$ bytes, too few.
>
> The same character count means different byte counts under different encodings, so you must know the encoding before you can judge the size.

### Retention Anchors

**Core primitives**

| Item | Fact |
| --- | --- |
| Bit | 0 or 1 |
| Byte | 8 bits, values 0–255 |
| Hex | 2 characters = 1 byte; 1 character = 4 bits |
| UTF-8 | Text ↔ bytes; 1 to 4 bytes per character |
| Base64 | 4 characters = 3 bytes; 6 bits per character; `=` marks a short final group |

**Causal edges**

- No key in the rule → anyone can reverse it → no secrecy.
- One hex digit holds 4 bits → two are needed per byte → byte count is half the character count.
- A hex string read as text instead of decoded → double the byte count, but the same underlying content → a length test is fooled.

**Boundary conditions**

- Base64 byte formula: it applies to padded strings. Some systems drop the `=`, and a "URL-safe" variant uses `-` and `_` in place of `+` and `/`. Both are still keyless.
- "1 character = 1 byte" holds only for the basic English range in UTF-8.
- A correct byte count is necessary for a key, but it does not show the key is secret or unpredictable. Thirty-two copies of the letter `a` are 32 bytes and a terrible key.
- Encrypted data is often *written* in Base64 or hex. Seeing Base64 therefore tells you neither that data is encrypted nor that it is not; it tells you only how the bytes were written down.

**Next:** Reversible Mixing, the arithmetic that lets a secret change bytes in a way that can be undone.
