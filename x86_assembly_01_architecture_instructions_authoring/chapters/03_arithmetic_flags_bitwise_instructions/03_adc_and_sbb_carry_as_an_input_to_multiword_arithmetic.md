## ADC and SBB: Carry as an Input to Multi-Word Arithmetic

### Advance Organizer

**Goal.** By the end of this unit you can add or subtract integers that are wider than one register, using a *carry chain*: ADD then ADC (or SUB then SBB) across pieces held in registers or memory. You will predict, by hand, the carry or borrow handed from one piece to the next on both x86-32 and x86-64.

**Vocabulary first.**

| Term | Meaning in this unit |
| --- | --- |
| "word" in *multi-word* | One register-sized piece. This is **not** Intel's `WORD` (16 bits). |
| **limb** | The standard name for one register-sized piece of a big integer. Limb 0 holds the lowest bits. |
| `EDX:EAX` | A 64-bit value split across two registers: high limb in EDX, low limb in EAX. Its value is $\text{EDX}\cdot 2^{32} + \text{EAX}$. |
| `RDX:RAX` | The same idea on x86-64: a 128-bit value, $\text{RDX}\cdot 2^{64} + \text{RAX}$. |
| **carry chain** | A sequence of instructions in which each limb's carry-out (held in CF) becomes an input to the next limb. |

**One-line refreshers.**

- *ch00.it02:* An n-bit add keeps the result mod $2^n$, and the carry-out bit is discarded from the result. x86 records that bit in CF instead of losing it completely.
- *ch03.it02:* INC and DEC leave CF unchanged. NEG sets CF unless the operand was 0. CMP is a SUB that discards its result but still writes every arithmetic flag.

**When this procedure applies.**

| Value width | x86-32 | x86-64 |
| --- | --- | --- |
| ≤ 32 bits | one ADD/SUB | one ADD/SUB |
| 64 bits | **ADD + ADC** (or SUB + SBB) across a register pair | one ADD/SUB on 64-bit registers |
| 128 bits | **ADD + ADC + ADC + ADC** across 4 dword limbs | **ADD + ADC** across 2 qword limbs |

---

> [!question] Entry Prediction  
> On x86-32, `EDX:EAX = 0x00000000_FFFFFFFF` and `ECX:EBX = 0x00000000_00000001`. A first attempt at a 64-bit add is:
>
> 
>
```nasm
add eax, ebx
add edx, ecx
```
>
> Predict EAX, EDX, and CF after each instruction. Is the 64-bit result correct? Does the final CF warn you that something went wrong?

> [!check]- Answer & Why
>
| After | EAX | EDX | CF |
| --- | --- | --- | --- |
| `add eax, ebx` | `0x00000000` | `0x00000000` | 1 (carry out of bit 31) |
| `add edx, ecx` | `0x00000000` | `0x00000000` | 0 |
>
> The true sum is `0x00000001_00000000`, but the code produces `0x00000000_00000000`. The low limb's carry was real and CF recorded it. The second ADD then **overwrote** CF with its own carry-out (0) without ever reading the old value. The final CF=0 gives no warning, because the evidence was destroyed. The high limb needs three inputs (`EDX + ECX + carry`), and plain ADD accepts only two. That missing third input is the reason ADC exists.

---

### Conceptual Why + Worked Example

#### Why the carry has to travel: the decimal column picture

Add 47 + 38 by hand. In the ones column, 7 + 8 = 15, so you write 5 and carry 1. In the tens column you add **three** things: 4 + 3 + the carried 1 = 8. The answer is 85.

A carry chain does the same thing, except each "column" holds a whole 32-bit or 64-bit limb, so the base is $2^{32}$ or $2^{64}$ instead of 10. For a 64-bit add on x86-32 with $A = A_1\cdot 2^{32} + A_0$ and $B = B_1\cdot 2^{32} + B_0$:

