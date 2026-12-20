## ASan and UBSan Triage

### Advance Organizer

**Goal:** Given a C program that crashes, prints wrong output, or leaks, you will (1) choose between AddressSanitizer (ASan), UndefinedBehaviorSanitizer (UBSan), and Valgrind, (2) read the report, (3) name the root cause, and (4) fix it.

**Prerequisites, one sentence each:**

- *Valgrind Memcheck* (ch05.it03) runs your unmodified program on a simulated CPU and flags invalid reads and writes, uses of uninitialized values, and leaks.
- *Sanitizers* (ch02.it04) are checks the compiler inserts into your program when you pass `-fsanitize=...`. Inserting checks like this is called **instrumentation**. UBSan prints `runtime error:` lines, and ASan caught out-of-bounds accesses and use-after-free on your first run.

**When this procedure applies:** The program misbehaves and you do not yet know why. It does not apply to bugs that are purely logic errors with no memory or arithmetic misuse.

> [!note] A note on the sample reports  
> [Unverified] The sample outputs on this page were composed from knowledge of the tools' report formats, not captured from a run on your machine. Addresses, offsets, frame names, and sometimes wording differ across compiler and tool versions. Treat the *structure* as the lesson and trust your own terminal for exact text.

> [!question] Entry Prediction  
> Here are two programs, shown in full in the worked example below.
>
> - `bug1.c` loops `i <= 4` over `int scores[4]` (a local array).
> - `bug2.c` calls `free(name)` and then reads `name[0]`.
>
> For each program, predict which of the three tools (ASan, UBSan, Valgrind) will report an error. Then say whether you expect the *same* set of tools to catch both bugs.

> [!check]- Answer & Why
>
> - **bug1 (stack array overrun):** ASan catches it, because it puts poisoned guard bytes around stack arrays. UBSan *may* also catch it, because `-fsanitize=undefined` includes a bounds check that works when the compiler can see the array's declared size, and here it can (`int [4]`). Valgrind will **not** report an invalid read. `scores[4]` still lands on valid stack memory, and Memcheck does not track the bounds of individual stack arrays.
> - **bug2 (use-after-free):** ASan and Valgrind both catch it. UBSan does not, because freed-memory access is not in its category list.
>
> So the tools do **not** detect the same bugs. Each one has blind spots, and triage means knowing which blind spot you are standing in.

### Conceptual Why + Worked Example

#### Why ASan can see what the CPU cannot

The CPU happily reads any address that is mapped. It has no idea that your `int scores[4]` ends at byte 16. ASan adds that knowledge with three mechanisms. First, three terms:

- **Shadow memory:** a second, hidden table where 1 **shadow byte** describes 8 bytes of your real memory. The address mapping is $\text{shadow} = (\text{addr} \gg 3) + \text{offset}$, where `offset` is a platform-specific constant.
- **Redzone:** a few poisoned guard bytes placed on both sides of every heap block, stack array, and global array. "Poisoned" means the shadow byte says "do not touch".
- **Quarantine:** a holding pen for freed heap blocks. A freed block is poisoned and *not handed out again right away*.

