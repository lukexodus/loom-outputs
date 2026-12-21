## Crossing into the Kernel

### Advance Organizer

**Where this fits.** Your programs so far run entirely in their own world. They have their own stack, their own variables, and calls like `write` that seem to just work. This chapter opens up what actually happens when a program needs something only the operating system can provide, such as putting bytes on a screen or in a file. This unit covers the first and most basic mechanism: how a running program *crosses into* the kernel and gets back out.

**Two refreshers.** From *How a CPU Runs a Function* (ch00.it07): the CPU tracks its position with a program counter (PC, the address of the next instruction) and a stack pointer (SP, the top of the current stack), and a call saves a return address so `ret` can come back. From *Processes from User Space* (ch00.it09): a process has a PID and a table of file descriptors, small numbers like `1` that name open files or the terminal.

**The problem this solves.** If any program could touch the disk, the network card, or another process's memory directly, one buggy program could corrupt everything. The CPU therefore offers two *levels of power*, and the kernel needs a safe doorway between them.

> [!question] Entry Prediction  
> A C program runs `write(1, "hi\n", 3);`. Before reading on, commit to answers for three questions:
>
> 1. Is `write` just a normal function call like `strlen`, or something different?
> 2. While the kernel is handling it, is the CPU still using the program's own stack?
> 3. After the bytes are written, how does the CPU get back to the line after `write`?

> [!check]- Answer & Why
>
> 1. It is different. The `write` you call is an ordinary function, but inside it is a special instruction that crosses into the kernel. An ordinary call can only jump to code the program is already allowed to run. The kernel's code is off-limits.
> 2. No. The kernel switches to its own stack, because the program's stack is under the program's control and cannot be trusted.
> 3. A dedicated *return-from-trap* instruction restores the program's saved PC and SP and lowers the CPU's power level. It is the mirror image of the entry.
>
> If you guessed "just a function call", the next sections show why that fails.

---

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario: the bank vault.** You (a program) work in a lobby. You can do anything you like in the lobby: shuffle papers, count your own money. The vault holds everyone's money, and you may not walk in. Instead you fill out a slip at one fixed window: "withdraw $3 from account 1." A teller takes the slip, goes into the vault, does the work, and slides the result back. Four properties matter:

- There is **one window**, so you cannot enter the vault through a side door.
- The slip is **checked** before anything happens.
- The teller uses **the vault's own tools**, not yours.
- You get your **result** and go back to the lobby, with your place in line intact.

**Representational view: tracing `write(1, "hi\n", 3)`.** The table maps each vault property to a CPU step. The two rightmost columns are the ones to watch.

| # | What happens | CPU mode | Active stack |
| --- | --- | --- | --- |
| 1 | `main` calls the library function `write` (ordinary call; return address pushed) | user | user stack |
| 2 | `write` loads the call number and arguments into registers | user | user stack |
| 3 | `write` runs the special instruction (the **trap**) | flips to **kernel** | user stack, for one instant |
| 4 | Kernel entry code switches SP to the kernel's stack and saves the user's registers | kernel | **kernel stack** |
| 5 | Kernel looks up the call number and runs its `write` handler (plain function calls on the kernel stack) | kernel | kernel stack |
| 6 | Handler checks the file descriptor, copies 3 bytes, produces result `3` | kernel | kernel stack |
| 7 | Kernel restores the user's registers, puts `3` in the result register, executes **return-from-trap** | flips to **user** | user stack restored |
| 8 | Library `write` returns `3` to `main` (ordinary `ret`) | user | user stack |

Steps 3 and 7 are the only places the mode changes. [Verified] On x86-64 Linux, the call number for `write` is 1, passed in register `rax`. The arguments go in `rdi`, `rsi`, `rdx`. The trap instruction is `syscall` and the return instruction is `sysret`. Other CPUs use different instruction names with the same roles.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-labelledby="wt">  
<title id="wt">(svg_diagram) Path of write() across the user/kernel boundary</title>  
<rect x="10" y="10" width="620" height="130" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="20" y="30" font-size="13" font-weight="bold" fill="currentColor">USER MODE · active stack: user stack</text>  
<rect x="20" y="55" width="140" height="55" fill="none" stroke="currentColor" />  
<text x="30" y="78" font-size="12" fill="currentColor">main()</text>  
<text x="30" y="96" font-size="12" fill="currentColor">calls write(1,..,3)</text>  
<rect x="190" y="55" width="170" height="55" fill="none" stroke="currentColor" />  
<text x="200" y="78" font-size="12" fill="currentColor">library write: set</text>  
<text x="200" y="96" font-size="12" fill="currentColor">rax=1, then TRAP</text>  
<rect x="440" y="55" width="170" height="55" fill="none" stroke="currentColor" />  
<text x="450" y="78" font-size="12" fill="currentColor">library write: ret</text>  
<text x="450" y="96" font-size="12" fill="currentColor">gives 3 back to main</text>  
<line x1="160" y1="82" x2="188" y2="82" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<rect x="10" y="190" width="620" height="130" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="20" y="210" font-size="13" font-weight="bold" fill="currentColor">KERNEL MODE · active stack: kernel stack</text>  
<rect x="190" y="240" width="170" height="60" fill="none" stroke="currentColor" />  
<text x="200" y="262" font-size="12" fill="currentColor">entry code: switch SP,</text>  
<text x="200" y="280" font-size="12" fill="currentColor">save user registers</text>  
<rect x="440" y="240" width="170" height="60" fill="none" stroke="currentColor" />  
<text x="450" y="262" font-size="12" fill="currentColor">write handler: check fd,</text>  
<text x="450" y="280" font-size="12" fill="currentColor">copy 3 bytes, result=3</text>  
<line x1="275" y1="110" x2="275" y2="238" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<text x="283" y="170" font-size="12" fill="currentColor">trap: mode → kernel</text>  
<line x1="360" y1="270" x2="438" y2="270" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<line x1="525" y1="240" x2="525" y2="112" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<text x="533" y="170" font-size="12" fill="currentColor">return-from-trap: mode → user</text>  
</svg>

