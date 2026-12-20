## Chapter 1 Synthesis: From Assembly to C: The x86-64 Bridge

This chapter ran in one direction: **registers and addressing → flags and jumps → the stack → C that compiles onto all three**. Each unit supplied a mechanism the next one needed. Practice below is mixed across units on purpose, because on a real binary you never know which mechanism a given line belongs to until you look.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Registers + Intel syntax<br/>(dest first)"] --> B["Addressing: EA = base + index*scale + disp<br/>mov [..] touches memory"]
    B --> C["lea: same EA math,<br/>no memory touched, flags unchanged"]
    A --> D["cmp / test set flags<br/>(a-b computed, result discarded)"]
    D --> E["jcc reads flags<br/>signed: jl jg / unsigned: jb ja"]
    E --> F["Labels become addresses<br/>jump writes rip"]
    F --> G["Loops and ifs<br/>(while: test at bottom, same condition<br/>if: jump over body, opposite condition)"]
    F --> H["call pushes return address, sets rip<br/>ret pops into rip"]
    B --> I["rsp / rbp: stack is ordinary memory<br/>accessed via [rbp-N]"]
    H --> I
    I --> J["Frame: saved rbp, return address, locals<br/>sub rsp,N reserves locals"]
    J --> K["C function = compiled frame<br/>push rbp ... pop rbp"]
    G --> K
    C --> K
    L["C types: sizeof decides width<br/>int = 4 bytes / long = 8 bytes"] --> M["eax vs rax, DWORD vs QWORD"]
    M --> K
    N["System V ABI: rdi rsi rdx rcx r8 r9, return in rax"] --> K
    K --> O["gcc -S -masm=intel<br/>read it back as roles, not exact lines"]
    P["-O0 literal translation<br/>-O2 may merge or delete C lines"] --> O
