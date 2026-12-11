## Reading Compiler Output: Idioms in gcc -S and objdump

### Advance Organizer

**Where you are:** Chapter 8 integrates everything so far. Until now you wrote assembly yourself. Here you read assembly that a compiler (`gcc`) wrote, which is what you face in real binaries.

**What you already own:**

- *Shifts (ch03.it07):* `shl x, k` multiplies by $2^k$.
- *SETcc/CMOVcc (ch04.it05):* these turn flags into values without a branch.
- *Harness lab (ch06.it08):* you can call an assembly routine from a C driver under GDB.
- *LEA (ch02.it04):* `lea` computes an address formula and performs no memory access.

**The problem this unit solves:** you receive a routine with no source and no comments. In a few minutes you must state its probable C prototype, the types involved, its control-flow shape, and why each odd-looking instruction is there.

**Four terms, defined now:**

- **Optimization level:** the `-O0`, `-O1`, `-O2` flag. It tells the compiler how hard to rewrite your code.
- **Idiom:** a stock instruction pattern whose meaning is fixed by convention (for example `xor eax, eax` meaning "set to 0").
- **Spill:** storing a value to the stack because the compiler did not keep it in a register.
- **Leaf function:** a routine that calls no other routine.

### Entry Prediction

> [!question] Entry Prediction  
> This C function is compiled twice for x86-64 Linux, once with `-O0` (no optimization) and once with `-O2` (heavy optimization):
>
> 
>
```c
int clamp_scale(int x, int hi) {
    int y = x * 5;
    if (y > hi)
        y = hi;
    return y;
}
```
>
> The source has four visible operations: a multiply, a compare, a conditional assignment, and a return. **Commit to two predictions before reading on:**
>
> 1. How many instructions does the `-O2` body have, counting `ret`?
> 2. Does the `-O2` body read or write the stack?

> [!check]- Answer & Why  
> **Typical answer:** 4 instructions, and no stack access.
>
> - The multiply by 5 becomes one `lea`.
> - The compare and conditional assignment become `cmp` plus `cmovg`.
> - `ret` ends the routine.
> - The variable `y` never gets memory. It lives in `eax` the whole time.
>
> The compiler promises the same observable behavior (return value, memory written, functions called), not the same instruction shape. A local variable is a source-level name, not a required storage location. If you predicted one instruction per source operation, the cause is the misconception refuted below.

### Concrete-to-Abstract Model

**Step 1: build and read the two listings yourself.** Run these commands in your lab VM:

```bash
cat > lab.c <<'EOF'
int clamp_scale(int x, int hi) {
    int y = x * 5;
    if (y > hi)
        y = hi;
    return y;
}
EOF

FLAGS="-fno-asynchronous-unwind-tables -fcf-protection=none -masm=intel"
gcc -m64 -O0 $FLAGS -S lab.c -o lab64_O0.s
gcc -m64 -O2 $FLAGS -S lab.c -o lab64_O2.s
gcc -m32 -O2 -fno-pic $FLAGS -S lab.c -o lab32_O2.s
```

The flags do three jobs:

- `-masm=intel` makes the listing use Intel spelling, matching this course.
- `-fno-asynchronous-unwind-tables` removes `.cfi_*` bookkeeping lines.
- `-fcf-protection=none` removes the `endbr64` instruction. Without it, many distro compilers put `endbr64` (a hardware-security marker that acts as a no-op for our purposes) at every function entry. If you see it, skip it.

**Step 2: the `-O0` shape.** The listing below is a **constructed teaching listing** in the shape `-O0` typically produces. It is not captured tool output. Your file will differ in small details.

```nasm
clamp_scale:                       ; x86-64, -O0 shape
    push rbp                       ; frame pointer set-up
    mov  rbp, rsp
    mov  DWORD PTR [rbp-20], edi   ; spill x   (arg 1 arrives in edi)
    mov  DWORD PTR [rbp-24], esi   ; spill hi  (arg 2 arrives in esi)
    mov  edx, DWORD PTR [rbp-20]
    mov  eax, edx
    shl  eax, 2                    ; x*4
    add  eax, edx                  ; + x  -> x*5
    mov  DWORD PTR [rbp-4], eax    ; y = x*5   (store)
    mov  eax, DWORD PTR [rbp-4]    ; reload y  (load)
    cmp  eax, DWORD PTR [rbp-24]   ; y - hi
    jle  .L2                       ; inverted condition: skip body if y <= hi
    mov  eax, DWORD PTR [rbp-24]
    mov  DWORD PTR [rbp-4], eax    ; y = hi
.L2:
    mov  eax, DWORD PTR [rbp-4]    ; return value staged in eax
    pop  rbp
    ret
```

