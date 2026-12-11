## Chapter 8 Synthesis: Integration: Unseen Code, the AT&T Lens & Unaided Authoring

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Unseen listing from gcc -S, objdump, GDB, or a colleague"] --> B["AT&T lens: destination on the right, size suffixes, dollar sign means value, bare symbol means memory"]
    B --> C["Same bytes, different spelling: translate to Intel only after the operands are decoded"]
    C --> D["Compiler idioms: xor zeroing, lea math, test plus jcc, cmov, setcc, shl or imul, jump table"]
    D --> E["Optimization level tells you where variables live: O0 in stack slots, O2 in registers"]
    E --> F["Prototype from body: read-before-write registers, pointer uses, signedness from jcc family, result register at ret"]
    F --> G["Four-column hand trace: instruction, registers, flags, memory or stack"]
    G --> H["Invariants hold: RSP or ESP at ret equals entry, loop invariant, return value register"]
    H --> I["Capstone A: write the argument and return map first, then author the routine for the target ABI"]
    I --> J["Capstone B: add syscalls, argv, and exit codes; fill the four spec slots, branch negative, zero, positive"]
    J --> K["Test and debug: classify symptom, run under GDB, find first trace row that disagrees"]
    K -->|"mismatch found"| G
    K -->|"all rows agree"| L["Unaided authoring: spec in, correct routine out, with edge cases 0, -1, 0xFF, last byte"]
    F -.->|"preconditions and edge inputs"| I
    B -.->|"a dropped dollar sign still assembles"| K
```

**How to read it:** The first half (A to F) is about *reading* code you did not write. The second half (G to L) is about *proving* and *producing* code. The loop from K back to G is the habit that ties the chapter together: when a result disagrees with your expectation, go back to the trace and find the first row where reality and your table differ.

### Side-by-Side Discrimination Table

| Confusable pair | Choose A when… | Choose B when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **`-O0` vs `-O1`/`-O2` listing** | **A (`-O0`):** you see a frame pointer and a load/operate/store rhythm, so every variable lives in a stack slot. | **B (`-O2`):** you see values staying in registers and several expressions merged into one instruction. | Hunting for "the variable `i`" in an `-O2` listing, or assuming an `-O0` shape tells you what the optimized build does. |
| **AT&T vs Intel/NASM spelling** | **A (AT&T):** the listing is unfamiliar. objdump, GDB, and `gcc -S` default to it. Value is `$sym`, memory is `sym`, and the destination is on the right. | **B (Intel/NASM):** you are authoring in NASM or reading `objdump -M intel`. Address is `sym`, contents is `[sym]`, and the destination is on the left. | Dropping a `$` turns an immediate into a memory load, and the line still assembles. Pasting objdump Intel output into NASM also breaks. |
| **Skimming vs tracing** | **A (skim):** you only need the specification *hypothesis*: reads, writes, saved registers, loop shape. | **B (trace):** you need the actual answer. Build the four-column table and check the invariants. | `movsx` vs `movzx` is a one-word difference that changes the result. A skim reads them as the same. |
| **Signed vs unsigned reading** | **A (signed):** `movsx`, and `jl`/`jg`/`cmovg`/`cmovns`, for values that can be negative. | **B (unsigned):** `movzx`, and `jb`/`ja`, for counts, bytes, argc, and range checks via wraparound. | Signed `jl` on argc or on a byte range gives wrong answers for `0xFF` or huge values. |
| **Pre-test vs bottom-test loop** | **A (pre-test):** the count may be 0, so `test`/`jz` goes at the top. | **B (bottom-test):** the count is guaranteed at least 1, and you have stated that precondition. | A bottom-test loop with count 0 runs about 2³² (or 2⁶⁴) times, or reads past the buffer. |
| **32-bit vs 64-bit width on x86-64** | **A (32-bit op):** the parameter is truly a 32-bit `int`. Remember that writing a 32-bit register zeroes bits 63:32. | **B (64-bit op):** the parameter is `size_t`, `long`, or a pointer, so use `test rdx, rdx`. | Porting `test edx, edx` into a `size_t` test ignores the high half of the count. |
| **cdecl vs stdcall return** | **A (cdecl):** the caller cleans up, so use plain `ret`. | **B (stdcall):** the callee cleans up, so use `ret N`. | Mixing them leaves the stack off by N bytes after the call. |
| **System V vs Windows x64 arguments** | **A (System V):** the first arguments arrive in RDI, RSI, RDX, … | **B (Windows x64):** the first arguments arrive in RCX, RDX, … | A Linux body that uses EDX as scratch destroys argument 2 on Windows x64. |
| **`syscall` (x86-64) vs `int 0x80` (x86-32)** | **A (x86-64):** read 0, write 1, exit 60. The result comes back in RAX, and RAX, RCX, R11 are clobbered. | **B (x86-32):** read 3, write 4, exit 1. The result comes back in EAX, and EBX/ECX/EDX are reloaded before each call. | Using the wrong number table runs a different syscall, or none, with no warning. |
| **`add`/`sub` vs `inc`/`dec` before a Jcc** | **A (`add`/`sub`):** you need CF too, since they rewrite all the arithmetic flags. | **B (`inc`/`dec`):** you only need ZF/SF/OF. CF is preserved, and nothing may sit between them and the Jcc. | Reading CF after `inc`/`dec`, or putting an `inc` between a `cmp` and its Jcc, gives the wrong branch. |

### Interleaved Practice Set

> [!question] **Problem 1: An unseen AT&T routine (x86-64 System V)**  
> You find this listing in someone else's repo:
>
> 
>
```
f:
    xorl    %eax, %eax
    testq   %rsi, %rsi
    je      .L2
