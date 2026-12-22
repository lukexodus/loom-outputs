## Who Owns This Shard Now?

### Advance Organizer

**Where you are.** Partitioning splits data into shards, and rebalancing moves shards between machines. This unit covers how a request finds its shard, and what can go wrong while that shard is moving.

**What you are building on**

- **Leases and fencing tokens (ch03.it06):** a node can wrongly believe it still has authority, so the thing being changed must check a number and refuse old authority.
- **Coordination service (ch07.it09):** a small consensus-backed store holds configuration and supports linearizable compare-and-set ("change this value only if it still equals what I expect").
- **Rebalancing (ch08.it03):** with a fixed partition count, a key always maps to the same partition, while a whole partition can move to a different node.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Partition map** | A table saying which node owns each partition |
| **Request routing** | Using that table to send a request to the right node |
| **Ownership epoch** | A number that goes up each time a partition changes owner |

Two helper words: a **router** is a process that forwards requests to storage nodes, and a **cache** is a saved copy that may be out of date.

> [!question] Entry Prediction  
> Partition 7 is moving from node A to node B. The data has been copied, and the partition map in the coordination service now says "B". Router R2 has not heard about this.
>
> A client sends a write through R2. What happens to that write, and will a later read through an up-to-date router see it? Commit to an answer and one causal reason.

> [!check]- Answer & Why  
> R2 sends the write to A, because R2 follows its own copy of the map. If nobody has told A to stop, A saves the value and replies OK. A later read through an up-to-date router goes to B and does not see it.
>
> Changing the table in the coordination service changes neither R2's memory nor A's behavior. Each changes only when a message actually reaches it.

### Concrete-to-Abstract Model

#### Concrete: finding one key

A client wants to update the key `ship_to:ana`, Ana's shipping address. There are 16 partitions. Suppose the stable hash of the key is 39. Then the partition is $39 \bmod 16 = 7$.

The router now looks up partition 7:

| Partition | Owner | Epoch |
| --- | --- | --- |
| 6 | C | 2 |
| **7** | **A** | **4** |
| 8 | B | 1 |

Routing is therefore two lookups:

1. **Key to partition.** This is a calculation, and its answer never changes.
2. **Partition to node.** This is a table lookup, and its answer changes during rebalancing.

The routing step can live in the client's library, in a separate router tier, or inside storage nodes that forward requests. Wherever it lives, it usually works from a cached map, so that each request does not need an extra trip to the coordination service.

**Assumptions for this unit:** the move is planned, the old owner is reachable, each partition has one copy, and nodes may crash or be cut off but do not lie.

#### Representational: two routers, two beliefs

```mermaid
flowchart LR
    M["Coordination service<br/>P7: owner B, epoch 5"]
    R1["Router R1<br/>cache: P7 is on B"]
    R2["Router R2<br/>cache: P7 is on A"]
    A["Node A<br/>former owner of P7"]
    B["Node B<br/>new owner of P7"]
    M -. "update arrived" .-> R1
    M -. "update still not delivered" .-> R2
    R1 -->|"write"| B
    R2 -->|"write"| A
```

#### Trace the hole (no epochs yet)

| Time | Event | A holds | B holds |
| --- | --- | --- | --- |
| t1 | Map says A, and both routers cache that | 12 Elm St | nothing |
| t2 | A migration script copies P7 to B | 12 Elm St | 12 Elm St |
| t3 | The script changes the map to B | 12 Elm St | 12 Elm St |
| t4 | R1 refreshes, writes `9 Oak Ave` to B, gets OK | 12 Elm St | 9 Oak Ave |
| t5 | R2, still stale, writes `4 Pine Rd` to A, gets OK | **4 Pine Rd** | 9 Oak Ave |
| t6 | A read through R1 goes to B | 4 Pine Rd | returns **9 Oak Ave** |

The `4 Pine Rd` write started after the `9 Oak Ave` write had finished, so later reads should return `4 Pine Rd`. They never will. When A's leftover copy is cleaned up, the value disappears entirely.

This is **silent loss of an acknowledged write**. It happens because two nodes accept writes for one partition, the same split-brain shape you saw in failover (ch03.it05).

#### Three repairs that do not close it

