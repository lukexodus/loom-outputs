---
deck: Learning::operating_systems_internals
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Bits and Hex: grouping] Why do you group bits in fours **from the right** when converting `101101` to hex?
A: Place values start at the right end, so right-aligned groups give `0010 1101` = `0x2D`.
Extra: Pad on the left, since leading zeros do not change the value; grouping from the left would give the wrong result, `0xB1`.

---

Q: [Ch0 / Bits and Hex: count vs last index] A region holds exactly $2^{16}$ bytes, numbered from 0. What is the last byte's number in hex?
A: `0xFFFF`
Extra: The count is $N = 2^{16}$, but zero-based numbering ends at $N - 1$.

---

Q: [Ch0 / Bits and Hex: transfer] How many bits are needed to number every byte in 16 GiB?
A: 34 bits.
Extra: $16 = 2^4$ and GiB is $2^{30}$, so the exponents add: $4 + 30 = 34$.

---

Q: [Ch0 / Bits and Hex: capacity growth] Why does doubling the number of bytes need only one more address bit?
A: One extra bit doubles the number of distinct patterns.
Extra: $n$ bits give $2^n$ patterns, so size grows exponentially with width.

---

Q: [Ch0 / C basics: compile vs source] You fix a bug in a `.c` file and rerun the old executable. Why does the bug remain?
A: The executable changes only after a successful compile.
Extra: A failed compile can leave the previous executable in place.

---

Q: [Ch0 / C basics: undefined behavior] A program reads an uninitialized local, compiles without warnings, and prints the expected result once. What does this establish about its safety?
A: Nothing: the program has undefined behavior.
Extra: Neither a silent compiler nor one good run guarantees correct behavior.

---

Q: [Ch0 / C basics: byte wraparound] `unsigned char c = 0xFF; c = c + 1;` What is stored in `c`, assuming 8-bit bytes?
A: `0x00`
Extra: The sum is computed as `int` 256, then reduced modulo 256 when stored.

---

Q: [Ch0 / Functions: by-value parameters] Why does `n = n + 1;` inside `f(int n)` leave the caller's variable unchanged?
A: `n` is a new local initialized with a copy of the argument's value.
Extra: That copy is discarded when the call ends.

---

Q: [Ch0 / Functions: transfer] `int twice(int n)` returns `2 * n`. What statement makes the caller's `x` become double its old value?
A: `x = twice(x);`
Extra: `twice(x);` alone computes the result and discards it.

---

Q: [Ch0 / Fields: read] How do you extract the 4-bit field starting at bit 4 of an unsigned `w`?
A: `(w >> 4) & 0xF`
Extra: The shift moves the field to bit 0; the mask removes everything above it.

---

Q: [Ch0 / Fields: clear before set] `w = 0xABCD`. Why does `w |= 0x5u << 4;` fail to set bits 4–7 to `0x5`?
A: OR keeps the old 1s, so the field becomes `0xC | 0x5 = 0xD`.
Extra: Clear first: `(w & ~(0xFu << 4)) | (0x5u << 4)` gives `0xAB5D`.

---

Q: [Ch0 / Fields: `&` vs `&&`] Why can `6 & 1` and `6 && 1` give different answers?
A: `&` compares bit columns and gives 0; `&&` asks whether both operands are nonzero and gives 1.
Extra: Use `&` with a mask to test a particular bit.

---

Q: [Ch0 / Pointers: `p` vs `*p`] `p` points to `x`. How does `p = &y;` differ from `*p = y;`?
A: `p = &y` redirects the pointer; `*p = y` copies `y`'s value into `x`.
Extra: Only the second changes what other pointers to `x` observe.

---

Q: [Ch0 / Pointers: scaled arithmetic] An `int32_t *p` holds address `0x1000` and points into a large enough array. What address is `p + 3`?
A: `0x100C`
Extra: Pointer addition steps by elements: $3 \times 4 = 12$ bytes.

---

Q: [Ch0 / Pointers: output parameters] Why can `set_zero(&x)` change `x` even though C passes arguments by value?
A: The function receives a copy of `x`'s address and can write through it with `*p = 0;`.
Extra: Reassigning the parameter `p` itself would not affect the caller.

---

Q: [Ch0 / Pointers: array boundary] For `int a[4]`, how does forming `a + 4` differ from evaluating `a[4]`?
A: `a + 4` is a legal one-past-end address; `a[4]` dereferences it and is undefined behavior.
Extra: The one-past-end pointer is useful as a loop limit.

