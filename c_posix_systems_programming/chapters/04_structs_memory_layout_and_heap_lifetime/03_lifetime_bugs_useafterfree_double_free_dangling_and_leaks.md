## Lifetime Bugs: Use-After-Free, Double Free, Dangling, and Leaks

### Advance Organizer

**Where you are.** In the last unit you learned the heap contract: `malloc` hands you a block of bytes, you may use it until you call `free` on it, and then the block goes back to the *allocator* (the library code behind `malloc` and `free` that tracks which blocks are in use and which are available). In this unit you learn what happens when a program breaks that contract in time: using a block after it is gone, releasing it twice, or pointing at stack storage that has already been popped.

**The problem this solves.** These bugs are dangerous because they usually do not crash at the line where you made the mistake. You will learn to find them by reasoning about *lifetimes*, not by waiting for a crash.

**Four ideas you will meet:**

| Term | Plain meaning |
| --- | --- |
| **Dangling pointer** | A pointer whose address still looks fine but whose target object no longer exists. |
| **Use-after-free** | Reading or writing through a dangling pointer to a freed heap block. |
| **Double free** | Calling `free` a second time on a block that was already freed. |
| **Leak** | A heap block that is still allocated but that no pointer in the program can reach, so nothing can ever free it. |

**Tools you already have:** the call stack (`call`, `ret`, frames, and `rsp`), undefined behavior (UB) as a contract with the optimizer, and `malloc`/`free`.

> [!question] Entry Prediction  
> Predict what this program prints. Commit to an answer for *each* of the two printed numbers before opening the key.
>
> 
>
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *p = malloc(8 * sizeof *p);
    if (p == NULL) return 1;
    for (int i = 0; i < 8; i++) p[i] = 7;
    free(p);
    printf("%d %d\n", p[0], p[7]);
    return 0;
}
```
>
> Does it crash? Does it print `7 7`?
>
> > [!check]- Answer & Why  
> > It is **undefined behavior** (UB): the C standard promises nothing. On a typical 64-bit Linux system with glibc, the output is commonly something like `<garbage> 7`, with no crash. The reason is that `free` does not erase or unmap the block. It hands the block back to the allocator, which often reuses the first few bytes of the freed block to store its own bookkeeping, such as a link to the next free block. So `p[0]` is often overwritten, while `p[7]`, far from the bookkeeping, keeps its stale `7`. The exact output depends on the allocator and its version [Inference: allocator-specific]. What is *not* allowed to be your conclusion is "freed memory always crashes when touched" or "freed memory is wiped". Two reads of the same freed block behaved differently, and neither one crashed.

---

### Concrete-to-Abstract Model

#### Two clocks, not one

Every pointer problem in this unit comes from mixing up two separate lifetimes:

1. **Object lifetime**: how long the *storage* (the bytes) is valid for your use.
   - A heap block lives from a successful `malloc` until `free`.
   - A local variable lives until its function returns (its stack frame is popped).
2. **Pointer lifetime**: how long the *variable holding the address* exists. A pointer variable is itself an object (you learned that a pointer occupies memory). Copying a pointer copies the address, not the object's validity.

Freeing a block does not touch any pointer variable. Every variable that held the address still holds it. Two pointers that hold the same address are called **aliases** of each other.

```mermaid
stateDiagram-v2
    [*] --> Alive: malloc returns address A
    Alive --> Alive: read/write through any pointer holding A
    Alive --> Freed: free(A)
    Freed --> Alive: allocator reuses A for a NEW object
    Freed --> Freed: free(A) again = double free (UB)
    Freed --> Freed: read/write through A = use-after-free (UB)
    Alive --> Unreachable: last pointer holding A overwritten or destroyed
    Unreachable --> [*]: leak (block stays allocated until the process ends)
```

#### The invariant

> **A pointer may be dereferenced only while the object it points to is alive. A block may be freed exactly once, and only while some pointer still holds its address.**

Each bug breaks one half of that rule:

| Bug | Which clock is wrong | Rule broken |
| --- | --- | --- |
| Use-after-free | Pointer used after the object's lifetime ended | Dereference only while alive |
| Dangling pointer to a stack object | Pointer outlives the frame that held the object | Dereference only while alive |
| Double free | Block released when it is already released | Free exactly once |
| Leak | Object outlives every pointer that could free it | Keep an address until you free |

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: returning the address of a local

```c
#include <stdio.h>

static int *make_counter(void) {
    int count = 10;
    return &count;          /* address of a local variable */
}

static int scribble(void) {
    int a = 777;
    return a + 1;
}

