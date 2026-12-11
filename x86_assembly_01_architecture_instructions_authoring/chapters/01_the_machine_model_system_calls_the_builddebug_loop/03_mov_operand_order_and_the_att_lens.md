## MOV, Operand Order, and the AT&T Lens

### Advance Organizer

**Goal.** After this unit you can take a short run of `mov` instructions, written in either Intel (NASM) or AT&T (GAS) spelling, and trace what every register holds after each line. You can also spot, before any assembler runs, a line whose operand sizes disagree.

**What you already have.**

- From ch01.it01: a program is a list of instructions, and the CPU fetches, decodes, and executes them one at a time. After each one, the machine's state is exactly the register contents (plus memory, which we leave alone here).
- From ch01.it02: `AL`, `AX`, `EAX`, and `RAX` are windows onto one storage location, and `RAX` exists only in 64-bit mode.

**When this applies.** Any time you read or write assembly: `mov` is the most common instruction, and every later unit assumes you can trace it without thinking.

**Scope for this unit.** Only register and constant operands. Memory operands arrive later; nothing here touches memory.

**Spiral link (ch01.it01).** Each `mov` below is one trip through fetch-decode-execute. The *register-state table* you build is a snapshot of the machine between two trips.

### Entry Prediction

> [!question] Entry Prediction  
> Registers start as `EAX = 0x00000005`, `EBX = 0x00000009`. The instruction is Intel-spelled `mov ebx, eax`.
>
> 1. What do `EAX` and `EBX` hold afterward?
> 2. A friend says "the AT&T spelling is the same words with `%` signs added": `movl %ebx, %eax`. Starting from the same registers, what do `EAX` and `EBX` hold after *that* line?
>
> > [!check]- Answer & Why
> >
> > 1. `EAX = 0x00000005`, `EBX = 0x00000005`. `mov` **copies**: the destination (`EBX`) is overwritten, and the source (`EAX`) is left exactly as it was. Nothing is "emptied".
> > 2. `EAX = 0x00000009`, `EBX = 0x00000009`. AT&T writes the **source first**, so `movl %ebx, %eax` copies `EBX` into `EAX`. It is the *opposite* direction of line 1. The `%` signs are not the only difference; the operand order is reversed.

### Conceptual Why + Worked Example

#### The three ideas

**1. `mov` copies; the source survives.** The CPU reads the source's bits and writes them into the destination. The old destination bits are lost; the source is never modified. (`mov` also leaves the flags in `EFLAGS`/`RFLAGS` untouched, so you need no flag column when tracing it.)

**2. Operand sizes must agree.** A register name fixes a width: `AL` is 8 bits, `AX` 16, `EAX` 32, `RAX` 64. The assembler turns your line into machine-code bytes, and the width is baked into those bytes. So both operands must name the same width, and a constant must fit in that width.

**3. AT&T is the same machine action with different spelling.** GAS-style AT&T syntax reverses operand order and decorates names:

| Feature | Intel (NASM) | AT&T (GAS) |
| --- | --- | --- |
| Operand order | `mov dest, src` | `mov src, dest` |
| Registers | `eax` | `%eax` |
| Constants | `5`, `0x1F` | `$5`, `$0x1F` |
| Size | implied by the register | optional suffix: `b`=8, `w`=16, `l`=32, `q`=64 bits |

Trap: AT&T `l` means **32** bits ("long"), not 64. 64 bits is `q`. When a register is present, the suffix is optional because the register already fixes the size; GAS accepts `mov %eax, %ebx`, and many people write the suffix anyway for clarity.

(svg_diagram) The two spellings describe one data flow:

<svg viewBox="0 0 640 230" xmlns="http://www.w3.org/2000/svg" role="img" font-family="monospace" font-size="14">  
 <title>(svg_diagram) One copy, two spellings: the data always flows from source to destination; Intel lists the destination first, AT&T lists the source first</title>  
 <defs>  
 <marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">  
 <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>  
 </marker>  
 </defs>  
 <text x="20" y="24" fill="currentColor">Intel (NASM): mov ebx, eax</text>  
 <rect x="60" y="40" width="130" height="44" fill="none" stroke="currentColor"/>  
 <text x="80" y="60" fill="currentColor">EBX (dest)</text>  
 <text x="80" y="76" fill="currentColor">overwritten</text>  
 <rect x="330" y="40" width="130" height="44" fill="none" stroke="currentColor"/>  
 <text x="350" y="60" fill="currentColor">EAX (src)</text>  
 <text x="350" y="76" fill="currentColor">unchanged</text>  
 <line x1="328" y1="62" x2="194" y2="62" stroke="currentColor" stroke-width="2" marker-end="url(#ah)"/>  
 <text x="20" y="138" fill="currentColor">AT&amp;T (GAS): movl %eax, %ebx</text>  
 <rect x="60" y="154" width="130" height="44" fill="none" stroke="currentColor"/>  
 <text x="80" y="174" fill="currentColor">%eax (src)</text>  
 <text x="80" y="190" fill="currentColor">unchanged</text>  
 <rect x="330" y="154" width="130" height="44" fill="none" stroke="currentColor"/>  
 <text x="350" y="174" fill="currentColor">%ebx (dest)</text>  
 <text x="350" y="190" fill="currentColor">overwritten</text>  
 <line x1="194" y1="176" x2="326" y2="176" stroke="currentColor" stroke-width="2" marker-end="url(#ah)"/>  
</svg>

#### Worked example (x86-32)

Starting state: `EAX = 0xAAAAAAAA`, `EBX = 0xBBBBBBBB`, `ECX = 0xCCCCCCCC`. These filler patterns make it easy to see which bits each line really changes.

| # | Intel line | EAX | EBX | ECX | Why |
| --- | --- | --- | --- | --- | --- |
| 0 | (start) | `AAAAAAAA` | `BBBBBBBB` | `CCCCCCCC` |  |
| 1 | `mov eax, 0x11223344` | `11223344` | `BBBBBBBB` | `CCCCCCCC` | 32-bit register, constant fits in 32 bits: all of `EAX` replaced |
| 2 | `mov ebx, eax` | `11223344` | `11223344` | `CCCCCCCC` | Copy; `EAX` is still `11223344` (source survives) |
| 3 | `mov ax, 0x5566` | `11225566` | `11223344` | `CCCCCCCC` | 16-bit write replaces only the low 16 bits of `EAX`; the top 16 are kept |
| 4 | `mov al, 0xFF` | `112255FF` | `11223344` | `CCCCCCCC` | 8-bit write replaces only the low byte |
| 5 | `mov ecx, ebx` | `112255FF` | `11223344` | `11223344` | `EBX` was copied *before* lines 3 and 4 touched `EAX`, so they could not affect it |

Line 5 is the key lesson against the "mov moves the value" misconception: after line 2, *two* registers hold `11223344`. A copy is a snapshot, not a link; changing `EAX` later does not change `EBX`.

#### The same program in AT&T

| Intel | AT&T |
| --- | --- |
| `mov eax, 0x11223344` | `movl $0x11223344, %eax` |
| `mov ebx, eax` | `movl %eax, %ebx` |
| `mov ax, 0x5566` | `movw $0x5566, %ax` |
| `mov al, 0xFF` | `movb $0xFF, %al` |
| `mov ecx, ebx` | `movl %ebx, %ecx` |

Translate by reversing the two operands, adding `%` to registers and `$` to constants, and picking the suffix from the register width.

#### x86-64 contrast: the same lines, different state

In 64-bit mode registers are 64 bits wide. Start with `RAX = 0xAAAAAAAAAAAAAAAA`, `RBX = 0xBBBBBBBBBBBBBBBB`, `RCX = 0xCCCCCCCCCCCCCCCC` and run the same five Intel lines (`mov eax, ...`, `mov ebx, eax`, and so on):

| # | Intel line | RAX | RBX | RCX |
| --- | --- | --- | --- | --- |
| 1 | `mov eax, 0x11223344` | `0000000011223344` | `BBBBBBBBBBBBBBBB` | `CCCCCCCCCCCCCCCC` |
| 2 | `mov ebx, eax` | `0000000011223344` | `0000000011223344` | `CCCCCCCCCCCCCCCC` |
| 3 | `mov ax, 0x5566` | `0000000011225566` | `0000000011223344` | `CCCCCCCCCCCCCCCC` |
| 4 | `mov al, 0xFF` | `00000000112255FF` | `0000000011223344` | `CCCCCCCCCCCCCCCC` |
| 5 | `mov ecx, ebx` | `00000000112255FF` | `0000000011223344` | `0000000011223344` |

The rule that explains every difference from the 32-bit table:

- **x86-64:** writing a **32-bit** register (`EAX`, `EBX`, `R8D`, ...) **zeroes the upper 32 bits** of the full 64-bit register.
- Writing a **16-bit or 8-bit** register (`AX`, `AL`) leaves all other bits alone, in both modes.

Windows x64 note: this is CPU behavior, so it is identical on Windows. Windows toolchains differ in file formats and calling conventions, not in what `mov` does.

### Faded Example

Mode is x86-64. Start: `RAX = 0xAAAAAAAAAAAAAAAA`, `RBX = 0xBBBBBBBBBBBBBBBB`, `RCX = 0xCCCCCCCCCCCCCCCC`. Line 1 is done for you; fill in the rest, then write the AT&T spelling of lines 2 and 4.

| # | Intel line | RAX | RBX | RCX |
| --- | --- | --- | --- | --- |
| 1 | `mov rax, -1` | `FFFFFFFFFFFFFFFF` | `BBBBBBBBBBBBBBBB` | `CCCCCCCCCCCCCCCC` |
| 2 | `mov ebx, eax` | ? | ? | ? |
| 3 | `mov bl, 0x01` | ? | ? | ? |
| 4 | `mov rcx, rbx` | ? | ? | ? |
| 5 | `mov eax, 0` | ? | ? | ? |

Line 1: `-1` in 64-bit two's complement is all ones, so the whole of `RAX` becomes `FFFFFFFFFFFFFFFF`.

> [!question] Faded Example: complete lines 2–5 and the two AT&T lines  
> Hint for line 2: which bits of `RAX` does the name `EAX` select, and what does a 32-bit destination write do to the rest of `RBX`?
>
> > [!check]- Answer & Why
> >
> > | # | RAX | RBX | RCX |
> > | --- | --- | --- | --- |
> > | 2 | `FFFFFFFFFFFFFFFF` | `00000000FFFFFFFF` | `CCCCCCCCCCCCCCCC` |
> > | 3 | `FFFFFFFFFFFFFFFF` | `00000000FFFFFF01` | `CCCCCCCCCCCCCCCC` |
> > | 4 | `FFFFFFFFFFFFFFFF` | `00000000FFFFFF01` | `00000000FFFFFF01` |
> > | 5 | `0000000000000000` | `00000000FFFFFF01` | `00000000FFFFFF01` |
> >
> > - **Line 2:** the source `EAX` is the low 32 bits of `RAX`, which is `FFFFFFFF`. The 32-bit write to `EBX` stores that and **zeroes** the upper half of `RBX` (it is not left as `BBBBBBBB`). `RAX` is untouched.
> > - **Line 3:** `BL` is the low byte of `RBX`. Only that byte changes, from `FF` to `01`; every other bit stays.
> > - **Line 4:** a full 64-bit copy; `RBX` is unchanged.
> > - **Line 5:** a 32-bit write of 0 clears all of `RAX`, so `RAX` becomes entirely zero.
> >
> > AT&T line 2: `movl %eax, %ebx`. AT&T line 4: `movq %rbx, %rcx` (`q` because both registers are 64-bit; `l` would be wrong here).

### Boundary Conditions & Failure Modes

Before you assemble, check each line against the size rule. These forms should be rejected. The exact wording of the assembler's error varies by tool and version, so treat the *shape* as the lesson.

| Line | Problem | Fix |
| --- | --- | --- |
| `mov eax, bx` | 32-bit destination, 16-bit source | `mov ax, bx` or `mov eax, ebx` |
| `mov al, ebx` | 8-bit destination, 32-bit source | `mov al, bl` |
| `mov rax, ebx` | 64-bit destination, 32-bit source | `mov rax, rbx` or `mov eax, ebx` |
| `mov rax, 1` in **32-bit** mode | `RAX` does not exist in x86-32 | `mov eax, 1` |
| `mov al, 0x1FF` | Constant needs 9 bits, destination holds 8. Some assemblers only *warn* and silently truncate to `0xFF`; treat it as an error | `mov al, 0xFF` or use a wider register |
| `mov 5, eax` | A constant cannot be a destination | `mov eax, 5` |
| AT&T `movl %rbx, %ecx` | Suffix `l` says 32 bits, but `%rbx` is 64 | `movl %ebx, %ecx` |
| AT&T `mov 5, %eax` | Without `$`, the `5` is *not* the constant 5 (it means something you have not met yet) | `mov $5, %eax` |

