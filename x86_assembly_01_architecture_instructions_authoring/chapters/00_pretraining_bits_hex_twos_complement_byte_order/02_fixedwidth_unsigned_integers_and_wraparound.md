## Fixed-Width Unsigned Integers and Wraparound

### Advance Organizer

**Refresher (ch00.it01):** a hex digit is shorthand for exactly 4 bits, so two hex digits describe one 8-bit byte. `0xFF`, `0FFh`, and `0b11111111` all spell the same value, 255.

In unit 1 you learned to *write* numbers in binary and hex. This unit adds the one physical fact that every later unit depends on: **an x86 CPU never stores "a number." It stores a number of a fixed width.** Each value lives in a box with a fixed count of bit cells (8, 16, 32, or 64). When a result needs more cells than the box has, the extra bits are not stored.

That leads to the problem this unit solves. Suppose you are hand-tracing a routine and see a 1-byte counter at `0xFF` get incremented. You need to predict exactly what the box holds afterward. That prediction runs through all your later work: loop counters, checksums, size calculations, and later the integer bugs you will study in lab binaries.

```mermaid
flowchart LR
  A["it01: bits, nibbles, hex<br/>(how to WRITE values)"] --> B["it02: fixed widths + wraparound<br/>(what a box can HOLD)"]
  B --> C["it03: signed reading of<br/>the same bit patterns"]
  B --> D["Later: status bits that report<br/>a wrap; registers; instructions"]
```

---

> [!question] Entry Prediction  
> An 8-bit storage box holds `0xFF` (255). The CPU adds `0x01` to it and writes the result back into the same 8-bit box. What does the box hold now? Commit to one answer before you continue:  
> (a) `0x100` (b) `0x00` (c) the CPU raises an error and stops (d) `0xFF`, because the box stays at its maximum

> [!check]- Answer & Why  
> **(b) `0x00`.** The exact sum, 256, is `1 0000 0000` in binary, which needs 9 bits. The box has 8 cells, so only the low 8 bits (`0000 0000`) are stored, and the 9th bit falls off.
>
> - **(a)** is impossible because a 9-bit value cannot sit in 8 cells.
> - **(c)** is wrong because x86 addition does not raise an error when a result wraps.
> - **(d)** describes *saturating* arithmetic, which is a different, special-purpose behavior covered in Contrasting Cases below. Ordinary integer arithmetic does not saturate.
>
> If you picked (a), (c), or (d), keep that choice in mind. Both of this unit's misconception refutations address it directly.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: the odometer

Picture a car odometer with exactly **3 decimal wheels**. It reads `999`. You drive one more kilometer.

- The rightmost wheel rolls from 9 to 0 and pushes a carry left.
- The middle wheel rolls from 9 to 0 and pushes a carry left.
- The left wheel rolls from 9 to 0 and pushes a carry left, but **there is no fourth wheel** to receive it.

The odometer reads `000`. Nothing broke and no alarm sounded. The carry simply had nowhere to go. A 3-wheel odometer can only show values $0$ to $999$, so it effectively keeps every result **modulo 1000** (the remainder after removing all whole thousands).

A CPU box works the same way, except each wheel is a **bit** with 2 positions instead of 10. An 8-bit box therefore has $2^8 = 256$ positions, from `0x00` to `0xFF`.

#### Stage 2 — Representational: the four x86 widths

x86 names its standard widths as follows. *Unsigned* means every bit pattern is read as a non-negative quantity; this is the only reading used in this unit.

| x86 name | Bits | Hex digits | Unsigned range (decimal) | Unsigned range (hex) | Wraps modulo |
| --- | --- | --- | --- | --- | --- |
| **byte** | 8 | 2 | 0 … 255 | `0x00` … `0xFF` | $2^8 = 256$ |
| **word** | 16 | 4 | 0 … 65,535 | `0x0000` … `0xFFFF` | $2^{16} = 65{,}536$ |
| **dword** (double word) | 32 | 8 | 0 … 4,294,967,295 | `0x0000_0000` … `0xFFFF_FFFF` | $2^{32}$ |
| **qword** (quad word) | 64 | 16 | 0 … 18,446,744,073,709,551,615 | `0x0000_0000_0000_0000` … `0xFFFF_FFFF_FFFF_FFFF` | $2^{64}$ |

