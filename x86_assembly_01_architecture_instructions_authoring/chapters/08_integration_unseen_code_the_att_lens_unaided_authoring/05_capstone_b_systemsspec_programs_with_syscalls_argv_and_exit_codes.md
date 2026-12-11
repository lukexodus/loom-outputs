## Capstone B: Systems-Spec Programs with Syscalls, argv, and Exit Codes

### Advance Organizer

**Goal.** You get a short written specification (a "spec") for a small command-line tool. You turn it into a standalone NASM program that uses only system calls, with no libc. You build it for **x86-64 and x86-32**, test it against edge cases, and when it crashes you name the cause from GDB state.

**Refresher on direct prerequisites:**

- *ch08.it03 (four-column tracing):* one row per instruction, with columns for registers, flags, memory, and stack. You predict each row, then compare it against GDB.
- *ch05.it04 (initial process stack):* at `_start`, `[rsp]`/`[esp]` holds `argc`, followed by the `argv` pointers, a NULL, and then `envp`. There is no return address.
- *ch04.it07 (read/write filters):* `read` returns a byte count, `0` at EOF, or `-errno` (a value from −4095 to −1).

**The three new ideas in this unit:**

| # | New concept | One-line meaning |
| --- | --- | --- |
| 1 | **Process-level spec decomposition** | Split any tool into four slots: input source, transformation, output sink, and exit-code policy. |
| 2 | **Syscall-only skeleton (both ABIs)** | One reusable shape: `_start`, then an argv walk, a `.bss` buffer, a read/write loop, and error exits. |
| 3 | **Fault attribution from GDB state** | Map a crash (SIGSEGV, SIGFPE, SIGILL) to the CPU event and the instruction that caused it. |

**When this procedure applies:** any small tool whose behavior is fully described by what it reads, what it writes, and what number it returns to the shell. Typical examples are filters like `tr` and `cat`, argument echoers, and checkers.

**Spiral links:**

- In ch01.it08 you wrote straight-line syscall programs.
- In ch05.it04 you mapped the `_start` stack.
- In ch06.it04 you learned the System V argument registers. One reminder from there matters here: the 4th **syscall** argument goes in **R10**, not RCX, because `syscall` overwrites RCX.

This unit fuses all three, and it adds the one thing those labs skipped: **taking every return value seriously**.

---

### Entry Prediction

> [!question] Entry Prediction  
> A learner writes `upcase` with **one** `read` of up to 4096 bytes, converts the bytes, does **one** `write` of the converted bytes, and then calls `exit(0)`. It ignores all return values except using `read`'s count as the write length.
>
> Predict the output and `echo $?` for each command:
>
> 1. `printf 'hello\n' | ./upcase_naive`
> 2. `(printf 'ab'; sleep 1; printf 'cd\n') | ./upcase_naive`
> 3. `printf 'hi' | ./upcase_naive >&-` (the `>&-` closes standard output, fd 1)
>
> Which commands would convince the learner the program is correct, and which reveal the bugs?

> [!check]- Answer & Why
>
> 1. Prints `HELLO` with status 0. The whole input fits in one pipe chunk, so one `read` gets everything. This is the case that **falsely convinces**.
> 2. Prints only `AB` with status 0, and `cd` is lost.
>    - The first `read` returns as soon as *some* data is available: 2 bytes.
>    - A pipe delivers whatever is buffered when `read` runs. It does not wait for the requested 4096 bytes or for the full input.
>    - Getting fewer bytes than requested is called a **short read**. It is normal, not an error. Only a loop that keeps reading until `read` returns `0` handles it.
> 3. Prints nothing with status **0**.
>    - `write(1, …)` returns `-9` (−EBADF, "bad file descriptor") because fd 1 is closed.
>    - No signal arrives and nothing crashes. The kernel reported the failure **only through the return value**, and the program threw it away.
>    - The shell sees "success" for a run that produced no output. This is a **silent failure**.
>
> **Misconceptions refuted:** "success on one input proves the I/O loop right" (case 2 breaks it) and "failures arrive as signals" (case 3 breaks it).

---

### Conceptual Why + Worked Example

#### Step 1 — Decompose the spec into four slots

A **process** is a running program. From outside, the shell sees a process through only three channels:

- bytes it **reads** (usually file descriptor 0, standard input),
- bytes it **writes** (fd 1, standard output, or fd 2, standard error),
- one **exit status**, a number from 0 to 255 that the shell shows with `$?`.

Everything else is internal, so a spec is complete when it pins down all four slots below.

**Spec A (`upcase`).** Copy standard input to standard output, changing `a`–`z` to `A`–`Z` and leaving every other byte unchanged. Exit 0 when input ends normally, 1 if reading fails, and 2 if writing fails.

