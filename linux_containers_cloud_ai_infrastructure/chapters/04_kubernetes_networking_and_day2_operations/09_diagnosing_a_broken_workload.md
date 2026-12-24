## Diagnosing a Broken Workload

### Advance Organizer

**Goal.** Starting from a symptom, pick the next command and place the fault in one of four areas: **image**, **scheduling**, **configuration** or **network**.

**Refreshers**

- **ch03.it06:** the scheduler first *filters out* nodes that cannot run a pod, then *scores* the rest.
- **ch04.it05:** a failed readiness probe stops Service traffic to a pod, a failed liveness probe restarts the container, and a startup probe holds both off until the application has started.
- **ch04.it07:** pods receive settings from ConfigMaps and Secrets, and environment variables are read when a container starts.

**When to use this.** Use it when a workload will not start, keeps restarting, never becomes ready, or cannot be reached.

**New words.** `kubectl` is the command-line program that talks to the API server. You will use it to read four kinds of evidence:

| Evidence | Plain meaning | Question it answers |
| --- | --- | --- |
| **Object status** | What the cluster currently observes about an object (its `spec` is what you asked for) | What state is it in now? |
| **Events** | Short, timestamped notes that cluster components record about an object | What did the cluster try, and what happened? |
| **Current and previous logs** | Output of the running container, or of the run before it | What did the program say? |
| **Failure state** | A short reason such as `CrashLoopBackOff` or `ImagePullBackOff` | Which step is stuck? |

> [!question] Entry Prediction  
> A pod shows `CrashLoopBackOff`. A teammate says, "That's the error. Delete the pod and it will come back clean." The real problem is a bad value in a ConfigMap. What will happen after the delete?

> [!check]- Answer & Why  
> The Deployment's ReplicaSet creates a replacement from the **same pod template**, which reads the **same bad ConfigMap**. The new pod crashes the same way.
>
> `CrashLoopBackOff` is not a root cause. It says the container keeps exiting and Kubernetes is waiting before the next restart. You still have to find out *why* it exits. Deleting the pod also throws away that pod's logs, which are your best evidence.

---

### Conceptual Why + Worked Example

#### Why there is an order

A pod has to pass a series of gates:

**get a node → get the image → create the container → keep the process running → become ready → receive traffic**

A later step cannot happen until the earlier ones succeed. So find the **first gate that failed**. A pod with no node has no logs, because no program has run.

#### The broken workload

Run this only on a disposable lab cluster. It contains two planted faults. Save it as `web.yaml` and run `kubectl apply -f web.yaml`.

```yaml
apiVersion: v1
kind: ConfigMap
metadata: {name: web-config}
data:
  PORT: "80a0"              # fault 1
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: web}
spec:
  replicas: 1
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      containers:
      - name: web
        image: python:3.12-slim
        env:
        - name: PORT
          valueFrom:
            configMapKeyRef: {name: web-config, key: PORT}
        command: ["python", "-u", "-c"]
        args:
        - |
          import os, http.server as h
          port = int(os.environ["PORT"])
          print("listening on", port)
          h.ThreadingHTTPServer(("0.0.0.0", port), h.SimpleHTTPRequestHandler).serve_forever()
        readinessProbe:
          httpGet: {path: /, port: 8080}
---
apiVersion: v1
kind: Service
metadata: {name: web}
spec:
  selector: {app: web}
  ports: [{port: 80, targetPort: 8000}]   # fault 2
```

The outputs below are shortened examples. Your names, times and message wording will differ.

#### Step 1: Survey

```text
$ kubectl get pods
NAME                   READY   STATUS             RESTARTS      AGE
web-6d5f8c7b9d-4xk2p   0/1     CrashLoopBackOff   4 (30s ago)   3m
```

**Reasoning:** restarts above zero mean a container ran and ended. That suggests the pod has a node and an image, so look at why the process exits.

#### Step 2: Read the status and Events

```text
$ kubectl describe pod web-6d5f8c7b9d-4xk2p
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
    Restart Count:  4
Events:
  Normal   Scheduled  Successfully assigned default/web-... to node-2
  Normal   Pulled     Container image "python:3.12-slim" already present
  Normal   Started    Started container web
  Warning  BackOff    Back-off restarting failed container
```

**Reasoning:** `State` is *now* (waiting). `Last State` is *how the previous run died*. Exit status 1 means the program ended with an error of its own. The Events confirm that scheduling and the image both worked.

The waiting time grows between restarts. By default, it starts at 10 seconds, doubles, and stops growing at five minutes. Your cluster's version or settings may differ. [dev](https://dev.to/devopsdrops/debugging-crashloopbackoff-in-kubernetes-step-by-step-exit-codes-logs-and-probes-2jip)

#### Step 3: Read the dead run's words

```text
$ kubectl logs web-6d5f8c7b9d-4xk2p --previous
Traceback (most recent call last):
  File "<string>", line 2, in <module>
ValueError: invalid literal for int() with base 10: '80a0'
```

**Reasoning:** plain `kubectl logs` reads the current run, which may be empty or not started. `--previous` reads the run that already crashed. The message names the bad value, so this is a **configuration** fault.

