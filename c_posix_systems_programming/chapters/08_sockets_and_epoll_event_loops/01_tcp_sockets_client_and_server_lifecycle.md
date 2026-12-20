## TCP Sockets: Client and Server Lifecycle

### Advance Organizer

**Goal.** Write, from a blank file, a server that waits for a program on the same machine to connect and sends its bytes back, and a client that connects to it. Both must check every error and close every descriptor.

**Quick refreshers.**

- From `ch07.it01`: `read` on a pipe returns `0` (EOF) once every write end is closed.
- From `ch06.it02`: `read` and `write` can move fewer bytes than you asked for, and can fail with `EINTR`, so you loop.

**Four new ideas.**

1. A socket is a file descriptor.
2. The server lifecycle is `socket` → `bind` → `listen` → `accept`.
3. A client needs only `socket` → `connect`.
4. Numbers sent over a network travel in network byte order (`htons`/`htonl`).

**Vocabulary to pre-train.**

| Term | Meaning here |
| --- | --- |
| **IP address** | A 32-bit number naming a machine's network interface, written as four decimal bytes, e.g. `127.0.0.1`. |
| **Loopback** | `127.0.0.1` always means "this machine"; packets never leave it. |
| **Port** | A 16-bit number (0–65535) choosing which program on that machine gets the connection. |
| **TCP** | A protocol that gives two programs a reliable two-way connection. |
| **Server / client** | The server waits for connections. The client starts one. |

**Applies when:** two separate processes, possibly on different machines, need a two-way channel. A pipe cannot do that, because a pipe only links related processes on one machine and carries data in one direction.

> [!question] Entry Prediction  
> A server runs with only descriptors 0, 1, 2 open. It calls `lfd = socket(...)`, then `bind`, `listen`, and `cfd = accept(lfd, NULL, NULL)`, which returns after a client connects.  
> (a) What numbers will `lfd` and `cfd` have? Are they the same descriptor?  
> (b) On x86-64, a buggy server writes `addr.sin_port = 5000;` with no conversion. Which port does it really listen on?

> [!check]- Answer & Why  
> **(a)** `lfd` is 3 and `cfd` is 4. They are different descriptors. The kernel gives every new descriptor the lowest unused number (`ch06.it01`). `accept` creates a *new* socket for the new connection and leaves the listening socket alone, so it can keep taking more connections.  
> **(b)** Port **34835** (`0x8813`). The CPU is little-endian (`ch00`), so 5000 = `0x1388` is stored as bytes `88 13`. The network reads the high byte first, so it decodes `0x8813`. The compiler says nothing, because both numbers are plain 16-bit integers.

### Conceptual Why + Worked Example

#### Why a socket is "just" a descriptor

`socket()` returns an integer that lives in the same descriptor table as the files and pipe ends you have used. So `read`, `write`, and `close` work on it unchanged. Two differences from a pipe matter:

|  | `pipe()` | `socket()` |
| --- | --- | --- |
| Descriptors returned | two (read end, write end) | one |
| Direction | one way per descriptor | **both ways** on one descriptor |
| Who can be at the other end | a related process on this machine | any process that knows the address |

#### The server lifecycle, as a receptionist

Think of the **listening socket** as a reception desk. It never carries conversation. It only announces "someone is here". Each visitor is then handed to a **private line**, the connected socket.

| Call | What it does |
| --- | --- |
| `socket(AF_INET, SOCK_STREAM, 0)` | Creates an unattached endpoint. `AF_INET` means IPv4 addresses, `SOCK_STREAM` means TCP. |
| `bind(fd, addr, len)` | Attaches an IP address and port to it. This is the "desk number" visitors look for. |
| `listen(fd, backlog)` | Marks it passive. The kernel now accepts arriving connections and queues up to about `backlog` of them. |
| `accept(fd, ...)` | Sleeps until a connection is waiting, then returns a **new** descriptor for it. |

