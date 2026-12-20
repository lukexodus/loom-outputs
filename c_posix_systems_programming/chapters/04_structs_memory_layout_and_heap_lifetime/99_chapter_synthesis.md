## Chapter 4 Synthesis: Structs, Memory Layout, and Heap Lifetime

This chapter follows one question through four units: **how big is this object, where does it live, how long does it live, and who must clean it up?** Layout decides the number you pass to `malloc`. The heap contract decides how you get the block and give it back. Lifetime bugs are what happens when you break that contract. Ownership discipline is how you keep it when things can fail.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  subgraph L["Unit 1: Layout"]
    A["Member order"] --> B["Cursor position at each member"]
    B --> C["Padding inserted: gaps and tail"]
    C --> D["sizeof: multiple of struct alignment"]
  end

  subgraph H["Unit 2: Heap contract"]
    E["Object must outlive its function"] --> F["Heap, not stack"]
    F --> G["malloc sizeof *p or calloc count size"]
    G --> H1["Check for NULL"]
    H1 --> I["Use the object"]
    I --> J["free p exactly as returned"]
  end

  subgraph B1["Unit 3: Lifetime bugs"]
    K["Use-after-free"]
    L1["Double free"]
    M["Dangling pointer"]
    N["Leak"]
  end

  subgraph O["Unit 4: Ownership and cleanup"]
    P["One owner per block"]
    Q["realloc with a temporary"]
    R["Cleanup labels in reverse order"]
    S["Free children before parent"]
  end

  D -->|"supplies the byte count"| G
  C -->|"tail padding keeps array elements aligned"| G
  D -->|"by value copies sizeof bytes, by pointer passes 8"| E

  J -->|"free never changes your pointer"| K
  J -->|"aliases keep stale address"| K
  J -->|"second free of same address"| L1
  F -->|"returning address of a local"| M
  G -->|"last pointer lost or overwritten"| N

  K --> P
  L1 --> P
  N --> P
  M --> E
  P --> Q
  P --> R
  R --> S
  Q -->|"growing can move the block, so old pointers dangle"| M
  R -->|"early return after first acquisition"| N
  S -->|"freeing parent first"| K
```

**How to read the map.**

- The left-to-right story is: layout gives a size, the size feeds the allocator call, and the pointer returned becomes something you must track.
- Every bug in Unit 3 comes from the same fact: `free` changes the block and the allocator's records, never your pointer variables.
- Unit 4 is the discipline that makes Unit 3 bugs structurally hard to write: one owner, a temporary for `realloc`, and cleanup labels in reverse order.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **`malloc` vs `calloc`** | A: you will fill every byte or member yourself before reading. | B: you need zeroed memory, or you are computing `count * size` from a variable. | `malloc` memory is unspecified, so a first run showing zeros proves nothing. `malloc(n * size)` can wrap and silently under-allocate. |
| **By value vs by pointer (struct arguments)** | A (value): the callee should work on a private copy of `sizeof` bytes. | B (pointer): the callee must change the caller's object, or the struct is large. | Editing a by-value copy never reaches the caller. Passing a pointer you meant to protect lets the callee modify it. |
| **Stack object vs heap object** | A: the object is only needed until the function returns. | B: the object must outlive the function that creates it. | Returning `&local` gives a dangling pointer. Using the heap for everything creates cleanup duty you did not need. |
| **Gap padding vs tail padding** | A: padding between members, inserted so each member's offset is divisible by its alignment. | B: padding at the end, inserted so `sizeof` is a multiple of the struct's alignment. | Ignoring tail padding gets array arithmetic wrong: element `i` is at `i * sizeof`, and tail padding keeps every element's members aligned. |
| **`sizeof` / `offsetof` vs remembered numbers** | A: always, in source code. | B: only as a worked-out check on paper for one platform. | Hard-coded numbers break when the layout changes. Writing raw structs to disk or network bakes in one implementation's padding. |
| **`free(p)` vs `p = NULL;`** | A: `free(p)` releases the block. | B: `p = NULL;` makes that one variable safe to test and harmless to free again. | `free` alone leaves `p` stale. `p = NULL` alone is a leak. NULL on one pointer does nothing for its aliases. |
| **Use-after-free vs dangling pointer** | A: the object was heap memory that was explicitly freed. | B: the object's lifetime ended for any reason, including a popped stack frame. | Treating "dangling" as only a heap problem makes you miss `return &local;`. |
| **Double free vs leak** | A (double free): the same block is released twice. | B (leak): the block is never released and no pointer remains. | These are opposite errors: too many `free`s versus too few. "Fixing" a leak by adding a `free` on a path that already freed creates a double free. |
| **`p = realloc(p, n)` vs temporary** | A: never, for the pointer that is your only handle. | B: `tmp = realloc(p, n); if (tmp == NULL) {...} p = tmp;` | On failure `realloc` returns `NULL` and leaves the old block alive, so the direct form overwrites your only pointer and leaks it. |
| **Early `return` vs single-exit cleanup** | A: when nothing has been acquired yet. | B: when two or more things are acquired and a later step can fail. | An early return after the first acquisition leaks it. A label for the acquisition that *failed* frees nothing. |
| **Pointer into array vs index into array** | A: a pointer is fine while the array cannot move. | B: an index survives `realloc`, because you re-derive the address from the current base. | After a grow, an interior pointer may reference the old, freed block. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: The helpful constructor.**
>
> 
>
```c
struct Rec { char tag; int id; char flag; };