| Proposed repair | Why it fails |
| --- | --- |
| Push the new map to every router and wait for all replies | One crashed or cut-off router stalls the move, and you cannot tell "dead" from "slow" |
| Assume every router somehow updates at once | A request **already sent** to A can still arrive late |
| A reads the map before each write | The map can change between A's read and A's save, and A pays an extra round trip |

#### The fix: the shard checks an epoch

Each map entry carries an epoch. Each router stamps its requests with the epoch from its cache. Each node durably records, for each partition, whether it is the owner and at which epoch. A node $n$ accepts a request for partition $p$ only if:

$$
\text{accept} \iff \text{owner}_n(p) \;\wedge\; e_{\text{request}} = e_n(p)
$$

Here $\wedge$ means "and", and $e$ is an epoch number. Otherwise the node rejects the request, and the router refreshes its map and tries again. Reads follow the same rule, which prevents stale reads from a former owner.

One catch: A cannot reject epoch 4 just because the coordination service has moved on to 5. **A has to be told.** So the order of the move matters.

#### The handoff, step by step

A **migrator** is the process that carries out the move. A **snapshot** is a copy of the partition as it stood at one position in its log.

| Step | Action | Why it is there |
| --- | --- | --- |
| 0. Reserve | Compare-and-set on the map entry: add "moving to B, next epoch 5" | Only one move can claim the partition, and a restarted migrator can resume it |
| 1. Copy | B loads a snapshot, then applies newer log entries, while A keeps serving | The slow part happens without stopping writes |
| 2. **Fence** | A durably records "not owner, epoch 5" and returns its final log position $L$ | The old owner stops **before** the new one starts |
| 3. Catch up | B applies everything through $L$ | B gets every write A acknowledged |
| 4. Activate | B durably records "owner, epoch 5" | B may now serve |
| 5. Publish | Compare-and-set the map to owner B, epoch 5 | Routers can now learn the new owner |

```mermaid
sequenceDiagram
    participant R2 as Router R2
    participant A as Node A
    participant X as Migrator
    participant B as Node B
    participant M as Map service
    X->>M: reserve move of P7 to B, next epoch 5
    A->>B: snapshot and newer log entries
    R2->>A: write stamped epoch 4
    A-->>R2: OK, A is still owner
    A->>B: that log entry
    X->>A: fence P7 at epoch 5
    A-->>X: stopped, final position L
    B-->>X: applied through L
    X->>B: activate P7 at epoch 5
    B-->>X: active
    X->>M: publish owner B, epoch 5
    R2->>A: write stamped epoch 4
    A-->>R2: REJECT
    R2->>M: read the map
    M-->>R2: owner B, epoch 5
    R2->>B: write stamped epoch 5
    B-->>R2: OK
```

#### Abstract: the invariant

> **Safety:** at any moment, at most one node accepts requests for a partition. A new owner starts only after it holds every write the old owner acknowledged.

The price is a short pause. Between the fence and the moment a router learns about B, writes to P7 are rejected and retried. For example, copying 2 GB at 100 MB per second takes about 20 seconds with no pause. Applying a final 500 log entries at 10,000 per second adds only 0.05 seconds to the pause, plus the message delays.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: run the hole, then close it

This script squeezes the move into a few lines, with no writes during the copy. Predict the two `owner B holds` lines before you run it.

```python
class Node:
    def __init__(self, check_epoch):
        self.check_epoch = check_epoch
        self.owner, self.epoch, self.data = False, 0, {}

    def write(self, key, value, epoch):
        if self.check_epoch and not (self.owner and epoch == self.epoch):
            return "REJECT"
        self.data[key] = value
        return "OK"

def run(check_epoch):
    a, b = Node(check_epoch), Node(check_epoch)
    nodes = {"A": a, "B": b}
    a.owner, a.epoch = True, 4
    partition_map = ("A", 4)                  # the official copy
    r1_cache = r2_cache = partition_map
    a.write("ship_to:ana", "12 Elm St", 4)

    a.owner, a.epoch = False, 5               # fence A
    b.data = dict(a.data)                     # copy
    b.owner, b.epoch = True, 5                # activate B
    partition_map = ("B", 5)                  # publish
    r1_cache = partition_map                  # R2 never hears

    def send(cache, value):
        owner, epoch = cache
        return nodes[owner].write("ship_to:ana", value, epoch)

    print("check_epoch =", check_epoch)
    print("  R1:", send(r1_cache, "9 Oak Ave"))
    reply = send(r2_cache, "4 Pine Rd")
    print("  R2 first try:", reply)
    if reply == "REJECT":
        r2_cache = partition_map              # refresh, then retry
        print("  R2 retry:", send(r2_cache, "4 Pine Rd"))
    print("  owner B holds:", b.data["ship_to:ana"])
    print("  former owner A holds:", a.data["ship_to:ana"])

run(False)
run(True)
```

