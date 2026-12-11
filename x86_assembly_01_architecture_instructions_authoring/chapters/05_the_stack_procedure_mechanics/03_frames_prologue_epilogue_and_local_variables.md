## Frames: Prologue, Epilogue, and Local Variables

### Advance Organizer

**Goal.** At any instruction of a small routine, you can draw its stack memory, name every slot, write the operand for each local, and predict what `ret` will do.

**Two refreshers.**

- `call` pushes the address of the next instruction, and `ret` pops the top stack slot into EIP/RIP.
- An effective address such as `[ebp-8]` is a base register plus a displacement (a fixed offset, here −8).

**Four words used throughout.**

| Word | Plain meaning |
| --- | --- |
| **local variable** | scratch storage that belongs to one run of a routine and is given up when it returns |
| **frame** | the block of stack holding that run's return address, saved values and locals |
| **prologue / epilogue** | the instructions that build the frame on entry / tear it down before `ret` |
| **frame pointer** | a register (EBP/RBP) held still so every slot keeps the same offset |

**When this applies.** Use it when a routine needs more working values than you want to keep in registers, needs a temporary buffer in memory, or when you are reading disassembly that begins with `push ebp` / `push rbp`.

> [!question] Entry Prediction  
> This routine is reached by `call f`. It reserves room, stores two values, and returns. What does `ret` do?
>
> 
>
```nasm
f:
    sub  esp, 8             ; room for two dwords
    mov  dword [esp+4], 5
    mov  dword [esp], 9
    ret
```

> [!check]- Answer & Why  
> It crashes with a segmentation fault at address `0x00000009`.
>
> `ret` has no memory of where `call` put the return address. It pops whatever is at `[esp]` **now**, which is the 9. The real return address sits untouched at `[esp+8]`.
>
> The fix is `add esp, 8` before `ret`. Reserving stack space creates a debt that must be repaid on every path to `ret`.

---

### Conceptual Why + Worked Example

#### Why a frame pointer helps

`[esp+k]` is measured from a moving point. If the sum is at `[esp+4]` and you then execute one `push`, the same sum is now at `[esp+8]`.

The standard cure is to copy ESP into EBP once, on entry, and leave EBP alone. Offsets from EBP then stay fixed however much ESP moves.

| Instruction | What it does | Why it is there |
| --- | --- | --- |
| `push ebp` | stores the old EBP on the stack | someone else was using EBP, so its value must be put back |
| `mov ebp, esp` | EBP now marks this frame | gives a fixed reference point |
| `sub esp, N` | reserves N bytes | keeps later pushes and calls from overwriting the locals |
| `leave` | `mov esp, ebp`, then `pop ebp` | discards the locals and restores the old EBP |
| `ret` | pops the return address | ESP is back to pointing at it |

#### The program: `(a+b) * (a−b)` with two locals

Save as `frame32.asm`. The inputs arrive in EAX and EBX, which is simply this lab's choice.

```nasm
global _start

section .text
_start:
    mov ebp, 0x11111111     ; marker value: easy to spot in a dump
    mov eax, 7              ; a
    mov ebx, 5              ; b
    call sum_diff
    mov ebx, eax            ; exit status = result
    mov eax, 1              ; sys_exit
    int 0x80

; in: eax = a, ebx = b    out: eax = (a+b)*(a-b)
sum_diff:
    push ebp                ; prologue
    mov  ebp, esp
    sub  esp, 8             ; two dword locals

    mov  ecx, eax
    add  ecx, ebx
    mov  [ebp-4], ecx       ; local "sum"
    sub  eax, ebx
    mov  [ebp-8], eax       ; local "diff"

    mov  eax, [ebp-4]
    imul eax, [ebp-8]

    leave                   ; epilogue
    ret
```

```bash
nasm -f elf32 -g -F dwarf frame32.asm -o frame32.o
ld -m elf_i386 frame32.o -o frame32
./frame32; echo $?          # prints 24
objdump -d -M intel frame32
```

In the `objdump` listing, `mov [ebp-8], eax` is encoded as `89 45 f8`. The last byte `f8` is −8 in 8-bit two's complement: the negative offset is visible in the machine code.

#### Hand trace

Let **S** be ESP on entry to `sum_diff`, so `[S]` holds the return address `0x08049014`. "Flags set" lists which of CF, ZF, SF, OF, PF are 1.

