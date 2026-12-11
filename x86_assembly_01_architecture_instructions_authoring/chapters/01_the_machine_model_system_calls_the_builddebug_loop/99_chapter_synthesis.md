## Chapter 1 Synthesis: The Machine Model, System Calls & the Build-Debug Loop

The chapter in one sentence: **you write text, tools turn it into bytes, the CPU executes the bytes by changing registers and memory, the kernel acts on those registers when you trap, and the debugger shows whether your prediction was right.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SRC["Source text (NASM, Intel order)"] -->|"nasm translates"| OBJ["Object file: bytes and symbols"]
    OBJ -->|"ld assigns addresses and entry point"| EXE["Executable"]
    EXE -->|"kernel loads sections with permissions"| MEM["Memory: instructions and data as bytes"]
    MEM -->|"fetch at ip, then ip advances by length"| CPU["Decode and execute"]
    CPU -->|"mov writes a register window"| REGS["Registers: RAX, EAX, AX, AH, AL"]
    REGS -->|"number and arguments read at the trap"| TRAP["int 0x80 or syscall"]
    TRAP --> KERN["Kernel performs write or exit"]
    KERN -->|"return value overwrites EAX or RAX"| REGS
    KERN --> OUT["Observable output and exit status"]
    EXE -.->|"objdump: what was built"| CHECK["Compare with your prediction"]
    REGS -.->|"GDB: what happened"| CHECK
    CHECK -.->|"fix the first divergence"| SRC
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or expect A when... | Use or expect B when... | Failure if confused |
| --- | --- | --- | --- |
| **Intel** vs **AT&T** | Bare register names: destination first | `%` and `$`: source first | You trace the data flowing backward |
| **32-bit write** vs **8/16-bit write** (x86-64) | `mov eax, ...` zeroes bits 63:32 | `mov al/ah/ax, ...` keeps all other bits | Stale or unexpectedly erased upper bits |
| **`int 0x80`** vs **`syscall`** | x86-32: EAX, then EBX, ECX, EDX | x86-64: RAX, then RDI, RSI, RDX | Wrong service or wrong arguments |
| **Syscall number 1** on each | x86-32: `exit` | x86-64: `write` | The program does not exit and runs past its last instruction |
| **Label** vs **`equ` constant** | `msg` is the address of bytes in memory | `len` is a computed number that occupies no bytes | Passing a length where an address belongs |
| **`nasm`** vs **`ld`** | Translates source into an object file | Produces the runnable file and its addresses | Trying to run an object file |
| **`objdump`** vs **GDB** | Inspect what is in the file, without running it | Inspect registers and memory while running | Expecting a static listing to show run-time values |
| **`stepi`** vs **`step`** | Advance one machine instruction | Advance one source line | Losing track of which instruction changed a register |
| **Correct output** vs **correct trace** | Output shows what was visible this run | The trace shows why it happened | A coincidence passes as correct code |

### Interleaved Practice Set

Predict on paper before opening each answer.

> [!question] Problem 1: Windows into one register  
> This is x86-64 in AT&T syntax. Give RAX after line 4, RBX after line 5, and the exit status.
>
> 
>
```asm
movabsq $0x1122334455667788, %rax   # 1
movq    %rax, %rbx                  # 2
movl    $0x1234, %eax               # 3
movb    $0xFF, %ah                  # 4
movw    $0x0100, %bx                # 5
movq    %rbx, %rdi                  # 6
movl    $60, %eax                   # 7
syscall                             # 8
```

> [!check]- Answer & Why
>
> - **RAX after line 4:** `0x000000000000FF34`. Line 3 is a 32-bit write, so it zeroes bits 63:32. Line 4 changes only bits 15:8.
> - **RBX after line 5:** `0x1122334455660100`. A 16-bit write keeps the upper 48 bits. RBX is also unaffected by the later changes to RAX.
> - **Exit status:** `0`. RDI holds a large nonzero value, but only its low 8 bits are reported, and they are `0x00`.

> [!question] Problem 2: Two bugs, one run  
> This x86-32 program assembles and links cleanly. What does it print, and what happens after that?
>
> 
>
```nasm
section .data
msg:  db "OK", 10
err:  db "BAD", 10
len   equ $ - msg

section .text
global _start
_start:
    mov eax, 4
    mov ebx, 1
    mov ecx, msg
    mov edx, len
    int 0x80
    mov ebx, 0
    int 0x80
```

