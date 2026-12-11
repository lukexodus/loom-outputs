## Hand-Tracing Unseen Routines: A Four-Column Method

### Advance Organizer

**Goal.** Given a routine you have never seen, in x86-32 or x86-64, you will state what it does (its *specification*), simulate it by hand on a chosen input, and predict where a wrong assumption would first show up.

**Prerequisites (one-line refreshers).**

- *Reading compiler output (ch08.it01):* recognise idioms such as `xor eax, eax`, `movsx`, and `dec`/`jnz` loops.
- *The AT&T/GAS lens (ch08.it02):* convert between `mov edx, [esp+8]` and `movl 8(%esp), %edx`.

**Terms used here.**

- A **trace** is a written record of machine state after each instruction.
- A **side effect** is any change besides the return value: a store to memory, or a register the routine does not restore.
- A **loop invariant** is a sentence that is true at the top of every pass of a loop.

**When to use it.** Use this method whenever you must know what code does and cannot run it, or when you can run it and want a prediction to compare against. Skimming gives a guess, and the trace gives evidence.

**The three ideas of this unit.**

1. **Four-column trace discipline.** One row per instruction, with four state columns: registers, flags, memory, stack.
2. **Hypothesis, then verify.** Infer the inputs, outputs, side effects, and invariant first, then confirm on local lab binaries with GDB and `objdump`.
3. **Differential tracing.** Trace the x86-32 and x86-64 versions of one routine side by side to isolate exactly where they differ.

```mermaid
flowchart TD
  A["Skim: list reads, writes, saved registers, loop shape"] --> B["Hypothesis: prototype, return register, side effects, invariant"]
  B --> C["Pick an input and build the four-column trace"]
  C --> D["Predict the final state before running anything"]
  D --> E["Run in GDB and compare row by row"]
  E -->|match| F["Check the invariant on a second input"]
  E -->|mismatch| G["Find the FIRST differing row"]
  G --> H["Fix the trace or the hypothesis"]
  H --> C
```

### Entry Prediction

Here is an unseen x86-32 routine. All of its code is in the listing below.

```nasm
; m32.asm
section .text
global mystery
mystery:
    push ebx
    mov  edx, [esp+8]
    mov  ecx, [esp+12]
    xor  eax, eax
.top:
    movsx ebx, byte [edx]
    add  eax, ebx
    inc  edx
    dec  ecx
    jnz  .top
    pop  ebx
    ret
```

> [!question] Entry Prediction  
> A reader skims it once and says: "It adds up the bytes of an array." The caller passes a pointer to the three bytes `7F 01 FF` and the count `3`.
>
> 1. What total does the skim predict?
> 2. What does the routine actually return?
> 3. Which single line did the skim not evaluate?

> [!check]- Answer & Why
>
> 1. The skim says $127 + 1 + 255 = 383 = \text{0x17F}$, which treats every byte as unsigned.
> 2. The routine returns $\text{0x7F} = 127$.
> 3. The line `movsx ebx, byte [edx]`. `movsx` *sign-extends*, so byte `0xFF` becomes `0xFFFFFFFF`, which is $-1$, not 255.
>
> The skim's summary sounds right, but one mnemonic (`movsx` versus `movzx`) changes the answer, and reading top to bottom never evaluates it. Only tracing the actual state does.

### Conceptual Why + Worked Example

#### Why four columns

Every instruction changes some subset of four kinds of state. The columns are:

| Column | Holds | Typical trap if you skip it |
| --- | --- | --- |
| **Registers** | Changed registers, in hex | Partial-register and upper-half effects |
| **Flags** | `CF ZF SF OF` after *every* row | `INC`/`DEC` rewrite ZF, SF, and OF but keep CF, so a flag you "copied forward" may be wrong |
| **Memory** | Data bytes read or written through pointers | Reading the wrong element, off-by-one |
| **Stack** | ESP/RSP and each slot pushed, popped, or read | Arguments shift after a `push` |

Three rules keep the trace honest.

1. Write one row per instruction, with real numbers and no "etc."
2. Compute every address arithmetically, for example `ESP + 8`.
3. Write all four flags on every row, so a changed flag cannot be missed.