This is the structure in the diagram.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 292" width="100%" role="img" aria-labelledby="sockt1">  
<title id="sockt1">Listening socket versus connected socket (svg_diagram)</title>  
<rect width="640" height="292" fill="`#ffffff`" />  
<rect x="15" y="40" width="200" height="200" rx="8" fill="`#f4f6f8`" stroke="#333" />  
<text x="115" y="62" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#111">Client process</text>  
<rect x="35" y="125" width="160" height="56" rx="6" fill="`#dbeafe`" stroke="`#1d4ed8`" />  
<text x="115" y="148" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#111">fd 3</text>  
<text x="115" y="166" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#111">CONNECTED socket</text>  
<rect x="325" y="40" width="300" height="230" rx="8" fill="`#f4f6f8`" stroke="#333" />  
<text x="475" y="62" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#111">Server process (port 5000)</text>  
<rect x="345" y="78" width="260" height="56" rx="6" fill="`#fde68a`" stroke="`#b45309`" />  
<text x="475" y="101" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#111">fd 3</text>  
<text x="475" y="119" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#111">LISTENING socket</text>  
<rect x="345" y="192" width="260" height="56" rx="6" fill="`#dbeafe`" stroke="`#1d4ed8`" />  
<text x="475" y="215" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#111">fd 4</text>  
<text x="475" y="233" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#111">CONNECTED socket (from accept)</text>  
<line x1="195" y1="140" x2="343" y2="108" stroke="#333" stroke-width="1.5" stroke-dasharray="5,4" marker-end="url(#sockarr)" />  
<text x="215" y="108" font-family="sans-serif" font-size="12" fill="#111">1. connect()</text>  
<line x1="475" y1="134" x2="475" y2="190" stroke="#333" stroke-width="1.5" marker-end="url(#sockarr)" />  
<text x="485" y="168" font-family="sans-serif" font-size="12" fill="#111">2. accept()</text>  
<line x1="195" y1="168" x2="343" y2="215" stroke="#333" stroke-width="1.5" marker-end="url(#sockarr)" />  
<text x="222" y="232" font-family="sans-serif" font-size="12" fill="#111">3. read/write</text>  
<text x="15" y="284" font-family="sans-serif" font-size="12" fill="#111">Two descriptors in one server: fd 3 only announces arrivals; fd 4 carries this client's bytes.</text>  
</svg>

#### Worked example: the programs

Both programs share two small helpers. `write_all` is your `ch06.it02` retry loop. `parse_port` rejects anything that is not 1–65535.

```c
/* net_common.h */
#ifndef NET_COMMON_H
#define NET_COMMON_H
#include <errno.h>
#include <stdlib.h>
#include <unistd.h>

/* Write exactly n bytes, retrying short writes and EINTR. 0 = ok, -1 = error. */
static int write_all(int fd, const char *buf, size_t n) {
    size_t off = 0;
    while (off < n) {
        ssize_t w = write(fd, buf + off, n - off);
        if (w < 0) {
            if (errno == EINTR) continue;
            return -1;
        }
        off += (size_t)w;
    }
    return 0;
}

/* Returns 1..65535, or -1 if the text is not a valid port. */
static int parse_port(const char *s) {
    char *end = NULL;
    errno = 0;
    long v = strtol(s, &end, 10);
    if (errno != 0 || end == s || *end != '\0' || v < 1 || v > 65535) return -1;
    return (int)v;
}
#endif
```

The server below handles one connection completely, then loops back to `accept` for the next.

