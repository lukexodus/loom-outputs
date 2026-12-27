## Write a Load Harness That Reproduces the Stall

### Advance Organizer

**Goal.** Write a load generator from a blank file, and predict why one kind of client hides a server stall that another kind exposes.

- A **load generator** (or load harness) is a program that sends requests to a server and times the replies.
- A **stall** is a pause during which the server finishes nothing.

**What you already have**

- **Latency, throughput, percentile:** latency is the time one request takes, throughput is requests finished per second, and p99 is the sample that about 99% of sorted samples do not exceed (ch00.it01).
- **Sockets:** `write` sends bytes on a TCP connection and `read` blocks until bytes arrive.
- **pthreads:** `pthread_create` starts a thread, `pthread_join` waits for it, and a mutex lets one thread at a time run a section of code.

**The failure you will reproduce.** One thread goes off-CPU (asleep) while holding a lock, and the other threads line up behind it. This line-up is called a **mutex convoy**.

```text
t=5.000  T1  lock(mu)    then sleeps 1 s while still holding mu   <-- the bug
t=5.005  T2  lock(mu)    blocked
t=5.010  T3  lock(mu)    blocked
  ...        (every later request waits too)
t=6.000  T1  unlock(mu)  waiting threads now get through one at a time
```

**When this procedure applies:** you need to measure the delay that clients would see from a server whose requests arrive whether or not earlier ones have finished, such as a public API or an event-ingest service.

**Three new ideas:** open-loop vs closed-loop load, offered vs completed rate, and coordinated omission.

> [!question] Entry Prediction  
> A server answers each request in about 1 ms. Once, 5 s into a 10 s test, it stalls for 1 s. Both clients below plan to send 200 requests per second over one connection.
>
> - **Client A** sends a request, waits for the reply, then sends the next one. It times each request from the moment it actually sent it.
> - **Client B** sends each request at its planned time, whether or not replies have come back. It times each request from the planned time.
>
> What p99 does each client report: about 1 ms, or hundreds of ms?

> [!check]- Answer & Why  
> **A reports about 1.5 ms. B reports about 924 ms.** (Measured with the programs below.)
>
> While A waits for the stalled reply, it sends nothing. Only **one** of its 2000 samples is slow, and p99 ignores the slowest 1% (20 samples). B keeps sending, so about 200 requests are due during the stall and all of them wait. Both report a maximum near 1000 ms, but only B shows that many requests were affected.

### Conceptual Why + Worked Example

#### Start with seven requests by hand

Requests are planned every 100 ms. Each needs 10 ms of server work. The server stalls from 100 ms to 500 ms. All times are in ms.

| Request | Due | A: sent | Done (A) | A: done − sent | B: sent | Done (B) | B: done − due |
| --- | --- | --- | --- | --- | --- | --- | --- |
| r0 | 0 | 0 | 10 | 10 | 0 | 10 | 10 |
| r1 | 100 | 100 | 510 | **410** | 100 | 510 | **410** |
| r2 | 200 | 510 | 520 | 10 | 200 | 520 | **320** |
| r3 | 300 | 520 | 530 | 10 | 300 | 530 | **230** |
| r4 | 400 | 530 | 540 | 10 | 400 | 540 | **140** |
| r5 | 500 | 540 | 550 | 10 | 500 | 550 | **50** |
| r6 | 600 | 600 | 610 | 10 | 600 | 610 | 10 |

