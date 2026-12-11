## Scalar Floating-Point Arithmetic, Conversion, and Comparison

### Advance Organizer

**Goal.** Take a short routine that mixes integers and `double`s and trace it by hand, register by register, lane by lane, flag by flag. The routine uses scalar arithmetic (`addsd`, `subsd`, `mulsd`, `divsd`), conversions (`cvtsi2sd`, `cvttsd2si`), and a compare-and-branch (`ucomisd` followed by `ja`/`jb`/`je`/`jp`).

**Prerequisites, one line each.**

- *SSE2 data movement (ch07.it02):* `movsd xmm, [mem]` loads 8 bytes into lane 0 and zeroes lane 1. `movsd xmm, xmm` replaces only lane 0. `movapd`/`movdqa` fault unless the address is a multiple of 16.
- *Signed vs. unsigned conditions (ch04.it03):* `jl`/`jg` read SF and OF (plus ZF) for signed data. `jb`/`ja` read CF (plus ZF) for unsigned data. You pick the family from what the flags *mean*, not from the compare instruction.

**Spiral links.**

- *ch03.it01:* integer `add`/`sub` set CF, ZF, SF, OF from their result. `addsd`/`subsd` set **no** flags, so a float result needs an explicit compare before you can branch on it.
- *ch04.it03:* the second misconception below is the "wrong Jcc family" error again.

**Words to pre-train.**

| Word | Meaning in this unit |
| --- | --- |
| Scalar | The instruction works on one value, the one in lane 0 of an XMM register. "Packed" forms (`...pd`, `...ps`) work on every lane and come later. |
| `SD` / `SS` suffix | **S**calar **D**ouble (64-bit binary64, C `double`) / **S**calar **S**ingle (32-bit binary32, C `float`). |
| Infinity | The IEEE-754 pattern with exponent field all 1s and fraction 0. `1.0 / 0.0` gives $+\infty$. |
| NaN | "Not a Number": exponent all 1s, fraction nonzero. `0.0 / 0.0` gives one. A NaN is neither smaller than, equal to, nor larger than anything, **including itself**. |
| Ordered / unordered | A comparison is *ordered* if both values are real numbers. It is *unordered* if either one is a NaN. |
| Truncate | Drop the fraction, rounding toward zero: 10.75 → 10 and −2.25 → −2 (not −3). |

**When this applies.** Use it whenever you read or write a routine whose instructions end in `sd`/`ss` and name XMM registers. This unit calls no functions. Values come from `.data`, and results are seen through the exit status and GDB. How floats are passed to and returned from functions is the next unit.

---

> [!question] Entry Prediction  
> All values are `double`s. Registers are written (lane 1 | lane 0):  
> `xmm0 = [9.0 | 1.0]`, `xmm1 = [5.0 | 2.0]`.
>
> 1. After `addsd xmm0, xmm1`, which is `xmm0`? **(a)** `[14.0 | 3.0]` **(b)** `[0.0 | 3.0]` **(c)** `[9.0 | 3.0]`
> 2. Then `ucomisd xmm1, xmm0` runs (comparing 2.0 with 3.0), followed by `jl .smaller`. Is the jump taken? Since 2.0 < 3.0, a naive reading says yes. Commit to an answer before you open the next box.

> [!check]- Answer & Why
>
> 1. **(c) `[9.0 | 3.0]`.** `addsd` computes only lane 0 (1.0 + 2.0 = 3.0). Lane 1 of `xmm0` keeps its old 9.0. Lane 1 of `xmm1` (5.0) is never read. Option (a) describes a *packed* add. Option (b) is the misconception that scalar arithmetic clears the upper lane.
> 2. **Not taken.** `ucomisd` reports "less than" as CF=1, ZF=0, PF=0. It also forces SF=0 and OF=0. `jl` fires only when SF ≠ OF, and 0 = 0, so it never fires after `ucomisd`. The correct jump for "less" is `jb`, which reads CF. This section builds the tools to see why.

---

### Conceptual Why + Worked Example

