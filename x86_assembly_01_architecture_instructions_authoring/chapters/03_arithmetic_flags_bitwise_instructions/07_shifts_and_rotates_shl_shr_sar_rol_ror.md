## Shifts and Rotates: SHL, SHR, SAR, ROL, ROR

### Advance Organizer

**Goal of this unit.** By the end you can take any shift or rotate at 8, 16, 32, or 64 bits, with an immediate or `CL` count, and predict the result register, the Carry Flag (CF), and the other flags by hand. You can also say exactly when `SAR` gives a different answer from signed division with `IDIV`, and repair it.

**Two refreshers (one line each):**

- *From ch00.it05:* a **logical** right shift fills the vacated top bits with 0 and an **arithmetic** right shift fills them with copies of the sign bit. A left shift by $k$ multiplies by $2^k$, keeping the result mod $2^n$.
- *From ch03.it05:* `IDIV` divides `EDX:EAX` (or `RDX:RAX`) after `CDQ`/`CQO` sign-extends, and its quotient **rounds toward zero** (truncates).

**New vocabulary, defined before use:**

| Term | Meaning |
| --- | --- |
| **count** | How many bit positions to move. It is given as an 8-bit immediate (`shl eax, 4`) or in the `CL` register (`shl eax, cl`). No other register can hold the count. |
| **fill bit** | The bit that enters the vacated end: 0 for `SHL`/`SHR`, the sign bit for `SAR`, and the bit that just left the other end for `ROL`/`ROR`. |
| **shifted out** | A bit that falls off the end of the register. In a shift it is lost, except that the **last** one lands in CF. |
| **rotate** | A shift where every bit that falls off one end re-enters at the other end, so no bit is lost. |
| **floor / truncate** | Floor rounds down toward $-\infty$ ($\lfloor -3.5 \rfloor = -4$). Truncate rounds toward zero ($-3.5 \to -3$). |

**When this procedure applies.** Use it whenever you see `shl`/`sal`/`shr`/`sar`/`rol`/`ror` in a listing, whenever a compiler has replaced a multiply or divide by a power of two, and whenever you need to extract or pack bit fields. (`SAL` is just another name for `SHL`: same opcode, same behavior.)

> [!question] Entry Prediction  
> `AL = 0xF9`, which is −7 as a signed byte or 249 unsigned. Predict `AL` after each line, each run separately from `AL = 0xF9`:
>
> 1. `shr al, 1`
> 2. `sar al, 1`
> 3. Signed division of −7 by 2 with `IDIV` (quotient only)
>
> Do all three give the "same half of −7"?

> [!check]- Answer & Why
>
> 1. `shr al, 1` gives `0xF9 = 1111 1001`, then `0111 1100 = 0x7C` = **124**. SHR fills with 0, so it treats the byte as unsigned 249 and gives $\lfloor 249/2 \rfloor = 124$. The sign is destroyed.
> 2. `sar al, 1` gives `1111 1100 = 0xFC` = **−4**. SAR copies the sign bit into the top, so the value stays negative. The result is $\lfloor -7/2 \rfloor = \lfloor -3.5 \rfloor = -4$.
> 3. `IDIV` gives **−3**, because it truncates −3.5 toward zero.
>
> So no: three "divide by 2" operations give three different answers. CF = 1 in cases 1 and 2, because the bit shifted out was the original bit 0, which is 1. This unit explains each difference.

---

### Conceptual Why + Worked Example

#### Part 1 — Where each bit goes (concrete picture first)

Picture the register as a row of boxes numbered from bit $n-1$ (the most significant bit, MSB) down to bit 0 (the least significant bit, LSB). Every one of these instructions slides the boxes one position per count step. The instructions differ in only two things: **what enters** the vacated end, and **where the departing bit goes**.