The server finishes each request at the **same instant** in both cases. Yet the median is 10 ms for A and 140 ms for B.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 275" width="100%" role="img" aria-label="Timeline comparing closed-loop and open-loop clients during a 400 millisecond server stall" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Same server, same stall, two clients</title>  
<text x="10" y="16" fill="currentColor" font-weight="bold">(svg_diagram) Same server, same stall, two clients</text>  
<rect x="190" y="26" width="360" height="204" fill="`#cc4444`" fill-opacity="0.13" />  
<text x="370" y="40" fill="currentColor" text-anchor="middle">server stalled (100–500 ms)</text>  
<text x="10" y="78" fill="currentColor">Closed (A)</text>  
<rect x="100" y="68" width="9" height="12" fill="`#3b82c4`" />  
<rect x="190" y="68" width="369" height="12" fill="`#d9822b`" />  
<rect x="559" y="68" width="8" height="12" fill="`#3b82c4`" />  
<rect x="568" y="68" width="8" height="12" fill="`#3b82c4`" />  
<rect x="577" y="68" width="8" height="12" fill="`#3b82c4`" />  
<rect x="586" y="68" width="9" height="12" fill="`#3b82c4`" />  
<rect x="640" y="68" width="9" height="12" fill="`#3b82c4`" />  
<text x="370" y="62" fill="currentColor" text-anchor="middle">r1: 410 ms</text>  
<text x="577" y="62" fill="currentColor" text-anchor="middle">10 each</text>  
<g stroke="currentColor" fill="none">  
<circle cx="280" cy="96" r="4" />  
<circle cx="370" cy="96" r="4" />  
<circle cx="460" cy="96" r="4" />  
<circle cx="550" cy="96" r="4" />  
</g>  
<text x="415" y="115" fill="currentColor" text-anchor="middle">r2–r5: due, but not sent</text>  
<line x1="10" y1="126" x2="670" y2="126" stroke="currentColor" stroke-opacity="0.3" />  
<text x="10" y="149" fill="currentColor">Open (B)</text>  
<rect x="100" y="140" width="9" height="10" fill="`#3b82c4`" />  
<rect x="190" y="140" width="369" height="10" fill="`#d9822b`" />  
<rect x="280" y="154" width="288" height="10" fill="`#d9822b`" />  
<rect x="370" y="168" width="207" height="10" fill="`#d9822b`" />  
<rect x="460" y="182" width="126" height="10" fill="`#d9822b`" />  
<rect x="550" y="196" width="45" height="10" fill="`#d9822b`" />  
<rect x="640" y="196" width="9" height="10" fill="`#3b82c4`" />  
<text x="563" y="149" fill="currentColor">410</text>  
<text x="572" y="163" fill="currentColor">320</text>  
<text x="581" y="177" fill="currentColor">230</text>  
<text x="590" y="191" fill="currentColor">140</text>  
<text x="599" y="206" fill="currentColor">50</text>  
<line x1="100" y1="230" x2="660" y2="230" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="100" y="247">0</text>  
<text x="190" y="247">100</text>  
<text x="280" y="247">200</text>  
<text x="370" y="247">300</text>  
<text x="460" y="247">400</text>  
<text x="550" y="247">500</text>  
<text x="640" y="247">600</text>  
<text x="370" y="265">time (ms)</text>  
</g>  
</svg>

#### Name what you saw

| Term | Meaning | Who sets the send times |
| --- | --- | --- |
| **Closed-loop load** | The next request waits for the previous reply | The server, through its replies |
| **Open-loop load** | Requests go out on a schedule, replies or not | The schedule |
| **Offered rate** | Requests sent to the server per second |  |
| **Completed rate** | Replies received per second |  |
| **Coordinated omission** | The client pauses exactly when the server is slow, so slow samples are never taken |  |

The "coordination" is accidental: the server's stall silences the client that is meant to observe it.

This refutes a common belief: *"sending the next request when the last one returns measures real user latency."* It does so only if real users behave that way. A new visitor to a website does not wait for a stranger's request to finish.

For any request with the same finish time:

$$
\text{done} - \text{due} = (\text{done} - \text{sent}) + (\text{sent} - \text{due})
$$

The last term, **sent − due**, is the waiting that client A leaves out.

#### Build order, from a blank file

| Step | What to write | Why |
| --- | --- | --- |
| 1 | A schedule: request $i$ is due at $t_0 + i/R$, where $R$ is requests per second | Send times are fixed before the server can influence them |
| 2 | Connect, then set `TCP_NODELAY` | It turns off Nagle's algorithm, which can hold back small writes until earlier data is acknowledged |
| 3 | A sender thread: sleep until due, `write`, repeat | It must never wait for a reply |
| 4 | A receiver thread: `read`, take the time, subtract **due** | Time spent running late counts as latency |
| 5 | A report: sent and completed for each second, then p50, p99, max | Whole-run averages hide a 1 s event |
| 6 | Long runs, repeated, each against a fresh server | One run is one observation |

