## Lab: Unassisted Nested and Recursive Routines with Frame Diagrams

### Advance Organizer

**Goal.** From a one-line spec such as "factorial" or "Fibonacci," write a recursive routine unaided in both x86-32 and x86-64. Draw one stack frame per activation for a small input, then verify every slot in GDB.

An **activation** is one running copy of a routine, with its own frame. **Recursion** means a routine calls itself. The **base case** is the input where it stops calling itself and just answers.

**Refreshers (one sentence each).**

- *ch05.it03:* a prologue (`push ebp; mov ebp, esp; sub esp, N`) builds a frame, and `leave; ret` tears it down.
- *ch05.it05:* a routine that overwrites a register its caller still needs breaks the caller unless it saves and restores it.
- *ch04.it07:* a counted loop is a compare, a branch, and a step, and you audit its edges (first and last iteration) by hand.

**New in this unit (three ideas).**

1. A **homemade calling convention**: a register/stack map written *before* any code.
2. A **recursion trace**: one frame per activation, a chain of return addresses, and stack depth = activations × frame size.
3. A **stack-balance audit**: ESP/RSP just before `RET` must equal its value at routine entry.

**When to use this procedure.** Use it whenever a routine calls another routine, itself included, and you must prove it correct by hand before running it.

---

### Entry Prediction

A first attempt at `fact(n)` ("n times fact of n-1") passes n in `ECX` and returns the answer in `EAX`. It has no frame. Its author reasons: "`ECX` already holds n, so after the inner call I can just multiply by it."

```nasm
fact:
    cmp  ecx, 1
    jbe  .base            ; n <= 1 (unsigned): stop
    dec  ecx              ; n-1
    call fact             ; EAX = fact(n-1)
    imul eax, ecx         ; EAX = EAX * "n"
    ret
.base:
    mov  eax, 1
    ret
```

The driver is `mov ecx, 5 / call fact / mov ebx, eax / mov eax, 1 / int 0x80`.

> [!question] Predict  
> (a) Does every `RET` return to the right place? (b) What does `echo $?` print? Trace `ECX` for `fact(3)` first if you are unsure.

> [!check]- Answer & Why  
> (a) Yes, the stack is perfectly balanced. Every `CALL` is matched by exactly one `RET`, and nothing else touches ESP.  
> (b) It prints **1**, not 120.
>
> Trace `fact(3)`:
>
> - Activation A starts with `ECX=3`, decrements to 2, and calls.
> - B decrements to 1 and calls.
> - C takes the base case: `EAX=1`, `ECX` is still 1, and it returns.
> - Back in B: `imul eax, ecx` computes 1×1 = 1.
> - Back in A: `ECX` is still 1, so it computes 1×1 = 1.
>
> Every activation shares the same physical `ECX`. The "callee" is the same code as the "caller," so it overwrites the caller's live register, exactly the clobber failure from ch05.it05. The fix is not a new instruction. Each activation needs private storage for its own n, and that storage is its frame.
>
> This also refutes the converse of the second misconception: a **balanced stack does not imply a correct result**. The audit below is necessary, not sufficient.

---

### Conceptual Why + Worked Example

#### Step 0: Write the register/stack map first (the homemade convention)

A routine is only correct *relative to a contract*. Write the contract before the code, using this card:

| Item | x86-32 `fact` | x86-64 `fact` |
| --- | --- | --- |
| Input | `ECX` = n, unsigned, 0..12 | `RCX` = n, unsigned, 0..20 |
| Output | `EAX` = n! | `RAX` = n! |
| Preserved | `ECX`, `EBX`, `ESI`, `EDI`, `EBP`, DF | `RCX`, `RBX`, `RSI`, `RDI`, `RBP`, `R8`-`R15`, DF |
| Clobbered | `EAX`, EFLAGS | `RAX`, RFLAGS |
| Frame (per activation) | 4 (return addr) + 4 (saved EBP) + 4 (local n) = **12 bytes** | 8 + 8 + 8 = **24 bytes** |
| Slots | local `[ebp-4]`, saved EBP `[ebp]`, return `[ebp+4]` | local `[rbp-8]`, saved RBP `[rbp]`, return `[rbp+8]` |
| Domain limit | 13! > 2³² − 1, so results wrap | 21! > 2⁶⁴ − 1, so results wrap |

The limits come from the modular wraparound you already know: `imul` keeps only the low half and sets CF/OF when significant bits are lost. Our contract documents the limit and does not check it.

#### Step 1: x86-32 routine and driver

