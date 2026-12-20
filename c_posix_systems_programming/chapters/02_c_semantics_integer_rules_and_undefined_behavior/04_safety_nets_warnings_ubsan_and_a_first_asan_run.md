## Safety Nets: Warnings, UBSan, and a First ASan Run

### Advance Organizer

**Goal.** By the end of this unit you can:

- compile C with the compiler's warnings turned up and read each one;
- build a second, *instrumented* copy of a program that reports undefined behavior while it runs;
- read the first lines of a sanitizer report and say exactly where, and why, the program went wrong;
- say what a **clean** run does and does not tell you.

**Two refreshers.**

- *ch02.it03:* undefined behavior (UB) is a contract. The optimizer assumes your program never triggers it, so once it happens, the language promises nothing about what follows.
- *ch00.it03:* you build with a shell command or a Makefile, the four compile stages (preprocess, compile, assemble, link) run in order, and `$?` holds the exit status of the last command.

**Terms we need, defined once:**

- **Diagnostic:** any message the compiler prints about your source. A *warning* lets the build finish. An *error* stops it.
- **Static vs dynamic:** static checking reads the program text without running it. Dynamic checking watches the program while it runs.
- **Sanitizer:** extra checking code the compiler inserts into *your* program (this insertion is called *instrumentation*), plus a small library that prints a report when a check fails.

**When this procedure applies.** Every time you write or change C in this course. The compile step is the cheapest bug-finder you have. The sanitized run is the second cheapest.

```mermaid
flowchart LR
  A["first.c<br/>(source text)"] --> B["gcc -Wall -Wextra<br/>static: reads text, runs nothing"]
  B --> C["warnings<br/>(printed at build time)"]
  B --> D["instrumented executable<br/>(check code inserted)"]
  D --> E["you run it<br/>only executed operations are checked"]
  E --> F["runtime report<br/>(printed while running)"]
```

The diagram shows two moments in time, build time and run time. A bug can slip past either one, and the rest of the unit follows that idea.

---

### Entry Prediction

Here is a complete program:

```c
#include <limits.h>
#include <stdio.h>

int add_one(int n) {
    return n + 1;
}

int main(void) {
    printf("%d\n", add_one(INT_MAX));
    return 0;
}
```

`INT_MAX` is the largest `int`, 2147483647 on this platform. You compile with `gcc -Wall -Wextra add.c -o add`.

> [!question] Entry Prediction  
> Commit to answers before opening the key:
>
> 1. Does gcc print any warning about the line `return n + 1;`?
> 2. What do you expect `./add` to print, and would you bet on it?
> 3. If you add `-fsanitize=undefined` and rebuild, what changes?

> [!check]- Answer & Why
>
> 1. **No warning.** Warnings come from reading the source text. Inside `add_one`, the compiler cannot know that `n` will be `INT_MAX`, and `n + 1` is perfectly legal for most values of `n`. The bug exists only for *some inputs*, and the compiler never ran the program.
> 2. On x86-64 you will most likely see `-2147483648`, because the hardware add wraps around (fixed-width wraparound, from earlier units). But signed overflow is UB (ch02.it02), so the language promised nothing. Don't bet on it.
> 3. The program still runs, but it now prints a `runtime error: signed integer overflow` line naming the file, line, column, and the actual operand values. The sanitizer checks the *real* values while the program executes.
>
> This is the unit in miniature: **warnings see text, sanitizers see executions.**

---

### Conceptual Why + Worked Example

#### Why these tools work

**Warnings (`-Wall -Wextra`).** The compiler already analyzes your code in order to translate it, and warnings are a report of suspicious patterns it noticed along the way. Despite the name, `-Wall` does not mean "all warnings". It is a conventional bundle, and `-Wextra` adds more. Both are free, so always use both.

**UBSan.** For each operation that can be UB, such as signed `+`, `-`, `*`, shifts, and division, the compiler inserts a check that the operation is legal for the values it actually receives. For signed addition on x86-64, the check is typically the `add` followed by a conditional jump on the **overflow flag** (`jo`) *[Inference: the exact instructions vary by gcc version; verify with `gcc -S -fsanitize=undefined`]*. That is the same status flag you met in the architecture chapters. A passing check costs a few instructions. A failing one calls a function that prints the report.

