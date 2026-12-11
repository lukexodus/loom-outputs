## Clobbered Registers and Preservation Contracts

### Advance Organizer

**Where this fits.** Chapter 5 is about how routines are entered, run, and left. From ch05.it03 you know a *frame*: the stack region a routine builds with `push ebp; mov ebp, esp; sub esp, N`. Locals sit at negative offsets from EBP, and `leave; ret` tears the frame down. From ch04.it04 you know that loops lower to compare-and-jump shapes, with a counter in a register and a `dec` / `jnz` pair at the bottom.

**The problem.** Those two ideas collide. A loop keeps its counter and running total in registers. If the loop body contains a `CALL`, the called routine runs on the *same* registers.

**Vocabulary used in this unit:**

- **Caller:** the routine that executes the `CALL`.
- **Callee:** the routine the `CALL` enters.
- **Live register:** a register holding a value that will still be needed later.
- **Clobber:** to overwrite a register that someone else still needed. You have already met one real case: `syscall` clobbers RCX and R11.
- **Contract:** a written-down agreement saying which registers a routine may change and which it must hand back unchanged.

**Goal.** Find a clobber bug in a two-routine trace, repair it by choosing who saves what, and draw the resulting stack. Published, named conventions come in later units. Here you learn to read and honor *any* such contract.

### Entry Prediction

> [!question] Entry Prediction  
> The program below *intends* to exit with status $(3+10)+(2+10)+(1+10) = 36$. The caller keeps its running total in EBX and its loop counter in ECX.
>
> 
>
```nasm
; clobber32.asm -- BUGGY on purpose
; contract (in comments only): add_ten delivers its result in EAX.
global _start
section .text
_start:
    xor  ebx, ebx          ; running total = 0
    mov  ecx, 3            ; loop counter
.next:
    mov  eax, ecx          ; value to adjust
    call add_ten           ; EAX = EAX + 10
    add  ebx, eax          ; total += EAX
    dec  ecx
    jnz  .next
    mov  eax, 1            ; sys_exit (int 0x80)
    int  0x80              ; exit status = EBX

add_ten:
    mov  ebx, 10           ; a handy constant
    add  eax, ebx
    ret
```
>
> Commit to a number first: what does `echo $?` print after this program runs? Write down your reason too.

> [!check]- Answer & Why  
> It exits with **21**, not 36. `add_ten` writes its constant into EBX, the same register the caller uses for its total. `CALL` never protects registers, so every call erases the total. After the last call only that pass's contribution survives: $10 + 11 = 21$. If you predicted 36, you assumed the caller's EBX was safe. If you predicted something else, trace it again in the next section.

### Intuition to Formalism (Concreteness Fading)

**Concrete.** Picture a desk with eight labeled trays: EAX, EBX, ECX, EDX, ESI, EDI, EBP, ESP. You keep your running total in tray EBX and step away so a colleague can run an errand. The colleague needs somewhere to put the number 10, sees tray EBX, and writes over your total. Nothing stopped them. There is exactly one tray per name, and the colleague uses the same desk you do.

**Representational.** Here is the hand trace of `clobber32`. Values are in decimal and `?` means not yet set. Bold marks the clobber.

| Step | Executed | EAX | EBX | ECX | What happened |
| --- | --- | --- | --- | --- | --- |
| 1 | `xor ebx, ebx` | ? | 0 | ? | total starts at 0 |
| 2 | `mov ecx, 3` | ? | 0 | 3 | counter set |
| 3 | `mov eax, ecx` | 3 | 0 | 3 | value staged |
| 4 | `call add_ten` | 3 | 0 | 3 | only a return address is pushed; no register moves |
| 5 | `mov ebx, 10` | 3 | **10** | 3 | caller's total overwritten |
| 6 | `add eax, ebx` | 13 | 10 | 3 | callee computes its result |
| 7 | `ret` | 13 | 10 | 3 | back in the caller |
| 8 | `add ebx, eax` | 13 | **23** | 3 | caller expected $0+13=13$ |
| 9 | `dec ecx` | 13 | 23 | 2 | first pass done |
| 10 | pass 2: `mov eax,ecx`, `call`, `mov ebx,10` | 2 | **10** | 2 | total 23 destroyed |
| 11 | `add eax,ebx`, `ret`, `add ebx,eax`, `dec ecx` | 12 | 22 | 1 | expected 25 |
| 12 | pass 3: same four steps with EAX = 1 | 11 | 21 | 0 | `dec` sets ZF, so `jnz` falls through |

