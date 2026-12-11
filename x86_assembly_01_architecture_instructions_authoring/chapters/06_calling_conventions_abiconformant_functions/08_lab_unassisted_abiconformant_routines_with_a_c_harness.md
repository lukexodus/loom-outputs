## Lab: Unassisted ABI-Conformant Routines with a C Harness

### Advance Organizer

**Goal.** Given a one-line C prototype and a plain-English behavior spec, write a standalone NASM routine that a C program can call, with no starter code. You then link it with a provided C test driver (the *harness*) and audit it with GDB. You do this for x86-32 (cdecl) and x86-64 (System V AMD64).

**When this procedure applies.** Use it for any routine that C code, or any other caller, will `call`. It does not apply to `_start` programs, which have no caller and no return address.

**Refreshers (one sentence each):**

- **cdecl (ch06.it02):** arguments are pushed right-to-left, the caller removes them with `add esp, N`, and the result comes back in EAX.
- **System V AMD64 (ch06.it04):** integer and pointer arguments arrive in RDI, RSI, RDX, RCX, R8, R9, the result is in RAX, and RBX, RBP, R12–R15 must be preserved.
- **Alignment and red zone (ch06.it05):** RSP is a multiple of 16 just before a `CALL`, and leaf routines may use 128 bytes below RSP in System V only.
- **libc linking (ch06.it07):** `gcc -m32 -no-pie` (or plain `gcc -no-pie` on x86-64) supplies the C startup code, `main`, and the libc symbols.
- **Frame diagrams (ch05.it06):** the saved EBP and the return address sit at fixed offsets, and a stack-balance audit compares ESP at `ret` with ESP at entry.

**New in this unit:** (1) a fixed *workflow* from spec to body, (2) a five-item *ABI conformance checklist*, (3) *harness-driven testing*: a C driver plus GDB breakpoints at entry and at `ret`.

```mermaid
flowchart LR
  A[Spec in words and preconditions] --> B[C prototype]
  B --> C[Argument and return map for the target ABI]
  C --> D[Register plan: scratch or saved?]
  D --> E[Write the body]
  E --> F[Hand-trace one input and run the checklist]
  F --> G[Build with C harness]
  G --> H[GDB at entry and at ret]
  H -->|mismatch| D
```

Each arrow means "do not start the next stage until this one is written down". Most unassisted failures come from skipping stage C or D and improvising registers while writing instructions.

---

> [!question] Entry Prediction  
> A draft of `uint32_t sum_clamp(const uint8_t *buf, uint32_t n, uint32_t cap)` for x86-64 System V (returns the sum of the `n` bytes, but never more than `cap`) starts like this. The author reasons that "`n` is in RSI, so I'll use all of RSI":
>
> 
>
```nasm
sum_clamp:
    mov   rcx, rsi          ; n
    xor   eax, eax
    test  rcx, rcx
    jz    .done
.loop:
    movzx r8d, byte [rdi]
    add   eax, r8d
    inc   rdi
    dec   rcx
    jnz   .loop
.done:
    cmp   eax, edx
    cmova eax, edx
    ret
```
>
> The author's C harness calls it five times with small constants such as `sum_clamp(a, 3, 100)`, and all five tests pass.  
> (a) Is the routine ABI-conformant? (b) A different caller, written in assembly, sets `rsi = 0xFFFFFFFF00000004` and `edx = 100` and then calls the routine. What happens, and is that caller breaking any rule?

> [!check]- Answer & Why  
> (a) **No.** The prototype says `n` is a `uint32_t`. In System V, the upper 32 bits of a register holding a 32-bit argument are *unspecified*, so only ESI is meaningful. The draft reads all of RSI.
>
> (b) The value in RCX is 0xFFFFFFFF00000004, about $1.8\times10^{19}$ iterations. The loop walks `rdi` far past the buffer and almost certainly faults on an unmapped page. The caller is *not* breaking a rule, because the ABI never promised clean upper bits.
>
> The harness passed because gcc usually loads a 32-bit constant with `mov esi, 4`, and a 32-bit register write zeroes bits 63:32 on x86-64. So the tests were true for those callers only. This is the first misconception to retire: **passing tests shows the routine works for the callers you ran, not that it obeys the contract.** The fix is `mov ecx, esi`, which reads only the meaningful 32 bits and zero-extends.

