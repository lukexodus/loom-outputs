## Control Plane and Node Components

### Advance Organizer

In ch03.it01 you wrote one control loop: **observe** what exists, **compare** it with what you want, **act** to close the gap. Kubernetes is several such loops running as separate programs. This unit shows which program does which job.

The problem it solves is diagnosis. "I applied my file and nothing is running" has several possible causes. If you know who acts at each step, you can find the step that stopped.

```plaintext
ch02: one machine           ch03: many machines
you -> docker run           you -> record what you want -> loops make it happen
ch03.it01: one loop   --->  ch03.it02: who the loops are   <- you are here
```

**Working words** (vocabulary you need before the model):

| Word | Plain meaning |
| --- | --- |
| **Cluster** | A group of machines managed as one system |
| **Node** | One machine in the cluster. A **worker node** runs your programs |
| **Control plane** | The programs that keep the records and decide what should change |
| **Manifest** | A YAML file describing what you want |
| **Object** | One record the cluster stores, such as the one created from your manifest |
| **Pod** | The object Kubernetes places on a node. In this unit, read it as "a wrapper around exactly one container" |
| **Job** | An object meaning "run this task until it finishes successfully" |
| **kubectl** | The command-line program that sends your requests to the cluster |

---

> [!question] Entry Prediction  
> You run `kubectl apply -f job.yaml` and the terminal prints `job.batch/ticker created`. Which of these has **definitely** happened?
>
> A. A process is running on some node.  
> B. A node has been chosen for the work.  
> C. Your request has been accepted and saved.
>
> Commit to an answer and one sentence of reasoning.

> [!check]- Answer & Why  
> **Only C.** `created` means the record was saved. Choosing a node and starting a process are done *later*, by *other programs*. If any of them is stopped, you still see `created` and nothing runs.
>
> If you picked A, you were using the `docker run` picture, where one command leads straight to a process. Kubernetes separates **recording** a wish from **carrying it out**.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one manifest

You want a task that prints the date every five seconds. (It never finishes by itself, which gives you time to experiment on it.)

```yaml
# ticker.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: ticker
spec:
  template:                      # the Pod to make for this Job
    spec:
      restartPolicy: OnFailure   # restart the container if it exits non-zero
      containers:
        - name: ticker
          image: busybox:1.36    # a very small image with a shell
          command: ["sh", "-c", "while true; do date; sleep 5; done"]
```

Nothing in this file says **which machine** to use or **how** to start a container. Other programs fill in those gaps.

#### Worked Example: from file to process

The four new ideas appear in bold. A **watch** is a long-lived HTTP request: a program asks once, and the server keeps sending changes as they happen.

1. **You send the request.** `kubectl` turns the file into an HTTP request.  
   *Why:* the cluster is a network service, so changes arrive as requests.
2. The **API server** checks who you are, checks that the object is valid, and saves it in **etcd**. etcd is a key-value store (like a durable dictionary on disk).  
   *Why:* one front door means one place to enforce rules. Only the API server talks to etcd.
3. A **controller**, here the Job controller, is watching. It sees a Job that has no Pod and asks the API server to create a Pod object. That Pod has **no node** yet.  
   *Why:* a Job describes a goal ("finish this task"). A Pod describes one concrete attempt at it.
4. The **scheduler** is watching for Pods with no node. It picks one and records the choice in the Pod's `nodeName` field. This is called **binding**. (*How* it picks comes in later units.)  
   *Why:* choosing a machine is a separate decision from running on it.
5. The **kubelet**, an agent program on every node, is watching for Pods bound to its own node. It sees one with no container and calls the **container runtime**. The call uses a standard plug-in interface called CRI (Container Runtime Interface).  
   *Why:* only a program on that machine can ask that machine's kernel for things.
6. The runtime (here **containerd**, which uses **runc**) fetches the image and builds the container from parts you know: namespaces, a cgroup, an overlay root filesystem. Then your command is executed.  
   *Why:* a container is still a host process. Kubernetes adds no new kind of process.
7. The kubelet reports what it sees back to the API server, which saves it.  
   *Why:* so that you and the other loops can read the outcome.