ECX survives because `add_ten` never writes it. The bug is specific to the register the callee happens to use.

**Abstract invariant.** For every register R that is live across a `CALL`, exactly one party saves it, and the contract says which:

- **Callee-saved:** the contract says the callee must return R unchanged. If the callee writes R, it saves R at entry and restores it just before `RET`.
- **Caller-saved:** the contract says the callee may change R. If the caller needs R after the call, the caller saves it before the `CALL` and restores it after.
- **Result register:** the one register the contract says is *meant* to change (here EAX) is exempt.

Zero parties saving is the bug. Both saving is harmless but wasteful.

```mermaid
flowchart TD
  A["Caller holds a live value in register R across a CALL"] --> B{"Does the contract let the callee change R?"}
  B -- "yes: R is caller-saved" --> C["Caller: push R before CALL, pop R after CALL"]
  B -- "no: R is callee-saved" --> D["Caller: nothing to do, R comes back unchanged"]
  D --> E{"Does the callee itself write R?"}
  E -- "yes" --> F["Callee: push R at entry, pop R just before RET"]
  E -- "no" --> G["Callee: nothing to do"]
```

**Worked Example: repair with a callee-saved contract.**

1. **Name the live value.** EBX holds the total across the `CALL`, so it must survive.
2. **Name what the callee writes.** `add_ten` writes EAX (its result, which is allowed) and EBX (not allowed).
3. **Choose who pays.** Write the contract in a comment first: *"add_ten may change EAX only; every other register must look unchanged on return."* EBX is now callee-saved, so the callee pays.
4. **Bracket the use.** Push EBX before the first write and pop it before `RET`.

```nasm
; contract: add_ten may change EAX only; all other registers unchanged on return
add_ten:
    push ebx               ; save the caller's EBX
    mov  ebx, 10
    add  eax, ebx
    pop  ebx               ; give it back
    ret
```

5. **Draw the stack.** This is pass 2, when the caller's EBX is 13. The addresses are illustrative; read the real ones with `p/x $esp` in GDB.

| After executing | ESP | EAX | EBX | Memory written |
| --- | --- | --- | --- | --- |
| (before call) | 0xffffd010 | 2 | 13 |  |
| `call add_ten` | 0xffffd00c | 2 | 13 | [0xffffd00c] = return address |
| `push ebx` | 0xffffd008 | 2 | 13 | [0xffffd008] = 13 |
| `mov ebx, 10` | 0xffffd008 | 2 | 10 |  |
| `add eax, ebx` | 0xffffd008 | 12 | 10 |  |
| `pop ebx` | 0xffffd00c | 12 | 13 | slot at 0xffffd008 still holds 13, now below ESP |
| `ret` | 0xffffd010 | 12 | 13 |  |

6. **Predict.** Each pass now adds to an intact total: 13, then 25, then 36. Assemble and compare:

```bash
nasm -f elf32 clobber32_fixed.asm -o clobber32_fixed.o
ld -m elf_i386 clobber32_fixed.o -o clobber32_fixed
./clobber32_fixed; echo $?
```

**Faded Example: repair with a caller-saved contract.** The contract is now *"add_ten may change EAX and EBX; the caller protects anything else it needs."* The original, unsaved `add_ten` body is legal again. The caller must change.

> [!question] Faded Step 1  
> Fill in blanks (A) and (B) in the caller. Then say why ECX needs no protection.
>
> 
>
```nasm
.next:
    mov  eax, ecx
    ______            ; (A)
    call add_ten
    ______            ; (B)
    add  ebx, eax
    dec  ecx
    jnz  .next
```

> [!check]- Answer & Why  
> (A) is `push ebx` and (B) is `pop ebx`. The callee may destroy EBX, and the caller needs its total after the call, so the caller saves it before the `CALL` and restores it after. The pop must come *after* the call, or it would restore before the damage happens. ECX needs no protection because the callee never writes it. The caller saves only what is live *and* at risk.

