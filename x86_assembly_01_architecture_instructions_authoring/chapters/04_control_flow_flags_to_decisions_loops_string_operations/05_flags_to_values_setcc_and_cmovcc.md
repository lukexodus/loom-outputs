## Flags to Values: SETcc and CMOVcc

### Advance Organizer

**Goal:** Turn a flag result into *data* (a 0/1 value, or the smaller of two numbers) without jumping.

**Prerequisites, refreshed:**

- *Signed versus unsigned conditions (ch04.it03):* one `CMP` leaves flags that `JL`/`JG` read as signed (SF, OF, ZF) and `JB`/`JA` read as unsigned (CF, ZF).
- *Partial-register writes (ch02.it06):* an 8- or 16-bit register write merges into the old value, while in x86-64 a 32-bit register write zeroes bits 63:32.

**When this applies:** Use it when C-like code asks for a value, such as `r = (a < b)` or `m = (a > b) ? b : a`, and the program needs no new path of execution. Three new instruction families do this:

- **`SETcc`** writes `1` or `0` into one byte.
- **`CMOVcc`** copies a value into a register only if the condition holds.
- **Branchless patterns** (code with no jump instruction) combine them with `MOVZX` from ch02.it05 to build min, max, abs, and clamp.

The `cc` is a *condition code*, the same suffix you used in `Jcc`: `l`, `g`, `b`, `a`, `e`, `ne`, `s`, and so on.

> [!question] Entry Prediction  
> This code behaves the same in x86-32 and x86-64:
>
> 
>
```nasm
mov  eax, 0xDEADBEEF
mov  ebx, 3
cmp  ebx, 3
setne al
```
>
> The condition "not equal" is **false** here. What is EAX afterward?  
> (a) `0x00000000` (b) `0xDEADBEEF` (c) `0xDEADBE00` (d) `0xDEADBE01`

> [!check]- Answer & Why  
> **(c) `0xDEADBE00`.** `CMP` computes 3 − 3 = 0, so ZF = 1, and `NE` needs ZF = 0, so the condition is false. `SETcc` does not skip its write when the condition is false. It *always* writes its byte, storing `0` for false and `1` for true. It writes only AL, so bits 31:8 keep their old value (`0xDEADBE`). Answer (a) forgets the merge. Answer (b) treats a false condition as "do nothing", which is how `CMOVcc` can look, but only partly, as you will see below.

### Conceptual Why + Worked Example

A `Jcc` turns flags into a *change of path*. `SETcc` and `CMOVcc` turn flags into *values*. The next instruction is always the one after them, so nothing is left to mispredict or skip.

```mermaid
flowchart LR
    A["CMP, TEST, SUB, NEG: write CF ZF SF OF"] --> B["cc reads the flags"]
    B --> C{"cc true?"}
    C -->|"SETcc true"| D["byte = 1"]
    C -->|"SETcc false"| E["byte = 0"]
    C -->|"CMOVcc true"| F["dest = source"]
    C -->|"CMOVcc false"| G["dest keeps its value; source memory is still read; 32-bit dest in 64-bit mode still zero-extends"]
    D --> H["bits above the byte untouched"]
    E --> H
```

Neither instruction changes any flag, so one `CMP` can feed several `SETcc` or `CMOVcc` instructions in a row.

**The procedure:**

1. **Make the flags.** The *last* flag-writing instruction before your `SETcc`/`CMOVcc` decides everything.
2. **Pick `cc` from the data's type.** Signed data uses `l/le/g/ge`; unsigned data uses `b/be/a/ae`; equality uses `e/ne`.
3. **Choose the output form.** For a boolean use `SETcc`. For a selection, put the "default" in the destination and `CMOVcc` the alternative over it.
4. **Handle the upper bits.** Either widen with `MOVZX`, or zero the register *before* step 1.

| `cc` | True when | Reads |
| --- | --- | --- |
| `e` / `z` | equal / zero | ZF = 1 |
| `ne` / `nz` | not equal | ZF = 0 |
| `l` | signed less | SF ≠ OF |
| `ge` | signed ≥ | SF = OF |
| `le` | signed ≤ | ZF = 1 or SF ≠ OF |
| `g` | signed greater | ZF = 0 and SF = OF |
| `b` / `c` | unsigned below | CF = 1 |
| `ae` / `nc` | unsigned ≥ | CF = 0 |
| `be` | unsigned ≤ | CF = 1 or ZF = 1 |
| `a` | unsigned above | CF = 0 and ZF = 0 |
| `s` / `ns` | negative / not | SF = 1 / SF = 0 |

