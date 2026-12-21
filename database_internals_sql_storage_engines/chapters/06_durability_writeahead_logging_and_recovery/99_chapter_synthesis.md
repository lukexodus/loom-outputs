## Chapter 6 Synthesis: Durability: Write-Ahead Logging and Recovery

The chapter is one argument. A database makes a promise about transactions, chooses to write pages lazily for speed, and then needs a log and a recovery procedure to keep the promise anyway.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Transaction promise: atomicity and durability"] --> B["Buffer policy: steal and no-force"]
    B -->|"steal: disk can be ahead"| U["Unfinished changes must be cancelled or hidden"]
    B -->|"no-force: disk can be behind"| R["Committed changes must be redone"]
    U --> W["Write-ahead rule: log before page, commit record before success"]
    R --> W
    W --> L["Commit latency: group or asynchronous commit"]
    W --> F["Torn pages: full-page images in the log"]
    W --> C["Fuzzy checkpoint: dirty page and transaction tables"]
    C --> A["Analysis: find losers and redo start"]
    A --> RD["Redo: repeat history"]
    F -->|"gives redo an intact page"| RD
    RD --> UN["ARIES undo: reverse losers, write CLRs"]
    UN -.->|"crash again: restart recovery"| A
    RD --> PG["PostgreSQL: no undo pass, row versions hide losers"]
    PG --> V["VACUUM removes dead versions"]
    W --> P["Base backup plus archived WAL: point-in-time restore"]
