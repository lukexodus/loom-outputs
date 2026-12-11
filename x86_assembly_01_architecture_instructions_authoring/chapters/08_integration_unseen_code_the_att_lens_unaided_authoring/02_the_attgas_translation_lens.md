## The AT&T/GAS Translation Lens

### Advance Organizer

**Goal.** By the end of this unit you can translate any x86-32 or x86-64 instruction between Intel (NASM) and AT&T (GAS) syntax in either direction. That includes sized memory forms, sign- and zero-extending moves, convert instructions, 64-bit immediates, and indirect jumps. You can also read a default `objdump -d` or GDB listing in AT&T without switching it to Intel first.

**Why this matters now.** You will meet unseen code in three places, and AT&T is the default in two of them. `objdump -d` prints AT&T unless you pass `-M intel`. GDB prints AT&T unless you `set disassembly-flavor intel`. Compiler output from `gcc -S` is AT&T unless you pass `-masm=intel`. On a lab VM you didn't configure, or in a teammate's screenshot, the listing will be AT&T. The next unit's hand-tracing method assumes you can read a line without stopping to look things up.

**Prerequisite refreshers (one line each):**

- *ch02.it03:* An effective address is `base + index*scale + disp`, with scale ∈ {1, 2, 4, 8}. On x86-64, `[rel sym]` is computed from the address of the *next* instruction.
- *ch02.it05:* MOVZX zero-extends a narrow unsigned source and MOVSX sign-extends a narrow signed source. MOVSXD sign-extends a dword to a qword.
- *ch03.it05:* IDIV divides EDX:EAX (or RDX:RAX), so the high half must first be filled by CDQ/CQO (signed) or `xor edx,edx` (unsigned).
- *ch04.it01:* JMP rewrites EIP/RIP. A direct jump encodes a displacement, and an indirect jump takes its target from a register or memory.

**Spiral links.**

- In **ch01.it03** you met the lens for `mov`: source first, `%reg`, `$imm`, and suffixes.
- In **ch02.it02** you learned that NASM refuses `add [rdi], 1` until you say `dword`.
- In **ch01.it07** you used objdump and GDB as ground truth.

This unit turns those fragments into a complete, mechanical procedure.

**When the procedure applies.** Use it whenever you read a disassembler listing, compiler `-S` output, inline assembly in C sources, or GAS `.s` files. Also use it when you port a NASM routine to GAS or the reverse.

**Windows contrast.** The syntax rules are platform-independent. Only the defaults differ. Microsoft's tools (`dumpbin /disasm`, WinDbg) and x64dbg show Intel-style syntax by default. MinGW's `objdump` and `gcc -S` default to AT&T, the same as on Linux. The Windows x64 calling convention changes *which registers* hold the arguments, but not how a line is spelled.

---

> [!question] Entry Prediction  
> A learner ports two lines from NASM to GAS AT&T. Their only change is to swap the operand order and add the `%` and `$` sigils where it "looks right":
>
| NASM (Intel) | Ported to AT&T |
| --- | --- |
| `mov ecx, msg` (x86-32, `msg` is a `db` string `"Hello"`) | `mov msg, %ecx` |
| `add dword [rdi], 1` (x86-64) | `add $1, (%rdi)` |
>
> 1. After the first ported line runs, what does ECX hold?
> 2. Does the second ported line assemble? If you add a suffix, which one keeps the original meaning?

> [!check]- Answer & Why
>
> 1. **ECX holds `0x6c6c6548`, the first four bytes of the text, read as a little-endian dword.** `H`=0x48, `e`=0x65, `l`=0x6c, `l`=0x6c. In AT&T, a bare symbol is a *memory operand*: `mov msg, %ecx` means "load the dword stored at `msg`". The address constant needs the dollar sign: `mov $msg, %ecx`. NASM works the other way round. There, the bare label is the address and `[msg]` is the memory. So the port broke even though the operand order was right. If ECX is then used as the buffer pointer for `write`, the kernel rejects the bogus pointer and returns `-14` (`-EFAULT`).
> 2. **It does not assemble on current GAS.** No register appears in the instruction, so nothing tells GAS whether `(%rdi)` is a byte, word, dword, or qword. GAS stops with an error saying no suffix was given and no register operand fixes the size. The faithful port is `addl $1, (%rdi)`. The `l` (long = 32 bits) plays the role of NASM's `dword`.
>
> Both failures come from treating AT&T as "Intel reversed." It differs in at least five other ways. The rest of this unit covers each one.

