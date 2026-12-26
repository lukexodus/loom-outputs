---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Contiguous Reservation] Why must a server that stores each request's KV cache as one unbroken run reserve the maximum length at admission?
A: The final length is unknown, and the run must have room for the longest the request may become.
Extra: The reservation is forced by the combination of contiguity and unknown length.

---

Q: [Ch4 / Fragmentation] A pool has enough free KV memory in total for a new reservation, but the request still cannot be admitted. What kind of waste is this?
A: External fragmentation: no single free run is large enough.
Extra: Internal fragmentation is different, because that empty space sits inside an existing reservation.

---

Q: [Ch4 / Fragmentation → Latency] With maximum-length reservations, how can typical outputs far shorter than the maximum worsen tail TTFT?
A: Unused reserved space limits how many requests can run, so arrivals wait longer in the queue.
Extra: This chain applies when KV memory is what limits concurrency.

---

Q: [Ch4 / PagedAttention] Why do equal-sized physical blocks eliminate external fragmentation in the block pool?
A: Any free block can serve any request's next logical block, wherever it sits physically.
Extra: The block table preserves logical order without requiring physical contiguity.

---

Q: [Ch4 / PagedAttention] With on-demand blocks of 16 token slots, a request holds 33 tokens. How many held slots are empty?
A: 15. It holds 3 blocks, or 48 slots.
Extra: The per-request bound is $B-1$ empty slots, which can be a large fraction for very short requests.

---

Q: [Ch4 / PagedAttention Boundary] Paging lets more requests fit. Why doesn't this by itself make a single decode step faster?
A: Paging reduces held-but-empty memory, not the bytes per token or the work of the step.
Extra: Latency can still improve through shorter queue waits if KV memory was the limit.

---

Q: [Ch4 / Preemption] Why can a paged server run out of blocks even though every request had room when it was admitted?
A: Admission was based on current size, and running requests keep growing.
Extra: Paging removes external fragmentation but does not make the pool unlimited.

---

Q: [Ch4 / Preemption Signature] p50 latency is flat, but p99 has risen and some streams show one long silent gap. Which server counter should you check for this chapter's mechanism?
A: The preemption counter.
Extra: A paused request waits for blocks and then pays a swap or recompute restore cost; confirm the counter rose during the stalls.

---

Q: [Ch4 / Admission Limit] A pool has 1,000 blocks of 16 slots, and the longest allowed request is 1,024 total tokens. What running limit guarantees no block-shortage preemption?
A: 15, from $\lfloor 1000 / 64 \rfloor$.
Extra: The guarantee holds only if the length cap is enforced.

---

Q: [Ch4 / Admission Trade-off] You lower vLLM's `max_num_seqs`; preemptions disappear but TTFT rises. Why?
A: Fewer requests run at once, so new requests wait longer in the queue.
Extra: Choose the limit against your SLO percentile, threshold and window, since occasional preemption may be acceptable.

---

Q: [Ch4 / Preemption Boundary] One request needs more blocks than the entire pool holds. Why won't preempting other requests save it?
A: Even with every block free, it still cannot fit.
Extra: It must be rejected or shortened.

---

Q: [Ch4 / Quantization Error] In a signed INT4 group ($q_{\max}=7$), the largest $|w|$ changes from 0.7 to 7.0 because of one outlier. What happens to a neighboring weight of 0.3?
A: It was rebuilt as 0.3, but is now rebuilt as 0.
Extra: The scale $s$ grows from 0.1 to 1.0, widening the rounding steps for the whole group.

---

Q: [Ch4 / Group Size] Why do smaller quantization groups usually reduce rounding error?
A: An outlier inflates the scale for fewer neighboring weights.
Extra: The cost is more scales to store.

---

Q: [Ch4 / Footprint] An 8-billion-weight model is labeled "4-bit". Why should you not assume its weights occupy exactly 4 GB?
A: 4 GB counts only the codes if every weight is 4-bit; scales and higher-precision parts add bytes.
Extra: "4-bit" names the code width, not the average bits per stored weight.

