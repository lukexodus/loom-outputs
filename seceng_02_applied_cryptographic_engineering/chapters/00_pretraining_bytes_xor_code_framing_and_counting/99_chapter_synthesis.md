## Chapter 0 Synthesis: Pre-training: Bytes, XOR, Code, Framing, and Counting

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Text"] -->|"UTF-8 encode"| A["Bytes: what code actually processes"]
    A -->|"written down as"| E["Hex or Base64"]
    E -->|"no key, so anyone can reverse it"| N["No secrecy"]
    A -->|"combined with key bytes"| X["XOR, written as a byte loop"]
    X -->|"apply the same key again"| R["Original restored"]
    X -->|"reused key or known plaintext"| L["Relationships or key bytes leak"]
    X -->|"flipped input bit flips output bit"| M["No tamper protection"]
    X -->|"unequal lengths"| C["Check every input"]
    A -->|"cut by byte count"| K["Fixed-size blocks"]
    A -->|"fields joined without boundaries"| J["Ambiguous meaning"]
    J -->|"repaired by"| F["Length-prefixed framing"]
    F -->|"sent between programs"| H["HTTP request or webhook"]
    H -->|"sender controls the content"| C
    H -->|"HTTPS protects the trip only"| Q["Sender and truth still unproven"]
    Q --> C
    C -->|"any check fails"| D["Raise or deny: fail closed"]
    C -->|"all checks pass"| W["Work, act and return"]
    A -->|"secret with n unpredictable bits"| S["2^n possibilities"]
    S -->|"divide by guess rate"| BF["Brute-force time"]
    S -->|"count pairs of picks"| CO["Collisions likely near 2^(n/2) picks"]
    CO -->|"duplicate detected"| D
```

The thread running through the chapter is that **how data looks tells you little about what protects it.** For each protection you want, name the mechanism that provides it.

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean A when | Use or mean B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Encoding / **B:** XOR with a secret key | You need to write bytes as text | You need a reversible change that depends on a secret | Base64 is treated as protection |
| **A:** Character count / **B:** Byte count | You care about what a person reads | You size keys, blocks or length fields | Non-English text breaks framing; hex text passes a key length test |
| **A:** `bytes.fromhex(s)` / **B:** `s.encode("utf-8")` | `s` is hex that stands for bytes | `s` is ordinary text | Twice the bytes, with no added unpredictability |
| **A:** XOR / **B:** Addition on a 256-clock | Repeating the operation should undo it | Carries are wanted, and you undo by subtracting | Decoding gives wrong bytes |
| **A:** Raise or deny / **B:** Return an empty value | A check failed | Empty is a genuine, validated result | Two empty values "match" and access is granted |
| **A:** Separator / **B:** Length prefix | The separator can never appear in the data, and this is enforced | Fields may contain any bytes | Data is read as a boundary |
| **A:** Framing / **B:** Secrecy and tamper detection | You need to recover the field boundaries | You need contents hidden or changes noticed | Well-formed forged data is accepted |
| **A:** HTTPS / **B:** Checking the caller | You protect data on the trip and check the server | You need to know who sent the request | Anyone who knows the address is trusted |
| **A:** Brute force, about $2^n$ / **B:** Collision, about $2^{n/2}$ | An attacker seeks one particular secret | Any two random picks matching is a problem | IDs are made far too short |
| **A:** $n/N$ / **B:** $\text{pairs}/N$ | Does any of $n$ picks hit one chosen value? | Do any two of $n$ picks match each other? | Collision risk is badly underestimated |

### Interleaved Practice Set

> [!question] Problem 1: The key that passed the test  
> A program needs a 32-byte key. An operator generates 16 random bytes, writes them as 32 hex characters, and pastes the string into a settings file. The program runs:
>
> 
>
```python
key = key_text.encode("utf-8")
if len(key) != 32:
    raise ValueError("key must be 32 bytes")
