## fork, wait, and Process Lifecycles

### Advance Organizer

**Where this fits.** In the previous unit you made `read` and `write` robust against short counts and `EINTR`. Everything so far ran inside *one* running program. This unit asks how the operating system makes a *second* running program from the first, and how the first one learns that the second has finished.

**Vocabulary, pre-trained:**

- A **process** is one running instance of a program. It has its own address space (the memory addresses it can use: code, globals, heap, stack) and its own file descriptor table.
- A **pid** (process id) is a small integer the kernel uses to name a process.
- The **parent** is the process that asks for a new one. The **child** is the new one.

**What problem this solves.** Many tasks need work done *separately* from the main program, so that a crash or a bug in the worker cannot corrupt the main program's memory. The kernel offers one call that starts the new process, `fork`, and one family of calls that reports its fate, `wait`/`waitpid`.

**This unit introduces four ideas:**

1. `fork` duplicates the address space.
2. The return value of `fork` tells each process which one it is.
3. `wait`/`waitpid` deliver the child's exit status.
4. A child that has ended but not been waited for is a **zombie**.

**Scope.** `fork` only makes a *copy of the same program*. Running a *different* program is the next unit and is not used here.

---

> [!question] Entry Prediction  
> Read this program and commit to an answer before opening the key.
>
> 
>
```c
#include <stdio.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int x = 10;
    pid_t pid = fork();
    if (pid == 0) {
        x = 99;
        printf("child  x=%d\n", x);
    } else {
        waitpid(pid, NULL, 0);
        printf("parent x=%d\n", x);
    }
    return 0;
}
```
>
> (a) How many lines are printed, and in what order? (b) What value of `x` does the parent print: 10 or 99?
>
> > [!check]- Answer & Why  
> > (a) Two lines, `child x=99` first, then `parent x=10`. (b) The parent prints **10**.
> >
> > `fork` makes a *copy* of the address space, so the child's `x = 99` changes only the child's copy. The order is fixed here only because the parent calls `waitpid` *before* printing, which forces it to wait for the child to finish. Without that call, either line could come first.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Picture a notebook (your memory) and a library book you are reading with a bookmark (an open file with a current position). Someone **photocopies the notebook**. Now two people each hold a *separate* notebook with identical contents. Scribbling in one does not change the other.

The library book was not photocopied. Both people still point at the **same book and the same bookmark**. If one advances the bookmark, the other sees it moved.

That is `fork`:

- **Memory is copied.** The globals, heap, stack, and the program counter position are all copied.
- **Open files are shared.** The child gets its own file descriptor table, and each entry refers to the *same* kernel-held open file, including its current position (the **file offset**).

The analogy fails in one place. The kernel does not really copy every byte immediately; it delays copying until someone writes. You cannot observe this delay from C, so you may ignore it.

#### Step 2: Representational trace

Here is the program we will trace (the **Worked Example**):

```c
#include <fcntl.h>
#include <stdio.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int fd = open("log.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) { perror("open"); return 1; }

    int x = 10;
    pid_t pid = fork();                 /* ---- the fork ---- */
    if (pid < 0) { perror("fork"); return 1; }

    if (pid == 0) {                     /* child only */
        x = 99;
        write(fd, "child\n", 6);
        _exit(0);
    }
    waitpid(pid, NULL, 0);              /* parent only */
    write(fd, "parent\n", 7);
    printf("x=%d\n", x);
    close(fd);
    return 0;
}
```

(`_exit` ends the process immediately. The reason for it is in the next section.)

Here is the state **just after `fork` returns**. The pids are illustrative:

|  | Parent (pid 4000) | Child (pid 4001) |
| --- | --- | --- |
| `x` (its own stack copy) | 10 | 10 |
| `pid` (return value) | 4001 | 0 |
| `fd` (its own table entry) | 3 | 3 |
| Entry 3 points to | **open file #A** | **open file #A** (same) |
| Offset stored in #A | 0 (one shared number) | 0 (same number) |

**The trace after that:**

