## Chapter 6 Synthesis: Calling Conventions & ABI-Conformant Functions

A prototype tells you *what* and *how big*. A calling convention tells you *where*. Every other idea in the chapter is a consequence of those two facts: who cleans the stack, which registers survive a call, how the stack is aligned, and how to audit a routine you wrote yourself.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  P["C prototype: return type, name, typed parameters"] --> SZ["Type sizes: ILP32 / LP64 / LLP64"]
  P --> WH["Calling convention decides WHERE values live"]
  SZ --> NARROW["Narrow args need extension: movsxd, mov r32 r32, movzx"]
  SZ --> LONGX["long is 4 on Windows, 8 on Linux x86-64"]
  WH --> C32["x86-32 cdecl: push right to left, caller add esp"]
  WH --> STD["stdcall: callee ret N"]
  WH --> FAST["fastcall: ECX and EDX, rest on stack, callee cleans stack part"]
  WH --> SYSV["System V AMD64: RDI RSI RDX RCX R8 R9"]
  WH --> WIN["Windows x64: RCX RDX R8 R9 plus 32-byte shadow space"]
  C32 --> BAL["Stack balance: ESP at ret equals ESP at entry"]
  STD --> BAL
  FAST --> BAL
  C32 --> MISM["Convention mismatch: ESP drifts, later pop or ret reads wrong slot"]
  STD --> MISM
  SYSV --> PRES["Preserved set: RBX RBP R12-R15"]
  WIN --> PRES2["Preserved set adds RDI RSI XMM6-XMM15"]
  SYSV --> ALIGN["Alignment: RSP 8 mod 16 at entry, 0 mod 16 at call"]
  WIN --> ALIGN
  SYSV --> RZ["Red zone: 128 bytes below RSP, leaf functions only"]
  WIN --> NORZ["No red zone: use home slots or sub rsp"]
  ALIGN --> LIBC["Calling libc: gcc link, wrt ..plt, xor eax eax for variadic"]
  PRES --> LIBC
  LONGX --> PORT["Porting between ABIs is not just renaming registers"]
  PRES2 --> PORT
  BAL --> LAB["Lab audit: entry vs ret invariants, second caller, GDB checks"]
  PRES --> LAB
  ALIGN --> LAB
  LIBC --> LAB
  PORT --> LAB
```

### Side-by-Side Discrimination Table

| Convention | Where arguments live | Who removes stack arguments | Scratch / preserved | How to recognise it | Failure mode when confused |
| --- | --- | --- | --- | --- | --- |
| **x86-32 cdecl** | Stack, pushed right to left; first argument at `[ebp+8]` | **Caller:** `add esp, 4*n` after `call` | Scratch: EAX, ECX, EDX. Preserved: EBX, ESI, EDI, EBP | Plain `ret`; caller has `add esp` | Callee cleans too, so ESP ends too high; or nobody cleans, so ESP ends too low |
| **x86-32 stdcall** | Same stack layout as cdecl | **Callee:** `ret N` (N in bytes) | Same as cdecl | `ret N`; name `_f@N` | A cdecl-style caller adds `add esp, N` on top of `ret N`, so ESP ends N bytes too high |
| **x86-32 fastcall** | Arg 1 in ECX, arg 2 in EDX, the rest on the stack right to left | Callee, but only for the stack part | Same as cdecl; ECX and EDX are inputs | Callee reads ECX/EDX before writing them; name `@f@N` | Caller pushes all arguments; callee reads stale ECX/EDX. With 2 or fewer arguments, plain `ret` hides the convention |
| **System V AMD64** | RDI, RSI, RDX, RCX, R8, R9, then 8-byte stack slots starting at `[rsp+8]` at entry | Caller | Preserved: RBX, RBP, R12-R15. Everything else is scratch | `xor eax, eax` before variadic calls; red zone allowed in leaf functions | Treating RSI/RDI as preserved; using the red zone in a non-leaf function; misaligned `call` |
| **Windows x64** | RCX, RDX, R8, R9, then stack; arg 5 at `[rsp+40]` at entry | Caller | Preserved adds RDI, RSI, XMM6-XMM15. Scratch: RAX, RCX, RDX, R8-R11 | Caller does `sub rsp, 32` (or more) before `call`; `long` is 4 bytes | No shadow space, so the callee's spill corrupts the caller's frame; `rep movsb` without saving RDI/RSI |

**Confusable pairs at a glance**

| Pair | Pick A when… | Pick B when… | Typical failure |
| --- | --- | --- | --- |
| Alignment at **entry** vs at **call** | A: you are reasoning about the first instruction of your function (RSP ≡ 8 mod 16) | B: you are about to `call` something (RSP ≡ 0 mod 16) | Assuming RSP is aligned at entry, so one `push` too few or too many |
| **Red zone** vs **shadow space** | A: Linux leaf function with at most 128 bytes of temporaries | B: Windows x64 caller, 32 bytes always allocated before a `call` | Using `[rsp-8]` in a function that later makes a call, or on Windows |
| **Scratch** vs **preserved** | A: the value need not survive any `call` you make | B: the value must survive a `call`, or the register is in the preserved set and you touch it | Not saving ESI/EDI/RBX because "the caller doesn't use it" |
| **Signed** vs **unsigned** condition | A: `jg/jl/cmovg` for signed data | B: `ja/jb/cmova` for unsigned data | Same `cmp`, wrong `jcc`, wrong result for values with the top bit set |
| C `long` vs GAS `.long` | A: C `long` is 4 or 8 depending on the OS | B: `.long` is always 4 bytes | Porting a `long` routine between Linux and Windows by renaming registers only |

### Interleaved Practice Set

> [!question] Problem 1: One function, three ABIs  
> The C function `long add_scaled(long a, long b)` returns `a + 2*b`. Write the body (no frame, no calls) for **(a)** x86-32 cdecl, **(b)** Linux x86-64 System V, and **(c)** Windows x64. State which registers or slots hold `a` and `b` in each, and which return register is used.

> [!check]- Answer & Why
>
> 
>
```nasm
; (a) x86-32 cdecl, ILP32: long is 4 bytes, args on the stack
add_scaled:
    mov  ecx, [esp+4]        ; a  (first argument at entry: [esp+4])
    mov  eax, [esp+8]        ; b
    lea  eax, [ecx+eax*2]    ; a + 2*b
    ret                      ; caller does add esp, 8

