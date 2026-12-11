## SSE2 Data Movement: MOVD/MOVQ, MOVSS/MOVSD, and Aligned versus Unaligned Moves

### Advance Organizer

**Goal.** Predict, lane by lane, what every XMM move leaves in the destination register. Predict which moves fault from the operand's address. Write clean moves in NASM and confirm them in GDB.

**Refreshers.**

- *ch07.it01:* an XMM register is 128 bits, viewed as 4 dwords/floats or 2 qwords/doubles, and lane 0 is the lowest.
- *ch02.it02:* brackets mean a memory access, and an instruction has at most one memory operand.
- *ch06.it05:* RSP is 0 mod 16 just before a `call`, and the pushed return address makes it 8 mod 16 on entry to the callee.

**Terms used below.**

- **Scalar:** one value living in lane 0, with the other lanes not part of the value.
- **Packed:** the whole 16 bytes treated as several values.
- **Upper lanes:** the lanes above the ones an instruction names.
- **Merge:** replace part of a register and keep the old value of the rest.
- **Fault:** the CPU refuses to finish the instruction and the kernel kills the program. On Linux this arrives as `SIGSEGV`.

**The procedure ("Move Audit").** For any XMM move, answer three questions in order:

1. Which bits does it write?
2. What happens to the bits it does not write (zeroed, or kept)?
3. If a 128-bit memory operand is involved, what is `address mod 16`, and is the instruction one of the aligned forms?

**When it applies.** Use it whenever data crosses between integer registers, XMM registers, and memory. It also applies when a crash lands on a `movaps`.

> [!question] Entry Prediction  
> Assume these starting values, written as dword lanes (d3 d2 d1 d0, highest lane on the left):
>
> - `xmm0 = (A3A3A3A3, A2A2A2A2, A1A1A1A1, A0A0A0A0)`
> - `xmm1 = (B3B3B3B3, B2B2B2B2, B1B1B1B1, B0B0B0B0)`
>
> The data section starts on a 16-byte boundary at address B:
>
> 
>
```nasm
section .data align=16
pad:  dd 0                    ; at B
one:  dd 0x3F800000           ; at B+4   (1.0f)
      dd 0, 0, 0              ; keeps a 16-byte read in bounds
```
>
> Execute in order:
>
> 
>
```nasm
movss  xmm0, [one]      ; (a)
movss  xmm1, xmm0       ; (b)
movaps xmm2, [one]      ; (c)
```
>
> Predict xmm0 after (a), xmm1 after (b), and what (c) does.

> [!check]- Answer & Why
>
> - **(a)** `xmm0 = (0, 0, 0, 3F800000)`. A `movss` that loads from *memory* writes lane 0 and zeroes bits 127:32, so the old `A3A3…A1A1…` vanish.
> - **(b)** `xmm1 = (B3B3B3B3, B2B2B2B2, B1B1B1B1, 3F800000)`. A `movss` between two *registers* replaces only lane 0 and keeps the rest.
> - **(c)** The program crashes with `SIGSEGV`. `one` is at B+4, so `address mod 16 = 4`, and `movaps` requires 0. The fault is raised before any lane of `xmm2` changes, and RIP still points at the `movaps`.
>
> Naive readings fail in two places. "Every move copies all 128 bits" gets (a) and (b) wrong. "`movaps` is just a faster `movups`" misses (c).

---

### Conceptual Why + Worked Example

#### Worked Example 1: lane by lane (x86-64, Linux)

Concrete first: one program, 13 instructions, every lane predicted by hand.

