## Readiness, Liveness, and Startup Probes

### Advance Organizer

**Where this sits.** This is a day-2 operations topic, meaning the work of keeping an app healthy after it is deployed.

**What you already have (refresher):**

- **Services and Cluster DNS (ch04.it02):** a Service gives a stable name and virtual IP, and sends new connections to the ready pods listed in its EndpointSlices.
- **Partial failure and timeouts (ch00.it13):** when a reply does not arrive in time, you cannot tell whether the other side is dead or only slow.

**The problem.** A process can be running and still be useless. It may still be loading data, be too busy to answer, or be stuck forever. Kubernetes cannot tell which from the fact that the process exists.

A **probe** is a small health check that the kubelet (the Kubernetes agent on each node) runs against a container again and again. There are three:

| Probe | Question it asks | What repeated failure does |
| --- | --- | --- |
| **Readiness** | Should this pod get new requests now? | Removes the pod from Service traffic |
| **Liveness** | Is this container broken in a way a restart would fix? | Restarts the container |
| **Startup** | Has this container finished starting? | Restarts the container |

> [!question] Entry Prediction  
> An app answers every request, including health checks, after 5 seconds. This lasts for 20 seconds, then it is fast again.
>
> - Readiness: check every 5 s, wait at most 1 s, act after 2 failures in a row.
> - Liveness: check every 10 s, wait at most 1 s, act after 5 failures in a row.
>
> Is the container (A) restarted, (B) taken out of traffic and later returned, or (C) left completely alone? Write down your choice and your reason.

> [!check]- Answer & Why  
> **B.** A 5 s reply is longer than the 1 s wait, so each check during the slowdown counts as a failure.
>
> Readiness needs only 2 failures, which takes about 6 to 11 s. Liveness needs 5 failures spread over more than 40 s. The slowdown ends at 20 s, so liveness sees only about 2 failures, then a success that resets its count.

### Concrete-to-Abstract Model

#### A grounded case

Take the kind of small HTTP service you wrote in ch00.it10. It is called `notes-api`. It has **4 workers**, which are slots that each handle one request at a time. When all 4 are busy, new requests wait in line, and that includes health checks.

```python
def do_GET(self):
    if self.path == "/healthz":    # used by startup and liveness
        self.reply(200)            # reply() is a small helper that sends a status
    elif self.path == "/ready":    # used by readiness
        self.reply(200)
    elif self.path == "/search":
        self.search()              # slow, real work
```

The two health paths do the same thing here. **The difference between probes is mainly what the kubelet does when they fail**, not the URL.

Before the app starts listening on its port, it loads a search index for about 70 seconds. It listens on all interfaces. If it listened only on loopback, the kubelet's checks, which go to the pod's IP address, could not reach it.

#### The configuration

```yaml
containers:
  - name: notes-api
    image: registry.example.com/notes-api:1.4
    startupProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 5
      failureThreshold: 24
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      periodSeconds: 5
      timeoutSeconds: 1
      failureThreshold: 2
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 10
      timeoutSeconds: 2
      failureThreshold: 6
```

#### What each setting means

| Field | Meaning | Default |
| --- | --- | --- |
| `periodSeconds` | Time between checks | 10 |
| `timeoutSeconds` | How long to wait for an answer | 1 |
| `failureThreshold` | Failures **in a row** before acting | 3 |
| `successThreshold` | Successes in a row to count as passing again (must be 1 for liveness and startup) | 1 |
| `initialDelaySeconds` | Wait before the first check | 0 |

An `httpGet` check succeeds on a status from 200 to 399. Any other status, a refused connection, or a timeout is a failure.

Two other check types appear often. `tcpSocket` succeeds if a TCP connection opens. `exec` runs a command inside the container and succeeds on exit status 0.

#### The structure

```mermaid
flowchart TD
    A["Container starts"] --> S{"Startup probe configured?"}
    S -- "yes" --> SP["Only the startup probe runs"]
    S -- "no" --> B["Liveness and readiness run independently"]
    SP -- "one success" --> B
    SP -- "failureThreshold reached" --> X["kubelet restarts the container"]
    B --> L["Liveness"]
    B --> R["Readiness"]
    L -- "failureThreshold reached" --> X
    X --> A
    R -- "failureThreshold reached" --> OUT["Pod not ready in EndpointSlice: no new Service connections"]
    R -- "successThreshold reached" --> IN["Pod ready in EndpointSlice: new connections allowed"]
```

A pod starts out **not ready** and must pass readiness to receive traffic. Liveness starts out assumed healthy.

A restart replaces the **container**, not the pod. The pod stays on the same node with the same IP, but everything the old process held in memory is lost.

#### The invariant

> **Readiness controls where new traffic goes. Liveness controls whether the process keeps running. Startup controls when the other two begin.**