**ASan.** AddressSanitizer is the same idea applied to memory use. The compiler adds checks around the program's memory accesses, and a runtime library keeps bookkeeping about which memory the program may touch. Its main catches (bad accesses to memory you will learn to hold in variables) need tools from chapter 3, so today you learn the plumbing: how to switch it on, how to read the top of a report, and what its silence means.

| Tool | Works at | Sees | Silent when |
| --- | --- | --- | --- |
| `-Wall -Wextra` | build time | source text patterns | the problem depends on runtime values |
| UBSan | run time | each risky operation that executes | the operation never runs, or runs with harmless values |
| ASan | run time | memory use that executes | no bad access executes |

#### Worked example, step by step

Save this as `first.c`. Line numbers are part of the lesson.

```c
 1  #include <limits.h>
 2  #include <stdio.h>
 3
 4  int add_one(int n) {
 5      return n + 1;
 6  }
 7
 8  int shift_up(int bits, int spare) {
 9      return 1 << bits;
10  }
11
12  int main(void) {
13      long wide = 5000000000L;
14      unsigned int limit = 3;
15      int count = -1;
16      if (count < limit) {
17          printf("count is below limit\n");
18      }
19      printf("%d\n", wide);
20      printf("%d\n", add_one(INT_MAX));
21      printf("%d\n", shift_up(32, 0));
22      return 0;
23  }
```

**Step 1: Compile with warnings only.** *Rationale: warnings are free and cost nothing at run time, so read them before running anything.*

```
gcc -Wall -Wextra -g first.c -o first
```

Expected diagnostics (your column numbers may differ by a character or two, so trust line numbers first):

```
first.c:8:28: warning: unused parameter 'spare' [-Wunused-parameter]
first.c:16:15: warning: comparison of integer expressions of different signedness: 'int' and 'unsigned int' [-Wsign-compare]
first.c:19:14: warning: format '%d' expects argument of type 'int', but argument 2 has type 'long int' [-Wformat=]
```

Every diagnostic has the shape `file:line:column: severity: message [flag-that-caused-it]`. The bracketed flag is handy because you can search for it.

**Step 2: Read each warning as a clue.**

| Warning | What it is telling you |
| --- | --- |
| `unused parameter 'spare'` | Harmless here, but `-Wextra` flags it because an ignored parameter is often a forgotten one. |
| `sign-compare` (line 16) | A **real bug**. In `count < limit`, the usual arithmetic conversions turn `-1` into an `unsigned int`, which is 4294967295. That is not less than 3, so the `if` body never runs. |
| `format '%d'` (line 19) | `%d` promises an `int`, but you passed a 64-bit `long`. That is UB. |

Notice what is **missing**: no warning for line 5 (overflow) or line 9 (shift). Those bugs depend on values, and the compiler only saw text. **No warnings does not mean no bugs.**

**Step 3: Run the warning-only build.**

```
./first
705032704
-2147483648
1
```

- `count is below limit` never printed, which is the sign-compare bug at work.
- `705032704` is `5000000000` with only its low 32 bits kept (5000000000 − 4294967296). The `printf` read half the value.
- The last two lines "worked" by accident of the hardware. The language promised nothing.

**Step 4: Rebuild with sanitizers.** *Rationale: the same source, plus instrumentation. `-g` records line numbers so reports can name them. `-O0` keeps the compiled code close to your source.*

```
gcc -Wall -Wextra -g -O0 -fsanitize=address,undefined first.c -o first_san
./first_san
```

The same three warnings print again, because warnings come from the compile step. Then the run:

```
705032704
first.c:5:14: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
-2147483648
first.c:9:14: runtime error: shift exponent 32 is too large for 32-bit type 'int'
1
```

**Step 5: Read one UBSan report field by field.**

`first.c:5:14: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'`

| Piece | Meaning |
| --- | --- |
| `first.c:5:14` | File, line, column of the offending operation. Open line 5 first. |
| `runtime error` | It happened *while running*, with real values. |
| `signed integer overflow` | The category. Match it to the rules from ch02.it02. |
| `2147483647 + 1` | The **actual operands**. This tells you which call caused it. |
| `type 'int'` | The type whose range was exceeded. |

By default UBSan **prints and keeps going**. That is why the program continued and printed values. After UB, those later outputs are not trustworthy. For debugging we want to stop at the first report, which is the one to fix first.

**Step 6: Make UBSan stop at the first report, and bake it into a Makefile.**

