## Composing the Architecture

### Advance Organizer

**Where you are.** You have the separate tools: replication, partitioning, consensus, fencing and latency budgets. This unit puts them into one design.

**Four refreshers:**

- **Where Quorums Break (ch05.it02):** $W+R>N$ makes read and write sets overlap, but overlap alone does not give you an atomic "check, then write."
- **Who Owns This Shard Now? (ch08.it04):** when a slice of data moves, an ownership epoch (a number that rises on each handover) tells old owners from new ones.
- **Replicated Commit Versus Sagas (ch08.it07):** an action spanning several groups needs either atomic commit or compensating steps with visible in-between states.
- **Latency and Availability Budgets (ch09.it02):** a design must fit stated numbers for response time and for surviving failures.

**The problem solved here.** A hostile reviewer rarely says "your consensus algorithm is wrong." They ask what happens *between* your boxes.

> [!question] Entry Prediction  
> A booking service splits seats across two groups, A and B. Each group runs consensus correctly. A coordination service, which is linearizable, records which group owns each slice. Routers (servers that forward requests) read that record and remember it.
>
> To move a slice, a program copies its data from A to B, then updates the record to say "B."
>
> **Can one seat be sold to two people? Decide yes or no, and name the step where it goes wrong.**

> [!check]- Answer & Why  
> **Yes.** A router that read the record before the move still sends requests to A. Nobody told A to stop, so A commits them correctly by its own rules. B also accepts bookings for the same seats.
>
> No component broke its promise. The coordination service promised that *reading the record* is linearizable. It never promised that a router's remembered copy stays current.

---

### Concrete-to-Abstract Model

#### The grounded case

You are designing concert ticketing. These are the chosen scope and numbers for this exercise:

- One region with three **zones** (parts of a region with separate power and networking). Payment is out of scope.
- No seat is ever sold twice.
- An acknowledged booking survives the loss of one zone, and booking continues.
- 99 out of 100 booking requests finish within 100 ms (this is called **p99**).
- One big concert peaks at 6,000 booking attempts per second across 40 seating sections.
- One group's leader can commit about 2,000 bookings per second (an assumed figure).
- One booking may take several seats, all in one section.

#### Two kinds of work

The system does two different jobs:

- The **data plane** is everything that handles each user request: routers and the groups that store bookings.
- The **control plane** is everything that decides how the data plane is arranged: which group owns which slice, and carrying out moves.

"Plane" here just means a layer of responsibility. The data plane is busy all the time. The control plane changes things rarely, but its decisions must be agreed.

We cut the data into a fixed number of **partitions** (slices of data, not network partitions). A stable hash of `(event_id, section)` picks the partition. A **partition map** says which of six groups owns each one.

```mermaid
flowchart TB
    subgraph CP["Control plane: decides who owns what"]
        CS["Coordination service<br/>partition map and ownership epochs"]
        MC["Migration controller"]
    end
    subgraph DP["Data plane: serves user requests"]
        C["Client"] --> R["Router<br/>holds a cached map"]
        R --> A["Group A<br/>one replica per zone"]
        R --> B["Group B<br/>one replica per zone"]
    end
    MC -. "records intent, publishes map" .-> CS
    CS -. "copy of map, may be old" .-> R
    MC -. "seal or install" .-> A
    MC -. "seal or install" .-> B
```

Solid arrows carry user requests. Dotted arrows carry arrangement changes.

#### Writing down a choice

A **decision record** is a short entry that states what you chose, what guarantee it serves, and what you turned down. The **rejected alternative** must be a real option, defeated by a specific trace or number. "It is less safe" does not count.

Here is the record for the most important operation.

| Field | Book seats |
| --- | --- |
| **Guarantee** | Linearizable. Each seat has at most one owner. An acknowledged booking survives one zone failure. |
| **Partitioning** | By `(event_id, section)`, so one booking is decided by one group. |
| **Replication and consensus** | Raft group of 3, one per zone. Booking is one log command. |
| **Rejected: partition by event** | One group receives 6,000/s, above its 2,000/s limit. |
| **Rejected: partition by seat** | A four-seat booking could span four partitions and need atomic commit across groups. |
| **Rejected: asynchronous leader and follower** | Leader acknowledges, then dies before sending. The promoted follower sells the seat again. |
| **Rejected: quorum store with last-write-wins** | With $N=3, W=2, R=2$, two buyers both read "free" and both write. One acknowledged booking is silently discarded. |
| **Cost** | A majority round trip per booking. No booking on a side of a network partition that lacks a majority. |