Aliases such as `setz`/`sete` assemble to the same bytes. `objdump` picks one spelling for each.

**Worked Example 1 (x86-64): a boolean.** This computes `(-3 < 5)` as a signed value and uses it as the exit status.

```nasm
; setl64.asm
global _start
section .text
_start:
    mov   eax, 0x12345678     ; stale bits we want to see survive
    mov   ebx, -3             ; 0xFFFFFFFD
    mov   ecx, 5
    cmp   ebx, ecx            ; 0xFFFFFFFD - 5
    setl  al                  ; writes ONE byte
    movzx edi, al             ; widen: EDI = 0 or 1
    mov   eax, 60             ; exit
    syscall
```

| After | RAX | CF | ZF | SF | OF | Why |
| --- | --- | --- | --- | --- | --- | --- |
| `mov eax, ...` | `0x0000000012345678` |  |  |  |  | 32-bit write zeroes bits 63:32 |
| `mov ebx, -3` | RBX = `0x00000000FFFFFFFD` |  |  |  |  | same rule |
| `cmp ebx, ecx` | unchanged | 0 | 0 | 1 | 0 | result `0xFFFFFFF8`; unsigned 0xFFFFFFFD ≥ 5 so no borrow; −3 − 5 = −8 fits, so no overflow |
| `setl al` | `0x0000000012345601` | 0 | 0 | 1 | 0 | `l` = SF ≠ OF = 1 ≠ 0 → true → AL = 1; bits 63:8 untouched |
| `movzx edi, al` | RDI = `1` |  |  |  |  | zero-extends to 32 bits, and the 32-bit write clears the top half |

The same flags answer different questions depending on `cc`:

| `cc` | Meaning | Result |
| --- | --- | --- |
| `setl` | −3 < 5 signed | 1 |
| `setb` | 0xFFFFFFFD < 5 unsigned | 0 |
| `seta` | 0xFFFFFFFD > 5 unsigned | 1 |
| `sete` | equal | 0 |

Build and compare (predict first, then compare):

```
nasm -f elf64 setl64.asm -o setl64.o
ld setl64.o -o setl64
./setl64; echo $?
gdb -q ./setl64
```

In GDB: `set disassembly-flavor intel`, `starti`, `stepi` five times, then `p/x $rax` and `p $eflags`. Your prediction is exit status `1` and RAX = `0x12345601` just after `setl`.

**Worked Example 2 (x86-32): a selection.** This computes the signed minimum of 9 and 4.

```nasm
; min32.asm
global _start
section .text
_start:
    mov    eax, 9
    mov    ebx, 4
    cmp    eax, ebx        ; 9 - 4 = 5
    cmovg  eax, ebx        ; if 9 > 4 (signed): EAX = EBX
    mov    ebx, eax        ; exit status
    mov    eax, 1          ; sys_exit
    int    0x80
```

`CMP` gives 5, so CF = 0, ZF = 0, SF = 0, OF = 0. Condition `g` needs ZF = 0 and SF = OF, which holds, so the move happens and EAX becomes 4. The dependent `mov ebx, eax` sends it out as exit status 4. Build with `nasm -f elf32 min32.asm -o min32.o` and `ld -m elf_i386 min32.o -o min32`.

**Pattern library** (all signed unless noted; each starts with EAX = *x*):

| C meaning | Intel sequence | Idea |
| --- | --- | --- |
| `min(a,b)`, a in EAX | `cmp eax,ebx` / `cmovg eax,ebx` | replace a if a > b |
| `max(a,b)` | `cmp eax,ebx` / `cmovl eax,ebx` | replace a if a < b |
| unsigned `max` | `cmp eax,ebx` / `cmovb eax,ebx` | same CMP, unsigned family |
| `abs(x)` | `mov edx,eax` / `neg edx` / `cmovs edx,eax` | −x negative means x was positive: take x back |
| `x != 0` as 0/1 | `xor ecx,ecx` / `test eax,eax` / `setne cl` | zero *before* the flag-maker |
| clamp to [lo, hi] | `cmp eax,lo` / `cmovl eax,lo` / `cmp eax,hi` / `cmovg eax,hi` | two compares, since the first changes EAX |

**Two ways to get a clean 0/1:**

- `setcc al` followed by `movzx eax, al`.
- `xor eax, eax` placed *before* the `cmp`, then `setcc al`. This works because `XOR` writes flags, so placed after the `cmp` it would destroy them.

`MOV` does not change flags, so loading a constant between `CMP` and `CMOVcc` is safe.

**AT&T lens:**

