## pthreads: Shared Memory, Private Stacks, create and join

### Advance Organizer

You have spent this course building a picture of one running program: one set of registers, one stack, one heap. In `ch06.it03` you learned that `fork` makes a *second process* by copying the whole address space. That is safe, because after the copy the two processes cannot see each other's variables, but it is also expensive, and it makes sharing data awkward (you needed pipes).

A **thread** is a second line of execution *inside the same process*. It has its own registers and its own stack, but it uses the same heap, the same global variables, and the same open file descriptors as the thread that created it. This unit answers three questions:

1. Which memory is shared between threads, and which is private?
2. How do you start a thread and wait for it (`pthread_create`, `pthread_join`)?
3. How do you hand a thread its input without creating a lifetime bug (`ch04.it03`)?

This unit deliberately stops *before* the hard part. Here, threads will only read shared data that does not change while they run, or write to separate places. Why concurrent *writes to the same place* go wrong is the subject of the next unit (`ch09.it02`), so avoid writing to one shared variable from several threads in anything you build here.

You will need to compile with `-pthread`, for example `gcc -Wall -Wextra -g -fsanitize=address -pthread prog.c -o prog`.

> [!question] Entry Prediction  
> A program declares `int counter = 100;` as a global. It starts one extra thread whose function does `counter = 7;` and then returns. The original thread calls `pthread_join` on it (waits for it to finish) and then prints `counter`.
>
> **Predict:** What is printed: `100` or `7`? And what does your answer imply about whether the new thread got its own copy of `counter`?
>
> > [!check]- Answer & Why  
> > It prints `7`. There is only one `counter`, at one address in the process's data segment. Both threads read and write that same address, so the new thread's write is visible to the original thread after the join. If each thread had its own copy (as a forked child does), the original would still print `100`. Hold on to the contrast: `fork` copies the globals; a thread does not.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: an office with shared files and private desks

Picture one office (the process). It has a filing cabinet in the middle (the heap and globals) that everyone can open, and a door to the street (open file descriptors) that everyone uses. Each worker (a thread) has a private desk (a stack) holding their own scratch paper: local variables and the notes about which task they were in the middle of (return addresses).

