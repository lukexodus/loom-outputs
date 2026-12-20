## Ownership, realloc, and Error-Path Cleanup

### Advance Organizer

**Goal.** Write a function that makes several heap allocations and, on *every* failure route, leaves nothing behind: the caller gets either a complete working object or `NULL`, and no block is leaked. You will also grow a heap array with `realloc` without losing it.

**Refreshers.**

- From ch04.it02: `malloc` can return `NULL`, and every successful block must be passed to `free` exactly once.
- From ch04.it03: a *leak* is a block whose last pointer was lost, and a *dangling pointer* still holds the address of a block that has been freed.
- From ch03.it05: a pointer-to-pointer such as `int **` lets a function change a pointer that belongs to its caller.

**Three new ideas.**

1. Ownership, and pairing every create with a destroy.
2. `realloc` may move the block, which invalidates the old pointer.
3. Single-exit cleanup with `goto`.

**Applies when** a function *acquires* (obtains by allocating) two or more things, and any step after the first can fail.

> [!question] Entry Prediction  
> Here is a constructor (a function that builds an object) for a struct that owns a heap buffer. The helper `xmalloc` works like `malloc`, but the test harness makes the **second** call fail on purpose.
>
> 
>
```c
struct Buf { char *data; size_t len; };   /* 16 bytes on x86-64 */

struct Buf *buf_new(size_t len) {
    struct Buf *b = xmalloc(sizeof *b);      /* call 1: succeeds */
    if (b == NULL) return NULL;
    b->data = xmalloc(len);                  /* call 2: returns NULL */
    if (b->data == NULL) return NULL;
    b->len = len;
    return b;
}
```
>
> The caller does `struct Buf *b = buf_new(64);` and gets `NULL`. How many heap blocks are still allocated, and can the caller free them?
>
> > [!check]- Answer & Why  
> > One block (the 16-byte `struct Buf`) is still allocated, and the caller cannot free it. Step 1 succeeded and step 2 failed. The `return NULL` then destroyed the only variable, `b`, that held the first block's address, so the block is leaked. The caller's `NULL` says "I have nothing for you" and gives it no address to free. The function has to clean up for itself before returning, even though it had barely started.

### Conceptual Why + Worked Example

#### Why: ownership

A heap block has an **owner**: the one variable or struct field that is responsible for calling `free` on it. The rule is **exactly one owner at a time**.

- **Create/destroy pairing.** Every function that builds an object (`buf_new`) has a partner that tears it down (`buf_free`). Inside any function, every acquire needs a matching **release** (a `free`) on every route out.
- **Ownership moves.** Returning a pointer on success hands ownership to the caller.
- **On failure, nothing moves.** The caller received `NULL`, so it cannot free anything. The function must release everything it holds before returning. The contract is *all or nothing*.

Here is who owns what while `buf_new` runs:

| Moment | `b` (block A, the struct) | `b->data` (block B) | Owner of A | Owner of B |
| --- | --- | --- | --- | --- |
| Before the call | n/a | n/a | none | none |
| After call 1 | valid address | garbage (never set) | local `b` | none |
| After call 2 succeeds | valid | valid | local `b` | field `b->data` |
| After `return b` | (local gone) | valid | caller | the struct, which the caller owns |

The destroy partner mirrors this in reverse. It frees the **children first**, then the parent. After `free(b)` you must not read `b->data`.

```c
void buf_free(struct Buf *b) {
    if (b == NULL) return;
    xfree(b->data);   /* child first */
    xfree(b);         /* then the parent */
}
```

#### Worked Example 1: the leak, traced

Save this as `buf.c`. It is a runnable experiment. `live` counts blocks allocated and not yet freed, so a leak shows up as a number that stays above zero.

```c
#include <stdio.h>
#include <stdlib.h>

static int live = 0;      /* blocks currently allocated */
static int calls = 0;     /* allocation requests so far */
static int fail_on = 0;   /* make this request number fail (0 = never) */

static void *xmalloc(size_t n) {
    calls++;
    if (calls == fail_on) return NULL;    /* pretend the heap is exhausted */
    void *p = malloc(n);
    if (p != NULL) live++;
    return p;
}
static void xfree(void *p) { if (p != NULL) live--; free(p); }

struct Buf { char *data; size_t len; };

/* buf_new from the prediction goes here, then buf_free from above */

int main(void) {
    fail_on = 2;
    struct Buf *b = buf_new(64);
    printf("b=%p live=%d\n", (void *)b, live);
    buf_free(b);
    printf("after free: live=%d\n", live);
    return 0;
}
```

