## Capstone A: Spec-to-Routine Authoring Across ABIs

### Advance Organizer

**Goal.** Turn a one-line description of a routine (a *spec*) into working standalone NASM code for x86-32 (cdecl) and x86-64 (System V), add a paper-only Windows x64 translation, and defend the result with hand-traced edge cases.

**Refreshers.**

- *Hand-tracing (ch08.it03):* you follow an unseen routine one instruction at a time, recording registers, flags, memory, and stack in four columns.
- *Floating point in the ABIs (ch07.it04):* doubles travel in XMM registers, and System V returns them in XMM0.
- *Harness lab (ch06.it08):* a small C program calls your assembly routine and checks the answers.
- *Win64 contrast (ch06.it06):* Windows x64 passes arguments in RCX, RDX, R8, R9, reserves 32 bytes of shadow space, and preserves a different register set.

**Applies when** you must write a routine from a description alone, with no compiler output to copy. This unit adds three tools:

- a **divergence checklist** for moving a routine between ABIs;
- **edge-case test design**, which derives tests from the types;
- **debug triage by symptom**, which tells you which GDB view to open first.

The unit follows this loop:

```mermaid
flowchart TD
  S["Spec in words"] --> P["C prototype: types fix widths and signedness"]
  P --> M["Arg/return map per ABI (divergence checklist)"]
  M --> B["Write the body against the map"]
  B --> A["Conformance audit: preserved set, DF, stack balance, alignment, return register"]
  A --> E["Edge cases derived from the types; hand-trace each"]
  E --> R["Run the C harness"]
  R -->|all pass| D["Done"]
  R -->|any failure| T["Triage by symptom: pick the first GDB view"]
  T -->|first row where GDB differs from your trace| E
```

The loop closes on itself: a failing test sends you back to the hand trace, not to guessing.

---

> [!question] Entry Prediction  
> A student writes a 32-bit `mem_cmp` (compare `n` bytes of two buffers, return a negative, zero, or positive number). It passes `"abc"` versus `"abd"` and `"abc"` versus `"abc"`, so the student calls it finished. The body is:
>
> 
>
```nasm
.loop:
    movsx eax, byte [esi]     ; widen with sign extension
    movsx edx, byte [edi]
    sub   eax, edx
    jnz   .done
    inc   esi
    inc   edi
    dec   ecx                 ; ECX = n on entry
    jnz   .loop               ; body runs first, test comes last
.done:
```
>
> Predict the result for (1) `n = 0` and (2) `a = {0x00}`, `b = {0xFF}`, `n = 1`, where the spec says bytes are **unsigned**.

> [!check]- Answer & Why  
> **(1) n = 0 fails.** The loop tests at the bottom, so the body runs once even when there is nothing to compare. It reads one byte from each buffer that the caller said not to touch. If those bytes differ, the routine returns a nonzero value instead of 0. If they are equal, `dec ecx` turns 0 into `0xFFFFFFFF`, ZF stays 0, and the loop keeps going for billions of laps or until it hits memory it cannot read.
>
> **(2) 0x00 versus 0xFF fails.** `movsx` reads 0xFF as -1, so EAX = 0 - (-1) = +1, a positive answer. Unsigned bytes make the true difference 0 - 255 = -255, which is negative. The routine reports the wrong ordering.
>
> Both bugs are invisible to ASCII text tests, because ASCII bytes stay below 0x80 and the loop never runs with a zero count. This is the first misconception: **passing the happy path (the typical input everyone tries first) does not make a routine finished.** The edges come from the types, and we derive them deliberately below.

---

### Conceptual Why + Worked Example

**Why the steps are in this order.** Each step removes one freedom that would otherwise let a mistake in:

- The *prototype* fixes every width and signedness.
- The *argument/return map* fixes where each value lives, so the body never has to guess.
- The *audit* checks the contract with the caller.
- *Edge cases* are the inputs where a width, a sign, or an empty range changes the answer.

