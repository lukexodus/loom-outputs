---
deck: Learning::operating_systems_internals
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Kernel Crossing] Why must the CPU itself, rather than a software convention, enforce the user/kernel mode bit?
A: Programs cannot be trusted to restrict their own access to hardware.
Extra: In user mode the CPU refuses privileged instructions, so a buggy or hostile program cannot opt out.

---

Q: [Ch01 / Kernel Crossing] Why does the kernel, not the calling program, choose where a system-call trap lands?
A: So the caller cannot jump past permission checks into privileged code.
Extra: The program may request a service, but it does not control where kernel execution begins.

---

Q: [Ch01 / Kernel Crossing] Why does kernel entry move off the user stack before doing its work?
A: The user stack pointer is untrusted, so the kernel needs a stack it controls.
Extra: Whether hardware or entry code makes the change depends on the architecture and entry type.

---

Q: [Ch01 / Kernel Crossing] A program calls a C library wrapper for a system call. At what point does privilege rise?
A: At the trap instruction inside the wrapper, not at the call to the wrapper.
Extra: The wrapper is an ordinary user-mode function until it traps.

---

Q: [Ch01 / Kernel Crossing] A thread makes a trivial system call and no other thread runs. Which costs does it still pay?
A: The trap into the kernel and the return-from-trap, including saving and restoring state.
Extra: Crossing the privilege boundary has a cost even without a context switch.

---

Q: [Ch01 / Kernel Crossing] A program reads the clock, yet `strace` shows no system call. What is one likely explanation?
A: The read was served in user space by the vDSO.
Extra: [Unverified] Which calls avoid the kernel this way varies by architecture and kernel version.

---

Q: [Ch01 / Kernel Entries] What separates an exception from a system call, given that the current instruction causes both?
A: A system call deliberately requests service; an exception is raised without being a request.
Extra: Classify by intent: an ordinary memory access can raise an exception.

---

Q: [Ch01 / Kernel Entries] What separates an interrupt from an exception?
A: An interrupt has an outside cause; an exception is raised by the current instruction.
Extra: An interrupt's timing is therefore not tied to what that instruction is doing.

---

Q: [Ch01 / Kernel Entries] A memory access raises an exception. Can you conclude that the program will be killed?
A: No. The kernel may resolve the problem and let the program continue.
Extra: The type of entry does not decide the outcome; page faults are often recoverable.

---

Q: [Ch01 / Timer] A user program loops forever without making system calls. How can the kernel get its core back?
A: A timer interrupt, armed by the kernel beforehand, forces entry into a kernel handler.
Extra: Preemption does not depend on the program's cooperation.

---

Q: [Ch01 / Timer] Why does making the timer tick faster not help while a core has that interrupt disabled?
A: The tick stays pending until interrupts are enabled again.
Extra: Several ticks arriving during that window may merge into one.

---

Q: [Ch01 / Task States] What is the difference between a runnable thread and a blocked thread?
A: A runnable thread is waiting for a CPU; a blocked thread is waiting for an event.
Extra: Giving a blocked thread a free core does not make it able to run.

---

Q: [Ch01 / Task States] A blocked thread's event arrives. What state does it enter next?
A: Runnable.
Extra: It runs only once a core picks it, so wakeup and running can be separated by a delay.

---

Q: [Ch01 / Task States] A thread is waiting on a slow disk read. How much CPU does it use during the wait itself?
A: None; a blocked thread executes no instructions.
Extra: The core is free to run other work.

---

Q: [Ch01 / Task States] An ordinary (non-fatal) signal targets a sleeping thread. How do states `S` and `D` differ in response?
A: `S` can be woken by the signal; `D` keeps waiting for its event.
Extra: A killable sleep also appears as `D`, but a fatal signal can wake it.

---

Q: [Ch01 / Queues] A thread is waiting for network data. Does it belong on a run queue or a wait queue?
A: A wait queue.
Extra: It moves to a run queue only after it becomes runnable.

---

Q: [Ch01 / Context Switch] What changes in a mode switch compared with a context switch?
A: A mode switch changes privilege; a context switch changes which thread the CPU is working for.
Extra: A system call can enter and leave the kernel without changing threads.

---

Q: [Ch01 / Context Switch] When thread A is switched out for B inside the kernel, whose saved kernel context does `switch_ctx` return into?
A: B's.
Extra: The call is entered on behalf of A and returns on behalf of B because the kernel stack changes.

---

Q: [Ch01 / Context Switch] A thread blocks partway through several nested kernel function calls. Where do those unfinished calls remain?
A: On that thread's own kernel stack.
Extra: This lets it later continue from the same point without restarting the call chain.

---

Q: [Ch01 / Context Switch] Where does the saved PC in a switched-out thread's kernel context point, compared with the PC in its user frame?
A: The kernel-context PC points into kernel code; the user-frame PC points into user code.
Extra: They serve two different returns: resuming in the kernel, then returning to user mode.

---

Q: [Ch01 / Context Switch] A user register holds the wrong value after thread A is switched out and later resumes. Which saved location should you inspect?
A: A's user frame on its kernel stack.
Extra: In our model, user values are saved at trap entry, separately from the kernel resume context.

---

Q: [Ch01 / Context Switch] In our model, what is on the kernel stack of a thread that is currently running in user mode?
A: Nothing; its kernel stack is empty.
Extra: The next kernel entry starts fresh on that stack.

---

Q: [Ch01 / Kernel Traces] In a `sched_switch` record, a thread leaves with `prev_state=R`. Does it need a wakeup before running again?
A: No. It is still runnable and only needs a CPU.
Extra: This is an involuntary switch in the chapter's model.

---

Q: [Ch01 / Kernel Traces] In a `sched_switch` record, a thread leaves with `prev_state=S`. What must happen before it can be chosen to run again?
A: It must be woken and become runnable.
Extra: Leaving because it blocked is a voluntary switch.

---

Q: [Ch01 / Kernel Traces] A trace shows `sched_wakeup` for thread T. Why is that not proof that T is now running?
A: The wakeup only makes T runnable; a later switch must put it on a CPU.
Extra: Look for a `sched_switch` with T as `next`.

---

Q: [Ch01 / Kernel Traces] A record shows `prev_state=D`. Can this field alone tell you which event the thread awaits?
A: No. It tells you the kind of departure, not the awaited event.
Extra: You need more evidence to identify the cause.

---

Q: [Ch01 / Kernel Traces] A thread blocks, but `strace` shows no system call responsible. What kind of kernel entry could explain this?
A: An exception, such as a page fault.
Extra: `strace` records system calls, so a missing line does not rule out kernel activity.

---

Q: [Ch01 / Kernel Traces] Why should you not measure a program's normal context-switch count while `strace` is attached?
A: Tracing adds switches of its own.
Extra: It also slows the program, so the observation changes the behavior being measured.

---

Q: [Ch01 / Kernel Traces] On one CPU, a `sched_switch` has `next=B`, but the following one has `prev=C`. What should you suspect about the trace?
A: At least one switch record is missing.
Extra: With no lost records, each switch's `next` is the following switch's `prev` on that CPU.