int main(void) {
    int *p = make_counter();
    int s = scribble();
    printf("%d %d\n", *p, s);
    return 0;
}
```

Compile with `gcc -Wall -Wextra -O0 -g -o lt lt.c`. The compiler warns that the function returns the address of a local variable. Treat that warning as a bug report, not noise.

**Timeline.** Recall from the call stack unit that `ret` pops a frame simply by moving `rsp` back up. Nothing is erased.

| Step | Event | Object `count` | Pointer `p` | Safe to use `*p`? |
| --- | --- | --- | --- | --- |
| 1 | `call make_counter`: frame pushed, `count = 10` stored in it | **alive** | not yet assigned | n/a |
| 2 | `return &count`: the address is copied into `rax` | alive | not yet assigned | n/a |
| 3 | `ret`: frame popped, `rsp` moves up | **dead** (bytes still physically there) | `p` = address of dead `count` | **No** |
| 4 | `call scribble`: a new frame is pushed over the same stack bytes, `a = 777` stored | dead (bytes now hold `777`) | `p` unchanged | **No** |
| 5 | `printf` reads `*p` | dead | **dangling** | **UB** |

**Why this behaves as it does.** `p` still holds the same address in steps 3 through 5. Only the stack bytes' meaning changed. At `-O0` the program commonly prints `777 778`. The "counter" you returned has been silently replaced by an unrelated function's variable. If you read `*p` *immediately* after `make_counter` returns, you will often still see `10`, which is exactly why this bug survives casual testing. At higher optimization levels, gcc may replace the returned address with `NULL` and the program may crash, because the optimizer is entitled to assume you never rely on a dead object (the UB contract from ch02.it03).

**Three valid fixes**, each making the object outlive the pointer:

```c
/* 1. Caller supplies the storage (preferred when the size is known) */
static void make_counter(int *out) { *out = 10; }

/* 2. Return by value: copy the int itself, not its address */
static int make_counter_value(void) { return 10; }

/* 3. Put the object on the heap, so it outlives the frame */
static int *make_counter_heap(void) {
    int *c = malloc(sizeof *c);
    if (c == NULL) return NULL;
    *c = 10;
    return c;               /* caller must now free it */
}
```

#### Worked example 2: use-after-free, double free, and a leak

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char *name = malloc(8);
    if (name == NULL) return 1;
    snprintf(name, 8, "Ada");

    char *alias = name;          /* second pointer, same address */
    free(name);                  /* object dies here */

    printf("%s\n", alias);        /* (a) use-after-free */
    free(alias);                  /* (b) double free */

    char *buf = malloc(100);
    buf = malloc(200);            /* (c) leak */
    free(buf);
    return 0;
}
```

| Line | Object lifetime | Pointer state | Classification | Why |
| --- | --- | --- | --- | --- |
| `free(name)` | Block A: alive -> **freed** | `name` and `alias` both still hold A | (legal) | `free` changes the block, never the pointers |
| (a) `printf("%s\n", alias)` | A is freed | `alias` holds A | **Use-after-free** | The invariant needs A alive. It may still print `Ada`, because the bytes are likely intact. |
| (b) `free(alias)` | A is freed | `alias` holds A | **Double free** | A is released twice. glibc often detects this and aborts with a message, but only when its internal checks happen to catch it. That is a defense, not a guarantee. |
| `buf = malloc(100)` | Block B alive | `buf` holds B | (legal) |  |
| (c) `buf = malloc(200)` | B alive, **no pointer holds B** | `buf` now holds C | **Leak** | Overwriting the only pointer to B made B unreachable. B can never be freed. |

The causal chain for (c): an address is the *only* handle to a heap block, so destroying the last copy of the address destroys your ability to free it. The block stays allocated until the process exits.

> [!tip] A habit with a limit  
> Writing `name = NULL;` right after `free(name);` turns a later use of `name` into an easy-to-spot NULL dereference, and `free(NULL)` is defined to do nothing. But it only fixes *that one variable*. In the example above, `alias` still holds the dead address. Setting one pointer to `NULL` cannot repair its aliases.

#### Faded practice: annotate a third program

Here is a function with **two** bugs on two different paths.

```c
#include <stdio.h>
#include <stdlib.h>

struct Node { int value; };

static void process(int v) {
    struct Node *n = malloc(sizeof *n);
    if (n == NULL) return;
    n->value = v;
    if (n->value > 3) {
        free(n);
    }
    printf("%d\n", n->value);
}
```