PF and AF are omitted here because nothing in this routine reads them. All table values are hexadecimal, and each address appears in full.

#### Step A: Hypothesis from the skim (before any trace)

| Clue in the code | Inference |
| --- | --- |
| After one `push`, it reads `[esp+8]` and `[esp+12]` | At entry the arguments were at `[esp+4]` and `[esp+8]`, so there are two stack arguments (cdecl style) |
| `[edx]` is dereferenced; `ecx` is decremented to zero | EDX is a pointer and ECX a count |
| `push ebx` … `pop ebx` | EBX is borrowed and restored, so it is preserved |
| `xor eax,eax`, then `add eax, …` | EAX is an accumulator, and it is the return value |
| `dec ecx` / `jnz` at the bottom | A post-test loop, so the body always runs at least once |
| No stores except `push` | No side effects on caller memory |

**Specification hypothesis.** The routine is `int f(const signed char *p, int n)`. It returns the sum of $n$ signed bytes and preserves EBX.

**Invariant.** Just before `movsx`, after $k$ completed passes: `ECX = n-k`, `EDX = p+k`, and `EAX` = sum of the first $k$ signed bytes.

#### Step B: The trace

**Synthetic setup.** The array `7F 01 FF` lives at `0804A000`. At entry `ESP = FFFFCFF0`. The return address `08049100` is at `[FFFFCFF0]`, `p` is at `[FFFFCFF4]`, and `n = 3` is at `[FFFFCFF8]`. The caller's `EBX = 11223344`. Unknown values are written `?`.

| # | Instruction | Registers | CF ZF SF OF | Memory | Stack |
| --- | --- | --- | --- | --- | --- |
| 0 | (entry) | EBX=11223344 | ? ? ? ? | bytes 7F 01 FF | ESP=FFFFCFF0 |
| 1 | `push ebx` | — | ? ? ? ? | — | ESP=FFFFCFEC; wrote 11223344 to `[FFFFCFEC]` |
| 2 | `mov edx,[esp+8]` | EDX=0804A000 | ? ? ? ? | — | read `[FFFFCFF4]` (= FFFFCFEC+8) |
| 3 | `mov ecx,[esp+12]` | ECX=3 | ? ? ? ? | — | read `[FFFFCFF8]` |
| 4 | `xor eax,eax` | EAX=0 | 0 1 0 0 | — | — |

*Why step 2 reads that slot:* `push` lowered ESP by 4, so the slot that was `[esp+4]` at entry is now `[esp+8]`.

**Pass 1 and pass 2**

| # | Instruction | Registers | CF ZF SF OF | Memory | Stack |
| --- | --- | --- | --- | --- | --- |
| 5 | `movsx ebx,byte [edx]` | EBX=0000007F | 0 1 0 0 | read `[0804A000]`=7F | — |
| 6 | `add eax,ebx` | EAX=0000007F | 0 0 0 0 | — | — |
| 7 | `inc edx` | EDX=0804A001 | 0 0 0 0 | — | — |
| 8 | `dec ecx` | ECX=2 | 0 0 0 0 | — | — |
| 9 | `jnz .top` | taken, ZF=0 | 0 0 0 0 | — | — |
| 5 | `movsx` | EBX=00000001 | 0 0 0 0 | read `[0804A001]`=01 | — |
| 6 | `add` | EAX=00000080 | 0 0 0 0 | — | — |
| 7 | `inc edx` | EDX=0804A002 | 0 0 0 0 | — | — |
| 8 | `dec ecx` | ECX=1 | 0 0 0 0 | — | — |
| 9 | `jnz` | taken | 0 0 0 0 | — | — |

At step 6 of pass 2, `0x7F + 1 = 0x80` has its top bit clear in 32 bits, so SF=0 and OF=0. The carry and overflow tests from ch03.it01 apply at 32-bit width, not byte width.

**Pass 3 and exit**

