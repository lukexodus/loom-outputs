## Failures That Are Not Clean

### Advance Organizer

In your last design work you turned a product brief into guarantees that a test could prove false. Now you stress those guarantees with failures that are messier than "a node crashed."

Three refreshers:

- **Retries without double effects:** a client reuses one request ID on every retry, so the server applies the operation only once.
- **Winning an election:** a Raft candidate raises its **term** (a numbered leadership period) and needs votes from a majority. A leader that sees a higher term steps down.
- **Falsifiable guarantees:** **safety** says nothing bad happens, and **liveness** says something good eventually happens.

This unit adds four ideas: **gray failure**, **asymmetric partition**, **retry storm**, and **backoff with jitter**.

> [!question] Entry Prediction  
> A three-node Raft group has leader A and followers B and C. Compare two faults:
>
> 1. A's power is cut.
> 2. A's disk slows down so each durable write takes 5 seconds, but A keeps sending heartbeats on time.
>
> Which fault blocks fast writes for longer? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Fault 2, usually by a wide margin.** After a power cut, heartbeats stop, a follower times out, and a new leader takes over, typically within a few election timeouts. With the slow disk, heartbeats keep saying "A is fine," so nobody starts an election. The slowness lasts as long as the disk stays sick.

---

### Intuition to Formalism (Concreteness Fading)

#### Part 1: The leader that is alive but not working

**Worked example.** Assume this particular implementation:

- A sends heartbeats from its own **thread** (an independently running line of execution inside a process).
- A saves each new entry with `fsync` *before* sending it to followers.
- The election timeout is 150 to 300 ms, and the client timeout is 1 s.

| Time | What happens | Why |
| --- | --- | --- |
| 0.00 s | Client sends `x=1`. A starts `fsync`. | The disk is sick, so this will take 5 s. |
| 0.05 s onward | Heartbeats leave A every 50 ms. | Heartbeats need no disk write. |
| same | B and C keep resetting election timers. | Their only test is "did I hear from A?" |
| 1.00 s | Client times out and retries with the same ID. | The client's test is "did my write finish?" |
| 5.00 s | `fsync` returns. A sends the entry. | Replication was waiting behind the disk. |
| about 5.01 s | Entry commits. | B and C are healthy and fast. |

The client concludes A is broken. B and C conclude A is healthy. **Both are reporting what they measured.**

| Observer | Signal it measures | Verdict on A |
| --- | --- | --- |
| Follower | heartbeat arrives | healthy |
| Monitoring tool | process answers a "are you there?" request (a **health check**) | healthy |
| Client | write finishes within 1 s | failed |

**Abstract rule.** A **gray failure** is a component failing at part of its job while some of the signals used to judge it still report it healthy.

> A failure detector detects only failures of the path it actually exercises.

**What property broke?** Safety holds, since no wrong value is returned. "Every write *eventually* commits" also still holds, because 5 s is finite. What breaks is the latency promise. If writes arrive faster than one per 5 s and the disk handles them one at a time, the waiting line grows without limit.

**One fix.** A checks its own *progress*: if writes are waiting and none has committed for too long, it steps down and stays out of elections until its disk recovers. This can misfire when the system is merely busy, causing needless elections, so the threshold matters.

#### Part 2: The node that can talk but cannot hear

An **asymmetric partition** means messages from X to Y are lost while messages from Y to X still arrive.

**Worked example.** Everything sent *into* C is lost. Everything C sends is delivered.

```mermaid
sequenceDiagram
    participant A as A (leader, term 4)
    participant B as B (follower)
    participant C as C (cannot hear)
    A--xC: heartbeat term 4 (lost)
    A->>B: new entries and heartbeats
    B->>A: acknowledgement
    Note over C: election timeout fires, C moves to term 5
    C->>A: RequestVote term 5
    C->>B: RequestVote term 5
    Note over A: sees a higher term and steps down
    Note over A,B: no leader until A or B times out
    A->>B: RequestVote term 6
    B->>A: vote granted
    Note over A: leader again in term 6
    A--xC: heartbeat term 6 (lost)
    Note over C: keeps timing out until its term passes 6, then repeats
```