---

### Conceptual Why + Worked Example

**Why a checklist.** A harness exercises *behavior* for the callers it contains. An ABI is a contract with *every* caller, including compiled code that keeps live values in callee-saved registers across your `call`. So you audit the contract separately, with five items I'll call **PDSAR**:

| Letter | Item | x86-32 (cdecl) | x86-64 System V | Windows x64 contrast |
| --- | --- | --- | --- | --- |
| **P** | Preserved registers: restore to entry values | EBX, ESI, EDI, EBP | RBX, RBP, R12–R15 | those plus **RDI, RSI** |
| **D** | Direction flag clear at entry and exit | `CLD` if you ever `STD` | same | same |
| **S** | Stack balance: ESP/RSP at `ret` equals value at entry | same | same | same |
| **A** | Alignment: before any `CALL` you make, ESP/RSP ≡ 0 (mod 16) | leaf: nothing to do | leaf: nothing to do (red zone allowed) | 32-byte shadow space, no red zone |
| **R** | Return register carries the result | EAX (EDX:EAX for 64-bit) | RAX (RDX:RAX for pairs) | RAX |

A routine that makes no calls is a *leaf*. At entry, the return-address push leaves RSP ≡ 8 (mod 16) on x86-64, and ESP ≡ 12 (mod 16) on x86-32 under the modern GCC assumption. A non-leaf routine must fix this before calling.

**The second misconception, stated now.** "Saving callee-saved registers is optional if the caller seems not to use them." *Seems* is the problem: you cannot see all callers. The contract says every caller may rely on those registers, so a routine that uses ESI must save and restore it, whatever the current caller does.

#### The spec (stage A)

> `sum_clamp`: add the `n` bytes at `buf`, each *zero-extended* (a byte 255 counts as 255). Return the total, but no more than `cap`. `n == 0` returns 0. Precondition: $n \le 2^{24}$, so the 32-bit sum cannot wrap ($255 \cdot 2^{24} < 2^{32}$).

#### Prototype and argument/return map (stages B and C)

`uint32_t sum_clamp(const uint8_t *buf, uint32_t n, uint32_t cap);`

Under ILP32, pointers and `uint32_t` are each 4 bytes. Under LP64, the pointer is 8 bytes and the `uint32_t`s are 4.

| Item | x86-32 cdecl | x86-64 System V | Windows x64 (read-only contrast) |
| --- | --- | --- | --- |
| `buf` | `[esp+4]` at entry | RDI (full 64-bit pointer) | RCX |
| `n` | `[esp+8]` | **ESI** only | **EDX** only |
| `cap` | `[esp+12]` | **EDX** only | **R8D** only |
| return | EAX | EAX (RAX bits 63:32 irrelevant) | EAX |
| cleanup | caller: `add esp, 12` | none (registers) | none, but caller reserved 32 bytes shadow space |

For comparison, the other 32-bit conventions change only the map:

- **stdcall:** same stack layout, but the callee ends with `ret 12`, and the decorated name is `_sum_clamp@12`.
- **fastcall:** `buf` in ECX and `n` in EDX, `cap` on the stack, and the callee ends with `ret 4`.

#### Register plan (stage D)

The routine needs four live values: the pointer, the counter, the running sum, and the current byte. `cap` is read once at the end.

- **x86-32:** only EAX, ECX, EDX are scratch, which is three. We need a fourth register, so we use ESI. ESI is callee-saved, so we must `push esi` and `pop esi`.
- **x86-64:** RAX, RCX, RDX, RSI, RDI, R8–R11 are all scratch. No saves are needed.

#### Body, x86-32 (stage E) — save as `sum32.asm`

