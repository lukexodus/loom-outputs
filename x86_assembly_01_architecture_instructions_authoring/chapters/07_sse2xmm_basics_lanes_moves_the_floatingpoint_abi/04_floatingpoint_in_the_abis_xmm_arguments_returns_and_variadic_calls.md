## Floating-Point in the ABIs: XMM Arguments, Returns, and Variadic Calls

### Advance Organizer

**Where you are.** Chapter 6 taught you how integers and pointers cross a function call. Chapter 7 gave you the XMM registers and scalar `double` arithmetic. This unit joins the two: where does a `double` go when you call a function, and where does a `double` come back?

**Prerequisites in one line each.**

- *Scalar FP (ch07.it03):* `addsd`, `mulsd`, `cvtsi2sd` and friends work on the low 64-bit lane of an XMM register.
- *cdecl (ch06.it02):* on x86-32 every argument is pushed on the stack and the caller removes them.
- *System V AMD64 (ch06.it04):* integers go in RDI, RSI, RDX, RCX, R8, R9. RBX, RBP, R12–R15 are preserved.
- *Windows x64 (ch06.it06):* integers go in RCX, RDX, R8, R9 with 32 bytes of caller-allocated shadow space.
- *Variadic calls (ch06.it07):* `printf`-style functions need extra setup from the caller.

**New terms.** An **ABI** (application binary interface) is the written agreement about which register or stack slot carries each argument. **Caller-saved** means a call may destroy the register, so the caller must save any value it still needs. **Variadic** means the function takes a variable number of arguments, like `printf`.

**Problem solved.** Given any prototype that mixes integer and floating arguments, you will assign every argument and the return value to a register or stack slot on each ABI. Then you will write a `double`-returning routine that a C program can call.

**Defaults assumed here:** Linux, `gcc -no-pie`, Intel syntax. The Windows x64 material is for reading only, because the lab VM cannot run it.

> [!question] Entry Prediction  
> On x86-64 Linux, a C function is declared `double f(double a, int n)`. At the first instruction of `f`:
>
> 1. Which register holds `a`?
> 2. Which register holds `n`: `ESI` (the *second* parameter, so the second integer register) or `EDI`?
> 3. Which register will you put the result in?
>
> Commit to all three before you open the answer.

> [!check]- Answer & Why
>
> 1. `a` is in **XMM0** (its low 64 bits).
> 2. `n` is in **EDI**. Parameter position does not choose the register. The System V ABI keeps one counter for integer-class arguments and a separate counter for floating-class arguments. `n` is the *first* integer-class argument, so it gets the first integer register, `RDI`, and the 32-bit view of that is `EDI`.
> 3. The result goes in **XMM0**.
>
> If you said `ESI`, you applied the Windows rule (position decides) to Linux. Windows x64 would put `a` in XMM0 and `n` in `EDX`, because `n` is the second parameter.

### Concrete-to-Abstract Model

#### Step 1: a grounded case

Take this prototype and call:

```c
double mix(int a, double x, long b, double y);   /* returns a*x + b*y */
/* call: mix(3, 1.5, 2, 4.0)   expected: 3*1.5 + 2*4.0 = 12.5 */
```

On x86-64 Linux, the machine state at the first instruction of `mix` is:

| Parameter | Class | Location | Contents |
| --- | --- | --- | --- |
| `a` (int) | integer | `EDI` | 3 |
| `x` (double) | floating | `XMM0` low qword | `0x3FF8000000000000` (1.5) |
| `b` (long, 8 bytes on LP64) | integer | `RSI` | 2 |
| `y` (double) | floating | `XMM1` low qword | `0x4010000000000000` (4.0) |
| return address |  | `[rsp]` | pushed by `CALL` |

You decoded these IEEE-754 patterns earlier. 1.5 is `1.1b × 2^0`, so the exponent field is 1023 = `0x3FF` and the fraction is `0x8000000000000`. 4.0 is `1.0 × 2^2`, so the exponent field is 1025 = `0x401`.

