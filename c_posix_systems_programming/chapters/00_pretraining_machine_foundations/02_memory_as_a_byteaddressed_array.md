## Memory as a Byte-Addressed Array

### Advance Organizer

**Where this fits.** This unit sits in Chapter 0, the machine foundations. It follows *Bits, Hex, and Two's Complement*, where you learned that a number is a pattern of bits and that a fixed number of bits wraps around when it overflows. Here you learn where those patterns live while a program runs.

**The problem it solves.** Later you will work with pointers, heap allocation, structs, hex dumps in a debugger, and bytes sent over a network. Each of those is confusing if you picture memory as a set of named boxes. This unit replaces that picture with a more accurate one: memory is a very long row of numbered, anonymous bytes. Every later bug in this course, such as a buffer overrun, a misread struct, or a corrupted pointer, is easier to understand with that picture.

**What you will be able to do by the end.**

1. Say exactly which addresses a value occupies.
2. Decide whether a value's start address is properly aligned.
3. Turn bytes in a hex dump back into numbers, and numbers into bytes.

> [!note] Why this unit is paper-and-pencil  
> The C tools that print real bytes need type names and `sizeof`, which come in later units. You will do this by hand first, and then check your hand skills against real programs.

---

> [!question] Entry Prediction  
> You write the 4-byte number `0x12345678` into memory starting at address `0x1000`. Each byte occupies one address: `0x1000`, `0x1001`, `0x1002`, `0x1003`.
>
> Before reading on, write down the byte you expect at each of those four addresses, in order. Then note how confident you are, from 1 to 5.

> [!check]- Answer & Why  
> On the machines you will use (x86-64, and most ARM systems running Linux), the bytes in address order are **`78 56 34 12`**. Many people guess `12 34 56 78` because that is how we write the number on paper.
>
> If you guessed `12 34 56 78`, your guess matched the written form of the number, which is a reasonable thing to guess. The hardware convention is different: it puts the *least significant* byte at the *lowest* address. The rest of this unit explains why that works and how to use it without errors.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a street of identical mailboxes

Picture a very long street of mailboxes, numbered `4096, 4097, 4098, …` (the first of these is `0x1000` in hex). Three rules describe it:

- Each mailbox holds **exactly one byte**, a number from 0 to 255 (`00` to `FF` in hex, two hex digits, as you saw in the previous unit).
- Each mailbox has a **number** on it, its **address**. Nothing else is written on it: no names, no labels, no "this one is the age."
- The only operations are "read the byte in mailbox $A$" and "put this byte in mailbox $A$."

A number bigger than 255 does not fit in one mailbox, so it must be split across *adjacent* mailboxes. That raises two questions: which mailboxes, and which piece goes in which? The rest of this unit answers them.

#### Representational: 16 bytes, one 4-byte value