```mermaid
flowchart LR
  subgraph SHL["SHL / SAL — slide toward MSB"]
    direction LR
    a0["0"] -->|enters bit 0| a1["bits n-1 .. 0"]
    a1 -->|bit n-1 leaves| a2["CF (last one kept)"]
  end
  subgraph SHR["SHR — slide toward LSB"]
    direction LR
    b0["0"] -->|enters bit n-1| b1["bits n-1 .. 0"]
    b1 -->|bit 0 leaves| b2["CF (last one kept)"]
  end
  subgraph SAR["SAR — slide toward LSB"]
    direction LR
    c0["copy of old bit n-1 (sign)"] -->|enters bit n-1| c1["bits n-1 .. 0"]
    c1 -->|bit 0 leaves| c2["CF (last one kept)"]
  end
  subgraph ROL["ROL — rotate toward MSB"]
    direction LR
    d1["bits n-1 .. 0"] -->|bit n-1 leaves, re-enters at bit 0| d1
    d1 -->|copy of new bit 0| d2["CF"]
  end
  subgraph ROR["ROR — rotate toward LSB"]
    direction LR
    e1["bits n-1 .. 0"] -->|bit 0 leaves, re-enters at bit n-1| e1
    e1 -->|copy of new bit n-1| e2["CF"]
  end
```

**Why CF holds "the last bit shifted out".** For a count of $k$ the hardware behaves as if it moved one bit $k$ times. Each step overwrites CF with the bit that just fell off. The value left in CF afterward is therefore the bit that fell off on the final step:

- `SHL` by $k$: CF = original bit $n-k$.
- `SHR`/`SAR` by $k$: CF = original bit $k-1$.
- `ROL`/`ROR`: no bit is lost, so CF just copies the bit that most recently wrapped around. That is the **new LSB** after `ROL` and the **new MSB** after `ROR`.

#### Part 2 — Worked example at 8 bits, count 3

Start value: `0x96 = 1001 0110`. Its bits b7..b0 are 1 0 0 1 0 1 1 0. Read as unsigned it is 150; read as signed it is −106. Each row starts again from `0x96`.

| Instruction | Step-by-step bit picture | Result | Unsigned / signed reading | CF (why) |
| --- | --- | --- | --- | --- |
| `shl al, 3` | `1001 0110` → drop top 3 (`100`), append `000` | `1011 0000` = `0xB0` | $150 \cdot 8 = 1200$, and $1200 \bmod 256 = 176$ ✓ | b5 of original = **0** |
| `shr bl, 3` | drop low 3 (`110`), prepend `000` | `0001 0010` = `0x12` | $\lfloor 150/8 \rfloor = 18$ ✓ | b2 = **1** |
| `sar dl, 3` | drop low 3, prepend `111` (copies of b7 = 1) | `1111 0010` = `0xF2` | $\lfloor -106/8 \rfloor = \lfloor -13.25 \rfloor = -14$ ✓ | b2 = **1** |
| `rol r8b, 3` | top 3 (`100`) wrap to the bottom | `1011 0100` = `0xB4` | (not arithmetic) | new LSB = **0** |
| `ror r9b, 3` | low 3 (`110`) wrap to the top | `1101 0010` = `0xD2` | (not arithmetic) | new MSB = **1** |

Look at the `sar` row: `IDIV` of −106 by 8 would give **−13**, but `SAR` gave **−14**. Part 4 explains why.

#### Part 3 — The other flags (rules, then a 1-bit trace)

Each rule below is a direct reading of the Intel SDM behavior.

| Flag | Shifts (`SHL`, `SHR`, `SAR`) | Rotates (`ROL`, `ROR`) |
| --- | --- | --- |
| CF | last bit out | bit that wrapped (new LSB for ROL, new MSB for ROR) |
| SF, ZF, PF | set from the result | **unchanged**, because rotates do not touch them |
| OF | defined **only for count 1**: SHL gives MSB(result) XOR CF; SHR gives MSB(original); SAR gives 0. Undefined for counts above 1. | defined **only for count 1**: ROL gives MSB(result) XOR CF; ROR gives XOR of the top two result bits. Undefined above 1. |
| AF | undefined | unchanged |
| masked count = 0 | **no flags change at all** | **no flags change at all** |

The OF rule for a 1-bit `SHL` has a meaning you can check: OF = 1 exactly when the sign bit changed. That means doubling the value overflowed the signed range, which is the same-sign test from ch02.

1-bit trace, each row from `0x96` (−106):