#### Step 0: the concrete program (x86-64 Linux)

Spec: read the integer `n = 7`. Compute `r = n * 1.5 + 0.25`. If `r > 10.0`, exit with `(int)r` (truncated). Otherwise exit with 0.

The 128-bit "witness" pair `pair` seeds `xmm0` with a lane 1 value of 100.0, so any instruction that wrongly disturbs lane 1 becomes visible.

```nasm
; fp_trace64.asm
; build: nasm -f elf64 fp_trace64.asm -o fp_trace64.o && ld fp_trace64.o -o fp_trace64
default rel
global _start

section .data align=16        ; align=16: the whole section starts on a 16-byte boundary
pair:   dq 0.0, 100.0         ; lane 0 = 0.0, lane 1 = 100.0 (the witness)
k1p5:   dq 1.5
k0p25:  dq 0.25
klimit: dq 10.0
n:      dd 7

section .text
_start:
    movapd    xmm0, [pair]        ; 1: full 128-bit load (needs 16-byte alignment)
    cvtsi2sd  xmm0, dword [n]     ; 2: signed int 7 -> 7.0, lane 0 only
    mulsd     xmm0, [k1p5]        ; 3: lane 0 *= 1.5
    addsd     xmm0, [k0p25]       ; 4: lane 0 += 0.25
    ucomisd   xmm0, [klimit]      ; 5: compare lane 0 with 10.0 -> ZF/PF/CF
    ja        .over               ; 6: taken if CF=0 and ZF=0
    xor       edi, edi            ;    status 0
    jmp       .done
.over:
    cvttsd2si edi, xmm0           ; 7: truncate lane 0 to a 32-bit integer
.done:
    mov       eax, 60             ; 8: exit(edi)
    syscall
```

`section .data align=16` matters. The `align 16` directive from ch07.it02 only pads *inside* a section, so it means nothing if the section itself starts misaligned.

#### Step 1: the lane-by-lane trace (hand-derived; verify with GDB below)

The `Why` column is the causal rationale for each row.

| # | Instruction | xmm0 lane 1 | xmm0 lane 0 | CF ZF PF | rdi | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `movapd xmm0,[pair]` | 100.0 | 0.0 | — | — | 16-byte load overwrites **both** lanes. Before this row `xmm0` is unknown, and we don't rely on it. |
| 2 | `cvtsi2sd xmm0, dword [n]` | 100.0 | 7.0 | — | — | Bytes `07 00 00 00` read as a *signed* dword give 7, which is written as 7.0 into lane 0. Lane 1 is untouched. |
| 3 | `mulsd xmm0,[k1p5]` | 100.0 | 10.5 | — | — | 7.0 × 1.5 is exactly representable. Lane 1 is untouched. |
| 4 | `addsd xmm0,[k0p25]` | 100.0 | 10.75 | — | — | 10.5 + 0.25, exact. No flag is written (spiral: integer `add` would have written four). |
| 5 | `ucomisd xmm0,[klimit]` | 100.0 | 10.75 | 0 0 0 | — | 10.75 > 10.0, so ZF=PF=CF=0. SF and OF are forced to 0. `xmm0` is not modified. |
| 6 | `ja .over` | 100.0 | 10.75 | 0 0 0 | — | JA means CF=0 **and** ZF=0, so it is taken. |
| 7 | `cvttsd2si edi, xmm0` | 100.0 | 10.75 | 0 0 0 | 10 | 10.75 truncates to 10. A 32-bit write to `edi` zeroes bits 63:32 of `rdi`. Flags are unchanged. |
| 8 | `mov eax,60 ; syscall` | — | — | — | 10 | `exit(10)`, so `echo $?` should print 10. |

Bit-level check of lane 0 at row 4. The value 10.75 is 1.34375 × 2³. The sign is 0. The exponent field is 3 + 1023 = 1026 = `0x402`. The fraction is `0x5800000000000`. The full pattern is `0x4025800000000000`. Lane 1 (100.0) is `0x4059000000000000` in every row.

