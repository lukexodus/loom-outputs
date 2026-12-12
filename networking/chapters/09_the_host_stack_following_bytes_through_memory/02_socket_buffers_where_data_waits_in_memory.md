## Socket buffers: where data waits in memory

### Advance Organizer

Earlier in this chapter you met the sockets API as the application's contract: `write` and `read` return counts, and failures return `-1` with an `errno` code. Before that, you saw flow control, where a receiver advertises its *window*, the amount of free space it has left for incoming bytes.

This unit connects those two ideas. When your program calls `write` with 1 MB of data, the data does not go "onto the network". It goes into a region of kernel memory and waits there. A second region on the receiving machine does the same job. The fullness of those two regions explains why `write` sometimes returns instantly, why it sometimes sleeps, why it sometimes fails with `EAGAIN`, and where the receiver's window comes from.

**What problem this solves:** you will be able to trace a large write through memory and predict which side waits, and for what.

---

> [!question] Entry Prediction  
> A program calls a **blocking** `write` (the call sleeps until it can finish) for 1,000,000 bytes on a TCP connection. The receiving program has not called `read` even once. Assume the sender keeps 256,000 bytes of kernel memory for outgoing data and the receiver keeps 128,000 bytes for incoming data. Does `write` return? If not, how many of the 1,000,000 bytes are sitting somewhere other than the sender's own program memory?

> [!check]- Answer & Why  
> `write` does **not** return. About 384,000 bytes (128,000 + 256,000) are absorbed into the two kernel buffers, and the remaining ~616,000 are still in the sender's program memory. The receiver's buffer fills because nobody reads, so its window drops to zero and the sender stops transmitting. That fills the sender's buffer, and the sleeping `write` has nowhere to copy the rest. The sections below trace each step.

---

### Intuition to Formalism (Concreteness Fading)

**Concrete: a courier desk.**  
You hand a stack of parcels to a clerk. The clerk puts them on a shelf of limited size and keeps each parcel there *until the recipient signs for it*, because a parcel lost in transit has to be re-sent. The recipient has a mailbox of limited size, and the recipient's assistant empties it only when they get around to it. If the mailbox is full, the recipient tells the courier "stop, no room". The shelf then stops emptying, and the clerk stops accepting your parcels.

Map the pieces:

| Courier desk | Kernel reality |
| --- | --- |
| Your stack of parcels | The array in your program's memory |
| The clerk's shelf | **Send buffer**: kernel memory holding outgoing bytes |
| Keeping a parcel until signed for | Keeping bytes until they are *acknowledged* |
| The recipient's mailbox | **Receive buffer**: kernel memory holding arrived, unread bytes |
| "Stop, no room" | Advertised window = 0 |
| Assistant emptying the mailbox | The receiving program calling `read` |

**Representational: where each byte can be.**

```mermaid
flowchart LR
  subgraph S["Sender host"]
    SA["App array (user memory)"] -->|"write(): copy"| SB["Send buffer (kernel)"]
  end
  subgraph R["Receiver host"]
    RB["Receive buffer (kernel)"] -->|"read(): copy"| RA["App array (user memory)"]
  end
  SB -->|"bytes sent"| RB
  RB -.->|"ACK + window = free space"| SB
```

Each solid arrow into or out of a buffer is a **copy across the user/kernel boundary**. Your program cannot touch kernel memory directly (its address space is private, and the system call is the only door), so the kernel copies bytes in during `write` and out during `read`. The dotted arrow is feedback: ACKs free send-buffer space, and the window tells the sender how much free receive-buffer space remains.

---

#### Worked Example: tracing the 1 MB write

Setup (round decimal numbers, buffers start empty): send buffer 256,000 bytes, receive buffer 128,000 bytes, initial window 128,000, instant network, receiving program never reads. Real kernels adjust buffer sizes automatically and count some bookkeeping overhead, so use these numbers for the *shape* of the behavior, not as predictions for your machine.