| Instruction | Result | CF | OF | Why OF |
| --- | --- | --- | --- | --- |
| `shl al, 1` | `0x2C` (+44) | 1 | 1 | sign flipped: −106 × 2 = −212 does not fit in a signed byte |
| `shr al, 1` | `0x4B` | 0 | 1 | OF = old MSB = 1 |
| `sar al, 1` | `0xCB` (−53) | 0 | 0 | always 0 for 1-bit SAR |
| `rol al, 1` | `0x2D` | 1 | 1 | new MSB 0 XOR CF 1 |
| `ror al, 1` | `0x4B` | 0 | 1 | top two result bits are 0 and 1, and 0 XOR 1 = 1 |

#### Part 4 — Runnable trace (x86-64), predict, then check in GDB

```nasm
; shifts64.asm — each register starts from 0x96 so rows match the table
global _start
section .text
_start:
    mov   al,  0x96
    shl   al,  3        ; AL  = 0xB0, CF=0, SF=1, ZF=0, PF=0 (OF undefined)
    mov   bl,  0x96
    shr   bl,  3        ; BL  = 0x12, CF=1, SF=0, ZF=0, PF=1
    mov   dl,  0x96
    sar   dl,  3        ; DL  = 0xF2, CF=1, SF=1, ZF=0, PF=0
    mov   r8b, 0x96
    rol   r8b, 3        ; R8B = 0xB4, CF=0; SF/ZF/PF still from the SAR line
    mov   r9b, 0x96
    ror   r9b, 3        ; R9B = 0xD2, CF=1; SF/ZF/PF still unchanged
    movzx edi, dl       ; exit status = 0xF2 = 242
    mov   eax, 60       ; exit
    syscall
```

```bash
nasm -f elf64 shifts64.asm -o shifts64.o && ld shifts64.o -o shifts64
./shifts64; echo $?          # predict 242 before running
gdb -q ./shifts64
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) stepi                  # repeat; after each shift:
(gdb) p/x $rax               # (or $rbx, $rdx, $r8, $r9; read the low byte)
(gdb) p $eflags              # GDB lists only the flags that are set, e.g. [ CF PF ]
```

Three things to watch in GDB:

- After `shl al, 3` GDB may show OF either way. It is undefined for counts above 1, so don't count it as a mismatch.
- After `rol`/`ror`, SF and PF still show what `sar` left behind.
- The 8-bit shifts change only the low byte. The rest of each register keeps its old value, because 8-bit writes merge (ch02).

---

### Count Masking and Width (x86-32 vs x86-64)

Before shifting, the CPU **masks** the count. It keeps only the low 5 bits (count mod 32) for 8-, 16-, and 32-bit operands. For 64-bit operands (x86-64 only) it keeps the low 6 bits (count mod 64). So the effective count depends on the **operand width**, not on what you meant.

| Code | Mode | Masked count | Result | CF |
| --- | --- | --- | --- | --- |
| `mov eax, 0x80000001` / `mov ecx, 33` / `shl eax, cl` | both | 33 & 31 = **1** | `0x00000002` | 1 (old bit 31) |
| `mov rax, 0x80000001` / `mov ecx, 33` / `shl rax, cl` | x86-64 | 33 & 63 = **33** | `0x0000000200000000` | 1 (old bit 64−33 = 31) |
| `mov eax, 1` / `mov ecx, 32` / `shl eax, cl` | both | **0** | `EAX = 1`, unchanged | unchanged (no flags change) |
| `mov rax, 1` / `mov ecx, 32` / `shl rax, cl` | x86-64 | 32 | `0x0000000100000000` | 0 |

**Misconception refuted: "shifting a 32-bit register by 32 clears it."** It does not, because the count becomes 0. This is a classic bug in hand-written bit-field code. It is also why C leaves `x << 32` on a 32-bit `x` undefined: the language doesn't promise what this hardware actually does.

**x86-32 vs x86-64 divergences:**

- **No 64-bit operands on x86-32.** Every count is mod 32. A 64-bit value held in `EDX:EAX` cannot be shifted by one instruction. That takes instruction pairs not covered here.
- **32-bit writes zero the top half on x86-64.** `shl eax, 4` clears `RAX[63:32]`, just as `mov eax, …` does (ch02). As far as the author can determine this holds even when the masked count is 0, because the destination is still written. Confirm it yourself: set `RAX` to `0xFFFFFFFF00000001`, run `shl eax, 0` (assemble it from a `CL = 0` count if NASM simplifies the immediate), and check `p/x $rax`.
- **8-bit operands still mask by 32, not 8.** `shl al, cl` with `CL = 9` really shifts by 9, which pushes everything out and leaves `AL = 0`. For `SHL`/`SHR`, Intel documents CF as **undefined** when the count is at least the operand width.

