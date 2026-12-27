## One Durable Vote per Term

### Advance Organizer

**Goal.** Write the code that decides whether a node gives its vote, and the code that counts votes, so that **no term ever has two leaders**, even when nodes crash and restart.

**What you already have:**

- **Quorum majority intersection:** any two majorities of the same cluster share at least one node.
- **ch08.it08, Persist Before You Reply:** state that a reply depends on must be durable before the reply leaves.
- **ch09.it02, Heartbeats and Randomized Election Timeouts:** a follower that hears no leader for a randomized interval raises the term and becomes a candidate.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Vote grant rule** | The test a node applies before saying yes to a candidate |
| **Persisted voted-for field** | A record on disk of *which* candidate got this node's vote in the current term |
| **Majority election** | A candidate leads only after more than half of *all configured nodes* vote for it |

**When this applies:** whenever a group of processes must agree that at most one of them is in charge during each numbered period. The code assumes C, nodes that can stop and restart, and nodes that do not deliberately lie.

---

> [!question] Entry Prediction  
> Nodes A, B and C are all at term 4 with identical logs. The network link between A and C is down.
>
> 1. A times out, starts term 5 and asks B for a vote.
> 2. B saves `term = 5` to disk, remembers "I voted for A" **in memory only**, and says yes.
> 3. B crashes and restarts.
> 4. C, which heard nothing from A, times out, starts term 5 and asks B for a vote.
>
> B kept the term on disk. Is that enough to stop it from voting for C?

> [!check]- Answer & Why  
> **No.** C's request carries term 5, which is not older than B's term 5, so it passes the stale-message check. B's memory of voting for A is gone, so B sees itself as not having voted and says yes.
>
> A has votes from {A, B} and C has votes from {C, B}. Both are majorities, so term 5 has two leaders. The term number says *which election* this is. It does not say *how B voted in it*.

---

### Conceptual Why + Worked Example

#### The damage, traced

```mermaid
sequenceDiagram
    participant A
    participant B
    participant C
    Note over A,C: All at term 4 with 6 log entries. Link A to C is down
    A->>B: RequestVote term 5
    Note over B: term 5 saved to disk<br/>vote for A kept in RAM only
    B-->>A: yes
    Note over A: 2 of 3, leader of term 5
    Note over B: crash and restart<br/>term 5, voted for nobody
    C->>B: RequestVote term 5
    B-->>C: yes
    Note over C: 2 of 3, leader of term 5
    A->>B: index 7, term 5, x=1
    B-->>A: success
    C->>B: index 7, term 5, x=2
    Note over B: already has index 7 at term 5<br/>so it keeps x=1
    B-->>C: success
```

Follow the last four messages. B's append handler compares **index and term tag**. When C sends index 7 with term 5, B already holds an entry with that exact label, treats the message as a duplicate and reports success.

A now counts x=1 as stored on a majority. C counts x=2 as stored on a majority. Each tells its own client "committed", but log position 7 holds **different commands on different replicas**. This is split-brain: divergent acknowledged writes, with no error logged anywhere.

#### Why majorities alone did not save us

Majority intersection guarantees that the two elections **share a voter**. It does not guarantee that the shared voter **remembers**. B was the only witness to both elections, and the restart erased its testimony.

The invariant we need is:

$$
\text{for each (voter, term): at most one candidate ever receives a yes}
$$

With that invariant, two leaders in term $T$ would need two majorities. Those majorities share a node, and that node would have had to say yes twice in term $T$, which is impossible.

#### "Elections are rare, so memory is fine"

This reasoning fails twice:

- **Safety is about every possible schedule, not the usual one.** Elections happen when something is already wrong: a crash, a partition, a stalled process. A restart loop or a rolling deploy can easily put a voter's restart inside an election.
- **Rarity makes durability cheap.** You pay for the disk sync when the term or vote changes, not on every client request.

#### The procedure