#### Checking the numbers

- **Load:** if sections spread evenly over six groups, each gets about $6000/6 = 1000$ per second. That is under the limit, but uneven demand could break the assumption, so we need the ability to move partitions.
- **Latency:** with a 2 ms round trip between zones and 1 ms per `fsync`, commit takes about 3 ms (leader and follower write to disk in parallel). This leaves much room under 100 ms, though a normal-case estimate does not prove a p99.
- **Availability:** if each replica is up with probability $p=0.999$, independently, at least two of three are up with probability

$$
p^3 + 3p^2(1-p) \approx 0.999997
$$

This covers independent replica and zone failures only. A shared software bug would break the independence assumption.

#### The other operations

| Operation | Guarantee | Choice | Rejected alternative and why | Cost |
| --- | --- | --- | --- | --- |
| View seat map | May be a few seconds old | Any replica or a cache | ReadIndex on every view: adds a leadership check to very frequent reads and loads the leader | A seat shown free may return `TAKEN` |
| Change partition map | Linearizable, epochs never reused | Coordination service with compare-and-set | One database with an asynchronous copy: failover can forget a published move and reuse its epoch | Moves stop without a majority |
| Order bookings | Order per partition | The group's log | Clock uncertainty intervals with commit wait: adds waiting to get an order across groups that no operation here needs | No global order of all bookings |

#### The invariant

> **For every partition, at most one group accepts bookings at any moment.**

A stale seat map is harmless because the booking command checks the seat again. A stale partition map is harmless **only if** the groups check ownership too. The next section shows why.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example, step 1: the failing trace

Partition P7 moves from A to B using "copy, then update the map."

```mermaid
sequenceDiagram
    participant R2 as Router 2
    participant R1 as Router 1
    participant A as Group A
    participant CS as Coordination service
    participant B as Group B
    CS->>R1: P7 is at A, epoch 4
    A->>B: copy P7, seat 12 is free
    Note over CS: map changes to B, epoch 5
    CS->>R2: P7 is at B, epoch 5
    R2->>B: Ben books seat 12
    B-->>R2: BOOKED
    R1->>A: Ana books seat 12
    A-->>R1: BOOKED
    Note over A,B: two acknowledged owners
```

This is split-brain between two *groups*. Raft terms cannot prevent it. A term orders leaders **within one group**, and A's term numbers have no relation to B's. Both leaders are legitimate.

The copy step has a second hole: a booking that A commits after the copy but before the map changes never reaches B.

#### Step 2: put the check where the effect happens

The router cannot be trusted to be current. The group performing the booking must decide, **in the same log order as the bookings**, whether it still owns P7.

```python
def apply(partitions, cmd):          # every replica runs this in log order
    p = partitions.get(cmd.partition)
    if p is None or p.sealed or cmd.epoch != p.epoch:
        return "NOT_OWNER"           # router must refresh its map
    if cmd.request_id in p.results:  # duplicate delivery
        return p.results[cmd.request_id]
    if all(s not in p.owner for s in cmd.seats):
        for s in cmd.seats:
            p.owner[s] = cmd.user
        result = "BOOKED"
    else:
        result = "TAKEN"
    p.results[cmd.request_id] = result
    return result
```

#### Step 3: the safe move

A **seal** is a log entry that says "stop accepting bookings for this partition."

| Step | Action | Why it is needed |
| --- | --- | --- |
| 1 | Controller records "P7 moving A to B, epoch 5" in the coordination service | A replacement controller can resume after a crash |
| 2 | A commits `seal P7` | Every booking is now clearly before or after the handover |
| 3 | Copy P7 as of the seal, **including `results`**, to B | No committed booking or duplicate record is lost |
| 4 | B commits `install P7, epoch 5` | A majority of B now holds the data |
| 5 | Controller publishes "P7 at B, epoch 5" | Routers can find the new owner |