struct Rec *make_rec(int id) {
    struct Rec r;
    r.tag = 'A';
    r.id = id;
    r.flag = 1;
    return &r;
}
```
>
> (a) Work out each member's offset and `sizeof(struct Rec)` on x86-64 Linux. (b) Name the bug in `make_rec` and say why it might appear to work in a quick test. (c) Rewrite the function correctly. (d) Reorder the members to make the struct smaller and give the new size.

> [!check]- Answer & Why  
> **(a)** `tag` is at offset 0. `id` needs an offset divisible by 4, so 3 bytes of padding follow `tag` and `id` lands at 4. `flag` follows at 8. The struct's alignment is 4 (its largest member), so 9 bytes round up to **`sizeof` = 12**, with 3 bytes of tail padding. The member sizes sum to only 6.
>
> **(b)** It returns the address of a local variable, which is a **dangling pointer**. `ret` only moves `rsp`, so the bytes of `r` stay in place until the next function call overwrites that stack area. A quick test that reads the result immediately may still see `'A'`, but the object's lifetime has already ended.
>
> **(c)** The object must outlive the function, so it belongs on the heap:
>
> 
>
```c
struct Rec *make_rec(int id) {
    struct Rec *r = malloc(sizeof *r);
    if (r == NULL) return NULL;
    r->tag = 'A';
    r->id = id;
    r->flag = 1;
    return r;
}
```
>
> `sizeof *r` follows `r`'s type, and the `NULL` check comes before any write. The caller now owns the block and must `free` it.
>
> **(d)** Put `id` first: `id` at 0, `tag` at 4, `flag` at 5. That is 6 bytes, rounded up to a multiple of 4, so **`sizeof` = 8**. The size went from 12 to 8 because member order changes where the cursor is when each member arrives.

> [!question]  
> **Problem 2: Growing an array.**
>
> 
>
```c
int *a = malloc(n * sizeof(int));
a[0] = 1;
int *first = &a[0];

a = realloc(a, 2 * n * sizeof(int));
*first = 5;
```
>
> Find every problem that could cause a crash, a leak, or silent corruption, and say which unit's rule each one breaks. Then write a safe version.

> [!check]- Answer & Why  
> There are four problems.
>
> 1. **No `NULL` check after `malloc`.** `a[0] = 1;` writes through a pointer that may be `NULL`. This breaks the heap contract.
> 2. **Unchecked multiplication.** `n * sizeof(int)` is unsigned and wraps for a huge `n`, so the block can be silently too small. Use `calloc(n, sizeof *a)`, or check `n > SIZE_MAX / sizeof *a` first. The same applies to `2 * n * ...`.
> 3. **`a = realloc(a, ...)` overwrites the only pointer.** If `realloc` fails, it returns `NULL` and leaves the old block alive. You have just lost your only handle to it, which is a leak, and `a` is now `NULL`.
> 4. **`first` may dangle.** `realloc` can move the block. If it does, `first` points into the old, released block, so `*first = 5;` is a use-after-free. It may "work" until the allocator reuses that memory.
>
> Safe version:
>
> 
>
```c
int *a = calloc(n, sizeof *a);
if (a == NULL) { /* handle failure */ }
a[0] = 1;

if (n > SIZE_MAX / 2 / sizeof *a) { /* handle overflow */ }
int *tmp = realloc(a, 2 * n * sizeof *tmp);
if (tmp == NULL) { free(a); /* handle failure */ }
a = tmp;
a[0] = 5;      /* re-derive from the new base, or use an index */
```
>
> The key habits are a temporary for `realloc`, a commit only after the check, and indices (or fresh addresses) after any grow.

> [!question]  
> **Problem 3: Two blocks, one constructor.**
>
> 
>
```c
struct Buffer { size_t cap; char *data; };

