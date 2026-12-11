## Stack Alignment and the Red Zone

### Advance Organizer

You already know how to build a frame (`push rbp` / `mov rbp, rsp` / `sub rsp, N`, from ch05.it03) and how System V x86-64 passes arguments in `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`, with `RBX`, `RBP`, `R12`–`R15` preserved (ch06.it04). Those rules say what goes in registers. They say nothing about where `RSP` must point when you execute `call`. This unit adds that missing rule.

Two problems come up:

- **Alignment.** An address is *16-byte aligned* when it is divisible by 16. Since 16 = `0x10`, that means its **lowest hex digit is `0`**. Code produced by compilers assumes the stack is aligned at one agreed moment: just before every `call`. If your hand-written routine breaks that agreement, a library routine that works fine for compiled code can crash for no visible reason.
- **Free scratch space.** On System V x86-64 only, a *leaf function* (one that never executes `call`) may use the 128 bytes just below `RSP` without moving `RSP`. This is the *red zone*. The permission is narrow, and misusing it silently corrupts data.

Throughout, "mod 16" means "the remainder after dividing by 16", which is the low hex digit of the address. The unit stays on Linux ELF with `nasm` and `ld`. Windows x64 handles this area differently and is contrasted in ch06.it06. Until then, treat red-zone code as System V only.

> [!question] Entry Prediction  
> At `_start` on x86-64 Linux, `RSP` is a multiple of 16 (its low hex digit is `0`). Your code runs `call probe`. Inside `probe`, the first instruction is `push rbp`.
>
> 1. What is the low hex digit of `RSP` at the **first instruction** of `probe`, before the `push`?
> 2. What is it **after** `push rbp`?
>
> Commit to both digits before opening the answer. Hint: `call` pushes an 8-byte return address, and `push` subtracts 8.

> [!check]- Answer & Why
>
> 1. **`8`.** The caller's `RSP` ended in `0`. `call` subtracts 8 to store the return address, and a number ending in `0` minus 8 ends in `8` (for example `…3f0 − 8 = …3e8`). So at a function's first instruction, `RSP ≡ 8 (mod 16)`.
> 2. **`0`.** `push rbp` subtracts another 8: `…3e8 − 8 = …3e0`.
>
> The common guess, that `RSP` is aligned at entry, is wrong. The ABI makes `RSP` aligned *before* the `call`. The `call` itself then knocks it off by 8, and `push rbp` happens to put it back.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one routine that needs alignment, two callers