| Step | Action | Why |
| --- | --- | --- |
| 1 | Request term older than mine: answer no, include my term | The sender learns it is behind |
| 2 | Request term newer: adopt it, clear my vote, become follower | A new term is a new election, and an old leader must stop leading |
| 3 | **Grant** only if I have voted for nobody, or for this same candidate | One choice per term. A resent request gets the same answer |
| 4 | If term or vote changed, make **both** durable | A restart must not erase the promise |
| 5 | If granting, reset my election timer | Give the candidate time to win |
| 6 | Only now send the reply | The reply is the promise |

Step 3 is why the field stores an **identity**, not a yes/no flag. If the reply is lost and the candidate resends, a flag can only say "I already voted". The identity lets the voter say "yes, for you".

#### Worked code: the state and its storage

This reuses the durability path from **ch07.it02**: write a temporary file, sync it, rename it, then sync the directory. `write_all` and `read_all` are your loops for partial I/O (returning 0 on full success), and `checksum32` is your WAL's CRC.

```c
#include <errno.h>
#include <fcntl.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#define NONE UINT32_MAX                 /* "voted for nobody this term" */

typedef enum { FOLLOWER, CANDIDATE, LEADER } Role;

typedef struct {
    uint32_t id, cluster_size;          /* ids are 0..cluster_size-1, max 64 */
    int      dirfd;                     /* open data directory */
    uint64_t term;                      /* persisted */
    uint32_t voted_for;                 /* persisted */
    Role     role;                      /* volatile */
    uint64_t votes;                     /* volatile: one bit per voter */
} Node;

/* Returns only once the record is durable. Any failure stops the process. */
static void save_vote(int dirfd, uint64_t term, uint32_t voted_for)
{
    unsigned char rec[16];              /* term and vote in ONE record */
    memcpy(rec,     &term,      8);
    memcpy(rec + 8, &voted_for, 4);
    uint32_t crc = checksum32(rec, 12);
    memcpy(rec + 12, &crc, 4);

    int fd = openat(dirfd, "vote.tmp", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0 ||
        write_all(fd, rec, sizeof rec) != 0 ||
        fsync(fd) != 0 ||               /* contents durable */
        close(fd) != 0 ||
        renameat(dirfd, "vote.tmp", dirfd, "vote") != 0 || /* atomic swap */
        fsync(dirfd) != 0)              /* new name durable */
        abort();
}

/* Run once at startup, before handling any message. */
static void load_vote(Node *n)
{
    unsigned char rec[16];
    uint32_t crc;
    int fd = openat(n->dirfd, "vote", O_RDONLY);
    if (fd < 0) {
        if (errno != ENOENT) abort();   /* unreadable != never voted */
        n->term = 0;                    /* treated as first boot */
        n->voted_for = NONE;
        return;
    }
    if (read_all(fd, rec, sizeof rec) != 0) abort();
    memcpy(&crc, rec + 12, 4);
    if (crc != checksum32(rec, 12)) abort();   /* never guess a vote */
    memcpy(&n->term, rec, 8);
    memcpy(&n->voted_for, rec + 8, 4);
    close(fd);
    /* A crash may have hit between rename and directory sync. */
    if (fsync(n->dirfd) != 0) abort();
}
```

Term and vote share one record so that a crash can never pair a new vote with an old term. That mixed state could overwrite the vote you really cast in the old term.

#### Worked code: the vote handler