```nasm
; uint32_t sum_clamp(const uint8_t *buf, uint32_t n, uint32_t cap)   cdecl
global sum_clamp
section .text
sum_clamp:
    push  ebp                 ; frame: [ebp]=old EBP, [ebp+4]=return address
    mov   ebp, esp            ; args now at [ebp+8], [ebp+12], [ebp+16]
    push  esi                 ; ESI is callee-saved and we use it: save it
    mov   esi, [ebp+8]        ; esi = buf
    mov   ecx, [ebp+12]       ; ecx = n (loop counter)
    xor   eax, eax            ; sum = 0
    test  ecx, ecx            ; n == 0 ?
    jz    .done               ; yes: skip the loop (a dec/jnz loop would wrap)
.loop:
    movzx edx, byte [esi]     ; zero-extend: byte 255 must add 255, not -1
    add   eax, edx
    inc   esi
    dec   ecx                 ; DEC sets ZF; nothing else touches flags before jnz
    jnz   .loop
.done:
    mov   edx, [ebp+16]       ; cap
    cmp   eax, edx            ; sum - cap, flags only
    cmova eax, edx            ; unsigned "above" (CF=0 and ZF=0): sum > cap -> sum = cap
    pop   esi                 ; LIFO: undo the pushes in reverse order
    pop   ebp
    ret

section .note.GNU-stack noalloc noexec nowrite progbits   ; no executable-stack marking
```

Why each choice holds:

- **Zero-test before the loop.** With `n = 0`, `dec ecx` would give 0xFFFFFFFF and the loop would run about $2^{32}$ times.
- **`movzx`.** The data is unsigned bytes, so the widening must be zero extension.
- **`cmova`, not `cmovg`.** The sum and cap are `uint32_t`, so the comparison is unsigned and reads CF and ZF.
- **`[ebp+8]` and later.** `push ebp` moves ESP down by 4, so the old return slot sits at `[ebp+4]` and the first argument at `[ebp+8]`. The extra `push esi` moves ESP but not EBP, so these offsets stay valid.

#### Hand trace (stage F)

Call `sum_clamp(buf, 2, 100)` with `buf = {3, 250}`. The addresses below are **invented for illustration**; they are not tool output. Entry ESP = `0xffffd0cc`.

| # | After instruction | EAX | ECX | EDX | ESI | ESP | Flags / note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | entry | ? | ? | ? | S₀ (caller's) | d0cc | `[d0cc]` = return address |
| 1 | `push ebp` / `mov ebp,esp` | ? | ? | ? | S₀ | d0c8 | EBP = d0c8 |
| 2 | `push esi` | ? | ? | ? | S₀ | d0c4 | `[d0c4]` = S₀ |
| 3 | two loads | ? | 2 | ? | B (= buf) | d0c4 |  |
| 4 | `xor eax,eax` | 0 | 2 | ? | B | d0c4 | ZF=1, CF=0 |
| 5 | `test ecx,ecx` | 0 | 2 | ? | B | d0c4 | ZF=0, `jz` not taken |
| 6 | pass 1: `movzx`, `add` | 3 | 2 | 3 | B | d0c4 | CF=0 |
| 7 | `inc esi`, `dec ecx` | 3 | 1 | 3 | B+1 | d0c4 | ZF=0, `jnz` taken |
| 8 | pass 2: `movzx`, `add` | 253 | 1 | 250 | B+1 | d0c4 | 0xFD, CF=0 |
| 9 | `inc esi`, `dec ecx` | 253 | 0 | 250 | B+2 | d0c4 | ZF=1, falls through |
| 10 | `mov edx,[ebp+16]` | 253 | 0 | 100 | B+2 | d0c4 |  |
| 11 | `cmp eax,edx` | 253 | 0 | 100 | B+2 | d0c4 | 253−100=153: CF=0, ZF=0 |
| 12 | `cmova` | **100** | 0 | 100 | B+2 | d0c4 | condition "above" true |
| 13 | `pop esi` | 100 | 0 | 100 | **S₀** | d0c8 | ESI restored |
| 14 | `pop ebp` | 100 | 0 | 100 | S₀ | d0cc | EBP restored |
| 15 | `ret` | 100 | 0 | 100 | S₀ | d0d0 | EIP = return address |

Frame at step 2 (same shape as the ch05.it06 frame diagrams):

| Address | Contents | Owner |
| --- | --- | --- |
| d0d8 | `cap` = 100 | caller (argument) |
| d0d4 | `n` = 2 | caller (argument) |
| d0d0 | `buf` | caller (argument) |
| d0cc | return address | pushed by `CALL` |
| d0c8 | saved EBP ← EBP points here | callee |
| d0c4 | saved ESI ← ESP points here | callee |

**PDSAR audit by hand.**

- **P:** ESI is restored at step 13 and EBP at step 14, and EBX and EDI are never written.
- **D:** no string instructions appear, so DF is never touched.
- **S:** ESP at `ret` is d0cc, the same as at entry.
- **A:** this is a leaf, so nothing is needed.
- **R:** EAX = 100.