Two more limits:

- **`mov` does not widen.** `mov eax, bl` is rejected; widening a smaller value while keeping its meaning (the sign-versus-zero-extension choice you know) needs a different instruction family, taught later.
- **Operand order reversals are silent.** Swapped order between Intel and AT&T usually assembles without complaint and does the wrong thing, as the Entry Prediction showed. Only your trace catches it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (x86-32, unassisted)  
> Start: `EAX = 1`, `EBX = 2`, `ECX = 3`, `EDX = 4` (all as 32-bit values). Run:
>
> 
>
```
mov eax, ebx
mov ebx, ecx
mov ecx, edx
mov edx, eax
```
>
> Give the final value of each register. Then answer: did this "rotate" the four values?
>
> > [!check]- Answer & Why  
> > Trace: after line 1, `EAX = 2`. After line 2, `EBX = 3`. After line 3, `ECX = 4`. In line 4, `EAX` is read **now**, and it holds 2 (the *new* value from line 1), so `EDX = 2`.  
> > Final: `EAX = 2`, `EBX = 3`, `ECX = 4`, `EDX = 2`.  
> > It did **not** rotate. The original `EAX = 1` was overwritten in line 1 and never copied anywhere, so it is gone. Copies happen in order, and each destination's old contents are lost. If you believed "mov moves the value" and expected `EDX = 1`, this is where that belief fails.

> [!question] Problem 2 (transfer: x86-64, AT&T, one line must be rejected)  
> Start: `RAX = RBX = RCX = 0xFFFFFFFFFFFFFFFF`. The listing is AT&T:
>
> 
>
```
movl $0x7F, %eax
movq %rax, %rbx
movb $0x80, %bl
movl %rbx, %ecx
movw $0x1234, %ax
```
>
> (a) Identify the line that must be rejected and correct it. (b) Write the Intel spelling of the corrected program. (c) Give the final `RAX`, `RBX`, `RCX`.
>
> > [!check]- Answer & Why  
> > (a) Line 4: suffix `l` (32-bit) conflicts with `%rbx` (64-bit). The fix that matches the destination `%ecx` is `movl %ebx, %ecx`.
> >
> > (b) Intel:
> >
> > 
> >
> > ```
> > mov eax, 0x7F
> > mov rbx, rax
> > mov bl, 0x80
> > mov ecx, ebx
> > mov ax, 0x1234
> > ```
> >
> > (c) Trace:
> >
> > 1. `RAX = 0x000000000000007F` (32-bit write zeroes the upper half).
> > 2. `RBX = 0x000000000000007F` (64-bit copy).
> > 3. `RBX = 0x0000000000000080` (only the low byte is replaced, and the upper bits were already zero).
> > 4. `RCX = 0x0000000000000080` (32-bit write: low half gets `0x80`, upper half zeroed, so the old all-ones is gone).
> > 5. `RAX = 0x0000000000001234` (16-bit write replaces only the low 16 bits; the rest were zero).
> >
> > Final: `RAX = 0x0000000000001234`, `RBX = 0x0000000000000080`, `RCX = 0x0000000000000080`.

### Retention Anchors

**Decision triggers**

- Reading a line? First decide the **syntax**: `%` and `$` mean AT&T (source first); bare names mean Intel (destination first).
- Before tracing, check **widths**: do both operands name the same size, and does the constant fit?
- Writing a destination? Ask: 32-bit register in x86-64 (upper half zeroed), 8/16-bit register (rest kept), or full width (all replaced)?

**Invariants**

- `mov` never changes its source and never changes flags.
- Data flows source to destination in both syntaxes; only the *written order* flips.
- A trace row is a snapshot: later changes to a source do not reach earlier copies.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The source becomes empty or zero" | It is untouched; two registers now hold the value |
| "AT&T is Intel plus `%`" | Operand order is also reversed |
| AT&T `l` means 64 bits | `l` is 32; 64 is `q` |
| 32-bit write in x86-64 keeps the upper half | It zeroes it; only 8/16-bit writes preserve the rest |
| Assembler warnings about oversized constants can be ignored | Treat them as errors; the value is silently truncated |

**Next:** ch01.it04 (Asking the Kernel: Linux System Calls via `int 0x80` and `syscall`) builds on exactly this skill: you will load numbers into registers with `mov` before asking the kernel for a service.