```nasm
; lanes64.asm
; nasm -f elf64 -g -F dwarf lanes64.asm -o lanes64.o && ld lanes64.o -o lanes64
default rel
global _start

section .data align=16
vals:   dd 0x11111111, 0x22222222, 0x33333333, 0x44444444  ; first dword = lane 0
onef:   dd 0x3F800000              ; 1.0f
        dd 0                       ; padding
twod:   dq 0x4000000000000000      ; 2.0 as a double

section .text
_start:
    movdqa xmm0, [vals]            ;  1  aligned 16-byte load (vals is 16-aligned)
    movss  xmm1, [onef]            ;  2
    movss  xmm0, xmm1              ;  3
    mov    rax, 0x1122334455667788 ;  4
    movq   xmm2, rax               ;  5
    movd   xmm3, eax               ;  6
    movdqa xmm4, [vals]            ;  7
    movsd  xmm5, [twod]            ;  8
    movsd  xmm4, xmm5              ;  9
    movdqa xmm6, [vals]            ; 10
    movq   xmm6, xmm5              ; 11
    movd   ecx, xmm2               ; 12
    movq   rdx, xmm2               ; 13
    mov    eax, 60                 ; exit(0)
    xor    edi, edi
    syscall
```

Hand trace. Columns are dword lanes from highest (d3) to lowest (d0).

| # | Register written | d3 | d2 | d1 | d0 | Causal rationale |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | xmm0 | 44444444 | 33333333 | 22222222 | 11111111 | Little-endian: the dword at the lowest address is lane 0. |
| 2 | xmm1 | 0 | 0 | 0 | 3F800000 | Memory source: bits 127:32 zeroed. |
| 3 | xmm0 | 44444444 | 33333333 | 22222222 | 3F800000 | Register source: only lane 0 replaced. |
| 4 | rax |  |  |  |  | `rax = 0x1122334455667788` (full `mov r64, imm64`). |
| 5 | xmm2 | 0 | 0 | 11223344 | 55667788 | `movq` from a GPR: 64 bits in, bits 127:64 zeroed. |
| 6 | xmm3 | 0 | 0 | 0 | 55667788 | `movd` takes only EAX; bits 127:32 zeroed. |
| 7 | xmm4 | 44444444 | 33333333 | 22222222 | 11111111 | Setup with nonzero upper lanes. |
| 8 | xmm5 | 0 | 0 | 40000000 | 00000000 | The double 2.0 is `0x40000000_00000000`, so d1 holds its upper half. Upper qword zeroed. |
| 9 | xmm4 | 44444444 | 33333333 | 40000000 | 00000000 | **Merge**: low qword replaced, upper qword kept. |
| 10 | xmm6 | 44444444 | 33333333 | 22222222 | 11111111 | Setup again. |
| 11 | xmm6 | 0 | 0 | 40000000 | 00000000 | `movq xmm,xmm`: low 64 copied, upper 64 **zeroed**. |
| 12 | ecx |  |  |  |  | `ecx = 55667788`, and `rcx = 0x0000000055667788` (a 32-bit write zeroes bits 63:32). |
| 13 | rdx |  |  |  |  | `rdx = 0x1122334455667788`. |

> [!warning] Misconception refuted: "MOVSD between two XMM registers copies all 128 bits"  
> Row 9 is the counterexample. After `movsd xmm4, xmm5`, lanes d3 and d2 still hold `44444444` and `33333333`. Only the low 64 bits moved. Row 11 shows the opposite behavior from a *different mnemonic*: `movq xmm6, xmm5` zeroes the upper half. The two instructions are not interchangeable.

**Predict-run-compare in GDB.** Run these and compare against the table. Nothing here is copied output.

```text
gdb -q ./lanes64
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) stepi 9                    # executes instructions 1..9
(gdb) p/x $xmm4.v4_int32         # lane 0 prints FIRST
(gdb) p/x $xmm4.v2_int64
(gdb) p $xmm5.v2_double          # the 2.0 should appear in lane 0
(gdb) stepi 4                    # now through instruction 13
(gdb) p/x $rcx
(gdb) p/x $rdx
```

GDB prints lane arrays with **lane 0 first**, the reverse of the d3…d0 order in the table. The field names (`v4_int32`, `v2_double`, …) vary slightly by GDB version, so list them with `p $xmm4`.

---

#### From the trace to the rules

```mermaid
flowchart TD
    S["Destination is an XMM register"] --> K{"What is the source?"}
    K -->|"memory via movss, movsd, movd, movq"| L["LOAD: every bit above the moved width is ZEROED"]
    K -->|"GPR via movd or movq"| G["TRANSFER: value zero-extended into the XMM register"]
    K -->|"XMM via movss or movsd"| M["MERGE: only the low 32 or 64 bits replaced, the rest KEPT"]
    K -->|"XMM via movq"| Z["COPY low 64 bits, upper 64 bits ZEROED"]
```