.L3:
    movzbl  (%rdi), %edx
    addl    %edx, %eax
    incq    %rdi
    decq    %rsi
    jne     .L3
.L2:
    ret
```
>
> (a) Write the prototype you would infer and say what the routine computes. (b) Translate the `movzbl` line to Intel syntax and decode its letters. (c) What does `f(p, 3)` return when the bytes at `p` are `01 02 FF`? (d) What would change if the `movzbl` were `movsbl`? (e) Why is it `testq %rsi, %rsi` and not `testl %esi, %esi`?

> [!check]- Answer & Why  
> **(a)** `unsigned int f(const unsigned char *p, size_t n)`, which returns the sum of the `n` bytes at `p`. RDI is used as `(%rdi)`, so it is a pointer. RSI is read before it is written and is a counter. EAX holds the result at `ret`. There are no pushes or pops, so no preserved registers are touched.
>
> **(b)** `movzx edx, BYTE PTR [rdi]`. In `movzbl`, `movz` means zero-extend, `b` is the source size (byte), and `l` is the destination size (long, 32-bit). The source is first, then the destination.
>
> **(c)** EAX goes 1, 3, 258 across the three laps, while RSI goes 2, 1, 0. The loop exits when `decq` produces ZF = 1, and the routine returns **258**.
>
> **(d)** `movsbl` sign-extends, so `FF` becomes −1 and the sum is 1 + 2 − 1 = **2**. This is exactly the kind of one-word difference that makes "skim = trace" an error.
>
> **(e)** On x86-64 a `size_t` is 64 bits. `testl %esi, %esi` would ignore the upper half of the count, so a count like 2³² would look like zero. The pre-test (`test` + `je` at the top) is also what makes `n = 0` safe, because the routine returns 0 without touching memory. `je` follows `testq` directly, and `xorl` comes *before* the `test`, so the flag-clobbering rule is respected.

> [!question] **Problem 2: A silent `$` and a mystery exit code**  
> This 64-bit Linux program is assembled with GAS (AT&T syntax):
>
> 
>
```
_start:
    movl    $60, %eax
    movl    $3, %edi
    syscall