#### Body, x86-64 System V — save as `sum64.asm`

```nasm
; uint32_t sum_clamp(const uint8_t *buf, uint32_t n, uint32_t cap)   System V AMD64
global sum_clamp
section .text
sum_clamp:                    ; RDI = buf, ESI = n, EDX = cap
    mov   ecx, esi            ; read only the 32 meaningful bits; the write zeroes RCX[63:32]
    xor   eax, eax
    test  ecx, ecx
    jz    .done
.loop:
    movzx r8d, byte [rdi]     ; R8 is caller-saved: free to use
    add   eax, r8d
    inc   rdi                 ; pointer arithmetic uses the full 64-bit register
    dec   ecx
    jnz   .loop
.done:
    cmp   eax, edx
    cmova eax, edx
    ret                       ; leaf: no calls, no stack use, nothing to align or save

section .note.GNU-stack noalloc noexec nowrite progbits
```

On Windows x64 this exact body is a bug in the making. The arguments move to RCX/EDX/R8D, and RDI and RSI are callee-saved there. A conformant rewrite (read-only here, since we only build ELF) would be:

```nasm
    mov   r9d, edx            ; n
    xor   eax, eax
    test  r9d, r9d
    jz    .done
.loop:
    movzx edx, byte [rcx]     ; EDX free after n was copied out
    add   eax, edx
    inc   rcx
    dec   r9d
    jnz   .loop
.done:
    cmp   eax, r8d
    cmova eax, r8d
    ret
```

**AT&T (GAS) reading lens.** Source comes first, registers carry `%`, and the size is a suffix. `cmp` still means "second operand minus first".

| Intel | AT&T |
| --- | --- |
| `mov esi, [ebp+8]` | `movl 8(%ebp), %esi` |
| `movzx edx, byte [esi]` | `movzbl (%esi), %edx` |
| `cmp eax, edx` | `cmpl %edx, %eax` (still computes EAX − EDX) |
| `cmova eax, edx` | `cmova %edx, %eax` |
| `mov ecx, esi` (x86-64) | `movl %esi, %ecx` |
| `movzx r8d, byte [rdi]` | `movzbl (%rdi), %r8d` |
| `push ebp` | `pushl %ebp` (`pushq %rbp` in 64-bit) |

#### The harness (stage G): `harness.c`, `other.c`, `dirty64.asm`

```c
/* harness.c */
#include <stdint.h>
#include <stdio.h>

uint32_t sum_clamp(const uint8_t *buf, uint32_t n, uint32_t cap);
uint32_t other_caller(const uint8_t *buf, uint32_t n);
#if defined(__x86_64__)
uint32_t call_dirty(const uint8_t *buf);
#endif

static int failures = 0;
static void expect(const char *name, uint32_t got, uint32_t want) {
    if (got != want) { printf("FAIL %s: got %u want %u\n", name, got, want); failures++; }
    else             { printf("ok   %s\n", name); }
}

int main(void) {
    uint8_t a[4] = {1, 2, 3, 250};
    uint8_t b[3] = {255, 255, 255};
    expect("empty",       sum_clamp(a, 0, 100), 0);
    expect("small",       sum_clamp(a, 3, 100), 6);
    expect("clamped",     sum_clamp(a, 4, 100), 100);
    expect("exact cap",   sum_clamp(a, 3, 6),   6);
    expect("high bytes",  sum_clamp(b, 3, 1000), 765);
    expect("other caller", other_caller(a, 4), 113);   /* 100 + (4*3+1) */
#if defined(__x86_64__)
    expect("dirty upper half", call_dirty(a), 100);
#endif
    return failures != 0;
}
```

```c
/* other.c: a caller whose own values must survive the call */
#include <stdint.h>
uint32_t sum_clamp(const uint8_t *buf, uint32_t n, uint32_t cap);

__attribute__((noinline))
uint32_t other_caller(const uint8_t *buf, uint32_t n) {
    uint32_t keep = n * 3 + 1;                 /* needed after the call */
    uint32_t s = sum_clamp(buf, n, 100);
    return s + keep;
}
```

