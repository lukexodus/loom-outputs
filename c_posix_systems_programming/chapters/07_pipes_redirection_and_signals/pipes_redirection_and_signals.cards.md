---
deck: Learning::c_posix_systems_programming
tags: [weave, ch07]
status: draft
---

[Ch07 / pipe(): EOF]  
Q: A writer process has finished writing and exited, yet the reader's `read` on the pipe still blocks. What is the most likely cause?
A: Some other process still holds a write-end descriptor, often the reader's own copy or the parent's.
Extra: EOF needs zero open write ends in any process and an empty buffer, not "the writer is done."

---

[Ch07 / pipe(): fork and EOF]  
Q: How does `fork` after `pipe` delay EOF for the reader?
A: It copies every descriptor, so the number of write-end holders goes up.
Extra: Each extra copy must be closed (or its process must exit) before holders reach 0.

---

[Ch07 / pipe(): close discipline]  
Q: Contrast forgetting to close an unused read end with forgetting to close an unused write end.
A: An unclosed write end means no EOF and a hang. An unclosed read end is only a leaked descriptor.
Extra: EOF is defined by write-end holders, so extra read ends never affect it.

---

[Ch07 / pipe(): EOF cycle]  
Q: Why does a child that reads a pipe until EOF hang if it keeps its inherited write end open?
A: It is itself a write-end holder, so it waits for an EOF that only it can cause.
Extra: This is a self-referential wait cycle, so close the unused write end before the read loop.

---

[Ch07 / pipe(): byte stream]  
Q: A writer does two 10-byte `write` calls. Can one `read` on the other end return all 20 bytes?
A: Yes. A pipe is a byte stream and keeps no message boundaries.
Extra: If you need messages, the reader must impose the framing itself (length prefix, delimiter).

---

[Ch07 / pipe(): PIPE_BUF]  
Q: What does the `PIPE_BUF` guarantee give you when several processes write to one pipe?
A: A write of at most `PIPE_BUF` bytes is not interleaved with other writers' data.
Extra: It prevents interleaving only. It does not make reads message-sized.

---

[Ch07 / pipe(): blocking]  
Q: What happens when a process calls `write` on a full pipe while a reader exists but is slow?
A: The `write` blocks until the reader drains enough space.
Extra: The kernel buffer is finite, so a slow reader throttles the writer.

---

[Ch07 / pipe(): transfer]  
Q: A parent has sent all its data to a child through a pipe. What must the parent do so the child's read loop ends?
A: Close its write end, and make sure no other process still holds a copy.
Extra: The child sees EOF only when write-end holders reach 0 and the buffer is empty.

---

[Ch07 / dup2: mechanics]  
Q: What does `dup2(fd, 1)` actually change?
A: It re-points descriptor slot 1 at the same open file as `fd`. No data moves.
Extra: It edits the process's slot table (ch06.it01), and slot 1 is where stdout writes go.

---

[Ch07 / dup2: close after redirect]  
Q: After `dup2(pipefd[1], 1)` in a pipeline child, why close both `pipefd[0]` and `pipefd[1]`?
A: A leftover write-end copy keeps the downstream reader from ever seeing EOF, and stray descriptors leak.
Extra: Slot 1 now holds the write end, so the original slot numbers are redundant copies.

---

[Ch07 / dup2: ordering]  
Q: Why does placing `dup2` after `exec` accomplish nothing?
A: A successful `exec` replaces the program image, so the code after it never runs.
Extra: Redirect before `exec`, relying on descriptors surviving it (ch06.it04).

---

[Ch07 / dup2: failed exec]  
Q: Why should a child call `_exit` rather than `return` when `exec` fails?
A: Returning would let the child keep running your program as a duplicate of the parent. `_exit` ends the child at once.
Extra: Without it you get two copies of your program continuing past the fork.

---

[Ch07 / Redirection: file output]  
Q: What is the child-side sequence to implement `cmd > out.txt`?
A: `open` the file, `dup2(fd, 1)`, `close(fd)`, then `exec` the command.
Extra: Doing it in the child leaves the parent's own stdout untouched.

