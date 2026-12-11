## From Structured Code to Jumps: if/else, while, for, do-while

### Advance Organizer

**Goal.** Translate `if`, `if/else`, `while`, `for` and `do-while` into labeled assembly, read assembly back into pseudocode, and trace every pass, including the one that leaves.

**Prerequisite refreshers**

- **Signed versus unsigned conditions:** after `cmp a, b`, use `JL/JLE/JG/JGE` for signed data and `JB/JBE/JA/JAE` for unsigned data.
- **Effective addresses:** `[base + index*scale + disp]` picks an array element, so element `i` of a dword array is at `[arr + i*4]`.

**When this applies.** Use it whenever a specification says "if", "for each", "until" or "repeat", and whenever a disassembly contains a conditional jump.

| Term | Meaning here |
| --- | --- |
| **Lowering** | Rewriting a structured statement as compares, jumps and labels |
| **Body** | The instructions the `if` or loop controls |
| **Back edge** | A jump to an earlier address, which repeats code |
| **Exit edge** | The path that leaves a loop |
| **Trip count** | How many times the body runs |
| **Guard** | A test that runs once, before a loop, to skip it entirely |

> [!question] Entry Prediction  
> The intent is `if (eax == 5) ebx = 1;`. Start with `ebx = 0` and `eax = 7`. What is `ebx` afterwards?
>
> 
>
```nasm
    cmp eax, 5
    je  .then
.then:
    mov ebx, 1
```

> [!check]- Answer & Why  
> `ebx = 1`, which is wrong. `JE` is not taken, so the CPU falls through to the next instruction, and that is the body. A label emits no bytes and blocks nothing. Both paths reach the `mov`. The jump has to go **around** the body.

### Conceptual Why + Worked Example

#### 1. `if`: jump over the body on the opposite condition

The CPU runs the next instruction unless a jump redirects it. If the body sits right after the test, falling through already means "do it". The jump's only job is the other case, "skip it".

```nasm
    cmp eax, 5
    jne .done          ; skip when NOT equal
    mov ebx, 1         ; body
.done:
```

| Start `eax` | ZF after `cmp` | `jne` | `ebx` (started at 0) |
| --- | --- | --- | --- |
| 5 | 1 | not taken | 1 |
| 7 | 0 | taken | 0 |

**Misconception to drop:** "a compiled `if` jumps when its condition is true." In the usual layout it jumps when the condition is **false**.

| Source condition | Skip jump, signed | Skip jump, unsigned |
| --- | --- | --- |
| `a == b` | `jne` | `jne` |
| `a != b` | `je` | `je` |
| `a < b` | `jge` | `jae` |
| `a <= b` | `jg` | `ja` |
| `a > b` | `jle` | `jbe` |
| `a >= b` | `jl` | `jb` |

The opposite of `<` is `>=`, not `>`. Equality belongs to exactly one of the two sides.

#### 2. `if/else`: one conditional jump and one unconditional jump

Pseudocode, signed: `if (eax < 10) ebx += 1; else ebx += 100;`

```nasm
    cmp eax, 10
    jge .else          ; inverted: go to else when NOT (eax < 10)
    add ebx, 1         ; then-body
    jmp .done          ; without this, execution runs into the else-body
.else:
    add ebx, 100
.done:
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 292" role="img" aria-label="if/else memory layout (svg_diagram)" style="max-width:100%;font-family:monospace;font-size:13px">  
<title>if/else memory layout (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="150" y="12" width="220" height="48" rx="4" />  
<rect x="150" y="88" width="220" height="48" rx="4" />  
<rect x="150" y="170" width="220" height="40" rx="4" />  
<rect x="150" y="244" width="220" height="36" rx="4" />  
<path d="M260,60 V88" marker-end="url(#ie-a)" />  
<path d="M260,210 V244" marker-end="url(#ie-a)" />  
<path d="M370,36 H420 V190 H370" marker-end="url(#ie-a)" />  
<path d="M150,112 H105 V262 H150" marker-end="url(#ie-a)" />  
</g>  
<g fill="currentColor">  
<text x="165" y="32">cmp eax, 10</text><text x="165" y="50">jge .else</text>  
<text x="165" y="108">add ebx, 1</text><text x="165" y="126">jmp .done</text>  
<text x="165" y="195">.else: add ebx, 100</text>  
<text x="165" y="267">.done:</text>  
<text x="268" y="79">eax &lt; 10</text>  
<text x="428" y="108">eax &gt;= 10</text>  
<text x="20" y="190">skip else</text>  
</g>  
</svg>

| Start `eax` | CF ZF SF OF after `cmp` | `jge` (SF = OF) | Final `ebx` (from 0) |
| --- | --- | --- | --- |
| −3 (`0xFFFFFFFD`) | 0 0 1 0 | not taken | 1 |
| 25 | 0 0 0 0 | taken | 100 |

If you wrote `jae` by mistake, the −3 case has CF = 0, so it jumps to `.else`. The bit pattern reads as a huge unsigned number.

#### 3. `while` and `for`: test first (pre-test)

A **pre-test** loop checks before every pass, so its trip count can be zero. A `for` loop is the same shape with a setup line before it and a step at the end of the body.

```c
sum = 0;
for (i = 0; i < n; i++) sum += arr[i];   // signed i and n
```

Save as `while32.asm`:

```nasm
global _start
section .data
arr:    dd 10, -3, 8
n:      dd 3
section .text
_start:
    xor ebx, ebx              ; sum = 0
    xor esi, esi              ; i = 0