```nasm
; dirty64.asm: a legal x86-64 caller with garbage in RSI[63:32]
extern sum_clamp
global call_dirty
section .text
call_dirty:                   ; uint32_t call_dirty(const uint8_t *buf): RDI already = buf
    mov   rsi, 0xFFFFFFFF00000004   ; n = 4 in ESI; upper half is junk (allowed)
    mov   edx, 100                  ; cap
    sub   rsp, 8                    ; entry RSP = 8 mod 16 -> now 0 mod 16 before CALL
    call  sum_clamp
    add   rsp, 8
    ret
section .note.GNU-stack noalloc noexec nowrite progbits
```

**Build and run (x86-32; needs the 32-bit gcc libraries in your VM):**

```
nasm -f elf32 sum32.asm -o sum32.o
gcc -m32 -no-pie -O1 -g harness.c other.c sum32.o -o h32
./h32; echo $?
```

**Build and run (x86-64):**

```
nasm -f elf64 sum64.asm -o sum64.o
nasm -f elf64 dirty64.asm -o dirty64.o
gcc -no-pie -O1 -g harness.c other.c sum64.o dirty64.o -o h64
./h64; echo $?
```

Every printed line should begin with `ok`, and the exit status should be 0. `-O1` asks gcc to keep values in registers where it can, which is what makes `other_caller` a useful second caller.

To see which callee-saved registers `other_caller` actually relies on, do not guess. Look:

```
objdump -d -M intel --disassemble=other_caller h32
```

[Inference] gcc typically holds `keep` or `n` in EBX or ESI across the call, but which register it picks is the compiler's choice.

#### Audit with GDB at entry and at `ret` (stage H)

First find the `ret` address, then compare entry and exit states:

```
objdump -d -M intel --disassemble=sum_clamp h32 | grep ret
gdb -q ./h32
(gdb) set disassembly-flavor intel
(gdb) break *sum_clamp
(gdb) break *0xADDRESS_OF_RET_FROM_OBJDUMP
(gdb) run
(gdb) info registers esp ebp ebx esi edi
(gdb) p $eflags
(gdb) p/x (int)$esp & 0xf
(gdb) x/wx $esp
(gdb) continue
(gdb) info registers esp ebp ebx esi edi
(gdb) p $eflags
```

Use `break *sum_clamp` (the exact entry address). A plain `break sum_clamp` may skip the `push ebp; mov ebp, esp` prologue. For x86-64, use `rsp rbp rbx r12 r13 r14 r15`, `(long)$rsp`, and `x/gx $rsp`.

Compare against the checklist:

- **P:** every callee-saved register is identical at the two stops.
- **D:** `DF` is absent from the printed flag list at both stops (it is listed only when set).
- **S:** ESP at the `ret` stop equals ESP at entry, and `x/wx $esp` still shows the same return address.
- **A:** at entry, `& 0xf` should be 12 on x86-32 and 8 on x86-64. This is the arithmetic you start from if you ever add a call.
- **R:** EAX holds the answer.

> [!question] Predict, run, compare  
> Delete the `push esi` and `pop esi` lines from `sum32.asm`, rebuild, and rerun `./h32`. Before running: can you tell, from the routine alone, whether the harness will still print all `ok`? What will the GDB entry/`ret` comparison show *regardless* of the harness result?

> [!check]- Answer & Why  
> You **cannot** tell from the routine. The harness passes or fails depending on whether `main` or `other_caller` happens to keep a live value in ESI across the call. That is exactly why "the caller doesn't seem to use it" is not a safe argument: the answer changes with the caller and the compiler.
>
> The GDB comparison is deterministic: ESI at `ret` equals `buf` + `n` (the final pointer), not its entry value S₀, so the **P** check fails every time. (The stack still balances, because the `push` and `pop` pair is gone symmetrically, so **S** passes. One checklist item can fail while the others pass.)

---

### Faded Example

Spec: `int32_t max_i32(const int32_t *v, uint32_t n)` returns the largest *signed* element. Precondition: $n \ge 1$. Target: x86-64 System V. Fill in the four blanks, then answer the PDSAR question.

```nasm
; RDI = v, ESI = n (upper half unspecified) -> EAX
global max_i32
section .text
max_i32:
    mov   eax, [rdi]            ; best = v[0]
    mov   ecx, ____1____        ; index of the next element to examine
.top:
    cmp   ecx, esi              ; i vs n  (both uint32_t)
    ____2____ .done             ; leave when i >= n
    mov   edx, [rdi + rcx*____3____]   ; v[i]
    cmp   edx, eax
    ____4____ eax, edx          ; if v[i] > best then best = v[i]
    inc   ecx
    jmp   .top
.done:
    ret
section .note.GNU-stack noalloc noexec nowrite progbits
```

