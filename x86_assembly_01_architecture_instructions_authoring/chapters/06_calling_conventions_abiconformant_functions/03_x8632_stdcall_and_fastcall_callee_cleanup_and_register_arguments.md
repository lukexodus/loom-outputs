## x86-32 stdcall and fastcall: Callee Cleanup and Register Arguments

### Advance Organizer

**Where you are.** Chapter 6 covers calling conventions: the agreements that let separately written routines call each other. In the last unit (ch06.it02) you learned **cdecl**. Under cdecl the caller pushes arguments right-to-left, `CALL`s, and then removes them itself with `add esp, N`. The **callee** (the function being called) reads them at `[ebp+8]`, `[ebp+12]`, and so on, returns in EAX, and preserves EBX, ESI, EDI, and EBP.

**The question this unit answers.** cdecl is one possible contract. Two other x86-32 conventions change exactly two terms of it:

| Term of the contract | cdecl | stdcall | fastcall (Microsoft/GCC form) |
| --- | --- | --- | --- |
| Where the arguments go | all on the stack, pushed right-to-left | all on the stack, pushed right-to-left | 1st arg in **ECX**, 2nd in **EDX**, rest on the stack right-to-left |
| Who removes the stack arguments | **caller**: `add esp, N` | **callee**: `ret N` | **callee**: `ret N` (stack args only) |
| Return value | EAX (EDX:EAX for 64-bit) | same | same |
| Preserved registers | EBX, ESI, EDI, EBP | same | same |

**Why you need this.** Win32 API functions use stdcall. In disassembly, a function's convention is never written down, so you have to read it from the evidence. If you mix up two conventions, ESP ends up in the wrong place, and as you saw in ch05, a misplaced ESP eventually makes `RET` jump to a bad address.

**Spiral link (ch05.it02).** `CALL` pushes the address of the next instruction, and `RET` pops it into EIP. This unit adds one new detail: `RET` can take a number.

---

> [!question] Entry Prediction  
> A callee is about to execute its final instruction, `ret 8`. At that moment, ESP = `0xFFFFCFF0`, and the 4-byte slot at `[esp]` holds the return address.
>
> 1. What is ESP after `ret 8` finishes?
> 2. Will the caller need an `add esp, ...` after its `CALL`?
>
> Commit to both answers before you open the check.

> [!check]- Answer & Why
>
> 1. **ESP = `0xFFFFCFFC`.** `ret 8` does two things in order. First it pops the 4-byte return address into EIP, which moves ESP from `CFF0` to `CFF4`. Then it adds the immediate 8 to ESP, which moves it from `CFF4` to `CFFC`. The total change is $4 + 8 = 12$ bytes. The 8 counts **bytes**, which here is two 4-byte argument slots. It does not mean eight slots.
> 2. **No.** The callee already removed the 8 bytes of arguments. If the caller also ran `add esp, 8`, the arguments would be removed twice and ESP would end up 8 bytes too high. You will trace this bug later in the unit.

---

### Concrete-to-Abstract Model

#### Step 1 — Concrete: one computation, three contracts

We use one non-commutative function throughout, so that argument order matters:

$$
\text{diff3}(a, b, c) = a - b - c, \qquad \text{diff3}(50, 7, 3) = 40
$$

Because $a - b - c \neq c - b - a$, any mix-up in argument order produces a visibly wrong answer.

The lab program below implements diff3 three times, once per convention. It calls all three, checks that they agree, and checks that ESP is back to its starting value. It is a pure NASM `_start` program with no C library involved.

