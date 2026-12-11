## Calling libc from NASM: gcc Linking, PLT Stubs, and Variadic Calls

### Advance Organizer

**Where you are.** In Chapter 6 you wrote routines that obey the cdecl and System V rules. Every program so far began at your own `_start` and reached the kernel with `int 0x80` or `syscall`. This unit reverses the direction. Your code becomes the *caller* of code you did not write: **libc**, the C standard library, a shared file of ready-made functions such as `printf` and `puts`.

**Refreshers (one sentence each):**

- **ch06.it02 (cdecl):** x86-32 pushes arguments right to left, and the caller removes them with `add esp, N`.
- **ch06.it04 (System V AMD64):** the first six integer or pointer arguments travel in RDI, RSI, RDX, RCX, R8, R9, and the result returns in RAX.
- **ch06.it05 (alignment):** RSP must be 0 mod 16 immediately before every `call`.
- **ch01.it05 (build loop):** `nasm` makes an object file, a linker joins it into an ELF executable, and `echo $?` shows the exit status.

**Problem solved.** A raw `write` syscall cannot format a number as decimal text, but `printf` can. libc needs setup you never wrote: startup code that runs before your code, and a loader that maps libc into memory. This unit adds three ideas:

1. **Linking with `gcc`** (`-m32`, `-no-pie`) so the C startup files, `main`, and libc symbols exist.
2. **`call printf` does not enter libc directly.** It reaches libc through a **PLT stub** and a **GOT slot**, which you will trace in GDB.
3. **Variadic calls:** on x86-64, `AL` carries a vector-register count; on x86-32, the caller removes the pushed arguments.

*Default assumed here:* a Debian/Ubuntu-family local VM with glibc and GNU binutils. Section names and stub shapes in the PLT vary slightly between distros.

> [!question] Entry Prediction  
> You write a NASM file that defines a label `main`, containing `call printf`. You link it with `gcc`. Before reading on, commit to answers:  
> (a) At process start, does the ELF entry point equal the address of `main`?  
> (b) Right after the single `call printf` instruction executes, is RIP inside libc's `printf` code?

> [!check]- Answer & Why  
> **(a) No.** The entry point is `_start`, which comes from a startup object file (`crt1.o`) that `gcc` adds to the link. `_start` reads the initial stack you studied in ch05.it04, calls libc's startup function, and that function finally calls `main`. `main` is an ordinary function with a return address, not a starting point.  
> **(b) No.** The `call` lands on a small stub named `printf@plt` that lives *inside your own executable*. That stub jumps through a pointer slot that the dynamic linker fills with libc's real `printf` address. You will confirm both claims in GDB below.

### Concrete-to-Abstract Model

**Concrete case (x86-64).** Save as `hello64.asm`:

```nasm
default rel                      ; [sym] means [rel sym] by default
extern printf                    ; symbol defined in libc, not here
global main                      ; gcc's startup code looks for "main"

section .data
fmt:    db "answer=%d", 10, 0    ; format string: NUL-terminated

section .text
main:
    push rbp                     ; entry RSP = 8 mod 16; this push makes it 0
    lea  rdi, [rel fmt]          ; arg 1: pointer to the format string
    mov  esi, 42                 ; arg 2: the %d value (32-bit write zeroes upper half)
    xor  eax, eax                ; AL = 0: no vector registers carry arguments
    call printf wrt ..plt        ; go through the PLT, even if built as PIE
    xor  eax, eax                ; main's return value = exit status 0
    pop  rbp
    ret                          ; returns into libc's startup code, which exits

section .note.GNU-stack noalloc noexec nowrite progbits
```

The last line tells the linker the stack need not be executable. Without it, newer `ld` versions typically warn.

```bash
nasm -f elf64 hello64.asm -o hello64.o
gcc -no-pie hello64.o -o hello64
./hello64 ; echo $?
```

Expected behavior: the program prints `answer=42` and a newline, and the exit status is `0`. To see the real link steps (`crt1.o`, libc, the dynamic linker path), run `gcc -### hello64.o -o hello64`. This prints the commands without executing them.

**Hand trace** (RSP shown mod 16):