We now build one routine completely.

#### Step 1 — Spec to prototype

> **Spec:** `mem_cmp` compares `n` unsigned bytes of two buffers. It returns `a[i] - b[i]` for the first index `i` where they differ, or 0 if all `n` bytes match. When `n == 0` it must not read either buffer.

```c
int mem_cmp(const unsigned char *a, const unsigned char *b, size_t n);
```

`size_t` is 4 bytes in ILP32 (x86-32) and 8 bytes in LP64 (Linux x86-64). The count register therefore has a different width in each build.

#### Step 2 — Argument/return map (before any instruction)

| Item | x86-32 cdecl | x86-64 System V |
| --- | --- | --- |
| `a` | `[ebp+8]` | RDI |
| `b` | `[ebp+12]` | RSI |
| `n` | `[ebp+16]` (4 bytes) | RDX (8 bytes) |
| return `int` | EAX | EAX |
| scratch we may freely use | EAX, ECX, EDX | RAX, RCX, RDX, RSI, RDI, R8–R11 |
| must restore if used | EBX, ESI, EDI, EBP | RBX, RBP, R12–R15 |

cdecl pushes arguments right to left, so `n` is pushed first and `a` last. `a` therefore sits closest to the return address, at the lowest address.

#### Step 3 — x86-32 cdecl body

```nasm
; mem_cmp32.asm        nasm -f elf32
global mem_cmp
section .text
mem_cmp:                        ; int mem_cmp(const uchar *a, const uchar *b, size_t n)
    push ebp
    mov  ebp, esp
    push esi                    ; we will use ESI and EDI, which are callee-saved
    push edi
    mov  esi, [ebp+8]           ; a
    mov  edi, [ebp+12]          ; b
    mov  ecx, [ebp+16]          ; n = bytes remaining
    xor  eax, eax               ; default result 0 (covers n == 0 and all-equal)
.loop:
    test ecx, ecx               ; PRE-test: n == 0 means touch nothing
    jz   .done
    movzx eax, byte [esi]       ; zero-extend: bytes are unsigned
    movzx edx, byte [edi]
    sub  eax, edx               ; difference; ZF = 1 when bytes are equal
    jnz  .done                  ; first mismatch: EAX already holds the answer
    inc  esi
    inc  edi
    dec  ecx
    jmp  .loop
.done:
    pop  edi                    ; LIFO: reverse of the push order
    pop  esi
    pop  ebp
    ret                         ; cdecl: the caller removes the arguments
```

The routine is a **leaf** (it calls nothing), so stack alignment never matters inside it. Its shape comes from the Entry Prediction: `test`/`jz` at the top means `n == 0` never reaches a `movzx`.

#### Step 4 — Concrete four-column trace

Input: `a = {0x41, 0x00}` at 0x0804A000, `b = {0x41, 0xFF}` at 0x0804A010, `n = 2`. Entry ESP is assumed to be 0xFFFFD000 for illustration.

**Stack after the prologue** (stack grows toward lower addresses):

| Address | Contents | Owner |
| --- | --- | --- |
| 0xFFFFD00C | `n` = 2 | caller (arg 3) |
| 0xFFFFD008 | `b` = 0x0804A010 | caller (arg 2) |
| 0xFFFFD004 | `a` = 0x0804A000 | caller (arg 1) |
| 0xFFFFD000 | return address | pushed by CALL |
| 0xFFFFCFFC | saved EBP ← **EBP** | prologue |
| 0xFFFFCFF8 | saved ESI | prologue |
| 0xFFFFCFF4 | saved EDI ← **ESP** | prologue |

**Registers and flags through the loop:**