```nasm
; conv3.asm — one computation under cdecl, stdcall, and fastcall (x86-32)
; build: nasm -f elf32 -g -F dwarf conv3.asm -o conv3.o
;        ld -m elf_i386 conv3.o -o conv3
; run:   ./conv3 ; echo $?     ; expect 40 (1 = results disagree, 2 = stack imbalance)

section .text
global _start

_start:
    mov  edi, esp            ; remember entry ESP for the final balance audit

    ; ---- cdecl: caller pushes, caller cleans ----
    push dword 3             ; c  (rightmost pushed first)
    push dword 7             ; b
    push dword 50            ; a  (leftmost ends up nearest the return address)
    call diff3_cdecl
    add  esp, 12             ; CALLER removes 3 slots = 12 bytes
    mov  esi, eax            ; reference answer (ESI is preserved by all three callees)

    ; ---- stdcall: caller pushes, callee cleans ----
    push dword 3
    push dword 7
    push dword 50
    call diff3_std           ; comes back with the 12 bytes already gone
                             ; NO add esp here
    cmp  eax, esi
    jne  bad_result

    ; ---- fastcall: a -> ECX, b -> EDX, c -> stack; callee cleans the stack part ----
    push dword 3             ; only the THIRD argument goes on the stack
    mov  edx, 7              ; 2nd argument
    mov  ecx, 50             ; 1st argument
    call diff3_fast          ; comes back with 4 bytes already gone
    cmp  eax, esi
    jne  bad_result

    cmp  esp, edi            ; stack-balance audit
    jne  bad_stack
    mov  ebx, eax            ; exit status = 40
    mov  eax, 1              ; sys_exit
    int  0x80
bad_result:
    mov  ebx, 1
    mov  eax, 1
    int  0x80
bad_stack:
    mov  ebx, 2
    mov  eax, 1
    int  0x80

; int diff3(int a, int b, int c) -- cdecl
diff3_cdecl:
    push ebp
    mov  ebp, esp
    mov  eax, [ebp+8]        ; a
    sub  eax, [ebp+12]       ; a - b
    sub  eax, [ebp+16]       ; a - b - c
    leave
    ret                      ; plain RET: arguments stay for the caller to remove

; int __stdcall diff3(int a, int b, int c)
diff3_std:
    push ebp
    mov  ebp, esp
    mov  eax, [ebp+8]        ; identical body: same stack layout as cdecl
    sub  eax, [ebp+12]
    sub  eax, [ebp+16]
    leave
    ret  12                  ; pop return address, THEN add 12 bytes to ESP

; int __fastcall diff3(int a, int b, int c)
diff3_fast:
    mov  eax, ecx            ; a arrived in ECX (read before any write: register argument)
    sub  eax, edx            ; b arrived in EDX
    sub  eax, [esp+4]        ; c is the first STACK argument, just above the return address
    ret  4                   ; clean only the 4 bytes of stack arguments
```

Note that `diff3_cdecl` and `diff3_std` have identical bodies. Moving from cdecl to stdcall changes only the last instruction.

#### Step 2 — Representational: the stdcall stack, slot by slot

The addresses below are illustrative. Your VM will show different ones, but the differences between them will be the same. Start of the stdcall section: ESP = `0xFFFFD000`.

| After instruction | ESP | New slot written | Notes |
| --- | --- | --- | --- |
| `push dword 3` | `…CFFC` | `[CFFC] = 3` | c |
| `push dword 7` | `…CFF8` | `[CFF8] = 7` | b |
| `push dword 50` | `…CFF4` | `[CFF4] = 50` | a |
| `call diff3_std` | `…CFF0` | `[CFF0] = return addr` | EIP jumps to callee |
| `push ebp` | `…CFEC` | `[CFEC] = caller's EBP` |  |
| `mov ebp, esp` | `…CFEC` | — | EBP = `CFEC`, so `[ebp+8]` = `CFF4` = a ✔ |
| body | `…CFEC` | — | EAX = 50 − 7 − 3 = 40 |
| `leave` | `…CFF0` | — | ESP = EBP, then pop EBP |
| `ret 12` (pop part) | `…CFF4` | — | EIP = return addr |
| `ret 12` (add part) | `…D000` | — | **balanced**: same ESP as before the pushes |

For comparison, cdecl reaches `…CFF4` after its plain `ret`, and the caller's `add esp, 12` then brings it to `…D000`. **Both conventions perform the same arithmetic on ESP. They differ only in which side of the `CALL` executes the final `+12`.**

#### Step 3 — The fastcall stack is smaller

Start of the fastcall section: ESP = `0xFFFFD000`.

| After | ESP | ECX | EDX | Stack |
| --- | --- | --- | --- | --- |
| `push dword 3` | `…CFFC` | ? | ? | `[CFFC] = 3` |
| `mov edx, 7` / `mov ecx, 50` | `…CFFC` | 50 | 7 | — |
| `call diff3_fast` | `…CFF8` | 50 | 7 | `[CFF8] = return addr` |
| body | `…CFF8` | 50 | 7 | `[esp+4]` = `[CFFC]` = 3 |
| `ret 4` | `…D000` | 50 | 7 | pop 4 bytes, then add 4 |