Harness lines to add to a `main` (declare the prototype first):

```c
int32_t m[3] = {3, -1, 2};
int32_t t[4] = {-7, -2, -9, -300};
/* expect max_i32(m,3) == 3, max_i32(t,4) == -2, max_i32(t,1) == -7 */
```

Then answer: **Does this routine need to save any register, and what does RCX's upper half look like at `.top`?**

> [!question] Fill the blanks, then check  
> Choose values for blanks 1–4 and answer the PDSAR question before opening the key.

> [!check]- Answer & Why
>
> 1. **`1`**: `v[0]` is already in EAX, so the scan starts at index 1.
> 2. **`jae`**: `i` and `n` are `uint32_t`, so this is an unsigned comparison (CF test). Signed `jge` would break for values with the top bit set.
> 3. **`4`**: each `int32_t` is 4 bytes, and the scale must be 1, 2, 4, or 8.
> 4. **`cmovg`**: the *data* are signed. With `cmova`, the test `{3, -1, 2}` would pick −1 (0xFFFFFFFF is the largest unsigned value) and fail. This is the same CMP with a different condition code depending on the data's type.
>
> **PDSAR:** a leaf using only RAX, RCX, RDX scratch, so there is nothing to save (P), no string instructions (D), no stack use (S), no calls (A), and the result is in EAX (R). RCX's upper half is zero because `mov ecx, 1` and `inc ecx` are 32-bit writes. `[rdi + rcx*4]` is therefore safe even though ESI's upper bits were never trusted. With $n = 1$: `cmp 1, 1` sets CF=0, `jae` is taken, and `v[0]` is returned.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | Fix |
| --- | --- | --- |
| Arguments are floating-point values, structs passed by value, or more than six integers (x86-64) | This unit's register map does not cover them | Floats arrive in chapter 7. Extra integers go on the stack in 8-byte slots above the return address. |
| Your routine calls another function | **A**: RSP ≡ 8 (mod 16) at entry, so a call made without adjusting faults on aligned instructions inside libc | `sub rsp, 8` (or an extra `push`) before the `call`; x86-32 equivalent likewise. Recheck **S** after adding it. |
| You use the string instructions (`rep movsb` and similar) | **D**: if you ever executed `STD`, the next caller's string code runs backwards | `CLD` before use and leave DF clear on exit. |
| You assume a narrow argument's upper bits are clean | Works with gcc, fails with an unusual caller (our `call_dirty`) | Read `esi`, `edx`, `dl` (the meaningful part), never the full register. |
| You use RDI or RSI after porting to Windows x64 | They are callee-saved there but scratch in System V | Save them, or pick RAX, RCX, RDX, R8–R11. |
| You write `ret` where the convention says `ret N` (stdcall, fastcall) | The caller's stack is off by N bytes after the call | Match the convention's cleanup rule in the argument map. |
| You use the red zone and then call something | The `call` pushes into your data | Red zone is for leaf routines only, in System V only. |
| The harness is all green | Only means the harness's callers got correct results | Always finish with the GDB entry/`ret` comparison and `call_dirty` or an equivalent. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Write, assemble, and test the following on **x86-32 cdecl** with no starter code:
>
> `uint32_t count_byte(const uint8_t *buf, uint32_t n, uint8_t target);`
>
> Return how many of the `n` bytes equal `target`. `n == 0` returns 0.
>
> Follow the workflow: write the argument map and register plan *first*, then the body. Add these lines to a harness `main`, build with `nasm -f elf32` and `gcc -m32 -no-pie`, and audit with GDB at entry and `ret`.
>
> 
>
```c
uint8_t d[6] = {7, 0, 7, 255, 7, 128};
/* count_byte(d,6,7)==3  count_byte(d,6,0)==1  count_byte(d,6,255)==1  count_byte(d,0,7)==0 */
```
>
> **Transfer:** (a) Which registers does the x86-64 System V version use for each argument, and does it need any saves? (b) Give the Windows x64 argument map and say whether using RDI or RSI would be allowed. (c) Why is reading `target` as `mov dl, [ebp+16]` safer than `mov edx, [ebp+16]` followed by a 32-bit compare?