| Form | Bits written | Rest of the destination XMM |
| --- | --- | --- |
| `movd xmm, r/m32` | 31:0 | zeroed |
| `movq xmm, r/m64` (GPR source: **x86-64 only**) | 63:0 | zeroed |
| `movq xmm, xmm` | 63:0 | zeroed |
| `movss xmm, m32` / `movsd xmm, m64` | 31:0 / 63:0 | zeroed |
| `movss xmm, xmm` / `movsd xmm, xmm` | 31:0 / 63:0 | **kept** |
| `movd r/m32, xmm`, `movq r/m64, xmm`, `movss m32, xmm`, `movsd m64, xmm` | stores the low 32 / 64 bits | source XMM unchanged |

**Why this split.** These are *design facts*, not derivable laws, so memorize the table. A close analogy from earlier units helps. The load forms behave like `mov eax, [m]` in 64-bit mode, which zero-extends the whole register. The register-to-register `movss`/`movsd` behave like `mov al, bl`, which merges into the old value (ch02.it06). One mnemonic gives two behaviors because the source operand kind picks the encoding. `movss` is opcode bytes `F3 0F 10` in both cases, and the ModRM byte's top two bits say "memory" or "register". Check this by comparing instructions 2 and 3 in `objdump -d -M intel lanes64`.

[Inference] A plausible reason loads zero the upper lanes is that the CPU does not need to wait for the register's old value. For correctness it does not matter. What matters is that you know which lanes are defined afterward.

---

#### Intel versus AT&T lens, and x86-32 versus x86-64

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `movd xmm3, eax` | `movd %eax, %xmm3` |
| `movq xmm2, rax` | `movq %rax, %xmm2` |
| `movss xmm1, [onef]` | `movss onef(%rip), %xmm1` (x86-32: `movss onef, %xmm1`) |
| `movsd xmm4, xmm5` | `movsd %xmm5, %xmm4` |
| `movaps [rsp], xmm0` | `movaps %xmm0, (%rsp)` |

Source comes first in AT&T. There is no `b/w/l/q` suffix, because the mnemonic (`movss` = 4 bytes, `movsd` = 8, `movd`/`movq`) already fixes the width.

| Topic | x86-32 (`-f elf32`, `ld -m elf_i386`) | x86-64 (`-f elf64`) |
| --- | --- | --- |
| Visible XMM registers | XMM0–XMM7 | XMM0–XMM15 |
| GPR ↔ XMM, 64 bits | **No `movq xmm, r64`** (NASM reports an invalid operand combination). Use `movq xmm, [mem]`, or `movd` for 32 bits. | `movq xmm, rax` / `movq rax, xmm` |
| `movd r32, xmm` | writes EAX etc. | also zeroes bits 63:32 of the 64-bit register |
| Data symbol | `[vals]` absolute | `default rel` → `[vals]` RIP-relative |
| Exit | `mov eax,1; xor ebx,ebx; int 0x80` | `mov eax,60; xor edi,edi; syscall` |

> [!note] Windows x64 contrast  
> The instruction semantics above are architectural and identical on Windows x64. Only the packaging changes: assemble with `nasm -f win64`, and `section .data align=16` has the same meaning. The stack rule below is also the same: RSP is 8 mod 16 on entry to a callee. The caller's 32-byte shadow space is a multiple of 16, so it does not change the mod-16 arithmetic.

---

#### Worked Example 2: aligned versus unaligned (x86-64)

Concrete first: a four-instruction program built to crash on the last line.

