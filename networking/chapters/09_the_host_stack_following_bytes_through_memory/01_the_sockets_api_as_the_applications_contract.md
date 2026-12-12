## The sockets API as the application's contract

### Advance Organizer

**Goal.** By the end you can write a TCP echo server and client from a blank file. For each call you can say what changed in the kernel. You can also predict what the application sees when the peer sends two messages back to back or closes early.

**Quick refreshers.**

- A *system call* (ch00.it06) is how a program in user mode asks the kernel to do something it cannot do itself. A *file descriptor* is the small integer the kernel hands back as a handle.
- The *three-way handshake* (ch08.it02) is SYN, SYN-ACK, ACK. It sets up a connection and the starting sequence numbers.
- *FIN* is the graceful "I'm done sending" and *RST* is the abort (ch08.it04).
- TCP is a *byte stream* with no message boundaries, unlike UDP datagrams (ch07.it02).

**When this applies.** Any program that talks over TCP uses these calls, directly or through a library. When a networked program misbehaves, this is the layer where you read the error and decide whether the fault is yours or the network's.

**Three ideas introduced here**

1. The *socket lifecycle calls*: `socket`, `bind`, `listen`, `accept`, `connect`, `close`.
2. `send`/`recv` semantics: they may move only part of your data, and a call can block or return immediately.
3. *Return values and `errno`* as the diagnostic interface.

**Language note.** I use Python because it is short enough to read at audit level. Python's `socket` module is a thin wrapper over the C calls of the same names. Where Python and C differ, I say so.

> [!question] Entry Prediction  
> A client runs `sendall(b"hello\n")` and then `sendall(b"world\n")`, one right after the other. The server calls `conn.recv(4096)` once. Both calls to `sendall` return normally.
>
> 1. Which values could that single `recv` return?
> 2. Does the return of `sendall` prove the server's program has read "hello"?

> [!check]- Answer & Why
>
> 1. Several values are legal: `b"hello\n"`, `b"hello\nworld\n"`, or even `b"hel"`. TCP delivers a *stream of bytes*, and `recv` hands over whatever bytes have arrived, up to your limit. When two sends happen close together, you often see them glued into one chunk, but the contract never promises that. It also never promises one `recv` per `send`.
> 2. No. `sendall` returning means the local kernel accepted the bytes for delivery. It says nothing about the peer's kernel, let alone the peer's program. Both misconceptions come from imagining that `send` and `recv` are two ends of one message pipe. They are not. Each call talks to its own host's kernel.

### Conceptual Why + Worked Example

**Why a "contract"?** The sockets API is the boundary between your process (private memory, user mode) and the kernel's TCP machinery. Interface vs. implementation applies here. You are promised some things and explicitly not promised others.

| Promised | Not promised |
| --- | --- |
| Bytes arrive in order, without duplicates or corruption, or you get an error | Message boundaries |
| `connect` succeeds only after a handshake completed | That the peer's *program* is serving you |
| A failure is reported through a return value or error | That one call moves all the bytes you asked for |
| `recv` reporting "closed" means the peer finished sending | That a `send` success means the peer received anything |

**A phone-line analogy (concrete first).** `socket()` buys a phone. `bind()` gives it a number. `listen()` switches the ringer on. `accept()` picks up one ringing call and gives you a *separate handset for that caller*, so the main phone keeps ringing for others. `connect()` dials. `close()` hangs up. The analogy breaks in one place: a phone call carries sound with no packaging, while TCP carries bytes with no "sentences" in them.

**The lifecycle (representational).**

```mermaid
sequenceDiagram
    participant S as Server process
    participant K as Kernel (both hosts)
    participant C as Client process
    S->>K: socket() returns fd 3
    S->>K: bind(127.0.0.1, 9000)
    S->>K: listen(5)
    Note over S,K: fd 3 is now a LISTEN socket
    S->>K: accept() blocks
    C->>K: socket() returns fd 3
    C->>K: connect(127.0.0.1, 9000) blocks
    K-->>K: SYN, SYN-ACK, ACK
    K-->>C: connect() returns 0
    K-->>S: accept() returns new fd 4
    C->>K: send(hello)
    K-->>S: recv() returns hello
    S->>K: send(hello)
    K-->>C: recv() returns hello
    C->>K: close()
    K-->>S: recv() returns empty (FIN seen)
    S->>K: close() on fd 4
```

**Worked example, step by step.** Save this as `echo_server.py`:

```python
import socket

srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)          # (1)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)         # (2)
srv.bind(("127.0.0.1", 9000))                                     # (3)
srv.listen(5)                                                     # (4)

while True:
    conn, peer = srv.accept()                                     # (5)
    while True:
        data = conn.recv(4096)                                    # (6)
        if data == b"":                                           # (7)
            break
        conn.sendall(data)                                        # (8)
    conn.close()                                                  # (9)
```