Three regularities make this table easy to rebuild from memory:

1. **The maximum is always $2^n - 1$.** In hex, that is all `F`s.
2. **The hex digit count is $n/4$**, because each hex digit is 4 bits (from it01).
3. **Why "word" means 16 bits:** Intel's 8086 (1978) was a 16-bit processor, so its natural unit, the *word*, was 16 bits. When the family grew to 32 and then 64 bits, Intel kept the old name and doubled it. This makes x86 different from architectures such as ARM, where "word" means 32 bits.

NASM accepts underscores inside numbers (`0xFFFF_FFFF`), which makes long values easier to read.

**Tool-spelling lens.** The same four widths appear under different names in different tools:

| Width | NASM size keyword | NASM data directive | AT&T/GAS instruction suffix | GAS data directive | Windows API type |
| --- | --- | --- | --- | --- | --- |
| 8 | `byte` | `db` | `b` | `.byte` | `BYTE` |
| 16 | `word` | `dw` | `w` | `.word` / `.short` | `WORD` |
| 32 | `dword` | `dd` | **`l`** ("long") | `.long` | `DWORD` |
| 64 | `qword` | `dq` | `q` | `.quad` | `DWORD64` |

The trap here is AT&T's `l`. It means **32 bits**, not 64. When you see a GAS mnemonic ending in `l` (such as `addl`), read it as Intel's `dword`.

#### The ring picture

Fixed-width values behave like positions on a ring rather than points on an endless number line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 460" role="img" aria-label="8-bit wraparound ring (svg_diagram)">  
<title>8-bit wraparound ring (svg_diagram)</title>  
<circle cx="230" cy="230" r="160" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="230" cy="70" r="5" fill="currentColor" />  
<circle cx="188.6" cy="75.5" r="5" fill="currentColor" />  
<path d="M 190 70 Q 207 48 226 64" fill="none" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<text x="240" y="38" font-size="15" font-family="monospace" fill="currentColor" text-anchor="middle">0x00</text>  
<text x="168" y="48" font-size="15" font-family="monospace" fill="currentColor" text-anchor="middle">0xFF</text>  
<text x="368" y="92" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0x20</text>  
<text x="420" y="235" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0x40</text>  
<text x="368" y="378" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0x60</text>  
<text x="230" y="425" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0x80</text>  
<text x="92" y="378" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0xA0</text>  
<text x="40" y="235" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0xC0</text>  
<text x="92" y="92" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0xE0</text>  
<text x="230" y="200" font-size="15" fill="currentColor" text-anchor="middle">8-bit ring: 256 positions</text>  
<text x="230" y="225" font-size="14" fill="currentColor" text-anchor="middle">clockwise step = +1</text>  
<text x="230" y="250" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0xFF + 1 → 0x00</text>  
<text x="230" y="275" font-size="14" font-family="monospace" fill="currentColor" text-anchor="middle">0x00 − 1 → 0xFF</text>  
</svg>

On the ring, `0xFF` and `0x00` are **neighbors**. Adding moves clockwise, subtracting moves counter-clockwise, and multiplying moves clockwise by large jumps. Every move lands on one of the 256 positions, because the ring has no "outside."

#### Stage 3 — Abstract: the invariant rule

For any unsigned add, subtract, or multiply whose result is stored in an $n$-bit destination:

$$
\text{stored} = (\text{exact mathematical result}) \bmod 2^n
$$

In practice, the rule breaks down by operation:

- **Add.** The exact sum of two $n$-bit values is at most $2(2^n - 1) < 2^{n+1}$, so it needs at most $n+1$ bits. The **carry-out** is the single bit at position $n$, which is 0 or 1, and it is **discarded from the stored value**:

  $$
  \text{carry-out} = \left\lfloor \frac{a+b}{2^n} \right\rfloor \in \{0, 1\}
  $$