Follow the causes:

1. C hears no heartbeat, so from its point of view the leader is dead.
2. C raises its term and asks for votes. These messages *do* arrive.
3. A must step down on seeing a higher term, even though A was working.
4. C can never win, because vote replies are messages into C.
5. A or B wins a new election, and C soon disrupts it again.

**Safety holds:** committed entries survive and each term has at most one leader. **Liveness suffers:** writes progress only in the gaps between disruptions, for as long as the fault lasts. One half-deaf follower disturbs two healthy nodes that form a majority.

**One fix: a trial vote** (often called *Pre-Vote*). Before raising its term, a node asks, "Would you vote for me?" Peers say no if they have heard from a leader recently or if the asker's log is stale. The node raises its term only after a majority says yes. C never receives a yes, so its term stays at 4 and A is left alone.

> [!question] Faded Example: the mirror image  
> Now leader **A can send but cannot receive**. B and C are healthy and connected.
>
> 1. Do B or C start an election?
> 2. Can A commit new writes?
> 3. Does the trial vote help? If not, what rule would?

> [!check]- Answer & Why
>
> 1. **No.** A's heartbeats arrive, so their timers keep resetting.
> 2. **No.** Acknowledgements are messages into A, so A never learns that a majority stored an entry.
> 3. **The trial vote does not help**, because nobody is trying to start one. A needs a self-check: *if I have not heard from a majority within an election timeout, step down.* Then heartbeats stop, and B or C can be elected.
>
> This is also a gray failure: A looks healthy to its followers and useless to clients.

*Boundary:* this model treats each direction as a separate pipe. TCP, the usual reliable network connection, needs acknowledgements to flow back, so one-way packet loss often stalls the whole connection. One-way behavior can still arise, for example from a filtering rule that blocks connections in one direction, or a program whose receiving side is stuck while its sending side runs.

#### Part 3: The outage that feeds itself

**Worked example.** A server handles 100 requests per second. Clients create 80 *new* requests per second. For seconds 1 to 5, something slows the server to 50 per second (the **trigger**). Then it fully recovers.

The toy model:

- Requests wait in a queue.
- If more than one second of work is waiting, every attempt arriving that second times out.
- A timed-out attempt is retried the next second.
- The server still processes abandoned attempts, because it cannot tell that the client left.

Run this as `storm.py` with `python storm.py`:

```python
def run(max_attempts, retry_limit=None):
    queue = 0
    failed = []                      # attempt numbers that timed out last second
    print("run:", max_attempts, retry_limit)
    for t in range(1, 13):
        capacity = 50 if t <= 5 else 100
        retries = [n + 1 for n in failed if n < max_attempts]
        if retry_limit is not None:
            retries = retries[:retry_limit]
        arrivals = [1] * 80 + retries
        queue = max(0, queue + len(arrivals) - capacity)
        timed_out = queue > capacity
        failed = arrivals if timed_out else []
        print(t, capacity, len(arrivals), queue, "FAIL" if timed_out else "ok")

run(max_attempts=1)                  # never retry
run(max_attempts=4)                  # up to 3 retries each
run(max_attempts=4, retry_limit=8)   # also at most 8 retries per second in total
```

Each cell below shows **arrivals / queue length**. ❌ means that second's attempts timed out.

| Second | Capacity | No retries | 4 attempts | 4 attempts, at most 8 retries/s |
| --- | --- | --- | --- | --- |
| 1 | 50 | 80 / 30 | 80 / 30 | 80 / 30 |
| 2 | 50 | 80 / 60 ❌ | 80 / 60 ❌ | 80 / 60 ❌ |
| 3 | 50 | 80 / 90 ❌ | 160 / 170 ❌ | 88 / 98 ❌ |
| 5 | 50 | 80 / 150 ❌ | 320 / 630 ❌ | 88 / 174 ❌ |
| 6 | **100** | 80 / 130 ❌ | 320 / 850 ❌ | 88 / 162 ❌ |
| 8 | 100 | 80 / 90 ✅ | 320 / 1290 ❌ | 88 / 138 ❌ |
| 12 | 100 | 80 / 10 ✅ | 320 / 2170 ❌ | 88 / 90 ✅ |

