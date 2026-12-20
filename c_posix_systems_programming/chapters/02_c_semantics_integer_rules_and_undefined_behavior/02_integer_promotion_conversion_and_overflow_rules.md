## Integer Promotion, Conversion, and Overflow Rules

**Assumed platform (stated default):** x86-64 Linux with gcc, where `char` is 8 bits, `short` 16, `int` 32, `long` and `long long` 64. Every result below is for that platform.

### Advance Organizer

**Where you are.** Chapter 2 is about what C statements *mean*, as opposed to what the hardware happens to do. In ch02.it01 you learned that a function call copies each argument into the parameter, so the parameter is a separate variable with its own type. In ch00.it01 you learned that the same 32 bits can be read as a signed or an unsigned number. For example, `0xFFFFFFFF` is $-1$ in two's complement and $4294967295$ if you ignore the sign.

**The problem this unit solves.** C lets you write `a < b` or `a + b` where `a` and `b` have different types, and it never asks permission. Before the operation runs, the compiler silently rewrites the operands' types. When it does so, the answer can change. Separately, when a result does not fit its type, C treats signed and unsigned types differently. Your ch00 knowledge says "the hardware wraps." C does not promise that for signed types.

**Three ideas, in order:**

1. **Integer promotions and usual arithmetic conversions.** These are the rules for how operand types get rewritten before an operation.
2. **Signed overflow versus unsigned wraparound.** One is guaranteed and one is *undefined behavior* (UB): the C standard places no requirement at all on what the program does.
3. **Shift and division edge cases.** A short list of operations that look harmless but are also UB.

**Where it leads.** ch02.it03 explains *why* compilers are allowed to treat UB the way they do. Here you will only observe that they do.

### Entry Prediction

> [!question] Entry Prediction  
> Before running anything, write down what you expect each `printf` to print, and one sentence of reasoning for each.
>
> 
>
```c
#include <stdio.h>

int main(void) {
    int a = -1;
    unsigned int b = 1u;
    unsigned char x = 200;
    unsigned char y = 100;
    printf("%d\n", a < b);
    printf("%d\n", x + y);
    return 0;
}
```
>
> > [!check]- Answer & Why  
> > It prints `0` and then `300`.
> >
> > - **`a < b` prints 0 (false).** The operands have different signedness, so C converts the *signed* one to unsigned before comparing. $-1$ becomes $4294967295$, and $4294967295 < 1$ is false.
> > - **`x + y` prints 300, not 44.** Before arithmetic, C widens each `unsigned char` to a 32-bit `int`. The addition happens in 32 bits, so the 8-bit wrap you might expect ($300 - 256 = 44$) never occurs. It would only occur if you stored the result back into an `unsigned char`.
> >
> > If you predicted `1` for the first line, the mistake was treating the comparison as one between mathematical numbers. It is a comparison between values *after type rewriting*.

### Concrete-to-Abstract Model

#### Grounded case: the same bits, two readings

Take the 32-bit pattern `0xFFFFFFFF`.