```nasm
; align64.asm
; nasm -f elf64 -g -F dwarf align64.asm -o align64.o && ld align64.o -o align64
default rel
global _start

section .data align=16
buf:    dd 1, 2, 3, 4, 5, 6, 7, 8      ; 32 bytes; buf's address B is a multiple of 16

section .text
_start:
    movaps xmm0, [buf]                 ; A1: B     -> B mod 16 = 0
    movaps xmm1, [buf+16]              ; A2: B+16  -> mod 16 = 0
    movups xmm2, [buf+4]               ; A3: B+4   -> mod 16 = 4, unaligned form
    movaps xmm3, [buf+4]               ; A4: B+4   -> mod 16 = 4, aligned form
    mov    eax, 60
    xor    edi, edi
    syscall
```

| Step | Effective address mod 16 | Instruction class | Result |
| --- | --- | --- | --- |
| A1 | 0 | aligned | OK: `xmm0 = (4, 3, 2, 1)` |
| A2 | 0 | aligned | OK: `xmm1 = (8, 7, 6, 5)` |
| A3 | 4 | **unaligned** | OK: `xmm2 = (5, 4, 3, 2)`, since `buf+4` holds the value 2 |
| A4 | 4 | aligned | **Fault** (`#GP`, shown as `SIGSEGV`); `xmm3` unchanged, RIP = address of A4 |

**The audit in three steps:**

1. Write the effective address as `B + k`, where B comes from `section .data align=16`.
2. Take `(B + k) mod 16 = k mod 16`.
3. If the mnemonic is `movaps`/`movdqa` and the result is nonzero, it faults. `movups`/`movdqu` never fault on alignment.

```text
(gdb) run                          # stops at A4 with SIGSEGV
(gdb) x/i $pc                      # shows the faulting aligned move
(gdb) p/x &buf                     # B; predict: low hex digit 0
(gdb) p ((long)&buf + 4) % 16      # predict: 4
```

On Linux a `#GP` fault typically reports no useful fault address (`p $_siginfo` usually shows a zero `si_addr`), so do not conclude "null pointer". Instead, check that the memory is readable (`x/16xb`) and compute the address mod 16.

> [!warning] Misconception refuted: "MOVAPS and MOVUPS differ only in speed"  
> They differ in *behavior*. The aligned form is a promise that the address is a multiple of 16, and breaking it is a crash. [Inference] On recent cores `movups` at an address that happens to be aligned costs little or nothing extra, but this is microarchitecture-dependent. The speed difference is a side issue. The fault is the rule. `movaps` (float-oriented) and `movdqa` (integer-oriented) fault identically.

Scalar and GPR transfers (`movd`, `movq`, `movss`, `movsd`) touch only 4 or 8 bytes and have **no** 16-byte alignment requirement.

---

#### Stack operands and the spiral back to ch06.it05

A local vector slot on the stack is just memory, so the same audit applies. The only new work is tracking RSP mod 16.

```nasm
zero16_bad:                       ; called from C: RSP mod 16 = 8 on entry
    sub    rsp, 16                ; 8 - 16 = -8  -> mod 16 = 8
    xorps  xmm0, xmm0
    movaps [rsp], xmm0            ; FAULT: address mod 16 = 8
    add    rsp, 16
    ret

zero16_ok:
    sub    rsp, 24                ; 8 - 24 = -16 -> mod 16 = 0
    xorps  xmm0, xmm0
    movaps [rsp], xmm0            ; OK
    add    rsp, 24
    ret
```

| Context | RSP/ESP mod 16 on entry |
| --- | --- |
| x86-64 System V | 8 |
| x86-64 Windows x64 | 8 |
| x86-32 cdecl (modern GCC assumption: caller kept ESP 16-aligned at its `call`) | 12 |

---

#### Zeroing idioms and `align 16`

To clear a whole XMM register, use a self-xor.

| Spelling | Bytes (confirm with `objdump -d -M intel`) | Effect |
| --- | --- | --- |
| `xorps xmm0, xmm0` | `0F 57 C0` (3 bytes) | all 128 bits zero |
| `pxor xmm0, xmm0` | `66 0F EF C0` (4 bytes) | all 128 bits zero |

Both are the XMM analog of `xor eax, eax`. They need no immediate, because XMM instructions have no immediate-load form. For float and double, `+0.0` is the all-zero bit pattern (ch07.it01), so this also loads `0.0`. [Inference] Recent CPUs recognize the idiom and skip waiting on the old register value. This is a performance detail, not something correctness depends on. It is also a way to guarantee clean upper lanes before a register-to-register `movss`: `xorps xmm0,xmm0` then `movss xmm0,xmm1` gives `(0,0,0,x)`.