```mermaid
sequenceDiagram
    participant S as Sender thread
    participant V as Server thread
    participant R as Receiver thread
    S->>V: request i, at its due time
    Note over V: stall begins, lock held
    S->>V: request i+1, still on time
    S->>V: request i+2, still on time
    Note over V: unread requests wait in the socket buffer
    V-->>R: reply i, late
    V-->>R: reply i+1, late
    V-->>R: reply i+2, late
    Note over R: latency = done minus due
```

Sending more requests before earlier replies arrive is called **pipelining**. A **socket buffer** is memory in the operating system that holds bytes not yet read.

#### The server with the planted bug

Each request and each reply is one byte, so message parsing stays out of the way.

```c
/* stall_server.c: one thread per connection, one shared lock, one planted stall */
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <netinet/tcp.h>
#include <pthread.h>
#include <stdint.h>
#include <stdio.h>
#include <sys/socket.h>
#include <time.h>
#include <unistd.h>

static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static double first = -1;   /* time of the first request */
static int stalled = 0;

static double now(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);  /* a clock that never jumps backward */
    return t.tv_sec + t.tv_nsec / 1e9;
}

static void *serve(void *arg) {
    int fd = (int)(intptr_t)arg;
    char b;
    while (read(fd, &b, 1) == 1) {          /* a request is 1 byte */
        pthread_mutex_lock(&lock);
        if (first < 0) first = now();
        if (!stalled && now() - first >= 5.0) {
            stalled = 1;
            sleep(1);                       /* THE BUG: sleeps holding the lock */
        }
        usleep(1000);                       /* normal work, about 1 ms */
        pthread_mutex_unlock(&lock);
        if (write(fd, &b, 1) != 1) break;   /* the reply is 1 byte */
    }
    close(fd);
    return NULL;
}

int main(void) {
    int one = 1, s = socket(AF_INET, SOCK_STREAM, 0);
    setsockopt(s, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);  /* allow quick restart */
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons(9000),
                             .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    if (bind(s, (struct sockaddr *)&a, sizeof a) || listen(s, 128)) {
        perror("listen");
        return 1;
    }
    for (;;) {
        int c = accept(s, NULL, NULL);
        if (c < 0) continue;
        setsockopt(c, IPPROTO_TCP, TCP_NODELAY, &one, sizeof one);
        pthread_t t;
        pthread_create(&t, NULL, serve, (void *)(intptr_t)c);
        pthread_detach(t);                  /* nobody will join this thread */
    }
}
```

The stall is triggered by **time**, not by request count, so every client meets it at the same point in the run.

#### The load generator, with both modes