> [!question] Faded Step 2  
> In pass 2 the caller's EBX is 13 and ESP is 0xffffd010 before the `push`. Give ESP and the memory contents after `push ebx`, and again after `call add_ten`. How does the slot order differ from the Worked Example?

> [!check]- Answer & Why  
> After `push ebx`, ESP = 0xffffd00c and [0xffffd00c] = 13. After `call`, ESP = 0xffffd008 and [0xffffd008] = the return address (the address of `pop ebx`). The order is reversed: the saved value sits *above* the return address, because the caller pushed before the `CALL` wrote its slot. When the callee does the saving, the return address sits above the saved value. After `ret`, ESP = 0xffffd00c, and `pop ebx` then reloads 13 and brings ESP back to 0xffffd010.

### First-Principles Mechanism & Misconceptions

**Why clobbering happens.** `CALL` does exactly two things: it pushes the address of the next instruction and loads EIP with the target. `RET` pops that address into EIP. No instruction in that pair saves, switches, or hides a register. The CPU has one register file, and the callee's instructions act on it directly. Any privacy a routine's registers seem to have is a *promise* kept by `push` and `pop` instructions someone wrote.

**Boundary conditions:**

- **Width does not matter.** In x86-32, `mov bl, 1` changes only the low byte of EBX (it merges), but the caller's value is still destroyed. In x86-64, `mov ebx, 10` writes the whole of RBX, because every 32-bit write zeroes bits 63:32. Writing "just EBX" clobbers all 64 bits.
- **Flags are state too.** A callee's arithmetic rewrites EFLAGS. Never place a `CALL` between a flag-setting instruction and its `Jcc`.
- **The contract must name the result register.** Otherwise "preserve everything" would forbid returning an answer.

#### Misconception 1: "A routine's registers are private, so a CALL cannot disturb the caller's values."

> [!question] Predict  
> With `clobber32` built, a breakpoint at the first instruction of `add_ten` shows EBX = 0 on the first entry. Run one `stepi`. What is EBX now, and what does that say about private registers? Then predict EBX at the second entry.
>
> 
>
```bash
gdb -q ./clobber32
(gdb) set disassembly-flavor intel
(gdb) break *add_ten
(gdb) run
(gdb) p $ebx
(gdb) stepi
(gdb) p $ebx
(gdb) x/wx $esp
(gdb) continue
(gdb) p $ebx
```

> [!check]- Answer & Why (Refute and Repair)  
> My hand trace predicts 0, then 10, then 23 at the second entry. Compare with your own GDB output. `x/wx $esp` should show the return address, the one thing `CALL` saved. **Refute:** the value 0 was the caller's total, and one `mov` replaced it, with no hardware mechanism intervening. **Repair:** replace "private" with "protected by agreement". Registers are shared, and the contract plus `push`/`pop` is what protects them.

#### Misconception 2: "Saved registers can be restored in any order."

> [!question] Predict  
> Under the contract "may change EAX only", a callee saves two registers and restores them in the *same* order it saved them. The caller holds EBX = 11 and ESI = 22.
>
> 
>
```nasm
add_two:
    push ebx
    push esi
    ; ... body uses EBX and ESI ...
    pop  ebx            ; restore, same order as saved
    pop  esi
    ret
```
>
> What are EBX and ESI after the return? Does `ret` still work?

> [!check]- Answer & Why (Refute and Repair)  
> Let E be ESP at entry, so [E] holds the return address. `push ebx` puts 11 at [E-4]. `push esi` puts 22 at [E-8]. `pop ebx` loads [E-8], which is 22. `pop esi` loads [E-4], which is 11. The caller gets **EBX = 22 and ESI = 11**, swapped. `ret` still works, because ESP is back at E and the return address is untouched. The program continues quietly with wrong data. **Repair:** `pop` has no address operand, so it can only return the most recent push. Restore in reverse order, `pop esi` then `pop ebx` (last saved, first restored). If you save into named frame slots instead, as in the Exit Check, order is free, but each register must read *its own* slot.

**x86-32 versus x86-64 and the other lenses**