Build it with `gcc -Wall -Wextra -o buf buf.c && ./buf`. This is the trace of the **unfixed** `buf_new`:

| Step | Code | Blocks held | `live` | Pointers that reach them |
| --- | --- | --- | --- | --- |
| 1 | `b = xmalloc(sizeof *b)` | A (16 B) | 1 | local `b` |
| 2 | `b->data = xmalloc(len)` → `NULL` | A | 1 | `b`; `b->data` is `NULL` |
| 3 | `return NULL` | A | 1 | **none** (`b` died) |

Expected output: `b=(nil) live=1`, then `after free: live=1`. The exact text for a null address (`(nil)` here) depends on the C library. `buf_free(NULL)` does nothing, so no free ever happens.

> **Misconception refuted: "returning early on error is harmless if the real work hasn't started."** Nothing here had started, and it still leaked. What matters is what the function **holds at the moment it returns**, not how much work it has done. Every `return` is an exit that must release everything acquired so far.

#### The fix: one exit path, labels in reverse order

A **label** is a name followed by a colon (`undo_b:`) that marks a line. `goto undo_b;` jumps to that line within the same function. Put the undo steps in reverse order of acquisition. Each label frees one thing and then **falls through** (execution continues into the next line) into the earlier undo steps.

```c
struct Buf *buf_new(size_t len) {
    struct Buf *b = xmalloc(sizeof *b);
    if (b == NULL)
        goto out;               /* holding nothing yet */
    b->data = xmalloc(len);
    if (b->data == NULL)
        goto undo_b;            /* holding only b */
    b->len = len;
    return b;                   /* success: ownership moves to the caller */

undo_b:
    xfree(b);
out:
    return NULL;
}
```

```mermaid
flowchart TD
  A["acquire b"] -->|"NULL"| OUT["out: return NULL"]
  A -->|"ok"| B["acquire b->data"]
  B -->|"NULL"| UB["undo_b: free b"]
  B -->|"ok"| S["return b (ownership moves)"]
  UB --> OUT
```

Reading the diagram, a jump to a label means "everything acquired *before* this label's step is held, and nothing after it is". Failing at call 2 jumps to `undo_b`, which frees `b` and falls into `out`. Run it again and you should get `b=(nil) live=0`. Change `fail_on` to `0`, `1`, and `2`. `live` should be `0` after `buf_free` every time.

**Why `goto` and not nested `if`s?** Duplicated `free` calls in each `return` drift out of sync when you add a third acquisition. One ordered ladder of labels is edited in one place.

### Faded Example

A record owns three blocks: the struct, a copy of a name, and an array of scores. Fill in the six blanks.

> [!question]
>
> 
>
```c
struct Record { char *name; int *scores; size_t n; };

/* assume n > 0 and n is small enough that n * sizeof(int) cannot wrap */
struct Record *record_new(const char *name, size_t n) {
    struct Record *r = xmalloc(sizeof *r);
    if (r == NULL)
        goto fail;
    r->name = xmalloc(strlen(name) + 1);
    if (r->name == NULL)
        goto __A__;
    r->scores = xmalloc(n * sizeof *r->scores);
    if (r->scores == NULL)
        goto __B__;
    memcpy(r->name, name, strlen(name) + 1);
    r->n = n;
    return r;

__C__:
    __D__;
__E__:
    __F__;
fail:
    return NULL;
}
```
>
> Candidate labels are `free_r` and `free_name`. Candidate statements are `xfree(r)` and `xfree(r->name)`. There is no label for `scores`. Why not?
>
> > [!check]- Answer & Why
> >
> > - **A** = `free_r`. When `name` fails, only `r` is held.
> > - **B** = `free_name`. When `scores` fails, `r` and `name` are held.
> > - **C** = `free_name`, **D** = `xfree(r->name)`.
> > - **E** = `free_r`, **F** = `xfree(r)`.
> >
> > Labels sit in reverse order of acquisition, so the `name` undo comes first and falls through into the `r` undo. A jump from the `scores` failure lands at `free_name`, which frees `name`, then falls into `free_r`, then reaches `fail`. There is no `scores` label because a failure at the `scores` step means there is nothing of `scores` to free, and the success path never reaches the ladder. Freeing `r->name` before `r` also respects the children-first rule.

