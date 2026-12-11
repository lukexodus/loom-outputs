## The Stored-Program Machine: Registers, Memory, and Fetch-Execute

### Advance Organizer

**Where this fits.** So far, memory has been a passive row of numbered bytes. Something must read those bytes and change values, or nothing ever happens. This unit gives the smallest honest model of that something. Every later unit (registers, `MOV`, system calls, GDB tracing) is a refinement of it.

**The problem it solves.** When you read x86 assembly, you need to say what state exists, what changes at each step, and what happens next. Without that, instructions are just strange words.

**Terms we will use (pre-trained):**

- **CPU** (central processing unit): the chip that carries out instructions.
- **Instruction**: one tiny command, such as "put this number in that place" or "add these two".
- **Program**: a list of instructions stored as bytes in memory.
- **Register**: a small, named storage cell inside the CPU.
- **Instruction pointer (ip)**: a register holding the *address* of the next instruction to fetch. Real names: **EIP** (x86-32) and **RIP** (x86-64).
- **Opcode**: the first byte(s) of an instruction, saying *which* operation it is.
- **Immediate**: a constant stored inside the instruction's own bytes.
- **Mnemonic**: a short human-readable name for an instruction, such as `nop`.
- **Assembler**: a program (NASM in this course) that translates mnemonic text into bytes.

**Refreshers.** From ch00.it02: a fixed-width value keeps only its low $n$ bits, so results wrap modulo $2^n$. From ch00.it06: memory is a numbered array of bytes, and multi-byte values are stored least-significant byte first (little-endian).

**Our plan.** The real x86 register names come in the next unit. Here we use an invented 16-bit machine, **TOY16**, so you can focus on the mechanism. Then we confirm the same ideas on real x86 bytes.

> [!question] Entry Prediction  
> Memory is a row of numbered one-byte slots. The bytes of a three-step program (set a number, set another number, add them) sit in slots `0x100` through `0x10A`. A machine must carry out the steps in order with no human helping.
>
> List the minimum things the machine must **keep track of** between steps, and say where you think each one lives (inside the machine, or out in memory).

> [!check]- Answer & Why  
> It needs three things:
>
> 1. **A place marker**: the address of the next instruction to read. Without it, the machine cannot know where it is in the program. This lives inside the CPU (the instruction pointer).
> 2. **A few scratch cells** to hold the numbers being worked on. These also live inside the CPU (registers), because reaching out to memory for every small value is slower.
> 3. **A rule for moving the marker.** An instruction may span several bytes, so the marker must move past *all* the bytes just used.
>
> If you answered "nothing, it just reads on", note that the marker still exists. You simply didn't see it. The program itself stays in memory.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a clerk with a bookmark

Picture a clerk at a desk. Along the wall is a long shelf of numbered slots, and each slot holds one byte. On the desk are three sticky notes labeled `r0`, `r1`, `r2`, each able to hold one 16-bit number, and a **bookmark**.

The clerk follows one rule, forever:

1. Look at the slot under the bookmark. That byte says what kind of job this is and how many more bytes belong to it.
2. Read those bytes, then move the bookmark to the slot just *after* the job.
3. Do the job. It only ever changes a sticky note (or a shelf slot).
4. Repeat.

| Clerk world | Machine world |
| --- | --- |
| Clerk's rule-following | CPU control logic |
| Sticky notes | **Registers** (few, fast, named) |
| Bookmark | **Instruction pointer** (ip) |
| Wall shelf | **Memory** (large, addressed by number) |

The clerk never reads English. The jobs are numbers on the shelf.

#### Representational: the TOY16 program and its decode rules

TOY16 has two instruction kinds. Register numbers are `00`=`r0`, `01`=`r1`, `02`=`r2`. A 16-bit immediate is stored little-endian (low byte first), exactly as in ch00.it06.

| Opcode | Bytes | Length | Meaning |
| --- | --- | --- | --- |
| `01` | `01 rr lo hi` | 4 | `SET rr := imm16` |
| `02` | `02 dd ss` | 3 | `ADD rd := rd + rs` |