#### Representational: two views of the same trace

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant API as API server
    participant DB as etcd
    participant JC as Job controller
    participant SCH as Scheduler
    participant KL as kubelet on worker
    participant RT as containerd and runc
    You->>API: apply Job ticker
    API->>DB: save Job
    API-->>You: created
    API-->>JC: watch event, new Job
    JC->>API: create Pod with no node
    API->>DB: save Pod
    API-->>SCH: watch event, Pod has no node
    SCH->>API: bind Pod to worker
    API->>DB: save nodeName
    API-->>KL: watch event, Pod is yours
    KL->>RT: run this Pod via CRI
    RT->>RT: image, rootfs, namespaces, cgroup, exec
    KL->>API: report status Running
    API->>DB: save status
```

The diagram above shows **order**. The one below shows **who can talk to whom**.

```mermaid
flowchart TB
    subgraph CP["Control plane: records and decisions"]
        API["API server"]
        DB[("etcd")]
        JC["Controllers"]
        SCH["Scheduler"]
        API <--> DB
        JC <--> API
        SCH <--> API
    end
    subgraph W["Worker node: execution"]
        KL["kubelet"] -->|CRI| RT["containerd and runc"]
        RT --> P["your process"]
    end
    KL <--> API
```

The shape is a **hub**. The scheduler never sends a message to the kubelet. It writes a record, and the kubelet reads that record.

#### Run it: watch the actors sign their work

Snapshot your lab VM first. You need Docker, `kubectl`, and **kind**, a tool that builds a practice cluster in which each "node" is a Docker container. The commands below were not executed while writing this unit, so treat described output as expected behavior. Names, IDs, and timings will differ.

```yaml
# unit36.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
```

```bash
kind create cluster --name unit36 --config unit36.yaml
kubectl apply -f ticker.yaml
kubectl describe job ticker     # Events: who created the Pod?
kubectl describe pods           # Events: who chose the node? who started it?
```

Look at the **From** column under Events. Expect `job-controller` for creating the Pod, `default-scheduler` for assigning it, and `kubelet` for pulling the image and starting the container.

#### Abstract: the invariant

Each actor is your ch03.it01 loop with a different gap to close:

| Actor | Observes | Gap it looks for | Action |
| --- | --- | --- | --- |
| Job controller | Jobs and Pods | Unfinished Job lacks a Pod | Create a Pod record |
| Scheduler | Pods | Pod lacks a node | Write `nodeName` |
| kubelet | Its node's Pods and containers | Bound Pod lacks a running container | Call the runtime |

The **API server** and **etcd** are not rows in this table. They are the shared notice board the loops read and write.

> **Rule:** Stopping a component freezes the gaps that *that component* closes. Work already past its step stays as it is.

#### Faded Example

> [!question] Complete the trace  
> The **scheduler is stopped**. Everything else works. You apply a new Job called `report`. Fill in the blanks.
>
> 1. API server: saves the Job in etcd.
> 2. Job controller: ______
> 3. The Pod's `nodeName` is: ______
> 4. kubelet on the worker: ______
> 5. What happens when you start the scheduler again: ______

> [!check]- Answer & Why  
> 2. **Creates the Pod record.** The controller does not depend on the scheduler.  
> 3. **Empty.** Filling it was the scheduler's job.  
> 4. **Does nothing.** It only acts on Pods bound to its node, and this Pod is bound to no node.  
> 5. It finds the Pod with no node, binds it, and the kubelet then starts it. **You do not need to apply again**, because the wish is still recorded.

---

### First-Principles Mechanism & Misconceptions

#### Why the parts are separated

- **Records survive component restarts.** A restarted scheduler or controller reads the current objects again and continues from there.
- **Repeating a check is safe.** Each loop looks before it acts. A kubelet that finds the container already running does not start a second copy.
- **Stored status is a report, not a live view.** `/proc` shows the kernel's state now. A Pod's status shows what a kubelet **last said**. If the reports stop, the record goes stale.

#### Misconception 1: "If the control plane goes down, my containers stop"

> [!question] Predict  
> `ticker` is running on the worker. You stop the whole control-plane node. Is the date still being printed? If you then kill the process, does it come back?

> [!check]- Answer & Why  
> **Yes, and yes.** The process runs on the worker's kernel. Its parent is a small helper from containerd (the **shim**, which stays beside each container). No control-plane program is its parent, and it needs no permission to keep running. The kubelet already holds the Pod's description, so it can apply `restartPolicy` by itself.

**Refute it by experiment:**

```bash
docker stop unit36-control-plane
kubectl get pods      # fails to connect: there is no API server