| Slot | Question to answer | `upcase` answer |
| --- | --- | --- |
| **Input source** | Where do bytes come from, and how do we know they ended? | fd 0, read in chunks until `read` returns 0 (EOF) |
| **Transformation** | What happens to each unit (byte, line, argument)? | if `'a' ≤ c ≤ 'z'`, then `c -= 0x20` |
| **Output sink** | Where do results go, and must all of them arrive? | fd 1, and every byte must be written (loop on short writes) |
| **Exit-code policy** | Which number means which outcome? | 0 = EOF reached, 1 = `read` returned −errno, 2 = `write` failed |

**Exit-status facts you will need when reading `$?`:**

- The status is the **low 8 bits** of the value passed to `exit`. So `exit(256)` shows up as `0`.
- If a **signal** kills the process, bash reports `128 + signal number`:
  - SIGSEGV (11) shows as **139**
  - SIGFPE (8) shows as **136**
  - SIGILL (4) shows as **132**
  - SIGPIPE (13) shows as **141**
- Keep the policy codes below 128 so they can never be confused with signal deaths.

#### Step 2 — Fill the syscall planning table for both ABIs

| Need | x86-64 (`syscall`) | x86-32 (`int 0x80`) |
| --- | --- | --- |
| `read(0, buf, n)` | rax=**0**, rdi=0, rsi=buf, rdx=n | eax=**3**, ebx=0, ecx=buf, edx=n |
| `write(1, p, len)` | rax=**1**, rdi=1, rsi=p, rdx=len | eax=**4**, ebx=1, ecx=p, edx=len |
| `exit(code)` | rax=**60**, rdi=code | eax=**1**, ebx=code |
| Result | rax | eax |
| Clobbered by the call | rax, **rcx, r11** | eax only |
| Safe to keep loop state in | rbx, rbp, r12–r15 (also rsi/rdi/rdx between calls) | esi, edi, ebp (ebx/ecx/edx are reloaded each call) |
| Buffer address | `lea rsi, [rel buf]` (RIP-relative) | `mov ecx, buf` (absolute) |

#### The skeleton as a structure

```mermaid
flowchart TD
    S["_start: no return address, no caller to protect"] --> R["read(0, buf, BUFSZ)"]
    R -->|"result negative (-errno)"| E1["exit(1): read error"]
    R -->|"result zero (EOF)"| E0["exit(0): success"]
    R -->|"result n > 0 (maybe short)"| X["transform n bytes in place"]
    X --> W["write(1, p, remaining)"]
    W -->|"result <= 0"| E2["exit(2): write error"]
    W -->|"0 < result < remaining: short write"| A["p += result; remaining -= result"]
    A --> W
    W -->|"remaining reaches 0"| R
```

Two loops are nested here:

- The **outer** loop reads until EOF.
- The **inner** loop writes until the current chunk is fully drained.

Every arrow out of a syscall corresponds to a branch on its return value. Each arrow you leave out is a bug that some input will eventually reach.

#### Worked example, x86-64: `upcase64.asm`

```nasm
; upcase64.asm — stdin -> ASCII uppercase -> stdout   (x86-64 Linux, no libc)
; exit: 0 = EOF reached, 1 = read error, 2 = write error
        BUFSZ     equ 4096
        SYS_READ  equ 0
        SYS_WRITE equ 1
        SYS_EXIT  equ 60

section .bss
buf:    resb BUFSZ                 ; zero-filled at load; costs no file space

section .text
global _start
_start:
        lea     r13, [rel buf]     ; r13 = &buf. syscall never touches r13
.read:
        mov     eax, SYS_READ      ; 32-bit write zero-extends: rax = 0
        xor     edi, edi           ; rdi = fd 0
        mov     rsi, r13           ; rsi = buffer
        mov     edx, BUFSZ         ; rdx = max bytes
        syscall                    ; rax = n | 0 | -errno; rcx, r11 trashed
        test    rax, rax           ; test ALL 64 bits: -errno is a 64-bit negative
        js      .read_err          ; SF=1 -> negative -> error
        jz      .eof               ; ZF=1 -> 0 -> end of input
        mov     r12, rax           ; r12 = n >= 1 (chunk length, maybe short)

        xor     ebx, ebx           ; rbx = i = 0
.xlat:                             ; post-test loop is safe: n >= 1 here
        movzx   eax, byte [r13 + rbx]  ; eax = c, upper bits clean
        sub     eax, 'a'           ; eax = c - 'a'
        cmp     eax, 25            ; one UNSIGNED compare covers both bounds
        ja      .next              ; c<'a' wrapped huge, or c>'z' -> skip
        sub     byte [r13 + rbx], 0x20 ; 'a'..'z' -> 'A'..'Z' in place
.next:
        inc     rbx
        cmp     rbx, r12
        jb      .xlat              ; unsigned: i < n

        mov     r14, r13           ; r14 = p (next byte to write)
.write:
        mov     eax, SYS_WRITE
        mov     edi, 1             ; fd 1
        mov     rsi, r14
        mov     rdx, r12           ; remaining bytes
        syscall
        test    rax, rax
        jle     .write_err         ; negative = -errno; 0 = no progress (would hang)
        add     r14, rax           ; advance by bytes ACTUALLY written
        sub     r12, rax           ; remaining -= written; sets ZF when done
        jnz     .write             ; short write -> write the rest
        jmp     .read              ; chunk drained -> next chunk

.eof:   xor     edi, edi           ; status 0
        jmp     .exit
.read_err:
        mov     edi, 1
        jmp     .exit
.write_err:
        mov     edi, 2
.exit:  mov     eax, SYS_EXIT
        syscall                    ; never returns
```

