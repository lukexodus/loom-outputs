## PUSH and POP: A Memory Trace Before Any Theory

### Advance Organizer

**Goal.** Given any short run of `push` and `pop` instructions, in x86-32 or x86-64, fill in a table of addresses, memory bytes, and stack-pointer values. Predict every register value before you run the code.

**Words used in this unit.**

- **Stack:** a stretch of ordinary memory (the numbered byte array from earlier units) that is managed through one register.
- **Stack pointer:** `ESP` on x86-32, `RSP` on x86-64. It holds an address. This unit writes `SP` for "whichever one applies".
- **Slot:** one `W`-byte cell on the stack. `W = 4` on x86-32 and `W = 8` on x86-64.
- **Top of stack:** the most recently pushed slot. It is the one `SP` points at.

**Prerequisite refreshers.**

- *Registers (ch01.it02):* `ESP` and `RSP` are two of the general-purpose registers. Here they act as holders of an address.
- *Debug loop (ch01.it07):* `starti`, `stepi`, `p/x $esp`, and `x/<n><fmt>` in GDB show the real state, so you can check a hand trace against it.
- *Memory operands (ch02.it02):* brackets mean "the memory at this address", and `[esp+4]` is an address formula (base register plus displacement).

**Ground rules.**

- The addresses below are **toy values** (`SP = 0x1000` at the start) so the arithmetic stays readable. Real runs print different addresses, so compare **differences**, not absolute numbers.
- Only read slots that your own pushes wrote. Memory above your first push belongs to the loader, and later units explain it.

**When this applies.** Use the table procedure whenever you see `push`, `pop`, or an `[esp+k]` / `[rsp+k]` operand.

### Entry Prediction

> [!question] Entry Prediction  
> x86-32, toy world: `ESP = 0x1000` before the first line.
>
> 
>
```nasm
mov  eax, 0x11223344
push eax
pop  ebx
```
>
> 1. After `push eax`, is `ESP` `0x1004` or `0x0FFC`? At which addresses do the 4 bytes land, and in what order?
> 2. After `pop ebx`, what are `EBX` and `ESP`?
> 3. Do the 4 bytes in memory still hold their values, or are they zeroed?
>
> Commit to answers before opening the check.

> [!check]- Answer & Why
>
> 1. `ESP = 0x0FFC`. PUSH **subtracts** 4 first, then stores. Little-endian puts the least significant byte at the lowest address, so `0xFFC = 44`, `0xFFD = 33`, `0xFFE = 22`, `0xFFF = 11`.
> 2. `EBX = 0x11223344` and `ESP = 0x1000`. POP reads the 4 bytes at `[ESP]` and then **adds** 4.
> 3. They are unchanged. POP only reads memory. It never writes it.
>
> Two wrong guesses fail here. "The stack grows up" predicts `0x1004`, which is outside your slot. "POP erases" predicts four zero bytes, but no instruction in POP's definition writes memory.

### Conceptual Why + Worked Example

#### Trace first (x86-32)

```nasm
; push32.asm  (x86-32 Linux)
global _start
section .text
_start:
    mov  eax, 0x11223344
    mov  ebx, 0xAABBCCDD
    push eax                ; row 3
    push ebx                ; row 4
    push dword 0x2A         ; row 5
    pop  ecx                ; row 6
    pop  edx                ; row 7
    pop  esi                ; row 8
    mov  ebx, ecx           ; exit status = ECX = 0x2A
    mov  eax, 1             ; syscall 1 = exit (x86-32)
    int  0x80
```

Toy start: `ESP = 0x1000`. Byte lists run from the lowest address to the highest.

