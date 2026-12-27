## Heartbeats and Randomized Election Timeouts

### Advance Organizer

**Where you are.** This is chapter 9 of SysEng 01. You already have a replicated log, and you know how terms protect it. This unit answers the next question: **who decides that a new term should start, and when?**

**Two refreshers**

- **Reactor (ch06.it04):** one loop waits for sockets to become ready, runs short handlers, keeps state for each connection, and must never block.
- **Terms as fences (ch09.it01):** each period of leadership has a number, the *term*. A replica rejects messages from an older term, and steps down when it sees a newer one.

**The problem.** A leader can die silently. A crashed process sends no "I have crashed" message. The other replicas must notice the silence and try to replace it, without any way to see *why* it is silent.

| Term | Plain meaning |
| --- | --- |
| **Replica** | One server holding a copy of the log |
| **Heartbeat** | A small message the leader sends regularly to say "term $t$ still has an active leader" |
| **Election timeout** | How long a follower waits without hearing that before it acts |
| **Candidate** | A replica that has started a new term and is trying to become its leader |
| **Split vote** | Support is divided between candidates, so none gets enough |
| **Spurious election** | An election started although the leader had not crashed |

This unit covers *when* elections start. **How** a replica decides whom to support is the next unit, so treat that decision as a closed box for now.

### Entry Prediction

> [!question] Commit before reading on  
> Five replicas. The leader crashes. All four followers use an election timeout of **exactly** 150 ms, all received the last heartbeat at the same instant, and every message takes 10 ms one way. What happens at 150 ms? What happens at 300 ms?

> [!check]- Answer & Why  
> At 150 ms all four timers expire together. All four become candidates before any of them can hear from another, so support is divided. They all restart identical timers, and at 300 ms the same thing happens again.
>
> **Why:** nothing makes one replica different from the others. In this idealized model the loop never ends. Real networks have small timing differences that eventually break the tie, but possibly only after many wasted rounds. Notice that no data is damaged. The cluster is stuck, not wrong.

### Concrete-to-Abstract Model

#### A grounded case: the leader that never crashed

Replica A leads term 4 and sends a heartbeat every 50 ms. Messages take 10 ms. A calls `fdatasync` directly inside its event loop, and one call takes 400 ms.

```text
t (ms)  event
  50    A sends a heartbeat
  60    B and C receive it and restart their timers (B picks 180, C picks 260)
 100    A's loop blocks in fdatasync. The next heartbeat is never sent
 240    B's timer expires (60 + 180). B starts term 5 as a candidate
 250    C receives B's request, supports B, restarts its timer
 260    B receives the support and leads term 5
 500    A's fdatasync returns. A still believes it leads term 4
        A's term-4 messages are rejected; A learns of term 5 and steps down
```

A was alive the whole time. From B's side, this stall looked exactly like a crash. The terms stopped A from doing damage afterwards, which is the fence from your split-brain autopsy (ch08.it01) doing its job.

Note also that using an event loop did not protect the heartbeat. One blocking call delayed every timer in the loop.

#### The two new pieces of state

A **heartbeat** is your ordinary replication message with zero new entries. It still carries the term, the commit index and the previous-entry check.

A follower that stays silent-starved for a full election timeout does four things:

1. Increments its term and saves it durably.
2. Enters the **candidate** state.
3. Starts a fresh election timer.
4. Asks the other replicas for support.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Follower : current leader heard, restart timer
    Follower --> Candidate : election timer expires
    Candidate --> Candidate : timer expires again, next term
    Candidate --> Leader : enough support, rules in next unit
    Candidate --> Follower : sees current leader or newer term
    Leader --> Follower : sees newer term
