## Conditional Jumps: Reading Flags After CMP and TEST

### Advance Organizer

**Goal.** Given any flag state, or a `CMP`/`TEST` followed by a conditional jump, you will predict which way execution goes, trace both paths, and catch instructions that overwrite the flags in between.

**You need two ideas from earlier:**

- **`JMP` (ch04.it01):** a jump changes the instruction pointer (EIP or RIP), and a direct jump stores its distance from the *next* instruction.
- **`CMP` and `TEST` (ch03.it02):** `CMP a, b` computes `a - b`, `TEST a, b` computes `a AND b`, and both keep only the flags.

**Flags used here** (each is a 1-bit record of an earlier result):

| Flag | Name | Is 1 when |
| --- | --- | --- |
| ZF | zero flag | the result is all zero bits |
| SF | sign flag | the top bit of the result is 1 |
| CF | carry flag | an addition carried out, or a subtraction borrowed |

**When this applies:** any time machine code chooses between two next instructions based on a flag.

```mermaid
flowchart TD
    P["CMP, TEST, or arithmetic"] -->|writes| F["Flags: ZF, SF, CF"]
    S["MOV, LEA, NOT, JMP"] -.->|leave unchanged| F
    C["ADD, XOR, INC and others"] -->|overwrite some or all| F
    F -->|read by| J{"Jcc: is the condition true?"}
    J -->|yes: taken| T["Continue at target label"]
    J -->|no: fall through| N["Continue at next instruction"]
```

> [!question] Entry Prediction  
> `JE` means "jump if equal". For each version of line 3, does the jump happen?
>
> 
>
```nasm
    mov  eax, 7
    cmp  eax, 7
    ???                 ; line 3
    je   same
```
>
> - A: `mov eax, 100`
> - B: `add eax, 1`
> - C: `lea eax, [eax+1]`

> [!check]- Answer & Why  
> `CMP` computes 7 - 7 = 0, so it sets ZF=1. `JE` looks only at ZF.
>
> - **A: jumps.** EAX is now 100, but `MOV` does not touch flags, so ZF is still 1.
> - **B: does not jump.** `ADD` produces 8 and writes ZF=0, replacing the result of `CMP`.
> - **C: jumps.** EAX becomes 8, as in B, but `LEA` writes no flags.
>
> B and C leave the same value in EAX and take different paths. The value in EAX *now* is not what decides.

### Conceptual Why + Worked Example

#### Why: the jump reads flags, not operands

**`Jcc`** is the family name for conditional jumps: `J` for jump, `cc` for a "condition code" such as `E` or `NZ`. A `Jcc` does one of two things:

- **Taken:** the condition is true, so EIP/RIP moves to the target label.
- **Falls through:** the condition is false, so execution continues with the next instruction.

A `Jcc` has no operands to compare. Its only operand is the destination. It does not remember that a `CMP` ever ran, and it does not change any flag.

| Mnemonics (same instruction) | Taken when | Short opcode byte | Typical question |
| --- | --- | --- | --- |
| `JE` / `JZ` | ZF=1 | `74` | Equal? Result zero? |
| `JNE` / `JNZ` | ZF=0 | `75` | Different? Result nonzero? |
| `JS` | SF=1 | `78` | Top bit of result set? |
| `JNS` | SF=0 | `79` | Top bit of result clear? |
| `JC` | CF=1 | `72` | Carry or borrow happened? |
| `JNC` | CF=0 | `73` | No carry or borrow? |

`JE` and `JZ` produce identical bytes. Use `JE` when you mean "the two values matched" and `JZ` when you mean "the result was zero".

**Disassembler note:** `objdump` and GDB print byte `72` as `jb` and byte `73` as `jae`. These are other spellings of `jc` and `jnc`. Read them that way for now; the next unit explains the names.

#### The procedure

1. Find the `Jcc` and name the flag it reads.
2. Walk backward along the executed path to the **last instruction that wrote that flag**.
3. Compute the flag using the values and **operand width** at that moment.
4. Decide: taken or fall through.
5. Repeat with the flag flipped, so you know what the other path does.

#### Worked example: classify a byte (x86-32)

**Specification.** Exit with status 0 if the byte is zero, 2 if its top bit is set, 3 if it is otherwise odd, and 4 if it is otherwise even.

