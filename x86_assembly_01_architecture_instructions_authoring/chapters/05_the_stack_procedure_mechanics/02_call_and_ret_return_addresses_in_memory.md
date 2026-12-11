## CALL and RET: Return Addresses in Memory

### Advance Organizer

**Goal.** Trace what `CALL` and `RET` do to the instruction pointer (EIP on x86-32, RIP on x86-64) and to the stack. Then predict where a `RET` lands when the stack was changed behind its back.

**You already have:**

- `PUSH` lowers the stack pointer (ESP/RSP) and then stores. `POP` loads and then raises it.
- `JMP` overwrites EIP/RIP.
- The stack is ordinary memory, and old values linger below the pointer.

**When this applies.** Whenever code jumps to a labeled block of instructions and later needs to come back. We call such a block a **routine**. The address the routine must go back to is the **return address**: the address of the instruction right after the `CALL`.

**Scope.** `CALL` and `RET` only. How routines pass data, share registers, or lay out private workspace on the stack comes in later units. Here every routine is tiny and touches only the registers we name.

---

> [!question] Entry Prediction  
> A routine can be reached from many places, yet `RET` takes no operand saying where to go.
>
> Suppose `CALL double_it` were just `JMP double_it` under another name. Where would the CPU have to keep the "go back here" address, and which two instructions you already know could store and fetch it?
>
> > [!check]- Answer & Why  
> > A plain `JMP` leaves no record of where it came from, so a routine entered that way could never return. The address has to be saved somewhere before the jump and fetched afterwards. You already own those operations: `PUSH` stores a value at the top of the stack, and `POP` fetches it.
> >
> > That is exactly what the hardware does. `CALL` does a push of the return address and a jump in one step. `RET` does a pop, with EIP/RIP as the destination. Nothing else is involved.

---

### Conceptual Why + Worked Example

#### The two rules

| Instruction | What it does, in order |
| --- | --- |
| `call target` | 1. Compute the address of the next instruction. 2. `ESP ← ESP − 4` (x86-64: `RSP ← RSP − 8`) and store that address at the new top of stack. 3. Set EIP/RIP to `target`. |
| `ret` | 1. Load the value at `[ESP]` (x86-64: `[RSP]`) into EIP/RIP. 2. `ESP ← ESP + 4` (x86-64: `RSP ← RSP + 8`). |

Neither instruction changes any flag.

`RET` never looks at a "caller". It reads whatever value the stack pointer currently points at and treats it as an address. The return address is not stored anywhere special. It is a normal number in normal stack memory.

#### Worked example (x86-32)

Save as `call32.asm`:

```nasm
global _start

section .text
_start:
    mov eax, 5            ; EAX = 5, the input for the routine
    call double_it        ; push address of the next line, jump to double_it
    mov ebx, eax          ; runs after RET: exit status = result
    mov eax, 1            ; syscall number 1 = exit (int 0x80)
    int 0x80

double_it:
    add eax, eax          ; EAX = EAX + EAX
    ret                   ; pop the saved address into EIP
```

Build and run (commands only; run them yourself):

```bash
nasm -f elf32 call32.asm -o call32.o
ld -m elf_i386 call32.o -o call32
./call32 ; echo $?
objdump -d -M intel call32
```

**Assigning addresses by hand.** The numbers below are *illustrative*: check the real ones with `objdump -f call32` and `objdump -d -M intel call32`. The relationships between them will match.

| Address | Bytes | Instruction | Size |
| --- | --- | --- | --- |
| `0x08049000` | `B8 05 00 00 00` | `mov eax, 5` | 5 |
| `0x08049005` | `E8 09 00 00 00` | `call double_it` | 5 |
| `0x0804900A` | `89 C3` | `mov ebx, eax` | 2 |
| `0x0804900C` | `B8 01 00 00 00` | `mov eax, 1` | 5 |
| `0x08049011` | `CD 80` | `int 0x80` | 2 |
| `0x08049013` | `01 C0` | `add eax, eax` | 2 |
| `0x08049015` | `C3` | `ret` | 1 |

**Why `E8 09 00 00 00`?** A direct `call` stores a displacement measured from the *next* instruction, as direct jumps did in the `JMP` unit. The next instruction is at `0x0804900A`, and `0x08049013 − 0x0804900A = 9`. The CPU computes `0x0804900A + 9 = 0x08049013`. The same `0x0804900A` is what gets pushed.

**State trace.** Let $S$ = ESP before the call. Assume $S$ = `0xFFFFD010` (illustrative).