#### Step 4: Fix the source, then restart

Change `PORT` to `"8080"` in `web.yaml`, then run:

```bash
kubectl apply -f web.yaml
kubectl rollout restart deployment/web   # replace pods using the Deployment
kubectl get pods
```

```text
NAME                  READY   STATUS    RESTARTS   AGE
web-7b8c9d5f4-q9m7t   1/1     Running   0          20s
```

**Reasoning:** replacing a pod is useful *after* the cause is fixed. The replacement starts with the corrected value.

#### Step 5: Test what a client sees

`1/1` shows the readiness probe passed. It does not show that the Service works. Start a temporary pod that makes one request and is then removed:

```text
$ kubectl run client --rm -it --restart=Never \
    --image=curlimages/curl:8.10.1 -- curl -sS -m 3 http://web
curl: (7) Failed to connect to web port 80 ...: Couldn't connect to server
```

**Reasoning:** the name `web` did not produce a "could not resolve" error, so DNS answered. The connection failed afterwards. Check where the Service sends traffic.

#### Step 6: Follow the Service to the pod

An EndpointSlice is the list of pod addresses and ports behind a Service.

```text
$ kubectl describe endpointslice -l kubernetes.io/service-name=web
Ports:      8000/TCP
Endpoints:
  - Addresses:  10.244.2.7
    Conditions: Ready: true
```

**Reasoning:** the pod is selected and ready, but traffic goes to port **8000** while the program listens on **8080**. This is a **network** path fault. Set `targetPort: 8080`, apply again, and repeat Step 5. It should now return an HTML directory listing. No pod restart is needed, because only the Service changed.

---

### The Procedure as a Picture

```mermaid
flowchart TD
    A["kubectl get pods"] --> B{"Has a node?"}
    B -- "No: Pending" --> S["SCHEDULING<br/>describe pod: FailedScheduling"]
    B -- "Yes" --> C{"Got the image?"}
    C -- "No: ErrImagePull or ImagePullBackOff" --> I["IMAGE<br/>describe pod: pull error"]
    C -- "Yes" --> D{"Container created?"}
    D -- "No: config error or failed mount" --> CF["CONFIGURATION<br/>describe pod: missing object or key"]
    D -- "Yes" --> E{"Process stays up?"}
    E -- "No: CrashLoopBackOff" --> X["describe pod: Last State<br/>logs --previous"]
    E -- "Yes" --> F{"Ready?"}
    F -- "No" --> P["describe pod: probe Events<br/>kubectl logs"]
    F -- "Yes, but unreachable" --> N["NETWORK<br/>client test, EndpointSlice,<br/>DNS name, NetworkPolicy"]
```

`CrashLoopBackOff` and "not ready" do not name one of the four areas by themselves. The exit details, logs and probe Events decide which area is at fault.

#### Reading exit details

| Last State shows | Likely meaning | Check next |
| --- | --- | --- |
| Exit 1 | Program reported an error | `logs --previous` |
| Exit 0 | Program finished, but a Deployment expects it to keep running | The container's command |
| Exit 127 | Often "command not found" from a shell | Command and image contents |
| `OOMKilled`, exit 137 | The container was killed for running out of memory | Memory limit and actual use |
| Exit 137 or 143 with probe Events | Stopped by SIGKILL or SIGTERM, possibly after failed liveness checks | Probe settings and application health |

#### Reading client errors

| Client sees | Usual direction |
| --- | --- |
| Cannot resolve host | Wrong Service name, or a DNS problem |
| Connection refused | No ready endpoint, wrong `targetPort`, or a program listening only on loopback |
| Timeout | NetworkPolicy dropping traffic, a broken path, or a very slow application |
| HTTP 500 | The request arrived; read the application's current logs |

These are clues, not proof. Exact behavior can differ between network plugins.

---

### Faded Example

A new pod named `ranker` needs about 200 MiB of memory to load its data. Each node has 8 GiB in total.

> [!question] Fill in blanks A to F  
> **1.** `kubectl get pods` shows `0/1 Pending 0 restarts`.  
> Should you read logs now? **A: ______**
>
> **2.** You run **B: ______** and see:  
> `FailedScheduling: 0/3 nodes are available: 3 Insufficient memory.`  
> The manifest requests `16Gi`. Fault area: **C: ______**
>
> **3.** A teammate changes both the request and the limit to `64Mi`. The pod is scheduled, then shows `CrashLoopBackOff`.  
> To see how it died, read **D: ______** in the pod description. It shows `OOMKilled`, exit 137.
>
> **4.** `kubectl logs ranker --previous` shows only `loading data...`. Why is there no error message? **E: ______**
>
> **5.** Your fix: **F: ______**