#### Step 4 — Abstract: the invariant

All three conventions satisfy the same balance equation. Let $N$ be the number of bytes of arguments pushed onto the stack:

$$
\text{ESP}_{\text{after cleanup}} = \text{ESP}_{\text{before pushes}}
$$

What varies is who supplies the $+N$:

- **cdecl:** callee `ret` adds 4; caller `add esp, N` adds $N$.
- **stdcall / fastcall:** callee `ret N` adds $4 + N$; the caller adds nothing.
- **fastcall** has a smaller $N$ because the first two arguments never touch the stack. With 3 int arguments, $N = 4$, not 12.

**Encoding fact.** Plain `ret` is the single byte `C3`. `ret N` is `C2` followed by a 16-bit little-endian byte count, so `ret 12` encodes as `C2 0C 00`. A 16-bit count is enough because a callee never needs to remove more than 65535 bytes of arguments.

**AT&T lens.** Intel `ret 12` is written `ret $12` in GAS (objdump AT&T shows `ret $0xc`). Intel `add esp, 12` is `add $0xc,%esp`. Intel `mov ecx, 50` is `mov $0x32,%ecx` (`movl` with explicit suffix). As usual, the source comes first and immediates get a `$`.

---

#### Decorated names (Windows toolchains)

A **decorated name** is the symbol name a compiler emits after adding convention information to the plain C name. Microsoft's 32-bit toolchain uses this scheme, where `@N` gives the total argument bytes in decimal:

| Convention | C prototype | Decorated symbol |
| --- | --- | --- |
| cdecl | `int diff3(int,int,int)` | `_diff3` |
| stdcall | `int __stdcall diff3(int,int,int)` | `_diff3@12` |
| fastcall | `int __fastcall diff3(int,int,int)` | `@diff3@12` (counts all arguments, register ones included) |

For example, the Win32 API is stdcall (the `WINAPI` macro expands to `__stdcall`), so kernel32's `ExitProcess(UINT)` shows up in import libraries as `_ExitProcess@4`. The decoration is a safety feature. If two files disagree about a function's convention or argument size, the decorated names don't match, so the mistake surfaces as a **link error** instead of a stack corruption at run time.

**Linux ELF contrast.** Linux ELF toolchains do not decorate names. GCC still accepts `__attribute__((stdcall))` and `__attribute__((fastcall))` for i386 targets, but the symbol stays `diff3`, so a convention mismatch links cleanly and fails at run time. For the same reason, the lab uses plain labels and avoids `@` in ELF symbol names, since GNU tools give `@` special meaning for symbol versioning.