| # | Instruction | Registers | CF ZF SF OF | Memory | Stack |
| --- | --- | --- | --- | --- | --- |
| 5 | `movsx` | EBX=FFFFFFFF | 0 0 0 0 | read `[0804A002]`=FF | — |
| 6 | `add eax,ebx` | EAX=0000007F | **1** 0 0 0 | — | — |
| 7 | `inc edx` | EDX=0804A003 | 1 0 0 0 | — | — |
| 8 | `dec ecx` | ECX=0 | 1 **1** 0 0 | — | — |
| 9 | `jnz` | not taken, ZF=1 | 1 1 0 0 | — | — |
| 10 | `pop ebx` | EBX=11223344 | 1 1 0 0 | — | ESP=FFFFCFF0 |
| 11 | `ret` | EIP=08049100 | 1 1 0 0 | — | ESP=FFFFCFF4 |

**Reading the result.**

- **Return value.** `EAX = 0x7F = 127`.
- **Carry in step 6.** CF=1 because $\text{0x80} + \text{0xFFFFFFFF}$ carries out of bit 31 as unsigned arithmetic. For a signed sum this carry is harmless, since OF=0.
- **CF across `inc` and `dec`.** CF stays 1 through steps 7 and 8, because neither instruction changes it.
- **Stack-balance audit.** ESP just before `ret` is `FFFFCFF0`, which equals its entry value, so the stack is balanced.
- **Invariant check.** At the top of pass 3 ($k=2$): ECX=1, EDX=0804A002, EAX=0x80 = 127+1. The invariant holds.

#### Step C: Verify against the machine

Build a harness and use predict-run-compare (ch01.it07). The harness is a local lab binary.

```c
/* harness.c */
#include <stdio.h>
extern int mystery(const signed char *p, int n);
int main(void) {
    signed char a[3] = { 0x7F, 0x01, (signed char)0xFF };
    printf("%d\n", mystery(a, 3));
    return 0;
}
```

```bash
nasm -f elf32 m32.asm -o m32.o
gcc -m32 -no-pie -g harness.c m32.o -o h32
objdump -d -M intel m32.o          # Intel reading of the listing
objdump -d m32.o                   # default AT&T reading
gdb -q ./h32
```

```gdb
(gdb) set disassembly-flavor intel
(gdb) break *mystery
(gdb) run
(gdb) x/3wx $esp            # return address, p, n: compare with row 0
(gdb) display/i $pc
(gdb) stepi                 # repeat; write your prediction BEFORE each press
(gdb) info registers eax ebx ecx edx esp
(gdb) p $eflags             # compare with the CF ZF SF OF digits
(gdb) x/3bx $edx            # once EDX is loaded: the three array bytes
```

Your real addresses will differ from the synthetic ones. Compare *differences* (ESP drops by 4 after `push`) and *values* (EBX, ECX, EAX, flags), not absolute addresses.

#### The AT&T reading of the same body

| Intel (NASM) | AT&T (`objdump -d` default) |
| --- | --- |
| `push ebx` | `push %ebx` (shown as `pushl` in some tools) |
| `mov edx, [esp+8]` | `mov 0x8(%esp),%edx` |
| `movsx ebx, byte [edx]` | `movsbl (%edx),%ebx` |
| `add eax, ebx` | `add %ebx,%eax` |
| `inc edx` / `dec ecx` | `inc %edx` / `dec %ecx` |

Source comes first in AT&T, and `movsbl` spells out "byte to long, sign-extended".

### Differential Tracing: The x86-64 Twin

Here is the same algorithm in System V x86-64. The pointer arrives in RDI and the count in ESI.

```nasm
; m64.asm
section .text
global mystery
mystery:
    xor  eax, eax
.top:
    movsx edx, byte [rdi]
    add  eax, edx
    inc  rdi
    dec  esi
    jnz  .top
    ret
```

AT&T: `movsbl (%rdi),%edx`, `add %edx,%eax`, `inc %rdi`, `dec %esi`.

**Setup.** `RDI = 601000` holds `7F 01 FF`. `RSI = DEADBEEF00000003`, which is legal because the caller only promises that the low 32 bits hold `n` (the upper half of a 32-bit `int` argument is unspecified). `RSP` is `7FFFFFFFDEF8`, and the return address `401100` is at `[RSP]`.