Expected output:

```text
check_epoch = False
  R1: OK
  R2 first try: OK
  owner B holds: 9 Oak Ave
  former owner A holds: 4 Pine Rd
check_epoch = True
  R1: OK
  R2 first try: REJECT
  R2 retry: OK
  owner B holds: 4 Pine Rd
  former owner A holds: 12 Elm St
```

**Why each result happens**

- In the first run, A has been marked "not owner" but never looks at the mark. Recording a fence is useless unless the write path checks it.
- In the second run, R2's map is just as stale. The difference is that A refuses, so R2 finds out it is wrong.
- The retry is safe here because A explicitly rejected the write, so A did not apply it.

#### Worked Example 2: check and save must be one step

Suppose A checks the epoch first and appends the write later, with nothing holding the two together:

| Order | Write handler on A | Fence handler on A |
| --- | --- | --- |
| 1 | Checks epoch 4: passes |  |
| 2 |  | Records "not owner, epoch 5" |
| 3 |  | Returns $L = 102$ |
| 4 | Appends at position 103, replies OK |  |

B copies only through 102, so the acknowledged write at 103 is lost. The repair is a **lock**, which lets only one of the protected blocks run at a time. This excerpt assumes one log per partition:

```python
def write(self, key, value, epoch):
    with self.lock:                        # the same lock fence() uses
        if not (self.owner and epoch == self.epoch):
            return "REJECT"
        self.append_durably(key, value)    # on disk before the OK
        return "OK"

def fence(self, new_epoch):
    with self.lock:
        if new_epoch < self.epoch or (new_epoch == self.epoch and self.owner):
            return "REJECT"                # an out-of-date command
        self.save_durably(owner=False, epoch=new_epoch)
        return len(self.log)               # this is L
```

Now every write falls on one side of the fence:

- **Before it:** the write sits at a position no greater than $L$, so B receives it.
- **After it:** the check fails, so no OK is ever sent.

Repeating `fence(5)` after a lost reply returns the same $L$, so the migrator can safely retry.

#### Faded step: you finish the handoff

> [!question] Fill in the blanks  
> Partition 3 is moving from C to B. The map says owner C, epoch 9. B's snapshot covers log positions 1–500. During the copy, C appends and acknowledges positions 501–520. Then the migrator fences C.
>
> 1. The fence command carries epoch ___.
> 2. C returns final position ___.
> 3. Before activating, B must apply positions ___ through ___.
> 4. A router still holding "C, epoch 9" now sends a write. C replies ___ because ___.
> 5. A teammate suggests activating B once it reaches position 510, then applying the rest afterward. What breaks?

> [!check]- Answer & Why
>
> 1. **10.** The new ownership needs a number that no old request carries.
> 2. **520.** Every acknowledged entry is at or before this position, and nothing is added later.
> 3. **501 through 520.** The snapshot already covers 1–500.
> 4. **REJECT**, because C is no longer the owner and its epoch is 10, not 9. Either fact is enough to fail the check.
> 5. B could serve a read that misses a write acknowledged at position 515, which is a stale read. B could also accept a new write to the same key and then apply old entry 515 on top of it, which destroys the newer value.

#### Misconception repair

**Misconception 1: "Once the partition map is updated, everyone knows."**

The compare-and-set takes effect at one point inside the coordination service. Cached copies elsewhere change only when each holder receives or fetches the new value. A process may be paused, a message may be delayed or lost, and an old request may already be on the network. Sending change notifications shortens the stale period but cannot guarantee that it has ended. A correct design stays safe **however long** a router remains stale.

**Misconception 2: "The router checks the epoch, so stale requests are blocked."**

A stale router comparing a request with its own stale cache will find that they match perfectly. The check must happen where the data changes: at the shard. This is the fencing-token lesson applied to ownership. Here the number travels with each request, and the fence step makes sure the old owner knows its authority has ended.