$$
S_0 = (A_0 + B_0) \bmod 2^{32},\qquad c_0 = \begin{cases}1 & A_0 + B_0 \ge 2^{32}\\ 0 & \text{otherwise}\end{cases}
$$

$$
S_1 = (A_1 + B_1 + c_0) \bmod 2^{32}
$$

ADD computes $S_0$ and leaves $c_0$ in CF. The high limb then needs an instruction that also adds CF.

#### The two new instructions

| Instruction | Computes | CF afterward (n = operand width) |
| --- | --- | --- |
| `adc d, s` | $d \leftarrow d + s + \text{CF}$ | 1 if the full-precision $d + s + \text{CF}_{in} \ge 2^n$ (carry-out) |
| `sbb d, s` | $d \leftarrow d - s - \text{CF}$ | 1 if $d < s + \text{CF}_{in}$ as unsigned integers (borrow) |

- **Operand forms** are the same as for ADD/SUB: `reg, reg`, `reg, [mem]`, `[mem], reg`, `reg, imm`, and `[mem], imm` with an explicit size such as `dword`.
- **Flags.** Both instructions write CF, ZF, SF, OF (and PF, AF) from *their own* result, exactly as ADD and SUB do.
- **No early wraparound.** CF is added at full precision. The sum $s + \text{CF}$ is not first squeezed into n bits.

An edge case shows why that last point matters. Take `EAX = 5`, `s = 0xFFFFFFFF`, and CF = 1. Then `adc eax, 0xFFFFFFFF` adds exactly $2^{32}$, so EAX stays `5` and CF becomes **1**. The register looks unchanged, yet a carry really happened.

#### Worked Example A: a 64-bit add on x86-32

The two operands live in memory as `dq` values. Because x86 is little-endian, the **low dword sits at the lower address**:

| Address | `a` bytes | Limb |
| --- | --- | --- |
| `a+0 .. a+3` | `F0 FF FF FF` | low limb `0xFFFFFFF0` |
| `a+4 .. a+7` | `01 00 00 00` | high limb `0x00000001` |

```nasm
; add64_32.asm: 64-bit add on x86-32 using an ADD -> ADC carry chain
section .data
a:      dq 0x00000001_FFFFFFF0     ; A1:A0 = 1 : 0xFFFFFFF0
b:      dq 0x00000002_00000020     ; B1:B0 = 2 : 0x00000020

section .bss
sum:    resq 1

section .text
global _start
_start:
    mov  eax, [a]          ; EAX = low limb of a  (MOV writes no flags)
    mov  edx, [a+4]        ; EDX = high limb of a
    add  eax, [b]          ; low + low; CF = carry out of bit 31
    adc  edx, [b+4]        ; high + high + CF  (this is the carry hand-off)
    mov  [sum], eax        ; store low limb at the lower address
    mov  [sum+4], edx      ; store high limb at sum+4
    mov  ebx, edx          ; exit status = high limb (expected 4)
    mov  eax, 1            ; sys_exit
    int  0x80
```

**Hand trace.** OF uses the same-sign test from ch00.it04.

| After | EAX | EDX | CF | ZF | SF | OF | Why |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `mov eax,[a]` / `mov edx,[a+4]` | `FFFFFFF0` | `00000001` | ? | ? | ? | ? | MOV does not touch flags. They hold whatever came before. |
| `add eax,[b]` | `00000010` | `00000001` | **1** | 0 | 0 | 0 | `FFFFFFF0 + 20 = 1_00000010`, so the top bit falls out into CF. The operands have opposite signs, so OF=0. |
| `adc edx,[b+4]` | `00000010` | `00000004` | 0 | 0 | 0 | 0 | 1 + 2 + **1** = 4, with no carry out of bit 31. |

The result is `EDX:EAX = 0x00000004_00000010`. As a check, `0x1FFFFFFF0 + 0x200000020 = 0x400000010`. ✔