| # | Instruction | Registers | CF ZF SF OF | Memory | Stack |
| --- | --- | --- | --- | --- | --- |
| 1 | `xor eax,eax` | RAX=0 | 0 1 0 0 | — | RSP unchanged |
| 2 | `movsx edx,byte [rdi]` | RDX=000000000000007F | 0 1 0 0 | read `[601000]`=7F | — |
| 3 | `add eax,edx` | RAX=000000000000007F | 0 0 0 0 | — | — |
| 4 | `inc rdi` | RDI=601001 | 0 0 0 0 | — | — |
| 5 | `dec esi` | **RSI=0000000000000002** | 0 0 0 0 | — | — |
| 6 | `jnz` | taken | 0 0 0 0 | — | — |
| 2′–6′ | pass 2 | RDX=1, RAX=80, RDI=601002, RSI=1, taken | 0 0 0 0 | read 01 | — |
| 2″ | `movsx` | RDX=**00000000FFFFFFFF** | 0 0 0 0 | read `[601002]`=FF | — |
| 3″ | `add eax,edx` | RAX=000000000000007F | 1 0 0 0 | — | — |
| 4″ | `inc rdi` | RDI=601003 | 1 0 0 0 | — | — |
| 5″ | `dec esi` | RSI=0 | 1 1 0 0 | — | — |
| 6″ | `jnz` | not taken | 1 1 0 0 | — | — |
| 7 | `ret` | RIP=401100 | 1 1 0 0 | — | RSP=7FFFFFFFDF00 |

#### What differs and what does not

| Aspect | x86-32 | x86-64 | Where it shows |
| --- | --- | --- | --- |
| Argument fetch | Two stack slots read after a `push` | RDI and ESI already hold them | Stack column versus Registers column |
| Preserved register | EBX borrowed, so `push`/`pop` | EDX is caller-saved scratch, so no save | Stack column is empty in x86-64 |
| Pointer step | `inc edx` (32-bit) | `inc rdi` (64-bit) | Register width |
| Upper halves | Nothing above bit 31 | Every 32-bit write zeroes bits 63:32 (RSI garbage vanishes at step 5) | Registers column |
| `ret` | Pops 4 bytes | Pops 8 bytes | ESP+4 versus RSP+8 |
| **Final EAX and flags** | **7F, 1 1 0 0** | **7F, 1 1 0 0** | **Identical** |

Identical results with different plumbing is the signal that the algorithm is the same and only the ABI differs.

**Windows x64 contrast.** Windows passes the pointer in RCX and the count in EDX, with 32 bytes of shadow space above the return address. The body above would *overwrite the count* in step 2 by writing EDX, so it would need a different scratch register (such as R8D). A routine that used RDI or RSI as scratch would also have to save them, because they are callee-saved on Windows but caller-saved on Linux.

#### Predicting the first divergence from a wrong assumption

A trace also tells you where a wrong belief would first show up.

| Wrong assumption | First differing row | What you would see |
| --- | --- | --- |
| x86-64: "`n` is a full 64-bit value, so use `dec rsi`" | Row 5″ (the third `dec`) | RSI=DEADBEEF00000000, ZF=0, so `jnz` is wrongly taken and the loop keeps running |
| x86-32: reading arguments with `[esp+4]` and `[esp+8]` *after* the `push` | Row 2 | EDX=08049100 (the return address), so row 5 reads code bytes instead of the array |
| "`movzx`, not `movsx`" | Row 5, pass 3 | EBX=000000FF, EAX=0000017F, and CF=0 |

### Faded Example

This is the x86-64 routine on a new input. The array at `601000` holds `80 02`, and `n = 2` arrives as `RSI = AAAA000000000002`. Row 2 is given, so complete the rest.

> [!question] Faded Example
>
| # | Instruction | Registers | CF ZF SF OF | Memory |
| --- | --- | --- | --- | --- |
| 1 | `xor eax,eax` | RAX=0 | 0 1 0 0 | — |
| 2 | `movsx edx,byte [rdi]` | RDX=00000000FFFFFF80 | 0 1 0 0 | read `[601000]`=80 |
| 3 | `add eax,edx` | RAX=? | ? ? ? ? | — |
| 4 | `inc rdi` | RDI=? | ? ? ? ? | — |
| 5 | `dec esi` | RSI=? | ? ? ? ? | — |
| 6 | `jnz` | ? |  |  |
| 2′–6′ | second pass | fill all |  | read `[601001]`=02 |
| 7 | `ret` |  |  |  |
>
> Then answer: (a) the flags at `ret`, and (b) what the caller reads as the `int` return value. Watch SF in rows 3 and 4.

