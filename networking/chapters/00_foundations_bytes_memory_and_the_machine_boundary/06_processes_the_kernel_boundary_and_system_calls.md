## Processes, the kernel boundary, and system calls

### Advance Organizer

**Where this fits.** So far you have treated bytes as things sitting in memory: a buffer at an address, a header at fixed offsets, text as a byte sequence. This unit asks who is allowed to touch what. Your program owns some memory. It does not own the screen, the disk, or the network card.

**The problem it solves.** Everything later in this course (bytes leaving a machine, arriving on another, being read by a program) passes through one gate inside each machine. If you picture the program writing straight to the wire, every later diagnosis will look in the wrong place.

**Three new terms, each defined when it first appears:**

| Term | One-line meaning |
| --- | --- |
| Process address space | The private memory a running program sees |
| User mode vs kernel mode, and the system call | Two privilege levels of the CPU, and the one doorway between them |
| File descriptor | A small integer that names a resource the kernel holds for you |

*Refresher from ch00.it04:* memory is a long row of addressed bytes, so a buffer is "start address plus offsets." That picture still holds, but now it applies to one program's private row.

> [!question] Entry Prediction  
> A Python program runs `os.write(1, b"hi\n")`, and the letters `hi` appear in your terminal. Before reading on, commit to answers:
>
> 1. Which code actually puts the bytes on the screen: your program, or something else?
> 2. What do you think the `1` means?
> 3. When the call finishes, is the buffer holding `hi\n` the same memory the screen reads from, or has the data been copied?
>
> > [!check]- Answer & Why
> >
> > 1. Something else, the **kernel**: the core of the operating system, the one program with full control of the hardware. Your program is not allowed to drive the screen, so it asks the kernel to do it.
> > 2. `1` is a **file descriptor**, a small integer. It is a number your process uses to name "my terminal output" when it asks the kernel for something. It is not the terminal itself.
> > 3. Copied. The kernel reads the bytes out of your buffer into its own memory. If it read them in place, your program could change the buffer mid-operation and corrupt what is being sent, so the copy buys safety.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a bank teller

You never walk into the vault. You write a slip ("withdraw 40 from account 7") and hand it through the window. The teller checks the slip, goes into the vault, does the work, and passes back cash plus a receipt. You have your own desk (your private memory) but no vault access, and the window is the only way through.

In this picture:

- your **desk** is the process's private memory;
- the **vault** is the hardware, guarded by the kernel;
- the **window** is the system call.

#### Representational: what one program sees

A **process** is one running program together with its resources. Its **address space** is the range of addresses it may use, and every address in it belongs to that process alone. Address `0x1000` in process P and address `0x1000` in process Q are different bytes. The kernel arranges this.

```mermaid
flowchart TB
  subgraph UM["User mode: this process only"]
    BUF["buffer at address A: 68 69 0A"]
    TAB["descriptor table: 0 = terminal in, 1 = terminal out, 2 = terminal errors, 3 = notes.txt"]
  end
  GATE["system call: write(1, A, 3)
CPU switches to kernel mode"]
  subgraph KM["Kernel mode: kernel only"]
    LOOK["look up entry 1 in this process's table"]
    COPY["check A..A+2 is the caller's memory, then copy 3 bytes into kernel memory"]
    DEV["kernel's own device code sends bytes to the terminal"]
  end
  BUF --> GATE
  TAB --> GATE
  GATE --> LOOK --> COPY --> DEV
  DEV -->|"return value 3, back to user mode"| BUF
```

#### Abstract: the invariant

> A process touches only its own address space. For anything outside it (screen, disk, network), the process makes a **system call**: a request that switches the CPU into **kernel mode**, where the kernel does the work and then switches back to **user mode**. Resources are named by **file descriptors**: integers that index a per-process table the kernel keeps. Data crossing the boundary is **copied**.

---

### Worked Example: tracing `os.write(1, b"hi\n")`

The three bytes are `68 69 0A` in hex: `h`, `i`, and the LF byte from the framing unit (ch00.it05).