To predict behavior, ask these in order:

1. Is startup still in progress? If so, only the startup probe matters.
2. Does this reply count as a failure (too slow, bad status, or refused)?
3. Are there enough failures **in a row**? One success resets a failure count.
4. Which probe reached its limit? That decides restart or removal.

#### How long until something happens?

Let $P$ be the period, $F$ the failure threshold and $T$ the timeout, with $T \le P$. When an app stops answering, the action happens after roughly:

$$
(F-1)\times P + T \quad\text{to}\quad F\times P + T
$$

The range exists because the trouble may begin just before a check or just after one. These figures are approximate, since real check times vary slightly. If failures are immediate (an error status or a refused connection), drop the $T$.

For `notes-api` liveness: $(6-1)\times 10 + 2 = 52$ s at the earliest, and $6 \times 10 + 2 = 62$ s at the latest.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: a 30-second overload

All 4 workers are busy from $t=0$ to $t=30$. A check sent during that time waits in line and takes 4 s to be answered. The check times below are chosen for illustration.

| Time sent (s) | Probe | Result | Failures in a row | Effect |
| --- | --- | --- | --- | --- |
| 2 | readiness | timeout at 3 s | readiness 1 | none yet |
| 4 | liveness | timeout at 6 s | liveness 1 | none yet |
| 7 | readiness | timeout at 8 s | readiness 2 | **removed from traffic** |
| 12 to 27 | readiness | all time out | readiness 3 to 6 | stays removed |
| 14 | liveness | timeout at 16 s | liveness 2 | none yet |
| 24 | liveness | timeout at 26 s | liveness 3 | none yet |
| 32 | readiness | 200 | readiness 0 | **back in traffic** |
| 34 | liveness | 200 | liveness 0 | count reset |

**Why each step happens:**

1. Readiness reacts first because it has a short period and a low threshold.
2. Removal stops new connections, so the line of waiting requests can drain.
3. Liveness reaches only 3 of the 6 failures it needs.
4. The process recovers with its memory intact. **Restarts: 0.**

#### Worked example 2: a true hang

Now all workers are stuck and will never finish. Readiness removes the pod as before. Removal cannot unstick anything. Liveness checks at 4, 14, 24, 34, 44 and 54 s all fail, and at about 56 s the kubelet restarts the container.

This is the design idea: **readiness acts quickly, liveness acts slowly.** Removal gets a chance to cure overload before a restart is used on a real hang.

#### Worked example 3: why the startup probe exists

Loading takes 70 s, and connections are refused until it ends.

| Setup | What happens | Result |
| --- | --- | --- |
| With the startup probe | About 14 checks fail, then one succeeds at about 70 to 75 s. The limit is 24, about 120 s. | Starts normally |
| Without it | Liveness reaches 6 failures at about 50 to 60 s, before loading ends. | Restarted, loads from zero, restarted again, forever |

You could instead set a large `initialDelaySeconds` on liveness. That is a fixed guess: every start waits the full delay before liveness can act. A startup probe hands over as soon as the app is up. You could also raise the liveness threshold, but then real hangs later on would take much longer to detect.

#### Faded practice

> [!question] Fill in the blanks  
> A colleague configures:
>
> - Liveness: period 5, timeout 1, failure threshold 3.
> - Readiness: period 10, timeout 1, failure threshold 3.
>
> Every check sent during the first 24 s takes 3 s to be answered. Later checks are answered instantly.
>
> 1. Does each check sent during the slowdown fail? ____
> 2. Liveness reaches its limit between ____ and ____ s.
> 3. Readiness can reach its limit no earlier than ____ s.
> 4. So the first action is ____.
> 5. The smallest liveness failure threshold that guarantees no restart is ____.

> [!check]- Answer & Why
>
> 1. **Yes.** 3 s is longer than the 1 s timeout.
> 2. **11 and 16 s**, from $(3-1)\times5+1$ and $3\times5+1$.
> 3. **21 s**, from $(3-1)\times10+1$.
> 4. **A restart.** Liveness is more aggressive than readiness, which is backwards. The pod does leave traffic when its container is killed, but a gentle removal never gets a chance to help.
> 5. **6.** At most 5 checks can be sent within the 24 s window (at 0, 5, 10, 15 and 20 s), so a sixth failure in a row cannot happen.

#### Misconception 1: "A failed readiness probe restarts the container"

**It does not.** Readiness failure only marks the pod not ready, so the Service stops sending it new connections. The process keeps running, and the checks continue so it can return. In worked example 1, readiness failed six times with zero restarts.

#### Misconception 2: "Liveness should fail when a dependency is down"

A **dependency** is something your app relies on, such as a database. Suppose liveness fails whenever the database is unreachable:

- Restarting your app does not repair the database.
- Every copy of your app sees the same outage, so all of them restart at about the same time.
- Pages that never needed the database go down too.