**Why each non-obvious line is there:**

- **`lea r13, [rel buf]` once, outside the loop.**
  - Because `syscall` clobbers only RAX, RCX, and R11, R13 survives every call.
  - RIP-relative addressing can't combine with an index register, so the loop uses `[r13 + rbx]` instead of `[rel buf + rbx]`.
- **`test rax, rax` / `js` / `jz`.** These three branches correspond to the three result classes.
  - Order doesn't matter here: one `test` sets SF and ZF together, and both branches read those same flags.
- **`sub eax,'a'` / `cmp eax,25` / `ja`.** This is the unsigned range trick.
  - For `c < 'a'`, the subtraction wraps to a huge unsigned value.
  - For `c > 'z'`, the result exceeds 25.
  - Either way, a single `ja` rejects it. A signed `jg` would wrongly accept bytes below `'a'`.
- **`jle .write_err` instead of `js`.**
  - A `write` that returns 0 for a non-zero length made no progress. Looping on it would hang forever, so the policy treats it as a failure.
- **`sub r12, rax` / `jnz`.**
  - The subtraction sets ZF exactly when nothing remains, so no separate `cmp` is needed.

**Build and run:**

```bash
nasm -f elf64 upcase64.asm -o upcase64.o
ld upcase64.o -o upcase64
printf 'hello\n' | ./upcase64; echo "status=$?"
(printf 'ab'; sleep 1; printf 'cd\n') | ./upcase64; echo "status=$?"
./upcase64 < /dev/null; echo "status=$?"
printf 'hi' | ./upcase64 >&-; echo "status=$?"
./upcase64 <&-; echo "status=$?"
```

**Predictions** (derived from the semantics above; confirm them on your VM):

| Command | Expected output | Expected status | Path taken |
| --- | --- | --- | --- |
| `printf 'hello\n'` | `HELLO` | 0 | one chunk, then EOF |
| delayed `ab` / `cd` | `ABCD` | 0 | two short reads, both handled |
| `< /dev/null` | nothing | 0 | first read returns 0 |
| `>&-` | nothing | **2** | write returns −9 (EBADF) |
| `<&-` | nothing | **1** | read returns −9 (EBADF) |

#### Four-column trace of the translate loop, input `"aZ"` (n = 2)

| Instruction | Registers after | Flags after (CF ZF SF) | Memory `buf[0..1]` |
| --- | --- | --- | --- |
| `movzx eax, byte [r13+0]` | eax=0x61, rbx=0 | unchanged | `61 5A` |
| `sub eax,'a'` | eax=0x00000000 | 0 1 0 | `61 5A` |
| `cmp eax,25` | eax=0 | **1 0 1** (borrow) | `61 5A` |
| `ja .next` | not taken (needs CF=0 and ZF=0) | — | `61 5A` |
| `sub byte [r13+0],0x20` | — | 0 0 0 | `41 5A` |
| `inc rbx` / `cmp rbx,r12` | rbx=1 | 1 0 1 | `41 5A` |
| `jb .xlat` | taken (CF=1) | — | — |
| `movzx` / `sub eax,'a'` | eax=0x5A−0x61=0xFFFFFFF9 | 1 0 1 | `41 5A` |
| `cmp eax,25` | — | **0 0 1** (0xFFFFFFF9 ≥ 25 unsigned) | `41 5A` |
| `ja .next` | **taken**: `'Z'` is skipped | — | `41 5A` |
| `inc rbx` / `cmp rbx,r12` | rbx=2 | 0 1 0 | `41 5A` |
| `jb .xlat` | falls through | — | output `"AZ"` |

**Trace of a short write** (a hypothetical kernel reply, which the contract allows):

