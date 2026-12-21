## write(), the Page Cache, fsync and What a Crash Erases

### Advance Organizer

**Where this fits.** Chapter 0 builds the ground a database stands on. The previous unit (ch00.it04) showed that storage moves data in fixed-size blocks, and that every trip to storage costs far more than touching memory, especially when the trips are random. This unit asks what comes next. When a program says "save this", where does the data sit in the meantime, and what is left if the machine dies?

**The problem it solves.** A database promises that once it says "saved", a power cut cannot undo the change. You can't build that promise until you know what the operating system promises when `write()` returns. The answer is much less than most people assume. Later units on logging and recovery are protocols built on the three ideas introduced here.

**Defaults used.** One block is one page of 4 KiB, and behavior is Linux-style. Other systems differ in details, and the boundary section says where.

| Word | Plain meaning in this unit |
| --- | --- |
| operating system (OS) | The program that manages the machine, its memory and its files. Your program asks it for file work through *system calls* such as `write()`. |
| RAM | Fast working memory. It is **volatile**: its contents vanish when power stops. |
| durable | Still there after a restart. Data is durable only once it sits on the storage device. |
| machine crash | Power loss or an OS panic. RAM is erased and storage keeps whatever already reached it. |

> [!question] Entry Prediction  
> A program calls `write(f, "PAY 500 to Ana\n")`. The call returns success, reporting 15 bytes accepted. One millisecond later the power is cut. After restart, is that 15-byte record in the file?  
> Choose **always**, **never** or **it depends**. Then say what it depends on.

> [!check]- Answer & Why  
> **It depends.** A successful `write()` only means the OS copied the 15 bytes into a RAM-resident copy of the file block. That copy is volatile. If the OS had already flushed it to the device before the power cut, the record survives. If not, the RAM copy is erased and the record is gone. Nothing about the successful return tells you which happened. The rest of the unit makes this precise.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a mailroom)

Imagine handing a letter to a mailroom clerk. The clerk says "got it" and drops the letter in an out-tray. Trucks leave later, in whatever order suits their route, so a letter handed over second may ship first. If the building burns down, every letter still in the tray burns with it. You can instead ask for **registered mail**. The clerk then stands at the desk until a signed receipt comes back from the destination, and only then says "done".

| Mailroom | Computer |
| --- | --- |
| Out-tray | **Page cache**: file blocks held in RAM as 4 KiB pages. A page changed but not yet sent to storage is **dirty**. |
| Clerk saying "got it" | `write()` returning |
| Trucks, in route order | Background **writeback** by the OS (on Linux, by default, dirty data older than about 30 seconds is flushed) |
| Fire | Machine crash erasing RAM |
| Registered mail, wait for receipt | `fsync(f)`: block until f's dirty pages are durable, then return |

#### Stage 2: Representational (one data route, one concrete program)

```mermaid
flowchart LR
    A["Program buffer"] -->|"write call copies bytes, returns at once"| B["OS page cache in RAM - volatile - dirty pages"]
    B -->|"background writeback, any order, or fsync waits for it"| C["Device write cache - may be volatile"]
    C -->|"device flush"| D["Persistent media - durable"]
    X["Machine crash"] -.->|"erases"| B
    X -.->|"erases if volatile"| C
```

Our running program saves a record **R** that is 8 KiB, so it spans two blocks, **Ra** and **Rb**. It then writes a one-block **commit marker C**, meaning "the record above is complete". A recovery program will trust C. The blocks sit at byte offsets 0, 4096 and 8192. `write_at(f, offset, bytes)` writes at a byte offset.

**Program P1 (no barrier)**

```
1  f = open("ledger.bin")             # create empty file
2  write_at(f, 0,    R)               # 8 KiB: blocks Ra, Rb
3  write_at(f, 8192, C)               # 4 KiB: block C
4  close(f)                           # close does NOT flush to storage
```

**Program P2 (barrier between)**

```
1  f = open("ledger.bin")
2  write_at(f, 0,    R)
3  fsync(f)                           # wait: Ra, Rb durable
4  write_at(f, 8192, C)
5  fsync(f)                           # wait: C durable
6  close(f)
```

**Worked example, P1.** *Rule used: every dirty block may or may not have reached storage, independently.*

1. After line 1 there is nothing dirty, so the possible state is the empty file. Count: 1.
2. After line 2, Ra and Rb are dirty. Each is present or absent, so there are $2 \times 2 = 4$ states: none, Ra only, Rb only, both. The second case is a **partial write**: one call, half landed. Count: 4.
3. After line 3, Ra, Rb and C are all dirty. That gives $2^3 = 8$ states. Some contain C but not all of R. Landing out of issue order is a **reordered write**. Count: 8.
4. After line 4, `close` flushed nothing, so the count is still 8.

Now define the invariant with the logic you know: $\text{safe} = \text{NOT } C \text{ OR } (Ra \text{ AND } Rb)$. In words, if the marker is present, the whole record must be present.

