---
deck: Learning::c_posix_systems_programming
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / GDB Essentials: Crash vs. Bug] Why is the line where the program crashes usually not the line containing the bug?
A: The crash line is only where a bad value was *used*. The value was set wrong earlier.
Extra: After `backtrace`, ask which earlier line set the bad value, then `break` just before it and step through.

---

Q: [Ch05 / GDB Essentials: Frame Navigation] After `Program received signal SIGSEGV`, frame #0 is `?? ()` or inside a library. What do you do next?
A: Run `up` until a frame names your own source file, then `print` the suspect values there.
Extra: Library frames can't show your variables. The bug-relevant state lives in the first frame of your own code.

---

Q: [Ch05 / GDB Essentials: Program vs. View] How do `next`/`step`/`continue` differ from `up`/`down`/`frame`?
A: The first group moves the running program. The second group moves only your *view* of the stack.
Extra: Because `up` doesn't execute anything, you can inspect callers freely without altering the program's state.

---

Q: [Ch05 / GDB Essentials: Selected Frame] You run `up` twice and then `print n`. Which frame's `n` do you get?
A: The one in the selected frame (frame #2), not frame #0.
Extra: `print` and `display` evaluate in the selected frame, so a "wrong" value may just come from the wrong frame.

---

Q: [Ch05 / GDB Essentials: step vs. next] When is `step` the wrong choice compared to `next`?
A: When the line calls code you didn't write, such as libc. `step` descends into it and `next` steps over it.
Extra: Use `step` only for calls whose body you suspect; otherwise you waste time deep in unrelated code.

---

Q: [Ch05 / GDB Essentials: Backtrace Lines] Why does a frame #1 or higher show the line containing a call, rather than the next line?
A: Those frames are paused *at* the call and are waiting for it to return.
Extra: Only the innermost frame, #0, is at the line about to run. Callers are suspended mid-statement.

---

Q: [Ch05 / GDB Essentials: Loop Variables] You need to watch a loop counter evolve. Where should the breakpoint go, and what pairs with it?
A: On a line *inside* the loop body, plus `display <var>`.
Extra: A breakpoint outside the loop fires once, so it never shows the variable changing across iterations.

---

Q: [Ch05 / GDB Essentials: Optimized Builds] GDB prints `<optimized out>` for a variable. What does that mean, and what do you do?
A: The compiler kept no recoverable copy of it at that point. Rebuild with `-g -O0` and re-run.
Extra: It does not mean zero or unused, so guessing at its value invents evidence.

---

Q: [Ch05 / GDB Essentials: Debugging Hygiene] Why can `printf` debugging mislead you at the exact moment of a segfault?
A: stdout is buffered, so the lines you printed just before the crash may never be flushed.
Extra: Ask GDB first: `backtrace` and `print` read the dead process directly and don't depend on buffers.

---

Q: [Ch05 / GDB Memory: print vs. x] A struct looks fine under `print` but behavior is odd. What do you try, and why?
A: Run `x/NFU` on the same address and compare the raw bytes with the declared type.
Extra: `print` decodes bytes using the declared type, while `x` lets you pick the decoding, so it exposes bytes that don't match the type's meaning.

---

Q: [Ch05 / GDB Memory: Watchpoints] A hardware watchpoint stops the program and shows line L. Which line actually performed the write?
A: The line *before* L.
Extra: The stop happens after the store completes, so the reported line and `rip` point at the next instruction.

---

Q: [Ch05 / GDB Memory: Watchpoint Scope] Why watch the victim field with `watch -location` instead of the whole buffer that overflowed into it?
A: A small region fits in the hardware debug registers (at most 4 regions, each ≤ 8 aligned bytes). A whole buffer forces a slow software watchpoint.
Extra: If GDB's output lacks the word `Hardware`, expect single-step slowness.

---

Q: [Ch05 / GDB Memory: Corruption Hunt] A field holds a bad value and no nearby line explains it. What is the GDB move?
A: `watch -location <field>`, then `continue`. When it stops in libc, `up` to your own frame.
Extra: The watchpoint catches the *writer* directly instead of leaving you to guess from the symptom site.

---

Q: [Ch05 / GDB Memory: Core Dumps] The program already crashed. What is the minimal workflow to inspect it afterward?
A: `ulimit -c unlimited`, rerun to crash, then `gdb ./prog core`, `backtrace`, `print`, and `frame N`.
Extra: If `core_pattern` begins with `|`, the core is piped to a handler and won't appear as a local file.

---

Q: [Ch05 / GDB Memory: Core Dump Validity] Why must the binary passed to GDB with a core be the exact build that crashed?
A: Addresses and layouts in the core match only that build. A rebuilt binary gives misleading frames and symbols.
Extra: Without `-g` you still get `x/i $pc`, `info registers`, and raw `x` dumps, but not source lines or variable names.

---

Q: [Ch05 / GDB Memory: Core vs. Live Process] What can you do with a core dump that you cannot do with a live process, and what is forbidden?
A: Inspect a frozen snapshot at leisure. You cannot execute or step it.
Extra: The core is a record of state at death, so `next` and `continue` have nothing to run.

---

Q: [Ch05 / Valgrind: Report Reading] What are the four steps for reading any Memcheck error block?
A: Kind of error, where it happened, address relation to a block, and the block's history.
Extra: Reading only the first trace skips the `free'd at` / `alloc'd at` history, which usually names the real culprit.

---

Q: [Ch05 / Valgrind: Overrun] Memcheck says `N bytes after a block of size M`. What do you check in the code?
A: The loop bounds, the `+ 1` for the NUL terminator, and whether an index is confused with a count.
Extra: "After a block" means the access landed just past the allocated end, which points to an off-by-one rather than a wild pointer.

---

Q: [Ch05 / Valgrind: Use-After-Free] A report says the address is `inside a block ... free'd`. What is your next step?
A: Find the `free` trace in the report, then find the later use of that pointer.
Extra: The bug is the pair of lines: the free that was too early, or the use that should not have happened.

---

Q: [Ch05 / Valgrind: Uninitialised Values] A Memcheck uninitialised-value report points at an innocent-looking line. What do you rerun?
A: Rerun with `--track-origins=yes`.
Extra: The report shows where the uninitialised value was *used* (a branch or syscall), not where it was created. Origin tracking adds the creation site.

---

Q: [Ch05 / Valgrind: Leak Categories] Among several loss records, which do you fix first, and why?
A: *Definitely lost* first.
Extra: Fixing the owner often clears the *indirectly lost* blocks reachable only through it.

---

Q: [Ch05 / Valgrind: Leak Categories] Why is treating *still reachable* as either a crisis or ignorable forever a mistake?
A: It means a pointer still exists at exit, which is not a leak in the loss sense. But a growing reachable set during a long run can still signal unbounded retention.
Extra: Judge it by whether the block should have been released earlier, not by the category label alone.

---

Q: [Ch05 / Valgrind: Limits] A clean Memcheck run says nothing about a stack-array overflow. Why?
A: Memcheck tracks heap-block boundaries only, and only on executed paths.
Extra: A stack overflow stays within valid stack memory, so Memcheck sees no violation. ASan can catch these.

---

Q: [Ch05 / ASan & UBSan: Tool Choice] When do you choose Valgrind over an ASan/UBSan rebuild?
A: When you can't recompile the binary, or you need a leak summary from an unmodified build.
Extra: Sanitizers require a rebuild with `-fsanitize=...`, while Valgrind runs the existing binary. The tools are not interchangeable.

---

Q: [Ch05 / ASan & UBSan: Build Discipline] Why use one build per tool instead of running ASan and Valgrind together on one binary?
A: A sanitized build is instrumented to do its own memory checking, and Valgrind also wants to own that job, so the two conflict.
Extra: Build `-fsanitize=address,undefined` for sanitizers, and a plain `-g` build for Valgrind.

---

Q: [Ch05 / ASan & UBSan: Optimization] Why triage a memory bug at `-O0` rather than `-O2`?
A: The optimizer may delete or rearrange the accesses, so reports and line numbers can mislead or vanish.
Extra: Use `-g -O0 -fsanitize=address,undefined` for triage, and test `-O2` separately later.

---

Q: [Ch05 / ASan & UBSan: Undefined Behavior] A computed result is surprising and changes with the optimization level. Which tool do you reach for, and why?
A: UBSan, because the behavior is likely undefined.
Extra: The compiler may assume UB never happens, so its output can differ between optimization levels.

---

Q: [Ch05 / ASan & UBSan: Reading Reports] In an ASan report, why read the freed-by and allocated-by stacks before editing code?
A: Frame #0 shows only the symptom. The history stacks show where the object's lifetime went wrong.
Extra: Fixing the line at #0 often just silences the symptom while the root cause remains.

---

Q: [Ch05 / ASan & UBSan: Interpreting Clean Runs] What does a clean ASan/UBSan run actually prove?
A: Only that the checks it performs did not fire on the paths that executed.
Extra: Untested paths and bug classes outside its checks remain unaudited.

---

Q: [Ch05 / Capstone: Invariants] State the vector invariants that must hold on entry and exit of every function.
A: `size <= cap`, `cap == 0` iff `data == NULL`, and exactly one heap block is owned.
Extra: Checking these at function boundaries catches corruption near where it occurs instead of at the eventual crash.

---

Q: [Ch05 / Capstone: realloc Safety] Why must `realloc` be assigned to a temporary pointer before overwriting `data`?
A: On failure it returns `NULL` and leaves the original block alive. Assigning directly would lose the only pointer, leaking the block and breaking the invariants.
Extra: Update `data` and `cap` only after the temporary is confirmed non-NULL.

---

Q: [Ch05 / Capstone: Cleanup] Why can't a single `free(list)` clean up a linked list?
A: `free(p)` releases only the one block at `p` and does not follow pointers stored inside it.
Extra: A loop frees each node, reading `next` *before* freeing the node that holds it.

---

Q: [Ch05 / Capstone: Pointer Invalidation] After `vec_push` returns, why can an earlier `int *p = &v->data[0]` be dangling?
A: A push that grows the vector may call `realloc`, which can move the block.
Extra: Keep an index instead of a raw pointer if the vector may grow.

---

Q: [Ch05 / Capstone: Tests vs. Audits] Why can a data structure pass every behavior test and still leak?
A: Tests check the values you observe, while a leak is memory that is never freed and shows up only in a memory audit.
Extra: The pipeline runs behavior tests, then ASan/UBSan, then Valgrind, so each layer catches what the previous one can't.

---

Q: [Ch05 / Capstone: Audit Validity] Why deliberately introduce a leak after your audit comes back clean?
A: To prove the audit can fail. A tool that never reports anything proves nothing.
Extra: Remove a `free` and confirm Valgrind or ASan flags it, then restore the fix.

---

Q: [Ch05 / Capstone: Leak Traces] A leak report's allocation stack points into `vec_push`. Does that mean `vec_push` has the bug?
A: Not necessarily. The stack names the *allocator*, and you must decide which code *owned* the block and failed to free it.
Extra: The fix usually belongs in the caller or destructor that was responsible for releasing the container.

---

Q: [Ch05 / Capstone: Concurrency Boundary] Why do the vector and list invariants fail if two threads use the container at once?
A: Another thread could observe the container between "write element" and "increment size," seeing a broken invariant.
Extra: These invariants are single-threaded only. Synchronization is the subject of ch09.
