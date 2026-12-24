## Provisioning a Cluster with Node Pools

### Advance Organizer

**Where you are.** So far in Kubernetes, the machines (nodes) were already there. Now you create them with Terraform.

**Two refreshers:**

- **Modules and environments (ch05.it06):** variables let one Terraform configuration serve several environments, each with its own state.
- **Steering placement (ch03.it07):** a node selector *attracts* a pod to labelled nodes, a taint *repels* pods from a node, and a toleration lets a pod past that taint.

**The problem.** Your shop runs a web API that needs ordinary CPU and memory. It will also run a model server that needs a **GPU** (graphics processing unit: a chip that does many calculations in parallel, and costs much more than an ordinary processor). You want cheap machines for the API, GPU machines only for the model, and more machines only when needed.

**The platform used here** is Google Kubernetes Engine (GKE), Google's hosted Kubernetes, in its "Standard" mode, where you define the node groups yourself. The ideas carry over to other clouds, but the resource names differ.

> [!question] Entry Prediction  
> A cluster has two nodes and node autoscaling is on.
>
> - **Case A:** both nodes run at 95% CPU usage. Every pod is already running.
> - **Case B:** both nodes run at 10% CPU usage. A new pod cannot be placed, because existing pods have *requested* nearly all the CPU.
>
> In which case is a node added? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Case B.** The node autoscaler reacts to a pod that cannot be scheduled. Scheduling compares *requests* with allocatable capacity and ignores how busy the CPU is. In Case A nothing is waiting, so there is nothing to make room for.

### Concrete-to-Abstract Model

#### Idea 1: Managed control plane

A **managed control plane** means the cloud provider runs the API server, etcd, scheduler and controllers for you. You talk to the API server, but you don't install, back up or repair those parts.

| Concern | Provider | You |
| --- | --- | --- |
| Control plane keeps running | Yes |  |
| Which node types exist, and how many | Supplies the machines | You declare them |
| Requests, probes, replica count |  | Yes |
| Your application's bugs and outages |  | Yes |

#### Idea 2: Node pools

A **node pool** is a group of nodes built from one template (machine type, labels, taints) and resized together. You don't describe node 1, node 2 and node 3. You describe the template and the allowed size.

```mermaid
flowchart TB
  CP["Managed control plane<br/>(provider operates it)"]
  subgraph G["general pool: 2 to 5 nodes"]
    G1["node: web API pods"]
    G2["node: web API pods"]
  end
  subgraph U["gpu pool: 0 to 2 nodes, tainted"]
    U1["empty until a GPU pod is waiting"]
  end
  CP --> G
  CP --> U
```

#### Idea 3: Node autoscaling

**Node autoscaling** adds nodes when pods have nowhere to go, and removes nodes that are no longer needed.

Trace it with numbers. Assume each general node has **3.5 CPU allocatable**, and existing pods (including system pods) already request **3.0 CPU** on each of two nodes. A new pod requests **1.0 CPU**.

| Step | What happens |
| --- | --- |
| 1. Filter | Node 1 has 3.5 − 3.0 = 0.5 free. Node 2 has 0.5 free. Neither fits 1.0. |
| 2. Pending | The pod waits. The 1.0 CPU free *in total* doesn't help, because a pod can't be split across nodes. |
| 3. Simulate | The autoscaler asks: would a fresh node from this pool's template pass the filters? 3.5 free ≥ 1.0, so yes. |
| 4. Resize | It grows the pool from 2 to 3, if the maximum allows. |
| 5. Bind | The new node joins, and the **scheduler** places the pod on it. |

This takes time: a machine must boot, join the cluster and pull the image.

This links back to "How the Scheduler Picks a Node" (ch03.it06). The autoscaler applies the same filtering logic to a node that *doesn't exist yet*.

**Invariant.** A scale-up needs all three of these:

1. A pod is Pending because no current node is feasible.
2. A new node from some pool **would** be feasible for it.
3. That pool is below its maximum.

### Worked → Faded Practice + Misconception Repair

#### Worked example: two pools as code

> Applying this creates billable machines, and GPUs also need quota (a per-account allowance) that may start at zero. You can study the code and run `terraform plan` without creating anything.