```c
typedef struct { uint64_t term; uint32_t candidate; } VoteRequest;
typedef struct { uint64_t term; uint32_t voter; int granted; } VoteReply;

VoteReply on_request_vote(Node *n, VoteRequest rq)
{
    uint64_t term  = n->term;           /* decide on copies first */
    uint32_t voted = n->voted_for;

    if (rq.term < term)                                   /* step 1 */
        return (VoteReply){ term, n->id, 0 };

    if (rq.term > term) {                                 /* step 2 */
        term    = rq.term;
        voted   = NONE;
        n->role = FOLLOWER;
    }

    int grant = (voted == NONE || voted == rq.candidate); /* step 3 */
    if (grant)
        voted = rq.candidate;

    if (term != n->term || voted != n->voted_for) {       /* step 4 */
        save_vote(n->dirfd, term, voted);
        n->term = term;                 /* publish only after durable */
        n->voted_for = voted;
    }
    if (grant)
        reset_election_timer(n);                          /* step 5 */

    return (VoteReply){ term, n->id, grant };             /* step 6 */
}
```

**One condition the code relies on:** everything that reads or changes `term` and `voted_for` runs one at a time, on a single event-loop thread or under one mutex held across the whole handler. Otherwise two threads can both read `NONE` and both say yes. This is the read-modify-write race again.

#### Check the kill points

| Crash happens | After restart, disk holds | Was yes sent? | Why it is safe |
| --- | --- | --- | --- |
| Before rename | Old record | No | No promise was made |
| After rename, before directory sync | Old or new | No | No promise was made, and startup sync pins what was loaded |
| After directory sync, before send | New | No | A resend from the same candidate gets yes |
| After send | New | Yes | A different candidate gets no |

---

### Faded Example

Now the **candidate** side. A candidate is also a voter: it votes for itself, and that vote needs the same protection. Fill the five blanks.

> [!question] Complete the election
>
> 
>
```c
void start_election(Node *n)
{
    uint64_t term = n->term + 1;
    /* (1) ________ */
    n->term      = term;
    n->voted_for = n->id;
    n->role      = CANDIDATE;
    n->votes     = /* (2) ________ */;
    reset_election_timer(n);
    broadcast_request_vote(n, (VoteRequest){ term, n->id });
}

void on_vote_reply(Node *n, VoteReply r)
{
    if (r.term > n->term) {
        /* (3) ________ */
        return;
    }
    if (n->role != CANDIDATE || /* (4) ________ */ || !r.granted)
        return;
    n->votes |= UINT64_C(1) << r.voter;
    if (/* (5) ________ */)
        become_leader(n);          /* sets role = LEADER */
}
```

> [!check]- Answer & Why  
> **(1)** `save_vote(n->dirfd, term, n->id);`  
> The request is a message that depends on your self-vote. Without the save, you could restart and give the same term's vote to someone else.
>
> **(2)** `UINT64_C(1) << n->id`  
> Your own vote counts toward the majority. Assigning (not OR-ing) also discards votes from earlier elections.
>
> **(3)**
>
> 
>
```c
save_vote(n->dirfd, r.term, NONE);
n->term = r.term;
n->voted_for = NONE;
n->role = FOLLOWER;
```
>
> Someone is in a newer term, so this election is over for you.
>
> **(4)** `r.term != n->term`  
> A delayed yes from an earlier election must not count in this one.
>
> **(5)** `(uint32_t)__builtin_popcountll(n->votes) >= n->cluster_size / 2 + 1`  
> `__builtin_popcountll` (GCC and Clang) counts the set bits. A bitmask counts each voter **once**, even if its reply arrives twice. A plain `count++` would not.

| Configured nodes | Votes needed | Nodes that can be down while still electing |
| --- | --- | --- |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Storage reports a sync as done but loses it on power failure | The vote can vanish despite correct code | Use storage that honors flushes, since software checks cannot see the lie |
| Data directory wiped, node rejoins under the same id | Same amnesia as the RAM-only vote, and `ENOENT` looks like first boot | Do not rejoin it as a voter. Require an explicit one-time initialization instead of creating state silently |
| Majority computed from *reachable* nodes | Each side of a partition can elect a leader | Always use the configured cluster size |
| `save_vote` runs on the event loop | A slow sync delays heartbeats and other messages | Measure it against the election timeout |
| `save_vote` moved to a blocking pool | Other messages can change term or vote mid-save, even with async syntax | Hold all term and vote changes until completion |
| Votes split, or no majority is reachable | No leader for that term | Randomized timeouts allow another attempt. Progress suffers, safety holds |