| Instruction | EAX | ECX | ESP | EBP | Flags set | Memory written |
| --- | --- | --- | --- | --- | --- | --- |
| (entry) | 7 | 0 | S | `0x11111111` | none |  |
| `push ebp` | 7 | 0 | S−4 | `0x11111111` | none | `[S-4]` = `0x11111111` |
| `mov ebp, esp` | 7 | 0 | S−4 | S−4 | none |  |
| `sub esp, 8` | 7 | 0 | S−12 | S−4 | SF, PF |  |
| `mov ecx, eax` | 7 | 7 | S−12 | S−4 | SF, PF |  |
| `add ecx, ebx` | 7 | 12 | S−12 | S−4 | PF |  |
| `mov [ebp-4], ecx` | 7 | 12 | S−12 | S−4 | PF | `[S-8]` = 12 |
| `sub eax, ebx` | 2 | 12 | S−12 | S−4 | none |  |
| `mov [ebp-8], eax` | 2 | 12 | S−12 | S−4 | none | `[S-12]` = 2 |
| `mov eax, [ebp-4]` | 12 | 12 | S−12 | S−4 | none |  |
| `imul eax, [ebp-8]` | 24 | 12 | S−12 | S−4 | CF=OF=0 (SF, ZF, PF undefined) |  |
| `leave` | 24 | 12 | S | `0x11111111` | unchanged by `leave` |  |
| `ret` | 24 | 12 | S+4 | `0x11111111` | unchanged by `ret` |  |

Note that `sub esp, N` changes flags like any other `sub`. `leave` does not touch them.

#### Check the trace against GDB

```text
gdb -q ./frame32
(gdb) set disassembly-flavor intel
(gdb) break *sum_diff+0x15
(gdb) run
(gdb) p $ebp
(gdb) p $esp
(gdb) x/4wx $esp
```

This stops just before `imul`. Captured on the authoring machine (your stack addresses may differ, but the layout will not):

```text
$1 = (void *) 0xffff88a8
$2 = (void *) 0xffff88a0
0xffff88a0:	0x00000002	0x0000000c	0x11111111	0x08049014
```