The compiler inserts a shadow check before every load and store. If the shadow byte is `00`, the whole 8-byte group is fine. If it is `01`–`07`, only that many leading bytes are fine. Anything else (the redzone and freed values) means error.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" role="img" aria-label="(svg_diagram) malloc(10) block with redzones and shadow bytes">  
<title>(svg_diagram) malloc(10): application memory cells and the shadow byte that describes each 8-byte cell</title>  
<text x="20" y="22" font-family="sans-serif" font-size="13" fill="#888">Application memory (each cell = 8 bytes)</text>  
<rect x="20" y="30" width="96" height="55" fill="`#f4c7c3`" stroke="#555" />  
<rect x="120" y="30" width="96" height="55" fill="`#f4c7c3`" stroke="#555" />  
<rect x="220" y="30" width="96" height="55" fill="`#c8e6c9`" stroke="#555" />  
<rect x="320" y="30" width="96" height="55" fill="`#fff3b0`" stroke="#555" />  
<rect x="420" y="30" width="96" height="55" fill="`#f4c7c3`" stroke="#555" />  
<rect x="520" y="30" width="96" height="55" fill="`#f4c7c3`" stroke="#555" />  
<g font-family="sans-serif" font-size="12" fill="#222" text-anchor="middle">  
<text x="68" y="53">left</text><text x="68" y="69">redzone</text>  
<text x="168" y="53">left</text><text x="168" y="69">redzone</text>  
<text x="268" y="53">user bytes</text><text x="268" y="69">0 to 7</text>  
<text x="368" y="48">user bytes 8, 9</text><text x="368" y="64">+ 6 unusable</text>  
<text x="468" y="53">right</text><text x="468" y="69">redzone</text>  
<text x="568" y="53">right</text><text x="568" y="69">redzone</text>  
</g>  
<g stroke="#888" stroke-width="1.5">  
<line x1="68" y1="85" x2="68" y2="125" /><line x1="168" y1="85" x2="168" y2="125" /><line x1="268" y1="85" x2="268" y2="125" />  
<line x1="368" y1="85" x2="368" y2="125" /><line x1="468" y1="85" x2="468" y2="125" /><line x1="568" y1="85" x2="568" y2="125" />  
</g>  
<text x="20" y="118" font-family="sans-serif" font-size="13" fill="#888" dy="-2" opacity="0"> </text>  
<text x="20" y="200" font-family="sans-serif" font-size="13" fill="#888">Shadow memory (1 byte per cell): fa = poisoned redzone, 00 = all 8 ok, 02 = first 2 ok</text>  
<g font-family="monospace" font-size="16" fill="#222" text-anchor="middle">  
<rect x="20" y="130" width="96" height="40" fill="#eee" stroke="#555" /><text x="68" y="156">fa</text>  
<rect x="120" y="130" width="96" height="40" fill="#eee" stroke="#555" /><text x="168" y="156">fa</text>  
<rect x="220" y="130" width="96" height="40" fill="#eee" stroke="#555" /><text x="268" y="156">00</text>  
<rect x="320" y="130" width="96" height="40" fill="#eee" stroke="#555" /><text x="368" y="156">02</text>  
<rect x="420" y="130" width="96" height="40" fill="#eee" stroke="#555" /><text x="468" y="156">fa</text>  
<rect x="520" y="130" width="96" height="40" fill="#eee" stroke="#555" /><text x="568" y="156">fa</text>  
</g>  
</svg>

Read the picture with a concrete access: touching byte 10 of this block lands in the yellow cell, at position 2 within its 8-byte group. Its shadow byte is `02`, meaning only positions 0 and 1 are allowed, so ASan reports an error. The block is 10 bytes, not a multiple of 8, and ASan still catches the overrun at byte granularity.

#### Worked Example 1: stack buffer overflow

Create `bug1.c` and check the line numbers with `cat -n bug1.c`:

```c
#include <stdio.h>

int main(void)
{
    int scores[4] = {10, 20, 30, 40};
    int total = 0;
    for (int i = 0; i <= 4; i++) {
        total += scores[i];
    }
    printf("total=%d\n", total);
    return 0;
}
```

**Step 1: run it plain.** `gcc -g -O0 bug1.c -o bug1_plain && ./bug1_plain; echo $?`. Expect a total that is not 100 (or one that happens to look plausible), and exit status `0`. Nothing tells you anything is wrong, which is the dangerous case.

**Step 2: rebuild with ASan and UBSan.** The two sanitizers can be combined in one build:

```bash
gcc -g -O0 -fno-omit-frame-pointer -fsanitize=address,undefined bug1.c -o bug1_san
./bug1_san; echo $?
```

`-O0` keeps the optimizer from rearranging or deleting your code, which keeps line numbers honest. `-fno-omit-frame-pointer` helps the tools produce clean stack traces.

**Step 3: read the report top to bottom.** A representative ASan report:

```
ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7ffc... at pc 0x... 
READ of size 4 at 0x7ffc... thread T0
    #0 0x... in main bug1.c:8
Address 0x7ffc... is located in stack of thread T0 at offset 48 in frame
    #0 0x... in main bug1.c
  This frame has 1 object(s):
    [32, 48) 'scores' (line 5) <== Memory access at offset 48 overflows this variable
Shadow bytes around the buggy address:
  ...
  =>0x...: f1 f1 f1 f1 00 00 f3 f3 ...
SUMMARY: AddressSanitizer: stack-buffer-overflow bug1.c:8 in main
```

Here is what each part means. The next section lists them as a lookup table.

#### Anatomy of an ASan report