```

A follower restarts its timer when it hears from a leader of its current or a newer term, or when it supports a candidate. **A stale message never restarts it.**

#### Why the timeout is random

Instead of one fixed number, each replica picks a new random value from a range every time it restarts its timer, for example 150 to 300 ms. This is the **randomized timeout**.

You have seen this idea before. In ch05.it07, clients that retried at the same moment created a retry storm, and random jitter spread them out. Here it spreads out candidates.

What matters is the gap between the first and second timers to expire. Let $d$ be the time for the first candidate's request to reach the others.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="100%" role="img" aria-label="Collision window (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Collision window (svg_diagram)</title>  
<text x="10" y="18" fill="currentColor" font-weight="bold">Clean round: gap longer than d (svg_diagram)</text>  
<line x1="40" y1="70" x2="610" y2="70" stroke="currentColor" stroke-width="1.5" />  
<rect x="190" y="52" width="90" height="36" fill="`#f59e0b`" fill-opacity="0.25" stroke="`#f59e0b`" />  
<circle cx="190" cy="70" r="6" fill="currentColor" />  
<text x="190" y="44" text-anchor="middle" fill="currentColor">B times out</text>  
<text x="235" y="106" text-anchor="middle" fill="currentColor">window of length d</text>  
<circle cx="440" cy="70" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="440" y="44" text-anchor="middle" fill="currentColor">D's old deadline (cancelled)</text>  
<text x="10" y="142" fill="currentColor" font-weight="bold">Contested round: gap shorter than d</text>  
<line x1="40" y1="190" x2="610" y2="190" stroke="currentColor" stroke-width="1.5" />  
<rect x="190" y="172" width="90" height="36" fill="`#f59e0b`" fill-opacity="0.25" stroke="`#f59e0b`" />  
<circle cx="190" cy="190" r="6" fill="currentColor" />  
<text x="180" y="164" text-anchor="middle" fill="currentColor">B times out</text>  
<circle cx="240" cy="190" r="6" fill="currentColor" />  
<text x="290" y="226" text-anchor="middle" fill="currentColor">D times out before B's request arrives</text>  
<text x="610" y="230" text-anchor="end" fill="currentColor">time →</text>  
</svg>

**The simulation rule for this unit:**

- **Clean:** no other timer expires within $d$ of the first. The first candidate becomes leader.
- **Contested:** another timer expires inside that window. Assume the worst, a split vote with no leader.

The second rule is deliberately pessimistic. A real contested round can still produce a winner.

#### How much randomness is enough?

Suppose $n$ followers pick independently and evenly from a range of width $W$, all starting at the same instant. The chance of a contested first round, for $d \le W$, is

$$
p = 1 - \left(1 - \frac{d}{W}\right)^{n}
$$

With $d = 10$ ms and $n = 4$:

| Range width $W$ | Contested chance $p$ | Average wait for first expiry, $150 + W/5$ |
| --- | --- | --- |
| 0 ms (fixed) | 100% | 150 ms |
| 15 ms | about 99% | 153 ms |
| 50 ms | about 59% | 160 ms |
| 150 ms | about 24% | 180 ms |
| 300 ms | about 13% | 210 ms |

A wider range means fewer collisions but a slower average start. Randomness makes repeated collisions *unlikely*. It does not make them impossible.

#### Safety and liveness

| Property | Promise | In this cluster | If broken |
| --- | --- | --- | --- |
| **Safety** | Something bad never happens | Committed entries are not lost; one term never has two leaders | Wrong data; you can point to the moment it happened |
| **Liveness** | Something good eventually happens | A leader is eventually chosen; writes eventually progress | Stuck; it might still recover later |

Timers serve **liveness**. Safety comes from rules that never ask what time it is: term fencing, the previous-entry check, persist-then-send, and the support rules of the coming units.

> **Invariant:** a timeout may decide when to *attempt* an election. It never decides what is *allowed* to be written.

#### Choosing the numbers

Aim for this ordering:

$$
\text{message round trip including disk write} \ll \text{election timeout} \ll \text{time between crashes}
$$

The Raft authors suggest 150 to 300 ms as a conservative election timeout where round trips are about 0.5 to 20 ms. The heartbeat interval must be well below the *smallest* timeout, so that one late heartbeat does not trigger an election.

| Setting | Effect |
| --- | --- |
| Timeout too short | Spurious elections; little useful work gets done |
| Timeout too long | A real crash leaves the cluster leaderless for longer |
| Range too narrow | Repeated split votes |

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: simulate the timers

Leader A (term 7) crashes. B, C, D and E receive its last heartbeat at $t = 0$. $d = 10$ ms. First picks: B = 162, C = 240, D = 168, E = 291.