#### Step 2: the same picture, drawn

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 270" role="img" font-family="monospace" font-size="14" fill="currentColor">  
 <title>(svg_diagram) addsd xmm0, xmm1 writes only lane 0 of xmm0</title>  
 <desc>Two rows show xmm0 before and after addsd. Lane 1 is copied unchanged. Lane 0 becomes the sum of the old lane 0 and xmm1 lane 0.</desc>  
 <text x="250" y="24" text-anchor="middle">lane 1 (bits 127:64)</text>  
 <text x="510" y="24" text-anchor="middle">lane 0 (bits 63:0)</text>  
 <text x="10" y="68">xmm0 before</text>  
 <rect x="130" y="38" width="240" height="50" fill="none" stroke="currentColor" />  
 <text x="250" y="68" text-anchor="middle">9.0</text>  
 <rect x="390" y="38" width="240" height="50" fill="none" stroke="currentColor" />  
 <text x="510" y="68" text-anchor="middle">1.0</text>  
 <line x1="250" y1="88" x2="250" y2="168" stroke="currentColor" marker-end="url(#arr)" />  
 <text x="262" y="132">copied unchanged</text>  
 <line x1="510" y1="88" x2="510" y2="168" stroke="currentColor" marker-end="url(#arr)" />  
 <text x="522" y="122">1.0 + 2.0</text>  
 <text x="522" y="140">(2.0 = xmm1 lane 0)</text>  
 <text x="10" y="200">xmm0 after</text>  
 <rect x="130" y="170" width="240" height="50" fill="none" stroke="currentColor" />  
 <text x="250" y="200" text-anchor="middle">9.0</text>  
 <rect x="390" y="170" width="240" height="50" fill="none" stroke="currentColor" />  
 <text x="510" y="200" text-anchor="middle">3.0</text>  
 <text x="10" y="252">xmm1 lane 1 (5.0) is never read. xmm1 is not modified. EFLAGS is not touched.</text>  
</svg>

#### Step 3: the three rules behind the trace

**Rule 1: scalar arithmetic changes only the low lane.** For `op dst, src` with `op` in {`addsd`, `subsd`, `mulsd`, `divsd`}:

- `dst[63:0] ← dst[63:0] op src[63:0]`, rounded to the nearest representable double.
- `dst[127:64]` keeps its old value.
- `src` is unchanged, and EFLAGS is not written.
- The dst operand is the **left** side. `subsd xmm0, xmm1` means `xmm0 − xmm1`, and `divsd xmm0, xmm1` means `xmm0 ÷ xmm1`.

The `SS` forms are the same with a 32-bit float: bits 31:0 change and bits 127:32 are preserved.

> **Misconception 1 (refuted):** "Scalar arithmetic clears the register's upper lane." Rows 3 and 4 show lane 1 still holding 100.0. The *only* scalar move that zeroes the upper lane is `movsd xmm, [mem]` (ch07.it02). Arithmetic and conversions never do.

Rounding also happens here. 0.1 and 0.2 are not exactly representable in binary, so their `addsd` sum is the nearest double, which prints as 0.30000000000000004 and is not the double nearest 0.3. Never rely on exact equality after float arithmetic unless you know the values are exact, as 1.5 and 0.25 are.

**Rule 2: conversions cross the integer/float boundary explicitly.**

- `cvtsi2sd xmm, r/m32` (or `r/m64` on x86-64) reads a **signed** integer and writes the double into lane 0 only, leaving lane 1 alone (row 2). This is "one bit pattern, two readings" again: `0xFFFFFFFF` converts to −1.0, not 4294967295.0.
- `cvttsd2si r32, xmm/m64` truncates lane 0 toward zero and writes a general-purpose register. The double `t` in the mnemonic means "truncate". The non-`t` form `cvtsd2si` instead rounds using the current rounding mode, which defaults to nearest-even, so it turns 3.5 into 4 where `cvttsd2si` gives 3.

**Rule 3: `ucomisd a, b` writes only flags, and only these:**

