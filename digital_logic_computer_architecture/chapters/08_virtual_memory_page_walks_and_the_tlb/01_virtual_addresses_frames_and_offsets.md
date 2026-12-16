## Virtual Addresses, Frames, and Offsets

### Advance Organizer

**Where this fits.** So far, every memory address in this course has been treated as naming a real byte in the RAM chips: the effective address (base + offset) that the load/store datapath computes, and the address you cut into tag, index, and block offset for a cache. This unit splits that idea in two. The number a program computes is a **virtual address**. The number that finally reaches the RAM chips is a **physical address**. Hardware converts one into the other on every memory access.

**The problem it solves.** Many programs run at the same time on one machine, and each wants to use addresses starting near zero, as if it owned all of memory. Without a conversion step, they would overwrite each other.

**Scope of this unit.** You are *handed* the assignments that say which RAM region each program's chunk landed in, and you practice the arithmetic of converting one address. How the hardware stores and finds those assignments quickly is the next unit.

**Refreshers on prerequisites (one sentence each):**

- *Powers of two and bit fields (ch00.it03):* a value with $n$ bits has $2^n$ patterns, and you can cut a number into a high field and a low field by position.
- *Memory as numbered bytes (ch00.it04):* memory is a long row of bytes, each with its own number, and one hex digit is exactly 4 bits.
- *Loads and stores in the datapath (ch04.it04):* the ALU adds a base register and an immediate to form the effective address, and that number is sent to data memory.

**Pre-trained terms.**

- The **operating system (OS)** is the always-running program that manages shared hardware and decides who gets which part of memory.
- A **pointer** is a variable whose value is a memory address.
- `0x` marks a hex number. `0x4000` is shorthand for `0x00004000`; we pad to 8 hex digits (32 bits) when we need to see every digit.

**Toy machine used throughout (stated defaults):** virtual addresses are 32 bits, and RAM is 256 MiB, so physical addresses are 28 bits ($256\ \text{MiB} = 2^8 \times 2^{20} = 2^{28}$ bytes, which is 7 hex digits).

---

> [!question] Entry Prediction  
> Programs A and B run at the same time on one machine with one set of RAM chips. Each executes the same code:
>
> 
>
```c
int x = 0;
int *p = &x;
printf("%p\n", p);   // prints the address stored in p
x = VALUE;           // A stores 7, B stores 99
```
>
> **Both programs print `0x00004000`.** After both have stored their values, each program reads `x` back.  
> Predict: (1) what does each program read? (2) What does that tell you about whether the printed number `0x00004000` can be the actual position of the byte in the RAM chips?

> [!check]- Answer & Why  
> Program A reads 7 and program B reads 99. Each sees its own value.  
> If `0x00004000` were a physical RAM location, both programs would write to the *same byte*. The second write would overwrite the first, and one program would read the other's value. Since each program reads its own value back, the two writes went to *different* physical bytes, even though the printed numbers were identical. So the printed number is not the RAM position. Something between the program and the chips converts it, and it converts differently for each program.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: binders and a filing cabinet

Picture each program owning a **binder** whose sheets are numbered 0, 1, 2, … and each sheet holds exactly 4096 bytes. The program only knows "sheet 4, position 0xA3C on that sheet." The OS keeps all the real sheets in one shared **filing cabinet** with numbered slots. Program A's sheet 4 sits in slot `0x0120`. Program B's sheet 4 sits in slot `0x0377`.

Two things follow:

- Both programs say "sheet 4" and mean different physical sheets.
- Position-on-the-sheet never changes when a sheet is placed in a slot. The sheet moves whole.

The vocabulary:

| Binder story | Technical term | Size here |
| --- | --- | --- |
| Sheet in a program's binder | **page** (a fixed-size chunk of virtual addresses) | 4 KiB = 4096 bytes |
| Slot in the shared cabinet | **frame** (a chunk of physical RAM, same size as a page) | 4 KiB |
| Sheet number | **page number** | — |
| Position on the sheet | **offset** | 0 to 4095 |

#### Step 2 — Representational: the assignments and the bit picture

This is the list of assignments the OS made. You are given it; how hardware finds it is next unit's topic.

