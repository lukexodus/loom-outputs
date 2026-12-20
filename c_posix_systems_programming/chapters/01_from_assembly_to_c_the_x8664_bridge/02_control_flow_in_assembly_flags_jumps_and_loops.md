## Control Flow in Assembly: Flags, Jumps, and Loops

### Advance Organizer

**Goal.** By the end you can (1) read a short x86-64 loop or `if` and write the pseudo-C it came from, (2) trace it step by step, and (3) pick the right conditional jump for signed versus unsigned numbers.

**Prerequisites, refreshed.** From ch01.it01: registers such as `rax` and `rcx` hold 64-bit values, `mov` copies values, and `lea` computes an address without touching memory. From ch00.it04: the CPU runs instructions one at a time using the program counter (`rip`, which holds the address of the next instruction), and four status flags record facts about the last arithmetic result: ZF (zero), SF (sign), CF (carry), OF (overflow).

**New terms, defined as we go.**

- A **label** is a name you attach to a spot in the code (`.Lbody:`). The assembler replaces it with that instruction's address.
- A **jump** overwrites `rip`, so the next instruction fetched comes from somewhere else.
- A **conditional jump** overwrites `rip` only if the flags say so. Otherwise execution continues with the next instruction.

**When this applies.** Any time code has to make a decision or repeat. Hardware has no `if` and no `while`, only compare-then-jump.

**Note on "pseudo-C."** C's exact type names are introduced in a later unit. Here, variables in pseudo-C are just 64-bit whole numbers held in registers, and you write them without declarations.

---

> [!question] Entry Prediction  
> Look at these two lines:
>
> 
>
```
cmp rcx, 3
jle .Lbody
```
>
> Suppose someone says "`cmp` compares `rcx` with 3 and stores true or false in a register, then `jle` reads that register." **Predict:** after `cmp` runs, which register (if any) has changed? And how does `jle` find out the answer?

> [!check]- Answer & Why  
> No register changes. `rcx` still holds what it held before, and nothing holds a true/false value. `cmp rcx, 3` computes $rcx - 3$, **throws the numeric result away**, and keeps only its side effect: it sets the status flags (ZF, SF, CF, OF). `jle` then reads those flags directly. The flags are the only channel between the two instructions. This is why the "boolean in a register" picture fails: there is no register to inspect, and in a debugger you will find the answer in `eflags`.

---

### Conceptual Why + Worked Example

#### Why compare-then-jump works

Normally `rip` advances to the next instruction, so code runs top to bottom. A loop needs `rip` to go *backward* when more work remains, and an `if` needs it to hop *forward* when a condition fails. The decision must depend on data, so the CPU splits the job into two instructions with a shared scratchpad, the flags:

1. **A setter** does arithmetic or comparison and updates the flags.
2. **A consumer** (a conditional jump) reads the flags and either overwrites `rip` or does nothing.

#### The setters

| Instruction | What it computes | Result stored? | Flags it sets |
| --- | --- | --- | --- |
| `cmp a, b` | $a - b$ | No, discarded | ZF, SF, CF, OF |
| `test a, b` | `a AND b` (bit by bit) | No, discarded | ZF, SF set from the result; CF and OF cleared |
| `sub a, b` | $a - b$ | Yes, into `a` | same as `cmp` |
| `add a, b` | $a + b$ | Yes, into `a` | ZF, SF, CF, OF |

`test rax, rax` is a common idiom. ANDing a value with itself gives the value, so ZF=1 exactly when `rax` is zero, and SF=1 exactly when `rax` is negative.

`mov` and `lea` do **not** change the flags. `add`, `sub`, `cmp`, and `test` do.

#### The consumers used in this unit

| Jump | Jumps when | Flags tested |
| --- | --- | --- |
| `jmp L` | always | none |
| `je L` / `jne L` | equal / not equal | ZF=1 / ZF=0 |
| `jl L` | $a < b$ (signed) | SF≠OF |
| `jle L` | $a \le b$ (signed) | ZF=1 or SF≠OF |
| `jg L` | $a > b$ (signed) | ZF=0 and SF=OF |
| `jge L` | $a \ge b$ (signed) | SF=OF |

Here "a" and "b" are the operands of the preceding `cmp a, b`.