| # | Instruction | ESP before → after | Bytes at the touched slot | Register result | Causal rationale |
| --- | --- | --- | --- | --- | --- |
| 1 | `mov eax, 0x11223344` | 0x1000 → 0x1000 | none | EAX = 0x11223344 | Ordinary MOV, so the stack is untouched. |
| 2 | `mov ebx, 0xAABBCCDD` | 0x1000 → 0x1000 | none | EBX = 0xAABBCCDD | Same reasoning as row 1. |
| 3 | `push eax` | 0x1000 → 0xFFC | `0xFFC: 44 33 22 11` | none | ESP drops 4 to claim a new slot. EAX is then stored there, least significant byte first. |
| 4 | `push ebx` | 0xFFC → 0xFF8 | `0xFF8: DD CC BB AA` | none | The new top sits below the old one. The old slot is not disturbed. |
| 5 | `push dword 0x2A` | 0xFF8 → 0xFF4 | `0xFF4: 2A 00 00 00` | none | The immediate is widened to a full dword (4 bytes). |
| 6 | `pop ecx` | 0xFF4 → 0xFF8 | reads `2A 00 00 00` | ECX = 0x0000002A | Load from the top, then release the slot. |
| 7 | `pop edx` | 0xFF8 → 0xFFC | reads `DD CC BB AA` | EDX = 0xAABBCCDD | The next slot up is now the top. |
| 8 | `pop esi` | 0xFFC → 0x1000 | reads `44 33 22 11` | ESI = 0x11223344 | ESP is back at its starting value. |

Values come off in the **reverse** of the order they went on. The last item pushed is the first item popped.

The next diagram shows the state after row 5.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 750 340" role="img" width="100%" style="max-width:750px;font-family:monospace;font-size:14px">  
 <title>(svg_diagram) x86-32 stack after three pushes: low addresses at the bottom, ESP at the lowest occupied slot</title>  
 <desc>Three 4-byte slots at addresses 0xFFC, 0xFF8, 0xFF4. ESP points at 0xFF4, the lowest. An arrow shows the stack growing toward lower addresses.</desc>  
 <text x="350" y="18" text-anchor="middle" fill="currentColor">higher addresses (top of the page)</text>  
 <rect x="200" y="28" width="300" height="42" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
 <text x="350" y="54" text-anchor="middle" fill="currentColor">0x1000 and up: not written by us</text>  
 <rect x="200" y="70" width="300" height="60" fill="currentColor" fill-opacity="0.08" stroke="currentColor" />  
 <text x="350" y="96" text-anchor="middle" fill="currentColor">0x11223344 (EAX)</text>  
 <text x="350" y="116" text-anchor="middle" fill="currentColor">bytes 44 33 22 11</text>  
 <text x="190" y="104" text-anchor="end" fill="currentColor">0xFFC</text>  
 <text x="510" y="104" fill="currentColor">pushed 1st</text>  
 <rect x="200" y="130" width="300" height="60" fill="currentColor" fill-opacity="0.08" stroke="currentColor" />  
 <text x="350" y="156" text-anchor="middle" fill="currentColor">0xAABBCCDD (EBX)</text>  
 <text x="350" y="176" text-anchor="middle" fill="currentColor">bytes DD CC BB AA</text>  
 <text x="190" y="164" text-anchor="end" fill="currentColor">0xFF8</text>  
 <text x="510" y="164" fill="currentColor">pushed 2nd</text>  
 <rect x="200" y="190" width="300" height="60" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="3" />  
 <text x="350" y="216" text-anchor="middle" fill="currentColor">0x0000002A (immediate)</text>  
 <text x="350" y="236" text-anchor="middle" fill="currentColor">bytes 2A 00 00 00</text>  
 <text x="190" y="224" text-anchor="end" fill="currentColor">0xFF4</text>  
 <text x="510" y="224" fill="currentColor">pushed 3rd (top)</text>  
 <text x="14" y="224" fill="currentColor">ESP</text>  
 <line x1="56" y1="220" x2="130" y2="220" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
 <rect x="200" y="250" width="300" height="50" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
 <text x="350" y="280" text-anchor="middle" fill="currentColor">lower addresses: next push lands here</text>  
 <text x="350" y="326" text-anchor="middle" fill="currentColor">lower addresses (bottom of the page)</text>  
 <line x1="705" y1="80" x2="705" y2="290" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
 <text transform="translate(732,185) rotate(90)" text-anchor="middle" fill="currentColor">stack grows toward lower addresses</text>  
</svg>

#### The rule the trace obeys

Let `W` be the slot width: 4 on x86-32 and 8 on x86-64.

$$
\text{PUSH } src:\; SP \leftarrow SP - W,\;\; [SP] \leftarrow src \qquad\qquad \text{POP } dst:\; dst \leftarrow [SP],\;\; SP \leftarrow SP + W
$$

**Why decrement before storing?** The hardware keeps one invariant: `[SP]` is always the top item. A push has to make room first. Storing at the old `[SP]` would overwrite the item that is currently on top. A pop has to read the top item first, because once `SP` moves up, the slot is no longer the top.

