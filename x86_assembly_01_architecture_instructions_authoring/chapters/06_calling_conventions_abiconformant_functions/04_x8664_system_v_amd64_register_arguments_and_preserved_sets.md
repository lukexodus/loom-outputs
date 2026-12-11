## x86-64 System V AMD64: Register Arguments and Preserved Sets

### Advance Organizer

**Goal.** By the end of this unit you can (1) trace a 64-bit Linux function call on a register/stack table, (2) say which registers a routine may freely overwrite and which it must hand back unchanged, (3) widen 32-bit `int` arguments correctly before using them as 64-bit values, and (4) write a NASM routine that takes up to six integer or pointer arguments.

**Vocabulary, defined up front.**

- **ABI** (application binary interface): the machine-level contract that lets separately written code call each other. It covers which register holds which argument, where the result comes back, and what must survive the call.
- **System V AMD64 ABI**: the ABI used by Linux, the BSDs, and macOS on x86-64. "System V" names the document family, and "AMD64" is AMD's original name for x86-64. This unit calls it **SysV64**.
- **Caller-saved** (also called *scratch* or *volatile*): the callee may destroy it. If the caller needs the value afterward, the caller must save it.
- **Callee-saved** (also called *preserved* or *non-volatile*): the callee must return it holding the same value it had at entry.

**Two one-line refreshers.**

- *ch06.it02 (cdecl):* on x86-32 the caller pushes arguments right-to-left, the callee reads them at `[ebp+8]`, `[ebp+12]`, …, the result returns in EAX, and the caller removes the arguments with `add esp, N`.
- *ch02.it06 (zero-extension):* on x86-64, any write to a 32-bit register (`mov edi, …`) clears bits 63:32, while 8- and 16-bit writes merge into the old value.

**Spiral link (ch01.it04).** You already met a register list for x86-64 `syscall`: RAX = number, then RDI, RSI, RDX, **R10**, R8, R9. The function-call list looks almost the same. That near-match is the source of this unit's first misconception.

**When this procedure applies.** Use it whenever x86-64 Linux code calls a function or is called as one: your NASM routines calling each other, compiled C calling your routine, or you reading `objdump -d` output of a 64-bit ELF. It does **not** apply to `syscall` itself (kernel interface), to x86-32 code (cdecl, stdcall, and fastcall still rule there), or to Windows x64 (a different ABI, contrasted below).

|  | x86-32 cdecl (known) | x86-64 SysV64 (this unit) |
| --- | --- | --- |
| Where arguments go | all on the stack, pushed right-to-left | first 6 integer/pointer arguments in **RDI, RSI, RDX, RCX, R8, R9**; the 7th and later on the stack in 8-byte slots |
| Return value | EAX (EDX:EAX for 64-bit) | RAX (RDX:RAX for a two-qword pair) |
| Callee must preserve | EBX, ESI, EDI, EBP (+ESP) | **RBX, RBP, R12, R13, R14, R15** (+RSP) |
| Callee may destroy | EAX, ECX, EDX | **RAX, RCX, RDX, RSI, RDI, R8, R9, R10, R11** |
| Argument cleanup | caller: `add esp, 4*n` | caller, only for stack arguments (none at all with 6 or fewer) |

Notice the porting trap already visible in this table: **ESI and EDI were preserved in cdecl, but RSI and RDI are scratch in SysV64**, because they now carry arguments.

---

> [!question] Entry Prediction  
> A C prototype reads `long index_sum(const long *base, int i, int j, long bias);`. A programmer who just finished the syscall unit writes the caller like this:
>
> 
>
```nasm
lea  rdi, [rel arr + 8]   ; base
mov  esi, -1              ; i = -1
mov  edx, 2               ; j = 2
mov  r10, 7               ; bias = 7
call index_sum
```
>
> The callee begins with `mov rax, [rdi + rsi*8]` and intends to read `base[i]`.
>
> 1. Which register does `index_sum` actually read `bias` from, and what value will it find?
> 2. After `mov esi, -1`, what is the full 64-bit value of RSI? Does `[rdi + rsi*8]` address `base[-1]`?