| Part | What it tells you | Here |
| --- | --- | --- |
| **Headline** | The *kind* of bug | `stack-buffer-overflow` |
| **Access line** | READ or WRITE, and how many bytes | `READ of size 4` (one `int`) |
| **Top stack frame (`#0`)** | Where the bad access *happened* (the symptom) | `bug1.c:8` |
| **Address description** | Which object you hit and where, relative to it | offset 48; `scores` spans `[32, 48)`, so you are 0 bytes past the end |
| **Allocation / free stacks** (heap bugs) | Where the block was created and, if freed, where | not present for a stack variable |
| **Shadow bytes** | The poison map around the address; the `=>` row holds the bad cell. A legend at the bottom decodes each value | `f1`/`f3` mark stack redzones |
| **SUMMARY** | One-line recap, good for grepping |  |

If UBSan's bounds check fired too, you also see a line such as `runtime error: index 4 out of bounds for type 'int [4]'`. UBSan does not stop the program by default; it prints and continues.

**Step 4: ask Valgrind about the *plain* build.** `valgrind --leak-check=full ./bug1_plain`. Run Valgrind on the unsanitized binary (see Boundary Conditions for why). You should see **no** `Invalid read` for `scores[4]`. Memcheck may or may not print something unrelated, depending on the garbage that sits there.

**Step 5: fix.** The root cause is the loop bound: `i <= 4` should be `i < 4`. A safer habit is `i < (int)(sizeof scores / sizeof scores[0])`.

#### Worked Example 2: use-after-free, seen by two tools

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char *name = malloc(8);
    if (name == NULL) return 1;
    strcpy(name, "ada");
    free(name);
    printf("%c\n", name[0]);
    return 0;
}
```

Lines: `malloc` is line 6, `free` is line 9, and the read is line 10.

**ASan** (representative):

```
ERROR: AddressSanitizer: heap-use-after-free on address 0x602000000010 ...
READ of size 1 at 0x602000000010 thread T0
    #0 0x... in main bug2.c:10
0x602000000010 is located 0 bytes inside of 8-byte region [0x602000000010,0x602000000018)
freed by thread T0 here:
    #0 0x... in free
    #1 0x... in main bug2.c:9
previously allocated by thread T0 here:
    #0 0x... in malloc
    #1 0x... in main bug2.c:6
```

**Valgrind** (compile with `-g`, no sanitizer; representative):

```
Invalid read of size 1
   at 0x...: main (bug2.c:10)
 Address 0x... is 0 bytes inside a block of size 8 free'd
   at 0x...: free (...)
   by 0x...: main (bug2.c:9)
 Block was alloc'd at
   at 0x...: malloc (...)
   by 0x...: main (bug2.c:6)
```

Both tools give the same three-part story: *symptom* (line 10), *when it died* (line 9), *when it was born* (line 6). They get there differently. ASan poisoned the freed block and kept it in **quarantine**, so line 10 hit poison. Valgrind simulates every instruction and tracks which bytes are valid.

#### Choosing the tool

| Bug | ASan | UBSan | Valgrind Memcheck |
| --- | --- | --- | --- |
| Heap overflow/underflow, any pointer | Yes | No | Yes |
| Stack or global array overrun | Yes | Only if the array's size is visible to the compiler | **No** |
| Use-after-free, double free | Yes | No | Yes |
| Leaks | Yes (LeakSanitizer, on by default on most Linux x86-64 setups) | No | Yes (`--leak-check=full`) |
| **Uninitialized read** | **No** | No | **Yes** |
| Signed overflow, bad shifts, misaligned access | No | Yes | No |
| Needs recompiling | Yes | Yes | No (but use `-g`) |

> [!warning] Myth 1: "ASan and Valgrind detect exactly the same bugs."  
> The table refutes it in both directions. ASan sees stack and global array overruns that Valgrind misses, and Valgrind sees uninitialized reads that ASan misses. The tools overlap on heap bugs and leaks, but they are not interchangeable.

> [!warning] Myth 2: "The report's line number marks the root cause."  
> In Worked Example 2, `#0` pointed at line 10, but the *cause* was the `free` on line 9 (or, in a larger program, whichever design decision let a pointer outlive its block). The `#0` frame is where the bad access happened. The cause often sits in the "freed by" or "allocated by" stack, or in the code that *chose the size or lifetime*.