Memory addresses are plain numbers, so "grows toward lower addresses" is just the subtraction in PUSH. Nothing else makes the stack run downward.

Nothing in the rule writes memory during POP. Bytes below `SP` are **dead by convention**: the next push may overwrite them, but nothing clears them. That is why the three pops above leave all 12 bytes in place.

A later push is what overwrites them:

| Instruction | ESP before → after | Effect on old bytes |
| --- | --- | --- |
| `push dword 0x55` (after row 8) | 0x1000 → 0xFFC | `0xFFC` now holds `55 00 00 00`. The old `44 33 22 11` is gone, replaced by the **push**, not by any earlier pop. |

#### The stack is ordinary memory

Any instruction that takes a memory operand can address the stack with a formula on `ESP`/`RSP`. After row 5, `[esp]` is the top slot, `[esp+4]` is the slot below it (`0xFF8`), and `[esp+8]` is the first one (`0xFFC`). Reading `mov edx, [esp+4]` there gives `EDX = 0xAABBCCDD` and leaves `ESP` untouched. This is the same load discipline as in ch02.it02, with `ESP` as the base register.

#### Same code, x86-64

```nasm
; push64.asm  (x86-64 Linux)
global _start
section .text
_start:
    mov  rax, 0x1122334455667788
    mov  rbx, 0xFF
    push rax
    push rbx
    push qword 7
    pop  rcx
    pop  rdx
    pop  rsi
    mov  rdi, rcx           ; exit status = 7
    mov  eax, 60            ; syscall 60 = exit (x86-64)
    syscall
```

| Aspect | x86-32 | x86-64 |
| --- | --- | --- |
| Slot width `W` | 4 | 8 |
| `RSP`/`ESP` change for 3 pushes | −12 | −24 |
| `push eax` | legal | **rejected by the assembler**: there is no 32-bit push or pop in 64-bit mode. Write `push rax`. |
| `push 7` | pushes `0x00000007` (4 bytes) | pushes `0x0000000000000007` (8 bytes) |
| `push -1` | pushes `0xFFFFFFFF` | pushes `0xFFFFFFFFFFFFFFFF`. The imm8/imm32 is **sign-extended** to 64 bits. |
| Encoding of `push rax` / `push eax` | `50` | `50` (the same byte, a different width because the CPU mode decides) |

Registers `R8`–`R15` need a prefix byte: `push r8` encodes as `41 50`.

#### Check it with GDB and objdump

```bash
nasm -f elf32 push32.asm -o push32.o
ld -m elf_i386 push32.o -o push32
objdump -d -M intel push32
./push32; echo $?
gdb -q ./push32
```

```text
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) p/x $esp
(gdb) stepi 5
(gdb) p/x $esp
(gdb) x/12xb $esp
(gdb) stepi 3
(gdb) info registers eax ebx ecx edx esi esp
(gdb) x/12xb $esp-12
```

**Predict, then compare.** These are predictions from the trace, not captured output.

- The second `p/x $esp` should equal the first minus `0xc`.
- `x/12xb $esp` should list `2a 00 00 00 dd cc bb aa 44 33 22 11`.
- After `stepi 3`, `ESP` should equal its starting value, and `ECX`, `EDX`, `ESI` should be `0x2a`, `0xaabbccdd`, `0x11223344`.
- `x/12xb $esp-12` should list the same 12 bytes as before the pops.
- `./push32; echo $?` should print `42`, because exit status is `0x2A`.
- In `objdump -d`, the encodings of rows 3–8 should read `50 53 6a 2a 59 5a 5e`.

For the 64-bit build, use `nasm -f elf64 push64.asm -o push64.o && ld push64.o -o push64`, then `p/x $rsp` and `x/24xb $rsp`. Expect `./push64; echo $?` to print `7`.

#### AT&T (GAS) reading lens

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `push eax` / `push rax` | `pushl %eax` / `pushq %rax` |
| `push dword 0x2A` | `pushl $0x2a` |
| `push qword 7` | `pushq $7` |
| `pop ecx` / `pop rcx` | `popl %ecx` / `popq %rcx` |
| `mov edx, [esp+4]` | `movl 4(%esp), %edx` |
| `mov rdi, [rsp+8]` | `movq 8(%rsp), %rdi` |

The suffix (`l` for 4 bytes, `q` for 8) states the slot width, so `pushl` is unavailable in 64-bit mode.

