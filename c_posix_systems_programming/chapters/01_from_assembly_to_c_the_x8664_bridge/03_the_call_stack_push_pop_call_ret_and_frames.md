## The Call Stack: push, pop, call, ret, and Frames

### Advance Organizer

**Where this fits.** In ch01.it01 you read registers, `mov`, `lea`, and `[base + index*scale + disp]`. In ch01.it02 you saw that `if` and `while` become compare-and-jump, where `jmp` sets the program counter (`rip`) to a label and never remembers where it came from.

**The problem.** A *function* in assembly is just a labeled block of instructions. To use one you need three things that `jmp` cannot give you:

1. Go there, do the work, and come back to exactly the instruction after the one that left.
2. Do this even when the function itself calls another function, which calls another.
3. Give each running function private scratch space for its local variables, without functions trampling each other.

One mechanism solves all three: the **call stack**. This unit is pure assembly on purpose. In ch01.it04 you will write C from a blank file, and every C function you write will occupy a frame shaped exactly like the ones you draw here.

**New terms, defined once:**

- **Caller / callee:** the function that does the calling, and the function being called.
- **Return address:** the address of the instruction right after a `call`, the place the callee must come back to.
- **Stack:** a region of ordinary memory used last-in-first-out, with a register `rsp` marking its top.
- **Frame:** the slice of the stack that belongs to one running function.

> [!question] Entry Prediction  
> `main` executes `call f`. Inside `f`, the program executes `call g`. When `g` reaches its final `ret`, the CPU must resume inside `f`. When `f` reaches *its* `ret`, it must resume inside `main`.
>
> You have only registers (a handful, each holding one value) and memory (a big byte-addressed array). **Where must the "come back here" addresses be stored, and in what order must they be retrieved?** Commit to an answer before reading on.

> [!check]- Answer & Why  
> They must be stored **in memory**, and retrieved **most-recent-first**.
>
> - The only register that tracks "where am I" is `rip`, and the callee overwrites it as it runs. A fixed handful of registers cannot hold an unbounded chain of pending returns either.
> - Memory is large and addressable, so it can hold as many saved addresses as there are pending calls.
> - `g` was called last, so it must return first. Then `f`, then `main`. Last-in-first-out is the order the chain forces.
>
> A last-in-first-out pile of return addresses in memory is the call stack.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a paper-and-bookmark scenario)

You are following a repair manual. Step 4 says "do the Wiring procedure on page 40." You put a sticky note on step 4, then go to page 40.

Halfway through Wiring, a step says "do Grounding on page 80." You put a second sticky note on that line, on top of the first, and go to page 80.

When Grounding ends, you take the **top** note and resume where it points. When Wiring ends, the **next** note is now on top. You never reach into the middle of the pile.

Each procedure also gets its own **scratch sheet** for jotted numbers. You put the sheet on the pile when the procedure starts and throw it away when it ends.

| Paper scenario | Machine equivalent |
| --- | --- |
| Sticky note | Return address |
| Scratch sheet | Local-variable slots |
| The pile | The stack |
| "The top of the pile" | Address held in `rsp` |
| Sticky note + scratch sheet for one procedure | One frame |

#### Stage 2: Representational (the four instructions as memory operations)

The stack is **ordinary memory** (the byte-addressed array from ch00.it02). Two conventions make it a stack:

- `rsp` holds the address of the top item.
- On x86-64 the stack **grows toward lower addresses**, so a new item goes at a *smaller* address than the previous one.

Each slot below is 8 bytes (a 64-bit word):

| Instruction | Equivalent in plain steps |
| --- | --- |
| `push v` | `sub rsp, 8`, then store `v` at `[rsp]` |
| `pop r` | load `[rsp]` into `r`, then `add rsp, 8` |
| `call L` | `push` (address of the next instruction), then set `rip = L` |
| `ret` | `pop` the top word *into* `rip` |

`call` is `jmp` plus "remember where to come back." `ret` is a jump to whatever the top of the stack says.

#### Stage 3: Abstract (the invariants)

