## Asking the Kernel: Linux System Calls via int 0x80 and syscall

### Advance Organizer

**Where you are.** You can name registers and copy values into them. Nothing you have learned yet lets a program *do* anything outside the CPU, not even finish cleanly.

**What you need from before:**

- **Registers:** `EAX` is the low 32 bits of `RAX`, so they are two views of one storage location.
- **MOV:** in Intel order, `mov rdi, rax` copies RAX into RDI and leaves RAX unchanged.

**What this unit solves.** You will learn how a program asks Linux to act for it, how that request is laid out in registers on x86-32 and x86-64, and what status a finished program reports.

The code here shows only the key instructions. The rest of the source file and the commands that build it come in the next unit.

### Entry Prediction

> [!question] Commit before reading  
> A **64-bit** program should end and report the number 7. Which fragment does it?
>
> - **A:** `mov rax, 1`, `mov rbx, 7`, `syscall`
> - **B:** `mov rax, 60`, `mov rdi, 7`, `syscall`
> - **C:** `mov rax, 60`, `mov rdi, 7`, `int 0x80`

> [!check]- Answer & Why  
> **B.** The kernel expects particular numbers in particular registers, and the instruction you use to call it decides which set of rules applies. A uses 32-bit habits with a 64-bit instruction. C uses 64-bit values with the 32-bit instruction.

### Concrete-to-Abstract Model

#### A grounded case: end with status 7 (x86-32)

```nasm
mov eax, 1
mov ebx, 7
int 0x80
```

`?` means "whatever was left there before".

| Step | EAX | EBX | What happened |
| --- | --- | --- | --- |
| start | `?` | `?` | Nothing yet |
| `mov eax, 1` | `0x00000001` | `?` | Chose service 1, which is "exit" |
| `mov ebx, 7` | `0x00000001` | `0x00000007` | Supplied the status |
| `int 0x80` |  |  | Kernel reads both registers and ends the program with status 7 |

#### Why you have to ask

- The **kernel** is the core of the operating system. It controls the hardware and every running program.
- A **process** is one running program.
- The CPU runs in one of two privilege levels that matter here. Your code runs in **user mode**, where instructions that control the machine are forbidden. The kernel runs in **kernel mode**, where they are allowed.
- A **system call** (syscall) is a request from a process for the kernel to do something on its behalf.

If user code tries a forbidden instruction such as `hlt` (halt the processor), the CPU stops it and the kernel normally kills the process.

A **trap instruction** is the controlled doorway. It switches the CPU into kernel mode and jumps to a location *the kernel chose in advance*. Your program picks the request, but never picks which kernel code runs with full privilege.

`int 0x80` (software **int**errupt number `0x80`) is the traditional x86-32 doorway. `syscall` is the x86-64 one.

```mermaid
sequenceDiagram
    participant P as Program in user mode
    participant K as Linux kernel in kernel mode
    Note over P: Put service number and arguments in registers
    P->>K: Trap with int 0x80 or syscall
    Note over K: The doorway used selects the rule set
    Note over K: Read the number, then the argument registers
    alt Service is exit
        Note over P,K: Process ends and control never returns
    else Service that returns
        K-->>P: Result in EAX or RAX, back to user mode
    end
```

#### The same request on x86-64

```nasm
mov rax, 60
mov rdi, 7
syscall
```

| Step | RAX | RDI | What happened |
| --- | --- | --- | --- |
| start | `?` | `?` | Nothing yet |
| `mov rax, 60` | `0x000000000000003C` | `?` | "exit" is number **60** here |
| `mov rdi, 7` | `0x000000000000003C` | `0x0000000000000007` | First argument goes in **RDI** |
| `syscall` |  |  | Process ends with status 7 |

An **argument** is an input to the request. These register rules are part of the **ABI** (Application Binary Interface), the agreement between compiled code and the system about what goes where.

#### The two conventions

| Role | x86-32, `int 0x80` | x86-64, `syscall` |
| --- | --- | --- |
| Service number | EAX | RAX |
| Argument 1 | EBX | RDI |
| Argument 2 | ECX | RSI |
| Argument 3 | EDX | RDX |
| Argument 4 | ESI | **R10** |
| Argument 5 | EDI | R8 |
| Argument 6 | EBP | R9 |
| Result comes back in | EAX | RAX |
| Also destroyed | nothing | **RCX, R11** |
| Number for `exit` | 1 | 60 |
| Number for `getpid` | 20 | 39 |