#### Windows x64 contrast

PUSH and POP are CPU behaviour. On Windows, `push rax` also moves `RSP` by 8 and stores little-endian, and 32-bit Windows uses 4-byte slots. What differs is the platform promise about memory **below** the pointer:

- System V AMD64 (Linux) reserves a 128-byte *red zone* below `RSP` that signal delivery will not touch.
- Windows x64 defines no red zone, and the OS may write below `RSP`, for example when delivering exceptions.
- x86-32 Linux has no red zone either.

So lingering bytes are something you may *observe* in a quiet lab binary. They are never storage you can count on.

### Faded Example

x86-64, toy start `RSP = 0x1000`. Steps 1 and 2 are done for you.

> [!question] Fill the blanks (steps 3–6) and answer the last two questions
>
> 
>
```nasm
push rax            ; RAX = 0x1122334455667788
push rbx            ; RBX = 0xFF
push qword 7
mov  rdi, [rsp+8]
pop  rcx
pop  rdx
```
>
| # | Instruction | RSP after | Memory bytes touched (lowest first) | Register result |
| --- | --- | --- | --- | --- |
| 1 | `push rax` | 0xFF8 | `0xFF8: 88 77 66 55 44 33 22 11` | none |
| 2 | `push rbx` | 0xFF0 | `0xFF0: FF 00 00 00 00 00 00 00` | none |
| 3 | `push qword 7` | ? | ? | none |
| 4 | `mov rdi, [rsp+8]` | ? | address read = ? | RDI = ? |
| 5 | `pop rcx` | ? | ? | RCX = ? |
| 6 | `pop rdx` | ? | ? | RDX = ? |
>
> (a) What is the final `RSP`, and by how many bytes did it change in total? (b) Which pushed value still occupies a slot at the end?

> [!check]- Answer & Why
>
| # | Instruction | RSP after | Memory bytes touched | Register result |
| --- | --- | --- | --- | --- |
| 3 | `push qword 7` | 0xFE8 | `0xFE8: 07 00 00 00 00 00 00 00` | none |
| 4 | `mov rdi, [rsp+8]` | 0xFE8 (unchanged) | reads `0xFF0` (= 0xFE8 + 8): `FF 00 …` | RDI = 0xFF |
| 5 | `pop rcx` | 0xFF0 | reads `0xFE8` | RCX = 7 |
| 6 | `pop rdx` | 0xFF8 | reads `0xFF0` | RDX = 0xFF |
>
> **Why each step goes this way.**
>
> - Step 3: three 8-byte pushes total 24 bytes, so `0x1000 − 0x18 = 0xFE8`. The `7` is sign-extended to 8 bytes.
> - Step 4: `[rsp+8]` is plain address arithmetic. It reads the slot **one below the top** (RBX's slot) and does not move `RSP`.
> - Steps 5 and 6: each pop reads at `RSP` first, then adds 8.
>
> **(a)** Final `RSP = 0xFF8`. Three pushes minus two pops leaves one occupied slot, so the net change is −8 bytes.  
> **(b)** RAX's value `0x1122334455667788` is still in its slot at `0xFF8..0xFFF`. The bytes `07 00…` and `FF 00…` linger below `RSP` but are free for the next push to overwrite.

### Boundary Conditions & Failure Modes

| Situation | What happens | Trace tell |
| --- | --- | --- |
| `push eax` in 64-bit mode | The assembler rejects it. There is no 32-bit push or pop in 64-bit mode. | Use `push rax`. |
| 16-bit push (`push ax`, encoded `66 50`) | Legal in both modes, but `SP` moves by 2 and leaves the slot grid. | A later `pop eax` or `pop rax` reads 2 bytes you wrote plus 2 or more bytes you did not. **Match the width of push and pop.** |
| Wrong pop order | `push eax` / `push ebx` / `pop eax` / `pop ebx` ends with EAX and EBX **swapped**. | Pops return values in reverse order. |
| `push esp` | Pushes the value `ESP` had **before** the decrement. | Row shows the old `ESP` stored at the new slot. |
| `push dword [esp]` | The address is computed **before** the decrement, so it duplicates the top slot. | The new slot equals the one just above it. |
| `push dword [x]` | Memory-to-memory movement through the implicit stack slot. This is legal even though normal instructions allow only one explicit memory operand. | In 64-bit mode write `push qword [x]`. |
| Large 64-bit immediate | `push imm` takes an imm32 that is sign-extended. `0xFFFFFFFF` is not encodable as a positive value. | Use `mov rax, imm64` then `push rax`. |
| Reading above your own pushes | You would be reading memory you did not write. | This unit forbids it. |
| Trusting lingering bytes | Signals can overwrite memory below `SP`. Windows x64 has no red zone. | Observe in a quiet lab binary, never rely on it. |
| Checking big values via `echo $?` | Exit status keeps only the low 8 bits, so `0x1FF` prints `255`. | Use GDB for full-width values. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted trace, x86-32)  
> Toy start `ESP = 0x3000`. Trace this and report: final `EAX`, `EBX`, `ECX`, `EDX`, final `ESP`, and the 8 bytes at `0x2FF8..0x2FFF` (lowest first).
>
> 
>
```nasm
mov  eax, 0x01020304
mov  ecx, 0x0000000A
push eax
push ecx
mov  edx, [esp+4]
pop  eax
mov  ebx, [esp-4]
pop  ecx
```

