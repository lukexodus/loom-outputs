## Chapter 7 Synthesis: SSE2/XMM Basics: Lanes, Moves & the Floating-Point ABI

*Labels: **[Unverified]** the listings and results below were traced by hand, not assembled or run. **[Inference]** marks expected behaviour that depends on a particular library or implementation.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["XMM register: 128 raw bits"] --> B["Instruction chooses the lane view and meaning"]
    C["Little-endian memory"] --> D["Lane 0 = lowest address = lowest bits"]
    D --> B
    B --> E["Moves copy bits unchanged"]
    B --> F["cvt instructions change representation"]
    E --> G["Memory source: zeroes upper bits"]
    E --> H["Register movss or movsd: preserves upper bits"]
    E --> I["Aligned move: address must be 0 mod 16"]
    F --> J["Scalar math works on lane 0 only"]
    G --> J
    H --> J
    J --> K["ucomisd writes ZF PF CF"]
    K --> L["Branch with unsigned conditions, check jp for NaN"]
    J --> M["double returns in lane 0 of XMM0 on x86-64"]
    N["Floating-point ABI"] --> M
    N --> O["Argument registers: separate counters on System V, shared slots on Windows"]
    N --> P["System V: all XMM caller-saved"]
    P --> Q["Spill live doubles around every call"]
    N --> R["RSP is 0 mod 16 just before CALL"]
    R --> I
    N --> S["Variadic: AL on System V, mirrored GPR on Windows"]
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| `movd`/`movq` vs `cvtsi2sd` | You want the **same bits** in another register | You want the **same number** as a `double` | The integer 3, moved as bits, reads as a tiny denormal, not 3.0 |
| `movsd xmm, [mem]` vs `movsd xmm, xmm` | You want a clean `(0, x)` | You want to replace lane 0 and keep lane 1 | Stale or lost data in lane 1 |
| `movq xmm, xmm` vs `movsd xmm, xmm` | Bits 127:64 should become zero | Bits 127:64 should survive | The upper lane is silently wiped or kept |
| `movaps`/`movdqa` vs `movups`/`movdqu` | 16-byte alignment is provable | It is not provable | The aligned form faults (`SIGSEGV` on Linux) |
| `cvttsd2si` vs `cvtsd2si` | You need C cast behaviour (truncate) | You want the current rounding mode (nearest-even by default) | 3.99 becomes 4 instead of 3 |
| `ja`/`jb` vs `jg`/`jl` | After `ucomisd`/`ucomiss` | After a signed integer `cmp` | `jl` never fires after `ucomisd` |
| System V vs Windows x64 arguments | Integer and floating registers are counted separately | Position picks the slot for both kinds | You read the wrong register |
| `AL` count vs GPR mirroring (variadic) | System V | Windows x64 | The callee reads the wrong value |

### Interleaved Practice Set

> [!question] Problem 1: Same bits, different instructions
>
> 
>
```nasm
section .data align=16
v:      dd 1.0, 0.5, -2.0, 0.0

section .text
        movaps  xmm0, [rel v]
        movss   xmm1, [rel v+8]
        movss   xmm0, xmm1
        movd    eax, xmm0
        cvttss2si ecx, xmm0
```
>
> 1. Write XMM0 as four hex dwords, **lane 3 on the left**.
> 2. What are EAX and ECX?
> 3. How would XMM0 differ if the third instruction were `movss xmm0, [rel v+8]`?

> [!check]- Answer & Why
>
> 1. `00000000_C0000000_3F000000_C0000000`
>    - `movaps` loads lane 0 = 1.0 from the lowest address.
>    - `movss xmm1, [mem]` gives XMM1 = `(0, 0, 0, -2.0)`.
>    - The register-source `movss` replaces **only lane 0** of XMM0.
> 2. EAX = `0xC0000000`, the raw bits of -2.0f. ECX = `0xFFFFFFFE`, the integer -2. `movd` copies bits, while `cvttss2si` converts the value.
> 3. `00000000_00000000_00000000_C0000000`. A memory source zeroes the upper bits.

> [!question] Problem 2: Two bugs before `printf`  
> This is System V x86-64. The C prototype is `void report(int total, int count);`.
>
> 
>
```nasm
extern printf
section .rodata
fmt:    db "avg = %f", 10, 0

section .text
global report
report:
        cvtsi2sd xmm0, edi
        cvtsi2sd xmm1, esi
        divsd    xmm0, xmm1
        lea      rdi, [rel fmt]
        xor      eax, eax
        call     printf wrt ..plt
        ret
```
>
> Find both ABI bugs, fix them, and give the output for `report(7, 2)`.

> [!check]- Answer & Why  
> **Bug 1:** `xor eax, eax` sets AL = 0, but one XMM register carries an argument. AL must be 1 here.
>
> **Bug 2:** RSP ≡ 8 (mod 16) on entry and nothing corrects it, so the `call` is misaligned.
>
> 
>
```nasm
report:
        sub      rsp, 8
        cvtsi2sd xmm0, edi
        cvtsi2sd xmm1, esi
        divsd    xmm0, xmm1
        lea      rdi, [rel fmt]
        mov      eax, 1
        call     printf wrt ..plt
        add      rsp, 8
        ret
```
>
> Output: `avg = 3.500000`
>
> **[Inference]** With glibc, fixing only AL may turn a wrong number into a crash. A nonzero AL can make `printf` save XMM registers to the stack with aligned moves, which exposes the alignment bug.

