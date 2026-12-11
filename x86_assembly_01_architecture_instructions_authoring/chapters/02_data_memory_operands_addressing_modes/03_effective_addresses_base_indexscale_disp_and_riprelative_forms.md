## Effective Addresses: base + index*scale + disp, and RIP-Relative Forms

### Advance Organizer

**Goal.** Given register values, compute the exact byte address a memory operand names. Given an array or a record, write the operand that reaches the item you want.

**Prerequisite refresher.** Brackets mean "access memory at this address", the access size comes from a register or from `byte`/`word`/`dword`/`qword`, and an instruction can have at most one memory operand.

**Links back.** Memory is a row of numbered bytes, stored little-endian (lowest byte first). `db`, `dw`, `dd`, `dq` and `resd` decide how those bytes are laid out.

**When this applies:** whenever the byte you want is not simply "at a label", such as element `i` of an array, a field inside a record, or both.

| Term | Plain meaning |
| --- | --- |
| **Effective address** | The final address the CPU works out from what is inside the brackets |
| **Base** | A register holding a starting address |
| **Index** | A register holding "how many items along" (counting from 0) |
| **Scale** | A fixed multiplier for the index: 1, 2, 4 or 8 |
| **Displacement** (`disp`) | A constant stored inside the instruction |
| **Field / offset** | A named part of a record, and its distance in bytes from the record's start |
| **Stride** | The number of bytes from one array item to the next |

> [!question] Entry Prediction  
> You have `arr: dd 1000, 1001, 1002, 1003` and want element 2 (the value 1002).
>
> 1. A beginner writes `mov eax, [arr+2]`. What lands in EAX?
> 2. With `ecx = 2`, you run `mov eax, [arr+ecx*4]`. What is in ECX afterward?

> [!check]- Answer & Why
>
> 1. EAX = `0x03E90000` (65601536). The `+2` counts **bytes**, not elements. The array's bytes are `E8 03 00 00 | E9 03 00 00 | ...`, so offsets 2 to 5 are `00 00 E9 03`. That is the top half of element 0 joined to the bottom half of element 1. The correct byte offset is $2 \times 4 = 8$.
> 2. ECX is still 2. The multiplication happens inside the CPU's address calculation and is not written back to any register.

### Conceptual Why + Worked Example

#### Concrete first

Assume `arr` starts at address `0x40200C`. Each dword occupies 4 bytes.

| Element | Starts at | Arithmetic | Bytes (low address first) |
| --- | --- | --- | --- |
| 0 | `0x40200C` | start + 0×4 | `E8 03 00 00` |
| 1 | `0x402010` | start + 1×4 | `E9 03 00 00` |
| 2 | `0x402014` | start + 2×4 | `EA 03 00 00` |
| 3 | `0x402018` | start + 3×4 | `EB 03 00 00` |

The pattern is *start + element number × element size*. The CPU can do this calculation as part of one instruction.

#### The general form

$$
\text{EA} = (\text{base} + \text{index} \times \text{scale} + \text{disp}) \bmod 2^{n}
$$

Here $n$ is 32 or 64, matching the address width. Every part is optional. `[rbx]`, `[rbx+8]`, `[rcx*4]` and `[rbx+rcx*4+8]` are all valid.

```mermaid
flowchart LR
    B["base: RSI = 0x40203C<br/>(read only)"] --> S["sum"]
    I["index: RCX = 2<br/>(read only)"] --> M["times scale 8"]
    M --> S
    D["disp: 6<br/>(inside the instruction)"] --> S
    S --> EA["effective address<br/>0x402052"]
    EA --> MEM["read 1 byte at that address"]
    MEM --> R["destination register"]
```

**Why only 1, 2, 4, 8?** The machine instruction has just **two bits** to record the scale. Two bits give four choices, and they are the four common data sizes. A scale of 3 or 6 has no encoding.

**Why doesn't the index change?** The address is a temporary value used to find memory. Only the instruction's destination is written.

#### Choosing scale and displacement

- **Array of numbers:** scale = element size (`db` 1, `dw` 2, `dd` 4, `dq` 8).
- **One record:** base = record start, disp = field offset.
- **Array of records:** scale = record size (if it is 1, 2, 4 or 8), disp = field offset.

Take an 8-byte player record:

| Offset | 0–3 | 4–5 | 6 | 7 |
| --- | --- | --- | --- | --- |
| Field | `id` (dword) | `hp` (word) | `level` (byte) | `flags` (byte) |

So `players[i].level` is at `players + i*8 + 6`.

#### Worked program (x86-64)

