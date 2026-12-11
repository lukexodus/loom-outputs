## MUL and IMUL: Widening and Truncating Products

### Advance Organizer

**Goal.** Trace any `mul` or `imul` by hand: which registers it reads, the full double-width product, where each half lands, and what CF and OF report.

**Two refreshers.**

- *ch03.it02 (flag exceptions):* each instruction has its own flag rules (`inc`/`dec` leave CF alone, `neg` sets CF unless the operand is 0, `cmp`/`test` set flags and discard the result). `mul`/`imul` are the next special case: only CF and OF are defined.
- *ch02.it06 (partial writes):* an 8- or 16-bit register write merges into the old value. On x86-64, a 32-bit write zeroes bits 63:32.

**Spiral link (ch00.it03).** One bit pattern has an unsigned and a signed reading. This unit is where those two readings produce visibly different registers.

**When it applies.** Use it whenever you multiply two integers and need the whole product, the high half, or a warning that the result was cut off.

**The four-step multiply trace** (used in every example below):

1. **Name the form.** One operand means implicit registers and a double-width product. Two or three operands mean an explicit destination and a low half only.
2. **Pick the reading.** `mul` reads operands as unsigned, `imul` as signed.
3. **Compute the full product** as a double-width bit pattern.
4. **Split and place.** Put the high and low halves in their destinations, then decide CF/OF and which half answers the question.

> [!question] Entry Prediction  
> Predict the state after this code on x86-32. Which registers change, and what is in them?
>
> 
>
```nasm
mov eax, 0x00010000
mov ecx, 0x00010000
mul ecx
```
>
> A learner also writes `mul eax, ecx`, expecting "EAX = EAX × ECX" like `add eax, ecx`. What happens?
>
> > [!check]- Answer & Why  
> > The product is $2^{16} \times 2^{16} = 2^{32} = \texttt{0x1\_0000\_0000}$, which needs 33 bits. `mul ecx` hardwires the product into **EDX:EAX**, so **EDX = 0x00000001**, **EAX = 0x00000000**, and **ECX is unchanged** (it is only read). CF = OF = 1 because the high half (EDX) is nonzero.
> >
> > `mul eax, ecx` does not assemble. There is no two-operand `mul`, because the result is wider than any one named register, so the destination is fixed by the instruction rather than chosen by you. Naive "ADD-style" steps fail here: the answer lands in a register you never named (EDX).

### Conceptual Why + Worked Example

#### Why one multiply needs two registers

Multiplying two $n$-bit numbers can produce up to $2n$ bits. Unsigned, $(2^n-1)^2 < 2^{2n}$. Signed, the largest magnitude is $(-2^{n-1})^2 = 2^{2n-2}$, which fits in a $2n$-bit signed number. So a double-width destination is always big enough, and the hardware always provides one for the one-operand forms.

Concrete first: a byte holds 0–255, but $200 \times 3 = 600$. The 8-bit form therefore writes **two bytes**, AH and AL, which together are AX.

#### Worked Example 1: Concrete, 8-bit (x86-32 and x86-64 identical)

```nasm
mov al, 200        ; AL = 0xC8
mov bl, 3          ; BL = 0x03
mul bl             ; unsigned
mov al, 200        ; reload: mul overwrote AL
imul bl            ; signed
```

**`mul bl`:**

1. *Form:* one operand, 8-bit. The implicit multiplicand is AL and the product goes to AX.
2. *Reading:* unsigned, so AL = 0xC8 = 200 and BL = 3.
3. *Full product:* $200 \times 3 = 600 = \texttt{0x0258}$. Since $600 > 255$, an AL-only result would silently be 0x58 = 88.
4. *Split:* AH = 0x02, AL = 0x58. CF = OF = 1 because AH ≠ 0.

**`imul bl`:**

1. *Form:* the same registers.
2. *Reading:* signed, so AL = 0xC8 = $200 - 256 = -56$ and BL = 3.
3. *Full product:* $-56 \times 3 = -168$. In 16 bits that is $65536 - 168 = 65368 = \texttt{0xFF58}$.
4. *Split:* AH = 0xFF, AL = 0x58. CF = OF = 1 because $-168$ is outside −128…127. Equivalently, AH is not a copy of AL's sign bit (AL = 0x58 would need AH = 0x00).