| # | Instruction | RSP mod 16 | State after it |
| --- | --- | --- | --- |
| 0 | libc startup executes `call main` | 0 before | return address pushed |
| 1 | `main` entry | 8 | `[rsp]` = return address into libc startup |
| 2 | `push rbp` | 0 | `[rsp]` = caller's RBP, `[rsp+8]` = return address |
| 3 | `lea rdi, [rel fmt]` | 0 | RDI = address of `"answer=%d\n"` |
| 4 | `mov esi, 42` | 0 | RSI = 42 |
| 5 | `xor eax, eax` | 0 | RAX = 0, so AL = 0 |
| 6 | `call printf wrt ..plt` | 0 before, 8 inside | `[rsp]` = address of step 7; RIP = `printf@plt` |
| 7 | back from `printf` | 0 | RAX = 10 (characters printed); RDI, RSI, RDX, RCX, R8–R11 are junk |
| 8 | `xor eax, eax` | 0 | RAX = 0 |
| 9 | `pop rbp`, `ret` | 8 → 16 | RIP returns into libc startup; EAX becomes the exit status |

**Structure.** Every hop in the path:

```mermaid
flowchart TD
  K["kernel: execve loads ELF, jumps to entry"] --> S["_start (crt1.o, linked in by gcc)"]
  S --> L["__libc_start_main (libc)"]
  L --> M["main (your NASM code)"]
  M -->|"call printf wrt ..plt"| P["printf@plt stub (inside your executable)"]
  P -->|"jmp through GOT slot"| G{"GOT slot holds?"}
  G -->|"lazy binding, first call"| R["dynamic linker resolver"]
  R -->|"writes real address into slot, jumps"| F["printf (libc code)"]
  G -->|"already resolved"| F
  F -->|"ret"| M
  M -->|"ret"| X["libc startup calls exit(EAX)"]
```

**Terms.** The **PLT** (procedure linkage table) is a block of tiny stubs in your executable, one per imported function. The **GOT** (global offset table) is a table of pointer slots in your executable. The **dynamic linker** (`ld.so`) is the loader helper that maps libc and fills GOT slots with real addresses. **Lazy binding** means a slot is filled at the first call; `-Wl,-z,now` makes the loader fill every slot at startup. **PIE** (position-independent executable) means the program is loaded at a randomized base address.

**Invariant.** Your code never knows where libc's `printf` lives. It calls a fixed address inside its own image (the stub). The stub jumps through a slot the loader fills in. So the call is always `main → stub → [slot] → libc`.

### Worked -> Faded Practice + Misconception Repair

**Divergence table (x86-32 vs x86-64, with Windows x64 contrast):**

| Aspect | x86-32 cdecl | x86-64 System V | Windows x64 (reading contrast only) |
| --- | --- | --- | --- |
| Link command | `gcc -m32 -no-pie` | `gcc -no-pie` (PIE works with `wrt ..plt`) | different toolchain, not on this VM |
| Arguments | pushed right to left | RDI, RSI, RDX, RCX, R8, R9, then stack | RCX, RDX, R8, R9, then stack |
| Variadic extra | none: caller cleans because only it knows the count | `AL` = vector-register count (0 here) | no `AL` convention |
| Cleanup | `add esp, N` after the call | `add rsp, N` only for stack arguments | caller owns 32 bytes of shadow space |
| ESP/RSP at `main` entry | 12 mod 16 | 8 mod 16 | 8 mod 16 |
| Before `call` | 0 mod 16 | 0 mod 16 | 0 mod 16 |

Windows x64 `main` would use `sub rsp, 40` (32 bytes of shadow space plus 8 bytes to fix alignment), `lea rcx, [rel fmt]`, and `mov edx, 42`. Windows 32-bit `printf` is also cdecl. A **stdcall** callee cleans its own arguments with `ret N`, which requires a fixed argument count. That is why a variadic function cannot be stdcall.

**Worked example (x86-32).** Save as `hello32.asm`:

```nasm
extern printf
global main

section .data
fmt:    db "answer=%d", 10, 0

section .text
main:
    push ebp                    ; entry ESP = 12 mod 16 -> 8
    mov  ebp, esp
    push dword 42               ; arg 2 first (right to left): ESP = 4
    push dword fmt              ; arg 1 (an absolute address): ESP = 0
    call printf                 ; ESP is 0 mod 16 here
    add  esp, 8                 ; caller removes both arguments (cdecl)
    xor  eax, eax
    pop  ebp
    ret

section .note.GNU-stack noalloc noexec nowrite progbits
```

```bash
sudo apt install nasm gcc gdb binutils gcc-multilib
nasm -f elf32 hello32.asm -o hello32.o
gcc -m32 -no-pie hello32.o -o hello32
./hello32 ; echo $?
```