| After instruction | Registers | Flags | Memory touched |
| --- | --- | --- | --- |
| `mov esi/edi/ecx` | ESI=0804A000, EDI=0804A010, ECX=2 | unchanged | reads 3 stack slots |
| `xor eax,eax` | EAX=0 | ZF=1, CF=OF=SF=0 | none |
| `test ecx,ecx` | none | ZF=0 | none |
| `movzx eax,[esi]` | EAX=0x41 | unchanged | reads a[0] |
| `movzx edx,[edi]` | EDX=0x41 | unchanged | reads b[0] |
| `sub eax,edx` | EAX=0 | ZF=1, CF=0, SF=0, OF=0 | none |
| `jnz .done` | none | not taken (ZF=1) | none |
| `inc esi; inc edi` | ESI=…A001, EDI=…A011 | ZF=0; CF stays 0 | none |
| `dec ecx` | ECX=1 | ZF=0 | none |
| lap 2: `movzx` ×2 | EAX=0x00, EDX=0xFF | unchanged | reads a[1], b[1] |
| `sub eax,edx` | EAX=**0xFFFFFF01** | CF=1, ZF=0, SF=1, OF=0 | none |
| `jnz .done` | none | **taken** | none |

Reading the last `sub`:

- 0 - 255 needs a borrow, so CF = 1.
- The signed result is -255, which fits in 32 bits, so OF = 0.
- Its bit pattern is 0xFFFFFF01, so the routine returns -255, a negative value, as the spec requires.

One placement hazard: `jnz` must come immediately after `sub`. If `inc esi` sat between them, it would overwrite ZF and the branch would test the wrong thing.

#### Step 5 — Divergence checklist → x86-64 System V

Walk the checklist top to bottom and record what changes:

| Checklist item | x86-32 cdecl | x86-64 System V | Windows x64 (paper) |
| --- | --- | --- | --- |
| **Registers** (arguments) | stack: `[ebp+8]`, `+12`, `+16` | RDI, RSI, RDX | RCX, RDX, R8 (+32 bytes shadow space) |
| **Syscall mechanism** | `int 0x80`; number in EAX; args in EBX, ECX, EDX, ESI, EDI, EBP | `syscall`; number in RAX; args in RDI, RSI, RDX, R10, R8, R9; RCX and R11 clobbered | no stable public numbers; call a DLL API |
| **Stack slots** | 4 bytes; return address at `[ebp+4]` | 8 bytes; return address at `[rbp+8]` | 8 bytes, plus shadow space |
| **Alignment** | 16 at the CALL boundary (modern GCC code assumes it) | RSP ≡ 0 mod 16 before CALL; 128-byte red zone for leaf routines | 16; no red zone |
| **Preserved set** | EBX, ESI, EDI, EBP | RBX, RBP, R12–R15 | RBX, RBP, RDI, RSI, R12–R15, XMM6–XMM15 |
| **Return location** | EAX (EDX:EAX for 64-bit values); doubles in ST0 | RAX (RDX:RAX for pairs); doubles in XMM0 | RAX; doubles in XMM0 |

`mem_cmp` makes no syscalls, so that row only reminds you it exists. Applying the other rows:

```nasm
; mem_cmp64.asm        nasm -f elf64
global mem_cmp
section .text
mem_cmp:                        ; RDI = a, RSI = b, RDX = n (8 bytes)
    xor  eax, eax               ; also zeroes RAX[63:32]
.loop:
    test rdx, rdx               ; FULL 64-bit count: "test edx,edx" would be a bug
    jz   .done
    movzx eax, byte [rdi]
    movzx ecx, byte [rsi]
    sub  eax, ecx
    jnz  .done
    inc  rdi
    inc  rsi
    dec  rdx
    jmp  .loop
.done:
    ret                         ; leaf: no stack use, no callee-saved register touched
```

Compared with the 32-bit version, the prologue, the saves, and the stack reads are all gone, because everything fits in caller-saved registers. This refutes the second misconception: **a fix that makes the 32-bit version work does not carry over to the 64-bit version.** A literal port of the 32-bit `test ecx, ecx` becomes `test edx, edx`. That tests only the low 32 bits of a `size_t` (`0x1_0000_0000` has low half 0), so the routine would wrongly treat a huge count as empty. [Inference: such a huge count could not be allocated in most labs, so the bug would stay invisible until it appeared in real use.] This one is caught on paper, not by running.

