## Windows x64 Contrast: Shadow Space and a Different Preserved Set

### Advance Organizer

**Where you are.** You can already read a C prototype and place each argument by the System V AMD64 rules (ch06.it04). Those rules put integer arguments in `RDI, RSI, RDX, RCX, R8, R9` and promise that `RBX, RBP, R12-R15` survive a call. The previous unit (ch06.it05) added that `RSP` must be 0 mod 16 just before every `CALL`, and that Linux leaf functions may use the 128-byte red zone below `RSP`.

**The problem this unit solves.** Windows x64 uses the same CPU and the same 16 alignment rule, but its contract differs in three ways. These are the three ideas you will learn here:

1. **Argument registers and shadow space.** The first four integer or pointer arguments go in `RCX, RDX, R8, R9`. The caller must also reserve **32 bytes of shadow space** (also called *home space*) on the stack, always, even for a call with one argument.
2. **A different preserved set.** `RDI` and `RSI` become **callee-saved** (Microsoft says *non-volatile*; *volatile* means caller-saved). `XMM6-XMM15` are preserved too. These are vector registers covered in a later chapter, so for now they are just names on the list. There is **no red zone**.
3. **One convention, LLP64 sizes.** x64 has no `cdecl`/`stdcall`/`fastcall` split. The caller always cleans up. `long` is 4 bytes, not 8.

**Safety rule for this unit.** Windows code is only assembled here, with `nasm -f win64`, to check syntax. You never link or run it in the Linux VM. Assembling cleanly proves only that the syntax is valid. It says nothing about whether the ABI was obeyed, and checking that is your job.

> [!question] Entry Prediction  
> A Windows x64 caller runs exactly `mov ecx, 7` / `call f` / `ret`. It makes no `sub rsp, ...` first, so it reserved no shadow space. Its own return address is at `[rsp]` when it executes `call f`. Function `f` begins with `mov [rsp + 8], rcx`, which is legal because that slot is its home slot for argument 1.
>
> Whose memory does `f` overwrite, and what happens when the caller later executes its `ret`?
>
> > [!check]- Answer & Why  
> > `CALL` pushes `f`'s return address, so inside `f` the stack pointer is the caller's old `RSP` minus 8. Therefore `f`'s `[rsp + 8]` is the caller's old `[rsp]`, which is **the caller's own return address**. `f` overwrites it with 7. When the caller executes `ret`, it pops `7` into `RIP` and the program jumps to address 7 and faults.
> >
> > The shadow space exists to prevent exactly this. The callee is *allowed* to write the 32 bytes above its return address without checking anything, so the caller must always own that memory.

### Concrete-to-Abstract Model

#### Step 1: One routine, two ABIs (grounded case)

The C prototype is `int add5(int a, int b, int c, int d, int e);`. In both ABIs `int` is 4 bytes, so each argument is a 32-bit value in the low half of its register or slot.

**Linux System V version.** This runs standalone, so you can predict-run-compare.

```nasm
; add5_sysv.asm - Linux x86-64, System V
global _start

section .text
add5:                       ; int add5(int a, int b, int c, int d, int e)
    mov  eax, edi           ; a
    add  eax, esi           ; + b
    add  eax, edx           ; + c
    add  eax, ecx           ; + d
    add  eax, r8d           ; + e   (arg 5 still fits in a register)
    ret

_start:
    mov  edi, 1
    mov  esi, 2
    mov  edx, 3
    mov  ecx, 4
    mov  r8d, 5
    call add5               ; RSP is 16-aligned at process entry, so the CALL boundary is aligned
    mov  edi, eax           ; exit status = sum
    mov  eax, 60            ; exit
    syscall
```

```bash
nasm -f elf64 add5_sysv.asm -o add5_sysv.o
ld add5_sysv.o -o add5_sysv
./add5_sysv; echo $?
```

Hand prediction: $1+2+3+4+5 = 15$, so `echo $?` should print `15`. Compare your prediction with what the terminal prints.

**Windows x64 version.** This is object-only.