docker exec unit36-worker sh -c \
  'crictl logs --tail=3 $(crictl ps -q --name ticker)'   # dates still advancing
```

`crictl` is a command-line tool that talks to the runtime on one node, so it works without the API server.

Now kill the process **from the node**. From inside the container it is PID 1, and the PID 1 signal rules would protect it.

```bash
docker exec unit36-worker sh -c '
  ID=$(crictl ps -q --name ticker)
  PID=$(crictl inspect -o go-template --template "{{.info.pid}}" "$ID")
  kill -9 "$PID"'

sleep 30
docker exec unit36-worker crictl ps -a --name ticker
docker start unit36-control-plane     # restore; wait until kubectl answers
```

Expect the old container as `Exited` and a new one as `Running`, with a higher number in the `ATTEMPT` column.

**Repair:** the control plane is needed to **change** things. It is not needed to **keep executing** what a node already has.

#### Where that repair breaks (boundary conditions)

- **The worker reboots while the API server is down.** The processes are gone, and the restarted kubelet cannot fetch its Pods. Ordinary Pods do not come back until the API server does.
- **The kubelet on the node is also stopped.** The process keeps running, but nothing restarts it if it dies.
- **The work needs a decision.** New Pods and moving work to another node both require the control plane.
- **Your program calls the Kubernetes API.** Those calls fail, even though the process is alive.

#### Misconception 2: "The scheduler starts containers"

> [!question] Predict  
> You stop only the scheduler, then create a Job. Then you restart the scheduler. Which program actually asks for the container to be started?

> [!check]- Answer & Why  
> **The kubelet**, which asks the container runtime. The scheduler's whole output is a field in a record: *this Pod goes to that node*. It never contacts containerd or runc.

**Refute it by experiment.** kind runs the scheduler from a file in a folder that the control-plane node's kubelet reads directly (called a **static Pod**). Moving the file out stops the scheduler. This folder trick also explains how the control plane can start before there is an API server.

```bash
docker exec unit36-control-plane \
  mv /etc/kubernetes/manifests/kube-scheduler.yaml /root/
sleep 30
kubectl create job probe --image=busybox:1.36 -- sleep 3600
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName
# the probe Pod exists, and its NODE is <none>

docker exec unit36-control-plane \
  mv /root/kube-scheduler.yaml /etc/kubernetes/manifests/
