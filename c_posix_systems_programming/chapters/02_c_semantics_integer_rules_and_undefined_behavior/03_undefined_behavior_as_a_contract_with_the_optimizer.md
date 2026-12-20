## Undefined Behavior as a Contract With the Optimizer

### Advance Organizer

**Where this fits.** Earlier in this chapter you learned the integer types, the promotion rules, and the fact that signed overflow is "UB" while unsigned arithmetic wraps around (ch02.it02). This unit explains what "UB" means: what the language promises and what the compiler is allowed to assume. You will also see why the assembly your compiler emits can differ from what the C source "obviously" says.

**The problem it solves.** Later in this course, nearly every memory, lifetime, and threading bug you debug will be undefined behavior. Those bugs are especially frustrating because the program may seem to work, then break after an unrelated change or a different optimization level. If you understand the contract now, those failures will make sense when you meet them.

**Vocabulary, pre-trained.**

- **Optimizer:** the part of the compiler that rewrites your code into a faster version that should behave the same.
- **Observable behavior:** what the outside world can see, namely the text the program prints, the files it writes, and its exit status.
- **Abstract machine:** an imaginary computer described by the C standard. A compiler's job is to build a real program whose observable behavior matches what the abstract machine would do.

> [!question] Entry Prediction  
> Type this into `check.c`. Assume a typical x86-64 Linux with `int` as 32 bits.
>
> 
>
```c
#include <stdio.h>
#include <limits.h>

int will_not_overflow(int x) {
    return x + 1 > x;      /* meant: "is x + 1 safe to compute?" */
}

int main(void) {
    printf("%d\n", will_not_overflow(INT_MAX));
    return 0;
}
```
>
> `INT_MAX` is 2147483647, the largest `int`. The correct answer to "is `INT_MAX + 1` safe?" is **no**, so the function should return 0.  
> Predict what the program prints when built with `gcc -O0` and with `gcc -O2`. Are the two outputs the same? Commit to your answer before reading on.

> [!check]- Answer & Why  
> Typically `-O0` prints `0` and `-O2` prints `1`. The same source gives two different answers. At `-O0` the CPU really adds 1, wraps to a negative number, and the comparison correctly reports "no". At `-O2` the compiler argues that signed overflow never happens in a valid program, so `x + 1 > x` is always true and it returns 1 without checking. The rest of this unit explains why this is allowed.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete — watch an overflow check disappear

