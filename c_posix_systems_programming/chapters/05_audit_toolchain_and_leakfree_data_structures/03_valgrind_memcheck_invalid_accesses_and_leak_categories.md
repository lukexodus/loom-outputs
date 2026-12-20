## Valgrind Memcheck: Invalid Accesses and Leak Categories

### Advance Organizer

**Goal:** Read a Valgrind Memcheck report and turn each stack trace into a source line, a root cause, and a fix, without rerunning the program.

**Prerequisite refresher (ch04.it03):** A heap block lives from `malloc` to `free`; touching it outside that window, or never ending its life, is a lifetime bug.

**Three terms, defined now:**

- **Heap block:** one contiguous chunk returned by one `malloc`/`calloc`/`realloc` call.
- **Stack trace:** the chain of active function calls at one moment, innermost first. Each line is `function (file:line)`. It is the same return-address chain that `call`/`ret` leave on the stack.
- **Memcheck:** Valgrind's default tool. `valgrind ./prog` runs your *already compiled* program on a simulated CPU. It checks every load and store, and it inspects the heap when the program exits.

**When this procedure applies:** the program builds, but you suspect a bad heap access, an unset value, or a leak. Compile with `gcc -g -O0 -Wall -Wextra`. `-g` adds the line numbers the report needs. `-O0` keeps the machine code matching your source.

> [!note] Label for this unit  
> [Unverified] The reports below follow Valgrind's documented output format, but I did not run them in this session. Addresses, PIDs, library frame names, and "total heap usage" counts will differ on your machine. The structure (kinds of error, order of lines, which traces appear) is what you must recognize. Run every program yourself and compare.

### Entry Prediction

> [!question] Entry Prediction  
> Imagine a program that allocates room for 5 `int`s on the heap and writes 6 `int`s into it (one too many). It also allocates a second block and never frees it. It prints `0` and exits normally. You run it under Valgrind.
>
> 1. Will Valgrind report the 6th write, even though nothing crashed?
> 2. What will `echo $?` show right after the run?
> 3. Can the report name the *line* of the bad write?

> [!check]- Answer & Why
>
> 1. **Yes.** The CPU and operating system only object when you touch *unmapped pages*. They know nothing about where one `malloc` block ends, so a small overflow usually runs silently into neighboring bytes. Valgrind keeps its own record of each block's boundaries and checks every individual load and store against it, so it needs no crash.
> 2. **`0`.** By default Valgrind passes through the simulated program's own exit status. Errors do not change it unless you pass `--error-exitcode=N`.
> 3. **Yes**, if you compiled with `-g`. Without it you get addresses and function names but no `file:line`.

### Conceptual Why + Worked Example

#### Why Memcheck can see what the CPU cannot

Memcheck keeps two facts about every byte your program can name:

- **Addressable?** Is this byte inside a live heap block or a live part of the stack? The bytes just before and just after each heap block, and the bytes of freed blocks, are marked *not addressable*.
- **Defined?** Has any instruction written a value into this byte yet?

Every read and write is checked against these facts. Breaking the first rule gives an **Invalid read/write**. Letting a never-written byte decide a branch, an address, or output gives an **uninitialised value** report. Memcheck learns block boundaries because it replaces `malloc`/`free`, and it records a stack trace at every allocation and free.

#### The four-step reading procedure

| Step | Look at | It tells you |
| --- | --- | --- |
| 1 | First line of the block | The *kind*: `Invalid read/write of size N`, `Conditional jump ... uninitialised`, `Invalid free()`, or `N bytes ... lost` |
| 2 | First stack trace | *Where it happened*: the first frame in your own file is the line to open |
| 3 | `Address ... is X bytes after/before/inside a block of size S alloc'd/free'd` | *How the address relates to a block*: **after** = overrun, **before** = underrun, **inside ... free'd** = use-after-free |
| 4 | Later traces (`free'd at`, `alloc'd at`) | The block's *history*: who freed it and who created it |

#### Worked example: a heap overflow plus a leak