> [!check]- Answer & Why  
> **Argument map:** `buf` at `[ebp+8]`, `n` at `[ebp+12]`, `target` in the 4-byte slot at `[ebp+16]`, result in EAX. **Register plan:** we need a pointer, a counter, a count, and the target byte. EAX, ECX, EDX give three scratch registers, so ESI holds the pointer and must be saved.
>
> 
>
```nasm
global count_byte
section .text
count_byte:
    push  ebp
    mov   ebp, esp
    push  esi                 ; callee-saved, and we use it
    mov   esi, [ebp+8]        ; buf
    mov   ecx, [ebp+12]       ; n
    mov   dl,  [ebp+16]       ; target: the low byte of its 4-byte slot (little-endian)
    xor   eax, eax            ; count = 0
    test  ecx, ecx
    jz    .done
.loop:
    cmp   [esi], dl           ; byte compare; size comes from DL; one memory operand
    jne   .skip               ; flags still come from this cmp
    inc   eax
.skip:
    inc   esi
    dec   ecx
    jnz   .loop
.done:
    pop   esi
    pop   ebp
    ret
section .note.GNU-stack noalloc noexec nowrite progbits
```
>
> **Audit:** ESI is restored (P), no string instructions (D), ESP at `ret` equals ESP at entry (S), leaf (A), EAX holds the count (R). `cmp [esi], dl` is an equality test, so `jne` is the right family. Do not put `inc esi` between the `cmp` and the `jne`, because `inc` rewrites ZF and the branch would test the wrong thing.
>
> **(a)** System V: RDI = `buf`, ESI = `n`, DL = `target` (only the low byte of EDX is meaningful). `mov ecx, esi` zero-extends, `cmp [rdi], dl` compares, and `rax` counts. Everything used is scratch, so no saves are needed.
>
> **(b)** Windows x64: `buf` in RCX, `n` in EDX, `target` in R8B. Because `target` now arrives in R8B, you cannot recycle EDX for the byte after copying `n` elsewhere, so you move `n` to R9D first. RDI and RSI are callee-saved on Windows, so using them requires `push` and `pop` (or frame slots). Using RAX, RCX, RDX, R8, R9 needs nothing.
>
> **(c)** For a narrow argument the ABI guarantees only the low bits. A caller built by another compiler may leave junk in bits 31:8 of the slot, so a 32-bit read and compare could mismatch for a correct byte. `mov dl, [ebp+16]` reads exactly the lowest-addressed byte of the slot, which on little-endian is the low byte, so it is correct for any conformant caller.

---

### Retention Anchors

**Decision triggers**

- Writing any routine: **spec → prototype → argument map → register plan → body**, in that order, before the first instruction.
- Count live values against scratch registers *before* writing code. If you run out of scratch registers, you will have to save callee-saved ones.
- Reading a narrow (`uint32_t`, `uint8_t`) argument on x86-64: read the 32-bit or 8-bit register, never the 64-bit one. Prefer `mov r32, r32`, which also zero-extends.
- Choosing a conditional: look at the *data's type*. Unsigned uses `ja/jae/jb/cmova`, signed uses `jg/jl/cmovg`. The CMP is identical.

**Invariants (check by hand and in GDB)**

- Every callee-saved register at `ret` equals its value at entry. ESP/RSP at `ret` equals its value at entry. DF is clear. The result is in EAX/RAX.
- If you call anything, RSP ≡ 0 (mod 16) right before the `call`.
- Always pair pushes and pops in last-in-first-out order.

**Common error traps**

- "My harness passes, so it's conformant." It only proves the callers you wrote are happy. Run the second caller (`other_caller`, `call_dirty`) and the entry/`ret` comparison.
- "The caller doesn't use ESI/RBX." You cannot see every caller. Save what you touch.
- An empty-input case: a `dec`/`jnz` loop with a zero counter runs $2^{32}$ times. Guard with `test`/`jz`.
- Clobbering flags between a `cmp` and its `jcc`.
- Porting between ABIs by renaming registers only. Windows x64 changes which registers are scratch (RDI, RSI) and reserves shadow space.
- Using a plain `break sum_clamp` and missing the prologue. Use `break *sum_clamp` to stop at the true entry.