```nasm
; ea64.asm - reach array elements and record fields (x86-64 Linux)
section .data
bytes:   db 10, 11, 12, 13
words:   dw 100, 101, 102, 103
dwords:  dd 1000, 1001, 1002, 1003
qwords:  dq 5000, 5001, 5002, 5003
players: dd 7                  ; player 0: id
         dw 90                 ;           hp
         db 3, 0               ;           level, flags
         dd 8                  ; player 1
         dw 75
         db 5, 1
         dd 9                  ; player 2
         dw 60
         db 14, 0

section .bss
out:     resd 4                ; room for four dwords

section .text
global _start
_start:
    mov rcx, 2                     ; i = 2, set once and reused
    mov rsi, bytes                 ; bare label = address
    mov al, [rsi + rcx]            ; stride 1
    mov rsi, words
    mov dx, [rsi + rcx*2]          ; stride 2
    mov rsi, dwords
    mov r8d, [rsi + rcx*4]         ; stride 4
    mov rsi, qwords
    mov r9, [rsi + rcx*8]          ; stride 8
    mov rsi, out
    mov [rsi + rcx*4], r8d         ; a store uses the same address rules
    mov rsi, players
    mov r10b, [rsi + rcx*8 + 6]    ; players[2].level
    mov r11d, [rel players]        ; players[0].id (RIP-relative, below)
    mov dil, r10b                  ; exit status = that level
    mov rax, 60                    ; exit system call
    syscall
```

#### Hand trace, then verify

These addresses assume `.data` starts at `0x402000`. Confirm yours with `nm -n`. RCX stays 2 throughout.

| Operand | Address arithmetic | Address | Result |
| --- | --- | --- | --- |
| `[rsi+rcx]` | `0x402000 + 2` | `0x402002` | `al = 12` |
| `[rsi+rcx*2]` | `0x402004 + 4` | `0x402008` | `dx = 102` |
| `[rsi+rcx*4]` | `0x40200C + 8` | `0x402014` | `r8d = 1002` |
| `[rsi+rcx*8]` | `0x40201C + 16` | `0x40202C` | `r9 = 5002` |
| `[rsi+rcx*4]` (store) | `0x402054 + 8` | `0x40205C` | `out[2] = 1002` |
| `[rsi+rcx*8+6]` | `0x40203C + 16 + 6` | `0x402052` | `r10b = 14` |
| `[rel players]` | label itself | `0x40203C` | `r11d = 7` |

None of these `mov` instructions changes the status flags.

```bash
nasm -f elf64 -g -F dwarf ea64.asm -o ea64.o
ld ea64.o -o ea64
./ea64; echo $?          # predict: 14
nm -n ea64
objdump -d -M intel ea64
gdb ./ea64
```

```text
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) stepi 16
(gdb) p $rcx
(gdb) p $r8d
(gdb) p $r10l
(gdb) p/x $rsi + $rcx*8 + 6
(gdb) x/4dw &out
```

GDB calls the register R10B `r10l`. In `objdump`, you may see `mov ecx,0x2` where you wrote `mov rcx, 2`. NASM chose a shorter encoding with the same result here, and a later unit explains why.

> [!question] Quick check  
> At this stopping point, what does `p $al` show: 12 or something else?

> [!check]- Answer & Why  
> It shows 60. AL is the low byte of RAX, and `mov rax, 60` overwrote that shared storage. To see 12, inspect AL right after the instruction that loads it.

#### RIP-relative versus absolute

**RIP** is the register holding the address of the next instruction. While an instruction executes, RIP already points just past it.

A **RIP-relative** operand stores the *distance* from there to the data:

$$
\text{EA} = \text{address of next instruction} + \text{disp}
$$

For example, suppose `mov edi, [rel x]` sits at `0x401000`, is 6 bytes long, and `x` is at `0x402000`.

- Next instruction: `0x401006`.
- Stored distance: `0x402000 - 0x401006 = 0xFFA`.
- Machine bytes: `8B 3D FA 0F 00 00`, with the distance stored little-endian.

The benefit is **position independence**: if code and data are loaded elsewhere *together*, the distance between them is unchanged.

An **absolute** operand stores the data's address itself. On x86-32, `[sym]` is absolute and there is no EIP-relative form. In x86-64, NASM 2.16 also treats a plain `[sym]` as absolute unless you write `[rel sym]` or put `default rel` at the top of the file. Writing `rel` makes your intent visible.

x86-64 reassigned one x86-32 encoding. Instruction bytes that mean "absolute 32-bit address" in 32-bit mode mean "RIP + distance" in 64-bit mode.

**RIP-relative cannot take a base or index.** For an indexed global array, first put its address in a register:

```nasm
mov rbx, dwords           ; address of the array
mov eax, [rbx + rcx*4]    ; then index from it
```

#### The x86-32 contrast

```nasm
; ea32.asm
section .data
dwords:  dd 1000, 1001, 1002, 1003

section .text
global _start
_start:
    mov ecx, 2
    mov ebx, [dwords + ecx*4]   ; the label's address is the displacement
    mov eax, 1                  ; exit
    int 0x80
```