Type this into a blank `bug1.c` (line numbers matter):

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *scores = malloc(5 * sizeof *scores);
    if (scores == NULL) return 1;
    for (int i = 0; i <= 5; i++) {
        scores[i] = i * 10;
    }
    int *copy = malloc(3 * sizeof *copy);
    if (copy == NULL) { free(scores); return 1; }
    copy[0] = scores[0];
    printf("%d\n", copy[0]);
    free(scores);
    return 0;
}
```

Build and run: `gcc -g -O0 -Wall -Wextra bug1.c -o bug1 && valgrind --leak-check=full ./bug1`

The program prints `0` and exits normally. Here is the first part of the report ([Unverified] exact addresses):

```
==12345== Invalid write of size 4
==12345==    at 0x1091BE: main (bug1.c:8)
==12345==  Address 0x4a8e054 is 0 bytes after a block of size 20 alloc'd
==12345==    at 0x4848899: malloc (vg_replace_malloc.c:381)
==12345==    by 0x10917E: main (bug1.c:5)
```

| Report text | Source tie | Reasoning |
| --- | --- | --- |
| `Invalid write of size 4` | An `int` store | Step 1: a bad *write*, 4 bytes wide, so one `int` |
| `main (bug1.c:8)` | `scores[i] = i * 10;` | Step 2: the first frame in your file is where the bad store ran |
| `0 bytes after a block of size 20` | `5 * sizeof *scores` = $5 \times 4 = 20$ | Step 3: the store landed at offset 20, the first byte past the block, so index 5 is one too many |
| `alloc'd at ... (bug1.c:5)` | The `malloc` for `scores` | Step 4: this is the block that was overrun |

**Root cause:** the loop condition `i <= 5` makes valid indices 0 to 5, but the block holds indices 0 to 4.

#### Reading the leak half

```
==12345== HEAP SUMMARY:
==12345==     in use at exit: 12 bytes in 1 blocks
==12345==   total heap usage: 3 allocs, 2 frees, 1,056 bytes allocated
==12345== 
==12345== 12 bytes in 1 blocks are definitely lost in loss record 1 of 1
==12345==    at 0x4848899: malloc (vg_replace_malloc.c:381)
==12345==    by 0x1091D1: main (bug1.c:10)
==12345== 
==12345== LEAK SUMMARY:
==12345==    definitely lost: 12 bytes in 1 blocks
==12345==    indirectly lost: 0 bytes in 0 blocks
==12345==      possibly lost: 0 bytes in 0 blocks
==12345==    still reachable: 0 bytes in 0 blocks
==12345==         suppressed: 0 bytes in 0 blocks
==12345== 
==12345== ERROR SUMMARY: 2 errors from 2 contexts (suppressed: 0 from 0)
```

- **12 bytes** is $3 \times 4$, the `copy` block from line 10. The trace shows only the *allocation* site, because a leaked block was never freed, so no free trace exists.
- **3 allocs, 2 frees:** `scores`, `copy`, and a 1,024-byte buffer that `printf` allocates internally. The system freed that buffer at exit, and `scores` was freed on line 14. One alloc has no matching free, and that is `copy`.
- **Root cause:** `main` returned without `free(copy)`, so the only pointer to the block died with the stack frame.

**Fix:** loop with `i < 5`, and add `free(copy);` before `return 0;`. A clean rerun prints `All heap blocks were freed -- no leaks are possible` and `ERROR SUMMARY: 0 errors from 0 contexts`.

> [!warning] Misconception: "Valgrind only reports crashes"  
> This program never crashed and exited with status 0, yet Memcheck found two defects. Valgrind audits *behavior* (every access, plus what is still allocated at exit), not *outcomes*.

#### The leak categories

At exit, Memcheck takes every block still allocated and asks whether your program could still reach it by following pointers. It starts from the **roots**: global and static variables, CPU registers, and the live stack.