.top:
    cmp esi, [n]
    jge .done                 ; forward exit, so the condition is inverted
    add ebx, [arr + esi*4]    ; body
    inc esi                   ; step
    jmp .top                  ; back edge
.done:
    mov eax, 1                ; exit(sum)
    int 0x80
```

```bash
nasm -f elf32 -g -F dwarf while32.asm -o while32.o
ld -m elf_i386 -o while32 while32.o
./while32; echo $?
```

Trace it by hand before running it.

| Arrival at `.top` | `i` | CF ZF SF OF after `cmp i, 3` | `jge` | `ebx` after body | `i` after step |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 1 0 1 0 | not taken | 10 | 1 |
| 2 | 1 | 1 0 1 0 | not taken | 7 | 2 |
| 3 | 2 | 1 0 1 0 | not taken | 15 | 3 |
| 4 | 3 | 0 1 0 0 | **taken** | 15 | (no step) |

The body runs 3 times but the test runs **4** times. The exit status is 15. Now compare your trace with the machine:

```text
gdb -q ./while32
(gdb) set disassembly-flavor intel
(gdb) break *'_start.top'
(gdb) run
(gdb) p $esi
(gdb) stepi
(gdb) p $eflags
(gdb) x/i $pc
(gdb) continue
```

Repeat from `p $esi` at each stop. GDB lists only the flags that are set; ignore PF, AF and IF here.

#### 4. `do-while`: test last (post-test)

A **post-test** loop runs the body, then asks whether to go again.

```nasm
    xor ebx, ebx
    xor esi, esi
.body:
    add ebx, [arr + esi*4]
    inc esi
    cmp esi, [n]
    jl  .body              ; NOT inverted: taking the jump means "repeat"
```

One rule covers every case. **Ask what happens when the jump is taken.** If it skips or leaves, it carries the opposite of the source condition. If it repeats, it carries the source condition as written.

#### 5. Loop inversion: how a `while` becomes a `do-while`

**Loop inversion** means rewriting a pre-test loop as a guard followed by a post-test loop. Here "inversion" refers to moving the test to the bottom.

```nasm
    cmp dword [n], 0
    jle .done              ; guard: opposite of (0 < n)
.body:
    add ebx, [arr + esi*4]
    inc esi
    cmp esi, [n]
    jl  .body              ; back edge