Here are 16 mailboxes starting at `0x1000`, with the value `0x12345678` stored little-endian. The cells marked `--` have not been written, so their contents are unknown.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 180" width="100%" role="img" aria-label="Sixteen byte cells at addresses 0x1000 to 0x100F; the bytes 78 56 34 12 occupy 0x1000 to 0x1003 in that order" font-family="sans-serif">  
 <title>Little-endian layout of 0x12345678 stored at 0x1000 (svg_diagram)</title>  
 <text x="28" y="30" font-size="12" fill="currentColor">0x1000 (lowest address)</text>  
 <text x="732" y="30" font-size="12" text-anchor="end" fill="currentColor">0x100F (highest address)</text>  
 <g stroke="currentColor" stroke-opacity="0.5" stroke-width="1">  
 <rect x="28" y="44" width="44" height="44" fill="`#4f8ef7`" fill-opacity="0.25" />  
 <rect x="72" y="44" width="44" height="44" fill="`#4f8ef7`" fill-opacity="0.25" />  
 <rect x="116" y="44" width="44" height="44" fill="`#4f8ef7`" fill-opacity="0.25" />  
 <rect x="160" y="44" width="44" height="44" fill="`#4f8ef7`" fill-opacity="0.25" />  
 <rect x="204" y="44" width="44" height="44" fill="none" />  
 <rect x="248" y="44" width="44" height="44" fill="none" />  
 <rect x="292" y="44" width="44" height="44" fill="none" />  
 <rect x="336" y="44" width="44" height="44" fill="none" />  
 <rect x="380" y="44" width="44" height="44" fill="none" />  
 <rect x="424" y="44" width="44" height="44" fill="none" />  
 <rect x="468" y="44" width="44" height="44" fill="none" />  
 <rect x="512" y="44" width="44" height="44" fill="none" />  
 <rect x="556" y="44" width="44" height="44" fill="none" />  
 <rect x="600" y="44" width="44" height="44" fill="none" />  
 <rect x="644" y="44" width="44" height="44" fill="none" />  
 <rect x="688" y="44" width="44" height="44" fill="none" />  
 </g>  
 <g stroke="currentColor" stroke-width="3">  
 <line x1="28" y1="40" x2="28" y2="92" />  
 <line x1="204" y1="40" x2="204" y2="92" />  
 <line x1="380" y1="40" x2="380" y2="92" />  
 <line x1="556" y1="40" x2="556" y2="92" />  
 <line x1="732" y1="40" x2="732" y2="92" />  
 </g>  
 <g font-family="monospace" font-size="16" font-weight="bold" text-anchor="middle" fill="currentColor">  
 <text x="50" y="72">78</text><text x="94" y="72">56</text><text x="138" y="72">34</text><text x="182" y="72">12</text>  
 <text x="226" y="72" fill-opacity="0.4">--</text><text x="270" y="72" fill-opacity="0.4">--</text><text x="314" y="72" fill-opacity="0.4">--</text><text x="358" y="72" fill-opacity="0.4">--</text>  
 <text x="402" y="72" fill-opacity="0.4">--</text><text x="446" y="72" fill-opacity="0.4">--</text><text x="490" y="72" fill-opacity="0.4">--</text><text x="534" y="72" fill-opacity="0.4">--</text>  
 <text x="578" y="72" fill-opacity="0.4">--</text><text x="622" y="72" fill-opacity="0.4">--</text><text x="666" y="72" fill-opacity="0.4">--</text><text x="710" y="72" fill-opacity="0.4">--</text>  
 </g>  
 <g font-family="monospace" font-size="11" text-anchor="middle" fill="currentColor">  
 <text x="50" y="106">1000</text><text x="94" y="106">1001</text><text x="138" y="106">1002</text><text x="182" y="106">1003</text>  
 <text x="226" y="106">1004</text><text x="270" y="106">1005</text><text x="314" y="106">1006</text><text x="358" y="106">1007</text>  
 <text x="402" y="106">1008</text><text x="446" y="106">1009</text><text x="490" y="106">100A</text><text x="534" y="106">100B</text>  
 <text x="578" y="106">100C</text><text x="622" y="106">100D</text><text x="666" y="106">100E</text><text x="710" y="106">100F</text>  
 </g>  
 <path d="M28 118 V126 H204 V118" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="116" y="144" font-size="12" text-anchor="middle" fill="currentColor">one 4-byte value, starting at 0x1000</text>  
 <text x="28" y="168" font-size="12" fill="currentColor">78 is the least significant byte, and it sits at the lowest address (little-endian).</text>  
</svg>

The thick vertical lines mark every fourth address (`0x1000`, `0x1004`, `0x1008`, `0x100C`, `0x1010`). You will use them shortly for alignment.

#### Worked Example: store `0x12345678` at `0x1000`, then read it back as bytes

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | Draw 16 cells labeled `0x1000`–`0x100F` | See diagram | The address of the $n$-th cell is `0x1000` $+\,n$. |
| 2 | Split the value into bytes | `12` · `34` · `56` · `78` | Two hex digits are 8 bits, which is one byte. The leftmost pair carries the biggest place value. |
| 3 | Choose the order: little-endian | Least significant byte (`78`) goes to the lowest address | This is the convention of the processors you will use. |
| 4 | Write | `0x1000`→`78`, `0x1001`→`56`, `0x1002`→`34`, `0x1003`→`12` | Each byte occupies exactly one address. |
| 5 | Check alignment | `0x1000` is a multiple of 4, so it is aligned | See the next section. |
| 6 | Read back as bytes, in address order | `78 56 34 12` | You read the cells left to right, from low to high address. |
| 7 | Reassemble the number | Reverse the byte order: `12 34 56 78` → `0x12345678` | The last byte read is the most significant. |