| Relation of lane 0 values | ZF | PF | CF |
| --- | --- | --- | --- |
| a > b | 0 | 0 | 0 |
| a < b | 0 | 0 | 1 |
| a = b | 1 | 0 | 0 |
| unordered (a or b is NaN) | 1 | 1 | 1 |

SF, OF, and AF are always cleared to 0. PF, normally an integer parity detail, is borrowed here as the NaN detector.

---

#### Reading the comparison: decision structure and the Jcc matrix

```mermaid
flowchart TD
    A["UCOMISD a, b: compares lane 0 of each"] --> B{"PF = 1 ?"}
    B -->|"yes: ZF=PF=CF=1"| U["UNORDERED: a or b is NaN"]
    B -->|no| C{"ZF = 1 ?"}
    C -->|yes| E["EQUAL: a == b"]
    C -->|no| D{"CF = 1 ?"}
    D -->|yes| L["LESS: a < b"]
    D -->|no| G["GREATER: a > b"]
```

The flags live in CF and ZF, the same bits the **unsigned** family reads (ch04.it03). That decides which jumps apply:

| Relation | ZF PF CF | JA | JAE | JB | JBE | JE | JNE | JP |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| a > b | 0 0 0 | **yes** | yes | no | no | no | yes | no |
| a < b | 0 0 1 | no | no | **yes** | yes | no | yes | no |
| a = b | 1 0 0 | no | yes | no | yes | **yes** | no | no |
| unordered | 1 1 1 | no | no | yes | yes | yes | no | **yes** |

Two consequences follow:

- `JA` and `JAE` are false for NaN, so they are safe. `JB`, `JBE`, and `JE` are **true** for NaN, because the unordered pattern sets CF and ZF.
- To test "a < b" safely, swap the operands and use `ja`: `ucomisd b, a` then `ja` means b > a, which is false for NaN.

> **Misconception 2 (refuted):** "`ucomisd` sets SF and OF, so signed jumps like `jl` apply." Trace a = 1.0, b = 2.0:
>
| `ucomisd xmm0, xmm1` gives | `jl` (SF≠OF) | `jg` (ZF=0 and SF=OF) |
| --- | --- | --- |
| ZF=0 PF=0 CF=1, SF=0 OF=0 | 0 = 0, so **never taken** | ZF=0 and SF=OF, so **taken** |
>
> 1.0 < 2.0 is true, yet `jl` is not taken and `jg` ("greater") is taken. SF and OF are forced to 0, so `jl` is dead and `jg`/`jge` ignore the actual relation.

---

#### The x86-32 variant and the divergences

```nasm
; fp_trace32.asm
; build: nasm -f elf32 fp_trace32.asm -o fp_trace32.o && ld -m elf_i386 fp_trace32.o -o fp_trace32
global _start
section .data align=16
pair:   dq 0.0, 100.0
k1p5:   dq 1.5
k0p25:  dq 0.25
klimit: dq 10.0
n:      dd 7
section .text
_start:
    movapd    xmm0, [pair]
    cvtsi2sd  xmm0, dword [n]
    mulsd     xmm0, [k1p5]
    addsd     xmm0, [k0p25]
    ucomisd   xmm0, [klimit]
    ja        .over
    xor       ebx, ebx
    jmp       .done
.over:
    cvttsd2si ebx, xmm0
.done:
    mov       eax, 1              ; exit via int 0x80: EAX=1, EBX=status
    int       0x80
```

The lane and flag trace is identical. Only the plumbing differs:

| Aspect | x86-32 | x86-64 |
| --- | --- | --- |
| XMM registers | XMM0–XMM7 (`xmm8` is rejected by the assembler) | XMM0–XMM15 |
| Data operand | absolute `[sym]` | `[rel sym]` (`default rel`) |
| `cvtsi2sd` integer source | 32-bit only | 32-bit or 64-bit |
| `cvttsd2si` destination | 32-bit register only | 32-bit or 64-bit register |
| 32-bit result written | `ebx` is the whole register | `edi` write zeroes `rdi[63:32]` |
| Exit | `mov eax,1` / `int 0x80`, status in `ebx` | `mov eax,60` / `syscall`, status in `edi` |
| Bad conversion (NaN or out of range) | `0x80000000` | `0x80000000` for a 32-bit destination, `0x8000000000000000` for a 64-bit one |

