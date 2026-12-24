## Quorum: Why etcd Needs a Majority

**Refreshers**

- **Control plane:** the API server receives changes to desired state and stores them in etcd, and the Scheduler, Controllers and kubelets act on that record.
- **Partial failure:** one part of a system can fail while others keep running, and a timeout does not tell you whether your request happened.
- **Ratios:** "more than half of 5" means at least 3.

---

### Advance Organizer

In the last unit, etcd was one box holding the cluster's desired state. If that box runs on one machine and the machine dies, nobody can record a change. If its disk is destroyed, the record is gone unless you have a backup.

The obvious fix is to keep copies on several machines. That creates a new problem: **which copy is right when the machines cannot talk to each other?** By the end of this unit, you should be able to look at any group of etcd machines, mark which are dead or cut off, and decide whether writes can proceed.

| Term | Plain meaning here |
| --- | --- |
| **Member** | One running etcd process with its own disk and its own copy of the data |
| **Cluster** | In this unit, the fixed list of members that work together |
| **Write** | A request that changes the stored data |
| **Committed** | Officially accepted, so the cluster will not take it back while its members' stored data survives as described below |
| **Partition** | A network break that splits members into groups that cannot reach each other |

This unit assumes every member gets a vote, and that members may stop, lag or be cut off but never lie.

---

> [!question] Entry Prediction
>
> 1. A team runs etcd on **2** machines "so that one can fail". One machine loses power. Can the cluster accept a write?
> 2. Another team grows from **3** members to **5** to make writes faster. What happens to write speed?
>
> Write down both answers and one reason for each before going on.

> [!check]- Answer & Why
>
> 1. **No.** A write needs more than half of the members, and 1 out of 2 is exactly half.
> 2. **Usually the same or slower.** Every member stores every write, and the cluster now waits for more members before saying "OK".
>
> The rest of the unit shows why each rule has to be this way.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three servers and three possible rules

Servers **A**, **B** and **C** each hold the line `web containers = 3`. The network breaks: A and B can still talk, but C is alone. One person asks C to set the value to 10. Another asks A to set it to 5.

| Rule for accepting a write | What happens | Verdict |
| --- | --- | --- |
| "Any one member may accept it" | C records 10 and A records 5. Both said "OK". | Two conflicting truths |
| "All members must store it" | Neither write succeeds. A single dead machine also freezes everything. | Safe, but more copies make it more fragile |
| "More than half must store it" | A and B (2 of 3) accept 5. C (1 of 3) cannot accept 10. | One truth, and one failure is survivable |

The third rule uses two ideas:

- **Replication** means each member keeps a full copy of the same data, built by applying the same writes in the same order.
- **Majority quorum** means the smallest number of members that is more than half of the cluster. A write is committed only after that many have saved it to disk.

#### Representational: two majorities always share a member