#### Step 6 — Windows x64 paper translation (not assembled in this lab)

Arguments arrive in RCX, RDX, R8. Of the registers we need, RAX, RCX, RDX, R8, and R9 are all volatile (caller-saved), so nothing needs saving. The routine is a leaf, so it needs no shadow space of its own.

```nasm
mem_cmp:                        ; Win64: RCX = a, RDX = b, R8 = n
    xor   eax, eax
.loop:
    test  r8, r8
    jz    .done
    movzx eax,  byte [rcx]
    movzx r9d,  byte [rdx]
    sub   eax,  r9d
    jnz   .done
    inc   rcx
    inc   rdx
    dec   r8
    jmp   .loop
.done:
    ret
```

If it called another function, it would first have to reserve 32 bytes of shadow space and keep RSP 16-byte aligned. Doing so would also change the entry arithmetic, because the CALL already pushed 8 bytes.

#### Step 7 — Edge cases derived from the types

Edge-case test design starts with the prototype, not with imagination:

| Parameter kind | Widths (ILP32 / LP64) | Edges to test |
| --- | --- | --- |
| `size_t n` | 4 / 8 | 0, 1, 2 (first count that loops), high bits set (paper only) |
| signed `int i` | 4 / 4 | 0, 1, -1, INT_MIN, INT_MAX |
| pointer | 4 / 8 | odd (unaligned) address, same pointer twice, NULL only when the spec allows it (here: `n == 0`) |
| byte data | 1 | 0x00, 0x7F, 0x80, 0xFF |
| string | n/a | empty `""`, length 1, exactly at a bound, longer than the bound |
| `double` | 8 | +0.0, -0.0, negative values |

```c
/* test_mem_cmp.c: shared by the 32-bit and 64-bit builds */
#include <assert.h>
#include <stddef.h>
#include <stdio.h>

int mem_cmp(const unsigned char *a, const unsigned char *b, size_t n);

int main(void) {
    unsigned char p[8] = {0x41,0x00,0x80,0x10,0x20,0x30,0x40,0x50};
    unsigned char q[8] = {0x41,0xFF,0x7F,0x10,0x20,0x30,0x40,0x51};

    assert(mem_cmp(NULL, NULL, 0) == 0);   /* n == 0: no read allowed          */
    assert(mem_cmp(p, q, 1)       == 0);   /* equal single byte                */
    assert(mem_cmp(p, q, 2)       == -255);/* 0x00 vs 0xFF: unsigned           */
    assert(mem_cmp(p+2, q+2, 1)   == 1);   /* 0x80 vs 0x7F: signed read flips  */
    assert(mem_cmp(p+1, q+1, 1)   == -255);/* odd start address                */
    assert(mem_cmp(p+3, q+3, 5)   == -1);  /* mismatch only in the last byte   */
    assert(mem_cmp(p, p, 8)       == 0);   /* same pointer                     */
    puts("all mem_cmp checks passed");
    return 0;
}
```

The expected values were derived by hand, for example `0x80 - 0x7F = 1` and `0x50 - 0x51 = -1`.

#### Step 8 — Build, run, inspect

```bash
# 32-bit (needs gcc-multilib in the VM)
nasm -f elf32 mem_cmp32.asm -o mem_cmp32.o
gcc -m32 -no-pie test_mem_cmp.c mem_cmp32.o -o t32 && ./t32

# 64-bit
nasm -f elf64 mem_cmp64.asm -o mem_cmp64.o
gcc -no-pie test_mem_cmp.c mem_cmp64.o -o t64 && ./t64

# Predict-run-compare in GDB (32-bit shown)
gdb -q ./t32
(gdb) set disassembly-flavor intel
(gdb) break *mem_cmp
(gdb) run
(gdb) x/4wx $esp            # return address, a, b, n: match your stack table
(gdb) display/i $pc
(gdb) stepi                 # repeat; compare registers with your trace rows
(gdb) info registers eflags
```

