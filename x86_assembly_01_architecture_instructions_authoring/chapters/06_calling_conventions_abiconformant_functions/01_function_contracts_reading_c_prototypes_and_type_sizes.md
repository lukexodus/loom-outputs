## Function Contracts: Reading C Prototypes and Type Sizes

### Advance Organizer

Two earlier ideas meet here.

- **ch02.it01 (data directives):** `db`, `dw`, `dd`, `dq` reserve 1, 2, 4, and 8 bytes, and multi-byte values appear little-endian in memory. *Size is a property of every value.*
- **ch05.it05 (clobber contracts):** a routine that overwrites a register its caller still needs breaks the caller, so routines must agree in advance on what they may change. *A call is a deal between two pieces of code.*

A **function contract** is the written deal behind one call. Its first half is already on the page in C as a one-line **prototype**: a declaration of the return type, the name, and the ordered list of parameter types. This unit teaches you to read that line as a list of *sized values*. It does not yet say where those values travel. That is the job of the next units, one convention at a time.

Scope default for this unit: integer and pointer parameters only. Floating-point values and structures passed by value are out of scope.

> [!question] Entry Prediction  
> You must reserve space in `.data` for "a pointer to a buffer" and for "a C `long` counter".
>
> 1. Which directive (`db`/`dw`/`dd`/`dq`) do you use for the pointer in a 32-bit program? In a 64-bit Linux program?
> 2. Predict the same for the `long` counter. Do you expect the answer to match the pointer's answer in both modes?

> [!check]- Answer & Why
>
> 1. A pointer holds an address. Addresses are 32 bits in x86-32 and 64 bits in x86-64, so the pointer needs `dd` in 32-bit code and `dq` in 64-bit code.
> 2. `long` is `dd` in x86-32 and `dq` on Linux x86-64, so on Linux it tracks the pointer. If you guessed "`long` always matches the pointer", that is a good Linux-only habit. It fails on Windows x64, where `long` stays 4 bytes while pointers are 8. The next section shows the full table.

### Chunked Structure & Dual Coding

**Concrete first: ask the compiler for the sizes.** Run this in your VM. It compiles to assembly text only, with no linking and no running. After the `mov`, read the constant it loads. Ignore *which register* it names, because that is convention business for later units.

```bash
cat > sz.c <<'EOF'
unsigned long long_size(void) { return sizeof(long);   }
unsigned long ptr_size(void)  { return sizeof(void *); }
unsigned long int_size(void)  { return sizeof(int);    }
EOF
gcc -m32 -O1 -S -masm=intel -fno-asynchronous-unwind-tables -fcf-protection=none -o sz32.s sz.c
gcc -m64 -O1 -S -masm=intel -fno-asynchronous-unwind-tables -fcf-protection=none -o sz64.s sz.c
grep -n "mov" sz32.s sz64.s
```

Predict all six constants before you run it. Reasoning from the table below, you should expect 4, 4, 4 for `-m32` and 8, 8, 4 for `-m64` (in the order `long`, pointer, `int`).

**The three data models** (a *data model* is the platform's choice of sizes for C's basic types; its name spells out which types are 64-bit):

| C type | ILP32 (x86-32, Linux or Windows) | LP64 (Linux x86-64) | LLP64 (Windows x64) |
| --- | --- | --- | --- |
| `char` | 1 | 1 | 1 |
| `short` | 2 | 2 | 2 |
| `int` | 4 | 4 | 4 |
| **`long`** | **4** | **8** | **4** |
| `long long` | 8 | 8 | 8 |
| any pointer `T *` | 4 | 8 | 8 |
| `size_t` | 4 | 8 | 8 |

The names come from which types are wider: **I**nt, **L**ong, **P**ointer are 32-bit in ILP32; **L**ong and **P**ointer are 64-bit in LP64; only **L**ong**L**ong and **P**ointer are 64-bit in LLP64. `unsigned` never changes a size, only how the bits are read.

**AT&T (GAS) lens:** GAS data directives are `.byte` (1), `.word` (2), `.long` (4), `.quad` (8). GAS's `.long` is **4 bytes in every mode**, so it is *not* C's `long`. Instruction suffixes `b/w/l/q` are also sizes (`movl` = 4 bytes). Use `objdump -d -M intel` to avoid mixing the two vocabularies.

**Roles in one call.**

| Duty | Who | Does the prototype say? |
| --- | --- | --- |
| Supply each argument, in order, at its declared size | **Caller** | Yes: order and types |
| Produce one return value of the declared size (none for `void`) | **Callee** | Yes: the return type |
| Leave the state the convention promises untouched | **Callee** | No: the convention says |
| Decide *where* each value travels | The convention | No |