**Abstract invariant.** A *system call* is a request from user code to the kernel, made by a trap rather than a jump. Three rules always hold:

1. Entry is only at an address the kernel chose.
2. The mode is raised on entry and lowered on exit.
3. Everything the kernel does runs on a stack the kernel owns.

---

### First-Principles Mechanism & Misconceptions

**Pre-trained terms.**

- **User mode** is the CPU's low-power setting. In it, the CPU refuses *privileged instructions*, meaning those that talk to hardware or change which memory the program can see. An attempt is refused rather than carried out.
- **Kernel mode** is the high-power setting. All instructions are allowed, and the kernel's code and data are visible.
- A **system-call trap** is the one instruction (`syscall` above) that raises the mode and jumps to a kernel-chosen entry address.
- **Return-from-trap** is the privileged instruction that lowers the mode and resumes the user program at the saved PC.

**Why each design choice exists (causal "why").**

| Choice | Reason |
| --- | --- |
| Mode bit lives in the CPU, checked on every instruction | Software checks could be bypassed by the program; hardware checks cannot. |
| Trap jumps to a *fixed* address set up by the kernel at boot | If the program chose the target, it could jump into the middle of kernel code and skip the permission checks. |
| Kernel switches to its own stack | The program controls SP. It could point SP at garbage, or at memory the kernel must not overwrite. Kernel code that trusted it would crash or be hijacked. |
| Kernel saves user registers on entry | The kernel needs the registers for its own work, and the program expects its values back unchanged. |
| Return-from-trap is privileged | If user code could lower the mode freely, it could also *raise* it by jumping to any code with the bit set. |

**Misconception 1 (Predict → Refute → Repair).**

> [!question] Predict  
> A classmate says: "`write` is a function like any other. The only difference is that its code lives in the kernel." Which step in the table contradicts this?

> [!check]- Answer & Why  
> Step 3. An ordinary call (step 1) only pushes a return address and jumps, and the mode and stack stay the same. The trap changes the mode, and step 4 changes the stack. The code that runs in the kernel is also not reached by an address the caller chooses. It is reached through the single entry address from the rule table.
>
> **Repair:** the *library* `write` is an ordinary function. It *contains* the trap. The kernel's handler is a separate piece of code on the far side of the boundary. [Unverified] A bare system call round trip typically costs on the order of 100 ns or more depending on CPU and security mitigations, versus a few ns for an ordinary call. Treat that as a rough ballpark, not a measurement.

**Misconception 2.**

> [!question] Predict  
> Someone claims: "Every system call hands the CPU to a different process, because the kernel is a different program." In the trace for `write`, whose PID is in charge in steps 5 and 6?

> [!check]- Answer & Why  
> The same process's. Nothing in steps 3 to 7 replaces the user's PC, SP and registers with another process's. They are saved at step 4 and restored at step 7, which is exactly what makes the return seamless. The kernel runs *on behalf of the calling process* using the kernel's own code and stack. A call like `getpid` just returns a number and resumes the same program.
>
> **Boundary condition:** this unit shows that crossing the boundary does not *require* running someone else. Later units explain cases where the kernel does run other work before returning. That is a separate mechanism built on top of this one.

---

### Worked and Faded Examples

**Faded example (you complete the trace).** The program calls `getpid()`, which asks the kernel for this process's PID. Use the `write` table as your model.

| # | What happens | CPU mode | Active stack |
| --- | --- | --- | --- |
| 1 | `main` calls library `getpid` | user | (a) ___ |
| 2 | Library puts the call number for getpid in `rax`, executes the trap | (b) ___ after the instruction | user stack, for one instant |
| 3 | Entry code switches SP and saves user registers | kernel | (c) ___ |
| 4 | Handler reads the PID of the caller and returns it as the result | kernel | kernel stack |
| 5 | Kernel executes return-from-trap | (d) ___ afterwards | (e) ___ |

> [!question] Fill in (a) through (e), then answer: how many mode flips occurred in total?

> [!check]- Answer & Why  
> (a) user stack. (b) kernel. (c) kernel stack. (d) user. (e) user stack.
>
> **Two flips:** user→kernel at the trap, kernel→user at return-from-trap. Even for a trivially short request, the full crossing is paid for, because the safety rules (fixed entry, kernel stack, saved registers) do not depend on how much work the handler does.