Three observations about the `-O0` shape:

1. Every variable has a home in memory, and each statement is load, operate, store.
2. The `if` is lowered by branching over the body on the **inverted** condition (`jle`, not `jg`).
3. There is no `sub rsp, N`, yet `[rbp-24]` lies below `rsp`. This leaf function uses the **red zone**, the 128 bytes below `rsp` that System V x86-64 lets leaf functions use. On x86-32 there is no red zone, so the same code would reserve space with `sub esp, N`.

**Step 3: the `-O2` shape**, again a constructed listing:

```nasm
clamp_scale:                       ; x86-64 System V, -O2 shape
    lea   eax, [rdi+rdi*4]         ; eax = x*5
    cmp   eax, esi                 ; flags from (x*5) - hi
    cmovg eax, esi                 ; if (x*5 > hi) eax = hi   (signed "greater")
    ret
```

```mermaid
flowchart LR
  S["C source: y = x*5; if (y > hi) y = hi; return y"] --> O0["-O0: each variable has a stack slot; statement = load, operate, store"]
  S --> O2["-O2: variables live in registers; multiply becomes lea; if becomes cmp plus cmovg"]
  O0 --> R["Same observable result for every input"]
  O2 --> R
```

**Invariant to carry forward:** a compiler preserves observable behavior, not instruction order, instruction count, or variable storage. You read compiled code by finding **inputs, outputs, and side effects**, then explaining each instruction as a cheaper way to achieve them.

### The Idiom Catalog

Each row is a pattern you will see constantly. Learn the *reason*, not just the meaning.

| Idiom | Source meaning | Why the compiler prefers it |
| --- | --- | --- |
| `xor eax, eax` | `eax = 0` | 2-byte encoding versus 5 bytes for `mov eax, 0`. On x86-64 a 32-bit write also zeroes bits 63:32, so `rax` is fully zero. **It overwrites flags.** |
| `lea eax,[rdi+rdi*4]` | `x*5` | One instruction, any destination register, no flags touched, no memory access. Also covers `x*3`, `x*9`, and `a+b*4+c`. |
| `test edi, edi` then `je`/`js` | `x == 0` / `x < 0` | ANDing a register with itself sets ZF and SF without needing a constant. |
| `cmp` + `cmovg` | `if (c) a = b` | No branch, so no wrongly-predicted jump. |
| `xor eax,eax; cmp ..; setl al` | `a < b` as 0 or 1 | `setl` writes only `al`. The earlier `xor` zeroes the rest. |
| `shl eax, 3` | `x*8` | Shift by $k$ multiplies by $2^k$. |
| `imul eax, edi, 7` | `x*7` | A plain multiply when no cheaper formula exists. |
| `cmp edi, 5` / `ja .Ldef` / `jmp [table+rdi*8]` | dense `switch` | The indirect jump indexes an array of code addresses. |

**Jump-table detail:**

- `ja` is an *unsigned* test, so a negative index wraps to a huge unsigned number. One `cmp`/`ja` therefore rejects both "too small" and "too large".
- Table entries are 8 bytes on x86-64 and 4 bytes on x86-32 (`jmp [table+eax*4]`).
- Under a position-independent build the table holds relative offsets. gcc's exact spelling varies, so treat this row as a recognition cue.

**Division by a constant** often appears as an `imul` with a strange large constant followed by shifts. This is recognition only: no `div` instruction does not mean no division.

**AT&T reading lens** (full treatment next unit) for the `-O2` listing:

| Intel | AT&T |
| --- | --- |
| `lea eax, [rdi+rdi*4]` | `leal (%rdi,%rdi,4), %eax` |
| `cmp eax, esi` | `cmpl %esi, %eax` |
| `cmovg eax, esi` | `cmovg %esi, %eax` |

Only the *spelling* flips. `cmp eax, esi` and `cmpl %esi, %eax` both compute `eax - esi`.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: trace `-O2` by hand

Set $x = 4$, $hi = 15$. On entry `edi = 4` and `esi = 15`, because System V passes the first two integer arguments in `rdi` and `rsi`.

| # | Instruction | Effect | Flags afterward | Why |
| --- | --- | --- | --- | --- |
| 1 | `lea eax,[rdi+rdi*4]` | `eax = 4 + 4*4 = 20` | unchanged | `lea` does arithmetic on the address formula and sets no flags. |
| 2 | `cmp eax, esi` | computes $20-15=5$, discards it | ZF=0, SF=0, CF=0, OF=0 | Result positive, no borrow, no signed overflow. |
| 3 | `cmovg eax, esi` | `eax = 15` | unchanged | "Greater" means ZF=0 **and** SF=OF. Both hold, so the move happens. |
| 4 | `ret` | returns `eax = 15` | n/a | System V returns an `int` in `eax`. |