#### AT&T (GAS) reading lens

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `addsd xmm0, xmm1` | `addsd %xmm1, %xmm0` |
| `mulsd xmm0, [k1p5]` | `mulsd k1p5(%rip), %xmm0` |
| `cvtsi2sd xmm0, dword [n]` | `cvtsi2sdl n(%rip), %xmm0` (memory source needs `l`/`q`) |
| `cvttsd2si edi, xmm0` | `cvttsd2si %xmm0, %edi` |
| `ucomisd xmm0, [klimit]` | `ucomisd klimit(%rip), %xmm0` |

**Operand-order trap:** in AT&T, `ucomisd %xmm1, %xmm0` followed by `ja` means `xmm0 > xmm1`. The jump still compares the *Intel-left* operand (the last one written in AT&T) against the other.

#### Windows x64 contrast

The instructions and flag behavior are identical, because they belong to the CPU and not the OS. Two things differ:

- Windows programs reach the kernel through DLL functions, not a raw `syscall` number.
- C `long` is 4 bytes on Windows x64 (LLP64) but 8 bytes on Linux x86-64 (LP64). A `long` therefore converts with the dword form on Windows and the qword form on Linux. `long long` uses the qword form on both.

Which XMM registers a routine must preserve differs by platform too. That is deferred to the next unit, and nothing here depends on it.

#### Run it and compare (predict first, then check)

```bash
nasm -f elf64 fp_trace64.asm -o fp_trace64.o
ld fp_trace64.o -o fp_trace64
./fp_trace64; echo $?            # predicted: 10
objdump -d -M intel fp_trace64
gdb -q ./fp_trace64
```

Inside GDB, run `starti`, then `stepi` once per row of the trace and compare each time:

```
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) stepi
(gdb) x/i $pc
(gdb) p $xmm0.v2_double          # element 0 = lane 0, element 1 = lane 1
(gdb) p/x $xmm0.v2_int64         # raw IEEE-754 bit patterns
(gdb) p $eflags                  # GDB lists only set flags; after row 5 expect no CF, ZF, or PF
(gdb) p/x $rdi                   # after row 7
```

For the 32-bit build, use `nasm -f elf32` and `ld -m elf_i386`, and read `p $ebx` instead of `rdi`.

**Recognition aid in `objdump -d` bytes.** The prefix before opcode `0F 58` selects the flavor. None means `addps`, `66` means `addpd`, `F3` means `addss`, and `F2` means `addsd`. The same prefixes apply to the multiply, subtract, and divide opcodes. Packed forms come in a later unit.

#### The procedure, extracted

1. Draw one cell pair (lane 1 | lane 0) per XMM register involved, plus a flags cell and the GPRs.
2. Classify each instruction:
   - full 128-bit write (`movapd` load)
   - lane-0 write (`...sd`, `cvtsi2sd`, register-to-register `movsd`)
   - lane-0 load that zeroes lane 1 (`movsd` from memory)
   - flags-only (`ucomisd`)
   - GPR write (`cvttsd2si`)
3. Update only the cells that change and copy every other cell forward.
4. For a compare, map the relation to (ZF, PF, CF) with the table and read the jump from the matrix, not from intuition.
5. For a conversion, write the signed integer, truncate toward zero, and on x86-64 zero-extend a 32-bit result.
6. Verify the final row with GDB.

---

### Faded Example

Same procedure, partly filled in. Program (x86-64):