> [!check]- Answer & Why
>
> 1. **RCX, not R10.** For function calls, the fourth integer argument goes in RCX. Only `syscall` swaps in R10, because the `syscall` instruction itself overwrites RCX (with the return address) and R11 (with RFLAGS), so the kernel cannot receive an argument there. A function has no such problem, so the ABI uses RCX. The callee will read whatever happened to be in RCX, which is garbage from the caller's point of view.
> 2. `mov esi, -1` writes `0xFFFFFFFF` into ESI and **zeroes** bits 63:32, so RSI = `0x00000000FFFFFFFF`. As a 64-bit number that is +4,294,967,295, not −1. So `rsi*8` adds about 32 GiB to `base` instead of subtracting 8. The upper half being zero is not enough: a negative `int` has to be *sign*-extended before it can serve as a 64-bit index. Even worse, the ABI does not even promise that the upper half is zero. Both problems are handled in this unit.

---

### Conceptual Why + Worked Example

#### Why registers, and why this order

On x86-32 every argument went through memory: one push to store it, then one load in the callee. x86-64 has eight extra registers (R8–R15), so SysV64 spends six registers on arguments and skips that round trip for most calls. The order is fixed by **position in the C prototype**: parameter 1 goes in RDI, parameter 2 in RSI, and so on. The *names* of the parameters don't matter, and neither does their type, as long as it is an integer or a pointer. `char`, `short`, `int`, `long`, `unsigned`, and pointers all consume one slot each.

```mermaid
flowchart LR
  subgraph FN["Function call (SysV64)"]
    direction TB
    F1["param 1 -> RDI"] --> F2["param 2 -> RSI"] --> F3["param 3 -> RDX"] --> F4["param 4 -> RCX"] --> F5["param 5 -> R8"] --> F6["param 6 -> R9"] --> F7["param 7+ -> stack: [rsp+8], [rsp+16], ... at callee entry"]
  end
  subgraph SC["syscall (Linux x86-64)"]
    direction TB
    S0["number -> RAX"] --> S1["arg 1 -> RDI"] --> S2["arg 2 -> RSI"] --> S3["arg 3 -> RDX"] --> S4["arg 4 -> R10"] --> S5["arg 5 -> R8"] --> S6["arg 6 -> R9"]
  end
  F4 -. "slot 4 differs: syscall overwrites RCX with return RIP" .-> S4
```

> **Misconception refuted — "function arguments use the syscall registers."** Five of the six positions match, and that makes the mismatch easy to miss. The fourth slot is **RCX for functions** and **R10 for syscalls**. The clobber rules differ too. After `syscall`, Linux hands back every register unchanged except RAX (the result), RCX, and R11. After `call`, *all nine* caller-saved registers may have changed. So if code kept a counter in RSI across a `syscall`, it breaks the moment that `syscall` is wrapped in a function.

#### Return values and the preserved set

The result comes back in **RAX**. A pair of 64-bit values (a 128-bit integer, or a small struct of two `long`s) comes back in **RDX:RAX**: RAX holds the first or low half and RDX the second or high half. If the return type is `int`, only **EAX** carries meaning. The caller must not trust bits 63:32 of RAX.

The preserved set is the half of the bargain that lets the caller keep values alive across a call without touching memory:

| Register | Role at a call boundary | Callee's duty |
| --- | --- | --- |
| RAX | return value | may destroy |
| RDI, RSI, RDX, RCX, R8, R9 | arguments 1–6 | may destroy, including its own arguments |
| R10, R11 | temporaries | may destroy |
| RBX, RBP, R12, R13, R14, R15 | caller's long-lived values | **must restore** before `ret` (push/pop or a frame slot) |
| RSP | stack pointer | **must equal its entry value** at `ret` (the stack-balance audit) |
| DF in RFLAGS | string direction | must be clear at call and at return (already established) |