- With r12=2, `write` returns 1.
- Then `add r14,1` gives p = buf+1, and `sub r12,1` gives r12=1 with ZF=0.
- `jnz` is taken, and the second `write` sends the last byte and returns 1.
- Now r12=0 and ZF=1, so the loop falls through to `jmp .read`.

Writes to a blocking pipe or regular file rarely come up short in practice. But the contract permits partial writes (for example, when the disk fills or a signal interrupts the call), so the loop costs four instructions and removes the question entirely.

#### The same program, x86-32: `upcase32.asm`

```nasm
; upcase32.asm — same spec, IA-32 int 0x80 ABI
        BUFSZ     equ 4096
        SYS_EXIT  equ 1
        SYS_READ  equ 3
        SYS_WRITE equ 4

section .bss
buf:    resb BUFSZ

section .text
global _start
_start:
.read:
        mov     eax, SYS_READ
        xor     ebx, ebx           ; fd 0
        mov     ecx, buf           ; bare label = absolute address
        mov     edx, BUFSZ
        int     0x80               ; eax = result; ALL other GPRs preserved
        test    eax, eax
        js      .read_err
        jz      .eof
        mov     esi, eax           ; esi = n (remaining)
        xor     edi, edi           ; edi = i
.xlat:
        movzx   eax, byte [buf + edi]  ; absolute disp32 + index: legal here
        sub     eax, 'a'
        cmp     eax, 25
        ja      .next
        sub     byte [buf + edi], 0x20
.next:
        inc     edi
        cmp     edi, esi
        jb      .xlat
        mov     ebp, buf           ; ebp = p (no frame in _start, so ebp is free)
.write:
        mov     eax, SYS_WRITE
        mov     ebx, 1
        mov     ecx, ebp
        mov     edx, esi
        int     0x80
        test    eax, eax
        jle     .write_err
        add     ebp, eax
        sub     esi, eax
        jnz     .write
        jmp     .read
.eof:   xor     ebx, ebx
        jmp     .exit
.read_err:
        mov     ebx, 1
        jmp     .exit
.write_err:
        mov     ebx, 2
.exit:  mov     eax, SYS_EXIT
        int     0x80
```

```bash
nasm -f elf32 upcase32.asm -o upcase32.o
ld -m elf_i386 upcase32.o -o upcase32
(printf 'ab'; sleep 1; printf 'cd\n') | ./upcase32; echo "status=$?"
```

**Differential divergence checklist** (from ch08), applied to this pair:

| Item | x86-64 | x86-32 |
| --- | --- | --- |
| Syscall mechanism and numbers | `syscall`; read 0, write 1, exit 60 | `int 0x80`; read 3, write 4, exit 1 |
| Argument registers | rdi, rsi, rdx | ebx, ecx, edx |
| Registers the call destroys | rax, rcx, r11 | eax only |
| Buffer addressing | `[rel buf]` loaded once into a base register | absolute `[buf + edi]` |
| Negative-result test width | `test rax, rax` (64-bit) | `test eax, eax` |

**AT&T lens** (for when `objdump -d` shows these binaries in its default syntax):

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `mov eax, 1` | `mov $0x1,%eax` |
| `lea r13, [rel buf]` | `lea buf(%rip),%r13` |
| `movzx eax, byte [r13+rbx]` | `movzbl (%r13,%rbx,1),%eax` |
| `sub byte [r13+rbx], 0x20` | `subb $0x20,(%r13,%rbx,1)` |
| `int 0x80` | `int $0x80` |

Read the source operand first, look for the `$` immediates and `%` registers, and let the `b`/`l` suffix tell you the operand size.

**Windows contrast.** Windows publishes no stable syscall numbers, so this program has no direct port. A Windows equivalent would call `ReadFile`, `WriteFile`, and `ExitProcess` from `kernel32.dll` using the x64 convention:

- arguments in RCX, RDX, R8, R9,
- 32 bytes of shadow space allocated by the caller,
- 16-byte alignment at each `call`.

The exit code is the argument to `ExitProcess`. The four-slot decomposition carries over unchanged.

---

### Faded Example

**Spec B (`argecho64`).** Write each command-line argument after the program name (`argv[1]` through `argv[argc-1]`) on its own line to stdout.

- Exit **2** (usage error) if there are no arguments.
- Exit **1** if any write fails.
- Exit **0** otherwise.
- An empty argument (`''`) prints as an empty line.

| Slot | Answer |
| --- | --- |
| Input source | the `argv` pointer array on the initial stack (no `read` at all) |
| Transformation | find each string's length with a byte-scan for NUL, then append `'\n'` |
| Output sink | fd 1, through a helper that loops on short writes |
| Exit-code policy | 2 usage, 1 write error, 0 success |