; (b) System V AMD64, LP64: long is 8 bytes
add_scaled:
    lea  rax, [rdi+rsi*2]    ; a in RDI, b in RSI
    ret

; (c) Windows x64, LLP64: long is 4 bytes
add_scaled:
    lea  eax, [rcx+rdx*2]    ; a in ECX, b in EDX; the low 32 bits are correct
    ret
```
>
> **Why:** The prototype is the same, but `long` is 4 bytes under ILP32 and LLP64 and 8 under LP64. The registers differ because the *where* belongs to the convention. In (a) there is no frame, so offsets are measured from ESP at entry (`[esp+4]`, not `[ebp+8]`). The return value is in EAX or RAX in all three cases. Nothing preserved is touched, so nothing needs saving.

> [!question] Problem 2: The ESP that drifted  
> A caller written for **cdecl** calls a function that was actually built as **stdcall** with three 4-byte arguments. ESP is `0x1000` just before the first `push`. Trace ESP at each step, and say what goes wrong afterwards. Then say what a *Windows* linker would probably do that a Linux ELF linker would not.

> [!check]- Answer & Why
>
| Step | ESP |
| --- | --- |
| Before first push | `0x1000` |
| After 3 pushes (12 bytes) | `0x0FF4` |
| After `call` (return address pushed) | `0x0FF0` |
| After callee's `ret 12` (pops 4, then adds 12) | `0x1000` |
| After the caller's own `add esp, 12` | **`0x100C`** |
>
> **What goes wrong:** The caller's ESP should be `0x1000`, but it is 12 bytes too high. A later `pop ebx` reads the wrong slot, and the caller's own `ret` pops a wrong return address, so execution jumps to garbage.
>
> **Why:** The cleanup was done twice, once by the callee and once by the caller. Invariant: ESP after the caller's cleanup must equal ESP before the first `push`.
>
> **Toolchains:** Windows decorates stdcall names as `_f@12`, so a cdecl reference to `_f` typically fails at link time. Linux ELF does not decorate names, so the mismatch links silently and fails only at run time.

> [!question] Problem 3: Print a number twice (System V, with libc)  
> Write `void print_twice(int n)` for Linux x86-64 that calls `printf("%d\n", n)` twice. A student keeps `n` in `ECX` between the two calls. **(a)** Why is that wrong? **(b)** Pick a correct home for `n`, and say what that choice forces you to do at entry and exit. **(c)** What must be true of RSP before each `call`? **(d)** What must be set before each `call` because `printf` is variadic?

> [!check]- Answer & Why
>
> 
>
```nasm
print_twice:
    push rbx                  ; entry RSP ≡ 8; after push ≡ 0 mod 16
    mov  ebx, edi             ; n survives calls in a preserved register
    lea  rdi, [rel fmt]       ; arg 1: format
    mov  esi, ebx             ; arg 2: n (32-bit read, %d wants an int)
    xor  eax, eax             ; no vector registers used
    call printf wrt ..plt
    lea  rdi, [rel fmt]       ; RDI/RSI/EAX were all clobbered, so reload
    mov  esi, ebx
    xor  eax, eax
    call printf wrt ..plt
    pop  rbx                  ; restore the caller's RBX
    ret
