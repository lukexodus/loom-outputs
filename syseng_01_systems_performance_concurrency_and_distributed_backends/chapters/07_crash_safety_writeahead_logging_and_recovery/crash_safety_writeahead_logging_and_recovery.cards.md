---
deck: Learning::syseng_01_systems_performance_concurrency_and_distributed_backends
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Missing fsync] A server calls `write()`, gets success, replies `OK`, then its process is killed. Why can the data still survive?

A: The kernel already holds the bytes in the page cache, which outlives the process.

Extra: A process crash destroys process memory, not kernel memory; power loss destroys both.

---

Q: [Ch7 / Missing fsync] A store passes thousands of `kill -9` tests. Why is this no evidence that it survives power cuts?

A: `kill -9` leaves the page cache intact, so unsynced data can still reach the device.

Extra: To test power loss, the unsynced data must actually be discarded or modeled as lost.

---

Q: [Ch7 / Durability Path] `fflush` vs `fsync`: how deep does each push data?

A: `fflush` moves it from the process buffer to the page cache. `fsync` moves a file's data to stable storage.

Extra: With buffered stdio, you need `fflush` first because `fsync` cannot see bytes still in your process.

---

Q: [Ch7 / Durability Path] `fsync` vs `fdatasync`: what may `fdatasync` skip?

A: Metadata that is not needed to read the data back, such as timestamps.

Extra: A file size change is needed for retrieval, so `fdatasync` must still persist it.

---

Q: [Ch7 / Directory Entries] You create a file, write it and `fsync` it. Why can it still be missing after a power cut?

A: Its name lives in the parent directory, which has not been synced.

Extra: File contents and directory entries need separate durability steps.

---

Q: [Ch7 / Failed Sync] Why is retrying a failed `fsync` until it succeeds unsafe?

A: The failed pages may be marked clean, so a later `fsync` can succeed without ever writing them.

Extra: Treat a failed sync as fatal and acknowledge nothing that depended on it.

---

Q: [Ch7 / Durability Boundaries] Your code calls `fsync` on macOS. What failure can still lose the data?

A: Power loss while the data is still in the drive's volatile cache.

Extra: `F_FULLFSYNC` asks the drive to flush that cache; every guarantee still assumes the hardware obeys.

---

Q: [Ch7 / Write-Ahead Rule] Why must a change be durable before any reader can see it, not only before the writer gets `OK`?

A: A reader may act on the value, and a crash could then erase it. A read cannot be recalled.

Extra: The invariant is durable before visible.

---

Q: [Ch7 / Write-Ahead Rule] LSN 5 is `SET x=1` and LSN 6 is `SET x=2`, but memory applies 6 and then 5. What goes wrong after a restart?

A: Clients saw `x=1`, but replay produces `x=2`.

Extra: Apply order must match log order, even when both records are durable.

---

Q: [Ch7 / Write-Ahead Rule] A client's connection drops before `OK` arrives. Why can't it conclude the write failed?

A: The server may have made the change durable and crashed, or lost the connection, before replying.

Extra: Blindly retrying a non-idempotent operation can therefore apply it twice.

---

Q: [Ch7 / Record Framing] A log record arrives through one `write` call. Why does it still need length and checksum framing?

A: A crash can leave only part of it, or damaged bytes, on disk.

Extra: One system call does not mean all-or-nothing persistence.

---

Q: [Ch7 / Record Framing] Why check the length field against a maximum before reading or allocating the payload?

A: The length may be corrupt and could trigger a huge allocation or a bad read.

Extra: The CRC cannot be checked until the length has told you which bytes to read.

---

Q: [Ch7 / Record Framing] CRC vs LSN: which catches an intact old record sitting in the wrong position?

A: The LSN. The record's CRC can pass while its sequence number breaks the consecutive order.

Extra: CRC tests the bytes; LSN tests the position.

---

Q: [Ch7 / Record Framing] A record's CRC passes, yet the stored value is wrong. How is that possible?

A: The value was already wrong when it was encoded and checksummed.

Extra: A CRC detects changes to bytes after computation, not application bugs before it.

---

Q: [Ch7 / Record Framing] The last three acknowledged records vanish cleanly from the log's end. Why can recovery's CRC and LSN checks pass?

A: The remaining records form a valid consecutive prefix, and nothing in it shows that more should exist.

Extra: Detecting this needs outside evidence, such as a test client's record of acknowledged writes.

---

Q: [Ch7 / Recovery] Recovery finds a torn final record and ignores it without truncating. How can this lose later writes?

A: New records are appended behind the junk, and the next recovery stops before reaching them.