| Ra | Rb | C | safe? |
| --- | --- | --- | --- |
| 0 | 0 | 0 | true |
| 1 | 0 | 0 | true |
| 0 | 1 | 0 | true |
| 1 | 1 | 0 | true |
| 0 | 0 | 1 | **false** |
| 1 | 0 | 1 | **false** |
| 0 | 1 | 1 | **false** |
| 1 | 1 | 1 | true |

**3 of the 8 states are unsafe.** In each, recovery would see the marker "complete" over a missing or torn record.

**Worked example, P2.** A crash *during* a line behaves like a crash after the previous line, because the fsync has not returned yet.

| Crash after line | Possible states | Count |
| --- | --- | --- |
| 1 | empty | 1 |
| 2 | any subset of {Ra, Rb} | 4 |
| 3 (fsync returned) | exactly {Ra, Rb} | **1** |
| 4 | {Ra, Rb} or {Ra, Rb, C} | 2 |
| 5 | exactly {Ra, Rb, C} | 1 |
| 6 | exactly {Ra, Rb, C} | 1 |

*Causal rationale.* fsync at line 3 does not return until Ra and Rb are durable, and line 4 does not start until it returns. So C cannot be durable while R is missing. In every row the state with C present also has both R blocks.

#### Stage 3: Abstract

> **Crash-state rule.** For a crash injected after line $k$, the possible post-crash states are the *durable base* (everything covered by an fsync that has returned) plus *any subset* of the blocks dirtied since. A program is crash-safe only if **for every** crash point and **for every** such state, the invariant holds.

**Faded Example 1.** Program P3 omits the last fsync: lines 1 to 4 are as in P2, then `5 close(f)`.

> [!question]  
> Fill in the possible states and the count after lines 3, 4 and 5. Is the invariant "if C then R complete" violated at any line?

> [!check]- Answer & Why  
> After line 3: exactly {Ra, Rb}, count 1. After line 4: {Ra, Rb} or {Ra, Rb, C}, count 2. After line 5: still 2, because `close` is not a barrier. The invariant is never violated. Every state that contains C also contains Ra and Rb, because the only barrier that matters (line 3) came before C was written. The missing final fsync costs *durability of C*, not *safety*. The ledger may lose the commit, but it never shows a commit over a torn record.

**Faded Example 2.** Program P4 swaps the order and uses one fsync: `write_at(f,8192,C)`, `write_at(f,0,R)`, `fsync(f)`.

> [!question]  
> Between the second write and the fsync returning, how many states are possible, and how many are unsafe? Does it help that the program issued C first?

> [!check]- Answer & Why  
> Same blocks, same count: $2^3 = 8$ states, 3 unsafe, because the unsafe set depends only on which blocks are dirty and not on issue order. Issue order is not a promise about landing order. The program's order has no force without a barrier. After the fsync returns, there is 1 state and it is safe.

### First-Principles Mechanism & Misconceptions

**Why the OS behaves this way.** Recall the cost from it04. A trip to storage is expensive, and random trips cost more than sequential ones. If `write()` waited for the device, every small write would pay a full trip. Instead the OS takes a cheap RAM copy, returns, and decides *later* how to flush. It can batch neighbouring blocks and sort pending blocks by position on the device so the trips become more sequential. That sorting is exactly why landing order differs from issue order. The speed and the lack of any ordering promise have the same cause.

**Misconception 1: "A successful `write()` means the data is on disk."**

> [!question]  
> **Predict.** Save the script below as `fsync_timing.py` and run `python3 fsync_timing.py` in your home folder (not `/tmp`, which on some systems is RAM-backed and makes fsync nearly free). It writes 200 records twice, once with fsync after each and once without. Which run is faster, and by roughly how much?
>
> 
>
```python
import os, time

def run(name, sync_each):
    fd = os.open(name, os.O_WRONLY | os.O_CREAT | os.O_TRUNC)
    t0 = time.perf_counter()
    for i in range(200):
        os.write(fd, b"PAY 500 to Ana\n")
        if sync_each:
            os.fsync(fd)
    t1 = time.perf_counter()
    os.close(fd)
    os.remove(name)
    return (t1 - t0) * 1000

print("write only    :", round(run("t1.tmp", False), 2), "ms")
print("write + fsync :", round(run("t2.tmp", True), 2), "ms")
```

> [!check]- Answer & Why  
> **Refute.** The write-only run is far faster. In one test run it took 0.08 ms against 17.0 ms with fsync, about 200 times slower. Your numbers will differ with the device, but the gap is large. If `write()` waited for the device, the two runs would cost about the same. The gap shows that `write()` returns *before* any trip to storage.  
> **Repair.** A successful `write()` means "the OS accepted a copy and other programs will now *see* these bytes". That is **visibility**, not **durability**. Durability begins when fsync returns, and fsync is the expensive part.

**Misconception 2: "Writes reach disk in the order the program issued them."**

> [!question]  
> **Predict.** In P1 the program wrote R and then C. After a power cut, which of the 8 states are impossible if the OS preserved issue order? Is that set the real one?

> [!check]- Answer & Why  
> If issue order were preserved, then C landing would imply R had landed. Only the states without C, plus {Ra, Rb, C}, would remain, which is 5 states, and the unsafe ones would vanish.  
> **Refute.** The OS sorts and batches pending pages by position, and the device reorders its own queue. So all 8 states are possible, and the 3 unsafe ones are real.  
> **Repair.** Order exists only where you build it. The pattern is: write A, fsync, then write B. Order is not a property of `write()`.

