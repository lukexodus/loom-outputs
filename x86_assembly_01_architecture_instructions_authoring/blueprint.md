# Course Blueprint: x86 Assembly 01 — Architecture, Instructions & Authoring

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen x86-32 or x86-64 routine or a small systems specification, trace register, flag, and stack state by hand, and write, assemble, link, and debug clean standalone NASM routines obeying the target ABI and syscall interface — unaided.
- **Assumed Prerequisites:** Decimal place-value arithmetic, Basic Linux terminal use in a provided local VM, Everyday logic vocabulary (and, or, not, if-then)
- **Detected Pre-Training Gaps:** Binary and hexadecimal positional notation and conversion, Fixed-width unsigned integers and modular wraparound, Two's-complement signed representation and sign/zero extension, Unsigned carry versus signed overflow, derived by hand, Bitwise operators, masks, and shifts, Byte-addressed memory, little-endian layout, and ASCII/hex-dump reading

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Prior assembly reading, writing, or register/flag fluency, Syntax-level code recall (C, Python, or assembly), OS process/memory internals, paging, stack frames, calling conventions, or syscalls without explicit derivation, Binary/hex/two's-complement arithmetic or bitwise fluency without explicit pre-training, Compiler internals, ELF/PE structure, or dynamic linking (PLT/GOT) without concrete traces, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Binary and Hexadecimal Notation"]
    ch00_it02["ch00.it02: Fixed-Width Unsigned Integers and Wraparound"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Two's Complement and Signed Interpretation"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Carry versus Overflow, Derived by Hand"]
    ch00_it02 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Bitwise Operators, Masks, and Shifts"]
    ch00_it01 --> ch00_it05
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Byte-Addressed Memory and Little-Endian Layout"]
    ch00_it01 --> ch00_it06
    ch00_it02 --> ch00_it06
    ch01_it01["ch01.it01: The Stored-Program Machine: Registers, Memory, and Fetch-Execute"]
    ch00_it02 --> ch01_it01
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: General-Purpose Registers in 32-bit and 64-bit Modes"]
    ch01_it01 --> ch01_it02
    ch00_it01 --> ch01_it02
    ch01_it03["ch01.it03: MOV, Operand Order, and the AT&T Lens"]
    ch01_it01 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Asking the Kernel: Linux System Calls via int 0x80 and syscall"]
    ch01_it02 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Assemble, Link, Run: NASM Source Anatomy and the Build Loop"]
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Printing with write: Data Directives and Address Constants"]
    ch01_it05 --> ch01_it06
    ch00_it06 --> ch01_it06
    ch01_it07["ch01.it07: The Debug Loop: GDB and objdump as Ground Truth"]
    ch01_it05 --> ch01_it07
    ch01_it06 --> ch01_it07
    ch01_it08["ch01.it08: Lab: Unassisted Syscall Programs on Both Architectures"]
    ch01_it04 --> ch01_it08
    ch01_it06 --> ch01_it08
    ch01_it07 --> ch01_it08
    ch02_it01["ch02.it01: Defining Data: Directives, .bss, and Memory Images"]
    ch01_it06 --> ch02_it01
    ch00_it06 --> ch02_it01
    ch02_it02["ch02.it02: Memory Operands: Brackets, Sizes, and Load/Store Discipline"]
    ch02_it01 --> ch02_it02
    ch01_it03 --> ch02_it02
    ch02_it03["ch02.it03: Effective Addresses: base + index*scale + disp, and RIP-Relative Forms"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: LEA versus MOV: Addresses Without Memory Access"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Widening Moves: MOVZX, MOVSX, and MOVSXD"]
    ch02_it02 --> ch02_it05
    ch00_it03 --> ch02_it05
    ch02_it06["ch02.it06: Partial-Register Writes and 32-to-64-bit Zero-Extension"]
    ch01_it02 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: ADD and SUB: Results and the Four Core Flags"]
    ch00_it04 --> ch03_it01
    ch01_it07 --> ch03_it01
    ch02_it02 --> ch03_it01
    ch03_it02["ch03.it02: INC, DEC, NEG, CMP, and TEST: Flag Exceptions and Flag-Only Forms"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: ADC and SBB: Carry as an Input to Multi-Word Arithmetic"]
    ch03_it02 --> ch03_it03
    ch00_it02 --> ch03_it03
    ch03_it04["ch03.it04: MUL and IMUL: Widening and Truncating Products"]
    ch03_it02 --> ch03_it04
    ch02_it06 --> ch03_it04
    ch03_it05["ch03.it05: DIV and IDIV: Dividend Setup, CDQ/CQO, and Divide Errors"]
    ch03_it04 --> ch03_it05
    ch00_it03 --> ch03_it05
    ch03_it06["ch03.it06: AND, OR, XOR, NOT: Instruction Forms, Flags, and 64-bit Immediates"]
    ch00_it05 --> ch03_it06
    ch03_it02 --> ch03_it06
    ch02_it06 --> ch03_it06
    ch03_it07["ch03.it07: Shifts and Rotates: SHL, SHR, SAR, ROL, ROR"]
    ch00_it05 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: JMP and the Instruction Pointer"]
    ch01_it01 --> ch04_it01
    ch01_it07 --> ch04_it01
    ch02_it02 --> ch04_it01
    ch04_it02["ch04.it02: Conditional Jumps: Reading Flags After CMP and TEST"]
    ch04_it01 --> ch04_it02
    ch03_it02 --> ch04_it02
    ch04_it03["ch04.it03: Signed versus Unsigned Conditions: JL/JG versus JB/JA"]
    ch04_it02 --> ch04_it03
    ch00_it04 --> ch04_it03
    ch04_it04["ch04.it04: From Structured Code to Jumps: if/else, while, for, do-while"]
    ch04_it03 --> ch04_it04
    ch02_it03 --> ch04_it04
    ch04_it05["ch04.it05: Flags to Values: SETcc and CMOVcc"]
    ch04_it03 --> ch04_it05
    ch02_it06 --> ch04_it05
    ch04_it06["ch04.it06: String Instructions and REP: MOVS, STOS, SCAS, and the Direction Flag"]
    ch04_it04 --> ch04_it06
    ch02_it03 --> ch04_it06
    ch04_it07["ch04.it07: Lab: Unassisted Loops, Arithmetic Routines, and read/write Filters"]
    ch01_it08 --> ch04_it07
    ch03_it05 --> ch04_it07
    ch03_it07 --> ch04_it07
    ch04_it04 --> ch04_it07
    ch04_it05 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: PUSH and POP: A Memory Trace Before Any Theory"]
    ch01_it02 --> ch05_it01
    ch01_it07 --> ch05_it01
    ch02_it02 --> ch05_it01
    ch05_it02["ch05.it02: CALL and RET: Return Addresses in Memory"]
    ch05_it01 --> ch05_it02
    ch04_it01 --> ch05_it02
    ch05_it03["ch05.it03: Frames: Prologue, Epilogue, and Local Variables"]
    ch05_it02 --> ch05_it03
    ch02_it03 --> ch05_it03
    ch05_it04["ch05.it04: The Initial Process Stack: argc, argv, and envp at _start"]
    ch05_it01 --> ch05_it04
    ch04_it04 --> ch05_it04
    ch01_it06 --> ch05_it04
    ch05_it05["ch05.it05: Clobbered Registers and Preservation Contracts"]
    ch05_it03 --> ch05_it05
    ch04_it04 --> ch05_it05
    ch05_it06["ch05.it06: Lab: Unassisted Nested and Recursive Routines with Frame Diagrams"]
    ch05_it03 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch04_it07 --> ch05_it06
    ch06_it01["ch06.it01: Function Contracts: Reading C Prototypes and Type Sizes"]
    ch05_it05 --> ch06_it01
    ch02_it01 --> ch06_it01
    ch06_it02["ch06.it02: x86-32 cdecl: Stack Arguments and Caller Cleanup"]
    ch06_it01 --> ch06_it02
    ch05_it03 --> ch06_it02
    ch06_it03["ch06.it03: x86-32 stdcall and fastcall: Callee Cleanup and Register Arguments"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: x86-64 System V AMD64: Register Arguments and Preserved Sets"]
    ch06_it02 --> ch06_it04
    ch02_it06 --> ch06_it04
    ch06_it05["ch06.it05: Stack Alignment and the Red Zone"]
    ch06_it04 --> ch06_it05
    ch05_it03 --> ch06_it05
    ch06_it06["ch06.it06: Windows x64 Contrast: Shadow Space and a Different Preserved Set"]
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Calling libc from NASM: gcc Linking, PLT Stubs, and Variadic Calls"]
    ch06_it02 --> ch06_it07
    ch06_it04 --> ch06_it07
    ch06_it05 --> ch06_it07
    ch01_it05 --> ch06_it07
    ch06_it08["ch06.it08: Lab: Unassisted ABI-Conformant Routines with a C Harness"]
    ch06_it02 --> ch06_it08
    ch06_it04 --> ch06_it08
    ch06_it05 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch05_it06 --> ch06_it08
    ch07_it01["ch07.it01: The XMM Register File, Lane Views, and Float Bit Patterns"]
    ch00_it06 --> ch07_it01
    ch01_it02 --> ch07_it01
    ch07_it02["ch07.it02: SSE2 Data Movement: MOVD/MOVQ, MOVSS/MOVSD, and Aligned versus Unaligned Moves"]
    ch07_it01 --> ch07_it02
    ch02_it02 --> ch07_it02
    ch06_it05 --> ch07_it02
    ch07_it03["ch07.it03: Scalar Floating-Point Arithmetic, Conversion, and Comparison"]
    ch07_it02 --> ch07_it03
    ch04_it03 --> ch07_it03
    ch07_it04["ch07.it04: Floating-Point in the ABIs: XMM Arguments, Returns, and Variadic Calls"]
    ch07_it03 --> ch07_it04
    ch06_it02 --> ch07_it04
    ch06_it04 --> ch07_it04
    ch06_it06 --> ch07_it04
    ch06_it07 --> ch07_it04
    ch08_it01["ch08.it01: Reading Compiler Output: Idioms in gcc -S and objdump"]
    ch06_it08 --> ch08_it01
    ch04_it05 --> ch08_it01
    ch03_it07 --> ch08_it01
    ch08_it02["ch08.it02: The AT&T/GAS Translation Lens"]
    ch02_it03 --> ch08_it02
    ch02_it05 --> ch08_it02
    ch03_it05 --> ch08_it02
    ch04_it01 --> ch08_it02
    ch08_it03["ch08.it03: Hand-Tracing Unseen Routines: A Four-Column Method"]
    ch08_it01 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Capstone A: Spec-to-Routine Authoring Across ABIs"]
    ch08_it03 --> ch08_it04
    ch07_it04 --> ch08_it04
    ch06_it08 --> ch08_it04
    ch06_it06 --> ch08_it04
    ch08_it05["ch08.it05: Capstone B: Systems-Spec Programs with Syscalls, argv, and Exit Codes"]
    ch08_it03 --> ch08_it05
    ch05_it04 --> ch08_it05
    ch04_it07 --> ch08_it05
```

## Chapter 0: Pre-training: Bits, Hex, Two's Complement & Byte Order *(Pre-Training)*

Build the number-representation, bitwise, and byte-order fluency that every later register, flag, and memory trace silently depends on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Binary and Hexadecimal Notation | `mixed` | Binary place value: bit, nibble, byte, Hexadecimal as shorthand for 4-bit groups, Literal spellings in tools: 0x1F, 1Fh, 0b1011 | Decimal place-value arithmetic | 0x10 is ten, because the digits look decimal; One hex digit equals one byte (it equals one 4-bit nibble) |
| `ch00.it02` | Fixed-Width Unsigned Integers and Wraparound | `conceptual` | Widths byte/word/dword/qword (8/16/32/64 bits) and their unsigned ranges, Modular wraparound: results kept mod 2^n, carry-out bit discarded | ch00.it01 | An 8-bit 0xFF plus 1 becomes 0x100 (values grow past their width); Wraparound raises an error or exception automatically |
| `ch00.it03` | Two's Complement and Signed Interpretation | `mixed` | Two's-complement encoding: MSB weight -2^(n-1); negate = invert bits, add 1, One bit pattern, two readings: signed versus unsigned ranges, Sign extension versus zero extension when widening | ch00.it01, ch00.it02 | Negatives are a sign bit plus a magnitude, so -1 would be 0x81 in 8 bits; Widening 0xFF (-1) to 16 bits gives 0x00FF with the same signed value |
| `ch00.it04` | Carry versus Overflow, Derived by Hand | `procedural` | Unsigned carry/borrow: true result falls outside the unsigned range, Signed overflow: true result falls outside the signed range, Hand tests: carry-out of the MSB; same-sign operands giving an opposite-sign result | ch00.it02, ch00.it03 | Carry and overflow are two names for the same event; If signed overflow happened, unsigned carry must have happened too (and vice versa) |
| `ch00.it05` | Bitwise Operators, Masks, and Shifts | `procedural` | Per-bit AND/OR/XOR/NOT truth tables, Mask idioms: isolate, set, clear, and toggle bit fields, Logical versus arithmetic right shift; left shift as multiply by 2^k | ch00.it01, ch00.it03, Everyday logic vocabulary (and, or, not, if-then) | Bitwise & and | treat each whole number as one true/false value instead of working bit by bit; Right shift always inserts zeros, even for negative signed values |
| `ch00.it06` | Byte-Addressed Memory and Little-Endian Layout | `conceptual` | Memory as a numbered array of bytes (each address names one byte), Little-endian versus big-endian multi-byte layout, Reading hex dumps: ASCII bytes and NUL-terminated strings | ch00.it01, ch00.it02 | The lowest-address byte of a stored integer is its most significant byte; Little-endian reverses the bits inside each byte instead of reordering whole bytes |

## Chapter 1: The Machine Model, System Calls & the Build-Debug Loop

Replace magic with a concrete machine: registers, memory, and the kernel boundary traced by hand, then assembled, linked, run, and debugged on both x86-32 and x86-64.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Stored-Program Machine: Registers, Memory, and Fetch-Execute | `conceptual` | Registers (few, fast, named) versus memory (large, addressed), Fetch-decode-execute cycle advancing EIP/RIP, Machine-code bytes versus mnemonics: the assembler as translator | ch00.it02, ch00.it06 | The CPU executes the assembly text; the assembler merely checks it; EIP/RIP points at the instruction that just finished (it addresses the next one to fetch) |
| `ch01.it02` | General-Purpose Registers in 32-bit and 64-bit Modes | `factual` | x86-32 GPRs (EAX, EBX, ECX, EDX, ESI, EDI, EBP, ESP) with 16- and 8-bit aliases (AX, AL, AH), x86-64 extension: RAX..RSP, R8-R15, d/w/b names (R8D, R8W, R8B), new byte aliases SIL, DIL, BPL, SPL, Aliasing: AL, AX, EAX, and RAX are overlapping windows onto one storage location | ch01.it01, ch00.it01 | AL, AX, EAX, and RAX are four separate registers; AH is the upper half of EAX (it is bits 15:8, the high byte of AX) |
| `ch01.it03` | MOV, Operand Order, and the AT&T Lens | `procedural` | MOV copies source to destination (Intel order: destination first; source unchanged), Operand-size agreement between register and immediate operands, AT&T (GAS) lens: source first, %reg, $imm, and b/w/l/q size suffixes | ch01.it01, ch01.it02 | MOV moves the value, leaving the source empty or zero; Operand order is the same in Intel and AT&T syntax |
| `ch01.it04` | Asking the Kernel: Linux System Calls via int 0x80 and syscall | `mixed` | User mode versus kernel mode: programs request services instead of touching hardware (Windows contrast: no stable public syscall numbers; programs call DLL APIs), x86-32 int 0x80: EAX = number; EBX, ECX, EDX, ESI, EDI, EBP = arguments, x86-64 syscall: RAX = number; RDI, RSI, RDX, R10, R8, R9 = arguments; RCX and R11 clobbered | ch01.it02, ch01.it03 | Syscall numbers and argument registers are identical on x86-32 and x86-64; int 0x80 is just a slower synonym for syscall, usable unchanged in a 64-bit program |
| `ch01.it05` | Assemble, Link, Run: NASM Source Anatomy and the Build Loop | `procedural` | Line anatomy (label, mnemonic, operands, comment) and sections .text/.data/.bss, Pipeline: nasm -f elf32 + ld -m elf_i386, or nasm -f elf64 + ld; exit status via echo $?, Loader view: ELF entry point and section layout (objdump -f/-h) mapped into pages with read/write/execute permissions | ch01.it03, ch01.it04, Basic Linux terminal use in a provided local VM | The object file nasm produces is directly runnable (linking is optional); Section names are reader labels only; they do not decide where bytes land or whether they are writable or executable |
| `ch01.it06` | Printing with write: Data Directives and Address Constants | `mixed` | write(fd, buf, len): syscall 4 on x86-32, syscall 1 on x86-64, descriptor in EBX/RDI, db strings and length via equ $ - label, A bare label is an address constant: mov ecx, msg loads the address, not the text | ch01.it05, ch00.it06 | mov ecx, msg copies the string's characters into the register; The kernel finds the end of the text itself (write needs an explicit length) |
| `ch01.it07` | The Debug Loop: GDB and objdump as Ground Truth | `procedural` | GDB run control: starti, break *addr, stepi, nexti, continue, set disassembly-flavor intel, State inspection: info registers, p $eflags, x/<n><fmt> on memory, x/i $pc, objdump -d -M intel and objdump -s to cross-check encoded bytes, addresses, and section contents | ch01.it05, ch01.it06 | GDB's step and next walk assembly instructions (they walk source lines; stepi and nexti walk instructions); objdump prints Intel syntax by default |
| `ch01.it08` | Lab: Unassisted Syscall Programs on Both Architectures | `procedural` | Spec-to-register planning table: syscall number, arguments, clobbers, Predict-run-compare loop between the hand trace and GDB state | ch01.it04, ch01.it06, ch01.it07 | If the output looks right, my mental register trace must have been right; Porting x86-32 to x86-64 only means renaming e-registers to r-registers |

## Chapter 2: Data, Memory Operands & Addressing Modes

Make memory access concrete: sized operands, effective-address arithmetic, and the register-width rules that decide exactly what every load, store, and write leaves behind.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Defining Data: Directives, .bss, and Memory Images | `mixed` | dw/dd/dq directives and their little-endian image in memory, Uninitialized storage: .bss with resb/resw/resd/resq versus initialized .data, Repetition and strings: times, quoted db text, explicit NUL terminators | ch01.it06, ch00.it06 | A dword defined as 0x12345678 appears in memory as 12 34 56 78; .bss variables carry initial values from the source and take space in the file |
| `ch02.it02` | Memory Operands: Brackets, Sizes, and Load/Store Discipline | `procedural` | Brackets dereference: [label] or [reg] accesses memory, with at most one memory operand per instruction, Operand size from a register or an explicit byte/word/dword/qword specifier, AT&T lens: (%reg) and label forms with movb/movw/movl/movq suffixes | ch02.it01, ch01.it03 | mov eax, msg and mov eax, [msg] both load the variable's value; The assembler can infer a store's width from the immediate, so mov [x], 5 is unambiguous |
| `ch02.it03` | Effective Addresses: base + index*scale + disp, and RIP-Relative Forms | `procedural` | General form [base + index*scale + disp] with scale 1/2/4/8 (AT&T: disp(base,index,scale)), Choosing scale and displacement for array elements and struct fields, x86-64 RIP-relative [rel sym] versus x86-32 absolute [sym] | ch02.it02 | The scale can be any integer, so [esi*3] is a legal operand; Evaluating an effective address modifies the base and index registers |
| `ch02.it04` | LEA versus MOV: Addresses Without Memory Access | `conceptual` | LEA computes the effective address and performs no memory access, LEA as address-formula arithmetic: lea eax, [ebx+ebx*4] multiplies by 5 with no multiply instruction, Choosing MOV r,[mem] (load the value) versus LEA r,[mem] (load the address) | ch02.it03 | LEA reads the memory at its bracketed operand just as MOV does; LEA only computes addresses of variables and is never used for ordinary arithmetic |
| `ch02.it05` | Widening Moves: MOVZX, MOVSX, and MOVSXD | `procedural` | MOVZX versus MOVSX, chosen by whether the narrow source is unsigned or signed (AT&T: movzbl, movsbl, movslq), MOVSXD (x86-64) for sign-extending a dword to a qword, Loading narrow array elements into wide registers without stale upper bits | ch02.it02, ch00.it03 | MOV can mix operand sizes and widen automatically, so mov eax, bl is valid; Sign extension and zero extension give the same register value for any byte |
| `ch02.it06` | Partial-Register Writes and 32-to-64-bit Zero-Extension | `conceptual` | 8- and 16-bit writes (AL, AH, AX) merge into the old register value in both modes, x86-64: every 32-bit register write zeroes bits 63:32; x86-32 has no upper half to clear, Zeroing idioms: xor r32,r32 and mov r32,imm32 (shorter encodings than the 64-bit forms) | ch01.it02, ch02.it05 | Writing EAX in 64-bit mode leaves the upper half of RAX unchanged; Writing AL clears the rest of EAX |

## Chapter 3: Arithmetic, Flags & Bitwise Instructions

Make every ALU instruction's result and flag side-effects predictable by hand, with flag traces coming before any conditional logic is built on them.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | ADD and SUB: Results and the Four Core Flags | `procedural` | ADD/SUB write a result and set CF, ZF, SF, OF from it, EFLAGS/RFLAGS bit positions and reading them in GDB (p $eflags), Deriving each flag by hand with the carry-out and same-sign tests | ch00.it04, ch01.it07, ch02.it02 | MOV and LEA update flags like ADD does, so mov eax,0 sets ZF; SF=1 means the result is negative even when the program treats the data as unsigned |
| `ch03.it02` | INC, DEC, NEG, CMP, and TEST: Flag Exceptions and Flag-Only Forms | `mixed` | INC/DEC update ZF, SF, OF (and PF/AF) but leave CF unchanged, NEG computes 0 - x: CF is 1 unless x was 0, and it is not bitwise inversion, CMP (a subtraction) and TEST (an AND) set flags and discard the result | ch03.it01 | CMP leaves the difference in its first operand; INC and DEC change CF exactly as ADD or SUB of 1 would |
| `ch03.it03` | ADC and SBB: Carry as an Input to Multi-Word Arithmetic | `procedural` | ADC/SBB add or subtract the incoming CF along with the operands, Carry chains ADD->ADC and SUB->SBB across 32-bit words (x86-32 64-bit math) versus one 64-bit ADD on x86-64, CLC/STC/CMC and which instructions preserve or clobber CF in a chain | ch03.it02, ch00.it02 | Flags persist unchanged across unrelated instructions until something reads them; A carry chain can begin with ADC without first establishing CF |
| `ch03.it04` | MUL and IMUL: Widening and Truncating Products | `procedural` | One-operand MUL/IMUL: AL/AX/EAX/RAX times the operand gives AX, DX:AX, EDX:EAX, or RDX:RAX, Two- and three-operand IMUL keep only the low half; CF/OF report lost significant bits, Signed and unsigned products share the low half but differ in the high half | ch03.it02, ch02.it06 | MUL takes a destination operand like ADD and fills only that register; MUL and IMUL give identical results for the same bit patterns |
| `ch03.it05` | DIV and IDIV: Dividend Setup, CDQ/CQO, and Divide Errors | `procedural` | DIV/IDIV divide EDX:EAX (RDX:RAX): quotient to EAX/RAX, remainder to EDX/RDX, Preparing the high half: xor edx,edx (unsigned) versus CDQ/CQO sign extension (AT&T: cltd, cqto), Divide error (#DE, delivered as SIGFPE) on a zero divisor or an oversized quotient | ch03.it04, ch00.it03 | DIV divides EAX alone, so EDX can hold anything; CDQ before DIV is equivalent to zeroing EDX |
| `ch03.it06` | AND, OR, XOR, NOT: Instruction Forms, Flags, and 64-bit Immediates | `procedural` | AND/OR/XOR clear CF and OF and set ZF/SF/PF from the result; NOT changes no flags, Mask idioms in code: test, clear, set, and toggle bits; xor r,r zeroing, x86-64 immediates: ALU instructions take an imm32 sign-extended to 64 bits; only mov r64, imm64 carries a full 64-bit constant | ch00.it05, ch03.it02, ch02.it06 | AND, OR, and XOR leave CF and OF unchanged; and rax, 0xFFFFFFFF clears the upper 32 bits (its imm32 is sign-extended to all ones) |
| `ch03.it07` | Shifts and Rotates: SHL, SHR, SAR, ROL, ROR | `procedural` | SHL/SHR/SAR with an imm8 or CL count; CF holds the last bit shifted out, Count masking (mod 32, or mod 64 for 64-bit operands); OF defined only for 1-bit shifts, ROL/ROR rotate without losing bits; SAR versus IDIV rounding for negative values | ch00.it05, ch03.it06 | SAR and SHR are interchangeable for negative values; SAR by k always equals IDIV by 2^k for negative dividends |

## Chapter 4: Control Flow: Flags to Decisions, Loops & String Operations

Turn flag state into branching: predict which edge a conditional jump takes, and translate between if/loop structures, labels, and jumps.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | JMP and the Instruction Pointer | `mixed` | Unconditional JMP rewrites EIP/RIP; direct jumps encode a displacement from the next instruction, Indirect JMP through a register or memory operand (AT&T: jmp *%reg, jmp *mem), Short (rel8) versus near (rel32) encodings read from objdump -d bytes | ch01.it01, ch01.it07, ch02.it02 | Labels act as boundaries, so execution never runs from one label's code into the next; A direct jump encodes its target's absolute address |
| `ch04.it02` | Conditional Jumps: Reading Flags After CMP and TEST | `procedural` | Jcc tests current flags and either jumps or falls through, Equality, zero, sign, and carry tests: JE/JZ, JNE/JNZ, JS/JNS, JC/JNC, Compare-then-branch idiom traced on flags, with flag-clobbering hazards | ch04.it01, ch03.it02 | Jcc re-compares the operands of the previous CMP (it reads only the current flags); Any instruction can sit between CMP and Jcc without changing the decision |
| `ch04.it03` | Signed versus Unsigned Conditions: JL/JG versus JB/JA | `conceptual` | Unsigned conditions read CF and ZF (JB, JBE, JA, JAE), Signed conditions read SF, OF, and ZF (JL means SF != OF; JLE, JG, JGE), Choose the family from the data's type: identical CMP, different Jcc | ch04.it02, ch00.it04 | JL and JB are synonyms for 'less than'; JL depends only on the sign flag |
| `ch04.it04` | From Structured Code to Jumps: if/else, while, for, do-while | `procedural` | if/else lowering: branch over the body on the inverted condition, Pre-test versus post-test loop shapes, counters, bounds, and off-by-one edges, Loop-inversion and dec/jnz counted-loop idioms seen in objdump (LOOP is rarely emitted) | ch04.it03, ch02.it03 | A compiled if branches on its 'then' condition (it usually jumps over the body on the inverted condition); The LOOP instruction is what compilers normally emit for counted loops |
| `ch04.it05` | Flags to Values: SETcc and CMOVcc | `procedural` | SETcc writes 0 or 1 into an 8-bit register or memory byte only, CMOVcc: conditional register move (no 8-bit form; a memory source is always read), Branchless min, max, abs, and clamp patterns, with MOVZX to widen a SETcc byte | ch04.it03, ch02.it06 | CMOVcc with a memory source skips the memory read when the condition is false; A false CMOVcc leaves its destination fully unchanged (in 64-bit mode a 32-bit CMOVcc still zeroes bits 63:32) |
| `ch04.it06` | String Instructions and REP: MOVS, STOS, SCAS, and the Direction Flag | `mixed` | Implicit operands: ESI/RSI source, EDI/RDI destination, AL/EAX/RAX value, ECX/RCX count, REP/REPE/REPNE prefixes as hardware loops (count-terminated and flag-terminated), Direction flag DF: CLD/STD set pointer direction; ABIs require DF clear at calls | ch04.it04, ch02.it03 | REP MOVSB leaves ESI, EDI, and ECX unchanged; String instructions always advance their pointers upward |
| `ch04.it07` | Lab: Unassisted Loops, Arithmetic Routines, and read/write Filters | `procedural` | Raw syscall results: byte count, 0 for EOF, or -errno (values -4095..-1), Read-until-EOF loop skeleton with a .bss buffer and bounded counts, Loop-invariant tables for auditing off-by-one and flag-clobber bugs | ch01.it08, ch03.it05, ch03.it07, ch04.it04, ch04.it05, ch04.it06 | A failed raw syscall returns -1 and sets errno, as in C (it returns -errno in EAX/RAX); read always returns the full requested count |

## Chapter 5: The Stack & Procedure Mechanics

Treat the stack as ordinary memory plus one pointer, tracing push/pop, call/ret, frames, and register preservation until a stack diagram can be drawn for any routine at any instruction.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | PUSH and POP: A Memory Trace Before Any Theory | `procedural` | PUSH decrements ESP/RSP then stores; POP loads then increments (the stack grows toward lower addresses), Slot width: 4 bytes on x86-32 versus 8 bytes on x86-64, with no 32-bit push/pop in 64-bit mode (AT&T: pushl, pushq), The stack is ordinary memory: [esp+k]/[rsp+k] accesses, with old values lingering below the pointer | ch01.it02, ch01.it07, ch02.it02 | The stack grows toward higher addresses; POP erases the slot it read |
| `ch05.it02` | CALL and RET: Return Addresses in Memory | `procedural` | CALL pushes the address of the next instruction and jumps; RET pops it into EIP/RIP, An unbalanced stack makes RET land at the wrong address (trace of a push with no matching pop), Inspecting the return-address slot in GDB (x/wx $esp, x/gx $rsp) | ch05.it01, ch04.it01 | A separate hidden call stack tracks returns, apart from data memory; RET always returns to the caller regardless of what ESP/RSP points at |
| `ch05.it03` | Frames: Prologue, Epilogue, and Local Variables | `procedural` | Prologue/epilogue pattern: push ebp; mov ebp, esp; sub esp, N ... leave; ret, Locals at negative offsets from EBP/RBP; saved frame pointer at [ebp], return address at [ebp+4] (x86-64: [rbp+8]), Frame diagrams drawn from live GDB dumps: which slot belongs to whom | ch05.it02, ch02.it03 | Every function must set up EBP/RBP as a frame pointer; Local variables sit at positive offsets from the frame pointer |
| `ch05.it04` | The Initial Process Stack: argc, argv, and envp at _start | `mixed` | At _start, [esp]/[rsp] holds argc, followed by the argv pointers, a NULL, then the envp pointers, Pointer-sized slots leading to NUL-terminated strings (4-byte pointers on x86-32, 8-byte on x86-64), _start is not a function: no return address, and main-style arguments are set up later by libc startup code | ch05.it01, ch04.it04, ch01.it06 | argc and argv arrive in registers at _start (they arrive on the stack); _start is called like a function and can simply RET |
| `ch05.it05` | Clobbered Registers and Preservation Contracts | `conceptual` | A trace showing a callee overwriting a caller's live register, Caller-saved versus callee-saved registers as a negotiated contract, Save/restore with push/pop in LIFO order or frame slots | ch05.it03, ch04.it04 | A routine's registers are private, so a CALL cannot disturb the caller's values; Saved registers can be restored in any order |
| `ch05.it06` | Lab: Unassisted Nested and Recursive Routines with Frame Diagrams | `procedural` | Homemade calling convention written as a register/stack map before coding, Recursion trace: one frame per activation, return-address chain, stack-depth accounting, Stack-balance audit: ESP/RSP just before RET equals its value at routine entry | ch05.it03, ch05.it05, ch04.it07 | Recursion needs a special instruction (it is just a CALL to the routine's own label with a fresh frame); If the result is correct, the stack must be balanced |

## Chapter 6: Calling Conventions & ABI-Conformant Functions

Turn stack and register mechanics into binding contracts: derive and apply the x86-32 and x86-64 calling conventions, then author functions that interoperate with C.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Function Contracts: Reading C Prototypes and Type Sizes | `factual` | Reading a one-line C prototype: return type, name, ordered parameter types, C type sizes in ILP32 (x86-32), LP64 (Linux x86-64), LLP64 (Windows x64): int 4, long 4/8/4, pointer 4/8/8, Caller/callee roles: who stages arguments, who produces the return value, who restores state | ch05.it05, ch02.it01 | long is 8 bytes on every 64-bit operating system; At the assembly level a parameter's C type is irrelevant; only the argument count matters |
| `ch06.it02` | x86-32 cdecl: Stack Arguments and Caller Cleanup | `procedural` | Arguments pushed right-to-left; caller removes them (add esp, N) after the CALL, Return in EAX (EDX:EAX for 64-bit values); EBX, ESI, EDI, EBP preserved; EAX, ECX, EDX scratch, Callee reads arguments at [ebp+8], [ebp+12], ... (or [esp+4+...] without a frame pointer) | ch06.it01, ch05.it03 | Arguments are pushed in source order, first argument first; The callee removes its own arguments in cdecl |
| `ch06.it03` | x86-32 stdcall and fastcall: Callee Cleanup and Register Arguments | `mixed` | stdcall: callee cleans with ret N; decorated names such as _f@8 (Win32 API style), fastcall: first two integer arguments in ECX and EDX, the rest on the stack, Telling conventions apart in objdump -d: ret N, ECX/EDX read before written, add esp after a call | ch06.it02 | ret 8 pops eight stack slots rather than eight bytes; fastcall passes all arguments in registers |
| `ch06.it04` | x86-64 System V AMD64: Register Arguments and Preserved Sets | `procedural` | Integer/pointer arguments in RDI, RSI, RDX, RCX, R8, R9, then the stack in 8-byte slots, Return in RAX (RDX:RAX for pairs); callee-saved RBX, RBP, R12-R15; caller-saved RAX, RCX, RDX, RSI, RDI, R8-R11, Narrow arguments: upper bits of a 32-bit int argument are unspecified, so extend explicitly (movsxd, mov edi,edi) | ch06.it02, ch02.it06 | Function arguments use the same registers as syscall arguments (the fourth differs: RCX for functions, R10 for syscalls); The upper 32 bits of RDI are zero whenever the argument is a 32-bit int |
| `ch06.it05` | Stack Alignment and the Red Zone | `conceptual` | 16-byte alignment at the CALL boundary: RSP is 0 mod 16 just before CALL on x86-64 (modern 32-bit Linux GCC code assumes the same), Red zone: 128 bytes below RSP usable by leaf functions in System V x86-64 only, Diagnosing alignment faults in GDB: the faulting aligned vector instruction plus RSP mod 16 | ch06.it04, ch05.it03 | RSP is 16-byte aligned at the first instruction of a function (the pushed return address makes it 8 mod 16); Any function, including one that makes calls, may keep data in the red zone |
| `ch06.it06` | Windows x64 Contrast: Shadow Space and a Different Preserved Set | `mixed` | Integer arguments in RCX, RDX, R8, R9 with 32 bytes of caller-allocated shadow space, Callee-saved set adds RDI, RSI, and XMM6-XMM15; no red zone; 16-byte alignment still required, One x64 convention (no cdecl/stdcall split) with LLP64 type sizes | ch06.it05 | Windows x64 passes the first argument in RDI as Linux does; RDI and RSI are scratch registers on Windows exactly as on Linux |
| `ch06.it07` | Calling libc from NASM: gcc Linking, PLT Stubs, and Variadic Calls | `mixed` | Linking with gcc (-m32, -no-pie) so crt startup code, main, and libc symbols exist, call printf reaches libc through a PLT stub and a GOT slot, traced in GDB (wrt ..plt under PIE), Variadic calls: AL = vector-register count on x86-64 System V; caller cleans pushed arguments on x86-32 | ch06.it02, ch06.it04, ch06.it05, ch01.it05 | call printf jumps directly into libc's code; Execution begins at main (crt's _start runs first and calls main) |
| `ch06.it08` | Lab: Unassisted ABI-Conformant Routines with a C Harness | `procedural` | Workflow: spec to prototype to argument/return map to body, ABI conformance checklist: preserved registers, DF clear, stack balance, alignment, return register, Harness-driven testing: provided C driver built with gcc, plus GDB breakpoints at entry and ret | ch06.it02, ch06.it04, ch06.it05, ch06.it07, ch05.it06 | A routine that passes tests is ABI-correct (violations often surface only in a different caller); Saving callee-saved registers is optional when the caller seems not to use them |

## Chapter 7: SSE2/XMM Basics: Lanes, Moves & the Floating-Point ABI

Extend the register/memory model to 128-bit XMM registers: lane views, aligned versus unaligned moves, and how floating-point values travel through each ABI.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The XMM Register File, Lane Views, and Float Bit Patterns | `conceptual` | XMM0-XMM7 (x86-32) and XMM0-XMM15 (x86-64) as 128-bit registers, Lane views of one register: 16 bytes, 8 words, 4 dwords/floats, 2 qwords/doubles (lane 0 is lowest), IEEE-754 binary32/binary64 fields (sign, exponent, fraction) for 1.0, 0.5, -2.0, and 0 | ch00.it06, ch01.it02 | A float's bits are its integer value written in binary; Lane 0 is the most significant part of the register |
| `ch07.it02` | SSE2 Data Movement: MOVD/MOVQ, MOVSS/MOVSD, and Aligned versus Unaligned Moves | `procedural` | GPR/XMM transfers (MOVD/MOVQ) and scalar moves (MOVSS/MOVSD): memory loads zero the upper lanes, register-to-register moves merge, Packed moves: MOVAPS/MOVDQA fault unless 16-byte aligned; MOVUPS/MOVDQU do not, Zeroing idioms pxor/xorps xmm,xmm and aligning data with align 16 | ch07.it01, ch02.it02, ch06.it05 | MOVSD between two XMM registers copies all 128 bits; MOVAPS and MOVUPS differ only in speed, never in faulting |
| `ch07.it03` | Scalar Floating-Point Arithmetic, Conversion, and Comparison | `procedural` | ADDSD/SUBSD/MULSD/DIVSD (and SS forms) change only the low lane, CVTSI2SD and CVTTSD2SI convert between integers and doubles (the latter truncates), UCOMISD sets ZF/PF/CF (PF flags NaN), read with JA/JB/JE/JP | ch07.it02, ch04.it03 | Scalar arithmetic clears the register's upper lane; UCOMISD sets SF and OF, so signed jumps such as JL apply |
| `ch07.it04` | Floating-Point in the ABIs: XMM Arguments, Returns, and Variadic Calls | `mixed` | System V: XMM0-XMM7 arguments, XMM0 return, all XMM registers caller-saved, Windows x64: XMM0-XMM3 positional with integer slots, XMM6-XMM15 callee-saved; x86-32 cdecl returns floats in ST0 (x87, recognition only), Variadic float calls: System V needs AL = XMM count; Windows x64 mirrors each XMM argument in its integer register | ch07.it03, ch06.it02, ch06.it04, ch06.it06, ch06.it07 | Floating arguments consume integer argument registers on System V; Every ABI returns doubles in XMM0 |

## Chapter 8: Integration: Unseen Code, the AT&T Lens & Unaided Authoring

Consolidate every earlier layer by reading compiler output and AT&T listings, hand-tracing unseen routines, and authoring spec-driven NASM programs for both ABIs and the syscall interface.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Reading Compiler Output: Idioms in gcc -S and objdump | `mixed` | -O0 versus -O1/-O2 shape: stack spills, frame pointer, register allocation, Idioms: lea arithmetic, xor zeroing, test/jcc, cmov/setcc, shift or imul for multiply, jump tables for dense switches, Inferring prototype, preserved registers, and return value from an unseen body | ch06.it08, ch04.it05, ch03.it07 | Optimized code keeps one instruction per source operation, in source order; xor eax,eax and lea-as-arithmetic are mistakes rather than deliberate idioms |
| `ch08.it02` | The AT&T/GAS Translation Lens | `procedural` | Mechanical rules: operand order, %reg and $imm sigils, b/w/l/q suffixes, disp(base,index,scale), *indirect targets, Mnemonic respellings: movzbl/movsbl/movslq, cltd/cltq/cqto, movabs, Disassembler defaults: objdump and GDB print AT&T unless told otherwise; GAS .intel_syntax noprefix | ch02.it03, ch02.it05, ch03.it05, ch04.it01 | AT&T and Intel differ only in operand order; AT&T size suffixes are optional decoration even when no register fixes the operand size |
| `ch08.it03` | Hand-Tracing Unseen Routines: A Four-Column Method | `procedural` | Four-column trace discipline: registers, flags, memory, stack, one row per instruction, Hypothesis then verify: infer inputs, outputs, side effects, and loop invariants, then confirm with GDB/objdump on local lab binaries only, Differential tracing of x86-32 and x86-64 variants of one routine to isolate divergences | ch08.it01, ch08.it02 | Reading the instructions once, top to bottom, reveals what a routine does without tracing state; A trace on one input proves the routine correct for all inputs |
| `ch08.it04` | Capstone A: Spec-to-Routine Authoring Across ABIs | `procedural` | Divergence checklist: registers, syscall mechanism, stack slots, alignment, preserved set, return location, Edge-case test design: 0, 1, -1, INT_MIN/INT_MAX, empty strings, unaligned pointers, Debug triage by symptom (wrong value, crash, hang, silent corruption) to the first GDB view to use | ch08.it03, ch07.it04, ch06.it08, ch06.it06 | If it works on the happy-path input, the routine is finished; A fix that makes the 32-bit version work will make the 64-bit version work |
| `ch08.it05` | Capstone B: Systems-Spec Programs with Syscalls, argv, and Exit Codes | `procedural` | Process-level spec decomposition: input source, transformation, output sink, exit-code policy, Syscall-only skeleton for both ABIs: _start, argv walk, .bss buffer, read/write loop, error exit, Fault attribution from GDB state: SIGSEGV, SIGFPE, and SIGILL causes | ch08.it03, ch05.it04, ch04.it07 | Success on one input proves the I/O loop right (short reads, EOF, and errors still need traces); Ignoring syscall return values is harmless because the kernel reports failures by signal |
