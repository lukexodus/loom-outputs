---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Number formats] 6 billion weights are stored in INT4. What is the weight footprint in GB?
A: 3 GB.
Extra: INT4 is 4 bits, or ½ byte, so $6 \times 10^9 \times 0.5 = 3 \times 10^9$ bytes.

---

Q: [Ch0 / FP16 vs BF16] Both use 16 bits. Why does BF16 reach a much larger range than FP16?
A: BF16 spends more bits on the exponent (8 vs 5).
Extra: The trade-off is precision: BF16 has 7 fraction bits and FP16 has 10.

---

Q: [Ch0 / GB vs GiB] Weights take 25 GB and a GPU has 24 GiB. Do the weights fit?
A: Yes. 25 GB is about 23.3 GiB.
Extra: Convert to one unit before comparing; fitting the weights does not show that the whole run fits.

---

Q: [Ch0 / Tensor shapes] How many bytes does a BF16 tensor of shape (4096, 1024) occupy?
A: 8,388,608 bytes (exactly 8 MiB).
Extra: Multiply the dimensions to get elements, then multiply by 2 bytes; adding the dimensions is the classic error.

---

Q: [Ch0 / Model labels] Why is a label such as "8B" not enough to state a model's size in GB?
A: It counts parameters, not bytes; you also need the number format.
Extra: 8 billion parameters take about 16 GB in BF16 and 8 GB in INT8.

---

Q: [Ch0 / Mixed formats] A model has 6 billion FP16 parameters and 2 billion INT8 parameters. What is its weight footprint?
A: 14 GB.
Extra: Size each group separately: $12 + 2$ GB.

---

Q: [Ch0 / Repeated layers] A model has 10 layers, each with its own $1000 \times 1000$ FP16 weight matrix. What is the total weight footprint?
A: 20 MB.
Extra: Each layer holds 2 MB, and separate weights in repeated layers are counted every time.

---

Q: [Ch0 / Python sizing] `size(shape, fmt)` prints the byte count but does not return it. What does `total = size(shape, fmt)` store?
A: `None`.
Extra: Printing shows a value to a person; `return` hands it back to the code.

---

Q: [Ch0 / Python sizing] `gb = math.prod(shape) * 16 / 1e9` sizes an FP16 tensor. By what factor is it wrong?
A: 8 times too large.
Extra: 16 is bits per element; the byte count is 2.

---

Q: [Ch0 / Python testing] A sizing function runs without errors. What should you do before trusting its number?
A: Compare it with a result you predicted by hand.
Extra: Successful execution does not check units or logic.

---

Q: [Ch0 / Dense layer] In $y = Wx$, $W$ has shape (3, 5). How many inputs and outputs does the layer have?
A: 5 inputs and 3 outputs.
Extra: The shape reads (outputs, inputs), and each output uses one full row of $W$.

---

Q: [Ch0 / FLOP count] A $3 \times 5$ weight matrix processes 4 input vectors. How many FLOPs does the matrix product take?
A: 120 FLOPs.
Extra: $2 \times 3 \times 5 = 30$ per vector, and every vector pays again.

---

Q: [Ch0 / Zero inputs] In a standard dense computation, why does an input full of many zeros not reduce the FLOP count?
A: The computation still performs the multiply and add for every weight.
Extra: Savings need a method that actually skips work; zeros alone do not do that.

---

Q: [Ch0 / VRAM vs bandwidth] A GPU gets more VRAM but keeps the same bandwidth. Does reading a fixed set of weights get faster?
A: No.
Extra: Capacity limits what fits; bandwidth sets how fast bytes move.

---

Q: [Ch0 / Time floor] What is the minimum time to read 8 GB of weights at a peak bandwidth of 400 GB/s?
A: 20 ms.
Extra: Time = amount ÷ rate; a peak rate gives a floor, so a real run may take longer.

---

Q: [Ch0 / Peak compute] Why must you check the number format before using a GPU's peak FLOP/s figure?
A: The peak compute rate differs between formats.
Extra: Using the rate for the wrong format gives a wrong time floor.

---

Q: [Ch0 / Intensity vs balance] Which describes the job and which describes the chip: arithmetic intensity or machine balance?
A: Intensity describes the job; balance describes the chip.
Extra: Both are in FLOPs per byte, so they can be compared directly.

---

Q: [Ch0 / Binding limit] A job's arithmetic intensity is below the machine balance. Which upgrade helps: more bandwidth or more FLOP/s?
A: More bandwidth.
Extra: The job is memory-bound, and the gain lasts only until compute becomes the limit.

---

