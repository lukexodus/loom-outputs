## x86-32 cdecl: Stack Arguments and Caller Cleanup

### Advance Organizer

**Goal.** Given a C prototype such as `int diff(int a, int b)`, write both halves of an x86-32 call in NASM. The caller pushes the arguments, issues `call`, and removes the arguments afterward. The callee reads its arguments from fixed stack offsets, leaves the result in `EAX`, and returns. Then trace every stack slot by hand and check the trace against GDB.

**Refresher from earlier units.**

- *ch06.it01:* a prototype lists the return type, the name, and the ordered parameter types. In the 32-bit data model (ILP32), `int` and pointers are 4 bytes.
- *ch05.it03:* `push ebp` / `mov ebp, esp` makes a frame. The saved `EBP` sits at `[ebp]`, the return address at `[ebp+4]`, and locals at negative offsets.
- *ch05.it05:* a calling contract says which registers a routine may destroy and which it must restore. This unit fixes one concrete, widely used contract for x86-32.

**Convention name.** **cdecl** is the default 32-bit C convention on Linux x86-32. It is a set of agreements between caller and callee, not a hardware feature.

**When this applies.** Use it for routines that your own 32-bit assembly (built with `nasm -f elf32`) calls, or that 32-bit C code calls. It does not apply as written to x86-64. There, `push` and `pop` use 8-byte slots, and both Linux x86-64 and Windows x64 pass the first few arguments differently. Later units cover that. Every example here is x86-32 only.

> [!question] Entry Prediction  
> A learner wants to call `diff(9, 4)`, meaning $9 - 4$. They write the pushes in the order they read the arguments. The callee reads `a` from `[ebp+8]` and `b` from `[ebp+12]`.
>
> 
>
```nasm
_start:
    push 9
    push 4
    call diff
    add  esp, 8
    mov  ebx, eax        ; exit status = low 8 bits of EBX
    mov  eax, 1
    int  0x80

diff:                    ; int diff(int a, int b)
    push ebp
    mov  ebp, esp
    mov  eax, [ebp+8]    ; a
    sub  eax, [ebp+12]   ; a - b
    pop  ebp
    ret
```
>
> (1) What does `echo $?` print after running this? (2) Compared with its value just before the first `push`, where is `ESP` after the `add esp, 8` line?

> [!check]- Answer & Why  
> **(1) 251, not 5.**
>
> - `push` decrements `ESP` and then stores, so the *last* value pushed (`4`) sits at the lowest address, directly above the return address. That slot is `[ebp+8]`.
> - The callee therefore reads `a = 4` and `b = 9`, and computes $4 - 9 = -5$.
> - `EAX = 0xFFFFFFFB`. Only the low byte reaches the exit status: `0xFB = 251`.
>
> The mistake is believing arguments are pushed in source order. Because the stack grows toward lower addresses, pushing `9` first puts it at the *higher* address, so it becomes the second argument.
>
> **(2) Exactly where it started.**
>
> - The two pushes subtract 8 bytes. `call` and `ret` cancel each other. The callee's `push ebp` and `pop ebp` also cancel.
> - `add esp, 8` then undoes the two pushes.
> - Stack balance is the caller's duty to restore.

### Conceptual Why + Worked Example

#### Step 0 — The plan, as a spec-to-slot map

Before writing any instructions, fill in the map from the prototype.

| Item | Decision for `int diff(int a, int b)` | Reason |
| --- | --- | --- |
| Argument slots | `a` and `b` are each one 4-byte slot (ILP32 `int`) | `push` writes 4 bytes in 32-bit mode |
| Push order | `b` first, then `a` (rightmost to leftmost) | Puts `a` at the lowest address, nearest the return address |
| Callee reads | `a` at `[ebp+8]`, `b` at `[ebp+12]` | `[ebp]` = saved EBP, `[ebp+4]` = return address, args start at `+8` |
| Return value | `EAX` | Part of the contract |
| Registers `diff` touches | `EAX` (scratch, allowed) and `EBP` (saved and restored) | Nothing else needs protecting |
| Cleanup | Caller runs `add esp, 8` after the `call` | 2 args × 4 bytes |

#### Step 1 — The program