| Moment | What happens | Send buffer used | Receive buffer used | Bytes only in app memory |
| --- | --- | --- | --- | --- |
| 0 | `write(fd, buf, 1000000)` is called | 0 | 0 | 1,000,000 |
| 1 | Kernel copies the first 256,000 bytes in. Buffer full, so the call sleeps. | 256,000 | 0 | 744,000 |
| 2 | The window allows 128,000 bytes out. They arrive and sit unread. The receiver advertises window 0. | 256,000 (128,000 sent but **unacknowledged**) | 128,000 | 744,000 |
| 3 | The ACK for 128,000 bytes arrives, freeing that space. | 128,000 | 128,000 | 744,000 |
| 4 | The sleeping `write` wakes and copies 128,000 more bytes in. | 256,000 (all unsent) | 128,000 | 616,000 |
| 5 | Window is 0, so transmission stops. `write` sleeps again. | 256,000 | 128,000 | 616,000 |

**Why each step happens:**

- Step 1 sleeps because the call promises to take *all* bytes. Only free buffer space lets it make progress.
- Step 3 frees space only on ACK. The kernel must hold the bytes until then in case it has to send them again.
- Step 5 is stable. Only a `read` by the receiver can change anything.

**The chain reaction when the reader finally acts.** Suppose the receiver reads 64,000 bytes. The `read` copies them out to the program's memory, so the receive buffer has 64,000 bytes free and the sender is told window = 64,000. The sender transmits 64,000 bytes, the ACK frees 64,000 bytes of send buffer, and the sleeping `write` copies 64,000 more bytes in. Each byte the slow reader consumes lets exactly one more byte of the 1 MB through.

> [!question]  
> After step 5, the receiving program reads 64,000 bytes. How many of the 1,000,000 bytes are now only in the writer's app memory, once everything settles?

> [!check]- Answer & Why  
> 552,000. The read frees 64,000 bytes in the receive buffer, so 64,000 more travel across, are ACKed, and free 64,000 bytes of send buffer. The blocked `write` copies in 64,000 more bytes, so 616,000 − 64,000 = 552,000 remain in the app's memory. Both buffers end up full again because the writer is faster than the reader.

---

#### Faded Example: the same flow on a non-blocking socket

Now the writer uses a **non-blocking** socket. A non-blocking `write` never sleeps. It copies what fits right now and returns that count, or returns `-1` with `errno` set to `EAGAIN` ("try again later") if nothing fits. Same buffers, same never-reading receiver, same 1,000,000 bytes, and the program simply calls `write` again with the remaining bytes each time.

**Step A (fully worked):** The first call finds an empty 256,000-byte send buffer, copies 256,000 bytes, and returns `256000`. It does not wait for transmission or ACKs, because copying into the buffer is all `write` promises.

> [!question]  
> **Step B (you predict):** The program calls `write` again a microsecond later, before any ACK could have arrived. What does it return?

> [!check]- Answer & Why  
> `-1` with `errno = EAGAIN`. The send buffer is still full of bytes that are either unsent or sent-but-unacknowledged, and no ACK has freed any space. A blocking socket would sleep here, but a non-blocking one reports "no room right now" and returns immediately.

> [!question]  
> **Step C (you predict):** A few moments later, the receiver's kernel has accepted 128,000 bytes and ACKed them. The program calls `write` again. What does it return, and what do the calls return after that, as long as the reader stays idle?

> [!check]- Answer & Why  
> The call returns `128000`. The ACK freed 128,000 bytes of send buffer, and those are the only bytes that fit. After that the buffer is full again (the receive buffer is full and the window is 0), so every further call returns `-1` with `EAGAIN`. The total absorbed is 256,000 + 128,000 = 384,000, which matches the blocking trace.

> [!question]  
> **Step D (you predict):** The reader reads 64,000 bytes. After the sender has transmitted the newly allowed bytes and received the ACK, what does the next `write` return?

