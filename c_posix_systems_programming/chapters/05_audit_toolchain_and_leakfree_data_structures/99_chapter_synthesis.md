## Chapter 5 Synthesis: Audit Toolchain and Leak-Free Data Structures

This chapter teaches one habit: **never trust a crash line or a passing test, so audit with the right tool and then fix the root cause.** GDB lets you freeze and inspect a running or dead program. Valgrind and the sanitizers watch memory for you and report symptom plus history. The capstone containers are where you apply all of it, because they are small enough to reason about and easy to break.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Program misbehaves"] --> B["Compile with -Wall -Wextra and read every warning"]
  A --> G["Crash: SIGSEGV or already dead"]
  B --> C["Rebuild with -g -O0 -fsanitize=address,undefined"]
  C --> D["ASan or UBSan report: symptom plus history stacks"]
  C --> E["Clean run but output wrong or varies"]
  E --> F["Plain -g -O0 build under Valgrind Memcheck"]
  G --> H["GDB: backtrace, up to your frame, print"]
  G --> J["Core dump: ulimit -c unlimited, gdb ./prog core"]
  J --> H
  H --> I["Value wrong with no nearby cause: watch -location or x/NFU"]
  D --> K["Root cause is often NOT the crash line"]
  F --> K
  H --> K
  I --> K
  K --> L["Fix the container code: invariants, free loop, realloc through temp"]
  L --> M["Test-driven leak audit: tests, then ASan/UBSan, then Valgrind, then a deliberate break"]
  M -->|"new symptom"| A
```

**How to read the map:** Every path ends at the same node, "root cause is often NOT the crash line". GDB, Valgrind and the sanitizers are three different ways to find the earlier line that did the damage. The capstone loop at the bottom feeds back to the top, because the audit exists to catch the next symptom.

### Side-by-Side Discrimination Table

|  | **GDB** | **Valgrind Memcheck** | **ASan + UBSan** |
| --- | --- | --- | --- |
| **Core job** | Pause the program and inspect state yourself | Watch every heap access and allocation, then report | Compiler-inserted checks that report at the moment of the bad access |
| **Build needed** | `-g -O0` | Plain `-g -O0` (no sanitizer flags) | `-g -O0 -fsanitize=address,undefined` |
| **Use it when** | Crash, a wrong value, or a core file to examine | Leak summary needed, can't rebuild, or output varies between runs (uninitialized reads) | Crashes, garbage, or corruption on arrays and pointers; surprising arithmetic (UBSan) |
| **Gives you** | Whatever you ask for: frames, values, raw bytes | Error kind, address relation, `free'd at` / `alloc'd at` stacks, leak categories | Error kind, access size, `#0` symptom, freed-by and allocated-by stacks |
| **Typical failure mode** | Blaming the line shown instead of the line before it | Reading only the first trace; trusting a clean run for stack arrays | Trusting `#0` as the bug line; assuming it is interchangeable with Valgrind |
| **A clean result means** | Nothing, because GDB reports no verdict | Only executed paths and only heap-block boundaries were checked | Only those checks passed on the paths that ran |

Pairs that are easy to confuse:

| Pair | The difference to remember |
| --- | --- |
| `next` vs `step` | `next` runs the call and stays in your function. `step` goes inside it, possibly into code you did not write. |
| `up` / `down` vs `next` / `continue` | `up` and `down` move only your *view*. `next` and `continue` move the *program*. |
| `print` vs `x/NFU` | `print` decodes bytes using the declared type. `x` shows raw bytes you choose how to decode. |
| Hardware vs software watchpoint | Hardware means at most 4 regions of up to 8 aligned bytes each, and it is fast. If GDB does not say `Hardware`, it is slow, so watch the one victim field and not a whole buffer. |
| *definitely lost* vs *indirectly lost* vs *still reachable* | Definite means nothing points to the block any more. Indirect means it is only reachable through a definitely-lost block, so fixing the definite loss often clears it. Still reachable means a pointer to it existed at exit, which is a smaller concern but not one to ignore forever. |
| Test vs audit | Tests see values. Audits see memory. A leak can pass every test. |
| Allocator vs owner | A leak stack names the code that *allocated* the block (such as `strdup`). You must decide which code *owned* it. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: The stale pointer.** Your vector test does this:
>
> 
>
```c
int *first = &v.data[0];
for (int i = 0; i < 100; i++) vec_push(&v, i);
printf("%d\n", *first);
```
>
> Under an ASan build it stops with a `heap-use-after-free` report. The `freed by` stack ends in `realloc` called from `vec_push`. (a) Why is this a bug in the *test* and not in `vec_push`? (b) Which line do you read first in the report, and which lines do you read before editing anything? (c) How would you rewrite the test?

> [!check]- Answer & Why  
> (a) `realloc` may move the block when the vector grows, so any pointer into `data` is invalidated by a growing `push`. This is a documented boundary condition of the vector, and `vec_push` behaved correctly. (b) The `#0` line is only the symptom: the read of `*first`. Read all three parts, the symptom, the `freed by` stack (here, `realloc`), and the `allocated by` stack, before touching code. Line `#0` is not necessarily the bug line (Myth 2). (c) Hold an *index* (`size_t i = 0;`) and read `v.data[i]` after the pushes, or take the address only after you are done growing.

> [!question]  
> **Problem 2: The list that leaks three ways.** `list_destroy` is:
>
> 
>
```c
void list_destroy(List *l) { free(l->head); }
```
>
> You push 4 nodes, then run Valgrind with `--leak-check=full`. (a) Roughly what categories do you expect, and which do you fix first? (b) Someone "fixes" it as `while (n) { free(n); n = n->next; }`. Which tool would catch the new bug, and what would the report say? (c) Write the correct loop in words.