| $t$ (ms) | Event | Why |
| --- | --- | --- |
| 162 | B becomes candidate, term 8; picks 280 (deadline 442) | Smallest deadline expires first |
| 168 | D becomes candidate, term 8; picks 170 (deadline 338) | B's request only arrives at 172, so D has not heard it |
| 172–178 | C and E get the requests and restart: C to 422, E to 372 | Each restarts on supporting a candidate |
| 178 | Round is contested; no leader | Gap was 6 ms, less than $d$ |
| 338 | D becomes candidate, term 9 | D now holds the earliest deadline |
| 348 | Others receive D's request; B steps down | 9 is newer than 8, and the next deadline (372) has not passed |
| 358 | D leads term 9 and sends heartbeats | One round trip after its request |

The cluster was leaderless from the crash until $t = 358$. The fresh random picks broke the tie.

#### Worked example 2: timers inside your reactor

```c
#include <stdint.h>
#include <stdlib.h>
#include <time.h>
#include <sys/random.h>

#define ELECT_MIN_MS  150
#define ELECT_SPAN_MS 150
#define HEARTBEAT_MS   50

typedef enum { FOLLOWER, CANDIDATE, LEADER } role_t;
typedef struct {
    role_t   role;
    uint64_t term;
    int64_t  election_deadline_ms, heartbeat_due_ms;
} node_t;

static int64_t now_ms(void) {           /* monotonic: never jumps backwards */
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (int64_t)ts.tv_sec * 1000 + ts.tv_nsec / 1000000;
}

static void reset_election_timer(node_t *n) {
    uint32_t r;
    if (getrandom(&r, sizeof r, 0) != sizeof r) abort();
    n->election_deadline_ms = now_ms() + ELECT_MIN_MS + r % (ELECT_SPAN_MS + 1);
}

/* persist_term and the two send functions are your own code. */
static void on_timers(node_t *n) {
    int64_t now = now_ms();
    if (n->role == LEADER) {
        if (now >= n->heartbeat_due_ms) {
            send_heartbeats(n);
            n->heartbeat_due_ms = now + HEARTBEAT_MS;
        }
    } else if (now >= n->election_deadline_ms) {
        n->role = CANDIDATE;
        n->term += 1;
        persist_term(n);                /* durable BEFORE any send */
        reset_election_timer(n);        /* fresh random pick */
        send_candidate_requests(n);
    }
}
```

Why it is built this way:

- **Monotonic clock:** changing the server's date must not fire or freeze a timer.
- **Deadlines, not sleeping:** set the readiness wait's time limit to the time left until the nearest deadline. Never call `sleep` in the loop.
- **Call `on_timers` after handling ready sockets:** a heartbeat already waiting in the socket then gets counted before you declare silence. This reduces false alarms but cannot remove them.

#### Faded step: handle an incoming heartbeat

> [!question] Fill the three blanks
>
> 
>
```c
static void on_heartbeat(node_t *n, uint64_t msg_term) {
    if (msg_term < n->term) {
        reply_stale(n);              /* reply carries our term */
        /* (1) ______ */
    }
    if (msg_term > n->term) {
        n->term = msg_term;
        persist_term(n);
    }
    /* (2) ______  role */
    /* (3) ______  timer */
    handle_append(n);                /* check, append, persist, reply */
}
```

> [!check]- Answer & Why
>
> 1. `return;` A stale sender must have no further effect.
> 2. `n->role = FOLLOWER;` A candidate that hears from a leader of its own term or newer gives up its attempt.
> 3. `reset_election_timer(n);` A current leader exists.
>
> **Why the order matters:** if the timer reset came before the stale check, an old leader could keep followers quiet. If its links delivered heartbeats but lost the replies, it would never learn to step down, and no election would start. That is a liveness bug.
>
> The timer restarts even if `handle_append` then rejects the entries because of a previous-entry mismatch. A log that needs repair does not mean the leader is absent.
>
> A leader that steps down after seeing a newer term in a *reply* must also reset its election timer, or an old deadline could fire at once.

#### Misconception 1: "A missed heartbeat proves the leader crashed"

It proves only that **this follower did not process a heartbeat in time**. These causes look identical from the follower:

| Actual cause | Evidence that would separate it |
| --- | --- |
| Leader process crashed | Exit record or restart on the leader |
| Network partition | Leader is running and logging failed or unanswered sends |
| Messages delayed | Send and receive records show a long transit |
| Leader stalled on disk or a lock | Off-CPU profile shows a long wait in `fdatasync` or a mutex |
| Follower itself stalled | Follower's own event-loop lag spikes |

An open TCP connection does not settle it either, because the operating system can keep a connection alive while the application is stuck. So an election timeout is a **suspicion**, in the same way that an expired request deadline leaves the outcome ambiguous.

#### Misconception 2: "Safety depends on choosing the right timeout"

Test the claim at both extremes, with the fencing rules intact:

- **Timeout of 1 ms:** constant elections and almost no progress. Stale messages are still rejected.
- **Timeout of 1 hour:** a crash can freeze writes for about an hour. Nothing committed is overwritten.

Both settings are terrible for liveness, and neither breaks safety. A design *would* be unsafe if a timed-out follower simply started accepting writes without a new term and its fences. No timeout value could repair that, because a stall can always last longer than the value you chose.

**Boundary:** some other designs use *leases*, which are time-limited permissions whose safety does rely on assumptions about clocks. The protocol you are building here does not.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can identical fixed timeouts cause repeated split votes, and why does randomizing them fix this "with high probability" rather than with certainty?

> [!check]- Answer & Why  
> Followers whose timers were restarted by the same heartbeat expire together. Each becomes a candidate before hearing from the others, support divides, and they restart in step again.
>
> Random picks usually leave a gap larger than $d$, so one request arrives before any other timer expires. It remains possible to pick close values round after round. Each extra collision is less likely, but none is ruled out.

> [!question] 2. Apply it to an unfamiliar service  
> Your service changes leader every few minutes. No process restarts. An off-CPU profile shows the leader's event loop blocked in `fdatasync` for 300 to 600 ms. A teammate says: "Raise the election timeout to 5 s so the cluster is safe." Diagnose and respond.

> [!check]- Answer & Why  
> **Root cause:** blocking disk I/O on the event loop delays heartbeats past the timeout. The leader changes are the symptom.
>
> **The proposal:** safety does not improve, because term fencing already provides it. Spurious elections would fall, but recovery from a real crash would now take about 5 s or more.
>
> **Fix:** move `fdatasync` to a blocking offload pool and batch it, keeping the loop free to send heartbeats. Do **not** acknowledge a write before it is durable. Then confirm with before-and-after measurements of loop lag and election count.
>
> **Watch the new edge:** if heartbeats no longer depend on the disk, a leader whose disk hangs forever may keep its followers quiet while committing nothing. Treat a long-stuck or failed `fsync` as fatal for that process.

> [!question] 3. Predict a rejoin  
> A healthy cluster is at term 4. Follower E alone is cut off for 3 s, then reconnects. Its timeouts are 150 to 300 ms. What happens, and is safety or liveness affected?

> [!check]- Answer & Why  
> E keeps timing out, and each attempt raises its term. At about 225 ms per attempt, 3 s gives roughly 13 attempts, so E reaches about term 17.
>
> On reconnection, the healthy replicas see term 17, either in E's request or in E's rejection of a term-4 heartbeat. The leader steps down, and a new election happens at a newer term.
>
> This is a spurious election triggered by a replica that was merely isolated. It costs a brief pause (liveness). Safety holds, because a higher term alone does not give E the right to overwrite committed data. The rules that decide who may win come next.

### Retention Anchors

**Core primitives**

- **Heartbeat:** an empty replication message that restarts followers' timers.
- **Candidate:** a replica that timed out, raised its term, saved it and asked for support.
- **Randomized timeout:** a fresh random deadline at every restart.
- **Safety / liveness:** nothing bad happens / something good eventually happens.

**Causal edges**

- Silence past the deadline → suspicion → new term → candidate.
- Timers expiring within $d$ of each other → possible split vote.
- Wider random range → fewer collisions, slightly later first attempt.
- Blocking call on the loop → late heartbeat → spurious election.

**Boundary conditions**

- A timeout never proves a crash.
- A stale-term message never restarts a timer.
- Persist the new term before sending it.
- Elections can finish only when messages get through reliably enough, for long enough, relative to the timeout.
- A heartbeat shows that the heartbeat path works, not that writes are progressing.