```bash
nasm -f elf32 ea32.asm -o ea32.o
ld -m elf_i386 ea32.o -o ea32
./ea32; echo $?          # predict: 234, the low byte of 1002
objdump -d -M intel ea32
```

| Feature | x86-32 | x86-64 |
| --- | --- | --- |
| Base | Any of the 8 GPRs | Any of the 16 GPRs |
| Index | Any GPR except ESP | Any GPR except RSP |
| Stored displacement | 32 bits | 32 bits, sign-extended |
| Address sum wraps at | $2^{32}$ | $2^{64}$ |
| RIP-relative | Not available | `[rel sym]` |

#### AT&T (GAS) lens

AT&T writes the same parts as `disp(base,index,scale)`, with the source operand first.

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `mov eax, [ebx+ecx*4+4]` | `movl 4(%ebx,%ecx,4), %eax` |
| `mov edx, [arr+ecx*4]` | `movl arr(,%ecx,4), %edx` |
| `mov [esi+edi*2], ax` | `movw %ax, (%esi,%edi,2)` |
| `mov al, [ebp-1]` | `movb -1(%ebp), %al` |
| `mov eax, [rel x]` | `movl x(%rip), %eax` |

In `x(%rip)`, `x` names the target. The assembler calculates the stored distance for you.

#### Windows x64 contrast

The CPU's address forms are the same on Windows. The difference is in linking and loading. A 64-bit MSVC link is "large address aware" by default, so an operand such as `[arr + rcx*4]`, which needs a 32-bit absolute address, is typically rejected with linker error LNK2017. Use RIP-relative access, or get the array's address into a register first.

### Faded Example

Fill each `___`. The records are `code` (word, offset 0), `qty` (word, offset 2), `price` (dword, offset 4).

```nasm
; faded.asm (x86-32)
section .data
items:  dw 11, 2
        dd 500
        dw 22, 4
        dd 750
        dw 33, 6
        dd 900

section .bss
totals: resd 3

section .text
global _start
_start:
    mov ecx, 2
    mov ax,  [items + ecx*___ + ___]    ; code of item 2
    mov edx, [items + ecx*___ + ___]    ; price of item 2
    mov [totals + ecx*___], edx         ; totals[2] = price
    mov ebx, [totals + ___]             ; reload totals[2], no index register
    mov eax, 1
    int 0x80
```

> [!question] Fill and predict  
> Complete the six blanks. Then predict AX, EDX and the shell's exit status before you run it.

> [!check]- Answer & Why
>
> 
>
```nasm
mov ax,  [items + ecx*8 + 0]
mov edx, [items + ecx*8 + 4]
mov [totals + ecx*4], edx
mov ebx, [totals + 8]
```
>
> - The record size is 2 + 2 + 4 = 8 bytes, so the scale for `items` is 8.
> - `code` is at offset 0 and `price` at offset 4.
> - `totals` holds plain dwords, so its scale is 4. It has a different stride from `items`, even with the same index.
> - Element 2 of `totals` is $2 \times 4 = 8$ bytes in.
>
> AX = 33, EDX = 900. Exit status is **132**, because only the low byte survives: $900 \bmod 256 = 132$.
>
> 
>
```bash
nasm -f elf32 -g -F dwarf faded.asm -o faded.o
ld -m elf_i386 faded.o -o faded
./faded; echo $?
```

### Boundary Conditions & Failure Modes

#### Misconception: "the scale can be any integer"

It cannot. NASM can make it *look* as if it can. These results are from NASM 2.16.01:

| You write | What happens |
| --- | --- |
| `[esi*3]` | Accepted, but encoded as `[esi + esi*2]` |
| `[esi*5]`, `[esi*9]` | Rewritten as `[esi + esi*4]`, `[esi + esi*8]` |
| `[ebx + esi*3]` | Error: the base slot is already taken |
| `[esi*6]` | Error: no rewrite exists |

The hardware scale in `[esi + esi*2]` is **2**. The extra 1× comes from using ESI as the base too. GAS rejects `(,%esi,3)` outright.

#### Other limits

| Mistake | Result | Fix |
| --- | --- | --- |
| `[rsp*2]` or `[ebx + esp*2]` | Error: the stack pointer cannot be a scaled index | Use another index register |
| `[rax+rbx+rcx]` | Error: at most two registers | Prepare one address register |
| `[rbx - rcx]` | Error: a register cannot be subtracted | Only the displacement may be written with minus |
| `[rbx + ecx*4]` | Error: mixed address widths | Use `rcx` |
| `[ebx + ecx*4]` in 64-bit code | Assembles, but the address is only 32 bits wide | Use 64-bit address registers |
| `[rel arr + rcx*4]` | NASM warns and emits an **absolute** address | Load `arr` into a base register |
| `[rbx + 0x100000000]` | In testing, assembled as `[rbx]` with no warning | Check with `objdump`; keep disp within signed 32 bits |