The routine `probe` stands in for library code that assumes an aligned stack. It executes `movaps`, a vector instruction that copies 16 bytes at once. A later chapter teaches vector registers (`xmm0`); here you only need to recognise `movaps` as an instruction that **faults if its memory address is not 16-byte aligned**. A fault here arrives as `SIGSEGV` (the OS's "bad memory access" signal).

```nasm
; align_ok.asm  (x86-64 Linux)
; Build: nasm -f elf64 align_ok.asm -o align_ok.o && ld align_ok.o -o align_ok
global _start
section .text

probe:
    push rbp
    mov  rbp, rsp
    sub  rsp, 16            ; 16 bytes of locals
    movaps [rsp], xmm0      ; needs RSP = 0 mod 16
    leave
    ret

_start:                     ; kernel gives RSP = 0 mod 16 here (verify below)
    call probe
    mov  eax, 60            ; exit
    xor  edi, edi
    syscall
```

The misaligned twin, `align_bad.asm`, is identical except for its `_start`:

```nasm
_start:
    sub  rsp, 8             ; the "innocent" extra 8 bytes
    call probe
    add  rsp, 8
    mov  eax, 60
    xor  edi, edi
    syscall
```

**Verify the starting alignment** instead of trusting this text. The System V ABI promises it, so check it in your VM:

```
gdb -q ./align_ok
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) p/x (unsigned long)$rsp & 0xf
```

Your hand trace predicts `0x0`. After assembling `align_ok`, `echo $?` should print `0`.

#### Representational: the trace, step by step

The `RSP` values below are **hand-chosen for illustration**, not output from a run. Only the low hex digit matters.

| Step | Instruction | RSP (aligned caller) | Low digit | Step | RSP (`align_bad`) | Low digit |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | at `_start` | `…3f0` | 0 |  | `…3f0` | 0 |
| 2 | `sub rsp, 8` | (not executed) |  |  | `…3e8` | 8 |
| 3 | `call probe` (−8) | `…3e8` | 8 |  | `…3e0` | 0 |
| 4 | `push rbp` (−8) | `…3e0` | 0 |  | `…3d8` | 8 |
| 5 | `sub rsp, 16` | `…3d0` | 0 |  | `…3c8` | 8 |
| 6 | `movaps [rsp], xmm0` | address `…3d0` ✓ |  |  | address `…3c8` ✗ |  |

Why the cause of the fault is invisible at the fault: the bad address in step 6 was produced by the `sub rsp, 8` in `_start`, five steps earlier.

> [!question] Faded Example 1 (fill in the missing step)  
> Same `probe`, but now a caller does this before the call:
>
> 
>
```nasm
_start:
    push rbx
    push r12
    call probe
```
>
> Starting from `RSP` low digit `0`, what is the low digit at the `call`? Will `probe`'s `movaps` fault? What single instruction, placed where, repairs it?

> [!check]- Answer & Why  
> Two 8-byte pushes subtract 16, so `RSP` is still `0` mod 16 at the `call`. It is aligned, and `movaps` succeeds.
>
> Rule of thumb: pushes that sum to a multiple of 16 change nothing. Alignment breaks when the **total bytes subtracted is an odd multiple of 8**. Here the total is 16, so no repair is needed. With only `push rbx` (8 bytes) the call would be misaligned, and you would add `sub rsp, 8` before it.

#### Abstract: the invariant

> **Rule A (System V x86-64):** at the instant before every `call`, `RSP ≡ 0 (mod 16)`.  
> Equivalent form at function entry: `RSP ≡ 8 (mod 16)`, i.e. `RSP + 8` is aligned (the ABI states it this way).
>
> **Frame budget:** let $T$ be the total bytes subtracted since function entry (pushes, `sub rsp, N`, padding). Entry is $8 \bmod 16$, so the next `call` is aligned exactly when
>
> $$
> T \equiv 8 \pmod{16}.
> $$
>
> One `push rbp` gives $T = 8$, so a function that pushes only `rbp` and has no locals is already aligned. Every further 8 bytes moves $T$ off or back onto the target.

Worked check: `push rbp`, `push rbx` (16 bytes) plus `sub rsp, 24` gives $T = 40 \equiv 8$ ✓.

---

### First-Principles Mechanism & Misconceptions

#### Why one agreed point?

Vector instructions like `movaps` need 16-byte-aligned memory. A compiler placing a 16-byte local at `[rsp+0]` or `[rbp-16]` can only guarantee that address is aligned if it knows `RSP`'s alignment. The ABI therefore picks one universal moment, just before `call`, and every caller promises it. Each callee can then compute its own alignment by arithmetic, as above. The promise is made at the call site because `call` itself changes `RSP` by 8, so the callee can only trust the arithmetic if the caller met the rule.

A useful consequence: after `push rbp; mov rbp, rsp` in a conforming call, `RBP ≡ 0 (mod 16)`. So `[rbp-16]`, `[rbp-32]`, … are aligned addresses, while the return address at `[rbp+8]` is $8 \bmod 16$.

#### x86-32 contrast (same rule, different arithmetic)

Historically the 32-bit i386 System V ABI text promised only 4-byte alignment, but modern GCC and glibc code on 32-bit Linux assumes **16-byte alignment at the `call`**, counted *after* pushing arguments. Treat that as the rule for any code that will call compiler-built routines. The Linux kernel in practice also hands `_start` a 16-byte-aligned `ESP`. Verify with `starti` and `p/x $esp & 0xf` under `ld -m elf_i386`.

|  | x86-32 (`cdecl`, `int 0x80` era) | x86-64 System V |
| --- | --- | --- |
| Return-address slot | 4 bytes | 8 bytes |
| Pointer slot / `push` width | 4 | 8 |
| Aligned point | `ESP ≡ 0` just before `call`, **after** argument pushes | `RSP ≡ 0` just before `call` |
| Mod 16 at first instruction | 12 | 8 |
| After `push ebp` / `push rbp` | 8 | 0 |
| Red zone | none | 128 bytes below `RSP` (leaf use only) |

For example, calling `f(a, b, c)` with three 4-byte arguments pushed from an aligned `ESP` leaves $0 - 12 \equiv 4 \pmod{16}$, so you need `sub esp, 4` **before** the pushes, then `add esp, 16` after the call.

#### AT&T (GAS) lens

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `push rbp` | `pushq %rbp` |
| `sub rsp, 16` | `subq $16, %rsp` |
| `movaps [rsp], xmm0` | `movaps %xmm0, (%rsp)` |
| `mov [rsp-8], rdi` | `movq %rdi, -8(%rsp)` |
| `sub esp, 4` | `subl $4, %esp` |

#### Misconception 1: "RSP is 16-byte aligned at the first instruction of a function"

**Predict.** If it were true, `probe`'s `push rbp` would leave `RSP` at 8 mod 16, and `sub rsp, 16; movaps [rsp], xmm0` would fault on every correct call.

**Refute.** The trace table shows the opposite: `call` subtracts 8 after the caller aligned `RSP`, so entry is $8 \bmod 16$. Aligned entry is exactly the bug in `align_bad`.

**Repair.** Say "aligned **at the CALL**, 8 mod 16 **at entry**." When auditing a routine, always start from the entry value 8 and add the bytes you subtract.

#### The red zone: the legal use

On System V x86-64, the 128 bytes `[rsp-128 … rsp-1]` are reserved for the running function. When the kernel delivers a *signal* (an event that interrupts your code to run a handler routine), it places its data **below** this area, so your scratch data survives.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 300" role="img" aria-labelledby="rz-title" style="max-width:100%;height:auto">  
 <title id="rz-title">(svg_diagram) Red zone: the 128 bytes below RSP, and the CALL return-address slot inside it</title>  
 <text x="40" y="16" font-size="13" fill="currentColor">higher addresses</text>  
 <rect x="40" y="24" width="380" height="52" fill="none" stroke="currentColor" />  
 <text x="56" y="55" font-size="13" fill="currentColor">Caller data, saved registers (in use)</text>  
 <line x1="30" y1="76" x2="430" y2="76" stroke="currentColor" stroke-width="3" />  
 <text x="440" y="81" font-size="13" fill="currentColor">RSP</text>  
 <rect x="40" y="76" width="380" height="132" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
 <text x="56" y="98" font-size="13" fill="currentColor">Red zone: [rsp-128 .. rsp-1]</text>  
 <text x="56" y="116" font-size="12" fill="currentColor">leaf function may store here, no sub rsp needed</text>  
 <rect x="56" y="128" width="348" height="30" fill="none" stroke="currentColor" stroke-width="3" />  
 <text x="66" y="148" font-size="12" fill="currentColor">[rsp-8]: a CALL writes its return address here</text>  
 <text x="56" y="198" font-size="12" fill="currentColor">[rsp-128]: last protected byte</text>  
 <rect x="40" y="208" width="380" height="48" fill="none" stroke="currentColor" />  
 <text x="56" y="236" font-size="13" fill="currentColor">Below rsp-128: signal handlers may write</text>  
 <text x="40" y="280" font-size="13" fill="currentColor">lower addresses</text>  
 <text x="440" y="150" font-size="12" fill="currentColor">non-leaf: CALL</text>  
 <text x="440" y="166" font-size="12" fill="currentColor">overwrites this slot</text>  
</svg>

x86-32 has **no** red zone. On that target, anything below `ESP` may be destroyed at any moment.

---

### Worked Example: the red zone, used correctly

`pair_sum` is a leaf: it contains no `call`.

```nasm
; redzone_ok.asm  (x86-64 Linux)
; Build: nasm -f elf64 redzone_ok.asm -o redzone_ok.o && ld redzone_ok.o -o redzone_ok
global _start
section .text

pair_sum:                   ; long pair_sum(long a /*RDI*/, long b /*RSI*/)
    mov  [rsp-8],  rdi      ; red zone: below RSP, no sub rsp
    mov  [rsp-16], rsi
    mov  rax, [rsp-8]
    add  rax, [rsp-16]
    ret

_start:
    mov  edi, 0x11
    mov  esi, 0x22
    call pair_sum
    mov  edi, eax           ; exit status = sum
    mov  eax, 60
    syscall
```

Hand trace (let `E` be `RSP` inside `pair_sum`, pointing at the return-address slot):

| After | `[E-8]` | `[E-16]` | `RAX` |
| --- | --- | --- | --- |
| `mov [rsp-8], rdi` | `0x11` | old | old |
| `mov [rsp-16], rsi` | `0x11` | `0x22` | old |
| `mov rax, [rsp-8]` | `0x11` | `0x22` | `0x11` |
| `add rax, [rsp-16]` | `0x11` | `0x22` | `0x33` |

Why this is safe: nothing in `pair_sum` writes below `RSP` except your own stores, and `RSP` never moves. Alignment does not matter here either, because there is no `call` to protect. Predict `echo $?` → `51` (that is `0x33`). Then run `gdb ./redzone_ok`, `break *pair_sum+<offset>` after the second store, and compare `x/2gx $rsp-16` with the table.

#### Misconception 2: "any function may keep data in the red zone"

**Predict.** If it were true, this variant would still return `0x33`:

```nasm
pair_sum_bad:
    mov  [rsp-8],  rdi      ; saved in the red zone...
    mov  [rsp-16], rsi
    call helper             ; ...then a call
    mov  rax, [rsp-8]
    add  rax, [rsp-16]
    ret
```

**Refute.** At the `call`, `RSP` is still `E`. `call` stores the return address at `E-8`, which is exactly where `0x11` was saved. After `helper` returns, `[rsp-8]` holds a code address, not `0x11`. Even a callee with its own `push` or locals writes down into the same space. The red zone belongs only to a function that makes **no calls and does not move `RSP` downward**.

**Repair.** A non-leaf function allocates real space, `sub rsp, N`, counted in $T$ under Rule A. A leaf that needs more than 128 bytes must also use `sub rsp, N`.

---

### Contrasting Cases

| Case | Setup | RSP/ESP at the `call` | Verdict |
| --- | --- | --- | --- |
| A (64) | `push rbp`; `mov rbp, rsp`; `sub rsp, 16`; `call g` | $T = 24 \equiv 8$ → aligned | ✓ |
| B (64) | `push rbx`; `push r12`; `call g` (no `sub`) | $T = 16 \equiv 0$ → **misaligned** | ✗ needs `sub rsp, 8` |
| C (32) | `push ebp`; `mov ebp, esp`; `push 2`; `push 1`; `call f` | entry 12, $T = 4 + 8 = 12 \equiv 12$ → **aligned** | ✓ ($12 - 12 = 0$) |
| D (32) | `push ebp`; `mov ebp, esp`; `push 3`; `push 2`; `push 1`; `call f` | $T = 4 + 12 = 16 \equiv 0$, ESP ≡ 12 → **misaligned** | ✗ `sub esp, 12` first |
| E (non-example) | leaf stores to `[rsp-16]`, then `call h` | n/a | ✗ red zone clobbered by `call` |

Cases A and B use the same rule with different byte counts. In 32-bit code, the entry value is 12 and the arguments you push count against $T$. Case E is **not** an alignment bug: its `RSP` may be perfectly aligned, and it still fails because it stores in the red zone and then calls.

---

### Diagnosing Alignment Faults in GDB

When a process dies with `SIGSEGV` and the pointer you used looks valid, check two things: the instruction and `RSP mod 16`.

```
gdb -q ./align_bad
(gdb) set disassembly-flavor intel
(gdb) run
(gdb) x/i $pc
(gdb) p/x (unsigned long)$rsp & 0xf
(gdb) info registers rsp rip
```

- `x/i $pc` should show an aligned vector move such as `movaps` using an `[rsp…]` or `[rbp…]` operand.
- A low digit of `8` at that moment, with an `rsp`-relative operand whose displacement is a multiple of 16, says "misaligned stack", not "bad pointer".
- To find the culprit, work backward: subtract the bytes the routine took since entry, then ask whether entry was $8 \bmod 16$. If not, the **caller** was misaligned at its `call`.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State Rule A in both forms (just before `call`, and at function entry). Then compute $T$ for a frame that does `push rbp`, `push rbx`, `push r12`, `sub rsp, 40` and say whether a `call` inside it is aligned.

> [!check]- Answer & Why  
> Rule A: `RSP ≡ 0 (mod 16)` just before `call`; equivalently `RSP ≡ 8` at function entry, because `call` pushed 8 bytes. $T = 8 + 8 + 8 + 40 = 64 \equiv 0$, but the target is $8$. **Misaligned.** Fix: `sub rsp, 48` gives $T = 72 \equiv 8$ ✓.

> [!question] 2. Discrimination  
> Which of these functions may legally keep its scratch data in the red zone? (a) a leaf that stores two quadwords at `[rsp-8]` and `[rsp-16]`; (b) a function that stores a value at `[rsp-8]` and then calls `helper`; (c) a leaf that needs a 200-byte scratch array.

> [!check]- Answer & Why  
> Only **(a)**. (b) is not a leaf: `call` writes its return address at `[rsp-8]`. (c) exceeds 128 bytes, so it must `sub rsp, N` (for 200 bytes, `N = 208`, or a different size if it is also calling anything). The red zone needs both "no calls" and "fits in 128 bytes".

> [!question] 3. Novel transfer (x86-32 and x86-64)  
> (i) On x86-32, `ESP ≡ 0` at the start of `_start`. You must call `f(a, b, c)` with three 4-byte arguments pushed right to left. How many padding bytes, and where? (ii) On x86-64, a function pushes `rbp`, `rbx`, `r12` and needs 40 bytes of locals. What is the smallest legal `sub rsp, N` with $N \ge 40$ if it later makes a call?

> [!check]- Answer & Why  
> (i) The pushes total 12 bytes, so $0 - 12 \equiv 4$. You need $p + 12 \equiv 0 \pmod{16}$, so **4 bytes**, with `sub esp, 4` **before** the pushes; clean up with `add esp, 16` after the call. (ii) $T = 24 + N \equiv 8 \Rightarrow N \equiv 0 \pmod{16}$, so **`N = 48`** (the first multiple of 16 that is $\ge 40$).

> [!question] 4. Diagnosis from a GDB stop  
> A program stops with `SIGSEGV` at `movaps [rsp+0x10], xmm0`. The function's prologue is `push rbp; mov rbp, rsp; sub rsp, 32`, and `p/x $rsp` at the fault ends in `8`. Is the bug in this function or its caller, and how do you know?

> [!check]- Answer & Why  
> The **caller**. Address $= \text{rsp} + 0x10 \equiv 8 \pmod{16}$, so `movaps` faults. Entry `RSP` was the current value plus $8 + 32 = 40$, giving low digit $(8 + 40) \bmod 16 = 0$, but a conforming entry ends in $8$. So the caller's `RSP` at its `call` was $8 \bmod 16$ rather than $0$. Repair the call site (add or remove 8 bytes of padding), not the callee.

> [!question] 5. Spiral link (ch05.it01 and ch05.it03)  
> Using the frame layout from ch05.it03: after a conforming call and the prologue `push rbp; mov rbp, rsp`, what is `RBP mod 16`? Which of `[rbp-16]`, `[rbp-8]`, `[rbp+8]` is a valid `movaps` target, and what lives at `[rbp+8]`?

> [!check]- Answer & Why  
> `RBP ≡ 0`. Entry was $8$, and the `push` subtracted 8 (the ch05.it01 push trace). `[rbp-16]` is the only 16-aligned address of the three. `[rbp-8]` ends in `8`. `[rbp+8]` also ends in `8`, and it holds the **return address** (the saved `rbp` is at `[rbp]`). It is a data slot, not a valid vector target.

---

### Retention Anchors

**Primitives**

- Aligned means low hex digit `0` (address mod 16 = 0).
- x86-64: `RSP ≡ 0` just before `call`; `≡ 8` at the first instruction of a function.
- Frame budget: bytes subtracted since entry, $T \equiv 8 \pmod{16}$, before any call.
- Red zone = `[rsp-128 … rsp-1]`, System V x86-64 only, leaf functions only.
- x86-32: 4-byte slots; entry $\equiv 12$; argument pushes count toward alignment; no red zone.

**Causal edges**

- `call` pushes 8 bytes → entry is off by 8 → one `push rbp` restores alignment.
- Misaligned `RSP` → aligned vector instruction on an `rsp`-relative address → `SIGSEGV` far from the cause.
- `call` writes at `[rsp-8]` → data stored there is overwritten → red zone is unsafe in non-leaf functions.
- Signal handlers write below `rsp-128` → that is why the zone is exactly 128 bytes.

**Refuted misconceptions**

- ✗ "`RSP` is 16-aligned at function entry." ✓ It is 8 mod 16 at entry, 0 mod 16 at the `call`.
- ✗ "Any function may use the red zone." ✓ Only calling-free (leaf) functions that stay within 128 bytes.

Next: ch06.it06 contrasts Windows x64's different rules for this area.