- **Subtract.** If $a \ge b$, the stored value is just $a - b$. If $a < b$, the box effectively borrows an imaginary 1 from just past its top, so the stored value is $a - b + 2^n$.
- **Multiply.** The exact product can need up to $2n$ bits. The stored value is the **low $n$ bits**, and the **entire upper part** $\lfloor ab / 2^n \rfloor$ is discarded. That upper part can be much larger than 1.
- **Hex shortcut** (a spiral link to it01). Taking a value mod $2^n$ means keeping its last $n/4$ hex digits:

| Width | Keep the last… |
| --- | --- |
| byte | 2 hex digits |
| word | 4 hex digits |
| dword | 8 hex digits |
| qword | 16 hex digits |

#### Worked Examples (complete, with causal rationale)

**WE1 — byte: `0xFF + 0x01`, traced bit by bit.**

| Bit position | 8 (no cell) | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| carry in | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | – |
| a = `0xFF` |  | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| b = `0x01` |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| exact sum | **1** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Here is the causal chain:

1. Bit 0 computes 1+1 = 2, which is binary `10`. It writes 0 and carries 1.
2. Every higher bit computes 1 + 0 + carry 1 = `10`, so each writes 0 and carries 1.
3. The carry leaves bit 7 heading for bit 8, but the box has no cell at position 8.

**Result:** stored `0x00`, carry-out 1 (discarded).

**WE2 — word: `0xFFF0 + 0x0025`, traced hex digit by hex digit (right to left).**

1. $0 + 5 = 5$. Write 5, no carry.
2. $\text{F} + 2 = 15 + 2 = 17 = 0x11$. Write 1, carry 1.
3. $\text{F} + 0 + 1 = 16 = 0x10$. Write 0, carry 1.
4. $\text{F} + 0 + 1 = 0x10$. Write 0, carry 1. This carry exits past the 4th digit.

The exact sum is `0x1_0015`. Keeping the last 4 hex digits gives **`0x0015`**, with carry-out 1.

Decimal cross-check: $65{,}520 + 37 = 65{,}557$, and $65{,}557 - 65{,}536 = 21 =$ `0x15`. ✓

**WE3 — byte: `0x05 − 0x07`.** The exact result is $5 - 7 = -2$, which is not in the range 0…255. The box borrows from past its top: $5 - 7 + 256 = 254 =$ **`0xFE`**.

Ring check: start at `0x05` and step counter-clockwise 7 times:  
`04, 03, 02, 01, 00, FF, FE`.  
The 6th step crossed the seam between `00` and `FF`.

**WE4 — byte: `0x14 × 0x10`.** Multiplying by `0x10` in hex appends a 0 digit, just as ×10 does in decimal. The exact product is `0x140`, which is 3 hex digits. Keeping 2 gives **`0x40`**, and the upper part `0x1` is discarded.

Decimal cross-check: $20 \times 16 = 320$, and $320 - 256 = 64 =$ `0x40`. ✓

**WE5 — qword: `0xFFFF_FFFF_FFFF_FFFF + 0x2`.** The exact sum is $2^{64} + 1$ = `0x1_0000_0000_0000_0001`, which is 17 hex digits. Keeping 16 gives **`0x0000_0000_0000_0001`**, with carry-out 1. The rule is identical at every width; only the modulus changes.

---

#### Faded Examples

> [!question] Faded 1 (one step left to you) — word: `0xABCD + 0x6000`
>
> - Digits 0–2 (right to left): D+0 = D, C+0 = C, B+0 = B, with no carries.
> - Digit 3: A + 6 = ?
> - **Your job:** finish digit 3, then state the stored word and the carry-out.