```nasm
default rel
global _start
section .data align=16
pa:  dq 2.5, 40.0
pb:  dq -4.75, 7.0
section .text
_start:
    movapd    xmm0, [pa]
    movapd    xmm1, [pb]
    addsd     xmm0, xmm1
    ucomisd   xmm1, xmm0
    jb        .less
    xor       edi, edi
    jmp       .done
.less:
    cvttsd2si edi, xmm0
.done:
    mov       eax, 60
    syscall
```

> [!question] Fill the `?` cells, then answer (a)–(c)
>
| # | Instruction | xmm0 L1 | xmm0 L0 | xmm1 L1 | xmm1 L0 | ZF PF CF | rdi |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `movapd xmm0,[pa]` | 40.0 | 2.5 | unknown | unknown | — | — |
| 2 | `movapd xmm1,[pb]` | 40.0 | 2.5 | 7.0 | ? | — | — |
| 3 | `addsd xmm0, xmm1` | ? | ? | ? | ? | — | — |
| 4 | `ucomisd xmm1, xmm0` | ? | ? | ? | ? | ? ? ? | — |
| 5 | `jb .less` | taken? |  |  |  |  | — |
| 6 | `cvttsd2si edi, xmm0` | ? | ? | ? | ? | ? ? ? | ? |
>
> (a) Which relation does step 4 report? (b) What is `rdi` in hex, and what does `echo $?` print? (c) If step 5 were `jl .less`, would it be taken?

> [!check]- Answer & Why
>
| # | xmm0 L1 | xmm0 L0 | xmm1 L1 | xmm1 L0 | ZF PF CF | rdi |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 40.0 | 2.5 | 7.0 | **−4.75** | — | — |
| 3 | 40.0 | **−2.25** | 7.0 | −4.75 | — | — |
| 4 | 40.0 | −2.25 | 7.0 | −4.75 | **0 0 1** | — |
| 5 | `jb`: **taken** (CF=1) |  |  |  | 0 0 1 | — |
| 6 | 40.0 | −2.25 | 7.0 | −4.75 | 0 0 1 | **`0x00000000FFFFFFFE`** |
>
> - **Step 3:** `addsd` changes only `xmm0` lane 0 (2.5 + (−4.75) = −2.25). `xmm0` lane 1 stays 40.0, and `xmm1` is entirely unchanged.
> - **(a) Step 4:** the left operand `xmm1` lane 0 is −4.75 and the right operand `xmm0` lane 0 is −2.25. So −4.75 < −2.25 and the relation is "less": ZF=0, PF=0, CF=1. Both values are negative, but the flags don't care about sign conventions. They report the floating-point order.
> - **(b) Step 6:** −2.25 truncates toward zero to −2, which is `0xFFFFFFFE` in 32 bits. Writing `edi` zeroes bits 63:32, giving `rdi = 0x00000000FFFFFFFE`. `exit` keeps only the low 8 bits, `0xFE`, so `echo $?` prints **254**.
> - **(c)** No. `ucomisd` forced SF = OF = 0, so `jl` (SF ≠ OF) is never taken.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Repair |
| --- | --- | --- |
| A NaN reaches `je`, `jb`, or `jbe` | The unordered pattern (ZF=PF=CF=1) satisfies those tests, so NaN looks "equal" or "below". `jne` is false for NaN, but C says `NaN != x` is true. | Test `jp` first. Or flip the operands and use `ja`/`jae`, which are false for NaN. For "not equal", use both `jne` and `jp`. |
| A signed Jcc follows `ucomisd` | SF = OF = 0 always. `jl` never fires, and `jg`/`jge` ignore the real relation. | Use the `JA`/`JB` family, the unsigned-flavored one, only. |
| Branching on the flags of `addsd`/`mulsd` | These write no EFLAGS. A `jz` after them tests an older instruction. | Compare explicitly: `pxor xmm1, xmm1` then `ucomisd xmm0, xmm1`. |
| A stale upper lane is used later | Lane 1 holds old data. A later `movapd [mem], xmm0` or a packed op carries that junk along. `cvtsi2sd` also formally depends on the register's old contents, so it can wait on an earlier writer. | Zero the register first with `pxor xmm0, xmm0`, or reload it with `movsd xmm0, [mem]`. |
| Suffix or width mismatch | `addss` on a `dq` double reads only its low 4 bytes, which is garbage as a float. `cvtsi2sd xmm0, qword [n]` where `n` is a `dd` reads 4 extra bytes and skips sign handling for the real value. | Match `SS`/`SD` to `float`/`double`, and match `dword`/`qword` to the declared integer width. |
| Out-of-range or NaN conversion | `cvttsd2si` yields "integer indefinite" (`0x80000000` for 32-bit). As an exit status, that looks like 0. | Compare against range limits first, or reject NaN with `jp`. |
| Large 64-bit integer to double | A double has 53 bits of significand, so integers above $2^{53}$ may round. A 32-bit source always converts exactly. | Know the range. Don't expect a round trip beyond $2^{53}$. |
| Unsigned 32-bit source | `cvtsi2sd` reads the integer as signed, so `0xFFFFFFFF` becomes −1.0. | On x86-64, a 32-bit `mov` already zero-extends into `rax`, so convert with the 64-bit form `cvtsi2sd xmm0, rax`. x86-32 has no 64-bit register for this and needs a different approach. |
| Division by zero | There is no fault: `1.0/0.0` gives $+\infty$ and `0.0/0.0` gives a NaN. This differs from integer `div`, which raises #DE. | Check the divisor yourself if the spec forbids infinity or NaN. |
| `movapd` on an address not a multiple of 16 | The instruction faults (ch07.it02). Scalar memory operands (`mulsd xmm0,[k]`) have no such rule. | Use `section .data align=16`, or use `movupd`. |