```nasm
; add5_win.asm - Windows x64. Assemble to an object ONLY; never run.
global add5

section .text
add5:                       ; int add5(int a, int b, int c, int d, int e)
    mov  eax, ecx           ; a = arg 1 in RCX
    add  eax, edx           ; b = arg 2 in RDX
    add  eax, r8d           ; c = arg 3 in R8
    add  eax, r9d           ; d = arg 4 in R9
    add  eax, [rsp + 40]    ; e = arg 5: 8 (return address) + 32 (shadow) = 40 bytes up
    ret
```

```bash
nasm -f win64 add5_win.asm -o add5_win.obj
objdump -d -M intel add5_win.obj
```

`nasm` should finish silently and create the `.obj` file. The `objdump` line only works if your binutils build understands the Windows COFF object format. If it reports an unrecognized format, skip it.

#### Step 2: The stack at the callee's first instruction

At the first instruction of a Windows x64 callee, the stack looks like this:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" font-family="monospace" font-size="13" fill="currentColor">  
<title>Windows x64 stack at callee entry, 5-argument call (svg_diagram)</title>  
<text x="170" y="18">higher addresses ▲</text>  
<rect x="170" y="30" width="280" height="36" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="160" y="53" text-anchor="end">[rsp+48]</text>  
<text x="310" y="53" text-anchor="middle">arg 6 (only if present)</text>  
<rect x="170" y="66" width="280" height="36" fill="none" stroke="currentColor" />  
<text x="160" y="89" text-anchor="end">[rsp+40]</text>  
<text x="310" y="89" text-anchor="middle">arg 5 (e)</text>  
<rect x="170" y="102" width="280" height="36" fill="none" stroke="currentColor" />  
<text x="160" y="125" text-anchor="end">[rsp+32]</text>  
<text x="310" y="125" text-anchor="middle">home slot for R9 (arg 4)</text>  
<rect x="170" y="138" width="280" height="36" fill="none" stroke="currentColor" />  
<text x="160" y="161" text-anchor="end">[rsp+24]</text>  
<text x="310" y="161" text-anchor="middle">home slot for R8 (arg 3)</text>  
<rect x="170" y="174" width="280" height="36" fill="none" stroke="currentColor" />  
<text x="160" y="197" text-anchor="end">[rsp+16]</text>  
<text x="310" y="197" text-anchor="middle">home slot for RDX (arg 2)</text>  
<rect x="170" y="210" width="280" height="36" fill="none" stroke="currentColor" />  
<text x="160" y="233" text-anchor="end">[rsp+8]</text>  
<text x="310" y="233" text-anchor="middle">home slot for RCX (arg 1)</text>  
<rect x="170" y="246" width="280" height="36" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="160" y="269" text-anchor="end">[rsp+0]</text>  
<text x="310" y="269" text-anchor="middle">return address</text>  
<line x1="462" y1="102" x2="462" y2="246" stroke="currentColor" />  
<line x1="455" y1="102" x2="462" y2="102" stroke="currentColor" />  
<line x1="455" y1="246" x2="462" y2="246" stroke="currentColor" />  
<text x="472" y="165">32 bytes of</text>  
<text x="472" y="181">shadow space</text>  
<text x="472" y="197">(caller allocates)</text>  
<text x="462" y="268">◀ RSP at entry</text>  
<text x="170" y="303">lower addresses ▼ (stack grows this way)</text>  
</svg>

The home slot for argument $k$ sits at `[rsp + 8k]` for $k = 1..4$. Argument 5 and every later one sit above the shadow space, starting at `[rsp + 40]`, in 8-byte slots. A 4-byte `int` occupies the low half of its slot, because x86 is little-endian. The upper half is unspecified, which is the same warning you saw for narrow arguments in System V.

#### Step 3: Four conventions side by side

| Item | x86-32 `cdecl` | x86-32 `fastcall` (Win32) | x86-64 System V | **Windows x64** |
| --- | --- | --- | --- | --- |
| Args 1-2 | stack | ECX, EDX | RDI, RSI | **RCX, RDX** |
| Args 3-4 | stack | stack | RDX, RCX | **R8, R9** |
| Args 5-6 | stack | stack | R8, R9 | **stack (`[rsp+40]`, `[rsp+48]` at entry)** |
| Stack cleanup | caller (`add esp, N`) | callee (`ret N`) | caller | **caller always, no `ret N`** |
| Reserved by caller | nothing extra | nothing extra | nothing extra | **32-byte shadow space** |
| `long` / pointer size | 4 / 4 | 4 / 4 | 8 / 8 | **4 / 8** |
| Red zone | n/a | n/a | 128 bytes (leaf) | **none** |