> [!check]- Answer & Why  
> **A: No.** No container has run, so there is no program output.
>
> **B: `kubectl describe pod ranker`.** Its Events give the scheduler's reasons.
>
> **C: Scheduling.** Filtering rejected every node because none had 16 GiB of allocatable memory left to reserve. The scheduler compares **requests**, not actual use.
>
> **D: `Last State`** (its reason and exit code).
>
> **E:** An out-of-memory kill uses SIGKILL. The program cannot catch it, so it gets no chance to print an error.
>
> **F:** For example, request `256Mi` and limit `384Mi`, apply, and confirm the pod stays up. This leaves room above the 200 MiB need. Measure real peak use before choosing production values. The fault at this stage is **configuration**: the memory limit is below what the program needs.

---

### Boundary Conditions & Failure Modes

**Evidence disappears.**

- Events are temporary (kept for one hour by default). An empty Events list does not mean nothing happened.
- `--previous` only reaches back one run. Deleting or replacing the pod removes access to its logs this way. [spot.rackspace.com](https://spot.rackspace.com/blog/crashloopbackoff-in-kubernetes)

**Empty logs have several causes.** The program may never have started (for example, a wrong command), may write to a file, or may be holding output in a buffer. Check the reason and message under `Last State`. For a pod with several containers, choose one with `-c <name>`.

**Status names can mislead.**

- A missing ConfigMap used as a required environment variable usually shows `CreateContainerConfigError`. One mounted as a required volume usually leaves the pod in `ContainerCreating` with `FailedMount` Events.
- `ImagePullBackOff` may mean a wrong tag, rejected registry credentials, or a node that cannot reach the registry. Read the pull error.
- `Pending` can also come from taints, affinity rules or an unbound volume claim, not just CPU and memory.
- Exit 137 alone does not prove an out-of-memory kill. It only indicates SIGKILL.

**Your test client is not the real client.** NetworkPolicy can allow or block pods based on their labels. A temporary pod may succeed where the real client fails, or the reverse.

**The four areas do not cover everything.** A healthy, reachable service can still return wrong results because of a bug in its code.

---

### Exit Check

#### Unassisted problem

> [!question] For each case, name the fault area, the next command and the likely fix  
> **A.** `ImagePullBackOff`. You have not yet seen the Events. The manifest says `image: shop/api:v2.1.O`.
>
> **B.** `CreateContainerConfigError`. Event: `couldn't find key DATABASE_URL in ConfigMap default/api-config`.
>
> **C.** Pod is `1/1 Running`. The client's request **times out**. The EndpointSlice shows the correct port and `Ready: true`.

> [!check]- Answer & Why  
> **A.** Likely **image**. Run `kubectl describe pod <name>` before editing. The tag ends in the letter `O`, possibly a typo for zero, but the pull error must confirm whether the tag is missing or something else failed, such as credentials. Logs will not help, since no container has started.
>
> **B.** **Configuration**. Run `kubectl get configmap api-config -o yaml` to compare the real keys with the one the pod asks for. Correct the key or the reference, apply, and check the pods again.
>
> **C.** Likely **network**. Run `kubectl get networkpolicy`, then `kubectl describe networkpolicy <name>`. Check ingress rules on the server pod and egress rules on the client pod. If egress is restricted, DNS also needs to be allowed. If policy is not the cause, test from a client with the same labels and check the application's logs for slow requests.

#### Transfer: a stuck update

> [!question] Diagnose this unaided  
> A Deployment has 3 replicas and the default update settings (`maxSurge` 25%, `maxUnavailable` 25%). After a new version is applied:
>
> - Three old pods are `1/1`, and users are still served.
> - One new pod is `0/1 Running` with 0 restarts.
> - Its Event says `Readiness probe failed: ... connection refused`.
> - Its log says `Listening on 127.0.0.1:8080`.
>
> What is the fault, why are users unaffected, and what do you do?

> [!check]- Answer & Why  
> **Fault:** the new version listens only on **loopback**. The kubelet's HTTP readiness probe connects to the pod's IP, where nothing is listening. The root cause is an application **configuration** setting, even though the symptom looks like a network error.
>
> **Why users are unaffected:** 25% of 3 is 0.75. `maxUnavailable` rounds down to **0**, and `maxSurge` rounds up to **1**. Kubernetes may add one new pod but cannot remove an old one until a replacement is ready.
>
> **Action:** make the program listen on `0.0.0.0` and roll out again. If the fix will take time, run `kubectl rollout undo deployment/<name>` to return to the previous revision. Save the logs and description first. Removing the readiness probe would be dangerous, because broken pods could then receive traffic.

---

### Retention Anchors

**Decision triggers**

| You see | Do first |
| --- | --- |
| `Pending` with no node | `describe pod`, read Events |
| Image pull error | `describe pod`, read the exact error |
| `CrashLoopBackOff` | `describe pod`, then `logs --previous` |
| `Running` but not ready | Probe Events and current logs |
| Ready but unreachable | Client test, then EndpointSlice and NetworkPolicy |

**Invariants**

- Find the first failed gate.
- Status shows what is true now, Events show what the cluster tried, and logs show what the program said.
- Fix the source (manifest, ConfigMap, image or code), then verify from the client's side.

**Error traps**

- Treating `CrashLoopBackOff` as the cause.
- Deleting a pod to fix a configuration error.
- Assuming `1/1 Running` means users can reach it.
- Changing several things at once, so you cannot tell which one mattered.