The decision rule: if a value must survive a `call` you make, keep it in a **callee-saved** register (after saving that register yourself) or in memory. If your routine makes no calls (a *leaf* routine), do all the work in scratch registers and save nothing.

#### Narrow arguments: only the declared width is defined

When a parameter is an `int` (4 bytes), the ABI defines **only EDI** (or ESI, EDX, …). Bits 63:32 of the 64-bit register are **unspecified**, so the caller may leave anything there. For `char` and `short`, only the low 8 or 16 bits are defined, so treat everything above the declared width as unknown.

> **Misconception refuted — "the upper 32 bits of RDI are zero whenever the argument is a 32-bit int."** Consider a caller holding `long big = 0x100000005` that calls `f((int)big)`. Converting `long` to `int` just means "use the low 32 bits", so the ABI lets the caller pass RDI = `0x0000000100000005` unchanged: EDI is the `int` 5, and the stray 1 in bit 32 is legal. Even when the caller *happens* to write with `mov edi, …` (zeroing the top), a negative `int` like −1 becomes `0x00000000FFFFFFFF`, which is the wrong 64-bit value for signed use.

The fix is one instruction, chosen by signedness:

| Parameter type | Need it as 64-bit? | Instruction | Effect |
| --- | --- | --- | --- |
| `int` (signed) | yes, e.g. as an index or added to a `long` | `movsxd rsi, esi` | copy bit 31 into bits 63:32 |
| `unsigned int` | yes | `mov edx, edx` | a 32-bit write zeroes bits 63:32 |
| `int` / `unsigned` | no, 32-bit math only | use the `e`-form (`add eax, esi`) | upper bits never read |
| `char` / `short` | yes | `movsx`/`movzx` from the 8/16-bit name (`movsx edi, dil`) | extend from the true width |

#### Worked Example — `index_sum`, with a deliberately dirty caller

**Spec (C prototype):** `long index_sum(const long *base, int i, int j, long bias);` returns `base[i] + base[j] + bias`. Indices may be negative.

**Step 1 — Register map (write it before any code).**

| Param | Type | Width defined | Arrives in | Needs extension? | Plan |
| --- | --- | --- | --- | --- | --- |
| 1 `base` | pointer | 64 | RDI | no | address base |
| 2 `i` | `int` | 32 | ESI (RSI upper = ?) | **yes, signed** | `movsxd rsi, esi` |
| 3 `j` | `int` | 32 | EDX (RDX upper = ?) | **yes, signed** | `movsxd rdx, edx` |
| 4 `bias` | `long` | 64 | RCX | no | add directly |
| return | `long` | 64 | RAX | — | accumulate in RAX |
| clobbers | — | — | RSI, RDX, RAX | all scratch | save nothing (leaf) |

**Step 2 — Code.** The `_start` caller plays the part of a sloppy caller. It puts −1 in ESI with junk above it, which the ABI permits.

```nasm
; idxsum.asm  —  nasm -f elf64 idxsum.asm -o idxsum.o && ld -o idxsum idxsum.o
global _start
global index_sum

section .data
arr:    dq 10, 20, 30, 40, 50          ; arr[0..4], 8 bytes each

section .text
; long index_sum(const long *base, int i, int j, long bias)
; in: RDI=base  ESI=i  EDX=j  RCX=bias      out: RAX      clobbers: RSI, RDX
index_sum:
    movsxd  rsi, esi                   ; i: trust only ESI; copy its sign into 63:32
    movsxd  rdx, edx                   ; j: same treatment
    mov     rax, [rdi + rsi*8]         ; RAX = base[i]   (scale 8 = sizeof(long))
    add     rax, [rdi + rdx*8]         ; RAX += base[j]
    add     rax, rcx                   ; RAX += bias (4th argument lives in RCX)
    ret                                ; result already in RAX

_start:
    lea     rdi, [rel arr + 8]         ; base = &arr[1]
    mov     rsi, 0xDEADBEEFFFFFFFFF    ; ESI = 0xFFFFFFFF = -1; junk in 63:32 (legal!)
    mov     edx, 2                     ; j = 2
    mov     ecx, 7                     ; bias = 7  (32-bit write zero-extends: RCX = 7)
    call    index_sum
    mov     edi, eax                   ; exit status = low bits of the result
    mov     eax, 60                    ; exit(status)
    syscall
```