```nasm
; diff.asm   build: nasm -f elf32 diff.asm -o diff.o && ld -m elf_i386 diff.o -o diff
global _start
section .text

_start:
    push 4              ; b  (rightmost argument goes first)
    push 9              ; a  (leftmost argument goes last, so it ends up on top)
    call diff           ; pushes return address R (address of next instruction)
    add  esp, 8         ; caller removes the two argument slots
    mov  ebx, eax       ; exit status = result
    mov  eax, 1         ; x86-32 Linux exit
    int  0x80

diff:                   ; int diff(int a, int b)
    push ebp            ; save caller's frame pointer
    mov  ebp, esp       ; ebp now names this frame
    mov  eax, [ebp+8]   ; a
    sub  eax, [ebp+12]  ; a - b
    pop  ebp            ; restore caller's frame pointer
    ret                 ; pop R into EIP; does NOT touch the argument slots
```

#### Step 2 — Hand trace

The addresses are *illustrative*. The real stack address differs per run. Let `B` be the caller's `EBP` and `R` the address of the `add esp, 8` instruction.

| # | Instruction | ESP after | EBP after | EAX after | Effect |
| --- | --- | --- | --- | --- | --- |
| 0 | (before first push) | `0xFFFFD000` | `B` | – | – |
| 1 | `push 4` | `0xFFFFCFFC` | `B` | – | `[0xFFFFCFFC] ← 4` |
| 2 | `push 9` | `0xFFFFCFF8` | `B` | – | `[0xFFFFCFF8] ← 9` |
| 3 | `call diff` | `0xFFFFCFF4` | `B` | – | `[0xFFFFCFF4] ← R`, `EIP ← diff` |
| 4 | `push ebp` | `0xFFFFCFF0` | `B` | – | `[0xFFFFCFF0] ← B` |
| 5 | `mov ebp, esp` | `0xFFFFCFF0` | `0xFFFFCFF0` | – | registers only |
| 6 | `mov eax, [ebp+8]` | `0xFFFFCFF0` | `0xFFFFCFF0` | 9 | reads `0xFFFFCFF8` |
| 7 | `sub eax, [ebp+12]` | `0xFFFFCFF0` | `0xFFFFCFF0` | 5 | reads `0xFFFFCFFC`; CF=0 ZF=0 SF=0 OF=0 |
| 8 | `pop ebp` | `0xFFFFCFF4` | `B` | 5 | `EBP` restored |
| 9 | `ret` | `0xFFFFCFF8` | `B` | 5 | `EIP ← R`; `9` and `4` still sit in memory |
| 10 | `add esp, 8` | `0xFFFFD000` | `B` | 5 | `ESP` back to step 0; flags now CF=0 ZF=0 OF=0 and SF=1 (the illustrative address has its top bit set) |

Two details to notice. `ret` pops only the return address, so after step 9 the argument slots are still there. Step 10 is the only instruction that removes them. And `add` rewrites the flags, so any flags the callee left are gone after the cleanup.

#### Step 3 — The same state as a picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" width="100%" role="img" aria-labelledby="stk-t">  
<title id="stk-t">Stack inside diff after the prologue, with ebp-relative offsets (svg_diagram)</title>  
<g font-family="monospace" font-size="13">  
<text x="10" y="22" fill="currentColor">higher addresses</text>  
<text x="10" y="236" fill="currentColor">lower addresses (stack grows this way)</text>  
<text x="10" y="64" fill="currentColor">0xFFFFCFFC</text>  
<rect x="150" y="40" width="220" height="38" fill="none" stroke="currentColor" />  
<text x="165" y="64" fill="currentColor">4 (b)</text>  
<text x="385" y="64" fill="currentColor">[ebp+12] caller pushed 1st</text>  
<text x="10" y="104" fill="currentColor">0xFFFFCFF8</text>  
<rect x="150" y="80" width="220" height="38" fill="none" stroke="currentColor" />  
<text x="165" y="104" fill="currentColor">9 (a)</text>  
<text x="385" y="104" fill="currentColor">[ebp+8] caller pushed 2nd</text>  
<text x="10" y="144" fill="currentColor">0xFFFFCFF4</text>  
<rect x="150" y="120" width="220" height="38" fill="none" stroke="currentColor" />  
<text x="165" y="144" fill="currentColor">R (return address)</text>  
<text x="385" y="144" fill="currentColor">[ebp+4] pushed by CALL</text>  
<text x="10" y="184" fill="currentColor">0xFFFFCFF0</text>  
<rect x="150" y="160" width="220" height="38" fill="none" stroke="currentColor" />  
<text x="165" y="184" fill="currentColor">B (saved EBP)</text>  
<text x="385" y="184" fill="currentColor">[ebp+0] pushed by prologue</text>  
<text x="150" y="216" fill="currentColor">EBP = ESP = 0xFFFFCFF0</text>  
</g>  
</svg>

#### Step 4 — Build, run, and cross-check

