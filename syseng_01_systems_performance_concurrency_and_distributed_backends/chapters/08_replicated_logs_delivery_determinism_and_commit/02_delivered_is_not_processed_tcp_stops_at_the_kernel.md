## Delivered Is Not Processed: TCP Stops at the Kernel

### Advance Organizer

Chapter 7 made **one machine's** memory of a change survive a crash. Chapter 8 is about copying a log between machines. Before you can copy anything, you need to know what a sender learns from sending.

Three refreshers:

- **POSIX sockets:** you `write()` bytes into a TCP socket's file descriptor, and the peer `read()`s them from its own.
- **Deadlines and retries (ch05.it07):** a client stops waiting at its deadline, and careless retries multiply load.
- **The write-ahead rule (ch07.it03):** make the redo record durable before acting on the change or acknowledging it.

One term first: the **kernel** is the core of the operating system. It runs the network protocol and holds incoming bytes until your program asks for them.

> [!question] Entry Prediction  
> A client sends "add 500 to account 7". Its `write()` returns success. A packet recorder shows the server's machine replying with a TCP ACK ("I got those bytes"). Then the server process crashes and restarts. Is the 500 in the account?
>
> A. Yes B. No C. These facts cannot tell you

> [!check]- Answer & Why  
> **C.** The ACK shows that the server's *kernel* received the bytes. It says nothing about whether the server *program* read them or logged them before it died.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a deposit that vanishes

The client has this bug. `write_all` is a loop that calls `write()` until every byte has been accepted.

```c
/* BUG: treats "the bytes were accepted" as "the server did it" */
if (write_all(fd, frame, len) == 0)
    printf("deposit recorded\n");
```

One run, reconstructed from both sides:

```text
12:00:00.000  client  write_all() returns 0, prints "deposit recorded"
12:00:00.001  server  kernel receives 32 bytes, sends TCP ACK
12:00:00.002  server  program is busy, has not called read()
12:00:00.040  server  program is OOM-killed (out of memory)
12:00:00.040  server  kernel discards the socket and its 32 unread bytes
12:00:03.000  server  restarts and replays its log: no deposit in it
```

Nothing in TCP malfunctioned. The client asked the wrong layer for proof.

#### A picture of the two custodians

Think of a registered letter. The carrier stamps it "delivered" when it drops into the mailbox. The house loses power before anyone opens it.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
> [!info]- Visual Pending (`ch08.it02.v1` — failed)
> *A delivery stamp proves arrival at the mailbox, not that anyone acted on the letter.*
> Run `loom weave visuals syseng_01_systems_performance_concurrency_and_distributed_backends` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch08.it02.v1 -->

The mapping: the **stamp** is TCP's receipt, the **mailbox** is the kernel's receive buffer, **opening and acting** is your program reading and processing, and a **signed reply** is your program's own answer.

The analogy breaks in one important place. A real letter stays in the mailbox through a power cut. The receive buffer lives in RAM: it disappears on power loss, and the kernel throws it away when the owning process dies.

#### Representational: the path and its kill points

```mermaid
sequenceDiagram
    participant C as Client program
    participant CK as Client kernel
    participant SK as Server kernel
    participant S as Server program
    participant D as Disk
    C->>CK: write() request
    Note over C,CK: write() returns, bytes only copied into send buffer
    Note over CK,SK: Kill point A - request not yet arrived
    CK->>SK: request bytes
    SK-->>CK: TCP ACK
    Note over SK: Kill point B - received, unread
    S->>SK: read()
    SK-->>S: request bytes
    Note over S: Kill point C - only in program memory
    S->>D: write() log record into page cache
    Note over S,D: Kill point D - written, not fsynced
    S->>D: fsync()
    D-->>S: durable
    Note over S: Kill point E - durable, no reply yet
    S->>SK: apply, then write() reply
    SK->>CK: reply bytes
    Note over SK,CK: Kill point F - reply lost in the network
    CK-->>C: read() returns reply
```

Two different messages travel back toward the client:

- A **transport acknowledgment** is TCP's ACK. The receiving kernel sends it on its own when bytes arrive. The original TCP specification (RFC 793) is explicit that it does not mean the data reached the user program. Ordinary socket calls don't even report it to you.
- An **application acknowledgment** is a reply that the server *program* chooses to send, after doing what it promises. It travels as ordinary data.

#### What the client sees at each kill point

The client can observe only three kinds of failure:

- **End of stream:** `read()` returns 0 because the server's kernel closed a dead process's socket.
- **Reset:** the connection is aborted and `read()` fails with `ECONNRESET`.
- **Timeout:** the client's own clock runs out.

| Kill point | Deposit present after recovery? | Typical sight, process dies | Typical sight, power fails |
| --- | --- | --- | --- |
| A: not arrived | No | Reset | Timeout |
| B: received, unread | No | Reset (Linux) | Timeout |
| C: in program memory | No | End of stream | Timeout |
| D: written, not fsynced | Process: **yes**. Power: **maybe** | End of stream | Timeout |
| E: durable, no reply | **Yes** | End of stream | Timeout |
| F: reply lost (no crash) | **Yes** | Timeout | Timeout |