Notice that **AL = 0x58 in both runs**. Only AH differs.

> [!warning] Misconception 1: "MUL has a destination like ADD and fills only that register"  
> In `add eax, ecx`, the first operand is the destination. In `mul ecx`, the single operand is only a **source**. The other factor (AL/AX/EAX/RAX) and the destination (AX, DX:AX, EDX:EAX, RDX:RAX) are implied by the opcode. Any register named as the operand is read and never written. Registers you never typed (AH, DX, EDX, RDX) are always overwritten.

#### Worked Example 2: Representational, 32-bit, identical bits read two ways

```nasm
mov eax, 0x80000000
mov ecx, 4
mul ecx            ; unsigned
mov eax, 0x80000000
imul ecx           ; signed
```

| Step | `mul ecx` (unsigned) | `imul ecx` (signed) |
| --- | --- | --- |
| Reading of EAX | $2^{31}$ | $-2^{31}$ |
| Reading of ECX | 4 | 4 |
| Full 64-bit product | $2^{33}$ = `0x00000002_00000000` | $-2^{33}$ = `0xFFFFFFFE_00000000` |
| EDX (high half) | `0x00000002` | `0xFFFFFFFE` |
| EAX (low half) | `0x00000000` | `0x00000000` |
| CF, OF | 1, 1 (EDX ≠ 0) | 1, 1 (EDX is not a sign copy of EAX) |

The negative product comes from invert-and-add-1 (ch00.it03): $2^{33}$ = `0x0000000200000000`. Inverting gives `0xFFFFFFFDFFFFFFFF`, and adding 1 gives `0xFFFFFFFE00000000`.

**Why the low halves match.** The signed reading of a pattern is its unsigned reading minus $2^n$ when the MSB is set. That extra term is a multiple of $2^n$, so it vanishes when you keep only the low $n$ bits. Only the high half feels the difference:

$$
\text{high}_{\text{signed}} \equiv \text{high}_{\text{unsigned}} - [a\text{ negative}]\cdot b_u - [b\text{ negative}]\cdot a_u \pmod{2^n}
$$

Here $a_u, b_u$ are the unsigned readings. Cross-check: $2 - 4 = -2 = \texttt{0xFFFFFFFE}$ ✓.

> [!warning] Misconception 2: "MUL and IMUL give identical results for the same bit patterns"  
> The low half is identical, so `eax` matches above. The high half (EDX) differs, and so can CF/OF. They also have different opcodes: `mul ecx` and `imul ecx` share the opcode byte `F7` but differ in the ModRM "/digit" field. Expect `F7 E1` versus `F7 E9` when you run `objdump -d -M intel`.

#### Worked Example 3: Truncating forms (two- and three-operand `imul`)

```nasm
mov eax, 100000
mov ecx, 100000
imul eax, ecx          ; EAX = low 32 bits of EAX * ECX
```

1. *Form:* two operands. The destination is the first operand and is also the first factor. There is no EDX output.
2. *Reading:* signed, so 100000 × 100000.
3. *Full product:* $10^{10}$ = `0x2_540B_E400` (34 bits).
4. *Keep only the low 32 bits:* **EAX = 0x540BE400** (1,410,065,408 decimal). The leading `2` is discarded and **EDX is not touched**.
5. *Flags:* CF = OF = 1, meaning "significant bits were lost". The program is not stopped and no exception is raised.

The three-operand form `imul eax, ecx, 100000` computes ECX × 100000 into EAX, so the source ECX is preserved. NASM also accepts `imul eax, 100000` as shorthand for `imul eax, eax, 100000`. Both forms exist only for 16/32/64-bit widths, so `imul al, bl` is invalid.

#### The forms at a glance (abstract view)

| Form | Implicit multiplicand | Product written to | Mode |
| --- | --- | --- | --- |
| `mul`/`imul r/m8` | AL | AX | both |
| `mul`/`imul r/m16` | AX | DX:AX | both |
| `mul`/`imul r/m32` | EAX | EDX:EAX | both |
| `mul`/`imul r/m64` | RAX | RDX:RAX | x86-64 only |
| `imul r, r/m` | destination register | destination only (low half) | 16/32/64-bit |
| `imul r, r/m, imm` | the `r/m` operand | destination only (low half) | 16/32/64-bit |

