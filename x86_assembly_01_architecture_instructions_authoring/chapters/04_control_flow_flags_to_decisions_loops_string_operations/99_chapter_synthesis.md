## Chapter 4 Synthesis: Control Flow: Flags to Decisions, Loops & String Operations

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    JMP["JMP: rewrites EIP/RIP, displacement measured from next instruction"]
    TBL["Jump table: jmp [table + idx*size], idx masked in range"]
    FLW["Flag writers: CMP TEST ADD SUB INC DEC"]
    FLG["Stored flags: CF ZF SF OF"]
    JCC["Jcc: reads flags, changes none, compares nothing"]
    FAM{"What is the data type?"}
    UNS["Unsigned: JB JBE JA JAE read CF and ZF"]
    SGN["Signed: JL JLE JG JGE read SF OF ZF"]
    STR["Structured code: if/else, while, for, do-while"]
    VAL["SETcc and CMOVcc: flags become a value"]
    STRI["String ops: MOVS STOS SCAS CMPS with ESI EDI ECX and DF"]
    REPX["rep repe repne: the loop lives inside one instruction"]
    LAB["Lab: syscall result, test first, then read/write loops and filters"]

    JMP -->|"indirect form"| TBL
    JMP -->|"made conditional by"| JCC
    FLW -->|"write"| FLG
    FLG -->|"read by"| JCC
    FLG -->|"read by"| VAL
    FLG -->|"ZF read by"| REPX
    JCC --> FAM
    FAM -->|"unsigned data"| UNS
    FAM -->|"signed data"| SGN
    UNS --> STR
    SGN --> STR
    UNS --> VAL
    SGN --> VAL
    STR -->|"skips and back edges use"| JMP
    STRI -->|"repeated by"| REPX
    REPX -->|"count in ECX, direction from DF"| STRI
    JCC -->|"after syscall, test result first"| LAB
    STR --> LAB
    STRI -->|"bulk copy and scan"| LAB
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode if confused |
| --- | --- | --- | --- |
| `JMP` vs `Jcc` | **JMP:** the redirect is unconditional (skip the else, loop back edge). | **Jcc:** the redirect depends on flags a prior instruction left. | A `Jcc` assumed to "compare" tests stale flags. A missing `jmp .done` lets `.then` fall into `.else`. |
| Direct vs indirect `jmp` | **Direct** (`EB rel8` / `E9 rel32`): the target is fixed at assembly time. | **Indirect** (`jmp reg` / `jmp [mem]`): the target is computed (jump table). | Mixing up register value vs memory contents. Table entries are 4 bytes in x86-32 and 8 in x86-64. An unmasked index jumps through garbage. |
| `CMP a,b` vs `TEST a,b` | **CMP:** relation or equality (`JE`, `JL`, `JB`, ...). | **TEST:** zero check (`test r,r`) or bit-mask check (`test r,mask`). | `cmp r,0` for "any bit set" is the wrong tool. `test` clears CF and OF, so `JC` after it is meaningless. |
| `JB/JA` vs `JL/JG` | **JB/JA:** unsigned data (sizes, counts, addresses). Reads CF and ZF. | **JL/JG:** signed data. Reads SF, OF, and ZF. | Same flags, opposite verdicts when the operands' top bits differ. Compiled-in bug that passes on small positive test values. |
| `JL` vs `JS` | **JL:** ordering after `CMP` (SF≠OF). | **JS:** the top bit of the last result. | `JS` after `CMP` is wrong whenever OF is set (overflow flips SF's meaning). |
| Branch vs `SETcc` vs `CMOVcc` | **Branch:** different code paths, or a guarded memory load. | **SETcc:** a 0/1 value. **CMOVcc:** pick one of two values (default already in the destination). | `SETcc` writes one byte only, so read all of EAX and you read stale bits. A `CMOVcc` memory source is always read, so a guarded load can fault. |
| Pre-test vs post-test loop | **Pre-test:** zero passes are possible. Exit with the opposite condition. | **Post-test:** at least one pass is guaranteed (or guard first). Repeat with the condition as written. | A post-test loop on empty input runs once and reads out of bounds. Writing `>` as the "opposite" of `<` drops the equal case. |
| `rep` vs `repe`/`repne` | **rep** (`MOVS`, `STOS`): stop on count only. | **repe/repne** (`SCAS`, `CMPS`): stop on count or on `ZF`. | `ECX = 0` after a scan is ambiguous (match on the last element, or no match). Read `ZF`. |
| `cld` vs `std` | **cld (DF=0):** ascending, the default, required at every ABI boundary. | **std (DF=1):** descending, for overlapping right-shifts with pointers at the last elements. | Leaving `DF=1` corrupts later compiled code. Forward copy over overlap duplicates data. |
| Raw `syscall` return vs libc call | **Raw syscall:** positive = count, 0 = EOF (`read`), -4095..-1 = -errno. | **libc:** returns -1 and sets `errno`. | Checking `== -1` on a raw return misses every error. Treating a negative count as nonzero makes a huge unsigned length. |
| Chunk state vs per-chunk position | **State across chunks** (total, in-word flag): initialize before the read loop. | **Position within one chunk:** reset after every `read`. | A total reset per chunk undercounts. An index that is never reset runs past the new chunk. |

### Interleaved Practice Set

> [!question] **Problem 1: One `cmp`, two families, one clobber**  
> `eax = 0xFFFFFFFF`, `ebx = 1`. The author wants `ecx = 1` exactly when `eax < ebx` for **signed** ints.
>
> 
>
```nasm
    cmp  eax, ebx
    xor  ecx, ecx
    setl cl
```
>
> (a) What does `ecx` hold at the end, and why? (b) Fix it. (c) If the data were unsigned, which condition suffix is correct and what would `cl` be?

> [!check]- Answer & Why  
> **(a)** `ecx = 0`. `xor ecx, ecx` runs *after* the `cmp` and overwrites the flags (ZF=1, SF=0, OF=0, CF=0). `setl` then sees SF = OF and writes 0. `SETcc` reads only the stored flags, never the original operands.
>
> **(b)** Zero the register *before* the compare:
>
> 
>
```nasm
    xor  ecx, ecx
    cmp  eax, ebx
    setl cl
```
>
> Now `0xFFFFFFFF - 1 = 0xFFFFFFFE` gives SF=1, OF=0. SF≠OF holds, so `cl = 1`. Signed -1 < 1 is true.
>
> **(c)** Use `setb`. As unsigned, 4294967295 vs 1: no borrow, CF=0, so `cl = 0`. The operands have different top bits, so the signed and unsigned families disagree on the same flags. The data's type, not the `cmp`, picks the family.

> [!question] **Problem 2: Branch-free clamp**  
> Clamp a **signed** 32-bit value in `eax` to the range 0..100 without branches. Then say how the unsigned case (max 100) differs.

> [!check]- Answer & Why
>
> 
>
```nasm
    xor   edx, edx        ; edx = 0 (before any cmp)
    cmp   eax, edx
    cmovl eax, edx        ; below 0 -> 0
    mov   edx, 100        ; mov sets no flags
    cmp   eax, edx        ; second cmp is required
    cmovg eax, edx        ; above 100 -> 100
```
>
> - Two bounds need **two** compares. One `cmp` cannot decide both.
> - `CMOVcc` has no immediate form, so the constants go in a register first.
> - The default (the original value) is already in the destination, and the move replaces it only when the condition holds.
> - Signed data takes `l`/`g`.
> - The unsigned case needs one `cmp eax, edx` with `edx = 100` and `cmova eax, edx`. The lower bound is free because an unsigned value cannot be below 0.

> [!question] **Problem 3: `repne scasb` aftermath**  
> Buffer of 16 bytes at `buf`, `edi = buf` (32-bit code):
>
> 
>
```nasm
    cld
    mov   ecx, 16
    xor   eax, eax        ; AL = 0
    repne scasb
    jne   .notfound
```
>
> Give `ECX`, `EDI - buf`, `ZF`, and the path taken for: **Case A**, first 0 byte at index 5. **Case B**, no 0 byte. **Case C**, first 0 byte at index 15. Then: (d) what if `ecx` were 0 on entry? (e) What goes wrong with `mov cl, 16` instead of `mov ecx, 16`?

> [!check]- Answer & Why
>
| Case | ECX | EDI - buf | ZF | Path |
| --- | --- | --- | --- | --- |
| A (index 5) | 10 | 6 | 1 | falls through (found) |
| B (none) | 0 | 16 | 0 | `jne .notfound` taken |
| C (index 15) | 0 | 16 | 1 | falls through (found) |
>
> - Each iteration steps `EDI` by 1 (DF=0), decrements `ECX`, then tests `ZF`. `EDI` ends one **past** the match, so the match is at `EDI - 1`.
> - B and C both end with `ECX = 0`. Only `ZF` tells them apart, so `ECX = 0` alone is ambiguous.
> - **(d)** `ECX = 0` means zero iterations and no state change. The flags are whatever an earlier instruction left, so the `jne` reads **stale** flags. Guard with `test ecx, ecx` / `jz` first.
> - **(e)** A partial write leaves stale upper bits in `ECX`. The count becomes huge and the scan runs past the buffer. A 32-bit `mov ecx, n` writes the full register (and clears bits 63:32 in 64-bit mode).

> [!question] **Problem 4: Find the bugs in a chunked newline counter**  
> x86-64 Linux. Goal: count `\n` bytes across all of stdin, read in chunks. `buf` is `BUFSZ` bytes.
>
> 
>
```nasm
    xor  ecx, ecx            ; total = 0
.read:
    xor  eax, eax            ; SYS_read
    xor  edi, edi            ; fd 0
    lea  rsi, [rel buf]
    mov  edx, BUFSZ
    syscall
    test rax, rax
    jz   .done
    xor  r8d, r8d            ; i = 0
.scan:
    cmp  byte [rsi + r8], 10
    jne  .next
    inc  ecx
.next:
    inc  r8
    cmp  r8, rdx
    jb   .scan
    jmp  .read
.done:
```
>
> Name three bugs and give a fix for each.

> [!check]- Answer & Why
>
> 1. **`total` lives in `rcx`, which `syscall` destroys** (`syscall` overwrites RCX and R11, and RAX with the result). Keep the total in a callee-safe spot such as `r9` or `r12`, initialized before `.read`. State spanning chunks must survive the syscall.
> 2. **Negative returns are never handled.** On error `rax` is in -4095..-1 (-errno). `test rax, rax` / `jz` catches only 0, so a negative value falls into `.scan` with a huge unsigned length. Add `js .error` right after the `test`. `JS` and `JZ` both read the same `test` flags, and neither changes them.
> 3. **The loop bound uses `rdx` (BUFSZ) instead of `rax` (bytes actually returned).** `read` does not promise a full chunk, so a short read scans stale bytes from the previous chunk. Fix: save `n` with `mov r10, rax` after the checks and compare `cmp r8, r10`.
>
> The post-test loop (`jb` repeating) is valid here only because the earlier `jz` guard ensures `n ≥ 1`. The unsigned `jb` fits because `n` is a count. After the error check it is nonnegative, and it is a size either way.

### Novel Transfer Challenge

> [!question] **Buffer classifier with table dispatch (x86-64, Intel syntax)**  
> Write a routine `classify` with `rdi = buf` and `rsi = n` (unsigned byte count, possibly 0). It must compute a 2-bit code:
>
> - bit 0 = 1 if **any** byte has its top bit set (`0x80`..`0xFF`)
> - bit 1 = 1 if the buffer contains a **0** byte
>
> Then it jumps through a 4-entry table of handlers `h_clean`, `h_nonascii`, `h_nul`, `h_both` indexed by the code. You may not call a library routine. Sketch the code and justify each design choice: how you scan for the 0 byte, how you detect top bits, how you build the code, how you guard the empty case and the table index, and which jump family you use for loop control.

> [!check]- Answer & Why
>
> 
>
```nasm
classify:
    test  rsi, rsi
    jz    .empty                 ; n == 0: no scan, flags would be stale
    mov   rdx, rdi               ; scasb advances rdi, so keep buf
    mov   rcx, rsi               ; full-width count (elements = bytes)
    xor   eax, eax               ; AL = 0 is the value to find
    cld                          ; DF = 0 before any string op
    repne scasb                  ; stops on match (ZF=1) or ECX=0
    setz  r8b                    ; read ZF NOW, before anything else writes flags
    movzx r8d, r8b               ; widen: setcc wrote only one byte

    xor   eax, eax               ; AL = running OR of all bytes
    xor   ecx, ecx               ; i = 0
.or:
    or    al, [rdx + rcx]
    inc   rcx
    cmp   rcx, rsi
    jb    .or                    ; post-test, repeat on condition as written
    test  al, 0x80               ; any top bit set in the OR?
    setnz al
    movzx eax, al
    lea   ecx, [rax + r8*2]      ; code = bit0 | (bit1 << 1)
    jmp   .dispatch
.empty:
    xor   ecx, ecx               ; code 0: clean
.dispatch:
    and   ecx, 3                 ; table has 4 entries: power of two, mask stays in range
    lea   rdx, [rel table]
    jmp   qword [rdx + rcx*8]    ; indirect jump, 8-byte entries in x86-64

table: dq h_clean, h_nonascii, h_nul, h_both
```
>
> - **NUL scan:** `repne scasb` is count-terminated and flag-terminated. `ECX` counts elements and equals bytes for `scasb`. A full 64-bit count is used, so there is no stale-upper-bits problem.
> - **ZF, not ECX:** the `setz` right after the scan converts the flag into a value. `ECX = 0` is ambiguous (a match on the last byte looks the same as no match).
> - **Empty guard:** with `n = 0` the scan performs zero iterations and leaves flags untouched, so the `setz` would read stale state. The `test rsi, rsi` / `jz` guard also makes the post-test loop safe, since it runs at least once.
> - **Top bits:** order is irrelevant and every byte must be visited, so OR-accumulate and test once. `test al, 0x80` is the bit-mask check, and `setnz` yields 0/1. Nothing needs signed ordering, so no `JL`/`JG` or `JS` is used.
> - **Loop control:** `n` is a size, so the unsigned `jb` is correct.
> - **Flag discipline:** the `xor`s that zero registers sit *before* the instruction whose flags are consumed, and `SETcc` and `lea` change no flags.
> - **Dispatch:** `and ecx, 3` keeps the index in range because the table size (4) is a power of two. The `jmp` is indirect through memory, using the 8-byte entry size of x86-64 (4 in x86-32).