> [!question]  
> Step 1. For `process(5)`, mark when the object `*n` is alive and when `n` is used. Name the bug.  
> Step 2. For `process(1)`, mark the same two clocks. Name the bug.  
> Step 3. Write one corrected version that fixes both.
>
> > [!check]- Answer & Why  
> > **`process(5)`:** the object is alive from `malloc` until `free(n)` inside the `if`. The `printf` reads `n->value` *after* that, so it is a **use-after-free**. The pointer `n` still holds the address but the object is dead.  
> > **`process(1)`:** the `if` is skipped, so `free` never runs. The function returns, and `n`, a local variable, is destroyed with the frame. The block is still allocated but no pointer holds its address, so it is a **leak**. Note that a leak can exist on only *some* execution paths, which is why one passing test is not evidence of correctness.  
> > **Fix** (do the last use, then free exactly once on every path):
> >
> > 
> >
> > ```c
> > static void process(int v) {
> >     struct Node *n = malloc(sizeof *n);
> >     if (n == NULL) return;
> >     n->value = v;
> >     printf("%d\n", n->value);   /* last use first */
> >     free(n);                    /* then free, on every path */
> > }
> > ```
> >
> > The fix works because the single `free` now sits after the last use and is not hidden behind a condition.

#### Misconception repair

**Misconception 1: "Freed memory is zeroed or unmapped, so misuse always crashes."**  
*Refutation.* `free` is a bookkeeping call to the allocator. It does not clear the bytes, and it usually does not return the page to the operating system, because the allocator expects to hand the same block out again soon. Run this yourself (write it from a blank file, `reuse.c`):

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>     /* uintptr_t: an integer wide enough to hold an address */

int main(void) {
    int *p = malloc(sizeof *p);
    if (p == NULL) return 1;
    *p = 1;
    uintptr_t old_addr = (uintptr_t)p;   /* save the address as a plain integer */
    int *dangling = p;
    free(p);

    int *q = malloc(sizeof *q);           /* same size: likely reuses the block */
    if (q == NULL) return 1;
    *q = 2;
    *dangling = 99;                       /* BUG: stale write */

    printf("same address reused: %s\n", (uintptr_t)q == old_addr ? "yes" : "no");
    printf("*q = %d\n", *q);
    free(q);
    return 0;
}
```

On a typical Linux system you will see `yes` and `*q = 99`. The stale write through `dangling` silently corrupted an unrelated, perfectly valid object, and nothing crashed. We saved the address as an integer because using the *pointer value* of a freed block, even just to print it, is itself not guaranteed by the standard.

> [!question]  
> Why is "it ran without crashing" a *worse* result here than a crash? What would a different part of the program experience?
>
> > [!check]- Answer & Why  
> > The code that owns `q` would see its value change to `99` for no visible reason, and the corrupting line could be far away in the source. A crash at the buggy line points straight at the problem. A silent corruption turns into a wrong answer or a crash much later, in code that is innocent. That is the boundary of this model: **absence of a crash proves nothing about lifetime correctness.**

**Misconception 2: "A leak only matters if the program runs for a long time."**  
*Refutation.* What matters is leaked bytes *per call* times *number of calls*. A function that leaks 1,000 bytes and is called once is harmless. The same function in a loop of one million iterations leaks

$$
1000 \text{ bytes} \times 10^{6} = 10^{9} \text{ bytes} \approx 1\ \text{GB}
$$

in a program that may finish in seconds. Short programs that leak per item can exhaust memory just as readily as long-running ones. Process exit does give memory back to the operating system, but that is no excuse. A function written to leak cannot safely be reused in a loop or a server, and leaks hide real mistakes (see snippet C below, where the lost pointer was a bug in its own right).

**One more boundary.** Compile with `-fsanitize=address -g` and run the buggy programs from this unit. AddressSanitizer is built to stop the program at many of these bugs and name them. Reading its report in detail is a later skill. For now, do the reasoning yourself first, and treat a sanitizer that stays silent as "not caught", never as "correct".

---

### Exit Check (Production & Transfer)

> [!question]  
> **Q1 (causal).** After `free(p)`, the variable `p` still holds the same address as before. Using the idea of two separate lifetimes, explain why the program is wrong to dereference `p`, even when the dereference "works".
>
> > [!check]- Answer & Why  
> > `free` ends the lifetime of the *object* (the heap block) but does not alter the *pointer variable*, whose lifetime and value are unchanged. The address stays plausible, so nothing about `p` itself reveals the problem. The invariant is about the object: you may dereference only while it is alive. After `free` it is dead, so the access is UB. It may appear to work because the bytes are often still there, or because the allocator has already given the block to another object, which makes it worse. The compiler is also entitled to assume the access never happens.

> [!question]  
> **Q2 (transfer: the five-snippet gate).** For each snippet, (1) classify the bug, (2) write the object's timeline and where the pointer is misused, and (3) write the fix. Do all five before opening the key.
>
> **A**
>
> 
>
```c
char *greeting(void) {
    char buf[16];
    snprintf(buf, sizeof buf, "hello");
    return buf;
}
```
>
> **B**
>
> 
>
```c
int *p = malloc(sizeof *p);
if (p == NULL) return 1;
*p = 1;
int *q = p;
free(p);
*q = 2;
```
>
> **C**
>
> 
>
```c
char *s = malloc(32);
s = malloc(64);
free(s);
```
>
> **D**
>
> 
>
```c
void f(int err) {
    int *p = malloc(sizeof *p);
    if (p == NULL) return;
    free(p);
    if (err) free(p);
}
```
>
> **E**
>
> 
>
```c
for (int i = 0; i < 3; i++) {
    char *line = malloc(100);
    if (line == NULL) break;
    snprintf(line, 100, "row %d", i);
    puts(line);
}
```
>
> > [!check]- Answer & Why  
> > **A: dangling pointer to a stack object.** `buf` lives only during `greeting`'s frame. `return buf` hands out the address of a dead object. *Fix:* the caller supplies storage, e.g. `void greeting(char *out, size_t cap)` using `snprintf(out, cap, "hello")`. Or return a heap copy that the caller frees.  
> > **B: use-after-free through an alias.** The block is alive until `free(p)`. `*q = 2` writes through `q`, which still holds the address of a dead block. Setting `p = NULL` would not help, because `q` is the one used. *Fix:* do not write after the free; remove the `*q = 2` or move it before `free(p)`.  
> > **C: leak.** The first block (32 bytes) is alive but its only pointer was overwritten on the second line, so it is unreachable. Only the 64-byte block is freed. *Fix:* `free(s)` before reassigning, or hold the two blocks in two different pointers and free both.  
> > **D: double free.** The block dies at the first `free(p)`. When `err` is nonzero the second `free(p)` releases the same address again. *Fix:* free exactly once, e.g. remove the second `free`. (Setting `p = NULL` after the first `free` also makes the second call harmless here because `free(NULL)` does nothing, but only because no aliases exist.)  
> > **E: leak (three times).** Each iteration allocates a block, and the pointer `line` is destroyed at the end of the iteration. Three 100-byte blocks end up unreachable. *Fix:* call `free(line)` at the end of each iteration body, after the last use.  
> > Every fix works by bringing the object's lifetime and its pointers' use back into agreement.

> [!question]  
> **Q3 (unaided writing).** In a blank file, write a complete program with a function `char *make_label(int n)` that returns a heap-allocated string `"item N"`. In `main`, call it three times in a loop, print each label, and make sure the program has no leak and no use-after-free. Which line of `main` must come *after* the `puts` and *before* the end of the loop body?
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > #include <stdio.h>
> > #include <stdlib.h>
> >
> > static char *make_label(int n) {
> >     char *s = malloc(32);
> >     if (s == NULL) return NULL;
> >     snprintf(s, 32, "item %d", n);
> >     return s;                    /* heap object outlives this frame */
> > }
> >
> > int main(void) {
> >     for (int i = 0; i < 3; i++) {
> >         char *label = make_label(i);
> >         if (label == NULL) return 1;
> >         puts(label);
> >         free(label);             /* after last use, before pointer dies */
> >     }
> >     return 0;
> > }
> > ```
> >
> > `free(label)` must come after the last use (`puts`) and before the end of the iteration, where `label` is destroyed. Placing it earlier would be a use-after-free, and omitting it would leak three blocks. Returning a heap block (not `&local`) is what lets the label outlive `make_label`'s frame.