```c
/* echo_server.c — usage: echo_server PORT */
#include <arpa/inet.h>
#include <errno.h>
#include <netinet/in.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>
#include "net_common.h"

static void echo_loop(int cfd) {
    char buf[1024];
    for (;;) {
        ssize_t n = read(cfd, buf, sizeof buf);
        if (n < 0) {
            if (errno == EINTR) continue;
            perror("read");
            return;
        }
        if (n == 0) return;                       /* peer closed: EOF */
        if (write_all(cfd, buf, (size_t)n) < 0) {
            perror("write");
            return;
        }
    }
}

int main(int argc, char **argv) {
    int lfd = -1;
    struct sockaddr_in addr;

    if (argc != 2) {
        fprintf(stderr, "usage: %s PORT\n", argv[0]);
        return 2;
    }
    int port = parse_port(argv[1]);
    if (port < 0) {
        fprintf(stderr, "invalid port: %s\n", argv[1]);
        return 2;
    }

    lfd = socket(AF_INET, SOCK_STREAM, 0);                         /* (1) */
    if (lfd < 0) { perror("socket"); goto out; }

    memset(&addr, 0, sizeof addr);                                 /* zero the padding */
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);                 /* 127.0.0.1, wire order */
    addr.sin_port = htons((uint16_t)port);                         /* port, wire order */
    if (bind(lfd, (struct sockaddr *)&addr, sizeof addr) < 0) {    /* (2) */
        perror("bind");
        goto out;
    }
    if (listen(lfd, 8) < 0) { perror("listen"); goto out; }        /* (3) */
    printf("listening fd=%d on 127.0.0.1:%d\n", lfd, port);
    fflush(stdout);

    for (;;) {
        int cfd = accept(lfd, NULL, NULL);                         /* (4) */
        if (cfd < 0) {
            if (errno == EINTR) continue;
            perror("accept");
            goto out;
        }
        printf("accepted fd=%d\n", cfd);
        fflush(stdout);
        echo_loop(cfd);
        close(cfd);                                                /* (5) */
    }

out:                                  /* the loop only exits on an error */
    if (lfd >= 0) close(lfd);
    return 1;
}
```

Why the less obvious lines are there:

- **`(struct sockaddr *)&addr`.** `bind` accepts several address layouts (IPv4, IPv6, …) through one generic pointer type. The `sin_family` field and the explicit length tell the kernel which layout it received.
- **`memset(&addr, 0, ...)`.** `sockaddr_in` has unused padding bytes. Passing uninitialized bytes to a system call is an uninitialized read (`ch03`).
- **`htonl` / `htons`.** Both are explained in the next section.

The client is shorter, because it never binds, listens, or accepts. The OS picks a free local port for it automatically.

```c
/* echo_client.c — usage: echo_client PORT MESSAGE */
#include <arpa/inet.h>
#include <errno.h>
#include <netinet/in.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>
#include "net_common.h"

int main(int argc, char **argv) {
    int fd = -1;
    struct sockaddr_in srv;
    char buf[256];
    size_t got = 0;

    if (argc != 3) {
        fprintf(stderr, "usage: %s PORT MESSAGE\n", argv[0]);
        return 2;
    }
    int port = parse_port(argv[1]);
    if (port < 0) {
        fprintf(stderr, "invalid port: %s\n", argv[1]);
        return 2;
    }
    const char *msg = argv[2];
    size_t len = strlen(msg);

    fd = socket(AF_INET, SOCK_STREAM, 0);
    if (fd < 0) { perror("socket"); return 1; }

    memset(&srv, 0, sizeof srv);
    srv.sin_family = AF_INET;
    srv.sin_port = htons((uint16_t)port);
    if (inet_pton(AF_INET, "127.0.0.1", &srv.sin_addr) != 1) {     /* text -> wire-order bytes */
        fprintf(stderr, "bad address\n");
        goto fail;
    }
    if (connect(fd, (struct sockaddr *)&srv, sizeof srv) < 0) {
        perror("connect");
        goto fail;
    }
    if (write_all(fd, msg, len) < 0) { perror("write"); goto fail; }

    while (got < len) {               /* read can return fewer bytes than asked */
        size_t want = len - got;
        if (want > sizeof buf) want = sizeof buf;
        ssize_t n = read(fd, buf, want);
        if (n < 0) {
            if (errno == EINTR) continue;
            perror("read");
            goto fail;
        }
        if (n == 0) { fprintf(stderr, "server closed early\n"); goto fail; }
        fwrite(buf, 1, (size_t)n, stdout);
        got += (size_t)n;
    }
    putchar('\n');
    close(fd);
    return 0;

fail:
    close(fd);
    return 1;
}
```

#### Worked trace: one client, descriptor by descriptor

Assume the server starts with only descriptors 0, 1, 2 open and runs `./echo_server 5000`.