#### Traps that assemble cleanly

- **Wrong scale.** `[rsi + rcx*2]` on a dword array reads bytes straddling two elements.
- **No bounds checking.** In `ea64`, index 4 on `dwords` reaches `0x40201C`, which is the start of `qwords`, and reads 5000. Unchecked indexes like this are a root cause of memory-safety bugs. Experiment only in your local VM.
- **Stale or wrong-width index.** The whole address register takes part. In 64-bit code, set the full index register, as `mov rcx, 2` does.
- **Other record sizes.** A 12-byte stride has no scale. Keep a byte offset in a register instead of an element number.
- **Position-independent linking.** `[sym + rcx*4]` works in this unit's fixed-address `ld` builds. With `ld -pie`, it fails with an `R_X86_64_32S` relocation error.

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Trace by hand  
> `rbx = 0x7000`, `rcx = 0xFFFFFFFFFFFFFFFF`, and memory at `0x7004` holds `34 12`. For `mov ax, [rbx + rcx*8 + 12]`, give the address, the new AX, and the new RBX and RCX.

> [!check]- Answer & Why  
> RCX holds −1 in two's complement. The address is $\texttt{0x7000} - 8 + 12 = \texttt{0x7004}$, with the sum wrapping modulo $2^{64}$. AX = `0x1234`, because the byte at the lower address is the low byte. RBX and RCX are unchanged.

> [!question] B. Write it unaided (x86-64)  
> Each record is `type` (byte), `status` (byte), `reading` (word), `serial` (dword).
>
> 
>
```nasm
section .data
sensors: db 1, 20
         dw 300
         dd 70001
         db 2, 21
         dw 301
         dd 70002
         db 1, 22
         dw 302
         dd 70003
         db 3, 23
         dw 303
         dd 70004
section .bss
log:     resw 4
```
>
> Write `_start` so that it copies the `reading` of sensor 3 into `log` element 1, then exits with the `status` of sensor 2. Sensors and elements count from 0. Make a register and address table first, then build it and check `log` in GDB.

> [!check]- Answer & Why
>
> 
>
```nasm
section .text
global _start
_start:
    mov rcx, 3
    mov rbx, sensors
    mov ax, [rbx + rcx*8 + 2]    ; stride 8, reading at offset 2
    mov rcx, 1
    mov rdx, log
    mov [rdx + rcx*2], ax        ; word array, stride 2
    mov rcx, 2
    mov dil, [rbx + rcx*8 + 1]   ; status at offset 1
    mov rax, 60
    syscall
```
>
> The exit status is **22**, and `x/4uh &log` before the `syscall` should show `0 303 0 0`. Two memory operands cannot share one `mov`, so the value travels through AX. The scale changes with the array being indexed: 8 for records, 2 for the word log.

> [!question] C. Transfer: reverse the layout  
> This is a hand-written lab listing, with RCX used as an element number:
>
> 
>
```nasm
mov eax, [rbx + rcx*8]
mov dx,  [rbx + rcx*8 + 4]
mov sil, [rbx + rcx*8 + 7]
```
>
> 1. What are the stride and the accessed fields? What do you know about offset 6?
> 2. The bytes `8B 0D 10 20 00 00` sit at `0x401030`. What address do they read in 64-bit mode? In 32-bit mode?

> [!check]- Answer & Why
>
> 1. The stride is probably 8, given that RCX counts elements. The accesses show a 4-byte item at offset 0, a 2-byte item at offset 4 and a 1-byte item at offset 7. Offset 6 is not touched here, so it could be padding or a field used elsewhere. Access sizes alone do not tell you names or signedness.
> 2. In **64-bit** mode the operand is RIP-relative. The next instruction is at `0x401036`, so the address is `0x401036 + 0x2010 = 0x403046`. In **32-bit** mode it is the absolute address `0x00002010`. In both cases the instruction loads a dword into ECX.

### Retention Anchors

**Decision triggers**

| When you need... | Write... |
| --- | --- |
| A single global variable (x86-64) | `[rel x]` |
| A single global variable (x86-32) | `[x]` |
| Array element `i` | `[base + i_reg*size]` |
| A record field | `[base + offset]` |
| Field of record `i` | `[base + i_reg*stride + offset]` |
| Indexed global array (x86-64) | Address into a register, then index |

**Invariants**

- Brackets count in **bytes**. The scale is what turns an element number into bytes.
- Hardware scales are exactly 1, 2, 4 and 8.
- Calculating an address changes neither base nor index.
- RIP-relative distance is measured from the **next** instruction.

**Error traps**

- Writing `+2` when you mean "element 2".
- Using the element size as the scale when the array holds larger records.
- Assuming that a successful assembly means the address is right. Predict it, then compare in GDB.