```bash
nasm -f elf32 diff.asm -o diff.o
ld -m elf_i386 diff.o -o diff
./diff; echo $?
```

Hand-derived prediction (not tool output): the exit status is `5`.

To compare the stack with GDB:

```bash
gdb -q ./diff
```

```
(gdb) set disassembly-flavor intel
(gdb) break *diff
(gdb) run
(gdb) x/3wx $esp
(gdb) stepi
(gdb) stepi
(gdb) p/x $ebp
(gdb) x/4wx $ebp
```

What to look for, from the trace above:

- At the breakpoint, the three words at `$esp` should be `R`, `9`, `4`, in that order. Cross-check `R` against the address of the instruction after the `call` in `objdump -d -M intel diff`.
- After the two `stepi` commands (`push ebp`, `mov ebp, esp`), `$ebp` should equal `$esp`.
- The four words at `$ebp` should be `B`, `R`, `9`, `4`.

The addresses will differ from the table. The *shape* and the *offsets* must match.

#### Step 5 — Why the contract is shaped this way

- **Right-to-left pushing.** The leftmost argument is pushed last, so it sits at the lowest address, directly above the return address. The first argument is then always at `[ebp+8]`, however many arguments follow it.
- **Caller cleanup.** The return address sits between `ESP` and the argument slots at the moment of `ret`. A callee's `ret` can only pop the return address. The caller is the one that knows how many slots it pushed, so it undoes them with `add esp, 4*n`.
- **Register split.** The callee may freely overwrite `EAX`, `ECX`, and `EDX`. Any other register it uses (`EBX`, `ESI`, `EDI`, and `EBP`) it must restore before returning. A caller that needs a live value across a call keeps it in a preserved register, or saves it first.

| Role | cdecl rule (x86-32) |
| --- | --- |
| Argument staging | Caller pushes, rightmost first, 4 bytes per `int` or pointer |
| Argument access | Callee reads `[ebp+8]`, `[ebp+12]`, `[ebp+16]`, … |
| Cleanup | Caller, with `add esp, 4*n`, right after the `call` |
| Return value | `EAX`; a 64-bit value uses `EDX:EAX` (high half in `EDX`) |
| Callee must preserve | `EBX`, `ESI`, `EDI`, `EBP` (and leave `ESP` balanced) |
| Callee may destroy | `EAX`, `ECX`, `EDX` |

#### Step 6 — Reading it in the other dialect and without a frame pointer

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `push 4` | `pushl $4` |
| `mov eax, [ebp+8]` | `movl 8(%ebp), %eax` |
| `sub eax, [ebp+12]` | `subl 12(%ebp), %eax` |
| `add esp, 8` | `addl $8, %esp` |
| `mov ebx, eax` | `movl %eax, %ebx` |
| `int 0x80` | `int $0x80` |

AT&T flips the operand order, adds `%` and `$`, and spells the size in the suffix `l` (32-bit). The stack contents are identical.

Without a frame pointer, the same routine reads the arguments relative to `ESP`:

```nasm
diff2:                  ; at entry: [esp]=R, [esp+4]=a, [esp+8]=b
    mov eax, [esp+4]
    sub eax, [esp+8]
    ret
```

This works only while `ESP` has not moved. Every `push` inside the callee shifts all the offsets by 4.

### Faded Example

Spec: `int lin(int a, int x, int b)` returns $a \cdot x + b$. Call it as `lin(3, 5, 2)`. The expected result is $3 \cdot 5 + 2 = 17$. Fill every `____`.

```nasm
_start:
    push ____        ; third argument
    push ____        ; second argument
    push ____        ; first argument
    call lin
    add  esp, ____   ; cleanup
    mov  ebx, eax
    mov  eax, 1
    int  0x80

lin:
    push ebp
    mov  ebp, esp
    mov  eax, [ebp+____]      ; a
    imul eax, [ebp+____]      ; a * x
    add  eax, [ebp+____]      ; + b
    pop  ebp
    ret
```

Then answer the stack question. If `ESP = 0xFFFFD000` before the first `push`, what is `ESP` (i) at the first instruction of `lin`, (ii) right after `ret`, and (iii) after the cleanup line?

> [!question] Faded Example — fill in the blanks  
> Complete the caller pushes, the cleanup size, the three offsets, and the three `ESP` values above. Do this before opening the answer.