> [!check]- Answer & Why
>
| # | Instruction | Registers | CF ZF SF OF |
| --- | --- | --- | --- |
| 3 | `add eax,edx` | RAX=00000000FFFFFF80 | 0 0 **1** 0 |
| 4 | `inc rdi` | RDI=601001 | 0 0 **0** 0 |
| 5 | `dec esi` | RSI=0000000000000001 | 0 0 0 0 |
| 6 | `jnz` | taken | 0 0 0 0 |
| 2′ | `movsx` | RDX=0000000000000002 | 0 0 0 0 |
| 3′ | `add` | RAX=00000000FFFFFF82 | 0 0 1 0 |
| 4′ | `inc rdi` | RDI=601002 | 0 0 0 0 |
| 5′ | `dec esi` | RSI=0 | 0 1 0 0 |
| 6′ | `jnz` | not taken | 0 1 0 0 |
| 7 | `ret` |  | 0 1 0 0 |
>
> **(a)** At `ret`, CF=0, ZF=1, SF=0, OF=0.
>
> **(b)** The `int` result is `EAX = 0xFFFFFF82 = -126`, because $-128 + 2 = -126$. The upper half of RAX is zero, so reading RAX as a 64-bit value would give 4294967170. That is why the return contract names EAX for an `int`.
>
> **Why the SF trap matters.** `add` sets SF=1 in row 3, but `inc rdi` recomputes SF from the (positive) pointer in row 4 and erases it. A trace that copied SF forward through `inc` would predict SF=1 at `ret`. `INC` and `DEC` preserve only CF. The `dec esi` write also cleared the garbage `AAAA0000` in the upper half of RSI.

### Boundary Conditions & Failure Modes

**One trace proves one input.** Re-trace the 32-bit routine with `n = 0`. After row 3, ECX=0. The body runs once, then `dec ecx` produces ECX=FFFFFFFF with ZF=0 and SF=1. `jnz` is taken, and the loop keeps stepping through memory past the array for about $2^{32}$ passes. The `n = 3` trace never revealed this because the post-test loop only works when $n \ge 1$. Your specification must therefore record the precondition **n ≥ 1**, and a good habit is to choose a second input that makes a *different* branch or flag outcome happen.

**Where the method itself breaks down.**

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Hundreds of loop passes | The trace is impractical | Trace pass 1, pass 2, and the last pass, then check the invariant |
| Indirect `jmp` or `call` | The target depends on a table you have not read | Dump the table (`x/8wx` on lab binaries) before tracing |
| `int 0x80` or `syscall` | The kernel changes state you cannot see | Add a row showing EAX/RAX replaced by the result, plus the clobbers (RCX, R11 on x86-64) |
| Copying a flag across `inc`/`dec` | Wrong SF, ZF, and OF | Recompute all but CF after every `inc` or `dec` |
| 32-bit write in x86-64 | You forget the upper half is zeroed | Write the full 16-digit register on rows where it matters |
| Reading `[esp+k]` after a `push` or `call` | The offsets have shifted | Redraw the stack column when ESP changes |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check: Unassisted Problem  
> Here is an unseen x86-64 (System V) routine.
>
> 
>
```nasm
mystery2:
    xor   eax, eax
    test  esi, esi
    jle   .out
.loop:
    movzx edx, byte [rdi]
    cmp   edx, 0x40
    jae   .skip
    inc   eax
    mov   byte [rdi], 0x40
.skip:
    inc   rdi
    dec   esi
    jnz   .loop
.out:
    ret
```
>
> Run it on `RDI` pointing at the bytes `10 90 40 3F`, with `ESI = 4`.
>
> 1. State the specification: prototype, return value, side effect.
> 2. Give the return value, the final four array bytes, and CF/ZF/SF/OF at `ret`.
> 3. A reader wrongly assumes `movsx` instead of `movzx`. What is the first row where their trace differs from yours?
>
> **Transfer (x86-32 cdecl).** Port this routine to x86-32 *without pushing any registers*. What do you read for the arguments, and how do you avoid needing a fourth register?