| Program | Page number | Assigned frame number |
| --- | --- | --- |
| A | `0x00004` | `0x0120` |
| A | `0x00005` | `0x00F3` |
| A | `0x0001B` | `0x0A55` |
| B | `0x00004` | `0x0377` |
| B | `0x00005` | `0x02C1` |
| B | `0x7FFFE` | `0x1F00` |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" role="img" aria-label="(svg_diagram) Address split">  
 <title>(svg_diagram) A 32-bit virtual address splits into a 20-bit page number and a 12-bit offset. The physical address keeps the 12-bit offset unchanged and replaces the page number with a 16-bit frame number.</title>  
 <text x="40" y="18" font-size="14" fill="currentColor" font-weight="bold">Virtual address (32 bits)</text>  
 <text x="40" y="36" font-size="12" fill="currentColor">bit 31</text>  
 <text x="396" y="36" font-size="12" fill="currentColor" text-anchor="end">bit 12</text>  
 <text x="404" y="36" font-size="12" fill="currentColor">bit 11</text>  
 <text x="616" y="36" font-size="12" fill="currentColor" text-anchor="end">bit 0</text>  
 <rect x="40" y="42" width="360" height="48" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="220" y="72" font-size="14" fill="currentColor" text-anchor="middle">page number (20 bits)</text>  
 <rect x="400" y="42" width="216" height="48" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="508" y="72" font-size="14" fill="currentColor" text-anchor="middle">offset (12 bits)</text>  
 <line x1="150" y1="90" x2="200" y2="150" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
 <text x="215" y="125" font-size="13" fill="currentColor">replaced by the OS's assigned frame</text>  
 <line x1="508" y1="90" x2="508" y2="150" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
 <text x="520" y="125" font-size="13" fill="currentColor">copied unchanged</text>  
 <rect x="112" y="152" width="288" height="48" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="256" y="182" font-size="14" fill="currentColor" text-anchor="middle">frame number (16 bits)</text>  
 <rect x="400" y="152" width="216" height="48" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="508" y="182" font-size="14" fill="currentColor" text-anchor="middle">offset (12 bits)</text>  
 <text x="112" y="218" font-size="12" fill="currentColor">bit 27</text>  
 <text x="616" y="218" font-size="12" fill="currentColor" text-anchor="end">bit 0</text>  
 <text x="40" y="240" font-size="14" fill="currentColor" font-weight="bold">Physical address (28 bits)</text>  
</svg>

The same virtual address in two programs ends up at two different physical places:

```mermaid
flowchart LR
  A["Program A<br/>pointer 0x00004000"] -->|"page 0x00004 to frame 0x0120"| PA["Physical 0x0120000"]
  B["Program B<br/>pointer 0x00004000"] -->|"page 0x00004 to frame 0x0377"| PB["Physical 0x0377000"]
  PA --> RAM[("Shared RAM: two different bytes")]
  PB --> RAM
```

This resolves the entry prediction. A stores 7 at physical `0x0120000`, B stores 99 at physical `0x0377000`, and neither disturbs the other.

#### Step 3 — Abstract: the invariant rule

Let the page size be $P = 2^k$ bytes (here $k = 12$, so $P = 4096$). For any virtual address VA:

$$
\text{page number} = \lfloor \text{VA} / P \rfloor, \qquad \text{offset} = \text{VA} \bmod P
$$

$$
\text{PA} = \text{frame number} \times P + \text{offset}
$$

The first two lines are division with a remainder. Because $P$ is a power of two, that division is a **bit slice**: the low $k$ bits are the remainder and the high bits are the quotient. With $k = 12$, the low 12 bits are exactly the **low 3 hex digits**, since one hex digit is 4 bits. Joining "frame number followed by offset" in hex is the same as the multiply-and-add.

---

#### Worked Example 1 — Program A reads virtual address `0x00004A3C`

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | Pick offset width | 12 bits = 3 hex digits | $4096 = 2^{12}$, and 1 hex digit = 4 bits |
| 2 | Split `0x0000 4 A3C` | page number `0x00004`, offset `0xA3C` | The top 5 hex digits (20 bits) are the page; the bottom 3 are the offset |
| 3 | Find A's frame for page `0x00004` | `0x0120` | Read the row for program A, page `0x00004` |
| 4 | Join frame and offset | PA = `0x0120` then `A3C` = **`0x0120A3C`** | The frame replaces the page number; the offset rides along unchanged |