**Build, run, and compare.**

```bash
nasm -f elf32 add64_32.asm -o add64_32.o
ld -m elf_i386 add64_32.o -o add64_32
./add64_32; echo $?        # hand trace predicts 4
```

**Predict, run, compare in GDB.**

```bash
gdb -q ./add64_32
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) x/9i $pc               # confirm the instruction order
(gdb) stepi 3                # executes mov, mov, add
(gdb) info registers eax edx
(gdb) p $eflags              # trace predicts CF in the list
(gdb) stepi                  # executes adc
(gdb) info registers edx
(gdb) p $eflags              # trace predicts CF absent now
(gdb) stepi 2                # the two stores
(gdb) x/2wx &sum             # low dword first, then high dword
```

Ignore IF, PF, and AF in the `$eflags` listing for now. Match only the flags you traced.

#### Worked Example B: x86-64, where one ADD does it and 128 bits need the chain

On x86-64, the same 64-bit sum needs no chain at all, because the registers are already 64 bits wide:

```nasm
mov  rax, [rel a]
add  rax, [rel b]       ; RAX = 0x00000004_00000010, CF = 0 (no carry out of bit 63)
```

The chain comes back once the value is wider than a register. Here is a 128-bit add with two qword limbs, stored low limb first, which makes the whole 16-byte value little-endian:

```nasm
; add128_64.asm: 128-bit add on x86-64 using ADD -> ADC
section .data
x:      dq 0xFFFFFFFF_FFFFFFFF, 0x1     ; low limb, high limb
y:      dq 0x3, 0x2

section .bss
z:      resq 2

section .text
global _start
_start:
    mov  rax, [rel x]       ; low limb of x
    mov  rdx, [rel x+8]     ; high limb of x
    add  rax, [rel y]       ; CF = carry out of bit 63
    adc  rdx, [rel y+8]     ; high + high + CF
    mov  [rel z], rax
    mov  [rel z+8], rdx
    mov  rdi, rdx           ; exit status = low byte of high limb (expected 4)
    mov  eax, 60            ; sys_exit
    syscall
```

| After | RAX | RDX | CF | Why |
| --- | --- | --- | --- | --- |
| `add rax,[rel y]` | `0x00000000_00000002` | `0x1` | **1** | `FFFF…FFFF + 3` wraps past $2^{64}$, leaving 2. |
| `adc rdx,[rel y+8]` | `0x2` | `0x4` | 0 | 1 + 2 + 1 = 4 |

```bash
nasm -f elf64 add128_64.asm -o add128_64.o && ld add128_64.o -o add128_64
./add128_64; echo $?       # hand trace predicts 4
```

The procedure is identical in both modes. Only the limb width (32 or 64 bits) and the number of links change.

```mermaid
flowchart LR
    subgraph X32["x86-32: 128-bit value = 4 dword limbs"]
        L0["ADD limb 0<br/>bits 31..0"] -->|CF| L1["ADC limb 1<br/>bits 63..32"]
        L1 -->|CF| L2["ADC limb 2<br/>bits 95..64"]
        L2 -->|CF| L3["ADC limb 3<br/>bits 127..96"]
        L3 -->|final CF| U32["unsigned carry-out<br/>of the whole 128-bit sum"]
    end
    subgraph X64["x86-64: 128-bit value = 2 qword limbs"]
        Q0["ADD low qword<br/>bits 63..0"] -->|CF| Q1["ADC high qword<br/>bits 127..64"]
        Q1 -->|final CF| U64["unsigned carry-out<br/>of the whole 128-bit sum"]
    end
```

The x86-32 column of that diagram, written as code, reuses a single register. This works only because MOV never writes flags:

```nasm
mov eax, [x]     ; limb 0
add eax, [y]
mov [z], eax
mov eax, [x+4]   ; limb 1: the MOVs between links leave CF alone
adc eax, [y+4]
mov [z+4], eax
mov eax, [x+8]   ; limb 2
adc eax, [y+8]
mov [z+8], eax
mov eax, [x+12]  ; limb 3
adc eax, [y+12]
mov [z+12], eax  ; CF now = carry out of bit 127
```

#### Setting CF on purpose: CLC, STC, CMC

| Instruction | Effect | Other flags |
| --- | --- | --- |
| `clc` | CF ← 0 | unchanged |
| `stc` | CF ← 1 | unchanged |
| `cmc` | CF ← NOT CF | unchanged |

**STC demo: a uniform 64-bit increment of `EDX:EAX = 0x00000000_FFFFFFFF`.**

| After | EAX | EDX | CF |
| --- | --- | --- | --- |
| `stc` | `FFFFFFFF` | `00000000` | 1 |
| `adc eax, 0` | `00000000` | `00000000` | 1 |
| `adc edx, 0` | `00000000` | `00000001` | 0 |

This is equivalent to `add eax, 1` / `adc edx, 0`. Every link has the same shape, which matters when a chain is generated or repeated.

**CLC** does the same job for addition: `clc` followed by an all-ADC chain behaves like ADD followed by ADC. **CMC** flips a borrow flag into a "no borrow" flag. After `sub eax, ebx`, CF=1 means EAX was below EBX (unsigned); after `cmc`, CF=1 means it was not.

#### Which instructions are safe between links?

A chain stays intact only if nothing between the links writes CF unintentionally.

| Instruction | Effect on CF | Safe between links? |
| --- | --- | --- |
| MOV, MOVZX, MOVSX, MOVSXD, LEA | no flags written at all | ✔ |
| INC, DEC | CF preserved (ZF/SF/OF still written) | ✔ for CF |
| ADD, SUB, CMP, NEG, ADC, SBB | CF overwritten from *this* result | ✘ unless it is the next link |
| CLC / STC / CMC | CF deliberately set | ✔ only if intended |
| `xor r32, r32` (zeroing idiom) | not flag-neutral; full details with the bitwise instructions | ✘; inside a chain, zero with `mov r32, 0` |
| `int 0x80` / `syscall` | design rule: treat as a chain boundary | finish or capture CF first |

#### Syntax and platform lens

| Intel (NASM) | AT&T (GAS) | Note |
| --- | --- | --- |
| `add eax, [b]` | `addl b, %eax` | source first, size suffix `l` |
| `adc edx, [b+4]` | `adcl b+4, %edx` |  |
| `sbb edx, ecx` | `sbbl %ecx, %edx` | computes EDX − ECX − CF. The **last** operand is the destination. |
| `sbb rdx, [rel y+8]` | `sbbq y+8(%rip), %rdx` | `sym(%rip)` is AT&T's RIP-relative form |
| `clc` / `stc` / `cmc` | `clc` / `stc` / `cmc` | identical |

**Windows contrast.** ADC, SBB, and CF are CPU semantics, so nothing changes on Windows. What differs is the compiler surface. MSVC has no built-in 128-bit integer type; it provides `_addcarry_u64` and `_subborrow_u64` intrinsics (`<intrin.h>`) that are designed to compile to ADD/ADC and SUB/SBB chains. GCC and Clang on Linux provide `unsigned __int128`.

**See a compiler build a chain** (verify on your own VM; exact registers vary by GCC version):

```bash
printf 'unsigned __int128 add128(unsigned __int128 a, unsigned __int128 b){return a+b;}\n' > add128.c
gcc -O2 -S -masm=intel -o - add128.c      # look for an add followed by an adc
printf 'unsigned long long add64(unsigned long long a, unsigned long long b){return a+b;}\n' > add64.c
gcc -m32 -O2 -S -masm=intel -o - add64.c  # needs gcc-multilib; look for add then adc on 32-bit regs
```

---

### Faded Example