**Second input, $x = 2$, $hi = 15$:**

- After `lea`, `eax = 10`.
- `cmp` computes $10-15=-5$, which is `0xFFFFFFFB`. That gives ZF=0, SF=1, CF=1 (a borrow), OF=0.
- SF≠OF, so `cmovg` does *not* move, and `eax` stays 10.

**Boundary note:** signed overflow in C is undefined behavior, so the compiler may use `lea`, which wraps modulo $2^{32}$. At `x = 0x7FFFFFFF` the `-O0` and `-O2` programs are both allowed to differ from naive expectations.

**Check your trace** with a driver and GDB:

```bash
cat > main.c <<'EOF'
#include <stdio.h>
int clamp_scale(int x, int hi);
int main(void) {
    printf("%d %d\n", clamp_scale(4, 15), clamp_scale(2, 15));
    return 0;
}
EOF
gcc -m64 -O2 -no-pie main.c lab.c -o lab64
./lab64
gdb -q ./lab64
```

Inside GDB:

```
set disassembly-flavor intel
break clamp_scale
run
x/4i $pc
info registers rdi rsi
stepi
p $eflags
```

Your hand trace predicts the program prints `15 10`. Repeat `stepi` and `p $eflags` and compare each step against the table. Then run `objdump -d -M intel lab64 | sed -n '/<clamp_scale>:/,/ret/p'` to confirm the instruction bytes.

#### Prototype inference rules (System V x86-64)

| What you see | What it tells you |
| --- | --- |
| `edi`, `esi` read before written | two 32-bit integer parameters (`int` or `unsigned`) |
| `rdi` used inside `[ ]` | first parameter is a pointer (or `long`) |
| `jg`, `jl`, `cmovg`, `setl`, `sar`, `movsx` | **signed** data |
| `ja`, `jb`, `cmova`, `setb`, `shr`, `movzx` | **unsigned** data |
| value in `eax` at `ret` | returns an `int`-sized value |
| `xmm0` written before `ret` | returns `float` or `double` |
| `rbx`, `rbp`, `r12`–`r15` pushed in the prologue and popped before `ret` | the routine used its callee-saved registers, so it had to restore them |
| none of the preserved registers touched | nothing to restore |

Applied to `clamp_scale`: `int clamp_scale(int, int)`. The signed `cmovg` rules out unsigned. No preserved register is touched, and there is no call, so it is a leaf.

**Contrast with other ABIs:**

- **x86-32 cdecl:** the same body reads `[esp+4]` and `[esp+8]`. Arguments are on the stack, and `ebx`, `esi`, `edi`, `ebp` are preserved.
- **Windows x64:** the same body would read `ecx` and `edx`. A `push rdi` or `push rsi` in a prologue hints at Windows x64, because those registers are callee-saved there but are argument registers in System V.

#### Faded Example

A constructed `-O2`-shape listing, with the reasoning partly removed:

```nasm
f:
    xor   eax, eax
    cmp   edi, esi
    setl  al
    shl   eax, 3
    ret
```

> [!question] Faded Step
>
> 1. Why does `xor eax, eax` come *before* `cmp` and not after it?
> 2. With `edi = 3`, `esi = 7`, what is `eax` at `ret`?
> 3. Write the prototype and a one-line C body.

> [!check]- Answer & Why
>
> 1. `xor` clears CF and OF and sets ZF/SF from its result, destroying the flags `setl` needs. If it ran after `cmp`, `setl` would see SF=0 and OF=0, so "SF≠OF" would be false and the result would always be 0. Placed before `cmp`, it zeroes all of `eax`, and `setl al` then writes only the low byte.
> 2. $3 < 7$ is true, so `al = 1` and `eax = 1`. `shl eax, 3` gives $1 \times 8 = 8$.
> 3. `int f(int a, int b) { return (a < b) * 8; }`. The `setl` family is signed, so the types are `int`.

#### Misconception Repair

**Misconception 1: "Optimized code is one instruction per source operation, in source order."**

- *Refutation:* the `-O2` listing has no `mul`, no `if` branch, no store to `y`, and no spill of `hi`. The multiply fused into an address formula, and the conditional assignment fused with its comparison.
- Even the `-O0` listing is not one instruction per operation: `x*5` took three instructions plus a spill and a reload.
- *Rule:* read for *meaning* (inputs, outputs, side effects), not line-for-line correspondence.