Row D is the page cache at work. A record fully written there survives a process crash and gets replayed. A power failure may erase it, unless the kernel happened to flush it first.

Now compare rows **C and E**. The client sees exactly the same thing, but the truth is opposite. No client code can separate two histories that produce identical observations.

#### Abstract: the rule

An **ambiguous outcome** is a request whose observed results fit both "it took effect" and "it did not". Every request therefore ends in one of three states:

| Verdict | Evidence required |
| --- | --- |
| `DONE` | A complete success reply that the server sends only **after** the record is durable |
| `NOT_DONE` | Proof it cannot run: an explicit "rejected, never queued" reply, or the complete request never left your program |
| `UNKNOWN` | Everything else |

```c
typedef enum { DONE, NOT_DONE, UNKNOWN } outcome_t;

outcome_t deposit(int fd, const void *frame, size_t len) {
    if (write_all(fd, frame, len) != 0)
        return NOT_DONE;    /* the full frame never left this program */
    reply_t r;
    if (read_reply(fd, &r) != 0)   /* timeout, reset, EOF, short reply */
        return UNKNOWN;
    return r.status == REPLY_OK ? DONE : NOT_DONE;
}
```

This relies on a stated server contract. The server acts only on complete length-prefixed messages. It sends `REPLY_OK` only after `fsync`, and its only other status means "rejected, never queued". `read_reply` enforces the deadline, for example with the socket option `SO_RCVTIMEO`, which makes a blocked `read()` give up after a set time. After any result other than a complete reply, close the connection.

### First-Principles Mechanism & Misconceptions

**Why the gap exists.** The kernel and your program are separate custodians running on separate schedules. The kernel accepts and acknowledges bytes whether your program is ready, stalled or about to die. It cannot promise what your code will do, because it does not know.

#### Misconception 1: "TCP guarantees the receiver processes my message, even if it crashes"

> [!question] Predict  
> You freeze a server with the `SIGSTOP` signal, so it runs no instructions at all. A client then sends a request. Does the server's machine acknowledge the bytes?

> [!check]- Answer & Why  
> **Yes.** The kernel is not frozen. It completes the connection and ACKs the data while there is buffer room, even though the program has not even accepted the connection.

**Refute it yourself** on Linux (the server listens on a TCP port and the client sends one deposit):

```bash
./server & PID=$!; sleep 1
kill -STOP $PID      # freeze the server
./client &           # sends the request, then waits for a reply
sleep 1; ss -tn      # lists sockets; server side shows unread bytes in Recv-Q
kill -KILL $PID      # the unread bytes die with the process
```

The client's send succeeded and the bytes were acknowledged, yet they were never processed. Its waiting `read()` then gets a reset.

**Repair:** TCP delivers an ordered byte stream between kernels while the connection lives. *Processing* is a promise only your application protocol can make.

Do not treat a reset as proof of "not done". A server can finish your deposit, lose power, reboot, and answer your next packet with a reset.

#### Misconception 2: "A timeout means the request did not happen"

> [!question] Predict  
> The client's deadline is 200 ms. The server reads the request at 5 ms, but a slow disk makes `fsync` return at 250 ms. What does the client record, and what is in the ledger?

> [!check]- Answer & Why  
> The client gives up at 200 ms and must record `UNKNOWN`. At 250 ms the deposit becomes durable and is applied. Recording "failed" would be false.

**Refute:** a timeout is an event on the *client's* clock. Nothing on the server changes when it fires. The request may have:

1. already happened, with the reply lost or late,
2. never arrived, and never will,
3. **not happened yet**, and happen later.

Closing the socket does not reliably fix case 3. By default, the client's kernel keeps trying to deliver bytes already accepted, and bytes already at the server cannot be recalled.

**Repair:** read a timeout as "I stopped waiting", nothing more.

This also limits "ask the server afterwards". A "not found" answer may be premature if the original request is still on its way. A balance alone also does not tell you which deposits it includes.

### Contrasting Cases

| Case | What the client has | Verdict | Why |
| --- | --- | --- | --- |
| Example 1 | Success reply, sent after `fsync` | `DONE` | The server program vouches for durability |
| Example 2 | "Rejected, queue full" from fail-fast rejection | `NOT_DONE` | The server promises it was never queued |
| Example 3 | `connect()` refused, nothing sent | `NOT_DONE` | No request existed on the server |
| Example 4 | Full request sent, then reset | `UNKNOWN` | A reset does not say how far processing got |
| **Non-example** | `write()` returned the full length | Not an acknowledgment | Bytes reached only the local send buffer |
| **Non-example** | Reply "received", sent right after `read()` | Application acknowledgment of **receipt only** | It promises nothing about durability |

The last row matters: an application acknowledgment means exactly what the server did before sending it, and no more.

#### Worked example: find the lying reply