| Intel | AT&T (GAS) |
| --- | --- |
| `setl al` | `setl %al` |
| `setne byte [rdi]` | `setne (%rdi)` |
| `cmovg eax, ebx` | `cmovg %ebx, %eax` |
| `cmovne eax, [rbx]` | `cmovne (%rbx), %eax` |
| `movzx eax, al` | `movzbl %al, %eax` |

**Platform note:** These are ISA instructions, so their behavior is identical on Windows x64. Only the reporting mechanism differs. Windows has no stable public syscall numbers, so a Windows program would return a result through an API rather than Linux's exit status.

### Faded Example

Signed clamp of `x = 25` into `[0, 20]`, with EAX = x, ECX = lo = 0, and EDX = hi = 20. Fill each `____`.

```nasm
cmp    eax, ecx      ; (1) 25 - 0
cmovl  eax, ecx      ; (2)
cmp    eax, edx      ; (3) EAX - 20
cmovg  eax, edx      ; (4)
```

| Step | CF ZF SF OF | Condition true? | EAX after |
| --- | --- | --- | --- |
| 1 | ____ | n/a | 25 |
| 2 | (unchanged) | `l` = ____ | ____ |
| 3 | ____ | n/a | ____ |
| 4 | (unchanged) | `g` = ____ | ____ |

Then answer two questions:

- Why is the second `cmp` needed?
- What is final EAX for `x = -7`?

> [!question] Fill in the table, then check  
> Work each flag from the subtraction, using the carry-out and same-sign tests.

> [!check]- Answer & Why
>
> - **Step 1:** 25 − 0 = 25. CF = 0, ZF = 0, SF = 0, OF = 0.
> - **Step 2:** `l` needs SF ≠ OF, but 0 = 0, so it is false and EAX stays 25.
> - **Step 3:** 25 − 20 = 5. CF = 0, ZF = 0, SF = 0, OF = 0.
> - **Step 4:** `g` needs ZF = 0 and SF = OF, which holds, so EAX = 20.
>
> The second `cmp` is needed because the flags from step 1 describe the *old* EAX against `lo`. After step 2 EAX may have changed, so the flags are stale.
>
> **For x = −7:** step 1 gives −7 − 0 = −7, so SF = 1 and OF = 0. `l` is true, so EAX = 0. Step 3 gives 0 − 20 = −20, so SF = 1, OF = 0, ZF = 0. `g` needs SF = OF, so it is false. The final EAX is **0**.

### Boundary Conditions & Failure Modes

**Misconception 1: "A false `CMOVcc` skips its memory read."** It does not. The processor *always* reads a memory source. A bad address faults even when the condition is false.

```nasm
; cmovfault.asm (x86-64, local VM only)
global _start
section .text
_start:
    xor    ebx, ebx         ; RBX = 0, a null address
    mov    eax, 7
    cmp    eax, 7           ; ZF = 1
    cmovne eax, [rbx]       ; condition FALSE, but [0] is still read
    mov    edi, eax
    mov    eax, 60
    syscall
```

Predict a SIGSEGV at the `cmovne`, not a clean exit with status 7. In bash the status would be `139` (128 + signal 11). A branchy version (`je .keep` / `mov eax,[rbx]` / `.keep:`) never touches `[rbx]`. So `CMOVcc` is **not** a drop-in replacement for guarded loads such as `if (p) x = *p`.

**Misconception 2: "A false `CMOVcc` leaves the destination fully unchanged."** Trace this in x86-64:

```nasm
mov    rax, 0x1122334455667788
mov    ebx, 1
cmp    ebx, 1               ; ZF = 1
cmovne eax, ebx             ; false
```

| Case | Result |
| --- | --- |
| x86-64, 32-bit operands (`cmovne eax, ebx`) | RAX = `0x0000000055667788`: the low half is kept, but bits 63:32 are zeroed |
| x86-64, 64-bit operands (`cmovne rax, rbx`) | RAX = `0x1122334455667788` (truly unchanged) |
| x86-32 (`cmovne eax, ebx`) | EAX = `0x55667788` (no upper half exists) |

The rule from ch02.it06 applies here: any 32-bit register write in x86-64 clears the top half, and `CMOVcc` counts as a write even when it copies nothing. A *16-bit* `cmovcc ax, bx` merges instead, like other partial writes.

**Other failure modes:**