> [!check]- Answer & Why  
> A + 6 = 10 + 6 = 16 = `0x10`. Write 0 and carry 1 out of the 4th digit.
>
> - Exact sum: `0x1_0BCD`.
> - Stored word: **`0x0BCD`**.
> - Carry-out: 1.
>
> The wrap was caused entirely by the top digit, and the lower three digits passed through unchanged. That is why "keep the last 4 hex digits" works: digits never get pushed rightward, only carries go leftward.

> [!question] Faded 2 (two steps left) — word: `0x0010 − 0x0020`
>
> - Step 1: Is $a \ge b$? If not, which correction applies?
> - Step 2: Compute the stored word.

> [!check]- Answer & Why
>
> - **Step 1:** $16 < 32$, so the box borrows past its top. Add $2^{16} = 65{,}536$ (`0x1_0000`).
> - **Step 2:** `0x1_0000` + `0x0010` − `0x0020` = `0x1_0000` − `0x0010` = **`0xFFF0`**. In decimal, $65{,}536 - 16 = 65{,}520$.
>
> Notice that the stored value sits 16 steps counter-clockwise from 0 on the 16-bit ring, which is exactly how far "below zero" the exact answer was.

> [!question] Faded 3 (mostly yours) — dword: `0x0012_3456 × 0x0000_1000`  
> Predict the exact product, the stored dword, and the discarded upper part.

> [!check]- Answer & Why  
> Multiplying by `0x1000` appends three hex zeros, just as ×1000 does in decimal.
>
> - Exact product: `0x1_2345_6000`, which is 9 hex digits.
> - Stored dword (last 8 digits): **`0x2345_6000`**.
> - Discarded upper part: **`0x1`**.
>
> For multiplication, always count the digits of the exact product first. An $n$-bit × $n$-bit product can need up to $2n$ bits, so the discarded part is "everything above bit $n-1$," not just one carry bit.

---

### First-Principles Mechanism & Misconceptions

#### Why wraparound happens (the causal "why")

An $n$-bit destination is a physical structure with exactly $n$ storage cells, each holding one bit. The adder circuit computes bit positions $0$ through $n-1$ and produces a carry out of position $n-1$. **No wire connects that carry to a cell in the destination, because no such cell exists.**

So wraparound is not a rule the CPU decides to apply. It is what happens when a fixed number of cells receives a result.

The carry-out is dropped *from the stored value*. x86 does keep a separate one-bit note that a carry happened; reading that note is a later unit's job. Nothing about the destination itself changes.

```mermaid
flowchart LR
  A["Operands a, b<br/>(each n bits)"] --> B["Exact result<br/>add: up to n+1 bits<br/>multiply: up to 2n bits"]
  B --> C{"Split at bit n"}
  C -->|"bits 0 .. n-1"| D["Stored result<br/>= exact mod 2^n"]
  C -->|"bit n and above"| E["Discarded from destination<br/>(add: the single carry-out bit)<br/>(mul: the whole upper part)"]
  D --> F["Execution simply continues<br/>(no error, no stop)"]
```

#### Boundary conditions