`getpid` takes no arguments and returns the **process ID**, the number Linux uses to identify this process.

A register is **clobbered** when its old value is overwritten as a side effect. The `syscall` instruction itself uses RCX to remember where to resume (the next instruction's address) and R11 to remember RFLAGS. That is why argument 4 uses R10: RCX is already taken.

**Invariant:** *number in the A register, arguments in the convention's fixed order, then the matching trap.* All three must come from the **same column**.

#### Predicting the exit status

The **exit status** is the number a finished process hands back to whoever started it. Linux keeps only the **low 8 bits** of your argument, so status = argument mod 256.

| Argument | Low byte | Status |
| --- | --- | --- |
| 7 | `0x07` | 7 |
| 300 (`0x12C`) | `0x2C` | 44 |
| 256 (`0x100`) | `0x00` | 0 |
| -1 (all ones) | `0xFF` | 255 |

#### Check the numbers on your VM

`grep` prints the matching lines from a file. These two files list the numbers for each convention:

```bash
grep -wE '__NR_(exit|getpid)' /usr/include/x86_64-linux-gnu/asm/unistd_32.h
grep -wE '__NR_(exit|getpid)' /usr/include/x86_64-linux-gnu/asm/unistd_64.h
```

These paths are for Debian and Ubuntu style systems. On others, look under `/usr/include/asm/`.

#### AT&T reading lens

Source comes first, registers take `%`, constants take `$`, and the size suffix is `l` (32-bit) or `q` (64-bit).

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `mov eax, 1` | `movl $1, %eax` |
| `int 0x80` | `int $0x80` |
| `mov rdi, 7` | `movq $7, %rdi` |
| `syscall` | `syscall` |

#### Windows contrast

Windows does not promise stable syscall numbers, and they can change between builds. Programs instead call documented functions in **DLLs** (shared libraries supplied with the system), such as `ExitProcess` in `kernel32.dll`. The library code underneath enters the kernel for you. On Windows x64, that function receives the status in **RCX**, not RDI. Function-calling rules are covered in a later chapter.

### Worked → Faded Practice + Misconception Repair

#### Worked example: use a returned value

**Specification (x86-64):** get the process ID, then exit using it as the argument.

```nasm
mov rax, 39
syscall
mov rdi, rax
mov rax, 60
syscall
```

Suppose the process ID happens to be 4660 (`0x1234`).

| Step | RAX | RDI | RCX, R11 | Why this step |
| --- | --- | --- | --- | --- |
| `mov rax, 39` | 39 | `?` | `?` | Select `getpid` |
| `syscall` | `0x1234` | `?` | overwritten | Result replaces the service number |
| `mov rdi, rax` | `0x1234` | `0x1234` | no change | **Save the result before reusing RAX** |
| `mov rax, 60` | 60 | `0x1234` | no change | Select `exit` |
| `syscall` |  |  |  | Status is `0x34` = **52** |

If you swapped the third and fourth instructions, RDI would receive 60 and the process ID would be lost.

The x86-32 version has the same logic with the other column:

```nasm
mov eax, 20
int 0x80
mov ebx, eax
mov eax, 1
int 0x80
```

#### Faded step 1: keep a value alive

> [!question] Fill the blanks (x86-64)  
> Put `0x2A` in a register, call `getpid`, then exit with `0x2A`.
>
> 
>
```nasm
mov ____, 0x2A
mov rax, ____
syscall
mov rdi, ____
mov rax, ____
____
```

> [!check]- Answer & Why
>
> 
>
```nasm
mov rbx, 0x2A
mov rax, 39
syscall
mov rdi, rbx
mov rax, 60
syscall
```
>
> The status is 42. RBX works because this system call leaves it alone. RAX would be replaced by the result, while RCX and R11 are clobbered. Other preserved registers are also correct.

#### Faded step 2: argument order

> [!question] Fill both conventions  
> An **imaginary** service number 500 takes the arguments 10, 20, 30, 40. It is only for practising placement. Write the instructions for x86-64, then for x86-32.

> [!check]- Answer & Why
>
| x86-64 | x86-32 |
| --- | --- |
| `mov rax, 500` | `mov eax, 500` |
| `mov rdi, 10` | `mov ebx, 10` |
| `mov rsi, 20` | `mov ecx, 20` |
| `mov rdx, 30` | `mov edx, 30` |
| `mov r10, 40` | `mov esi, 40` |
| `syscall` | `int 0x80` |
>
> The fourth argument is the usual slip. It is R10 on x86-64 because `syscall` destroys RCX, and ESI on x86-32. Note also that EDI is argument **5** on x86-32, while RDI is argument **1** on x86-64.

#### Misconception 1: "Numbers and registers are the same in both modes"

Trace fragment A from the entry prediction:

| State at `syscall` | What the 64-bit kernel does with it |
| --- | --- |
| RAX = 1 | Runs 64-bit service 1, which is **not** exit |
| RBX = 7 | Ignores it as an argument |
| RDI = `?` | Uses this leftover value as argument 1 |

The process does not exit with status 7. Knowing one column tells you nothing reliable about the other.

#### Misconception 2: "`int 0x80` is just a slower `syscall`"

Trace fragment C, on a typical x86-64 kernel with 32-bit support enabled:

| State at `int 0x80` | What the kernel does with it |
| --- | --- |
| EAX = 60 | Looks up **32-bit** service 60, `umask`, which sets a permission mask for new files |
| EBX = `?` | Uses this leftover value as the argument |
| RDI = 7 | Ignores it |

The process does **not** exit. Execution carries on into whatever bytes follow, which typically ends in a crash.

`int 0x80` is a different doorway with the 32-bit rules, even inside a 64-bit program. It also reads only the low 32 bits of the argument registers, so a large 64-bit value or memory address would be cut off.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does a program need a trap instruction to end itself, and why does x86-64 use R10 where you might expect RCX?

> [!check]- Answer & Why  
> Ending a process changes what the machine is managing, which is the kernel's job. User mode cannot do that directly, so the trap transfers control to the kernel at an entry point the kernel chose. The `syscall` instruction overwrites RCX with the resume address, so RCX cannot deliver an argument to the kernel. R10 takes its place.

> [!question] 2. Produce both versions  
> Without looking back, write instructions that end a process with argument -2, for x86-32 and x86-64. Predict the status.

> [!check]- Answer & Why
>
> 
>
```nasm
mov eax, 1
mov ebx, -2
int 0x80
```
>
> 
>
```nasm
mov rax, 60
mov rdi, -2
syscall
```
>
> Both give status **254**. In two's complement the low byte of -2 is `0xFE`, and the status is read as the unsigned value of that byte.

> [!question] 3. Find the bug  
> The author expected status 3. What goes wrong?
>
> 
>
```nasm
mov rcx, 3
mov rax, 39
syscall
mov rdi, rcx
mov rax, 60
syscall
```

> [!check]- Answer & Why  
> The first `syscall` replaces RCX with the address of the instruction after it. The status becomes the low byte of that address, not 3. You cannot know the value from this fragment alone. Keeping the 3 in a preserved register such as RBX fixes it.

> [!question] 4. Reverse-engineer it  
> You find this in a **64-bit** synthetic lab binary. What happens?
>
> 
>
```nasm
mov eax, 1
mov ebx, 511
int 0x80
```

> [!check]- Answer & Why  
> It exits with status **255**. Every part follows the 32-bit column: `int 0x80`, number 1 for exit, argument in EBX. The low byte of 511 (`0x1FF`) is `0xFF`. This works on a kernel with 32-bit support, so identify the **trap instruction first**, then decode the registers using its rules.

### Retention Anchors

**Core primitives**

- x86-32: `int 0x80`; number in EAX; arguments in EBX, ECX, EDX, ESI, EDI, EBP.
- x86-64: `syscall`; number in RAX; arguments in RDI, RSI, RDX, R10, R8, R9.
- `exit` is 1 on x86-32 and 60 on x86-64.

**Causal edges**

- User mode cannot control the machine → programs request services → a trap enters the kernel.
- Trap instruction → selects the rule set → gives the number and registers their meaning.
- `syscall` uses RCX and R11 → argument 4 moves to R10.
- A result returns in EAX or RAX → save it before loading the next service number.

**Boundary conditions**

- Exit status is the argument mod 256.
- `exit` never returns. A call such as `getpid` does.
- `int 0x80` in 64-bit code follows 32-bit rules and truncates arguments to 32 bits.
- These numbers are for Linux. Windows programs call DLL functions instead.
