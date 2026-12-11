## Binary and Hexadecimal Notation

### Advance Organizer

**Where you are:** This is the first unit of the course. Nothing about the processor has been introduced yet, so we start with how numbers are *written*.

**What you already know:** In decimal, each digit's position has a *place value* (what that position is worth), and moving one position left multiplies the worth by ten. For example, $407 = 4\cdot100 + 0\cdot10 + 7\cdot1$.

**The problem this unit solves:** Hardware stores everything as on/off states, but the tools you will use (NASM, `objdump`, GDB) print and accept numbers in several spellings. Without a reliable way to read them, you will misread values such as `0x10`, `10h`, and `10`. By the end of this unit you will convert by hand among binary, hexadecimal ("hex"), and decimal for values of up to 64 bits, and read the literal spellings in those tools without guessing.

> [!question] Entry Prediction  
> Decimal uses ten digit symbols (0–9), and each position is worth ten times the one to its right. Suppose a system used only two symbols (0 and 1) and another used sixteen symbols.
>
> 1. What is the value of the two-symbol string `1000`?
> 2. What do you predict `0x10` means: ten, or something else?
>
> Commit to answers before opening the check.

> [!check]- Answer & Why
>
> 1. `1000` is **eight**. With two symbols, each position is worth *two* times the one to its right. The positions from right to left are worth 1, 2, 4, 8, so `1000` is $1\cdot 8$.
> 2. `0x10` is **sixteen**. The `0x` prefix announces that the digits are base 16, so each position is worth sixteen times the one to its right. The `1` is in the sixteens position and the `0` in the ones position.

### Concrete-to-Abstract Model

**Concrete case: eight lamps.** Picture a row of eight lamps, each either off (0) or on (1). Each lamp has a fixed worth, doubling from right to left. The pattern *on, on, off, on, on, off, on, off* is the string `11011010`.

**Terms, pre-trained:**

- **Bit:** one binary digit, a 0 or a 1 (one lamp).
- **Nibble:** a group of **4 bits**.
- **Byte:** a group of **8 bits**, which is two nibbles.

| Position (right to left) | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Worth | $2^7=128$ | $2^6=64$ | $2^5=32$ | $2^4=16$ | $2^3=8$ | $2^2=4$ | $2^1=2$ | $2^0=1$ |
| Lamp | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |

The value is the sum of the worths of the lamps that are on: $128+64+16+8+2 = 218$.

**Representational step: hex as shorthand.** Reading eight 1s and 0s is slow and error-prone. Hex uses sixteen symbols: 0–9, then **A=10, B=11, C=12, D=13, E=14, F=15**. Because $16 = 2^4$, one hex digit corresponds to exactly one nibble:

| Hex | Bits | Decimal |  | Hex | Bits | Decimal |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0000 | 0 |  | 8 | 1000 | 8 |
| 1 | 0001 | 1 |  | 9 | 1001 | 9 |
| 2 | 0010 | 2 |  | A | 1010 | 10 |
| 3 | 0011 | 3 |  | B | 1011 | 11 |
| 4 | 0100 | 4 |  | C | 1100 | 12 |
| 5 | 0101 | 5 |  | D | 1101 | 13 |
| 6 | 0110 | 6 |  | E | 1110 | 14 |
| 7 | 0111 | 7 |  | F | 1111 | 15 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 150" width="100%" role="img" aria-labelledby="t1">  
 <title id="t1">(svg_diagram) Twelve bits grouped into three nibbles, each nibble becoming one hex digit: 1101 1010 0111 gives D A 7</title>  
 <g font-family="monospace" font-size="18" text-anchor="middle" fill="currentColor" stroke="currentColor">  
 <g fill="none" stroke-width="1.5">  
 <rect x="20" y="20" width="36" height="36" /><rect x="60" y="20" width="36" height="36" /><rect x="100" y="20" width="36" height="36" /><rect x="140" y="20" width="36" height="36" />  
 <rect x="200" y="20" width="36" height="36" /><rect x="240" y="20" width="36" height="36" /><rect x="280" y="20" width="36" height="36" /><rect x="320" y="20" width="36" height="36" />  
 <rect x="380" y="20" width="36" height="36" /><rect x="420" y="20" width="36" height="36" /><rect x="460" y="20" width="36" height="36" /><rect x="500" y="20" width="36" height="36" />  
 </g>  
 <g stroke="none">  
 <text x="38" y="44">1</text><text x="78" y="44">1</text><text x="118" y="44">0</text><text x="158" y="44">1</text>  
 <text x="218" y="44">1</text><text x="258" y="44">0</text><text x="298" y="44">1</text><text x="338" y="44">0</text>  
 <text x="398" y="44">0</text><text x="438" y="44">1</text><text x="478" y="44">1</text><text x="518" y="44">1</text>  
 <g font-size="12">  
 <text x="38" y="72">8</text><text x="78" y="72">4</text><text x="118" y="72">2</text><text x="158" y="72">1</text>  
 <text x="218" y="72">8</text><text x="258" y="72">4</text><text x="298" y="72">2</text><text x="338" y="72">1</text>  
 <text x="398" y="72">8</text><text x="438" y="72">4</text><text x="478" y="72">2</text><text x="518" y="72">1</text>  
 </g>  
 <text x="98" y="112" font-size="26">D</text><text x="278" y="112" font-size="26">A</text><text x="458" y="112" font-size="26">7</text>  
 <g font-size="12">  
 <text x="98" y="136">8+4+1 = 13</text><text x="278" y="136">8+2 = 10</text><text x="458" y="136">4+2+1 = 7</text>  
 </g>  
 </g>  
 <g fill="none" stroke-width="1.5">  
 <path d="M20 82 H176 M98 82 V92" /><path d="M200 82 H356 M278 82 V92" /><path d="M380 82 H536 M458 82 V92" />  
 </g>  
 </g>  