> [!question] Problem 3: The comparison that accepts NaN  
> `int is_less(double a, double b);` should match C's `a < b`.
>
> 
>
```nasm
is_less:
        xor     eax, eax
        ucomisd xmm0, xmm1
        jb      .yes
        ret
.yes:
        mov     eax, 1
        ret
```
>
> The caller builds the arguments like this:
>
> 
>
```nasm
        mov     rax, 0x7FF8000000000000
        movq    xmm0, rax
        mov     rax, 0x3FF0000000000000
        movq    xmm1, rax
        call    is_less
```
>
> 1. What values are passed, and what is returned?
> 2. Fix the function without adding a `jp`.
> 3. What would happen if you had used `jl` instead of `jb`?

> [!check]- Answer & Why
>
> 1. `a` is a quiet NaN (exponent all ones, nonzero fraction) and `b` is 1.0. It returns **1**, but C requires 0. Unordered sets ZF, PF and CF to `111`, so `jb` is taken.
> 2. Swap the operands and use `ja`:
>
>    
>
   ```nasm
           ucomisd xmm1, xmm0     ; is b > a ?
           ja      .yes
   ```
>
>    `ja` needs CF = 0 and ZF = 0, so an unordered result falls through.
> 3. It would always return 0. `jl` tests SF ≠ OF, and `ucomisd` clears both.

> [!question] Problem 4: One prototype, two ABIs  
> `double mix(int n, double x, long k, double y);` returns `n*x + k + y`.
>
> 1. Name the register holding each argument under System V and under Windows x64.
> 2. Write both function bodies.
> 3. What is the result for `mix(3, 0.5, 4, -2.0)`?

> [!check]- Answer & Why
>
| Argument | System V (Linux) | Windows x64 |
| --- | --- | --- |
| `n` | `edi` | `ecx` |
| `x` | `xmm0` | `xmm1` |
| `k` | `rsi` (64-bit `long`) | `r8d` (32-bit `long`) |
| `y` | `xmm1` | `xmm3` |
>
> 
>
```nasm
; System V
mix:    cvtsi2sd xmm2, edi
        mulsd    xmm0, xmm2
        cvtsi2sd xmm3, rsi
        addsd    xmm0, xmm3
        addsd    xmm0, xmm1
        ret
```
>
> 
>
```nasm
; Windows x64
mix:    cvtsi2sd xmm0, ecx
        mulsd    xmm0, xmm1
        cvtsi2sd xmm2, r8d
        addsd    xmm0, xmm2
        addsd    xmm0, xmm3
        ret
```
>
> The result is **3.5** in lane 0 of XMM0. System V counts the two argument classes separately. Windows assigns registers by position.

### Novel Transfer Challenge

> [!question] The sensor packet  
> A network packet holds a 1-byte tag followed by two `double` readings with no padding. One packet looks like this, lowest address first:
>
> 
>
```plaintext
07 | 00 00 00 00 00 00 00 C0 | 00 00 00 00 00 00 E0 3F
```
>
> On System V x86-64, write `double packet_abs_sum(const unsigned char *p);`. It must:
>
> - compute `|first| + |second|`,
> - pass that sum to `void log_value(double);`,
> - return the same sum.
>
> Do the absolute value with integer instructions. Also answer:
>
> 1. What are the two readings and the result's bit pattern?
> 2. If `p` is 16-byte aligned, why is `movapd xmm0, [rdi+1]` unsafe?
> 3. Why can't you just keep the sum in XMM6 across the call?

> [!check]- Answer & Why
>
> 
>
```nasm
extern log_value
section .text
global packet_abs_sum
packet_abs_sum:
        sub     rsp, 8                  ; aligns RSP and makes a spill slot
        mov     rdx, 0x7FFFFFFFFFFFFFFF ; every bit except the sign
        mov     rax, [rdi+1]
        and     rax, rdx
        movq    xmm0, rax
        mov     rax, [rdi+9]
        and     rax, rdx
        movq    xmm1, rax
        addsd   xmm0, xmm1
        movsd   [rsp], xmm0             ; spill
        call    log_value               ; argument is already in XMM0
        movsd   xmm0, [rsp]             ; reload as the return value
        add     rsp, 8
        ret
```
>
> 1. The readings are -2.0 and 0.5. The sum of their absolute values is 2.5, or `0x4004000000000000`.
> 2. `p+1` ≡ 1 (mod 16), so the aligned move faults. The ordinary integer `mov` used above permits an unaligned address under normal user-mode settings.
> 3. System V makes **every** XMM register caller-saved, so `log_value` may overwrite XMM6. Windows x64 differs: XMM6 is callee-saved there, and your function would have to preserve its caller's value before using it.
>
> **How the units combine:** little-endian byte order gives the values, the sign-bit layout gives the absolute value, `movq` transfers the bits, `addsd` does the arithmetic, and the ABI dictates the spill and alignment.