struct Buffer *buf_new(size_t cap) {
    struct Buffer *b = malloc(sizeof *b);
    b->data = malloc(cap);
    if (b == NULL || b->data == NULL) return NULL;
    b->cap = cap;
    return b;
}

void buf_free(struct Buffer *b) {
    free(b);
    free(b->data);
}
```
>
> (a) What is `sizeof(struct Buffer)`? (b) List every bug. (c) Rewrite both functions correctly using the single-exit cleanup style.

> [!check]- Answer & Why  
> **(a)** `cap` is 8 bytes at offset 0 and `data` is an 8-byte pointer at offset 8, so there is no padding and **`sizeof` = 16**.
>
> **(b)**
>
> - `b->data = ...` dereferences `b` *before* the `NULL` check. If the first `malloc` failed, this writes through `NULL`.
> - If the second `malloc` fails, `return NULL` **leaks `b`**. The caller gets `NULL` and has no pointer to the struct.
> - `buf_free` frees the parent first, then reads `b->data` from freed memory. That is a **use-after-free**, and it breaks the rule "free children before parent".
> - There is also no `NULL` tolerance in `buf_free`, though `free(NULL)` itself is fine.
>
> **(c)**
>
> 
>
```c
struct Buffer *buf_new(size_t cap) {
    struct Buffer *b = malloc(sizeof *b);
    if (b == NULL) return NULL;          /* nothing held yet: plain return is fine */

    b->data = malloc(cap);
    if (b->data == NULL) goto free_b;    /* b is held, data is not */

    b->cap = cap;
    return b;                            /* success: ownership moves to caller */

free_b:
    free(b);
    return NULL;
}

void buf_free(struct Buffer *b) {
    if (b == NULL) return;
    free(b->data);                       /* child first */
    free(b);                             /* then parent */
}
```
>
> The label `free_b` means "`b` is held, nothing after it is." There is no label for `data`, because its acquisition failed and nothing needs freeing. A third acquisition would add one new label and change one jump. Every `buf_new` should be paired with a `buf_free` written at the same time.

> [!question]  
> **Problem 4: The array of pairs.**
>
> 
>
```c
struct Pair { char c; double d; };

struct Pair *arr = calloc(3, sizeof *arr);
if (arr == NULL) { /* ... */ }
struct Pair *second = &arr[1];

second->d = 2.5;
free(second);        /* line A */
free(arr);           /* line B */
arr = NULL;
second->d = 9.0;     /* line C */
```
>
> (a) What are `sizeof(struct Pair)` and the total bytes `calloc` provides? At what byte offset from the start of the block is `second->d`? (b) Why does the struct need tail padding when it is used in an array? (c) What is wrong with lines A, B, and C?

> [!check]- Answer & Why  
> **(a)** `c` is at 0, then 7 bytes of padding, so `d` (alignment 8) is at 8. The struct's alignment is 8 and its members end at 16, so **`sizeof` = 16**. `calloc` provides 3 × 16 = **48 bytes**, all zero. `second` is at byte 16, and `second->d` is at 16 + 8 = **byte 24**.
>
> **(b)** Element `i` starts at `i * sizeof`. Without tail padding, `sizeof` would be 9, so element 1 would start at byte 9 and its `d` would land at 17, which is not divisible by 8. Tail padding makes `sizeof` a multiple of the struct's alignment, so every element's members stay aligned.
>
> **(c)**
>
> - **Line A** is invalid. `free` accepts only an address exactly as returned by `malloc`/`calloc` (or `NULL`). `second` is an interior address of the array, so this is undefined behavior.
> - **Line B** would be correct on its own.
> - **Line C** is a **use-after-free through an alias**. `arr = NULL;` fixes only the variable `arr`. `second` still holds the old address, since `free` never changes pointer variables. Writing through it may corrupt whatever the allocator puts there next.
>
> Fix: delete line A, free once with `free(arr); arr = NULL;`, and do not use `second` afterward. Set it to `NULL` too if it is still in scope.

### Novel Transfer Challenge

> [!question]  
> You are writing a small **name table** for a game server. Each entry stores a flag, an owned name string, and an id. The table owns an array of entries that grows on demand.
>
> 
>
```c
struct Entry { char flag; char *name; int id; };
struct Table { struct Entry *items; size_t len; size_t cap; };