**Step 3 — Hand trace.** Addresses are symbolic. Flags matter only at the ADDs.

| # | Instruction | RDI | RSI | RDX | RCX | RAX | Why |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `lea rdi,[rel arr+8]` | arr+8 | ? | ? | ? | ? | LEA computes an address and reads no memory |
| 2 | `mov rsi, 0xDEAD…FFFF` | arr+8 | `0xDEADBEEF_FFFFFFFF` | ? | ? | ? | full 64-bit immediate |
| 3 | `mov edx, 2` | arr+8 | same | `0x…0002` | ? | ? | 32-bit write clears 63:32 |
| 4 | `mov ecx, 7` | arr+8 | same | 2 | 7 | ? | same rule |
| 5 | `call index_sum` | — | — | — | — | — | RSP −= 8; `[rsp]` = address of `mov edi, eax` |
| 6 | `movsxd rsi, esi` | arr+8 | `0xFFFFFFFF_FFFFFFFF` | 2 | 7 | ? | bit 31 of ESI is 1, so 63:32 fill with 1s: RSI = −1 |
| 7 | `movsxd rdx, edx` | arr+8 | −1 | 2 | 7 | ? | bit 31 is 0: RDX stays 2 |
| 8 | `mov rax,[rdi+rsi*8]` | arr+8 | −1 | 2 | 7 | 10 | −1·8 = −8 (mod $2^{64}$), so the address is arr+0 → 10 |
| 9 | `add rax,[rdi+rdx*8]` | arr+8 | −1 | 2 | 7 | 50 | address arr+24 → 40; CF=0 ZF=0 SF=0 OF=0 |
| 10 | `add rax, rcx` | arr+8 | −1 | 2 | 7 | 57 | 50 + 7; flags again all 0 |
| 11 | `ret` | — | — | — | — | 57 | pops return address; RSP back to its value before the call |
| 12 | `mov edi, eax` → exit | 57 |  |  |  | 57 | `echo $?` prints **57** |

**Step 4 — The counterfactual.** Delete the two `movsxd` lines. In row 8, RSI = `0xDEADBEEFFFFFFFFF`, and `rsi*8` (mod $2^{64}$) = `0xF56DF77FFFFFFFF8`. That address is nowhere near any mapped page, so the load faults and the process dies with SIGSEGV. Even the "clean" caller from the Entry Prediction (`mov esi, -1`) gives `0x7FFFFFFF8` past `base`, roughly 32 GiB into unmapped space in this tiny program. Either way the crash is the *callee's* bug, because the callee read bits the ABI never defined.

**Step 5 — Run, then verify in GDB (predict-run-compare).**

```bash
nasm -f elf64 idxsum.asm -o idxsum.o
ld -o idxsum idxsum.o
./idxsum; echo $?                 # predicted: 57
objdump -d -M intel idxsum        # find the two movsxd lines inside <index_sum>
gdb -q ./idxsum
```

```text
(gdb) set disassembly-flavor intel
(gdb) break *index_sum
(gdb) run
(gdb) info registers rdi rsi rdx rcx     # compare against trace rows 1-4
(gdb) x/gx $rsp                          # return-address slot pushed by CALL
(gdb) stepi
(gdb) p/x $rsi                           # predicted: 0xffffffffffffffff
(gdb) stepi
(gdb) stepi
(gdb) p $rax                             # predicted: 10
```

