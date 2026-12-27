## Chapter 4 Synthesis: Atomics, Memory Ordering and Lock-Free State

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Threads share changing data"] --> U["Problem: updates get lost"]
    S --> O["Problem: writes seen out of order"]

    U --> A["Atomic read-modify-write"]
    A --> H["Cost: writers take turns on one cache line"]
    H --> ST["Padded stripes, summed on read"]
    A --> C["CAS: change only if value still matches"]

    O --> HB["Need a happens-before link"]
    HB --> M["Mutex: unlock, then later lock"]
    HB --> RA["Release store read by acquire load"]
    RA --> R["SPSC ring: handoff in both directions"]

    C --> LF["Lock-free stack"]
    RA --> LF
    LF --> ABA["ABA: same bits, stale facts"]
    LF --> UAF["Node freed while a reader holds it"]
    ABA --> V["Version-tagged pointer"]
    ABA --> D["Deferred reclamation"]
    UAF --> D

    ST --> CH["Choose a design, prove conservation, measure"]
    M --> CH
    R --> CH
    V --> CH
    D --> CH
```

To read the map, ask four questions of any shared data:

1. Can another thread cut into this update?
2. What link makes these writes visible to the reader?
3. Who else is writing this cache line?
4. Could someone still be holding this memory?

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **Relaxed** vs **release/acquire** | The atomic value is the whole message | The value tells a reader that *other* data is ready | Reader sees the flag but not the data |
| **One atomic** vs **padded stripes** | You need a unique number or a hard limit | Writes are frequent and totals can be approximate | Stripes break limits; one atomic may not scale |
| **`fetch_add`** vs **CAS loop** | Always add, with no condition | The new value depends on a check of the old one | Check-then-add overshoots |
| **Mutex** vs **release/acquire** | Several steps or fields must change together | One thread hands finished data to another | Flags alone do not stop two writers colliding |
| **SPSC ring** vs **CAS stack** | Exactly one producer and one consumer, bounded, first in first out | Several threads push and pop, last in first out | A second producer corrupts the ring |
| **Version tag** vs **deferred reclamation** | A stale CAS must be detected | Memory must stay valid while readers hold it | A tag alone does not make `free` safe |
| **Lock-free** vs **sharded locks** | The change fits one atomic word and stalled lock holders hurt | Keys are independent but updates are larger | "Lock-free" mistaken for "faster" |

### Interleaved Practice Set

> [!question] 1. Two relaxed atomics  
> A server has this code. `ready` starts as `false`.
>
> 
>
```cpp
// loader thread
cfg = load_config();
ready.store(true, std::memory_order_relaxed);

// each of 16 workers, per request
if (ready.load(std::memory_order_relaxed)) {
    handle(cfg);
    hits.fetch_add(1, std::memory_order_relaxed);
}
```
>
> A profile shows high self time on the `hits` line. Which use of relaxed is wrong, which is correct, and what would you change?

> [!check]- Answer & Why  
> **`ready` is wrong.** A worker trusts `cfg` because of this signal, and relaxed creates no path for those writes. Use a release store in the loader and an acquire load in the workers.
>
> **`hits` is correct but possibly slow.** The count is the only thing it communicates. The likely cost is that 16 writers take turns owning one cache line.
>
> Give each worker a stripe, pad the stripes onto separate lines and sum them on demand. A stronger memory order would not remove this contention.

> [!question] 2. "The indices are atomic, so it's fine"  
> A correct SPSC ring has `N = 4`, `head = 2` and `tail = 2`. A teammate adds a second producer. Producers P1 and P2 call `put` at the same time.
>
> 1. Show one interleaving that loses an item.
> 2. Would a test that only checks "no crash" catch it?
> 3. Give one fix.

> [!check]- Answer & Why  
> **Interleaving:**
>
> 1. P1 reads `tail = 2`. P2 reads `tail = 2`.
> 2. P1 writes `slot[2] = x`. P2 writes `slot[2] = y`.
> 3. Both release-store `tail = 3`.
>
> Two puts reported success, but the consumer can receive at most one item. In C++, the two unordered slot writes are also a data race, so the behaviour is undefined.
>
> **Testing:** a crash check will likely miss it. Tag every item with a producer ID and sequence number, then check that each arrives exactly once.
>
> **Fix:** give each producer its own SPSC ring and let the consumer poll both. Alternatively, put one mutex around the whole of `put` for producers. Atomic loads and stores did not reserve the slot for anyone.

> [!question] 3. The node with two owners  
> A CAS stack is `head → A → B → C`.
>
> - T1 starts `pop`, reads `old = A` and `next = B`, then pauses.
> - T2 pops A, pops B, then pushes A back.
> - T1 resumes and runs `CAS(head, A, B)`.
>
> What happens? Would release/acquire ordering fix it? Would a version tag?

> [!check]- Answer & Why  
> Before T1 resumes, the stack is `head → A → C`, and T2 holds B.
>
> The CAS **succeeds**, because `head` is A again. It sets `head = B`, a node that T2 still owns. That is the ABA problem.
>
> **Release/acquire does not fix it.** T1 saw valid data that later became stale. Visibility is not the fault.
>
> **A version tag does.** T2's three successful CAS operations each change the version, so T1's compare fails and it retries.
>
> The tag would not protect you if T2 had called `free(A)` and T1 then read `A->next`. That needs deferred reclamation.

> [!question] 4. One hundred seats  
> At most 100 requests may run at once. This code sometimes admits 101 or more.
>
> 
>
```cpp
if (active.load() < 100) {
    active.fetch_add(1);
    return true;
}
return false;
```
>
> A colleague suggests striping `active` to speed it up. Respond to the suggestion, fix the bug and say whether ABA matters.

> [!check]- Answer & Why  
> **Do not stripe it.** A hard limit needs one authoritative value. A sum of stripes can change while you are reading it.
>
> **The bug** is that the check and the add are separate steps. Two threads can both see 99.
>
> 
>
```cpp
int old = active.load(std::memory_order_relaxed);
do {
    if (old >= 100) return false;
} while (!active.compare_exchange_weak(
             old, old + 1, std::memory_order_relaxed));
