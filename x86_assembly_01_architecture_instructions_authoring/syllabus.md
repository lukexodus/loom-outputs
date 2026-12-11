## Table of Contents: x86 Assembly 01 — Architecture, Instructions & Authoring

### Pre-training: Bits, Hex, Two's Complement & Byte Order

- Binary and Hexadecimal Notation
- Fixed-Width Unsigned Integers and Wraparound
- Two's Complement and Signed Interpretation
- Carry versus Overflow, Derived by Hand
- Bitwise Operators, Masks, and Shifts
- Byte-Addressed Memory and Little-Endian Layout

### The Machine Model, System Calls & the Build-Debug Loop

- The Stored-Program Machine: Registers, Memory, and Fetch-Execute
- General-Purpose Registers in 32-bit and 64-bit Modes
- MOV, Operand Order, and the AT&T Lens
- Asking the Kernel: Linux System Calls via int 0x80 and syscall
- Assemble, Link, Run: NASM Source Anatomy and the Build Loop
- Printing with write: Data Directives and Address Constants
- The Debug Loop: GDB and objdump as Ground Truth
- Lab: Unassisted Syscall Programs on Both Architectures

### Data, Memory Operands & Addressing Modes

- Defining Data: Directives, .bss, and Memory Images
- Memory Operands: Brackets, Sizes, and Load/Store Discipline
- Effective Addresses: base + index*scale + disp, and RIP-Relative Forms
- LEA versus MOV: Addresses Without Memory Access
- Widening Moves: MOVZX, MOVSX, and MOVSXD
- Partial-Register Writes and 32-to-64-bit Zero-Extension

### Arithmetic, Flags & Bitwise Instructions

- ADD and SUB: Results and the Four Core Flags
- INC, DEC, NEG, CMP, and TEST: Flag Exceptions and Flag-Only Forms
- ADC and SBB: Carry as an Input to Multi-Word Arithmetic
- MUL and IMUL: Widening and Truncating Products
- DIV and IDIV: Dividend Setup, CDQ/CQO, and Divide Errors
- AND, OR, XOR, NOT: Instruction Forms, Flags, and 64-bit Immediates
- Shifts and Rotates: SHL, SHR, SAR, ROL, ROR

### Control Flow: Flags to Decisions, Loops & String Operations

- JMP and the Instruction Pointer
- Conditional Jumps: Reading Flags After CMP and TEST
- Signed versus Unsigned Conditions: JL/JG versus JB/JA
- From Structured Code to Jumps: if/else, while, for, do-while
- Flags to Values: SETcc and CMOVcc
- String Instructions and REP: MOVS, STOS, SCAS, and the Direction Flag
- Lab: Unassisted Loops, Arithmetic Routines, and read/write Filters

### The Stack & Procedure Mechanics

- PUSH and POP: A Memory Trace Before Any Theory
- CALL and RET: Return Addresses in Memory
- Frames: Prologue, Epilogue, and Local Variables
- The Initial Process Stack: argc, argv, and envp at _start
- Clobbered Registers and Preservation Contracts
- Lab: Unassisted Nested and Recursive Routines with Frame Diagrams

### Calling Conventions & ABI-Conformant Functions

- Function Contracts: Reading C Prototypes and Type Sizes
- x86-32 cdecl: Stack Arguments and Caller Cleanup
- x86-32 stdcall and fastcall: Callee Cleanup and Register Arguments
- x86-64 System V AMD64: Register Arguments and Preserved Sets
- Stack Alignment and the Red Zone
- Windows x64 Contrast: Shadow Space and a Different Preserved Set
- Calling libc from NASM: gcc Linking, PLT Stubs, and Variadic Calls
- Lab: Unassisted ABI-Conformant Routines with a C Harness

### SSE2/XMM Basics: Lanes, Moves & the Floating-Point ABI

- The XMM Register File, Lane Views, and Float Bit Patterns
- SSE2 Data Movement: MOVD/MOVQ, MOVSS/MOVSD, and Aligned versus Unaligned Moves
- Scalar Floating-Point Arithmetic, Conversion, and Comparison
- Floating-Point in the ABIs: XMM Arguments, Returns, and Variadic Calls

### Integration: Unseen Code, the AT&T Lens & Unaided Authoring

- Reading Compiler Output: Idioms in gcc -S and objdump
- The AT&T/GAS Translation Lens
- Hand-Tracing Unseen Routines: A Four-Column Method
- Capstone A: Spec-to-Routine Authoring Across ABIs
- Capstone B: Systems-Spec Programs with Syscalls, argv, and Exit Codes