```nasm
; fact32.asm  (x86-32 Linux, Intel syntax)
global _start
section .text

fact:
    push ebp                 ; save caller's frame pointer
    mov  ebp, esp            ; this activation's frame base
    sub  esp, 4              ; reserve the local slot [ebp-4]
    mov  [ebp-4], ecx        ; save MY n: private to this activation
    cmp  ecx, 1
    jbe  .base               ; unsigned n <= 1
    dec  ecx                 ; argument for the inner activation: n-1
    call fact                ; CALL pushes the address of the next instruction
    imul eax, [ebp-4]        ; EAX = fact(n-1) * MY n (reloaded from my frame)
    jmp  .done
.base:
    mov  eax, 1
.done:
    mov  ecx, [ebp-4]        ; restore ECX: the contract says "preserved"
    leave                    ; mov esp, ebp / pop ebp
    ret

_start:
    mov  ecx, 5
    call fact
    mov  ebx, eax            ; exit status = low 8 bits of 120
    mov  eax, 1              ; sys_exit (int 0x80 numbering)
    int  0x80
```

**Why each step works.**

- `mov [ebp-4], ecx` gives every activation its own copy of n, in its own frame. This fixes the Entry Prediction bug.
- `call fact` is an ordinary `CALL` whose target label happens to be the routine's own entry. **Recursion needs no special instruction.** What makes it safe is that each `CALL` pushes a fresh return address and each prologue builds a fresh frame.
- The `ECX` restore before `leave` keeps the preservation promise on every path, including the base case.

#### Step 2: Trace `fact(3)` and draw the frames

Let **S** be ESP just before the first `CALL` in `_start`. Stack addresses fall as the stack grows.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 365" role="img" font-family="monospace" font-size="13">  
 <title>Frame stack for fact(3) on x86-32 (svg_diagram)</title>  
 <text x="130" y="18" fill="currentColor">higher addresses ▲</text>  
 <g fill="currentColor" fill-opacity="0.08" stroke="currentColor">  
 <rect x="130" y="30" width="230" height="30" /><rect x="130" y="64" width="230" height="30" /><rect x="130" y="98" width="230" height="30" />  
 <rect x="130" y="132" width="230" height="30" /><rect x="130" y="166" width="230" height="30" /><rect x="130" y="200" width="230" height="30" />  
 <rect x="130" y="234" width="230" height="30" /><rect x="130" y="268" width="230" height="30" /><rect x="130" y="302" width="230" height="30" />  
 </g>  
 <g fill="currentColor" text-anchor="end">  
 <text x="122" y="50">S-4</text><text x="122" y="84">S-8</text><text x="122" y="118">S-12</text>  
 <text x="122" y="152">S-16</text><text x="122" y="186">S-20</text><text x="122" y="220">S-24</text>  
 <text x="122" y="254">S-28</text><text x="122" y="288">S-32</text><text x="122" y="322">S-36</text>  
 </g>  
 <g fill="currentColor">  
 <text x="140" y="50">R0 (return into _start)</text><text x="140" y="84">saved EBP = B0</text><text x="140" y="118">local n = 3</text>  
 <text x="140" y="152">R1 (return into fact)</text><text x="140" y="186">saved EBP = S-8</text><text x="140" y="220">local n = 2</text>  
 <text x="140" y="254">R1 (return into fact)</text><text x="140" y="288">saved EBP = S-20</text><text x="140" y="322">local n = 1</text>  
 </g>  
 <g stroke="currentColor" stroke-width="2">  
 <line x1="372" y1="30" x2="372" y2="128" /><line x1="372" y1="132" x2="372" y2="230" /><line x1="372" y1="234" x2="372" y2="332" />  
 </g>  
 <g fill="currentColor">  
 <text x="384" y="84">A: fact(3), EBP = S-8</text><text x="384" y="186">B: fact(2), EBP = S-20</text><text x="384" y="288">C: fact(1), EBP = S-32</text>  
 </g>  
 <text x="130" y="352" fill="currentColor">▼ lower addresses · deepest ESP = S-36</text>  
</svg>

Read the picture as two chains:

- The **saved-EBP chain** links frames: C's saved EBP points to B's frame base, and B's points to A's.
- The **return-address chain** is R1, R1, R0. The two R1 slots hold the *same value*, the address of the `imul` right after `call fact`, because both calls came from that one instruction. Only R0 points elsewhere.

Depth accounting: 3 activations × 12 bytes = 36 bytes, matching S-36.