return true;
```
>
> A failed CAS refreshes `old`, so the limit is checked again. Each admitted request must later subtract exactly once.
>
> **ABA is harmless here.** If the count goes 99, 98, 99, then "there is room for one more" is still true. The number holds all the facts the decision needs.
>
> Relaxed is enough only if the counter guards no other data.

### Novel Transfer Challenge

> [!question] The packet inspector  
> Eight capture threads each handle millions of packets per second. A blocklist is replaced once a minute. Suspicious packets go to one alert-writer thread. A dashboard reads the packet total once a second.
>
> 
>
```cpp
// reloader thread
table->clear();
table->load(file);                                // edits in place
version.store(v + 1, std::memory_order_relaxed);

// each capture thread, per packet
version.load(std::memory_order_relaxed);
if (table->blocks(pkt))
    alerts.push(new Alert{pkt});                  // one shared CAS stack
total.fetch_add(1, std::memory_order_relaxed);

// alert writer, in a loop
if (Alert* a = alerts.pop()) { write(a); delete a; }
```
>
> Redesign the three kinds of sharing (table, alerts, total). For each, state why it is safe. Then say how you would test it.

> [!check]- Answer & Why  
> **Table: publish a new one and reclaim the old one later.**
>
> - The reloader builds a complete new table privately, then atomically swaps the pointer.
> - Each capture thread loads the pointer, announces it in its own slot, re-checks the pointer and retries if it changed. It clears the slot after use.
> - The reloader frees an old table only when no slot holds it.
> - Keep the default sequentially consistent ordering on the swap, announce, re-check and scan. Release/acquire alone is not enough for this protocol.
>
> Changing only `version` to release/acquire would still let the reloader edit a table that others are reading.
>
> **Alerts: one SPSC ring per capture thread.**
>
> - Each ring has one producer and one consumer, and the writer polls all eight.
> - This removes the shared `head`, bounds memory and keeps each thread's alerts in order. It does not give a global order.
> - The original stack writes newest first, so old alerts can wait indefinitely under load.
> - Choose a full-ring policy. If capture cannot wait, drop the alert and count the drop.
>
> A subtle point: the original `delete` is not a use-after-free in `pop`, because only one thread ever pops. Adding a second writer would break that.
>
> **Total: padded per-thread stripes.** Updates are frequent and reads are rare. The dashboard value is approximate while packets are arriving.
>
> **Tests:**
>
> - Give each alert a thread ID and sequence number. Check that each is written or counted as dropped, **exactly once**.
> - Feed a known number of packets, join the threads and check the total.
> - Reload the table constantly and use AddressSanitizer to catch early frees. Run ThreadSanitizer separately to catch data races.
> - Show that the tests can fail by planting a bug, then run them repeatedly.
> - Measure speed with audit checks off. Compare the table scheme with a simple lock-based baseline, since announcing on every packet has its own cost.