---

### Contrasting Cases

| Case | Enters the kernel? | Mode change | Stack change | Why |
| --- | --- | --- | --- | --- |
| `write(1, "hi\n", 3)` | Yes | user→kernel→user | user→kernel→user | Needs the terminal or file, which only the kernel may touch. |
| `getpid()` | Yes | same | same | Even a tiny request needs kernel-owned data. [Unverified] Some C libraries once cached the PID in user space to avoid this, so behavior varies by library version. |
| `clock_gettime()` on typical Linux | Usually **no** | none | none | The kernel publishes a read-only page of time data that the library reads directly (the *vDSO*). [Unverified] Which calls use it varies by architecture and kernel version, and some clock sources fall back to a real trap. |
| `strlen(s)` (**non-example**) | **No** | none | none | Pure user code reading the program's own memory. It needs no privilege. |

**What the cases show.** "Is there a function named like a system call?" is not the test. The test is whether the work needs a privilege only kernel mode has. `clock_gettime` *looks* like a system call, but it can be served from user mode. `getpid` is tiny, yet it still crosses.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, list the steps from `main` calling `write` to `main` receiving the result. For each, give the CPU mode and the active stack.

> [!check]- Answer & Why  
> Ordinary call to library `write`, in user mode on the user stack. The library sets the call number and arguments in registers, still user and user stack. The trap flips the mode to kernel. Entry code switches SP to the kernel stack and saves the user registers. The handler runs in kernel mode on the kernel stack, and the result is placed in the result register. Return-from-trap restores the registers, flips the mode to user and restores the user stack. The library `ret`s to `main`.
>
> If you merged "trap" and "stack switch" into one step, note that they are separate: the mode flips at the trap instruction, and the entry code then changes SP.

> [!question] 2. Discrimination  
> For each, does it (almost always) execute a trap? (a) `printf("x")` flushing to the terminal, (b) `sqrt(2.0)`, (c) `read(0, buf, 10)`, (d) `fork()`.

> [!check]- Answer & Why  
> (a) Yes, eventually. `printf` itself is user code that formats text, but when its buffer is flushed it calls `write`, which traps. (b) No, because pure arithmetic needs no privilege. (c) Yes, because reading a descriptor needs kernel-owned files or devices. (d) Yes. Creating a process changes kernel tables, so `fork` is a system call too. The test is whether privilege is needed, not the name.

> [!question] 3. Novel transfer  
> A buggy program sets SP to `0` and then executes the trap. Explain why the kernel does not crash while handling the call, and what a naive design that kept using the user's SP would do.

> [!check]- Answer & Why  
> The entry code switches SP to the kernel's own stack before any real work. The kernel never pushes data through the user's SP, so the bad value is harmless to the kernel. It is simply restored on return, and the user program will crash on its own later. A design that kept the user's SP would push return addresses and locals through address 0 (or any address the program chose). At best that crashes the kernel, and at worst it lets the program steer where the kernel writes.

> [!question] 4. Spiral link  
> (a) In an ordinary call (ch00.it07), where is the return address kept? In a system call, where is the user's resume point kept? (b) The `write` handler receives `1` as the first argument. Using ch00.it09, say what that number refers to and who owns the table it indexes.

> [!check]- Answer & Why  
> (a) An ordinary call pushes the return address on the user stack. A trap saves the user's PC along with the other registers in kernel-controlled storage on entry. [Verified] On x86-64 the `syscall` instruction itself places the return PC in `rcx` before the entry code runs, and the entry code then preserves it. This matters because the user stack cannot be trusted. (b) `1` is a file descriptor, normally standard output. The process's table of descriptors is owned by the kernel, and the handler uses it to find which open file or terminal this process means.

---

### Retention Anchors

**Primitives**

- *User mode*: restricted CPU mode; privileged instructions are refused.
- *Kernel mode*: full-power mode; kernel code and data visible.
- *System-call trap*: the single instruction that raises the mode and jumps to a kernel-chosen entry address.
- *Return-from-trap*: privileged instruction that lowers the mode and resumes the saved PC and SP.

**Causal edges**

- Programs cannot be trusted with hardware → the mode bit is enforced by the CPU → a controlled doorway is needed.
- Entry address fixed by the kernel → no skipping permission checks.
- User SP is untrusted → entry code switches to the kernel stack.
- Registers saved on entry and restored on exit → the program resumes as if nothing happened.
- Only two flips per call (trap, return-from-trap) → the cost of the crossing is paid even for trivial calls.

**Refuted misconceptions**

- "A system call is an ordinary function call." The trap flips the mode and the entry code changes the stack. The library wrapper is the ordinary function.
- "Every system call switches to another process." The same process's state is saved and restored. Crossing the boundary does not require running someone else.

**Boundary:** some library calls, such as clock reads served by the vDSO, never enter the kernel. [Unverified] The exact set varies by architecture and kernel version.

**Next:** other ways the CPU can enter the kernel besides a deliberate trap (ch01.it02).