```
>
> (a) What does `echo $?` print after running it? (b) A teammate "simplifies" the first line to `movl 60, %eax`. It still assembles. What does `echo $?` print now, and why? (c) What would GDB's `x/i $pc` show at the crash, and what does that tell you about the cause? (d) Write the NASM spelling of both the correct and the broken line.

> [!check]- Answer & Why  
> **(a)** `3`. The syscall number 60 is `exit` on x86-64, and the status is passed in EDI.
>
> **(b)** `139`. Without `$`, `60` is a *memory address*, not a value, so the CPU tries to load 4 bytes from address 60. That page is not mapped, so the process gets SIGSEGV (signal 11). A shell reports death by signal as 128 + signal, so 128 + 11 = 139. The rule of thumb that `$?` ≥ 128 means a signal killed the process applies here.
>
> **(c)** `x/i $pc` can read the faulting instruction, and it shows a `mov` with a memory operand (objdump spells it `mov 0x3c,%eax`). Since the instruction is readable and is a memory load, the suspect is a dropped `$` rather than a bad `ret` or `jmp` target.
>
> **(d)** Correct: `mov eax, 60`. Broken: `mov eax, [60]`. In NASM the brackets mean "contents", and in AT&T the `$` means "value", so the same mistake is spelled differently in each syntax.

> [!question] **Problem 3: An optimized idiom, then a port**  
> At `-O2` you see:
>
> 
>
```
clamp:
    xorl    %eax, %eax
    testl   %edi, %edi
    cmovns  %edi, %eax
    ret
```
>
> (a) Give the prototype and what it computes. (b) Why does `xorl` come before `testl` and not after it? (c) What does it return for −5, 0, and 7? (d) Rewrite the body in Intel syntax for **Windows x64**. (e) Roughly how would the `-O0` build differ?

> [!check]- Answer & Why  
> **(a)** `int clamp(int x)`, which returns `max(x, 0)`. EDI is read before it is written, so it is an argument. EAX holds the result at `ret`. `cmovns` tests the sign flag, so the compiler treats `x` as signed.
>
> **(b)** `xor` clobbers the flags. If it came *after* `test`, it would overwrite the flags that `cmovns` needs. Placed *before*, it is just a zeroing idiom that costs nothing in the flag chain.
>
> **(c)** −5 → SF = 1, so no move, and the result is **0**. 0 → SF = 0, so EAX = 0, which is **0**. 7 → SF = 0, so EAX = 7, which is **7**.
>
> **(d)** Windows x64 passes the first argument in ECX:
>
> 
>
```
xor   eax, eax
test  ecx, ecx
cmovns eax, ecx
ret
```
>
> **(e)** At `-O0` the argument would be stored to a stack slot (with a frame pointer, or the red zone on System V since this is a leaf function), then reloaded, compared, and branched on. The load/operate/store rhythm is the sign of `-O0`. The behavior is identical, since the compiler preserves observable behavior.

> [!question] **Problem 4: Counting offsets and tracing in x86-32 cdecl**
>
> 
>
```
g:
    pushl   %ebx
    movl    8(%esp), %ebx
    movl    12(%esp), %edx
    xorl    %eax, %eax
    testl   %ebx, %ebx
    je      .Ldone
.Lloop:
    addl    %edx, %eax
    decl    %ebx
    jne     .Lloop
.Ldone:
    popl    %ebx
    ret