### Worked Example 2: `realloc` and pointer invalidation

`realloc(p, n)` asks for a block of `n` bytes holding a copy of `p`'s old contents. It has three outcomes:

| Outcome | Returns | What happens to the old block |
| --- | --- | --- |
| Grew in place | same address | it *is* the new block |
| Moved | a different address | `realloc` frees the old block; **every old pointer into it dangles** |
| Failed | `NULL` | **untouched and still yours** |

Here is a trace of an array growing, with illustrative addresses:

| Step | `arr` | `first` (`= &arr[0]`) | Heap |
| --- | --- | --- | --- |
| Start, capacity 4 | `0x5000` | `0x5000` | block at `0x5000` |
| `arr = realloc(arr, 8 * sizeof *arr)` succeeds and moves | `0x7000` | `0x5000` (**dangling**) | `0x7000` live, `0x5000` freed |
| Same call but it **fails** | `NULL` | `0x5000` (still valid) | `0x5000` live, **now unreachable via `arr`** |

> **Misconception refuted: "`p = realloc(p, n)` is always safe."** When it fails, the assignment overwrites your only pointer with `NULL`. The old block is still allocated, but you can no longer reach it, so it is leaked. On success, pointers you saved into the old block are dangling.

The boundary rule is to **assign the result to a temporary first**:

```c
#include <stdint.h>

/* Ensure *arr can hold `want` ints. Returns 0 on success, -1 on failure.
   On failure *arr and *cap are unchanged and *arr is still valid and owned. */
int ints_reserve(int **arr, size_t *cap, size_t want) {
    if (want <= *cap) return 0;
    if (want > SIZE_MAX / sizeof **arr) return -1;    /* multiplication would wrap */
    int *tmp = realloc(*arr, want * sizeof **arr);
    if (tmp == NULL) return -1;                       /* old block still ours */
    *arr = tmp;                                       /* commit only after success */
    *cap = want;
    return 0;
}
```

Why this works:

- The temporary `tmp` holds the answer, so `*arr` is never overwritten with `NULL`.
- `*arr` and `*cap` change only after success, so the pair stays consistent.
- `realloc(NULL, n)` behaves like `malloc(n)`, so a fresh empty array (`*arr == NULL`, `*cap == 0`) works too.

After a successful call, re-derive any pointer into the array from `*arr` (for example `*arr + i`) or keep an index instead of a pointer.

### Boundary Conditions & Failure Modes