Our program lives at address `0x100`. The `(svg_diagram)` below shows the bytes, the instruction boundaries, and where `ip` points after step 2.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 150" role="img" aria-labelledby="memstrip-title" font-family="monospace" font-size="13">  
 <title id="memstrip-title">TOY16 program bytes in memory with ip after step 2 (svg_diagram)</title>  
 <text x="516" y="14" text-anchor="middle" fill="currentColor">ip = 0x108</text>  
 <line x1="516" y1="20" x2="516" y2="42" stroke="currentColor" stroke-width="2" />  
 <polygon points="510,40 522,40 516,50" fill="currentColor" />  
 <g fill="none" stroke="currentColor">  
 <rect x="40" y="50" width="56" height="40" />  
 <rect x="96" y="50" width="56" height="40" />  
 <rect x="152" y="50" width="56" height="40" />  
 <rect x="208" y="50" width="56" height="40" />  
 <rect x="264" y="50" width="56" height="40" />  
 <rect x="320" y="50" width="56" height="40" />  
 <rect x="376" y="50" width="56" height="40" />  
 <rect x="432" y="50" width="56" height="40" />  
 <rect x="488" y="50" width="56" height="40" stroke-width="3" />  
 <rect x="544" y="50" width="56" height="40" />  
 <rect x="600" y="50" width="56" height="40" />  
 </g>  
 <g fill="currentColor" text-anchor="middle">  
 <text x="68" y="75">01</text><text x="124" y="75">00</text><text x="180" y="75">05</text><text x="236" y="75">01</text>  
 <text x="292" y="75">01</text><text x="348" y="75">01</text><text x="404" y="75">07</text><text x="460" y="75">00</text>  
 <text x="516" y="75">02</text><text x="572" y="75">00</text><text x="628" y="75">01</text>  
 </g>  
 <g fill="currentColor" text-anchor="middle" font-size="11">  
 <text x="68" y="104">0x100</text><text x="124" y="104">0x101</text><text x="180" y="104">0x102</text><text x="236" y="104">0x103</text>  
 <text x="292" y="104">0x104</text><text x="348" y="104">0x105</text><text x="404" y="104">0x106</text><text x="460" y="104">0x107</text>  
 <text x="516" y="104">0x108</text><text x="572" y="104">0x109</text><text x="628" y="104">0x10A</text>  
 </g>  
 <g fill="none" stroke="currentColor">  
 <path d="M42 112 V120 H262 V112" />  
 <path d="M266 112 V120 H486 V112" />  
 <path d="M490 112 V120 H654 V112" />  
 </g>  
 <g fill="currentColor" text-anchor="middle" font-size="12">  
 <text x="152" y="138">SET r0 (4 bytes)</text>  
 <text x="376" y="138">SET r1 (4 bytes)</text>  
 <text x="572" y="138">ADD (3 bytes)</text>  
 </g>  
</svg>

#### Worked Example: tracing all three steps

Initial state: `ip = 0x100`, `r0 = r1 = r2 = 0x0000`.

| Step | Fetch at | Bytes consumed | Decoded | ip after fetch | r0 | r1 | r2 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| start |  |  |  | `0x100` | `0x0000` | `0x0000` | `0x0000` |
| 1 | `0x100` | `01 00 05 01` | `SET r0 := 0x0105` | `0x104` | `0x0105` | `0x0000` | `0x0000` |
| 2 | `0x104` | `01 01 07 00` | `SET r1 := 0x0007` | `0x108` | `0x0105` | `0x0007` | `0x0000` |
| 3 | `0x108` | `02 00 01` | `ADD r0 := r0 + r1` | `0x10B` | `0x010C` | `0x0007` | `0x0000` |

**Why each number is what it is:**

- **Step 1.** The byte at `0x100` is `01`, so the decode table says "SET, 4 bytes total". The bytes `05 01` are low-then-high, so the immediate is `0x0105` (261 decimal). The ip becomes $0x100 + 4 = 0x104$.
- **Step 2.** The bytes `07 00` give `0x0007`. The ip becomes $0x104 + 4 = 0x108$.
- **Step 3.** The opcode `02` means "ADD, 3 bytes", so the ip becomes $0x108 + 3 = 0x10B$. Then execute: $261 + 7 = 268 = 0x010C$. `r1` is only read, and `r2` is untouched.

Notice that in every row the ip already points at the **next** instruction, not the one just run.

#### Faded Example 1: you complete the trace