**Misconception 2: "`xor eax,eax` and `lea`-as-arithmetic are mistakes."**

- *Refutation:* both are deliberate. `xor eax, eax` is shorter than `mov eax, 0` and still zeroes all of `rax` on x86-64. It is placed only where flags are not needed afterward.
- The compiler emits `mov eax, 0` instead when it must preserve flags between a `cmp` and a later `jcc`.
- `lea` is a free arithmetic unit that sets no flags and does not touch memory.
- A "weird" instruction usually means the compiler knows a cheaper way. Look for the idiom before assuming a bug.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> A routine from a synthetic lab binary, again constructed in `-O1` shape, x86-64 System V:
>
> 
>
```nasm
digit_of:
    test  rdi, rdi
    je    .Lbad
    movzx eax, BYTE PTR [rdi]
    sub   eax, 48
    cmp   al, 9
    ja    .Lbad
    ret
.Lbad:
    mov   eax, -1
    ret
```
>
> **(a)** Infer the prototype and the meaning of the return value.  
> **(b)** Explain causally why a *single* `cmp al, 9` / `ja` handles both "character below '0'" and "character above '9'".  
> **(c)** Which registers must the routine preserve, and how does the listing show that?  
> **(d)** What changes on x86-32 cdecl, and which two registers would a Windows x64 build read for the argument?

> [!check]- Answer & Why  
> **(a)** `int digit_of(const unsigned char *s)`.
>
> - `rdi` is tested and then used inside `[ ]`, so it is a pointer.
> - `test rdi, rdi` plus `je` is a null-pointer guard.
> - `movzx` zero-extends one byte, which suggests `unsigned char`. A plain `char` source cast to unsigned would look the same.
> - It returns the digit value $0$–$9$ for `'0'`–`'9'`, and $-1$ for null or non-digit.
>
> **(b)** `sub eax, 48` turns `'0'`..`'9'` (48..57) into 0..9. A byte below `'0'` produces a negative number, whose low byte `al` is a large unsigned value such as `0xFF`. A byte above `'9'` produces `al` of 10 or more. The unsigned `ja` against 9 therefore rejects both sides at once. This is the same wraparound trick as the jump-table bounds check.
>
> **(c)** None. It writes only `eax` (scratch) and never touches `rbx`, `rbp`, or `r12`–`r15`. There is also no stack use and no `call`, so it is a leaf.
>
> **(d)**
>
> - On x86-32 the pointer would come from `[esp+4]`, loaded into a register first (for example `mov edx, [esp+4]`). The pointer test and `movzx` would use that register, and the result still goes in `eax`.
> - On Windows x64 the pointer arrives in `rcx`, not `rdi`.
> - Nothing else about the body changes.

### Retention Anchors

**Core primitives**

- `-O0` = every variable lives in memory (stack slots), with a frame pointer and a load/operate/store rhythm.
- `-O1`/`-O2` = variables live in registers, and expressions merge into fewer instructions.
- Idioms to recognize on sight: `xor r32,r32`, `lea` arithmetic, `test r,r` + `jcc`, `cmp` + `cmovcc`, `setcc` after a pre-zeroed register, `shl`/`imul` for multiply, `cmp` + `ja` + indirect `jmp` for a jump table.
- Prototype from body: read-before-write argument registers, the `[ ]`-use of a register (pointer), the jcc/cmov/setcc family (signedness), the register holding the result at `ret`, and any push/pop of preserved registers.

**Causal edges**

- The compiler preserves observable behavior, so register allocation and instruction selection are free to change.
- `xor` clobbers flags, so it appears before the `cmp` that feeds a `setcc`, never between a `cmp` and its `jcc`.
- `lea` sets no flags, which is why `cmp` still follows it.
- Unsigned `ja` after a subtraction catches both ends of a range through wraparound.
- A leaf function with no `sub rsp` at `-O0` is using the red zone, and that exists only on System V x86-64.

**Boundary conditions**

- Listings in this unit are constructed teaching shapes. Real compiler output varies by gcc version and flags, so always compare against your own `-S` and `objdump -d -M intel`.
- A baseline x86-32 target without `cmov` may emit a branch where x86-64 emits `cmovg`. [Inference]
- `endbr64`, `.cfi_*`, and PLT stubs are noise you can skip.
- Windows x64 swaps argument registers (`rcx`, `rdx`, `r8`, `r9`) and makes `rdi` and `rsi` callee-saved.
- Next unit (ch08.it02) formalizes the AT&T/GAS translation lens so you can read the same listings in either spelling.