| Step | Just executed | EIP after | ESP after | `[ESP]` after | EAX |
| --- | --- | --- | --- | --- | --- |
| 0 | (start) | `08049000` | $S$ | not ours | ? |
| 1 | `mov eax, 5` | `08049005` | $S$ | not ours | 5 |
| 2 | `call double_it` | `08049013` | $S-4$ = `FFFFD00C` | `0804900A` | 5 |
| 3 | `add eax, eax` | `08049015` | `FFFFD00C` | `0804900A` | 10 |
| 4 | `ret` | `0804900A` | $S$ = `FFFFD010` | not ours | 10 |
| 5 | `mov ebx, eax` | `0804900C` | $S$ | not ours | 10 |

**Rationale for step 2.** The slot is 4 bytes wide on x86-32, so ESP drops by 4. The return address `0x0804900A` is written little-endian into `0xFFFFD00C`…`0xFFFFD00F` as bytes `0A 90 04 08`.

**Rationale for step 4.** `RET` reads those four bytes back as `0x0804900A` and raises ESP by 4, back to $S$. The four bytes are not erased. They linger below ESP, as in the `PUSH`/`POP` unit.

The program exits with status 10.

#### Look at the slot yourself in GDB

```text
gdb -q ./call32
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) break *double_it
(gdb) continue
(gdb) x/wx $esp
(gdb) x/i $pc
(gdb) info registers eip esp
(gdb) stepi
(gdb) stepi
(gdb) info registers eip esp
(gdb) x/wx $esp-4
```

**Predict first.** At the breakpoint, `x/wx $esp` should show the address of the `mov ebx, eax` line. After `add` and `ret`, EIP should equal that value and ESP should be 4 higher. The last command should still show the old return address in memory. Compare what GDB prints against your table.

#### The same program, two ways of seeing it

```mermaid
flowchart LR
  A["Before CALL<br/>ESP = S<br/>EIP = call line"] -->|"CALL: ESP = S-4<br/>store return address<br/>EIP = double_it"| B["Inside routine<br/>ESP = S-4<br/>[S-4] = return address"]
  B -->|"RET: EIP = [ESP]<br/>ESP = S"| C["Back in caller<br/>ESP = S<br/>EIP = return address"]
```

There is one stack, which is plain data memory. The diagram has no second structure. This refutes the misconception that a **separate hidden call stack** tracks returns.

> [!question] Misconception check  
> The `CALL`/`RET` pair can be written by hand in x86-32. Predict what this does:
>
> 
>
```nasm
    push after_it
    jmp  double_it
after_it:
    mov ebx, eax
```
>
> Assume `double_it` ends with `ret`. How does this differ from `call double_it`?
>
> > [!check]- Answer & Why  
> > It behaves the same on the stack and in EIP. `push after_it` stores the address of `mov ebx, eax` at `[ESP−4]` and lowers ESP by 4. `jmp` sets EIP to `double_it`. When `ret` runs, it pops that address, so execution resumes at `after_it`.
> >
> > The only differences are encoding size and that `CALL` is a single instruction. This works because the return address is an ordinary value in ordinary memory. (In x86-64 you would write `lea` plus `push` instead, because `push` takes an imm32 and a 64-bit address needs care. Real programs always just use `call`.)

---

### x86-32 vs x86-64, AT&T, and Windows

| Item | x86-32 | x86-64 (Linux) | Windows x64 |
| --- | --- | --- | --- |
| Return-address slot | 4 bytes | 8 bytes | 8 bytes |
| `CALL` stack change | `ESP − 4` | `RSP − 8` | `RSP − 8` |
| View the slot in GDB | `x/wx $esp` | `x/gx $rsp` | n/a (this course runs on Linux) |
| Example: next instr. at 0x401007 | bytes `07 10 40 00` | bytes `07 10 40 00 00 00 00 00` | same layout as Linux x64 |
| Flags changed | none | none | none |

`CALL`/`RET` mechanics are identical on Windows x64. The extra stack rules Windows adds around calls belong to the later ABI units.

**AT&T (GAS) lens.** `call double_it` and `ret` read the same. Some `objdump` versions print `calll`/`retl` (x86-32) or `callq`/`retq` (x86-64), where the suffix only records the operand size. Indirect calls use `*`: Intel `call eax` becomes AT&T `call *%eax`, and `call rax` becomes `call *%rax`. An indirect call pushes the same next-instruction address.