# after a short wait, run the get command again: NODE is filled in
```

**Repair:** the scheduler **decides where**. The kubelet and runtime **make it run**.

#### What stops when each component stops

| Stopped | Running containers | Crashed container restarted on the node? | What no longer happens |
| --- | --- | --- | --- |
| API server | Continue | Yes | All reading and changing of records through the cluster |
| etcd | Continue | Yes | The API server cannot save changes, and requests generally fail |
| Controllers | Continue | Yes | New Jobs are saved but get no Pods |
| Scheduler | Continue | Yes | New Pods get no node |
| kubelet (one node) | Continue | **No** | Starting work and reporting status on that node |
| containerd (one node) | Continue, thanks to the shim | **No** | Starting containers on that node |

The controllers run together inside one program called `kube-controller-manager`, so in practice they stop and start together.

---

### Contrasting Cases

All of these can end in a running process. They differ in **which actors took part**.

| Case | API server and etcd | Controller | Scheduler | kubelet and runtime |
| --- | --- | --- | --- | --- |
| A. Apply a **Job** | Yes | Yes, creates the Pod | Yes | Yes |
| B. Apply a **bare Pod** (no Job) | Yes | Not needed to create it | Yes | Yes |
| C. **Static Pod** file on a node | Not needed to start it | No | No | Yes |
| Non-example: `docker run` typed on a machine | No | No | No | No kubelet involvement |

**What to notice:**

- **A vs B:** with controllers stopped, A stalls after the Job is saved. B still runs.
- **B vs C:** B starts from a record in the cluster. C starts from a file on one machine.
- **Non-example:** a hand-run container has no Pod object. No Kubernetes loop has a wish to compare it against, so none will restore it. (Docker's own restart setting is a separate mechanism.)

---

### Exit Check (Unassisted Production)

Close the sections above. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> From memory, trace a Job manifest from `kubectl apply` to a running process. For each step, name the actor and what it writes or changes.

> [!check]- Answer & Why
>
> 1. `kubectl` sends the request.
> 2. API server validates it and saves the **Job** in etcd.
> 3. Job controller creates a **Pod** record with no node.
> 4. Scheduler writes **`nodeName`**.
> 5. That node's kubelet calls the runtime through CRI.
> 6. containerd and runc set up the container and execute the **process**.
> 7. kubelet reports **status** through the API server.
>
> The key check: every write to etcd goes through the API server, and only steps 5 and 6 touch the worker's kernel.

> [!question] 2. Discrimination  
> Name the most likely stopped component for each symptom.
>
> a. `kubectl` cannot connect, but your program on the worker is still producing output.  
> b. The Job exists, but no Pod for it ever appears.  
> c. The Pod exists, but its node field is empty.  
> d. The Pod has a node, but no container ever appears there.

> [!check]- Answer & Why  
> a. **API server** (or the whole control plane). Execution continues without it.  
> b. **Controllers**. The record was saved, but nobody turned the goal into an attempt.  
> c. **Scheduler**. The empty field is exactly the gap it closes.  
> d. **kubelet or runtime on that node**. The decision was made but not carried out. A failed image download looks similar, so read the Pod's events to tell them apart.

> [!question] 3. Novel transfer  
> A cluster has several worker nodes. A Job that charges customers' cards is running on node 1. Node 1 loses its network link to the control plane for 30 minutes but keeps its link to the payment service. What can go wrong, and what property must the program have?

> [!check]- Answer & Why  
> Node 1's reports stop. The process there **keeps running**, because nothing has stopped it. The control plane marks the node not ready, and by default, after roughly five more minutes, marks its Pods for deletion. Node 1 cannot receive that instruction. The Job controller can then create a replacement Pod that runs on another node.
>
> Now **two copies may charge the same customers**. The program needs **idempotency**: for example, a unique ID per charge that the payment service refuses to apply twice. This is partial failure: "I cannot hear node 1" does not mean "node 1 has stopped".

> [!question] 4. Novel transfer: apply the rule  
> The scheduler is stopped. You apply a bare Pod whose manifest already contains `nodeName: unit36-worker`. Does it run? Why?

> [!check]- Answer & Why  
> **Yes.** The scheduler's only gap is "Pod lacks a node", and this Pod has no such gap. The kubelet sees a Pod bound to its node and does not care who filled in the field. This is why setting `nodeName` by hand skips the scheduler, along with any judgment it would have applied about whether that node is a good choice.

> [!question] 5. Spiral link  
> In ch02.it04 you traced `docker run`. In the kubelet's path, what stays the same and what changes? Then map "observe, compare, act" from your ch03.it01 loop onto the kubelet.

> [!check]- Answer & Why  
> **Same:** containerd and runc do the low-level work of creating namespaces and cgroups and executing the process. runc exits and a shim stays with the container.
>
> **Changed:** the request comes from the kubelet through CRI, not from you through the Docker engine. The engine is not in this path.
>
> **Loop:** *observe* the Pods bound to this node and the containers that exist. *Compare* them. *Act* by asking the runtime to start, stop, or restart containers.

When you have finished the lab, remove the cluster with `kind delete cluster --name unit36`.

---

### Retention Anchors

**Primitives**

- **API server:** the front door. Every component reads and writes through it.
- **etcd:** where the records are saved. Only the API server talks to it.
- **Controllers:** turn goals into objects and keep them moving toward the goal.
- **Scheduler:** fills in *which node*.
- **kubelet and runtime:** turn a bound Pod into a real process.

**Causal edges**

`apply` → saved → Pod created → node chosen → kubelet notices → runtime starts → status reported

**Refuted**

- ✗ "Control plane down means containers stop." ✓ Change stops. Running processes continue.
- ✗ "The scheduler starts containers." ✓ It records a placement. The kubelet and runtime start them.
- ✗ "`created` means running." ✓ It means recorded.

**One question for debugging:** *What is the last thing that got written or started, and whose job was the next step?*