### Faded Example

Same procedure, new bug. Save as `grow.c`, check with `cat -n`:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *v = malloc(2 * sizeof *v);
    if (v == NULL)
        return 1;
    v[0] = 1;
    v[1] = 2;
    int *first = &v[0];
    v = realloc(v, 100 * sizeof *v);
    if (v == NULL)
        return 1;
    printf("%d\n", *first);
    free(v);
    return 0;
}
```

When run plain, this may print `1` and exit `0`. The system `malloc` may or may not move a grown block, so the bug can hide.

Representative ASan report:

```
ERROR: AddressSanitizer: heap-use-after-free on address 0x603000000010 ...
READ of size 4 at 0x603000000010 thread T0
    #0 0x... in main grow.c:15
0x603000000010 is located 0 bytes inside of 8-byte region [0x603000000010,0x603000000018)
freed by thread T0 here:
    #0 0x... in realloc
    #1 0x... in main grow.c:12
previously allocated by thread T0 here:
    #0 0x... in malloc
    #1 0x... in main grow.c:6
```

> [!question] Fill in the four steps
>
> 1. **Tool:** Which tool do you pick, and with what build command? Name one reason.
> 2. **Headline:** What bug kind is reported, and what does `READ of size 4` tell you?
> 3. **Root cause:** Which stack names the *cause* rather than the symptom, and what exactly is the mistake?
> 4. **Fix:** Write the corrected lines 11–15.

> [!check]- Answer & Why
>
> 1. **ASan** is the natural first pick: `gcc -g -O0 -fno-omit-frame-pointer -fsanitize=address,undefined grow.c`. Valgrind on the plain build would also work. ASan wins here because its allocator reliably gives you a *new* block on `realloc` and poisons the old one. The system allocator might resize in place, in which case the plain program runs "fine" by luck. [Inference] Both tools' replacement allocators typically move a grown block, so the stale pointer is caught reliably.
> 2. `heap-use-after-free`: you touched a heap block after it was released. `READ of size 4` is one `int` being loaded, matching `*first`.
> 3. The **"freed by"** stack (`realloc` at line 12) is the cause. `realloc` may move the block and free the old one, so `first`, taken on line 11, became a dangling pointer. Line 15 is only where it was *used*. This is the `realloc` invalidation rule from your earlier work.
> 4. Take the pointer *after* the last `realloc`, or use an index instead:
>
>    
>
   ```c
   v = realloc(v, 100 * sizeof *v);
   if (v == NULL)
       return 1;
   int *first = &v[0];
   printf("%d\n", *first);
   ```
>
>    (If `realloc` fails, the original `v` leaks. A tidier version assigns to a temporary first. For now, the key lesson is that pointers into a block die when the block may move.)

### Boundary Conditions & Failure Modes

**ASan is not a universal checker:**

- **Uninitialized reads are invisible to it.** Reading `int x;` before assigning it touches valid memory, so there is nothing to poison. Valgrind finds it (`Conditional jump or move depends on uninitialised value(s)`). MemorySanitizer (`-fsanitize=memory`) also detects it, but it is a Clang feature, and your toolchain is gcc.
- **Redzones are finite.** A wild index like `a[1000]` can jump clean over the redzone into a *different valid* object and go unnoticed. Small off-by-one overruns are the sweet spot.
- **Quarantine is finite.** After enough `malloc`/`free` churn, an old freed block is recycled, and a very stale dangling pointer may look valid again.
- **Stack-use-after-return** (returning `&local`) is controlled by a runtime option, `detect_stack_use_after_return`. [Unverified] Its default depends on your compiler and version, so check your toolchain's documentation. Warnings from `-Wall` often catch the simple case at compile time.

**You cannot run ASan and Valgrind together.** An ASan-built binary should not be launched under Valgrind. Both tools take over `malloc`/`free` and want to control how memory is laid out. [Inference] That overlap is why they conflict; I'm basing this on how the tools are documented to work, not on reading their source. Use two separate builds: the sanitized build for ASan/UBSan, and a plain `-g -O0` build for Valgrind.

**UBSan keeps running by default.** It prints `runtime error:` and continues, so the exit status can still be `0`. To make it stop, rebuild with `-fno-sanitize-recover=undefined` or set `UBSAN_OPTIONS=halt_on_error=1`. ASan, by contrast, exits with status `1` after its first error.

**UBSan's bounds check needs a visible size.** `scores[4]` on `int scores[4]` is checked. A pointer parameter (`int *v`, which is an array that decayed) carries no size, so UBSan cannot check `v[i]`.

**Don't trust `-O2` for triage.** The optimizer assumes UB never happens. It can reorder or delete the very code you are debugging. Triage at `-O0`, then re-test the fix at your release level.

### Exit Check (Unassisted Problem & Transfer)

#### Part A: write from a blank file

> [!question] Build, verify, then break it on purpose  
> Create `copy.c` from an **empty file**. Write:
>
> - `char *copy_str(const char *src)`: allocates exactly enough heap space for a copy of `src`, copies it, and returns it. Return `NULL` on allocation failure.
> - `main`: calls `copy_str("ada")`, prints the result, and frees it.
>
> Then:
>
> 1. Build with `-Wall -Wextra -g -O0 -fsanitize=address,undefined`. It should be silent.
> 2. Build a *separate* plain `-g -O0` binary and run it under `valgrind --leak-check=full`. It should report no errors and no leaks.
> 3. Introduce **mutation 1**: remove the terminator from your size calculation (use `strlen(src)` only) and keep `strcpy`. Predict the ASan headline and which line is the *symptom* versus the *cause*.
> 4. Restore it, then introduce **mutation 2**: call `free` on the result *before* the `printf`. Predict the headline and which stack holds the "when".

> [!check]- Answer & Why
>
> - **Correct version:** size `strlen(src) + 1` (the `+ 1` pays for the NUL terminator, per your string buffer sizing rule). Valgrind's clean verdict reads `All heap blocks were freed -- no leaks are possible`.
> - **Mutation 1:** `heap-buffer-overflow`, `WRITE of size 4` (three characters plus the NUL). `#0` is inside the sanitizer's version of `strcpy`; `#1` is your `strcpy` line (the symptom). The **cause** is the `malloc` line, which the "allocated by" stack names: `0 bytes after 3-byte region`. Valgrind reports `Invalid write of size 1` at the same place.
> - **Mutation 2:** `heap-use-after-free`, `READ`. The symptom is in or under `printf`, and the "freed by" stack points at your early `free`.
> - Both mutations demonstrate Myth 2: the top frame is not where you fix the code.