| Step | What happens | Why it must happen this way |
| --- | --- | --- |
| 1 | The program builds the 3 bytes in its own memory, starting at some address $A$. | User mode can read and write only its own address space, so the data has to start there. |
| 2 | It puts "write" plus the arguments (descriptor 1, address $A$, length 3) in agreed places, then runs a special CPU instruction. | The instruction is the only legal way to ask for kernel mode. The CPU jumps to a kernel entry point fixed in advance, so the program cannot choose where in the kernel it lands. |
| 3 | The CPU is now in **kernel mode**: privileged instructions that talk to hardware are allowed. | Hardware access is blocked in user mode so one buggy program cannot damage the machine or other programs. |
| 4 | The kernel looks up index 1 in this process's descriptor table. It finds "terminal output." | The number means something only inside this process's table. |
| 5 | The kernel checks that $A$ through $A+2$ lie inside the caller's address space, then copies the 3 bytes into its own memory. | The check stops a program from tricking the kernel into reading someone else's memory. The copy means later changes to the buffer cannot alter what is in flight. |
| 6 | Kernel code that knows the terminal delivers the bytes. | Only kernel-side code is permitted to talk to the device. |
| 7 | The kernel stores the return value **3** (bytes accepted) and switches back to user mode. | The program learns how much was taken. It must not assume the full length was. |

**Try it (Linux; on macOS use `lsof -p $$`).** Run `ls -l /proc/self/fd`. You will see entries `0`, `1`, `2` pointing at your terminal, plus one more for the directory the command itself is reading. That listing is the descriptor table for that one running command.

---

### Faded Example: reading a file

Same pattern, less scaffolding. A program runs:

```python
fd = os.open("notes.txt", os.O_RDONLY)
data = os.read(fd, 5)
```

> [!question] Faded Step 1  
> A new process starts with descriptors 0, 1, and 2 already in its table. What integer does `os.open` most likely return, and why?
>
> > [!check]- Answer & Why  
> > Most likely **3**. The kernel hands out the lowest unused index, and 0, 1, 2 are taken. The integer is just a slot number in this process's table. The kernel records "notes.txt, currently at position 0" in that slot.

> [!question] Faded Step 2  
> `os.read(3, 5)` asks for up to 5 bytes. Which memory ends up holding them, and who writes them there?
>
> > [!check]- Answer & Why  
> > The bytes land in a buffer in the **process's own address space**, and the **kernel** writes them there. The program cannot reach the disk, so the kernel fetches the bytes and copies them across the boundary into user memory. The call returns the count actually delivered. It can be fewer than 5, for example near the end of the file.

> [!question] Faded Step 3  
> The program runs `os.read(3, 5)` a second time and gets different bytes from the first call, with no change to `fd`. Where is the difference stored?
>
> > [!check]- Answer & Why  
> > In the kernel's record for slot 3: its current position (an offset into the file) moved forward by the bytes already read. The integer 3 stayed the same. This shows the descriptor is not the file or the data. It is a name for a kernel-held record.

---

### First-Principles Mechanism & Misconceptions

**Why the boundary exists.** If any program could command hardware or read any address, one crash or one malicious program could corrupt every other. The CPU enforces two levels: user mode (restricted) and kernel mode (full). Only the kernel runs in the second, and the system call is the one controlled way in.

**Why copying happens.** The kernel cannot trust that user memory stays valid or unchanged, and it must not let a program hand it addresses it does not own. So it validates, then copies.

**Boundary conditions you can predict:**

- An invalid descriptor number (say 99, never opened): the call fails with an error return, not a crash. The table has no such entry.
- An address outside your address space: the call fails (or the program is stopped). The kernel refuses to touch memory you do not own.
- A request for $n$ bytes may complete with fewer than $n$. The return value is the truth, not your request.

#### Misconception 1: "The application writes bytes straight to the network card."

- **Predict.** Suppose true. Then a program could send bytes to anywhere on the machine's hardware, and two programs writing at once would tangle their bytes with no one to arbitrate.
- **Refute.** In user mode, instructions that talk to devices are forbidden. The worked example showed step 6 happening in kernel code, after step 3's mode switch. Your program only ever writes into its own buffer and asks.
- **Repair.** *The program hands bytes to the kernel via a system call; the kernel's device code talks to the hardware.* Every "data leaves the machine" story starts with a system call and a copy.

#### Misconception 2: "A file descriptor is the file itself."

- **Predict.** Suppose true. Then descriptor 3 would mean the same thing in every process, and the position in the file would be stored in the number.
- **Refute.** Two processes can each hold a descriptor 3 for different files. In Faded Step 3 the number never changed while the position did. The number is only an index into a table the kernel keeps for each process.
- **Repair.** *A descriptor is a small integer: a slot in a per-process table. The slot refers to a kernel-held record.* The record may point at a file, a terminal, or a network endpoint called a **socket**. The same `write` call works on all of them, which is why one tiny integer type covers so many kinds of resource.