```

**How to read it:** the left branch (addressing, `lea`) is the arithmetic toolkit. The middle branch (flags, jumps) is decision-making. The stack branch is what makes reusable functions possible. The C layer sits on top and does not add new machine behavior: it fixes *agreements* (type sizes, argument registers, return register) so separately compiled code can cooperate.

### Side-by-Side Discrimination Table

| Confusable pair | Use / mean A | Use / mean B | Failure mode when mixed up |
| --- | --- | --- | --- |
| `mov r, [x]` vs `lea r, [x]` | `mov`: **read memory** at the address and put the data in `r` | `lea`: **compute** the address, put the number in `r`, touch no memory | Predicting a data value where `lea` produced an address; or expecting `lea` to fault on a bad pointer (it never dereferences) |
| `lea` vs `add` for arithmetic | `lea r, [x+x*4]`: fast `x*5`, **flags untouched**, can write to a different destination | `add`: updates flags, two-operand form overwrites its destination | Putting a `lea` between `cmp` and `jcc` is safe; an `add` there silently changes the condition |
| `jl/jg` vs `jb/ja` | Signed data: `jl jle jg jge` | Unsigned data: `jb jbe ja jae` (`je`/`jne` work for both) | A negative number read as a huge unsigned value, so the loop exits at the wrong time or never |
| `while` lowering vs `if` lowering | `while`: test at bottom, jump back on the condition **as written** | `if`: jump **over** the body on the **opposite** condition | Reading an exit jump as the loop condition (it is the negation); inverted logic in a reconstructed C `if` |
| `jmp` vs `call` | `call L`: pushes return address, then `rip = L`; pairs with `ret` | `jmp L`: only writes `rip`; nothing recorded | `ret` after a `jmp` pops whatever was on top of the stack into `rip` and lands in garbage |
| `push`/`pop` vs `sub`/`add rsp` | `push v` = `sub rsp,8` + store; `pop` = load + `add rsp,8` (one slot, with data movement) | `sub rsp, N` reserves a block of locals in one step, with no data moved | Unbalanced pushes before `ret` send `rip` to the wrong word; skipping `sub rsp, N` lets `call` overwrite locals |
| `rsp` vs `rbp` | `rsp` moves with pushes, pops, and calls | `rbp` stays fixed during the function, so `[rbp-8]` is a stable name for a local | Using `rsp`-relative offsets after a `push` and reading the wrong slot |
| 32-bit vs 8/16-bit register write | Writing `eax` **zeroes the upper 32 bits** of `rax` | Writing `ax` or `al` leaves the upper bits untouched | Stale upper bits when a narrow write is later read through the full register |
| `-O0` vs `-O2` output | `-O0`: every variable lives in memory, literal translation, easy to map to C | `-O2`: lines merged, variables in registers, whole lines deleted | Expecting `[rbp-N]` locals in optimized code, or concluding a C line "wasn't compiled" |
| Frame lifetime vs byte lifetime | Locals are **owned** only while the frame is live | The bytes persist after `ret`, but nobody owns them | Returning a pointer to a local: it looks valid until the next call overwrites it |

### Interleaved Practice Set

> [!question] Problem 1: Address or data?  
> Given `rcx = 0x1000`, `rdx = 3`, and memory at `0x1018` holding the 8-byte value `0x77`:
>
> 
>
```
lea rax, [rcx + rdx*8]
mov rbx, [rcx + rdx*8]
```
>
> (a) What are `rax` and `rbx` afterward? (b) Which of the two could fault if `0x1018` were unmapped? (c) Then `add rax, 1` runs. What does the next `jcc` see?

> [!check]- Answer & Why  
> (a) EA = 0x1000 + 3×8 = **0x1018**. `rax = 0x1018` (the address, computed only). `rbx = 0x77` (the data read from that address).  
> (b) Only the `mov`. `lea` never touches memory, so it cannot fault.  
> (c) The `add` sets flags from `0x1018 + 1`. A following `jcc` sees **`add`'s** flags, not anything from `lea`, which leaves flags alone. If a `cmp` came earlier, this `add` has overwritten its flags.  
> **Why:** the discriminator is the brackets' role. Next to `mov`, they mean a memory access; next to `lea`, they mean address arithmetic only. Only the index is scaled, and scale ∈ {1,2,4,8}.

> [!question] Problem 2: Signed or unsigned?  
> A C function loops `for (i = n; i >= 0; i--)` where `i` is declared `unsigned int`. The compiler emitted:
>
> 
>
```
cmp  DWORD PTR [rbp-4], 0
jge  .L_body
```
>
> (a) Is that the correct jump for the C as written? (b) What actually happens at runtime when `i` reaches 0 and is decremented? (c) What does this say about choosing the jump from the machine code alone?

> [!check]- Answer & Why  
> (a) No. `jge` is the **signed** jump. For an unsigned `i`, the compiler would use an unsigned jump (`jae`). A `jge` here indicates the variable is a signed `int`, so the decompiled C is probably declared with the wrong type.  
> (b) If `i` really is unsigned, `i >= 0` is always true, so after 0 the decrement wraps to `0xFFFFFFFF` and the loop never exits. If it's signed (as `jge` suggests), the loop stops correctly when `i` becomes −1.  
> (c) The jump mnemonic is evidence of the **signedness of the source type**. When reconstructing C from assembly, `jl/jg` means signed and `jb/ja` means unsigned.  
> **Why:** `cmp` only produces flags. Which flags `jcc` reads (sign/overflow vs carry) is what encodes signed versus unsigned meaning.

> [!question] Problem 3: Frame bookkeeping  
> A function is compiled at `-O0`:
>
> 
>
```
push rbp
mov  rbp, rsp
sub  rsp, 16
mov  DWORD PTR [rbp-4], edi
mov  DWORD PTR [rbp-8], esi
...
leave        ; equivalent to: mov rsp, rbp ; pop rbp
ret
```
>
> (a) Which registers hold the C arguments on entry, and what are their C-level types (judging by the register names and `DWORD`)? (b) At the instruction `mov [rbp-4], edi`, where is the return address relative to `rbp`? (c) If someone deleted the `sub rsp, 16` line but the body still called another function, what could go wrong?

> [!check]- Answer & Why  
> (a) `edi` and `esi` are the first two System V integer argument registers (`rdi`, `rsi`); the `e` names and `DWORD` mean both are **4-byte ints** (`int f(int a, int b)`).  
> (b) At `[rbp+8]`. The saved caller `rbp` sits at `[rbp]`, and locals at `[rbp-4]`, `[rbp-8]`.  
> (c) Without `sub rsp, N`, `rsp` still points at `rbp`, so locals sit **above** `rsp` in what looks like free space. A `call` pushes its return address at `[rsp-8]`, and the callee's frame lands beneath `rsp`, overwriting the locals at `[rbp-4]` and `[rbp-8]`. In this small case the locals would be corrupted by the callee's own saved-`rbp` push.  
> **Why:** `rbp` is a fixed anchor and `rsp` marks the edge of owned space. `sub rsp, N` is what moves that edge below the locals so later pushes and calls go beneath them.

> [!question] Problem 4: Reading `-O0` output back into C  
> You see:
>
> 
>
```
mov  eax, DWORD PTR [rbp-4]
lea  edx, [rax+rax*2]
mov  eax, DWORD PTR [rbp-8]
add  eax, edx
pop  rbp
ret
```
>
> (a) Write plausible C for the body's return expression. (b) Why is the result already in the right place for the caller? (c) After `mov eax, ...`, what is true about the upper half of `rax`, and why does it matter for a `long` return?

> [!check]- Answer & Why  
> (a) `return 3*a + b;`, where `a` is at `[rbp-4]` and `b` at `[rbp-8]`. `lea edx, [rax+rax*2]` computes `a + a*2 = 3a` without touching flags; `add` then adds `b`.  
> (b) System V returns integer results in `rax` (`eax` for a 4-byte `int`), so the final `add eax, edx` already leaves the value where the caller looks. No extra move is needed.  
> (c) A write to `eax` **clears the upper 32 bits** of `rax`. That is harmless for an `int` return. For a `long` return the compiler would use `rax` itself and 8-byte loads (`QWORD PTR`), because the upper half would otherwise be zeroed rather than carrying data.  
> **Why:** type size drives register width, and the ABI fixes the return register. `lea` doing arithmetic and the 32-bit zeroing rule both come from the register unit, now tied to C types.

### Novel Transfer Challenge

> [!question] Challenge: Diagnose a crash from a fragment you have never seen  
> A colleague hands you this disassembly and says "it works with one call but crashes on the second." Nothing else is provided.
>
> 
>
```
sum_to:
    push rbp
    mov  rbp, rsp
    mov  DWORD PTR [rbp-4], edi      ; n
    mov  DWORD PTR [rbp-8], 0        ; total
    jmp  .test