| # | Who | Call | Result | Server's descriptor table afterward |
| --- | --- | --- | --- | --- |
| 1 | Server | `socket(...)` | returns **3** | `3`: unattached socket |
| 2 | Server | `bind(3, 127.0.0.1:5000)` | 0 | `3`: bound to port 5000 |
| 3 | Server | `listen(3, 8)` | 0 | `3`: **LISTENING** |
| 4 | Server | `accept(3, ...)` | sleeps, no one has arrived | `3`: LISTENING |
| 5 | Client | `socket(...)` | returns 3 (its *own* table) | n/a |
| 6 | Client | `connect(3, 127.0.0.1:5000)` | kernel sets up the connection and queues it on the server's fd 3 | `3`: LISTENING, 1 queued |
| 7 | Server | `accept` wakes | returns **4** | `3`: LISTENING, `4`: **CONNECTED** |
| 8 | Client | `write(3, "hello", 5)` | 5 |  |
| 9 | Server | `read(4)` → 5, then `write(4, "hello", 5)` | 5 |  |
| 10 | Client | `read(3)` → 5, prints, `close(3)` |  |  |
| 11 | Server | `read(4)` → **0** (EOF), `close(4)` |  | `3`: LISTENING |
| 12 | Server | `accept(3, ...)` | sleeps again | `3`: LISTENING |

**Run it:**

```bash
gcc -Wall -Wextra -g -fsanitize=address,undefined -o echo_server echo_server.c
gcc -Wall -Wextra -g -fsanitize=address,undefined -o echo_client echo_client.c
./echo_server 5000            # terminal 1
./echo_client 5000 hello      # terminal 2, run it twice
```

Terminal 1 should print `listening fd=3 on 127.0.0.1:5000`, then `accepted fd=4` once per client run. The second run gets 4 again because `close(4)` freed the lowest number. If your numbers differ (a sanitizer or your shell may hold an extra descriptor), the pattern still holds: the accepted number differs from the listening number, and it repeats.

> [!warning] Misconception 1: "`accept` hands back the listening socket"  
> The trace and the program output both contradict this. Steps 7 and 11 show descriptor 3 staying LISTENING while descriptor 4 comes and goes. If `accept` returned 3, step 12 would have nothing left to listen with.

#### Byte order: why `htons` exists

A 16-bit port is two bytes, and the network fixes which comes first: the **high byte first**, called *network byte order* (big-endian). Your x86-64 CPU stores the low byte first (`ch00.it02`). With $5000 = 19 \cdot 256 + 136$, the two orders disagree:

|  | byte at lower address | byte at higher address | Read as a number |
| --- | --- | --- | --- |
| Little-endian `uint16_t` holding 5000 | `88` | `13` | 5000 (on this CPU) |
| What the wire needs | `13` | `88` | 5000 (to the network) |
| `htons(5000)` stored on this CPU | `13` | `88` | $136 \cdot 256 + 19 = 34835$ as a host number |

So `htons` ("host to network short") rearranges the *number* so that its bytes sit in memory in wire order. `htonl` does the same for 32-bit values such as IP addresses. On a big-endian machine they do nothing, so the same source is correct everywhere. `ntohs` and `ntohl` convert back.

> [!warning] Misconception 2: "host order is fine for ports"  
> It only works if your CPU already happens to use network order. On x86-64 it silently binds port 34835 instead of 5000, and your client connects to nothing. To see this, replace `htons((uint16_t)port)` with `(uint16_t)port` in the server, then run `ss -ltn` and look for 34835.

### Faded Example

Same pattern, new job: a greeter that sends `hello\n` to each client and closes. The error handling is given. You supply the steps marked A–F.

```c
static int serve_hello(int port) {
    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    if (lfd < 0) { perror("socket"); return -1; }

    struct sockaddr_in addr;
    memset(&addr, 0, sizeof addr);
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = /* (A) loopback address, wire order */;
    addr.sin_port        = /* (B) the port, wire order */;

    if ( /* (C) bind lfd to addr */ < 0) { perror("bind");   close(lfd); return -1; }
    if ( /* (D) start listening, backlog 8 */ < 0) { perror("listen"); close(lfd); return -1; }

    for (;;) {
        int cfd = /* (E) wait for a connection */;
        if (cfd < 0) {
            if (errno == EINTR) continue;
            perror("accept");
            close(lfd);
            return -1;
        }
        if (write_all(cfd, "hello\n", 6) < 0) perror("write");
        /* (F) release this connection */
    }
}
```

> [!question] Fill A–F  
> Write the six missing pieces. Then say which descriptor the `write_all` call must use, and which one (F) must close.