---

### Faded Example

x86-64 nested routines. Same rules, 8-byte slots, and one routine calling another. Let $S$ = RSP just before the first `call`.

```nasm
global _start
section .text
_start:                   ; 0x401000
    xor edi, edi          ; 0x401000  (2 bytes)  EDI = 0
    call outer            ; 0x401002  (5 bytes)
    mov eax, 60           ; 0x401007  syscall 60 = exit
    syscall               ; 0x40100C
outer:                    ; 0x40100E
    inc edi               ; 0x40100E  (2 bytes)
    call inner            ; 0x401010  (5 bytes)
    inc edi               ; 0x401015  (2 bytes)
    ret                   ; 0x401017
inner:                    ; 0x401018
    inc edi               ; 0x401018  (2 bytes)
    ret                   ; 0x40101A
```

Build: `nasm -f elf64 call64.asm -o call64.o && ld call64.o -o call64`

Fill in the blanks. Rows 1 and 2 are given as a model.

| # | Just executed | RIP after | RSP after | Stack slots (low → high) | EDI |
| --- | --- | --- | --- | --- | --- |
| 1 | `xor edi, edi` | `0x401002` | $S$ | none ours | 0 |
| 2 | `call outer` | `0x40100E` | $S-8$ | `[S-8] = 0x401007` | 0 |
| 3 | `inc edi` (in outer) | **(a)** | **(b)** | **(c)** | **(d)** |
| 4 | `call inner` | **(e)** | **(f)** | **(g)** | 1 |
| 5 | `inc edi` (in inner) | `0x40101A` | $S-16$ | same | **(h)** |
| 6 | `ret` (inner) | **(i)** | **(j)** | **(k)** | 2 |
| 7 | `inc edi` (in outer) | `0x401017` | $S-8$ | `[S-8] = 0x401007` | **(l)** |
| 8 | `ret` (outer) | **(m)** | **(n)** | **(o)** | 3 |

What exit status does `echo $?` print after you run it?

> [!question] Faded steps  
> Complete the table and state the exit status. Then list the GDB commands you would use to check row 4.
>
> > [!check]- Answer & Why
> >
> > - **(a)** `0x401010`: the next instruction after `inc edi` (2 bytes) in `outer`.
> > - **(b)** $S-8$: `inc` does not touch RSP.
> > - **(c)** `[S-8] = 0x401007`: unchanged.
> > - **(d)** 1.
> > - **(e)** `0x401018`: the address of `inner`.
> > - **(f)** $S-16$: a second 8-byte slot is pushed.
> > - **(g)** `[S-16] = 0x401015` (lowest, the top of the stack) and `[S-8] = 0x401007` (still there beneath it).
> > - **(h)** 2.
> > - **(i)** `0x401015`: `ret` pops the top slot into RIP.
> > - **(j)** $S-8$.
> > - **(k)** `[S-8] = 0x401007`. The slot at $S-16$ still holds `0x401015` in memory but is now below RSP.
> > - **(l)** 3.
> > - **(m)** `0x401007`.
> > - **(n)** $S$.
> > - **(o)** none ours.
> >
> > Exit status: **3**. `CALL`s and `RET`s pair up like nested parentheses: each `ret` consumes the *most recent* unconsumed return address, so the innermost call returns first.
> >
> > To check row 4 in GDB: `starti`, `break *inner`, `continue`, `x/2gx $rsp` to see both slots (`0x401015`, then `0x401007`), and `x/i $pc` to confirm you are at `inner`.

---

### Boundary Conditions & Failure Modes

**The core failure: unbalanced stack.** `RET` trusts `[ESP]` blindly. If the routine leaves ESP at a different place than it found it, `RET` pops the wrong value.

**Case 1: a `push` with no matching `pop` (x86-32).** Change `double_it`:

```nasm
double_it:
    push eax              ; extra push: nothing pops it
    add eax, eax
    ret
```

| Step | Executed | EIP after | ESP after | `[ESP]` | EAX |
| --- | --- | --- | --- | --- | --- |
| 2 | `call double_it` | `08049013` | $S-4$ | `0804900A` | 5 |
| 3 | `push eax` | `08049014` | $S-8$ | `00000005` | 5 |
| 4 | `add eax, eax` | `08049016` | $S-8$ | `00000005` | 10 |
| 5 | `ret` | **`00000005`** | $S-4$ | `0804900A` | 10 |