.done:
```

For `n` passes, the layout in section 3 executes `2n + 1` jump instructions (`n + 1` `jge` and `n` `jmp`). The inverted layout executes `n + 1` (one guard and `n` `jl`).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 282" role="img" aria-label="Three loop shapes (svg_diagram)" style="max-width:100%;font-family:monospace;font-size:13px">  
<title>Three loop shapes (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="40" y="48" width="120" height="36" rx="4" /><rect x="40" y="120" width="120" height="36" rx="4" /><rect x="40" y="232" width="120" height="34" rx="4" />  
<path d="M100,84 V120" marker-end="url(#lp-a)" />  
<path d="M40,138 H18 V66 H40" marker-end="url(#lp-a)" />  
<path d="M160,66 H182 V249 H160" marker-end="url(#lp-a)" />  
<rect x="240" y="48" width="120" height="36" rx="4" /><rect x="240" y="120" width="120" height="36" rx="4" /><rect x="240" y="232" width="120" height="34" rx="4" />  
<path d="M300,84 V120" marker-end="url(#lp-a)" />  
<path d="M240,138 H218 V66 H240" marker-end="url(#lp-a)" />  
<path d="M300,156 V232" marker-end="url(#lp-a)" />  
<rect x="440" y="48" width="120" height="32" rx="4" /><rect x="440" y="108" width="120" height="32" rx="4" /><rect x="440" y="168" width="120" height="32" rx="4" /><rect x="440" y="232" width="120" height="34" rx="4" />  
<path d="M500,80 V108" marker-end="url(#lp-a)" />  
<path d="M500,140 V168" marker-end="url(#lp-a)" />  
<path d="M500,200 V232" marker-end="url(#lp-a)" />  
<path d="M440,184 H418 V124 H440" marker-end="url(#lp-a)" />  
<path d="M560,64 H582 V249 H560" marker-end="url(#lp-a)" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="100" y="24">pre-test</text><text x="300" y="24">post-test</text><text x="500" y="24">inverted</text>  
<text x="100" y="71">test</text><text x="100" y="143">body, step</text><text x="100" y="254">done</text>  
<text x="300" y="71">body, step</text><text x="300" y="143">test</text><text x="300" y="254">done</text>  
<text x="500" y="69">guard</text><text x="500" y="129">body, step</text><text x="500" y="189">test</text><text x="500" y="254">done</text>  
</g>  
</svg>

#### 6. Counting down: `dec` / `jnz`

When the order of visiting does not matter, one register can be both counter and index. `DEC` already sets ZF when it reaches zero, so no `cmp` is needed.

This is the x86-64 version. Save as `count64.asm`:

```nasm
global _start
section .data
arr:    dd 10, -3, 8
n:      dd 3
section .text
_start:
    xor edi, edi                 ; sum = 0
    mov ecx, [rel n]             ; also zeroes bits 63:32 of RCX
    test ecx, ecx
    jz .done                     ; guard against zero trips
    lea rsi, [rel arr]           ; RIP-relative form cannot take an index
.body:
    add edi, [rsi + rcx*4 - 4]   ; counter 3,2,1 -> index 2,1,0
    dec ecx
    jnz .body
.done:
    mov eax, 60                  ; exit(sum)
    syscall
```

```bash
nasm -f elf64 count64.asm -o count64.o && ld -o count64 count64.o
./count64; echo $?
objdump -d -M intel count64
```

| Pass | `ecx` on entry | Element added | `edi` after | `ecx` after `dec` | ZF | `jnz` |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 3 | `arr[2]` = 8 | 8 | 2 | 0 | taken |
| 2 | 2 | `arr[1]` = −3 | 5 | 1 | 0 | taken |
| 3 | 1 | `arr[0]` = 10 | 15 | 0 | 1 | **not taken** |

Drop the `- 4` and the loop reads indexes 3, 2, 1. "Index 3" is the variable `n` sitting right after the array, so the program exits with 8 and no crash. That is an **off-by-one** error: the range is shifted or sized wrong by one element.

In the `objdump` listing, `jnz` is printed as `jne` (same instruction). Its bytes are `75 f8`: a short jump with displacement −8 from the next instruction.

#### 7. What compilers actually emit

The instruction `loop label` subtracts 1 from ECX (x86-32) or RCX (x86-64) and jumps if the result is not zero. It changes no flags and reaches only a short (rel8) target.

**Misconception to drop:** "compilers use `LOOP` for counted loops." Expect `dec`/`jnz`, `sub`/`jne`, or a compare against an end value. [Inference] The usual reason is speed: on many Intel processors `LOOP` is slower than the two-instruction pair.

Check it yourself. Save as `loops.c`:

```c
extern int arr[];
extern unsigned n;
int sum;

void sum_arr(void) {
    int s = 0;
    for (unsigned i = 0; i < n; i++) s += arr[i];
    sum = s;
}
```

```bash
gcc -O1 -fno-tree-vectorize -fcf-protection=none -c loops.c -o loops.o
objdump -dr -M intel loops.o
```

[Verified] Excerpt from gcc 13.3.0 with these flags (addresses and byte columns trimmed, comments added). Other versions may differ.

```text
    test   edx,edx              ; edx = n
    je     2e                   ; guard
    lea    rax,[rip+0x0]        ; address of arr (filled in at link time)
    mov    edx,edx              ; zero bits 63:32 of RDX
    lea    rcx,[rax+rdx*4]      ; end address = arr + n*4
    mov    edx,0x0              ; s = 0
1c: add    edx,DWORD PTR [rax]
    add    rax,0x4
    cmp    rax,rcx
    jne    1c                   ; post-test back edge