Notice that `a` and `b` took consecutive integer registers even though `x` sits between them in the prototype.

#### Step 2: the structure

```mermaid
flowchart TD
  P["mix(int a, double x, long b, double y)"] --> C{"class of each argument, left to right"}
  C -->|"int, long, pointer"| I["integer counter: RDI, RSI, RDX, RCX, R8, R9"]
  C -->|"float, double"| S["SSE counter: XMM0 ... XMM7"]
  I --> IA["a goes to EDI, b goes to RSI"]
  S --> SA["x goes to XMM0, y goes to XMM1"]
  IA --> X["when a counter runs out, further arguments of that class go to 8-byte stack slots"]
  SA --> X
  X --> R["return value: XMM0 (integer returns use RAX)"]
```

#### Step 3: the invariant, across three ABIs

|  | x86-64 System V (Linux) | Windows x64 | x86-32 cdecl (Linux) |
| --- | --- | --- | --- |
| How a slot is chosen | **two independent counters**: integer, floating | **one positional counter**: slot *k* uses either the *k*-th integer register or the *k*-th XMM register | no registers; stack only |
| Integer registers | RDI, RSI, RDX, RCX, R8, R9 | RCX, RDX, R8, R9 | none |
| XMM argument registers | XMM0–XMM7 | XMM0–XMM3 | none |
| Overflow | stack, 8-byte slots | stack after the 32-byte shadow space | everything is on the stack |
| `double` return | **XMM0** | **XMM0** | **ST0**, the x87 register stack (recognition only) |
| XMM preserved by callee | none (all caller-saved) | XMM6–XMM15 | none |

For `mix(3, 1.5, 2, 4.0)`:

- **System V:** `a`→`EDI`, `x`→`XMM0`, `b`→`RSI`, `y`→`XMM1`.
- **Windows x64:** `a`→`ECX`, `x`→`XMM1`, `b`→`R8D`, `y`→`XMM3`. `long` is only 4 bytes there (LLP64), and `RDX`, `XMM0` and `XMM2` go unused.
- **x86-32:** at entry `[esp]` is the return address. `a` is at `[esp+4]`, `x` at `[esp+8]..[esp+15]`, `b` at `[esp+16]` and `y` at `[esp+20]..[esp+27]`. After `push ebp; mov ebp, esp` the same slots are at `[ebp+8]`, `[ebp+12]`, `[ebp+20]` and `[ebp+24]`.

**Invariant:** *every argument gets exactly one home, chosen by the ABI's rule from its position and class. The return value has exactly one home. XMM registers are scratch unless the ABI says otherwise.*

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: author `mix` for System V

Write `mix.asm`:

```nasm
global mix
section .text
mix:                          ; EDI=a  XMM0=x  RSI=b  XMM1=y
    cvtsi2sd xmm2, edi        ; xmm2 low lane = (double)a
    mulsd    xmm2, xmm0       ; a*x
    cvtsi2sd xmm3, rsi        ; xmm3 low lane = (double)b  (64-bit source: long is 8 bytes)
    mulsd    xmm3, xmm1       ; b*y
    addsd    xmm2, xmm3       ; a*x + b*y
    movaps   xmm0, xmm2       ; result into the return register
    ret
```

Why each line is there:

- `xmm2` and `xmm3` are scratch. They are not argument registers here, and System V preserves no XMM register, so the routine may clobber them freely.
- `cvtsi2sd` converts a signed integer to a double. The source must be sized to match the parameter: `edi` for a 4-byte `int`, `rsi` for an 8-byte `long`.
- `movaps xmm0, xmm2` is a register-to-register move, so no alignment fault is possible. Only the low qword of XMM0 is the return value, and the upper lane is not part of the contract.
- The routine makes no `call`, so stack alignment is not an issue.

