---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch04]
status: draft
---

Q: [ch04 / Pod Network] A container calls `localhost:8080`, but the server on that port runs in a different pod on the same node. Why does the call fail to reach it?
A: `localhost` stays inside the caller's own network namespace, and the other pod has a different one.
Extra: Containers in the same pod can use `localhost` because they share a namespace. Sharing a node is not enough.

---

Q: [ch04 / Pod Network] Why can many pods on one node all listen on port 8080 without a conflict?
A: Each pod has its own IP and network namespace, so each IP and port pair is distinct.
Extra: Pods that use the node's network are different: they share its port space.

---

Q: [ch04 / Pod Network] Pods communicate within each node, but a cross-node request times out. The request reaches the destination pod. What should you suspect on the network path?
A: The reply has no working path back, such as a missing return route to the sender's pod range.
Extra: A connection needs both directions. Filtering of the reply or broken encapsulation can show the same symptom.

---

Q: [ch04 / Services] A Service name resolves, but every connection fails and its EndpointSlices have no endpoints. What relationship do you check first?
A: Whether the Service selector matches the labels of the intended pods.
Extra: DNS returns the ClusterIP even with no backends. If the labels match, check whether the pods have IPs and are Ready.

---

Q: [ch04 / Services] You scale a backend from 2 to 6 pods, but a client with one long-lived connection still loads only one pod. Why?
A: The Service chooses an endpoint per connection, not per request.
Extra: The client must open new connections, or an L7 proxy must balance individual requests.

---

Q: [ch04 / Services] How does a DNS answer for a normal ClusterIP Service differ from one for a headless Service with a selector?
A: Normal returns the stable ClusterIP. Headless returns the pod addresses directly.
Extra: With `clusterIP: None` there is no virtual address for kube-proxy to rewrite.

---

Q: [ch04 / Services] A pod in namespace `web` calls `http://db`, but the `db` Service is in namespace `data`. What name fixes the lookup?
A: `db.data`, or in full `db.data.svc.cluster.local`.
Extra: A bare short name is searched in the caller's own namespace. `cluster.local` is the default domain and can be configured differently.

---

Q: [ch04 / External Traffic] Why must an HTTP gateway terminate TLS before it can route by URL path?
A: The path is inside the encrypted data, so the gateway must decrypt it to read it.
Extra: With TLS passthrough, routing can use the server name sent in the handshake (SNI), but not the path.

---

Q: [ch04 / External Traffic] An in-cluster gateway proxies to an app. Why does the app see the proxy pod's IP as the connection source, not the client's?
A: The proxy ends the client's connection and opens a new one to the app.
Extra: The client address must travel another way, such as a forwarded header that the app trusts only from that proxy.

---

Q: [ch04 / External Traffic] What does `externalTrafficPolicy: Local` trade away to preserve the client source address?
A: Forwarding to pods on other nodes, so load may spread unevenly.
Extra: A node without a local endpoint cannot serve that external traffic.

---

Q: [ch04 / External Traffic] You create a valid `HTTPRoute`, but no proxy behavior changes and the cluster has no Gateway controller. Why?
A: The API server only stores the object. A controller must turn it into proxy configuration.
Extra: The same "stored is not enforced" trap applies to Ingress and NetworkPolicy.

---

Q: [ch04 / Network Policies] You add an egress policy to `web` that allows only the API pods. Calls by Service name now fail. What rule is missing?
A: Egress to the cluster DNS on port 53, over UDP and TCP.
Extra: Selecting a pod for egress blocks every unlisted destination, DNS included.

---

Q: [ch04 / Network Policies] `web` is egress-isolated and `api` is ingress-isolated. You allow `web` in `api`'s ingress rules, but calls still fail. Why?
A: `web`'s egress rules must also allow the connection to `api`.
Extra: Each isolated end is checked separately. Reply traffic on an allowed connection needs no extra rule.

---

Q: [ch04 / Network Policies] Does this `from` clause combine the selectors with AND or OR?

```yaml
from:
  - namespaceSelector: {matchLabels: {team: shop}}
  - podSelector: {matchLabels: {app: web}}
```

A: OR, because each dash starts a separate peer.
Extra: The second peer means `app=web` pods in the policy's own namespace. Removing the second dash gives AND.

---

Q: [ch04 / Network Policies] A gateway pod proxies external users to an ingress-isolated app. Which source must the app's policy allow?
A: The gateway pods, not the external users' addresses.
Extra: The policy sees the proxy's new connection to the app.

---

Q: [ch04 / Network Policies] Why is a label-based allow rule not proof of a client's identity?
A: Anyone who can create a matching pod in an allowed namespace gets the same network access.
Extra: Standard NetworkPolicy filters connections. It neither authenticates callers nor encrypts traffic.

---

Q: [ch04 / Probes] A shared database goes down. Why should an app's liveness probe not check it?
A: Restarting the app cannot repair the database, so the probe only causes needless restarts.
Extra: Those restarts lose in-progress work and can add a reconnection surge during recovery.

---

Q: [ch04 / Probes] A pod is temporarily overloaded but can recover. Should the response be a readiness failure or a liveness failure?
A: A readiness failure, which stops new Service traffic while the process keeps running.
Extra: Existing connections stay open. If all replicas fail readiness together, the Service has no usable backends.

---

Q: [ch04 / Probes] An app sometimes needs 4 minutes to start, but hangs should be caught quickly afterward. What probe design solves this?
A: A startup probe with a long failure budget, plus a tighter liveness probe.
Extra: For example, `periodSeconds: 10` with `failureThreshold: 30` allows about 300 seconds.

---