```mermaid
flowchart LR
    subgraph IN["One-operand form: inputs"]
        M["Implicit multiplicand: AL / AX / EAX / RAX"]
        S["Explicit operand: r/m8 / r/m16 / r/m32 / r/m64"]
    end
    M --> P["Full product: 2n bits"]
    S --> P
    P --> H["High half"]
    P --> L["Low half"]
    H --> HD["AH / DX / EDX / RDX"]
    L --> LD["AL / AX / EAX / RAX"]
    H -.-> F["CF = OF = 1 when the high half is significant"]
```

**What CF/OF mean (they are always equal here).**

- `mul`: 1 if the high half is nonzero.
- One-operand `imul`: 1 if the high half is not just copies of the low half's sign bit, i.e. the product does not fit in $n$ signed bits.
- Two- and three-operand `imul`: 1 if the truncated result differs from the true signed product.
- SF, ZF, AF, and PF are **undefined**; do not read them.

#### AT&T (GAS) reading lens

| Intel (NASM) | AT&T (GAS) | Note |
| --- | --- | --- |
| `mul ecx` | `mull %ecx` | operand is the source; the implicit registers are still invisible |
| `imul ecx` | `imull %ecx` |  |
| `mul bl` | `mulb %bl` |  |
| `mul rcx` | `mulq %rcx` | x86-64 only |
| `mul dword [cnt]` | `mull cnt` | the suffix is required with a memory operand |
| `imul eax, ecx` | `imull %ecx, %eax` | source first, destination last |
| `imul eax, ecx, 100000` | `imull $100000, %ecx, %eax` | immediate, source, destination |

#### Run it yourself (predict, run, compare)

```nasm
; mulmode32.asm  (x86-32)
section .text
global _start
_start:
    mov eax, 0x80000000
    mov ecx, 4
    mul ecx
after_mul:
    mov eax, 0x80000000
    imul ecx
after_imul:
    mov eax, 1          ; sys_exit
    xor ebx, ebx
    int 0x80
```

```bash
nasm -f elf32 mulmode32.asm -o mulmode32.o && ld -m elf_i386 mulmode32.o -o mulmode32
objdump -d -M intel mulmode32
gdb -q ./mulmode32
```

```gdb
set disassembly-flavor intel
break *after_mul
break *after_imul
run
p/x $edx
p/x $eax
p $eflags
continue
p/x $edx
p/x $eax
p $eflags
```

Hand-derived predictions to compare against your GDB session:

| Stop | EDX | EAX | Flags |
| --- | --- | --- | --- |
| `after_mul` | `0x00000002` | `0x00000000` | CF and OF set |
| `after_imul` | `0xFFFFFFFE` | `0x00000000` | CF and OF set |

Ignore ZF, SF, PF, and AF, which are undefined after multiplication.

For x86-64, this version tests the zero-extension rule:

```nasm
; mulmode64.asm  (x86-64)
section .text
global _start
_start:
    mov rdx, -1          ; sentinel: all 64 bits set
    mov eax, 0x80000000
    mov ecx, 4
    mul ecx
after_mul:
    mov eax, 60          ; sys_exit
    xor edi, edi
    syscall
```

```bash
nasm -f elf64 mulmode64.asm -o mulmode64.o && ld mulmode64.o -o mulmode64
gdb -q ./mulmode64
```

Predict `p/x $rdx` at `after_mul`: **`0x0000000000000002`**, not `0xFFFFFFFF00000002`. The 32-bit write to EDX zeroes RDX[63:32], so the sentinel's upper half is gone. Predict `p/x $rax` as `0x0000000000000000`.

### Faded Example

Setup (16-bit forms, same on x86-32 and x86-64):

```nasm
mov ax, 0xFFFF
mov bx, 2
mul bx             ; (A)
mov ax, 0xFFFF
imul bx            ; (B)
```

Steps 1 and 2 are done for you:

|  | (A) `mul bx` | (B) `imul bx` |
| --- | --- | --- |
| 1. Form | 16-bit, AX × BX → DX:AX | same |
| 2. Reading | AX = 65535, BX = 2 | AX = −1, BX = 2 |