**Hand trace.** SSE arithmetic instructions here do not change EFLAGS, and `RSP` stays at its entry value throughout.

| After instruction | `xmm2` low | `xmm3` low | `xmm0` low |
| --- | --- | --- | --- |
| entry | (stale) | (stale) | 1.5 |
| `cvtsi2sd xmm2, edi` | 3.0 | (stale) | 1.5 |
| `mulsd xmm2, xmm0` | 4.5 | (stale) | 1.5 |
| `cvtsi2sd xmm3, rsi` | 4.5 | 2.0 | 1.5 |
| `mulsd xmm3, xmm1` | 4.5 | 8.0 | 1.5 |
| `addsd xmm2, xmm3` | 12.5 | 8.0 | 1.5 |
| `movaps xmm0, xmm2` | 12.5 | 8.0 | **12.5** |

**Harness and commands.** Save this as `main.c`:

```c
#include <stdio.h>
double mix(int a, double x, long b, double y);
int main(void) { printf("%f\n", mix(3, 1.5, 2, 4.0)); return 0; }
```

```
nasm -f elf64 mix.asm -o mix.o
gcc -no-pie main.c mix.o -o mixdemo
objdump -d -M intel mix.o
gdb -q ./mixdemo
(gdb) set disassembly-flavor intel
(gdb) break mix
(gdb) run
(gdb) info registers rdi rsi
(gdb) p $xmm0.v2_double
(gdb) p $xmm1.v2_double
(gdb) stepi 6
(gdb) p $xmm0.v2_double
```

Predict first, then run. The program should print `12.500000`, and after `stepi 6` the lane-0 value of `$xmm0` should be 12.5. If either is different, find the first row where your table and GDB disagree.

**AT&T lens** (source first, `%` on registers). Check it with `objdump -d -M att mix.o`; depending on your binutils version `cvtsi2sd` may print with an `l` or `q` suffix:

```
cvtsi2sd %edi, %xmm2
mulsd    %xmm0, %xmm2
cvtsi2sd %rsi, %xmm3
mulsd    %xmm1, %xmm3
addsd    %xmm3, %xmm2
movaps   %xmm2, %xmm0
```

**Windows x64 contrast (reading only).** The same math, with `a`→`ECX`, `x`→`XMM1`, `b`→`R8D`, `y`→`XMM3`:

```nasm
mix:                          ; ECX=a  XMM1=x  R8D=b  XMM3=y
    cvtsi2sd xmm0, ecx
    mulsd    xmm0, xmm1
    cvtsi2sd xmm2, r8d        ; long is 4 bytes here: use the 32-bit register
    mulsd    xmm2, xmm3
    addsd    xmm0, xmm2       ; result already in XMM0
    ret
```

XMM0 and XMM2 are volatile on Windows, so using them needs no save. Had this routine needed XMM6, it would have to save and restore it.

#### Worked Example B: all XMM registers are caller-saved

Here is a routine that must keep a `double` alive across a call:

```c
double f(double x, double y);   /* returns sin(x) + y */
```

On entry `x` is in XMM0 and `y` in XMM1. `sin` takes its argument in XMM0, so `x` is already in place. But `sin` is free to overwrite *any* XMM register, including XMM1. So `y` must be parked in memory.

```nasm
extern sin
global f
section .text
f:                            ; XMM0=x  XMM1=y
    sub   rsp, 24             ; entry RSP = 8 (mod 16); 8 + 24 = 32, so RSP = 0 (mod 16) at the call
    movsd [rsp], xmm1         ; spill y: no XMM register survives a call
    call  sin wrt ..plt       ; sin(x) -> XMM0
    addsd xmm0, [rsp]         ; sin(x) + y   (scalar memory operand: 8 bytes, no alignment demand)
    add   rsp, 24             ; stack balance: RSP equals its entry value again before RET
    ret
```

Test it with `printf("%f\n", f(0.0, 2.5));` and build with `nasm -f elf64 f.o` then `gcc -no-pie main2.c f.o -lm -o fdemo`. Since sin(0) = 0, the hand-predicted output is `2.500000`.

