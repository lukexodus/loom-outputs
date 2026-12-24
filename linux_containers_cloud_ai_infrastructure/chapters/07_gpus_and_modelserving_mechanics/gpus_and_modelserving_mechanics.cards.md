---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / GPU Suitability] A job is one long chain of calculations, each needing the previous result. Why won't a GPU speed it up?

A: There is little independent work to spread across cores, so most sit idle.

Extra: Many such chains that don't depend on *each other* could still run in parallel.

---

Q: [Ch7 / GPU Transfer Cost] You add 1 to each element of a host-RAM array once, then need the result back in host RAM. Why might the GPU lose to the CPU?

A: Copying the data both ways can cost more than the tiny amount of arithmetic saves.

Extra: The balance can change if the data stays on the GPU for much more work.

---

Q: [Ch7 / GPU Bottlenecks] A GPU with twice the arithmetic speed but the same memory bandwidth barely improves your job. Is it compute-bound or bandwidth-bound?

A: Bandwidth-bound.

Extra: Cores are waiting for data, so faster cores mostly wait sooner.

---

Q: [Ch7 / GPU Bottlenecks] Why does reusing each fetched byte many times push a workload toward compute-bound?

A: Each transfer feeds a lot of arithmetic, so arithmetic speed becomes the limit before memory bandwidth does.

Extra: The useful ratio is operations per byte moved.

---

Q: [Ch7 / GPU Memory] How does exhausting GPU memory in an ordinary allocation differ from host memory pressure with swap?

A: The GPU allocation fails instead of automatically spilling into host RAM.

Extra: GPU memory is a separate budget, so free host RAM does not rescue it.

---

Q: [Ch7 / GPU Software Stack] A CUDA program runs on one node but fails to start on another with the same GPU model. Which version relationship should you check?

A: Whether that node's driver is new enough for the program's CUDA version.

Extra: Matching hardware does not imply a matching software stack.

---

Q: [Ch7 / Prefill vs Decode] For one request, why can prompt tokens be processed in parallel while ordinary output generation cannot?

A: The prompt tokens are all known already, but each output token depends on the one before it.

Extra: Different requests can still decode together in a batch.

---

Q: [Ch7 / Decode Bottleneck] Why does decoding a single request tend to be bandwidth-bound?

A: Each pass reads a large amount of model data to produce only one token, giving few operations per byte.

Extra: Batching requests lets one read of the weights serve several tokens.

---

Q: [Ch7 / Latency Estimate] Prefill handles 2,000 tokens at 4,000 tokens/s; decode produces about 100 tokens at 50 tokens/s. Which phase dominates?

A: Decode: about 2 s against 0.5 s for prefill.

Extra: Token counts alone mislead because the two phases run at different rates.

---

Q: [Ch7 / Model Memory] About how much memory do the weights of an 8-billion-parameter model need at 2 bytes per parameter?

A: About 16 GB.

Extra: This is weights only; the KV cache and headroom come on top.

---

Q: [Ch7 / KV Cache] A model has 32 layers, 8 KV heads, head size 128, and 2-byte cache values. How much cache does one token of one request need?

A: 2 × 32 × 8 × 128 × 2 = 131,072 bytes (128 KiB).

Extra: The leading 2 counts keys and values.

---

Q: [Ch7 / KV Cache] You double concurrent requests and halve the tokens held per request. What happens to the estimated KV cache?

A: It stays the same.

Extra: The estimate depends on tokens × requests; real allocators and cache reuse can differ.

---

Q: [Ch7 / Memory Terms] Weights or KV cache: which grows as more requests run concurrently on one loaded model?

A: The KV cache.

Extra: Weights are loaded once and shared across requests.

---

Q: [Ch7 / Quantization] Quantizing makes a model fit with room to spare. What must you still verify before adopting it?

A: That output quality remains acceptable on your task.

Extra: Fewer bits save memory but can change what the model produces.

---

Q: [Ch7 / Failure Diagnosis] Why is a GPU out-of-memory error a different failure from a cgroup OOM kill with exit code 137?

A: The cgroup's `memory.max` limits host memory, not the GPU's own memory.

Extra: Raising the container's memory limit does not add GPU memory.

---

Q: [Ch7 / Batching] Why can a larger batch raise total tokens per second while making each request's tokens arrive more slowly?

A: Shared costs are spread over more requests, but each step takes longer.

Extra: System throughput and per-request speed are separate measures.

---

Q: [Ch7 / Latency Measures] Users see a long pause before an answer starts, after which it streams quickly. Which metric points to the problem, TTFT or TPOT?

A: TTFT (time to first token).

Extra: TTFT can include queueing as well as prefill.

---

Q: [Ch7 / Batching] Running requests show a brief gap just as a new long prompt is admitted. Why?

A: The shared step now includes the newcomer's prefill, so that step takes longer.

Extra: Smooth averages can hide this stall.

---

Q: [Ch7 / Continuous Batching] A server can change its batch between steps, yet a new request still waits several steps. What condition besides a step boundary must be met?

A: A slot must be free.

Extra: Depending on the server, a slot may be limited by a configured batch size or by cache memory.

---

Q: [Ch7 / Throughput] TPOT is 25 ms with 32 requests all decoding. Why is "the server produces 40 tokens/s" wrong?

A: 40 tokens/s is one request's rate; the system produces roughly 32 × 40 = 1,280 output tokens/s.

Extra: The estimate assumes that all 32 keep decoding at that TPOT.

---