**AT&T reading lens.** `objdump -d` prints AT&T unless you pass `-M intel`. Source comes first, registers get `%`, immediates get `$`, and a size suffix appears:

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `mov esi, [ebp+8]` | `movl 8(%ebp), %esi` |
| `movzx eax, byte [esi]` | `movzbl (%esi), %eax` |
| `sub eax, edx` | `subl %edx, %eax` |
| `test rdx, rdx` | `testq %rdx, %rdx` |
| `movzx ecx, byte [rsi+rax]` | `movzbl (%rsi,%rax), %ecx` |
| `mov byte [rdi+rax], 0` | `movb $0, (%rdi,%rax)` |
| `addsd xmm0, [rdi]` | `addsd (%rdi), %xmm0` |

The hazard is `cmp`: Intel `cmp eax, edx` is AT&T `cmpl %edx, %eax`. Both mean "compute eax − edx," so a following `jae` still means "EAX ≥ EDX unsigned."

---

### Faded Example

Spec: `double sum_d(const double *p, size_t n);` returns the sum of `n` doubles, and `+0.0` when `n == 0`. This is the System V version, whose arguments are `p` in RDI and `n` in RSI, and whose result goes in XMM0.

```nasm
global sum_d
section .text
sum_d:
    ____ xmm0, xmm0          ; (1) zero the accumulator
.loop:
    test ____, ____          ; (2) is the remaining count zero?
    jz   .done
    addsd xmm0, [____]       ; (3) add *p into the low lane
    add  ____, 8             ; (4) step to the next double
    dec  ____                ; (5) one fewer remaining
    jmp  .loop
.done:
    ret
```

> [!question] Faded Steps  
> (a) Fill in blanks (1)–(5).  
> (b) Predict the low 64 bits of XMM0 as hex after each lap for `p = {1.5, 2.25}`, `n = 2`.  
> (c) State the Win64 register changes, and say why the x86-32 cdecl version is not asked for here.

> [!check]- Answer & Why  
> **(a)** (1) `pxor` (or `xorps`), which zeroes all 128 bits and gives `+0.0` for the `n == 0` case. (2) `rsi, rsi`, a full 64-bit test because `n` is a `size_t`. (3) `rdi`, a scalar memory operand needs no 16-byte alignment, unlike packed `movaps`. (4) `rdi`, which advances by 8 bytes because each double is 8 bytes wide. (5) `rsi`.
>
> **(b)** Start: `0x0000000000000000`. After lap 1: 1.5 = `0x3FF8000000000000`. After lap 2: 1.5 + 2.25 = 3.75 = `0x400E000000000000` (exponent field 0x400, fraction bits `.875` = `0xE000000000000`). Verify with `p/x $xmm0.v2_int64` and `p $xmm0.v2_double` at a `break *<addr of ret>`.
>
> **(c)** Win64: `p` arrives in RCX and `n` in RDX, since both are integer-class and take positional slots 1 and 2. The result is still XMM0. XMM0 and XMM1 are volatile, so nothing needs saving. The x86-32 cdecl version is out of scope because cdecl returns a double in x87 `ST0`, which we only recognize, not author.
>
> Edge cases from the type table: `n = 0` returns `+0.0` (from the `pxor`). A single `-0.0` returns `+0.0`, because `+0.0 + -0.0 = +0.0` under default rounding. A pointer at `buf+8` works because the scalar memory operand has no alignment requirement.

---

### Boundary Conditions & Failure Modes

**Where this procedure breaks.**

