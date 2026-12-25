---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Principals] `can_read` is logically correct, but the server builds the principal from a user ID typed into the request. Why is access still unsafe?
A: The rule is applied to whoever the caller claims to be, so it can protect the wrong person.
Extra: The predicate is only as correct as its inputs, so identity must be verified server-side.

---

Q: [Ch07 / Tenant Gate] Two customers each have a group named `finance`, and `can_read` checks only group overlap. What check is missing?
A: A tenant match that must pass before any user or group grant counts.
Extra: Without it, identical group names cross customer walls.

---

Q: [Ch07 / Deny by Default] A chunk arrives with no ACL metadata. How does the symptom under a strict default differ from that under a permissive one?
A: Strict gives a visible missing result. Permissive gives a silent leak.
Extra: Deny by default means every grant needs positive evidence.

---

Q: [Ch07 / Explicit Blocks] A source says "all staff except contractors", but your rule can only express allows. What ACL should you ingest for now?
A: An empty one, until the rule can express the exception.
Extra: Copying only "all staff" would grant any contractor who belongs to that group.

---

Q: [Ch07 / Recall Collapse] A search covers 100,000 chunks, the principal may read 2,000, and $k=5$. What post-filter fetch depth $k'$ gives 5 survivors on average?
A: $s = 0.02$, so $k' = 5/0.02 = 250$.
Extra: This assumes permission is unrelated to similarity, and it does not give every query 5 results.

---

Q: [Ch07 / Recall Collapse] The index grows tenfold while one tenant's data and the fetch depth $k'$ stay fixed. What happens to that tenant's average post-filter survivors?
A: Before the cap at $k$, they fall to about one tenth, because selectivity $s$ fell tenfold.
Extra: [Inference] This estimate holds only if the new chunks do not change the link between permission and similarity.

---

Q: [Ch07 / Recall Collapse] Permitted evidence exists, but a post-filtered RAG system abstains. How could permissions cause this without any wrong access decision?
A: Forbidden chunks took the places in the top $k'$, so the permitted evidence was never fetched.
Extra: [Inference] Based on observed patterns of LLM behavior, a model given too little evidence may abstain, but it may also answer anyway.

---

Q: [Ch07 / Delete Test] A user's answer is identical before and after deleting forbidden documents, but the "results found" count drops. Does the system pass?
A: No. The count is observable and depended on forbidden documents.
Extra: A clean answer is only one of the outputs.

---

Q: [Ch07 / Post-Filter Leaks] You move the post-filter from after the reranker to right after search. Why is this still not a complete fix?
A: Search has still ranked forbidden chunks, so signals such as survivor counts, timing or shared statistics can remain.
Extra: [Inference] The move protects later sinks such as the reranker, but not effects created during search.

---

Q: [Ch07 / Lexical Pre-Filter] When $k$ permitted chunks match, why does pre-filtering return $k$ while over-fetching may not?
A: Pre-filtering checks before the cut (check → score → cut). Over-fetching still cuts before checking.
Extra: Over-fetching only makes starvation less frequent.

---

Q: [Ch07 / BM25 Statistics] Only permitted chunks are returned, but $N$, $df$ and $avgdl$ cover all tenants. What can still leak?
A: Other tenants' content can change the scores and therefore the ranking.
Extra: The statistics scope should be the tenant at minimum, or the allowed set when stricter.

---

Q: [Ch07 / Filtered HNSW] As the allowed fraction shrinks, how does the failure of prune differ from that of pass-through?
A: Prune fragments the graph and silently loses recall. Pass-through walks farther and adds latency.
Extra: Pruning removes routes between allowed nodes, while pass-through keeps them at the cost of extra visits.

---

Q: [Ch07 / Filtered Vector Search] A principal may read 300 of 2,000,000 vectors. Which search strategy should you consider first?
A: Exact search over the allowed set $A$.
Extra: [Inference] The crossover size depends on the system, so measure it; the fallback must also stay inside $A$.

---

Q: [Ch07 / Filtered Search Health] Why can a filtered vector query be fast and still unhealthy?
A: It can finish quickly after failing to reach relevant allowed nodes.
Extra: [Inference] Comparing against exact search over the allowed set exposes this recall loss.

---

