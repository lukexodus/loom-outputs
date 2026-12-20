## First C From a Blank File: Types, Calls, and the ABI

### Advance Organizer

> **Verification label.** [Unverified] I did not compile or run the assembly listings in this unit. Each is reconstructed from the typical shape of gcc output on x86-64 Linux and tagged [Inference]. Stack offsets such as `-20[rbp]` and some instruction choices depend on your gcc version, so your own `gcc -S` output is the authority. The size and register tables are stable platform conventions, not guesses.

**Where you are.** You can read x86-64 assembly: registers, `mov` versus `lea`, flags and jumps, and stack frames. Now you reverse the direction. You write C, and the compiler chooses the instructions. This unit makes that translation predictable, so later bugs in pointers, lifetimes, and undefined behavior can be traced down to the machine.

**Prerequisites, one sentence each.**

- *ch01.it03:* `call` pushes a return address and jumps, `ret` pops it and jumps back, and `push rbp` / `mov rbp, rsp` builds a frame for locals.
- *ch00.it03:* `gcc` runs four stages (preprocess, compile, assemble, link), and you rebuild with a minimal Makefile or a single command.

**We need three plain words first, because the rest of the unit uses them constantly.**

- A **type** is a label telling the compiler how many bytes a value occupies and how to interpret them (for example, as a signed whole number).
- A **function** is a named block of code you can call. The values you hand it are **arguments**, and the single value it hands back is its **return value**.
- An **ABI** (Application Binary Interface) is a written agreement about where arguments, results, and the stack live, so separately compiled code can call each other.

**Problem solved.** When `main` calls a helper, how does the helper find its inputs, and how does `main` find the answer? The hardware does not decide this, so something must.

**New ideas (three):** C integer types and `sizeof`, the System V argument and return registers, and reading `gcc -S` output.

**Defaults stated for this unit.** The platform is x86-64 Linux with gcc and Intel syntax. Programs report results through the exit status (`$?`) instead of printing, so no extra tools are needed. Write a helper function above `main`, and give every local variable a starting value on its declaration line. A later unit explains both habits.

> [!question] Entry Prediction  
> `main` calls a helper `f` with the values 2 and 3. The two are compiled separately, and `f` has never seen `main`'s code. Commit to a guess in one sentence each:
>
> 1. Where must `main` put 2 and 3 so `f` can find them?
> 2. What decides that location: the CPU hardware, the compiler, or something else?

> [!check]- Answer & Why  
> Nothing in the hardware decides it. The location is a **convention** that compilers, linkers, and operating systems agree on in advance. Because `f` is compiled without seeing `main`, the only way it can know where to look is a rule fixed beforehand. On Linux x86-64 the rule puts the first integer arguments in registers (`rdi`, `rsi`, `rdx`, …). Registers avoid memory traffic, and fixed positions let any function be compiled alone.  
> If you guessed "on the stack," that is also a legitimate design. 32-bit x86 conventionally pushed arguments there. The point is that someone chose, and both sides must obey the same choice.

### Concrete-to-Abstract Model

#### Step 1: Measure the types (concrete experiment)

Save this as `sizes.c`. `sizeof(T)` is an operator that produces the number of bytes a type occupies.

```c
int main(void) {
    return sizeof(long);
}
```

```bash
gcc sizes.c -o sizes && ./sizes; echo $?
```

On x86-64 Linux this prints `8`. Change `long` to `char`, `short`, `int`, and `long long` and re-run. Exit status holds only 0–255, which is plenty for sizes.

| C type | Bytes (x86-64 Linux) | Bits | x86 access word | Register names |
| --- | --- | --- | --- | --- |
| `char` | 1 | 8 | `BYTE PTR` | `al` |
| `short` | 2 | 16 | `WORD PTR` | `ax` |
| `int` | 4 | 32 | `DWORD PTR` | `eax`, `edi`, … |
| `long` | 8 | 64 | `QWORD PTR` | `rax`, `rdi`, … |
| `long long` | 8 | 64 | `QWORD PTR` | `rax`, `rdi`, … |