A router still holding epoch 4 now gets `NOT_OWNER`, refreshes its map and tries again with the **same request ID**.

**Safety, by induction over the steps.** At the start only A accepts. Step 2 stops A before step 4 lets B start. No other step enables acceptance. So two groups never accept P7 at once.

**Liveness.** The move eventually finishes *if* majorities of the coordination service, A and B can communicate, timing eventually settles (partial synchrony), a controller is eventually running, and each step is safe to repeat.

**Cost.** P7 refuses bookings between the seal and the map update.

**Rejected alternative:** have each router ask the coordination service before every request. The map can still change after the answer and before the request reaches A. It also adds delay to every booking and makes booking stop whenever the coordination service is unreachable.

#### Misconception repair

> **Misconception:** "Each component is correct, so the combined system is correct."

**Refutation:** the trace above used three correct components and sold one seat twice. A component's guarantee covers **its own operations at its own interface**.

A known result says linearizability is *local*: a set of linearizable objects stays linearizable, operation by operation. It does **not** merge two operations into one, keep an old read result true, or turn two separate copies of "seat 12" into one object.

**Guarantees across component boundaries** must therefore be designed. At every arrow in your diagram, ask:

| Question at the boundary | Trace to look for | Typical mechanism |
| --- | --- | --- |
| Can this information be old when used? | Cached map | Receiver checks an epoch or token |
| Can a crash fall between two effects? | First effect happens, second never does | One log entry, atomic commit, or derive the second from the first's log |
| Can the next read reach something behind? | User cannot see their own write | Carry a log position forward |
| Can the request arrive twice? | Applied twice | Keep duplicate records with the effect |

**Boundary condition:** composition needs no extra mechanism when nothing downstream relies on the value being current or complete. The seat map view is an example, since the booking re-checks.

#### Faded example: "My tickets"

Bookings are partitioned by section, so listing one user's tickets would require asking every partition. You add an index partitioned by `user_id`, stored in its own Raft groups.

The naive design: the API server commits the booking, then writes the index, then replies.

> [!question] Complete the design  
> The booking trace and requirements are given. Fill in the four blanks.
>
> **Requirements:** booking must not depend on the index being available. After a successful booking, that user's "My tickets" must include it.
>
> 1. Failure trace: the booking commits, then ________. The index is wrong for ________.
> 2. Index updates are produced by ________, and duplicates are harmless because ________.
> 3. The user sees their own booking because the booking reply carries ________, and the index read ________.
> 4. Rejected alternative: ________, because ________.

> [!check]- Answer & Why
>
> 1. The booking commits, then **the API server crashes before writing the index**. The index is wrong **permanently**, unless something else notices. Two correct stores do not make two writes atomic.
> 2. An **updater reads each booking group's committed log**, as a follower would, and keeps its position. It resends after a crash (at-least-once). The index records each booking's ID in the same log entry as the update, so a repeat changes nothing. *Why:* the committed booking log is durable evidence of what still needs indexing.
> 3. The reply carries **`(group, log position)`**. The replica answering the index read **waits until it has applied that group's log up to that position**. If it times out, it says the list is still updating, or the API reads that booking from its group. *Why:* this carries read-your-writes across the boundary without making booking wait.
> 4. **Two-phase commit across the booking and index groups**, because an unavailable index group would stop new bookings, which violates the first requirement. It also adds commit delay.
>
> **A further boundary:** if you add cancellation, a partition move can let B's "cancel" reach the index before A's older "book." Version each update with `(ownership epoch, log position)`, compared in that order, and ignore older versions. Keep the version of a cancelled booking as a tombstone.

---

### Exit Check (Production & Transfer)

> [!question] Part A: causal explanation  
> A migration seals correctly but copies only seat owners, not `results`. Ana's booking committed at A, but the reply was lost. The partition then moved, and her request arrived again at B.
>
> What does Ana see? What changes if the operation was "take 2 tickets from a standing-room counter"? Explain why correct consensus in both groups does not help.