Notice that `ECX, EDX` from 32-bit `fastcall` reappear as the first two registers on Windows x64. The idea of register arguments grew from two registers to four, and callee cleanup (`stdcall`/`fastcall`) disappeared.

#### Step 4: The invariant

> At every Windows x64 call, the caller owns the 32 bytes above the return address. Integer and pointer arguments are placed **by position**: slots 1-4 in `RCX, RDX, R8, R9`, slots 5 and up on the stack above the shadow space. `RSP` is 0 mod 16 just before `CALL`. The callee must restore `RBX, RBP, RDI, RSI, R12-R15` (and `XMM6-XMM15`). It must also not use memory below `RSP`.

**Stack arithmetic for a caller.** A caller was itself called, so on entry its `RSP` is $\equiv 8 \pmod{16}$. To make a 5-argument call it needs 32 bytes of shadow plus 8 bytes for argument 5, which is 40 bytes. Subtracting 40 gives $8 - 40 = -32 \equiv 0 \pmod{16}$, which is aligned:

```nasm
caller:                      ; Windows x64
    sub  rsp, 40             ; 32 shadow + 8 for arg 5; also restores 16-byte alignment
    mov  ecx, 1
    mov  edx, 2
    mov  r8d, 3
    mov  r9d, 4
    mov  dword [rsp + 32], 5 ; arg 5 sits just above the 32 shadow bytes
    call add5                ; callee sees arg 5 at [rsp + 40] after CALL pushes 8 bytes
    add  rsp, 40             ; caller reclaims everything
    ret
```

**AT&T (GAS) reading lens.** Operand order flips and sizes become suffixes. The ABI does not care about syntax.

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `mov eax, ecx` | `movl %ecx, %eax` |
| `add eax, [rsp + 40]` | `addl 40(%rsp), %eax` |
| `mov dword [rsp + 32], 5` | `movl $5, 32(%rsp)` |
| `sub rsp, 40` | `subq $40, %rsp` |
| `movsxd rdx, edx` | `movslq %edx, %rdx` |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: translating a System V routine to Windows x64

The C prototype is `void copy_bytes(char *dst, const char *src, size_t n);`. Every type is the same size on both platforms except that this unit's point is *where* they travel. The routine uses `rep movsb`, whose implicit operands are `RSI` (source), `RDI` (destination), and `RCX` (count).

**System V version.** The arguments already sit in `RDI` (`dst`), `RSI` (`src`), and `RDX` (`n`):

```nasm
copy_bytes:                 ; Linux System V
    mov  rcx, rdx           ; count -> RCX for rep
    rep  movsb              ; copy; DF is clear at entry by ABI rule
    ret
```

**Windows x64 translation, step by step.**

1. **Map the arguments by position.** `dst` is argument 1, so it is in `RCX`. `src` is in `RDX`. `n` is in `R8`.
2. **Find the conflict.** `rep movsb` demands `RDI`, `RSI`, `RCX`, and the incoming `RCX` and `RDX` hold other data. The rotation order matters: write `RDI` from `RCX` *before* `RCX` is overwritten with the count.
3. **Check the preserved set.** On Windows, `RDI` and `RSI` are callee-saved, and this routine overwrites both. It must save and restore them.
4. **Choose a parking spot.** The routine makes no calls, so nothing can disturb `R10` and `R11`. They are volatile (scratch) on Windows and are not argument registers, so they are free. A `push`/`pop` pair would also work, as long as the stack ends balanced before `ret`.
5. **Return convention.** The function returns `void`, so `RAX` is untouched.

```nasm
; copy_win.asm - Windows x64, object only
global copy_bytes

section .text
copy_bytes:                 ; void copy_bytes(char *dst, const char *src, size_t n)
    mov  r10, rdi           ; save caller's RDI (non-volatile on Windows)
    mov  r11, rsi           ; save caller's RSI
    mov  rdi, rcx           ; dst  (arg 1)
    mov  rsi, rdx           ; src  (arg 2)
    mov  rcx, r8            ; n    (arg 3) - RCX overwritten only after it was read
    rep  movsb
    mov  rdi, r10           ; restore
    mov  rsi, r11
    ret
```