```nasm
; classify.asm  (x86-32)
section .data
value:  db 0x84

section .text
global _start
_start:
    movzx eax, byte [value]   ; load the byte, clear the upper bits
    test  al, al              ; AL AND AL = AL, so flags describe AL itself
    mov   ebx, 0              ; preload status 0; MOV keeps the flags
    jz    finish              ; byte is zero
    js    top_set             ; same TEST still valid: JZ changed no flags
    test  al, 1               ; isolate bit 0 for a new question
    jnz   odd
    mov   ebx, 4
    jmp   finish              ; do not run into the other cases
top_set:
    mov   ebx, 2
    jmp   finish
odd:
    mov   ebx, 3
finish:
    mov   eax, 1              ; exit
    int   0x80
```

**State trace for `value = 0x84`** (a dash means "not yet relevant"):

| Instruction | AL | EBX | ZF | SF | CF | What happens next |
| --- | --- | --- | --- | --- | --- | --- |
| `movzx eax, byte [value]` | 84h | - | - | - | - | next line |
| `test al, al` | 84h | - | 0 | 1 | 0 | next line |
| `mov ebx, 0` | 84h | 0 | 0 | 1 | 0 | next line |
| `jz finish` | 84h | 0 | 0 | 1 | 0 | ZF=0: fall through |
| `js top_set` | 84h | 0 | 0 | 1 | 0 | SF=1: **taken** |
| `mov ebx, 2` | 84h | 2 | 0 | 1 | 0 | next line |
| `jmp finish` | 84h | 2 | 0 | 1 | 0 | exit with 2 |

#### Trace every path, not only the one that ran

```mermaid
flowchart TD
    A["test al, al"] --> B{"ZF = 1?"}
    B -->|yes| Z["status 0"]
    B -->|no| C{"SF = 1?"}
    C -->|yes| D["status 2"]
    C -->|no| E["test al, 1"]
    E --> F{"ZF = 0?"}
    F -->|yes| G["status 3"]
    F -->|no| H["status 4"]
```

| Input | First `TEST` | Second `TEST` | Status |
| --- | --- | --- | --- |
| `0x00` | ZF=1 | not reached | 0 |
| `0x84` | ZF=0, SF=1 | not reached | 2 |
| `0x07` | ZF=0, SF=0 | result 01h, ZF=0 | 3 |
| `0x0A` | ZF=0, SF=0 | result 00h, ZF=1 | 4 |

#### Run it and check your trace

```bash
nasm -f elf32 classify.asm -o classify.o
ld -m elf_i386 classify.o -o classify
./classify
echo $?
objdump -d -M intel classify
gdb -q ./classify
```

Inside GDB:

```text
set disassembly-flavor intel
starti
x/i $pc
stepi
p $eflags
```

Repeat `x/i $pc`, `stepi`, and `p $eflags`. Before each step on a `Jcc`, say out loud where you expect to land. `p $eflags` lists the flags that are set, so a missing name means that flag is 0. You can ignore `IF` and `PF` here.

**AT&T (GAS) lens.** Jump mnemonics are the same and take no size suffix. The comparison operands appear in reverse order:

| Intel | AT&T | Computes |
| --- | --- | --- |
| `cmp eax, ebx` | `cmpl %ebx, %eax` | EAX - EBX |
| `cmp eax, 10` | `cmpl $10, %eax` | EAX - 10 |
| `test al, 1` | `testb $1, %al` | AL AND 1 |
| `jc target` | `jc target` | reads CF |

#### x86-64 contrast: width changes the flags

The jumps work the same way in 64-bit mode. The trap is testing only part of a register.

```nasm
; width.asm  (x86-64)
section .text
global _start
_start:
    mov  rax, 0x100000000     ; only bit 32 is set
    mov  edi, 0
    test eax, eax             ; low 32 bits are zero: ZF=1
    jnz  second_check         ; not taken
    add  edi, 1
second_check:
    test rax, rax             ; all 64 bits: ZF=0
    jz   finish               ; not taken
    add  edi, 2
finish:
    mov  eax, 60              ; exit
    syscall
```

```bash
nasm -f elf64 width.asm -o width.o
ld width.o -o width
./width
echo $?
```

Your trace should predict status 3. The same register looks zero at 32 bits and nonzero at 64 bits.

**Windows x64 contrast:** `Jcc` and flag behavior are properties of the CPU, so they are the same on Windows. The exit code above is Linux-specific; a Windows program calls a DLL API instead.

### The Compare-Then-Branch Hazard

The usual idiom is `CMP` or `TEST`, then `Jcc` immediately after. An instruction in between is safe only if it leaves **the flag being read** unchanged. Overwriting a flag you still need is called **clobbering** it.