---

Q: [Ch4 / Weight-only vs Weight-and-activation] Which additionally rounds the temporary numbers computed during inference?
A: Weight-and-activation quantization.
Extra: Neither name tells you the KV-cache precision, so check that setting separately.

---

Q: [Ch4 / Decode Speed] A bandwidth-bound decode step reads 16 GB of BF16 weights and 4 GB of KV. If only weights move to INT4 (4 GB), what is the estimated speedup?
A: 2.5×, from 20 GB read down to 8 GB.
Extra: This ignores scales and other step costs; unchanged KV reads keep the gain below 4×.

---

Q: [Ch4 / Prefill vs Decode] Why might weight-only INT4 greatly speed decode but barely change long-prompt prefill?
A: Decode can be limited by bytes read, while long-prompt prefill is typically limited by compute.
Extra: Reducing weight bytes helps only where reading them is the slower limit.

---

Q: [Ch4 / End-to-End Speed] Two requests each take 2,000 ms. A spends 1,600 ms in decode and B spends 400 ms. If only decode gets 2.5× faster, which benefits more?
A: A: it drops to 1,040 ms, while B drops to 1,760 ms.
Extra: The end-to-end gain depends on the share of time spent in the accelerated phase.

---

Q: [Ch4 / KV Precision] You switch weights to INT4 but leave KV precision unchanged. What happens to KV bytes per token?
A: They stay the same.
Extra: Freed weight memory can hold more KV tokens, but each token is no smaller.

---

Q: [Ch4 / Quality Divergence] How can a small weight-rounding error produce a completely different later answer?
A: It can flip a close token choice, and later tokens are conditioned on that different choice.
Extra: Shifted scores do not always change the chosen token, so measure the effect.

---

Q: [Ch4 / Blended Accuracy] Chat has 900 items and stays at 90% after quantization; extraction has 100 items and falls from 90% to 70%. Why is the blended score misleading?
A: It falls only from 90% to 88%, hiding a 20-point drop in extraction.
Extra: Apply quality gates to each task slice.

---

Q: [Ch4 / Paired Comparison] On identical inputs, quantization breaks 6 items and fixes 5. Why isn't "net one item worse" enough?
A: It hides 11 changed outcomes that should be read.
Extra: Flips show what kind of behavior changed; a small net difference may also be noise.

---

Q: [Ch4 / Service vs Quality] A quantized endpoint returns status 200 with fast TPOT. What does this leave unproven?
A: That its answers are correct.
Extra: Service health and task quality need separate checks.

---

Q: [Ch4 / Evaluation Scope] An INT4 model passed your tests, and you now change the quantization method but keep 4 bits. Can you reuse the quality result?
A: No. Measure again.
Extra: Results are specific to the model, quantization method, test set and check.

---

Q: [Ch4 / Precision Choice] Two precisions pass every memory, speed and per-task quality gate at the same cost. Which do you choose?
A: The higher precision.
Extra: The rule is lowest cost among passing options, then highest precision as the tie-breaker.

---

Q: [Ch4 / Quality Gates] Why should per-task quality gates be written before seeing quantization results?
A: So the results cannot quietly move the pass threshold.
Extra: A gain in memory or speed does not compensate for a failed quality gate.

---

Q: [Ch4 / Production Triage] After an INT4 rollout, quality holds but preemptions and queue wait rise. Should your first move be a precision rollback or a capacity fix?
A: A capacity fix.
Extra: Higher-precision weights would take more VRAM; roll back precision when the quality signal crosses its threshold.

---

Q: [Ch4 / Rollback Readiness] Why is "we can always roll back to BF16" an unsafe plan?
A: The available hardware may be unable to carry the load at BF16.
Extra: A rollback target needs verified capacity before you depend on it.
