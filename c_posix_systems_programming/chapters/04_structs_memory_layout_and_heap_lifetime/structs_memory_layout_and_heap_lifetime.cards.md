---
deck: Learning::c_posix_systems_programming
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Struct Layout] What chain of events turns a given member order into a particular `sizeof`?
A: Member order fixes the cursor position when each member arrives, which determines how much padding is inserted before it, and the padding plus tail padding sets `sizeof`.
Extra: Reordering changes the cursor positions, which is why order can change size.

---

Q: [Ch4 / Struct Layout] Contrast: reordering struct members never changes `sizeof` vs. reordering can shrink it. Which is correct, and what limits the benefit?
A: Reordering can shrink a struct (12 versus 8 in the `char`/`int`/`short` example), but it cannot always do so (`S2` stays 16).
Extra: If the members already pack tightly or the largest-alignment member forces the final rounding, reordering has nothing left to remove.

---

Q: [Ch4 / Struct Layout] Why does a struct need tail padding when it has no further members after the last one?
A: Array element $i$ sits at $i \times \text{sizeof}$, so `sizeof` must be a multiple of the struct's alignment to keep every element's members aligned.
Extra: Without tail padding, element 1's first member could land at a misaligned offset.

---

Q: [Ch4 / Struct Layout] What determines a struct's own alignment, and how does it constrain `sizeof`?
A: Its alignment is the largest alignment among its members, and `sizeof` is always a multiple of that value.
Extra: A struct holding a `double` on x86-64 Linux is 8-aligned, so its `sizeof` is a multiple of 8.

---

Q: [Ch4 / Struct Layout] Transfer: you need the byte position of field `len` inside `struct hdr` for a debugging printout. What do you write, and why not hard-code the number?
A: Use `offsetof(struct hdr, len)`, because layout is implementation-defined and a hard-coded number breaks on another compiler or ABI.
Extra: The same reasoning means you never write raw structs to disk or the network; serialize field by field.

---

Q: [Ch4 / Struct Layout] Contrast: passing a struct by value vs. by pointer. Why can only one of them let the callee modify the caller's data?
A: By value copies `sizeof` bytes into a private object, so edits stay in the copy; by pointer passes one 8-byte address, so edits reach the caller's object.
Extra: Pass-by-pointer is also cheaper for large structs.

---

Q: [Ch4 / Heap Contract] Why must an object that outlives its creating function be allocated on the heap rather than the stack?
A: Stack objects die with their frame when `ret` pops it, while a heap block lives from `malloc` until `free`.
Extra: Returning `&local` hands out an address whose lifetime has already ended.

---

Q: [Ch4 / Heap Contract] Contrast `malloc(n)` and `calloc(count, size)`: what does each guarantee about contents and about the size computation?
A: `malloc` returns uninitialized bytes and does no overflow check; `calloc` returns all-zero bytes and checks that `count * size` does not overflow.
Extra: Both return `NULL` on failure.

---

Q: [Ch4 / Heap Contract] Why can `malloc(n * size)` under-allocate without any error, and what is the standard fix?
A: Unsigned multiplication wraps around, so a huge `n` yields a small product and `malloc` succeeds with too few bytes; use `calloc(n, size)` or check against `SIZE_MAX / size` first.
Extra: A later write loop then overruns the block.

---

Q: [Ch4 / Heap Contract] Why is `T *p = malloc(sizeof *p);` preferred over `malloc(sizeof(T))`?
A: `sizeof *p` is derived from `p`'s declared type, so it stays correct automatically if the type of `p` changes.
Extra: With `sizeof(T)`, a type change on the left can silently leave the size wrong on the right.

---

Q: [Ch4 / Heap Contract] Your test shows a fresh `malloc` block is all zeros. Why can you not rely on that?
A: `malloc` contents are unspecified, and zeros on a first run just reflect fresh pages or untouched memory, not a guarantee.
Extra: After the allocator reuses a freed block, the same code sees stale garbage.

---

Q: [Ch4 / Heap Contract] Why can `free(p)` not set the caller's pointer to `NULL` for you?
A: `free` receives `p` by value, so it only has a copy of the address and cannot change the caller's variable.
Extra: Assign `p = NULL;` yourself after freeing.

---

Q: [Ch4 / Heap Contract] Which arguments are legal for `free`, and which common ones are not?
A: Only `NULL` or an address exactly as returned by `malloc`/`calloc`; a stack address or an interior address like `&arr[3]` is illegal.
Extra: The allocator finds its bookkeeping relative to the original block start, so an interior address points it at garbage.

