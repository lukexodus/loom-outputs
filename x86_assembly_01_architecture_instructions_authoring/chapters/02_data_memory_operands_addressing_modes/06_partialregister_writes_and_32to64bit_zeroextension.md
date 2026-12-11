## Partial-Register Writes and 32-to-64-bit Zero-Extension

### Advance Organizer

**Where this fits.** Chapter 2 is about getting data into and out of registers correctly. You already know that AL, AX, EAX, and RAX are overlapping windows onto one storage location (ch01.it02). You also know the widening moves MOVZX, MOVSX, and MOVSXD, which fill the upper bits of a wider register on purpose (ch02.it05).

**The problem this unit solves.** An instruction that writes through a narrow window names only some of the register's bits. Something must happen to the bits outside the window, and the answer depends on the window's width and the CPU mode. Get it wrong and a "clean" register carries stale bytes from earlier code. Those stale bytes turn into wrong array indexes, wrong addresses, and wrong comparisons later.

**Three things you will be able to do:**

- Predict the whole 32- or 64-bit register after any sequence of 8-, 16-, 32-, and 64-bit writes in either mode.
- Explain why `mov eax, ebx` behaves differently in x86-32 and x86-64.
- Choose the shortest correct zeroing idiom.

Chapter 3 starts arithmetic. Every arithmetic result lands in a register with a width, so this unit's rules decide what ends up in the upper bytes of those results.

---

> [!question] Entry Prediction  
> Commit to an answer before reading further. This is x86-64 on Linux:
>
> 
>
```nasm
mov rax, 0xFFFFFFFFFFFFFFFF
mov al,  0x00
mov rbx, 0xFFFFFFFFFFFFFFFF
mov ebx, 0x00000001
```
>
> Write RAX and RBX as 16-hex-digit values.

> [!check]- Answer & Why  
> **RAX = `0xFFFFFFFFFFFFFF00`** and **RBX = `0x0000000000000001`**.
>
> - `mov al, 0x00` replaces only the lowest byte. The other 7 bytes keep their old value of `FF`.
> - `mov ebx, 1` writes the low 32 bits, and the CPU also forces bits 63:32 to zero.
>
> The two instructions look similar, but they follow different rules. Learning when each rule applies is the whole unit.

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario.** Picture RAX as a row of 8 mailboxes, one byte each. Mailbox B0 is on the right, and the label on the box is the byte position. A write instruction hands a clerk some bytes to put into the right-hand end of the row.

- Handed 1 or 2 bytes (AL, AX), the clerk swaps only those mailboxes and touches nothing else.
- Handed 4 bytes (EAX) in 64-bit mode, the clerk swaps those four mailboxes and also empties the left four.

**Representational view.**

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 195" role="img" font-family="monospace" font-size="13">  
<title>(svg_diagram) Byte lanes of RAX and which lanes each destination width writes</title>  
<g fill="`#eef2f7`" stroke="#445" stroke-width="1">  
<rect x="40" y="8" width="70" height="24" /><rect x="110" y="8" width="70" height="24" /><rect x="180" y="8" width="70" height="24" /><rect x="250" y="8" width="70" height="24" /><rect x="320" y="8" width="70" height="24" /><rect x="390" y="8" width="70" height="24" /><rect x="460" y="8" width="70" height="24" /><rect x="530" y="8" width="70" height="24" />  
</g>  
<g fill="#111" text-anchor="middle">  
<text x="75" y="25">B7</text><text x="145" y="25">B6</text><text x="215" y="25">B5</text><text x="285" y="25">B4</text><text x="355" y="25">B3</text><text x="425" y="25">B2</text><text x="495" y="25">B1</text><text x="565" y="25">B0</text>  
</g>  
<rect x="40" y="42" width="560" height="26" fill="`#cfe3ff`" stroke="#345" />  
<text x="320" y="60" text-anchor="middle" fill="#111">RAX (64-bit write: all 8 bytes replaced)</text>  
<rect x="40" y="76" width="280" height="26" fill="`#ffd9d9`" stroke="#a33" stroke-dasharray="5 3" />  
<text x="180" y="94" text-anchor="middle" fill="#111">B7..B4 forced to 00</text>  
<rect x="320" y="76" width="280" height="26" fill="`#cfe3ff`" stroke="#345" />  
<text x="460" y="94" text-anchor="middle" fill="#111">EAX (x86-64 only: zeroing)</text>  
<rect x="40" y="110" width="420" height="26" fill="`#eeeeee`" stroke="#777" stroke-dasharray="5 3" />  
<text x="250" y="128" text-anchor="middle" fill="#111">B7..B2 keep old values (merge)</text>  
<rect x="460" y="110" width="140" height="26" fill="`#cfe3ff`" stroke="#345" />  
<text x="530" y="128" text-anchor="middle" fill="#111">AX</text>  
<rect x="40" y="144" width="420" height="26" fill="`#eeeeee`" stroke="#777" stroke-dasharray="5 3" />  
<text x="250" y="162" text-anchor="middle" fill="#111">other bytes keep old values (merge)</text>  
<rect x="460" y="144" width="70" height="26" fill="`#cfe3ff`" stroke="#345" />  
<text x="495" y="162" text-anchor="middle" fill="#111">AH</text>  
<rect x="530" y="144" width="70" height="26" fill="`#cfe3ff`" stroke="#345" />  
<text x="565" y="162" text-anchor="middle" fill="#111">AL</text>  
<text x="320" y="188" text-anchor="middle" fill="#111" font-size="11">blue = bytes written · pink = forced to 0 · grey = left alone</text>  
</svg>