#### Abstract: the invariant rule

A value that is $N$ bytes wide and starts at address $A$ occupies addresses $A$ through $A+N-1$. If $b_i$ is the byte at address $A+i$, the little-endian value is:

$$
\text{value}=\sum_{i=0}^{N-1} b_i\cdot 256^{\,i}
$$

This is positional notation from the previous unit, with base 256 instead of base 10 or 2. Each byte is one "digit" with a place value of $256^i$. For our example:

$$
\texttt{0x78}\cdot256^0+\texttt{0x56}\cdot256^1+\texttt{0x34}\cdot256^2+\texttt{0x12}\cdot256^3 = 305{,}419{,}896
$$

**Address ranges are the source of many off-by-one errors.** $N$ bytes starting at $A$ end at $A+N-1$, not at $A+N$. For example, 8 bytes starting at `0x1008` end at `0x100F`, because `0x1008 + 8 = 0x1010` is the first address *after* the range.

---

#### Word size and alignment

**Word size** is the natural chunk of data the processor handles in one step. It is 8 bytes (64 bits) on the machines you will use. An address is itself just a number, so on such a machine one address fits in one 8-byte value. This is what a pointer will turn out to be: an address stored in memory like any other value. Be careful with the word "word": some older documentation uses it for 2 bytes. This course will always state widths in bytes.

| Width | Bits | Hex digits | Aligned when the start address is a multiple of | Last hex digit of an aligned address |
| --- | --- | --- | --- | --- |
| 1 byte | 8 | 2 | 1 (any address) | any |
| 2 bytes | 16 | 4 | 2 | `0 2 4 6 8 A C E` |
| 4 bytes | 32 | 8 | 4 | `0 4 8 C` |
| 8 bytes | 64 | 16 | 8 | `0 8` |

**Alignment** means a value of width $N$ starts at an address that is a multiple of $N$ (for $N$ = 1, 2, 4, 8). The last-hex-digit shortcut works because 16 is a multiple of 8, so only the final digit decides divisibility by 2, 4, or 8.

**Why alignment exists.** Memory hardware moves data in fixed-size aligned chunks. An aligned 4-byte value sits inside one chunk. A misaligned one, such as a 4-byte value at `0x1006`, straddles the boundaries at `0x1004` and `0x1008`, so the hardware may need two chunk transfers instead of one. Some processors refuse misaligned accesses entirely. x86-64 usually accepts them at a performance cost. *Preview:* the C language itself treats misaligned access through a pointer as undefined behavior, a term you will define precisely when you meet C pointers.

> [!question] Faded Example, Part 1  
> The region is `0x1000`–`0x100F`. Store the 4-byte value `0x0A0B0C0D` at address `0x1004`, little-endian.
>
> (a) Is `0x1004` aligned for a 4-byte value? (b) Which byte goes at each of `0x1004`, `0x1005`, `0x1006`, `0x1007`?

> [!check]- Answer & Why  
> (a) Yes. `0x1004` is 4100 in decimal, and $4100 = 4 \times 1025$. By the shortcut, its last hex digit `4` is in `0 4 8 C`.
>
> (b) Split into bytes: `0A` `0B` `0C` `0D`. The least significant byte is `0D`, so it goes at the lowest address: `0x1004`→`0D`, `0x1005`→`0C`, `0x1006`→`0B`, `0x1007`→`0A`. Reading back in address order gives `0D 0C 0B 0A`. Reversing gives `0A 0B 0C 0D`, which is the original value.

> [!question] Faded Example, Part 2  
> The 4-byte value from Part 1 is still at `0x1004`–`0x1007`. Now also store the 8-byte value `0x1122334455667788` somewhere in `0x1000`–`0x100F`. It must be aligned and must not overlap the 4-byte value.
>
> (a) Which start address works, and why are the others impossible? (b) Write all 8 bytes with their addresses.

> [!check]- Answer & Why  
> (a) An aligned 8-byte value can start only at `0x1000` or `0x1008`, the multiples of 8 in the region. Starting at `0x1000` would occupy `0x1000`–`0x1007`, which overwrites the 4-byte value at `0x1004`–`0x1007`. That leaves **`0x1008`**, which occupies `0x1008`–`0x100F`. A start such as `0x1004` fails twice: it overlaps, and `0x1004` is not a multiple of 8.
>
> (b) The bytes are `11 22 33 44 55 66 77 88`, with the least significant byte (`88`) first. So `0x1008`→`88`, `0x1009`→`77`, `0x100A`→`66`, `0x100B`→`55`, `0x100C`→`44`, `0x100D`→`33`, `0x100E`→`22`, `0x100F`→`11`. The last address is `0x1008 + 8 − 1 = 0x100F`, the final byte of the region.