Bits are $8 \times$ bytes, so a 32-bit `int` in two's complement spans $-2^{31}$ to $2^{31}-1$.

**Boundary condition.** These numbers are platform facts, not language guarantees. The C standard fixes only `sizeof(char)` as 1 and sets *minimum* ranges. An `int` must hold at least 16 bits, a `long` at least 32, and a `long long` at least 64. On 64-bit Windows, `long` is 4 bytes. So "I measured it" means "this compiler on this platform."

#### Step 2: The System V agreement

The System V x86-64 ABI is used by Linux, the BSDs, and macOS. For **integer** arguments it says:

| Role | 64-bit name | 32-bit view (for `int`) |
| --- | --- | --- |
| 1st argument | `rdi` | `edi` |
| 2nd argument | `rsi` | `esi` |
| 3rd argument | `rdx` | `edx` |
| 4th argument | `rcx` | `ecx` |
| 5th argument | `r8` | `r8d` |
| 6th argument | `r9` | `r9d` |
| **Return value** | `rax` | `eax` |

The **position** of an argument picks the register, and the **type** picks the width of its name. Arguments beyond six go on the stack, and floating-point values use other registers (`xmm0` and up). Neither is needed here.

```mermaid
flowchart LR
  A["main loads args: edi, esi, edx"] --> B["call pushes return address and jumps"]
  B --> C["callee reads edi, esi, edx and computes"]
  C --> D["callee leaves result in eax"]
  D --> E["ret pops return address"]
  E --> F["main reads eax"]
```

**Invariant.** A call is a contract. The caller fills the argument registers and executes `call`. The callee reads those registers, leaves its result in `rax` (or `eax`), and executes `ret`. If either side breaks the contract, the program compiles and links fine but computes garbage, because nothing checks it.

#### Step 3: Make the compiler show its work

`-S` stops after the *compile* stage and writes assembly text instead of an executable.

```bash
gcc -S -O0 -masm=intel -fno-asynchronous-unwind-tables -fcf-protection=none add_and_scale.c -o add_and_scale.s
grep -v '^[[:space:]]\.' add_and_scale.s
```

- `-O0` means no optimization, which gives the most literal translation. `-O2` is heavy optimization.
- `-masm=intel` prints the syntax you already know.
- The last two flags drop bookkeeping lines (`.cfi_…`) and an `endbr64` marker. If your gcc rejects one, omit it and ignore those lines.
- The `grep` hides assembler directives (indented lines starting with `.`) but keeps labels like `.L2:`.

### Worked → Faded Practice + Misconception Repair

#### Worked example: `add_and_scale`

Write this in a blank file `add_and_scale.c`, build it, and check the result.

```c
int add_and_scale(int a, int b, int k) {
    int sum = a + b;
    return sum * k;
}

int main(void) {
    return add_and_scale(2, 3, 4);
}
```

```bash
gcc add_and_scale.c -o addscale && ./addscale; echo $?
```

The expected output is `20`, since $(2+3)\times 4 = 20$.

[Inference] The `-O0` assembly for the helper typically looks like this:

```
add_and_scale:
	push	rbp
	mov	rbp, rsp
	mov	DWORD PTR -20[rbp], edi
	mov	DWORD PTR -24[rbp], esi
	mov	DWORD PTR -28[rbp], edx
	mov	edx, DWORD PTR -20[rbp]
	mov	eax, DWORD PTR -24[rbp]
	add	eax, edx
	mov	DWORD PTR -4[rbp], eax
	mov	eax, DWORD PTR -4[rbp]
	imul	eax, DWORD PTR -28[rbp]
	pop	rbp
	ret
```

| C source | Instructions | Causal rationale |
| --- | --- | --- |
| `int add_and_scale(int a, int b, int k) {` | `push rbp` / `mov rbp, rsp` | Standard frame setup from ch01.it03. |
| (same line, the parameters) | three `mov DWORD PTR …, edi/esi/edx` | The ABI delivers `a`, `b`, `k` in `edi`, `esi`, `edx`. They are `int`, so the 32-bit names and `DWORD` are used. At `-O0` each is saved to a stack slot so every variable has a memory home. |
| `int sum = a + b;` | `mov edx, a` / `mov eax, b` / `add eax, edx` / `mov sum, eax` | Load, load, add, store: four instructions for one line. |
| `return sum * k;` | `mov eax, sum` / `imul eax, k` | The ABI requires the result in `eax`, so the multiply is built there. |
| `}` | `pop rbp` / `ret` | Undo the frame, then pop the return address. |