**Aligning data.** `align 16` pads the *offset within the section*. It guarantees a runtime address only if the *section itself* starts on a 16-byte boundary.

- ELF output from NASM defaults `.data` and `.bss` to 4-byte alignment.
- Write `section .data align=16` (or `section .bss align=16`), then place `align 16, db 0` (or `alignb 16` in `.bss`) before each vector variable.
- Verify with `objdump -h file`: the `Algn` column should read `2**4` for that section.

---

### Faded Example

> [!question] Faded Example A: trace the lanes (x86-64)  
> Starting state: `xmm0 = (A3A3A3A3, A2A2A2A2, A1A1A1A1, A0A0A0A0)`, `xmm2 = (C3C3C3C3, C2C2C2C2, C1C1C1C1, C0C0C0C0)`. Memory: `mem: dd 7, 9`.
>
> 
>
```nasm
mov    eax, 0xFFFFFFFE
movd   xmm1, eax        ; S1
movsd  xmm0, [mem]      ; S2
movss  xmm0, xmm1       ; S3
movq   xmm2, xmm0       ; S4
```
>
| Step | Register | d3 | d2 | d1 | d0 | Reason |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | xmm1 | 0 | 0 | 0 | FFFFFFFE | `movd` zero-extends (given) |
| S2 | xmm0 | ? | ? | ? | ? | ? |
| S3 | xmm0 | ? | ? | ? | ? | ? |
| S4 | xmm2 | ? | ? | ? | ? | ? |
>
> Then answer: which step destroyed the original `A3A3A3A3` and `A2A2A2A2` lanes, and which different instruction form would have kept them?

> [!check]- Answer & Why
>
> - **S2:** `xmm0 = (0, 0, 9, 7)`. The qword at `mem` is `9:7` as two dwords, with 7 at the lower address, so lane 0 = 7 and lane 1 = 9. A memory load zeroes bits 127:64.
> - **S3:** `xmm0 = (0, 0, 9, FFFFFFFE)`. Register-to-register `movss` merges: only lane 0 is replaced, and lane 1 keeps its 9.
> - **S4:** `xmm2 = (0, 0, 9, FFFFFFFE)`. `movq xmm,xmm` copies the low 64 bits and zeroes the upper 64. The old `C3…C0` values are gone.
> - **Which step destroyed A3/A2:** S2, the memory load. A register-source form such as `movsd xmm0, xmm7` would have kept the upper two dwords.

> [!question] Faded Example B: stack alignment on x86-32  
> x86-32 cdecl, with the caller having kept ESP 16-aligned at its `call`, so ESP mod 16 = 12 on entry.
>
> 
>
```nasm
clear16_32:
    push   ebx              ; ESP mod 16 = 8   (given)
    sub    esp, 16          ; ESP mod 16 = ?
    xorps  xmm0, xmm0
    movaps [esp], xmm0      ; faults?  ?
    add    esp, 16
    pop    ebx
    ret
```
>
> (1) Fill in the ESP mod 16 after `sub` and say whether the `movaps` faults. (2) Choose a replacement `sub esp, N` with N ≥ 16 that makes `[esp]` aligned. (3) Say which GDB command at the fault confirms your diagnosis.

> [!check]- Answer & Why
>
> 1. After `sub esp, 16`: 8 − 16 = −8, so ESP mod 16 = 8. The address is not a multiple of 16, so the `movaps` **faults**.
> 2. N must satisfy 8 − N ≡ 0 (mod 16), so N ≡ 8 (mod 16). N = 8 is too small to hold 16 bytes, so use **N = 24** (8 − 24 = −16 ≡ 0). Restore with `add esp, 24`. Alternatively use `movups` and keep N = 16.
> 3. At the `SIGSEGV`, `x/i $pc` shows the aligned move, and `p $esp % 16` should print 8. That separates an alignment fault from a bad pointer.

---