**Stack trace across the call.** At entry `[rsp]` is the return address (RSP ≡ 8 mod 16). After `sub rsp, 24`, RSP ≡ 0 mod 16, with `y` stored at `[rsp]`. `CALL` pushes 8 bytes, so inside `sin` RSP ≡ 8 mod 16, exactly like any function entry.

The call to `sin` is not variadic, so AL is irrelevant here. The next example is variadic.

#### Worked Example C: a variadic call with a `double`

`printf("%d %f\n", 7, 2.5)` has three argument kinds: a pointer (the format string), an integer and a double. Under System V the classification is:

| Argument | Class | Home |
| --- | --- | --- |
| format pointer | integer | `RDI` |
| `7` | integer | `ESI` |
| `2.5` | floating | `XMM0` |
| (count) |  | `AL` = 1 |

```nasm
extern printf
global main
section .rodata
fmt:  db "%d %f", 10, 0
align 8
dval: dq 2.5                   ; bytes in memory: 00 00 00 00 00 00 04 40 (0x4004000000000000)
section .text
main:
    sub   rsp, 8               ; entry RSP = 8 (mod 16); make it 0 (mod 16) for the call
    lea   rdi, [rel fmt]
    mov   esi, 7
    movsd xmm0, [rel dval]
    mov   eax, 1               ; AL = number of XMM registers carrying arguments
    call  printf wrt ..plt
    xor   eax, eax             ; main returns 0
    add   rsp, 8
    ret
```

Build with `nasm -f elf64 pf.asm -o pf.o` and `gcc -no-pie pf.o -o pf`. The hand prediction is `7 2.500000`.

**Why AL?** A variadic callee does not know in advance how many floating arguments it will receive. The typical gcc-generated prologue of such a function looks at AL and spills XMM0–XMM7 to a save area only when AL is nonzero. Pass AL = 0 with a double in XMM0 and the callee never saves it, so `%f` reads garbage. AL is an *upper bound* in the range 0–8, so setting it a little too high is harmless.

**AT&T lens:**

```
lea  fmt(%rip), %rdi
mov  $7, %esi
movsd dval(%rip), %xmm0
mov  $1, %eax
call printf@PLT
```

**Windows x64 contrast (reading only).** There is no AL convention. Instead, for a variadic call, each floating argument is also copied into the integer register of the same slot. The callee spills RCX, RDX, R8 and R9 into the shadow space and walks them with `va_arg`.

```nasm
    sub   rsp, 40             ; 32 shadow bytes + 8 to realign (entry RSP = 8 mod 16)
    lea   rcx, [rel fmt]      ; slot 1: format pointer
    movsd xmm1, [rel dval]    ; slot 2: the double, in XMM1 ...
    movq  rdx, xmm1           ; ... and mirrored into RDX
    call  printf
```

**x86-32 contrast (reading only).** The double occupies two 4-byte pushes, high half first, so its low half ends up at the lower address. There is no AL and no register mirroring. The caller cleans the stack afterwards:

```nasm
    push  dword [dval + 4]    ; high dword of 2.5
    push  dword [dval]        ; low dword of 2.5
    push  fmt                 ; format string address
    call  printf
    add   esp, 12             ; caller removes 3 slots' worth of arguments
```

#### Faded Practice

The routine below takes a `double`, an `int`, then another `double`.

> [!question] Faded Step
>
> 
>
```c
double scale_sum(double a, int n, double b);   /* returns (a + b) * n */
```
>
> 1. Fill in the home of `a`, `n`, `b` and the return value for **System V**, **Windows x64** and **x86-32 cdecl** (give `[esp+k]` offsets at entry).
> 2. Complete the System V body (replace each `____`):
>
> 
>
```nasm
scale_sum:
    addsd    xmm0, ____      ; a + b
    cvtsi2sd xmm2, ____      ; (double)n
    mulsd    xmm0, ____      ; (a + b) * n
    ret
```
>
> 3. With `a = 1.5`, `n = 4`, `b = 2.5`, what should a harness print?