```

The source says `for`, but the output is a guard plus a post-test loop. The index `i` is gone: the compiler steps an address and stops at the end address.

Rebuild with `-O0` and you should see another layout: a `jmp` down to a test at the bottom, then `jb` back up to the body. It is still **pre-test**, because the test runs before the first pass.

#### 8. Reading assembly back into structure

1. Find each backward jump. Its target is the top of a loop body.
2. Find what runs **first** on entry. A test or a jump to the test means pre-test. Going straight into the body means post-test. A one-time test that skips the whole loop is a guard.
3. A forward conditional jump over a block is an `if`. Invert its condition to recover the source condition.
4. A `jmp` forward at the end of that block, just before the jump's target, marks an `else`.

#### Platform and syntax lenses

| Point | x86-32 | x86-64 |
| --- | --- | --- |
| Indexing a static array | `[arr + esi*4]` | `lea rsi, [rel arr]`, then `[rsi + rcx*4]` |
| `dec ecx` encoding | `49` (1 byte) | `ff c9` (2 bytes) |
| `LOOP` counter | ECX | RCX |
| Exit | EAX = 1, EBX = status, `int 0x80` | RAX = 60, RDI = status, `syscall` |

Windows x64 uses the same jumps and flags. In these standalone programs, the exit sequence is what would change (an API call in place of `syscall`).

| Intel (NASM) | AT&T (GAS) |
| --- | --- |
| `cmp eax, 10` then `jge L` | `cmpl $10, %eax` then `jge L` |
| `cmp esi, [n]` | `cmpl n, %esi` |
| `add edi, [rsi+rcx*4-4]` | `addl -4(%rsi,%rcx,4), %edi` |
| `dec ecx` | `decl %ecx` |

In AT&T, `cmpl $10, %eax` still computes `eax − 10`. Read the following `jl` as "jump if **eax** < 10", right operand first.

### Faded Example

Count the letter `a` in a NUL-terminated string.

```c
count = 0; i = 0;
while (s[i] != 0) {
    if (s[i] == 'a') count++;
    i++;
}
```

> [!question] Fill blanks (1) to (4), then predict the exit status and how many times the first `cmp` runs
>
> 
>
```nasm
global _start
section .data
s:      db "banana", 0
section .text
_start:
    xor ebx, ebx             ; count
    xor esi, esi             ; i
.top:
    cmp byte [s + esi], 0
    ____ .done               ; (1)
    cmp byte [s + esi], 'a'
    ____ .next               ; (2)
    inc ebx
.next:
    ____                     ; (3)
    jmp ____                 ; (4)
.done:
    mov eax, 1
    int 0x80
```
>
> Build with the `-f elf32` and `-m elf_i386` pipeline.

> [!check]- Answer & Why
>
> 1. `je`: the loop continues while the byte is not 0, so the exit uses the opposite.
> 2. `jne`: the `if` body runs on equal, so skip it on not equal.
> 3. `inc esi`: the step belongs to the loop, not to the `if`, so both paths must reach it.
> 4. `.top`: the back edge must re-run the test.
>
> The exit status is **3**. The first `cmp` runs **7** times: six letters plus the NUL that ends the loop.
>
> If `.next` were placed after `inc esi`, the first non-`a` byte (`b`, at index 0) would skip the step and the loop would never end. In C terms, `.next` is where `continue` lands in a `for` loop, and `.done` is where `break` lands.

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Fix |
| --- | --- | --- |
| Post-test loop with `n = 0` | The body still runs once; section 4 would return 10 | Add a guard |
| `dec`/`jnz` or `loop` entered with counter 0 | 0 wraps to `0xFFFFFFFF`, giving a runaway loop that here reads outside the array | `test ecx, ecx` / `jz` |
| `jg` used as the exit for `i < n` | Runs one extra pass, at `i = n` | Opposite of `<` is `>=` |
| Unsigned `i >= 0` as the repeat condition | Always true, so the loop never ends | Restructure the count |
| Unsigned `i <= 0xFFFFFFFF` | Every dword satisfies it | Use `<` with a reachable bound, or test before stepping |
| `jnz` with a step of 2 from an odd start | The counter steps over 0 | Use an ordered test such as `ja` |

**Flag clobbering.** The jump reads whichever instruction last wrote the flags it tests.

```nasm
    cmp esi, [n]
    inc esi            ; overwrites ZF, SF, OF
    jl  .body          ; no longer tests esi against n
