## Lab: Unassisted Loops, Arithmetic Routines, and read/write Filters

### Advance Organizer

**Goal.** Turn a short specification into a standalone NASM program for x86-32 and x86-64, predict its registers and flags by hand, then confirm the prediction in GDB.

**When this applies.** Use this procedure for any loop over bytes or array elements, and any program that reads input, changes it, and writes it out.

**Terms for this unit**

| Term | Plain meaning |
| --- | --- |
| **Routine** | Here, a labeled stretch of code inside `_start` that does one job |
| **Filter** | A program that reads standard input (descriptor 0), transforms it, and writes standard output (descriptor 1) |
| **EOF** (end of file) | No more input will arrive |
| **errno** | The kernel's number for *why* a request failed |
| **Buffer** | A block of memory that temporarily holds data |
| **Invariant** | A statement that is true every time execution reaches a given label |

**Prerequisite refreshers**

- **Syscalls (ch01.it08):** x86-32 uses `int 0x80` with arguments in EBX, ECX, EDX; x86-64 uses `syscall` with arguments in RDI, RSI, RDX.
- **DIV (ch03.it05):** `div r` divides the double-width pair in (E/R)DX:(E/R)AX, leaving the quotient in A and the remainder in D.
- **Shifts (ch03.it07):** SHL, SHR and SAR move bits and leave the last bit shifted out in CF.
- **Loops (ch04.it04):** A pre-test loop may run zero times; a post-test loop runs at least once.
- **SETcc and CMOVcc (ch04.it05):** These turn flags into values without a branch.
- **String instructions (ch04.it06):** REP forms use fixed registers (RSI, RDI, RCX) and require DF = 0 for forward movement.

**The procedure**

1. Write the specification, including the empty-input and error cases.
2. Assign every value a register.
3. For each loop, write its invariant.
4. Trace a tiny input by hand.
5. Build, run edge cases, and compare GDB's state with your trace.

---

> [!question] Entry Prediction  
> This x86-32 program is meant to echo its input. It assembles cleanly.
>
> 
>
```nasm
; naive.asm
section .bss
buf:    resb 64
section .text
global _start
_start:
    mov eax, 3          ; read(0, buf, 64)
    xor ebx, ebx
    mov ecx, buf
    mov edx, 64
    int 0x80
    cmp eax, -1         ; error check, C style
    je  fail
    mov eax, 4          ; write(1, buf, 64)
    mov ebx, 1
    mov ecx, buf
    mov edx, 64
    int 0x80
    xor ebx, ebx
    mov eax, 1
    int 0x80
fail:
    mov ebx, 1
    mov eax, 1
    int 0x80
```
>
> Predict the output and EAX after `read` for each run. `<&-` closes standard input before the program starts. `od` prints bytes in hex.
>
> 
>
```bash
nasm -f elf32 naive.asm -o naive.o && ld -m elf_i386 naive.o -o naive
printf 'hi' | ./naive | od -An -tx1
./naive <&- | od -An -tx1; echo ${PIPESTATUS[0]}
```

> [!check]- Answer & Why  
> **Run 1:** EAX = 2. The program still writes 64 bytes: `68 69` followed by 62 zeros. The 64 in EDX was a *maximum*, not a promise. (`od` may abbreviate repeated lines with `*`.)
>
> **Run 2:** EAX = `0xFFFFFFF7`, which is -9 (EBADF, "bad file descriptor"). It is not -1, so `je` is not taken. The program writes 64 zero bytes and exits with status 0, reporting success after a failure.

---

### Conceptual Why + Worked Example

#### Step 1: Read the raw result

The C library's `read()` returns -1 and stores the reason in a variable called `errno`. **That is the library's work, not the kernel's.** Your NASM program talks to the kernel directly, and the kernel puts one number in EAX/RAX.

| What happened | x86-32 EAX | x86-64 RAX | Meaning |
| --- | --- | --- | --- |
| 2 bytes delivered | `0x00000002` | `0x0000000000000002` | byte count |
| No more input | `0x00000000` | `0x0000000000000000` | EOF |
| stdin closed | `0xFFFFFFF7` | `0xFFFFFFFFFFFFFFF7` | -9 = -errno |