</svg>

**Invariant (the abstract rule):** In any base $b$, a digit string $d_{n-1}\dots d_1 d_0$ has the value

$$
v=\sum_{i=0}^{n-1} d_i\cdot b^{\,i}.
$$

Binary uses $b=2$ and hex uses $b=16$. Since $16=2^4$, **one hex digit is always exactly one nibble**, and **two hex digits are one byte**. A value of 64 bits is therefore exactly 16 hex digits ($64/4=16$).

### Worked → Faded Practice + Misconception Repair

#### Worked example: 218 in all three notations

**Goal:** convert decimal 218 to hex, then to binary, then check it against the lamp table.

| Step | Action | Why it works |
| --- | --- | --- |
| 1 | $218 \div 16 = 13$ remainder $10$ | Each division by 16 peels off the ones-position digit (the remainder) and shifts everything else right by one hex place. |
| 2 | Remainder 10 is `A`; quotient 13 is `D` | 13 is below 16, so it is the last digit. Read the digits **last remainder first**: `D`, `A`. |
| 3 | So $218 = \texttt{0xDA}$ | Check: $13\cdot16+10=208+10=218$ ✓ |
| 4 | `D`→`1101`, `A`→`1010`, giving `1101 1010` | Each hex digit expands to its own nibble (table above). No arithmetic is needed. |
| 5 | Compare with the lamp table: `11011010` | Identical, which confirms that the hex digits were just a regrouping of the same bits. |

**Odd bit counts:** Group nibbles starting from the *right* and pad the left end with zeros. The 7 bits `1011010` become `0101 1010`, which is `0x5A`. Leading zeros never change a value.

#### Faded example 1

Convert decimal **181** to hex and then to binary. The first step is done for you.

1. $181 \div 16 = $ ___ remainder ___.
2. Write the remainders as hex digits, last remainder first.
3. Expand each digit to a nibble.

> [!question]  
> Complete steps 1–3. Then verify by summing worths from the lamp table.

> [!check]- Answer & Why
>
> 1. $181\div16 = 11$ remainder $5$ (because $11\cdot16=176$).
> 2. 11 is `B`, so the hex value is `0xB5`.
> 3. `B`→`1011`, `5`→`0101`, so the binary is `1011 0101`.
>
> Verify: $128+32+16+4+1=181$ ✓. The lamps that are on are positions 7, 5, 4, 2, 0. The `5` nibble contributes 4+1 and the `B` nibble contributes 8+2+1 in sixteens, which is 176.

#### Faded example 2 (reverse direction)

Convert `0x3C` to decimal and to binary, in whichever order you prefer.

> [!question]  
> What are the decimal and binary values of `0x3C`?

> [!check]- Answer & Why  
> Decimal: $3\cdot16+12=60$. Binary: `3`→`0011`, `C`→`1100`, so `0011 1100`. Verify: $32+16+8+4=60$ ✓. The two routes agree because the nibbles are the same bits grouped differently.

#### Reading literal spellings in real tools

The same number can be written several ways. Here is **thirty-one** in each spelling.

| Where | Hex | Binary | Decimal | Notes |
| --- | --- | --- | --- | --- |
| NASM (Intel) | `0x1F` or `1Fh` | `0b11111` or `11111b` | `31` | The `h`-suffix form must **start with a digit**, so write `0FFh`, never `FFh` (NASM would read that as a name). A leading `0` is *not* octal in NASM: `010` is ten. |
| `objdump -M intel` | `0x1f` | n/a | n/a | Immediate values print as lowercase hex with `0x`. The leading address column (for example, `401136:`) has **no prefix but is always hex**. |
| `objdump` default / GAS (AT&T) | `$0x1f` | n/a | `$31` | `$` marks an *immediate* value (a number written directly in the instruction). It is not part of the number. |
| GDB | `p/x 31` prints hex | `p/t 31` prints binary | `p 31` or `p/d 0x1F` | GDB follows C: a leading `0` means **octal** (base 8), so `p 010` is eight. |
| Windows debuggers | default radix is hex | n/a | `0n31` | WinDbg reads bare numbers as hex, the reverse of the Linux tools above. |

The literals are spelled identically in x86-32 and x86-64 code; only the *number of bits* you may need differs.