```make
CC    = gcc
WARN  = -Wall -Wextra
SAN   = -fsanitize=address,undefined -fno-sanitize-recover=undefined
DEBUG = -g -O0 -fno-omit-frame-pointer

.PHONY: debug clean

debug: first.c
	$(CC) $(WARN) $(SAN) $(DEBUG) first.c -o first_debug

clean:
	rm -f first_debug
```

Recipe lines must start with a real Tab character. `-fno-sanitize-recover=undefined` makes the first UBSan report fatal. `-fno-omit-frame-pointer` keeps stack frames easy for the tool to walk. Because the Makefile compiles and links in one command, the sanitizer flags reach both of those stages. A sanitizer flag given only to the compile step can cause a link error.

**Step 7: A first ASan report.** `first.c` gave ASan nothing to say, since nothing in it misuses memory. Here is a program that does misuse it, using only things you already know:

```c
#include <stdio.h>

int depth(int n) {
    return depth(n + 1) + 1;
}

int main(void) {
    printf("%d\n", depth(0));
    return 0;
}
```

`depth` is **recursive**: it calls itself. Every call pushes a return address and a new frame onto the stack (`call`, `rsp`, frame layout). Nothing ever returns, so the stack keeps growing toward lower addresses until it hits the operating system's limit (see yours with `ulimit -s`).

Without ASan, you get only:

```
Segmentation fault (core dumped)
```

and `echo $?` prints `139` (128 + signal 11).

With ASan (`gcc -Wall -Wextra -g -O0 -fsanitize=address deep.c -o deep`), newer gcc versions also warn at build time about `infinite recursion`. The run prints something shaped like this *(illustrative: addresses change every run, and layout varies slightly by version)*:

```
AddressSanitizer:DEADLYSIGNAL
=================================================================
==4242==ERROR: AddressSanitizer: stack-overflow on address 0x7ffd5e3f8ff8 (pc 0x55d1c0a3b2c1 bp 0x7ffd5e3f9000 sp 0x7ffd5e3f9000 T0)
    #0 0x55d1c0a3b2c1 in depth deep.c:4
    #1 0x55d1c0a3b2e4 in depth deep.c:4
    #2 0x55d1c0a3b2e4 in depth deep.c:4
    ...
SUMMARY: AddressSanitizer: stack-overflow deep.c:4 in depth
```

Read it top to bottom:

- `ERROR: AddressSanitizer: stack-overflow`: the **category**, the equivalent of "signed integer overflow".
- `on address 0x7ffd...`: the byte address the program tried to touch, just past the end of the stack space it was allowed.
- `pc`, `sp`, `bp`: the program counter, stack pointer, and frame base when it happened. Here `sp` is right at the edge.
- `#0`, `#1`, `#2 ... in depth deep.c:4`: the **call chain**, innermost call first. Frame `#0` is where it died. The same function repeated at the same line is the signature of runaway recursion.
- `SUMMARY`: one line to copy into a search or a bug report.

Compared with the bare "Segmentation fault", ASan names the function and the line. `echo $?` now prints `1`, ASan's default exit status after a report.

---

### Faded Example

Here is a new file, `avg.c`, built with the `debug`-style flags but with UBSan left in its default keep-going mode:

```c
 1  #include <stdio.h>
 2
 3  int average(int total, int count) {
 4      return total / count;
 5  }
 6
 7  int scale(int value, int factor) {
 8      return value * factor;
 9  }
10
11  int main(void) {
12      int sum = scale(100000, 100000);
13      printf("sum = %d\n", sum);
14      printf("avg = %d\n", average(sum, 0));
15      return 0;
16  }
```

```
avg.c:8:18: runtime error: signed integer overflow: 100000 * 100000 cannot be represented in type 'int'
sum = 1410065408
avg.c:4:18: runtime error: division by zero
Floating point exception (core dumped)
```

Step 1 is done for you: the first report says `avg.c:8:18`, so open line 8, where `value * factor` is the operation.

> [!question]  
> Complete steps 2 to 5:  
> 2. **Overflow:** Why is `100000 * 100000` out of range for `int`? Name the rule from ch02.it02.  
> 3. **Continuing:** The program printed `sum = 1410065408` even after a report. Why did it keep running, and should you trust that number?  
> 4. **Crash:** After the division report, `avg =` never printed and the shell said `Floating point exception`. Why, and what does `$?` show?  
> 5. **Fix:** Propose one change for each bug that removes the UB. Do not just "avoid those inputs".