No `sub rsp, …` appears because this function calls nothing, so it uses scratch space just below `rsp`, which the ABI allows. You can ignore that detail for now.

[Inference] `main` typically becomes:

```
main:
	push	rbp
	mov	rbp, rsp
	mov	edx, 4
	mov	esi, 3
	mov	edi, 2
	call	add_and_scale
	pop	rbp
	ret
```

`main` loads the three argument registers and calls. It never moves the result afterward, because the value is already in `eax`, which is also where its own return value belongs. The startup code that called `main` reads that value as the exit status.

#### Misconception repair

**Myth 1: "Every C `int` is 32 bits on every platform."**  
*Refutation:* Step 1 showed `sizeof` is a property of the compiler and platform. The standard demands only at least 16 bits for `int`. On this platform, "32-bit `int`" is true because the ABI says so, and it is the reason `int` pairs with `edi`/`eax` and `long` pairs with `rdi`/`rax`.

**Myth 2: "Each C source line becomes one machine instruction."**  
*Refutation, direction one:* at `-O0`, the single line `int sum = a + b;` became four instructions, and the parameter list alone became three stores.  
*Refutation, direction two:* compile with `-O2` and compare. [Inference] A typical result is:

```
add_and_scale:
	lea	eax, [rdi+rsi]
	imul	eax, edx
	ret
```

Here `sum` has no stack slot and `int sum = a + b;` has no instruction of its own. The `lea` from ch01.it01 does the addition as address arithmetic. The compiler may emit any instructions that give the same results, so the line-to-instruction mapping is a reading aid at `-O0`, not a law.

#### Faded example

Complete the function, then predict its assembly before compiling.

```c
long diff_doubled(long x, long y) {
    long d = ______;     /* x minus y */
    return ______;       /* d doubled */
}

int main(void) {
    return diff_doubled(9, 2);
}
```

> [!question] Faded Step  
> Predict each item without compiling, then check yourself by building and running `./a.out; echo $?`:
>
> 1. What exit status do you expect?
> 2. Which registers hold `x` and `y` when the function begins?
> 3. Will the first stores use `DWORD PTR` or `QWORD PTR`?
> 4. In which register is the final value left?

> [!check]- Answer & Why
>
> 1. `long d = x - y;` and `return d + d;` (or `d * 2`). The status is $(9-2)\times 2 = 14$.
> 2. `rdi` holds `x` and `rsi` holds `y`. Position decides the register, and the arguments are `long`, so the 64-bit names appear.
> 3. `QWORD PTR`, because a `long` is 8 bytes on this platform, so the stores are 8 bytes wide.
> 4. `rax` (the same register as `eax`). The contract fixes this regardless of how the compiler built the value.
>
> [Inference] You should see something shaped like `mov QWORD PTR …, rdi`, then `sub rax, QWORD PTR …`, then a doubling step (`add rax, rax` is common), then `pop rbp` and `ret`. The exact doubling instruction is not predictable from the C alone. Registers, widths, and the return register are predictable.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> In the worked example, `main` has no instruction after `call add_and_scale` that moves the result. Explain why. Then say what would happen if a hand-written `add_and_scale` left its result in `ecx` instead of `eax`.

> [!check]- Answer & Why  
> The ABI says return values go in `eax`/`rax`. `main` also returns a value through `eax`, so the callee's result is already where `main`'s own return needs it. If the result were in `ecx`, the startup code would read `eax` and get whatever the callee last left there, such as an intermediate value, so the exit status would be wrong. No tool would complain, because the contract exists only by agreement. This is the reason ABI mismatches are subtle bugs.

