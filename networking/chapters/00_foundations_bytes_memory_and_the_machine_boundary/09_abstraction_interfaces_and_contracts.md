## Abstraction, interfaces, and contracts

### Advance Organizer

**Where this fits.** So far in this chapter you have built the bottom of the machine: bits, bytes, memory addresses, headers as named fields at fixed offsets, and the system-call boundary. **Refresher (ch00.it06):** a process asks the kernel to do privileged work, such as writing to a file through a file descriptor (an integer handle), by making a system call. Later units follow a message as it leaves your program's memory and passes through many pieces of software and hardware you did not write. You cannot read all of their insides, so you need a way to reason about each piece without doing that.

**The problem.** Two bad strategies are common:

- "I must understand everything underneath me." This is impossible.
- "I'll trust whatever the name suggests." This leads to surprises, such as a save that succeeded and the data vanishing after a power cut.

**Two terms to start with.**

- An **interface** is what a component offers to its users: the operations, what you hand in, and what you get back.
- The **implementation** is how the component does the work inside.

Dataset: the third strategy, reading a component by its *contract*, sits between the two bad ones. You will build it below.

> [!question] Entry Prediction  
> This program (Python on a Linux machine, our default assumption) writes 5 bytes to a file:
>
> 
>
```python
import os
fd = os.open("demo.txt", os.O_WRONLY | os.O_CREAT, 0o644)
n = os.write(fd, b"hello")
print(n)          # prints 5
```
>
> Right after `print(n)` shows `5`, the power is cut. After reboot, which is most likely?  
> A) `demo.txt` always contains `hello`, because `write` reported success.  
> B) `demo.txt` might be empty, even though `write` reported success.  
> C) `demo.txt` contains `hello`, because the kernel always writes to disk before returning.
>
> Commit to an answer before opening the check.
>
> [!check]- Answer & Why  
> **B** is the safe reading. The call returned `5` to tell you the kernel *accepted* 5 bytes. Disks are far slower than memory, so the kernel usually keeps accepted bytes in its own memory first and sends them to the disk a little later. A power cut in that gap loses them. A and C both treat "success" as meaning "physically stored", which the call never promised.

### Intuition to Formalism (Concreteness Fading)

**Concrete: a tracked parcel.** You hand a parcel and a fee to a counter clerk and get a receipt. You never see the trucks, sorting rooms, or routes. The service makes three kinds of statements:

- **Needs from you:** an address, correct postage, a sealed box.
- **Promises:** a tracking number now, and a delivery attempt within a stated window or a refund.
- **Does not promise:** a particular truck, a particular hour, or good weather.

A storm delays the parcel. The delay is outside the promises, so nothing was broken. But a plan that assumed "arrives tomorrow at 9:00" was built on something nobody promised.

**Representational: the same shape for `write(fd, buf, n)`.** Here `fd` is the file descriptor, `buf` is a byte buffer in your memory, and `n` is how many bytes to write.

|  | Statement |
| --- | --- |
| **Needs from below / from you** | `fd` is open for writing; `buf` holds at least `n` readable bytes; the storage has room |
| **Promises upward** | Returns `k`, the number of bytes accepted; after it returns, you may reuse `buf` (the kernel has copied the bytes); reads of the same file on this machine will see these bytes |
| **Does NOT promise** | That the bytes are on the physical disk; how long the call takes; that `k` equals `n` for every kind of descriptor |

```mermaid
flowchart TB
  A["Your program"] -->|"calls write(fd, buf, n)"| B["INTERFACE<br/>contract: returns k bytes accepted"]
  B --> C["IMPLEMENTATION (hidden)<br/>copy bytes into kernel memory"]
  C -.->|"later, much slower"| D["Disk"]
  D -.->|"LEAK: a power cut before this point loses the data"| A
```

**Abstract invariant.**