| Read as | Value |
| --- | --- |
| `int` (two's complement) | $-1$ |
| `unsigned int` | $4294967295$ |

Converting `-1` to `unsigned int` produces the value $-1 + 2^{32} = 4294967295$. The bits are unchanged. Only the *interpretation* changes.

That matters because the compiler picks different instructions for the two interpretations. For a signed comparison, gcc emits `cmp` followed by a "less" test. For an unsigned comparison, it emits `cmp` followed by a "below" test. Abridged -O0 output, Intel syntax (exact instructions vary by gcc version):

```
; int a, int b:            a < b
mov  eax, DWORD PTR [rbp-4]
cmp  eax, DWORD PTR [rbp-8]
setl al              ; "less": true when sign flag != overflow flag

; int a, unsigned int b:   a < b
mov  eax, DWORD PTR [rbp-4]
cmp  eax, DWORD PTR [rbp-8]
setb al              ; "below": true when carry flag is set
```

The `cmp` is identical. What differs is which status flags the following instruction reads, which is exactly what you learned about RFLAGS. The C *types* decide that choice at compile time.

#### Structural model: the conversion procedure

Every binary arithmetic or comparison operator runs this procedure on its two operands before computing anything:

```mermaid
flowchart TD
  A["Binary operator sees two operands"] --> B{"Step 1 - promotion: is an operand narrower than int? (char, short)"}
  B -->|yes| C["Convert that operand to int"]
  B -->|no| D["Leave it unchanged"]
  C --> E{"Step 2: same type now?"}
  D --> E
  E -->|yes| Z["Done: compute in that type"]
  E -->|no| F{"Same signedness?"}
  F -->|yes| G["Narrower converts to the wider type"]
  F -->|no| H{"Is the unsigned operand at least as wide as the signed one?"}
  H -->|yes| I["Signed converts to unsigned: negative values gain 2^N, bits unchanged"]
  H -->|no| J["Unsigned converts to the wider signed type: value preserved"]
  G --> Z
  I --> Z
  J --> Z
```

Step 1 is called **integer promotion**. Step 2 is called the **usual arithmetic conversions**. Two clarifications:

- On our platform, "narrower than `int`" means `char`, `short`, and their signed and unsigned forms. All of their values fit in a 32-bit `int`, so promotion always targets `int`.
- The wider-versus-narrower ladder is `int` < `long` < `long long`. At equal width, unsigned wins. The "no" branch of the last diamond fires for cases like `long` versus `unsigned int`, where the 64-bit signed type can hold every 32-bit unsigned value.

#### The invariant

> **Every operand gets a type before the operation gets a value. The result's type then decides what overflow means.**

| Situation | Guarantee |
| --- | --- |
| Any value converted *to an unsigned type* | Reduced modulo $2^N$. Always defined. |
| Unsigned arithmetic result does not fit | Wraps modulo $2^N$. Always defined. |
| Out-of-range value converted *to a signed type* | The compiler picks the result. gcc wraps, but you should not depend on it. |
| Signed arithmetic result does not fit | **Undefined behavior.** |

The last row is where your hardware intuition from ch00 stops applying.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: trace `-1 < 1u`

| Step | What happens | Causal reason |
| --- | --- | --- |
| 1 | Types: `-1` is `int`, `1u` is `unsigned int`. | The `u` suffix makes the literal unsigned. |
| 2 | Promotion: nothing happens. | Both are already `int` width or wider. |
| 3 | Types differ, signedness differs. The unsigned operand is at least as wide as the signed one. | This is the "yes" branch of the last diamond. |
| 4 | `-1` converts to $-1 + 2^{32} = 4294967295$, bit pattern `0xFFFFFFFF`. | Conversion to unsigned is modulo $2^{32}$. |
| 5 | Compare $4294967295 < 1$ using the unsigned test (`setb`). | The result type is now `unsigned int`. |
| 6 | Result: false, printed as `0`. | A comparison's result is an `int`, 0 or 1. |

Verify it, and also see the rule's "other branch":

```c
#include <stdio.h>

int main(void) {
    int a = -1;
    unsigned int b = 1u;
    printf("a < b             -> %d\n", a < b);
    printf("(long long)a < b  -> %d\n", (long long)a < b);
    return 0;
}
```

Compile with `gcc cmp.c -o cmp` and run it. The second line prints `1`. When `a` is cast to `long long`, the 64-bit signed type can hold every `unsigned int` value, so `b` converts *up* to `long long`, the value $1$ is preserved, and $-1 < 1$ is true.

#### Worked Example 2: promotion hides an 8-bit wrap

```c
unsigned char x = 200, y = 100;
printf("%d\n", x + y);                 /* 300 */
printf("%d\n", (unsigned char)(x + y)); /* 44  */
printf("%d\n", (int)sizeof(x + y));    /* 4   */
```

1. `x` and `y` are narrower than `int`, so each is promoted to `int` (values 200 and 100, unchanged).
2. The addition runs in `int`. $300$ fits, so nothing wraps. `sizeof(x + y)` is 4, which shows that the *expression's type* is `int`.
3. The explicit `(unsigned char)` cast converts to an unsigned type, so the value is reduced mod 256: $300 - 256 = 44$.

Promotion is done *for* you before arithmetic. The narrow type only reappears if you convert back.

#### Worked Example 3: `INT_MAX + 1` at -O0 and -O2

This is the key experiment. Save it as `ov.c`. The `noinline` attribute is a gcc-specific request to keep the function body from being pasted into `main`, so we can see its own code.

```c
#include <limits.h>
#include <stdio.h>

__attribute__((noinline))
int plus_one_is_bigger(int x) {
    return x + 1 > x;
}

int main(void) {
    printf("%d\n", plus_one_is_bigger(INT_MAX));
    return 0;
}
```

Run `gcc -O0 ov.c -o ov0 && ./ov0` and then `gcc -O2 ov.c -o ov2 && ./ov2`. Then look at the assembly with `gcc -O0 -S -masm=intel ov.c` and again with `-O2`.

Typical results with current gcc on x86-64 (the C-level outputs are what recent gcc releases usually produce [Inference]; exact assembly varies by version):

| Build | Output | Function body (abridged) |
| --- | --- | --- |
| -O0 | `0` | `add eax, 1` then a compare of the sum against `x` |
| -O2 | `1` | `mov eax, 1` then `ret` |

**Trace the -O0 build.** By the System V convention (ch01.it04), `x` arrives in `edi`. `add eax, 1` on `0x7FFFFFFF` produces `0x80000000`, which is $-2^{31}$, and the hardware sets the overflow flag exactly as in ch00. The compare asks whether $-2147483648 > 2147483647$, so the answer is false and the function returns 0. The hardware wrapped.

**Trace the -O2 build.** The function is just "return 1." The compiler never computed the sum at all.

Both outputs are permitted, because the C standard places no requirement on what `INT_MAX + 1` does. The compiler took a freedom the rule grants. *Why* it makes that particular choice is the subject of ch02.it03. For now, the fact to keep is that **the two builds of the same source disagree**, so the program has no single meaning.

#### Worked Example 4: division and shift edge cases

First, the guaranteed behavior. Since C99, integer division **truncates toward zero**, and the remainder is whatever makes the identity true. Rearranging $a = (a/b)\cdot b + a\%b$ gives $a\%b = a - (a/b)\cdot b$:

```c
printf("%d %d\n", -7 / 2, -7 % 2);  /* -3 -1 : (-3)*2 + (-1) = -7 */
printf("%u\n", 1u << 31);           /* 2147483648 */
printf("%d\n", -8 >> 1);            /* gcc: -4 (sign bit copied) */
```

Now the UB list:

| Expression (32-bit `int`) | Status | Why |
| --- | --- | --- |
| `x / 0`, `x % 0` | UB | There is no quotient. The x86 `idiv` instruction raises a fault, and the program is killed (`echo $?` typically shows 136, which is 128 + signal 8). |
| `INT_MIN / -1` | UB | The true answer, $+2^{31}$, does not fit in `int`. `idiv` faults here too. |
| `1 << 32` | UB | The shift count must be at least 0 and *less than* the width (32). |
| `1 << -1` | UB | Negative shift count. |
| `1 << 31` | UB | $2^{31}$ does not fit in signed `int`. Write `1u << 31` instead. |
| `-8 >> 1` | gcc gives $-4$ | The standard lets each compiler choose. gcc copies the sign bit. Avoid relying on it in code meant to be portable. |

The hardware `shl` instruction masks the count to 5 bits for 32-bit operands, so hardware `1 << 32` gives 1. C calls it UB anyway. This is the same lesson as Example 3: **what the hardware does is not what C promises.**

#### Faded Practice

> [!question] Faded Step 1: finish the trace  
> Given `short s = -5; unsigned int u = 3u;`, evaluate `s < u`. Steps 1 and 2 are filled in. You supply steps 3 and 4.
>
> 1. `s` is a `short`, narrower than `int`, so it is promoted to `int` with value $-5$.
> 2. Now `int` meets `unsigned int`: different signedness, and the unsigned operand is at least as wide.
> 3. *(you)* What does $-5$ convert to, and in what type is the comparison made?
> 4. *(you)* What is the result?
>
> > [!check]- Answer & Why  
> > 3. $-5$ converts to $-5 + 2^{32} = 4294967291$, and the comparison is made in `unsigned int`.  
> > 4. $4294967291 < 3$ is false, so the result is `0`.
> >
> > The negative value does not "stay negative." It has become a huge positive number with the same bits. The same effect explains the classic bug `for (unsigned i = 5; i >= 0; i--)`, which never ends, because an unsigned `i` is always at least 0 and wraps from 0 to $4294967295$.

> [!question] Faded Step 2: classify  
> For each expression on our platform, write **defined** (and its value) or **UB**: (a) `UINT_MAX + 1u` (b) `INT_MAX + 1` (c) `7 / 0` (d) `-7 / 2` (e) `1 << 32` (f) `1u << 31`.
>
> > [!check]- Answer & Why
> >
> > - (a) **Defined: 0.** Unsigned arithmetic wraps modulo $2^{32}$, and the standard guarantees it.
> > - (b) **UB.** Signed result does not fit in `int`.
> > - (c) **UB.** Division by zero.
> > - (d) **Defined: $-3$.** Division truncates toward zero.
> > - (e) **UB.** The shift count 32 is not less than the width 32.
> > - (f) **Defined: 2147483648.** The result is unsigned, so it is reduced mod $2^{32}$ and $2^{31}$ fits.
> >
> > Notice the pattern. The same bit-level operation is guaranteed for unsigned types and UB for signed ones.

#### Misconception Repair

**Misconception 1: "Signed overflow in C just wraps, like the hardware."**  
*Refutation:* Worked Example 3 ran one source file and got `0` at -O0 and `1` at -O2. If C promised hardware wrapping, both builds would print `0`. The CPU's `add` does wrap and set the overflow flag. But the C language makes no such promise, so the compiler is free to produce code that never performs the addition. The fix is never to *cause* the overflow, which you will do in the exit check.

**Misconception 2: "Comparing signed and unsigned values compares them as mathematical numbers."**  
*Refutation:* Worked Example 1 showed `-1 < 1u` is false. C compares *converted* values, not the numbers you had in mind. The safe habits are to avoid mixing signedness and to cast deliberately when you must mix.

**Boundary conditions for this unit's model:**

- The promotion rule applies to types narrower than `int`. Types `int` and wider are never promoted.
- "Unsigned wraps" is guaranteed only for unsigned arithmetic. `unsigned short * unsigned short` is *signed* `int` arithmetic after promotion, so it can overflow into UB.
- gcc has a flag, `-fwrapv`, that promises wrapping for signed overflow. It is a compiler-specific opt-in, not the language, so portable code cannot assume it.

### Exit Check (Production & Transfer)

> [!question] Exit 1: causal explanation and transfer  
> A programmer writes a "result is too small" test for two `int` values: `if (a + b < a) { /* overflow */ }`. Separately, another programmer computes a 16-bit product:
>
> 
>
```c
unsigned short p = 65535, q = 65535;
printf("%u\n", p * q);
```
>
> (a) Explain why the first test is wrong for `int` but correct if `a` and `b` are `unsigned int`. (b) Is the `p * q` expression defined? Explain with types, and give a fix that prints `4294836225`.
>
> > [!check]- Answer & Why  
> > (a) For `int`, the addition `a + b` itself is the UB, and the compiler may delete the test, as in Worked Example 3. For `unsigned int`, the sum wraps by a guaranteed rule. If it wrapped, the result is smaller than `a`, so the test correctly detects it.
> >
> > (b) **Not defined.** Both `unsigned short` operands are promoted to `int` (Step 1), so the multiplication is signed `int` arithmetic. The true product, $4294836225$, exceeds `INT_MAX` ($2147483647$), which is signed overflow. A fix: `(unsigned int)p * q`. The cast makes one operand `unsigned int`, the other converts to match, and the product $4294836225$ fits in `unsigned int` (max $4294967295$). Print with `%u`.

> [!question] Exit 2: unaided gate, six predictions  
> Write a program with these declarations, predict all six outputs *before* running, then compile and compare.
>
> 
>
```c
signed char sc = -1;   unsigned char uc = 200;
short s = -5;          int i = -4;
unsigned int u = 3u;   long l = -1L;
unsigned long ul = 1ul;
```
>
> 1. `printf("%d\n", uc + uc);`
> 2. `printf("%d\n", sc < 0u);`
> 3. `printf("%u\n", i / 2u);`
> 4. `printf("%d\n", l < u);`
> 5. `printf("%d\n", l < ul);`
> 6. `printf("%u\n", s * u);`
>
> > [!check]- Answer & Why
> >
> > 1. **`400`.** Both operands are promoted to `int`, and 400 fits.
> > 2. **`0`.** `sc` promotes to `int` $-1$, then meets `unsigned int` and becomes $4294967295$, which is not less than 0.
> > 3. **`2147483646`.** `i` converts to $4294967292$, and $4294967292 / 2 = 2147483646$, in `unsigned int`.
> > 4. **`1`.** 64-bit signed `long` holds every `unsigned int` value, so `u` converts up to `long` and $-1 < 3$.
> > 5. **`0`.** `long` and `unsigned long` have equal width, so unsigned wins. $-1$ becomes $2^{64}-1$, which is not less than 1.
> > 6. **`4294967281`.** `s` promotes to `int` $-5$, then converts to $4294967291$. The product $3 \times 4294967291$ wraps modulo $2^{32}$ to $2^{32} - 15 = 4294967281$.
> >
> > If any missed, find the row of the diagram you misapplied. Misses on 2, 3, and 6 usually mean forgetting that the signed operand *converts to unsigned*. Misses on 4 and 5 usually mean confusing "wider signed wins" with "equal width, unsigned wins."

> [!question] Exit 3: write from a blank file  
> In a new file `safe_add.c`, write `int add_would_overflow(int a, int b)` that returns `1` if `a + b` is not representable in `int` and `0` otherwise. It must **never perform an overflowing addition**, even while testing. Use a hint from algebra: rearrange "$a + b > \text{INT\_MAX}$" so no addition appears. Then write `main` to test these cases and print the results: `INT_MAX + 1`, `INT_MIN + (-1)`, `5 + 7`, `INT_MAX + 0`, `INT_MIN + INT_MAX`. Expected: `1 1 0 0 0`.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > #include <limits.h>
> > #include <stdio.h>
> >
> > int add_would_overflow(int a, int b) {
> >     if (b > 0 && a > INT_MAX - b) return 1;
> >     if (b < 0 && a < INT_MIN - b) return 1;
> >     return 0;
> > }
> >
> > int main(void) {
> >     printf("%d\n", add_would_overflow(INT_MAX, 1));
> >     printf("%d\n", add_would_overflow(INT_MIN, -1));
> >     printf("%d\n", add_would_overflow(5, 7));
> >     printf("%d\n", add_would_overflow(INT_MAX, 0));
> >     printf("%d\n", add_would_overflow(INT_MIN, INT_MAX));
> >     return 0;
> > }
> > ```
> >
> > **Why it is safe.** The condition $a + b > \text{INT\_MAX}$ rearranges to $a > \text{INT\_MAX} - b$. When $b > 0$, `INT_MAX - b` lies between 0 and `INT_MAX`, so it cannot overflow. When $b < 0$, `INT_MIN - b` is `INT_MIN + |b|`, which stays inside the range. The test therefore only ever computes values that fit. Check it with `gcc -O0` and `gcc -O2`: the output must be identical, which the broken `a + b < a` test cannot promise.
> >
> > **Alternative:** compute `(long long)a + b` (64-bit holds any sum of two 32-bit values exactly) and compare against `INT_MIN` and `INT_MAX`. That also works on this platform.

### Retention Anchors

**Core primitives**

- **Integer promotion:** operands narrower than `int` become `int` before arithmetic or comparison.
- **Usual arithmetic conversions:** after promotion, differing types are reconciled by the diagram in this unit. The wider type wins, and at equal width unsigned wins. Wider signed beats narrower unsigned.
- **Conversion to unsigned:** value modulo $2^N$, same bits. This is always defined.
- **Unsigned wraparound:** guaranteed, defined behavior.
- **Signed overflow:** undefined behavior. The standard places no requirement on the program.
- **Division and shifts:** division by zero, `INT_MIN / -1`, shift counts outside $[0, \text{width})$, and left-shifting into the sign bit are all UB.

**Causal edges**

- The operand *types* decide which conversion happens, and the converted type decides which flags (`setl` versus `setb`) the comparison reads.
- Promotion to `int` is why `unsigned short * unsigned short` can reach signed overflow.
- The hardware wrapping you saw in ch00 is true of the CPU, not of C. That is why `-O0` and `-O2` may disagree.
- A safe signed check must be algebraically rearranged so the overflowing addition never executes.

**Boundary conditions**

- Everything here assumes x86-64 Linux, gcc, 32-bit `int`. Widths differ elsewhere.
- Wrap-on-overflow is guaranteed for *unsigned* types only, and only for types at least as wide as `int` after promotion.
- gcc's `-fwrapv` makes signed overflow wrap, but only on compilers that support it, so portable code cannot rely on it.
- Out-of-range conversion to a signed type and right shift of a negative value are results the compiler chooses. gcc's choices are documented, but they are not language guarantees.
- *Why* compilers exploit UB the way -O2 did is deliberately left for ch02.it03.