```
>
> 1. Does the check pass?
> 2. At most how many unpredictable bits does the key have?
> 3. Is brute force now practical at $10^{12}$ guesses per second?
> 4. How would you fix the code?

> [!check]- Answer & Why
>
> 1. **It passes.** 32 ASCII characters encode to 32 bytes.
> 2. **128 bits.** Each character carries at most 4 unpredictable bits, and $32 \times 4 = 128$.
> 3. **No.** $2^{128}$ guesses would take about $10^{19}$ years. The bug is still real, because the program accepts a key that does not meet its stated requirement, and the same mistake with shorter values can be fatal.
> 4. Decode first, then count:
>
> 
>
```python
key = bytes.fromhex(key_text)   # raises ValueError on bad hex
if len(key) != 32:
    raise ValueError("key must be 32 bytes")
```
>
> The operator must now supply 64 hex characters made from 32 random bytes. The length check still cannot prove that the bytes are random.

> [!question] Problem 2: A well-formed lie  
> The fields `"pay"` and `"100"` are framed, each with a 2-byte big-endian length. The whole frame is then XORed with a fresh, secret, random key of the same length. An attacker knows the layout and the original amount, but not the key.
>
> 1. Which byte position (counting from 0) holds the digit `1`?
> 2. What should the attacker XOR into that byte to make the amount `900`?
> 3. Will the decoder reject the result?

> [!check]- Answer & Why  
> The frame is `00 03 70 61 79 00 03 31 30 30`.
>
> 1. **Position 7.**
> 2. `1` is `0x31` and `9` is `0x39`, so XOR with $\texttt{0x31} \oplus \texttt{0x39} = \texttt{0x08}$.
> 3. **No.** Both length fields are untouched and every bounds check passes.
>
> A fresh random key hides the content, but it does not reveal changes. Framing checks structure, not honesty. HTTPS would stop someone on the network from altering the trip, but it would not stop a dishonest sender or a compromised endpoint.

> [!question] Problem 3: Sizing request IDs  
> Two servers share one space of request IDs. Each will create 5,000 random IDs over its lifetime. The current IDs are 4 random bytes, written as 8 hex characters.
>
> 1. What is the approximate chance of at least one repeat?
> 2. What is the smallest whole number of bytes that keeps the chance below one in a million?
> 3. What should a server do when it sees a duplicate ID?

> [!check]- Answer & Why
>
> 1. Count all 10,000 picks together: $\text{pairs} = 10000 \times 9999 / 2 = 49{,}995{,}000$. With $N = 2^{32}$, the chance is about $0.0116$, or **1.2%**.
> 2. **6 bytes.**
>
| Bytes | $\text{pairs}/N$ | Below $10^{-6}$? |
| --- | --- | --- |
| 5 | about $4.5 \times 10^{-5}$ | No |
| 6 | about $1.8 \times 10^{-7}$ | Yes |
>
> 3. **Reject it and fail closed.** Do not overwrite the earlier record. A duplicate may be a chance collision or a resent request, and the ID alone does not tell you which.

> [!question] Problem 4: Find every way in  
> `expected` is a 16-byte random secret. The caller controls `header_hex`.
>
> 
>
```python
def xor_bytes(a, b):
    result = bytearray()
    for i in range(len(a)):
        result.append(a[i] ^ b[i])
    return bytes(result)

def is_allowed(header_hex, expected):
    try:
        given = bytes.fromhex(header_hex)
        for byte in xor_bytes(given, expected):
            if byte != 0:
                return False
        return True
    except Exception:
        return True