- **Contract** = what the component *needs* + what it *promises* + (implicitly) everything it does *not* promise.
- **Leaky abstraction** = a hidden implementation detail that shows up in behavior you can observe, such as timing, failure, or memory layout. It shows up exactly where the contract is silent.
- **Rule:** write code that depends only on the contract. When you must depend on more, ask for a stronger contract explicitly.

### First-Principles Mechanism & Misconceptions

**Why abstractions exist.** A file descriptor (ch00.it06) lets the same `write` call work on a regular file, a terminal, or a pipe. The caller sees one interface, and the kernel swaps implementations underneath. That swap only works because the caller relies on the contract rather than on any one implementation.

**Why leaks are inevitable.** The interface is deliberately smaller than the implementation. Anything the interface omits (speed, failure timing, byte layout) still exists, and the machine does not stop it from affecting you.

**Worked Example: tracing `os.write(fd, b"hello")`.**

1. Your process makes the system call. Control crosses from user mode to kernel mode, and the kernel can now read your 5 bytes.
2. The kernel copies the 5 bytes into its own memory. *Why:* copying memory is quick, so the caller is not held up by the slow disk.
3. The call returns `5`. *Why:* the contract's job is to report how many bytes were accepted.
4. Later, the kernel sends the bytes to the disk. *Why:* sending many small pieces together is cheaper than one at a time.

The failure window is between steps 3 and 4. Here is a sense of the scale involved. Take a 500 MB buffer and a disk that writes 800 Mbit/s. $800 \div 8 = 100$ MB/s, so $500 \div 100 = 5$ s of disk work. The copy in step 2 can usually finish in a small fraction of that (the exact figure depends on the machine, [Inference]), so the call can return long before the disk work finishes.

**The stronger contract.** `fsync(fd)` (a call meaning "flush this file's pending data to storage") returns only after the kernel has handed the data to the storage device and asked it to commit. Hardware can still misbehave, but the contract is much stronger.

> [!question] Try it (Linux/GNU `dd`)  
> Run these two commands and compare the rates `dd` prints:
>
> 
>
```
dd if=/dev/zero of=demo.bin bs=1M count=200
dd if=/dev/zero of=demo.bin bs=1M count=200 conv=fsync
```
>
> Predict which reports the lower rate, and why.
>
> [!check]- Answer & Why  
> The `conv=fsync` run usually reports the lower rate, because its timing includes waiting for the storage device, while the first run mostly measures copying into kernel memory. The gap varies with hardware, and on very fast storage it can be small, so treat the direction as typical, not guaranteed. The point is that identical-looking `write` calls hide very different work, and the hidden work shows up in the clock.

**Misconception 1: "An abstraction guarantees everything its name suggests."**

> [!question] Predict  
> A component's contract reads: "*Reliable:* every accepted byte is delivered in order, or you are told it failed." Which are promised?  
> (a) delivered within one second, (b) never fails, (c) you will learn about a failure, (d) bytes arrive in order.
>
> [!check]- Refute & Repair  
> Only **(c)** and **(d)** are promised. "Reliable" here means *no silent loss and no reordering*. It does not mean fast or failure-free. **Repair:** replace "what does the name make me expect?" with "which sentences of the contract say this?"

**Misconception 2: "Hiding details means those details cannot affect behavior."**

> [!question] Predict  
> Your machine stores the 16-bit value `0x1234` in memory as bytes `34 12`. The integer interface says only "this is 4660." Can you depend on that byte order in a file format?
>
> [!check]- Refute & Repair  
> No. Byte order is a hidden detail of this machine, and the integer's contract does not mention it. Another machine may store `12 34`. **Repair:** "hidden" means *you need not know it to use the component correctly under the contract*. It does not mean the detail cannot be observed. It becomes observable the moment you look at the bytes.

### Contrasting Cases