**Check with division.** `0x4A3C` = $4 \times 4096 + 2620 = 19004$. And $19004 \div 4096 = 4$ remainder $2620$, and `0xA3C` $= 10\cdot256 + 3\cdot16 + 12 = 2620$ ✓. Physical: $\text{0x0120} = 288$, so $288 \times 4096 + 2620 = 1{,}182{,}268$, which is `0x0120A3C` ✓.

---

#### Worked Example 2 — Where do neighboring array elements land?

Program A has an array of 4-byte ints starting at virtual `0x00004FF8`. Element address = base + index × size (established), so:

| Element | Virtual address | Page `|` offset | Frame (from A's list) | Physical address |
| --- | --- | --- | --- | --- |
| `a[0]` | `0x00004FF8` | `0x00004` | `FF8` | `0x0120` | `0x0120FF8` |
| `a[1]` | `0x00004FFC` | `0x00004` | `FFC` | `0x0120` | `0x0120FFC` |
| `a[2]` | `0x00005000` | `0x00005` | `000` | `0x00F3` | `0x00F3000` |
| `a[3]` | `0x00005004` | `0x00005` | `004` | `0x00F3` | `0x00F3004` |

**Reading the result.** Inside one page, neighbors stay neighbors: `a[0]` and `a[1]` are 4 bytes apart both virtually and physically, because the offset is untouched. But `a[1]` and `a[2]` are 4 bytes apart *virtually* and nowhere near each other *physically*. The sheet boundary at `0x5000` is where the frame can change, and here `a[2]` even has a lower physical address than `a[1]`.

---

#### Faded Example 1 — Program B reads `0x00005B10`

Steps 1–3 are done for you:

1. Offset is the low 3 hex digits.
2. Split: page `0x00005`, offset `0xB10`.
3. B's frame for page `0x00005` is `0x02C1` (from the list).

> [!question]  
> Do step 4: write the physical address, and say what happens to the offset digits.

> [!check]- Answer & Why  
> PA = `0x02C1B10`. The frame number `0x02C1` replaces the page number, and the offset digits `B10` are copied across as they are. This is the same join as in Example 1; only the program and page changed.

#### Faded Example 2 — Program A reads `0x0001B2E8`

Only the outline is given: split → find frame → join.

> [!question]  
> Carry out all three steps. Use A's rows in the assignment list.

> [!check]- Answer & Why  
> Split `0x0001B2E8`: top 5 digits `0x0001B` = page number, low 3 digits `0x2E8` = offset. A's frame for page `0x0001B` is `0x0A55`. Join: **`0x0A552E8`**. The `2` in `2E8` belongs to the offset (it is digit 3 from the right), not to the page number, which is why we count digits from the right.

---

### First-Principles Mechanism & Misconceptions

#### Why the offset must survive untouched

A page and a frame are the **same size** (4096 bytes), and the OS moves a page into a frame *whole*. The byte at position $j$ inside the page is therefore at position $j$ inside the frame. Nothing about where the frame sits changes how far the byte is from the start of its own chunk, so the offset needs no conversion.

Related facts that follow from this:

- **Slicing works because $4096 = 2^{12}$.** Division and remainder by a power of two is just "high bits and low bits" (the same trick as the cache's block offset).
- **Aligned words never straddle a page.** A 4-byte aligned address is a multiple of 4, and 4096 is a multiple of 4, so an aligned word lies entirely inside one page and therefore entirely inside one frame.
- **Assignments are made per page, not per byte.** There are $2^{32}$ virtual bytes but only $2^{32}/2^{12} = 2^{20} = 1{,}048{,}576$ pages. Keeping one assignment per page is about four thousand times less bookkeeping than one per byte. RAM has $2^{28}/2^{12} = 2^{16} = 65{,}536$ frames, so a frame number needs 16 bits.
- **Different programs can use the same virtual address** because the OS assigns each program's pages to different frames. Two programs can also have their pages land in frames in any order, which is why adjacent pages need not be adjacent frames.

#### Misconception 1 — "A pointer value is a physical RAM location"

> [!question]  
> **Predict.** A student says: "`printf` showed `0x00004000`, so the data is at byte number `0x4000` of the RAM chips." Use what you know about programs A and B to test the claim. What goes wrong?

> [!check]- Answer & Why  
> **Refute.** In the entry experiment, two programs printed the same number yet kept different values. They cannot both be at physical byte `0x4000`.  
> **Repair.** Any address a program can see or print (a pointer, a register holding an address, the effective address from base + offset) is a **virtual address**. Only the converted result, physical address, is placed on the RAM's address wires. The program never sees the physical address. Real operating systems often randomize where things are placed, but whatever number a program prints, it is virtual.

#### Misconception 2 — "Translation changes the whole address, offset included"

> [!question]  
> **Predict.** An int sits at virtual `0x00004A3C..0x00004A3F` in program A (page 4, frame `0x0120`). A student claims translation remaps the *entire* number, so the four bytes could end up scattered anywhere in the frame or beyond. Using the rule "aligned words stay inside one frame," what goes wrong with that claim?

> [!check]- Answer & Why  
> **Refute.** If the offset could be scrambled, the four bytes of one int could land in four unrelated places, and a single 4-byte load would need up to four separate RAM accesses. Hardware is built on the assumption that adjacent bytes within a page are adjacent in RAM.  
> **Repair.** Only the upper field (page number → frame number) is replaced. The offset is copied. The four bytes map to `0x0120A3C`, `0x0120A3D`, `0x0120A3E`, `0x0120A3F`, consecutive, as expected.

#### Boundary conditions

- **One page size (4 KiB) is assumed here.** Real hardware supports other sizes; larger pages use more offset bits and fewer page-number bits (see the contrasting cases below).
- **The offset-unchanged rule requires equal page and frame sizes.** That is a design choice, not a law of nature.
- **Frame-number width depends on RAM size.** Our 16 bits come from 256 MiB; a machine with more RAM has more frame bits.
- **Machines with no translation exist.** On a small microcontroller, pointers really are physical.
- **Out of scope:** how the hardware stores and finds the assignments, and what happens when something goes wrong. That begins in the next unit.

---

### Contrasting Cases

| # | Case | Page size | Virtual address | Split (page | offset) | Frame | Physical address | What it teaches |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Program A | 4 KiB | `0x00004A3C` | `0x00004` | `0xA3C` | `0x0120` | `0x0120A3C` | The baseline: replace top, copy bottom |
| 2 | Program B, **same** address | 4 KiB | `0x00004A3C` | `0x00004` | `0xA3C` | `0x0377` | `0x0377A3C` | Same virtual address, different frame: different physical byte |
| 3 | Program A, next page | 4 KiB | `0x00005000` | `0x00005` | `0x000` | `0x00F3` | `0x00F3000` | Offset 0 is still copied; crossing a page boundary changes the frame |
| 4 | Same bits, larger pages | 64 KiB | `0x00014A3C` | `0x0001` | `0x4A3C` | (say) `0x0A7` | `0x0A74A3C` | The split point moves with page size |

**Case 4, step by step.** 64 KiB $= 2^{16}$ bytes, so the offset is the low 16 bits = 4 hex digits. The same digits `00014A3C` that split as `00014 | A3C` under 4 KiB pages now split as `0001 | 4A3C`. The digit `4` moves from the page number into the offset. The frame field is then $28 - 16 = 12$ bits (3 hex digits). The frame `0x0A7` is an invented example value.

**Non-examples (these are *not* translation as defined here):**

| Situation | Why it does not fit |
| --- | --- |
| A small microcontroller with no translation: pointer `0x4000` *is* RAM byte `0x4000` | Here the misconception is actually true; there is no conversion step, so the virtual/physical distinction does not exist |
| A student computes PA by *adding*: `0x0120 + 0x4A3C = 0x4B5C` | Adding mixes frame bits into the offset's bit positions. The correct operation is *joining* (frame × 4096 + offset), which keeps the offset digits `A3C` intact |

---

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** With 4 KiB pages, which bits of a virtual address form the offset, why that many, and what does translation do to it?

> [!check]- Answer & Why  
> The low 12 bits (the low 3 hex digits). A page holds $4096 = 2^{12}$ bytes, so naming a byte within a page takes 12 bits. Translation copies the offset unchanged. Frames and pages are the same size, so a byte's position within its chunk is the same before and after the chunk is placed. Only the upper bits (page number → frame number) are replaced.

> [!question]  
> **Discrimination.** Virtual address `0x00002ABC` in program A is translated with 4 KiB pages to a physical address. Which of these physical addresses is possible? (a) `0x0150ABC` (b) `0x0150ABD` (c) `0x07FFABC` (d) `0x0150C2A`

> [!check]- Answer & Why  
> **(a) and (c).** The offset of `0x00002ABC` is `ABC`, so the physical address must end in `ABC`; the frame (`0x0150` or `0x07FF`) can be any frame the OS chose. (b) changes the offset to `ABD`. (d) ends in `C2A`, which is the offset digits scrambled. Both break the "offset is copied" rule.

> [!question]  
> **Novel transfer.** A tiny machine has 16-bit virtual addresses and **1 KiB pages**. Program X reads virtual address `0xA7F3`, and the OS has assigned X's page 41 to frame `0x1C`. (1) How many offset bits are there, and how many page-number bits? (2) Find the page number and offset. (3) Find the physical address. (Hint: 1 KiB is not a multiple of a hex digit's 16 values, so you may want binary or division with remainder.)

> [!check]- Answer & Why  
> (1) $1\ \text{KiB} = 2^{10}$, so the offset is 10 bits. The page number is the remaining $16 - 10 = 6$ bits (64 pages).  
> (2) In binary, `0xA7F3` = `1010 0111 1111 0011`. Low 10 bits: `11 1111 0011` = `0x3F3` = 1011. Top 6 bits: `101001` = 41. Check by division: $42995 \div 1024 = 41$ remainder $1011$ ✓.  
> (3) PA = frame × 1024 + offset = $28 \times 1024 + 1011 = 29683 = $ `0x73F3`. In hex, `0x1C` shifted left 10 bits is `0x7000`, and adding `0x3F3` gives `0x73F3` ✓.  
> Note that the split does not fall on a hex-digit boundary here, so reading digits is not enough. The rule (divide by $2^k$, keep remainder) still works.

> [!question]  
> **Spiral link (powers of two and bit fields).** (1) For a 32-bit virtual address with 4 KiB pages, how many pages are there, and how do you get that from the bit fields? (2) In the cache unit, a 64-byte block's address was split into block number and a 6-bit offset by the same rule. State one thing that is the same and one thing that is different between that split and this page split.

> [!check]- Answer & Why  
> (1) The page number is 20 bits, so there are $2^{20} = 1{,}048{,}576$ pages. Equivalently, $2^{32}/2^{12} = 2^{20}$.  
> (2) **Same:** both cut an address into a high field and a low field, and the low field is the position within a chunk whose size is a power of two (offset = address mod chunk size). **Different:** in the cache, the high field is compared against stored tags to decide hit or miss, and the address stays the same number. In translation, the high field is *replaced* by a frame number, and the result is a different address that goes to RAM.

---

### Retention Anchors

- **Primitives**
  - **Virtual address:** the number a program computes and prints.
  - **Physical address:** the number that reaches the RAM chips.
  - **Page / frame:** equal-sized chunks (4 KiB here), virtual and physical respectively.
  - **Page number + offset:** the high and low fields of a virtual address.
- **Causal edges**
  - Page size $= 2^{12}$ ⇒ the offset is the low 12 bits (3 hex digits) and the page number is the rest.
  - Page and frame are the same size and moved whole ⇒ the offset is copied unchanged.
  - Per-program frame assignments ⇒ the same virtual address can be different physical bytes.
  - Frames can be anywhere ⇒ neighboring pages need not be neighboring frames, but neighbors inside one page stay neighbors.
- **The rule:** PA = frame number × page size + offset (in hex: frame digits followed by offset digits).
- **Refuted misconceptions**
  - A printed pointer is *not* a physical RAM location; it is virtual.
  - Translation does *not* change the offset; only the page number is replaced by a frame number.
- **Boundary:** page size moves the split (64 KiB pages: 16-bit offset); some small machines have no translation at all.
- **Left open for next unit:** how the hardware finds the assigned frame for a page, quickly and safely.