```
>
> Find three kinds of input that get in without knowing the secret. Then say what remains broken if you only change the last line to `return False`.

> [!check]- Answer & Why  
> **Three ways in:**
>
> - **Empty string.** The loop runs zero times, so nothing is ever unequal.
> - **Invalid hex**, such as `"zz"`. The `ValueError` is caught and access is granted.
> - **17 or more bytes**, such as `"00" * 17`. Either a byte differs and access is denied, or all first 16 match and `b[16]` raises `IndexError`. So this one only works if the first 16 bytes are correct, and it is **not** a free way in with zeros.
>
> The third real way in is a **short prefix**. A single byte is compared only with `expected[0]`, so at most 256 tries will find a value that passes. The 128-bit secret has been reduced to an 8-bit guess.
>
> **With only `return False`:** the empty string and the one-byte prefix still work.
>
> **Fix:**
>
> 
>
```python
def is_allowed(header_hex, expected):
    if len(expected) != 16:
        raise ValueError("server secret must be 16 bytes")
    try:
        given = bytes.fromhex(header_hex)
    except ValueError:
        return False
    if len(given) != len(expected):
        return False
    for byte in xor_bytes(given, expected):
        if byte != 0:
            return False
    return True
```
>
> In production, compare secrets with `hmac.compare_digest`, because stopping at the first differing byte can leak information through timing.

### Novel Transfer Challenge

> [!question] The festival wristband  
> Each wristband carries a QR code, built like this:
>
> 1. Join the holder number and the access level (0 to 10) as text, with nothing between them.
> 2. XOR the bytes with one 4-byte random key, repeating the key as needed. All wristbands use this key.
> 3. Write the result in Base64.
>
> The gate scanner sends the code to a server over HTTPS. If decoding raises an error, the gate opens "so the queue keeps moving".
>
> Your wristband is holder `4821`, level `1`. Its code is `nhLHVZs=`, which decodes to the bytes `9E 12 C7 55 9B`.
>
> The vendor says: "A 4-byte key has over 4 billion possibilities and we use HTTPS, so forgery is impossible."
>
> 1. Recover the key.
> 2. Produce the bytes for a level `10` wristband for yourself.
> 3. Find two other design flaws.
> 4. The vendor adds a random 3-byte serial number to 3,000 wristbands to spot copies. Is that enough to keep serials unique?
> 5. Redesign it using only ideas from this chapter, and state what is still unsolved.

> [!check]- Answer & Why  
> **1. Key recovery.** The known text `48211` is `34 38 32 31 31`. XOR it with the ciphertext:
>
| Position | Ciphertext | Plaintext | Key byte |
| --- | --- | --- | --- |
| 0 | `9E` | `34` | `AA` |
| 1 | `12` | `38` | `2A` |
| 2 | `C7` | `32` | `F5` |
| 3 | `55` | `31` | `64` |
| 4 | `9B` | `31` | `AA` (the key repeats) |
>
> The key is `AA 2A F5 64`. Its $2^{32}$ possibilities are irrelevant, since no guessing was needed. Even brute force would take under a hundredth of a second at $10^{12}$ guesses per second, assuming each guess can be checked offline.
>
> **2. Forgery.** `482110` is `34 38 32 31 31 30`. XOR with the repeating key to get `9E 12 C7 55 9B 1A`, then write it in Base64.
>
> **3. Other flaws.**
>
> - **Ambiguous joining:** holder `2` at level `10` and holder `21` at level `0` both become `210`.
> - **Failing open:** a damaged or nonsense code that raises an error gets through the gate.
> - **Misplaced trust in HTTPS:** it protects the scanner's trip to the server. It says nothing about who made the QR code being scanned.
>
> **4. No.** $\text{pairs} = 3000 \times 2999 / 2 = 4{,}498{,}500$ and $N = 2^{24} = 16{,}777{,}216$. The shortcut gives about 0.27. At this size it slightly overstates the chance, which is closer to **1 in 4**. That is far too high for something meant to be unique.
>
> **5. Redesign.**
>
> - Put only a random ID of 16 bytes on the wristband, from a source suitable for secrets.
> - Keep the holder number and access level in the server's records, so the wristband carries no editable claims.
> - Check the ID's length and format, look it up, and open the gate only after every check passes.
> - Deny on any error or unknown ID, and reject duplicate IDs at issue time.
>
> **Still unsolved:** someone can photograph a wristband and copy its code. Recording first entry can expose a second use, but cannot tell you which person holds the original. If the data had to live on the wristband itself, you would need a way to detect tampering, which this chapter has not provided.
