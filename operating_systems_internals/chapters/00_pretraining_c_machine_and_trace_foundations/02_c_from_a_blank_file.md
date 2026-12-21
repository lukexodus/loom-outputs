## C from a Blank File

### Advance Organizer

**Goal.** Start with an empty file and finish with a small C program that compiles without warnings and prints what you predicted.

**Refresher.** From ch00.it01, a byte is 8 bits, holds 256 patterns, and is written as two hexadecimal (hex) digits; you can also read code closely and edit plain text files.

**When to use this procedure.** Use it when you want to test a belief about how a computer behaves. Later in this course, small programs like these will be your experiments on the operating system.

**Setup assumed here.** You have Linux and the GCC compiler. You type commands into a **terminal**, a window where you run programs by typing their names. An `int` is 4 bytes on this setup.

> [!question] Entry Prediction  
> This program is *meant* to add the numbers 1 through 5.
>
> 
>
```c
#include <stdio.h>

int main(void) {
    int total = 0;
    for (int n = 1; n < 5; n++) {
        total = total + n;
    }
    printf("total = %d\n", total);
    return 0;
}
```
>
> 1. Will the compiler complain?
> 2. What will it print?
> 3. After answering, hide the code. Which lines could you type from memory?

> [!check]- Answer & Why
>
> 1. No. It compiles with no errors and no warnings.
> 2. It prints `total = 10`, but the intended answer is 15. The test `n < 5` stops the loop before 5 is added.
> 3. Any line you missed or mistyped shows the gap between **recognising** code and **producing** it. Reading lets the page remind you. Writing makes you supply every declaration, start value and semicolon yourself.
>
> The compiler checks whether your text is acceptable C. It does not know what you meant.

---

### Conceptual Why + Worked Example

#### 1. The compile-run cycle

You write a **source file**, which is text. A **compiler** translates it into an **executable**, a file the machine can run. Editing the source does not change the executable until you compile again.

```bash
gcc -std=c17 -Wall -Wextra -o prog prog.c
./prog
```

| Piece | Meaning | Why include it |
| --- | --- | --- |
| `gcc` | the compiler | does the translation |
| `-std=c17` | use the 2017 edition of C | keeps the language rules fixed |
| `-Wall -Wextra` | enable many useful warnings (not literally all) | reports suspicious code |
| `-o prog` | name the output `prog` | so you know what to run |
| `prog.c` | your source file | the input |
| `./prog` | run `prog` from the current folder | `./` means "here" |

A **diagnostic** is a message from the compiler. An **error** means no new executable was made. A **warning** means one was made, but something looks wrong. In this course, treat every warning as something to fix.

```mermaid
flowchart TD
    P["Write the expected output"] --> E["Edit and save prog.c"]
    E --> C["Compile with warnings on"]
    C -->|"error: no new program"| E
    C -->|"warning: program made but suspect"| E
    C -->|"no diagnostics"| R["Run ./prog"]
    R --> Q{"Output matches prediction?"}
    Q -->|"no"| E
    Q -->|"yes"| D["Evidence for this run only"]
```

You predict **first** so that the output can prove you wrong. If you look first, almost any number can seem reasonable.

#### 2. The frame and typed variables

Every program in this unit starts with this frame. Copy it exactly.

```c
#include <stdio.h>      // makes the printing command, printf, available

int main(void) {        // the program starts running inside these braces
    // your statements go here
    return 0;           // conventionally reports "finished successfully"
}
```

ch00.it03 explains the words `int main(void)` and `return`. Text after `//` is a **comment**, which the compiler ignores.

A **variable** is a named box holding a value. Its **type** fixes which values fit and how many bytes it takes. A **declaration** such as `int count = 0;` states the type, the name and the starting value.

| Type | Bytes here | Range here | Print with |
| --- | --- | --- | --- |
| `int` | 4 | −2147483648 to 2147483647 | `%d` |
| `unsigned int` | 4 | 0 to 4294967295 | `%u` (decimal), `%X` (hex) |
| `unsigned char` | 1 | 0 to 255 (`0x00` to `0xFF`) | `%u`, `%X` |

**Unsigned** means no negative values. Inside `printf`'s quoted text, each `%` code is replaced by the next listed value, and `\n` ends the line. `%02X` means hex with at least two digits, padded with zero.

The symbol `=` means **store**, not "is equal to". `total = total + n;` computes the right side and then puts the result in `total`. As an algebra equation it would force $n = 0$; as a C instruction it means "add `n` to the total".

#### 3. Conditionals and loops

A **conditional** runs statements only when a test is true:

```c
if (n % 3 == 0) {
    // runs when n divides by 3 with no remainder
} else {
    // runs otherwise; the else part is optional
}
```