```mermaid
flowchart LR
  P["Prototype: long find(const int *table, size_t count, int key)"] --> L["Ordered sized list: 1 table = pointer, 2 count = size_t, 3 key = int"]
  P --> R["Return size: long"]
  L --> C["CALLER stages these values, in order"]
  C --> F["CALLEE runs its body"]
  F --> V["CALLEE produces the return value"]
  F --> S["CALLEE restores promised state"]
```

**Worked Example (complete): `long find(const int *table, size_t count, int key)`**

1. *Return type:* `long`, the word before the name. Sizes: 4 (ILP32), 8 (LP64), 4 (LLP64). The callee owes the caller one value of that size.
2. *Parameter 1, `const int *table`:* a pointer. `const` and `int` describe what it points at, not the pointer itself. Sizes: 4, 8, 8.
3. *Parameter 2, `size_t count`:* an unsigned pointer-width integer. Sizes: 4, 8, 8.
4. *Parameter 3, `int key`:* sizes 4, 4, 4. It is signed, so a comparison against it would use the signed condition family.
5. *Order matters:* table, count, key. Swapping two values of equal size silently breaks the callee, even though no size changes.

| Model | table | count | key | return |
| --- | --- | --- | --- | --- |
| ILP32 | 4 | 4 | 4 | 4 |
| LP64 | 8 | 8 | 4 | 8 |
| LLP64 | 8 | 8 | 4 | 4 |

The same C line yields three different sized-value lists, and for the same data model the list is fully determined by the prototype alone.

**Paperwork model in NASM (sizes only).** The sheet below stores one set of LP64 argument values as a byte image. It shows *sizes and little-endian layout*, **not** how a real caller delivers them.

```nasm
; sheet64.asm: LP64 values for find(table, count, key)
section .data
sheet:  dq 0          ; table: pointer, 8 bytes (placeholder address)
        dq 5          ; count: size_t, 8 bytes
        dd -3         ; key  : int,    4 bytes
section .text
global _start
_start: mov eax, 60   ; exit syscall (x86-64)
        xor edi, edi
        syscall
```

```bash
nasm -f elf64 sheet64.asm -o sheet64.o && ld sheet64.o -o sheet64
objdump -s -j .data sheet64
```

