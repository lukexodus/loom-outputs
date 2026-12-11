## String Instructions and REP: MOVS, STOS, SCAS, and the Direction Flag

### Advance Organizer

**Position:** Chapter 4 (Control Flow), after you lowered `while` and `for` loops into jumps. This unit adds the CPU's built-in loop for the most common job in systems code: touching a run of consecutive memory elements.

**Refresher (ch04.it04):** a loop is a counter, a body, and a conditional jump back, such as `dec ecx` / `jnz`.

**Refresher (ch02.it03):** an effective address is `[base + index*scale + disp]`. The string instructions below use `[esi]` and `[edi]` as their only addresses, and they move those pointers by a fixed step after every use.

**Problem solved:** copying, filling, and searching a buffer by hand costs about six instructions per element. One instruction plus a *prefix* can do the same job. A prefix is an extra byte placed before an opcode that modifies it.

**Terms used here:**

- **Element:** one unit of work, a byte, word, dword, or (x86-64 only) qword.
- **Implicit operand:** a register or memory location the instruction uses without your writing it in the operand list.

**Defaults stated for this unit:** flat memory model (the segment registers `DS` and `ES` in the instruction's full spelling are ignored), Intel/NASM spelling first, and Linux ELF in a local VM.

> [!question] Entry Prediction  
> x86-32, `DF = 0`. `ESI` holds address `S`, where the bytes `41 42 43 44` ("ABCD") sit. `EDI` holds address `D` of a 4-byte empty buffer, and `ECX = 4`. The CPU runs one instruction: `rep movsb`.  
> Predict `ESI`, `EDI`, and `ECX` afterwards, and what is at `D`.

> [!check]- Answer & Why  
> `ESI = S+4`, `EDI = D+4`, `ECX = 0`, and `D..D+3` holds `41 42 43 44`.  
> The pointers and the count are the loop's state variables, and the hardware updates them every iteration just as your own `inc esi` / `dec ecx` would. After the loop they point *past* the data and the count is spent. If you guessed "unchanged", you were treating `rep movsb` as a function with hidden internals, but it is a loop whose variables are your registers.

---

### Concrete-to-Abstract Model

#### Step 1: one element, then the same thing as a loop

One `movsb` with `DF = 0` does this (pseudo-code, not NASM):

```
temp = byte [ESI]
byte [EDI] = temp
ESI = ESI + 1
EDI = EDI + 1
```

`MOVS` is the one place a single instruction reads memory and writes memory. This does not break the "at most one memory operand" rule, because that rule counts *explicit* operands, and `movsb` has none.

Here is the hand-written equivalent of `rep movsb`. It is a pre-test loop (ch04.it04): it checks the count *before* the first pass.

```nasm
.copy:
    test ecx, ecx        ; pre-test: zero count means zero passes
    jz   .done
    mov  al, [esi]       ; hand version clobbers AL ...
    mov  [edi], al
    inc  esi
    inc  edi
    dec  ecx             ; ... and flags (TEST/INC/DEC write EFLAGS)
    jmp  .copy
.done:
```

`ESI`, `EDI`, and `ECX` end identical to the real `rep movsb`. `AL` and the flags do not, because the real instruction touches neither.

#### Step 2: the family

| Instruction | Reads | Writes | Flags | Pointers stepped |
| --- | --- | --- | --- | --- |
| `movsb/w/d` (`movsq` 64-bit) | `[ESI]` | `[EDI]` | none changed | `ESI`, `EDI` |
| `stosb/w/d` (`stosq`) | `AL`/`AX`/`EAX` (`RAX`) | `[EDI]` | none changed | `EDI` |
| `scasb/w/d` (`scasq`) | `[EDI]` and the accumulator | nothing | set as `CMP acc, [EDI]` (acc − mem) | `EDI` |

- The letter fixes the element size and the step (1, 2, 4, or 8 bytes).
- Siblings with the same rules: `LODS` (`[ESI]` into the accumulator) and `CMPS` (compare `[ESI]` with `[EDI]`).

#### Step 3: REP as a hardware loop

| Prefix | Pairs with | Stops when |
| --- | --- | --- |
| `rep` | `MOVS`, `STOS` | `ECX` reaches 0 (*count-terminated*) |
| `repe` / `repz` | `SCAS`, `CMPS` | `ECX = 0` **or** `ZF = 0` (*flag-terminated*) |
| `repne` / `repnz` | `SCAS`, `CMPS` | `ECX = 0` **or** `ZF = 1` |

```mermaid
flowchart TD
    A["REP-prefixed string instruction starts"] --> B{"ECX == 0 ?"}
    B -- "yes" --> Z["Stop: zero iterations, pointers and flags untouched"]
    B -- "no" --> C["Do ONE element: MOVS copies [ESI] to [EDI]; STOS stores acc to [EDI]; SCAS compares acc with [EDI]"]
    C --> D["Step ESI and/or EDI by +size if DF=0, or -size if DF=1"]
    D --> E["ECX = ECX - 1"]
    E --> F{"Flag-terminated prefix? (REPE/REPNE on SCAS/CMPS)"}
    F -- "no: plain REP on MOVS/STOS" --> B
    F -- "yes" --> G{"ZF at its stop value? REPE stops at ZF=0, REPNE stops at ZF=1"}
    G -- "yes" --> Y["Stop: the data ended the loop"]
    G -- "no" --> B
```

**Invariant** for `rep movsb` after $k$ completed iterations (start values $S$, $D$, $n$; step $d = +1$ if `DF = 0`, $-1$ if `DF = 1`):

$$
\text{ESI}_k = S + k\,d,\qquad \text{EDI}_k = D + k\,d,\qquad \text{ECX}_k = n - k
$$

`ECX` counts *elements*, not bytes. `rep movsd` with `ECX = 4` moves 16 bytes, and the pointers step by 4.

---

### Direction Flag (DF)

`DF` is bit 10 of `EFLAGS`/`RFLAGS`, mask `0x400`. It decides the sign of $d$ for every string instruction.

| Instruction | Effect | Pointers move |
| --- | --- | --- |
| `cld` | `DF = 0` | upward (+size) |
| `std` | `DF = 1` | downward (−size) |

- With `DF = 1`, you must start the pointers at the **last** element of each block, because the walk heads toward lower addresses.
- **ABI rule:** System V i386, System V AMD64, and Windows x64 all require `DF = 0` whenever control passes between your code and compiled code.
  - Linux starts a fresh process with `DF = 0`, but a standalone routine should still begin with `cld` and finish with `cld` if it ever used `std`.
  - Windows x64 repeats the DF-clear rule. Its register-preservation rules for `RSI`/`RDI` differ from System V and are covered with calling conventions later.

**Why would you ever want `DF = 1`?** Overlapping copies, shown in the faded example below.

#### Encodings (read these in `objdump -d`)

| Source | Bytes |
| --- | --- |
| `rep movsb` | `f3 a4` |
| `rep stosd` | `f3 ab` |
| `repne scasb` | `f2 ae` |
| `rep movsq` (64-bit) | `f3 48 a5` (the `48` is the REX.W prefix selecting 64-bit elements) |

- `rep` and `repe` are the same byte (`f3`). Write `repe`/`repne` for scans so the stop rule is readable.
- **AT&T lens:** the mnemonics match, but the dword form is spelled with `l`, and the objdump listing spells out the implicit operands.

```
# AT&T (GAS)                  # Intel / NASM
rep movsb                     rep movsb
rep movsl                     rep movsd
rep movsq                     rep movsq
rep stosl                     rep stosd      (stores EAX)
repne scasb                   repne scasb    (compares AL)
```

[Inference] `objdump -d` typically shows the Intel form as `rep movs BYTE PTR es:[edi],BYTE PTR ds:[esi]`. Check the exact spelling in your own binutils output.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: `rep movsb` (x86-32)

```nasm
; copy32.asm
; nasm -f elf32 copy32.asm -o copy32.o && ld -m elf_i386 copy32.o -o copy32
section .data
src     db "HELLO", 10, 0        ; 48 45 4C 4C 4F 0A 00  (7 bytes)
section .bss
dst     resb 8
section .text
global _start
_start:
    cld                  ; DF = 0: pointers ascend
    mov esi, src         ; implicit source pointer (a bare label is an address)
    mov edi, dst         ; implicit destination pointer
    mov ecx, 7           ; implicit count: 7 one-byte elements
    rep movsb            ; the hardware loop
    mov eax, 4           ; write(1, dst, 6)
    mov ebx, 1
    mov ecx, dst
    mov edx, 6
    int 0x80
    mov eax, 1           ; exit(0)
    xor ebx, ebx
    int 0x80
```

**Hand trace** (predicted, with `S` = address of `src`, `D` = address of `dst`):

| After k iterations | ESI | EDI | ECX | Bytes now in `dst` |
| --- | --- | --- | --- | --- |
| 0 | S | D | 7 | (none) |
| 1 | S+1 | D+1 | 6 | 48 |
| 2 | S+2 | D+2 | 5 | 48 45 |
| 3 | S+3 | D+3 | 4 | 48 45 4C |
| 7 | S+7 | D+7 | 0 | 48 45 4C 4C 4F 0A 00 |

Flags are unchanged throughout, and `DF` stays 0.

**Predict-run-compare:**

```
nasm -f elf32 copy32.asm -o copy32.o && ld -m elf_i386 copy32.o -o copy32
./copy32
objdump -d -M intel copy32
gdb -q ./copy32
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) stepi 4
(gdb) x/i $pc
(gdb) info registers esi edi ecx
(gdb) stepi
(gdb) info registers esi edi ecx
(gdb) p $eflags
(gdb) x/8xb &dst
```

- `stepi 4` runs `cld` and the three `mov`s, so `$pc` lands on the `rep movsb`.
- [Inference] A single `stepi` on a `rep` instruction usually executes one iteration, leaving `EIP` on the same instruction. Confirm it by watching `ECX` fall from 7 to 6.
- Repeat `stepi` and compare each row of the table with GDB.

**x86-64 contrast:**

```nasm
; nasm -f elf64 copy64.asm -o copy64.o && ld copy64.o -o copy64
    cld
    lea rsi, [rel src]   ; RIP-relative addresses; pointers are now 64-bit
    lea rdi, [rel dst]
    mov ecx, 7           ; writing ECX zeroes RCX[63:32], so RCX = 7
    rep movsb            ; uses RSI, RDI, RCX
    mov eax, 1           ; write(1, dst, 6)
    mov edi, 1
    lea rsi, [rel dst]
    mov edx, 6
    syscall              ; clobbers RCX and R11
    mov eax, 60
    xor edi, edi
    syscall
```

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Source / dest / count | `ESI` / `EDI` / `ECX` | `RSI` / `RDI` / `RCX` |
| `mov ecx, 7` | sets `ECX` | sets `ECX` and zeroes `RCX[63:32]` |
| `mov cl, 7` | merges into the old `ECX`; upper bits stale | merges into the old `RCX`; upper bits stale |
| Largest element | dword (`movsd`) | qword (`movsq`) |

A stale upper half in the count is a classic bug. `mov cl, 7` with `ECX = 0x00010000` makes `rep` run $65\,543$ iterations, not 7.

#### Worked Example 2: `repne scasb` as strlen

```nasm
    cld
    mov edi, src          ; scan pointer
    xor eax, eax          ; AL = 0: the byte we hunt (the NUL)
    mov ecx, -1           ; 0xFFFFFFFF: effectively unbounded
    repne scasb           ; repeat while ZF = 0, at most ECX times
    sub edi, src          ; EDI = bytes scanned, NUL included = 7
    dec edi               ; 6 = length without the NUL
```

| Iter | EDI before | `[EDI]` | AL − `[EDI]` | ZF | ECX after |
| --- | --- | --- | --- | --- | --- |
| 1 | S | 48 | 0xB8 (CF = 1) | 0 | 0xFFFFFFFE |
| 2 | S+1 | 45 | 0xBB | 0 | 0xFFFFFFFD |
| ... | ... | ... | ... | 0 | ... |
| 7 | S+6 | 00 | 0x00 | **1** | 0xFFFFFFF8 |

- The scan stops at iteration 7 because `repne` stops when `ZF = 1`.
- `EDI` ends at `S+7`, **one past** the match, because the pointer steps after every compare, the matching one included.
- An alternative to `sub edi, src` is `not ecx` (giving 7), then `dec ecx` (giving 6). Both agree.
- In 64-bit code, use `rdi`/`rcx` and `lea rdx, [rel src]` to hold the start address. `mov ecx, -1` also works there, giving $2^{32}-1$.

#### Faded Example 1: `DF = 1` and overlapping copy

Goal: shift the first 4 bytes of `ABCDEF` right by 2, so the buffer becomes `ABABCD`.

```nasm
section .data
buf  db "ABCDEF"              ; B..B+5 = 41 42 43 44 45 46
section .text
    std                       ; DF = 1: pointers descend
    mov esi, buf + 3          ; LAST element of the source block
    mov edi, buf + 5          ; LAST element of the destination block
    mov ecx, 4
    rep movsb
    cld                       ; restore the ABI-required state
```

> [!question]  
> (a) What are `ESI`, `EDI`, and `ECX` after the `rep`? (b) What is in `buf`? (c) What would `buf` hold if you ran the same shift with `DF = 0`, starting at `buf` and `buf+2`?

> [!check]- Answer & Why  
> (a) `ESI = B−1`, `EDI = B+1`, `ECX = 0`. Each pointer moved down 4 from its start.  
> (b) `ABABCD`. The copy goes `D→buf[5]`, `C→buf[4]`, `B→buf[3]`, `A→buf[2]`. Going downward reads every source byte before the write that would overwrite it.  
> (c) `ABABAB`. Going upward, `buf[2]` receives `A`, `buf[3]` receives `B`, then `buf[4]` copies the *already overwritten* `buf[2]` (an `A`), and `buf[5]` copies the overwritten `buf[3]` (a `B`). The destination overruns source bytes before they are read.

#### Faded Example 2: `rep stosd` and element counts

```nasm
section .bss
tbl  resd 4                   ; 16 bytes
section .text
    cld
    xor eax, eax              ; value to store: 0
    mov edi, tbl
    mov ecx, ____             ; fill ALL of tbl
    rep stosd
```

> [!question]  
> What belongs in the blank? What are `EDI`, `ECX`, and `EAX` afterwards, and what is in `tbl`?

> [!check]- Answer & Why  
> The blank is `4`, because `ECX` counts **dword elements**, not bytes. Afterwards `EDI = tbl+16`, `ECX = 0`, `EAX = 0` (`STOS` only *reads* the accumulator), and all 16 bytes of `tbl` are zero. The equivalent byte version would be `mov ecx, 16` with `rep stosb`.

#### Misconception repair

| Claim | Why it is false | Evidence |
| --- | --- | --- |
| "`rep movsb` leaves `ESI`, `EDI`, `ECX` unchanged." | They are the loop's state variables. The hardware advances the pointers and decrements the count on every iteration. | Entry Prediction; the table in Worked Example 1 (`ECX` goes 7 → 0). |
| "String instructions always advance upward." | `DF` sets the sign of the step. With `DF = 1`, pointers descend and must start at the last element. | Faded Example 1: `ESI` ends at `B−1`; the same copy upward gives `ABABAB`. |

---

### Exit Check (Production & Transfer)

> [!question]  
> **Causal.** With `ECX = 0`, why does `rep movsb` change nothing, and what does that say about its loop shape? Then explain why, after `repne scasb`, testing `ECX == 0` cannot reliably tell "not found" from "found in the last element".

> [!check]- Answer & Why  
> `REP` tests the count *before* the first iteration (the pre-test loop of ch04.it04), so a zero count performs no iteration. Pointers, memory, and flags are untouched, so empty copies need no special-casing.  
> Searching `n` elements for a byte in the last position takes exactly `n` iterations, and the count reaches 0 *because* of the match. Searching and never finding it also leaves `ECX = 0`. Only `ZF` records why the loop ended: `ZF = 1` means found, `ZF = 0` means exhausted. Branch with `je`/`jne`, not on `ECX`.

> [!question]  
> **Transfer (x86-64).** `buf` holds `g o \n n o w` (6 bytes, `\n` = `0x0A`). `RDI = buf`, `RCX = 6`, `AL = 10`, `DF = 0`, and the CPU runs `repne scasb`. Give `RDI`, `RCX`, `ZF`, and the index of the newline. Then repeat for a buffer `g o n o w !` that contains no newline, and name the jump that separates the two cases.

> [!check]- Answer & Why  
> **First buffer:** the match is the 3rd byte, so there are 3 iterations. `RDI = buf+3` (one past the match), `RCX = 3`, `ZF = 1`, and the index is `RDI − buf − 1 = 2`.  
> **Second buffer:** all 6 bytes are scanned with no match. `RDI = buf+6`, `RCX = 0`, `ZF = 0`.  
> A `jne notfound` placed right after the scan separates the cases. It must come before any instruction that rewrites flags, such as the `sub` that computes the index.

---

### Retention Anchors

**Core primitives**

- String instruction = one element of work on implicit operands: `ESI`/`RSI` source, `EDI`/`RDI` destination, `AL`/`EAX`/`RAX` value, `ECX`/`RCX` count.
- `rep` (count-terminated) for `MOVS`/`STOS`. `repe`/`repne` (flag-terminated, on `ZF`) for `SCAS`/`CMPS`.
- `DF`: `cld` = ascend, `std` = descend. The ABIs require `DF = 0` at every boundary with compiled code.

**Causal edges**

- Each iteration steps the pointer(s) by ±size, decrements `ECX`, then (for `repe`/`repne`) tests `ZF`. The register changes are the loop.
- `DF = 1` plus pointers at the last elements makes overlapping right-shifts safe.
- `SCAS` sets flags like `CMP acc, [EDI]`, so `repne scasb` stops on a match with `EDI` one past it.

**Boundary conditions**

- `ECX = 0` means zero iterations and no state change.
- `ECX` counts elements, not bytes.
- Partial writes (`mov cl, n`) leave stale upper bits in the count in both modes. A 32-bit write (`mov ecx, n`) is safe in 64-bit mode.
- `ECX = 0` after a scan is ambiguous. Read `ZF`.

**Next:** ch04.it07 (Lab: Unassisted Loops, Arithmetic Routines, and read/write Filters). You will write these routines without a template.