Errors always lie in **-4095 through -1**, and the errno is the negated value. Common numbers are 4 (EINTR, interrupted), 5 (EIO, I/O error), 9 (EBADF), 14 (EFAULT, bad address) and 32 (EPIPE, broken pipe).

Prove it with a probe that exits with the low byte of `read`'s result:

```nasm
; probe.asm (x86-64)
section .bss
buf:    resb 64
section .text
global _start
_start:
    xor eax, eax            ; read is syscall 0
    xor edi, edi            ; fd 0
    lea rsi, [rel buf]
    mov edx, 64
    syscall
after:
    mov edi, eax            ; exit status = low 8 bits
    mov eax, 60
    syscall
```

```bash
nasm -f elf64 -g -F dwarf probe.asm -o probe.o && ld probe.o -o probe
printf 'hi' | ./probe; echo $?                      # expect 2
./probe </dev/null; echo $?                         # expect 0
./probe <&-; echo $?                                # expect 247 (256 - 9)
(printf ab; sleep 1; printf cd) | ./probe; echo $?  # expect 2, timing-dependent
gdb -q -batch -ex 'break *after' -ex 'run <&-' -ex 'p/x $rax' ./probe
```

The fourth run shows a **short read**: `read` returns what is available now, even if more is coming.

#### Step 2: Test the result with the right flags

`syscall` and `int 0x80` do **not** set flags to describe the result. You must run `test` or `cmp` yourself.

For `read` and `write`, valid counts are never negative, so `test rax, rax` then `js fail` is enough. The general error test for any syscall is an **unsigned** comparison, `cmp rax, -4095` then `jae fail`. The immediate sign-extends to `0xFFFFFFFFFFFFF001`.

| RAX | RAX − (−4095) | CF | ZF | SF | OF | `jae` (CF=0) | `jge` (SF=OF), wrong choice |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | `0x1001` | 1 | 0 | 0 | 0 | not taken ✔ | taken ✘ |
| 0 | `0x0FFF` | 1 | 0 | 0 | 0 | not taken ✔ | taken ✘ |
| -9 | `0x0FF6` | 0 | 0 | 0 | 0 | taken ✔ | taken ✔ |

Viewed as unsigned numbers, the error codes are the very top of the range. A signed test would call every success an error.

#### Step 3: Audit a loop with an invariant table

Start concrete. This routine measures a NUL-terminated string (x86-64):

```nasm
; slen.asm
section .data
msg:    db "OK", 0
section .text
global _start
_start:
    lea rsi, [rel msg]
    xor ecx, ecx            ; length so far
next:
    cmp byte [rsi+rcx], 0
    je  done
    inc rcx
    jmp next
done:
    mov edi, ecx            ; exit status = length (expect 2)
    mov eax, 60
    syscall
```

| Arrival at `next` | RCX | Byte at `[rsi+rcx]` | ZF after `cmp` | Action |
| --- | --- | --- | --- | --- |
| 1 | 0 | `4F` ('O') | 0 | `inc` |
| 2 | 1 | `4B` ('K') | 0 | `inc` |
| 3 | 2 | `00` | 1 | go to `done` |

Now generalize the trace into a **loop-invariant table**:

| Audit question | Answer for `next` |
| --- | --- |
| **Invariant:** what is true on every arrival? | Bytes `0 .. rcx-1` are all non-zero |
| **Start:** true the first time? | Yes, RCX = 0 covers no bytes |
| **Keep:** does one pass preserve it? | `cmp` showed byte `rcx` is non-zero before `inc` |
| **Exit:** what do we know on leaving? | Byte `rcx` is zero and all earlier ones are not, so RCX is the length |
| **Progress:** what moves toward the exit? | RCX rises by 1 |
| **Flags:** who set what each `Jcc` reads? | `je` reads `cmp`, with nothing between them |

The last row catches this "shorter" version:

```nasm
next:
    cmp byte [rsi+rcx], 0
    inc rcx                 ; overwrites ZF
    jne next                ; tests RCX != 0, not the byte
```