Hand prediction for the 20 bytes: `00`×8, then `05 00 00 00 00 00 00 00`, then `fd ff ff ff` (−3 in two's complement, little-endian). For ILP32, change `-f elf64`/`ld` to `-f elf32`/`ld -m elf_i386`, use `dd` for all three fields, and exit with `mov eax, 1` / `xor ebx, ebx` / `int 0x80`.

**Why the types are not decoration.** The same four bytes `FF FF FF FE` read as `int` mean −2. If a caller must hand over an 8-byte `long`, there are two widenings (ch01 concepts):

| Widening | 8-byte result | Read as |
| --- | --- | --- |
| Sign extension | `FF FF FF FF FF FF FF FE` | −2 |
| Zero extension | `00 00 00 00 FF FF FF FE` | 4294967294 |

Only the declared type of the source tells you which widening is correct.

### Discriminative Contrast

| Confusable pair | What differs | Consequence |
| --- | --- | --- |
| `long` vs `int` | Equal on ILP32 and LLP64, differ on LP64 | `long` is OS-dependent, not just bit-width-dependent |
| `long` vs `long long` | `long long` is 8 everywhere | Use it (or `int64_t`) when you need a fixed 8 bytes |
| `int` vs `int *` | 4 bytes either way on x86-32; 4 vs 8 on x86-64 | Same size in one mode does not mean same meaning |
| `char` vs `char *` | 1 byte of data vs a whole address | An element is not its pointer |
| `int` vs `unsigned int` | Same size, different reading | Picks sign/zero extension and JL-vs-JB style tests |
| GAS `.long` vs C `long` | Always 4 vs OS-dependent | Never translate `.long` as "C long" |

**Misconception 1: "`long` is 8 bytes on every 64-bit OS."** False. It is 8 on Linux x86-64 (LP64) and 4 on Windows x64 (LLP64). Only pointers and `long long` are 8 on both. A routine written for `long n` on Linux that is ported to Windows x64 has a smaller `n`.

**Misconception 2: "At the assembly level types vanish; only the argument count matters."** False. Types fix (a) how many bytes each value occupies, (b) whether the value is an address or data, and (c) the signed or unsigned reading. Two prototypes with identical counts, such as `int f(int, int)` and `int f(char *, char *)`, are different contracts.

> [!question] Faded Example (complete the missing steps)  
> Prototype: `int copy_n(char *dst, const char *src, unsigned int n)`, target Linux x86-64 (LP64).
>
> 1. Return size: ___ bytes.
> 2. Sizes of `dst`, `src`, `n`: ___, ___, ___.
> 3. If the callee loops `n` times with a bounds comparison, should it use `JL`/`JG` or `JB`/`JA`?

> [!check]- Answer & Why
>
> 1. 4: `int` is 4 in LP64.
> 2. 8, 8, 4. `char *` and `const char *` are both pointers (`const` doesn't change a pointer's size). `unsigned int` is 4 bytes.
> 3. `JB`/`JA`. `n` is `unsigned`, so the unsigned family (CF/ZF) is correct. A signed test would misjudge any `n` ≥ $2^{31}$.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Production  
> Build the sized-value list (parameters in order, then the return) for `unsigned long mix(char c, short s, long long q, void *p)` in ILP32, LP64, and LLP64.

> [!check]- Answer & Why
>
| Model | c | s | q | p | return |
| --- | --- | --- | --- | --- | --- |
| ILP32 | 1 | 2 | 8 | 4 | 4 |
| LP64 | 1 | 2 | 8 | 8 | 8 |
| LLP64 | 1 | 2 | 8 | 8 | 4 |
>
> Only the pointer and the `unsigned long` return move between models. `char`, `short`, and `long long` are fixed. A wrong `long` or `void *` size is the most common slip.

> [!question] 2. Discrimination  
> A teammate says: "`long n` is 64-bit on every 64-bit system, so I'll treat it as `dq` in my Windows x64 port." Give the refutation and the correct size.

> [!check]- Answer & Why  
> Windows x64 is LLP64, so `long` is 4 bytes there. Linux x86-64 is LP64, where `long` is 8. Treating it as `dq` on Windows would make the routine read or return the wrong width. For 8 bytes on both OSes, use `long long`.

> [!question] 3. Discrimination  
> `int f(int a, int b)` and `int g(char *a, char *b)` both have two parameters. For x86-32 and for x86-64 Linux, state how their lists of sized values differ.

> [!check]- Answer & Why
>
> - x86-32: both are 4, 4 in size, but `g`'s values are addresses and `f`'s are signed numbers, so the *meaning* differs.
> - x86-64 Linux: `f` is 4, 4 and `g` is 8, 8. A caller that supplies 4-byte values for `g` has supplied half-addresses. Same count, different contract.

> [!question] 4. Read-the-line (AT&T lens)  
> A GAS file contains `.long 7` and `.quad 7`. How many bytes does each reserve on LP64 Linux, and which one corresponds to a C `long`?

> [!check]- Answer & Why  
> `.long` = 4 bytes, `.quad` = 8. On LP64 Linux the C `long` is 8 bytes, so it corresponds to `.quad`. GAS's `.long` is a 4-byte directive name, not the C type.

> [!question] 5. Unassisted Production  
> Spec: "A routine takes the address of a byte buffer, the number of bytes in it, and one byte value. It returns how many buffer bytes equal that value." Write one prototype, then fill in sized-value lists for ILP32, LP64, and LLP64. Then name, in one phrase each, what the caller owes and what the callee owes.

> [!check]- Answer & Why  
> One defensible answer: `size_t count_byte(const unsigned char *buf, size_t len, unsigned char value)`.
>
> - ILP32: 4, 4, 1, return 4.
> - LP64: 8, 8, 1, return 8.
> - LLP64: 8, 8, 1, return 8.
> - Caller owes: three values in that order, each at its declared size. Callee owes: one `size_t`-sized count, plus restoring whatever state the convention promises (ch05.it05).
>
> Accept variants, such as `int len` or `char *` for `buf`, if the sizes in your table match your own prototype. The test is that every pointer is pointer-width, every integer is the width its type says, and the order matches the spec.

### Retention Anchors

- A prototype = **return type, name, ordered typed parameters**. Read it as "N sized values in, one sized value out".
- **ILP32:** I, L, P are 4. **LP64:** L, P are 8. **LLP64:** only LL and P are 8, so `long` stays 4.
- `long` is the only common type that changes between Linux x86-64 and Windows x64. Pointers are 8 on both.
- `T *` is always one pointer, whatever `T` is, and `const` never changes a size.
- `unsigned` changes the *reading*, not the *size*. It picks zero extension and the JB/JA family.
- GAS `.long` is always 4 bytes; C `long` is OS-dependent.
- The prototype says **what** and **how big**. It does not say **where**, and that is what the calling conventions decide.
- Caller stages the arguments; callee produces the return value and restores what the contract promises.
- **Next:** ch06.it02 begins the *where*, starting with x86-32 cdecl: stack arguments and caller cleanup.