---

### Contrasting Cases

|  | Case A: print to terminal | Case B: read a file | Case C: send over the network | **Non-example:** edit a list |
| --- | --- | --- | --- | --- |
| Code | `os.write(1, b"hi\n")` | `os.read(3, 5)` | `os.write(s, data)` where `s` came from opening a socket | `items[0] = 0x41` |
| Uses a system call? | Yes | Yes | Yes | **No** |
| What the integer names | terminal output | `notes.txt` | a network endpoint | nothing; no descriptor involved |
| Direction of the copy | user → kernel | kernel → user | user → kernel | none; it stays in user memory |
| Who touches hardware | kernel | kernel | kernel (not the program) | no one; only RAM in your own address space |

**What varies:** the resource and the copy direction. **What stays fixed:** descriptor → kernel record, mode switch, copy across the boundary. The non-example shows the opposite condition: purely in-process work runs in user mode with no kernel involved. Case C also shows that "send over the network" starts as exactly the same kind of call as Case A.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, list what happens between your program calling `write(1, A, 3)` and the call returning. Include the mode switch, the table lookup, and the copy.
>
> > [!check]- Answer & Why  
> > The program runs the special instruction, so the CPU enters kernel mode at a fixed kernel entry point. The kernel looks up index 1 in this process's descriptor table, checks that $A$ through $A+2$ belong to the process, and copies the 3 bytes into kernel memory. Kernel device code delivers them. The kernel stores the byte count as the return value and switches back to user mode. Each step has a protective reason: restricted hardware access, a per-process name table, a validity check, and a copy that insulates the kernel from later buffer changes.

> [!question] 2. Discrimination  
> For each, say whether it causes a system call, and why: (a) XOR-ing a byte in a buffer you already hold, (b) reading 100 bytes from descriptor 4, (c) computing `0x1F00 >> 8`.
>
> > [!check]- Answer & Why  
> > (a) **No.** It is a CPU operation on your own memory. (b) **Yes.** Descriptor 4 names a kernel-held resource, so the bytes must come through the kernel. (c) **No.** It is arithmetic in user mode. The test is whether the work touches something outside your address space.

> [!question] 3. Novel transfer  
> Process P and process Q both have a descriptor numbered 5. P's process reads from it and gets bytes that Q never sees. Q reads from its own 5 and gets different bytes. Explain how this is possible, and say what you would conclude if two *different integers* in one process's table both referred to the same file.
>
> > [!check]- Answer & Why  
> > Each process has its own table, so "5" is looked up in P's table for P and in Q's table for Q; the same integer can map to different kernel records. If two integers in one table pointed at the same file, that would not break anything: a descriptor is just a slot name, and the kernel is free to let two slots refer to the same underlying resource. The number carries no identity of its own.

> [!question] 4. Spiral link (ch00.it05: text as bytes and framing)  
> Your program calls `os.write(1, b"line one\nline two\n")` once. Does the kernel know there are two lines? What does this imply about where framing lives?
>
> > [!check]- Answer & Why  
> > No. The kernel moves a count of bytes from your buffer. The `0A` bytes are just bytes to it. "Lines" exist only because the program (and whoever reads) agree to treat LF as a delimiter. Framing is therefore the application's job, and since a read can return fewer bytes than requested, a reader cannot assume one call returns one whole line.

---

### Retention Anchors

**Primitives**

- **Process address space:** private memory; the same address in two processes is different bytes.
- **User mode / kernel mode:** restricted vs full-privilege CPU levels.
- **System call:** the only doorway from user mode to the kernel.
- **File descriptor:** small integer indexing a per-process table of kernel-held records.

**Causal edges**

- Hardware is off-limits in user mode, so I/O requires a system call.
- The kernel validates and **copies** data across the boundary, which protects both sides.
- The return value reports what actually happened, not what was requested.
- A descriptor refers to a record that holds position and target; the integer stays constant while the position changes.

**Refuted misconceptions**

- ~~The application writes straight to the network card~~ → the kernel does, on request.
- ~~A file descriptor is the file~~ → it is a slot number naming a kernel record.