| Case | Interface says | Contract promises | Contract is silent on (the leak) | Safe reliance? |
| --- | --- | --- | --- | --- |
| **A. `write` to a file** | "Write `n` bytes" | Returns bytes accepted; `buf` reusable | Physical storage time; failure window | Rely on the return count only; use `fsync` for durability |
| **B. 16-bit integer** | "A number 0 to 65535" | Arithmetic behaves correctly | Byte order in memory | Rely on arithmetic only; encode bytes by an explicit format |
| **C. Text string** | "Text of 4 characters" | Characters round-trip through encoding | Byte count (UTF-8 is 1 to 4 bytes per character) | Rely on characters only; length prefixes count *bytes* |
| **Non-example** | "My machine happens to store `34 12`, so my file uses that order" | *(nothing)* | *(everything)* | **No.** It copies an implementation accident, not a contract |

**What the cases share:** A, B, and C each have a small promised surface and a large hidden surface. The non-example mistakes the hidden surface for the promised one.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Name the three parts of a component's contract, and give one leak of `write` to a file.
>
> [!check]- Answer & Why  
> The parts are **what it needs**, **what it promises**, and **what it does not promise**. One leak: bytes accepted by `write` may not be on disk yet, so timing and failure behavior differ from what the name "write" suggests. The contract is silent on both.

> [!question] 2. Discrimination  
> For each statement, say whether it relies on the **contract** or on a **leaked detail**.  
> (i) "`write` returned 5, so the bytes are physically stored."  
> (ii) "`write` returned 5, so I may overwrite `buf`."  
> (iii) "My CPU stores `0x1234` as `34 12`, so the file format does too."  
> (iv) "The format says big-endian, so I decode with shifts."
>
> [!check]- Answer & Why  
> (i) assumes something **not promised**. (ii) is **contract** (the kernel copied the bytes). (iii) relies on a **leaked detail** of this machine. (iv) is **contract**, because the decoding follows the format's stated order and works on any CPU.

> [!question] 3. Novel transfer  
> A format puts a 2-byte big-endian length prefix before UTF-8 text. The text is `café` (4 characters). The letter `é` is the two bytes `C3 A9`. What are the two prefix bytes, and which interface count was the wrong one to use?
>
> [!check]- Answer & Why  
> `café` is `63 61 66 C3 A9`, which is **5 bytes**, so the prefix is `00 05`. The *character* count (4) is the interface's view. The byte count (5) is what the wire format needs. Using 4 would make the reader stop one byte early.

> [!question] 4. Spiral link (memory as addressed bytes, ch00.it04)  
> The header contract: offset 0 is the version (1 byte), offset 1 the flags (1 byte), offsets 2 to 3 the payload length (big-endian), and the payload starts at offset 4. Decode the buffer `01 00 00 03 48 49 21`. Then say what a reader must check if the buffer were only 6 bytes long.
>
> [!check]- Answer & Why  
> The length is `0x0003 = 3`. The payload is offsets 4 to 6, `48 49 21`, which is ASCII `HI!`. If the buffer held only 6 bytes, then $4 + 3 = 7$ exceeds the 6 available. The contract *needs* a buffer long enough to hold the header plus the stated payload length, so the reader must check the bytes available *before* reading. Skipping that check is where a "hidden" detail (how many bytes were really received) turns into a bug.

### Retention Anchors

**Key Points**

- **Lean primitives:** interface (what you can call); implementation (how it works inside); contract (needs + promises + non-promises); leak (hidden detail seen in timing, failure, or layout).
- **Causal edges:** interface smaller than implementation → contract is silent somewhere → silent places leak. Relying on contract → implementation can change without breaking you.
- **Refuted misconceptions:** (1) A name is not the contract: "reliable" does not mean instant or failure-free. (2) Hidden is not unobservable: byte order, timing, and failure windows all show through.
- **Habit to carry forward:** for every piece, ask "what does it need, what does it promise, and where is it silent?"

**Next Steps**

Next is ch00.it10, which introduces clock arithmetic and one-way operations. From here on, apply this unit's three questions to each new component you meet.