**Abstract rule.** The destination's width decides what happens to the rest of the register:

| Destination width | x86-32 | x86-64 |
| --- | --- | --- |
| 8 bit (AL, AH, BL, …; also SIL, DIL, R8B… in 64-bit) | **Merge:** only those 8 bits change | **Merge** |
| 16 bit (AX, BX, …; R8W…) | **Merge** | **Merge** |
| 32 bit (EAX, …; R8D…) | Whole register, since there is no upper half | Write bits 31:0 and **zero bits 63:32** |
| 64 bit (RAX, …) | not available | Whole register |

For a 64-bit register $R$ and a new value $v$ of $n$ bits, the rules are:

$$
R' = \left\lfloor \tfrac{R}{2^{n}} \right\rfloor \cdot 2^{n} + v \quad (n = 8 \text{ or } 16, \text{ merge}) \qquad R' = v \quad (n = 32 \text{ in x86-64, or } n = 64)
$$

The merge formula applies to AL and AX. A write to AH replaces bits 15:8 and keeps everything else.

### Worked Example: Tracing Five Writes by Hand

Here is the program for x86-64 Linux:

```nasm
; zext64.asm   (x86-64, Linux)
global _start
section .text
_start:
    mov rax, 0x1122334455667788   ; 1
    mov al,  0xAA                 ; 2
    mov ax,  0xBBCC               ; 3
    mov ah,  0xDD                 ; 4
    mov eax, 0x11223344           ; 5
    mov eax, 60                   ; sys_exit
    xor edi, edi                  ; status 0
    syscall
```

**Hand trace.** The values are derived from the rule, so compare them with GDB yourself.

| Step | Instruction | RAX after | Why |
| --- | --- | --- | --- |
| 1 | `mov rax, 0x1122334455667788` | `0x1122334455667788` | A 64-bit write replaces everything. |
| 2 | `mov al, 0xAA` | `0x11223344556677AA` | Only B0 changes, from `88` to `AA`. |
| 3 | `mov ax, 0xBBCC` | `0x112233445566BBCC` | B1:B0 become `BB CC`. B7..B2 are untouched. |
| 4 | `mov ah, 0xDD` | `0x112233445566DDCC` | Only B1 changes, from `BB` to `DD`. |
| 5 | `mov eax, 0x11223344` | `0x0000000011223344` | B3..B0 are written, and B7..B4 (`11223344`/`55 66`…) are forced to `00`. |

The last two instructions use the same rule. `mov eax, 60` writes EAX, which zeroes the upper half of RAX, so the syscall number is a clean 60. `xor edi, edi` zeroes EDI, which zeroes RDI, so the exit status is 0. Without the zero-extension rule, these two lines would be unreliable.

**Predict-run-compare loop.** After you finish the hand trace, run these commands:

```bash
nasm -f elf64 zext64.asm -o zext64.o && ld zext64.o -o zext64
gdb -q ./zext64
```

```
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) stepi
(gdb) p/x $rax
```

Repeat `stepi` and `p/x $rax` once per instruction. Confirm the encodings with `objdump -d -M intel zext64`.

### Faded Example 1: One Blank Per Row

Start with this x86-64 state:

```nasm
mov rcx, 0xFFFFFFFFFFFFFFFF   ; RCX = 0xFFFFFFFFFFFFFFFF
mov cx,  0x1234               ; RCX = 0xFFFFFFFFFFFF1234   (given)
mov cl,  0x56                 ; RCX = ?
mov ecx, 0x1                  ; RCX = ?
```

> [!question] Faded Step  
> Fill in the two `?` values.

> [!check]- Answer & Why
>
> - After `mov cl, 0x56`, RCX is **`0xFFFFFFFFFFFF1256`**. Only the low byte changes, from `34` to `56`, so `12` stays.
> - After `mov ecx, 1`, RCX is **`0x0000000000000001`**. The 32-bit write replaces bits 31:0 and clears bits 63:32, which wipes out the leftover `FFFFFFFF`.

### Faded Example 2: Mixed Widths, Fewer Hints

Start with `RDX = 0x0123456789ABCDEF` and assume RSI, RDI, and R8 start as `0xFFFFFFFFFFFFFFFF`.

```nasm
mov esi,   edx        ; RSI = ?
movzx edi, dl         ; RDI = ?
movsxd r8, edx        ; R8  = ?
```

> [!question] Faded Step  
> Fill in RSI, RDI, and R8. Remember that EDX = `0x89ABCDEF` and DL = `0xEF`.

> [!check]- Answer & Why
>
> - **RSI = `0x0000000089ABCDEF`.** `mov esi, edx` is a 32-bit write, so bits 63:32 are zeroed. This is zero extension with no special instruction.
> - **RDI = `0x00000000000000EF`.** `movzx edi, dl` has a 32-bit destination, so the write to EDI also clears bits 63:32. It does not need to be `movzx rdi, dl`.
> - **R8 = `0xFFFFFFFF89ABCDEF`.** `movsxd` sign-extends. EDX's top bit is 1, so the new upper half is all ones.
>
> Plain `mov r32, r32` zero-extends. `movsxd` is the only one of these that extends by the sign.

### First-Principles Mechanism & Misconceptions

**Why 32-bit writes zero and 8/16-bit writes merge.** This is how the architecture is defined. The usual explanation is a design decision when 64-bit mode was added.

- Zeroing means a 32-bit result never depends on the old contents of the upper half, which makes code simpler for the processor to run.
- 8- and 16-bit writes stayed in merge form to remain compatible with existing 8086- and 80386-era code.

A trace cannot show the motivation, but it shows the rule.

```mermaid
flowchart TD
  W["Instruction writes a general-purpose register"] --> Q{"Destination width?"}
  Q -->|"8 bit: AL, AH, BL, SIL, R8B"| M8["Replace that byte only. All other bits keep old values"]
  Q -->|"16 bit: AX, R8W"| M16["Replace bits 15:0 only. All other bits keep old values"]
  Q -->|"32 bit: EAX, R8D"| Z{"CPU mode?"}
  Q -->|"64 bit: RAX, R8"| F64["Replace all 64 bits"]
  Z -->|"x86-64"| Z64["Write bits 31:0 and force bits 63:32 to 0"]
  Z -->|"x86-32"| Z32["Write the whole register: no upper half exists"]
```

**Boundary conditions:**

- The rule is about **register destinations**. A store such as `mov [buf], eax` writes 4 bytes of memory and changes no register.
- A 16-bit write never zero-extends, even in 64-bit mode. Only the 32-bit case clears the upper half.
- AH, BH, CH, and DH exist only without a REX prefix. In 64-bit mode they cannot appear in the same instruction as SIL, DIL, SPL, BPL, or R8B–R15B.

#### Misconception 1: "Writing EAX in 64-bit mode leaves the upper half of RAX unchanged"

- **Predict.** After `mov rax, 0xFFFFFFFFFFFFFFFF` and `mov eax, 1`, a learner who expects a merge writes `0xFFFFFFFF00000001`.
- **Refute.** The result is `0x0000000000000001`. A 32-bit destination register always clears bits 63:32.
- **Repair.** Think "32-bit write = whole-register write". The zeroing is a free side effect that you can rely on, and you do not need a separate clearing step.

#### Misconception 2: "Writing AL clears the rest of EAX"

- **Predict.** A learner who half-learned the zeroing rule expects the same for AL, so after `mov eax, 0x11223344` and `mov al, 0xFF` they predict `0x000000FF`.
- **Refute.** The result is `0x112233FF`. 8- and 16-bit writes merge in both x86-32 and x86-64.
- **Repair.** Zeroing is special to the **32-bit** destination in 64-bit mode. For anything narrower, the old bytes survive.