1. The child sets its own `x` to 99 (the parent's `x` is still 10).
2. The child writes 6 bytes through `fd`. The shared offset moves 0 → 6.
3. The child ends. The parent's `waitpid` returns.
4. The parent writes 7 bytes through *its* `fd 3`. This write starts at the **shared** offset 6, not at 0.
5. `log.txt` holds `child\nparent\n`. The parent prints `x=10`.

---

### Intuition to Formalism, Step 3: The abstract rule

> **fork invariant.** After `fork()` succeeds, there are two processes executing the *same code* from the *same instruction*, with equal copies of every variable at that moment. From then on, writes to memory are private to each process. Entries in the file descriptor table are separate, but entries that name the same open file share one offset.

The only difference between the two at that moment is the value `fork` returned. The next section explains why that value matters.

```mermaid
sequenceDiagram
    participant P as Parent (pid 4000)
    participant K as Kernel
    participant C as Child (pid 4001)
    P->>K: fork()
    K-->>P: returns 4001 (the child's pid)
    K-->>C: returns 0 (child starts here)
    C->>K: _exit(3)
    Note over K: zombie record kept: pid 4001, status 3
    P->>K: waitpid(4001, &status, 0)
    K-->>P: returns 4001, status holds 3
    Note over K: zombie record deleted
```

---

### First-Principles Mechanism & Misconceptions

#### Return-value branching

You write one `fork()` call, but the kernel resumes **two** processes right after it. To let one source file do two jobs, `fork` returns a different value in each:

| Return value | Meaning | Who sees it |
| --- | --- | --- |
| `> 0` | The child's pid | Parent |
| `0` | "You are the child" | Child |
| `-1` | Failure (e.g., too many processes, out of memory); **no child exists**, `errno` is set | Parent only |

So the idiom is an `if` chain on that value. Always handle `-1` first, as in the worked example. If you skip it, `pid == -1` falls into your "parent" branch and you will later call `waitpid(-1, …)`, which waits for *any* child. That is a different and surprising operation.

Why the child gets `0`: a child can learn its parent's pid or its own with other calls, but a parent has no other way to learn the child's pid. The pid is exactly what `waitpid` needs later.

#### Why `_exit` in the child

Library output functions like `printf` keep text in a **buffer** inside your process memory and send it to the kernel later. `fork` copies that buffer too. If the child leaves `main` normally (or calls `exit`), it flushes *its copy*, and any text the parent had buffered before the fork appears **twice**. `_exit` ends the process without flushing. (Calling `fflush(stdout)` before `fork` is the other cure.) This matters when stdout is redirected to a file, where the buffer holds text longer.

---

> [!question] Misconception 1: Predict  
> A learner says: "`fork` returns twice, once for the parent and once for the child, in the same process." What is wrong with that sentence, and what would a program have to look like for it to be true?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute.** There is no "same process." After `fork`, *two distinct processes* exist, with different pids. `fork` is *called* once, by one process, and it *returns once in each of the two processes*. It is the call that happens once; the return happens in two places.
> >
> > **Repair.** The sentence would only be true if a single process could have the call return to it two times. That never happens: a function call returns once per call in a single flow of execution. Say instead: "one call, two returns, in two processes."
> >
> > **Boundary.** On failure (`-1`) there is only one return, because no child was created.

> [!question] Misconception 2: Predict  
> A learner says: "After `fork`, parent and child share variables, so if the child sets `x = 99`, the parent's `x` becomes 99 as well." Use the table above to find the exact evidence against this. Then name what *is* shared.
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute.** After the fork, the table shows `x` stored in each process's own stack copy. Writing to one copy leaves the other at 10, which is why the worked example prints `x=10`. The same holds for globals, the heap, and anything pointed to by a pointer variable: a pointer value is a number that is copied, and in each process it refers to that process's own copy of the memory.
> >
> > **Repair.** Shared: the *open files* behind the descriptors (including their offset). Not shared: every byte of memory. To send data from child to parent you need a kernel-supported channel such as a file or the exit status below; later units add more.
> >
> > **Boundary.** The copy happens at the moment of `fork`. Changes made *before* the call are visible in both; changes made *after* are private.

---

### wait, waitpid, Exit Status, and Zombies

#### What a process leaves behind

When a process ends, the kernel frees its memory and closes its descriptors. It keeps a **small record**: the pid and the **exit status** (the number passed to `_exit`, `exit`, or returned from `main`; the same number your shell shows in `$?`).

This record exists so the parent can ask "how did my child end?" at *any* later time, even long after the child is gone. The record stays until the parent asks.

#### The calls

```c
pid_t waitpid(pid_t pid, int *status, int options);
pid_t wait(int *status);   /* same as waitpid(-1, status, 0) */
```

- `waitpid(pid, &status, 0)` **blocks** (pauses your process) until child `pid` has ended, then returns `pid`.
- `wait(&status)` waits for **whichever** child ends first and returns *its* pid, which is how you find out who finished.
- On failure both return `-1` with `errno` set. `errno == ECHILD` means "you have no children left to wait for." `errno == EINTR` means the wait was interrupted and should be **retried**, exactly like the `read` retry loop from the previous unit.

`status` is *not* the plain exit number. It packs several facts into one `int`, so use macros to decode it:

```c
int status;
pid_t r = waitpid(pid, &status, 0);
if (r > 0 && WIFEXITED(status))                 /* child ended by exit/_exit/return */
    printf("exit code %d\n", WEXITSTATUS(status));
```

`WIFEXITED` asks "did it end normally?" and `WEXITSTATUS` extracts the number. Only the low 8 bits are kept, so valid codes are 0–255. A child can also end in other, abnormal ways; a later unit covers them. For now, treat `!WIFEXITED(status)` as "something went wrong" and report it.

#### Zombies

A child that has ended but whose record nobody has collected is a **zombie**. It uses no memory to speak of, but it still occupies a slot in the kernel's pid table. **Reaping** is the act of collecting the record via `wait`/`waitpid`, which deletes it.

Try it. Compile this, run it, and in a second terminal run `ps -o pid,stat,comm --ppid <parent pid>`:

```c
#include <unistd.h>
int main(void) {
    if (fork() == 0) _exit(0);   /* child ends instantly */
    sleep(30);                   /* parent never waits */
    return 0;
}
```

The child's `STAT` column will show `Z` (marked `<defunct>`). When the parent finishes, the kernel hands any leftover records to another process that cleans them up. A long-running parent that never waits slowly fills the pid table. That is why the gate task says "leave no zombies."

---

### Faded Example: Ordering Constraints

Study this 2-fork program. Both children print a line and stop; the parent waits for each, then prints.

```c
pid_t a = fork();
if (a == 0) { printf("C1\n"); _exit(0); }

pid_t b = fork();
if (b == 0) { printf("C2\n"); _exit(0); }

waitpid(a, NULL, 0);
waitpid(b, NULL, 0);
printf("P\n");
```

**Step 1 (given):** After the first `fork`, two processes exist: parent and child 1. Child 1 takes the `a == 0` branch, prints, and stops, so it **never reaches the second `fork`**.

> [!question] Faded Step 2  
> How many processes exist in total after the second `fork` returns, and which of them execute `printf("P\n")`?
>
> > [!check]- Answer & Why  
> > Three processes exist in total: the original parent, child 1 (which may already be finished), and child 2. Only the **original parent** prints `P`. Child 1 left at `_exit` before the second `fork`, and child 2 leaves at its own `_exit`. Each `_exit` inside an `if (… == 0)` block is what stops a child from running the rest of `main` as a second parent.

> [!question] Faded Step 3  
> List every legal output order of the lines `C1`, `C2`, `P`. For each constraint you claim, name what enforces it.
>
> > [!check]- Answer & Why  
> > Legal: `C1 C2 P` and `C2 C1 P`. Illegal: anything with `P` before either `C`.
> >
> > - **`P` last:** enforced. The parent prints `P` only after *both* `waitpid` calls return, and each returns only after its child has ended, and each child ends only after its `printf`. (`printf` goes to a buffer, but when stdout is a terminal, a newline flushes it, so the text is out before `_exit`.)
> > - **`C1` vs `C2` free:** nothing orders them. Once both children exist, the kernel may run them in either order, or truly simultaneously. Child 2 is not created until after child 1 has been created, but child 1 may be slow to get a turn.
> >
> > **Boundary.** `waitpid` creates ordering only between a child's *end* and the parent's *continuation*. It says nothing about ordering between siblings.

> [!question] Faded Step 4  
> Now delete both `_exit(0)` calls (children fall through) and delete both `waitpid` calls. Without running it, how many times is `P` printed, and does the order of lines have any guarantee?
>
> > [!check]- Answer & Why  
> > `P` is printed **4 times**, and there are **no ordering guarantees**.
> >
> > The first `fork` makes 2 processes, and *both* run the second `fork`, giving 4 processes; all four reach `printf("P\n")`. Each of the two processes created by the first `fork` also prints `C1` or not based on its `a` value: the child has `a == 0` and prints `C1`, and so on. Those extra lines make the output messier. The point is that without `_exit` the count of processes doubles with each `fork` call, and without `waitpid` nothing synchronizes anything. The kernel decides the interleaving.

---

### Contrasting Cases

| Case | Code shape | Result | Why |
| --- | --- | --- | --- |
| **A. One child, wait** (worked example) | `fork`; child writes and `_exit`; parent `waitpid` | Deterministic: `child` before `parent`, `x=10`. | `waitpid` orders child's end before parent's continuation. |
| **B. N children in a loop, wait for each** | loop of `fork`; each child `_exit(code)`; second loop of `waitpid` | All N exit codes collected; no zombies. Child *completion order* varies. | Each child has a distinct record; each `waitpid` reaps one. |
| **C. Non-example: child forgets `_exit`** | `for (i…) { if (fork() == 0) { work(); } }` | Number of processes **explodes** (a child continues the loop and forks its own children). | A child that doesn't stop becomes a second parent. |
| **D. Non-example: no wait** | `fork`; parent keeps running without `wait` | Child becomes a **zombie** until the parent ends. | The kernel keeps the exit record until it is collected. |

**What to notice.** A, B, and the correct version of every fork program share one skeleton: *branch on the return value, make the child path end itself, make the parent path collect every child.* C and D each violate one half of it.

**Non-example in detail (C).** The bug looks like this:

```c
for (int i = 0; i < 3; i++) {
    if (fork() == 0) {
        printf("child %d\n", i);
        /* missing _exit(0): falls to the next loop iteration */
    }
}
```

Child 0 continues with `i = 1` and forks again. The total is 8 processes rather than 4 (parent plus 3 children), and the output is unpredictable.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: what are the three possible outcomes of calling `fork`, what does each return, and in which process? Then explain why the child receives `0` instead of the parent's pid.
>
> > [!check]- Answer & Why  
> > Success: returns the child's pid (> 0) in the parent, and `0` in the child. Failure: returns `-1` in the parent and creates no child, with `errno` set.
> >
> > The child needs a way to recognize itself, and `0` is never a valid child pid. The parent *must* receive the child's pid because it has no other way to name that child for `waitpid`.

> [!question] 2. Discrimination  
> A program calls `fork()` once. Before the call it ran `char *buf = malloc(16); strcpy(buf, "hi");`. After the call the child runs `buf[0] = 'X';` and then `_exit(0)`. The parent later prints `buf`. What does the parent print, and is `buf` a pointer to shared memory? Contrast this with what the open-file offset does.
>
> > [!check]- Answer & Why  
> > The parent prints `hi`. The pointer *value* is copied, and in each process that same numeric address refers to that process's *own* copy of the heap block. The child's write changes only the child's copy.
> >
> > The open-file offset behaves differently because the descriptor table entries refer to one shared kernel object. Memory is private after the fork; the open file (and its offset) is shared.

> [!question] 3. Novel transfer: the unaided gate  
> **Write from a blank file** a C program with a function `int run_children(int n)` that forks `n` children, where child `i` calls `_exit(10 + i)`. The parent must collect **each** child's exit status, print it, retry if the wait is interrupted, and leave **no zombies**. Use a heap array for the pids (`malloc` with `sizeof *p`, checked, and freed). Compile with `gcc -Wall -Wextra -g -fsanitize=address` and run. Check your answer against the key only after you have run it.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > #include <errno.h>
> > #include <stdio.h>
> > #include <stdlib.h>
> > #include <sys/types.h>
> > #include <sys/wait.h>
> > #include <unistd.h>
> >
> > static int run_children(int n) {
> >     pid_t *pids = malloc((size_t)n * sizeof *pids);
> >     if (pids == NULL) { perror("malloc"); return 1; }
> >
> >     int started = 0, failures = 0;
> >     for (int i = 0; i < n; i++) {
> >         pid_t pid = fork();
> >         if (pid < 0) { perror("fork"); failures++; break; }
> >         if (pid == 0) _exit(10 + i);      /* child ends, never loops */
> >         pids[started++] = pid;            /* parent remembers it */
> >     }
> >
> >     for (int i = 0; i < started; i++) {   /* reap every child we made */
> >         int status;
> >         pid_t r;
> >         do { r = waitpid(pids[i], &status, 0); }
> >         while (r < 0 && errno == EINTR);
> >         if (r < 0) { perror("waitpid"); failures++; continue; }
> >         if (WIFEXITED(status))
> >             printf("child %d exited with %d\n", (int)r, WEXITSTATUS(status));
> >         else { printf("child %d ended abnormally\n", (int)r); failures++; }
> >     }
> >
> >     free(pids);
> >     return failures ? 1 : 0;
> > }
> >
> > int main(void) { return run_children(5); }
> > ```
> >
> > **Why each part matters:**
> >
> > - `_exit` inside the `pid == 0` branch prevents the explosion from Case C.
> > - Counting `started` (not `n`) means that if `fork` fails midway, the second loop waits only for children that exist, and none is left unreaped.
> > - The second loop waits for each recorded pid, so every exit record is collected: no zombies.
> > - The `EINTR` retry is the same pattern as in robust `read`/`write`.
> > - Only `_exit(10 + i)` values 10–14 appear, but the *order* in which children actually finish may vary. Because the parent waits by specific pid in creation order, the *printed* order is always creation order. That is a property of your loop, not of the kernel.
> > - The child never calls `free(pids)`: the kernel reclaims all of a process's memory when it ends, and the parent frees its own copy.

> [!question] 4. Spiral link (heap contract and file descriptors)  
> (a) After `fork`, the parent frees a `malloc`'d block. Does this free the child's copy of the block? (b) The child closes a descriptor it received at the fork. Is the file closed for the parent? Use the malloc/free contract from ch04.it02 and the descriptor table from ch06.it01.
>
> > [!check]- Answer & Why  
> > (a) **No.** `free` returns a block to *that process's* allocator, and each process has its own heap copy. The child's copy remains valid in the child; each process owes its own `free`, or the process ends and the kernel reclaims everything.
> >
> > (b) **No.** `close` removes only the *child's* table entry. The parent's entry still refers to the same open file, and the file stays open until every entry referring to it is closed. Resources split into **per-process copies** (memory, table entries) and **shared kernel objects** (the open file and its offset).

---

### Retention Anchors

**Primitives**

- `fork()` = one call, two returns in two processes: `> 0` parent (child's pid), `0` child, `-1` failure (no child).
- Memory after fork: **copied and then private**. Open files: **shared** (one offset).
- `waitpid(pid, &status, 0)` blocks until that child ends; `wait(&status)` takes whichever child ends first.
- Decode `status` with `WIFEXITED` then `WEXITSTATUS`; codes are 0–255. Retry on `EINTR`; `ECHILD` means no children remain.
- **Zombie** = ended child whose exit record has not been collected. **Reap** it by waiting.

**Causal edges**

- Child ends → kernel keeps (pid, status) → parent's `wait` returns it → record deleted.
- Child lacks `_exit` → falls into the parent's code → extra processes multiply.
- `waitpid` before an action → that action is ordered after the child's end.
- Unflushed `printf` buffer is copied by `fork` → child's normal exit flushes it → duplicate text. `_exit` (or `fflush` before the fork) prevents it.

**Refuted misconceptions**

- ✗ "`fork` returns twice in the same process." ✓ One call, two returns, in two different processes.
- ✗ "Parent and child share variables." ✓ Each has its own copy of all memory; only open files are shared.

**Boundary**

- Without synchronization (`wait`), the order of output between parent and child, and between siblings, is **not deterministic**. `wait` orders a child's end before the parent's continuation, and nothing else.