`RET` loads `5` into EIP. The CPU then tries to fetch an instruction at address `0x00000005`. That page is not mapped for execution, so the program crashes with a segmentation fault. The real return address is still in memory one slot higher, but nothing ever uses it.

Predict, then check: after the `ret` in GDB, `info registers eip` should show `0x5`. Compare against what GDB actually prints.

**Case 2: RET lands somewhere that is not the caller.** This refutes the second misconception: "RET always returns to the caller". `RET` does not know about callers. Wherever ESP points when `ret` runs, that value becomes EIP. If a routine pops once too often, `ret` reads whatever lies *above* the return-address slot, which is data that belonged to something else. Both cases are the stack's job, not the CPU's.

**Case 3: overwriting the slot on purpose (lab only).** Because the return address is ordinary memory, `mov dword [esp], some_label` inside a routine makes its `ret` jump to `some_label`. Try this only in your local lab VM on your own synthetic programs. It shows why stack contents matter when you read unfamiliar code: the slot is data, and instructions can change it.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (x86-64)  
> Trace this program. Let $S$ = RSP before `call outer`. Give RIP and RSP after each `ret`, and predict the exit status.
>
> 
>
```nasm
global _start
section .text
_start:
    mov edi, 7            ; 0x401000  (5 bytes)
    call outer            ; 0x401005  (5 bytes)
    mov eax, 60           ; 0x40100A
    syscall               ; 0x40100F
outer:
    call inner            ; 0x401011  (5 bytes)
    ret                   ; 0x401016
inner:
    pop rax               ; 0x401017  (1 byte)
    inc edi               ; 0x401018  (2 bytes)
    ret                   ; 0x40101A
```
>
> > [!check]- Answer & Why
> >
> > - `call outer`: RSP = $S-8$, `[S-8] = 0x40100A`.
> > - `call inner`: RSP = $S-16$, `[S-16] = 0x401016`.
> > - `pop rax`: RAX = `0x401016` (the return address meant for `outer`), RSP = $S-8$.
> > - `inc edi`: EDI = 8.
> > - `ret` in `inner`: RIP = `[S-8]` = `0x40100A`, RSP = $S$.
> >
> > The stray `pop` consumed `inner`'s own return address. Now `inner`'s `ret` found `outer`'s return address on top, so it returned **directly to `_start`**, skipping `outer`'s `ret` at `0x401016`.
> >
> > The program does not crash: it reaches `mov eax, 60` and `syscall`, exiting with status **8**. A wrong return can look healthy, so always trace the stack. (There is no separate return-address storage that would have flagged the problem; only the single data stack exists.)

> [!question] Transfer  
> At the very first instruction of `double_it` in the x86-32 worked example, what does `mov edx, [esp]` load into EDX? Write the AT&T form. What is the x86-64 equivalent, and what GDB command would show the same slot?
>
> > [!check]- Answer & Why  
> > It loads `0x0804900A`, the return address, because ESP points at the slot `CALL` just filled. The AT&T form is `movl (%esp), %edx`.
> >
> > On x86-64 the same idea is `mov rdx, [rsp]` (AT&T `movq (%rsp), %rdx`), loading an 8-byte address, and the GDB command is `x/gx $rsp`.
> >
> > An ordinary `MOV` can read the return address because it is just a value in stack memory. This is the transfer of the unit's central idea: `CALL` and `RET` are `PUSH` and `POP` with a jump attached.

---

### Retention Anchors

**Decision triggers**

- See `call`? Write down the next instruction's address, then lower ESP/RSP by 4/8 and store that address there.
- See `ret`? Read `[ESP]`/`[RSP]` into EIP/RIP, then raise the pointer by 4/8.
- A routine contains `push`/`pop`? Count them. Before its `ret`, the pointer must be back where the `call` left it.

**Invariants**

- There is only one stack. It holds return addresses and data in the same memory.
- `RET` trusts the pointer, not the caller.
- `CALL` and `RET` do not change flags.
- Slot width: 4 bytes on x86-32, 8 bytes on x86-64.
- Nested calls return innermost-first, like nested parentheses.

**Error traps**

- Treating `CALL` as a plain `JMP` (nothing to return to).
- Assuming a hidden stack protects return addresses.
- Assuming a crash always follows a bad `RET`: a wrong-but-valid address (like `0x40100A` in the exit check) runs on silently.
- Forgetting that stale bytes below the pointer still hold old return addresses.
- Mixing slot sizes: `x/wx $esp` for x86-32, `x/gx $rsp` for x86-64.
