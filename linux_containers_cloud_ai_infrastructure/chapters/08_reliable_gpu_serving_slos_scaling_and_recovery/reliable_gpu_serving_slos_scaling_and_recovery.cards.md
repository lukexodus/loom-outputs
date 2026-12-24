---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch08]
status: draft
---

Q: [Ch08 SLOs / Success signal] Why can't HTTP 200 prove that a streamed completion succeeded?
A: The status is sent before generation finishes, so later failures cannot change it.
Extra: Require an end marker, an acceptable finish reason and no stream error.

---

Q: [Ch08 SLOs / TPOT boundary] A stream meets its TPOT target, yet the user saw it freeze for several seconds. How is that possible?
A: TPOT is an average, so many fast tokens can hide one long pause.
Extra: A gap-between-tokens measure exposes stalls that an average smooths away.

---

Q: [Ch08 SLOs / Goodput] A larger batch size raises tokens/s. Why can goodput still fall?
A: Each request runs slower, so fewer may finish within their latency limits.
Extra: Goodput counts only requests that both complete and arrive on time.

---

Q: [Ch08 SLOs / Batch deadline] An offline job must produce 36 million tokens in 10 usable hours. What average speed is required?
A: 1,000 tokens/s.
Extra: Divide total tokens by usable seconds; startup and recovery time are not usable time.

---

Q: [Ch08 SLOs / Capacity sizing] Arrivals average 5 requests/s, each stays in the system 8 s, and one replica meets the SLO with 16 in progress. What is the minimum replica count by this check, before headroom?
A: 3 replicas (5 × 8 = 40 in progress; 40 / 16 rounds up to 3).
Extra: Also check token speed and load-test percentiles, since Little's law uses averages.

---

Q: [Ch08 Telemetry / Busy vs saturated] What separates a busy GPU server from a saturated one?
A: Busy means hardware is active; saturated means work is waiting.
Extra: The remedy depends on which resource the work is waiting for.

---

Q: [Ch08 Telemetry / KV pressure] Arrival rate is unchanged, but requests become much longer. Why can TTFT rise?
A: Each request needs more KV cache, so fewer fit at once and new ones queue.
Extra: If running requests are preempted, repeated work can reduce useful throughput further.

---

Q: [Ch08 Telemetry / Hidden queue] Users wait a long time, but the inference engine's queue is empty. Why doesn't this rule out queueing?
A: Work may be waiting upstream, such as at the gateway or in CPU processing.
Extra: A throttled CPU can starve the GPU, giving slow replies with low GPU activity.

---

Q: [Ch08 Telemetry / Sampling boundary] A queue-depth graph stays at zero although some requests waited briefly. What can explain this?
A: The spike began and ended between Prometheus scrapes.
Extra: A gauge is a sample, not a record of everything that happened between samples.

---

Q: [Ch08 Routing / Connection reuse] Clients keep long-lived connections through a connection-level balancer. Why can a newly added Pod stay idle?
A: Existing connections remain pinned to their old Pods, along with all their requests.
Extra: Request-level balancing makes a new choice for every HTTP request.

---

Q: [Ch08 Routing / Affinity trade-off] When can prefix-cache affinity make latency worse?
A: When a popular prefix sends so much traffic to one replica that it becomes a hot spot.
Extra: Affinity should yield to load pressure; saved prefill does not create capacity.

---

Q: [Ch08 Routing / Cache boundary] Will prefix-cache reuse speed up the generation of a very long answer to a short shared prefix?
A: Very little; reuse saves prefill for the prefix, not generation of new tokens.
Extra: The main potential gain is in TTFT and grows with the amount of prefill avoided.

---

Q: [Ch08 Autoscaling / HPA] Three replicas report a per-replica metric of 14 against a target of 10. What replica count does HPA calculate?
A: 5 (3 × 14 / 10 = 4.2, rounded up).
Extra: The configured floor and ceiling, tolerance and scaling behavior can affect what is actually applied.

---

Q: [Ch08 Autoscaling / Lead time] Demand jumps to 14 requests/s, ready capacity is 12, and new capacity takes 5 minutes. About how much backlog accumulates if nothing is rejected?
A: About 600 requests (2 requests/s × 300 s).
Extra: Reactive scaling cannot cover a change that is fast relative to lead time; warm capacity can.

---

Q: [Ch08 Autoscaling / Known events] A traffic spike is scheduled for noon. Why not wait for HPA to react?
A: Capacity would become ready one lead time after detection, so raise the floor at least one lead time before noon.
Extra: Lead time includes node, image, weight loading and warm-up, not only Pod creation.

---

Q: [Ch08 Autoscaling / Admission limit] Why can a capped engine queue mislead queue-based autoscaling during a large spike?
A: The metric stops rising at the cap even as excess demand keeps growing, which understates the replicas needed.
Extra: Watch rejections alongside queue depth.

---

Q: [Ch08 Cost / Unit cost] A GPU costs USD 3.60/hour and sustains 1,000 output tokens/s. What is the cost per million output tokens?
A: USD 1.00 (3.6 million tokens per hour).
Extra: At half the token rate with the same GPU spend, unit cost doubles.