---

### Conceptual Why + Worked Example

#### Concrete first: one memory qword, three suffixes

Suppose RDI points at a qword in `.data` that holds `0x00000000FFFFFFFF`. In little-endian order, the bytes at increasing addresses are `FF FF FF FF 00 00 00 00`. Here is what each AT&T spelling does to that memory:

| AT&T line | Intel (NASM) equivalent | Bytes touched | Memory afterwards (as a qword) | CF |
| --- | --- | --- | --- | --- |
| `addb $1, (%rdi)` | `add byte [rdi], 1` | byte 0 only | `0x00000000FFFFFF00` | 1 (0xFF+1 wraps mod 2^8) |
| `addl $1, (%rdi)` | `add dword [rdi], 1` | bytes 0–3 | `0x0000000000000000` | 1 (0xFFFFFFFF+1 wraps mod 2^32) |
| `addq $1, (%rdi)` | `add qword [rdi], 1` | bytes 0–7 | `0x0000000100000000` | 0 (no carry out of bit 63) |

These are three different instructions, with three different encodings, producing three different memory images. **This refutes the second misconception.** When no register fixes the operand size, the suffix is not decoration. It is the *only* information that says how many bytes the CPU reads and writes. In NASM the same information goes in the `byte`/`dword`/`qword` keyword. AT&T moves it onto the mnemonic.

When a register *is* present, the register already fixes the size. In that case the suffix is optional, and it must agree with the register if you write it. For example, `addl $1, %eax` is fine, while `addq $1, %eax` is an error.

> [!warning] Misconception refuted: "AT&T and Intel differ only in operand order"  
> Order is one of **seven** differences:
>
> 1. Operand order is reversed.
> 2. The `%` register sigil is added.
> 3. The `$` immediate sigil is added, which flips the meaning of a bare symbol.
> 4. Memory is written `disp(base,index,scale)` instead of using brackets.
> 5. Size moves onto the mnemonic as `b/w/l/q`.
> 6. Some mnemonics are respelled (`movzbl`, `cltd`, `movabs`, and others).
> 7. Indirect branch targets need a `*`.
>
> Number 3 is the dangerous one. A port that ignores it still assembles, but it does something different.

#### The mechanical rules

| Element | Intel (NASM) | AT&T (GAS) | Rule |
| --- | --- | --- | --- |
| Operand order | `mov eax, ebx` | `mov %ebx, %eax` | Source first, destination last. With 3 operands, reverse the whole list: `imul eax, esi, 12` ↔ `imul $12, %esi, %eax` |
| Register | `eax`, `r8d`, `sil` | `%eax`, `%r8d`, `%sil` | Prefix `%` |
| Immediate | `5`, `0x7f` | `$5`, `$0x7f` | Prefix `$`. Also `ret 8` ↔ `ret $8` and `int 0x80` ↔ `int $0x80` |
| Address constant | `mov ecx, msg` | `mov $msg, %ecx` | `$sym` is the address. A bare `sym` is memory |
| Memory, absolute | `mov eax, [msg]` | `mov msg, %eax` | No brackets. A bare symbol or number is a memory reference |
| Memory, general | `[base + index*scale + disp]` | `disp(base,index,scale)` | Omitted parts stay empty: `(,%rax,4)`, `8(%rbp)`, `(%rdi,%rsi)` (scale 1) |
| RIP-relative | `[rel table]` | `table(%rip)` | Same encoding. objdump adds a `# addr <sym>` comment |
| Size | `byte/word/dword/qword` keyword | suffix `b/w/l/q` | Required when no register fixes the size |
| Indirect target | `jmp rax`, `call [rbx+8]` | `jmp *%rax`, `call *8(%rbx)` | `*` marks "target comes from here". Direct targets have no sigil: `jmp label` |
| Compare semantics | `cmp eax, ebx` computes `eax - ebx` | `cmp %ebx, %eax` computes `%eax - %ebx` | Read AT&T `cmp a, b` as **b − a**. Then `jl` means "b < a" |

That last row follows from operand reversal. It is worth listing separately because it is where reading errors happen: `cmp $0x1,%edi` followed by `ja` jumps when **EDI > 1**.