**Rotates and width.** After masking, `ROL`/`ROR` effectively rotate by count mod width. Rotating an 8-bit register by 8 (or a 32-bit one by 32) leaves the value unchanged.

**AT&T lens.** The count comes **first**, the immediate gets `$`, and the size suffix names the width. A suffix alone with no count means "by 1".

| Intel (NASM) | AT&T (GAS / `objdump` default) |
| --- | --- |
| `shl eax, 4` | `shll $4, %eax` |
| `sar rdx, cl` | `sarq %cl, %rdx` |
| `shr al, 1` | `shrb %al` (or `shrb $1, %al`) |
| `ror word [rbx], 3` | `rorw $3, (%rbx)` |

**Encoding cross-check (hand predictions to verify with `objdump -d -M intel`).** All five instructions share one opcode group, and the ModRM reg field picks the operation: /0 ROL, /1 ROR, /4 SHL, /5 SHR, /7 SAR. So with `EAX` you should see `shl eax,cl` as `D3 E0`, `shl eax,4` as `C1 E0 04`, and `sar eax,1` as `D1 F8`. The 64-bit forms add the `48` REX.W prefix, as in `48 D3 E0`. If your bytes differ, re-read the ModRM arithmetic from ch01 rather than trusting the table.

---

### SAR versus IDIV: Same Bits, Different Rounding

- **`SAR` by $k$ computes $\lfloor x / 2^k \rfloor$, which rounds toward $-\infty$.** It drops the low $k$ bits. In two's complement, dropping low bits always moves the value **down**, including for negative numbers.
- **`IDIV` by $2^k$ truncates toward 0.**

The two agree when $x \ge 0$, or when $x$ is an exact multiple of $2^k$. They disagree by exactly 1 for every negative $x$ that is not a multiple.

| $x$ | `sar x, 1` | `idiv` by 2 | Agree? |
| --- | --- | --- | --- |
| 7 | 3 | 3 | ✓ |
| −8 | −4 | −4 | ✓ (exact multiple) |
| −7 | −4 | −3 | ✗ |
| −1 | −1 | 0 | ✗ (`SAR` never gets past −1) |

**Misconception refuted: "SAR by k always equals IDIV by $2^k$."** The −1 row proves it false. `sar eax, 31` of −1 is still −1, but −1 / 2 is 0.

**Misconception refuted: "SAR and SHR are interchangeable."** They agree only when the sign bit is 0. For `EAX = −7 = 0xFFFFFFF9`, `shr eax, 1` gives `0x7FFFFFFC` = 2,147,483,644. That is a large positive number, not a halving.

**The repair (the bias step).** If $x < 0$, add $2^k - 1$ before the `SAR`:

$$
\left\lfloor \frac{x + 2^k - 1}{2^k} \right\rfloor = \left\lceil \frac{x}{2^k} \right\rceil
$$

The right side rounds a negative quotient upward, which is toward 0, matching `IDIV`. The bias itself can be built from shifts alone, with no decisions:

```nasm
; x86-32 lab: compare SAR and IDIV on -7
; sardiv32.asm
global _start
section .text
_start:
    mov   eax, -7
    sar   eax, 1          ; EAX = 0xFFFFFFFC = -4 (floor)
    mov   esi, eax        ; save the SAR answer
    mov   eax, -7
    cdq                   ; EDX = 0xFFFFFFFF (sign-extend for IDIV)
    mov   ecx, 2
    idiv  ecx             ; EAX = -3 (truncate), EDX = -1 (remainder)
    mov   ebx, esi        ; exit status = SAR answer
    mov   eax, 1          ; sys_exit on x86-32
    int   0x80
```

```bash
nasm -f elf32 sardiv32.asm -o sardiv32.o && ld -m elf_i386 sardiv32.o -o sardiv32
./sardiv32; echo $?     # predict: -4 mod 256 = 252. Change "mov ebx, esi" to "mov ebx, eax" and predict 253.
```