Hand-encoding check for the `objdump` bytes: `movsxd rsi, esi` is REX.W (`48`), opcode `63`, ModRM `f6` (mod=11, reg=RSI=110, rm=ESI=110). Confirm that `48 63 f6` appears on that line.

**AT&T lens.**

| Intel (NASM) | AT&T (GAS / `objdump -M att`) |
| --- | --- |
| `movsxd rsi, esi` | `movslq %esi, %rsi` |
| `mov edx, edx` | `movl %edx, %edx` |
| `mov rax, [rdi + rsi*8]` | `movq (%rdi,%rsi,8), %rax` |
| `lea rdi, [rel arr + 8]` | `leaq arr+8(%rip), %rdi` |
| `push r12` / `pop r12` | `pushq %r12` / `popq %r12` |

---

### Faded Example

`index_sum` was a leaf. Now write a routine that **calls** it twice and needs values to survive both calls. That requires borrowing callee-saved registers.

**Spec:** `long spread(const long *base, int i, int j);` returns `index_sum(base, i, i, 0) - index_sum(base, j, j, 0)`, which equals `2*base[i] - 2*base[j]`.

**Register plan (given):** `base` must outlive the first call, so it goes to RBX. `j` must outlive the first call, so it goes to R12D. The first result must outlive the second call, so it goes to R13. All three registers are callee-saved, which means `spread` must push them at entry and pop them before `ret`.

> [!question] Fill the six blanks, then answer (A) and (B).
>
> 
>
```nasm
; long spread(const long *base, int i, int j)
; in: RDI=base  ESI=i  EDX=j      out: RAX
spread:
    push    rbx
    push    r12
    push    r13
    mov     rbx, rdi           ; base survives in RBX
    mov     r12d, edx          ; j survives in R12D
    mov     edx, esi           ; arg3 = i   (arg1, arg2 already base, i)
    xor     ecx, ecx           ; arg4 = 0
    call    index_sum          ; RAX = 2*base[i]
    ______________             ; (1) keep the first result safe
    ______________             ; (2) arg1 = base again
    mov     esi, r12d          ; arg2 = j
    mov     edx, r12d          ; arg3 = j
    ______________             ; (3) arg4 = 0
    call    index_sum          ; RAX = 2*base[j]
    sub     r13, rax
    mov     rax, r13           ; return value
    ______________             ; (4)
    ______________             ; (5)
    ______________             ; (6)
    ret

_start:                         ; replaces the old _start
    lea     rdi, [rel arr + 8]
    mov     esi, -1
    mov     edx, 2
    call    spread
    mov     edi, eax
    mov     eax, 60
    syscall
```
>
> (A) `index_sum` as written never modifies RDI or RCX. Why must blanks (2) and (3) still reload them?  
> (B) Predict `echo $?`, and complete the stack-balance audit: RSP relative to its entry value S just before each `call index_sum`, and just before `ret`.