| Event | ESP | EBP | ECX | EAX | Audit |
| --- | --- | --- | --- | --- | --- |
| A entered (after CALL) | S-4 | B0 | 3 | — | entry value E_A = S-4 |
| A prologue done | S-12 | S-8 | 3 | — |  |
| B entered | S-16 | S-8 | 2 | — | E_B = S-16 |
| B prologue done | S-24 | S-20 | 2 | — |  |
| C entered | S-28 | S-20 | 1 | — | E_C = S-28 |
| C prologue done, base | S-36 | S-32 | 1 | 1 |  |
| C just before `RET` | S-28 | S-20 | 1 | 1 | **= E_C ✓** |
| B resumes (after RET) | S-24 | S-20 | 1 | 1 | ESP = B's local slot |
| B just before `RET` | S-16 | S-8 | 2 | 2 | **= E_B ✓** |
| A just before `RET` | S-4 | B0 | 3 | 6 | **= E_A ✓** |
| `_start` resumes | S | B0 | 3 | 6 | ECX unchanged ✓ |

#### Step 3: The balance audit

At entry, ESP points *at the return address*. Call that value E. Just before `RET`, ESP must equal E again. `RET` then pops the slot, leaving ESP = E+4 on x86-32 and E+8 on x86-64. Check this at **every** `RET` in the routine, base case included.

#### Step 4: Run it, then compare with your trace

```bash
nasm -f elf32 fact32.asm -o fact32.o
ld -m elf_i386 fact32.o -o fact32
./fact32; echo $?          # hand-trace prediction: 120
objdump -d -M intel fact32 # find the `call` inside fact and the `ret` addresses
```

```bash
gdb -q ./fact32
(gdb) set disassembly-flavor intel
(gdb) break *fact
(gdb) run
(gdb) x/wx $esp            # return-address slot: which instruction does it point to?
(gdb) continue             # each hit is a NEW activation: repeat x/wx $esp
(gdb) stepi 3              # execute the 3 prologue instructions
(gdb) x/3wx $ebp-4         # [local n] [saved EBP] [return address]
(gdb) info registers ecx
```

Predict each value from your table first, then compare. Any mismatch is a bug in your model, not in GDB.

#### Step 5: The x86-64 version

```nasm
; fact64.asm  (x86-64 Linux)
global _start
section .text

fact:
    push rbp
    mov  rbp, rsp
    sub  rsp, 8               ; local slot [rbp-8]
    mov  [rbp-8], rcx
    cmp  rcx, 1
    jbe  .base
    dec  rcx
    call fact
    imul rax, [rbp-8]
    jmp  .done
.base:
    mov  eax, 1               ; 32-bit write zeroes RAX[63:32]
.done:
    mov  rcx, [rbp-8]
    leave
    ret

_start:
    mov  ecx, 5               ; zero-extends into RCX
    call fact
    mov  edi, eax             ; exit status argument
    mov  eax, 60              ; sys_exit (syscall numbering)
    syscall
```

```bash
nasm -f elf64 fact64.asm -o fact64.o && ld fact64.o -o fact64
./fact64; echo $?             # prediction: 120
# in GDB: x/3gx $rbp-8  → [local n] [saved RBP] [return address]
```

**x86-32 vs x86-64 divergences in this routine.**

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Slot width | 4 bytes | 8 bytes (no 32-bit push/pop) |
| Return address | `[ebp+4]` | `[rbp+8]` |
| Frame for `fact` | 12 bytes | 24 bytes |
| Exit | `eax=1`, `int 0x80`, status in `EBX` | `eax=60`, `syscall`, status in `RDI` |
| Base-case constant | `mov eax, 1` | `mov eax, 1` (also clears the upper half) |

> [!note] Windows x64 contrast  
> `PUSH`/`CALL`/`RET`, frames, and the balance audit work identically on Windows. What differs is the *contract* that real Windows code follows, which is richer than our homemade card. The raw `syscall` driver also does not apply, because Windows has no stable public syscall numbers. Real contracts are the next chapter's subject. Here, the contract card is yours.

#### AT&T (GAS) reading lens

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `mov [ebp-4], ecx` | `movl %ecx, -4(%ebp)` |
| `sub esp, 4` | `subl $4, %esp` |
| `cmp ecx, 1` | `cmpl $1, %ecx` (flags from ecx − 1, same as Intel) |
| `imul eax, [ebp-4]` | `imull -4(%ebp), %eax` |
| `mov [rbp-8], rcx` | `movq %rcx, -8(%rbp)` |
| `imul rax, [rbp-8]` | `imulq -8(%rbp), %rax` |
| `mov eax, 1` | `movl $1, %eax` |
| `push rbp` | `pushq %rbp` |

Source comes first, and the suffix (`l`/`q`) carries the width. `leave`, `ret`, and `call fact` look the same in both.

