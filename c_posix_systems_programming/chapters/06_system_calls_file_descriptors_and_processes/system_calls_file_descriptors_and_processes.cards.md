---
deck: Learning::c_posix_systems_programming
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / File Descriptors] A process opens a file and gets fd 5. What does the number 5 actually refer to?
A: An index into that process's kernel-held fd table. The slot points to an open-file record (file, position, access mode).
Extra: The number is only meaningful inside this process; it is not the file and not a global identifier.

---

Q: [Ch6 / File Descriptors] Contrast: how can one file have two descriptor numbers, and one descriptor number name two different files over time?
A: Two `open` calls (or a `dup`) put two slots on the same file. After `close(n)`, the next `open` can reuse slot `n` for a different file.
Extra: This is why "a descriptor is the file" is false: it is a table index whose target can change.

---

Q: [Ch6 / File Descriptors] Why does `open` often return the same number right after you `close` a descriptor?
A: `open` returns the lowest unused slot, and `close` freed one.
Extra: Code that closes fd 0/1/2 and then opens a file silently redirects stdin/stdout/stderr to it.

---

Q: [Ch6 / errno] Why is reading `errno` after a successful `read` or `open` a bug?
A: The wrapper writes `errno` only on its failure branch, so after success the value is stale or undefined.
Extra: Test the return value first; read `errno` only after -1, and copy it immediately before other calls overwrite it.

---

Q: [Ch6 / errno] Transfer: a function calls `perror("read")` after a `read` that returned 5. What happens, and why?
A: It prints a misleading message from some earlier failure, because `errno` was not reset to 0 on success.
Extra: `perror` is only valid on the failure path, directly after a call that returned -1.

---

Q: [Ch6 / Return conventions] Contrast: what do `read() == 0` and `read() == -1` each mean?
A: `0` means end of input (no bytes left, normal outcome). `-1` means failure with `errno` set.
Extra: Treating 0 as an error, or -1 as end of data, are the two classic inversions.

---

Q: [Ch6 / Syscall validation] Why does passing an invalid descriptor or buffer pointer to a syscall fail cleanly instead of corrupting memory?
A: The kernel validates every descriptor and pointer on each call, returning `EBADF` or `EFAULT`.
Extra: Cleanly failing is not the same as safe: the failure still must be checked, or the program continues on bad state.

---

Q: [Ch6 / Resource management] Transfer: why should descriptor-handling code use the same create/destroy pairing and single-exit cleanup as heap code?
A: Descriptors are acquired by `open` and released only by `close`, so any early return that skips `close` leaks a slot.
Extra: The per-process fd table is finite, so a leak in a long-running program eventually yields `EMFILE`.

---

Q: [Ch6 / Robust I/O] Why can a single `write(fd, buf, n)` legitimately write fewer than `n` bytes without an error?
A: Short writes are allowed, e.g. on pipes, sockets, or when interrupted partway. The return value says how many bytes were taken.
Extra: Code assuming one call writes everything works on regular files in tests and breaks on piped output.

---

Q: [Ch6 / Robust I/O] In a write-all loop, what pointer and length should each pass use, given `done` bytes already written out of `n`?
A: Pointer `p + done`, length `n - done`.
Extra: The loop invariant `0 <= done <= n` holds because `done` grows only by a non-negative return value.

---

Q: [Ch6 / Robust I/O] Why must `r < 0` be tested before adding the return value to a `size_t` counter?
A: Adding -1 to an unsigned counter wraps to a huge value, corrupting `done` and the pointer arithmetic.
Extra: Check the sign first, then retry on `EINTR` or fail, and only then do arithmetic.

---

Q: [Ch6 / Robust I/O] A syscall returns -1. What decides whether the loop retries or fails?
A: `errno == EINTR` means a signal interrupted the call before completion, so retry. Any other `errno` is a real failure.
Extra: Omitting this turns a rare, harmless interruption into a spurious error report.

---

Q: [Ch6 / Robust I/O] Contrast: a `read_full(fd, buf, n)` returns a count below `n`. Is that an error or EOF, and how can you tell?
A: Early EOF, not an error: `read` returned 0 before `n` bytes arrived. Real errors return -1.
Extra: Callers must check the count, since only the first `got` bytes of the buffer are valid data.

---

Q: [Ch6 / Robust I/O] Transfer: after `got = read(fd, buf, sizeof buf)`, you call `write(1, buf, sizeof buf)`. What goes wrong?
A: It writes the whole buffer, including stale bytes beyond `got`. Write `got` bytes instead.
Extra: The buffer is not a string and has no terminator, so its length is only what `read` reported.

---

Q: [Ch6 / Robust I/O] Why test I/O code with piped input and not only regular files?
A: Regular files usually satisfy full reads and writes in one call, hiding short-count bugs that pipes expose.
Extra: Pipes deliver data in arbitrary chunks, so they exercise the loop and EINTR paths.

---

Q: [Ch6 / fork] What does "fork returns twice" mean precisely?
A: One call is made in one process, but two processes resume from it: the parent gets the child's pid (`> 0`), the child gets `0`.
Extra: `-1` means failure and no child exists, so the code must handle three outcomes, not two.