- *The spec is ambiguous:* "compare" could mean "return -1/0/1" or "return the byte difference." Pick one, write it above the code, and test against that.
- *No array of tests covers every input:* edge-case design reduces risk but does not prove correctness. Your invariant is the proof, and the tests check it.
- *Mixed conventions:* if the C harness assumes cdecl and you end with `ret 12` (stdcall style), the stack gets cleaned twice and ESP is off by 12 afterward.
- *Early exits skip cleanup:* a `ret` placed before the `pop edi; pop esi; pop ebp` leaves the stack unbalanced. Audit every exit path.

**Triage by symptom.** When a test fails, the symptom tells you which GDB view to open first. The goal is to land on the right instruction and its inputs, not yet to classify the cause.

| Symptom | First GDB view | Compare against | Why first |
| --- | --- | --- | --- |
| **Wrong value** | `break *<addr of ret>` (find it with `objdump -d -M intel`), `continue`, `p/x $eax` or `$rax` | your last trace row | the `ret` is where all work has landed; if wrong, `stepi` back to the first row that differs |
| **Crash** (execution stops with a signal) | `x/i $pc`, then `info registers` | the registers named in that instruction's operands | the PC names the one instruction that could not complete; the registers are its inputs |
| **Hang** | interrupt with Ctrl-C, then `x/i $pc`, `display/i $pc`, `display/x $ecx` (or `$rdx`), `stepi` a few laps | does the counter change each lap? does the exit branch read the flag you think? | a hang is a loop whose exit never fires; watch the counter and the flag the exit reads |
| **Silent corruption** (finishes, but something else is wrong later) | snapshot at entry and at `ret`: `info registers`, `p $esp`/`p $rsp`, `x/16xb` on neighboring memory | preserved registers unchanged? ESP/RSP at `ret` equals entry? guard bytes intact? | nothing stops, so there is no stop to inspect; the difference between two snapshots is the only evidence |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Spec: `size_t str_copy_n(char *dst, const char *src, size_t cap);` copies at most `cap - 1` characters from `src` into `dst`, always writes a NUL terminator when `cap > 0`, never touches `dst` when `cap == 0`, and returns the number of characters copied (excluding the NUL).
>
> 1. Write the System V x86-64 routine from the prototype, with an argument map first.
> 2. List the edge cases from the type table, with the expected return and `dst` contents for each.
> 3. State what changes for x86-32 cdecl and for Win64.

> [!check]- Answer & Why  
> **Map:** RDI = `dst`, RSI = `src`, RDX = `cap`, return in RAX. Everything fits in caller-saved registers, and the routine is a leaf.
>
> 
>
```nasm
global str_copy_n
section .text
str_copy_n:
    xor  eax, eax               ; copied = 0
    test rdx, rdx               ; cap == 0: touch nothing
    jz   .out
    dec  rdx                    ; rdx = room for characters (NUL slot reserved)
.copy:
    cmp  rax, rdx               ; unsigned: both are size_t
    jae  .term                  ; check the bound BEFORE reading src
    movzx ecx, byte [rsi+rax]
    test cl, cl                 ; NUL?
    jz   .term
    mov  [rdi+rax], cl          ; MOV leaves flags alone
    inc  rax
    jmp  .copy
.term:
    mov  byte [rdi+rax], 0
.out:
    ret
```
>
> The `test rdx,rdx` guard must come before `dec rdx`, because `0 - 1` wraps to the largest 64-bit value and the loop would run unbounded.
>
> **Edge cases (hand-derived):**
>
| Input | Expected return | `dst` afterward |
| --- | --- | --- |
| `cap = 0` | 0 | untouched |
| `cap = 1`, `src = "x"` | 0 | `{0}` |
| `src = ""`, `cap = 8` | 0 | `{0, …}` |
| `src = "hello"`, `cap = 3` | 2 | `"he"` + NUL |
| `src = "hi"`, `cap = 3` | 2 | `"hi"` + NUL |
| `src = "hi"`, `cap = 8` | 2 | `"hi"` + NUL, rest untouched |
>
> Test with `dst` pre-filled with `0xAA` guard bytes so that overruns and untouched bytes are visible.
>
> **x86-32 cdecl:** the three pointers and counters need five registers but only EAX, ECX, EDX are scratch, so use ESI and EDI. Push them after `push ebp; mov ebp, esp`, load `dst`, `src`, `cap` from `[ebp+8]`, `[ebp+12]`, `[ebp+16]`, and place the `.out` label before the `pop edi; pop esi; pop ebp; ret`. The `cap == 0` early exit must jump to those pops, not straight to `ret`.
>
> **Win64:** `dst` = RCX, `src` = RDX, `cap` = R8. Use RAX for `copied` and R9 as the character scratch, both volatile, so nothing needs saving.