Compilers face this same rounding problem when they turn `x / 8` on a signed `int` into a shift. They always emit some bias step, though the exact sequence varies by compiler and by platform (Linux GCC/Clang or Windows MSVC). The instruction semantics are identical across operating systems. To see one, put `int d8(int x){return x/8;}` in `d8.c`, then run `gcc -O2 -c d8.c && objdump -d -M intel d8.o`. You may meet instructions from later chapters. Find the final `sar …, 3` and the add that comes before it.

---

### Faded Example

The routine below computes signed $x / 8$ rounded toward zero (matching `IDIV`) without `IDIV`. On entry `EAX = x`. Fill in the three blanks.

```nasm
    mov   edx, eax
    sar   edx, ___      ; (A) EDX = 0 if x >= 0, 0xFFFFFFFF if x < 0
    shr   edx, ___      ; (B) EDX = 0 or 7  (the bias 2^3 - 1)
    add   eax, edx
    sar   eax, ___      ; (C) floor divide by 8
```

> [!question] Faded Step A  
> What count turns `EDX` into "all zeros or all ones" according to the sign of $x$?

> [!check]- Answer & Why  
> **31.** `SAR` copies the sign bit into every vacated position. Shifting by 31 leaves only copies of bit 31: 32 zeros for $x \ge 0$, or 32 ones for $x < 0$. Count 32 would not work, because it masks to 0 and leaves `EDX` unchanged.

> [!question] Faded Step B  
> What count turns `0xFFFFFFFF` into 7 and leaves 0 as 0?

> [!check]- Answer & Why  
> **29.** `SHR` fills with zeros. Moving 32 ones right by 29 leaves exactly 3 ones, `0b111 = 7` = $2^3 - 1$. Zero stays zero. The general rule is a count of $32 - k$. It must be `SHR` and not `SAR`: a `SAR` here would keep all ones (−1) and add the wrong bias.

> [!question] Faded Step C and a check trace  
> Fill in (C), then trace $x = -106$ and $x = 106$.

> [!check]- Answer & Why  
> **3.**  
> For $x = -106$: `EDX` becomes −1 after (A) and 7 after (B). `EAX = −106 + 7 = −99`, then `sar` gives $\lfloor -99/8 \rfloor = \lfloor -12.375 \rfloor = -13$. That matches `IDIV`'s −13. A plain `sar` gave −14 in the worked example.  
> For $x = 106$: the bias is 0, and `sar` gives 13, also correct. The bias only matters for negative values, and the shifts produce it without any decision.

---

### Boundary Conditions & Failure Modes

| Situation | What actually happens | Trap |
| --- | --- | --- |
| Masked count = 0 (e.g. `CL = 32` on a 32-bit operand) | Value unchanged, **no flags** change, so the stale CF from an earlier instruction remains | Reading CF as "the bit shifted out" when nothing was shifted |
| Count > 1 | OF is undefined | Using OF to detect overflow in `shl eax, 3`. Only the 1-bit form defines it |
| `SHL`/`SHR` count ≥ operand width (possible at 8 and 16 bits, e.g. `shl al, 9`) | Result 0; CF undefined | Assuming the 8-bit count masks to 8 bits. It masks to 5 |
| Rotate followed by a flag read | SF, ZF, and PF still come from the previous instruction | Expecting `rol eax, 8` to set ZF when the result is 0 |
| Variable count in a register other than `CL` | `shl eax, ebx` does not assemble | Only `CL` holds a variable count |
| `SAR` used as signed division | Off by one for negative non-multiples | Use the bias step, or `IDIV` |
| `SHR` on signed data | A negative becomes a huge positive | Choose by data type: unsigned gets `SHR`, signed gets `SAR` |
| `SHL` used as multiply | Same low bits for signed and unsigned (like the low half of `MUL`/`IMUL`), but overflow is silent | For counts above 1, check the range in advance. OF won't tell you |
| 8/16-bit shift | Merges into the old register | Stale upper bits. Widen with `MOVZX`/`MOVSX` first if you need the full register |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem (x86-64)  
> Trace by hand. Give `RAX` and CF after each line, plus OF where it is defined, and say which flags the `ROR` leaves untouched.
>
> 
>
```nasm
mov rax, 0x8000000000000001
mov ecx, 65
ror rax, cl
shr rax, 62
```