> [!check]- Answer & Why  
> **1. Specification.** `int mystery2(unsigned char *p, int n)`. It counts bytes below `0x40` (unsigned) and *replaces each with 0x40*, which is the side effect. The `test`/`jle` guard exits early for $n \le 0$, so this routine handles $n = 0$ safely, unlike the earlier sum routine.
>
> **2. Trace (CF ZF SF OF after the `cmp`).**
>
| Pass | Byte | `cmp edx,0x40` | Flags | Taken? | Effect |
| --- | --- | --- | --- | --- | --- |
| 1 | 10 | 0x10−0x40 borrows | 1 0 1 0 | `jae` not taken | EAX=1, byte becomes 40 |
| 2 | 90 | 0x50, no borrow | 0 0 0 0 | `jae` taken | skip |
| 3 | 40 | 0 | 0 1 0 0 | `jae` taken | skip |
| 4 | 3F | −1, borrows | 1 0 1 0 | `jae` not taken | EAX=2, byte becomes 40 |
>
> - **Return value:** EAX = 2.
> - **Final bytes:** `40 90 40 40`.
> - **Flags at `ret`:** `inc eax`, `inc rdi`, and `dec esi` do not touch CF. So CF=1 survives from pass 4's `cmp`, and the last `dec esi` (1→0) sets ZF=1 with SF=0 and OF=0. The result is **CF=1, ZF=1, SF=0, OF=0**.
>
> **3. First divergence.** The first byte `10` extends to the same value under both instructions. The first difference is **pass 2, the `movsx` row**: EDX=FFFFFF90 instead of 00000090. The branch outcomes stay the same for these particular bytes, because $\text{0xFFFFFF90} \ge \text{0x40}$ unsigned. So the *register* column diverges before the *behaviour* does, and a different input such as `n` with a byte below `0x40` after a negative one would expose the difference later.
>
> **Transfer.** At entry the arguments are `[esp+4]` (p) and `[esp+8]` (n), because there is no `push`. Load the pointer into EDX and the count into ECX; EAX, ECX, and EDX are scratch in cdecl. The byte temporary would be a fourth register, so skip it with `cmp byte [edx], 0x40`. The 8-bit compare gives the same CF/ZF for these bytes (for example `0x3F − 0x40` borrows, and `0x90 − 0x40` does not). Flags are computed at the compare's operand width, so SF and OF are taken from bit 7 instead of bit 31. The alternative is `push ebx` / `pop ebx` and shifting the argument offsets by 4, which is the same mistake as the Row 2 divergence above if you forget it.

### Retention Anchors

**Decision triggers**

- **Unseen routine?** Skim for reads, writes, saved registers, and loop shape. Write the specification hypothesis first, then build the four-column trace.
- **Counting `[esp+k]` offsets?** Count every `push` since entry.
- **Reading flags after `inc`/`dec`?** Keep CF, recompute ZF, SF, and OF.
- **In x86-64?** Any 32-bit register write zeroes bits 63:32.
- **Two builds of one routine?** Trace both and compare where they first differ.

**Invariants to check**

- ESP/RSP just before `ret` equals its value at entry.
- The loop invariant (pointer, count, accumulator after $k$ passes) holds at the top of each pass.
- The return value is in EAX (RAX) after the last row.

**Common error traps**

- **Skim = trace.** A one-word difference like `movsx`/`movzx` changes the answer.
- **One input = proof.** The traced input passed through one path, so state your preconditions (here $n \ge 1$) and try a second path.
- **Flags copied forward.** INC and DEC rewrite SF, ZF, and OF.
- **GDB addresses.** Compare deltas and values, not absolute addresses.
- **Windows x64.** RCX/EDX carry the first two arguments, so a Linux body that writes EDX as scratch destroys argument 2.
