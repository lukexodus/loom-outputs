## Reads That Go Back in Time

**Two refreshers**

- **Happens-before (ch02.it03):** write $a \to b$ means $a$ could have influenced $b$, for example because $b$'s author saw $a$ before writing.
- **Read-your-writes (ch03.it03):** after you write something, your own later reads include it, even though some followers lag behind.

### Advance Organizer

With asynchronous replication, each follower is a copy of the leader **as it was a little while ago**, and different followers can be behind by different amounts. The last unit fixed one symptom, "my own write is missing". This unit fixes two more.

| Symptom | What the user says | Guarantee that forbids it |
| --- | --- | --- |
| My write is missing | "I posted it. Where is it?" | read-your-writes (last unit) |
| Data disappears | "It was there a second ago!" | **monotonic reads** (new) |
| Effect shows without its cause | "Why is there an answer to no question?" | **consistent-prefix reads** (new) |

Words used throughout:

- A **session** is one reader's sequence of requests, for example one phone using the app.
- A **view** is everything shown on one page load. Building it may take several reads.
- A follower's **applied position** is the number of the last log entry it has applied to its data.
- A **prefix** is the first $k$ items of a list, with no gaps. In Python, `log[:k]`.

This unit assumes each log has one leader that stays in place and never loses entries. The next unit removes that assumption.

> [!question] Entry Prediction  
> An app reads from asynchronous followers and already guarantees read-your-writes. Cara only reads. She posts nothing. Nothing crashes, the network never partitions, and nothing is deleted.
>
> 1. Can a comment she has already seen vanish when she refreshes?
> 2. If every follower applies its log strictly in order, can her page show an answer without its question?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why  
> **Both are yes.** (1) Her refresh can reach a follower that is further behind than the first one. (2) Applying in order protects the contents of *one* follower from *one* log. A page assembled from several reads or several logs can still mix an old part with a new part. Read-your-writes does not help, because Cara wrote nothing.

### Intuition to Formalism

#### Concrete trace 1: the comment that disappears

The leader's log for a flight's comment page has two entries: (1) Ana: "Flight is delayed", (2) Ben: "New gate is B7". Follower 1 has applied both. Follower 2 has applied only entry 1. A load balancer (a program that picks which server handles each request) sends Cara to either one.

```mermaid
sequenceDiagram
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    participant C as Cara
    L->>F1: entry 1 (Ana)
    L->>F2: entry 1 (Ana)
    L->>F1: entry 2 (Ben)
    C->>F1: read
    F1-->>C: Ana, Ben (position 2)
    C->>F2: refresh
    F2-->>C: Ana only (position 1)
    Note over C: Ben's comment has vanished
    L->>F2: entry 2 arrives late
```

Each reply was a true state of the data at some time. The **sequence** of replies is what is wrong: Cara moved from position 2 back to position 1. She may now walk to the old gate.

#### Concrete trace 2: the answer before the question

The app has grown, so messages are split into two **groups**. Each group has its own leader, followers and log. The group is chosen by `stable_hash(author) % 2`. Ana's messages land in group A and Ben's in group B. Each message still has exactly one leader.

```mermaid
sequenceDiagram
    participant LA as Leader A
    participant FA as Follower A
    participant B as Ben
    participant LB as Leader B
    participant FB as Follower B
    participant C as Cara
    Note over LA: Ana posts "When is boarding?" (A1)
    B->>LA: read
    LA-->>B: "When is boarding?"
    B->>LB: post "At 14:30" (B1)
    LB->>FB: B1 arrives quickly
    C->>FB: read group B
    FB-->>C: "At 14:30"
    C->>FA: read group A
    FA-->>C: nothing yet
    LA->>FA: A1 arrives late
```

Ana's question happens-before Ben's answer. Cara sees the answer alone. The two logs travel independently, and neither log records that B1 depends on A1.

#### The same failures as positions

| Trace | What Cara got | What is wrong |
| --- | --- | --- |
| 1 | position 2, then position 1 | a later view is **older** than an earlier one |
| 2 | log A at position 0, log B at position 1 | one view holds an effect whose cause lies **beyond** the position shown |