```

Step first, then compare, then jump.

**The one flag `DEC` spares.** `DEC` and `INC` leave CF unchanged. A multi-dword `adc` loop can therefore step with `inc` and `dec` and end with `jnz` while the carry survives between passes. A `cmp`, `add` or `sub` placed in the step would destroy it.

**x86-64 syscall inside a loop.** `syscall` clobbers RCX and R11. A counter kept in RCX is destroyed by a `write` in the body, so keep it somewhere the call does not use, such as EBX or R12D. On x86-32, ECX holds the `write` buffer address, so it is a poor counter there too.

**Optimized output may not match your trip count one-for-one.** A compiler may **unroll** a loop, meaning it copies the body several times per pass. [Verified] gcc 13.3.0 at `-O2` turned a 100-pass countdown with one store into two stores per pass and `sub eax,0x2`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write it  
> Write a standalone x86-64 NASM program. Data: `v: db 4, 200, 17, 9, 130` and `len equ $ - v`. The exit status must be the number of elements strictly greater than 100, treating bytes as **unsigned**. It must also be correct if `len` is 0. Predict the status, then assemble, run and check. Say what changes for x86-32.

> [!check]- Answer & Why
>
> 
>
```nasm
global _start
section .data
v:      db 4, 200, 17, 9, 130
len     equ $ - v
section .text
_start:
    xor edi, edi              ; count
    xor ecx, ecx              ; i
.top:
    cmp ecx, len
    jae .done                 ; leave when NOT (i < len), unsigned
    cmp byte [v + rcx], 100
    jbe .next                 ; skip when NOT (v[i] > 100), unsigned
    inc edi
.next:
    inc ecx
    jmp .top
.done:
    mov eax, 60
    syscall
```
>
> The status is **2** (200 and 130).
>
> - `jbe` is required. With `jle` the status is 0, because 200 and 130 read as −56 and −126 when signed.
> - The pre-test shape handles `len = 0` without a separate guard. A guard plus post-test loop is equally correct.
> - `[v + rcx]` uses an absolute address, which works for this static, non-relocatable lab binary. The position-independent habit is `lea rsi, [rel v]` followed by `[rsi + rcx]`.
> - For x86-32: use `[v + ecx]`, put the count in EBX, set EAX = 1, use `int 0x80`, and build with `elf32` and `elf_i386`.

> [!question] Problem 2: read it back (new case)
>
> 
>
```nasm
    mov eax, 1
    mov ecx, 5
    jmp .check
.again:
    imul eax, ecx
    dec ecx
.check:
    cmp ecx, 1
    ja  .again
```
>
> (a) Write the pseudocode and name the loop shape. (b) Give the final `eax` and the flags that cause the exit. (c) Start with `ecx = 0` instead: what is `eax`? (d) What changes in (c) if `ja` becomes `jne`?

> [!check]- Answer & Why  
> **(a)** `eax = 1; ecx = 5; while (ecx > 1) { eax *= ecx; ecx--; }`, with an unsigned comparison. It is **pre-test**: the initial `jmp` makes the test run first, even though it sits at the bottom. The jump repeats the body, so its condition is not inverted.
>
> **(b)** `eax` goes 5, 20, 60, 120. The result is **120**. At `ecx = 1`, `cmp` gives CF = 0 and ZF = 1. `JA` needs both to be 0, so it falls through.
>
> **(c)** `cmp 0, 1` borrows (CF = 1), so `ja` is not taken. The trip count is zero and `eax = 1`.
>
> **(d)** `0 != 1`, so the body runs. The first `imul` makes `eax = 0`, and `dec` wraps `ecx` to `0xFFFFFFFF`. The loop runs about 4.29 billion times until `ecx = 1`, ending with `eax = 0`. For a start of 5 the two versions behave identically, so testing only the normal case would miss this.

### Retention Anchors

**Decision triggers**

- Jump skips or leaves: use the **opposite** condition.
- Jump repeats: use the condition **as written**.
- Zero passes possible: use pre-test, or a guard plus post-test.
- Order irrelevant and count known: consider `dec`/`jnz`.
- Choosing `Jcc`: signed data takes L/G, unsigned data takes B/A.

**Rules that always hold**

- A label does not stop execution.
- In a pre-test loop that exits only through its test, the test runs one more time than the body.
- A conditional jump sees only the current flags, not your source condition.

**Error traps**

- Missing `jmp .done` before `.else`.
- Opposite of `<` written as `>`.
- A step skipped by an inner `if`.
- Flags overwritten between `cmp` and `Jcc`.
- Index off by one in countdown addressing (the `- 4`).
- Expecting `LOOP` in compiler output.