Liveness should test only **this process**, for problems that a restart can fix.

Be careful with readiness too. If every pod depends on the same database and readiness checks it, every pod is removed at once and the Service has nowhere to send requests. It is often better to stay ready and return a clear error for the affected requests.

#### Where this model stops applying

| Situation | What actually happens |
| --- | --- |
| A connection was already open when readiness failed | It is not cut by the removal. A reused (keep-alive) connection can keep sending requests to that pod. |
| A client calls the pod IP directly | Readiness does not block it. It affects Service routing. |
| All pods are not ready | The Service has no backend. Readiness cannot create capacity. |
| Some pods are removed under heavy load | The others receive more work and may fail too. |
| The process exits by itself, or is OOM-killed | The restart policy applies, with no probe needed. |
| A `tcpSocket` check on a hung app | It may still pass, because the kernel can accept the connection without the app doing anything. |
| CPU throttling from `cpu.max` | Replies can slow past the timeout even though the code is fine. |

### Exit Check (Production & Transfer)

Work these without looking back.

> [!question] 1. Explain and predict  
> Three replicas use a liveness check that queries the database (period 10, timeout 1, failure threshold 3). The database stops answering for 2 minutes.
>
> What happens to the pods? Why does it not help? What would you change?

> [!check]- Answer & Why  
> **What happens:** all three containers are restarted after roughly 21 to 31 s, and may be restarted again while the database is still down.
>
> **Why it does not help:** the fault is outside the containers. Restarting destroys in-memory work and takes down requests that did not need the database. A timeout also cannot show whether the database is dead or only slow, so a short database slowdown could cause the same restarts.
>
> **Change:** make liveness answer from the process alone, without touching the database. Keep readiness for conditions where sending traffic elsewhere would help, such as this one pod being unable to take work. For a database shared by all replicas, return an error from the affected requests.

> [!question] 2. Write it yourself  
> You run a model server, a program that loads a large file of learned numbers into memory and then answers requests. Write all three probe blocks and justify every threshold.
>
> - Port 9000, with paths `/live` and `/ready`.
> - Loading takes up to 240 s, and the port is closed until it finishes.
> - One worker. The server holds at most 4 requests at once (1 running, 3 waiting), each taking up to 30 s. Health checks wait in the same line. Each request uses a new connection.
>
> Requirements:
>
> - No restart during a normal load.
> - One full burst of 4 requests must not cause a restart.
> - A busy pod should leave traffic within about 15 s.
> - A true hang should be restarted within 4 minutes.
>
> Then name one case your settings do **not** protect against.

> [!check]- Answer & Why  
> One valid design:
>
> 
>
```yaml
startupProbe:
  httpGet:
    path: /live
    port: 9000
  periodSeconds: 10
  failureThreshold: 30
readinessProbe:
  httpGet:
    path: /ready
    port: 9000
  periodSeconds: 5
  timeoutSeconds: 1
  failureThreshold: 2
livenessProbe:
  httpGet:
    path: /live
    port: 9000
  periodSeconds: 10
  timeoutSeconds: 1
  failureThreshold: 18
```
>
> **Startup:** $30 \times 10 = 300$ s, which covers the 240 s load with a margin.
>
> **Readiness:** removal after about 6 to 11 s, within the 15 s target.
>
> **Liveness, burst:** removal takes up to 11 s, and draining 4 requests takes up to 120 s, about 131 s in total. The earliest restart is $(18-1)\times10+1 = 171$ s, so the burst survives.
>
> **Liveness, hang:** the latest restart is $18\times10+1 = 181$ s, under 240 s.
>
> **Not protected:** repeated bursts. The pod may drain, become ready and fill up again between two liveness checks, so failures keep adding up and a healthy server is restarted. The sound fix is in the application: answer `/live` outside the request line, so that being busy does not look like being dead. Also, if every replica is busy at once, all leave traffic and clients get failures. Probes cannot solve that; you need more capacity or a way to reject excess requests cleanly.

### Retention Anchors

**Core primitives**

- **Readiness:** "send me traffic?" Failure removes the pod from the Service.
- **Liveness:** "am I beyond recovery?" Failure restarts the container.
- **Startup:** "am I up yet?" It holds back the other two until it succeeds once.

**Causal edges**

- Reply slower than `timeoutSeconds` → that check fails.
- `failureThreshold` failures in a row → that probe's action.
- Readiness failure → no new connections → an overloaded pod can drain.
- Liveness failure → restart → memory and in-progress work are lost.
- Longer period or higher threshold → more patience, but slower detection.

**Boundary conditions**

- A probe sees only what its check exercises.
- A timeout cannot separate slow from dead.
- Readiness removal does not close existing connections.
- Liveness should not depend on anything a restart cannot repair.