---

Q: [Ch6 / fork] Contrast: after `fork`, which resources are copied-and-private and which are shared between parent and child?
A: Memory is copied then private (variables diverge). Open files are shared, including a single file offset.
Extra: A child writing to an inherited descriptor advances the offset the parent sees.

---

Q: [Ch6 / fork] Transfer: a child sets `counter = 99` after `fork`. What does the parent's `counter` show?
A: Its own unchanged value, because each process has a private copy of memory after the fork.
Extra: Sharing data between them requires an explicit mechanism like a pipe, not a shared variable.

---

Q: [Ch6 / fork] Why does a child that skips `_exit` multiply processes?
A: It falls out of the child branch into the parent's code, and that code can fork again, so extra copies of the program run.
Extra: Every child branch should end with `exec` or `_exit`.

---

Q: [Ch6 / wait] What is a zombie, and what removes it?
A: An ended child whose exit record (pid, status) the parent has not collected. A `wait`/`waitpid` call reaps it.
Extra: The kernel keeps the record until collected, so uncollected children accumulate in the process table.

---

Q: [Ch6 / wait] Contrast: `waitpid(pid, &st, 0)` vs `wait(&st)`.
A: `waitpid` blocks until that specific child ends. `wait` returns for whichever child ends first.
Extra: With multiple children, `wait` alone cannot tell you which one you got unless you check the returned pid.

---

Q: [Ch6 / wait] In what order must you decode a child's `status`, and why?
A: Check `WIFEXITED(status)`, then read `WEXITSTATUS(status)`.
Extra: `WEXITSTATUS` is meaningful only for a normal exit; a signal-killed child has no exit code, and codes are limited to 0-255.

---

Q: [Ch6 / wait] What do `EINTR` and `ECHILD` mean from `wait`, and how does each change the loop?
A: `EINTR`: interrupted, retry the call. `ECHILD`: no children remain, so stop waiting.
Extra: A reap-all loop ends cleanly on `ECHILD` rather than treating it as a failure.

---

Q: [Ch6 / Output ordering] Why is the order of parent and child output nondeterministic without `wait`?
A: Both are runnable processes scheduled independently by the kernel, so neither is guaranteed to run first.
Extra: `waitpid` guarantees only that the child's end precedes the parent's continuation, nothing more.

---

Q: [Ch6 / fork + stdio] Why does `printf("hi")` (no newline) before `fork` often print "hi" twice?
A: The unflushed stdio buffer is copied into the child by `fork`, and both processes flush it on normal exit.
Extra: Fix by `fflush` before `fork`, or by ending the child with `_exit`, which skips stdio flushing.

---

Q: [Ch6 / exec] What does `exec` replace, and what survives it?
A: It replaces the program image (code, globals, heap, stack). The pid, the parent, and the fd table survive.
Extra: Surviving descriptors are why shell redirection works: set up fds in the child, then `exec`.

---

Q: [Ch6 / exec] Why does code after a successful `exec` never run, and what does that make code after it mean?
A: The old image is gone, so `exec` returns only on failure. Code right after it is the failure path: `perror` then `_exit`.
Extra: Omitting `_exit` there lets the failed child continue as a second copy of the parent.

---

Q: [Ch6 / exec] Transfer: you need to run `ls`, wait for it, then continue your program. What is the call sequence?
A: `fork`; in the child `execvp("ls", argv)` followed by `perror` and `_exit`; in the parent `waitpid`.
Extra: `exec` alone would replace your program and never return to it.

---

Q: [Ch6 / exec] Contrast: `execvp` vs `execve`.
A: `execvp` searches `PATH` for a bare command name. `execve` takes an explicit path and an explicit environment, with no search.
Extra: Passing `"ls"` to `execve` fails with `ENOENT` unless a file named `ls` exists in the current directory.

---

Q: [Ch6 / exec] What must be true of the `argv` array passed to `exec`, and what is `argv[0]`?
A: It must be a `NULL`-terminated array of strings, and `argv[0]` is the name the new program sees for itself.
Extra: A missing trailing `NULL` makes `exec` read past the array into garbage.

---

Q: [Ch6 / exec + stdio] Why is unflushed `printf` output lost across an `exec`?
A: The stdio buffer lives in the old process image, which `exec` discards without flushing.
Extra: Call `fflush` before `exec` if the text must appear first.

---

Q: [Ch6 / Descriptor inheritance] Why open descriptors with `O_CLOEXEC` in a program that launches other programs?
A: Descriptors otherwise survive `fork` and `exec`, so launched programs inherit files they should not hold or leak.
Extra: The flag takes effect only when `exec` succeeds; until then the child still holds the descriptor.

---

Q: [Ch6 / exec status] Why is "exit code 127 means the exec failed" an unsafe assumption?
A: 127 is only a conventional code for "command not found", and the launched program itself can also exit with 127.
Extra: To detect exec failure reliably, have the child report `errno` to the parent over a close-on-exec pipe.
