---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Workbench] Who handles a backslash command, and who handles an SQL statement?
A: `psql` itself handles backslash commands. SQL is forwarded to the server.
Extra: Backslash commands are client features, so they only work in `psql`, not in other clients.

---

Q: [Ch0 / Workbench] You press Enter and the prompt changes to `-#`. Did the statement run, and what are your two options?
A: No, `psql` is still waiting for the rest of the statement. Finish it (for example with `;`), or type `\r` to discard it.
Extra: The prompt, not the Enter key, tells you whether the statement was sent.

---

Q: [Ch0 / Workbench] A script load prints several errors. Which one do you fix first, and why?
A: The first one, then reset and reload.
Extra: Later errors are often consequences of the first failure, such as a table that never got created.

---

Q: [Ch0 / Workbench] `psql:file:N:` reports an error and shows `LINE 1`. Where do you look in your file?
A: Go to line N and search at or above it for the quoted text. `LINE 1` is relative to the statement that was sent.
Extra: The file line number says where the statement starts. The in-statement line number does not.

---

Q: [Ch0 / Workbench] A syntax error points at a line that looks fine. Where is the real fault likely to be?
A: Just before it, such as a missing `;`, a missing `,` or an unclosed quote or bracket.
Extra: The parser only notices when the next token cannot continue what came before.

---

Q: [Ch0 / Workbench] Your practice database is half-built and inconsistent. Do you patch it by hand or reset and seed?
A: Reset, then seed from your script files.
Extra: The scripts are the recipe. A hand patch creates state no script reproduces, so you could never rebuild it.

---

Q: [Ch0 / Sets, Bags, Tuples] What does a bag remember that a set forgets, and what does a list remember that a bag forgets?
A: A bag remembers counts. A list remembers positions.
Extra: Each step up keeps more information. Going down discards it.

---

Q: [Ch0 / Sets, Bags, Tuples] Equal lists always give equal bags. Why does the reverse fail?
A: A bag forgets order, so `[a, b]` and `[b, a]` are equal as bags but different as lists.
Extra: Forgetting information can only merge distinct things, never split them. The same holds from bags to sets.

---

Q: [Ch0 / Sets, Bags, Tuples] Two tables each hold the row `(Ana, 10)` twice. How many copies does a bag union hold, and how many does a set union hold?
A: Bag union holds 4 copies ($m + n$). Set union holds 1.
Extra: A bag union adds counts. A set union only records presence.

---

Q: [Ch0 / Sets, Bags, Tuples] A tuple appears 3 times in A and 2 times in B. What is left after A − B as bags, and after A − B as sets?
A: Bags leave 1 copy ($\max(3-2, 0)$). Sets leave none.
Extra: In set difference, a single appearance in B removes the tuple altogether.

---

Q: [Ch0 / Sets, Bags, Tuples] Why does "the first row" of a table need an explicit sort, and what else must you settle?
A: Rows have no natural position. A sort imposes an order, and a tiebreaker must settle rows that tie.
Extra: Without a tiebreaker, "first" can differ between runs.

---

Q: [Ch0 / Sets, Bags, Tuples] A table has three identical sale rows of $10. You remove duplicates and then sum. What goes wrong?
A: The total drops from $30 to $10, because removing duplicates changed the counts.
Extra: Deduplication is never automatically harmless. It also distorts averages and percentages.

---

Q: [Ch0 / Predicates] Compare the evidence needed to refute "every item satisfies P" and to confirm "some item satisfies P".
A: Refuting "every" needs one counterexample. Confirming "some" needs one witness.
Extra: The reverse directions are expensive. Confirming "every" means checking all items, and refuting "some" means ruling out all of them.

---

Q: [Ch0 / Predicates] What is the opposite of "all students passed"?
A: "At least one student did not pass". It is not "no student passed".
Extra: NOT in front of "every" becomes "there exists one that does not".

---

Q: [Ch0 / Predicates] Rewrite `NOT (A AND B)`.
A: `(NOT A) OR (NOT B)`.
Extra: Negate each part and swap AND with OR. Writing `(NOT A) AND (NOT B)` is the classic error.

---

Q: [Ch0 / Predicates] Negate `age >= 50 AND score <= 21`.
A: `age < 50 OR score > 21`.
Extra: The opposite of `>=` is `<`, and the opposite of `<=` is `>`. The AND flips to OR.