```bash
nasm -f elf64 copy_sysv.asm -o copy_sysv.o      # System V source, syntax check
nasm -f win64 copy_win.asm  -o copy_win.obj     # Windows source, syntax check only
```

**Stack-balance audit.** `RSP` was never changed, so `RSP` at `ret` equals `RSP` at entry.

**Real-world note.** Real Windows functions that move `RSP` are also described to the operating system by separate *unwind metadata*. We do not author that here, because these exercises are syntax-only objects. A leaf routine that never touches `RSP`, like this one, needs none.

#### Faded step

Here is a System V routine. In C, `long` is 8 bytes on Linux x86-64.

```nasm
sum_ints:                    ; Linux: long sum_ints(const int *p, long n)
    xor  eax, eax
    test rsi, rsi
    jle  .done               ; n <= 0
.loop:
    movsxd rdx, dword [rdi]
    add  rax, rdx
    add  rdi, 4
    dec  rsi
    jnz  .loop
.done:
    ret
```

Translate it to Windows x64 for the **same C prototype**, filling each `____`:

```nasm
sum_ints:                    ; Windows x64
    xor  eax, eax
    test ____, ____          ; which register holds n, at what width?
    jle  .done
.loop:
    add  eax, [____]         ; which register holds p?
    add  ____, 4
    dec  ____
    jnz  .loop
.done:
    ret
```

> [!question] Fill the blanks  
> Which register and width hold `n`, which register holds `p`, and why does the Windows version need no `movsxd`?
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```nasm
> > test edx, edx
> > add  eax, [rcx]
> > add  rcx, 4
> > dec  edx
> > ```
> >
> > - `p` is argument 1, so it is in `RCX`. `n` is argument 2, so it is in `RDX`. On Windows (LLP64) `long` is **4 bytes**, so `n` arrives only as `EDX`. The upper 32 bits of `RDX` are unspecified, so testing `RDX` would read garbage.
> > - The return type `long` is also 4 bytes, so the accumulator is `EAX` and the sum wraps mod $2^{32}$, exactly as C `long` does on Windows. No `movsxd` is needed because every operation is 32-bit.
> > - The routine uses only `RAX, RCX, RDX`, all volatile, so nothing needs saving.
> >
> > The lesson is that a translation preserves the **C contract**, not the machine code. The 64-bit sum on Linux and the 32-bit wrapped sum on Windows differ only because the C types differ.

#### Misconception repair

**Misconception 1: "Windows passes the first argument in RDI, like Linux."**

Suppose a programmer keeps the System V body `mov eax, edi` / `add eax, esi` / `ret` for a function `int f(int a, int b)` but compiles it for Windows. The caller does `mov ecx, 7`, `mov edx, 2`, `call f`. The values below for `RDI` and `RSI` are illustrative leftovers from earlier code.

| Register | Value at callee entry | Role on Windows |
| --- | --- | --- |
| `RCX` | 7 | arg 1 (`a`) |
| `RDX` | 2 | arg 2 (`b`) |
| `RDI` | 0x1000 (leftover) | **not an argument** |
| `RSI` | 0x20 (leftover) | **not an argument** |

The callee returns $\text{0x1000} + \text{0x20} = \text{0x1020}$ instead of 9. The CPU cannot warn you, because both ABIs are just agreements. Rule: on Windows, count positions, not register names, so slot 1 is `RCX`.

**Misconception 2: "RDI and RSI are scratch registers on Windows, as on Linux."**

Take the correct argument mapping from the worked example but forget the save/restore, so the body is `mov rdi, rcx` / `mov rsi, rdx` / `mov rcx, r8` / `rep movsb` / `ret`. A Windows caller legitimately keeps a loop pointer in `RDI`, because its ABI guarantees callees preserve it.