`x` prints the **lowest** address first. Reading that line left to right means reading the diagram below from bottom to top.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" font-family="monospace" font-size="14">  
 <title>Frame of sum_diff just before imul (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
 <text x="20" y="24" fill="`#111111`" font-weight="bold">Frame of sum_diff just before imul (svg_diagram)</text>  
 <text x="20" y="48" fill="`#555555`">higher addresses</text>  
 <rect x="150" y="60" width="270" height="44" fill="`#fde2e2`" stroke="`#111111`" />  
 <rect x="150" y="104" width="270" height="44" fill="`#fff1c9`" stroke="`#111111`" />  
 <rect x="150" y="148" width="270" height="44" fill="`#dcecff`" stroke="`#111111`" />  
 <rect x="150" y="192" width="270" height="44" fill="`#dcecff`" stroke="`#111111`" />  
 <rect x="150" y="236" width="270" height="44" fill="`#f2f2f2`" stroke="`#111111`" stroke-dasharray="6 4" />  
 <text x="285" y="87" text-anchor="middle" fill="`#111111`">return address 0x08049014</text>  
 <text x="285" y="131" text-anchor="middle" fill="`#111111`">saved EBP 0x11111111</text>  
 <text x="285" y="175" text-anchor="middle" fill="`#111111`">sum = 12</text>  
 <text x="285" y="219" text-anchor="middle" fill="`#111111`">diff = 2</text>  
 <text x="285" y="263" text-anchor="middle" fill="`#555555`">not reserved</text>  
 <text x="40" y="87" fill="`#111111`">ffff88ac</text>  
 <text x="40" y="131" fill="`#111111`">ffff88a8</text>  
 <text x="40" y="175" fill="`#111111`">ffff88a4</text>  
 <text x="40" y="219" fill="`#111111`">ffff88a0</text>  
 <text x="432" y="87" fill="`#111111`">[ebp+4]</text>  
 <text x="432" y="131" fill="`#111111`">[ebp] &lt;- EBP</text>  
 <text x="432" y="175" fill="`#111111`">[ebp-4]</text>  
 <text x="432" y="219" fill="`#111111`">[ebp-8] &lt;- ESP</text>  
 <text x="20" y="310" fill="`#555555`">lower addresses (the stack grows this way)</text>  
</svg>

> [!warning] Misconception: "locals are at positive offsets from EBP"  
> They are at **negative** offsets. The prologue sets EBP first and *then* subtracts from ESP, so the reserved space lies below EBP. Positive offsets reach things that were on the stack before this frame's locals: `[ebp+4]` is the return address. Writing a "local" to `[ebp+4]` redirects `ret`.

#### Drawing any frame: five steps

1. Mark the slot holding the return address (ESP on entry).
2. Walk the prologue, one slot per `push`, and note where EBP lands.
3. Extend downward by the `sub` amount and mark ESP.
4. Label each slot from the instructions that access it.
5. Fill values using only the writes that have **already executed**. Unwritten slots hold leftovers.

`[ebp-4]` means "sum" only after `mov ebp, esp` has run and before `leave`. Outside that window, EBP marks something else.

#### x86-64 and AT&T lenses

|  | x86-32 | x86-64 |
| --- | --- | --- |
| Prologue | `push ebp` / `mov ebp, esp` / `sub esp, N` | `push rbp` / `mov rbp, rsp` / `sub rsp, N` |
| Saved frame pointer | `[ebp]`, 4 bytes | `[rbp]`, 8 bytes |
| Return address | `[ebp+4]` | `[rbp+8]` |
| First pointer-sized local | `[ebp-4]` | `[rbp-8]` |
| GDB dump | `x/4wx $esp` | `x/4gx $rsp` |

The same code in AT&T (GAS) syntax puts the source first and writes the offset outside the parentheses:

```text
pushl %ebp
movl  %esp, %ebp        # EBP <- ESP
subl  $8, %esp
movl  %ecx, -4(%ebp)    # Intel: mov [ebp-4], ecx
leave
ret
```

---

### Faded Example

Now x86-64. The routine `mix` computes `(3x + y) − x` using three qword locals: `x`, `y` and `t`. Save it as `faded64.asm` once you have filled the blanks.

> [!question] Fill blanks (1) to (6), then the frame table
>
> 
>
```nasm
global _start
section .text
_start:
    mov rdi, 6              ; x
    mov rsi, 4              ; y
    call mix                ; next instruction is at 0x40100f
    mov rdi, rax            ; exit status = result
    mov eax, 60             ; sys_exit
    syscall

mix:
    push rbp
    ___(1)___
    sub  rsp, ___(2)___     ; smallest multiple of 16 that fits 3 qwords
    mov  [rbp-8], rdi       ; x
    mov  [___(3)___], rsi   ; y
    mov  rax, [rbp-8]
    lea  rax, [rax+rax*2]
    add  rax, [___(4)___]
    mov  [___(5)___], rax   ; t
    mov  rax, [___(5)___]
    sub  rax, [rbp-8]
    ___(6)___
    ret
```
>
> Just before `sub rax, [rbp-8]` runs, what do these slots hold? RBP was 0 when `_start` called `mix`.
>
| Slot | `[rbp+8]` | `[rbp]` | `[rbp-8]` | `[rbp-16]` | `[rbp-24]` | `[rbp-32]` |
| --- | --- | --- | --- | --- | --- | --- |
| Value | ? | ? | ? | ? | ? | ? |

> [!check]- Answer & Why
>
> 1. `mov rbp, rsp`: fixes the reference point **before** space is reserved.
> 2. `32`: three qwords need 24 bytes, rounded up to 32. The rounding is a habit that helps with stack alignment later; this routine would also work with 24.
> 3. `rbp-16`: each qword local is 8 bytes below the previous one.
> 4. `rbp-16`: adds `y` to `3x`.
> 5. `rbp-24`: the third local.
> 6. `leave`: it must undo both the reservation and the `push rbp`. `add rsp, 32` alone would leave the saved RBP on top, and `ret` would jump to it (address 0).
>
| Slot | `[rbp+8]` | `[rbp]` | `[rbp-8]` | `[rbp-16]` | `[rbp-24]` | `[rbp-32]` |
| --- | --- | --- | --- | --- | --- | --- |
| Value | `0x40100f` | 0 | 6 | 4 | 22 (`0x16`) | never written |
>
> Verify:
>
> 
>
```bash
nasm -f elf64 -g -F dwarf faded64.asm -o faded64.o
ld faded64.o -o faded64
./faded64; echo $?       # prints 16
gdb -q ./faded64         # then: break *mix+36 , run , x/6gx $rsp
```
>
> `x/6gx $rsp` lists the slots from `[rbp-32]` up to `[rbp+8]`.

---

### Boundary Conditions & Failure Modes

#### The frame pointer is optional

> [!warning] Misconception: "every function must set up EBP/RBP"  
> The CPU does not require it. `call` and `ret` use only the stack pointer. A frame pointer is a bookkeeping convenience.

This version of `sum_diff` also returns 24:

```nasm
sum_diff:
    sub  esp, 8
    mov  ecx, eax
    add  ecx, ebx
    mov  [esp+4], ecx       ; sum
    sub  eax, ebx
    mov  [esp], eax         ; diff
    mov  eax, [esp+4]
    imul eax, [esp]
    add  esp, 8             ; must match the sub
    ret
```

It saves instructions and frees EBP for other use. The cost is that every `push` or `pop` shifts the offsets, so you must track ESP at each line. GCC omits the frame pointer by default at `-O1` and higher, so expect `[esp+k]`/`[rsp+k]` locals in optimized binaries.

#### Memory below the stack pointer

| Platform | May a routine keep data below ESP/RSP without reserving it? |
| --- | --- |
| Linux x86-32 | **No.** The kernel may write there at any moment, for example when delivering a signal (an asynchronous notification to your program). |
| Linux x86-64 (System V) | **Yes, 128 bytes**, called the **red zone**. Signal delivery skips it. |
| Windows x64 | **No.** There is no red zone. |

So a Linux x86-64 routine that calls nothing may use `[rsp-8]` with no `sub`. A `call` or `push` will overwrite that slot.

Windows x64 differs in two more ways. The caller reserves 32 bytes of "shadow space" just above the return address for the called routine's use. The system also finds frames through tables stored in the program file, not by following saved RBP values.

#### Writing past a local buffer

Save this synthetic lab program as `smash32.asm` and run it only in your local VM. `N` sets how many bytes get written.

```nasm
%ifndef N
%define N 8                 ; override with -DN=16 when assembling
%endif
global _start
section .text
_start:
    mov ebp, 0x11111111
    call fill
    xor ebx, ebx            ; status 0 = returned normally
    mov eax, 1
    int 0x80
fill:
    push ebp
    mov  ebp, esp
    sub  esp, 8             ; 8-byte buffer at [ebp-8]
    lea  edi, [ebp-8]
    mov  al, 'A'
    mov  ecx, N
    cld
    rep  stosb              ; writes toward HIGHER addresses
    leave
    ret
```

```mermaid
flowchart TD
    A["rep stosb starts at ebp-8 and moves upward"] --> B["bytes 1-8 fill the buffer"]
    B --> C["bytes 9-12 overwrite saved EBP"]
    C --> D["bytes 13-16 overwrite the return address"]
    D --> E["leave puts the damaged value in EBP"]
    E --> F["ret puts the damaged value in EIP"]
```

The stack grows downward, but a buffer is filled **upward**, toward the saved values.

```bash
nasm -f elf32 -DN=16 smash32.asm -o smash32.o
ld -m elf_i386 smash32.o -o smash32
./smash32; echo $?
gdb -q ./smash32            # then: break *fill+19 , run , x/4wx $esp , continue
```

| N | `[ebp-8]`, `[ebp-4]` | `[ebp]` | `[ebp+4]` | Outcome |
| --- | --- | --- | --- | --- |
| 8 | `0x41414141` each | `0x11111111` | `0x0804900a` | exits with status 0 |
| 16 | `0x41414141` each | `0x41414141` | `0x41414141` | segfault with EIP = `0x41414141` (shell status 139) |

The `rep stosb` itself succeeds. The crash happens later, at the return, so the faulting address tells you what landed in the return slot.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write it from the specification  
> Write a complete x86-32 NASM program, `ok.asm`, with a routine `say_ok` that:
>
> - uses an EBP frame with 8 bytes of locals;
> - builds the bytes `O`, `K`, newline in a local buffer, one byte at a time;
> - stores the length 3 in a dword local;
> - prints the buffer with `write` (syscall 4, descriptor 1), reading the length from the local;
> - returns `write`'s result in EAX.
>
> `_start` calls it and exits with that result. Before running, draw the frame at the `int 0x80` inside `say_ok`, and predict the output and exit status.

> [!check]- Answer & Why
>
> 
>
```nasm
global _start
section .text
_start:
    call say_ok
    mov ebx, eax
    mov eax, 1
    int 0x80

say_ok:
    push ebp
    mov  ebp, esp
    sub  esp, 8

    mov  byte [ebp-4], 'O'
    mov  byte [ebp-3], 'K'
    mov  byte [ebp-2], 10
    mov  dword [ebp-8], 3

    mov  eax, 4
    mov  ebx, 1
    lea  ecx, [ebp-4]       ; ADDRESS of the buffer
    mov  edx, [ebp-8]       ; VALUE of the length
    int  0x80

    leave
    ret
```
>
> 
>
```bash
nasm -f elf32 ok.asm -o ok.o && ld -m elf_i386 ok.o -o ok
./ok; echo $?            # prints OK, then 3
```
>
| Slot | Contents |
| --- | --- |
| `[ebp+4]` | return address into `_start` |
| `[ebp]` | saved EBP |
| `[ebp-4]` to `[ebp-1]` | bytes `4F 4B 0A` and one never-written byte |
| `[ebp-8]` | 3, with ESP pointing here |
>
> **Why the buffer offsets go −4, −3, −2:** the buffer *starts* at its lowest address and its bytes run upward.
>
> **Common error:** `mov ecx, [ebp-4]` loads the *text* (`0x000A4B4F` when the fourth byte is 0) and passes it as if it were an address. `write` then returns −14 (bad address), nothing prints, and the exit status is 242 (256 − 14).
>
> Other offset layouts are correct if the locals stay inside `[ebp-8]` to `[ebp-1]` and do not overlap.

> [!question] Problem 2: transfer to a new case (x86-64 corruption)  
> `smash64.asm` has the same shape as the x86-32 lab:
>
> 
>
```nasm
%ifndef N
%define N 16
%endif
global _start
section .text
_start:
    mov rbp, 0x1111111111111111
    call fill               ; return address is 0x40100f
    xor edi, edi
    mov eax, 60
    syscall
fill:
    push rbp
    mov  rbp, rsp
    sub  rsp, 16
    lea  rdi, [rbp-16]
    mov  al, 'A'
    mov  ecx, N
    cld
    rep  stosb
    leave
    ret
```
>
> For **N = 16, 24, 25 and 32**, give the value in `[rbp+8]` and say what happens.
>
> One new fact: on a typical x86-64 system, a usable address has bits 63 down to 47 all equal (called **canonical**). The CPU refuses to load any other value into RIP.

> [!check]- Answer & Why
>
| N | What gets damaged | `[rbp+8]` | Outcome |
| --- | --- | --- | --- |
| 16 | nothing outside the buffer | `0x000000000040100f` | exits 0 |
| 24 | all of saved RBP | `0x000000000040100f` | exits 0, but RBP is now `0x4141414141414141` |
| 25 | saved RBP and **one byte** of the return address | `0x0000000000401041` | `ret` jumps to `0x401041`, then segfaults there |
| 32 | saved RBP and the whole return address | `0x4141414141414141` | segfault **at the `ret` instruction** |
>
> **N = 24:** the program survives only because `_start` never uses RBP afterward. A caller with locals at `[rbp-k]` would fail later, far from the bug.
>
> **N = 25:** little-endian order stores the least significant byte at the lowest address, so the first byte to spill over replaces `0x0f` with `0x41`.
>
> **N = 32:** the value is not canonical, so `ret` faults without completing. GDB shows RIP still on `ret`, and `x/gx $rsp` shows the bad value. In x86-32, by contrast, `ret` completes and the fault appears *at* `0x41414141`.
>
> To check a case:
>
> 
>
```bash
nasm -f elf64 -DN=25 smash64.asm -o smash64.o && ld smash64.o -o smash64
./smash64; echo $?
gdb -q ./smash64         # then: run , x/i $pc , x/gx $rsp
```

---

### Retention Anchors

**Decision triggers**

- You see `push ebp` / `mov ebp, esp`: read negative offsets as this frame's locals and `[ebp+4]` as the return address.
- You see no such prologue: track ESP/RSP line by line.
- A local is a buffer and an instruction or syscall needs its location: use `lea`, not `mov`.
- A crash at or just after `ret`: inspect the return-address slot.

**Invariants**

- At `ret`, the stack pointer must point at the return address.
- With a frame pointer, from high to low addresses: return address, saved frame pointer, locals.
- Slot size and the return offset: 4 and `[ebp+4]` in x86-32, 8 and `[rbp+8]` in x86-64.

**Error traps**

- Putting locals at `[ebp+k]`.
- Forgetting the epilogue on one of several exit paths.
- Reading an `x` dump as if the first value were the top of your drawing. It is the lowest address.
- Assuming a reserved slot starts at zero.
- Carrying the red zone habit to x86-32 or Windows x64.