> [!check]- Answer & Why  
> **Blanks:**
>
> 1. `mov r13, rax`. RAX is the return register *and* scratch, so the second call will overwrite it. R13 is callee-saved, so `index_sum` must hand it back intact.
> 2. `mov rdi, rbx`. Reload `base` from the preserved copy.
> 3. `xor ecx, ecx`. Zero the fourth argument again.
> 4. `pop r13`
> 5. `pop r12`
> 6. `pop rbx`
>
> The pops run in exactly the reverse of the push order (LIFO). Popping in push order would swap the caller's RBX and R13 values: the stack would still balance, but the preserved-register contract would be broken.
>
> **(A)** You code against the **contract**, not against one version of the callee. RDI and RCX are caller-saved, so a later edit to `index_sum` (or a compiler rebuilding it) may legally use them as temporaries. Code that relies on "it happens not to change RDI" breaks without warning when the callee changes.
>
> **(B)** First call: `index_sum(base, −1, −1, 0)` = 10 + 10 = 20, kept in R13. Second call: `index_sum(base, 2, 2, 0)` = 40 + 40 = 80. Then 20 − 80 = −60 (`0xFFFFFFFFFFFFFFC4`). The exit status keeps the low 8 bits: `0xC4` = **196**.  
> Stack audit: at entry RSP = S. After three pushes RSP = S−24, which is the value just before each `call` (CALL then pushes to S−32, and `index_sum`'s `ret` brings RSP back to S−24). After three pops RSP = S, so `ret` reads the correct return address.

---

### Boundary Conditions & Failure Modes

#### 1. Seven or more arguments: 8-byte stack slots

Arguments 7, 8, … go on the stack, one **8-byte slot each** (even for an `int`), pushed so that argument 7 ends up at the lowest address. The caller removes them after the call.

```nasm
; long sum7(long a, long b, long c, long d, long e, long f, long g)
sum7:
    lea     rax, [rdi + rsi]
    add     rax, rdx
    add     rax, rcx
    add     rax, r8
    add     rax, r9
    add     rax, [rsp + 8]      ; g: the slot just above the return address
    ret

; caller fragment
    push    7                   ; g  (64-bit mode: push imm pushes 8 bytes, sign-extended)
    mov     edi, 1
    mov     esi, 2
    mov     edx, 3
    mov     ecx, 4
    mov     r8d, 5
    mov     r9d, 6
    call    sum7                ; RAX = 28
    add     rsp, 8              ; caller cleanup: one 8-byte slot
```

| Address (at `sum7` entry) | Contents | With `push rbp; mov rbp, rsp` |
| --- | --- | --- |
| `[rsp+16]` | argument 8 (if any) | `[rbp+24]` |
| `[rsp+8]` | **argument 7** | `[rbp+16]` |
| `[rsp]` | return address | `[rbp+8]` |
| — | — | `[rbp]` = saved RBP |

Contrast with x86-32: there the **first** argument sits at `[ebp+8]` with 4-byte slots. In SysV64 the first stack argument is the **seventh** parameter, at `[rbp+16]`. Compiled callers sometimes reserve extra stack *before* pushing arguments. That space sits above the arguments, so `[rsp+8]` at entry is still argument 7. Why compilers reserve it is the topic of ch06.it05.

#### 2. Pairs return in RDX:RAX, which DIV produces for free

```nasm
; struct { long q; long r; } divmod(long a, long b)   ->  q in RAX, r in RDX
divmod:
    mov     rax, rdi
    cqo                         ; sign-extend RAX into RDX (signed division)
    idiv    rsi                 ; RAX = quotient, RDX = remainder: already the return pair
    ret
```

#### 3. Instructions with fixed registers collide with argument registers

One-operand `MUL`/`IMUL` writes RDX, `DIV`/`IDIV` and `CQO` overwrite RDX, and variable shifts need the count in CL. But RDX is argument 3 and RCX is argument 4. Here is a naive `long fma3(long a, long b, long c)` that should return `a*b + c`:

```nasm
    mov     rax, rdi
    mul     rsi                 ; RDX:RAX = a*b  ->  c (in RDX) is destroyed!
    add     rax, rdx            ; adds the HIGH half of the product, not c
```

**Fix:** use a form that leaves RDX alone (`imul rdi, rsi` then `lea rax, [rdi + rdx]`), or copy the endangered argument to a free scratch register (R8–R11) *before* the instruction that clobbers it.

#### 4. `int` return values: the caller must extend too

If a callee is declared to return `int`, only EAX is defined. A caller that wants a `long` must write `movsxd rax, eax` (or `mov eax, eax` for `unsigned`). This is the same rule as for arguments, applied in the other direction.

#### 5. Exit status hides upper-bit bugs

Addition and subtraction work modulo $2^{n}$, and the low 8 bits of the result depend only on the low 8 bits of the inputs. A test that only checks `echo $?` therefore **cannot** detect garbage left in bits 63:32. To catch it, check the full register in GDB (`p/x $rax` just before `ret`), or use the value somewhere where the upper bits matter (an index, a comparison).

#### 6. x86-32 habits that break when ported

- Keeping a loop pointer in ESI/EDI across calls was legal in cdecl. In SysV64, RSI/RDI are scratch, so that pointer has to live in RBX or R12–R15.
- Reading arguments at `[ebp+8]` finds the saved RBP's neighborhood on x86-64, not argument 1. Arguments 1–6 are in registers.

#### 7. Windows x64 is a different contract

Windows x64 uses a **different argument-register sequence, extra stack obligations for the caller, and a larger preserved set**, and its `long` is 4 bytes (LLP64) versus 8 here (LP64). Do not apply this unit's tables to a Windows PE binary. The Windows x64 convention gets its own unit later in this chapter.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted production — six arguments, two signednesses  
> Write `mix6` in NASM, plus a `_start` that tests it.  
> `long mix6(long a, int b, unsigned int c, long d, long e, long f);` returns `(a + b + c) - (d + e + f)`.  
> Test values: a = 50, b = −10 **passed with junk in bits 63:32** (RSI = `0x12345678FFFFFFF6`), c = 3 **passed with junk** (RDX = `0xABCD000000000003`), d = 4, e = 5, f = 6. Make no calls, preserve what the ABI requires, and state the expected exit status and the expected full RAX at `ret`.

> [!check]- Answer & Why
>
> 
>
```nasm
; mix6.asm — nasm -f elf64 mix6.asm -o mix6.o && ld -o mix6 mix6.o
global _start
global mix6
section .text
; in: RDI=a  ESI=b(int)  EDX=c(unsigned)  RCX=d  R8=e  R9=f     out: RAX
mix6:
    movsxd  rsi, esi            ; b signed: copy bit 31 upward
    mov     edx, edx            ; c unsigned: a 32-bit write zeroes 63:32
    lea     rax, [rdi + rsi]    ; a + b
    add     rax, rdx            ; + c
    add     rcx, r8             ; d + e  (overwriting our own arg is legal: RCX is scratch)
    add     rcx, r9             ; + f
    sub     rax, rcx
    ret

_start:
    mov     edi, 50
    mov     rsi, 0x12345678FFFFFFF6
    mov     rdx, 0xABCD000000000003
    mov     ecx, 4
    mov     r8d, 5
    mov     r9d, 6
    call    mix6
    mov     edi, eax
    mov     eax, 60
    syscall
```
>
> Expected: 50 − 10 + 3 − 15 = **28**, so `echo $?` prints 28 and RAX at `ret` = `0x000000000000001c`.  
> **Why each choice:** `b` is signed, so `movsxd` gives it the right 64-bit value (−10). `c` is unsigned, so zero-extension is right; using `movsxd` on a large unsigned value (≥ 2³¹) would turn it negative. The routine is a leaf that touches only scratch registers (RAX, RCX, RDX, RSI), so it saves nothing.  
> **Verify properly:** if you omit `movsxd`, the exit status is *still* 28, because the low byte is unaffected (Boundary 5). Only `break *mix6`, then `stepi` up to the `ret`, then `p/x $rax` shows the difference: the buggy version leaves junk above bit 31.

> [!question] Transfer — bridging the function ABI into the syscall ABI  
> Write `long sys4(long nr, long a1, long a2, long a3, long a4);`. It performs Linux system call `nr` with four arguments and returns the raw result (a count, or −errno). Then use it from `_start` to `write` a NASM string to stdout (syscall 1; pass 0 as `a4`) and exit with the returned byte count. Which registers must be moved, **in what order**, and is it legal that `syscall` clobbers RCX and R11 inside your function?

> [!check]- Answer & Why
>
> 
>
```nasm
; sys4.asm — nasm -f elf64 sys4.asm -o sys4.o && ld -o sys4 sys4.o
global _start
global sys4
section .data
msg:    db "SysV64", 10
len     equ $ - msg

section .text
; in (function ABI):  RDI=nr RSI=a1 RDX=a2 RCX=a3 R8=a4
; out (syscall ABI):  RAX=nr RDI=a1 RSI=a2 RDX=a3 R10=a4
sys4:
    mov     rax, rdi            ; nr first: RDI is about to be overwritten
    mov     rdi, rsi            ; a1  (old RDI already safe in RAX)
    mov     rsi, rdx            ; a2
    mov     rdx, rcx            ; a3: the function's 4th slot (RCX) ...
    mov     r10, r8             ; a4: ... and the syscall's 4th slot is R10
    syscall                     ; result in RAX; RCX, R11 clobbered
    ret

_start:
    mov     edi, 1              ; nr = write
    mov     esi, 1              ; a1 = fd 1 (stdout)
    lea     rdx, [rel msg]      ; a2 = buffer address
    mov     ecx, len            ; a3 = length (function slot 4 = RCX)
    xor     r8d, r8d            ; a4 = 0
    call    sys4                ; prints "SysV64", RAX = 7
    mov     edi, eax
    mov     eax, 60
    syscall                     ; echo $? -> 7
```
>
> **Order:** every register is shifted down one slot (RDI→RAX, RSI→RDI, RDX→RSI, RCX→RDX, R8→R10), so each source must be read before it is overwritten. Moving `mov rdi, rsi` first would destroy `nr`.  
> **Clobbers:** `syscall` destroying RCX and R11 is fine, because both are caller-saved in SysV64, so the caller of `sys4` already assumes they're gone. `sys4` touches no callee-saved register, so it pushes nothing.  
> **The misconception, resolved:** the two ABIs agree on RDI/RSI/RDX/R8/R9 but are offset by one slot in this wrapper, and slot 4 is genuinely different (RCX vs R10). A wrapper like this is roughly the job libc's generic `syscall()` function performs. [Inference: libc's implementation details vary by version; the register mapping shown here is the ABI-defined part.]