| Failure | Symptom | Fix |
| --- | --- | --- |
| Flag clobbered between `cmp` and `setcc`/`cmovcc` (`xor`, `add`, `sub`, `neg`, `inc`) | Result reflects the wrong comparison | Zero registers *before* the `cmp`; use `mov` between them |
| Using `SETcc` result as a dword with no widening | Garbage in bits 31:8 | `movzx` or pre-zero |
| Wrong family (`cmovg` on unsigned data) | Works for small numbers, fails when the top bit is set | Choose `cc` from the data type |
| `cmovl eax, 5` or `cmovl al, bl` | Assembler error | There is no immediate or 8-bit form; `mov` the constant into a register first |
| `setl sil` in x86-32 | Assembler error | ESI and EDI have no byte alias in 32-bit mode; use AL, CL, DL, or BL |
| `abs(0x80000000)` | Stays negative | −(−2³¹) = 2³¹ is outside $[-2^{31},\,2^{31}-1]$, so it wraps back to −2³¹ |
| Clamp with `lo > hi` | Arbitrary result | Require `lo ≤ hi` |

Branchless code is not automatically faster. A well-predicted branch can beat it [Inference]. Learn the patterns mainly so you can *recognize* them in `objdump -d -M intel` output: `cmp` / `setl al` / `movzx eax, al` is `a < b`, and `cmp` / `cmovg` is a min or max.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **x86-64.** EDI holds a signed 32-bit `x`. Using only `xor`, `test`, `setcc`, and `sub`, write a jump-free sequence that leaves `sign(x)` in EAX (−1, 0, or +1). Then trace `x = -9` (give the flags after `test` and the final RAX) and `x = 0` (final EAX).

> [!check]- Answer & Why
>
> 
>
```nasm
xor   eax, eax      ; zero BEFORE the flag-maker
xor   edx, edx
test  edi, edi      ; flags from x AND x
setg  al            ; 1 if x > 0
setl  dl            ; 1 if x < 0
sub   eax, edx      ; (x>0) - (x<0)
```
>
> **x = −9:** `test` gives 0xFFFFFFF7, so ZF = 0, SF = 1, CF = 0, OF = 0. `setg` needs ZF = 0 and SF = OF, and 1 ≠ 0, so AL = 0. `setl` needs SF ≠ OF, which holds, so DL = 1. `sub` computes 0 − 1 = 0xFFFFFFFF, and the 32-bit write zeroes the top half, so RAX = `0x00000000FFFFFFFF`.
>
> **x = 0:** ZF = 1, SF = 0, OF = 0. Neither condition holds, so EAX = 0.
>
> Both `setcc` instructions can read one `test` because they preserve flags. The zeroing `xor`s sit *before* `test` because `xor` would overwrite its flags. Extra check: end with `mov edi, eax` / `mov eax, 60` / `syscall`, so `echo $?` should print 255 for `x = -9` (low 8 bits of −1).

> [!question] Transfer  
> **x86-32.** EAX = `0xFFFFFFF0` and EBX = `3`, both *unsigned*. Write the unsigned `max` into EAX with `cmp` plus one `cmovcc`. Trace the flags. Then say what EAX would hold if you wrongly used `cmovl`.

> [!check]- Answer & Why
>
> 
>
```nasm
cmp    eax, ebx     ; 0xFFFFFFF0 - 3 = 0xFFFFFFED
cmovb  eax, ebx     ; replace if a is unsigned-below b
```
>
> Flags: CF = 0 (0xFFFFFFF0 ≥ 3, no borrow), ZF = 0, SF = 1, and OF = 0 (−16 − 3 = −19 fits). `b` needs CF = 1, so it is false and EAX stays `0xFFFFFFF0`, the correct unsigned maximum.
>
> With `cmovl`, SF ≠ OF (1 ≠ 0) is true, so EAX becomes `3`. That is the correct *signed* max, because as a signed number 0xFFFFFFF0 is −16, but it is wrong here. Both instructions read the same flags and differ only in the `cc`.

### Retention Anchors

**Decision triggers:**

- Need a 0/1 value → `SETcc`, then widen.
- Need to choose between two values → `CMOVcc`, with the default already in the destination.
- Guarded memory load → use a branch, not `CMOVcc`.

**Invariants:**

- `SETcc` always writes exactly one byte (0 or 1), true or false.
- `SETcc` and `CMOVcc` never change flags.
- A memory source is always read.
- In x86-64, a 32-bit `CMOVcc` always clears bits 63:32.

**Error traps:**

- Zeroing with `xor` *after* the `cmp`.
- Choosing `g`/`l` for unsigned data, or `a`/`b` for signed data.
- Reading all of EAX after a `SETcc` that touched only AL.
- Forgetting that a clamp needs a second `cmp`.