#### Part B: four unseen failures

For each case, pick a tool and build, predict the headline, name the root-cause line, and write the fix.

> [!question] Case 1
>
> 
>
```c
#include <stdio.h>
#include <stdlib.h>

static int sum(const int *v, int n)
{
    int total = 0;
    for (int i = 0; i <= n; i++)
        total += v[i];
    return total;
}

int main(void)
{
    int *a = malloc(3 * sizeof *a);
    if (a == NULL)
        return 1;
    a[0] = 1; a[1] = 2; a[2] = 3;
    printf("%d\n", sum(a, 3));
    free(a);
    return 0;
}
```

> [!check]- Answer & Why  
> **Tool:** ASan or Valgrind. UBSan cannot help, because `v` is a decayed pointer with no visible size. **Headline:** `heap-buffer-overflow`, `READ of size 4`, `0 bytes after 12-byte region`, symptom at line 8, allocated at line 14. **Root cause:** the loop bound on line 7, `i <= n`. It should be `i < n`. The `malloc` is correct: three ints were requested and three were used. The report's `#0` is a symptom line, and the bug is one line above it.

> [!question] Case 2
>
> 
>
```c
#include <stdio.h>

int main(void)
{
    int retries;
    if (retries > 3) {
        puts("giving up");
    } else {
        puts("trying again");
    }
    return 0;
}
```
>
> The ASan+UBSan build runs silently. What now?

> [!check]- Answer & Why  
> **Tool:** Valgrind on a plain `-g -O0` build. Expect `Conditional jump or move depends on uninitialised value(s)` at the `if` (line 5 of the file with `#include` on line 1). ASan and UBSan are silent here by design: the read touches valid memory, and nothing in UBSan's list covers it. **Root cause:** `retries` is never assigned. **Fix:** initialize it (`int retries = 0;`) or assign it from real input before the test. A compiler may or may not warn here, depending on version and optimization level, so don't rely on it.