---

Q: [Ch08 Failures / Two memories] Why can a container's host-memory limit look safe while GPU allocation still fails?
A: The cgroup limit caps host RAM, not GPU memory, which the driver manages.
Extra: Diagnose a host OOM kill and a GPU allocation error as different failures.

---

Q: [Ch08 Failures / Probes] A healthy server is merely slow under load. Why is a latency-based liveness probe dangerous?
A: It restarts working replicas, pushing more load onto the rest during their cold starts.
Extra: Liveness should detect lack of progress, with a threshold longer than any legitimate pause.

---

Q: [Ch08 Failures / Inference check] A one-token health check passes. Why can long prompts still fail?
A: The check never exercises the memory demand of a long prompt.
Extra: A passing check covers only the path it ran, at the moment it ran.

---

Q: [Ch08 Failures / Shared dependency] Why should readiness avoid depending on one external service shared by every replica?
A: One outage can mark all replicas unready at once.
Extra: A health check should judge its own replica.

---

Q: [Ch08 Failures / Unhealthy device] A GPU is marked unhealthy and node allocatable drops. Why is replacing the affected Pod still your concern?
A: The existing Pod is not automatically moved.
Extra: Allocatable affects scheduling decisions; detection and replacement of running work need their own path.

---

Q: [Ch08 Recovery / Drain] Requests can run for 120 s, but the Pod's termination grace period is 30 s. What breaks during a rollout?
A: Streams still running when the grace period expires are cut.
Extra: The budget must cover any preStop delay plus the drain, and the server must actually drain on SIGTERM.

---

Q: [Ch08 Recovery / Retry layers] Three layers each make up to 3 attempts per call. What is the worst-case number of attempts reaching the bottom service?
A: 27 (3 × 3 × 3).
Extra: Retry in one layer, within a budget and deadline, because retries cannot create capacity.

---

Q: [Ch08 Recovery / Partial stream] Why is silently retrying unsafe after a user has already seen part of a streamed answer?
A: A new generation can duplicate or contradict the text already shown.
Extra: Surface the interruption or restart visibly unless the protocol can safely resume.

---

Q: [Ch08 Recovery / Zone redundancy] Peak load needs 4 replicas and must survive one zone loss. With evenly spread replicas across 3 zones, how many are required?
A: 6 replicas, 2 per zone.
Extra: This assumes the surviving replicas can take the traffic; it does not cover a regional or shared-dependency failure.

---

Q: [Ch08 Recovery / PDB boundary] Why does a PodDisruptionBudget not protect capacity during sudden hardware loss?
A: A PDB limits voluntary evictions; it cannot prevent a failure.
Extra: Surviving such a loss requires redundant capacity in another failure domain.

---

Q: [Ch08 Releases / Versioning] Why can rolling back the Pod template fail to restore the old model behavior?
A: A mutable model reference may now resolve to different files.
Extra: Pin weights, tokenizer, chat template, settings, server image and flags together.

---

Q: [Ch08 Releases / Canary dilution] A 5% canary has 10% errors while the other 95% has 0.1%. Why might a 1% service-wide alarm never fire?
A: The combined error rate is only about 0.6%.
Extra: Compare indicators by version.

---

Q: [Ch08 Releases / Canary capacity] Why can a healthy 5% canary still fail at full rollout?
A: Its low per-replica load may never expose capacity limits.
Extra: Load-test the new version at the per-replica load it will carry, using representative request lengths.

---

Q: [Ch08 Releases / Sparse evidence] The canary deadline arrives before the minimum sample count is reached. Should it pass because no errors appeared?
A: No; the evidence is insufficient, not positive.
Extra: Extend the window, add representative test traffic or hold the release.

---

Q: [Ch08 Releases / No spare GPU] Three old replicas each handle 5 requests/s. Can you remove one for a canary when demand is 9 requests/s?
A: Yes on capacity, since the remaining two handle 10 requests/s.
Extra: This assumes identical replicas and balanced load, with little headroom; check again for peak traffic.

---

Q: [Ch08 Releases / Rollback deadline] Why does a longer cold start require an earlier rollback decision when GPUs are scarce?
A: The old version must finish loading before demand exceeds the remaining capacity.
Extra: With one replica and no spare GPU, expect downtime or use a fallback.

---

Q: [Ch08 Capstone / Requirements] What must accompany a reliability requirement besides its target for it to be defensible?
A: A way to observe it that includes a test capable of disproving it.
Extra: Running Pods or a successful demo do not show that users meet the objective.

---

Q: [Ch08 Capstone / Game day] "Kill one replica and see what happens" lacks which safeguard against causing excessive harm?
A: A predefined abort condition.
Extra: The experiment also needs a steady state and a numerical prediction so its result can be judged.

---

Q: [Ch08 Capstone / Spare capacity] When should a planned spare replica not count toward surviving a failure?
A: When it cannot become ready within the time the objective allows, including having nowhere to run.
Extra: A declared replica is useful only if schedulable and ready in time.