**Initial stack for `./argecho64 hi yo`** (contents are exact; addresses are symbolic, so read the real ones with GDB):

| Slot | x86-64 content | x86-32 slot |
| --- | --- | --- |
| `[rsp]` | argc = 3 | `[esp]` |
| `[rsp+8]` | pointer to `"./argecho64\0"` | `[esp+4]` |
| `[rsp+16]` | pointer to `"hi\0"` | `[esp+8]` |
| `[rsp+24]` | pointer to `"yo\0"` | `[esp+12]` |
| `[rsp+32]` | 0 (end of argv) | `[esp+16]` |
| `[rsp+40]…` | envp pointers, ending in 0 | `[esp+20]…` |

Fill in blanks **A–D**:

```nasm
; argecho64.asm
        SYS_WRITE equ 1
        SYS_EXIT  equ 60
section .data
nl:     db 10
section .text
global _start
_start:
        mov     r12, [rsp]          ; r12 = argc
        cmp     r12, 2
        ____    .usage              ; [A] which jump?
        lea     r13, [rsp + ___]    ; [B] r13 = &argv[1]
.next_arg:
        mov     rsi, [r13]          ; rsi = argv[i]
        test    rsi, rsi
        jz      .done               ; NULL slot ends argv
        xor     edx, edx            ; rdx = len = 0
.len:   cmp     byte [rsi + rdx], 0
        je      .have_len
        inc     rdx
        jmp     .len
.have_len:
        call    write_all           ; uses rsi, rdx
        test    rax, rax
        jnz     .fail
        lea     rsi, [rel nl]
        mov     edx, 1
        call    write_all
        test    rax, rax
        jnz     .fail
        add     r13, ___            ; [C] step to next argv slot
        jmp     .next_arg
.done:  xor     edi, edi
        jmp     .exit
.fail:  mov     edi, 1
        jmp     .exit
.usage: mov     edi, 2
.exit:  mov     eax, SYS_EXIT
        syscall

; write_all — homemade convention
;   in : rsi = pointer, rdx = length (0 allowed)
;   out: rax = 0 success | -errno | -1 if write made no progress
;   clobbers: rax, rcx, r11, rdi, rsi, rdx   (preserves r12, r13)
write_all:
.loop:  test    rdx, rdx
        jz      .ok
        mov     eax, SYS_WRITE
        mov     edi, 1
        syscall
        ; [D] three-way split on rax: negative / zero / positive
        ____________________
        ____________________
        ____________________
        add     rsi, rax
        sub     rdx, rax
        jmp     .loop
.ok:    xor     eax, eax
.ret:   ret
.stuck: mov     rax, -1             ; imm32 sign-extended to 64 bits
        ret
```

> [!question] Faded Steps A–D
>
> 1. **[A]** Which conditional jump, and why that family?
> 2. **[B]** What offset gives `&argv[1]`? What would it be on x86-32?
> 3. **[C]** What stride? What would it be on x86-32?
> 4. **[D]** Write the three lines that send negative results to `.ret`, zero to `.stuck`, and let positive results fall through.
> 5. Bonus: why is `call` legal from `_start` even though `_start` itself must never `ret`?

> [!check]- Answer & Why
>
> 1. **`jb .usage`.**
>    - `argc` is a count, so it is unsigned. `jb` (CF=1) means argc < 2.
>    - `jl` would also work in practice because argc is small, but choosing the family from the data's type is the habit that prevents bugs when values get large.
> 2. **`16`.**
>    - The slots are argc at +0 and argv[0] at +8, so argv[1] is at +16.
>    - On x86-32 the slots are 4 bytes wide, so it is `lea esi, [esp + 8]`.
> 3. **`8`** on x86-64 and **`4`** on x86-32. The stride is the pointer size.
> 4. The three lines:
>
>    
>
   ```nasm
           test    rax, rax
           js      .ret        ; -errno passes straight back to the caller
           jz      .stuck      ; zero progress -> report failure, avoid a hang
   ```
>
>    Positive values fall through to advance the pointer.
> 5. Bonus:
>    - `call` pushes a return address that `write_all`'s `ret` pops, so the helper is balanced.
>    - Only `_start` lacks a return address of its own.
>    - The helper uses no SSE or libc, so stack alignment doesn't matter here.
>    - R12 and R13 survive because the helper's documented clobber list excludes them, and `syscall` touches only RAX, RCX, and R11.
>
> **Verify:**
>
> 
>
```bash
nasm -f elf64 argecho64.asm -o argecho64.o && ld argecho64.o -o argecho64
./argecho64 hi '' yo; echo "status=$?"      # expect hi / (empty line) / yo, status 0
./argecho64; echo "status=$?"               # expect no output, status 2
./argecho64 hi >&-; echo "status=$?"        # expect status 1
gdb -q --args ./argecho64 hi yo
(gdb) starti
(gdb) x/5gx $rsp
(gdb) x/s *(char **)($rsp+16)
```
>
> The `x/5gx` line should show argc, three pointers, and a zero, matching the stack table. The last command should print the string `"hi"`.