| Aspect | x86-32 | x86-64 (Linux) |
| --- | --- | --- |
| Save/restore | `push ebx` / `pop ebx` | `push rbx` / `pop rbx` (no 32-bit push or pop exists) |
| Slot width | 4 bytes: ESP moves by 4 | 8 bytes: RSP moves by 8 |
| Opcode byte | `push ebx` = 0x53, `pop ebx` = 0xdb... see check below | same byte values, but the slot is 8 bytes |
| Kernel entry | `int 0x80`: on Linux only EAX changes | `syscall`: RAX, **RCX, R11** change |
| Write to 32-bit name | upper bits do not exist | zeroes the whole 64-bit register |

Verify the opcode bytes yourself with `objdump -d -M intel clobber32_fixed`. For `push ebx` and `pop ebx` expect single-byte encodings; read the actual bytes rather than trusting this table.

**AT&T (GAS) lens:** `pushl %ebx` / `popl %ebx`, and in 64-bit `pushq %rbx` / `popq %rbx`. `mov ebx, 10` becomes `movl $10, %ebx`. A frame-slot save `mov [ebp-4], ebx` becomes `movl %ebx, -4(%ebp)`.

**Windows x64 contrast:** Windows has no stable syscall numbers, so user code calls DLL functions, each governed by Windows's own contract. Windows x64 draws its *own* line between registers a callee must preserve and registers it may change, and that line differs from Linux's. Do not carry Linux assumptions over. The exact Windows set is introduced in a later unit.

### Contrasting Cases

| Case | Contract | What the code does | Verdict | Why |
| --- | --- | --- | --- | --- |
| A. Callee-saved (x86-32) | `add_ten` may change EAX only | callee brackets its EBX use with `push`/`pop` | OK | callee pays once per call, whether or not the caller cared |
| B. Caller-saved (x86-32) | `add_ten` may change EAX, EBX | caller brackets the `CALL` with `push ebx` / `pop ebx` | OK | caller pays only for what it needs live |
| C. Kernel entry (x86-64) | `syscall` changes RAX, RCX, R11 | caller keeps a loop counter in RCX across `syscall` | **BUG** | the contract names RCX |
| D. Kernel entry (x86-32) | Linux `int 0x80` changes EAX only | caller keeps a loop counter in ECX across `int 0x80` | OK | same register, different contract |
| Non-example 1 | EAX only | callee writes only EAX, saves nothing | OK | EAX is the permitted change; saving it would be pointless |
| Non-example 2 | EAX only | callee does `push eax`, adds 10, `pop eax` | **BUG (not a clobber)** | restoring the result register erases the answer |

Cases C and D show that "is this register safe?" has no answer without naming *whose contract*.

### Exit Check (Unassisted Production)

> [!question] Mechanism Recall  
> List everything `CALL` and `RET` change, and say what neither of them touches. Then explain in one sentence why a contract is needed at all.

> [!check]- Answer & Why  
> `CALL` decrements ESP by 4 (RSP by 8 in x86-64), stores the address of the next instruction there, and sets EIP/RIP to the target. `RET` pops that slot into EIP/RIP. Neither touches any general register or flag. The callee's own instructions can freely overwrite whatever they like, so safety comes only from an agreement about who saves what, enforced by `push`/`pop` in the code.

> [!question] Discrimination  
> The contract is "a routine may change EAX only". Classify each routine as OK, clobber bug, or other bug, and name the register involved.
>
> 
>
```nasm
r1: mov ecx, 7
    add eax, ecx
    ret

r2: push ecx
    mov  ecx, 7
    add  eax, ecx
    pop  ecx
    ret

r3: push ebx
    push ecx
    mov  ebx, 1
    mov  ecx, 2
    add  eax, ebx
    add  eax, ecx
    pop  ebx
    pop  ecx
    ret

r4: push eax
    add  eax, 10
    pop  eax
    ret
```

> [!check]- Answer & Why  
> **r1:** clobber bug. It overwrites ECX and never restores it. **r2:** OK. ECX is saved, used, and restored in the right order, and EAX is the permitted change. **r3:** bug. Both registers are saved, but the pops run in the same order as the pushes, so EBX and ECX come back swapped. It should end with `pop ecx` then `pop ebx`. **r4:** a lost-result bug rather than a clobber. EAX is the one register the contract says should change, but r4 restores it, so the answer vanishes.