> [!question] Fill in steps 3 and 4  
> For each of (A) and (B): the full 32-bit product in hex, the values of DX and AX, and CF/OF. Then check the high halves with the cross-check formula.
>
> > [!check]- Answer & Why  
> > **(A)** $65535 \times 2 = 131070 = \texttt{0x0001FFFE}$, so **DX = 0x0001, AX = 0xFFFE, CF = OF = 1** (DX ≠ 0).
> >
> > **(B)** $-1 \times 2 = -2 = \texttt{0xFFFFFFFE}$, so **DX = 0xFFFF, AX = 0xFFFE, CF = OF = 0**. DX is purely a copy of AX's sign bit, so −2 fits in 16 signed bits and no significant bits are lost.
> >
> > AX is identical (low halves match), but DX and the flags differ. Cross-check: $\text{high}_u - b_u = 1 - 2 = -1 = \texttt{0xFFFF}$ ✓. The upper bits of EAX and EDX outside AX and DX are preserved, because 16-bit writes merge.

### Boundary Conditions & Failure Modes

**Operand rules.**

- `mul 10` is invalid. The operand must be a register or memory, so load the constant into a register first (which costs a register).
- A memory operand needs an explicit size: `mul dword [count]`.
- The implicit register is input only for the multiplicand. EDX/RDX/AH/DX are output only, so prior contents are overwritten and ignored.

**Flag traps.**

- Do not use ZF to test "product is zero".
- Two-operand `imul` CF/OF report **signed** fit, not unsigned overflow. For example, `mov eax, 0xFFFFFFFF` then `imul eax, eax, 2` gives EAX = `0xFFFFFFFE` with CF = OF = 0. Signed, $-1 \times 2 = -2$ fits, though unsigned $4294967295 \times 2$ overflowed.
- Multiplication never faults. A truncated product is silent unless you check CF/OF.

**Register-plan hazard.** One-operand `mul`/`imul` always write EDX (or RDX). That is the third syscall argument on both `int 0x80` and `syscall`. If your spec-to-register table has a `write` length in EDX/RDX, do the multiply first and load the length afterwards. A two- or three-operand `imul` avoids the problem because it writes only its chosen destination.

**x86-32 versus x86-64.**

| Case | x86-32 | x86-64 |
| --- | --- | --- |
| `mul r/m32` | EDX:EAX | EDX:EAX, and RAX[63:32] and RDX[63:32] are zeroed |
| `mul r/m64` | not available | RDX:RAX (128-bit product) |
| `mul`/`imul r/m8` or `r/m16` | writes AX or DX:AX; the rest of EAX/EDX is preserved | same; RAX[63:16] and RDX[63:16] are preserved |
| Full 64-bit product of two 32-bit values | one `mul` | one `mul r32`, or widen both with 32-bit `mov`s and use `mul r64` |
| Low 64 bits of a 64×64 product | needs a multi-instruction sequence (out of scope) | one `imul r64, r/m64` |

> [!note] Windows x64 contrast  
> The instruction semantics are identical on Windows x64, because this is CPU behavior and not OS behavior. What differs is the surrounding register plan. RAX and RDX are scratch (volatile) registers in both the System V AMD64 and Windows x64 conventions, so clobbering them does not violate either one. But the first integer arguments arrive in different registers: RDI, RSI, RDX, RCX, R8, R9 (System V) versus RCX, RDX, R8, R9 (Windows x64). A value that arrives in RDX must be moved out before a one-operand multiply. Full calling conventions are covered in a later chapter.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: Unassisted trace (x86-64)  
> Give RAX, RDX, and CF/OF after each marked point. Use the four-step trace.
>
> 
>
```nasm
mov rdx, -1
mov eax, 0xFFFFFFFF
mov ecx, 2
mul ecx                  ; (1)
mov eax, 0xFFFFFFFF
imul ecx                 ; (2)
mov ecx, 100000
imul edx, ecx, 50000     ; (3)  (give EDX, ECX, and CF/OF)
```
>
> > [!check]- Answer & Why  
> > **(1)** $4294967295 \times 2 = \texttt{0x1\_FFFF\_FFFE}$. **RAX = 0x00000000FFFFFFFE, RDX = 0x0000000000000001, CF = OF = 1.** The sentinel `-1` in RDX is fully replaced, since a 32-bit write zeroes bits 63:32.
> >
> > **(2)** Signed, $-1 \times 2 = -2 = \texttt{0xFFFFFFFF\_FFFFFFFE}$ as 64 bits. **RAX = 0x00000000FFFFFFFE** (same low half as (1)), **RDX = 0x00000000FFFFFFFF**, **CF = OF = 0**. The 32-bit write to EDX zeroes RDX's upper half, so RDX is not sign-extended. The flags are 0 because −2 fits in 32 signed bits.
> >
> > **(3)** $100000 \times 50000 = 5\times10^9 = \texttt{0x1\_2A05\_F200}$. The low 32 bits are **EDX = 0x2A05F200** (RDX = `0x000000002A05F200`), **ECX = 100000** (unchanged, since it is only a source), and **CF = OF = 1** because $5\times10^9 > 2^{31}-1$. RAX is untouched by the three-operand form.