| Step | Call | What changes in the kernel | Why it is needed |
| --- | --- | --- | --- |
| 1 | `socket` | A new socket object exists, and you hold a file descriptor for it. It has no address and no connection. | You need a handle before anything else. |
| 2 | `setsockopt` | A flag is set so `bind` can reuse a port still in TIME_WAIT from an earlier run. | Without it, restarting the server can fail with `EADDRINUSE` (ch08.it04). |
| 3 | `bind` | The socket is tied to local IP `127.0.0.1` and port 9000, one of the $2^{16}$ ports. | Clients need a well-known place to connect to. |
| 4 | `listen` | The socket becomes *passive*. The kernel will now complete handshakes on its own, holding up to about 5 finished ones waiting. | The handshake must work even while your code is busy elsewhere. |
| 5 | `accept` | The process sleeps until a handshake finishes. It returns a **new** descriptor, `conn`, for that one connection. The listening socket is unchanged. | One listener serves many connections, so each needs its own handle. |
| 6 | `recv(4096)` | The process sleeps until bytes arrive. It returns at most 4096 of them. | 4096 is a cap, not a promise. |
| 7 | empty result | The peer's FIN was seen. No more bytes will ever come. | This is how a stream ends cleanly. |
| 8 | `sendall` | The kernel takes all the bytes, calling `send` repeatedly if needed. | A single `send` may take only part (next section). |
| 9 | `close` | Your handle is released, and the kernel starts the FIN exchange. | It returns at once and does not wait for the peer. |

The client, `echo_client.py`:

```python
import socket

c = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
c.connect(("127.0.0.1", 9000))      # blocks until the handshake completes
c.sendall(b"hello\n")
c.sendall(b"world\n")
print(c.recv(4096))                 # might be one chunk or several
c.close()
```

Run the server in one terminal and the client in another. Most often you will see `b'hello\nworld\n'` in one chunk, but the contract allows any split. Seeing it glued together on your machine is an observation, not a guarantee.

### How `send` and `recv` really behave

**`send` returns a count, and the count can be smaller than you asked for.** If you offer 10,000 bytes and `send` returns 6,000, the kernel accepted only 6,000. You must offer the remaining 4,000 again. The reason a kernel accepts less is internal machinery that the next unit (ch09.it02) opens up. For now, treat it as part of the contract. `sendall` is just this loop written once: *call `send`, advance by the returned count, repeat until done*.

**`recv` returns between 1 and your limit, or a signal.** Three outcomes matter:

- A non-empty byte string means that many bytes arrived. This is not necessarily one message (ch08.it01: the segments TCP uses on the wire are invisible to you).
- An empty byte string (C: return value 0) means an orderly close. The peer sent FIN.
- An error means something went wrong. Python raises an exception, and C returns $-1$ and sets `errno`.

**Blocking vs. non-blocking.** By default calls are *blocking*: when the event you wait for has not happened, the kernel puts your process to sleep until it does (or until a timeout, which is an event, fires). A *non-blocking* socket (`c.setblocking(False)`) never sleeps your process. If nothing is ready, the call returns immediately with a "not ready, try again" error. Python shows it as `BlockingIOError`, and C shows it as a specific `errno` value. That is a normal outcome and not a failure. Servers that handle many connections use this mode so one slow peer cannot freeze everything.

**Why this matters for the echo server.** Any code that treats one `recv` as one message works on a quiet test and breaks under load. The fix is framing (ch00.it05): a delimiter such as LF, a length prefix, or a fixed size. You carry leftover bytes between calls.

### Faded Example

The helper below reads one newline-terminated line from a socket. Two pieces are missing.

```python
def recv_line(sock, pending):
    """pending holds bytes already received but not yet consumed."""
    while b"\n" not in pending:
        chunk = sock.recv(4096)
        if chunk == b"":
            if pending == b"":
                return None, pending           # (B) ???
            raise ConnectionError("closed mid-line")
        pending = pending + ____               # (A)
    line, _, rest = pending.partition(b"\n")
    return line + b"\n", rest
```

> [!question] Fill the gaps
>
> 1. What goes in blank (A)?
> 2. Blank (B) is the `return None` branch for an empty `pending`. What does it mean, and why is it handled differently from the `raise` below it?
> 3. The server's client sends `b"a\nb"` and then, a moment later, `b"\nc\n"`. List the lines `recv_line` yields.

> [!check]- Answer & Why
>
> 1. `chunk`. Each `recv` may bring part of a line or several lines, so you append what arrived and test again for the delimiter. Dropping the leftover bytes (`rest`) between calls would lose data.
> 2. Empty `pending` plus an empty `recv` means the peer closed *between* messages, which is a clean end. A close with half a line already in `pending` means the message was cut off, which is an error the caller must know about. Telling these apart is why `recv`'s empty result is not just "no data."
> 3. First `recv` gives `b"a\nb"`. The loop finds `\n`, yields `b"a\n"` and keeps `b"b"` as `rest`. The next call has no `\n` in `b"b"`, so it receives `b"\nc\n"`. It yields `b"b\n"` and then, with `rest = b"c\n"`, yields `b"c\n"` without touching the network. The lines come out as `a`, `b`, `c` however the bytes were split on the wire.

