---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Reconciliation] Why does a control loop repair drift that a one-time setup script leaves broken?
A: It repeatedly compares the declared goal with observed reality and acts on the gap. The script acts once and stops looking.
Extra: Repair happens only while the loop is running. A saved goal alone changes nothing.

---

Q: [Ch3 / Reconciliation] You delete a broken container by hand, and an identical broken one appears. Where should the fix go?
A: Into the declaration that the loop is enforcing.
Extra: The loop enforces what you declared, so a faulty goal is faithfully recreated.

---

Q: [Ch3 / Reconciliation] An app returns wrong answers, but its control loop only checks whether the process exists. Will the loop repair it?
A: No. From what the loop can observe, there is no gap.
Extra: Self-healing is limited by what is declared and what is observed.

---

Q: [Ch3 / Control Plane] What happens to already-running containers when the control plane goes down?
A: They keep running, but cluster-level changes stop.
Extra: The kubelet can still restart a crashed container locally. New scheduling and controller-driven replacement need the control plane.

---

Q: [Ch3 / Control Plane] Contrast the jobs of the scheduler and the kubelet for a new Pod.
A: The scheduler records which node gets the Pod. The kubelet on that node gets the runtime to start it.
Extra: The scheduler never starts a container.

---

Q: [Ch3 / Control Plane] `apply` reports `created`, but the Pod has no node assigned. Which component's step is outstanding?
A: The scheduler's.
Extra: `created` means the object was recorded. Check the Pod's events to learn whether the scheduler is unable to place it or has not acted.

---

Q: [Ch3 / Control Plane] Why can a controller and a kubelet coordinate without writing to etcd themselves?
A: Both read and write cluster state through the API server, which is the only component that talks to etcd.
Extra: The shared records are the handoff point between one component's step and the next.

---

Q: [Ch3 / etcd Quorum] Why must a write be accepted by a majority of configured members?
A: Any two majorities share at least one member, which lets committed writes carry into later elections.
Extra: $q = \lfloor N/2 \rfloor + 1$, where $N$ is the configured size, not the number currently reachable.

---

Q: [Ch3 / etcd Quorum] Why is a 4-member etcd cluster no more failure-tolerant than a 3-member one?
A: Its quorum rises from 2 to 3, so it still tolerates only one failed member.
Extra: The extra member is another full copy to maintain without extra failure tolerance.

---

Q: [Ch3 / etcd Quorum] A 5-member cluster splits into groups of 3 and 2. Why must the group of 2 refuse to commit, even if it thinks the other 3 are dead?
A: Silence cannot distinguish dead members from unreachable ones, and 2 is below the quorum of 3.
Extra: The group of 3 can continue writing once it has a working leader.

---

Q: [Ch3 / etcd Quorum] A write request to etcd times out. Why is blindly retrying risky?
A: The outcome is unknown: the write may already have committed.
Extra: Read the current state first, or use an operation that is safe to repeat.

---

Q: [Ch3 / Pods and Deployments] Contrast a container crashing with its Pod being deleted, for a Deployment-managed Pod.
A: A crashed container is restarted by the kubelet in the same Pod. A deleted Pod is replaced by a different Pod.
Extra: Replacement comes from the controller that owns the count, so a bare Pod is not replaced.

---

Q: [Ch3 / Labels and Selectors] You want to inspect a misbehaving Pod while restoring the replica count. What label change does this?
A: Change a label so the Pod no longer matches its ReplicaSet's selector.
Extra: The Pod is released and keeps running, and a replacement is created. Check that no Service still selects it.

---

Q: [Ch3 / Deployments] Why does editing the image create a new ReplicaSet, while editing only the replica count does not?
A: The image is part of the Pod template, so changing it changes the template hash. The replica count is outside the template.
Extra: Each ReplicaSet represents one version of the Pod template.

---

Q: [Ch3 / Pods] A Deployment reports the right number of matching Pods, but users get errors. Why is this possible?
A: Being counted toward the replicas does not prove that a Pod is working.
Extra: Kubernetes needs a health signal to observe application failure.

---

Q: [Ch3 / Requests and Limits] Contrast what a resource request and a resource limit mainly control.
A: A request is the claim used for placement and resource ranking. A limit is the ceiling enforced while running.
Extra: CPU requests also set CPU weight under contention.

---

Q: [Ch3 / Limits] A service slows at its CPU limit, while another container is killed at its memory limit. Why do the outcomes differ?
A: CPU time can be withheld and granted later (throttling). Memory in use cannot simply be delayed, so failing to stay within the limit leads to an OOM kill.
Extra: After an OOM kill, the container may restart.

---

Q: [Ch3 / Memory Pressure] Contrast an OOM kill with an eviction.
A: In an OOM kill, the kernel kills a process. In an eviction, the kubelet terminates a Pod to relieve node pressure.
Extra: A container can be OOM killed at its own limit even when the node has plenty of memory.

---

Q: [Ch3 / QoS] Why can a `Guaranteed` Pod still be killed?
A: It is still bound by its own limits and can be evicted under serious node pressure.
Extra: QoS class influences ranking. It does not grant immunity.

---

Q: [Ch3 / Scheduler] A node's live CPU usage is near zero, yet it rejects a Pod for insufficient CPU. Why?
A: Existing Pods' requests have already reserved too much of its allocatable CPU.
Extra: The resource filter uses reservations, not live usage.

---

Q: [Ch3 / Scheduler] Three nodes each have 1 CPU unreserved. Can a Pod requesting 2 CPUs be scheduled on them?
A: No. One Pod runs on one node, and no single node has room.
Extra: Free capacity cannot be pooled across nodes for a single Pod.

---

Q: [Ch3 / Scheduler] Contrast filtering with scoring.
A: Filtering decides whether a node is feasible. Scoring ranks the feasible nodes.
Extra: A high score cannot rescue a node that failed a filter.

---

Q: [Ch3 / Placement] You taint GPU nodes and add a matching toleration to a training Pod. It lands on a CPU node. What is missing?
A: A node selector or required node affinity that makes the Pod seek GPU node labels.
Extra: A toleration permits placement on tainted nodes but does not attract the Pod to them.

---

Q: [Ch3 / Placement] A Pod has required affinity for a tainted node pool but no matching toleration. What happens?
A: It stays Pending, assuming no other node satisfies the affinity.
Extra: Affinity narrows where the Pod may go, while the taint still refuses it there.

---

Q: [Ch3 / Spreading] Contrast required Pod anti-affinity with topology spread constraints.
A: Required anti-affinity allows at most one matching Pod per domain. Topology spread allows several per domain while limiting the imbalance.
Extra: With more replicas than domains, strict anti-affinity leaves the extra Pods Pending.

---

Q: [Ch3 / Spreading] A spread constraint is accepted, but its `labelSelector` contains a typo. Why might replicas still pile onto one node?
A: The constraint counts the wrong set of Pods, so the replicas you meant to protect are not measured.
Extra: A valid manifest can express a rule that protects nothing.

---

Q: [Ch3 / Placement] Replicas are spread across two zones. Why does this alone not guarantee full capacity after one zone fails?
A: The surviving zone needs enough running replicas or spare room for replacements to carry the load.
Extra: Placement rules distribute Pods but create no capacity.

---

Q: [Ch3 / Taints] How does `NoExecute` differ from `NoSchedule` for Pods already on a node?
A: `NoExecute` also evicts running Pods that do not tolerate it. `NoSchedule` leaves them running.
Extra: A toleration for `NoExecute` can set `tolerationSeconds` to limit how long the Pod stays.