Two smaller notes. You may meet `comisd` in a disassembly: its flag outputs match `ucomisd`, and it differs only in how it reports a quiet NaN internally. Compilers that target the newer AVX instruction set emit `vaddsd`, which copies lane 1 from a *different* source register. This course assembles only the plain SSE2 forms.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: write it (x86-64, no looking back)  
> Write a standalone NASM `_start` for Linux x86-64. In `.data`: `total: dq 17.5` and `cnt: dd 5`. Compute `avg = total / (double)cnt`. If `avg` is **strictly above** 3.25, exit with the truncated integer of `avg * 10.0`. Otherwise exit with 1. Use `ucomisd` with `ja`, and use the 32-bit conversion form for `cnt`. Predict the `echo $?` result for the given data, then for `total = 16.0`. Then trace the lane values and flags by hand before running anything.

> [!check]- Answer & Why
>
> 
>
```nasm
default rel
global _start
section .data
total:  dq 17.5
cnt:    dd 5
k10:    dq 10.0
lim:    dq 3.25
section .text
_start:
    movsd     xmm0, [total]       ; [0.0 | 17.5]: a memory load zeroes lane 1
    pxor      xmm1, xmm1          ; zeroing idiom so cvtsi2sd has no stale lane
    cvtsi2sd  xmm1, dword [cnt]   ; xmm1 lane 0 = 5.0
    divsd     xmm0, xmm1          ; 17.5 / 5.0 = 3.5 (dst is the numerator)
    ucomisd   xmm0, [lim]         ; 3.5 vs 3.25: greater -> ZF=PF=CF=0
    ja        .big
    mov       edi, 1
    jmp       .done
.big:
    mulsd     xmm0, [k10]         ; 35.0
    cvttsd2si edi, xmm0           ; 35
.done:
    mov       eax, 60
    syscall
```
>
> **Predictions:** 17.5 / 5.0 = 3.5 and 3.5 > 3.25, so `ja` is taken and the status is 35. With `total = 16.0`, `avg` is about 3.2, which is below 3.25. `ucomisd` reports "less" (CF=1), `ja` is not taken, and the status is 1.
>
> **Why this shape:** `divsd xmm0, xmm1` computes `xmm0 ÷ xmm1`, so the numerator must be the destination. `ja` is the NaN-safe "greater" test. A `jl` here would never branch, whatever the data. The `pxor` is optional, since `divsd` reads only lane 0, but it shows the stale-lane repair from the failure table.