The general memory form is the same arithmetic either way:

$$
EA = \text{base} + \text{index} \times \text{scale} + \text{disp}
$$

`-0x8(%rbp)` is `[rbp - 0x8]`, and `0x0(,%rax,4)` is `[rax*4 + 0]` with no base register.

#### Mnemonic respellings

In AT&T, the extending and converting instructions spell their sizes into the name. Read **movz/movs + source-size letter + destination-size letter**.

| Intel (NASM) | AT&T | Meaning | Mode |
| --- | --- | --- | --- |
| `movzx eax, byte [rsi]` | `movzbl (%rsi), %eax` | zero-extend byte → dword | both |
| `movzx eax, word [rsi]` | `movzwl (%rsi), %eax` | zero-extend word → dword | both |
| `movsx eax, byte [rsi]` | `movsbl (%rsi), %eax` | sign-extend byte → dword | both |
| `movsx eax, word [rsi]` | `movswl (%rsi), %eax` | sign-extend word → dword | both |
| `movsx rax, byte [rsi]` | `movsbq (%rsi), %rax` | sign-extend byte → qword | x86-64 |
| `movsxd rax, esi` | `movslq %esi, %rax` | sign-extend dword → qword | x86-64 |
| `cwde` | `cwtl` | AX → EAX, signed | both |
| `cdq` | `cltd` | EAX → EDX:EAX, signed (divide setup) | both |
| `cdqe` | `cltq` | EAX → RAX, signed (a 2-byte equivalent of `movsxd rax, eax`) | x86-64 |
| `cqo` | `cqto` | RAX → RDX:RAX, signed (divide setup) | x86-64 |
| `mov rax, 0x1122334455667788` | `movabs $0x1122334455667788, %rax` | full 64-bit immediate | x86-64 |

**Mnemonic for the converts:** `c` + from-size + `t` ("to") + to-size. So `cltd` is "convert long to double-long" (EDX:EAX).

**Note the missing entry.** There is no `movzlq`. A plain 32-bit move such as `mov %esi, %esi` already zeroes bits 63:32, as you learned in ch02.

**When `movabs` appears.** It appears only when the constant does *not* fit a sign-extended imm32. `mov rax, -1` fits, so objdump prints it as an ordinary `mov` with the sign-extended value, `$0xffffffffffffffff`. Recognition only: objdump also prints `movabs` for the rare forms that load or store AL/AX/EAX/RAX at a full 64-bit absolute address. NASM never accepts the spelling `movabs`. It writes all of these as `mov`.

#### The translation procedure as a decision flow

```mermaid
flowchart TD
  A["Intel line: mnemonic dst, src"] --> B{"Classify each operand"}
  B -->|"register"| R["prefix %  : eax -> %eax"]
  B -->|"immediate or address constant"| I["prefix $  : 5 -> $5, msg -> $msg"]
  B -->|"memory [base+index*scale+disp]"| M["rewrite as disp(base,index,scale); bare sym = memory"]
  B -->|"indirect jmp/call target"| S["prefix *  : jmp rax -> jmp *%rax"]
  R --> O["Reverse whole operand list: sources first, destination last"]
  I --> O
  M --> O
  S --> O
  O --> Q{"Does a register operand fix the size?"}
  Q -->|"yes"| N["suffix optional; must agree if written"]
  Q -->|"no: memory alone or memory + immediate"| Y["suffix b / w / l / q REQUIRED"]
  N --> X{"Extend, convert, or imm64?"}
  Y --> X
  X -->|"movzx / movsx / movsxd"| Z1["movz|movs + src letter + dst letter"]
  X -->|"cwde / cdq / cdqe / cqo"| Z2["cwtl / cltd / cltq / cqto"]
  X -->|"mov r64, imm64 not fitting imm32"| Z3["movabs"]
  X -->|"none"| D["done"]
```

To go from AT&T to Intel, run the same flow backwards:

1. Strip the sigils.
2. Move the last operand to the front.
3. Turn `disp(b,i,s)` into brackets.
4. Turn a suffix into a size keyword, but only when no register already gives the size.
5. Undo any respelling.

#### Who prints what by default