```

### Side-by-Side Discrimination Table

**Concepts that sound alike**

| Pair | First | Second | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Atomicity vs durability** | All or none of a transaction's changes | Reported success survives a crash | You expect durability to keep work that never committed |
| **Steal vs no-force** | Uncommitted changes *may* reach disk, so you need undo | Committed changes *need not* reach disk, so you need redo | You pair each policy with the wrong repair |
| **Written vs durable** | `write()` handed data to the operating system | A successful `fsync` put it on stable storage | You report success and lose it in a power cut |
| **Page LSN vs recLSN** | Stored on the page: the latest change it contains | Stored in the dirty page table: the earliest change possibly missing on disk | You start redo too late or apply a change twice |
| **Stale page vs torn page** | Old but intact, so log records can bring it forward | Partly old and partly new, so it needs a full image first | Redo trusts a damaged page |
| **Redo vs undo** | Repeats history for winners *and* losers | Reverses losers only | You skip losers in redo and break the state undo expects |
| **Update record vs CLR** | Can be redone and undone | Can be redone, never undone | A crash during recovery causes repeated undo |

**Choices and their failure modes**

| Choice | When it fits | What you risk |
| --- | --- | --- |
| Group commit | Many commits overlap | No loss of safety; little benefit without overlap |
| `synchronous_commit = off` | Losing a short tail of recent work is acceptable | Acknowledged commits disappear after a crash |
| `fsync = off` | Only when the whole database can be rebuilt from elsewhere | Corruption after a power cut or OS crash |
| `full_page_writes = off` | Only if storage guarantees page writes cannot tear | Unrepairable pages |
| Crash recovery | The server stopped but storage survived | Does not reverse a committed mistake |
| Point-in-time restore | A committed mistake, such as a bad `DELETE` | Needs a base backup and unbroken archived WAL; later work is left out |
| Replicas or backups | The disk is destroyed | A replica may copy your mistakes too |

### Interleaved Practice Set

> [!question] Problem 1: One crash, start to finish  
> An ARIES-style engine has this durable log:
>
| LSN | Entry |
| --- | --- |
| 10 | T1 updates page P1 |
| 20 | T2 updates page P2 |
| 30 | Checkpoint: open transactions T1 (last LSN 10) and T2 (last LSN 20); dirty pages P2 (recLSN 20) |
| 40 | T1 updates page P3 |
| 50 | T1 COMMIT |
| 60 | T2 updates page P1 |
>
> P1 was written to disk before the checkpoint and again after LSN 60. P2 and P3 were never written, and their page LSNs on disk are 0. Then the server crashes.
>
> 1. At the time of the checkpoint, what was the oldest log record that had to be kept?
> 2. After analysis, who is the loser and what is in the dirty page table?
> 3. Which updates does redo apply?
> 4. What does undo write?
> 5. The server crashes again after the first CLR is durable. What happens next?

> [!check]- Answer & Why
>
> 1. **LSN 10.** Take the minimum of the checkpoint (30), the smallest recLSN (20), and the first record of the oldest open transaction (T1 at 10). T1 might still have needed undo.
> 2. **T2 is the loser** (last LSN 60). The table is **P2: 20, P3: 40, P1: 60**. Analysis adds P1 even though disk already has the change, because analysis works from the log and does not read pages.
> 3. Redo starts at 20, the smallest recLSN, which is earlier than the checkpoint.
>    - LSN 20: apply, since 0 < 20.
>    - LSN 40: apply, since 0 < 40.
>    - LSN 60: **skip**, since P1's page LSN is already 60.
> 4. Undo follows T2 backward:
>    - A CLR reversing LSN 60, with undoNext = 20.
>    - A CLR reversing LSN 20, with undoNext = none.
>    - END for T2.
> 5. Recovery runs again. Redo replays the first CLR if its page lacks it. Undo sees that CLR at the end of T2's chain, follows undoNext to 20, and reverses only that remaining change.
>
> **Why it matters:** T2's change at LSN 20 is redone and then undone. That is intentional: redo restores the state at the crash, and undo then works from a known state.

> [!question] Problem 2: The missing booking  
> A booking system runs PostgreSQL with `synchronous_commit = off`, `fsync = on`, and `full_page_writes = on`. Each booking is one transaction that marks a seat taken and records a payment. Booking A commits, then booking B. Both customers see "Confirmed". The power fails a moment later.
>
> Which of these can happen after restart?
>
> 1. Neither booking exists.
> 2. A exists but B does not.
> 3. B exists but A does not.
> 4. A's seat is taken but its payment is missing.

> [!check]- Answer & Why  
> **1 and 2 are possible. 3 and 4 are not.**
>
> - Asynchronous commit replies before the flush, so recent acknowledged commits can be lost.
> - The log is flushed in order, so what survives is a prefix. If B's commit record survived, A's earlier one did too.
> - Atomicity still holds. A's two changes share one commit record, so both count or neither does.
>
> If "Confirmed" must survive a crash, keep synchronous commit on for these transactions. Group commit can share the flush cost when bookings overlap.

> [!question] Problem 3: The page that looks up to date  
> After a checkpoint, page P7 is changed at LSN 500 and again at LSN 520. The LSN 520 change is in the lower half of the page. While P7 is being written out, the power fails. On disk, the upper half (including the page header) is new and says page LSN = 520. The lower half is old.
>
> What does redo do with full-page images off? What changes with them on?

> [!check]- Answer & Why  
> **Off:** redo sees page LSN 520, concludes that both changes are present, and skips them. The lower half stays old, and the page is silently corrupt. The log still exists, but the page LSN test relied on a page that was not intact.
>
> **On:** the record at LSN 500, the first change after the checkpoint, carries a copy of the whole page. Recovery restores that image without trusting the damaged page's LSN, then applies LSN 520.
>
> The image was durable before the page write began, so it is available whenever that write can tear.

> [!question] Problem 4: Same crash, two engines  
> Transaction T changes a balance from 500 to 300. The changed page reaches disk, then the server crashes. T had not sent `COMMIT`.
>
> 1. How does an ARIES-style engine get the balance back to 500?
> 2. How does PostgreSQL?
> 3. Suppose instead the client had sent `COMMIT` and received no reply. What should it assume?

> [!check]- Answer & Why  
> The page could reach disk only after T's log record was durable.
>
> 1. **ARIES:** T has no commit record, so it is a loser. Redo repeats history, then undo restores 500 and logs a CLR.
> 2. **PostgreSQL:** the update created a new row version (`xmin` = T) and marked the old one (`xmax` = T). T did not commit, so neither label takes effect. The old version with 500 stays visible, and VACUUM can later remove the dead 300 version. There is no undo pass.
> 3. **Nothing either way.** If the commit record became durable, the balance is 300. Otherwise it is 500. The client should check before retrying, for example by looking up a unique request ID saved in the same transaction. Blindly retrying "subtract 200" could charge twice.

### Novel Transfer Challenge

> [!question] The game console that trades swords  
> A handheld game stores player inventories in storage blocks, and a block write can be cut off halfway when the battery dies. A trade moves a sword one way and gold the other. The developer proposes:
>
> 1. Show "Trade complete!" as soon as `write()` returns for the trade's commit entry.
> 2. Every five minutes, add a checkpoint marker and delete all older log, while some blocks are still waiting to be written.
> 3. After a crash, replay every remaining entry, such as "gold +50".
> 4. Cancel unfinished trades by copying back the whole block as it was before the trade.
> 5. Do not log anything during recovery. If power fails, just start over.
>
> For each rule, describe what can go wrong and how to fix it. Then name one danger that none of these fixes covers.

> [!check]- Answer & Why
>
| Rule | Failure | Fix |
| --- | --- | --- |
| 1 | The commit entry is only in memory, so a completed trade vanishes | Wait for a successful `fsync` through the commit entry |
| 2 | Deleted entries may be the only record of changes missing from disk, or be needed to undo an open trade | Keep everything from the oldest needed point: the minimum of the checkpoint, the smallest recLSN, and the oldest open trade's first entry |
| 3 | A block that already has "gold +50" gets it again | Put an LSN on each block and apply only if block LSN < entry LSN |
| 4 | The old copy wipes out other changes to that block, including committed trades | Reverse only the unfinished trade's individual changes |
| 5 | If recovery writes a block containing "gold −50" and then dies, the next run may subtract again | Log a CLR for each reversal, flush it before writing the block, redo CLRs, and follow undoNext |
>
> **Also required:** the log entries must be durable before their blocks are written. Block LSNs do not help with a half-written block, so log a full copy of each block on its first change after a checkpoint, and restore it before replaying later entries.
>
> Note that rules 4 and the full copy differ. The full copy repairs a damaged block and is followed by replay, which brings back later changes. Rule 4 restores an old block and leaves it there, so later changes are lost.
>
> **Not covered:** if the console itself is destroyed, the log goes with it. That needs a copy elsewhere, such as a cloud backup.

**The chapter in one line:** *make the description of a change durable before relying on it, then after a crash use that description to keep what committed and to cancel or hide what did not.*