At the NUL, `cmp` sets ZF = 1, then `inc` produces 3 and clears it. The loop runs past the string until it hits unmapped memory (SIGSEGV).

#### Step 4: Build the read-until-EOF skeleton

One `read` is not "the input". Keep reading until it returns 0, and never trust more than the returned count.

```mermaid
flowchart TD
    A["read_more: read at most BUFSZ bytes"] --> B{"result?"}
    B -- "0" --> C["at_eof: exit 0"]
    B -- "negative" --> D["fail: exit errno"]
    B -- "n > 0" --> E["scan: transform bytes 0 to n-1"]
    E --> F["drain: write the remaining bytes"]
    F -- "negative" --> D
    F -- "bytes still left" --> F
    F -- "none left" --> A
```

`write` returns a count too, and it can be smaller than requested. The inner `drain` loop advances the pointer and shrinks the count until nothing remains.

#### Worked example: an uppercase filter

**Specification:** copy stdin to stdout, changing bytes `a`–`z` to `A`–`Z`. Leave all other bytes alone. Exit 0 at EOF, or with the errno on failure.

**Register plan**

| Role | x86-64 | x86-32 |
| --- | --- | --- |
| Syscall number: read / write / exit | RAX: 0 / 1 / 60 | EAX: 3 / 4 / 1 |
| Descriptor, pointer, count | RDI, RSI, RDX | EBX, ECX, EDX |
| Valid bytes `n` | R8 | EDI |
| Index `i` | RCX | ESI |
| Changed by the kernel | RAX, RCX, R11 | EAX only |

```nasm
; upper.asm (x86-64)
%ifndef BUFSZ               ; lets the nasm command line override the size
%define BUFSZ 4096
%endif

section .bss
buf:    resb BUFSZ

section .text
global _start
_start:
read_more:
    xor eax, eax            ; read = 0
    xor edi, edi            ; stdin
    lea rsi, [rel buf]      ; reset the pointer: drain moves it
    mov edx, BUFSZ          ; never ask for more than buf holds
    syscall
    test rax, rax           ; make flags from the result
    jz  at_eof              ; 0 means EOF
    js  fail                ; negative means -errno
    mov r8, rax             ; n; RAX is needed again soon

    xor ecx, ecx            ; i = 0 for each new chunk
scan:
    cmp rcx, r8
    jae drain               ; pre-test: stop when i == n
    mov al, [rsi+rcx]
    cmp al, 'a'
    jb  skip                ; unsigned: bytes are 0..255
    cmp al, 'z'
    ja  skip
    sub byte [rsi+rcx], 32  ; 'a' - 'A' = 32
skip:
    inc rcx
    jmp scan

drain:                      ; RSI = first unsent byte, R8 = bytes left
    mov eax, 1              ; write = 1
    mov edi, 1              ; stdout
    mov rdx, r8
    syscall                 ; RCX and R11 are destroyed here
    test rax, rax
    js  fail
    add rsi, rax            ; skip the bytes the kernel accepted
    sub r8, rax             ; ZF = 1 when none are left
    jnz drain
    jmp read_more

at_eof:
    xor edi, edi
    mov eax, 60
    syscall
fail:
    neg eax                 ; -errno becomes errno
    mov edi, eax
    mov eax, 60
    syscall
```

**Why RCX is safe as the index:** `scan` contains no `syscall`. **Why `n` lives in R8:** it must survive repeated `write` requests, which destroy RCX.

**Invariants**

| Label | True on every arrival | Progress |
| --- | --- | --- |
| `read_more` | All earlier input is converted and written | `read` consumes input |
| `scan` | `0 ≤ rcx ≤ r8`; bytes before `i` are converted, the rest are original | RCX + 1 |
| `drain` | Bytes before RSI are written; R8 bytes starting at RSI are not | R8 − RAX |

#### Hand trace before running