### Boundary Conditions & Failure Modes

| Symptom | Likely cause | First check |
| --- | --- | --- |
| `SIGSEGV` on a `movaps`/`movdqa` with a readable address | Effective address not ≡ 0 mod 16 | `x/i $pc`, then compute the address mod 16 |
| Same crash only on some runs or some inputs | Pointer from a caller or array offset has unknown alignment | Switch to `movups`/`movdqu` |
| Crash inside a function that used `sub rsp, 16` for a vector slot | Entry RSP is 8 mod 16; the frame size must be 8 mod 16 (24, 40, …) | `p $rsp % 16` at the faulting instruction |
| `movss xmm0, [twod]` yields `0.0` for a double `2.0` | `movss` read only the low 4 bytes of the double | Use `movsd` for doubles |
| 16-byte store writes junk into memory | Lane 0 was set by a register `movss`, leaving stale upper lanes | `xorps` first, or load from memory |
| NASM rejects `movq xmm0, rax` | Assembling as x86-32 | Use `movd` or a memory source |
| Aligned moves fault although you wrote `align 16` | Section alignment is only 4 | `objdump -h`, then `section .data align=16` |

**Other rules and pitfalls.**

- Other legacy-SSE instructions with a 128-bit memory operand, such as `pxor xmm0, [m]`, also require 16-byte alignment, not just the `mova*` moves. Load unknown-alignment data into a register with `movups`/`movdqu` first. VEX-encoded AVX forms relax this, but that is recognition only here.
- **Red zone (spiral, System V only).** A *leaf* function may use `movaps [rsp-24], xmm0` without a `sub rsp`. At entry RSP is 8 mod 16, so RSP−24 is 0 mod 16, and the slot sits inside the 128-byte red zone. On Windows x64 there is no red zone, so this is unsafe there. Allocate with `sub rsp, N` first.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Write, in NASM for x86-64 System V, a leaf routine `void lane0_store(const float *p, float *out)` with `RDI = p`, `RSI = out`. It must set `out[0] = *p` and `out[1..3] = 0.0f`, using only the moves from this unit. Both pointers may be unaligned and your code must never fault for alignment. XMM0 is free as scratch here, because the caller is our own harness.
>
> Then predict the output of this harness before running it:
>
> 
>
```c
/* drv.c */
#include <stdio.h>
void lane0_store(const float *p, float *out);
int main(void) {
    float src[2] = {1.5f, 9.0f};
    _Alignas(16) float out[8] = {7,7,7,7,7,7,7,7};
    lane0_store(src + 1, out + 1);          /* out+1 is 4 mod 16 */
    for (int i = 0; i < 8; i++) printf("%g ", out[i]);
    putchar('\n');
    return 0;
}
```
>
> Build with: `nasm -f elf64 lane0.asm -o lane0.o && gcc -no-pie drv.c lane0.o -o drv && ./drv`.

> [!check]- Answer & Why
>
> 
>
```nasm
global lane0_store
section .text
lane0_store:
    movss  xmm0, [rdi]       ; memory load: lanes 3..1 zeroed automatically
    movups [rsi], xmm0       ; 16-byte store with no alignment requirement
    ret
section .note.GNU-stack noalloc noexec nowrite progbits
```
>
> - The `movss` load zeroes lanes 1–3, so no `xorps` is needed. A register-source `movss` would have needed one.
> - `movups` is required for the store because `out+1` is 4 mod 16. `movaps [rsi], xmm0` would fault.
> - The routine uses no stack, so there is no RSP alignment concern. Only RDI, RSI, and XMM0 are touched.
> - Hand-predicted harness output: `7 9 0 0 0 7 7 7`. The four floats `9, 0, 0, 0` land on `out[1..4]`, and the other elements keep their 7s.