> [!question] Case 3
>
> 
>
```c
#include <stdio.h>

static int midpoint(int lo, int hi)
{
    return (lo + hi) / 2;
}

int main(void)
{
    printf("%d\n", midpoint(2000000000, 2000000000));
    return 0;
}
```

> [!check]- Answer & Why  
> **Tool:** UBSan (`-fsanitize=undefined`). Expect `runtime error: signed integer overflow: 2000000000 + 2000000000 cannot be represented in type 'int'` pointing at the addition on line 5, plus a program that keeps going unless you add `-fno-sanitize-recover=undefined`. ASan has nothing to say, because no memory is misused. **Fix:** `lo + (hi - lo) / 2` stays in range when `lo <= hi`. This is signed overflow, which is undefined behavior; unsigned wraparound would have been defined.

> [!question] Case 4
>
> 
>
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char *buf = malloc(16);
    int rc = 1;
    if (buf == NULL)
        return 1;
    strcpy(buf, "data");
    if (strlen(buf) < 8) {
        puts("too short");
        free(buf);
        goto out;
    }
    rc = 0;
out:
    free(buf);
    return rc;
}
```

> [!check]- Answer & Why  
> **Tool:** ASan (or Valgrind). **Headline:** ASan prints `attempting double-free`, with `#0 free`, `#1 main` at line 19 (the symptom), "freed by thread T0 here" at line 14, and "previously allocated" at line 7. Valgrind says `Invalid free() / delete / realloc()` with the same three stories. **Root cause:** a design mistake in the cleanup path. The `goto out` already runs the shared `free(buf)` on line 19, so the explicit `free` on line 14 is a second owner of the same job. **Fix:** delete line 14 and let the single exit free the block once. Fixing the line the report points at (line 19) would instead leak on the normal path.

#### Part C: transfer

> [!question] Novel case  
> Your program prints a different number on each run. A full ASan+UBSan build runs clean, with no reports. List, in order, what you try next and why.

> [!check]- Answer & Why
>
> 1. Rebuild with `-Wall -Wextra` and read every warning. Maybe-uninitialized warnings are common here.
> 2. Run a **plain** `-g -O0` build under Valgrind. A run-to-run difference is the classic sign of an **uninitialized read**, which ASan and UBSan cannot see.
> 3. If Valgrind is clean, suspect the cases ASan can miss: an overrun that jumped over a redzone, a very stale dangling pointer, or unspecified behavior (such as argument evaluation order) rather than UB.
> 4. Only then reach for GDB watchpoints (from earlier chapters) on the variable that changes.
>
> Silent sanitizers do not mean "no bug." They mean "no bug of the kinds I check."

### Retention Anchors

**Decision triggers**

| You see... | Reach for... |
| --- | --- |
| Crash, garbage, or corrupted data on arrays or pointers | ASan (+UBSan) build |
| Arithmetic result is surprising, or optimizer-dependent | UBSan |
| Output varies between identical runs | Valgrind on a plain build (uninitialized reads) |
| Leak summary needed, or no rebuild possible | Valgrind `--leak-check=full` |
| Bug is in a binary you can't recompile | Valgrind |

```mermaid
flowchart TD
  A["Program misbehaves"] --> B["Build with -Wall -Wextra, read every warning"]
  B --> C["Rebuild: -g -O0 -fsanitize=address,undefined"]
  C --> D{"What does the run print?"}
  D -->|"ERROR: AddressSanitizer"| E["Read kind, access size, #0 symptom, then freed-by and allocated-by stacks"]
  D -->|"runtime error:"| F["UBSan: fix the arithmetic, shift, or bounds"]
  D -->|"clean, but output is wrong or varies"| G["Plain -g -O0 build under Valgrind"]
  E --> H["Fix the root cause, which is often not line #0"]
  G --> H
  F --> H
```

**Invariants**

- One build per tool: sanitized for ASan/UBSan, plain `-g` for Valgrind. Never both at once.
- A report is a *symptom* plus *history*. Read all stacks before editing code.
- A clean sanitizer run proves only that those checks passed.

**Common error traps**

- Trusting `#0` as the bug line (Myth 2).
- Assuming ASan and Valgrind are interchangeable (Myth 1).
- Triaging at `-O2`, where the optimizer may delete or rearrange the evidence.
- Treating UBSan's `runtime error:` as harmless because the exit status was `0`.
- Fixing a double free at the second `free` instead of at the ownership mistake.