Input is the four bytes `` a`z{ `` (`61 60 7A 7B`), chosen to sit on and just outside both range edges.

| RCX | AL | `cmp al,'a'` | `cmp al,'z'` | Result byte |
| --- | --- | --- | --- | --- |
| 0 | `61` | CF=0, ZF=1 | CF=1, ZF=0 | `41` |
| 1 | `60` | CF=1, `jb` taken | not run | `60` |
| 2 | `7A` | CF=0, ZF=0 | CF=0, ZF=1 | `5A` |
| 3 | `7B` | CF=0, ZF=0 | CF=0, ZF=0, `ja` taken | `7B` |

At RCX = 4, `cmp rcx, r8` gives ZF=1, CF=0, so `jae` leaves the loop. Predicted output: `` A`Z{ ``.

#### Check the trace, then stress it

```bash
nasm -f elf64 -g -F dwarf upper.asm -o upper.o && ld upper.o -o upper
printf 'a`z{' > t.bin
gdb -q ./upper
```

```text
(gdb) set disassembly-flavor intel
(gdb) break *scan
(gdb) run < t.bin > out.bin
(gdb) p $rcx
(gdb) p $r8
(gdb) x/4bx &buf
(gdb) p $eflags
(gdb) continue
```

Repeat the inspections at each stop. Then force chunk boundaries with a 3-byte buffer, and compare a large random input against the system's `tr` tool:

```bash
nasm -f elf64 -DBUFSZ=3 upper.asm -o u3.o && ld u3.o -o u3
printf 'hello, world\n' | ./u3
head -c 1000000 /dev/urandom > r.bin
./u3 < r.bin | cmp - <(tr a-z A-Z < r.bin) && echo PASS
objdump -d -M intel upper
```

#### The same filter on x86-32

```nasm
; upper32.asm
%ifndef BUFSZ
%define BUFSZ 4096
%endif
section .bss
buf:    resb BUFSZ
section .text
global _start
_start:
read_more:
    mov eax, 3
    xor ebx, ebx
    mov ecx, buf
    mov edx, BUFSZ
    int 0x80
    test eax, eax
    jz  at_eof
    js  fail
    mov edi, eax            ; n
    xor esi, esi            ; i
scan:
    cmp esi, edi
    jae drain_setup
    mov al, [buf+esi]
    cmp al, 'a'
    jb  skip
    cmp al, 'z'
    ja  skip
    sub byte [buf+esi], 32
skip:
    inc esi
    jmp scan
drain_setup:
    mov ecx, buf            ; first unsent byte
    mov edx, edi            ; bytes left
drain:
    mov eax, 4
    mov ebx, 1
    int 0x80                ; ECX and EDX survive
    test eax, eax
    js  fail
    add ecx, eax
    sub edx, eax
    jnz drain
    jmp read_more
at_eof:
    xor ebx, ebx
    mov eax, 1
    int 0x80
fail:
    neg eax
    mov ebx, eax
    mov eax, 1
    int 0x80
```

Build it with `nasm -f elf32 upper32.asm -o upper32.o && ld -m elf_i386 upper32.o -o upper32`.

**AT&T reading lens.** Source comes first, so `cmp` operands appear reversed while the flags stay the same.

| Intel | AT&T (GAS) |
| --- | --- |
| `test rax, rax` | `testq %rax, %rax` |
| `cmp rax, -4095` | `cmpq $-4095, %rax` |
| `cmp rcx, r8` | `cmpq %r8, %rcx` |
| `sub byte [rsi+rcx], 32` | `subb $32, (%rsi,%rcx)` |
| `div rbx` | `divq %rbx` |

**Windows contrast.** Windows programs call the `ReadFile` DLL function instead. It returns nonzero for success or zero for failure, and stores the byte count separately in memory you point it to. The reason for a failure comes from `GetLastError`. A pipe whose writer has closed typically reports failure with `ERROR_BROKEN_PIPE`, not a zero count. The "0 = EOF, negative = errno" rule is therefore **Linux raw-syscall specific**.

---

### Faded Example

**Specification (x86-64):** add three **unsigned** dwords into a 64-bit total and print it in decimal with a newline. Fill in the five blanks.

**Planned invariants**

- `sum_loop`: RAX equals the sum of elements `0 .. rcx-1`.
- `digit`: after `k` passes, the original total equals RAX × 10^k plus the number spelled by the `k` stored digits.

> [!question] Complete the routine
>
> 
>
```nasm
; sum.asm
section .data
arr:    dd 4000000000, 400000000, 95
NELEM   equ ($ - arr) / 4
section .bss
out:    resb 21                 ; up to 20 digits + newline
section .text
global _start
_start:
    lea rsi, [rel arr]
    xor eax, eax                ; sum
    xor ecx, ecx                ; i
sum_loop:
    cmp rcx, NELEM
    jae sum_done
    ; ??? (1) load element i into RDX, with a clean upper half
    add rax, rdx
    inc rcx
    jmp sum_loop
sum_done:
    lea rdi, [rel out+20]       ; fill the buffer from right to left
    mov byte [rdi], 10
    mov ebx, 10
digit:
    ; ??? (2) prepare the dividend
    div rbx
    ; ??? (3) convert the remainder to a character
    dec rdi
    mov [rdi], dl
    ; ??? (4) two instructions: repeat while digits remain
    ; ??? (5) two instructions: RDX = number of bytes to print
    mov rsi, rdi
    mov eax, 1
    mov edi, 1
    syscall                     ; one write, to keep the focus on digits
    xor edi, edi
    mov eax, 60
    syscall
```

> [!check]- Answer & Why
>
> 
>
```nasm
mov edx, [rsi+rcx*4]        ; (1)
xor edx, edx                ; (2)
add dl, '0'                 ; (3)
test rax, rax               ; (4)
jnz digit
lea rdx, [rel out+21]       ; (5)
sub rdx, rdi
```
>
> 1. A 32-bit write zeroes bits 63:32, which is correct for unsigned data. `movsxd` would treat 4000000000 as negative and print 105032799.
> 2. RDX still holds 95, the last element. Without clearing it, RDX:RAX ÷ 10 has a quotient too large for RAX. That raises #DE, delivered as SIGFPE.
> 3. The remainder is 0–9, and `'0'` through `'9'` are consecutive codes.
> 4. This is a post-test loop, so a total of 0 still prints `0`.
> 5. The end address minus the first used address gives the length.
>
| Pass | RAX before | Quotient | Remainder | Stored at |
| --- | --- | --- | --- | --- |
| 1 | 4400000095 | 440000009 | 5 | `out+19` |
| 2 | 440000009 | 44000000 | 9 | `out+18` |
| 3 | 44000000 | 4400000 | 0 | `out+17` |
| … | … | … | … | … |
| 10 | 4 | 0 | 4 | `out+10` |
>
> RDX = (`out+21`) − (`out+10`) = 11. Expected output is `4400000095`. In GDB, `break *sum_done` then `p $rax` checks the sum before any printing.

---

### Boundary Conditions & Failure Modes

| Mistake | Symptom | Test that exposes it | Fix |
| --- | --- | --- | --- |
| `cmp eax, -1` for errors | Errors treated as counts | `<&-` | `test` + `js` |
| Assuming a full count | Extra stale or zero bytes | `printf hi` | Use the returned count |
| One `write` per chunk | Lost output on a partial write | Code review (hard to trigger) | `drain` loop |
| Counter in RCX across `syscall` | Counter becomes a code address | Trace in GDB | Use a preserved register |
| `Jcc` right after a syscall | Branches on unrelated flags | Trace in GDB | `test` first |
| Total reset per chunk | Only the last chunk counted | `-DBUFSZ=1` | Initialize before `read_more` |
| Pre-test digit loop | Zero prints nothing | Empty input | Post-test loop |

**Porting trap.** An x86-32 loop can keep a pointer in ECX across `int 0x80`. Copying that habit to x86-64 fails because `syscall` overwrites RCX.

**Signals.** A signal is an asynchronous notice from the kernel. `-4` (EINTR) means one interrupted the request, and robust programs that handle signals retry. Writing to a pipe with no reader normally kills your program with SIGPIPE before you ever see `-32`.

**64-bit totals on x86-32.** Summing needs `add eax, [arr+ecx*4]` followed immediately by `adc edx, 0`. Printing needs **two divisions per digit**, high half first, so that neither quotient overflows:

```nasm
; in: EDX:EAX = value, EBX = 10, ECX = write position
digit:
    mov esi, eax            ; park the low half
    mov eax, edx
    xor edx, edx
    div ebx                 ; EAX = high quotient, EDX = remainder < 10
    mov edi, eax
    mov eax, esi            ; EDX:EAX = remainder:low
    div ebx                 ; EAX = low quotient, EDX = digit
    add dl, '0'
    dec ecx
    mov [ecx], dl
    mov edx, edi            ; new value is EDX:EAX
    mov esi, eax
    or  esi, edx            ; ZF = 1 only if both halves are zero
    jnz digit
```

---

### Exit Check (Unassisted Problem & Transfer)

Work all three without looking back.

> [!question] A. Trace an unseen loop  
> Predict EAX, ECX, CF and ZF at `after`.
>
> 
>
```nasm
; trace.asm (x86-32)
section .text
global _start
_start:
    mov ecx, 4
    xor eax, eax
    stc
top:
    adc eax, ecx
    dec ecx
    jnz top
after:
    mov ebx, eax
    mov eax, 1
    int 0x80
```

> [!check]- Answer & Why
>
| Pass | EAX, CF after `adc` | ECX, ZF, CF after `dec` |
| --- | --- | --- |
| 1 | 5, 0 (0 + 4 + 1) | 3, 0, 0 |
| 2 | 8, 0 | 2, 0, 0 |
| 3 | 10, 0 | 1, 0, 0 |
| 4 | 11, 0 | 0, 1, 0 |
>
> **EAX = 11, ECX = 0, CF = 0, ZF = 1.** The `stc` adds 1 on the first pass only. `dec` changes ZF but preserves CF. Verify with `break *after`, then `p $eax` and `p $eflags`; `echo $?` should show 11.

> [!question] B. Unassisted: a newline counter  
> Write it for **both** x86-32 and x86-64.
>
> - Read all of stdin and count bytes equal to 10 (newline).
> - Print the count in decimal followed by a newline. Assume it fits in 32 bits.
> - Exit 0 on success. On a syscall failure, exit with the errno.
> - Handle short reads and partial writes.
>
> Write your register plan and invariants first. Expected results: empty input → `0`; `printf 'a\nb'` → `1`; `printf '\n\n\n'` → `3`; `yes | head -100000` → `100000`; `<&-` → no output, status 9. Repeat with `-DBUFSZ=1`.

> [!check]- Answer & Why  
> Invariants: at `read_more`, the count covers every earlier chunk. At `scan`, it also covers bytes `0 .. i-1` of this chunk.
>
> 
>
```nasm
; lines32.asm
%ifndef BUFSZ
%define BUFSZ 4096
%endif
section .bss
buf:    resb BUFSZ
out:    resb 11             ; 10 digits + newline
section .text
global _start
_start:
    xor edi, edi            ; count: initialized ONCE
read_more:
    mov eax, 3
    xor ebx, ebx
    mov ecx, buf
    mov edx, BUFSZ
    int 0x80
    test eax, eax
    jz  print
    js  fail
    xor esi, esi            ; i: reset per chunk
scan:
    cmp esi, eax            ; n stays in EAX: no syscall in this loop
    jae read_more
    cmp byte [buf+esi], 10
    jne skip
    inc edi
skip:
    inc esi
    jmp scan
print:
    mov eax, edi
    mov ecx, out+10
    mov byte [ecx], 10
    mov ebx, 10
digit:
    xor edx, edx
    div ebx
    add dl, '0'
    dec ecx
    mov [ecx], dl
    test eax, eax
    jnz digit
    mov edx, out+11
    sub edx, ecx            ; length; ECX already points at the text
drain:
    mov eax, 4
    mov ebx, 1
    int 0x80
    test eax, eax
    js  fail
    add ecx, eax
    sub edx, eax
    jnz drain
    xor ebx, ebx
    mov eax, 1
    int 0x80
fail:
    neg eax
    mov ebx, eax
    mov eax, 1
    int 0x80
```
>
> **x86-64 changes:** use `syscall` with numbers 0, 1, 60 and arguments in RDI, RSI, RDX. Keep the count in R8, not RCX or R11. RCX can still be the index inside `scan`. Print through RSI so that the pointer is already the `write` argument. `lea` the addresses with `rel`.

> [!question] C. Transfer: state that crosses chunks  
> **New specification (x86-64):** copy stdin to stdout, but replace every run of spaces with a single space. It must work with `BUFSZ=3`.
>
> 
>
```bash
nasm -f elf64 -DBUFSZ=3 squeeze.asm -o s3.o && ld s3.o -o s3
printf 'a        b  c ' | ./s3; echo '|'      # expect: a b c |
head -c 1000000 /dev/urandom > r.bin
./s3 < r.bin | cmp - <(tr -s ' ' < r.bin) && echo PASS
```
>
> Before coding, decide: what must be remembered between two bytes, and when should it be initialized?

> [!check]- Answer & Why  
> Remember whether the previous input byte was a space. A run can straddle two reads, so initialize that flag **once**, not at `read_more`. Compact the buffer in place using a read index `i` and a keep index `j ≤ i`, so no unread byte is overwritten.
>
> **Invariant at `scan`:** `0 ≤ j ≤ i ≤ n`; bytes before `j` are the squeezed form of this chunk's first `i` bytes; R9 says whether the last byte examined was a space.
>
> 
>
```nasm
; squeeze.asm
%ifndef BUFSZ
%define BUFSZ 4096
%endif
section .bss
buf:    resb BUFSZ
section .text
global _start
_start:
    xor r9d, r9d            ; previous-was-space: ONCE
read_more:
    xor eax, eax
    xor edi, edi
    lea rsi, [rel buf]
    mov edx, BUFSZ
    syscall
    test rax, rax
    jz  at_eof
    js  fail
    mov r8, rax             ; n
    xor ecx, ecx            ; i
    xor edx, edx            ; j
scan:
    cmp rcx, r8
    jae flush
    mov al, [rsi+rcx]
    cmp al, ' '
    jne keep
    test r9d, r9d
    jnz drop                ; later space in a run
    mov r9d, 1
    jmp store
keep:
    xor r9d, r9d
store:
    mov [rsi+rdx], al
    inc rdx
drop:
    inc rcx
    jmp scan
flush:
    test rdx, rdx
    jz  read_more           ; whole chunk was dropped
drain:
    mov eax, 1
    mov edi, 1
    syscall
    test rax, rax
    js  fail
    add rsi, rax
    sub rdx, rax
    jnz drain
    jmp read_more
at_eof:
    xor edi, edi
    mov eax, 60
    syscall
fail:
    neg eax
    mov edi, eax
    mov eax, 60
    syscall
```
>
> Trace `a␠␠␠b` (`␠` = space): chunk `a␠␠` writes `a␠` and leaves R9 = 1. Chunk `␠b` drops its space and writes `b`. Resetting R9 at `read_more` would wrongly output two spaces.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A syscall just returned | `test`/`cmp` the result before any `Jcc` |
| `read` | Loop until 0; process only the returned count |
| `write` | Loop until no bytes are left |
| State that spans chunks (total, flag) | Initialize before the read loop |
| Position within one chunk | Reset after each `read` |
| `div` | Set up the high half every time |
| Value must survive `syscall` | Keep it out of RAX, RCX and R11 |

**Invariants to say aloud**

- Raw results: positive = count, 0 = EOF (for `read`), -4095..-1 = -errno.
- Before `scan`, `n ≤ BUFSZ`; inside it, `i < n` whenever a byte is accessed.
- In `drain`, pointer + bytes left stays at the end of the valid data.

**Common error traps**

- A raw syscall does **not** return -1 and set `errno`.
- `read` does **not** promise the full count.
- `inc` and `dec` change ZF even though they preserve CF.
- Passing one test input proves little. Test empty input, closed input, range edges and a tiny buffer.