---

Q: [Ch4 / Lifetime Bugs] After `free(p)`, why does `p` still hold the old address, and what does that make `p`?
A: `free` changes the block and the allocator's records but never your pointer variables, so `p` becomes a dangling pointer.
Extra: Every alias holding the same address is dangling too.

---

Q: [Ch4 / Lifetime Bugs] Why can a function that returns `&local` appear to work for a moment?
A: `ret` only moves `rsp`, so the popped local's bytes stay in place until the next call overwrites that stack region.
Extra: That delayed failure makes the bug hard to catch with casual testing.

---

Q: [Ch4 / Lifetime Bugs] Contrast: setting `p = NULL` after `free(p)` vs. having freed the block while an alias `q` also points to it. What does the `NULL` assignment protect?
A: It protects only the variable `p`; `q` still holds the stale address, so a use-after-free or double free through `q` remains possible.
Extra: Fixing aliasing requires a clear single owner, not just nulling one pointer.

---

Q: [Ch4 / Lifetime Bugs] A use-after-free ran for weeks with no crash. What explains this, and what could finally expose it?
A: The freed memory remained mapped and unchanged until the allocator reused it, so stale reads and writes seemed fine; a reuse then makes the stale write corrupt a different, valid object.
Extra: The bug also tends to surface when you switch from `-O0` to `-O2`, since the optimizer may assume lifetime rules are never violated.

---

Q: [Ch4 / Lifetime Bugs] What exactly makes a block leaked, and why is a leak unrecoverable?
A: A leak is an allocated block with no remaining pointer to it; the address is the only handle to the block, so without it `free` cannot be called.
Extra: Overwriting the only pointer, such as `p = malloc(...)` twice in a row, creates a leak.

---

Q: [Ch4 / Lifetime Bugs] Why can a leak that exists only on one error path still matter in a long-running server?
A: The cost is bytes per call times how many calls hit that path, so a rare path repeated many times exhausts memory.
Extra: A leak that never shows in one short test run can still cripple a daemon.

---

Q: [Ch4 / Ownership and realloc] Why is `p = realloc(p, newsize);` a bug?
A: If `realloc` fails it returns `NULL` and leaves the old block allocated, but the assignment overwrites `p`, so the only pointer to the old block is lost and it leaks.
Extra: Use `tmp = realloc(p, n); if (tmp == NULL) { ... } p = tmp;`.

---

Q: [Ch4 / Ownership and realloc] You hold `int *cur = &arr[5];` and then grow `arr` with `realloc`. What is the hazard and the safe pattern?
A: `realloc` may move the block, leaving `cur` dangling; re-derive pointers from the new base after the call, or store an index instead.
Extra: An index stays valid across moves, while a raw interior pointer does not.

---

Q: [Ch4 / Ownership and realloc] Transfer: a function acquires A, then B, then C, and any step can fail. What cleanup structure keeps it correct as steps are added?
A: A single exit with labels in reverse order of acquisition, each falling through to the next, with each failure jumping to the label that undoes exactly what is already held.
Extra: Adding a third acquisition means adding one label and updating exactly one jump.

---

Q: [Ch4 / Ownership and realloc] In a cleanup ladder, what does jumping to a label mean as an invariant?
A: Everything acquired before that undo step is held, and nothing after it is.
Extra: This is why no label is added for the acquisition that failed: it freed nothing, so there is nothing to undo.

---

Q: [Ch4 / Ownership and realloc] Why must the success path skip the cleanup ladder?
A: On success, ownership of the acquired blocks transfers to the caller or the returned object, so running the ladder would free what the caller now owns.
Extra: Exactly one owner per block at any moment.

---

Q: [Ch4 / Ownership and realloc] When freeing a struct that owns heap-allocated children, why must children be freed before the parent?
A: Freeing the parent first discards the only pointers to the children, leaking them, and reading those pointers afterward is a use-after-free.
Extra: Write the matching `free` function for each `new` function at the same time to get the order right once.

---

Q: [Ch4 / Ownership and realloc] Why is an early `return NULL` before "real work" not harmless in a function that has already allocated something?
A: Any block acquired earlier now has no remaining pointer and is leaked, because the early return skips the cleanup.
Extra: Route every failure through the single-exit ladder instead.