Q: [ch04 / Rollouts] With 4 replicas, `maxSurge: 1` and `maxUnavailable: 0`, the new pod never becomes Ready. What happens to the old pods?
A: All 4 stay, and the rollout stalls.
Extra: No old pod can be removed without dropping below 4 available. This protects the count, not application correctness.

---

Q: [ch04 / Termination] A `preStop` sleep takes 10 s, request draining takes 25 s, and the grace period is 30 s. What goes wrong?
A: `SIGKILL` arrives about 5 s before draining finishes.
Extra: The grace period covers both `preStop` and the shutdown after `SIGTERM`.

---

Q: [ch04 / Termination] Why can a short `preStop` sleep reduce errors during pod removal?
A: It delays `SIGTERM` while routing components stop sending traffic to the pod.
Extra: Both paths start together. The sleep allows time but does not confirm that routing has updated.

---

Q: [ch04 / Termination] An app has a `SIGTERM` handler, but it is started through a shell-form entrypoint and is always force-killed. What should you check first?
A: Whether the shell is PID 1 and fails to forward `SIGTERM` to the app.
Extra: Using exec form, or `exec` in the wrapper script, lets the app receive the signal directly.

---

Q: [ch04 / Rollbacks] A release ran a destructive database migration. Why is rolling back the Deployment not enough?
A: Rollback restores only an earlier pod template, not the database.
Extra: Keep schema changes compatible with the previous version, or plan a separate data recovery.

---

Q: [ch04 / Configuration] You edit a ConfigMap used as an environment variable. Why does the running container still show the old value?
A: Environment variables are set when the container starts.
Extra: Editing the ConfigMap does not itself trigger a rollout. `kubectl rollout restart` replaces the pods.

---

Q: [ch04 / Configuration] A mounted ConfigMap file never refreshes, even after waiting. Which mount option is a likely cause?
A: `subPath`.
Extra: Ordinary volume mounts refresh after a delay, and the app must still reread the file.

---

Q: [ch04 / Secrets] Why does encryption at rest not stop a user with Secret `get` permission from reading a value?
A: The API server decrypts it before returning it to an authorized request.
Extra: Encryption protects stored data, RBAC limits API access, and base64 is only encoding.

---

Q: [ch04 / Permissions] A user cannot `get` Secrets but can create pods in the namespace. Why can the user still obtain them?
A: The user can create a pod that mounts a Secret and reads or sends its value.
Extra: Treat permission to run code in a namespace as access to its Secrets.

---

Q: [ch04 / State] What happens to `emptyDir` data after a container restart compared with removal of its pod?
A: It survives the container restart but is deleted with the pod.
Extra: Files in the container's writable layer do not survive even the restart.

---

Q: [ch04 / State] A PVC is bound to a PV with reclaim policy `Delete`. What risk follows deleting the claim?
A: The underlying storage is destroyed too.
Extra: `Retain` keeps it for manual recovery, but retention is still not a backup.

---

Q: [ch04 / State] A replacement pod that uses an existing volume stays Pending although other nodes have spare CPU. What storage constraint could explain it?
A: The volume is reachable only from certain nodes, such as those in one zone, and none of them can take the pod.
Extra: The pod needs a node that satisfies both compute and volume constraints.

---

Q: [ch04 / StatefulSets] Why does a three-replica StatefulSet not by itself give you a replicated database?
A: It provides stable names and separate claims, but does not copy data between them.
Extra: Replication must come from the database or an operator that manages it.

---

Q: [ch04 / Diagnosis] A pod is in `CrashLoopBackOff` and the new container has no useful logs yet. Where do you look for the failed run's output?
A: `kubectl logs <pod> --previous`
Extra: `CrashLoopBackOff` describes the restart delay, not the cause. Also check the exit reason in `describe pod`.

---

Q: [ch04 / Diagnosis] A pod is `Pending` with no node assigned. Why are application logs the wrong first tool?
A: No container has started, so read the scheduling Events in `kubectl describe pod`.
Extra: Find the first failed gate before examining later ones.

---

Q: [ch04 / Diagnosis] A pod shows `1/1 Running`, but users cannot reach it. What does that status fail to prove?
A: That the client's network path to it works.
Extra: Test from the client side, then check EndpointSlices and NetworkPolicy. Outside users add DNS, load balancer and gateway hops.

---

Q: [ch04 / Node Failure] With about 50 s detection and a 300 s toleration, why is a pod on a powered-off node not replaced immediately?
A: The cluster first waits about 50 s to mark the node unreachable, then 300 s before deleting the pod.
Extra: Capacity returns only after those roughly 350 s plus scheduling, startup and readiness.

---

Q: [ch04 / Node Failure] Why can a StatefulSet pod on a silent node require manual action before replacement?
A: The old process may still be running, and a second copy with the same identity could corrupt data.
Extra: Verify that the node is really off or fenced before forcing deletion.

---

Q: [ch04 / Drain] How does draining a node differ from cordoning it?
A: Cordon only blocks new scheduling. Drain also requests eviction of pods already there.
Extra: DaemonSet pods are not evicted this way, so drain commonly needs `--ignore-daemonsets`.

---

Q: [ch04 / Disruption Budgets] A PDB requires 4 healthy pods and 5 are healthy. How many voluntary evictions can proceed right now?
A: One.
Extra: Allowed disruptions are 5 − 4. The next eviction waits until the healthy count recovers.

---

Q: [ch04 / Disruption Budgets] Why can a PDB not guarantee 4 healthy pods during a sudden node power loss?
A: It limits voluntary evictions and cannot prevent failures.
Extra: It also creates no capacity. Use enough replicas, spread across failure domains.