> [!question] Problem B: transfer
>
> 1. Port your solution to x86-32. Name every line or category of line that must change.
> 2. With `cnt = 0` and `total = 17.5`, predict `avg`, the three flags, and the exit status. Then do the same for `cnt = 0` and `total = 0.0`. Is either result a faithful implementation of the spec?

> [!check]- Answer & Why
>
> 1. **Remove** `default rel`, which is meaningless in 32-bit mode, and use plain `[sym]` operands. **Rename** the status register from `edi` to `ebx`. **Replace** the exit sequence `mov eax,60 / syscall` with `mov eax,1 / int 0x80`. Assemble with `-f elf32` and link with `ld -m elf_i386`. The XMM instructions themselves (`movsd`, `pxor`, `cvtsi2sd` dword, `divsd`, `ucomisd`, `mulsd`, `cvttsd2si` with a 32-bit destination) are unchanged.
> 2. **`cnt = 0`, `total = 17.5`:**
>    - `xmm1` is 0.0, and `divsd` gives $+\infty$ with no fault.
>    - `ucomisd` reports greater (0 0 0), so `ja` is taken.
>    - `mulsd` keeps $+\infty$, and `cvttsd2si` returns the "integer indefinite" value `0x80000000`.
>    - `exit` keeps the low 8 bits, which are `0x00`, so `echo $?` prints **0**.
>    - The spec wanted 35 or 1, but the program reports 0, which looks like success. This is a silent wrong result.
>
>    **`cnt = 0`, `total = 0.0`:**
>
>    - `0.0 / 0.0` is a NaN, and `ucomisd` reports unordered (ZF=PF=CF=1).
>    - `ja` is false for NaN, so the program takes the "otherwise" path and exits with **1**.
>    - This behavior is acceptable only because the author chose `ja`.
>
>    Neither case divides by zero in the integer sense, so there is no #DE. The spec should define `cnt = 0` and the program should check for it.

---

### Retention Anchors

**Decision triggers**

- A mnemonic ending `sd` or `ss`, or `cvtsi2sd`: **only lane 0 of the destination changes.** Copy lane 1 forward untouched.
- C cast `(double)int` becomes `cvtsi2sd`, with the width taken from the integer's C type. C cast `(int)double` becomes `cvttsd2si` (truncate toward zero).
- Float comparison: `ucomisd a, b`, then use only `ja`/`jae`/`jb`/`jbe`/`je`/`jne`/`jp`. Never use `jl`/`jg`.
- Writing "a < b" safely: swap the operands and use `ja`.

**Invariants**

- An `SD` scalar op preserves bits 127:64 of the destination. An `SS` op preserves bits 127:32.
- Arithmetic and conversions never set flags. Only compares do. `ucomisd` writes ZF/PF/CF, always clears SF/OF/AF, and changes no XMM register.
- The three non-trivial `ucomisd` patterns (greater, less, equal) are `000`, `001`, `100` in ZF PF CF order. Unordered is `111`.
- On x86-64, `cvttsd2si r32, ...` zero-extends into the 64-bit register. On x86-32 the same instruction writes the whole register.

**Common error traps**

| Trap | Fix |
| --- | --- |
| Expecting `addsd` to clear or sum lane 1 | It does neither. Use the lane-trace table. |
| Reading `jl` as "less than" after `ucomisd` | It never fires there. Use `jb` (CF=1), and note that `jb` also fires for NaN. |
| Treating NaN as ordinary in `je`/`jb`/`jbe` | Insert a `jp` check first. |
| Assuming `cvttsd2si` rounds | It truncates toward zero. 3.99 gives 3 and −3.99 gives −3. |
| Forgetting `exit` keeps 8 bits | Both `0x80000000` and 256 look like 0 in `echo $?`. |
| Reversed `subsd`/`divsd` operands | Intel: `dst ← dst op src`. AT&T writes the same operation as `subsd %src, %dst`. |