---

### Retention Anchors

**Decision triggers**

- *"Which register holds parameter k?"* Use the mnemonic "**D**iane's **S**ilk **D**ress **C**osts $**89**", which gives RDI, RSI, RDX, RCX, R8, R9. For `syscall`, swap RCX for **R10** and put the number in RAX.
- *"Must this value survive a `call` I make?"* If yes, put it in RBX, RBP, or R12–R15 (push it at entry, pop it in reverse order), or in memory. If no, use scratch registers.
- *"Is this parameter narrower than 64 bits and about to be used in a 64-bit operation (index, address, `long` math)?"* Then `int` → `movsxd`, `unsigned` → `mov r32, r32`, `char`/`short` → `movsx`/`movzx` from the narrow name.
- *"Does my body use MUL/DIV/CQO or a CL shift count?"* Then rescue RDX (argument 3) or RCX (argument 4) first.

**Invariants (check at every `ret`)**

- RBX, RBP, R12–R15 hold their entry values, and RSP equals its entry value.
- The result is in RAX, or RDX:RAX for a pair. For an `int` return, only EAX counts.
- Stack arguments start at `[rsp+8]` at entry (`[rbp+16]` with a frame pointer), one 8-byte slot each, and the caller removes them.

**Common error traps**

- Putting argument 4 in R10 for a function call, or in RCX for a syscall.
- Assuming that a 32-bit `int` argument has clean upper bits. It may carry junk, and even when the upper bits are zero, a negative value is wrong as a 64-bit number.
- Carrying cdecl habits over: treating RSI/RDI as preserved, or reading arguments at `[ebp+8]`.
- Relying on what a callee *happens* to preserve instead of what the contract promises.
- Testing only via `echo $?`, which cannot see bits above 7.