| Moment | `RDI` | `RSI` | `RCX` |
| --- | --- | --- | --- |
| Before call (caller's own pointer in `RDI`) | 0x5000 | caller's value | `dst` = 0x2000 |
| Inside callee after args moved | 0x2000 | 0x3000 | 16 |
| After `rep movsb` (DF clear, 16 bytes) | 0x2010 | 0x3010 | 0 |
| Caller resumes | **0x2010** (expected 0x5000) | **0x3010** | scratch anyway |

The caller's pointer is silently destroyed. The same code is *correct* on Linux, where `RDI` and `RSI` are caller-saved. This is why you audit the preserved set separately for each target. Passing the assembler is not evidence.

### Exit Check (Production & Transfer)

> [!question] Check 1: Causal explanation  
> Why must a Windows x64 caller reserve 32 bytes of shadow space even when it passes only **one** argument, and even when it knows the callee never uses it?
>
> > [!check]- Answer & Why  
> > The shadow space is a promise made to *every* callee, not to this one. A callee may write its register arguments into `[rsp+8]` through `[rsp+32]` without any check, and the callee may be separately built code the caller knows nothing about. The caller must therefore own those bytes so such a write cannot land on its own locals or return address, as in the entry prediction. The position of stack arguments (`[rsp+40]` and up) is also fixed by the existence of those 32 bytes, so a callee can address them without knowing how many arguments the caller used.

> [!question] Check 2: Novel application  
> Consider the prototype `int mix(int a, long b, long long c, char *d, int e, int f);`. For **Windows x64**, state where each argument and its width go (register, or `[rsp+k]` at callee entry). Then state the smallest `sub rsp, N` a caller with no other locals can use, given that its own `RSP` is $\equiv 8 \pmod{16}$ on entry. Finally, do the same assignment for **System V** and say how much stack the caller needs.
>
> > [!check]- Answer & Why  
> > **Windows x64:**
> >
> > - `a` is `ECX` (4 bytes).
> > - `b` is `EDX`, because `long` is 4 bytes under LLP64.
> > - `c` is `R8`, because `long long` is 8 bytes.
> > - `d` is `R9` (a pointer, 8 bytes).
> > - `e` is the dword at `[rsp+40]`.
> > - `f` is the dword at `[rsp+48]`.
> >
> > The caller needs $32 + 16 = 48$ bytes. But $8 - 48 = -40 \equiv 8 \pmod{16}$, which is misaligned. Subtracting 56 gives $8 - 56 = -48 \equiv 0 \pmod{16}$. So `sub rsp, 56`, store `e` at `[rsp+32]` and `f` at `[rsp+40]`, and leave `[rsp+48..55]` as padding.
> >
> > **System V:**
> >
> > - `a` is `EDI`.
> > - `b` is `RSI`, the full 64 bits, because `long` is 8 bytes under LP64.
> > - `c` is `RDX`.
> > - `d` is `RCX`.
> > - `e` is `R8D`.
> > - `f` is `R9D`.
> >
> > Six register arguments means **no** stack arguments. The caller needs only 8 bytes of alignment padding (for example `sub rsp, 8`).

### Retention Anchors

**Core primitives**

- Windows x64 integer/pointer argument registers, in order: `RCX, RDX, R8, R9`, then stack slots of 8 bytes each.
- Shadow space: 32 bytes, caller-allocated, directly above the return address. At callee entry it spans `[rsp+8]` to `[rsp+39]`, and argument 5 is at `[rsp+40]`.
- Windows callee-saved set: `RBX, RBP, RDI, RSI, R12-R15, XMM6-XMM15`. Scratch: `RAX, RCX, RDX, R8-R11`.
- Sizes (LLP64): `int` 4, `long` 4, `long long` 8, pointer 8. Return value in `RAX` (or `EAX` for 4-byte types).

**Causal edges**

- The callee may spill to home slots without checking, so the caller must always allocate them, or the spill hits the caller's own frame.
- `RDI`/`RSI` are preserved on Windows, so a routine using `rep movsb` must save them. Parking them in unused volatile registers is valid for a call-free routine.
- `long` is 4 bytes on Windows, so a translated routine uses `EDX`/`EAX` where the Linux version used `RSI`/`RAX`.
- The caller starts at $\equiv 8 \pmod{16}$ on entry, so shadow plus stack arguments plus any padding must total a value that returns `RSP` to 0 mod 16 before `CALL`.

**Boundary conditions**

- No red zone on Windows: use registers, the home slots, or an explicit `sub rsp, N` instead of `[rsp-8]`.
- There is no `stdcall`/`fastcall` split on x64 and no `ret N`. The caller cleans up.
- `nasm -f win64` checks syntax only. The hand audit of argument slots, preserved registers, alignment, and stack balance is what establishes conformance.