> [!check]- Answer & Why
>
> - **(A)** `htonl(INADDR_LOOPBACK)`. The constant is a host-order number and the field expects wire order.
> - **(B)** `htons((uint16_t)port)`. It is a 16-bit field, so it takes `htons`, not `htonl`.
> - **(C)** `bind(lfd, (struct sockaddr *)&addr, sizeof addr)`. The cast selects the generic pointer type, and the length tells the kernel which layout it got.
> - **(D)** `listen(lfd, 8)`. It takes the listening descriptor, because `listen` turns the *unattached* socket into a passive one.
> - **(E)** `accept(lfd, NULL, NULL)`. It takes the listening descriptor and returns a new one. The `NULL`s mean you do not need the client's address.
> - **(F)** `close(cfd)`.
>
> **Descriptor rule:** `write_all` uses `cfd`, the private line. Writing to `lfd` fails, because a listening socket has no peer. (F) closes `cfd`, not `lfd`. Closing `lfd` would end the whole service, and skipping `close(cfd)` would keep one more descriptor open per client, since each `accept` returns a new descriptor and you own it.

### Boundary Conditions & Failure Modes

This model covers IPv4, TCP, and a server that handles one connection at a time. IPv6 uses a different address struct (`sockaddr_in6`), which this unit leaves out.

| Symptom | Cause | Fix |
| --- | --- | --- |
| `bind: Permission denied` | Linux reserves ports **below 1024** for privileged processes by default. | Use a port ≥ 1024 while learning. |
| `bind: Address already in use` | Another socket owns that port, or you stopped a server that had closed its connection *first* and the kernel is still holding the old connection state. | Choose another port, or set `SO_REUSEADDR` before `bind` (below). |
| `connect: Connection refused` | Nothing is listening at that address and port. | Start the server first, and check that the port matches. |
| Server runs but the client can't reach it | `htons` or `htonl` missing (both compile fine). | Wrap every address and port field. |
| Valgrind: "points to uninitialised byte(s)" at `bind` | `memset` skipped. | Zero the struct first. |
| Process vanishes while writing | Writing to a connection whose peer already closed raises `SIGPIPE`, whose default action kills the process. | Ignore it (below), then handle `write` returning `-1`. |

```c
int yes = 1;                                   /* before bind() */
if (setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes) < 0) {
    perror("setsockopt"); goto out;
}

struct sigaction ign;                          /* near the top of main() */
memset(&ign, 0, sizeof ign);
ign.sa_handler = SIG_IGN;
sigaction(SIGPIPE, &ign, NULL);                /* needs <signal.h> */
```

Two design notes:

- **Address choice.** `INADDR_LOOPBACK` makes the server reachable only from your own machine. `htonl(INADDR_ANY)` accepts connections on every address the machine has, which exposes the service to the network.
- **EOF.** When `read` returns `0`, the peer has closed. This is the same EOF rule you used with pipes.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: write from a blank file  
> Close this unit and write `echo_server.c` and `echo_client.c` from scratch.
>
> - **Server** (`./echo_server PORT`): loopback only; serves clients one after another forever; prints `listening fd=N` once and `accepted fd=M` per client; echoes every byte it receives until the client closes; closes each accepted descriptor exactly once.
> - **Client** (`./echo_client PORT MESSAGE`): connects to `127.0.0.1:PORT`, sends `MESSAGE`, prints the echoed copy, exits 0.
> - **Both:** check every call that can fail (`perror`, nonzero exit); handle short reads, short writes, and `EINTR`; close every descriptor on every path; compile clean with `-Wall -Wextra -fsanitize=address,undefined`.
>
> **Acceptance tests.**
>
> 1. Two successive client runs print the same `accepted fd=`.
> 2. `./echo_server 80` as a normal user prints a `bind` error and exits nonzero.
> 3. The client with no server running prints `Connection refused` and exits 1.