`-no-pie` is required here because `push dword fmt` encodes an absolute address, which a randomly relocated 32-bit image cannot support. Let E be ESP at `main`'s first instruction:

| Address | Contents | Written by |
| --- | --- | --- |
| E | return address into libc startup | startup's `call main` |
| E−4 | saved EBP | `push ebp` |
| E−8 | `42` (argument 2) | `push dword 42` |
| E−12 | address of `fmt` (argument 1) ← ESP at `call` | `push dword fmt` |
| E−16 | return address into `main` | `call` |

Check against the balance audit: after `call` returns, ESP = E−12. Then `add esp, 8` gives E−4, and `pop ebp` gives E. That equals the entry value, so `ret` is safe.

**AT&T reading lens** (same instructions, source first):

```asm
# x86-64                          # x86-32
leaq  fmt(%rip), %rdi             pushl $42
movl  $42, %esi                   pushl $fmt
xorl  %eax, %eax                  call  printf
call  printf@PLT                  addl  $8, %esp
```

`call printf@PLT` is the AT&T spelling of NASM's `call printf wrt ..plt`.

**Faded example.** Same program, but now `printf("%s=%d\n", name, 7)` with three arguments. Fill in the blanks:

```nasm
section .data
fmt:    db "%s=%d", 10, 0
name:   db "count", 0

section .text
main:
    push ebp
    mov  ebp, esp
    sub  esp, ____        ; (a) pad bytes so ESP is 0 mod 16 after the pushes
    push dword 7
    push dword ____       ; (b)
    push dword ____       ; (c)
    call printf
    add  esp, ____        ; (d) bytes of arguments to remove
    xor  eax, eax
    leave                 ; mov esp, ebp ; pop ebp
    ret
```

> [!question] Faded Step  
> Give (a)–(d). Then state ESP mod 16 at the `call` and what would happen to alignment if you deleted the `sub`.

> [!check]- Answer & Why  
> **(a) 12.** After `push ebp`, ESP ≡ 8 (mod 16). The three arguments take 12 bytes. Adding a 12-byte pad gives 24 bytes total, which is ≡ 8 (mod 16), so ESP lands on 0 mod 16.  
> **(b) `name`** and **(c) `fmt`.** Right-to-left order pushes `7` first, then `name`, then `fmt`, so the format string ends up at the lowest address, `[esp]`.  
> **(d) 12.** The caller removes only the three arguments. `leave` then restores ESP from EBP, which discards the pad. If you skipped `leave`, you would need `add esp, 24` to remove arguments and pad together.  
> Without the `sub`, ESP at the call would be 8 − 12 = −4 ≡ 12 (mod 16), a misaligned call. A mismatch like this may or may not fault, depending on the libc version and which format directives run. The bug exists either way.

> [!warning] Misconception 1: "`call printf` jumps directly into libc's code."  
> **Refutation:** in your own executable, `call` targets the stub `printf@plt`. Verify it:
>
> 1. `objdump -d -M intel hello64 | grep -A3 'printf@plt>:'` shows the stub. It is a jump through a memory slot (on distros built with IBT it may begin with `endbr64`).
> 2. `objdump -R hello64` lists a `JUMP_SLOT` relocation for `printf`, which is the GOT slot the loader must fill.
> 3. In GDB: `break main`, `run`, `stepi` until the `call`, then `stepi` once more and run `x/3i $pc`. RIP is inside your executable's PLT. Take the slot address from the `jmp` line and run `x/gx <slot>` and `info symbol <value>`.
> 4. Rebuild with `-Wl,-z,lazy`, then compare the slot *before* and *after* the first `call`. Under lazy binding it should first point back into your own PLT area and afterwards point at libc's `printf`. With `-Wl,-z,now` it should already point into libc.
>
> **Repair:** libc's code is reached by `call → stub → [GOT slot] → libc`, and the slot's content depends on when the loader fills it.