Read the middle column. The trigger ended after second 5, yet the queue keeps growing by 220 every second.

```mermaid
flowchart LR
    T["Trigger: server slows"] --> Q["Queue grows"]
    Q --> W["Waits exceed client timeout"]
    W --> R["Clients retry"]
    R --> Q
    W --> U["Server spends capacity on abandoned work"]
    U --> R
```

A **retry storm** is this loop: timeouts create retries, retries add load, and load creates more timeouts.

**Abstract rule.** Let $\lambda$ be new requests per second, $a$ the attempts each makes when everything fails, and $C$ the capacity.

- If $\lambda a < C$, the queue must drain once capacity returns.
- Otherwise, a large enough trigger can trap the system.

Here $80 \times 4 = 320 > 100$. In normal operation the server looks fine with 20% spare capacity, but the trap is already there.

The limit column works because arrivals are at most $80 + 8 = 88 < 100$. The "no retries" column also recovers, but users whose attempts failed simply got errors.

> [!question] Faded Example: size the retry limit  
> Now $\lambda = 60$, $C = 100$, and each request may make 3 attempts.
>
> 1. Can a trigger trap this system?
> 2. You limit retries to 20 per second. When capacity returns, the queue holds 400. Assume timeouts continue until the queue is 100 or less. How long until then?

> [!check]- Answer & Why
>
> 1. **Yes.** $60 \times 3 = 180 > 100$.
> 2. Arrivals are $60 + 20 = 80$, so the queue shrinks by $100 - 80 = 20$ per second. It must lose $400 - 100 = 300$, which takes **15 seconds**. Recovery speed comes from the gap between capacity and arrivals.

#### Part 4: Spreading retries out

**Backoff** means waiting longer after each failed attempt, usually doubling. **Jitter** means choosing the actual wait at random inside that window:

$$
\text{wait before retry } k = \text{random}\big(0,\ \min(\text{max wait},\ \text{base} \times 2^{k-1})\big)
$$

**Worked example.** A brief network glitch fails 400 clients at the same instant, time 0. The server accepts 100 per second and instantly rejects the excess. Clients back off 1, 2, 4, then 8 s with **no jitter**.

| Time of wave | Arrive | Succeed | Rejected | Why the next wave is together |
| --- | --- | --- | --- | --- |
| 1 s | 400 | 100 | 300 | all wait exactly 2 s |
| 3 s | 300 | 100 | 200 | all wait exactly 4 s |
| 7 s | 200 | 100 | 100 | all wait exactly 8 s |
| 15 s | 100 | 100 | 0 | done |

That is 1,000 attempts for 400 requests, with the server idle between waves. Backoff moved the crowd later but kept it a crowd.

> [!question] Faded Example: add jitter  
> Each client now picks its first retry time uniformly at random between 0 and $W$ seconds.
>
> 1. What $W$ makes the *average* arrival rate no more than 100 per second?
> 2. Does that guarantee nobody is rejected?

> [!check]- Answer & Why
>
> 1. $400 / W \le 100$, so $W \ge 4$ seconds.
> 2. **No.** Random choices cluster, so some seconds get more than 100 and others fewer. Jitter removes the single giant spike but promises nothing about each second. A window of only 1 s would still deliver all 400 within one second.

---

### First-Principles Mechanism & Misconceptions

#### Why these failures are hard

No node can look inside another. It sees only which messages arrive, and when. Each verdict of "up" or "down" is a **guess from one vantage point**, using one kind of message. Different paths can fail separately, so different observers can reach different verdicts and each be reasonable.

#### Misconception 1: "A node is up or down, and everyone agrees which"