.body:
    mov  eax, DWORD PTR [rbp-4]
    add  DWORD PTR [rbp-8], eax
    sub  DWORD PTR [rbp-4], 1
.test:
    cmp  DWORD PTR [rbp-4], 0
    jg   .body
    mov  eax, DWORD PTR [rbp-8]
    pop  rbp
    ret
```
>
> 
>
```
main_part:
    mov  edi, 5
    jmp  sum_to
    mov  DWORD PTR [rbp-12], eax
```
>
> (1) Reconstruct the C for `sum_to`. (2) Is the loop's own control flow correct, and which jump type tells you the signedness? (3) Find the bug in `main_part` and say exactly where `rip` ends up after `ret`. (4) Explain why the "first call works" symptom is plausible, using the stack model. (5) Give the one-instruction fix.

> [!check]- Answer & Why  
> (1) ```c  
> int sum_to(int n) {  
>  int total = 0;  
>  while (n > 0) {  
>  total += n;  
>  n -= 1;  
>  }  
>  return total;  
> }
>
> 
>
```
The test is at the bottom, with `jg` jumping back on the condition **as written** (`n > 0`), which matches the `while` lowering rule.
(2) The loop itself is correct: the counter moves toward the exit via `sub ... 1`, the flags come straight from the `cmp`, and `jg` is the **signed** greater-than jump, so `n` is a signed `int`. It also leaves `sum_to` without a `sub rsp` because it makes no calls (a leaf function), so locals sitting below `rsp` is safe here.
(3) The caller uses **`jmp sum_to` instead of `call sum_to`**, so no return address is pushed. When `sum_to` executes `ret`, it pops whatever word happens to be on top of the stack into `rip`. That is the caller's own caller's return address (or other stale data), so `rip` lands somewhere unrelated to the instruction after the jump. The `mov [rbp-12], eax` never runs as intended.
(4) If the stack top happens to hold a valid return address from an earlier `call` (for example, the one that entered `main_part`), `ret` "returns" to *that* caller, skipping the rest of `main_part`, and the program appears to work once. On the next invocation the stack contents differ, so `ret` pops garbage and `rip` goes wild. `ret` trusts the top of the stack blindly, and `jmp` recorded nothing for it to trust.
(5) Replace `jmp sum_to` with `call sum_to`. This pushes the next instruction's address, so `ret` pops it back into `rip`, and the result in `eax` is stored into `[rbp-12]` as intended.
**Why:** this combines all four units: the `while` lowering and signed jump (flags and jumps), `push`/`pop rbp` and the `rbp`-relative locals (stack frames), `call` versus `jmp` and `ret` (stack), and the `int` argument in `edi` with the result in `eax` (C types and ABI).
```
