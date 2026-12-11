## DIV and IDIV: Dividend Setup, CDQ/CQO, and Divide Errors

### Advance Organizer

**Goal.** Set up and trace unsigned and signed divisions at 32 and 64 bits. Predict the quotient, the remainder, and exactly when the CPU stops your program.

**When you need this.** Any time a routine splits a number into "how many groups" and "what is left over": seconds into minutes, a byte offset into pages, or a number into decimal digits.

**Words first.** In $17 \div 5 = 3$ remainder $2$:

| Word | Meaning | Here |
| --- | --- | --- |
| dividend | the number being divided | 17 |
| divisor | the number you divide by | 5 |
| quotient | how many whole times it fits | 3 |
| remainder | what is left over | 2 |

The check is always: dividend = quotient × divisor + remainder.

**We need two earlier ideas first**, because division builds directly on them:

- **MUL/IMUL:** a 32-bit multiply spreads its 64-bit product over `EDX:EAX`. This notation means one number whose value is EDX × 2³² + EAX. EDX is the *high half* and EAX is the *low half*.
- **Two's complement:** one bit pattern has two readings. `0xFFFFFFF9` is 4294967289 unsigned, or −7 signed.

> [!question] Prerequisite Check  
> After `mov eax, 0x80000000`, `mov ecx, 2`, `mul ecx`, what are EDX and EAX?

> [!check]- Answer & Why  
> EDX = 1 and EAX = 0. The product is 2³², which does not fit in 32 bits, so its only 1 bit lands in the high half. Division runs this process backwards.

The numeric results and fault behaviors for this unit's NASM examples were checked by running them on x86-64 Linux with NASM 2.16.01.

> [!question] Entry Prediction  
> EDX still holds `5` from some earlier work. What ends up in EAX and EDX?
>
> 
>
```nasm
mov eax, 100
mov ecx, 7
div ecx
```
>
> Write your guess before opening the answer.

> [!check]- Answer & Why  
> **Not** 14 remainder 2. EAX = 3067833797 (`0xB6DB6DC5`) and EDX = 1.
>
> `div ecx` divides `EDX:EAX`, which is 5 × 2³² + 100 = 21474836580. Dividing that by 7 gives the large quotient above. There is no crash and no warning, only a wrong answer.

---

### Conceptual Why + Worked Example

#### Idea 1: the dividend is a register pair

`MUL` takes a 32-bit value and produces a double-width result in `EDX:EAX`. `DIV` is built as the reverse: it takes a double-width value in `EDX:EAX` and divides it by the one operand you name.

```mermaid
flowchart LR
    H["EDX: high half of dividend"] --> P["EDX:EAX (64-bit dividend)"]
    L["EAX: low half of dividend"] --> P
    P --> U["DIV or IDIV"]
    S["divisor: register or memory"] --> U
    U --> Q["EAX = quotient"]
    U --> R["EDX = remainder"]
```

Both input registers are **overwritten**. You never name them in the instruction.

| Instruction | Dividend | Quotient | Remainder | AT&T form |
| --- | --- | --- | --- | --- |
| `div ecx` (unsigned) | EDX:EAX | EAX | EDX | `divl %ecx` |
| `idiv ecx` (signed) | EDX:EAX | EAX | EDX | `idivl %ecx` |
| `div rcx` (x86-64 only) | RDX:RAX | RAX | RDX | `divq %rcx` |
| `idiv rcx` (x86-64 only) | RDX:RAX | RAX | RDX | `idivq %rcx` |

The divisor must be a register or memory. `div 10` does not exist, and NASM rejects it. Load the 10 into a register first. A memory divisor needs a size, as in `div dword [x]`.

#### Idea 2: prepare the high half every time

Usually your number is only 32 bits wide, sitting in EAX. You must widen it to 64 bits **without changing its value**. This is the widening rule you already know:

| Your data | Widening | Instruction before dividing | Then use |
| --- | --- | --- | --- |
| unsigned 32-bit | zero extension | `xor edx, edx` | `div` |
| signed 32-bit | sign extension | `cdq` | `idiv` |
| unsigned 64-bit | zero extension | `xor edx, edx` | `div` (64-bit operand) |
| signed 64-bit | sign extension | `cqo` | `idiv` (64-bit operand) |

- `cdq` copies bit 31 of EAX into every bit of EDX. EDX becomes `0x00000000` or `0xFFFFFFFF`. AT&T name: `cltd`.
- `cqo` copies bit 63 of RAX into every bit of RDX. AT&T name: `cqto`.
- In x86-64, `xor edx, edx` also clears the top half of RDX, because it is a 32-bit register write.

Do the preparation **after** loading EAX, since `cdq` reads EAX.

#### Worked example A: unsigned, x86-32

Task: split 3725 seconds into minutes and leftover seconds.

```nasm
; u32.asm
global _start
section .data
total_seconds: dd 3725

section .text
_start:
    mov eax, [total_seconds] ; low half of the dividend
    mov ecx, 60              ; divisor (no immediate form of div)
    xor edx, edx             ; high half = 0: the value stays 3725
    div ecx                  ; unsigned divide
after:
    mov ebx, eax             ; exit status = minutes
    mov eax, 1               ; x86-32 exit
    int 0x80
```

| After | EAX | ECX | EDX |
| --- | --- | --- | --- |
| load | 3725 | ? | ? |
| `mov ecx, 60` | 3725 | 60 | ? |
| `xor edx, edx` | 3725 | 60 | 0 |
| `div ecx` | **62** | 60 | **5** |

Check: 62 × 60 + 5 = 3725.

```bash
nasm -f elf32 -g -F dwarf u32.asm -o u32.o
ld -m elf_i386 u32.o -o u32
./u32; echo $?          # expect 62
gdb -q ./u32
# (gdb) break after
# (gdb) run
# (gdb) info registers eax edx
objdump -d -M intel u32
```

#### Worked example B: the same task, signed

Now the input is −3725.

```nasm
; s32.asm
global _start
section .text
_start:
    mov eax, -3725           ; 0xFFFFF173
    mov ecx, 60
    cdq                      ; EDX = 0xFFFFFFFF (EAX is negative)
    idiv ecx                 ; signed divide
after:
    xor ebx, ebx
    mov eax, 1
    int 0x80
```

| After | EAX | EDX | Signed reading |
| --- | --- | --- | --- |
| `mov` | `0xFFFFF173` | ? | EAX = −3725 |
| `cdq` | `0xFFFFF173` | `0xFFFFFFFF` | EDX:EAX = −3725 |
| `idiv ecx` | `0xFFFFFFC2` | `0xFFFFFFFB` | quotient −62, remainder −5 |

Build it like `u32`, then use `p/d $eax` and `p/d $edx` in GDB at `after`.