int table_add(struct Table *t, const char *s, int id) {
    if (t->len == t->cap) {
        t->items = realloc(t->items, t->cap * 2 * sizeof *t->items);
        t->cap *= 2;
    }
    struct Entry *e = &t->items[t->len];
    e->name = malloc(strlen(s) + 1);
    strcpy(e->name, s);
    e->id = id;
    t->len++;
    return 0;
}
```
>
> (a) Compute `sizeof(struct Entry)` and offsets as written, then reorder the members to shrink it. (b) List every block of heap memory in a fully populated table and say who owns each. (c) Find the bugs in `table_add`. (d) Write a corrected `table_add` that returns `-1` on failure without leaking or corrupting the table. (e) Write `table_destroy`. (f) A caller holds `struct Entry *e = &t->items[0];` and then calls `table_add`. What can go wrong, and what should the caller do instead?

> [!check]- Answer & Why  
> **(a)** As written: `flag` at 0, then 7 bytes of padding, `name` at 8, `id` at 16, then 4 bytes of tail padding. The struct alignment is 8, so **`sizeof` = 24**. Reordered to `name`, `id`, `flag`: `name` at 0, `id` at 8, `flag` at 12, and 13 bytes round up to **`sizeof` = 16**. That saves 8 bytes per entry, and across an array of thousands of entries it adds up.
>
> **(b)** The `Table` struct itself is wherever the caller put it (stack or heap, the caller's decision). On the heap there is **one block for `items`**, owned by the table, plus **one block per entry for `name`**, each owned by that entry. Ownership is exactly one owner per block: the entry owns its string, and the table owns the array that holds the entries.
>
> **(c)** The bugs:
>
> 1. `t->items = realloc(...)` overwrites the only pointer to the array. On failure the old array leaks and `items` becomes `NULL`, and the next line then writes through it.
> 2. The size `t->cap * 2 * sizeof *t->items` is never checked for overflow.
> 3. If `cap` is 0, doubling gives 0 forever, so the table never grows.
> 4. The `malloc` for `name` is never checked, so `strcpy` can write through `NULL`.
> 5. If the table doesn't grow and a later step fails, `len` must not already have been incremented. It is incremented last here, which is correct, so keep it that way.
>
> **(d)**
>
> 
>
```c
int table_add(struct Table *t, const char *s, int id) {
    if (t->len == t->cap) {
        if (t->cap > SIZE_MAX / 2 / sizeof *t->items) return -1;
        size_t newcap = t->cap ? t->cap * 2 : 4;
        struct Entry *tmp = realloc(t->items, newcap * sizeof *tmp);
        if (tmp == NULL) return -1;     /* old t->items is still valid and still owned */
        t->items = tmp;
        t->cap = newcap;
    }

    size_t n = strlen(s) + 1;
    char *copy = malloc(n);
    if (copy == NULL) return -1;        /* table is still consistent: grown array is fine */

    struct Entry *e = &t->items[t->len];
    memcpy(copy, s, n);
    e->name = copy;
    e->id = id;
    e->flag = 0;
    t->len++;                           /* commit last */
    return 0;
}
```
>
> Two things make this safe. First, `realloc` goes through a temporary, so a failure leaves the table untouched. Second, once the array has grown, a later `malloc` failure needs no undo step: a bigger array with the same `len` is still a valid table. The table is only changed (`t->len++`) after everything that can fail has succeeded, which is the "success path transfers ownership" invariant.
>
> **(e)**
>
> 
>
```c
void table_destroy(struct Table *t) {
    for (size_t i = 0; i < t->len; i++)
        free(t->items[i].name);         /* children first */
    free(t->items);                     /* then the array */
    t->items = NULL;
    t->len = t->cap = 0;
}
```
>
> Freeing `items` first would make every `t->items[i].name` a read from freed memory, and the strings would leak because no pointer to them would remain. If the `Table` struct itself was heap-allocated, the caller frees it last.
>
> **(f)** If `table_add` grows the array, `realloc` may move it, and `e` then points into the old block that has been released. Reading or writing `*e` afterward is a use-after-free that may seem to work until the memory is reused. The caller should **keep an index** (`size_t i = 0;`) and re-derive `&t->items[i]` after every call that might grow the table.
>
> This single scenario uses all four units. Layout decides the size passed to `realloc` and how much memory each entry costs. The heap contract governs each `malloc` and `free`. Lifetime bugs show up as the stale `e` and the leaked array. Ownership discipline gives the temporary, the commit-last rule, and the child-before-parent destroy order.