> [!warning] Misconception to drop: "jumps go to source line numbers"  
> The CPU never sees your file's lines. A label is turned into an **instruction address**, and a jump loads that address into `rip`. (Machine code usually stores it as a byte distance from the end of the jump instruction, but you write labels and the assembler does the arithmetic.) Insert a blank line or a comment and the program behaves identically.

#### The recipe for lowering `while` (lowering means translating to a simpler form)

1. Pick a register for each variable and initialize it.
2. `jmp .Ltest` to start at the condition.
3. Put the loop body under `.Lbody:`.
4. Under `.Ltest:` write `cmp` plus a conditional jump back to `.Lbody` using the condition **as written** in the `while`.
5. The instruction after the jump is "loop finished", reached by falling through.

#### Worked example: three iterations

Pseudo-C:

```
total = 0
i = 1
while (i <= 3) {
    total = total + i
    i = i + 1
}
```

Mapping: `total` lives in `rax`, `i` lives in `rcx`. For readability, pretend every instruction is 4 bytes long (real ones vary from 1 to 15 bytes).

```
address   instruction
0x1000        mov rax, 0        ; total = 0
0x1004        mov rcx, 1        ; i = 1
0x1008        jmp .Ltest        ; step 2: start at the condition
0x100C  .Lbody:
              add rax, rcx      ; total = total + i
0x1010        add rcx, 1        ; i = i + 1
0x1014  .Ltest:
              cmp rcx, 3        ; compute i - 3, keep only the flags
0x1018        jle .Lbody        ; i <= 3 (signed)? then rip = 0x100C
0x101C  .Ldone:
```

The assembler resolves `.Lbody`→`0x100C`, `.Ltest`→`0x1014`, `.Ldone`→`0x101C`.

```mermaid
flowchart TD
  A["init: rax=0, rcx=1"] --> B["jmp .Ltest"]
  B --> T["cmp rcx,3 then jle .Lbody"]
  T -->|"jle taken: rip=0x100C"| C["body: add rax,rcx / add rcx,1"]
  C --> T
  T -->|"jle not taken: rip=0x101C"| D[".Ldone"]
```

**Trace.** Each row is one pass through the test. The flags come from $rcx - 3$:

| Test | `rax`, `rcx` on arrival | $rcx-3$ | ZF SF OF CF | `jle` (ZF=1 or SF≠OF)? | After body |
| --- | --- | --- | --- | --- | --- |
| 1 | 0, 1 | −2 | 0 1 0 1 | SF≠OF → **taken** | `rax`=1, `rcx`=2 |
| 2 | 1, 2 | −1 | 0 1 0 1 | SF≠OF → **taken** | `rax`=3, `rcx`=3 |
| 3 | 3, 3 | 0 | 1 0 0 0 | ZF=1 → **taken** | `rax`=6, `rcx`=4 |
| 4 | 6, 4 | 1 | 0 0 0 0 | ZF=0, SF=OF → **not taken** | falls to `.Ldone` |

The body ran three times, and the loop ends with `rax` = 6 and `rcx` = 4. Test 3 shows why `<=` includes the equal case: ZF=1 alone is enough for `jle`.

#### The same idea for `if`

An `if` jumps over its body when the condition is **false**, so the jump uses the *opposite* condition:

```
if (x > 0) { y = 1 }          ; x in rbx, y in rsi
```

```
    cmp rbx, 0
    jle .Lskip        ; condition false (x <= 0) → hop over the body
    mov rsi, 1
.Lskip:
```

With `x = 5`: $5-0 = 5$, ZF=0, SF=OF, so `jle` is not taken and `y = 1` runs. With `x = -2`: SF=1, OF=0, so `jle` is taken and the `mov` is skipped.

> [!note] Run it yourself (x86-64 CPU required)  
> Save as `loop.s`. The last three lines are fixed boilerplate that ends the program and hands `rdi` to the shell as the exit status. A later chapter explains them.
>
> 
>
```
.intel_syntax noprefix
.globl _start
_start:
    mov rax, 0
    mov rcx, 1
    jmp .Ltest
.Lbody:
    add rax, rcx
    add rcx, 1
.Ltest:
    cmp rcx, 3
    jle .Lbody
    mov rdi, rax
    mov rax, 60
    syscall
```
>
> 
>
```
gcc -nostdlib -static -o loop loop.s && ./loop; echo $?
```
>
> Expected output: `6`. To watch the flags, run `gdb ./loop`, then `starti`, then repeat `stepi` followed by `info registers rcx eflags`. After each `cmp`, `eflags` lists the set flags, for example `[ ZF ... ]` on test 3.