Q: [Ch07 / Tenant Isolation] What enforces the tenant boundary in index-per-tenant that differs from a partitioned shared index?
A: Index-per-tenant relies on which index is opened. A shared index relies on every search being confined to the tenant's slice.
Extra: A tenant filter is not equal in strength to a separate index.

---

Q: [Ch07 / Isolation Design] You serve three very large tenants and thousands of tiny ones. What layout should you consider?
A: Dedicated indexes for the large tenants and shared partitions for the tiny ones.
Extra: This balances per-index overhead against resource competition and reliance on filtering code.

---

Q: [Ch07 / Scatter-Gather] With 4 shards and $k=5$, each shard returns only 2 hits. How can the merged result be wrong even if every shard ranks correctly?
A: The true top 5 may cluster on one shard, which can send only 2 of them.
Extra: Each shard must send up to $k$.

---

Q: [Ch07 / Sharded BM25] Why can a merge by BM25 score be wrong when each shard computes its own counts?
A: The same term statistics differ by shard, so the scores are not comparable.
Extra: Pool the counts across shards, within the tenant's permitted statistics scope.

---

Q: [Ch07 / Partial Results] One shard misses the deadline, but the others supply a full list of $k$ hits. How should the response be treated?
A: Flag it as partial.
Extra: A full-looking list can still be missing the best evidence.

---

Q: [Ch07 / Tenant Placement] Queries are routed only to their tenant's shard. Why is `can_read` still needed?
A: Placement routes the query but does not decide which chunks this principal may read.
Extra: [Inference] Users in one tenant can have different permissions.

---

Q: [Ch07 / Parent Expansion] A user may read the matched child chunk. Why can't you automatically return its whole parent?
A: Sibling chunks can have different ACLs, so each expanded child needs its own check.
Extra: Text added after search has not passed the search filter.

---

Q: [Ch07 / Cache Keys] A cache is keyed by question text and index version. An HR user asks, then a non-HR user asks the same thing. What is the flaw?
A: The key omits permissions, so the second user can receive an answer built from HR-only text.
Extra: Test both user orders and a permission change between calls.

---

Q: [Ch07 / Context Packing] Why authorize candidates before packing them into the context budget, not after?
A: Otherwise denied text can take space and crowd out permitted evidence.
Extra: Restricted text reaching the prompt is already a failure.

---

Q: [Ch07 / Propagation Lag] A change takes 4 minutes to reach a connector, then 6 more to reach the index. A separate path updates a group cache in 15 minutes. When are all copies current?
A: After 15 minutes: $\max(4+6,\ 15)$.
Extra: [Inference] If access requires two independent checks to allow, a revocation can take effect as soon as either check sees it.

---

Q: [Ch07 / Source Check] Why can't a query-time source check after top-$k$ replace the permission pre-filter?
A: It can remove stale "yes" results, but it cannot recover permitted chunks that missed the top $k$.
Extra: The pre-filter preserves recall, and the source check adds freshness.

---

Q: [Ch07 / Fail Closed] The source system times out while checking a candidate that the index marks as allowed. What should happen?
A: Deny that candidate.
Extra: The source check denies on any doubt, accepting a missing result over a possible stale grant.

---

Q: [Ch07 / Defense in Depth] Why does checking the same copied ACL twice add no protection against staleness?
A: Both checks read the same outdated input and fail together.
Extra: The second layer needs to fail for a different reason, as a fresh source check can.

---

Q: [Ch07 / Deletion] A deleted document has a tombstone and no longer appears in search. Why is this not proof of erasure?
A: A tombstone marks the data as deleted but does not itself remove the stored data.
Extra: [Inference] Erasure requires checking when and where the underlying copies are physically removed.

---

Q: [Ch07 / Testing Taps] You add a leak detector to a new log sink and its test is green. What must you do before trusting it?
A: Plant a leak and watch the test turn red.
Extra: A detector that never fires may simply be disconnected.

---

Q: [Ch07 / Testing Grants] Why can't a permission test suite contain only deny checks?
A: A system that returns nothing would pass all of them.
Extra: Allow checks show that permitted users still get their evidence.

---

Q: [Ch07 / Answer Key] A test builds its expected results by calling the pipeline's own `can_read`. Why is this weak?
A: A bug in the rule appears in both the output and the answer key, so the test still passes.
Extra: Write the answer key independently of the pipeline.