---

[Ch07 / Pipeline: sizing]  
Q: How many pipes does an N-stage pipeline need, and when are they created?
A: N−1 pipes, all created before any `fork`.
Extra: Each child must inherit the ends it needs, so the pipes must already exist at fork time.

---

[Ch07 / Pipeline: status]  
Q: Whose exit status represents a pipeline, and why still `wait` for every child?
A: The last stage's status represents it. You still reap every child so none is left unreaped.
Extra: A pipeline that "succeeds" can hide a failed earlier stage.

---

[Ch07 / Pipeline: debugging]  
Q: In your `A | B` program, B never terminates. What do you check first?
A: Whether the parent or A's child still has an open copy of the pipe's write end.
Extra: B's `read` can return 0 only when every write-end descriptor in every process is closed.

---

[Ch07 / Signals: handler execution]  
Q: Where does a signal handler run relative to `main`, and when does `main` resume?
A: The handler runs on `main`'s stack at an arbitrary interruption point, and `main` resumes only after it returns.
Extra: Because the pause can land mid-update, the handler must assume program state is half-finished.

---

[Ch07 / Signals: async-signal safety]  
Q: Why is calling `printf` or `malloc` inside a signal handler unsafe?
A: The signal may have interrupted the same library mid-update, so reentering it can corrupt its state or deadlock.
Extra: Stick to the async-signal-safe list in `man 7 signal-safety` (`write`, `waitpid`, `_exit`).

---

[Ch07 / Signals: flag type]  
Q: Why must a handler-to-main flag be `volatile sig_atomic_t` rather than a plain `int`?
A: The optimizer may cache a plain `int` in a register, so `main`'s loop never sees the handler's write.
Extra: `sig_atomic_t` is the type the standard guarantees for this use, and `volatile` forces real reads.

---

[Ch07 / Signals: SIGCHLD coalescing]  
Q: Why reap children in a `waitpid(-1, ..., WNOHANG)` loop inside a SIGCHLD handler?
A: Standard signals do not queue, so one SIGCHLD can stand for several child exits.
Extra: Looping until `waitpid` reports nothing left catches every exit that was merged into the signal.

---

[Ch07 / Signals: errno]  
Q: Why should a handler save and restore `errno`?
A: Calls inside the handler may set `errno`, clobbering the value `main` was about to check.
Extra: Save it on entry and restore it before returning so the interruption is invisible to `main`.

---

[Ch07 / Signals: EINTR]  
Q: With `sa_flags = 0`, what happens to a blocked `read` when a handled signal arrives?
A: It returns -1 with `errno == EINTR`, so `main` wakes up and can check the flag.
Extra: This wake-up is what makes the flag pattern responsive (ch06.it02).

---

[Ch07 / Signals: sigaction setup]  
Q: Why zero the `struct sigaction` before filling `sa_handler`?
A: Uninitialized `sa_mask` and `sa_flags` hold garbage and cause unpredictable handler behavior.
Extra: Zeroing gives an empty mask and `sa_flags = 0`, which is the behavior you want to reason about.

---

[Ch07 / Signals: flag race]  
Q: What race remains in the "check flag, then call a blocking function" pattern?
A: A signal arriving between the flag check and entering the blocking call leaves `main` blocked with the flag set but unnoticed.
Extra: Closing the window fully requires signal masking, which is not covered yet.

---

[Ch07 / Signals: transfer]  
Q: Your SIGCHLD handler needs to log "child exited". What is a safe design?
A: Have the handler set a `volatile sig_atomic_t` flag (or use `write`), and do the formatted logging in `main`.
Extra: `printf` is not async-signal-safe, so formatting belongs outside the handler.

---

[Ch07 / Signals: uncatchable]  
Q: Which signals can a program never catch or handle with `sigaction`?
A: SIGKILL and SIGSTOP.
Extra: The kernel reserves them so a process can always be killed or stopped.