> [!check]- Answer & Why
>
> 
>
```nasm
push 2           ; b  (third argument, pushed first)
push 5           ; x
push 3           ; a  (first argument, pushed last)
call lin
add  esp, 12     ; 3 slots × 4 bytes
...
mov  eax, [ebp+8]       ; a
imul eax, [ebp+12]      ; a * x
add  eax, [ebp+16]      ; + b
```
>
> **Why.**
>
> - Pushing `2`, `5`, `3` places `2` at `0xFFFFCFFC`, `5` at `0xFFFFCFF8`, and `3` at `0xFFFFCFF4`.
> - After `call` pushes `R` at `0xFFFFCFF0` and the prologue pushes `B` at `0xFFFFCFEC`, `EBP = 0xFFFFCFEC`.
> - So `[ebp+8] = 0xFFFFCFF4 → 3`, `[ebp+12] = 0xFFFFCFF8 → 5`, and `[ebp+16] = 0xFFFFCFFC → 2`. Each later argument sits 4 bytes higher.
>
> **ESP values:** (i) at entry to `lin` it is `0xFFFFCFF0` (3 pushes plus the `call`'s push is 16 bytes). (ii) After `ret` it is `0xFFFFCFF4`, with the three arguments still below. (iii) After `add esp, 12` it is `0xFFFFD000`.
>
> **Result and registers.**
>
> - Exit status is 17. `lin` uses only `EAX`, which is scratch, plus a saved and restored `EBP`, so it needs no extra saves.
> - If you wrote `add esp, 8`, `ESP` ends 4 bytes too low and the stack is unbalanced. In a real function, its own `ret` would then pop the wrong slot.

### Boundary Conditions & Failure Modes

The procedure holds only if both sides keep the contract. Refuting the second misconception first: **the callee does not remove its own arguments in cdecl.** A callee that tried `add esp, 8` before `ret` would skip right past the return address, since that sits on top of the arguments. Cleanup belongs after the `call`, in the caller.

| Failure | What you would see | Cause and fix |
| --- | --- | --- |
| Pushed in source order | Wrong arguments; `diff(9,4)` gives exit status 251 | Push the *rightmost* argument first |
| Caller forgot `add esp, N` | Works in a tiny `_start`; in a real function its `pop ebp` and `ret` take the wrong slot | Always pair each `call` with cleanup of exactly `4*n` bytes |
| Wrong cleanup size | `ESP` drifts by a multiple of 4 each call | Count the slots you pushed, not the instructions |
| Callee used `EBX`, `ESI`, or `EDI` without restoring | The caller's value is silently corrupted after the call | `push` it after the prologue and `pop` it in reverse (LIFO) order before `pop ebp` |
| Caller kept a live value in `EAX`, `ECX`, or `EDX` across a call | Value is overwritten, legally | Keep it in a preserved register or save it around the call |
| Frameless offsets after a `push` | `[esp+4]` is no longer the first argument | Recompute every offset, or use a frame pointer so offsets stay fixed |
| 64-bit result read from `EAX` only | High half lost | A 64-bit value is `EDX:EAX`; the caller must read both |
| Relying on flags across call plus cleanup | Stale or wrong flags | `add esp, N` rewrites `CF`, `ZF`, `SF`, `OF`; test flags before it or recompute them |

**Preserved-register example (hand-traced).** A callee that executes `mov ebx, [ebp+8]` and returns leaves `EBX` holding its first argument. A caller that was keeping a loop counter in `EBX` now has the wrong counter. The fix is `push ebx` after `mov ebp, esp` and `pop ebx` just before `pop ebp`. The frame pointer keeps `[ebp+8]` valid even though `ESP` moved.

**Divergence.** This whole scheme is x86-32. On x86-64, slots are 8 bytes and the first arguments travel differently, with a different rule per platform (Linux versus Windows). A routine written for this unit cannot simply be assembled with `-f elf64`. The conventions for that mode come later in this chapter.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem — Author a 4-argument cdecl routine  
> Spec: `int weigh(int a, int b, int c, int d)` returns $(a - b) + 2\,(c - d)$. Write the caller and the callee in NASM for x86-32. Call `weigh(10, 3, 9, 7)` and return the result as the process exit status.
>
> State: the push order, each argument's `[ebp+k]` offset, the cleanup size, the expected `echo $?` value, and `ESP` at the first instruction of `weigh` (assume `ESP = 0xFFFFD000` before the first push). Use only scratch registers inside `weigh`.

> [!check]- Answer & Why
>
> 
>
```nasm
global _start
section .text
_start:
    push 7            ; d
    push 9            ; c
    push 3            ; b
    push 10           ; a
    call weigh
    add  esp, 16      ; 4 slots × 4 bytes
    mov  ebx, eax
    mov  eax, 1
    int  0x80

weigh:
    push ebp
    mov  ebp, esp
    mov  eax, [ebp+8]       ; a
    sub  eax, [ebp+12]      ; a - b
    mov  ecx, [ebp+16]      ; c
    sub  ecx, [ebp+20]      ; c - d
    lea  eax, [eax+ecx*2]   ; (a-b) + 2*(c-d), no multiply needed
    pop  ebp
    ret
```
>
> **Why each choice.**
>
> - **Push order:** `d, c, b, a`, so `a` is last and lowest.
> - **Offsets:** `a = +8`, `b = +12`, `c = +16`, `d = +20`.
> - **Cleanup:** `add esp, 16`.
> - **Result:** $(10-3) + 2\,(9-7) = 7 + 4 = 11$, so `echo $?` should print 11.
> - **`ESP` at entry:** four pushes take it to `0xFFFFCFF0`, and `call` pushes `R`, giving `0xFFFFCFEC`.
> - **Register use:** `ECX` is scratch under cdecl, so using it needs no save.
>
> Build with `nasm -f elf32`, link with `ld -m elf_i386`, and compare with `x/5wx $esp` at a `break *weigh`. The expected words are `R, 10, 3, 9, 7`.

> [!question] Transfer — Read an unfamiliar callee  
> You are given a caller fragment and a callee whose source you have not seen:
>
> 
>
```nasm
    push 2
    push 9
    call f
    add  esp, 8

f:
    push ebx
    mov  ebx, [esp+8]
    mov  eax, [esp+12]
    sub  eax, ebx
    pop  ebx
    ret
```
>
> (1) Which source-order argument values (first, second) does the caller pass? (2) What does `f` compute in terms of those arguments, and what is left in `EAX`? (3) If the caller then does `mov ebx, eax` and exits, what is `echo $?`? (4) Does `f` obey the cdecl register contract?

> [!check]- Answer & Why  
> **(1)** The first argument is `9` (pushed last) and the second is `2`.
>
> **(2)** At entry, `[esp]=R`, `[esp+4]=9`, `[esp+8]=2`. The `push ebx` shifts everything by 4, so `[esp+8]` is now the **first** argument (`9`) and `[esp+12]` is the second (`2`).
>
> - `EBX = 9`, `EAX = 2`, `EAX = 2 - 9 = -7`, which is `0xFFFFFFF9`.
> - So `f(a, b)` returns $b - a$.
>
> **(3)** The low byte of `0xFFFFFFF9` is `0xF9 = 249`.
>
> **(4)** Yes. `f` uses `EBX`, which must be preserved, but it saves it with `push` and restores it with `pop` in matching order. `EAX` is the return register. It leaves `ESP` balanced, uses plain `ret`, and leaves the argument slots for the caller to remove.
>
> The trap is to read `[esp+8]` as the second argument. The offsets in a frameless callee are valid only until the first `push`.

### Retention Anchors

**Decision triggers**

- Writing a call? Push **rightmost first**, then `call`, then `add esp, 4*n`.
- Writing a callee? Arguments are at `[ebp+8]`, `[ebp+12]`, `[ebp+16]`, … after the frame is built.
- Using `EBX`, `ESI`, or `EDI`? Save it and restore it in reverse (LIFO) order. `EAX`, `ECX`, and `EDX` are free.
- Returning a value? `EAX`, or `EDX:EAX` for 64 bits.

**Invariants to audit**

- `ESP` just before `ret` equals `ESP` at routine entry.
- `ESP` after the caller's cleanup equals `ESP` before the first argument `push`.
- Cleanup bytes equal $4 \times$ the number of pushed arguments.
- In the callee's frame, the first-argument slot is 8 bytes above `EBP`.

**Common error traps**

- "First argument pushed first." The stack grows toward lower addresses, so the *first* push becomes the *last* argument.
- "The callee cleans up its arguments." Under cdecl it does not. The `ret` pops only the return address.
- "Offsets never change." `[esp+k]` offsets shift with every `push` inside the callee.
- "`add esp, N` is free." It rewrites the flags.
- "This works in 64-bit mode." `push` uses 8-byte slots there, and arguments travel differently.

**Spiral links.** The frame layout comes from ch05.it03 (saved `EBP` at `[ebp]`, return address at `[ebp+4]`). The preserved-versus-scratch split is the concrete form of the contracts in ch05.it05. The next unit (ch06.it03) looks at other x86-32 conventions, which answer the questions "who removes the arguments?" and "where do the first arguments go?" differently.