#### Where this model stops working

| Situation | What the epoch check does | What else you need |
| --- | --- | --- |
| A is unreachable at the fence step | The move stalls: safe, but not finished | Do **not** activate B on a timeout alone. Forced takeover needs a surviving copy of the data and a proven way to stop A, such as fencing at whatever A writes to, or consensus-based replication |
| A crashes after fencing | Works only if the fence was saved durably | On restart, load owner status and epoch before serving anything |
| A reply is lost, so the outcome is unknown | Does not detect duplicates | Request IDs, with the deduplication records moved along with the partition |
| A node or router sends false information | No protection | Byzantine fault handling, outside this design |

### Exit Check (Production & Transfer)

Answer all three without looking back. Write out the causal chain for each.

> [!question] 1. Explain the guarantee  
> (a) R2 never receives any map notification. Why can R2 still not cause a lost write?  
> (b) A reviewer proposes activating B **before** fencing A, "to avoid the write pause." Give a counterexample trace.

> [!check]- Answer & Why  
> **(a)** R2's requests carry epoch 4. Before the fence, A really is the only owner, and anything A accepts is copied to B. After the fence, A rejects epoch 4. Safety depends on what the nodes have durably recorded, not on what R2 knows. R2's refresh after a rejection is what restores progress.
>
> **(b)** B activates at epoch 5. An up-to-date router writes `9 Oak Ave` to B and gets OK. A stale router then writes `4 Pine Rd` to A, which still passes A's check for epoch 4, and gets OK. Two owners now accept writes. If A's entry is not copied, `4 Pine Rd` is lost. If it is copied, the migrator has no reliable rule for ordering it against B's own writes, so applying it blindly can overwrite a newer value. Epochs without the right **order** do not give safety.

> [!question] 2. New situation: the partition moves back  
> P7 goes from A (epoch 4) to B (epoch 5) and later back to A (epoch 6). A write that R2 sent to A under epoch 4 was delayed in the network and arrives only now. A teammate's design gives each node a true/false `owner` flag and no epoch. Compare the two designs.

> [!check]- Answer & Why  
> **Flag only:** A's flag is true again, so A accepts the ancient write. It can overwrite a newer value that was written at B and copied back to A. The flag answers "am I the owner now?" but not "was this request made for the current period of ownership?"
>
> **Epoch:** the request says 4 and A is at 6, so A rejects it. Because epochs only increase, a request stamped 4 can never match again, even when the same node regains the partition.

> [!question] 3. Hostile reviewer  
> A client's request "append `lamp` to the cart", with request ID 77, is applied by A at epoch 4. The OK is lost. The move to B completes. The router times out, refreshes, and resends to B with epoch 5. The reviewer says, "Your epochs will add two lamps." Is the reviewer right? Defend or repair the design.

> [!check]- Answer & Why  
> The reviewer is right if epochs are the only protection. The retry has a valid epoch, so B accepts it. Epochs answer **who may apply** a request, not **whether it was already applied**.
>
> **Repair:** keep the record of applied request IDs as part of the partition's durable state. Include it in the snapshot, and update it from the same log entries as the data. B then finds ID 77, skips the second append, and returns OK.
>
> The retry must reuse ID 77. A new ID would look like a new request. A table of IDs left behind on A would not help B.

### Retention Anchors

**Core primitives**

- **Partition map:** partition → owner and epoch, kept officially in the coordination service.
- **Request routing:** key → partition → node, often using a cached map.
- **Ownership epoch:** an increasing number stamped on requests and **checked at the shard**.

**Causal edges**

- Cached maps → some routers are stale → requests can reach former owners.
- Fence old owner → catch up new owner → activate → no overlapping owners and no missing acknowledged writes.
- Rejected request → router refreshes → request reaches the new owner.

**Boundary conditions**

- The map update is not instant everywhere. Safety must not depend on when routers learn it.
- The fence must be durable, and it must use the same lock as the write path.
- An unreachable old owner stalls this handoff.
- Epochs stop stale ownership. Request IDs stop duplicate effects. You need both.

**One sentence to keep:** routers may be wrong about who owns a shard, but the shard must never be wrong about whether it may accept the request.