| Tool | Default | Switch to Intel | Notes |
| --- | --- | --- | --- |
| `objdump -d` | AT&T | `-M intel` | `-M suffix` forces suffixes on every AT&T line |
| GDB `disassemble`, `x/i` | AT&T | `set disassembly-flavor intel` | `show disassembly-flavor` reports the current setting |
| `gcc -S` | AT&T | `-masm=intel` | output is GAS-ready |
| GAS `as` | AT&T | `.intel_syntax noprefix` in the source | `.att_syntax prefix` switches back |

Even in Intel mode, objdump's output is **not NASM**:

- It writes `DWORD PTR [rbp-0x4]`, while NASM writes `dword [rbp-0x4]`.
- It writes `[rip+0x2f]`, while NASM writes `[rel sym]`.
- It keeps the spelling `movabs`.

Treat it as a third dialect that reads almost like NASM.

#### Worked Example: one NASM file, its AT&T twin, and a check with the tools

**The spec.** Two System V x86-64 leaf functions:

- `int32_t elem_div(const int16_t *arr, int32_t i, int32_t d)` returns `arr[i] / d`, signed and truncating.
- `uint64_t pick(uint32_t sel)` dispatches through a jump table. It returns a 64-bit constant for `sel == 0`, 0 for `sel == 1`, and `-1` for anything else.

These two functions exercise every rule in the tables above.

**`elem.asm` (NASM, Intel):**

```nasm
; elem.asm — lab file, x86-64 System V
global elem_div
global pick

section .text
elem_div:                           ; RDI = arr, ESI = i, EDX = d
    mov    ecx, edx                 ; park divisor: CDQ will overwrite EDX
    movsxd rsi, esi                 ; upper 32 bits of an int arg are unspecified
    movsx  eax, word [rdi + rsi*2]  ; signed 16-bit element -> 32 bits
    cdq                             ; EDX:EAX = sign-extended dividend
    idiv   ecx                      ; EAX = quotient, EDX = remainder
    ret

pick:                               ; EDI = sel
    cmp    edi, 1
    ja     .bad                     ; unsigned: sel > 1
    mov    eax, edi                 ; 32-bit write zeroes RAX[63:32]
    lea    rdx, [rel table]
    jmp    [rdx + rax*8]            ; indirect: target read from the table
.k0:
    mov    rax, 0x1122334455667788  ; needs a full imm64
    ret
.k1:
    xor    eax, eax
    ret
.bad:
    mov    rax, -1                  ; fits a sign-extended imm32
    ret

section .data
align 8
table: dq pick.k0, pick.k1          ; full names: inside .data, ".k0" would bind to "table"

section .note.GNU-stack noalloc noexec nowrite progbits
```

**Line-by-line translation (Intel → AT&T), with the rule that fires for each line:**