```
>
> **(a)** ECX is scratch in System V. `printf` is free to overwrite it, so `n` is gone after the first call.
>
> **(b)** RBX is preserved, so `n` survives `printf`. In return you owe the caller its RBX: `push rbx` at entry and `pop rbx` before `ret`.
>
> **(c)** RSP ≡ 0 (mod 16) just before `call`. At entry RSP ≡ 8, and the single `push rbx` brings it to 0, so no extra `sub` is needed.
>
> **(d)** `xor eax, eax` sets AL to 0 vector registers used. Re-set it before every call, because EAX holds the previous call's return value.

> [!question] Problem 4: The red zone grows a call  
> A Linux x86-64 leaf function stores a temporary with `mov [rsp-8], rdi`. It works. A teammate later adds a `call helper` in the middle of it. **(a)** What now goes wrong, and why? **(b)** Rewrite the temporary's storage so it is safe in a non-leaf function on Linux. **(c)** What would you have to do differently if you ported the function to Windows x64?

> [!check]- Answer & Why  
> **(a)** The red zone (`[rsp-128 … rsp-1]`) is only safe when the function makes no calls. `call` pushes its return address at `[rsp-8]`, which overwrites the stored temporary. The function now computes wrong results with no crash.
>
> **(b)** Allocate the space explicitly and keep alignment:
>
> 
>
```nasm
sub  rsp, 8            ; entry ≡ 8 mod 16, so this makes RSP ≡ 0
mov  [rsp], rdi        ; temporary now lives above RSP, where call cannot touch it
...
call helper wrt ..plt  ; RSP ≡ 0 mod 16 here
...
add  rsp, 8
```
>
> **(c)** Windows x64 has **no red zone**, so `[rsp-8]` is never allowed there. The caller must also reserve the 32-byte shadow space before every call, so you would use `sub rsp, 40` (32 shadow + 8 to restore alignment, since 8 + 40 = 48 ≡ 0 mod 16). Arguments would go in RCX/RDX/R8/R9 instead of RDI/RSI/…, and any use of RDI or RSI would need saving.

### Novel Transfer Challenge

> [!question] One routine, three targets  
> The C prototype is `uint64_t sum5(uint32_t a, uint32_t b, uint32_t c, uint32_t d, uint32_t e)`. It returns the 64-bit sum of the five inputs, with no wraparound at 32 bits. It makes no calls, so it needs no frame.
>
> Write it for **(a)** Linux x86-64 System V, **(b)** Windows x64, and **(c)** x86-32 stdcall (callee cleans, 64-bit result in `EDX:EAX`).
>
> For each, answer: Where is argument 5? Which preserved registers did you touch? What do you have to do about the upper 32 bits of 64-bit argument registers? What is the exit instruction?

> [!check]- Answer & Why
>
> 
>
```nasm
; (a) System V AMD64: a..e in EDI, ESI, EDX, ECX, R8D
sum5:
    mov  eax, edi            ; writing EAX zero-extends into RAX
    mov  esi, esi            ; clear upper 32 bits (may hold junk)
    add  rax, rsi
    mov  edx, edx
    add  rax, rdx
    mov  ecx, ecx
    add  rax, rcx
    mov  r8d, r8d
    add  rax, r8
    ret

; (b) Windows x64: a..d in ECX, EDX, R8D, R9D; e on the stack
sum5:
    mov  eax, ecx
    mov  edx, edx
    add  rax, rdx
    mov  r8d, r8d
    add  rax, r8
    mov  r9d, r9d
    add  rax, r9
    mov  r10d, [rsp+40]      ; arg 5: above return address (8) + shadow space (32)
    add  rax, r10
    ret

; (c) x86-32 stdcall: five 4-byte stack args, 64-bit result in EDX:EAX
_sum5@20:
    mov  eax, [esp+4]        ; a
    xor  edx, edx            ; high half = 0
    add  eax, [esp+8]        ; + b
    adc  edx, 0              ; carry into the high half
    add  eax, [esp+12]       ; + c
    adc  edx, 0
    add  eax, [esp+16]       ; + d
    adc  edx, 0
    add  eax, [esp+20]       ; + e
    adc  edx, 0
    ret  20                  ; 5 args × 4 bytes, callee cleans
```
>
> **Argument 5:**
>
> - System V: it is in **R8**, because the sixth-register rule means it never reaches the stack.
> - Windows x64: it is at **`[rsp+40]`** at entry.
> - x86-32 stdcall: it is at `[esp+20]` when there is no frame.
>
> **Preserved registers:** None touched in any version. System V uses only scratch registers. Windows uses RAX, RDX, R8, R9, R10, all scratch. x86-32 uses EAX and EDX only. No saves or restores are needed, and RSP/ESP at `ret` equals its entry value.
>
> **Upper 32 bits:** On x86-64, the ABI does not guarantee clean upper halves for `uint32_t` arguments. `mov r32, r32` zero-extends, so each argument is read as a true unsigned 32-bit value before the 64-bit `add`. A 64-bit read of the raw register could add junk.
>
> **Exit:** x86-64 conventions use plain `ret` and the caller removes any stack arguments (here, Windows has none to remove beyond the shadow space it already owns). stdcall encodes `ret 20` and the caller issues no `add esp`.
>
> **Unsigned is the right reading:** This function is unsigned throughout. A signed extension (`movsxd`) would turn `0xFFFFFFFF` into a huge negative number, and the carry logic in (c) uses `adc`, which is the unsigned carry.
>
> **Check by hand:** Each version returns in EAX/RAX (or EDX:EAX), keeps the preserved set intact, leaves the stack as it found it, and is a leaf, so alignment is not tested.