> [!question] Predict  
> A monitoring tool gets an instant health-check reply from A. May you conclude that clients can write through A?

> [!check]- Answer & Why  
> **Refute:** No. In Part 1 the health check succeeds while writes take 5 s. In Part 2, A and B can receive from C, while C receives nothing from them.
>
> **Repair:** Say "X observes Y failing at operation Z," not "Y is down." Then ask whether your detector tests Z.

#### Misconception 2: "Retrying harder helps a struggling service recover"

> [!question] Predict  
> During the outage in Part 3, an operator raises attempts per request from 4 to 8. What happens to the long-run arrival rate if everything is still failing?

> [!check]- Answer & Why  
> **Refute:** It rises from 320 to $80 \times 8 = 640$ per second against a capacity of 100. The queue grows faster.
>
> **Repair:** A retry is extra demand. It helps only when there is spare capacity to serve it.

#### When retries do help, and what backoff cannot do

| Situation | Effect of retrying |
| --- | --- |
| Rare, **independent** message loss with spare capacity | Very helpful. With a 0.01 failure chance, two attempts both fail with chance $0.01^2 = 0.0001$. |
| Failure **caused by load** | Harmful. Attempts are not independent of each other, and each one worsens the odds. |

Backoff with jitter changes **when** retries arrive, not **how many**. If failures persist long enough for the delayed retries to land, a request allowed 4 attempts still makes 4, and arrivals still climb toward 320 per second. You also need a limit on total retry volume. A server that rejects excess work quickly, instead of queueing it forever, also avoids spending capacity on abandoned requests.

*Boundaries of the toy model:* real timeouts do not fail a whole second at once, real queues have finite size, and real attempts differ in cost. Use the model to predict the *direction* and the loop, not exact recovery times.

---

### Contrasting Cases