Memory at `0x200`: `01 02 10 00 | 01 00 F0 00 | 02 02 00`.  
Start: `ip = 0x200`, all registers `0x0000`.  
Step 1 is done for you: it decodes as `SET r2 := 0x0010`, with ip `0x204`, `r2 = 0x0010`.

> [!question] Faded Step  
> Decode and give the full register state and ip after **step 2** and after **step 3**.

> [!check]- Answer & Why
>
> - **Step 2:** the bytes at `0x204` are `01 00 F0 00`, so this is `SET r0 := 0x00F0`. The ip becomes `0x208`, and the registers are `r0=0x00F0`, `r1=0x0000`, `r2=0x0010`.
> - **Step 3:** the bytes at `0x208` are `02 02 00`, so this is `ADD r2 := r2 + r0`. The ip becomes `0x20B`. Then $0x0010 + 0x00F0 = 0x0100$, so the registers are `r0=0x00F0`, `r1=0x0000`, `r2=0x0100`.
>
> The ADD changes only its destination register, `r2`. The ip moves by the instruction's own length (3 bytes), not by a fixed amount.

#### Faded Example 2: you decode from raw bytes

Memory at `0x300`: `01 01 34 12 | 01 00 01 00 | 02 01 00`.  
Start: `ip = 0x300`, all registers `0x0000`.

> [!question] Faded Step  
> Write the three decoded instructions. Then give the final `r0`, `r1`, `r2` and the final ip.

> [!check]- Answer & Why
>
> - `01 01 34 12` is `SET r1 := 0x1234`. Little-endian: the low byte `34` comes first, so the value is `0x1234`, not `0x3412`. The ip is `0x304`.
> - `01 00 01 00` is `SET r0 := 0x0001`. The ip is `0x308`.
> - `02 01 00` is `ADD r1 := r1 + r0`, which gives $0x1234 + 1 = 0x1235$. The ip is `0x30B`.
>
> Final state: `r0=0x0001`, `r1=0x1235`, `r2=0x0000`, `ip=0x30B`.

#### Abstract: the invariant

> **State** = (registers, ip, memory). **One cycle** = fetch → update ip → decode → execute. For straight-line code, $ip_{k+1} = ip_k + L_k$, where $L_k$ is the byte length of instruction $k$. Text never exists at run time, only bytes.

#### Run it on real x86 (local VM, flat binaries)

The assembler can emit raw bytes with no operating-system packaging (`-f bin`). We only *inspect* these files. They are not Linux executables, so do not run them.

```bash
printf 'bits 32\nnop\nnop\nret\n' > tiny32.asm
nasm -f bin tiny32.asm -o tiny32.bin
ls -l tiny32.bin
xxd tiny32.bin                 # fallback if xxd is missing: od -An -tx1 tiny32.bin
objdump -D -b binary -m i386 -M intel tiny32.bin
```

> [!question] Predict Before Running  
> How many bytes will `tiny32.bin` contain, and what are their values? The mnemonics `nop`, `nop`, `ret` map to one byte each.

> [!check]- Answer & Why  
> Three bytes: `90 90 C3`. In x86, `nop` (do nothing) is the single byte `0x90` and `ret` is `0xC3`. The assembler translated three lines of text into three numbers. The disassembler, `objdump -D`, then does the reverse and guesses mnemonics from bytes. Layout details of the output vary by tool version, so check that the byte column and mnemonic column agree.

### First-Principles Mechanism & Misconceptions

The loop below is the whole machine. Every x86 instruction you will ever meet fits into it.

```mermaid
flowchart TD
  A["ip holds address A"] --> B["FETCH: read opcode byte at A, then the operand bytes it calls for"]
  B --> C["UPDATE: ip := A + instruction length"]
  C --> D["DECODE: opcode bits select the operation"]
  D --> E["EXECUTE: change a register or memory"]
  E --> A
```

**Why the ip moves *before* execute.** Fetching is what reveals the instruction's length, so the machine learns where the next instruction begins during the fetch. By the time the instruction runs, the ip already names its successor. [Inference: this ordering is why x86 later defines some address calculations relative to the *next* instruction. We will see this in a later unit.]

**Why registers *and* memory.** Registers sit inside the CPU, so they are the fastest storage it has, but there are only a few. Memory is large but much slower by comparison (caches hide some of the cost).