Q: [Ch7 / Little's Law] A stable service receives 5 requests/s and each spends 4 s in the system on average. What is the average concurrency?

A: 20 requests.

Extra: L = λW, with λ and W measured at the same system boundary.

---

Q: [Ch7 / Capacity] A server has 16 slots and each request occupies one for 4 s. What is its capacity?

A: 4 requests/s.

Extra: Slower service lowers capacity even if the slot count is unchanged.

---

Q: [Ch7 / Overload] Capacity is 4 requests/s and arrivals hold at 5 requests/s. About how much does the backlog grow in one minute?

A: About 60 requests.

Extra: This assumes no rejections, abandonments, or retries.

---

Q: [Ch7 / Queueing] Why can latency rise steeply as arrivals approach capacity, even while remaining below it?

A: Uneven arrivals create temporary lines, and little spare capacity means those lines drain slowly.

Extra: The curve's shape depends on slot count and variability.

---

Q: [Ch7 / Admission Control] Capacity is 4 requests/s and admitted requests may wait about 3 s. About how many waiting places should you allow?

A: About 12.

Extra: The total admission limit is these places plus the service slots.

---

Q: [Ch7 / Retries] How can timeouts turn a modest overload into a larger one?

A: Timed-out clients retry, adding arrivals while the original backlog is still there.

Extra: The load grows further if the server keeps working on abandoned requests.

---

Q: [Ch7 / Little's Law Boundary] You know average concurrency and arrival rate. Why can't Little's law tell you p99 latency?

A: It relates long-run averages only, not the distribution of individual request times.

Extra: Measure percentiles directly.

---

Q: [Ch7 / Replica Sizing] Average concurrency is 20 and the target is 8 per replica. How many replicas do you need?

A: 3, since 20 ÷ 8 = 2.5, rounded up.

Extra: The per-replica target must come from measurement at acceptable latency.

---

Q: [Ch7 / GPU Kubernetes Stack] Device plugin vs DRA: which lets a claim set conditions on the properties of individual devices?

A: DRA (Dynamic Resource Allocation).

Extra: A classic device plugin advertises a count; DRA features also depend on cluster version and driver support.

---

Q: [Ch7 / Container GPU Access] Which component adds GPU device files and driver libraries to a container?

A: The container toolkit.

Extra: It does not replace the host's kernel driver, which operates the GPU.

---

Q: [Ch7 / Scheduling] A GPU pod is `Pending`. What evidence should you check first?

A: The scheduler's event explaining why the pod was not placed.

Extra: Then follow it to device publication or placement rules.

---

Q: [Ch7 / GPU Troubleshooting] A pod is `Running` but sees no GPU. What should you check first?

A: Whether the pod actually requested a GPU.

Extra: If it did, check injection into the container and then software compatibility.

---

Q: [Ch7 / Lab Boundary] A pod requesting a manually patched fake GPU resource gets scheduled. What has this test shown?

A: Only that the scheduler can count and allocate the advertised resource.

Extra: It says nothing about device injection or computation.

---

Q: [Ch7 / Node Placement] GPU nodes are tainted and your pod tolerates the taint. Why might it still land elsewhere?

A: A toleration permits placement on the tainted node but does not require it.

Extra: A GPU resource request or a node selector/affinity supplies the targeting.

---

Q: [Ch7 / GPU Sharing] MIG vs time-slicing: which gives a workload a hardware-separated share of GPU memory and compute?

A: MIG (Multi-Instance GPU).

Extra: A time-sliced replica is a turn on the shared GPU, with no guaranteed memory or compute share.

---

Q: [Ch7 / GPU Isolation] A pod with no GPU request can still see GPUs. Which image setting might an NVIDIA runtime be honoring?

A: `NVIDIA_VISIBLE_DEVICES`.

Extra: This depends on runtime configuration and should be treated as a security setting to verify.

---

Q: [Ch7 / Cold Start] What is the minimum time to transfer 16 GB of weights over a 1 Gbit/s link?

A: 128 s.

Extra: 16 GB × 8 = 128 Gbit; protocol overhead and slow storage add to it.

---

Q: [Ch7 / Weight Caching] Weights are cached on a node's local disk. Why can a scale-up onto a brand-new node still be slow?

A: The new node does not yet have the cached copy.

Extra: Choose the cache location by which events must reuse it: restart, pod replacement, or new node.

---

Q: [Ch7 / Probes] Model loading is slow. Why use a startup probe instead of tightening the schedule around a liveness probe?

A: A startup probe holds off liveness checks until booting succeeds, so a slow load is not mistaken for a hung server.

Extra: Liveness is for detecting failure that a restart can fix.

---

Q: [Ch7 / Probe Budget] You estimate 200 s from container start to ready and want a 1.5× margin. With `periodSeconds: 10` and no initial delay, what `failureThreshold` do you set?

A: 30.

Extra: The budget is about 30 × 10 = 300 s; confirm the estimate with a real cold start.

---

Q: [Ch7 / Cold-Start Boundary] Why can a pod's cold start be much longer than the time covered by its startup probe?

A: The probe clock starts with the container, after steps such as scheduling and image pull.

Extra: Large GPU runtime images can make the pull itself significant.

---

Q: [Ch7 / Serving Network] A model server answers on `127.0.0.1` inside its pod but not through its Service. What binding mistake should you suspect?

A: It is listening only on loopback instead of an address reachable on the pod network, such as `0.0.0.0`.

Extra: Also confirm that the server's actual port matches the Service's `targetPort`.

---

Q: [Ch7 / Readiness] A model-server container is `Running`. Why is that not enough to send it traffic?

A: The process may still be loading the model.

Extra: Readiness should reflect ability to serve, and even a ready server may not yet be fast.