```c
/* load.c   usage: ./load closed|open CONNECTIONS */
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <errno.h>
#include <netinet/tcp.h>
#include <pthread.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <time.h>
#include <unistd.h>

#define RATE    200                 /* planned requests per second, total */
#define SECONDS 10
#define N       (RATE * SECONDS)

static double t0;                   /* when request 0 is due */
static int conns, fd[64];
static double sent_at[N], done_at[N], lat[N];  /* one slot per request */

static double now(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec + t.tv_nsec / 1e9;
}

static double intended(int i) { return t0 + (double)i / RATE; }  /* step 1 */

static void sleep_until(double when) {      /* returns at once if already late */
    struct timespec ts;
    ts.tv_sec  = (time_t)when;
    ts.tv_nsec = (long)((when - ts.tv_sec) * 1e9);
    /* sleeping to an absolute time keeps small oversleeps from adding up */
    while (clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &ts, NULL) == EINTR) {}
}

static void send_one(int c, int i) {
    char b = 'x';
    sent_at[i] = now();
    if (write(fd[c], &b, 1) != 1) { perror("write"); exit(1); }
}

static void recv_one(int c, int i) {
    char b;
    /* a lost reply is a failure; never silently skip it */
    if (read(fd[c], &b, 1) != 1) { fprintf(stderr, "lost reply\n"); exit(1); }
    done_at[i] = now();             /* stop the clock on the REPLY, not on write */
}

/* Connection c owns requests c, c+conns, c+2*conns, ... */
static void *closed_loop(void *arg) {
    int c = (int)(intptr_t)arg;
    for (int i = c; i < N; i += conns) {
        sleep_until(intended(i));
        send_one(c, i);
        recv_one(c, i);                     /* BLOCKS: next send must wait */
        lat[i] = done_at[i] - sent_at[i];   /* clock starts at the actual send */
    }
    return NULL;
}

static void *sender(void *arg) {
    int c = (int)(intptr_t)arg;
    for (int i = c; i < N; i += conns) {
        sleep_until(intended(i));
        send_one(c, i);                     /* never waits for a reply */
    }
    return NULL;
}

static void *receiver(void *arg) {
    int c = (int)(intptr_t)arg;
    for (int i = c; i < N; i += conns) {    /* replies return in send order */
        recv_one(c, i);
        lat[i] = done_at[i] - intended(i);  /* clock starts when it was DUE */
    }
    return NULL;
}

static int cmp(const void *a, const void *b) {
    double x = *(const double *)a, y = *(const double *)b;
    return (x > y) - (x < y);
}

static void report(void) {
    printf("second   sent  completed\n");
    for (int s = 0; s <= SECONDS; s++) {
        int sent = 0, done = 0;
        for (int i = 0; i < N; i++) {
            sent += (int)(sent_at[i] - t0) == s;
            done += (int)(done_at[i] - t0) == s;
        }
        if (sent || done) printf("%6d %6d %10d\n", s, sent, done);
    }
    qsort(lat, N, sizeof lat[0], cmp);      /* nearest-rank percentiles */
    printf("p50 %.1f ms   p99 %.1f ms   max %.1f ms\n",
           lat[(50 * N + 99) / 100 - 1] * 1e3,
           lat[(99 * N + 99) / 100 - 1] * 1e3,
           lat[N - 1] * 1e3);
}

int main(int argc, char **argv) {
    if (argc != 3 || (strcmp(argv[1], "open") && strcmp(argv[1], "closed"))
|| (conns = atoi(argv[2])) < 1 || conns > 64) {
        fprintf(stderr, "usage: %s closed|open 1..64\n", argv[0]);
        return 1;
    }
    int open_loop = strcmp(argv[1], "open") == 0, one = 1;
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons(9000),
                             .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    for (int c = 0; c < conns; c++) {
        fd[c] = socket(AF_INET, SOCK_STREAM, 0);
        if (connect(fd[c], (struct sockaddr *)&a, sizeof a)) { perror("connect"); return 1; }
        setsockopt(fd[c], IPPROTO_TCP, TCP_NODELAY, &one, sizeof one);  /* step 2 */
    }
    t0 = now() + 0.1;               /* time to start threads before request 0 */
    pthread_t s[64], r[64];
    for (int c = 0; c < conns; c++) {
        void *arg = (void *)(intptr_t)c;
        pthread_create(&s[c], NULL, open_loop ? sender : closed_loop, arg);
        if (open_loop) pthread_create(&r[c], NULL, receiver, arg);
    }
    for (int c = 0; c < conns; c++) {
        pthread_join(s[c], NULL);
        if (open_loop) pthread_join(r[c], NULL);
    }
    report();                       /* safe: all writers have been joined */
    return 0;
}
```

One thread writes a socket while another reads it, which TCP sockets allow. Each array element has a single writing thread, and `main` reads only after the joins, so there is no data race.

#### Run it and read the output

```bash
gcc -Wall -Wextra -O2 -pthread stall_server.c -o stall_server
gcc -Wall -Wextra -O2 -pthread load.c -o load
./stall_server & sleep 0.3; ./load closed 1; kill $!
./stall_server & sleep 0.3; ./load open 1;   kill $!
```

Measured on a 2-core Linux virtual machine, client and server on the same host. Your numbers will differ somewhat.

```text
closed 1                              open 1
second   sent  completed              second   sent  completed
     4    200        200                   4    200        200
     5      2          1                   5    200          1
     6    398        399                   6    200        399
     7    200        200                   7    200        200
p50 1.3  p99 1.5  max 1001.7          p50 1.5  p99 924.6  max 1001.7
```

(Rows for the other seconds read 200 / 200.)