|  | Registers | Memory |
| --- | --- | --- |
| Location | Inside the CPU | Outside the CPU |
| Count | Few (x86-32: eight general-purpose; x86-64: sixteen) | Billions of bytes |
| Referred to by | **Name** | **Numeric address** |
| Speed | Fastest | Slower |

The x86 register names and widths are the next unit.

**Boundary conditions.**

- The CPU cannot tell code bytes from data bytes. It decodes whatever the ip points at. If the ip lands mid-instruction (say, TOY16 at `0x101`), the byte `00` is not a valid opcode, and real x86 raises an invalid-opcode fault that Linux reports as "Illegal instruction".
- TOY16 has no stop instruction, so after `0x10B` it would fetch whatever bytes follow. Real programs ask the operating system to end them, which is a later unit.
- Real silicon overlaps and reorders internal work for speed, but the architecture guarantees results *as if* the cycle ran one instruction at a time. Your hand trace follows that contract.

> [!question] Predict — Misconception 1 ("the CPU executes my assembly text")  
> You assemble `tiny32.asm` into `tiny32.bin` and then delete `tiny32.asm`. A machine loads `tiny32.bin`. Does the program still work? Would you find the letters `n`, `o`, `p` anywhere in the file?

> [!check]- Answer & Why  
> **Refute:** It works fine, and the letters appear nowhere. `xxd` shows only `90 90 c3`.  
> **Repair:** The CPU's circuits recognize *bit patterns* in opcodes. They contain no text parser. The `.asm` file is a note for humans and the assembler. At run time, only bytes exist.

> [!question] Predict — Misconception 2 ("the assembler merely checks my code")  
> If NASM only checked syntax, what would `nasm -f bin tiny32.asm -o tiny32.bin` leave on disk?

> [!check]- Answer & Why  
> **Refute:** A checker would leave nothing. NASM leaves a 3-byte file.  
> **Repair:** The assembler is a *translator* from mnemonic text to machine-code bytes. Complaints about bad syntax are a side effect. The `objdump -D` disassembler runs the translation backward.

> [!question] Predict — Misconception 3 ("the ip points at the instruction that just finished")  
> In the Worked Example, step 1 just ran the instruction at `0x100`. What is the ip now, and what does it address?

> [!check]- Answer & Why  
> **Refute:** The ip is `0x104`, the address of step 2, which has *not* run yet.  
> **Repair:** Read "ip" as "next to fetch". The instruction you just ran is *behind* it, at ip minus its length. This holds for EIP and RIP exactly as for TOY16.

### Contrasting Cases

| Case | Bytes | Instruction length | ip width | Observed ip behavior |
| --- | --- | --- | --- | --- |
| **A. TOY16** | `01 00 05 01 …` | 3–4 bytes (mixed) | 16 bits | `0x100 → 0x104 → 0x108 → 0x10B` |
| **B. x86-32** | `90 90 C3` (`bits 32`) | 1 byte each here | EIP, 32 bits | after each `nop`: next address = previous + 1 |
| **C. x86-64** | `90 90 C3` (`bits 64`) | 1 byte each here | RIP, 64 bits | same +1 steps; the pointer is wider |
| **Non-example** | the *text* `nop` as ASCII: `6E 6F 70` | not a no-op | n/a | executing it would not mean "nothing" |

You can verify cases B and C yourself:

```bash
printf 'bits 64\nnop\nnop\nret\n' > tiny64.asm
nasm -f bin tiny64.asm -o tiny64.bin
cmp tiny32.bin tiny64.bin && echo identical
printf 'nop' > nop_text.bin
objdump -D -b binary -m i386 -M intel nop_text.bin
```

**What varies and what stays fixed:**

- **Same bytes, different pointer width.** `90 90 C3` is byte-identical in both modes, but EIP can name $2^{32}$ distinct byte addresses while RIP is 64 bits wide.
- **The non-example.** The ASCII bytes for the letters in `nop` are `6E 6F 70` (spiral link: ASCII in hex dumps). Decoded as code, `6E` and `6F` are port-output instructions and `70` starts a conditional jump. None is a no-op. The `objdump` of `nop_text.bin` should show something other than `nop`, and the final byte may print oddly because it is an incomplete instruction.
- **Mode matters for meaning.** The same byte can decode differently by mode. For example, `0x40` is a one-byte increment instruction in x86-32 but a prefix byte in x86-64. You will decode this later.
- **Variable length.** x86 instructions run from 1 to 15 bytes, so, as in TOY16, you cannot assume the ip advances by a fixed amount.