> [!check]- Answer & Why  
> Compare your code against this rubric, not character by character.
>
> 1. **Order in the server:** `socket` → `bind` → `listen` → loop of `accept`. If `listen` is missing, clients get refused. If `bind` is missing, you listen on a random port.
> 2. **Address struct:** `memset` to zero, `sin_family = AF_INET`, `htonl(INADDR_LOOPBACK)`, and `htons` on the port. Without these you get silent wrong-port or wrong-address bugs.
> 3. **Cast and length:** `(struct sockaddr *)&addr`, `sizeof addr`.
> 4. **Two descriptors:** the loop reads and writes `cfd`, never `lfd`. This is the "distinct descriptors" boundary.
> 5. **`accept` result is checked** (retry on `EINTR`, stop on other errors). Otherwise `-1` flows into `read`.
> 6. **Echo loop:** `read` → `0` means stop. `-1` with `EINTR` means retry. Otherwise a full `write_all` of exactly the `n` bytes read, not `sizeof buf`.
> 7. **`close(cfd)` once per accepted connection,** after the echo loop on every path out of it. `lfd` is closed once, on the way out of `main`.
> 8. **Client:** `socket` → `inet_pton` (checked for `1`) → `connect` → `write_all` → read until `len` bytes arrive → `close`. There is no `bind`, `listen`, or `accept`.
> 9. **Cleanup:** one exit path (`goto`) closes the descriptor on every error branch.
> 10. **Tests:** (1) passes because `close(cfd)` freed the lowest number. (2) fails with `EACCES` because 80 < 1024. (3) fails with `ECONNREFUSED` because no listening socket exists.
>
> If a test fails, check items 7, 2, and 8 in that order.

> [!question] Transfer: find the bugs  
> A teammate's server (built and run on x86-64 Linux) contains these two fragments:
>
> 
>
```c
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = INADDR_LOOPBACK;
```
>
> 
>
```c
for (;;) {
    int cfd = accept(lfd, NULL, NULL);
    echo_loop(cfd);
}
```
>
> (a) What goes wrong in the first fragment, and what will the server do at startup?  
> (b) List the two problems in the loop and what eventually happens to a server that runs long enough.

> [!check]- Answer & Why  
> **(a)** The port is converted, but the address is not. `INADDR_LOOPBACK` is the host-order number `0x7F000001`. Stored little-endian, its bytes are `01 00 00 7F`, which the network reads as **1.0.0.127**. That is not an address of this machine, so `bind` should fail with `EADDRNOTAVAIL` ("Cannot assign requested address"). [Inference: the exact errno can vary by system, but the address is wrong either way.] Fix: `htonl(INADDR_LOOPBACK)`. The rule is that *every* multi-byte field that goes into the struct needs converting, not just the port.  
> **(b)** First, `accept` is unchecked. If it fails (for example from the descriptor limit), `cfd` is `-1`, `echo_loop(-1)` fails at once, and the loop spins on repeated failures. Second, `cfd` is never closed. Each client permanently consumes one descriptor, and `accept` fails with `EMFILE` once the process reaches its per-process descriptor limit (check yours with `ulimit -n`). Fix: test `cfd < 0` (retrying only `EINTR`) and call `close(cfd)` after `echo_loop`.

### Retention Anchors

**Decision triggers**

- Building a server → type the four calls in order: `socket`, `bind`, `listen`, `accept`-loop.
- Building a client → `socket`, then `connect`. It never binds or listens.
- Putting a number into a `sockaddr_in` → `htons` for the port, `htonl` for a 32-bit address. Use `inet_pton` for dotted text, which already gives wire order.
- Handling a new connection → work only with the descriptor `accept` returned.

**Invariants**

- The listening descriptor lives as long as the service. Each accepted descriptor lives as long as its connection and is closed exactly once.
- `accept` always returns a *new* descriptor; the listening one is unchanged.
- `read` returning `0` means the peer closed. Treat it as the end, not an error.
- Zero the address struct before filling it.

**Common error traps**

| Trap | Why it bites |
| --- | --- |
| Passing `lfd` to `read` or `write` | The listening socket has no peer to talk to. |
| Skipping `htons`/`htonl` | It compiles, runs, and quietly uses the wrong port or address. |
| Forgetting `close(cfd)` | Every client permanently uses up one of the process's limited descriptors. |
| Using a port below 1024 as a normal user | `bind` fails with a permission error. |

**Connect back:** this uses the descriptor table from `ch06.it01`, the loop-until-done I/O from `ch06.it02`, and EOF from `ch07.it01`. A byte-order swap is the byte-addressed memory from `ch00.it02` seen from the network side.