```hcl
terraform {
  required_providers {
    google = { source = "hashicorp/google" }
  }
}

variable "project_id" {
  type = string
}

variable "zone" {
  type    = string
  default = "us-central1-a"
}

provider "google" {
  project = var.project_id
}

resource "google_container_cluster" "main" {
  name                     = "shop"
  location                 = var.zone
  remove_default_node_pool = true
  initial_node_count       = 1
  deletion_protection      = false # lab only
}

resource "google_container_node_pool" "general" {
  name               = "general"
  cluster            = google_container_cluster.main.id
  initial_node_count = 2

  autoscaling {
    min_node_count = 2
    max_node_count = 5
  }

  node_config {
    machine_type = "e2-standard-4" # 4 virtual CPUs, 16 GB
  }
}

resource "google_container_node_pool" "gpu" {
  name               = "gpu"
  cluster            = google_container_cluster.main.id
  initial_node_count = 0

  autoscaling {
    min_node_count = 0
    max_node_count = 2
  }

  node_config {
    machine_type = "n1-standard-8" # 8 virtual CPUs, 30 GB

    guest_accelerator {
      type  = "nvidia-tesla-t4" # the GPU model
      count = 1
      gpu_driver_installation_config {
        gpu_driver_version = "DEFAULT" # software that lets programs use the GPU
      }
    }

    taint {
      key    = "nvidia.com/gpu"
      value  = "present"
      effect = "NO_SCHEDULE"
    }
  }
}
```

#### Why each choice