---

### Faded Example

Write `sum_to(n)` = n + (n−1) + … + 1, with `sum_to(0) = 0`, for x86-64. Contract: `RCX` = n (unsigned), `RAX` = result, `RCX` preserved, `RAX` and flags clobbered. Fill in A, B, and C.

```nasm
sum_to:
    push rbp
    mov  rbp, rsp
    sub  rsp, ___A___
    mov  [rbp-8], rcx
    test rcx, rcx
    jz   ___B___
    dec  rcx
    call sum_to
    add  rax, ___C___
    jmp  .done
.base:
    xor  eax, eax
.done:
    mov  rcx, [rbp-8]
    leave
    ret
```

> [!question] Fill in A, B, C, then answer  
> (1) What are A, B, and C? (2) For `mov rcx, 4 / call sum_to`, how many activations exist at the deepest point, how many bytes of stack do they use, and what exit status results if the driver passes `RAX` to `exit`?

> [!check]- Answer & Why  
> **A = 8.** One 8-byte local slot, `[rbp-8]`, must lie *below* RSP so a later `CALL` cannot overwrite it.
>
> **B = `.base`.** `test rcx, rcx` sets ZF when n is 0, and `jz` then takes the base case.
>
> **C = `[rbp-8]`.** After the inner call, `RCX` holds the inner activation's value, so this activation's own n must come from its frame.
>
> (2) The activations are n = 4, 3, 2, 1, 0, which is **5**. Each uses 8 + 8 + 8 = 24 bytes, so the depth is 5 × 24 = **120 bytes**. The result is 4 + 3 + 2 + 1 + 0 = **10**, so the exit status is 10.
>
> Note the off-by-one edge: the zero-case is an *extra* activation, so depth is n + 1, unlike `fact`, where n = 1 already stops. Auditing the base case against the depth formula is the same loop-edge discipline as in ch04.it07.

---

### Boundary Conditions & Failure Modes

| Failure | What happens | Detect it by |
| --- | --- | --- |
| **Wrong condition family** for the base case | `fact(-1)`: `ECX = 0xFFFFFFFF`. `jbe` reads it as about 4 billion, so the base case is never reached. Depth grows 12 bytes per call until the stack is exhausted and the process dies with SIGSEGV (shell status 139). | Choose the family from the data's type. If negative n is legal, use `jle`; if n is unsigned, say so in the contract (spiral to ch04.it03). |
| **No reachable base case** | Same exhaustion. The limit is the stack size from `ulimit -s` (commonly 8192 KiB, which is roughly 700,000 twelve-byte frames; check your VM). | In GDB, `info registers esp` repeatedly: ESP only falls. |
| **Live register shared** | Balanced but wrong (the Entry Prediction). | Predict-run-compare on `fact(3)`. |
| **Frame too small** | If `sub esp, 4` is omitted, `[ebp-4]` sits *below* ESP, so the next `CALL` writes its return address on top of your saved n. Result wrong, stack still balanced. | Check that every `[ebp-k]` you use has k ≤ the `sub` amount. |
| **Extra push, no matching pop** | See below. | The balance audit at each `RET`. |
| **Out-of-domain n** | 13! on x86-32 or 21! on x86-64 wraps mod 2ⁿ; `imul` sets CF/OF, which this routine ignores. | Contract domain line. |

#### Refuting "if the result is correct, the stack must be balanced"

```nasm
fact_leaky:                 ; frameless: saves n with push/pop
    push ecx                ; save n
    cmp  ecx, 1
    jbe  .base
    dec  ecx
    call fact_leaky
    pop  ecx                ; restore n
    imul eax, ecx
    ret
.base:
    mov  eax, 1
    ret                     ; BUG: no pop on this path
```

Hand trace for `ECX = 1` (entry ESP = E, pointing at the return address):

- `push ecx` sets ESP = E-4 and stores the value 1 there.
- At the base `RET`, ESP is E-4, not E, so the audit fails.
- `RET` pops the **1** and loads it into EIP.
- `EAX` already holds the correct answer, but the next fetch is from address 1, which is unmapped, so the program crashes (shell status 139).

The result was right and the stack was not. In GDB, `break` at that `ret` and compare `x/wx $esp` with the saved return address: the slot holds 1, not a code address.

The reverse also happens, silently. A stray `push eax` in `_start` followed by the exit syscall leaves the stack unbalanced with a perfectly correct exit status. Nothing checks, so only the audit exposes it.