1. **I1.** `rsp` holds the address of the most recently pushed word. Pushing lowers `rsp` by 8; popping raises it by 8.
2. **I2.** `call` pushes the return address. `ret` pops it into `rip`. `ret` does not check what it pops; it trusts the top of the stack completely.
3. **I3 (balance).** By the time a function executes `ret`, `rsp` must point at the return address. Everything the function pushed or reserved must have been removed.
4. **I4 (frame layout).** Once a function sets up the register `rbp` as a fixed *ruler* (the **frame pointer**, introduced below), these offsets hold:

| Location | Contents |
| --- | --- |
| `[rbp + 8]` | Return address (pushed by the caller's `call`) |
| `[rbp]` | The caller's saved `rbp` |
| `[rbp - 8]`, `[rbp - 16]`, … | This function's local slots |

**Why `rbp` as a ruler?** `rsp` moves every time something is pushed. A local at `[rsp+8]` would become `[rsp+16]` after one push, which is confusing. `rbp` is set once at function entry and then stays fixed, so a local lives at the same `[rbp-8]` for the function's whole lifetime.

### First-Principles Mechanism & Misconceptions

#### The standard setup and teardown, with the reason for each line

Every function in this unit begins and ends with the same lines (named the *prologue* and *epilogue*):

```
push rbp          ; save the caller's ruler (it will need it back)
mov  rbp, rsp     ; my ruler = the current top, so [rbp] is the saved value
sub  rsp, 16      ; reserve two 8-byte local slots: [rbp-8] and [rbp-16]
   ...body...
mov  rsp, rbp     ; discard my locals (rsp back to the saved rbp)
pop  rbp          ; restore the caller's ruler; rsp now at the return address
ret               ; pop return address into rip
```

**Why `sub rsp, 16` exists:** without it, `rsp` would still equal `rbp`. A `call` in the body would push its return address at `rsp - 8`, which is exactly `[rbp-8]`, and silently overwrite your first local. Moving `rsp` *below* your locals makes later pushes land beneath them.

#### Worked Example: `main` calls `f`, `f` calls `g`

Save this as `stack.s`. The `.intel_syntax noprefix` line tells GNU assembler to accept the Intel syntax you already read. By a convention that ch01.it04 will explain, the value left in `rax` when `main` returns becomes the program's exit status. Take that on trust for now.

```
    .intel_syntax noprefix
    .globl main, f, g, f_after_g
    .text
g:
    push rbp
    mov  rbp, rsp
    sub  rsp, 16
    mov  QWORD PTR [rbp-8], 7     # g's local = 7
    mov  rax, [rbp-8]             # rax = 7
    mov  rsp, rbp
    pop  rbp
    ret
f:
    push rbp
    mov  rbp, rsp
    sub  rsp, 16
    mov  QWORD PTR [rbp-8], 5     # f's local = 5
    call g
f_after_g:
    add  rax, [rbp-8]             # 7 + 5 = 12
    mov  rsp, rbp
    pop  rbp
    ret
main:
    push rbp
    mov  rbp, rsp
    sub  rsp, 16
    mov  QWORD PTR [rbp-8], 30    # main's local = 30
    call f
    add  rax, [rbp-8]             # 12 + 30 = 42
    mov  rsp, rbp
    pop  rbp
    ret
    .section .note.GNU-stack,"",@progbits
```

Build and run: `gcc -g -o stack stack.s && ./stack; echo $?` should print `42`.

`main` itself was *called* by startup code, so even `main` begins with a return address on the stack. Call it **R0**. The addresses below are **illustrative** (real ones have 12 hex digits and change between runs), but every step is exact arithmetic. `S` is the startup code's `rbp`. `RA_main` and `RA_f` are the return addresses pushed by `call f` and `call g`.

**Trace (every instruction, with `rsp` and `rbp` after it executes):**

| # | In | Instruction | rsp | rbp | Memory change / note |
| --- | --- | --- | --- | --- | --- |
| 1 | main | *(entry)* | 0x7F00 | S | `[0x7F00] = R0` |
| 2 | main | `push rbp` | 0x7EF8 | S | `[0x7EF8] = S` |
| 3 | main | `mov rbp, rsp` | 0x7EF8 | 0x7EF8 | ruler set |
| 4 | main | `sub rsp, 16` | 0x7EE8 | 0x7EF8 | slots 0x7EF0, 0x7EE8 reserved |
| 5 | main | `mov [rbp-8], 30` | 0x7EE8 | 0x7EF8 | `[0x7EF0] = 30` |
| 6 | main | `call f` | 0x7EE0 | 0x7EF8 | `[0x7EE0] = RA_main`; `rip = f` |
| 7 | f | `push rbp` | 0x7ED8 | 0x7EF8 | `[0x7ED8] = 0x7EF8` |
| 8 | f | `mov rbp, rsp` | 0x7ED8 | 0x7ED8 |  |
| 9 | f | `sub rsp, 16` | 0x7EC8 | 0x7ED8 |  |
| 10 | f | `mov [rbp-8], 5` | 0x7EC8 | 0x7ED8 | `[0x7ED0] = 5` |
| 11 | f | `call g` | 0x7EC0 | 0x7ED8 | `[0x7EC0] = RA_f`; `rip = g` |
| 12 | g | `push rbp` | 0x7EB8 | 0x7ED8 | `[0x7EB8] = 0x7ED8` |
| 13 | g | `mov rbp, rsp` | 0x7EB8 | 0x7EB8 |  |
| 14 | g | `sub rsp, 16` | 0x7EA8 | 0x7EB8 |  |
| 15 | g | `mov [rbp-8], 7` | 0x7EA8 | 0x7EB8 | `[0x7EB0] = 7` ← **diagram below** |
| 16 | g | `mov rax, [rbp-8]` | 0x7EA8 | 0x7EB8 | `rax = 7` |
| 17 | g | `mov rsp, rbp` | 0x7EB8 | 0x7EB8 | locals discarded |
| 18 | g | `pop rbp` | 0x7EC0 | 0x7ED8 | f's ruler restored |
| 19 | g | `ret` | 0x7EC8 | 0x7ED8 | `rip = RA_f`; the 7 is **still in the bytes** at 0x7EB0 |
| 20 | f | `add rax, [rbp-8]` | 0x7EC8 | 0x7ED8 | `rax = 12` |
| 21 | f | `mov rsp, rbp` | 0x7ED8 | 0x7ED8 |  |
| 22 | f | `pop rbp` | 0x7EE0 | 0x7EF8 |  |
| 23 | f | `ret` | 0x7EE8 | 0x7EF8 | `rip = RA_main` |
| 24 | main | `add rax, [rbp-8]` | 0x7EE8 | 0x7EF8 | `rax = 42` |
| 25 | main | `mov rsp, rbp` | 0x7EF8 | 0x7EF8 |  |
| 26 | main | `pop rbp` | 0x7F00 | S |  |
| 27 | main | `ret` | 0x7F08 | S | `rip = R0`; exit status 42 |

Here is the stack at step 15, the deepest moment:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 436" width="100%" role="img" aria-label="Stack contents while g is running, main to f to g (svg_diagram)" font-family="monospace" font-size="13">  
<title>Stack contents at step 15 while g is running (svg_diagram)</title>  
<text x="20" y="22" font-weight="bold" fill="currentColor">address</text>  
<text x="235" y="22" font-weight="bold" fill="currentColor" text-anchor="middle">contents (8-byte slot)</text>  
<text x="462" y="22" font-weight="bold" fill="currentColor">owner</text>  
<g stroke="#555" stroke-width="1">  
<rect x="110" y="40" width="250" height="30" fill="`#ffe9b3`" />  
<rect x="110" y="70" width="250" height="30" fill="`#dbe7ff`" />  
<rect x="110" y="100" width="250" height="30" fill="`#d9f2d9`" />  
<rect x="110" y="130" width="250" height="30" fill="`#eeeeee`" />  
<rect x="110" y="160" width="250" height="30" fill="`#ffe9b3`" />  
<rect x="110" y="190" width="250" height="30" fill="`#dbe7ff`" />  
<rect x="110" y="220" width="250" height="30" fill="`#d9f2d9`" />  
<rect x="110" y="250" width="250" height="30" fill="`#eeeeee`" />  
<rect x="110" y="280" width="250" height="30" fill="`#ffe9b3`" />  
<rect x="110" y="310" width="250" height="30" fill="`#dbe7ff`" />  
<rect x="110" y="340" width="250" height="30" fill="`#d9f2d9`" />  
<rect x="110" y="370" width="250" height="30" fill="`#eeeeee`" />  
</g>  
<g fill="currentColor">  
<text x="20" y="60">0x7F00</text>  
<text x="20" y="90">0x7EF8</text>  
<text x="20" y="120">0x7EF0</text>  
<text x="20" y="150">0x7EE8</text>  
<text x="20" y="180">0x7EE0</text>  
<text x="20" y="210">0x7ED8</text>  
<text x="20" y="240">0x7ED0</text>  
<text x="20" y="270">0x7EC8</text>  
<text x="20" y="300">0x7EC0</text>  
<text x="20" y="330">0x7EB8</text>  
<text x="20" y="360">0x7EB0</text>  
<text x="20" y="390">0x7EA8</text>  
<text x="20" y="424">▼ lower addresses</text>  
</g>  
<g fill="#111" text-anchor="middle" font-size="12">  
<text x="235" y="60">return → startup code (R0)</text>  
<text x="235" y="90">saved rbp (startup's, S)</text>  
<text x="235" y="120">main local = 30</text>  
<text x="235" y="150">main spare slot (reserved, unwritten)</text>  
<text x="235" y="180">return → main, after call f</text>  
<text x="235" y="210">saved rbp = 0x7EF8</text>  
<text x="235" y="240">f local = 5</text>  
<text x="235" y="270">f spare slot (reserved, unwritten)</text>  
<text x="235" y="300">return → f, after call g</text>  
<text x="235" y="330">saved rbp = 0x7ED8</text>  
<text x="235" y="360">g local = 7</text>  
<text x="235" y="390">g spare slot (reserved, unwritten)</text>  
</g>  
<g fill="currentColor">  
<text x="368" y="334">◄ rbp</text>  
<text x="368" y="394">◄ rsp</text>  
</g>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M452 70 L452 160" />  
<path d="M452 190 L452 280" />  
<path d="M452 310 L452 400" />  
</g>  
<g fill="currentColor">  
<text x="462" y="120">main frame</text>  
<text x="462" y="240">f frame</text>  
<text x="462" y="360">g frame</text>  
</g>  
</svg>

Read it bottom to top as "most recent to oldest." Each yellow return-address slot was pushed by a `call`, and each blue slot by a `push rbp`. The green and gray slots were reserved by `sub rsp, 16`. The `rbp` arrow marks the ruler position (`[rbp+8]` is the yellow slot just above it, `[rbp-8]` the green slot just below it).

#### Faded Example: your turn, a third call

Suppose `g`, right after step 15 (`rsp = 0x7EA8`, `rbp = 0x7EB8`), executes `call h`. The function `h` uses the same setup as the others and then runs `mov QWORD PTR [rbp-8], 9`. Fill in the blanks.

| Event | rsp | rbp | Memory |
| --- | --- | --- | --- |
| `call h` | ? | 0x7EB8 | `[?] = ?` |
| `push rbp` | ? | 0x7EB8 | `[?] = ?` |
| `mov rbp, rsp` | ? | ? |  |
| `sub rsp, 16` | ? | ? |  |
| `mov [rbp-8], 9` | ? | ? | `[?] = 9` |

How many return addresses are on the stack now, including R0?

> [!question] Faded Example  
> Complete the table, using the same arithmetic as the trace: `call` and `push` each subtract 8 from `rsp`, and `sub rsp, 16` subtracts 16.

> [!check]- Answer & Why
>
| Event | rsp | rbp | Memory |
| --- | --- | --- | --- |
| `call h` | 0x7EA0 | 0x7EB8 | `[0x7EA0] = RA_g` |
| `push rbp` | 0x7E98 | 0x7EB8 | `[0x7E98] = 0x7EB8` |
| `mov rbp, rsp` | 0x7E98 | 0x7E98 |  |
| `sub rsp, 16` | 0x7E88 | 0x7E98 |  |
| `mov [rbp-8], 9` | 0x7E88 | 0x7E98 | `[0x7E90] = 9` |
>
> There are **four** return addresses: R0, RA_main, RA_f, and RA_g.
>
> **Why:** each step subtracts from `rsp` exactly as before, because the stack grows toward lower addresses and every pushed item is 8 bytes. `h`'s local is `[rbp-8]`, which is 0x7E98 − 8 = 0x7E90. Each frame sits directly below its caller's frame, so the stack depth equals the number of calls still pending.

#### Run it yourself

Assemble with `-g`, then use `break *g` (the `*` forces a breakpoint on the very first instruction, before the prologue):

```
gdb ./stack
(gdb) break *g
(gdb) run
(gdb) info registers rsp rbp
(gdb) x/2gx $rsp        # first word is the return address pushed by call g
(gdb) stepi             # repeat; watch rsp drop by 8 after push rbp
(gdb) x/4gx $rsp
```

Your addresses will differ from the diagram. The *shape* should match: the first word at `rsp` on entry to `g` is an address inside `f`. You can confirm with `info symbol <that address>`, which should print `f + N`.

#### Misconception 1: "A local variable still has its valid value after the function returns"

> [!question] Predict  
> After step 19 (`g` has returned), `f` calls a *different* function `h`, which uses the same prologue and does `mov [rbp-8], 9`. Before running it, predict what is stored at address 0x7EB0 (where `g`'s local 7 lived) **before** `h` runs and **after** `h` runs.

**Refute (experiment).** Modify `f` to read:

```
    call g
f_after_g:
    call h
f_after_h:
    add  rax, [rbp-8]
```

Add this function (it never touches `rax`, so the exit status stays 42):

```
h:
    push rbp
    mov  rbp, rsp
    sub  rsp, 16
    mov  QWORD PTR [rbp-8], 9
    mov  rsp, rbp
    pop  rbp
    ret
```

Add `f_after_h` to the `.globl` line. In gdb run `break *f_after_g`, then `run`, then `x/gx $rsp-24`; this shows `7`. Next run `break *f_after_h`, `continue`, and the same `x/gx $rsp-24` shows `9`.

**Repair.** `ret` moves `rsp` upward. It does not erase anything. Bytes below `rsp` are *unowned*: they hold whatever the last function left, until the next call reuses that space. The slot's usable lifetime runs from `sub rsp, N` to the matching `mov rsp, rbp`. After that, the contents are **not valid**, because they change depending on which call runs next. Later in this course you will meet C bugs whose entire root cause is reading a frame slot after its frame has ended.

> [!check]- Answer & Why  
> Before `h` runs, 0x7EB0 still holds 7. After `h` runs, it holds 9.
>
> **Why:** `h` is called from `f` at the same stack depth where `g` was called, so its frame lands on the same addresses. `call h` pushes at 0x7EC0, `push rbp` at 0x7EB8, and `h`'s `[rbp-8]` is 0x7EB0, the very slot `g` used. Nothing "freed" the 7 and nothing preserved it; the slot was simply no longer owned by anyone.

#### Misconception 2: "The stack is a separate machine from the rest of memory"

> [!question] Predict  
> Is there a special "read the stack" instruction, or a separate stack memory chip with its own addressing? What would you type in gdb to see the stack's bytes?

**Refute.** In `g`, `mov rax, [rbp-8]` uses exactly the memory-operand form from ch01.it01. `x/gx $rsp` in gdb is the same `x` command you would use on any address. And `push v` is only shorthand for `sub rsp, 8` followed by an ordinary store to `[rsp]`.

**Repair.** The stack is **one register (`rsp`) plus a discipline** applied to a region of the same byte-addressed array that holds everything else. The operating system sets the region aside when the program starts. `push`, `pop`, `call`, and `ret` are convenient instructions that use `rsp` implicitly, but the bytes they touch are ordinary memory.

> [!check]- Answer & Why  
> There is no special stack read instruction or separate memory. `mov rax, [rsp]`, `mov rax, [rbp-8]`, and `lea rax, [rsp+8]` all work on the stack with ordinary addressing.
>
> **Why:** the hardware only knows addresses and `rsp`'s implicit role in four instructions. "Stack" describes how software *uses* a region, not a different kind of memory. Because it is ordinary memory, any instruction with a valid memory operand can read or write any slot in it, including slots that belong to other frames.

#### Boundary conditions: when this frame model stops matching real binaries

This model assumes the standard calling convention (ABI), **no `-O2` inlining**, and **no frame-pointer omission**.

| Assumption | What breaks it | What you would see |
| --- | --- | --- |
| Every function runs `push rbp; mov rbp, rsp` | Optimizers omit the frame pointer | No `push rbp`; locals are addressed as `[rsp + disp]`, so offsets shift as `rsp` moves |
| Every call has a `call`/`ret` pair | Inlining, or a tail call (`jmp` instead of `call`+`ret`) | Frames missing from the stack; fewer return addresses than the source suggests |
| Everything below `rsp` is dead | Standard ABI reserves a 128-byte "red zone" below `rsp` that a function with no calls may use without moving `rsp` | A leaf function's locals can sit under `rsp` |
| The stack is unbounded | Linux limits it (commonly 8 MiB; check `ulimit -s`) | A call chain that never returns exhausts it and the program crashes |
| Our toy never calls library code | Library calls require `rsp` to be 16-byte aligned at the `call` | Our examples skip this; real code obeys it |

### Contrasting Cases

| Case | Shape | Max return addresses on stack at once (incl. R0) | Frame addresses reused? | Outcome |
| --- | --- | --- | --- | --- |
| **A: Nested** | `main → f → g` | 3 (R0, RA_main, RA_f) at `g`'s entry | No: each frame sits below its caller's | Works; stack depth tracks calls pending |
| **B: Sequential** | `f` calls `g`, then `h` | 3 at most, since `g` and `h` are never active together | **Yes**: `g` and `h` share the same slots | Works; the second call overwrites the first's leftovers |
| **Non-example: `jmp` instead of `call`** | `f` runs `jmp g` mid-body | `g`'s `ret` finds no return address for `g` | n/a | `g`'s `ret` pops whatever is above its saved `rbp`, which is `f`'s *reserved, unwritten* slot, so `rip` jumps to garbage and the program typically crashes |

**What varies and what stays fixed.** Depth, frame sizes, and which call comes first can all vary. What must stay fixed is *balance* (I3): at every `ret`, `rsp` points at a return address that a matching `call` pushed. The `jmp` case violates that, which is why `call` is not interchangeable with `jmp`.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> `rsp = 0x6000` and `rbx = 0x1234`. The CPU executes `push rbx`, and then `call L`, where the instruction after the `call` is at address 0x40105A. Give `rsp`, the memory contents, and `rip` after each instruction. Then say what `rsp` and `rip` are after the matching `ret` at the end of `L`, assuming `L` has balanced everything it pushed.

> [!check]- Answer & Why
>
> - After `push rbx`: `rsp = 0x5FF8`, `[0x5FF8] = 0x1234`.
> - After `call L`: `rsp = 0x5FF0`, `[0x5FF0] = 0x40105A`, `rip = L`.
> - After `ret`: `rip = 0x40105A`, `rsp = 0x5FF8`.
>
> **Why:** `push` and `call` each subtract 8 and then store. `call` stores the address of the next instruction. `ret` pops that word into `rip` and adds 8 back, leaving `rsp` where it was before the `call`, just above the pushed `rbx`.

> [!question] 2. Discrimination  
> A teammate writes `f` like this, forgetting the `sub`:
>
> 
>
```
f:
    push rbp
    mov  rbp, rsp
    mov  QWORD PTR [rbp-8], 5
    call g
    add  rax, [rbp-8]
    mov  rsp, rbp
    pop  rbp
    ret
```
>
> `g` is the correct version from the worked example. Does the program crash, or silently misbehave? What value does `add rax, [rbp-8]` read?

> [!check]- Answer & Why  
> It **silently misbehaves**: it reads the return address `RA_f` (a large number) instead of 5, so `rax` ends up as 7 plus that address, not 12.
>
> **Why:** with no `sub`, `rsp` equals `rbp`, so `call g` pushes its return address at `rsp − 8 = rbp − 8`, exactly `f`'s local slot, overwriting the 5. `g` still returns correctly because `ret` reads that same slot, so nothing crashes. Only the final arithmetic is wrong. Two bugs of this shape (a plausible-looking result that is wrong) are harder to find than crashes.

> [!question] 3. Discrimination (the lifetime claim)  
> One teammate says "when a function returns, its locals are zeroed." Another says "the locals keep their values until the program ends." Which is right?

> [!check]- Answer & Why  
> **Neither.** The bytes are left as they were, but they belong to no one, and the next call at that depth overwrites them.
>
> **Why:** `ret` only moves `rsp`; nothing writes zeros (refuting the first claim). But the slot may be reused by any later call at the same depth, as `h` reused `g`'s slot (refuting the second). Reading a dead slot gives a value that depends on which code ran last.

> [!question] 4. Novel transfer (draw the stack at a breakpoint)  
> `main → a → b → c`. At `main`'s first instruction, `rsp = 0x9000` and `[0x9000] = R0`. Every function uses the standard prologue, `main`, `a`, and `b` use `sub rsp, 16`, and `c` uses `sub rsp, 32`. Execution stops just *after* `c`'s `sub rsp, 32`, before the next instruction.
>
> Give `rsp`, `rbp`, the address of `c`'s `[rbp-8]`, the address of the return address that `c`'s `ret` will pop, how many return addresses are on the stack (including R0), and the total number of bytes between `main`'s entry `rsp` and the current `rsp`. Draw the stack on paper first.

> [!check]- Answer & Why  
> `rsp = 0x8F78`, `rbp = 0x8F98`, `c`'s `[rbp-8]` is at **0x8F90**, and `c`'s `ret` will pop from **0x8FA0** (which is `[rbp+8]`). There are **four** return addresses: R0 at 0x9000, then 0x8FE0, 0x8FC0, and 0x8FA0. The distance is 0x9000 − 0x8F78 = 0x88 = **136 bytes**.
>
> **Why, step by step:** `main`: `push rbp` → 0x8FF8, `sub 16` → 0x8FE8, `call a` → 0x8FE0. `a`: `push rbp` → 0x8FD8, `sub 16` → 0x8FC8, `call b` → 0x8FC0. `b`: `push rbp` → 0x8FB8, `sub 16` → 0x8FA8, `call c` → 0x8FA0. `c`: `push rbp` → 0x8F98 (so `rbp = 0x8F98`), `sub 32` → 0x8F78. Check: `[rbp+8] = 0x8FA0` is the return address pushed by `call c`, matching I4.

> [!question] 5. Spiral link (ch00.it02 byte addresses and little-endian; ch01.it01 `mov` vs `lea`)  
> (a) In the worked example's step 15, `rbp = 0x7EB8` and the 8-byte slot at 0x7EB0 holds 7. Write the value of each byte at 0x7EB0 through 0x7EB7. (b) What do `mov rax, [rbp-8]` and `lea rax, [rbp-8]` put in `rax`?

> [!check]- Answer & Why  
> (a) 0x7EB0 = `07`, and 0x7EB1 through 0x7EB7 = `00`.  
> (b) `mov rax, [rbp-8]` puts **7** in `rax`; `lea rax, [rbp-8]` puts the address **0x7EB0** in `rax`.
>
> **Why:** x86-64 is little-endian, so the least significant byte of a 64-bit value sits at the lowest address. `[rbp-8]` as a memory operand means "the contents at address 0x7EB0," whereas `lea` computes the address expression without touching memory. The stack uses the same addressing and byte order as any other memory.

### Retention Anchors

**Primitives**

- `rsp` = address of the top of the stack. The stack grows toward **lower** addresses. Each slot is 8 bytes.
- `push v` = `sub rsp, 8` then store at `[rsp]`. `pop r` = load `[rsp]` then `add rsp, 8`.
- `call L` = push the next instruction's address, then `rip = L`. `ret` = pop the top word into `rip`.
- Frame layout via `rbp`: `[rbp+8]` return address, `[rbp]` saved caller `rbp`, `[rbp-8], [rbp-16], …` locals.

**Causal edges**

- Nested calls must return in reverse order → last-in-first-out in memory → a stack.
- `rsp` moves but `rbp` stays fixed → locals keep one stable offset from `rbp`.
- `sub rsp, N` moves `rsp` below the locals → later `call`s push beneath them instead of overwriting them.
- `ret` trusts the top of the stack blindly → unbalanced pushes or a `jmp` instead of `call` send `rip` to garbage.
- `ret` only raises `rsp` → dead frame bytes remain but are unowned, and the next call at that depth overwrites them.

**Refuted misconceptions**

- Locals do **not** stay valid after return: the bytes persist, the ownership does not, and reuse overwrites them.
- The stack is **not** a separate machine: it is one register and a discipline over ordinary memory.

**Boundary**

- This frame picture assumes the standard ABI, no inlining, and no frame-pointer omission. Optimized binaries keep the *ideas* (return addresses, `rsp`-relative locals) but not the exact `[rbp±N]` layout.

**Coming next:** ch01.it04 writes C from a blank file. You will use your frame-drawing skill to see where each of its locals and return addresses lands.