- Two workers reading the same cabinet drawer see the same papers.
- A worker's scratch paper is not *hidden* from others, because the whole office is one room. It is just *not shared by default*, and nobody else should rely on it.
- If a worker goes home (the thread's function returns) and the desk is cleared, anything another worker still holds a pointer to on that desk is now garbage. That is a dangling pointer, the same bug you studied in `ch04.it03`.

#### Representational: one process, two threads

```mermaid
flowchart TB
  subgraph P["One process: one address space"]
    direction TB
    subgraph SH["Shared by all threads"]
      G["globals / static data: int counter"]
      H["heap: malloc'd blocks"]
      F["file descriptor table: 0 1 2 3 ..."]
      C["code (text) segment"]
    end
    subgraph T1["Thread A (main)"]
      S1["private stack: main's locals, e.g. int i"]
      R1["private registers: rip, rsp, rax ..."]
    end
    subgraph T2["Thread B (new)"]
      S2["private stack: worker's locals"]
      R2["private registers: rip, rsp, rax ..."]
    end
  end
  R1 -- "rsp points into" --> S1
  R2 -- "rsp points into" --> S2
  S1 -. "can reach via pointer" .-> G
  S2 -. "can reach via pointer" .-> G
  S1 -. "can reach via pointer" .-> H
  S2 -. "can reach via pointer" .-> H
```

Each thread has its own `rsp` (the stack pointer register you met in `ch01.it03`), so each thread pushes and pops on its own stack. That is exactly why `call` and `ret` keep working when two threads run the same function at once: each thread's return addresses live on its own stack.

#### Abstract: the rule

> **Rule.** In a process, all threads share the address space: code, globals/static storage, the heap, and the file descriptor table. Each thread owns only its registers (including its own `rsp` and program counter) and its own stack. A local variable of one thread is still *addressable* by another thread that holds a pointer to it, but it lives only as long as that function's frame lives.

### Worked Example 1: Two threads, separate stacks, one shared global

Here is the complete program. Read it, then follow the trace.

```c
// shared_global.c
// build: gcc -Wall -Wextra -g -fsanitize=address -pthread shared_global.c -o shared_global
#include <pthread.h>
#include <stdio.h>

int counter = 100;                 // one copy, in static storage, shared by all threads

void *worker(void *arg) {
    int local = 5;                 // lives on THIS thread's stack
    (void)arg;                     // unused: silence -Wextra
    counter = 7;                   // writes the ONE shared counter
    printf("worker: &local=%p counter=%d\n", (void *)&local, counter);
    return NULL;
}

int main(void) {
    int local = 5;                 // lives on main thread's stack
    pthread_t tid;                 // will hold the new thread's identifier

    printf("main:   &local=%p counter=%d\n", (void *)&local, counter);

    if (pthread_create(&tid, NULL, worker, NULL) != 0) {
        fprintf(stderr, "pthread_create failed\n");
        return 1;
    }
    pthread_join(tid, NULL);       // wait until worker returns

    printf("main:   counter=%d\n", counter);
    return 0;
}
```

**New vocabulary, pre-trained:**

- `pthread_t` is an opaque *handle*, a ticket that names one thread. You treat it as a black box; you only pass it to other `pthread_*` functions.
- `pthread_create(&tid, attr, fn, arg)` starts a new thread that begins by calling `fn(arg)`. `attr` is `NULL` for default settings. It returns `0` on success and a nonzero *error number* on failure. (Note: unlike most system calls, it does **not** set `errno`; the error number is the return value itself.)
- The thread function must have exactly the type `void *fn(void *)`: it takes one `void *` and returns one `void *`. A `void *` is a pointer with no specified pointee type, so it can carry the address of anything. You met function pointers in `ch03`; `fn` is one.
- `pthread_join(tid, &result)` blocks the caller until thread `tid` finishes, then (if `result` is not `NULL`) stores the thread's return value there. It is the thread analogue of `waitpid` from `ch06.it03`.

**Trace, step by step, with the causal reason for each step:**

| Step | Thread | What happens | Why |
| --- | --- | --- | --- |
| 1 | main | `local = 5` on main's stack; prints `&local` (say `0x7ffc...a4`) and `counter=100` | `local` is an automatic variable, so it is in main's frame |
| 2 | main | `pthread_create` asks the kernel for a new thread and a **new stack** | A second thread needs its own `rsp`; sharing main's stack would corrupt return addresses |
| 3 | worker | Begins at `worker(NULL)`; its frame, including its own `local = 5`, is on the **new** stack | Different stack means a different address, even though the variable is called `local` in both |
| 4 | worker | `counter = 7` stores to the global's one address | No copy was made at thread creation; there is one `counter` |
| 5 | worker | Prints `&local` (say `0x7f3a...b8`, far from main's) and `counter=7` | Two `local`s at two addresses proves two stacks |
| 6 | worker | `return NULL` ends the thread | The thread's stack frame is discarded |
| 7 | main | `pthread_join` returns; prints `counter=7` | The join makes main wait, so the write in step 4 has finished before main reads |

Your output will show two *different* `&local` addresses and a final `counter=7`. Run it and confirm; the exact addresses differ between runs.

> [!warning] A note about `printf` ordering  
> Do not draw conclusions from the *interleaving* of output lines when two threads both print at once; this unit avoids that by joining before main prints. What the threads share and when joins finish are the only ordering facts you may rely on here.

### Worked Example 2: Joining and getting a result back

Join does two jobs: it **waits**, and it **collects a return value**. Return a pointer to *heap* memory (never to a local, which would dangle, as in `ch04.it03`).

```c
// join_result.c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

void *make_answer(void *arg) {
    (void)arg;
    int *answer = malloc(sizeof *answer);   // heap: outlives this thread
    if (answer == NULL) return NULL;
    *answer = 42;
    return answer;                          // hand ownership to whoever joins
}

int main(void) {
    pthread_t tid;
    void *result = NULL;

    if (pthread_create(&tid, NULL, make_answer, NULL) != 0) return 1;
    if (pthread_join(tid, &result) != 0) return 1;   // result receives the returned pointer

    if (result != NULL) {
        printf("answer = %d\n", *(int *)result);     // cast void * back to int *
        free(result);                                // main now owns it, so main frees it
    }
    return 0;
}
```

Reasoning: `pthread_join`'s second parameter is a `void **` (pointer to a `void *`), an out-parameter, the same pattern as `ch03`'s "write the answer through a pointer". `result` is main's local; join writes the thread's return value into it. Ownership of the `malloc`'d block passes from the finishing thread to the joiner, and `ch04.it03`'s rule "every allocation has exactly one owner who frees it" still holds.

### First-Principles Mechanism & Misconceptions

#### Why threads share, mechanically

A process is, to the kernel, mostly an *address space* (the page tables mapping virtual addresses to memory) plus a file descriptor table. `fork` makes new copies of those. Creating a thread instead gives the new execution context **pointers to the same** address space and fd table. So when the worker stores to `counter`'s address, the virtual address translates through the same page tables to the same physical memory that main reads. Nothing is copied, so nothing can be "separate."

The new thread needs only what must differ: a distinct register set (so it can be at a different instruction) and a distinct stack region (so its calls and locals don't overwrite main's). Everything else is shared.

#### Misconception 1: "Each thread gets its own copy of global variables."

**Predict.** Using Worked Example 1 as the model, suppose a global `int g = 1;`. Main starts a thread that sets `g = 2`. After the join, what does main see?

> [!question] Predict first  
> If each thread had its own copy of `g`, main would print `1`. If threads share it, main would print `2`. Which is true, and which earlier mechanism (from `ch06.it03`) does the wrong belief confuse threads with?
>
> > [!check]- Answer & Why  
> > Main prints `2`. The belief is true of `fork`, which duplicates the address space so the child's write to `g` is invisible to the parent. Threads do not duplicate anything. The wrong belief comes from mixing up the two. (Genuinely separate per-thread globals exist, via thread-local storage, but you must opt in explicitly; plain globals never behave that way.)

**Refute.** The proof is the addresses: print `&g` from both threads and they are identical. Print `&local` from both and they differ.

**Repair.** Say it as: *"Globals and heap are one shared copy; locals are per-stack."* A `static` local variable inside a function is also one shared copy, because its storage duration is static (`ch02`), not automatic.

#### Misconception 2: "Passing the address of a loop variable to a thread is safe."

This is the headline bug of the unit. Study it as a **worked example of the failure** before fixing it.

```c
// bug_loop_address.c  (BUGGY on purpose)
#include <pthread.h>
#include <stdio.h>

#define N 4

void *worker(void *arg) {
    int id = *(int *)arg;           // reads through the pointer, LATER
    printf("worker got id=%d\n", id);
    return NULL;
}

int main(void) {
    pthread_t tids[N];
    for (int i = 0; i < N; i++) {
        pthread_create(&tids[i], NULL, worker, &i);   // BUG: all threads get the same &i
    }
    for (int i = 0; i < N; i++) {
        pthread_join(tids[i], NULL);
    }
    return 0;
}
```

> [!question] Predict first  
> You expect output `id=0`, `id=1`, `id=2`, `id=3` (in some order). Before reading further, write down: how many *distinct* variables named `i` exist in `main`'s first loop, and when does each worker actually execute the line `int id = *(int *)arg;`?
>
> > [!check]- Answer & Why  
> > There is exactly **one** `i`, one stack slot in main's frame, and every thread receives the address of that same slot. `pthread_create` returns as soon as the thread is *requested*; the worker may not run its first instruction until main has gone round the loop again. So the read `*(int *)arg` happens at some later, unpredictable time, by which point `i` has been incremented.

**Trace of one bad outcome** (one of several; the scheduler decides):

| Time | main (`i` is at address `A`) | worker 0 | worker 1 |
| --- | --- | --- | --- |
| t1 | `i=0`; create worker 0 with arg=`A` | not yet running |  |
| t2 | `i++` → `i=1`; create worker 1 with arg=`A` | not yet running | not yet running |
| t3 | `i++` → ... loop continues |  |  |
| t4 |  | reads `*A` → sees `1` or `2` or more |  |
| t5 |  |  | reads `*A` → sees the same changed value |

Each worker holds a pointer to the *same* variable, and the variable's value moves on before they read it. Typical output: `id=1`, `id=2`, `id=2`, `id=4` or even repeated values and a value `4` that was never a valid index.

It gets worse. When the loop ends and `main` later returns from the function that owns `i`, that stack slot no longer belongs to anything. A worker reading it then reads a **dangling pointer to a stack object**, the exact bug class named in `ch04.it03` and visible to AddressSanitizer as `stack-use-after-return` (when compiled with `-fsanitize=address` and `ASAN_OPTIONS=detect_stack_use_after_return=1`; the default setting varies by compiler version `[Inference]`, so set it explicitly).

**Why the "obviously fine" belief feels right.** Passing `&x` to an ordinary function works, because the callee finishes before the caller moves on (`ch03`'s out-parameters). A thread breaks that assumption: the callee's *start* is decoupled from the caller's progress. The rule changes from "the caller outlives the call" to **"the pointee must outlive the thread's last use of it."**

#### The decision rule for thread arguments

| Argument passed | Lifetime | Safe? |
| --- | --- | --- |
| `&i`, address of a loop variable | One slot, rewritten each iteration | **No** |
| `&local` in a function that returns before the thread finishes | Dies when the function returns | **No** |
| `&local` in a function that *joins* the thread before returning, and `local` is never modified meanwhile | Outlives the thread | Yes, but fragile |
| Pointer to one element of a per-thread array that stays alive and unmodified until join | Separate slot per thread, lives past the join | Yes |
| `malloc`'d block, one per thread, freed by exactly one owner | Heap, until `free` | Yes, **the general-purpose answer** |
| Small integer cast into the pointer value itself | No pointee at all | Works in practice but relies on implementation behavior; this course does not use it |

### Faded Example: Fix it with a heap-allocated argument

You now fix the bug yourself, in two steps. The structure is partly given; fill in the blanks.

The fix: each thread gets its **own** heap block holding its own copy of the data. Ownership rule to decide: *who frees the block?* Here the **worker** frees its own argument, because main no longer references it after `pthread_create`.

```c
// fixed_heap_arg.c  (skeleton: complete the marked parts)
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

#define N 4

void *worker(void *arg) {
    int id = *(int *)arg;
    /* STEP B: the worker owns arg now. What must it do with it? */
    printf("worker got id=%d\n", id);
    return NULL;
}

int main(void) {
    pthread_t tids[N];
    for (int i = 0; i < N; i++) {
        /* STEP A: allocate an int on the heap, store i in it,
           and pass THAT pointer. Handle allocation failure. */
        pthread_create(&tids[i], NULL, worker, /* ??? */ NULL);
    }
    for (int i = 0; i < N; i++) {
        pthread_join(tids[i], NULL);
    }
    return 0;
}
```

> [!question] Step A (Fill in)  
> Write the lines that go in the loop body before `pthread_create`, and the argument to pass. Use `sizeof *p`, and decide what to do if `malloc` returns `NULL`.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > int *p = malloc(sizeof *p);
> > if (p == NULL) { fprintf(stderr, "malloc failed\n"); break; }
> > *p = i;                       // snapshot of i's value NOW, in private heap memory
> > pthread_create(&tids[i], NULL, worker, p);
> > ```
> >
> > `*p = i` copies the *value* at this instant into a block that nothing else will modify, which is the cure: a unique pointee per thread. `sizeof *p` keeps the size correct if the type changes (`ch04.it02`). On failure you must not call `pthread_create` with a bad pointer. (Caution: a bare `break` leaves `tids` partly filled; the unaided gate below shows how to track how many threads actually started, so you join only those.)

> [!question] Step B (Fill in)  
> What single line should the worker add after reading `id`, and why is it correct for the worker, not main, to do it?
>
> > [!check]- Answer & Why  
> > `free(arg);` Main cannot safely free the block right after `pthread_create`, because the worker may not have read it yet, which would be a use-after-free. Only the worker knows when it is done reading, so ownership transfers at creation: **main allocates, the worker frees.** This is the create/destroy pairing from `ch04.it03`, with the "destroy" moved into the thread.

> [!question] Step C (Check your fix)  
> Compile with `-fsanitize=address -pthread`, run it ten times, and then temporarily delete the `free(arg)`. What does AddressSanitizer's leak checker (LeakSanitizer, part of ASan on Linux) report at exit, and why?
>
> > [!check]- Answer & Why  
> > It reports `detected memory leaks`, with four direct leaks of `sizeof(int)` = 4 bytes each, with the allocation stack trace pointing at the `malloc` in `main`. All four blocks are unreachable once the program ends and nobody freed them. Restoring `free(arg)` makes the report vanish. This is the same leak audit workflow from `ch04.it03`, now applied to blocks whose owner is another thread.

### Boundary: When "threads share everything" stops being the whole story

> **Boundary conditions.**
>
> 1. **Private ≠ protected.** A thread's stack is *private by convention*, not by hardware. Another thread holding a pointer into it can read or write it. The bug in Misconception 2 is precisely that.
> 2. **Shared does not mean "safe to write from many threads."** This unit only has threads *read* shared data or write to *separate* slots. If two threads write one shared variable at the same time, the result is not what you would guess; that is the next unit (`ch09.it02`). Until then: *read shared, write separate.*
> 3. **Shared fd table.** Unlike `fork`, a thread that calls `close(fd)` closes it for the whole process, so other threads' next `read(fd, ...)` fails with `EBADF`. And `fork`'s "copy the descriptors, then close the unused ends" rule from the pipes chapter does not apply inside one process of threads: there is one table, not two.
> 4. **`exit` and `return` from `main` end everything.** If `main` returns (or any thread calls `exit`) while other threads are running, the whole process ends and those threads vanish mid-instruction. That is why `main` joins.

### Contrasting Cases

|  | **Case 1: Globals read by threads** | **Case 2: `fork` child writes global** | **Case 3: Per-thread arg array** | **Non-example: `&i` loop argument** |
| --- | --- | --- | --- | --- |
| Mechanism | `pthread_create` | `fork` | `pthread_create` | `pthread_create` |
| Does a write by the new execution unit reach the creator's view? | Yes, same address | No, copied address space | N/A (writes to own slot) | N/A (reads a moving value) |
| Who owns each thread's input? | Nobody (read-only global) | n/a | The array in `main`, alive until join | Nobody; one shared slot being modified |
| Lifetime of the pointee | Whole program | n/a | Until `main` leaves the array's scope; joined first | One slot, changed every iteration |
| Verdict | Safe (read only) | Safe, but not shared | Safe | **Bug** |

Case 3 in code, to see that "not `malloc`" can also be safe when each thread has its own slot that outlives the threads:

```c
int ids[N];                              // N separate ints, stay alive until main returns
for (int i = 0; i < N; i++) {
    ids[i] = i;                          // each slot is written once, before its thread starts
    pthread_create(&tids[i], NULL, worker, &ids[i]);   // &ids[i] differs per thread
}
for (int i = 0; i < N; i++) pthread_join(tids[i], NULL);   // join BEFORE ids goes out of scope
```

This is correct *only because* the array is not modified after thread `i` starts and all joins happen before `main` returns. The heap approach survives changes to either condition; the array approach depends on them. That fragility is why the unaided gate below asks for heap arguments.

```mermaid
flowchart LR
  subgraph BAD["Bug: &i"]
    I["one slot: i"] -->|"pointer"| W0["worker 0"]
    I -->|"same pointer"| W1["worker 1"]
    I -->|"same pointer"| W2["worker 2"]
  end
  subgraph GOOD["Fix: one heap block each"]
    H0["heap block: 0"] -->|"pointer"| X0["worker 0 frees it"]
    H1["heap block: 1"] -->|"pointer"| X1["worker 1 frees it"]
    H2["heap block: 2"] -->|"pointer"| X2["worker 2 frees it"]
  end
```

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: name what two threads of the same process **share**, and what each thread has **privately**. Then say in one sentence why the private item makes it possible to run the *same function* in two threads at the same time.
>
> > [!check]- Answer & Why  
> > Shared: code, globals/static data, the heap, the file descriptor table (all one address space). Private: registers (including the program counter and `rsp`) and the stack. Because each thread has its own `rsp` and stack, each call's locals and return addresses are kept separate, so two threads running `worker` have two separate frames and never overwrite each other's `local` or return address.

> [!question] 2. Discrimination  
> For each argument, say **safe** or **bug**, with a one-line reason. Assume the thread is started in a function `start()` and reads its argument some time after `pthread_create` returns.  
> (a) `pthread_create(&t, NULL, f, &x)` where `int x` is a local in `start()` and `start()` returns without joining.  
> (b) `pthread_create(&t, NULL, f, p)` where `int *p = malloc(sizeof *p)`; `f` frees `p`; `start()` never touches `p` again.  
> (c) `pthread_create(&t, NULL, f, &global_config)` where `global_config` is a global struct that nothing modifies after startup.  
> (d) In a loop: `pthread_create(&t[i], NULL, f, &i)`.
>
> > [!check]- Answer & Why  
> > (a) **Bug.** `x` dies when `start()` returns; the thread may read a dead frame (dangling stack pointer). (b) **Safe.** Heap block with a single owner who frees it, and the creator relinquishes it. (c) **Safe.** Global lifetime, and read-only, so no thread changes it under another. (d) **Bug.** One slot, modified by the loop, read later by threads.

> [!question] 3. Novel transfer: write from a blank file (unaided gate)  
> Write, from an empty file, a complete C program `workers.c` that:
>
> 1. Takes a worker count `N` from `argv[1]` (default `4` if absent; reject values below `1` or above `64`, printing a message and returning nonzero).
> 2. Spawns `N` threads. Each thread receives its **own** heap-allocated argument struct containing `int id` and `int square` (the thread computes `id * id` into `square`)... and **returns** a pointer to that same struct so `main` can read the result via `pthread_join`.
> 3. Joins **all threads that were actually created**, even if a later `pthread_create` or `malloc` fails, collects each result, prints `id` and `square` from `main`, and **frees every allocation exactly once**.
> 4. Compiles with `gcc -Wall -Wextra -g -fsanitize=address,undefined -pthread` with no warnings, and runs with **no ASan/LSan/UBSan reports**, for `N` = 1, 4, and 64.
>
> Ownership decision to make and state in a comment: here, **who frees each struct?** (Note this differs from the faded example, because main must read the result *after* the join.)
>
> > [!check]- Answer & Why  
> > One correct solution:
> >
> > 
> >
> > ```c
> > // workers.c
> > #include <pthread.h>
> > #include <stdio.h>
> > #include <stdlib.h>
> >
> > #define DEFAULT_N 4
> > #define MAX_N 64
> >
> > struct job { int id; int square; };
> >
> > // Ownership: main allocates each job and, after joining, frees it.
> > // The worker only fills it in and returns the same pointer.
> > static void *worker(void *arg) {
> >     struct job *j = arg;
> >     j->square = j->id * j->id;
> >     return j;
> > }
> >
> > int main(int argc, char **argv) {
> >     int n = DEFAULT_N;
> >     if (argc > 1) {
> >         char *end;
> >         long v = strtol(argv[1], &end, 10);
> >         if (*end != '\0' || v < 1 || v > MAX_N) {
> >             fprintf(stderr, "usage: %s [1..%d]\n", argv[0], MAX_N);
> >             return 2;
> >         }
> >         n = (int)v;
> >     }
> >
> >     pthread_t tids[MAX_N];
> >     struct job *jobs[MAX_N];
> >     int started = 0;                       // how many threads really exist
> >
> >     for (int i = 0; i < n; i++) {
> >         struct job *j = malloc(sizeof *j);
> >         if (j == NULL) { fprintf(stderr, "malloc failed\n"); break; }
> >         j->id = i;
> >         j->square = 0;
> >         int rc = pthread_create(&tids[i], NULL, worker, j);
> >         if (rc != 0) {                     // thread never started: we still own j
> >             fprintf(stderr, "pthread_create failed (%d)\n", rc);
> >             free(j);
> >             break;
> >         }
> >         jobs[i] = j;
> >         started++;
> >     }
> >
> >     int status = (started == n) ? 0 : 1;
> >     for (int i = 0; i < started; i++) {    // join exactly the threads that started
> >         void *ret = NULL;
> >         if (pthread_join(tids[i], &ret) != 0) { status = 1; continue; }
> >         struct job *j = ret;
> >         printf("id=%d square=%d\n", j->id, j->square);
> >         free(j);                           // joined, so the worker is finished with it
> >     }
> >     return status;
> > }
> > ```
> >
> > Why each piece matters: **`started`** is the key fix for the faded example's caution; joining a `pthread_t` that was never filled in is undefined behavior, so you join only `0..started-1`. **On `pthread_create` failure, `main` still owns `j`** (the thread never ran), so it frees it; on success, ownership is held until after join. **`strtol` with the `end` check** rejects `"4x"` and out-of-range values without relying on `atoi`'s silent `0`. **Each job is a separate heap block**, so there is no `&i` sharing, and **no two threads write the same location**, which keeps us inside this unit's "read shared, write separate" boundary. **Freeing after join** is safe because join guarantees the worker has returned. Build with the flags above and run with `N` = 1, 4, 64: no reports. A quick self-test: delete one `free(j)` and confirm LSan reports a leak; return `&i` instead of `j` and confirm ASan/UBSan flags it.

> [!question] 4. Spiral link: `fork` vs threads  
> A colleague says: "I'll start a worker with `fork` instead of a thread, so I don't have to think about lifetimes: the child gets its own copy of everything." (i) Give one thing that really is easier with `fork` for this reason. (ii) Give one thing that gets **harder** (hint: how would the parent get the child's result back, and recall `ch06.it03`'s `waitpid`).
>
> > [!check]- Answer & Why  
> > (i) Easier: the child works on a private copy, so a dangling-`&i`-style bug cannot make two workers read each other's changing variable. (ii) Harder: the child's memory is *not* shared, so a result written in the child is invisible to the parent; you need a pipe, shared mapping, or the one-byte exit status from `waitpid`. A thread returns a full pointer through `pthread_join` because the heap is shared. Cost trade-off: `fork` copies the address space; a thread shares it. Sharing is what makes threads convenient, and is also exactly what will bite in `ch09.it02`.

### Retention Anchors

**Lean primitives**

- Thread = own registers + own stack; shares code, globals, heap, fd table.
- `pthread_create(&tid, NULL, fn, arg)` → `fn(arg)` runs on a new stack; returns `0` or an error number (not `errno`).
- Thread function type: `void *fn(void *)`.
- `pthread_join(tid, &ret)` = wait + collect the return pointer (out-parameter, `void **`). A thread you never join and never detach is a resource leak `[Inference: standard behavior; detaching is outside this unit]`.
- `main` returning ends the process and all threads.
- Compile with `-pthread`.

**Causal edges**

- Shared address space → one `counter`, one heap → writes are visible to every thread.
- Separate `rsp` and stack → same function can run in two threads at once.
- `pthread_create` returns before the thread starts reading its argument → the pointee must outlive the thread's last use.
- One heap block per thread + one owner who frees → no sharing, no dangling.

**Refuted misconceptions**

- ~~Each thread gets its own copy of globals.~~ One copy; only `fork` copies.
- ~~`&i` of a loop variable is a safe thread argument.~~ One slot, mutated by the loop, read later, possibly after its frame is gone.

**Forward pointer.** This unit stayed safe by never writing one shared variable from several threads. Next, in `ch09.it02`, you will make exactly that mistake on purpose, watch a simple-looking update lose changes, and learn why the language treats it as undefined behavior.