---

### Faded Example

Same skeleton, a countdown, with one jump condition missing:

```
total = 0
n = 4
while (n > 0) {
    total = total + n
    n = n - 1
}
```

```
    mov rax, 0          ; total
    mov rdx, 4          ; n
    jmp .Ltest
.Lbody:
    add rax, rdx
    sub rdx, 1
.Ltest:
    cmp rdx, 0
    j__ .Lbody          ; ← fill in the jump
```

> [!question] Faded Step 1  
> (a) Which conditional jump goes in the blank? (b) What are `rax` and `rdx` when the loop ends?

> [!check]- Answer & Why  
> (a) **`jg`**. In step 4 of the recipe, the jump back to `.Lbody` uses the condition as written, $n > 0$. For a signed "greater than" after `cmp rdx, 0`, the flags tested are ZF=0 and SF=OF.
>
> (b) Body passes: `rdx`=4 adds 4 (total 4), then 3 (total 7), then 2 (total 9), then 1 (total 10). After the last `sub`, `rdx`=0, so `cmp rdx, 0` gives 0 and sets ZF=1. `jg` requires ZF=0, so it is not taken. The loop ends with `rax` = 10 and `rdx` = 0.

> [!question] Faded Step 2  
> Fill in the blank for this `if`, where `y` lives in `rsi` and `x` in `rbx`:
>
> 
>
```
if (x == 0) { y = 7 }
```
>
> 
>
```
    cmp rbx, 0
    j__ .Lskip
    mov rsi, 7
.Lskip:
```

> [!check]- Answer & Why  
> **`jne`**. An `if` hops over its body when the condition is false, so the jump uses the opposite condition. The opposite of "equal" is "not equal" (ZF=0). If `rbx` is 0, then $0-0=0$ sets ZF=1, `jne` is not taken, and `mov rsi, 7` runs. Using `je` here would skip the body exactly when it should run.

---

### Boundary Conditions & Failure Modes

#### 1. Signed and unsigned jumps read different flags

The CPU does not know whether your bits mean a signed or an unsigned number. Only the jump you choose says so. After `cmp a, b`:

| Meaning | Signed jump | Flags tested | Unsigned jump | Flags tested |
| --- | --- | --- | --- | --- |
| $a < b$ | `jl` | SF≠OF | `jb` ("below") | CF=1 |
| $a \le b$ | `jle` | ZF=1 or SF≠OF | `jbe` | CF=1 or ZF=1 |
| $a > b$ | `jg` | ZF=0 and SF=OF | `ja` ("above") | CF=0 and ZF=0 |
| $a \ge b$ | `jge` | SF=OF | `jae` | CF=0 |

`je` and `jne` (ZF) are the same for both. CF acts as a "borrow" flag in subtraction: CF=1 means that, read as unsigned numbers, $a < b$.

**Same bits, different answers.** Let `rax` = `0xFFFFFFFFFFFFFFFF` (−1 signed, a huge number unsigned) and `rcx` = 1. Then `cmp rax, rcx` gives `0xFFFFFFFFFFFFFFFE`, with SF=1, OF=0, ZF=0, CF=0.

- `jl`: SF≠OF → **taken** ("−1 < 1").
- `jb`: needs CF=1 → **not taken**. `ja`: CF=0 and ZF=0 → **taken** ("huge > 1").

**Why `jl` needs OF.** Let `rax` = `0x8000000000000000` (the most negative signed value) and `rcx` = 1. The subtraction wraps to `0x7FFFFFFFFFFFFFFF`, which looks non-negative (SF=0), but OF=1. `jl` checks SF≠OF, so it is correctly taken. Testing SF alone would give the wrong answer.

#### 2. Something between setter and consumer changes the flags

```
cmp rcx, 3
add rax, rcx      ; add overwrites ZF, SF, CF, OF!
jle .Lbody        ; now tests the flags from the add, not from the cmp
```

Only flag-neutral instructions (`mov`, `lea`) are safe in between. This is the real reason the flags-as-scratchpad model feels fragile: the answer lives only until the next flag-writing instruction.