`%` gives the remainder, and `/` between integers discards it: `17 / 5` is `3` and `17 % 5` is `2`. The comparisons are `==` (equal), `!=` (not equal), `<`, `<=`, `>` and `>=`.

A **loop** repeats statements. `for (start; test; step)` suits counting. `while (test)` suits repeating until something changes. `n++` means `n = n + 1`.

```mermaid
flowchart TD
    S["start: runs once"] --> T{"test true?"}
    T -->|"yes"| B["body"]
    B --> U["step"]
    U --> T
    T -->|"no"| X["continue after the loop"]
```

The test happens **before** each pass, so a loop can run zero times. A `while` loop has the same shape, with any start and step written by you.

#### 4. Complete worked example

**Task.** For 1 through 20, print each multiple of 3 in decimal and hex, then print how many there were.

**Step 1: predict.** The values are 3, 6, 9, 12, 15, 18, so the count is 6. In hex: `03 06 09 0C 0F 12`.

**Step 2: list what must be remembered.** You need the current number `n` and a running `count`.

**Step 3: choose the shape.** The range is known, so use `for`. Only some numbers qualify, so put an `if` inside.

**Step 4: type it into an empty file, `multiples.c`.**

```c
#include <stdio.h>

int main(void) {
    int count = 0;                      // nothing found yet, so start at 0
    for (int n = 1; n <= 20; n++) {     // <= because 20 is included
        if (n % 3 == 0) {               // remainder 0 means multiple of 3
            printf("%d = 0x%02X\n", n, n);  // same value, two notations
            count = count + 1;          // count only the matches
        }
    }
    printf("count = %d\n", count);      // after the loop: print once
    return 0;
}
```

`%X` is meant for unsigned values. The small non-negative numbers here print correctly.

**Step 5: compile, run and compare.**

```bash
gcc -std=c17 -Wall -Wextra -o multiples multiples.c
./multiples
```

```text
3 = 0x03
6 = 0x06
9 = 0x09
12 = 0x0C
15 = 0x0F
18 = 0x12
count = 6
```

A **trace** is a step-by-step record of values. It is how you find where a prediction and a program part ways.

| `n` | `n % 3` | Test true? | `count` afterwards |
| --- | --- | --- | --- |
| 1 | 1 | no | 0 |
| 2 | 2 | no | 0 |
| 3 | 0 | yes | 1 |
| 4 | 1 | no | 1 |
| … | … | … | … |
| 20 | 2 | no | 6 |
| 21 | (body not run) | `n <= 20` is false | loop ends |

#### 5. Reading a diagnostic

Delete the semicolon after `int count = 0` on line 4 and compile. GCC 13.3 begins:

```text
multiples.c:5:5: error: expected ',' or ';' before 'for'
```

Read it as file, line 5, column 5, severity, complaint. The mistake is on line **4**, but the compiler noticed it only on reaching line 5. Fix the **first** diagnostic and recompile, since later ones are often side effects.

---

### Faded Example

> [!question] Fill the gaps  
> **Task.** Starting at 1, keep doubling until the value is at least 5000. Report the value and the number of doublings.
>
> First write your predicted output. Then fill in the four blanks.
>
> 
>
```c
#include <stdio.h>

int main(void) {
    unsigned int size = 1;
    int doublings = 0;
    while (________) {
        size = ________;
        doublings = ________;
    }
    printf("size = %u (0x%X), doublings = %d\n", size, size, ________);
    return 0;
}
```
>
> Also write the two commands that compile and run `double.c`.

> [!check]- Answer & Why  
> The blanks, in order:
>
> 1. `size < 5000`, because a `while` test says when to **keep going**. "At least 5000" is the stopping condition, so the test is its opposite.
> 2. `size * 2`, which moves through the powers of two.
> 3. `doublings + 1`, which records one doubling per pass.
> 4. `doublings`
>
> 
>
```bash
gcc -std=c17 -Wall -Wextra -o double double.c
./double
```
>
> Output: `size = 8192 (0x2000), doublings = 13`
>
> Since $2^{12} = 4096 < 5000 \le 8192 = 2^{13}$, the loop makes 13 passes. If the target were exactly 4096, `<` would stop at 4096, while `<=` would wrongly continue to 8192.

---

### Boundary Conditions & Failure Modes

#### A clean compile is limited evidence

**Undefined behaviour** (UB) is an operation for which the C standard sets no requirement on what happens. The program might print nonsense, appear correct or stop. The compiler need not warn you.

| Case | Status | Consequence |
| --- | --- | --- |
| Reading an `int` variable declared here but never given a value | UB | no reliable prediction |
| `int` arithmetic going beyond its range (**signed overflow**) | UB | no reliable prediction |
| `/` or `%` by integer zero | UB | no reliable prediction |
| Storing 260 in an `unsigned char` | defined | stores $260 \bmod 256 = 4$ |
| `unsigned int` arithmetic going beyond its range | defined | wraps modulo $2^{32}$ |