---

### Retention Anchors

**Core primitives**

- An object has a lifetime (heap: `malloc` to `free`; stack local: until the frame is popped). A pointer is a separate variable that holds an address.
- **Use-after-free:** dereferencing a pointer to a freed heap block.
- **Double free:** releasing the same block twice.
- **Dangling pointer:** a pointer to an object whose lifetime has ended, including the address of a local returned from a function.
- **Leak:** an allocated block with no remaining pointer to it.
- **Alias:** another pointer holding the same address.

**Causal edges**

- `free` changes the block and the allocator's records, never your pointer variables, so every pointer, including aliases, keeps its stale address.
- `ret` only moves `rsp`, so a popped local's bytes stay put until the next call overwrites them, making a returned `&local` appear to work briefly.
- The address is the only handle to a heap block, so overwriting or losing the last pointer makes freeing impossible.
- The optimizer may assume lifetime rules are never violated (ch02.it03), so a "working" bug at `-O0` can break at `-O2`.
- A reused freed block means a stale write corrupts a different, valid object.

**Boundary conditions**

- No crash does **not** mean no bug. A use-after-free may appear to work until the allocator reuses the memory.
- Setting a pointer to `NULL` after `free` helps only that variable, not its aliases.
- A leak may exist on only some paths, and its cost is bytes-per-call times calls, not just run time.
- Sanitizers and allocator checks are defenses that catch some cases. Your reasoning about lifetimes is the guarantee.

**Next up:** ch04.it04 builds on this by tracking which part of a program is responsible for each block and cleaning up correctly when an allocation inside a struct fails partway through.