| Case | What observers see | Result | Which idea? |
| --- | --- | --- | --- |
| Leader loses power | Everyone who expects heartbeats stops getting them | Election, then recovery | **Non-example:** a clean crash |
| Leader's disk is slow | Heartbeats fine, writes slow | No election, long slowdown | Gray failure |
| One follower of three is slow | Writes stay fast, since leader plus the other follower form a majority | Hidden until the healthy follower fails | Gray failure, currently masked |
| All inbound messages to C are lost | C thinks the leader died, but the leader hears C | Repeated elections | Asymmetric partition |
| C is cut off in both directions | C cannot disturb anyone during the cut | A and B continue (C's raised term can depose the leader after healing) | **Non-example:** a symmetric partition |
| One packet lost, one retry succeeds | A small delay | No feedback | **Non-example:** a healthy retry |
| Timeouts produce retries that produce timeouts | Load stays high after the trigger ends | Self-sustaining outage | Retry storm |

> [!question] Contrast check: half-connected, not one-way  
> The link between leader A and follower C is cut in **both** directions. B still talks to both. C's log is up to date because no writes have occurred. With plain Raft, can C disrupt A? What must B do in a trial vote to prevent it?

> [!check]- Answer & Why  
> **Yes, C can disrupt A.** C times out, raises its term, and reaches B. B adopts the higher term and may vote for C, which then wins with 2 of 3. A learns of the new term through B and steps down. A may later repeat the same move against C, so leadership can bounce.
>
> In a trial vote, B must answer **no because it has recently heard from a live leader**. Checking C's log alone is not enough, since C's log is current. This is not an asymmetric partition, since each broken direction is matched by the other, but connectivity is still uneven: B reaches two peers while A and C do not reach each other.

---

### Exit Check (Unassisted Production)

Answer each without scrolling back.

> [!question] 1. Mechanism recall  
> Explain to a new teammate why an overload can continue after its original cause is fixed. Name each link in the loop and the condition on $\lambda$, $a$, and $C$.

> [!check]- Answer & Why  
> The trigger builds a queue. Waits exceed the client timeout. Clients retry, and the server still spends capacity on abandoned attempts. Arrivals stay above capacity, so the queue keeps growing. The loop now supplies its own cause. It can persist only if $\lambda a \ge C$ (at equality the backlog does not drain). It also needs a trigger large enough to start the timeouts.

> [!question] 2. Discrimination  
> Name the problem and one fitting response for each:
>
> - (a) A storage node answers health checks, but 60% of its reads fail.
> - (b) Messages from X to Y arrive, but messages from Y to X do not.
> - (c) Thousands of clients retry at exactly the same instants.
> - (d) Retries are evenly spread, yet total arrivals remain triple the capacity.

> [!check]- Answer & Why
>
> - (a) **Gray failure.** Test real reads and act on their failure rate. A health check that never reads data cannot see this.
> - (b) **Asymmetric partition.** Require evidence of two-way contact before trusting or disrupting leadership.
> - (c) **Synchronized retries.** Add jitter with a wide enough window.
> - (d) **Too much retry volume.** Limit attempts or total retries, or reject excess work early. More jitter cannot reduce the count.

> [!question] 3. Novel transfer  
> A checkout request goes gateway → order service → database. **Each of those three steps** makes up to 3 attempts when a call fails. The database is overloaded.
>
> 1. What is the worst-case number of database attempts for one user click?
> 2. Every attempt carries the same request ID. What does that protect, and what does it not protect?
> 3. Propose a retry policy.

> [!check]- Answer & Why
>
> 1. $3 \times 3 \times 3 = 27$. Retries **multiply** across layers, because each outer attempt restarts all inner ones.
> 2. It protects **safety**: with durable deduplication at the point where the effect happens, the order is applied once. It does not protect **capacity**: duplicates still occupy queue space and processing time.
> 3. A sound answer: retry at **one layer only**, use backoff with jitter, limit retries to a small share of new requests, and have the database reject excess work quickly. The layer you choose must keep the same request ID across its attempts.

> [!question] 4. Defend a design  
> A reviewer says: "Your group detects failure with heartbeats, so any bad leader will be replaced." Give a concrete counterexample, a change to the design, and one way that change can go wrong.

> [!check]- Answer & Why  
> **Counterexample:** a leader whose disk takes 5 s per write, with a heartbeat thread that still runs on time. Or a leader that can send but not receive. In both, followers stay quiet while writes stall.
>
> **Change:** the leader steps down if it has waiting writes without commit progress, or has not heard from a majority recently. A disk-sick node should also not campaign.
>
> **How it can go wrong:** under heavy load, healthy leaders may cross the threshold. Elections then pause writes, clients retry, and load rises further. Choose thresholds well above normal slow periods and test them under load.

> [!question] 5. Spiral link: timeouts and terms  
> C has not heard from the leader for a full election timeout. What does C actually *know*? Why does a rising term number *not* prove that the previous leader crashed?

> [!check]- Answer & Why  
> C knows only that **no leader message reached it in time**. The leader may be dead, slow, or unable to reach C. A higher term proves only that some node **started** an election. It does not even prove anyone won. This is the slow-or-dead timeout problem appearing inside Raft.

---

### Retention Anchors

**Primitives**

- **Gray failure:** it looks healthy on some signals while failing at real work.
- **Asymmetric partition:** one direction fails and the other works.
- **Retry storm:** retries sustain the overload that causes them.
- **Backoff with jitter:** wait longer each time, by a random amount.

**Causal edges**

- Heartbeat path healthy + work path slow → no election → writes stay slow.
- Node cannot hear → times out → raises term → healthy leader steps down.
- Leader cannot hear → followers stay quiet + no acknowledgements → writes stall.
- Timeout → retry → more load → more timeouts.
- $\lambda a < C$ → backlog drains after the trigger.
- Jitter → smaller spikes. Retry limit → less total load.

**Refuted beliefs**

- ~~Everyone agrees whether a node is up.~~ Verdicts depend on who observes and what they test.
- ~~Retrying harder helps recovery.~~ Under overload, it adds the demand that prevents recovery.
- ~~Safe retries are free retries.~~ Deduplication stops double effects, not extra load.