- **Closed, second 5:** sent fell along with completed. The client stopped offering load.
- **Open, second 5:** 200 sent, 1 completed. That gap between offered and completed rate is the stall.
- **Whole run:** both sent 2000 and completed 2000, so a 10 s average shows nothing.

#### Why 924 ms?

Let the stall last $D$ seconds, and let each request need $s$ seconds of work. A request due $x$ seconds into the stall waits $D - x$ for the stall to end. It then waits for the $Rx$ requests ahead of it in the queue (the waiting line):

$$
L(x) = (D - x) + Rxs = D - x(1 - Rs)
$$

p99 of 2000 samples has 20 samples above it. The slowest requests are the first ones due in the stall, so $x = 20/200 = 0.1$ s. With $D = 1$, $R = 200$ and $s \approx 0.0011$ (the 1 ms sleep plus overhead):

$$
L = 1 - 0.1 \times (1 - 0.22) \approx 0.922 \text{ s}
$$

### Faded Example

Your client library allows only **one unanswered request** per connection, so you cannot add a separate sender. You can still change what you record.

**Part 1: hand trace.** Requests are due every 100 ms, each needs 20 ms, and the server stalls from 100 to 350 ms. Fill the blanks.

| Request | Due | Sent | Done | done − sent | done − due |
| --- | --- | --- | --- | --- | --- |
| r1 | 100 | 100 | 370 | 270 | 270 |
| r2 | 200 | 370 | 390 | 20 | ___ |
| r3 | 300 | ___ | ___ | ___ | ___ |
| r4 | 400 | ___ | ___ | ___ | ___ |
| r5 | 500 | 500 | 520 | 20 | 20 |

**Part 2: code.**

```c
for (int i = c; i < N; i += conns) {
    double due = /* (1) ____ */;
    sleep_until(due);
    send_one(c, i);
    recv_one(c, i);
    lat[i] = done_at[i] - /* (2) ____ */;
}
```

> [!question] Faded Step  
> Complete both parts. Then predict: (3) will the second-5 row of the output now match open mode?

> [!check]- Answer & Why  
> **Trace**
>
| Request | Sent | Done | done − sent | done − due |
| --- | --- | --- | --- | --- |
| r2 | 370 | 390 | 20 | 190 |
| r3 | 390 | 410 | 20 | 110 |
| r4 | 410 | 430 | 20 | 30 |
>
> **Code:** (1) `intended(i)`, or `t0 + (double)i / RATE`. (2) `due`.
>
> **Why:** a late request has been waiting since its due time. Starting the clock at the send erases that wait.
>
> **(3) No.** Second 5 still shows 2 sent. The measurement is repaired, but the load is not: the server never receives the pile of requests that open mode creates. In this one-lock server the p99 comes out close (928 ms against 924 ms, measured). A server whose behavior changes when hundreds of requests pile up would not be tested at all.

### Boundary Conditions & Failure Modes

#### One short run is not a baseline

A **baseline** is the recorded result you compare later changes against. With `SECONDS` set to 4, the test ends before the stall at 5 s. Three runs of each mode all gave a p99 of 1.5 to 1.7 ms. The numbers agreed with each other and still missed the bug.

- Run longer than the slowest periodic event you care about, such as timers or scheduled jobs.
- Repeat at least three times as a bare minimum, and report the range, not the best run.
- Record the rate, duration, connection count and machine with the numbers.

#### More connections do not turn closed into open

| Mode and connections | p99 in ms (measured range) |
| --- | --- |
| closed, 1 | 1.5 |
| closed, 4 | 12 |
| closed, 16 | 53–86 |
| closed, 32 | 953–979 |
| open, 1 | 924–925 |
| open, 4 | 945–979 |

A closed client with $k$ connections can have at most $k$ requests waiting in the stall. p99 here ignores the slowest 20 samples, so it takes more than 20 connections before p99 sees the full stall. That threshold depends on the run length and rate, not on the server.

Extra connections also give this server no extra speed: all work happens under one lock, so only one request progresses at a time.

With 4 open connections, the maximum exceeded 1000 ms. `[Inference]` The likely cause is that the default Linux mutex does not promise first-come, first-served order.

#### Ways an open-loop harness can mislead you