| Condition | What happens |
| --- | --- |
| Exact result fits (≤ $2^n - 1$, ≥ 0) | Stored value equals the exact value. "Mod $2^n$" changes nothing. |
| Add overshoots | Wraps **at most once**, since carry-out ∈ {0, 1}. |
| Subtract goes below 0 | Wraps upward by exactly $2^n$. |
| Multiply overshoots | The discarded upper part can be anything from 1 up to $2^n - 2$. |
| Several steps, each wrapping | **Wrapping after every step or only at the end gives the same stored value** for chains of add/subtract/multiply. This is why you can reduce intermediates as you trace. |
| Division by zero | **Not a wrap.** Integer division by zero (or a quotient too large for its destination) *does* raise a CPU exception (#DE, divide error). Wraparound never does. |
| x86 multiply forms | **[Preview]** Some x86 multiply instructions deliberately keep the **full** double-width product, split across two destinations. Others keep only the low $n$ bits. This unit's rule predicts the low half in every case; later units show which form keeps the upper half. |

#### Misconception 1: "An 8-bit `0xFF + 1` becomes `0x100` — values grow past their width"

- **Predict.** Many learners picture the box like a math whiteboard that grows to fit any number. Under that picture, `0xFF + 1` gives `0x100` (256) still stored in the byte.
- **Refute.** `0x100` is `1_0000_0000` in binary, which needs 9 bits. A byte has 8 cells. Writing 256 into it is not "hard"; it is impossible, in the same way that a 3-wheel odometer cannot display 1000. The hex shortcut shows the same thing: `0x100` has 3 hex digits, a byte holds 2, and the last two are `00`.
- **Repair.** **Width belongs to the box, not to the number.** Before predicting any result, ask: *how wide is the destination?* Then compute the exact result and keep only the low $n$ bits. The box never stretches.

#### Misconception 2: "Wraparound raises an error or exception automatically"

- **Predict.** It seems reasonable that hardware would stop a program when arithmetic "goes wrong," the way a calculator shows `E`.
- **Refute.** x86 integer add, subtract, and multiply contain **no** exception for a wrapped result. The instruction finishes, writes the low $n$ bits, and the next instruction runs. From the CPU's point of view, nothing went wrong: modulo-$2^n$ arithmetic is the defined behavior. C even specifies that unsigned arithmetic wraps modulo $2^n$. The only integer arithmetic that faults is division (see Boundary conditions above). Languages that *do* stop on overflow, such as Rust in debug builds, achieve this by **inserting extra checking code**. That check is software, not hardware.
- **Repair.** **Silence is the default. Detection is opt-in.** If correctness depends on knowing that a wrap happened, the program must explicitly check the CPU's status note (a later unit). A routine that never checks will carry a wrapped value forward quietly. That is exactly why size-calculation wraps are a classic bug class you will analyze in later lab binaries.

#### x86-32 vs x86-64 contrast

|  | x86-32 (IA-32) | x86-64 |
| --- | --- | --- |
| Widest single native integer add/subtract | dword (32 bits) → wraps mod $2^{32}$ | qword (64 bits) → wraps mod $2^{64}$ |
| Can a program hold qword values? | Yes (`dq` data exists). | Yes, natively. |
| How qword arithmetic is done | As **two dword steps**. The low half's carry-out is deliberately *forwarded* into the high half instead of being lost. | One step. |

The IA-32 qword technique is a **[Preview]** of a later unit. It shows that "discarded" means discarded *from that one destination*; a careful program can capture the carry and reuse it.

#### Windows vs Linux contrast

The wraparound rule is a hardware property, so it is identical on Windows and Linux. What differs is **C type names**, which matter when you read prototypes or cast values in gdb:

- **Linux x86-64 (LP64 model):** `long` is 64 bits.
- **Windows x64 (LLP64 model):** `long` is 32 bits.
- **Portable choices:** `unsigned long long` (or Windows `DWORD64`) for a qword, and `unsigned int` (or `DWORD`) for a dword.

---

### Contrasting Cases

| Case | Width | Exact result | Stored result | Discarded | Lesson |
| --- | --- | --- | --- | --- | --- |
| A. `0x7F + 0x7F` | byte | `0xFE` (254) | `0xFE` | nothing | Fits → no wrap. The rule is harmless when results fit. |
| B. `0x8000 + 0x8000` | word | `0x1_0000` | `0x0000` | carry-out 1 | Two "half-full" values wrap to exactly zero. |
| C. `0x0000_0003 − 0x0000_0004` | dword | −1 | `0xFFFF_FFFF` | borrowed $2^{32}$ | Going 1 below zero lands on the **maximum**. |
| D. `0x0001_0000 × 0x0001_0000` | dword | `0x1_0000_0000` = $2^{32}$ | `0x0000_0000` | upper part `0x1` | Two modest values can multiply to exactly zero. |
| **Non-example:** SSE2 `PADDUSB` on bytes `0xFF + 0x01` | byte lanes | 256 | **`0xFF`** | — | **Saturating** add: clamps at the max instead of wrapping. It is a special-purpose instruction, not ordinary integer arithmetic. **[Preview]** of the SSE2 unit. |

Cases A–D all follow `stored = exact mod 2^n`. The non-example breaks that rule on purpose, which is exactly why entry-prediction answer (d) was wrong for *ordinary* integer arithmetic.

#### Run the cases (gdb as a calculator)

No program is needed here. gdb can evaluate C-style expressions directly. A **cast** such as `(unsigned char)` means "store this into a box of that width," and `p/x` means "print in hex."

```bash
gdb -q -batch \
  -ex 'p/x (unsigned char)(0xFF + 1)' \
  -ex 'p/x (unsigned short)(0xFFF0 + 0x25)' \
  -ex 'p/x (unsigned char)(0x05 - 0x07)' \
  -ex 'p/x (unsigned char)(0x14 * 0x10)' \
  -ex 'p/x (unsigned short)(0x8000 + 0x8000)' \
  -ex 'p/x (unsigned int)3 - (unsigned int)4' \
  -ex 'p/x (unsigned int)0x10000 * (unsigned int)0x10000' \
  -ex 'p/x (unsigned long long)0xFFFFFFFFFFFFFFFF + 2'
```

Reading the output:

- gdb labels each result `$1`, `$2`, …. These are just history numbers.
- The value after `=` is what to compare against your hand predictions from WE1–WE5 and Cases B–D. Your terminal is the source of truth; if a value disagrees, re-check the width you chose.
- Use `p/u` instead of `p/x` to see decimal, and `p/t` to see binary.

**Why the byte and word lines cast the whole expression:** C (and gdb's C evaluator) first widens small types to at least 32 bits before doing arithmetic. Casting only the operands would compute in 32 bits and never wrap at 8 or 16. Casting the *result* puts it into the narrow box, which is exactly what an 8-bit or 16-bit destination does.

---

### Exit Check (Unassisted Production)

> [!question] 1 — Mechanism recall  
> Without using the word "rule," explain *physically* why an 8-bit `0xFF + 0x01` stores `0x00`. Then state where the 9th bit goes and whether execution stops.

> [!check]- Answer & Why  
> The destination has exactly 8 bit cells. Every bit position computes 1+1 or 1+0+carry, writes 0, and passes a carry left. The final carry leaves bit 7 heading for a 9th cell that does not exist, so it is **not stored** in the destination. (x86 does note that a carry happened, in a separate status bit covered in a later unit.)
>
> Execution continues normally; there is no error or exception. The cause is the finite cell count, not a policy decision.

> [!question] 2 — Discrimination  
> For each case, decide **wraps / does not wrap**, and give the stored value:  
> (a) byte `0x80 + 0x7F`  
> (b) word `0xFFFF + 0x0000`  
> (c) byte `0x10 × 0x10`  
> (d) dword `0x0000_0000 − 0x0000_0001`  
> (e) qword `0x0000_0001_0000_0000 × 0x0000_0001_0000_0000`

> [!check]- Answer & Why
>
> - **(a)** `0xFF`, **no wrap.** 128 + 127 = 255, which is exactly the maximum. Hitting the max is not exceeding it.
> - **(b)** `0xFFFF`, **no wrap.** Adding 0 never moves you on the ring.
> - **(c)** `0x00`, **wraps.** The exact product is `0x100`; the last 2 hex digits are `00`, and upper part `0x1` is discarded.
> - **(d)** `0xFFFF_FFFF`, **wraps** (borrow). $0 - 1 + 2^{32} = 2^{32} - 1$.
> - **(e)** `0x0000_0000_0000_0000`, **wraps.** $2^{32} \times 2^{32} = 2^{64}$, which is 1 followed by 16 hex zeros; the last 16 digits are all 0.
>
> The discriminating skill is to compute the exact result first, then compare its size against $2^n - 1$.

> [!question] 3 — Novel transfer (systems specification)  
> A system keeps a **dword** counter of milliseconds since boot, starting at 0 and adding 1 every millisecond.  
> (a) After how many days does it first wrap back to 0?  
> (b) If the counter were a **qword** counting **nanoseconds**, roughly how many years until it wraps?

> [!check]- Answer & Why  
> **(a)** The wrap happens on the $2^{32}$-th increment. $2^{32}$ ms = 4,294,967.296 s, and dividing by 86,400 s/day gives **≈ 49.7 days**. This is not hypothetical: Windows 95 and 98 had a well-documented hang after about 49.7 days of uptime, caused by exactly this kind of 32-bit millisecond counter wrapping.
>
> **(b)** $2^{64}$ ns ≈ $1.845 \times 10^{19}$ ns ≈ $1.845 \times 10^{10}$ s. Dividing by ≈ 31.56 million seconds per year gives **≈ 585 years**.
>
> Widening the box from 32 to 64 bits does not remove wraparound. It moves the wrap far enough away to be irrelevant for this use. Choosing a width is choosing a modulus.

> [!question] 4 — Novel transfer (trace, two steps)  
> An 8-bit routine computes `t = 0xC8 + 0x64`, then `t = t − 0x32`, storing into the byte each time. Give the stored value after each step. Then check your final answer by computing the exact $(200 + 100 - 50)$ and reducing mod 256 only once.

> [!check]- Answer & Why
>
> - **Step 1:** 200 + 100 = 300 → $300 - 256 = 44$ = `0x2C` (wrapped, carry-out 1).
> - **Step 2:** 44 − 50 = −6 → $-6 + 256 = 250$ = `0xFA` (wrapped, borrow).
> - **Single reduction:** 200 + 100 − 50 = 250, which fits, giving `0xFA`.
>
> Both paths agree. This demonstrates the invariant that wrapping at every step or once at the end yields the same stored value for add/subtract/multiply chains. Two wraps in opposite directions can cancel out.

> [!question] 5 — Spiral link to ch00.it01  
> (a) Why does "keep the last 2 hex digits" correctly compute a value mod 256?  
> (b) A learner types `FFFFh` in NASM to mean the word maximum. Why does that fail, and what are two correct spellings?

> [!check]- Answer & Why  
> **(a)** Each hex digit encodes exactly 4 bits (it01), so 2 hex digits = 8 bits = one byte. Every digit further left has a place value that is a multiple of $16^2 = 256$, so dropping those digits removes only whole multiples of 256. That is precisely what "mod 256" removes.
>
> **(b)** NASM treats a token that starts with a letter as a name (an identifier), not a number. An `h`-suffixed literal must therefore start with a digit. Correct spellings: **`0FFFFh`** or **`0xFFFF`**. The leading `0` adds a digit without changing the value.

---

### Retention Anchors

**Primitives**

- byte / word / dword / qword = 8 / 16 / 32 / 64 bits = 2 / 4 / 8 / 16 hex digits.
- Unsigned range is $0 \ldots 2^n - 1$; the maximum is all `F`s in hex.
- "Word" = 16 bits on x86 because of the 8086's history. AT&T's `l` suffix = 32 bits.

**Causal edges**

- Fixed cell count → no cell for bit $n$ → stored = exact mod $2^n$.
- Add → at most one carry-out bit (0 or 1), discarded from the destination.
- Subtract below 0 → borrow from past the top → stored = exact + $2^n$.
- Multiply → up to $2n$ bits → the whole upper part is discarded.
- Mod $2^n$ = keep the last $n/4$ hex digits.
- Wrap per step or wrap once at the end → same stored value.
- x86-32's native maximum is dword (mod $2^{32}$); x86-64's is qword (mod $2^{64}$).

**Refuted misconceptions**

- ✗ "`0xFF + 1` in a byte becomes `0x100`." ✓ The box never stretches; the byte holds `0x00`.
- ✗ "Wrapping raises an error." ✓ Plain add/subtract/multiply never trap. Only division faults. Detecting a wrap is the program's job.
- ✗ "All x86 arithmetic wraps." ✓ Ordinary integer arithmetic wraps; special saturating instructions (SSE2 `PADDUSB`) clamp instead.