**AT&T (GAS) lens.** These instructions have no operands, so there is nothing to reorder and `nop` and `ret` read the same in `objdump -M att`. Some older binutils versions print a size letter on `ret` in 64-bit output (`retq`) [Unverified for your VM's version]. Operand order and size suffixes start to diverge in later units.

**Windows x64 contrast.** The fetch-execute cycle and instruction pointer are CPU properties, so they are identical on Windows. Differences begin at the operating-system interface (ABI and API conventions), covered later.

### Exit Check (Unassisted Production)

> [!question] Mechanism Recall  
> The ip is `0x108` and the bytes at `0x108` are `02 00 01`. State, in order, what the machine does with those bytes, and give the ip's value *while* the ADD executes.

> [!check]- Answer & Why  
> It fetches the opcode `02`, learns the instruction is 3 bytes long, and reads `00 01`. It then updates the ip to $0x108 + 3 = 0x10B$, decodes `ADD r0 := r0 + r1`, and executes it. While the ADD executes, the ip is already `0x10B`, the *next* instruction's address. The ip is updated during fetch, not at the end.

> [!question] Discrimination  
> You assembled `tiny.asm` into `tiny.bin`. Which of these changes what a machine loading `tiny.bin` would execute?  
> (a) Change `nop` to `hlt` in `tiny.asm` and save, without re-running NASM.  
> (b) Use a hex editor to change a `90` in `tiny.bin` to `F4`.  
> (c) Rename `tiny.asm`.

> [!check]- Answer & Why  
> Only **(b)**. The machine consumes bytes, not source text. (a) changes only the note-to-human, and nothing changes until NASM re-translates. (c) affects neither. Editing the bytes directly changes the program, which is the ground truth the CPU sees.

> [!question] Novel Transfer  
> Memory at `0x400`: `01 00 FE FF | 01 01 05 00 | 02 00 01`. Start `ip = 0x400`, all registers `0x0000`, 16-bit registers, no flags. Give the ip and registers after each step.

> [!check]- Answer & Why
>
| Step | Decoded | ip | r0 | r1 |
| --- | --- | --- | --- | --- |
| 1 | `SET r0 := 0xFFFE` | `0x404` | `0xFFFE` | `0x0000` |
| 2 | `SET r1 := 0x0005` | `0x408` | `0xFFFE` | `0x0005` |
| 3 | `ADD r0 := r0 + r1` | `0x40B` | `0x0003` | `0x0005` |
>
> `FE FF` is low-then-high, so the value is `0xFFFE`, not `0xFEFF`. The true sum is $0xFFFE + 5 = 0x10003$. A 16-bit register keeps only the low 16 bits (modulo $2^{16}$), so the extra bit is discarded and the result is `0x0003`. TOY16 has no flags, so nothing records that carry.

> [!question] Spiral Link (ch00.it06)  
> In the Worked Example, which address holds the byte `01` of `0x0105`, and which holds `05`? If a *big-endian* toy stored the same immediate, what would the two bytes of that immediate be, in address order?

> [!check]- Answer & Why  
> `05` (the low byte) is at `0x102` and `01` (the high byte) is at `0x103`, because little-endian stores the least-significant byte at the lowest address. A big-endian toy would store `01 05` in address order. x86-32 and x86-64 are both little-endian, so TOY16's byte order is exactly what you will see in real dumps.

### Retention Anchors

- **Primitives:** registers (few, fast, named) · memory (large, addressed by number) · ip (address of the *next* instruction) · opcode · immediate · assembler (text → bytes) · disassembler (bytes → text).
- **Causal edges:**
  - ip → memory → bytes fetched → length known → ip advances.
  - Opcode bits → decode → execute → register or memory changes.
  - Instruction length varies, so ip steps vary: $ip_{k+1} = ip_k + L_k$ for straight-line code.
  - Assembling happens *before* run time, so the CPU only ever sees bytes.
- **Refuted misconceptions:**
  - The CPU executes assembly text → it executes bytes only.
  - The assembler merely checks → it translates and emits the bytes.
  - ip points at the instruction that just finished → it addresses the next one to fetch.
- **Next:** ch01.it02 names the real general-purpose registers in 32-bit and 64-bit modes.