**Rounding rule.** `IDIV` chops fractional results toward zero. The remainder takes the dividend's sign, not the divisor's: [felixcloutier](https://www.felixcloutier.com/x86/idiv.html)[cs.utexas.edu](https://www.cs.utexas.edu/~lorenzo/corsi/cs372h/07S/reading/i386/IDIV.htm)

| Division | Quotient | Remainder |
| --- | --- | --- |
| 7 ÷ 2 | 3 | 1 |
| −7 ÷ 2 | −3 | −1 |
| 7 ÷ −2 | −3 | 1 |
| −7 ÷ −2 | 3 | −1 |

Some languages and calculators round −3.5 down to −4. `IDIV` does not.

#### Two misconceptions to remove now

**"DIV divides EAX alone."** It always divides the pair. The entry prediction showed stale EDX silently corrupting the result.

**"CDQ and zeroing EDX are interchangeable."** They agree only when bit 31 of EAX is 0. Take EAX = `0xFFFFFFF9` and a divisor of 2:

| Setup | Dividend the CPU sees | Result |
| --- | --- | --- |
| `cdq` + `idiv` | −7 | −3 r −1 (correct, signed) |
| `xor edx,edx` + `div` | 4294967289 | 2147483644 r 1 (correct, unsigned) |
| `xor edx,edx` + `idiv` | +4294967289 | 2147483644 r 1 (**silently wrong** for −7) |
| `cdq` + `div` | 2⁶⁴ − 7 | **crash** |

The last row crashes for a reason explained under Boundary Conditions.

> [!question] Checkpoint  
> Your value is a signed −20 in EAX and the divisor is 6. Name the setup instruction, the divide instruction, and both results.

> [!check]- Answer & Why  
> `cdq`, then `idiv` with the 6 in a register. Quotient −3, remainder −2, because −3 × 6 + (−2) = −20. The data is signed, so the high half must carry the sign.

#### Idea 2 at 64 bits (x86-64 contrast)

```nasm
; w64.asm
global _start
section .text
_start:
    mov rax, 5000000123      ; nanoseconds, too big for 32 bits
    mov ecx, 1000000000      ; zero-extends into RCX
    xor edx, edx             ; clears all of RDX
    div rcx                  ; RAX = 5, RDX = 123
a1:
    mov rax, -5000000123
    cqo                      ; RDX = all ones
    idiv rcx                 ; RAX = -5, RDX = -123
a2:
    mov eax, 60              ; x86-64 exit
    xor edi, edi
    syscall
```

```bash
nasm -f elf64 -g -F dwarf w64.asm -o w64.o && ld w64.o -o w64
gdb -q ./w64
# (gdb) break a1
# (gdb) break a2
# (gdb) run
# (gdb) p/d $rax
# (gdb) p/d $rdx
# (gdb) continue
```

x86-32 has no 64-bit registers, but it can still divide this dividend: set EDX = 1, EAX = `0x2A05F27B`, then `div ecx`. The quotient 5 fits in 32 bits, so it works.

---

### Faded Example

Fill in the blanks, then predict the registers at `a1` and `a2`.

```nasm
; fade.asm
global _start
section .data
delta: dd -1000                  ; signed 32-bit

section .text
_start:
    ; Part A: -17 / 5, signed, 32-bit operands
    mov eax, -17
    mov ecx, 5
    ______                       ; (1)
    ______ ecx                   ; (2)
a1:
    ; Part B: delta / 7, signed, 64-bit operands
    ______ rax, dword [rel delta] ; (3)
    ______                       ; (4)
    mov rcx, 7
    idiv rcx
a2:
    mov eax, 60
    xor edi, edi
    syscall
```

> [!question] Fill blanks (1)–(4) and predict  
> What are EAX and EDX at `a1`? What are RAX and RDX at `a2`?

> [!check]- Answer & Why
>
> 1. `cdq`: −17 is signed, so EDX must be all ones.
> 2. `idiv`: signed data takes the signed divide.
> 3. `movsxd`: the dword must first be sign-extended to fill RAX.
> 4. `cqo`: then RAX is sign-extended into RDX.
>
> At `a1`: EAX = −3, EDX = −2. At `a2`: RAX = −142, RDX = −6.
>
> Part B widens twice, from 32 to 64 bits and then from 64 to 128. Skipping step 3 with a plain 32-bit `mov` would zero the top of RAX and turn −1000 into a large positive number.

---

### Boundary Conditions & Failure Modes

#### Idea 3: the divide error

`ADD` wraps around and reports through flags. Division does not. If it cannot deliver a correct quotient, the CPU raises a **fault** called `#DE` (divide error). A fault is a CPU-detected problem that hands control to the kernel before the instruction completes.

Linux turns it into a **signal** (a kernel notice to your process) named `SIGFPE`. The shell prints "Floating point exception" and `$?` is 136, even though no floating-point math is involved.

There are two causes:

1. The divisor is 0.
2. The signed quotient is too large for its destination, and the same limit applies to unsigned `DIV`. [felixcloutier](https://www.felixcloutier.com/x86/idiv.html)

#### Exactly when the quotient is too large

**Unsigned.** The quotient must fit in 32 bits. This fails precisely when **EDX ≥ divisor** (RDX ≥ divisor at 64 bits). The reason: EDX ≥ divisor means the dividend is at least divisor × 2³², so the quotient is at least 2³².

**Signed.** The quotient must lie in −2³¹ to 2³¹ − 1. After a correct `cdq`, only one nonzero-divisor case breaks this: `0x80000000` ÷ −1. The true answer is +2³¹, one past the maximum. The 64-bit version is the smallest RAX value ÷ −1.

This explains the `cdq` + `div` crash: EDX = `0xFFFFFFFF`, which is far larger than 2.

> [!question] Fault or result?
>
| Case | EDX | EAX | ECX | Instruction |
| --- | --- | --- | --- | --- |
| 1 | 7 | 100 | 7 | `div ecx` |
| 2 | 6 | `0xFFFFFFFF` | 7 | `div ecx` |
| 3 | 0 | 5 | 0 | `div ecx` |
| 4 | `0xFFFFFFFF` | `0x80000000` | −1 | `idiv ecx` |
| 5 | 0 | `0x80000000` | `0xFFFFFFFF` | `div ecx` |

> [!check]- Answer & Why
>
> 1. **Fault.** EDX equals the divisor, so the quotient needs 33 bits.
> 2. **Result:** EAX = `0xFFFFFFFF`, EDX = 6. EDX is just below the divisor, so this is the largest quotient that fits.
> 3. **Fault.** Zero divisor.
> 4. **Fault.** The signed quotient would be +2³¹.
> 5. **Result:** EAX = 0, EDX = `0x80000000`. Unsigned, this is 2147483648 divided by a larger number. The same low bits as case 4 behave differently.

#### Debugging a fault

Run the program under GDB. It stops with `SIGFPE`. Then type:

```bash
# (gdb) x/i $pc
# (gdb) info registers eax ecx edx
```

`$pc` points **at** the `div` or `idiv` itself, and the input registers are still intact. Check the divisor first, then the high half.

The kernel's signal does not tell you which of the two causes occurred. Read the registers.

#### Other traps

| Trap | What happens | Fix |
| --- | --- | --- |
| Divisor kept in EDX | `xor edx,edx` then `div edx` divides by 0 | Keep the divisor in ECX, EBX, or memory |
| `mov ecx, -7` then `idiv rcx` | RCX = 4294967289, so 100 ÷ RCX gives 0 r 100 | `mov rcx, -7` gives −14 r 2 |
| Reading flags after dividing | Overflow is reported by `#DE`, not by CF, and CF, OF, SF, ZF, AF, PF are all undefined | Run `cmp` or `test` on the result |
| Value you still need in EDX | Division replaces it with the remainder | Copy it elsewhere, or set EDX up after dividing [felixcloutier](https://www.felixcloutier.com/x86/idiv.html)[shell-storm](https://shell-storm.org/x86doc/IDIV.html) |

The EDX trap matters for calls into the system. EDX/RDX is the third argument for both Linux syscall conventions. In the Windows x64 calling convention, RDX is the **second** argument. A division destroys it in every case. The CPU behavior is the same on Windows, but the error is reported through Windows exception handling rather than `SIGFPE`.

8-bit and 16-bit forms also exist. The 8-bit form divides **AX** (quotient in AL, remainder in AH), not DL:AL. This unit drills only 32 and 64 bits.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: print two digits (x86-64, write it from a blank file)  
> `value: dd 47` holds an unsigned number from 0 to 99. Print its tens digit, its ones digit, and a newline using `write`, then exit with status 0. It must still work if you change 47 to 5 (printing `05`).
>
> Before running, write a register table for the division. Hint: dividing by 10 separates the two digits, and ASCII digit = number + `'0'`.

> [!check]- Answer & Why
>
> 
>
```nasm
global _start
section .data
value:  dd 47
section .bss
out:    resb 3
section .text
_start:
    mov eax, [rel value]
    xor edx, edx            ; unsigned setup
    mov ecx, 10
    div ecx                 ; EAX = tens (4), EDX = ones (7)
    add al, '0'
    add dl, '0'
    mov [rel out], al
    mov [rel out+1], dl
    mov byte [rel out+2], 10
    mov eax, 1              ; write
    mov edi, 1              ; stdout
    lea rsi, [rel out]
    mov edx, 3              ; length: set AFTER the digit is saved
    syscall
    mov eax, 60             ; exit
    xor edi, edi
    syscall
```
>
> 
>
```bash
nasm -f elf64 two.asm -o two.o && ld two.o -o two && ./two
```
>
> The key ordering: save DL to memory **before** loading EDX with the length. The quotient is the left digit and the remainder is the right digit.

> [!question] Problem 2: reverse-engineering transfer  
> You find this in a disassembly. The inputs arrive in EDI and ESI.
>
> 
>
```nasm
mov  eax, edi
cdq              ; AT&T: cltd
idiv esi         ; AT&T: idivl %esi
mov  eax, edx
```
>
> (a) What does EAX hold at the end, and is the data signed or unsigned?  
> (b) Give EAX for EDI = −9, ESI = 4.  
> (c) List every input that faults.  
> (d) If it were `xor edx,edx` and `div esi`, what would the same bits give for (b)?

> [!check]- Answer & Why  
> (a) The **signed remainder** of EDI ÷ ESI. `cdq` plus `idiv` is the evidence for signed data, and copying EDX shows the remainder is wanted.
>
> (b) −9 ÷ 4 = −2 r −1, so EAX = `0xFFFFFFFF`.
>
> (c) ESI = 0, or EDI = `0x80000000` with ESI = −1. The second case faults even though the mathematical remainder is 0, because the *quotient* does not fit.
>
> (d) −9 reads as 4294967287. Divided by 4 this is 1073741821 r 3, so EAX = 3.

> [!question] Problem 3: novel boundary case (x86-64)  
> RDX = 3, RAX = 0, RBX = 4. Predict `div rbx`. Then predict it again with RDX = 4.

> [!check]- Answer & Why  
> With RDX = 3: the dividend is 3 × 2⁶⁴, so RAX = `0xC000000000000000` (three quarters of 2⁶⁴) and RDX = 0. It fits because 3 < 4.
>
> With RDX = 4: `#DE`, because the quotient would be exactly 2⁶⁴. The rule "high half ≥ divisor faults" holds at every width.

**Ready to advance** when you can explain why EDX must be prepared and solve all three problems without looking back. If `cdq` versus zeroing still feels arbitrary, revisit sign extension versus zero extension first, because that is the whole reason for the difference.

---

### Retention Anchors

**Decision triggers**

- See `div` or plan to write it: ask "what is in EDX right now?"
- Unsigned data: `xor edx,edx` → `div`.
- Signed data: `cdq` or `cqo` → `idiv`.
- In disassembly (bytes): `99` is `cdq`, and `48 99` is `cqo`.

**Invariants**

- dividend = quotient × divisor + remainder.
- Quotient goes to EAX/RAX. Remainder goes to EDX/RDX.
- `IDIV` rounds toward zero, and the remainder follows the dividend's sign.

**Error traps**

- Stale EDX: a wrong answer if EDX < divisor, a fault if EDX ≥ divisor (unsigned).
- Zero divisor, or most-negative value ÷ −1: `SIGFPE`, status 136.
- Flags after division carry no usable information.