> [!warning] Misconception 2: "Execution begins at `main`."  
> **Refutation:** run `objdump -f hello64` and `nm hello64 | grep -wE '_start|main'`. The "start address" matches `_start`, not `main`. Then in GDB at `break main` + `run a b`, run `x/a $rsp`. The return address sits inside a libc startup function, and `p $edi` should be 3 (the program name plus two arguments). On x86-32 the same values sit on the stack: `[esp+4]` = argc, `[esp+8]` = argv.
>
> **Repair:** `_start` (from `crt1.o`) consumes the raw initial stack from ch05.it04, and libc's startup calls `main` with ordinary ABI arguments. When `main` returns, libc calls `exit`, which flushes `printf`'s buffered output. If you bypassed that with a raw `exit` syscall, text may be lost when stdout is a pipe or file.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> (a) Why must the *caller* remove arguments in a variadic call on x86-32? (b) What does `xor eax, eax` before `call printf` tell the callee on x86-64, and why is `mov al, 0` less safe as a habit than `xor eax, eax`?

> [!check]- Answer & Why  
> **(a)** Only the caller knows how many arguments it pushed. `printf` discovers the count at run time by reading the format string, which is too late for a callee-cleans `ret N` instruction whose N is fixed at assembly time. This is why variadic functions use cdecl.  
> **(b)** `AL` is an upper bound on how many vector registers (a register family you meet next chapter) carry arguments. Your arguments are all integers or pointers, so the value is 0. The ABI requires a valid value, so garbage in AL is a contract violation. `xor eax, eax` zeroes all of RAX with a short encoding and avoids a partial-register write that merges with stale upper bits. On Windows x64 there is no `AL` convention at all.

> [!question] Exit Check 2: Novel application  
> Write an x86-64 `main` that calls `printf("%d %d %d %d %d %d %d\n", 1, 2, 3, 4, 5, 6, 7)`, with the format string at label `fmt`. State which values travel in registers, which on the stack, and the RSP mod 16 at the call.

> [!check]- Answer & Why
>
> 
>
```nasm
main:
    push rbp                 ; RSP = 0 mod 16
    push qword 7             ; stack argument 7th integer (pushed first)
    push qword 6             ; 6th integer: now at [rsp]
    lea  rdi, [rel fmt]
    mov  esi, 1
    mov  edx, 2
    mov  ecx, 3
    mov  r8d, 4
    mov  r9d, 5
    xor  eax, eax
    call printf wrt ..plt
    add  rsp, 16             ; caller removes the two stack arguments
    xor  eax, eax
    pop  rbp
    ret
```
>
> There are eight integer-class arguments in total (the format pointer plus seven values). Six fit in registers: RDI = fmt, RSI = 1, RDX = 2, RCX = 3, R8 = 4, R9 = 5. The last two go on the stack in 8-byte slots, right to left, so `6` sits at `[rsp]` and `7` at `[rsp+8]`. Alignment works out: after `push rbp`, RSP ≡ 0; two 8-byte pushes add 16, so RSP is still 0 mod 16 at the call. With five or fewer values there would be no stack arguments and no `add rsp`. On Windows x64 the same call would use RCX, RDX, R8, R9 plus stack slots above the 32-byte shadow space.

### Retention Anchors

**Core primitives**

- `gcc` link = your `.o` + `crt1.o` (`_start`) + libc + dynamic linker path. Define `main`, not `_start` (a second `_start` typically causes a duplicate-symbol link error).
- Imported function call: `call printf wrt ..plt` (x86-64) or `call printf` with `-m32 -no-pie` (x86-32).
- x86-64 variadic: `xor eax, eax` before the call when no vector registers carry arguments.
- x86-32 variadic: push right to left, then `add esp, N`.

**Causal edges**

- `main` is entered via a `call`, so RSP is 8 mod 16 (x86-64) or ESP is 12 mod 16 (x86-32). One push or a `sub` then re-aligns the stack for your own call.
- `call` pushes a return address and lands on the PLT stub. The stub jumps through a GOT slot. The loader (at startup or at first call) puts libc's address there.
- Only the caller knows a variadic argument count, so the caller cleans the stack.
- The return value in EAX/RAX is the number of characters printed. Move your own status into EAX before `ret`, because it becomes the exit status.

**Boundary conditions**

- 32-bit absolute addresses (`push dword fmt`) need `-no-pie`. 64-bit code uses `[rel sym]` and `wrt ..plt` and works in both modes.
- Skipping alignment may or may not fault, depending on libc and format directives. Diagnose with `p $rsp & 0xf` and `x/i $pc` at the fault.
- Bypassing libc's exit path (raw `exit` syscall) can lose buffered `printf` output when stdout is not a terminal.
- Windows x64 needs shadow space and has no `AL` rule, so this code does not port directly.

**Next:** ch06.it08, Lab: Unassisted ABI-Conformant Routines with a C Harness.