---

### First-Principles Mechanism & Misconceptions

#### Why addresses are just numbers, and values are just bytes

Memory hardware answers only two kinds of requests: "return the byte at address $A$" and "set the byte at address $A$." Every larger operation is built from these. So memory has no concept of "this region is a number, that region is text." It holds bytes, and the *reader* decides how many bytes to combine and how.

The same bytes can be read several ways. With `78 56 34 12` stored at `0x1000`:

| Read | Bytes used (address order) | Value |
| --- | --- | --- |
| 1 byte at `0x1000` | `78` | `0x78` |
| 2 bytes at `0x1000` | `78 56` | `0x5678` |
| 4 bytes at `0x1000` | `78 56 34 12` | `0x12345678` |
| 2 bytes at `0x1002` | `34 12` | `0x1234` |

Memory stores no tag saying "this was a 4-byte value." Notice that the low part of the number is found at the *same address* whatever width you read. One commonly cited reason for little-endian is that carries in addition travel from low bytes to high bytes, so the hardware can begin at the lowest address and move upward.

#### Misconception 1: "Memory is organized as variables with names"

> [!question] Predict  
> A program has a variable called `total`. While it runs, you inspect memory byte by byte. Do you expect to find the letters `t o t a l` stored beside its value? What is *actually* at the location the program calls `total`?

> [!check]- Answer & Why (Refute)  
> No labels exist in the running memory. The name `total` is a convenience in the source code. When the program runs, `total` has become just an **address** (a start) plus an agreed **width** (how many bytes to combine). Memory at that address holds anonymous bytes such as `2A 00 00 00`, with nothing recording that they are called `total`, or that they are a number rather than text. Debuggers can show names only because the compiler can save optional name information in the executable file, separate from the data in memory.

**Repair:** replace "a variable is a named box" with "a variable is an *address + width + interpretation* chosen by the program." The name belongs to the programmer, and the hardware only sees addresses.

#### Misconception 2: "The most significant byte is always at the lowest address"

> [!question] Predict  
> A colleague says: "Of course `0x12345678` is stored as `12 34 56 78`. Numbers always put the biggest part first, in memory too." Describe one experiment that would test this claim, and what you would see on an x86-64 Linux machine.

> [!check]- Answer & Why (Refute)  
> Store the value, then read its first byte (the one at the lowest address). If the colleague were right you would see `12`. On x86-64 you see `78`, the *least* significant byte. Writing the biggest digit first is a convention for human writing on paper. Hardware chooses its own convention.
>
> The opposite convention, **big-endian** (most significant byte at the lowest address), also exists. It is used by some older processors and by network protocol headers, so you will meet it in the sockets chapter. **Little-endian** is what x86-64 uses, and what ARM systems running Linux use by default.

**Repair:** "Which end comes first" is a *property of the platform*, not a law of numbers. For this course's machines: **least significant byte first**. Byte order reverses *bytes* only. The two hex digits inside a byte stay in their written order, so `0x78` is stored as `78`, not `87`.

#### Boundary conditions: where this model stops

- **This is a flat model.** Real programs see *virtual* addresses that the OS and hardware translate to physical memory, and fast hardware *caches* hold copies of recently used bytes. These affect **performance and protection** (some addresses are off-limits), not what a read returns, so they are deferred to later chapters.
- **Addresses here are small and illustrative.** Real addresses on 64-bit machines are much larger numbers.
- **Endianness applies to multi-byte values only.** A single byte has no byte order.
- **Alignment rules are platform-dependent.** The "multiple of $N$" rule for widths 1, 2, 4, 8 is the safe general rule. What happens on a violation (slowdown, fault, or undefined behavior in C) differs by processor and language.

---

### Contrasting Cases