| # | Intel (NASM) | AT&T (GAS) | Rule(s) applied and why |
| --- | --- | --- | --- |
| 1 | `mov ecx, edx` | `mov %edx, %ecx` | Swap the order and add `%`. The registers fix the size, so no suffix is needed. |
| 2 | `movsxd rsi, esi` | `movslq %esi, %rsi` | Respelling: **s**ign-extend **l**ong → **q**uad. |
| 3 | `movsx eax, word [rdi + rsi*2]` | `movswl (%rdi,%rsi,2), %eax` | Respell (word → long). Memory becomes `(base,index,scale)` with no displacement. |
| 4 | `cdq` | `cltd` | Respelling: long → double-long (EDX:EAX). |
| 5 | `idiv ecx` | `idiv %ecx` (or `idivl %ecx`) | The register fixes the size, so the suffix is optional. |
| 6 | `cmp edi, 1` | `cmp $0x1, %edi` | Swap the order and add `$`. Read it as **EDI − 1**. |
| 7 | `ja .bad` | `ja .bad` | A direct target takes no sigil. |
| 8 | `lea rdx, [rel table]` | `lea table(%rip), %rdx` | RIP-relative form. LEA computes the address, so there is no `$` even though no memory is read. |
| 9 | `jmp [rdx + rax*8]` | `jmp *(%rdx,%rax,8)` | Indirect, so add `*`. Without the `*` this would read as a different kind of jump (see Boundary Conditions). |
| 10 | `mov rax, 0x1122334455667788` | `movabs $0x1122334455667788, %rax` | The constant does not fit a sign-extended imm32, so this is the imm64 form. |
| 11 | `xor eax, eax` | `xor %eax, %eax` | Sigils only. The register fixes the size. |
| 12 | `mov rax, -1` | `mov $0xffffffffffffffff, %rax` (objdump's spelling) | The imm32 is sign-extended. objdump shows the 64-bit value, and this is **not** `movabs`. |

**The AT&T twin, `elem_att.s`.** It is written by hand, with suffixes made explicit so you can practice them:

```gas
    .text
    .globl elem_div
elem_div:
    movl    %edx, %ecx
    movslq  %esi, %rsi
    movswl  (%rdi,%rsi,2), %eax
    cltd
    idivl   %ecx
    ret

    .globl pick
pick:
    cmpl    $1, %edi
    ja      .Lbad
    movl    %edi, %eax
    leaq    table(%rip), %rdx
    jmp     *(%rdx,%rax,8)
.Lk0:
    movabsq $0x1122334455667788, %rax
    ret
.Lk1:
    xorl    %eax, %eax
    ret
.Lbad:
    movq    $-1, %rax
    ret

    .data
    .balign 8
table:
    .quad   .Lk0, .Lk1

    .section .note.GNU-stack,"",@progbits
```

**Harness `harness.c`:**

```c
#include <stdio.h>
#include <stdint.h>
int32_t  elem_div(const int16_t *arr, int32_t i, int32_t d);
uint64_t pick(uint32_t sel);

int main(void) {
    int16_t a[] = {100, -7, -300};
    printf("%d\n", elem_div(a, 2, 7));
    printf("%d\n", elem_div(a, 1, 2));
    printf("%llx\n", (unsigned long long)pick(0));
    printf("%llx\n", (unsigned long long)pick(1));
    printf("%llx\n", (unsigned long long)pick(5));
    return 0;
}
```

**Hand prediction for `elem_div(a, 2, 7)`, made before running anything:**

| After instruction | RSI | EAX | EDX | ECX | Why |
| --- | --- | --- | --- | --- | --- |
| entry | low 32 bits = 2 (upper bits unspecified) | — | 7 | — | ABI argument registers |
| `mov ecx, edx` |  |  | 7 | 7 | divisor parked |
| `movsxd rsi, esi` | `0x0000000000000002` |  |  |  | upper half is now defined |
| `movsx eax, word [rdi+rsi*2]` |  | `0xFFFFFED4` (−300) |  |  | address = arr + 4, which is `a[2]` |
| `cdq` |  | `0xFFFFFED4` | `0xFFFFFFFF` |  | EAX is negative, so EDX is all ones |
| `idiv ecx` |  | `0xFFFFFFD6` (−42) | `0xFFFFFFFA` (−6) | 7 | −300 = 7·(−42) + (−6), truncation toward zero |

**Predicted harness lines:** `-42`, `-3` (since −7 / 2 truncates to −3), `1122334455667788`, `0`, `ffffffffffffffff`.

**Run and compare. Both builds must print the same five lines:**

```bash
nasm -f elf64 -g -F dwarf elem.asm -o elem.o
gcc -g -o h_nasm harness.c elem.o && ./h_nasm

as --64 -g elem_att.s -o elem_att.o
gcc -g -o h_att harness.c elem_att.o && ./h_att

objdump -d h_nasm | less            # default AT&T: practice reading it as-is
objdump -d -M suffix h_nasm | less  # every AT&T line now carries its b/w/l/q
objdump -d -M intel h_att | less    # Intel view of the hand-written AT&T file
```

**What to check in the listings.**

- In `h_nasm`'s default listing, find `movswl`, `cltd`, `jmp *(%rdx,%rax,8)`, and `movabs`.
- Confirm that the plain `mov %edx,%ecx` line has *no* suffix. objdump omits a suffix whenever a register fixes the size.
- In `h_att`'s Intel listing, confirm line for line that it matches your NASM source, apart from the dialect differences: `PTR`, and `[rip+…]` with its comment.
- If a register-to-register line has different bytes between the two builds, that is not a bug. Some forms, such as `mov r32, r32`, have two valid encodings, and each assembler picks its own. The mnemonic and operands are what must match.

**GDB, reading in the default flavor first:**

```bash
gdb -q ./h_nasm
(gdb) break elem_div
(gdb) run
(gdb) x/6i $pc                         # AT&T by default — read it without switching
(gdb) stepi 4
(gdb) p/x $eax
(gdb) p/x $edx                         # compare with the prediction table
(gdb) set disassembly-flavor intel
(gdb) x/6i elem_div                    # same bytes, Intel spelling
```

---

### Faded Example

Below is a GAS source file for an x86-32 cdecl routine, `uint32_t f(const uint8_t *p, int32_t i, uint32_t lim)`. Some rows give the translation and some are blank. Fill in each `____`.

| # | AT&T (as written) | Intel (NASM) |
| --- | --- | --- |
| 1 | `push %ebp` | `push ebp` |
| 2 | `mov %esp, %ebp` | `mov ebp, esp` |
| 3 | `mov 0x8(%ebp), %edx` | `mov edx, [ebp+8]` |
| 4 | `mov 0xc(%ebp), %ecx` | ____ (a) |
| 5 | `movzbl (%edx,%ecx,1), %eax` | ____ (b) |
| 6 | `cmp 0x10(%ebp), %eax` | ____ (c) — and which value is subtracted from which? |
| 7 | `jb .Lsmall` | `jb .Lsmall` |
| 8 | `shr $2, %eax` | `shr eax, 2` |
| 9 | `.Lsmall: pop %ebp` | `.Lsmall: pop ebp` |
| 10 | `ret` | `ret` |

Now translate in the other direction, Intel → AT&T. These lines come from a different x86-32 routine:

| # | Intel (NASM) | AT&T |
| --- | --- | --- |
| 11 | `mov dword [ebp-4], 0` | ____ (d) |
| 12 | `movsx eax, byte [esi]` | ____ (e) |
| 13 | `cdq` | ____ (f) |
| 14 | `call [ebx + eax*4]` | ____ (g) |
| 15 | `ret 8` | ____ (h) |

> [!question] Fill (a)–(h)  
> Also answer: in row 6–7, for which inputs does `jb` take the branch? Is the choice of `jb` (rather than `jl`) consistent with the prototype?

> [!check]- Answer & Why
>
> - **(a)** `mov ecx, [ebp+12]`. `0xc` is 12. The second cdecl argument is at `[ebp+12]`.
> - **(b)** `movzx eax, byte [edx+ecx*1]` (the `*1` can be omitted). `movzbl` means zero-extend **b**yte → **l**ong. The source is unsigned (`uint8_t`), so zero extension is the right choice.
> - **(c)** `cmp eax, [ebp+16]`. AT&T `cmp a, b` computes **b − a**, so this computes **EAX − lim**. No suffix is needed because EAX fixes the size at 32 bits.
> - **Branch condition:** `jb` jumps when EAX < lim, treating both as unsigned. That matches `uint32_t lim`. `jl` would be the wrong family for unsigned data. So the routine returns `p[i]` when it is below `lim`, and `p[i] >> 2` otherwise.
> - **(d)** `movl $0, -4(%ebp)` (objdump prints `movl $0x0,-0x4(%ebp)`). The operands are memory plus an immediate, so no register fixes the size and the `l` is **required**.
> - **(e)** `movsbl (%esi), %eax`. Sign-extend **b**yte → **l**ong.
> - **(f)** `cltd`. Convert long to double-long (EDX:EAX).
> - **(g)** `call *(%ebx,%eax,4)`. This is an indirect call through a table of 4-byte pointers, so the `*` is mandatory to mark the operand as the place the target comes from.
> - **(h)** `ret $8`. The immediate gets a `$`. This stdcall-style cleanup pops 8 bytes of arguments after the return address.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | Defense |
| --- | --- | --- |
| **A bare symbol changes meaning across dialects** | NASM: `msg` = address. AT&T: `msg` = memory at that address. GAS `.intel_syntax noprefix`: also memory (MASM convention), so you need `mov ecx, offset msg` or `lea ecx, msg`. | Before porting a line with a symbol, ask: "address or contents?" Then pick `$msg` / `offset msg` / `[msg]` on purpose. |
| **Missing suffix with memory + immediate, or memory alone** (`inc (%rdi)`, `push (%eax)`, `add $1,(%rdi)`) | Current GAS rejects the line. Never rely on any tool that silently guesses a size. | If no `%reg` appears, write the suffix. |
| **Reading an absent suffix in objdump as a default size** | objdump drops the suffix whenever a register fixes the size. The absence carries no size information of its own. | Get the size from the register. If you want every size spelled out, use `objdump -d -M suffix`. |
| **Indirect target without `*`** | `jmp 0x401020` is a direct jump to that address. `jmp *0x401020` jumps to the address *stored* at 0x401020. GAS warns about an indirect `jmp`/`call` written without `*` and assembles it as indirect, but a reader can easily misread it. | Always write `*` on register and memory targets. When reading, a leading `*` means "the target is fetched from here". |
| **Three-operand reversal** | `imul $12, %esi, %eax` ↔ `imul eax, esi, 12`. The whole list is reversed, not just the first two operands. | Find the destination at the right end. Everything to its left is a source. |
| **Compare direction in AT&T** | `cmp %ebx, %eax; jl L` jumps if **EAX < EBX** (signed). Reading it left-to-right as "EBX < EAX" inverts every branch. | Read AT&T `cmp a, b` as "**b − a**", then apply the Jcc to b *op* a. |
| **Unlinked `.o` listings** | In `objdump -d elem.o`, RIP-relative displacements and absolute addresses show as `0x0` until the linker fills them in (x86-32: `mov $0x0,%ecx` for `mov ecx, msg`). | Use `objdump -dr file.o` to show the relocation next to each line, or disassemble the linked executable. |
| **Pasting objdump Intel into NASM** | `DWORD PTR`, `[rip+0x2f]`, and `movabs` are not NASM syntax. | Rewrite them as `dword [...]`, `[rel sym]`, and plain `mov`. |
| **Padding that looks like memory access** | Lines like `nopw 0x0(%rax,%rax,1)` between functions are multi-byte NOPs. Nothing is read. | When a "memory operand" sits under a `nop` mnemonic in alignment gaps, skip it. |
| **x86-32 vs x86-64 suffixes** | `pushq`/`popq` exist only in 64-bit mode, and `pushl` is invalid there. `movslq`, `cltq`, `cqto`, and `movabs` are x86-64 only. 32-bit code has no `%rip` form: `mov msg, %eax` is an absolute 32-bit address. | Check the mode first (`objdump -f` reports the architecture), then read the suffixes. |

**x86-32 vs x86-64, the same idea in both modes:**

| Idea | x86-32 AT&T | x86-64 AT&T |
| --- | --- | --- |
| Load a string's address | `mov $msg, %ecx` | `lea msg(%rip), %rsi` |
| Request a kernel service | `mov $4, %eax` … `int $0x80` | `mov $1, %eax` … `syscall` |
| First argument | `mov 0x8(%ebp), %eax` (cdecl stack slot) | already in `%edi`/`%rdi` |
| Widen a signed int | `cltd` before `idivl` | `movslq %esi,%rsi`; `cqto` before `idivq` |
| Push a constant | `pushl $5` | `pushq $5` (imm32, sign-extended) |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A lab file `mystery.s` contains this GAS routine. It follows the System V x86-64 convention.
>
> 
>
```gas
    .globl mystery
mystery:
    movzbl  (%rdi), %eax
    leal    (%rax,%rax,4), %eax
    movslq  %esi, %rsi
    addq    %rsi, %rax
    cqto
    movl    $3, %ecx
    idivq   %rcx
    ret
```
>
> 1. Translate every line to NASM Intel syntax.
> 2. Infer the C prototype.
> 3. Predict the return value when `p` points at the byte `0x0C` and `k = -70`.
> 4. Suppose someone deletes the `$` on the `movl` line. Say exactly what that line would then do.
>
> Verify your answers against `objdump -d -M intel` and a small C harness built with `gcc`.

> [!check]- Answer & Why  
> **1. Translation:**
>
> 
>
```nasm
movzx  eax, byte [rdi]      ; movzbl: zero-extend unsigned byte
lea    eax, [rax + rax*4]   ; leal: address arithmetic = 5*x, written to a 32-bit dest
movsxd rsi, esi             ; movslq
add    rax, rsi             ; operands reversed: rax += rsi
cqo                         ; cqto: RDX:RAX = sign-extended RAX
mov    ecx, 3               ; $3 is an immediate
idiv   rcx                  ; idivq: 64-bit signed divide
ret
```
>
> **2. Prototype:** `int64_t mystery(const uint8_t *p, int32_t k)`. The byte is zero-extended, so it is unsigned. `k` arrives in ESI and is sign-extended, so it is a signed 32-bit int. `cqto` + `idivq` mean a signed 64-bit result in RAX.
>
> **3. Trace:**
>
> - EAX = 12.
> - `lea`: EAX = 60. The 32-bit write also zeroes RAX[63:32].
> - RSI = −70.
> - RAX = 60 + (−70) = −10.
> - `cqo` sets RDX to all ones.
> - `idiv` by 3 gives quotient **−3** (remainder −1, truncating toward zero).
>
> The return value is **−3**. Note that if `xor edx,edx` had replaced `cqto`, the dividend would have been the huge positive number 2^64 − 10, and the result would be wrong.
>
> **4.** `movl 3, %ecx` is a **memory** operand: "load the 4 bytes at absolute address 3." That low page is not mapped in a Linux process, so the program crashes on this line. A missing `$` is never harmless, and it is the most common error in hand-written AT&T.

> [!question] Transfer: a novel dialect case  
> A classmate ports the x86-32 NASM hello-world to GAS. They don't want to learn AT&T, so they put `.intel_syntax noprefix` at the top and keep the NASM lines unchanged, including:
>
> 
>
```gas
mov eax, 4
mov ebx, 1
mov ecx, msg        # msg: .ascii "Hello\n"
mov edx, 6
int 0x80
```
>
> It assembles with `as --32` and links with `ld -m elf_i386`, but nothing is printed. Explain why. Then give two different one-line fixes for the `mov ecx, msg` line, one staying in GAS Intel mode and one written in AT&T.

> [!check]- Answer & Why  
> In GAS Intel mode, a bare symbol follows the MASM convention: `mov ecx, msg` *loads the dword stored at `msg`*, just as AT&T's bare `msg` does. So ECX = `0x6c6c6548`, the bytes "Hell" read little-endian. ECX is the buffer pointer for `write`. The kernel finds that this pointer does not refer to readable memory in the process and returns `-14` (`-EFAULT`) in EAX instead of a byte count. Nothing is printed.
>
> **Fixes:**
>
> - Stay in GAS Intel mode: `mov ecx, offset msg`. (`lea ecx, msg` also computes the address.)
> - Write AT&T: `movl $msg, %ecx`. The `l` is optional here because ECX fixes the size.
>
> The general lesson: "Intel syntax" is a family of dialects, not one language. NASM is the outlier in treating a bare label as an address. Both AT&T and GAS-Intel treat it as memory.

---

### Retention Anchors

**Decision triggers**

- *A symbol appears as an operand.* Decide on purpose between address and contents. In AT&T, address is `$sym`, contents is `sym`. In NASM, address is `sym`, contents is `[sym]`.
- *No `%register` appears in the instruction.* A suffix (`b/w/l/q`) is mandatory.
- *A `jmp` or `call` takes a register or memory operand.* Prefix `*`.
- *`movz…`, `movs…`, `c…t…`, or `movabs` appears in a listing.* Decode the letters: source size, then destination size. `cltd` ↔ `cdq`, `cqto` ↔ `cqo`, `cltq` ↔ `cdqe`.
- *The listing is unfamiliar or comes from someone else.* Assume AT&T, since objdump, GDB, and `gcc -S` all default to it. Find the destination at the right end before reading anything else.

**Invariants**

- The bytes are identical. Syntax is only spelling. `objdump -d` and `objdump -d -M intel` describe the same machine code.
- `disp(base,index,scale)` ≡ `[base + index*scale + disp]`, with scale ∈ {1, 2, 4, 8}.
- AT&T `cmp a, b` sets the flags from **b − a**.
- `movabs` appears only when a 64-bit constant does not fit a sign-extended imm32.

**Common error traps**

- Swapping operand order and stopping there. Remember the seven differences, not one.
- Dropping a `$`. This turns an immediate or an address into a memory load, and the line still assembles.
- Reading a missing objdump suffix as "default 32-bit" when a register was what set the size.
- Pasting objdump Intel output (`DWORD PTR`, `[rip+…]`, `movabs`) straight into NASM.
- Disassembling an unlinked `.o` and trusting the `0x0` addresses. Use `-dr` or the linked binary.