---

Q: [Ch0 / Heap: lifetime] Why must a job record be heap-allocated if it has to stay in a queue after its creating function returns?
A: An ordinary local's lifetime ends at return, while a `malloc`ed object lasts until it is freed.
Extra: Check for `NULL` and initialize every field before linking the record in.

---

Q: [Ch0 / Heap: dangling pointers] After `free(p); p = NULL;`, why can another alias `q` still be dangerous?
A: `q` still holds the address of the freed object.
Extra: Setting `p` to `NULL` changes only the variable `p`.

---

Q: [Ch0 / FIFO: last removal] You remove the only job from a queue. Why is updating `head` alone insufficient?
A: `tail` would still point to the removed job.
Extra: An empty queue requires both `head` and `tail` to be `NULL`.

---

Q: [Ch0 / CPU: return path] Why can one function called from two different places return correctly to each?
A: Each `call` pushes its own return address, which the matching `ret` pops into `rip`.
Extra: This depends on the stack holding the correct return address when `ret` executes.

---

Q: [Ch0 / CPU: registers vs memory] Why does taking `&x` generally require `x` to have a place in memory?
A: Registers have no memory addresses.
Extra: The compiler may remove this need if the address use can be optimized away.

---

Q: [Ch0 / CPU: lost update] Two cores each load a shared counter value of 0, add 1 in a register, and store. What is the final value?
A: 1
Extra: Registers are private to each core, so without coordination one store overwrites the other's update.

---

Q: [Ch0 / Trees: insertion order] Why can inserting 1, 2, 3, 4 into a simple ordered binary tree make searches slow?
A: Every key goes to the right, forming a chain.
Extra: Self-balancing trees limit height, which ordering alone does not.

---

Q: [Ch0 / Trees: minimum vs root] When is the root of an ordered binary tree its minimum?
A: When the root has no left child.
Extra: In general, walk left until no left child exists; that node may still have a right child.

---

Q: [Ch0 / Graphs: peel boundary] A node survives repeated removal of nodes with no outgoing arrows. Must it be on a cycle?
A: No; it may only have a path leading into a cycle.
Extra: Follow arrows until a node repeats to identify an actual cycle.

---

Q: [Ch0 / Processes: `fork` vs `exec`] How do `fork` and successful `exec` differ in their effect on process identity?
A: `fork` creates a new process; `exec` replaces the program in the same process.
Extra: The PID survives `exec`, and successful `exec` does not return.

---

Q: [Ch0 / Processes: shared offset] A parent opens a file and then forks. Why does a child's write advance the parent's file position?
A: Their descriptors refer to the same open file, which holds the position.
Extra: Two separate `open` calls instead create separate positions.

---

Q: [Ch0 / Processes: redirection] Why call `dup2(fd, STDOUT_FILENO)` in the child before `exec`?
A: The new program inherits descriptor 1 pointing at the file, so its standard output goes there.
Extra: This works only if `dup2` succeeds and requires no change to the program's code.

---

Q: [Ch0 / Processes: duplicated output] Why can text passed to one `printf` before `fork` appear twice?
A: Unflushed text in the user-space buffer is copied into the child, and both processes may flush it.
Extra: Call `fflush(stdout)` before `fork`; redirected output is often where the duplication shows up.

---

Q: [Ch0 / Processes: ordering] A parent's `waitpid` for child C succeeds after C exits. Why does this not prove that C's own children have finished?
A: `waitpid` orders the parent after that specified child only.
Extra: A child can exit while its descendants are still running.

---

Q: [Ch0 / Traces: event vs state] A log has `dispatched` at 14 ms and `blocked` at 19 ms. What does the 5 ms between them represent, assuming no missing transitions?
A: The duration of the running state.
Extra: Events are instants; states occupy the intervals between them.

---

Q: [Ch0 / Traces: completeness] Why can state durations add up to the total elapsed time even when an event is missing?
A: Adjacent intervals still cover the whole span, though one may be mislabeled or merged.
Extra: A matching sum checks arithmetic, not whether the log is complete.

---

Q: [Ch0 / Traces: causality] A slow job was queued while job B ran. What must you add to the timeline overlap to explain that B delayed it?
A: A rule linking them, such as both needing the same single core under non-preemptive scheduling.
Extra: Adjacent log lines or overlapping intervals alone do not establish cause.