- **Release only what you hold.** Labels free things that were *acquired*. Freeing a field you never set frees garbage, which is undefined behavior.
- **Children before parent.** After `free(r)` you cannot safely read `r->name`.
- **One owner.** If two variables both think they own a block, you get a double free. If neither does, you get a leak. After handing a block over (a transfer), the giver must not free it.
- **`realloc` size zero.** Implementation-defined before C23 and undefined in C23. Never pass `0`.
- **Size overflow.** `want * sizeof *p` can wrap around in `size_t`, so allocate a *small* block and write past it. Check against `SIZE_MAX / sizeof *p` first.
- **`malloc(0)`** may legitimately return `NULL`, which a naive error check would treat as failure. Reject zero sizes up front, or decide what they mean.
- **A successful `realloc` kills the old pointer.** If a failable step comes *after* it, you must commit the new pointer before failing, or put the `realloc` last among failable steps.
- **`goto` here is a narrow pattern.** It is for forward jumps to cleanup in one function. It is not a general replacement for loops and `if`.
- **Alternative style.** Initialize every pointer to `NULL` at the top and use one `cleanup:` label that calls `free` on all of them. This is valid because `free(NULL)` does nothing. It needs care on the success path so you do not free what you are returning.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem 1 (unassisted, from a blank file).** Write `matrix_new(size_t rows, size_t cols)` and `matrix_free`. The struct is:
>
> 
>
```c
struct Matrix { size_t rows, cols; double *cells; double **row; };
```
>
> `matrix_new` acquires three blocks, in this order: the struct, `cells` (`rows * cols` doubles), then `row` (`rows` pointers). On success, `row[i]` points at `cells + i * cols`. Return `NULL` with no leaked block on any failure. Reject zero dimensions and any size multiplication that could wrap.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > struct Matrix *matrix_new(size_t rows, size_t cols) {
> >     if (rows == 0 || cols == 0) return NULL;
> >     if (rows > SIZE_MAX / sizeof(double *)) return NULL;
> >     if (cols > SIZE_MAX / sizeof(double) / rows) return NULL;
> >
> >     struct Matrix *m = malloc(sizeof *m);
> >     if (m == NULL)
> >         goto fail;
> >     m->cells = malloc(rows * cols * sizeof *m->cells);
> >     if (m->cells == NULL)
> >         goto free_m;
> >     m->row = malloc(rows * sizeof *m->row);
> >     if (m->row == NULL)
> >         goto free_cells;
> >
> >     m->rows = rows;
> >     m->cols = cols;
> >     for (size_t i = 0; i < rows; i++)
> >         m->row[i] = m->cells + i * cols;
> >     return m;
> >
> > free_cells:
> >     free(m->cells);
> > free_m:
> >     free(m);
> > fail:
> >     return NULL;
> > }
> >
> > void matrix_free(struct Matrix *m) {
> >     if (m == NULL) return;
> >     free(m->row);      /* children first */
> >     free(m->cells);
> >     free(m);
> > }
> > ```
> >
> > The size checks come first, before anything is acquired, so they need no cleanup. The three labels run in reverse acquisition order: the `row` failure frees `cells` then `m`, the `cells` failure frees `m`, and the first failure frees nothing. The `cells` contents are uninitialized, so a caller must write before reading. `matrix_free` mirrors the construction in reverse.
>
> **Problem 2 (transfer).** A list owns an array of owned strings. Write `int names_append(char ***list, size_t *count, const char *name)`. It must add a heap copy of `name` to the end of `*list`. If it returns `-1`, `*list` and `*count` must be unchanged and nothing may leak. Decide which step goes first and why.
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```c
> > int names_append(char ***list, size_t *count, const char *name) {
> >     if (*count >= SIZE_MAX / sizeof **list) return -1;   /* (count+1)*size would wrap */
> >     size_t len = strlen(name) + 1;
> >     char *copy = malloc(len);
> >     if (copy == NULL)
> >         return -1;
> >     char **tmp = realloc(*list, (*count + 1) * sizeof **list);
> >     if (tmp == NULL)
> >         goto free_copy;
> >     memcpy(copy, name, len);
> >     tmp[*count] = copy;      /* the list now owns the copy */
> >     *list = tmp;
> >     *count += 1;
> >     return 0;
> >
> > free_copy:
> >     free(copy);
> >     return -1;
> > }
> > ```
> >
> > The `realloc` goes **last among failable steps** and uses a temporary. If it succeeded and something failed afterwards, the old `*list` would already be freed, so you would be forced to commit `tmp` anyway. Doing the copy first means a `realloc` failure only needs one `free`. The caller's `*list` and `*count` change only in the final success lines. After `*list = tmp` the list owns `copy`, so `copy` must not be freed there.

### Retention Anchors

| Trigger you notice | What to do |
| --- | --- |
| A function acquires two or more things and can fail between them | Single exit: labels in reverse order of acquisition, each falling through |
| You write `p = realloc(p, ...)` | Stop. Use a temporary, then commit `p` after the `NULL` check |
| A pointer into an array you just grew | It may be dangling. Re-derive it from the new base or use an index |
| You add a third acquisition | Add one new label and update exactly one jump |
| You write a `new` function | Write its matching `free` function at the same time |

**Invariants.**

- Exactly one owner per block at any moment.
- A jump to a label means "everything before this undo step is held, nothing after it is".
- The success path transfers ownership and skips the cleanup ladder.

**Common error traps.**

- Believing an early `return NULL` before "real work" is harmless.
- Overwriting the only pointer with an unchecked `realloc` result.
- Freeing a parent before its children.
- Skipping the `SIZE_MAX / sizeof` check before multiplying a size.
- Adding a label for the acquisition that *failed*, which freed nothing.