Extra: Truncate and sync before accepting new appends.

---

Q: [Ch7 / Recovery] With one record appended and synced at a time, why refuse to start when an intact newer record follows a bad one?

A: The bad record is not a torn tail: it is mid-log damage, and truncating there could erase acknowledged writes.

Extra: Preserve the file for repair rather than inventing a state that skips the damaged record.

---

Q: [Ch7 / Recovery vs Group Commit] A batch is written, but power fails before its sync returns. Record 3 is damaged and record 4 is intact. Why can this be a legitimate torn tail?

A: Parts of an unsynced write may persist out of order, and none of that batch was acknowledged.

Extra: A tail rule designed for one-record appends must be widened to the batch, or recovery may wrongly refuse to start.

---

Q: [Ch7 / Recovery] A process crashes after `write` but before `fsync`. Why must recovery sync the replayed records before serving them?

A: They may exist only in the page cache, so a later power cut could erase state that clients have already seen.

Extra: Being readable after a restart does not prove that data is durable.

---

Q: [Ch7 / Recovery] Torn tail vs read error: why must a read error not trigger truncation?

A: A read error means the bytes could not be read, not that an append was unfinished.

Extra: Truncating on an I/O error can destroy valid acknowledged records, so refuse to start.

---

Q: [Ch7 / Group Commit] Each write does its own 5 ms `fsync` under one log lock. What is the approximate throughput ceiling?

A: About 200 writes per second (1 / 0.005 s).

Extra: More threads only lengthen the queue; batching 50 writes per sync raises the ceiling toward 10,000 per second.

---

Q: [Ch7 / Group Commit] Why must the writer capture the batch's highest LSN before starting the sync?

A: Records appended during the sync may not be covered by it.

Extra: Reading the latest LSN afterwards can advance `durable_lsn` past what is actually durable.

---

Q: [Ch7 / Group Commit] Throughput vs latency: what does group commit improve?

A: Throughput, by sharing one sync across many writes. A write still waits for a covering sync.

Extra: Arriving during another batch's sync can make a write wait for that one and then its own.

---

Q: [Ch7 / Group Commit] An event loop runs `fdatasync` directly. Why do unrelated clients stall?

A: The call blocks the only thread that serves their events.

Extra: Move the sync to a writer thread and release queued replies once `durable_lsn` covers them.

---

Q: [Ch7 / Group Commit] Why bound buffered bytes and queued replies when syncs are asynchronous?

A: If writes arrive faster than syncs complete, pending work otherwise grows without limit.

Extra: Moving the wait off the event loop does not add storage capacity, so apply backpressure.

---

Q: [Ch7 / Snapshots] Why sync a temporary snapshot file before renaming it over the old one?

A: Otherwise the new name may survive a power cut while its contents are incomplete or missing.

Extra: Atomic rename controls which file the name shows, not whether that file's data is durable.

---

Q: [Ch7 / Snapshots] Why sync the directory after the rename but before deleting the covered log?

A: A power cut could otherwise restore the old snapshot name while the log needed with it is gone.

Extra: Delete old recovery state only after its replacement is durably reachable.

---

Q: [Ch7 / Log Compaction] A snapshot covers LSN 900 while the log has reached LSN 950. What must compaction keep?

A: Records 901 through 950.

Extra: A snapshot replaces only the history it actually contains.

---

Q: [Ch7 / Log Compaction] A new log is renamed into place, but the server keeps its old file descriptor. Where do new appends go?

A: To the old file, which no longer has that name and will not be found on restart.

Extra: A descriptor follows the file object, not the pathname.

---

Q: [Ch7 / Snapshots] Why store the snapshot data and its covered LSN in the same atomically replaced file?

A: So a crash cannot pair new data with an old position, or old data with a new one.

Extra: A wrong position makes recovery repeat or skip records.

---

Q: [Ch7 / Crash Injection] Your crash harness has never failed. What should you do before trusting it?

A: Plant a durability bug, such as a removed `fsync`, and confirm the harness catches it.

Extra: The crash model must be able to lose what the planted bug leaves unprotected.

---

Q: [Ch7 / Crash Injection] You move `fsync` outside the log lock. Which interleaving must a test now force?

A: An append that arrives while the flush is in progress.

Extra: This exposes code that credits the flush with records it may not cover.

---

Q: [Ch7 / Crash Injection] Why should a crash test crash again during or after recovery?

A: Recovery modifies files, so an interrupted or unsynced repair can break the next startup.

Extra: Recovery must be safe to rerun from any point at which it stops.