> [!check]- Answer & Why  
> B has no record of her request ID. It finds the seats owned and returns **`TAKEN`**, although Ana is the owner. For a counter, B subtracts 2 **again**, so one intention consumes four tickets.
>
> Each group orders its own commands correctly. Recognizing a duplicate depends on state created in A that did not cross to B. The duplicate record is part of the partition's state and must move at the same seal point as the effects it describes.

> [!question] Part B: design from a blank page  
> Design a parcel locker network. Each site has about 50 compartments and a local door controller that can lose its connection to the cloud.
>
> Operations:
>
> 1. Reserve any free compartment at a chosen site.
> 2. Open a compartment with a pickup code, even if the site is offline.
> 3. Show which nearby sites have space.
> 4. Recipient opens a "parcel arrived" notification and sees the parcel listed.
>
> Requirements: a compartment never has two live parcels, acknowledged reservations survive one cloud zone failure, and an old code never opens a door for someone else's parcel.
>
> Write, without looking back:
>
> - a decision record per operation (guarantee, choice, rejected alternative with its trace or number, cost)
> - the control plane and data plane split
> - two boundaries and who checks at each
> - one safety property and one liveness property with its condition

> [!check]- Answer & Why  
> One defensible design follows. Others can pass if every choice survives a trace.
>
| Operation | Guarantee | Choice | Rejected and why | Cost |
| --- | --- | --- | --- | --- |
| Reserve | Linearizable, one live reservation per compartment | Partition by `site_id`, 3-replica Raft, one command picks and reserves | Partition by compartment: "any free one" needs many partitions | No reservation without a majority |
| Open | Only the current reservation's code works | Controller durably stores code and reservation number, and rejects older numbers | Ask the cloud at every pickup: fails when the site is offline | Controller needs durable state |
| Nearby space | May be stale | Asynchronous index by area | Query every site's leader: high read load and delay | May show space that is gone |
| Parcel list | Visible after its notification | Index by recipient, notification carries log position | Send notification and update index independently: notification can win, list is empty | Read may wait |
>
> **Release rule (the crux):** a compartment becomes reusable only after its controller confirms that the old parcel is gone and the old code is disabled, and that confirmation commits in the site's group. Freeing it on a cloud timer is rejected: the cloud cannot tell an offline site from an empty compartment. A new parcel could end up behind a door that an old code still opens.
>
> **Planes:** data plane is routers, site groups and door controllers. Control plane is the coordination service holding site-to-group ownership, plus the move controller. Moves use seal, copy (with duplicate records), install, publish.
>
> **Boundaries:** (1) Cloud to door: the controller checks the reservation number. A deposit at a site requires the controller to have received and stored that reservation. (2) Booking log to notification and index: the index replica checks its applied position against the notification's. (3) Router to group: the group checks the ownership epoch.
>
> **Safety:** no compartment has two live reservations. **Liveness:** a collected parcel's compartment eventually becomes free, *provided* the controller eventually reconnects and a majority of the site's group is available. While the site is offline you give up reuse to keep safety.
>
> **Self-check:** you pass if (a) every rejection names a trace or number, (b) no safety property rests on a cached copy or a timer alone, and (c) every two-step effect says what happens after a crash between the steps.

---

### Retention Anchors

**Core primitives**

- **Data plane** serves requests. **Control plane** decides how the data plane is arranged.
- **Decision record:** operation, guarantee, choice, rejected alternative with its defeating evidence, cost.
- **Boundary guarantee:** what still holds after information leaves the component that enforced it.

**Causal edges**

- Cached ownership + no check at the group → two groups accept → double sale.
- Seal ordered in the old group's log → every booking falls before or after the handover.
- Two separate writes + crash between → permanent mismatch unless the second is derived from the first's durable log.
- Asynchronous index + immediate read → missing own write, unless a log position travels with the user.

**Boundary conditions**

- This design assumes crash-recovery replicas with durable storage, network partitions and message delay, loss or duplication. It does not tolerate Byzantine faults.
- Consensus safety here does not depend on clocks. Progress depends on partial synchrony.
- The load and availability numbers hold only under their even-spread and independence assumptions.
- A cross-section booking would break the single-group design and require revisiting the atomic commit decision.