#### 3. Loops that never end

If nothing in the body changes the register that `cmp` reads, every pass produces the same flags and the jump is taken forever. Always ask: *which instruction moves the loop toward its exit?*

#### 4. Where this model stops

The skeleton above (body first, test at the bottom) is the shape to expect, but real compilers may rearrange loops, merge conditions, or avoid jumps entirely when optimizing. The invariant that survives every rearrangement is a flag-setting instruction feeding a flag-reading instruction. Compound conditions (`a && b`) need more than one jump.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Here is an unseen loop. Without looking back, (1) write the pseudo-C it implements, and (2) trace it to find the final `rax` and `rdx` and how many times the body ran.
>
> 
>
```
    mov rax, 0
    mov rdx, 10
.Ltop:
    cmp rdx, 4
    jl  .Lend
    add rax, rdx
    sub rdx, 3
    jmp .Ltop
.Lend:
```

> [!check]- Answer & Why  
> **Pseudo-C.** This loop has its test at the top and exits when the condition is false, so the exit jump `jl` is the *opposite* of the loop condition:
>
> 
>
```
total = 0
n = 10
while (n >= 4) {
    total = total + n
    n = n - 3
}
```
>
> **Trace.**
>
> - `rdx`=10: $10-4=6$, SF=0, OF=0, so `jl` (SF≠OF) is not taken. Body: `rax`=10, `rdx`=7.
> - `rdx`=7: $7-4=3$, `jl` not taken. Body: `rax`=17, `rdx`=4.
> - `rdx`=4: $4-4=0$, ZF=1, SF=0=OF, so `jl` is not taken (equal is not "less"). Body: `rax`=21, `rdx`=1.
> - `rdx`=1: $1-4=-3$, SF=1, OF=0, so `jl` **is taken** and the code lands on `.Lend`.
>
> Final: `rax` = **21**, `rdx` = **1**, body ran **3** times. The common slip is treating the `jl` as the loop condition. It is the exit condition, so the loop continues while $n \ge 4$.

> [!question] Transfer Case  
> After `cmp rax, rbx`, with `rax` = `0xFFFFFFFFFFFFFFFE` (−2 as a signed number) and `rbx` = 3, which of `jl`, `jb`, `ja` are taken? Work out SF, OF, ZF, and CF first.

> [!check]- Answer & Why  
> $rax - rbx = 0xFFFFFFFFFFFFFFFE - 3 = 0xFFFFFFFFFFFFFFFB$ (−5 signed). That is negative, so SF=1. There is no signed overflow, so OF=0. It is nonzero, so ZF=0. Read as unsigned, `0xFFFF…FE` is far larger than 3, so no borrow occurs and CF=0.
>
> - `jl` (SF≠OF): 1≠0 → **taken** (−2 < 3 signed).
> - `jb` (CF=1): CF=0 → **not taken**.
> - `ja` (CF=0 and ZF=0): both hold → **taken** (huge > 3 unsigned).
>
> The `cmp` is identical either way. Choosing `jl` or `ja` is how the program declares what the bits mean.

---

### Retention Anchors

**Decision triggers**

- See `cmp` or `test`? The very next flag-reading instruction (`jcc`) is the consumer. Look there to learn what was being asked.
- Choosing a jump: signed numbers use `jl`/`jle`/`jg`/`jge`, unsigned numbers use `jb`/`jbe`/`ja`/`jae`, and equality uses `je`/`jne` for both.
- Lowering `while`: put the test at the bottom, with a conditional jump back to the body using the condition **as written**.
- Lowering `if`: jump **over** the body using the **opposite** condition.

**Invariants**

- `cmp a, b` computes $a-b$, discards it, and keeps only the flags. No register records "true" or "false."
- Labels become instruction addresses, and a jump writes that address into `rip`. Source lines play no role.
- Between a flag setter and its consumer, only `mov` and `lea` are safe.

**Common error traps**

- Expecting a result in a register after `cmp`.
- Using `jb`/`ja` on signed data, or `jl`/`jg` on unsigned data.
- Reading an exit jump as the loop condition (it is the negation).
- Forgetting the instruction that moves the counter toward the exit.

**Looking ahead.** So far, every loop lived entirely in registers and jumped within one block of code. The next unit looks at how code can jump to a reusable block and return, which needs a new region of memory, the call stack.