> [!question] Transfer Case  
> A colleague has working x86-32 code for `int elem(const int *p, int i)` that returns `p[i]`, where `i` may be negative (the caller points `p` into the middle of an array):
>
> 
>
```nasm
elem:
    mov edx, [esp+4]            ; p
    mov ecx, [esp+8]            ; i
    mov eax, [edx+ecx*4]
    ret
```
>
> They port it to System V as `mov eax, [rdi+rsi*4]; ret`, test `i = 0, 1, 2`, and ship it. Predict what happens with `i = -1`, and give the fix.

> [!check]- Answer & Why  
> For `i = -1` the 32-bit pattern is `0xFFFFFFFF`. The System V ABI leaves bits 63:32 of a 32-bit `int` argument unspecified, and a typical caller loads it with `mov esi, -1`, which (as every 32-bit register write does) zeroes the upper half. RSI is then `0x00000000FFFFFFFF` = 4,294,967,295, which is treated as a large **positive** index. The address becomes `p + 4 × 4,294,967,295 = p + 0x3FFFFFFFC`, almost 16 GiB above `p` instead of 4 bytes below. The i = 0, 1, 2 tests pass because small non-negative values look identical in 32 and 64 bits.
>
> **Fix:** extend explicitly before using the value as an index:
>
> 
>
```nasm
elem:
    movsxd rsi, esi             ; sign-extend the dword argument to a qword
    mov    eax, [rdi+rsi*4]
    ret
```
>
> This is the second misconception again: the 32-bit code needed nothing because EAX/ECX *are* the full registers there, and no upper half exists to be stale. Also test `INT_MIN` and `INT_MAX` for any `int` parameter. The bug here appears only on a negative index, so it hides until the first negative case.

---

### Retention Anchors

**Decision triggers**

- Prototype in hand → write the argument/return map **before** the first instruction.
- Parameter is `size_t`, `long`, or a pointer → on x86-64 operate on the full 64-bit register (`test rdx, rdx`, not `test edx, edx`).
- Parameter is a 32-bit `int` used as an index or count on x86-64 → `movsxd` (signed) or `mov edi, edi` (unsigned) first.
- Byte data → decide signed or unsigned **first**; it picks `movzx` versus `movsx` and the whole Jcc family.
- Count may be 0 → pre-test loop (`test`/`jz` at the top), never a bottom-test loop.
- A new ABI → walk the six-row divergence checklist rather than patching the old code.
- A test fails → triage by symptom, then find the first trace row where GDB disagrees with your table.

**Invariants**

- At the top of every `mem_cmp` lap, the first `n_original − ECX` bytes of each buffer are equal and ECX counts what remains.
- ESP (or RSP) just before `ret` equals its value at entry, and every register in the ABI's preserved set equals its entry value.
- DF is clear and untouched when the routine uses no string instructions.

**Common error traps**

- A passing happy path says nothing about `0`, `-1`, `0xFF`, the last byte, or an odd address.
- Putting `inc` or `dec` between a flag-setting instruction and its Jcc.
- Early `ret` that skips the epilogue pops.
- Mixing `ret N` (stdcall) with a cdecl caller.
- Porting a 32-bit width (`ecx`, `edx`) into a 64-bit `size_t` test.
- Using `movsx` on data the spec calls unsigned.

Next, Capstone B takes this checklist to whole programs that talk to the kernel directly.