> [!check]- Answer & Why  
> `64000`. The read opened a 64,000-byte window, those bytes moved across and were ACKed, and that freed 64,000 bytes of send buffer. The `write` can copy exactly that much and no more. The reader's consumption rate sets the writer's rate in both blocking and non-blocking modes. The modes differ only in what the writer does while it waits.

---

### First-Principles Mechanism & Misconceptions

**Why must the kernel copy and keep the bytes?** There are two causal reasons.

1. **Private memory.** The kernel cannot count on your array staying put. Your program may overwrite or free it the moment `write` returns, so the kernel copies the bytes during the call and your array is free to reuse immediately.
2. **Retransmission.** If a transmitted byte is lost, someone has to still have it. The only candidate is the sender's kernel, so the bytes stay in the send buffer until an ACK says the receiver's kernel has them.

**Where does the window come from?** It is the free space in the receive buffer. Bytes arrive and sit there until the program's `read` copies them out. A slow reader leaves the buffer fuller, which means a smaller window, which means a slower sender.

**Which side blocks?**

| Buffer state | Blocking call sleeps | Non-blocking call returns |
| --- | --- | --- |
| Send buffer **full** | `write` | `write` → `-1`/`EAGAIN` |
| Receive buffer **empty** | `read` | `read` → `-1`/`EAGAIN` |

In the slow-reader scenario the **fast writer** is the one that blocks. The slow reader is busy working through its data and never blocks. The mirror case is a fast reader and a slow writer, where `read` blocks on an empty receive buffer.

---

#### Misconception 1: "Data goes straight to the wire when I call write"

> [!question]  
> **Predict:** A non-blocking `write` returned `256000`. Has the receiver's program received any of those bytes?

> [!check]- Refute & Repair  
> **Refute:** Not necessarily. In the trace above, `write` returned 256,000 while the receiving program had read nothing, and later calls returned `EAGAIN`. A successful return means "the kernel copied these bytes into the send buffer", not "they were sent" and certainly not "the peer's program got them".  
> **Repair:** `write` returns when bytes are *accepted into kernel memory*. After that, the bytes wait for the window to allow them out, for the receiver's kernel to take them, and, much later, for the receiving program to `read` them.

#### Misconception 2: "The send buffer empties as soon as bytes are transmitted"

> [!question]  
> **Predict:** If the kernel freed bytes from the send buffer the instant it transmitted them, what would go wrong when a transmitted byte is lost on the way?

> [!check]- Refute & Repair  
> **Refute:** The sender would have nothing to re-send, because the only copy was just freed. This is why the kernel keeps transmitted bytes until they are acknowledged.  
> **Repair:** Send-buffer space is released by an **ACK**, not by transmission. "Sent but unacknowledged" bytes still occupy the buffer, and that is why a slow or stalled receiver can fill the sender's buffer. It is also worth knowing that an ACK means the receiver's *kernel* has the bytes, not that the receiving program has read them. Data can be ACKed and still sit unread in the receive buffer.

---

### Contrasting Cases

| Case | Reader | Writer mode | What `write` does | Who waits, and why |
| --- | --- | --- | --- | --- |
| 1 | Reads 10,000 B/s | Blocking | Sleeps until the last byte is copied into the send buffer | Writer: send buffer full |
| 2 | Reads 10,000 B/s | Non-blocking | Returns partial counts, then `-1`/`EAGAIN` | Writer's code must retry later; the kernel never sleeps it |
| 3 | Reads as fast as data arrives | Blocking | Returns quickly; buffers drain as fast as they fill | Nobody for long |
| 4 (mirror) | Idle writer, reader calls `read` | Blocking `read` | Sleeps while the receive buffer is empty | Reader: nothing to read |
| **Non-example** | n/a | n/a | Bytes still in the program's own array, not yet passed to `write` | Not buffering at all: the kernel has no record of them, and they do not affect the window |

Cases 1 and 2 are the same physical situation seen through two call styles. Case 3 shows that buffers only cause waiting when the reader falls behind. The non-example is easy to confuse with buffering, but bytes waiting in your own variables are invisible to the network stack.