> [!check]- Answer & Why  
> 2. The true product is 10,000,000,000, larger than the largest `int` (2,147,483,647). **Signed overflow is UB**, unlike unsigned wraparound, which is defined.  
> 3. UBSan's default is to print and continue. The number is just the low 32 bits of the true product (10,000,000,000 − 2 × 4,294,967,296 = 1,410,065,408), which is hardware wraparound, not a language guarantee. **Do not trust it.** Everything after the first report is downstream of UB, which is why you fix the *first* report first.  
> 4. After the report, execution continued into the CPU's divide instruction, which raises a hardware fault on division by zero. The OS turned that into signal 8 (SIGFPE), and the shell printed the message. `$?` is `136` (128 + 8). With `-fno-sanitize-recover=undefined`, UBSan itself would have exited right after printing the report, with status `1`.  
> 5. **Overflow:** compute in a wider type, e.g. `long long` for `value`, `factor`, and the return type (and print with `%lld`). 10,000,000,000 fits easily. **Division:** guard the case: `if (count == 0) { return 0; }` (or whatever "no average" means for your program) before dividing. The fix goes at the operation that is illegal for some values, not at the one call that exposed it.

---

### Boundary Conditions & Failure Modes

**Refuting two misconceptions with evidence.**

*"No warnings means no bugs."* In `first.c`, gcc said nothing about lines 5 and 9, and both are UB. Warnings are pattern matching on text. They also depend on build settings. Some flow-based warnings (for example, a variable read before it has a value) are caught more reliably when the optimizer is on than at `-O0`, and this varies by gcc version *[Inference]*. Treat a clean compile as "no *recognizable* problems".

*"A clean sanitizer run proves there is no UB."* Change `main` in `first.c` to call only `add_one(7)` and `shift_up(3, 0)`, and rebuild with sanitizers:

```
$ ./first_san
705032704
8
8
```

(no reports, apart from the format issue from line 19, which UBSan does not check). Both functions are still defective, but this run exercised only legal values, and a check that never sees a bad value never fires. **Sanitizers report only on paths that actually executed with the values that actually occurred.** A clean run is *evidence*, not *proof*.

**Failure modes.**

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A `.c` file is compiled without the flags | Its operations have no inserted checks, so it is invisible to UBSan | Pass flags to every compile, in one shared variable |
| Linking without `-fsanitize=...` | Link error about missing sanitizer functions | Keep compile and link in one command, or pass the flag to both |
| Falling off the end of a function that returns a value | `-Wreturn-type` warns, but UBSan's return check exists only for C++, so it stays silent in C | Read the warning. The right tool differs per bug |
| Reading about a sanitizer's cost | Sanitized builds are slower and larger, and addresses and timing change | Use them for debugging and testing, not for shipped builds or performance measurements |
| Combining tools | ASan does not run under Valgrind at the same time | Use one per run |
| `cannot find -lasan` or `-lubsan` at link | The sanitizer runtime library is not installed | Install your distribution's gcc sanitizer runtime package |
| Every ASan binary dies at startup, even an empty `main` | A known mismatch between some kernel and toolchain versions | Update gcc or search the ASan startup failure for your distribution |

---

### Exit Check (Unassisted Problem & Transfer)

**Part 1: Unassisted problem.** Without looking back, write a `Makefile` from a blank file with a `debug` target that builds `gate.c` into `gate_debug` using warnings, ASan, UBSan (fatal on first report), debug info, and no optimization. Then use it to find and fix **three** seeded bugs. Type this file yourself:

```c
 1  #include <stdio.h>
 2
 3  int sign(int x) {
 4      if (x > 0) {
 5          return 1;
 6      }
 7      if (x < 0) {
 8          return -1;
 9      }
10  }
11
12  int factorial(int n) {
13      int result = 1;
14      for (int i = 2; i <= n; i++) {
15          result *= i;
16      }
17      return result;
18  }
19
20  int top_bit_mask(int width) {
21      return 1 << (width - 1);
22  }
23
24  int main(void) {
25      printf("sign(0) = %d\n", sign(0));
26      printf("13! = %d\n", factorial(13));
27      printf("mask = %d\n", top_bit_mask(0));
28      return 0;
29  }
```

> [!question]
>
> 1. Write the Makefile.
> 2. Run `make debug` and then `./gate_debug`. For each of the three bugs, state: which tool found it (or which stage), the first line of its message, the rule it breaks, and your fix.
> 3. After all three fixes, you get a clean run. What exactly have you established?