### Boundary Conditions & Failure Modes

When a call fails, read the error first, then decide which layer to blame. In C, read `errno` immediately, because the next failing call overwrites it.

| What your program sees | Name (`errno`) | What it implies |
| --- | --- | --- |
| `connect` fails at once | `ECONNREFUSED` | The host answered the SYN with RST. The machine is up and no program is listening on that port. |
| `connect` fails after a long wait | `ETIMEDOUT` | Nothing answered. Suspect a dead host, a missing route, or a filter that silently drops (ch08.it02). |
| `recv` or `send` fails mid-connection | `ECONNRESET` | An RST arrived. The peer aborted, or it closed with unread data pending. |
| `send` fails | `EPIPE` (broken pipe) | You wrote after the connection was known to be closed. In C the process also gets a SIGPIPE signal that kills it by default. Python ignores SIGPIPE and raises `BrokenPipeError`. |
| `bind` fails | `EADDRINUSE` | Another socket holds the port, or an old one is in TIME_WAIT. |
| `recv` returns empty | not an error | The peer's FIN was seen. |

**Traps worth remembering**

- **The peer closes early.** If the peer closes after you have sent data, your *first* `send` after the close usually still succeeds, because the kernel just accepted the bytes. The peer's kernel then answers with RST, and only your *next* call fails. A `send` that returned fine proves nothing about the peer.
- **`connect` succeeding does not mean someone is serving you.** If the server has called `listen` but is stuck busy and never reaches `accept`, the kernel still completes handshakes for a while. Clients connect fine and then get no response.
- **The one-client-at-a-time server.** The echo server above stays inside the inner loop with client 1, so client 2 connects but is not served until client 1 leaves.
- **Datagrams differ.** With UDP, one `recvfrom` yields exactly one datagram. TCP gives you no such unit.
- **Where bytes wait.** I have not said where in memory delivered-but-unread bytes sit. The next unit (ch09.it02) opens that up.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A server runs this loop on an accepted connection:
>
> 
>
```python
while True:
    data = conn.recv(5)
    if data == b"":
        break
    print(data)
```
>
> The client does `sendall(b"abcdefgh")` and then `close()`.
>
> 1. Give two different sequences of values the server could print.
> 2. State what must be true of *every* legal sequence.
> 3. The client's process is killed with no chance to call `close`. What does the server's next `recv` return?

> [!check]- Answer & Why
>
> 1. For example `b"abcde"`, `b"fgh"`, then the loop ends. Another is `b"abc"`, `b"de"`, `b"fgh"`, then the loop ends.
> 2. Every printed chunk has length 1 to 5 (the cap is 5, and an empty result ends the loop). Joined in order, the chunks equal exactly `abcdefgh`. The final `recv` returns empty only after all bytes were delivered, because FIN comes after the data in the stream. The chunk sizes are not guaranteed, but the order and content are.
> 3. When a process dies, the kernel closes its descriptors for it, so FIN is sent just as with `close`. The server sees an empty `recv`, the same as a polite close. If the whole host dies silently with no FIN or RST sent, the server's `recv` just blocks, and only a timeout (timeouts are events) or later traffic reveals the problem.

> [!question] Transfer  
> A chat server sends each message to clients as `name: text\n`. Users report that two messages sometimes appear on one line, and that a long message sometimes shows up as two half-lines. The client does one `recv(4096)` per message and prints the result. Diagnose the cause and give the fix.

> [!check]- Answer & Why  
> The client treats one `recv` as one message, which the contract never promises. Two messages arriving close together can be returned in one chunk, and a message split during delivery produces two chunks. The cause is a missing framing step in the client. The server is behaving correctly. The fix is to keep a `pending` string and split on the agreed delimiter, as `recv_line` does, printing only complete lines. If message text can itself contain a newline, you need escaping or a length prefix, as with any delimiter (ch00.it05).

### Retention Anchors

**Decision triggers**

- You are about to treat one `recv` as one message: add framing and a leftover-bytes variable.
- You are about to trust `send` returning: remember it means "kernel took it." Use `sendall` or loop on the count, and design an application-level acknowledgment if you need proof of receipt.
- A call fails: name the call, read the error, and map it to a cause (refused, timed out, reset, broken pipe) before touching any network tool.

**Invariants**

- Each side's calls talk only to *its own* kernel.
- `accept` returns a new descriptor for each connection, and the listening socket stays.
- An empty `recv` means the peer finished sending and no more data will arrive. Data before it is never lost on a clean close.
- TCP promises order and integrity of the byte stream, never boundaries or timing.

**Common error traps**

- Assuming a successful `send` means the peer read the data.
- Assuming `recv(4096)` returns 4096 bytes, or one whole message.
- Treating "not ready, try again" on a non-blocking socket as a failure.
- Reading `errno` after another call has already overwritten it.