**Type `check.c` yourself from a blank file** (don't paste), then run:

```bash
gcc -O0 -o check_O0 check.c && ./check_O0
gcc -O2 -o check_O2 check.c && ./check_O2
gcc -O0 -S -masm=intel -fno-asynchronous-unwind-tables -o check_O0.s check.c
gcc -O2 -S -masm=intel -fno-asynchronous-unwind-tables -o check_O2.s check.c
```

Open the two `.s` files and find the label `will_not_overflow:`. Ignore lines starting with a dot, and ignore an `endbr64` line if your gcc emits one. The listings below are typical for x86-64 GCC, but exact instructions vary by version.

**`-O0` (typical):**

```plaintext
will_not_overflow:
    push    rbp
    mov     rbp, rsp
    mov     DWORD PTR [rbp-4], edi   ; x arrives in edi (System V); save it in a stack slot
    mov     eax, DWORD PTR [rbp-4]   ; eax = x
    add     eax, 1                   ; eax = x + 1, wraps on the CPU
    cmp     DWORD PTR [rbp-4], eax   ; compare x with x + 1, setting flags
    setl    al                       ; al = 1 if "x < x+1" (signed), else 0
    movzx   eax, al                  ; widen to 32 bits: this is the return value
    pop     rbp
    ret
```

Two new instructions appear here. `setl al` is a cousin of a conditional jump: instead of jumping, it writes 1 or 0 into `al` based on the flags. `movzx` widens that byte to a full 32-bit register. `DWORD PTR [rbp-4]` is Intel syntax for "the 4-byte value stored at address `rbp-4`".

**`-O2` (typical):**

```plaintext
will_not_overflow:
    mov     eax, 1
    ret
```

#### Trace both builds for `x = INT_MAX`

| Step | `-O0` machine | Value |
| --- | --- | --- |
| 1 | `x` in `edi` | `0x7FFFFFFF` (2147483647) |
| 2 | `add eax, 1` | `0x80000000`, read as signed: -2147483648. The overflow flag is set, but nothing reads it. |
| 3 | `cmp x, eax` | Is 2147483647 < -2147483648? No. |
| 4 | `setl al` | `al = 0`, so the function returns 0 |

At `-O2` the entire body is "put 1 in `eax`, return". The argument in `edi` is never read.

**Why did the optimizer do this?** Walk through its reasoning:

1. The expression `x + 1` can only wrap if `x == INT_MAX`.
2. The C standard says signed overflow is undefined behavior.
3. The compiler treats "the program has no undefined behavior" as a fact it may rely on.
4. So it concludes `x + 1` never wraps, and `x + 1` is always greater than `x`.
5. An always-true comparison becomes the constant 1.

```mermaid
flowchart LR
  A["Source: x + 1 > x"] --> B["Optimizer asks: can x + 1 exceed INT_MAX?"]
  B -->|"Yes, but that would be UB"| C["Contract: the programmer promised it never happens"]
  C --> D["Assume it never happens, so x + 1 is always greater than x"]
  D --> E["Emit: mov eax, 1 then ret"]
```

**Repair.** `x + 1` is safe exactly when `x < INT_MAX`, and this comparison involves no overflow for any `x`:

```c
int will_not_overflow(int x) {
    return x < INT_MAX;
}
```

Compile this version with `-O2` and look at the `.s` file. A `cmp` against a constant survives, because now the check examines the input instead of assuming away the problem.

#### Step 2: Concrete again — the uninitialized read

The second new idea is **reading a local variable before it has been assigned**. Type this program:

```c
#include <stdio.h>

void leave_a_value(void) {
    int junk = 42;
    printf("junk=%d\n", junk);
}

void read_before_write(void) {
    int n;                       /* never assigned */
    printf("n=%d\n", n);
}

int main(void) {
    leave_a_value();
    read_before_write();
    return 0;
}
```

On a typical `gcc -O0` build you will often see `n=42`, though the exact result depends on your compiler version, so run it yourself. Here is why:

| Step | What happens | Stack slot `[rbp-4]` holds |
| --- | --- | --- |
| 1 | `main` calls `leave_a_value`; a frame is built | leftovers from earlier code |
| 2 | `junk = 42` stores into the slot | 42 |
| 3 | the function returns; `ret` and `pop` only move `rsp` and erase nothing | 42 (still there) |
| 4 | `main` calls `read_before_write`; its frame sits at the same depth | 42 |
| 5 | `n` is read from that same slot | 42 |

The variable `n` was never written. Its value was whatever bytes the previous call happened to leave behind. This does not make the behavior defined. A **local (automatic) variable** that is not initialized has an *indeterminate* value, and reading it is undefined behavior. At `-O2` the compiler may keep `n` in a register, pick any convenient value, or treat it as different values at different uses. You can't predict which.

**Contrast:** a variable with *static* storage duration (file scope, or declared `static`) is guaranteed to start at zero. The problem is specific to automatic variables.

---

#### Step 3: Representational — the four kinds of "what does this do?"

Not every surprising outcome is undefined behavior. The C standard sorts behaviors into these classes:

| Class | What the standard says | Who picks the outcome | Example |
| --- | --- | --- | --- |
| **Defined** | Exactly one outcome | The standard | `0u - 1u` gives `UINT_MAX` |
| **Implementation-defined** | Several outcomes allowed; the compiler must pick one and **document** it | The compiler vendor and platform | `-8 >> 1` (GCC documents arithmetic shift, giving -4) |
| **Unspecified** | Several outcomes allowed; **no need to document**, and the choice may vary | Whatever the compiler finds convenient | `f() + g()`: which call runs first |
| **Undefined (UB)** | **No requirements at all** | Nobody | `INT_MAX + 1`, reading an uninitialized local |

The key difference is that the first three still have a *bounded set of valid outcomes*. Undefined behavior removes the bound.

```mermaid
flowchart TD
  S["A snippet"] --> Q1{"Does the standard describe the result for every input?"}
  Q1 -->|"No: some input has no rule"| UB["Undefined behavior"]
  Q1 -->|"Yes"| Q2{"Is the result the same on every conforming compiler?"}
  Q2 -->|"Yes"| DEF["Defined"]
  Q2 -->|"No"| Q3{"Must the compiler pick one outcome and document it?"}
  Q3 -->|"Yes"| IB["Implementation-defined"]
  Q3 -->|"No: any listed outcome may happen"| US["Unspecified"]
```

Note that a snippet like `x + 1` is fine for most values of `x`. It becomes UB only for the input that overflows, and the optimizer must produce correct code for *every* input, so it reasons about all of them.

#### Step 4: Abstract — the contract

> **The contract.** If no execution of the program triggers undefined behavior, the compiled program must match the abstract machine's observable behavior (allowing for implementation-defined and unspecified choices). If an execution does trigger undefined behavior, the standard places **no requirements** on that execution.

The optimizer is allowed to use the first half in reverse: "the programmer promised UB never happens, so any code path that requires UB can be assumed unreachable". That is the entire mechanism behind the `-O2` result above.

---

#### Faded Practice: classify eight snippets

Use the decision tree. Assume x86-64 Linux, `int` is 32 bits. The answer options are **Defined / Implementation-defined / Unspecified / Undefined**. The first two snippets come with scaffolding, and the rest do not.

> [!question] Snippet 1 (scaffolded)
>
> 
>
```c
int a = -8;
int b = a >> 1;
```
>
> Scaffold: Q1 is "does the standard describe a result for every input?" Think about what a right shift of a *negative* signed number should do (fill with zeros or with copies of the sign bit?). Then decide whether the compiler must document its choice.

> [!check]- Answer & Why  
> **Implementation-defined.** The standard allows more than one result for right-shifting a negative signed value but requires the implementation to choose and document it. GCC documents an arithmetic shift (sign bit copied in), so `b` is -4. This is not UB: the program is valid, but portable only among compilers that make the same choice.

> [!question] Snippet 2 (scaffolded)
>
> 
>
```c
void f(void) { printf("F"); }  /* returns int in the real test; assume both return ints */
int f2(void) { printf("F"); return 1; }
int g2(void) { printf("G"); return 2; }
int r = f2() + g2();
```
>
> Scaffold: Both outputs "FG" and "GF" are fine. Does the standard bound the set of outcomes? Must the compiler document which it picks?

> [!check]- Answer & Why  
> **Unspecified.** The standard does not say whether the left or right operand of `+` is evaluated first, but each call is a complete, orderly action, so the outcomes are exactly "FG" or "GF". The compiler need not document its choice and may even choose differently from one build to the next. The program is still valid, but if its meaning depends on the order, it has a bug.

> [!question] Snippet 3
>
> 
>
```c
int n;
int m = n * 2;
```

> [!check]- Answer & Why  
> **Undefined.** `n` is an automatic variable that was never assigned, so reading it is UB. It does not matter that `n * 2` looks harmless. There is no bound on what the compiler may do.

> [!question] Snippet 4
>
> 
>
```c
unsigned u = 0u - 1u;
```

> [!check]- Answer & Why  
> **Defined.** Unsigned arithmetic is defined to wrap modulo $2^{32}$, so `u` is 4294967295. This is the non-example from ch02.it02: wraparound is a rule, not a gap in the rules.

> [!question] Snippet 5
>
> 
>
```c
int s = 1;
s = s << 33;
```

> [!check]- Answer & Why  
> **Undefined.** Shifting an `int` by a count that is negative or at least the width of the type (32) has no defined result. On x86-64 the hardware shift instruction masks the count to 5 bits, so at `-O0` you may see `s == 2`. That is a CPU detail, not a C guarantee, and the optimizer may assume the shift never happens.

> [!question] Snippet 6
>
> 
>
```c
char c = 200;
printf("%d\n", c);
```

> [!check]- Answer & Why  
> **Implementation-defined.** Whether plain `char` is signed is itself implementation-defined. If signed (typical on x86-64 GCC), 200 does not fit and the out-of-range conversion is also implementation-defined (GCC wraps it, printing -56). If `char` is unsigned (common on ARM Linux), it prints 200. Either way, the compiler must document its choices.

> [!question] Snippet 7
>
> 
>
```c
int bytes = sizeof(long);
```

> [!check]- Answer & Why  
> **Implementation-defined.** The standard guarantees only a minimum size for `long`. It is 8 on 64-bit Linux and 4 on 64-bit Windows. The value is fixed once the platform is chosen, but differs between platforms. Code that depends on it is portable only within one platform family.

> [!question] Snippet 8
>
> 
>
```c
int d = 0;
int q = 10 / d;
```

> [!check]- Answer & Why  
> **Undefined.** Integer division by zero has no defined result. At `-O0` on x86-64 the hardware division instruction typically raises an exception and the process dies (the shell reports "Floating point exception"). That crash comes from the CPU, not from the C standard. At `-O2`, if `q` is never used, the compiler may delete the division entirely and nothing happens.

---

### First-Principles Mechanism & Misconceptions

#### Why would a language leave behavior *undefined*?

There are two reasons, and both matter for your own code.

1. **Hardware differed.** When C was standardized, some machines trapped on overflow, others used different signed encodings. Rather than force every platform to emulate one answer, the standard left it open.
2. **Free facts for the optimizer.** If the compiler may assume signed arithmetic never overflows, it can simplify comparisons, strengthen loop analysis, and delete dead checks. It cannot prove these facts from the code, so the contract hands them over.

The cost is that **you** must supply the guarantee. The compiler does not verify it.

#### UB is created by C, not by the CPU

In assembly, `add eax, 1` always wraps and sets the overflow flag. That is fully defined machine behavior. "Undefined" appears only when you describe the operation in C, because C says the *source expression* has no valid meaning once the addition would overflow. A programmer who learns assembly first may expect the CPU's behavior to carry through to C. It does not, because the compiler is allowed to optimize before the instruction is ever chosen.

#### Boundary conditions: when the model applies and when it breaks

- **It applies** to compilers that implement the C standard, at any optimization level. `-O0` often *looks* defined only because the compiler did not bother to exploit the assumption.
- **Compilers can offer extensions.** GCC's `-fwrapv` flag promises that signed overflow wraps. That is a GCC feature, not C, and code that relies on it is not portable C.
- **Defined does not mean correct.** `0u - 1u` is defined and gives 4294967295. If you meant "a negative result", your program is well-defined and still wrong.
- **UB-free is a guarantee about the compiler's obligations.** It means a conforming compiler must give you the abstract machine's behavior. It does not mean there are no logic bugs, no compiler bugs, and no behavior that varies across implementation-defined choices.

#### Misconception 1: "It ran correctly once, so it has no UB."

> [!question] Predict → Refute → Repair  
> A teammate says: "I ran `will_not_overflow(INT_MAX)` a thousand times at `-O0` and it always returned 0, correct. So there is no UB in it." Predict: is the claim valid? What single experiment would test it?

> [!check]- Answer & Why  
> **Refute.** The claim is invalid. A thousand identical runs of one compiled binary say nothing about the source code. Recompile the same file at `-O2` and the result flips to 1, as you saw. "It worked" is a fact about one compiler, one flag set, one machine, and one input.  
> **Repair.** UB is a property of the *source* relative to the standard, not of any one run. The way to show it is absent is to reason from the language rules (as in Snippets 1 to 8), not to observe outputs. Observation can reveal UB but never prove its absence.

#### Misconception 2: "UB means the program will crash."

> [!question] Predict → Refute → Repair  
> Three UB programs: (a) `INT_MAX + 1` printed at `-O0`, (b) `10 / d` with `d = 0` at `-O0`, (c) `10 / d` at `-O2` with the result unused. Which of them crash?

> [!check]- Answer & Why  
> **Refute.** (a) prints a wrong number and keeps going, with no error message. (b) typically crashes, but only because x86's hardware divide instruction raises an exception, not because C requires a crash. (c) typically does nothing visible, since the dead division is deleted.  
> **Repair.** A crash is one *possible* outcome of UB, and not even a common one. The dangerous outcomes are silent: wrong results, deleted checks, code that works until the next compiler upgrade.

---

### Contrasting Cases

| Case | Class | Standard promises | Output may differ across compilers/flags? | Optimizer may assume it never happens? |
| --- | --- | --- | --- | --- |
| A: `INT_MAX + 1` | Undefined | nothing | Yes, and also across inputs | **Yes** |
| B: read of an uninitialized local `n` | Undefined | nothing | Yes | **Yes** |
| C: `f() + g()` | Unspecified | "FG" or "GF" | Yes, between those two | No |
| D: `-8 >> 1` | Implementation-defined | whatever the compiler documents | Yes, between compilers | No |
| **Non-example 1:** `UINT_MAX + 1u` | Defined | exactly 0 | No | No |
| **Non-example 2:** `static int s; s + 1` | Defined | `s` starts at 0, so 1 | No | No |

**What to notice.** Cases A and B are the only ones where the optimizer may use the "can't happen" assumption. The two non-examples *look* risky (wraparound, a never-assigned variable) but are fully defined, so the compiler must preserve them. The deciding factor is the rule in the standard, not how dangerous the code looks.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In three or four sentences, explain why `gcc -O2` compiled `return x + 1 > x;` into `mov eax, 1; ret`.

> [!check]- Answer & Why  
> The expression `x + 1` overflows only for `x == INT_MAX`, and signed overflow is UB. The optimizer relies on the contract that the program contains no UB, so it assumes `x + 1` never wraps. Under that assumption `x + 1 > x` is true for all `x`, so the comparison folds to the constant 1. The overflow case, which the programmer was trying to detect, is the exact case the compiler was allowed to discard.

> [!question] Discrimination  
> Classify each: (a) `-7 / 2`, (b) `-7 >> 1`, (c) `int k = INT_MAX; k++;`, (d) a file-scope `int total;` followed by `total + 1`.

> [!check]- Answer & Why  
> (a) **Defined**: since C99 integer division truncates toward zero, giving -3. (b) **Implementation-defined**: right shift of a negative signed value, the same family as Snippet 1. (c) **Undefined**: signed overflow. (d) **Defined**: static-storage variables start at 0, so the result is 1. The trap in (a) is assuming division of negatives is vague, and the trap in (d) is applying the local-variable rule to a global.

**Unaided gate.** For each snippet below, (1) name the behavior class, and (2) **write a defined-behavior rewrite**. Assume x86-64 Linux, 32-bit `int` and `unsigned`.

> [!question] Gate 1
>
> 
>
```c
int midpoint(int a, int b) { return (a + b) / 2; }
```

> [!check]- Answer & Why  
> **Undefined** when `a + b` overflows (for example, both near `INT_MAX`). Rewrite using a wider type so the sum cannot overflow:
>
> 
>
```c
int midpoint(int a, int b) { return (int)(((long long)a + b) / 2); }
```
>
> `long long` is at least 64 bits, so the sum fits, and the halved result always fits back into `int`.

> [!question] Gate 2
>
> 
>
```c
int scale(int x, int k) { return x << k; }
```

> [!check]- Answer & Why  
> **Undefined** when `k` is negative or at least 32, and also when shifting a negative `x` or shifting a bit into the sign position. One rewrite changes the contract to unsigned arithmetic, which wraps by definition:
>
> 
>
```c
unsigned scale(unsigned x, unsigned k) {
    if (k >= 32) return 0;      /* chosen result for out-of-range counts */
    return x << k;
}
```
>
> The `k >= 32` guard removes the shift-count UB, and unsigned `<<` wraps modulo $2^{32}$. The "return 0" is a design decision you must now document.

> [!question] Gate 3
>
> 
>
```c
int doubled_level(int flag) {
    int level;
    if (flag) level = 3;
    return level * 2;
}
```

> [!check]- Answer & Why  
> **Undefined** when `flag == 0`, because `level` is read without ever being assigned. Rewrite so every path assigns it:
>
> 
>
```c
int doubled_level(int flag) {
    int level = 0;               /* a deliberate default */
    if (flag) level = 3;
    return level * 2;
}
```
>
> The fix is not "any value" but a *chosen* one, and you must decide what the no-flag case means.

> [!question] Gate 4
>
> 
>
```c
int reads = 0;
int next_read(void) { reads = reads + 1; return reads; }
int span(void) { return next_read() - next_read(); }
```

> [!check]- Answer & Why  
> **Unspecified.** The two calls may run in either order, so `span()` is -1 (left first) or 1 (right first). Both are valid outcomes, but you probably want only one. Force the order with separate statements:
>
> 
>
```c
int span(void) {
    int first = next_read();
    int second = next_read();
    return first - second;       /* always -1 */
}
```

> [!question] Gate 5
>
> 
>
```c
int is_high(char c) { return c < 0; }   /* intended: "top bit set" */
```

> [!check]- Answer & Why  
> **Implementation-defined**, because whether plain `char` is signed is the compiler's choice. On a platform with unsigned `char`, `c < 0` is never true. Rewrite with an explicit type:
>
> 
>
```c
int is_high(unsigned char c) { return c > 127; }
```
>
> `unsigned char` has the same meaning on every platform, and `> 127` means "bit 7 is set".

> [!question] Spiral link (ch02.it02 and ch01.it04)  
> (a) In ch02.it02 you learned that unsigned overflow wraps. Why can't the optimizer delete `if (u + 1 < u)` for an `unsigned u` the way it deleted the signed check? (b) In the `-O2` listing, why does the caller still get the correct return value 1 even though `edi` (the argument) is never read?

> [!check]- Answer & Why  
> (a) Unsigned wraparound is *defined*, so `u + 1 < u` is genuinely true when `u == UINT_MAX`. Deleting the check would change observable behavior, which a conforming compiler may not do. Only UB provides license to assume away a case. (b) Under the System V convention, the argument arrives in `edi` and the return value is expected in `eax`. The function simply writes 1 to `eax` and returns. Whether it ever read `edi` is irrelevant to the caller.

---

### Retention Anchors

**Lean primitives**

- Four classes: defined (one outcome), implementation-defined (compiler picks and documents), unspecified (compiler picks, need not document), undefined (no requirements).
- UB is about the C source against the standard, not about what the CPU does.
- The optimizer assumes UB never happens and may use that assumption to delete code.
- Reading an uninitialized automatic variable is UB. Static-storage variables start at zero.

**Causal edges**

- Signed `+` could overflow → overflow is UB → compiler assumes it doesn't → comparisons fold to constants → your overflow check vanishes.
- `ret` and `pop` move `rsp` but erase nothing → a stale value lingers in a stack slot → an uninitialized read "works" at `-O0` → it still has no guarantee.
- The standard leaves behavior open both for hardware diversity and for optimization freedom → you must supply the guarantee.

**Refuted misconceptions**

- "It ran fine once" → one binary, one run says nothing about the source. The same source returned 0 at `-O0` and 1 at `-O2`.
- "UB means a crash" → a crash is one allowed outcome. The common ones are silent wrong answers and deleted code.

**Boundary:** a UB-free program is guaranteed correct behavior only on a conforming compiler, and defined behavior does not mean the program is bug-free.