> [!check]- Answer & Why  
> **Makefile** (recipe line starts with a Tab):
>
> 
>
```make
CC    = gcc
WARN  = -Wall -Wextra
SAN   = -fsanitize=address,undefined -fno-sanitize-recover=undefined
DEBUG = -g -O0 -fno-omit-frame-pointer

.PHONY: debug clean

debug: gate.c
	$(CC) $(WARN) $(SAN) $(DEBUG) gate.c -o gate_debug

clean:
	rm -f gate_debug
```
>
> **Bug 1, found at build time (warning):** `gate.c:10:1: warning: control reaches end of non-void function [-Wreturn-type]`. When `x` is 0, `sign` falls off its end without returning a value, and using that value is UB. At run time `sign(0)` prints an arbitrary `int`, and UBSan cannot see it in C. Fix: add `return 0;` as the last statement.
>
> **Bug 2, found by UBSan at run time:** `gate.c:15:16: runtime error: signed integer overflow: 479001600 * 13 cannot be represented in type 'int'`. 13! = 6,227,020,800 exceeds the `int` range, and signed overflow is UB. Because the build is fatal-on-first-report, the program stops here. Fix: use `long long` for `result` and the return type, and print with `%lld`.
>
> **Bug 3, found by UBSan on the next run:** `gate.c:21:14: runtime error: shift exponent -1 is negative`. `width` is 0, so `width - 1` is −1, and shifting by a negative amount is UB. Fix: guard the input, e.g. `if (width < 1 || width > 31) { return 0; }`, before the shift.
>
> **What the clean run establishes:** these three calls, `sign(0)`, `factorial(13)`, and `top_bit_mask(0)`, executed with no warnings and no reports. It does **not** show `factorial(25)` or `top_bit_mask(40)` are safe. Those paths never ran. Clean is evidence, not proof.

**Part 2: Transfer.** A teammate writes this and reports, "Tests pass with sanitizers on, so it's safe":

```c
int midpoint(int a, int b) {
    return (a + b) / 2;
}
```

Their tests call it with values like `(2, 8)`, `(0, 10)`, and `(-4, 4)`.

> [!question]
>
> 1. What is the bug, and why did the sanitizers stay quiet?
> 2. Name one test input that would make UBSan fire.
> 3. Give a safer expression for the case `a <= b`.

> [!check]- Answer & Why
>
> 1. `a + b` is a signed addition, and it overflows when both values are large, which is UB. The sanitizers were quiet because **every tested sum fit in an `int`**, so the inserted check never saw a bad value. The bug lives on a path no test took.
> 2. `midpoint(2000000000, 2100000000)` (sum 4.1 billion), or `midpoint(INT_MAX, INT_MAX)`. Any pair whose true sum exceeds 2,147,483,647 triggers `signed integer overflow`.
> 3. `a + (b - a) / 2`. When `a <= b`, `b - a` is non-negative and no larger than `INT_MAX` minus a negative or zero number, so the subtraction stays representable for the ordinary case of both values being non-negative. Be careful, though: it can still overflow if `a` is very negative and `b` is very positive. The deeper lesson is to add **boundary tests** (`INT_MAX`, `INT_MIN`, 0, 1, −1) so that sanitizers get the chance to look at the dangerous values.

---

### Retention Anchors

**Decision triggers**

| When you... | Do this |
| --- | --- |
| finish typing a function | Compile with `-Wall -Wextra` and read *every* diagnostic before running |
| run or test your program | Use the `debug` (sanitize) build, not a plain one |
| see several reports | Fix the **first** one and rebuild. Later output is downstream of UB |
| see a bare `Segmentation fault` | Rebuild with ASan to get the function and line |
| get a clean run | Say "no problems on these inputs", then add boundary inputs |

**Invariants**

- Warnings read text at build time. Sanitizers watch execution at run time. Neither sees the other's blind spots.
- A sanitizer can only judge operations that *executed*, with the values they *received*.
- Every compile and every link step needs the same sanitizer flags.
- Anything printed after UB is not evidence of correct behavior.

**Common error traps**

- "`-Wall` means all warnings." It is a bundle. Add `-Wextra`.
- "No warnings, so it's correct." Value-dependent bugs, like overflow, are invisible to a text reader.
- "No sanitizer report, so it's proven." Absence of a report on this run is not absence of the bug.
- Reading the *last* report instead of the *first*.
- Shipping or benchmarking the sanitized binary. It is a debugging tool.