**Why it matters.** Consider this snippet:

```nasm
mov al, [rsi]               ; BUG: bits 63:8 of RAX are whatever they were before
mov ecx, [rdi + rax*4]      ; the index is the whole RAX, not just AL
```

The index uses all of RAX, so stale upper bytes change the address. The fix is `movzx eax, byte [rsi]`. That is a 32-bit destination, so it also clears bits 63:32 of RAX.

### Zeroing Idioms and Encodings

Two idioms produce a clean register: `xor r32, r32` and `mov r32, imm32`. Both write a 32-bit destination, so in 64-bit mode they also clear the upper half. The flag effects of XOR come in ch03, so here we use it only for its register result.

| Instruction | Bytes (from the opcode map) | Length | Result in x86-64 |
| --- | --- | --- | --- |
| `mov eax, 0` | `B8 00 00 00 00` | 5 | RAX = 0 |
| `xor eax, eax` | `31 C0` | 2 | RAX = 0 |
| `xor rax, rax` | `48 31 C0` | 3 | RAX = 0, with an unneeded REX.W byte |
| `mov eax, 5` | `B8 05 00 00 00` | 5 | RAX = 5 |
| `mov eax, eax` | `89 C0` | 2 | Clears bits 63:32 of RAX. It is **not** a no-op in 64-bit mode |

In x86-32, `mov eax, 5` and `xor eax, eax` have the same bytes as above. The CPU mode, not the bytes, decides whether an upper half exists to be zeroed.

**Try it.** Predict first, then check:

```bash
printf 'bits 64\nmov rax, 5\nmov eax, 5\nxor rax, rax\nxor eax, eax\n' > enc.asm
nasm -f bin enc.asm -o enc.bin
objdump -D -b binary -m i386:x86-64 -M intel enc.bin
```

[Inference] NASM may shrink `mov rax, 5` to the shorter `mov eax, 5` form on its own, so confirm what it emitted instead of assuming.

**AT&T (GAS) lens:**

| Intel | AT&T |
| --- | --- |
| `mov al, 0xAA` | `movb $0xAA, %al` |
| `mov ax, 0xBBCC` | `movw $0xBBCC, %ax` |
| `mov eax, 0x11223344` | `movl $0x11223344, %eax` |
| `mov rax, 0x1122334455667788` | `movabsq $0x1122334455667788, %rax` |
| `xor eax, eax` | `xorl %eax, %eax` |
| `mov eax, ebx` | `movl %ebx, %eax` |
| `movzx eax, bl` | `movzbl %bl, %eax` |
| `movsxd rax, ebx` | `movslq %ebx, %rax` |

**Windows x64 contrast.**

- The zero-extension rule is architectural, so it is identical on Windows x64.
- The ABI differs. Windows passes its first four integer arguments in RCX, RDX, R8, and R9, so a 32-bit argument sits in ECX, not EDI.
- Neither ABI gives you reliable upper bits for a narrow argument. A callee that needs a 64-bit index should extend explicitly with `movsxd` (signed) or `mov r32, r32` (unsigned). [Unverified] Confirm the exact wording for the Windows ABI in Microsoft's x64 calling-convention documentation before relying on it.

### Contrasting Cases

Use `RAX = 0x1122334455667788` and `RBX = 0xAABBCCDD99885566` in x86-64. For the x86-32 column, use `EAX = 0x55667788` and `EBX = 0x99885566`.

| Instruction | x86-64 result (RAX) | x86-32 result (EAX) | Which rule |
| --- | --- | --- | --- |
| `mov eax, ebx` | `0x0000000099885566` | `0x99885566` | Zero extension happens only in 64-bit mode. |
| `mov ax, bx` | `0x1122334455665566` | `0x55665566` | A 16-bit write merges in both modes. |
| `mov al, bl` | `0x1122334455667766` | `0x55667766` | An 8-bit write merges in both modes. |
| `movsxd rax, ebx` | `0xFFFFFFFF99885566` | not available | Sign extension. EBX's top bit is 1, so the upper half is all ones. |

**Non-examples:**

- `mov dword [rdi], eax` stores 4 bytes to memory. No register is written, so no zeroing happens anywhere.
- `movzx rax, ebx` does **not** exist as an instruction. Zero-extending a dword to a qword is just `mov eax, ebx`, and the zero-extension rule does the work.