> [!check]- Answer & Why  
> **`ror rax, cl`:** this is a 64-bit operand, so the count is 65 & 63 = **1**. Bit 0 (1) wraps to bit 63, and old bit 63 (1) moves to bit 62. `RAX = 0xC000000000000000`. CF = new MSB = **1**. The count is 1, so OF is defined: bit 63 XOR bit 62 = 1 XOR 1 = **0**. SF, ZF, and PF are untouched, because rotates don't write them.  
> **`shr rax, 62`:** the top two 1-bits slide down to bits 1..0, giving `RAX = 3`. CF = original bit 61 = **0**. ZF = 0, SF = 0, and PF = 1 (the low byte `0000 0011` has two 1-bits, an even number). OF is undefined because the count is above 1.  
> If you wrote 65 as an effective count, re-read the masking rule. If you expected SF to change on the `ROR`, re-read the rotate flag row.

> [!question] Transfer: from a spec to code  
> Spec: a routine receives a signed 32-bit integer in `EDI` (System V AMD64, first argument) and must return $x / 4$ in `EAX`, truncated toward zero exactly like `IDIV`. You may not use `IDIV`; use only `MOV`, shifts, and `ADD`. Then predict `EAX` for $x = -5$, $-4$, and $-3$. Finally: an x86-32 version uses `ECX = 32` as a variable count in `shl eax, cl`, hoping to clear `EAX`. What happens, and how does that change if the code is moved to x86-64 as `shl rax, cl`?

> [!check]- Answer & Why
>
> 
>
```nasm
mov  eax, edi
mov  edx, edi
sar  edx, 31      ; 0 or all ones
shr  edx, 30      ; 0 or 3  (= 2^2 - 1, using count 32 - k)
add  eax, edx
sar  eax, 2
```
>
> Traces: for −5, the bias makes it −2, and $\lfloor -2/4 \rfloor = -1$ ✓. For −4, the bias makes it −1, and $\lfloor -1/4 \rfloor = -1$ ✓, since it is exact. For −3, the bias makes it 0, and the result is 0 ✓. All three match truncation. Plain `sar` would give −2, −1, and −1, failing on −5 and −3.  
> The 32-bit writes to `EAX`/`EDX` also zero the upper halves of `RAX`/`RDX` on x86-64, so the return value is clean.  
> **Count trap:** on x86-32 the count 32 masks to 0, so `EAX` and all flags stay unchanged and nothing is cleared. On x86-64, `shl rax, cl` masks by 64, so it really shifts by 32 and moves the low dword into the high dword. It still does not clear the register. To zero a register, use `xor eax, eax`.

---

### Retention Anchors

**Decision triggers**

- Unsigned data shifted right → `SHR`. Signed data shifted right → `SAR`. Either kind shifted left → `SHL` (`SAL` is the same instruction).
- "Signed divide by $2^k$, rounded like C/IDIV" → bias with `sar 31` / `shr 32-k` / `add`, then `sar k`. A bare `SAR` is a floor divide.
- You need bits moved without losing any (byte-swapping fields, hash mixing) → `ROL`/`ROR`.
- A variable count goes in `CL`, nowhere else.

**Invariants**

- After a nonzero shift, CF = last bit out: `SHL` gives original bit $n-k$; `SHR`/`SAR` give original bit $k-1$.
- After a nonzero rotate, CF = the wrapped bit (new LSB for `ROL`, new MSB for `ROR`).
- Count mask: mod 32 for 8/16/32-bit operands, mod 64 for 64-bit operands (x86-64 only). A masked count of 0 changes nothing, flags included.
- OF has meaning only for count = 1.
- Shifts set SF/ZF/PF from the result; rotates leave them untouched.
- `SAR` gives $\lfloor x/2^k \rfloor$; `IDIV` truncates. They agree for $x \ge 0$ or exact multiples.

**Common error traps**

- "SHR halves a negative number." It produces a huge positive instead.
- "SAR = IDIV." Counterexample: −1 `sar` 1 = −1, but −1 / 2 = 0.
- "Shift by 32 clears a 32-bit register." The count masks to 0.
- "OF reports overflow for `shl reg, 3`." It is undefined for counts above 1.
- Reading ZF after a rotate. ZF still holds an older result.
- AT&T order: `sarl $3, %eax` puts the count first. A suffix with no count means by 1.