One caveat on `leave`: it resets ESP from EBP, so inside a *framed* routine an unmatched push is discarded at the epilogue and the audit still passes (the leak is harmless). The audit's real targets are frameless routines and mismatched `sub`/`add` pairs.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem (unassisted, x86-64)  
> Spec: `fib(n)` with `fib(0)=0`, `fib(1)=1`, and `fib(n) = fib(n-1) + fib(n-2)`.
>
> 1. Write the contract card first (input, output, preserved, clobbered, frame bytes).
> 2. Write the routine. Its two recursive calls mean one result must survive the second call, so decide where it lives.
> 3. Write a driver that exits with `fib(10)`.
> 4. State the maximum stack depth in bytes for `fib(10)`, and say whether it equals the number of `CALL`s executed.

> [!check]- Answer & Why  
> **Contract.** In: `RCX` = n (unsigned, small). Out: `RAX`. Preserved: `RCX`, `RBP`, and everything but `RAX`/flags. Frame: 8 (return) + 8 (saved RBP) + 16 (two locals: n at `[rbp-8]`, fib(n−1) at `[rbp-16]`) = **32 bytes**.
>
> 
>
```nasm
fib:
    push rbp
    mov  rbp, rsp
    sub  rsp, 16
    mov  [rbp-8], rcx        ; my n
    cmp  rcx, 1
    jbe  .base               ; n = 0 or 1: answer is n itself
    dec  rcx
    call fib                 ; RAX = fib(n-1)
    mov  [rbp-16], rax       ; must live in MY frame across the next call
    mov  rcx, [rbp-8]
    sub  rcx, 2
    call fib                 ; RAX = fib(n-2)
    add  rax, [rbp-16]
    jmp  .done
.base:
    mov  rax, rcx
.done:
    mov  rcx, [rbp-8]
    leave
    ret

_start:
    mov  ecx, 10
    call fib
    mov  edi, eax
    mov  eax, 60
    syscall
```
>
> Why the second local exists: `RAX` is clobbered by the second `CALL`, so fib(n−1) must be stored in the frame first. The exit status should be **55**.
>
> **Depth.** The deepest chain is fib(10) → fib(9) → … → fib(1), which is 10 activations, so 10 × 32 = **320 bytes**. Total `CALL`s executed is far larger (177, from C(n) = C(n−1) + C(n−2) + 1), because after each call returns its frame is gone and the space is reused. Depth is bounded by the longest *chain*, not the call count.

> [!question] Transfer (novel case)  
> Port `fib` to x86-32 using `int 0x80`. State (a) the frame size and the local offsets, (b) the maximum depth for `fib(10)`, (c) the lines whose *text* must change, and (d) the one audit comparison you would make in GDB at the base-case `RET`.

> [!check]- Answer & Why  
> (a) 4 (return) + 4 (saved EBP) + 8 (two locals) = **16 bytes**. Locals are n at `[ebp-4]` and fib(n−1) at `[ebp-8]`, with `sub esp, 8`.  
> (b) 10 × 16 = **160 bytes**.  
> (c) Register names (`rbp`→`ebp`, `rcx`→`ecx`, `rax`→`eax`), the slot offsets and `sub` amount, and the driver: `mov ebx, eax / mov eax, 1 / int 0x80`. The logic and labels do not change.  
> (d) Compare `$esp` at the `ret` with `$esp` at the routine's entry hit, which should be equal (`x/wx $esp` must show a code address in both cases). The check is mode-independent. Only the slot width (4 vs 8 bytes) differs.

---

### Retention Anchors

**Decision triggers.**

- About to write a routine: **contract card first** (input, output, preserved, clobbered, frame bytes).
- Routine calls anything, itself included, and needs a value afterwards: **store it in the frame, not a register**.
- Choosing the base-case branch: look at the data's type, then pick `jbe` or `jle`.
- Done writing: audit **every** `RET`.

**Invariants.**

- ESP just before `RET` = ESP at entry; after `RET` it is entry + 4 (x86-32) or entry + 8 (x86-64).
- Depth in bytes = activations × frame size; activations are counted along the longest chain, not by total calls.
- Every `[ebp-k]` or `[rbp-k]` you touch must lie at or above the post-`sub` ESP/RSP.

**Error traps.**

- "Recursion needs a special instruction": it is a plain `CALL` to your own label.
- "Correct answer, so the stack is fine": EAX can be right while `RET` pops garbage.
- "Balanced, so correct": a shared register can still be clobbered.
- Forgetting the register restore on the *base-case* path.

**Next Steps.** The contracts here were ones you invented. The next chapter asks what contract *other people's* compiled routines follow, and how to read it from a short specification. Start with ch06.it01, then re-run this lab's predict-run-compare loop against those contracts.