1. **`remove_default_node_pool = true`:** GKE needs a pool to create a cluster, so it makes a temporary one and deletes it. Your pools then stay separate resources that you can change individually.
2. **The reference `google_container_cluster.main.id`:** it creates a dependency edge, so Terraform builds the cluster before the pools.
3. **No `node_count`:** the autoscaler owns the current size. A fixed count in code would compete with it, and the next apply could undo its work.
4. **`min` and `max`:** the minimum is your always-on floor, and the maximum caps spending. These two settings count nodes per zone. This cluster uses one zone, so they are also the totals. [third-party-mirror.googlesource.com](https://third-party-mirror.googlesource.com/terraform-provider-google-beta/+/b9c4dd45f637f009e6ebbee053c562b25e63e4f7/v6.2.0/website/docs/r/container_node_pool.html.markdown)
5. **GPU `min_node_count = 0`:** you pay for no GPU nodes while idle. The cost is a wait when the first GPU pod arrives.
6. **The taint:** it keeps ordinary pods off expensive machines. GKE adds this taint itself when a GPU pool joins a cluster that already has a non-GPU pool. Writing it in the code makes the intent visible. [cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/gpus?authuser=4)

#### The pod that wakes the GPU pool

This goes inside the model server's container spec:

```yaml
resources:
  requests:
    cpu: "4"
    memory: 16Gi
  limits:
    nvidia.com/gpu: 1   # a countable resource that GPU nodes advertise
```

No current node offers `nvidia.com/gpu`, so the pod is Pending. A fresh node from the `gpu` template would offer one, so the pool grows from 0 to 1. You wrote no toleration, because GKE adds it automatically to pods that request GPUs. [cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/gpus)

**Check it in a live cluster:** run `kubectl describe pod <name>` and read the Events. A `TriggeredScaleUp` event means a pool is being grown for this pod. `NotTriggerScaleUp` means no pool could help.

#### Faded practice

> [!question] Complete the third pool  
> A nightly report job needs **24 GiB of memory per pod**, which no general node can hold. Create a pool that is empty when idle, has at most 3 nodes, and accepts only report pods. Fill in each `____`.
>
> 
>
```hcl
resource "google_container_node_pool" "reports" {
  name               = "reports"
  cluster            = google_container_cluster.main.id
  initial_node_count = 0
  autoscaling {
    min_node_count = ____
    max_node_count = ____
  }
  node_config {
    machine_type = "e2-highmem-4" # 4 virtual CPUs, 32 GB
    labels       = { workload = "reports" }
    taint {
      key    = "workload"
      value  = "reports"
      effect = "____"
    }
  }
}
```
>
> 
>
```yaml
# pod spec
nodeSelector:
  ____: ____
tolerations:
  - key: workload
    operator: Equal
    value: reports
    effect: ____
containers:
  - name: report
    image: example/report:1.0
    resources:
      requests:
        memory: ____
```
>
> Then explain why the pod needs **both** the selector and the toleration.

> [!check]- Answer & Why
>
> - Minimum `0`, maximum `3`.
> - Terraform effect: `NO_SCHEDULE`. Kubernetes YAML effect: `NoSchedule`. Same meaning, different spelling.
> - Selector: `workload: reports`.
> - Memory request: `24Gi`.
>
> **Why both:** the toleration only *permits* the pod onto tainted nodes, so it could still land elsewhere if room existed. The selector *requires* a reports node. The taint does the reverse job of keeping other pods out.
>
> **Why the request matters:** it is what makes general nodes infeasible and tells the autoscaler how much room is needed. A 32 GB machine has less than 32 GB allocatable, but enough for 24 GiB.

#### Misconception 1: "High CPU usage adds nodes"

Node autoscalers base both adding and removing nodes on pod resource requests, not real usage. [docs.kubernetes.io](https://v1-35.docs.kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/)

| Situation | Pending pod? | Scale-up? |
| --- | --- | --- |
| Nodes very busy, all pods placed | No | No |
| Nodes idle, requests full, new pod arrives | Yes | Yes, if a pool fits and is below maximum |
| Pods with **no** CPU request overload a node | No, if the cluster applies no default request | No |

**Where the idea comes from:** some setups also run a *HorizontalPodAutoscaler*, which adds pod replicas when measured usage rises. If those new pods don't fit, the node autoscaler then adds a node. The chain is usage → more pods → Pending → more nodes.

#### Misconception 2: "A managed cluster makes my workloads reliable"

Picture your API with **one replica** on a managed cluster. Its node is drained for an upgrade. The control plane works perfectly, and your API is still down until a replacement pod is Ready.

The provider keeps *its* components running. You still need:

- two or more replicas, spread across nodes;
- readiness probes, so traffic reaches only pods that can serve it;
- a PodDisruptionBudget, to limit how many are removed by drains;
- capacity in more than one zone, if a zone failure must not stop you. The one-zone lab above does not give you this.

#### Boundary conditions

- **No template fits:** a pod requesting 64 GiB stays Pending with these three pools, however high their maximums are.
- **The cloud says no:** exhausted quota or unavailable machines can block a scale-up even when all three conditions hold.
- **Scale-down is conditional:** pods must fit elsewhere, and disruption rules or immovable pods can keep a lightly used node alive.
- **Other autoscaling designs:** some can create new node types or pools themselves, such as GKE node auto-provisioning or Karpenter. The "existing pool template" model here does not fully describe them.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Capacity trace  
> The general pool has `max_node_count = 3` and already has 3 nodes, each with 3.5 CPU allocatable. Their current requests are 3.0, 2.0 and 2.5 CPU. You add three pods requesting 1.0 CPU each. What happens to each pod, and what will the autoscaler do? What would you change?

> [!check]- Answer & Why  
> Free CPU is 0.5, 1.5 and 1.0. One new pod fits on the second node and one on the third. The remaining space is then too small on every node, so **the third pod is Pending**.
>
> The autoscaler **cannot add a node**, because the pool is at its maximum. Raise `max_node_count` to 4 (or confirm the requests are not inflated), then run `plan` and check that the pool is updated in place before you apply.

> [!question] 2. The stuck model server  
> A colleague's pod has `nodeSelector: { cloud.google.com/gke-accelerator: nvidia-tesla-t4 }`, a label GKE puts on T4 nodes. It has **no** `nvidia.com/gpu` limit and no toleration. The GPU pool has 0 nodes. Predict the outcome and explain the cause.

> [!check]- Answer & Why  
> The pod **stays Pending and no GPU node is added**. The selector rules out the other pools. A new GPU node would carry the taint, and the pod gets no automatic toleration because it requests no GPU. The simulated node is therefore infeasible too.
>
> **Fix:** add `nvidia.com/gpu: 1` under `limits`. That both reserves a GPU and triggers the toleration. Adding only a toleration could place the pod without allocating it a GPU.

> [!question] 3. Explain the outage  
> After a move to managed Kubernetes, a single-replica checkout service went down during a node upgrade. A teammate says, "The provider promised to manage the cluster, so this is their fault." Explain what is wrong with that reasoning, and propose a fix.

> [!check]- Answer & Why  
> Managing the control plane does not add redundancy to your application. With one replica, removing its node removes all serving capacity until a replacement is Ready.
>
> **Fix:** run at least two replicas, keep them on different nodes with anti-affinity or topology spread, add a readiness probe, and set a PodDisruptionBudget such as "at least 1 available". Also check there is room for a replacement pod to be scheduled during the drain.

### Retention Anchors

**Core primitives**

- **Managed control plane:** the provider runs the cluster's decision-making components.
- **Node pool:** one node template plus a size range.
- **Node autoscaling:** changes the node count to suit where pods can be placed.

**Causal edges**

- Requests too large for every current node → Pending → a pool's template would fit → pool grows.
- Low requested capacity and movable pods → node can be removed.
- Taint keeps others out; toleration permits entry; selector requires the destination.

**Boundaries**

- Busy CPU alone does not add nodes.
- A pool maximum, quota or an unsatisfiable pod stops scale-up.
- A managed cluster does not make a fragile workload reliable.