A 64-bit **subtraction** on x86-32: `A − B` with `A = 0x00000005_00000010` and `B = 0x00000002_00000020`.

```nasm
; sub64_32.asm
section .data
a:      dq 0x00000005_00000010
b:      dq 0x00000002_00000020

section .bss
diff:   resq 1

section .text
global _start
_start:
    mov  eax, [a]
    mov  edx, [a+4]
    ____ eax, [b]          ; (1) the instruction that starts the chain
    ____ edx, [b+4]        ; (2) the instruction that continues it
    mov  [diff], eax
    mov  [diff+4], edx
    mov  ebx, edx          ; exit status = high limb
    mov  eax, 1
    int  0x80
```

| After | EAX | EDX | CF | SF |
| --- | --- | --- | --- | --- |
| (1) | (3) ____ | `00000005` | (4) __ | (5) __ |
| (2) | same | (6) ____ | (7) __ | 0 |

> [!question] Fill blanks (1)–(7), then predict `echo $?`.  
> Build with `nasm -f elf32 sub64_32.asm -o sub64_32.o && ld -m elf_i386 sub64_32.o -o sub64_32`.

> [!check]- Answer & Why
>
> 1. **`sub`**. The low limb has no incoming borrow, so the chain must *establish* CF itself rather than read a stale one.
> 2. **`sbb`**. The high limb must subtract the borrow the low limb produced.
> 3. **`0xFFFFFFF0`**, because `0x10 − 0x20` wraps mod $2^{32}$.
> 4. **CF = 1**. Unsigned, 0x10 < 0x20, so the low limb borrowed from the high limb.
> 5. **SF = 1**. Bit 31 of `0xFFFFFFF0` is 1. (OF = 0: 16 − 32 = −16 fits in the signed range.)
> 6. **`0x00000002`**: 5 − 2 − **1** = 2.
> 7. **CF = 0**. Unsigned, 5 ≥ 2 + 1, so no borrow out of the whole 64-bit value.
>
> `echo $?` prints **2**. Check: `0x500000010 − 0x200000020 = 0x2FFFFFFF0`, so the high limb is 2 and the low limb is `FFFFFFF0`. ✔ If you wrote `sub` in both blanks, the high limb would be 3: the borrow is lost exactly as the carry was lost in the Entry Prediction.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "A carry chain can begin with ADC."

ADC always reads CF, and CF always holds *something*: the leftover result of whatever flag-writing instruction ran last.

```nasm
cmp  eax, ebx          ; earlier code: EAX=3, EBX=5, so 3 < 5 unsigned and CF = 1
mov  eax, [a]          ; MOVs keep that stale CF = 1 alive
mov  edx, [a+4]
adc  eax, [b]          ; BUG: FFFFFFF0 + 20 + 1 = 0x11, so the result is off by one
adc  edx, [b+4]
```

With Worked Example A's data, the result becomes `0x00000004_00000011` instead of `…_00000010`. Nothing faults; the answer is just quietly wrong.

**Fix:** start every chain with ADD/SUB, or with `clc` (or `stc` for an increment) immediately before an all-ADC body.

#### Misconception 2: "Flags persist unchanged until something reads them."

Flags are not a saved note. They are **overwritten by the next instruction that writes them**, whether or not that instruction has anything to do with your chain.

```nasm
mov  esi, a
mov  eax, [esi]
add  eax, [b]          ; CF = 1 (the real carry)
add  esi, 4            ; BUG: an unrelated pointer step rewrites CF from esi+4, so CF = 0
mov  edx, [esi]
adc  edx, [b+4]        ; adds 0 instead of 1, so the high limb is 3, not 4
```

Three fixes all keep CF intact:

- **Use a displacement instead of moving the pointer:** `mov edx, [esi+4]`.
- **Use LEA:** `lea esi, [esi+4]`. As in ch02.it04, LEA evaluates the address formula without touching memory, and it also writes no flags.
- **Use INC/DEC** for pointer or counter steps when a step of 1 fits, since they preserve CF.