| Case | Value (width) | Start address | Bytes at ascending addresses | Aligned? | What it shows |
| --- | --- | --- | --- | --- | --- |
| A | `0x12345678` (4) | `0x1000` | `78 56 34 12` | Yes (`0` ∈ `0 4 8 C`) | The standard case. |
| B | `0xABCD` (2) | `0x1006` | `CD AB` | Yes (even) | Different width, same rule. The low byte comes first. |
| C | `0x0000000000000100` (8) | `0x1008` | `00 01 00 00 00 00 00 00` | Yes (`8`) | The only non-zero byte is the *second*, not the last. This is not a "reverse everything" rule. |
| Non-example 1 | `0x12345678` (4) | `0x1006` | `78 56 34 12` | **No** (`6` ∉ `0 4 8 C`) | The bytes are correct, but the value straddles the boundaries at `0x1008`. This is the misalignment error. |
| Non-example 2 | `0x12345678` (4) | `0x1000` | `12 34 56 78` | Yes | A valid *big-endian* layout, but **not** what a little-endian machine produces. Don't confuse the two. |

**What varies:** the width, the start address, and the value. **What stays invariant:** the least significant byte sits at the lowest address, and a value starting at $A$ occupies $A$ through $A+N-1$. A value is aligned exactly when $A$ is a multiple of $N$.

---

### Exit Check (Unassisted Production)

Do these on paper with the dump visible. Reveal each answer only after you commit.

This dump has 32 bytes in two rows. The left column is the address of the first byte in that row, and byte $k$ of a row is at that row's address $+\,k$.

```plaintext
0x4000:  78 56 34 12  EF BE AD DE  01 00 00 00  00 00 00 00
0x4010:  F6 FF FF FF  00 01 00 00  08 07 06 05  04 03 02 01
```

> [!question] Mechanism recall  
> A little-endian machine stores the 4-byte value `0xCAFEBABE` starting at `0x2008`. (a) List the byte at each address. (b) What is the range of addresses used? (c) Is the start aligned?

> [!check]- Answer & Why  
> (a) The bytes, most to least significant, are `CA FE BA BE`. Little-endian puts the *least* significant first: `0x2008`→`BE`, `0x2009`→`BA`, `0x200A`→`FE`, `0x200B`→`CA`.  
> (b) `0x2008` through `0x200B` ($A+N-1 = \texttt{0x2008}+4-1$).  
> (c) Yes. `0x2008` ends in `8`, and `8` is in `0 4 8 C`.

> [!question] Discrimination  
> (a) Which of these are aligned? (i) 4-byte value at `0x100A`; (ii) 8-byte value at `0x1018`; (iii) 2-byte value at `0x1001`; (iv) 4-byte value at `0x1010`.  
> (b) A colleague looks at bytes `12 34 56 78` at `0x5000` on a little-endian machine and says the 4-byte value there is `0x12345678`. Are they right?

> [!check]- Answer & Why  
> (a) (i) No: `0x100A` is 4106, which is not a multiple of 4 (last digit `A` ∉ `0 4 8 C`). (ii) Yes: `0x18` = 24 = $8\times3$. (iii) No: an odd address cannot hold an aligned 2-byte value. (iv) Yes: `0x10` = 16 is a multiple of 4.  
> (b) No. Bytes in address order are `12 34 56 78`, so the *least* significant byte is `12`. Value = $\texttt{0x12}\cdot256^0+\texttt{0x34}\cdot256^1+\texttt{0x56}\cdot256^2+\texttt{0x78}\cdot256^3 = \texttt{0x78563412}$. The colleague applied the big-endian reading.

> [!question] Novel transfer 1: reconstruct values from the dump  
> Using the dump above, give the value of each read in hex. (a) 4-byte at `0x4000`. (b) 4-byte at `0x4004`. (c) 8-byte at `0x4008`. (d) 2-byte at `0x4014`. (e) 8-byte at `0x4018`.

> [!check]- Answer & Why  
> Reverse the bytes read in address order:  
> (a) `78 56 34 12` → `0x12345678`.  
> (b) `EF BE AD DE` → `0xDEADBEEF`.  
> (c) `01 00 00 00 00 00 00 00` → `0x0000000000000001`, which is 1. The only non-zero byte is the *lowest-addressed*, hence least significant.  
> (d) Row `0x4010`, column 4 is `0x4014`: the bytes are `00 01` → `0x0100` = 256.  
> (e) `08 07 06 05 04 03 02 01` → `0x0102030405060708`.