Suppose an earlier write was stored by A, B and C, and later C, D and E must make a decision.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" width="100%">  
<title>Overlapping majorities (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<text x="320" y="28" text-anchor="middle" font-family="sans-serif" font-size="16" font-weight="bold" fill="`#111111`">Overlapping majorities (svg_diagram)</text>  
<text x="200" y="72" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#1d4ed8`">Write stored by A, B, C (3 of 5)</text>  
<rect x="45" y="90" width="320" height="100" rx="18" fill="none" stroke="`#1d4ed8`" stroke-width="3" />  
<rect x="275" y="110" width="320" height="100" rx="18" fill="none" stroke="`#c2410c`" stroke-width="3" stroke-dasharray="8 5" />  
<g font-family="sans-serif" font-size="18" text-anchor="middle" fill="`#111111`">  
<circle cx="90" cy="150" r="28" fill="`#e5e7eb`" /><text x="90" y="156">A</text>  
<circle cx="205" cy="150" r="28" fill="`#e5e7eb`" /><text x="205" y="156">B</text>  
<circle cx="320" cy="150" r="28" fill="`#fde047`" stroke="`#111111`" stroke-width="3" /><text x="320" y="156">C</text>  
<circle cx="435" cy="150" r="28" fill="`#e5e7eb`" /><text x="435" y="156">D</text>  
<circle cx="550" cy="150" r="28" fill="`#e5e7eb`" /><text x="550" y="156">E</text>  
</g>  
<text x="440" y="236" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#c2410c`">Later vote by C, D, E (3 of 5)</text>  
<text x="320" y="275" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#111111`">3 + 3 is more than 5, so at least one member (here C) is in both</text>  
</svg>

C carries knowledge of the earlier write into the later decision. This overlap is the reason for using a majority. Two groups that are each more than half cannot be completely separate, because together they would need more members than exist.

#### Abstract: the quorum rule

For a cluster of $N$ members, where $\lfloor\ \rfloor$ means "round down":

$$
q = \left\lfloor \frac{N}{2} \right\rfloor + 1 \qquad\qquad f = N - q
$$

Here $q$ is the quorum and $f$ is how many members can be unavailable while writes continue.

| Members $N$ | Quorum $q$ | Can lose $f$ | Share that can be lost |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 0% |
| 2 | 2 | 0 | 0% |
| 3 | 2 | 1 | 33% |
| 4 | 3 | 1 | 25% |
| 5 | 3 | 2 | 40% |
| 6 | 4 | 2 | 33% |
| 7 | 4 | 3 | 43% |

An even size tolerates no more failures than the odd size just below it. etcd's guidance is to use an odd size, usually 3 or 5, and no more than 7.

**The invariant:** writes can proceed only in a group of mutually reachable members of size at least $q$, where $q$ comes from the **configured** cluster size, not from the number still alive.

---

### First-Principles Mechanism & Misconceptions

#### The life of one write

If every member could start writes at once, they would constantly disagree about order. So one member is the **leader** and puts all writes in a single order. The others are **followers**. A follower that receives a write passes it to the leader.

```mermaid
sequenceDiagram
    participant S as API server
    participant A as A leader
    participant B as B follower
    participant C as C follower (dead)
    S->>A: set web containers to 5
    A->>A: save to own disk (1 of 3)
    A->>B: store this write
    A--xC: store this write
    B->>B: save to disk
    B-->>A: saved (2 of 3)
    Note over A: quorum of 2 reached, so committed
    A-->>S: OK
```

The leader counts itself. It does not wait for C, which will receive the missed writes if it returns.

#### Leader election: replacing a silent leader

**Leader election** is the procedure members use to choose a leader by voting. etcd's version is part of a method called **Raft**.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: no leader heard for too long
    Candidate --> Leader: votes from a quorum
    Candidate --> Candidate: no winner, try again
    Candidate --> Follower: finds a current leader
    Leader --> Follower: sees newer election number or loses quorum contact
```

1. The leader sends **heartbeats**, small "I am still here" messages, every 100 ms by default.
2. A follower that hears nothing for its **election timeout** (at least 1,000 ms by default, plus a random amount) becomes a **candidate**.
3. The candidate increases the **election number** (Raft calls it the *term*), votes for itself and asks the others.
4. A member gives at most one vote per election number. It refuses a candidate whose list of writes is behind its own.
5. A candidate with $q$ votes becomes leader.

Each rule has a job:

- **Random waits** make it unlikely that members keep standing at the same moment and splitting the vote.
- **One vote plus a quorum** means two candidates cannot both win the same election number.
- **Refusing outdated candidates** protects committed writes. The voters overlap with the members that stored each committed write, so a candidate missing one cannot collect enough votes.

#### Worked example: the leader lands on the small side

Five members, A to E. A is leader in election 1. A partition creates {A, B} and {C, D, E}.

| Step | What you do or observe | Why |
| --- | --- | --- |
| 1 | $N = 5$, so $q = 3$ | The configured size sets the bar. |
| 2 | Group sizes are 2 and 3 | Only reachable members can acknowledge or vote. |
| 3 | A receives `web = 10`. A and B save it, but it is **not committed**. The sender gets no "OK" and times out. | 2 is less than 3. |
| 4 | A soon stops acting as leader | It has not heard from a quorum within the election timeout. |
| 5 | C, D and E miss heartbeats. D stands for election 2 and gets 3 votes. | This side has a quorum, so it can elect. |
| 6 | D commits `web = 7` using C, D and E | 3 reaches quorum. |
| 7 | The network heals. A and B follow D, drop the uncommitted `web = 10` and copy `web = 7`. | Election 2 is newer than election 1, and only committed writes are guaranteed to survive. |

**Verdict:** writes proceed on the {C, D, E} side only, after a short pause for the election. For a brief moment A may still believe it is leader, but it cannot commit anything.

#### Faded examples

> [!question] Faded 1: one step left to you  
> Seven members. G is dead. A partition splits the rest into {A, B, C} and {D, E, F}.
>
> - $N = 7$, so $q = 4$.
> - Reachable group sizes are 3 and 3.
> - **You finish:** can writes proceed anywhere? Why?

> [!check]- Answer & Why  
> **No.** Neither group reaches 4. Six members are alive, which is more than half of 7, but they cannot all reach each other. Being alive is not enough. A quorum must be able to exchange messages.

> [!question] Faded 2: most steps left to you  
> Five members. D is dead. E was the leader and is now cut off from everyone. A, B and C can talk.
>
> - **You supply:** $q$, the group sizes, what happens to leadership, and the verdict.

> [!check]- Answer & Why  
> $q = 3$. The groups are {A, B, C} and {E}, and dead D belongs to neither. E cannot commit and stops leading. A, B and C miss heartbeats and elect one of themselves with 3 votes. **Writes proceed after the election.** The cluster can now tolerate no further loss among A, B and C.

#### Run it yourself

Use your snapshot lab VM with Docker. etcd publishes its images primarily at gcr.io/etcd-development/etcd. The tag used here is from release v3.6.18. This lab has no encryption or passwords, so it is for practice only. [github](https://github.com/etcd-io/etcd/releases/tag/v3.6.0)[github](https://github.com/etcd-io/etcd/releases/tag/v3.6.18)

```bash
docker network create qnet
CLUSTER=e1=http://e1:2380,e2=http://e2:2380,e3=http://e3:2380

for n in e1 e2 e3; do
  docker run -d --name "$n" --network qnet \
    gcr.io/etcd-development/etcd:v3.6.18 /usr/local/bin/etcd \
    --name "$n" \
    --listen-peer-urls http://0.0.0.0:2380 \
    --initial-advertise-peer-urls "http://$n:2380" \
    --listen-client-urls http://0.0.0.0:2379 \
    --advertise-client-urls "http://$n:2379" \
    --initial-cluster "$CLUSTER" \
    --initial-cluster-state new \
    --initial-cluster-token quorum-lab
done

# etcdctl is etcd's command-line client. This runs it inside e1.
ctl() { docker exec e1 /usr/local/bin/etcdctl --command-timeout=3s "$@"; }
```

Port 2380 carries member-to-member traffic, and port 2379 serves clients.

```bash
ctl put colour blue                       # OK
ctl endpoint status --cluster -w table    # find the IS LEADER column
docker stop e2
ctl put colour green                      # predict first
docker stop e3
ctl put colour red                        # predict first
ctl get colour                            # ordinary read
ctl get colour --consistency=s            # read e1's own copy only
docker start e2 e3
sleep 3
ctl get colour
```

> [!question] Predict all five results  
> What happens for `put green`, `put red`, the ordinary read, the `--consistency=s` read and the final read?

> [!check]- Answer & Why
>
> - `put green` **succeeds**: 2 of 3 is a quorum.
> - `put red` **times out**: 1 of 3 is not.
> - The ordinary read **times out**. By default etcd checks with a quorum so that it does not hand you an outdated answer.
> - The `s` (called *serializable*) read returns **green** from e1's own copy. It works without a quorum, but in general it can be **stale**, meaning out of date.
> - The final read is usually `green` but may be `red`. If e1 had already added `red` to its write list while it still believed it was leader, that write can be committed after the others return. A timeout means **unknown**, not **failed**.

Now try a real partition, where the isolated member stays alive:

```bash
docker network disconnect qnet e3
ctl put side majority                     # succeeds
docker exec e3 /usr/local/bin/etcdctl --command-timeout=3s put side minority   # times out
docker network connect qnet e3
sleep 3
docker exec e3 /usr/local/bin/etcdctl get side    # majority

# cleanup
docker rm -f e1 e2 e3 && docker network rm qnet
```

#### Misconception 1: "A two-member cluster tolerates one failure"

**Predict:** A and B are the only members, and the link between them breaks. Should A carry on alone?

**Refute:** $q = 2$, so A alone cannot commit, and neither can B. The same is true if B is truly dead.

**Repair:** From A's side, "B is dead" and "B is alive but unreachable" look identical: silence. This is partial failure. If silence allowed A to continue, it would also allow B to continue, and you would get two conflicting records.

Two members are *worse* for accepting writes than one. Suppose each machine is independently up 99% of the time:

| Setup | Condition for writes | Time writes are possible (ignoring election pauses) |
| --- | --- | --- |
| 1 member | It is up | 99% |
| 2 members | Both are up | 0.99 × 0.99 = **98.01%** |
| 3 members | At least 2 are up | about **99.97%** |

Two members do give you a second copy of committed data if one disk is destroyed. They do not give you automatic continued service.

#### Misconception 2: "Adding members makes writes faster"

**Predict:** A 3-member cluster has followers that reply in 2 ms and 10 ms. You add two followers that reply in 8 ms and 12 ms. Does a write get faster?

**Refute:** The leader needs $q - 1$ follower replies, because it counts itself. Assume its own disk save finishes before those replies arrive.

| Members | Follower reply times, sorted (ms) | Replies needed | Write waits about |
| --- | --- | --- | --- |
| 3 | **2**, 10 | 1 | 2 ms |
| 5 | 2, **8**, 10, 12 | 2 | 8 ms |
| 7 (adding 15 and 20) | 2, 8, **10**, 12, 15, 20 | 3 | 10 ms |

**Repair:** Members do not split the work. Each one stores **every** write, and the leader must send each write to all of them. More members buy failure tolerance, at the cost of more traffic and often more waiting.

**Boundary:** Waiting time can drop if the new members are much faster than the old ones. With followers at 50 and 60 ms, adding two at 1 ms changes the wait from 50 ms to 1 ms. The gain comes from faster machines or shorter network paths, not from the member count, and the leader still handles every write.

#### When the simple rule needs care

| Situation | What actually happens |
| --- | --- |
| Members have died | They still count in $N$ until deliberately removed. Removing one is itself a write that needs quorum. |
| Quorum is permanently lost | Manual disaster recovery is needed, such as restoring from a saved etcd **snapshot** (a backup file of the data). Writes made after the snapshot can be lost. |
| Quorum is reachable, but writes still fail | Quorum is necessary, not sufficient. An election may be in progress, or disks may be very slow or out of space. |
| Only some links are broken | Ask whether a leader can exchange messages with at least $q$ members, itself included. Leadership may change repeatedly. |
| etcd has no quorum | Containers already running keep running, and kubelet can still restart them locally. Changes to desired state cannot be recorded. |
| Someone deletes data by mistake | The deletion is faithfully replicated. **Replication is not backup.** |

---

### Contrasting Cases

| Case | Facts | $q$ | Writes? | What it teaches |
| --- | --- | --- | --- | --- |
| 1 | 3 members, 1 dead | 2 | Yes | The normal survivable failure |
| 2 | 4 members, split 2 and 2 | 3 | No | Exactly half is not a majority |
| 3 | 5 members, 2 dead | 3 | Yes | Five tolerate two |
| 4 | 5 members, 3 dead, 2 healthy | 3 | No | Survivors do not become a new, smaller cluster |
| 5 | 6 members, split 4 and 2 | 4 | Yes, on the 4 side | Even sizes work, but buy no extra tolerance over 5 |

**Non-example: three API servers.** Suppose two of three API servers die while etcd is healthy. The third can still handle requests, because API servers do not each hold their own authoritative copy and do not vote on writes. Quorum applies to members that **replicate data and decide together**, not to every component you run in triplicate.

**Placement contrast:** three members on three virtual machines that share one physical computer have a quorum rule but almost no protection from hardware failure. One power supply takes out all three.

---

### Exit Check (Unassisted Production)

Close the material above and write your answers first.

> [!question] 1. Mechanism recall  
> Explain (a) why two sides of a partition cannot both commit writes, and (b) why a newly elected leader has every committed write.

> [!check]- Answer & Why  
> (a) Committing needs more than half of the configured members, and two separate groups cannot both be more than half.
>
> (b) A committed write is on a quorum, and winning needs votes from a quorum. These two sets share at least one member. That member refuses any candidate whose write list is behind its own, so a candidate lacking the committed write cannot win.

> [!question] 2. Discrimination  
> For each, can writes proceed?
>
> - (a) 3 members, 1 dead, the other 2 connected
> - (b) 4 members, 2 dead
> - (c) 5 members, all alive, split into groups of 2, 2 and 1
> - (d) 7 members, 2 dead, the other 5 split into groups of 4 and 1

> [!check]- Answer & Why
>
> - (a) **Yes.** $q = 2$ and 2 are connected.
> - (b) **No.** $q = 3$ and only 2 remain.
> - (c) **No.** $q = 3$ and the largest group has 2. All members being healthy does not help.
> - (d) **Yes, in the group of 4.** $q = 4$.

> [!question] 3. Novel transfer: replacing a dead member  
> A 3-member cluster (A, B, C) has lost C's machine for good. You have a fresh machine, D. Should you add D first or remove C first? Show the quorum arithmetic.

> [!check]- Answer & Why  
> **Remove C first.**
>
> - *Add first:* the configured size becomes 4, so $q = 3$. Only A and B are running until D starts, so writes would stop. By default etcd refuses this unsafe addition.
> - *Remove first:* removal needs 2 of the current 3, and A and B provide that. Now $N = 2$ and $q = 2$. Then add D: $N = 3$ and $q = 2$, which A and B still satisfy while D starts and copies the data.
>
> While $N = 2$, losing A or B would stop writes, so finish the replacement promptly.

> [!question] 4. Novel transfer: two buildings  
> Five members are placed with 3 in building X and 2 in building Y.
>
> - (a) What happens if X loses power? If Y does?
> - (b) A colleague suggests six members, 3 per building. Does that fix it?
> - (c) Propose a better layout.

> [!check]- Answer & Why
>
> - (a) Losing X leaves 2, below $q = 3$, so **writes stop**. Losing Y leaves 3, so writes continue.
> - (b) **No.** $q = 4$, so losing *either* building leaves only 3 and stops writes.
> - (c) Use a third independent location, for example 2, 2 and 1. Losing any one location leaves at least 3 of 5. This assumes the remaining locations can still reach each other and the delay between them is acceptable.

> [!question] 5. Spiral link: timeouts and safe retries  
> A controller sends a write during a leader failure and gets a timeout. What does it know? Which is safer to retry: "set web containers to 5" or "add 2 web containers"?

> [!check]- Answer & Why  
> It knows **only that no answer arrived in time**. The write may or may not be committed.
>
> "Set to 5" is **idempotent**: applying it twice still gives 5. "Add 2" can be applied twice and add 4. Retry with backoff and jitter. If someone else may have changed the value in the meantime, read the current state before retrying, because even an idempotent retry could overwrite their newer change.

---

### Retention Anchors

**Primitives**

- **Replication:** every member keeps a full copy.
- **Majority quorum:** $q = \lfloor N/2 \rfloor + 1$, based on configured size.
- **Leader election:** a quorum of votes picks the member that orders writes.

**Causal edges**

- Majorities overlap → committed writes carry into later elections.
- Silence cannot distinguish dead from unreachable → a minority must not commit.
- Leader lost → heartbeats stop → election → short write pause.
- Timeout → outcome unknown → retry only in a safe way.

**Refuted**

- ~~Two members tolerate one failure.~~ They tolerate zero failures for writes.
- ~~More members make writes faster.~~ Each still stores every write. Added members mainly buy failure tolerance.

**Decision in four moves:** count the configured members, compute $q$, draw the reachable groups, and look for a group of at least $q$. If one exists, writes can proceed once it has a working leader. If none exists, they cannot.