#### The abstract rules

**Monotonic reads.** Within one session, later reads never reflect an older state than earlier reads. For one log, if $p(r)$ is the position that served read $r$:

$$
r_i \text{ before } r_j \;\Rightarrow\; p(r_i) \le p(r_j)
$$

With several logs, this must hold for each log separately.

**Consistent-prefix reads.** A view never shows a write while omitting something that happened-before it:

$$
a \to b \ \text{ and } \ b \in \text{view} \;\Rightarrow\; a \in \text{view}
$$

Here "$a \in$ view" means the view reflects $a$, or a later write that replaced it. This applies to data the page is meant to show. Concurrent writes may appear in either order, or one without the other.

Both are **safety** properties: each violation is visible after a finite trace, and later updates cannot undo what the user saw.

### First-Principles Mechanism & Misconceptions

#### Why it happens

Replication lag differs **per follower** and **per log**. A single follower that applies one log in order always holds `apply(log[:k])`, a real past state. Trouble starts when a reader stitches together observations taken at different values of $k$:

- **Across time** (one view, then the next): data can disappear.
- **Across sources** (two logs, or two reads for one page): an effect can appear without its cause.

So a fix must either keep the reader on one source, or make the reader **remember how far it has seen** and refuse anything behind that.

#### Worked example: a position token for monotonic reads

A **token** is a small note the client keeps and sends with requests. Here it holds the highest log position the session has seen.

```python
def read(session, key, replicas):   # replicas: any order, includes the leader
    for r in replicas:
        value, applied = r.snapshot(key)     # both taken at the same instant
        if applied >= session["seen"]:       # not older than what I saw
            session["seen"] = applied        # raise the bar
            return value
    raise TimeoutError("no replica is fresh enough, retry later")
```

A **snapshot** is the data as it stood at one position. Why each step matters:

1. `value` and `applied` are taken together. If the position were read first and the value second, the value could be newer than the recorded position, and the token would be too low.
2. The `>=` test rejects any replica that would take the session backward.
3. Updating `seen` protects the **next** read.
4. The error keeps the promise when no suitable replica is reachable. It gives up an answer so as not to give a backward one.

Run it on trace 1, with the refresh trying Follower 2 first:

| Step | Replica | `applied` | `seen` before | Accepted? | `seen` after |
| --- | --- | --- | --- | --- | --- |
| first read | F1 | 2 | 0 | yes, Ana and Ben | 2 |
| refresh | F2 | 1 | 2 | **no** | 2 |
| next in list | F1 | 2 | 2 | yes, Ana and Ben | 2 |

If writes also raise `seen` to the new entry's position, the same token gives read-your-writes too.

**A simpler alternative: sticky routing.** Send each user to the same follower every time, with `stable_hash(user_id) % n`. One follower applying in order does not go backward. The promise lasts only while the user stays there. If that follower dies, or $n$ changes, the user may land on an older one. Going from 3 to 4 followers reassigns about three quarters of users.

#### Faded example: tracking causes across two logs

Trace 2 needs more than one number. Keep one position **per log**, as a dictionary such as `{"A": 1, "B": 0}`. This resembles a vector timestamp. Each message carries a copy of what its author had seen, called its **dependencies**.

```python
def post(session, log_id, text, leaders):
    deps = dict(session["seen"])              # copy of what the author saw
    pos = leaders[log_id].append(text, deps)  # returns the new position
    session["seen"][log_id] = pos

def can_show(msg, applied):   # applied: positions of the snapshots on this page
    return all(________ for log_id, need in msg["deps"].items())      # blank 1

def mark_shown(session, msg):
    items = list(msg["deps"].items()) + [(msg["log"], msg["pos"])]
    for log_id, pos in items:
        session["seen"][log_id] = ________                            # blank 2
```

> [!question] Fill both blanks, then trace Cara  
> Ben has seen Ana's question, so his `seen` is `{"A": 1}` when he posts. Cara's page uses a group A snapshot at position 0 and a group B snapshot at position 1. What does `can_show` return for Ben's answer, and what should the app do next?