---

Q: [Ch0 / Predicates] "Every order in the table was shipped" evaluates to true. Why should you check for emptiness before celebrating?
A: With zero orders there is no counterexample, so "every" is vacuously true.
Extra: A surprising "all clear" can mean the collection is empty and the check never ran on anything.

---

Q: [Ch0 / Predicates] You evaluate a statement and your hand-written negation, and both come out true. What does that tell you?
A: Your negation is wrong, because a statement and its negation always have opposite values.
Extra: Use this as a built-in sanity check on any negation you write.

---

Q: [Ch0 / Bytes and Blocks] An item sits at byte offset 10,000 and blocks are 4 KiB. Which block holds it, and where inside the block?
A: Block 2, at position 1,808 ($10000 = 2 \times 4096 + 1808$).
Extra: Block number is offset ÷ block size, rounded down. The remainder is the position inside the block.

---

Q: [Ch0 / Bytes and Blocks] 100-byte records cannot cross block boundaries. How many fit in a 4 KiB block, and how many blocks hold 1,000 records?
A: 40 records per block, and 25 blocks.
Extra: Round down when counting items per block, and round up when counting blocks needed.

---

Q: [Ch0 / Bytes and Blocks] Why does reading one byte cost at least one block's worth of time?
A: Storage moves whole blocks, so the smallest possible read is one block.
Extra: Making an item smaller than a block does not reduce the cost of fetching it.

---

Q: [Ch0 / Bytes and Blocks] Why can reading many blocks in order beat fetching a few scattered blocks?
A: Jumping to a new location costs more than continuing from where you are, so the jump overhead can outweigh the extra blocks.
Extra: This is why data used together should sit together. Fewer blocks and fewer jumps mean less time.

---

Q: [Ch0 / Bytes and Blocks] How do SSDs change the random-versus-sequential tradeoff?
A: They narrow the gap without removing it, and they remain much slower than memory.
Extra: Treat the device latency figures as rough, one-request-at-a-time read estimates, not precise predictions.

---

Q: [Ch0 / write() and fsync] A program's `write()` returns success. What has actually happened?
A: The data was copied into the volatile page cache in RAM and the call returned. It is visible to readers but not durable.
Extra: A cheap RAM copy makes `write()` fast, and that is exactly why it makes no durability promise.

---

Q: [Ch0 / write() and fsync] Why can blocks reach disk in a different order from the order your program issued the writes?
A: The system flushes in whatever order is efficient, such as sorted by disk position, so landing order differs from issue order and some writes may land while others don't.
Extra: Only an fsync barrier creates ordering.

---

Q: [Ch0 / write() and fsync] After a crash, what states can the disk be in?
A: The durable base plus any subset of the blocks dirtied since.
Extra: That includes states where a later write survived and an earlier one did not.

---

Q: [Ch0 / write() and fsync] Beyond making data durable, what ordering guarantee does `fsync(f)` give?
A: It acts as a barrier: everything before it is durable before anything after it, so a later write cannot beat an earlier one.
Extra: fsync turns a "maybe any subset" world into a "this prefix is safe" world.

---

Q: [Ch0 / write() and fsync] A program writes a data block, then a "commit" flag block, with no `fsync` between them, and crashes. What is the worst surviving state, and what is the fix?
A: The flag is on disk but the data is not, so the commit points at missing data. The fix is to `fsync` after the data and before writing the flag.
Extra: The subset rule allows the flag block to land alone.

---

Q: [Ch0 / write() and fsync] What does it mean for a write protocol to be "safe"?
A: Its invariant holds at every crash point and in every possible surviving state.
Extra: One clean test run only samples a single crash outcome, so it cannot show safety.

---

Q: [Ch0 / write() and fsync] What limits the strength of an `fsync` guarantee?
A: It is only as strong as the filesystem and device that honor it.
Extra: A device that acknowledges a flush it has not completed breaks the promise below your program.

---

Q: [Ch0 / Finding Things] You need exact-key lookups only, versus range queries and "next larger key". Which structure for each?
A: Exact-key only suits hash buckets. Ranges and "next larger key" suit sorted data with binary search plus a forward read.
Extra: A hash function scatters neighboring keys across unrelated buckets, so order is lost.