| Instruction in between | Effect on ZF, SF, CF |
| --- | --- |
| `mov`, `movzx`, `movsx`, `lea`, `not`, `jmp`, `Jcc`, `cdq`, `cqo` | all kept |
| `add`, `sub`, `adc`, `sbb`, `neg`, `cmp`, `test` | all rewritten |
| `and`, `or`, `xor` | ZF and SF rewritten, CF forced to 0 |
| `inc`, `dec` | ZF and SF rewritten, **CF kept** |
| `clc`, `stc`, `cmc`; `rol`, `ror` (nonzero count) | only CF changed |
| `shl`, `shr`, `sar` | rewritten if the count is nonzero, kept if it is zero |
| `mul`, `imul` | CF meaningful, ZF and SF undefined |
| `div`, `idiv` | all undefined |

"Undefined" means you must not rely on the value.

The classic bug is zeroing a register at the wrong moment:

```nasm
    cmp  eax, 10
    xor  ecx, ecx        ; BUG: result is 0, so ZF=1 whatever EAX was
    je   is_ten          ; always taken
```

There are two fixes: put `xor ecx, ecx` **before** the `cmp`, or use `mov ecx, 0`.

An intervening instruction can also be harmless for one jump and fatal for another:

```nasm
    add  eax, ebx        ; CF records the carry
    inc  esi             ; keeps CF, rewrites ZF and SF
    jc   carried         ; still reads the ADD
```

If you replace `inc esi` with `add esi, 1`, then `jc` reads the carry from ESI instead.

### Faded Example

> [!question] Fill the four blanks (x86-64)  
> **Specification.** Exit 10 if the 32-bit addition `val_a + val_b` carries. Otherwise exit 20 if the two values are equal. Otherwise exit 30.
>
> 
>
```nasm
; faded.asm
section .data
val_a:  dd 0xFFFFFFF0
val_b:  dd 0x00000020

section .text
global _start
_start:
    mov   eax, [rel val_a]
    mov   ebx, eax              ; untouched copy of val_a
    add   eax, [rel val_b]
    mov   edi, 10
    ____  finish                ; (1) leave if the ADD carried
    ____  ebx, [rel val_b]      ; (2) set flags, change no register
    ____  edi, 20               ; (3) load 20, keep those flags
    ____  finish                ; (4) leave if equal
    mov   edi, 30
finish:
    mov   eax, 60
    syscall
```
>
> Then predict the exit status for the pairs `(0xFFFFFFF0, 0x20)`, `(5, 5)`, `(5, 6)`, and `(0x80000000, 0x80000000)`.

> [!check]- Answer & Why
>
> 1. **`jc`**: the specification asks about carry, which is CF. The `mov edi, 10` before it is safe because `MOV` keeps flags.
> 2. **`cmp`**: it subtracts to set flags and keeps both operands. `sub` would destroy the copy in EBX.
> 3. **`mov`**: it loads the next status without disturbing ZF.
> 4. **`je`** (or `jz`): equal operands give a zero difference.
>
| Pair | After `add` | After `cmp` | Status |
| --- | --- | --- | --- |
| `(0xFFFFFFF0, 0x20)` | EAX=10h, CF=1 | not reached | 10 |
| `(5, 5)` | EAX=Ah, CF=0 | ZF=1 | 20 |
| `(5, 6)` | EAX=Bh, CF=0 | ZF=0 | 30 |
| `(0x80000000, 0x80000000)` | EAX=0, CF=1 | not reached | 10 |
>
> The last pair is equal, but the carry check comes first. Its `add` also sets ZF=1, which `jc` ignores.

### Boundary Conditions & Failure Modes

**1. `TEST` followed by `JC` or `JNC` decides nothing.** `TEST` always clears CF, so `JC` is never taken and `JNC` is always taken.

**2. `JS` after `CMP` does not mean "first value is smaller".** SF is only the top bit of the wrapped difference.

```nasm
    mov  al, 0x80        ; -128 as a signed byte
    cmp  al, 1           ; 80h - 01h = 7Fh: SF=0, OF=1
    js   smaller         ; not taken, although -128 < 1
```

The true result, -129, does not fit in a signed byte. Ordering comparisons need their own conditions, covered next unit.

**3. The width of the comparison matters.** With `EAX = 0x00000100`, `cmp al, 0` sets ZF=1, while `cmp eax, 0` sets ZF=0.

**4. Loading a zero does not set ZF.** After `mov eax, 0`, a following `jz` reads whatever an earlier instruction left there.