---

### Boundary Conditions & Failure Modes

#### I/O boundaries the skeleton must survive

| Condition | What the kernel does | What a careless program does |
| --- | --- | --- |
| Short read (pipe, terminal, socket) | returns 1 ≤ n < requested | processes one chunk and exits, losing the rest |
| EOF | returns 0 | loops forever on 0, or writes 0 bytes and spins |
| Closed or bad fd | returns −9 (EBADF) | exits 0 with no output (silent failure) |
| Bad buffer pointer | returns −14 (EFAULT); **no signal** | carries on as if bytes arrived |
| Short write | returns 0 < k < len | drops the tail of the chunk |
| Write to a pipe with no reader | sends **SIGPIPE** (status 141); returns −32 (EPIPE) only if SIGPIPE is ignored | dies, which is acceptable for filters |

#### Signals are the exception, not the rule

Refuting the misconception "the kernel reports failures by signal":

- **When the kernel signals.** When *your own instruction* misbehaves in user mode, the **CPU** raises an exception and the kernel turns it into a signal. Examples: dereferencing NULL, or dividing by zero.
- **When the kernel returns a value.** When you *ask* the kernel to do something it can't, it answers through the return register.

The clearest demonstration is the same bad pointer in both roles:

| Same bad pointer, two roles | Outcome |
| --- | --- |
| `mov al, [0]` executed by your code | **SIGSEGV** (page fault in user mode) |
| `read(0, NULL, 10)`: the kernel touches address 0 on your behalf | returns **−14**, and the process keeps running |

You can watch SIGPIPE behave as described with this command:

```bash
yes | ./upcase64 | head -c 5; echo "upcase status=${PIPESTATUS[1]}"
```

Expect `YYYYY` (the output of `yes`, uppercased, cut to 5 bytes) and status 141. Once `head` exits, the next `write` delivers SIGPIPE.

#### Cross-ABI traps

- **`int 0x80` inside a 64-bit program.**
  - It uses the *32-bit* ABI: 32-bit numbers, and only the low 32 bits of the pointer arguments.
  - A `.bss` buffer in a non-PIE binary has a low address, so the call may happen to work.
  - A stack buffer near the top of the 47-bit user address space gets truncated, and `read` returns −14. Again, no signal.
- **Byte registers.** x86-32 has **no BPL, SIL, or DIL**. A key held in EBP must be copied to AL/BL/CL/DL before you can use it as a byte.
- **Forgetting `exit`.** `_start` has no return address:
  - A `ret` pops **argc** (e.g., 1) into RIP/EIP.
  - Falling off the end executes whatever bytes follow the code.

#### New concept: fault attribution from GDB state

When `$?` shows 128+N, the process died from a signal. Reproduce the crash under GDB and work out which CPU event caused it:

```bash
gdb -q --args ./prog arg1 arg2
(gdb) run < input.txt
(gdb) x/i $pc
(gdb) info registers
(gdb) p $_siginfo._sifields._sigfault.si_addr
(gdb) x/4gx $rsp
```

On x86-32 the last command becomes `x/4wx $esp`.

