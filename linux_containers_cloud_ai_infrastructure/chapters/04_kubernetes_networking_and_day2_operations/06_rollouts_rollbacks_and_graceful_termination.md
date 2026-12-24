## Rollouts, Rollbacks, and Graceful Termination

**Evidence labels:** **[Verified]** means checked against documentation on 2026-12-24. **[Inference]** means reasoned from established behavior. **[Unverified]** means background knowledge not re-checked for this unit. Unlabeled text covers definitions, arithmetic, worked-example assumptions and earlier concepts.

### Advance Organizer

**Where you are.** A Deployment keeps a set of Pods running, a Service sends traffic to the Ready ones, and probes report their health. This unit covers the riskiest routine operation on that setup: **replacing running software while users are using it**.

**Refreshers**

- **Probes (ch04.it05):** readiness controls whether a Pod gets Service traffic, liveness restarts a stuck container, and startup holds off the other two while a slow app boots.
- **Signals (ch02.it07):** `SIGTERM` asks a process to stop and can be handled, while `SIGKILL` ends it immediately and cannot be caught.

**Two plain terms**

- A **rollout** is the process of replacing old-version Pods with new-version Pods.
- An **in-flight request** is one the server has received but not yet answered.

**What you will learn:** the two settings that pace a rollout, how to return to an earlier version, and what happens while a Pod shuts down.

> [!question] Entry Prediction  
> A Deployment runs 4 Pods. A new version starts normally, but every checkout request returns an error. Its readiness probe requests `/healthz`, which answers "OK" whenever the process is running.
>
> 1. How many Pods end up on the broken version?
> 2. When Kubernetes removes an old Pod, which happens first: traffic stops arriving, or the app receives `SIGTERM`?
>
> Commit to both answers before opening the block.

> [!check]- Answer & Why
>
> 1. **All 4.** Kubernetes sees only the probe's answer. The probe says "OK", so each new Pod counts as Ready and the rollout continues.
> 2. **Neither is guaranteed to be first.** Traffic removal and process shutdown start together and run independently. The app can receive `SIGTERM` while new requests are still arriving.

---

### Concrete-to-Abstract Model

#### The case

`shop-api` has 4 Pods running version `v1`. Each Pod can handle 50 requests per second (req/s). Peak traffic is 170 req/s.

| Ready Pods | Capacity | Enough for 170 req/s? |
| --- | --- | --- |
| 5 | 250 req/s | Yes |
| 4 | 200 req/s | Yes |
| 3 | 150 req/s | **No**, 20 req/s short |

So this service should never drop below 4 Ready Pods during a rollout.

#### The two pacing settings

- **`maxSurge`**: how many *extra* Pods may exist above the desired count.
- **`maxUnavailable`**: how many of the desired Pods may be *missing from service*.

Together they form a ceiling and a floor:

$$
\text{ceiling} = \text{replicas} + \text{maxSurge} \qquad \text{floor of available Pods} = \text{replicas} - \text{maxUnavailable}
$$

Here, an **available** Pod is one that is Ready. (An optional setting, `minReadySeconds`, can require it to stay Ready for a while first. It is 0 by default. [Unverified])

Both settings accept a number or a percentage. The default for each is 25% [Unverified]. **[Verified]** Percentages are taken from the desired replica count, with `maxSurge` rounded up and `maxUnavailable` rounded down. [kubernetes](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)

For `shop-api`, choose `maxSurge: 1` and `maxUnavailable: 0`. The ceiling is 5 and the floor is 4.

#### Revisions: what makes going back possible

Recall that a Deployment does not manage Pods directly. It manages **ReplicaSets**, and each ReplicaSet holds one **Pod template** (the recipe for a Pod: image, probes, and so on).