**5. A label can be reached from two places.** A `Jcc` just after a label may see different flags on each incoming path. Trace each path separately.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: trace by hand (x86-32)  
> Give the exit status, with the flags and direction at each of the three `Jcc` instructions. Do this before running it.
>
> 
>
```nasm
; exit1.asm
section .text
global _start
_start:
    mov   ecx, 0
    mov   eax, 0x000001FF
    add   al, 1
    inc   eax
    jc    p1
    add   ecx, 8
p1:
    jz    p2
    add   ecx, 1
p2:
    cmp   al, 2
    mov   al, 2
    js    p3
    add   ecx, 2
p3:
    mov   ebx, ecx
    mov   eax, 1
    int   0x80
```

> [!check]- Answer & Why  
> **Exit status: 1.**
>
| Step | EAX | ECX | ZF | SF | CF | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| `add al, 1` | 100h | 0 | 1 | 0 | 1 |  |
| `inc eax` | 101h | 0 | 0 | 0 | 1 |  |
| `jc p1` | 101h | 0 | 0 | 0 | 1 | taken |
| `jz p2` | 101h | 0 | 0 | 0 | 1 | fall through |
| `add ecx, 1` | 101h | 1 | 0 | 0 | 0 |  |
| `cmp al, 2` | 101h | 1 | 0 | 1 | 1 |  |
| `mov al, 2` | 102h | 1 | 0 | 1 | 1 |  |
| `js p3` | 102h | 1 | 0 | 1 | 1 | taken |
>
> `add al, 1` wraps AL only, so the carry goes to CF and not into AH.
>
> Diagnose a different answer:
>
> - **9** means you thought `inc` changes CF.
> - **0** means `jz` read the ZF from `add` instead of from `inc`.
> - **3** means you re-compared the new AL at `js`.

> [!question] Problem 2: author from a specification (x86-64)  
> Write a standalone NASM program that checks a dword named `header` in `.data`. The first matching rule wins:
>
> 1. Low byte is not `0x7F`: exit 1.
> 2. Bit 31 is set: exit 2.
> 3. Bits 8 to 15 are all zero: exit 3.
> 4. Otherwise: exit 0.
>
> Test it with `0x0000127F`, `0x8000007F`, `0x0000007F`, and `0x00001200`.
>
> **Transfer:** a teammate replaces the instruction that loads status 1 (placed between your first check and its jump) with `xor edi, edi` followed by `inc edi`. What happens now?

> [!check]- Answer & Why  
> One correct solution:
>
> 
>
```nasm
; exit2.asm
section .data
header: dd 0x0000127F

section .text
global _start
_start:
    mov  eax, [rel header]
    cmp  al, 0x7F
    mov  edi, 1
    jne  finish
    test eax, eax          ; SF = bit 31
    mov  edi, 2
    js   finish
    test eax, 0x0000FF00   ; select bits 8..15
    mov  edi, 3
    jz   finish
    mov  edi, 0
finish:
    mov  eax, 60
    syscall
```
>
> 
>
```bash
nasm -f elf64 exit2.asm -o exit2.o
ld exit2.o -o exit2
./exit2
echo $?
```
>
> Expected statuses for the four inputs are **0, 2, 3, 1**. The input `0x8000007F` matches rules 2 and 3, and rule 2 wins because it is checked first.
>
> **Transfer:** every input now exits 1. `inc edi` produces 1, which writes ZF=0, so `jne` is always taken. The result of `cmp al, 0x7F` is lost before anything reads it.
>
> **x86-32 version:** load with `[header]`, keep the status in EBX, and exit with `mov eax, 1` and `int 0x80`. The checks and jumps are unchanged.

### Retention Anchors

**Decision triggers**

- See a `Jcc`: ask which flag it reads, then which instruction wrote that flag last.
- Need "equal or different": `CMP`, then `JE` or `JNE`.
- Need "is this register zero": `TEST reg, reg`, then `JZ` or `JNZ`.
- Need "is any of these bits set": `TEST reg, mask`, then `JNZ`.
- Need "did it carry or borrow": the arithmetic instruction or `CMP`, then `JC` or `JNC`.

**Invariants**

- A `Jcc` reads flags, changes no flags, and compares nothing.
- A taken jump goes to the target; otherwise execution continues at the next instruction.
- Flags last until some instruction overwrites them.

**Error traps**

- "It compares EAX again." It does not. Only the stored flags count.
- "Any instruction can sit in between." `XOR`, `ADD`, and `INC` can change the decision.
- "`MOV` of zero sets ZF." `MOV` sets no flags.
- "`CMP EAX` and `CMP RAX` are the same test." They examine different widths.