**Boundary conditions: where this model weakens.**

- **Which crash.** Killing only the *program* (for example `kill -9`) does not erase the page cache, so the OS still flushes it. Only a machine crash erases RAM.
- **fsync is only as strong as what honors it.** A device whose write cache is volatile but reports "done" early breaks the barrier. A system with flushing turned off does too. On macOS, `fsync` alone does not force the device cache to flush, and `F_FULLFSYNC` is the stronger call.
- **A file's name lives in its folder, which is itself data.** A newly created file may need the folder fsynced too (a later unit goes deeper).
- **If fsync returns an error, treat the data as not safe.** Do not assume a retry repairs it.
- **Real systems are often better than the model.** Many filesystems keep some ordering. A program may rely only on what the contract promises.

### Contrasting Cases

| Case | Barrier? | States if crash hits before the last fsync returns | Verdict |
| --- | --- | --- | --- |
| **P1**: write R, write C, close | none | 8, of which 3 unsafe | Unsafe |
| **P2**: write R, **fsync**, write C, fsync | between R and C | at most 2 once R is fsynced | Safe |
| **P5**: write R, write C, **one fsync** at the end | only after both | 8 until it returns, 3 unsafe | Unsafe at crash points before the fsync returns, safe after |
| **Non-example**: P1, but the *process* is killed after line 3 | none | the page cache survives, so all 3 blocks reach storage | Not this unit's crash |

**What varies and what stays fixed.** Where the barrier sits decides the safety, not the number of fsyncs. P5 has an fsync but still allows a torn record. Safe means the invariant holds at *every* crash point. The non-example shows that "crash" must be specified, because a killed program and a cut power cord behave differently.

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** In your own words, what does `write()` do with the bytes, and what does `fsync()` add? Name where the data lives in between and what happens to it in a machine crash.

> [!check]- Answer & Why  
> `write()` copies the bytes into dirty pages in the OS page cache in RAM and returns at once. The data is visible to readers but not durable. In a machine crash that RAM is erased. `fsync()` blocks until the file's dirty pages have been stored durably on the device. It acts as a barrier, so anything written before it is durable before anything after it begins. Understanding both calls as "cheap copy" versus "wait for storage" explains their cost difference.

> [!question]  
> **Discrimination.** The invariant is "if C is present, R is complete". Which snippets are crash-safe at *every* crash point?  
> A. write R, write C, fsync  
> B. write R, fsync, write C, fsync  
> C. write C, write R, fsync  
> D. write R, close, reopen, write C, fsync

> [!check]- Answer & Why  
> Only **B** is safe. A, C and D each have a window where R and C are both dirty with no barrier between them, so any subset can land. D's `close` is not a barrier. C's issue order does not matter. A and C become safe only *after* the final fsync returns, and the requirement is every crash point.

> [!question]  
> **Novel transfer.** A file holds 3 blocks of old data (AAA). A program overwrites it in place with new data (BBB), a single 12 KiB write. (a) After the write returns but before any fsync, how many different file contents are possible? (b) After a later fsync returns? (c) Does adding that fsync make the update all-or-nothing?

> [!check]- Answer & Why  
> (a) Each block is old or new, independently: $2^3 = 8$ contents, including mixes such as ABA. (b) Exactly 1: BBB. (c) **No.** A crash before the fsync returns still allows all 8 mixes. fsync only guarantees the state *after* it returns. Making an update all-or-nothing needs a protocol built on top, which later units cover.

> [!question]  
> **Spiral link (ch00.it04).** (1) Using what you know about random versus sequential trips, why might the OS flush block 900 before block 12 even though block 12 was written first? (2) Why does fsync after every record cost so much more than one fsync after 200 records?

> [!check]- Answer & Why  
> (1) Sorting pending blocks by position on the device turns scattered, expensive random trips into more sequential ones, which is cheaper, so landing order follows efficiency. (2) Each fsync forces its own wait for the device, so 200 fsyncs mean 200 full waits. One fsync after 200 records pays for one wait and lets the OS batch neighbouring blocks. The price is that the unsynced records are at risk until that fsync returns.

### Retention Anchors

**Lean primitives**

- `write()` = copy into the volatile page cache, then return (visibility without durability).
- `fsync(f)` = wait until f's dirty pages are durable, and act as a barrier.
- Post-crash state = durable base plus **any subset** of the blocks dirtied since.

**Causal links**

- Cheap RAM copy leads to a fast `write()`, which leads to no durability promise.
- Efficient flush order (sorting by position) leads to landing order differing from issue order, so writes can be partial or reordered.
- fsync returning leads to everything before it being durable, so a later write cannot beat an earlier one.
- Safe means the invariant holds for **every** crash point and **every** state.

**Refuted misconceptions**

- "Successful `write()` means on disk" is false. It means accepted into RAM.
- "Writes land in issue order" is false. Only an fsync barrier creates order.

**Boundary:** fsync is only as strong as the filesystem and device that honor it.