> [!check]- Answer & Why
>
> 1. **System V:** `a`→XMM0, `n`→`EDI` (first integer-class argument, so not `ESI`), `b`→XMM1, return XMM0.  
>    **Windows x64:** `a`→XMM0 (slot 1), `n`→`EDX` (slot 2), `b`→XMM2 (slot 3), return XMM0.  
>    **x86-32:** `a` at `[esp+4]..[esp+11]`, `n` at `[esp+12]`, `b` at `[esp+16]..[esp+23]`, return in ST0.
> 2. `addsd xmm0, xmm1`, then `cvtsi2sd xmm2, edi`, then `mulsd xmm0, xmm2`. `b` is in XMM1 and `n` in `EDI`. XMM2 is free because no argument arrived there, and the result lands in XMM0 as required.  
>    On Windows the same body becomes `addsd xmm0, xmm2` / `cvtsi2sd xmm1, edx` / `mulsd xmm0, xmm1`, because `b` is in XMM2 and `n` in `EDX`. XMM1 is free there because slot 2 carried an integer.
> 3. (1.5 + 2.5) × 4 = **16.0**, so a harness using `printf("%f\n", ...)` should show `16.000000`.

#### Misconception Repair

**Misconception 1: "Floating arguments use up integer argument registers on System V."**  
They do not. With `double f(double a, int n)`, `a` is in XMM0 and `n` is in `EDI`, with nothing skipped. Check this in GDB by stopping at `break f` and comparing `info registers rdi rsi` against `p $xmm0.v2_double`: the integer argument sits in `RDI` and `RSI` is untouched.

The belief probably comes from Windows x64, where the slot number is shared. There, `n` in position 2 lands in `EDX` and the leftover `RCX` and `XMM1` stay empty. The two ABIs deliberately solve the same problem differently.

**Misconception 2: "Every ABI returns a `double` in XMM0."**  
System V x86-64 and Windows x64 do. x86-32 cdecl does not: a `double` comes back in **ST0**, the top of the x87 floating-point register stack. You do not write x87 code in this course, but you must recognize the pattern. A 32-bit routine that computes in XMM and returns a double has to bridge:

```nasm
    sub   esp, 8
    movsd [esp], xmm0         ; park the double in memory
    fld   qword [esp]         ; x87 load: pushes it onto ST0
    add   esp, 8
    ret
```

In a `-m32` harness, stopping right after a double-returning call and running `p $st0` should show the result in ST0, and `p $xmm0` should not be where the value lives. This is the same reason the XMM-register contract differs: in the 32-bit ABI, XMM registers are not part of the return interface.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal Explanation  
> A routine calls `printf("%f\n", d)` on x86-64 Linux with the format pointer in `RDI`, `d` in `XMM0`, and a stale value left in `EAX` by earlier code. Explain (a) why `EAX` matters, (b) what can go wrong, and (c) what you should write immediately before the `call`. Then state what Windows x64 does *instead* to solve the same underlying problem.

> [!check]- Answer & Why  
> (a) `printf` is variadic: it cannot know from its prototype how many XMM registers carry arguments. A typical gcc-generated variadic prologue checks AL and saves XMM0–XMM7 into a register save area only when AL is nonzero, so later `va_arg` reads for `%f` can find the double there.  
> (b) If the stale AL happens to be 0, the XMM registers are never saved and `%f` reads garbage from the save area. If AL is stale but nonzero, it may merely cost an unnecessary save. The bug is intermittent because it depends on whatever was left in `EAX`, which is why it is hard to spot.  
> (c) `mov eax, 1` (one XMM register used). AL is an upper bound in the range 0–8, so a slightly high value is safe and a too-low value is the bug.  
> Windows x64 uses no AL. It mirrors each floating argument into the integer register of the same slot (for `d` in slot 2: XMM1 and RDX), because the callee spills RCX, RDX, R8 and R9 to the shadow space and reads variadic arguments from there. The shared problem is "the callee cannot see types, only a fixed set of locations"; each ABI answers it with a different convention.