| Failure | What happens | How to catch or prevent it |
| --- | --- | --- |
| Generator too slow | Requests leave late because of the client itself | The `sent` column falls below $R$ |
| `write` blocks | In a long stall the socket buffer can fill, and the sender starts waiting | `sent` falls; latency from due time still counts the delay |
| Failed requests dropped | Only successful, often faster, requests are counted | Count every planned request as a reply or an error |
| Stopping the clock at `write` | A successful `write` means the local system accepted the bytes, not that the server processed them | Stop only on the application's reply |
| Perfectly even schedule | Real traffic arrives in bursts | Treat the result as a steady-load test |

#### When closed-loop is the right model

If the real system has a fixed set of workers that each wait for a reply, such as a batch job with 8 workers, closed-loop load matches it. Choose the model from how requests **really arrive**.

Existing tools make the same distinction. `wrk2` was built to correct for coordinated omission, and k6 offers arrival-rate executors for open-loop load.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Build it from a blank file  
> Close this page. Write `load.c` with open mode only, against `stall_server.c`. Before running, change the server's stall to 0.5 s (`usleep(500000)` in place of `sleep(1)`) and write down your predicted p99. Then run it.

> [!check]- Answer & Why  
> **Prediction:** $L = 0.5 - 0.1 \times 0.78 \approx 0.422$ s. Three measured runs gave about 425 ms, while closed mode with one connection still reported 1.5 ms.
>
> **Your harness passes if:**
>
> - `sent` reads 200 in every second, including the stall.
> - `completed` drops in second 5 and overshoots in the next second or so.
> - p99 is near your prediction.
> - No code path makes the sender wait for a reply.
>
> If p99 is about 1.5 ms, you are timing from the actual send, or the sender is waiting on the receiver.

> [!question] 2. Transfer: the connection pool  
> A test tool has 8 threads. Each sends one database query and waits for the answer. Together they plan 500 queries per second for 60 s. The database freezes once for 2 s. It is very fast otherwise.
>
> (a) How many slow samples does the tool record, and does p99.9 show them?  
> (b) What p99 would an open-loop test report? Assume the backlog clears almost instantly.

> [!check]- Answer & Why  
> **(a) 8 slow samples** out of 30,000, one per blocked thread. p99.9 ignores the slowest 30, so it looks normal. Only the maximum shows the freeze.
>
> **(b) About 1.4 s.** A query due $x$ seconds into the freeze waits $2 - x$. p99 has 300 samples above it. The number of queries slower than $L$ is $500 \times (2 - L)$. Setting $500(2 - L) = 300$ gives $L = 1.4$ s.
>
> **Why:** the freeze delays 1000 planned queries (3.3%). The closed-loop tool never sends most of them on time and, timing from the actual send, records their wait as zero.

> [!question] 3. Transfer: the clean benchmark  
> A service stalls for 1 s once every 60 s. A teammate runs an open-loop test for 10 s, starting at a random moment, three times. All three look clean, so they declare the service stall-free. How surprising is this result?

> [!check]- Answer & Why  
> **Not surprising at all.** A 10 s run overlaps the 1 s stall if it starts in an 11 s window out of 60, about 18%. Each run misses with probability $49/60$. If the three starts are independent, all three miss with probability $(49/60)^3 \approx 0.54$.
>
> **Why:** an open-loop client removes coordinated omission, but it cannot observe an event that happens while it is not running. Test for several full periods.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Tiny p99 with a huge maximum | Check whether the client waits for replies |
| `sent` and `completed` fall together | Suspect a closed loop: the client is being paced by the server |
| `sent` steady, `completed` falls | The server has stalled or slowed; note the time |
| A library that allows one request in flight | Time from the due time, and state that the offered load is still closed |
| A clean short run | Run longer and repeat before recording a baseline |

**Invariants**

- The schedule is fixed before the run and never depends on replies.
- Latency is **done − due**.
- Every planned request ends up counted, as a reply or an error.

**Error traps**

- "Next request after last reply measures what users feel." True only if users arrive that way.
- "More threads in the load tool fix it." They only raise the cap on waiting requests.
- "One run is enough." A run cannot report what it never met.

**One-line model:** a client that waits for the server lets the server decide when it gets measured.