> [!check]- Answer & Why  
> Blank 1: `applied.get(log_id, 0) >= need`. **Every** dependency must be present, so each log is checked separately.
>
> Blank 2: `max(session["seen"].get(log_id, 0), pos)`. This is the element-wise merge on receive. It never lowers an entry, and anything Cara posts later inherits these causes.
>
> Trace: Ben's answer has `deps = {"A": 1}`. Cara has $0 \ge 1$, which is false, so `can_show` returns **False**. The app either fetches a group A snapshot at position 1 or later (from another follower or the leader) and checks again, or holds the answer back. Showing it anyway would break consistent-prefix. Replica reads must also require `applied >= seen` for their log, which preserves monotonic reads.

#### Misconception 1: "Read-your-writes gives us ordering"

> [!question] Predict  
> Cara's comment is entry 3, so her read-your-writes token says "at least 3". Dan's comment is entry 4. She reads from a follower at position 5, then from one at position 3. The token rises only when she writes. What can go wrong?

> [!check]- Answer & Why  
> **Refute:** the first view shows Cara's and Dan's comments. The position 3 follower passes the token test ($3 \ge 3$), shows Cara's own comment, and **loses Dan's**. Read-your-writes holds while monotonic reads fails.
>
> **Repair:** raise the token on reads as well as writes. After the first view it becomes 5, and the position 3 follower is rejected.
>
> **Why the belief is tempting:** both guarantees can use the same token. But they protect different things: *what I wrote* versus *what I have seen*.

#### Misconception 2: "Followers apply in order, so readers see causes first"

**Predict:** if this were true, pinning Cara to one follower in each group would fix trace 2. **Refute:** pin her to exactly the two followers in that trace. Follower B is current, Follower A lags, and the answer still appears alone. **Repair:** either put related messages in the **same log** or track dependencies across logs.

For the first repair, choose the group with `stable_hash(conversation_id) % 2`. A question and its answer then share a log. You must still build the view from one snapshot, and you must know in advance which writes are related.

#### None of the three implies another

| Holds | Fails | Counterexample |
| --- | --- | --- |
| read-your-writes | monotonic | Dan's comment vanishes (Misconception 1) |
| monotonic | read-your-writes | Pinned to a lagging follower: never goes back, but omits your new post |
| monotonic | consistent-prefix | Pinned followers in two groups, one lagging (trace 2) |
| consistent-prefix | monotonic | Two views, each a single snapshot, the second one older (trace 1) |
| read-your-writes | consistent-prefix | Cara writes nothing and sees an orphan answer |
| consistent-prefix | read-your-writes | A lagging snapshot is a valid prefix that lacks your post |

#### Where these fixes stop working

- **Freshness is not promised.** A follower frozen for a week satisfies both new guarantees if you only ever read that one. They constrain order, not delay.
- **Availability can suffer.** If a network partition cuts you off from every fresh enough replica, a token-based read must wait or fail.
- **Scope is one session.** Two users may see different positions. A second device needs the token shared with it.
- **In-order apply is required.** A follower applying entries in parallel and exposing them out of order can break the prefix even with one log.
- **Hidden channels escape tracking.** If Ben heard the question by phone, the system records no dependency.
- **Waiting for followers is not automatically enough.** Even if the leader waits for all followers to *store* a write, they may *apply* it at different moments.

### Contrasting Cases

| Scenario | Verdict | Deciding feature |
| --- | --- | --- |
| A price drops from 100 to 90 pesos. You see 90, refresh, and see 100 | Monotonic reads violated | Your view moved backward |
| A page shows "Order shipped" but the order itself is missing, because the two sit in different logs | Consistent-prefix violated | Effect without cause |
| A comment you saw is gone because a moderator deleted it | **Not** a violation | You moved *forward*, to a later entry |
| Two unrelated posts, and you see only the later-clocked one | **Not** a violation | They are concurrent, so neither requires the other |
| A scoreboard is 10 minutes old but never goes backward | **Not** a violation of either | Stale is different from disordered |