| Signal (`$?`) | CPU event behind it | Typical causes in syscall-only programs | What to check first |
| --- | --- | --- | --- |
| **SIGSEGV (139)** | page fault: unmapped page, or a write to read-only / execute from non-exec | NULL or garbage pointer (e.g., argv[1] read when argc=1), writing into `.text`, jumping into `.data`/`.bss` (pages without execute permission), `ret` from `_start` | `x/i $pc`: is $pc itself readable? Then compute the operand's effective address from registers and compare it with `si_addr` |
| **SIGSEGV (139)** | general protection fault (#GP) | privileged instruction such as `hlt` or `in` in user mode, misaligned `movaps`, non-canonical 64-bit address | `x/i $pc` names the instruction; `si_addr` is often 0 here and not meaningful |
| **SIGFPE (136)** | divide error (#DE) | `div`/`idiv` by zero, or a quotient too big for EAX/RAX (e.g., INT_MIN / −1) | `x/i $pc` shows a `div`/`idiv`; inspect the divisor, EDX:EAX, and RDX:RAX |
| **SIGILL (132)** | invalid opcode (#UD) | `ud2`; execution running into `db` data placed **inside `.text`**; a jump landing mid-instruction | `x/i $pc` decodes as `ud2` or `(bad)`; ask why control reached these bytes |

Two counter-intuitive rows deserve emphasis:

- **Executing data in `.data` gives SIGSEGV, not SIGILL.** The page lacks execute permission, so the CPU faults before it ever tries to decode the bytes.
- **A privileged instruction gives SIGSEGV, not SIGILL.** The opcode is valid; executing it in user mode is forbidden.

```mermaid
flowchart TD
    D["Status 128+N: reproduce under gdb, run to the signal"] --> P{"Does x/i $pc decode?"}
    P -->|"No: cannot access memory at $pc"| BT["Bad control transfer: inspect stack slots and last ret/jmp target (e.g. ret from _start popped argc)"]
    P -->|"Yes"| K{"Which signal?"}
    K -->|"SIGFPE"| F["div/idiv at $pc: divisor zero or quotient too large"]
    K -->|"SIGILL"| I["ud2 or (bad) bytes: find how execution reached data inside .text"]
    K -->|"SIGSEGV"| M{"Instruction has a memory operand?"}
    M -->|"Yes"| EA["Compute effective address from registers; compare with si_addr; check objdump -h permissions"]
    M -->|"No"| GP["#GP class: privileged instruction, alignment, or non-canonical address"]
```

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem — `xorfilt32` (x86-32, no hints)  
> **Spec:** Copy stdin to stdout with every byte XORed with a key. The key is the **first byte of `argv[1]`**.
>
> - Exit 2 if there is no `argv[1]` or it is the empty string.
> - Exit 1 on a read error, 3 on a write error, and 0 at EOF.
>
> Tasks:
>
> - (a) Fill the four-slot table.
> - (b) Write the full NASM program for `elf32`, including the build commands.
> - (c) Give three test commands that cover the success path, the usage error, and a write error, with their expected statuses.
> - (d) Explain why running the filter twice with the same key reproduces the input.

> [!check]- Answer & Why  
> **(a) Four slots:**
>
| Slot | Answer |
| --- | --- |
| Input | fd 0, read until 0 is returned; key from `argv[1][0]` |
| Transformation | `c ^= key` |
| Output | fd 1, with the full short-write loop |
| Exit policy | 0 EOF, 1 read error, 2 usage, 3 write error |
>
> **(b) Program:**
>
> 
>
```nasm
; xorfilt32.asm
        BUFSZ     equ 4096
        SYS_EXIT  equ 1
        SYS_READ  equ 3
        SYS_WRITE equ 4
section .bss
buf:    resb BUFSZ
section .text
global _start
_start:
        cmp     dword [esp], 2        ; argc >= 2 ?
        jb      .usage                ; check BEFORE touching argv[1]
        mov     eax, [esp + 8]        ; eax = argv[1] (4-byte slots)
        movzx   eax, byte [eax]       ; first byte, zero-extended
        test    eax, eax
        jz      .usage                ; empty string -> key would be NUL
        mov     ebp, eax              ; ebp = key; int 0x80 preserves it
.read:
        mov     eax, SYS_READ
        xor     ebx, ebx
        mov     ecx, buf
        mov     edx, BUFSZ
        int     0x80
        test    eax, eax
        js      .rerr
        jz      .eof
        mov     esi, eax              ; esi = n
        xor     edi, edi              ; edi = i
        mov     eax, ebp              ; AL = key: no BPL in 32-bit mode
.xlat:
        xor     [buf + edi], al
        inc     edi
        cmp     edi, esi
        jb      .xlat
        mov     edi, buf              ; edi = p
.write:
        mov     eax, SYS_WRITE
        mov     ebx, 1
        mov     ecx, edi
        mov     edx, esi
        int     0x80
        test    eax, eax
        jle     .werr
        add     edi, eax
        sub     esi, eax
        jnz     .write
        jmp     .read
.eof:   xor     ebx, ebx
        jmp     .exit
.rerr:  mov     ebx, 1
        jmp     .exit
.usage: mov     ebx, 2
        jmp     .exit
.werr:  mov     ebx, 3
.exit:  mov     eax, SYS_EXIT
        int     0x80
```
>
> 
>
```bash
nasm -f elf32 xorfilt32.asm -o xorfilt32.o && ld -m elf_i386 xorfilt32.o -o xorfilt32
```
>
> **(c) Tests:**
>
> 
>
```bash
printf 'abc\n' | ./xorfilt32 K | ./xorfilt32 K; echo "s=${PIPESTATUS[2]}"  # abc, s=0
./xorfilt32 < /dev/null; echo "s=$?"                                       # s=2
printf 'abc' | ./xorfilt32 K >&-; echo "s=$?"                              # s=3
```
>
> **(d) Why the round trip works:** XOR is its own inverse, because $(c \oplus k) \oplus k = c$ for each bit. A second pass restores every byte.
>
> **Two traps this spec tests:**
>
> - The argc check must come *before* reading `[esp+8]`. Otherwise, with no arguments, `[esp+8]` is the argv NULL terminator, and dereferencing it faults.
> - On x86-32 the key needs a byte register other than BPL, because BPL doesn't exist in 32-bit mode.

> [!question] Transfer — Attribute Three Faults  
> Three classmates' programs died. Name the signal's CPU cause, the root bug, and the fix for each.
>
> 1. **x86-64 port of `xorfilt`.**
>    - Status 139 when run with no arguments.
>    - At the signal, `x/i $pc` shows `movzx eax, byte [rax]`, and `info registers` shows rax = 0.
> 2. **x86-64 `upcase` variant.**
>    - Status 139 after printing its output correctly.
>    - At the signal, `x/i $pc` reports it cannot access memory, $pc is `0x1`, and the program was run with no arguments.
> 3. **`avglen` tool.**
>    - Spec: "print nothing; exit with average line length, total bytes ÷ newline count".
>    - Status 136 when stdin is `/dev/null`.
>    - `x/i $pc` shows `div ecx`, and ecx = 0.
>
> Then answer: which of these three would a test suite that runs only `printf 'hello\n' | ./prog` ever have caught?

> [!check]- Answer & Why
>
> 1. **Page fault, reading address 0.**
>    - The program skipped the `argc` check. With argc = 1, the slot at `[rsp+16]` is the NULL that ends argv, so `rax = 0`.
>    - `p $_siginfo._sifields._sigfault.si_addr` would show 0, which matches.
>    - Fix: `cmp qword [rsp], 2` / `jb .usage` before dereferencing.
> 2. **Bad control transfer.**
>    - $pc is not readable, so the fault happened at the *jump*, not at an instruction.
>    - The value 1 equals argc. The program ended with `ret` (or fell into one) instead of `exit`, so `ret` popped `[rsp]` = argc into RIP. Fetching an instruction at unmapped address 0x1 page-faults.
>    - Fix: end every path in the `exit` syscall.
> 3. **Divide error (#DE) delivered as SIGFPE.**
>    - Empty input gives zero newlines, so `div ecx` divides by 0.
>    - The spec's exit-code policy is incomplete: it never defined the zero-lines case.
>    - Fix: add a policy row (e.g., "no lines means exit 0") and branch with `test ecx, ecx` / `jz` before the `div`.
>
> **The test-suite question:** none of the three. Each bug lives on an edge (no arguments, wrong termination path, empty input) that a single happy-path input never reaches. This is the first misconception again: one passing input proves only one path.

---

### Retention Anchors

**Decision triggers:**

- *Reading a spec* → fill the four slots before writing any code. An empty slot (like the `avglen` zero case) is a missing exit-code row.
- *A syscall just returned* → branch three ways: negative, zero, positive. Only then use the value.
- *About to dereference `argv[i]`* → check argc first, or test the pointer against the NULL terminator.
- *`$?` is 128 or more* → a signal killed the process, so reproduce under GDB and start with `x/i $pc`.
- *x/i $pc can't read memory* → suspect a `ret` or `jmp` target, not the last arithmetic instruction.

**Invariants:**

- Inside the write loop: `p + remaining` = end of the current chunk.
- Before each `ret` in a helper: RSP/ESP equals its value at entry. `_start` never executes `ret`.
- Loop state lives only in registers the syscall preserves:
  - x86-64: anything except rax, rcx, r11.
  - x86-32: anything except eax (with ebx/ecx/edx reloaded before each call).

**Common error traps:**

| Trap | Correct form |
| --- | --- |
| One `read`, one `write` | outer read-until-0 loop plus inner write-until-drained loop |
| `js` only on write, so a 0 return spins | `jle` (or a separate `jz` to a failure path) |
| `test eax, eax` on a 64-bit syscall result (fragile habit) | `test rax, rax` |
| x86-64 syscall numbers in an `int 0x80` program (or the reverse) | match the table: read 0/3, write 1/4, exit 60/1 |
| Signed `jl` on argc or byte ranges | unsigned `jb`/`ja` for counts and the `sub`/`cmp 25`/`ja` range test |
| Assuming a bad buffer pointer crashes | the kernel returns −14 and only your own dereference faults |
| Executing data in `.data` and expecting SIGILL | that gives SIGSEGV (no execute permission); SIGILL needs bad bytes inside executable `.text` |

This closes the curriculum. You can now take a spec or an unseen binary and carry it through every stage on your own: from the four slots, to register plans for both ABIs, to working code, edge-case traces, and a named cause for every crash.