> [!check]- Answer & Why  
> **Output:** both `OK` and `BAD`, on separate lines. `len` is measured after `err`, so it is 7, not 3. The kernel writes exactly as many bytes as you ask for.
>
> **Afterward:** `write` returns 7 in EAX. The second trap therefore requests service 7 (`waitpid` on x86-32), not `exit`. That call fails and returns to your program, which runs past its last instruction and will very likely crash.
>
> **Fixes:** move `len equ $ - msg` directly below the `msg` line, and add `mov eax, 1` before the second `int 0x80`.
>
> **How GDB exposes it:** at the first trap EDX is 7 instead of 3. At the second trap EAX is 7 instead of 1.

> [!question] Problem 3: Which port is right?  
> Three students port "exit with status 5" into a **64-bit** program. Which versions produce status 5, and which one is a proper x86-64 port?
>
> 
>
```nasm
; A
mov rax, 60
mov rbx, 5
syscall

; B
mov eax, 1
mov ebx, 5
int 0x80

; C
mov eax, 60
mov edi, 261
syscall
```

> [!check]- Answer & Why
>
> - **A does not give 5.** It calls `exit`, but the status comes from RDI, not RBX. RDI was never set (on a fresh Linux process it is typically 0).
> - **B gives 5** on a kernel with 32-bit support, because `int 0x80` follows the 32-bit rules even in 64-bit code. It is not a port, and it would truncate 64-bit arguments.
> - **C gives 5 and is the proper port.** Writing EAX zeroes the top of RAX, so RAX is 60. The status is $261 \bmod 256 = 5$. Writing `mov edi, 5` would state the intent more clearly.

> [!question] Problem 4: Reading the bytes in GDB  
> An x86-32 program disassembles as follows. You are stopped with `$pc = 0x804900a`.
>
> 
>
```text
 8049000:  b8 04 00 00 00    mov eax,0x4
 8049005:  bb 01 00 00 00    mov ebx,0x1
 804900a:  b9 00 a0 04 08    mov ecx,0x804a000
 804900f:  ba 06 00 00 00    mov edx,0x6
 8049014:  cd 80             int 0x80
```
>
> 1. Has ECX been loaded yet?
> 2. What are `$pc` and ECX after one `stepi`?
> 3. The source said `mov ecx, msg`. Where did `msg` go?
> 4. If the write fully succeeds, what are EAX and `$pc` after the trap?

> [!check]- Answer & Why
>
> 1. **No.** The instruction at `$pc` has not run yet.
> 2. `$pc = 0x804900f` and `ECX = 0x804a000`. The instruction is 5 bytes long.
> 3. The label became the address constant `0x804a000` at build time. You can see it in the bytes `00 a0 04 08`, stored low byte first. No characters were copied into ECX.
> 4. `EAX = 6`, the byte count, and `$pc = 0x8049016`, since `int 0x80` is 2 bytes.

### Novel Transfer Challenge

> [!question] The binary with no source  
> You are handed an x86-64 executable called `mystery`. This is all you have:
>
> 
>
```text
$ objdump -d -M intel mystery        (byte column removed)
  401000:  mov    eax,0x1
  401005:  mov    edi,0x2
  40100a:  movabs rsi,0x402000
  401014:  mov    edx,0x5
  401019:  syscall
  40101b:  mov    rdi,rax
  40101e:  mov    al,0x3c
  401020:  syscall

$ objdump -s -j .data mystery
 402000 6f6f7073 0a                          oops.
```
>
> 1. You run `./mystery > out.txt`. What appears on the terminal, what is in `out.txt`, and what is the exit status?
> 2. The last number load writes only AL. Why does it work?
> 3. You run `./mystery 2>&-`, which closes stderr before the program starts. The failed `write` returns −9. What happens now?

> [!check]- Answer & Why  
> **1.** `oops` appears on the terminal because it goes to descriptor 2, and `>` redirects only descriptor 1. `out.txt` is empty. The status is **5**: `write` returns 5, and `mov rdi,rax` saves it as the exit argument before RAX is changed.
>
> **2.** After a successful write, RAX is `0x0000000000000005`. Replacing AL with `0x3C` gives `0x000000000000003C`, which is 60. It works only because the upper 56 bits happen to be zero.
>
> **3.** RAX holds −9, which is `0xFFFFFFFFFFFFFFF7`. Writing AL gives `0xFFFFFFFFFFFFFF3C`, which is not 60. The second `syscall` requests a nonexistent service and returns an error. Execution then continues past the end of the code and will very likely crash.
>
> **Repair:** replace `mov al,0x3c` with `mov eax,60`. This sets all of RAX whatever `write` returned.
>
> **Synthesis:** solving this took disassembly, the data dump, descriptor numbers, return-value handling and partial-register rules together. The program passed the normal test while still containing a latent bug.