| Mechanism | Prevents | Main limit |
| --- | --- | --- |
| Sticky routing | backward reads | breaks when the user is moved |
| Position token | backward reads, and own-write gaps if writes raise it | may wait or redirect |
| Related writes in one log, one snapshot per view | effect before cause | relatedness must be known up front |
| Dependency tracking | effect before cause across logs | extra data per message and extra checks |

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Name one mechanism for each new guarantee. Then explain why sticky routing covers one of them but not the other when there are two logs.

> [!check]- Answer & Why  
> Monotonic reads: sticky routing, or a position token raised on every read. Consistent-prefix: put related writes in one log and read one snapshot, or attach dependencies and hold back effects until their causes are present.
>
> Sticky routing stops each log's position from going backward, as long as the assignment holds. It says nothing about how the two logs' positions relate **to each other**, and that relation is what consistent-prefix needs.

> [!question] 2. Discrimination  
> Name the violated guarantee, if any.
>
> - (a) A parcel shows "Out for delivery", then on refresh "In warehouse". No new writes happened.
> - (b) A bank page shows an overdraft fee but not the withdrawal that caused it.
> - (c) You change your photo, and the very next load shows the old one.
> - (d) You keep reading one follower that is 20 minutes behind.

> [!check]- Answer & Why
>
> - (a) **Monotonic reads:** a later view is older.
> - (b) **Consistent-prefix:** the effect appears without its cause.
> - (c) **Read-your-writes:** your own write is missing. You had not yet *seen* it in a read, so this is not a backward read.
> - (d) **None:** the data is stale but ordered.

> [!question] 3. Novel transfer: review this design  
> A colleague says: "Every read carries a position token, so effects can never appear before causes." One log contains: (1) Q1 "Is there parking?", (2) Q2 "Is there Wi-Fi?", (3) A2, the reply to Q2. The page first reads **questions**, then reads **answers**. Each read can use a different follower. Break the claim, then repair it.

> [!check]- Answer & Why  
> **Counterexample:** the questions come from a follower at position 1, giving Q1, so `seen = 1`. The answers come from a follower at position 3, which passes ($3 \ge 1$), giving A2. The page shows A2 **without Q2**. Positions went $1 \to 3$, so monotonic reads held, yet consistent-prefix failed with only one log.
>
> **Repair:** serve both parts from one snapshot. Alternatively, read answers first (`seen = 3`) and then require the questions read to be at position 3 or later. This works because a cause has an earlier position than its effect. The token stops later reads from going back, but cannot update a part already fetched.

> [!question] 4. Spiral link: happens-before  
> Ana posts $a$: "I got the job". Ben, without seeing it, posts $b$: "Lunch?". Dee reads $a$ and replies $c$: "Congrats!".
>
> - Which views are allowed: $\{b\}$, $\{c\}$, $\{a,c\}$, $\{b,c\}$, $\{a,b\}$?
> - A session sees $\{a,b\}$ and then $\{a,c\}$. Is anything violated?

> [!check]- Answer & Why  
> Allowed: $\{b\}$, $\{a,c\}$, $\{a,b\}$. Forbidden: $\{c\}$ and $\{b,c\}$, because $a \to c$ and $a$ is missing. $b$ is concurrent with both others, so it imposes no requirement.
>
> The sequence $\{a,b\}$ then $\{a,c\}$ violates **monotonic reads**: $b$ vanished. Each view alone is allowed. Concurrency lets writes *arrive* in either order, but does not let a write you have seen disappear.

### Retention Anchors

**Primitives**

- **Monotonic reads:** my view never moves backward.
- **Consistent-prefix reads:** no effect without its causes.

**Causal edges**

- Unequal follower lag + switching followers → data disappears.
- Independent logs or separate reads → effect appears before cause.
- Remember the highest position seen → reject older replicas.
- Keep causes with effects, or track dependencies → hold back orphan effects.

**Refuted beliefs**

- "Read-your-writes gives all ordering." It protects only your own writes.
- "In-order followers guarantee cause before effect." Only within one snapshot of one log.

**One review question to ask any design:** "Can two reads by the same user, or two parts of one page, come from different positions?"