**Reading the table.**

- The first row is the only place where x86-32 and x86-64 give different values for the same source line.
- The other rows show merge behavior, which does not depend on the mode.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In x86-64, start each part from `RAX = 0x1111222233334444` (independently). What is RAX after: (a) `mov al, 0xFF`, (b) `mov ax, 0xFFFF`, (c) `mov eax, 0xFFFFFFFF`?

> [!check]- Answer & Why  
> (a) `0x11112222333344FF`. This is an 8-bit write, so it merges. (b) `0x111122223333FFFF`. This is a 16-bit write, so it merges. (c) `0x00000000FFFFFFFF`. This is a 32-bit write, so bits 63:32 are cleared.

> [!question] 2. Discrimination  
> Start with `RAX = 0x1111222233334444`. Which of these leaves `RAX = 0x00000000000000FF`?
>
> - A. `mov al, 0xFF`
> - B. `mov eax, 0xFF`
> - C. `mov ax, 0xFF`
> - D. `xor eax, eax` then `mov al, 0xFF`

> [!check]- Answer & Why  
> **B and D.**
>
> - A gives `0x11112222333344FF` because an 8-bit write merges.
> - C gives `0x1111222233330 0FF`, that is `0x11112222333300FF`, because a 16-bit write merges and only B1:B0 change.
> - B is a 32-bit write, so it replaces the low 32 bits and clears the upper 32.
> - D clears all of RAX first and then sets AL, so only `FF` remains.

> [!question] 3. Novel transfer  
> In x86-64, `R9 = 0x1122334480FFEE90`. Write instructions so that RDX holds R9's low 32 bits **as an unsigned value** and RCX holds R9's low byte **sign-extended to 64 bits**. State the resulting RDX and RCX, and give the AT&T form of both instructions.

> [!check]- Answer & Why
>
> 
>
```nasm
mov   edx, r9d        ; RDX = 0x0000000080FFEE90
movsx rcx, r9b        ; RCX = 0xFFFFFFFFFFFFFF90
```
>
> - `mov edx, r9d` is a 32-bit write, so it zero-extends. R9D is `0x80FFEE90`.
> - R9B is `0x90`, whose top bit is 1. Sign extension fills the upper 56 bits with ones.
> - AT&T: `movl %r9d, %edx` and `movsbq %r9b, %rcx`.

> [!question] 4. Spiral link (ch01.it02 and ch00.it03)  
> `EBX = 0xFFFFFFFE`. Which instruction puts the signed value −2 into RAX, and which puts the unsigned value 4294967294 into RAX? Why do the two differ, and what does ch00.it03 say about the pattern?

> [!check]- Answer & Why
>
> - `movsxd rax, ebx` gives `0xFFFFFFFFFFFFFFFE`, which is −2 in 64-bit two's complement.
> - `mov eax, ebx` gives `0x00000000FFFFFFFE`, which is 4294967294.
> - The 32-bit pattern `0xFFFFFFFE` has two readings (signed −2, unsigned 4294967294), as in ch00.it03.
> - Zero extension keeps the unsigned reading. Sign extension keeps the signed reading.
> - The aliasing from ch01.it02 matters here because `mov eax, ebx` writes the EAX window and the CPU then clears the rest of RAX.
> - AT&T: `movslq %ebx, %rax` and `movl %ebx, %eax`.

### Retention Anchors

**Primitives:**

- A register write names a width, and the width decides what happens to the other bits.
- 8- and 16-bit writes **merge**. This is true in both modes.
- A 32-bit write in x86-64 writes bits 31:0 and **zeroes bits 63:32**. In x86-32 it writes the whole register.
- A 64-bit write replaces everything.

**Causal edges:**

- 32-bit destination in 64-bit mode → clean upper half → `mov eax, ebx`, `mov eax, 60`, `xor edi, edi`, and `movzx eax, bl` all produce clean 64-bit registers.
- 8- or 16-bit destination → stale upper bytes → a bad index if the register is later used in an address.
- `xor eax, eax` (2 bytes) is shorter than `mov eax, 0` (5 bytes) and zeroes the whole register in 64-bit mode.
- Sign extension is never automatic. You ask for it with `movsxd` (or `movsx`).

**Refuted misconceptions:**

- "Writing EAX in 64-bit mode leaves the upper half of RAX unchanged." It zeroes bits 63:32.
- "Writing AL clears the rest of EAX." It merges and leaves the other bytes as they were.