Change `int count = 0;` to `int count;` in the worked example. With the flags above, GCC 13.3 gave **no warning**, and one run printed `count = -1848651154`. Your result may differ, and could even look correct.

Similarly, adding 1 to an `int` holding 2147483647 compiled silently and printed −2147483648 in one test. That observation is **not a rule** you may rely on.

#### Other traps

**Running a stale program.** If compilation fails, an older executable may still be there. `./prog` then runs your *previous* code. Check that compilation succeeded before reading any output.

**A loop that cannot end.** An `unsigned char` is always below 256, so this test is always true:

```c
for (unsigned char i = 0; i < 256; i++)
```

After 255, `i` becomes 0 again. GCC warns that the comparison is always true. Press Ctrl+C to stop a program that is stuck looping.

**Assignment inside a test.** `if (count = 0)` stores 0 and then treats that 0 as false. You meant `==`. With `-Wall`, GCC warns and suggests extra parentheses; here the right fix is `==`.

**Where prediction applies.** You can reason reliably about a program whose behaviour C defines, once you know the type sizes on your machine. After UB, a successful test run proves nothing about the next one.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Start from an empty file.

> [!question] Problem 1: write it  
> For the numbers 1 through 30, find the multiples of 4. Print **how many** there are and their **sum**, in decimal and hex.
>
> Write your predicted output first. Your program passes if it compiles with no diagnostics and its output matches a correct prediction.

> [!check]- Answer & Why  
> **Prediction.** The multiples are 4, 8, …, 28: seven values. Their sum is $4 \times (1+2+\dots+7) = 112 = \texttt{0x70}$.
>
> 
>
```c
#include <stdio.h>

int main(void) {
    int count = 0;
    int sum = 0;
    for (int n = 1; n <= 30; n++) {
        if (n % 4 == 0) {
            count = count + 1;
            sum = sum + n;
        }
    }
    printf("count = %d, sum = %d (0x%X)\n", count, sum, sum);
    return 0;
}
```
>
> Output: `count = 7, sum = 112 (0x70)`
>
> **Why.** Both running totals start at 0 **before** the loop. Declaring them with a start value inside the loop would reset them on every pass. Printing comes **after** the loop, so it happens once. Other correct programs are fine, such as one that steps `n` by 4 starting at 4.

> [!question] Problem 2: transfer to a new case  
> Predict the output. Then say what changes if `unsigned char` becomes `int` (with `%d` and `%X` still used to print).
>
> 
>
```c
#include <stdio.h>

int main(void) {
    unsigned char level = 240;
    int steps = 0;
    while (level > 100) {
        level = level + 5;
        steps = steps + 1;
    }
    printf("steps = %d, level = %u (0x%02X)\n", steps, level, level);
    return 0;
}
```

> [!check]- Answer & Why  
> **Output:** `steps = 4, level = 4 (0x04)`. It compiles without warnings.
>
| After pass | Arithmetic result | Stored in `level` |
| --- | --- | --- |
| 1 | 245 | 245 |
| 2 | 250 | 250 |
| 3 | 255 (`0xFF`) | 255 |
| 4 | 260 (`0x104`) | 4 (`0x04`) |
>
> One byte cannot hold 260, so the stored value is $260 \bmod 256 = 4$. Then `4 > 100` is false and the loop ends.
>
> **With `int`:** `level` only grows, so the test stays true until the addition exceeds the largest `int`. That is signed overflow, which is UB. You cannot reliably predict the output or even how the program ends. (If `%u` were kept, it would also be the wrong code for an `int` that may be negative.)
>
> Changing only the type changed a predictable program into an unpredictable one.

---

### Retention Anchors

**Decision triggers**

- About to run code? Write the expected output first.
- Counting over a known range? Use `for`. Repeating until something changes? Consider `while`.
- Choosing a type? Ask for the smallest and largest values it must hold.
- Diagnostic appeared? Fix the first one, then recompile.

**Invariants**

- Source changes take effect only after a successful compile.
- Every variable gets a value before it is read.
- A loop must do something that can make its test false.
- One byte in an `unsigned char` covers `0x00` to `0xFF`, then wraps to `0x00`.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "I can read it, so I can write it." | Test yourself from an empty file. |
| "It compiled, so it is correct." | It may compute the wrong thing, as `n < 5` did. |
| "No warnings, so no UB." | The missing start value produced no warning in our test. |
| "It worked once, so it is safe." | With UB, one good run guarantees nothing. |

**Next:** ch00.it03, Writing Functions.