Q: [Ch0 / Runtime estimate] A pass needs 20 ms to move bytes and 0.08 ms for arithmetic, with the two fully overlapped. What is the best-case runtime?
A: About 20 ms.
Extra: With overlap, take the larger time, not the sum.

---

Q: [Ch0 / Batching] Why can processing many vectors together move a matrix product from memory-bound toward compute-bound?
A: One weight fetch is shared across more arithmetic, which raises intensity.
Extra: This holds only if the software and chip really reuse the fetched weights.

---

Q: [Ch0 / Crossover] A chip has 100 TFLOP/s and 1 TB/s. Counting only FP16 weight bytes, at what batch size do compute and memory times match?
A: 100 vectors.
Extra: Balance is 100 FLOP/byte, and FP16 matrix work with batch $B$ has intensity $B$.

---

Q: [Ch0 / Token count] Why can the same text produce different token counts in two models?
A: Their tokenizers may split it differently.
Extra: A token is a vocabulary piece, not necessarily a word.

---

Q: [Ch0 / Generation loop] Why can't the basic autoregressive loop produce output token 5 before token 4 is chosen?
A: Token 4 is appended to the sequence that the next pass reads.
Extra: This dependency is why more output tokens require more passes.

---

Q: [Ch0 / Chat history] In a chat app that resends history, what does an earlier model reply count as on the next turn?
A: Prompt tokens.
Extra: It was output when generated, and becomes input when supplied again.

---

Q: [Ch0 / Output limit] A response ends mid-sentence with no network error. Which generation setting should you suspect first?
A: The output token limit.
Extra: The loop stops at the limit whether or not the text is complete; confirm with the reported stop reason if available.

---

Q: [Ch0 / 429 vs 503] What is the key difference between a 429 and a 503?
A: 429 means you exceeded a limit; 503 means the service cannot take the request now.
Extra: This points your first check at either your request rate or the service's health.

---

Q: [Ch0 / Timeouts] Your client times out. Can you conclude that the server did not process the request?
A: No.
Extra: A timeout only says the client stopped waiting, so a retry might repeat work.

---

Q: [Ch0 / Streaming status] Why does a 200 on a streaming response not prove that the answer arrived in full?
A: The status is sent when the stream starts, before the body is finished.
Extra: A stream can still fail partway, so check for its completion signal.

---

Q: [Ch0 / Timeout types] A stream sends data every 2 s for 45 s. The total limit is 30 s and the silence limit is 10 s. What happens?
A: The total limit fires at 30 s.
Extra: Arriving data restarts the silence timer but not the total timer.

---

Q: [Ch0 / Streaming latency] What does streaming mainly improve: time to first text or time to the full answer?
A: Time to first text.
Extra: The model still has about the same amount of generation to do.

---

Q: [Ch0 / Replicas] Why does adding replicas not by itself make a single answer generate faster?
A: Each request is still served by one copy running at the same speed.
Extra: Replicas add capacity at a memory cost, and can reduce waiting when requests are queued.

---

Q: [Ch0 / Loop totals] A log script's totals match only the last line's values. What loop bug would cause this?
A: The totals are reset inside the loop.
Extra: Create totals before the loop, update them inside, and report them after.

---

Q: [Ch0 / Null fields] A JSON record has `"output_tokens": null`. Why does `record.get("output_tokens", 0)` not return 0?
A: The key exists, so `.get` returns its value, `None`.
Extra: `record.get("output_tokens") or 0` handles both missing and `null`; count how often you fill it.

---

Q: [Ch0 / Silent log errors] A script runs cleanly but every token total is zero. What should you check first?
A: That the field names in the code match the raw log lines.
Extra: `.get` with a default can turn a misspelled field into confident zeros.

---

Q: [Ch0 / Little's Law] Requests arrive at 12 per second and each stays 2.5 s on average. How many are in flight on average?
A: 30 requests.
Extra: $L = \lambda W$, for a stable system measured at one boundary.

---

Q: [Ch0 / Little's Law inverse] A stable service averages 48 requests in flight at 16 arrivals per second. What is the average time in system?
A: 3 s.
Extra: $W = L / \lambda$, and this is a mean that says nothing about the slowest requests.

---

Q: [Ch0 / Bursts] Why is capacity sized exactly to Little's Law's $L$ risky when arrivals are bunched?
A: $L$ is an average, and bursts can push the number in flight well above it.
Extra: Leave headroom for peaks.

---

Q: [Ch0 / Stability] Why can't you apply a steady-state Little's Law estimate when arrivals keep exceeding completions?
A: The backlog keeps growing, so there is no stable average.
Extra: The law needs a stable system with one set of requests and one boundary.