```c
read_frame(conn, &req);         /* 1 */
append_record(log_fd, &req);    /* 2: write() only */
reply_ok(conn);                 /* 3 */
if (fsync(log_fd) != 0) abort();/* 4 */
apply(&ledger, &req);           /* 5 */
```

**Step 1: name the promise.** `REPLY_OK` claims "your deposit will survive". *Why start here:* a bug is a gap between a promise and the facts.

**Step 2: find when the promise becomes true.** Only when line 4 returns. *Why:* line 2 puts the record in volatile page cache.

**Step 3: inspect the gap between lines 3 and 4.** The client may hold "ok" while the record is not on disk. *Why this gap:* the promise has been made but is not yet true.

**Step 4: pick the failure.** A process crash keeps the page cache, so the deposit survives. Power loss may erase it: an **acknowledged but lost write**. This is the ch07.it01 missing-`fsync` failure, now with a client who was told it was safe.

**Step 5: repair.** Order the lines 1, 2, 4, 5, 3: read, append, `fsync`, apply, reply. A crash before the reply now produces `UNKNOWN`, which is honest. It never produces a false `DONE`.

#### Faded example: your turn

A server reads a request, pushes it into a **bounded queue**, and replies "ok". A worker later pops it, appends it, calls `fsync` and applies it.

**Step 1 (done for you):** "ok" proves only that the job sat in server memory.

> [!question] Step 2  
> The process is killed right after the reply, before the worker pops the job. What does the client believe, and what does recovery find?

> [!check]- Answer & Why  
> The client believes the deposit succeeded. Recovery finds no record, because the job existed only in memory. A queue moves work between threads but makes nothing durable.

> [!question] Step 3  
> Move the reply so it tells the truth without requiring one `fsync` per request. What should happen when the queue is full?

> [!check]- Answer & Why  
> Keep each request's reply pending until a **batched `fsync`** covering its record returns, then release all those commit waiters. Batching shares the disk cost while keeping "acknowledge after durable". When the queue is full, do not enqueue: reply "rejected" at once. That is a truthful `NOT_DONE` and also applies backpressure.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> What does each prove: (a) `write()` returned, (b) a TCP ACK arrived, (c) your server's success reply arrived?

> [!check]- Answer & Why  
> (a) Your kernel accepted the bytes into its send buffer. (b) The peer's kernel received them. (c) The server program reached its reply statement. It proves durability only if the code replies after `fsync`.

> [!question] 2. Discrimination  
> Classify each as `DONE`, `NOT_DONE` or `UNKNOWN`, assuming the server contract above:  
> (a) `write_all` failed partway through the frame.  
> (b) `write_all` succeeded, then `read()` returned 0.  
> (c) A complete "rejected" reply arrived.  
> (d) A packet recorder shows the server's ACK, then 500 ms of silence.

> [!check]- Answer & Why  
> (a) `NOT_DONE`: the server never gets a complete frame, so it cannot act. (b) `UNKNOWN`: kill points C and E both look like this. (c) `NOT_DONE`: explicit promise. (d) `UNKNOWN`: the ACK establishes arrival only.

> [!question] 3. Novel transfer  
> A log-shipping agent sends a file to a collector over TCP and deletes the local file when `write_all` succeeds. Name the failure, then fix it. What should the agent do if its deadline passes?

> [!check]- Answer & Why  
> The collector can die with the data unread or not yet durable, so the only remaining copy is lost. The collector should reply after `fsync`, and the agent should delete only after reading that reply. On timeout the outcome is `UNKNOWN`, so keep the file. Resending it may store the lines twice, which is a real cost that this fix does not solve.

> [!question] 4. Spiral link (ch07.it01 and ch05.it07)  
> (a) A server replies after `write()` without `fsync`. A test runs `kill -9` thousands of times and loses nothing. Is the reply trustworthy?  
> (b) A client sends "add 500" with a 200 ms deadline and 3 retries. The server is slow but alive and eventually processes every message it receives. How much can the balance rise?

> [!check]- Answer & Why  
> (a) **No.** `kill -9` leaves the kernel and its page cache intact. The test never simulates power loss or discarded unsynced writes.  
> (b) Up to **2000**, from the original plus 3 retries. Ch05 showed that retries amplify load. Here they can also corrupt the result. Backoff and a retry budget limit the number of attempts but do not make a repeated addition safe. The next unit takes up safe retrying.

### Retention Anchors

**Primitives**

- **Transport acknowledgment:** the receiving kernel has the bytes.
- **Application acknowledgment:** the program's reply, worth exactly what the code did before sending it.
- **Ambiguous outcome:** the evidence fits both "happened" and "did not".

**Causal edges**

- Kernel acknowledges independently of the program → an ACK can precede a lost request.
- Crash before or after durability can look identical → missing reply means `UNKNOWN`.
- Reply before `fsync` → power loss can turn "ok" into a lost write.
- Retrying an `UNKNOWN` addition → it may apply twice.

**Refuted**

- ~~TCP guarantees processing despite a receiver crash.~~ It acknowledges receipt by the kernel.
- ~~A timeout means it did not happen.~~ It may have happened, may never happen, or may happen later.