> [!question]  
> In Case 1, the reader consumes 10,000 bytes per second. Using the 1,000,000-byte trace (384,000 bytes absorbed by the buffers), roughly how long does the blocking `write` take to return? Use $\text{time} = \text{size} / \text{rate}$.

> [!check]- Answer & Why  
> About 61.6 seconds. The write returns once its last byte is in the send buffer. At that point both buffers are full, so the reader must have consumed all bytes except the 384,000 still held in the buffers: $1{,}000{,}000 - 384{,}000 = 616{,}000$ bytes. At 10,000 B/s, $616{,}000 / 10{,}000 = 61.6$ s. The return time is set by the reader's speed, not the network's.

---

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** List, in order, what must happen before a blocked `write` can copy more of your data into the kernel, starting from the receiving program calling `read`.

> [!check]- Answer & Why  
> (1) `read` copies bytes out of the receive buffer, freeing space. (2) The receiver advertises a larger window. (3) The sender transmits newly allowed bytes. (4) The receiver's kernel ACKs them. (5) The ACK frees space in the send buffer. (6) The blocked `write` wakes and copies more bytes in. Every link is a "free space" signal moving backward through the pipeline.

> [!question]  
> **Discrimination.** On two machines, `ss -tn` shows machine A with a large number in the **Send-Q** column (bytes written but not yet acknowledged) and machine B with a large number in **Recv-Q** (bytes received but not yet read by the program). Is the network the main suspect? What does this suggest?

> [!check]- Answer & Why  
> The network is not the main suspect. Machine B's kernel already holds a lot of data that its own program has not read, so B's window is shrinking and A's send buffer cannot drain. The evidence points to the application on B being slow or stalled at calling `read`. A network fault would instead show data piling up *unacknowledged* with an empty Recv-Q on B.

> [!question]  
> **Novel transfer.** A program writes a 600,000-byte message on a **blocking** socket whose send buffer holds 256,000 bytes. The receiver has plenty of room and reads promptly. The call returns, and the program immediately prints "message delivered". Is that claim justified? Describe what is true at that moment.

> [!check]- Answer & Why  
> Not justified. When `write` returns, all 600,000 bytes have been *copied into the send buffer* at some point, but up to the last 256,000 of them may still be unsent or unacknowledged, since the buffer can hold that many at once. Those bytes can still be lost and need re-sending, and the receiving program may not have read any of the data. "Returned" means "accepted into kernel memory", not "delivered".

> [!question]  
> **Spiral link (processes and system calls).** Right after `write` returns, your program overwrites the array it just passed in. Could this corrupt bytes already "written"? Explain using the user/kernel boundary.

> [!check]- Answer & Why  
> No. During the system call the kernel switches to kernel mode and copies the bytes out of your private user memory into its own buffer. After the call returns, the kernel's copy is independent of your array. This is also why the copy exists: the kernel cannot trust that your memory will stay unchanged and cannot reach into it later on its own schedule.

---

### Retention Anchors

- **Two kernel buffers:** the send buffer holds bytes that are unsent or sent-but-unacknowledged; the receive buffer holds bytes that arrived but have not been read.
- **Copies at the boundary:** `write` copies user memory → send buffer, and `read` copies receive buffer → user memory. The call is the door.
- **What frees what:** an ACK frees send-buffer space, a `read` frees receive-buffer space, and free receive space *is* the advertised window.
- **What blocks what:** a full send buffer blocks (or `EAGAIN`s) `write`, and an empty receive buffer blocks (or `EAGAIN`s) `read`.
- **Causal chain for a slow reader:** slow `read` → full receive buffer → window 0 → sender stops → send buffer fills → `write` blocks or returns `EAGAIN`.
- **Refuted:** "`write` puts data on the wire" is wrong; it only means the data is accepted into kernel memory. "Send buffer empties on transmit" is wrong; it empties on ACK, because lost bytes must be re-sendable.
- **Return means accepted, not delivered:** a successful `write` says nothing about whether the receiving program has the data.