**Two leaders in *different* terms can briefly coexist.** A cut-off leader of term 5 may still believe it leads while term 6 has a new one. It cannot commit new entries, because any majority it needs includes a node at term 6 that rejects it. The violation this unit prevents is two leaders in the **same** term.

**This handler is not yet complete for real use.** It gives one leader per term, but never asks whether the candidate's log is good enough to lead. That extra condition on step 3 is the subject of ch09.it04, The Up-to-Date Log Restriction.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: repair this handler  
> A teammate wrote this. Find every defect, say whether it threatens **safety** (something wrong happens) or **liveness** (progress stalls), then rewrite it without looking back.
>
> 
>
```c
void on_request_vote(Node *n, VoteRequest rq)
{
    if (rq.term > n->term) {
        n->term = rq.term;
        n->has_voted = 0;
    }
    if (rq.term == n->term && !n->has_voted) {
        n->has_voted = 1;
        send_reply(rq.candidate, (VoteReply){ n->term, n->id, 1 });
        write_state_file(n);      /* plain write(), no sync */
    }
}
```

> [!check]- Answer & Why
>
| Defect | Kind | Exposing schedule |
| --- | --- | --- |
| Reply sent before the save | Safety | Send yes, crash, restart, vote again |
| No sync or atomic replace | Safety | Power loss drops or tears the record |
| No step down on a higher term | Safety | A leader of term 5 votes in term 6, keeps acting as leader under term 6, and the candidate also wins term 6 |
| Flag instead of candidate identity | Liveness | The yes is lost, and the resent request gets nothing |
| No reply when saying no | Liveness | A sender that is behind does not learn the newer term |
| No election timer reset on granting | Liveness | The voter starts a competing election right after voting |
>
> The rewrite is the six-step handler above. Check yours for this order: **compare term, step down, test identity, persist both fields, reset timer, reply.**

> [!question] Transfer: the database witness  
> Two database servers, D1 and D2, use a small third process, the witness, to choose a primary. Each numbered epoch needs 2 of the 3 votes. The witness saves epoch and vote with the correct write, sync, rename, directory-sync sequence. Its files live in a container filesystem that is **discarded when the container is replaced**, and it starts fresh if the file is missing. The D1 to D2 link is down.
>
> Can one epoch get two primaries? Give the schedule and the fix.

> [!check]- Answer & Why  
> **Yes.**
>
> 1. D1 starts epoch 8, the witness grants it, and D1 becomes primary.
> 2. The witness container is replaced. Its file disappears.
> 3. D2, having heard nothing from D1, starts epoch 8.
> 4. The witness sees no record, starts at epoch 0, adopts 8 and grants D2.
>
> Every sync worked, but on storage whose lifetime was shorter than the promise. **Fix:** keep the record on storage that survives container replacement. Create the initial record in a deliberate one-time setup step, and have normal startup stop if the record is missing. The guarantee to check is not "did I call `fsync`?" but "will the next instance that uses this identity read this vote?"

---

### Retention Anchors

**Decision triggers**

- About to send a yes, or ask for votes? Ask: *is the fact behind this message durable?*
- See a higher term in any message? Adopt it, clear the vote, step down.
- See a node starting with no saved state? Ask: *is it truly new, or has it forgotten?*

**Invariants**

- One voter, one term, at most one candidate, **across restarts**.
- Leader means yes votes from more than half of the configured nodes, each counted once, all for the current term.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "Elections are rare, memory is fine" | Elections occur during failures, and one badly timed restart is enough |
| "I persisted the term, so I am covered" | The term does not record whom you chose |
| "A boolean is enough" | It cannot safely say yes again to the same candidate |
| "Majorities overlap, so we are safe" | The overlapping node must also remember |