A **revision** is one saved version of that template. When you change the template, the Deployment creates a new ReplicaSet, scales it up, and scales the old one down. The old one is kept at 0 Pods. **[Verified]** By default, 10 old ReplicaSets are retained. [kubernetes](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 220" width="100%" role="img" aria-label="(svg_diagram) Rollback reuses the template kept in an old ReplicaSet">  
<title>(svg_diagram) Rollback reuses the template kept in an old ReplicaSet</title>  
<rect x="0" y="0" width="720" height="220" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="#111" text-anchor="middle">  
<text x="360" y="20" font-weight="bold">(svg_diagram) Deployment, ReplicaSets, and rollback</text>  
<rect x="260" y="36" width="200" height="50" rx="6" fill="`#e8f0fe`" stroke="#333" />  
<text x="360" y="57">Deployment: shop-api</text>  
<text x="360" y="75">current template: v2</text>  
<rect x="60" y="145" width="220" height="50" rx="6" fill="`#eeeeee`" stroke="#333" stroke-dasharray="5 4" />  
<text x="170" y="166">ReplicaSet, revision 1</text>  
<text x="170" y="184">template v1, 0 Pods (kept)</text>  
<rect x="440" y="145" width="220" height="50" rx="6" fill="`#e6f4ea`" stroke="#333" />  
<text x="550" y="166">ReplicaSet, revision 2</text>  
<text x="550" y="184">template v2, 4 Pods</text>  
<line x1="300" y1="86" x2="200" y2="143" stroke="#333" marker-end="url(#rb)" />  
<line x1="420" y1="86" x2="520" y2="143" stroke="#333" marker-end="url(#rb)" />  
<path d="M150 143 C140 80 190 62 258 61" fill="none" stroke="`#b3261e`" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#rb)" />  
<text x="110" y="62" fill="`#b3261e`">undo: copy v1</text>  
<text x="110" y="79" fill="`#b3261e`">template back</text>  
</g>  
</svg>

**Rollback** means making an earlier template current again. It is *not* a rewind of time. It is another rollout, paced by the same two settings and judged by the same probes.

#### What happens when one Pod is removed

Removing a Pod starts two separate paths.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" width="100%" role="img" aria-label="(svg_diagram) Pod termination runs a traffic path and a process path in parallel">  
<title>(svg_diagram) Pod termination runs a traffic path and a process path in parallel</title>  
<rect x="0" y="0" width="720" height="290" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="12" fill="#111" text-anchor="middle">  
<text x="360" y="20" font-size="13" font-weight="bold">(svg_diagram) Two paths that do not wait for each other</text>  
<rect x="8" y="112" width="125" height="56" rx="6" fill="`#fef7e0`" stroke="#333" />  
<text x="70" y="136">Pod marked</text>  
<text x="70" y="154">Terminating, t=0</text>  
<text x="437" y="46" font-weight="bold">Traffic path</text>  
<rect x="165" y="56" width="165" height="56" rx="6" fill="`#e8f0fe`" stroke="#333" />  
<text x="247" y="80">EndpointSlice entry</text>  
<text x="247" y="98">set to not ready</text>  
<rect x="355" y="56" width="165" height="56" rx="6" fill="`#e8f0fe`" stroke="#333" />  
<text x="437" y="80">kube-proxy, gateways</text>  
<text x="437" y="98">update their rules</text>  
<rect x="545" y="56" width="165" height="56" rx="6" fill="`#e8f0fe`" stroke="#333" />  
<text x="627" y="80">New connections</text>  
<text x="627" y="98">stop arriving</text>  
<text x="437" y="174" font-weight="bold">Process path (kubelet on the Pod's node)</text>  
<rect x="165" y="184" width="165" height="56" rx="6" fill="`#e6f4ea`" stroke="#333" />  
<text x="247" y="208">Run preStop hook</text>  
<text x="247" y="226">(if one is defined)</text>  
<rect x="355" y="184" width="165" height="56" rx="6" fill="`#e6f4ea`" stroke="#333" />  
<text x="437" y="208">Send SIGTERM:</text>  
<text x="437" y="226">finish work, exit</text>  
<rect x="545" y="184" width="165" height="56" rx="6" fill="`#fce8e6`" stroke="#333" />  
<text x="627" y="208">SIGKILL, only if</text>  
<text x="627" y="226">still running at limit</text>  
<line x1="133" y1="128" x2="163" y2="90" stroke="#333" marker-end="url(#tm)" />  
<line x1="133" y1="152" x2="163" y2="208" stroke="#333" marker-end="url(#tm)" />  
<line x1="330" y1="84" x2="353" y2="84" stroke="#333" marker-end="url(#tm)" />  
<line x1="520" y1="84" x2="543" y2="84" stroke="#333" marker-end="url(#tm)" />  
<line x1="330" y1="212" x2="353" y2="212" stroke="#333" marker-end="url(#tm)" />  
<line x1="520" y1="212" x2="543" y2="212" stroke="#333" marker-end="url(#tm)" />  
<line x1="165" y1="256" x2="710" y2="256" stroke="`#b3261e`" stroke-width="2" />  
<text x="437" y="275" fill="`#b3261e`">One grace period clock covers preStop AND shutdown (default 30 s)</text>  
</g>  
</svg>

- A **`preStop` hook** is an action Kubernetes runs inside the container's lifecycle *before* sending `SIGTERM`. A common one is simply "sleep for a few seconds", during which the app keeps serving as normal.
- The **grace period** (`terminationGracePeriodSeconds`) is the total time allowed for shutdown before `SIGKILL`.

**[Verified]** The control plane evaluates the Pod's removal from EndpointSlices at the same time as the kubelet starts shutting it down. The grace period countdown starts before the `preStop` hook runs. [kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)[kubernetes](https://www.kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)

**Invariant (the rule to hold on to):** a request is safe only if the Pod is still able to accept it when it arrives **and** stays alive until it is answered.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: the complete manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 4
  selector:
    matchLabels: { app: shop-api }
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # ceiling = 5
      maxUnavailable: 0    # floor = 4
  template:
    metadata:
      labels: { app: shop-api }
    spec:
      terminationGracePeriodSeconds: 30   # total shutdown budget
      containers:
      - name: api
        image: registry.example.com/shop-api:v2
        ports: [{ containerPort: 8080 }]
        readinessProbe:                   # gates the rollout
          httpGet: { path: /ready, port: 8080 }
          periodSeconds: 2
        lifecycle:
          preStop:
            sleep: { seconds: 5 }         # delays SIGTERM
```

**[Verified]** The current documentation lists `sleep` as a hook action that pauses the container for a set time. On older clusters, people ran the `sleep` program through an `exec` hook instead, which requires that program to exist inside the image. [kubernetes](https://www.kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)[kubernetes](https://kubernetes.io/blog/2025/05/14/Kubernetes-v1-33-updates-to-container-lifecycle/)

#### Worked example 2: simulate the rollout Pod by Pod

The table counts Pods that are not terminating.

| Step | What happens | `v1` Ready | `v2` Ready | `v2` not Ready | Why this move is allowed |
| --- | --- | --- | --- | --- | --- |
| 0 | Start | 4 | 0 | 0 | Steady state |
| 1 | Create `v2` Pod A | 4 | 0 | 1 | 5 Pods equals the ceiling |
| 2 | A passes readiness | 4 | 1 | 0 | Now 5 Ready, one above the floor |
| 3 | Remove one `v1` Pod | 3 | 1 | 0 | 4 Ready still meets the floor |
| 4 | Create `v2` Pod B | 3 | 1 | 1 | Back to the ceiling of 5 |
| 5 | B passes, remove one `v1` | 2 | 2 | 0 | Floor still met |
| 6 | Repeat for C | 1 | 3 | 0 | Same rule |
| 7 | Repeat for D | 0 | 4 | 0 | Done |

**If Pod A never passes readiness,** the table stops at step 1. All 4 old Pods keep serving, because removing one would break the floor.

A terminating Pod no longer counts as a replica, so for a short time you may see more than 5 Pods physically running. [Inference]

#### Worked example 3: find where requests drop

Assume:

- Traffic is 170 req/s, spread across 5 Ready Pods, so **34 req/s per Pod**.
- Every request opens a new connection, and nothing retries.
- All routing rules finish updating 2 seconds after removal starts. This number is illustrative, not a Kubernetes guarantee.
- On `SIGTERM`, the app immediately stops accepting connections, finishes in-flight requests, and exits.
- The longest request takes 8 seconds.

**Without `preStop`:**

| Time | Traffic path | Process path | Result |
| --- | --- | --- | --- |
| 0 s | Update begins | `SIGTERM` sent, app stops accepting | Connections still being routed here fail |
| 0–2 s | Rules still updating | Finishing old requests | $34 \times 2 = 68$ failures |
| 2 s | Update complete | Finishing old requests | No more new arrivals |

Across 4 old Pods, that is about **272 failed requests per rollout**, even though the app handles `SIGTERM` correctly.

**With a 5-second `preStop` sleep:**

| Time | Traffic path | Process path | Result |
| --- | --- | --- | --- |
| 0 s | Update begins | Sleep starts, app keeps accepting | Requests succeed |
| 2 s | Update complete | Still sleeping | New traffic has stopped |
| 5 s | Already complete | `SIGTERM` sent | Nothing new to reject |
| By 10 s | Already complete | Last request (accepted by 2 s, up to 8 s long) finishes; app exits | **0 failures** |

The process exits well before the 30-second limit.

**A safe sizing rule.** If you cannot be sure when routing finishes, allow for requests arriving right up to `SIGTERM`:

$$
T_{\text{preStop}} + T_{\text{longest request}} < T_{\text{grace}}
$$

**[Verified]** If the hook is still running when the grace period expires, the kubelet asks for a one-time extension of 2 seconds. That is not a substitute for a large enough grace period. [kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)

#### Worked example 4: reverse a bad release

`v2` passed readiness but returns wrong prices.

```bash
kubectl rollout history deployment/shop-api                 # 1. list revisions
kubectl rollout history deployment/shop-api --revision=1    # 2. inspect the target template
kubectl rollout undo deployment/shop-api --to-revision=1    # 3. restore it
kubectl rollout status deployment/shop-api                  # 4. wait and confirm
```

1. **List**, so you know what exists.
2. **Inspect**, because a revision number alone does not tell you which image it holds.
3. **Undo.** Without `--to-revision`, this returns to the previous revision. [Unverified]
4. **Confirm**, because the rollback is itself a rollout and can stall.

The restored template receives a new, higher revision number. [Unverified] Also correct the image tag in your saved YAML file. If someone applies the old file that still says `v2`, the bad release returns. [Inference]

#### Faded practice A: rounding

> [!question] Fill in the last two rows  
> A Deployment has `replicas: 10`, `maxSurge: 25%`, `maxUnavailable: 25%`.
>
| Quantity | Value |
| --- | --- |
| 25% of 10 | 2.5 |
| `maxSurge` (round up) | 3 |
| `maxUnavailable` (round down) | 2 |
| Maximum non-terminating Pods | ? |
| Minimum available Pods | ? |

> [!check]- Answer & Why  
> Maximum is $10 + 3 = 13$. Minimum is $10 - 2 = 8$.
>
> The rounding directions both favor availability: you may create slightly more, and remove slightly fewer.

#### Faded practice B: the shutdown budget

> [!question] Find the failure and fix it  
> `preStop` sleeps 10 s, the longest request takes 25 s, and the grace period is 30 s. A slow proxy may send new requests right up to `SIGTERM`.
>
> 1. When can the last request finish?
> 2. What happens to it?
> 3. What would you change?

> [!check]- Answer & Why
>
> 1. At up to $10 + 25 = 35$ s.
> 2. `SIGKILL` arrives at 30 s, so the request is cut off.
> 3. Set `terminationGracePeriodSeconds` above 35, for example 45. The extra 10 s is margin. Shortening the sleep instead could reopen the routing gap.

#### Misconception repair 1: "Kubernetes knows whether the new version is correct"

**It does not.** It knows only what your checks report.

| Readiness setup for the broken-checkout release | What the rollout does |
| --- | --- |
| No readiness probe | A started container is treated as Ready, so the rollout proceeds [Unverified] |
| `/healthz` always answers "OK" | Rollout completes with checkout broken |
| Check that exercises the broken code path safely | Rollout stalls and old Pods keep serving |

A good readiness check tests whether *this Pod* can do its job. Be careful about checking a shared dependency: if one database outage fails every Pod's probe, the Service has no Ready Pods at all. No probe catches every bug, so watch error rates during a release.

A stalled rollout also does not undo itself. **[Verified]** After `progressDeadlineSeconds` without progress (600 seconds by default), Kubernetes marks the rollout as not progressing. The controller keeps retrying. You decide whether to roll back. [kubernetes](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)[support.huaweicloud.com](https://support.huaweicloud.com/intl/en-us/ae-ad-1-usermanual-cce/cce_10_0397.html)

#### Misconception repair 2: "A Pod stops receiving traffic before it gets `SIGTERM`"

**There is no such ordering.** The two paths in the diagram run in parallel, and routing updates must reach every node. A `preStop` sleep *gives routing time to catch up*; it does not *confirm* that it has. Choose its length from how slowly your routing layer updates.

**Open connections are a second trap.** Service balancing is done per connection. A client that keeps one TCP connection open may keep sending requests to the old Pod after routing rules change. [Inference] On shutdown, the app should finish the current response and then close such connections.

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Causal explanation  
> With `maxUnavailable: 0`, why can a release that fails readiness cause no loss of Ready capacity, while a perfectly healthy release still causes failed requests?

> [!check]- Answer & Why  
> **Failing release:** an old Pod may be removed only if the available count stays at or above the desired count. A new Pod that never becomes Ready adds nothing to that count, so no old Pod is removed.
>
> **Healthy release:** old Pods are removed, and removal starts the traffic path and process path together. If the app stops accepting before routing has updated, new connections fail.
>
> The rollout settings control **how many** Pods change. Termination handling controls **how safely each one leaves**.

> [!question] 2. Production: design it yourself  
> `report-api` has 6 replicas. Each Pod handles 90 req/s and peak traffic is 400 req/s. The cluster has room for **no extra Pods**. Routing updates take up to 5 s, and the longest request takes 40 s.
>
> Write values for `maxSurge`, `maxUnavailable`, the `preStop` sleep, and `terminationGracePeriodSeconds`. Justify each.

> [!check]- Answer & Why
>
> - **`maxSurge: 0`.** There is no room, so a surge Pod would stay Pending.
> - **`maxUnavailable: 1`.** You need $400 / 90 = 4.44$, so at least 5 Pods. That allows one of the 6 to be missing. A value of 2 leaves 4 Pods, or 360 req/s. Kubernetes does not allow both settings to be 0 [Unverified], and here one must be above 0 for any Pod to be replaced.
> - **`preStop` sleep of about 10 s.** It must exceed the 5 s routing delay, with margin.
> - **Grace period of about 60 s.** It must exceed $10 + 40 = 50$ s. The default of 30 s would kill long requests.
>
> You also need a meaningful readiness probe and an app that handles `SIGTERM`. Terminating Pods still use resources until they exit, so with a truly full cluster a replacement may wait in Pending until the old Pod is gone. [Inference]

> [!question] 3. Transfer: when rollback is not enough  
> Release `v3` renamed a database column as it started up. `v3` then turns out to be faulty, and you run `kubectl rollout undo`. The `v2` code expects the old column name. What happens, and what should have been done?

> [!check]- Answer & Why  
> Rollback restores the **Pod template**, not the database. The `v2` Pods run against the renamed column and their queries fail. If readiness does not exercise that query, they are still marked Ready.
>
> Make schema changes compatible in stages: add the new column, run code that works with both, move the data, and remove the old column only once no version you might return to needs it. A rolling update also runs old and new code **at the same time**, so compatibility is required even without a rollback.

**Mastery gate:** you pass if you can reproduce the rollout table for new settings, name both termination paths, and justify your numbers in question 2.

---

### Retention Anchors

**Core primitives**

| Primitive | Meaning |
| --- | --- |
| `maxSurge` | Extra Pods allowed above the desired count |
| `maxUnavailable` | Desired Pods allowed to be out of service |
| Revision | A saved Pod template, held by a ReplicaSet |
| Rollback | A new rollout that uses an old template |
| `preStop` | Action that runs before `SIGTERM` |
| Grace period | Total shutdown time before `SIGKILL` |

**Causal edges**

- New Pod Ready → available count rises → an old Pod may be removed.
- New Pod never Ready → no room below the floor → rollout stalls.
- Pod removal → traffic path **and** process path start together.
- `preStop` sleep → `SIGTERM` is delayed → routing gets time to update.
- Shutdown longer than grace period → `SIGKILL` → in-flight requests are lost.

**Boundary conditions**

- The floor protects a count of Ready Pods, not correctness.
- Surge needs a node with room, or the new Pod stays Pending.
- A `preStop` sleep is a timing allowance, not a confirmation.
- `SIGTERM` helps only if your app actually receives and handles it (check exec form and PID 1 behavior).
- Rollback does not reverse database changes or other effects outside the Pod template.

**Next:** ch04.it07 covers how Pods receive configuration, secrets, and permissions.