```mermaid
flowchart TD
  A["Block still allocated at exit"] --> B{"Reachable by a chain of pointers from a root?"}
  B -- "No" --> C{"Do other lost blocks hold the only pointers to it?"}
  C -- "No pointer anywhere" --> D["definitely lost"]
  C -- "Yes" --> E["indirectly lost"]
  B -- "Yes" --> F{"Does every pointer in the chain point to the START of its block?"}
  F -- "Yes" --> G["still reachable"]
  F -- "Some point into the middle" --> H["possibly lost"]
```

Each category with a tiny concrete case:

| Category | Tiny case | Why |
| --- | --- | --- |
| **definitely lost** | `main` does `char *p = malloc(10);` then returns | The pointer died with the frame; nothing points to the block |
| **indirectly lost** | A `struct` holding a `char *name` is lost | The name block's only pointer is inside the lost struct |
| **possibly lost** | `static char *g = malloc(100); g += 50;` | Only a pointer into the *middle* survives. It may be deliberate, so Memcheck is unsure |
| **still reachable** | `static char *cache = malloc(100);` never freed | A global still holds the start address at exit |

(Categories for these snippets follow Valgrind's documented rules; [Unverified] until you run them.)

> [!warning] Misconception: "Still reachable is always a leak bug"  
> Still reachable means *you could have freed it but did not*. The pointer is not lost, and the heap does not grow with run time. Memcheck hides it unless you add `--show-leak-kinds=all`. It matters if code repeatedly overwrites that pointer (each overwrite creates a *definite* leak). Otherwise it is lower priority. Because this course aims at leak-free code, free what you own anyway. A clean report also makes real leaks easy to spot.

#### Uninitialised values in one example

`malloc` returns bytes nobody has written. Copying them is allowed. Memcheck complains only when such a byte decides a branch, is used as an address, or reaches a system call. The report therefore appears where the value is *used*, not where it should have been set. Add `--track-origins=yes` to get a second trace that names the allocation that created it. Use that option when the "used here" line looks innocent.

### Faded Example

Source (`list.c`, compile with `-g -O0`):

```c
#include <stdlib.h>
#include <string.h>

struct user {
    char *name;
};

struct user *user_new(const char *name) {
    struct user *u = malloc(sizeof *u);
    if (u == NULL) return NULL;
    u->name = malloc(strlen(name) + 1);
    if (u->name == NULL) { free(u); return NULL; }
    strcpy(u->name, name);
    return u;
}

int main(void) {
    struct user *u = user_new("ada");
    u = NULL;
    return 0;
}
```

Report ([Unverified] addresses):

```
==777== HEAP SUMMARY:
==777==     in use at exit: 12 bytes in 2 blocks
==777==   total heap usage: 2 allocs, 0 frees, 12 bytes allocated
==777== 
==777== 12 (8 direct, 4 indirect) bytes in 1 blocks are definitely lost in loss record 1 of 1
==777==    at 0x4848899: malloc (vg_replace_malloc.c:381)
==777==    by 0x109176: user_new (list.c:9)
==777==    by 0x1091F4: main (list.c:18)
==777== 
==777== LEAK SUMMARY:
==777==    definitely lost: 8 bytes in 1 blocks
==777==    indirectly lost: 4 bytes in 1 blocks
==777==      possibly lost: 0 bytes in 0 blocks
==777==    still reachable: 0 bytes in 0 blocks
==777==         suppressed: 0 bytes in 0 blocks
```

**Step 1 (done for you).** The header says one *definitely lost* block of 8 bytes (the `struct user`, one 8-byte pointer on x86-64). That block owns 4 more bytes, counted as indirect. Total: 12.

> [!question] Faded steps: you fill in 2 to 4  
> 2. The trace shows one allocation site. Which source line is it, and which line allocated the 4-byte block that the report does *not* list separately?  
> 3. Why is the 4-byte block *indirectly* lost rather than *definitely* lost?  
> 4. State the root cause in one sentence, then write the fix: the name of a new function, what it must free and in what order, and where `main` calls it.

> [!check]- Answer & Why  
> 2. **Line 9** (`malloc(sizeof *u)`, reached via `main` line 18) is the direct block. The 4-byte block is the `"ada"` copy from **line 11** (`strlen("ada") + 1` = 4 bytes). The report folds it into the direct block's record.  
> 3. The only pointer to the name block is `u->name`, stored *inside* the lost struct. Nothing outside lost memory points to it. Memcheck blames the struct and counts the name as collateral.  
> 4. **Root cause:** `main` overwrote `u` with `NULL` (line 19) without releasing the object, so the only owner pointer was lost. **Fix:** add `void user_free(struct user *u)` that frees `u->name` *first*, then `u` (freeing the struct first would lose the only pointer to the name). Call `user_free(u);` before `u = NULL;`. Fixing the single root cause removes both categories. This is the create/destroy pairing from ch04.it03/ch04.it04. Note that `user_new`'s own error path (`free(u)` on line 12) was already correct.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| **Overflow of a stack or global array** | Silent. Memcheck knows heap block boundaries because it intercepts `malloc`. It has no record of where one local array ends and its neighbor begins, so an overflow staying inside the stack region looks valid | Valgrind cannot rule these out; treat a clean report as silent on this class |
| **Slowdown** | Roughly 10 to 50 times slower | Use small test inputs; no recompile needed |
| **No `-g`** | Reports lack `file:line` | Rebuild with `-g` |
| **`-O2` builds** | Lines jump around; some bugs may vanish | Audit with `-O0` |
| **Program killed or crashes** | The exit-time leak check may not run | Fix the crash first |
| **Code path not executed** | Not reported | Valgrind sees only what *this run* did |
| **Uninitialised report points at innocent line** | The report is where the value was *used* | Add `--track-origins=yes` |

### Exit Check (Unassisted Problem & Transfer)

#### Task A: Three unseen reports

For each, state the root cause and the fix. Do not rerun anything. Each report comes with the relevant source lines.

**Report 1**

```
==4021== Invalid read of size 4
==4021==    at 0x10917D: print_total (inv.c:14)
==4021==    by 0x1091F2: main (inv.c:26)
==4021==  Address 0x4a50040 is 0 bytes inside a block of size 16 free'd at
==4021==    at 0x484B27F: free (vg_replace_malloc.c:884)
==4021==    by 0x1091D5: main (inv.c:24)
==4021==  Block was alloc'd at
==4021==    at 0x4848899: malloc (vg_replace_malloc.c:381)
==4021==    by 0x109197: main (inv.c:19)
```

Source: line 14 `printf("%d\n", o->qty);`, line 19 `struct order *o = malloc(sizeof *o);`, line 24 `free(o);`, line 26 `print_total(o);`

**Report 2** (run with `--track-origins=yes`)

```
==4100== Conditional jump or move depends on uninitialised value(s)
==4100==    at 0x1091B4: is_ready (init.c:9)
==4100==    by 0x109201: main (init.c:21)
==4100==  Uninitialised value was created by a heap allocation
==4100==    at 0x4848899: malloc (vg_replace_malloc.c:381)
==4100==    by 0x1091E3: main (init.c:17)
```

Source: line 9 `if (j->done) {`, line 17 `struct job *j = malloc(sizeof *j);`

**Report 3** (run with `--leak-check=full --show-leak-kinds=all`)

```
==4200== HEAP SUMMARY:
==4200==     in use at exit: 64 bytes in 1 blocks
==4200==   total heap usage: 2 allocs, 1 frees, 1,088 bytes allocated
==4200== 
==4200== 64 bytes in 1 blocks are still reachable in loss record 1 of 1
==4200==    at 0x4848899: malloc (vg_replace_malloc.c:381)
==4200==    by 0x109175: registry_init (reg.c:8)
==4200==    by 0x1091C9: main (reg.c:20)
==4200== 
==4200== LEAK SUMMARY:
==4200==    definitely lost: 0 bytes in 0 blocks
==4200==    indirectly lost: 0 bytes in 0 blocks
==4200==      possibly lost: 0 bytes in 0 blocks
==4200==    still reachable: 64 bytes in 1 blocks
==4200==         suppressed: 0 bytes in 0 blocks
==4200== 
==4200== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

Source: line 8 `g_reg = malloc(sizeof *g_reg);` where `static struct registry *g_reg;` is a global.

> [!question] Exit Check A: root cause and fix for each  
> State for each report: (a) the kind of defect, (b) the line to edit, (c) the fix. For Report 3, also say whether it is a bug.

> [!check]- Answer & Why  
> **Report 1: use-after-free.** The trace says the read at `inv.c:14` touched memory *inside* a block *free'd* at line 24 (allocated at line 19). The call at line 26 uses `o` after line 24 released it. **Fix:** move `print_total(o);` before `free(o);`. Setting `o = NULL` after `free` would turn the stale use into a clean null-pointer crash, which is not a fix by itself.  
> **Report 2: uninitialised field.** `malloc` does not zero memory, and nothing ever wrote `j->done`. The origin trace names the allocation at line 17, and the "used here" line 9 is only where it got noticed. **Fix:** use `calloc(1, sizeof *j)` or assign every field (`j->done = 0;`) right after the allocation.  
> **Report 3: still reachable, not a bug.** The block is pointed to by the global `g_reg` at exit, with 0 errors and nothing lost. **Fix (optional, recommended):** add `registry_destroy()` that frees `g_reg` and sets it to `NULL`, called at the end of `main`. This keeps real leaks visible in future reports. It *would* become a definite leak if `registry_init` were ever called twice, because the second call would overwrite `g_reg`.

#### Task B: Transfer (write from a blank file)

Create an empty `dup.c`. Write `char *dup_string(const char *s)` that returns a heap copy of `s`. Allocate `strlen(s)` bytes (the deliberate off-by-one), copy with `strcpy`, and have `main` call it with `"hello"`, print the result, and `free` it. Compile with `-g -O0`.

> [!question] Exit Check B: predict, then run  
> Before running Valgrind, predict: (1) the kind of first error and its size, (2) the numbers in the `Address ... is N bytes after a block of size M alloc'd` line, and (3) what the report looks like after you fix the allocation size and keep the `free`. Then run it and compare.

> [!check]- Answer & Why
>
> 1. **Invalid write of size 1**, raised inside `strcpy` (one byte at a time through Memcheck's string-function replacement), with the next frame being `dup_string` in your file. [Unverified] exact frame names.
> 2. **`0 bytes after a block of size 5`.** `"hello"` has 5 characters, but `strcpy` also writes the terminating NUL as a sixth byte, which falls at offset 5, the first byte past the block. This is the "buffer sizing includes the terminator" rule, now checked by a tool.
> 3. Allocate `strlen(s) + 1`. With the `free` in place, you should see `All heap blocks were freed -- no leaks are possible` and `0 errors from 0 contexts`. If you forgot the `free`, you would see `6 bytes in 1 blocks are definitely lost`, with the allocation trace pointing at `dup_string`.

### Retention Anchors

| Decision trigger | Action |
| --- | --- |
| Any `==PID==` error block | Apply the 4-step procedure: kind → where → address relation → history |
| `N bytes after/before a block of size M` | Overrun/underrun: check loop bounds, `+ 1` for NUL, index vs. count |
| `inside a block ... free'd` | Use-after-free: find the `free` trace, then the use |
| Uninitialised report with an innocent-looking line | Rerun with `--track-origins=yes` |
| Loss record | Classify with the diagram; fix *definite* first (it often clears *indirect*) |

**Invariants:**

- Errors are reported when they happen (not only on crashes), and the exit status stays the program's own unless you set `--error-exitcode`.
- Every freed or leaked block's report carries the stack trace of its allocation.
- A clean Memcheck report covers only the executed paths and only heap-block boundaries.

**Error traps:**

- Treating *still reachable* as a crisis, or ignoring it forever.
- Reading only the first trace and skipping the `free'd at` / `alloc'd at` history.
- Reading a report from an `-O2`, no-`-g` build and trusting its line numbers.
- Trusting a clean run to rule out stack-array overflows.