> [!check]- Answer & Why
>
| Step | ESP after | What happened |
| --- | --- | --- |
| `push eax` | 0x2FFC | `0x2FFC: 04 03 02 01` |
| `push ecx` | 0x2FF8 | `0x2FF8: 0A 00 00 00` |
| `mov edx, [esp+4]` | 0x2FF8 | Reads `0x2FFC`, so `EDX = 0x01020304`. |
| `pop eax` | 0x2FFC | `EAX = 0x0000000A`. |
| `mov ebx, [esp-4]` | 0x2FFC | Reads `0x2FF8`, the slot **below** `ESP`. The bytes lingered, so `EBX = 0x0000000A`. |
| `pop ecx` | 0x3000 | `ECX = 0x01020304`. |
>
> Final: `EAX = 0xA`, `EBX = 0xA`, `ECX = 0x01020304`, `EDX = 0x01020304`, `ESP = 0x3000`. Bytes at `0x2FF8..0x2FFF` are `0A 00 00 00 04 03 02 01`, because no pop wrote anything.

> [!question] Problem 2 (transfer: width and sign extension)  
> x86-64, toy start `RSP = 0x3000`:
>
> 
>
```nasm
push -1
pop  rax
push 0x80
pop  rbx
```
>
> (a) Give final `RAX`, `RBX`, `RSP`. (b) Translate to x86-32 (`rax→eax`, `rbx→ebx`): what are the values, and how far did `ESP` move at the deepest point? (c) What happens if a teammate writes `pop eax` in the 64-bit file, and what is the fix?

> [!check]- Answer & Why  
> (a) `RAX = 0xFFFFFFFFFFFFFFFF` (the imm8 `-1` is sign-extended to 8 bytes), `RBX = 0x80`, `RSP = 0x3000` (each push is matched by a pop).  
> (b) `EAX = 0xFFFFFFFF`, `EBX = 0x80`. The deepest point is one push, so `ESP` is 4 bytes lower than its start. The same source text gives a different width because the slot is 4 bytes, not 8.  
> (c) The assembler rejects it because 64-bit mode has no 32-bit pop. The fix is `pop rax`. If only the low 32 bits matter, read them from `eax` after a 64-bit pop.

### Retention Anchors

**Decision triggers**

- See `push` or `pop` → write `W` (4 or 8), the starting `SP`, and draw the stack with low addresses at the bottom.
- See `[esp+k]` or `[rsp+k]` → address = `SP + k`. This is an ordinary load with no change to `SP`.

**Invariants**

- `[SP]` is the top item, and `SP` is the lowest occupied address.
- PUSH: subtract, then store. POP: load, then add.
- POP never writes memory. Only a later push overwrites a dead slot.
- Net change in `SP` = `W × (pushes − pops)`, for full-width operations.

**Error traps**

- "The stack grows up": the push subtracts.
- "POP erases": the bytes stay until something overwrites them.
- Forgetting little-endian order inside a slot.
- Pairing `push ax` with `pop eax`, or using `push eax` in 64-bit mode.

**Reading lens.** `pushl`/`pushq` and `4(%esp)` are the AT&T spellings of the same slot arithmetic.

**Carry forward.** The three-column table (address | bytes | `SP`) is the trace tool every later stack unit reuses, starting with the next unit.