> [!question] Novel Transfer (x86-64)  
> This program should print three asterisks and exit. Predict what actually happens, explain it using the kernel's `syscall` contract, and give two different repairs.
>
> 
>
```nasm
; stars64.asm
global _start
section .data
star: db '*'
section .text
_start:
    mov  ecx, 3              ; counter (RCX = 3)
.again:
    mov  eax, 1              ; write
    mov  edi, 1              ; stdout
    lea  rsi, [rel star]
    mov  edx, 1
    syscall
    dec  ecx
    jnz  .again
    mov  eax, 60             ; exit
    xor  edi, edi
    syscall
```
>
> Run it with `nasm -f elf64 stars64.asm -o stars64.o && ld stars64.o -o stars64 && ./stars64 | head -c 12; echo`.

> [!check]- Answer & Why  
> It never stops by itself: `head` has to cut it off after 12 stars. `syscall` overwrites RCX with the address of the next instruction (`dec ecx`) and R11 with the saved flags. After every write, ECX is reloaded with the same nonzero address, so `dec ecx` never reaches zero. The contract was violated by the caller, which kept a live value in a register the kernel's contract names. **Repair 1:** keep the counter in a register the kernel does not name, such as `r12d` (`mov r12d, 3`, `dec r12d`). **Repair 2 (caller-saved):** wrap the call with `push rcx` before `syscall` and `pop rcx` after. Each pushed slot is 8 bytes here. The `int 0x80` form in x86-32 would not have this bug, because that contract leaves ECX alone.

> [!question] Spiral Link  
> A x86-32 routine begins `push ebp`, `mov ebp, esp`, `push ebx`, `sub esp, 8`. Give the `[ebp+k]` offsets of the saved EBP, the return address, and the saved EBX. Then explain why the epilogue `leave` / `pop ebx` / `ret` is wrong, and write a correct one. What changes in x86-64?

> [!check]- Answer & Why  
> `[ebp]` holds the saved EBP, `[ebp+4]` the return address, and `[ebp-4]` the saved EBX. The 8 bytes of locals occupy `[ebp-8]` and `[ebp-12]`. `leave` sets ESP to EBP and pops the saved EBP, so ESP then points at the *return address*. A following `pop ebx` would load the return address into EBX, and `ret` would pop the wrong slot. A correct epilogue is `mov ebx, [ebp-4]` / `leave` / `ret`. This restores from a named slot, so no pop order is involved. Another correct form is `lea esp, [ebp-4]` / `pop ebx` / `pop ebp` / `ret`. In x86-64 the slots are 8 bytes: return address at `[rbp+8]`, saved RBX at `[rbp-8]`, locals starting at `[rbp-16]`.

### Retention Anchors

**Primitives**

- `CALL` changes only the stack and EIP/RIP, and `RET` pops that slot back into EIP/RIP.
- There is one register file, so a clobber is any overwrite of a value someone still needs.
- A contract names which registers a routine may change; the result register is the sanctioned change.
- Caller-saved means the callee may change the register, so the caller saves it around the `CALL`. Callee-saved means the callee must return it unchanged, so the callee saves it at entry and restores it before `RET`.
- With `push`/`pop`, restore in reverse order of saving (LIFO).

**Causal edges**

- One shared register file → no private registers → clobbers are possible → a contract and `push`/`pop` code must exist.
- Exactly one party saves each live register: none means a bug, and both means wasted work.
- `pop` has no address operand, so it returns the most recent push, which forces reverse-order restores.
- A write of any width clobbers; on x86-64 a 32-bit write clobbers all 64 bits.

**Refuted misconceptions**

- "Registers are private across a CALL" → they are shared and protected only by agreement.
- "Restore in any order" → with `push`/`pop` the order is the rule, and a wrong order silently swaps values while `ret` still works.

**Linux ELF reminders:** x86-64 `syscall` clobbers RCX and R11, while x86-32 Linux `int 0x80` changes only EAX. Slots are 4 bytes in x86-32 and 8 bytes in x86-64. Windows x64 has its own, different preserved set.

**Next Steps:** Build `clobber32` and the fixed version, and compare your GDB readings with the hand traces above. Then move on to ch05.it06, the lab on unassisted nested and recursive routines with frame diagrams.