> [!check]- Answer & Why  
> (a) `free(p)` releases only the one block at `p`. It does not follow pointers inside it. So the first node is freed, but the nodes behind it are no longer reachable. Expect the second node as *definitely lost* and the nodes behind it as *indirectly lost*. Fix the definite loss first, because freeing the chain properly clears the indirect ones too. (b) That loop reads `n->next` *after* freeing `n`, which is a use-after-free. Valgrind reports an invalid read `inside a block ... free'd`, and ASan reports `heap-use-after-free`. Both give a `free` stack pointing at the loop. (c) Save `next` first, then free the node: `Node *next = n->next; free(n); n = next;`. Repeat until `n` is `NULL`. This is the rule "read `next` before freeing the node that holds it."

> [!question]  
> **Problem 3: The wrong `size`, and the program is already dead.** A list program crashes with `Program received signal SIGSEGV`. Frame #0 is `?? ()` in a library. When you finally get a frame in your own code, `l->size` prints `-1` although you only ever pushed. No line near the crash touches `size`. (a) What are your first three GDB moves? (b) You rerun live and want to find what changed `size`. What do you type, and why can't you do this inside a core dump? (c) The watchpoint stops and shows line 42. Which line do you suspect?

> [!check]- Answer & Why  
> (a) `backtrace` first. Then `up` until a frame names *your* source file. Then `print l->size` (and the other fields) there, since `print` evaluates in the *selected* frame. If the program was not run live, `ulimit -c unlimited`, rerun, then `gdb ./prog core`, and check that `core_pattern` does not begin with `|`. (b) `watch -location l->size`, then `continue`. A core dump is a frozen snapshot, so you can inspect it but never execute it, and a watchpoint needs a running program. Watch the one field, not the whole struct, so GDB can use a hardware watchpoint (look for the word `Hardware`). (c) Suspect line 41, the line *before*. A hardware watchpoint stops *after* the store, so the line it shows is the next one. The crash line and the stop line are both only where the damage was noticed.

> [!question]  
> **Problem 4: Everything passes, but output changes between runs.** Your vector tests pass and the ASan/UBSan run is clean, but `vec_print` prints a different junk value at the end on some runs. (a) Which tool do you reach for and how do you build for it? (b) Why is "ASan clean" not a contradiction? (c) The Valgrind report says "Conditional jump depends on uninitialised value(s)" at an innocent-looking `if`. What do you add, and what invariant is probably broken in `vec_init`?

> [!check]- Answer & Why  
> (a) Valgrind Memcheck on a *plain* `-g -O0` build, not the sanitized binary. Use one build per tool and never run both on the same binary. (b) A clean sanitizer run proves only that its checks passed. A read of uninitialized memory that stays inside a valid block is not an out-of-bounds access, so Valgrind's tracking of undefined values is the better fit. (c) Rerun with `--track-origins=yes` so the report shows where the uninitialized value was created. The likely culprit is `vec_init` leaving `data`, `size` or `cap` unset, which breaks the invariants `size <= cap` and `cap == 0` iff `data == NULL`.

### Novel Transfer Challenge

> [!question]  
> **The undo history.** You are given a new container you have never seen: a *history stack* for a text editor. It is a header struct `{ char **items; size_t size, cap; }`. `history_add(h, text)` stores `strdup(text)` and grows `items` with `realloc` when full. `history_pop(h)` decrements `size` and returns the stored `char *` to the caller.
>
> Your test suite passes. Then:
>
> 1. Valgrind reports `definitely lost: 5 blocks`, with an allocation stack of `strdup` ← `history_add` ← `main`.
> 2. After you add `history_clear`, which frees every item and then `items`, a new test crashes with `SIGSEGV`, and frame #0 is `?? ()` inside libc.
> 3. In that same crash, `print` on a local in your own frame shows `<optimized out>`.
>
> Answer: (a) Who *owns* the leaked blocks, and why did every test still pass? (b) Name the invariants you would write down for this container. (c) Give a GDB plan for the crash in 2 and 3. (d) How would you prove the leak audit can actually fail?

> [!check]- Answer & Why  
> (a) The allocation stack names the *allocator* (`strdup` inside `history_add`), but ownership transfers on pop: `history_pop` hands the block to the caller, so the *caller* must `free` it. The leaks are probably callers that popped and never freed, and the blocks left in `items` are `history_clear`'s job. Tests check values, and a leaked block still holds correct values, so tests cannot see it. Only an audit of memory can. (b) `size <= cap`. `cap == 0` iff `items == NULL`. Slots `0..size-1` each own exactly one block that is freed exactly once. After `pop`, the returned pointer is no longer owned by the container. `realloc` goes through a temporary pointer so a failure leaves the original block and these invariants intact. (c) Run `backtrace` and `up` until a frame names your file. `<optimized out>` means the binary was built with optimization, so rebuild with `-g -O0`, never guess, and never read it as zero or unused. Then `print` the loop index and `h->size` in your frame. If a value looks wrong with no nearby cause, rerun and `watch -location h->size`, remembering the stop line is the line *after* the store. A likely cause is `history_clear` freeing slots up to `cap` instead of `size`, or freeing an item that the caller already freed after a pop (double free). Check the ASan `freed by` and `allocated by` stacks too. (d) Do a deliberate break: temporarily remove one `free` in `history_clear`, or skip one `free` of a popped item. Confirm that Valgrind reports the new leak while the tests still pass. If the audit stays silent, the audit is not testing what you think it is. These invariants are also single-threaded. A second thread seeing the history between "write element" and "increment size" is the subject of ch09, and the next chapter, ch06, continues from here.