```
>
> (a) Which stack slots do `8(%esp)` and `12(%esp)` refer to, and why those numbers? (b) Trace `g(3, 5)`. (c) What does `g` compute, and which input breaks the "intended" meaning? (d) Why are `pushl %ebx` and `popl %ebx` there?

> [!check]- Answer & Why  
> **(a)** At entry, `[esp]` is the return address, `[esp+4]` is arg 1, and `[esp+8]` is arg 2. The `pushl %ebx` moves ESP down by 4, so arg 1 is now at `8(%esp)` and arg 2 is at `12(%esp)`. The rule is to count every `push` since entry.
>
> **(b)** With E as ESP at entry: after the push, ESP = E−4. Then EBX = 3 and EDX = 5. After the `xor`, EAX = 0. The `test` gives ZF = 0, so the loop is entered. Lap 1: EAX = 5, EBX = 2. Lap 2: EAX = 10, EBX = 1. Lap 3: EAX = 15, EBX = 0, and ZF = 1 ends the loop. After `popl`, ESP = E and EBX is restored. The routine returns EAX = **15**.
>
> **(c)** It computes `arg1 × arg2` by repeated addition, with arg1 treated as an unsigned count. `arg1 = 0` is safe because of the pre-test. A *negative* `arg1` is a huge unsigned count (about 4 billion laps), so the precondition is "arg1 ≥ 0 and reasonably small". One passing input does not prove this, so state the precondition and try a second path.
>
> **(d)** In cdecl, EBX is a callee-preserved register. The routine uses it as a counter, so it must save it on entry and restore it before `ret`. ESP just before `ret` must equal its entry value, which is why every path out of the routine must reach the `popl`. An early `ret` would skip it.

### Novel Transfer Challenge

> [!question] **A complete program you have never seen**  
> You are handed this x86-64 Linux program (AT&T syntax) and told only: *"It reports something about its first argument through its exit status."*
>
> 
>
```
_start:
    movq    (%rsp), %rax
    cmpq    $2, %rax
    jb      .Lnoarg
    movq    16(%rsp), %rdi
    xorl    %edx, %edx
.Lscan:
    cmpb    $0, (%rdi,%rdx)
    je      .Lend
    incq    %rdx
    jmp     .Lscan
.Lend:
    movl    %edx, %edi
    movl    $60, %eax
    syscall
.Lnoarg:
    movl    $2, %edi
    movl    $60, %eax
    syscall
```
>
> (a) Translate the `cmpq`, `cmpb`, and `movq 16(%rsp), %rdi` lines to Intel syntax. Explain why `cmpb` needs its `b`. (b) Fill in a four-slot spec for the program: inputs, outputs, error handling, and edge cases. (c) Predict `$?` for: no argument; `hello`; the empty string `""`; and a 300-character argument. (d) The exit status cannot distinguish two of those cases. Which two, and what would you change in the *spec* (not the code) to fix it?

> [!check]- Answer & Why  
> **(a)**
>
> - `cmpq $2, %rax` → `cmp rax, 2`. In AT&T `cmp a, b` sets the flags from **b − a**, so this is RAX − 2, and `jb` (unsigned below) fires when argc < 2.
> - `cmpb $0, (%rdi,%rdx)` → `cmp BYTE PTR [rdi+rdx], 0`. No register appears in the instruction, so nothing fixes the operand size. The `b` suffix is mandatory, and without it the assembler rejects the line as ambiguous.
> - `movq 16(%rsp), %rdi` → `mov rdi, QWORD PTR [rsp+16]`. At `_start`, `(%rsp)` is argc, `8(%rsp)` is `argv[0]`, and `16(%rsp)` is `argv[1]`. The `disp(base,index,scale)` form is `[base + index*scale + disp]`, with scale 1 where omitted.
>
> **(b)**
>
> - *Inputs:* argc and `argv[1]`, a NUL-terminated string.
> - *Outputs:* an exit status equal to the length of `argv[1]`.
> - *Error handling:* no argument gives status 2 (a usage error).
> - *Edge cases:* an empty string gives 0, and lengths of 256 or more wrap, because only the low 8 bits of the status survive.
>
> A missing slot, like the 256+ case here, is a missing exit-code row.
>
> **(c)** No argument gives **2**. `hello` gives **5**. `""` gives **0**. A 300-character argument gives **44**, since 300 mod 256 = 44. The program is also correct about `argc`: `jb` is the right unsigned test for a count.
>
> **(d)** The empty string (0) and a 256-character argument (256 mod 256 = 0) both produce status 0, and a 300-character argument looks like a 44-character one. The fix is in the spec: either document "lengths are reported modulo 256", or change the output to print the length with `write` and keep the exit status only for success (0) versus usage error (2). Code changes cannot fix this, because the exit status is only 8 bits wide.