---

Q: [Ch0 / Finding Things] Why does doubling the data add only one probe to binary search?
A: Each probe halves the remaining range, so twice the data needs just one more halving (1,000 → 10 probes, 2,000 → 11).
Extra: Cost grows with the logarithm of size, not with size.

---

Q: [Ch0 / Finding Things] Binary search ends with `low > high`. What do you know?
A: The target is absent, and `low` is the position of the first key larger than the target.
Extra: That position is useful as the starting point of a range scan.

---

Q: [Ch0 / Finding Things] Why does binary search on an unsorted list silently fail?
A: The discard step assumes everything on one side of `mid` is smaller, and on unsorted data it can throw away the half that holds the target.
Extra: It reports "absent" with no error, which makes the bug hard to spot.

---

Q: [Ch0 / Finding Things] A binary search loop sets `low = mid` instead of `low = mid + 1`. What can go wrong?
A: The range may stop shrinking, so the loop can repeat forever.
Extra: `mid` has already been checked and ruled out, so the update must move past it.

---

Q: [Ch0 / Finding Things] What invariant makes a two-list merge correct, and what bounds its work?
A: Every output entry is ≤ everything still waiting in either list, and each entry is output exactly once. So work ≤ length(A) + length(B).
Extra: Compare the fronts, output the smaller, advance. No entry is ever revisited.

---

Q: [Ch0 / Finding Things] A key hashes to a bucket that contains an entry. Does that prove your key is present?
A: No. Different keys can share a bucket, so you must compare the actual keys inside the bucket.
Extra: The same key always gives the same bucket, but the same bucket does not imply the same key.

---

Q: [Ch0 / Trees and Graphs] Why does a cycle make an ordering impossible?
A: A cycle means some node must come before itself, so no valid ordering exists.
Extra: Conversely, with no cycle some unwritten node is always ready, so an ordering can be built step by step.

---

Q: [Ch0 / Trees and Graphs] Two graphs use the same lines: A→B, B→C, plus either C→A or A→C. Which can be ordered, and why?
A: The one with A→C. The one with C→A forms a cycle A→B→C→A.
Extra: Arrowheads matter, so direction is not decoration.

---

Q: [Ch0 / Trees and Graphs] A graph is connected. Must it contain a cycle?
A: No. A→B→C is connected and acyclic, because a cycle needs a way back along the arrows.
Extra: Connectivity ignores direction, but cycles depend on it.

---

Q: [Ch0 / Trees and Graphs] The root has edges to B and C, and both B and C point to D. Is this a tree?
A: No. A tree has exactly one path from the root to each node, and D has two.
Extra: Sharing a child turns a tree into a more general directed graph.

---

Q: [Ch0 / Trees and Graphs] When do you work top-down, and when bottom-up? Which fits computing the total size of a folder?
A: Work top-down when information flows downward. Work bottom-up when a parent needs its children's results. Folder size is bottom-up.
Extra: A folder's total depends on its contents' totals, so the leaves must be computed first.

---

Q: [Ch0 / Concurrency] Two workers each read a balance of 100, add 10 and write it back. What is the final balance, and what is it called?
A: 110 instead of 120. It is a lost update, caused by a stale read.
Extra: The value read can go stale during the gap between the read and the write.

---

Q: [Ch0 / Concurrency] How many valid interleavings exist for two workers with two steps each?
A: 6, from choosing which 2 of the 4 slots hold one worker's steps ($\binom{4}{2}$).
Extra: An interleaving is any merge that preserves each worker's own step order.

---

Q: [Ch0 / Concurrency] Why must a lock cover the whole read-modify-write instead of only the write?
A: The danger is the gap between read and write. The lock must be held across the whole gap, or the value read can go stale.
Extra: Mutual exclusion over the entire stretch removes the bad interleavings.

---

Q: [Ch0 / Concurrency] `balance = balance + 10` is one line. How many steps touch shared data?
A: At least two, a read and then a write.
Extra: Count touches of shared data, not lines of code.

---

Q: [Ch0 / Concurrency] Your concurrent tests all pass. Why does that not prove there is no race?
A: Tests sample only some interleavings, while safety must hold for all of them.
Extra: A rare bad order can still show up often at high volume. One in a million occurs about 10 times a day at 10 million operations.