> [!question] Problem B: Transfer (author two routines)  
> Spec: multiply two **unsigned 32-bit** values `w` and `h` and produce the exact area.
>
> - **x86-32:** `w` in EAX, `h` in ECX. Result in EDX:EAX.
> - **x86-64:** `w` in EDI, `h` in ESI. Result as one full 64-bit value in RAX. Assume nothing about the upper 32 bits of RDI and RSI.
>
> Write the shortest correct instruction sequence for each, and state which registers besides the result are clobbered.
>
> > [!check]- Answer & Why  
> > **x86-32:**
> >
> > 
> >
> > ```nasm
> > mul ecx            ; EDX:EAX = EAX * ECX
> > ```
> >
> > This clobbers only EDX (and EAX holds the low half). The spec said unsigned, so `mul` is the correct choice.
> >
> > **x86-64:**
> >
> > 
> >
> > ```nasm
> > mov eax, edi       ; zero-extends: RAX = w exactly
> > mov ecx, esi       ; zero-extends: RCX = h exactly
> > mul rcx            ; RDX:RAX = RAX * RCX
> > ```
> >
> > The two 32-bit `mov`s clean up unspecified upper halves via the zero-extension rule. Each factor is then below $2^{32}$, so the product is below $2^{64}$ and fits entirely in **RAX**, with RDX = 0 and CF = OF = 0. Clobbered: RCX and RDX. Writing `mul rsi` directly would be wrong, because RSI's unspecified upper bits would corrupt the factor. Using `imul` here would also work for the low half, but `mul` matches the unsigned spec and gives clean flags.

### Retention Anchors

**Decision triggers.**

- Need the whole product or its high half: one-operand `mul` (unsigned) or `imul` (signed).
- Need only a same-width result: two- or three-operand `imul`. The low half is the same for signed and unsigned inputs, and EDX is untouched.
- Constant factor: three-operand `imul r, r/m, imm`. (LEA from ch02.it04 also handles ×3, ×5, ×9 with no flags.)
- Planning a syscall: multiply **before** loading EDX/RDX.

**Invariants.**

- One-operand forms: the operand is read only. The destination is AX, DX:AX, EDX:EAX, or RDX:RAX, chosen by operand width.
- The low half of `mul` and `imul` is bit-identical. The high half and CF/OF can differ.
- Only CF and OF are defined, and they are always equal. CF = OF = 1 means "the high half is significant" (one-operand) or "bits were lost" (two- and three-operand).
- On x86-64, a 32-bit `mul` zeroes RAX[63:32] and RDX[63:32]. 8- and 16-bit forms preserve the upper bits.

**Error traps.**

- Writing `mul eax, ecx` (no such form).
- Reading EAX alone and ignoring EDX.
- Trusting ZF or SF after a multiply.
- Using two-operand `imul` CF/OF as an unsigned-overflow check.
- Clobbering EDX/RDX while it holds a syscall argument.
- Assuming a signed product's RDX is sign-extended on x86-64 after a 32-bit `imul`.

Next (ch03.it05): the opposite direction, starting from a double-width value and the register setup that requires.