> [!question] Novel transfer 2: misalignment and a partial overwrite  
> (a) In the same dump, which of these reads are *aligned*? 4-byte at `0x4006`; 8-byte at `0x4014`; 2-byte at `0x4013`; 4-byte at `0x4018`; 8-byte at `0x4020`.  
> (b) You store the 4-byte value `0x000000FF` at `0x3000`. Then another piece of code overwrites **only** the byte at `0x3001` with `01`. What is the 4-byte value at `0x3000` now?  
> (c) A buffer of 24 bytes begins at `0x1FF8`. What is its last address?

> [!check]- Answer & Why  
> (a) `0x4006`: 6 is not a multiple of 4, so **no**. `0x4014` for 8 bytes: last digit `4` ∉ `0 8`, so **no**. `0x4013` for 2 bytes: odd, so **no**. `0x4018` for 4 bytes: `8` ∈ `0 4 8 C`, so **yes**. `0x4020`: ends in `0`, so **yes**.  
> (b) Initially `0x3000`→`FF`, `0x3001`→`00`, `0x3002`→`00`, `0x3003`→`00`. After the overwrite the bytes are `FF 01 00 00`. Reversing gives `0x000001FF`, which is 511. This shows that touching *one byte* changes a *different part* of the number than the end you might expect: byte 1 has place value $256^1$.  
> (c) 24 = `0x18`. `0x1FF8 + 0x18 = 0x2010` is the first address after the buffer, so the last address is **`0x200F`**. The hex carry across `0x2000` is where mistakes often happen.

> [!question] Spiral link: two's complement in memory  
> Row `0x4010` begins with `F6 FF FF FF`. (a) What 4-byte hex value is this? (b) If this is a *signed* two's complement 4-byte number, what decimal value is it? (c) What would the same bytes mean read as an *unsigned* number?

> [!check]- Answer & Why  
> (a) Reverse the bytes: `0xFFFFFFF6`.  
> (b) In 32-bit two's complement, a number with the top bit set is negative. $\texttt{0xFFFFFFF6}-2^{32} = -10$. Equivalently, $2^{32}-\texttt{0xFFFFFFF6}=\texttt{0xA}=10$, so the value is $-10$. The bytes did not change when you chose a signed reading. Only your interpretation did, as in the earlier table where one set of bytes gave several values.  
> (c) Unsigned, it is $2^{32}-10 = 4{,}294{,}967{,}286$. The memory holds the same pattern of bits either way. The signed or unsigned reading is chosen by the *reader*.

---

### Retention Anchors

**Primitives**

- Memory is a long array of 1-byte cells, each identified by an **address** (a plain number). Cells have no names and no type tags.
- $N$ bytes starting at $A$ occupy $A$ through $A+N-1$.
- **Word size:** the machine's natural width (8 bytes here). An address is itself a number that fits in one word.
- **Alignment:** a value of width $N$ is aligned when its start address is a multiple of $N$. For 4 and 8 this means the last hex digit is in `0 4 8 C` or `0 8`.
- **Little-endian:** the least significant byte goes at the lowest address.

**Causal edges**

- Hardware answers only "read or write byte $A$," so wider values are combinations of adjacent bytes, and the *reader* chooses the width and interpretation.
- Each byte has place value $256^i$, which is why reordering bytes changes the value.
- Misaligned values straddle hardware chunk boundaries, which is why they cost extra work or are forbidden.
- The same bytes can be read at several widths and signednesses. The bytes themselves do not change.

**Refuted misconceptions**

- ~~Memory is made of named variables.~~ A name is a programmer's label for address + width + interpretation.
- ~~The most significant byte is always at the lowest address.~~ That is big-endian. Your machines are little-endian. Byte order reverses *bytes*, not the hex digits inside a byte.

**Boundary:** this flat model ignores virtual memory and caches, which matter for performance and protection later, not for what a read returns.

**Spiral link:** two's complement and wraparound from *Bits, Hex, and Two's Complement* describe what a byte pattern *means*. This unit tells you *where* those patterns sit and *in what order*. The next unit, **ch00.it03 (The Shell, the Compile Pipeline, and the Build Loop)**, gives you the tools to build and run programs, so you can begin checking these hand-built pictures against real memory.