> [!question] Exit Check 2: Novel Application  
> Map every argument and the return value for this prototype on **System V** and on **Windows x64**:
>
> 
>
```c
double g(long p, double x, int q, double y, double z, long r, long s, long t, long u);
```
>
> For Windows, give any stack arguments as `[rsp+k]` at function entry (`[rsp]` = return address). Mention which registers are left unused on each ABI.

> [!check]- Answer & Why  
> **System V (two counters):** integer-class arguments take RDI, RSI, RDX, RCX, R8, R9 in order, and floating arguments take XMM0, XMM1, ...
>
> - `p`→`RDI`, `q`→`ESI`, `r`→`RDX`, `s`→`RCX`, `t`→`R8`, `u`→`R9`
> - `x`→XMM0, `y`→XMM1, `z`→XMM2
> - Nothing goes on the stack, because neither counter ran out. XMM3–XMM7 and the XMM counter's remainder are unused. Return: XMM0.
>
> **Windows x64 (one positional counter, nine slots):**
>
> - slot 1 `p`→`ECX` (`long` is 4 bytes in LLP64)
> - slot 2 `x`→XMM1
> - slot 3 `q`→`R8D`
> - slot 4 `y`→XMM3
> - slot 5 `z`→`[rsp+40]`
> - slot 6 `r`→`[rsp+48]` (low dword)
> - slot 7 `s`→`[rsp+56]`
> - slot 8 `t`→`[rsp+64]`
> - slot 9 `u`→`[rsp+72]`
>
> `[rsp+8]..[rsp+39]` is the 32-byte shadow space, which is why the fifth argument starts at `+40`. Unused registers: `RDX`, `XMM0` and `XMM2` (they would belong to slots whose class did not match). Return: XMM0.
>
> The key contrast: on System V the nine arguments all fit in registers (6 integer + 3 floating), while the same prototype on Windows uses four register slots and five stack slots.

### Retention Anchors

**Core primitives**

- System V: XMM0–XMM7 carry floating arguments; XMM0 returns a `double`; every XMM register is caller-saved.
- Windows x64: XMM0–XMM3 carry floating arguments by *position* (shared with RCX/RDX/R8/R9); XMM6–XMM15 are callee-saved.
- x86-32 cdecl: no register arguments; a `double` returns in ST0 (x87, recognition only).
- Variadic floating calls: System V needs `AL` = number of XMM registers used; Windows x64 mirrors each XMM argument into the integer register of the same slot; x86-32 pushes two dwords per double and the caller cleans.

**Causal edges**

- Two classes × two independent counters (System V) ⇒ an integer argument's register is independent of how many doubles precede it.
- One shared slot counter (Windows) ⇒ unused registers appear as holes.
- All XMM caller-saved (System V) ⇒ any `double` live across a `call` must be spilled to the stack and reloaded.
- A variadic callee cannot see types ⇒ the caller must announce register usage (`AL`) or duplicate values (Windows).

**Boundary conditions**

- AL must be in 0–8, and too low a value breaks `%f`; the call itself must still be 16-byte aligned (RSP ≡ 0 mod 16 immediately before `CALL`).
- Only the low lane of XMM0 is the returned `double`; do not rely on the upper lane.
- `long` is 8 bytes on LP64 Linux but 4 bytes on Windows x64, so choose `rsi` versus `r8d` as the `cvtsi2sd` source accordingly.
- More arguments than registers of a class overflow to the stack in 8-byte slots (System V) or beyond the shadow space (Windows).
- x86-32 doubles on the stack take two 4-byte slots with the low half at the lower address.