#### Other edges

| Situation | What breaks | Rule |
| --- | --- | --- |
| `inc eax` / `adc edx, 0` as a 64-bit increment | INC never sets CF from its own carry, so ADC adds a stale CF | use `add eax, 1` or `stc` + `adc` |
| Testing the whole value for zero with ZF after the chain | ZF reflects **only the last limb's** result | combine limbs explicitly; never trust chain ZF |
| Processing high limb before low | carries flow upward only | always go low limb → high limb |
| Reading OF from a middle link | meaningless for the whole number | after the **last** link, CF = unsigned carry/borrow of the whole value and OF = signed overflow of the whole value (ch00.it04's tests, applied to the top limb) |
| `add rax, …` assembled with `-f elf32` | 64-bit registers do not exist in 32-bit mode; NASM rejects it | on x86-32, 64-bit math means 32-bit limbs |
| `xor ebx, ebx` to clear a register mid-chain | not flag-neutral | use `mov ebx, 0` |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit 1: Unassisted production (x86-64)  
> Write `sub128_64.asm`, a standalone NASM program that computes the 128-bit difference `X − Y` with `X = 5` and `Y = 7`. Store each value as two qwords (low limb first), store the 128-bit result in `.bss`, and exit with status = the **final borrow** (0 or 1). Do not use `xor` for zeroing. Before running, trace RAX, RDX, and CF after each link, and predict `echo $?`.

> [!check]- Answer & Why
>
> 
>
```nasm
; sub128_64.asm
section .data
x:      dq 5, 0                ; low limb, high limb
y:      dq 7, 0

section .bss
d:      resq 2

section .text
global _start
_start:
    mov  rax, [rel x]
    mov  rdx, [rel x+8]
    sub  rax, [rel y]          ; establishes CF: 5 - 7 borrows
    sbb  rdx, [rel y+8]        ; 0 - 0 - CF
    mov  [rel d], rax
    mov  [rel d+8], rdx
    mov  edi, 0                ; flag-neutral zero; also clears bits 63:32 of RDI
    adc  edi, 0                ; EDI = 0 + 0 + CF, capturing the final borrow
    mov  eax, 60
    syscall
```
>
| After | RAX | RDX | CF |
| --- | --- | --- | --- |
| `sub` | `0xFFFFFFFF_FFFFFFFE` | `0` | 1 |
| `sbb` | same | `0xFFFFFFFF_FFFFFFFF` | 1 |
| `adc edi, 0` | — | — | EDI = 1 |
>
> `echo $?` prints **1**. The borrow passed *through* a high limb that was 0 on both sides: 0 − 0 − 1 wraps to all ones and borrows again. The final CF=1 says X < Y as unsigned 128-bit numbers, and the stored result is $2^{128} - 2$, the two's-complement pattern for −2. The `mov edi, 0` / `adc edi, 0` pair turns CF into a value you can return, because MOV does not disturb the flag you are about to read.
>
> Build: `nasm -f elf64 sub128_64.asm -o sub128_64.o && ld sub128_64.o -o sub128_64`.

> [!question] Exit 2: Transfer (64-bit negate on x86-32)  
> Compilers negate a 64-bit `EDX:EAX` on x86-32 with:
>
> 
>
```nasm
neg  eax
adc  edx, 0
neg  edx
```
>
> (a) Trace it for `EDX:EAX = 0x00000000_00000001` and for `0x00000001_00000000`.  
> (b) Explain why the high limb needs the low limb's CF.  
> (c) What result does the first input give if `adc edx, 0` is replaced by `add edx, 0`?

> [!check]- Answer & Why  
> **(a)**
>
| Input | after `neg eax` | after `adc edx,0` | after `neg edx` | Result |
| --- | --- | --- | --- | --- |
| `0_00000001` | EAX=`FFFFFFFF`, CF=1 | EDX=1 | EDX=`FFFFFFFF` | `FFFFFFFF_FFFFFFFF` = −1 ✔ |
| `1_00000000` | EAX=0, CF=0 | EDX=1 | EDX=`FFFFFFFF` | `FFFFFFFF_00000000` = $-2^{32}$ ✔ |
>
> **(b)** Over 64 bits, $-x = \lnot x + 1$. The "+1" lands in the low limb and carries into the high limb only when the low limb is 0. So the high limb is $\lnot hi + [lo = 0] = -hi - 1 + [lo=0] = -(hi + [lo \ne 0])$. NEG (ch03.it02) sets CF exactly when its operand was nonzero, so `adc edx, 0` forms $hi + [lo \ne 0]$ and the final `neg` finishes the job.
>
> **(c)** `add edx, 0` ignores CF, so EDX = −0 = 0 and the result is `0x00000000_FFFFFFFF` = 4,294,967,295 instead of −1. It is the same lost-carry bug as the Entry Prediction, in disguise.

> [!question] Exit 3: Diagnose  
> A 96-bit (three-limb) add on x86-32 occasionally gives a top limb that is one too small:
>
> 
>
```nasm
mov  eax, [x]
add  eax, [y]
mov  [z], eax
mov  eax, [x+4]
adc  eax, [y+4]
mov  [z+4], eax
add  ebx, 1            ; count limbs processed
mov  eax, [x+8]
adc  eax, [y+8]
mov  [z+8], eax
```
>
> Name the faulty line, explain exactly when the output is wrong, and give two fixes that keep the counter.

> [!check]- Answer & Why  
> The faulty line is `add ebx, 1`. It writes CF from `EBX + 1`, which almost never carries, so it usually replaces the limb-1 carry with 0. The output is wrong exactly when limb 1 produced a carry: the top limb then comes out one too small. That matches "occasionally".
>
> Fixes:
>
> - `inc ebx`, because INC preserves CF.
> - `lea ebx, [ebx+1]`, because LEA writes no flags.
> - Alternatively, move the counter update after the last `adc`.
>
> This is Misconception 2 in practice: an "unrelated" instruction still owns the flags it writes.

---

### Retention Anchors

**Decision triggers**

- *Value wider than one register?* Build a carry chain and process limbs low → high.
- *First link?* ADD or SUB. Use CLC/STC + ADC/SBB only when you deliberately want every link to have the same shape.
- *Every later link?* ADC (for addition) or SBB (for subtraction).
- *Need housekeeping between links?* Use only MOV, LEA, or INC/DEC. Any other instruction is suspect until you have checked its flag effects.
- *x86-64 and ≤ 64 bits?* Use one ADD/SUB and no chain. *x86-32 and 64 bits?* Use ADD + ADC.

**Invariants**

- Between links, CF = the carry or borrow out of the previous limb, and nothing else.
- $\text{ADC: } d \leftarrow d + s + \text{CF}$ and $\text{SBB: } d \leftarrow d - s - \text{CF}$, computed at full precision.
- After the last link: CF = unsigned carry/borrow of the whole value, OF = signed overflow of the whole value, and ZF = top limb only.
- Multi-limb values in memory: low limb at the lowest address (little-endian all the way through).

**Common error traps**

- Plain ADD/SUB on a high limb, which silently drops the carry.
- Starting with ADC/SBB and inheriting a stale CF from an earlier CMP or ADD.
- `add esi, 4`, `cmp`, or `xor` placed mid-chain.
- `inc eax` used as the low link of a multi-limb increment.
- AT&T `sbbl %ecx, %edx` misread as ECX − EDX (the destination is the **last** operand).
- Trusting ZF after a chain to mean "the whole number is zero".

**Next unit (ch03.it04):** MUL and IMUL, where the register-pair picture you used here reappears, because a product can be twice as wide as its inputs.