> [!question] Transfer case (x86-32 variant plus an unseen trace)  
> **Part 1.** Port `lane0_store` to x86-32 cdecl (`p` at `[esp+4]`, `out` at `[esp+8]` on entry, no frame pointer). Use only scratch registers EAX, ECX, EDX.
>
> **Part 2.** An unseen routine is entered on x86-64 System V (RSP ≡ 8 mod 16):
>
> 
>
```nasm
sub    rsp, 24
mov    rax, 0x3FF0000000000000     ; 1.0 as a double
movq   xmm0, rax
movaps [rsp], xmm0                 ; (1)
movsd  xmm1, [rsp]                 ; (2)
movss  xmm1, [rsp+4]               ; (3)
movd   ecx, xmm1                   ; (4)
```
>
> Does anything fault? Give `xmm1` (d3 d2 d1 d0) and `rcx` after (4). What changes if `sub rsp, 24` becomes `sub rsp, 16`?

> [!check]- Answer & Why  
> **Part 1:**
>
> 
>
```nasm
global lane0_store
section .text
lane0_store:
    mov    eax, [esp+4]      ; p   (return address is at [esp])
    mov    edx, [esp+8]      ; out
    movss  xmm0, [eax]
    movups [edx], xmm0
    ret
section .note.GNU-stack noalloc noexec nowrite progbits
```
>
> Arguments are pushed right-to-left, so the first argument is nearest the return address. The caller removes them. Build with `nasm -f elf32` and `gcc -m32 -no-pie drv.c lane0_32.o -o drv32`, which needs 32-bit libraries in the VM. The harness output should be the same.
>
> **Part 2:**
>
> - **Alignment:** 8 − 24 = −16 ≡ 0 (mod 16), so `[rsp]` is aligned and (1) does not fault.
> - **(1):** `xmm0 = (0, 0, 3FF00000, 00000000)`, stored as bytes `00 00 00 00 00 00 F0 3F …`.
> - **(2):** the qword at `[rsp]` is `0x3FF0000000000000`, so `xmm1 = (0, 0, 3FF00000, 0)`.
> - **(3):** the dword at `[rsp+4]` is `0x3FF00000`. A memory load zeroes bits 127:32, so `xmm1 = (0, 0, 0, 3FF00000)`. The d1 value from (2) is wiped out.
> - **(4):** `ecx = 0x3FF00000`, so `rcx = 0x000000003FF00000`.
> - With `sub rsp, 16`, RSP ≡ 8 (mod 16), so (1) faults.

---

### Retention Anchors

**Decision triggers**

- Data moves between the integer registers and XMM → `movd` (32 bits) or `movq` (64 bits; GPR form is x86-64 only).
- You need a clean `(0,0,0,x)` or `(0,x)` in lane 0 → load from memory, or `xorps xmm,xmm` first when the source is a register.
- You want only the low lane to change and the rest to survive → register-source `movss`/`movsd`.
- The address alignment is not provable → `movups`/`movdqu`, never `movaps`/`movdqa`.
- You need to clear a whole register → `xorps xmm,xmm` (shorter) or `pxor xmm,xmm`.

**Invariants**

- A memory source always zeroes the upper bits of an XMM destination, and a register-source `movss`/`movsd` never does.
- `movq xmm,xmm` zeroes bits 127:64, so it is not a stand-in for `movsd`.
- `movaps`/`movdqa` fault unless the effective address is ≡ 0 mod 16. The fault shows as `SIGSEGV` with RIP on the instruction.
- Entry RSP mod 16: 8 on x86-64 (System V and Windows), 12 on x86-32 under the modern 16-byte-call convention. Frame sizes must correct for that.
- `align 16` works only when the section's own alignment is at least 16 (`section … align=16`, checked with `objdump -h`).

**Common error traps**

- Treating `movsd xmm,xmm` as a 128-bit copy.
- Reading GDB's `v4_int32` as high-to-low. It lists lane 0 first.
- Using `movss` on a double, or `movd` on a 64-bit value, and silently losing the upper half.
- Diagnosing a `movaps` crash as a null pointer because `si_addr` is zero.
- Using `sub rsp, 16` as a vector slot in a function entered with RSP ≡ 8 (mod 16).

**Next unit.** ch07.it03 (Scalar Floating-Point Arithmetic, Conversion, and Comparison) works on the lane-0 values you now know how to place. The merge-versus-zero rules from this unit decide what the other lanes contain while it does.