**Scope note.** The name "fastcall" has never been standardized across vendors. This unit uses the **Microsoft/GCC** form (ECX, EDX, callee cleanup). Some older compilers used other register sets, and the Linux kernel on i386 uses its own register-argument scheme (GCC's `regparm(3)`: EAX, EDX, ECX). When you meet "fastcall" in an unfamiliar binary, confirm it with the evidence test below instead of assuming. On x86-64, this whole menu of named conventions is replaced by register-first conventions, which start in the next unit.

---

#### Reading the convention from `objdump -d`

```mermaid
flowchart TD
    A["Disassemble caller and callee:<br/>objdump -d -M intel prog"] --> B{"Callee's final instruction?"}
    B -->|"ret  (byte C3)"| C{"Caller runs add esp, N<br/>right after the CALL?"}
    B -->|"ret N  (bytes C2 xx xx)"| D{"Callee reads ECX/EDX<br/>before writing them?<br/>Caller loads ECX/EDX just before CALL?"}
    C -->|yes| E["cdecl: N bytes of stack args"]
    C -->|"no add, no pushes"| F["Zero stack arguments:<br/>cdecl, stdcall, or fastcall with at most 2 args<br/>(ambiguous: check for ECX/EDX reads)"]
    D -->|no| G["stdcall: N bytes = all args"]
    D -->|yes| H["fastcall: 2 register args +<br/>N bytes of stack args"]
```

**Why the ECX/EDX test works.** Under cdecl and stdcall, ECX and EDX are scratch registers, so whatever they hold when the function is entered is leftover garbage from the caller. A correct function in those conventions never reads them before writing them. If a function reads ECX or EDX before writing it, that register must be carrying an input.

**Two boundary cases.**

- **A fastcall function with at most 2 arguments** has nothing on the stack to clean, so it ends with plain `ret`, exactly like cdecl. Here the register reads are the only evidence.
- **MSVC C++ member functions** use a variant called thiscall, which puts the object pointer (`this`) in ECX alone and cleans with `ret N`. If ECX is read but EDX is not, consider this possibility.

**Compiler caveat.** Compilers do not always emit cdecl cleanup as a neat `add esp, N` after each call. They may merge the cleanup for several calls into one adjustment, or reserve outgoing-argument space once in the prologue and store arguments with `mov [esp+k], …` instead of `push`. When this happens, decide by the callee's `ret` form and by tracking ESP across the call.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: verify the trace in GDB

Run the lab under GDB and compare what you see with the stdcall table in Step 2:

```bash
nasm -f elf32 -g -F dwarf conv3.asm -o conv3.o
ld -m elf_i386 conv3.o -o conv3
./conv3 ; echo $?                       # predict 40 first
objdump -d -M intel conv3 | less        # find the three RET forms
gdb -q ./conv3
```

```gdb
set disassembly-flavor intel
break diff3_std
run
x/4wx $esp          # return address, then 50, 7, 3 (lowest address first)
disassemble         # locate the address of `ret 0xc`
break *<address of ret 0xc>
continue
p/x $esp            # write this value down: call it R
stepi
p/x $esp            # predict R + 0x10 (4 for the return address + 12 for the args)
x/i $pc             # next instruction is cmp eax, esi -- no add esp
```

What to confirm, step by step:

1. `x/4wx $esp` at entry shows the return address, then **50, 7, 3**. The leftmost argument sits at the lowest address because it was pushed last. This is the same layout as cdecl.
2. In `objdump`, `diff3_cdecl` ends with `c3 ret`, `diff3_std` ends with `c2 0c 00 ret 0xc`, and `diff3_fast` ends with `c2 04 00 ret 0x4`.
3. After `stepi` on `ret 0xc`, ESP has risen by `0x10`. This is $4 + 12$ bytes, not $4 + 12 \times 4$.
4. To check fastcall, `break diff3_fast`, then `continue`, then `info registers ecx edx` (expect 50 and 7), then `x/2wx $esp` (return address, then 3).

**Causal rationale.** The callee can safely use `ret 12` only because it knows its own argument count at assembly time. The number is fixed into the instruction bytes. This is why stdcall suits functions like the Win32 API, where every call passes the same arguments, and why the decoration `@12` can record the size in the symbol name.

---

#### Faded example 1: finish the stdcall callee and its call site

```nasm
; int __stdcall scale_add(int x, int k, int b)   ; returns x*k + b
scale_add:
    push ebp
    mov  ebp, esp
    mov  eax, [ebp+8]        ; x
    imul eax, [ebp+____]     ; (A) k
    add  eax, [ebp+____]     ; (B) b
    leave
    ________                 ; (C)

; caller computes scale_add(6, 5, 2)
    push dword ____          ; (D)
    push dword ____          ; (E)
    push dword ____          ; (F)
    call scale_add
    ________                 ; (G) what, if anything, goes here?
```

> [!question] Fill (A)–(G). Then state ESP after (C) relative to ESP just before (D).

> [!check]- Answer & Why
>
> - **(A) `12`, (B) `16`.** The layout is identical to cdecl. `[ebp+4]` holds the return address and `[ebp+8]` holds the first argument, so the 2nd and 3rd arguments follow at +12 and +16.
> - **(C) `ret 12`.** Three 4-byte arguments make 12 bytes, and the callee removes them.
> - **(D) `2`, (E) `5`, (F) `6`.** Arguments are pushed right-to-left so that `x` ends up at the lowest address, `[ebp+8]`.
> - **(G) Nothing.** Adding `add esp, 12` would remove the arguments a second time.
> - **ESP after (C) equals ESP before (D).** The returned value is $6 \times 5 + 2 = 32$.

#### Faded example 2: classify from evidence alone

Read each fragment (Intel syntax, addresses omitted) and decide which convention it uses:

```nasm
; Fragment P                     ; Fragment Q                    ; Fragment R
push dword [ebp-8]               push dword [ebp-8]              mov  edx, [ebp-8]
push dword [ebp-4]               push dword [ebp-4]              mov  ecx, [ebp-4]
call p_fn                        call q_fn                       call r_fn
add  esp, 8                      mov  [ebp-12], eax              mov  [ebp-12], eax
; p_fn ends: ret                 ; q_fn ends: ret 0x8            ; r_fn starts: lea eax,[ecx+edx]
                                                                 ; r_fn ends: ret
```

> [!question] Name each convention and the argument count. Which fragment is the ambiguous kind, and what resolves it?

> [!check]- Answer & Why
>
> - **P is cdecl with 2 arguments.** The callee ends with plain `ret`, and the caller runs `add esp, 8` immediately after the call.
> - **Q is stdcall with 2 arguments.** The callee uses `ret 0x8`, the caller does no cleanup, and the callee does not read ECX/EDX before writing them.
> - **R is fastcall with 2 arguments.** This is the ambiguous kind, because it ends with plain `ret` just as cdecl would. With only two arguments, both travel in registers and nothing is left on the stack to clean. The evidence that resolves it: the caller loads ECX and EDX right before the `CALL`, and the callee's first instruction **reads** both of them. Under cdecl those values would be garbage.

---

#### Misconception repair

**Misconception 1: "`ret 8` pops eight stack slots."**

*Refuting trace.* Suppose ESP = `0x1000` before `ret 8`. If the claim were true, ESP would rise by $8 \times 4 = 32$ bytes plus the return address, ending at `0x1024`. In reality:

| Micro-step | ESP |
| --- | --- |
| pop return address into EIP | `0x1004` |
| add the immediate 8 | `0x100C` |

The operand of `RET` is a **byte count**, just like the `N` in cdecl's `add esp, N`. It has to be bytes, because the same encoding works no matter what sizes the arguments are. You can confirm this in GDB: run `p/x $esp`, then `stepi` over `ret 0xc`, then `p/x $esp`. The difference is `0x10`, not `0x34`.

**Misconception 2: "fastcall passes all the arguments in registers."**

*Refuting trace.* In `diff3_fast`, the third argument is read from `[esp+4]` and the function ends with `ret 4`. If all arguments were in registers, there would be no stack slot to read and nothing for `ret 4` to clean. Only the **first two 32-bit-or-smaller arguments** use ECX and EDX. Everything after them is pushed right-to-left exactly as in stdcall, and the callee cleans only those stack bytes. In the decorated name `@diff3@12`, the 12 counts all arguments, register ones included, so it is **not** the `ret` operand. The `ret` operand is 4. Confusing the two is a common slip in hand-written stubs.

**Mismatch trace (why the convention must match on both sides).** Suppose a caller treats the stdcall `diff3_std` as cdecl and adds `add esp, 12` after the call. Then ESP ends 12 bytes higher than it was before the pushes. In the lab, the final `cmp esp, edi` catches this and exits with status 2. In a real routine, a later `pop` reads the wrong slot, and the routine's own `ret` jumps to whatever value sits 12 bytes above the real return address.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In two or three sentences, explain why a stdcall callee can encode its own cleanup in `ret N`, while a cdecl callee leaves cleanup to the caller. Both conventions push arguments the same way.

> [!check]- Answer & Why  
> A stdcall callee is written for one fixed argument list, so the byte count $N$ is known when the code is assembled and can be baked into the `C2 xx xx` encoding. A cdecl callee returns with plain `ret`, which removes only the return address, so the caller, which pushed the arguments and therefore knows how many bytes it pushed, removes them. Either way, ESP returns to its pre-push value. Only the instruction that performs the final adjustment, and the side of the `CALL` it sits on, is different.

> [!question] Novel application — produce code  
> Specification: `int sum4(int a, int b, int c, int d)` returns `a + b + c + d`.
>
> 1. Write the **stdcall** callee using an EBP frame, and the call site for `sum4(1, 2, 3, 4)`.
> 2. Write the **fastcall** callee without a frame pointer, and the call site for the same call.
> 3. For each version, give the `RET` operand, the Microsoft decorated name, and how far ESP moves during the `RET`.

> [!check]- Answer & Why
>
> 
>
```nasm
; ---- stdcall ----
sum4_std:
    push ebp
    mov  ebp, esp
    mov  eax, [ebp+8]     ; a
    add  eax, [ebp+12]    ; b
    add  eax, [ebp+16]    ; c
    add  eax, [ebp+20]    ; d
    leave
    ret  16               ; 4 args x 4 bytes
; call site
    push dword 4
    push dword 3
    push dword 2
    push dword 1
    call sum4_std         ; no add esp afterwards

; ---- fastcall ----
sum4_fast:
    lea  eax, [ecx+edx]   ; a + b, both arrived in registers (read before write)
    add  eax, [esp+4]     ; c = first stack argument
    add  eax, [esp+8]     ; d
    ret  8                ; only c and d were on the stack
; call site
    push dword 4          ; d  (right-to-left among the STACK arguments)
    push dword 3          ; c
    mov  edx, 2           ; b
    mov  ecx, 1           ; a
    call sum4_fast
```
>
> - **stdcall:** `ret 16`, decorated `_sum4@16`. ESP rises by $4 + 16 = 20$ bytes during the `RET`.
> - **fastcall:** `ret 8`, decorated `@sum4@16`. The decoration counts all 16 bytes of arguments, even though only 8 were on the stack. ESP rises by $4 + 8 = 12$ bytes.
> - Both return 10. The `LEA` in the fastcall version reuses the ch04 technique of using an address formula for arithmetic. Here it adds the two register arguments without overwriting either one.

> [!question] Transfer — diagnose a bug  
> A program calls a fastcall `diff3_fast(50, 7, 3)`, but the caller was written as if the function were stdcall: it pushes 3, 7, 50, sets neither ECX nor EDX, and calls. Predict (a) the value of EAX and (b) whether ESP is balanced after the return. Assume ECX = 0 and EDX = 0 at the time of the call.

> [!check]- Answer & Why  
> (a) The callee computes `ECX − EDX − [esp+4]`. Here `[esp+4]` is the slot just above the return address, which holds **50**, the last value pushed. So EAX = $0 - 0 - 50 = -50$, which is `0xFFFFFFCE`. The argument order and the argument locations are both wrong.
>
> (b) **No.** The caller pushed 12 bytes, but `ret 4` removes only 4 of them. ESP ends **8 bytes lower** than it was before the pushes. The stale 7 and 3 are still on the stack, and the next `pop` or `ret` in this routine reads them as if they were saved values or a return address. On Windows, decoration turns this mismatch into a link error. On Linux ELF, nothing catches it until run time, which is why you audit stack balance.

---

### Retention Anchors

**Core primitives**

- `ret N` (`C2 iw`) pops the return address, **then** adds $N$ **bytes** to ESP. Plain `ret` is `C3`.
- **stdcall:** stack arguments pushed right-to-left and read at `[ebp+8]…` exactly as in cdecl; the callee cleans with `ret N`; Win32 API style; Microsoft name `_f@N`.
- **fastcall (Microsoft/GCC):** argument 1 in ECX, argument 2 in EDX, arguments 3 and up on the stack right-to-left; the callee cleans only the stack part; Microsoft name `@f@N`, where N counts all arguments.
- All three conventions share the EAX return register and the preserved set EBX, ESI, EDI, EBP. ECX and EDX are scratch, which is why fastcall can use them as argument registers.

**Causal edges**

- Callee knows its argument byte count → it can encode `ret N` → the caller issues no `add esp`.
- Callee reads ECX/EDX before writing them → they are inputs → fastcall (or thiscall if only ECX is read).
- Caller and callee disagree about the convention → ESP is off by the difference in cleanup → a later `pop` or `ret` reads the wrong slot.

**Boundary conditions**

- A fastcall function with at most 2 arguments, or any function with 0 arguments, ends with plain `ret`, so the `ret` form alone cannot identify the convention. Use register reads.
- Compilers may merge cdecl cleanups or use `mov [esp+k]` instead of `push`. Track ESP rather than pattern-matching one instruction.
- Linux ELF does not decorate names, so convention mismatches link silently. Windows toolchains turn them into link errors.
- "fastcall" means different register sets in different toolchains. Always verify with the evidence test.
- Next unit: x86-64 replaces the cdecl/stdcall/fastcall menu with register-first conventions. The habit of asking where each argument goes and who cleans up carries over unchanged.