> [!question] Novel Application  
> A function is declared `long mix(int a, long b, int c)`. At the first instruction of its body, which register holds each argument, and what width is each name? Which `PTR` width would an `-O0` store of each use? How would the answer change on 64-bit Windows?

> [!check]- Answer & Why  
> `a` is in `edi` (the 32-bit view of `rdi`, `DWORD PTR`), `b` is in `rsi` (64-bit, `QWORD PTR`), and `c` is in `edx` (`DWORD PTR`). Position gives the register, and type gives the width. On 64-bit Windows the argument registers are `rcx`, `rdx`, `r8`, `r9` instead, and `long` is only 4 bytes. So a System V table is not universal, and you must check which ABI your target uses.

> [!question] Unaided Gate: Write It From a Blank File  
> In a new file `tri.c`, write a program of at most 15 lines with a helper function `triangle(int n)` that uses a `while` loop to add $1+2+\dots+n$. `main` must return `triangle(6)`. Put the helper above `main`, and write no `#include` lines and no printing.
>
> 1. Build it, run it, and read the exit status.
> 2. Emit `-O0` assembly with the Step 3 command.
> 3. Justify the assembly: find where `n` arrives, which instruction pair implements the loop test, which jump goes back to the body, and where the result is placed before `ret`.

> [!check]- Answer & Why  
> A reference solution (13 lines):
>
> 
>
```c
int triangle(int n) {
    int total = 0;
    int i = 1;
    while (i <= n) {
        total = total + i;
        i = i + 1;
    }
    return total;
}

int main(void) {
    return triangle(6);
}
```
>
> The exit status is `21`, since $1+2+3+4+5+6 = 21$.
>
> [Inference] At `-O0` you should find:
>
> - `n` arrives in `edi`, the first integer argument, and is stored to a `DWORD` slot.
> - `total` and `i` each get a `DWORD PTR` slot initialized with `mov` immediates.
> - gcc often emits an initial `jmp` to the test at the bottom of the loop. The test is a `cmp` followed by `jle`, the flag-based jump from ch01.it02. `jle` means "taken when the signed result is less than or equal."
> - That conditional jump is also the back-edge into the loop body.
> - Before `pop rbp` / `ret`, `total` is loaded into `eax`, which is the return register.
> - In `main`, `mov edi, 6` precedes `call triangle`, and nothing follows the call except the epilogue.
>
> Your offsets and label names may differ. What must match is the *roles*: argument register, test-and-jump pair, back-edge, `eax` before `ret`. Keep the gate at `-O0`, because [Speculation] an optimizing build may restructure this loop beyond recognition.

### Retention Anchors

**Core primitives**

- `sizeof(T)` reports how many bytes a type occupies on *this* platform. On x86-64 Linux, `int` is 4 bytes and `long` is 8.
- The System V integer argument registers are `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, and the result is returned in `rax`.
- `gcc -S -masm=intel` turns C into assembly you can read.

**Causal edges**

- Type size determines access width (`DWORD`/`QWORD`) and register name (`eax` versus `rax`).
- Argument position determines the register. Separate compilation forces a fixed agreement, because the callee cannot see the caller.
- The return value goes in `rax`, so a caller can use it, or pass it straight through, with no extra move.
- `-O0` stores every variable in memory and translates literally. `-O2` may merge or delete whole C lines.

**Boundary conditions**

- Type sizes are platform facts (the standard gives only minimums). 64-bit Windows keeps `long` at 4 bytes.
- The register table covers integer arguments under System V only. Windows uses different registers, and floating-point values and arguments beyond six follow other rules.
- Instruction offsets and choices vary by compiler version. Predict roles, not exact lines.

**Spiral links**

- ch01.it01: `lea` appeared as arithmetic, and the `e`/`r` register views are now tied to C types.
- ch01.it02: `while` became `cmp` plus `jle` plus a back-edge.
- ch01.it03: every compiled function opened and closed with the `push rbp` / `pop rbp` frame.

**Next unit preview (ch02.it01).** The two habits you followed without explanation (helper above `main`, every local initialized) get their full explanations there. That unit also covers how long variables live, how argument values reach a function, and why integer arithmetic has sharp edges.