```mermaid
flowchart TD
  A[Literal text] --> B{Starts with 0x?}
  B -- yes --> H[Hexadecimal]
  B -- no --> C{Starts with 0b?}
  C -- yes --> N[Binary]
  C -- no --> D{Ends with h or b?}
  D -- "h" --> H
  D -- "b" --> N
  D -- neither --> E{Leading 0 in gdb, bash, or C?}
  E -- yes --> O[Octal, so 010 is eight]
  E -- no --> DEC[Decimal]
```

#### Runnable checks (compare against your hand results)

```bash
echo $((2#11011010))     # binary to decimal; hand result: 218
echo $((16#DA))          # hex to decimal; hand result: 218
printf '%x\n' 218        # decimal to hex; hand result: da
echo $((010))            # bash follows C octal rules; hand result: 8

gdb -q -batch -ex 'p/x 31' -ex 'p/t 31' -ex 'p 010' -ex 'p/d 0x1F'
# GDB prefixes each result with $N = ; hand results: 0x1f, 11111, 8, 31
```

```nasm
; lit.asm: db emits one byte per value
db 0x1F, 1Fh, 0b11111, 11111b, 31, 010
```

```bash
nasm -f bin lit.asm -o lit.bin && od -An -tu1 lit.bin
# hand-derived expectation: five copies of 31, then 10 (NASM reads 010 as ten)
```

#### Misconception repair

**Misconception 1: "`0x10` is ten, because the digits look decimal."**  
The `0x` prefix switches the base. The `1` sits in the sixteens position, so $\texttt{0x10}=1\cdot16+0=16$. Ten is written `0xA`. The digits `0`–`9` look the same in every base, so the *prefix or suffix is the only clue*. A bare `10` in NASM or GDB is decimal ten, while `10h` is sixteen.

**Misconception 2: "One hex digit equals one byte."**  
A hex digit has 16 possible values, which is $2^4$, so it carries **4 bits**: one nibble. A byte is 8 bits, so it takes **two** hex digits. `0xDA` has two digits and is one byte. `0xA` is one nibble, which you can also write `0x0A` to make the byte explicit.

### Exit Check (Production & Transfer)

> [!question]  
> **Part A (causal):** Why does hex convert to binary one digit at a time, while decimal does not? Use place value in your answer.
>
> **Part B (production):** Convert the 16-bit pattern `1010 0111 1100 0001` to hex, then to decimal.
>
> **Part C (transfer):** A tool prints the 64-bit pattern `0x00000000deadbeef`. How many hex digits, nibbles, and bytes is that? Then decide which of these are valid NASM spellings of forty-two: `0x2A`, `2Ah`, `101010b`, `0b101010`, `42`, `2A`.

> [!check]- Answer & Why  
> **Part A:** Sixteen is $2^4$, so one hex position is worth exactly 4 binary positions. Four bits give 16 patterns, one per hex digit, so the nibble boundaries line up exactly with hex digit boundaries. Ten is not a power of 2, so a decimal digit does not line up with any whole group of bits.
>
> **Part B:** `1010`=A, `0111`=7, `1100`=C, `0001`=1, so the hex value is `0xA7C1`. Decimal: $10\cdot4096+7\cdot256+12\cdot16+1=40960+1792+192+1=42945$.
>
> **Part C:** `0x00000000deadbeef` has **16 hex digits**. Each digit is one nibble, so that is **16 nibbles**, and two nibbles per byte makes **8 bytes** ($16\cdot4=64$ bits). The eight leading zeros are padding that does not change the value. The first five spellings all equal 42:
>
> - $\texttt{0x2A}=2\cdot16+10=42$
> - $\texttt{2Ah}=42$
> - $\texttt{101010b}=32+8+2=42$
> - $\texttt{0b101010}=42$
> - `42` is plain decimal
>
> `2A` is **not a valid NASM number**. It has a letter but no `0x` prefix or `h` suffix, so NASM will report an error instead of guessing the base.

### Retention Anchors

**Core primitives**

- **Bit:** one binary digit (0 or 1). **Nibble:** 4 bits. **Byte:** 8 bits.
- **Place value:** $v=\sum d_i\,b^i$ in any base. Binary worths are 1, 2, 4, 8, 16, 32, 64, 128, and so on.
- **Hex digits:** 0–9 and A–F (10–15). One hex digit is one nibble, and two are one byte.
- **Literal spellings:** `0x1F`, `1Fh`, and `0b1011` (also `1011b`). A bare number is decimal, and AT&T adds a leading `$` for immediates.

**Causal edges**

- Because $16=2^4$, hex digit boundaries coincide with nibble boundaries, so hex ↔ binary conversion is a table lookup, not arithmetic.
- Because the base is announced only by the prefix or suffix, the same digits (`10`) mean different numbers in different spellings.
- Because 64 bits is 16 nibbles, a full 64-bit pattern needs 16 hex digits and no more.

**Boundary conditions**

- Group bits into nibbles **from the right**, and pad the left end with zeros.
- NASM's `h` suffix needs a leading digit (`0FFh`, not `FFh`).
- A leading `0` means octal in GDB, bash, and C, but *not* in NASM, where `010` is ten.
- Unprefixed columns in `objdump` listings (such as addresses) are hex, and Windows debuggers default to hex while Linux tools default to decimal.
